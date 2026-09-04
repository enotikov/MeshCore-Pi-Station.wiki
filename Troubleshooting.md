# Диагностика

## Состояние службы

```bash
sudo systemctl status meshcore-pi-station
sudo journalctl -u meshcore-pi-station -n 200 --no-pager
```

## Проверка API

Для HTTP без авторизации:

```bash
curl http://127.0.0.1:8080/api/status
```

Для HTTPS и входа по паролю:

```bash
curl -k -u meshcore:ВАШ_ПАРОЛЬ https://127.0.0.1:8080/api/status
```

## Heltec не обнаружена по USB

```bash
lsusb
ls -l /dev/serial/by-id/ /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
groups meshcore
```

Проверьте USB-кабель, питание и наличие группы `dialout` у пользователя `meshcore`.

## BLE не подключается

```bash
systemctl status bluetooth
bluetoothctl scan on
```

Попробуйте указать MAC-адрес вместо `auto`. Убедитесь, что установлена именно BLE Companion Firmware и Bluetooth платы исправен.

## Ошибка прошивки

- убедитесь, что файл предназначен для Heltec V4 / ESP32-S3;
- обычный `.bin` выбирайте в режиме обновления, `merged.bin` — в полном режиме;
- закройте другие приложения, использующие serial-порт;
- попробуйте снизить `MESHCORE_FIRMWARE_BAUD` до `115200`;
- при необходимости переведите ESP32-S3 в download mode кнопками платы и повторите операцию;
- не отключайте питание после начала очистки flash.
