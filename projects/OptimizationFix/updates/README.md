# Optimization Fix — журнал изменений

- [001 — первая версия 0.1.0: bounded NBT deduplication](001-initial-0.1.0.md)
- [002 — версия 0.2.0: pre-allocation NBT reuse, memory-effect report, WARN custom log и adaptive NBT map](002-memory-report-and-adaptive-map-0.2.0.md)
- [003 — версия 0.3.0: Memory Budget Governor, JVM/native telemetry, chunk-height diagnostics и safe cache pressure handling](003-memory-budget-governor-0.3.0.md)
- [004 — версия 0.4.0: on-demand JFR allocation profiler, bounded recordings и top allocation sites](004-jfr-allocation-profiler-0.4.0.md)
- [005 — версия 0.5.0: retained heap class census через JFR ObjectCountAfterGC](005-retained-heap-census-0.5.0.md)
- [006 — версия 0.6.0: GCHeapSummary trend, pairing Before/After по gcId](006-gc-heap-trend-0.6.0.md)\n- [007 — первое тестирование полного модпака 28.11.2026: показатели памяти и ошибка пустых JFR-файлов](007-first-runtime-test-and-jfr-failure.md)\n\nПодробный сырой отчёт тестирования: [tests/2026-11-28-first-modpack-runtime-test.md](../tests/2026-11-28-first-modpack-runtime-test.md).

Последняя выпущенная и проверенная CI версия: 0.7.0 (runtime JFR failure found)\nВ разработке: 0.7.1 (JFR export fix; CI pending)
Minecraft: 1.20.1 Fabric / Java 17
0.7.0 GitHub Actions run #22 / ID 46179917600: success; first user runtime test found both JFR outputs empty.\n0.7.1 GitHub Actions run #29 / ID 46182513044: failed compileJava due to literal escaped newlines in report-label code; corrected in later commits.\nLatest corrected source run #34 / ID 46182672151: in progress.
Runtime test в полном модпаке: pending
