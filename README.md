# Gestione Prestiti Attrezzatura · v2.1

Un'app per tenere traccia dei prestiti di attrezzatura: inventario, calendario mensile, chi ha cosa e fino a quando. È pubblicata su **GitHub Pages** e i dati si **sincronizzano tra dispositivi** (PC e iPhone) tramite un repository GitHub privato. Si installa sull'iPhone come app e funziona anche offline.

**App:** https://p4oletti.github.io/prestiti/

| File | A cosa serve |
|---|---|
| `index.html` | l'app: tutta la logica e la grafica in un unico file, senza dipendenze |
| `sw.js` | service worker: l'app si apre anche senza rete |
| `manifest.webmanifest`, `icons/` | installazione come app (schermata Home dell'iPhone) |
| `tests.html` | 39 test automatici: date, migrazione, corsie, conflitti, CSV, unione dei dati e sincronizzazione con un GitHub simulato |
| `README.md` | questo documento |

`index.html` funziona anche aperto con un doppio clic dal disco, ma in quel caso i dati restano solo in quel browser.

---

## 0. Configurazione (una volta sola)

### Il repository dei dati
I dati stanno in un **repository privato** separato, `prestiti-dati`, nel file `prestiti.json`. L'app lo crea al primo salvataggio. Il repository dell'app (questo) è pubblico e non contiene dati.

### Il token (uno per dispositivo, oppure lo stesso su entrambi)
1. Vai su **github.com → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token** (link diretto: https://github.com/settings/personal-access-tokens/new).
2. *Token name*: ad esempio `prestiti-iphone`. *Expiration*: fino a 1 anno, poi va rinnovato.
3. *Repository access*: **Only select repositories** → scegli **solo `prestiti-dati`**.
4. *Permissions → Repository permissions → Contents*: **Read and write**. Lascia tutto il resto com'è.
5. **Generate token** e copialo: GitHub lo mostra una sola volta.

### Sul PC (Firefox)
1. Apri https://p4oletti.github.io/prestiti/.
2. Clicca **"Solo locale"** in alto: è lo stato della sincronizzazione. Utente `P4oletti`, repository `prestiti-dati`, incolla il token e premi **Collega**.
3. Se nel vecchio file avevi dei dati, fai **Backup** dal vecchio file e poi **Ripristina…** qui: verranno caricati anche su GitHub.

### Sull'iPhone
1. Apri lo stesso indirizzo in **Safari**.
2. **Condividi → Aggiungi alla schermata Home**. Da qui in poi aprila dall'icona.
3. Tocca **"Solo locale"**, inserisci gli stessi dati e il token (conviene copiarlo dal PC tramite un'app di password o le note).

Quando lo stato diventa **"Sincronizzato"** (pallino verde), è fatto.

### Cosa significano gli stati
| Stato | Significato |
|---|---|
| 🟢 Sincronizzato | i dati qui e su GitHub coincidono |
| 🟡 Da inviare / Sincronizzo… | ci sono modifiche in invio (partono 1,5 s dopo l'ultima modifica) |
| ⚪ Offline | niente rete: le modifiche restano sul dispositivo e partono appena torna |
| 🔴 Errore sync | di solito token scaduto o senza permessi: tocca lo stato per vedere il dettaglio |

L'app controlla se ci sono novità all'apertura, quando ci torni sopra, quando torna la rete e ogni minuto mentre è aperta.

---

## 1. Cosa cambia rispetto alla v1

### Bug corretti
- **Date sbagliate a cavallo dell'anno.** Nella v1, a dicembre i giorni di gennaio in fondo alla griglia diventavano `2026-13-01` e a gennaio quelli di dicembre diventavano `AAAA-00-gg`. Così non si potevano creare prestiti su quei giorni e quelli tra dicembre e gennaio venivano disegnati male. Ora ogni data passa da `Date.UTC`, che gestisce da solo il cambio di mese e d'anno.
- **Testo inserito come HTML.** Un nome come `Luca <b>` rompeva la pagina. Ora gli elementi si creano con `createElement` e `textContent`, e `innerHTML` non si usa più da nessuna parte.
- **Popup aperto due volte** con un click singolo.
- **Colori che cambiavano** quando si eliminava un prestito. Ora il colore dipende dall'id, non dalla posizione nell'elenco.
- **"+N altri"** compariva solo nel primo giorno del prestito. Ora compare in ogni giorno interessato.
- **Ordinamento delle barre non deterministico**: la funzione di confronto non restituiva mai 0.

### Funzioni nuove
- **Modifica di un prestito**: click sulla barra nel calendario o sulla scheda in sidebar.
- **Stato "reso"** con data di restituzione. I prestiti scaduti e non resi finiscono **"In ritardo"**, in rosso, con i giorni di ritardo.
- **Avviso di sovrapposizione**: nel menu a tendina compare "occupato (nome)" accanto all'oggetto, la riga diventa gialla e al salvataggio viene chiesta conferma. Un prestito già reso non blocca più l'oggetto dopo la data di reso.
- **Backup e ripristino JSON**, **esportazione CSV** per Excel (separatore `;`, accenti corretti, protezione contro le formule). In alto c'è un promemoria "Ultimo backup", che diventa giallo dopo 14 giorni.
- **Annulla** dopo ogni eliminazione, modifica, reso o importazione: compare un avviso in basso con il pulsante.
- **Ricerca** per persona, oggetto, categoria o nota. Le barre che non corrispondono vengono attenuate e le liste filtrate.
- **Inventario con stato in tempo reale** ("disponibile" oppure "Mario · fino al 20/12/26"), ordinato per categoria, con suggerimento delle categorie già usate.
- **Archiviazione al posto della cancellazione**: un oggetto che compare in prestiti passati viene archiviato e non cancellato, quindi lo storico resta leggibile. Si può ripristinare.
- **Suggerimento dei richiedenti** già usati nel campo nome.
- **Pulsante "+ Nuovo prestito"** per chi non usa il trascinamento.

### Tecnologia
| Prima (v1) | Ora (v2) |
|---|---|
| Barre posizionate in pixel con `getBoundingClientRect`, ridisegno al resize | **CSS Grid**: ogni settimana è una griglia e le barre usano `grid-column: inizio / span n`. Nessuna misura in pixel e nessun ricalcolo al resize. |
| Eventi del mouse (`mousedown`/`mouseup`) | **Pointer Events**: funzionano con mouse, penna e touch (sul touch si trascina in orizzontale nella settimana; un tocco apre il giorno) |
| Popup fatto a mano | **`<dialog>` nativo**: Esc lo chiude, il focus resta intrappolato nel popup, lo sfondo è inerte |
| `onclick="…"` nell'HTML, funzioni globali | `<script type="module">`, modalità strict, gestione degli eventi delegata ai contenitori |
| Google Fonts (serve la rete) | Font di sistema: zero richieste di rete |
| Solo tema chiaro | **Chiaro/scuro automatico** (`light-dark()`, colori in OKLCH) |
| Nessuna accessibilità | Ruoli ARIA della griglia, etichette leggibili dagli screen reader, **frecce per muoversi tra i giorni** e Invio per aprire, focus visibile, rispetto di "riduci movimento" |
| Layout fisso | **Responsive**: su schermi stretti la sidebar va sotto il calendario |
| — | Stampa: `Ctrl+P` stampa solo il calendario, con i colori |
| Nessuna validazione | Validazione nativa dei moduli e messaggi in italiano |
| — | **Sincronizzazione tra schede**: modifiche fatte in un'altra scheda compaiono subito |
| — | Lo stato si aggiorna a mezzanotte senza ricaricare la pagina |
| — | `navigator.storage.persist()` chiede al browser di non cancellare i dati quando lo spazio scarseggia |

---

## 2. Come si usa

1. **Aggiungi l'attrezzatura** dalla colonna di sinistra: nome e categoria, poi Invio.
2. **Trascina sui giorni** del calendario, oppure clicca un giorno o "+ Nuovo prestito".
3. Nel popup scrivi il **richiedente**, controlla le **date**, aggiungi uno o più **oggetti** (con una nota ciascuno) e salva.
4. **Click su una barra** per modificare il prestito, segnarlo come reso o eliminarlo.
5. Ogni tanto premi **Backup**: i dati stanno solo nel browser (vedi §4).

Tastiera: Tab fino al calendario, **frecce** per spostarsi tra i giorni (si cambia mese da soli), **Invio** per aprire, **Esc** per chiudere il popup.

---

## 3. Architettura

Un unico file HTML: CSS con variabili di design, markup statico e un modulo JS diviso in due parti.

- **`#region core`**: logica pura, senza accesso al DOM, quindi testabile (`tests.html` la estrae ed esegue).
  `isoFromParts`, `addDays`, `monthGrid`, `migrate`, `layoutLanes`, `findConflicts`, `loanStatus`, `toCSV`…
- **Interfaccia**: `render()` ridisegna tutto partendo dallo stato. Ogni modifica passa da `commit(mutate, messaggio)`, che salva una copia dello stato (`structuredClone`) per l'Annulla, salva i dati, ridisegna e mostra l'avviso.

### 3.1 Modello dati (versione 2)

```js
{
  version: 2,
  equipment: [ { id, name, category, archived } ],
  loans: [ {
    id, user,
    start, end,              // 'YYYY-MM-DD'
    items: [ { equipId, note } ],
    returnedAt               // 'YYYY-MM-DD' oppure null
  } ]
}
```

Internamente le date restano stringhe ISO: si confrontano direttamente con `<` e `>` senza problemi di fuso orario. Tutti i calcoli passano da `Date.UTC`, e la formattazione per lo schermo usa `Intl.DateTimeFormat('it-IT', { timeZone: 'UTC' })`.

### 3.2 Migrazione automatica
`migrate()` accetta i tre formati: v0 (un record per oggetto), v1 (con `items` ma senza versione) e v2. Inoltre:
- scarta date impossibili, scambia inizio e fine se sono invertite, toglie gli oggetti doppi dallo stesso prestito e rigenera gli id duplicati;
- conserva come "Attrezzatura rimossa" (archiviata) gli oggetti citati nei prestiti ma assenti dall'inventario;
- **solo per i dati v0 e v1**, segna come resi alla data di fine i prestiti già scaduti, perché quei formati non avevano lo stato "reso" e altrimenti risulterebbero tutti "in ritardo";
- rifiuta file creati da una versione più recente.

Al primo avvio della v2 sui dati vecchi, una copia intatta viene salvata nella chiave `prestiti-data-pre-v2`. Se i dati salvati sono illeggibili non vengono sovrascritti: finiscono in `prestiti-data-corrotto-…`.

### 3.3 Disegno del calendario
1. `monthGrid()` produce le settimane complete, da lunedì a domenica.
2. `layoutLanes()` ordina i prestiti visibili e assegna a ciascuno la prima *corsia* libera, uguale per tutta la sua durata (partizionamento di intervalli con algoritmo greedy).
3. Ogni settimana è una griglia CSS con 7 colonne e righe `28px + N corsie + spazio`. I giorni occupano tutte le righe (`grid-row: 1 / -1`), mentre le barre sono pulsanti posizionati con `grid-column`/`grid-row`. I segmenti che continuano da o verso un'altra settimana hanno il bordo piatto da quel lato.
4. Si vedono al massimo 4 corsie; i prestiti in più diventano "+N altri" nei giorni interessati.

### 3.4 Persistenza locale
Chiave `prestiti-data`: in `localStorage`, e anche in `window.storage` quando l'app gira come artifact. Il caricamento prova prima `window.storage`. La data dell'ultimo backup è salvata in `prestiti-meta`.

### 3.5 Sincronizzazione (`#region sync`)
L'app è **local-first**: lavora sempre sui dati del dispositivo, quindi è immediata e funziona offline. Il motore di sincronizzazione li allinea con GitHub in background.

- **Client** (`createGitHubClient`): usa l'API *contents* di GitHub (`GET`/`PUT /repos/{utente}/{repo}/contents/prestiti.json`) con il token fine-grained. Gli errori sono classificati in offline, token, permessi, repository mancante, limite di richieste e conflitto.
- **Controllo di concorrenza**: ogni `PUT` dichiara lo `sha` della versione da cui parte. Se nel frattempo un altro dispositivo ha scritto, GitHub rifiuta il salvataggio (409/422) e il motore rilegge, unisce e riprova. Non si sovrascrive mai alla cieca.
- **Unione a tre vie** (`mergeData`): confronta per id ogni attrezzatura e ogni prestito tra *base* (ultima versione sincronizzata, salvata in `prestiti-sync-base`), *locale* e *remoto*:
  - cambia un solo lato → vince quel lato, incluse le cancellazioni;
  - cambiano entrambi in modo diverso → vince **questo dispositivo** e compare un avviso;
  - un prestito che usa un oggetto cancellato altrove fa tornare l'oggetto come archiviato.
- **Modifiche durante un salvataggio**: un contatore di revisione evita di segnare come "inviato" ciò che è cambiato mentre la richiesta era in corso.
- **Letture non aggiornate**: l'API di GitHub può restituire per qualche secondo la versione precedente. Gli `sha` già visti sono memorizzati (`prestiti-sync-state`) e una lettura con uno `sha` vecchio viene ignorata, così le modifiche appena salvate non vengono annullate.
- Ogni salvataggio è un commit (`Aggiornamento prestiti da iPhone/Firefox…`), quindi la **cronologia di GitHub è anche uno storico completo**: puoi vedere e ripristinare qualsiasi versione. Nella finestra di sincronizzazione c'è il link diretto.

### 3.6 PWA e sicurezza
- `manifest.webmanifest` e le icone permettono l'installazione. `sw.js` mette in cache la pagina: la scarica dalla rete quando c'è, altrimenti usa la copia salvata, quindi gli aggiornamenti arrivano subito e l'app si apre anche offline. Le chiamate a GitHub non passano dalla cache.
- **Content-Security-Policy**: la pagina può contattare **solo `api.github.com`**, nessun altro dominio.
- Il token resta salvato **solo nel browser del dispositivo** (`prestiti-sync`), mai nel codice né nel repository pubblico. Il collegamento verifica che il repository dei dati sia privato e chiede conferma se non lo è. **"Scollega"** cancella il token da quel dispositivo.

---

## 4. Limiti noti

- **Senza sincronizzazione i dati vivono nel browser.** Collega GitHub (§0) oppure usa Backup/Ripristina.
- **Il token è salvato nel browser.** Chi ha in mano il dispositivo sbloccato può usarlo, ma solo sul repository dei dati. Inoltre tutti i siti GitHub Pages dello stesso account (`p4oletti.github.io/*`) condividono la memoria del browser: non pubblicare lì pagine di terzi di cui non ti fidi. Se perdi un dispositivo, **revoca il token** da GitHub → Settings → Fine-grained tokens.
- I token fine-grained **scadono** (al massimo dopo un anno): quando compare "Token non valido o scaduto", creane uno nuovo e incollalo.
- Se lo stesso prestito viene modificato **in modo diverso** su due dispositivi prima che si sincronizzino, vince quello che si sincronizza per secondo e compare un avviso. La versione persa resta comunque nella cronologia di GitHub.
- Il file dei dati deve restare sotto 1 MB (limite dell'API contents): sono alcune migliaia di prestiti.
- Pensata per **pochi utenti fidati**: chi ha un token può modificare tutto, non ci sono ruoli.
- I conflitti vengono **segnalati ma non bloccati**: a volte la sovrapposizione è voluta.
- Su touch il trascinamento funziona solo in orizzontale dentro una settimana, perché il movimento verticale scorre la pagina. Per periodi più lunghi tocca un giorno e cambia le date nel popup.
- `tests.html` va aperto tramite un server locale (`python -m http.server`), non con doppio click, perché legge l'altro file.

### Idee per il futuro
- Quantità per oggetto (es. 10 cavi uguali) invece di un'unica voce.
- Vista settimanale / per oggetto (timeline stile Gantt).
- Promemoria per le scadenze (notifiche del browser).
- Firma o foto alla consegna e alla restituzione.

---

## 5. Cronologia

1. **v1, base**: inventario, calendario, popup per un solo giorno, un record per oggetto.
2. **v1, multi-oggetto e trascinamento**.
3. **v1, date europee, un prestito per persona, barre continue** (posizionate in pixel).
4. **v1, correzioni delle barre** tra una settimana e l'altra.
5. **v2 (dicembre 2026), riscrittura completa**: correzione del bug di fine anno, CSS Grid, Pointer Events, `<dialog>`, modifica, reso e ritardi, conflitti, backup e CSV, Annulla, ricerca, tema scuro, accessibilità, migrazione automatica e test.

6. **v2.1 (dicembre 2026), online**: pubblicazione su GitHub Pages, sincronizzazione su repository privato con unione a tre vie e controllo dei conflitti, PWA installabile su iPhone, Content-Security-Policy.

Verifica della v2.1: 39 test superati in `tests.html`, di cui 16 su unione dei dati, client GitHub e motore di sincronizzazione con GitHub simulato. Casi coperti: due dispositivi offline, cancellazioni, modifiche durante il salvataggio, letture non aggiornate, rete assente. Prova dell'interfaccia: collegamento, primo invio, ricezione di modifiche da un altro dispositivo e invio automatico, con un GitHub simulato. Il collegamento al GitHub vero va completato con il token (§0).

Verifica della v2: 23 test della logica superati in `tests.html`. Prova manuale in browser partendo da dati nel formato v1 (migrazione, trascinamento, conflitto, salvataggio, modifica, reso, eliminazione con Annulla, filtro, passaggio da dicembre 2026 a gennaio 2027, tastiera, tema chiaro e scuro, schermo da telefono), senza errori in console.
