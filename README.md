# Televizorul retro

Un mini televizor cu tub care rulează în browser.

- **CH1, CH2 și CH3:** playlisturile de YouTube
- **CH4 și CH5:** câte un clip de pe YouTube
- **CH6:** un serial de pe YouTube (playlist)
- **CH7:** bare de test
- **CH8:** teletext
- **CH9:** canal liber

Playlisturile și clipurile se schimbă în fișierul `index.html`, în blocul `PLAYLISTS` de la începutul scriptului.

## Cum îl pui online cu GitHub Pages

1. Creează un repo nou pe GitHub (de exemplu `retro-tv`) și încarcă în el `index.html`.
2. Mergi la **Settings → Pages**. La „Branch” alege `main` și folderul `/ (root)`, apoi apasă **Save**.
3. După un minut sau două, televizorul e disponibil la `https://<user>.github.io/retro-tv/`.

## Cum îl încerci pe calculator

Dacă deschizi fișierul direct, cu dublu-clic, YouTube nu va rula. Pornește un mic server local din folderul cu fișierul:

    python -m http.server 8000

Apoi deschide în browser adresa http://localhost:8000
