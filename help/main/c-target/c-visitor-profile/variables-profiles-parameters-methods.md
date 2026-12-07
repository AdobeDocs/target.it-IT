---
keywords: variabili;profili;parametri;profili incorporati;metodi;variabili URL;profili geo;profili di terze parti;variabili mbox;variabili di campagna;attributi dei clienti
description: Visualizza un elenco di vari profili, variabili e parametri utili negli script di profilo in Adobe Target.
title: Quali profili, variabili e parametri vengono utilizzati in [!DNL Target]?
feature: Audiences
role: User, Developer
level: Experienced
exl-id: 96ef9a56-fe76-428e-a164-c01829fdf45d
TQID: https://experienceleague.adobe.com/YMF4eXnu758kloK--c2mBzP-rwLBNRO2jLoV6s-P5JM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '743'
ht-degree: 41%
---
# Glossario di profili e variabili {#profile-variable-glossary}

>[!BEGINSHADEBOX]

**In questa pagina:** Trovare i profili, le variabili e i parametri incorporati che sono utili negli script di profilo in [!DNL Adobe Target].

>[!ENDSHADEBOX]

Questa pagina elenca profili, variabili e parametri utili negli script di profilo.

## Profili incorporati {#built-in-profiles}

### Profili utente {#user-profiles}

| Profilo | Note |
|--- |--- |
| user.activeActivities<br>user.activeCampaigns | Restituisce l&#39;ID della campagna per tutte le campagne/attività a cui l&#39;utente è iscritto, anche se l&#39;utente non ha interagito con la campagna/attività nella sessione corrente. |
| user.pcId |  |
| User.sessionId |  |
| user.categoryAffinity |  |
| user.categoryAffinities | Restituisce un array delle affinità che un visitatore ha popolato |
| user.isFirstSession |  |
| user.isNewSession |  |
| user.daysSinceLastVisit |  |
| User.browser | Agente utente |
| user.browserType | Restituisce il tipo di browser, ad esempio safari, chrome e così via. |
| user.parameter | Attributi permanenti del profilo creati dagli script di profilo. Fa riferimento anche a profili di &quot;sistema&quot; come geolocalizzazione, conteggio delle visite e così via. |

### Profili intestazione richiesta {#header-profiles}

| Profilo | Note |
|--- |--- |
| User.header | Tutti i profili `user.header` sono incorporati dai dati di intestazione di richiesta mbox |
| user.header(&#39;x-forwarded-for&#39;) | L&#39;indirizzo IP pubblico della connessione di rete che in cui si trova il visitatore.<br>Questo indirizzo può essere ottenuto in diversi modi, ad esempio [whatismyip.com](https://www.whatismyip.com/). L&#39;indirizzo IP non è l&#39;indirizzo NAT (indirizzo interno), che inizia con 10., 192.168. o 172.<br>Nota: user.header(&#39;x-cluster-client-ip&#39;) è stato dichiarato obsoleto. |
| user.header(&#39;host&#39;) | Hostname del sito web |
| user.header(&#39;cookie&#39;) | Dati cookie del visitatore |
| user.header(&#39;user-agent&#39;) | Agente utente del browser del visitatore |
| user.header(&#39;accept-language&#39;) | Lingua del visitatore |
| user.header(&#39;accept-encoding&#39;) | Codifica del carattere del visitatore |
| user.header(&#39;accept&#39;) | Lingua del visitatore e codifica del carattere |
| user.header(&#39;connection&#39;) | Connessione server. Ad esempio: keep-live |
| user.header(&#39;referrer&#39;) | URL del sito web della pagina corrente del visitatore. Non funziona per Internet Explorer. |

### Metodi {#methods}

| Metodo | Note |
|--- |--- |
| user.getLocal(&#39;param_name&#39;); | Recuperare il valore impostato utilizzando `user.setLocal`. |
| user.setLocal(&#39;param_name&#39;,&#39;value&#39;) | Crea valori di profilo persistenti all’interno di uno script di profilo. Questi valori persistono come uno script di profilo, ma sono accessibili solo all’interno dello script in cui sono stati impostati. |
| user.get(&#39;param_name&#39;) |  |
| profile.get(&#39;param_name&#39;) | Il modo corretto per ottenere un parametro di profilo da utilizzare in uno script di profilo è il metodo profile.get(&#39;param_name&#39;). |
| profile.param(&#39;param_name&#39;); |  |
| profile.parameter(&#39;parameter_name&#39;); | Parametri mbox che sono resi persistenti a causa del loro profilo.  Prefisso. |

### Altri profili {#other-profiles}

| Profilo | Note |
|--- |--- |
| profile.browserTime | Ora locale del browser del visitatore. Per l&#39;ora di sistema, creare un nuovo oggetto di data nello script del profilo |
| profile.averageDaysBetweenVisits |  |
| profile.sessionCount |  |
| profile.mobile.isTablet | Il dispositivo del visitatore è un tablet.<P>**NOTA**: questo profilo sostituisce l&#39;elemento legacy obsoleto. Il browser legacy è una categoria di pubblico iPad. Per ulteriori informazioni, vedere [Browser](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts). |
| profile.mobile.isMobilePhone | Il dispositivo visitatore è un telefono cellulare.<P>**NOTA**: questo profilo sostituisce l&#39;elemento legacy obsoleto. Il browser legacy è una categoria di pubblico iPhone. Per ulteriori informazioni, vedere [Browser](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts). |
| parameter= | Termine generico per valori aggiuntivi passati con una mbox, di solito come coppie nome/valore. Non persistente a meno che non sia fatto con `profile.parameter` o `user.parameter`. |

## Variabili URL {#url-variables}

| `landing` | `referrer` | `page` |
|---|---|---|
| `landing.url` | `referrer.url` | `page.url` |
| `landing.domain` | `referrer.domain` | `page.domain` |
| `landing.protocol` | `referrer.protocol` | `page.protocol` |
| `landing.param` | `referrer.param` | `page.param` |
| `landing.query` | `referrer.query` | `page.query` |

## Profili carrier geo e mobili {#geo-profiles}

Sono disponibili i seguenti profili. Per ulteriori informazioni, consulta [Geo](/help/main/c-target/c-audiences/c-target-rules/geo.md#profile-scripts-tokens).

* `profile.geolocation.country`
* `profile.geolocation.state`
* `profile.geolocation.city`
* `profile.geolocation.zip`
* `profile.geolocation.dma`
* `profile.geolocation.domainName`
* `profile.geolocation.ispName`
* `profile.geolocation.connectionSpeed`
* `profile.geolocation.mobileCarrier`
* `profile.geolocation.latitude`
* `profile.geolocation.longitude`

## Variabili mbox {#mbox-variables}

| Variabile | Note |
|--- |--- |
| `mbox.name` |  |
| mbox.param(&#39;param_name&#39;) |  |
| I parametri passano automaticamente con ogni richiesta:<ul><li>mbox.param(&#39;browserHeight&#39;)</li><li>mbox.param(&#39;browserTimeOffset&#39;)</li><li>mbox.param(&#39;browserWidth&#39;)</li><li>mbox.param(&#39;colorDepth&#39;)</li><li>mbox.param(&#39;mboxXDomain&#39;)</li><li>mbox.param(&#39;mboxTime&#39;)</li><li>mbox.param(&#39;screenHeight&#39;)</li><li>mbox.param(&#39;screenWidth&#39;)</li></ul> |  |
| Parametri passati con mbox di ordine:<ul><li>mbox.param(&#39;orderId&#39;)</li><li>mbox.param(&#39;orderTotal&#39;)</li><li>mbox.param(&#39;productPurchasedId&#39;)</li></ul> |  |
| mbox3rdPartyId | Parametro mbox per sincronizzare un ID cliente per mboxPCID di Target. Un ID cliente è un ID che un’azienda utilizza per monitorare i visitatori, ad esempio un ID del sistema di gestione delle relazioni con i clienti, un ID di iscrizione o qualcosa di simile. Questo ID può quindi essere utilizzato per aggiungere informazioni tramite le API di profilo e [Attributi del cliente](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=it){target=_blank}. |
| mboxPageValue | In ogni mbox chiamata alla pagina viene assegnato un valore. |
| mboxDebug | Utilizzato solo per informazioni di debug. Aggiunto all’URL della pagina in cui lo cerca at.js. |
| mboxOverride.browserIp | Imposta un geo diverso rispetto alla posizione effettiva per verificare come apparirebbe qualcosa in un’altra posizione. Vedi la nota seguente. |

>[!NOTE]
>
>L&#39;utilizzo dei parametri `mboxOverride` deve essere eseguito solo durante il test dell&#39;attività e non in produzione. L&#39;utilizzo di qualsiasi parametro `mboxOverride` può causare discrepanze nella generazione di rapporti quando si utilizza [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). Utilizza la [modalità di controllo qualità attività](/help/main/c-activities/c-activity-qa/activity-qa.md) durante il test per garantire che l&#39;attività funzioni come previsto prima di pubblicarla nell&#39;ambiente live.

## Attributi del cliente {#customer-attributes}

Gli attributi del cliente possono essere indicati in script di profilo, formattati come `crs.get('<Datasource Name>.<Attribute name>')`.

Questi attributi sono disponibili anche come token negli script di profilo e direttamente nelle offerte senza prima richiedere uno script di profilo. Il token deve essere nel formato: `${crs.datasourceName.attributeName}`. Tieni presente che gli spazi in `datasourceName` devono essere rimossi da qualsiasi chiamata API.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-variables-profiles-parameters-methods.md}}
