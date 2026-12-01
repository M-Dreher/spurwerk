# Spurwerk – GPS Tractor Guidance

Spurwerk ist eine Android-App für GPS-Spurführung, Feldverwaltung und
Arbeitsdokumentation in kleinen und mittleren landwirtschaftlichen Betrieben.

Dieses Repository enthält nur die öffentlichen Begleitdateien der App. Der
Quellcode der App ist nicht Teil dieses Repositorys.

## Inhalt

| Datei | Zweck |
|---|---|
| `datenschutz.md` / `datenschutz.html` | Datenschutzerklärung der App |
| `anleitung.md` / `anleitung.html` | Anleitung: ohne und mit RTK, Stromversorgung, SAPOS |
| `modelle/vosk-model-small-de-0.15.zip` | Sprachmodell für die Sprachsteuerung |

## Datenschutz

Die Datenschutzerklärung liegt in [`datenschutz.md`](datenschutz.md). Als
Webseite: [`datenschutz.html`](datenschutz.html).

Kurz gesagt: Spurwerk speichert alle Daten nur auf dem eigenen Gerät. Es gibt
kein Nutzerkonto, keine Werbung und keine Verhaltensauswertung.

## Sprachmodell

Die Sprachsteuerung arbeitet offline mit dem Spracherkennungsmodell
**vosk-model-small-de-0.15** (Deutsch, klein) von
[Alpha Cephei](https://alphacephei.com/vosk/models). Die Sprachaufnahme wird
auf dem Gerät verarbeitet und nicht übertragen.

- Quelle: <https://alphacephei.com/vosk/models/vosk-model-small-de-0.15.zip>
- Lizenz des Modells: Apache License 2.0
- Das Modell wird unverändert bereitgestellt.

## Kontakt

Martin Dreher, info.mdreher@gmx.de
