# Revisione didattica di SistemiLab

Il piano comprende l’[edizione standard](https://github.com/marzione00/Archittetura_PUB_) e l’[edizione ad alta leggibilità](https://github.com/marzione00/Architettura_PUB_accessibile). Le 45 iterazioni si svolgono in sequenza. I primi 42 passaggi seguono il corso, gli ultimi tre verificano il risultato d’insieme.

Il primo aggiornamento comprende la riscrittura dell’introduzione, esempi mirati negli altri moduli, correzioni di concordanza nelle prove e il ripristino delle transizioni del laboratorio. La revisione integrale riparte dall’introduzione per verificare anche questi interventi nel contesto.

## Avanzamento

**01 · Introduzione · Riesaminata nelle due edizioni.** Le quattro unità comprendono otto esercizi e introducono 15 termini. Le modifiche allineano l’ordine dei tasti alla simulazione di 0.1 e rendono esplicita la sottrazione nella previsione di 0.2. In 0.3 e 0.4 le indicazioni richiamano titoli ed etichette anche quando cambiano i colori o si usano le scene testuali. I tre indizi per la somma 6 + 7 mostrano come arrivare a 10 e completare il calcolo.

- **Caso da ripetere** · In 0.2 con A = 4 e B = 3, le due sequenze danno rispettivamente (4 + 3) × 2 − 1 = 13 e 4 × 2 − 1 + 3 = 10. Nel primo programma anche 5 e 2 danno 13.
- **Verifiche** · Per il codice comune dell’introduzione sono stati confrontati calcoli e tracce su 100 coppie di addendi, 162 configurazioni dei due programmi, 119.772 configurazioni del contatore e cinque sequenze di comandi. I controlli delle transizioni verificano il bilancio di tutte le unità in entrambe le edizioni.
- **Controllo aggiuntivo** · In 2.4.4, con le scene testuali su uno schermo da 320 pixel, la tabella occupava più spazio della pagina. Nell’edizione ad alta leggibilità lo scorrimento è circoscritto alla descrizione. Verificati frecce da tastiera, passaggio alle scene grafiche e ridimensionamento.
- **Copertura visiva** · In Chromium sono state aperte le cinque fasi delle 208 unità per edizione, con le impostazioni iniziali degli esperimenti. Il controllo automatico delle larghezze e della presenza dei testi non sostituisce la prova con un lettore di schermo.

**02 · 1.1 · Il calcolatore e la vita di un programma.** Rilette nelle due edizioni le sei unità, le figure e le tracce guidate, i 13 esercizi, i generatori della prova e le 26 voci del glossario. Confronto con il capitolo 1.1 della dispensa, compresi laboratorio, problemi ed esercizi risolti.

- **Dal testo al file eseguibile** · La spiegazione di `puts` distingue i caratteri dai valori che li rappresentano. Le due «l» di hello mostrano perché celle diverse possono contenere lo stesso dato. In `hello.o` la chiamata è già tradotta e il riferimento a `puts` resta da collegare. L’unità distingue la segnalazione del linker dalla causa del problema.
- **Dal comando all’esecuzione** · L’albero include `dati/voti.txt`. Al primo nome mancante la scena interrompe la ricerca e lascia inesplorati i nomi successivi. Il correttore distingue maiuscole, spazi interni e punteggiatura nei percorsi. La shell mantiene il suo PID, il figlio mantiene il proprio al cambio di programma. Corretto il conteggio al momento dell’apertura con `>`.
- **Lettura e didattica** · Gli esempi introducono le definizioni. Le domande guidate lasciano da calcolare l’indirizzo o da riconoscere la funzione dello strumento. I riscontri spiegano i passaggi senza attribuire una causa certa alla risposta errata.
- **Riscontri riproducibili** · Compilato con GCC l’esempio della dispensa, anche con collegamento statico. Senza la libreria il linker segnala il riferimento a `puts`. Con `Aè` la riga contiene 65, 195, 168 e 10. Partendo da due righe, `./hello > esito` seguito da due `./hello >> esito` lascia prima una riga, poi due e infine tre.
- **Controlli automatici per edizione** · Verificati 77 casi di laboratorio (891 passi), le risposte dei 13 esercizi e le 5.994 domande generate nelle 999 varianti. Aggiunti test ripetibili in `controlli_transizioni.js`. Superati i controlli del capitolo, quelli dell’interfaccia e le transizioni dei 208 bilanci. In Chromium locale sono state aperte le 30 fasi e provate le risposte agli esercizi e alla variante 27, a 1366 pixel nell’edizione standard e a 320 pixel con le scene testuali nell’altra.
- **Limiti** · I cinque rinvii alle sfide coincidono con l’elenco del capitolo. Le attività sulla piattaforma esterna e la lettura con tecnologie assistive reali restano fuori da questo controllo.

**03 · 1.2 · Rappresentazione binaria ed esadecimale.** Rilette nelle due edizioni le quattro unità, le figure, gli esperimenti, gli otto esercizi, le sei domande della prova con i rispettivi generatori e le 13 voci di glossario. Confronto con il capitolo 1.2 della dispensa, dalle soglie del ricevitore alla ricostruzione dei dati in memoria.

- **Misure e rappresentazione** · Le soglie 0,8 V e 2,0 V appartengono alle fasce di lettura garantita. Il testo distingue la capacità di quattro fili dal numero di sequenze compatibili con le misure. In 1.2.2 il laboratorio ora accetta anche 0 e gestisce il residuo iniziale nullo. La lezione mostra perché 10110 e 00010110 valgono entrambi 22 e quando occorre conservare gli otto bit.
- **Ordine e significato** · Aggiunta la sequenza simmetrica `12 AB AB 12`. La simulazione ricostruisce il numero dalle celle in entrambe le letture. Per `2C 01 00 00` in little-endian si ottiene 1 × 256 + 44 = 300. Per `48 69 21` come testo ASCII il correttore richiede `Hi!` e distingue maiuscole, spazi interni e punteggiatura. Nei quesiti che richiedono due cifre esadecimali, la risposta `C` al posto di `0C` riceve una spiegazione sullo zero iniziale.
- **Scrittura e accessibilità** · Riviste le consegne, le spiegazioni dei pesi e le diagnosi, compresa quella per il primo filo di `110`. Nell’edizione accessibile ogni filo ha una descrizione unica. Le tre righe della tabella di 1.2.4 hanno intestazioni associate ai dati e lo spazio ha un’etichetta esplicita.
- **Controlli automatici per edizione** · Il controllo ordinario campiona 39 numeri in 1.2.2. Un test aggiunto a `controlli_transizioni.js` verifica tutti i 256 valori. In totale controllate separatamente 270 configurazioni, 6.955 passi e le 5.994 risposte delle 999 varianti. Fra queste, 293 varianti includono una misura su una soglia e 99 richiedono uno zero iniziale nel byte letto in memoria. Superati anche i controlli del capitolo, dell’interfaccia e dei 208 bilanci.
- **Browser e limiti** · Provate in Chromium locale le 20 fasi, le otto risposte, la variante 27 e sei sequenze complete di laboratorio per edizione. A 320 pixel verificate le intestazioni di riga e colonna a ogni passo dei tre esempi ASCII. Il controllo riguarda il contenuto e la struttura della pagina. Restano da provare un lettore di schermo reale e le sfide sulla piattaforma esterna.

## Criteri di lavoro

1. Ricostruire il risultato atteso senza usare il simulatore come unica fonte. Verificare condizioni iniziali, numero di bit, arrotondamenti e unità di misura. Provare almeno un caso ordinario e uno limite per esperimento.
2. Leggere tutte le fasi, i testi generati, gli aiuti, le opzioni, le spiegazioni delle risposte e i rimandi. Confrontare con il glossario e la sezione pertinente della dispensa. Precisare se una proprietà vale solo nel modello o con determinate ipotesi.
3. Rileggere la lezione di seguito. Cercare ripetizioni, simmetrie forzate, passivi che nascondono il soggetto, premesse implicite e connettivi privi di giustificazione. Conservare la terminologia tecnica, il registro accademico e i nomi dei comandi. Motivare gli interventi sul significato o sulla leggibilità della frase.
4. Mettere alla prova sia la previsione sia gli esercizi. Verificare che ogni suggerimento indichi un’operazione utile e che una risposta errata non venga presa come prova certa del ragionamento seguito. Controllare le concordanze al variare dei dati.
5. Confrontare le due edizioni. Preservare preferenze di lettura, ordine del focus, etichette, contenuti equivalenti nelle scene grafiche e testuali e le descrizioni specifiche dell’edizione ad alta leggibilità. Evitare di sincronizzare interi file se contengono adattamenti diversi.
6. Registrare per ogni iterazione le unità lette, le modifiche, almeno un riscontro riproducibile, le verifiche effettuate e i punti ancora da decidere. Distinguere le correzioni concettuali da quelle di chiarezza e di forma. Prima di procedere controllare le modifiche su entrambe le edizioni. Una scansione automatica da sola non conclude una lettura editoriale.

## Ordine di revisione

I collegamenti aprono la prima unità del gruppo e la relativa prova, se presente. Le colonne numeriche contano le unità, gli esercizi di bilancio e le voci di glossario introdotte nel gruppo. Il controllo suggerito si aggiunge alla lettura completa.

| N. | Gruppo | Unità | Esercizi | Voci | Controllo specifico |
|---:|---|---:|---:|---:|---|
| 01 | [0 · Introduzione](sl/unita/0.1.js) | 4 | 8 | 15 | Seguire una somma con zero, una coppia di esecuzioni con lo stesso esito e il passaggio da 99 a 100. Verificare anche la fase in cui diventano disponibili i comandi. |
| 02 | [1.1 · Il calcolatore e la vita di un programma](sl/unita/1.1.1.js) · [prova](sl/prove/1.1.js) | 6 | 13 | 26 | Ricostruire il percorso dal sorgente all’esecuzione. Identificare quando si parla del programma e quando della sua esecuzione. In puts contare anche il fine riga. |
| 03 | [1.2 · Rappresentazione binaria ed esadecimale](sl/unita/1.2.1.js) · [prova](sl/prove/1.2.js) | 4 | 8 | 13 | Seguire la stessa sequenza di bit in binario e in esadecimale. Verificare se gli zeri iniziali esprimono una larghezza fissata dalla consegna. |
| 04 | [1.3 · Codificare testo, immagini e suoni](sl/unita/1.3.1.js) · [prova](sl/prove/1.3.js) | 5 | 10 | 15 | Separare caratteri e byte in UTF-8. Controllare numerazione delle righe, ordine delle coordinate e canali per pixel. Per il suono esplicitare durata e numero di canali. |
| 05 | [1.4 · Interi con segno e complemento a due](sl/unita/1.4.1.js) · [prova](sl/prove/1.4.js) | 4 | 8 | 11 | Interpretare gli stessi bit con e senza segno. Provare il minimo rappresentabile e distinguere il risultato matematico da quello che entra nel campo. |
| 06 | [1.5 · Circuiti booleani e calcolo a livello di bit](sl/unita/1.5.1.js) · [prova](sl/prove/1.5.js) | 6 | 12 | 17 | Confrontare ciascuna porta con la sua tabella di verità. Distinguere il valore logico di una condizione dal risultato bit per bit su una parola. |
| 07 | [1.6 · Numeri frazionari e virgola mobile IEEE 754](sl/unita/1.6.1.js) · [prova](sl/prove/1.6.js) | 4 | 8 | 11 | Seguire un valore esatto e uno arrotondato. Indicare il formato, la precisione e il punto in cui avviene l’arrotondamento. Verificare la distinzione tra zero e numeri subnormali. |
| 08 | [1.7 · Casi integrati: dai byte al comportamento](sl/unita/1.7.1.js) · [prova](sl/prove/1.7.js) | 7 | 14 | 9 | Scegliere un record e seguirlo dai byte alla decisione. Controllare che il percorso base resti comprensibile anche saltando questo capitolo facoltativo. |
| 09 | [2.1 · Stato della macchina, registri e memoria](sl/unita/2.1.1.js) · [prova](sl/prove/2.1.js) | 4 | 8 | 17 | Seguire un registro tra due letture e una scrittura. Verificare dopo un’addizione e una MOV quali flag conservano il valore precedente. |
| 10 | [2.2 · Aritmetica intera e flag di condizione](sl/unita/2.2.1.js) · [prova](sl/prove/2.2.js) | 7 | 14 | 18 | Ripetere lo stesso calcolo a due larghezze. Separare CF e OF, controllare quoziente e resto anche quando il quoziente vale uno. |
| 11 | [2.3 · Indirizzi, array e disposizione dei dati](sl/unita/2.3.1.js) · [prova](sl/prove/2.3.js) | 6 | 12 | 19 | Calcolare indirizzo e valore letto per il primo e l’ultimo elemento. Nelle strutture verificare ampiezza, allineamento e byte di riempimento. |
| 12 | [2.4 · Operazioni bit a bit, scorrimenti e maschere](sl/unita/2.4.1.js) · [prova](sl/prove/2.4.js) | 5 | 10 | 8 | Segnare quali bit la maschera lascia invariati e quali modifica. Provare un valore con il bit più significativo a uno prima dello scorrimento. |
| 13 | [2.5 · Chiamate di sistema Linux e confine tra utente e kernel](sl/unita/2.5.1.js) · [prova](sl/prove/2.5.js) | 6 | 12 | 20 | Distinguere funzione di libreria, chiamata di sistema e convenzione usata nell’esempio Linux. Confrontare risultato e segnalazione di errore con il capitolo 4.2. |
| 14 | [2.6 · Procedure, flusso di controllo e analisi del codice macchina](sl/unita/2.6.1.js) · [prova](sl/prove/2.6.js) | 6 | 12 | 18 | Seguire una chiamata e il ritorno. Controllare indirizzo successivo, contenuto della pila e caso in cui un salto cambia la sequenza di esecuzione. |
| 15 | [2.7 · Frame della pila, sicurezza della memoria e riuso del flusso di controllo](sl/unita/2.7.1.js) · [prova](sl/prove/2.7.js) | 7 | 14 | 15 | Rileggere lo schema del frame dal punto di vista del chiamante. Separare le ipotesi del disegno dalle garanzie dell’architettura e dalle protezioni del sistema. |
| 16 | [3.1 · Logica combinatoria: dalle tabelle di verità all’ALU](sl/unita/3.1.1.js) · [prova](sl/prove/3.1.js) | 6 | 12 | 17 | Per una riga della tabella di verità ricostruire tutte le uscite. Controllare il significato dei selettori e l’ampiezza dei segnali nella figura. |
| 17 | [3.2 · Logica sequenziale: stato, registri e memoria](sl/unita/3.2.1.js) · [prova](sl/prove/3.2.js) | 5 | 10 | 15 | Individuare il fronte di clock e distinguere ingressi, stato corrente e stato successivo. Verificare quando la descrizione riguarda un latch o un flip-flop. |
| 18 | [3.3 · Il repertorio Y86-64 e le fasi di esecuzione](sl/unita/3.3.1.js) · [prova](sl/prove/3.3.js) | 6 | 12 | 22 | Seguire una sola istruzione Y86-64 in tutte le fasi. Evidenziare le differenze rispetto ai nomi e alle convenzioni x86-64 del modulo II. |
| 19 | [3.4 · Il processore sequenziale](sl/unita/3.4.1.js) · [prova](sl/prove/3.4.js) | 5 | 10 | 7 | Separare periodo, cicli per istruzione e tempo totale. Verificare il confronto tra le due CPU con lo stesso programma e periodi diversi. |
| 20 | [3.5 · Pipeline: sovrapposizione, throughput e conflitti](sl/unita/3.5.1.js) · [prova](sl/prove/3.5.js) | 4 | 9 | 10 | Provare un flusso di una, tre e molte istruzioni. Contare gli stadi vuoti e le uscite. Indicare quando vale il regime ideale e quale dipendenza lo interrompe. |
| 21 | [3.6 · Il processore in pipeline a cinque stadi](sl/unita/3.6.1.js) · [prova](sl/prove/3.6.js) | 5 | 13 | 6 | Scegliere due istruzioni dipendenti. Accostare il diagramma al calcolo del PC e contare una sola volta ogni ciclo, inclusi stalli e bolle. |
| 22 | [4.1 · Flusso di controllo eccezionale e ingresso protetto](sl/unita/4.1.1.js) · [prova](sl/prove/4.1.js) | 7 | 21 | 26 | Confrontare fault e altre eccezioni. Per la seconda e l’ultima istruzione, indicare l’indirizzo salvato e gli effetti già definitivi. |
| 23 | [4.2 · Chiamate di sistema e ingresso controllato nel kernel](sl/unita/4.2.1.js) · [prova](sl/prove/4.2.js) | 5 | 15 | 12 | Seguire l’ingresso e il ritorno dal kernel. Confrontare i termini con 2.5 e verificare che un cambio di privilegio sia distinto da un cambio di processo. |
| 24 | [4.3 · Controller dei dispositivi, polling e interrupt](sl/unita/4.3.1.js) · [prova](sl/prove/4.3.js) | 4 | 12 | 10 | Separare istante di disponibilità e istante di lettura. Provare un ritardo di un ciclo, un gruppo completo con residuo e un multiplo esatto. |
| 25 | [4.4 · Bus, transazioni e interconnessioni](sl/unita/4.4.1.js) · [prova](sl/prove/4.4.js) | 5 | 15 | 17 | Etichettare ogni termine della somma con la fase del protocollo. Distinguere byte, parole, cicli e tempo. Confrontare transazione singola e raffica. |
| 26 | [4.5 · Memoria magnetica e analisi dei tempi di accesso](sl/unita/4.5.1.js) · [prova](sl/prove/4.5.js) | 3 | 9 | 13 | Ripercorrere le letture da 40 verso 80, 15 e 55. Confrontare FCFS e SSTF con cache vuota e poi con il blocco 80 già disponibile. Separare cilindri percorsi e tempo. |
| 27 | [4.6 · RAID e memoria a stato solido](sl/unita/4.6.1.js) · [prova](sl/prove/4.6.js) | 4 | 13 | 18 | Separare le ipotesi sui guasti RAID dalle regole della memoria flash. Dopo due aggiornamenti elencare la pagina corrente e le due versioni superate. |
| 28 | [4.7 · Classi di dispositivi e accesso diretto alla memoria](sl/unita/4.7.1.js) · [prova](sl/prove/4.7.js) | 5 | 15 | 9 | Identificare chi avvia, esegue e conclude il trasferimento. Verificare quali dati passano per la CPU e quali sono trasferiti direttamente in memoria. |
| 29 | [5.1 · Processi, stati e cambi di contesto](sl/unita/5.1.1.js) · [prova](sl/prove/5.1.js) | 4 | 12 | 12 | Per ogni arco fra stati indicare l’evento che lo provoca. Confrontare processo in attesa, pronto e in esecuzione con il diagramma temporale. |
| 30 | [5.2 · Creazione dei processi, sostituzione del programma e terminazione](sl/unita/5.2.1.js) · [prova](sl/prove/5.2.js) | 5 | 15 | 8 | Seguire separatamente padre e figlio. Distinguere creazione, sostituzione del programma e terminazione. Controllare il ramo in cui la sostituzione riesce. |
| 31 | [5.3 · Scheduling della CPU e condivisione del tempo](sl/unita/5.3.1.js) · [prova](sl/prove/5.3.js) | 5 | 15 | 15 | Confrontare FCFS e SJF con arrivi simultanei, coda iniziale dichiarata e burst di 8, 3 e 1 ms. Separare tempo di calcolo e attesa media. Dichiarare gli arrotondamenti. |
| 32 | [5.4 · Thread, concorrenza ed esecuzione parallela](sl/unita/5.4.1.js) · [prova](sl/prove/5.4.js) | 5 | 15 | 11 | Seguire due thread prima su una CPU e poi su più CPU. Verificare che un ordine possibile della traccia non venga presentato come l’unico ordine ammesso. |
| 33 | [5.5 · Stato condiviso, sezioni critiche e semafori](sl/unita/5.5.1.js) · [prova](sl/prove/5.5.js) | 7 | 21 | 17 | Controllare la sequenza di lettura, modifica e scrittura. Individuare il dato condiviso e il tratto effettivamente protetto. Confrontare l’uso di «atomico» con 6.6. |
| 34 | [5.6 · Semafori contatori e problemi classici di sincronizzazione](sl/unita/5.6.1.js) · [prova](sl/prove/5.6.js) | 5 | 15 | 13 | Fissare i valori iniziali dei contatori. A ogni operazione identificare la risorsa rappresentata e chi può riprendere l’esecuzione. Controllare il caso zero. |
| 35 | [5.7 · Deadlock, starvation e livelock](sl/unita/5.7.1.js) · [prova](sl/prove/5.7.js) | 5 | 15 | 14 | Per ciascuna traccia indicare chi avanza, chi aspetta e quali risorse trattiene. Distinguere assenza di una sequenza sicura e blocco già avvenuto. |
| 36 | [6.1 · Gerarchie di memoria e località](sl/unita/6.1.1.js) · [prova](sl/prove/6.1.js) | 3 | 9 | 9 | Ricostruire la sequenza degli accessi a cache inizialmente vuota. Separare località spaziale e temporale e precisare quale livello fornisce il dato. |
| 37 | [6.2 · Memoria virtuale e paginazione su richiesta](sl/unita/6.2.1.js) · [prova](sl/prove/6.2.js) | 4 | 12 | 14 | Seguire un indirizzo prima e dopo un page fault. Verificare numero di pagina, spiazzamento, presenza e permessi come condizioni distinte. |
| 38 | [6.3 · Traduzione degli indirizzi in codice](sl/unita/6.3.1.js) · [prova](sl/prove/6.3.js) | 4 | 12 | 8 | Confrontare formula e istruzioni di traduzione. Provare la prima voce, l’ultima valida e una voce assente. Controllare i valori riservati agli errori. |
| 39 | [6.4 · TLB e tabelle delle pagine multilivello](sl/unita/6.4.1.js) · [prova](sl/prove/6.4.js) | 4 | 12 | 7 | Contare gli accessi distinguendo ricerca nel TLB, lettura delle tabelle e accesso al dato. Esplicitare le condizioni iniziali e il significato di un mancato riscontro. |
| 40 | [6.5 · File, nomi e allocazione](sl/unita/6.5.1.js) · [prova](sl/prove/6.5.js) | 4 | 12 | 12 | Seguire un nome dalla directory all’oggetto e ai blocchi. Distinguere la rimozione di un nome dalla liberazione dello spazio. |
| 41 | [6.6 · Consistenza e recupero dopo un arresto](sl/unita/6.6.1.js) · [prova](sl/prove/6.6.js) | 4 | 12 | 12 | Fotografare lo stato prima del commit, dopo la sola copia di A e a recupero concluso. Esplicitare l’ipotesi di atomicità e verificare una seconda applicazione del redo. |
| 42 | [6.7 · Protezione, cifratura e audit](sl/unita/6.7.1.js) · [prova](sl/prove/6.7.js) | 4 | 12 | 12 | Su un evento del registro distinguere identità, autorizzazione, richiesta ed esito. Limitare le conclusioni ai fatti effettivamente registrati. |
| | **Totale** | **208** | **518** | **578** | |

## Controlli finali

**43 · Coerenza tra i moduli.** Rileggere definizioni, sintesi, prerequisiti e 35 rinvii da 31 unità di base agli approfondimenti. Percorrere il corso senza le unità facoltative. Controllare i cambi di significato di registro, blocco, pagina, stato, indirizzo e operazione atomica.

**44 · Interfaccia e accessibilità.** Seguire le 16 schede introduttive, verificare guida e navigazione, comandi da tastiera, messaggi di stato, collegamenti fra le due edizioni, temi e scene testuali. Provare schermi stretti e ampi. Documentare eventuali controlli che richiedono tecnologie assistive reali.

**45 · Collaudo e resoconto.** Eseguire i controlli in entrambe le edizioni, verificare le 999 varianti di ciascuna delle 41 prove, confrontare le risposte attese, riesaminare i casi limite e le divergenze ancora presenti. Documentare la copertura effettiva, i limiti e le decisioni aperte.

## Comandi di verifica

Dalla radice di ciascuna copia del progetto con Node.js, senza dipendenze esterne.

```bash
node sl/strumenti/controlli_transizioni.js
node sl/strumenti/controlli_interfaccia.js
node sl/strumenti/controlli.js --tutto
```

Per le prove nel browser controllare almeno il bilancio di 0.4 dopo un cambio del numero di comandi, la modalità guidata in 4.5.3 con SSTF, in 5.1.2 alla scadenza del turno e in 6.7.2 con il solo permesso x sulla directory. Nelle prove verificare anche la segnalazione delle domande di approfondimento, comprese le prove interamente facoltative.
