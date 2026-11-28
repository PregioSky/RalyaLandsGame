# Combat Prototype — stato attuale

Questa guida descrive il comportamento corrente. La storia delle scelte, delle prove e delle soluzioni sostituite è in [CHANGELOG.md](CHANGELOG.md). Le regole di lavoro condivise sono in [CONSTITUTION.md](CONSTITUTION.md).

## Avvio e controlli

Aprire `/Game/CombatPrototype/Lvl_CombatPrototype` e premere **Play**. La mappa iniziale globale del progetto resta `Lvl_TopDown`: il prototipo va aperto esplicitamente. Per l'esplorazione aprire invece `/Game/CombatPrototype/Lvl_Exploration` (voce 068, sezione [Esplorazione](#esplorazione)); i comandi sotto valgono in combattimento in entrambe le mappe.

- **Clic sinistro sul terreno:** muove l'unità attiva lungo la navigazione, entro il movimento residuo.
- **Clic sinistro direttamente su un nemico:** sceglie un punto libero a 1,5 m dal nemico, avvicina l'unità e attacca appena entra in portata. Se il budget non basta, si ferma senza attaccare. Il terreno vicino resta selezionabile come destinazione di movimento.
- **X** seleziona il sasso. La pietra parte dalla mano, lascia una breve scia di particelle luminose, percorre una parabola più tesa per chi ha un modificatore di Forza maggiore e applica l'esito al termine del volo.
- **Z** seleziona la pozione. Usarla su sé stessi riproduce la bevuta. Usarla su un alleato entro 1,5 m, anche a terra, riproduce per ora il gesto di lancio verso l'alleato.
- Barra degli oggetti, sopra la barra degli incantesimi: un pulsante per oggetto con la quantità (per esempio `Z Pozione di guarigione x2`), equivalente ai tasti Z e X. Ripremere **Z** con la pozione già selezionata la beve subito su sé stessi; ripremere **X** annulla il sasso. Anche il **tasto destro** annulla. Vedi [Inventario e oggetti in combattimento](#inventario-e-oggetti-in-combattimento) (voci 063 e 065).
- **I** (o pulsante `I Inventario`): apre o chiude il pannello dell'inventario del gruppo.
- **Altro clic sul terreno:** annulla l'attacco in attesa e impartisce un nuovo ordine.
- **Scatto** (pulsante o **Q**) e **Disimpegno** (pulsante o **E**): per Ezio usano prima l'azione bonus (Azione scaltra), poi l'azione; per gli altri usano l'azione, se non è ancora stato fatto alcun attacco.
- **Recuperare energie** (pulsante o **R**, solo Nephilim): azione bonus, una volta per scontro.
- **Nascondersi** (pulsante o **N**): azione, o azione bonus per Ezio; possibile solo fuori dalla vista di tutti i nemici.
- **F** (o pulsante `TIRO A DISTANZA`, solo Ezio): passa dall'arma da mischia alla balestra leggera e viceversa; il pulsante diventa dorato (`DISTANZA ATTIVA`) e la balestra compare nella mano. L'arma scelta resta in mano durante i turni altrui e anche all'inizio del proprio nuovo turno: si riparte con l'arma impugnata alla fine del turno precedente (voce 040). Con la balestra attiva non si può effettuare un attacco di opportunità. Il clic su una guardia tira da fermo, senza avvicinarsi. Serve un oggetto equipaggiato nello slot a distanza.
- **T** (o pulsante `AZIONE IMPETUOSA`, solo Nephilim): dopo aver speso l'azione, concede un'azione in più nello stesso turno; una volta per scontro (voce 042).
- **H** (o pulsante `AIUTARE`, visibile quando un altro alleato è a terra): azione Aiutare come in Baldur's Gate 3, rialza con 1 HP l'alleato a terra entro 1,5 m (voce 046; con più alleati, voce 056).
- **B** (o pulsante `POTENZA DEL GIGANTE`, solo Nephilim): Potenza del gigante, azione bonus (voce 058).
- **M** (o pulsante `RUNA FUOCO`, solo Nephilim): prepara la Runa del fuoco per il prossimo colpo in mischia; lo stesso tasto annulla (voce 058). Il pulsante indica anche gli usi rimasti della Runa della pietra, che è automatica (voce 059).
- **G** (o pulsante `SPINTA`): modalità Spinta; il clic su un nemico lo raggiunge come per l'attacco e, entro 1,5 m, tenta la spinta al posto di un attacco. **G** una seconda volta passa alla spinta a terra (prono, voce 049), una terza volta annulla.
- **J** (o pulsante `SALTO`): modalità Salto; l'anteprima mostra l'arco e il clic sul terreno salta in quel punto. **J** di nuovo annulla (voce 048).
- **1–0** (o pulsanti della barra degli incantesimi, sopra il pannello azioni; voce 060): sceglie l'incantesimo nella posizione corrispondente della lista dell'unità. Ripremere lo stesso tasto cambia il livello dello slot fra quelli disponibili. Il clic su un'unità sceglie il bersaglio: con più raggi, dardi o bersagli si clicca più volte (anche sulla stessa unità) e **Invio** lancia subito con quelli scelti, mandando i dardi rimasti sull'ultimo bersaglio. Per Palla di fuoco il clic sul terreno sceglie il centro. **Tasto destro** annulla. Per la Punizione divina il tasto prepara la punizione per il prossimo colpo in mischia, la seconda pressione alza lo slot e la successiva annulla.
- **L** (o clic sull'intestazione del registro): mostra o nasconde il registro di combattimento (voce 047).
- **V:** mostra o nasconde i coni di vista delle guardie (nascosti all'avvio dalla voce 062, su richiesta dell'utente). Cambia solo la visualizzazione: le regole di vista restano attive.
- **WASD** sposta l'inquadratura sul piano rispetto al suo orientamento. **C** la ricentra sull'unità attiva.
- **Rotellina su / giù:** avvicina / allontana dolcemente la camera dell'unità attiva, fra 4,5 e 22 metri. Avvicinandosi la camera si abbassa; lo zoom resta uguale al cambio turno.
- **Fine turno** oppure **Spazio:** passa alla prossima unità viva nell'ordine di iniziativa.
- **Riavviare PIE:** ricomincia lo scontro.

Durante l'animazione di attacco i comandi sono brevemente bloccati e l'HUD lo segnala.

## Regole dello scontro

| Regola | Valore attuale |
| --- | --- |
| Squadra del giocatore | Ezio, Nephilim, Zestial, Dreyfus e Occhio Torvo (voce 056) |
| Avversari | Guardia 1, Guardia 2 e Guardia 3, automatiche (voce 056) |
| Squadre | Gli alleati occupano gli indici 0..`AllyCount`−1 degli array del controller, i nemici seguono fino a `UnitCount`−1; ogni regola che distingue amici e nemici usa questi due valori (voce 056) |
| Ordine | Iniziativa tirata a inizio scontro: d20 + bonus della scheda (Ezio +4, Nephilim +0, Zestial +0, Dreyfus +2, Occhio Torvo +2, guardie +1); parità al bonus più alto, poi al giocatore, poi all'indice |
| Reazione | Una per round, ricaricata all'inizio del proprio turno; usata per l'attacco di opportunità o per la Schivata prodigiosa di Ezio |
| Attacco di opportunità | Quando un nemico vivo, che si muove volontariamente nel proprio turno, esce dai 1,5 m: un attacco in mischia, se la reazione è disponibile e non si impugna l'arma a distanza (un solo tiro anche per chi ha Attacco extra) |
| Movimento per turno | Velocità della scheda, effettivamente percorsa in piano: Ezio 7,5 m (halfling), tutti gli altri 9 m |
| Azione per turno | Una fra Attacco, Scatto e Disimpegno; il primo attacco consuma l'azione |
| Azione bonus per turno | Una: Azione scaltra di Ezio (Scatto, Disimpegno o Nascondersi) oppure Recuperare energie (1d10 + livello, 1 uso per scontro) o Potenza del gigante (voce 058) di Nephilim |
| Attacchi per turno | Azione Attacco: 1 (Ezio) o 2 con Attacco extra (Nephilim, guardie); movimento libero fra un attacco e l'altro |
| Scatto | Aggiunge il movimento della scheda (Ezio 7,5 m, gli altri 9 m) al residuo e al totale del turno |
| Disimpegno | Per il resto del turno il movimento non provoca attacchi di opportunità |
| Corpo a corpo | 1,5 metri fra i centri (circa 66 cm fra le capsule), tolleranza tecnica di 0,5 cm |
| Schede | `Data/DT_CombatSheets` (struttura `Data/S_CombatSheet`) |
| Ezio | Halfling Ladro 5 Furfante (la sottoclasse non ha ancora effetti di combattimento nel prototipo): HP 38, CA 16, velocità 7,5 m, stocco +7, 1d8+4, balestra leggera +7, 1d8+4, gittata 24/96 m, Attacco furtivo 3d6, Schivata prodigiosa |
| Nephilim | Umano, Guerriero 5 Cavaliere runico (voce 058, sostituisce le manovre del Maestro di battaglia della voce 049): HP 49, CA 18, spada lunga e scudo +7, 1d8+6 (Duellare), 2 attacchi, Azione impetuosa (1 per scontro), Potenza del gigante (3 usi), Runa del fuoco e Runa della pietra (1 uso ciascuna per scontro; la pietra sostituisce la nuvola nella voce 059), CD delle rune 14 |
| Zestial | Aasimar, Paladino 5 Giuramento della Gloria (voce 056): HP 44, CA 17 (cotta di maglia, stile Difesa), alabarda +6, 1d10+3 a due mani, senza portata 3 m come in BG3 (voce 057), 2 attacchi, Atletica +6, salti 4,8 m. Incantesimi (voce 060): Benedizione, Cura ferite, Punizione divina; CD 14, attacco +6, modificatore +3, slot 4 di 1° e 2 di 2° livello. Gli altri incantesimi della lista, Imposizione delle mani e Incanalare divinità non sono ancora implementati |
| Dreyfus | Aasimar, Stregone 5 Discendenza draconica (voce 056): HP 37, CA 15, colpo senz'armi +2, 1 danno (1 + For −1, minimo 1; voce 057), 1 attacco. La bacchetta è il suo focus per gli incantesimi, non un'arma: compare in mano solo durante il lancio. Incantesimi (voce 060): Dardo di fuoco, Dardo incantato, Scudo, Palla di fuoco; CD 15, attacco +7, modificatore +4, slot 4/3/2. Gli altri incantesimi della lista e la metamagia non sono ancora implementati |
| Occhio Torvo | Drow, Warlock 5 dell'Insondabile (voce 056): HP 38, CA 13, scimitarra del Patto della Lama +7 (Carisma), 1d6+4, 2 attacchi con Lama assetata (voce 057). Incantesimi (voce 060): Deflagrazione occulta (2 raggi, ciascuno 1d10+4 con Deflagrazione agonizzante) e Maleficio; CD 15, attacco +7, 2 slot del patto di 3° livello. Gli altri incantesimi della lista e le altre invocazioni non sono ancora implementati |
| Guardie | Veterano: HP 58, CA 17, spada lunga +5, 1d8+3, 2 attacchi; balestra pesante +3, 1d10+1, gittata 30/120 m |
| Fanatico (voce 062) | Fanatico del culto del Manuale dei mostri, manichino rosso scuro. HP 33, CA 13, pugnale +4, 1d4+2, 2 attacchi, 9 m, iniziativa +2. TS For +0, Des +2, Cos +1, Int +0, Sag +1, Car +2. Incantesimi (Saggezza): CD 11, attacco +3, slot 4 di 1° e 3 di 2° livello. Fiamma sacra, Infliggi ferite, Scudo della fede, Comando. Non sono implementati Blocca persone e Arma spirituale |
| Tiro per colpire | d20 + bonus ≥ CA; 20 naturale critico (dadi raddoppiati, compreso il furtivo), 1 naturale sempre mancato |
| Impatto | Dopo 0,22 secondi dall'inizio dell'attacco |
| Blocco dei comandi per il feedback | 1,35 secondi |
| Attacco a distanza | Ezio (balestra leggera) e guardie (balestra pesante, usata dall'IA). Da fermo, con linea di tiro; svantaggio oltre la gittata normale o con un nemico adiacente che lo vede; Caricamento: un solo tiro per azione |
| Schivata prodigiosa | Ezio (Ladro 5): quando un attaccante che vede lo colpisce, usa la reazione e dimezza il danno (arrotondato per difetto); automatica, se la reazione è disponibile (voce 042) |
| Azione impetuosa | Nephilim (Guerriero 5): un'azione in più nel turno, una volta per scontro, dopo aver speso la prima (voce 042) |
| Copertura | Regole 5e: mezza +2 CA, tre quarti +5 CA, totale = non bersagliabile a distanza; vale per ogni tiro per colpire (voce 035) |
| A terra (voce 046) | Un alleato a 0 HP non muore: va a terra e all'inizio del proprio turno fa un tiro contro la morte (d20: 10+ successo, 1 due fallimenti, 20 si rialza con 1 HP e agisce). 3 successi: stabile, resta a terra senza altri tiri; 3 fallimenti: morto. Colpito mentre è a terra (voce 054): 1 fallimento, 2 se critico; gli attacchi contro di lui hanno vantaggio e in mischia ogni colpo è critico; un colpo con danno ≥ HP massimi lo uccide; se era stabile torna instabile. Le guardie a 0 HP muoiono subito |
| Tiri salvezza (voce 049) | d20 + bonus della scheda (`SaveStr`…`SaveCha`) contro la CD; 20 e 1 naturali senza effetti speciali, come in 5e. `ForcedD20` vale anche qui. Valori: Ezio For +0, Des +7, Cos +2, Int +4, Sag +1, Car +2; Nephilim +7, +1, +6, +0, +1, −1; guardie +3, +1, +2, +0, +0, +0 |
| Prono (voce 049) | Gli attacchi in mischia contro il prono hanno vantaggio, quelli a distanza svantaggio; il prono attacca con svantaggio. All'inizio del proprio turno si rialza spendendo metà del movimento |
| Spaventato (voce 049) | Svantaggio ai tiri per colpire finché la fonte è viva; dura fino alla fine del prossimo turno della fonte. Dalla voce 058 nessuna meccanica lo impone (l'Attacco minaccioso è stato rimosso) |
| Trattenuto (voce 058) | Velocità 0 (anche Scatto e Salto non danno movimento; il prono non si rialza); gli attacchi contro di lui hanno vantaggio, i suoi attacchi svantaggio; svantaggio ai TS di Destrezza. Alla fine di ogni suo turno ripete il TS di Forza contro la CD della fonte e si libera se riesce |
| Potenza del gigante (voce 058) | Nephilim, azione bonus, 3 usi: per 10 round diventa Grande: urla (`GiantAnim`, per Nephilim `A_Nephilim_Skill_01` a velocità 0,8) e durante l'urlo il modello cresce gradualmente fino a 1,3 volte; i comandi restano bloccati per 1,4 s (voce 059), ha vantaggio alle prove e ai TS di Forza (anche nella Spinta, sia attaccando sia difendendosi) e una volta per ciascun suo turno aggiunge 1d6 al primo colpo con un'arma (2d6 sul critico). La portata resta 1,5 m, come in Baldur's Gate 3 |
| Runa del fuoco (voce 058) | Nephilim, 1 uso per scontro: si prepara prima del colpo come le vecchie manovre e si spende solo se il colpo va a segno: +2d6 da fuoco (4d6 sul critico), TS Forza CD 14 o trattenuto |
| Runa della pietra (voce 059, sostituisce la Runa della nuvola della voce 058) | Nephilim, reazione automatica, 1 uso per scontro: quando un nemico termina il turno entro 9 m da lui, gli impone un TS Saggezza CD 14; se fallisce è affascinato |
| Affascinato (voce 059) | Dalla Runa della pietra, in stupore: velocità 0 e incapacitato (niente azioni, azioni bonus, attacchi o reazioni, compresi gli attacchi di opportunità); il turno passa senza fare nulla. Alla fine di ogni suo turno ripete il TS di Saggezza e si riprende se riesce. Come in 5e, gli attacchi contro di lui non hanno vantaggio |
| Spinta (voce 048) | Sostituisce un attacco dell'azione Attacco, contro un nemico entro 1,5 m: d20 + Atletica contro d20 + la migliore fra Atletica e Acrobazia del bersaglio; il pareggio fallisce, come in 5e. Se riesce, il bersaglio è spinto di 1,5 m in direzione opposta all'attaccante. Lo spostamento forzato non provoca attacchi di opportunità |
| Salto (voci 048 e 066) | Azione bonus, come in Baldur's Gate 3: salto in linea retta fino alla gittata della scheda (salto in lungo di 5e con rincorsa, Forza × 0,3 m: Ezio 3 m, Nephilim 5,4 m), pagando in movimento la distanza orizzontale. L'anteprima mostra la parabola verde se il salto è possibile, rossa se è bloccato. Non provoca attacchi di opportunità |
| Aiutare (voce 046) | Azione, entro 1,5 m da un alleato a terra o stabile: si rialza con 1 HP. Versione di Baldur's Gate 3, non quella di 5e che dà vantaggio. Schivare non è prevista, come in Baldur's Gate 3 |
| Incantesimi (voce 060) | Trucchetti a volontà; gli incantesimi di livello spendono lo slot più basso disponibile, oppure quello scelto ripremendo il tasto, e migliorano con lo slot (dadi, dardi o bersagli in più). Le forme sono tiro per colpire (Dardo di fuoco, Deflagrazione occulta), area con tiro salvezza e metà danno (Palla di fuoco, colpisce anche gli alleati e chi la lancia, come in 5e), dardi automatici (Dardo incantato), cura (Cura ferite, rialza chi è a terra), benedizione (Benedizione: +1d4 ai tiri per colpire e ai TS), maledizione (Maleficio: +1d6 necrotico ai colpi di chi lo lancia), punizione al colpo (Punizione divina: 2d8 radianti +1d8 per slot oltre il 1°) e reazione automatica (Scudo: +5 CA fino al proprio turno se il colpo altrimenti andrebbe a segno). Dopo un incantesimo lanciato con l'azione bonus, l'azione può lanciare solo trucchetti, e viceversa |
| Concentrazione (voce 060) | Benedizione (10 round) e Maleficio (tutto lo scontro). Un nuovo incantesimo a concentrazione termina il precedente; a 0 HP termina; a ogni danno chi si concentra fa un TS di Costituzione con CD 10 o metà del danno, se maggiore |
| Fine dello scontro | Una squadra interamente a 0 HP: per gli alleati basta che siano entrambi a terra, come in Baldur's Gate 3 |

Il riferimento è Baldur's Gate 3: movimento libero e naturale sul NavMesh, anche di pochi passi, misurato in metri, senza griglia né regole sulle diagonali. Velocità per razza (voce 033), attacco a distanza (voci 034 e 043), copertura (voce 035), Schivata prodigiosa e Azione impetuosa (voce 042) sono descritti sotto. Elusione (Ladro di livello 7) non appartiene al livello 5 delle schede e non è prevista.

Le unità sconfitte vengono saltate nei turni. Il round aumenta quando l'ordine torna alla prima posizione. Vittoria e sconfitta bloccano nuovi comandi di gioco. Senza Disimpegno, ogni uscita dalla portata di un nemico abilitato a reagire in mischia provoca, anche passandogli accanto. La balestra impedisce la reazione e non viene sostituita automaticamente dallo stocco. Le guardie usano Scatto, Disimpegno, la balestra pesante, il Salto (voce 054) e la Spinta a terra quando le probabilità la rendono conveniente (voce 055), e possono attaccare gli alleati a terra (voce 054); non usano Nascondersi né altre azioni bonus. Il Fanatico usa gli incantesimi (voce 062, sezione Incantesimi).

## A terra, tiri contro la morte e Aiutare

Scelta dell'utente (voce 046): seguire Baldur's Gate 3 invece di Aiutare e Schivare di 5e.

- `ResolveAttack`: quando un alleato (indice 0–1) arriva a 0 HP, `Downed` diventa vero, `Stable` falso, contatori `DeathSuccess`/`DeathFail` a 0 e `Hidden` falso. Corpo senza collisione e fuori dalla navigazione come prima; l'animazione di morte resta sull'ultima posa.
- `EndTurn` salta le unità a 0 HP tranne gli alleati a terra non stabili. `StartTurn` chiama `DeathSave` per loro: il movimento del personaggio viene bloccato (altrimenti il `Possess` lo farebbe cadere attraverso il pavimento, difetto trovato e corretto in PIE), si tira il d20 (`ForcedD20` vale anche qui) e il risultato appare nel riquadro del tiro, come testo flottante (`TS RIUSCITO`, `TS FALLITO`, `STABILE`, `MORTO`) e nello stato. Il turno si chiude da solo dopo 1,6 s (`DownedTurn`). Con un 20 naturale `ReviveUnit` rialza l'unità con 1 HP e il turno continua normalmente.
- `UseHelp` (**H**, pulsante verde nella terza colonna): richiede l'azione libera e un alleato a terra entro 1,5 m: `HelpTarget` restituisce il primo alleato a terra in portata, o −1 (voce 056; prima era sempre l'altro dei due alleati); consuma l'azione come Scatto e chiama `ReviveUnit(1 HP)`. `ReviveUnit` azzera lo stato, riattiva collisione e ostacolo di navigazione, e chiama `Revive` su `BP_CombatUnit` (`IsDefeated` falso, movimento a piedi, ritorno all'Animation Blueprint, armi visibili). Funziona anche su un alleato stabile; non su un morto.
- `HasDownedAlly`, `CanHelp` e `DownLabel` alimentano l'HUD: sopra il corpo `A TERRA  TS n ok / n ko`, `A TERRA (stabile)` oppure `MORTO` (voce 047; prima `KO`); durante il turno a terra il pannello mostra `A TERRA: TIRO CONTRO LA MORTE`.
- **Colpi contro chi è a terra (voce 054, sostituisce il limite precedente):** `TryAttack` e `TryRangedAttack` accettano un bersaglio a 0 HP se è a terra (`Downed`). `CondAdv` dà vantaggio contro di lui; a distanza `CondDis` aggiunge lo svantaggio del prono, quindi i due si annullano (tiro normale, come in 5e). `RollAttack` rende critico ogni colpo in mischia contro un alleato a terra. `ResolveAttack`, se il bersaglio era già a terra, non toglie HP e non riproduce la reazione al colpo: aggiunge 1 fallimento contro la morte (2 se critico), rende instabile l'alleato stabile e con danno ≥ HP massimi porta i fallimenti a 3. Con 3 fallimenti l'alleato muore (`Downed` falso, etichetta `MORTO`) e non ha più turni. Testi flottanti `TS FALLITO`, `2 TS FALLITI`, `MORTO`; il riquadro del tiro aggiunge `A terra: fallimenti contro la morte n/3`.
- **Scelta delle guardie:** `PlanAITurn` e `PlanAIRanged` considerano gli alleati a terra (non morti) come bersagli, con il punteggio `AIDownedScore` al posto degli HP (predefinito 60, modificabile anche sull'istanza nella mappa: più basso = più aggressivi). Le priorità esistenti restano: prima gli approcci senza attacchi di opportunità, poi il punteggio. Con 60 un alleato a terra vale circa quanto un bersaglio in piedi in salute; un nemico ferito è preferito. Un alleato a terra non conta come nemico adiacente (non fa scattare ripiegamento né impedisce il tiro). `AITargetDowned` ricorda se il piano ha scelto di proposito un alleato a terra: in quel caso `UpdateAI` continua a colpirlo con gli attacchi rimasti invece di ripianificare; se invece il bersaglio va a terra durante il turno, la guardia ripianifica e può scegliere un altro bersaglio o lo stesso.
- **Letalità:** una guardia con due attacchi in mischia può uccidere in un solo turno un alleato a terra (due critici, quattro fallimenti). È la regola di 5e e il comportamento di Baldur's Gate 3; Aiutare diventa urgente. Per un'IA più clemente alzare `AIDownedScore`.
- **Limiti:** nessuna morte istantanea quando il danno che porta a 0 HP supera gli HP massimi (vale solo per i colpi a terra); nessuna animazione per rialzarsi (si torna direttamente all'Idle); dopo la vittoria un alleato a terra resta a terra.

## Spinta e Salto

Voce 048. Valori nella scheda: `AthleticsBonus`, `AcrobaticsBonus`, `JumpMeters` (Ezio +0 / +7 / 3 m; Nephilim +7 / +1 / 5,4 m; guardie +5 / +1 / 4,8 m), letti da `LoadSheets` negli array `Athletics`, `Acrobatics`, `JumpMeters` del controller.

- **Spinta:** `ToggleShove` (**G**) attiva `ShoveMode` e, se serve, torna all'arma da mischia. Il clic su un nemico usa lo stesso piano d'avvicinamento dell'attacco; `UpdatePendingAttack` chiama `TryShove` invece di `TryAttack`. `TryShove` consuma un attacco come `TryAttack` (con Attacco extra resta il secondo), rivela l'attaccante nascosto, riproduce l'animazione d'attacco e tira i due d20 (`ForcedD20` vale per entrambi). In anteprima: `RAGGIUNGI E SPINGI | SPINTA 1,5 m: Atletica +a contro +b, riesce al N%` (`ShoveOdds`, `ActionOdds`). Esito nel riquadro del tiro, nel registro e come testo flottante `SPINTO` / `RESISTE`.
- **Spostamento forzato:** `StartShift` / `UpdateShift` muovono un'unità nel tick, con movimento del personaggio disattivato. La spinta dura 0,35 s con collisione (sweep): si ferma contro muri e unità. A fine spostamento il bersaglio torna a camminare e il suo ostacolo di navigazione viene rigenerato.
- **Salto:** `ToggleJump` (**J**) richiede l'azione bonus libera e almeno 0,5 m di movimento. `EvalJump` controlla, nell'ordine:
  - distanza minima 0,5 m;
  - gittata della scheda e movimento residuo;
  - superficie d'atterraggio piana (traccia verso il basso, normale con z ≥ 0,7);
  - dislivello in salita al massimo 1,5 m;
  - nessuna unità entro 80 cm dall'arrivo;
  - traiettoria libera: quattro tratti dell'arco, 25 cm sopra i piedi, senza contare le unità.

  L'arco ha un'altezza di 1 m + 10 cm per metro. `JumpPreview` disegna l'arco con la stessa geometria e mostra `SALTO ~d m | Residuo ~r m`, oppure `SALTO NON POSSIBILE: motivo`. `TryJump` toglie la distanza dal movimento, consuma l'azione bonus (`Salto`) e avvia lo spostamento senza collisione: durata 0,5 s + 0,1 s per metro.
- **Animazione (voce 050):** `BP_CombatUnit` ha la variabile `JumpAnim`. `PlayJump` la riproduce adattando la velocità alla durata dell'arco; `EndJump`, all'atterraggio, torna all'Animation Blueprint (o alla posa prona). Prima di partire l'unità si gira verso la destinazione (solo yaw) e resta così orientata dopo l'atterraggio. Le clip usate sono copie sul posto, ricavate dalle originali Mixamo eliminando l'avanzamento in avanti del bacino, che spostava il corpo oltre il punto d'arrivo (voce 053): Nephilim `A_Nephilim_Jump_InPlace` (da `A_Nephilim_Jump_Over_Obstacle_2`), Ezio `A_Ezio_Jump_InPlace` (da `A_Ezio_Jump`, sorgente `SourceArt/Characters/Ezio/v2/Jump/`). L'alzata verticale del bacino è conservata; lo spostamento orizzontale è dato solo dall'arco. Le guardie non hanno una clip e comunque non saltano: con `JumpAnim` vuota un'unità segue l'arco nella posa corrente.
- **Salto delle guardie (voce 054):** quando tutti gli approcci al bersaglio scelto provocano un attacco di opportunità, `PlanAITurn` chiama `PlanAIJump` prima di valutare la balestra. La funzione prova 48 punti (16 direzioni × 3 distanze: 97%, 70% e 40% del minimo fra gittata e movimento residuo), proiettati sul NavMesh. Scarta quelli entro la portata (+20 cm) di un nemico che può reagire, escluso il bersaglio; richiede che il punto avvicini al bersaglio di almeno 1 m e che, dopo il salto, il movimento residuo basti a raggiungere la portata in linea retta; valida il salto con `EvalJump`. Sceglie il punto più vicino al bersaglio. La guardia salta con `TryJump` (azione bonus, pagata in movimento, senza attacchi di opportunità), abilitato per l'IA dal flag `AIJumpAllowed` (`CanJump` resta riservato ai comandi del giocatore). Durante l'arco `UpdateAI` attende (`ShiftActive`), poi ripianifica una volta (`AIReplan`); `AIJumped` impedisce un secondo salto nel turno. Se non trova un salto utile restano tiro con la balestra, Disimpegno o fine turno come prima. Le guardie non hanno una clip di salto: seguono l'arco nella posa corrente.
- **Spinta delle guardie (voce 055, sostituisce l'esclusione della voce 054):** ogni attacco in mischia dell'IA passa da `AIMeleeStrike`, chiamata sia da `PlanAITurn` (guardia già adiacente a inizio turno) sia da `UpdateAI` (dopo l'avvicinamento). `AIShoveValue(Target)` confronta due valori attesi, con le stesse probabilità che il giocatore vede in anteprima:
  - **attacco:** probabilità di colpire × danno medio dell'arma (dadi + bonus della scheda);
  - **Spinta a terra:** probabilità di vincere la prova (Atletica della guardia contro la migliore fra Atletica e Acrobazia del bersaglio, calcolata come `ShoveOdds`) × guadagno degli attacchi successivi con vantaggio prima che il bersaglio si rialzi. Il guadagno per attacco è p(1 − p) × danno medio, cioè la differenza fra colpire con e senza vantaggio. Contano gli attacchi rimasti alla guardia dopo la spinta e quelli di ogni altra guardia che è viva, agisce prima del bersaglio nell'ordine di iniziativa e può raggiungerlo (distanza ≤ movimento + 1,5 m);
  - la guardia spinge se il secondo valore × `AIShoveBias` supera il primo. `AIShoveBias` vale 1 (scelta neutrale), è modificabile anche sull'istanza nella mappa e serve a rendere l'IA più o meno propensa. Non spinge bersagli già proni o a terra, né con l'ultimo attacco quando nessun alleato ne approfitterebbe.
  - Effetto con le schede attuali: contro Ezio (Acrobazia +7, sfuggente) e Nephilim (Atletica +7, robusto) la guardia vince il 38% delle volte. Con `AIShoveBias` 1 non spinge mai: le serve 1,45 quando l'altra guardia agisce subito dopo, 4,35 da sola. Contro bersagli meno atletici la stessa formula la porta a spingere. La decisione compare nel registro: `Guardia 1: prova a buttare a terra Nephilim (riesce al 38%, conviene piu di un attacco)`.
- **Limiti:** Non si possono spingere alleati. L'IA usa solo la Spinta a terra, non quella che allontana di 1,5 m. Non considera lo svantaggio che il prono dà ai tiri a distanza né il mezzo movimento che il bersaglio spende per rialzarsi. Le guardie non usano il salto per ripiegare. Il salto in alto e i salti verso punti non coperti dal NavMesh non sono gestiti: dopo l'atterraggio il movimento usa di nuovo il NavMesh.

## Tiri salvezza e condizioni

Voce 049. Il tiro salvezza è comune; le condizioni sono quelle che le meccaniche del prototipo possono imporre.

- **Dati:** `SaveBonus` del controller contiene 6 valori per unità (indice `unità × 6 + caratteristica`, ordine For, Des, Cos, Int, Sag, Car). `SuperiorityLeft`, `SuperiorityDie` e `ManeuverDC` vengono dalla scheda (`SuperiorityDice`, `SuperiorityDie`, `ManeuverDC`).
- **`SavingThrow(Indice, Caratteristica, CD)`:** tira, registra il testo in `LastSaveText` (`Guardia 1: TS Forza d20 10 + 3 = 13 contro CD 15 - fallito`) e restituisce l'esito.
- **Condizioni:** array `Prone`, `FearSource` (indice di chi spaventa, −1 se nessuno) e `FearTurns`; `IsProne` e `IsFrightened` valgono solo per unità con HP > 0. `CondAdv` e `CondDis` aggiungono vantaggio e svantaggio in `RollAttack` (tiri reali, IA inclusa) e `AttackOdds` (anteprima). Si combinano con il vantaggio da nascosto e lo svantaggio a distanza: se ci sono entrambi si annullano. La morte o la caduta a terra (0 HP) azzera prono e paura.
- **Prono:** `ApplyProne` imposta la condizione e chiama `SetProne` su `BP_CombatUnit`. Il modello assume direttamente la posa finale di `DeathAnim` e il testo `PRONO` indica la condizione (voce 066). Una reazione al colpo o un attacco, a fine animazione, riportano la posa prona invece dell'Animation Blueprint. In `StartTurn` l'unità prona si rialza: torna all'Animation Blueprint, il movimento residuo è metà della velocità, e il registro lo annota. La posa finale della clip delle guardie `AN_CombatDeath` è china. La condizione è indicata anche nella barra dell'iniziativa.
- **Spaventato:** `FearTurns` parte da 2 e `EndTurn` lo scala alla fine di ogni turno della fonte, così la condizione termina alla fine del turno successivo a quello in cui è stata imposta. Non è applicato il divieto di avvicinarsi volontariamente alla fonte.
- **Manovre (voce 049, rimosse nella voce 058):** `ToggleManeuver`, `ManeuverOnHit`, `ManeuverLine` e le variabili `SuperiorityLeft`, `SuperiorityDie`, `ManeuverDC`, `ManeuverMode` non esistono più; il meccanismo "prepara e spendi al colpo" è passato alla Runa del fuoco.
- **Spinta a terra:** con `ShoveProne` (seconda pressione di **G**), la Spinta riuscita applica prono invece di spostare; l'anteprima indica `SPINTA A TERRA`.
- **HUD:** la barra dell'iniziativa mostra le condizioni al posto dell'iniziativa (`HP 33/58 PRONO SPAVENTATO TRATTENUTO AFFASCINATO GIGANTE`). Nella quarta colonna, per Nephilim, compaiono `POTENZA DEL GIGANTE [B] (n)` (`GIGANTE ATTIVO` in oro quando attiva) e `RUNA FUOCO [M] n PIETRA n` (in oro quando preparata); il pulsante della spinta indica `SPINTA: SPINGI` o `SPINTA: A TERRA`.
- **Limiti:** nessuna fonte impone tiri salvezza agli alleati: le guardie Veterano non hanno capacità che li richiedano, quindi i tiri salvezza sono provati solo sulle guardie. L'IA non sceglie i bersagli in base alle condizioni di prono, spaventato e trattenuto; considera la condizione a terra (voce 054) e decide la Spinta a terra con le probabilità (voce 055), che dalla voce 058 includono il vantaggio di Potenza del gigante. Una guardia trattenuta pianifica con velocità 0 (`MoveSpeed`). Le altre condizioni di 5e (avvelenato, accecato, ecc.) non sono implementate perché nessuna meccanica attuale le produce.
- **Cavaliere runico (voce 058):** dati della scheda `GiantsMightUses`, `GiantsMightDie`, `RuneDC`, `FireRuneUses`, `StoneRuneUses` (voce 059, prima `CloudRuneUses`; i primi tre sostituiscono `SuperiorityDice`, `SuperiorityDie`, `ManeuverDC` in `S_CombatSheet`). Nel controller:
  - `UseGiantsMight` / `CanGiantsMight` (**B**): imposta `GiantsMight` e `GiantsMightEnd` (round + 10) e chiama `PlayGiantTransform` su `BP_CombatUnit` (voce 059): riproduce `GiantAnim` e dopo 0,35 s chiama `SetGiantSize`, che imposta `GiantScaleTarget`; `ReceiveTick` porta `GiantScale` verso il valore con `FInterpTo_Constant` a 0,6 al secondo e scala la mesh. `StartTurn` la spegne quando il round arriva a `GiantsMightEnd`.
  - `ToggleFireRune` (**M**) imposta `RuneMode` 1; annulla Spinta e Salto, si annulla a inizio turno.
  - `RuneOnHit`, chiamata da `TryAttack` (solo attacchi del proprio turno, non quelli di opportunità), aggiunge il d6 del gigante, se non già usato nel turno (`GiantBonusUsed`), e il danno della runa; chiede il TS e imposta `Restrained` / `RestrainDC`. `RuneLine` aggiunge le stesse informazioni all'anteprima.
  - `StoneRuneCheck(Indice)` è chiamata da `EndTurn` per l'unità che termina il turno, se non è già affascinata: cerca un alleato con `StoneRuneLeft`, reazione libera ed entro 9 m, spende reazione e uso, chiede il TS di Saggezza e imposta `Charmed` / `CharmDC`. `IsCharmed` blocca movimento (`MoveSpeed`), azioni in `StartTurn` e reazioni in `CanOpportunityReact`; `EndTurn` fa il TS per riprendersi. `CloudRedirect` (voce 058) è stata rimossa e gli attacchi tornano a colpire il bersaglio originale.
  - `IsRestrained` e `MoveSpeed` gestiscono il trattenuto in `CondAdv`, `CondDis`, `SavingThrow`, `StartTurn`, `UseDash`, `PlanAITurn`, `AIMovementBudget` e `AIShoveValue`; `EndTurn` fa il TS per liberarsi.
  - `ShoveChance(Attaccante, Bersaglio)` calcola la probabilità della Spinta con l'eventuale vantaggio di entrambi; la usano `ShoveOdds` e `AIShoveValue`, mentre `TryShove` tira il secondo dado.

## Incantesimi

Sistema introdotto nella voce 060, guidato dai dati e in stile Baldur's Gate 3. Le regole sono in Blueprint; `DT_Spells` contiene i valori.

- **Dati:** `Data/S_Spell` e `Data/DT_Spells` (una riga per incantesimo: `DisplayName`, `Level`, `Cost` 0 azione / 1 bonus / 2 reazione / 3 al colpo, `Form`, `RangeM`, `RadiusM`, `Count` e `CountPerLevel`, `DiceCount`, `DiceSides`, `DiceBonus`, `AddMod`, `DicePerLevel`, `SaveAbility`, `HalfOnSave`, `Concentration`, `Rounds`, `Element`, `Color`). Forme: 0 tiro per colpire (in mischia se la gittata è 1,5 m), 1 area con TS, 2 dardi automatici, 3 cura, 4 benedizione, 5 maledizione, 6 punizione al colpo, 7 reazione automatica. Dalla voce 062 anche 8 TS su un bersaglio (danno pieno se fallisce, nessuno se riesce; la copertura parziale non protegge), 9 bonus alla CA a concentrazione, 10 TS o prono, un bersaglio in più per livello dello slot. Nella scheda (`S_CombatSheet`): `SpellMod`, `SpellDC`, `SpellAttack`, `Slots1`–`Slots3` e `Spells`, cioè le righe di `DT_Spells` separate da virgole nell'ordine dei tasti. Per aggiungere un incantesimo di una forma esistente basta una riga nella tabella e il suo nome nella scheda.
- **Caricamento:** `LoadSheets` riempie per unità `SpellMod`, `SpellDC`, `SpellAtk`, `SlotsLeft` (3 valori per unità, indice `unità × 3 + livello − 1`), `SpellList`, `ConcSpell`, `ConcEnd`, `BlessedBy`, `HexedBy` e `ShieldUp`, poi chiama `LoadSpells`, che copia `DT_Spells` negli array `Sp*`. Gli slot del patto di Occhio Torvo sono 2 slot di 3° livello: Maleficio, che è di 1°, viene lanciato a livello 3 come per un warlock.
- **Scelta:** `SelectSpell(posizione)`, dai tasti 1–0 o dai pulsanti dell'HUD (`Spell0`…`Spell9`). `CastBlock` indica il motivo per cui non si può lanciare: slot finiti, azione o azione bonus già usata, regola di un solo incantesimo di livello per turno fra azione e azione bonus, nessun attacco rimasto per la Punizione. Poi imposta `SpellSel` e `CastLevel` (`SlotFor`: lo slot più basso disponibile; `NextSlot`: il successivo, con ritorno al primo). La Punizione usa invece `SmiteMode` / `SmiteLevel`. `CancelSpell` (tasto destro) annulla.
- **Anteprima:** con `SpellSel` ≥ 0, `UpdatePreview` chiama `SpellPreview` con il punto e l'unità sotto il cursore (`UnitAt`). Mostra nome, slot, bersagli scelti, il motivo di un bersaglio non valido (`TargetCheck`: nemico o alleato, gittata, copertura totale per le forme offensive) e poi i dati della forma: per i tiri per colpire `SpellHitInfo` (probabilità con vantaggio o svantaggio, copertura, Benedizione e Scudo), per l'area le creature dentro il raggio e non riparate con la probabilità di fallire il TS (`SaveFailPct`, Benedizione compresa) e `(ALLEATO!)` per il fuoco amico. L'HUD disegna il cerchio dell'area (`DrawSpellArea`).
- **Lancio:** `SpellClick` raccoglie i bersagli in `SpellTargets`, o il centro in `SpellCenter`, e alla quantità richiesta chiama `CastSpell`; `ConfirmSpell` (**Invio**) lancia prima. `CastSpell` spende slot e azione, imposta `FeedbackTime` 1,7, fa girare l'unità e chiama `PlayCastFeedback`, poi risolve subito tutti i tiri:
  - tiri per colpire: `RollSpellAttack`, simile a `RollAttack`, con copertura, svantaggio da nemico adiacente, vantaggio da nascosto e condizioni, Benedizione e Scudo, critico con dadi raddoppiati;
  - aree: un solo tiro di danno e un TS per creatura con `SavingThrow`;
  - dardi: un tiro per dardo;
  - cure: `HealUnit`, che usa `ReviveUnit` per chi è a terra;
  - effetti a concentrazione: `BlessedBy` o `HexedBy`.

  I danni vanno nella coda `SpellQIdx` / `SpellQHit` / `SpellQDmg` / `SpellQCrit`. L'evento `SpellRelease` attende 0,75 s, genera gli effetti visivi (`SpawnFx`) e dopo altri 0,3 s applica la coda con `ApplyHit`.
- **Linea di vista delle aree (voce 061):**
  - `PointClear(Da, A)` traccia sul canale Visibility ignorando le unità.
  - Il centro di Palla di fuoco deve essere visibile da chi lancia, tracciando dagli occhi (+60 cm) al punto +80 cm; altrimenti anteprima e clic rispondono "nessuna linea di vista sul punto". Sui punti validi il cerchio è accompagnato da una linea dall'incantatore al centro.
  - I proiettili degli incantesimi seguono la direzione del bersaglio associato a ciascun raggio. Un raggio mancato termina 40 cm prima del bersaglio sullo stesso asse orizzontale (voce 066).
  - `InBlast(Unità, Incantesimo, Incantatore, Centro)` include una creatura se è viva o a terra, entro il raggio e raggiungibile dal centro (+80 cm) al centro o alla testa della creatura. Come in 5e, chi ha copertura totale rispetto al punto d'origine non è colpito.
  - Anteprima e lancio usano la stessa funzione.
- **Danno comune:** il corpo di `ResolveAttack` è diventato la funzione `ApplyHit`, così più colpi nello stesso istante, da aree o dardi, si applicano tutti. `ResolveAttack` resta un evento: attende 0,22 s e chiama `ApplyHit`. Alla fine `ApplyHit` chiama `ConcentrationCheck`.
- **Concentrazione:** `ConcSpell` e `ConcEnd` per l'incantatore. `EndConcentration` toglie gli effetti legati a lui e lo scrive nel registro. `StartTurn` termina la concentrazione quando il round raggiunge `ConcEnd`.
- **Al colpo:** `SpellOnHit(Attaccante, Bersaglio, Colpito, Critico, Mischia)`, chiamata da `TryAttack`, `TryRangedAttack`, `OpportunityAttack` e dai dardi e raggi degli incantesimi, aggiunge:
  - Maleficio, solo per i colpi di chi l'ha lanciato;
  - Punizione divina, solo in mischia nel proprio turno, spendendo lo slot scelto, con al massimo 5d8 e dadi raddoppiati sul critico.

  `RuneOnHit` del Cavaliere runico resta separata.
- **Scudo:** `ShieldReact` è chiamata da `RollAttack` e `RollSpellAttack` quando il colpo andrebbe a segno senza critico e il totale è inferiore alla CA + 5. Spende reazione e slot, imposta `ShieldUp` e il colpo manca. Il +5 vale anche per i tiri successivi e per le probabilità di `AttackOdds`; `StartTurn` lo toglie.
- **Benedizione:** `BlessDie` aggiunge 1d4 in `RollAttack`, `RollSpellAttack` e `SavingThrow`, e il registro lo indica (`benedizione +n`). `HitPct` calcola la probabilità esatta con il d4 per `AttackOdds` e per l'anteprima degli incantesimi.
- **Presentazione:** `BP_CombatUnit` ha `CastAnim` e `FocusItem`. `PlayCastFeedback` gira l'unità verso il bersaglio, mostra il focus nella mano dell'arma da mischia, riproduce la clip compressa in 1,5 s e torna all'Animation Blueprint, o alla posa prona. Clip: Zestial `A_Zestial_Charged_Spell_Cast`, Dreyfus `A_Dreyfus_Charged_Spell_Cast` con `DA_Wand`, Occhio Torvo `A_OcchioTorvo_Charged_Spell_Cast_1`. Gli effetti usano `BP_CombatBolt` con `SetSpellLook(Colore, Raggio)`: con raggio 0 è un proiettile sferico del colore dell'incantesimo, con raggio > 0 una sfera che si espande fino al raggio e svanisce in 0,75 s (materiale additivo `Materials/M_SpellFX`, parametri `Color` e `Glow`).
- **HUD:**
  - `DrawSpellBar` disegna, sopra il pannello azioni, un pulsante per incantesimo: numero, nome, costo e livello. È dorato se selezionato e mostra lo slot scelto; è grigio se `CastBlock` lo impedisce, ma il clic mostra comunque il motivo.
  - A destra compaiono gli slot rimasti e la concentrazione in corso.
  - `IsPointOverUI` include la barra (`SpellBarTop`).
  - La barra dell'iniziativa mostra `BENEDETTO`, `MALEDETTO`, `SCUDO` e `CONC`.
- **Limiti:**
  - Gli effetti visivi sono provvisori (sfere luminose). Le clip di lancio sono compresse e il rilascio non è sincronizzato con il gesto.
  - Le creature riparate dall'esplosione non compaiono nell'elenco dell'anteprima, ma il cerchio le include comunque.
  - Il Maleficio non dà svantaggio alle prove e non si sposta su un nuovo bersaglio.
  - Scudo non annulla Dardo incantato.
  - Lo slot da usare per Scudo e per la Punizione è sempre il più basso disponibile, salvo la scelta con il tasto.
  - L'IA non tiene conto di Benedizione, Maleficio o Scudo nelle sue scelte.
  - Le liste complete degli alleati non sono ancora implementate.
- **Incantesimi dei nemici (voce 062):**
  - **Squadre:** `TargetCheck` confronta la squadra del bersaglio con quella dell'unità attiva, non più con gli alleati. "Nemico" e "alleato" valgono quindi anche quando lancia il Fanatico. `ACBuffBy` / `ACBuffAmt` registrano Scudo della fede: il bonus si somma ad `ArmorClass`, così vale per tiri, probabilità e IA, e `EndConcentration` lo toglie.
  - **Attacchi in mischia:** `RollSpellAttack` tratta come mischia gli incantesimi con gittata ≤ 1,6 m, come Infliggi ferite. Non c'è lo svantaggio da nemico adiacente e le condizioni usano le regole della mischia.
  - **Funzioni dell'IA:**
    - `AICast(Incantesimo, Bersaglio)` imposta selezione, slot più basso e bersaglio e chiama `CastSpell`, lo stesso percorso del giocatore.
    - `AISpellValue` stima il valore atteso; restituisce −1 se `CastBlock` o `TargetCheck` lo impediscono o se il bersaglio è a terra:
      - tiro per colpire: probabilità × dadi medi, con copertura, Scudo e Benedizione;
      - TS sul bersaglio: probabilità di fallire × dadi medi;
      - Comando: probabilità di fallire × (0,5 + 3 per ogni alleato dell'incantatore in mischia con il bersaglio), solo se il bersaglio non è già prono.
    - `PlanAISpell(SoloBersaglio, Bersaglio)` sceglie la combinazione migliore fra gli incantesimi dell'unità e i nemici non nascosti.
    - `AIBonusSpell`, chiamata all'inizio di `PlanAITurn`, lancia un incantesimo della forma 9 su di sé se l'azione bonus è libera e non si sta concentrando, poi ripianifica il turno.
  - **Comportamento del Fanatico:**
    - **Primo turno:** Scudo della fede su di sé. Per la regola dell'unico incantesimo di livello, nello stesso turno l'azione può usare solo trucchetti.
    - **In mischia** (`AIMeleeStrike`): confronta il miglior incantesimo sul bersaglio con il valore atteso dei colpi dell'arma. Se l'incantesimo rende di più lancia, di solito Infliggi ferite; il registro mostra i due valori.
    - **A distanza** (`PlanAITurn`): se non può attaccare in mischia in questo turno (bersaglio troppo lontano o percorso che provoca) e nessun nemico è adiacente, lancia l'incantesimo con il valore atteso migliore (Fiamma sacra o Comando) al posto dello Scatto o della balestra, poi termina il turno. Altrimenti si comporta come una guardia.
  - **Limiti:**
    - Comando applica subito la condizione prono (variante Prostrati semplificata, senza la perdita del turno successivo).
    - Il Fanatico non si muove dopo un incantesimo a distanza, quindi resta indietro finché un percorso sicuro non lo porta in mischia.
    - La stima di Infliggi ferite usa i dadi base anche quando lo slot è superiore.
    - Scudo della fede va sempre su di sé.
    - Blocca persone e Arma spirituale non sono implementati.

## Nascondersi

Regole D&D 5e, scelte con l'utente come base modificabile:

- **Cono di vista** (regola della casa in stile Baldur's Gate 3, voce 022): un'unità vede solo entro il proprio cono, `VisionAngle` gradi totali centrati sulla direzione dell'attore e `VisionRange` metri (oggi 120° e 18 m per tutti, nella scheda). Le guardie partono rivolte verso gli alleati; poi conservano l'orientamento dell'ultimo movimento, attacco o colpo ricevuto. Alle spalle o di fianco a una guardia, oltre 60° dall'asse, ci si può nascondere anche allo scoperto.
- **Requisito:** nessun nemico vivo ha linea di vista sull'unità, cioè la vede entro il cono e senza ostacoli. `IsSeenBy` traccia sul canale Visibility dagli occhi del nemico (+60 cm) alla testa (+60 cm) e al centro del bersaglio, ignorando le unità; basta una traccia libera per vedere. Il muro centrale (1,8 m) blocca la vista; all'inizio dello scontro separa già le due squadre.
- **Prova:** d20 + `StealthBonus` contro la Percezione passiva più alta fra i nemici vivi; con `StealthDisadvantage` si tirano due d20 e si tiene il minore. Ezio +10 (Maestria), Nephilim +1 con svantaggio (cotta di maglia), guardie Percezione passiva 12. L'azione o l'azione bonus è spesa anche se la prova fallisce. `ForcedD20` vale anche per questa prova.
- **Effetti:** il nascosto non può essere scelto come bersaglio dalle guardie (`PlanAITurn`), non provoca attacchi di opportunità e il suo prossimo attacco ha vantaggio (due d20, il maggiore), che attiva anche l'Attacco furtivo. L'anteprima mostra la probabilità con vantaggio.
- **Rivelazione** (`RevealCheck`, a ogni tick): attaccando, anche con una reazione, o restando fermo in vista di un nemico. Durante il proprio movimento l'unità resta nascosta, quindi può uscire dalla copertura e attaccare con vantaggio, come in Baldur's Gate 3; se si ferma in vista viene scoperta. Un nemico che durante il suo turno arriva in vista di un'unità ferma la scopre.
- Il nascosto è indicato con `(nascosto)` accanto al nome sopra l'unità.
- **Camminata accucciata** (voce 069): gli eroi nascosti in combattimento, o in furtività in esplorazione, usano la loro clip accucciata. `UpdateSneak` nel controller imposta `Sneaking` sull'unità, e `UpdateCrouch` / `CrouchStep` in `BP_CombatUnit` la riproducono in loop in modalità single node, con velocità proporzionale al movimento: `CrouchRate` è la velocità in cm/s a cui la clip va a velocità 1, e la riproduzione resta fra 0,5 e 2,5 (voce 071). Da fermi la clip si congela, quindi la posa resta accucciata. Quando l'unità non è più nascosta si torna all'Animation Blueprint; se nel frattempo parte un'altra animazione (attacco, colpo, oggetto), quella ha la precedenza.
  - Clip (`CrouchAnim`, voce 071): per tutti e cinque `A_<Nome>_Cautious_Crouch_Walk_Forward_inplace`, camminata accucciata in avanti e sul posto, con `CrouchYaw` 0.
    - Zestial e Dreyfus hanno la clip originale Meshy.
    - Per Ezio, Nephilim e Occhio Torvo la clip è stata ricavata da quella di Zestial copiando le rotazioni locali delle ossa: gli scheletri Meshy hanno gli stessi nomi e orientamenti. Le altre ossa tengono le traslazioni del proprio scheletro e il bacino è scalato sull'altezza del personaggio (Ezio 0,48, Nephilim 1,01, Occhio Torvo 0,90). Le ossa in più di Occhio Torvo (`bone_005`–`bone_024`) restano ferme sulla posa della camminata.
    - Le clip della voce 069 non erano sul posto: il bacino avanzava di circa 1,5 m per ciclo e poi tornava indietro. Quella di Ezio era anche laterale.
    - `CrouchRate`: Ezio 78, Nephilim 165, Zestial 163, Dreyfus 160, Occhio Torvo 147 cm/s, stimati dall'avanzamento della clip non sul posto di Zestial scalato per ogni personaggio.
  - Le guardie non hanno clip e non si accucciano.
- **Coni sul terreno** (`DrawVisionCones` nell'HUD): per ogni guardia viva, contorno e raggi del cono proiettati a terra, mostrati con **V** (`HideCones` nel controller; voce 023). Dalla voce 062 `HideCones` vale `true` per default, quindi i coni sono nascosti all'avvio. 25 tracce per guardia all'altezza degli occhi tagliano il cono sui muri più alti di 1,6 m; i blocchi più bassi non lo fermano. Il cono è giallo, e diventa rosso se vede l'unità alleata attiva.

## Azione e azione bonus

- `StartTurn` imposta `ActionAvailable` e `BonusAvailable`; `ActionName` e `BonusName` registrano cosa è stato usato.
- `TryAttack` consuma l'azione al primo attacco; gli attacchi successivi di Attacco extra restano disponibili.
- `CanAct` riunisce i controlli comuni (turno del giocatore, comandi non bloccati); `CanUseAction` e `CanUseBonus` vi aggiungono la risorsa. `BonusMovement` è vero se l'unità ha Azione scaltra e l'azione bonus libera.
- `UseDash` / `UseDisengage` scelgono automaticamente l'azione bonus quando `BonusMovement` è vero, altrimenti l'azione. Ezio può quindi scattare due volte (22,5 m con la velocità da halfling) oppure disimpegnarsi e attaccare nello stesso turno. Il Disimpegno già attivo non viene ripetuto.
- `UseSecondWind` cura 1d10 + `Level`, senza superare gli HP massimi, e scala `SecondWindLeft`; è rifiutato a HP pieni.
- **Azione impetuosa** (voce 042): `CanActionSurge` richiede comandi disponibili, `ActionSurgeLeft` > 0 e l'azione già spesa (`ActionAvailable` falso). `UseActionSurge` scala l'uso, rende di nuovo disponibile l'azione, azzera `AttackUsed` e aggiunge gli attacchi di un'azione (`AttacksPerAction`) a quelli rimasti; testo flottante `AZIONE IMPETUOSA`. Usata prima dell'azione è rifiutata con un messaggio: semplificazione che evita di accumulare due azioni non ancora spese. Si ricarica solo con una nuova partita (lo scontro non prevede riposi).
- **Schivata prodigiosa** (voce 042): in `ResolveAttack`, se il colpo va a segno, il bersaglio ha `UncannyDodge`, è vivo, ha la reazione e vede l'attaccante (`IsSeenBy(Bersaglio, Attaccante)`, cono e linea di vista), il danno applicato (`AppliedDamage`) è dimezzato per difetto e la reazione è consumata. Vale anche contro tiri a distanza e attacchi di opportunità e non dipende dall'arma impugnata. È automatica, senza conferma come in Baldur's Gate 3: consuma la reazione al primo colpo subito nel round, rinunciando a un eventuale attacco di opportunità successivo. Testo flottante `SCHIVATA -N`, stato e riepilogo del tiro la segnalano.

## Camera e zoom

WASD sposta il punto di mira della camera a 9 m/s, fino a 12 m dall'unità attiva. Lo scostamento orizzontale è condiviso fra le unità e si mantiene al cambio turno. C lo azzera.

La camera segue l'unità attiva, comportamento verificato in PIE e confermato dall'utente nella voce 025. Non è fissata su Ezio: passa anche a Nephilim e alle guardie con la stessa distanza e inclinazione.

- Rotellina verso l'alto per avvicinarsi, verso il basso per allontanarsi.
- Tenere premuto il **tasto centrale del mouse** e trascinare a destra/sinistra per ruotare la camera attorno all'unità attiva. Al rilascio la rotazione si ferma. Lo spostamento verticale del mouse non cambia l'inclinazione, che resta legata allo zoom.
- La rotazione è condivisa fra tutte le camere e resta uguale al cambio turno, anche durante i turni delle guardie. Non consuma risorse; mentre si tiene premuto il tasto centrale, i clic di movimento/attacco sono ignorati.
- Distanza iniziale 22 m; limiti 4,5–22 m, misurati come lunghezza dello Spring Arm.
- Ogni scatto modifica la destinazione dello zoom in proporzione (fattore 0,85 avvicinandosi, inverso allontanandosi). `FInterpTo` con velocità 8 effettua il passaggio morbido.
- L'inclinazione varia progressivamente da −50° a 22 m a −25° a 4,5 m, mantenendo l'orientamento orizzontale della camera.
- Durante l'avvicinamento il punto d'inquadratura si abbassa gradualmente fino a 80 cm, così Ezio è visibile per intero sopra il pannello HUD; a 22 m l'offset torna a zero.
- Distanza, inclinazione e inquadratura vengono applicate a tutti gli Spring Arm dalla stessa impostazione del controller. Cambiare turno o unità non resetta lo zoom; una nuova partita riparte da 22 m.
- Lo zoom è disponibile anche durante i turni delle guardie e non consuma risorse di combattimento.

Le variabili sono nei default di `BP_CombatController`, categoria `Camera`: `CameraZoomMin` / `CameraZoomMax` (450 / 2200 cm), `CameraZoomStepFactor` (0,85), `CameraZoomInterpSpeed` (8), `CameraPitchNear` / `CameraPitchFar` (−25 / −50 gradi), `CameraFocusNearZ` (−80 cm). `InitializeCameraZoom`, `ChangeCameraZoom` e `UpdateCameraZoom` gestiscono inizializzazione, input e interpolazione.

`UpdateCameraRotation` legge ogni tick il tasto centrale e la posizione orizzontale del mouse: il primo frame registra il punto iniziale, i successivi aggiornano `CameraYaw`, normalizzato a ±180°. `CameraRotateSensitivity` vale 0,25 gradi per pixel; `CameraDragging` e `CameraDragLastX` conservano lo stato del trascinamento. `InitializeCameraZoom` legge lo yaw iniziale dello Spring Arm del primo pawn (45°); `UpdateCameraZoom` applica lo stesso yaw a tutte le camere. Una nuova partita ripristina l'orientamento iniziale.

## Movimento, unità ferme e attacco

- Il controller usa il movimento e la camera del template TopDown. La camera segue l'unità posseduta con zoom condiviso fra 4,5 e 22 m, come descritto sopra.
- Muri e capsule delle unità ferme partecipano al NavMesh. Le capsule ferme usano `NavArea_Null`; l'unità attiva è esclusa dal proprio ostacolo.
- Al cambio turno si attende almeno 0,15 secondi e il completamento dell'aggiornamento della navigazione.
- RVO è **disattivato**: l'aggiramento dei personaggi è pianificato prima del movimento, invece di essere aggiunto da un evitamento locale.
- La portata è calcolata da `InMelee`: distanza fra i centri ≤ `MeleeCenterRange` (150 cm) + 0,5 cm.
- `FindAttackPlan` valuta 24 punti, a passi di 15°, a 2 cm all'interno della portata dal bersaglio; scarta quelli occupati o non raggiungibili e sceglie il percorso più corto fra i candidati validi. L'attacco parte appena l'unità entra in portata durante l'avvicinamento.
- L'ordine mantiene il punto scelto. L'avvicinamento finale è rifinito con il movimento del template per compensare la tolleranza di arrivo della navigazione.
- Se non esiste un punto libero in portata, l'attacco non parte. Un clic su un nemico dopo aver già usato l'attacco non ne avvia un secondo.
- Il budget usa la distanza realmente percorsa: anche le deviazioni consumano metri. Al limite il movimento viene fermato e corretto.
- Dopo 0,8 secondi senza almeno 2 cm di progresso si interrompe l'ordine: la guardia passa il turno, mentre il giocatore può scegliere una nuova destinazione. Il controllo vale solo mentre un ordine di movimento è attivo (`MotionRequested`): un'unità ferma o impegnata nell'animazione d'attacco non viene considerata bloccata (voce 032). Resta anche un limite temporale di sicurezza per il turno automatico.

Le guardie decidono in `PlanAITurn` (voce 036, aggiornata nella voce 039):

- **Approccio:** `FindAIAttackPlan` valuta gli stessi 24 punti liberi in portata di `FindAttackPlan`, preferendo prima quelli con un percorso sicuro e poi il più corto a parità di rischio. La funzione del clic del giocatore rimane invariata. Il controllo usa il budget che verrebbe effettivamente impiegato (`AIMovementBudget`), compresi i metri aggiunti da Scatto, e un margine prudenziale di 20 cm dalla zona minacciata.
- **Bersaglio:** fra gli alleati vivi o a terra (voce 054, punteggio `AIDownedScore`) non nascosti con un piano valido, gli approcci sicuri hanno priorità su quelli che provocano. A parità di rischio vince il punteggio più basso: HP / probabilità di colpire + 2 per metro di percorso + 60 se non è raggiungibile con il movimento normale. La vecchia penalità piatta di 60 per una reazione e l'eccezione del bersaglio gravemente ferito sono sostituite da questa priorità di sicurezza.
- **Scatto:** se l'approccio scelto è sicuro, il bersaglio è oltre il movimento e l'azione è libera, usano Scatto (movimento raddoppiato, nessun attacco in quel turno).
- **Percorso minacciato:** se tutti gli approcci validi provocano, provano prima il Salto (voce 054, sezione Spinta e Salto), che conserva l'azione per attaccare. Altrimenti, se l'azione è libera, usano Disimpegno e avanzano entro il movimento normale, rinunciando agli attacchi. Se l'azione è già spesa, terminano il turno invece di iniziare un nuovo percorso rischioso. I nemici con arma a distanza attiva, reazione esaurita o sconfitti non generano questa minaccia.
- **Disimpegno e ripiegamento:** se hanno l'azione libera, sono adiacenti ad almeno un nemico e hanno HP ≤ 1/3 del massimo, usano Disimpegno e si spostano (`PlanRetreat`: 16 direzioni a circa l'85% del movimento, percorso completo entro il budget) nel punto più lontano dagli alleati vivi; poi `UpdateAI` chiude il turno all'arrivo (`AIRetreat`).
- **Tiro con la balestra pesante** (voce 043): se l'azione è libera, nessun alleato è adiacente e la mischia non permette di attaccare in questo turno (nessun bersaglio raggiungibile, bersaglio oltre il movimento normale oppure tutti gli approcci provocano), `PlanAIRanged` cerca fra gli alleati vivi non nascosti quelli con un tiro valido (`RangedCheck`) e sceglie il punteggio più basso HP / probabilità di colpire, con copertura e svantaggio inclusi. La guardia tira da ferma (`TryRangedAttack`), `AIRanged` chiude il turno dopo il feedback. Senza un tiro valido (per esempio copertura totale dietro il muro centrale) restano Scatto o Disimpegno. Con due attacchi in mischia a +5 contro un tiro a +3, la mischia raggiungibile resta preferita.
- Dopo il tiro la guardia tiene la balestra in mano fino al proprio turno successivo: come per Ezio, nel frattempo non può fare attacchi di opportunità (`Reazione bloccata`). All'inizio del proprio turno torna sempre alla mischia.
- Altrimenti si avvicinano, colpiscono con tutti gli attacchi disponibili e terminano il turno dopo il feedback. Se il bersaglio muore dopo il primo attacco, ripianificano con gli attacchi rimasti.
- Il difetto storico che ignorava il tratto aggiunto da Scatto è corretto nella voce 039. Il pianificatore sceglie fra i percorsi NavMesh dei punti candidati: non costruisce deviazioni arbitrarie per aggirare ogni zona minacciata. Quando non trova un approccio sicuro usa Disimpegno.

## Iniziativa e attacchi di opportunità

- `RollInitiative`, chiamata in `ReceiveBeginPlay`, riempie `InitRoll` e ordina `TurnOrder` con la chiave `InitKey` (tiro × 100 + bonus × 2 + 1 per i giocatori); `TurnPos` è la posizione corrente. Il riepilogo appare nel riquadro del tiro per 6 secondi.
- `EndTurn` avanza `TurnPos`, salta le unità a 0 HP e incrementa `Round` al ritorno alla posizione 0.
- `StartTurn` ricarica `ReactionAvailable` dell'unità attiva e registra in `ReachPrev` quali unità sono entro 1,5 m. Per un alleato ricava `RangedMode` dall'arma che ha in mano (`RangedPresentationActive`, con oggetto equipaggiato e gittata > 0); una guardia riparte sempre in mischia. Le altre unità conservano l'arma impugnata (voce 040, sostituisce il ripristino della mischia della voce 039).
- `CanOpportunityReact(Index)` è il controllo comune per attivazione, previsione e IA: indice/attore validi, HP positivi, unità non sconfitta, reazione disponibile e `RangedPresentationActive=false`. Quest'ultimo è lo stato della singola unità, distinto dal `RangedMode` del controller per l'unità attiva. La reazione bloccata dalla balestra resta disponibile, senza consumo.
- `CheckOpportunity`, a ogni tick dopo il budget, confronta la portata precedente con quella attuale mentre l'unità attiva ha un ordine di movimento. All'uscita dalla portata di un nemico vivo con reazione chiama `OpportunityAttack`.
- `OpportunityAttack` ricontrolla `CanOpportunityReact` prima di qualsiasi effetto; se consentito, ferma il movimento, consuma la reazione, avvia l'animazione del reattore e tira con `RollAttack(Reactor, Active)`; il testo del tiro inizia con `ATTACCO DI OPPORTUNITA`. Il colpo si applica con `ResolveAttack` come gli altri.
- `ProvokesOpportunityWithinBudget(BudgetMeters, PathPoints, ExtraClearance)` controlla i segmenti del percorso in piano, tagliando l'ultimo esattamente al budget. Rileva anche ingresso e uscita dalla portata nello stesso segmento, senza dipendere da campioni a intervalli. Esclude Disimpegno, movimento da nascosti e nemici non abilitati a reagire. `ProvokesOpportunity` la usa per l'anteprima con movimento residuo e margine zero; l'IA passa il proprio budget previsto e 20 cm di margine. Il controllo effettivo della reazione resta alla portata di 150,5 cm.
- Al termine del feedback (`ResumeMotion`), se l'unità è viva riprende verso la stessa destinazione e l'eventuale attacco in attesa resta valido; se è caduta, il turno passa. Il movimento interrotto conserva il budget non speso.
- Al massimo un attacco di opportunità per tick: se due nemici vengono lasciati nello stesso istante, il secondo reagisce dopo la ripresa, se la portata risulta ancora persa.
- L'Attacco furtivo può applicarsi anche a un attacco di opportunità di Ezio, perché vale una volta per turno, anche nel turno altrui.

## Schede e tiri

Le schede sono nella tabella `/Game/CombatPrototype/Data/DT_CombatSheets` e si modificano nell'editor senza toccare i grafi. Righe `Ezio`, `Nephilim`, `Zestial`, `Dreyfus`, `OcchioTorvo` e `Guardia` (usata da tutte e tre le guardie). L'elenco delle righe in `LoadSheets` segue l'ordine di `Units` (voce 056). `LoadSheets` le legge all'avvio e le copia negli array del controller (`MaxHP`, `ArmorClass`, `AttackBonus`, dadi di danno, `AttacksPerAction`, `SneakDice`, `SpeedMeters`).

- `RollAttack(Attacker, Target, Ranged)` tira il d20 e i dadi di danno (dell'arma da mischia o, con `Ranged`, di quella a distanza), applica copertura, vantaggio e svantaggio, scrive il riepilogo in `RollText` e restituisce colpito, critico e danno; `ResolveAttack` lo applica all'impatto, con l'attaccante come sorgente della reazione animata.
- L'Attacco furtivo si applica una volta per turno, al primo colpo andato a segno con vantaggio oppure con un altro membro vivo della squadra dell'attaccante entro 1,5 m dal bersaglio (`HasAllyNear`, voce 056). Il vantaggio deriva dal Nascondersi; lo svantaggio dal tiro a distanza oltre la gittata normale o con un nemico adiacente che vede il tiratore (e, per la Furtività, dall'armatura pesante). Vantaggio e svantaggio insieme si annullano. Con svantaggio l'Attacco furtivo non si applica, nemmeno con l'alleato vicino al bersaglio.
- Velocità per razza (voce 033): `SpeedMeters` di Ezio è 7,5 m (halfling); Nephilim e guardie 9 m. Movimento, Scatto, anteprima e HUD leggono il valore dalla scheda.
- Arma a distanza (voce 034): campi `RangedWeaponName`, `RangedAttackBonus`, `RangedDiceCount`, `RangedDieSides`, `RangedDamageBonus`, `RangedNormalMeters`, `RangedLongMeters`, copiati negli array `RangedNames`, `RangedAtk`, `RangedCount`, `RangedSides`, `RangedDmgBonus`, `RangedNormal`, `RangedLong`. Ezio: Balestra leggera +7, 1d8+4, 24/96 m; Guardia: Balestra pesante +3, 1d10+1, 30/120 m (Veterano del Manuale dei Mostri, voce 043); Nephilim ha nome vuoto e gittata 0 (nessuna arma a distanza).
- Campi `Level`, `CunningAction` e `SecondWindUses`: Ezio livello 5 con Azione scaltra, Nephilim livello 5 con 1 uso di Recuperare energie, guardie livello 0 (creature senza livello).
- Campi `StealthBonus`, `StealthDisadvantage`, `PassivePerception`: Ezio +10 / no / 14, Nephilim +1 / sì / 11, guardie +1 / no / 12.
- Campi `UncannyDodge` (Ezio vero) e `ActionSurgeUses` (Nephilim 1), copiati in `UncannyDodge` e `ActionSurgeLeft` (voce 042).
- Non implementati: Elusione (tiro salvezza su Destrezza, livello 7), Cercare (prova attiva di Percezione, esclusa per scelta dell'utente nella voce 036), Schivare (assente anche in Baldur's Gate 3; Aiutare è nella versione BG3, voce 046), condizioni diverse da prono, spaventato e trattenuto, oscurità, sorpresa, riposi, armi a distanza per Nephilim. I tiri salvezza esistono dalla voce 049 (prima erano in questo elenco).
- `ForcedD20` (variabile del controller modificabile sull'istanza) forza il d20 dei tiri per colpire nelle prove se è maggiore di 0; normalmente vale 0. Non influisce sull'iniziativa.

## Attacco a distanza e copertura

Richiesta dell'utente (voci 034–035): Ezio porta una balestra leggera; la copertura segue le regole di D&D 5e. Dalla voce 043 anche le guardie tirano con una balestra pesante, gestita dall'IA.

- **Selezione:** `ToggleRanged` (tasto **F** o pulsante) alterna `RangedMode` per chi ha `RangedLong` > 0 e un oggetto equipaggiato (`HasEquippedRangedItem`); `StartTurn` lo ricava dall'arma che l'unità attiva ha in mano, quindi chi finisce il turno con la balestra ricomincia con la balestra (voce 040). Ogni unità mantiene la propria arma anche ai fini della reazione. Con `RangedMode`, `ClickCommand` chiama `TryRangedAttack` invece di pianificare l'avvicinamento; il clic sul terreno muove come sempre, quindi si può muovere e poi tirare. Rimuovendo l'oggetto, `UpdatePreview` disattiva la modalità distanza.
- **Tiro** (`TryRangedAttack`): richiede oggetto equipaggiato, azione libera, bersaglio entro la gittata lunga e assenza di copertura totale (`RangedCheck`); consuma l'azione e azzera gli attacchi rimasti (proprietà Caricamento della balestra). `PlayRangedAttackFeedback` usa la posa di mira dell'unità; dopo `RollAttack(..., Ranged=true)` nasce un dardo `BP_CombatBolt` (voce 044) e segue `ResolveAttack` come per la mischia. Il dardo (cilindro di 60 × 6 cm con materiale emissivo `Materials/M_CombatBolt`, senza collisioni) resta nascosto 0,05 s, poi parte dalla punta della balestra già in posa (`GetRangedMuzzleLocation`) e vola in 0,2 s, in sincronia con l'impatto a 0,22 s. Se il tiro colpisce, si ferma sul bersaglio (+30 cm) e scompare; se manca, passa 70 cm di lato e prosegue 2,5 m oltre. Sostituisce la linea di debug delle voci 034–037. Un nascosto che tira ha vantaggio e viene rivelato.
- **Svantaggio** (`RangedThreatened` e distanza): oltre la gittata normale (24 m) oppure con un nemico vivo entro 1,5 m che vede il tiratore (cono e linea di vista di `IsSeenBy`). L'arena è più piccola della gittata normale, quindi in pratica conta solo il nemico adiacente.
- **Copertura** (`CoverBonus(Attacker, Target)` → bonus, totale): metodo delle linee della DMG adattato al movimento libero. Dal tiratore partono tre origini (centro e ±37 cm di lato, a +45 cm) verso quattro punti del bersaglio (±28 cm di lato, −45 e +55 cm in altezza), sul canale Visibility ignorando le unità; vale l'origine migliore. 1–2 linee bloccate: mezza copertura (+2 CA); 3: tre quarti (+5 CA); 4: copertura totale. Una creatura viva fra i due (entro 45 cm dalla linea, non a ridosso degli estremi) dà almeno mezza copertura, come in 5e.
- La copertura si applica a ogni tiro per colpire, anche in mischia e negli attacchi di opportunità; in mischia, fra unità adiacenti sul pavimento libero, risulta 0. Solo il tiro a distanza viene rifiutato con copertura totale.
- **Misure nell'arena:** dietro un blocco laterale (1,2 m) +2, anche sul bordo e in obliquo; dietro il muro centrale (1,8 m) copertura totale, sul suo bordo +2. Dalla voce 040 le rovine a nord danno spesso tre quarti: dietro il muretto (1,1 m) +2, vicino a una colonna (2,3 m) +5, esattamente dietro la colonna totale. A sud casse basse (0,9 m) e una colonna: +2 o totale dietro la colonna, 0 negli spazi fra le casse.
- **Anteprima:** sul nemico, con la balestra attiva, `RangedPreview` mostra arma, distanza, gittata, probabilità (con vantaggio/svantaggio), `copertura +N CA`, dadi e furtivo, oppure il motivo del rifiuto; l'HUD traccia una linea di mira arancione (rossa se il tiro non è possibile). In mischia la copertura compare nell'anteprima solo se il bersaglio è già in portata.
- **Limiti:** manca una clip dedicata di sparo/ricarica (posa di mira ferma); nessuna munizione contata; il dardo segue una linea retta senza traiettoria e non si conficca nel bersaglio. Le guardie tirano solo dalla posizione in cui si trovano: non cercano un punto con linea di tiro migliore. La balestra pesante usa come segnaposto il modello della balestra di Ezio.

## Anteprima e HUD

Passare il cursore sul terreno o sul nemico per vedere il percorso prima del clic.

- **Verde:** tratto entro il budget.
- **Rosso:** tratto oltre il budget.
- **Barra rossa sul nemico:** solo se il movimento non basta; nessuna barra quando il bersaglio è raggiungibile per attaccare.
- **Barra dell'iniziativa** (in alto al centro, voce 047): riquadro `ROUND n` e una scheda per unità nell'ordine di iniziativa; bordo dorato sull'unità attiva; colore per squadra (grigio per i morti); nome, barra HP, `HP x/y  Init n` (o `A TERRA  TS…`, `A TERRA (stabile)`, `MORTO`, `SCONFITTO`, con `nascosto` quando serve, da `UnitTag` nel controller) e un quadratino per la reazione: verde disponibile, grigio usata, arancione bloccata.
- **Riquadro superiore:** sotto la barra dell'iniziativa; costo e residuo stimati in metri, con un decimale, e stato dell'attacco; sul nemico anche la probabilità di colpire e i dadi di danno (`+3d6 furtivo` quando applicabile). Il prefisso `ATTACCO DI OPPORTUNITA!` (`ProvokesOpportunity`) segue il percorso entro il movimento residuo con il controllo geometrico dei segmenti della voce 039 (`ProvokesOpportunityWithinBudget`, margine zero): avvisa se il percorso esce dalla portata di un nemico abilitato a reagire. Il vecchio campionamento ogni 25 cm con 15 cm di margine, ancora descritto qui fino alla voce 041, è stato sostituito nella voce 039. Avvicinarsi al bersaglio non genera avvisi. Con Disimpegno attivo l'avviso non compare. Con la balestra attiva l'anteprima sul nemico mostra solo il testo del tiro (`TIRO: ...`): la correzione della voce 041 impedisce che il testo del percorso lo sovrascriva.
- **Riquadro del tiro:** sotto l'anteprima per 5 secondi, con d20, bonus, totale contro CA, esito e dettaglio del danno; all'avvio mostra l'iniziativa.
- **Pannello inferiore** (voce 047, sostituisce il pannello fisso da 1080 px della voce 042): sopra, una striscia con il messaggio di stato. A sinistra unità attiva e classe, movimento residuo sul totale del turno (raddoppiato da Scatto), attacchi rimasti e arma attiva oppure `Azione usata: ...`, stato di azione, azione bonus e reazione (`disponibile`, `usata`, `bloccata (arma a distanza)`), promemoria `[V]` e `[L]`. A destra una griglia di pulsanti (`DrawButton`), grigi e non cliccabili se non disponibili: colonna 1 Scatto, Disimpegno (con `- bonus` quando useranno l'azione bonus) e Fine turno; colonna 2 `TIRO A DISTANZA [F]` / `DISTANZA ATTIVA [F]` (dorato quando attivo, solo per chi ha un'arma a distanza) Nascondersi e `SALTO [J] - bonus` (dorato in modalità Salto); colonna 3 `SPINTA [G]` (dorata in modalità Spinta), `AIUTARE [H]` (verde, solo con un alleato a terra) e Recuperare energie finché resta un uso; colonna 4 `AZIONE IMPETUOSA [T]` finché resta un uso. Nei turni delle guardie, durante il feedback, a terra o a scontro finito i pulsanti lasciano il posto a `TURNO DELLE GUARDIE`, `AZIONE IN CORSO...`, `A TERRA: TIRO CONTRO LA MORTE` o `SCONTRO TERMINATO`. L'elenco dei turni nel pannello è stato sostituito dalla barra dell'iniziativa.
- **Registro di combattimento** (in basso a destra, voce 047): conserva le ultime 80 righe e mostra quelle che entrano nel riquadro. Registra l'iniziativa, l'inizio di ogni turno (`--- Round n: turno di X`, in azzurro), ogni nuovo testo del riquadro del tiro (attacchi, danni, tiri contro la morte, Aiutare, suddivisi sui separatori ` | `), le azioni e le azioni bonus usate (`Ezio: azione bonus Scatto`) e l'esito dello scontro. **L** o il clic sull'intestazione lo riduce a una linguetta `REGISTRO [L]`.
- **Scala adattiva** (`ComputeLayout`, voce 047): pannello, barra, registro, anteprima e testi sono scalati con `min(larghezza/1700, altezza/1000)`, fra 0,75 e 1,3. `IsPointOverUI` dell'HUD dice se il cursore è su pannello, striscia di stato, barra o registro: lì `ClickCommand` e `UpdatePreview` ignorano il clic e l'anteprima, al posto della vecchia zona fissa di 1100 × 280 px.
- **Presso le unità:** nome, indicatore dell'unità attiva, barra HP e valore numerico; colori distinti per squadra.
- **Al colpo:** testo flottante `-N`, `CRITICO -N`, `SCHIVATA -N` (danno dimezzato dalla Schivata prodigiosa) oppure `MANCATO`; reazione animata solo se il colpo va a segno.
- **Reazione:** nel pannello come testo per l'unità attiva e nella barra dell'iniziativa come quadratino colorato per tutte (voce 047). `bloccata` quando la risorsa è presente ma l'unità non può reagire, per esempio con la balestra impugnata.

L'anteprima usa la stessa pianificazione dell'ordine ed è aggiornata circa 10 volte al secondo. Le stime sono indicate con `~`: tolleranze del percorso, curve di movimento e tick possono produrre piccoli scostamenti dal consumo effettivo. L'anteprima è nascosta sull'HUD, durante il feedback, nei turni delle guardie e a scontro concluso.

## Oggetti ed equipaggiamento

Struttura introdotta nella voce 037 e ampliata nella voce 038, separata dalle cartelle dei personaggi:

```text
/Game/Items/
  Core/BP_ItemDefinition
  Weapons/Crossbows/HandCrossbow/
    DA_HandCrossbow
    Meshes/SM_HandCrossbow
    Materials/M_HandCrossbow
    Textures/T_HandCrossbow_BaseColor, Normal, Roughness, Metallic
  Weapons/Crossbows/HeavyCrossbow/
    DA_HeavyCrossbow (usa SM_HandCrossbow come segnaposto)
  Weapons/Swords/Longsword/
    DA_Longsword
    Meshes/SM_Longsword
    Materials/M_Longsword
    Textures/T_Longsword_BaseColor, Normal, Roughness, Metallic, Emissive
  Weapons/Swords/Rapier/
    DA_Rapier
    Meshes/SM_Rapier
    Materials/M_Rapier
    Textures/T_Rapier_BaseColor, Normal, Roughness, Metallic
```

- `BP_ItemDefinition` deriva da PrimaryDataAsset: `ItemId`, `DisplayName`, `EquipmentSlot`, `Mesh`, `GripLocation`, `GripRotation`, `GripScale` e `MuzzleOffset`. La definizione non contiene riferimenti allo Skeleton o alle animazioni di Ezio. Gli originali FBX/PNG sono in `SourceArt/Items/Weapons/Crossbows/HandCrossbow/`.
- `BP_CombatUnit` ha uno slot a distanza: `InitialRangedItem`, `EquippedRangedItem`, componente `RangedItemMesh`, funzioni `EquipRangedItem(Item)`, `UnequipRangedItem()` e `SetRangedPresentation(Visible)`. Equipaggiare una definizione valida sostituisce la precedente; una definizione nulla, priva di mesh o di un altro slot è rifiutata senza rimuovere l'oggetto corrente. La rimozione esplicita svuota lo slot e nasconde il componente. Nessun attore arma duplicato o abbandonato nel livello.
- Il componente non ha collisioni. Si attacca al socket/osso `RangedGripSocket` dell'unità: `RightHand` per Ezio e Nephilim, `hand_r` nel manichino base. Gli offset sono espressi in centimetri e compensano la scala del socket (il rig di Ezio ha scala osso 100); la scala dell'oggetto è assoluta e resta indipendente dal rig. La balestra usa scala 0,25, dimensioni circa 47 cm sul piano.
- Ezio inizia con `DA_HandCrossbow` nello slot, visibile soltanto quando la impugna. Tornando alla mischia o morendo, il componente viene nascosto; l'arma impugnata alla fine del turno resta tale fuori turno e all'inizio del turno successivo (voce 040). Nephilim non riceve un'arma a distanza.
- Guardie (voce 043): classe `BP_CombatUnit_Guard`, figlia di `BP_CombatUnit` e usata dallo spawn del controller, con `InitialRangedItem=DA_HeavyCrossbow` e posa di mira `Animations/AN_CombatAimCrossbow` (copia locale di `MF_Rifle_Idle_ADS` del manichino) al tempo 0. `DA_HeavyCrossbow` (`Weapon.Crossbow.Heavy`, "Balestra pesante") riusa la mesh della balestra di Ezio a scala 0,4 (circa 75 cm) come segnaposto, con impugnatura calcolata sul socket `hand_r` nella posa di mira: rotazione (9; −11,3; −17,9), offset nullo. È impugnata a due mani contro la spalla e puntata in avanti, controllata da lato, alto e fronte. Le guardie non hanno un'arma da mischia visibile, come prima.
- Armi dei personaggi nuovi (voce 057): `Items/Weapons/Swords/Scimitar/DA_Scimitar` (`Weapon.Sword.Scimitar`, scala 0,46, circa 87 cm) per Occhio Torvo, `Items/Weapons/Polearms/Halberd/DA_Halberd` (`Weapon.Polearm.Halberd`, scala 1,1, circa 2,1 m) per Zestial. Focus `Items/Focuses/Wand/DA_Wand` (`Focus.Arcane.Wand`, slot `Focus`, scala 0,18, circa 35 cm) per Dreyfus: non è equipaggiabile come arma e verrà mostrato in mano durante il lancio degli incantesimi. Le impugnature riusano l'orientamento della spada lunga, calibrato sul rig Mixamo di Nephilim: lo stesso asse funziona sui rig degli altri personaggi. Lo spostamento lungo l'asse è proporzionale alla scala; l'alabarda è presa a circa un terzo dell'asta. Sorgenti in `SourceArt/Items/Weapons/Swords/Scimitar/`, `SourceArt/Items/Weapons/Polearms/Halberd/` e `SourceArt/Items/Focuses/Wand/`, con gli zip originali in `Archives/`.
- Slot da mischia (voce 038): `InitialMeleeItem`, `EquippedMeleeItem`, componente `MeleeItemMesh`, `MeleeGripSocket`, funzioni `EquipMeleeItem(Item)` e `UnequipMeleeItem()`. Accetta definizioni di slot `Melee` con mesh valida, con gli stessi controlli dello slot a distanza. BeginPlay equipaggia entrambi gli slot. Ezio riceve `DA_Rapier`, Nephilim `DA_Longsword`; le guardie restano invariate.
- Anche `MeleeItemMesh` è senza collisioni, con scala assoluta e offset compensato per la scala del socket. Entrambi i personaggi usano `RightHand`; stocco a scala 0,36 (circa 69,5 cm) e spada lunga a scala 0,58 (circa 110 cm), impugnature calibrate sulle rispettive animazioni d'attacco. Sorgenti in `SourceArt/Items/Weapons/Swords/Rapier/` e `Longsword/`; i tre ZIP originali di questo intervento sono conservati nelle cartelle `Archives` di SourceArt e rimossi da Content.
- `UpdateEquippedItemVisibility` mostra l'arma da mischia quando la modalità a distanza è spenta e la balestra quando è accesa. F alterna i due modelli senza sovrapporli; l'inizio del proprio nuovo turno conserva l'arma scelta (voce 040) e la morte nasconde entrambi. L'attacco di opportunità è consentito solo con la presentazione da mischia già attiva. Le armi seguono la mano durante movimento, Idle e attacco.
- `RangedAimPose` e `RangedAimPoseTime` sono sull'unità. Per Ezio è riutilizzata la posa al tempo 0 della clip V2 `A_Ezio_Crouch_Walk_Left_with_Gun`, tenuta ferma durante il tiro per 1,25 s e poi ripristinato `ABP_Ezio`; l'attacco in mischia mantiene la sua animazione. È una posa provvisoria: non è ancora presente una nuova animazione di sparo/ricarica della balestra.
- `M_HandCrossbow` ha il flag d'uso Nanite (voce 045): senza il flag, nei pacchetti la balestra usava il materiale di default.
- La struttura permette equipaggiamento, rimozione e sostituzione via Blueprint. Dalla voce 063 esiste un inventario di consumabili per unità (sezione seguente); non sono ancora previsti raccolta da terra, scambio fra membri del gruppo o salvataggio dell'inventario. Le statistiche dell'arma restano in `DT_CombatSheets`: il modello fornito Hand Crossbow rappresenta la balestra leggera già scelta, mantenendo +7, 1d8+4 e gittata 24/96 m. Cambiare la sola definizione visiva non cambia automaticamente quei valori.

## Inventario e oggetti in combattimento

Introdotto nella voce 063; gesto, volo del sasso e passaggio della pozione aggiornati dalle voci 065 e 066.

**Dati**

- `Data/DT_Items`, con struttura `S_Item`. Campi: `DisplayName`, `Kind` (0 cura, 1 lancio), `Cost` (0 un attacco, 1 azione bonus), `RangeM`, `LongRangeM`, `DiceCount`, `DiceSides`, `DiceBonus`, `AddStr`, `Element` e `DefinitionPath`, che rimanda alla `DA_` visiva.
- La riga 0 corrisponde al tasto Z, la riga 1 al tasto X.

| Oggetto | Costo | Gittata | Effetto |
| --- | --- | --- | --- |
| Pozione di guarigione | Azione bonus | 1,5 m | Cura 2d4+2 |
| Sasso | Un attacco | 6 / 18 m | 1d4 + mod. Forza, contundente |

- `DT_CombatSheets` aggiunge `StrMod` e `Items`. `Items` è una lista `Riga:quantità`, per esempio `HealingPotion:2,Stone:3`.
  - Ogni alleato parte con 2 pozioni e 3 sassi.
  - Guardie e Fanatico non hanno oggetti.
  - I modificatori di Forza sono: Ezio 0, Nephilim +4, Zestial +3, Dreyfus −1, Occhio Torvo −1.
- Asset visivi:
  - `Items/Consumables/HealingPotion/DA_HealingPotion` e `Items/Throwables/Stone/DA_Stone`, con mesh, materiale e texture PBR.
  - Il materiale comune è `Items/Core/M_ItemPBR`.
  - Sorgenti in `SourceArt/Items/Consumables/HealingPotion/` e `SourceArt/Items/Throwables/Stone/`.

**Controller**

- `LoadItems` legge la tabella e le definizioni visive negli array `It*`.
- `InvCount` è l'inventario di tutte le unità, con indice piatto `unità × numero di oggetti + oggetto` (`InvIndex`, `ItemQty`).
- `ItemSel` è l'oggetto selezionato. È esclusivo con incantesimi, Spinta, Salto e tiro a distanza, e si azzera a inizio turno.
- `ItemBlock` spiega perché un oggetto non è utilizzabile: esaurito, azione bonus già usata o attacchi già usati.

**Pozione** (`UsePotion`)

- Bersaglio: sé stessi o un alleato entro 1,5 m. Se l'alleato è troppo lontano compare il messaggio "l'alleato deve essere entro 1,5 m"; i nemici sono rifiutati.
- Spende l'azione bonus e una pozione, poi chiama `HealUnit`, che rialza anche un alleato a terra.
- Nel registro compaiono i dadi e la cura tirata. Se gli HP mancanti sono meno della cura, si aggiunge "(recuperati N, HP al massimo)" e il messaggio di stato riporta la cura effettiva.

**Sasso** (`ThrowCheck`, `TryThrow`)

- Consuma un attacco, come la Spinta; con Attacco extra restano gli altri attacchi.
- Tiro per colpire: d20 + modificatore di Forza. Un modificatore negativo è scritto come sottrazione, per esempio `4 - 1 = 3`.
- Danno: 1d4 + modificatore di Forza.
- Svantaggio oltre la gittata normale o con un nemico adiacente. Copertura come per la balestra; con copertura totale il lancio è rifiutato.
- L'anteprima mostra probabilità e danno.

**Feedback**

- `BP_CombatUnit.PlayItemFeedback` mostra l'oggetto in mano (componente `HandItemMesh`) e riproduce `DrinkAnim` o `ThrowAnim`. Ogni personaggio ha le proprie clip `A_<Nome>_Drink` e `A_<Nome>_Throw`. Alla fine torna all'Animation Blueprint.
- Il sasso vola con `BP_CombatBolt` dalla mano, con mesh e materiale del sasso; parabola e scia sono descritte nelle voci 065 e 066.

**HUD**

- `DrawItemBar`: barra degli oggetti sopra gli incantesimi, con costo e dadi.
- `DrawInventory`: pannello `INVENTARIO DEL GRUPPO`, con gli oggetti di ogni alleato (l'unità attiva in oro) e la descrizione degli oggetti.

## Animazioni e sconfitta

L'attaccante si volta verso il bersaglio e riproduce la propria `AttackAnim`, a `AttackPlayRate`; le unità vive tornano al proprio Animation Blueprint al termine della clip. Al momento dell'impatto vengono applicati danno, reazione e numero flottante. Le clip di feedback sono variabili di `BP_CombatUnit` (`AttackAnim`, `HitAnim`, `DeathAnim`): le guardie mantengono le copie del template con `ABP_Unarmed`; Ezio e Nephilim hanno le proprie animazioni. La reazione usa `HitPlayRate` (default base 1) e attende la durata effettiva prima di ripristinare l'Animation Blueprint. Un mancato non avvia la reazione. Una variabile vuota salta l'animazione; se manca Death, un colpo letale riproduce Hit e resta sull'ultimo fotogramma, senza tornare alla locomozione.

### Ezio V2 e Nephilim (voce 026, sostituisce la configurazione della voce 024)

- Pawn `BP_CombatUnit_Ezio`, figlio di `BP_CombatUnit` e pawn predefinito di `BP_CombatGameMode`. Mesh `SK_Ezio` (alta circa 1,1 m, scala 1, mesh a −98 cm nel capsule) e `ABP_Ezio`; capsule, camera, collisione e logica dei turni sono quelle del genitore.
- `SK_Ezio` e tutte le sue clip provengono esclusivamente da `SourceArt/Characters/Ezio/v2/`. Le 67 ossa hanno gli stessi nomi e genitori della V1; lo Skeleton esistente è stato aggiornato alla posa V2, verificata per braccia, avambracci e mani.
- `ABP_Ezio`: `Speed` = velocità orizzontale effettiva del pawn → `BS_Ezio_Locomotion` (BlendSpace 1D: Idle 0, Walk 75, Run 290 cm/s). La Run V2 gira a 1,09x; la velocità di gameplay resta 290 cm/s.
- Nephilim usa `BP_CombatUnit_Nephilim`, figlio della stessa classe base: `SK_Nephilim`, Skeleton e `ABP_Nephilim` dedicati, altezza circa 1,9 m, scala 1, offset mesh −98 cm e yaw −90°. Solo il suo spawn nel controller usa la nuova classe; dalla voce 043 le guardie nascono da `BP_CombatUnit_Guard`, che cambia solo l'equipaggiamento a distanza.
- `ABP_Nephilim` usa la velocità orizzontale e `BS_Nephilim_Locomotion`: Idle 0, Walk 167, Run 600 cm/s, clip a 1x. `MoveSpeed` resta 600 cm/s. Il budget in metri viene dalla scheda (Ezio 7,5 m, Nephilim 9 m) e non dipende dalla velocità visiva; Walk compare durante accelerazione/frenata, Run a velocità piena.
- Attacco di Ezio (voce 038): `A_Ezio_ThrustSlash`, affondo fornito dall'utente, sullo Skeleton esistente. Importati i frame 9–90 a 30 fps (2,7 s), playback 2,16x per circa 1,25 s, mantenendo l'impatto di gameplay a 0,22 s e il blocco dei comandi a 1,35 s. Sorgente `SourceArt/Characters/Ezio/v2/ThrustSlash/ThrustSlash.fbx`, radice bloccata e root motion disattivato. `A_Ezio_Axe_Spin_Attack` resta disponibile, ma non è più l'attacco assegnato. Reazione: `A_Ezio_HitReaction`, aggiunta nella voce 029, assegnata a `HitAnim`.
- Nephilim usa `A_Nephilim_Attack` a 2,24x (circa 1,25 s), entro il blocco di feedback esistente, e `A_Nephilim_HitReaction` per la reazione al colpo.
- Le due nuove reazioni provengono da `Face_Punch_Reaction_1`, ciascuna sullo Skeleton del relativo personaggio. Importati i frame 60–135 (2,5 s), eliminando l'attesa iniziale di circa 2 s; `HitPlayRate=2,5` dà una reazione di 1 s, con ritorno all'Idle prima del termine del feedback del combattimento. Root motion disattivato e radice bloccata: la capsula non viene spostata dalla clip. Le texture dei personaggi restano quelle già in uso.
- Ezio e Nephilim hanno le rispettive `A_Ezio_Death` e `A_Nephilim_Death` (voce 031), assegnate a `DeathAnim`: su un colpo letale riproducono la caduta completa di circa 2,97 s a 1x e restano nell'ultima posa a terra. La velocità viene impostata esplicitamente, senza ereditare il playback accelerato della reazione al colpo. Non tornano all'Idle; i corpi restano visibili e attraversabili, esclusi dai turni e dalla navigazione.

A 0 HP il corpo rimane visibile nell'ultima posa di caduta, senza collisione, movimento o ostacolo di navigazione. Il personaggio può passare attraverso la sua posizione. Questo sostituisce il nascondimento usato nella prima versione.

Le copie locali delle animazioni hanno root motion disattivato e radice bloccata per non spostare gli attori durante il colpo. Le animazioni originali del template non sono state modificate.

## Arena

Posizioni iniziali (voce 056): Ezio (−3,5; −1,5 m), Nephilim (−3,5; 1,5), Zestial (−3,5; 4,5), Dreyfus (−6; −3), Occhio Torvo (−6; 3); guardie a x 3,5 m con y −3, 0 e 3, rivolte verso ovest; il Fanatico (voce 062) a (6,5; 0), rivolto verso ovest.


Tredici attori nella cartella Outliner `CombatPrototype/Arena`:

- Muro centrale di 1 × 7 metri, alto 1,8 metri.
- Quattro muri perimetrali bassi.
- Due blocchi laterali (1,8 × 2,6 m, alti 1,2 m).
- Rovine a nord (voce 040): muretto `Arena_NorthRuinWall` di 4 × 0,4 m, alto 1,1 m, centrato a (0; 5,6 m), con due colonne `Arena_NorthPillarW/E` di 0,6 × 0,6 m, alte 2,3 m, alle estremità (x ±2,3 m).
- A sud (voce 040): casse `Arena_SouthCrateW/E` di 1 × 1 m, alte 0,9 m, a (±2,6; −5,6 m) e colonna `Arena_SouthPillar` di 0,6 × 0,6 m, alta 2,3 m, a (0; −6 m).

Interno di circa 21 × 16 metri e due passaggi a nord e sud del muro, larghi circa 4,6 metri. Sono ostacoli di movimento e, dalla voce 035, di copertura: il muro centrale (1,8 m) dà copertura totale, i blocchi laterali (1,2 m) mezza copertura a chi vi sta dietro. Con 9 metri e portata di 1,5 m, il primo attacco attorno al muro costa circa 7,3–7,5 metri: già dal primo turno Nephilim e le guardie possono colpire; Ezio, con 7,5 m, ci arriva appena o no secondo il percorso. Le rovine e le casse (voce 040, richiesta dell'utente di rendere l'arena più varia) aggiungono mezza copertura, tre quarti accanto alle colonne e copertura totale dietro le colonne. Lasciano percorribili i passaggi: fra il muro centrale e le rovine resta un corridoio di circa 1,9 m, e oltre le rovine circa 2,1 m fino al muro nord; percorsi NavMesh verificati verso nord e sud. Elementi grigi e colonne scure con i materiali di prototipo già usati.

## Esplorazione

Introdotta nella voce 068. La mappa `Lvl_Exploration` parte in esplorazione; `Lvl_CombatPrototype` resta l'arena di solo combattimento e parte subito con l'iniziativa.

**Comandi in esplorazione**

- **Clic sul terreno:** il personaggio guidato cammina senza budget né turni. Gli altri quattro lo seguono in formazione, due file da due dietro di lui (1,7 e 3,4 m indietro, ±1,1 m di lato).
- **F1–F5, clic sul ritratto o clic su un alleato:** cambia il personaggio guidato.
- **Clic diretto su un nemico vivo:** avvia lo scontro con il suo gruppo; se il nemico non ha notato il gruppo può essere sorpreso (vedi sotto).
- **N:** attiva o disattiva la furtività del gruppo (voce 069). In combattimento N resta Nascondersi.
- **Clic su un forziere o un cancello:** il personaggio guidato lo raggiunge e prova ad aprirlo (voce 070). Se è chiuso a chiave viene rifiutato.
- **Clic su un PNG** (voce 073): dialogo; risposte con il clic o con i tasti 1–6.
- **F1–F5 in combattimento** (voce 072): durante il turno di un alleato, guida un personaggio fuori combattimento; il tasto F del personaggio di turno torna al turno.
- **Tasto destro su un oggetto:** menu Apri, Scassina, Forza (voce 071). In combattimento il tasto destro resta l'annullamento dell'incantesimo.
- **R:** riposo breve; **P:** riposo lungo (voce 070). In combattimento R resta Recuperare energie.
- **WASD, C, rotellina, tasto centrale, I, L, V:** come in combattimento.
- Le azioni di combattimento sono disattivate: `CanAct` è falso e `EndTurn` non ha effetto.

**Ingaggio**

- Ogni 0,25 s `CheckEngage` controlla se un nemico vivo vede un alleato vivo, con lo stesso cono di `IsSeenBy` usato per Nascondersi: 18 m e 120° dalla scheda, senza ostacoli. Se succede, `StartCombat` avvia lo scontro con il gruppo di quel nemico (`Group`); in alternativa lo scontro parte dal clic su un nemico.
- Partecipano (`Engaged`) i cinque alleati e solo i nemici del gruppo. `RollInitiative` mette in `TurnOrder` solo loro, e il giro dei turni in `EndTurn` usa la lunghezza di `TurnOrder`.
- La vittoria (`TeamDefeated`) conta solo i nemici ingaggiati. Gli altri gruppi restano fermi al loro posto.
- La barra dell'iniziativa mostra solo i partecipanti.
- Il registro riporta il motivo, per esempio "Guardia 2 vede Zestial" o "Ezio attacca Guardia 3".

**Fine dello scontro**

- Dopo una vittoria `UpdateCombatEnd` attende 3 s, poi `EndCombat`:
  - rialza con 1 HP gli alleati a terra;
  - toglie prono, trattenuto, stupore e paura;
  - termina concentrazione e Potenza del gigante;
  - torna all'esplorazione con `StartExploration`.
- HP, slot, oggetti e usi per scontro si conservano.
- La sconfitta resta definitiva.

**Furtività e sorpresa** (voce 069; prima di questa voce la sorpresa non esisteva)

- **Furtività del gruppo (N):** `ToggleSneak` accende la furtività e azzera `SneakPass`. Il gruppo cammina a 170 cm/s, accucciato, e l'HUD mostra i coni visivi dei nemici vivi: gialli, rossi se il nemico ha in vista un alleato (`SeesParty`).
- **Prova all'ingresso nel cono** (voce 071, sostituisce la prova unica al momento di N della voce 069):
  - `CheckEngage` usa `Detects`. Quando un alleato entra nel cono di un nemico (`IsSeenBy`, cioè cono e ostacoli) a più di 3 m, `SneakCheck` tira la sua Furtività, d20 + `StealthBonus` con svantaggio se `StealthDisadvantage`, contro la Percezione passiva di quel nemico. `ForcedD20` vale anche qui;
  - l'esito va nel banner dei tiri, nel registro e sopra l'eroe ("NON VISTO" o "VISTO");
  - un fallimento avvia lo scontro;
  - l'esito resta in `SneakPass[osservatore × UnitCount + alleato]` finché l'alleato resta nel cono. Uscendo si azzera, e rientrando si tira di nuovo;
  - entro 3 m chi è in vista viene sempre notato. Senza furtività vale la sola vista, come nella voce 068.
- **Sorpresa (5e):** se lo scontro parte dal clic del giocatore (`Ambush`), ogni nemico ingaggiato che non nota nessun alleato vivo è sorpreso (`Surprised`). Per notarlo usa `KnowsOf`, che non tira: conta la vista senza furtività, la vista entro 3 m o una prova già fallita contro quel nemico.
  - mostra "SORPRESO" e il registro lo annota;
  - non ha reazioni fino alla fine del suo primo turno;
  - nel primo turno ha velocità 0 (`MoveSpeed`), nessuna azione né azione bonus, e il turno passa da solo;
  - `EndTurn` toglie la sorpresa e restituisce la reazione.
  - Se invece è un nemico a vedere il gruppo, nessuno è sorpreso.
- **Alleati fuori combattimento** (voce 072, come in Baldur's Gate 3, per richiesta dell'utente; sostituisce l'inizio nascosto della voce 069, in cui tutti gli alleati entravano nello scontro):
  - **All'avvio**, con la furtività attiva, `SplitParty` (chiamata da `StartCombat` prima di `RollInitiative`) lascia fuori dallo scontro ogni alleato vivo che nessun nemico ingaggiato ha notato (`KnowsOf`). Fa eccezione chi ha attaccato con il clic (`Ambush` e personaggio guidato).
    - Gli esclusi hanno `OutCombat`, `Engaged` falso e `Hidden` vero, quindi l'IA non li considera bersagli. Non entrano nell'iniziativa; sopra di loro compaiono "NON SCOPERTO" e la targhetta "(fuori combattimento)".
    - La furtività del gruppo resta attiva finché c'è qualcuno fuori (`AnyOutCombat`), e con essa i coni visivi.
    - Senza furtività entrano tutti, come prima.
  - **Alleati nello scontro non visti:** un alleato che entra nello scontro ma è fuori dalla vista dei nemici ingaggiati parte nascosto, come nella voce 069.
  - **Guida libera:** durante il turno di un alleato, il tasto F di un personaggio fuori combattimento lo seleziona (`SelectFree`): lo scontro resta fermo in attesa.
    - Il personaggio non è più un ostacolo del NavMesh, il controller lo possiede, la camera lo segue e cammina accucciato a 170 cm/s.
    - I clic passano da `FreeClickCommand`: terreno per muoversi senza budget, un altro alleato fuori combattimento per cambiare, il personaggio di turno per tornare.
    - Il tasto F del personaggio di turno torna al turno (`ExitFree`), che rende di nuovo l'unità un ostacolo e attende il NavMesh. Lo fa anche `EndTurn`.
  - **Scoperta:** `OutCombatTick` controlla ogni 0,2 s, anche durante i turni nemici, ogni alleato fuori combattimento contro ogni nemico ingaggiato con `Detects`, cioè la prova di Furtività all'ingresso nel cono e il limite di 3 m.
    - Se è scoperto, `JoinCombat` tira la sua iniziativa e lo inserisce nell'ordine dei turni in base a `InitKey`, senza cambiare il turno in corso. Se si inserisce prima della posizione attuale agisce dal round successivo.
    - Lo stesso accade se subisce danni (`ApplyHit`).
  - **Attacco di sorpresa:** un clic su un nemico ingaggiato porta il personaggio a 1,25 m e attacca in mischia all'arrivo; se è già in portata attacca subito (`FreeAttack`).
    - L'attacco usa `RollAttack`, con vantaggio perché il personaggio è nascosto, poi `JoinCombat` con l'azione spesa (`JoinSpent` 1). Nel registro e nel banner compaiono il tiro e l'ingresso nello scontro.
    - Al primo turno dell'alleato `StartTurn` toglie l'azione e lascia l'azione bonus. Il valore 2 di `JoinSpent`, per l'azione bonus, è previsto ma nessun gesto attuale lo usa.
    - `SneakUsed`, `RangedMode` e `GiantBonusUsed` del personaggio di turno vengono salvati e ripristinati attorno al tiro.
  - Gli alleati fuori combattimento non fanno attacchi di opportunità (`CanOpportunityReact`) e `RevealCheck` non li rivela: per loro vale solo la prova nel cono.
  - Alla fine dello scontro `StartExploration` azzera `OutCombat` e `FreeUnit`, e il gruppo riprende a seguire il personaggio guidato.
  - **Limiti:**
    - da fuori combattimento si può solo muoversi e attaccare in mischia; incantesimi, oggetti, Spinta e tiro a distanza non sono disponibili;
    - la guida libera è possibile solo nel turno di un alleato vivo che agisce. Se nello scontro restassero soltanto alleati a terra, chi è fuori non potrebbe muoversi;
    - i nemici di altri gruppi non scoprono gli alleati fuori combattimento durante uno scontro.

**Oggetti interattivi** (voce 070)

- **`BP_Interactable`** in `/Game/CombatPrototype/Interactables/`: attore con i componenti `Base` e `Lid`, configurato dalle variabili modificabili per istanza.
  - `Kind`: 0 forziere, 1 cancello.
  - `Label`: nome nel registro.
  - `Loot`: bottino nello stesso formato del campo `Items` delle schede, per esempio `HealingPotion:1,Stone:2`.
  - `LockDC`: CD per forzarlo; 0 significa nessuna serratura.
  - Il construction script trasforma il tipo 1 in un pannello di 5 × 3 m con `MI_Gate` e nasconde il coperchio.
  - Materiali `MI_Chest`, `MI_ChestTrim` e `MI_Gate`, istanze di `BasicShapeMaterial`.
- **Uso:**
  - il clic su un oggetto passa da `ExploreClick` a `ClickObject`. Se il personaggio guidato è entro 2,6 m, `UseObject` agisce subito; altrimenti il personaggio raggiunge un punto a 1,15 m dall'oggetto, dal proprio lato, e `ExploreTick` lo usa all'arrivo (`PendingUse` / `PendingObj`);
  - un clic sul terreno annulla l'uso in sospeso;
  - il clic sinistro è sempre un tentativo di apertura (voce 071). Se l'oggetto è chiuso a chiave (`LockDC` > 0) non si apre: compaiono "CHIUSO A CHIAVE" sopra il personaggio, una riga nel registro e l'indicazione del tasto destro;
  - il tasto destro su un oggetto ancora chiuso apre un menu contestuale disegnato dall'HUD (`ObjectMenu` → `OpenMenuFor`, `DrawObjectMenu`). Le voci sono Apri e, se c'è una serratura, Scassina e Forza, con bonus, CD e probabilità come in BG3. La scelta (`ObjectAction`) porta il personaggio all'oggetto come il clic sinistro (`PendingMode`). Un clic altrove chiude il menu, che occupa la sua area dell'HUD (`IsPointOverUI`);
  - **Scassina:** d20 + `ToolsBonus` (destrezza più competenza negli arnesi da scasso). Le schede non hanno questo valore: con le classi attuali coincide con il TS di Destrezza (`SaveBonus`), perché solo il ladro ha sia la competenza nei TS di Destrezza sia quella negli arnesi. Non serve possedere gli arnesi;
  - **Forza:** d20 + `Athletics`;
  - entrambe sono prove contro `LockDC`, mostrate nel banner, e si possono ritentare anche con un altro personaggio. Una riuscita toglie la serratura e apre l'oggetto; un fallimento mostra "FALLITO";
  - il forziere aggiunge il bottino all'inventario del personaggio guidato, mostra "BOTTINO" e annota gli oggetti nel registro; il coperchio ruota di 105° sulla cerniera posteriore;
  - il cancello sprofonda di 3,1 m in circa 0,8 s, poi perde la collisione. Il NavMesh dinamico apre il passaggio.
- **Nella mappa:**
  - "Cassa chiusa" a (6; −10 m), CD 12, contiene una pozione e un sasso;
  - "Forziere delle guardie" nella zona A, a (41; −11 m), contiene due pozioni e due sassi;
  - "Cancello" nel varco nord del secondo tramezzo, a (45; 10,5 m), da aprire per raggiungere la zona B.

**Dialoghi con i PNG** (voce 073, in stile Baldur's Gate 3)

- **`BP_NPC`** in `/Game/CombatPrototype/Interactables/`: figlio di `BP_Interactable` con `Kind` 2.
  - Ha il componente `Body`: manichino `SKM_Quinn_Simple` con `MM_Idle` in loop, senza collisione.
  - Il construction script trasforma `Base` in un pilastro invisibile di 0,5 × 0,5 × 1,8 m, che riceve i clic e fa da ostacolo, e nasconde `Lid`.
- **Dati del dialogo**, in variabili modificabili per istanza:
  - `Lines`: una battuta per nodo; l'indice è il nodo e `|` va a capo;
  - risposte in array paralleli, uno per risposta:
    - `OptNode`: nodo in cui compare la risposta;
    - `OptText`: testo;
    - `OptSkill`: prova, −1 nessuna, poi 0 Persuasione, 1 Inganno, 2 Intimidazione, 3 Intuizione;
    - `OptDC`: CD della prova;
    - `OptNext` / `OptFail`: nodo successivo in caso di riuscita (o senza prova) e di fallimento; −1 termina;
    - `OptEffect`: effetto alla riuscita, 0 nessuno, 1 consegna gli oggetti di `OptArg` (formato di `Loot`) al personaggio che parla, 2 sblocca l'oggetto interattivo con `Label` = `OptArg` (`LockDC` 0);
    - `OptArg`: argomento dell'effetto;
  - `OptTried`, a runtime: risposte già usate.
- **Avvio:** il clic sinistro o destro sul PNG passa da `ClickObject` (avvicinamento a 1,15 m come per gli oggetti) a `UseOrTalk`, che chiama `StartDialogue`.
  - Il personaggio guidato si ferma e diventa chi parla (`DlgSpeaker`); PNG e personaggio si girano l'uno verso l'altro.
  - Il registro annota la conversazione: battute del PNG, risposte e tiri.
- **Regia cinematografica** (voce 074, sostituisce il riquadro in basso a sinistra della voce 073):
  - **Camera:** `CineStart` crea una `CameraActor` (`DlgCam`, FOV `DlgFov` 50) e vi passa con `SetViewTargetWithBlend` in 0,9 s, dalla vista dall'alto all'altezza degli occhi. `EndDialogue` torna al personaggio guidato in 0,8 s.
  - **Inquadrature:** `CineShot`, a ogni frame da `DlgTick` (chiamata da `ExploreTick`), calcola le inquadrature dalle teste dei due interlocutori (`HeadPos`: socket "Head" del personaggio o "head" del corpo del PNG, +8 cm).
    - Sono campo e controcampo da sopra la spalla: camera a 1,1 m dietro chi ascolta e 55 cm di lato, all'altezza media degli occhi, puntata 20 cm di lato rispetto alla testa di chi parla.
    - La camera resta sempre dallo stesso lato dell'asse (`DlgSide`, regola dei 180°) e si avvicina lentamente, 4 cm/s per 8 s.
  - **Turni di parola:**
    - quando parla il PNG la camera è su di lui, con le risposte visibili (`DlgShot` 0);
    - scelta una risposta, la camera passa sul personaggio, che "dice" la sua battuta come sottotitolo (`DlgSay`, `DlgShot` 1). La battuta dura `DlgHold` = 1,2 s + 0,045 s per carattere, fra 1,8 e 4 s, e le risposte sono nascoste;
    - poi si torna al PNG con la risposta nuova.
    - Un clic in qualsiasi punto o un tasto 1–6 salta la battuta.
    - Se la risposta termina il dialogo, la battuta viene comunque mostrata e poi la camera torna (`DlgClosing`).
  - **Inquadratura libera:** gli altri alleati che cadono entro 75 cm dalla linea camera-bersaglio sono nascosti per quell'inquadratura e ricompaiono alla fine. Durante il dialogo i compagni non si riposizionano (`UpdateFollowers` sospeso) e F1–F5 non cambiano personaggio (`SetLeader`).
- **Riquadro:** con il dialogo aperto l'HUD disegna solo `DrawDialogue`, senza coni, targhette, barra del gruppo e registro.
  - Bande nere sopra e sotto (8,5% dell'altezza) e il tiro dell'ultima prova nella banda superiore.
  - Sottotitolo centrato con il nome in oro.
  - Sotto, il riquadro centrato delle risposte numerate.
  - L'intera schermata conta come interfaccia (`IsPointOverUI`).
  - Le prove sono in oro, come in BG3: abilità, CD, bonus e probabilità, per esempio `[PERSUASIONE CD 12, d20 +5: 70%]`.
  - Si sceglie con il clic sulla risposta (hitbox `Dlg<k>`) o con i tasti 1–6. In combattimento gli stessi tasti restano gli incantesimi.
  - Se un nodo non ha risposte visibili compare "Termina la conversazione".
- **Prove** (`DlgChoose`): d20 (o `ForcedD20`) + `SkillOf(chi parla, abilità)` contro la CD. Il 20 naturale riesce sempre e l'1 naturale fallisce sempre, come in BG3.
  - Il tiro va nel banner e nel registro, con "RIUSCITO" o "FALLITO" sopra il personaggio.
  - Ogni prova si tenta una sola volta, riuscita o no, e poi la risposta sparisce.
- **Effetti** (`DlgEffect`): quando un effetto riesce, spariscono tutte le risposte con lo stesso effetto e argomento. Per esempio, ottenuta la chiave con l'Inganno sparisce anche la via dell'Intimidazione.
- **Durante il dialogo:**
  - i clic sul mondo e il menu del tasto destro sono bloccati (`ExploreClick`, `ObjectMenu`), e il riquadro occupa la sua area dell'HUD (`IsPointOverUI`);
  - F1–F5 cambiano ancora il personaggio guidato, ma chi parla resta lo stesso;
  - se inizia uno scontro, `StartCombat` chiude il dialogo (`EndDialogue`).
- **Abilità sociali:** campi `PersuasionBonus`, `DeceptionBonus`, `IntimidationBonus` e `InsightBonus` della scheda, letti da `LoadSheets` in `SkillBonus` (indice unità × 4 + abilità).

  | Scheda | Persuasione | Inganno | Intimidazione | Intuizione |
  | --- | --- | --- | --- | --- |
  | Ezio | +5 | +8 | +2 | +4 |
  | Nephilim | −1 | −1 | +2 | +1 |
  | Zestial | +6 | +3 | +6 | +0 |
  | Dreyfus | +7 | +7 | +4 | +4 |
  | Occhio Torvo | +4 | +7 | +7 | +1 |
  | Guardia | +0 | +0 | +0 | +0 |
  | Fanatico | +2 | +2 | +2 | +1 |

  I modificatori sono quelli di Carisma e Saggezza ricavabili dai TS delle schede. Le competenze (+3), e la Maestria nell'Inganno di Ezio, sono una scelta plausibile per le classi, perché le schede non riportavano le abilità.
- **Nella mappa:** "Mirella", contrabbandiera, nella zona di partenza a (9; 6 m).
  - Chi sei?
  - Persuasione CD 12: due pozioni.
  - Intimidazione CD 14 o Inganno CD 13: chiave della "Cassa chiusa".
  - Intuizione CD 10: un consiglio sulle guardie.
  - Congedo.
- **Limiti:**
  - nessuna animazione del parlato né labiale: i personaggi restano nella posa di attesa, e Mirella è un manichino senza volto;
  - nessuna verifica di collisione della camera con i muri: un dialogo contro una parete potrebbe inquadrarla da dentro;
  - nessun PNG che possa diventare ostile o unirsi a uno scontro;
  - nessun aiuto degli altri membri del gruppo alle prove;
  - lo stato della conversazione non si salva fra le sessioni.

**Riposo** (voce 070, in stile Baldur's Gate 3)

- **Riposo breve (R):** due per ogni riposo lungo (`ShortRests`). Ogni alleato vivo recupera metà degli HP massimi, regola di BG3 al posto dei dadi vita che le schede non hanno, e gli usi di Recuperare energie, Azione impetuosa, Runa del fuoco e Runa della pietra. I warlock, riconosciuti da "Warlock" nella classe, recuperano anche gli slot del patto.
- **Riposo lungo (P):** HP massimi, tutti gli slot e tutte le capacità, compresa Potenza del gigante. Rialza chi fosse a terra e riporta a 2 i riposi brevi. Non consuma provviste.
- I massimi vengono da `LoadSheets`, in `SlotsMax`, `SecondWindMax`, `ActionSurgeMax`, `GiantsMightMax`, `FireRuneMax` e `StoneRuneMax`. Gli oggetti non si ricaricano.
- Il riquadro a sinistra della party bar ricorda i comandi e i riposi brevi rimasti. Con la furtività attiva il titolo diventa "ESPLORAZIONE - FURTIVITA".

**Configurazione**

- Le unità non sono più scritte nel grafo. Il controller le crea in `BeginPlay` dagli array di configurazione:
  - `SpawnClassPaths`, `SpawnLocs`, `SpawnYaws`, `SpawnNames`, `SpawnRows` (righe di `DT_CombatSheets`, lette da `LoadSheets`);
  - `SpawnGroups`, `SpawnAllies`, `StartExploring`.
  - L'indice 0 è il pawn del GameMode (Ezio).
  - I valori di `BP_CombatController` riproducono l'arena di sempre.
- `BP_ExploreController` è un figlio con `StartExploring` vero e la disposizione della mappa di esplorazione. `BP_ExploreGameMode` è un duplicato di `BP_CombatGameMode` che usa quel controller, e `Lvl_Exploration` lo imposta come override.
- **Controller dei seguaci:** in esplorazione il controller del giocatore possiede solo il personaggio guidato. Agli altri alleati `SetLeader` assegna un `AIController` (`SpawnDefaultController`) e li muove con `SimpleMoveToLocation`, verso punti proiettati sul NavMesh.
- **Navigazione:**
  - gli alleati non modificano il NavMesh e usano l'evitamento RVO, perché si muovono insieme;
  - i nemici vivi restano ostacoli;
  - all'avvio dello scontro l'evitamento si spegne e i seguaci si fermano, mentre `StartTurn` ripristina gli ostacoli come prima.
  - il `RecastNavMesh` di `Lvl_Exploration` è dinamico, ma ha "Force Rebuild on Load" spento (voce 075). La mappa usa il NavMesh salvato, così il Play avviato subito dopo l'apertura della mappa ha già i percorsi. Dopo modifiche alla geometria o agli oggetti della mappa, ricostruire il NavMesh (Build > Build Paths) e salvare.

**Mappa `Lvl_Exploration`**

Livello non partizionato di circa 90 × 32 m, con illuminazione uguale all'arena. Gli attori sono nelle cartelle Outliner `Exploration/*`.

- **Muri:**
  - i muri esterni e i due tramezzi sono alti 3 m, quindi bloccano la vista;
  - i muretti di 1 m non la bloccano, perché il raggio di vista parte a circa 1,6 m.
- **Partenza** (x da −10 a 15 m): il gruppo è in formazione attorno a (−5; 0 m).
- **Tramezzo a x 15 m**, con un varco centrale di 5 m.
- **Zona A** (x da 15 a 45 m): Guardia 1 e Guardia 2 (gruppo 1) a x 33 m, rivolte verso il varco. Davanti a loro un muro centrale di 1,8 m, colonne, casse, blocchi e un muretto.
- **Tramezzo a x 45 m**, con un varco a nord (y da 8 a 13 m).
- **Zona B** (x da 45 a 80 m): Guardia 3 e Guardia 4 a x 65 m e il Fanatico a (72; 4 m), cioè il gruppo 2, con altre coperture e un altare.

Con 18 m di vista, il gruppo 2 non vede dentro la zona A.

## Asset e responsabilità

Tutti gli asset specifici sono sotto `/Game/CombatPrototype/`.

| Asset | Responsabilità |
| --- | --- |
| `Lvl_CombatPrototype` | Arena, illuminazione, navigazione dinamica e override del GameMode. |
| `BP_CombatGameMode` | Selezione di controller, personaggio e HUD del prototipo. |
| `Lvl_Exploration`, `BP_ExploreGameMode`, `BP_ExploreController` | Mappa di esplorazione, il suo GameMode e il controller figlio con disposizione e gruppi propri (voce 068). |
| `BP_CombatController` | Inizializzazione, caricamento delle schede, iniziativa e turni, reazioni e attacchi di opportunità, budget, navigazione, pianificazione degli attacchi, tiri, IA, danno e conclusione dello scontro. |
| `BP_CombatUnit` | Manichino e camera del template, impostazioni di collisione/navigazione, animazioni e stato del feedback; configurazione per unità `MoveSpeed`, `AttackAnim`, `AttackPlayRate`, `HitAnim`, `HitPlayRate`, `DeathAnim`. |
| `BP_CombatUnit_Ezio` | Configurazione di Ezio: mesh, Animation Blueprint, 290 cm/s, attacco. |
| `BP_CombatUnit_Nephilim` | Configurazione di Nephilim: mesh e Skeleton propri, Animation Blueprint, 600 cm/s, attacco. |
| `BP_CombatUnit_Zestial`, `BP_CombatUnit_Dreyfus`, `BP_CombatUnit_OcchioTorvo` | Duplicati di `BP_CombatUnit_Nephilim` con mesh, Animation Blueprint e clip propri (voce 056). Zestial impugna `DA_Halberd`, Occhio Torvo `DA_Scimitar`, Dreyfus nessuna arma (voce 057). |
| `BP_CombatUnit_Guard` | Configurazione delle guardie: balestra pesante iniziale e posa di mira (voce 043). |
| `BP_CombatUnit_Fanatic` | Fanatico del culto (voce 062): manichino senza armi, con i materiali `Materials/MI_Fanatic_01/02` (tinta rosso scuro). |
| `BP_CombatBolt` | Dardo visibile dei tiri a distanza (voce 044). Dalla voce 060 anche proiettile ed esplosione degli incantesimi (`SetSpellLook`, `BurstRadius`). |
| `Materials/M_SpellFX` | Materiale additivo non illuminato degli effetti degli incantesimi, parametri `Color` e `Glow` (voce 060). |
| `Materials/M_CombatBolt` | Materiale emissivo arancione del dardo. |
| `Animations/AN_CombatAimCrossbow` | Copia locale di `MF_Rifle_Idle_ADS`, posa di mira delle guardie. |
| `BP_CombatHUD` | Interfaccia Canvas a scala adattiva: barra dell'iniziativa, pannello azioni con pulsanti, registro di combattimento, percorso, probabilità, riquadro del tiro, barre HP e testo flottante. |
| `Data/S_CombatSheet` | Struttura della scheda di combattimento. |
| `Data/DT_CombatSheets` | Schede di Ezio, Nephilim, Zestial, Dreyfus, Occhio Torvo, Guardia e Fanatico. |
| `Data/S_Spell`, `Data/DT_Spells` | Struttura e tabella degli incantesimi (voce 060). |
| `Animations/AN_CombatAttack` | Copia locale di `MM_Attack_01`. |
| `Animations/AN_CombatHit` | Copia locale di `MM_HitReact_Front_Lgt_01`. |
| `Animations/AN_CombatDeath` | Copia locale di `MM_Death_Front_01`. |

Asset di Ezio in `/Game/Characters/Ezio/` (sorgenti esclusivamente in `SourceArt/Characters/Ezio/v2/`, comprese `HitReaction/`, `Death/` e `ThrustSlash/`): `SK_Ezio`, `SK_Ezio_Skeleton`, `SK_Ezio_PhysicsAsset`, `M_Ezio` (PBR: base color, normal, roughness e metallic come Masks), `T_Ezio_*`, `ABP_Ezio`, `Animations/BS_Ezio_Locomotion` e 14 clip `Animations/A_Ezio_*`. I percorsi principali sono stati riusati; le 9 clip esclusivamente V1 non referenziate sono state eliminate nell'editor.

Nephilim ha la stessa struttura in `/Game/Characters/Nephilim/`: `SK_Nephilim`, `SK_Nephilim_Skeleton`, `SK_Nephilim_PhysicsAsset`, `M_Nephilim`, quattro `T_Nephilim_*`, `ABP_Nephilim`, `Animations/BS_Nephilim_Locomotion` e 16 `Animations/A_Nephilim_*`. Sorgenti in `SourceArt/Characters/Nephilim/`, comprese `HitReaction/` e `Death/`. Le clip aggiuntive sono importate ma non introducono nuove azioni di gameplay.

Zestial, Dreyfus e Occhio Torvo (voce 056) hanno la stessa struttura in `/Game/Characters/Zestial/`, `/Game/Characters/Dreyfus/` e `/Game/Characters/OcchioTorvo/`: `SK_<Nome>`, Skeleton e PhysicsAsset propri, `M_<Nome>` (duplicato di `M_Nephilim` con le quattro texture del personaggio), `T_<Nome>_*`, `ABP_<Nome>` (duplicato di `ABP_Nephilim` sullo Skeleton del personaggio), `Animations/BS_<Nome>_Locomotion` (Idle 0, Walk 167, Run 600 cm/s) e tutte le clip fornite come `Animations/A_<Nome>_*` (20 per Zestial, 22 per Dreyfus e Occhio Torvo). Sorgenti in `SourceArt/Characters/<Nome>/`; per Dreyfus e Occhio Torvo morte e reazione al colpo sono in `Death/` e `HitReaction/`. Altezze della mesh: Zestial 1,85 m, Dreyfus 1,80 m, Occhio Torvo 1,68 m. Configurazione delle unità:

| Unità | Attacco | Reazione | Morte | Salto |
| --- | --- | --- | --- | --- |
| Zestial | `A_Zestial_Attack` a 2,24x | `A_Zestial_HitReaction` a 2,83x | `A_Zestial_Death` | `A_Zestial_Jump_InPlace` |
| Dreyfus | `A_Dreyfus_Axe_Spin_Attack` a 2x | `A_Dreyfus_HitReaction` a 2,83x | `A_Dreyfus_Death` | `A_Dreyfus_Jump_InPlace` |
| Occhio Torvo | `A_OcchioTorvo_Axe_Spin_Attack` a 2x | `A_OcchioTorvo_HitReaction` a 4,5x | `A_OcchioTorvo_Death` | `A_OcchioTorvo_Jump_InPlace` |

Le clip di incantesimo `Charged_Spell_Cast` sono usate per il lancio dalla voce 060 (`CastAnim`). `Skill_01` e `Skill_03` di Dreyfus e Occhio Torvo restano disponibili.

Le regole sono nei grafi Blueprint. Python è stato usato solo per authoring, ispezione e prove nell'editor tramite Unreal MCP.

## Verifiche già eseguite

Le verifiche sono documentate con il contesto della rispettiva versione nel changelog; non sono una suite automatica rieseguita a ogni apertura del progetto.

- Budget, arresto a zero metri, clic e passaggio dei turni.
- Assenza di movimento fuori turno e ritorno all'animazione di riposo.
- Pianificazione attorno a muri e unità ferme, punto libero in portata, limite degli attacchi per azione e portata di mischia (1,5 m fra i centri dalla voce 015).
- Tiri (voce 017): soglia della CA, critico, mancato, doppio attacco, Attacco furtivo con e senza alleato vicino, probabilità nell'anteprima.
- Attacco e reazione senza spostare le coordinate degli attori; blocco temporaneo dei comandi e ritorno all'Animation Blueprint.
- Corpi visibili e attraversabili, esclusi dalla navigazione.
- Scontro completo con tiri casuali: vittoria al round 5 con HP `[0,29,0,0]` (voce 017). Le prove con 100 HP fissi delle voci 011–015 appartengono alla versione precedente.
- Iniziativa, rotazione per `TurnOrder`, round, attacchi di opportunità di guardie e alleati, ripresa del movimento e dell'attacco in attesa, morte durante il movimento (voce 018).
- Scatto oltre i 9 m, Disimpegno senza attacchi di opportunità, avviso dell'anteprima sul passaggio accanto a un nemico (voce 019).
- Azione scaltra (doppio Scatto, Disimpegno bonus più attacco), Recuperare energie, azione consumata dal primo attacco (voce 020).
- Nascondersi dietro il muro, vantaggio con furtivo, rivelazione all'attacco e da fermi in vista, guardie che ignorano i nascosti (voce 021).
- Cono di vista: davanti, dietro e di lato alle guardie (50° visto, 70° non visto), cono rosso con Nascondersi disattivato, round completo delle guardie (voce 022).
- Suite di regressione dopo le animazioni di morte (voce 032): Attacco extra e terzo attacco rifiutato, attacco di opportunità all'uscita dalla portata e ripresa del movimento, Recuperare energie, Scatto come azione e budget di 18 m, Azione scaltra (Nascondersi, Disimpegno), avvicinamento con clic reale e attacco con vantaggio e furtivo, critico e 1 naturale, guardie con due attacchi, salto delle unità sconfitte, vittoria e sconfitta con comandi bloccati.
- Velocità di Ezio 7,5 m, balestra leggera con clic reale (tiro da fermo, Caricamento, rifiuto del secondo tiro), anteprima con probabilità, furtivo, svantaggio e copertura, copertura misurata su muro, blocchi e creature, IA delle guardie (Scatto, bersaglio, nessuna provocazione inutile, ripiegamento con Disimpegno), regressione della mischia (voci 033–036).
- Arena con rovine e casse (griglie di copertura, percorsi), arma mantenuta all'inizio del turno, suite di regressione completa con coperture reali e correzione dell'anteprima del tiro, Schivata prodigiosa, Azione impetuosa, guardie con balestra pesante, dardo visibile, vittoria e sconfitta (voci 040–044); build pacchettizzata Win64 avviata sulla mappa del prototipo, senza partita completa (voce 045).
- Guardie contro alleati a terra (vantaggio, critico in mischia, morte dopo due colpi; tiro a distanza con vantaggio e svantaggio annullati) e Salto delle guardie su un percorso minacciato (voce 054).
- Spinta a terra delle guardie decisa dalle probabilità: nessuna spinta con `AIShoveBias` 1, spinta della guardia che ha l'alleato dopo di sé con 2, attacchi successivi con vantaggio e rialzarsi a metà movimento (voce 055).
- Cinque alleati contro tre guardie (voce 056): iniziativa a 8 unità, turni e salti delle unità a terra, IA delle guardie, Spinta a terra contro Occhio Torvo (62%, poi attacco con vantaggio), Aiutare fra alleati non contigui negli indici, sconfitta con tutti e cinque a terra e vittoria con le tre guardie sconfitte.
- Compilazione dei Blueprint modificati con avvisi trattati come errori e controllo dei log runtime delle prove.

Per nuove modifiche seguire `AGENTS.md` e `CONSTITUTION.md`, aggiornando `CHANGELOG.md` con l'autore effettivo.

## Versionamento

La cartella è una repository Git sul branch `main`, con remoto `origin` su `https://github.com/PregioSky/RalyaLandsGame.git`.

Gli asset `.uasset` e `.umap` sono gestiti con Git LFS. Su un altro computer serve Git LFS installato per scaricare gli asset effettivi durante il clone. `.gitignore` esclude cache, cartelle generate e impostazioni locali; `Content`, `Config`, il `.uproject` e i documenti condivisi vengono versionati.

Le modifiche al gameplay restano soggette alle regole di verifica e aggiornamento del changelog. Per controllare il lavoro locale usare `git status`; i confronti visuali dei Blueprint richiedono gli strumenti dell'editor, poiché gli asset sono binari.

