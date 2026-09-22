# Установка

## Требования

- Raspberry Pi 3, 4 или 5;
- Raspberry Pi OS Bookworm, 32-bit или 64-bit;
- Python 3.11 или новее;
- подключение к сети во время установки зависимостей;
- свободный TCP-порт 8080;
- для Heltec: USB-кабель с линиями данных либо рабочий Bluetooth.

## Установка пакета

Скачайте пакет и контрольную сумму из каталога [GitHub Release v1.0.1](https://github.com/enotikov/MeshCore-Pi-Station/releases/tag/v1.0.1) в один каталог, затем выполните:

```bash
sha256sum -c meshcore-pi-station_1.0.1_all.deb.sha256
sudo apt update
sudo apt install ./meshcore-pi-station_1.0.1_all.deb
sudo systemctl status meshcore-pi-station
```

Откройте `http://<IP-Raspberry-Pi>:8080`. IP-адрес можно узнать командой:

```bash
hostname -I
```

После установки приложение работает в режиме симулятора. Если постоянный пароль не настроен, имя пользователя по умолчанию — `meshcore`, а пароль первого входа прочитайте на Raspberry Pi:

```bash
sudo cat /var/lib/meshcore-pi-station/setup-token
```

При первом открытии мастер предложит выбрать USB/BLE, язык, пользователя, постоянный пароль (не менее 12 символов) и локальный HTTPS. Пароль применяется сразу; изменения подключения и HTTPS — после перезапуска службы. Первый вход по HTTP выполняйте только в доверенной локальной сети либо заранее настройте TLS. См. [[безопасность|Security]].

## Обновление

```bash
sudo apt install ./meshcore-pi-station_<новая-версия>_all.deb
sudo systemctl restart meshcore-pi-station
```

История и настройки сохраняются в `/var/lib/meshcore-pi-station`.

Перед обновлением создайте [[резервную копию|Backup-and-Recovery]] и отдельно сохраните конфигурацию подключения, TLS и identity. Если в прежней версии пароль был пуст, после обновления вход потребует код из `setup-token`. Уже заданный постоянный пароль сохраняется. Версия 1.0.1 проверена автоматическими тестами и установлена на физический Raspberry Pi с Debian 13. Heltec V4 прошита официальной USB Companion 1.17.1 и подключена по USB serial; BLE, радиообмен и региональные настройки требуют отдельной проверки.

## Удаление

```bash
sudo apt remove meshcore-pi-station
```

Каталог данных специально не удаляется автоматически. Перед его ручным удалением создайте резервную копию.
