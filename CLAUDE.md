# Regeln für Claude – Sunken Oath (Repository)

Besitzer: Max Arntzen. Antworten auf Deutsch, kurz, Tabellen mit klaren Beschriftungen.

## Was hier liegt
| Pfad | Inhalt |
|---|---|
| `index.html` | Startseite (Spiel / Testlabor) |
| `spiel/index.html` | Neueste Spielversion, eine Datei, alles eingebettet |
| `testlabor/index.html` | Testlabor für Freunde mit „⬇ Feedback exportieren“ (.md) |
| `.nojekyll` | Für GitHub Pages, nicht löschen |

Lokaler Ordner bei Max (MacBook): `/Users/maximilian/Claude Games Max/Sunken Oath` – ist ein Git-Repository (`.git` im Ordner, `origin` = dieses Repo).
Freunde-Link (GitHub Pages, Branch `main`): https://maxarntzen-design.github.io/Sunken-Oath/

## Neue Version: IMMER zuerst lokal, dann GitHub (gilt ab 03.12.2026)
1. **Ordner verbinden:** Ist der lokale Ordner im Chat nicht verbunden, vor dem Bauen per Ordner-Freigabe anfragen. Git im Ordner braucht die Lösch-Erlaubnis (einmal pro Chat anfragen).
2. **Zuerst lokal anlegen:** Neue Version in den lokalen Ordner schreiben und dort auf einem neuen Branch `version/JJJJ-MM-TT-kurzname` committen (nennt Max einen Namen, diesen nehmen). Der Ordner bleibt danach auf diesem Branch stehen – im Ordner liegt also immer die neueste Version.
3. **Dann hochladen:** Genau diesen Commit zu GitHub pushen (aus dem Ordner gibt es keinen Login: `git bundle` im Ordner → Cloud-Kopie → push; so bleibt der Commit identisch). Danach im Ordner `git fetch`, damit Ordner und GitHub gleich sind.
4. **Ohne extra Nachfrage**, aber **`main` nur auf Zuruf** („als neue main“, „übernimm nach main“). `main` ist die Version, die alle Freunde sehen. Wird eine Version nach `main` übernommen, Ordner danach auf `main` stellen.
5. **Vor jedem Upload prüfen:** lädt ohne Fehler, Layout-Screenshots 360/390/412 px und Desktop, Export im Testlabor funktioniert. Ungeprüftes nie hochladen.
6. Nach dem Upload melden: Branch-Name, Link, „Geprüft / Nicht geprüft“ (Handy, Gefühl, Ton immer als nicht geprüft).
7. Nichts löschen (außer Gits eigene Hilfsdateien), keine Force-Pushes.

## „Starte das Spiel“
Auf Zuruf die lokale `spiel/index.html` (bzw. `testlabor/index.html`) aus Max' Ordner auf seinem Mac starten: per Computer-Steuerung im Finder öffnen (öffnet im Standardbrowser). Klappt das nicht, die gleiche Version aus GitHub im eingebauten Browser öffnen und das kurz sagen.

## Inhaltsregeln
- Testlabor: Stationsnummern nie ändern, kaputte Tests unter gleicher Nummer reparieren, Lücken bleiben.
- Feedback von Freunden wird nur gesammelt, nicht ungefragt eingebaut.
- Alles muss am Handy und am Rechner funktionieren.
