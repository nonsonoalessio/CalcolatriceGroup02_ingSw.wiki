# Milestones

1. Project management;
2. Analisi dei requisiti: _termine dell'analisi dei requisiti e preparazione dei documenti necessari_;
3. Preparazione documentazione UML: _termine della documentazione UML (class diagram, use case diagram, sequence diagram...), sotto forma di codice PUML+export immagini_;
4. Stesura delle classi core: _termine della scrittura delle classi che fungeranno da "libreria" per l'applicazione_;
5. Implementazione delle interfacce: _termine della scrittura delle classi che serviranno per la realizzazione delle interfacce (CLI + GUI)_;
6. Release: _termine delle attività di integration & testing, release di una versione stabile dell'applicativo_.

# Task list

_Consulta la [risorsa originale](https://github.com/users/nonsonoalessio/projects/3/views/2) (include descrizione dei tasks)._

![Tasks list.](https://github.com/nonsonoalessio/CalcolatriceGroup02_ingSw/blob/main/docs/projectPlanning/TasksList.jpg)

# Work Breakdown Structure (WBS)

![Work Breakdown Structure](https://github.com/nonsonoalessio/CalcolatriceGroup02_ingSw/blob/main/docs/projectPlanning/wbs.png?raw=true)

# Diagramma di Gantt

_Consulta la [risorsa originale](https://github.com/users/nonsonoalessio/projects/3/views/1)._

![Diagramma di Gantt.](https://github.com/nonsonoalessio/CalcolatriceGroup02_ingSw/blob/main/docs/projectPlanning/GanttsChart.jpg)

# Analisi dei rischi

Il progetto non presenta particolari rischi legati all'aspetto economico.

Il principale fattore di insuccesso del progetto è legato al tempo a disposizione per la realizzazione dello stesso, qualora lo scheduling delle attività non dovesse essere gestito in maniera ottimale. La strategia per limitare il fattore di rischio "tempo" adottata si basa sui punti seguenti:
1. distribuire i task in modo uniforme tra i vari membri del gruppo, in modo da dividere equamente il carico di lavoro complessivo;
2. attribuire a ciascun task un tempo realistico per il suo svolgimento;
3. massimizzare, ove possibile, lo sfruttamento del parallelismo per lo svolgimento dei task.

Inoltre, si è considerata come altamente probabile l'evenienza per la quale si potrà essere impossibilitati a far avanzare il progetto per cause di forza maggiore. Il gruppo ha previsto di contrastare gli aspetti negativi della descritta evenienza fissando, per ciascuna fase prevista dal modello di sviluppo adottato, ciascuna _soft deadline_ almeno il giorno successivo rispetto alla previsione iniziale.

# Allocazione delle risorse

La principale risorsa impiegata è il tempo dei componenti del gruppo; non vi è la necessità di allocare ulteriori risorse, quali costi, spazi di lavoro, costi di licenze software etc. (utilizzando piattaforme gratuite e preferendo tecniche di "remote working" quando non vi è la possibilità di incontrarsi di persona).

Il gruppo intende utilizzare le ore residue del corso per portare a termine il progetto, impegnandosi a lavorare anche in orari al di fuori del corso stesso, per non meno di 25 ore settimanali.

---

# Revisione 1: project planning

Durante la realizzazione del progetto, si è reso necessario modificare il planning proposto all'inizio a causa di ritardi nella fase di Analisi dei requisiti e la produzione della documentazione necessaria per avviare lo svolgimento del progetto.

Nello specifico, i cambiamenti adottati sono stati i seguenti:
- *eliminazione della fase di _Maintenence_*: si preferisce realizzare un applicativo, da subito, correttamente funzionante e privo di bug a scapito di alcuni caratteristiche (su tutte, l'aspetto grafico minimalistico ed essenziale), insistendo maggiormente sulla fase di test di ciascun componente; migliorie agli aspetti a cui viene attribuita secondaria importanza verranno applicate solo nel caso in cui vi sia la possibilità, comunque successivamente ad aver realizzato un applicativo correttamente funzionante e adeguatamente testato;
- *espansione della fase di _Integration & system testing_*: a causa di una stima eccessivamente ottimistica sul tempo richiesto per realizzare l'interfaccia grafica, in aggiunta alla rimodulazione dei componenti da realizzare, rende necessario e possibile espandere la durata della fase di integrazione dei componenti, dopo aver realizzato l'interfaccia grafica, con una nuova data di scadenza, più realistica, fissata al 15/12/2023, che vedrà termine con il rilascio del file eseguibile; inoltre, anche la fase di system testing viene espansa, con la realizzazione di test manualmente eseguiti sull'interfaccia grafica;
- *soppressione della produzione per un'interfaccia da riga di comando*: si sceglie di non realizzare detta interfaccia, in modo da concentrare la forza lavoro sull'interfaccia grafica e sul miglioramento dell'affidabilità generale del sistema che si realizza. Tale decisione si rende neccessaria a causa della carenza di tempo e viene avallata da un'interfaccia che risulterebbe, nel complesso, di difficile usabilità per l'_end user_ (in quanto terribilmente _error-prone_, con una inutile complicazione relativamente all'implementazione). Si procede con una revisione della documentazione, eliminando tutti i riferimenti all'interfaccia da riga di comando nella documentazione, con una conseguente revisione della documentazione prodotta.

Si allega il nuovo diagramma di Gantt che adotta le modifiche appena descritte; la risorsa è consultabile anche nella sezione "Projects" del repository.

![Nuovo Diagramma di Gantt.](https://github.com/nonsonoalessio/CalcolatriceGroup02_ingSw/blob/main/docs/projectPlanning/NewGanttsChart.jpg)  