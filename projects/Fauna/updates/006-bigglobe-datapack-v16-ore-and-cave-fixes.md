# 006 — Big Globe VanillaPlus v16: руды, ancient debris и подземные жидкостные карманы

> **ОТМЕНЕНО / НЕ УСТАНАВЛИВАТЬ: v16 от 30.11.2026 признан неудачным.**  
> Ошибка: диапазон алмазов 256–512 задаёт глубину относительно поверхности, а не абсолютный Y. При Overworld minY=-160 он в значительной части обычных биомов находится ниже дна мира, а на высоких горах переносит алмазы на слишком высокий абсолютный Y. Диапазон был перенесён из upstream Big Globe без адаптации к фактической высоте нашего мира. Распределение gold:diamond и Ancient Debris не было смоделировано/измерено. Архив прошёл только статическую проверку, игровой тест не проводился. Не считать v16 рабочей или рекомендованной версией.

Date: 30.11.2026  
Minecraft: 1.20.1 / Fabric  
Worldgen: Big Globe 5.3.2  
Base: `BigGlobe_VanillaPlus_1.20.1_v15_Nether512_Caves144(1).zip`  
Output: `BigGlobe_VanillaPlus_1.20.1_v16_Nether512_Caves144_OreBalance.zip`

## 1. Граница работы

Проверен загруженный ZIP v15 и его JSON-ресурсы. Также проверены связанные Big Globe 5.3.2 source resources и соответствующие overrides в активном Fix 0.4.13 resource pack.

Это исправление отдельного datapack, а не новый JAR Fix:
- Репозиторий `Mortylovelly/Fauna-` и исходники Fix 0.4.13 не менялись.
- Список установленных модов (145 позиций, update 005) не менялся.
- Better Nether и Better End не возвращались.
- Изменения относятся к новым генерируемым чанкам; уже созданный ландшафт и руды не переписываются.

Исходный Big Globe 5.3.2 tree, сверенный в аудите: commit `c03db8cb68ba83473b9667e88919269eadee3ada`: https://github.com/Builderb0y/BigGlobe/tree/c03db8cb68ba83473b9667e88919269eadee3ada

## 2. Подтверждённые дефекты v15

### 2.1. Подземные лавовые карманы были отключены собственным biome tag

В v15 файл `data/bigglobe/tags/worldgen/biome/has_structure/underground_pocket/lava.json` имел `replace=true`, `values=[]`. Это принудительно убирало биомы из Big Globe lava-pocket structure. В upstream Big Globe 5.3.2 тег по умолчанию содержит `#bigglobe:underground`.

Water-pocket tag в v15 не переопределялся. В v16 он явно записан с upstream-семантикой: `replace=false`, `values=["#bigglobe:underground"]`.

### 2.2. Из слоя подземной генерации были пропущены два штатных слоя

В v15 `data/bigglobe/worldgen/bigglobe_layers/overworld/filler_and_underground.json` в массиве `children` оставался только `bigglobe:overworld/cave_carver`. Big Globe 5.3.2 использует три дочерних слоя:
- `bigglobe:overworld/the_core`
- `bigglobe:overworld/deep_dark_carver`
- `bigglobe:overworld/cave_carver`

При этом v15 сохранял decision trees для Core/Deep Dark и их узкие Y-границы. v16 восстановил исходные child layers, не расширяя диапазоны.

### 2.3. Fix 0.4.13 смещал алмазы к поверхности

В активном `fix:compat_fixes` находится override `data/bigglobe/worldgen/configured_feature/overworld/ores/diamond.json`. Он менял глубинный диапазон Big Globe с 256–512 на 96–224 блоков ниже поверхности и оставлял высокий коэффициент кривой. V16 переопределяет этот же Big Globe resource location из пользовательского datapack: возвращает алмазы в глубокую область и ограничивает глубину сверху.

Аналогично Fix 0.4.13 смещал redstone в диапазон глубины 48–176. V16 возвращает более глубокую область и ограничивает её.

### 2.4. Ancient debris учитывал расширенную высоту Nether

Big Globe 5.3.2 выбирает Y для двух Ancient Debris attempts из `bigglobe:nether/min_y` / `max_y`, а второй путь — из minY до `lava_y`. В v15 Nether расширен до Y=0..511, поэтому неизменённые selector scripts могли выбирать позиции по всей расширенной высоте.

## 3. Изменения v16

### 3.1. Overworld ores

- Diamond: глубина 256–512 ниже поверхности; вероятность `curve * 0.20`; выше глубины 512 вероятность обнуляется. Это ниже прежнего коэффициента Fix и не позволяет кривой накапливать шанс в более глубоких слоях.
- Gold: глубина 128–512; температурный множитель не опускается ниже 0.50; итоговая кривая умножается на 0.50. Радиус золотой жилы остаётся больше алмазной. Предыдущая версия текста заявляла, что это гарантирует золота не меньше алмазов. Это утверждение было необоснованным: соотношение не было рассчитано по ожидаемому количеству блоков и не проверялось на выборке. Не считать баланс доказанным.
- Redstone: глубина 128–512, температурная зависимость сохранена, итоговый коэффициент 0.55.
- Coal: chance 0.80 вместо 1.0; core chance 0.20 вместо 0.25.
- Iron: exponential peak 0.65 / limit 0.15 вместо 0.75 / 0.25.
- Copper: exponential peak 0.80 вместо 1.0; delay и нулевой limit сохранены.
- Lapis и emerald не переписывались: их штатные Big Globe правила завязаны на речные/горные признаки и не были частью подтверждённого diamond override.

Это vanilla-oriented balance для Big Globe на нестандартной высоте Overworld 1664 блока, а не буквальная копия vanilla ore placement. Big Globe использует собственную систему veins/chance/radius; реальные block counts нужно проверить в новых чанках.

### 3.2. Netherite / Ancient Debris

Оба Big Globe scripts переопределены:
- Random Y selector использует Y=8..119 (верхняя граница exclusive 120).
- Under-lava selector остаётся ограничен lava level, но нижняя граница не ниже Y=8, верхняя ограничена Y=120.
- Перед размещением добавлена дополнительная вероятность 0.10 через `random.nextBoolean(0.10L)`.

Предыдущая версия выбрала дополнительный gate 10% без расчёта ожидаемого количества блоков и без тестирования в новых чанках. Его фактическая редкость не установлена; это экспериментальное и неутверждённое значение.

### 3.3. Underground water/lava pockets

- Восстановлен lava tag: `replace=false`, `#bigglobe:underground`.
- Явно восстановлен water tag с тем же значением.
- Добавлен override Big Globe `structure_set/underground_pockets.json`: соль `1586360275`, веса water:lava оставлены 100:50, spacing снижен с 6 до 4, separation с 3 до 2. Это увеличивает потенциальную частоту pockets, но распределение остаётся случайным.
- Nether pockets structure set не изменён: исходные теги и собственный Nether pocket set Big Globe не были отключены в v15.

### 3.4. Намеренно оставленные выключенными функции

- `has_structure/lava_lake.json` остаётся пустым: поверхностные lava lakes отключены по просьбе владельца.
- `configured_feature/overworld/lava_lake_surface.json` остаётся пустым.
- Molten cave Voronoi weight остаётся `0.0`: отдельный molten cave biome выключен. Это не отключает underground lava pocket structure.
- Остальные отключённые пользовательские Big Globe structures и теги сохранены без изменения.
- Nether 512, Overworld -160..1504, End -512..512, dimension type, world preset, traits и upper bedrock Y=511 сохранены.

## 4. Архив и статические проверки

Файл: `BigGlobe_VanillaPlus_1.20.1_v16_Nether512_Caves144_OreBalance.zip`
- Size: 22,773 bytes.
- SHA-256: `2ce5a34651ba363788f115b1737435178f313e960a72c0fb01abf451d88a5b91`.
- 56 files total; 53 JSON resources parsed successfully.
- ZIP CRC test passed; duplicate paths отсутствуют.
- Dimension height cross-checks passed: Nether dimension type/world preset/world traits agree on 512; Overworld dimension/world preset agree on -160..1504; Nether upper bedrock full Y=511.
- Pack format 15.

Static validation does not prove successful Big Globe script compilation or in-game world generation.

## 5. Обязательная игровая проверка

1. Удалить/отключить v15 и оставить только v16, не включать оба ZIP одновременно.
2. Выполнить `/reload`, проверить, что v16 активен.
3. Создать новый тестовый мир либо генерировать полностью новые чанки. Старые чанки не ретрогенерируются.
4. Проверить startup/latest.log на datapack validation errors и Big Globe script compilation errors.
5. Сравнить в нескольких новых участках частоту алмазов и золота. Gold должен быть не реже diamond на разумной выборке; один чанк не является статистикой.
6. Исследовать несколько больших новых cave systems на water/lava pockets. Одиночное отсутствие pocket ожидаемо из-за random structure placement.
7. Проверить Ancient Debris в нескольких новых Nether chunks: поиск должен быть заметно сложнее, но debris должен по-прежнему встречаться.
8. Проверить несколько новых Nether chunks на корректный потолок и bedrock без дыр/плавающих структур.
9. Перед дальнейшим тюнингом приложить `latest.log` и скриншоты/координаты новых участков. Частоту руд оценивать по нескольким одинаковым по размеру участкам.

## 6. Открытые пункты после v16

- In-game startup/datapack validation ещё не выполнены в этой сессии.
- Рудные block counts и фактическое соотношение gold:diamond пока не измерены.
- Частота ancient debris после 10% gate пока не измерена.
- Underground water/lava pocket appearance после восстановления тегов пока не подтверждена игровым тестом.
- Отдельная заметка Fix 0.4.13 об Autunite replacement для deepslate остаётся нерешённой проверкой; v16 не меняет Create Nuclear Autunite feature.
- Остальные проблемы fauna spawn / Faunify+C2ME из update 003 этим datapack не затрагиваются.

**Текущий статус: REJECTED.** Статическая проверка ZIP/JSON прошла, но это не означает корректного worldgen. Не использовать v16 для основного мира. Требуется новая версия с диапазонами, рассчитанными относительно minY=-160 и проверенными до выдачи архива.
