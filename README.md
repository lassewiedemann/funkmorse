# Funkalphabet & Morse – Web-App (PWA)

Lern-App für NATO-Alphabet, Morse, DIN 5009, Braille und Q-Schlüssel.
Läuft nach dem ersten Aufruf komplett offline und lässt sich auf iOS über
„Zum Home-Bildschirm“ wie eine App installieren.

## Inhalt

| Datei | Zweck |
|---|---|
| `index.html` | die App (alles in einer Datei) |
| `manifest.json` | Name, Farben, Vollbildmodus, Icons |
| `sw.js` | Service Worker: speichert alles für den Offline-Betrieb |
| `icons/` | App-Icons, inkl. `apple-touch-icon.png` für iOS |
| `fonts/` | Schrift Barlow, lokal statt von Google Fonts (SIL Open Font License) |

## Veröffentlichen mit GitHub Pages (kostenlos)

1. Auf GitHub ein neues **öffentliches** Repository anlegen, z. B. `funkmorse`.
2. Den **Inhalt** dieses Ordners ins Repo laden (so, dass `index.html` ganz oben liegt):
   ```bash
   git init && git add . && git commit -m "Funkalphabet & Morse"
   git branch -M main
   git remote add origin https://github.com/DEIN-NAME/funkmorse.git
   git push -u origin main
   ```
   Alternativ im Browser: *Add file → Upload files* und alles reinziehen.
3. Im Repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   Branch `main`, Ordner `/ (root)`, speichern.
4. Nach ein bis zwei Minuten läuft die App unter
   `https://DEIN-NAME.github.io/funkmorse/`.

Netlify oder Cloudflare Pages gehen genauso: Ordner hochladen bzw. Repo verbinden, ohne Build-Schritt.

## Auf dem iPhone installieren

1. Die Adresse in **Safari** öffnen und einmal kurz warten (dann ist alles für offline gespeichert).
2. **Teilen → Zum Home-Bildschirm → Hinzufügen.**
3. Ab jetzt die App **vom Home-Bildschirm** starten. Sie läuft im Vollbild ohne Safari-Leisten.

Hinweis: Auf iOS hat die installierte App einen eigenen Speicher, getrennt von Safari.
Fortschritt aus einem Safari-Tab landet also nicht automatisch in der App – dafür gibt es Export/Import.

## Fortschritt übertragen (z. B. aus dem Claude-Artifact)

1. In der alten Version unten bei **Fortschritt → „Fortschritt sichern oder übertragen“** auf
   **Code erzeugen** und **Kopieren** tippen.
2. In der neuen App an derselben Stelle den Code einfügen und **Importieren** tippen.

Beim Zusammenführen gewinnt pro Zeichen der Stand mit mehr Antworten; Einstellungen
(Tempo, Tonhöhe usw.) werden übernommen. In der PWA kannst du den Stand zusätzlich als
Datei speichern und wieder laden – ab und zu sichern schadet nicht.

## Updates

- **Nur `index.html` geändert:** einfach hochladen. Die App holt sich die Seite online
  immer frisch (offline nimmt sie die gespeicherte Version).
- **Icons, Schriften oder andere Dateien geändert:** zusätzlich in `sw.js` die Zeile
  `const CACHE = 'funkmorse-v1'` hochzählen (`v2`, `v3` …), sonst bleibt der alte Stand im Cache.

## Lokal testen

```bash
python3 -m http.server 8080
# → http://localhost:8080
```
oder mit Docker:
```bash
docker run --rm -p 8080:80 -v "$PWD":/usr/share/nginx/html:ro nginx:alpine
```
Service Worker funktionieren nur über **HTTPS** oder auf `localhost`. Fürs iPhone im
Heimnetz reicht eine IP-Adresse also nicht – dafür GitHub Pages o. Ä. nehmen
oder einen Reverse-Proxy mit Zertifikat (z. B. Caddy) davorsetzen.
