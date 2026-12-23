# Heimatdorf (PWA)

3D-Prototyp, läuft komplett im Browser (Three.js r128, lokal enthalten).

## Auf GitHub Pages veröffentlichen
1. Neues Repository anlegen und alle Dateien dieses Ordners ins Hauptverzeichnis hochladen.
2. Settings → Pages → Branch `main`, Ordner `/ (root)` → Save.
3. Nach ca. 1 Minute läuft es unter `https://<name>.github.io/<repo>/`.
4. Im Browser öffnen und "Zur Startseite hinzufügen" / "App installieren" wählen.

Lokal testen: `python3 -m http.server` und http://localhost:8000 öffnen (Service Worker braucht http/https, nicht file://).

Steuerung: WASD, Leertaste springen, Shift rennen/dashen, F Fuchs-Zeit, Q Zeitstopp, R zurückspulen, E sprechen, H Kapuze.
Nach Änderungen die Version in sw.js (`V`) hochzählen, damit der Cache erneuert wird.
