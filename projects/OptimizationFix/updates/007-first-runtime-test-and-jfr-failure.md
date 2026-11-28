# 007 — First full-modpack runtime test and JFR persistence failure

Date: 28.11.2026  
Target: Minecraft 1.20.1 / Fabric / Java 17  
Tested jar: optimization-fix-0.7.0.jar  
Evidence: user-uploaded archive "тест логов.zip"

The first live run proved that the mod initializes, the NBT string interner is active, and Memory Budget telemetry works. It also exposed a blocking JFR issue: both allocation and retained profiles produced 0-byte .jfr files. RecordingFile rejected them with "Not a valid Flight Recorder file. File length is only 0 bytes." Exact timestamps, stack trace, file names and all telemetry values are recorded in the separate [full test report](../tests/2026-11-28-first-modpack-runtime-test.md).

## Key observed values

- Heap used: 7.90 GiB at 22:27:22 and 8.35 GiB at 22:27:54; Xmx 12.97 GiB.
- Physical system RAM used: 87.4–87.5%; free 3.97–3.94 GiB.
- JVM process committed virtual memory: 18.67–18.79 GiB; this is not Windows Working Set/RSS.
- Approximate thread allocation rate: 473.16–507.56 MiB/s.
- 159–160 live Java threads; G1 collector; 314–318 GC collections and 7,112–7,165 ms cumulative GC time.
- Loaded chunks: Overworld 3,362; Nether 2,809; total 6,171. End and Big Globe hyperspace had 0 loaded chunks at sample time.
- Overworld vertical span: -160 to 1504 exclusive, 104 sections/chunk. Nether: 0 to 512 exclusive, 32 sections/chunk.
- NBT string pre-factory cache hits / wrapper allocations avoided: 8,614,498 at the final snapshot. Estimated 789.27 MiB cumulative duplicate object-graph bytes is an estimate, **not measured RAM freed**.
- ModernFix 5.25.2 detected with nbt_memory_usage=true; duplicate Optimization Fix Compound key/map mixins correctly suppressed. NBT Compound counters and adaptive-map counters stayed at zero.

## What is not known

There are no valid JFR files, so no allocation hot classes/sites, retained class census or GCHeapSummary profile trend can be reported. The +0.45 GiB heap change over 32 seconds is not a leak diagnosis. High physical RAM use cannot be attributed to Minecraft alone from these snapshots.

## Follow-up code change

Optimization Fix 0.7.1 is being prepared to:
- keep the bounded JFR recording in memory while active (max 128 MiB);
- log JFR recording state and repository size around finalization;
- export with Recording.dump and retry through Recording.getStream if the dump is empty;
- reject zero-byte files before parsing and report precise failure details;
- include a Java 17 integration test that exports and reads back a non-empty JFR recording;
- display the actual installed mod version in stats instead of the stale v0.3.0 report label.

At the time of this note, GitHub Actions for 0.7.1 is still running. Do not install or claim 0.7.1 as verified until the workflow succeeds and a new artifact is inspected. Full-modpack JFR runtime verification remains pending even after CI success.


## 0.7.1 implementation progress (28.11.2026)

- A first attempt switched JFR to in-memory mode. GitHub Actions run #34 / ID 46182672151 compiled production code but the integration test failed: after stop, an in-memory JFR Recording had no exportable data. A local JFR API check reproduced this behavior. This approach was discarded.
- Current implementation keeps disk persistence enabled, adds state/repository-size diagnostics around stop, verifies the output file, and falls back from Recording.dump to Recording.getStream(null, null) if the dump is empty.
- A zero-byte result is deleted and rejected with a detailed IOException before RecordingFile parsing.
- The integration test now emits explicit custom JFR events, exports a disk-backed recording, and reads events back through RecordingFile.
- Current candidate run #37 / ID 46182872988 is in progress at the time of this note. Do not distribute 0.7.1 until the final workflow succeeds and the JAR is inspected.
