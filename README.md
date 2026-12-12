# SnowBrawl

3D-First-Person-Schneeballschlacht auf einer fliegenden Winterinsel. Alles in `index.html` (Three.js, PeerJS, Web Audio).

## Spielen
Datei über GitHub Pages (Settings → Pages → Branch `main`) oder lokal im Browser öffnen.

- Modi: Snow-for-All, Team Snowball, Last Snowman Standing
- Online (Schnellsuche oder Raumcode) oder gegen Bots
- Desktop: WASD, Shift, Leertaste, Maus links werfen / rechts zielen, R formen, E Mauer
- Mobil: Joystick links, rechts wischen/tippen, Knöpfe für Werfen, Sprung, Formen, Mauer

## Technik
- Multiplayer: WebRTC (PeerJS), ein Spieler ist Host und rechnet Treffer, Bots und Regeln. Verlässt er das Match, endet es.
- HUB-Konto (Firebase `hub-infos`): Statistiken und Bestenlisten, wenn man auf `niemand-nxs.github.io` angemeldet ist.
- Logo ist als Bild in `index.html` eingebettet
- Titelsong `titelsong.mp3` läuft im Menü als nahtlose Schleife und leiser im Match (Regler „Musik“ in den Einstellungen und in der Pause)
