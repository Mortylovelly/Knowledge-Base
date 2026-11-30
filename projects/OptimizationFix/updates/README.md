# Optimization Fix — журнал изменений

- [001 — первая версия 0.1.0: bounded NBT deduplication](001-initial-0.1.0.md)
- [002 — версия 0.2.0: pre-allocation NBT reuse, memory-effect report, WARN custom log и adaptive NBT map](002-memory-report-and-adaptive-map-0.2.0.md)
- [003 — версия 0.3.0: Memory Budget Governor, JVM/native telemetry, chunk-height diagnostics и safe cache pressure handling](003-memory-budget-governor-0.3.0.md)
- [004 — версия 0.4.0: on-demand JFR allocation profiler, bounded recordings и top allocation sites](004-jfr-allocation-profiler-0.4.0.md)
- [005 — версия 0.5.0: retained heap class census через JFR ObjectCountAfterGC](005-retained-heap-census-0.5.0.md)
- [006 — версия 0.6.0: GCHeapSummary trend, pairing Before/After по gcId](006-gc-heap-trend-0.6.0.md)
- [007 — первое тестирование полного модпака 28.11.2026: показатели памяти и ошибка пустых JFR-файлов](007-first-runtime-test-and-jfr-failure.md)
- [008 — версия 0.7.1: исправление JFR export, Java 17 integration test и проверенный артефакт](008-jfr-export-fix-0.7.1.md)
- [009 — точка остановки 30.11.2026 и точная инструкция продолжения после паузы](009-handoff-2026-11-30.md)

Подробный сырой отчёт тестирования: [tests/2026-11-28-first-modpack-runtime-test.md](../tests/2026-11-28-first-modpack-runtime-test.md).

Последняя выпущенная и проверенная CI версия: 0.7.1
Runtime verification in full user modpack: pending; last confirmed game test used 0.7.0, not 0.7.1
Minecraft: 1.20.1 Fabric / Java 17
0.7.0 GitHub Actions run #22 / ID 46179917600: success; first user runtime test found both JFR outputs empty.
0.7.1 run #29 / ID 46182513044: failed compileJava due to literal escaped newlines; corrected.
Run #34 / ID 46182672151: compile succeeded, but integration test exposed that in-memory JFR recordings have no exportable data after stop; this approach was discarded.
Latest disk-backed exporter run #37 / ID 46182872988: success; artifact ID 15278546174; main JAR SHA-256 ce7901d0e20795d18b06efda63401d2f15adeb2b83bbaf6f88d51ff95f8c384c.
Runtime test 0.7.1 в полном модпаке: pending. На паузе с 30.11.2026; текущий фокус владельца — датапак. Перед возвратом читать 009-handoff-2026-11-30.md.
