# Pseudocodice del monitor

Questo è lo pseudocodice del monitor descritto nella sezione 3 del [report](<./report.md>). Gli indici dei filosofi e delle coppie sono circolari (modulo N, con N ≥ 2). La coppia g è la coppia di bacchette tra il filosofo g e il filosofo g+1, quindi il filosofo i usa la coppia i-1 a sinistra e la coppia i a destra. Le funzioni di appoggio in fondo spiegano a parole i calcoli sugli indici.

```text
monitor FilosofiBacchette {

    // ---------- dati condivisi ----------
    bacchette_libere[coppia]      // per ogni coppia: 0, 1 o 2
    stato[filosofo]               // PENSA, AFFAMATO oppure MANGIA
    combinazione[filosofo]        // A (1 a sinistra + 2 a destra) o B (2 a sinistra + 1 a destra)
    sedia[filosofo]               // condition variable: dove aspetta il filosofo

    init:
        tutte le coppie hanno 2 bacchette libere
        tutti i filosofi sono in stato PENSA


    // ---------- operazioni chiamate dai filosofi ----------

    procedure prendi_bacchette(filosofo) {
        stato[filosofo] = AFFAMATO
        prova_a_far_mangiare(filosofo)

        while ( stato[filosofo] non è MANGIA )
            sedia[filosofo].wait()          // esce dal monitor e dorme
    }


    procedure restituisci_bacchette(filosofo) {
        rimetti_le_bacchette_nelle_coppie(filosofo)
        stato[filosofo] = PENSA

        // le bacchette liberate servono solo ai due vicini
        prova_a_far_mangiare( vicino_sinistro(filosofo) )
        prova_a_far_mangiare( vicino_destro(filosofo) )
    }


    // ---------- uso interno al monitor ----------

    procedure prova_a_far_mangiare(filosofo) {
        if ( stato[filosofo] non è AFFAMATO )
            return

        if ( puo_mangiare_con_A(filosofo) and puo_mangiare_con_B(filosofo) ) {
            // ci sono 2 bacchette libere da entrambi i lati: scelta libera
            combinazione[filosofo] = scegli_combinazione_migliore(filosofo)
        }
        else if ( puo_mangiare_con_A(filosofo) ) {
            combinazione[filosofo] = A
        }
        else if ( puo_mangiare_con_B(filosofo) ) {
            combinazione[filosofo] = B
        }
        else {
            return                   // non ci sono abbastanza bacchette, resta in attesa
        }

        togli_le_bacchette_dalle_coppie(filosofo)
        stato[filosofo] = MANGIA
        sedia[filosofo].signal()            // sveglia il filosofo, se dorme
    }


    // se resta una sola bacchetta, la si lascia dal lato di un vicino
    // che potrebbe usarla subito
    procedure scegli_combinazione_migliore(filosofo) {
        if ( vicino_destro_ha_la_sua_altra_coppia_intatta(filosofo) )
            return B                 // resta 1 bacchetta a destra, verso di lui
        else if ( vicino_sinistro_ha_la_sua_altra_coppia_intatta(filosofo) )
            return A                 // resta 1 bacchetta a sinistra, verso di lui
        else
            return B
    }


    // ---------- funzioni di appoggio ----------
    // coppia_sinistra(f) = coppia tra f-1 e f
    // coppia_destra(f)   = coppia tra f e f+1
    // gli indici sono circolari (dopo N-1 si torna a 0)

    puo_mangiare_con_A(f):   1 libera a sinistra e 2 libere a destra
    puo_mangiare_con_B(f):   2 libere a sinistra e 1 libera a destra

    vicino_destro_ha_la_sua_altra_coppia_intatta(f):
        la coppia a destra del vicino destro ha 2 bacchette libere
    vicino_sinistro_ha_la_sua_altra_coppia_intatta(f):
        la coppia a sinistra del vicino sinistro ha 2 bacchette libere

    togli_le_bacchette_dalle_coppie(f):
        se A: -1 nella coppia sinistra, -2 nella coppia destra
        se B: -2 nella coppia sinistra, -1 nella coppia destra
    rimetti_le_bacchette_nelle_coppie(f):
        stesse quantità, con segno opposto
}


// ogni filosofo i ripete all'infinito:
ripeti {
    pensa()
    FilosofiBacchette.prendi_bacchette(i)
    mangia()
    FilosofiBacchette.restituisci_bacchette(i)
}
```

**Note.**

- `sedia[f].wait()` e `sedia[f].signal()` sono le operazioni sulla condition variable di slide 108: la `wait` fa uscire il filosofo dal monitor e lo addormenta, la `signal` sveglia chi dorme sulla sua sedia e non fa niente se non dorme nessuno.
- Il `while` in `prendi_bacchette` serve per la semantica Mesa. Rispetto al `if done = false` di slide 109 è la forma più sicura: dopo la sveglia si ricontrolla lo stato. Se `prova_a_far_mangiare` chiamata da `prendi_bacchette` fa mangiare subito, la sveglia non risveglia nessuno e `stato = MANGIA` evita l'attesa.
- `puo_mangiare_con_A` e `puo_mangiare_con_B` sono entrambe vere solo nel caso (2,2), l'unico in cui si sceglie la combinazione. Con (1,2) e (2,1) la combinazione è obbligata.
- Con N = 2 il vicino sinistro e il vicino destro coincidono: `prova_a_far_mangiare` viene chiamata due volte sullo stesso filosofo, senza effetti dannosi.
