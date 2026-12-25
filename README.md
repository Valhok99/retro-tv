# Televizorul retro

Un mini televizor cu tub care rulează în browser.

- **CH1, CH2 și CH3:** playlisturile de YouTube
- **CH4 și CH5:** câte un clip de pe YouTube
- **CH6:** un serial de pe YouTube (playlist)
- **CH7:** bare de test
- **CH8:** teletext
- **CH9:** Pong alb-negru, primul la 11. Paleta se mișcă din butonul de volum, cu W/S, cu săgețile sau trăgând pe ecran.

## Ce mai știe

- **Canale puse din pagină:** la „Pune alt clip pe un canal” lipești un link de YouTube (clip sau playlist) și alegi canalul. Se salvează doar în browserul tău; „Revino la…” aduce înapoi canalul din fabrică.
- **Ținere de minte:** pornește pe ultimul canal, la ultimul volum și în ultima epocă.
- **Oprire automată:** după 15, 30, 60 sau 90 de minute, cu sunetul stins treptat la final (tasta T).
- **Închiderea emisiei:** la miezul nopții apar mira și imnul. Un clic pe ecran sau alt canal te lasă să te uiți mai departe. Se poate dezactiva din pagină.
- **Epoci:** anii '60 (alb-negru), '70 (lemn) și '90 (plastic), din pagină sau cu tasta E.

Canalele din fabrică se schimbă în fișierul `index.html`, în blocul `PLAYLISTS` de la începutul scriptului.

## Cum îl pui online cu GitHub Pages

1. Creează un repo nou pe GitHub (de exemplu `retro-tv`) și încarcă în el `index.html`.
2. Mergi la **Settings → Pages**. La „Branch” alege `main` și folderul `/ (root)`, apoi apasă **Save**.
3. După un minut sau două, televizorul e disponibil la `https://<user>.github.io/retro-tv/`.

## Cum îl încerci pe calculator

Dacă deschizi fișierul direct, cu dublu-clic, YouTube nu va rula. Pornește un mic server local din folderul cu fișierul:

    python -m http.server 8000

Apoi deschide în browser adresa http://localhost:8000
