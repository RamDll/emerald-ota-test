# emerald-ota-test — тестовый OTA-канал emerald (LineageOS 24.0)

Сюда публикуются **только тестовые сборки** (`test_122_x` и следующие тестовые) для тестеров.
Обычные телефоны читают основной канал [RamDll/emerald-ota](https://github.com/RamDll/emerald-ota) —
их этот репозиторий не затрагивает.

- JSON обновлений: `emerald/{incremental}.json`, `emerald/full.json` (ветка `main`).
- Целевые тестовые сборки указывают `lineage.updater.uri` на этот репозиторий (`emerald-ota-test/main/emerald/{incr}.json`). В `test_122_5`–`test_122_9` адрес пока ещё на основном канале `emerald-ota/main` — их ставят вручную полной OTA, автообновление в них не настроено. Текущая тестовая сборка — `test_122_9` (недавние HyperOS в Launcher3, AOD/keyguard 60 Гц, ADPF для SurfaceFlinger/HWUI, mtkpower_applist, форки догнаны до upstream lineage-24.0; сохранено из test_122_8: USB-режимы без adb, Dolby LunarisDolby, вибро-HAL 3 уровня, AOD, тач Goodix GT9916 B138, FOD B137, I10). Известное в test_122_9: в стиле HyperOS «Недавних» направление карточек зеркальное — исправление в следующей сборке; ставить только полной OTA (инкременталки в тест-канале нет).
- Файлы OTA — в релизах этого репозитория (тег `test_122_x`).
- Публикация: `OTA_REPO=RamDll/emerald-ota-test OTA_WORK=~/projects/emerald-ota-test publish_github.sh ...`
