# PVP Annunci

Controllo automatico giornaliero degli annunci pubblicati nel Portale delle Vendite Pubbliche per la ricerca configurata relativa a **VALORI/CREDITI** entro un raggio di 25 km.

## Funzionamento

Il workflow GitHub Actions:

1. viene avviato **ogni ora** (minuto 7). GitHub ritarda o salta spesso i trigger programmati, quindi ogni avvio sceglie da solo cosa controllare: alle 23 locali (Europe/Paris) la data di oggi, poi ieri e i tre giorni precedenti, dal più recente; tra quelle non ancora controllate con successo dopo le 22:00 di quel giorno, controlla prima quelle mai controllate (dalla più recente) e poi, tra quelle con un controllo parziale, quella tentata da più tempo, così un giorno che resta parziale non blocca gli altri. Se sono tutte coperte, l'esecuzione termina in pochi secondi. Così un giorno saltato di notte viene recuperato dal primo avvio utile, anche di pomeriggio;
2. installa Node.js, Playwright e Chromium;
3. apre la pagina PVP configurata con un browser reale in modalità headless;
4. segue la paginazione (ordinata per data di pubblicazione) fino alla prima pagina con soli annunci più vecchi e apre le pagine di dettaglio dei candidati;
5. conserva soltanto gli annunci la cui data di pubblicazione coincide con la data target;
6. rimuove i duplicati in base all'URL ufficiale;
7. aggiorna `data/latest.json` e ne salva una copia in `data/history/YYYY-MM-DD.json`;
8. apre una **issue** nel repository per gli annunci non ancora notificati (GitHub invia un'email a chi segue il repository) e li registra in `data/notified-ids.json`.

### Formato della notifica

L'email è la notifica GitHub della issue, composta da `scripts/lib/notify-format.mjs`:

- l'oggetto riporta numero di annunci, data di pubblicazione e prima scadenza delle offerte, per esempio `PVP: 5 nuovi annunci del 13/11/2026 – prima scadenza offerte 26/11/2026`;
- in cima c'è una tabella di riepilogo (prezzo base, termine offerte, procedura, oggetto con link), omessa se l'annuncio è uno solo;
- seguono le schede, ordinate per scadenza delle offerte (poi per procedura e prezzo base decrescente): prezzo base e procedura nel titolo, descrizione completa, termine offerte con i giorni mancanti alla data del controllo (⏰ se entro 7 giorni), data e tipo di vendita, link al PVP;
- i "beni inclusi" compaiono solo se aggiungono qualcosa alla descrizione: le ripetizioni vengono omesse e, se un bene ne ricopia l'inizio, se ne mostra solo il finale (`… testo`);
- gli avvisi (⚠️) compaiono solo quando servono: controllo non completo o dettaglio dell'annuncio non verificato.

Pagina controllata:

<https://pvp.giustizia.it/pvp/it/lista_annunci.page?searchType=searchForm&page=0&size=48&sortProperty=dataPubblicazione,desc&sortAlpha=citta,asc&searchWith=Raggio%20d%27azione&codTipoLotto=VALORI/CREDITI&raggioAzione=25>

Se il sito è bloccato, indisponibile o non interpretabile, il file dati viene scritto con `status: "partial"` e il dettaglio in `errors`/`warnings`. Un errore non viene quindi confuso con l'assenza di annunci. In caso di errori bloccanti il workflow termina in errore, e GitHub lo segnala via email.

## Esecuzione manuale su GitHub

1. Aprire la scheda **Actions** del repository.
2. Selezionare **Controllo giornaliero PVP**.
3. Fare clic su **Run workflow**.
4. Lasciare vuota la data per controllare oggi in Europe/Paris oppure inserire una data nel formato `YYYY-MM-DD`.

L'esecuzione manuale serve anche a recuperare un giorno il cui controllo è fallito: basta indicarne la data.

Il workflow richiede i permessi di scrittura del `GITHUB_TOKEN` su contenuti e issue. Nel repository, verificare **Settings > Actions > General > Workflow permissions** se il commit automatico viene rifiutato.

## Esecuzione locale

Requisiti: Node.js 20 o successivo.

```bash
npm install
npx playwright install chromium
npm run scrape
```

Per controllare una data specifica:

```bash
TARGET_DATE=2026-10-03 npm run scrape
```

Il fuso orario usato per determinare la data predefinita è sempre `Europe/Paris`.

Test delle funzioni di interpretazione del testo e del formato della notifica (non richiedono Playwright):

```bash
npm test
```

## Formato dei dati

`data/latest.json` (e la copia in `data/history/`) contiene:

- `checked_at`: data e ora UTC del tentativo;
- `target_date`: data controllata in formato `YYYY-MM-DD`;
- `source_url`: pagina PVP configurata;
- `status`: `success` se la copertura è completa e senza avvisi, altrimenti `partial`;
- `error`: riepilogo del problema, oppure `null`;
- `errors`: errori bloccanti (codice e messaggio);
- `warnings`: avvisi non bloccanti, per esempio pagine o dettagli non verificati;
- `coverage`: pagine controllate, annunci visti, candidati trovati e verificati, motivo di arresto e se la copertura è `complete`. Contiene anche `pages` (per ogni pagina: numero di annunci, data più recente e più vecchia, annunci senza data, ordine decrescente rispettato), `site_newest_date` (annuncio più recente in prima pagina) e, se qualche pagina è stata ricaricata perché sospetta, `page_reloads`;
- `announcement_errors`: dettagli che non è stato possibile verificare, con il riferimento alla diagnostica salvata come artifact dell'esecuzione;
- `announcements`: annunci pubblicati nella data richiesta.

Per ogni annuncio vengono salvati, quando disponibili:

- `title`: inizio della descrizione (il PVP non espone un titolo vero e proprio);
- `credit_description`: campo "Descrizione" del lotto (il PVP può troncarlo);
- `asset_descriptions`: descrizioni della sezione "Beni inclusi nel lotto", spesso più complete;
- `court_or_procedure`;
- `publication_date`;
- `sale_type`: tipo di vendita, per esempio `Competitiva`;
- `sale_date`: data della vendita, con l'ora quando indicata (`YYYY-MM-DD` oppure `YYYY-MM-DDTHH:MM`);
- `offer_deadline`: termine per la presentazione delle offerte, nello stesso formato;
- `base_auction_price`;
- `official_url`;
- `detail_verified`: `false` se l'annuncio è stato conservato con i soli dati della lista risultati.

Un risultato `success` con `announcements: []` indica che il controllo è stato completato ma non sono stati trovati annunci pubblicati nella data richiesta.

### Controlli di coerenza

La ricerca si ferma alla prima pagina che contiene solo annunci più vecchi della data cercata, quindi dipende dall'ordine dei risultati. Per questo lo scraper:

- ricarica fino a due volte, a pochi secondi di distanza, la prima pagina se contiene solo annunci più vecchi della data cercata;
- se l'elenco è chiaramente anomalo (date non in ordine decrescente, annuncio più recente più vecchio di quello visto nei controlli riusciti precedenti, oppure di oltre 10 giorni prima della data cercata) ricarica la prima pagina fino a quattro volte, dopo 5, 30, 90 e 180 secondi, azzerando i cookie a ogni tentativo; questi tentativi si contano a parte da quelli brevi, quindi restano tutti disponibili anche se l'anomalia compare dopo i ricaricamenti normali (la notte del 10-11/10/2026 il PVP ha restituito per quasi un'ora una pagina 1 con annunci del 2020-2024 non ordinati);
- confronta la prima pagina con l'annuncio più recente visto nei controlli **riusciti** (`status: "success"` in `data/latest.json` e `data/history/`), così un controllo parziale con un elenco anomalo non falsa il confronto successivo;
- ricarica fino a due volte una pagina successiva se salta indietro di oltre 7 giorni rispetto a dove finiva la precedente (le pagine sono contigue), e segnala `result_page_gap` se il salto persiste;
- segnala `first_page_older_than_previous_run` o `first_page_stale` se l'anomalia della prima pagina persiste dopo i ricaricamenti;
- segnala `result_order_unexpected` se le date non sono in ordine decrescente, dentro una pagina o tra pagine consecutive.

In entrambi i casi lo stato è `partial`: un elenco vuoto non va letto come assenza di annunci.

## Risoluzione dei problemi

### Il workflow non riesce a eseguire il push

Verificare che GitHub Actions disponga del permesso **Read and write permissions**. Il workflow dichiara già `permissions: contents: write`.

### Il risultato ha stato `error`

Leggere il campo `error` e i log dell'esecuzione nella scheda **Actions**. Il portale potrebbe essere temporaneamente indisponibile, aver modificato la struttura HTML oppure aver limitato l'accesso automatizzato.

### Il portale mostra CAPTCHA o limitazioni

Lo scraper non tenta di aggirare CAPTCHA, controlli di accesso o altre restrizioni tecniche. In questi casi registra l'errore e termina l'esecuzione come non completata.

### La struttura del sito è cambiata

Aggiornare le etichette in `scripts/lib/parse.mjs` (con i relativi test in `test/`) o i selettori in `scripts/scrape-pvp.mjs`, quindi avviare manualmente il workflow e verificare `data/latest.json`.
