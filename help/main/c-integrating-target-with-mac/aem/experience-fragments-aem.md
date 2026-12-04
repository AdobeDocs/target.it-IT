---
keywords: esperienza;json;aem;adobe experience manager;esportare in adobe target;frammenti di esperienza;frammenti;XF
description: Scopri come utilizzare [!DNL Adobe Experience Manager] [!UICONTROL Frammenti esperienza] nelle attività [!DNL Adobe Target].
title: '[!UICONTROL Frammenti esperienza] di AEM'
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 400d0cde-e435-4cac-9bf0-64a6cad98995
TQID: https://experienceleague.adobe.com/-W1ELJx0ajes6BPEVIiS8q6ebmRLTTgIrxvGMUEWEaM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1188'
ht-degree: 15%
---
# [!UICONTROL Frammenti esperienza] di AEM {#aem-experience-fragments}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come configurare [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL Frammenti esperienza]** e come utilizzarli nelle attività di [!DNL Target].

>[!ENDSHADEBOX]

I **[!UICONTROL Frammenti di esperienza]** (XF) creati in [!DNL Adobe Experience Manager] (AEM) possono essere utilizzati nelle attività [!DNL Target] per facilitare l&#39;ottimizzazione e la personalizzazione.

Per i tipi di attività e i compositori che supportano **[!UICONTROL Frammenti di esperienza]** e **[!UICONTROL Frammenti di contenuto]** e per ulteriori informazioni sui due tipi di frammenti, consulta [Panoramica sui frammenti di esperienza e sui frammenti di contenuto di AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability).

## Requisiti {#requirements}

Questa funzionalità richiede un account cliente [!DNL Adobe Experience Manager] (AEM). È necessario eseguire il provisioning della funzionalità **[!UICONTROL Frammenti esperienza]** in [!DNL Target] e utilizzare [!DNL AEM] as a Cloud Service o [!DNL AEM] 6.5 (o versione successiva). Il rappresentante dell’account può contribuire a garantire che i seguenti requisiti siano soddisfatti per utilizzare questa funzione:

| Prodotto | Requisito |
|---|---|
| [!DNL Adobe Experience Manager] | [!DNL Adobe Experience Manager] as a Cloud Service o [!DNL Adobe Experience Manager] 6.5 |
| [!DNL Adobe Target] | Account [!DNL Adobe Target Standard] o [!DNL Adobe Target Premium]. |

Contatta l&#39;[Assistenza clienti Adobe Target](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) per abilitare l&#39;integrazione e ottenere i dettagli di autenticazione.

## Configura [!UICONTROL Frammenti esperienza] in [!DNL AEM] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

Per utilizzare [!DNL AEM] **[!UICONTROL Frammenti esperienza]** in [!DNL Target], è necessario eseguire i passaggi seguenti.

### Passaggio 1: Integrare [!DNL AEM] con [!DNL Target]

L’integrazione è descritta nella seguente documentazione:

| Versione | Documentazione |
|---|---|
| [!DNL AEM] as a Cloud Service | [Integrazione con Adobe Target](https://experienceleague.adobe.com/it/docs/experience-manager-cloud-service/content/sites/integrations/integrating-adobe-target){target=_blank} |
| Adobe Developer | [Integrazione con Adobe Target tramite Adobe I/O](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/integration-target-ims-adobe-io.html?lang=it){target=_blank} |
| [!DNL AEM] 6.5 | [Accesso ad Adobe Analytics e Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/opt-in.html?lang=it){target=_blank} |

### Passaggio 2: creare il frammento di esperienza

**[!UICONTROL Frammenti esperienza]** creati in [!DNL AEM]. Per ulteriori informazioni, consulta la seguente documentazione:

| Versione | Documentazione |
|---|---|
| [!DNL AEM] as a Cloud Service | [[!UICONTROL Frammenti esperienza]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/experience-fragments.html?lang=it){target=_blank} |
| [!DNL AEM] 6.5 | [[!UICONTROL Frammenti esperienza]](https://experienceleague.adobe.com/docs/experience-manager-65/authoring/authoring/experience-fragments.html?lang=it){target=_blank} |

### Passaggio 3: configurare [!DNL AEM] per condividere il [!UICONTROL frammento di esperienza] con [!DNL Target]

Nei passaggi seguenti si presuppone che un utente dell&#39;organizzazione abbia creato la configurazione [!DNL Adobe Target].

1. Dall&#39;interno di [!DNL AEM], seleziona il **[!UICONTROL frammento di esperienza]** desiderato o la cartella che lo contiene, quindi fai clic su **[!UICONTROL Proprietà]**.

1. Fai clic sulla scheda **[!UICONTROL Servizi cloud]**, quindi seleziona **[!UICONTROL Adobe Target]** dall&#39;elenco a discesa **[!UICONTROL Configurazione Cloud Service]**.

1. Fai clic su **[!UICONTROL Salva e chiudi]**.

### Passaggio 4: pubblicare il [!UICONTROL frammento esperienza] ed esportarlo in [!DNL Target]

Le istruzioni dettagliate dipendono dalla versione [!DNL AEM]:

| Versione | Documentazione |
|---|---|
| [!DNL AEM] as a Cloud Service | [Esportazione di [!UICONTROL Frammenti esperienza] in Adobe Target](https://experienceleague.adobe.com/it/docs/experience-manager-cloud-service/content/sites/integrations/experience-fragments-target?lang=en){target=_blank} |
| [!DNL AEM] 6.5 | [Esportazione di un frammento di esperienza in Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/experience-fragments-target.html?lang=it){target=_blank} |

## Usa [!UICONTROL Frammenti esperienza] in [!DNL Target] attività {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

Dopo aver eseguito le attività precedenti, il **[!UICONTROL Frammento esperienza]** viene visualizzato nella pagina **[!UICONTROL Offerte]** in [!DNL Target].

### Comportamento di importazione {#import-behavior}

I punti seguenti descrivono come **[!UICONTROL Frammenti esperienza]** vengono importati in [!DNL Target]:

* [!DNL Target] cerca attualmente **[!UICONTROL Frammenti esperienza]** per importare ogni dieci minuti. Il **[!UICONTROL frammento di esperienza]** importato dovrebbe essere disponibile tra [!DNL Target] entro dieci minuti, ma questo intervallo di tempo dovrebbe accorciarsi in futuro.
* Il **[!UICONTROL frammento di esperienza]** è importato in [!DNL Target] come offerta HTML o JSON. La versione &quot;primaria&quot; del **[!UICONTROL frammento di esperienza]** rimane in [!DNL AEM]. Impossibile modificare il **[!UICONTROL frammento di esperienza]** in [!DNL Target].
* Impossibile creare **[!UICONTROL Frammenti esperienza]** con [!DNL Adobe Developer]. Crea **[!UICONTROL Frammenti esperienza]** con AEM, come descritto in precedenza.
* Se il **[!UICONTROL frammento di esperienza]** è aggiornato in AEM, deve essere pubblicato ed esportato di nuovo in [!DNL Target] in modo che [!DNL Target] possa utilizzare le modifiche più recenti.

### Visualizzare i frammenti di esperienza in Target {#view-fragments}

L&#39;elenco delle offerte può essere filtrato e cercato da **[!UICONTROL XFs]** di HTML e **[!UICONTROL XFs JSON]** per distinguere tra i tipi **[!UICONTROL Frammento esperienza]** esportati in [!DNL Target].

![Filtrare per tipi di frammento di esperienza: HTML o JSON nell’interfaccia utente di Target](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

Per visualizzare ulteriori informazioni su un **[!UICONTROL frammento di esperienza]**, passa il puntatore del mouse su di esso nell&#39;elenco, quindi fai clic sull&#39;icona **[!UICONTROL Visualizza]** ![Informazioni](/help/main/assets/icons/InfoOutline.svg). Le informazioni includono **[!UICONTROL Nome]**, **[!UICONTROL Tipo]**, **[!UICONTROL ID offerta]**, **[!UICONTROL Percorso offerta]** e le ultime modifiche. Fai clic su **[!UICONTROL Visualizza dettagli completi]** per visualizzare le attività che fanno riferimento a questa offerta.

![Finestra a comparsa con informazioni sul frammento di esperienza](/help/main/c-integrating-target-with-mac/aem/assets/xf-info-popup.png)

### Utilizzare frammenti di esperienza nelle attività {#consume-fragments}

È possibile utilizzare **[!UICONTROL Frammenti di esperienza]** in [!DNL Target] attività tramite il [Compositore esperienza visivo](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) e il [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md).

>[!TIP]
>
>Utilizza l&#39;intelligenza artificiale, l&#39;apprendimento automatico e i consigli con **[!UICONTROL Frammenti esperienza]**:
>
>* Per utilizzare completamente la funzionalità di IA e ML [!DNL Target], seleziona [Allocazione automatica](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) o [Targeting automatico](/help/main/c-activities/auto-target/auto-target-to-optimize.md) durante la creazione di un&#39;attività.
>
>* **[!UICONTROL I frammenti di esperienza]** non sono supportati nelle attività [!DNL Recommendations]. Tuttavia, per utilizzare **[!UICONTROL Frammenti esperienza]** per i consigli, crea un&#39;attività **[!UICONTROL Test A/B]** (tra cui **[!UICONTROL Allocazione automatica]** e **[!UICONTROL Targeting automatico]**) o un&#39;attività **[!UICONTROL Targeting esperienza]** (XT) e [includi i consigli come offerta](/help/main/c-recommendations/recommendations-as-an-offer.md).

#### Utilizzare frammenti di esperienza tramite il Compositore esperienza visivo {#consume-vec}

1. In [!DNL Target], durante la creazione o la modifica di un&#39;esperienza nel [Compositore esperienza visivo](/help/main/c-experiences/experiences.md#experiences-overview), fare clic sul percorso nella pagina in cui inserire il contenuto [!DNL AEM], quindi fare clic su **[!UICONTROL Sostituisci contenuto]** > **[!UICONTROL Frammento esperienza]** per visualizzare la finestra di dialogo **[!UICONTROL Frammento esperienza]**.

   La finestra di dialogo **[!UICONTROL Frammento esperienza]** visualizza il contenuto creato in [!DNL AEM] che è ora disponibile in modalità nativa in [!DNL Target].

   >[!NOTE]
   >
   >L&#39;opzione **[!UICONTROL Sostituisci contenuto]** non è disponibile per le immagini. Per utilizzare questa opzione con un’immagine, fai clic sull’elemento contenitore che contiene l’immagine desiderata.

   ![experience_fragment_list image](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

1. Seleziona il **[!UICONTROL frammento di esperienza]** desiderato, quindi fai clic su **[!UICONTROL Aggiungi]**.

1. Termina la configurazione dell’attività. La configurazione dipende dal tipo di attività:

   | Tipo di attività | Documentazione |
   |---|---|
   | **[!UICONTROL Test A/B]** | [Creare un test A/B](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) |
   | **[!UICONTROL Allocazione automatica]** | [Allocazione automatica](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) |
   | **[!UICONTROL Targeting automatico]** | [Targeting automatico](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
   | **[!UICONTROL Automated Personalization]** (AP) | [Creazione di un&#39;attività Automated Personalization](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) |
   | **[!UICONTROL Targeting dell’esperienza]** (XT) | [Creare un’attività Targeting delle esperienze](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity) |
   | **Consigli** in un&#39;attività **[!UICONTROL Test A/B]** o **[!UICONTROL XT]** | [Consigli come offerta](/help/main/c-recommendations/recommendations-as-an-offer.md) |

>[!NOTE]
>
>**[!UICONTROL I frammenti di esperienza]** esportati come JSON in [!DNL Target] non possono essere utilizzati nelle attività create utilizzando il Compositore esperienza visivo. Nelle attività basate sul Compositore esperienza visivo sono supportati solo i **[!UICONTROL Frammenti di esperienza]** di HTML. Per utilizzare **[!UICONTROL Frammenti esperienza]** JSON, utilizzali nelle attività create utilizzando il [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md).

#### Utilizzare frammenti di esperienza tramite il Compositore esperienza basato su moduli {#consume-fbec}

1. In [!DNL Target], durante la creazione o la modifica di un&#39;esperienza nel [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md#form-experience-composer), seleziona il percorso nella pagina in cui deve essere inserito il contenuto di [!DNL AEM], fai clic sull&#39;icona **[!UICONTROL Ulteriori dettagli]** ( ![Icona Ulteriori dettagli](/help/main/assets/icons/MoreSmall.svg) ), quindi seleziona **[!UICONTROL Cambia frammento esperienza]** per visualizzare la finestra di dialogo **[!UICONTROL Cambia frammento esperienza]**.

   ![experience_fragment_list image](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

   La finestra di dialogo **[!UICONTROL Frammento esperienza]** visualizza il contenuto creato in [!DNL AEM] che è ora disponibile in modalità nativa in [!DNL Target].

1. Seleziona il **[!UICONTROL frammento di esperienza]** desiderato, quindi fai clic su **[!UICONTROL Aggiungi]**.

1. Termina la configurazione dell’attività.

## Rimuovi clientlibs e HTML estranei da [!UICONTROL Frammenti esperienza] esportati in [!DNL Target] {#remove-clientlibs}

Quando **[!UICONTROL le offerte di Frammento di esperienza]** vengono utilizzate con [!DNL Target] in una pagina distribuita da AEM, la pagina di destinazione contiene già le librerie client necessarie. Non sono inoltre necessari elementi HTML estranei nell’offerta.

A volte intere pagine di HTML racchiudono il **[!UICONTROL frammento di esperienza]** e causano problemi. Assicurati che il **[!UICONTROL frammento di esperienza]** sia un piccolo pezzo di HTML e non una pagina HTML completa con HTML, HEAD, BODY e così via.

Per ulteriori informazioni, vedere [AEM 6.5: rimozione di clientlibs da [!UICONTROL Frammenti esperienza] esportati in Target](https://www.linkedin.com/pulse/aem-65-removing-clientlibs-from-experience-fragments-exported-haser/){target=_blank}.

## Video di formazione: Utilizzo di [!UICONTROL Frammenti esperienza] in AEM con [!DNL Adobe Target] {#training-video}

Nel video seguente viene illustrato come impostare e utilizzare **[!UICONTROL Frammenti esperienza]**:

>[!VIDEO](https://video.tv.adobe.com/v/326989?captions=ita)

>[!NOTE]
>
>La funzione deeplink [!DNL AEM] discussa in 4:54 è stata rimossa.

Per informazioni più dettagliate, vedi [Utilizzo di [!UICONTROL Frammenti di esperienza] con Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/personalization/experience-fragment-target-offer-feature-video-use.html?lang=it).

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-experience-fragments-aem.md}}
