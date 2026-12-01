---
keywords: A4T;Adobe Analytics;attività basata su Analytics;suite di rapporti di Analytics;suite di rapporti;integrazione di Analytics Target;configurare suite di rapporti;at.js;atjs;adobe experience platform web sdk;aep web sdk;platform web sdk
description: Scopri i passaggi necessari per implementare Analytics per [!DNL Target] (A4T) in Adobe [!DNL Target] e Adobe Analytics.
title: Implementazione di Analytics per [!DNL Target]
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: b5269b9e-01ef-449a-bb03-3dcc2cd68af7
TQID: 'https://experienceleague.adobe.com/1e51ngQ1R8qogTPpEQ-mNo601s7zq2DGgKi62VhnfYA'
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
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '1048'
ht-degree: 4%
---
# Implementazione di Analytics per [!DNL Target] {#a4t-implementation}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri i passaggi per implementare [!DNL Analytics for Target] (A4T) con [!DNL Adobe Experience Platform Web SDK] o con at.js.

>[!ENDSHADEBOX]

L&#39;implementazione di [!DNL Adobe Analytics] come origine per la generazione di rapporti per [!DNL Adobe Target] (A4T) richiede diversi passaggi. I passaggi dipendono dal fatto che A4T sia implementato con [[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=it) o con at.js.

## ![Badge Adobe Experience Platform Web SDK](/help/main/assets/platform.png) Passaggi di implementazione per Adobe Experience Platform Web SDK {#platform}

I passaggi seguenti distribuiscono l’integrazione a un sito che utilizza Platform Web SDK.

1. Richiedi provisioning per [!DNL Analytics] e [!DNL Target]. È necessario eseguire il provisioning dell’account prima di implementare A4T. [Utilizzare questo modulo per richiedere il provisioning](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}.

1. Imposta le autorizzazioni utente. I requisiti dell&#39;account utente devono essere soddisfatti prima che un&#39;attività basata su [!DNL Analytics] possa essere creata in [!DNL Target]. Consulta [Requisiti delle autorizzazioni utente](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

1. Creare una configurazione Edge in [!DNL Adobe Experience Platform] utilizzando lo strumento di configurazione Edge. Per la configurazione, vedere [Creare e configurare gli stream di dati](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=it).

1. [Installa](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=it) e [configura](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/configuring-the-sdk.html?lang=it) Platform Web SDK nelle pagine del sito. SDK offre [!DNL Target] esperienze e applica [!DNL Analytics] a scopo di tracciamento e analisi.

1. Abilita le opzioni di reporting. Nell&#39;interfaccia utente [!DNL Target], fai clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Generazione rapporti]**, quindi scegli **[!UICONTROL Seleziona per attività]** o **[!UICONTROL Adobe Analytics]**.

   * **[!UICONTROL Seleziona per attività]** consente di scegliere tra [!DNL Target] e [!DNL Analytics] al momento della creazione di ogni attività.
   * **[!UICONTROL Adobe Analytics]** imposta [!DNL Analytics] come origine per la generazione di rapporti per tutte le attività create.

## ![Badge at.js](/help/main/assets/atjs.png) passaggi per l&#39;implementazione di at.js {#section_73961BAD5BB4430A95E073DE5C026277}

I passaggi seguenti distribuiscono l’integrazione a un sito che utilizza at.js. Le versioni richieste della libreria sono elencate in [Requisiti di implementazione](/help/main/c-integrating-target-with-mac/a4t/before-implement.md#section_A0D2EF18033D4C3997B08A6EBB34C17A).

1. Richiedi provisioning per [!DNL Analytics] e [!DNL Target]. Dopo che [!DNL Analytics] è stato implementato come origine per la generazione di rapporti per [!DNL Target], è necessario eseguire il provisioning dell&#39;account. [Utilizzare questo modulo per richiedere il provisioning](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}.

1. Imposta le autorizzazioni utente. Prima di creare un&#39;attività basata su [!DNL Analytics] in [!DNL Target], è necessario soddisfare i requisiti dell&#39;account utente. Consulta [Requisiti delle autorizzazioni utente](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

1. Implementa il servizio ID visitatore di Experience Cloud, che identifica gli utenti nelle soluzioni [!DNL Adobe Experience Cloud]. Implementa o esegui la migrazione alla versione richiesta del servizio ID visitatore di Experience Cloud.

   Per le istruzioni di installazione, consulta [Implementare il servizio Experience Cloud ID per Target](https://experienceleague.adobe.com/docs/id-service/using/implementation/setup-target.html?lang=it) nella documentazione del *servizio ID visitatore di Experience Cloud*.

1. Aggiorna AppMeasurement per JavaScript o s_code. Implementa o esegui la migrazione alla versione richiesta di appMeasurement.js.

   Per una nuova implementazione, vedere [Panoramica sull&#39;implementazione di JavaScript](https://experienceleague.adobe.com/docs/analytics/implementation/js/overview.html?lang=it) nella *Guida all&#39;implementazione di Analytics*. Per una migrazione, consulta [Migrazione ad AppMeasurement per JavaScript](https://experienceleague.adobe.com/docs/analytics/implementation/js/migrate-from-hcode.html?lang=it) nella stessa guida.

1. Scarica e aggiorna at.js. Implementa o esegui la migrazione alla versione richiesta di at.js utilizzando l’account di produzione. Non sono richieste modifiche nel codice.

1. Ospita at.js. Se at.js è stato distribuito in precedenza, sostituisci il file esistente con la versione aggiornata. In caso contrario, ospita il file insieme al servizio ID visitatore e i file di AppMeasurement for JavaScript. Questi file devono essere ospitati in un server web accessibile a tutte le pagine del sito. Il percorso di questi file è necessario nel passaggio successivo.

1. Fai riferimento a at.js in tutte le pagine del sito. Includi at.js sotto VisitorAPI.js aggiungendo la seguente riga di codice al tag in ogni pagina:

   ```javascript
   <script language="JavaScript" type="text/javascript"
   src="http://INSERT-DOMAIN-AND-PATH-TO-CODE-HERE/at.js"></script>
   ```

   VisitorAPI.js deve essere caricato prima di at.js. Quando un file at.js esistente viene aggiornato, verifica l’ordine di caricamento.

   Per impostazione predefinita, l&#39;identificatore SDID passato dalla pagina unisce automaticamente nel backend le richieste di [!DNL Target] e [!DNL Analytics]. È inoltre possibile controllare come e quando i dati di analisi relativi a [!DNL Target] vengono inviati a [!DNL Analytics] per il reporting. Per rinunciare all’unione predefinita, utilizza uno dei seguenti approcci. Le versioni di at.js precedenti alla 2.1 non le supportano.

   +++ Invia il payload per ogni richiesta (impostazione globale)

   Imposta **analyticsLogging = client_side** tramite **window.targetGlobalSettings**.

   Ad esempio:

   ```javascript
   window.targetGlobalSettings = {
     analyticsLogging: "client_side"
   };
   ```

   Questa configurazione ha un effetto globale: ogni chiamata effettuata da at.js invia **analyticsLogging: &quot;client_side&quot;** nelle [!DNL Target] richieste e viene restituito un payload di Analytics per ogni richiesta. Il payload restituito ha il seguente formato:

   ```javascript
   "analytics": {
     "payload": {
         "pe": "tnt",
         "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
     }
   }
   ```

   Il payload può quindi essere inoltrato a [!DNL Analytics] tramite l&#39;[API di inserimento dati](https://helpx.adobe.com/it/analytics/kb/data-insertion-api-post-method-adobe-analytics.html). Per le attività Allocazione automatica e Targeting automatico, è necessario inoltrare anche il sessionId. Per ulteriori informazioni, consulta [Generazione rapporti di Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=it){target=_blank} nella guida *SDK per Adobe Target*.

   +++

   +++ Inviare il payload per una singola chiamata (su richiesta)

   Se non desideri usare un&#39;impostazione globale e preferisci un approccio di tipo on-demand, usa la funzione at.js [getOffers()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffers-atjs-2.html){target=_blank} e passa **analyticsLogging: &quot;client_side&quot;**. Il payload di Analytics viene restituito solo per questa chiamata e il backend [!DNL Target] non inoltra il payload a [!DNL Analytics]. Con questo approccio, il payload viene restituito solo quando specificato, anziché per impostazione predefinita per ogni richiesta at.js [!DNL Target].

   Ad esempio:

   ```javascript
   adobe.target.getOffers({
     request: {
       experienceCloud: {
         analytics: {
           logging: "client_side"
         }
       },
       prefetch: {
         mboxes: [{
           index: 0,
           name: "a1-serverside-xt"
         }]
       }
     }
   })
   .then(console.log)
   ```

   Questa chiamata richiama una risposta da cui è possibile estrarre il payload di Analytics. La risposta si presenta come segue:

   ```javascript
   {
     "prefetch": {
       "mboxes": [{
         "index": 0,
         "name": "a1-serverside-xt",
         "options": [{
           "content": "<img src=\"http://s7d2.scene7.com/is/image/TargetAdobeTargetMobile/L4242-xt-usa?tm=1490025518668&fit=constrain&hei=491&wid=980&fmt=png-alpha\"/>",
           "type": "html",
           "eventToken": "n/K05qdH0MxsiyH4gX05/2qipfsIHvVzTQxHolz2IpSCnQ9Y9OaLL2gsdrWQTvE54PwSz67rmXWmSnkXpSSS2Q==",
           "responseTokens": {
             "profile.memberlevel": "0",
             "geo.city": "bucharest",
             "activity.id": "167169",
             "experience.name": "USA Experience",
             "geo.country": "romania"
           }
         }],
         "analytics": {
           "payload": {
             "pe": "tnt",
             "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
           }
         }
       }]
     }
   }
   ```

   Il payload può quindi essere inoltrato a [!DNL Analytics] tramite l&#39;[API di inserimento dati](https://helpx.adobe.com/it/analytics/kb/data-insertion-api-post-method-adobe-analytics.html).

   +++

1. Convalida l’implementazione. Dopo l&#39;aggiornamento delle librerie JavaScript, caricare le pagine per confermare che i valori dei parametri `mboxMCSDID` nelle chiamate [!DNL Target] corrispondano al valore del parametro `sdid` nella chiamata di visualizzazione pagina [!DNL Analytics]. La conferma della corrispondenza è particolarmente importante nelle applicazioni a pagina singola, in cui l’ordine delle chiamate non è sempre prevedibile.

   >[!NOTE]
   >
   >La corrispondenza di questi valori è necessaria per il corretto funzionamento di A4T.

1. (Facoltativo) Rimuovi il codice di integrazione precedente. Adobe consiglia di rimuovere l’integrazione precedente per semplificare l’implementazione ed eliminare la necessità di risolvere eventuali discrepanze tra i sistemi. Qualsiasi codice distribuito per una precedente integrazione tra SC e T&amp;T può essere rimosso, incluso `mboxLoadSCPlugin`.

1. Abilita le opzioni di reporting. Nell&#39;interfaccia utente [!DNL Target], fai clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Generazione rapporti]**, quindi scegli **[!UICONTROL Seleziona per attività]** o **[!UICONTROL Adobe Analytics]**.

   * **[!UICONTROL Seleziona per attività]** consente di scegliere tra [!DNL Target] e [!DNL Analytics] al momento della creazione di ogni attività.
   * **[!UICONTROL Adobe Analytics]** imposta [!DNL Analytics] come origine per la generazione di rapporti per tutte le attività create.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4timplementation.md}}
