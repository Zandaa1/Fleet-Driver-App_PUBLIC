<p align="center">
  <img src="docs/banner.png" alt="Fleet Driver App" width="100%">
</p>

<h1 align="center">Fleet Driver App</h1>

<p align="center">A Flutter app that takes a driver from sign-in to the end of a delivery: checks, checkpoints, receipts, location and chat with dispatch.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-3D5AFE?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-10112B?style=for-the-badge&logo=dart&logoColor=white" alt="Dart">
  <img src="https://img.shields.io/badge/SignalR-FF6B2C?style=for-the-badge" alt="SignalR">
  <img src="https://img.shields.io/badge/REST%20API-C6F432?style=for-the-badge" alt="REST API">
</p>

<p align="center"><a href="#features">Features</a> · <a href="#trip-flow">Trip flow</a> · <a href="#getting-started">Getting started</a> · <a href="#status">Status</a></p>

## Features

| Area | What the driver can do |
| --- | --- |
| **Sign-in** | Sign in and grant the needed permissions |
| **Trips** | See the dashboard, run checks before driving, and follow the arrival steps at each delivery checkpoint |
| **Receipts** | Photograph toll and fuel receipts; unsent expenses are queued on the phone |
| **Safety** | Report an incident, or trigger an SOS from the active trip |
| **Dispatch** | Chat with the dispatcher over SignalR |
| **Location** | Background location tracking during a trip |

## Trip flow

```mermaid
flowchart LR
    A[Sign in] --> B[Dashboard] --> C[Vehicle checks] --> D[Active trip] --> E[Delivery checkpoints] --> F[Post-ride check]
    D --> G[Toll and fuel receipts]
    D --> H[Incident report]
    B --> I[Dispatcher chat]
```

## Getting started

Requires Flutter with a Dart 3.11.1-compatible SDK and the platform toolchains.

```sh
flutter pub get
flutter analyze
flutter test
flutter run
```

Point the app at a backend with a compile-time setting:

```sh
flutter run --dart-define=API_BASE_URL=http://127.0.0.1:8080/
```

The default URL is `https://example.invalid/` and no backend is bundled. Use a host address and network policy that suit your emulator or device. The API paths and data classes define the service contract, including the SignalR chat hub. TLS validation uses platform defaults.

<details>
<summary><b>Development notes</b></summary>

<br>

Admin tools provide selected mock trip responses and offline UI controls. They do not replace the authentication, delivery or chat backend. Sample coordinates and images are placeholders.

GPS, camera access, background tracking, notifications and map launching require device permissions and platform testing. Captured locations and photos are stored locally or sent to the configured backend. Supply your own signing configuration and keep credentials and user data out of version control.

</details>

## Project structure

```text
lib/
  screens/    # One file per screen
  services/   # API, chat hub, background location, offline queue, mock backend
  models/     # Trip, ride, account and chat data
  utils/      # Theme, image picking, permission checks
```

## Status

This public copy has not yet been compiled, analyzed or tested on a device.

---

<p align="center">
  Built by <a href="https://zandaa.dev">Jason "Zandaa" Mangahas</a> ·
  <a href="https://github.com/Zandaa1">More projects</a> ·
  <a href="https://www.linkedin.com/in/jasonmangahas/">LinkedIn</a>
</p>
