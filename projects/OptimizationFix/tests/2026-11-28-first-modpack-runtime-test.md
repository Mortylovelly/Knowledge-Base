# First full-modpack runtime test — 2026-11-28

Status: **runtime test completed; JFR capture failed**  
Target: Minecraft 1.20.1 / Fabric / Java 17  
Loaded jar identified by the log: optimization-fix-0.7.0.jar  
Evidence: uploaded archive "тест логов.zip", 2026-11-28. This report records evidence in that archive, not a controlled benchmark.

## 1. Executive result

The mod loaded far enough to execute /optimizationfix stats, run NBT instrumentation and Memory Budget telemetry, and start both JFR modes. Both JFR finalization attempts failed because the resulting .jfr files were exactly 0 bytes. The analyzer then rejected them:

    java.io.IOException: Not a valid Flight Recorder file. File length is only 0 bytes.
    at jdk.jfr.internal.consumer.RecordingInput.initialize(...)
    at jdk.jfr.consumer.RecordingFile.<init>(...)
    at com.mortylovelly.optimizationfix.memory.JfrMemoryProfiler.analyze(JfrMemoryProfiler.java:310)
    at com.mortylovelly.optimizationfix.memory.JfrMemoryProfiler.finalizeRecording(JfrMemoryProfiler.java:250)

Two failures:
- 22:23:33 — allocation profile;
- 22:26:02 — retained profile.

The ZIP contains:
- optimizationfix-allocations-20261128-222333-841.jfr — 0 bytes;
- optimizationfix-retained-20261128-222602-316.jfr — 0 bytes;
- no usable matching text reports.

Therefore this test contains **no valid JFR allocation samples, allocation stack traces, ObjectCountAfterGC class census rows, or GCHeapSummary profile trends**. No class-level allocation ranking or per-mod retained-memory attribution can be claimed.

The log identifies the loaded jar as 0.7.0. The user followed the requested commands; the failure is in profiler persistence/finalization, not evidence of incorrect user steps.

## 2. Memory snapshots from /optimizationfix stats

Two snapshots are present, at 22:27:22 and 22:27:54. They are close in time and are not a controlled before/after benchmark.

| Metric | 22:27:22 | 22:27:54 |
|---|---:|---:|
| Java heap used | 7.90 GiB | 8.35 GiB |
| Heap committed | 11.09 GiB | 11.09 GiB |
| Heap maximum (Xmx) | 12.97 GiB | 12.97 GiB |
| Heap used / max | 58.5% | 64.4% |
| G1 Old Gen used / committed | 7.06 / 8.75 GiB | 7.06 / 8.75 GiB |
| Physical RAM total | 31.60 GiB | 31.60 GiB |
| Physical RAM free | 3.97 GiB | 3.94 GiB |
| Physical RAM used | 87.4% | 87.5% |
| JVM process committed virtual memory | 18.67 GiB | 18.79 GiB |
| Direct NIO buffer pool | 21.43 MiB | 21.65 MiB |
| Mapped NIO buffer pool | 55.05 MiB | 55.05 MiB |
| Live Java threads | 160 | 159 |
| Approx. Java allocation rate | 473.16 MiB/s | 507.56 MiB/s |
| Cumulative live-thread allocation counter | 493.72 GiB | 502.26 GiB |
| GC count since JVM start | 314 | 318 |
| Total GC time since JVM start | 7,112 ms | 7,165 ms |

Interpretation limits:
- Heap used is a point-in-time JVM heap metric; it is not the whole process working set or total system RAM.
- Physical RAM used includes all processes and OS memory. It cannot be attributed to Minecraft from this log alone.
- JVM process committed virtual memory is not Windows Working Set/RSS and must not be subtracted from heap used.
- Direct and mapped buffer-pool numbers are JVM NIO pools only; they do not represent every native allocation.
- Allocation rate is approximate HotSpot per-thread allocation-counter telemetry, not a class/site profile and not retained memory. It can be a lower bound if threads exit between samples.
- The two snapshots are only 32 seconds apart during gameplay; the +0.45 GiB heap difference is not a leak diagnosis.
- Both snapshots list G1 Young Generation collections only; no G1 Old Generation collection is listed. Old Gen is 7.06 GiB in both snapshots. This merits checking in a longer controlled session, but is not proof of an old-gen leak.

## 3. World and chunk telemetry

At both snapshots:

| Dimension | Loaded chunks | minY | maxY exclusive | Vertical sections/chunk | loadedChunkSectionSlots |
|---|---:|---:|---:|---:|---:|
| minecraft:overworld | 3,362 | -160 | 1,504 | 104 | 349,648 |
| bigglobe:hyperspace | 0 | -64 | 64 | 8 | 0 |
| minecraft:the_nether | 2,809 | 0 | 512 | 32 | 89,888 |
| minecraft:the_end | 0 | -512 | 512 | 64 | 0 |
| **Total** | **6,171** | — | — | — | **439,536** |

Vanilla ServerChunkManager pending tasks were 0 for each listed dimension at sampling time.

Important: loadedChunkSectionSlots is loadedChunks × verticalSectionsPerChunk. It is a theoretical span/capacity indicator, **not** a count of non-empty or actually allocated chunk sections. Vanilla ServerChunkManager pending tasks do not expose all private C2ME executor queues. The mod does not measure or change Distant Horizons' private LOD cache.

Observed height ranges:
- Overworld: -160 through 1503 (maxYExclusive=1504), 104 vertical sections;
- Nether: 0 through 511 (maxYExclusive=512), 32 vertical sections;
- End: -512 through 511, but zero loaded End chunks at sample time.

These are workload characteristics for later controlled comparisons; they do not prove Big Globe or any particular mod caused the memory usage.

## 4. NBT instrumentation

At 22:27:22:
- NBT string lookups: 8,270,762;
- pre-factory hits / wrapper allocations avoided: 8,249,302;
- misses: 21,460;
- late race reuses: 24;
- indexed: 19,724;
- collisions: 2;
- skipped: 1,712;
- live weak-cache entries: 1,397;
- cleared weak references: 14,380;
- estimated duplicate object-graph bytes not retained cumulatively: 754.30 MiB.

At 22:27:54:
- NBT string lookups: 8,638,040;
- pre-factory hits / wrapper allocations avoided: 8,614,498;
- misses: 23,542;
- late race reuses: 24;
- indexed: 21,799;
- collisions: 2;
- skipped: 1,719;
- live weak-cache entries: 1,205;
- cleared weak references: 16,243;
- estimated duplicate object-graph bytes not retained cumulatively: 789.27 MiB.

Meaning:
- preFactoryHits / wrapperAllocationsAvoided is the exact count of factory calls where the mod returned an already-live canonical NbtString before constructing another wrapper.
- The byte figure is a cumulative approximate object-graph estimate, **not measured RAM freed**, not current heap reduction, and not a promise that 789.27 MiB disappeared from process memory.
- These counters show that this code path is active and frequently hits in this workload. They do not prove an equal reduction in physical RAM or heap.
- The two samples show counter growth during the session, not a controlled A/B performance result.

NBT Compound key instrumentation had 0 lookups/hits/misses. Adaptive NBT map counters were also 0 created / 0 promoted. The log explains why: ModernFix 5.25.2 was detected with mixin.perf.nbt_memory_usage=true (ModernFix default); duplicate Optimization Fix Compound key/map mixins were suppressed. This is intentional overlap protection, not a broken NBT string interner.

JVM UseStringDeduplication=false was reported. This is an observation only; no JVM flags were changed during the test.

## 5. Environment and detected mods

Telemetry:
- JVM processors: 12;
- live threads: 159–160;
- GC: G1;
- Native Memory Tracking: off;
- JVM string deduplication: false;
- HotSpot layout estimate: Java 17, compressed oops, compressed class pointers, compact strings, 8-byte object alignment, 4-byte references.

Detected mod versions:
- ModernFix 5.25.2+mc1.20.1;
- FerriteCore 6.0.1;
- C2ME 0.2.0+alpha.11.18;
- DistantHorizons 3.2.0-b;
- BigGlobe 5.3.2.

The telemetry explicitly states that DH LOD cache size and C2ME private executor queues are not measured or modified.

## 6. JFR failure diagnosis

Observed facts:
1. Both JFR files exist but have 0 bytes.
2. Failure occurs when RecordingFile tries to parse the file at analyzer line 310.
3. The exception explicitly says file length is 0 bytes.
4. The error is logged by the finalizer worker.
5. JFR start messages confirm both modes started; retained mode reported ObjectCountAfterGC enabled.
6. Current source finalizer sequence is: create profile directory, recording.stop(), recording.dump(recordingPath), recording.close(), then parse the file.
7. Since both modes fail at the same persistence/read stage, the immediate failure is an empty recording output, not the retained census aggregation algorithm.

The precise underlying cause is **not yet proven** by this archive. Candidate areas to instrument/test include JFR recording state and Recording.getSize() immediately before stop, after stop, and after dump; actual file size after dump; JFR repository/disk mode; and whether a recording stream fallback can produce bytes. Do not claim a root cause until reproduced and tested.

Required fix:
- record state, duration, repository size and target path at finalization;
- stop and dump in a deterministic order;
- verify output exists and has non-zero length before analysis;
- if dump is empty, try a bounded supported stream-export fallback if Java 17 supports it;
- fail with a precise diagnostic and preserve evidence if both exports are empty;
- never feed a zero-byte file into RecordingFile;
- add regression test for empty-output handling and a Java 17 integration test that starts a short recording, captures events, dumps, verifies non-zero bytes and reads the file;
- keep duration and size caps, avoid forced GC, and keep parsing off server tick;
- verify actual artifact JAR and runtime behavior after GitHub Actions success.

## 7. Version/reporting inconsistency

Although the log's loaded JAR is 0.7.0, the /optimizationfix stats chat report begins with OPTIMIZATIONFIX MEMORY REPORT v0.3.0. The stats report's displayed schema/report version string is stale or tied to the original report format. Review it so it does not mislead users about the loaded mod version. Report actual mod version separately from report schema version.

## 8. Next steps

1. Fix and regression-test JFR persistence in Optimization Fix, targeting Java 17 / Minecraft 1.20.1 / Fabric.
2. Add explicit JFR diagnostics and reject zero-byte output before analysis.
3. Add a Java 17 integration test proving a real non-empty JFR recording can be dumped and read.
4. Build via GitHub Actions; do not ask the user to test an unverified artifact.
5. Produce a new artifact, verify metadata and SHA-256, then repeat both profile commands in the same modpack.
6. Only after valid JFR files are available, analyze allocation hot classes/sites and retained class snapshots. Use evidence to select safe targeted optimizations.
7. Run controlled A/B comparisons with same world, location/route, chunk load, player activity, JVM arguments, mod list and test duration. Compare heap after comparable GC patterns, physical RAM/working set, GC pause/time, allocation rate, and TPS/FPS separately.
8. Do not add broad cache clearing, forced GC, chunk unloads, view-distance changes, or edits to other mods' private caches as a speculative memory fix.


## 9. Follow-up implementation after this test

Optimization Fix 0.7.1 was built after the original 0.7.0 test:
- GitHub Actions run #37 / ID 46182872988 succeeded on JDK 17, including the new JFR exporter integration test.
- The recording remains disk-backed. A local JDK API check established that setToDisk(false) in-memory recordings discard data after stop and cannot be exported; that attempted approach was removed.
- Export now logs state/repository sizes, uses Recording.dump first, falls back to Recording.getStream if the dump is empty, verifies non-zero bytes, and rejects empty files before parsing.
- The integration test emits explicit custom JFR events and verifies that the exported recording can be read by RecordingFile.
- Stats now display the actual mod version.

Artifact: optimization-fix-0.7.1.jar, 75,549 bytes, SHA-256 ce7901d0e20795d18b06efda63401d2f15adeb2b83bbaf6f88d51ff95f8c384c. CI and integration test success do not prove the full game modpack's JFR repository behaves identically. The next required step is a repeat test in the user's full modpack.

No new speculative RAM optimization was added in 0.7.1. The first run proved the NBT string interner is active, but its cumulative byte estimate is not measured freed RAM. ModernFix owns the overlapping NBT Compound key/map optimizations in this setup. Without valid allocation and retained profiles, choosing another subsystem to patch would be guesswork and could duplicate ModernFix/FerriteCore/other mod behavior.
