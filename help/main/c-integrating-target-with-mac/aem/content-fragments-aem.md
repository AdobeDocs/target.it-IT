---
keywords: esperienza;json;aem;adobe experience manager;esportare in adobe target;frammenti di contenuto;frammenti;CF;cf;headless;personalizzazione;sperimentazione
description: Scopri come utilizzare [!DNL Adobe Experience Manager] [!UICONTROL Frammenti di contenuto] nelle attività [!DNL Adobe Target].
title: AEM [!UICONTROL Frammenti di contenuto]
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 2057d9fe-c0f9-41d5-82e1-529db9ef7ca5
TQID: https://experienceleague.adobe.com/tb500kFSZoR3czs10Gs3EIOWEX2ybnd7tSWwDmWSMWQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '661'
ht-degree: 13%
---
# AEM [!UICONTROL Frammenti di contenuto] {#aem-content-fragments}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come impostare [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL Frammenti di contenuto]** e come utilizzarli nelle attività di [!DNL Target].

>[!ENDSHADEBOX]

I **[!UICONTROL Frammenti di contenuto]** (CF) creati in [!DNL Adobe Experience Manager] (AEM) possono essere utilizzati nelle attività [!DNL Target] per facilitare la personalizzazione e la sperimentazione headless.

Per i tipi di attività e i compositori che supportano **[!UICONTROL Frammenti di esperienza]** e **[!UICONTROL Frammenti di contenuto]** e per ulteriori informazioni sui due tipi di frammenti, consulta [Panoramica sui frammenti di esperienza e sui frammenti di contenuto di AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability).

## Requisiti {#requirements}

Questa funzione richiede un account cliente [!DNL Adobe Experience Manager as a Cloud Service], quindi è necessario utilizzare [[!DNL AEM] as a Cloud Service](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html?lang=it){target=_blank}. Il rappresentante dell’account può contribuire a garantire il rispetto dei requisiti per utilizzare questa funzione.

Contatta l&#39;[Assistenza clienti Adobe Target](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) per abilitare l&#39;integrazione e ottenere i dettagli di autenticazione.

## Configura [!UICONTROL Frammenti di contenuto] in [!DNL AEM] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

Per esportare **[!UICONTROL Frammenti di contenuto]** da utilizzare nelle attività [!DNL Target], è necessario eseguire alcuni passaggi preliminari in [!DNL AEM]. Nella documentazione seguente sono descritti:

| Attività | Documentazione |
|---|---|
| Esportazione di **[!UICONTROL frammenti di contenuto]** in [!DNL Target] | [Esportazione di frammenti di contenuto in Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/integrations/content-fragments-target.html?lang=it){target=_blank} |
| Progettazione, creazione, cura e pubblicazione di **[!UICONTROL frammenti di contenuto]** | [[!UICONTROL Frammenti di contenuto]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/content-fragments.html?lang=it){target=_blank} e [Utilizzo dei frammenti di contenuto](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/administering/content-fragments/content-fragments.html?lang=it){target=_blank} |

## Usa [!UICONTROL Frammenti di contenuto] in [!DNL Target] attività {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

Dopo aver eseguito le attività precedenti, il **[!UICONTROL frammento di contenuto]** viene visualizzato nella pagina **[!UICONTROL Offerte]** in [!DNL Target].

### Comportamento di importazione {#import-behavior}

I punti seguenti descrivono come **[!UICONTROL i frammenti di contenuto]** vengono importati in [!DNL Target]:

* [!DNL Target] cerca attualmente **[!UICONTROL Frammenti di contenuto]** da importare ogni dieci minuti. Il **[!UICONTROL frammento di contenuto]** importato dovrebbe essere disponibile tra [!DNL Target] entro dieci minuti, ma questo intervallo di tempo dovrebbe accorciarsi in futuro.
* Il **[!UICONTROL frammento di contenuto]** è importato in [!DNL Target] come offerta JSON. La versione &quot;primaria&quot; del **[!UICONTROL frammento di contenuto]** rimane in [!DNL AEM]. Impossibile modificare il **[!UICONTROL frammento di contenuto]** in [!DNL Target].
* Impossibile creare **[!UICONTROL frammenti di contenuto]** con [!DNL Adobe I/O]. Crea **[!UICONTROL frammenti di contenuto]** con AEM, come descritto in precedenza.
* Se il **[!UICONTROL frammento di contenuto]** è aggiornato in AEM, deve essere pubblicato ed esportato di nuovo in [!DNL Target] in modo che [!DNL Target] possa utilizzare le modifiche più recenti.

### Visualizzare i frammenti di contenuto in Target {#view-fragments}

L&#39;elenco delle offerte può essere filtrato e cercato da **[!UICONTROL XFs]**, **[!UICONTROL XFs]** JSON e **[!UICONTROL Frammenti di contenuto]** per distinguere i diversi tipi di offerta esportati in [!DNL Target].

![Filtrare per tipi di frammento di contenuto: HTML o JSON nell’interfaccia di Target](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

Per visualizzare ulteriori informazioni su un **[!UICONTROL frammento di contenuto]**, passa il puntatore del mouse su di esso nell&#39;elenco, quindi fai clic sull&#39;icona **[!UICONTROL Visualizza]** ![Informazioni](/help/main/assets/icons/InfoOutline.svg). Le informazioni includono **[!UICONTROL Nome]**, **[!UICONTROL Tipo]**, **[!UICONTROL ID offerta]**, **[!UICONTROL Percorso offerta]** e le ultime modifiche. Fai clic su **[!UICONTROL Visualizza dettagli completi]** per visualizzare le attività che fanno riferimento a questa offerta.

### Consumare frammenti di contenuto nelle attività {#consume-fragments}

**[!UICONTROL I frammenti di contenuto]** possono essere utilizzati in [!DNL Target] attività utilizzando solo il [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md). *non possono* essere utilizzati nelle attività [!DNL Target] tramite il **[!UICONTROL Compositore esperienza visivo]** (VEC), perché **[!UICONTROL i frammenti di contenuto]** sono esportati come JSON in [!DNL Target] e non possono essere utilizzati nelle attività create tramite il [VEC](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md).

>[!TIP]
>
>Utilizza l&#39;intelligenza artificiale, l&#39;apprendimento automatico e i consigli con **[!UICONTROL frammenti di contenuto]**:
>
>* Per utilizzare completamente la funzionalità di IA e ML [!DNL Target], selezionare [Allocazione automatica](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) o [Targeting automatico](/help/main/c-activities/auto-target/auto-target-to-optimize.md) durante la creazione di un&#39;attività **[!UICONTROL Test A/B]**.
>
>* **[!UICONTROL I frammenti di contenuto]** non sono supportati nelle attività [!DNL Recommendations]. Tuttavia, per utilizzare **[!UICONTROL Frammenti di contenuto]** per i consigli, crea un&#39;attività **[!UICONTROL Test A/B]** (tra cui **[!UICONTROL Allocazione automatica]** e **[!UICONTROL Targeting automatico]**) o un&#39;attività **[!UICONTROL Targeting esperienza]** (XT) e [includi i consigli come offerta](/help/main/c-recommendations/recommendations-as-an-offer.md).

La procedura seguente inserisce un **[!UICONTROL frammento di contenuto]** in un&#39;esperienza nel **[!UICONTROL Compositore esperienza basato su moduli]**.

1. In [!DNL Target], durante la creazione o la modifica di un&#39;esperienza nel [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md#form-experience-composer), selezionare il percorso nella pagina in cui inserire il contenuto [!DNL AEM], quindi selezionare **[!UICONTROL Cambia frammento di contenuto]** per visualizzare l&#39;elenco **[!UICONTROL Cambia un frammento di contenuto]**.

   Nell&#39;elenco **[!UICONTROL Frammento di contenuto]** è visualizzato il contenuto creato in [!DNL AEM] che è ora disponibile in modo nativo in [!DNL Target].

1. Seleziona il **[!UICONTROL frammento di contenuto]** desiderato, quindi fai clic su **[!UICONTROL Salva]**.

1. Termina la configurazione dell’attività.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-content-fragments-aem.md}}
