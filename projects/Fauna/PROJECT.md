# Fauna- — Fix: Modpack Compatibility & Balance

- **Репозиторий:** [Mortylovelly/Fauna-](https://github.com/Mortylovelly/Fauna-)
- **Название мода:** Fix — Modpack Compatibility & Balance.
- **Mod ID:** `fix`.
- **Целевая линия:** Minecraft 1.20.1 / Fabric / Java 17 bytecode.
- **Подтверждённая ветка:** `main`.
- **Текущая версия исходников:** `0.4.13`.
- **Последний HEAD:** [`2427d98e726d035112badd199a7e8ec7250a85c7`](https://github.com/Mortylovelly/Fauna-/commit/ecadeb503f1e3d1eaaa3b2f6a472ae861088437d).
- **Последний Actions build:** [run 45036701275](https://github.com/Mortylovelly/Fauna-/actions/runs/45036701275), `completed / success` для exact HEAD.
- **Artifact:** `fix-build`, ID `14759399821`, не истёк на момент update 004.
- **Runtime:** проверка руд в созданном мире и серверный тест после 0.4.13 не подтверждены.

## Среда сборки

| Компонент | Значение |
|---|---|
| Minecraft | 1.20.1 |
| Yarn | 1.20.1+build.10 |
| Fabric Loader | 0.19.5 |
| Fabric API | 0.92.12+1.20.1 |
| Loom | 1.17.21 |
| Gradle в workflow | 9.5.0 |
| JDK в workflow | 21 |
| Java source/target/release | 17 |
| mod_version | 0.4.13 |

Runtime/bytecode target остаётся Java 17, но CI запускает Gradle/Loom на JDK 21.

## Что делает активная main

- Регистрирует встроенный resource pack `compat_fixes`.
- Если загружен Faunify, проверяет и восстанавливает отсутствующие default attributes для выбранных сущностей.
- Регистрирует правила удаления отдельных дублирующих natural-spawn entries между fauna-модами; сами entity registrations, spawn eggs, ручной summon и уже существующие сущности не удаляются.
- Содержит targeted compatibility loot-table data для YUNG's Cave Biomes / Cave Biomes Delight.
- Логирует наличие ряда модов модпака для диагностики.
- С версии 0.4.13 содержит Big Globe ore-generation compatibility data для алмазов, редстоуна, Create Zinc и Create Nuclear (Uranium, Lead, Autunite). Интеграция генерации BetterNether намеренно исключена: в текущем resource pack нет ссылок на блоки или биомы BetterNether.

## Биомы и генерация мира — важно

Текущая активная `main` не меняет распределение биомов или terrain. В её текущем дереве нет `BiomeDistributionFix.java` и `ChunkSectionBiomeMixin.java`; `fabric.mod.json` не подключает mixin config, а `fix.mixins.json` удалён. README говорит, что мод не меняет biome palettes, `/locate biome`, горы, шумы, terrain или world height.

Update 001 сохраняет историческое состояние на 2026-11-08, когда биомный алгоритм ещё был описан в main. Для текущего состояния использовать update 002.

В списке веток также есть `biome-diagnostics-0.4.1`, `biome-distribution-realism` и CI recovery branch. Они не проверялись и не являются подтверждёнными рабочими линиями; не открывать их для разработки без подтверждения владельца.

## Состав сборки

- Актуальный список модпака на 22 ноября 2026 года — **145 позиций**, полностью сохранён в [update 005](updates/005-current-modpack-145-files.md).
- Update 004 с 95 позициями остаётся историческим снимком от 19 ноября, а не текущим перечнем.
- Владелец может добавлять/удалять отдельные моды; не считать это автоматической сменой версии или полной заменой сборки.
- Порядок, написание, повторы и предупреждение о дубликате Fabric API сохранены по переданному перечню.
- В новом списке указаны кастомные установленные файлы: Fix 0.4.13, Minecraft AI Agent 0.3.20 и Seasonal Day Cycle 1.5.0-mc1.20.1.
- В update 003 отдельно описан исторический лог от 8 ноября с 292 загруженными модами. Не объединять тот лог с текущим списком из 145 файлов: это разные снимки и источники.

## Fauna: исторический runtime audit

В сохранённом 292-модовом логе 2026-11-08 подтверждены девять mob/fauna модов: Alex's Mobs Continued 2.2.2, Naturalist 5.0pre5, Wildlife 1.19.2-2.2, Critters and Companions 2.7.1, Faunify 1.3.3, Friends&Foes 3.0.9, Ecologics 2.2.7, Hybrid Birds 1.3.0 и YUNG's Cave Biomes 2.0.5. Naturalist Delight — аддон, не отдельный mob pack. Это исторический runtime audit, а не полный roster текущего списка из 145 файлов.

Важные ограничения текущего Fix, выявленные в update 003:
- `FaunaDeduplicator` удаляет только natural spawn entries.
- В коде неверный ID Ecologics Crab: указан `ecologics:crab`, реальная сущность — `ecologics:coconut_crab`.
- Общая функция dedup не проверяет наличие preferred entity до удаления duplicate spawn.
- Лог о регистрации dedup callback не доказывает фактическое удаление каждого вида.
- В логе 2026-11-11 подтверждена ошибка Faunify Beefly при работе с C2ME worker thread; Fix 0.4.12 в рамках ore-generation задачи не содержит threading/random patch.

Подробно: [003 — аудит fauna-модов и реальной работы Fix](updates/003-fauna-modpack-overlap-and-fix-runtime-audit.md).

## Команды и конфигурация

В текущем entrypoint/дереве не обнаружена регистрация slash-команд. Отдельный config-класс или config-файл не обнаружен.

## Ключевые исходники

- `FixMod.java` — инициализация resource pack, Faunify fix, fauna dedup и startup diagnostics.
- `FaunaDeduplicator.java` — выбранные правила удаления дублирующих natural spawns.
- `FaunifyAttributeFix.java` — восстановление отсутствующих default attributes для списка Faunify entities.
- `src/main/resources/resourcepacks/compat_fixes/` — встроенные compatibility data, включая новые ore-generation JSON.

## GitHub Actions

- HEAD SHA: `2427d98e726d035112badd199a7e8ec7250a85c7`.
- Commit: [Remove BetterNether worldgen compatibility](https://github.com/Mortylovelly/Fauna-/commit/2427d98e726d035112badd199a7e8ec7250a85c7), 2026-11-22.
- [Actions run 45036701275](https://github.com/Mortylovelly/Fauna-/actions/runs/45036701275): `completed / success`, exact HEAD.
- Artifact `fix-build`, ID `14759399821`, присутствует и не истёк.

## Текущее состояние

- Активная подтверждённая линия: Minecraft 1.20.1 Fabric, `main`.
- Активная версия исходников Fix: 0.4.13.
- Build 0.4.13 проходит на exact HEAD `2427d98`; CI использует JDK 21 при Java 17 bytecode target.
- Текущий список сборки: 145 позиций, update 005; update 004 — исторический снимок из 95 позиций.
- В 0.4.13 BetterNether worldgen compatibility удалена; Big Globe ore compatibility остаётся для алмазов, редстоуна, Create Zinc и Create Nuclear. Распределение руд ещё не проверялось в игре.
- Autunite deepslate replacement требует отдельной проверки/возможного дополнения.
- Runtime-аудит update 003 нашёл проблемы в fauna-dedup и Faunify+C2ME; не считать их исправленными изменениями 0.4.13.
- Для возвращения биомного алгоритма нужно сначала выбрать целевую feature-ветку вместе с владельцем.

## История

- [001 — Уточнение назначения репозитория и расположения биомного фикса](updates/001-biome-fix-repository.md) — историческое состояние на 2026-11-08.
- [002 — Текущее состояние Fix: биомный алгоритм отсутствует в main](updates/002-main-branch-worldgen-removal-and-current-build.md)
- [003 — Аудит fauna-модов и реальной работы Fix](updates/003-fauna-modpack-overlap-and-fix-runtime-audit.md)
- [004 — Состав модпака из 95 позиций и исправления генерации руд Big Globe](updates/004-current-modpack-and-bigglobe-ore-fixes.md) — исторический снимок от 19.11.2026.
- [005 — Актуальный список модпака: 145 файлов](updates/005-current-modpack-145-files.md)


## Отдельный Big Globe datapack — v16 от 30.11.2026 — ОТМЕНЁН

**Не устанавливать v16.** Диапазон алмазов 256–512 измеряется от поверхности, а не как абсолютный Y; при minY=-160 он не адаптирован к нашему миру и может полностью уходить под нижнюю границу на низких участках, а на высоких горах располагать алмазы слишком высоко. Обещание gold >= diamond не доказано. Ancient Debris gate 10% выбран без расчёта/измерений. Статическая проверка архива не заменяет runtime worldgen. См. исправленное предупреждение в update 006.

- Подготовлен пользовательский datapack `BigGlobe_VanillaPlus_1.20.1_v16_Nether512_Caves144_OreBalance.zip` на основе v15.
- Исправлены пустой underground lava-pocket tag, пропущенные Core/Deep Dark layer children, алмазный override Fix 0.4.13, redstone band, баланс основных Overworld ores, Ancient Debris selectors и плотность underground liquid pockets.
- Сохранены Big Globe 5.3.2, MC 1.20.1, Nether 512, Overworld -160..1504, выключенные surface lava lakes и molten cave weight 0.
- Архив: 22,773 bytes; SHA-256 `2ce5a34651ba363788f115b1737435178f313e960a72c0fb01abf451d88a5b91`; 53 JSON resources parsed, ZIP CRC passed, duplicate paths отсутствуют.
- Это отдельный datapack, не новая версия JAR Fix. Main Fix остаётся 0.4.13.
- **Статус: REJECTED / DO NOT INSTALL.** Runtime verification не выполнялась; значения ores и Ancient Debris не валидированы. Не использовать как рабочий datapack.
- Подробности и точный план проверки: [update 006 — Big Globe datapack v16](updates/006-bigglobe-datapack-v16-ore-and-cave-fixes.md).


## Big Globe VanillaPlus v17 — superseded iteration (30.11.2026)

- v17 is retained as a historical iteration documented in update 007.
- It changed Ancient Debris Y range, underground-pocket spacing and Core/Deep Dark layer children.
- The owner subsequently clarified that the current repair must preserve all non-target v15 worldgen settings and Ancient Debris Y sampling; v18 is the new clean rebuild from v15.
- Do not mix v17 and v18 in one world. Use v18 for the current test; v17 remains historical.
- Full historical details: [update 007 — v17](updates/007-bigglobe-datapack-v17-ore-balance-correction.md).

## Big Globe VanillaPlus v18 — REJECTED / DO NOT USE (01.12.2026)

- After installation, Minecraft reported that it could not process the datapack.
- The two custom Ancient Debris scripts put the required boolean return inside a `random.if` conditional and did not guarantee a return value when the random branch was skipped. Treat v18 as rejected.
- Historical settings and details: [update 008 — v18](updates/008-bigglobe-datapack-v18-ore-ancient-debris-pockets.md).

## Big Globe VanillaPlus v19 — superseded hotfix candidate (01.12.2026)

- v19 fixed the Ancient Debris script boolean-return issue found in v18, but its 25% selector gate did not sufficiently reduce Ancient Debris frequency according to the user's fresh-world test.
- v19 is retained as a historical version; do not run it alongside v20.
- Historical details: [update 009 — v19 hotfix](updates/009-bigglobe-datapack-v19-script-hotfix.md).

## Big Globe VanillaPlus v20 — current candidate, runtime test pending (01.12.2026)

- Rebuilt from v19; heights, dimension types, world preset/traits, bedrock, cave/shaft layers, pockets and surface-lava settings remain unchanged.
- All 8 vanilla Overworld ores now have lower chances; iron and gold additionally have substantially smaller average/max veins; diamonds are significantly rarer and smaller.
- Known Big Globe ores injected by Fix 0.4.13 are also overridden: Create Zinc, Create Nuclear Uranium, both Create Nuclear Lead feature entries and Create Nuclear Autunite.
- Ancient Debris selector gate is 1% per built-in attempt (down from 25% in v19); original Y selection and valid-Y bounds are unchanged.
- Archive: 24,954 bytes; SHA-256 `c9f4d5d798cab64aefe7227a12377f357c29b9c546918b1363516c3ec6338e51`; 62 entries; 61 JSON/metadata parsed; ZIP CRC passed; no duplicate paths.
- Runtime `/reload` and fresh-chunk generation have not been tested. v20 must be above `fix:compat_fixes` and only one of v18/v19/v20 should be enabled.
- Full audit: [update 010 — v20 ore density and Ancient Debris](updates/010-bigglobe-datapack-v20-ore-density-and-ancient-debris.md).
