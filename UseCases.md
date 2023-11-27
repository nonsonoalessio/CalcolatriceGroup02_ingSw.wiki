# Descrizione degli Use Cases

## Performing Calculations [ **ID: CAL-xx** ]
**DESCRIZIONE:** Indica tutte le operazioni che possono essere effettuate sui numeri dall'utente, sia da Interfaccia Grafica che da Terminale.\
 Le operazioni possibili sono divise in due categorie, quali : 
### BINARY OPERATIONS: operazioni possibili solo con la presenza di due numeri. 
***

 - **Sum Operations** [ **ID: CAL-01** ] : effettua la somma di due operandi, prelevandoli dallo stack e sommandoli, secondo la seguente modalità:
   1. Viene prelevato il primo elemento inserito nello stack, il secondo e l'operando.
   2. Viene effettuata la somma tra il primo elemento e il secondo, riconoscendo l'operatore somma al terzo posto. 
 
*Quest'operazione non solleva eccezioni.*
***

 - **Subtract Operations** [ **ID: CAL-02** ] : effettua la sottrazione di due operandi, prelevandoli dallo stack e sottraendoli, secondo la seguente modalità:
   1. Viene prelevato il primo elemento inserito nello stack, il secondo e l'operando.
   2. Viene effettuata la somma tra il primo elemento e il secondo, riconoscendo l'operatore somma al terzo posto.

*Quest'operazione non solleva eccezioni*
***


 - **Multiply Operations** [ **ID: CAL-03** ] : effettua la moltiplicazione di due operandi, prelevandoli dallo stack e moltiplicandoli in base alla natura di essi.\
     In particolare si possono verificare tre casi utili:

  1. *Entrambi i numeri di natura complessa:* viene effettuata una moltiplicazione membro a membro, considerando la seguente operazione aritmetica:\
     1. Parte Reale: moltiplicazione parte reale *Primo operando* con parte reale del *Secondo operando*
     2. Parte Immaginaria: SOTTRAZIONE tra: (Parte Reale del Primo * Somma Del Secondo) e (Parte Immaginaria del Primo * Parte Immaginaria del Secondo)\
  2. *Entrambi i numeri sono Reali:* viene effettuata la seguente moltiplicazione considerando solamente la parte reale:\
     1. Parte Reale:  Parte Reale del Primo Operando * Parte Reale del Secondo Operando
     2. Parte Immaginaria: 0
  3. *Numero Immaginario e Numero Complesso* : Addizione di due moltiplicazioni:
     1. Parte Reale: Operando Reale * Parte Reale Secondo Operando
     2. Parte Immaginaria: Operando Reale * Parte Immaginaria Secondo Operando\

*Quest'operazione non solleva eccezioni.*
***


 **Division Operations** [ **ID: CAL-04** ], effettua la divisione prelevando i primi due numeri dallo stack, Tenendo conto della seguente formula:
  1. Indichiamo con :
     1. Primo Numero: _Parte Reale = a , Parte Immaginaria = b_ .
     2. Secondo Numero: _Parte Reale = c , Parte Immaginaria = d_.
     3. Divisore: $(c * c + d * d)$
  2. Risultato : Parte Reale : $\frac{(a * c + b * d)}{divisore}$  , Parte Immaginaria: $\frac{(b * c - a * d)}{divisore}$ . \n

*Eccezioni possibili:*
   - **divisione per 0**
   - **forma indeterminata $\frac{0}{0}$** 
***




### UNARY OPERATIONS : operazioni possibili con la presenza di un solo numero.
***

 **Invert Mark Operations** [ **ID: CAL-05** ] ,  effettua l'inversione del segno:
  1. Preleva l'elemento dallo stack, invertendone il segno.
  

 **Square Root Operations** [ **ID: CAL-06** ] , effettua la radice quadrata attraverso la formula di De Moivre :
  1.  Calcolo di $\rho$ : radice quadrata di (Parte Reale al quadrato + Parte Immaginaria al quadrato ) 
  2.  Calcolo di $\theta$  : $\arctan^2{(ParteImmaginaria*ParteReale)}$
  3.  Calcolo di $New \rho$ : radice quadrata di $\rho$.
  4.  Calcolo di $New \theta$ : $\frac{\theta}{2}$
  5.  Parte Reale : $New \theta * \cos{New \theta}$
  6.  Parte Immaginaria : $New \theta * \sin{New \theta}$ 


**PRECONDIZIONE:** L'utente deve inserire due numeri all'interno dello stack.



**Sequenza Ordinata:**

*STEP1:* l'utente digita un operando, quali possono essere:

*STEP2:* l'operando viene salvato nello stack.

*STEP3:* lo stack preleva i numeri e l'operando, effettuando l'operazione

*STEP4:*  l'operazione viene salvata attraverso *Result Output*

*STEP5:* *Result Output* restituisce a video il risultato dell'operazione.



**PRECONDIZIONE:**


---

### 2. Variable Management

**ID**: STACK-xx  

**DESCRIZIONE**: Il sistema implementa un meccanismo di funzionamento basato sullo stack.


**PRECONDIZIONI**: Con le interfacce a disposizione, l'utente deve poter inserire una funzione di gestione dello stack.


**SEQUENZE ORDINATE**

*STEP 1*: L'utente deve poter utilizzare la funzione 'Clear' per rimuovere tutti gli elementi dallo stack delle operazioni.


*STEP 2*: L'utente deve poter utilizzare la funzione 'Over' per inserire una copia del penultimo elemento dallo stack delle operazioni.


*STEP 3*: L'utente deve poter utilizzare la funzione 'Drop' per eliminare l'ultimo elemento inserito nello stack delle operazioni.


*STEP 4*: L'utente deve poter utilizzare la funzione 'Swap' per scambiare gli ultiimi due elementi inseriti nello stack delle operazioni.


*STEP 5*: L'utente


---

### 3. Stack Manipulation

**ID**: STACK-xx

**DESCRIZIONE**: Il sistema implementa un meccanismo di funzionamento basato sullo stack.

**PRECONDIZIONI**: Con le interfacce a disposizione, l'utente deve poter inserire una funzione di gestione dello stack.

**SEQUENZE ORDINATE**

*STEP 1*: L'utente deve poter utilizzare la funzione 'Clear' per rimuovere tutti gli elementi dallo stack delle operazioni.

*STEP 2*: L'utente deve poter utilizzare la funzione 'Over' per inserire una copia del penultimo elemento dallo stack delle operazioni.

*STEP 3*: L'utente deve poter utilizzare la funzione 'Drop' per eliminare l'ultimo elemento inserito nello stack delle operazioni.

*STEP 4*: L'utente deve poter utilizzare la funzione 'Swap' per scambiare gli ultimi due elementi inseriti nello stack delle operazioni.

*STEP 5*: L'utente

```
