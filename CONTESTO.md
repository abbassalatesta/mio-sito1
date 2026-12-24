# Pappe — contesto del progetto (per riprendere in una nuova chat)

> Allega questo file all'inizio della nuova chat e scrivi cosa vuoi fare. Se la chat ha accesso al repository GitHub `abbassalatesta/mio-sito1`, l'app è il file `index.html` (ramo `main`); altrimenti allega anche `index.html`.

## 1. Cos'è
App web mobile "Pappe": un unico file HTML/JS (~155 KB, in italiano). Crea menu settimanali di pranzo e cena per tutta la famiglia, con:
- ricette e porzioni adattate all'età;
- valori nutrizionali (carboidrati, grassi, proteine, fibre) ed equilibrio settimanale;
- lista della spesa e dispensa, colazioni e spuntini;
- più componenti della famiglia, allergeni e avvisi per età;
- piatti creati dall'utente.

Famiglia dell'utente: una bambina di circa 9 mesi (nata a gennaio 2026) e un adulto.

**Dove si trova**
- **Artifact** (privato finché l'utente non lo condivide): https://claude.ai/artifact/4725yDgpfi7AhSKptXK1Ju — **versione 46** (in prova; `main` alla v45 finché l'utente non conferma). v42 prima versione di Piatti/asilo, v43 ridisegno compatto, v44 rotazione automatica, v45 valori calcolati da soli nel compositore. Il 23/12 l'artifact era stato sovrascritto per errore da una versione ripartita da una base vecchia (Piatti, asilo, Calendario, `adaptNext`, senza famiglia condivisa): copia in `backup/pappe-artifact-2026-12-23-ripartita-da-vecchia.html`, sostituita dalla v42 su richiesta dell'utente. Per riprendere partire sempre da `main` su GitHub.
- **GitHub**: `abbassalatesta/mio-sito1`, file `index.html` su `main`, identico all'artifact v39. Ramo di lavoro usato: `claude/famiglia-condivisa` (backup `backup/pappe-v3-backup-pre-famiglia-condivisa.html`).
- `backup/` nel repository: copie delle versioni precedenti (`pappe-v3-backup-pre-*.html`).
- Dati: dalla v39 **famiglia condivisa** nel db dell'artifact: `fam/meta` (`kids{id:{ord,name,sex,dob,avoid,avoidTxt,ageKey,pv}}`, `custom{id:{...}}`) e `fam/k_<id>` (`plans, done, stock, bought, snk, fix`). Regole: `{path:"fam", read:"interact", write:"interact"}` (Collaboratori e su). Scrittura per differenze (`dDiff`/`dApply`, null = chiave tolta, `update` con unione ricorsiva), base `FB`, ascolto `onSnapshot` di meta e di ogni componente, unione delle modifiche locali non ancora salvate (`onRemote`/`mergeIn`). Il componente selezionato (`cur`) resta locale. Primo avvio: se `fam/meta` non c'è, chi apre carica i suoi dati (anche dal vecchio `data/users/{id}/pappe`, che non viene più scritto); se c'è, lo adotta. Chi non può scrivere vede in sola lettura. Cache locale in `localStorage` (`pappe`). Id dei piatti tuoi scelti a caso fra i liberi (`newCid`) per evitare collisioni.

## 2. Regole di lavoro dell'utente
- "Parliamone prima" / "non fare modifiche": si discute senza toccare il codice. Quando una scelta cambia l'aspetto o il comportamento, chiedere prima.
- **Backup** prima di ogni modifica importante: `backup/pappe-v3-backup-pre-<argomento>.html`.
- **UI pulita**: niente pulsanti in più, stile coerente fra le sezioni, testi brevi.
- **Pubblicazione in due passi**:
  1. prima solo l'artifact (stesso URL), così l'utente prova;
  2. poi `main` su GitHub (pull request + merge) quando l'utente dice "puoi pubblicare".
  Quando l'utente dice "rilascia", fare entrambi.
- **Regola dei rilasci** (vale per tutti i rilasci futuri):
  - un aggiornamento non deve mai cambiare la settimana in corso dell'utente;
  - le modifiche al motore del menu valgono dalla settimana successiva;
  - la settimana in corso cambia solo se l'utente la rigenera o sceglie un piatto;
  - mai toccare pasti preparati, scelti dall'utente o giorni passati;
  - se cambiano le regole del motore, alzare `PV`: `upgradePlans` ricalibra una volta solo le settimane future già create.
- **Verifiche**: provare in Chromium con Playwright (viewport 390×844), confrontare schermate prima/dopo quando la modifica non deve cambiare l'aspetto, dire sempre che non è stato provato su un telefono vero.
- La funzione "pasti fuori casa + adattamento automatico dei pasti successivi" è stata provata e **rifiutata**: non rimetterla se non richiesta.
- Lo **schema settimanale delle proteine** dell'utente è attivo dalla v35: uova 1, formaggi 2, legumi 3, pesce 3, carne bianca 2, carne rossa 1 (12 quadratini pieni) più 3 di margine (uova, legumi, pesce); i 2 pasti restanti sono senza proteine.
- L'ultima prova di spostare i suggerimenti degli ingredienti sopra il campo (per la tastiera del telefono) e il numero di versione nel foglio "i" è stata **scartata** dall'utente: la versione corretta è quella su GitHub.

## 3. Funzioni presenti (v46)
- **Compositore uniforme** (v46): "Crea il tuo piatto" (Sostituisci) e il nuovo piatto della sezione Piatti hanno lo stesso aspetto: titolo "Crea il tuo piatto", interruttore Asilo subito sotto il titolo (in Sostituisci il foglio non ha più il titolo "Cambia il pasto": si apre con la riga giorno · pasto e il titolo "Crea il tuo piatto"; l'interruttore vale anche per "Oppure scegli"), poi il riquadro, riquadro con nome, ingredienti e valori, pulsante principale pieno (`.pb`, id `cgo`; "Salva e metti nel menu" in Sostituisci, "Avanti" in Piatti, "Salva" in Modifica). `cExtra` ora mostra solo l'interruttore della rotazione in Modifica.
- **Valori in automatico nel compositore** (v45): niente più "Calcola". Mentre si aggiungono o tolgono ingredienti compaiono carboidrati, grassi, proteine e fibre per l'età del componente selezionato (`cInfo`, `cMMh`, `cMM`, riquadro `#cmm`), con avvisi brevi: "⚠ Non adatto a … da N mesi", "⚠ Ingredienti da evitare", "Esclusi dai valori: …". Pulsante del compositore (`cGoL`, id `cgo`): Sostituisci e ricerca → "Salva e metti nel menu" (salva e mette nel pasto senza anteprima: `compose(1)` → `putIdea`), "Salva tra i piatti" se non adatto all'età; sezione Piatti → "Avanti"; Modifica → "Salva". Tolta la frase di spiegazione. Gli avvisi (toast) compaiono in alto quando è aperto un foglio, per non coprire i pulsanti (`body:has(.ov.on) .toast`).
- **Piatti nuovi in rotazione automatica** (v44): ogni piatto creato (sezione Piatti o Sostituisci) entra da solo nelle proposte delle prossime settimane per la fascia d'età del componente (`rot`), tranne se ha ingredienti fuori ricettario. L'interruttore "Proponilo nelle prossime settimane" resta solo in Modifica (`cExtra`: edit/copy → rotazione, piatti → Asilo, altrove niente); nel Nuovo piatto della sezione Piatti c'è invece l'interruttore **Asilo**, che passa alla scheda successiva. Motore: `wCtx` elenca i piatti tuoi del pool (`cu`) e `wCost` dà −0.8 a ognuno usato nella settimana, così compaiono se non sbilanciano (prova su 10 settimane: 3–7 settimane su 10; un piatto con salsiccia mai, per lo schema con 1 carne rossa e per i grassi). `PV=5`.
- **Ridisegno compatto di Piatti** (v43, richiesta dell'utente: meno testo, pulsanti che si spiegano da soli): in cima ricerca "Cerca piatto o ingrediente" + pulsante "+ Nuovo" sulla stessa riga, sotto le pillole d'età (Tutte, 6–11 mesi, 1–2 anni, 3–11 anni, Adulti); righe con nome, età e al massimo 3 ingredienti principali (senza olio, parmigiano, ecc.: `SKIPI`), "⚠" se ci sono allergeni da evitare. Scheda del piatto (`pSheet`): età e tempo come etichette, settimana ‹ ›, giorni, Pranzo/Cena e **Asilo** sulla stessa riga, un solo pulsante che dice dove va ("Aggiungi al menu · Mer 23 pranzo", per un nuovo piatto "Salva e aggiungi · …"), poi "Solo salva | Modifica" (nuovo piatto) o "Modifica | Elimina" (piatto tuo), "Ricetta e valori" chiusa (`recBody`). Nel compositore della sezione Piatti niente testo di aiuto e pulsante "Avanti". L'interruttore asilo è ovunque una riga compatta "Asilo" + interruttore (`aslHTML`).
- **Barra in basso** (v42): Piano | Piatti | Spesa | Famiglia. **Ingranaggio** in alto a destra (Piano, Spesa, Piatti, Famiglia) → foglio **Impostazioni** (`impo`) con "Segnala un problema" (ancora senza invio) e "Dati e backup" (tolto dalla sezione Famiglia).
- **Sezione Piatti** (v42, `drawDishes`): tutti i piatti (base `D`, ricettario `CB`, piatti tuoi) con etichette "tuo"/"ricettario"/"allergeni" ed età (`aLbl`). Filtri: fascia d'età (`pBand`: tutte, 6–11 mesi, 1–2 anni, 3–11 anni, adulti; di partenza quella del componente selezionato), ricerca per nome o ingrediente (`pQ`), ingredienti scelti dai suggerimenti come etichette (`pIng`, tutti obbligatori). "+ Nuovo piatto" (`pNew`, `cOrig='piatti'`) → Calcola → "Salva e metti nel menu" oppure "Salva solo tra i piatti" (`pSaveOnly`). Toccando un piatto (`pDish`) la scheda mostra "Nel menu di …" con settimana (‹ ›, `pWk`), giorno, Pranzo/Cena e interruttore asilo (`pWhen`); piatti fuori età per il componente: "Non adatto a …".
- **Pasti all'asilo** (v42): interruttore "Pasto all'asilo" nella scheda del pasto (`togAsl`), in Sostituisci (vale per "Oppure scegli" e per il piatto creato) e in "Metti nel menu". Salvato in `kid.asl{data-slot:id+1}` (sincronizzato in `fam/k_<id>`, `KDF`), il pasto è anche fissato (`setFix`). Etichetta verde "Asilo" nella card del giorno, "· asilo" nella vista Settimana, "· Asilo" nel titolo della scheda. Conta per equilibrio e ripetizioni (ricalibrazione con Annulla come le altre scelte), ma è escluso dalla spesa (`kidNeeds`) e non scala la dispensa (`prep`, `saveCopy`). "Rigenera" non lo tocca.
- **Piano**: selettore Giorno/Settimana, striscia dei giorni, pranzo e cena, colazioni e spuntini (3 preparazioni a settimana), "Segna come preparata" (scala la dispensa).
  - Sotto i pasti, una riga con l'equilibrio del giorno ("Giorno in equilibrio · carboidrati x%, grassi y%, proteine z%" oppure "Poche proteine" ecc.).
  - Foglio "i": spiegazione dei valori e dell'equilibrio.
  - **Settimana**: scheda con "N di 7 giorni in equilibrio" (il dettaglio dei giorni fuori equilibrio è sotto il giorno, v40), sezione **Macro** con barre di carboidrati, grassi e proteine (media della settimana e fascia per l'età), fibre se l'età le prevede, sezione **Proteine** a quadratini a tutta larghezza (pieno, manca, margine tratteggiato/usato, oltre in arancione); pallino verde/arancione accanto a ogni giorno. Non c'è nella vista Famiglia.
- **Scheda del pasto**: "Segna come preparata", poi la riga "Modifica | Sostituisci | Elimina" (Elimina solo per i piatti tuoi), "Chiudi" in fondo.
- **Modifica**:
  - su un piatto tuo modifica il piatto ovunque compaia;
  - su un piatto dell'app crea un piatto tuo **solo per quel pasto**, con nome e ingredienti dell'originale e i grammi originali; l'originale resta negli altri giorni;
  - si conferma con **Salva**: niente cambiamenti → "Nessuna modifica"; solo il nome → aggiorna il nome senza ricalcolare; ingredienti cambiati → ricalcola i valori e ricalibra la settimana.
- **Piatti tuoi in rotazione** (v38): nel compositore (crea e modifica) l'interruttore "Proponilo nelle prossime settimane", spento di default e disattivato se c'è un ingrediente fuori ricettario. Vale per la fascia d'età del componente selezionato (`BAND`: 6–11 mesi, 1–2 anni, 3–11 anni, dai 12 anni; campo `rot` del piatto) e mai sotto l'età minima degli ingredienti. Il piatto entra in `pool()` con le stesse regole; quando lo mette il motore è un pasto libero (`isFix`). La scheda del piatto mostra l'etichetta "Nelle prossime settimane · fascia" e, con più componenti, "Porzioni in famiglia" (grammi per ognuno). Backup `pappe-v3-backup-pre-rotazione-piatti-tuoi.html`.
- **Elimina** (solo piatti tuoi): schermata di conferma che dice quanti pasti futuri e di quali componenti verranno sostituiti con proposte equilibrate. I pasti preparati e i giorni passati lo conservano.
- **Sostituisci** (foglio "Cambia il pasto"):
  - **Crea il tuo piatto**: nome + ingredienti scelti dal ricettario ingredienti, con suggerimenti mentre si scrive, etichette rimovibili e Invio per testo libero separato da virgole. Gli ingredienti sconosciuti restano segnati "non nel ricettario" ed esclusi dai valori. Poi **Calcola** → anteprima → "Salva e metti nel menu".
  - **Cerca nel ricettario**: cerca piatti o ingredienti; suggerisce tutti gli ingredienti e i piatti del ricettario.
  - **Oppure scegli**: elenco dei piatti adatti; poi lo scambio con un altro pasto.
- **Rigenera la settimana** (v41): cambia solo i pasti liberi (`freeSl`): restano preparati, giorni passati e pasti scelti dall'utente. `fixDone` ripara le settimane in cui un pasto preparato mostrava un altro piatto (rigenerazioni delle versioni precedenti): il piano torna al piatto registrato in `done`.
- **Ricalibrazione automatica**: quando l'utente sceglie, modifica o scambia un piatto, l'app ricalibra prima l'altro pasto del giorno e poi la settimana, toccando solo i pasti proposti dall'app. Un avviso dice quali pasti sono cambiati, con "Annulla".
- **Avvisi per età**: ingredienti sconsigliati sotto una certa età.
  - Limite rigido (piatto bloccato per quel componente): miele, sale, zuccheri, salumi, formaggi salati/affumicati/erborinati, molluschi, pesce affumicato o sotto sale, dado, funghi, olive e capperi, cioccolato e cacao, caffè, alcol.
  - Solo nota sotto i 4 anni: frutta secca, uva/ciliegie/pomodorini, peperoncino.
  - Un piatto tuo troppo "adulto" per il componente mostra "da N mesi" e il pulsante "Non adatto a …".
- **Spesa/dispensa**, **Famiglia** (più componenti, allergeni glutine/latte/uova/pesce/legumi + testo libero), **Segnala** (solo anteprima, nessun invio).
- Selettore del componente come chip nell'header; fogli chiudibili trascinando verso il basso.
- Backup: export/import (base64 JSON, validazione, doppia conferma); salvataggio locale + account (sospeso sopra 240 KB).

## 4. Dettagli tecnici
- **Stato `S`**:
  - `kids[]`: id, name, sex, dob, `plans{lunedìISO:[14 id]}`, `done{data-slot:id+1}`, stock, bought, avoid[], avoidTxt, ageKey, snk, `fix{data-slot:id+1}` (pasti scelti dall'utente), `pv` (versione motore applicata);
  - `cur`, `custom[]` (piatti tuoi `{id 100–199, n, i0, m0, x, h}`).
  - `S.plans/done/stock/bought/ageKey` sono proxy sul componente corrente `K()`.
- **Piatti** (`B` mappa id → piatto; `R[id]={t,s[]}` ricette):
  - `D` = piatti di base usati per generare il menu:
    - 0–13 pappe 6–24 mesi;
    - 14–20 piatti 10 mesi–12 anni;
    - 21–29 piatti per bambini dai 2 anni;
    - 30–49 adulti (internazionali segnati `int`: 37–47, 49);
    - `XD` aggiunti: 50–59 piatti 10 mesi–12 anni, 70–74 pappe 6–12 mesi, 76–86 piatti italiani per adulti; v35: 67–69, 75, 87, 88 pappe senza proteine 6–12 mesi, 89 pappa con ricotta, 90–93 piatti senza proteine 10/12 mesi–12 anni, 94 pollo 12 mesi–12 anni, 95 e 99 senza proteine (2 anni+/adulti), 96–98 piatti con formaggi. Gli id <100 sono tutti occupati.
  - `SND` 60–66: colazioni e spuntini, fuori dal menu.
  - `CB` 200–249: ricettario (36 italiani + 14 pappe 236–249), **solo su ricerca** (scelta dell'utente).
  - Piatti tuoi: 100–199.
  - Ogni piatto `{id,n,t,a:[minMesi,maxMesi],i0,m0,...}`; porzioni scalate da `fac(mesi)` in `applyAge()` (<8:.75, <10:1, <12:1.25, <24:1.5, <48:2, <84:3, <144:3.5, ≥144:4).
- **Ricettario ingredienti**:
  - `NU`: 288 voci, nome → [carboidrati, grassi, proteine, fibre per 100 g, porzione base; 0 = non entra nelle porzioni];
  - `ALI`: 146 sinonimi;
  - funzioni `parseIng`, `resolveIng` (prima il nome intero, poi senza parole vuote; vince il nome o sinonimo più specifico), `calcM`;
  - allergeni `GR`, gruppi proteici `GI`/`gOf`, basi `BASEI`/`bOf`, regole per età `AGE`/`minA`/`ageInfo`.
- **Compositore**: `cmpHTML`, `cSug`, `cAdd`, `cTxt`, `compose`, `ideaView`, `putIdea`, `editDish`/`saveEdit`, `copyDish`/`saveCopy`, `delCustom`/`delDo`; stato `cName`, `cSel`, `cOrig` ('pick' | 'ideas' | 'edit' | 'copy'), `cEdit`, `cSlot`.
- **Motore del menu**:
  - obiettivi per età `TGT`, come quota di energia di pranzo + cena:
    - <12 mesi: carboidrati 42±10, grassi 40±8, proteine 18±6;
    - <36 mesi: carboidrati 45, grassi 36, proteine 18;
    - <12 anni: carboidrati 50, grassi 32, proteine 18, fibre ≥8 g/1000 kcal;
    - adulti: carboidrati 50, grassi 30, proteine 20, fibre ≥12;
  - schema `GW` [quota, quota+margine]: uova [1,2], latticini/formaggi [2,2], legumi [3,4], pesce [3,4], carne bianca [2,2], carne rossa [1,1]; `GWN` nomi mostrati; in `wCost`: manca 2.5, margine usato 0.9, oltre 2 per pasto, pasti senza proteine diversi da 14−somma quote 0.9; stesso gruppo proteico in due giorni consecutivi 1.5 (v37); quote abbassate se per l'età ci sono pochi piatti del gruppo (`wCtx`);
  - `wCost` penalizza:
    - giorni fuori equilibrio (peso maggiore);
    - stesso piatto nello stesso giorno;
    - ripetizioni nella settimana, di più se in giorni consecutivi;
    - stessa base o stessi ingredienti principali a pranzo e cena;
    - basi oltre il limite settimanale (riso 3, polenta 2, altre 4);
    - più di 2 piatti internazionali a settimana;
  - `balance` fa una ricerca locale sui pasti liberi (sostituzioni + scambi); `rebal` agisce dopo una scelta dell'utente; `upgradePlans` con `PV=5` (v44: preferenza per i piatti tuoi in rotazione);
  - risultati di prova (v35, 20 settimane per 13 età): giorni in equilibrio 100%, nessun doppione nello stesso giorno, nessun piatto ripetuto nella settimana; v37: stesso gruppo in giorni consecutivi quasi mai (al massimo 2 casi su 20 settimane per età), schema esatto 80–100% (13–20 mesi più spesso fuori di un pasto), giorni in equilibrio 98–100%.
- Il Calendario è stato tolto dalla barra (v35); il codice `drawCal` resta ma non è raggiungibile.
- **Trappole note**:
  - negli handler inline non usare una funzione globale `open` (usare `openPick`);
  - gli attributi con apostrofi vanno passati da `E()`;
  - i nomi dei piatti tuoi vengono ripuliti con `cleanN`;
  - `fixWeeks` non sostituisce id ≥100;
  - `bkOk` accetta nei piani ogni id esistente tranne gli spuntini (`SND`);
  - i test che dipendono dalla data vanno lanciati con l'orologio fissato (`page.clock.install`).
- **Test**: script Playwright scritti di volta in volta nello scratchpad (non salvati nel repository): generazione di 20 settimane per 8 fasce d'età, compositore, avvisi per età, ricalibrazione/Annulla, modifica/eliminazione, backup, confronto pixel delle schermate.

## 5. Sicurezza
L'app non ha codice server. Rischi reali:
- dati familiari sensibili nei backup;
- condivisione del link;
- nessun audit indipendente.

L'artifact resta privato finché l'utente non lo condivide. I valori nutrizionali sono stime da tabelle italiane arrotondate e le regole per età seguono indicazioni pediatriche comuni: da confermare con il pediatra.

## 6. Decisioni prese (storico)
- Niente AI a runtime e niente server: solo ricettario integrato + ingredienti scelti dall'utente.
- Il menu usa piatti pronti (ricette fisse), non composizioni automatiche dagli ingredienti: più sicuro per lo svezzamento.
- Il ricettario `CB` non entra nella generazione del menu.
- Menu degli adulti misto, ma con al massimo 2 piatti internazionali a settimana.
- Ricalibrazione automatica con avviso e Annulla, ma solo sui pasti proposti dall'app.

## 7. Da fare / idee aperte
- **Versione pubblica con famiglie separate** (rimandata dall'utente): niente username e password; ogni famiglia è un link con chiave segreta nel frammento `#` (anche come QR generato nell'app, mai con servizi esterni); dati cifrati sul telefono (WebCrypto) e salvati come blocchi cifrati in un archivio minimo (proposto Cloudflare Workers + KV, pubblicato dall'utente con le sue credenziali); unione delle modifiche sul telefono riusando `dDiff`/`dApply`; pulsante "Cambia link della famiglia"; backup. Prima dell'apertura: revisione di sicurezza indipendente e informativa privacy. Oggi (v39) l'artifact ha un solo spazio comune per tutti gli invitati: per un'altra famiglia serve una copia separata dell'artifact.
- **Segnala** (nelle Impostazioni): manca l'indirizzo email di destinazione (deve fornirlo l'utente).
- Pasti all'asilo: non ancora mostrati nella vista Famiglia (Tutti insieme).
- Quantità facoltative quando l'utente crea o modifica un piatto.
- "Salva" invece di "Calcola" anche nella creazione di un piatto nuovo.
- Decidere se modificare un pasto già mangiato debba ricalibrare gli altri pasti (oggi lo fa).
- Indicatori della settimana anche nella vista Famiglia.
- Decidere se il motore può usare da solo i 3 quadratini di margine (oggi punta ai 12 esatti).
- Pappe senza proteine: farle confermare al pediatra.
- Sul telefono la tastiera può coprire i suggerimenti degli ingredienti, che compaiono sotto il campo. Una correzione è stata provata e scartata: riparlarne con l'utente se il problema si ripresenta.
- Possibili: salvataggio dei piatti tuoi per singolo componente invece che per famiglia, più piatti di base.
- Mai provata su un telefono vero: chiedere riscontri all'utente.

## 8. Come riprendere
1. Apri la nuova chat con accesso al repository `abbassalatesta/mio-sito1` (oppure allega `index.html`) e allega questo file.
2. Per una modifica: backup in `backup/` → modifica → prova in Chromium → pubblica l'artifact sullo stesso URL (passando l'URL come `url`; leggerlo prima con `read` se la chat è nuova) → quando l'utente conferma, pull request + merge su `main`.
3. A ogni rilascio aggiornare questo file (versione e funzioni).
