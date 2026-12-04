---
keywords: qa;modalità qa; qa attività;qa url;qa url;anteprima url;anteprima url
description: Scopri come utilizzare gli URL di controllo qualità di Adobe [!DNL Target] per eseguire facilmente il controllo qualità delle attività end-to-end con collegamenti di anteprima che restano invariati, targeting facoltativo del pubblico e rapporti di controllo qualità mantenuti segmentati dai dati delle attività live.
title: Come posso eseguire il controllo qualità delle attività?
feature: Activities
role: User, Developer
level: Intermediate
exl-id: 5c606d61-6d13-4a9b-9a23-4840f1754d3c
TQID: 'https://experienceleague.adobe.com/glE1Kx2xhqagq9v-SgSkdwr6lYwpioe4DlSkLRFQ0jI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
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
source-wordcount: '1868'
ht-degree: 12%
---
# Introduzione al Controllo qualità delle attività {#activity-qa}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come utilizzare i collegamenti di controllo qualità delle attività per testare un&#39;attività end-to-end, esaminare i rapporti di controllo qualità e uscire dalla modalità di controllo qualità.

>[!ENDSHADEBOX]

**[!UICONTROL Controllo qualità attività]** consente di testare completamente le attività di [!DNL Adobe Target] prima di avviarle in diretta, con collegamenti di anteprima che non cambiano mai, targeting di pubblico facoltativo e rapporti di controllo qualità che rimangono separati dai dati delle attività in diretta. La funzionalità **[!UICONTROL Controllo qualità attività]** include:

* **Collegamenti permanenti:** Condividi i collegamenti con i membri del team che non devono essere modificati o rigenerati, indipendentemente dagli aggiornamenti apportati alle esperienze o alle attività.
* **Impostazione destinazione pubblico facoltativa:** Verificare i criteri di targeting o ignorarli per verificare l&#39;aspetto delle esperienze senza dover soddisfare le condizioni di pubblico.
* **Rapporti di controllo qualità separati:** Verificare che le metriche aumentino come previsto. I dati del rapporto di controllo qualità sono tenuti separati dai rapporti di produzione (per la generazione di rapporti non A4T).
* **Anteprima con altre attività:** Anteprima di un&#39;esperienza in isolamento o con altre attività live che soddisfano i criteri di consegna (pagina/[!DNL Target] richiesta/pubblico).
* **percorso completo di utenti:** Accedi al tuo sito una sola volta con il collegamento di controllo qualità, quindi esplora l&#39;intero sito durante il **[!UICONTROL controllo qualità attività]**. Resterai in **[!UICONTROL Controllo qualità attività]** fino alla fine della sessione o fino a quando non utilizzi il bookmarklet [Controllo qualità di Target](/help/main/c-activities/c-activity-qa/activity-qa-bookmark.md) per forzarti a uscire. Questa funzione è utile se hai un’attività che si estende su più pagine web.

  >[!NOTE]
  >
  >Questa funzionalità è valida per le implementazioni di at.js con versione 2.*x* o successiva. Per le implementazioni di at.js 1.*x*, questa funzionalità è true solo se il browser del visitatore non blocca i cookie di terze parti.

## Accedere e condividere un URL di controllo qualità {#section_1C59BAA247B247BDB125D1BE8EAD4547}

I collegamenti di controllo qualità delle attività consentono a te e al tuo team di visualizzare ogni esperienza di un’attività sul sito prima che venga pubblicata. Il traffico di controllo qualità viene segnalato separatamente dal traffico live, pertanto il test non influisce sui rapporti live.

1. Dalla pagina **[!UICONTROL Panoramica]** dell&#39;attività, fare clic su **[!UICONTROL Controllo qualità attività]**.

   ![Pulsante di controllo qualità attività nella sezione Posizione attività della pagina Panoramica](../assets/activity-qa.png)

1. Imposta **[!UICONTROL Corrispondenza regole pubblico per visualizzare le esperienze]** per scegliere se i tester devono essere idonei per il pubblico. Attivalo per verificare che la corrispondenza del pubblico funzioni, oppure disattivalo per controllare l’aspetto dell’attività.

   * **Attivato:** i tester devono soddisfare i requisiti di targeting per visualizzare le esperienze. Per le attività Targeting esperienza (XT), viene fornito un singolo URL di attività e l’esperienza visualizzata dipende dalla regola di targeting per la quale sei idoneo.
   * **Disattivato:** i collegamenti mostrano le esperienze indipendentemente dal fatto che tu sia idoneo o meno. È possibile passare tra le due impostazioni in qualsiasi momento durante il controllo qualità.

   ![Finestra Controllo di qualità attività con le due impostazioni e l&#39;URL di controllo qualità di ogni esperienza](../assets/activity-qa-1.png)

1. Imposta **[!UICONTROL Mostra contenuto predefinito per tutte le altre attività]** per scegliere se visualizzare o meno altre attività live nella pagina.

   * **Attivato:** il contenuto predefinito viene visualizzato per tutte le altre attività. L&#39;anteprima viene visualizzata in isolamento, senza considerare le altre attività live nella stessa richiesta di pagina/[!DNL Target].
   * **Disattivato:** Se ci sono conflitti tra l&#39;attività che stai testando e altre attività live, vengono applicate le [normali regole di priorità](/help/main/c-activities/priority.md#priority), pertanto potresti non visualizzare l&#39;attività di cui intendi eseguire il controllo qualità. Le metriche vengono incrementate per le attività visualizzate, ma solo nell’ambiente di reporting ai fini del controllo qualità.

1. Fai clic su **[!UICONTROL Fine]** per salvare le modifiche.

1. Condividi gli URL di collegamento dell’attività con i membri della tua organizzazione per il test.

   Ogni URL di collegamento (per Esperienza A, Esperienza B e così via) avvia il percorso di utenti dall’esperienza corrispondente. Per ogni esperienza viene generato un solo URL, anche se l’esperienza si estende su più pagine (test di modelli o test multipagina).

   I collegamenti non scadono mai e le modifiche apportate a un’attività o a un’esperienza non richiedono un nuovo invio. Tuttavia, se applichi un pubblico diverso dalla **[!UICONTROL Libreria tipi di pubblico]** invece di modificare l&#39;attività, viene generato un nuovo collegamento che devi condividere di nuovo.

1. Fai clic sull’URL di un’esperienza, quindi esplora normalmente il sito per visualizzare le esperienze su più pagine (se esistono più pagine).

   Puoi navigare nel sito per vedere le altre pagine perché la modalità di controllo qualità **[!UICONTROL Attività]** persiste tra le pagine. Questo vale per le implementazioni di at.js con versione 2.*x* o successiva. Per le implementazioni di at.js 1.*x*, questo vale solo se il browser del visitatore non blocca i cookie di terze parti.

1. Per visualizzare i report generati dagli URL di collegamento dell&#39;attività, accedi alla pagina **[!UICONTROL Report]** dell&#39;attività, fai clic sull&#39;icona **[!UICONTROL Impostazioni]** ( ![icona_ingranaggio](assets/icon_gear.png) ), quindi seleziona **[!UICONTROL Traffico modalità Controllo di qualità]** dall&#39;elenco a discesa **[!UICONTROL Ambiente]**.

   ![Opzione Traffico in modalità Controllo di qualità nell&#39;elenco Ambiente delle impostazioni dei report](../assets/activity-qa-2.png)

## Esci da modalità di controllo qualità attività

La modalità **[!UICONTROL Controllo di qualità attività]** persiste fino a quando non viene chiusa. Dopo aver navigato in un sito Web in **[!UICONTROL Controllo di qualità attività]**, rimani in modalità di controllo qualità fino alla scadenza della sessione [!DNL Target] o fino a quando non esci. Uscire prima di poter visualizzare il sito come un normale visitatore.

### at.js 2.*x*

Se nel tuo sito è stato implementato at.js 2.*x*, utilizza il [bookmarklet di controllo qualità di Target](/help/main/c-activities/c-activity-qa/activity-qa-bookmark.md) per uscire dalla **[!UICONTROL verifica qualità attività]**. Il caricamento di una pagina del sito con un valore vuoto, come descritto nella sezione successiva, *non* rimuove il cookie di controllo qualità dal browser quando viene distribuito at.js 2.*x*.

### at.js 1.*x*

Se nel tuo sito è stato implementato at.js 1.*x*, oltre a utilizzare il [bookmarklet di controllo qualità di Target](/help/main/c-activities/c-activity-qa/activity-qa-bookmark.md), puoi forzare manualmente la chiusura caricando una pagina del sito con il parametro `at_preview_token` impostato su un valore vuoto. Ad esempio:

`https://www.mysite.com/?at_preview_token=`

### [!DNL Adobe Experience Platform Web SDK]

Se nel sito è implementato [[!UICONTROL Platform Web SDK]](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=it){target=_blank}, è possibile forzare manualmente l&#39;uscita caricando una pagina del sito con il parametro `at_qa_mode` impostato su un valore vuoto. Ad esempio:

`https://www.mysite.com/?at_qa_mode=`

## Considerazioni {#section_B256EDD7BFEC4A6DA72A8A6ABD196D78}

### Disponibilità e limiti {#availability}

+++ URL di anteprima dell’esperienza Automated Personalization

**[!UICONTROL Il Controllo di qualità attività]** è ora disponibile per tutti i tipi di attività [!DNL Target], pertanto la funzione &quot;Anteprima attività Automated Personalization con URL di anteprima esperienza&quot; non è più necessaria.

+++

+++ Analytics come origine per la generazione di rapporti (A4T)

**[!UICONTROL Gli URL di controllo qualità attività]** sono disponibili con le attività con [Analytics come origine per la generazione di rapporti](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). Gli hit generati durante il controllo qualità utilizzando **[!UICONTROL Controllo qualità attività]** fluiscono nella stessa suite di rapporti in cui i dati dell&#39;attività fluiscono anche dopo che l&#39;attività è diventata attiva.

+++

+++ Attività archiviate o terminate

**[!UICONTROL Il Controllo di qualità attività]** non visualizza il contenuto per le attività archiviate o le attività che sono scadute. Se si disattiva un&#39;attività terminata, è necessario salvare nuovamente l&#39;attività affinché **[!UICONTROL Controllo di qualità attività]** funzioni.

+++

+++ Attività importate

Le attività importate in [!DNL Target Standard/Premium] (ad esempio da [!DNL Target Classic]) non supportano gli URL di controllo qualità.

+++

+++ Modelli di allocazione automatica e consigli

Nelle attività **[!UICONTROL Allocazione automatica]** e **[!UICONTROL Consigli]**, il modello non è interessato dalle visite acquisite in **[!UICONTROL Controllo qualità attività]**.

+++

### Collegamenti e navigazione {#links-and-browsing}

+++ Attività con una condizione &quot;URL is&quot;

Se hai specificato un URL durante la creazione dell&#39;attività nei [perfezionamenti nel Compositore basato su modulo](/help/main/c-experiences/form-experience-composer.md) o nelle [opzioni di consegna pagine nel Compositore esperienza visivo](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md), l&#39;URL del controllo qualità non funziona, perché **[!UICONTROL Controllo qualità attività]** aggiunge i parametri dell&#39;URL. Per risolvere questo problema, fai clic su URL di controllo qualità per passare al sito, rimuovi dall’URL i parametri aggiunti, quindi carica il nuovo l’URL.

+++

+++ Browser che bloccano i cookie di terze parti (at.js 1.*x*)

Se hai at.js 1.*x*, la modalità **[!UICONTROL Controllo qualità attività]** non persiste su più pagine se utilizzi Safari o un altro browser che blocca i cookie di terze parti. In questi casi, devi aggiungere i parametri di anteprima a ogni URL a cui vai. Lo stesso vale se hai implementato [CNAME](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/implement-cname-support-in-target.html?lang=it){target=_blank}.

+++

+++ Attività con più tipi di pubblico di esperienza

Se un’attività utilizza più tipi di pubblico per le esperienze (ad esempio, se nella stessa attività sono inclusi un sito britannico e uno statunitense), i collegamenti di controllo qualità non vengono generati per le quattro combinazioni (Esperienza A/sito US, Esperienza A/sito UK, Esperienza B/sito US, Esperienza B/sito UK). Vengono creati solo due collegamenti di controllo qualità (Esperienza A e Esperienza B) e gli utenti devono qualificarsi per il pubblico appropriato per visualizzare la pagina. Una persona che effettua il controllo qualità nel Regno Unito non può visualizzare il sito degli Stati Uniti.

+++

+++ Attività multipagina

L&#39;interfaccia utente della modalità di controllo qualità di **[!UICONTROL Target]** mostra solo il primo URL di un&#39;esperienza in un&#39;attività multipagina. Si presume infatti che si sta creando un test di percorso e si passa dall&#39;URL1 all&#39;URL2. Tuttavia, se desideri passare all’URL2 indipendentemente, copia tutti i parametri URL forniti per l’URL1 e applicali all’URL2 dopo aver inserito un segno &quot;?&quot; come nell’URL1.

+++

### Collegamenti di anteprima non caricati {#preview-not-loading}

+++ Troppe attività salvate

**[!UICONTROL I collegamenti di anteprima Controllo di qualità attività]** per le attività salvate potrebbero non venire caricati se nel tuo account sono presenti troppe attività salvate. Riprova i collegamenti di anteprima. Per evitare che questo problema si ripeta, archivia le attività salvate che non vengono più utilizzate attivamente.

+++

+++ Parametri di anteprima con doppia codifica

Tutti i parametri e i valori `at_preview` sono già codificati nell’URL. Nella maggior parte dei casi, tutto funziona come previsto. Tuttavia, alcuni clienti utilizzano load balancer o server web che tentano di codificare nuovamente i parametri della stringa di query.

Con questa doppia codifica, [!DNL Target] non può estrarre il valore del token corretto quando tenta di decodificare `at_preview_token`, pertanto l&#39;anteprima non funziona.

[!DNL Adobe] consiglia di parlare con il team IT per assicurarsi che tutti i parametri di anteprima siano inseriti nell&#39;elenco Consentiti in modo che tali valori non vengano trasformati in alcun modo.

Nella tabella seguente sono elencati i parametri che possono essere inseriti nell&#39;elenco Consentiti nel dominio:

| Parametro | Tipo | Valore | Descrizione |
|--- |--- |--- |--- |
| `at_preview_token` | Stringa crittografata | Obbligatorio; nessun valore predefinito | Entità crittografata contenente l’elenco degli ID campagna che possono essere eseguiti in modalità di controllo qualità. |
| `at_preview_index` | Stringa | Vuoto | Il formato del parametro è `<campaignIndex>` o `<campaignIndex>_< experienceIndex>`<br>Entrambi gli indici iniziano con 1. |
| `at_preview_listed_activities_only` | Boolean (true/false) | Valore predefinito: false | Se “true”, vengono elaborate tutte le campagne specificate nei parametri `at_preview_index`.<br>Se “false”, vengono elaborate tutte le campagne della pagina, anche se non sono state specificate nel token di anteprima. |
| `at_preview_evaluate_as_true_audience_ids` | Stringa | Vuoto | L&#39;elenco degli ID del segmento separati da underscore (&quot;_&quot;) deve sempre (a livello di targeting e di reporting) essere valutato come &quot;true&quot; nell&#39;ambito della richiesta [!DNL Target]. |
| `_AT_Debug` | Stringa | Finestra o console | Log della console o nuova finestra. |
| `adobe_mc_ref` |  |  | Passa l&#39;URL di riferimento della pagina predefinita alla nuova pagina. Se utilizzato con `AppMeasurement.js` versione 2.1 (o successiva), [!DNL Adobe Analytics] utilizza questo valore di parametro come URL di riferimento nella nuova pagina. |
| `adobe_mc_sdid` |  |  | Passa [!DNL Supplemental Data Id] (SDID) e [!DNL Experience Cloud Org Id] dalla pagina predefinita alla nuova pagina. Il passaggio di questi ID consente a **[!UICONTROL Analytics for Target]** (A4T) di &quot;unire&quot; la richiesta [!DNL Target] nella pagina predefinita con la richiesta [!DNL Analytics] nella nuova pagina. |

+++

## Compatibilità con la libreria JavaScript di destinazione [!UICONTROL Modalità Controllo di qualità] {#compatibility}

[!DNL Target] supporta le seguenti librerie JavaScript:

* [at.js 1.x](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=it)
* [at.js 2.x](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=it)
* [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=it)

Nella tabella seguente sono elencati i vari tipi di attività e viene indicato se la modalità di controllo qualità **[!UICONTROL Attività]** è supportata per ogni libreria:

| Tipo di attività | at.js 1.x | at.js 2.x | Platform Web SDK |
| --- | --- | --- | --- |
| **[!UICONTROL Test A/B]** | Sì | Sì | Sì |
| **[!UICONTROL Allocazione automatica]** | Sì | Sì | Sì |
| **[!UICONTROL Targeting automatico]** | Sì | Sì | Sì |
| **[!UICONTROL Automated Personalization]** (AP) | Sì | Sì | Sì |
| **[!UICONTROL Targeting dell’esperienza]** (XT) | Sì | Sì | Sì |
| **[!UICONTROL Test multivariato]** (MVT) | Sì | Sì | Sì |
| **[!UICONTROL Funzione Consigli]** | Sì | Sì | Sì |

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-c-activity-qa-activity-qa.md}}
