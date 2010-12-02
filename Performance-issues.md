The software is CPU-bound.  There are 4 cores on the current WDTK server.  These are the first two.  Some cron jobs run with processor affinity set, which is why CPU0 has higher load than CPU1 (and the other cores not shown).

[[/sandwich-cpus.png]]