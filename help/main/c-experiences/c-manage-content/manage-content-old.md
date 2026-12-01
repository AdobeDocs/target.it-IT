---
keywords: contenuto;risorse;gestione contenuto;offerte;gestione risorse;inserire modalità selezione;modalità di selezione
description: Scopri come gestire le offerte di codice e immagini utilizzando la libreria Offerte di Adobe Target.
title: Come posso gestire le offerte di codice e immagini?
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '471'
ht-degree: 16%
---
# Offerte

Utilizza la libreria [!UICONTROL Offerte] in [!DNL Adobe Target] per gestire il contenuto delle offerte basate su codice e immagini.

1. Fai clic su **[!UICONTROL Offerte]** per aprire la libreria.

   La libreria contiene le offerte che sono state impostate tramite [!DNL Target Standard/Premium], [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] (AMS) e API. Le offerte create in [!DNL Target Classic] o altre soluzioni sono modificabili in [!DNL Target Standard/Premium].

   La pagina [!UICONTROL Offerte] presenta due schede sul lato destro: [!UICONTROL Offerte codice] e [!UICONTROL Offerte immagine] che consentono di visualizzare le offerte per tipo.

   ![Pagina Offerte contenente le schede Offerte codice e Offerte immagine](/help/main/c-experiences/c-manage-content/assets/offers-page.png)

1. (Facoltativo) Fai clic sull&#39;elenco a discesa **[!UICONTROL Tipo]** per filtrare le offerte per tipo (Offerta HTML, [Frammenti di esperienza](/help/main/c-experiences/c-manage-content/aem-experience-fragments.md), [Offerta di reindirizzamento](/help/main/c-experiences/c-manage-content/offer-redirect.md), [Offerta remota](/help/main/c-experiences/c-manage-content/about-remote-offers.md), [Offerte JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md) e [Cartelle](/help/main/c-experiences/c-manage-content/create-content-folder.md)).

   ![immagine_filtro offerte](assets/offers_filter.png)

1. (Facoltativo) Fai clic sull&#39;elenco a discesa **[!UICONTROL Source]** per filtrare le offerte per origine (Adobe Target, Adobe Target Classic e Adobe Experience Manager).

1. (Facoltativo) Esegui altre attività passando il mouse sull&#39;offerta o sulla cartella desiderata nella scheda [!UICONTROL Offerte codice] e facendo clic sull&#39;icona desiderata.

   ![Opzioni offerte codice](assets/offer-picker-large.png)

   Le opzioni includono:

   * Visualizza (per ulteriori informazioni, vedi [Visualizzazione delle definizioni delle offerte](#section_6B059DD121434E6292CAB393507D010E) di seguito.)
   * Modifica
   * Copia
   * Sposta (ad esempio, per spostare uno o più elementi in una cartella, fai clic sull&#39;icona **[!UICONTROL Sposta]** per l&#39;elemento desiderato, fai clic sulla cartella desiderata, quindi fai clic su **[!UICONTROL Rilascia]**.)
   * Elimina

   A seconda delle autorizzazioni, è possibile che non vengano visualizzate le icone per tutte le opzioni. Ad esempio, un utente con autorizzazioni [!UICONTROL Osservatore] non dispone dei diritti per utilizzare l&#39;opzione [!UICONTROL Copia].

   Per informazioni dettagliate sulle attività che è possibile eseguire su offerte e cartelle, vedi [Operazioni con il contenuto della libreria di risorse](/help/main/c-experiences/c-manage-content/assets-working.md).

1. (Facoltativo) Esegui altre attività passando il mouse sull&#39;offerta o sulla cartella di immagine desiderata nella scheda [!UICONTROL Offerte immagine] e facendo clic sull&#39;icona desiderata.

   ![Opzioni offerte immagini](/help/main/c-experiences/c-manage-content/assets/image-offers-icons.png)

   Le opzioni includono:

   * Seleziona
   * Scarica
   * View Properties (Visualizza proprietà)
   * Modifica
   * Annota
   * Copia

   Per informazioni dettagliate sulle attività che è possibile eseguire su offerte e cartelle, vedi [Operazioni con il contenuto della libreria di risorse](/help/main/c-experiences/c-manage-content/assets-working.md).

   >[!NOTE]
   >
   >Le offerte di immagini non fanno parte del modello [Autorizzazioni utente Enterprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).


## Visualizzazione delle definizioni delle offerte {#section_6B059DD121434E6292CAB393507D010E}

Puoi visualizzare i dettagli della definizione dell&#39;offerta in una scheda a comparsa nella libreria [!UICONTROL Offerte] senza aprire l&#39;offerta.

Ad esempio, per accedere alla scheda di definizione dell’offerta seguente per un’offerta HTML, fai clic sull’icona delle informazioni:

![immagine html della scheda offerta](assets/offer-card-html-new.png)

Sono disponibili le seguenti informazioni:

* Nome
* ID offerta
* Tipo
* Ultima modifica

Fai clic sul collegamento [!UICONTROL Visualizza dettagli completi] per visualizzare il contenuto dell&#39;offerta e le attività che fanno riferimento a un&#39;offerta codice. In questo modo puoi evitare un impatto su altre attività mentre modifichi le offerte. Le informazioni includono [!UICONTROL Attività live] e [!UICONTROL Attività inattive].

Le informazioni disponibili su ogni scheda variano a seconda del tipo di offerta: Offerta HTML, [Frammenti di esperienza](/help/main/c-experiences/c-manage-content/aem-experience-fragments.md), [Offerta di reindirizzamento](/help/main/c-experiences/c-manage-content/offer-redirect.md), [Offerta remota](/help/main/c-experiences/c-manage-content/about-remote-offers.md) o [Offerte JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md).

La funzionalità dettagli offerta non è applicabile alle offerte di immagini.

<!--

## Training video: The Content Repository ![Overview badge](/help/main/assets/overview.png)

This video includes information about managing offers.

* Connection between the [Experience Cloud Asset Library](https://experienceleague.adobe.com/docs/core-services/interface/assets/creative-cloud.html) and the Target Content Library 
* Custom HTML Offers 
* Custom HTML Offer in the [!UICONTROL Visual Experience Composer]

>[!VIDEO](https://video.tv.adobe.com/v/3507958?captions=ita)

-->
