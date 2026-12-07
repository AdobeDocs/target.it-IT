---
keywords: pubblico;regole del pubblico;combinare il pubblico;esclusione;aggiungere esclusione;escludere;combinazione di tipi di pubblico;pubblico adhoc;pubblico ad hoc
description: Scopri come combinare al volo più tipi di pubblico (tra cui quelli di Adobe Experience Cloud e [!DNL Target]) per creare un pubblico ad hoc.
title: È possibile combinare più tipi di pubblico per creare un nuovo pubblico?
feature: Audiences
role: User
level: Intermediate
exl-id: 1d9bff9c-f63b-4e15-9809-71b046158b71
TQID: https://experienceleague.adobe.com/Y46Mlx-YgD1-N5U9tC4stYJeS0SfOpTJ87TAhTrSPQc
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
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '927'
ht-degree: 11%
---
# Combinare più tipi di pubblico {#combine-audiences}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come combinare al volo più tipi di pubblico per creare un pubblico ad hoc e dove avviare la combinazione in un&#39;attività.

>[!ENDSHADEBOX]

Combina al volo più tipi di pubblico (tra cui [!DNL Adobe Experience Cloud], [!DNL Adobe Experience Platform] e [!DNL Target]) per creare un pubblico ad hoc. È inoltre possibile creare regole di esclusione e escludere tipi di pubblico da una regola.

>[!NOTE]
>
>L&#39;origine [!DNL Adobe Experience Platform] è disponibile per tutti i clienti [!DNL Target] che utilizzano [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=en){target=_blank}. I tipi di pubblico disponibili da [!DNL Adobe Experience Platform] possono essere utilizzati così come sono o combinati con i tipi di pubblico esistenti, come spiegato in questa pagina.
>
>Per ulteriori informazioni, vedere [Utilizzare i tipi di pubblico di Adobe Experience Platform](/help/main/c-target/c-audiences/audiences.md#aep).

Ad esempio, un pubblico &quot;Nuovi visitatori&quot; e un pubblico &quot;Utenti Chrome&quot; possono essere combinati per un’attività specifica per indirizzare nuovi visitatori che utilizzano browser Chrome. Invece di creare un terzo pubblico e memorizzarlo nella libreria **[!UICONTROL Tipi di pubblico]**, i due tipi di pubblico possono essere combinati durante la creazione dell&#39;attività o durante la modifica di un&#39;attività esistente.

Come altro esempio, è possibile indirizzare tutti i clienti fidelizzati includendo un pubblico [!DNL Audience Manager] specifico per lo stato di fedeltà e combinarlo con un pubblico [!DNL Target] composto da persone iscritte al programma fedeltà durante la sessione corrente. Combinare questi due tipi di pubblico è più facile che creare un terzo pubblico permanente.

È possibile combinare fino a 20 tipi di pubblico utilizzando gli operatori AND e OR. I tipi di pubblico combinati possono essere creati e utilizzati in varie posizioni in tutta l&#39;interfaccia utente di [!DNL Target].

## Combinare più tipi di pubblico {#combine}

Combina i tipi di pubblico nella pagina **[!UICONTROL Aggiungi pubblico]** per creare un pubblico ad hoc non archiviato nella libreria **[!UICONTROL Tipi di pubblico]**. Per i luoghi da cui viene aperta questa pagina, vedere [Aprire la pagina Aggiungi pubblico](#open-add-audience).

1. Nella pagina **[!UICONTROL Aggiungi pubblico]**, fai clic su **[!UICONTROL Combina più tipi di pubblico]** nell&#39;angolo in alto a destra.

   ![Risultato passaggio](assets/combine_multiple_audiences2.png)

1. Trascina e rilascia i **[!UICONTROL Tipi di pubblico]** che desideri combinare.

   ![Risultato passaggio](assets/combine_multiple_audiences1.png)

1. Fornisci un nome descrittivo per il pubblico combinato, quindi fai clic su **[!UICONTROL Fine]**.

### Aggiungere un pubblico a una sezione {#add-to-section}

Utilizza la funzionalità di trascinamento della selezione per aggiungere tipi di pubblico all’interno di una sezione esistente come blocco predefinito di livello 2.

Ad esempio, per includere gli utenti Safari nel pubblico combinato dell’esempio precedente, cerca e trascina il pubblico &quot;Browser Safari&quot; nella casella &quot;Browser Firefox&quot; a destra, come nell’esempio seguente:

![combina_più_tipi di pubblico3 immagine](assets/combine_multiple_audiences3.png)

L’operatore tra i due tipi di pubblico definiti dal browser è &quot;AND&quot; (E). Seleziona l&#39;elenco a discesa **[!UICONTROL And]** e cambialo in &quot;OR&quot; (O) per creare un nuovo pubblico combinato per i nuovi visitatori che utilizzano Firefox o Safari. Fai attenzione a evitare la creazione di regole che escludano tutti i potenziali membri del pubblico. Ad esempio, non è possibile che qualcuno visiti una pagina utilizzando contemporaneamente i browser Firefox e Safari.

>[!NOTE]
>
>L’operatore (AND o OR) deve rimanere lo stesso quando i tipi di pubblico vengono combinati. Gli operatori non possono essere combinati.

### Aggiungere un’esclusione a una regola {#add-exclusion}

Per aggiungere un&#39;esclusione a una regola, fare clic su **[!UICONTROL Escludi]**.

![combina_più_tipi di pubblico3a immagine](assets/combine_multiple_audiences3a.png)

Trascina e rilascia un pubblico. Ad esempio, per escludere i visitatori dagli Stati Uniti dai nuovi visitatori, trascina nella casella il pubblico Mercato: Stati Uniti.

Questo pubblico combinato include tutti i nuovi visitatori del sito (esclusi quelli di San Francisco) che utilizzano Safari o Firefox.

### Escludere un pubblico da una regola {#exclude-audience}

Per escludere un pubblico da una regola, fai clic su **[!UICONTROL Esclusione]** > **[!UICONTROL Escludi questo pubblico]**.

Ad esempio, un pubblico combinato può includere tutti i nuovi visitatori del sito, esclusi quelli che utilizzano Firefox. L’esclusione dei visitatori che utilizzano Firefox è più semplice e rapida rispetto alla creazione di un pubblico combinato che include esplicitamente più browser (Safari, Chrome e Internet Explorer) ma non include Firefox.

## Apri la pagina [!UICONTROL Aggiungi pubblico] {#open-add-audience}

La pagina **[!UICONTROL Aggiungi pubblico]** si apre da più posizioni in un&#39;attività. Dopo l&#39;apertura, continuare con [Combina tipi di pubblico](#combine).

### Durante la creazione di un’attività {#open-creating}

È possibile creare un pubblico combinato specifico nella pagina **[!UICONTROL Targeting]** dell&#39;attività durante il flusso di lavoro guidato in tre passaggi.

1. Durante la creazione di un&#39;[attività](/help/main/c-activities/activities.md), nella pagina **[!UICONTROL Targeting]**, fai clic sui tre puntini di sospensione verticali e quindi su **[!UICONTROL Sostituisci pubblico]**.

   ![Risultato passaggio](assets/edit_audience.png)

### Da utilizzare nel targeting metrico {#open-metric}

È possibile creare un pubblico combinato specifico nella pagina **[!UICONTROL Obiettivi e impostazioni]** dell&#39;attività da utilizzare nel targeting metrico. I passaggi seguenti creano il targeting in base alla conversione utilizzando un pubblico combinato.

1. Durante la modifica o la creazione di una [attività](/help/main/c-activities/activities.md), nella pagina **[!UICONTROL Obiettivi e impostazioni]**, seleziona **[!UICONTROL Conversione]** per la metrica di successo, quindi seleziona **[!UICONTROL Visualizza una Mbox]** come azione.

1. Seleziona la mbox desiderata nel campo **[!UICONTROL Ricerca mbox]**.

   ![combina_più_tipi di pubblico4 immagine](assets/combine_multiple_audiences4.png)

1. Fai clic sull&#39;icona, quindi fai clic su **[!UICONTROL Aggiungi targeting pubblico]**.

1. Fai clic sul collegamento **[!UICONTROL Aggiungi condizione di pubblico/targeting]** per visualizzare la finestra di dialogo **[!UICONTROL Aggiungi pubblico]**.

   ![combina_più_tipi di pubblico5 immagine](assets/combine_multiple_audiences5.png)

### Da utilizzare nel reporting {#open-reporting}

È possibile creare un pubblico combinato specifico nella pagina **[!UICONTROL Obiettivi e impostazioni]** dell&#39;attività da utilizzare nel reporting.

1. Durante la modifica o la creazione di una [attività](/help/main/c-activities/activities.md), nella pagina **[!UICONTROL Obiettivi e impostazioni]**, fai clic sull&#39;icona **[!UICONTROL Aggiungi pubblico]** per visualizzare la pagina **[!UICONTROL Aggiungi pubblico]**.

   ![combina_più_tipi di pubblico6 immagine](assets/combine_multiple_audiences6.png)

### Durante la modifica di un’attività {#open-editing}

È possibile creare un pubblico combinato specifico durante la modifica di un’attività esistente.

1. Apri l’attività per la modifica in uno dei seguenti modi:

   * Dalla pagina **[!UICONTROL Attività]**, passa il mouse sull&#39;attività desiderata, quindi fai clic sull&#39;icona **[!UICONTROL Modifica]**.
   * Fai clic sull&#39;attività desiderata per aprirla, quindi fai clic su **[!UICONTROL Modifica attività]**.

1. Fai clic su **[!UICONTROL Configura]** > **[!UICONTROL Tipi di pubblico]** > **[!UICONTROL Più tipi di pubblico]**.

   ![Configura > Tipi di pubblico > Più tipi di pubblico](assets/combine_multiple_audiences7.png)

1. Fai clic sull&#39;icona altre opzioni (tre puntini di sospensione verticali) accanto al pubblico corrente dell&#39;attività, quindi fai clic su **[!UICONTROL Cambia pubblico]**.

   ![Cambia pubblico](assets/combine_multiple_audiences8.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-combining-multiple-audiences.md}}
