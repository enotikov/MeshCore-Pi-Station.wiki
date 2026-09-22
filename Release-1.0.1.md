# MeshCore Pi Station 1.0.1

Дата выпуска: 22 сентября 2026 года.

Версия 1.0.1 повышает надёжность обновления и резервного копирования, защищает CSV от формул, исправляет загрузку OpenStreetMap и ограничивает историю пакетов в браузере. Установщик использует версии зависимостей из `uv.lock`, создаёт новое окружение отдельно и возвращает прежнее при неудачном запуске службы.

На физическом Raspberry Pi с Debian 13 проверены установка, повторное обновление, авторизованные API/WebSocket и USB serial. Heltec V4 сохранена в полный резервный образ, прошита официальной USB Companion 1.17.1 и подключена к станции. Для ESP32-S3 USB установщик добавляет `plugdev`, а для диагностики питания Raspberry Pi — `video`, если группы существуют. BLE, радиообмен и региональные настройки требуют отдельной проверки.

## Загрузка

- [GitHub Release 1.0.1](https://github.com/enotikov/MeshCore-Pi-Station/releases/tag/v1.0.1)
- [Установочный `.deb`](https://github.com/enotikov/MeshCore-Pi-Station/releases/download/v1.0.1/meshcore-pi-station_1.0.1_all.deb)
- [SHA-256](https://github.com/enotikov/MeshCore-Pi-Station/releases/download/v1.0.1/meshcore-pi-station_1.0.1_all.deb.sha256)
- [Полное двуязычное описание](https://github.com/enotikov/MeshCore-Pi-Station/blob/v1.0.1/docs/releases/1.0.1.md)

SHA-256 пакета: `f7ae3bd80cb69faddda04e4eedac362b0ecb1ebf22b536660f7982ac2221b42d`.

```bash
sha256sum -c meshcore-pi-station_1.0.1_all.deb.sha256
sudo apt install ./meshcore-pi-station_1.0.1_all.deb
```