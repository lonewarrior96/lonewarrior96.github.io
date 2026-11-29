---
layout: post
title: "Our rented GPU sat at 0% for 32 minutes. Here is the deadlock, and the watchdog we added."
description: "Two bugs that kept a rented GPU idle without a single error message, and a 15-line script that catches both."
date: 2026-12-07 09:00:00 +0530
author: Vaibhav D A
---

When you rent a GPU by the hour, the loss curve is not the only thing to watch. We were fine-tuning a vision-language model of about 8 billion parameters on one rented A100. Twice, the GPU sat idle while the job looked healthy. Neither problem raised an error.

**The one thing to take away:** log GPU utilisation every minute, and stop any stage that sits at zero for too long.

## Problem 1: the GPU was waiting for the CPU

During supervised fine-tuning, `nvidia-smi` sampled once a minute showed this:

```
util%: 100 0 2 0 56 0 25 0 ...
```

The 40-minute average was about 21%. The loss was falling and steps were finishing, so nothing looked broken.

`top` told the real story. The training process was using about 1,460% CPU. The container was allowed about 13.6 cores:

```
$ cat /sys/fs/cgroup/cpu.max
1360000 100000
```

The first number is the CPU time allowed per period. The second is the period. Both are in microseconds. 1,360,000 / 100,000 = 13.6 cores.

Each training step loaded page images, resized them and prepared them for the model, all on the CPU, in the main process. The GPU finished its work in a fraction of a second, then waited for the next batch.

One trap: `nproc` said 128. That is the host. The container gets 13.6. Size your thread pools from the cgroup quota, not from `nproc`.

### The fix

- **Prepare once.** Image decoding and resizing give the same result every epoch. Do them once and keep the tensors in RAM.
- **Prefetch in the background,** so batch *n+1* is ready while the GPU works on batch *n*.
- **Cap the threads,** so the prefetcher and PyTorch do not fight over the same 13 cores.

```python
import os, torch

def cgroup_cores(default: int = os.cpu_count() or 1) -> int:
    try:
        quota, period = open("/sys/fs/cgroup/cpu.max").read().split()
    except OSError:
        return default            # cgroup v1 or not in a container
    if quota == "max":
        return default            # no limit set
    return max(1, int(quota) // int(period))

half = max(1, cgroup_cores() // 2)
torch.set_num_threads(half)
os.environ.setdefault("OMP_NUM_THREADS", str(half))
```

## Problem 2: the deadlock

For the next stage we switched to a PyTorch `DataLoader` with worker processes. The stage logged "Loading checkpoint shards 4/4"... and stopped.

```
GPU: 0 %, 17.7 GB used, for 30+ minutes
main python:  0.5 % CPU
6 children:   state S (sleeping)
```

No error. No traceback. No progress.

**The cause:** the model was already on the GPU when the `DataLoader` started its workers. On Linux, new workers are made with `fork` by default. A forked child gets a copy of the parent's CUDA state, threads and locks, but in a broken condition. If a child touches CUDA, or waits on a lock that a missing thread was holding, it blocks forever. The main process then waits on that child forever.

### The fix

Pick one:

- **Use threads, not processes,** when the preprocessing releases the GIL. Image decoding and NumPy mostly do. This is what we shipped.
- **Use `spawn` workers,** and do no CUDA work inside them:
  ```python
  loader = DataLoader(ds, num_workers=4, multiprocessing_context="spawn",
                      persistent_workers=True, pin_memory=True)
  ```
- **Create the loader before you move the model to the GPU.**

With the thread prefetcher, the GPU reached 100% within 20 seconds of the restart.

## The watchdog

Both problems had the same symptom: the GPU near 0% while the job said it was running. So the job driver now checks it every minute.

```bash
# Runs next to each GPU stage. Stops the stage after 10 idle minutes.
idle=0
while kill -0 "$STAGE_PID" 2>/dev/null; do
  u=$(nvidia-smi --query-gpu=utilization.gpu --format=csv,noheader,nounits | head -1)
  echo "$(date +%s),$u" >> gpu_util.csv
  if [ "$u" -eq 0 ]; then idle=$((idle+1)); else idle=0; fi
  if [ "$idle" -ge 10 ]; then
    echo "watchdog: 10 min at 0% GPU, stopping stage" >> queue.log
    kill -TERM "$STAGE_PID"; sleep 30; kill -KILL "$STAGE_PID" 2>/dev/null
    break
  fi
  sleep 60
done
```

Three rules sit around it:

1. **A failed stage stops the whole run.** The next stage must never start on empty or partial inputs.
2. **Hard caps on time and spend,** checked by the driver, which shuts the machine down at the end.
3. **Copy the outputs off before you stop the machine.** Then check with the provider's API that nothing is still billing.

## What it cost

The deadlock cost 32 idle minutes, under a dollar. It was cheap only because a usage monitor flagged the idle machine. Without it, the stage's time limit would have ended the stage with no output, and the next stage would have run on nothing.

**Checklist:**
- Log GPU utilisation every minute, next to the loss.
- Read the cgroup CPU quota, not `nproc`.
- Never fork worker processes after CUDA has started.
- Stop any stage that sits idle.
