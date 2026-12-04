---
keywords: kit di benvenuto;kit di benvenuto target;intro;introduzione;guida introduttiva
description: Leggi i suggerimenti del nostro gruppo di esperti sull'utilizzo di Adobe [!DNL Target] come parte delle tue attività di test e personalizzazione.
title: 'Capitolo 4: Suggerimenti per l’utilizzo di Target'
feature: Overview
role: User, Admin
level: Beginner, Intermediate
exl-id: 86437ad1-83ea-4670-b503-6c3c1fff0c16
TQID: 'https://experienceleague.adobe.com/c7wWYsy-0l8BCAlmPxtqthYjD1R6CiCsHEBrTYCjOR0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: ff2b9b37-92e0-45fc-b853-379d44c08c89
    internal-label: Audience segmentation
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2881'
ht-degree: 11%
---

# Capitolo 4: Suggerimenti per l’utilizzo di Target {#welcome-kit-4}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri 22 suggerimenti per ottenere più valore da [!DNL Target], dall&#39;utilizzo dei dati dei visitatori e dei tipi di pubblico alla progettazione di test e all&#39;ottimizzazione per dispositivi mobili.

>[!ENDSHADEBOX]

In base al lavoro con molti utenti [!DNL Target], questo capitolo riepiloga i modi per ottenere più valore da [!DNL Target]. Non tutte queste idee sono immediatamente applicabili, quindi tieni a portata di mano questo elenco: man mano che l&#39;esperienza cresce e il programma matura, questi suggerimenti aiutano a ottenere di più con [!DNL Target].

## Dati e pubblico

I seguenti suggerimenti spiegano come approfondire la personalizzazione arricchendo i dati dei visitatori e creando tipi di pubblico migliori.

+++ Approfondisci la personalizzazione incrementando il profilo del visitatore con dati aggiuntivi

Personalization con dati [!DNL Target] funziona in modo predefinito. Personalizzare in modo più approfondito è possibile aggiungendo altri dati. Il profilo può essere potenziato con dati storici da [!DNL Adobe Analytics] e dati in tempo reale da [!DNL Adobe Audience Manager]. Attributi del cliente, una funzionalità all&#39;interno del servizio core Persone in [!DNL Adobe Experience Cloud], inserisce in [!DNL Target] anche dati CRM, dati dei partner di seconde parti e dati acquistati di terze parti.

Ad esempio, i dati di acquisto da un sistema POS possono essere associati a un profilo visitatore. Per farlo, crea un file CSV con un massimo di 200 variabili offline e caricalo direttamente in [!DNL Adobe Experience Cloud] tramite un caricamento di file, oppure usa l&#39;FTP per ospitare il file e pianificare aggiornamenti regolari. Una volta inseriti gli attributi del cliente in [!DNL Adobe Experience Cloud], è possibile eseguirne il mapping a [!DNL Experience Cloud] soluzioni come [!DNL Adobe Analytics] e [!DNL Target], dove sono disponibili per l&#39;analisi, il test e la personalizzazione.

Per istruzioni dettagliate, consulta [Attributi personalizzati](https://experienceleague.adobe.com/docs/target/using/audiences/visitor-profiles/working-with-customer-attributes.html?lang=it).

**Buono a sapersi:** [!DNL Target] è una piattaforma aperta e agnostica che funziona bene con tecnologie diverse, quindi i dati CRM o acquistati possono essere aggiunti in molti modi diversi. Ciò consente di scegliere il metodo più adatto all’organizzazione.

Per ulteriori informazioni, vedere [Metodi per immettere i dati in Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=it){target=_blank}.

+++

+++ Personalizzare in modo più avanzato combinando i tipi di pubblico di Target con altri tipi di pubblico di Adobe Experience Cloud

La fusione dei tipi di pubblico che vivono in diverse soluzioni [!DNL Adobe Experience Cloud] offre una comprensione molto più ampia dei clienti e la possibilità di personalizzare in modo più approfondito. Ad esempio, anche se [!DNL Target] fornisce dati sul pubblico in tempo reale, [!DNL Adobe Analytics] fornisce dati sullo storico del pubblico. La combinazione dei due può aiutare a identificare quando il comportamento di un cliente è coerente e quando ci potrebbe essere l’opportunità di agire su un nuovo comportamento. A questo scopo, fai clic sul menu a discesa accanto a **[!UICONTROL Tutti i visitatori]** durante la creazione di un&#39;attività, seleziona le caselle di controllo di un massimo di venti tipi di pubblico, fai clic su **[!UICONTROL Combina più tipi di pubblico]** e fai clic su **[!UICONTROL Salva]**.

Per istruzioni dettagliate, consulta [Combinazione di più tipi di pubblico](/help/main/c-target/combining-multiple-audiences.md).

**Buono a sapersi:** [!DNL Adobe Audience Manager] tipi di pubblico sono disponibili automaticamente in [!DNL Target]. La condivisione del pubblico [!DNL Adobe Analytics] richiede una configurazione manuale: seleziona la casella di controllo con etichetta **[!UICONTROL Imposta questo pubblico come Experience Cloud]** durante il processo di creazione del pubblico in [!DNL Analytics]. Quindi, da [!DNL Target], fai clic su **[!UICONTROL Importa tipi di pubblico di Experience Cloud]**.

+++

+++ Esportare dati da Target da utilizzare con strumenti di terze parti

Con i token di risposta, gli amministratori possono estrarre i dati da [!DNL Target] e in strumenti di terze parti. Può essere utile aggiungere dati [!DNL Target] ai dati raccolti in uno strumento di sondaggio. Ad esempio, se un sondaggio mostra che un campione di una popolazione ha assegnato un punteggio di esperienza pari a &quot;9&quot; a un&#39;altra ha assegnato un punteggio di esperienza pari a &quot;4&quot;, i dati di [!DNL Target] mostrano chi ha visto l&#39;esperienza A e chi ha visto l&#39;esperienza B. I token di risposta possono anche esportare i dati di [!DNL Target] in un data warehouse interno. A questo scopo, fai clic su **[!UICONTROL Amministrazione]**, quindi attiva il pulsante accanto al token di risposta desiderato. Quindi, crea un’attività. I dati sono quindi pronti per essere trasferiti al fornitore di terze parti. Gli strumenti di debug verificano che [!DNL Target] stia esportando i dati.

Per istruzioni dettagliate, consulta [Token di risposta](/help/main/administrating-target/response-tokens.md).

**Suggerimento utile:** prima che un amministratore possa attivare un token di risposta associato a una terza parte, uno sviluppatore deve impostare una partnership con tale società di terze parti.

**Eseguire prima questa operazione:** Verificare che sia utilizzata la versione 1.1 o successiva di at.js. Con una versione precedente, i token di risposta sono visibili, ma at.js non può utilizzarli.

+++

+++ Crea tipi di pubblico da queste variabili chiave per aumentare il valore di un’attività

Quando crei tipi di pubblico per il targeting o il test di promozioni e offerte, considera innanzitutto queste variabili:

* **Comportamento:** modelli di visita del sito e modelli di acquisto
* **Referrer:** siti e campagne di riferimento
* **Temporale:** ore del giorno, giorni della settimana e fattori stagionali
* **Offline:** modelli di visita e acquisto presso negozi fisici
* **Ambiente:** paese di origine, sistema operativo e tipo di browser

+++

## Configurazione dell’amministrazione e dell’attività

I seguenti suggerimenti descrivono l’accesso degli utenti, le opzioni di configurazione dell’attività e il controllo qualità.

+++ Concedi agli utenti il livello di accesso necessario per svolgere il loro lavoro

[!DNL Target Premium] consente agli amministratori di controllare il livello di accesso assegnato ai diversi team interni ed esterni, in modo da poter lavorare con i dati dell&#39;organizzazione mantenendo al contempo la sicurezza.

Per ulteriori informazioni, consulta [Autorizzazioni per gli utenti Enterprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).

**Suggerimento utile:** quando si aggiungono utenti, se il nome di un membro del team non è stato aggiunto in precedenza all&#39;organizzazione, ad esempio nel caso di un dipendente di un&#39;agenzia di terze parti, l&#39;immissione del proprio indirizzo e-mail e della relativa password attiva un invito e-mail a partecipare all&#39;area di lavoro di un team.

In [!DNL Target Standard], è ancora possibile assegnare [tre livelli di accesso](/help/main/administrating-target/c-user-management/c-user-management/user-management.md), con ruoli di sola lettura, editor e approvatore.

+++

+++ Scopri le prestazioni di un’offerta in un percorso di clienti testandola su ogni pagina del percorso

Il test di un’offerta, ad esempio la spedizione gratuita, su ogni pagina di un percorso di clienti mostra le prestazioni dell’offerta durante un percorso che si svolge su più pagine di un sito web.

Per istruzioni dettagliate, consulta [Attività multipagina](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md).

**Suggerimento utile:** la modifica dell&#39;URL dopo la specifica di un intervallo di pagine reimposta l&#39;esperienza, pertanto le varianti specificate non verranno più visualizzate. Quando l&#39;URL deve essere modificato, ridefinisci l&#39;esperienza.

+++

+++ Sottoponi a test un’offerta con tipi di pubblico diversi per scoprire se i tipi di pubblico hanno preferenze diverse

Con le versioni di Experience Cloud, un test può essere eseguito con varianti per un numero illimitato di tipi di pubblico. Ad esempio, un banner pubblicitario che offre la spedizione gratuita può utilizzare immagini e variazioni di valuta per i clienti negli Stati Uniti, nel Regno Unito e negli Stati Uniti senza eseguire test per tre tipi di pubblico diversi.

Per istruzioni dettagliate, consulta [Più tipi di pubblico per esperienze in un test A/B](/help/main/c-activities/t-test-ab/t-test-create-ab/target-experience-to-multiple-audiences.md).

+++

+++ Risparmia tempo replicando esperienze di attività su pagine simili

Una variante creata in una pagina web, ad esempio un nuovo colore del pulsante, può essere applicata automaticamente a tutte le pagine che condividono lo stesso modello. È possibile specificare le pagine oppure applicare le varianti a tutte le pagine simili del sito web.

Per istruzioni dettagliate, consulta [Includere la stessa esperienza in pagine simili](/help/main/c-experiences/c-visual-experience-composer/temtest.md).

+++

+++ Riduci il disordine nella Libreria tipi di pubblico creando tipi di pubblico una tantum

Quando si esegue il targeting di un segmento per il quale è noto che non viene eseguito nuovamente il targeting, ad esempio clienti interessati da un evento meteo imprevisto, un pubblico per un utilizzo una tantum consente di svolgere il lavoro senza aggiungere confusione alla Libreria tipi di pubblico. In questo modo è più facile trovare tipi di pubblico da utilizzare più volte.

Per istruzioni dettagliate, consulta [Creare un pubblico per sola attività](/help/main/c-target/creating-activity-only-audience.md).

**Funzionalità altamente richiesta:** è stata richiesta la possibilità di evitare che i tipi di pubblico a uso singolo vengano salvati automaticamente nella Libreria tipi di pubblico. Non devono più eliminare manualmente i tipi di pubblico per mantenere organizzate le loro librerie.

+++

+++ Esecuzione più rapida di test semplici non sottoponendoli al processo di controllo qualità standard

L’attesa di settimane per un’attività pronta per il completamento del processo di controllo qualità standard rallenta il test. La maggior parte delle attività può essere sottoposta a test di controllo qualità passando alcuni collegamenti di controllo qualità ai colleghi per provarle su vari browser. Gli sforzi che modificano radicalmente la funzione del sito hanno molto probabilmente bisogno di più test di controllo qualità, ma dovrebbero esserci meno attività di questo tipo e molto più attività di base. L&#39;aggiunta di migliori controlli sui diritti in modo che meno persone possano spingere le cose completamente in diretta aggiunge anche limiti significativi e rende possibile realizzare ciò che è necessario senza sacrificare velocità ed efficienza. Un’altra opzione consiste nel designare una risorsa IT per fornire una supervisione tempestiva del processo di controllo qualità.

Per istruzioni dettagliate, vedere [Controllo qualità attività](/help/main/c-activities/c-activity-qa/activity-qa.md).

+++

## Progettazione dei test e traffico

I seguenti suggerimenti descrivono dove eseguire il test, quanto complesso deve essere un test e dove nel funnel eseguire il test.

+++ Esegui test su pagine con traffico elevato in modo che raggiungano la significatività statistica più rapidamente

Molti esperti di marketing lanciano programmi di ottimizzazione per la segmentazione del pubblico e il targeting senza verificare se i livelli di traffico e i tipi di pubblico rappresentati forniscono risultati significativi entro il periodo di tempo di test per i loro obiettivi di ottimizzazione e conversione. Per evitare questo errore comune, determina in anticipo quanto segue:

* Il numero di visitatori univoci giornalieri della pagina
* Tasso di conversione della pagina
* Per quanto tempo si prevede che il test venga eseguito prima che possa essere chiamato completato

**Suggerimento utile:** Utilizza [!DNL Adobe Target] [Il calcolatore delle dimensioni del campione](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6) per determinare le dimensioni del campione necessarie per il successo del test.

+++

+++ Progetta test più semplici per assicurarti che possano essere creati e implementati

Dopo aver preso in considerazione tutti gli aspetti del progetto di test, un piano può diventare molto complesso. In base a dove si trova l’azienda con i test e alla capacità del gruppo di progettare, codificare, eseguire e analizzare i risultati, determina se il test sembra troppo ambizioso. In caso affermativo, riducine la portata e la complessità. È meglio iniziare in piccolo che non eseguire affatto il test, perché un incremento di impatto non può essere fornito se il test non viene mai avviato. È importante bilanciare le aspirazioni del team con le realtà delle risorse e delle capacità.

+++

+++ Suddividere test complessi in attività di test più piccole per renderli raggiungibili

Invece di sviluppare un unico test di grandi dimensioni con variabili multiple e sviluppo complesso, sviluppa una serie di test più piccoli e meno complessi con variabili minime. Questo consente di comprendere meglio le prestazioni dei test in base a variabili specifiche. Riduce inoltre i problemi tecnici che si presentano con lo sviluppo di progetti più grandi.

![Illustrazione della suddivisione di test complessi](/help/main/c-intro/assets/break-complex-tasks.png)

+++

+++ Massimizzare l’impatto del test effettuando test più vicini alla fine del funnel di conversione

Il test eseguito il più vicino possibile alla pagina in cui i visitatori fanno clic su Acquisto completo, Invia applicazione o in altro modo completa una conversione tende a fornire i risultati più incisivi. I visitatori che raggiungono la fine del funnel sono più qualificati, hanno investito più tempo e sono pronti per l’acquisto, pertanto testare le informazioni sulle loro preferenze e azioni può aiutare a realizzare cambiamenti redditizi. Le pagine del percorso di acquisto sono fondamentali per i tassi di conversione, pertanto i test condotti su tali pagine devono essere socializzati con le principali parti interessate prima di essere implementati.

![Illustrazione del funnel di conversione](/help/main/c-intro/assets/conversion-funnel.png)

+++

## Risultati, iterazione e comunicazione

I seguenti suggerimenti descrivono come agire sui risultati dei test e come condividerli.

+++ Aggiorna costantemente i test per apportare miglioramenti iterativi

Se l’ipotesi non si è rivelata vera, pensa a come migliorare il test. Anche se nessuna delle esperienze testate ha avuto risultati migliori, l’esperimento non è stato una perdita di tempo. Un test di successo non significa sempre un aumento dei ricavi o delle conversioni. Se il test ha sostenuto l&#39;ipotesi, il lavoro è sulla strada per sviluppare una teoria generale. Anche quando c&#39;è un chiaro risultato di vittoria, non fermarti lì. Troppo spesso, gli esperti di marketing sottopongono a test una volta e poi basano i risultati senza comprendere cosa ha portato al successo. Piuttosto, pianificare l’iterazione di quei risultati per capire perché il favorito era in testa. Questo porta a informazioni più approfondite per le campagne future.

+++

+++ Confrontare test e attività di personalizzazione per idee per migliorare il targeting

Confrontare le prestazioni di conversione di diversi tipi di pubblico all’interno di diversi test in posizioni diverse può aiutare a focalizzare l’attenzione e a perfezionare la strategia di ottimizzazione di un’azienda. I confronti tra test identificano quali tipi di pubblico sono più importanti da testare, quali dovrebbero ricevere esperienze mirate e quali tipi di esperienze hanno più probabilità di suscitare una risposta.

Ad esempio, un cliente di servizi finanziari ha condotto una campagna promozionale per una carta di credito che coinvolgeva incentivi per eventi sportivi professionali. Mediante test multivariati fattoriali parziali delle pagine di destinazione, il cliente è stato in grado di bilanciare in modo ottimale la messaggistica sui benefici della carta di credito con incentivi sportivi per indirizzare tipi di pubblico distinti dalla sua base di clienti. Questo approccio ha permesso all’azienda di sfruttare e massimizzare la conversione durante una finestra sensibile al tempo che circonda un importante evento sportivo.

+++

+++ Rendi i test utili avviandoli solo se i dati possono essere utilizzati

Un test è inutile senza chiarezza su come agire sui dati. Ciò include la conoscenza della metrica di successo chiave, cosa deve accadere per spingere un vincitore, come seguire i risultati dei test e cosa fare con le informazioni sul pubblico. Per un test rapido e di successo, ogni gruppo coinvolto nel test (sviluppatori, creativi, specialisti di test e altri) deve essere consapevole del suo ruolo prima dei lanci del test.

+++

+++ Prima di lanciare un test, assicurati che l’azienda supporti la spinta del vincitore

Le organizzazioni di ottimizzazione di successo credono nel concetto di test e comprendono che le opinioni professionali su quale esperienza vincerà un test non sempre si dimostrano vere. Determinano il vincitore in base a una solida base di dati e sono desiderosi e disposti a trasmettere in diretta l’esperienza vincente dopo che i risultati sono stati raggiunti, anche se non è in linea con le aspettative o sembra illogico.

Ad esempio, un cliente dei servizi sanitari di Adobe ha recentemente dimostrato il valore dei test mostrando che un banner eroe che il team aveva considerato sicuro di riuscire ha avuto un impatto negativo sulla conversione. Se un’organizzazione non ha ancora adottato completamente i test, è consigliabile eseguire prima test di ambito più semplici e più piccoli in modo che le modifiche dai risultati dei test possano essere apportate in modo incrementale.

+++

+++ Annuncerà l’avvio di un test per evitare problemi quando il sito cambia

Uno dei vantaggi della configurazione delle attività per l’utilizzo dei parametri di controllo qualità è la possibilità di condividere i collegamenti con tutti gli utenti del team. In questo modo più persone sono consapevoli dell’attività e si assicurano di non presumere che il sito non funzioni correttamente quando incontrano una variante di test.

Al termine dei test, la comunicazione dei lanci delle campagne, dei risultati dei test e in particolare delle lezioni apprese crea consapevolezza e interesse nei risultati dei test. Condividere i risultati con tutti nell’organizzazione evita anche di ripetere un’ipotesi, educa tutti su ciò che funziona e li aiuta fondamentalmente a sfidare le proprie idee su ciò che funziona in base ai risultati. È consigliabile preparare un modello da utilizzare ogni volta per condividere i risultati e gli insegnamenti chiave. Quindi prendi in considerazione la creazione di un libro condivisibile o un deck Microsoft PowerPoint che acquisisce cumulativamente questi insegnamenti.

+++

## Dispositivi mobili

I seguenti suggerimenti descrivono le attività mobili, la ricerca e le campagne.

+++ Accedi alla funzionalità mobile per creare attività mobili più innovative

Le esperienze degli utenti di tablet e smartphone devono concentrarsi sui controlli basati sul tocco come interazione principale del visitatore, anziché sui clic del mouse e sui controlli da tastiera. Sfrutta i controlli dello schermo mobile, tra cui scorrimento del dito, tocco, trascinamento, pizzico e zoom. Utilizza pulsanti semplici e di grandi dimensioni per designare le interazioni e la navigazione, ad esempio un grande carrello o un pulsante di riproduzione video. Durante la progettazione per il retail mobile, incorpora una visualizzazione di prodotto avanzata ottimizzata per il tipo di dispositivo. Cerca sempre possibili opportunità per potenziare l’esperienza utente con grandi visualizzatori incorporati o funzioni di zoom e panning interattivi a schermo intero, rotazione a 360 gradi e funzionalità video ottimizzate.

+++

+++ Aiutare i visitatori con dispositivi mobili a trovare ciò che desiderano ottimizzando la ricerca mobile

Gli utenti di dispositivi mobili hanno un intento elevato. La maggior parte di loro utilizza la ricerca prima di fare qualsiasi altra cosa sui siti di m-commerce, il che rende cruciale l’ottimizzazione della ricerca nei siti mobili. Per migliorare l’ottimizzazione SEO (Search Engine Optimization) per dispositivi mobili, utilizza espliciti suggerimenti di navigazione per una navigazione facile. Puoi anche implementare le funzioni di suggerimento automatico e correzione automatica nelle caselle di input di ricerca per risolvere il problema della digitazione per dispositivi mobili. Fornisci risultati di ricerca convincenti e pertinenti, ottimizzati per le dimensioni e la posizione dello schermo.

+++

+++ Raggiungi meglio il pubblico di dispositivi mobili utilizzando il targeting in base all’ora del giorno per le campagne mobile SEM (Search Engine Marketing)

La suddivisione giornaliera delle campagne sui dispositivi mobili in segmenti diversi nel corso della giornata aiuta a capire come e quando raggiungere il pubblico e come gestire meglio la spesa pubblicitaria giornaliera.

Molti addetti al marketing commettono l’errore di non riuscire ad allocare abbastanza budget per acquisire i share of voice nelle ore in cui l’utilizzo di particolari dispositivi è più pesante, il che comporta la rinuncia a molti ricavi e lead.

Ad esempio, l’utilizzo del tablet ha solitamente picchi nelle ore serali e molti utenti navigano mentre guardano la televisione. Al contrario, gli utenti di smartphone solitamente accedono al contenuto in movimento. I tempi di conversione dei picchi variano anche a seconda del settore, pertanto è importante capire quando è più probabile che i clienti unici di un’azienda agiscano.

+++

## Nota bene

Prima di passare al [Capitolo 5: ispirazione per attività di test e personalizzazione](/help/main/c-intro/target-welcome-kit-5.md), è opportuno considerare le seguenti idee.

### Essere intenzionali durante la creazione di test

* Controlla il flusso con percorsi oculari intenzionali focalizzati sui punti di conversione.
* Utilizza l’immobile per avvantaggiarti.
* Utilizza lo stato attivo sull’immagine in modo che le immagini funzionino per il test e non siano decorazioni.
* Riduci l&#39;ingombro, l&#39;attrito e la sfocatura con una copia semplificata.
* Includere chiamate all’azione efficaci quando l’utente deve intervenire.
* Se possibile, aggiungi credibilità tramite i contenuti generati dagli utenti.

### Semplificare il sito web

* Non fare leggere ai clienti. Non lo faranno.
* Facilita la scansione del contenuto.
* Utilizza blocchi di copia puntati.
* Assicurati che la copia segua un processo di pensiero chiaro e sequenziale.

### Utilizzare inviti all’azione efficaci (CTA)

* Considera la prospettiva del cliente.
* Utilizza un linguaggio orientato alle azioni.
* Considera la motivazione della conversione.
* Risolvi il risultato della conversione.
* Assicurati che i CTA siano visualizzati.

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-4.md}}
