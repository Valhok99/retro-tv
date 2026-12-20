# Televizorul retro

Un mini televizor cu tub care rulează în browser.

- **CH1, CH2 și CH3:** playlisturile de YouTube
- **CH4:** un video de pe dispozitivul tău
- **CH5:** bare de test
- **CH6:** apus la mare
- **CH7:** teletext
- **CH8:** canal liber

Playlisturile se schimbă în fișierul `index.html`, în blocul `PLAYLISTS` de la începutul scriptului.

## Cum îl pui online cu GitHub Pages

1. Creează un repo nou pe GitHub (de exemplu `retro-tv`) și încarcă în el `index.html`.
2. Mergi la **Settings → Pages**. La „Branch” alege `main` și folderul `/ (root)`, apoi apasă **Save**.
3. După un minut sau două, televizorul e disponibil la `https://<user>.github.io/retro-tv/`.

## Cum îl încerci pe calculator

Dacă deschizi fișierul direct, cu dublu-clic, YouTube nu va rula. Pornește un mic server local din folderul cu fișierul:

    python -m http.server 8000

Apoi deschide în browser adresa http://localhost:8000
