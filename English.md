# MeshCore Pi Station

MeshCore Pi Station is a self-hosted bilingual Raspberry Pi web companion for MeshCore radios connected over USB serial or Bluetooth Low Energy.

Current version: **0.9.0** — [release notes](https://github.com/enotikov/MeshCore-Pi-Station/blob/v0.9.0/docs/releases/0.9.0.md) and [installation package](https://github.com/enotikov/MeshCore-Pi-Station/raw/v0.9.0/dist/meshcore-pi-station_0.9.0_all.deb).

It provides messaging, contacts, channels, packet monitoring, telemetry, geographic maps, radio configuration, HTTPS authentication, encrypted backups and authenticated Heltec V4 firmware flashing over USB. Version 0.9.0 adds per-node link analytics, a unified health dashboard, Raspberry Pi power and memory diagnostics, global message search, manual radio reconnect, encrypted scheduled backups and a privacy-filtered support report. Outbound messages are limited consistently to 133 characters in both the browser and API.

## Initial login and upgrade

Use your existing permanent password. If none is configured, sign in with the configured username (default `meshcore`) and obtain the initial password locally on the Raspberry Pi:

```bash
sudo cat /var/lib/meshcore-pi-station/setup-token
```

The token persists across restarts until setup is completed. Set a permanent password of at least 12 characters; the token file is then removed. Password changes apply immediately and close existing WebSockets; connection and HTTPS changes require a service restart. Ten failed login attempts from a peer cause a temporary block until the end of a one-minute window.

Use a trusted local network for HTTP setup or configure TLS first. HTTP Basic and initial-access tokens do not encrypt traffic. There is no separate session management or logout button in this release.

## Message queue

Choose a queue lifetime of 15 minutes, 1 hour, 24 hours or 7 days. Click a message to cancel a queued send or retry a cancelled, expired, failed or unconfirmed message. Manual retry starts a new 24-hour lifetime. Expiry does not interrupt an active transmission.

A missing ACK or restart during sending results in “delivery unconfirmed”. It does not prove that the message was lost; retrying may produce a duplicate. No automatic RF retry follows an uncertain result. Channel “sent” is not recipient confirmation. Imported queued/sending messages are cancelled and require manual retry.

## Backups and recovery

Encrypted `.mcps` backups contain contacts, channel secrets, messages with delivery timelines and retention settings. They exclude connection/login configuration, BLE PINs, TLS files, maps, packet logs, statistics and radio identity. Identity has a separate encrypted export. Plain JSON backups expose channel secrets.

Restore validates and stages a merge on a separate SQLite copy before applying it. It does not delete records absent from the backup, but matching contacts/channels can be updated. It saves a pre-restore snapshot in `MESHCORE_DATA_DIR/recovery/before-restore-<id>.db`. Snapshots are unencrypted, access-restricted on Linux and not automatically removed; monitor disk space.

To roll back, stop the service, preserve the current database and any WAL/SHM files separately, copy the selected snapshot to `station.db`, ensure stale WAL/SHM files are absent, set owner `meshcore:meshcore` and permissions `0600`, then restart. Never replace an active database. Keep connection and TLS configuration in a separate protected backup.

## Verification

33 automated tests passed. Browser checks used the simulator; physical Raspberry Pi installation and Heltec testing were not performed during release preparation. In-app self-updates, full system archives and user-session management are deferred.

Installing the Raspberry Pi package does not modify a connected board. Flashing is a separate, opt-in Settings operation. Regular application images are written at `0x10000`; `*merged.bin` images use a full erase and are written from `0x0`.

See the complete [English guide](https://github.com/enotikov/MeshCore-Pi-Station/blob/main/README_EN.md), or return to the [[Russian Wiki home|Home]].
