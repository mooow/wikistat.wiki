## Entropia
Il file [base_7776_i5+](https://github.com/mooow/wikistat/blob/master/output/base_7776_i5%2B.txt.bz2) contiene 7776 parole. L'entropia di una parola estratta casualmente da questa lista è dunque `log2(7776) ≅ 13 bit`. Scegliendo dunque 5 parole, casualmente, ammettendo anche ripetizioni, si giunge dunque ad un'entropia pari a `5 * log2(7776) ≅ 64 bit`.

Queste considerazioni valgono solo nelle ipotesi che:
1) l'estrazione delle parole venga fatta secondo un processo **veramente casuale**, come il lancio di dadi
2) non si scartino le parole che "non ci piacciono"

## Lancio di dadi
Il numero 7776 è stato scelto perché rappresentabile col lancio di 5 dadi comuni. Infatti `6^5 = 7776`.
Lanciando un comune dado da 6 facce per cinque volte, si ottiene un numero in base 6 che rappresenta univocamente una parola nella lista. Ripetendo il processo più volte si può generare una password con l'entropia desiderata.

### Dado a 20 facce
La [lista da 8000 parole](https://github.com/mooow/wikistat/blob/master/output/base_8000_i5%2B.txt.bz2) è stata pensata per l'utilizzo con dadi a 20 facce. Analogamente al caso del dado a 6 facce, infatti, si può notare che  `20^3 = 8000` per cui sono necessari solo 3 lanci per generare una parola. È possibile dunque ottenere una password con 64 bit di entropia con soli 15 lanci (`3 lanci * 5 parole` dato che `5 * log2(8000) ≅ 65`) invece che i 25 lanci necessari nel caso del dado a 6 facce (`5 lanci * 5 parole` per avere `5 * log2(7776) ≅ 64` bit di entropia)