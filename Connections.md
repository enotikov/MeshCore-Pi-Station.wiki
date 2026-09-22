# Подключение Heltec

Настроить подключение можно в «Настройки → Подключение станции → Открыть мастер». Параметры мастера из `station.json` имеют приоритет над `/etc/default/meshcore-pi-station`: если вы уже использовали мастер, меняйте подключение через него. После смены USB/BLE и адреса перезапустите службу. Примеры ниже относятся к настройке через файл окружения при отсутствии перекрывающих значений в `station.json`.

## USB Companion Radio

Посмотрите доступные serial-порты:

```bash
ls -l /dev/serial/by-id/ /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
```

Откройте `/etc/default/meshcore-pi-station`:

```ini
MESHCORE_TRANSPORT=serial
MESHCORE_SERIAL_PORT=auto
MESHCORE_SERIAL_BAUD=115200
```

Примените настройки:

```bash
sudo systemctl restart meshcore-pi-station
sudo journalctl -u meshcore-pi-station -f
```

Служебный пользователь `meshcore` автоматически включается в `dialout`, а также в `plugdev` для native USB ESP32-S3 и `video` для диагностики питания Raspberry Pi, если эти группы существуют.

## Bluetooth Low Energy

```bash
sudo systemctl enable --now bluetooth
bluetoothctl scan on
```

В конфигурации задайте:

```ini
MESHCORE_TRANSPORT=ble
MESHCORE_BLE_ADDRESS=auto
MESHCORE_BLE_PIN=
```

Значение `auto` ищет устройство, имя которого начинается с `MeshCore`. Для точного выбора можно указать MAC-адрес, например `AA:BB:CC:DD:EE:FF`. PIN заполняется только тогда, когда его требует Companion Firmware.

Если Bluetooth на Heltec аппаратно неисправен, используйте USB serial. Прошивка платы также выполняется только через USB.
