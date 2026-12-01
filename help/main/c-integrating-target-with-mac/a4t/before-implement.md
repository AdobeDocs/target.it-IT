---
keywords: Consigli
description: Scopri i requisiti di implementazione per Analytics per [!DNL Target] (A4T) e cosa considerare prima di implementare questa integrazione.
title: Prima di implementare A4T con at.js
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 1c98b20b-4dd1-4011-b0cd-5096471af095
TQID: 'https://experienceleague.adobe.com/KtHxPpwI1XiyK-Wz8BegBgsBfdPpcW8f9v08jCgVv0k'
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
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '929'
ht-degree: 8%
---
# Prima di implementare Analytics for Target (A4T) con at.js {#before-implement-a4t}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri le versioni della libreria, il passaggio di provisioning e le modifiche alla raccolta dati da rivedere prima di implementare [!DNL Analytics for Target] (A4T) con at.js.

>[!ENDSHADEBOX]

L&#39;abilitazione di [!DNL Adobe Analytics] come origine per la generazione di rapporti per [!DNL Adobe Target] (A4T) cambia diversi aspetti del processo di raccolta dati. L’esame delle sezioni seguenti aiuta a decidere se utilizzare l’integrazione e a valutarne l’impatto sui processi di reporting.

>[!NOTE]
>
>Questa pagina si applica solo alle implementazioni at.js. Per informazioni sull&#39;implementazione di [!UICONTROL Analytics for Target] (A4T) con [!DNL Adobe Experience Platform Web SDK], vedere [Registrazione di Adobe Analytics for Target (A4T) in Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/a4t/overview-a4t.html?lang=it){target=_blank}.

## Requisiti di implementazione {#section_A0D2EF18033D4C3997B08A6EBB34C17A}

L’integrazione di A4T richiede le seguenti versioni della libreria, o versioni più recenti. Le versioni richieste dipendono dall’utilizzo delle offerte di reindirizzamento con A4T e le righe seguono l’ordine delle operazioni.

| Libreria | Senza offerte di reindirizzamento | Con offerte di reindirizzamento |
|---|---|---|
| [!DNL Experience Cloud Visitor ID Service] (visitorAPI.js) | 1.8.0 | 2.3.0 |
| [!DNL Adobe Target] (at.js) | 0.9.1 | 1.6.2 |
| Adobe Analytics (appMeasurement.js) | 1.7.0 | 2.1 |

at.js 1.8.0+ e at.js 2.x+ non funzionano più con le versioni dell’API Visitor precedenti alla 2.5.0 per la trasmissione dei parametri di Adobe Audience Manager (AAM).

>[!NOTE]
>
>Le versioni elencate sono **minime** versioni di at.js necessarie per implementare A4T. Il team [!DNL Target] gestisce solo due versioni di [!DNL at.js]: la versione corrente e quella immediatamente precedente. Aggiornare [!DNL at.js] per eseguire una versione supportata. Per ulteriori informazioni su ciascuna versione, consulta [Dettagli sulla versione di at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=it){target=_blank}.

Le istruzioni di download e distribuzione per le librerie sono disponibili in [Implementazione di Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md). Per informazioni sull&#39;implementazione di A4T con [!DNL Platform Web SDK], vedere [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=it){target=_blank}.

## In corso di provisioning {#provisioning}

L&#39;integrazione è abilitata per le nuove attività quando [!DNL Analytics] è selezionato come origine per la generazione di rapporti. Le attività esistenti non vengono influenzate dopo le modifiche di implementazione descritte in questa pagina.

La configurazione di [!DNL Analytics] come origine per la generazione di rapporti per [!DNL Target] include diversi passaggi di implementazione, seguiti da un passaggio di provisioning. È consigliabile leggere l’intero processo prima di implementarlo. Una volta completati i passaggi, [!DNL Analytics] può essere utilizzato come origine per la generazione di rapporti una volta abilitata l&#39;integrazione per l&#39;account.

>[!IMPORTANT]
>
>Prima di poter utilizzare A4T, è necessario eseguire il provisioning dell’account per l’integrazione. Per richiedere il provisioning, utilizzare il [Modulo di provisioning integrazioni Marketing Cloud](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}. Il processo di previsionamento può richiedere fino a cinque giorni lavorativi.

### Pubblico condiviso {#shared-audiences}

Il modulo di provisioning include l&#39;opzione **[!UICONTROL Tipi di pubblico condivisi]** in &quot;[!UICONTROL Per quali funzionalità si richiede il provisioning]?&quot;. Prima di compilare il modulo, prendere nota delle informazioni riportate di seguito.

![Modulo di richiesta](/help/main/c-integrating-target-with-mac/a4t/assets/request-form.png)

La richiesta di **[!UICONTROL tipi di pubblico condivisi]** consente a [!UICONTROL Target] e [!UICONTROL Adobe Audience Manager] (AAM) di condividere informazioni, in questo caso tipi di pubblico.

>[!IMPORTANT]
>
>Questa integrazione tra [!UICONTROL Target] e AAM comporta costi aggiuntivi. Ogni chiamata [!UICONTROL Target] in AAM è fatturata.

## Modifiche alla raccolta dati {#data-collection-changes}

Le sezioni seguenti descrivono in che modo l&#39;integrazione influisce sull&#39;identificazione dei visitatori, sulla latenza dei dati [!DNL Analytics] e sull&#39;ID supplementare su cui si basa A4T.

### Servizio ID visitatori {#visitor-id-service}

[!DNL Visitor ID service] crea un [!DNL Visitor ID] condiviso in [!DNL Adobe Experience Cloud]. Non sostituisce l&#39;ID mboxPC [!DNL Target] o l&#39;UUID [!DNL Audience Manager], ma sostituisce il modo in cui [!DNL Analytics] identifica i nuovi visitatori. Quando il servizio è configurato correttamente, anche i visitatori di ritorno [!DNL Analytics] sono identificati dal loro vecchio ID [!DNL Analytics]. Inoltre, il mboxPCid [!DNL Target] rimane intatto, quindi nessun dato del profilo visitatore [!DNL Target] viene perso durante l&#39;aggiornamento a [!DNL Visitor ID service].

[!DNL Visitor ID service] deve essere eseguito prima del codice di pagina [!DNL Analytics] e [!DNL Target]. Assicurarsi che `VisitorAPI.js` venga visualizzato sopra i tag per tutte le altre soluzioni [!DNL Experience Cloud].

### Latenza {#section_9489BE6FD21641A4844E591711E3F813}

Dopo l&#39;abilitazione dell&#39;integrazione, la latenza di [!DNL Analytics] aumenta di 5-10 minuti. L&#39;aumento consente di archiviare i dati di [!DNL Analytics] e [!DNL Target] nello stesso hit, rendendo possibile la suddivisione delle attività per pagina e sezione del sito.

L&#39;aumento si riflette in tutti i servizi e gli strumenti [!DNL Analytics], inclusi i rapporti in tempo reale e in tempo reale, e si applica nei seguenti scenari:

* Per i flussi live, i rapporti in tempo reale, le richieste API e i dati correnti per le variabili di traffico, vengono ritardati solo gli hit con un ID dati supplementare.
* Per i dati correnti sulle metriche di conversione, i dati finalizzati e i feed di dati, tutti gli hit subiscono un ritardo di 5-7 minuti in più.

L&#39;aumento della latenza inizia dopo l&#39;implementazione del servizio ID visitatore [!DNL Experience Cloud], anche se l&#39;integrazione non è completamente implementata.

### ID supplementare {#section_2C1F745A2B7D41FE9E30915539226E3A}

Affinché A4T funzioni correttamente, ogni chiamata [!DNL Target] utilizzata da un&#39;attività A4T per inviare contenuto o registrare la metrica di obiettivo deve avere un hit [!DNL Analytics] corrispondente che condivida l&#39;ID supplementare.

Gli hit che contengono dati sia di [!DNL Analytics] che di [!DNL Target] contengono un ID dati supplementare. Questo ID è visibile nel [debugger di Adobe Experience Cloud](https://experienceleague.adobe.com/docs/debugger/using/experience-cloud-debugger.html?lang=it) come parametro `sdid`, ad esempio `sdid=2F3C18E511F618CC-45F83E994AEE93A0`. L’ID viene generato ogni volta che vengono soddisfatti i seguenti criteri:

* Il servizio ID visitatore è implementato.

Durante la [risoluzione dei problemi](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md), verifica che l&#39;ID supplementare sia presente in [!DNL Analytics] hit.

## Registrazione Analytics lato client {#client-side}

Quando at.js, [!DNL Experience Cloud Visitor ID Service] e appMeasurement.js si trovano nella pagina, [!DNL Analytics] e [!DNL Target] uniscono correttamente gli eventi nel backend a scopo di reporting e analisi, purché l&#39;ID supplementare corretto sia incluso dalla pagina. Per il corretto funzionamento di A4T non sono necessarie operazioni aggiuntive.

In alcuni casi, potrebbe essere necessario un maggiore controllo su quando e come i dati di analisi relativi a [!DNL Target] vengono inviati a [!DNL Analytics]. Ad esempio, è possibile utilizzare uno strumento di analisi interna per scopi interni, mentre i dati devono essere inviati anche a [!DNL Analytics] tramite tale strumento in modo che altri membri dell&#39;organizzazione possano continuare a utilizzare [!DNL Analytics] come origine per la generazione di rapporti visivi. Per ulteriori informazioni, consulta il passaggio che fa riferimento a at.js in tutte le pagine del sito in [Passaggi di implementazione per at.js](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#section_73961BAD5BB4430A95E073DE5C026277) in *Implementazione di Analytics for Target*.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-before-implement.md}}
