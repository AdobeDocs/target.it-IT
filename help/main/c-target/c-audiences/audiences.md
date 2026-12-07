---
keywords: pubblico;regole del pubblico;creare un pubblico;creazione di pubblico;targeting del pubblico;rapporti sul pubblico;report sul pubblico;segmento;parametri di profilo personalizzati;definizione del pubblico;elenco di tipi di pubblico;audience
description: Scopri come utilizzare i tipi di pubblico in [!DNL Adobe Target].
title: Come si utilizza l’elenco del pubblico?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 7af7f101-f550-4fdc-bcd9-90e4107b0415
TQID: https://experienceleague.adobe.com/nILXQc8jdwte7CL1S0v7NDmyeh72N8yeI-gwBP2wz8g
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1022'
ht-degree: 10%
---
# Introduzione all’elenco Tipi di pubblico {#get-started-audiences-list}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come funzionano i tipi di pubblico in [!DNL Adobe Target], come utilizzare l&#39;elenco **[!UICONTROL Tipi di pubblico]** e come visualizzare le definizioni e l&#39;utilizzo dei tipi di pubblico.

>[!ENDSHADEBOX]

I tipi di pubblico in [!DNL Adobe Target] determinano chi visualizzerà il contenuto e le esperienze in un&#39;attività di destinazione. I tipi di pubblico sono utilizzati in tutte le situazioni in cui è disponibile il targeting. Quando esegui il targeting di un’attività, sono disponibili le seguenti opzioni:

* Select è un pubblico riutilizzabile dall&#39;elenco **[!UICONTROL Tipi di pubblico]**.
* [Crea un pubblico specifico per l&#39;attività](/help/main/c-target/creating-activity-only-audience.md) e impostalo come destinazione.
* [Combina più tipi di pubblico](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) per creare un pubblico ad hoc.

I dati del pubblico raccolti da [!DNL Adobe Analytics] possono essere utilizzati anche per il targeting e la personalizzazione in tempo reale in [!DNL Target] e in altre applicazioni [!DNL Adobe Experience Cloud]. Per ulteriori informazioni, consulta [Tipi di pubblico di Experience Cloud](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=it).

Esistono due tipi di pubblico in [!DNL Target]:

* **Tipi di pubblico di destinazione**: distribuisci contenuti diversi a diversi tipi di visitatori.
* **Tipi di pubblico per reportistica**: determina in che modo diversi tipi di visitatori rispondono allo stesso contenuto, in modo da poter analizzare i risultati dei test.

In [!DNL Target] è possibile configurare i tipi di pubblico per la generazione di rapporti solo se [!DNL Target] è l&#39;origine per la generazione di rapporti. Se [Adobe Analytics è l&#39;origine per la generazione di rapporti](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), i tipi di pubblico per la generazione di rapporti devono essere configurati in [!DNL Analytics].

È inoltre possibile eseguire il targeting di parametri di profilo personalizzati e parametri `user.`. Durante la creazione di un pubblico, trascina gli attributi da utilizzare per il targeting dell’attività nella finestra di Audience Builder. Se l&#39;attributo desiderato non viene visualizzato, significa che non è stato attivato da una mbox. Sono disponibili altri parametri mbox personalizzati nellʼelenco a discesa **[!UICONTROL Parametri personalizzati]**.

## Utilizzare l’elenco Tipi di pubblico {#use-list}

Per accedere all&#39;elenco **[!UICONTROL Tipi di pubblico]**, fai clic su **[!UICONTROL Tipi di pubblico]** nella barra dei menu superiore.

![[!UICONTROL Tipi di pubblico] elenco](assets/audiences_list.png)

L&#39;elenco **[!UICONTROL Tipi di pubblico]** contiene i tipi di pubblico che possono essere utilizzati nelle attività. Utilizzala per creare, modificare, duplicare, copiare o combinare i tipi di pubblico. È possibile modificare qualsiasi pubblico, inclusi quelli creati con l&#39;API [!DNL Adobe Target] o il server [[!DNL Adobe Target] MCP](/help/main/c-integrating-target-with-mac/mcp/target-mcp.md). L’elenco mostra anche l’origine in cui è stato creato il pubblico:

* [!DNL Adobe Target]
* API [!DNL Adobe Target]
* Server MCP [!DNL Adobe Target]
* [!DNL Adobe Target Classic]
* [!DNL Experience Cloud]
* [!DNL Adobe Experience Platform]

  >[!NOTE]
  >
  >L&#39;origine [!DNL Adobe Experience Platform] è disponibile per tutti i clienti [!DNL Target] che utilizzano [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=it){target=_blank}. I tipi di pubblico disponibili da [!DNL Adobe Experience Platform] possono essere utilizzati così come sono o [combinati con tipi di pubblico esistenti](/help/main/c-target/combining-multiple-audiences.md).
  >
  >Gli utenti devono avere lo stato **[!UICONTROL Approvatore]** o superiore in [!DNL Target] per configurare le schede [!DNL Target] **[!UICONTROL Destinazioni]** in AEP/RTCDP ([!DNL Real-time Customer Data Platform]).
  >
  >Per ulteriori informazioni, vedere [Utilizzare i tipi di pubblico di Adobe Experience Platform](#aep).

I tipi di pubblico predefiniti, ad esempio **[!UICONTROL Nuovi visitatori]** e **[!UICONTROL Visitatori di ritorno]**, non possono essere rinominati.

Quando si lavora con tipi di pubblico creati originariamente in [!DNL Experience Cloud] o [!DNL Adobe Experience Platform], [!DNL Target] visualizza un avviso se un&#39;attività fa riferimento a un pubblico che è stato successivamente eliminato in [!DNL Experience Cloud] o [!DNL Adobe Experience Platform]:

* Un&#39;icona di avviso viene visualizzata sia nell&#39;elenco **[!UICONTROL Pubblico]** che nel selettore del pubblico. Una descrizione comandi nell&#39;interfaccia utente di [!DNL Target] indica inoltre che il pubblico è stato eliminato in [!DNL Experience Cloud] o [!DNL Adobe Experience Platform].
* Viene visualizzato un messaggio di avviso quando si tenta di combinare più tipi di pubblico con un pubblico eliminato o di salvare un’attività che fa riferimento a un pubblico eliminato.

## Trovare tipi di pubblico nell’elenco {#find}

Utilizza le seguenti opzioni per individuare un pubblico nell&#39;elenco **[!UICONTROL Tipi di pubblico]**:

* **Filtro:** Utilizzare il pulsante **[!UICONTROL Filtri]** per filtrare l&#39;elenco in base all&#39;origine: [!DNL Adobe Target], [!DNL Adobe Target Classic], [!DNL Experience Cloud] e [!DNL Adobe Experience Platform].

  ![Opzione Filtri nell&#39;elenco [!UICONTROL Tipi di pubblico]](assets/filters.png)

* **Cerca:** Utilizza la casella **[!UICONTROL Cerca tipi di pubblico]** per eseguire ricerche nell&#39;elenco. Cerca una parte qualsiasi di un nome di pubblico o racchiudi una stringa specifica tra virgolette.
* **Ordinamento:** Fare clic sull&#39;intestazione di colonna per ordinare l&#39;elenco in base al nome del pubblico o alla data dell&#39;ultima modifica, quindi selezionare l&#39;ordine crescente o decrescente.

## Utilizzare Collaboratore dall’elenco Tipi di pubblico {#coworker}

Se la tua organizzazione ha accesso a [!DNL Coworker], l&#39;elenco **[!UICONTROL Tipi di pubblico]** fornisce un menu **[!UICONTROL Chiedi al collaboratore]** accanto a ogni pubblico creato in [!DNL Target]. Il menu non è disponibile per i tipi di pubblico importati, per i tipi di pubblico per sola attività o per il selettore dei tipi di pubblico di un’attività.

![Menu Collaboratore per elenco tipi di pubblico](assets/audience_coworker.png){zoomable="yes"}

Scegliere uno dei seguenti elementi per aprire [!DNL Coworker] con una domanda sul pubblico:

* **[!UICONTROL Spiega le regole del pubblico]**: [!DNL Coworker] spiega le regole del pubblico in un linguaggio semplice.
* **[!UICONTROL Crea una copia migliorata]**: chiedi a [!DNL Coworker] di creare un nuovo pubblico in base a quello selezionato, con i miglioramenti suggeriti. Questo elemento è disponibile solo se è possibile modificare e duplicare i tipi di pubblico.
* **[!UICONTROL Trova tipi di pubblico duplicati o sovrapposti]**: chiedi a [!DNL Coworker] di confrontare le regole del pubblico con gli altri tipi di pubblico nella libreria e di consigliare se unirli, mantenerli o eliminarli.
* **[!UICONTROL Controlla dove viene utilizzato questo pubblico]**: chiedi a [!DNL Coworker] di elencare le attività che lo utilizzano e di contrassegnare le attività live che verrebbero influenzate da una modifica al pubblico.
* **[!UICONTROL Chiedi al tuo collega informazioni su questo pubblico]**: apri [!DNL Coworker] con il pubblico come contesto, quindi fai la tua domanda.

Per ulteriori informazioni, consulta [Competenze come collaboratore per Adobe Target](/help/main/c-intro/coworker-skills.md).

## Visualizzare le definizioni del pubblico {#section_11B9C4A777E14D36BA1E925021945780}

I dettagli della definizione del pubblico possono essere visualizzati in una scheda a comparsa in varie posizioni nell&#39;interfaccia utente di [!DNL Target] senza aprire il pubblico. Questa funzionalità si applica ai tipi di pubblico creati in [!DNL Target Standard/Premium] e ai tipi di pubblico importati da [!DNL Target Classic] o creati con l&#39;API.

Ad esempio, per accedere alla scheda di definizione del pubblico seguente fai clic sull&#39;icona **[!UICONTROL Visualizza dettagli]** per il pubblico desiderato:

![Attività > Definizione pubblico](assets/audience_definition_list.png)

Per accedere alla scheda di definizione del pubblico seguente, fai clic sull&#39;icona **[!UICONTROL Visualizza dettagli]** nella pagina **[!UICONTROL Panoramica]** di un&#39;attività:

![Attività > Definizione pubblico](assets/view-details-activity-overview.png)

La scheda di definizione del pubblico mostra il tipo, la sorgente e gli attributi del pubblico. Fai clic su **[!UICONTROL Visualizza dettagli completi]** per visualizzare altre attività che fanno riferimento a tale pubblico, se applicabile. Nella pagina **[!UICONTROL Panoramica]** di un&#39;attività, fai clic su **[!UICONTROL Utilizzo pubblico]**.

Le informazioni sull’utilizzo del pubblico consentono di evitare un impatto accidentale su altre attività durante la modifica dei tipi di pubblico. Le informazioni includono **[!UICONTROL Attività live]**, **[!UICONTROL Attività inattive]**, **[!UICONTROL Attività archiviate]** e **[!UICONTROL Attività di sincronizzazione]**. Questa funzione è disponibile per tutti i tipi di pubblico (pubblico della libreria e [pubblico per sola attività](/help/main/c-target/creating-activity-only-audience.md#activity-only-audience)).

Se un pubblico è [combinato con un altro pubblico](/help/main/c-target/combining-multiple-audiences.md) e il pubblico combinato viene utilizzato per creare un&#39;attività, le informazioni di utilizzo per entrambi i tipi di pubblico elencano l&#39;attività appena creata.

<!--
The following audience definition card is for an audience imported from the Adobe Experience Cloud. In this instance, the audience was imported from Adobe Audience Manager (AAM).

![Usage tab on Audience Definition card](assets/audience_definition_mc.png)

The following details are available for these imported audience types:

| Audience Type | Details |
|--- |--- |
|Mobile audience|Marketing Name, Vendor, and Model.<br>The `matches | does not match` operator displays instead of `equals | does not equal`<br>![Imported Mobile Audience](/help/main/c-target/c-audiences/assets/imported_mobile_audience.png).|
|Visitor-behavior audience|**user.categoryAffinity:** `categoryAffinity` with `FAVORITE` parameter.<br>![Imported Category Affinity](/help/main/c-target/c-audiences/assets/imported_category_affinity.png)<br>**Monitoring:** Monitoring service equals true.<br>**No Monitoring Service:** Monitoring service equals false.<br>![Imported Monitoring](/help/main/c-target/c-audiences/assets/imported_monitoring.png)|
|Audiences using the NOT operator|**Single Rule:** Target displays the audience in the format `[All Visitor AND [NOT [rule]`. Single NOT rule displays with AND with `AllVisitor` audience.<br>![Imported Not Audience](/help/main/c-target/c-audiences/assets/imported_not_audience.png)|

Keep the following points in mind as you work with imported audiences:

* Expression target audiences are no longer supported in Target Standard/Premium. 
* Target Standard/Premium does not support some deprecated audiences or has improved operators for ease of use. Because of this, the definition of an imported audience, although working as per definition, does not mean that same is now available for creation in the Standard/Premium interface. For example, Social Audiences are visible with their rules but Target Standard/Premium does not allow social audiences to be created.
-->

## Utilizzo dei tipi di pubblico da [!DNL Adobe Experience Platform] {#aep}

I tipi di pubblico creati in [!DNL Adobe Experience Platform] forniscono dati più completi sui clienti per una personalizzazione di maggiore impatto. Per ulteriori informazioni, vedere [Utilizzare i tipi di pubblico di [!DNL Adobe Experience Platform]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#aep).

## Video di formazione {#training-video}

+++ Utilizzo del pubblico

Questo video include informazioni sull’utilizzo dei tipi di pubblico:

* Spiegazione del termine “pubblico”
* Spiegazione dei due modi in cui il pubblico viene utilizzato per lʼottimizzazione
* Trovare un pubblico nellʼelenco Tipi di pubblico
* Indirizzare unʼattività a un pubblico
* Utilizzare i tipi di pubblico per la reportistica passiva in un’attività

>[!VIDEO](https://video.tv.adobe.com/v/36328?captions=ita)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-audiences.md}}
