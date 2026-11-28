# 008 — Optimization Fix 0.7.1: verified JFR export

Date: 28.11.2026  
Minecraft: 1.20.1 / Fabric / Java 17  
Source commit built: a013301eafc6640f8a501ba7f39da2ae5b4c087f  
Repository: https://github.com/Mortylovelly/Fix-test

## What changed

- Kept JFR recordings disk-backed. A controlled JDK API check showed that in-memory recordings (setToDisk=false) discard their data after stop and cannot be exported; this experiment was removed.
- Added JfrRecordingExporter. It first uses Recording.dump; if the output is missing or empty, it retries using Recording.getStream(null, null).
- Empty output is deleted and rejected before RecordingFile parsing. The IOException reports recording state, repository size, dump bytes and stream bytes, with original failures attached.
- Finalization logs recording state before stop, repository size before/after stop, exported byte count and profile mode.
- Added Java 17 integration test with explicit custom JFR events, verifying non-zero export and reading the events back through RecordingFile.
- Stats now display the actual installed mod version instead of the stale v0.3.0 label.

The recording remains bounded by max size 128 MiB and the existing profile duration/age limits. Profiling remains manual. It does not force GC, take a heap dump or alter the world.

## CI and artifact

GitHub Actions run #37 / ID 46182872988: **success**.
- JDK 17 setup: success.
- Gradle compile, tests, remap and build: success.
- Artifact upload: success.
- Exact built source commit: a013301eafc6640f8a501ba7f39da2ae5b4c087f.

Artifact:
- Artifact ID: 15278546174.
- ZIP: optimization-fix-1.20.1, 103,873 bytes, SHA-256 6c079baf796ed6eeb05d90824c096c5d367b70231c71ba01bf6c4a87fcdc5c4c.
- Main JAR: optimization-fix-0.7.1.jar, 75,549 bytes, SHA-256 ce7901d0e20795d18b06efda63401d2f15adeb2b83bbaf6f88d51ff95f8c384c.
- Sources JAR: optimization-fix-0.7.1-sources.jar, 38,603 bytes, SHA-256 87edbfbf8f8a051a633af7b8799f7e6ad7b84f16f7df9b35fcef241c84959ac0.

Downloaded ZIP and JAR were locally inspected. JAR metadata verified:
- mod id optimizationfix;
- version 0.7.1;
- Minecraft 1.20.1;
- Java >=17;
- Fabric API >=0.92.12+1.20.1;
- JfrRecordingExporter and JfrMemoryProfiler classes present.

CI and the Java 17 JFR integration test passed. **The full user modpack runtime test is still pending.** Do not describe the original 0.7.0 JFR issue as fixed in the user's real environment until the user repeats both commands and the new JFR files are non-zero and readable.

## User test after installation

1. Remove old Optimization Fix JARs; keep only optimization-fix-0.7.1.jar.
2. Launch the same Minecraft 1.20.1 Fabric modpack.
3. Run /optimizationfix profile start 60 and wait for finalization.
4. Check /optimizationfix profile status if needed; finalizer should log Export verified with exportedBytes greater than 0.
5. Run /optimizationfix profile retained 60 and wait for finalization.
6. Send both .jfr and .txt files from logs/optimizationfix/profiles, plus logs/latest.log and logs/minecraft-ai-agent/custom/latest.log.
7. Confirm actual .jfr sizes are greater than 0. We must not assume success from the start message alone.
