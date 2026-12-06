
# La lista dei TODO per la migrazione

* Riupensare l'organizzazione tematica e in particolare gli indici sulle pagine che rimandano a semplici post (per es. Eventi, Pubblicazioni): mentre un indice ha poca ragione di essere presente, una intro ragionata che rimanda ad alcuni eventi potrebbe avere una ragione di essere, se aggiunge valore.
* Occorre validare le conversioni automatiche via pandoc, sono ancora visibili artefatti legati ai layout originali dei vecchi contenuti.
* Andrebbero visitati i markdown di archivio storico e del restante sito in relazione ai vecchi contenuti in modo da avere layout più puliti. Lista dettagliata delle pagine coinvolte, pagina già sistemata come modello, e un avviso importante su un tentativo di farlo in blocco via script che è andato storto: vedi `NOTA-PULIZIA-ARTEFATTI-PANDOC.md`.
  * Tra questi artefatti: ~15 pagine (concentrate in `content/pubblicazioni/` e
    `content/eventi/`) hanno ancora `style="color: #000000"` (e poche varianti
    `Maroon`/`#660033`/`#0070BA`) inline, sopravvissuti da HTML Dreamweaver via
    pandoc. Dal supporto tema chiaro/scuro (branch `darkmode`), `static/css/
    style.css` neutralizza questi colori con una regola `!important` scoped a
    `.prose` in dark mode (altrimenti sarebbe testo nero illeggibile su sfondo
    scuro) — la regola nasconde il sintomo ma non tocca il markup: non
    scambiare "leggibile in dark mode" per "pulito", l'HTML grezzo va ancora
    ripulito qui come nel resto della lista.
* Diverse sezioni di archivio-storico non sono sviluppate, vedi piano separato di dettaglio.
* Articoli su periodici locali aggiunti a mano (vedi README, «Articoli su periodici locali»): sciogliere i punti aperti segnalati con `<!-- TODO migrazione -->` nelle pagine `la-porta-rossa-2002-*`, `la-zattera-1996-*`, `susasuso-*`, `fax-2011-*`, `fax-2021-*` in `content/pubblicazioni/`:
  * data della prima uscita alla Grave di San Biagio: 16 novembre 1971 (testo, statuto, bollettini) o 21 novembre 1971 (didascalia Fax 2021)?
  * numero delle spedizioni in Albania 1993–1996: «ben cinque» (Fax 2011) o Kulmakut '96 come «quarta tappa» (La Zattera 1996)?
  * Fax 2021, p. 8, colonna 4: circa 15 righe coperte da un riflesso (elenco di amici scomparsi, descrizione del libro) da recuperare su una copia migliore del giornale;
  * Fax 2011-19: ricontrollare le parole parzialmente coperte (Parco Letterario «Formiche di Puglia» intitolato a Tommaso Fiore; «a L'Avventura dell'uomo»);
  * Grotta dei Coralli: sciogliere le iniziali «G.A.» e verificare «lato destro/sinistro» contro «orientale/occidentale» del bollettino 2003;
  * La Zattera, Speciale Natale 2001, p. 19 («Gruppo Puglia Grotte: un percorso lungo trent'anni», firma «Giuseppe Sav…»): articolo non ancora integrato, in attesa di una scansione completa (quella ricevuta era tagliata a destra); a integrazione fatta, la data di fondazione ivi indicata è il 16 novembre 1971;
  * Susasuso n. 6 (maggio 1994): l'articolo sulla Neviera di San Nicola di Genna si interrompe a metà frase alla p. 8; servono la fine della p. 8 (ed eventuale p. 9) e conferma che la prima pagina sia la 7;
  * Susasuso n. 7 (maggio 1995): sostituire il rilievo di Grotta Pacelli con una scansione a 300 dpi della p. 9 (il PNG fornito è 582×949 px);
  * Susasuso: sono noti solo i numeri 5, 6 e 7 (maggio 1993-1995); non risultano i numeri 1-4 né i successivi, e il luogo di stampa non è indicato nelle testate;
