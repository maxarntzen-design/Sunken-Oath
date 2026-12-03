# Sunken Oath

| Ordner/Datei | Was |
|---|---|
| `index.html` | Startseite mit zwei Knöpfen: Spiel und Testlabor |
| `spiel/index.html` | Neueste Spielversion (alles in einer Datei, läuft offline) |
| `testlabor/index.html` | Testlabor für Freunde: Tests bewerten, Feedback als .md exportieren |
| `.nojekyll` | Sorgt dafür, dass GitHub Pages alles unverändert ausliefert |

## Für Freunde
1. Startseite öffnen (GitHub-Pages-Link) oder `index.html` doppelklicken.
2. Spiel spielen, im Testlabor bewerten.
3. Testlabor: **▦ Labore → ⬇ Feedback exportieren**, Namen eintragen, Datei an Max schicken.

Bewertungen bleiben im Browser des jeweiligen Geräts gespeichert, auch nach Updates.

## Neue Version hochladen
Einfach `spiel/index.html` oder `testlabor/index.html` durch die neue Datei ersetzen (gleicher Name, gleicher Ordner), dann committen. Der Link bleibt gleich.

## GitHub Pages einschalten (einmalig)
Repository → Settings → Pages → Source: Branch `main`, Ordner `/ (root)` → Save.
Danach: `https://<benutzername>.github.io/<repo-name>/`
