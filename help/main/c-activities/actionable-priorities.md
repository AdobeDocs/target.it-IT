---
keywords: attività;priorità actionable;segnali;Collaboratore;a rischio;decisione pronta;tendenza a vincitore;test candidati;pulizia
description: Scopri come utilizzare le priorità utilizzabili in Adobe Target per trovare i test A/B, le posizioni e i tipi di pubblico che richiedono una decisione o un’azione e come diagnosticarli con Collaboratore.
title: Priorità utilizzabili
feature: Activities
role: User
level: Beginner
source-git-commit: 1380dfccf4f09fe66e5ff00072d43a6cc24cf69f
workflow-type: tm+mt
source-wordcount: '1803'
ht-degree: 0%
---
# Priorità utilizzabili {#actionable-priorities}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come utilizzare le **[!UICONTROL Priorità fruibili]** per rivedere i segnali generati da [!DNL Adobe Target] sui test live, le posizioni e i tipi di pubblico e come diagnosticarli con Coworker.

>[!ENDSHADEBOX]

La funzionalità **[!UICONTROL Actionable priority]** centralizza le situazioni nell&#39;account [!DNL Target] che richiedono una decisione o un&#39;azione, eliminando la necessità di rivedere ogni attività singolarmente. Ogni giorno [!DNL Target] analizza i dati del tuo account e genera un segnale per ogni situazione rilevata. Ogni segnale viene visualizzato come una scheda che descrive la situazione e consiglia il passaggio successivo.

Per accedere a questo menu, seleziona **[!UICONTROL Attività]** > **[!UICONTROL Priorità utilizzabili]**.

![](assets/actionable-priorities-1.png)

## [!UICONTROL Richiede attenzione]

La scheda **[!UICONTROL Richiedi attenzione]** ti consente di monitorare i test live senza rivedere ogni rapporto. Due situazioni costano conversioni o traffico. Quando un test ha già un’esperienza vincente ma continua a dividere il traffico, parte dei visitatori continua a vedere le esperienze che si convertono di meno. Quando un test riceve troppo poco traffico per il numero di esperienze, potrebbe non raggiungere mai un risultato conclusivo e il traffico che riceve non porta alcun apprendimento. Questa scheda identifica questi test, in modo da poter eseguire il rollout dell’esperienza vincente, regolare il test o modificarne l’allocazione del traffico.

![](assets/actionable-priorities-2.png)

Ciascuna prova dal vivo è valutata in base ai seguenti segnali:

* [Decisione pronta](#decision-ready) per un test con esperienza vincente.
* [Tendenza al vincitore](#trending-to-winner) per un test con esperienza principale che si avvicina alla soglia di affidabilità.
* [A rischio](#at-risk) per un test che probabilmente non produrrà un risultato conclusivo.

Ciascuna prova riceve al massimo uno di questi segnali.

I segnali di questa scheda si applicano solo ai seguenti test A/B:

* Test A/B manuali attivi, attivati per la prima volta almeno 14 giorni fa e che non hanno una data di fine o una data di fine in futuro.
* Test che utilizzano il metodo statistico standard [!DNL Target]. Sono esclusi i test che utilizzano la generazione di rapporti bayesiani.
* Test con una metrica di obiettivo di conversione o di ricavo.
* I test che utilizzano [[!DNL Analytics for Target] (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) come origine per la generazione di rapporti vengono valutati sui dati [!DNL Analytics].
* I test che utilizzano [[!DNL Customer Journey Analytics]](../c-integrating-target-with-mac/cja/target-reporting-in-cja.md) come origine per la generazione di rapporti vengono valutati in base ai dati di [!DNL Customer Journey Analytics].

Un’esperienza viene confrontata con il controllo solo dopo aver ricevuto almeno 1.000 visitatori.

### [!UICONTROL Decisione pronta]

![](assets/actionable-priorities-3.png)

Questo segnale indica che un test ha un’esperienza vincente. Uno sfidante è considerato vincitore quando soddisfa le seguenti condizioni:

* Le prestazioni del controllo sulla metrica dell’obiettivo sono superiori di almeno l’1%.
* Raggiunge un livello di fiducia di almeno il 95%. Questa soglia aumenta con il numero di esperienze confrontate, ad esempio al 97,5% per un test con tre esperienze.
* La sua affidabilità è rimasta pari o superiore alla soglia degli ultimi due controlli settimanali.
* Il test ha raggiunto la dimensione campione di un test pianificato correttamente.

Finché il test continua a dividere il traffico, i visitatori che si convertirebbero meglio nell’esperienza vincente vengono indirizzati ad altre esperienze. L’azione consigliata consiste nel distribuire l’esperienza vincente a tutto il traffico per garantire il miglioramento. Se invece interrompi il test, i visitatori visualizzano il contenuto predefinito, che potrebbe essere diverso dall’esperienza di controllo.

Ogni scheda mostra l’affidabilità raggiunta dall’esperienza vincente e l’azione consigliata. Il valore **[!UICONTROL Incremento]** indica le prestazioni migliori dell&#39;esperienza vincente rispetto al controllo, come percentuale del valore del controllo.

Per preparare il rollout dell&#39;esperienza vincente con Coworker, seleziona **[!UICONTROL Pianifica il rollout con Coworker]** sulla scheda.

Il segnale non è ancora generato nei seguenti casi:

* L’affidabilità supera la soglia, ma il test non ha raggiunto la dimensione del campione pianificata.
* L’affidabilità ha superato la soglia solo durante la settimana corrente e il test dispone di dati per almeno due settimane.
* L&#39;affidabilità è scesa sotto la soglia.

In questi casi, il segnale viene generato durante una successiva esecuzione giornaliera, una volta che la condizione è soddisfatta.

### [!UICONTROL A rischio]

![](assets/actionable-priorities-4.png)

Questo segnale indica che è improbabile che un test produca un risultato conclusivo con la configurazione corrente. Un test è considerato a rischio nei seguenti casi:

* Il controllo ha meno di 1.000 visitatori.
* Nessuna esperienza ha raggiunto un’affidabilità dell’80% e il controllo non ha ancora conversioni o richiederebbe più di 90 giorni per raggiungere la significatività.

Per questo segnale vengono valutati solo i test con una metrica di obiettivo di conversione.

Le azioni consigliate consistono nell’aumentare l’allocazione del traffico per il test, rimuovere le esperienze in modo che il traffico si concentri su un numero minore di esperienze, se il test ne ha tre o più, o rivedere l’ambito del test con il relativo proprietario. Quando il test non riceve visitatori, verifica che la posizione, il pubblico e la pianificazione corrispondano al traffico live.

Ogni scheda visualizza il nome dell’attività, il tempo trascorso dal rilevamento del segnale, il motivo per cui il test è a rischio e l’azione consigliata. Per analizzare il test con [Collaboratore](/help/main/c-intro/coworker-skills.md), seleziona **[!UICONTROL Esegui diagnosi con Collaboratore]** sulla scheda.

### [!UICONTROL Destinatario]

![](assets/actionable-priorities-5.png)

Questo segnale indica che un test ha un’esperienza leader promettente, ma che il suo risultato non è ancora conclusivo. Un test è tendenzialmente vincente quando soddisfa le seguenti condizioni:

* L’esperienza principale supera di almeno l’1% le prestazioni del controllo.
* La sua affidabilità è di almeno l&#39;80%, ma al di sotto della soglia necessaria per identificare un vincitore. Questa soglia è del 95% per un test con due esperienze e aumenta con il numero di esperienze.
* Nelle ultime quattro settimane la sua fiducia si è mantenuta entro 5 punti percentuali.
* Il test non ha ancora raggiunto il numero di visitatori necessario, ma può raggiungerlo entro 90 giorni.

L&#39;azione consigliata consiste nel passare all&#39;attività [[!UICONTROL Allocazione automatica]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), che indirizza più traffico all&#39;esperienza principale durante il completamento del test. Questo interruttore aumenta le conversioni durante il resto del test, ma non produce un risultato più rapido. Conserva il test A/B manuale se il tuo obiettivo è classificare tutte le esperienze o ottenere un risultato statisticamente significativo.

Ogni scheda mostra il nome dell’attività, il tempo trascorso dal rilevamento del segnale e l’esperienza principale, che non è ancora conclusiva. Puoi anche controllare l&#39;attuale **[!UICONTROL Affidabilità]** dell&#39;esperienza principale. Per rivedere il test con Coworker, seleziona **[!UICONTROL Verifica con Coworker]** sulla scheda.

## [!UICONTROL Candidati test]

La scheda **[!UICONTROL Candidati al test]** identifica le opportunità per avviare il test o la personalizzazione dei contenuti. Le posizioni occupate che non vengono utilizzate da alcuna attività e le funzionalità a pagamento che il tuo account non utilizza rappresentano il traffico e il valore che il programma di ottimizzazione non riesce ancora ad acquisire. In questa scheda sono elencate queste opportunità, in modo da poter decidere dove creare l’attività successiva.

La scheda contiene i seguenti segnali:

* [Test candidato](#test-candidate) per una posizione che riceve traffico significativo, ma che nessuna attività utilizza.
* [Personalizzazione inutilizzata](#unused-personalization) per un account che ha diritto alle funzionalità di personalizzazione, ma non le utilizza.

![](assets/actionable-priorities-6.png)

### [!UICONTROL Candidato di prova]

Questo segnale indica che una posizione riceve un traffico significativo, ma che nessuna attività lo utilizza, pertanto questo traffico non è mai stato testato. Una posizione viene elencata quando soddisfa le seguenti condizioni:

* Negli ultimi 90 giorni ha ricevuto in media almeno 10.000 richieste al giorno.
* Riceve ancora traffico, con almeno una richiesta negli ultimi 14 giorni.
* Non viene utilizzato da alcuna attività, se non da attività terminate o archiviate.

Le mbox globali e le mbox il cui nome contiene termini come flag, funzione, configurazione, tracciamento o parametro sono escluse in quanto non vengono utilizzate per distribuire il contenuto.

L’azione consigliata consiste nel creare un test in questa posizione. Un test su una posizione che già riceve il traffico è il modo più economico per capire quale contenuto converte meglio.

Ogni scheda mostra il nome della posizione, il tempo trascorso dal rilevamento del segnale e il numero di richieste ricevute dalla posizione negli ultimi 90 giorni. Puoi controllare il **[!UICONTROL traffico]** medio della posizione, in richieste al giorno. Per progettare un test con Coworker, seleziona **[!UICONTROL Design test con Coworker]** sulla scheda.

### [!UICONTROL Personalizzazione inutilizzata]

Questo segnale indica che il tuo account ha diritto sia a [!DNL Automated Personalization] che a [!DNL Recommendations], ma non ha attività di entrambi i tipi, se non quelle eliminate. Le attività inattive, terminate e archiviate vengono prese in considerazione, pertanto una singola attività [!DNL Recommendations] o [!DNL Automated Personalization] che non è stata eliminata impedisce questo segnale. Il tuo account riceve al massimo un segnale di questo tipo.

L’azione consigliata consiste nel creare un’attività di entrambi i tipi, in modo che le funzionalità incluse nel diritto producano risultati.

La scheda mostra il tempo trascorso dal rilevamento del segnale e indica che il tuo account non utilizza le funzioni di personalizzazione a cui ha diritto. Per esplorare le opzioni di personalizzazione con Coworker, seleziona **[!UICONTROL Esplora con Coworker]** nella scheda.

## [!UICONTROL Pulizia]

La scheda **[!UICONTROL Pulizia]** identifica gli elementi che è possibile rimuovere o riutilizzare. Questi elementi non richiedono un’azione immediata. Il banner **[!UICONTROL Da pulire]** nella parte superiore della scheda riepiloga gli elementi rilevati e la sezione sotto il banner indica il numero di tipi di pubblico non utilizzati.

![](assets/actionable-priorities-7.png)

In questa tabella dei tipi di pubblico non utilizzati sono elencati i tipi di pubblico [!DNL Target] che soddisfano le seguenti condizioni:

* Il pubblico è stato creato e modificato più di 60 giorni fa.
* Nessuna attività utilizza il pubblico, direttamente o all’interno di un pubblico combinato, oltre alle attività terminate o archiviate.

I tipi di pubblico che non possono essere eliminati dall&#39;interfaccia [!DNL Target], ad esempio quelli di [!DNL Adobe Experience Platform] o [!DNL Audience Manager], sono esclusi. L’elenco mostra i 20 tipi di pubblico che sono rimasti invariati più a lungo, pertanto potrebbero esistere altri tipi di pubblico non utilizzati.

Per ogni pubblico, l’elenco mostra le seguenti informazioni:

* **[!UICONTROL Data creazione]**
* **[!UICONTROL Data ultima modifica]**
* **[!UICONTROL Giorni dalla modifica]**: il numero di giorni dall&#39;ultima modifica al pubblico. Questo valore non indica quando un’attività ha utilizzato per l’ultima volta il pubblico.

La rimozione dei tipi di pubblico non utilizzati facilita la navigazione nella libreria dei tipi di pubblico. In alternativa, puoi riutilizzare un pubblico in un nuovo test. Select il nome di un pubblico per aprirlo, quindi riutilizzare il [pubblico](/help/main/c-target/c-audiences/audiences.md) in un&#39;attività o eliminarlo. Rivedi ogni pubblico singolarmente prima di eliminarlo ed evita di eliminare i tipi di pubblico in blocco. Per esaminare l&#39;elenco con Collaboratore, selezionare **[!UICONTROL Rivedi con Collaboratore]**.

## Nota bene

* I segnali vengono aggiornati una volta al giorno. Ogni esecuzione sostituisce i segnali del giorno precedente.

* I segnali si applicano all&#39;intero account.

* Ogni tipo di segnale visualizza un massimo di 20 elementi. Quando vengono rilevati più segnali, vengono mantenuti i seguenti elementi:

  * **[!UICONTROL Decisione pronta]**: i test con l&#39;incremento più alto.
  * **[!UICONTROL Con tendenza al vincitore]** e **[!UICONTROL A rischio]**: i test con il traffico giornaliero più elevato per esperienza.
  * **[!UICONTROL Candidato test]**: le posizioni con il maggior numero di richieste giornaliere.
  * **[!UICONTROL Tipi di pubblico inutilizzati]**: i tipi di pubblico che sono rimasti invariati più a lungo.

* Se l&#39;accesso è limitato a aree di lavoro specifiche, vengono visualizzati solo i segnali di tali aree di lavoro, oltre ai segnali di posizione e account.
