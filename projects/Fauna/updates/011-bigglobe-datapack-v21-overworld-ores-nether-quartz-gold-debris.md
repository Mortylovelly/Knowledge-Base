# 011 — Big Globe VanillaPlus v21: дополнительное снижение Overworld ores, Nether quartz/gold и сбалансированный Ancient Debris

Date: 01.12.2026  
Minecraft: 1.20.1 / Fabric  
Big Globe: 5.3.2  
Base: v20  
Output: `BigGlobe_VanillaPlus_1.20.1_v21_OreDensity_NetherQuartzGold_Rare_Netherite_Balanced.zip`

## 1. Запрос и границы

Владелец попросил ещё немного уменьшить все руды Overworld, особенно уголь и медь; немного снизить модовые руды; сильно сократить Nether Quartz и Nether Gold; поднять шанс Ancient Debris относительно v20, но не возвращать частоту v19.

v21 собран на базе v20. Меняются только ore chance values, четыре Nether ore configured features, два Ancient Debris gate и описание пакета. Высоты и прочие параметры мира сохранены.

## 2. Overworld vanilla ores

Все depth ranges остаются как в v20 и считаются от локальной поверхности через `bigglobe:approximate_distance_below_surface`. Вероятность дополнительно снижена:

| Руда | Снижение относительно v20 |
|---|---:|
| Coal | 30% |
| Copper | 30% |
| Iron | 10% |
| Gold | 10% |
| Diamond | 10% |
| Redstone | 10% |
| Lapis | 10% |
| Emerald | 10% |

Радиусы жил оставлены как в v20, чтобы не делать добычу чрезмерно неудобной. Условия Lapis (ocean/river) и Emerald (hilliness) не изменялись. Ранее уменьшенные радиусы iron/gold/diamond также сохранены.

## 3. Modded ores из Fix 0.4.13

Вероятности известных ore resources, которые активный Fix 0.4.13 добавляет в Big Globe, дополнительно снижены на 10% относительно v20:
- Create Zinc: 0.72 вместо 0.80.
- Create Nuclear Uranium: исходная формула умножается на 0.72 вместо 0.80.
- Create Nuclear Lead и дополнительная запись Lead: 0.3645 вместо 0.405.
- Create Nuclear Autunite: 0.0072 вместо 0.0080.

Y ranges, blocks, feature IDs и радиусы не изменялись. Неизвестные независимые ore generators других модов не затронуты.

## 4. Nether Quartz и Nether Gold

В v20 отсутствовали overrides для четырёх штатных Big Globe 5.3.2 features, поэтому их исходные шансы продолжали действовать. В v21 добавлены:

| Feature | Upstream chance | v21 chance |
|---|---:|---:|
| `gold_less` | 0.25 | 0.10 |
| `gold_more` | 0.50 | 0.20 |
| `quartz_less` | 0.25 | 0.10 |
| `quartz_more` | 0.50 | 0.20 |

Сохранены оригинальные biome-tag gates (`#bigglobe:nether_ores/...`) для каждого типа биома. Радиусы немного снижены: золото average 3.0 → 2.5; кварц 3.5 → 2.9. Y и строение Незера не менялись.

## 5. Ancient Debris / Netherite

В обоих штатных селекторах (`ancient_debris_at_random_y_level` и `ancient_debris_under_lava`) gate поднят с 1% в v20 до 5% в v21.

- Это в 5 раз чаще v20.
- Это всё ещё в 5 раз реже gate v19 (25%), то есть не возврат к прежней частоте.
- Оригинальная случайная выборка Y, проверка `minValidYLevel` / `maxValidYLevel`, under-lava путь и размеры измерения сохранены.

## 6. Что сохранено из v20

Побайтно без изменений оставлены все нецелевые файлы v20, включая:
- Overworld minY=-160, maxY=1504, sea level=0.
- Nether minY=0, maxY=512 (игровые Y=0..511).
- End minY=-512, maxY=512.
- Dimension types, world preset, world traits, bedrock, caves/shafts, Core/Deep Dark, molten caves.
- Underground water/lava pockets spacing 6 / separation 3 / weights 100:50.
- Surface lava lakes disabled.

## 7. Статические проверки

- Archive size: 26,466 bytes.
- SHA-256: `47db69a16704f8aa100cebd1cceceed2b7c8a192a614f07d2c644043e7e59483`.
- 66 ZIP entries; 65 JSON/pack metadata documents parsed.
- ZIP CRC: PASS.
- Duplicate paths: none.
- Exactly 21 existing files changed/added relative to v20: README, pack metadata, 8 vanilla ores, 5 modded ores, 4 Nether ores, 2 Ancient Debris selectors.
- Every other file in v20 is byte-for-byte identical in v21.

Static validation does not compile Big Globe scripts or prove in-game generation.

## 8. Installation and test

1. Disable/remove v18, v19 and v20; enable only v21.
2. Give v21 higher priority than `fix:compat_fixes` and any other pack overriding the same feature IDs.
3. Test in a separate world or fresh chunks. Existing chunks will not regenerate.
4. Run `/reload` and inspect `latest.log` for the first datapack / Big Globe script error.
5. Compare similar fresh regions for coal/copper and modded ores; compare quartz/gold in multiple Nether regions; compare Ancient Debris in several new Nether regions.
6. If actual rates do not change, verify `/datapack list enabled` and pack priority before further tuning.

**Status:** v21 passed static ZIP/JSON and exact-file-diff checks. Runtime `/reload` and in-game generation counts are pending.