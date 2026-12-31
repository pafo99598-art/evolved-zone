# Sito Evolved Zone (Claude B, 10/11/2026) · versione 32

Cartella pronta da pubblicare così com'è in `/evolvedzone/` (nessun altro file del sito/gioco viene toccato).





## v32 · 31/12 · annunci: Unreal Engine e cosa arriva (Michele 31/12 15:10)
- Riquadro ANNUNCIO in cima (sotto i pulsanti): Evolved Zone passa a Unreal Engine (PC); la versione completa Godot è ferma alla 0.99.82 e a breve verrà tolta; EVOLVEDZONEZ arriva su CrazyGames. Foto `assets/annunci/unreal_piazza.webp` = immagine di lavorazione (scritto sotto la foto).
- Pulsanti: la versione completa dice «0.99.82, non più aggiornata». Link e gioco NON tolti.
- IN ARRIVO rifatto con 7 carte: Unreal Engine, EVOLVEDZONEZ su CrazyGames (consegna al portale il 29/01/2027), isola di Firenze, isola di Lucca, mappa in Cina, prima persona sul telefono, gameplay migliore (solo CrazyGames ha una data). Sezione spostata subito dopo il hero; ordine: IN ARRIVO, IL GIOCO, NOVITÀ, DOMANDE, CHI SIAMO.
- DOMANDE: nuova «Cosa succede alla versione che gioco adesso?».
- Sorgente: `index.src.html` aggiornato nel cloud; copia in `/mnt/project-files/sito_v32/` da rimettere sul PC (SORGENTE).

## v31 · 15/12 · sito per chi arriva dal QR (Michele 15/12: «1 va bene 2 togli 3 accetto 5 accetto 6 accetto 7 togli quel pezzo 8 accetto»)
- Pulsanti giusti per il dispositivo: dal telefono il primo è «GIOCA SUL TELEFONO» (EVOLVEDZONEZ, /gioca-z/), poi «VERSIONE COMPLETA» e «PC»; dal PC resta «GIOCA ORA» (/gioca/), poi PC e TELEFONO.
- Tolto il riquadro «CrazyGames · Link in arrivo» (e CrazyGames dalla domanda «Dove si gioca?").
- Barra scura sottile in alto quando scorri: QR, «?» e audio non stanno più sopra il testo; «?» accanto al QR.
- Riquadro «cosa c'è di nuovo» sotto i pulsanti: dati in `assets/novita/novita.json`, voce `in_evidenza` (etichetta, titolo, 3 punti, foto). Si cambia solo il file.
- Solo sul telefono: «METTILO SULLA SCHERMATA HOME» con le istruzioni per Android e iPhone (quella del telefono in cima) e il tasto che apre il gioco.
- CHI SIAMO senza «di ###»; IN ARRIVO dice «AGGIORNAMENTI CONTINUI».
- La sorgente sul PC (`SORGENTE/index.src.html`) era ferma alla v26: ora contiene anche LE ISOLE della v30 ed è di nuovo quella da modificare.

## v30 · 25/11 · LE ISOLE nella sezione IL GIOCO
- Sotto il testo di IL GIOCO: striscia «LE ISOLE» con 5 carte (foto webp già esistenti in assets/3d/). Al tocco si apre l'isola in 3D che gira (trascina per girarla, frecce ‹ › e tasti ← → per cambiare isola, Esc / tasto indietro per chiudere).
- Testi brevi per ogni isola scritti da B sito dalle novità del gioco (Figline piazza Marsilio Ficino, Incisa centro e Arno, Burchio treno e funivie, Leccio due colli, Simple Island isola artificiale).
- L'isola si carica solo al tocco (stesso glbLoad del pavimento, copia separata del modello) e non scarica modelli.json.

## v29 · 25/11 · isole compresse
- Le 5 isole del pavimento (`assets/3d/simple_island|figline|incisa|burchio|leccio.glb`) compresse con meshopt (gltf-transform): 13,5 MB → 4,0 MB, aspetto identico (confronto pixel).
- Decompressore `assets/lib/meshopt_decoder.js` (meshoptimizer 1.2, MIT) caricato con il lettore glb; CSP: aggiunto 'wasm-unsafe-eval' a script-src (serve al decompressore). I modelli dei veicoli non sono toccati.
- Originali non compressi: copia in 04_DA_INTEGRARE sul PC di Michele (chiedere a B sito).

## v28 · 24/11 · novità aggiornate e sito più leggero
- NOVITÀ: 26 versioni (fino alla 0.99.20). Le ufficiali (fino alla 0.99.13, quella in /gioca/) in alto; le 7 «in prova» (0.99.14–0.99.20) in un gruppo richiudibile «IN ARRIVO».
- Pavimento con l'isola: carica solo il caccia (`assets/modelli_jet.json`, 330 KB) invece di tutti i modelli (`modelli.json`, 5,6 MB). Il file grande si carica solo aprendo l'armadietto.
- Immagini dei capitoli e logo in versione piccola (`*_s.webp`) per schermi che non ne hanno bisogno (srcset).
- Capitoli: tolto role="button" sbagliato su `<article>` (si aprono sempre con clic/Invio).
- Footer: link alla Privacy; privacy.html spiega le proposte anonime.

## v27 · 20/11 · sezione NOVITÀ
- Nuova sezione **NOVITÀ** (tra «Il gioco» e «In arrivo») + etichetta «NOVITÀ · 0.93.0 ▸» sotto «Stagione 1» che ci porta.
- Dati in `assets/novita/novita.json` (stesse note del tasto NOVITÀ del gioco, `data/novita.json`): una voce per versione, la più nuova in cima; `stato` = `ufficiale` (DISPONIBILE) o `prova` (IN PROVA · IN ARRIVO); badge NUOVO per 7 giorni; si vedono le ultime 3, il resto con «TUTTE LE NOVITÀ».
- `media`: `{"tipo":"foto","src":"assets/novita/<v>/x.webp","testo":"…"}`, `{"tipo":"video","src":"…mp4","poster":"…jpg","testo":"…"}` (parte muto quando si vede, toccandolo a schermo intero), `{"tipo":"3d","src":"<nome .glb in assets/3d>","testo":"…"}` (si apre nel visore dell'armadietto).
- Per aggiungere una novità basta modificare il file JSON e mettere i media: niente da toccare nel codice.

## v26 · 19/11 · lancio finito: tolti countdown ed evento
- **Tolti del tutto**: countdown, cristallo, evento del lancio (fasci, scene 3D, mostro, colonna sonora), «Rivedi l'esplosione», avviso «Countdown», icona del teaser nel countdown, pagina di prova con il tasto evento. Il sito si apre subito.
- Tolti anche i file che servivano solo all'evento (14 suoni, 11 immagini, logo piccolo): il file principale è passato da 278 KB a 108 KB.
- L'isola 3D come pavimento resta: compare a ogni apertura (13 s + 1,8 s di dissolvenza), ora sfumata nel pavimento.
- Pavimento a griglia disegnato in modo più leggero (un solo tratto invece di ~40 sfumature a ogni fotogramma).
- 19/11 sera: icona del sito (scheda del browser e telefono) e anteprima quando il link si condivide (WhatsApp, Instagram, Telegram): `assets/og.jpg`, `favicon.png`, `apple-touch-icon.png`. Le proposte ora arrivano segnate «sito v26».
- **IMPORTANTE per chi modifica il sito**: `index.html` qui è COMPRESSO (nomi interni accorciati, niente commenti). La versione leggibile da modificare è sul PC di Michele: `Desktop\EVOLVED-ZONE\04_DA_INTEGRARE\2026-11-08_B_SITO\SORGENTE\index.src.html`. Si modifica quella e si rigenera index.html con `minify.js` (stessa cartella). Mai modificare a mano questo index.html.

## Come funziona
- **Prima delle 15:00 del 17/11**: pagina countdown (logo con 13 suoni, cristallo da colpire, musica, Instagram).
- **Ultimo minuto**: se l'audio non è attivo compare l'invito «Tocca lo schermo».
- **Alle 15:00 in punto (chi è sulla pagina)**: evento di circa 20 s a tempo di musica (128 battiti/min) → il countdown svanisce piano (3,75 s), il cristallo sale al centro e cresce lentamente, 6 fasci di luce riempiti da 6 immagini scelte a caso tra le 11 del gioco (ogni visitatore vede un evento diverso), energia al massimo, esplosione in frammenti, DROP musicale e entrata del sito ufficiale (circa 5 s, con pulsazioni a tempo, lame di luce, braci). La colonna sonora dell'evento è suonata dal browser (nessun file).
- **Chi apre la pagina dopo le 15:00**: sito ufficiale subito; in fondo «↺ Rivedi l'esplosione».

## v25 · 17/11 mattina (Claude B, Michele: «falli un po più epici… completali tutti e tutte le richieste aperte per il sito»)
- I 7 video dei capitoli rifatti come chiedeva la richiesta del sito: regia nel gioco Godot vero (0.81, build nel cloud), 20–22 s ciascuno, loop senza stacco (ultimo secondo che sfuma nel primo), senza audio, 1280×720, ≤ 3 MB. Cartella nuova `assets/clip/` (cap_lancio, cap_sopravvivenza, cap_combattimento, cap_burn, cap_maidasolo, cap_pc, cap_telefono); `assets/video/` della v24 tolta.
- Lo stesso file fa da clip della scheda e da video della pagina di dettaglio (lì ora parte da solo, muto, in loop, con i comandi).
- Foto dei capitoli `assets/img/capN_foto1-3.webp` rifatte dagli stessi video.
- Provato in locale con Chromium (PC 1280×800 e telefono 390×844): clip che parte quando la scheda è a schermo, dettaglio con video e 3 foto, 0 errori della pagina (solo font esterni non raggiungibili nel cloud).
- Lo strumento che gira i video sta nel gioco: `tools/capitoli/capitoli2.gd` (`-- --parte lancio|sopravv|comb|burn|solo_terra|pc|tel`).

## v24 · 17/11 notte (Claude B del gioco, Michele: «crea i video ed esegui le richieste di Claude B per il sito»)
- **Video dei 7 capitoli** girati nel gioco Godot vero (0.81, strumento `tools/capitoli/capitoli.gd` nel gioco): Il lancio (elicottero, caduta, paracadute con gli altri giocatori), Sopravvivenza (porta, bottino preso col tasto USA, zaino), Combattimento (bot eliminati, muro che si rompe), The Burn (muro neon, città bruciata dall'alto), Mai da solo (squadra con 3 bot amici), PC (prima persona con interfaccia, 2 eliminazioni), Telefono (EVOLVEDZONEZ, joystick e tasto rosso, visuale dall'alto).
  - `assets/video/capN_clip.mp4` = `clip` della scheda (960×540, muto, 0,2–1,6 MB, parte col mouse sopra / al centro sul telefono).
  - `assets/video/capN.mp4` = `video` della pagina di dettaglio (1280×720 con l'audio del gioco, 0,7–4,5 MB, `preload="none"`, copertina = una foto vera del gioco).
  - `assets/img/capN_foto1-3.webp` = `foto` della pagina di dettaglio (3 fotogrammi veri di ogni video).
- **Isole**: `var ISLES` aggiornata (tutte e 5 sono nel gioco al lancio: «DISPONIBILE», foto dal gioco `assets/img/isola_<id>.webp` e `_paese`, `model` = modellino dell'armadietto, tasto «GUARDA L'ISOLA IN 3D» che apre la vetrina grande). ATTENZIONE: la sezione «Le isole» non è nella pagina (manca `#islesList`), quindi oggi questi dati non si vedono; si accendono rimettendo il contenitore.
- **Errore corretto**: c'erano due `var ISLES` nello stesso script (la seconda, quella dell'isola-pavimento, sostituiva la prima): rinominata `ISLE_FLOOR`.
- `prova.html` rifatta da `index.html` (stesse 2 righe di prova).

## v23 · 16/11 notte (giorno prima del lancio)
- **Link del gioco** (`var LINKS`): GIOCA ORA → `/gioca/` (completa; sul telefono la pagina del gioco porta da sola a `/gioca-z/`, leggera). `/gioca/` e `/gioca-z/` = copia di `/godot-prova/` e `/godot-prova-z/` (Godot 0.79.0). PC → `releases/latest/download/EvolvedZone-Setup.exe`, Android → `app/EvolvedZone.apk` (oggi sono ancora le app HTML che si aggiornano da sole; il gioco Godot nelle app lo mette Claude Code). CrazyGames vuoto (tasto spento).
- **Fine evento**: dal 17/11 alle 19:00 il countdown e l'evento non si vedono più (si apre subito il sito, niente «Rivedi l'esplosione»). Prova: `?fine=1`. Il codice dell'evento va tolto fisicamente dopo il lancio (blocco successivo).
- **Isola 3D come pavimento**: aprendo il sito dopo l'evento, un'isola a caso (5 modelli di Claude A) vista dall'alto per 13 s + 1,8 s di dissolvenza, con caccia che passano sparando ed esplosioni. Prova: `?isola=1` o `?isola=incisa`.
- **Armadietto**: VEICOLI con le 7 moto/scooter del gioco (Cervo, Lince, Vespro, Cervo neon 1-2-3, Vespro neon), ISOLE con le 5 isole animate (cascate, fiumi, funivia). File in `assets/3d/` (ottimizzati: −50 %), caricatore `assets/lib/gltf-r128.min.js`.
- **Teaser 15 s** di Claude A al posto di quello da 10 s (`assets/teaser/teaser15*.mp4`).
- «Chi siamo»: nome sostituito da ###. Testi PC: solo Windows (niente Mac); domande nuove su requisiti e avviso di Windows.
- **Sicurezza**: Content-Security-Policy (la pagina carica e invia dati solo ai posti elencati), referrer ridotto, niente pagina dentro iframe di altri siti.

## Proposte anonime (v22 · 13/11)
- Sul sito ufficiale, quando il teaser in alto sparisce scorrendo, sotto il QR entra (ruotando) il tasto giallo **«?»**; tornando in cima esce e ricompare il teaser.
- Apre «COSA POSSIAMO MIGLIORARE?»: messaggio anonimo fino a 5000 caratteri, bozza salvata nel browser, 1 messaggio al minuto per dispositivo, campo trappola contro i robot.
- I messaggi vanno al programma Apps Script «EZ Proposte» (account Google di Michele) → foglio «EZ Proposte utenti», scheda «Nuove». Istruzioni per Claude A/B: `01_DOCUMENTI/22_PROPOSTE_UTENTI.md` sul PC di Michele.

## Teaser (v21 · 13/11)
Video di Claude A (10 s, girato nel gioco Godot, musica sua). File: `assets/teaser/teaser.mp4` (960×540 con audio, 1,6 MB), `teaser_mini.mp4` (480×270 senza audio, 0,48 MB), `teaser_poster.jpg`.
- **Sito ufficiale**: riquadro piccolo sotto il QR (in alto a sinistra) che gira da solo in loop, muto. Scorrendo la pagina sale e si dissolve (sparito a 35% di schermo, e si mette in pausa); tornando in cima ricompare dov'era. Toccandolo (tasto ⤢) si apre a schermo intero con audio, in loop, con ✕ e tasto audio.
- **Countdown**: icona sotto il QR. Toccandola il teaser si apre a schermo intero da dentro l'icona (il file grande è già scaricato 2,5 s dopo il caricamento) e, finito, si richiude dentro l'icona.
- Schermo intero vero dove il browser lo permette (Android/PC; su Android prova a girare in orizzontale). Su iPhone resta a tutta finestra. La musica del sito tace durante il teaser. Tasto indietro / Esc chiudono. Se alle 15:00 il teaser è aperto, si chiude e parte l'evento.
- Scritta in basso: «Girato nel gioco · alcune scene sono anticipazioni in arrivo» (doppia arma, dinosauro, ecc. non sono ancora nel gioco, come chiede Claude A).

## Avviso «Countdown di inizio dell'evento su questa pagina» (Blocco S12)
Compare **una sola volta per dispositivo** (memoria del browser `ez_disc`), a destra (sul telefono in basso a destra, il countdown resta libero), con accensione al neon a 1,3 s; a 6,9 s si frantuma in 42 schegge low-poly risucchiate dal cristallo che gira. Su `prova.html` compare sempre.

## Versioni dell'evento (Blocco S12)
7 versioni complete, una scelta a caso per ogni visitatore. Ogni versione = 5 momenti 3D (a 3,9 · 5,8 · 7,7 · 9,6 · 11,5 s):
1 Carica selvaggia · 2 Guerra totale · 3 Cielo neon · 4 Strada neon · 5 Valdarno selvaggio · 6 Assalto · 7 Rissa (lista in `var VERSIONS`).
Tolti: coccodrillo, pioggia, vecchio mostro a sagoma (il mostro nuovo arriva nel blocco S13). Negli ultimi 1,6 s fulmini leggeri escono dal cristallo e le stelle si accendono.
Corretto: oggetti 3D che restavano a terra dopo un riavvio (contati: 0 oggetti a inizio di ogni nuovo avvio, 4 avvii di fila).
Telefono: evento alleggerito (meno particelle e detriti, risoluzione 3D 1×) → circa +60% fotogrammi al secondo nella prova di confronto.
Su `prova.html` si può forzare una versione con `?v=1` … `?v=7`.

## Mostro neon e caccia (Blocco S13a · v17)
- **Mostro neon 3D** (low poly traslucido, occhi azzurri, spigoli rosa/azzurri) in 4 versioni su 7 (1, 4, 6, 7 · `mon:1` in `VERSIONS`). Tempi (orologio dell'evento, quindi uguali anche su telefoni lenti): sale dalla foschia sotto al sole da 8,8 s · occhi a 9,7 s · alza le braccia da 11,4 s · ruggisce a 12,6 s · sfera di energia dalla bocca · da 13,2 s fulmini spessi e fiumi di energia dalle mani al cristallo · arrivo esatto a 15 s con l'esplosione, il mostro va in pezzi.
- Telefono: col mostro la versione perde il 5° momento (fuga finale), per restare fluida.
- **Caccia** (modello vero del gioco `e4caccia73`, aggiunto in `assets/modelli.json` alla voce `VE.jet`): passaggio di 3 caccia dal sole sopra di te con 2 missili (versioni 2, 3, 6) e **duello aereo** (versione 3): azzurri inseguiti dai rosa con raffiche, uno abbattuto esplode in aria e precipita.
- Nuovi valori del SITO (non del gioco), scelti da Claude B: dimensione mostro 2,1 (PC) / 1,95 (telefono), distanza 95, caccia ×0,62 (passaggio) / ×0,5 (duello), passaggio 1,9 s, duello circa 2,4 s da bordo a bordo.

## v20 · correzioni dal telefono di Michele
- **Blocco a fine evento col mostro (telefono)**: dopo l'esplosione il livello 3D doveva sparire, ma la sua trasparenza tornava a 1 e restava acceso con mostro e fulmini congelati fino alla fine dell'evento. Ora sparisce davvero (1/7 s sul telefono, 1/3 s sul PC) e si spegne.
- **Pagina principale tutta insieme**: badge, logo, pulsanti e «Scopri il gioco» entrano insieme (prima a 0 · 1 · 1,9 · 2,9 s).
- **Stelle**: appena compare il sito tornano normali, come sul countdown (prima restavano grandi e lampeggianti fino alla fine dell'evento). Su ogni pagina nessuna stella sopra il sole.
- **Caccia ed elicottero nell'armadietto (telefono)**: erano così grandi che sullo schermo stretto uscivano dal campo visivo della telecamera (se ne vedevano solo dei pezzi). Ora hanno la stessa grandezza degli altri modelli.
- **IL GIOCO** (v20.1: senza contorno blu, cursore a destra che clicca sulla «O»): tolta la scritta blu; il titolo stesso è il pulsante, pulsa come la scritta blu, con un cursore nell'angolo in basso a sinistra che fa il clic. Apre l'armadietto 3D.
- **Musica di sottofondo**: volume 0,35 → 0,28 (scelto da Claude B). Il brano si ripete identico ogni 31,97 s: ora arrivato a 33,97 s riparte da 2,00 s con una dissolvenza di 0,25 s (motore audio del browser), invece di ricominciare da capo a 42 s. Se il motore audio non c'è, torna il lettore normale.

## v19 (Blocco S14) · veicoli nell'armadietto e zaino di prova
- **Armadietto 3D**: nuova sezione VEICOLI con CACCIA ed ELICOTTERO (modelli veri del gioco, `e4caccia73` ed `e2heli70`, in `assets/modelli.json` alla voce `VE`; l'elicottero ha le pale che girano).
- **Zaino di prova** nella scheda «Sopravvivenza» (pulsante «APRI LO ZAINO»): telo e icone veri del gioco (`assets/zaino/`), oggetti da trascinare uno sull'altro (sul telefono: tocco + tocco), 13 combinazioni e ruota del CRAFTING con 20 ricette. Nomi, costi, quantità e testi sono copiati dal gioco (ricette base, `craft39`, `zaino89`) senza modifiche. Senza «Sangue», tasto zaino, «Esc chiudi» e crediti OpenStreetMap. Nota «È solo un assaggio» nella scheda e scritta «ESEMPIO» nello zaino.
- Valore del SITO scelto da Claude B: il contenuto dello zaino di partenza (`ZN_START`), inventato per far provare tutto. Non comprese: armi sul telo e relative modifiche, pezzi neon, uso/lancio degli oggetti, ricette di barricate/ponti/rampino (non erano nei file che ho).

## v18 (Blocco S13b + rifiniture)
- **Passaggio esplosione → sito più fluido**: dopo l'esplosione i due livelli a tutto schermo dei fasci e delle schegge si spengono appena vuoti (prima venivano ridisegnati per 5 s); l'impulso a tempo di musica tocca solo titolo e linea d'orizzonte (non tutta la pagina); sul telefono metà schegge/scintille e niente tremolio del sito. Prova telefono rallentato ×4: fotogramma medio dell'entrata 250 → 49 ms, fotogramma dell'esplosione 349 → 166 ms.
- **Bug corretto (causa vera degli «oggetti rimasti»)**: un effetto 3D creato da un altro effetto (esplosione del missile/meteorite, fumo) veniva perso dalla lista e restava congelato in scena. Ora la lista (`s3Run`) tiene anche quelli nati durante l'aggiornamento.
- **Mostro rifatto sull'immagine di Michele**: incappucciato con punta, senza corna, spalle enormi, corpo viola scuro, braccia lunghe con avambracci azzurri trasparenti e artigli, occhi azzurri obliqui, gambe dietro l'orizzonte. Alza gli artigli verso di te e scarica i fulmini sul cristallo a 15 s.
- **Animazioni dei personaggi** (`pose`): gomiti, busto che ruota e si piega, testa, rimbalzo del corpo; nuova posa di salto (stacco, raccolta, distensione) e doppie pistole.
- **Momenti nuovi**: `meteoriti` (versione 5: cadono, esplodono a terra con fiamme che si spengono in 1,2 s, tre colpiscono chi corre), `auto` (versione 2: auto volante a mattoncini inseguita da una moto neon che spara, poi ti passa sopra), `corsa` (versione 5: tre piloti in sella ai cinghiali con doppie pistole, uno aggancia col rampino quello davanti).
- Versioni: 1 volpi·cinghiali·rampino·guerra·fuga +mostro | 2 guerra·auto·caccia·salto·fuga | 3 paracadute·duello·rampino·caccia·fuga | 4 bus·inseguimento·volpi·guerra·fuga +mostro | 5 volpi·corsa·meteoriti·paracadute·fuga | 6 salto·caccia·cinghiali·inseguimento·fuga +mostro | 7 paracadute·bus·guerra·volpi·fuga +mostro.

## Apertura più veloce (v16.1)
Logo leggero `assets/logo_s.webp` (87 KB) scaricato per primo, poi sostituito da `logo.webp` a piena qualità; caratteri Google non bloccano più il primo disegno; immagini dei fasci scaricate dopo il logo; immagini del sito ufficiale preparate durante l'evento. Prova 4G lenta su telefono: logo visibile 2,8 s → 1,5 s, primo disegno 0,84 → 0,45 s.

## Partenza esatta alle 15:00
- L'ora non viene dal telefono/PC: la pagina legge l'ora del server (intestazione «Date» di GitHub) e corregge l'orologio sbagliato del dispositivo.
- Controllo ogni 0,25 s. Fuso orario del visitatore indifferente (15:00 Italia = 14:00 UTC).
- Schermo spento/scheda nascosta alle 15:00 → l'evento parte quando torna (entro 30 min).
- Pagina aperta tra 15:00 e 15:03 → evento subito; dopo → sito ufficiale diretto.

## Da fare prima del 17/11
In `index.html` cerca `var LINKS` e incolla i 4 link veri (browser, crazygames, pc, android). Finché un link è vuoto il pulsante mostra «Link in arrivo».

## Testi de «Il gioco» e «Le isole»
In `index.html` cerca `var GAME` (7 capitoli: `img` immagine, `clip` video breve che parte col mouse sopra o al centro dello schermo sul telefono, `text`, `foto`, `video`) e `var ISLES` (isole: `model` = modellino 3D .glb in arrivo).

## Sezioni del sito ufficiale
Il gioco (7 capitoli) · Le isole · Armadietto 3D (tocca «IL GIOCO»: `assets/modelli.json`: 8 personaggi + 8 zaini veri del gioco, estratti da char52.js; Three.js r128 da cdnjs, caricati solo quando si arriva alla sezione) · In arrivo · Domande · Chi siamo.

## QR
Icona QR in alto a sinistra (countdown e sito): apre il QR del sito, con «copia link» e «condividi». Glitch neon ogni 8 s (icona e immagine del QR).

## Prove
- `prova.html` → pagina di prova di Michele: tasto ▶ che avvia l'evento e ↺ che torna al countdown (non indicizzata, ma chi ha il link la apre).
- `?prova=10` → countdown di 10 secondi e poi l'evento.
- `?sito=1` → sito ufficiale subito.

| File | Cosa |
|---|---|
| `index.html` | Tutta la pagina (countdown + evento + sito ufficiale). |
| `assets/logo.webp` | Logo ufficiale (da `cgassets/logo_t.png`) con contorno neon. |
| `assets/img/*.webp` | Le 11 immagini di Michele (fasci dell'evento + capitoli de «Il gioco»). |
| `assets/snd/m_neon.mp3` | Musica «Ora neon» del gioco (originale, ElevenLabs, account di Michele). |
| `assets/snd/*.mp3` | Effetti del gioco, tutti CC0 (vedi `snd/FONTI.md` del gioco). |
