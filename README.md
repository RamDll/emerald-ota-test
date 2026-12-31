# emerald-ota-test — тестовый OTA-канал emerald (LineageOS 24.0)

Сюда публикуются **только тестовые сборки** (`test_122_x` и следующие тестовые) для тестеров.
Обычные телефоны читают основной канал [RamDll/emerald-ota](https://github.com/RamDll/emerald-ota) —
их этот репозиторий не затрагивает.

- JSON обновлений: `emerald/{incremental}.json`, `emerald/full.json` (ветка `main`).
- Целевые тестовые сборки указывают `lineage.updater.uri` на этот репозиторий (`emerald-ota-test/main/emerald/{incr}.json`). В `test_122_5`–`test_122_8` адрес пока ещё на основном канале `emerald-ota/main` — их ставят вручную полной OTA, автообновление в них не настроено. Текущая тестовая сборка — `test_122_8` (USB-режимы без adb, Dolby LunarisDolby, вибро-HAL 3 уровня, AOD, тач Goodix GT9916 B138 в сборке).
- Файлы OTA — в релизах этого репозитория (тег `test_122_x`).
- Публикация: `OTA_REPO=RamDll/emerald-ota-test OTA_WORK=~/projects/emerald-ota-test publish_github.sh ...`
