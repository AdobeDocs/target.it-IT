---
keywords: creare un’esperienza;creazione di esperienza;priorità;pubblico;esperienza;compositore esperienza visivo
description: Scopri come utilizzare il [!DNL Adobe Target] [!UICONTROL Compositore esperienza visivo] per creare e modificare le esperienze sulla pagina in un'attività [!UICONTROL Targeting esperienza] (XT).
title: Come posso creare esperienze in un'attività [!UICONTROL Targeting esperienze]?
feature: Experience Targeting
role: User
level: Intermediate
exl-id: ec3fcd93-5557-4f69-8f9c-4d00569188ad
TQID: 'https://experienceleague.adobe.com/neRp-1hK4qnksT5dJA-A3HD-ShbbpuL2bjkB4He8qPQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '900'
ht-degree: 16%
---
# Crea esperienza nelle [!UICONTROL attività Targeting esperienza] (XT) {#xt-add-experience}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare esperienze ed eseguirne il targeting per i tipi di pubblico in un&#39;attività Targeting esperienza, come ordinarle e come rinominarle, modificarle, duplicarle o eliminarle.

>[!ENDSHADEBOX]

Il **[!UICONTROL Compositore esperienza visivo]** (VEC) in [!DNL Adobe Target] fornisce un&#39;interfaccia visiva per la modifica delle esperienze sulla pagina in un&#39;attività **[!UICONTROL Targeting esperienza]** (XT).

* [Creare esperienze mirate](#create-experiences)
* [Riordinare le esperienze](#reorder-experiences)
* [Rinominare, modificare, duplicare o eliminare un’esperienza](#manage-experiences)

## Creare esperienze mirate {#create-experiences}

Durante la [creazione di un&#39;attività **[!UICONTROL Targeting esperienza]**](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md), il primo passaggio del flusso di lavoro guidato in tre parti (**[!UICONTROL Esperienze]**) mostra l&#39;esperienza **[!UICONTROL A]** predefinita con un pubblico **[!UICONTROL Tutti i visitatori]**.

![Pubblico Tutti i visitatori](/help/main/c-activities/t-experience-target/t-xt-create/assets/all-visitors-new.png)

1. Seleziona gli elementi da modificare e apporta le modifiche desiderate. Eventuali modifiche apportate ora vengono applicate a **[!UICONTROL Esperienza A]**.

   Quando passi il cursore del mouse sugli elementi nella pagina, gli elementi vengono evidenziati. Qualsiasi elemento evidenziato può essere modificato utilizzando il Compositore esperienza visivo. Per un elenco delle azioni che possono essere eseguite su un elemento per modificare l’esperienza, consulta [Opzioni del Compositore esperienza visivo](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md).

   >[!NOTE]
   >
   >Per impostazione predefinita, il Compositore esperienza visivo non consente di modificare gli elementi contenenti JavaScript, ad esempio i banner rotanti. Puoi disattivare JavaScript per modificare tali elementi utilizzando il Compositore esperienza visivo.

1. Per creare altre esperienze, fai clic su **[!UICONTROL Aggiungi]** ( ![Aggiungi pulsante](/help/main/assets/icons/Add.svg) ).

   Viene visualizzata la finestra di dialogo **[!UICONTROL Aggiungi pubblico]**. Per indirizzare un’esperienza a un pubblico, selezionalo prima di aggiungerla.

   +++ Ulteriori informazioni sui tipi di pubblico

   La libreria del pubblico include tipi di pubblico definiti in precedenza, inclusi alcuni di utilizzo comune già integrati in [!DNL Target]. È possibile selezionare un pubblico dalla libreria o [crearne uno nuovo](/help/main/c-target/c-audiences/create-audience.md).

   Oltre a selezionare un pubblico esistente, puoi combinare più tipi di pubblico per creare un pubblico combinato su richiesta anziché crearne uno nuovo. Per ulteriori informazioni, consulta [Combinazione di più tipi di pubblico](/help/main/c-target/combining-multiple-audiences.md).

   Durante la creazione di un pubblico, puoi selezionare una posizione e specificarne i parametri relativi. In **[!UICONTROL Personalizzato]** (**[!UICONTROL Crea pubblico]** > **[!UICONTROL Personalizzato]**), seleziona la posizione, quindi specifica i parametri desiderati.

   I tipi di pubblico vengono importati automaticamente in background quando apri l’elenco dei tipi di pubblico e i tipi di pubblico importati hanno più di dieci minuti.

   +++

1. Seleziona uno o più tipi di pubblico per eseguire il targeting dell&#39;esperienza, quindi fai clic su **[!UICONTROL Assegna pubblico]**.

   **[!UICONTROL L&#39;esperienza B]** viene ora visualizzata nell&#39;illustrazione precedente ed è destinata al pubblico appropriato.

1. Seleziona gli elementi da modificare per questa esperienza e apporta le modifiche desiderate, come spiegato nel passaggio 1.

1. Ripeti i passaggi precedenti per creare altre esperienze con targeting, in base alle esigenze.

1. Al termine, fai clic su **[!UICONTROL Avanti]**.

   Il diagramma dell’attività mostra quanto segue:

   ![Diagramma di Targeting esperienza](/help/main/c-activities/t-experience-target/t-xt-create/assets/xt_diagram-refresh.png)

>[!NOTE]
>
>È possibile consegnare un&#39;immagine da un&#39;origine diversa dalla pagina principale (ad esempio un&#39;immagine ospitata su `akamai.net` e consegnata il `adobe.com`). Le immagini in hosting altrove non vengono visualizzate nella miniatura della pagina mostrata nel diagramma di flusso.

## Riordinare le esperienze {#reorder-experiences}

Durante la creazione o la modifica di un&#39;attività **[!UICONTROL Targeting esperienza]**, puoi trascinare e rilasciare coppie di pubblico ed esperienza per disporle nell&#39;ordine desiderato. I visitatori verranno valutati per le esperienze in ordine, dall’alto verso il basso. **[!UICONTROL Il targeting delle esperienze]** presuppone che l&#39;ordine sia importante. Se un visitatore rientra nella prima coppia di pubblico ed esperienza, viene distribuita la prima esperienza.

Per riordinare le coppie, fai clic sull&#39;icona Riordina ( ![icona Riordina](/help/main/assets/icons/Reorder.svg) ) per visualizzare la colonna **[!UICONTROL Esperienze]** a destra, quindi ridisponi le esperienze come desiderato.

+++ Esempio: tipi di pubblico che non si escludono a vicenda

Supponiamo di non sapere che l&#39;ordine è importante durante la creazione di un&#39;attività **[!UICONTROL Targeting esperienza]**. Successivamente, ti rendi conto durante i test che i visitatori che ritieni debbano qualificarsi per le esperienze B o C sono invece qualificati per l&#39;esperienza A. Questa situazione potrebbe essere dovuta al fatto che i tipi di pubblico non si escludono a vicenda e non sono nell’ordine corretto (ad esempio, esperienza A = Stati Uniti, esperienza B = San Francisco ed esperienza C = California).

In questo scenario, tutti gli utenti degli Stati Uniti si qualificano per l&#39;esperienza A, anche se si trovano a San Francisco o altrove in California. Puoi riordinare le coppie di pubblico ed esperienza dalla più restrittiva alla meno restrittiva (San Francisco > California > Stati Uniti) senza ricreare l’intera attività.

+++

Se hai un pubblico di tipo **[!UICONTROL Tutti i visitatori]**, accertati che non sia il primo pubblico nel diagramma. Un&#39;esperienza rivolta a &quot;**[!UICONTROL Tutti i visitatori]**&quot; può essere utilizzata come ultima esperienza nell&#39;attività **[!UICONTROL Targeting esperienza]** per &quot;rilevare&quot; i visitatori che non sono rientrati in nessun&#39;altra esperienza.

## Rinominare, modificare, duplicare o eliminare un’esperienza {#manage-experiences}

Fai clic su un&#39;esperienza nel diagramma in un&#39;attività **[!UICONTROL Targeting esperienze]** per visualizzare la colonna **[!UICONTROL Esperienze]** a destra.

![Opzioni Rinomina e Modifica](/help/main/c-activities/t-experience-target/t-xt-create/assets/experience_edit-refresh.png)

Scegli una delle seguenti opzioni, a seconda delle necessità:

* **[!UICONTROL Rinomina]**: digita il nome desiderato nel campo **[!UICONTROL Nome]**.
* **[!UICONTROL Modifica]**: fai clic sull&#39;icona Modifica ( ![icona Modifica](/help/main/assets/icons/Edit.svg) ), quindi apporta le modifiche desiderate.
* **[!UICONTROL Duplicato]**: copia un&#39;esperienza in un&#39;attività **[!UICONTROL Targeting esperienza]** in modo da poter apportare modifiche minori senza dover ricreare l&#39;intera esperienza. Fai clic sull&#39;icona **[!UICONTROL Duplica]** ( ![Duplica icona](/help/main/assets/icons/Duplicate.svg) ), quindi modifica l&#39;esperienza in base alle esigenze.
* **[!UICONTROL Elimina]**: fai clic sull&#39;icona **[!UICONTROL Elimina]** (![Elimina icona](/help/main/assets/icons/Delete.svg) ), quindi conferma l&#39;eliminazione.

## Video di formazione: Utilizzo del Compositore esperienza visivo

Questo video fornisce informazioni sull&#39;utilizzo delle opzioni **[!UICONTROL Targeting esperienza]** (VEC).

* Modificare il contenuto di una pagina
* Modificare il layout di una pagina

>[!VIDEO](https://video.tv.adobe.com/v/17399)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-experience-target-t-xt-create-xt-add-experience.md}}
