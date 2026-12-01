# 009 — Big Globe VanillaPlus v19: hotfix скриптов Ancient Debris после ошибки загрузки v18

Date: 01.12.2026  
Minecraft: 1.20.1 / Fabric  
Big Globe: 5.3.2  
Base: v18, rebuilt from the user-uploaded v15 archive  
Output: `BigGlobe_VanillaPlus_1.20.1_v19_OreBalance_Netherite_Rare_UndergroundPockets_Hotfix.zip`

## 1. Причина ошибки v18

После установки v18 владелец получил сообщение Minecraft о невозможности обработать набор данных.

В двух новых scripts Ancient Debris v18 оборачивал тело с объявлением Y и `return(...)` в `random.if (0.25I: ...)`. Вызов `random.if` строит условный блок, и скрипт не имел гарантированного результата `boolean`, если случайная проверка не проходила. Это могло вызвать ошибку компиляции Big Globe script во время datapack reload.

Ошибка — на стороне созданных нами файлов v18, а не требование менять высоту мира или модпак.

Подтверждение API в source Big Globe:
- `RandomScriptEnvironment` регистрирует `random.nextBoolean(float)` и `random.nextBoolean(double)` как методы с вероятностью.
- Big Globe `ScriptedFeature` требует от скрипта итоговое `boolean`.

## 2. Исправление v19

Оба файла:
- `data/bigglobe/worldgen/configured_feature/nether/ores/ancient_debris_at_random_y_level.json`
- `data/bigglobe/worldgen/configured_feature/nether/ores/ancient_debris_under_lava.json`

Теперь используют гарантированный boolean return:

```
int y = min(...);
return (
  random.nextBoolean(0.25I) &&
  y.isBetween[minValidYLevel, maxValidYLevel) &&
  placeFeature(...)
)
```

При неудачной вероятностной проверке short-circuit возвращает `false`. Оригинальные два селектора Y, их диапазоны, проверка minValidYLevel/maxValidYLevel и вызов стандартной Ancient Debris feature сохранены.

Это примерно 75% меньше успешных попыток, чем в исходном селекторе, при прочих равных. Y не ограничивается новыми абсолютными границами и высота Nether не меняется.

## 3. Остальные настройки

Все прочие файлы и правки v18 сохранены:
- Высоты Overworld / Nether / End, dimension types, preset, world traits и bedrock.
- Шахты, пещеры, Core/Deep Dark layer config и molten cave settings из загруженного v15.
- Руды: глубинные полосы и bounded chances, чтобы coal/iron/gold преобладали над diamond.
- Восстановление подземного lava-pocket tag, явный water-pocket tag и стандартный upstream underground pocket structure set spacing 6 / separation 3 / weights 100:50.
- Поверхностные lava lakes остаются выключенными.
- Fix JAR / версия 0.4.13 не менялись.

v19 создаётся как hotfix из v18; v18 не использовать.

## 4. Статические проверки

- ZIP: 57 entries.
- JSON + pack.mcmeta: 56 parsed successfully.
- ZIP CRC: PASS.
- Duplicate paths: none.
- SHA-256: `a838207874d9391cf61fa1f95d6b2cd75101d3f41c104d10bbab38ef914a0669`.
- Size: 22,680 bytes.

Статические проверки не запускают компилятор скриптов Big Globe и не заменяют реальный `/reload` в Minecraft.

## 5. Установка и диагностика

1. Удалить/отключить v18; использовать только v19.
2. Убедиться, что v19 выше `fix:compat_fixes` и остальных паков, заменяющих те же ресурсы.
3. Проверить на копии мира или новом тестовом мире.
4. Выполнить `/reload`.
5. Если сообщение повторится, сохранить полный `latest.log` от начала загрузки datapack до первой строки ERROR/Exception. Не делать новые изменения до чтения первого полного stack trace.

**Статус:** v19 исправляет обнаруженную ошибку логики Ancient Debris и проходит статическую проверку ZIP/JSON. Runtime datapack reload и генерация в Minecraft ещё не подтверждены. v18 помечен как DO NOT USE.