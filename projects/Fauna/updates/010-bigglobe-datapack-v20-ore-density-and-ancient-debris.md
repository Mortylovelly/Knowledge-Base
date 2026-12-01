# 010 — Big Globe VanillaPlus v20: снижение плотности руд, меньшие жилы и очень редкий Ancient Debris

Date: 01.12.2026  
Minecraft: 1.20.1 / Fabric  
Big Globe: 5.3.2  
Base: v19 Hotfix, rebuilt from the user-uploaded v15 lineage  
Output: `BigGlobe_VanillaPlus_1.20.1_v20_OreDensity_Reduced_Netherite_VeryRare.zip`

## 1. Задача и границы

Владелец сообщил, что в тестовых новых чанках железо и уголь встречаются слишком часто и железо образует большие жилы; золото также слишком обильное/крупное, алмазы всё ещё появляются часто, а Ancient Debris в Nether заметно не поредел. Запрошено немного снизить все руды, сильнее урезать железо/золото, ещё сильнее — алмазы и значительно — Ancient Debris.

v20 собран от v19. Он не меняет структуру измерений, высоты, bedrock, preset, world traits, cave layers, mineshaft settings, подземные pockets, surface lava lakes или molten caves. Изменены только рудные configured features, оба Ancient Debris selector scripts, pack metadata и README.

Это отдельный datapack; Fauna/Fix JAR и его версия 0.4.13 не менялись.

## 2. Как Big Globe создаёт жилы

Big Globe OreFeature сначала выбирает шанс для центра жилы, затем создаёт сферическую область замены блоков с заданным радиусом. Поэтому простое уменьшение chance снижает число успешных жил, но не делает отдельную жилу меньше. В v20 снижены и chance, и radius; для железа/золота/алмазов сильнее.

## 3. Ванильные руды Overworld

Все depth значения — расстояние ниже местной поверхности через `bigglobe:approximate_distance_below_surface`, не абсолютная координата Y. Все прежние depth bands и условия биомов сохранены.

| Руда | Chance v19 | Chance v20 | Средний радиус v19 → v20 |
|---|---:|---:|---:|
| Coal | 0.40–0.60 | 0.36–0.54 | 4.0 → 3.8 |
| Iron | 0.30–0.50 | 0.16–0.28 | 3.5 → 2.7 |
| Copper | 0.15–0.30 | 0.12–0.25 | 3.5 → 3.3 |
| Gold | 0.10–0.22 | 0.055–0.12 | 3.0 → 2.6 |
| Diamond | 0.06–0.16 | 0.025–0.07 | 2.5 → 2.1 |
| Redstone | 0.10–0.22 | 0.08–0.18 | 3.5 → 3.2 |
| Lapis | 0.06–0.14 | 0.05–0.12 | 4.0 → 3.7 |
| Emerald | 0.02–0.08 | 0.015–0.06 | 2.5 → 2.3 |

Радиусы — значения `average` в Big Globe random-radius config; min/max тоже были уменьшены для соответствующих ores. `core_chance` у coal/emerald оставлен прежним. У Lapis сохранены исходные ocean/river eligibility conditions, у Emerald — hilliness multiplier.

Снижение iron/gold/diamond намеренно сильнее, так как пользователь указал на чрезмерные кучи и частые алмазы. Это конфигурационная коррекция под Big Globe, а не утверждение о точном совпадении с ванильными chunk-counts. Фактическое число блоков нужно подтвердить на одинаковой площади свежих чанков.

## 4. Модовые руды из Fix 0.4.13

В `fix:compat_fixes` были проверены следующие Big Globe ore feature resources; для них добавлены overrides в том же resource namespace/path:

| Руда | Chance v19 | Chance v20 |
|---|---:|---:|
| Create Zinc | 1.00 | 0.80 |
| Create Nuclear Uranium | исходная формула | 0.80 × исходная формула |
| Create Nuclear Lead (обе feature entries) | 0.625 | 0.45 |
| Create Nuclear Autunite | 0.0089 | 0.0080 |

Радиусы соответствующих модовых жил тоже слегка уменьшены. Feature IDs и block IDs сохранены. Другие моды могут использовать независимые ore generators, не зарегистрированные в этих Fix resources; v20 не заявляет автоматическое изменение неизвестных руд.

## 5. Ancient Debris / Netherite

В файлах:
- `data/bigglobe/worldgen/configured_feature/nether/ores/ancient_debris_at_random_y_level.json`
- `data/bigglobe/worldgen/configured_feature/nether/ores/ancient_debris_under_lava.json`

Вероятностный gate уменьшен с `0.25I` в v19 до `0.01I` в v20. Это 1% на каждую штатную попытку, то есть в 25 раз меньше попыток, чем в v19, и примерно на 99% ниже исходного неограниченного gate при прочих равных.

Оба штатных пути (random Y и under lava), формулы выбора Y, `minValidYLevel` / `maxValidYLevel`, `min_y` / `max_y` и размеры Nether сохранены. Изменена только вероятность пройти gate.

## 6. Что сохранено без изменений

В сравнении с v19 побайтно не менялись:
- Overworld / Nether dimension types, world preset, world traits и уровни измерений.
- Bedrock configs обычного мира и верхний bedrock Незера.
- Слои пещер/шахт, Core/Deep Dark decisions и molten cave settings.
- Underground water/lava pocket tags и structure-set spacing 6 / separation 3 / weights 100:50.
- Отключение surface lava lakes.

Контрольные высоты:
- Overworld: minY=-160, maxY=1504, sea level=0.
- Nether: minY=0, maxY=512 (игровые Y=0..511).
- End: minY=-512, maxY=512.

## 7. Статические проверки

- Archive: 24,954 bytes.
- SHA-256: `c9f4d5d798cab64aefe7227a12377f357c29b9c546918b1363516c3ec6338e51`.
- 62 ZIP entries.
- 61 JSON/pack metadata documents parsed successfully.
- ZIP CRC: PASS.
- Duplicate paths: none.
- 13 Overworld ore configured features present: 8 vanilla + 5 modded resources.
- Both Ancient Debris scripts were compared against v19: only probability literal changed from 0.25 to 0.01.
- Protected world-height / bedrock / layer / pocket files compare byte-for-byte with v19.

These are static archive checks only. Big Globe script compilation, `/reload` and in-game worldgen counts have not been tested in Minecraft.

## 8. Installation and test

1. Remove/disable v18 and v19. Keep only v20 active to avoid multiple packs competing for the same resource IDs.
2. Put v20 above `fix:compat_fixes` and any other pack that overrides the same Big Globe configured features.
3. Test in a separate world or fresh chunks. Existing generated chunks will not change.
4. Run `/reload` and inspect `latest.log` for the first datapack / Big Globe script ERROR.
5. Compare same-size new regions: record coal/iron/gold/diamond blocks, number/size of clusters and Ancient Debris counts. Avoid judging from a single cave or chunk.
6. If Ancient Debris still appears unchanged, first verify v20 is active and has higher priority; if it is active and the issue persists, send `latest.log` and the test region coordinates.

**Status:** v20 passed static ZIP/JSON and protected-file comparison. Runtime load and generation are pending; do not describe the version as game-tested.