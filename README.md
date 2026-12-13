# AtelierulTau.ro — Misiunea de Crăciun

Aventură Canvas 2D într-un singur `index.html`, fără instalare sau dependențe externe la rulare. Capitolul principal îl urmărește pe Eugen: este singurul angajat, pregătește în catalog un coș cu trei produse compatibile, le colectează exclusiv din depozit și repară cinci jucării la banc și livrează-le înainte de miezul nopții.

## Pornire și controale
Deschide index.html local sau pe GitHub Pages. WASD/săgeți ori D-pad pentru mers; tap/click pe culoar pentru traseu; Space/DASH pentru sprint; E pentru interacțiunea apropiată. Butonul principal indică obiectivul și traseul. Hartă completă comută camera. Intro-ul și finalul sunt animate și pot fi sărite. Sunetul se activează din butonul ♫; pauza oprește ceasul și sunetul.

O seară de șase ore virtuale durează maximum zece minute de joc activ. Ceasul merge de cinci ori mai încet în catalog. Pierderile de timp se aplică la ratări și întâlnirea cu Piko. Moșul, Tobi și Piko rămân personaje ale poveștii; ceilalți angajați nu apar în Crăciun. Pauza sau trecerea în altă fereastră suspendă jocul.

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
Teste noi: `node qa/christmas.test.cjs` (21 de grupuri, inclusiv planificarea coșului, potrivirea pe operații și o partidă completă cu colectare fizică).
Refresh opțional de catalog, necesită rețea, requests și beautifulsoup4: `python tools/refresh-christmas-catalog.py`. Apoi rulează `python tools/prepare-christmas-education.py` (necesită și Pillow), care verifică fotografiile și aplică regulile educative și pozițiile din depozit. Datele noi trebuie revizuite înainte de build.

`game-sources.zip` conține sursele, catalogul și testele celor două capitole. Testele automate nu înlocuiesc verificarea pe telefoane reale, în special Safari/iOS, audio și performanța pe dispozitive mai vechi.

## Decoruri ilustrate
Cele trei imagini furnizate sunt incluse offline in `src/christmas-story-images.json` (WebP, aproximativ 627 KiB inainte de base64). Rendererul activ foloseste portiuni de decor fara personaje statice, peste care animeaza personajele articulate. Harta jucabila si fotografiile produselor raman separate.

## Regie animata, 13 decembrie 2026
`src/christmas-cartoon.js` foloseste decoruri decupate din ilustratiile furnizate, fara personaje statice dublate. Personajele au 6 componente SVG articulate, clipit la intervale de 2–4 secunde, privire, respiratie, anticipare de 120 ms si aterizare elastica. `StoryTimelinePlayer` ruleaza introducerea de 20,5 secunde si finalul de 7 secunde. Tap/Space continua, ESC sare peste, fara sa redea retroactiv sunetele scenelor sarite. `src/christmas-fx.js` pastreaza efectele de iris, colectare si celebrare separat de starea jocului. Testul timeline-ului a fost actualizat pentru noile durate si indicii audio; testele de colectare, geometrie si Halloween raman active. Tinta este 60 FPS prin requestAnimationFrame si cache de SVG/decoruri; performanta depinde de dispozitiv.
