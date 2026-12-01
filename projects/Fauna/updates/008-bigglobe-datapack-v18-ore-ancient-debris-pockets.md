# 008 — Big Globe VanillaPlus v18: ванильный баланс руд, редкие древние обломки, подземные карманы

Date: 01.12.2026  
Minecraft: 1.20.1 / Fabric  
Big Globe: 5.3.2  
Base archive: `BigGlobe_VanillaPlus_1.20.1_v15_Nether512_Caves144(2).zip`  
Current archive: `BigGlobe_VanillaPlus_1.20.1_v18_OreBalance_Netherite_Rare_UndergroundPockets.zip`

## 1. Почему отдельный v18

В Knowledge Base уже сохранён другой datapack v17 (update 007). Он менял Y-диапазон Ancient Debris, увеличивал частоту подземных pockets и возвращал Core/Deep Dark children. В новой задаче владелец прямо попросил оставить все высоты и остальные настройки v15 без изменений и менять только редкость Ancient Debris, работу underground pockets и распределение руд.

Поэтому v18 собран повторно **напрямую из загруженного v15**, а не поверх прежнего v17. Предыдущий v17 оставлен в истории как предыдущая итерация и не должен смешиваться с новым архивом.

Это отдельный datapack, не новая версия JAR Fix:
- Fauna-/Fix source и версия 0.4.13 не менялись.
- Modpack list не менялся.
- Better Nether / Better End не добавлялись.
- Изменения относятся к новым чанкам; уже сгенерированные блоки не перегенерируются.

## 2. Жёсткое правило: высоты и настройки мира не трогать

Эти файлы совпадают с загруженным v15 байт-в-байт:
- `world_preset/bigglobe.json`
- `dimension_type/overworld.json` и `dimension_type/nether.json`
- `bigglobe_world_trait_impl/overworld.json` и `nether.json`
- Overworld bedrock и Nether upper bedrock
- `bigglobe_layers/overworld/filler_and_underground.json`
- molten caves settings
- surface lava lake tag

Подтверждённые значения:
- Overworld: minY=-160, maxY=1504, sea level=0.
- Nether: minY=0, maxY=512 (игровые Y=0..511).
- End: minY=-512, maxY=512.
- Nether upper bedrock остаётся на full Y=511 / empty Y=495.

В частности, Core/Deep Dark children не добавлялись обратно, поскольку их изменение не входит в текущую задачу. Настройки пещер и шахт оставлены как в v15.

## 3. Баланс обычных руд

В активном Fix 0.4.13 алмазный и redstone overrides задавали незакрывающиеся глубинные кривые. После исходного диапазона шанс продолжал оставаться высоким в следующих глубоких секциях. Это плохо подходит для высокого пользовательского Overworld и может давать чрезмерное количество алмазов.

В v18 добавлены ограниченные overrides восьми ванильных руд. Все диапазоны измеряются через `bigglobe:approximate_distance_below_surface`, то есть **от местной поверхности вниз**, не как абсолютный Y. За пределами указанной полосы шанс строго равен нулю.

| Руда | Глубина от поверхности | Chance |
|---|---:|---:|
| Coal | 0..224 | 0.40..0.60 |
| Iron | 0..224 | 0.30..0.50 |
| Copper | 16..224 | 0.15..0.30 |
| Gold | 64..192 | 0.10..0.22 |
| Diamond | 96..224 | 0.06..0.16 |
| Redstone | 64..224 | 0.10..0.22 |
| Lapis | 32..160 | 0.06..0.14; сохранено прежнее ocean/river eligibility |
| Emerald | 32..224 | 0.02..0.08 multiplied by bounded hilliness |

Для всех ванильных ore configs сохранены исходные идентификаторы блоков, seed и размеры жил Big Globe 5.3.2. Lapis оставлен привязанным к прежним океаническим/речным условиям, emerald — к hilliness. Уголь и железо должны быть значительно чаще алмазов; золото настроено чаще алмазов. Это адаптация под механизм Big Globe, а не буквальное копирование vanilla placed-feature count. Фактическое число блоков надо подтвердить тестом в нескольких новых чанках.

Create/Zinc/Create Nuclear ores из встроенного resource pack Fix не переопределялись этой версией: текущая задача касается ванильных руд.

## 4. Ancient Debris в Nether

Переопределены только два штатных selector scripts:
- `ancient_debris_at_random_y_level.json`
- `ancient_debris_under_lava.json`

Добавлен gate `random.if (0.25I: ...)` для каждой штатной попытки. Внутренние random Y ranges и проверки `minValidYLevel/maxValidYLevel` оставлены оригинальными. Значит, попытки Ancient Debris становятся примерно на 75% реже, но генерация не ограничивается новым абсолютным Y-диапазоном. Высота Nether и распределение исходных точек выбора Y не меняются.

Это именно снижение частоты попыток; точную частоту появления блоков подтвердит только тест новых Nether chunks.

## 5. Подземные карманы воды и лавы

В v15:
- Lava underground-pocket tag был принудительно очищен через `replace=true`, `values=[]`. Это подтверждённая причина отключения подземных лавовых карманов.
- Water tag не был переопределён.

В v18:
- Lava tag восстановлен в исходном Big Globe 5.3.2 виде: `replace=false`, `#bigglobe:underground`.
- Water tag добавлен явно с той же upstream-семантикой.
- `structure_set/underground_pockets.json` добавлен с обычными upstream параметрами: spacing=6, separation=3, water weight=100, lava weight=50. Частота попыток не повышалась относительно стандартного Big Globe.

Различия:
- Подземные pockets воды и лавы снова допускаются.
- Surface lava lakes остаются отключёнными, как в v15.
- Molten caves остаются выключенными, как в v15.
- Nether pocket tags / structure set не изменялись.

## 6. Файлы и статическая проверка

Архив: `BigGlobe_VanillaPlus_1.20.1_v18_OreBalance_Netherite_Rare_UndergroundPockets.zip`

- Size: 22,522 bytes.
- SHA-256: `288ac0843cc9a519fedf0a57f3edd3ed0260ec132fcf81d6c7ade4b97275e43c`.
- 57 ZIP entries.
- 55 JSON resources parsed successfully; pack.mcmeta parsed successfully.
- ZIP CRC: PASS.
- Duplicate paths: none.
- Existing v15 resources: only README, pack metadata and the empty underground lava-pocket tag differ; all other existing resources are byte-for-byte unchanged.
- 12 new resources add explicit water pocket tag, underground pocket structure set, two Ancient Debris selectors and eight vanilla ore overrides.

Static checks do **not** compile Big Globe's custom scripts and do not prove successful in-game world generation.

## 7. Установка и обязательный runtime test

1. Установить только v18 из `saves/<world>/datapacks/`; не включать одновременно старые v16/v17.
2. Убедиться, что v18 имеет более высокий приоритет, чем другие источники, заменяющие те же Big Globe resources (включая `fix:compat_fixes`).
3. Выполнить `/reload` и проверить `latest.log` на datapack JSON / Big Globe script compilation errors.
4. Проверять новый тестовый мир или новые чанки. Старые чанки не обновятся.
5. Сравнить равные по площади новые области: coal/iron должны быть чаще diamond; gold должен быть чаще diamond. Один чанк не является статистической выборкой.
6. Исследовать несколько новых пещерных систем на water/lava pockets.
7. Проверить несколько новых Nether regions: Ancient Debris должно стать существенно реже, но не исчезнуть.

**Статус:** v18 прошёл ZIP/JSON статические проверки и проверку сохранности исходных настроек v15. Runtime-проверка в Minecraft / компиляция Big Globe scripts не выполнена. Для основного мира сначала нужен тестовый мир и `latest.log`.
