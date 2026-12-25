# lucadesiena.com: sito statico

Questa è la copia del sito che prima stava su Wix. Sono semplici file HTML e non serve nessun programma per costruirli.

## Struttura

| File / cartella | Contenuto |
|---|---|
| `index.html` | Home: presentazione, novità (Toba), team, ex-studenti, didattica, contatti |
| `publications.html` | Pubblicazioni divise per anno |
| `assets/style.css` | Stile grafico |
| `assets/cv-luca-de-siena.pdf` | CV |
| `assets/papers/` | PDF degli articoli |
| `assets/img/` | Foto (team/, alumni/) e figure |
| `copy-of-2025/`, `before/`, ... | Redirect dai vecchi indirizzi Wix, così i link esistenti continuano a funzionare |

## Aggiornamenti tipici

**Aggiungere un articolo.** Apri `publications.html`, copia un blocco `<li>…</li>` dell'anno giusto e cambia autori, titolo, rivista e link. Se c'è un PDF, mettilo in `assets/papers/`.

**Aggiungere un membro del team.** In `index.html`, nella sezione `id="team"`, copia un `<li>` e metti la foto (quadrata, circa 400 px) in `assets/img/team/`.

**Spostare qualcuno tra gli ex.** Sposta il suo `<li>` dalla sezione `team` alla sezione `alumni`.

**Aggiornare il CV.** Sostituisci `assets/cv-luca-de-siena.pdf` con un file con lo stesso nome.

Per vedere il sito in locale basta fare doppio clic su `index.html`.

## Pubblicazione (GitHub Pages, gratis)

1. Su GitHub crea un repository nuovo, per esempio `lucadesiena.com` (pubblico).
2. Carica tutto il contenuto di questa cartella (puoi trascinare i file con "Add file → Upload files", oppure usare git).
3. Vai in Settings → Pages → Source: "Deploy from a branch", branch `main`, cartella `/ (root)`.
4. In Settings → Pages → Custom domain scrivi `www.lucadesiena.com`.

## Dominio (comprato su Wix): trasferimento

1. Wix → Domini → lucadesiena.com → **Trasferisci fuori da Wix**. Wix sblocca il dominio e invia via email il codice di autorizzazione (EPP).
2. Su un registrar economico (Cloudflare Registrar, Porkbun o Namecheap, circa 10–15 €/anno) avvia il trasferimento e inserisci il codice. Il trasferimento include un anno di rinnovo e richiede 5–7 giorni.
3. Nel pannello DNS del nuovo registrar imposta:
   - `CNAME` `www` → `lucadesiena.github.io`
   - 4 record `A` per `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
4. In GitHub → Settings → Pages → Custom domain scrivi `www.lucadesiena.com` e salva. GitHub crea da solo il file `CNAME` nel repository.
5. Nella stessa pagina spunta **Enforce HTTPS** appena il certificato è pronto.
6. Solo quando il sito risponde dal nuovo hosting, su Wix disattiva il rinnovo automatico del piano Premium (va fatto prima del 24 gennaio 2027).

## Da sistemare

- Il PDF "Week 1" (Winter Semester) e lo zip "Data Flegrei" (Summer Semester) erano già rotti su Wix e non è stato possibile scaricarli. Se li hai ancora, mettili in `assets/teaching/`. In `index.html` c'è un commento che mostra dove collegarli.
- Nel vecchio sito "Talone et al. 2025 (GRL)" non aveva un link, e le ultime 7 voci della sezione "Before" non avevano né anno né link. Aggiungili se li hai.
