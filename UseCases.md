%%
Template: 
# UC-xxx - Title
## Descrizione
## Precondizione

## Sequenza degli eventi
## Postcondizione
## Eccezione
%%


# UC-000a - Interaction with GUI

## Descrizione

Questo use case prescrive che venga avviata l'interfaccia grafica dell'applicativo, conforme al design illustrato nell'allegato "Mockup_GUI".

## Precondizione

L'applicativo deve essere chiuso.

## Sequenza degli eventi

1. L'utente avvii il programma.

## Postcondizione

Viene mostrata l'interfaccia grafica del programma, conforme al design illustrato nell'allegato "Mockup_GUI".

L'utente può ora iniziare a dare input al programma.

## Eccezioni

Per questo use case non sono previste eccezioni.

***

# UC-000b - Interaction with CLI

## Descrizione

Questo use case prescrive che venga avviata l'interfaccia da riga di comando dell'applicativo, conforme al design illustrato nell'allegato "Mockup_CLI".

## Precondizione

L'applicativo deve essere chiuso.

## Sequenza degli eventi

1. L'utente avvii il programma, da riga di comando, inserendo il flag `cli`.

## Postcondizione

Viene mostrata l'interfaccia da riga di comando del programma, conforme al design illustrato nell'allegato "Mockup_CLI".

L'utente può ora iniziare a dare input al programma.

## Eccezioni

Non sono previste eccezioni.

***

# UC-001 - Input a number

## Descrizione

Lo use case descrive come deve comportarsi il sistema quando si deve prendere in input un numero.

## Precondizione

L'app deve essere avviata e in esecuzione.

## Sequenza degli eventi

### Per interfaccia grafica

1. Se l'utente vuole inserire un numero complesso, prema il tasto `complex`;
2. Si inserisca la parte reale;
3. Se il numero è complesso, si inserisca la parte immaginaria fatta precedere dal segno
	-  `+`, se la parte immaginaria è positiva;
	-  `-`, se la parte immaginaria è negativa.
4. Si inserisca il simbolo dell'unità immaginaria, premendo il simbolo `j`.

### Per interfaccia da riga di comando

1. L'utente inserisca il numero complesso, in notazione cartesiana.
	1. Se l'utente immette unicamente la parte reale, la parte immaginaria deve essere `0`.
	2. Se l'utente immette unicamente la parte immaginaria, la parte reale deve essere `0`.
*Alternativamente*
1. L'utente inserisca il nome dell'operazione da effettuare
	- `sum`, per richiedere la somma;
	- `sub`, per richiedere la sottrazione;
	- `mol`, per richiedere la moltiplicazione;
	- `div`, per richiedere la divisione;
	- `sqrt`, per richiedere la radice quadrata;
	- `inv`, per richiedere l'inversione del segno;
	- `dup`, per richiedere la funzione `dup` dello stack;
	- `drop`, per richiedere l'operazione `drop` dello stack;
	- `swap`, per richiedere l'operazione `swap` dello stack;
	- `over`, per richiedere l'operazione `over` dello stack;
	- `+x`, per richiedere l'operazione di somma della variabile `x` con l'ultimo elemento dello stack;
	- `-x`, per richiedere l'operazione di sottrazione della variabile `x` variabile con l'ultimo elemento dello stack;
	- `>x`, per richiedere l'operazione di salvataggio dell'ultimo elemento della variabile `x` nello stack;
	- `<x`, per richiedere l'operazione di push sullo stack della variabile `x`.
## Postcondizione

L'input viene mostrato, mentre viene inserito, a video. Al termine dell'operazione, il numero viene inserito nello stack.

## Eccezioni

### Per l'interfaccia da riga di comando

1. L'input potrebbe non rappresentare un numero complesso 

***

# UC-002 - Push input to stack

## Descrizione

Si descrive come deve avvenire l'inserimento dell'input ricevuto nello stack.

## Precondizione

Deve essere stato inserito un valore in input.

## Sequenza degli eventi

1. Il numero viene inserito nell'ultima posizione dello stack.

## Postcondizione

Il numero è memorizzato in cima allo stack.

## Eccezioni

Non sono previste eccezioni.

---
---

# UC-101 - Somma: 

## Descrzione:

Indica la somma tra due elementi inseriti dall'utente nello Stack delle operazioni

## Precondizione:

L'utente deve aver inserito due numeri seguiti dall'operatore della somma '+'

## Sequenza degli eventi:
1. L'utente inserisca i due elementi chiedendo al sistema di effettuare la somma.
2. Si prelevi dallo stack delle operazioni i due elementi inseriti dall'utente.
3. Il sistema effettui la somma tra numeri complessi, sommando quindi le parti reali e le unitá immaginarie.
4. Lo Stack inserisca la risultante somma come ultimo elemento nello Stack delle operazioni.

## Postcondizioni

L'ultimo elemento dello Stack delle operazioni deve essere la risultante dell'operazione 'somma' effettuata

## Eccezioni



# UC-102 - Sottrazione:

## Descrzione:

Indica la sottrazione tra due elementi inseriti dall'utente nello stack delle operazioni.

## Precondizione:

L'utente deve aver inserito due numeri seguiti dall'operatore della sottrazione '-'

## Sequenza degli eventi:

1. L'utente inserisca i due elementi chiedendo al sistema di effettuare la sottrazione
2. Si prelevi dallo stack delle operazioni i due elementi inseriti dall'utente.
3- Il sistema effettui la sottrazione tra numeri complessi, sottraendo quindi le parti reali con le parti immaginarie.
4- Lo Stack inserisca la risultante come ultimo elemento nello Stack delle operazioni.

## Postcondizioni

L'ultimo elemento dello Stack delle operazioni deve essere la risultante dell'operazione 'sottrazione' effettuata

## Eccezioni


# UC-103 - Moltiplicazione:

##Descrizione:

Indica la moltiplicazione tra due elementi inseriti dall'utente nello stack delle operazioni.

## Precondizione: 

L'utente deve aver inserito due numeri seguiti dall'operatore della moltiplicazione 'x'.

## Sequenza degli eventi:

1. L'utente inserisca i due elementi chiedendo al sistema di effettuare la moltiplicazione.
2. Si prelevi dallo stack delle operazioni i due elementi inseriti dall'utente.
3- Il sistema effettui la moltiplicazione tra numeri complessi. *DA FINIRE*
4- Lo Stack inserisca la risultante come ultimo elemento nello Stack delle operazioni.

## Postcondizioni

L'ultimo elemento dello Stack delle operzioni deve essere la risultante dell'operazione 'moltiplicazione' effettuata.

## Eccezioni

# UC-104 - Divisione

## Descrizione:

Indica la divisione tra due elementi inseriti dall'utente nello stack delle operazioni.

## Precondizione: 

L'utente deve aver inserito due numeri seguiti dall'operatore della divisione '/'.

## Sequenza degli eventi:

1. L'utente inserisca i due elementi chiedendo al sistema di effettuare la divisione.
2. Si prelevi dallo stack delle operazioni i due elementi inseriti dall'utente.
3- Il sistema effettui la divisione tra numeri complessi. *DA FINIRE*
4- Lo Stack inserisca la risultante come ultimo elemento nello Stack delle operazioni.

## Postcondizioni

L'ultimo elemento dello Stack delle operzioni deve essere la risultante dell'operazione 'moltiplicazione' effettuata.

## Eccezioni

# UC-105 - Inversione del Segno

## Descrizione:

Indica l'operazione di inversione del segno di un elemento inserito dall'utente nello Stack delle operazioni.

## Precondizione:

L'utente deve aver inserito l'elemento seguito dall'operatore per l'inversione del segno '+/-'.

## Sequenza degli eventi

1. L'utente inserisca l'elemento chiedendo al sistema di effettuare l'inversione del segno.
2. Il sistema prelevi dallo Stack delle operazioni l'elemento su cui si deve effettuare l'inversione del segno.
3. Il sistema effettui l'inversione del segno moltiplicando per (-1) la parte reale dell'elemento inserito dall'utente.//oppure eliminare la parte della moltiplicazione lasciando fare tutto al sistema
4. Lo Stack inserisca la risultante come ultimo elemento nello Stack delle operazioni.

## Postcondizione:

L'ultimo elemento dello Stack delle operazioni deve essere la risultante dell'operazione 'inversione del segno' effettuata.

## Eccezioni

# UC-106 - Radice quadrata

## Descrizione:

Indica l'operazione di radice quadrata sull'elemento inserito dall'utente nello Stack delle operazioni.

## Precondizione:

L'utente deve aver inserito un elemento nello Stack delle operazioni seguito dall'operatore della radice quadrata '√'.

## Sequenza degli eventi

1. L'utente inserisca l'elemento chiedendo al sistema di effettuare l'operazione di radice quadrata.
2. Il sistema prelevi dallo Stack delle operazioni l'elemento su cui si deve effettuare la radice quadrata.
3. Il sistema effettui la radice quadrata dell'elemento.
4. Lo Stack inserisca la risultante come ultimo elemento nello Stack delle operazioni.

## Postcondizione:

L'ultimo elemento dello Stack delle operazioni deve essere la risultante dell'operazione 'radice quadrata' effettuata.

## Eccezioni:

---
---
# UC-200 - Stack manipulation

## Descrizione

Si descrive come deve comportarsi lo stack implementato per realizzare il funzionamento della calcolatrice.

## Precondizione

Deve essere stato inserito almeno un numero all'interno dello stack.

## Sequenza degli eventi

1. Si richiede una delle possibili operazioni sullo stack;
2. Viene modificato lo stack secondo la funzione richiesta.

## Postcondizione

Lo stack viene modificato secondo quanto previsto dalla funzione richiesta.

## Eccezioni

1. Potrebbe accadere la condizione di stack vuoto, con conseguente lancio dell'eccezione `EmptyStackException`.

***

# UC-201a - Drop last element

## Descrizione

Descrive cosa comporta l'operazione `drop` dello stack.

## Precondizione

La calcolatrice deve essere avviata.

## Sequenza degli eventi

1. L'utente richiede la funzione `drop`;
2. L'ultimo elemento dello stack viene eliminato.
	- Se nessun elemento è presente, lo stack resta invariato.

## Postcondizione

L'ultima posizione contenente un valore viene individuata dall'indice $k-1$, con $k$ indice della posizione dell'elemento appena cancellato. La posizione di indice $k$ viene inizializzata a `null`.

## Eccezioni

Non sono previste eccezioni.

*** 

# UC-201b - Clear stack

## Descrizione

Descrive cosa comporta l'operazione `clear` dello stack.

## Precondizione

Deve essere stato raccolto un input

## Sequenza degli eventi

## Postcondizione

## Eccezioni


*** 

# UC-201c - Exchange last two elements

## Descrizione

Descrive cosa comporta l'operazione `swap` dello stack.

## Precondizione

Devono essere stati inseriti almeno due elementi nello stack.

## Sequenza degli eventi

1. L'utente richiede l'operazione `swap`;
2. Gli ultimi due elementi (posti "in cima" allo stack) vengono scambiati di posizione.

## Postcondizione

In posizione $k$, cioè quella dell'elemento più in cima allo stack, verrà riportato il valore presente in posizione $k-1$; in posizione $k-1$ verrà invece inserito l'elemento precedentemente in posizione $k$.

## Eccezioni

1. Potrebbe accadere la condizione di insufficiente quantità di elementi, con conseguente lancio dell'eccezione `NotEnoughItemsException`.

***

# - Duplicate last element
`dup`

***

# - Copy second last on top
`over`

---
---

# UC-301 - >x

## Descrizione

Indica l'operazione di salvataggio di un elemento inserito nello Stack in una variabile.

## Precondizione

L'utente deve aver inserito un elemento su cui vuole effettuare un'operazione sulle variabili.

## Sequenza Ordinata

1. L'utente inserisce un elemento su cui vuole operare seguito dall' operatore '>' e dalla variabile in cui vuole inserire il valore.
2. Il sistema preleva dallo Stack delle operazioni l'elemento e lo inserisce nella variabile utilizzata dall'utente.

## Postcondizione

La variabile inserita dall'utente contiene l'ultimo elemento inserito nello Stack delle operazioni.

##Eccezioni

variabile vuota//full stack

# UC-302 - <x

## Descrizione

Indica l'inserimento del valore contenuto in una variabile nello Stack delle operazioni.

## Precondizione

L'utente deve aver inserito un elemento in una variabile seguito dall'operatore '<'

## Sequenza Ordinata

1. L'utente inserisce un elemento in una variabile.
2. Il sistema preleva l'elemento dalla variabile e lo inserisce nello Stack delle operazioni.

## Postcondizione

L'ultimo elemento dello Stack delle operazioni é uguale all'elemento contenuto nella variabile.

## Eccezione

variabile vuota

# UC-303 - +x

## Descrizione

Indica il prelevamento dallo Stack delle operazioni dell'ultimo elemento inserito e della sua somma con l'elemento contenuto nella variabile dall'utente digitata.

## Precondizione

L'utente deve aver inserito nella variabile di riferimento un valore da sommare all'ultimo elemento inserito nello Stack delle operazioni.

## Sequenza Ordinata

1. L'utente inserisce un elemento nello Stack delle operazioni.
2. L'utente chiede al sistema di effettuare la somma dell'elemento dello Stack con l'elemento nella variabile.
3. Il sistema effettua la somma
4. Il sistema inserisce la risulante 'somma' effettuata nella variabile dall'utente inserita.

## Postcondizione

La variabile inserita dall'utente contiene la somma tra il vecchio contenuto della stessa variabile e l'ultimo elemento dello Stack.

## Eccezioni

Non abbastanza argomenti
variabile vuota (verificare se viene effettuata somma con 0)

# UC-304 - -x

## Descrizione

Indica il prelevamento dallo Stack delle operazioni dell'ultimo elemento inserito e della sua sottrazione con l'elemento contenuto nella variabile dall'utente digitata.

## Precondizione

L'utente deve aver inserito nella variabile di riferimento un valore da sottrarre all'ultimo elemento inserito nello Stack delle operazioni.

## Sequenza Ordinata

1. L'utente inserisce un elemento nello Stack delle operazioni.
2. L'utente chiede al sistema di effettuare la sottrazione dell'elemento dello Stack con l'elemento nella variabile.
3. Il sistema effettua la sottrazione
4. Il sistema inserisce la risulante 'sottrazione' effettuata nella variabile dall'utente inserita.

## Postcondizione

La variabile inserita dall'utente contiene la sottrazione tra il vecchio contenuto della stessa variabile e l'ultimo elemento dello Stack.

## Eccezioni

Non abbastanza argomenti
variabile vuota (verificare se viene effettuata somma con 0)