# MeshCore Pi Station

MeshCore Pi Station is a self-hosted bilingual Raspberry Pi web companion for MeshCore radios connected over USB serial or Bluetooth Low Energy.

Current version: **0.5.1**.

It provides messaging, contacts, channels, packet monitoring, telemetry, geographic maps, radio configuration, HTTPS authentication, encrypted backups and authenticated Heltec V4 firmware flashing over USB.

Installing the Raspberry Pi package does not modify a connected board. Flashing is a separate, opt-in Settings operation. Regular application images are written at `0x10000`; `*merged.bin` images use a full erase and are written from `0x0`.

See the complete [English guide](https://github.com/enotikov/MeshCore-Pi-Station/blob/main/README_EN.md), or return to the [[Russian Wiki home|Home]].
