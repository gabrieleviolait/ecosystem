# GV Ecosystem

Atlante interattivo dei progetti di Gabriele Viola. HTML/CSS/JS statici, nessuna dipendenza o compilazione.

## Cloudflare Pages
- Repository: `gabrieleviolait/ecosystem`.
- Project name consigliato: `gv-ecosystem`.
- Branch: `main`. Framework: None. Build command: vuoto (oppure `exit 0`). Output: `public`.
- URL previsto: `https://gv-ecosystem.pages.dev/`. Se Pages assegna un URL diverso, sostituire il dominio in `public/index.html`, `public/en/index.html`, `public/robots.txt`, `public/sitemap.xml` prima del redirect.
- Italiano `/`; inglese `/en/`. Test locale: `python -m http.server 8080 --directory public`.

## WordPress
Dopo aver verificato il deployment, configura un redirect HTTP 301 da `/ecosistema/` a `https://gv-ecosystem.pages.dev/` (inizialmente 302 per collaudo). Non aggiungere un iframe o una copia duplicata. Canonical e hreflang puntano alle URL effettive del sito statico. Inserire la sitemap del nuovo host nella relativa proprietà Search Console; la URL WordPress reindirizzata non deve essere in sitemap.

## Note
57 voci, 46 destinazioni dal portfolio precedente: URL non verificati sistematicamente. Icone vettoriali di funzione, non loghi ufficiali. Modificare entrambe le versioni HTML per aggiornamenti dei contenuti.
