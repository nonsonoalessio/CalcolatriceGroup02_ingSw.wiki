# Descrizione degli Use Cases

## Performing Calculations [ **ID: CAL-xx** ]
**DESCRIZIONE:** Indica tutte le operazioni che possono essere effettuate sui numeri dall'utente, sia da Interfaccia Grafica che da Terminale.\
 Le operazioni possibili sono divise in due categorie, quali : 
### BINARY OPERATIONS: operazioni possibili solo con la presenza di due numeri. 


 - **Sum Operations** [ **ID: CAL-01** ] : effettua la somma di due operandi, prelevandoli dallo stack e sommandoli, secondo la seguente modalità:
   1. Viene prelevato il primo elemento inserito nello stack, il secondo e l'operando.
   2. Viene effettuata la somma tra il primo elemento e il secondo, riconoscendo l'operatore somma al terzo posto. 
 
*Quest'operazione può sollevare: 
1. "Stack Vuoto" [**ID: NE-01**]*
 2. "Non Abbastanza Elementi" [**ID: NE-02**]*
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
  2. *Entrambi i numeri sono Reali:* viene effettuata la seguente moltiplicazione considerando solamente la parte reale:
     1. Parte Reale:  Parte Reale del Primo Operando * Parte Reale del Secondo Operando
     2. Parte Immaginaria: 0
  3. *Numero Immaginario e Numero Complesso* : Addizione di due moltiplicazioni:
     1. Parte Reale: Operando Reale * Parte Reale Secondo Operando
     2. Parte Immaginaria: Operando Reale * Parte Immaginaria Secondo Operando

*Quest'operazione non solleva eccezioni.*
***


 **Division Operations** [ **ID: CAL-04** ], effettua la divisione prelevando i primi due numeri dallo stack, Tenendo conto della seguente formula:
  1. Indichiamo con :
     1. Primo Numero: _Parte Reale = a , Parte Immaginaria = b_ .
     2. Secondo Numero: _Parte Reale = c , Parte Immaginaria = d_.
     3. Divisore: $(c * c + d * d)$
  2. Risultato : Parte Reale : $\frac{(a * c + b * d)}{divisore}$  , Parte Immaginaria: $\frac{(b * c - a * d)}{divisore}$ . 

*Eccezioni possibili:*
   - **divisione per 0**
   - **forma indeterminata $\frac{0}{0}$** 
***




### UNARY OPERATIONS : operazioni possibili con la presenza di un solo numero.


 **Invert Mark Operations** [ **ID: CAL-05** ] ,  effettua l'inversione del segno:
  1. Preleva l'elemento dallo stack, invertendone il segno.

*Quest' operazione non solleva eccezioni*
  

 **Square Root Operations** [ **ID: CAL-06** ] , effettua la radice quadrata attraverso due metodi:
1. la formula di De Moivre , applicabile solo per numeri complessi :
   1.  Calcolo di $\rho$ : radice quadrata di (Parte Reale al quadrato + Parte Immaginaria al quadrato ) 
   2.  Calcolo di $\theta$  : $\arctan^2{(ParteImmaginaria*ParteReale)}$
   3.  Calcolo di $New \rho$ : radice quadrata di $\rho$.
   4.  Calcolo di $New \theta$ : $\frac{\theta}{2}$
   5.  Parte Reale : $New \theta * \cos{New \theta}$
   6.  Parte Immaginaria : $New \theta * \sin{New \theta}$ 
2. Radice Standard, applicabile per numeri reali:
   1. sqr(numero).

*Questa Operazione può sollevare la seguente eccezioni:*
 1. radice di 0 

***

**PRECONDIZIONE:** *L'utente deve inserire 1 o due numeri all'interno dello Stack di elementi in base alla natura dell'operatore (Binario o Unario).*



**Sequenza Ordinata:**

*STEP1:* l'utente digita un operando.

*STEP2:* l'operando viene salvato nello stack.

*STEP3:* lo stack preleva i numeri e l'operando, effettuando l'operazione

- *STEP3.1:* il programma potrebbe terminare per una delle eccezioni sovracitate. 

*STEP4:*  l'operazione viene salvata attraverso *Result Output*

*STEP5:* *Result Output* restituisce a video il risultato dell'operazione.



**POSTCONDIZIONE:** L'utente può decidere di chiudere l'applicazione o effettuare altre operazioni.


---

# 2. Stack Manipulation [ **ID: STACK-xx** ]
**DESCRIZIONE**: Il sistema implementa un meccanismo di funzionamento basato sullo stack con logica **First In First Out**, su cui possono essere effettuate le seguenti operazioni:

 - **Clear Stack** [ **ID: STACK-01** ] , elimina tutti gli elementi nello stack attraverso la funzione Stack.clear() della libreria $java.util$, rendendo lo stack vuoto.

*Quest'Operazione non solleva eccezioni.*

***
 - **Drop last element** [ **ID: STACK-02** ] , Elimina l'ultimo elemento presente nello stack , attraverso la funzione Stack.remove(int index) della libreria $java.util$

*Quest'Operazione potrebbe sollevare l'eccezione: "Stack Vuoto" [**ID: NE-01**]*

***
 - **Push last element** [ **ID: STACK-03** ] , Attraverso la funzione Stack.Pop() , viene prelevato l'ultimo elemento inserito nello Stack e viene salvato in una variabile. 

*Quest'Operazione potrebbe sollevare le eccezioni:\
 1. "Stack Vuoto" [**ID: NE-01**]*
 2. "Non Abbastanza Elementi" [**ID: NE-02**]

***
 - **Exchange last two elements** [ **ID: STACK-04** ] , La posizione dell'ultimo elemento dello Stack viene scambiata con il penultimo attraverso il seguente processo:
   1. **Pop() ultimo elemento** : viene prelevato l'ultimo elemento e salvato in una variabile temporanea 1. L'ultimo elemento corrente ora sarà il 
 penultimo.
   2. **Pop() ultimo elemento corrente** : viene prelevato l'ultimo elemento corrente e salvato in una variabile temporanea 2.
   3. **Push()** elemento in variabile temporanea 1.
   4. **Push()** elemento in variabile temporanea 2.

*Quest'Operazione potrebbe sollevare l'eccezione: "Non Abbastanza Elementi" [**ID: NE-02**]*

***
 - **Push second-last element** [ **ID: STACK-05** ] , Attraverso la funzione Stack.Pop() , viene prelevato il penultimo elemento inserito nello Stack e viene salvato in una variabile.

*Quest'Operazione potrebbe sollevare l'eccezione: "Non Abbastanza Elementi" [**ID: NE-02**]*


***

"**Not enough items in Stack Conditions**" [**ID: NE-xx**]: Insieme di condizioni per cui potrebbe essere sollevata una delle eccezioni sovracitate.

***

**PRECONDIZIONI**: 
 1. L'utente sceglie l'interfaccia a disposizione.
 2. Attraverso essa, deve aggiungere almeno un elemento allo stack per effettuare tutte le operazioni esclusa "Clear".\
 3. l'elemento verrà salvato all'interno dello stack con il metodo Stack.push(input).\
 


**Sequenza Ordinata:**

*STEP 1*: L'utente inserisce da input un operazione.


*STEP 2*: L'operazione viene controllata attraverso *"Not enough items in Stack Condition"*


*STEP 3*: Se l'operazione non solleva alcuna eccezione, essa viene eseguita sulla struttura dati Stack.



**POSTCONDIZIONE**: L'utente può inserire un' altra operazione sullo stack o inserire un elemento al suo interno.


---

# 3. Variable Management [ **ID: VAR-xx** ]
**DESCRIZIONE**: Vengono descritte le operazioni che implicano l'utilizzo di variabili a disposizione dell'utente, permettendogli di salvare fino a 26 elementi contemporaneamente .

 - **Save into a variable top stack element** [ **ID: VAR-01** ] , Salva in una variabile l'ultimo elemento inserito dall'utente all'interno dello stack attraverso l'operazione di Push(). Successivamente, attraverso l'interfaccia verrà visualizzato in una sezione apposita alle variabili.

*Quest'Operazione potrebbe sollevare le eccezioni:\
 1. "Stack Vuoto" [**ID: NE-01**]*
 2. "Non Abbastanza Elementi" [**ID: NE-02**]
 3. "Variabile non inizializzata" [**ID:NI-01**]


***
 - **Add last stack element to this variable** [ **ID: VAR-02** ] , salva l'ultimo elemento inserito dall'utente nello stack in una variabile, rendendola a disposizione dell'utente.

*Quest'Operazione potrebbe sollevare le eccezioni:\
 1. "Stack Vuoto" [**ID: NE-01**]*
 2. "Non Abbastanza Elementi" [**ID: NE-02**]
 3. "Variabile non inizializzata" [**ID:NI-01**]

***
 - **Push variable value to stack** [ **ID: VAR-03** ] , viene prelevato il valore contenente in una variabile inizializzata con esso e viene aggiunto allo Stack attraverso il metodo Stack.push(variabile)

*Quest'Operazione potrebbe sollevare le eccezioni:\
 1. "Stack Vuoto" [**ID: NE-01**]*
 2. "Non Abbastanza Elementi" [**ID: NE-02**]
 3. "Variabile non inizializzata" [**ID:NI-01**]

***
 
 - **Subtract last stack element to this variable** [ **ID: STACK-05** ] , Attraverso la funzione Stack.Pop() , viene prelevato l'ultimo elemento inserito nello Stack e viene sottratto al valore di una variabile inizializzata ad un valore salvato dall'utente in precedenza, conservando il risultato nella stessa.

 1. "Stack Vuoto" [**ID: NE-01**]*
 2. "Non Abbastanza Elementi" [**ID: NE-02**]
 3. "Variabile non inizializzata" [**ID:NI-01**]


***

"**Not initialised Variable Condition**" [**ID: NI-xx**]: Insieme di condizioni per cui una variabile non è inizializzata, portando al sollevamento di un'eccezione .

***

**PRECONDIZIONE**: 
 1.  Lo Stack deve contenere almeno un elemento.

 


**Sequenza Ordinata:**

*STEP 1*: L'utente sceglie la variabile in cui salvare l'elemento.


*STEP 2*: l'utente digita in input / clicca il pulsante per salvare l'elemento nella variabile scelta.


*STEP 3*: Viene controllata la *"Not enough items in Stack Conditions"*.

*STEP 4*: Se non vi è alcuna eccezione sollevata, viene prelevato un elemento dallo stack.

*STEP 5*: Il valore viene salvato all'interno della variabile.

*STEP 5*: *STEP 4*: Viene controllata la *"Not initialised Variable Condition"*.

*STEP 4*: Se non vi è alcuna eccezione sollevata, il risultato sarà visibile nel programma, alla variabile corrispondente.



**POSTCONDIZIONE**: L'utente può scegliere di effettuare qualsiasi operazione.


---
