# AtelierulTau.ro — Misiunea de Crăciun

Aventură Canvas 2D într-un singur `index.html`, fără instalare sau dependențe externe la rulare. Eugen alege produsele la Recepție și Vânzări. Piko aduce fiecare produs la banc cât timp alegi restul setului. Verifică setul și apasă în verde pentru a-l ajuta pe Tobi să repare. După cinci jucării, mergi la ieșire.

## Cursa lui Piko
Ai 90 de secunde pentru trei seturi de câte trei produse. Urmărește fotografia din obiectiv și atinge produsul potrivit pe hartă sau aleargă spre el. O alegere greșită costă 3 secunde. Doar în această cursă poți trece între showroom și depozit în rolul lui Piko.

## Pornire și controale
Deschide index.html local sau pe GitHub Pages. WASD/săgeți ori D-pad pentru mers; tap/click pe culoar pentru traseu; Space/DASH pentru sprint; E pentru interacțiunea apropiată. Butonul principal indică obiectivul și traseul. Hartă completă comută camera. Intro-ul și finalul sunt animate și pot fi sărite. Sunetul se activează din butonul ♫; pauza oprește ceasul și sunetul.

O seară de șase ore virtuale durează maximum zece minute de joc activ. Ceasul merge de cinci ori mai încet în catalog. Pierderile de timp se aplică la ratări. Moșul, Tobi și Piko rămân personaje ale poveștii; ceilalți angajați nu apar în Crăciun. Pauza sau trecerea în altă fereastră suspendă jocul.

## Ediția bonus Halloween
Prima partidă de Crăciun terminată, câștigată sau pierdută, deblochează Halloween. Se memorează local în browser. Originalul `src/client-game.html` este inclus integral într-un iframe izolat; grafica, mecanicile și cele 31 de grupuri de teste originale nu au fost modificate. Butonul de întoarcere distruge cadrul pentru a opri complet audio-ul lui.

## Catalog real, offline
83 de produse de pe atelierultau.ro, verificate la 6 decembrie 2026: SKU, denumire, marcă, preț, disponibilitate, link și zonă de colectare. Sunt date istorice, nu promisiuni de stoc sau preț curent. Nicio comandă sau plată reală nu este efectuată. Coșul se validează prin liste explicite de capabilități verificate: talpă/disc de 125 mm, abraziv manual P220, prindere T și tipul de tăietură, burghiu pentru lemn de 3 mm și bit PH2. Produsele neverificate pentru aceste reparații nu sunt acceptate doar fiindcă au un cuvânt asemănător în nume. Demonstrațiile sunt schematice, pe o piesă fixată, cu fotografia produsului ales. Manualul producătorului rămâne referința pentru utilizarea reală.

## Surse și verificare
- `src/christmas-shell.html`: interfață responsive.
- `src/christmas-engine.js`: fizică, trasee, ceas, inventar, reparații, timeline.
- `src/christmas-art.js`: hartă nocturnă, gresie de 32 px în OffscreenCanvas, mobilier texturat, lumini și cinematice.
- `src/christmas-assets.js`: 82 de ilustrații SVG cache-uite (personaje, ipostaze, sanie, brad, canapea și jucării).
- `src/christmas-ui.js`: input, audio, catalog și capitole.
- `src/christmas-catalog.json`: instantaneul catalogului și regulile educative.
- `src/christmas-images.json`: 83 de fotografii oficiale, miniaturi WebP integrate offline (~0,76 MB în JSON).
- `src/client-game.html`: Halloween original, neschimbat.

Build offline: `python tools/build-game.py`.
Teste originale: `node qa/game.test.cjs`.
Audit vizual automat: `node qa/christmas-visual.test.cjs` (integritate logică/date, asset-uri SVG și randare simulată).
Teste noi: `node qa/christmas.test.cjs` (23 de grupuri, inclusiv planificarea coșului, potrivirea pe operații și o partidă completă cu livrări automate).
Refresh opțional de catalog, necesită rețea, requests și beautifulsoup4: `python tools/refresh-christmas-catalog.py`. Apoi rulează `python tools/prepare-christmas-education.py` (necesită și Pillow), care verifică fotografiile și aplică regulile educative și pozițiile din depozit. Datele noi trebuie revizuite înainte de build.

`game-sources.zip` conține sursele, catalogul și testele celor două capitole. Testele automate nu înlocuiesc verificarea pe telefoane reale, în special Safari/iOS, audio și performanța pe dispozitive mai vechi.

## Povestea de Ajun

Decorurile, personajele și renii sunt desenați în Canvas în src/christmas-cartoon.js. Ilustrațiile originale din christmas-story-images.json rămân în arhivă și în pachetul offline. Scenele folosesc decoruri vectoriale noi. Camera se adaptează spațiului dintre comenzi și subtitrări. StoryTimelinePlayer controlează introducerea de 20,5 secunde, efectele sonore și finalul de 7 secunde. Tap sau Space avansează, iar ESC sare peste poveste. Efectele din timpul jocului sunt în christmas-fx.js.
## Povestea de Ajun

Decorurile, personajele și renii sunt desenați în Canvas în src/christmas-cartoon.js. Ilustrațiile originale din christmas-story-images.json rămân în arhivă și în pachetul offline. Scenele folosesc decoruri vectoriale noi. Camera se adaptează spațiului dintre comenzi și subtitrări. StoryTimelinePlayer controlează introducerea de 20,5 secunde, efectele sonore și finalul de 7 secunde. Tap sau Space avansează, iar ESC sare peste poveste. Efectele din timpul jocului sunt în christmas-fx.js.
