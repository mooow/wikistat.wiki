## Estrazione del testo

Attraverso lo strumento [wikiextractor](https://github.com/attardi/wikiextractor) ho estratto il testo (scartando dunque formattazione, templates ed altre superfluità) dall'[ultimo dump di Wikipedia](https://dumps.wikimedia.org/itwiki/latest/itwiki-latest-pages-articles.xml.bz2) italiana.

## Analisi della frequenza delle parole
Utilizzando poi il mio script [wikicount](https://github.com/mooow/wikistat/blob/master/src/wikicount) ho ridotto il testo ad una lista di parole ordinata in modo crescente secondo la frequenza assoluta delle singole parole in tutta Wikipedia. Il risultato di questa operazione è il file compresso [sorted_list_i.pickle.bz2](https://github.com/mooow/wikistat/blob/master/data/sorted_list_i.pickle.bz2).

## Generazione del dizionario
Attraverso lo script [wikibase](https://github.com/mooow/wikistat/blob/master/src/wikibase) ho generato una lista di 9000 parole di lunghezza ≥ 4 caratteri, tali che ciascuna parola avesse [distanza di Levenshtein](https://it.wikipedia.org/wiki/Distanza_di_Levenshtein) ≥ 2.
Il risultato di questa operazione è il file pickle compresso [base_9000_i5+.pickle.bz2](https://github.com/mooow/wikistat/blob/master/data/base_9000_i5%2B.pickle.bz2), da cui si sono generati [file di testo compressi di varie dimensioni](https://github.com/mooow/wikistat/tree/master/output).