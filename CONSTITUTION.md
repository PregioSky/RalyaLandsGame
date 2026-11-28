# Costituzione condivisa — RalyaLands

## 1. Scopo e fonti

Questo documento raccoglie le regole comuni per Codex e Claude Code nel progetto RalyaLands. Le richieste esplicite dell'utente possono cambiare le scelte di progetto qui descritte; in quel caso applicare la richiesta e aggiornare i documenti pertinenti, senza chiedere una conferma aggiuntiva per il solo fatto che la scelta precedente era documentata.

Le fonti hanno ruoli diversi:

| File | Ruolo |
| --- | --- |
| `AGENTS.md` | Ingresso alle istruzioni di progetto per gli agenti. |
| `CLAUDE.md` | Ingresso per Claude Code; richiama le stesse regole condivise. |
| `CONSTITUTION.md` | Regole di lavoro e decisioni fondamentali da preservare. |
| `CombatPrototype.md` | Guida operativa e stato attuale del prototipo. |
| `CHANGELOG.md` | Storia cronologica, con autori, scelte, correzioni e verifiche. |

Gli asset e l'editor sono l'evidenza dell'implementazione effettiva. Se contraddicono la documentazione, ispezionare la differenza e registrare la rettifica; non assumere che una descrizione storica rappresenti lo stato corrente.

## 2. Regole attuali del prototipo

Preservare queste scelte negli interventi che non ne richiedono il cambiamento:

- Mappa di prova separata: `/Game/CombatPrototype/Lvl_CombatPrototype`, derivata da `Lvl_TopDown`. Resta l'arena di solo combattimento. L'esplorazione ha la propria mappa `Lvl_Exploration`, con `BP_ExploreGameMode` e `BP_ExploreController` (voce 068).
- Esplorazione in stile Baldur's Gate 3 (voce 068), ma con un gruppo di cinque personaggi, gli eroi del prototipo, per scelta dell'utente.
  - Fuori dallo scontro non ci sono turni né budget: si guida un personaggio e gli altri lo seguono in formazione. F1–F5 cambiano il personaggio guidato.
  - Lo scontro inizia quando un nemico vede un alleato o quando si clicca su un nemico. Coinvolge il solo gruppo di quel nemico e tutti gli alleati, tranne quelli in furtività non scoperti (voce 072, come in BG3, per scelta dell'utente).
  - Gli alleati non scoperti restano fuori dall'iniziativa e, durante il turno di un alleato, si guidano liberamente mentre lo scontro attende. Entrano nello scontro quando vengono scoperti o subiscono danni, con una propria iniziativa; se entrano attaccando, al primo turno l'azione risulta già spesa.
  - Dopo la vittoria si torna all'esplorazione: gli alleati a terra si rialzano con 1 HP e risorse e HP si conservano.
  - Furtività del gruppo con N (voci 069 e 071): i coni visivi dei nemici diventano visibili e, entrando nel cono di un nemico, l'alleato tira Furtività contro la sua Percezione passiva; il fallimento avvia lo scontro. Entro 3 m chi è in vista viene sempre notato. Se lo scontro parte dal giocatore, i nemici che non hanno notato nessuno sono sorpresi come in 5e: perdono il primo turno e non reagiscono fino alla sua fine. Gli alleati in furtività fuori vista iniziano nascosti. Gli eroi nascosti o in furtività camminano accucciati, per richiesta dell'utente.
  - Dialoghi con i PNG in stile BG3 (voce 073): parla il personaggio guidato. Le risposte possono richiedere prove sociali (Persuasione, Inganno, Intimidazione, Intuizione), con CD e probabilità visibili; 20 e 1 naturali riescono e falliscono sempre, e ogni prova si tenta una sola volta. I dialoghi sono dati per istanza in `BP_NPC`, non grafi. Regia cinematografica in stile BG3 (voce 074): campo e controcampo calcolati dalle posizioni dei due interlocutori, non sequenze scritte a mano per ogni dialogo, con bande nere e sottotitoli.
  - Oggetti interattivi e riposo (voce 070): forzieri con bottino e cancelli, in `BP_Interactable` guidato dalle variabili d'istanza, il clic sinistro tenta di aprirli e, se sono chiusi a chiave, viene rifiutato; il tasto destro apre un menu con Scassina (arnesi da scasso) e Forza (Atletica), per scelta dell'utente (voce 071). Riposo breve (R, due per riposo lungo: metà degli HP e capacità da riposo breve) e riposo lungo (P: tutto).
  - La disposizione delle unità è nei dati del controller (`Spawn*`), non nel grafo.
- Implementazione delle regole di gioco in Blueprint. Python è uno strumento di authoring e verifica nell'editor, non una dipendenza del gameplay.
- Camera e base del movimento al clic provengono dal template TopDown. Ezio V2, Nephilim, Zestial, Dreyfus e Occhio Torvo usano i propri modelli Meshy (`BP_CombatUnit_<Nome>`, asset in `/Game/Characters/<Nome>/`, sorgenti in `SourceArt/Characters/<Nome>/`); le guardie restano manichini, da sostituire più avanti: non vanno animati ulteriormente (voce 056). Per Ezio usare esclusivamente le sorgenti in `SourceArt/Characters/Ezio/v2/`; le sorgenti V1 sono state cancellate su richiesta dell'utente (voce 051) e restano solo nella cronologia git. La velocità visiva di spostamento può differire per unità (Ezio 290 cm/s, Nephilim 600 cm/s), senza cambiare il budget in metri.
- Cinque alleati controllati dal giocatore (Ezio, Nephilim, Zestial, Dreyfus, Occhio Torvo) contro tre guardie automatiche e un Fanatico del culto incantatore (voce 062; voce 056 per le tre guardie, prima erano due contro due). Gli array del controller mettono gli alleati agli indici 0..`AllyCount`−1 e i nemici dopo; le regole non devono più presumere un numero fisso di unità.
- Gli oggetti riutilizzabili ed equipaggiabili hanno una gerarchia propria in `/Game/Items/`, allo stesso livello di `Characters`: definizioni comuni in `Items/Core`, contenuti per categoria (per esempio `Items/Weapons/Crossbows/HandCrossbow` e `Items/Weapons/Swords` con mesh, materiali e texture). Sorgenti in `SourceArt/Items/`. Non incorporare armi nelle mesh dei personaggi. Slot, equipaggiamento e rimozione sono esposti in Blueprint; socket e pose dipendenti dal rig restano nella configurazione dell'unità. Slot da mischia e a distanza: stocco di Ezio, spada lunga di Nephilim e balestra di Ezio (voci 037–038); alabarda di Zestial e scimitarra di Occhio Torvo (voce 057). Dreyfus combatte a mani nude e la bacchetta (`Items/Focuses/`) si impugna solo per gli incantesimi, per scelta dell'utente. La modalità di attacco alterna i modelli visibili; l'arma scelta resta in mano durante i turni altrui e anche all'inizio del proprio nuovo turno, per scelta dell'utente (voce 040, sostituisce il ripristino della mischia della voce 039); la morte nasconde le armi. Le guardie (`BP_CombatUnit_Guard`) portano una balestra pesante e tornano alla mischia all'inizio del proprio turno (voce 043).
- Oggetti consumabili in combattimento (voce 063), guidati dai dati: tabella `DT_Items` e, nelle schede, l'elenco `Items` con le quantità e `StrMod`. Ogni unità ha il proprio inventario. Pozione di guarigione: azione bonus, cura 2d4+2 su sé stessi o su un alleato entro 1,5 m, e rialza un alleato a terra. Sasso: arma improvvisata da lancio che sostituisce un attacco, come la Spinta. Ha gittata 6/18 m, tiro d20 + modificatore di Forza senza competenza, danno 1d4 + Forza contundente, e svantaggio e copertura come per gli attacchi a distanza. Bevuta e lancio hanno animazioni per personaggio; il passaggio della pozione a un alleato riusa per ora il gesto di lancio (voce 065). Le guardie e il Fanatico non usano oggetti.
- La camera segue l'unità attiva. Zoom morbido con rotellina fra 4,5 e 22 m, mantenuto al cambio turno; avvicinandosi l'inclinazione si abbassa da −50° a −25°, scelta confermata dall'utente nella voce 025. L'inquadratura ravvicinata deve mantenere Ezio visibile sopra l'HUD.
- Rotazione orizzontale della camera con tasto centrale premuto e trascinamento del mouse. Orientamento condiviso e conservato al cambio turno; disponibile anche durante i turni delle guardie. L'inclinazione resta controllata dallo zoom. Il trascinamento non impartisce ordini di movimento o attacco (voce 027).
- WASD trasla l'inquadratura sul piano secondo l'orientamento della camera, entro 12 m dall'unità attiva. Lo scostamento resta condiviso al cambio turno e C ricentra la camera (voce 064).
- Ordine dei turni per iniziativa D&D 5e (d20 + bonus della scheda) tirata a inizio scontro; saltare le unità sconfitte. Ogni unità ha una reazione per round, usata per l'attacco di opportunità quando un nemico esce volontariamente dalla sua portata di 1,5 m. Impugnare l'arma a distanza impedisce l'attacco di opportunità, senza consumare la reazione; non si cambia automaticamente arma per reagire (voce 039). I manichini conservano la loro configurazione di attacco in mischia anche senza un modello di arma.
- Ogni turno concede il movimento della scheda (Ezio 7,5 metri da halfling, Nephilim e guardie 9 metri; voce 033) e un'azione: Attacco (un attacco, o più attacchi con Attacco extra, anche intervallati dal movimento), Scatto (movimento raddoppiato) oppure Disimpegno (nessun attacco di opportunità per il resto del turno); inoltre un'azione bonus, se l'unità ne ha una (Azione scaltra di Ezio, Recuperare energie e Potenza del gigante di Nephilim). Nephilim ha Azione impetuosa (un'azione in più, una volta per scontro, dopo aver speso la prima); Ezio ha Schivata prodigiosa (reazione automatica che dimezza il danno di un colpo da un attaccante visibile); Nephilim ha la Runa della pietra (reazione automatica: un nemico che termina il turno entro 9 m fa un TS Saggezza o resta affascinato, cioè fermo e senza azioni; voce 059, sostituisce la Runa della nuvola della voce 058). Elusione è di livello 7 ed è esclusa (voce 042). Spinta (al posto di un attacco, Atletica contrapposta, 1,5 m) e Salto (azione bonus come in BG3, gittata dalla Forza, pagato in movimento, senza attacchi di opportunità) dalla voce 048. Come in Baldur's Gate 3, per scelta dell'utente (voce 046): gli alleati a 0 HP vanno a terra e fanno i tiri contro la morte, Aiutare (azione, entro 1,5 m) li rialza con 1 HP, Schivare non esiste; le guardie a 0 HP muoiono. Le guardie possono colpire gli alleati a terra: vantaggio, critico in mischia, 1 fallimento contro la morte per colpo (2 se critico), come in 5e (voce 054). È consentito muoversi dopo aver attaccato, se resta budget.
- Riferimento di stile: Baldur's Gate 3. Movimento libero e naturale sul NavMesh, anche di pochi passi, misurato in metri; nessuna griglia né aggancio alle celle, scelta confermata dall'utente.
- Corpo a corpo a 1,5 metri fra i centri delle unità, come i quadretti adiacenti di D&D, con tolleranza tecnica di 0,5 cm. La misura fra i bordi è stata provata e scartata perché visivamente troppo distante.
- Clic sul nemico: pianificare un punto libero in portata, avvicinarsi entro il budget e attaccare. Il punto scelto deve rimanere stabile per quell'ordine. Anteprima e clic d'attacco richiedono che il raggio del cursore colpisca il nemico. Il terreno circostante rimane una destinazione di movimento (voce 065).
- Le unità ferme devono essere ostacoli già nel NavMesh, come i muri. L'unità attiva non deve ostacolare se stessa. In combattimento RVO è disattivato: non reintrodurre deviazioni locali che sostituiscano la pianificazione degli ostacoli. Unica eccezione: gli alleati che si spostano insieme in esplorazione (voce 068), con RVO spento all'inizio dello scontro.
- Anteprima e ordine effettivo devono usare lo stesso criterio di pianificazione. Il tratto oltre budget è rosso; sul nemico la barra rossa appare solo se il movimento non basta.
- Regole D&D 5e semplificate, con valori nelle schede `DT_CombatSheets`: Ezio halfling Ladro 5 Furfante; Nephilim umano Guerriero 5 Cavaliere runico (Potenza del gigante con urlo di trasformazione, Runa del fuoco, Runa della pietra; voce 058, sostituisce le manovre da Maestro di battaglia della voce 049); Zestial aasimar Paladino 5 del Giuramento della Gloria; Dreyfus aasimar Stregone 5 di Discendenza draconica; Occhio Torvo drow Warlock 5 dell'Insondabile (voce 056); guardie Veterano. Tiri salvezza con i bonus della scheda; condizioni prono (Spinta a terra), trattenuto (Runa del fuoco, voce 058) e affascinato (Runa della pietra, voce 059), con vantaggio e svantaggio come in 5e; la condizione spaventato (voce 049) resta implementata ma nessuna meccanica attuale la impone. Tiro per colpire d20 + bonus contro la CA; 20 naturale critico (dadi raddoppiati), 1 naturale mancato; danno a dadi; Attacco extra e Attacco furtivo (una volta per turno, con vantaggio o con un alleato entro 1,5 m dal bersaglio). Nascondersi come in D&D: solo fuori dalla vista dei nemici, che vedono entro un cono orientato (regola della casa in stile Baldur's Gate 3, valori nella scheda) e senza ostacoli; prova di Furtività contro Percezione passiva; il nascosto non è bersagliabile e attacca con vantaggio, e viene rivelato attaccando o fermandosi in vista. Anteprima e HUD mostrano probabilità e tiri come in Baldur's Gate 3. Attacco a distanza per Ezio (balestra leggera, voce 034) e per le guardie (balestra pesante del Veterano, usata dall'IA, voce 043): da fermo, con linea di tiro, svantaggio oltre la gittata normale o con un nemico adiacente che vede il tiratore, un tiro per azione. Copertura come in 5e (voce 035): mezza +2 CA, tre quarti +5 CA, totale non bersagliabile a distanza; anche una creatura fra attaccante e bersaglio dà mezza copertura. L'azione Cercare non è prevista, per scelta dell'utente.
- Incantesimi in stile Baldur's Gate 3 (voce 060), guidati dai dati: la tabella `DT_Spells` (forma, livello, costo, gittata, area, dadi, TS, concentrazione) e, nelle schede, CD, bonus d'attacco, slot ed elenco degli incantesimi. Trucchetti a volontà, slot spesi dal più basso, con possibilità di sceglierne uno superiore; la regola dell'unico incantesimo di livello per turno fra azione e azione bonus; concentrazione con TS di Costituzione al danno. Scudo è una reazione automatica, come le altre reazioni del prototipo. Liste implementate: Zestial Benedizione, Cura ferite, Punizione divina; Dreyfus Dardo di fuoco, Dardo incantato, Scudo, Palla di fuoco; Occhio Torvo Deflagrazione occulta e Maleficio. Le liste complete al livello 5 sono state approvate dall'utente e verranno completate nelle voci successive. Palla di fuoco colpisce anche gli alleati, come in 5e, e l'anteprima lo segnala; il punto d'origine richiede linea di vista e chi ha copertura totale rispetto a esso non è colpito (voce 061). L'incantatore nemico (Fanatico del culto, voce 062) usa lo stesso sistema: Fiamma sacra, Infliggi ferite, Scudo della fede e Comando, scelti dall'IA in base al valore atteso.
- Le guardie preferiscono bersagli e punti d'arrivo che non provocano attacchi di opportunità, poi valutano fragilità e distanza. Il rischio comprende il movimento effettivamente disponibile, incluso Scatto, e un margine prudenziale di 20 cm per gli approcci dell'IA. Se tutti gli approcci provocano, provano prima a saltare (azione bonus) in un punto fuori dalla portata degli altri nemici da cui raggiungere il bersaglio, poi usano Disimpegno rinunciando agli attacchi (voce 054); se l'azione è già spesa, terminano il turno invece di iniziare un percorso rischioso. Mantengono Scatto sui percorsi sicuri e Disimpegno per ripiegare quando sono gravemente ferite (voce 039, aggiorna 036). Se non possono attaccare in mischia in questo turno e nessun alleato è adiacente, tirano con la balestra al bersaglio con il miglior rapporto HP / probabilità, copertura inclusa (voce 043). Come il giocatore, valutano le probabilità mostrate dall'anteprima: sostituiscono un attacco con la Spinta a terra solo se il valore atteso (riuscita della prova × vantaggio per gli attacchi successivi propri e dell'altra guardia) supera quello dell'attacco; contro bersagli robusti o sfuggenti non la tentano (voce 055).
- I corpi sconfitti, e gli alleati a terra, restano visibili a terra, senza collisione o ostacolo di navigazione.
- Vittoria o sconfitta bloccano ulteriori azioni di gioco. Le animazioni già avviate possono concludersi.

Gli altri parametri tecnici sono descritti nella guida corrente. Modificarli quando necessario per la richiesta, mantenendo coerenti implementazione, anteprima e documentazione.

## 3. Flusso di lavoro

### Inizio dell'intervento

1. Leggere le istruzioni, la guida corrente e lo storico pertinente.
2. Identificare l'applicazione che sta eseguendo il lavoro: Codex oppure Claude Code.
3. Ispezionare lo stato reale prima di scrivere: mappa aperta, eventuale PIE, Blueprint interessati e file esistenti.
4. Distinguere modifiche preesistenti dell'utente da quelle dell'intervento corrente. Non ripristinare né sovrascrivere lavoro estraneo alla richiesta.
5. Comunicare brevemente l'azione prevista e gli esiti rilevanti durante lavori lunghi.

### Modifiche Unreal

- Preferire Unreal MCP e le API dell'editor per leggere, creare e modificare gli asset. Non modificare direttamente i byte dei file `.uasset` o `.umap`.
- Prima di usare un nuovo strumento o una nuova API, leggerne schema e documentazione disponibili nella sessione.
- Leggere i grafi prima delle modifiche e rileggere i rami interessati dopo. Una compilazione riuscita non dimostra che un vecchio collegamento sia stato eliminato.
- In particolare, verificare la rimozione effettiva dei rami ereditati degli input: scrivere un ramo vuoto non è prova che il cablaggio precedente sia scomparso.
- Mantenere gli asset specifici del prototipo in `/Game/CombatPrototype/`, comprese le copie delle animazioni. Preservare le sorgenti del template quando la richiesta non ne richiede la modifica.
- Non cambiare la mappa iniziale o il GameMode globale solo per lavorare sul prototipo. La mappa di prova ha il proprio override.
- Fermare PIE quando serve per le modifiche autorizzate, informando brevemente l'utente. Al termine lasciare una situazione chiara: indicare se PIE è fermato o ancora attivo.
- Salvare gli asset realmente modificati. Non usare salvataggi globali per includere inconsapevolmente modifiche estranee dell'utente.

### Verifiche proporzionate

- Compilare i Blueprint modificati; nel prototipo usare gli avvisi come errori quando possibile e risolvere quelli introdotti.
- Nei pin numerici rispettare il tipo effettivo: i default interi devono essere scritti come `280`, non `280.0`. Dopo correzioni ai default o alla tipizzazione dei nodi generati, salvare e ricaricare dall'editor gli asset interessati, poi ricompilarli: il successo nella sola sessione di authoring non verifica la persistenza su disco (voce 028).
- Per modifiche al gameplay, eseguire prove PIE pertinenti al comportamento cambiato. Per modifiche solo documentali, sono sufficienti controlli di coerenza, collegamenti e contenuto.
- Per movimento e navigazione controllare: percorso pianificato, ostacoli statici e unità ferme, budget effettivo, punto di arresto e assenza di movimento fuori turno.
- Per attacchi e turni controllare, secondo il caso: portata, unicità dell'attacco, punto adiacente libero, blocco durante il feedback, turni automatici e conclusione dello scontro.
- Per i corpi verificare che rimangano visibili e non blocchino collisione o navigazione.
- Per modifiche visive ispezionare anche l'immagine in PIE: i valori numerici da soli non verificano pose, sovrapposizioni o leggibilità.
- Controllare i log per gli errori runtime pertinenti. Non dichiarare assenza generale di problemi oltre l'ambito effettivamente provato.
- Se una verifica non è eseguibile, riportare il motivo e non presentarla come superata. Le prove storiche non diventano automaticamente prove della nuova versione.

## 4. Changelog obbligatorio e attribuzione

Ogni intervento con modifiche persistenti deve aggiungere almeno una voce a `CHANGELOG.md` prima della risposta conclusiva. Sono inclusi asset, codice, configurazioni, documentazione e queste stesse istruzioni.

Una voce può raccogliere i passaggi della stessa attività. Non occorre registrare ogni chiamata a uno strumento. Le conversazioni senza modifiche non devono generare voci fittizie; le verifiche senza modifiche possono essere registrate se utili, indicando che sono sole verifiche.

Usare questo formato, proseguendo l'ID numerico e aggiungendo le voci in fondo in ordine cronologico:

```markdown
## NNN — YYYY-MM-DD — Titolo concreto

Autore: Codex
Tipo: Funzionalità / Correzione / Documentazione / Verifica
Stato: Attuale / Storico / Sostituito da NNN

### Richiesta e scelte

Motivo dell'intervento e decisioni che ne spiegano il risultato.

### Modifiche

- Comportamento aggiunto o corretto e asset/file interessati.

### Verifiche

- Controlli realmente eseguiti ed esito.
- Eventuali verifiche non eseguite, con motivo.
```

Regole di attribuzione:

- Codex scrive `Autore: Codex`.
- Claude Code scrive `Autore: Claude Code`.
- Se più soggetti hanno lavorato alla stessa modifica, elencarli e distinguere i contributi verificabili. Non dedurre coautorie dal semplice uso alternato dei due strumenti.
- L'utente può avere richiesto o corretto una scelta senza essere l'autore materiale della modifica: distinguere le due cose.
- Registrare la data reale nota; non inventare orari, commit, versioni o risultati.
- Per una ricostruzione retrospettiva dichiararne le fonti e i limiti.
- Conservare i tentativi sostituiti, specificando quale soluzione li ha superati. Non riscrivere silenziosamente la storia per far sembrare che una correzione fosse già presente.
- Le rettifiche di errori storici devono essere esplicite e riconoscibili.

## 5. Coerenza e consegna

Prima di concludere:

1. Verificare che gli asset e i file necessari siano salvati.
2. Aggiornare la guida corrente se è cambiato il comportamento; aggiornare questa costituzione se sono cambiate le scelte fondamentali o le regole comuni.
3. Aggiungere la voce di changelog con l'autore corretto e verifiche oneste.
4. Riportare all'utente risultato, modo di provarlo, verifiche eseguite ed eventuali limiti materiali. Citare gli ID del changelog quando utile.

Non duplicare regole divergenti nei file di ingresso dei due agenti. Le modifiche alle regole comuni devono essere effettuate in questo documento e registrate nel changelog.
