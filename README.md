# Diagnosing "chronic" vs "incident" swap pressure on a small VPS

Short writeup of a real diagnosis from a self-hosted setup — a 4GB VPS running a handful of services (FastAPI backends, a local vector DB, some Python daemons) that started freezing under swap pressure. The interesting part wasn't the fix, it was realizing the framing was wrong.

## The symptom

`free -m` showed swap essentially maxed out (4095/4096MB used), and the box would occasionally become unresponsive for tens of seconds at a time. The obvious read: "swap is full, buy more RAM." That's true, but it's not the actual finding.

## The actual root cause

One service — a FastAPI backend — held a permanent in-process handle to a local ChromaDB store. Nothing exotic: `chromadb.PersistentClient(path=...)`, constructed once at first use and cached for the life of the process, which is exactly how Chroma's docs say to use it.

The problem is what "the life of the process" means once the underlying store grows. The on-disk store had grown to 3.4GB — 2.1GB of SQLite metadata, 1.3GB in the HNSW graph (`data_level0.bin`, the actual vector index). Every normal query against that collection pages more of a multi-gigabyte on-disk structure into the process's resident memory. Nothing ever evicts it, because the client is designed to be long-lived. So RSS climbs monotonically through the day from *completely normal read traffic*, not a leak in the classic sense — no reference cycle, no unclosed connection, just an architectural mismatch: a small API process holding a live handle to a vector index bigger than the process's reasonable memory budget.

## The tell that it was chronic, not incidental

Before assuming "today was a bad day," I pulled the actual history:

```
591 of the last 1774 swap readings (≈33%) were above 3500MB,
going back over a month, not just the day of the freeze.
```

That number is what turned "the server froze" into "this has been silently degrading service quality for weeks and nobody was watching the right metric." A single point-in-time swap reading tells you almost nothing; a month of readings tells you whether you have an incident or a standing condition.

## What actually fixed it (this pass)

Short-term: restarted the offending service, which reclaims the swapped pages immediately (verified: ~900MB+ freed each time). That's a mitigation, not a fix — it regrows over hours.

The real fix (still pending as of this writeup) is architectural: stop holding a direct in-process handle to the vector store from the API process at all. Either run it as its own process with its own memory ceiling, or route access through an interface that doesn't require the calling process to hold the whole index resident. "The client is designed to be long-lived" is true and also the wrong default when the thing it's holding open can grow past your box's actual RAM budget.

## The actual lesson

A "memory leak" investigation and a "chronic capacity mismatch" investigation look identical at the moment of the freeze — both show maxed-out swap. They're distinguished entirely by whether you check history before you check the process list. If you're debugging a swap crisis on a small VPS, pull the trend before you pull `top`.

---

*Real incident from a self-hosted infrastructure project. Numbers are exact, taken directly from the box's own monitoring data at the time of writing.*

---

If this was useful, [a small contribution](https://buy.stripe.com/14AfZjann4JN7AIf9b2wU01) helps keep the infrastructure this came from running. More writeups at [moesmovingpictures-tech](https://github.com/moesmovingpictures-tech).
