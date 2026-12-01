---
keywords: opzioni compositore esperienza visivo;opzioni compositore esperienza;opzioni esperienza;decisione offerta;offer decisioning;ajo;ottimizzatore percorso
description: Scopri come aggiungere a un'attività una decisione di offerta creata in [!DNL Adobe Journey Optimizer].
title: Utilizzare le decisioni sulle offerte
feature: Integrations
role: User
level: Intermediate
exl-id: cec46d5c-bb5e-4cc9-8785-370f158d3f8e
badge: label="Precedente" type="Informative"
TQID: https://experienceleague.adobe.com/xEae4As4rNbPv-an3Iu8PCMzxftSAmN4iu0PEq6VDFQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1008'
ht-degree: 3%
---
# Utilizzare le decisioni sulle offerte {#offer-decision}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come aggiungere una decisione di offerta creata in [!DNL Adobe Journey Optimizer] a un&#39;attività [!DNL Target], inclusi i requisiti, i casi d&#39;uso di esempio e le limitazioni.

>[!ENDSHADEBOX]

[!DNL Adobe Target] con [!DNL Adobe Journey Optimizer] decisioni di offerta determina e consegna la migliore offerta successiva ai visitatori su web e dispositivi mobili.

Le decisioni sulle offerte create in [!DNL Adobe Journey Optimizer] possono essere aggiunte alle attività [!DNL Target] (manuale **[!UICONTROL Test A/B]** o **[!UICONTROL Targeting esperienza]**) utilizzando il **[!UICONTROL Compositore esperienza visivo]** o il **[!UICONTROL Compositore basato su moduli]**, per testare e distribuire offerte personalizzate ai visitatori sui canali in entrata basati su [!DNL Target].

Per ulteriori informazioni su [!DNL Adobe Journey Optimizer] e sulle decisioni sulle offerte, vedere [Introduzione a Journey Optimizer](https://experienceleague.adobe.com/docs/journey-optimizer/using/get-started/get-started.html?lang=it) e [Informazioni sulla gestione delle decisioni](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/get-started-decision/starting-offer-decisioning.html?lang=it).

## Requisiti {#requirements}

I seguenti requisiti si applicano all&#39;utilizzo delle decisioni sulle offerte in [!DNL Target].

| Requisito | Dettagli |
|---|---|
| Implementazione | [!DNL Adobe Target Standard] o [!DNL Adobe Target Premium] implementati utilizzando [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=it){target=_blank}. La funzionalità non è disponibile quando [!DNL Target] è implementato con at.js o altri SDK [!DNL Target]. |
| [!DNL Adobe Journey Optimizer] | [!DNL Adobe Journey Optimizer Ultimate] (AJO + Offer Decisioning) oppure [!DNL Adobe Experience Platform] e il componente aggiuntivo del servizio applicativo **[!UICONTROL Offer Decisioning]**. |
| Tipi di attività | L&#39;integrazione di [!DNL Target]/[!DNL Adobe Journey Optimizer] supporta solo [attività manuali **[!UICONTROL Test A/B]**](/help/main/c-activities/t-test-ab/test-ab.md#types) e [**[!UICONTROL Targeting esperienza]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT). La funzione non è disponibile per altri tipi di attività. |

## Casi d’uso di esempio {#sample-use-cases}

Gli esempi seguenti mostrano come l&#39;integrazione [!DNL Target]/[!DNL Adobe Journey Optimizer] può essere utilizzata per distribuire decisioni sulle offerte nelle attività [!DNL Target].

### Merchandising sportivo

Un addetto al marketing di un campionato sportivo desidera personalizzare i contenuti sulla homepage (sia sul desktop che sul sito web mobile). Il contenuto è personalizzato in base a più dimensioni e viene presentata un’offerta per acquistare articoli in franchising. Le dimensioni sono:

* Il team preferito del visitatore
* Attività recente dell’atleta o del giocatore (ad esempio, movimento della squadra, aggiornamenti del contratto o infortuni)

Ad esempio, viene fornita un’esperienza personalizzata per ciascuna delle seguenti regioni: Dortmund, Francoforte e Bochum, e per gli utenti che sono fan impliciti ed espliciti di questi team. Come metriche, l’addetto al marketing esamina le visite e i clic sul sito di merchandising.

L&#39;addetto al marketing progetta un&#39;attività **[!UICONTROL Test A/B]** (50/50) tra l&#39;esperienza predefinita e l&#39;esperienza personalizzata (che include una decisione di offerta con offerte per ogni area geografica e team). Questa attività determina la conversione e l’incremento per l’esperienza personalizzata rispetto al controllo.

### Piattaforme di streaming di giochi

Un addetto al marketing per un’organizzazione di giochi desidera offrire un’offerta personalizzata per una piattaforma di streaming di giochi a utenti desktop e mobili da diverse aree geografiche: Germania, Francia, Messico e Brasile. Quando un visitatore accede al sito web desktop o mobile da una di queste aree geografiche, viene distribuita un’offerta per lo streaming di giochi nella lingua locale e con un prezzo corrispondente nella valuta locale.

In [!DNL Adobe Journey Optimizer], è possibile creare un&#39;offerta homepage hero personalizzata per ciascuna area geografica di destinazione, più un&#39;offerta di fallback con un&#39;offerta homepage hero predefinita. È quindi possibile creare una decisione di offerta che incorpori tali offerte e le relative regole di idoneità. Quindi, in [!DNL Target], è possibile creare un&#39;attività [!DNL Experience Targeting] (XT) e la decisione sull&#39;offerta può essere inserita nel sito Web desktop o mobile per fornire ai visitatori l&#39;esperienza personalizzata.

## Creare un’esperienza che utilizza una decisione di offerta {#create-experience}

Per testare e consegnare offerte personalizzate, aggiungi una decisione di offerta a un&#39;esperienza di un&#39;attività [!DNL Target].

1. Durante la modifica o la creazione di un&#39;attività **[!UICONTROL Test A/B]** o **[!UICONTROL Targeting esperienza]** (XT) manuale nel **[!UICONTROL Compositore esperienza visivo]**, fare clic su un elemento di pagina per visualizzare il [menu opzioni](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md).

   ![Menu Opzioni nel Compositore esperienza visivo](assets/options-menu1.png)

   >[!NOTE]
   >
   >È inoltre possibile creare un&#39;esperienza che utilizza **[!UICONTROL decisioni sulle offerte]** nel [**[!UICONTROL Compositore esperienza basato su moduli]**](/help/main/c-experiences/form-experience-composer.md).

1. Fai clic su **[!UICONTROL Sostituisci contenuto]**, quindi su **[!UICONTROL Decisione offerta]**.

   L&#39;opzione **[!UICONTROL Decisione offerta]** è disponibile solo per la modifica o la creazione di [attività manuali **[!UICONTROL Test A/B]**](/help/main/c-activities/t-test-ab/test-ab.md#types) o [**[!UICONTROL Targeting esperienza]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT). Questa opzione non è disponibile per altri tipi di attività. Le opzioni disponibili nel menu variano a seconda dell’elemento selezionato.

   ![Menu Opzioni nel Compositore esperienza visivo](assets/options-menu.png)

1. Nella barra **[!UICONTROL Aggiungi decisione di offerta]** sul lato destro del Compositore esperienza visivo, seleziona la sandbox desiderata, quindi fai clic su **[!UICONTROL Seleziona decisione di offerta]**.

   Una [sandbox](https://experienceleague.adobe.com/docs/experience-platform/sandbox/ui/overview.html?lang=it){target=_blank} in [!DNL Adobe Experience Platform] suddivide un&#39;istanza in ambienti virtuali. Ad esempio, possono esistere un ambiente di produzione e un ambiente di staging. Un [posizionamento](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/create-components/creating-placements.html?lang=it){target=_blank} in [!DNL Adobe Journey Optimizer] consente di garantire che il contenuto dell&#39;offerta corretta venga visualizzato nella posizione corretta.

   ![Elenchi a discesa Sandbox e Posizionamenti nella finestra di dialogo Aggiungi decisione offerta](/help/main/c-integrating-target-with-mac/ajo/assets/sandbox-placement.png)

1. Seleziona il posizionamento dell&#39;offerta e la decisione di offerta, quindi fai clic su **[!UICONTROL Aggiungi]**.

   ![Finestra di dialogo Seleziona decisione offerta](/help/main/c-integrating-target-with-mac/ajo/assets/select-offer-decision.png)

1. Il sito Web viene visualizzato nel Compositore esperienza visivo, dove la decisione sull&#39;offerta appena creata viene visualizzata nella barra **[!UICONTROL Modifiche]**. È possibile fare clic su un&#39;offerta in **[!UICONTROL Anteprima offerta]** nella parte inferiore della barra **[!UICONTROL Decisione offerta]** per esaminare la decisione sull&#39;offerta.

   <!--You can examine the various offers contained in the offer by clicking the appropriate icon at the bottom of the [!UICONTROL Offer Preview] dialog box, including the fallback offer. A fallback offer is the default offer displayed when a visitor is not eligible for any of the personalized offers in the collection.-->

   ![Anteprima offerta](assets/offer-preview2.png)

1. Completa la creazione dell&#39;attività completando i passaggi **[!UICONTROL Targeting]** e **[!UICONTROL Obiettivi e impostazioni]** del flusso di lavoro guidato in tre parti.

   >[!IMPORTANT]
   >
   >Per garantire che l&#39;attività [!DNL Target] sia personalizzata, assicurarsi che le date di inizio e di fine dell&#39;attività corrente siano sincronizzate con le date di inizio e di fine della decisione sull&#39;offerta in [!DNL Adobe Journey Optimizer]. Se le date di inizio e fine di [!DNL Target] non rientrano nell&#39;intervallo di date della decisione sull&#39;offerta, il contenuto predefinito di [!DNL Target] viene visualizzato ai visitatori.

## Note e limitazioni {#limitations}

Quando si lavora con le decisioni sulle offerte, considera le seguenti informazioni:

* [[!UICONTROL Impossibile utilizzare Analytics come origine per la generazione di rapporti]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) quando le decisioni sulle offerte vengono utilizzate in un&#39;attività. Scegli [!DNL Target] come origine per la generazione di rapporti nella pagina **[!UICONTROL Obiettivi e impostazioni]** durante la configurazione dell&#39;attività se le decisioni sulle offerte vengono utilizzate nell&#39;attività.
* Le offerte con tipo di contenuto text/html non supportano la consegna di contenuti deliveryURL. DeliveryURL è supportato solo tramite [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md), in cui il client è responsabile del recupero e della composizione espliciti del contenuto.
* La generazione rapporti di [!DNL Target] non fornisce rapporti a livello di offerta.
* La visualizzazione di [collegamenti di controllo qualità](/help/main/c-activities/c-activity-qa/activity-qa.md) per [!DNL Target] esperienze che contengono decisioni sulle offerte influisce sui limiti di frequenza impostati in [!DNL Adobe Journey Optimizer] per tali decisioni sulle offerte.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-offer-decision.md}}
