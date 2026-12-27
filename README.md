# Fiare Vechi

Joc 3D original cu mașini, pentru telefon, direct în browser. Un singur fișier: `index.html`.

- Solo sau multiplayer (până la 4 telefoane), fiecare pentru el, primul la 7 distrugeri.
- Multiplayerul folosește WebRTC prin PeerJS; telefoanele se găsesc prin serverul public PeerJS.
- Grafica și sunetele sunt generate din cod, fără fișiere externe. Three.js, PeerJS și generatorul de QR se încarcă de pe jsDelivr.

Pentru test local: `python3 -m http.server` și deschide `http://localhost:8000`.
