# Установка

## Требования

- Raspberry Pi 3, 4 или 5;
- Raspberry Pi OS Bookworm, 32-bit или 64-bit;
- Python 3.11 или новее;
- подключение к сети во время установки зависимостей;
- свободный TCP-порт 8080;
- для Heltec: USB-кабель с линиями данных либо рабочий Bluetooth.

## Установка пакета

Скачайте актуальный `meshcore-pi-station_0.5.1_all.deb`, затем выполните:

```bash
sudo apt update
sudo apt install ./meshcore-pi-station_0.5.1_all.deb
sudo systemctl status meshcore-pi-station
```

Откройте `http://<IP-Raspberry-Pi>:8080`. IP-адрес можно узнать командой:

```bash
hostname -I
```

После установки приложение работает в режиме симулятора. Подключение реального радио и прошивка включаются отдельно.

## Обновление

```bash
sudo apt install ./meshcore-pi-station_<новая-версия>_all.deb
sudo systemctl restart meshcore-pi-station
```

История и настройки сохраняются в `/var/lib/meshcore-pi-station`.

## Удаление

```bash
sudo apt remove meshcore-pi-station
```

Каталог данных специально не удаляется автоматически. Перед его ручным удалением создайте резервную копию.
