---
keywords: server di tracciamento di analytics;A4T;debugger di Adobe Experience Cloud;debugger di Adobe Experience Platform;origine per la generazione di rapporti;strumenti per sviluppatori
description: Scopri come specificare un server di tracciamento di Analytics per le attività che utilizzano Analytics per [!DNL Target] (A4T) con una versione precedente di at.js.
title: Utilizzare un server di tracciamento di Analytics
feature: Analytics for Target (A4T)
role: User, Developer
level: Intermediate
exl-id: 8066d6a6-661e-428b-9d5c-18537a80fb43
TQID: 'https://experienceleague.adobe.com/mJM5kZPQfnWodzwQ3qDKxu1e1Oq2Y53fA2LpSB4SVSc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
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
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 8%
---
# Usa un server di tracciamento [!DNL Analytics] {#analytics-tracking-server}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri quando è necessario specificare un server di tracciamento [!DNL Analytics] per le attività A4T, come identificarlo e dove immetterlo.

>[!ENDSHADEBOX]

Le attività che utilizzano [!DNL Adobe Analytics] per [!DNL Adobe Target] (A4T) con una versione precedente di at.js richiedono un server di tracciamento [!DNL Analytics]. Per garantire che i dati di [!DNL Target] vadano nella posizione corretta in [!DNL Analytics], A4T richiede che un server di tracciamento [!DNL Analytics] sia inviato in tutte le chiamate a Modstats da [!DNL Target]. Per le implementazioni che utilizzano più server di tracciamento, utilizzare [!DNL Adobe Experience Platform Debugger] o gli strumenti per sviluppatori del browser per determinare il server di tracciamento corretto per l&#39;attività.

>[!NOTE]
>
>Non è necessario specificare un server di tracciamento durante la creazione dell’attività con at.js versione 0.9.1 (o successiva). La libreria at.js invia automaticamente i valori del server di tracciamento a [!DNL Target], pertanto il campo **[!UICONTROL Server di tracciamento]** nella pagina **[!UICONTROL Obiettivi e impostazioni]** può essere lasciato vuoto durante la creazione dell&#39;attività.

Il team [!DNL Target] supporta sia at.js 1.*x* che at.js 2.*x*. Esegui l’aggiornamento alla versione più recente di una delle versioni principali di at.js per assicurarti che sia in esecuzione una versione supportata. Per ulteriori informazioni, consulta [Dettagli della versione at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=it){target=_blank}.

## Tracciamento dei tipi di server {#tracking-server-types}

Il nome host di una richiesta identifica il server di tracciamento. Nella tabella seguente sono descritti i tipi di server di tracciamento.

| Tipo | Come riconoscerlo | Esempio |
|---|---|---|
| Server di tracciamento di prime parti | Il nome host della richiesta corrisponde al dominio della pagina. | In `adobe.com`, `adobe.com` è il server di tracciamento di prime parti. |
| Server di tracciamento di terze parti | Il nome host è in genere `[company].sc.omtrdc.net`, dove società è il nome della società e termina sempre in `sc.omtrdc.net`. | `[company].sc.omtrdc.net` |
| Implementazione CNAME | Un server di tracciamento di prima parte CNAME. | `sstats.adobe.com` per una richiesta https (secure). `stats.adobe.com` per una pagina http (non protetta). |

## Trovare il server di tracciamento {#find-tracking-server}

Visualizza il server di tracciamento in una pagina in cui viene consegnata l’attività, per assicurarti che sia selezionato il server di tracciamento corretto. È inoltre possibile specificare un server di tracciamento predefinito per ogni account. Contatta l&#39;assistenza clienti per specificare o modificare l&#39;impostazione predefinita.

### Utilizzare il debugger {#use-debugger}

1. Dalla pagina in cui viene creata l&#39;attività, apri [!DNL Adobe Experience Platform Debugger].

   Se il debugger non è installato, vedere [Panoramica di Adobe Experience Platform Debugger](https://experienceleague.adobe.com/docs/platform-learn/data-collection/debugger/overview.html?lang=it).

1. Fai clic su **[!UICONTROL Analytics]** nel menu di navigazione a sinistra. Il server di tracciamento [!DNL Analytics] si trova nella sezione **[!UICONTROL Hostname]** del debugger.

   ![Immagine Screen_DebuggerTrackServ](assets/Screen_DebuggerTrackServ.png)

### Utilizzare il browser Developer Tools {#use-developer-tools}

1. Dalla pagina in cui viene creata l’attività, apri gli Strumenti per sviluppatori del browser. In Google Chrome, fai clic sui tre puntini di sospensione verticali nell&#39;angolo superiore destro > **Altri strumenti** > **Strumenti per sviluppatori**.

   ![Strumenti per sviluppatori Chrome](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-dev-tools.png)

1. Fare clic sulla scheda **[!UICONTROL Rete]**.

1. Filtra per `/ss,` per visualizzare le richieste [!DNL Analytics]. Il server di tracciamento è il nome host della richiesta.

   ![Strumenti per sviluppatori Chrome con /ss search](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-search.png)

## Immetti il server di tracciamento {#enter-tracking-server}

Una volta identificato il server di tracciamento, inseriscilo nelle impostazioni dell’attività.

1. Copiare l&#39;intero contenuto del campo.

1. Nella sezione **[!UICONTROL Impostazioni reporting]** della pagina **[!UICONTROL Obiettivi e impostazioni]** dell&#39;attività, incolla le informazioni sul server di tracciamento nel campo **[!UICONTROL Server tracciamento]**.

   >[!NOTE]
   >
   >Seleziona **[!UICONTROL Analytics]** come **[!UICONTROL Source]** per la generazione di rapporti per l&#39;attività in modo che il campo **[!UICONTROL Server di tracciamento]** sia disponibile.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-analytics-tracking-server.md}}
