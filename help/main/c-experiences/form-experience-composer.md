---
keywords: compositore esperienza basato su moduli;compositore basato su modulo;perfezionamenti
description: Scopri come utilizzare il Compositore esperienza basato su moduli di Adobe [!DNL Target] per la creazione di esperienze non visive. Utilizza questo compositore quando il Compositore esperienza visivo non è disponibile o non è pratico.
title: Come si utilizza il Compositore esperienza basato su moduli?
feature: Form-based Experience Composer
role: User
level: Intermediate
exl-id: d06a271b-f058-4c83-af75-da2a29774967
TQID: 'https://experienceleague.adobe.com/X67IwQIWaOUNZECFjyXCAFsxEr3-FunVIhlRugKsWm8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c3941678-bb9e-4bea-bdba-ce89c7d01eba
    internal-label: Activity tools
subfeature_v2:
  - id: b39680ca-97f2-4fca-8fdd-bea7ed8010de
    internal-label: Form based Experience Composer
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '891'
ht-degree: 4%
---
# Compositore esperienza basato su moduli {#form-experience-composer}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come creare esperienze e offerte per un&#39;attività con [!DNL Adobe Target] **[!UICONTROL Compositore esperienza basato su moduli]**.

>[!ENDSHADEBOX]

**[!UICONTROL Compositore esperienza basato su moduli]** è un&#39;interfaccia non visiva per la creazione di esperienze e offerte di un&#39;attività. Utilizzalo per **[!UICONTROL Attività Test A/B]**, **[!UICONTROL Targeting esperienza]**, **[!UICONTROL Attività Automated Personalization]** e **[!UICONTROL Attività Consigli]** quando il **[!UICONTROL Compositore esperienza visivo]** non è disponibile o non è pratico, ad esempio per distribuire esperienze e offerte tramite e-mail, chioschi e assistenti vocali.

Un&#39;attività **[!UICONTROL Recommendations]** non contiene esperienze. Selezionare invece i criteri e la progettazione. Quando sono selezionati più criteri o progettazioni, [!DNL Target] genera automaticamente le esperienze.

## Apri il compositore

Inizia dalla finestra di dialogo di creazione attività per aprire **[!UICONTROL Compositore esperienza basato su moduli]**.

1. Fai clic su **[!UICONTROL Crea attività]**, quindi seleziona il tipo di attività: **[!UICONTROL Test A/B]**, **[!UICONTROL Targeting esperienza]**, **[!UICONTROL Automated Personalization]** o **[!UICONTROL Consigli]**.

1. Nella finestra di dialogo **[!UICONTROL Crea attività]**, seleziona **[!UICONTROL Modulo]**.

   ![](assets/form_1.png)

1. (Condizionale) Per i clienti [!DNL Target Premium], seleziona un&#39;[area di lavoro](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) dall&#39;elenco a discesa **[!UICONTROL Scegli Workspace]**.

   L&#39;opzione **[!UICONTROL Scegli Workspace]** è una funzionalità [[!DNL Target Premium]](/help/main/c-intro/intro.md#premium) e potrebbe non essere visualizzata con una licenza [!DNL Target Standard].

1. Seleziona una proprietà.

1. Fai clic su **[!UICONTROL Crea]**.

   Viene aperto il compositore. La schermata è diversa per un&#39;attività **[!UICONTROL Consigli]**, perché quel tipo di attività non ha esperienze.

## Configurare l’attività

Ogni attività deve avere un nome, almeno una posizione e i tipi di pubblico idonei.

1. Fai clic sull&#39;icona **[!UICONTROL Rinomina]** ( ![Rinomina icona](/help/main/assets/icons/MoreSmallListVert.svg) ), fai clic su **[!UICONTROL Rinomina]**, immetti un nome per l&#39;attività, quindi fai clic su **[!UICONTROL Salva]**.

   {{activity-name-rules}}

1. Dal menu a discesa **[!UICONTROL Seleziona posizione]**, seleziona una posizione dall&#39;elenco delle posizioni disponibili.

   È inoltre possibile immettere una posizione non elencata, ad esempio quando la mbox non è ancora stata creata o visualizzata in una pagina. Inserisci attentamente il nome della posizione: se l’ortografia o la combinazione di maiuscole e minuscole è diversa dalla chiamata mbox, l’attività non viene consegnata. Una posizione immessa manualmente viene salvata nell&#39;elenco delle posizioni dell&#39;attività, quindi può essere nuovamente selezionata dall&#39;elenco a discesa **[!UICONTROL Seleziona posizione]**.

   >[!NOTE]
   >
   >Una posizione inserita manualmente viene salvata solo nel contesto dell&#39;attività. Viene creato quando viene effettuata una chiamata di consegna del contenuto. Successivamente, diventa disponibile in altre attività, in tipi di pubblico e in altri elenchi a discesa di posizioni.

   ![](assets/form_2.png)

1. Fai clic su **[!UICONTROL Aggiungi perfezionamenti pubblico]**, seleziona uno o più [tipi di pubblico](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522), quindi fai clic su **[!UICONTROL Fine]**.

   In **[!UICONTROL Compositore esperienza basato su moduli]**, le funzionalità di pubblico completo hanno sostituito i perfezionamenti. I perfezionamenti delle attività esistenti sono stati migrati a [tipi di pubblico per sola attività](/help/main/c-target/creating-activity-only-audience.md#concept_A6BADCF530ED4AE1852E677FEBE68483).

## Aggiungere contenuto a una posizione {#add-content}

Dal menu avanzato ( ![icona menu avanzato](/help/main/assets/icons/MoreSmallList.svg) ) della sezione **[!UICONTROL Contenuto]**, selezionare il tipo di contenuto da consegnare nel percorso, quindi specificare tale contenuto. Le opzioni disponibili dipendono dal tipo di attività.

![](assets/form_3.png)

### Seleziona contenuto esistente

Utilizzare queste opzioni per distribuire contenuto già esistente in [!DNL Target].

* **[!UICONTROL Modifica offerta HTML]**: seleziona un&#39;offerta HTML esistente.
* **[!UICONTROL Modifica offerta JSON]**: seleziona un&#39;offerta JSON esistente.
* **[!UICONTROL Modifica offerta immagine]**: seleziona un&#39;immagine salvata nella libreria dei contenuti [!DNL Target]. Per aggiungere un collegamento all’immagine (click-through, destinazione, pagina di destinazione e così via):

  1. Fai clic su **[!UICONTROL Cambia offerta immagine]**.
  1. Seleziona l&#39;immagine, quindi fai clic su **[!UICONTROL Modifica collegamenti]**.
  1. Inserisci l&#39;URL o seleziona la pagina del sito, quindi fai clic su **[!UICONTROL Aggiorna]**.

* **[!UICONTROL Modifica frammento esperienza]**: seleziona un frammento esperienza. Vedi [Frammenti esperienza](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md).
* **[!UICONTROL Modifica frammento di contenuto]**: seleziona un frammento di contenuto. Vedi [Frammenti di contenuto](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md).
* **[!UICONTROL Modifica offerta di reindirizzamento]**: seleziona un&#39;offerta di reindirizzamento esistente. Consulta [Creare offerte di reindirizzamento](/help/main/c-experiences/c-manage-content/offer-redirect.md).
* **[!UICONTROL Modifica offerta remota]**: seleziona un&#39;offerta remota esistente. Consulta [Creare offerte remote](/help/main/c-experiences/c-manage-content/about-remote-offers.md).

### Crea nuovo contenuto

Utilizza queste opzioni per creare una nuova offerta di codice per la posizione.

**Crea un&#39;offerta HTML:**

1. Dal menu avanzato ( ![icona menu avanzato](/help/main/assets/icons/MoreSmallList.svg) ) della sezione **[!UICONTROL Contenuto]**, fai clic su **[!UICONTROL Crea offerta HTML]**.
1. Inserisci un nome per l’offerta.
1. Immettere o incollare il codice HTML nella casella **[!UICONTROL Codice]**.
1. Fai clic su **[!UICONTROL Salva]**.

**Crea un&#39;offerta JSON:**

1. Dal menu avanzato ( ![icona menu avanzato](/help/main/assets/icons/MoreSmallList.svg) ) della sezione **[!UICONTROL Contenuto]**, fai clic su **[!UICONTROL Crea offerta JSON]**.

1. Inserisci un nome per l’offerta.

1. Immetti o incolla il codice JSON nella casella **[!UICONTROL Codice]**.

1. Fai clic su **[!UICONTROL Salva]**.

### Aggiungere un consiglio o una decisione di offerta

* **[!UICONTROL Aggiungi consiglio]**: disponibile per **[!UICONTROL attività consigli]**. Seleziona il tipo di pagina, quindi segui i passaggi dell’interfaccia. La scheda dei criteri selezionata include anche un collegamento diretto per la modifica di tali criteri. Consulta [Creare un&#39;attività Consigli](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity).
* **[!UICONTROL Aggiungi decisione di offerta]**: disponibile nella pagina **[!UICONTROL Targeting]** del flusso di lavoro guidato in tre passaggi, solo per le attività manuali **[!UICONTROL Test A/B]** e **[!UICONTROL Targeting esperienza]** (XT). Aggiunge all&#39;attività un&#39;offerta creata in [!DNL Adobe Journey Optimizer] per fornire l&#39;offerta e l&#39;esperienza dinamica migliore con offer decisioning. Consulta [Utilizzare le decisioni sulle offerte](/help/main/c-integrating-target-with-mac/ajo/offer-decision.md).

## Completa l’attività

Una volta definito il contenuto, se necessario aggiungi altre posizioni e continua con il flusso di lavoro dell’attività.

1. (Facoltativo, per **[!UICONTROL Attività Test A/B]**, **[!UICONTROL Automated Personalization]** e **[!UICONTROL Targeting esperienza]**) Per distribuire contenuto in percorsi aggiuntivi, fai clic su **[!UICONTROL Aggiungi percorso]**, quindi configura il percorso e il contenuto.

1. Fai clic su **[!UICONTROL Avanti]**, quindi completa i passaggi rimanenti per il tipo di attività:

   * [Creare un test A/B](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
   * [Creare un’attività Targeting esperienze](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity)
   * [Creare un’attività Consigli](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity)

## Video di formazione: Compositore basato su moduli ![Icona esercitazione](/help/main/assets/tutorial.png)

Questo video illustra i seguenti argomenti:

* Crea un&#39;attività con **[!UICONTROL Compositore esperienza basato su moduli]**.
* Comprendere quando utilizzare il **[!UICONTROL Compositore esperienza basato su moduli]** invece del **[!UICONTROL Compositore esperienza visivo]**.
* Utilizza i miglioramenti per eseguire il targeting di una posizione.

>[!VIDEO](https://video.tv.adobe.com/v/3507886?captions=ita)

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-form-experience-composer.md}}
