# MeshCore Pi Station 0.9.0

Дата выпуска: **5 сентября 2026 года**.

Версия 0.9.0 развивает станцию в сторону эксплуатации и анализа качества mesh-сети.

## Что нового

- аналитика качества связи по каждому узлу за 24 часа, 7 или 30 дней: SNR, RSSI, RX/TX, подтверждение прямых сообщений, задержка, hops и последняя активность;
- оптимизированная агрегация в SQLite без загрузки полной истории пакетов в память Raspberry Pi;
- единый экран состояния радио, очереди сообщений, базы данных и автоматических копий;
- диагностика памяти, пониженного напряжения, ограничения частоты, температуры и throttling Raspberry Pi;
- ручное переподключение Heltec, блокируемое во время прошивки;
- глобальный поиск сообщений по тексту, узлу или каналу, статусу и датам;
- автоматические зашифрованные копии с расписанием, ротацией, скачиванием и восстановлением;
- диагностический отчёт без сообщений, координат, контактов, паролей и ключей;
- единый лимит исходящего сообщения: 133 символа в браузере и API.

## Загрузка и установка

- [Установочный `.deb`](https://github.com/enotikov/MeshCore-Pi-Station/raw/v0.9.0/dist/meshcore-pi-station_0.9.0_all.deb)
- [SHA-256](https://github.com/enotikov/MeshCore-Pi-Station/raw/v0.9.0/dist/meshcore-pi-station_0.9.0_all.deb.sha256)
- [Полное двуязычное описание](https://github.com/enotikov/MeshCore-Pi-Station/blob/v0.9.0/docs/releases/0.9.0.md)

```bash
sha256sum -c meshcore-pi-station_0.9.0_all.deb.sha256
sudo apt install ./meshcore-pi-station_0.9.0_all.deb
sudo systemctl status meshcore-pi-station
```

Обновление сохраняет SQLite-базу и конфигурацию. Перед установкой создайте парольную `.mcps`-копию и отдельно сохраните identity. Для аварийного восстановления автоматических `.mcpsa` сохраните файл `automatic-backup.key`.

## Проверка

Пройдено 33 автоматических теста; интерфейс проверен в браузере с симулятором. Установка на физическую Raspberry Pi и испытания с реальным Heltec при подготовке релиза не выполнялись.

English release notes are included in the [repository documentation](https://github.com/enotikov/MeshCore-Pi-Station/blob/v0.9.0/docs/releases/0.9.0.md).
