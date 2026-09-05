# Конфигурация

Основной файл Raspberry Pi: `/etc/default/meshcore-pi-station`. Мастер сохраняет управляемые им параметры с правами `0600` в `/var/lib/meshcore-pi-station/station.json`; они имеют приоритет над одноимёнными параметрами окружения. Изменения файлов, транспорта и HTTPS требуют `sudo systemctl restart meshcore-pi-station`. Пароль, сохранённый в мастере, действует сразу и требует повторного входа.

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `MESHCORE_HOST` | `0.0.0.0` | Адрес веб-сервера |
| `MESHCORE_PORT` | `8080` | HTTP- или HTTPS-порт |
| `MESHCORE_DATA_DIR` | `/var/lib/meshcore-pi-station` | SQLite и данные приложения |
| `MESHCORE_TRANSPORT` | `mock` | `mock`, `serial` или `ble` |
| `MESHCORE_SERIAL_PORT` | `auto` | Автопоиск USB или явный путь |
| `MESHCORE_SERIAL_BAUD` | `115200` | Скорость Companion serial |
| `MESHCORE_BLE_ADDRESS` | `auto` | Автопоиск BLE или MAC-адрес |
| `MESHCORE_BLE_PIN` | пусто | Необязательный PIN |
| `MESHCORE_RADIO_DEBUG` | `false` | Диагностический лог транспорта |
| `MESHCORE_WEB_USERNAME` | `meshcore` | Пользователь веб-интерфейса |
| `MESHCORE_WEB_PASSWORD` | пусто | Постоянный пароль; при отсутствии используется код первого входа из `setup-token` |
| `MESHCORE_TLS_CERT` | пусто | PEM-сертификат HTTPS |
| `MESHCORE_TLS_KEY` | пусто | Закрытый PEM-ключ HTTPS |
| `MESHCORE_TLS_KEY_PASSWORD` | пусто | Пароль зашифрованного ключа |
| `MESHCORE_FIRMWARE_FLASH` | `false` | Разрешить прошивку через веб-интерфейс |
| `MESHCORE_FIRMWARE_BAUD` | `460800` | Скорость `esptool` |
| `MESHCORE_FIRMWARE_CATALOG_URL` | `builtin` | Встроенный либо внешний HTTPS-каталог прошивок |
| `MESHCORE_MESSAGE_RETRY_SECONDS` | `10` | Интервал проверки очереди, секунд |
| `MESHCORE_MESSAGE_MAX_ATTEMPTS` | `5` | Устаревший параметр: автоматические повторы неопределённой передачи отключены |
| `MESHCORE_HISTORY_DAYS` | `30` | Срок хранения истории |
| `MESHCORE_PACKET_HISTORY_LIMIT` | `10000` | Лимит событий пакетов |
| `MESHCORE_STATS_HISTORY_LIMIT` | `1440` | Лимит отсчётов статистики |
| `MESHCORE_MBTILES_PATH` | пусто | Локальная карта MBTiles |
| `MESHCORE_TILE_URL` | OpenStreetMap | Сетевая подложка карты |

## HTTPS

Вход защищает и HTTP API, и WebSocket. Код первого входа не заменяет шифрование TLS. См. [[первый вход и смена пароля|Security]].

Создать локальный самоподписанный сертификат:

```bash
sudo /usr/lib/meshcore-pi-station/scripts/generate_tls.sh
```

Пример настройки:

```ini
MESHCORE_WEB_USERNAME=operator
MESHCORE_WEB_PASSWORD=замените-на-длинный-уникальный-пароль
MESHCORE_TLS_CERT=/var/lib/meshcore-pi-station/tls/server.crt
MESHCORE_TLS_KEY=/var/lib/meshcore-pi-station/tls/server.key
```

После перезапуска откройте `https://<IP-Raspberry-Pi>:8080`. Для самоподписанного сертификата браузер покажет предупреждение. Для публичного доступа используйте доверенный сертификат или VPN.

## Автономная карта

```ini
MESHCORE_MBTILES_PATH=/var/lib/meshcore-pi-station/maps/region.mbtiles
```

Локальная MBTiles-подложка имеет приоритет над сетевой.
