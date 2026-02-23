# ProjektSphere · Dual iPhone Interface

Zwei iPhones Rücken an Rücken. Frontphone zeigt die 3D-Sphere, Backphone sendet Touch & Gyro via Firebase.

## URLs für die iPhones

| Gerät | URL |
|-------|-----|
| **Frontphone** | `https://[USERNAME].github.io/[REPO]/sphere-dual.html?role=front` |
| **Backphone** | `https://[USERNAME].github.io/[REPO]/sphere-dual.html?role=back` |

> `[USERNAME]` und `[REPO]` nach GitHub-Push eintragen.

## Setup

1. Repo auf GitHub erstellen
2. In Repo-Settings → Pages → Source: `main` / `root`
3. Beide URLs in Safari auf den jeweiligen iPhones öffnen (HTTPS nötig für Gyro-Permission)
4. Firebase Rules in der Console auf `read: true, write: true` setzen

## Gesten

| Geste | Gerät | Aktion |
|-------|-------|--------|
| 2 Finger auseinander | Backphone | Kamera taucht in Sphere ein |
| 2 Finger zusammen | Backphone | Kamera zieht zurück |
| Neigen | Backphone | Sphere-Rotation |
| Pinch | Frontphone | Sphere zoom |

## Latenz-Check

Im Browser-Devtools (Frontphone via Safari Web Inspector) erscheinen Logs:
```
[FB latency] 87ms
```
Ziel: unter 150ms. Liegt der Wert dauerhaft höher → Firebase-Region prüfen (aktuell: europe-west1).

## Firebase

Projekt: `akademische-bierprobe-2027`
DB-URL: `https://akademische-bierprobe-2027-default-rtdb.europe-west1.firebasedatabase.app`
Rules: Read/Write auf `true` setzen (Firebase Console → Realtime Database → Rules)
