# Snookiepaint

Persönliche Zeichen-App als Webapp für iPad und iPhone.

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, zum Beispiel `snookiepaint`.
2. Alle Dateien aus diesem Ordner hochladen (Add file › Upload files):
   `index.html`, `config.js`, `sw.js`, `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `README.md`.
3. Im Repository unter **Settings › Pages** bei *Source* „Deploy from a branch“ wählen, Branch `main`, Ordner `/ (root)`, speichern.
4. Nach ein bis zwei Minuten läuft die App unter `https://DEINNAME.github.io/snookiepaint/`.

GitHub Pages ist auch mit einem privaten Repository nur bei bezahlten GitHub-Plänen möglich. Bei einem kostenlosen Konto muss das Repository öffentlich sein. Deine Bilder liegen trotzdem nur auf deinem Gerät.

## Auf iPad oder iPhone installieren

1. Die Adresse in **Safari** öffnen.
2. Auf **Teilen** tippen und **Zum Home-Bildschirm** wählen.
3. Die App startet dann im Vollbild mit dem Katzen-Icon und funktioniert auch offline.

## Wo sind meine Bilder?

Die Galerie wird im Speicher der installierten App auf dem Gerät gesichert. Wenn du die App vom Home-Bildschirm löschst, sind auch die Bilder weg. Wichtige Bilder deshalb über **Teilen › Sichern / Teilen** in Fotos oder Dateien sichern.

## Update einspielen

Einfach die neue `index.html` im Repository ersetzen. Die App lädt beim nächsten Start mit Internet die neue Version.

## Server / Anmeldung (optional)
In `config.js` die Adresse deines Servers eintragen (z. B. `https://vm.tailnet.ts.net:8443`). Bleibt sie leer, speichert die App nur lokal auf dem Gerät.
Server-Einrichtung: siehe `server/ANLEITUNG-SERVER.md` im Projektordner.
