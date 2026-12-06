# AtelierulTau.ro — Misiunea de Crăciun

Aventură Canvas 2D într-un singur `index.html`, fără instalare sau dependențe externe la rulare. Capitolul principal îl urmărește pe Eugen: caută produse în catalog, colectează scula și două consumabile, repară cinci jucării la banc și livrează-le înainte de miezul nopții.

## Pornire și controale
Deschide index.html local sau pe GitHub Pages. WASD/săgeți ori D-pad pentru mers; tap/click pe culoar pentru traseu; Space/DASH pentru sprint; E pentru interacțiunea apropiată. Butonul principal indică obiectivul și traseul. Hartă completă comută camera. Intro-ul și finalul sunt animate și pot fi sărite. Sunetul se activează din butonul ♫; pauza oprește ceasul și sunetul.

O seară de șase ore virtuale durează maximum zece minute de joc activ. Ceasul merge de cinci ori mai încet în catalog. Pierderile de timp se aplică la ratări, întâlnirea cu Piko și apelul ratat al lui Sebi. Pauza sau trecerea în altă fereastră suspendă jocul.

## Ediția bonus Halloween
Prima partidă de Crăciun terminată, câștigată sau pierdută, deblochează Halloween. Se memorează local în browser. Originalul `src/client-game.html` este inclus integral într-un iframe izolat; grafica, mecanicile și cele 31 de grupuri de teste originale nu au fost modificate. Butonul de întoarcere distruge cadrul pentru a opri complet audio-ul lui.

## Catalog real, offline
81 de produse de pe atelierultau.ro, verificate la 6 decembrie 2026: SKU, denumire, marcă, preț, disponibilitate, link și zonă de colectare. Sunt date istorice, nu promisiuni de stoc sau preț curent. Nicio comandă sau plată reală nu este efectuată. În joc potrivirea este didactică, pe categorii; pentru compatibilitatea tehnică exactă se verifică pagina produsului.

## Surse și verificare
- `src/christmas-shell.html`: interfață responsive.
- `src/christmas-engine.js`: fizică, trasee, ceas, inventar, reparații, timeline.
- `src/christmas-art.js`: hartă, personaje articulate și cinematice procedurale.
- `src/christmas-ui.js`: input, audio, catalog și capitole.
- `src/christmas-catalog.json`: instantaneul catalogului verificat.
- `src/client-game.html`: Halloween original, neschimbat.

Build offline: `python tools/build-game.py`.
Teste originale: `node qa/game.test.cjs`.
Teste noi: `node qa/christmas.test.cjs` (19 grupuri, inclusiv o partidă completă pe traseele reale).
Refresh opțional de catalog, necesită rețea, requests și beautifulsoup4: `python tools/refresh-christmas-catalog.py`. Datele noi trebuie revizuite înainte de build.

`game-sources.zip` conține sursele, catalogul și testele celor două capitole. Testele automate nu înlocuiesc verificarea pe telefoane reale, în special Safari/iOS, audio și performanța pe dispozitive mai vechi.
