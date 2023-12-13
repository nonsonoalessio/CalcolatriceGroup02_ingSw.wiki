# Esempio di funzionamento dell'app

Il seguente sequence diagram illustra un esempio di esecuzione dell'applicativo.

*Nota*: _il Sequence diagram riporta unicamente il caso di una corretta esecuzione; operazioni che possono causare casi di errore non sono permesse, eccezion fatta per la divisione per zero (si riporta dettaglio della gestione della casistica nella descrizione degli use case)._

![Sequence diagram di un'esecuzione corretta.](https://github.com/nonsonoalessio/CalcolatriceGroup02_ingSw/blob/main/docs/umlDocs/sequenceDiagram_correctExecution.png)

## Performing calculation(s) - Binary operators

Effettuare delle operazioni con operatori binari (che richiedono, cioè, almeno due operandi: somma, differenza, moltiplicazione, divisione) richiede che vi siano almeno due numeri sullo stack: l'utente, mediante l'interfaccia grafica, aggiunge almeno due operandi (numeri complessi), che di cui è effettuato sullo stack; opzionalmente, l'utente può inserire anche ulteriori elementi nello stack, che verranno gestiti secondo la logica LIFO (Last In First Out). Alla pressione di uno degli operatori (binari), viene effettuata l'operazione di pop di due elementi (rimozione dallo stack dei due elementi sulla "cima" dello stack), su cui verrà svolta l'operazione richiesta; il risultato è poi oggetto di push, automaticamente, sullo stack, in cima.

## Operating with variables

Una volta che nello stack è presente almeno un elemento non nullo, si può operare con le variabili.

Le operazioni di _sum in variable_ (`+x`), _subtract in variable_ (`-x`) e _save in variable_ (`>x`) seguono il medesimo pattern:
- top dell'elemento sulla cima della variabile;
- operazione richiesta (somma, sottrazione o salvataggio nella variabile);
- refresh dell'interfaccia (il placeholder della variabile contiene il nuovo valore).

Se invece si richiede l'operazione di push della variabile nello stack, si richiede l'aggiunta del valore contenuto nella variabile nello stack; la variabile non subirà modifica: non si rende necessario il refresh della UI della variabili.

## Performing calculation(s) - Unary Operators

Avendo almeno un elemento sullo stack, si possono eseguire anche operazioni con operatori unari (inversione di sengo e radice quadrata). Dopo aver inserito l'operatore, si procede con il pop dell'ultimo elemento dallo stack, si effettua l'operazione e il risultato viene aggiunto in cima allo stack.

## Operating with stack

Le operazioni di manipolazione dello stack consentono di operare principalmente sugli elementi in cima allo stack, duplicandone l'ultimo, il penultimo, oppure scambiarli; consentono inoltre la pulizia dell'ultimo elemento dello stack, o dello stack nella sua interezza.

# Classi utilizzate

![Class diagram.](https://github.com/nonsonoalessio/CalcolatriceGroup02_ingSw/blob/main/docs/umlDocs/classDiagram.png)

