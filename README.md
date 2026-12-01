# GV Ecosystem

Atlante interattivo dei progetti di Gabriele Viola. HTML/CSS/JS statici, nessuna dipendenza o compilazione.

## Cloudflare Pages
- Repository: `gabrieleviolait/ecosystem`.
- Project name: `ecosystemgv`.
- Branch: `main`. Framework: None. Build command: vuoto (oppure `exit 0`). Output: `public`.
- URL di produzione: `https://ecosystemgv.pages.dev/`. Se Pages assegna un URL diverso, sostituire il dominio in `public/index.html`, `public/en/index.html`, `public/robots.txt`, `public/sitemap.xml` prima del redirect.
- Italiano `/`; inglese `/en/`. Test locale: `python -m http.server 8080 --directory public`.

## WordPress
Dopo aver verificato il deployment, configura un redirect HTTP 301 da `/ecosistema/` a `https://ecosystemgv.pages.dev/` (inizialmente 302 per collaudo). Non aggiungere un iframe o una copia duplicata. Canonical e hreflang puntano alle URL effettive del sito statico. Inserire la sitemap del nuovo host nella relativa proprietà Search Console; la URL WordPress reindirizzata non deve essere in sitemap.

## Note
62 voci, 51 progetti con collegamento: URL non verificati sistematicamente. Icone vettoriali di funzione, non loghi ufficiali. Modificare entrambe le versioni HTML per aggiornamenti dei contenuti.

## Living universe
Sole con logo ufficiale, corona animata, campo stellare canvas e orbita ellittica. Pausa durante interazione, fuori schermo e con preferenza di movimento ridotto. Gaming: Game Hacking Target e raccolta Videogames.

## Universe 3D (v2)
WebGL nativo, shader GLSL procedurali, otto pianeti con periodi distinti, satelliti derivati dalle 62 voci HTML, camera orbitale, tour e modalità pausa. Atlante 2D predefinito su tutti i dispositivi; Universe 3D attivabile volontariamente tramite il pulsante dedicato. Nessuna dipendenza o texture esterna. Scene e scale artistiche, non fisiche. Il catalogo HTML resta navigabile senza JavaScript.

## Nuovi progetti
- STARFRONT / ARENA: alpha, [gioca online](https://starfront-arena.pages.dev/), [repository](https://github.com/gabrieleviolait/starfront-arena).
- GV Staging: [repository](https://github.com/gabrieleviolait/gv-staging) predisposto; codice e download in attesa di pubblicazione.

- Groundfront Arena: FPS 3D PvP (alpha), [gioca online](https://groundfront-arena.pages.dev/), [repository pubblico](https://github.com/gabrieleviolait/Groundfront-Arena).
