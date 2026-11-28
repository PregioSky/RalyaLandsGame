# Changelog — RalyaLands

Le voci sono in ordine cronologico, dalla più vecchia alla più recente. Aggiungere i nuovi interventi in fondo, con ID progressivo e autore esplicito secondo `CONSTITUTION.md`.

## Provenienza dello storico

Le voci 001–011 sono una ricostruzione retrospettiva della sessione di lavoro del 2026-11-15, basata sulla conversazione, sugli esiti degli strumenti e sulla precedente guida `CombatPrototype.md`. Non sono stati inventati orari o commit. Tutti questi interventi sono stati eseguiti da **Codex**; non risultano interventi di Claude Code in questa sessione.

Le verifiche riportate nelle voci storiche si riferiscono alla versione di quel momento. I cambiamenti successivi possono sostituire regole e risultati precedenti. La guida `CombatPrototype.md` descrive il comportamento corrente.

## 001 — 2026-11-15 — Ispezione del template e scelta della mappa di base

Autore: Codex
Tipo: Verifica
Stato: Storico

### Richiesta e scelte

L'utente ha chiesto di identificare il livello aperto tramite Unreal MCP, poi di costruire uno scontro a turni riusando il template. Un primo riferimento a `Lvl_Strategy` è stato sostituito dall'utente con `Lvl_TopDown` prima della creazione degli asset del prototipo.

### Modifiche

- Nessuna modifica nella prima ispezione: il livello aperto era `/Game/TopDown/Lvl_TopDown`.
- Ispezionati `BP_TopDownController`, `BP_TopDownCharacter` e `BP_TopDownGameMode`.
- Individuati camera sul personaggio, Enhanced Input, movimento diretto del template e `SimpleMoveToLocation`.
- Scelta una mappa e Blueprint separati per sviluppare il prototipo.

### Verifiche

- Livello corrente letto con `GetCurrentLevel` di Unreal MCP.
- Letti i grafi del controller e i riferimenti del GameMode del template.

## 002 — 2026-11-15 — Primo prototipo di combattimento a turni

Autore: Codex
Tipo: Funzionalità
Stato: Storico; portata, navigazione e sconfitta aggiornate nelle voci successive

### Richiesta e scelte

Creare Ezio e Nephilim contro due guardie, con manichini del template, movimento limitato, attacco base, turni automatici delle guardie e fine dello scontro.

### Modifiche

- Creati `/Game/CombatPrototype/Lvl_CombatPrototype`, `BP_CombatUnit`, `BP_CombatController`, `BP_CombatGameMode` e `BP_CombatHUD`.
- Duplicata la mappa TopDown e rimossi gli ostacoli della copia per partire da un'arena libera. Conservati illuminazione, pavimento e navigazione.
- GameMode del prototipo assegnato come override della mappa; configurazione globale del template mantenuta.
- Ordine Ezio → Nephilim → Guardia 1 → Guardia 2, saltando gli sconfitti.
- Budget 6 metri per turno, un attacco, 100 HP iniziali; danni 40 per gli alleati e 25 per le guardie.
- Prima portata sperimentale di 2 metri. In questa versione gli sconfitti erano nascosti.
- Movimento conteggiato sulla distanza effettiva in piano, con correzione al limite del budget.
- HUD Blueprint Canvas con unità attiva, HP, movimento, disponibilità dell'attacco, pulsante Fine turno e scorciatoia Spazio.
- Camera del template allontanata prima a 1.800, poi a 2.200 cm per inquadrare lo scontro; pannello HUD spostato in basso per non coprire i nemici iniziali.
- Navigazione impostata per la generazione dinamica. Regole di gioco in Blueprint; Python usato per authoring e prove tramite MCP.

### Verifiche

- Quattro Blueprint compilati e salvati, con avvisi trattati come errori.
- PIE: 600 cm percorsi e 0 cm aggiuntivi a budget esaurito; reset a 6 metri al cambio turno.
- Movimento e attacchi automatici delle guardie, attacchi fuori portata respinti, secondo attacco nello stesso turno respinto.
- Vittoria e sconfitta raggiunte; comandi finali bloccati. Prima partita vittoriosa registrata con HP `[50,50,0,0]`.
- Ispezione visiva e controllo dei log runtime.
- Le prove iniziali non avevano rilevato i rami residui dell'input, corretti nella voce 003 dopo la segnalazione dell'utente.

## 003 — 2026-11-15 — Rimozione dei movimenti fuori turno e arresto delle animazioni

Autore: Codex
Tipo: Correzione
Stato: Attuale

### Richiesta e scelte

L'utente ha segnalato Nephilim in movimento senza comando e guardie che continuavano a camminare o mantenevano l'animazione di corsa dopo l'attacco.

### Modifiche

- Individuati e rimossi i rami `Triggered` e di rilascio ancora collegati all'input originale del template.
- Ricreato l'evento del clic con il solo ramo `Started` verso `ClickCommand`; riletta la struttura per verificarne l'effettiva rimozione.
- Aggiunta `StopUnitMotion`: interruzione della navigazione, velocità azzerata e consumo dell'input pendente.
- Applicato l'arresto ad attacco, cambio turno e fine budget.

### Verifiche

- PIE: Nephilim immobile senza input per 1,5 secondi e controllabile al clic.
- Dopo gli attacchi, tutte le unità con spostamento residuo 0 cm, velocità zero, `GroundSpeed = 0` e `ShouldMove = false`.
- Guardie fermate dopo 600 cm anche quando il bersaglio rimaneva distante.
- Controller compilato e salvato.

## 004 — 2026-11-15 — Avvicinamento e attacco con un solo clic

Autore: Codex
Tipo: Funzionalità
Stato: Attuale nel principio; pianificazione sostituita dalla voce 010

### Richiesta e scelte

L'utente ha chiesto che il clic diretto sul nemico avviasse il movimento necessario e poi l'attacco, entro il budget disponibile.

### Modifiche

- Aggiunti bersaglio e attacco in attesa, controllati durante il movimento.
- Arrivo in portata seguito da attacco singolo; budget insufficiente seguito da arresto senza danno.
- Un altro comando o il cambio turno annulla l'attacco in attesa.
- Capsule dei manichini abilitate a bloccare la traccia Visibility; riconoscimento diretto dell'attore colpito dal cursore.

### Verifiche

- Alla portata di allora, 2 metri: da 7 metri Ezio arrivava a circa 192,54 cm, infliggeva 40 danni e conservava circa 0,93 metri.
- Nephilim con bersaglio troppo distante percorreva 600 cm, si fermava a 250 cm e non consumava l'attacco.
- Unità ferme al termine, Blueprint compilati e salvati.

## 005 — 2026-11-15 — Anteprima del percorso, costo e residuo

Autore: Codex
Tipo: Funzionalità
Stato: Attuale; costo dell'attacco aggiornato dalla voce 010

### Richiesta e scelte

Rendere prevedibile il comando prima del clic, mostrando percorso e possibilità di raggiungere e attaccare un nemico.

### Modifiche

- Percorso calcolato sul NavMesh e disegnato tramite HUD Canvas, con aggiornamento circa 10 volte al secondo.
- Tratto verde entro budget, rosso oltre budget e indicatore del punto di arresto.
- Riquadro con costo e residuo stimati, `RAGGIUNGI E ATTACCA`, `MOVIMENTO INSUFFICIENTE` o `ATTACCO GIA USATO`.
- Anteprima nascosta sull'HUD, nei turni delle guardie e a scontro concluso.
- Corretto il formato dei decimali usando una conversione esplicita da intero a double prima della divisione.
- Eliminato il precedente taglio in linea retta della destinazione: il limite viene applicato alla distanza effettivamente percorsa.
- Nella prima implementazione il costo dell'attacco era il percorso al centro del nemico meno la portata; questo criterio è stato sostituito dal percorso a un punto adiacente libero nella voce 010.

### Verifiche

- PIE e ispezione visiva dei tratti verde/rosso e delle indicazioni del costo.
- Alla portata di allora: stima di 5,05 metri, mostrata come 5,1, e attacco con circa 0,93 metri residui.
- Bersaglio oltre budget: arresto senza attacco. Controllati anche terreno, attacco già usato e occultamento dell'anteprima.
- Controller e HUD compilati e salvati; log runtime controllati.

## 006 — 2026-11-15 — Barra di arresto sul nemico e chiarimento dell'indicazione

Autore: Codex
Tipo: Funzionalità / Correzione
Stato: Parzialmente sostituito da 007

### Richiesta e scelte

L'utente non vedeva il limite rosso mirando un nemico. La prima risposta è stata rendere esplicito il punto di arresto anche quando il nemico era raggiungibile; la successiva precisazione dell'utente ha chiarito che la distanza osservata dipendeva dalla portata di 2 metri.

### Modifiche

- Aggiunta `DrawEnemyLimit`, una barra trasversale sul percorso con etichetta di portata o limite del movimento.
- In questa fase la barra compariva anche sui bersagli raggiungibili.
- Aggiornata la legenda ed eliminata l'etichetta duplicata sullo stesso punto.

### Verifiche

- Ispezione visiva in PIE sia del bersaglio raggiungibile sia di quello oltre budget.
- HUD compilato e salvato. La barra sui bersagli raggiungibili è stata rimossa nella voce seguente su richiesta dell'utente.

## 007 — 2026-11-15 — Corpo a corpo nel quadretto adiacente

Autore: Codex
Tipo: Modifica delle regole / Correzione
Stato: Attuale

### Richiesta e scelte

L'utente ha scelto un attacco da mischia nel quadretto adiacente e ha chiarito che la barra rossa non serviva quando era possibile colpire.

### Modifiche

- Portata portata a 1 metro fra i centri, con tolleranza di 0,5 cm, per alleati e guardie.
- Aggiornati attacco, avvicinamento, IA, anteprima e testi dell'HUD.
- Barra rossa sul nemico solo quando il movimento è insufficiente.
- Conservato il movimento libero: nessun aggancio a una griglia è stato introdotto.

### Verifiche

- PIE: nessun danno a 150 cm; attacco valido a 95 cm.
- Un clic da 7 metri ha portato Ezio a 100 cm dopo 600 cm di movimento, seguito dall'attacco.
- Anteprima di Nephilim raggiungibile senza barra rossa; guardie automatiche ferme dopo il colpo.
- Controller e HUD compilati e salvati.

## 008 — 2026-11-15 — Arena con muro centrale e passaggi laterali

Autore: Codex
Tipo: Funzionalità / Level design
Stato: Attuale

### Richiesta e scelte

Mettere alla prova il posizionamento e il conteggio delle deviazioni prima di introdurre abilità o coperture.

### Modifiche

- Aggiunti sette elementi nella cartella Outliner `CombatPrototype/Arena`: muro centrale, quattro muri perimetrali e due blocchi laterali.
- Muro centrale 1 × 7 metri, alto 1,8 metri; interno circa 21 × 16 metri; passaggi a nord e sud larghi circa 4,6 metri.
- Riutilizzati cubi e materiali del progetto. Ostacoli con collisione e navigazione dinamica, senza bonus di copertura.
- Mappa salvata e vista dell'editor centrata sull'arena.

### Verifiche

- Anteprima di Ezio con cinque punti attorno al lato sud; Nephilim attorno al lato nord.
- Percorsi iniziali per attaccare di circa 7,8 metri: insufficienza del primo budget di 6 metri mostrata correttamente.
- Movimento campionato: circa 599,73 cm lungo la deviazione, residuo zero, arresto fuori portata senza danno.
- Partita completa fino alla vittoria con HP `[25,25,0,0]`; IA e turni funzionanti fra gli ostacoli.
- Nessun errore runtime pertinente nei log delle prove.

## 009 — 2026-11-15 — Primo tentativo di aggiramento fra unità e protezione dagli stalli

Autore: Codex
Tipo: Correzione
Stato: RVO sostituito da 010; protezione dagli stalli mantenuta

### Richiesta e scelte

L'utente ha segnalato Guardia 2 bloccata da Guardia 1. Il primo tentativo ha usato l'evitamento locale RVO, oltre alla collisione già presente.

### Modifiche

- Abilitato temporaneamente RVO sul movimento delle unità.
- Aggiunti monitoraggio dell'ordine e avanzamento: dopo 0,8 secondi senza almeno 2 cm di progresso, arresto di navigazione, input e velocità.
- Guardia bloccata: fine turno; unità del giocatore bloccata: controllo mantenuto e possibilità di scegliere un'altra destinazione.
- Prevista l'esclusione degli sconfitti dall'evitamento.

### Verifiche

- Guardia 2 aggirava Guardia 1 con circa 193 cm di deviazione laterale; il bloccante rimaneva fermo.
- Stallo forzato nella sessione di test: turno restituito a Ezio entro 1,25 secondi, velocità e animazione azzerate.
- Scontro completo fino alla vittoria.
- L'utente ha poi rilevato deviazioni e giri innaturali vicino all'attacco: questo ha motivato la sostituzione della soluzione nella voce 010.

## 010 — 2026-11-15 — Unità come ostacoli nel calcolo del percorso

Autore: Codex
Tipo: Correzione / Navigazione
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto di considerare i personaggi già nel calcolo del percorso, come i muri, per eliminare le correzioni locali innaturali e i giri attorno al bersaglio.

### Modifiche

- RVO disattivato.
- Capsule delle unità ferme registrate nel NavMesh come ostacoli dinamici `NavArea_Null`.
- Unità attiva esclusa dal proprio ostacolo. Al cambio turno attesa minima di 0,15 secondi e completamento dell'aggiornamento della navigazione prima di accettare ordini o avviare l'IA.
- `FindAttackPlan` valuta 16 punti a 98 cm dal bersaglio, a passi di 22,5°, scarta quelli occupati o non raggiungibili e sceglie il percorso più corto fra i candidati validi.
- Anteprima, clic del giocatore e IA usano la stessa pianificazione verso un punto adiacente libero, mantenuto per l'ordine.
- Rifinito l'avvicinamento finale con il movimento del template per compensare la tolleranza di arrivo della navigazione.
- Nessun attacco avviato se manca un punto adiacente libero. Sconfitti rimossi dal NavMesh; protezione dagli stalli mantenuta.

### Verifiche

- Con un alleato in mezzo, anteprima con quattro punti già deviati attorno all'ostacolo.
- Movimento a oltre 84 cm dal centro del bloccante, che resta fermo; attacco a circa 99,5 cm dal nemico e un solo danno.
- Guardia 2 con Guardia 1 sul percorso: distanza minima oltre 85 cm, attacco a circa 99,8 cm, velocità finale zero e turno restituito a Ezio.
- Bersaglio chiuso fra muri e due unità: nessun piano valido.
- Partita completa fino alla vittoria con HP `[25,25,0,0]` e navigazione disabilitata sui caduti.
- Controller e unità compilati e salvati; impostazioni delle capsule verificate dopo compilazione; log runtime controllati.

## 011 — 2026-11-15 — Feedback dell'attacco, barre HP e corpi a terra

Autore: Codex
Tipo: Funzionalità / Feedback visivo
Stato: Attuale

### Richiesta e scelte

Rendere leggibile l'attacco base con orientamento, animazione, reazione, danno visibile, HP e sconfitta animata, preservando movimento e turni.

### Modifiche

- Attaccante orientato verso il bersaglio; attacco disarmato e reazione al colpo.
- Danno applicato dopo 0,22 secondi tramite `ResolveAttack`, insieme al feedback della vittima.
- Blocco dei comandi di movimento, attacco e fine turno per 1,35 secondi; indicazione nell'HUD. Dopo il feedback torna disponibile il movimento residuo.
- Numero del danno flottante, barre HP e valori numerici vicini alle unità, con colori per squadra e spaziatura laterale per leggibilità.
- Elementi dell'interfaccia principale disegnati sopra le indicazioni nel mondo.
- Animazione di sconfitta conservata sull'ultimo fotogramma. Corpi visibili, movimento disabilitato, collisione e navigazione rimosse.
- Create copie locali `AN_CombatAttack`, `AN_CombatHit`, `AN_CombatDeath` in `/Game/CombatPrototype/Animations/`, con root motion disattivato e radice bloccata per evitare spostamenti durante il colpo.
- Unità vive ripristinate a `ABP_Unarmed` dopo l'animazione. Sorgenti del template conservate.

### Verifiche

- Prima dell'impatto HP invariati e Fine turno bloccato; dopo l'impatto HP da 100 a 60 e danno `-40` visibile.
- Attaccante e vittima nelle stesse coordinate prima e dopo il colpo; ritorno di entrambi all'Animation Blueprint.
- Ispezione visiva di animazione, barre, danno e caduta.
- Corpo a 0 HP visibile, senza collisione e navigazione, animazione ferma a 1,1 secondi; passaggio del giocatore attraverso la sua posizione verificato.
- Scontro completo: vittoria con HP `[25,25,0,0]`.
- Partita senza attacchi del giocatore: sconfitta con HP `[0,0,100,100]`, entrambi i corpi visibili e attraversabili.
- Unit, controller e HUD compilati senza errori né avvisi e salvati; nessun errore runtime pertinente nei log delle prove.

## 012 — 2026-11-15 — Changelog e costituzione condivisa per Codex e Claude Code

Autore: Codex
Tipo: Documentazione / Istruzioni condivise
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto uno storico completo delle scelte e dei passaggi, istruzioni comuni per lavorare anche con Claude Code e aggiornamenti del changelog con attribuzione dell'agente.

### Modifiche

- Creato questo `CHANGELOG.md`, con ricostruzione trasparente delle fasi precedenti e dei tentativi sostituiti.
- Creata `CONSTITUTION.md` come unica fonte delle regole condivise e delle scelte fondamentali.
- Creati `AGENTS.md` e `CLAUDE.md` come ingressi per i due agenti.
- Reso obbligatorio aggiornare il changelog per ogni intervento con modifiche persistenti, anche documentali, usando `Autore: Codex` oppure `Autore: Claude Code`.
- Definiti formato delle voci, obbligo di verifiche oneste, conservazione dello storico e aggiornamento della guida corrente.
- Riorganizzato `CombatPrototype.md` come guida dello stato attuale; lo storico delle versioni precedenti è raccolto nel changelog.

### Verifiche

- Letti i documenti preesistenti e verificata l'assenza di istruzioni di progetto concorrenti nella cartella.
- Ispezionati in sola lettura i Blueprint correnti con Unreal MCP e l'inventario degli asset del prototipo.
- Verificate le configurazioni globali: avvio e GameMode restano quelli TopDown, con override nella mappa del prototipo.
- Controllati collegamenti locali, ID, attribuzioni e coerenza dei documenti.
- Nessuna modifica agli asset Unreal in questo intervento; nessuna nuova prova PIE richiesta o dichiarata per la sola documentazione.
- Il caricamento delle istruzioni in una nuova sessione di Claude Code non è stato provato da questa sessione Codex.

## 013 — 2026-11-15 — Inizializzazione Git e Git LFS

Autore: Codex
Tipo: Configurazione / Versionamento
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto di trasformare la cartella esistente in una repository Git e ha indicato `https://github.com/PregioSky/RalyaLandsGame.git` come repository remota. Il progetto resta nella stessa cartella.

### Modifiche

- Inizializzata la repository locale sul branch `main`.
- Aggiunto `.gitignore` per cache, cartelle generate da Unreal, file locali degli IDE e configurazioni locali degli agenti; asset, configurazione del progetto e istruzioni condivise restano versionati.
- Aggiunto `.gitattributes`: file `.uasset` e `.umap` gestiti con Git LFS, file di testo normalizzati automaticamente.
- Installati i filtri e gli hook LFS solo per questa repository.
- Impostata l'identità Git locale come `PregioSky`, con l'email fornita dall'utente, senza modificare l'identità globale.
- Configurato `origin` verso la repository indicata, per il primo commit e la pubblicazione su GitHub.
- Assegnata la proprietà della cartella `.git` all'account Windows dell'utente, dopo la creazione iniziale nell'ambiente isolato.
- Spostato il token locale di Android File Server da `Config/DefaultEngine.ini` a `Saved/Config/WindowsEditor/Engine.ini`, escluso da Git, conservando il valore sul computer senza pubblicarlo.
- Aggiornata la guida con le informazioni di versionamento.

### Verifiche

- Git e Git LFS disponibili; repository remota raggiungibile e inizialmente vuota.
- Controlli del contenuto da versionare, delle esclusioni e dei filtri LFS prima del primo commit.
- Verificata la conservazione del token nel file locale e la sua assenza dalla configurazione versionabile.
- L'esito del commit e del push viene verificato con Git al completamento dell'intervento.
- Nessuna modifica al gameplay; nessuna nuova prova PIE necessaria per questa configurazione.

## 014 — 2026-11-15 — Movimento 9 m e mischia a 1,5 m fra i bordi, in stile Baldur's Gate 3

Autore: Claude Code
Tipo: Modifica delle regole
Stato: Budget di 9 m attuale; misura della portata fra i bordi sostituita da 015

### Richiesta e scelte

L'utente ha chiesto valori ispirati a D&D. Claude Code aveva proposto una griglia da 1,5 m con aggancio alle celle e diagonali 5-10-5, e aveva iniziato a scriverla nel controller. Dopo il confronto con Baldur's Gate 3, l'utente ha preferito mantenere il movimento libero e naturale, anche di pochi passi. Il lavoro sulla griglia è stato scartato prima di qualsiasi salvataggio, ricaricando `BP_CombatController` dal disco; non ne resta traccia negli asset.

Scelte dell'utente: 9 m di movimento per turno, con velocità per razza rimandata (Ezio sarà halfling); mischia a 1,5 m misurata fra i bordi delle capsule; arena invariata.

### Modifiche

- `BP_CombatController`: aggiunte le funzioni pure `UnitRadius`, `MeleeCenterRange` (150 cm + raggi delle due capsule) e `InMelee` (distanza fra i centri ≤ `MeleeCenterRange` + 0,5 cm). Sostituiti con `InMelee` i cinque controlli a 100,5 cm in `FindAttackPlan`, `PlanAITurn`, `TryAttack`, `UpdateAI` e `UpdatePendingAttack`.
- `FindAttackPlan`: 24 candidati a passi di 15° (prima 16 a 22,5°), a 2 cm all'interno della portata (prima 98 cm). Con il raggio attuale di 42 cm il cerchio è a circa 232 cm fra i centri; i punti candidati sono più distanti fra loro, da qui l'aumento del loro numero.
- `StartTurn`: budget da 6,0 a 9,0 m.
- Testi di stato e HUD (`BP_CombatHUD`): `/ 9 m`, `Attacco: disponibile (portata 1,5 m)`, `IN PORTATA (1,5 m)`; messaggi sul "quadretto/casella adiacente" sostituiti con la portata di 1,5 m.
- `CONSTITUTION.md`: aggiornate le regole (9 m, 1,5 m fra i bordi) e registrato Baldur's Gate 3 come riferimento di stile: movimento libero, nessuna griglia. `CombatPrototype.md` aggiornata di conseguenza.

### Verifiche

- Lettura completa di controller, HUD e unità con il DSL Blueprint prima delle modifiche; dopo le modifiche, riletti `FindAttackPlan` e il conteggio delle chiamate a `InMelee` (5), con assenza residua di 100,5 / 98 / 22,5 / 6,0.
- Ripristino della griglia scartata verificato: revisione DSL identica a quella iniziale (`5e2bc26cf4`), grafi e variabili originali, nessun pacchetto modificato.
- Controller e HUD compilati con avvisi come errori, senza messaggi, e salvati. Durante le scritture DSL intermedie il log ha mostrato errori transitori `The current value (280.0) of the ' B ' pin is invalid` (sottrazione intera dell'area HUD in `ClickCommand`/`UpdatePreview`); la compilazione finale non li ripresenta.
- PIE, con cursore e clic simulati tramite `IA_SetDestination_Click`:
  - anteprima su Guardia 1 `Percorso ~6.5 m | Residuo ~2.5 m | RAGGIUNGI E ATTACCA`, ispezionata visivamente insieme all'HUD (`9.0 / 9 m`, `portata 1,5 m`);
  - clic: attacco a 233,5 cm fra i centri, cioè 149,5 cm fra i bordi; danno 40 dopo l'impatto; residuo effettivo 2,33 m contro i ~2,5 stimati; nessuno spostamento delle altre unità;
  - limite di portata: con Nephilim spostato via script a 236 cm fra i centri (152 fra i bordi) `InMelee` falso, attacco rifiutato con messaggio; a 234 cm attacco riuscito; secondo attacco nello stesso turno respinto;
  - clic sul terreno oltre budget: anteprima `~13.5 m | OLTRE IL BUDGET`, verde fino a 9 m e rosso oltre, verificata visivamente; percorsi 899,8 cm, residuo 0, velocità finale 0;
  - scontro completo con clic sui nemici: vittoria con HP `[75,50,0,0]`; comandi successivi senza effetto;
  - nuova partita senza attacchi del giocatore: le guardie aggirano il muro (circa 665 cm) e colpiscono a ~149 cm fra i bordi già al primo turno; sconfitta con HP `[0,0,100,100]`; nessun movimento delle guardie fuori turno; corpi visibili e senza collisione.
- Log controllati: nessun `Accessed None`, accesso fuori indice o errore Blueprint runtime durante le prove; presenti solo avvisi preesistenti di `LogAnimation` (animazione additiva `AN_CombatHit` su AnimSingleNodeInstance) e deprecazioni dei miei script Python.
- Non riverificati in questa voce: attraversabilità dei corpi da parte di un'unità in movimento e ordine su un punto completamente circondato. La logica dei corpi e degli ostacoli non è stata modificata.
- PIE fermato al termine.


## 015 — 2026-11-15 — Mischia a 1,5 m fra i centri

Autore: Claude Code
Tipo: Correzione delle regole
Stato: Attuale; sostituisce la misura fra i bordi della voce 014

### Richiesta e scelte

Provando la voce 014, l'utente ha osservato che attaccante e bersaglio apparivano troppo distanti per una mischia. Misurare 1,5 m fra i bordi delle capsule portava i centri a circa 2,33 m, una portata da arma lunga. È stata adottata la definizione di D&D dei quadretti adiacenti: 1,5 m fra i centri. La misura fra i bordi era stata raccomandata da Claude Code: si trattava di una raccomandazione errata, qui corretta.

### Modifiche

- `BP_CombatController`: `MeleeCenterRange` restituisce 150 cm fissi; `InMelee` resta con tolleranza di 0,5 cm. Eliminata la funzione `UnitRadius`, non più usata. `FindAttackPlan` prova quindi i suoi 24 punti a 148 cm dal bersaglio.
- Testi HUD invariati (`portata 1,5 m`). Aggiornati `CONSTITUTION.md` e `CombatPrototype.md`.

### Verifiche

- Riletto `MeleeCenterRange`; verificata l'assenza di riferimenti residui e del grafo `UnitRadius`. Controller compilato con avvisi come errori, senza messaggi, e salvato.
- PIE, con cursore e clic simulati: anteprima su Guardia 1 `Percorso ~7.3 m | Residuo ~1.7 m | RAGGIUNGI E ATTACCA`; attacco a 148,1 cm fra i centri, danno 40, residuo effettivo 1,49 m. Ispezione visiva della cattura durante il colpo: le unità appaiono vicine, in mischia.
- Limite: Nephilim spostato via script a 151 cm dalla Guardia 2, attacco rifiutato; a 150 cm attacco riuscito.
- Nuova partita senza attacchi del giocatore: guardie in movimento per circa 750 cm attorno al muro, attacchi a 148,1 cm, sconfitta con HP `[0,0,100,100]`, nessun movimento fuori turno, corpi visibili e senza collisione; nessun errore runtime pertinente nel log.
- Osservato, non corretto: durante il feedback dell'attacco l'HUD continua a mostrare l'ultima anteprima, perché `UpdatePreview` non la azzera quando `FeedbackTime > 0` e `DrawPathPreview` la nasconde solo quando il testo è vuoto. Il comportamento è preesistente e contraddice la guida, che dichiara l'anteprima nascosta durante il feedback.
- PIE fermato al termine.

## 016 — 2026-11-15 — Anteprima nascosta durante il feedback dell'attacco

Autore: Claude Code
Tipo: Correzione
Stato: Attuale

### Richiesta e scelte

Correzione del difetto osservato nella voce 015, approvata dall'utente: durante l'animazione d'attacco l'HUD continuava a disegnare l'ultima anteprima calcolata, contrariamente alla guida.

### Modifiche

- `BP_CombatController` / `UpdatePreview`: `PreviewValid`, `PreviewEnemy`, `PreviewCanAttack` e `PreviewText` vengono azzerati a ogni aggiornamento, anche quando `FeedbackTime > 0`. In precedenza l'azzeramento avveniva solo fuori dal feedback.
- `BP_CombatHUD`: `DrawPathPreview` e `DrawEnemyLimit` non disegnano nulla mentre `FeedbackTime > 0`, così l'anteprima scompare subito senza attendere l'aggiornamento successivo, che arriva entro circa 0,1 s.

### Verifiche

- Riletto l'inizio di `UpdatePreview` dopo la modifica. Controller e HUD compilati con avvisi come errori, senza messaggi, e salvati.
- PIE: clic di attacco su Guardia 1, poi cursore spostato sul terreno. Durante il feedback il testo di anteprima del controller risulta vuoto da 0,1 s dopo l'inizio, e la cattura a 0,5 s non mostra né il percorso né il riquadro di anteprima. Al termine del feedback l'anteprima ricompare (`Percorso ~3.5 m | Residuo ~0.0 m | OLTRE IL BUDGET`). Nessun errore runtime nel log. PIE fermato.

## 017 — 2026-11-15 — Schede D&D 5e, tiro per colpire, Attacco extra e Attacco furtivo

Autore: Claude Code
Tipo: Funzionalità / Modifica delle regole
Stato: Attuale; sostituisce i 100 HP e i danni fissi 40/25 (002, 011)

### Richiesta e scelte

L'utente ha chiesto schede personaggio e tiro per colpire. Scelte dell'utente: scala D&D 5e reale, Ezio halfling ladro, Nephilim guerriero, livello 5, tiri mostrati come in Baldur's Gate 3.

Scelte di Claude Code, modificabili nella tabella:
- Ezio: stocco +7, 1d8+4, CA 16 (cuoio borchiato e DES +4), HP 38.
- Nephilim: spada lunga e scudo +7, 1d8+6 con stile Duellare, CA 18 (cotta di maglia e scudo), HP 49. La razza non è stata indicata: "Da definire".
- Guardie: valori ispirati al Veterano (HP 58, CA 17, due attacchi +5, 1d8+3), scelti perché due guardie base sarebbero troppo deboli contro un gruppo di livello 5.

Al livello 5 l'Attacco extra del guerriero e l'Attacco furtivo del ladro (3d6) sono stati inclusi come elementi centrali delle classi. Velocità per razza, vantaggio, reazioni, azioni bonus e iniziativa sono rimasti esclusi; il movimento resta 9 m per tutti, come chiesto in precedenza.

### Modifiche

- Nuovi `Data/S_CombatSheet` (classe, razza, HP massimi, CA, bonus per colpire, arma, dadi e bonus di danno, attacchi per azione, dadi furtivi, velocità) e `Data/DT_CombatSheets` (righe `Ezio`, `Nephilim`, `Guardia`).
- `BP_CombatController`:
  - `LoadSheets`, chiamata in `ReceiveBeginPlay` al posto di `HP = [100,100,100,100]`, compila gli array `MaxHP`, `ArmorClass`, `AttackBonus`, `DamageCount`, `DamageSides`, `DamageBonus`, `AttacksPerAction`, `SneakDice`, `SpeedMeters`, `ClassNames`, `Weapons`;
  - `StartTurn` imposta movimento, `AttacksLeft` e `SneakUsed` dalla scheda;
  - `RollAttack` tira d20 e danni (critico con dadi raddoppiati, 1 naturale sempre mancato, furtivo una volta per turno con l'altro alleato vivo entro 1,5 m dal bersaglio) e compone `RollText`;
  - `TryAttack` decrementa `AttacksLeft`; `AttackUsed` diventa vero quando non restano attacchi;
  - `ResolveAttack` riceve colpito, danno e critico: applica il danno con minimo 0, oppure mostra `MANCATO` senza reazione;
  - `UpdateAI` ripianifica se il bersaglio cade e restano attacchi, e il limite di sicurezza del turno sale da 5 a 8 s;
  - `HasAllyNear` e `AttackOdds` aggiungono all'anteprima sul nemico `Colpire N% | XdY+Z` ed eventualmente `+3d6 furtivo`;
  - variabile `ForcedD20`, modificabile sull'istanza, per forzare il d20 nelle prove; vale 0 nell'uso normale.
- `BP_CombatUnit`: variabile `FloatText` ed evento `ShowFloat`, usati per `-N`, `CRITICO -N` e `MANCATO`.
- `BP_CombatHUD`: barre e testi HP sugli HP massimi; pannello con classe, CA, `Attacchi: X / Y | arma` e movimento della scheda; nuova funzione `DrawRollLog` per il riquadro del tiro, visibile 5 s.
- `CONSTITUTION.md` e `CombatPrototype.md` aggiornati.

### Verifiche

- Struttura e righe della tabella rilette dopo la scrittura. Unit, controller e HUD compilati con avvisi come errori, senza messaggi. Tutti e cinque gli asset salvati; nessun pacchetto in sospeso.
- PIE:
  - valori caricati: HP `[38,49,58,58]`, CA `[16,18,17,17]`, attacchi `[1,2,2,2]`, furtivo `[3,0,0,0]`, 9 m; HUD ispezionato visivamente;
  - anteprima su Guardia 1: `RAGGIUNGI E ATTACCA | Colpire 55% | 1d8+4`, coerente con +7 contro CA 17;
  - d20 forzato a 20, Ezio con clic reale: `d20 20 + 7 = 27 contro CA 17 - CRITICO! | Danno: dadi 9 + 4 = 13`, HP guardia 58 → 45, testo `CRITICO -13`, nessun furtivo con Nephilim lontano; cattura ispezionata;
  - Nephilim, posizionato via script accanto alla guardia: d20 10 (totale 17 = CA 17) colpito per 12; d20 9 mancato con `MANCATO` e HP invariati; terzo attacco rifiutato, `Attacchi: esauriti`;
  - turno delle guardie con tiri casuali: due tiri per guardia, contro CA 18 di Nephilim;
  - Ezio accanto alla guardia con Nephilim vicino: anteprima `+3d6 furtivo`; d20 15 colpito, `dadi 5 + 4 + furtivo 3d6: 12 = 21`; dopo l'uso il furtivo non compare più nell'anteprima; cattura ispezionata;
  - nuova partita completa con tiri casuali e clic reali: vittoria al round 5 con HP `[0,29,0,0]`. Ezio è caduto e la Guardia 1 ha poi attaccato Nephilim. I corpi sono senza collisione.
- Log: nessun errore runtime, `Accessed None`, accesso fuori indice o `Scheda mancante`. Presenti solo gli errori transitori `280.0` delle compilazioni intermedie già annotati nella voce 014.
- Non verificati: 1 naturale con un totale che supererebbe comunque la CA (impossibile con i valori attuali; logica controllata solo rileggendo il grafo); critico con furtivo; ripianificazione della guardia dopo la morte del bersaglio con attacchi rimasti, non osservata con certezza nei registri. Il primo script della partita completa ha superato il limite di tempo dello strumento, ma la partita è proseguita in PIE ed è stata completata con un secondo script.
- PIE fermato al termine.

## 018 — 2026-11-15 — Iniziativa e attacchi di opportunità

Autore: Claude Code
Tipo: Funzionalità / Modifica delle regole
Stato: Attuale; sostituisce l'ordine fisso Ezio → Nephilim → Guardia 1 → Guardia 2 (voci precedenti)

### Richiesta e scelte

L'utente ha scelto come passo successivo "iniziativa e attacco di opportunità". Scelte di Claude Code, coerenti con D&D 5e e Baldur's Gate 3:

- Iniziativa d20 + bonus della scheda, tirata una volta a inizio scontro. Bonus da DES: Ezio +4, Nephilim +0, guardie +1. Parità risolte dal bonus più alto, poi a favore del giocatore, poi dall'indice dell'unità.
- Una reazione per round, ricaricata all'inizio del turno della singola unità. L'attacco di opportunità è un solo attacco con l'arma, anche per chi ha Attacco extra.
- Provoca solo il movimento volontario dell'unità attiva fuori da 1,5 m fra i centri, la stessa portata della mischia. Disimpegno e Azione scaltra non sono ancora implementati.
- Il movimento viene interrotto per il feedback e poi riprende verso la stessa destinazione, come in Baldur's Gate 3. Se l'unità cade, il turno passa.
- L'Attacco furtivo resta "una volta per turno" e quindi può applicarsi anche a un attacco di opportunità di Ezio nel turno altrui.

### Modifiche

- `Data/S_CombatSheet`: campo `InitiativeBonus`; `Data/DT_CombatSheets`: Ezio 4, Nephilim 0, Guardia 1.
- `BP_CombatController`:
  - nuove variabili `InitBonus`, `InitRoll`, `TurnOrder`, `TurnPos`, `ReactionAvailable`, `ReachPrev`, `ResumeMotion`;
  - `LoadSheets` legge `InitiativeBonus`; `ReceiveBeginPlay` chiama `RollInitiative` al posto di `Active = 0`;
  - `RollInitiative` e la funzione pura `InitKey`: tiri, ordinamento di `TurnOrder` e riepilogo nel riquadro del tiro per 6 s;
  - `EndTurn` avanza in `TurnOrder`, salta le unità a 0 HP e incrementa `Round` al ritorno alla posizione 0;
  - `StartTurn` ricarica la reazione dell'unità attiva e inizializza `ReachPrev`;
  - `CheckOpportunity`, nel tick dopo `UpdateBudget`, rileva l'uscita dalla portata durante un ordine di movimento; `OpportunityAttack` ferma il movimento, consuma la reazione e tira l'attacco;
  - nel tick, al termine del feedback, `ResumeMotion` riprende `MoveTo(MotionGoal)` oppure chiude il turno se l'unità è caduta;
  - `RollAttack(Attacker, Target)` e `HasAllyNear(Attacker, Target)` ricevono l'attaccante esplicito; `ResolveAttack` riceve `Attacker` come sorgente della reazione animata; `TryAttack` e `AttackOdds` adeguati;
  - `ProvokesOpportunity` (pura) antepone `ATTACCO DI OPPORTUNITA! | ` all'anteprima se un vertice del percorso esce dalla portata di un nemico adiacente con reazione.
- `BP_CombatHUD`: titolo con il round; elenco delle unità in ordine di iniziativa con `>` sull'attiva, `[Init N]`, HP, CA e `Reazione` / `Reazione usata`.
- `CONSTITUTION.md` (regola dell'ordine dei turni) e `CombatPrototype.md` aggiornati.

### Verifiche

- Grafi del controller e dell'HUD riletti dopo la scrittura; controller e HUD compilati con avvisi come errori, stato `BS_UP_TO_DATE`. Salvati controller, HUD, struttura e tabella. `BP_CombatUnit` e la mappa non sono stati modificati in questo intervento.
- Prima delle compilazioni risultava ancora attivo un PIE avviato in precedenza: le ricompilazioni hanno prodotto nel log errori `Accessed None` / `pending kill` dell'istanza vecchia. PIE è stato fermato e nelle sessioni di prova successive non compaiono errori runtime.
- PIE, iniziativa: sei avvii con ordini diversi; ordinamento corretto, parità 6–6 e 2–2 vinte dalle guardie per bonus +1, parità 14–14 fra guardie in ordine di indice. Avvio con Guardia 1 prima: sequenza `[Guardia 1, Nephilim, Ezio, Guardia 2]` per 5 round, round incrementato al ritorno in testa, Ezio sconfitto saltato.
- PIE, attacchi di opportunità (unità posizionate via script, d20 forzato con `ForcedD20`, clic reali):
  - Ezio si allontana dalla Guardia 1: AdO colpito per 4, reazione consumata, movimento ripreso fino a 49 cm dalla destinazione;
  - Ezio adiacente a entrambe le guardie, Guardia 1 senza reazione: anteprima con `ATTACCO DI OPPORTUNITA!`, un solo AdO dalla Guardia 2 (1 naturale, mancato), movimento ripreso; catture dell'anteprima e del colpo ispezionate;
  - clic su Guardia 2 con Guardia 1 adiacente: anteprima con avviso e probabilità; AdO della Guardia 1 durante l'avvicinamento, poi l'attacco in attesa riparte e Ezio colpisce da 149,7 cm (con furtivo, Nephilim era vicino al bersaglio);
  - guardia che lascia Nephilim: AdO di Nephilim colpito per 11; la guardia, oltre il muro, ha poi esaurito il budget senza attaccare. La causa (percorso più lungo di 9 m) è dedotta dalla posizione e dal budget, non registrata direttamente;
  - Guardia 2 portata a 3 HP con una chiamata di prova a `ResolveAttack`: AdO di Nephilim, guardia a 0 HP senza collisione, turno chiuso al termine del feedback, round 2 con Ezio;
  - guardia che lascia Ezio (AdO mancato): ripresa del movimento, arrivo a 148,4 cm da Nephilim e attacchi; la reazione di Nephilim risulta ricaricata all'inizio del suo turno.
- Non verificati: due nemici lasciati nello stesso tick (gestiti in sequenza, logica solo riletta); AdO durante un tratto fra due vertici del percorso senza che un vertice esca dalla portata (l'anteprima non lo segnala, l'esecuzione sì); partita completa con tiri casuali dopo questa modifica.
- PIE fermato al termine.

## 019 — 2026-11-15 — Scatto, Disimpegno e anteprima degli attacchi di opportunità lungo il percorso

Autore: Claude Code
Tipo: Funzionalità / Modifica delle regole
Stato: Attuale; sostituisce il controllo dell'anteprima limitato ai vertici del percorso e ai nemici adiacenti (018)

### Richiesta e scelte

L'utente ha confermato il funzionamento della voce 018 e ha chiesto Scatto e Disimpegno. Scelte di Claude Code, secondo D&D 5e:

- Scatto e Disimpegno usano l'azione del turno, alternativa all'azione Attacco. Sono disponibili solo se non è ancora stato fatto alcun attacco: con Attacco extra, dopo il primo colpo non si può più scattare.
- Scatto aggiunge il movimento della scheda al residuo, anche a movimento parzialmente speso. Disimpegno vale per il resto del turno.
- Comandi: pulsanti dell'HUD sopra Fine turno e tasti Q / E.
- Non inclusi: Azione scaltra di Ezio (azione bonus), uso da parte delle guardie.

Durante le prove è emerso che un percorso lungo passava accanto a una guardia e la provocava senza avviso: l'anteprima della 018 controllava solo i nemici già adiacenti e i vertici del percorso. È stata quindi riscritta.

### Modifiche

- `BP_CombatController`:
  - variabili `TurnSpeed`, `Disengaged`, `ActionName` (categoria Actions), reimpostate in `StartTurn`;
  - `CanUseAction` (pura): turno del giocatore, comandi non bloccati, nessun attacco fatto;
  - `UseDash` e `UseDisengage`: consumano l'azione (`AttackUsed`, `AttacksLeft = 0`), annullano l'eventuale attacco in attesa e aggiornano lo stato; eventi `Key|Q` e `Key|E`;
  - `CheckOpportunity` ignora le uscite dalla portata con `Disengaged`;
  - `ProvokesOpportunity` riscritta: per ogni nemico vivo con reazione campiona il percorso ogni 25 cm entro il budget. Avvisa se, dopo essere entrato entro 1,5 m + 15 cm, il percorso si allontana oltre 1,5 m. Restituisce sempre falso con Disimpegno attivo;
  - testi `ATTACCO GIA USATO` / `Attacco gia usato` sostituiti da `AZIONE GIA USATA` / `Azione gia usata`.
- `BP_CombatHUD`: pulsanti `SCATTO [Q]` e `DISIMPEGNO [E]` con hitbox `Dash` / `Disengage`, grigi e senza hitbox se l'azione non è disponibile; movimento mostrato su `TurnSpeed`; riga `Azione usata: Scatto/Disimpegno`; `ReceiveHitBoxClick` gestisce i nuovi pulsanti.
- `CONSTITUTION.md` (azione del turno) e `CombatPrototype.md` aggiornati.

### Verifiche

- Grafi riletti dopo ogni scrittura; controller e HUD compilati con avvisi come errori, stato `BS_UP_TO_DATE`, salvati. Nessun errore runtime nelle ultime 1.500 righe di log dopo le prove.
- PIE:
  - tasto Q (input simulato): residuo e totale da 9 a 18 m, azione usata, pulsanti grigi. Il successivo E viene rifiutato con messaggio; sul nemico l'anteprima mostra `AZIONE GIA USATA`. Cattura ispezionata;
  - dopo lo Scatto, percorso reale di 15,3 m: arrivo a 44 cm dalla meta con 2,4 m residui. Il percorso passava accanto alla Guardia 1 e ha provocato un attacco di opportunità (mancato), seguito dalla ripresa del movimento;
  - Disimpegno sullo stesso percorso: passaggio a 148 cm dalla Guardia 1 senza attacco, reazioni intatte. Con la Guardia 2 adiacente: allontanamento a 3,47 m senza attacco;
  - anteprima, versione finale: avviso presente sul passaggio accanto alla Guardia 1 (percorso pianificato a 156 cm, eseguito a 148 cm) e con la Guardia 2 adiacente in allontanamento. Avviso assente per il clic su Guardia 1, su Guardia 2 (anche adiacente), per due tratti di terreno vicini e con Disimpegno attivo;
  - al turno seguente (Nephilim) `TurnSpeed` 9, `Disengaged` falso, azione disponibile.
- Il primo tentativo di anteprima, con margine ma senza il controllo di allontanamento, non avvisava: il percorso restava entro la fascia di margine fino al limite del budget. È stato sostituito prima del salvataggio finale.
- Non verificati:
  - clic reale del mouse sui pulsanti HUD: il clic simulato con `LeftMouseButton` non raggiunge le hitbox del Canvas. La gestione è stata provata chiamando `ReceiveHitBoxClick` con `Disengage`, e il tasto Q con input simulato;
  - Scatto rifiutato dopo il primo attacco di Nephilim (logica solo riletta);
  - avvisi superflui dovuti al margine di 15 cm, non misurati sistematicamente.
- Un clic di prova è fallito con "Destinazione occupata" perché il cursore non era valido dopo una cattura; ripetuto, è riuscito. Il messaggio di stato precedente resta visibile dopo un movimento riuscito, comportamento già esistente.
- PIE fermato al termine.

## 020 — 2026-11-15 — Azione, azione bonus, Azione scaltra e Recuperare energie

Autore: Claude Code
Tipo: Funzionalità / Modifica delle regole
Stato: Attuale; integra la 019 (Scatto e Disimpegno ora possono usare anche l'azione bonus)

### Richiesta e scelte

L'utente ha chiesto la logica di azione e azione bonus, rimandando il nascondersi a un passo successivo. Scelte di Claude Code, secondo D&D 5e:

- Risorse separate per azione e azione bonus. Il primo attacco consuma l'azione; gli attacchi di Attacco extra restano disponibili.
- Azione scaltra di Ezio (Ladro 5): Scatto e Disimpegno come azione bonus. Q ed E usano prima l'azione bonus, poi l'azione, quindi due Scatti danno 27 m. Nascondersi, terza opzione dell'Azione scaltra, arriverà con il nascondersi.
- Recuperare energie di Nephilim (Guerriero 5), aggiunta per dare un'azione bonus anche al guerriero: 1d10 + livello, 1 uso per scontro (i riposi non esistono), rifiutata a HP pieni. Tasto R.
- Livello in scheda (guardie 0, creature senza livello) per la cura e per regole future.

### Modifiche

- `Data/S_CombatSheet`: campi `Level`, `CunningAction`, `SecondWindUses`. `DT_CombatSheets`: Ezio 5 / sì / 0, Nephilim 5 / no / 1, Guardia 0 / no / 0.
- `BP_CombatController`:
  - variabili `ActionAvailable`, `BonusAvailable`, `BonusName` e array `Level`, `CunningAction`, `SecondWindLeft`, caricati da `LoadSheets`;
  - `StartTurn` ripristina azione e azione bonus; `TryAttack` consuma l'azione;
  - funzioni pure `CanAct`, `CanUseAction` (ora basata su `ActionAvailable`), `CanUseBonus`, `BonusMovement`, `CanDash`, `CanDisengage`, `CanSecondWind`;
  - `UseDash` / `UseDisengage` riscritte con la scelta azione bonus / azione; nuovo `UseSecondWind` (riquadro del tiro e testo flottante `+N`) ed evento `Key|R`;
  - zona dell'HUD esclusa dai clic di movimento e dall'anteprima: x < 880 invece di 650 (`ClickCommand`, `UpdatePreview`).
- `BP_CombatHUD`: pannello largo 860; pulsanti Scatto e Disimpegno su `CanDash` / `CanDisengage` con suffisso `- bonus`; pulsante `RECUPERARE ENERGIE [R]` (hitbox `SecondWind`) finché resta un uso; righe `Azione:` e `Azione bonus:`; `ReceiveHitBoxClick` esteso.
- `CONSTITUTION.md` e `CombatPrototype.md` aggiornati.

### Verifiche

- Struttura e tabella rilette (esportazione CSV). Controller e HUD riletti e compilati con avvisi come errori, stato `BS_UP_TO_DATE`. Salvati controller, HUD, struttura e tabella. Nessun errore runtime nelle ultime 2.000 righe di log.
- PIE (tasti con input simulato, attacchi con `TryAttack` e d20 forzato, danno di prova con `ResolveAttack`):
  - Ezio: Q → Scatto bonus (18 m, azione disponibile); Q → Scatto azione (27 m); E ed R rifiutati. Catture iniziale e finale ispezionate;
  - Nephilim: R a HP pieni rifiutato. Dopo il danno di prova (49 → 29) un attacco consuma l'azione, poi Q è rifiutato. R cura 1d10 (1) + 5 = +6, l'uso scende a 0, il pulsante scompare e un secondo R è rifiutato. Il secondo attacco di Attacco extra resta disponibile. Cattura ispezionata;
  - Ezio al round 2: E → Disimpegno bonus; attacco riuscito (d20 15, 5 danni); Q rifiutato. Allontanamento dalla guardia a 3,47 m senza attacco di opportunità né avviso nell'anteprima;
  - nuova partita: pulsante `RECUPERARE ENERGIE [R]` attivo nel turno di Nephilim ferito, accanto alle righe `Azione` e `Azione bonus`. Cattura ispezionata.
- Non verificati:
  - clic reale del mouse sui pulsanti HUD (stesso limite della 019);
  - clic sul terreno subito a destra del vecchio pannello (fra 650 e 880 px), ora ignorato.
- Limite noto: con Nephilim il messaggio di Scatto rifiutato cita anche l'azione bonus, sebbene Nephilim non possa usarla per scattare.
- PIE fermato al termine.

## 021 — 2026-11-15 — Nascondersi, vantaggio e rivelazione

Autore: Claude Code
Tipo: Funzionalità / Modifica delle regole
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto il nascondersi "come in D&D", con la possibilità di cambiarlo in seguito. Claude Code ha proposto le opzioni e l'utente ha scelto la versione D&D con linea di vista e vantaggio. Dettagli scelti da Claude Code:

- Nascondersi è un'azione, o un'azione bonus per Ezio (terza opzione dell'Azione scaltra), possibile solo se nessun nemico vivo ha linea di vista.
- Prova d20 + Furtività contro la Percezione passiva più alta fra i nemici vivi. Ezio +10 (DES +4 e Maestria), Nephilim +1 con svantaggio per la cotta di maglia, guardie Percezione passiva 12 (Veterano). Valori nella scheda.
- Effetti: non bersagliabile dalle guardie, nessun attacco di opportunità provocato, vantaggio al prossimo attacco, che attiva anche il furtivo.
- Rivelazione: attaccando, o restando fermo in vista di un nemico. Durante il proprio movimento si resta nascosti, così uscire da dietro la copertura e attaccare dà vantaggio. È un'interpretazione vicina a Baldur's Gate 3 e alla nota del manuale sul DM che può consentire di avvicinarsi senza essere visti; resta modificabile in `RevealCheck`.
- Non inclusi: azione Cercare, oscurità e coperture parziali, guardie che si nascondono.

### Modifiche

- `Data/S_CombatSheet`: campi `StealthBonus`, `StealthDisadvantage`, `PassivePerception`; righe `DT_CombatSheets` aggiornate.
- `BP_CombatController`:
  - array `Hidden`, `StealthBonus`, `StealthDisadv`, `PassivePerception` (categoria Hide); `LoadSheets` e `RollInitiative` li inizializzano;
  - `IsSeenBy` (pura): due `LineTraceSingle` su Visibility dagli occhi del nemico alla testa e al centro del bersaglio, ignorando le unità; `SeenByEnemies` e `CanHide` (pure);
  - `UseHide` (azione bonus se `BonusMovement`, altrimenti azione), con riquadro del tiro, testo flottante `NASCOSTO` / `VISTO` ed evento `Key|N`;
  - `RevealCheck` nel tick dopo `UpdatePendingAttack`: rivela i morti e le unità ferme viste da un nemico (`SCOPERTO`);
  - `RollAttack`: vantaggio per l'attaccante nascosto (due d20, testo `d20 con vantaggio (a, b)`), furtivo con vantaggio o alleato vicino, rivelazione dopo l'attacco (`| rivelato`);
  - `AttackOdds`: probabilità con vantaggio `1 - (1 - p)²` e furtivo anche con vantaggio;
  - `PlanAITurn` esclude i nascosti; messaggio "Nessun bersaglio visibile e raggiungibile";
  - `CheckOpportunity` e `ProvokesOpportunity` ignorano l'unità attiva nascosta.
- `BP_CombatHUD`: pulsante `NASCONDERSI [N]` (con `- bonus`, hitbox `Hide`) nella seconda colonna; righe Azione / Azione bonus spostate più in basso; `(nascosto)` accanto al nome sopra l'unità; `ReceiveHitBoxClick` esteso.
- `CONSTITUTION.md` e `CombatPrototype.md` aggiornati.

### Verifiche

- La prima scrittura del DSL è fallita per una parentesi mancante in `UseHide`; le modifiche di cablaggio erano già applicate. Corretta e riscritta; controller e HUD riletti e compilati con avvisi come errori, stato `BS_UP_TO_DATE`. Salvati controller, HUD, struttura e tabella. Nessun errore runtime nelle ultime 2.500 righe di log.
- PIE (tasti con input simulato, d20 forzato, clic reali):
  - posizioni iniziali: nessuna guardia vede gli alleati dietro il muro;
  - Ezio: N → `Furtivita d20 10 + 10 = 20 contro Percezione passiva 12 - NASCOSTO` come azione bonus; secondo N → "Gia nascosto";
  - anteprima su Guardia 1: `Colpire 80% (vantaggio) | 1d8+4 +3d6 furtivo`; catture con etichetta `(nascosto)` e pulsante grigio ispezionate;
  - clic sulla guardia: Ezio resta nascosto per tutto il percorso attorno al muro, poi `d20 con vantaggio (10, 10) ... COLPITO | ... furtivo 3d6: 12 = 22 | rivelato`. Dopo l'attacco N è rifiutato;
  - Nephilim: `Furtivita d20 con svantaggio 15 + 1 = 16 ... NASCOSTO` come azione. Con entrambi nascosti le guardie chiudono subito il turno senza bersaglio;
  - Ezio esce allo scoperto oltre il muro: resta nascosto in movimento anche quando una guardia lo vede, ed è scoperto all'arresto (1,35 s);
  - turno delle guardie: la Guardia 2 attacca Ezio, visibile; girando attorno al muro vede Nephilim fermo e lo scopre.
- Non verificati:
  - fallimento della prova (logica riletta; con Ezio +10 fallisce solo con 1);
  - attacco di opportunità di un reattore nascosto;
  - critico con vantaggio;
  - clic reale del mouse sul pulsante (stesso limite delle voci 019–020);
  - casi di linea di vista con i blocchi laterali bassi (altezza non misurata).
- PIE fermato al termine.

## 022 — 2026-11-15 — Cono di vista delle guardie

Autore: Claude Code
Tipo: Funzionalità / Modifica delle regole
Stato: Attuale

### Richiesta e scelte

L'utente ha confermato che il Nascondersi della voce 021 funziona, compreso il caso Disimpegno bonus più Nascondersi (verificato senza modifiche: il blocco segnalato dipendeva da azione già usata o da una guardia in vista). Ha poi chiesto di creare il cono di vista. D&D 5e non prevede l'orientamento; il cono è una regola della casa ispirata a Baldur's Gate 3. Valori scelti da Claude Code e modificabili nella scheda:

- angolo totale di 120°, distanza di 18 m, uguali per tutte le unità;
- il cono segue la rotazione dell'attore. Le guardie partono rivolte verso gli alleati (yaw 180); poi mantengono la direzione dell'ultimo movimento, attacco o colpo ricevuto, già gestita dagli eventi esistenti;
- il cono entra in `IsSeenBy`. Così Nascondersi, `CanHide`, `RevealCheck` e l'anteprima lo applicano senza logiche duplicate;
- coni sempre visibili durante lo scontro, rossi quando vedono l'unità alleata attiva.

### Modifiche

- `Data/S_CombatSheet`: campi `VisionAngle` e `VisionRange` (float); `DT_CombatSheets` impostato a 120 / 18 per Ezio, Nephilim e Guardia.
- `BP_CombatController`:
  - array `VisionAngle` e `VisionRange` (categoria Hide), caricati in `LoadSheets`;
  - `IsSeenBy`: oltre alle due tracce richiede distanza XY ≤ `VisionRange` × 100 e prodotto scalare fra la direzione dell'osservatore e quella normalizzata del bersaglio ≥ cos(`VisionAngle`/2);
  - `ReceiveBeginPlay`: le due guardie vengono ruotate a yaw 180 dopo lo spawn.
- `BP_CombatHUD`: nuova funzione `DrawVisionCones`, chiamata per prima in `ReceiveDrawHUD`. Per ogni guardia viva esegue 25 `LineTraceSingle` sul canale Visibility a +60 cm, ignorando le unità, e disegna l'arco tagliato dai muri, i bordi e raggi interni tenui, proiettati a 12 cm da terra.
- `CombatPrototype.md` e `CONSTITUTION.md` aggiornati.

### Verifiche

- Controller e HUD compilati con avvisi come errori, stato `BS_UP_TO_DATE`. Grafi `IsSeenBy`, `LoadSheets` e `DrawVisionCones` riletti. Salvati controller, HUD, struttura e tabella.
- PIE, con chiamate dirette a `IsSeenBy` e spostamento di Nephilim (non attivo):
  - posizioni iniziali: guardie a yaw 180, nessuna vede Ezio dietro il muro;
  - Nephilim 2 m davanti alle guardie: visto da entrambe;
  - dietro le guardie: non visto;
  - Guardia 1, 70° fuori asse: non visto; 50°: visto;
  - Guardia 1 girata verso Ezio: Ezio visto, cono rosso, Nascondersi grigio (`CanHide` falso).
- Un primo tentativo di spostare Ezio, unità attiva, è stato falsato dal controllo del budget e non conta come prova.
- Round completo con turni automatici: le guardie aggirano il muro, attaccano e restano girate verso il bersaglio; il round 2 parte regolarmente. Nessun errore runtime nel log, a parte un nome di toolset errato in un mio script.
- Catture PIE ispezionate:
  - coni tagliati dal muro centrale;
  - colore giallo e rosso;
  - raggi interni attenuati dopo le prime catture, per ridurre la confusione visiva; la cattura del round 2 mostra la versione attenuata. A distanza di 18 m i coni coprono comunque gran parte dell'arena.
- Non verificati:
  - clic reali del giocatore che portano Ezio fuori dal cono per nascondersi;
  - leggibilità con camera e risoluzioni diverse;
  - copertura dei blocchi bassi (il cono passa sopra gli ostacoli sotto 1,6 m, come la linea di vista).
- PIE fermato al termine.

## 023 — 2026-11-15 — Coni di vista attivabili e disattivabili

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto di poter attivare e disattivare i coni della voce 022. Claude Code ha scelto il tasto V e una riga di stato nel pannello, senza un nuovo pulsante, perché lo spazio dei pulsanti è già occupato. I coni sono visibili all'avvio, come nella voce 022. L'interruttore cambia solo il disegno; le regole di vista restano sempre attive.

### Modifiche

- `BP_CombatController`: variabile `HideCones` (bool, falsa di default, categoria Hide) ed evento `Key|V` che la inverte.
- `BP_CombatHUD`:
  - `DrawVisionCones` disegna solo se `HideCones` è falsa;
  - nuova riga gialla `Coni di vista [V]: visibili` / `nascosti` a 640, SizeY − 60, sotto Azione bonus.
- `CombatPrototype.md` aggiornato.

### Verifiche

- Controller e HUD compilati con avvisi come errori, stato `BS_UP_TO_DATE`. Evento `Key|V` e riferimenti a `HideCones` riletti nel DSL. Asset salvati.
- PIE con il tasto V simulato:
  - `HideCones` passa da falso a vero e torna falso;
  - la cattura con i coni nascosti, ispezionata, mostra l'arena senza coni e la riga `Coni di vista [V]: nascosti`;
  - nessun errore runtime Blueprint nel log.
- Nella stessa cattura la riga di stato mostrava `Passaggio occupato: scegli un'altra destinazione.` senza clic eseguiti. La causa non è stata indagata e non sembra legata a questa modifica.
- Non verificati: pressione reale del tasto da tastiera e cattura ispezionata dopo la seconda pressione (verificato solo il valore della variabile).
- PIE fermato al termine.

## 024 — 2026-11-15 — Modello Meshy di Ezio, Animation Blueprint e velocità per unità

Autore: Claude Code
Tipo: Funzionalità / Asset
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto di importare Ezio Tosswick da `SourceArt/Characters/Ezio/` (export Meshy) e di sostituire il suo manichino nel prototipo, riusando movimento al clic, camera e turni. Il combattimento è in `Lvl_CombatPrototype`, quindi Ezio è stato integrato lì.

Scelte:

- Ezio è il pawn predefinito di `BP_CombatGameMode`; le altre unità sono generate dal controller con la stessa classe `BP_CombatUnit`. Per limitare le modifiche a Ezio, Claude Code ha creato la sottoclasse `BP_CombatUnit_Ezio` e cambiato solo il pawn predefinito del GameMode del prototipo, non quello globale.
- Le clip sono in-place: i fianchi si spostano al massimo di 1–2 cm. Le velocità naturali, misurate dal piede in appoggio, sono Walk ≈ 88 cm/s e Run ≈ 290 cm/s, mentre tutte le unità si muovevano a 600 cm/s. All'utente sono state proposte tre opzioni; ha scelto **Ezio a 290 cm/s**, con la Run a 1x e le altre unità invariate.
- Animation Blueprint: BlendSpace 1D sulla velocità effettiva (Idle 0, Walk 88, Run 290). Il primo tentativo era un Blend Poses by int con PlayRate dinamico, ma il pin PlayRate del Sequence Player non si è potuto esporre via script; è stato sostituito dal BlendSpace prima del salvataggio finale.
- Run e Attack: nel prototipo non esiste un'azione "corsa" distinta (Scatto raddoppia il budget, non la velocità), quindi la Run è legata alla velocità di spostamento di Ezio. Attack usa `Axe_Spin_Attack` (ritorna al punto di partenza) a 2x, circa 1,25 s, vicino ai tempi di feedback esistenti. `Rising_Flying_Kick` è stato scartato perché sposta i fianchi di circa 1 m in avanti.
- Clip mancanti: **Hit** e **Death**. `Fall4` termina in piedi e non è una morte.

### Modifiche

- Importazione Interchange in `/Game/Characters/Ezio/`:
  - `SK_Ezio` dal FBX `character_mixamo` (radice `SmartRigArmature` con scala 100, 67 ossa Mixamo, altezza circa 110 cm);
  - `SK_Ezio_Skeleton` dedicato e `SK_Ezio_PhysicsAsset`;
  - texture incorporate nel FBX, identiche per dimensione (2048²) ai PNG separati, rinominate `T_Ezio_BaseColor/Normal/Roughness/Metallic`;
  - roughness e metallic portate a lineari con compressione Masks.
- `M_Ezio`: materiale PBR con quattro TextureSampleParameter2D (BaseColor, Normal, Roughness e Metallic in Masks), usato con skeletal mesh e assegnato allo slot `BakedMaterial`. Sostituisce il materiale Phong legacy creato da Interchange, che usava la roughness come shininess e ignorava la metallic; quel materiale non salvato è stato eliminato.
- `Animations/`: 14 `A_Ezio_*` importate solo come animazioni su `SK_Ezio_Skeleton`, tramite pipeline Interchange con `import_only_animations` e senza mesh: Idle_02, Walking, Running, Axe_Spin_Attack, Rising_Flying_Kick, Fall4, Jump_Over_Obstacle_2, Slow_Bar_Hang_Left, Walk_Backward, Walk_Backward_with_Grenade, Walk_Backward_with_Gun_1_inplace, Walk_Left_with_Gun_inplace, Cautious_Crouch_Walk_Forward_inplace, Cautious_Crouch_Walk_Left_inplace. Lo strumento MCP `SkeletalMeshToolset.ImportFile` non importava i FBX privi di mesh.
- `Animations/BS_Ezio_Locomotion` (BlendSpace 1D, asse Speed 0–300).
- `ABP_Ezio`: AnimGraph `GetSpeed → BlendSpacePlayer(BS_Ezio_Locomotion) → Output Pose`. EventGraph `BlueprintUpdateAnimation`: `Speed = VectorLengthXY(GetVelocity(TryGetPawnOwner))`, 0 senza pawn.
- `BP_CombatUnit`:
  - variabili `MoveSpeed` (600), `AttackPlayRate` (1), `AttackAnim` / `HitAnim` / `DeathAnim`, con default sulle copie `AN_Combat*`;
  - `PlayAttackFeedback` e `PlayHitFeedback` le usano; attesa = durata della clip / velocità + 0,02 s, pari ai 1,02 e 0,72 s precedenti; una clip vuota salta l'animazione.
- `BP_CombatUnit_Ezio` (nuovo): mesh `SK_Ezio` a −98 cm (suola a terra con il capsule a z 98,15), `ABP_Ezio`, `MoveSpeed` 290, `AttackAnim` Axe Spin a 2x, Hit/Death vuote.
- `BP_CombatController`:
  - nuova funzione pura `UnitSpeed(Index)`;
  - `StopUnitMotion` e `UpdateMotionProgress` usano la velocità dell'unità al posto di `CruiseSpeed`, che resta come ripiego.
- `BP_CombatGameMode`: pawn predefinito `BP_CombatUnit_Ezio`.
- `CombatPrototype.md` e `CONSTITUTION.md` aggiornati. Nessuna modifica a `Lvl_TopDown`, al GameMode globale o agli asset del template.

### Verifiche

- `ABP_Ezio`, `BP_CombatUnit`, `BP_CombatUnit_Ezio`, `BP_CombatController` e `BP_CombatGameMode` compilati con avvisi come errori: stato `BS_UP_TO_DATE`. Grafi riletti dopo le modifiche: feedback, `StopUnitMotion`, `UnitSpeed`, AnimGraph ed EventGraph. Salvati tutti gli asset in `/Game/Characters/Ezio/` e i quattro Blueprint del prototipo; nessun redirector rimasto.
- Materiale: la prima compilazione di `M_Ezio` falliva (campionatore Linear Grayscale con texture Masks); corretta con il campionatore Masks, statistiche valide. Le miniature di mesh e materiale, ispezionate, mostrano Ezio texturizzato.
- PIE (`Lvl_CombatPrototype`):
  - pawn `BP_CombatUnit_Ezio_C`, mesh `SK_Ezio`, anim `ABP_Ezio_C`;
  - `MaxWalkSpeed` 290 per Ezio e 600 per le guardie;
  - l'avanti della testa coincide con l'avanti dell'attore (+X).
- Movimento con `MoveTo`, lo stesso percorso del clic sul terreno: accelera a 290, rallenta, si ferma a 55 cm dal punto (soglia esistente) e `Speed` torna a 0 (Idle). Budget da 9,0 a 5,0 m, nessun movimento residuo.
- Piedi:
  - prima della correzione la suola era a circa +3 cm; dopo, a mesh −98, le punte in Idle sono a 2,8–3,1 cm (bone interno alla scarpa);
  - in corsa, con il piede in appoggio, la punta scorre a 12–30 cm/s contro 290 cm/s del corpo: scivolamento minimo.
- Catture ravvicinate ispezionate (Idle, corsa, attacco; camera avvicinata solo in PIE, nulla salvato): texture corrette, proporzioni da halfling accanto alla guardia, posa di corsa orientata nella direzione del moto. Dopo `PlayAttackFeedback` la mesh torna in modalità Animation Blueprint.
- Round completo: le guardie colpiscono Ezio (38 → 30 HP) e Nephilim con le clip del manichino; nessun errore runtime Blueprint nel log.
- Non verificati:
  - clic reale del mouse sul terreno (usato `MoveTo`, chiamato da `ClickCommand`);
  - attacco di Ezio tramite clic su una guardia (animazione provata con chiamata diretta);
  - sconfitta di Ezio (senza clip Death resta in piedi);
  - Walk osservata visivamente: appare solo nell'accelerazione e nella frenata.
- PIE fermato al termine.

## 025 — 2026-11-15 — Zoom morbido con rotellina e inclinazione progressiva

Autore: Codex
Tipo: Funzionalità / Camera
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto uno zoom morbido fra circa 4–5 m e i 22 m della vista esistente, mantenuto al cambio turno. Ha scelto di abbassare progressivamente l'inclinazione avvicinandosi, come in Baldur's Gate 3.

La proposta iniziale descriveva la camera ferma su Ezio, ma la verifica in PIE ha mostrato che segue l'unità posseduta. L'utente ha confermato di **mantenere il seguito dell'unità attiva**. Non sono state ripristinate le vecchie regole del prototipo: schede, iniziativa, reazioni, azioni bonus, furtività e modello Meshy della voce 024 sono stati preservati.

Scelte di implementazione: limite vicino 450 cm, lontano 2200 cm; passo proporzionale 0,85 e inverso; interpolazione `FInterpTo` a velocità 8. Pitch da −25° vicino a −50° lontano, yaw mantenuto. La prova ravvicinata mostrava Ezio parzialmente coperto dall'HUD: il punto d'inquadratura viene abbassato progressivamente fino a 80 cm, tornando all'offset zero nella vista lontana.

### Modifiche

- `BP_CombatController`: categoria `Camera` con `CameraZoomReady`, distanza corrente e destinazione, limiti, fattore del passo, velocità d'interpolazione, pitch vicino/lontano e `CameraFocusNearZ`.
- Nuove funzioni `InitializeCameraZoom`, `ChangeCameraZoom(Direction)` e `UpdateCameraZoom(Delta)`.
- Eventi `Key|MouseScrollUp` e `Key|MouseScrollDown`: verso l'alto avvicina, verso il basso allontana.
- Inizializzazione dopo la creazione delle unità, prima di `StartTurn`; aggiornamento nel tick indipendente dai controlli di azione e di feedback.
- Distanza, inclinazione e offset applicati agli Spring Arm di tutte le unità dalla stessa impostazione: il cambio di soggetto non resetta lo zoom. Una nuova partita riparte da 22 m.
- Guida e costituzione aggiornate. Nessuna modifica al modello o alle animazioni di Ezio, alle schede, al GameMode o agli altri Blueprint di combattimento in questo intervento. Le modifiche preesistenti di Claude Code sono state conservate; nessun commit o push eseguito.

### Verifiche

- Controller compilato con avvisi trattati come errori e salvato. Riletti eventi e grafi: un evento per ciascun verso della rotellina, una chiamata di aggiornamento nel tick; `LoadSheets`, `CheckOpportunity` e `RevealCheck` ancora presenti.
- PIE, input simulato: un passo verso l'interno porta la destinazione da 2200 a 1870 cm.
- Passaggio morbido misurato: partendo da 1870 cm, il comando imposta la destinazione a 1589,5 senza cambiare subito la distanza corrente; dopo circa 0,04 s la distanza è circa 1816 cm, intermedia.
- Rotellina reale del viewport tramite `SlateInspector.Scroll`: verificati entrambi i versi; destinazione 2200 → 1870 → 2200 cm. Risorse di Nephilim invariate: 9 m, azione disponibile, azione bonus disponibile e 2 attacchi.
- Comandi ripetuti rispettano i limiti 450 e 2200 cm. Inquadratura vicina ispezionata con Ezio visibile per intero sopra l'HUD; pitch circa −25°. Vista lontana: pitch circa −50° e offset verticale tornato a zero.
- Cambio turno Ezio → Guardia 1 → Nephilim: camera sul soggetto attivo, distanza 450 cm e pitch −25° mantenuti; tutte le camere condividono la stessa impostazione.
- Nel log restano errori precedenti dell'editor (ultimi rilevati alle 20:07 UTC, relativi a unità in distruzione e `AddMappingContext`); non sono errori introdotti dallo zoom. Nessun nuovo errore runtime rilevato durante le prove di questa voce, svolte successivamente.
- Non ripetuta l'intera suite delle regole D&D delle voci 017–024: le prove di questo intervento riguardano la camera, gli input, le risorse e il passaggio dei turni.
- PIE fermato al termine.

## 026 — 2026-11-15 — Ezio V2 a braccia dritte e modello dedicato di Nephilim

Autore: Codex
Tipo: Funzionalità / Personaggi / Pulizia / Verifica
Stato: Attuale

### Richiesta e scelte

Sostituire Ezio con la V2 e il manichino di Nephilim con il suo modello, tramite Unreal MCP nell'editor, mantenendo party, collisioni, movimento al clic e turni. Mappa effettiva ispezionata: `/Game/CombatPrototype/Lvl_CombatPrototype`; `Lvl_TopDown` resta la sorgente storica del template.

- Sorgente Ezio esclusivamente `SourceArt/Characters/Ezio/v2/Meshy_AI_Wily_Halfling_Wanderer_20261115_animated_mixamo/`: FBX `..._character_mixamo.fbx`, 11 FBX `..._without_skin_*.fbx`, quattro PNG separati (base color, normal, roughness, metallic).
- Sorgente Nephilim `SourceArt/Characters/Nephilim/Meshy_AI_Ironclad_Wanderer_20261115_animated_mixamo/`: FBX `..._character_mixamo.fbx`, 14 FBX di animazione senza skin e quattro PNG separati.
- Confronto V1/V2 su import temporaneo: 67 ossa, medesimi nomi e genitori, ordine interno differente e trasformazioni di riferimento diverse per braccia/avambracci/mani. Riutilizzato `SK_Ezio_Skeleton` aggiornando la posa di riferimento durante il reimport; confronto successivo dei sei segmenti delle braccia con lo Skeleton V2 temporaneo riuscito. Mesh alta ancora 110 cm. Nessun retarget al manichino.
- Conservati i percorsi finali di Ezio: reimport della mesh, delle texture e delle cinque clip comuni V1/V2. Importate anche le sei clip aggiuntive V2. Nephilim usa uno Skeleton proprio; mesh alta circa 190 cm. Entrambi scala 1, mesh Z −98 cm e yaw −90°.

### Modifiche

- `/Game/Characters/Ezio/`: aggiornati `SK_Ezio`, Skeleton, PhysicsAsset e quattro `T_Ezio_*`; mantenuti `M_Ezio`, `ABP_Ezio` e `Animations/BS_Ezio_Locomotion`. Tutte le sorgenti di mesh, texture e Animation Sequence finali risultano sotto `Ezio/v2/`.
- `/Game/Characters/Nephilim/`: `SK_Nephilim`, `SK_Nephilim_Skeleton`, `SK_Nephilim_PhysicsAsset`, `M_Nephilim`, quattro `T_Nephilim_*`, `ABP_Nephilim`, `Animations/BS_Nephilim_Locomotion` e 14 `A_Nephilim_*`.
- Tutti gli FBX di animazione importati come sole Animation Sequence sullo Skeleton scelto, senza mesh per clip. Materiali PBR con quattro texture del rispettivo personaggio; base color sRGB, normal non sRGB/Normalmap, roughness e metallic non sRGB/Masks. Compilazione materiali senza errori.
- Blend Space guidati dalla velocità orizzontale effettiva: Ezio Idle 0 / Walk 75 / Run 290 cm/s (Run 1,09x); Nephilim Idle 0 / Walk 167 / Run 600 cm/s. Velocità del gameplay mantenute 290 e 600 cm/s; budget delle schede invariato. Le clip sono in-place; le soglie sono state confrontate con lo spostamento dei piedi nelle clip.
- `BP_CombatUnit_Ezio` conserva identità, riferimenti e classe esistenti. Nuovo figlio `/Game/CombatPrototype/BP_CombatUnit_Nephilim`; nel `ReceiveBeginPlay` di `BP_CombatController` cambia solo la classe del primo spawn aggiuntivo (indice party 1). Gli spawn delle due guardie restano `BP_CombatUnit`.
- Attacchi: Ezio `A_Ezio_Axe_Spin_Attack` (2,5 s a 2x), Nephilim `A_Nephilim_Attack` (2,8 s a 2,24x), entrambi circa 1,25 s per rientrare nel feedback esistente di 1,35 s. Ritorno al proprio Animation Blueprint dopo la clip. Hit/Death vuoti per entrambi perché non forniti: non si usano le clip incompatibili del manichino; alla sconfitta rimangono in Idle. Non aggiunte armi separate o nuove azioni per le clip accessorie.
- Guida `CombatPrototype.md` e regole correnti in `CONSTITUTION.md` aggiornate. Preservati sorgenti originali, template condiviso, schede e modifiche preesistenti. Nessun commit o push.

### Pulizia e riferimenti

- Prima e dopo le modifiche cercati i referencer di Ezio nell'intero progetto, caricandoli per conferma. Mesh e Animation Blueprint finali referenziati soltanto da `BP_CombatUnit_Ezio`; i corrispondenti di Nephilim soltanto da `BP_CombatUnit_Nephilim`. Skeleton e Blend Space di Ezio restano usati dagli asset finali aggiornati.
- Eliminate tramite l'editor le nove clip V1 senza referencer, sotto `Ezio/Animations/`, prefisso `A_Ezio_`: `Cautious_Crouch_Walk_Forward_inplace`, `Cautious_Crouch_Walk_Left_inplace`, `Fall4`, `Jump_Over_Obstacle_2`, `Rising_Flying_Kick`, `Slow_Bar_Hang_Left`, `Walk_Backward_with_Grenade`, `Walk_Backward_with_Gun_1_inplace`, `Walk_Left_with_Gun_inplace`.
- Eliminata nell'editor l'intera cartella temporanea `/Game/Characters/_IntegrationAudit/` (mesh, Skeleton, PhysicsAsset e quattro texture embedded), dopo controllo riferimenti. Nessun riferimento esterno da preservare. Eseguito fixup nelle cartelle dei due personaggi e sull'asset della nuova unità; audit finale: nessun redirector nelle due cartelle, temporanea assente.
- Restano 21 asset finali di Ezio (11 clip) e 24 di Nephilim (14 clip). Nessun asset esclusivamente V1 conservato per referencer esterni: i nomi principali storici sono riutilizzati per i contenuti aggiornati V2. `SourceArt` non cancellata.

### Verifiche

- Compilati `ABP_Ezio`, `ABP_Nephilim`, `BP_CombatUnit_Ezio`, `BP_CombatUnit_Nephilim` e `BP_CombatController` con avvisi come errori. Salvati nell'editor i 45 asset finali dei personaggi e i tre Blueprint di gameplay interessati. Riletto il ramo di inizializzazione: party e guardie corretti, `LoadSheets`, iniziativa e camera preservati.
- PIE visivo: texture dei due personaggi, scala relativa halfling/umano, orientamento, piedi al pavimento e animazioni. Esaminata la Walk V2 di Ezio anche isolatamente tramite riproduzione temporanea sul componente in PIE, ripristinando poi l'Animation Blueprint; non osservate torsioni anomale di braccio o polso. Nessuna modifica di prova persistente.
- Input Enhanced Input del clic nel viewport su terreno per entrambi: movimento reale, consumo del budget e ritorno a `Speed=0` / Idle. Dopo pulizia Ezio si sposta da `(-350,-150)` a circa `(-272,-301)`, residuo 7,30 m; Nephilim da `(-350,150)` a circa `(-349,397)`, residuo 6,53 m, velocità campionata durante il tragitto circa 338 cm/s e zero all'arrivo.
- Turni: Ezio controllabile, guardie automatiche, Nephilim posseduto come `BP_CombatUnit_Nephilim_C`, movimento nel suo turno e Fine turno funzionanti; più passaggi e round verificati. Attese esplicitamente le ricostruzioni del NavMesh prima dei comandi finali. Nessun nuovo sistema di selezione fuori turno introdotto: è mantenuto il controllo dell'unità attiva.
- Attacco di Ezio tramite `TryAttack`: consumo dell'attacco, danno alla guardia e ritorno ad `ABP_Ezio`. Attacco di Nephilim tramite clic sul nemico in portata: attacchi da 2 a 1, clip dedicata, danno 7 alla guardia e ritorno ad `ABP_Nephilim`. Dopo la regolazione finale del play rate, verificato separatamente il feedback animato di Nephilim: SingleNode durante il colpo e AnimationBlueprint dopo circa 1,4 s.
- Controllo delle sorgenti di 35 asset importati finali: tutte corrette, nessuna sorgente Ezio fuori da `v2/`. Controllati nuovamente referencer, assenza dei temporanei e redirector dopo la pulizia; nuova apertura PIE carica entrambe le classi e tutti i riferimenti finali.
- Log: nessun nuovo `Blueprint Runtime Error`/`Accessed None` nelle prove dell'integrazione. Interchange segnala bind pose FBX non valide e applica automaticamente la posa a tempo zero; risultato controllato visivamente in PIE. Rimane l'avviso preesistente sulle reazioni additive `AN_CombatHit` delle guardie riprodotte come SingleNode, con limite per build cooked: non modificato il template né ampliato questo intervento alle reazioni delle guardie.
- Non ripetuta l'intera suite D&D, la conclusione completa dello scontro o una build packaged; non ispezionate visivamente tutte le clip accessorie importate. Hit/Death dei due personaggi assenti come indicato sopra.
- PIE fermato al termine; editor sulla mappa del prototipo.

## 027 — 2026-11-15 — Rotazione della camera con trascinamento del tasto centrale

Autore: Codex
Tipo: Funzionalità / Camera
Stato: Attuale

### Richiesta e scelte

L'utente ha confermato l'aggiunta della rotazione tenendo premuto il tasto centrale e trascinando il mouse, mantenendo orientamento e zoom al cambio turno. Rotazione orizzontale libera; l'inclinazione resta legata allo zoom già esistente. Nessun consumo di risorse di combattimento.

### Modifiche

- Solo `BP_CombatController` fra gli asset: nuove variabili nella categoria Camera `CameraYaw`, `CameraRotateSensitivity` (0,25 gradi/pixel), `CameraDragging`, `CameraDragLastX`; funzione `UpdateCameraRotation` chiamata nel tick prima di `UpdateCameraZoom`, fuori dai blocchi di turno e feedback.
- Il tasto centrale e la validità della posizione mouse sono letti ogni tick. Il primo frame del trascinamento registra la posizione; i successivi aggiungono lo spostamento orizzontale allo yaw, normalizzato a ±180°. Al rilascio o posizione non valida lo stato di trascinamento si azzera.
- `InitializeCameraZoom` inizializza lo yaw dal primo Spring Arm (45° nel template). `UpdateCameraZoom` applica lo yaw condiviso a tutti gli Spring Arm, che hanno già rotazione assoluta: il movimento o la rotazione dei pawn non cambiano l'orientamento della camera. Zoom, pitch e offset esistenti preservati.
- `ClickCommand` ignora i comandi mentre il tasto centrale è premuto, per evitare ordini durante la rotazione. Le azioni esistenti non vengono consumate dalla camera.
- Aggiornate guida corrente e costituzione. Nessuna modifica a mesh, animazioni, mappa, schede o regole D&D; nessun commit/push.

### Verifiche

- PIE su `Lvl_CombatPrototype`, con vero input Slate del viewport: trascinamento centrale di 160 pixel a destra porta lo yaw 45° → 85°; 120 pixel a sinistra lo porta 85° → 55°.
- Dopo il rilascio, movimento del mouse senza tasto centrale lascia lo yaw a 85° e `CameraDragging=false`. Un nuovo trascinamento riparte senza salto dal nuovo punto iniziale.
- Durante il trascinamento invocato `ClickCommand`: `MotionRequested=false` e residuo ancora 9 m. Zoom provato contemporaneamente: distanza da 2200 a 1870 cm, inclinazione circa −45,29°, yaw mantenuto e identico sulle quattro camere.
- Fine turno Ezio → Guardia 1 conserva yaw 55° e zoom 1870 cm. Trascinamento durante il turno automatico aggiunge 20°; passando a Nephilim restano yaw 75°, distanza 1870 cm e stessa inclinazione sulle quattro camere. Camera sul pawn attivo `BP_CombatUnit_Nephilim_C`.
- Immagine del viewport ispezionata dopo la rotazione. Compilazione finale del controller con avvisi trattati come errori riuscita; asset salvato. Nessun nuovo errore runtime pertinente nel log; gli errori storici precedenti restano nel file.
- Non ripetuta la suite completa D&D o una build packaged. PIE fermato al termine.

## 028 — 2026-11-22 — Ripristinato l'avvio PIE dopo errori nei default interi

Autore: Codex
Tipo: Correzione / Verifica
Stato: Attuale

### Richiesta e scelte

L'utente ha mostrato il dialogo di errori di compilazione prima del Play, dopo aver riaperto `Lvl_CombatPrototype`. Compilazione diagnostica e log hanno confermato 17 pin di sottrazione intera con default scritti come numeri decimali: `280.0`, `277.0`, ecc. Il compilatore richiede una rappresentazione intera. Il difetto era negli asset salvati di controller e HUD; non è stato attribuito a una specifica versione del motore o a un aggiornamento, non verificati come causa. Le verifiche storiche riuscite delle voci precedenti non avevano dimostrato questa compilazione dopo ricaricamento.

### Modifiche

- Cercati in tutti i grafi dei due Blueprint i nodi `K2Node_PromotableOperator` con pin di tipo Integer e default decimale senza parte frazionaria; ispezionati tipi, valori e riferimenti dei pin prima della modifica.
- `BP_CombatController`: corretti due pin `B` da `280.0` a `280`, in `ClickCommand` e `UpdatePreview` (calcolo del limite dell'area HUD).
- `BP_CombatHUD`: corretti 15 pin `B` nel disegno dell'interfaccia in `EventGraph`, valori 277, 233, 173, 157, 113, 89 e 60. Modificati esclusivamente i default tramite `SetPinValue` di Unreal MCP; stessi numeri, nodi e collegamenti preservati.
- Entrambi gli asset compilati e salvati tramite editor, ricaricati da disco con `ReloadAsset` e compilati nuovamente con avvisi trattati come errori. Aggiunta in costituzione la regola di verificare i default tipizzati e la loro persistenza dopo ricaricamento. Nessuna modifica intenzionale alla mappa, ai personaggi o alle regole dello scontro; nessun commit/push.

### Verifiche

- Prima della correzione riprodotti esattamente 2 errori nel controller e 15 nell'HUD. Dopo la correzione e dopo ricaricamento entrambi compilano senza errori/avvisi.
- Avvio PIE su `Lvl_CombatPrototype` riuscito senza il dialogo di compilazione. Ispezionata l'immagine: Ezio V2, Nephilim, due guardie, barre HP, iniziativa e pannello azioni presenti.
- Comando di movimento tramite input clic del template: Ezio si sposta, consuma il budget (residuo circa 7,20 m) e si arresta a velocità zero.
- Clic reale tramite Slate sul pulsante Canvas Fine turno: il turno passa da Ezio a Guardia 2 e, dopo il turno automatico, a Nephilim; quattro unità ancora presenti. Controllo pertinente alle coordinate intere corrette dell'HUD.
- Nessun nuovo `Blueprint Runtime Error` o `Accessed None` rilevato nel log durante queste prove; gli errori di compilazione iniziali restano nello storico del log. Salvati nuovamente i due asset al termine.
- Non ripetuti scontro completo, intera suite D&D o build packaged. Non riavviato l'intero editor: verificato invece il ricaricamento da disco dei due asset interessati. PIE fermato al termine.

## 029 — 2026-11-22 — Reazione ai colpi per Ezio e Nephilim

Autore: Codex
Tipo: Funzionalità / Animazioni / Pulizia / Verifica
Stato: Attuale

### Richiesta e scelte

Integrare le due `Face_Punch_Reaction_1` fornite in cartelle `Meshy_` sotto `Content/Characters`, usarle quando Ezio e Nephilim vengono colpiti ed eliminare quelle cartelle. Contenevano file sorgente FBX/PNG, non asset Unreal già importati.

- Conservati prima dell'import tutti i file originali in `SourceArt/Characters/Ezio/v2/HitReaction/` (FBX e PNG) e `SourceArt/Characters/Nephilim/HitReaction/` (FBX e quattro PNG), con confronto SHA256 prima della pulizia.
- Importate solo le animazioni sui rispettivi Skeleton esistenti; nessuna nuova mesh, Skeleton, texture o materiale di gioco. Le texture fornite sono conservate fra le sorgenti, senza sostituire quelle già corrette sui personaggi.
- Le clip complete durano 4,5 s e contengono un'attesa iniziale: campionata la posa della testa ogni 0,25 s, immobile fino a circa 1,5 s, con la reazione principale da circa 2 s. Reimportato l'intervallo 60–135 a 30 fps (2,5 s) e impostato il playback a 2,5x: reazione di 1 s, senza attesa iniziale, compatibile con il feedback esistente di 1,35 s e l'impatto dopo 0,22 s. Sorgenti complete conservate per eventuale nuova temporizzazione.

### Modifiche

- Asset finali `/Game/Characters/Ezio/Animations/A_Ezio_HitReaction` e `/Game/Characters/Nephilim/Animations/A_Nephilim_HitReaction`; animazioni non additive, root motion disattivato e `force_root_lock` attivo.
- `BP_CombatUnit_Ezio` e `BP_CombatUnit_Nephilim`: `HitAnim` assegnato alla rispettiva clip; nuova variabile ereditata `HitPlayRate=2,5`.
- `BP_CombatUnit`: `HitPlayRate` configurabile, default base 1 per conservare le reazioni esistenti delle guardie. `PlayHitFeedback` imposta esplicitamente il playback e calcola il ritorno all'Animation Blueprint con durata/play rate + 0,02 s. Evita di ereditare velocità di playback da altre animazioni.
- La chiamata resta nel ramo colpito di `ResolveAttack`: un mancato mostra il testo senza avviare la reazione. Per un colpo letale, Death ha precedenza se presente; altrimenti viene riprodotta Hit e mantenuta l'ultima posa, senza ripristinare la locomozione dell'unità sconfitta. Per Ezio e Nephilim manca ancora una clip di caduta.
- Rimosse le due cartelle sorgente `Content/Characters/Meshy_AI_*_Face_Punch_Reaction_1` dopo verifica dell'assenza di asset Unreal al loro interno, dei referencer finali e dell'integrità delle copie SourceArt. Pulizia filesystem limitata ai due percorsi assoluti verificati, contenenti esclusivamente FBX/PNG. Nessun redirector generato, perché non sono stati spostati asset Unreal.
- I referencer delle nuove clip sono esclusivamente i rispettivi Blueprint unità; i percorsi di reimport puntano a SourceArt, non alle cartelle eliminate. Aggiornata la guida corrente. Nessun commit/push.

### Verifiche

- Compilati base unità, due figli, controller e HUD con avvisi come errori. Salvati i tre Blueprint modificati e le due clip. Ricaricati da disco base e figli, ricompilati e riprovati in PIE dopo la pulizia; riletto il grafo della reazione.
- PIE, prove controllate tramite l'evento gameplay `ResolveAttack`: colpo a Ezio, HP 38 → 35, riproduzione di `A_Ezio_HitReaction`; colpo a Nephilim, HP 49 → 46, riproduzione di `A_Nephilim_HitReaction`. Posizioni degli attori invariate durante la reazione, poi ritorno ad `ABP_Ezio` / `ABP_Nephilim` con Speed 0. Immagini di entrambe le reazioni ispezionate.
- Mancato contro Nephilim: HP invariati e Animation Blueprint ancora attivo, senza reazione.
- Dopo pulizia, attacchi automatici delle guardie attraverso il gameplay normale, con `ForcedD20=15` solo sull'istanza PIE per garantire colpi: osservate entrambe le reazioni corrette, HP 27 / 42, turni proseguiti fino al round 2; entrambe tornate ai rispettivi Animation Blueprint. Il valore di prova è stato azzerato e non salvato.
- Nuova prova controllata dei colpi letali: entrambe le clip riprodotte con `IsDefeated=true`; dopo il termine restano SingleNode sull'ultima posa, HP `[0,0,58,58]`, `BattleOver=true`. Nessun ritorno alla locomozione dopo la sconfitta.
- Controllo finale: sotto `Content/Characters` restano soltanto Ezio, Nephilim e Mannequins; sorgenti originali in SourceArt, referencer finali corretti. Nessun nuovo errore runtime rilevato nelle prove; rimangono nel log gli errori storici risolti nella voce 028.
- Non eseguiti build packaged o intera suite D&D; le guardie mantengono le animazioni preesistenti del template. PIE fermato al termine.

## 030 — 2026-11-22 — Versionamento del prototipo e delle sorgenti dei personaggi

Autore: Codex
Tipo: Versionamento / Documentazione
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto il push. Preparato un commit delle modifiche del progetto ancora locali dopo il commit iniziale: regole D&D, schede, personaggi Ezio V2 e Nephilim, camera, correzioni di compilazione e reazioni ai colpi. Le attribuzioni dei singoli interventi rimangono nelle voci precedenti; Codex esegue questa operazione di versionamento.

### Modifiche

- Aggiunta in `.gitattributes` la gestione LFS di `SourceArt/**`, oltre a `.uasset` e `.umap` già configurati. Inclusi FBX e texture sorgente, anche storici, per conservare il materiale originale senza appesantire gli oggetti Git ordinari.
- Inclusi gli asset finali dei personaggi, i Blueprint del prototipo, le schede e la documentazione aggiornata. Remoto previsto `origin`, repository `PregioSky/RalyaLandsGame`, branch `main`.
- Esclusi dal commit `.mcp.json` (connessione locale) e la modifica automatica di `Config/DefaultEngine.ini` che contiene un token locale dell'Android File Server. Questi file restano sul computer; nessuna modifica al loro contenuto in questo intervento.

### Verifiche

- Verificati stato della repository, identità Git locale e remoto. Fetch riuscito: prima del nuovo commit, HEAD e `origin/main` sono allineati al commit iniziale.
- Esaminati lo staging e lo stato LFS: asset Unreal e sorgenti sono rappresentati da puntatori LFS, mentre documentazione e attributi restano testo.
- Nessuna nuova modifica al gameplay: valgono le verifiche PIE riportate nelle voci precedenti, in particolare 028 e 029. Nessuna build packaged eseguita per questa operazione.

## 031 — 2026-11-22 — Animazioni di morte per Ezio e Nephilim

Autore: Codex
Tipo: Funzionalità / Animazioni / Pulizia / Verifica
Stato: Attuale

### Richiesta e scelte

Integrare le due animazioni `Dead` fornite sotto `Content/Characters/Meshy_AI_*_without_skin_Dead`, applicarle alla morte dei personaggi ed eliminare le due cartelle sorgente da Content. Questo sostituisce per Ezio e Nephilim il ripiego sulla reazione Hit dei colpi letali introdotto nella voce 029.

- Copiati e conservati gli originali in `SourceArt/Characters/Ezio/v2/Death/` e `SourceArt/Characters/Nephilim/Death/`: ciascuna cartella contiene un FBX e quattro PNG. Confrontati gli hash SHA256 prima di cancellare le copie sotto Content.
- Importate esclusivamente le Animation Sequence sui rispettivi Skeleton esistenti: nessuna nuova mesh, Skeleton o texture di gioco. Materiali dei personaggi preservati; i PNG forniti restano fra le sorgenti.
- Clip complete di 2,9667 s, non additive, con posa finale effettivamente a terra (campionate testa e bacino lungo l'animazione). Riproduzione naturale a 1x, senza ritaglio o accelerazione. Root motion disattivato e radice bloccata per non spostare l'attore dalla posizione di gameplay.

### Modifiche

- `/Game/Characters/Ezio/Animations/A_Ezio_Death` e `/Game/Characters/Nephilim/Animations/A_Nephilim_Death`, assegnate a `DeathAnim` nei corrispondenti `BP_CombatUnit_Ezio` e `BP_CombatUnit_Nephilim`.
- Nel ramo Death di `BP_CombatUnit.PlayHitFeedback`, impostato esplicitamente `SetPlayRate(1.0)` dopo `PlayAnimation(DeathAnim,false)`: la morte non eredita la velocità 2,5x di un'eventuale reazione precedente. Il ramo Hit non letale e il ripiego in assenza di Death restano disponibili.
- Preservati `IsDefeated`, arresto/disabilitazione del movimento, esclusione da collisioni e navigazione, salto delle unità sconfitte nei turni e conclusione dello scontro. I callback delle reazioni precedenti non ripristinano l'Animation Blueprint di un'unità sconfitta. La clip termina senza loop e mantiene la posa finale, anche a scontro concluso.
- Eliminate le due cartelle `Content/Characters/Meshy_AI_*_without_skin_Dead` dopo controllo che contenessero solo FBX/PNG e nessun asset Unreal importato. Percorsi assoluti verificati prima della rimozione; tutti i dieci file originali preservati in SourceArt. Non generati redirector, perché non sono stati spostati asset Unreal.
- Verificati i referencer delle due clip finali (solo il rispettivo Blueprint unità) e i percorsi di reimport in SourceArt. Guida corrente aggiornata. Nessun commit o push in questo intervento.

### Verifiche

- Compilati i tre Blueprint modificati con avvisi come errori e salvati insieme alle due nuove clip. Dopo la pulizia, ricaricati da disco tutti e cinque gli asset, ricompilati i Blueprint e ripetuta la prova PIE. Riletto il ramo Death per confermare il playback esplicito a 1x.
- PIE su `Lvl_CombatPrototype`, prova controllata tramite `ResolveAttack`: prima colpo non letale a Ezio, poi colpo letale mentre Hit è ancora attiva. Riprodotta `A_Ezio_Death`; circa 0,26 s avanzati dopo circa 0,28 s dall'impatto, coerenti con 1x. Nessun ritorno anticipato all'Idle dovuto al precedente callback Hit.
- Colpo letale a Nephilim: riprodotta `A_Nephilim_Death`, completata anche dopo `BattleOver=true`. Ispezionate le immagini di entrambi i corpi a terra. Entrambe le clip restano ferme a 2,9667 s dopo il termine, senza loop o ritorno all'Animation Blueprint.
- Verificati posizione degli attori conservata, velocità zero, movimento disabilitato, collisioni e influenza sulla navigazione disattivate. HP `[0,0,58,58]` e stato di sconfitta del party corretti.
- Dopo pulizia e ricaricamento, prova con attacchi automatici delle guardie: HP dei due alleati preparati a 1 tramite l'evento di danno e `ForcedD20=15` solo nell'istanza PIE per garantire i colpi. Osservate le due animazioni di morte dal normale flusso degli attacchi, turni proseguiti e conclusione dello scontro; entrambi i corpi senza collisione e fermi sulla posa finale. Valore di prova azzerato, nessuna modifica alle schede salvata.
- Sotto `Content/Characters` restano soltanto Ezio, Nephilim e Mannequins. Nessun nuovo errore runtime rilevato nelle prove; nel log restano gli errori storici della voce 028.
- Non eseguita build packaged né ripetuta l'intera suite D&D. PIE fermato al termine.

## 032 — 2026-11-22 — Suite di regressione completa e correzione del secondo attacco delle guardie

Autore: Claude Code
Tipo: Verifica / Correzione
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto di eseguire il primo punto della lista di proseguimento: una prova completa dello scontro dopo le animazioni di morte della voce 031, perché l'intera suite D&D non era più stata ripetuta dalla voce 024 mentre modelli, camera e feedback erano cambiati. Prova in PIE su `Lvl_CombatPrototype` con il flusso normale dei turni (`EndTurn`), clic reali sul viewport tramite Slate e `ForcedD20` impostato solo sull'istanza PIE.

La suite ha individuato un difetto, che è stato corretto. In `UpdateMotionProgress` il contatore `NoProgressSeconds` cresceva anche con l'unità ferma, e dopo 0,8 s scattava il ramo "Passaggio occupato" senza alcun ordine di movimento attivo. Conseguenze:

- **Guardie:** il ramo chiamava `EndTurn` durante l'animazione del primo attacco. Al termine del feedback il turno passava prima che `UpdateAI` eseguisse il secondo attacco, quindi le guardie (Veterano, 2 attacchi) ne facevano sempre e solo uno. Il difetto è stato osservato in tre turni di guardia distinti.
- **Giocatore:** compariva il messaggio "Passaggio occupato: scegli un'altra destinazione." all'avvio e a unità ferma. È il messaggio spurio già notato nella voce 024 e non indagato allora.

Correzione minima: il controllo di stallo e l'arresto vicino alla destinazione valgono solo con `MotionRequested` attivo. `BeginMotion` azzera già il contatore a ogni nuovo ordine, quindi non serve altro. La rilevazione di un percorso realmente bloccato durante il movimento resta invariata.

### Modifiche

- `BP_CombatController.UpdateMotionProgress`: aggiunto `MotionRequested` come condizione sia al ramo di arresto entro 55 cm sia al ramo di stallo dopo 0,8 s. Nessun'altra funzione modificata.
- `CombatPrototype.md`: precisazione sul controllo di stallo e voce della suite fra le verifiche.
- Conseguenza di gioco: le guardie applicano ora davvero i 2 attacchi della scheda, quindi lo scontro è più pericoloso per il party rispetto alle prove precedenti. Nessuna scheda è stata cambiata.

### Verifiche

Prima della correzione (stessa sessione PIE):

- Nephilim: Attacco extra con 2 attacchi; il terzo viene rifiutato, e un attacco durante il feedback è ignorato.
- Uscita dalla portata: un solo attacco di opportunità a 150,8 cm, reazione consumata e ripresa del movimento verso la destinazione. Recuperare energie (+13 HP) rifiutato la seconda volta. Scatto come azione porta il budget a 18 m e blocca attacco e Disimpegno; il lungo tragitto si ferma a 0 m residui, e passando nella portata di entrambe le guardie provoca due attacchi di opportunità.
- Ezio: Azione scaltra Nascondersi (Furtività 25 contro 12) e Disimpegno come azione, poi uscita dalla mischia senza attacchi di opportunità.
  - Il Nascondersi è riuscito pur essendo adiacente alle guardie, perché si erano girate verso Nephilim (161° e 68° dall'asse, contro un limite di 60°). È coerente con la regola della casa dei coni documentata nella guida, non è un difetto.
  - Le guardie ignorano Ezio nascosto e puntano Nephilim.
- Clic reale su una guardia: avvicinamento, arresto a 149,1 cm, attacco con vantaggio (probabilità mostrata 80%), furtivo 3d6 e rivelazione. Azione scaltra Disimpegno dopo l'attacco e movimento con il budget residuo.
- Critico con dadi raddoppiati; 1 naturale mancato.
- Vittoria: `BattleOver` e messaggio corretti; corpi visibili e senza collisione; Nephilim a terra con `A_Nephilim_Death`; dopo la fine `EndTurn`, Scatto, Nascondersi, attacco e clic non hanno effetto. Immagine ispezionata.

Dopo la correzione:

- Controller compilato con avvisi come errori, salvato, ricaricato da disco con `ReloadAsset` e ricompilato: stato `UP_TO_DATE`, correzione presente nel grafo riletto. Il ricaricamento ha segnalato oggetti di binding degli input generati e non ritrovati; dopo la ricompilazione, in PIE, clic sul terreno (2,73 m percorsi, arresto a velocità zero) e tasto V (coni nascosti e di nuovo visibili) funzionano.
- Scontro intero fino alla sconfitta con `ForcedD20=15`:
  - ogni turno di guardia esegue 2 attacchi, con `AttacksLeft` che arriva a 0, in 7 turni osservati;
  - il messaggio "Passaggio occupato" non compare mai;
  - Ezio sconfitto viene saltato nell'ordine, e la guardia cambia bersaglio verso Nephilim quando Ezio cade;
  - il messaggio "SCONFITTA" è corretto e i due corpi sono senza collisione e in SingleNode sull'animazione di morte;
  - immagine ispezionata.
- Log della sessione: nessun `Blueprint Runtime Error`, `Accessed None` o errore di script durante le prove.

Limiti:

- Le guardie-manichino nella posa finale di `AN_CombatDeath` appaiono chine anziché stese; è la clip preesistente del template, non modificata qui.
- Dopo la vittoria un comando rifiutato sovrascrive il testo di stato, mentre l'HUD mantiene "SCONTRO TERMINATO". È un dettaglio minore, non corretto.
- Non ripetuti: anteprima del percorso con tratto rosso, attacco di opportunità degli alleati contro una guardia in fuga, rivelazione per una guardia che arriva in vista, rotazione della camera e build packaged.
- PIE fermato al termine.

## 033 — 2026-11-22 — Velocità da halfling per Ezio

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha approvato il punto 8 della lista dei passi successivi: Ezio, halfling, si muove di 7,5 m per turno come in D&D 5e, invece dei 9 m provvisori. Il valore resta nella scheda, così movimento, Scatto, anteprima e HUD non hanno numeri scritti nei grafi.

### Modifiche

- `Data/DT_CombatSheets`, riga `Ezio`: `SpeedMeters` da 9 a 7,5. Nessun grafo modificato: `StartTurn`, `UseDash`, anteprima e HUD leggevano già `SpeedMeters`; la ricerca nel controller e nell'HUD non ha trovato 9 m scritti a mano.
- `CONSTITUTION.md`: la regola del movimento indica 7,5 m per Ezio e 9 m per gli altri; rimossa la frase che rimandava la velocità per razza.
- `CombatPrototype.md`: tabella delle regole, Scatto (Ezio 22,5 m con doppio Scatto), configurazione di Ezio e nota sull'arena (il primo attacco attorno al muro costa 7,3–7,5 m: Ezio ci arriva appena o no).

### Verifiche

- Tabella riletta dopo il salvataggio: Ezio 7,5, Nephilim e guardie 9.
- PIE: all'inizio del turno di Ezio `Remaining` = `TurnSpeed` = 7,5; `SpeedMeters` = `[7.5, 9, 9, 9]`; l'HUD mostra `Movimento residuo: 7.5 / 7.5 m` (immagine ispezionata).
- Non ripetuta in questa voce una prova dedicata di Scatto di Ezio a 15 m: il codice di `UseDash` somma `SpeedMeters` ed è invariato.

## 034 — 2026-11-22 — Balestra leggera di Ezio e attacco a distanza

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

Punto 11 della lista, con la scelta dell'utente: Ezio usa una balestra leggera (non un arco corto). Valori D&D 5e per un Ladro 5 con Destrezza +4: +7 a colpire, 1d8+4, gittata 24/96 m (80/320 piedi), Caricamento. Nephilim e guardie restano in mischia. Scelte di interfaccia proposte da Claude Code: tasto **F** e pulsante per passare all'arma a distanza, modalità azzerata a ogni turno, tiro da fermo al clic sul nemico, linea di mira nell'anteprima.

### Modifiche

- `Data/S_CombatSheet`: nuovi campi `RangedWeaponName`, `RangedAttackBonus`, `RangedDiceCount`, `RangedDieSides`, `RangedDamageBonus`, `RangedNormalMeters`, `RangedLongMeters`. `DT_CombatSheets`: Ezio `Balestra leggera`, 7, 1, 8, 4, 24, 96; Nephilim e Guardia vuoti/0.
- `BP_CombatController`:
  - nuovi array `RangedNames`, `RangedAtk`, `RangedCount`, `RangedSides`, `RangedDmgBonus`, `RangedNormal`, `RangedLong` (riempiti da `LoadSheets`) e variabili `RangedMode`, `PreviewRanged`, `PreviewTarget`;
  - `ToggleRanged` (evento tasto F) e azzeramento di `RangedMode` in `StartTurn`;
  - `RangedThreatened` (nemico vivo entro 1,5 m che vede il tiratore con `IsSeenBy`) e `RangedCheck` (gittata lunga, copertura totale, svantaggio);
  - `TryRangedAttack`: consuma l'azione e azzera `AttacksLeft` (Caricamento), animazione d'attacco, linea del dardo di 0,45 s, `RollAttack` e `ResolveAttack`;
  - `RollAttack` ha il nuovo parametro `Ranged`: usa bonus e dadi dell'arma a distanza, gestisce lo svantaggio (anche annullato dal vantaggio del nascosto) e nega l'Attacco furtivo con svantaggio; il testo del tiro indica l'arma. Le chiamate di `TryAttack` e `OpportunityAttack` passano `false`;
  - `AttackOdds` calcola la probabilità con vantaggio o svantaggio, la copertura e i dadi dell'arma attiva;
  - `ClickCommand`: con `RangedMode` il clic su una guardia chiama `TryRangedAttack`; `UpdatePreview` chiama `RangedPreview` (arma, distanza, gittata, probabilità o motivo del rifiuto).
- `BP_CombatHUD`: pulsante `TIRO A DISTANZA [F]` / `DISTANZA ATTIVA [F]` (dorato) in alto a destra del pannello per chi ha un'arma a distanza, hit box `Ranged`, arma attiva nella riga degli attacchi, nuova funzione `DrawAimLine` (linea arancione, rossa se il tiro non è possibile).
- `CombatPrototype.md`: comandi, tabella, nuova sezione "Attacco a distanza e copertura", schede, HUD. `CONSTITUTION.md`: regola dell'attacco a distanza.

### Verifiche

- Compilazione di `BP_CombatController` e `BP_CombatHUD` con avvisi come errori; salvataggio di struttura, tabella e Blueprint; ricaricamento dal disco e nuova compilazione pulita; nessun pacchetto rimasto modificato.
- PIE con clic reali nel viewport e tasto F tramite input:
  - F attiva la modalità (`Arma a distanza: Balestra leggera...`), un secondo F torna a `Stocco`;
  - clic su una guardia a 8 m con `ForcedD20=15`: `Ezio con Balestra leggera: d20 15 + 7 = 22 contro CA 17 - COLPITO | Danno: dadi 7 + 4 = 11`, HP della guardia 58 → 47, Ezio non si muove, `AttackUsed` vero e `AttacksLeft` 0; un secondo clic è rifiutato con `Azione gia usata`;
  - anteprima con Nephilim adiacente al bersaglio: `Colpire 55% | 1d8+4 +3d6 furtivo`;
  - con una guardia adiacente a Ezio che lo guarda: `Colpire 20% (svantaggio) | copertura +2 CA | 1d8+4` (furtivo negato, la guardia sulla linea dà copertura); tiro reale `d20 con svantaggio (12, 12) 12 + 7 = 19 contro CA 19 (copertura +2) - COLPITO`;
  - `RangedThreatened` vero con la guardia adiacente rivolta verso il tiratore, falso se rivolta altrove;
  - immagini dell'anteprima ispezionate: linea di mira, pulsante dorato, arma nel pannello, testo leggibile.
- Mischia dopo la modifica di `RollAttack`: clic di Nephilim su una guardia, avvicinamento e colpo con il formato del tiro invariato; attacchi delle guardie e attacchi di opportunità eseguiti nelle prove dell'IA.
- Log della sessione PIE: nessun errore runtime, `Accessed None` o indice fuori intervallo.
- Non verificati: tiro oltre la gittata normale (l'arena è più piccola di 24 m), tiro di Ezio nascosto con vantaggio a distanza (stessa logica già provata in mischia), aspetto della linea del dardo in una build non di sviluppo.

## 035 — 2026-11-22 — Copertura secondo le regole di D&D 5e

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

Punto 13 della lista: l'utente ha chiesto la copertura "come nelle regole di 5e". Mezza copertura +2 CA, tre quarti +5 CA, copertura totale: non si può essere bersaglio diretto; anche una creatura, amica o nemica, fra attaccante e bersaglio dà mezza copertura. Per misurarla senza griglia Claude Code ha adattato la variante della DMG con le linee fra gli angoli: tre origini sull'attaccante e quattro punti sul bersaglio, contando le linee bloccate dall'origine migliore. La copertura vale per ogni tiro per colpire, come da regolamento; solo il tiro a distanza viene rifiutato con copertura totale.

### Modifiche

- `BP_CombatController`: nuova funzione `CoverBonus(Attacker, Target)` → `Bonus`, `Total`. Tracce Visibility, ignorando le unità, da tre origini (centro e ±37 cm laterali, +45 cm) a quattro punti (±28 cm laterali, −45 e +55 cm): 1–2 linee bloccate +2, 3 linee +5, 4 linee copertura totale; una creatura viva entro 45 cm dalla linea, fra i due, dà almeno +2.
- `RollAttack` somma la copertura alla CA e la mostra nel testo (`contro CA 19 (copertura +2)`); `AttackOdds` la include nella probabilità quando il tiro è a distanza o il bersaglio è già in mischia; `RangedCheck` rifiuta la copertura totale.
- `CombatPrototype.md` (sezione "Attacco a distanza e copertura", arena) e `CONSTITUTION.md` (regola della copertura).

### Verifiche

- Misure in PIE con Nephilim come attaccante (le unità non attive si possono spostare senza intaccare il budget):
  - linea libera: 0;
  - bersaglio a ridosso del blocco laterale (1,2 m): +2; sul bordo (y 120 e 150), in obliquo e 1,5 m dietro: +2;
  - dietro il muro centrale (1,8 m): totale; sul bordo del muro (y 330): +2; oltre il bordo (y 380): 0;
  - guardia esattamente sulla linea: +2; spostata di 1,2 m di lato: 0;
  - due unità adiacenti su pavimento libero: 0.
- Tiro reale con copertura da creatura: CA 17 + 2 = 19 nel testo e nella probabilità.
- Prima misura scartata: spostando Ezio, unità attiva, `UpdateBudget` lo riportava entro il budget, quindi le posizioni non erano quelle previste. Una prova di mischia con +5 è dovuta a una guardia teletrasportata dentro il muro centrale dal test, non a un errore del gioco.
- Limiti: tre quarti di copertura si ottengono solo con geometrie parziali particolari, perché le linee alte passano sopra i blocchi di 1,2 m; un attacco in mischia con copertura totale non è rifiutato (riceve +5), caso non ottenibile nell'arena attuale; le guardie non tengono conto della copertura nella scelta del bersaglio.

## 036 — 2026-11-22 — IA delle guardie: bersaglio, Scatto e Disimpegno

Autore: Claude Code
Tipo: Funzionalità / Correzione
Stato: Attuale

### Richiesta e scelte

Punto 10 della lista, approvato dall'utente: guardie più intelligenti. Il punto 9 (azione Cercare) è stato escluso dall'utente e non è implementato. Scelte proposte da Claude Code: punteggio che preferisce il bersaglio più fragile e vicino ed evita gli attacchi di opportunità non necessari; Scatto quando nessun nemico è raggiungibile; Disimpegno con ripiegamento quando la guardia è gravemente ferita in mischia. La penalità per la provocazione è stata portata da 40 a 60 durante il lavoro, perché con 40 una guardia avrebbe lasciato Nephilim per un Ezio in salute a 2 m.

### Modifiche

- `BP_CombatController`:
  - `PlanAITurn` riscritta: punteggio = HP / probabilità di colpire + 2 × metri + 60 se irraggiungibile in questo turno + 60 se il percorso provoca; ripiegamento se l'azione è libera, c'è almeno un nemico adiacente e HP ≤ 1/3; Scatto se il bersaglio scelto è oltre il movimento;
  - nuova `PlanRetreat` (16 direzioni a circa l'85% del movimento, percorso completo entro il budget, punto più lontano dagli alleati vivi);
  - `UpdateAI`: con `AIRetreat` chiude il turno all'arrivo, a movimento esaurito o dopo 8 s; con `TargetIndex` < 0 chiude il turno invece di leggere un indice non valido;
  - `StartTurn` azzera `AIRetreat`.
- Correzione durante il lavoro: la prima versione di `PlanAITurn` interrompeva il ramo del ripiegamento con `(return)`, che nella funzione non ha fermato il flusso. La guardia passava al ramo "in mischia" e chiudeva subito il turno senza muoversi. In rilettura anche il `MoveTo` finale risultava fuori dalla catena dei rami. La versione attuale usa variabili locali (`Retreat`, `RetreatGoal`) e una catena esplicita, con un `MoveTo` in ciascun ramo che deve muovere; struttura riletta dopo la scrittura.
- `CombatPrototype.md` (comportamento delle guardie) e `CONSTITUTION.md` (regola dell'IA).

### Verifiche

- Compilazione con avvisi come errori, salvataggio, ricaricamento dal disco e nuova compilazione dopo ogni modifica; struttura di `PlanAITurn` riletta.
- PIE, con `ForcedD20=1` per evitare danni casuali:
  - guardia a 13–18 m da entrambi gli alleati: `Scatto`, `TurnSpeed` 18, arriva adiacente a Ezio e non attacca (azione usata); provato due volte;
  - guardia a 8 m: raggiunge Ezio (CA più bassa) e fa entrambi gli attacchi;
  - guardia a 13/58 HP adiacente a un alleato: `Disimpegno`, `AIRetreat`, si allontana di circa 7,3 m, nessun attacco di opportunità (reazione dell'alleato intatta), turno chiuso all'arrivo;
  - guardia adiacente a Nephilim con Ezio sano a 3,3 m: resta su Nephilim (`TargetIndex` 1);
  - stessa posizione con Ezio a 13 HP: va su Ezio (`TargetIndex` 0) e lo raggiunge.
- Osservato e documentato, non corretto: la valutazione della provocazione considera il percorso entro il movimento normale. Una guardia in Scatto è passata accanto a Nephilim nel tratto aggiunto e ha subito un attacco di opportunità.
- Log PIE senza errori runtime. PIE fermato al termine.

## 037 — 2026-11-22 — Balestra visibile di Ezio e struttura Items riutilizzabile

Autore: Codex
Tipo: Funzionalità / Equipaggiamento / Asset / Pulizia
Stato: Attuale

### Richiesta e scelte

Integrare il modello fornito in `Content/Characters/Meshy_AI_Hand_Crossbow_20260401_texture_fbx`, equipaggiarlo a Ezio per gli attacchi a distanza e rimuovere la cartella Meshy. L'utente ha chiesto che gli oggetti equipaggiabili e scambiabili abbiano una gerarchia propria al livello di Characters. Lette e preservate le modifiche precedenti di Claude Code: velocità di Ezio 7,5 m, tiro a distanza con F, copertura e IA (voci 032–036).

- Creato `/Game/Items/`, separato dai personaggi, con definizione comune PrimaryDataAsset e sottocartelle per armi, mesh, materiali e texture. Oggetto visuale indipendente dal rig; socket e posa di mira restano sulla configurazione del personaggio.
- Mantenute le regole esistenti della balestra leggera (+7, 1d8+4, 24/96 m, Caricamento), anche se il nome della sorgente grafica è Hand Crossbow. Nessuna migrazione delle statistiche fuori da `DT_CombatSheets` in questo intervento.
- Introdotto uno slot a distanza con operazioni Blueprint di equipaggiamento, sostituzione e rimozione; non costruiti inventario grafico, raccolta, scambio del party o persistenza dell'inventario. La definizione permette di organizzare e riutilizzare ulteriori oggetti, senza incorporare la mesh in Ezio.

### Modifiche

- `Items/Core/BP_ItemDefinition`: PrimaryDataAsset con `ItemId`, `DisplayName`, `EquipmentSlot`, `Mesh`, `GripLocation`, `GripRotation`, `GripScale`, `MuzzleOffset`; campi modificabili sulle definizioni. Nessun riferimento allo Skeleton o alle animazioni di Ezio nella definizione.
- `Items/Weapons/Crossbows/HandCrossbow/`: `DA_HandCrossbow`, `Meshes/SM_HandCrossbow`, `Materials/M_HandCrossbow` e quattro `Textures/T_HandCrossbow_*`. Import statico unico dal FBX; materiale PBR con base color sRGB, normal Normalmap e roughness/metallic Masks non sRGB. Abilitati gli usi StaticMesh/Nanite del materiale per la mesh importata. Rimangono gli avvisi di import relativi a smoothing group e tangenti quasi nulle della sorgente; aspetto ispezionato in PIE.
- `BP_CombatUnit`: componente `RangedItemMesh` senza collisioni, scala assoluta; variabili `InitialRangedItem`, `EquippedRangedItem`, `RangedPresentationActive`, `RangedGripSocket`, `RangedAimPose`, `RangedAimPoseTime`. Funzioni `EquipRangedItem`, `UnequipRangedItem`, `SetRangedPresentation`, `GetRangedMuzzleLocation`; equip iniziale in BeginPlay, arma nascosta alla morte.
- `EquipRangedItem` accetta lo slot Ranged con mesh valida prima di sostituire il precedente oggetto, attacca il componente al socket dell'unità e applica grip e scala. Offset in cm compensati per la scala del socket: verificata scala osso 100 su Ezio. La scala 0,25 dell'oggetto produce ingombro di circa 47 cm sul piano; impugnatura calibrata sulla posa di mira, senza alterare lo Skeleton.
- `BP_CombatUnit_Ezio`: `InitialRangedItem=DA_HandCrossbow`, socket RightHand, posa di mira V2 `A_Ezio_Crouch_Walk_Left_with_Gun` al tempo 0. `PlayRangedAttackFeedback` orienta il tiratore, mantiene questa posa per 1,25 s e ripristina il suo Animation Blueprint se vivo. La mischia continua a usare il feedback preesistente. Posa provvisoria: non è stata creata una nuova animazione di sparo o ricarica.
- `BP_CombatUnit_Nephilim`: solo configurazione del socket RightHand per il suo rig; nessun oggetto iniziale assegnato. La classe base dei manichini usa hand_r. Le unità senza definizione restano senza mesh equipaggiata.
- `BP_CombatController`: ToggleRanged mostra/nasconde l'oggetto, StartTurn nasconde le armi a distanza di tutte le unità, TryRangedAttack usa il feedback di mira e l'origine del dardo dal `MuzzleOffset` dell'oggetto. `HasEquippedRangedItem` impedisce tiro e attivazione senza equipaggiamento; UpdatePreview disattiva la modalità se l'oggetto viene rimosso. Preservati risorse, tiri, copertura e comportamento dell'IA di Claude Code.
- Copiati i cinque originali FBX/PNG in `SourceArt/Items/Weapons/Crossbows/HandCrossbow/`, poi eliminata la cartella Meshy sotto Characters dopo confronto SHA256 e verifica che contenesse solo sorgenti, senza asset Unreal. L'import ha estratto anche le texture embedded nella sottocartella FBM di SourceArt. I percorsi di reimport puntano a SourceArt.
- Nessun redirector generato da spostamenti di asset. Definizione finale referenziata da `BP_CombatUnit_Ezio`; clip di mira referenziata dal personaggio, non dalla definizione. Eliminata anche la definizione temporanea usata per la prova di sostituzione (`Items/_Validation`). Guida e costituzione aggiornate. Nessun commit/push.

### Verifiche

- Compilati con avvisi come errori `BP_ItemDefinition`, unità base, figli Ezio/Nephilim, controller e HUD. Salvati gli otto asset Items e i quattro Blueprint modificati; ricaricati da disco definizione base, definizione della balestra, unità base/Ezio e controller, ricompilati e riprovati dopo pulizia.
- Ispezione visuale ravvicinata in PIE e catture diagnostiche da più angoli: texture, modello, impugnatura e posa di mira; verificato il verso della balestra anche con vista ortografica dall'alto. L'oggetto segue la mano e mantiene scala 0,25 indipendentemente dalla scala del rig.
- Input reale F e clic sul nemico: modalità attiva e mesh visibile; tiro a circa 4,24 m da fermo, consumo dell'azione e AttacksLeft 0, danno alla guardia e ritorno ad ABP_Ezio dopo il feedback. Budget ancora 7,5 m e posizione del tiratore invariata. Primo tiro osservato: guardia 58 → 53, CA 19 per copertura +2; prova finale dopo ricaricamento: 58 → 49. Secondo tentativo lascia gli HP a 49, coerente con Caricamento.
- Prova di sostituzione con una seconda definizione temporanea creata fuori da PIE: lo slot punta alla nuova definizione e la mesh resta visibile. Rimozione: EquippedRangedItem vuoto, componente nascosto, RangedMode false e F non attiva il tiro; riequipaggiamento della definizione originale e F ripristinano la mesh. CollisionEnabled NoCollision. Fine turno nasconde la balestra.
- Dopo ricaricamento, colpo letale controllato contro Ezio: l'oggetto viene nascosto e parte A_Ezio_Death. La posa di mira e il suo callback non sostituiscono l'animazione di morte.
- Durante authoring, un tentativo di modifica del controller con PIE attivo ha prodotto un errore AddMappingContext durante la ricompilazione; un tentativo di duplicare il DataAsset in PIE è stato rifiutato dall'editor. PIE fermato e operazioni ripetute nel contesto corretto; nessun asset di prova rimasto. Nelle sessioni finali dopo la ricompilazione fuori da PIE non rilevati nuovi errori runtime; gli errori di quei tentativi restano nel log.
- Non ripetuta l'intera suite D&D di Claude Code né una build packaged. Non introdotte nuove animazioni dedicate alla balestra o un sistema completo di inventario. PIE fermato al termine.

## 038 — 2026-11-22 — Spada lunga di Nephilim, stocco e affondo di Ezio

Autore: Codex
Tipo: Funzionalità / Equipaggiamento / Asset / Pulizia
Stato: Attuale

### Richiesta e scelte

Integrare le due armi Meshy fornite sotto Items, assegnando la spada lunga a Nephilim e lo stocco a Ezio; usare il nuovo affondo fornito sotto Characters per Ezio e conservare l'attacco attuale di Nephilim. Rimossi gli input Meshy da Content dopo integrazione e conservazione delle sorgenti. I tre input erano archivi ZIP, non cartelle già estratte.

- Esteso il sistema Items della voce 037 con uno slot `Melee`, usando la stessa definizione riutilizzabile delle armi a distanza. Armi separate dai personaggi e sostituibili via Blueprint, senza incorporarle nelle mesh o introdurre dipendenze degli oggetti dagli Skeleton.
- La sorgente della spada è denominata Twohandedsword; viene usata come modello della spada lunga richiesta, mantenendo le statistiche esistenti della scheda di Nephilim. Nessuno scudo grafico aggiunto. Stocco e spada lunga restano rispettivamente 1d8+4 e 1d8+6; le definizioni visive non cambiano le regole D&D.
- Importata solo l'animazione di affondo sullo Skeleton esistente di Ezio, senza mesh o texture del personaggio duplicate. La posa provvisoria della balestra resta separata dall'attacco in mischia.

### Modifiche

- `/Game/Items/Weapons/Swords/Longsword/`: `DA_Longsword`, `Meshes/SM_Longsword`, `Materials/M_Longsword` e cinque texture BaseColor, Normal, Roughness, Metallic, Emissive. `/Game/Items/Weapons/Swords/Rapier/`: `DA_Rapier`, `Meshes/SM_Rapier`, `Materials/M_Rapier` e quattro texture PBR. Materiali compilati, usi StaticMesh e Nanite abilitati e verificati anche dopo salvataggio/ricaricamento; emissive della spada collegata al materiale. Nessuna modifica alle texture dei personaggi.
- Definizioni `EquipmentSlot=Melee`, identificativi `Weapon.Sword.Longsword` e `Weapon.Sword.Rapier`; scala 0,58 per circa 110 cm e 0,36 per circa 69,5 cm. Impugnature calibrate sulla mano destra durante le rispettive clip. Compensata la scala osso 100 degli Skeleton, con scala assoluta degli oggetti. Durante la calibrazione corretta una rotazione costruita con argomenti posizionali di `Rotator`: le rotazioni finali sono state impostate esplicitamente per nome e ricontrollate in PIE.
- `BP_CombatUnit`: `MeleeItemMesh` senza collisioni, `InitialMeleeItem`, `EquippedMeleeItem`, `MeleeGripSocket`; funzioni `EquipMeleeItem`, `UnequipMeleeItem`, `UpdateEquippedItemVisibility`. Validazione di slot/mesh prima della sostituzione. Equipaggiamento in BeginPlay insieme allo slot a distanza; `SetRangedPresentation` aggiorna entrambi i componenti, mostrando una sola arma. Il feedback in mischia ripristina la presentazione da mischia; cambio turno e morte usano la logica già esistente per ripristinare la spada o nascondere entrambe le armi. Nessuna modifica ai grafi del controller in questo intervento.
- `BP_CombatUnit_Ezio`: `InitialMeleeItem=DA_Rapier`, socket RightHand; `AttackAnim=A_Ezio_ThrustSlash`, playback 2,16x. Clip in `/Game/Characters/Ezio/Animations/`, importata sullo `SK_Ezio_Skeleton` esistente; frame 9–90 a 30 fps, durata 2,7 s riprodotta in 1,25 s. Conservati impatto a 0,22 s e blocco dei comandi a 1,35 s. Root motion spento e radice bloccata. `A_Ezio_Axe_Spin_Attack` conservata tra le clip disponibili ma non più assegnata come attacco.
- `BP_CombatUnit_Nephilim`: `InitialMeleeItem=DA_Longsword`, socket RightHand. `A_Nephilim_Attack` e playback 2,24x invariati.
- Archivi originali copiati e confrontati SHA256 nelle rispettive cartelle `SourceArt/.../Archives/`; estratte sorgenti armi in `SourceArt/Items/Weapons/Swords/Longsword/` e `Rapier/`. Animazione in `SourceArt/Characters/Ezio/v2/ThrustSlash/ThrustSlash.fbx`, con PNG originali conservati: nomi estratti abbreviati per il limite di lunghezza dei percorsi Windows, ZIP originale intatto. Tutti i percorsi di reimport controllati puntano a SourceArt. Le texture FBM estratte dall'import restano con le sorgenti.
- Eliminati da Content i tre archivi: `Items/Meshy_AI_Realistic_Twohandedsword_20260726_texture_fbx.zip`, `Items/Meshy_AI_Spanish_Rapier_20251212_texture_fbx.zip` e `Characters/Meshy_AI_Wily_Halfling_Wanderer_20261115_animated_mixamo_without_skin_Thrust_Slash.zip`, dopo verifica dei backup. Nessun file/cartella Meshy rimasto sotto Content/Items o Content/Characters. Nessun asset Unreal temporaneo o redirector generato; nessuna cancellazione delle sorgenti in SourceArt.
- Guida corrente e costituzione aggiornate. Rettificata nella guida la frase ormai superata che indicava assenza del modello di balestra: il modello e la posa esistono dalla voce 037, mentre manca ancora una clip dedicata di sparo/ricarica. Nessun commit/push.

### Verifiche

- Riletti i grafi di equipaggiamento, visibilità, BeginPlay e attacco. Compilati base, Ezio e Nephilim con avvisi come errori; salvati i 15 nuovi asset Items, la clip e i tre Blueprint modificati. Ricaricati base/figli, entrambe le definizioni e la clip dal disco, poi ricompilati e ripetute le prove PIE. Controllati i riferimenti: `DA_Rapier` e affondo usati da `BP_CombatUnit_Ezio`, `DA_Longsword` da `BP_CombatUnit_Nephilim`.
- Ispezione visiva in PIE di texture, scala, impugnature, Idle e attacco per entrambi; controlli anche da vista frontale dopo la correzione dei materiali. Mesh equipaggiate corrette, guardie senza nuove armi. Nephilim mantiene l'animazione preesistente; Ezio usa quella appena importata e torna ad `ABP_Ezio` dopo il feedback.
- Fixture solo in PIE: guardie riposizionate in portata, `ForcedD20=15` per colpi certi e `1` durante le attese dei turni, ripristinato a 0. Ezio colpisce con TryAttack: guardia 58→50, attacchi 0, movimento ancora 7,5 m; al turno seguente clic reale tramite Enhanced Input: 50→45 e ritorno ad ABP_Ezio. Nephilim colpisce con la clip invariata: 58→45→35, attacchi 2→1→0; terzo tentativo lascia gli HP a 35. Ritorno ad ABP_Nephilim. Passaggio dei turni con guardie automatiche osservato.
- Input reale F: balestra visibile/stocco nascosto, poi stocco visibile/balestra nascosta. Cambio turno ripristina mischia. Sostituzione runtime stocco→spada lunga, rimozione e riequipaggiamento dello stocco riusciti; tentativo di mettere la balestra nello slot Melee respinto senza perdere lo stocco. Le prove non modificano le definizioni persistenti.
- Movimento di Nephilim tramite MoveTo: velocità non nulla durante il percorso, arma visibile sul socket RightHand, NoCollision; arresto con velocità zero e Animation Blueprint corretto, residuo circa 7,14 m su 9. Gli offset restano agganciati alla mano.
- Colpi letali controllati tramite ResolveAttack: Ezio in modalità balestra e Nephilim con spada diventano sconfitti, entrambi i componenti arma nascosti; proseguono le animazioni di morte e compare la sconfitta dello scontro. Nessun callback riporta la visibilità dell'arma.
- Import dell'affondo segnala bind pose non valide nella sorgente, con fallback alla posa del tempo zero; Skeleton scelto e clip controllati in PIE. Durante le prove osservato anche l'avviso preesistente del template `AN_CombatHit` additiva riprodotta direttamente sulle guardie, non supportata così nelle build cooked: asset non modificato da questo intervento. Risolti gli avvisi Nanite delle nuove armi, confermando i flag dopo ricaricamento. Alcune interrogazioni Python con nomi di proprietà/API non disponibili hanno restituito errori di authoring; corrette le interrogazioni, senza errori Blueprint runtime rilevati nelle prove descritte.
- Non ripetuta l'intera suite D&D né verificata una build packaged. Ultima ispezione dopo pulizia e ricaricamento materiali eseguita in PIE; PIE fermato al termine.

## 039 — 2026-11-22 — Reazioni solo in mischia e guardie più prudenti nei percorsi

Autore: Codex
Tipo: Correzione / Gameplay / IA
Stato: Attuale

### Richiesta e scelte

Impedire gli attacchi di opportunità con l'arma a distanza impugnata e correggere le guardie che sottovalutano il rischio di subirli. Ispezionati i grafi attuali tramite Unreal MCP: la previsione si fermava al movimento normale, la penalità piatta poteva essere superata dal punteggio di un bersaglio fragile e veniva valutato solo il percorso più corto per quel bersaglio. Inoltre StartTurn ripristinava la mischia per tutte le unità, rendendo impossibile conservare la balestra durante i turni nemici.

- Il blocco dipende dall'arma attualmente impugnata dalla singola unità, non dal semplice possesso di una balestra nello slot. Nessun cambio automatico dallo stocco alla balestra o viceversa per reagire. La risorsa reazione resta disponibile se il tiro d'opportunità è impedito dall'arma a distanza.
- L'arma scelta resta in mano durante i turni altrui; all'inizio del proprio nuovo turno si torna alla mischia, conservando questa parte del comportamento precedente. La modifica sostituisce il reset di tutte le armi a ogni passaggio di turno descritto nelle voci 037–038.
- Le guardie danno priorità agli approcci sicuri, anche contro un bersaglio più sano o con un punto d'arrivo leggermente più lontano. Se tutti provocano, usano Disimpegno rinunciando agli attacchi; con azione già spesa terminano il turno. Questa scelta sostituisce la penalità di 60 e l'eccezione del bersaglio gravemente ferito della voce 036. Conservato il ripiegamento delle guardie a pochi HP.

### Modifiche

- `BP_CombatController`: nuova funzione pura `CanOpportunityReact(Index)`, comune a `CheckOpportunity`, alla previsione e al controllo iniziale di `OpportunityAttack`. Richiede indice e unità validi, HP positivi, unità non sconfitta, reazione disponibile e `RangedPresentationActive=false`. I manichini mantengono il proprio attacco in mischia senza richiedere una nuova mesh di arma. Reazione, animazione, arresto e danni vengono avviati soltanto dopo il controllo.
- `StartTurn` aggiorna la presentazione da mischia solo per l'unità attiva, lasciando intatta quella delle altre unità. Il `RangedMode` del controller riparte spento per il nuovo turno, mentre la scelta fuori turno è conservata sull'unità.
- Nuova `ProvokesOpportunityWithinBudget(BudgetMeters, PathPoints, ExtraClearance)`: controllo geometrico dei segmenti in piano, con ultimo segmento tagliato al budget. Rileva attraversamento completo di una zona minacciata anche all'interno dello stesso segmento; elimina la dipendenza dai campioni ogni 25 cm e dalla precedente tolleranza di ingresso di 15 cm. Esclude unità sconfitte, reazioni spese e armi a distanza, oltre a Disimpegno e movimento da nascosti già esclusi prima. Portata effettiva invariata a 150,5 cm.
- `ProvokesOpportunity` diventa l'adattatore per l'anteprima: budget residuo reale e margine zero. `AIMovementBudget` considera anche lo Scatto quando il candidato richiederebbe movimento aggiuntivo e l'azione è libera.
- Nuova `FindAIAttackPlan`: stessi 24 candidati in portata e controlli NavMesh del giocatore, con priorità sicurezza e poi costo. Le chiamate dell'IA e il confronto tra bersagli in `PlanAITurn` usano il budget previsto e un margine di 20 cm sul passaggio accanto alla zona minacciata, per evitare percorsi sicuri solo per pochi millimetri. `FindAttackPlan` e le chiamate di clic/anteprima del giocatore sono rimaste identiche alla versione precedente.
- `PlanAITurn`: conserva il punteggio HP/probabilità di colpire + 2 per metro + 60 se oltre il movimento normale, ma lo applica solo a parità di rischio. Mantiene Scatto sui percorsi sicuri; nei percorsi inevitabilmente minacciati consuma l'azione per Disimpegno, azzera gli attacchi e muove entro il budget normale. Nessuna combinazione Disimpegno + Scatto con una sola azione. Se l'azione è già spesa, non inizia il percorso rischioso e chiude il turno.
- `BP_CombatHUD`: nell'ordine dei turni distingue `Reazione`, `Reazione usata` e `Reazione bloccata`, usando lo stesso controllo del gameplay. Guida corrente e costituzione aggiornate.
- Nessuna modifica a statistiche, mesh, animazioni, NavMesh, mappa o sorgenti. Una funzione temporanea `Validation039` ha preparato gli stati dei test in PIE senza esporre come modificabili le variabili di gameplay; eliminata prima del salvataggio finale. Nessun asset o funzione di test residua. Nessun commit/push.

### Verifiche

- Riletti tutti i rami modificati. Confronto DSL prima/dopo: modificati soltanto CheckOpportunity, OpportunityAttack, PlanAITurn, ProvokesOpportunity e StartTurn, aggiunte le quattro funzioni previste; nessuna voce precedente rimossa. `FindAttackPlan` del giocatore verificata identica. HUD modificato nel solo testo di stato della reazione.
- Controller e HUD compilati con avvisi come errori, salvati e ricaricati dal disco, poi ricompilati. La ricarica HUD inizialmente bloccata da un salvataggio in corso è stata ripetuta con successo. Verificata l'assenza di Validation039 dopo la rimozione. Avviato ancora PIE con gli asset finali ricaricati: nessuna ricompilazione richiesta e HUD corretto.
- Fixture in PIE, senza modificare le schede persistenti: Ezio con balestra, guardia inizialmente a 1,4 m che si allontana. Nessun attacco, HP invariati, reazione intatta e balestra ancora impugnata durante il turno della guardia. Anche la chiamata diretta a OpportunityAttack viene respinta senza feedback o consumo. Con lo stocco, lo stesso movimento provoca: reazione consumata, guardia 58→46 con d20 forzato a 15, arresto intorno a 150,5 cm e ripresa del percorso dopo il feedback. Reazione della guardia contro Ezio ancora funzionante, con consumo anche sul mancato forzato a 1.
- Geometria della previsione: attraversamento che provoca solo dopo i 9 m restituisce falso con budget 9 e vero con 18; arrivo dentro la portata senza uscita non provoca; uscita nel segmento finale tagliato al budget rilevata; budget zero e passaggio a 160 cm con margine zero non provocano. Reattore con arma a distanza, HP zero o reazione spesa ignorato. I test della geometria iniziali precedono l'aggiunta del margine IA; il margine zero conserva lo stesso calcolo e i casi di Scatto sono stati riprovati con la versione finale.
- IA, guardia adiacente a Nephilim con Ezio a 13 HP più lontano: sceglie Nephilim senza abbandonarne la portata. Con Nephilim nascosto come solo reattore lungo il percorso e Ezio come unico bersaglio, sceglie Disimpegno; movimento fino in portata, zero attacchi, HP invariati e reazione di Nephilim intatta. Con azione già spesa nello stesso assetto chiude il turno, posizione invariata e velocità zero. Quando il solo reattore ha la balestra, avanza senza consumare Disimpegno.
- Caso riprodotto di Scatto: percorso più corto 15,52 m, sicuro nei primi 9 ma provocante entro 18. Il nuovo piano sceglie un altro punto in portata: circa 15,99 m, sicuro anche con margine IA di 20 cm. Eseguito realmente in PIE con budget 18 m: la guardia arriva al nuovo punto e passa il turno, HP invariati e reazione di Nephilim ancora disponibile. Con reazione già spesa l'IA continua a poter usare Scatto senza considerare quella minaccia.
- Input reale F e Spazio: balestra conservata entrando nel turno di Nephilim, `CanOpportunityReact(Ezio)=false` e reazione non consumata; ispezione visiva dell'HUD con `Reazione bloccata`. Dopo rimozione della funzione di test e ricarica del controller, ripetuto su iniziativa casuale: turno di Ezio→Guardia 1 con balestra ancora attiva e reazione bloccata, poi round 2, nuovo turno di Ezio in mischia con reazione utilizzabile. Default ForcedD20 verificato a 0; le forzature runtime dei test ripristinate a 0 prima della chiusura.
- Durante authoring alcuni tentativi di modifica delle firme sono stati respinti transazionalmente per parametri array read-only e pin ricostruiti; l'approccio finale usa una funzione IA separata e copie locali dei punti del percorso. Tentativi di impostare direttamente variabili non modificabili sull'istanza sono stati rifiutati: usata la funzione temporanea Blueprint, poi rimossa. Gli errori di authoring restano nel log; nessun errore Blueprint runtime rilevato nelle sessioni finali. Gli avvisi di ricaricamento riguardano vecchi oggetti transitori di binding degli input; F e Spazio riprovati dopo la ricarica.
- Non ripetuta l'intera suite D&D né una partita fino a vittoria/sconfitta, e non eseguita una build packaged. Il controllo dei percorsi copre i candidati NavMesh valutati, senza introdurre un pianificatore generale di deviazioni attorno alle aree minacciate. PIE fermato al termine.

## 040 — 2026-11-22 — Arma mantenuta all'inizio del turno e arena più varia

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto che l'arma scelta non torni alla mischia all'inizio del proprio turno: chi aveva la balestra ricomincia con la balestra. Sostituisce il ripristino della mischia introdotto da Codex nella voce 039; la reazione resta bloccata finché si impugna la balestra, come in 039. L'utente ha anche chiesto un'arena più varia, da preparare prima della suite di regressione per provare le coperture.

### Modifiche

- `BP_CombatController.StartTurn`: rimossi l'azzeramento di `RangedMode` e il ripristino della presentazione da mischia. Per gli alleati `RangedMode` = oggetto a distanza equipaggiato, `RangedLong` > 0 e `RangedPresentationActive` dell'unità; poi `SetRangedPresentation(unit, RangedMode)`. Le guardie ricevono sempre `false` (vedi 043).
- Livello `Lvl_CombatPrototype`, cartella `CombatPrototype/Arena`: sei nuovi StaticMeshActor (cubo dell'Engine, materiali di prototipo esistenti), salvati come pacchetti esterni di World Partition. Rovine a nord: `Arena_NorthRuinWall` 4 × 0,4 m, alto 1,1 m, a (0; 5,6 m); colonne `Arena_NorthPillarW/E` 0,6 × 0,6 × 2,3 m a x ±2,3 m. A sud: casse `Arena_SouthCrateW/E` 1 × 1 × 0,9 m a (±2,6; −5,6 m) e colonna `Arena_SouthPillar` a (0; −6 m). Posizioni iniziali e muri esistenti invariati.
- `CombatPrototype.md` e `CONSTITUTION.md` aggiornati (persistenza dell'arma, arena).

### Verifiche

- PIE: con F attivo a fine turno, al turno successivo di Ezio `RangedMode` e presentazione restano veri; con F spento riparte in mischia. Con la balestra, `CanOpportunityReact(Ezio)=false`.
- Griglie di `CoverBonus` attorno alle nuove geometrie: a nord frequente +5 vicino alle colonne e totale dietro le colonne, +2 dietro il muretto; a sud +2 e totale dietro la colonna. Percorsi NavMesh verso il retro delle rovine (circa 8,3 m) e verso sud validi; un primo tentativo restituiva nessun percorso perché il punto di partenza era dentro l'ostacolo di navigazione di Nephilim, ripetuto da altri punti.
- Non verificato con il giocatore il bilanciamento dell'arena: le posizioni sono una proposta modificabile.

## 041 — 2026-11-22 — Suite di regressione con coperture reali e correzione dell'anteprima del tiro

Autore: Claude Code
Tipo: Verifica / Correzione
Stato: Attuale

### Richiesta e scelte

Suite di regressione completa richiesta dall'utente, eseguita dopo l'arena (040) per provare anche le coperture. La suite ha trovato un difetto, corretto qui.

### Modifiche

- `BP_CombatController.UpdatePreview`: con la balestra attiva il blocco finale dell'anteprima di mischia sovrascriveva il testo `TIRO: ...` di `RangedPreview`. Il blocco è ora racchiuso in un controllo esplicito `if not PreviewRanged`. Una prima forma con `else` veniva normalizzata dall'editor DSL in un `elif`, spostando fuori le istruzioni finali; sostituita dal controllo esplicito.
- `CombatPrototype.md`: rettificata la descrizione dell'avviso `ATTACCO DI OPPORTUNITA!`, che riportava ancora il campionamento ogni 25 cm con 15 cm di margine sostituito nella voce 039.

### Verifiche

PIE, iniziativa reale, input reali (clic, hover, tasti) e `ForcedD20` dove serviva un esito deterministico:

- Ordine di iniziativa e schede caricate (HP, CA, velocità, attacchi, armi a distanza di Ezio e guardie).
- Movimento: anteprima `Percorso ~4.0 m`, spostamento effettivo 3,48 m, residuo 4,02 m, nessun movimento residuo.
- Balestra: anteprima `TIRO: Balestra leggera | distanza 7.7 m ... | Colpire 30% | copertura +5 CA` su una guardia all'angolo delle rovine; clic su una guardia dietro la colonna (copertura totale) rifiutato senza consumare l'azione; tiro reale `d20 15 + 7 = 22 contro CA 22 (copertura +5) - COLPITO`, Caricamento rispettato. Nascondersi rifiutato perché visto.
- Mischia di Nephilim con clic reale: avvicinamento a 149,1 cm, due attacchi con Attacco extra, terzo rifiutato; Recuperare energie; anteprima di ritirata con `ATTACCO DI OPPORTUNITA!` e attacco di opportunità effettivo della guardia, reazione consumata.
- Turni IA delle guardie: due attacchi, Scatto su percorso sicuro.
- Arma di Ezio mantenuta al turno successivo (040); critico con furtivo tramite alleato `dadi 12 + 4 + furtivo 6d6: 16 = 32`; Disimpegno come azione bonus; Scatto di Nephilim a 18 m.
- Vittoria: corpi visibili, senza collisione, armi nascoste; dopo la vittoria clic, Fine turno, F e T non producono effetti. Sconfitta in una nuova sessione PIE: `SCONFITTA - Ezio e Nephilim sono caduti.`, corpi visibili senza collisione.
- Log runtime: nessun `Blueprint Runtime Error`, `Accessed None` o accesso fuori dai limiti.
- Artefatto di prova non risolto: un clic sullo schermo verso la guardia dietro la colonna, con camera inclinata, colpisce la colonna invece della guardia; il caso è stato verificato chiamando il controllo della copertura.

## 042 — 2026-11-22 — Schivata prodigiosa di Ezio e Azione impetuosa di Nephilim

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha approvato Schivata prodigiosa (Ladro 5) e Azione impetuosa (Guerriero 5), escludendo Elusione perché di livello 7. Aiutare e Schivare restano rimandate. Schivata prodigiosa è automatica, senza conferma come in Baldur's Gate 3, e consuma la reazione. Azione impetuosa richiede l'azione già spesa, per non accumulare due azioni non usate.

### Modifiche

- `S_CombatSheet`: campi `UncannyDodge` (bool) e `ActionSurgeUses` (int). `DT_CombatSheets`: Ezio `UncannyDodge=true`, Nephilim `ActionSurgeUses=1`.
- `BP_CombatController`: array `UncannyDodge` e `ActionSurgeLeft` riempiti in `LoadSheets`; variabili `AppliedDamage` e `DodgedHit`.
- `ResolveAttack`: se il colpo va a segno e il bersaglio ha la Schivata, è vivo, ha la reazione e vede l'attaccante (`IsSeenBy`), il danno è dimezzato per difetto e la reazione consumata. HP, feedback e numero flottante (`SCHIVATA -N`) usano `AppliedDamage`; il riepilogo del tiro e lo stato lo segnalano.
- Funzioni `CanActionSurge` e `UseActionSurge`; tasto **T**. L'uso rende di nuovo disponibile l'azione, azzera `AttackUsed` e aggiunge gli attacchi di un'azione; testo `AZIONE IMPETUOSA`.
- `BP_CombatHUD`: pannello inferiore allargato da 860 a 1080 px; pulsante `AZIONE IMPETUOSA [T]` in una terza colonna (blu se utilizzabile, grigio altrimenti, assente senza usi) e hitbox `ActionSurge`. La soglia dei clic ignorati sopra il pannello passa da 880 a 1100 px in `ClickCommand` e `UpdatePreview`.

### Verifiche

- PIE: Azione impetuosa rifiutata prima dell'azione; dopo due attacchi concede altri 2 attacchi (4 colpi totali, il quinto rifiutato); seconda richiesta `non disponibile`.
- Schivata prodigiosa: con attaccante non visto danno pieno (6) e reazione intatta; con attaccante visto 7 → 3 e reazione consumata; colpo successivo nello stesso round a danno pieno.
- Immagine dell'HUD ispezionata: pulsante nella terza colonna, leggibile, nessuna sovrapposizione.
- Blueprint compilati con avvisi come errori, salvati, ricaricati dal disco e ricompilati (`BS_UP_TO_DATE`); righe della tabella rilette dopo il ricaricamento.

## 043 — 2026-11-22 — Balestra pesante delle guardie e tiro nell'IA

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha approvato una balestra pesante per le guardie, con un'IA che la consideri insieme alla copertura. Valori del Veterano del Manuale dei Mostri: +3, 1d10+1, 30/120 m. La mischia raggiungibile resta preferita (due attacchi a +5); il tiro sostituisce Scatto o Disimpegno quando la guardia non potrebbe attaccare in mischia in questo turno. Non esiste un modello di balestra pesante: si riusa quello della balestra di Ezio come segnaposto.

### Modifiche

- `DT_CombatSheets`, riga Guardia: `Balestra pesante`, +3, 1d10+1, gittata 30/120 m.
- Nuovi asset: `/Game/Items/Weapons/Crossbows/HeavyCrossbow/DA_HeavyCrossbow` (duplicato di `DA_HandCrossbow`, `Weapon.Crossbow.Heavy`, scala 0,4, impugnatura calibrata sul socket `hand_r` del manichino nella posa di mira: rotazione (9; −11,3; −17,9), offset nullo, `MuzzleOffset` (−94; 0; 5)); `/Game/CombatPrototype/Animations/AN_CombatAimCrossbow` (copia locale di `MF_Rifle_Idle_ADS`, che resta invariato); `/Game/CombatPrototype/BP_CombatUnit_Guard`, figlio di `BP_CombatUnit` con `InitialRangedItem` e `RangedAimPose`.
- `BP_CombatController.ReceiveBeginPlay`: le guardie nascono da `BP_CombatUnit_Guard`.
- Funzione `PlanAIRanged` → (Found, Target): fra gli alleati vivi non nascosti con `RangedCheck` valido, minimizza HP / probabilità di colpire (CA + copertura, probabilità al quadrato con svantaggio).
- `PlanAITurn`: se non sta ripiegando, ha l'azione, non ha alleati adiacenti, ha un oggetto a distanza e la mischia non è utile in questo turno (nessun bersaglio, approccio rischioso o bersaglio oltre il movimento normale), chiama `PlanAIRanged`; con un tiro valido usa `TryRangedAttack` e imposta `AIRanged`. `UpdateAI` chiude il turno dopo il feedback del tiro.
- `StartTurn` riporta le guardie alla mischia all'inizio del loro turno; fra un turno e l'altro tengono la balestra e quindi non reagiscono, come Ezio.

### Verifiche

- Impugnatura controllata in immagini laterale, dall'alto e frontale: balestra a due mani, puntata in avanti, senza compenetrazioni evidenti.
- PIE: Guardia 1 lontana, `nessun attacco in mischia possibile, tira con Balestra pesante`, `d20 15 + 3 = 18 contro CA 20 (copertura +2) - MANCATO`, dardo visibile; poi `CanOpportunityReact` falso e `Reazione bloccata` nell'HUD. Guardia 2 senza tiro valido (copertura totale) ripiega su Scatto. Nella suite 041 le guardie vicine hanno continuato ad attaccare in mischia.
- Riga della tabella, CDO di `BP_CombatUnit_Guard` e classe di spawn riletti dopo il ricaricamento.
- Non verificato: le guardie non si spostano per cercare una linea di tiro migliore; con molte partite casuali la frequenza del tiro rispetto a Scatto/Disimpegno non è stata misurata.

## 044 — 2026-11-22 — Dardo visibile per i tiri a distanza

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto un proiettile visibile, se realizzabile senza nuovi asset esterni. Sostituisce la linea di debug delle voci 034–037, visibile solo in editor e build di sviluppo.

### Modifiche

- `/Game/CombatPrototype/Materials/M_CombatBolt`: colore base marrone ed emissivo arancione.
- `/Game/CombatPrototype/BP_CombatBolt` (Actor): componente `BoltMesh` (cilindro dell'Engine, 60 × 6 cm, senza collisioni né ombra). Variabili `Shooter`, `Target`, `Hit`. Nasce nascosto; dopo 0,05 s, con la posa di mira già applicata, parte dalla punta dell'arma (`GetRangedMuzzleLocation`) e vola in 0,2 s, in sincronia con l'impatto a 0,22 s. Colpo: termina sul bersaglio a +30 cm; mancato: passa 70 cm di lato e prosegue 2,5 m. Poi si distrugge.
- `BP_CombatController.TryRangedAttack`: rimosso `DrawDebugLine`; dopo `RollAttack` genera il dardo e ne imposta tiratore, bersaglio ed esito. Vale per Ezio e per le guardie.

### Verifiche

- PIE con dilatazione del tempo 0,05: dardo alla bocca dell'arma, poi in volo verso il bersaglio con orientamento coerente (yaw −177°, pitch 4,4°); su un mancato passa di lato; nessun dardo rimasto dopo il volo. Immagini del viewport e ravvicinate ispezionate; dopo l'ispezione il dardo è stato ingrandito da 50 × 4 a 60 × 6 cm per leggibilità, senza ripetere la cattura a quella misura.
- Blueprint compilato con avvisi come errori, salvato, ricaricato e ricompilato.

## 045 — 2026-11-22 — Build pacchettizzata Win64 e flag Nanite della balestra

Autore: Claude Code
Tipo: Verifica / Correzione
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto di provare una build pacchettizzata dopo le voci 040–044. Il pacchetto è servito come verifica, non come consegna: la configurazione del progetto non è stata modificata (mappa iniziale e GameMode globali invariati). La mappa del prototipo è stata indicata solo nel comando di cook.

### Modifiche

- `/Game/Items/Weapons/Crossbows/HandCrossbow/Materials/M_HandCrossbow` (asset della voce 037): attivato il flag d'uso `Used with Nanite`, già presente su `M_Longsword` e `M_Rapier`. Senza il flag, nel gioco pacchettizzato `SM_HandCrossbow` (mesh Nanite) usava il materiale di default, segnalato dal log runtime. Riguarda la balestra di Ezio e la balestra pesante delle guardie, che usa la stessa mesh. Materiale ricompilato e salvato.

### Verifiche

- `RunUAT BuildCookRun` Win64 Development (cook delle mappe `Lvl_TopDown` e `Lvl_CombatPrototype`, stage, pak), motore UE 5.9 installato: `BUILD SUCCESSFUL` in circa 4 minuti; cook con 0 errori e 0 avvisi, compreso l'avviso additivo di `AN_CombatHit` temuto nella voce 039, che non è comparso.
- Avvio dell'eseguibile con `/Game/CombatPrototype/Lvl_CombatPrototype`: mappa caricata, iniziativa tirata, HUD, coni di vista, turno automatico delle guardie avviato. Unico avviso pertinente: il materiale della balestra senza flag Nanite, corretto sopra.
- Secondo pacchetto dopo la correzione: cook e stage completati e avviso del materiale scomparso nel log runtime. La copia finale in una cartella di archivio temporanea è fallita perché una DLL era bloccata da un'istanza del primo avvio rimasta aperta: chiudere il launcher non chiude `UnrealGame.exe`. Istanze chiuse e archivio incoerente eliminato. La build valida è quella in `Saved/StagedBuilds/Windows/` (cartella ignorata da Git).
- Avvio pulito a istanza singola, 1280 × 720, dopo 20 s: arena con rovine e casse della voce 040, Ezio e Nephilim con le armi da mischia, guardie, coni e HUD visibili; nessun errore Blueprint runtime nel log. Una prima cattura a 1600 × 900 nei primi frame mostrava solo il cielo. Era avvenuta con altre istanze aperte e non si è ripetuta con l'istanza singola.
- Non provati nella build: partita completa, input del mouse, tiro della balestra in gioco (quindi il materiale corretto non è stato osservato a schermo, solo l'assenza dell'avviso) e prestazioni. A 1280 × 720 il pannello HUD di 1080 px a dimensione fissa occupa gran parte della metà inferiore: l'HUD non si adatta alla risoluzione.
- La cartella `Build/` nella radice del progetto non è tracciata da Git ed era già presente all'inizio della sessione: non è stata modificata intenzionalmente in questo intervento.

## 046 — 2026-11-22 — Alleati a terra, tiri contro la morte e Aiutare come in Baldur's Gate 3

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto di seguire Baldur's Gate 3 invece di Aiutare e Schivare di 5e: Schivare non esiste in BG3, mentre Aiutare rialza un alleato a terra. Serve quindi lo stato a terra con i tiri contro la morte di 5e, che BG3 adotta. Le guardie, come creature comuni, muoiono a 0 HP. La sconfitta resta "entrambi gli alleati a 0 HP", cioè tutti a terra come in BG3.

### Modifiche

- `BP_CombatController`: array `Downed`, `Stable`, `DeathSuccess`, `DeathFail` (inizializzati in `LoadSheets`) e variabile `DownedTurn`. Funzioni `DeathSave`, `ReviveUnit`, `UseHelp`, `CanHelp`, `HasDownedAlly`, `DownLabel`; evento tasto **H**.
- `ResolveAttack` mette a terra l'alleato a 0 HP; `EndTurn` non salta più gli alleati a terra non stabili; `StartTurn` chiama `DeathSave`; il tick chiude il turno a terra dopo il feedback. Messaggio di sconfitta: "Ezio e Nephilim sono a terra".
- `DeathSave` blocca il movimento del corpo prima del tiro: nella prima prova il `Possess` dell'unità a terra, senza collisione, la faceva cadere attraverso il pavimento. Una prima scrittura del grafo era stata normalizzata dall'editor DSL portando il blocco dell'esito fuori dal ramo del 20 naturale; riscritta con un controllo esplicito `Die != 20` e riletta.
- `BP_CombatUnit`: funzione `Revive`.
- `BP_CombatHUD`: pulsante `AIUTARE [H]` nella terza colonna, verde se utilizzabile; etichetta sopra il corpo da `DownLabel`; testo `A TERRA: TIRO CONTRO LA MORTE` durante il turno a terra; hitbox `Help`.
- `CombatPrototype.md` e `CONSTITUTION.md` aggiornati.

### Verifiche

PIE con l'ordine Ezio → Nephilim, turni naturali e `ForcedD20` (10 durante i turni delle guardie, che così mancano Ezio):

- Nephilim a 0 HP: a terra, senza collisione, scontro non concluso, etichetta `A TERRA  TS 0 ok / 0 ko`, Ezio vede l'alleato a terra.
- 20 naturale: 1 HP, in piedi, collisione e Animation Blueprint ripristinati, turno utilizzabile (`CanAct` vero, 9 m), nessuna chiusura automatica.
- Successo (12): 1/3, chiusura automatica del turno e passaggio alla guardia. Corpo fermo alla stessa quota durante il proprio turno dopo la correzione; immagine ispezionata.
- Aiutare: rifiutato a 6 m con messaggio, accettato a 1,2 m (1 HP, azione `Aiutare` consumata, attacchi azzerati); un secondo uso risponde che non c'è nessun alleato a terra.
- Tre successi: stabile, etichetta `A TERRA (stabile)`, turno saltato; Aiutare funziona anche dallo stato stabile.
- 1 naturale (due fallimenti) più un fallimento: morto, turno saltato, Aiutare non più disponibile, etichetta `KO`.
- Nessun errore Blueprint runtime nel log. Blueprint compilati con avvisi come errori, salvati, ricaricati dal disco e ricompilati.
- Non verificati: sconfitta con entrambi gli alleati a terra a partire da questo stato (la condizione su 0 HP è invariata e già provata nella voce 041), danni a un alleato a terra (non previsti dall'IA).

## 047 — 2026-11-22 — HUD adattivo, barra dell'iniziativa e registro di combattimento

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto di rifare l'HUD con un registro e una barra dell'iniziativa, prima di Spinta, Salto, tiri salvezza e condizioni. Il pannello della voce 042 aveva misure fisse in pixel, un elenco dei turni dentro il pannello e una zona morta per i clic di 1100 × 280 px. Sostituiti con una disposizione in stile Baldur's Gate 3: barra dei turni in alto al centro, azioni in basso a sinistra, registro in basso a destra, tutto scalato in base al viewport. L'HUD resta su Canvas in Blueprint; nessun widget UMG, per non cambiare l'architettura del prototipo.

### Modifiche

- `BP_CombatHUD`: variabili di layout (`UIScale`, `Panel*`, `Log*`, `Bar*`, `TopY`) e funzioni `ComputeLayout`, `DrawButton`, `DrawActionPanel`, `DrawInitiativeBar`, `DrawCombatLog`, `IsPointOverUI`. `ReceiveDrawHUD` riscritto: calcola il layout, disegna gli elementi di prima (coni, unità, percorso, mira, limite, riquadro del tiro) e poi barra, registro e pannello. `DrawPathPreview` e `DrawRollLog` spostati sotto la barra e scalati. Hitbox `Log` in `ReceiveHitBoxClick`.
- `BP_CombatController`: `CombatLog` (array di stringhe, massimo 80 righe), `LastLogged`, `LastActionName`, `LastBonusName`, `EndLogged`, `HideLog`; funzioni `AddLog`, `ToggleLog`, `UnitTag`; tasto **L**. Il tick registra ogni nuovo `RollText`, le azioni e azioni bonus nuove e l'esito finale; `BeginPlay` registra l'iniziativa e `StartTurn` l'intestazione del turno. `ClickCommand` e `UpdatePreview` usano `IsPointOverUI` invece della zona fissa. `DownLabel` mostra `MORTO` per un alleato morto invece di `KO`.
- `CombatPrototype.md` aggiornato (comandi, sezione Anteprima e HUD, tabella degli asset).

### Verifiche

- `BP_CombatHUD` e `BP_CombatController` compilati con avvisi come errori, salvati, ricaricati dal disco e ricompilati; grafi modificati riletti.
- PIE con viewport di 1926 × 1216 (scala 1,13): immagine ispezionata, con barra, anteprima sotto la barra, pannello, griglia dei pulsanti e registro leggibili e senza sovrapposizioni.
- Clic sul pannello e sul registro: l'unità non si muove. Clic sul pulsante Scatto: movimento da 7,5 a 15 m con Azione scaltra. **L** nasconde e rimostra il registro. Anteprima del percorso sul terreno ancora attiva.
- Registro dopo due round: iniziativa, intestazioni dei turni e `Ezio: azione bonus Scatto`. Nessun errore Blueprint runtime nel log.
- Non verificati: l'aspetto a 1280 × 720 o in finestra piccola (la scala minima 0,75 è calcolata, ma non vista in immagine); righe di attacco nel registro in questa sessione (le guardie non hanno attaccato nelle prove brevi; la registrazione usa lo stesso `RollText` già mostrato nel riquadro del tiro); build pacchettizzata.

## 048 — 2026-11-22 — Spinta e Salto

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto Spinta e Salto dopo l'HUD.

- **Spinta:** segue 5e. Sostituisce un attacco, con prova contrapposta di Atletica contro la migliore fra Atletica e Acrobazia del bersaglio, e spinge di 1,5 m. L'alternativa di 5e, buttare a terra, è rinviata al blocco delle condizioni.
- **Salto:** segue Baldur's Gate 3, come il resto del prototipo: azione bonus, senza attacchi di opportunità. Per restare nelle regole 5e, la gittata è il salto in lungo con rincorsa (Forza × 0,3 m) e la distanza si paga in movimento. Ezio ha già Disimpegno come azione bonus; il Salto dà a Nephilim una via d'uscita simile, al prezzo dell'azione bonus.
- **Spostamento:** in Blueprint, con interpolazione nel tick. Il salto è un arco senza collisione, validato prima di partire; la spinta usa una corsa con collisione, che si ferma contro muri e unità.

### Modifiche

- `S_CombatSheet` / `DT_CombatSheets`: campi `AthleticsBonus`, `AcrobaticsBonus`, `JumpMeters` (Ezio 0/7/3, Nephilim 7/1/5,4, Guardia 5/1/4,8).
- `BP_CombatController`:
  - array `Athletics`, `Acrobatics`, `JumpMeters` letti in `LoadSheets`;
  - variabili `JumpMode`, `ShoveMode`, `Jump*`, `Shift*`;
  - funzioni `CanJump`, `CanShove`, `ToggleJump`, `ToggleShove`, `EvalJump`, `ArcPoint`, `LandingOccupied`, `JumpPreview`, `TryJump`, `StartShift`, `UpdateShift`, `TryShove`, `ShoveOdds`, `ActionOdds`; tasti **J** e **G**;
  - `ClickCommand`: in modalità Salto il clic chiama `TryJump`; in modalità Spinta il clic sul nemico usa il piano di mischia anche con la balestra;
  - `UpdatePendingAttack` sceglie fra `TryShove` e `TryAttack`;
  - `UpdatePreview` mostra probabilità e testo della spinta e chiama `JumpPreview`;
  - `StartTurn` azzera le modalità; il tick chiama `UpdateShift`.
- `BP_CombatHUD`: pulsanti `SALTO [J] - bonus` (colonna 2, riga 3) e `SPINTA [G]` (colonna 3, riga 1), dorati quando la modalità è attiva; hitbox `Jump` e `Shove`.
- `CombatPrototype.md` (comandi, tabella delle regole, sezione Spinta e Salto, pulsanti) e `CONSTITUTION.md` aggiornati.

### Verifiche

- Struttura, tabella e Blueprint salvati, ricaricati dal disco e ricompilati con avvisi come errori; rilette le funzioni nuove e i rami modificati di `ClickCommand`, `UpdatePendingAttack`, `UpdatePreview`, `LoadSheets`.
- PIE, con `ForcedD20` 10 per la Spinta e 1 nei turni delle guardie:
  - **Valori della scheda:** letti correttamente.
  - **Anteprima della Spinta:** `Atletica +7 contro +5, riesce al 57%`.
  - **Spinta di Nephilim con clic reale:** 17 contro 15, riuscita. Guardia spostata di 137 cm, fermata da un ostacolo; in campo aperto, in una seconda prova, esattamente 150 cm. Attacchi da 2 a 1, azione non esaurita, guardia di nuovo in modalità camminata.
  - **Spinta di Ezio:** 10 contro 15, fallita, nessuno spostamento. Registro e riquadro del tiro corretti.
  - **Salto di Ezio con clic reale:** l'anteprima mostra l'arco verde, immagine ispezionata. Ezio salta di 2,3 m allontanandosi da una guardia adiacente: nessun attacco di opportunità, reazioni e HP invariati, movimento da 7,5 a 5,16 m, azione bonus `Salto`.
  - **Dopo il salto:** il secondo salto viene rifiutato e la camminata successiva consuma il budget normalmente. Campionamento: a metà salto 137 cm di quota senza modalità di movimento, poi atterraggio a camminare.
  - **Rifiuti di `EvalJump`:** 4 m (oltre i 3 m di Ezio) e 0,3 m (troppo vicino).
  - Nessun errore Blueprint runtime nel log.
- Non verificati: rifiuto per ostacolo sulla traiettoria, per dislivello e su superficie non piana (la logica è stata riletta, non provata in PIE); salto su un blocco basso; immagine del salto a metà arco (la cattura è arrivata dopo l'atterraggio, la traiettoria è verificata solo dalle coordinate).

## 049 — 2026-11-22 — Tiri salvezza, prono, spaventato e manovre di Nephilim

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto tiri salvezza e condizioni base dopo Spinta e Salto. Nel prototipo nessuna capacità imponeva tiri salvezza; le guardie Veterano non ne hanno. Per avere una fonte reale e in stile Baldur's Gate 3, Nephilim (Guerriero 5, sottoclasse finora non definita) diventa Maestro di battaglia, con 4d8 superiorità e CD 15 (8 + competenza 3 + Forza 4). Le manovre scelte impongono due condizioni utili e leggibili:

- **Attacco sbilanciante:** tiro salvezza su Forza, se fallisce il bersaglio è prono.
- **Attacco minaccioso:** tiro salvezza su Saggezza, se fallisce il bersaglio è spaventato.

La Spinta riceve l'opzione "a terra" di 5e, rinviata nella voce 048. Le altre condizioni non hanno fonti nel prototipo e restano fuori. È una scelta di progetto presa in autonomia, come autorizzato dall'utente per questo blocco; è facile da cambiare nella scheda.

### Modifiche

- `S_CombatSheet` / `DT_CombatSheets`: campi `SaveStr`…`SaveCha`, `SuperiorityDice`, `SuperiorityDie`, `ManeuverDC` (valori in `CombatPrototype.md`).
- `BP_CombatUnit`:
  - variabile `IsProne` e funzione `SetProne`;
  - `PlayHitFeedback` e `PlayAttackFeedback`, a fine animazione, tornano alla posa prona se serve;
  - `Revive` azzera `IsProne`.
- `BP_CombatController`:
  - array `SaveBonus`, `Prone`, `FearSource`, `FearTurns`, `SuperiorityLeft`, `SuperiorityDie`, `ManeuverDC`; variabili `ManeuverMode`, `ShoveProne`, `LastSaveText`;
  - funzioni `AbilityName`, `SavingThrow`, `IsProne`, `IsFrightened`, `CondAdv`, `CondDis`, `ApplyProne`, `ManeuverLine`, `ManeuverOnHit`, `ToggleManeuver`; tasti **B** e **M**;
  - `ToggleShove` riscritta con il ciclo spingi → a terra → annulla; `ActionOdds` e `UnitTag` riscritte;
  - modifiche a `RollAttack`, `AttackOdds`, `TryAttack`, `TryShove`, `ShoveOdds`, `ToggleJump`, `StartTurn` (rialzarsi, azzeramento modalità), `EndTurn` (durata della paura), `ResolveAttack` (azzeramento condizioni a 0 HP) e `LoadSheets`.
- `BP_CombatHUD`: pulsanti `SBILANCIARE [B] (n)` e `MINACCIARE [M] (n)` nella quarta colonna; etichetta `SPINTA: SPINGI` / `SPINTA: A TERRA`; hitbox `Trip` e `Menace`.
- `CombatPrototype.md` e `CONSTITUTION.md` aggiornati.

### Verifiche

- Struttura, tabella e Blueprint salvati, ricaricati dal disco e ricompilati con avvisi come errori; riletti `RollAttack`, `StartTurn`, `EndTurn`, `ManeuverOnHit`, `TryShove`, `SavingThrow`, `SetProne` e `PlayHitFeedback`.
- PIE con clic reali e `ForcedD20` 10 per Nephilim e 1 nei turni delle guardie:
  - **Valori della scheda:** `SaveBonus` e superiorità letti correttamente.
  - **Attacco sbilanciante:** l'anteprima mostra `Sbilanciare: +1d8, TS Forza CD 15, cade prono al 55%`. Il colpo va a segno (17 contro CA 17), +3 di dado, TS Forza 13 contro 15 fallito: guardia prona, dadi superiorità da 4 a 3, modello in animazione singola.
  - **Anteprima contro il prono:** `Colpire 80% (vantaggio)`. `CondAdv` in mischia, `CondDis` a distanza contro il prono e `CondDis` per l'attaccante prono risultano tutti veri.
  - **Attacco minaccioso:** tiro con vantaggio (10, 10), TS Saggezza 10 contro 15 fallito, guardia spaventata (`FearTurns` 2). Barra dell'iniziativa `HP 33/58 PRONO SPAVENTATO`.
  - **Spinta a terra:** con Azione impetuosa, G G, anteprima `SPINTA A TERRA: ... 57%`, 17 contro 15: seconda guardia prona senza spostamento.
  - **Turni delle guardie:** entrambe si rialzano a inizio turno (registro: `si rialza dalla posizione prona`, animazione di nuovo Animation Blueprint). La guardia spaventata attacca `con svantaggio (1, 1)`.
  - **Durata della paura:** al turno successivo di Nephilim la paura è ancora attiva (`FearTurns` 1); termina alla fine di quel turno (`FearSource` −1).
  - Nessun errore Blueprint runtime nel log. Immagini ispezionate.
- Limite visivo osservato: la posa prona delle guardie è quella china della clip `AN_CombatDeath` del template, già segnalata per i corpi; la posa distesa si vede solo con le animazioni di Ezio e Nephilim, che però nessuna fonte rende proni.
- Non verificati: critico con manovra (raddoppio del dado), tiro salvezza riuscito con la condizione non applicata (la logica è stata riletta), attacco di un alleato prono, build pacchettizzata.

## 050 — 2026-11-23 — Animazione di salto di Nephilim

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha segnalato di aver già preparato le animazioni per il salto. Dei due personaggi, solo Nephilim ha una clip importata: `A_Nephilim_Jump_Over_Obstacle_2` (sorgente `SourceArt/Characters/Nephilim/..._Jump_Over_Obstacle_2.fbx`). La clip di Ezio `Jump_Over_Obstacle_2` esiste solo fra le sorgenti V1 (`SourceArt/Characters/Ezio/`); la sua copia importata era stata eliminata con le clip V1 (voce precedente, riga "Eliminate tramite l'editor le nove clip V1"). La costituzione ammette per Ezio solo le sorgenti in `v2/`, dove il salto non c'è: Ezio resta senza animazione finché non arriva una sorgente v2. La clip di Nephilim è sul posto (radice ferma, bacino che si sposta di pochi centimetri), quindi è compatibile con l'arco che già muove l'attore; non sono state cambiate le impostazioni dell'asset.

### Modifiche

- `BP_CombatUnit`: variabile `JumpAnim` (AnimSequence) e funzioni `PlayJump(Duration)`, che riproduce la clip con velocità lunghezza / durata dell'arco, ed `EndJump`, che torna all'Animation Blueprint o alla posa prona. Senza clip non fanno nulla.
- `BP_CombatUnit_Nephilim`: `JumpAnim` = `A_Nephilim_Jump_Over_Obstacle_2`.
- `BP_CombatController`: `TryJump` chiama `PlayJump`; `UpdateShift`, alla fine di uno spostamento senza collisione (il salto), chiama `EndJump`.
- `CombatPrototype.md` aggiornato. Sostituisce il limite "nessuna animazione di salto" della voce 048 per Nephilim.

### Verifiche

- Blueprint compilati con avvisi come errori, salvati, ricaricati dal disco e ricompilati; rilette le chiamate in `TryJump` e `UpdateShift`; dopo il ricaricamento `JumpAnim` di Nephilim punta ancora alla clip.
- PIE: salto di Nephilim di 4 m (durata 0,9 s). Durante l'arco animazione singola, a 229 cm di quota; dopo l'atterraggio Animation Blueprint, nessuno spostamento ancora attivo. Immagine a metà salto ispezionata: posa di salto in aria. Nessun errore Blueprint runtime nel log.
- Verificato anche, nella stessa prova, il rifiuto di un salto per ostacolo sulla traiettoria (`un ostacolo blocca la traiettoria`), non provato nella voce 048.
- Non verificati: salto di Ezio con animazione (manca la clip v2); build pacchettizzata.

## 051 — 2026-11-23 — Rimozione delle sorgenti V1 di Ezio

Autore: Claude Code
Tipo: Documentazione / Pulizia sorgenti
Stato: Attuale

### Richiesta e scelte

L'utente ha confermato che la V1 di Ezio non si usa più e ha chiesto di cancellarla, usando solo la v2. Prima della cancellazione è stato verificato che nessun asset in `/Game/Characters/Ezio` la usi.

### Modifiche

- Cancellati da `SourceArt/Characters/Ezio/` tutti gli elementi fuori da `v2/`: 20 voci, cioè 23 file tracciati da git. Sono la mesh `..._character_mixamo.fbx` con la cartella `.fbm`, 4 texture PNG e 14 FBX di animazione V1, compreso `Jump_Over_Obstacle_2`. `v2/` non è stata toccata.
- I file sono stati aggiunti nel commit `e3d8162`: restano recuperabili dalla cronologia git. La cancellazione non è stata registrata in un commit.
- `CONSTITUTION.md` e `CombatPrototype.md` aggiornati.

### Verifiche

- Prima della cancellazione: i dati d'importazione di tutti gli asset di `/Game/Characters/Ezio` puntano a `SourceArt/Characters/Ezio/v2/`. Riguarda la mesh, le texture e le 14 animazioni; materiale, scheletro, Physics Asset, Animation Blueprint e blend space non hanno sorgente esterna.
- Dopo la cancellazione: in `SourceArt/Characters/Ezio/` resta solo `v2/`; `git status` mostra le 23 cancellazioni.
- Non sono stati toccati asset Unreal; nessuna prova PIE necessaria.
- Il salto di Ezio resta senza animazione finché non arriva una sorgente v2 (voce 050).

## 052 — 2026-11-23 — Animazione di salto di Ezio

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha messo in `Content/` una cartella `Meshy_AI_Wily_Halfling_Wanderer_20261115_animated_mixamo_without_skin_Jump_Over_Obstacle_2`. La cartella contiene l'FBX del salto di Ezio e quattro texture. L'utente ha chiesto di importare la clip, applicarla al salto e cancellare la cartella. Le sorgenti non devono stare sotto `Content/`, e la costituzione vuole quelle di Ezio in `v2/`: i file sono quindi stati spostati in `SourceArt/Characters/Ezio/v2/Jump/` invece di essere eliminati, come le altre sorgenti v2 (`Death/`, `HitReaction/`, `ThrustSlash/`). La cartella in `Content/` non esiste più.

### Modifiche

- Importata `/Game/Characters/Ezio/Animations/A_Ezio_Jump`: solo animazione su `SK_Ezio_Skeleton`, con la stessa pipeline Interchange delle altre clip di Ezio; nessuna mesh, materiale o texture creati. 0,87 s, radice ferma: compatibile con l'arco che muove l'attore.
- `BP_CombatUnit_Ezio`: `JumpAnim` = `A_Ezio_Jump`. Usa `PlayJump` / `EndJump` della voce 050.
- `CombatPrototype.md` aggiornato. Sostituisce il limite "Ezio senza animazione di salto" delle voci 050 e 051.

### Verifiche

- Dopo l'importazione non c'erano asset estranei in `/Game/Characters/Ezio` né nella radice di `/Game`.
- `A_Ezio_Jump` e `BP_CombatUnit_Ezio` salvati, ricaricati dal disco; Blueprint ricompilato con avvisi come errori. Dopo il ricaricamento `JumpAnim` punta alla clip.
- PIE: salto di Ezio di 2,8 m (durata 0,78 s, movimento da 7,5 a 4,7 m). Durante l'arco animazione singola, a 223 cm di quota; dopo l'atterraggio Animation Blueprint. Immagine a metà salto ispezionata: Ezio raccolto in aria. Nessun errore Blueprint runtime nel log.

## 053 — 2026-11-23 — Salto orientato verso la destinazione e clip sul posto

Autore: Claude Code
Tipo: Correzione
Stato: Attuale

### Richiesta e scelte

L'utente ha segnalato due difetti del salto delle voci 050 e 052:

1. L'animazione partiva con l'orientamento iniziale del personaggio: chi guardava a nord saltava verso est restando rivolto a nord.
2. Il personaggio atterrava oltre il punto d'arrivo e poi veniva come teletrasportato indietro.

Causa del secondo difetto: le clip Mixamo `Jump_Over_Obstacle_2` non sono sul posto. L'osso radice è fermo, ma il bacino (`Hips`) avanza in spazio componente: 171 cm per Ezio, 340 cm per Nephilim. Questo spostamento si sommava all'arco che già muove l'attore. Al ritorno all'Animation Blueprint il corpo tornava di scatto sull'attore. La misura precedente (voce 050, "bacino che si sposta di pochi centimetri") leggeva lo spazio locale dell'osso: con la scala 0,01 dell'armatura Mixamo quei valori sono metri. La valutazione era quindi errata.

Si conserva l'arco validato (atterraggio libero e traiettoria verificati prima di partire). L'animazione è stata resa sul posto, invece di passare al root motion, che non avrebbe garantito il punto di arrivo calcolato. Gli originali importati restano intatti e reimportabili; le versioni usate sono copie.

### Modifiche

- Nuove clip `/Game/Characters/Ezio/Animations/A_Ezio_Jump_InPlace` e `/Game/Characters/Nephilim/Animations/A_Nephilim_Jump_InPlace`, duplicate dagli originali. Sulla traccia `Hips` (27 chiavi) l'asse locale dell'avanzamento è fissato al valore del primo fotogramma; rotazioni, scala e alzata verticale restano invariate. Modifica eseguita con `AnimSequencerController.set_bone_track_keys`, cioè tramite le API dell'editor, come strumento di authoring.
- `BP_CombatUnit_Ezio` e `BP_CombatUnit_Nephilim`: `JumpAnim` punta alle copie sul posto.
- `BP_CombatController.TryJump`: prima di `StartShift` imposta la rotazione dell'unità attiva verso `JumpDest`. Usa `MakeRotFromZX` con Z verso l'alto, quindi solo yaw. La spinta non è toccata.
- `CombatPrototype.md` aggiornato.
- Sostituisce l'uso diretto di `A_Nephilim_Jump_Over_Obstacle_2` (voce 050) e `A_Ezio_Jump` (voce 052). Rettifica la descrizione "sul posto" data in quelle voci.

### Verifiche

- **Clip, in spazio componente:**
  - Prima: il bacino avanza da 1 a 171 cm (Ezio) e da 3 a 340 cm (Nephilim).
  - Dopo: il bacino resta a 1 cm (Ezio) e a 3 cm (Nephilim) per tutta la clip. L'altezza è invariata (Ezio 50→71→50 cm, Nephilim 103→145→103 cm).
- **Salvataggio:** clip, unità e controller salvati, ricaricati dal disco e ricompilati con avvisi come errori. Rilette la rotazione in `TryJump` e le assegnazioni di `JumpAnim`.
- **PIE, orientamento:** Ezio rivolto a yaw 0 salta verso −90° e Nephilim rivolto a 180° salta verso 90°. Dopo `TryJump` e dopo l'atterraggio lo yaw coincide con la direzione del salto. La chiamata ruota quindi l'unità, non il controller.
- **PIE, atterraggio senza scatto:** il bacino segue l'attore lungo l'arco. Dopo l'atterraggio resta fermo sopra il punto d'arrivo per tutto il resto del campionamento (Ezio −427 contro l'attore −430; Nephilim 540 contro 550), senza salti di posizione.
- **Immagini ispezionate:** Ezio in volo piegato verso la direzione del salto, a 223 cm di quota; entrambi a terra nel punto d'arrivo dopo il salto. Nessun errore Blueprint runtime nel log.
- **Limite:** il campionamento a passi di 0,05 s dello script è più lento del gioco, quindi pochi campioni cadono durante l'arco. La continuità all'atterraggio è verificata dai campioni successivi e dalle immagini, non fotogramma per fotogramma.

## 054 — 2026-11-26 — Guardie contro gli alleati a terra e Salto delle guardie

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale; l'esclusione della Spinta per l'IA è sostituita da 055

### Richiesta e scelte

L'utente ha accettato la proposta di proseguire con il consolidamento e con un'IA delle guardie più completa. Scelte:

- **Consolidamento:** il lavoro fino alla voce 053 era già nel commit `63a6128`. Restavano fuori da git solo la cartella `Build/` della build pacchettizzata (voce 045), ora esclusa da `.gitignore`, e il cambio di `EngineAssociation` in `RalyaLands.uproject` fatto dall'editor, lasciato com'è. Nessun commit eseguito.
- **Alleati a terra:** come in 5e e in Baldur's Gate 3, le guardie possono colpire un alleato a terra. Ogni colpo aggiunge 1 fallimento contro la morte, 2 se critico. L'attacco ha vantaggio e in mischia ogni colpo è critico. A distanza, vantaggio e svantaggio del prono si annullano. Un colpo con danno ≥ HP massimi uccide. Un alleato stabile torna instabile. Sostituisce il limite "nessuno attacca le unità a terra" della voce 046.
- **Scelta del bersaglio:** l'alleato a terra entra nel punteggio HP / probabilità con un valore fisso, `AIDownedScore` (60, regolabile anche sull'istanza nella mappa). Così compete con i bersagli in piedi invece di essere sempre il preferito. Le priorità di sicurezza della voce 039 restano invariate.
- **Salto delle guardie:** quando tutti gli approcci provocano un attacco di opportunità, la guardia prova un salto (azione bonus) prima di ripiegare sul tiro con la balestra, sul Disimpegno o sulla fine del turno. Il salto la porta fuori dalla portata degli altri nemici e più vicina al bersaglio, conservando l'azione per gli attacchi in mischia. Il salto viene preferito alla balestra solo se dopo l'atterraggio il bersaglio è raggiungibile a piedi: due attacchi a +5 valgono più di un tiro a +3.
- **Spinta non adottata dall'IA, per una scelta motivata:** con le schede attuali la guardia (Atletica +5) vince la prova contro Ezio e Nephilim (+7) circa il 38% delle volte. Sostituire un attacco con un tentativo di prono rende meno di un attacco normale anche contando gli attacchi successivi dell'altra guardia. Un'IA che spinge giocherebbe peggio; la scelta va rivista se cambiano le schede o se l'arena avrà bordi o pericoli.

### Modifiche

- `BP_CombatController`:
  - `ResolveAttack`: nuovo ramo per il bersaglio già a terra (fallimenti, stabilità, danno massiccio, morte, testi flottanti e riquadro del tiro), senza togliere HP né riprodurre la reazione al colpo.
  - `RollAttack`: critico automatico in mischia contro un alleato a terra. `CondAdv` e `CondDis`: vantaggio contro un alleato a terra, a distanza annullato dallo svantaggio.
  - `TryAttack` e `TryRangedAttack`: accettano un bersaglio a 0 HP se a terra (`TryShove` invariata).
  - `PlanAITurn` e `PlanAIRanged`: alleati a terra fra i bersagli con `AIDownedScore`; non contano come nemici adiacenti; `AITargetDowned` registra la scelta voluta.
  - `UpdateAI`: attende la fine del salto (`ShiftActive`), ripianifica una volta (`AIReplan`); ripianifica sul bersaglio a 0 HP solo se non era stato scelto di proposito a terra.
  - Nuova funzione `PlanAIJump`: 48 punti candidati, sicurezza dalla portata altrui con 20 cm di margine, avvicinamento di almeno 1 m, raggiungibilità a piedi dopo il salto, validazione con `EvalJump`.
  - `PlanAITurn`: con `BestRisk` valuta il salto (locali `LeapFound`, `LeapPoint`) prima del tiro e lo esegue prima del Disimpegno.
  - `TryJump`: eseguibile dall'IA solo con `AIJumpAllowed`; `CanJump` resta riservato al giocatore.
  - `StartTurn`: azzera `AIJumped`, `AIReplan`, `AIJumpAllowed`.
  - Nuove variabili: `AIDownedScore` (float 60, modificabile sull'istanza), `AITargetDowned`, `AIJumped`, `AIReplan`, `AIJumpAllowed`.
- `.gitignore`: aggiunta `/Build/`.
- `CombatPrototype.md` (tabella delle regole, sezioni A terra, Spinta e Salto, Tiri salvezza, IA delle guardie, verifiche) e `CONSTITUTION.md` (alleati a terra, salto prima del Disimpegno) aggiornati.

### Verifiche

- `BP_CombatController` compilato con avvisi come errori dopo ogni passaggio e salvato. Rami modificati riletti con un confronto completo del grafo prima e dopo, incluse la chiusura di `ResolveAttack` e la catena di `UpdateAI`.
- **Persistenza:** durante il lavoro l'editor si è chiuso per esaurimento della memoria virtuale (file di paging di Windows esaurito, 46,8 GiB di memoria virtuale in uso), mentre leggeva l'intero Blueprint con il DSL. Rapporto in `Saved/Crashes/UECC-Windows-4E542C714479DF90EFCADB94622AB28C_0000`. Dopo il riavvio la parte salvata (alleati a terra e prima versione del salto) è stata ricaricata dal disco: compilata, `AIDownedScore` = 60. L'ultima modifica, persa nel crash, è stata riapplicata leggendo solo le funzioni interessate, poi compilata e salvata.
- **PIE, guardia contro alleato a terra (mischia):**
  - Ezio portato a terra con `ResolveAttack`, Nephilim spostato oltre la portata delle guardie, `ForcedD20` 12.
  - Guardia 1 si avvicina e attacca Ezio a terra: `d20 con vantaggio (12, 12) 12 + 5 = 17 contro CA 16 - CRITICO!`, fallimenti 2, poi 4 (mostrati come `3/3`), `Ezio: colpito mentre era a terra, e morto.`
  - Il turno successivo salta Ezio, morto, e passa a Nephilim. Lo scontro continua perché Nephilim è in piedi.
- **PIE, scelta prudente:** con Nephilim vicino a Ezio a terra, la guardia sceglie Nephilim: l'approccio a Ezio provocherebbe un attacco di opportunità.
- **PIE, tiro a distanza contro Ezio a terra** (chiamate dirette durante il turno di Nephilim):
  - `CondAdv` e `CondDis` entrambi veri, tiro `vantaggio e svantaggio si annullano`.
  - Con 14 mancato per la copertura +2. Con 18 colpito, 4 danni, 1 fallimento, nessun critico; HP restano 0.
- **PIE, salto delle guardie:**
  - Disposizione: Guardia 1 rivolta altrove; Ezio nascosto (Furtività 30 contro 12), con lo stocco e reazione disponibile, fra la guardia e Nephilim.
  - Prima prova, prima della correzione dell'ordine: la guardia tirava con la balestra invece di saltare. Difetto corretto.
  - Seconda prova: la guardia salta 4,66 m come azione bonus `Salto` (movimento 9 → 4,34 m), senza attacchi di opportunità. Durante il salto si gira e scopre Ezio, come previsto dalle regole del nascondersi. Ripianifica, si sposta di 0,45 m e attacca due volte Ezio, ormai visibile (seconda metà del danno assorbita dalla Schivata prodigiosa).
- **Log:** nessun `Blueprint Runtime Error`, `Accessed None` o accesso fuori dai limiti. Presenti solo gli errori `LogAutomationTest` all'avvio dell'editor, precedenti all'intervento, e gli avvisi delle mie modifiche DSL rifiutate.
- PIE fermato al termine; nessun pacchetto non salvato.
- **Non verificati:**
  - In PIE: ritorno instabile di un alleato stabile colpito e morte per danno massiccio (logica riletta, non provata: gli array di stato non sono modificabili dall'esterno in PIE).
  - Immagini del salto delle guardie e dei colpi su un alleato a terra: le guardie non hanno una clip di salto, verifica fatta solo sulle coordinate.
  - Suite di regressione completa della voce 041: non rieseguita. Sono state osservate solo le parti toccate e i turni normali delle guardie (Scatto, attacchi, tiro con la balestra) durante le prove.
  - Build pacchettizzata.

## 055 — 2026-11-26 — Spinta a terra delle guardie decisa dalle probabilità

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

Nella voce 054 la Spinta era stata esclusa dall'IA perché, con le schede attuali, rende meno di un attacco. L'utente ha chiesto di implementarla comunque, lasciando che l'IA tenga conto delle percentuali: il giocatore le vede e le valuta, quindi è naturale che il nemico possa spingere, ma che rinunci contro un avversario robusto o sfuggente. Sostituisce l'esclusione della voce 054.

- Il confronto è tra valori attesi, calcolati con le stesse probabilità dell'anteprima, e non usa una soglia fissa. Il guadagno del prono è il vantaggio sugli attacchi in mischia successivi prima che il bersaglio si rialzi: quelli rimasti alla guardia e quelli dell'altra guardia, se agisce prima del bersaglio e può raggiungerlo. Così la guardia spinge soprattutto in squadra, come farebbe un giocatore.
- `AIShoveBias` (1 = neutrale) permette di regolare la propensione senza toccare la formula.
- Solo la Spinta a terra: quella che allontana di 1,5 m non porta vantaggi misurabili all'IA nell'arena attuale, senza bordi né pericoli.

### Modifiche

- `BP_CombatController`:
  - nuova funzione `AIShoveValue(Target)` → `Shove`, `Odds` (valori attesi descritti nella guida);
  - nuova funzione `AIMeleeStrike(Target)`: se conviene, registra la decisione nel registro, imposta `ShoveProne` e chiama `TryShove`; altrimenti `TryAttack`;
  - `PlanAITurn` (guardia già adiacente) e `UpdateAI` (dopo l'avvicinamento) chiamano `AIMeleeStrike` al posto di `TryAttack`;
  - nuova variabile `AIShoveBias` (float 1, modificabile sull'istanza).
- `CombatPrototype.md` (sezione Spinta e Salto, regole dello scontro, limiti, verifiche) e `CONSTITUTION.md` (IA delle guardie) aggiornati. Voce 054 marcata come parzialmente sostituita.

### Verifiche

- Blueprint compilato con avvisi come errori e salvato. `AIShoveValue`, `AIMeleeStrike` e la coda di `UpdateAI` riletti dall'editor. Valori predefiniti sul CDO dopo il salvataggio: `AIShoveBias` 1, `AIDownedScore` 60. I valori cambiati in PIE non sono stati salvati nella mappa.
- **PIE, primo giro** (ordine Ezio, Guardia 2, Nephilim, Guardia 1; Guardia 2 già adiacente a Nephilim):
  - `AIShoveBias` 1: due attacchi normali, nessuna spinta.
  - `AIShoveBias` 6: Guardia 1, che si avvicina a Ezio, spinge (`riesce al 38%`). La prova fallisce 7 contro 10 e la guardia fa l'attacco rimasto.
  - Guardia 2, già adiacente a inizio turno, attaccava due volte senza valutare la spinta: il primo attacco partiva da `PlanAITurn`. Difetto corretto con `AIMeleeStrike`.
- **PIE, dopo la correzione** (ordine Ezio, Guardia 1, Guardia 2, Nephilim; entrambe le guardie adiacenti a Nephilim):
  - `AIShoveBias` 1: quattro attacchi normali.
  - `AIShoveBias` 2: Guardia 1 spinge a terra Nephilim (23 contro 12, `cade prono`) e fa il secondo attacco con vantaggio. Guardia 2 attacca due volte con vantaggio e non spinge, perché nessuno agisce dopo di lei prima di Nephilim (le servirebbe 4,35). Nephilim si rialza a inizio turno con metà movimento.
  - È il comportamento previsto dal calcolo: soglia 1,45 con l'altra guardia dopo di sé, 4,35 da sola, contro bersagli con +7.
- **Log:** nessun `Blueprint Runtime Error`, `Accessed None` o accesso fuori dai limiti; solo gli avvisi delle modifiche DSL rifiutate. PIE fermato, nessun pacchetto non salvato.
- **Non verificati:**
  - Spinta contro un bersaglio con bonus bassi, con `AIShoveBias` 1: nessuna scheda attuale lo permette; il caso è coperto solo dal calcolo.
  - Immagine della guardia che spinge e del bersaglio prono: non ispezionata a video.
  - Build pacchettizzata.

## 056 — 2026-11-26 — Party completo: Zestial, Dreyfus e Occhio Torvo; controller a N unità

Autore: Claude Code
Tipo: Funzionalità / Personaggi / Refactoring
Stato: Attuale

### Richiesta e scelte

L'utente vuole il party completo e introdurre gli incantatori. Ha chiesto tre personaggi nuovi:

- Zestial, Paladino del Giuramento della Gloria, aasimar;
- Dreyfus, Stregone di Discendenza draconica, aasimar;
- Occhio Torvo, Warlock dell'Insondabile, drow.

Ha anche precisato la squadra esistente: Nephilim è umano e Guerriero runico, Ezio è halfling e Ladro Furfante. I modelli Meshy erano in sette zip sotto `Content/Characters`: un rig per personaggio, più morte e reazione al colpo separate per Dreyfus e Occhio Torvo. L'utente ha chiesto di cancellare gli zip a lavoro finito e di non animare i manichini, che saranno sostituiti.

Le scelte confermate dall'utente prima di cominciare sono:

- schede di livello 5 proposte da Claude Code;
- conversione di Nephilim a Cavaliere runico;
- nemici aumentati, più un incantatore nemico.

Il lavoro è diviso in fasi. Questa voce copre la prima:

- personaggi importati;
- controller generalizzato da 4 unità fisse a N unità in due squadre;
- 5 alleati contro 3 Veterani.

Le fasi successive sono: Nephilim Cavaliere runico; sistema degli incantesimi; incantesimi dei tre personaggi; incantatore nemico.

- **Squadre per indice, non per classe:** gli alleati occupano gli indici 0..`AllyCount`−1, i nemici seguono. È la modifica più piccola rispetto al codice esistente, che già distingueva le squadre con `< 2`, e non richiede un nuovo array di squadra.
- **Armi dei personaggi nuovi:**
  - Zestial impugna la spada lunga esistente.
  - Dreyfus e Occhio Torvo per ora attaccano con un pugnale senza modello: i loro attacchi veri saranno i trucchetti del sistema degli incantesimi.
- **Schede (livello 5):**
  - Zestial: For 16, Car 16. Spada lunga con lo stile Duellare, cotta di maglia e scudo, quindi CA 18 e svantaggio a Furtività.
  - Dreyfus: Car 18. CA 15 dalla Resilienza draconica; HP 37 con il bonus della discendenza.
  - Occhio Torvo: Car 18, armatura di cuoio, CA 13.
  - Tiri salvezza con le competenze di classe: Paladino Sag/Car, Stregone Cos/Car, Warlock Sag/Car.

### Modifiche

- **Sorgenti:**
  - gli zip sono stati estratti in `SourceArt/Characters/Zestial/`, `Dreyfus/` (con `Death/` e `HitReaction/`) e `OcchioTorvo/` (idem): 95 file;
  - i sette zip sono stati cancellati da `Content/Characters`.
- **Asset dei personaggi** (`/Game/Characters/<Nome>/`):
  - mesh importata con Interchange senza materiali, con Skeleton e PhysicsAsset propri (67 ossa per Zestial e Dreyfus, 77 per Occhio Torvo);
  - quattro texture importate da PNG (normal non sRGB / Normalmap, roughness e metallic come Masks);
  - `M_<Nome>` duplicato da `M_Nephilim`, con le texture sostituite e assegnato allo slot `BakedMaterial`;
  - tutte le clip importate come sole animazioni sullo Skeleton del personaggio (20, 22 e 22): `Dead` diventa `Death`, `Face_Punch_Reaction` diventa `HitReaction`, il salto sul posto diventa `Jump_InPlace`;
  - `BS_<Nome>_Locomotion` (Idle 0, Walk 167, Run 600 cm/s, come Nephilim);
  - `ABP_<Nome>` duplicato da `ABP_Nephilim`, con Skeleton e Blend Space del personaggio.
- **Unità:** `BP_CombatUnit_Zestial`, `BP_CombatUnit_Dreyfus` e `BP_CombatUnit_OcchioTorvo` sono duplicati di `BP_CombatUnit_Nephilim`. Hanno mesh, Animation Blueprint, attacco, reazione, morte e salto propri (play rate nella guida). Solo Zestial ha `DA_Longsword`.
- **`DT_CombatSheets`:**
  - nuove righe `Zestial`, `Dreyfus` e `OcchioTorvo`;
  - Ezio diventa `Ladro 5 (Furfante)` e la razza di Nephilim diventa `Umano`;
  - Nephilim mantiene per ora classe e manovre.
- **`BP_CombatController`:**
  - nuove variabili `AllyCount` (5) e `UnitCount` (lunghezza di `Units`, 8), impostate in BeginPlay;
  - BeginPlay crea le sette unità aggiuntive, con le guardie rivolte a ovest; `Names` e le righe di `LoadSheets` sono estesi;
  - 35 funzioni riscritte: ogni `< 2`, `>= 2`, `range 2`, `range 4`, `range 2 4`, `TurnPos >= 4` e `mod 4` sugli indici delle unità usa `AllyCount` e `UnitCount`. Restano fissi i cicli che non riguardano le unità: i campioni di `CoverBonus` e i segmenti dell'arco di `EvalJump`;
  - `HasAllyNear` (Attacco furtivo) cerca qualunque compagno di squadra vivo adiacente al bersaglio, non più l'unico compagno;
  - `HasDownedAlly` cerca qualunque alleato a terra;
  - nuova `HelpTarget()`: primo alleato a terra entro 1,5 m, oppure −1. La usano `CanHelp` e `UseHelp`, che prima rialzavano sempre l'altro dei due alleati;
  - `AIShoveValue` somma il guadagno di ogni altra guardia viva che agisce prima del bersaglio e lo raggiunge, non più di una sola;
  - nuova `TeamDefeated(Allies)`: in `ResolveAttack` decide vittoria ("tutti i nemici sconfitti") e sconfitta ("tutto il gruppo è a terra") al posto del controllo fisso sugli indici 0–1 e 2–3.
- **`BP_CombatHUD`:**
  - barra dell'iniziativa, feedback sulle unità, coni di vista, pannello delle azioni, linea di mira, limite nemico, anteprima del percorso e pulsante Fine turno usano `AllyCount` e `UnitCount`;
  - `ComputeLayout` allarga la barra a 120 + 156 × N px (scalati), con un controllo di validità del controller.
- `CombatPrototype.md` e `CONSTITUTION.md` aggiornati: squadre, schede, asset, posizioni iniziali, Aiutare e Spinta con più guardie.

### Verifiche

- **Compilazione:**
  - `BP_CombatController`, `BP_CombatHUD`, i tre `ABP_<Nome>` e le tre unità compilati con avvisi come errori, stato aggiornato;
  - le 38 funzioni del controller rilette dall'editor e confrontate con il testo voluto: uguali, salvo nomi di variabili temporanee normalizzati dal DSL in `CanHelp`, `UseHelp` e `AIShoveValue`;
  - modifiche dell'EventGraph e di `LoadSheets` applicate senza avvisi. Asset salvati; nessun pacchetto sporco a fine lavoro.
- **PIE, avvio:**
  - 8 unità con le classi corrette;
  - `AllyCount` 5, `UnitCount` 8, HP e CA dalle schede;
  - iniziativa ordinata su 8 unità.
- **PIE, immagine** a zoom massimo:
  - i tre modelli sono texturizzati, in piedi e orientati, con le altezze relative corrette;
  - la barra dell'iniziativa mostra 8 schede leggibili e il pannello indica `Occhio Torvo - Warlock 5 (Insondabile)`.
- **PIE, scontro automatico** (alleati che passano il turno, 13 round):
  - le guardie si avvicinano e attaccano; le unità a terra fanno i tiri contro la morte (Dreyfus ha fatto 20 e si è rialzato con 1 HP); i morti vengono saltati;
  - la Guardia 3 ha scelto la Spinta a terra contro Occhio Torvo ("riesce al 62%"), l'ha vinta e ha attaccato con vantaggio. È il primo riscontro in PIE del caso che la voce 055 lasciava coperto solo dal calcolo: un bersaglio con Atletica e Acrobazia basse, con `AIShoveBias` 1;
  - con tutti e cinque a terra lo scontro termina con "SCONFITTA - tutto il gruppo e a terra." e si blocca.
- **PIE, vittoria:** con `ForcedD20` 20 nei soli turni alleati e le guardie spostate accanto all'alleato di turno, le tre guardie cadono nel round 3 e appare "VITTORIA - tutti i nemici sconfitti.".
- **PIE, Aiutare:**
  - con Dreyfus a terra lontano, `HelpTarget` vale −1 e `CanHelp` è falso;
  - avvicinato a Occhio Torvo, `HelpTarget` vale 3 e `UseHelp` lo rialza con 1 HP.
- **Log:** nessun `Blueprint Runtime Error`, `Accessed None` o accesso fuori dai limiti nelle sessioni PIE.
- **Incidente:** durante una serie di letture DSL dell'intero controller l'editor è andato di nuovo in esaurimento di memoria (file di paging), come nella voce 054. Gli asset importati erano già salvati. L'editor è stato riavviato e le letture sono state rifatte a blocchi.
- **Non verificati:**
  - Impugnatura della spada di Zestial in primo piano: la calibrazione è quella di Nephilim e nell'immagine è visibile solo da lontano.
  - Animazioni di attacco, reazione, morte e salto dei tre personaggi a video: sono state viste in esecuzione solo da lontano.
  - Movimento al clic con i tre nuovi personaggi.
  - Attacchi di opportunità con più di due nemici adiacenti.
  - Build pacchettizzata.
- **Non toccati:** i tre zip comparsi in `Content/Items/` (sciabola, modello, bacchetta), estranei a questa richiesta.

## 057 — 2026-11-26 — Alabarda di Zestial, scimitarra di Occhio Torvo e bacchetta di Dreyfus

Autore: Claude Code
Tipo: Funzionalità / Oggetti
Stato: Attuale

### Richiesta e scelte

L'utente ha messo tre zip in `Content/Items`. I modelli e la loro destinazione sono:

- la sciabola curva è la scimitarra di Occhio Torvo;
- il modello `Meshy_AI_model_20260724` è l'alabarda di Zestial;
- la bacchetta è di Dreyfus.

La bacchetta non è un'arma: va impugnata per gli incantesimi, mentre in combattimento Dreyfus resta a mani nude.

Le regole delle schede (voce 056) sono state adattate alle armi:

- **Zestial:** l'alabarda si usa a due mani, quindi niente scudo. Lo stile di combattimento passa da Duellare a Difesa, così la CA è 17 e non servono regole nuove. Combattere con armi possenti avrebbe richiesto un ritiro dei dadi bassi. La portata di 3 m non è implementata, perché Baldur's Gate 3 non ha la portata.
- **Occhio Torvo:** la scimitarra è un'arma da guerra e il warlock la usa con il Patto della Lama. Attacca con il Carisma (+7, 1d6+4) e, con l'invocazione Lama assetata, fa 2 attacchi al livello 5.
- **Dreyfus:** colpo senz'armi a +2 (For −1 + competenza 3). Il danno è 1 + For, portato al minimo di 1.

### Modifiche

- **Sorgenti:** estratte in `SourceArt/Items/Weapons/Swords/Scimitar/`, `SourceArt/Items/Weapons/Polearms/Halberd/` e `SourceArt/Items/Focuses/Wand/`. Gli zip originali sono conservati nelle rispettive cartelle `Archives/`, come nella voce 038, e tolti da `Content/Items`.
- **Asset:** per ogni oggetto, in `/Game/Items/Weapons/Swords/Scimitar/`, `/Game/Items/Weapons/Polearms/Halberd/` e `/Game/Items/Focuses/Wand/`:
  - `Meshes/SM_<Nome>`, importata con Interchange, un solo slot, Nanite attivo;
  - `Textures/T_<Nome>_*`;
  - `Materials/M_<Nome>`, con il flag Nanite. È un duplicato di `M_Rapier` per la scimitarra e di `M_Longsword` per l'alabarda, che ha anche la texture emissiva; la bacchetta, che ha solo il colore, usa un materiale semplice con rugosità 0,6.
- **Definizioni:** `DA_Scimitar`, `DA_Halberd` e `DA_Wand` sono duplicati di `DA_Longsword`. `DA_Wand` usa il nuovo slot `Focus`, che `EquipMeleeItem` non accetta come arma. Impugnature:
  - rotazione della spada lunga, calibrata sul rig Mixamo di Nephilim; per la bacchetta con un roll aggiuntivo di 90°;
  - posizione lungo lo stesso asse, proporzionale alla scala;
  - scale 0,46 (scimitarra), 1,1 (alabarda) e 0,18 (bacchetta).
- **Unità:** `BP_CombatUnit_Zestial` riceve `InitialMeleeItem=DA_Halberd`, `BP_CombatUnit_OcchioTorvo` riceve `DA_Scimitar`; Dreyfus resta senza arma.
- **`DT_CombatSheets`:**
  - Zestial: CA 17, Alabarda +6, 1d10+3;
  - Occhio Torvo: Scimitarra (Patto della Lama) +7, 1d6+4, 2 attacchi;
  - Dreyfus: Colpo senz armi +2, 0 dadi + 1.
- `CombatPrototype.md` e `CONSTITUTION.md` aggiornati.

### Verifiche

- **Unità:** `BP_CombatUnit_Zestial` e `BP_CombatUnit_OcchioTorvo` compilati con avvisi come errori.
- **Salvataggi:** salvati la tabella, le due unità e i 22 asset dei tre oggetti; nessun pacchetto sporco a fine lavoro.
- **Impugnature in PIE**, con riprese ravvicinate fuori schermo:
  - Nephilim con la scimitarra a confronto: impugnata per l'elsa, lama verso l'alto, posizione corretta;
  - Occhio Torvo tiene la scimitarra nella mano destra;
  - Zestial tiene l'alabarda dal terzo inferiore dell'asta, con la testa all'estremità lontana;
  - Dreyfus tiene la bacchetta nel pugno, con la punta in avanti. Per la prova lo slot è stato messo temporaneamente a `Melee` e poi riportato a `Focus`, verificato dopo il ripristino.
- **Attacchi in PIE** (`ForcedD20` 20 nei soli turni alleati, guardie accanto):
  - Occhio Torvo fa due attacchi a +7, 1d6+4, raddoppiati dal critico;
  - Dreyfus "dadi 0 + 1 = 1";
  - Zestial due attacchi di alabarda a +6, 2d10+3 critici;
  - nel log nessun `Blueprint Runtime Error` o `Accessed None`.
- **Non verificati:**
  - Impugnature durante le animazioni d'attacco: viste solo in Idle.
  - Postura dell'alabarda: tenuta con una mano sola, come le clip di attacco con la spada.
  - Anteprima del colpo senz'armi: probabilmente mostra "0d0+1", testo da sistemare con il sistema degli incantesimi.
  - La bacchetta non compare ancora in gioco: servirà lo slot focus mostrato durante il lancio, previsto con il sistema degli incantesimi.

## 058 — 2026-11-26 — Nephilim Cavaliere runico: Potenza del gigante, Runa del fuoco e Runa della nuvola

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale, tranne la Runa della nuvola, sostituita dalla Runa della pietra nella voce 059 (sostituisce le manovre da Maestro di battaglia della voce 049)

### Richiesta e scelte

Per l'utente Nephilim è un Cavaliere runico. Questa è la fase 2 del piano concordato nella voce 056, avviata dall'utente dopo il commit delle voci 056–057 ("fai il commit e vai con Nephilim").

Le regole sono quelle di 5e (Tasha) al livello 5, perché Baldur's Gate 3 non ha questa sottoclasse. Rune conosciute: fuoco e nuvola, come previsto nella voce 056.

- **Potenza del gigante:** azione bonus, 3 usi (competenza), durata 1 minuto, quindi 10 round. Dà taglia Grande, vantaggio a prove e TS di Forza e 1d6 extra una volta per turno. La portata resta 1,5 m, come in Baldur's Gate 3. La taglia Grande si vede ingrandendo il modello di 1,3 volte; la capsula non cambia.
- **Runa del fuoco:** un uso per riposo breve, cioè uno per scontro. Per l'interfaccia riusa il meccanismo delle manovre: si prepara prima e si spende solo se il colpo va a segno. Effetti: +2d6 da fuoco e TS Forza contro CD 8 + competenza + Costituzione = 14; se fallisce, il bersaglio è trattenuto e ripete il TS alla fine di ogni suo turno.
- **Runa della nuvola:** reazione automatica, come la Schivata prodigiosa di Ezio, perché il prototipo non ha finestre di reazione. Il nuovo bersaglio dev'essere un nemico diverso dall'attaccante che lo stesso tiro avrebbe colpito, così la runa non si spreca. Fra i candidati sceglie quello con meno HP. Non si applica agli alleati già a terra, il cui colpo è critico automatico solo contro di loro. La linea di vista non è controllata.
- **Manovre rimosse:** Attacco sbilanciante e Attacco minaccioso spariscono con i dadi superiorità. La condizione spaventato resta nel codice ma non ha più fonti.

### Modifiche

- **`Data/S_CombatSheet`:**
  - `SuperiorityDice`, `SuperiorityDie` e `ManeuverDC` rinominati in `GiantsMightUses`, `GiantsMightDie` e `RuneDC`;
  - nuovi campi `FireRuneUses` e `CloudRuneUses`, con tooltip.
- **`DT_CombatSheets`, riga Nephilim:** classe "Guerriero 5 (Cavaliere runico)", 3 usi, d6, CD 14, una runa del fuoco e una della nuvola. Gli altri hanno 0.
- **`BP_CombatUnit`:** nuova funzione `SetGiantSize(Big)`, che porta la mesh a scala 1,3 o 1,0.
- **`BP_CombatController`, variabili** (categoria RuneKnight):
  - nuovi array `GiantsMightLeft`, `GiantsMightDie`, `GiantsMightEnd`, `GiantsMight`, `RuneDC`, `FireRuneLeft`, `CloudRuneLeft`, `Restrained` e `RestrainDC`;
  - nuove variabili `RuneMode` e `GiantBonusUsed`;
  - rimosse `SuperiorityLeft`, `SuperiorityDie`, `ManeuverDC` e `ManeuverMode`.
- **`BP_CombatController`, funzioni nuove:**
  - Potenza del gigante: `CanGiantsMight`, `UseGiantsMight`;
  - Runa del fuoco: `ToggleFireRune`, `RuneOnHit`, `RuneLine`;
  - Runa della nuvola: `CloudRedirect`;
  - trattenuto: `IsRestrained`, `MoveSpeed`;
  - Spinta: `ShoveChance`.
- **`BP_CombatController`, funzioni rimosse:** `ToggleManeuver`, `ManeuverOnHit`, `ManeuverLine`.
- **`BP_CombatController`, funzioni riscritte:**
  - `SavingThrow`: vantaggio e svantaggio, con il testo "con vantaggio (a, b)";
  - `ShoveOdds`: usa `ShoveChance`.
- **`BP_CombatController`, funzioni modificate:**
  - dati e turni: `LoadSheets`, `StartTurn`, `EndTurn`;
  - attacchi: `TryAttack`, `TryRangedAttack`, `OpportunityAttack`;
  - condizioni, anteprima e registro: `CondAdv`, `CondDis`, `ActionOdds`, `UnitTag`;
  - movimento: `UseDash`;
  - IA: `PlanAITurn`, `AIMovementBudget`, `AIShoveValue`;
  - Spinta: `TryShove`, `ToggleJump`, `ToggleShove`;
  - EventGraph: **B** chiama `UseGiantsMight`, **M** chiama `ToggleFireRune`.
- **`BP_CombatHUD`:** in `DrawActionPanel` i pulsanti `SBILANCIARE` / `MINACCIARE` sono sostituiti da `POTENZA DEL GIGANTE [B] (n)` / `GIGANTE ATTIVO` e da `RUNA FUOCO [M] n NUVOLA n`. Nell'EventGraph i clic sui riquadri `GiantsMight` e `FireRune` chiamano le nuove funzioni.
- `CombatPrototype.md` e `CONSTITUTION.md` aggiornati.

### Verifiche

- **Compilazione e salvataggio:**
  - `BP_CombatUnit`, `BP_CombatController` e `BP_CombatHUD` compilati con avvisi come errori, anche dopo la rimozione delle vecchie funzioni e variabili, quindi senza riferimenti residui;
  - salvati `S_CombatSheet`, `DT_CombatSheets` e i tre Blueprint; nessun pacchetto sporco.
- **Rilettura DSL:** le funzioni riscritte, rilette dopo la scrittura, coincidono con il testo voluto, a parte la normalizzazione del DSL.
- **PIE, turno di Nephilim:**
  - le schede caricano 3 / d6 / CD 14 / 1 / 1;
  - **B**: `GiantsMight` attiva, 2 usi rimasti, azione bonus spesa, mesh a 1,3; una seconda pressione risponde "gia attiva";
  - anteprima della Spinta: "Atletica +7 contro +5, riesce al 74% (vantaggio: Potenza del gigante)", contro il 57% senza vantaggio;
  - anteprima dell'attacco: "Potenza del gigante: +1d6 | Runa del fuoco: +2d6 fuoco, TS Forza CD 14, trattenuto al 50%";
  - attacco con `ForcedD20` 10: "COLPITO | Danno 1 + 6 = 7 | Potenza del gigante +3 | Runa del fuoco +10 fuoco | Guardia 1: TS Forza 13 contro CD 14 - fallito: TRATTENUTO", con 20 HP tolti, `Restrained` vero, runa esaurita e barra "HP 38/58 TRATTENUTO";
  - secondo attacco: con vantaggio (bersaglio trattenuto) e senza il d6 del gigante (già usato nel turno).
- **PIE, turni delle guardie** (`ForcedD20` 15):
  - la guardia trattenuta inizia con `Remaining` e `TurnSpeed` a 0;
  - attacca con svantaggio;
  - al primo colpo su Nephilim scatta la Runa della nuvola: il colpo passa a Guardia 2 (CA 17), con reazione e uso spesi;
  - a fine turno supera il TS (18 contro CD 14) e si libera.
- **PIE, partita libera senza dadi forzati:** la Runa della nuvola è scattata da sola. Un colpo da 16 su Occhio Torvo non è stato deviato, perché nessuna guardia ha CA 16 o meno; quello successivo da 17 è passato a Guardia 1 (CA 17).
- **Immagini:**
  - Nephilim ingrandito risulta più alto di Zestial accanto;
  - nel pannello `GIGANTE ATTIVO` e la runa preparata sono in oro;
  - l'etichetta della runa sbordava, è stata accorciata e ricontrollata.
- **Log e PIE:** nessun `Blueprint Runtime Error` o `Accessed None` nel log. PIE è fermo.
- **Non verificati:**
  - Fine di Potenza del gigante dopo 10 round, scritta in `StartTurn`: nessuna prova è durata tanto.
  - Prono e trattenuto insieme.
  - Spinta di una guardia contro Nephilim gigante, con il dado di difesa tirato due volte.
  - Deviazione di un tiro a distanza delle guardie: il dardo viene indirizzato al nuovo bersaglio, ma non l'ho visto in gioco.
- **Limite noto:** il titolo del pannello "Nephilim - Guerriero 5 (Cavaliere runico)" tocca il primo pulsante. È un problema di impaginazione dei nomi di classe lunghi, presente anche per Zestial dalla voce 056, non corretto qui.

## 059 — 2026-11-26 — Runa della pietra al posto della nuvola; urlo di trasformazione per Potenza del gigante

Autore: Claude Code
Tipo: Correzione / Funzionalità
Stato: Attuale (sostituisce la Runa della nuvola della voce 058)

### Richiesta e scelte

L'utente ha precisato che Nephilim conosce la Runa della pietra, non quella della nuvola: la voce 058 l'aveva presa per errore dal piano. Ha anche chiesto un'animazione di urlo prima di diventare gigante, dicendo di averla già fornita.

Fra le clip importate di Nephilim l'unica adatta è `A_Nephilim_Skill_01`, dalla sorgente Meshy `..._Skill_01.fbx`: testa all'indietro, braccia aperte, gambe larghe. Nessun file si chiama "scream" o "roar".

**Runa della pietra** (5e, Tasha):
- reazione quando una creatura visibile termina il turno entro 9 m;
- TS Saggezza contro la CD delle rune (14), o la creatura è affascinata per 1 minuto: velocità 0 e incapacitata;
- ripete il TS alla fine di ogni suo turno.

Scelte per il prototipo:
- la reazione è automatica, come le altre del prototipo, e colpisce il primo nemico che termina il turno in raggio;
- la linea di vista non è controllata, come per la vecchia Runa della nuvola;
- "incapacitato" significa che il turno passa senza azioni e senza reazioni, attacchi di opportunità compresi.

### Modifiche

- **`S_CombatSheet`:** `CloudRuneUses` diventa `StoneRuneUses`. Il valore di Nephilim (1) è conservato.
- **`BP_CombatUnit`:**
  - nuove variabili `GiantAnim` (AnimSequence), `GiantScale` e `GiantScaleTarget`;
  - `SetGiantSize` ora imposta solo la scala obiettivo;
  - nuovo evento `ReceiveTick`, che porta la scala della mesh verso l'obiettivo a 0,6 al secondo;
  - nuovo evento `PlayGiantTransform`: riproduce `GiantAnim` a velocità 0,8, dopo 0,35 s avvia la crescita, a fine clip torna all'Animation Blueprint (o alla posa prona);
  - `BeginPlay` inizializza la scala a 1.
- **`BP_CombatUnit_Nephilim`:** `GiantAnim = A_Nephilim_Skill_01`.
- **`BP_CombatController`:**
  - **nuovi elementi:** array `StoneRuneLeft`, `Charmed` e `CharmDC`; funzioni `IsCharmed` e `StoneRuneCheck`;
  - **rimossi:** `CloudRuneLeft` e `CloudRedirect`;
  - **funzioni modificate:**
    - `TryAttack`, `TryRangedAttack` e `OpportunityAttack` tornano a passare il bersaglio originale a `ResolveAttack`;
    - `UseGiantsMight` ferma il movimento, imposta `FeedbackTime` 1,4 e chiama `PlayGiantTransform`;
    - `EndTurn` fa il TS di Saggezza dell'affascinato, oppure chiama `StoneRuneCheck`;
    - `StartTurn` toglie all'affascinato azione, azione bonus, attacchi e reazione, e non lo fa rialzare se è prono;
    - `MoveSpeed`, `CanOpportunityReact`, `UnitTag` (`AFFASCINATO`) e `LoadSheets`.
- **`BP_CombatHUD`:** il pulsante diventa `RUNA FUOCO [M] n PIETRA n`.
- `CombatPrototype.md` e `CONSTITUTION.md` aggiornati. Nella voce 058 lo stato segnala la sostituzione della Runa della nuvola.

### Verifiche

- **Compilazione e salvataggio:**
  - `BP_CombatUnit`, `BP_CombatUnit_Nephilim`, `BP_CombatController` e `BP_CombatHUD` compilati con avvisi come errori, anche dopo la rimozione di `CloudRedirect` e `CloudRuneLeft`;
  - nella rilettura non restano riferimenti a `Cloud` né a `_newtarget`;
  - salvati i Blueprint, `S_CombatSheet` e `DT_CombatSheets`; nessun pacchetto sporco.
- **EventGraph di `BP_CombatUnit`:** la modifica ha ricostruito il grafo. Riletto, contiene gli eventi precedenti invariati, con BeginPlay modificato come voluto, più `ReceiveTick` e `PlayGiantTransform`.
- **Urlo in PIE:**
  - fotogrammi statici della clip, poi una ripresa durante la trasformazione: l'urlo si vede;
  - scala campionata ogni 0,15 s: 1,0 fino a 0,3 s, poi 1,039 → 1,123 → 1,207 → 1,291 → 1,3 a 1,0 s;
  - `FeedbackTime` torna a 0 a 1,4 s e la mesh torna all'Animation Blueprint.
- **Runa della pietra in PIE**, in due partite senza dadi forzati:
  - è scattata da sola alla fine del turno di una guardia vicina; TS Saggezza 5 contro 14, fallito: AFFASCINATO;
  - nel turno successivo la guardia ha avuto "e in stupore: turno perso", senza movimenti né attacchi;
  - a fine turno ha superato il TS (19) e si è ripresa; il round dopo ha attaccato normalmente.
- **Registro:** il messaggio della runa compariva due volte, perché il registro trascrive già il riquadro dei tiri. Ho tolto la chiamata `AddLog` esplicita e ricontrollato: ora compare una sola volta.
- **Log e PIE:** nessun `Blueprint Runtime Error` o `Accessed None` nel log. PIE è fermo.
- **Non verificati:**
  - Tentativo di un attacco di opportunità da parte di una guardia affascinata: il blocco è in `CanOpportunityReact`, ma non è stato provocato in prova.
  - Fine di Potenza del gigante dopo 10 round, che ora riduce gradualmente il modello.
  - Gli altri punti non verificati della voce 058 restano tali.

## 060 — 2026-11-26 — Sistema degli incantesimi e primi incantesimi per ciascuna forma

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha approvato il piano degli incantesimi e le liste al livello 5 proposte nella risposta precedente, e ha chiesto di iniziare. Questa voce copre le prime due fasi del piano:

- il sistema comune, guidato dai dati, in stile Baldur's Gate 3;
- un incantesimo per ciascuna forma ricorrente, per collaudarlo: Dardo di fuoco e Deflagrazione occulta (tiro per colpire, anche a più raggi), Dardo incantato (dardi automatici), Palla di fuoco (area con TS e metà danno), Cura ferite (cura e rialzo), Benedizione (alleati, concentrazione), Maleficio (maledizione al colpo, azione bonus, concentrazione), Punizione divina (al colpo), Scudo (reazione).

Le liste complete e l'incantatore nemico restano per le prossime voci.

Scelte:
- **Dati:** una tabella `DT_Spells` con poche forme generiche anziché un Blueprint per incantesimo. Gli incantesimi successivi di una forma esistente richiedono solo una riga.
- **Scudo:** è automatico come la Schivata prodigiosa e le rune. Si attiva solo quando trasforma un colpo in mancato, con lo slot più basso.
- **Punizione divina:** si prepara prima del colpo, come in Baldur's Gate 3, e si spende solo se il colpo va a segno.
- **Selezione:** tasti 1–0 e pulsanti; la seconda pressione cambia lo slot. Il tasto destro annulla e Invio conferma con meno bersagli.
- **Danni contemporanei:** con aree e dardi più colpi arrivano nello stesso istante, ma il ritardo latente di `ResolveAttack` accetta una sola chiamata alla volta. Il danno è quindi passato in una funzione comune, `ApplyHit`.

### Modifiche

- **Nuovi asset:**
  - `Data/S_Spell` e `Data/DT_Spells`, con 9 righe;
  - `Materials/M_SpellFX`.
- **Schede:** `S_CombatSheet` ha i nuovi campi `SpellMod`, `SpellDC`, `SpellAttack`, `Slots1`–`Slots3` e `Spells`. Valori in `DT_CombatSheets`:

  | Unità | Incantesimi | Modificatore | CD | Attacco | Slot |
  | --- | --- | --- | --- | --- | --- |
  | Zestial | Benedizione, Cura ferite, Punizione divina | +3 | 14 | +6 | 4 di 1°, 2 di 2° |
  | Dreyfus | Dardo di fuoco, Dardo incantato, Scudo, Palla di fuoco | +4 | 15 | +7 | 4 di 1°, 3 di 2°, 2 di 3° |
  | Occhio Torvo | Deflagrazione occulta, Maleficio | +4 | 15 | +7 | 2 di 3° |

  Le altre schede hanno valori zero.
- **`BP_CombatController`:**
  - 50 variabili nella categoria `Spells`.
  - Funzioni nuove:
    - dati e slot: `LoadSpells`, `UnitSpellCount`, `UnitSpell`, `HasSpellKey`, `SlotFor`, `NextSlot`, `SpendSlot`, `SpellAmount`, `RollDice`;
    - probabilità: `BlessDie`, `HitPct`, `SaveFailPct`;
    - scelta e anteprima: `CastBlock`, `SelectSpell`, `CancelSpell`, `UnitAt`, `TargetCheck`, `SpellHitInfo`, `SpellDiceText`, `SpellPreview`;
    - lancio e risoluzione: `SpellClick`, `ConfirmSpell`, `CastSpell`, `RollSpellAttack`, `ShieldReact`, `SpellOnHit`, `HealUnit`, `EndConcentration`, `ConcentrationCheck`, `SpawnFx`, `ApplyHit`.
  - Eventi nuovi: `SpellRelease` e i tasti One…Zero, RightMouseButton ed Enter. `ResolveAttack` ora attende 0,22 s e chiama `ApplyHit`, che ne contiene il corpo precedente più il controllo di concentrazione.
  - Funzioni modificate:
    - `LoadSheets`: nuovi campi e chiamata a `LoadSpells`;
    - `RollAttack`: Scudo, +5 CA e Benedizione;
    - `AttackOdds`: `HitPct` con Benedizione e Scudo;
    - `SavingThrow`: Benedizione;
    - `TryAttack`, `TryRangedAttack` e `OpportunityAttack`: `SpellOnHit`;
    - `StartTurn`: azzeramenti, fine di Scudo e scadenza della concentrazione;
    - `UpdatePreview` e `ClickCommand`: ramo per l'incantesimo selezionato, prima di quello del Salto;
    - `UnitTag`: `BENEDETTO`, `MALEDETTO`, `SCUDO` e `CONC`.
- **`BP_CombatHUD`:**
  - nuova variabile `SpellBarTop`;
  - nuove funzioni `DrawSpellBar` e `DrawSpellArea`;
  - `IsPointOverUI` include la barra;
  - `ReceiveDrawHUD` disegna barra e cerchio;
  - `ReceiveHitBoxClick` passa i pulsanti `SpellN` a `SelectSpell`.
- **`BP_CombatUnit`:** variabili `CastAnim` e `FocusItem` ed evento `PlayCastFeedback`. Nei figli:
  - `BP_CombatUnit_Zestial`: `A_Zestial_Charged_Spell_Cast`;
  - `BP_CombatUnit_Dreyfus`: `A_Dreyfus_Charged_Spell_Cast` e `DA_Wand`;
  - `BP_CombatUnit_OcchioTorvo`: `A_OcchioTorvo_Charged_Spell_Cast_1`.
- **`BP_CombatBolt`:** variabili `SpellColor`, `BurstRadius` e `SpellMID`, e funzione `SetSpellLook`. `ReceiveTick` ha un ramo per l'esplosione; il ramo del dardo è invariato.
- **Documenti:** in `CombatPrototype.md` nuova sezione **Incantesimi**, comandi, schede, regole e asset. In `CONSTITUTION.md` una nuova regola sugli incantesimi.

### Verifiche

- **Compilazione e salvataggio:**
  - `BP_CombatController`, `BP_CombatHUD`, `BP_CombatUnit` con i tre figli e `BP_CombatBolt` compilati con avvisi come errori;
  - asset salvati singolarmente, nessun pacchetto sporco;
  - due modifiche hanno preso la via della ricostruzione completa del grafo, l'EventGraph del controller e quello di `BP_CombatUnit`. L'EventGraph del controller è stato riletto e confrontato con la copia precedente: dei 22 eventi solo `ResolveAttack` è cambiato, come voluto, e se ne sono aggiunti 13. `BP_CombatUnit` conserva i 7 eventi precedenti, più `PlayCastFeedback`.
- **Prove in PIE.** Le prove usano chiamate dirette alle funzioni di selezione e clic, non il mouse reale. Le guardie sono state spostate oltre il muro centrale, perché dalle posizioni iniziali erano in copertura totale anche per la balestra di Ezio.

  | Incantesimo | Esito osservato |
  | --- | --- |
  | Dardo di fuoco | 24 contro CA 17, 16 danni; nessuno slot speso. Un'anteprima su un alleato rifiuta con "scegli un nemico". |
  | Scudo | Durante il turno delle guardie è scattato da solo: Dreyfus ha CA 15, un colpo da 16 si confronta con CA 20 e manca. Slot di 1° speso, `ShieldUp` azzerato all'inizio del turno di Dreyfus. |
  | Benedizione | Tre bersagli scelti in sequenza, concentrazione fino al round 11, slot speso. Poi due bersagli con Invio. |
  | Attacco benedetto | Anteprima 67%, il valore esatto con il d4. Nel registro compare "benedizione +2". |
  | Concentrazione | Danno a Zestial e TS di Costituzione registrato. Quando Occhio Torvo è andato a 0 HP, il Maleficio è terminato. |
  | Maleficio | Azione bonus, slot del patto speso a livello 3. `SpellOnHit` dà +1d6 solo ai colpi di Occhio Torvo, con 2d6 sul critico. |
  | Deflagrazione occulta | Due raggi con tiri separati, con svantaggio per il nemico adiacente. |
  | Palla di fuoco | 8d6 = 31: un TS per guardia, metà danno a chi riesce, slot di 3° speso. L'anteprima su un gruppo di alleati elenca tutti con `(ALLEATO!)`. Con gli slot di 3° finiti, il lancio è rifiutato con "nessuno slot disponibile". |
  | Ciclo dello slot | Funziona sulla Punizione: 1 → 2 → annullata. |
  | Punizione divina | 2d8 = 13 radianti aggiunti al colpo, slot speso, `SmiteMode` spento. |
  | Dardo incantato | Due bersagli più Invio: tre dardi, il terzo sull'ultimo bersaglio, ciascuno con il suo 1d4+1. |
  | Cura ferite | A 6,4 m l'anteprima dice "fuori gittata"; a contatto rialza Occhio Torvo da 0 a 11 HP. |

- **Immagini PIE ispezionate:**
  - barra degli incantesimi con pulsanti, slot e stato disabilitato;
  - pulsante selezionato dorato con lo slot;
  - cerchio di 6 m dell'anteprima di Palla di fuoco;
  - esplosione arancione sulle guardie, con Dreyfus nella posa di lancio;
  - dardo di Dardo incantato e proiettile di Dardo di fuoco in volo.

  Durante il lancio la mesh in mano a Dreyfus è `SM_Wand`, visibile, e alla fine è nascosta. L'Animation Blueprint torna attivo dopo la clip. Il primo bagliore dei proiettili era quasi bianco: `SetSpellLook` ora imposta `Glow` a 1,6 per i proiettili, e la ripresa successiva mostra la sfera arancione.
- **Log:**
  - le partite con gli incantesimi non hanno prodotto `Blueprint Runtime Error`, `Accessed None` né accessi fuori indice;
  - gli unici avvisi fuori indice (`Sp*[-1]`) vengono da una mia chiamata di prova a `SpellPreview` senza incantesimo selezionato, che nel gioco non avviene;
  - nel log restano avvisi `HP[-1]` delle 05:00–05:28, prodotti da partite precedenti a questa voce durante i turni delle guardie. Non sono stati indagati.
- **PIE è fermo.**
- **Non verificati:**
  - il clic reale con il mouse sui pulsanti della barra e sulle unità; i percorsi sono gli stessi delle funzioni chiamate, ma il passaggio per `ReceiveHitBoxClick` e `ClickCommand` non è stato esercitato;
  - Scudo contro un attacco di opportunità;
  - il TS di concentrazione fallito, che rimuove gli effetti (osservata solo la fine a 0 HP);
  - la scadenza di Benedizione dopo 10 round;
  - il critico di un incantesimo con tiro per colpire;
  - i tasti 1–0, Invio e il tasto destro da tastiera reale.

## 061 — 2026-11-26 — Linea di vista per il centro e l'area di Palla di fuoco

Autore: Claude Code
Tipo: Correzione
Stato: Attuale

### Richiesta e scelte

La voce 060 indicava come limite che il centro di Palla di fuoco non controllava la linea di vista; l'utente ha chiesto di sistemarlo. Regola applicata, come in 5e:
- il punto d'origine deve essere visibile da chi lancia;
- l'esplosione non colpisce chi ha copertura totale rispetto al punto d'origine. Un muro fra il centro e una creatura la protegge anche se è entro il raggio.

### Modifiche

- `BP_CombatController`: nuove funzioni `PointClear` (traccia Visibility ignorando le unità) e `InBlast` (vivo o a terra, entro il raggio, esclusione di chi lancia per le aree centrate su di sé, linea libera dal centro +80 cm al centro o alla testa della creatura).
- `SpellPreview` e `SpellClick` rifiutano un centro non visibile ("nessuna linea di vista sul punto"). `SpellPreview` e `CastSpell` usano `InBlast` al posto del vecchio filtro solo sulla distanza.
- `CombatPrototype.md`: sezione Incantesimi aggiornata; il limite della voce 060 è sostituito.

### Verifiche

- `BP_CombatController` compilato con avvisi come errori e salvato. Dopo la scrittura `SpellPreview`, `SpellClick` e `CastSpell` sono stati riletti: contengono le nuove chiamate.
- **Prove in PIE**, turno di Dreyfus dalle posizioni iniziali; il muro centrale è fra x −50 e 0, verificato con `PointClear`:
  - **Centro sulla Guardia 2, oltre il muro:** l'anteprima e il clic rispondono "nessuna linea di vista sul punto". Slot e azione non vengono spesi e il cerchio non compare.
  - **Centro a (−150, 0), davanti al muro:** `InBlast` è vero per i cinque alleati e falso per le tre guardie, che sono dentro i 6 m (5 m) ma dietro il muro. Il lancio ha colpito solo gli alleati, con TS e metà danno; le guardie sono rimaste a 58 HP.
  - **Guardia spostata in campo aperto a (−150, −450):** `InBlast` vero.
  - **Immagine PIE ispezionata:** il cerchio comprende visivamente una guardia riparata, che non è nell'elenco dell'anteprima.
- PIE è fermo.
- **Non verificati:**
  - creature riparate solo in parte, per esempio dietro un blocco basso: basta che il centro o la testa siano liberi;
  - il clic reale con il mouse.

## 062 — 2026-11-26 — Incantatore nemico (Fanatico del culto) con IA; coni di vista nascosti all'avvio

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

Dopo il commit delle voci 060–061 l'utente ha chiesto di "partire con l'IA", cioè con l'incantatore nemico previsto dal piano della voce 056. Durante il lavoro ha anche chiesto di tenere i coni di vista disabilitati per default.

Scelte:
- **Mostro:** il Fanatico del culto del Manuale dei mostri, con il manichino come le guardie (per la voce 056 i manichini non vanno animati). Una tinta rosso scuro lo distingue.
- **Incantesimi:** fra quelli del mostro ho scelto quattro che si appoggiano al sistema esistente con poche forme nuove, riutilizzabili anche per Zestial:
  - Fiamma sacra: TS su un bersaglio, forma 8;
  - Infliggi ferite: tiro per colpire in mischia, forma 0;
  - Scudo della fede: bonus alla CA a concentrazione, forma 9;
  - Comando: TS o prono, forma 10.

  Blocca persone (paralizzato) e Arma spirituale (evocazione) restano esclusi.
- **IA a valore atteso**, coerente con la voce 055: l'incantesimo si sceglie confrontando le probabilità mostrate dall'anteprima con il valore dell'arma.
- **Prono subito:** Comando applica la condizione appena il TS fallisce, invece di far perdere il turno successivo come la variante Prostrati di 5e. È più semplice da gestire nei turni.

### Modifiche

- **Dati:**
  - `DT_Spells`: righe `SacredFlame` (18 m, 1d8 radiante, TS Des), `InflictWounds` (1,5 m, 3d10 necrotico, +1d10 per livello), `ShieldOfFaith` (azione bonus, 18 m, +2 CA, concentrazione), `Command` (18 m, TS Sag, un bersaglio in più per livello).
  - `DT_CombatSheets`: riga `Fanatico` (HP 33, CA 13, pugnale +4 1d4+2 ×2, CD 11, +3, slot 4/3).
- **Nuovi asset:** `BP_CombatUnit_Fanatic`, figlio di `BP_CombatUnit` duplicato dalle guardie senza balestra né posa di mira, e `Materials/MI_Fanatic_01`, `MI_Fanatic_02` (istanze dei materiali del manichino con `Paint Tint` rosso scuro).
- **`BP_CombatController`:**
  - `ReceiveBeginPlay` genera il Fanatico a (6,5; 0 m), rivolto a ovest, come nona unità; `Names` e `LoadSheets` includono "Fanatico".
  - Nuove variabili `ACBuffBy` e `ACBuffAmt`.
  - Nuove funzioni `AICast`, `AISpellValue`, `PlanAISpell` e `AIBonusSpell`.
  - Funzioni modificate:
    - `TargetCheck`: squadre relative all'unità attiva, forme 8–10;
    - `SpellPreview` e `SpellClick`: più bersagli per la forma 10; `SpellPreview` mostra anche l'anteprima delle forme 8–10;
    - `CastSpell`: rami delle forme 8, 9 e 10; il ramo finale ora vale solo per le forme 4–5;
    - `EndConcentration`: toglie il bonus alla CA;
    - `RollSpellAttack`: attacchi in mischia;
    - `UnitTag`: `FEDE`;
    - `AIMeleeStrike`: incantesimo al posto dei colpi dell'arma se il valore atteso è maggiore;
    - `PlanAITurn`: azione bonus a inizio turno e incantesimo a distanza quando la mischia non è possibile.
  - Default di `HideCones` portato a `true`, impostato sul CDO, perché lo strumento non espone i valori predefiniti delle variabili. Compilato e salvato; in PIE il valore arriva a `true`.
- **Documenti:** `CombatPrototype.md` aggiornato (schede, forme, incantesimi dei nemici, arena, asset, tasto V); `CONSTITUTION.md` aggiornato (composizione dei nemici, incantatore nemico).

### Verifiche

- **Compilazione e salvataggio:** `BP_CombatController` compilato con avvisi come errori; `BP_CombatUnit_Fanatic`, i materiali e le tabelle salvati, nessun pacchetto sporco. L'EventGraph del controller conserva i suoi 35 eventi e solo `ReceiveBeginPlay` è cambiato (confronto con la copia letta prima della modifica). `AIMeleeStrike` e `PlanAITurn` riletti: contengono le nuove chiamate e conservano Spinta, balestra e movimenti.
- **PIE, schieramento:** 9 unità, Fanatico con 33 HP, CA 13, lista e slot corretti; il manichino rosso scuro è visibile. La barra dell'iniziativa contiene 9 schede.
- **PIE, turni giocati dall'IA:**

  | Situazione | Esito |
  | --- | --- |
  | Primo turno | Scudo della fede su di sé (CA 13 → 15, concentrazione, slot di 1° speso), poi Scatto verso gli eroi |
  | Turni successivi, in mischia | Infliggi ferite al posto del pugnale, con nel registro il confronto fra i valori attesi (6,6 contro 4,1 e 9,1 contro 5,4). Il tiro non ha lo svantaggio da nemico adiacente; tre slot di 1° spesi in tre turni |
  | Turni successivi, a distanza | Spostato a (9; 4,5 m), con linea di tiro e troppo lontano per la mischia: lancia Fiamma sacra su Zestial (TS Des +0, il più basso); TS fallito 5 e 7 danni, TS riuscito nessun danno |
  | Turno in cui ha lanciato Scudo della fede | Comando, di 1° livello, è escluso dalla regola dell'unico incantesimo di livello: ha usato il trucchetto |
  | Turno dopo, con tre guardie adiacenti a Zestial | Sceglie Comando su Zestial, che riesce il TS (22 contro CD 11) |

- **PIE, coni:** con `HideCones` vero all'avvio i coni non compaiono e il pannello indica `[V] coni nascosti`. Immagine ispezionata.
- **Log:** nessun `Blueprint Runtime Error`, `Accessed None` né accesso fuori indice nelle partite di questa voce.
- **Effetti collaterali delle prove** (stato di PIE, non degli asset): due chiamate di prova ad `AICast` fatte nel turno di un alleato hanno fatto lanciare a Nephilim ed Ezio incantesimi che non possiedono, perché `AICast` non controlla la lista. Nel gioco `AICast` è chiamata solo dall'IA dei nemici con incantesimi dalla propria lista.
- PIE è fermo.
- **Non verificati:**
  - Comando con TS fallito (prono applicato), mai uscito nelle prove: il ramo chiama la stessa `ApplyProne` della Spinta;
  - la fine di Scudo della fede per concentrazione interrotta, con il ripristino della CA;
  - Scudo di Dreyfus contro Infliggi ferite;
  - l'anteprima delle forme 8–10 per il giocatore, perché nessun alleato ha ancora questi incantesimi;
  - un incantesimo lanciato con uno slot di 2° livello.

## 063 — 2026-11-26 — Inventario e oggetti in combattimento: pozione di guarigione e sasso da lancio

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto un inventario e l'uso degli oggetti in combattimento, fornendo la pozione, il sasso e le animazioni per bere e lanciare di ogni personaggio, poi di cancellare gli zip Meshy.

Scelte:
- **Pozione di guarigione** (2d4+2) come azione bonus, in stile Baldur's Gate 3: su sé stessi o su un alleato entro 1,5 m, e rialza chi è a terra.
- **Sasso:** arma improvvisata al posto di un attacco, quindi compatibile con Attacco extra. Tiro per colpire e danno con la Forza, senza competenza: 1d4 + For contundente, gittata 6/18 m. Svantaggio oltre 6 m o con un nemico adiacente; copertura come per le armi a distanza.
- **Dati in tabella:** `DT_Items`; inventario iniziale nelle schede.
- **IA:** i nemici non usano oggetti.

### Modifiche

- **Asset oggetti** (`/Game/Items`):
  - `Consumables/HealingPotion` e `Throwables/Stone`: `SM_`, `MI_`, texture `T_*` e `DA_` (`BP_ItemDefinition`);
  - materiale comune `Items/Core/M_ItemPBR`, copia di `M_Rapier`.
- **Sorgenti** in `SourceArt/Items/...` e in `SourceArt/Characters/<Nome>/Drink|Throw`.
- **Animazioni:** `A_<Nome>_Drink` e `A_<Nome>_Throw` per Ezio, Nephilim, Zestial, Dreyfus e Occhio Torvo, importate con Interchange sui rispettivi scheletri.
- **Dati:**
  - nuova struttura `S_Item` e tabella `DT_Items`;
  - `S_CombatSheet`: campi `StrMod` e `Items`. Gli alleati partono con `HealingPotion:2,Stone:3`, i nemici senza oggetti.
- **`BP_CombatUnit`:**
  - componente `HandItemMesh`;
  - variabili `DrinkAnim` e `ThrowAnim`, impostate nei figli;
  - evento `PlayItemFeedback`. La bevuta usa la mano sinistra e il segmento 1,8–6 s del clip a 2×. Il lancio usa la mano destra e il segmento da 0,8 s a 1,3×, con rilascio a 0,63 s; le armi sono nascoste durante il lancio.
- **`BP_CombatBolt`:**
  - `SetItemLook` imposta mesh e materiale dell'oggetto;
  - con `FromHand` il proiettile parte dalla mano.
- **`BP_CombatController`:**
  - nuove funzioni: `LoadItems`, `ParseQty`, `InvIndex`, `ItemQty`, `UnitItemTotal`, `ItemBlock`, `SelectItem`, `UsePotion`, `ThrowCheck`, `ThrowHitInfo`, `TryThrow`, `ItemClick`, `ItemPreview`;
  - evento `ThrowRelease`;
  - tasti Z (pozione; premuto due volte la beve), X (sasso) e I (inventario);
  - funzioni modificate: `LoadSheets`, `ClickCommand`, `UpdatePreview`, `StartTurn`, `CancelSpell`, `SelectSpell`, `ToggleShove`, `ToggleJump`, `ToggleRanged`;
  - `RollSpellAttack`: svantaggio a lunga gittata tramite `ThrowDis`. Correzione: il controllo della mischia ora richiede `SpellSel ≥ 0`.
- **`BP_CombatHUD`:**
  - barra degli oggetti con quantità, sopra la barra degli incantesimi;
  - pulsante e pannello "Inventario del gruppo" (`DrawItemBar`, `DrawInventory`);
  - `IsPointOverUI` e i clic aggiornati.
- **Zip Meshy:** cancellati da `Content/Items` e `Content/Characters` (12 file), dopo aver controllato che gli FBX fossero estratti in `SourceArt`.

### Verifiche

- **Compilazione:** controller, HUD, unità e proiettile compilati con avvisi come errori e salvati; nessun pacchetto sporco. L'EventGraph del controller conserva i 35 eventi precedenti invariati, più 4 nuovi. Quello dell'unità conserva tutti gli eventi.
- **PIE, dati:** quantità e Forza caricate correttamente.
- **PIE, lancio:**
  - Zestial sulla Guardia 3 a 7,2 m: svantaggio, +3, CA 17, un attacco consumato e un sasso in meno; anteprima "Colpire 12% (svantaggio)";
  - Dreyfus adiacente alla Guardia 1: svantaggio, −1;
  - copertura totale rifiutata;
  - il proiettile usa `SM_Stone` e `MI_Stone` e parte dalla mano (evento `ThrowRelease` chiamato direttamente con un colpo mancato).
- **PIE, pozione:**
  - Zestial beve con il tasto Z premuto due volte: azione bonus consumata, una pozione in meno, registro aggiornato;
  - rifiuto per un alleato oltre 1,5 m e per i nemici;
  - il clic destro annulla l'oggetto.
- **Immagini ispezionate:** barra degli oggetti, pannello dell'inventario, Zestial ed Ezio che portano la pozione alla bocca, posa di lancio. Il sasso in mano è piccolo e poco visibile.
- **Effetti delle prove** (solo stato di PIE): Dreyfus teletrasportato vicino alla Guardia 1; 12 danni di prova a Nephilim con `ApplyHit`.
- **Non verificati:**
  - la cura effettiva di un alleato ferito: la prova si è fermata con Ezio a 1,75 m;
  - la rianimazione di un alleato a terra con la pozione;
  - un lancio a segno con il danno applicato.
- **Difetti noti:**
  - il messaggio "l alleato" è senza apostrofo;
  - il testo del tiro mostra "+ -1";
  - il registro della cura riporta il valore tirato anche quando gli HP sono già al massimo.
- **Documenti:** `CombatPrototype.md` e `CONSTITUTION.md` non sono ancora aggiornati per questa voce.
- PIE è fermo.


## 064 — 2026-11-26 — Traslazione della camera in partita con WASD

Autore: Codex
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto il WASD per la camera in partita. I tasti traslano l'inquadratura sul piano rispetto al suo orientamento a 9 m/s, con velocità uniforme in diagonale. Lo scostamento massimo è di 12 m e C ricentra sull'unità attiva.

### Modifiche

- In `BP_CombatController`, `UpdateCameraZoom` aggiorna anche lo scostamento orizzontale dello Spring Arm di ogni unità. Lo scostamento è condiviso fra le unità. Il movimento delle unità resta al clic.
- Aggiornati `CombatPrototype.md` e `CONSTITUTION.md`.

### Verifiche

- Controller compilato con avvisi trattati come errori e salvato. Riletto il grafo generato.
- PIE su `Lvl_CombatPrototype`: provati i quattro tasti e W+D. Verificati lo spostamento della camera con pawn fermo, il limite a 1.200 cm, il ricentramento con C, lo scostamento condiviso fra gli Spring Arm e lo zoom con la rotellina.
- Il log di script consultato non riportava errori pertinenti. Non ripetuti il trascinamento con il tasto centrale, il cambio turno con traslazione attiva e la build pacchettizzata. PIE fermato.

## 065 — 2026-11-26 — Lancio del sasso, pozione agli alleati e clic sul nemico

Autore: Codex
Tipo: Correzione
Stato: Attuale

### Richiesta e scelte

Allineare il gesto al bersaglio, rendere il sasso molto più piccolo e usare una parabola che tenga conto della Forza. Riutilizzare temporaneamente il gesto di lancio per passare la pozione e rendere più preciso il clic d'attacco.

### Modifiche

- `BP_CombatUnit` compensa di 55° la direzione del gesto mentre riproduce la clip di lancio e ripristina la rotazione della mesh alla fine. L'orientamento dell'attore rimane verso il bersaglio.
- `BP_CombatController` e `BP_CombatBolt` catturano la posizione della mano al rilascio. La pietra è circa un terzo della dimensione precedente in mano e in volo. Il volo dura 0,45 s, con un arco più teso al crescere del modificatore di Forza e più alto all'aumentare della distanza, entro 30–340 cm sopra la retta. L'esito si applica all'arrivo.
- `UsePotion` usa la bevuta per sé e il gesto di lancio verso gli altri alleati. `ClickCommand` e `UpdatePreview` richiedono un riscontro diretto sul nemico. Rimosso il raggio di aggancio di 100 cm per gli attacchi ordinari.
- Aggiornati `CombatPrototype.md` e `CONSTITUTION.md`.

### Verifiche

- Compilati con avvisi come errori e salvati controller, unità e proiettile. Riletti gli EventGraph e confrontati con lo stato iniziale. Le sole differenze riguardano gli eventi modificati.
- In PIE, con posizioni e tiri di prova, osservati la posa di Ezio in viewport, la parabola del lancio di Dreyfus, le scale in mano e in volo e il danno di Ezio applicato dopo il volo. La pozione ha rialzato un alleato da 0 a 6 PF con il gesto di lancio. La mesh ha recuperato il suo orientamento iniziale al termine.
- Anteprima provata direttamente sul nemico e sul terreno a 75 e 95 cm. Il comando sul terreno ha tentato di muovere l'unità, con destinazione rifiutata dalla navigazione nel punto provato. Il clic diretto è entrato nel ramo d'attacco e ha segnalato l'azione già spesa.
- Log di script senza errori pertinenti. Non ripetuti in questa prova la bevuta su sé stessi, il lancio mancato e la build pacchettizzata. PIE fermato.

## 066 — 2026-11-26 — Traiettorie visibili per raggi, salto, Palla di fuoco e sasso

Autore: Codex
Tipo: Correzione / Funzionalità
Stato: Attuale

### Richiesta e scelte

Correggere la direzione dei raggi di Deflagrazione occulta, mostrare l'arco del salto anche fuori portata e aggiungere la linea di mira a Palla di fuoco. Rendere leggibile il volo del sasso e distinguere la condizione Prono dalla caduta a 0 PF.

### Modifiche

- `BP_CombatBolt` usa una traiettoria allineata al bersaglio per i proiettili magici. I raggi mancati terminano 40 cm prima del bersaglio lungo lo stesso asse orizzontale. La pietra lascia particelle luminose color ambra lungo la parabola esistente, con vita di 0,18 s.
- `BP_CombatHUD` disegna l'intera parabola del salto verde se il salto è valido, rossa se è bloccato. L'anteprima di Palla di fuoco aggiunge al cerchio una linea fra l'incantatore e il centro selezionato.
- `BP_CombatController.ApplyProne` porta i personaggi direttamente nella posa prona, con indicazione `PRONO`. La riproduzione della clip di caduta resta associata ai colpi che portano a 0 PF. Aggiornata la guida `CombatPrototype.md`.

### Verifiche

- Compilati con avvisi come errori e salvati proiettile, HUD e controller.
- PIE con tiri e posizioni di prova: due raggi di Deflagrazione su bersagli distinti, entrambi con danno. Misurato anche un proiettile magico mancato sullo stesso asse e 40 cm più corto. Sul sasso rilevate particelle in volo e rimozione automatica a fine effetto.
- Controllati i punti del salto a 1,6 m e oltre portata, e ispezionate in viewport la parabola rossa e l'anteprima di Palla di fuoco con cerchio e linea.
- Su Nephilim, un colpo non letale ha lasciato 46 PF e restituito il controllo all'Animation Blueprint. Applicando Prono a 46 PF è stata impostata direttamente la posa a fine clip con `IsDefeated` falso. Non riprovati la caduta a 0 PF, il rialzarsi e una partita completa. Il log di script consultato non mostrava errori pertinenti. PIE fermato.

## 067 — 2026-11-26 — Correzioni dei testi degli oggetti, verifiche in PIE e documentazione dell'inventario

Autore: Claude Code
Tipo: Correzione / Verifica / Documentazione
Stato: Attuale

### Richiesta e scelte

Questa voce chiude la voce 063. Corregge i tre difetti noti elencati lì e completa le verifiche rimaste aperte. Documenta anche l'inventario nella guida e nella costituzione.

Le correzioni ai testi sono state fatte e salvate prima delle voci 064–066 di Codex, ma vengono registrate solo ora. Prima di scrivere questa voce ho controllato che le modifiche di Codex non le avessero sovrascritte. `UsePotion` contiene sia le mie correzioni sia il passaggio con il gesto di lancio della voce 065.

### Modifiche

- **Testi in `BP_CombatController`:**
  - `RollSpellAttack`: il bonus d'attacco si scrive `+ N` oppure `- N`, quindi non compare più "+ -1".
  - `ItemClick`: il messaggio dell'alleato lontano è "l'alleato deve essere entro 1,5 m", con l'apostrofo.
  - `UsePotion`: la nuova variabile locale `Gain` è la cura effettiva. Vale l'intera cura se l'alleato era a terra, altrimenti il minimo fra la cura e gli HP mancanti. Se `Gain` è minore della cura tirata, il registro aggiunge "(recuperati N, HP al massimo)". Il messaggio di stato riporta `Gain`.
- **`CombatPrototype.md`:**
  - nei comandi: la barra degli oggetti, la doppia pressione di Z e X e il tasto I;
  - una nuova sezione "Inventario e oggetti in combattimento", con dati, controller, pozione, sasso, feedback e HUD;
  - aggiornata la frase che diceva che non esisteva un inventario grafico.
- **`CONSTITUTION.md`:** aggiunta la regola degli oggetti consumabili, cioè la pozione come azione bonus e il sasso al posto di un attacco con Forza.

### Verifiche

- **Controller:** compilato con gli avvisi trattati come errori e salvato prima delle voci di Codex. Ho riletto in DSL `UsePotion`, `ItemClick` e `RollSpellAttack` dopo le voci 064–066 e le correzioni sono presenti. In editor non risultavano pacchetti modificati e non salvati.
- **PIE su `Lvl_CombatPrototype`, con interventi diretti di prova:**
  - **Pozione su un alleato lontano:** compare il messaggio "Pozione di guarigione: l'alleato deve essere entro 1,5 m.".
  - **Pozione bevuta da ferito:** con 3 danni di prova applicati a Dreyfus (37 → 34 HP) e Z premuto due volte, Dreyfus beve. Registro: "Dreyfus beve Pozione di guarigione 2d4+2: dadi 8 + 2 = +10 HP (recuperati 3, HP al massimo)". Stato: "Dreyfus +3 HP." Gli HP tornano a 37 su 37, le pozioni passano da 2 a 1 e l'azione bonus risulta spesa.
  - **Sasso lanciato da Dreyfus:** dalla sua posizione iniziale tutti i nemici erano in copertura totale e il lancio è stato rifiutato correttamente.
  - **Sasso lanciato da Occhio Torvo** su Guardia 1 a 6,5 m: l'anteprima mostra "Colpire 2% (svantaggio) | danno 1d4-1". Registro: "d20 con svantaggio (4, 12) 4 - 1 = 3 contro CA 17 - MANCATO". I sassi passano da 3 a 2.
- **Verificato da Codex nella voce 065, non ripetuto qui:** la rianimazione con la pozione e un lancio a segno con il danno applicato.
- **Non verificati:**
  - la cura di un altro alleato ferito ma non a terra: è stata provata solo su sé stessi;
  - un lancio a segno con modificatore negativo;
  - una partita completa.
- Durante la prova si sono susseguiti i turni automatici dei nemici, ma non ho controllato errori nel log di script. PIE è fermo.

## 068 — 2026-11-27 — Esplorazione con gruppo di cinque, ingaggio a vista e ritorno dopo lo scontro

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha chiesto di preparare l'esplorazione in stile Baldur's Gate 3. A differenza di BG3 il gruppo ha cinque personaggi, cioè i nostri eroi.

Questa voce realizza il primo traguardo proposto all'utente: camminare in gruppo, farsi vedere, combattere e tornare a esplorare. Riposo, interazioni, sorpresa e Furtività in esplorazione restano per le voci successive.

L'arena di solo combattimento rimane com'era. L'esplorazione ha una mappa propria e un controller figlio, e la disposizione delle unità è stata spostata dai grafi ai dati del controller.

Prima di iniziare è stato fatto il commit `4a981a3` delle voci 062–067, su richiesta dell'utente.

### Modifiche

- **`BP_CombatController`, disposizione da dati:**
  - nuovi array `SpawnClassPaths`, `SpawnLocs`, `SpawnYaws`, `SpawnNames`, `SpawnRows` e `SpawnGroups`, più `SpawnAllies` e `StartExploring`;
  - `BeginPlay` crea le unità da questi array (classe caricata da percorso), e `LoadSheets` legge le righe da `SpawnRows`;
  - i valori predefiniti riproducono l'arena.
- **`BP_CombatController`, modalità esplorazione.** Nuove variabili `Exploring`, `Leader`, `Engaged`, `Group`, `FollowClock` e `ReturnClock`. Nuove funzioni:
  - `StartExploration`;
  - `SetLeader`, che possiede il personaggio guidato e assegna un `AIController` agli altri;
  - `UpdateFollowers`, la formazione su due file;
  - `CheckEngage`, il controllo della vista dei nemici;
  - `StartCombat`;
  - `ExploreTick`, `ExploreClick`, `EndCombat` e `UpdateCombatEnd`.
  - Il Tick esegue l'esplorazione al posto del ciclo di combattimento. I tasti F1–F5 cambiano il personaggio guidato.
- **`BP_CombatController`, adattamenti allo scontro parziale:**
  - `RollInitiative` ordina solo le unità ingaggiate;
  - `EndTurn` cicla sulla lunghezza di `TurnOrder` ed è inattivo in esplorazione;
  - `TeamDefeated` conta solo i nemici ingaggiati;
  - `CanAct` è falso in esplorazione;
  - `ClickCommand` passa a `ExploreClick`;
  - `AIShoveValue` ignora i nemici non ingaggiati;
  - `StartCombat` registra l'iniziativa prima del primo turno;
  - nella mappa di esplorazione il messaggio di vittoria dice "scontro vinto, si torna all'esplorazione".
- **`BP_CombatHUD`:**
  - nuova `DrawPartyBar`: ritratti F1–F5 con HP, personaggio guidato in oro, stato e clic per cambiare personaggio;
  - in esplorazione si disegnano solo party bar, registro, inventario e coni;
  - `IsPointOverUI` considera solo party bar e inventario;
  - la barra dell'iniziativa e la sua larghezza usano la lunghezza di `TurnOrder`, non il numero di unità.
- **Nuovi asset:**
  - `BP_ExploreController`, figlio con 5 eroi, Guardie 1–2 (gruppo 1), Guardie 3–4 e Fanatico (gruppo 2);
  - `BP_ExploreGameMode`, duplicato di `BP_CombatGameMode` con quel controller;
  - `Lvl_Exploration`, livello non partizionato di circa 90 × 32 m in tre zone separate da tramezzi alti 3 m con varchi, con coperture di prototipo e NavMesh.
- **Documenti:** `CombatPrototype.md` (nuova sezione Esplorazione, avvio e tabella asset) e `CONSTITUTION.md` (mappa di esplorazione, regola dell'esplorazione con cinque personaggi, eccezione RVO per i seguaci).

### Verifiche

- **Compilazione:** controller, HUD, controller figlio e GameMode compilati con gli avvisi trattati come errori, poi salvati insieme al livello. Dopo la ricostruzione completa l'EventGraph del controller ha 44 eventi, i 39 precedenti più 5 tasti, e il diff conferma che sono cambiati solo Tick, `BeginPlay` e i nuovi tasti.
- **PIE su `Lvl_CombatPrototype`, regressione:**
  - con la disposizione letta dai dati risultano identici classi, posizioni, orientamenti, nomi, HP e iniziativa delle 9 unità;
  - provati due round di turni, compresi quelli dell'IA;
  - la vittoria forzata resta definitiva e non porta all'esplorazione.
- **PIE su `Lvl_Exploration`, con ordini e danni di prova applicati da script:**
  - **Avvio:** si parte in esplorazione con Ezio guidato e quattro `AIController` sui seguaci.
  - **Movimento:** dopo uno spostamento il gruppo segue in formazione; immagine ispezionata, con party bar leggibile.
  - **Cambio di personaggio:** passando a Zestial il controller del giocatore lo possiede ed Ezio riceve un `AIController`.
  - **Ingaggio a vista:** attraversando il varco, "Guardia 2 vede Zestial" (in un'altra prova "vede Ezio"). Sono ingaggiati 5 alleati più Guardie 1–2, e l'ordine dei turni ha 7 unità. Il gruppo 2 resta fuori.
  - **Barra dell'iniziativa:** prima mostrava 3 riquadri "Ezio" in più. È stata corretta e riverificata nell'immagine.
  - **Ritorno all'esplorazione:** con Nephilim a terra e le due guardie sconfitte, dopo circa 3 s il gioco torna all'esplorazione. Nephilim è a 1/49 HP e in piedi, `Engaged` è azzerato e i seguaci hanno di nuovo i controller IA; immagine ispezionata.
  - **Ingaggio con il clic:** cliccando su Guardia 3 parte lo scontro con il solo gruppo 2, cioè 5 alleati più Guardie 3–4 e Fanatico.
- **Log:** gli unici avvisi di script erano gli accessi fuori indice a `TurnOrder` della barra dell'iniziativa nella prima prova, poi corretti. Nelle prove successive non ci sono nuovi avvisi né errori di esecuzione.
- **Non verificati:**
  - uno scontro intero giocato in esplorazione, con l'IA delle guardie che si avvicina dal punto d'ingaggio;
  - la sconfitta in esplorazione;
  - il cambio di personaggio con il clic sul ritratto e con F1–F5 da tastiera, provato solo via `SetLeader`;
  - la formazione lungo i varchi stretti e contro i muri;
  - i seguaci di velocità diverse: Ezio a 290 cm/s può restare indietro;
  - il comportamento dei gruppi non ingaggiati se lo scontro si sposta vicino a loro;
  - la build pacchettizzata.
- PIE è fermo.

## 069 — 2026-11-27 — Giro dei turni corretto, furtività del gruppo, sorpresa e camminata accucciata

Autore: Claude Code
Tipo: Correzione / Funzionalità
Stato: In parte sostituito da 071 (prova di Furtività e clip accucciate) e 072 (inizio nascosto)

### Richiesta e scelte

L'utente ha segnalato che, dopo il primo giro di iniziativa in esplorazione, Ezio (primo nell'ordine) giocava tre turni invece di uno. Ha chiesto di correggere il problema e poi di proseguire in autonomia con ciò che manca, citando la sorpresa, l'interazione con gli oggetti e la camminata accucciata per i personaggi nascosti.

- **Causa del bug:** `EndTurn` chiudeva il giro quando `TurnPos` raggiungeva `UnitCount` (10 unità), ma dalla voce 068 `TurnOrder` contiene solo le unità ingaggiate (7). Le posizioni 7, 8 e 9 leggevano fuori dall'array, che restituisce 0, cioè Ezio. Nella voce 068 erano state corrette la barra dell'iniziativa e `RollInitiative`, non i due confronti di `EndTurn`.
- **Furtività in esplorazione:** si attiva con N, lo stesso tasto di Nascondersi in combattimento. Una prova per alleato contro la Percezione passiva di ciascun nemico, come per Nascondersi. Regola della casa: entro 3 m chi è in vista viene sempre notato, in modo che avvicinarsi di fronte non resti impunito.
- **Sorpresa come in 5e:** solo se lo scontro parte dal giocatore e solo per i nemici che non hanno notato nessuno. Se lo scontro parte da un nemico, nessuno è sorpreso.
- **Inizio nascosto:** gli alleati in furtività partono nascosti solo se fuori vista. La regola di Nascondersi del prototipo richiede di non essere visti, e `RevealCheck` scoprirebbe subito chi è nel cono.
- **Clip accucciate:** si usano quelle già importate di ciascun eroe. Ezio ha solo clip laterali: si usa quella con l'arma, ruotata di 90°.

### Modifiche

- **`BP_CombatController`:**
  - `EndTurn`: entrambi i controlli di fine giro usano la lunghezza di `TurnOrder`;
  - nuove variabili `PartySneak`, `Ambush`, `SneakRoll[]`, `Surprised[]`, dimensionate in `LoadSheets`;
  - nuove funzioni `ToggleSneak` (prove, banner, stato), `Detects` (vista più furtività) e `UpdateSneak`, che imposta `Sneaking` sulle unità e, in esplorazione, 170 cm/s agli alleati in furtività;
  - `CheckEngage` usa `Detects`;
  - `ExploreClick` imposta `Ambush` prima di `StartCombat`;
  - `StartCombat` tira l'iniziativa, poi assegna sorpresa (con "SORPRESO", reazione tolta e registro) e occultamento iniziale (con "NASCOSTO"), infine spegne furtività e `Ambush`;
  - `MoveSpeed` è 0 per i sorpresi;
  - `StartTurn` toglie azione e azione bonus al sorpreso e lo annuncia;
  - `EndTurn` toglie la sorpresa e restituisce la reazione;
  - `RevealCheck` ed `ExploreTick` chiamano `UpdateSneak`;
  - il tasto N chiama anche `ToggleSneak`, che fuori dall'esplorazione non fa nulla.
- **`BP_CombatUnit`:**
  - variabili `CrouchAnim` (aggiunta con l'API Python dell'editor, perché lo strumento `AddVariable` non accetta riferimenti a oggetti), `CrouchYaw`, `CrouchRate`, `Sneaking`, `CrouchPlaying` e `CrouchBaseYaw`;
  - funzioni `UpdateCrouch`, chiamata dal Tick, e `CrouchStep`.
- **Figli `BP_CombatUnit_<Nome>`:** `CrouchAnim`, `CrouchYaw` (Ezio 90) e `CrouchRate` 150 per i cinque eroi.
- **`Lvl_Exploration`:** NavMesh ricostruito e salvato nel livello. Durante la diagnosi del movimento fermo è emerso che, all'avvio di PIE, il NavMesh dinamico impiega qualche secondo a ricostruirsi; le prove precedenti erano partite troppo presto. Non si trattava di un difetto del livello.
- **Documenti:** `CombatPrototype.md` (comandi, sottosezione "Furtività e sorpresa", camminata accucciata in Nascondersi) e `CONSTITUTION.md` (regola della furtività e della sorpresa).

### Verifiche

- **Compilazione:** `BP_CombatController`, `BP_ExploreController` e `BP_CombatUnit` compilati con gli avvisi trattati come errori e salvati, insieme ai cinque figli delle unità. Il diff dell'EventGraph del controller mostra solo l'aggiunta a N, con 44 eventi; l'EventGraph dell'unità ha 9 eventi e una chiamata a `UpdateCrouch`.
- **PIE su `Lvl_Exploration`, giro dei turni:** con 7 partecipanti la sequenza registrata è 0, 1, 6, 4, 3, 5, 2 nel round 1, la stessa nel round 2, poi 0 e 1 nel round 3. Ezio non si ripete più.
- **PIE, furtività:**
  - con `ForcedD20` 20 il banner mostra le prove (Ezio 30, gli altri 20–22);
  - i cinque eroi hanno `Sneaking` e `CrouchPlaying` veri e velocità massima 170;
  - immagini ispezionate da lontano e da vicino: tutti camminano accucciati, Ezio con la clip laterale ruotata.
- **PIE, sorpresa in vista:**
  - con furtività riuscita a 11 m dalle guardie e clic su Guardia 1, entrambe le guardie sono sorprese e perdono il turno; il turno passa da solo;
  - nel round 2 Guardia 1 agisce normalmente (Scatto) e la Runa della pietra di Nephilim reagisce;
  - le reazioni tornano disponibili.
- **PIE, sorpresa fuori vista:** dietro il tramezzo, guardie sorprese e cinque alleati che iniziano nascosti. L'immagine mostra "NASCOSTO", i tag nella barra dell'iniziativa e le pose accucciate in combattimento.
- **Correzioni durante le prove:**
  - il cast senza rami bloccava l'esecuzione;
  - il confronto con l'enum della modalità d'animazione non funzionava;
  - un ramo annullava la clip appena avviata;
  - `RollInitiative` azzerava `Hidden`.
- **Log:** nessun errore di esecuzione dei Blueprint trovato nel log dell'editor.
- **Non verificati:**
  - il ritorno all'Animation Blueprint quando un alleato viene scoperto in combattimento, verificato solo nel codice;
  - la camminata accucciata durante attacchi e reazioni;
  - la furtività fallita, cioè notati oltre 3 m con prova bassa;
  - la regola dei 3 m;
  - l'aspetto della clip laterale di Ezio in movimento prolungato;
  - le clip "con torcia" di Nephilim e Occhio Torvo, che tengono un braccio alzato anche senza torcia.

## 070 — 2026-11-27 — Forzieri, cancelli e riposo breve e lungo in esplorazione

Autore: Claude Code
Tipo: Funzionalità
Stato: In parte sostituito da 071 (clic su oggetti chiusi)

### Richiesta e scelte

Questa voce prosegue la richiesta della voce 069 di aggiungere ciò che manca, interazione con gli oggetti compresa.

- **Interazione:** in stile Baldur's Gate 3 si clicca l'oggetto e il personaggio guidato va a usarlo.
- **Serrature:** si forzano con l'Atletica del personaggio guidato. Le schede non hanno arnesi da scasso, quindi Ezio non ha ancora un vantaggio specifico.
- **Cancello:** sprofonda invece di ruotare, così basta un componente e il NavMesh dinamico si aggiorna togliendo la collisione.
- **Riposo come in BG3:**
  - due riposi brevi per ogni riposo lungo, con metà degli HP, perché le schede non hanno dadi vita;
  - capacità da riposo breve secondo 5e: Recuperare energie, Azione impetuosa, rune del Cavaliere runico, slot del patto del warlock;
  - Potenza del gigante e gli altri slot tornano solo con il riposo lungo.
  - Non ci sono provviste.
- **Oggetti di prototipo:** sono cubi colorati (`BasicShapeMaterial`), da sostituire con modelli veri più avanti.

### Modifiche

- **Nuovi asset in `/Game/CombatPrototype/Interactables/`:**
  - `BP_Interactable`: Actor con `Base` e `Lid`, creati con l'API Python dell'editor perché il toolset Blueprint non aggiunge componenti. Variabili per istanza `Kind`, `Label`, `Loot` e `LockDC`; `Opened` e lo stato dell'animazione nel Tick; evento `Open`; construction script per il cancello;
  - `MI_Chest`, `MI_ChestTrim` e `MI_Gate`.
- **`BP_CombatController`:**
  - funzioni `ClickObject`, `UseObject`, `ShortRest` e `LongRest`;
  - variabili `PendingObj` (riferimento ad Actor, aggiunta via Python), `PendingUse`, `ShortRests` e gli array `SlotsMax`, `SecondWindMax`, `ActionSurgeMax`, `GiantsMightMax`, `FireRuneMax`, `StoneRuneMax`, riempiti in `LoadSheets`, che riporta anche `ShortRests` a 2;
  - `ExploreClick` riconosce gli oggetti con `ClassIsChildOf`, senza un cast che fallirebbe sugli altri attori, e un clic sul terreno annulla l'uso in sospeso;
  - `ExploreTick` usa l'oggetto all'arrivo;
  - il tasto R chiama anche `ShortRest` e il nuovo evento P chiama `LongRest`; fuori dall'esplorazione non fanno nulla.
- **`BP_CombatHUD` / `DrawPartyBar`:** riquadro sinistro più largo, con i comandi (N, R e P) e i riposi brevi rimasti. Il titolo indica la furtività.
- **`Lvl_Exploration`:** "Cassa chiusa" (CD 12), "Forziere delle guardie" e "Cancello" nel varco nord del secondo tramezzo, nella cartella `Exploration/Interactables`. NavMesh ricostruito e livello salvato.
- **Documenti:** `CombatPrototype.md` (comandi, "Oggetti interattivi", "Riposo") e `CONSTITUTION.md` (regola di oggetti e riposo).

### Verifiche

- **Compilazione:** controller, controller figlio, HUD e `BP_Interactable` compilati con gli avvisi trattati come errori e salvati. L'EventGraph del controller passa da 44 a 45 eventi; il diff mostra solo R e P.
- **PIE su `Lvl_Exploration`, cassa:**
  - con il clic Ezio raggiunge la cassa;
  - con `ForcedD20` 1 la prova fallisce ("Atletica d20 1 = 1 contro CD 12 - fallito") e la cassa resta chiusa;
  - con 20 riesce: Pozione e Sasso di Ezio passano da 2/3 a 3/4 e il registro elenca il bottino;
  - immagine ispezionata: coperchio aperto sulla cerniera posteriore.
- **Prima prova fallita della cassa:**
  - era stata piazzata su un blocco esistente, a (3; 9 m);
  - il coperchio, figlio della base, ne ereditava la scala;
  - le modifiche dei componenti per istanza del cancello non venivano conservate.
  - Correzioni: il coperchio è stato agganciato alla radice, il construction script configura il cancello e la cassa è stata spostata a (6; −10 m). Seconda prova riuscita.
- **PIE, riposo:**
  - Nephilim portato a 10 HP: il riposo breve lo riporta a 35/49;
  - il terzo riposo breve è rifiutato;
  - il riposo lungo dà 49/49, rimette gli slot di Dreyfus (3/3/1 → 4/3/2) e riporta i riposi brevi a 2;
  - lo slot di 3° livello speso da Occhio Torvo torna con il riposo breve (1 → 2).
- **PIE, cancello:**
  - con il gruppo portato dietro le guardie, il percorso oltre il varco è parziale;
  - dopo il clic, "Cancello aperto: il passaggio e libero." e il percorso diventa completo;
  - Ezio attraversa il varco e Guardia 4 lo vede, avviando lo scontro con il gruppo 2;
  - immagine ispezionata.
- **Regressione su `Lvl_CombatPrototype`:** 12 turni con 9 unità, giro completo e nessuna sorpresa assegnata. Il log dell'editor, dal punto della prova, non contiene errori né accessi fuori indice.
- **Ritocchi successivi alle prove:** testo dell'Atletica con il bonus esplicito, registro del riposo breve accorciato, colori dei forzieri più scuri. Sono stati compilati ma non riverificati nell'immagine.
- **Non verificati:**
  - il clic reale del mouse sugli oggetti, simulato con `ClickObject` e `ExploreClick`;
  - l'uso in sospeso annullato da un clic sul terreno;
  - l'aspetto del cancello prima dell'apertura;
  - forzieri e cancelli durante uno scontro, quando il clic segue le regole di combattimento e gli oggetti non sono utilizzabili;
  - il riposo durante la furtività.
- PIE è fermo.

## 071 — 2026-11-27 — Camminata accucciata sul posto, coni in furtività, prova all'ingresso nel cono, menu degli oggetti

Autore: Claude Code
Tipo: Correzione / Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente ha segnalato quattro problemi, risolti in questa voce.

- **Camminata accucciata:** non era orientata nella direzione giusta e aveva il movimento relativo: a intervalli il personaggio sembrava tornare indietro per ripartire.
  - Causa verificata leggendo le ossa: le clip di Nephilim, Occhio Torvo ed Ezio non erano sul posto. Il bacino avanzava di circa 1,5 m per ciclo e al ricominciare tornava all'origine. Quella di Ezio era anche una camminata laterale ruotata di 90°.
  - Ezio non ha una camminata accucciata in avanti. Gli scheletri Meshy hanno però le stesse ossa e, confrontando la stessa clip Idle su Ezio e Zestial, le stesse rotazioni locali. Per questo la clip in avanti e sul posto di Zestial è stata trasferita a Ezio, Nephilim e Occhio Torvo copiando le rotazioni e scalando il bacino. La clip "con torcia" teneva comunque un braccio alzato.
- **Coni visivi:** in furtività si devono vedere i coni, altrimenti non si sa dove muoversi. Il disegno dei coni del combattimento ora vale anche in esplorazione quando la furtività è attiva.
- **Prova di Furtività:** l'utente chiedeva di verificare se entrando nel cono si tira Furtività contro Percezione. Nella voce 069 non era così: si tirava una sola volta premendo N. Ora la prova si tira entrando nel cono di ciascun nemico e si ripete a ogni nuovo ingresso, come in BG3.
- **Oggetti:** il clic deve essere sempre un tentativo di apertura, con un diniego se l'oggetto è chiuso, e il tasto destro deve aprire un menu con lo scasso.
  - Il menu offre anche Forza (Atletica), cioè il comportamento precedente del clic.
  - Il bonus agli arnesi da scasso è ricavato dal TS di Destrezza perché le schede non hanno un campo apposito; con le classi attuali coincide. Non è richiesto l'oggetto arnesi da scasso.

### Modifiche

- **Nuove animazioni** in `/Game/Characters/<Nome>/Animations/`, generate con l'API dell'editor e salvate:
  - `A_Ezio_Cautious_Crouch_Walk_Forward_inplace`, `A_Nephilim_Cautious_Crouch_Walk_Forward_inplace` e `A_OcchioTorvo_Cautious_Crouch_Walk_Forward_inplace`;
  - 33 fotogrammi a 30 fps, rotazioni da `A_Zestial_Cautious_Crouch_Walk_Forward_inplace`;
  - bacino scalato con il rapporto fra le altezze del bacino nelle rispettive clip `Walking`;
  - ossa in più di Occhio Torvo ferme sulla posa della sua camminata.
- **`BP_CombatUnit_<Nome>`:** `CrouchAnim` sulla clip in avanti per tutti e cinque, `CrouchYaw` 0, `CrouchRate` Ezio 78, Nephilim 165, Zestial 163, Dreyfus 160, Occhio Torvo 147. Le vecchie clip non sono state cancellate.
- **`BP_CombatUnit` / `CrouchStep`:** il limite della velocità di riproduzione passa da 1,8 a 2,5, perché Ezio, più piccolo, a 170 cm/s la riproduce a circa 2,2.
- **`BP_CombatController`, furtività:**
  - `Detects` riscritta e nuova `SneakCheck`, per la prova all'ingresso nel cono;
  - nuova `KnowsOf`, la stessa valutazione senza tiro, usata da `StartCombat` per la sorpresa. Nella prima prova `StartCombat` usava `Detects` e faceva tirare tutte le coppie al momento dell'avvio;
  - `SeesParty` serve all'HUD;
  - `ToggleSneak` non tira più e prepara `SneakPass`;
  - `SneakRoll` non è più usata da nessun grafo; la variabile è rimasta nel Blueprint e `LoadSheets` non la dimensiona più.
- **`BP_CombatController`, oggetti:**
  - `UseObject` e `ClickObject` hanno il parametro `Mode`: 0 apri, 1 scassina, 2 forza;
  - nuove `ToolsBonus`, `ObjectMenu`, `OpenMenuFor` e `ObjectAction`;
  - variabili `PendingMode`, `MenuOpen`, `MenuObj` (riferimento ad Actor, aggiunta via Python), `MenuX` e `MenuY`;
  - `ExploreClick` passa il modo 0 e chiude il menu sui clic fuori dall'HUD; `ExploreTick` passa `PendingMode`;
  - l'evento del tasto destro chiama `ObjectMenu` in esplorazione e `CancelSpell` altrimenti. L'EventGraph resta di 45 eventi e il diff mostra solo questo ramo.
- **`BP_CombatHUD`:**
  - nuova `DrawObjectMenu`, chiamata in esplorazione, con le variabili `MenuBX`, `MenuBY`, `MenuBW` e `MenuBH`;
  - `IsPointOverUI` include il menu;
  - `ReceiveHitBoxClick` gestisce `ObjOpen`, `ObjPick` e `ObjForce`;
  - `DrawVisionCones` disegna i coni anche in esplorazione con la furtività attiva, rossi se il nemico ha in vista un alleato.
- **Documenti:** `CombatPrototype.md` (camminata accucciata, furtività, oggetti, comandi) e `CONSTITUTION.md` (regole di furtività e oggetti). Le voci 069 e 070 sono segnate come in parte sostituite.

### Verifiche

- **Compilazione:** controller, controller figlio, HUD, `BP_CombatUnit` e i cinque figli compilati con gli avvisi trattati come errori e salvati. Alla fine non restano pacchetti da salvare.
- **Durante il lavoro l'editor si è chiuso per memoria esaurita** (43 GB virtuali dopo la lunga sessione), mentre leggeva tutti i grafi del controller. Le animazioni erano già salvate; l'editor è stato riavviato e le modifiche successive sono state applicate dopo il riavvio. Al primo PIE dopo il riavvio il NavMesh non si è costruito e nessuno si muoveva; al secondo avvio funzionava.
- **PIE su `Lvl_Exploration`, camminata accucciata:**
  - durante la marcia in furtività la distanza del bacino di Ezio lungo la direzione di marcia oscilla fra 5,5 e 10,8 cm, con il periodo del passo e senza salti all'indietro; per Nephilim fra 11,7 e 22,7 cm;
  - velocità di riproduzione di Ezio 2,18;
  - immagini ispezionate: personaggi accucciati e rivolti nella direzione di marcia.
- **PIE, coni:** con la furtività attiva i coni gialli delle guardie compaiono e sono tagliati dai muri; immagine ispezionata.
- **PIE, prova nel cono:**
  - con `ForcedD20` 20 il gruppo entra nei coni delle guardie 1 e 2: dieci coppie con esito "non visto", registro del tipo "Nephilim nel cono di Guardia 2: Furtivita d20 20 + 1 = 21 contro Percezione passiva 12 - non visto", e nessuno scontro;
  - con `ForcedD20` 1, dopo aver riattivato la furtività, i tiri falliscono e parte lo scontro ("Guardia 1 vede Ezio").
  - Il fallimento è stato provato prima dell'introduzione di `KnowsOf`, che non è stato riprovato in PIE.
- **PIE, cassa chiusa:**
  - il clic sinistro porta Ezio alla cassa e mostra "Cassa chiusa: chiuso a chiave…", con la riga nel registro; la cassa resta chiusa;
  - il menu (`OpenMenuFor`) mostra Apri, "Scassina (arnesi da scasso) d20 +7 contro CD 12: 80%" e "Forza (Atletica) d20 +0 contro CD 12: 45%"; immagine ispezionata;
  - Forza con 1: "Atletica d20 1 + 0 = 1 contro CD 12 - fallito";
  - Scassina con 20: "Arnesi da scasso d20 20 + 7 = 27 contro CD 12 - riuscito", cassa aperta, Pozione e Sasso di Ezio da 2/3 a 3/4; immagine ispezionata.
  - La prima versione del testo mostrava "d20 10" per un argomento fuori posto ed è stata corretta.
- **Regressione su `Lvl_CombatPrototype`:** 12 turni con 9 unità senza errori nel log, coni nascosti come prima (V).
- **Non verificati:**
  - il tasto destro e i clic sul menu con il mouse reale: il menu è stato aperto con `OpenMenuFor` e le voci chiamate con `ObjectAction`;
  - la chiusura del menu con un clic sul terreno;
  - la sorpresa con `KnowsOf` dopo un ingresso riuscito nel cono;
  - la camminata accucciata di Dreyfus e Occhio Torvo nell'immagine ravvicinata;
  - lo scivolamento dei piedi, perché le velocità `CrouchRate` sono stime;
  - la camminata accucciata durante lo scontro, quando un eroe è nascosto.
- PIE è fermo.

## 072 — 2026-11-27 — Alleati non scoperti fuori dal combattimento, come in Baldur's Gate 3

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente chiede il comportamento di Baldur's Gate 3:

- chi non viene scoperto resta in esplorazione e si può usare mentre lo scontro resta fermo, senza iniziativa e fuori dal giro dei turni;
- entra quando attacca o viene scoperto;
- se entra attaccando parte con l'azione, o l'azione bonus, consumata.

Scelte:

- **Esclusione all'avvio:** è fuori chi, con la furtività attiva, nessun nemico ingaggiato ha notato secondo `KnowsOf` della voce 071. Chi attacca con il clic entra sempre. Senza furtività entrano tutti, come prima.
- **Guida libera solo nel turno di un alleato**, cioè quando lo scontro attende il giocatore: è il momento in cui lo scontro "resta fermo". Durante i turni nemici chi è fuori non si guida, ma può essere scoperto da un nemico che si muove.
- **Iniziativa all'ingresso:** viene tirata e l'alleato è inserito nell'ordine senza cambiare il turno in corso. Se si inserisce prima della posizione attuale, agisce dal round successivo.
- **Esclusi dai bersagli tramite `Hidden`:** gli alleati fuori combattimento sono anche nascosti, perché l'IA esclude già i nascosti da attacchi, tiri e incantesimi. `RevealCheck` non li rivela e per loro conta solo la prova di Furtività nel cono, come in esplorazione.
- **Ingresso con l'attacco:** è previsto solo l'attacco in mischia, con l'azione spesa. Il caso dell'azione bonus è predisposto (`JoinSpent` 2) ma nessun gesto attuale lo usa.

### Modifiche

- **`BP_CombatController`, nuove variabili:** `OutCombat` (bool[]), `JoinSpent` (int[]), dimensionate in `LoadSheets`; `FreeUnit` (predefinito −1 nelle CDO del controller e del figlio, e azzerato in `LoadSheets` e `StartExploration`), `FreePending` e `FreeTarget`.
- **Nuove funzioni:**
  - `SplitParty` divide gli alleati all'avvio;
  - `AnyOutCombat`;
  - `SelectFree` / `ExitFree` per la guida libera, con possesso, ostacolo del NavMesh tolto e rimesso e attesa del NavMesh al ritorno;
  - `FreeClickCommand` per i clic durante la guida libera;
  - `FreeAttack` per l'attacco di sorpresa;
  - `JoinCombat` per l'ingresso con iniziativa e inserimento ordinato in `TurnOrder` e `TurnPos`;
  - `OutCombatTick` per la scoperta ogni 0,2 s e l'attacco all'arrivo.
- **Funzioni modificate:**
  - `StartCombat` chiama `SplitParty`. Chi è fuori diventa nascosto senza il messaggio "inizia nascosto", e la furtività resta attiva se qualcuno è fuori. Lo stato indica come guidarli;
  - `StartTurn` consuma `JoinSpent`; `EndTurn` chiama `ExitFree`; `ApplyHit` fa entrare un alleato fuori combattimento colpito;
  - `RevealCheck` e `CanOpportunityReact` ignorano gli alleati fuori combattimento;
  - `UnitTag` mostra "FUORI COMBATTIMENTO";
  - `StartExploration` azzera lo stato.
- **EventGraph:**
  - il clic sinistro chiama `FreeClickCommand` durante la guida libera;
  - F1–F5 in combattimento chiamano `SelectFree`;
  - il Tick del combattimento chiama `OutCombatTick`.
  - Il diff mostra solo questi rami e il numero di eventi resta 45.
- **`BP_CombatHUD`:**
  - `DrawUnitFeedback` scrive "(fuori combattimento)" nella targhetta;
  - `DrawVisionCones` disegna i coni anche in combattimento finché la furtività del gruppo è attiva e li colora con `SeesParty`.
- **Documenti:** `CombatPrototype.md` ("Alleati fuori combattimento", sostituisce il paragrafo "Inizio nascosto"; comandi F1–F5) e `CONSTITUTION.md` (regola dello scontro e degli alleati non scoperti).

### Verifiche

- **Compilazione:** controller, controller figlio e HUD compilati con gli avvisi trattati come errori e salvati. Alla fine non restano pacchetti da salvare.
- **Crash dell'editor:** la lettura DSL del grafo `RollAttack` fa esaurire la memoria all'editor. È successo due volte: è anche la causa del crash registrato nella voce 071. `RollAttack` non è stato letto né modificato; l'editor è stato riavviato.
- **PIE su `Lvl_Exploration`, avvio:** gruppo in furtività con `ForcedD20` 20, poi Ezio attacca Guardia 1 con il clic.
  - `TurnOrder` [Ezio, Guardia 1, Guardia 2]; Nephilim, Zestial, Dreyfus e Occhio Torvo fuori combattimento e nascosti;
  - le guardie sono sorprese;
  - stato con l'indicazione del tasto F.
- **Guida libera e attacco di Nephilim:**
  - nel turno di Ezio, `SelectFree(1)` seleziona Nephilim;
  - spostato dietro Guardia 1 e in portata, `FreeAttack(5)` colpisce: HP da 58 a 47;
  - Nephilim entra con iniziativa 12 in posizione 3 senza cambiare il turno di Ezio, con `JoinSpent` 1;
  - al suo turno: azione non disponibile, attacchi 0, azione bonus disponibile, stato "azione gia spesa entrando in combattimento".
- **Scoperta di Zestial:** messo a 2,3 m davanti a Guardia 2 durante la guida libera, viene scoperto entro 0,2 s ("Guardia 2 scopre Zestial"), entra con iniziativa 5 senza spese e la guida libera termina. Immagine ispezionata: barra dell'iniziativa con i nuovi ingressi.
- **Seconda prova, dopo le correzioni:**
  - targhette "(fuori combattimento)" e camera sul personaggio guidato, immagine ispezionata;
  - il tiro dell'attacco di sorpresa di Dreyfus è nel registro e nel banner: "d20 con vantaggio (15, 1) 15 + 2 = 17 contro CA 17 - COLPITO | … | Dreyfus entra in combattimento: iniziativa 6 (azione gia spesa per questo round)". Nella prima prova questo testo veniva sovrascritto.
- **Vittoria con due alleati ancora fuori:** ritorno all'esplorazione con `OutCombat` tutto falso e `FreeUnit` −1. Gli alleati hanno di nuovo i propri controller e seguono il personaggio guidato.
- **Regressione su `Lvl_CombatPrototype`:** 12 turni con 9 unità, nessuno fuori combattimento e nessun errore nel log.
- **Non verificati:**
  - clic reali del mouse e tasti F veri: sono stati usati `SelectFree` e `FreeAttack` e le posizioni sono state impostate da script. In particolare non sono stati provati l'avvicinamento con `FreeClickCommand` a un nemico lontano e l'attacco all'arrivo;
  - i coni disegnati in combattimento: la condizione è cambiata, ma le guardie erano fuori dall'inquadratura;
  - l'ingresso per danni (`ApplyHit`) e la scoperta durante un turno nemico;
  - l'attacco di sorpresa di Ezio con l'Attacco furtivo e quello di Nephilim con la Potenza del gigante;
  - nella seconda prova il gruppo non si è mosso verso le guardie all'inizio del PIE e l'attacco è partito dal punto di partenza. È lo stesso ritardo del NavMesh all'avvio già osservato nella voce 071, non indagato oltre.
- PIE è fermo.

## 073 — 2026-11-28 — Dialoghi con i PNG e prove sociali, in stile Baldur's Gate 3

Autore: Claude Code
Tipo: Funzionalità
Stato: In parte sostituito da 074 (riquadro del dialogo in basso a sinistra)

### Richiesta e scelte

L'utente chiede di "provare a parlare a un PNG". Scelte, in assenza di indicazioni:

- **Interfaccia in stile BG3:** parla il personaggio guidato. Le risposte con prova mostrano abilità, CD, bonus e probabilità. Il 20 naturale riesce sempre e l'1 naturale fallisce sempre; ogni prova si tenta una volta sola.
- **Dialogo come dati per istanza:** array paralleli su `BP_NPC`, come la configurazione `Spawn*` e gli oggetti interattivi, non grafi per ogni PNG. Così un nuovo PNG si scrive dai dettagli dell'istanza.
- **PNG come figlio di `BP_Interactable`:** riusa avvicinamento al clic, uso in sospeso e intercettazione dei clic già esistenti.
- **Abilità sociali nelle schede:** quattro campi nuovi. I modificatori sono ricavati dai TS di Carisma e Saggezza. Le competenze sono una scelta plausibile per le classi (Ezio Furfante con Maestria nell'Inganno; paladino, stregone e warlock nelle abilità di Carisma), da correggere se l'utente ha le schede complete.
- **Primo PNG di prova:** Mirella, contrabbandiera nella zona di partenza. Con le prove si ottengono pozioni, la chiave della "Cassa chiusa" o un consiglio.

### Modifiche

- **Dati:**
  - `S_CombatSheet`: `PersuasionBonus`, `DeceptionBonus`, `IntimidationBonus`, `InsightBonus`;
  - valori in tutte le righe di `DT_CombatSheets` (tabella in `CombatPrototype.md`).
- **`BP_NPC`**, nuovo, figlio di `BP_Interactable`:
  - componente `Body` (`SKM_Quinn_Simple`, `MM_Idle`), aggiunto con l'API Python dell'editor;
  - construction script con `Base` come pilastro invisibile cliccabile;
  - variabili per istanza `Lines`, `OptNode`, `OptText`, `OptSkill`, `OptDC`, `OptNext`, `OptFail`, `OptEffect`, `OptArg` e `OptTried`, che è di runtime;
  - CDO con `Kind` 2.
- **`BP_CombatController`:**
  - variabili `DlgOpen`, `DlgNpc`, `DlgNode`, `DlgOpts`, `DlgSpeaker`, `SkillBonus`;
  - funzioni nuove: `SkillName`, `SkillOf`, `StartDialogue`, `DlgBuild`, `DlgChoose`, `DlgEffect`, `EndDialogue`, `UseOrTalk`, `ObjectRightClick`;
  - modificate:
    - `ClickObject` ed `ExploreTick` passano da `UseOrTalk`;
    - `ExploreClick` e `ObjectMenu` sono bloccati durante il dialogo, e il tasto destro su un PNG avvia il dialogo;
    - `StartCombat` chiude il dialogo;
    - `LoadSheets` legge le abilità sociali;
    - i tasti 1–6 scelgono la risposta se il dialogo è aperto, altrimenti selezionano l'incantesimo come prima.
  - `BP_ExploreController` ricompilato.
- **`BP_CombatHUD`:**
  - `DrawDialogue`, con le variabili `DlgBX`/`DlgBY`/`DlgBW`/`DlgBH`;
  - `IsPointOverUI` include il riquadro;
  - le hitbox `Dlg<k>` chiamano `DlgChoose`.
- **`Lvl_Exploration`:** attore "Mirella" (`BP_NPC`) a (9; 6 m), nella cartella `Exploration/NPC`, con 10 nodi e 15 risposte.
- **Documenti:** `CombatPrototype.md` (sezione "Dialoghi con i PNG", comandi) e `CONSTITUTION.md` (regola dei dialoghi).

### Verifiche

- **Compilazione e salvataggio:**
  - controller, controller di esplorazione, HUD e `BP_NPC` compilati con gli avvisi trattati come errori;
  - `StartDialogue`, `DlgChoose` e `DlgEffect` riletti dopo la scrittura;
  - salvati struttura, tabella, Blueprint e mappa. Alla fine non restano pacchetti da salvare.
- **`SkillBonus` in PIE:** contiene i valori della tabella, per esempio Ezio [5, 8, 2, 4] e Dreyfus [7, 7, 4, 4].
- **PIE su `Lvl_Exploration`, avvio del dialogo:** con il clic su Mirella, Ezio cammina da 14 m fino a circa 2,5 m e si apre il dialogo. Immagine ispezionata:
  - riquadro in basso a sinistra con battuta su due righe, sei risposte numerate e le quattro prove in oro con CD, bonus e probabilità (per esempio Persuasione 70%, Intimidazione 45%);
  - registro con la conversazione;
  - nessuna sovrapposizione con il registro.
- **Scelte e prove:**
  - Persuasione con d20 15: riuscita, pozioni di Ezio da 2 a 4, nodo 2;
  - ritorno al nodo 0: la Persuasione non compare più;
  - Intimidazione con d20 1: fallita, nodo 5;
  - Inganno con d20 20: riuscito, la "Cassa chiusa" passa a `LockDC` 0 e compare "SBLOCCATO";
  - di nuovo al nodo 0 restano solo Chi sei?, Intuizione e congedo. Immagine ispezionata.
- **Tasti reali**, con InputToolset:
  - il 2 tenta l'Intuizione con d20 5: 9 contro 10, fallita;
  - l'1 torna indietro e il 2 chiude il dialogo.
- **Blocchi e chiusure:**
  - un clic sul terreno durante il dialogo non sposta Ezio;
  - il tasto destro sul PNG, chiamando `ObjectRightClick`, riapre il dialogo con le risposte rimaste;
  - `StartCombat` durante il dialogo lo chiude e lo scontro parte normalmente.
- **Regressione su `Lvl_CombatPrototype`:** il tasto 1 reale nel turno di Dreyfus seleziona ancora l'incantesimo 0; 10 turni senza errori. Nessun errore runtime nel log in queste prove.
- **Non verificati:**
  - il clic reale del mouse sulle risposte, cioè le hitbox, e sul PNG: sono stati usati `ExploreClick` con il PNG come bersaglio e `DlgChoose`;
  - l'apertura della cassa sbloccata dopo il dialogo, cioè la logica della voce 070 con `LockDC` 0;
  - l'orientamento esatto del PNG verso chi parla: nell'immagine Mirella appare girata verso Ezio, ma non è stato misurato;
  - Mirella è nella zona di partenza, fuori dalla vista delle guardie, quindi uno scontro iniziato da un nemico durante un dialogo reale non è stato provato. È stata provata solo la chiamata diretta di `StartCombat`.
- PIE è fermo.

## 074 — 2026-11-28 — Regia cinematografica dei dialoghi

Autore: Claude Code
Tipo: Funzionalità
Stato: Attuale

### Richiesta e scelte

L'utente chiede dialoghi "cinematografici" come in BG3 e, per ora, la sola regia della camera. Voci, gesti e volti verranno valutati in seguito con strumenti esterni, come Blender o MetaHuman.

Scelte:

- **Regia procedurale**, come in BG3: le inquadrature si calcolano dalle posizioni dei due interlocutori. Non ci sono sequenze di Sequencer per ogni dialogo, quindi funziona per qualsiasi `BP_NPC` senza lavoro aggiuntivo.
- **Campo e controcampo da sopra la spalla:**
  - stacco netto al cambio di chi parla;
  - lenta carrellata in avanti;
  - camera sempre dallo stesso lato dell'asse.
- **Camera all'altezza media degli occhi dei due:** il divario fra Ezio (1,1 m) e i personaggi alti renderebbe l'inquadratura all'altezza dell'uno o dell'altro troppo bassa o troppo alta.
- **Battuta del personaggio:** la risposta scelta viene "detta" dal personaggio per una durata proporzionale al testo, saltabile con un clic, prima che il PNG risponda.
- **Interfaccia ridotta:** bande nere e sottotitoli centrati; nessuna interfaccia di esplorazione durante il dialogo.

### Modifiche

- **`BP_CombatController`:**
  - variabili `DlgCam` (CameraActor), `DlgShot`, `DlgHold`, `DlgSay`, `DlgShotT`, `DlgSide`, `DlgClosing`, `DlgFov` (CDO 50 nei due controller);
  - funzioni nuove: `HeadPos`, `CineShot`, `CineStart`, `DlgTick`;
  - modificate:
    - `StartDialogue` chiama `CineStart`;
    - `DlgChoose` salta la battuta in corso, imposta la battuta del personaggio e chiude in modo differito con `DlgClosing`, e segna il tiro come già registrato (`LastLogged`) per non duplicarlo nel registro;
    - `EndDialogue` ripristina la camera e la visibilità degli alleati;
    - `ExploreTick` chiama `DlgTick` e sospende `UpdateFollowers` durante il dialogo;
    - `SetLeader` è bloccato durante il dialogo.
- **`BP_CombatHUD`:**
  - `ReceiveDrawHUD`: con il dialogo aperto disegna solo `DrawDialogue`;
  - `DrawDialogue` riscritto con bande nere, tiro, sottotitolo centrato con ombra, risposte centrate e hitbox a schermo intero per saltare la battuta.
- **`Lvl_Exploration`:** NavMesh ricostruito e mappa salvata, perché i dati del NavMesh salvati non davano più percorsi validi. Probabilmente la causa è l'ostacolo di Mirella, aggiunto nella voce 073 senza ricostruire.
- **Documenti:** `CombatPrototype.md` (regia, riquadro e limiti) e `CONSTITUTION.md`.

### Verifiche

- **Compilazione e salvataggio:** controller, controller di esplorazione e HUD compilati con gli avvisi trattati come errori e salvati. `CineStart`, `HeadPos` e `DlgChoose` riletti. Alla fine non restano pacchetti da salvare.
- **Correzioni durante la prova:**
  - nella prima versione di `HeadPos` il cast fallito a `Character` interrompeva la funzione per il PNG, che restituiva (0, 0, 0): la camera inquadrava il vuoto. Ora il ramo è scelto con `ClassIsChildOf` prima del cast;
  - i compagni coprivano l'inquadratura: risolto nascondendo chi è sulla linea di vista;
  - sottotitoli ingranditi (scala 1,3).
- **PIE su `Lvl_Exploration`, immagini ispezionate:**
  - transizione dalla vista dall'alto a Mirella inquadrata a mezzo busto, con bande nere, sottotitolo e sei risposte;
  - dopo la scelta, controcampo su Ezio con il sottotitolo "Ci serve aiuto per superare le guardie." e il tiro di Persuasione nella banda superiore;
  - dopo il salto della battuta (`DlgHold` da 0,01 a 0, `DlgShot` 0, nodo 2), di nuovo Mirella con la battuta successiva;
  - con il congedo, la camera torna al personaggio (`GetViewTarget` = Ezio), l'interfaccia di esplorazione ricompare, nessun alleato resta nascosto e il gruppo si muove di nuovo al clic.
- **Registro:** una sola riga per tiro, nessun errore runtime.
- **Regressione su `Lvl_CombatPrototype`:** 10 turni senza errori, HUD di combattimento invariato (immagine ispezionata).
- **Non verificati:**
  - clic reale per saltare la battuta;
  - dialoghi con altri personaggi che parlano (solo Ezio);
  - un PNG vicino a un muro, dove la camera può finire dentro la parete;
  - l'aspetto a risoluzioni diverse da 1280 × 947.
- PIE è fermo.

## 075 — 2026-11-28 — Personaggio fermo al clic nel primo Play dopo l'apertura dell'esplorazione

Autore: Claude Code
Tipo: Correzione
Stato: Attuale

### Richiesta e scelte

L'utente segnala che in esplorazione il personaggio non si muove più al clic.

Diagnosi dal log:

- il codice delle voci 073–074 non c'entra;
- all'apertura di `Lvl_Exploration` l'editor ricostruiva da zero il NavMesh, perché il `RecastNavMesh` ha "Force Rebuild on Load" attivo;
- il Play, avviato 1,7 s dopo, è partito senza percorsi;
- la ricostruzione si è chiusa solo dopo la fine del Play (13,2 s).

È la causa del "primo PIE dopo il riavvio" già osservato nelle voci 071 e 072, mai indagato fino a ora.

Scelta: spegnere la ricostruzione all'apertura della mappa e salvare un NavMesh aggiornato. Il NavMesh resta dinamico in gioco per gli ostacoli, le unità e il cancello.

### Modifiche

- **`Lvl_Exploration`:**
  - `RecastNavMesh-Default` con `ForceRebuildOnLoad` falso;
  - NavMesh ricostruito (`RebuildNavigation`) e mappa salvata.
- **`CombatPrototype.md`:** nota nella sezione Navigazione, con l'indicazione di ricostruire i percorsi dopo aver modificato la mappa.

### Verifiche

- **Prima della correzione:**
  - nel log della sessione dell'utente: "RebuildAll building NavData" all'apertura della mappa, Play 1,7 s dopo, build terminata solo dopo la fine del Play;
  - in una mia sessione avviata nello stesso modo, `FindPathToLocationSynchronously` restava non valido.
- **Con il clic simulato da script e reale:** in un Play avviato con il NavMesh pronto, il clic fatto da script con `ExploreClick` e quello reale (Enhanced Input `IA_SetDestination_Click` con il cursore posizionato) muovono Ezio. Questo conferma che il percorso del clic funziona.
- **Dopo la correzione:** caricata un'altra mappa, riaperta `Lvl_Exploration` e avviato subito il Play, il percorso è valido già a 0,38 s di gioco. Il clic reale muove Ezio da (−5; 0 m) a (0,6; 1 m). `ForceRebuildOnLoad` risulta falso dopo il ricaricamento, quindi è salvato.
- Alla fine non restano pacchetti da salvare.
- **Non verificati:**
  - `Lvl_CombatPrototype` non è stata modificata e potrebbe avere la stessa impostazione: lì il problema non è stato segnalato;
  - se in futuro si modificherà la mappa senza ricostruire i percorsi, il NavMesh salvato sarà obsoleto.
- PIE è fermo.

## 076 — 2026-11-28 — Attivazione dei plugin MetaHuman

Autore: Claude Code
Tipo: Configurazione
Stato: Attuale

### Richiesta e scelte

L'utente approva una prova MetaHuman per dare a Mirella un volto animabile, con labiale da audio nei dialoghi cinematografici della voce 074. Prima si prova su un PNG, poi si valuterà se estenderlo agli eroi.

Motivi della scelta:

- i cinque modelli Meshy degli eroi non hanno né morph target facciali né ossa del volto (67 ossa, 77 per Occhio Torvo; nessuna mascella, occhi o labbra), quindi oggi non possono avere labiale;
- MetaHuman Creator (Mesh to MetaHuman, cioè adattamento a una testa 3D esistente) e MetaHuman Animator (animazione del volto da audio) sono già inclusi nel motore 5.9, ma non erano attivi nel progetto.

L'immagine di Mirella la prepara l'utente.

### Modifiche

- **`RalyaLands.uproject`:** attivati i plugin
  - `MetaHuman` (MetaHuman Animator);
  - `MetaHumanCharacter` (MetaHuman Creator, beta);
  - `MetaHumanGenerator` (toolset AI sperimentale per creare e regolare i MetaHuman).

  `MetaHumanSDK` è già attivo per impostazione predefinita. Il toolset di MetaHuman Animator è già incluso in `AllToolsets`.
- Il file di progetto resta escluso dai commit, come da prassi.

### Verifiche

- JSON del `.uproject` validato.
- Prima della modifica nessun pacchetto risultava da salvare nell'editor.
- **Non verificati, servono il riavvio dell'editor e il download del contenuto facoltativo di MetaHuman:**
  - il caricamento effettivo dei plugin;
  - la disponibilità dei toolset MCP MetaHuman;
  - l'accesso al servizio di auto-rigging di Epic.
