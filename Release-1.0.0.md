# MeshCore Pi Station 1.0.0

Дата выпуска: **5 сентября 2026 года**.

Версия 1.0.0 закрепляет стабильную основу локальной станции MeshCore.

## Что нового

- центр активных предупреждений с уровнями важности и подтверждением;
- графики RSSI, SNR и числа пакетов за 24 часа, 7 или 30 дней;
- фильтрация аналитики по конкретному узлу;
- история маршрутов с направлением, временем, hops и доступным path;
- безопасная проверка текущего GitHub Release;
- только HTTPS-ссылки на `.deb` и `.sha256`, без автоматического запуска `apt`;
- сохранены поиск, резервные копии, диагностика, прошивка Heltec и лимит сообщения 133 символа.

## Загрузка

- [Установочный `.deb`](https://github.com/enotikov/MeshCore-Pi-Station/raw/v1.0.0/dist/meshcore-pi-station_1.0.0_all.deb)
- [SHA-256](https://github.com/enotikov/MeshCore-Pi-Station/raw/v1.0.0/dist/meshcore-pi-station_1.0.0_all.deb.sha256)
- [Полное двуязычное описание](https://github.com/enotikov/MeshCore-Pi-Station/blob/v1.0.0/docs/releases/1.0.0.md)

```bash
sha256sum -c meshcore-pi-station_1.0.0_all.deb.sha256
sudo apt install ./meshcore-pi-station_1.0.0_all.deb
sudo systemctl status meshcore-pi-station
```

Пройдено 36 автоматических тестов. По решению владельца проекта физические испытания Raspberry Pi и Heltec для этого релиза пропущены.
