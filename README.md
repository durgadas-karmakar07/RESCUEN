<div align="center">

# RESCUEN

**A personal-safety Android app: one touch sends an SOS with your live location to family, emergency services and RESCUEN users within 1 km.**

![Status](https://img.shields.io/badge/status-live%20on%20Google%20Play-34A853)
![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Realtime%20%7C%20Storage-FFCA28?logo=firebase&logoColor=black)
![Android](https://img.shields.io/badge/Android-app-3DDC84?logo=android&logoColor=white)

[<img src="https://img.shields.io/badge/Get%20it%20on-Google%20Play-414141?logo=googleplay&logoColor=white&style=for-the-badge" alt="Get it on Google Play" height="36">](https://play.google.com/store/apps/details?id=com.officialrescuen.app)

[About](#about) · [Features](#features) · [How SOS works](#how-sos-works) · [Tech stack](#tech-stack) · [My role](#my-role) · [Results](#results)

</div>

---

## About

When someone feels unsafe, walking home late, waiting for a cab or travelling alone, there is rarely time to unlock the phone, open a messaging app and type where they are.

**RESCUEN** turns that into a single action. Pressing and holding the SOS button (or pressing the volume key three times, even when the phone is locked) raises an alert: a siren and vibration start, the user's live location goes to their emergency contacts, and nearby RESCUEN members within 1 km are notified so help can come from people who are already close.

RESCUEN is a team project and is **live on Google Play** (published under APURBA INFOTECH). I worked on it from **October 2025 to March 2026**, building the **Firebase backend and the app's UI** (see [My role](#my-role)).

> The app's source code is not public. This repository documents the project, its features and my part in it.

## Features

| Feature | What it does |
|---|---|
| **One-touch SOS** | Press and hold to start a siren, vibration and silent alerts. Pressing the volume key three times triggers SOS even when the phone is locked. |
| **Live location sharing** | Shares the user's live location with family and emergency contacts (up to 5), with a live map to follow them. |
| **1 km community radar** | Alerts nearby verified RESCUEN users within 1 km when someone raises an SOS. |
| **Emergency helplines** | One tap to call 112 (emergency), 1091 (women helpline) and 108 (ambulance). |
| **Evidence vault** | Records video with sound during an emergency, time-stamps the clips and keeps them in a PIN-protected vault. |
| **Follow-Me journey mode** | Watches a trip and asks if the user is safe when they stop for too long; with no answer, it raises an SOS automatically. |
| **Fake call** | Simulates a realistic incoming call to get out of an uncomfortable situation. |
| **AI safety assistant** | Answers safety questions, guides users through the app and can trigger SOS. |
| **Wellness hub** | Guides on self-defence, fitness, yoga and mental health. |
| **Everyday use** | Dark mode, multiple languages, works in the background, battery-aware location tracking. |

Feature list as published on the Google Play listing.

## How SOS works

```mermaid
flowchart LR
    A[User holds SOS<br/>or presses volume x3] --> B[Siren, vibration<br/>and silent alerts]
    B --> C[Live location sent to<br/>emergency contacts]
    B --> D[RESCUEN users<br/>within 1 km alerted]
    B --> E[One-tap call<br/>112 / 1091 / 108]
    C --> F[Family follows the<br/>user on a live map]
    D --> F
```

## Tech stack

| Layer | Technology |
|---|---|
| App | Flutter, Dart |
| Sign-in | Firebase Authentication |
| Data | Firebase real-time data sync (alerts, live location, contacts) |
| Files | Firebase Storage |
| Location | Device GPS with live location updates |
| Distribution | Google Play |

## My role

I was responsible for the **Firebase backend (database) and the UI**:

- Set up Firebase for sign-in, real-time data sync and storage.
- Designed how users, emergency contacts, alerts and live locations are stored and synced in real time.
- Built app screens in Flutter.

## Results

- **Live on Google Play** with **10+ installs** and a **4.8★ rating from 5 reviews** (as of November 2026).
- Data is encrypted in transit and users can request deletion of their data (from the Play Store data safety section).

## What I learned

- Designing a real-time data model where seconds matter: an alert has to reach contacts and nearby users immediately.
- Working with location data and the privacy questions that come with it.
- Building and shipping an Android app as part of a team, through to a public Play Store release.

## Links

- Google Play: [RESCUEN – The Ultimate Safety](https://play.google.com/store/apps/details?id=com.officialrescuen.app)
- My portfolio: [durgadas-karmakar07.github.io/portfolio-2](https://durgadas-karmakar07.github.io/portfolio-2/)

## Author

**Durgadas Karmakar**, B.Tech (IT) student, Bengal College of Engineering & Technology, Durgapur

- GitHub: [durgadas-karmakar07](https://github.com/durgadas-karmakar07)
- LinkedIn: [durgadas-karmakar](https://www.linkedin.com/in/durgadas-karmakar-60ab70429)
- Email: [durgadask96@gmail.com](mailto:durgadask96@gmail.com)
