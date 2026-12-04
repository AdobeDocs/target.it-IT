---
keywords: token di risposta;token;plugins;plug-in;at.js;response;platform web sdk;google analytics
description: Scopri come utilizzare i token di risposta in Adobe [!DNL Target] per generare informazioni specifiche per il debug e l'integrazione con strumenti di terze parti.
title: Token di risposta
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: d0c1e914-3172-466d-9721-fe0690abd30b
TQID: https://experienceleague.adobe.com/Fm2VW0HmAPjf0ZCDawI-s1nPl3c-wjU-evhq-tSAKqA
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1693'
ht-degree: 9%
---
# Token di risposta {#response-tokens}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come i token di risposta restituiscono informazioni [!DNL Target] alla pagina, come attivarli e leggerne i valori, come inviare i dati a Google Analytics e come eseguire il debug.

>[!ENDSHADEBOX]

I token di risposta inviano automaticamente informazioni specifiche di [!DNL Adobe Target] alla pagina Web di un brand. Queste informazioni possono includere dettagli sull’attività, l’offerta, l’esperienza, il profilo utente, le informazioni geografiche e altro ancora. Questi dettagli forniscono dati di risposta aggiuntivi da condividere con strumenti interni o di terze parti o da utilizzare per il debug.

I token di risposta consentono di scegliere quali variabili (in coppie chiave-valore) inviare come parte di una risposta [!DNL Target]. Una variabile è abilitata con un parametro e viene quindi inviata con [!DNL Target] risposte, dove può essere convalidata in chiamate di rete. I token di risposta funzionano anche in modalità **[!UICONTROL Anteprima]**.

Una differenza chiave tra plug-in e token di risposta è che i plug-in forniscono JavaScript alla pagina che viene eseguita al momento della consegna, mentre i token di risposta forniscono un oggetto che può quindi essere letto e seguito con i listener di eventi. L’approccio del token di risposta è più sicuro e consente di sviluppare e mantenere più facilmente le integrazioni di terze parti.

{{permissions-update}}

## Requisiti {#requirements}

I token di risposta sono disponibili con [!DNL Platform Web SDK] versione 2.6.0 o successiva e con at.js versione 1.1 o successiva.

| SDK di destinazione | Azioni suggerite |
|---|---|
| [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=it){target=_blank} | Utilizzare [!DNL Platform Web SDK] versione 2.6.0 o successiva. Per informazioni sul download della versione più recente, vedere [Installare SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=it){target=_blank}. Per informazioni sulle nuove funzionalità in ogni versione, consulta [Note sulla versione](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=it). |
| [at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=it){target=_blank} | Utilizza at.js versione 1.1 o successiva. Per informazioni sul download della versione più recente, consulta [Scarica at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-without-a-tag-manager.html?lang=en){target=_blank}. Per informazioni sulle nuove funzionalità in ogni versione, consulta [Dettagli sulla versione di at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=it){target=_blank}.<br>I clienti che utilizzano at.js sono invitati a utilizzare i token di risposta e ad abbandonare i plug-in. Alcuni plug-in che si basano su metodi interni esistenti in mbox.js (ora obsoleto), ma non in at.js, vengono consegnati ma non hanno esito positivo. |

## Utilizzare i token di risposta {#using-response-tokens}

Un token di risposta viene inviato con le risposte [!DNL Target] solo dopo che è stato attivato, in modo che il relativo valore possa essere convalidato nelle chiamate di rete e utilizzato da strumenti interni o di terze parti.

1. Verificare che i requisiti siano soddisfatti: [!DNL Platform Web SDK] versione 2.6.0 (o successiva) o at.js versione 1.1 (o successiva).

1. In [!DNL Target], fare clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Token di risposta]**.

   s![Sezione Impostazioni generali](assets/response_token_create.png)

1. Attiva i token di risposta desiderati, ad esempio `activity.id` e `offer.id`.

   Per impostazione predefinita sono disponibili i seguenti parametri:

   <table>
   <thead><tr><th>Tipo</th><th>Parametro</th><th>Note</th></tr></thead>
   <tbody>
   <tr><td rowspan="9">Profili incorporati</td><td><code>profile.activeActivities</code></td><td>Restituisce una matrice di <code>activityIds</code> per cui il visitatore è qualificato. Viene incrementato man mano che gli utenti si qualificano. Ad esempio, in una pagina con due richieste [!DNL Target] che distribuiscono due attività diverse, la seconda richiesta include entrambe le attività.</td></tr>
   <tr><td><code>profile.isFirstSession</code></td><td>Restituisce “vero” o “falso”.</td></tr>
   <tr><td><code>profile.isNewSession</code></td><td>Restituisce “vero” o “falso”.</td></tr>
   <tr><td><code>profile.daysSinceLastVisit</code></td><td>Restituisce il numero di giorni dall’ultima visita del visitatore.</td></tr>
   <tr><td><code>profile.tntId</code></td><td>Restituisce il tntID del visitatore.</td></tr>
   <tr><td><code>profile.marketingCloudVisitorId</code></td><td>Restituisce l'ID visitatore di Experience Cloud del visitatore.</td></tr>
   <tr><td><code>profile.thirdPartyId</code></td><td>Restituisce l’ID di terze parti del visitatore.</td></tr>
   <tr><td><code>profile.categoryAffinity</code></td><td>Restituisce la categoria preferita del visitatore.</td></tr>
   <tr><td><code>profile.categoryAffinities</code></td><td>Restituisce una matrice delle prime 5 categorie del visitatore come stringhe.</td></tr>
   <tr><td>Attività</td><td><code>activity.name</code><br><code>activity.id</code><br><code>experience.name</code><br><code>experience.id</code><br><code>offer.name</code><br><code>offer.id</code></td><td>Dettagli dell’attività corrente.<br>I valori dei parametri delle offerte vengono valutati a livello di esperienza.</td></tr>
   <tr><td>Geo</td><td><code>geo.country</code><br><code>geo.countryCode</code><br><code>geo.state</code><br><code>geo.city</code><br><code>geo.zip</code><br><code>geo.dma</code><br><code>geo.domainName</code><br><code>geo.ispName</code><br><code>geo.connectionSpeed</code><br><code>geo.mobileCarrier</code></td><td>Consulta <a href="/help/main/c-target/c-audiences/c-target-rules/geo.md">Geo</a> per ulteriori informazioni sull’utilizzo del geotargeting nelle attività.</td></tr>
   <tr><td rowspan="2">Metodo di allocazione traffico<br>(si applica solo alle attività <b>[!UICONTROL Targeting automatico]</b> e <b>[!UICONTROL Automated Personalization]</b>.)</td><td><code>experience.trafficAllocationId</code></td><td>Restituisce 0 se un visitatore ha ricevuto un’esperienza dal traffico "di controllo" e 1 se un visitatore ha ricevuto un’esperienza dalla distribuzione del traffico "mirata".</td></tr>
   <tr><td><code>experience.trafficAllocationType</code></td><td>Restituisce "control" o "targeting".</td></tr>
   </tbody>
   </table>

   Nell’elenco vengono visualizzati anche gli attributi del profilo utente e gli attributi del cliente.

   >[!NOTE]
   >
   >I parametri con caratteri speciali non vengono visualizzati nell’elenco. Sono supportati solo caratteri alfanumerici e il trattino basso.

1. Se necessario, aggiungere un parametro di profilo che non è stato passato tramite una richiesta [!DNL Target] e quindi non è stato caricato nell&#39;interfaccia utente [!DNL Target], per utilizzarlo come token di risposta. Fare clic su **[!UICONTROL Aggiungi token di risposta]**, specificare il nome del token, quindi fare clic su **[!UICONTROL Attiva]**.
1. Crea un’attività.

## Ascoltare le risposte e leggere i token di risposta {#listen}

Il processo di ascolto delle risposte [!DNL Target] e di lettura dei token di risposta varia a seconda che l&#39;implementazione utilizzi [!DNL Platform Web SDK] o at.js.

### ![Badge Adobe Experience Platform Web SDK](/help/main/assets/platform.png) [!DNL Platform Web SDK] utilizzando la classe di oggetti Handle {#platform-web-sdk}

Utilizzare la classe Handle object, che contiene un oggetto metadati e un oggetto dati, per ascoltare le risposte [!DNL Target] e leggere i token di risposta.

Nell&#39;esempio di risposta seguente viene aggiunto un gestore eventi personalizzato [!DNL Platform Web SDK] direttamente alla pagina HTML. Nella tabella vengono illustrati gli oggetti utilizzati nel codice.

| Oggetto | Informazioni |
|---|---|
| Tipo: Personalization.decision | Se la decisione è stata presa dal provider [!DNL Target] o Offer Decisioning. |
| DecisionProvider - TGT | TGT-[!DNL Target]. [!DNL Target] fornisce alla pagina i metadati e i valori del token di risposta. |
| Meta | Metadati passati alla pagina. |
| Dati | Valori dei metadati passati alla pagina. |

```html
<html>

<head>
 ...
 <script src="alloy.js"></script>
 <script>
  {
   "requestId": "4d0a7cfd-952c-408c-b3b8-438edc38250a",
   "handle": [{
    "type": "personalization:decisions",
    "payload": [{
     "id": "....",
     "scope": "__view__",
     "scopeDetails": {
      "decisionProvider": "TGT",
      "activity": {
       "id": "..."
      },
      "experience": {
       "id": "...."
      }
     },
     "items": [{
      "id": "123",
      "schema": "https://ns.adobe.com/personalization/dom-action",
      "meta": {
       "activity.id": "...",
       "activity.name": "...",
       "profile.foo": "...",
       "profile.bar": "..."
      },
      "data": {
       "id": "123",
       "type": "setHtml",
       "selector": "#foo",
       "prehidingSelector": "#foo",
       "content": "<div>Hello world</div>"
      }
     }]
    }]
   }]
  }
  });
 </script>
</head>

<body>
 ...
</body>

</html>
```

### ![Badge at.js](/help/main/assets/atjs.png) at.js utilizzando eventi personalizzati {#atjs-custom-events}

Utilizza [eventi personalizzati at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/atjs-custom-events.html?lang=en){target=_blank} per ascoltare la risposta [!DNL Target] e leggere i token di risposta.

Il codice di esempio seguente aggiunge un gestore di eventi personalizzati di [!DNL at.js] direttamente alla pagina HTML:

```html
<html> 
  <head> 
    .... 
    <script src="at.js"></script> 
    <script> 
      document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) { 
        console.log("Request succeeded", e.detail); 
      }); 
    </script> 
  <head> 
  <body> 
  ... 
  </body> 
</html>
```

## Domande frequenti sui token di risposta {#response-token-faqs}

+++ Quale ruolo è necessario per attivare o disattivare i token di risposta?

I token di risposta possono essere attivati o disattivati solo dagli utenti con il ruolo [!DNL Target] **[!UICONTROL Amministratore]**.

+++

+++ Cosa succede se eseguo [!DNL Platform Web SDK] 2.6.0 (o versione precedente)?

Non è possibile accedere ai token di risposta.

+++

+++ Cosa succede se eseguo at.js 1.0 (o versione precedente)?

I token di risposta sono visibili, ma at.js non può utilizzarli.

+++

+++ Posso avere [!DNL Target Classic] plug-in e token di risposta attivi contemporaneamente?

Plug-in e token di risposta sono disponibili in parallelo. Tuttavia, i plug-in diventeranno obsoleti in futuro.

+++

+++ I token di risposta vengono consegnati tramite tutte le risposte [!DNL Target] o solo tramite le risposte [!DNL Target] che distribuiscono un&#39;attività?

I token di risposta vengono consegnati solo tramite [!DNL Target] risposte che forniscono un&#39;attività.

+++

+++ Il mio plug-in [!DNL Target Classic] include JavaScript. Come posso replicarne la funzionalità utilizzando i token di risposta?

Durante la migrazione ai token di risposta, questo tipo di JavaScript deve essere mantenuto nella soluzione di base di codice o di gestione dei tag. Il codice può essere attivato con [!DNL Platform Web SDK] o [!DNL at.js] eventi personalizzati, trasmettendo i valori del token di risposta alle funzioni JavaScript.

+++

+++ Perché il mio profilo o il parametro Attributi del cliente non viene visualizzato nell’elenco dei token di risposta?

[!DNL Target] aggiorna normalmente i parametri ogni 15 minuti. L’aggiornamento dipende dall’azione dell’utente e i dati vengono aggiornati solo quando viene visualizzata la pagina dei token di risposta. Quando i parametri non vengono visualizzati nell&#39;elenco dei token di risposta, [!DNL Target] non ha ancora aggiornato i dati.

Un parametro, inoltre, non viene visualizzato nell’elenco se contiene caratteri diversi dai caratteri alfanumerici e dai caratteri di sottolineatura. Attualmente sono supportati solo caratteri alfanumerici e il trattino basso.

+++

+++ Il token di risposta fornisce ancora contenuto se utilizza uno script di profilo eliminato o un parametro di profilo?

I token di risposta estraggono informazioni dai profili utente e quindi recapitano tali informazioni. L’eliminazione di uno script o di un parametro di profilo non rimuove le informazioni dai profili utente, che presentano ancora i dati corrispondenti allo script di profilo. Il token di risposta continua a distribuire il contenuto. Per gli utenti che non hanno tali informazioni salvate nei loro profili o per i nuovi visitatori, il token non viene consegnato perché i dati non sono presenti nei loro profili.

[!DNL Target] non disattiva automaticamente il token. Quando uno script di profilo viene eliminato e il token non deve più essere consegnato, disattiva il token.

+++

+++ Ho rinominato lo script del mio profilo. Perché il token che utilizza tale script è ancora attivo con il vecchio nome?

Come spiegato nella risposta precedente, i token di risposta funzionano sulle informazioni di profilo salvate per gli utenti. Anche quando uno script di profilo viene rinominato, gli utenti che hanno visitato il sito web hanno il valore dello script di profilo precedente salvato nei loro profili e il token continua a raccogliere tale valore precedente. Per distribuire il contenuto con il nuovo nome, disattiva il token precedente e attiva il nuovo token.

+++

+++ Quando vengono rimossi dall&#39;elenco gli attributi modificati?

[!DNL Target] aggiorna gli attributi a intervalli regolari e qualsiasi attributo non attivato viene rimosso durante il successivo aggiornamento. Tuttavia, un attributo che era stato attivato e poi rimosso rimane nell&#39;elenco degli attributi fino a quando non viene disattivato. Ad esempio, uno script di profilo utilizzato come token e quindi rimosso rimane nell’elenco fino a quando il token non viene disattivato. [!DNL Target] rimuove dall&#39;elenco solo gli attributi attivati quando vengono eliminati o rinominati.

+++

## Inviare dati a Google Analytics {#google-analytics}

Nelle sezioni seguenti viene descritto come inviare dati [!DNL Target] a Google Analytics 4. I dati inviati dai token di risposta possono essere inviati anche ad altre integrazioni di terze parti.

### ![Badge AEP](/help/main/assets/platform.png) invio di dati a Google Analytics tramite Platform Web SDK {#ga-platform-web-sdk}

I dati possono essere inviati a Google Analytics tramite [!DNL Platform Web SDK] versione 2.6.0 (o successiva) aggiungendo il seguente codice alla pagina HTML.

>[!NOTE]
>
>Verificare che la coppia chiave-valore del token di risposta si trovi nell&#39;oggetto `alloy("sendEvent"`.

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>
<script type="text/javascript">
    alloy("sendEvent", {
 
 
    })
    .then(({ renderedPropositions, nonRenderedPropositions }) => {
        // concatenate all the propositions
        const propositions = [...renderedPropositions, ...nonRenderedPropositions];
        // extractResponseTokens() extract the meta from item -> meta
        const tokens = extractResponseTokens(propositions);
        const activityNames = [];
        const experienceNames = [];
        const uniqueTokens = distinct(tokens);
    
    
        uniqueTokens.forEach(token => {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });
 
        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });
</script>
```

### ![Badge at.js](/help/main/assets/atjs.png) Invio di dati a Google Analytics tramite at.js {#ga-atjs}

I dati possono essere inviati a Google Analytics tramite at.js aggiungendo il seguente codice alla pagina HTML:

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>

<script type="text/javascript">
    document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) {
        var tokens = e.detail.responseTokens;

        if (isEmpty(tokens)) {
            return;
        }

        var activityNames = [];
        var experienceNames = [];
        var uniqueTokens = distinct(tokens);

        uniqueTokens.forEach(function(token) {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });

        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });

    function isEmpty(val) {
        return (val === undefined || val == null || val.length <= 0) ? true : false;
    }

    function key(obj) {
        return Object.keys(obj)
        .map(function(k) { return k + "" + obj[k]; })
        .join("");
    }

    function distinct(arr) {
        var result = arr.reduce(function(acc, e) {
            acc[key(e)] = e;
            return acc;
        }, {});

        return Object.keys(result)
        .map(function(k) { return result[k]; });
    }
</script>
```

## Eseguire il debug {#debugging}

È possibile eseguire il debug dei token di risposta con Google Analytics utilizzando il codice in [Invio di dati a Google Analytics tramite at.js](#ga-atjs).

L’equivalente del plug-in ttMeta a scopo di debug può essere creato aggiungendo il seguente codice alla pagina HTML:

```javascript
<script type="text/javascript" > 
  document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function (e) { 
    window.ttMETA= typeof(window.ttMETA)!="undefined" ? window.ttMETA : []; 
 
    var tokens=e.detail.responseTokens; 
 
    if (isEmpty(tokens)) { 
      return; 
    } 
     
    var uniqueTokens = distinct(tokens); 
 
    uniqueTokens.forEach(function(token) { 
      window.ttMETA.push({ 
        'CampaignName': token["activity.name"], 
        'CampaignId' : token["activity.id"], 
        'RecipeName': token["experience.name"], 
        'RecipeId': token["experience.id"], 
        'OfferId': token["offer.id"], 
        'OfferName': token["offer.name"], 
        'MboxName': e.detail.mbox}); 
      console.log(ttMETA); 
    }); 
  }); 
 
  function isEmpty(val){ 
    return (val === undefined || val == null || val.length <= 0) ? true : false; 
  } 
 
  function key(obj) { 
     return Object.keys(obj) 
    .map(function(k) { return k + "" + obj[k]; }) 
    .join(""); 
  } 
 
  function distinct(arr) { 
    var result = arr.reduce(function(acc, e) { 
      acc[key(e)] = e; 
      return acc; 
    }, {}); 
   
    return Object.keys(result) 
    .map(function(k) { return result[k]; }); 
  } 
</script>
```

## Video di formazione {#training-video}

+++ Token di risposta ed eventi personalizzati at. js

Nel video seguente viene illustrato come utilizzare i token di risposta e gli eventi personalizzati at.js per condividere le informazioni del profilo da [!DNL Target] a sistemi di terze parti.

L&#39;interfaccia utente del menu [!DNL Target] **[!UICONTROL Amministrazione]** (in precedenza **[!UICONTROL Configurazione]**) è stata riprogettata per fornire prestazioni migliori, ridurre il tempo di manutenzione necessario per il rilascio di nuove funzionalità e migliorare l&#39;esperienza utente nel prodotto. Le informazioni contenute nel video sono corrette, ma le opzioni si trovano in posizioni leggermente diverse. Nel video vengono menzionati `option.name` e `option.id`, che sono stati sostituiti rispettivamente con `offer.name` e `offer.id`.

>[!VIDEO](https://video.tv.adobe.com/v/326685?captions=ita)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-response-tokens.md}}
