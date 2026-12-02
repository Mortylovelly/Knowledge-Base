# Fauna- — Fix: Modpack Compatibility & Balance

- **Репозиторий:** [Mortylovelly/Fauna-](https://github.com/Mortylovelly/Fauna-)
- **Название мода:** Fix — Modpack Compatibility & Balance.
- **Mod ID:** `fix`.
- **Целевая линия:** Minecraft 1.20.1 / Fabric / Java 17 bytecode.
- **Подтверждённая ветка:** `main`.
- **Текущая версия исходников:** `0.4.24`.
- **Последний HEAD:** [`c344ce88385aa954e5376e16492e4dfae32b6305`](https://github.com/Mortylovelly/Fauna-/commit/c344ce88385aa954e5376e16492e4dfae32b6305).
- **Последний подтверждённый Actions build:** [run 46926718096](https://github.com/Mortylovelly/Fauna-/actions/runs/46926718096), `completed / success` для exact HEAD Fix 0.4.23; для HEAD 0.4.24 новый Actions run пока не появился.
- **Последний CI Artifact:** `fix-build`, ID `15631830297` — успешная сборка Fix 0.4.23; использована как база для resource-only обновления 0.4.24.
- **Runtime:** компиляция и статическая проверка JAR подтверждены; генерация руд в новых чанках в игре/на сервере ещё не проверена.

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
| mod_version | 0.4.24 |

Runtime/bytecode target остаётся Java 17, но CI запускает Gradle/Loom на JDK 21.

## Что делает активная main

- Регистрирует встроенный resource pack `compat_fixes`.
- Если загружен Faunify, проверяет и восстанавливает отсутствующие default attributes для выбранных сущностей.
- Регистрирует правила удаления отдельных дублирующих natural-spawn entries между fauna-модами; сами entity registrations, spawn eggs, ручной summon и уже существующие сущности не удаляются.
- Содержит targeted compatibility loot-table data для YUNG's Cave Biomes / Cave Biomes Delight.
- Логирует наличие ряда модов модпака для диагностики.
- В версии 0.4.24 встроенный ALWAYS_ENABLED resource pack `compat_fixes` по-прежнему содержит overrides 8 ванильных Overworld-руд, 5 проходов Create/Create Nuclear, 4 Nether gold/quartz, 2 Nether sulfur, 7 End-island руд и 2 селектора Ancient Debris. Ore-тег `bigglobe:overworld/ores` остаётся additive (`replace:false`), vanilla список не удаляется. Исторический баланс: в 0.4.17 исправлен верхний cutoff глубины; в 0.4.18 снижены шансы; в 0.4.19 изменены радиусы; в 0.4.20 coal/iron chance повышен до ×0.82 и diamond — до ×1.05; в 0.4.21 diamond повышен до ×1.15, Lapis-сферы уменьшены; в 0.4.22 добавлены плавные fade-in для порогов глубины и временно снято ограничение Overworld Lapis по океанам/рекам. В 0.4.23 это ограничение Lapis восстановлено, но fade-in 0–32 и множитель ×0.80 сохранены; радиус Overworld Lapis остаётся 2.0/5.5/3.0. Алмазы переведены с локальной глубины на абсолютную Y-кривую: шанс начинается с нуля на Y=-70, плавно нарастает через Y=-86 и увеличивается до максимума 0.0688275 у нижней границы Y=-150; отдельная sky-island diamond feature также ограничена Y<=-70. Create Nuclear Uranium перенесён в диапазон -150..-70 с плавным треугольным профилем и максимумом 0.72 на Y=-130..-90. В 0.4.24 для Ancient Debris обычный full-height random-Y selector сохраняет шанс 5%, а отдельный under-lava selector снижен до 0.05%, чтобы не переуплотнять нижние уровни при более коротком диапазоне Y. Остальные ore chance curves, радиусы, биомы и высоты мира не менялись. Emerald по-прежнему умножается на `hilliness`; Overworld Redstone radius 1.9/6.2/2.8, End-island Redstone 2.3/7.2/3.2. Интеграция BetterNether намеренно исключена.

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

- HEAD SHA: `c344ce88385aa954e5376e16492e4dfae32b6305`.
- Commit: [Reduce Nether under-lava Ancient Debris attempts](https://github.com/Mortylovelly/Fauna-/commit/c344ce88385aa954e5376e16492e4dfae32b6305), 2026-12-02.
- Последний подтверждённый build: [Actions run 46926718096](https://github.com/Mortylovelly/Fauna-/actions/runs/46926718096), `completed / success` для exact source commit 0.4.23 (`f212541906136775cd46b90699f3111515a271bb`).
- Artifact `fix-build`, ID `15631830297`, содержит production `Fix.jar` 134,940 bytes; SHA-256 `0c2e0c9c022c0ed229a1a905e5991e0be75956050ab25805d2462651c7b4057d`.
- Для source HEAD 0.4.24 Actions run пока не найден; `Fix-0.4.24.jar` подготовлен как resource-only patch от точного CI artifact 0.4.23. В JAR заменены только under-lava Ancient Debris JSON и `fabric.mod.json` version.
- Статическая проверка 0.4.24: 336 ZIP entries, 298 JSON parsed, ZIP CRC OK, `fabric.mod.json` подтверждает `fix 0.4.24` и Minecraft `1.20.1`; обычный selector gate 5%, under-lava gate 0.05%.
- Реальная плотность Ancient Debris в новых чанках ещё не проверена.

## Текущее состояние

- Активная подтверждённая линия: Minecraft 1.20.1 Fabric, `main`.
- Активная версия исходников Fix: 0.4.24.
- Последний успешный CI build — Fix 0.4.23 на exact HEAD `f212541906136775cd46b90699f3111515a271bb`; Actions run 46926718096 завершился `success`, CI использует JDK 21 при Java 17 bytecode target. Для текущего HEAD 0.4.24 run пока не найден.
- Текущий список сборки: 145 позиций, update 005; update 004 — исторический снимок из 95 позиций.
- В 0.4.24 полный баланс spherical Big Globe ore features остаётся в ресурс-паке Fix. База 0.4.20 сохранена: coal/iron chance ×0.82, diamond ×1.15, Create/Create Nuclear chance restored, кроме нового Y-профиля урана. Lapis в Overworld снова ограничен океанским дном и реками; плавный fade-in 0–32, множитель ×0.80 и radius 2.0/5.5/3.0 сохранены. Алмазы Overworld используют абсолютную высоту: нулевой шанс выше Y=-70, плавный вход -70..-86, рост до максимума 0.0688275 к Y=-150; отдельный sky-island diamond feature также не генерирует выше Y=-70. Uranium получает плавный треугольный профиль от Y=-150 до -70 с максимумом 0.72 на Y=-130..-90. Ancient Debris: full-height random-Y selector остаётся 5%; короткий under-lava selector имеет chance 0.05% вместо 5%, его исходные границы и форма распределения сохранены. Остальные руды, биомы, высоты мира и datapack v23 не изменялись.
- Для руд, чьи шансы по-прежнему зависят от глубины ниже приблизительной поверхности, верхний cutoff остаётся plateau на последнем настроенном значении. Diamond — отдельное исключение с абсолютной Y-кривой -70..-150.
- В промежуточной версии 0.4.22 Overworld Lapis был разрешён и под обычной сушей; в 0.4.23 исходное ocean/river-only условие восстановлено, fade-in глубины 0–32 сохранён. End-island Lapis сохраняет собственную surface/skyland eligibility. Emerald по-прежнему зависит от hilliness. Create Zinc, Lead и Autunite сохраняют исходные абсолютные Y bands; Uranium в 0.4.23 перенесён в Y=-150..-70.
- Первый выданный JAR Fix 0.4.23 был resource-only патчем успешного CI artifact 0.4.22: 129,571 bytes, SHA-256 `156dc995fcdcb1eb933df7392b513d764e500d45b90353163e64cbe0ee7a5d5e`. Позднее GitHub Actions подтвердил точный source commit 0.4.23: run 46926718096, artifact 15631830297; его production Fix.jar — 134,940 bytes, SHA-256 `0c2e0c9c022c0ed229a1a905e5991e0be75956050ab25805d2462651c7b4057d`. Fix 0.4.24 patched от этого exact CI JAR, без Java-изменений: 336 ZIP entries, 298 JSON parsed, CRC OK, только два распакованных файла отличаются (under-lava Ancient Debris JSON и `fabric.mod.json`). Реальная генерация в игре/на сервере ещё не проверена.
- Autunite deepslate replacement требует отдельной проверки/возможного дополнения.
- Runtime-аудит update 003 нашёл проблемы в fauna-dedup и Faunify+C2ME; не считать их исправленными изменениями 0.4.13.
- Для возвращения биомного алгоритма нужно сначала выбрать целевую feature-ветку вместе с владельцем.

## История

- [001 — Уточнение назначения репозитория и расположения биомного фикса](updates/001-biome-fix-repository.md) — историческое состояние на 2026-11-08.
- [002 — Текущее состояние Fix: биомный алгоритм отсутствует в main](updates/002-main-branch-worldgen-removal-and-current-build.md)
- [003 — Аудит fauna-модов и реальной работы Fix](updates/003-fauna-modpack-overlap-and-fix-runtime-audit.md)
- [004 — Состав модпака из 95 позиций и исправления генерации руд Big Globe](updates/004-current-modpack-and-bigglobe-ore-fixes.md) — исторический снимок от 19.11.2026.
- [005 — Актуальный список модпака: 145 файлов](updates/005-current-modpack-145-files.md)
- [012 — Fix 0.4.16: перенос всего баланса руд в мод и Big Globe v23 без ore overrides](updates/012-fix-0.4.16-ore-migration-and-bigglobe-v23-nonore-datapack.md)
- [013 — Fix 0.4.17: исправление cutoff глубины руд под высокими горами](updates/013-fix-0.4.17-bigglobe-mountain-ore-depth-cutoff.md)
- [014 — Fix 0.4.18: снижение частоты руд Big Globe и обзор собственных блоков](updates/014-fix-0.4.18-reduce-bigglobe-ore-chances.md)
- [015 — Fix 0.4.19: уменьшение радиусов сферических рудных жил Big Globe](updates/015-fix-0.4.19-reduce-ore-sphere-radii.md)
- [016 — Fix 0.4.20: небольшая коррекция частоты и радиусов руд](updates/016-fix-0.4.20-slight-ore-balance-adjustment.md)
- [017 — Fix 0.4.21: повышение шанса алмазов и уменьшение сфер лазурита](updates/017-fix-0.4.21-diamond-chance-lapis-sphere-size.md)
- [018 — Fix 0.4.22: исправление резких границ генерации руд и уменьшение сфер редстоуна](updates/018-fix-0.4.22-ore-chance-boundaries-redstone-radius.md)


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

## Big Globe VanillaPlus v20 — superseded by v21 (01.12.2026)

- v20 reduced all vanilla Overworld ores, made iron/gold/diamond veins smaller, reduced selected Fix 0.4.13 modded ores, and set Ancient Debris gate to 1%.
- Owner's follow-up reported coal/copper remained too abundant, Nether quartz/gold were excessive, and Ancient Debris was too rare. v21 addresses those points.
- Historical details: [update 010 — v20](updates/010-bigglobe-datapack-v20-ore-density-and-ancient-debris.md).

## Big Globe VanillaPlus v21 — superseded by Fix 0.4.16 and v23 (01.12.2026)

- Based on v20; all dimension heights, dimension settings, bedrock, caves/shafts, Core/Deep Dark, molten caves and underground liquid pockets are unchanged.
- Overworld vanilla ore chances: coal and copper reduced another 30%; iron, gold, diamond, redstone, lapis and emerald reduced another 10%. Existing vein sizes from v20 preserved.
- Fix 0.4.13 ores (Create Zinc, Create Nuclear Uranium, both Lead features, Autunite) reduced an additional 10%.
- New Big Globe 5.3.2 Nether overrides for gold_less/gold_more and quartz_less/quartz_more: chances 0.25→0.10 and 0.50→0.20 respectively; these biome-tag gates are preserved and vein radii slightly reduced.
- Ancient Debris gate increased from 1% to 5% per built-in selector attempt: five times v20 but still five times lower than v19's 25%. Original Y sampling and bounds preserved.
- Archive: 26,466 bytes; SHA-256 `47db69a16704f8aa100cebd1cceceed2b7c8a192a614f07d2c644043e7e59483`; 66 entries; 65 JSON/metadata parsed; ZIP CRC passed; no duplicate paths; 21-file target diff only.
- v21 superseded: its ore overrides have been moved into Fix 0.4.16. Do not install v21 or v22 together with the new mod; use v23 only for the retained non-ore world fixes.
- Full audit: [update 011 — v21](updates/011-bigglobe-datapack-v21-overworld-ores-nether-quartz-gold-debris.md).


## Big Globe VanillaPlus v23 — non-ore world fixes only (01.12.2026)

- v23 is rebuilt from v22 and intentionally contains no ore feature overrides, no Ancient Debris selector overrides and no Overworld ore-tag override. Ore frequency, vein size and custom ore registration are handled exclusively by the current Fix 0.4.20.
- Retains the latest non-ore v22 settings: Overworld -160..1504, Nether 0..512, End -512..512; Big Globe preset/dimension traits, bedrock, caves/layers, surface lava-lake disable tag and underground water/lava pocket structure settings.
- Archive: 16,286 bytes; 47 ZIP entries; 46 JSON/metadata documents parsed; ZIP CRC passed; no duplicate paths.
- Exactly 20 ore-specific files were removed from v22: eight vanilla Overworld ore configs, five Create/Create Nuclear ore configs, four Nether gold/quartz features, two Ancient Debris selectors and the Overworld ores tag override. All non-ore game files remain byte-for-byte identical to v22; only README and pack metadata description were rewritten.
- Install together with Fix 0.4.17 (or newer). Remove/disable v18–v22 datapacks; those old archives still contain ore overrides and can take precedence over the mod's built-in pack.
- In-game testing of newly generated chunks is still pending. Existing chunks are not retroactively regenerated.
- Archive SHA-256: `a62a451e997466c8d7ad33e85cdad73b620f0ab01327acda7601e94982a1b3f5`.


## Big Globe 5.3.2: собственные руды и блоки

Сверка сделана по исходникам Big Globe 5.3.2 для Minecraft 1.20.1, в частности по version-specific registry `src/main/versions/1.20.1/java/extra/builderb0y/bigglobe/blocks/BigGlobeBlocks.java` на source commit `c03db8cb68ba83473b9667e88919269eadee3ada`.

- В обычном Overworld восемь типов руд — ванильные блоки (coal, copper, diamond, emerald, gold, iron, lapis, redstone), которые размещаются Big Globe через собственную систему rock replacers.
- Собственная минеральная руда Big Globe в Nether — sulfur ore (`bigglobe:sulfur_ore`); есть также sulfur block и предмет sulfur. Для неё предусмотрены два feature passes: `sulfur_less` и `sulfur_more`, с биомными тегами.
- Nether gold, quartz и Ancient Debris — ванильные блоки, хотя частота и размещение настроены Big Globe отдельно.
- Другие заметные собственные блоки: Ashen/Pale Netherrack, 8 вариантов Molten Rock, Soul Lava/Magma/Cauldron, Rough/Budding Quartz и Quartz Buds/Cluster, Crystalline/Slated Prismarine, Voidmetal Block.
- Растительность и поверхности: Overgrown Sand/Podzol, Short Grass, Mushroom Spores, Rose, Red Wildflowers, Bluebonnets, Violets, Wart Weed, Blazing Blossom, Soul Silverpetal, Glowing Goldenrod, Charred vegetation и Charred Wood building set.
- End: Chorus Nylium, Overgrown End Stone, Chorus Spores.
- Специальные игровые блоки и предметы: Ancient Automata/Automata, River Water, Rope Anchor/Spelunking Rope, Rock, Torch Arrow, Percussive Hammer, Slingshot, Waypoints и Voidmetal equipment.
- Не каждый внутренний технический блок предназначен для ручного строительства; список — обзор заметных игровых категорий.

История 0.4.18 и проверка JAR: update 014.


## Fix 0.4.23 — current deep-ore correction

- Source HEAD: [f212541906136775cd46b90699f3111515a271bb](https://github.com/Mortylovelly/Fauna-/commit/f212541906136775cd46b90699f3111515a271bb).
- Overworld diamond uses absolute Y: zero above -70, smooth ramp over -70..-86, increasing to max 0.0688275 at -150. The separate Big Globe floating-island diamond feature is also gated at Y<=-70.
- Create Nuclear Uranium uses a smooth triangular range -150..-70, peaking at 0.72 from -130 to -90; average radius 1.8 unchanged.
- Overworld Lapis is restricted again to ocean floors and rivers. Smooth fade-in 0..32 local depth, ×0.80 and radius 2.0/5.5/3.0 retained.
- Artifact Fix-0.4.23.jar: 129,571 bytes; SHA-256 156dc995fcdcb1eb933df7392b513d764e500d45b90353163e64cbe0ee7a5d5e.
- Artifact provenance: resource-only patch of the successful 0.4.22 CI JAR. No Java bytecode changed. There is no confirmed Actions build for 0.4.23; static ZIP/JSON/metadata checks passed. In-game worldgen remains unverified.


## Fix 0.4.24 — Nether Ancient Debris balance

- Source HEAD: [c344ce88385aa954e5376e16492e4dfae32b6305](https://github.com/Mortylovelly/Fauna-/commit/c344ce88385aa954e5376e16492e4dfae32b6305).
- The full-height random-Y selector stays at `random.nextBoolean(0.05I)` (5%). Only `ancient_debris_under_lava.json` changes to `random.nextBoolean(0.0005I)` (0.05%). Its min-of-two-random Y sampling, `lava_y` upper bound, validity check and placement feature are unchanged.
- Big Globe 5.3.2 lava-level source values are 64 for normal Nether bubbles and 128 for Inferno bubbles. With the user's 0..512 Nether height, the short under-lava range produces about 4–8% additional selector attempt density at minY relative to the unchanged full-height selector, based on the min-of-two-uniform distribution formula; this is an estimate, not an in-game measurement.
- JAR `Fix-0.4.24.jar`: 129,573 bytes; SHA-256 `6e834d3242fadc23dc917f54391c27fb3fd8bade809e1ac072765bc366a1a4d5`.
- JAR provenance: resource-only patch of the successful 0.4.23 CI artifact (run 46926718096 / artifact 15631830297). Static validation passed: 336 ZIP entries, 298 JSON files parse, ZIP CRC OK, Minecraft 1.20.1 and mod version 0.4.24 confirmed. Full 0.4.24 Gradle CI build not yet confirmed. Runtime generation is unverified.
