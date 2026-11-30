# 007 — Big Globe VanillaPlus v17: исправление ore depth после отмены v16

Date: 30.11.2026  
Minecraft: 1.20.1 / Fabric  
Big Globe: 5.3.2  
Base archive: `BigGlobe_VanillaPlus_1.20.1_v15_Nether512_Caves144(1).zip`  
Rejected archive: v16 (см. update 006)  
Corrected archive: `BigGlobe_VanillaPlus_1.20.1_v17_Nether512_Caves144_OreBalance_Fixed.zip`

## 1. Почему выпущен v17

V16 был ошибочным: он выставил алмазы на глубине 256–512 блоков ниже местной поверхности. Это значение было скопировано из upstream Big Globe preset, не адаптированного к пользовательскому Overworld с `minY=-160`. На низком рельефе значительная часть диапазона оказывалась ниже дна мира, а на высоком рельефе руды могли оказаться на неожиданно большом абсолютном Y. V16 остаётся `REJECTED / DO NOT INSTALL`.

V17 собран повторно **с чистого загруженного v15**, а не поверх v16. Все исправления, не относящиеся к руде/карманам/пропущенным слоям, сохранены из v15.

## 2. Геометрия мира — неизменные ограничения

Проверенные файлы v15:
- `dimension_type/overworld.json`: `min_y=-160`, `height=1664`.
- `world_preset/bigglobe.json`: Overworld `min_y=-160`, `max_y=1504`, `sea_level=0`.
- `bigglobe_world_trait_impl/overworld.json`: `min_y=-160`, `max_y=1504`, `lava_y=-128`.
- Bedrock: `full_y=-160`, `empty_y=-144`.
- Core: Y=-144..-96.
- Deep Dark: Y=-80..-32.
- Nether: Y=0..511; верхний бедрок full Y=511 / empty Y=495.
- End: Y=-512..511.
  
Все эти dimension/preset/trait/bedrock файлы v17 оставляет байт-в-байт без изменений по сравнению с v15. Molten cave weight remains 0; surface lava lakes remain disabled.

## 3. Исправленная логика руд

### Diamond

Ресурс:
`data/bigglobe/worldgen/configured_feature/overworld/ores/diamond.json`

- Измерение глубины остаётся тем же Big Globe способом: `bigglobe:approximate_distance_below_surface` — это **расстояние ниже местной поверхности**, а не абсолютный Y.
- Разрешённая глубина: 96–160 блоков ниже местной поверхности.
- Шанс плавно растёт по экспоненциальной кривой от нуля к максимуму: `(1 - exp(-line)) * 0.20`, где `line = unmixLinear(96, 160, depth)`.
- Дополнительная абсолютная защита для центров жил: `y >= -144`, чтобы не пытаться размещать центры внутри нижней bedrock band.
- Radius Big Globe diamond оставлен исходным: min 1.5, max 4.0, average 2.5.
- Это существенно уменьшает вероятность и не переносит руды в недоступную глубину 256–512.

### Gold

Ресурс:
`data/bigglobe/worldgen/configured_feature/overworld/ores/gold.json`

- Разрешённая глубина: 64–160 блоков ниже местной поверхности.
- Дополнительная защита: `y >= -144`.
- Chance фиксирован на 0.04 в допустимом диапазоне.
- Радиус Big Globe gold оставлен базовым: min 2.0, max 6.0, average 3.0.
- Температурная зависимость исходной Gold script не применяется в этом override: намеренно убирается биомная просадка, которая могла делать gold слишком редким в холодных биомах.

### Почему ожидаем gold немного чаще diamond

В исходнике Big Globe один шанс применяется к каждой потенциальной жиле, а ожидаемый объём жилы в первом приближении масштабируется как (r^3). Для полностью доступной полосы:
- Интеграл diamond chance по глубине: (0.20 	imes 64/e approx 4.71).
- Интеграл gold chance: (0.04 	imes 96 = 3.84).
- Отношение среднего радиуса в кубе: ((3.0/2.5)^3 approx 1.728).
- Приближённое отношение ожидаемого количества блоков gold:diamond: ((3.84/4.71) 	imes 1.728 approx 1.41).

Это **аналитическая оценка**, а не обещание точного результата. Фактическое отношение зависит от высот поверхности, обрезания глубины нижней границей мира, пересечения соседних жил и реального распределения радиусов. Его нужно подтвердить на выборке новых чанков.

### Другие руды

Произвольные coal/iron/copper overrides из v16 удалены. Redstone override v16 также удалён; продолжает действовать актуальное правило из существующего `fix:compat_fixes` resource pack. Остальные руды не меняются без подтверждённых наблюдений.

## 4. Ancient Debris в Nether 512

Оба Big Globe selector scripts оставлены, но ограничены стандартной для Nether рудной областью:
- нижняя граница Y=8;
- верхняя граница Y=120 exclusive (то есть возможные центры Y=8..119);
- оба прежних пути (random Y и under-lava) сохраняются;
- каждый attempt дополнительно проходит `random.nextBoolean(0.10L)`.

Для under-lava selector верхняя граница ограничивается `min(lava_y,120)`; используется безопасный ненулевой random interval, после чего дополнительно проверяется `y < lava_y`. Это исключает invalid random bounds при нестандартном lava level. Число attempts не увеличивается.

10% gate означает примерно десятикратное снижение успешных попыток при прочих равных. Это намеренно сильное ограничение, но фактическую частоту ancient debris необходимо проверить в новых Nether chunks.

## 5. Подземные жидкости и cave layers

Из v15 подтверждено:
- `has_structure/underground_pocket/lava.json` был пустым с `replace=true`, поэтому Big Globe не мог подбирать underground биомы для lava pockets.
- Water pocket tag v15 не переопределялся.
- `bigglobe_layers/overworld/filler_and_underground.json` v15 содержал только `cave_carver`, хотя Big Globe 5.3.2 использует три дочерних слоя.

V17:
- восстанавливает lava tag до `replace=false`, `#bigglobe:underground`;
- явно задаёт такой же корректный water tag;
- добавляет `structure_set/underground_pockets.json` с прежним upstream salt `1586360275`, water:lava weight 100:50, spacing 4 и separation 2 (upstream spacing 6 / separation 3). Это повышает плотность попыток размещения pockets без изменения соотношения water:lava;
- восстанавливает children в правильном порядке: `the_core`, `deep_dark_carver`, `cave_carver`.

Поверхностные lava lakes остаются выключенными, как в v15. Molten cave weight 0 остаётся без изменений. Это не включает обратно запрещённые пользовательские постройки.

## 6. Что сохранено из v15

- Все не затронутые v17 файлы взяты непосредственно из v15.
- Overworld, Nether, End heights и dimension types сохранены.
- Bedrock config сохранён.
- Запреты на ненужные Big Globe структуры сохранены.
- Nether остаётся 512 блоков; высота потолка и верхний bedrock не менялись.
- Пещеры и пользовательские Core/Deep Dark Y ranges сохранены.
- Better Nether и Better End не добавлялись.

## 7. Статические проверки v17

Файл:
`BigGlobe_VanillaPlus_1.20.1_v17_Nether512_Caves144_OreBalance_Fixed.zip`

- Size: 18,631 bytes.
- SHA-256: `eab2d1290ab019685405578f5ecaeffec107be18553de5d71af7fa3b2061fd4a`.
- 51 files total.
- 49 JSON files parsed successfully.
- ZIP CRC: PASS.
- Duplicate paths: none.
- Protected dimension/preset/world-trait/bedrock/molten/surface-lava-lake files match v15 byte-for-byte.

Static ZIP/JSON validation does not compile Big Globe's custom scripts and does not prove in-game generation.

## 8. Required runtime test

1. Disable/remove v15 and rejected v16; use only v17.
2. Ensure v17 has higher datapack priority than built-in `fix:compat_fixes`, otherwise its diamond file may lose to the Fix override.
3. Run `/reload`, then inspect `latest.log` for JSON/datapack and Big Globe script compilation errors.
4. Use new test world or fresh chunks. Existing chunks will not regenerate.
5. Check diamonds at ordinary surface areas: the intended center depth is 96–160 below local surface and centers must not fall below Y=-144.
6. Compare equal-area samples for gold and diamond block counts across several chunks/regions; one cave is not statistically meaningful.
7. Explore several new cave systems for water/lava pockets.
8. Check Ancient Debris in several new Nether regions; it should be noticeably rarer but not absent.
9. Confirm Nether roof and bedrock remain intact.
10. Send `latest.log`, coordinates and screenshots or measured ore block counts before more tuning.

**Status:** v17 ZIP and JSON passed static checks. In-game worldgen validation is pending. v16 remains rejected.
