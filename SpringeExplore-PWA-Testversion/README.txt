SPRINGE EXPLORE – lokaler PWA-Prototyp

Was diese Testversion kann:
- GPS-Standort auf einer Karte anzeigen (Safari muss Standort erlauben).
- Beim Bewegen Sechseckfelder mit ca. 100 m Spitze-zu-Spitze entdecken.
- Entdeckungen und Wegstrecke lokal im Browser auf dem Gerät speichern.
- JSON-Backup exportieren.
- Fortbewegungsart auswählen (wird in dieser frühen Version noch nicht automatisch erkannt).

Wichtig:
- Dies ist eine frühe Web-App/PWA-Testversion, keine native iOS-App.
- Sie muss über eine HTTPS-Adresse geöffnet werden, damit iPhone-Safari GPS und „Zum Home-Bildschirm“ zuverlässig unterstützt.
- Kartenkacheln und Leaflet werden aus dem Internet geladen. Die Entdeckungen bleiben lokal auf dem Gerät.
- GPS-Aufzeichnung läuft nur solange die Seite aktiv/geöffnet ist; kein verlässliches Tracking im Hintergrund.
- Noch kein Import, keine Freunde, keine automatische Fortbewegungserkennung und keine vollständige Offline-Karte.

Installation auf dem iPhone:
1. Den Inhalt dieses ZIPs bei einem HTTPS-Static-Hosting bereitstellen (z. B. GitHub Pages).
2. Die HTTPS-Adresse in Safari auf dem iPhone öffnen.
3. Standortfreigabe erlauben.
4. Teilen → „Zum Home-Bildschirm“.
5. App starten und „Standort freigeben & starten“ drücken.

Die ZIP-Datei allein lässt sich nicht direkt als iPhone-App installieren.
