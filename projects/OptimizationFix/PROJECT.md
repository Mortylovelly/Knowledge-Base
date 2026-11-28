# Optimization Fix

## Назначение

Отдельный Fabric-мод для снижения безопасно устранимых накладных расходов памяти и диагностики heap/native allocation pressure в большой пользовательской сборке без изменения игровых механик, worldgen, мобов, рендера или тиков.

## Целевая платформа

- Minecraft 1.20.1
- Fabric
- Java 17
- Fabric Loader 0.19.5
- Fabric API 0.92.12+1.20.1
- Yarn 1.20.1+build.10
- Gradle 8.12

Не менять target Minecraft/loader без прямого указания владельца.

## Репозиторий

- GitHub: https://github.com/Mortylovelly/Fix-test
- Branch: main
- Mod ID: optimizationfix
- Display name: Optimization Fix
- Current version: 0.7.1 (CI verified; full user-modpack JFR runtime verification pending)
- Previous documented 0.6.0 HEAD: a15a4e39264423cf8b5555d522b39edfe7796349\n- 0.7.0 runtime-tested jar: optimization-fix-0.7.0.jar; GitHub Actions run #22 / ID 46179917600 succeeded, but first full-modpack test found empty JFR outputs.\n- 0.7.1 source work: JFR exporter fallback, in-memory bounded recording, and Java 17 integration test. First CI attempt #29 / ID 46182513044 failed at compileJava because inserted report-label lines contained literal escaped newline characters; those syntax errors were corrected. Current source HEAD at this update: 57b350384c63ae67d9442b011824d124c7f5f211. Run #34 / ID 46182672151 compiled Java but failed the first integration test because the in-memory recording experiment produced no exportable data. This approach was discarded; disk-backed recording is retained and the test now emits explicit custom JFR events. Latest CI run #37 / ID 46182872988 is in progress; artifact is not yet verified.

## 0.7.1 — исправление сохранения JFR (в разработке)

Первый тест в полном пользовательском модпаке 28.11.2026 выявил блокирующую ошибку: оба режима профайлера стартовали, но создавали JFR файлы размером 0 байт. Анализатор падал на чтении RecordingFile с сообщением "Not a valid Flight Recorder file. File length is only 0 bytes." Это зафиксировано в отдельном подробном отчёте: [первый runtime-тест](tests/2026-11-28-first-modpack-runtime-test.md).

Изменения в исходниках 0.7.1:
- JFR recording остаётся disk-backed: проверка JDK показала, что in-memory Recording (setToDisk(false)) теряет данные после stop и не может быть экспортирован. Сохранён disk persistence с прежними ограничениями maxSize 128 MiB и maxAge.
- Перед остановкой и после остановки записываются state и repository size.
- Экспорт сначала вызывает Recording.dump; если файл отсутствует/пустой, выполняется fallback через Recording.getStream(null, null).
- Пустой результат удаляется и не передаётся в RecordingFile. При неудаче обоих способов выбрасывается IOException с подробными размерами и suppressed causes.
- Добавлен Java 17 JFR integration test с явно отправляемыми пользовательскими JFR событиями: экспортирует файл, проверяет ненулевой размер и читает события через RecordingFile.
- Stats больше не выводит устаревшие статические строки report version v0.3.0; выводится фактическая версия установленного mod jar.

Профиль по-прежнему ручной, с disk-backed repository, лимитом 128 MiB и ограничением длительности. Не следует переводить Recording в in-memory режим: JFR отбрасывает его данные после stop. Профилирование не предназначено для benchmark FPS/TPS.

Статус: CI для 0.7.1 должен быть успешным до выдачи JAR; даже успешный CI не заменяет повторный тест в полном модпаке. Не считать 0.7.1 выпущенной/проверенной, пока workflow и реальный JFR файл не подтверждены.

## 0.7.1 — результат CI и артефакт

- GitHub Actions run #37 / ID 46182872988: **success** для built source commit a013301eafc6640f8a501ba7f39da2ae5b4c087f.
- JDK 17 setup, Gradle compile, JUnit tests, remap/build и upload artifact: success.
- Artifact ID 15278546174, ZIP 103,873 bytes, SHA-256 6c079baf796ed6eeb05d90824c096c5d367b70231c71ba01bf6c4a87fcdc5c4c.
- Main JAR optimization-fix-0.7.1.jar, 75,549 bytes, SHA-256 ce7901d0e20795d18b06efda63401d2f15adeb2b83bbaf6f88d51ff95f8c384c.
- Sources JAR optimization-fix-0.7.1-sources.jar, 38,603 bytes, SHA-256 87edbfbf8f8a051a633af7b8799f7e6ad7b84f16f7df9b35fcef241c84959ac0.
- ZIP/JAR locally inspected. Metadata: id optimizationfix, version 0.7.1, Minecraft 1.20.1, Java >=17, Fabric API >=0.92.12+1.20.1. JfrRecordingExporter and JfrMemoryProfiler classes present.
- New JDK 17 JFR integration test passed: a bounded disk-backed recording with explicit custom events was exported and read back through RecordingFile.
- Full user modpack runtime test of 0.7.1: **pending**. The JFR fix is CI-tested but not yet proven in the user's game session.

## Первый runtime-тест полного модпака — 28.11.2026

Сырые данные и интерпретация: [подробный отчёт](tests/2026-11-28-first-modpack-runtime-test.md).

Зафиксировано из загруженного архива:
- Loaded jar: optimization-fix-0.7.0.jar.
- Allocation JFR и retained JFR оба имели размер 0 bytes; оба анализа завершились IOException в RecordingFile.initialize / JfrMemoryProfiler.analyze.
- Два stats snapshots: heap used 7.90 GiB и 8.35 GiB; max heap 12.97 GiB; physical RAM used 87.4–87.5%; free physical RAM 3.97–3.94 GiB.
- JVM process committed virtual memory 18.67–18.79 GiB; не является Windows Working Set/RSS.
- Approximate Java allocation rate 473.16–507.56 MiB/s; это HotSpot thread allocation counters, не class profiler.
- 159–160 live Java threads; G1; GC total 314–318 collections, 7,112–7,165 ms. В этих snapshots old-gen collection не отображалась; old gen used 7.06 GiB.
- Loaded chunks: Overworld 3,362; Nether 2,809; total 6,171; End and Big Globe hyperspace 0.
- Overworld minY=-160, maxYExclusive=1504, 104 sections/chunk. Nether minY=0, maxYExclusive=512, 32 sections/chunk.
- NBT string preFactoryHits / wrapperAllocationsAvoided 8,614,498; estimated duplicate object graph 789.27 MiB cumulative approximation, not measured RAM freed.
- ModernFix 5.25.2+mc1.20.1 enabled nbt_memory_usage=true; duplicate Optimization Fix compound key/map mixins correctly suppressed; corresponding counters remained 0.
- JVM UseStringDeduplication=false; NativeMemoryTracking=off.
- Detected: FerriteCore 6.0.1, C2ME 0.2.0+alpha.11.18, DistantHorizons 3.2.0-b, BigGlobe 5.3.2.

Не делать следующих выводов:
- +0.45 GiB heap за 32 секунды не доказывает memory leak.
- 87.5% physical RAM нельзя приписать Minecraft только по этим данным.
- loadedChunkSectionSlots — не точное число реально выделенных секций.
- NBT estimated bytes — не измеренная экономия текущего heap/RAM.
- JFR профили не содержат пригодных данных, поэтому top allocation classes/sites и retained class census неизвестны.

## Реализовано в 0.6.0 — GC Heap Usage Trend

### 1. История heap usage после GC

JFR-анализатор теперь обрабатывает `jdk.GCHeapSummary` с привязкой к `gcId`:
- собирает строки `Before GC` и `After GC` отдельно;
- связывает обе фазы только внутри одного и того же GC ID, не по соседству строк;
- хранит не более 128 последних GC ID;
- считает количество before/after записей и полных пар;
- выводит первое и последнее post-GC значение, знаковую дельту, минимум и максимум в ограниченном окне;
- функция доступна и в обычном allocation профиле, и в retained профиле.

Обработка выполняется при анализе .jfr в служебном worker thread. Никакого дополнительного постоянного мониторинга в server tick не добавлено.

### 2. Границы интерпретации

Отчёт показывает общий `heapUsed` после конкретных сборок GC, а не только old-generation и не чистый old-gen live set. Молодые, смешанные и полные сборки могут давать различные уровни post-GC heap usage. Поэтому дельта первого и последнего значения в одном коротком профиле не доказывает утечку памяти. Сравнивать только повторные профили при одинаковом мире, нагрузке, маршруте, времени и конфигурации.

Профайлер не вызывает GC, не выгружает чанки, не меняет настройки JVM или мир.

### 3. Проверка

Добавлен `GcHeapTrendTest`:
- pairing перемешанных before/after событий по GC ID;
- сохранение неполных GC пар без смешивания разных коллекций;
- ограничение 128 последних GC ID;
- пропуск некорректных ID, значений и неизвестных фаз.

Проверка наличия JFR-событий в Java 17 дополнена `jdk.GCHeapSummary`. GitHub Actions run #15 / ID `46179181658` завершился **success** для exact commit `a15a4e39264423cf8b5555d522b39edfe7796349`; JDK 17 setup, Gradle build, JUnit tests и upload artifact прошли успешно.

## Реализовано в 0.5.0 — Retained Heap Class Census

### 1. Отдельный режим анализа живого набора объектов

Команда (permission level 2):
- `/optimizationfix profile retained` — 60 секунд по умолчанию;
- `/optimizationfix profile retained 45` — длительность от 15 до 90 секунд;
- `/optimizationfix profile status` — проверить состояние;
- `/optimizationfix profile stop` — остановить досрочно.

Режим сохраняет allocation/GC события 0.4.0 и дополнительно включает `jdk.ObjectCountAfterGC`. Это подробное JFR событие класса GC/Detailed, выключенное в стандартных настройках JFR. Оно выдаёт для каждого класса число экземпляров и суммарный размер после реальной сборки мусора.

Пределы режима:
- максимум 90 секунд;
- JFR repository maxSize 128 MiB;
- maxAge duration + 15 seconds;
- последние пять завершённых профилей хранятся на диске.

Профиль retained запускается только вручную. Событие может добавить CPU/GC pause overhead, поэтому короткая сессия не предназначена для измерения FPS/TPS.

### 2. Что делает анализатор

- потоково читает JFR file вне server tick;
- считает строки ObjectCountAfterGC;
- выбирает последний записанный GC id;
- хранит только class groups этого последнего GC id, а не суммирует объекты с нескольких сборок;
- ограничивает агрегацию 4096 группами классов;
- выдаёт суммарные экземпляры/байты в последнем snapshot;
- выводит top классов по байтам и по количеству instances.

Если во время профиля не случилось подходящего GC или JVM не выдала census, отчёт пишет об отсутствии снимка. Никакой `System.gc()` не вызывается ради заполнения отчёта.

Census включает классы всего JVM процесса: Minecraft, Fabric, моды и библиотеки. Он не распределяет память по Mod ID и не определяет, какой мод держит reference на объект. Большое число объектов класса не доказывает утечку.

Это snapshot class histogram после настоящего GC, не GC-root/path-to-reference leak analysis. Heap dump, `OldObjectSample` и GC-root path в этой версии по-прежнему не включены.

### 3. Проверка и тесты

Добавлены unit tests для:
- замены snapshot на более новый GC id;
- игнорирования строк от старого GC id;
- корректной агрегации и защиты от long overflow;
- наличия JFR-событий `jdk.ObjectAllocationSample` и `jdk.ObjectCountAfterGC` в Java 17 runtime.

## Реализовано в 0.4.0 — JFR Allocation Profiler

### 1. Короткие профили по запросу

JFR-профайлер выключен по умолчанию. Запускать его может оператор с permission level 2:
- `/optimizationfix profile start` — 60 секунд;
- `/optimizationfix profile start 90` — заданная длительность от 15 до 180 секунд;
- `/optimizationfix profile status` — состояние и оставшееся время;
- `/optimizationfix profile stop` — досрочно остановить запись;
- `/optimizationfix profile` — показать состояние.

JFR recording ограничен:
- временем профиля максимум 180 секунд;
- disk repository max size 128 MiB;
- max age около длительности + 15 секунд;
- хранятся последние пять завершённых `.jfr`-файлов.

Включённые события:
- `jdk.ObjectAllocationSample` со stack trace и throttle 150 samples/s;
- `jdk.GarbageCollection`;
- `jdk.GCHeapSummary`;
- `jdk.ThreadAllocationStatistics` раз в секунду.

### 2. Анализ .jfr

После остановки файл записывается в `logs/optimizationfix/profiles`, рядом создаётся текстовый отчёт. Потоковое чтение/агрегация запускается в отдельном служебном worker thread, не в server tick.

Итог включает:
- количество allocation samples;
- суммарный JFR sample weight по классам объектов;
- top allocation sites по первому frame вне JDK;
- количество GC, суммарную длительность и максимальную паузу;
- GCHeapSummary Before/After snapshots, связанные по одному GC ID; первое/последнее post-GC значение, знаковая дельта, минимум/максимум за ограниченное окно;
- количество ThreadAllocationStatistics events.

**Критичная интерпретация:** `ObjectAllocationSample.weight` — статистический вес выборки, представляющий allocation pressure, а не точная запись каждого `new`, не retained heap и не объём объектов, всё ещё живых в памяти. Сравнивать распределение/горячие стеки, а не выдавать его за точную сумму удерживаемой RAM. Профиль со stack traces имеет overhead, поэтому не измерять по нему FPS/TPS.

Не включены heap dump, OldObjectSample и трассировка GC roots. Для подозрения на утечку это отдельное, более тяжёлое расследование; пока не активируем его автоматически.

### 3. Сохранение и анализ

Пути:
- `logs/optimizationfix/profiles/optimizationfix-*.jfr`
- `logs/optimizationfix/profiles/optimizationfix-*.txt`
- сводка также дописывается в `logs/minecraft-ai-agent/custom/latest.log` с WARN marker `[OPTIMIZATIONFIX-JFR]`.

При завершении записи по времени или остановке сервера профайлер также закрывает запись. JFR file и summary ограничены по размеру/числу сохранённых профилей.

## Реализовано в 0.3.0 — Memory Budget Governor

### 1. Периодическая телеметрия памяти

MemoryBudgetGovernor регистрируется через Fabric `ServerTickEvents.END_SERVER_TICK` и по умолчанию делает снимок раз в 200 server ticks (~10 секунд).

Снимок включает:
- JVM heap used / committed / max и процент от max;
- отдельные MemoryPoolMXBean: young/old generation, Metaspace, Code Cache и прочие доступные пулы;
- NIO direct и mapped BufferPoolMXBean;
- total/free физической RAM через OperatingSystemMXBean;
- JVM process committed virtual memory и process CPU load (если JVM/OS предоставляет их);
- количество живых Java-потоков, GC count/time;
- примерную скорость аллокаций по HotSpot ThreadMXBean per-thread allocation counters;
- измерения: loaded chunks, vanilla ServerChunkManager pending tasks, minY/maxY exclusive, число вертикальных секций;
- версии ModernFix, FerriteCore, C2ME, Distant Horizons и Big Globe, если установлены.

Thread allocation tracking включён в конфиге по умолчанию и активирует доступные HotSpot counters. Сумма считается по живым потокам; если поток завершился между замерами, дельта может быть занижена. Это не allocation profiler и не показывает классы/stack traces.

### 2. Memory pressure policy и безопасная реакция

Дефолты: WARN при 85% max heap, CRITICAL при 92%, повторное взведение действия при падении до 80%.

При первом CRITICAL-снимке в одном pressure episode опционально очищаются только bounded weak-value lookup indexes самого Optimization Fix. NBT values, мир, сущности, чанки и сохранения не модифицируются. Поскольку значения интернеров слабые, освобождается только метадата индексов; это ограниченный safety valve, а не способ высвободить гигабайты heap. После очистки индекс заново наполняется и временно даёт меньше dedup hits.

Governor не вызывает `System.gc()`, не выгружает чанки/сущности, не меняет view/simulation distance, не меняет высоту измерений и не трогает кэши/очереди других модов.

### 3. Диагностика высоких измерений и очередей

Для каждого ServerWorld выводятся:
- loadedChunks;
- ServerChunkManager pendingTasks;
- bottomY и topY exclusive;
- verticalSectionsPerChunk;
- loadedChunkSectionSlots = loadedChunks × verticalSectionsPerChunk.

Последнее поле — потенциальный диапазон секций в загруженных чанках, а не точное число непустых/реально выделенных секций.

Граница интеграции:
- Vanilla ServerChunkManager pendingTasks не включает гарантированно все приватные очереди C2ME. В отчёте счётчик так и обозначен, C2ME внутреннюю очередь не изменяет.
- Внутренний LOD cache Distant Horizons не очищается/не измеряется через неподтверждённый API. Мод лишь определяет наличие и версию DH.
- Никакой автоподстройки worldgen, загрузки чанков, height limits или DH LOD не выполняется.

### 4. Новые команды

- `/optimizationfix stats` — свежий NBT + memory budget snapshot; обычный WARN log и тот же `logs/minecraft-ai-agent/custom/latest.log`.
- `/optimizationfix trim` — вручную очищает только собственные weak lookup indexes; запись также идёт в custom RAM log.
- `/optimizationfix profile start [15-180]` / `stop` / `status` — короткая запись JFR и сводка по аллокациям/GC.
- `/optimizationfix profile retained [15-90]` — дополнительно class count/bytes после реального GC.
- `/optimizationfix reload` — перечитывает governor/NBT config, Mixin-решение по ModernFix остаётся startup-only.

### 5. Конфигурация 0.3.0

Добавлены:
- `governor.enabled=true`
- `governor.interval_ticks=200`
- `governor.heap_warn_percent=0.85`
- `governor.heap_critical_percent=0.92`
- `governor.heap_rearm_percent=0.80`
- `governor.trim_own_caches_on_critical=true`
- `telemetry.track_thread_allocations=true`

Конфиг мигрирует на version 3 без изменения target 1.20.1 / Fabric / Java 17.

## Реализовано в 0.2.0

### 1. NBT String pre-allocation deduplication

Mixin к NbtString.of(String) сначала проверяет bounded weak-value interner на HEAD метода. Если уже существует равный живой NbtString, он возвращается до вызова ванильного конструктора NBT-обёртки. При cache miss ванильный объект индексируется на RETURN; при конкурентной вставке возвращается канонический объект.

- preFactoryHits / wrapperAllocationsAvoided — точное число случаев, когда повторная NBT-обёртка не создавалась.
- Входной String уже существует до вызова фабрики; его предварительное выделение не отменяется.
- Строки сравниваются полностью, hash collision не объединяет различные значения.

### 2. Bounded weak-value interners

Отдельные ограниченные Guava-кэши для NbtString и ключей NbtCompound:
- максимум 4096 hash entries на кэш по умолчанию;
- weak values, без бессрочного удерживания NBT-объектов;
- лимит индексируемой строки по умолчанию 128 символов;
- коллизии hashCode приводят к пропуску индексирования, а не к неверному объединению значений;
- счётчики lookup/hit/miss/index/reuse/collision/skipped/live entries/cleared weak references.

### 3. Адаптивная карта NBT Compound — включена в конфиге

experimental.compact_compound_maps=true включена по умолчанию и выставляется true при миграции старого конфига 0.1.0.

- Новый NbtCompound сначала использует fastutil array-backed map.
- До 8 различных ключей хранение остаётся компактным.
- При вставке 9-го различного ключа происходит одноразовое продвижение в fastutil open-addressing hash map.
- Это уменьшает накладные расходы малых Compound, но не оставляет крупные Compound с линейным поиском.
- Счётчики: созданные компактные карты и число promoted-to-hash-map.

### 4. Автоматическая совместимость с ModernFix

В текущем списке модпака (снимок 145 файлов от 22.11.2026) указан ModernFix 5.25.2.

ModernFix patch mixin.perf.nbt_memory_usage уже дедуплицирует имена ключей Compound и использует array map для очень маленьких NBT Compound. Это пересечение напрямую подтверждено документацией ModernFix.

Optimization Fix проверяет config/modernfix-mixins.properties:
- если ModernFix отсутствует — собственные Compound key/map Mixin разрешены;
- если mixin.perf.nbt_memory_usage=true или параметр отсутствует (default) — собственные NbtCompoundMixin и NbtCompoundStorageMixin подавляются;
- если параметр явно false — собственные функции доступны;
- если конфиг не удаётся прочитать — fail-safe: дублирующие Compound Mixin подавляются.

Проверка кэшируется на старте, потому что решения Mixin нельзя безопасно переключать командой reload. До завершения загрузки конфига Compound-функции также fail-closed (false). Независимый NbtString value interner остаётся включённым.

### 5. Измерение эффективности и логирование

Команда (permission level 2): /optimizationfix stats

Команда выводит отчёт в чат и обычный лог Minecraft с маркером [OPTIMIZATIONFIX-STATS] и уровнем WARN. Дополнительно каждая строка попадает в кастомный RAM-лог Minecraft AI Agent:

logs/minecraft-ai-agent/custom/latest.log

Формат кастомной строки: [timestamp] [WARN] [OPTIMIZATIONFIX-STATS] [CUSTOM]. Архив ротируется на 4 MiB в latest.log.1 и latest.log.2, по схеме custom-log каталога AI Agent.

Отчёт включает:
- exact count NbtString wrappers avoided by pre-factory hits;
- cumulative estimated duplicate object-graph bytes not retained;
- NBT string/key interner lookup and collision statistics;
- adaptive map creation and promotion counts;
- effective and configured enable/disable state of each Optimization Fix feature;
- ModernFix detected / nbt_memory_usage status and compatibility reason;
- JVM heap used/committed/max, old generation, GC counts/time, collector names;
- UseStringDeduplication JVM flag and HotSpot layout assumptions.

Граница измерения: байтовая оценка — приблизительная верхняя оценка размера дублируемого объектного графа (UTF-16 payload estimate), а не прямое измерение свободной RAM, не текущая разница heap и не гарантия фактической очистки GC. Heap/GC — моментальный снимок на время команды. Мод не вызывает принудительный GC.

### 6. JVM-level string dedup hint

Если отчёт показывает G1 и UseStringDeduplication=false, дополнительный необязательный Java 17 launcher flag: -XX:+UseStringDeduplication

В Java 17 этот флаг выключен по умолчанию и требует G1. Не включать вслепую: сравнить heap/GC на одинаковом сценарии.

## Команды и конфигурация

- /optimizationfix stats — подробный NBT + Memory Budget Governor отчёт в chat, WARN log и AI Agent custom RAM log.
- /optimizationfix trim — очистить собственные bounded weak lookup indexes.
- /optimizationfix reload — перечитать конфиг и пересоздать interners; governor применяет настройки сразу, ModernFix Mixin compatibility остаётся startup-only.
- Config: config/optimizationfix.properties, config.version=3.
- Default options дополнительно: governor.enabled=true, interval_ticks=200, heap_warn=0.85, heap_critical=0.92, heap_rearm=0.80, trim_own_caches_on_critical=true, track_thread_allocations=true.

## Аудит существующего модпака и пересечения

Проверен сохранённый список из 145 файлов от 22 ноября 2026 года в Knowledge-Base, Fauna update 005. Это датированный снимок владельца, не live-скан папки mods на 28 ноября.

Ключевые уже установленные оптимизационные моды:
- FerriteCore 6.0.1
- ModernFix 5.25.2
- MemoryLeakFix 1.1.5
- BadOptimizations 2.4.1
- Lithium 0.11.4
- C2ME alpha.11.18
- Noisium 2.3.0
- ServerCore 1.5.2
- VMP beta.7.102
- Krypton 0.2.3
- Alternate Current 1.9.0
- Distant Horizons 3.2.0-b

Также присутствуют Sodium 0.5.13, Iris 1.7.6, Big Globe 5.3.2, Create и аддоны, существа, worldgen и YUNG's structures.

Пересечения, которые нужно уважать:
- ModernFix mixin.perf.nbt_memory_usage — прямое пересечение с Compound key dedup и compact-map storage; автоматически подавляется при активном ModernFix patch.
- FerriteCore имеет свои оптимизации blockstate/model maps и ряда структур памяти; не копировать эти функции.
- MemoryLeakFix исправляет конкретные lifecycle/reference leak cases; не заменять ими собственную логику dedup.
- Не дублировать функции Lithium, C2ME, Noisium, ServerCore, VMP и других установленных оптимизационных модов без отдельного подтверждённого пробела.
- Ванильные numeric NBT scalar types уже используют собственные кэши; Optimization Fix не добавляет дублирующую числовую пуллинг-систему.

## Сравнение с игровыми движками

Публичные комментарии разработчиков GTA VI описывают масштабную переработку LOD, распараллеливание систем и приоритизацию streaming ради работы в ограниченной памяти. Это engine-level asset/world streaming, которое нельзя прямо переносить в Java/Fabric мод как универсальный RAM-патч. Для Optimization Fix применены переносимые принципы: не удерживать объекты сильными ссылками бессрочно, переиспользовать повторяющиеся immutable values до создания wrapper, хранить малые структуры компактно и переходить к hash lookup для больших. Не заявлять, что это эквивалент движку Rockstar.

## Сборка и артефакт 0.6.0

- GitHub Actions run #15 / ID 46179181658: **success** для exact HEAD `a15a4e39264423cf8b5555d522b39edfe7796349`.
- JDK 17 setup, `./gradlew build --no-daemon`, JUnit tests и artifact upload: success; workflow log завершился строкой BUILD SUCCESSFUL.
- Artifact ID 15276872650; ZIP `optimization-fix-0.6.0-artifact.zip`, 97,287 bytes, SHA256 `262fad5c655b8645e48119cc3fa76afb943dd61c7a59525b821a7f746fb0f0fd`.
- Main JAR `optimization-fix-0.6.0.jar`, 70,387 bytes, SHA256 `accd616e9dca7dc91d9d395fc9c9e73a57c01844110f0fa23433885801db2e35`.
- Sources JAR `optimization-fix-0.6.0-sources.jar`, 36,604 bytes, SHA256 `fa6637248fb5635187ddb6c8b8931b4085f8b159f08240c1d97d91ec273473d3`.
- ZIP downloaded and locally inspected. JAR metadata verified: id `optimizationfix`, version `0.6.0`, Minecraft `1.20.1`, Java `>=17`, Fabric API `>=0.92.12+1.20.1`; `GcHeapTrend` and updated `JfrMemoryProfiler` classes present.
- CI/tests success; real start in the full user modpack and live JFR capture remain pending.

## Сборка и артефакт 0.5.0

- GitHub Actions run #14 / ID 46178610272: **success** для exact HEAD `d154e76da67afbfe2506ec9c71e62e1884124276`.
- JDK 17, Gradle build, JUnit tests, JFR event availability test и artifact upload: success.
- Artifact ID 15276058901; ZIP `optimization-fix-0.5.0-artifact.zip`, 91,687 bytes, SHA256 `d950c3c52a8d15b750a881f70ee176e31513253e00e5e1401a21ed3c654f7a44`.
- Main JAR `optimization-fix-0.5.0.jar`, 66,123 bytes, SHA256 `401728fde5006fad012cb763a278bead3afffd961ffeee1b7edb8494c449dbf4`.
- Sources JAR `optimization-fix-0.5.0-sources.jar`, 34,843 bytes, SHA256 `30ba7aba1f5701e1237b072281a11eec33cfe5777b7253f11e6a2efa2071aff0`.
- ZIP и JAR скачаны и проверены локально. Metadata: id=optimizationfix, version=0.5.0, Minecraft 1.20.1, Java >=17, Fabric API >=0.92.12+1.20.1. Новые классы JFR profiler/ClassCensusSnapshot и команды присутствуют.
- CI/unit tests successful. Реальное профилирование в полном пользовательском модпаке и in-game совместимость остаются pending.

## Сборка и артефакт 0.4.0

- GitHub Actions run #13 / ID 46177975840: **success** для exact HEAD `593103d924482fc687a7a07f39108879fc2dd5e5`.
- JDK 17, Gradle build, JUnit tests и upload artifact: success.
- Artifact ID 15276930103; ZIP `optimization-fix-0.4.0-artifact.zip`, 85,362 bytes, SHA256 `00a1f9bbc98b3159ff2059d90519eea53d0689ed2f98b26b4f2ca0586f9769ec`.
- Main JAR `optimization-fix-0.4.0.jar`, 61,506 bytes, SHA256 `86d696ff431f9171d1f11133cdec648680ddb26513cb68241a84c035b370dbf3`.
- Sources JAR `optimization-fix-0.4.0-sources.jar`, 32,623 bytes, SHA256 `268aad7de34df862df445f2c314a4a9eefe32bd7ae533498a303f6877cb04273`.
- ZIP and JAR were downloaded and inspected locally. JAR metadata: id=optimizationfix, version=0.4.0, Minecraft 1.20.1, Java >=17, Fabric API >=0.92.12+1.20.1. Confirmed JFR profiler, bounded counter, Governor and command classes are packaged.
- CI/unit tests passed. Actual JFR recording inside the user's complete modpack and live compatibility test remain pending.

## Сборка и артефакт 0.2.0

- GitHub Actions run #11 / ID 46175808662: success для exact HEAD ea5118ab3240e78458f399a96279308e7200c982.
- Build, JUnit tests, adaptive-map tests и artifact upload successful.
- Artifact ID 15274819734, ZIP optimization-fix-1.20.1, 44,949 bytes, SHA256 56f1e9becfaf8dd7195b5fd4680ba6435c12b46d3f884fab4e037fa6eb504616.
- JAR: optimization-fix-0.2.0.jar, 33,515 bytes, SHA256 982f3cf5a173d5bb1321cae6e2f5b0926b11253890ac79351d5fed837572f734.
- ZIP contains remapped JAR and sources JAR. Fabric metadata verified as Minecraft 1.20.1 / Java >=17 / Fabric API >=0.92.12+1.20.1; expected Mixin config, plugin and classes are present.
- CI/unit tests passed. In-game startup and full modpack runtime tests are pending.

## Сборка и артефакт 0.3.0

- GitHub Actions run #12 / ID 46177383315: **success** для exact HEAD `d0c1ff4b9efa9d9ebfcb70f837a88ee968c861f4`.
- Checkout, JDK 17, Gradle build + JUnit tests, artifact upload: successful.
- Artifact ID 15276211763, ZIP `optimization-fix-0.3.0-artifact.zip`, 65,451 bytes, SHA256 `838d1265b84e575aa7d4eaeb0f9b76d2c764b84c43d020b25390f1b13f04276b`.
- Main JAR `optimization-fix-0.3.0.jar`, 47,629 bytes, SHA256 `b90201f16bf1eadff2d6a0448a5fcfbab525969ab556c3e829309973ffc004dd`.
- Sources JAR `optimization-fix-0.3.0-sources.jar`, 26,043 bytes.
- JAR metadata checked: mod ID optimizationfix, version 0.3.0, Minecraft 1.20.1, Java >=17, Fabric API >=0.92.12+1.20.1. New Governor/policy/command classes are present.
- CI and unit tests passed. In-game startup and the complete user modpack runtime test remain pending; do not claim measured RAM savings before A/B tests.

## Следующий этап

1. Установить 0.6.0 на отдельном тестовом профиле Minecraft 1.20.1 Fabric, удалить предыдущий Optimization Fix JAR и не держать две версии одного Mod ID.
2. Проверить startup, Mixin application и обычную игру с текущим ModernFix 5.25.2 и остальными модами.
3. Выполнить `/optimizationfix stats`, проверить обычный WARN log и AI Agent custom RAM log.
4. Для allocation-профиля выполнить `/optimizationfix profile start 60`; для class census — `/optimizationfix profile retained 60`. В обоих отчётах теперь есть GCHeapSummary trend, если во время записи были GC events.
5. Не вызывать System.gc() специально. Дождаться нормальной игровой активности и завершения профиля.
6. Забрать .jfr и .txt из logs/optimizationfix/profiles, отправить вместе с logs/latest.log и кастомным RAM log для анализа.
7. Сравнивать post-GC heap usage только при сопоставимой нагрузке и GC-паттерне. Общий heapUsed после молодых/смешанных/полных GC не является old-generation-only live set; одиночная положительная дельта не доказывает утечку.
8. Сопоставлять allocation top, retained class census, post-GC heap trend, GC pauses, native/direct memory, loaded chunks и Xmx; не смешивать эти величины и не заявлять измеренное снижение RAM без A/B теста.
9. Полный runtime-тест всей пользовательской сборки и реальное поведение JFR внутри игрового процесса остаются pending до проверки на стороне владельца. CI success не доказывает in-game совместимость.
