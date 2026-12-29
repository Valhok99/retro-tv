# Televizorul retro

Un mini televizor cu tub care rulează în browser.

- **CH1, CH2 și CH3:** playlisturile de YouTube
- **CH4 și CH5:** câte un clip de pe YouTube
- **CH6:** un serial de pe YouTube (playlist)
- **CH7:** bare de test
- **CH8:** teletext, cu programul canalelor, vremea și cursul BNR
- **CH9:** Pong alb-negru, primul la 11. Paleta se mișcă din butonul de volum, cu W/S, cu săgețile sau trăgând pe ecran.

## Ce mai știe

- **Canale puse din pagină:** la „Pune alt clip pe un canal” lipești un link de YouTube (clip sau playlist) și alegi canalul. Se salvează doar în browserul tău; „Revino la…” aduce înapoi canalul din fabrică.
- **Program după ceas:** canalele de YouTube emit și când nu te uiți, ca la televizor. Dacă pui pauză sau sari la alt clip, ieși din emisie; „Revino la emisie” (tasta D) te duce înapoi. Se poate dezactiva din pagină.
- **Teletext:** 100 index, 101 ce rulează acum și ce urmează, 111–119 programul fiecărui canal, 200 vremea, 300 cursul BNR, 400 ajutor. Scrii trei cifre sau apeși pe un rând.
- **Telecomandă pe telefon:** apasă „Telecomandă pe telefon” și scanează codul QR. Pagina televizorului trebuie să rămână deschisă.
- **Canale printr-un link:** „Trimite canalele printr-un link” face un link și un cod QR cu canalele puse de tine. Cine îl deschide alege dacă le pune pe televizorul lui.
- **Ținere de minte:** pornește pe ultimul canal, la ultimul volum și în ultima epocă.
- **Oprire automată:** după 15, 30, 60 sau 90 de minute, cu sunetul stins treptat la final (tasta T).
- **Închiderea emisiei:** la miezul nopții apar mira și imnul. Un clic pe ecran sau alt canal te lasă să te uiți mai departe. Se poate dezactiva din pagină.
- **Epoci:** anii '60 (alb-negru), '70 (lemn) și '90 (plastic), din pagină sau cu tasta E.

Canalele din fabrică se schimbă în fișierul `index.html`, în blocul `PLAYLISTS` de la începutul scriptului.

## Servicii folosite

Toate sunt gratuite și fără cont. Dacă unul nu merge, restul televizorului funcționează în continuare.

- [Open-Meteo](https://open-meteo.com/) pentru vreme (gratuit pentru uz necomercial)
- [cursbnr.ro](https://www.cursbnr.ro/api/v1/doc-ro.html) pentru cursul BNR
- [PeerJS](https://peerjs.com/) pentru legătura dintre telefon și televizor; comenzile merg apoi direct între ele
- jsDelivr pentru bibliotecile PeerJS și qrcode-generator, încărcate doar când deschizi telecomanda sau un cod QR

## Cum îl pui online cu GitHub Pages

1. Creează un repo nou pe GitHub (de exemplu `retro-tv`) și încarcă în el `index.html`.
2. Mergi la **Settings → Pages**. La „Branch” alege `main` și folderul `/ (root)`, apoi apasă **Save**.
3. După un minut sau două, televizorul e disponibil la `https://<user>.github.io/retro-tv/`.

## Cum îl încerci pe calculator

Dacă deschizi fișierul direct, cu dublu-clic, YouTube nu va rula. Pornește un mic server local din folderul cu fișierul:

    python -m http.server 8000

Apoi deschide în browser adresa http://localhost:8000
