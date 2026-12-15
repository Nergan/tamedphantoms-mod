<!-- Копия. Источник: agent-rules/profiles/nergan/tree/minecraft/mods/tamed phantoms/tamedphantoms-mod/AGENTS.md. Правь источник, затем запусти `ws sync`. -->
# Tamed Phantoms — инструкции для AI-агентов

Мод Minecraft 1.21.1 для NeoForge и Fabric: приручить фантома, оседлать, посадить, вести и отпустить. Раскладка образца: общий код в `src/main`, NeoForge в `src/neoforge`, Fabric в проекте `fabric/`. Сборка 26.3 — отдельный проект `versions/26.3`.

## Опыт

Новые уроки — `agent-rules/profiles/nergan/lessons/inbox/`; постоянные AGENTS свободно не переписывай.

Камера первого лица верхом, рывок из петли и пар при пересечении облака есть в каждой выпущенной сборке: 1.21.1 и 26.3, Fabric и NeoForge. Правка, которую видит игрок, входит и в копии `versions/26.3`, не только в общий файл 1.21.1. Глаза седока на спине считает `util/PhantomRiderEye`, взгляд с наклонённого корпуса — `util/PhantomRiderSight`, шею — `util/PhantomRiderNeck`. Они на своём `PhantomQuat`: тестовый classpath не видит ни Minecraft, ни JOML. Кадр ведёт `client/PhantomCockpitCamera`. В 1.21.1 позицию камеры ставит `PhantomCockpitEyeMixin` через `@ModifyArg` на `setPosition` в `Camera.setup`, углы — `ComputeCameraAngles` на NeoForge и `PhantomCameraMixin` на Fabric, прицел — `PhantomCockpitAimMixin`. В 26.3 у `Camera` нет `setup`: позицию ищут `PhantomCockpitSeatMixin` в `update` и `alignWithEntity` с `require = 0`, углы — тот же слушатель и `PhantomCameraMixin`, прицел — копия `PhantomCockpitAimMixin`. Точки входа каждой сборки ставят `config/RideExtras.enabled` до конфигов и сети. Без флага нет настроек камеры, `zoom_boost`, поля в `PhantomServerSettingsPayload` и канала рывка. Файл, который нельзя отдать в общую синхронизацию 26.3, держи в `kotlinExcludes` и заведи копию под `versions/26.3`.

Взрывное зелье не проходит через `PhantomTreats.tryPotion`: эффект приходит в `LivingEntity.addEffect`. Подмена огнестойкости на сопротивление стоит там. `TamedPhantomEntity.kt` в `kotlinExcludes` сборки 26.3, поэтому ту же подмену нужно перенести и в копию `versions/26.3`, иначе выпущенный jar 26.3 останется со старым поведением. На 26.3 поле эффекта называется `MobEffects.RESISTANCE`, не `DAMAGE_RESISTANCE`: имя подменяет `rewriteFor26`.

## Скиллы

Сборка/загрузчик: `agent-rules/profiles/nergan/skills/mc-mod-build/SKILL.md`. Перед багфиксом — ponytail. Версии — из `gradle.properties` этого мода.

## Полная актуализация

Игрок видит одно и то же во всех четырёх jar: 1.21.1 и 26.3, Fabric и NeoForge. `TamedPhantomEntity.kt`, ввод, сеть и клиент 26.3 — отдельные копии: правка только родительского файла в jar 26.3 не попадает. Выпущенный `mod_version` не перезаписывается.

1. Поднять `mod_version`, README и `modrinth.md`.
2. Запушить `main`. Workflow обновляет четыре страницы GitHub Release, Modrinth и CDN (CDN — NeoForge 1.21.1).
3. В `tamedphantoms-colors-mod` поднять `tamedphantoms_version` и диапазон до этого номера и запушить аддон, когда jar родителя уже скачивается. На каждой странице релиза аддона лежит jar родителя той же версии и того же загрузчика.
4. В Kidou прямая ссылка на новый `tamedphantoms-fabric-1.21.1-<версия>.jar`. В папке клиента тот же jar, старый файл убрать. У Colors в `fabric.mod.json` зависимость `tamedphantoms` равна этому номеру.

## Правила

- Поиск готового: `ws scout help`.
- Код — Kotlin. Новый Java-файл не добавляй. Уже лежащий Java переписывай на Kotlin, когда трогаешь этот мод, не меняя поведение. `RideHungerMixin` остаётся Java: процессор Loom видит его и пишет в refmap вызов Minecraft. Kotlin-миксин на Fabric 1.21.1 требует своих строк в `patchKotlinRefmap` (`fabric/build.gradle.kts`): Java-процессор refmap не видит Kotlin, и без них сервер ищет имя Mojmap. У цели внутри метода Minecraft `remap = false` нельзя: выпущенный Fabric-jar на intermediary, и миксин сканирует 0 вызовов. `remap = false` только у метода не из Minecraft, как `ILivingEntityExtension` в `TamedPhantomFluidMixin`. Сборки 26.3 делят один `RideHungerMixin`, и у `blitSprite` remap включён: свой refmap пишет Fabric и свой — NeoForge. Отдельный `NeoForgeRideHungerMixin` 1.21.1 работает на Mojmap, поэтому у его `blitSprite` `remap = false`.
- Имя jar: `<mod_id>-<loader>-<minecraft_version>-<mod_version>.jar`. В Prism и в чужую папку модов его не клади. Игрок качает GitHub Release, ту же сборку.
- Issues: чинить только дефект. На каждый issue ответить и закрыть, включая те, где правки нет.
- Коммит и пуш — только когда владелец прямо просит. Для пуша человек запускает `add-commit-push.cmd`. Теги `minecraft-*` двигает workflow релиза.
- Версии в `gradle.properties` не поднимай, пока задача этого не требует. Локальный путь к JDK туда не записывай.

CDN: только через `modpacks`; см. `agent-rules/profiles/nergan/skills/mc-modpack-cdn/SKILL.md`.

## Готово

См. `agent-rules/profiles/nergan/skills/mc-mod-build/SKILL.md`.

## Сборка 26.3

Сборка: `agent-rules/profiles/nergan/skills/mc-mod-build/SKILL.md`. Craft Anything: `agent-rules/profiles/nergan/skills/craft-anything/SKILL.md`. Уроки: `agent-rules/profiles/nergan/lessons/inbox/`.
