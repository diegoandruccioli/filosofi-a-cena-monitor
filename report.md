# Filosofi a cena con tre bacchette: soluzione con monitor

## 1. Problema e modello

Il problema ha N filosofi seduti in cerchio e numerati da 0 a N-1. Tra due filosofi vicini ci sono due bacchette. La coppia g è la coppia di bacchette che si trova tra il filosofo g e il filosofo g+1 (con indici modulo N). Le bacchette totali sono quindi 2N.

Esempio con N = 6: le coppie sono numerate da 0 a 5, per un totale di 12 bacchette. Il filosofo 2 può usare solo la coppia 1 (a sinistra) e la coppia 2 (a destra). La coppia 0 non la può toccare, nemmeno se è libera. Se nella coppia 1 ne restano 2 libere e nella coppia 2 ne resta una sola, può mangiare con la combinazione B (due a sinistra, una a destra).

Il filosofo i ha a sinistra la coppia i-1 e a destra la coppia i, e può prendere bacchette solo da queste due. Per mangiare gliene servono esattamente tre. Siccome ogni coppia ne contiene solo due, da un lato può prenderne al massimo due. Le combinazioni possibili sono quindi due:

- A: una bacchetta a sinistra e due a destra;
- B: due bacchette a sinistra e una a destra.

Per ogni coppia g il monitor tiene il numero di bacchette libere, `bacchette_libere[g]`, che vale 0, 1 o 2. Il filosofo i può quindi mangiare quando vale una delle due condizioni:

- `bacchette_libere[i-1] ≥ 1` e `bacchette_libere[i] ≥ 2` (combinazione A);
- `bacchette_libere[i-1] ≥ 2` e `bacchette_libere[i] ≥ 1` (combinazione B).

Il modello richiede N ≥ 2: con N = 1 esisterebbe una sola coppia di bacchette e il filosofo non potrebbe mai arrivare a tre.

## 2. Requisiti

Il problema chiede tre proprietà e impone il monitor come costrutto di sincronizzazione.

- **Assenza di deadlock.** Il deadlock è uno stallo in cui alcuni filosofi aspettano per sempre, ognuno una bacchetta tenuta da un altro. Succederebbe, qualunque sia N, se ogni filosofo prendesse prima le due bacchette di sinistra e poi aspettasse la terza a destra. Tutte le coppie si svuoterebbero, nessuno potrebbe completare la presa e nessuno restituirebbe le bacchette già in mano. Nel monitor proposto, invece, un filosofo prende le tre bacchette tutte insieme oppure nessuna, e non ne tiene mai alcune mentre aspetta le altre. Manca così la condizione di *hold and wait* (tenere risorse mentre se ne aspettano altre), e il deadlock non può verificarsi (sezione 4).
- **Massima concorrenza.** Mangiano insieme al massimo 2N/3 filosofi, arrotondato per difetto, perché ognuno usa 3 delle 2N bacchette (sezione 5). Quando un filosofo può mangiare in due modi diversi, il monitor sceglie la combinazione che lascia la bacchetta singola dal lato di un vicino che può usarla subito (sezione 3). La regola è locale: guarda solo i vicini e non le richieste future. Per questo non garantisce di raggiungere sempre il massimo (sezione 5).
- **Efficienza.** Un filosofo in attesa viene risvegliato appena le bacchette che gli servono diventano libere. Quando qualcuno finisce di mangiare libera bacchette solo nelle proprie due coppie, perciò può sbloccare solo i due filosofi vicini. Per questo, subito dopo aver restituito le bacchette, controlla se uno dei due vicini, se è in attesa, può ora mangiare (sezione 3). Il monitor non usa code né priorità che farebbero aspettare chi ha già le risorse disponibili.
- **Monitor.** Il monitor è come una stanza con una sola porta. Dentro ci sono tutti i dati condivisi (le bacchette libere e lo stato dei filosofi) e può entrare un solo filosofo alla volta, quindi nessuno vede i dati a metà di una modifica. Questa esclusione a turno si chiama mutua esclusione, e il monitor la garantisce da solo (di solito con un mutex). Il filosofo che non può mangiare esce dalla stanza e aspetta su una sedia tutta sua. La sedia rappresenta la condition variable, e a farlo ripartire è un vicino che finisce di mangiare e libera le bacchette che gli servono.

## 3. Soluzione

### Ciclo di vita di un filosofo

Ogni filosofo ripete all'infinito quattro passi: pensa, chiede le bacchette, mangia, le restituisce. Chiedere e restituire sono le due procedure del monitor, `prendi_bacchette(i)` e `restituisci_bacchette(i)`. Pensare e mangiare avvengono fuori dal monitor, quindi non bloccano gli altri filosofi.

Lo stato `stato[i]` segue questi passi (Figura 1):

- **PENSA:** il filosofo non usa bacchette e non è in attesa.
- **AFFAMATO:** ha chiamato `prendi_bacchette(i)` e non ne ha ancora ottenute. Se non può mangiare aspetta sulla sua sedia, senza tenere nessuna bacchetta.
- **MANGIA:** ha le 3 bacchette, prese tutte insieme.

Il passaggio da PENSA ad AFFAMATO avviene all'inizio di `prendi_bacchette(i)`. Da AFFAMATO si passa a MANGIA in `prova_a_far_mangiare(i)`, appena le bacchette sono disponibili: subito, se lo sono già, oppure dopo che un vicino ha finito di mangiare. Da MANGIA si torna a PENSA in `restituisci_bacchette(i)`. Il filosofo non passa mai da AFFAMATO a PENSA, e non va mai da PENSA a MANGIA saltando l'attesa.

![Figura 1: stati di un filosofo](img/figura-stati-filosofo.png)

*Figura 1. Stati di un filosofo e procedure del monitor che li fanno cambiare.*

### Stato del monitor

Il monitor contiene:

- `bacchette_libere[g]`, le bacchette libere nella coppia g, inizialmente 2 per ogni g;
- `stato[i]`, che vale PENSA, AFFAMATO o MANGIA, inizialmente PENSA;
- `combinazione[i]`, la combinazione (A o B) che il filosofo i sta usando per mangiare;
- `sedia[i]`, una condition variable per ogni filosofo.

### Idea

Un filosofo prende le tre bacchette tutte insieme dentro il monitor, oppure resta in attesa senza prenderne nessuna. Se le bacchette non bastano si addormenta su `sedia[i]`, e lo risveglia chi libera le bacchette che gli servono.

### Le tre operazioni

- `prendi_bacchette(i)`: imposta `stato[i] = AFFAMATO` e chiama `prova_a_far_mangiare(i)`. Poi, finché `stato[i] ≠ MANGIA`, il filosofo aspetta sulla sua sedia (`wait` su `sedia[i]`). Il filosofo prova prima a mangiare e aspetta solo se non ci riesce, così chi trova le bacchette libere non si addormenta.
- `prova_a_far_mangiare(i)`: se `stato[i] = AFFAMATO` e il filosofo può mangiare (condizioni della sezione 1), sceglie la combinazione, toglie le bacchette dalle due coppie, imposta `stato[i] = MANGIA` e fa `signal` su `sedia[i]`.
- `restituisci_bacchette(i)`: rimette le bacchette nelle due coppie secondo `combinazione[i]`, imposta `stato[i] = PENSA` e chiama `prova_a_far_mangiare(i-1)` e `prova_a_far_mangiare(i+1)`. La procedura restituisce le bacchette prima di controllare i vicini, altrimenti questi vedrebbero ancora lo stato vecchio.

### Scelta della combinazione

Se `bacchette_libere[i-1]` e `bacchette_libere[i]` valgono (1,2) o (2,1) la combinazione è obbligata. Con (2,2) il filosofo può scegliere, e in ogni caso resta libera una sola bacchetta, in una delle due coppie. La regola la lascia dal lato di un vicino che potrebbe usarla subito:

- se `bacchette_libere[i+1] = 2` (cioè `vicino_destro_ha_la_sua_altra_coppia_intatta`: la coppia a destra del vicino i+1 è piena), il monitor sceglie la combinazione B (due a sinistra, una a destra): resta una bacchetta nella coppia i;
- altrimenti, se `bacchette_libere[i-2] = 2` (`vicino_sinistro_ha_la_sua_altra_coppia_intatta`), sceglie la combinazione A (una a sinistra, due a destra): resta una bacchetta nella coppia i-1;
- altrimenti sceglie B.

Il motivo è che un vicino con l'altra coppia ancora intatta, se gli viene fame, trova (1,2) o (2,1) e mangia subito. Così i due filosofi usano insieme tutte e sei le bacchette delle tre coppie.

### Semantica Mesa

Una condition variable ha due operazioni. `wait` fa uscire il filosofo dal monitor e lo addormenta sulla sua sedia. `signal` sveglia chi dorme su quella sedia, e non fa niente se non dorme nessuno.

Resta da decidere chi prosegue dopo un `signal`. Con la semantica Hoare riparte subito il filosofo svegliato, mentre chi ha fatto `signal` si ferma. Con la semantica Mesa, usata in questa soluzione, chi ha fatto `signal` continua fino alla fine della sua procedura, e il filosofo svegliato rientra nel monitor solo dopo. Nel frattempo un altro filosofo potrebbe cambiare lo stato, quindi chi si sveglia ricontrolla la condizione con un `while` e non con un `if`. L'esempio presente nelle slide usa `if done = false` prima di `x.wait()`: va bene per due soli thread e una sola `signal`, ma con più filosofi il `while` è la forma sicura, perché dopo la sveglia lo stato può essere cambiato.

Qui la condizione è `stato[i] ≠ MANGIA`. Le bacchette le prende chi chiama `prova_a_far_mangiare(i)`, prima del `signal`, e non il filosofo che si risveglia. Quindi `stato[i] = MANGIA` vuol dire che le bacchette sono già sue, e nessuno può portargliele via prima che riparta.

Esempio: il filosofo 1 è AFFAMATO e dorme su `sedia[1]`. Il filosofo 0 finisce di mangiare e chiama `restituisci_bacchette(0)`. Dentro, `prova_a_far_mangiare(1)` toglie le bacchette a 1, imposta `stato[1] = MANGIA` e fa `signal` su `sedia[1]`. Il filosofo 0 esce dal monitor. Il filosofo 1 rientra, trova `stato[1] = MANGIA` e va a mangiare senza aspettare ancora.

Se invece `prendi_bacchette(i)` trova subito le bacchette libere, `prova_a_far_mangiare(i)` fa `signal` ma sulla sedia non c'è nessuno, quindi non succede niente. `stato[i]` però è già MANGIA, e il `while` non fa aspettare.

Lo pseudocodice completo del monitor è in [pseudocodice.md](<./pseudocodice.md>).

## 4. Correttezza

Le proprietà seguenti valgono ogni volta che nessuno sta eseguendo una funzione del monitor. Sono i cosiddetti invarianti, cioè cose sempre vere.

### Invarianti

1. `0 ≤ bacchette_libere[g] ≤ 2` per ogni coppia g.
2. Un filosofo in stato MANGIA ha preso esattamente tre bacchette, nella combinazione `combinazione[i]`; gli altri non ne hanno. Per ogni coppia g, `bacchette_libere[g]` è 2 meno le bacchette tenute dai due filosofi vicini.
3. Nessun filosofo AFFAMATO può mangiare. Se un filosofo è AFFAMATO, le bacchette che gli servono non ci sono: sono false entrambe le condizioni della sezione 1. In pratica nessuno aspetta mentre potrebbe già mangiare. Esempio con N = 6: il filosofo 2 è AFFAMATO e le coppie 1 e 2 hanno (1,1) bacchette libere. Non può mangiare, quindi aspetta, e l'invariante vale. Se le coppie avessero (2,2) e lui aspettasse, l'invariante sarebbe violato.

### Perché valgono

Per gli invarianti 1 e 2: `prova_a_far_mangiare(i)` toglie bacchette solo quando la condizione di mangiabilità è vera, quindi nessun contatore scende sotto 0. `restituisci_bacchette(i)` rimette esattamente quelle prese (secondo `combinazione[i]`), quindi nessun contatore supera 2. Le funzioni del monitor si eseguono una alla volta, e nessuno vede `bacchette_libere` e `stato` a metà.

Per l'invariante 3: un filosofo AFFAMATO che non può mangiare potrebbe riuscirci solo se le bacchette libere nelle sue coppie aumentano. Basta quindi controllare i momenti in cui qualcosa cambia.

- Inizio: nessuno è AFFAMATO, quindi l'invariante vale.
- Un filosofo i diventa AFFAMATO: `prendi_bacchette(i)` chiama subito `prova_a_far_mangiare(i)`. Dopo la chiamata, o il filosofo mangia (e non è più AFFAMATO) o non può mangiare, e l'invariante vale.
- Le bacchette libere diminuiscono perché un filosofo comincia a mangiare: un AFFAMATO che non poteva mangiare continua a non poterlo, perché ha meno bacchette di prima.
- Le bacchette libere aumentano: succede solo in `restituisci_bacchette(i)`, nelle coppie i-1 e i, che sono usate soltanto dai filosofi i-1, i e i+1. Il filosofo i è appena passato a PENSA, quindi non è AFFAMATO. Gli unici che possono essere sbloccati sono i-1 e i+1, e `restituisci_bacchette` li controlla entrambi. Per tutti gli altri filosofi le coppie non sono cambiate.

Resta l'ordine dei due controlli. Se `prova_a_far_mangiare(i-1)` fa mangiare il filosofo i-1, toglie bacchette, e per il punto sulle diminuzioni questo non sblocca nessuno. Poi `prova_a_far_mangiare(i+1)` guarda lo stato già aggiornato, quindi decide sui valori veri. Con N piccolo, quando i-1 e i+1 coincidono o condividono una coppia, il ragionamento è lo stesso, perché i due controlli avvengono uno dopo l'altro.

### Assenza di deadlock

Per le condizioni di Coffman un deadlock può esistere solo se sono vere tutte e quattro insieme. In questo problema:

- mutua esclusione: una bacchetta la usa un filosofo alla volta. È vera e non si può cambiare;
- no preemption: nessuno può strappare le bacchette a chi sta mangiando, che le restituisce solo con `restituisci_bacchette`. È vera;
- hold and wait: tenere delle bacchette mentre se ne aspettano altre. È falsa, perché un filosofo ha 0 bacchette (PENSA, oppure AFFAMATO in attesa) o ne ha 3 (MANGIA);
- attesa circolare: una catena in cui ognuno aspetta chi viene dopo e l'ultimo aspetta il primo. È falsa di conseguenza, perché chi mangia non aspetta nessuno e la catena si interrompe subito.

Basta una condizione falsa per escludere il deadlock, e in questa soluzione ne sono false due: hold and wait e attesa circolare.

Coffman riguarda lo stallo per le risorse. Resta da escludere che il sistema si fermi con dei filosofi AFFAMATI e nessuno che mangia (progresso). Se nessuno mangia, nessuno ha bacchette in mano, quindi ogni coppia ne ha 2 libere. Un filosofo AFFAMATO potrebbe allora mangiare, sia con A sia con B, ma questo contraddice l'invariante 3. Quindi, finché c'è un filosofo AFFAMATO, almeno un filosofo sta mangiando, e quando finisce restituisce le bacchette. Il progresso non garantisce che ogni filosofo prima o poi mangi: questo è il tema della starvation (sezione 6). La soluzione assume che ogni pasto finisca dopo un tempo limitato, cioè che nessun filosofo mangi all'infinito. Così chi mangia prima o poi esegue `restituisci_bacchette`.

### Risvegli spuri

Il `while` copre anche i risvegli spuri, cioè i casi in cui un thread riparte senza che nessuno lo abbia segnalato. Il filosofo ricontrolla `stato[j]` e, se non vale MANGIA, torna ad aspettare. Il controllo costa poco e basta a evitare che un filosofo prosegua senza avere le bacchette.

## 5. Concorrenza

### Limite teorico

Ogni filosofo che mangia usa 3 delle 2N bacchette, quindi mangiano insieme al massimo 2N/3 filosofi, arrotondato per difetto: 4 con N = 6, 3 con N = 5, 2 con N = 4. Con N = 5 le bacchette sono 10: tre filosofi ne usano 9 e ne resta una libera, mentre un quarto ne richiederebbe altre 3, che non ci sono. Questo valore si raggiunge per ogni N ≥ 2, come mostra la costruzione qui sotto.

### Come si raggiunge il massimo

Lo schema parte da tre coppie consecutive g, g+1 e g+2. Il filosofo g+1 prende due bacchette dalla coppia g e una dalla coppia g+1 (combinazione B). Il filosofo g+2 prende l'altra bacchetta della coppia g+1 e due dalla coppia g+2 (combinazione A). Due filosofi mangiano, usando tutte e 6 le bacchette delle tre coppie, senza sprechi. Tre filosofi consecutivi invece non possono mangiare insieme: quello in mezzo troverebbe al massimo una bacchetta libera in ciascuna delle sue due coppie, quindi due in tutto, e gliene servono tre.

Per un N qualsiasi si divide il cerchio in blocchi da tre coppie e si applica lo stesso schema a ogni blocco. Se avanzano due coppie consecutive, il filosofo tra le due le usa entrambe con la combinazione A e mangia: un filosofo in più. Se ne avanza una sola, nessun filosofo in più, perché ne servono due vicine. Due esempi:

- **N = 6:** due blocchi, le coppie 0, 1, 2 e le coppie 3, 4, 5. Mangiano i filosofi 1, 2, 4 e 5, cioè 4 filosofi con tutte le 12 bacchette (Figura 2).
- **N = 5:** un blocco, le coppie 0, 1, 2, con i filosofi 1 e 2. Avanzano le coppie 3 e 4, che il filosofo 4 usa con la combinazione A. Mangiano 1, 2 e 4, cioè 3 filosofi con 9 bacchette su 10.

Anche N = 7 e N = 8 danno 4 e 5 filosofi, e in tutti i casi si ottiene 2N/3 arrotondato per difetto. Questa costruzione mostra che esiste una disposizione che raggiunge il massimo. Non dice che il monitor la trovi sempre: è il limite della regola locale descritto più sotto.

![Figura 2: N = 6, mangiano i filosofi 1, 2, 4 e 5](img/figura1-filosofi.jpg)

*Figura 2. Esempio con N = 6. Mangiano i filosofi 1, 2, 4 e 5; i filosofi 0 e 3 sono in attesa. Ogni bacchetta ha il colore del filosofo che la tiene, e tutte le 12 bacchette sono in uso.*

### Limite della regola locale

La regola della sezione 3 sceglie la combinazione guardando solo il vicino, e non sa quali richieste arriveranno dopo. Per questo non garantisce di arrivare al massimo. Esempio con N = 6, in cui i filosofi chiedono nell'ordine 0, 2, 3, 1, 4, 5:

1. Il filosofo 0 trova (2,2) e `bacchette_libere[1] = 2`, quindi sceglie B: prende due bacchette dalla coppia 5 e una dalla coppia 0.
2. Il filosofo 2 trova (2,2) e `bacchette_libere[3] = 2`, quindi sceglie B: prende due bacchette dalla coppia 1 e una dalla coppia 2.
3. Il filosofo 3 trova (1,2) e mangia con A: una dalla coppia 2 e due dalla coppia 3.
4. I filosofi 1, 4 e 5 restano AFFAMATI. Il filosofo 1 trova (1,0), il filosofo 4 trova (0,2), il filosofo 5 trova (2,0).

Mangiano quindi 3 filosofi invece di 4. Con l'ordine 0, 3, 1, 4 se ne ottengono 4. La bacchetta singola rimasta nella coppia 0 e le due libere nella coppia 4 non servono a nessuno finché qualcuno non finisce di mangiare. Quando succede, `restituisci_bacchette` richiama `prova_a_far_mangiare` sui vicini e lo stato si aggiorna.

Il controesempio parte da un ordine preciso, ma il caso non è raro. Con una verifica di tutti gli stati raggiungibili, per N da 2 a 9 e con ogni ordine possibile di richieste e di fine pasto, il massimo di filosofi che mangiano insieme è sempre 2N/3 arrotondato per difetto. Se però guardo gli stati in cui nessuno sta pensando (tutti AFFAMATI o a mangiare), il minimo di filosofi che mangiano può restare più basso: 3 su 4 con N = 6, 4 su 6 con N = 9. Per questo 2N/3 è il massimo raggiungibile, non garantito.

Per garantire il massimo servirebbe un criterio che guardi più lontano, ad esempio che sappia le richieste in arrivo o confronti le assegnazioni possibili tra tutti gli AFFAMATI. Il monitor non lo fa, per restare semplice.

## 6. Limiti

### Starvation

Il monitor non impedisce che un filosofo resti AFFAMATO a lungo. Non è un deadlock: nel deadlock si ferma tutto il gruppo, qui il sistema continua a lavorare e gli altri mangiano, ma un filosofo in particolare non ottiene mai le sue bacchette. Esempio con N = 5 e filosofo 2: il filosofo 1 mangia con A (due bacchette dalla coppia 1) e il filosofo 3 con B (due dalla coppia 2). Se i loro pasti si sovrappongono, quando uno finisce l'altro tiene ancora due bacchette di una delle due coppie del filosofo 2, che trova sempre `bacchette_libere[1]` o `bacchette_libere[2]` pari a 0 e non può mangiare.

Lo stesso accade per qualsiasi N, ogni volta che i due vicini di un filosofo mangiano a turni sovrapposti, uno con A e l'altro con B.

La decisione di non aggiungere un meccanismo contro la starvation ha due motivi:

- una priorità per chi aspetta da più tempo costringerebbe a far aspettare un filosofo che ha già le bacchette libere, contro il requisito di efficienza;
- servirebbe stato aggiuntivo nel monitor, a scapito della semplicità.

Nella pratica, con tempi di pensiero e di pasto finiti e variabili, la situazione è improbabile, ma non è esclusa.

### Ipotesi

La soluzione assume che:

- N ≥ 2;
- ogni pasto finisca in tempo finito;
- ogni filosofo chiami `restituisci_bacchette(i)` solo dopo un `prendi_bacchette(i)` concluso, e sempre prima di richiedere di nuovo;
- nessun filosofo si blocchi o termini mentre mangia, perché le sue bacchette non verrebbero più restituite.

## 7. Fonti

### Slide del corso

Lezione 4, "Processi, thread e sincronizzazione":

- slide 108–110: condition variable, operazioni `wait` e `signal`, uso insieme al mutex in POSIX;
- slide 109: esempio con la variabile `done` (sezione 3);
- slide 112: condizioni di Coffman per il deadlock (sezione 4).

### Fonti esterne

Consultate a novembre 2026.

- [Dining-Philosophers Solution Using Monitors](https://www.geeksforgeeks.org/dining-philosophers-solution-using-monitors/), GeeksforGeeks: schema con stati THINKING, HUNGRY, EATING, una condition variable per filosofo e `test` sui vicini in `putdown`. Lo schema viene adattato alle tre bacchette.
- [Dining Philosophers, version 5](https://pages.mtu.edu/~shene/NSF-3/e-Book/MONITOR/Philosopher-5/MON-example-Philos-5.html), ThreadMentor, Michigan Technological University: lo stesso schema realizzato come monitor Hoare con `self[]`.
- [Lecture 6: High-level synchronization](https://www.cs.rochester.edu/u/kshen/csc256-spring2007/lectures/lecture06-highsync.pdf), University of Rochester, slide 14–15: semantica Hoare e Mesa (Brinch Hansen).
- [Dining philosophers problem](https://en.wikipedia.org/wiki/Dining_philosophers_problem), Wikipedia: il problema originale (una forchetta tra due vicini, ne servono due per mangiare) e la soluzione di Dijkstra con uno stato e un semaforo per filosofo, che non fa mai tenere risorse in attesa.

### Contributo personale

Le fonti esterne trattano il problema originale, in cui ogni filosofo ne prende due, una per lato. Il modello a coppie di bacchette, le combinazioni A e B, la regola di scelta nel caso (2,2), la costruzione del massimo e gli esempi sono elaborazione propria.

La figura 2 è stata generata con uno strumento di generazione di immagini, a partire da una descrizione dello schema.
