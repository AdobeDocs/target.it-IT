---
keywords: libreria di contenuti;risorsa;annota;copia;elimina risorsa;scarica risorsa;modifica contenuto;condividi scheda;visualizza proprietà contenuto
description: Scopri quali attività sono disponibili nelle offerte codice, nelle offerte immagine e nelle cartelle nella libreria [!UICONTROL Offerte] di [!DNL Adobe Target].
title: Utilizzare i contenuti della libreria
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: 2668ba68-29c8-4c3f-bebc-ba62760a8a61
TQID: 'https://experienceleague.adobe.com/xETbt9jN1zca-gyeKLFVxPvcYEQVBJn-N1zoimiDJko'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 465cefb71c06567cdb9d1ec005f14704a5ecac20
workflow-type: tm+mt
source-wordcount: '1028'
ht-degree: 2%
---

# Utilizzare i contenuti della libreria {#work-with-offers}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri quali attività sono disponibili nelle offerte codice, nelle offerte immagine e nelle cartelle nella libreria **[!UICONTROL Offerte]** di [!DNL Adobe Target].

>[!ENDSHADEBOX]

Le offerte di codice, le offerte di immagini e le relative cartelle sono gestite nella libreria **[!UICONTROL Offerte]** di [!DNL Adobe Target]. Le attività disponibili includono l’annotazione, la copia, l’eliminazione, il download, la modifica, la condivisione e la visualizzazione delle proprietà.

## Accedere alla libreria delle offerte

La libreria dà accesso a ogni offerta di codice e di immagine, in modo che possano essere organizzate e mantenute.

1. Fai clic su **[!UICONTROL Offerte]** > **[!UICONTROL Offerte codice]** o **[!UICONTROL Offerte immagine]**.

   Per informazioni sulla ricerca nella libreria **[!UICONTROL Offerte]**, vedere [Ricerca e filtro contenuto](/help/main/c-experiences/c-manage-content/filter-and-search-content.md).

1. (Condizionale) Per le offerte di immagini, per passare dalla **[!UICONTROL Vista a schede]** alla **[!UICONTROL Vista a elenco]**, fai clic sull&#39;icona **[!UICONTROL Vista a schede]** (![Icona Vista a schede](/help/main/assets/icons/ViewCard.svg) ) o sull&#39;icona **[!UICONTROL Vista a elenco]** ( ![Icona Vista a elenco](/help/main/assets/icons/ViewList.svg) ) nell&#39;angolo superiore destro della libreria.

Le azioni disponibili sono descritte in [Opzioni offerte codice](#code-offers-options) e [Opzioni offerte immagine](#image-offers-options).

## [!UICONTROL Offerte codice] opzioni {#code-offers-options}

Nella pagina **[!UICONTROL Offerte codice]**, le azioni di un&#39;offerta o di una cartella sono disponibili tramite l&#39;icona **[!UICONTROL Informazioni rapide]** ( ![Icona Informazioni rapide](/help/main/assets/icons/InfoOutline.svg) ) o l&#39;icona **[!UICONTROL Altre azioni]** ( ![Icona Altre azioni](/help/main/assets/icons/MoreSmallList.svg) ) accanto all&#39;elemento.

* **Informazioni**: l&#39;icona **[!UICONTROL Informazioni rapide]** visualizza le informazioni dell&#39;offerta e il relativo collegamento **[!UICONTROL Visualizza dettagli completi]** visualizza gli attributi dell&#39;offerta e l&#39;utilizzo dell&#39;attività. Consulta [Informazioni rapide](/help/main/c-experiences/c-manage-content/manage-content.md#section_6B059DD121434E6292CAB393507D010E).
* **[!UICONTROL Modifica]**: fai clic sull&#39;icona **[!UICONTROL Altre azioni]** > **[!UICONTROL Modifica]** per modificare la cartella o l&#39;offerta.
* **[!UICONTROL Copia]**: fai clic sull&#39;icona **[!UICONTROL Altre azioni]** > **[!UICONTROL Copia]** per copiare l&#39;offerta. Una copia modificata diventa una nuova offerta simile.
* **[!UICONTROL Elimina]**: fai clic sull&#39;icona **[!UICONTROL Altre azioni]** > **[!UICONTROL Elimina]** per eliminare l&#39;offerta o la cartella. Consulta [Considerazioni durante l&#39;eliminazione degli elementi](#delete).
* **[!UICONTROL Sposta]**: fare clic sull&#39;icona **[!UICONTROL Altre azioni]** > **[!UICONTROL Sposta]**, passare alla destinazione dell&#39;offerta o della cartella, quindi fare clic su **[!UICONTROL Sposta]**. Ad esempio, se si spostano una o più cartelle in un&#39;altra cartella, vengono create delle sottocartelle.

## Utilizzare Collaboratore dalla libreria delle offerte di codice {#coworker}

Se hai accesso a [!DNL Coworker] con la tua organizzazione, la pagina **[!UICONTROL Offerte codice]** fornisce un menu **[!UICONTROL Chiedi al collega]** accanto a ogni offerta. Il menu non è disponibile nel selettore delle offerte di un&#39;attività, nella pagina **[!UICONTROL Offerte immagine]** o per [!DNL Visual] e [!DNL Offer Decisions] offerte.

![Menu Collaboratore per elenco offerte](assets/offers_coworker.png){zoomable="yes"}

Scegliere uno dei seguenti elementi per aprire [!DNL Coworker] con una domanda sull&#39;offerta:

* **[!UICONTROL Verifica la presenza di errori in questa offerta]**: chiedi a [!DNL Coworker] di spiegare cosa mostrano i visitatori e di verificare se l&#39;offerta contiene HTML non funzionante o JSON non valido, collegamenti mancanti e token di personalizzazione non risolti. Questo elemento è disponibile per le offerte HTML e JSON, incluse le offerte AEM.
* **[!UICONTROL Scrivi varianti test A/B]**: [!DNL Coworker] scrivi tre varianti dell&#39;offerta per un test A/B, ciascuna con un&#39;ipotesi. Questo elemento è disponibile per le offerte HTML e JSON, ad eccezione delle offerte AEM.
* **[!UICONTROL Personalizza per i miei tipi di pubblico]**: chiedi a [!DNL Coworker] di suggerire i tre tipi di pubblico che meglio si adattano all&#39;offerta e di scrivere una versione dell&#39;offerta per ciascuno di essi. Questo elemento è disponibile per le offerte HTML e JSON, ad eccezione delle offerte AEM.
* **[!UICONTROL Copia in un&#39;altra area di lavoro]**: [!DNL Coworker] copia l&#39;offerta in un&#39;altra area di lavoro in cui puoi modificarla. Questo elemento è disponibile solo se è possibile modificare l’offerta e un’altra area di lavoro e non per le offerte di AEM.
* **[!UICONTROL Controlla dove viene utilizzata questa offerta]**: chiedi a [!DNL Coworker] di elencare le attività ed esperienze che utilizzano l&#39;offerta e di segnalare le attività live che verrebbero influenzate da una modifica all&#39;offerta.
* **[!UICONTROL Chiedi al tuo collega informazioni su questa offerta]**: apri [!DNL Coworker] con l&#39;offerta come contesto, quindi fai la tua domanda.

Per ulteriori informazioni sulle abilità disponibili, vedi [Abilità dei collaboratori per Adobe Target](/help/main/c-intro/coworker-skills.md).

## [!UICONTROL Offerte immagine] opzioni {#image-offers-options}

Nella pagina **[!UICONTROL Offerte immagine]**, un&#39;offerta o una cartella viene selezionata facendo clic sulla relativa miniatura sul lato sinistro della colonna **[!UICONTROL Titolo]**. L’azione viene quindi selezionata per tale elemento.

* **Cartelle**: le azioni seguenti si applicano a una o più cartelle selezionate:

  * **[!UICONTROL Scarica]**: scarica la cartella e il relativo contenuto.
  * **[!UICONTROL Copia]**: copia la cartella e il relativo contenuto.
  * **[!UICONTROL Sposta]**: fare clic sull&#39;icona **[!UICONTROL Sposta]**, mantenere il nome della cartella o rinominarla, fare clic su **[!UICONTROL Seleziona destinazione]** per selezionare la destinazione della cartella, quindi fare clic su **[!UICONTROL Sposta]**.
  * **[!UICONTROL Elimina]**: elimina la cartella. Consulta [Considerazioni durante l&#39;eliminazione degli elementi](#delete).

* **Offerte**: le azioni seguenti si applicano a una o più offerte immagini selezionate:

  * **[!UICONTROL Condividi]**: condivide l&#39;offerta di immagine con persone o gruppi dell&#39;organizzazione.
  * **[!UICONTROL Scarica]**: scarica l&#39;offerta immagine o la cartella e il relativo contenuto.
  * **[!UICONTROL Visualizza proprietà]**: visualizza le proprietà dell&#39;elemento. Le schede **[!UICONTROL Base]** e **[!UICONTROL Avanzate]** contengono tutte le informazioni disponibili. Le proprietà possono essere modificate e completate con metadati, stato della pubblicazione e dati di licenza.
  * **[!UICONTROL Modifica]**: modifica la cartella o l&#39;offerta.
  * **[!UICONTROL Annota]**: aggiunge una nota alla risorsa. Fai clic sulla risorsa, seleziona l’area da annotare, quindi digita la nota.
  * **[!UICONTROL Copia]**: copia l&#39;offerta. Una copia modificata diventa una nuova offerta simile.
  * **[!UICONTROL Sposta]**: fare clic sull&#39;icona **[!UICONTROL Sposta]**, passare alla destinazione dell&#39;offerta o della cartella, quindi fare clic su **[!UICONTROL Sposta]**. Ad esempio, se si spostano una o più cartelle in un&#39;altra cartella, vengono create delle sottocartelle.
  * **[!UICONTROL Elimina]**: elimina l&#39;offerta. Consulta [Considerazioni durante l&#39;eliminazione degli elementi](#delete).

## Considerazioni durante l’eliminazione di elementi {#delete}

I punti seguenti si applicano quando le offerte e le cartelle vengono eliminate. Per i passaggi, consulta [Eliminare offerte o cartelle di immagini](/help/main/c-experiences/c-manage-content/assets-upload.md#delete-image-offers).

* È possibile eliminare un’intera cartella con un numero qualsiasi di risorse e sottocartelle. Questa funzionalità è disponibile nell&#39;interfaccia utente di [!DNL Target] e nell&#39;interfaccia utente di [!DNL Adobe Experience Cloud Assets].
* Quando si elimina una cartella con un numero elevato di immagini, il processo in background può richiedere diversi minuti prima che l’interfaccia si aggiorni e mostri lo stato finale. Il tempo dipende dal numero di immagini, non dalle loro dimensioni: una stima valida è dieci minuti per 2.000 immagini. Altri lavori possono continuare nel frattempo e lo stato finale può essere controllato in un secondo momento per verificare l’eliminazione.
* Le cartelle non vuote nella libreria **[!UICONTROL Offerte immagine]** possono essere eliminate. Quando in un’attività non viene fatto riferimento a alcuna immagine nella cartella, l’intera cartella e il relativo contenuto vengono eliminati. Quando in un&#39;attività si fa riferimento ad alcune immagini nella cartella, vengono eliminate tutte le immagini senza riferimenti e vengono mantenute le immagini di riferimento e le cartelle che le contengono.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-assets-working.md}}
