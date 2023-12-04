# Use Case Diagram

![Use Case Diagram.](https://github.com/nonsonoalessio/CalcolatriceGroup02_ingSw/blob/main/docs/umlDocs/useCaseDiagram.png)

***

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

# UC-001 - Input a number

## Descrizione

Lo use case descrive come deve comportarsi il sistema quando si deve prendere in input un numero.

## Precondizione

L'app deve essere in esecuzione.

## Sequenza degli eventi

### Per interfaccia grafica

1. Se l'utente vuole inserire un numero complesso, prema il tasto `complex`;
2. Si inserisca la parte reale;
3. Se il numero è complesso, si inserisca la parte immaginaria fatta precedere dal segno
	-  `+`, se la parte immaginaria è positiva;
	-  `-`, se la parte immaginaria è negativa.
4. Si inserisca il simbolo dell'unità immaginaria, premendo il simbolo `j`.

## Postcondizione

L'input viene mostrato, mentre viene inserito, a video. Al termine dell'operazione, il numero viene inserito nello stack.

## Eccezioni

Non sono previste eccezioni.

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

# UC-101a - Somma

## Descrzione

Descrive come il sistema deve effettuare la somma tra due elementi.

## Precondizione

Devono essere presenti almeno due elementi nello stack.

## Sequenza degli eventi

1. L'utente richiede l'operazione di somma;
2. Il sistema effettua l'operazione di pop degli ultimi due elementi dello stack;
3. Il sistema effettui la somma tra i due numeri come somma di due numeri complessi;
> 1. Si sommano le parti reali di entrambi gli operandi;
> 2. Si sommano le parti immaginarie di entrambi gli operandi;
> 3. Il risultato avrà parte reale pari alla somma delle due parti reali, parte immaginaria pari alla somma delle due parti immaginarie.
4. Il sistema effettua il push nello stack il risultato.

## Postcondizioni

L'ultimo elemento dello stack delle operazioni deve essere il risultato dell'operazione somma effettuata.

## Eccezioni

1. Potrebbero non esserci elementi a sufficienza per effettuare la somma, con conseguente lancio dell'eccezione `NotEnoughItemsException`.

***

# UC-101b - Sottrazione

## Descrzione

Descrive come il sistema deve effettuare la sottrazione tra due elementi.

## Precondizione

Devono essere presenti almeno due elementi nello stack.

## Sequenza degli eventi:

1. L'utente richiede l'operazione di sottrazione;
2. Il sistema effettua l'operazione di pop degli ultimi due elementi dello stack;
3. Il sistema effettui la sottrazione tra i due elementi come sottrazione di due numeri complessi;
> 1. Si sottrae, alla parte reale del primo operando, la parte reale del secondo operando;
> 2. Si sottrae, alla parte immaginaria del primo operando, la parte immaginaria del secondo operando;
> 3. Il risultato avrà parte reale pari alla sottrazione tra la parte reale del primo operando e quella del secondo, parte immaginaria pari alla sottrazione tra la parte immaginaria del primo operando e quella del primo.
4. Il sistema effettua il push del risultato nello stack.

## Postcondizioni

L'ultimo elemento dello stack delle operazioni deve essere il risultato dell'operazione sottrazione effettuata.

## Eccezioni

1. Potrebbero non esserci elementi a sufficienza per effettuare la somma, con conseguente lancio dell'eccezione `NotEnoughItemsException`.

***

# UC-101c - Moltiplicazione

## Descrzione

Descrive come il sistema deve effettuare la moltiplicazione tra due elementi.

## Precondizione

Devono essere presenti almeno due elementi nello stack.

## Sequenza degli eventi:

1. L'utente richiede l'operazione di moltiplicazione;
2. Il sistema effettua l'operazione di pop degli ultimi due elementi dello stack;
3. Il sistema riconosce tre casi distinti:  

>1.1 Il sistema preleva due numeri reali :  

>1.2 Il sistema effettua il prodotto tra i due numeri come somma di due numeri reali;

>2.1 Il sistema preleva un numero reale ed un numero complesso:  

>2.2 Il sistema effettua il prodotto tra i due numeri come somma del prodotto, tra la parte reale del primo e la parte reale del secondo, e successivamente la parte reale del primo e l'unitá immaginaria del secondo;  

>3.1 Il sistema preleva due numeri complessi:  

>3.2 Il sistema effettua il prodotto tra numeri complessi applicando la proprietá distributiva della moltiplicazione. Si moltiplicano gli operandi membro a membro,e successivamente si applica la definizione di unitá immaginaria i²=-1;  

4. Il sistema effettua il push del risultato nello stack.

## Postcondizioni

L'ultimo elemento dello stack delle operazioni deve essere il risultato dell'operazione moltiplicazione effettuata.

## Eccezioni

1. Potrebbero non esserci elementi a sufficienza per effettuare la somma, con conseguente lancio dell'eccezione `NotEnoughItemsException`.

***

# UC-101d - Divisione

## Descrzione

Descrive come il sistema deve effettuare la divisione tra due elementi.

## Precondizione

Devono essere presenti almeno due elementi nello stack.

## Sequenza degli eventi:

1. L'utente richiede l'operazione di divisione;
2. Il sistema effettua l'operazione di pop degli ultimi due elementi dello stack;
3. Il sistema effettui la divisione tra i due elementi come divisione di due numeri complessi, Tenendo conto della seguente formula:
     >3.1 Primo Numero: _Parte Reale = $a$ , Parte Immaginaria = $b$ .\
     >3.2 Secondo Numero: _Parte Reale = c , Parte Immaginaria = $d$.   
     >3.3 Divisore: $(c * c + d * d)$.  
     >3.4 Risultato : Parte Reale : $\frac{(a * c + b * d)}{divisore}$  , Parte Immaginaria: $\frac{(b * c - a * d)}{divisore}$ . 
4. Il sistema effettua il push del risultato nello stack.

## Postcondizioni

L'ultimo elemento dello stack delle operazioni deve essere il risultato dell'operazione divisione effettuata.

## Eccezioni

1. Potrebbero non esserci elementi a sufficienza per effettuare la somma, con conseguente lancio dell'eccezione `NotEnoughItemsException`.
2. Potrebbe avvenire una divisione per zero (il risultato non sarebbe definito), con conseguente lancio dell'eccezione `ArithmeticException`.

***

# UC-102a - Inversione del Segno

## Descrizione

Descrive come il sistema deve comportarsi per realizzare l'operazione di inversione del segno di un elemento.

## Precondizione

Deve esserci almeno un elemento nello stack.

## Sequenza degli eventi

1. L'utente richiede l'operazione di inversione del segno;
2. Il sistema prelevi dallo stack delle operazioni l'elemento più in cima;
3. Il sistema effettui l'operazione di inversione inversione del segno di un numero complesso;
4. Il sistema effettua il push del risultato nello stack.

## Postcondizione

L'ultimo elemento dello stack deve essere il risultato dell'operazione inversione del segno effettuata.

## Eccezioni

1. Potrebbe verificarsi la condizione di stack vuoto, con conseguente lancio dell'eccezione `EmptyStackExcpetion`.

***

# UC-102b - Radice quadrata

## Descrizione

Descrive come il sistema deve realizzare l'operazione di radice quadrata di un elemento.

## Precondizione

L'utente deve aver inserito almeno un elemento nello stack.

## Sequenza degli eventi

1. L'utente richiede l'operazione di radice quadrata;
2. Il sistema prelevi dallo stack delle operazioni l'elemento più in cima;
3. Il sistema effettui l'operazione di radice quadrata di un numero complesso , considerando la formula di De Moivre:
> 1. Si determina il modulo $\rho$ del numero complesso : $\sqrt{({Parte Reale}^2 + {Parte Immaginaria}^2)}$
> 2. Si determina l'angolo $\theta$, argomento del numero complesso;
> 3. Ci si ricavi le due radici con la formula: $\sqrt{z} = \sqrt{\ro} \left[\cos \left (\frac{2 \pi k}{2} \right) + i \sin \left(\frac{2 \pi k}{2} \right)) \right]$, con $k = [0, 1]$
> 4. Si ricavi la forma cartesiana di ciascuna radice.
4. Il sistema effettua il push del risultato nello stack.

## Postcondizione

L'ultimo elemento dello stack delle operazioni deve essere il risultato dell'operazione radice quadrata effettuata.

## Eccezioni:

1. Potrebbe verificarsi la condizione di stack vuoto, con conseguente lancio dell'eccezione `EmptyStackExcpetion`.

---
---
# UC-200 - Stack manipulation

## Descrizione

Si descrive come deve comportarsi lo stack implementato per realizzare il funzionamento della calcolatrice all'utilizzo delle funzioni di manipolazione dello stesso.

## Precondizione

Deve essere stato inserito almeno un numero all'interno dello stack.

## Sequenza degli eventi

1. Si richiede una delle possibili operazioni sullo stack;
2. Viene modificato lo stack secondo la funzione richiesta.

## Postcondizione

Lo stack viene modificato secondo quanto previsto dalla funzione richiesta.

## Eccezioni

1. Potrebbe accadere la condizione di stack vuoto, con conseguente lancio dell'eccezione `EmptystackException`.

***

# UC-201a - Drop last element

## Descrizione

Definisce il comportamento del sistema alla richiesta dell'operazione `drop` dello stack.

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

Definisce il comportamento del sistema alla richiesta dell'operazione `clear` dello stack.

## Precondizione

L'app deve essere in esecuzione.

## Sequenza degli eventi

1. L'utente richiede la funzione `clear`;
2. L'indice che indica la cima dello stack è posto a 0;
3. Tutte le posizioni dello stack sono inizializzate a `null`.
## Postcondizione

Lo stack è vuoto: il primo input successivo all'esecuzione della funzione `clear` avverrà in posizione con indice 0, mentre i singoli elementi dello stack sono inizializzati a `null`.

## Eccezioni

Non sono previste eccezioni; se anche lo stack fosse vuoto all'esecuzione della funzione, svuotare uno stack già vuoto darebbe come risultato lo stack stesso - non apportando, di fatto, nessuna modifica.

*** 

# UC-201c - Exchange last two elements

## Descrizione

Definisce il comportamento del sistema alla richiesta dell'operazione `swap` dello stack.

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

# UC201d - Duplicate last element

## Descrizione

Definisce il comportamento del sistema alla richiesta dell'operazione `dup` dello stack.

## Precondizione

L'app deve essere in esecuzione.

## Sequenza degli eventi

1. L'utente richiede l'operazione `dup`;
2. Viene copiato l'ultimo elemento dello stack (il cui indice è $k$) in posizione $k+1$.

## Postcondizione

L'ultimo elemento dello stack è una copia dell'attuale penultimo elemento.

## Eccezioni

2. Potrebbe verificarsi una condizione di stack vuoto, con conseguente lancio dell'eccezione `EmptyStackException`.

***

# UC201e - Copy second last on top

## Descrizione

Definisce il comportamento del sistema alla richiesta dell'operazione `over` dello stack.

## Precondizione

L'app deve essere in esecuzione.

## Sequenza degli eventi

1. L'utente richiede l'operazione `over`;
2. Viene copiato il penultimo elemento dello stack (il cui indice è $k - 1$) in posizione $k+1$.

## Postcondizione

L'ultimo elemento dello stack è una copia dell'attuale terzultimo elemento.

## Eccezioni

2. Potrebbe verificarsi una condizione di stack vuoto, con conseguente lancio dell'eccezione `EmptyStackException`.

---
---

# UC-301a - `>x`

## Descrizione

Descrive come deve avvenire il salvataggio dell'ultimo elemento dello stack in una variabile.

## Precondizione

Deve esserci almeno un elemento nello stack.

## Sequenza Ordinata

1. L'utente richiede l'operazione di salvataggio in una variabile;
2. Il sistema effettua l'operazione di pop/top dallo stack dell'ultimo elemento;
3. viene effettuato lo inserisce nella variabile utilizzata dall'utente.

## Postcondizione

La variabile inserita dall'utente contiene l'ultimo elemento inserito nello stack delle operazioni.

## Eccezioni

1. Potrebbe accadere la condizione di stack vuoto, con conseguente lancio dell'eccezione `EmptystackException`.

***

# UC-301b - `<x`

## Descrizione

Descrive come deve avvenire l'immissione nello stack del valore contenuto in una variabile.

## Precondizione

L'utente deve aver valorizzato una variabile.

## Sequenza Ordinata

1. L'utente richiede l'operazione di push nello stack del valore di una variabile;
2. Viene eseguita l'operazione di push del valore contenuto nella variabile nello stack.

## Postcondizione

L'ultimo elemento dello stack corrisponde al valore nella variabile.

## Eccezione

1. Potrebbe verificarsi la condizione per la quale la variabile non è valorizzata, **unicamente nella versione con l'interfaccia da riga di comando**. In tal caso, si lancia l'eccezione `NullVariableExcpetion`, mentre da interfaccia grafica non si renda possibile l'utilizzo di tale variabile (il bottone della variabile deve essere non cliccabile).

# UC-301c - `+x`

## Descrizione

Descrive come il sistema deve effettuare l'operazione di somma in variabile del valore della variabile stessa con l'ultimo elemento dello stack.

## Precondizione

Lo stack deve contenere almeno un elemento.

## Sequenza Ordinata

1. L'utente richiede l'operazione di somma in variabile;
2. Il sistema effettua l'operazione di pop/top dallo stack;
3. Viene richiesta l'operazione di somma, utilizzando il valore della variabile e l'ultimo elemento dello stack da operandi;
4. Il risultato è salvato nella variabile su cui è richiesta la somma.

## Postcondizione

La variabile su cui si richiede la somma contiene il risultato della somma tra il vecchio contenuto e l'ultimo elemento dello stack.
## Eccezioni

1. Potrebbe accadere la condizione di stack vuoto, con conseguente lancio dell'eccezione `EmptystackException`.

***

# UC-301d - `-x`

## Descrizione
Descrive come il sistema deve effettuare l'operazione di sottrazione in variabile del valore della variabile stessa con l'ultimo elemento dello stack.

## Precondizione

Lo stack deve contenere almeno un elemento.

## Sequenza Ordinata

1. L'utente richiede l'operazione di sottrazione in variabile;
2. Il sistema effettua l'operazione di pop/top dallo stack;
3. Viene richiesta l'operazione di sottrazione, utilizzando il valore della variabile e l'ultimo elemento dello stack da operandi;
4. Il risultato è salvato nella variabile su cui è richiesta la somma.

## Postcondizione

La variabile su cui si richiede la sottrazione contiene il risultato della sottrazione tra il vecchio contenuto e l'ultimo elemento dello stack.

## Eccezioni

1. Potrebbe accadere la condizione di stack vuoto, con conseguente lancio dell'eccezione `EmptystackException`.