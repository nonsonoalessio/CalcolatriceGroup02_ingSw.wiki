
**Nota:** _non disponendo di tool automatici per il test della UI, si adotta una strategia di ispezione manuale della stessa, con dimostrazione in sede di presentazione del progetto._

# Casi di test per le classi in `Arithmetics`

## `ComplexNumber`

✅ _Passed tests:_ **8**/8.

- `testGetRealPartPositive`: si testa la getter per la parte reale nel caso in cui questa sia positiva;
- `testGetImaginaryPartPositive`: si testa la getter per la parte immaginaria nel caso in cui questa sia positiva;
- `testGetRealPartNegative`: si testa la getter per la parte reale nel caso in cui questa sia negativa;
- `testGetImaginaryPartNegative`: si testa la getter per la parte immaginaria nel caso in cui questa sia negativa;
- `testToCartesian`: si testa la funzione di conversione di un numero complesso dalla forma trigonomentrica alla forma cartesiana;
- `testToTrigonometric`: si testa la funzione di conversione di un numero complesso dalla forma algebrica alla forma trigonometrica;
- `testFromString`: si testa il metodo per ricavare un numero complesso a partire da `String` in input dall'interfaccia grafica;
- `testToString`: si testa il metodo per convertire in `String` stampabile un numero complesso.

## `SumFunction`

✅ _Passed tests:_ **3**/3.

- `sumReal`: testa la somma tra due numeri reali (parte complessa nulla);
- `sumImaginary`: testa la somma tra due numeri puramente immaginari (parte reale nulla);
- `sumComplex`: testa la somma tra due numeri complessi (con parte reale non nulla, parte immaginaria non nulla).

## `SubtractionFunction`

✅ _Passed tests:_ **3**/3.

- `subReal`: testa la differenza tra due numeri reali (parte complessa nulla);
- `subImaginary`: testa la differenza tra due numeri puramente immaginari (parte reale nulla);
- `subComplex`: testa la differenza tra due numeri complessi (con parte reale non nulla, parte immaginaria non nulla).

## `MultiplyFunction`

✅ _Passed tests:_ **24**/24.

I test studiati mirano a testare i casi in cui: 
- vi siano due numeri reali, con tutte le possibilità di segno (entrambi positivi, entrambi negativi, uno positivo e uno negativo);
- vi siano due numeri puramente immaginari, con tutte le possibilità di segno;
- vi siano due numeri complessi (parte reale non nulla, negativa non nulla), con tutte le possiblità di segno;
- almeno uno dei due operandi è zero.

Si ravvisa la necessità di provare tutte le combinazioni di segno in quanto il risultato della moltiplicazione varia in base ai segni degli operandi; non si ravvisa la necessità di scambiare i due operandi, ricordando che la moltiplicazione gode di proprietà commutativa.

## `DivisionFunction`

✅ _Passed tests:_ **45**/45.

I test studiati mirano a testare i casi in cui: 
- vi siano due numeri reali, con tutte le possibilità di segno (entrambi positivi, entrambi negativi, uno positivo e uno negativo);
- vi siano due numeri puramente immaginari, con tutte le possibilità di segno;
- vi siano due numeri complessi (parte reale non nulla, negativa non nulla), con tutte le possiblità di segno;
- almeno uno dei due operandi è zero.

Si ravvisa la necessità di provare tutte le combinazioni di segno in quanto il risultato della divisione varia in base ai segni degli operandi; si ravvisa la necessità di scambiare l'ordine dei due operandi, ricordando che la divisione non gode di proprietà commutativa.

## `InvertMarkFunction`

✅ _Passed tests:_ **7**/7.

Si testa l'inversione dei segni, contemplando tutte le possibili combinazioni di segno, di numeri complessi, reali puri e immaginari puri. Si testa anche il caso dello zero.

## `SquareRootFunction`

✅ _Passed tests:_ **5**/5.

Si testa l'operazione di radice quadrata, contemplando tutte le possiili combinazioni di segno; è considerato il caso per la radice di zero.

# Casi di test per le classi in `Stack`

## `OperationsStack`

✅ _Passed tests:_ **10**/10.

Si testano tutte le operazioni che è possibile effettuare sullo stack. Il test viene effettuato ottenendo la collezione "pura", utilizzata per realizzare lo stack, per ricavare il valore "expected" del test case.

# Casi di test per le classi in `Variables`

## `VariableTable`

✅ _Passed tests:_ **6**/6.

Si testano tutte le operazioni che è possibile effettuare sulle variabili. Il test viene effettuato considerando l'array (reso `public`), utilizzato per rappresentare le variabili.