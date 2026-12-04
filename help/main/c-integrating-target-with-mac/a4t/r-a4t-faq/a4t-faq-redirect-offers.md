---
keywords: faq;domande frequenti;analytics for target;a4T;reindirizzamento;offerte di reindirizzamento;adobe-mc-sdid;adobe_mc_ref
description: Risposte alle domande sull'utilizzo delle offerte di reindirizzamento durante l'utilizzo di Analytics per [!DNL Target] (A4T). A4T abilita il reporting di Analytics per le attività [!DNL Target].
title: Offerte di reindirizzamento - Domande frequenti su A4T
feature: Analytics for Target (A4T)
role: Developer, User
level: Intermediate, Experienced
exl-id: 4706057f-bd8b-4562-94e0-be22b2e19297
TQID: 'https://experienceleague.adobe.com/hB-Umhf7zuD0T13ArxfxId2JA1SAi7siLBdPQklWLmA'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1316'
ht-degree: 14%
---
# Offerte di reindirizzamento - Domande frequenti su A4T {#a4t-faq-redirect-offers}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri le risposte alle domande frequenti sull&#39;utilizzo delle offerte di reindirizzamento in attività che utilizzano [!DNL Analytics] come origine per la generazione di rapporti (A4T), inclusi i requisiti, i parametri degli URL di reindirizzamento e le discrepanze di dati.

>[!ENDSHADEBOX]

Questa pagina risponde alle domande frequenti sull&#39;utilizzo delle offerte di reindirizzamento quando [!DNL Adobe Analytics] viene utilizzato come origine per la generazione di rapporti per [!DNL Adobe Target] (A4T).

## Supporto e requisiti

+++ Supporto per le offerte di reindirizzamento in A4T

[!DNL Analytics for Adobe Target] (A4T) supporta [offerte di reindirizzamento](/help/main/c-experiences/c-manage-content/offer-redirect.md#task_33C80CD722564303B687948261484F94) con le seguenti implementazioni.

| Implementazione | Supporto |
|---|---|
| [!DNL at.js] | Sì. L&#39;implementazione deve soddisfare i requisiti minimi elencati in &quot;Requisiti minimi per le offerte di reindirizzamento con A4T&quot; per utilizzare le offerte di reindirizzamento in attività che utilizzano [!DNL Analytics] come origine per la generazione di rapporti. |
| [!DNL Adobe Experience Platform Web SDK] | Sì. A4T tramite [!DNL Platform Web SDK] supporta le offerte di reindirizzamento. |

+++

+++ Requisiti minimi per le offerte di reindirizzamento con A4T

L&#39;attuazione deve soddisfare i seguenti requisiti minimi:

* [!DNL Experience Cloud Visitor ID Service]: [!DNL visitorAPI.js] versione 2.3.0 o successiva.
* [!DNL Adobe Analytics]: [!DNL appMeasurement.js] versione 2.1.
* [!DNL Adobe Target]: [!DNL at.js] versione 1.6.2 o successiva.

Le tre librerie devono essere incluse sia nella pagina con l’offerta di reindirizzamento sia nella pagina a cui il visitatore viene reindirizzato.

+++

+++ Supporto per il Compositore esperienza visivo e il Compositore esperienza basato su moduli

Sì, sia il [[!UICONTROL Compositore esperienza visivo]](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) che il [[!UICONTROL Compositore esperienza basato su moduli]](/help/main/c-experiences/form-experience-composer.md) sono supportati con [!DNL at.js] e con [!DNL Platform Web SDK], purché vengano utilizzate le offerte di reindirizzamento integrate.

Quando si utilizza un codice personalizzato per il reindirizzamento, è necessario compilare i due nuovi parametri associati agli URL di reindirizzamento (`adobe_mc_sdid` e `adobe_mc_ref`, illustrati in [Parametri URL di reindirizzamento](#redirect-url-parameters)).

+++

+++ Offerte di reindirizzamento personalizzate o HTML

No, è necessario utilizzare un&#39;offerta di reindirizzamento integrata per attività che utilizzano [!DNL Analytics] come origine per la generazione di rapporti (A4T). Questo vale per [!DNL at.js] e per [!DNL Platform Web SDK]. Dal punto di vista di [!DNL Target], le offerte HTML sono opache: [!DNL Target] non può sapere che un particolare pezzo di HTML contiene JavaScript che crea un&#39;istanza di un reindirizzamento.

+++

## Parametri URL di reindirizzamento {#redirect-url-parameters}

+++ Nuovi parametri della stringa di query aggiunti agli URL di reindirizzamento

I seguenti parametri di stringa di richiesta sono associati alle offerte di reindirizzamento:

| Parametro | Descrizione |
|--- |--- |
| `adobe_mc_sdid` | Il parametro `adobe_mc_sdid` passa l&#39;ID di dati supplementari (SDID) e l&#39;ID dell&#39;organizzazione di Experience Cloud dalla pagina predefinita alla nuova pagina. Questi ID consentono a A4T di &quot;unire&quot; la richiesta [!DNL Target] nella pagina predefinita con la richiesta [!DNL Analytics] nella nuova pagina.<br>Il formato previsto per passare sdid nell&#39;URL (per le app ibride o da un&#39;app al sito Web o da un sito Web a un altro) è `ex. adobe_mc_sdid=SDID=123\|MCORGID=123456789@AdobeOrg\|TS=1498569322` |
| `adobe_mc_ref` | Il parametro `adobe_mc_ref` passa l’URL di riferimento della pagina predefinita alla nuova pagina. Se utilizzato con AppMeasurement.js versione 2.1 (o successiva), [!DNL Analytics] utilizza questo valore di parametro come URL di riferimento nella nuova pagina. |

Questi parametri vengono aggiunti automaticamente agli URL di reindirizzamento quando vengono utilizzate le offerte di reindirizzamento integrate nel Compositore esperienza visivo e nel Compositore esperienza basato su moduli e il servizio ID visitatore viene implementato nella pagina. Quando nel Compositore esperienza visivo o nel Compositore basato su moduli viene utilizzato un codice di reindirizzamento personalizzato, questi parametri devono essere trasmessi insieme al codice personalizzato.

+++

+++ Perché l’URL di riferimento deve essere passato alla nuova pagina

Si supponga che un visitatore faccia clic su un collegamento in [!DNL `www.google.com`] alla home page di un sito (`www.mysite.com/index.html`) in cui è attiva un&#39;attività di reindirizzamento e che venga quindi reindirizzato a una nuova pagina (`www.mysite.com/index2.html`).

In precedenza, la richiesta [!DNL Analytics] sulla nuova pagina segnalava un URL di riferimento di [!DNL `www.mysite.com/index.html`] invece di [!DNL `www.google.com`]. Questo causava una segnalazione inesatta in [!DNL Analytics] associata agli URL di riferimento (ad esempio nei rapporti Canale marketing,). Nei rapporti andava perso il fatto che la visita proveniva da [!DNL `www.google.com`].

Con [!DNL at.js] versione 0.9.6 (o successiva) e [!DNL AppMeasurement.js] 2.1 (o successiva), la richiesta [!DNL Analytics] nella nuova pagina riporta un URL di riferimento di [!DNL `www.google.com`].

+++

+++ I server web eliminano i parametri dagli URL

Collaborare con il team IT per inserire nell&#39;elenco Consentiti i parametri `adobe_mc_sdid` e `adobe_mc_ref`.

+++

+++ Attività di reindirizzamento senza A4T e senza parametri aggiuntivi

Utilizza un reindirizzamento con codice personalizzato se si verificano tutte le condizioni seguenti:

* A4T non viene utilizzato con l’attività di reindirizzamento.
* Il servizio ID visitatore è implementato.
* I parametri non devono essere aggiunti automaticamente agli URL.

Tuttavia, come best practice, il parametro `adobe_mc_ref` può essere mantenuto nell&#39;URL per segnalare correttamente le informazioni sul referente a [!DNL Analytics].

+++

+++ Doppia codifica URL dei parametri adobe_mc_ref e adobe_mc_sdid

Quando si utilizzano offerte A4T e di reindirizzamento, [!DNL Target] aggiunge i parametri `adobe_mc_ref` e `adobe_mc_sdid` all&#39;URL. Questi valori sono già codificati nell’URL. Nella maggior parte dei casi tutto funziona come previsto. Tuttavia, alcuni clienti potrebbero avere load balancer o server web che tentano di codificare i parametri della stringa di query un’altra volta.

Con questa doppia codifica, l&#39;API visitatore non può estrarre il valore SDID quando tenta di decodificare il valore `adobe_mc_sdid` e genera un nuovo SDID. Questo processo porta all&#39;invio di valori SDID errati a [!DNL Target] e [!DNL Analytics] e a una suddivisione non uniforme dei reindirizzamenti nei report [!DNL Analytics].

[!DNL Adobe] consiglia di parlare con il team IT per assicurarsi che `adobe_mc_ref` e `adobe_mc_sdid` siano inseriti nell&#39;elenco Consentiti in modo che questi valori non vengano trasformati in alcun modo.

+++

## Discrepanze e conteggi di dati

+++ Differenze di dati tra A4T e Analytics

È possibile riscontrare alcune discrepanze di dati. Per ulteriori informazioni, consulta [Varianze di dati previste tra Target e Analytics durante l’utilizzo con e senza A4T](/help/main/c-integrating-target-with-mac/a4t/understanding-expected-data-variances.md).

+++

+++ Minimizzare le discrepanze nella distribuzione del traffico con le offerte di reindirizzamento nelle attività A4T

Un numero limitato di clienti ha segnalato maggiore varianza nella distribuzione del traffico quando si utilizzano offerte di reindirizzamento in attività configurate con **[!UICONTROL Analytics for Target]** (A4T).

Considera i seguenti aspetti:

* Un ordine errato di [!DNL Target] e [!DNL Analytics] chiamate potrebbe essere responsabile di gradi più elevati di varianza.

  La chiamata [!DNL Target] deve precedere la chiamata [!DNL Analytics] sulla pagina di origine (dove si verifica il reindirizzamento) e sulla pagina di destinazione (dove termina il reindirizzamento).

* Assicurati che le offerte di reindirizzamento siano utilizzate nelle attività di reindirizzamento A4T.
* Se nella pagina di origine (dove si verifica il reindirizzamento) sono presenti più richieste di posizione [!DNL Target], [!DNL Adobe] consiglia di eseguire l&#39;attività di reindirizzamento sulla prima richiesta di posizione [!DNL Target].

  L&#39;esecuzione dell&#39;attività di reindirizzamento sulla prima richiesta di posizione [!DNL Target] riduce le possibilità che qualifiche di attività si verifichino su altre richieste di posizione [!DNL Target] e vengano conteggiate nel rapporto. I visitatori che vengono reindirizzati non devono essere conteggiati nei rapporti di altre attività, in quanto non visualizzano le esperienze.

+++

+++ Visualizzazioni di pagina conteggiate nella pagina originale e nella pagina di reindirizzamento

Quando si utilizza la versione 1.6.3 o successiva di at.js, il conteggio delle visualizzazioni di pagina su entrambe le pagine non costituisce un problema. Questa situazione di tipo &quot;race condition&quot; interessa solo i clienti che utilizzano versioni precedenti. Il team [!DNL Target] gestisce due versioni di at.js: la versione corrente e quella immediatamente precedente. Aggiorna at.js per assicurarti che sia in esecuzione una versione [supportata](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=it){target=_blank}.

Con una versione precedente di at.js non supportata, può verificarsi una situazione di tipo &quot;race condition&quot; a causa della quale viene attivata la chiamata [!DNL Analytics] prima che venga eseguito il reindirizzamento sulla prima pagina. Questa situazione può causare il conteggio di tutte le visualizzazioni di pagina sulla pagina originale e sulla pagina di reindirizzamento. Questo comporta una visualizzazione di pagina aggiuntiva sulla prima pagina, quando il visitatore non ha mai realmente &quot;visto&quot; questa prima pagina.

Si raccomandano le seguenti pratiche:

* Utilizza il Compositore esperienza basato su moduli per creare un’attività di reindirizzamento, per aumentare la velocità del reindirizzamento della pagina a causa della posizione in cui il codice viene eseguito sulla pagina.
* Crea un’offerta di reindirizzamento per ogni esperienza, anche quella predefinita, in cui il reindirizzamento restituisce la pagina originale. La creazione di un’offerta di reindirizzamento per ogni esperienza assicura che, in caso di conteggio errato, questo avvenga per tutte le esperienze. I rapporti e l’analisi sono ancora validi per il test.

Un motivo per utilizzare le offerte di reindirizzamento per tutte le esperienze dell’attività, inclusa quella predefinita (esperienza di controllo), è quello di inserire le stesse condizioni in tutte le esperienze. Supponiamo che sia stata impostata un’offerta di reindirizzamento per tutte le esperienze eccetto quella predefinita: la velocità dell’esperienza priva di offerta di reindirizzamento sarà avvantaggiata.

Le offerte di reindirizzamento sono consigliate solo per scenari temporanei, ad esempio a scopo di test. Le offerte di reindirizzamento non sono consigliate per scenari permanenti, ad esempio a scopo di personalizzazione. Una volta determinato il &quot;vincitore&quot;, rimuovi il reindirizzamento per migliorare le prestazioni di caricamento della pagina.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-redirect-offers.md}}
