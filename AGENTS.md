# AGENTS.md

## 1. Scopo e ambito

Queste istruzioni riguardano il sito statico del CV di Paolo Paci. Descrivono le regole del
progetto e il comportamento minimo da mantenere anche in un clone senza moduli locali.

## 2. Istruzioni condivise e precedenza

Leggi prima questo file, poi integralmente i quattro moduli disponibili. Puoi usare gli
strumenti necessari alla lettura iniziale.

- [Workflow operativo](shared/workflow-operativo.md) per scelte, conferme e verifiche.
- [Regole di collaborazione](shared/regole-collaborazione.md) per comunicazione e ruoli.
- [Sicurezza e configurazione](shared/sicurezza-configurazione.md) per i controlli comuni.
- [Flusso di collaborazione](shared/flusso-collaborazione.md) per la precedenza tra moduli.

Git ignora `shared/*.md`. Se manca un modulo, segnalalo e prosegui per quanto consentito.
Nel rispetto delle istruzioni sovraordinate e dei permessi dell'utente, il workflow prevale
sugli aspetti operativi, gli altri moduli sulle rispettive regole comuni. Questo file
specifica le regole del sito e supplisce ai moduli assenti.

### Regole essenziali

- Comunica in italiano. Verifica contesto e modifiche locali. Per domande e analisi in sola
  lettura procedi direttamente. Per modifiche semplici e chiare comunica un piano breve,
  esegui e verifica. Le conferme per singoli step e item valgono solo su richiesta.
- Solo per attività complesse o significative valuta rischi, componenti, durata e fasi.
  Presenta le quattro opzioni seguenti, marca una sola voce con `(raccomandata)` e
  attendi una lettera esplicita, senza ripetere una scelta già ricevuta.

- `A. Applica Modalità piano`
- `B. Applica Modalità piano e la skill [dotnet-task-decomposition](C:\Users\Paolo\.codex\skills\custom\dotnet-task-decomposition\SKILL.md)`
- `C. Applica la skill [dotnet-task-decomposition](C:\Users\Paolo\.codex\skills\custom\dotnet-task-decomposition\SKILL.md)`
- `D. Nessuna delle due`

Se manca il workflow, consiglia A per chiarire il perimetro, B per interventi ampi e
multifase, C per requisiti definiti da scomporre, D quando basta il piano ordinario.
Per A o B chiedi di attivare Modalità piano e attendi Invio. B e C includono la skill
indicata, C senza Modalità piano. D esclude entrambe. Per gli interventi significativi
presenta file, rischi, impatti, permessi e verifiche e attendi il piano approvato. Per
attività complesse, nuove funzionalità o refactoring importanti segui `.agent/PLANS.md`
se presente, aggiorna o crea `PLAN.md` e, se i requisiti non sono formalizzati, `PRD.md`.
L'approvazione completa evita ulteriori scelte di step. Chiarisci i requisiti ambigui e
segnala eventuali incompatibilità prima di implementare.

- Annuncia e usa automaticamente le skill installate e pertinenti, rispettando le scelte
  esplicite e le procedure specifiche. Nessuna skill estende i permessi.
- Non eliminare file, codice, configurazioni o dati, installare dipendenze, operare fuori
  progetto o compiere azioni distruttive senza permesso esplicito. Restano valide le
  autorizzazioni già concesse, inclusa la sola lettura di `D:\Second Brain\Note` e
  l'eccezione circoscritta della sezione 12. Spiega l'impatto delle modifiche sensibili
  e attendi il consenso necessario. Non avviare refactoring estesi senza piano approvato.

## 3. Architettura e tecnologie

- Il repository contiene il sito statico, in lingua italiana, del CV di Paolo Paci.
- L'architettura è frontend client-side, senza backend.
- HTML, CSS e JavaScript senza framework applicativo. AOS gestisce le animazioni e Prism
  l'evidenziazione del codice. Verifica i riferimenti CDN in `index.html`.
- Node.js serve per test e build. Consulta `package.json` per script e dipendenze dichiarate,
  `package-lock.json` per versioni risolte e il workflow di pubblicazione per la versione CI.

## 4. Struttura del repository

- `index.html`: punto di ingresso del sito; include interfaccia AI, widget GitHub, Twitter Card,
  JSON-LD schema.org, barra di navigazione, landmark `main`, skip link e modali accessibili.
- `css/index.css`: stili globali, Glassmorphism, animazioni e temi chiaro e scuro.
- `js/main.js`: logica principale dell'interfaccia, assistente AI, knowledge base, API GitHub,
  cache e retry del widget GitHub e osservatore dello scorrimento.
- `js/hero-code-bg.js`: iniettore dell'animazione di codice nella sezione hero.
- `scripts/build.js`: script Node che genera `dist/`, copia gli asset statici e riscrive l'HTML
  di produzione con asset minificati e hash cache-buster.
- `dist/`: output di produzione generato da `npm run build`, con CSS e JavaScript minificati
  e asset statici copiati.
- `docs/cache-headers.md`: note sugli header HTTP di caching per GitHub Pages e hosting alternativi.
- `tests/`: suite Jest per la logica JavaScript.
- `courses.json`: sorgente dati della sezione `Certificazioni & Corsi`.
- `images/`: immagini, foto profilo e infografiche WebP e PNG.
- `Paolo Paci.pdf`: CV scaricabile.
- `conductor/`: documentazione di progetto, guida prodotto, stack tecnologico, linee guida e track.
- `archive/`: track completati e file legacy.
- `code-demo.js` è la sorgente visualizzata nella hero. `jest.config.js` configura jsdom.
- `docs/STRUCTURE.md` descrive il progetto. `404.html`, `favicon.ico` e il file di verifica
  Google fanno parte degli asset pubblicati. Le firme email sono risorse separate dal sito.

## 5. Comandi di sviluppo

- Server locale: `python -m http.server 8080`; il sito è disponibile su `http://localhost:8080`.
- Test automatici: `npm test`.
- Audit delle dipendenze: `npm audit --audit-level=moderate`.
- `npm audit` è un comando nativo. Non applicare correzioni automatiche senza autorizzazione.
- Per la build e la verifica della produzione applica prima i controlli della sezione 12.

## 6. Convenzioni di codice

- HTML e CSS usano un'indentazione di 4 spazi.
- Il wrapping consigliato è di circa 100 caratteri quando migliora la leggibilità.
- JavaScript preferisce funzioni globali testabili, esposte su `window` quando richiesto da Jest.
- Le classi CSS usano nomi descrittivi o uno stile simile a BEM.
- Le variabili CSS personalizzate, `rgba` e `backdrop-filter` restano coerenti con il
  Glassmorphism esistente.
- Le modifiche dell'interfaccia interessano principalmente `css/index.css` e mantengono lo stile
  esistente.
- Mantieni JSON valido e rispetta la struttura dei dati consumati dal frontend.

## 7. Funzionalità principali

- Conserva nella hero titolo statico, ritratto prioritario e due azioni principali. Mantieni
  separate presentazione e risposte rapide. Verifica il ripiego se `code-demo.js` manca.
- Verifica menu mobile, stato espanso e navigazione per ancore. La timeline usa
  `IntersectionObserver` ed evidenzia le competenze correlate.
- Controlla indice, frecce, download e tema nella galleria e nella modale delle infografiche.
- L'assistente usa risposte locali deterministiche. Prova anche una domanda senza corrispondenze.
- I record di `aiKnowledgeBase` usano `id`, `category`, `priority`, `aliases`, `keywords` e
  `answer`.
- Le nuove informazioni del chatbot richiedono record coerenti in `aiKnowledgeBase` dentro
  `js/main.js` e test in `tests/ai.test.js`.
- Il matching AI usa `normalizeAIInput()`, `findBestAIEntry()` e uno scoring deterministico;
  alias specifici e parole chiave mirate evitano risposte ambigue.
- I chip FAQ sono in `index.html` dentro `#ai-suggestions`; i relativi test sono in
  `tests/chat.test.js`.
- La cache del widget GitHub è versionata, usa un TTL di 6 ore, retry con backoff esponenziale e
  dati di esempio coerenti con il portfolio.
- Per GitHub usa prima la cache valida, poi l'API degli eventi pubblici. Esauriti i tentativi,
  mostra la cache scaduta disponibile, altrimenti i dati di esempio. Limita la diagnostica
  dettagliata allo sviluppo.

## 8. Accessibilità, temi e adattamento agli schermi

- L'accessibilità mantiene `main#main-content`, skip link,
  `nav[aria-label="Navigazione principale"]`, gerarchia dei titoli e ruoli semantici corretti.
- Le immagini informative hanno testi `alt` significativi; le icone decorative usano `alt=""`
  o `aria-hidden="true"` quando inserite in collegamenti già testuali.
- Le funzionalità dinamiche usano `window.a11yAnnounce()` e mantengono `#a11y-status` fuori dalle
  aree nascoste durante l'apertura delle modali.
- Le modali mantengono `openAccessibleModal()` e `closeAccessibleModal()`, gli attributi ARIA,
  il ritorno del focus e il focus trap per Tab, Shift+Tab ed Escape.
- Il contrasto rispetta WCAG 2.1 AA nei temi chiaro e scuro: almeno 4,5:1 per testo normale e
  3:1 per testo grande o componenti dell'interfaccia.
- Il tema persiste in `localStorage.theme` con i valori `dark` e `light`; usa
  `prefers-color-scheme` solo come fallback iniziale e tollera errori di accesso a `localStorage`.
- Il cambio tema aggiorna `data-mode`, `aria-pressed`, `aria-label`, `title`, gli attributi
  `data-dark` e `data-light` delle infografiche e gli annunci accessibili.
- Rispetta `prefers-reduced-motion` nella hero senza avviare timer animati. Verifica la
  modalità mobile alleggerita, il cambio di larghezza e l'assenza di livelli duplicati.

## 9. SEO e indicizzazione AI

- I metadati `title`, `description`, Open Graph, Twitter Card e JSON-LD restano allineati quando
  cambiano ruolo, descrizione, immagine social o URL canonico.
- I dati strutturati delle esperienze storiche usano `Person`, `Occupation` e
  `OrganizationRole`, non `JobPosting`.
- Le informazioni visibili restano allineate tra `index.html`, knowledge base AI e JSON-LD.
- Allinea anche `llms.txt` al profilo pubblicato. Controlla destinazioni e ancore, le direttive
  di `robots.txt` e gli URL in `sitemap.xml` e `sitemap.txt` rispetto al percorso `/CV/`.
  Valida il JSON-LD dopo ogni modifica ai dati strutturati.

## 10. Prestazioni e gestione degli asset

- Le immagini non critiche usano `loading="lazy"` e `decoding="async"`; le immagini informative
  includono `width`, `height` e testo `alt` significativo.
- Mantieni il caricamento prioritario del ritratto. Per ogni nuovo asset verifica gli elenchi
  `staticEntries` e `staticImageEntries` in `scripts/build.js`. La presenza nelle sorgenti
  non garantisce la copia in produzione. Controlla nomi, maiuscole e varianti di tema.

## 11. Sicurezza frontend

- Tratta chat, `courses.json`, risposte GitHub e cache come dati non attendibili. Valida
  tipi e formati. Per testo dinamico usa `textContent` e nodi DOM. Evita interpolazioni
  di dati esterni in `innerHTML`, in particolare nella resa degli eventi GitHub.
- Verifica protocolli e domini attesi prima di creare URL dinamici. Proteggi i link esterni
  aperti con `target="_blank"` mediante `rel="noopener noreferrer"`.
- Non inserire segreti in HTML, JavaScript, cache, log o artefatti. Verifica origine,
  versione e ordine delle risorse CDN prima di cambiarle.

## 12. Build e cache-busting

### Eccezione permanente per la sola build del CV

L'utente autorizza la rimozione e rigenerazione di `dist/` esclusivamente come parte di
`npm run build`. Prima di ogni esecuzione verifica tutti i punti seguenti.

1. Dalla radice del CV risolvi il percorso reale della destinazione. Deve essere esattamente
   la sottocartella `dist/` del progetto. Se manca, verifica il percorso previsto dal genitore.
2. Ispeziona gli script npm, inclusi eventuali hook, e `scripts/build.js`. La pulizia deve
   riguardare solo quella directory. Verifica che le fasi successive producano gli asset attesi.
3. Prima di attraversare la destinazione escludi collegamenti, giunzioni e punti di reparse.
   Controlla anche ogni sottocartella prima di scendervi. Confronta tutti i file, inclusi
   quelli nascosti e ignorati, con gli output previsti. Escludi file estranei, modifiche
   manuali o dati di provenienza incerta. Il solo stato Git pulito non basta.

Se un controllo fallisce o resta dubbio, fermati e chiedi conferma. L'eccezione non copre
`npm run clean` autonomo, cancellazioni manuali, altre directory, installazioni o pubblicazioni.

- Build di produzione: `npm run build`; genera `dist/css/index.min.css`,
  `dist/js/app.min.js` e `dist/index.html` con hash cache-buster.
- Passaggi di build separati: `npm run clean`, `npm run build:css`, `npm run build:js` e
  `npm run build:static`.
- La build esegue nell'ordine pulizia, CleanCSS, Terser e copia statica. Non modificare
  manualmente `dist/`. Il bundle concatena `js/main.js` e `js/hero-code-bg.js`.
- La riscrittura HTML dipende da espressioni regolari. Se cambi tag, attributi, il commento
  `Code background injector` o Prism, verifica anche `rewriteHtml()` e l'assenza di script doppi.
- Nella build generata, Prism CDN precede il bundle locale `js/app.min.js`, necessario per
  `hero-code-bg.js`.
- Le modifiche a `css/index.css` o `js/main.js` possono richiedere l'aggiornamento del parametro
  cache-buster in `index.html`.
- Dopo modifiche agli asset di produzione, `npm run build` deve generare riferimenti in
  `dist/index.html` a `css/index.min.css?v=<hash>` e `js/app.min.js?v=<hash>`.
- Verifica che ogni hash corrisponda ai primi dieci caratteri esadecimali dello SHA-256
  del rispettivo file minificato.
- Verifica locale della produzione: eseguire `npm run build` e aprire
  `http://localhost:8080/dist/` tramite il server locale.

## 13. Test e validazione

- Le nuove logiche JavaScript mantengono una copertura Jest superiore all'80%.
- Misura la copertura con `npm test -- --coverage` e controlla le righe e i rami modificati.
  La soglia è un obiettivo di progetto. Jest non la impone automaticamente.
- Per hero e contenuti verifica `tests/hero-content.test.js`, `tests/hero-code-bg.test.js`
  e `tests/experience-content.test.js`. Per la barra usa `tests/navbar.test.js`.
- I test del widget GitHub in `tests/github.test.js` coprono cache, retry, payload non valido,
  fallback e dettagli degli errori in sviluppo e produzione.
- `tests/modal-accessibility.test.js` copre focus trap e live region;
  `tests/theme.test.js` copre gli annunci del selettore del tema.
- Il test manuale rapido copre anchor, skip link, modale corsi, modali infografiche, persistenza
  del tema, menu mobile e scorrimento fluido.
- I test manuali dell'assistente AI coprono apertura, invio, chip FAQ, knowledge base e fallback.
- I test manuali del widget GitHub coprono caricamento, cache locale, fallback offline e
  diagnostica in sviluppo.
- Le modifiche a `courses.json` richiedono la verifica del caricamento e dell'assenza di errori
  JSON nella console.
- Le verifiche dell'interfaccia coprono più viewport, effetto magnetico e chatbot.
- Per modifiche significative al markup, la validazione HTML prevista usa il validatore W3C.
- Prima di inviare contenuti a un validatore esterno verifica l'autorizzazione alla condivisione.

## 14. Pubblicazione su GitHub Pages

`.github/workflows/static.yml` esegue il controllo `Jest and production build` sulle PR
verso `main`, sui push a `main` e su avvio manuale. Con Node.js 22 esegue `npm ci`,
`npm test -- --ci --runInBand`, `npm run build` e verifica asset, hash e ordine di Prism.
Solo un push o avvio manuale su `main` con verifica superata carica l'artefatto `dist/`.
Solo il job `deploy` riceve i permessi di pubblicazione. L'ambiente è `github-pages`.
La procedura CI non autorizza installazioni locali, push o pubblicazioni senza consenso.

- Configura Pages con origine GitHub Actions (`build_type=workflow`). Evita la pubblicazione
  parallela dalla radice di un branch. La CI ricrea `dist/` dalle sorgenti a ogni esecuzione.
- Dopo il merge verifica una sola pubblicazione per commit, HTTP 200 su `/CV/`, risorse
  minificate e relativi hash, PDF e corsi. Controlla che la pagina non usi gli script sorgente.
- Se la verifica fallisce, correggi la PR e ripeti i controlli. Se il sito pubblicato è
  degradato, individua l'ultimo commit funzionante e ripristina le modifiche necessarie
  tramite PR verificata. Non riattivare la pubblicazione da branch con il deploy automatico attivo.

## 15. Commit e richieste di integrazione

- Usa un branch dedicato e una PR aggiornata rispetto a `main`. Il controllo
  `Jest and production build` è obbligatorio. Non è richiesta una revisione umana.
  Sono vietati push diretti, push forzati ed eliminazione di `main`, anche agli amministratori.
- Le modifiche di ogni commit sono mirate e coerenti con il task.
- `node_modules/` non deve essere incluso nei commit.
- Prima di proporre un commit, lo stato Git permette di distinguere modifiche non correlate.
- Scrivi messaggi brevi in italiano, per esempio `feat(ai): aggiungi informazioni sulla laurea`
  e `fix(ui): correggi la chiusura della modale`.

## 16. Criteri di completamento

Confronta il risultato con il piano. Verifica i file effettivamente modificati, esegui i
controlli pertinenti e segnala rischi e prove omesse con il motivo. Per modifiche solo
documentali verifica riferimenti e coerenza delle regole. Non dichiarare verifiche mai eseguite.

## 17. Manutenzione delle istruzioni

Quando cambiano struttura, funzionalità, comandi o pubblicazione, aggiorna le sezioni
interessate. Mantieni generici i moduli condivisi. Confrontali direttamente, perché
`git diff` non mostra i file ignorati. Verifica che un clone privo di `shared/` mantenga
i vincoli essenziali e lo stesso criterio di scelta del workflow.
