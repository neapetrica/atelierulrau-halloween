# AtelierulTau.ro — Misiunea de Crăciun

## Atelierul Moșului · 3+

Deschide `index.html` și atinge triunghiul verde. Indicațiile audio în limba română pornesc la acest prim gest. Butonul din dreapta sus repetă indicația, iar difuzorul din stânga controlează sunetul. Jocul funcționează offline. Nu solicită microfonul. Dacă Web Audio nu pornește, jocul redă aceleași fișiere MP3 prin playerul HTML5. Dacă butonul de repetare se aprinde în galben, atinge-l pentru a porni vocea.

Alege o imagine, urmărește livrarea lui Piko și ajută-l pe Tobi să repare. Poți trage piesele, ține apăsat sau freca ecranul. Atingerile repetate ajută copiii care întâmpină dificultăți cu gesturile. După două alegeri greșite apare un indiciu luminos. Nu există cronometru sau penalizări. După cinci jucării, urmează patina, șurubul și cadoul. Moșul decolează și acordă medalia Micul Meșter.

Fișierele `src/kids.js`, `src/kids.html` și `src/kids-voice.json` sunt incluse la compilare. Replicile sunt sintetizate local cu Piper și modelul [ro_RO-mihai-medium](https://huggingface.co/rhasspy/piper-voices/blob/main/ro/ro_RO/mihai/medium/MODEL_CARD). Modelul nu este distribuit în joc.

## Varianta contra timp

Din zona „Pentru părinți”, rezolvă întrebarea aritmetică pentru a accesa catalogul și varianta anterioară. Reîncărcarea paginii deschide din nou aventura pentru copii.

Joc Canvas 2D într-un singur fișier offline. Du-l pe Eugen la laptop și deschide magazinul. Ai 3 minute pentru a alege cât mai multe seturi de câte trei produse. Folosește butoanele, tastele 1–3 sau căutarea în catalog. Patru spiriduși caută produsele în paralel, iar trei bancuri repară jucăriile. Poți continua să alegi în timp ce echipa lucrează.

Scorul numără doar jucăriile terminate înainte de trezirea Moșului. Cele cinci tipuri se repetă fără plafon. În final, selectează setul pentru patina saniei și apasă în verde pentru găurire, prindere și probă. Finalul nu este cronometrat. Decolarea încheie misiunea.

## Cursa lui Piko
Ai 90 de secunde pentru trei seturi de câte trei produse. Urmărește fotografia din obiectiv și atinge produsul potrivit pe hartă sau aleargă spre el. O alegere greșită costă 3 secunde. Doar în această cursă poți trece între showroom și depozit în rolul lui Piko.

## Pornire și controale
Deschide index.html local sau pe GitHub Pages. WASD/săgeți ori D-pad pentru mers; tap/click pe culoar pentru traseu; Space/DASH pentru sprint; E pentru interacțiunea apropiată. Butonul principal îl conduce pe Eugen la obiectiv și deschide comanda la sosire. Mersul manual întrerupe traseul. Citirea dialogului oprește ceasul. Dacă închizi bancul, poți relua reparația de la operația rămasă. Hartă completă comută camera. Intro-ul și finalul sunt animate și pot fi sărite. Sunetul se activează din butonul ♫; pauza oprește ceasul și sunetul.

Ceasul pornește la deschiderea magazinului și continuă inclusiv în showroom. Pauza sau trecerea în altă fereastră suspendă jocul.

## Ediția bonus Halloween
Prima partidă de Crăciun terminată, câștigată sau pierdută, deblochează Halloween. Se memorează local în browser. Originalul `src/client-game.html` este inclus integral într-un iframe izolat; grafica, mecanicile și cele 31 de grupuri de teste originale nu au fost modificate. Butonul de întoarcere distruge cadrul pentru a opri complet audio-ul lui.

## Catalog real, offline
100 de produse AtelierulTau.ro. Catalogul inițial cu 83 de produse a fost completat cu 17 modele din recomandările magazinului, fără preț sau stoc confirmat. Datele includ SKU, denumire, marcă, preț, disponibilitate, link și zonă de colectare. Sunt date istorice, nu promisiuni de stoc sau preț curent. Nicio comandă sau plată reală nu este efectuată. Coșul se validează prin liste explicite de capabilități verificate: talpă/disc de 125 mm, abraziv manual P220, prindere T și tipul de tăietură, burghiu pentru lemn de 3 mm și bit PH2. Produsele neverificate pentru aceste reparații nu sunt acceptate doar fiindcă au un cuvânt asemănător în nume. Demonstrațiile sunt schematice, pe o piesă fixată, cu fotografia produsului ales. Manualul producătorului rămâne referința pentru utilizarea reală.

## Surse și verificare
- `src/christmas-shell.html`: interfață responsive.
- `src/christmas-engine.js`: fizică, trasee, ceas, inventar, reparații, timeline.
- `src/christmas-art.js`: hartă nocturnă, gresie de 32 px în OffscreenCanvas, mobilier texturat, lumini și cinematice.
- `src/christmas-assets.js`: 82 de ilustrații SVG cache-uite (personaje, ipostaze, sanie, brad, canapea și jucării).
- `src/christmas-ui.js`: input, audio, catalog și capitole.
- `src/christmas-catalog.json`: instantaneul catalogului și regulile educative.
- `src/christmas-extra.json` conține cele 17 produse suplimentare cu miniaturi offline.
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
