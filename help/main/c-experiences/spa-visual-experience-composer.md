---
keywords: vec spa;react;angular;react.js;compositore esperienza visivo spa;opzioni compositore esperienza spa;app a pagina singola;app a pagina singola;spa;opzioni esperienza mobile;visualizzazione target
description: Scopri come utilizzare il Compositore esperienza visivo per applicazioni a pagina singola in Adobe [!DNL Target] per creare test e personalizzare contenuti nelle applicazioni a pagina singola in modalità fai-da-te senza dover dipendere sempre dagli sviluppatori.
title: Introduzione al Compositore esperienza visivo per applicazioni a pagina singola
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: fd3dcfaa-e5c6-45a1-8229-9c206562e5b0
TQID: 'https://experienceleague.adobe.com/SilMhoqEp7o5GvyO2vzBt83e8EmiULUvo14Y-E-PcJA'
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
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '1030'
ht-degree: 13%
---
# Introduzione al Compositore esperienza visivo per applicazioni a pagina singola {#spa-vec}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come utilizzare il [!DNL Adobe Target] **[!UICONTROL Compositore esperienza visivo]** (VEC) per creare attività Test A/B e Targeting esperienza nelle applicazioni a pagina singola.

>[!ENDSHADEBOX]

Il **[!UICONTROL Compositore esperienza visivo]** (VEC) offre agli addetti al marketing un modo autonomo per creare attività e personalizzare esperienze sulle applicazioni a più pagine tradizionali, attraverso la mbox globale di [!DNL Adobe Target]. Questo approccio si basa sul recupero delle offerte al caricamento delle pagine o attraverso successive chiamate al server, il che introduce latenza, come illustrato nel diagramma seguente. Per le applicazioni a pagina singola, questa latenza peggiora l’esperienza utente e le prestazioni dell’applicazione.

![Ciclo di vita tradizionale rispetto al ciclo di vita di un’applicazione a pagina singola](/help/main/c-experiences/assets/trad-vs-spa.png)

Il Compositore esperienza visivo per le applicazioni a pagina singola consente agli addetti al marketing di creare test e di personalizzare contenuti nelle applicazioni a pagina singola senza dover dipendere sempre dagli sviluppatori. Può essere utilizzato per creare [attività Test A/B](/help/main/c-activities/t-test-ab/test-ab.md) e [Targeting esperienza](/help/main/c-activities/t-experience-target/experience-target.md) (XT) nei framework più diffusi, come React e Angular.

## Visualizzazioni e applicazioni a pagina singola {#spa-views}

Il Compositore esperienza visivo per le applicazioni a pagina singola si basa su un concetto denominato Visualizzazioni: un gruppo logico di elementi visivi che insieme formano un’esperienza SPA. Un’applicazione a pagina singola viene considerata come transizione attraverso le visualizzazioni, anziché gli URL, in base alle interazioni dell’utente. Una visualizzazione può rappresentare un intero sito o un gruppo di elementi visivi all’interno di un sito.

Nella tabella seguente sono elencati esempi di visualizzazioni di un ipotetico sito di e-commerce implementato in React. I collegamenti aprono il sito demo in una nuova scheda del browser.

<table>
<thead><tr><th>Pagina</th><th>Copertura della visualizzazione</th><th>Nome vista</th><th>Esempio</th></tr></thead>
<tbody>
<tr><td>Home page</td><td>L'intero sito, che include un'immagine protagonista che promuove una vendita di Pasqua e i prodotti più recenti.</td><td><code>home</code></td><td><img src="/help/main/c-experiences/assets/home.png" alt="Schermata del sito principale" width="600"></td></tr>
<tr><td>Sito del prodotto</td><td>L'intera pagina dei prodotti o i quattro prodotti visualizzati in tale pagina quando sono raggruppati come una visualizzazione.</td><td><code>products</code></td><td><img src="/help/main/c-experiences/assets/product-site.png" alt="Schermata del sito del prodotto" width="600"><img src="/help/main/c-experiences/assets/product-site-2.png" alt="Schermata del sito del prodotto con i quattro prodotti raggruppati come una visualizzazione" width="600"></td></tr>
<tr><td>Sito del prodotto dopo aver fatto clic su <strong>Carica altro</strong></td><td>Solo la seconda riga di prodotti. L’URL non cambia.</td><td><code>PRODUCTS-PAGE-2</code></td><td><img src="/help/main/c-experiences/assets/product-site-3.png" alt="Schermata del sito del prodotto con la seconda riga di prodotti" width="600"></td></tr>
<tr><td>Cassa</td><td>Le opzioni di consegna (consegna normale o express).</td><td><code>View Delivery Preferences</code></td><td><img src="/help/main/c-experiences/assets/checkout.png" alt="Schermata di checkout" width="600"></td></tr>
<tr><td>Estrai con <strong>Consegna normale</strong> selezionata</td><td>Una visualizzazione per ogni preferenza di consegna, per personalizzare il contenuto a seconda della selezione.</td><td><code>Normal Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-normal.png" alt="Schermata Checkout con consegna normale selezionata" width="600"></td></tr>
<tr><td>Estrai con <strong>Consegna express</strong> selezionata</td><td>Una visualizzazione per ogni preferenza di consegna, per personalizzare il contenuto a seconda della selezione.</td><td><code>Express Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-express.png" alt="Schermata Checkout con la consegna express selezionata" width="600"></td></tr>
</tbody>
</table>

Con queste visualizzazioni, gli esperti di marketing possono eseguire un test A/B per scoprire se cambiare il colore di un pulsante da blu a rosso quando si seleziona **[!UICONTROL Consegna express]** aumenta le conversioni, rispetto a mantenere il pulsante blu per entrambe le opzioni di consegna.

## Configurare e utilizzare il Compositore esperienza visivo per applicazioni a pagina singola {#spa-vec-workflow}

L’utilizzo del Compositore esperienza visivo in un’applicazione a pagina singola comporta la configurazione di uno sviluppatore una tantum, seguita dalla creazione di attività da parte degli esperti di marketing. Le pagine seguenti descrivono la configurazione per sviluppatori e gli scenari avanzati, mentre la sezione successiva descrive come creare attività:

* [Implementare le visualizzazioni per il Compositore esperienza visivo per applicazioni a pagina singola](/help/main/c-experiences/spa-implement-views.md): installa at.js 2.x e chiama `triggerView()` per ogni visualizzazione.
* [Argomenti avanzati per Compositore esperienza visivo per applicazioni a pagina singola](/help/main/c-experiences/spa-advanced-topics.md): recupera le visualizzazioni con dati di profilo aggiornati, utilizza Analytics for Target (A4T) e configura le impostazioni di Consegna pagine.

## Creare attività nel Compositore esperienza visivo {#create-spa-activities}

Quando si implementa `adobe.target.triggerView()` nell&#39;applicazione a pagina singola con i nomi di visualizzazione passati come parametri (vedi [Implementare le visualizzazioni per l&#39;applicazione a pagina singola VEC](/help/main/c-experiences/spa-implement-views.md)), il Compositore esperienza visivo rileva queste visualizzazioni e gli utenti possono creare azioni e modifiche per le attività A/B o XT.

>[!NOTE]
>
>Il Compositore esperienza visivo per le applicazioni a pagina singola è lo stesso Compositore esperienza visivo utilizzato nelle normali pagine web. Sono disponibili funzionalità aggiuntive quando viene aperta un&#39;applicazione a pagina singola che implementa `triggerView()`.

Due miglioramenti al pannello [Modifiche](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) e alle azioni consentono al Compositore esperienza visivo di funzionare con le applicazioni a pagina singola.

* **Pannello Modifiche:** il pannello **[!UICONTROL Modifiche]** acquisisce le azioni create per una visualizzazione e raggruppa tutte le azioni di una visualizzazione in tale visualizzazione.
* **Azioni:** quando si fa clic su un&#39;azione, viene evidenziato l&#39;elemento del sito a cui si applica l&#39;azione. Ogni azione creata in una visualizzazione dispone di un menu che si apre con **[!UICONTROL Altro]** (**...**) con le opzioni visualizzate nella schermata seguente.

![Pannello delle modifiche](/help/main/c-experiences/assets/modifications.png)

| Opzione | Descrizione |
| --- | --- |
| Info | Visualizza i dettagli dell’azione. |
| Modifica | Modifica direttamente le proprietà dell’azione. |
| Applica a più visualizzazioni | Applica l&#39;azione a una o più visualizzazioni presenti nel pannello **[!UICONTROL Modifiche]** o a una o più visualizzazioni visualizzate e a cui è stato effettuato l&#39;accesso nel Compositore esperienza visivo. L&#39;azione non deve necessariamente essere presente nel pannello **[!UICONTROL Modifiche]**.<br>**Nota**: dopo questa operazione, passa alla visualizzazione nel Compositore esperienza visivo con **[!UICONTROL Sfoglia]** per verificare che l&#39;azione sia valida. Se non è possibile applicare l’azione alla visualizzazione, viene visualizzato un errore. |
| Elimina modifica | Elimina l’azione. |

>[!NOTE]
>
>Molte azioni possono essere eseguite prima che la pagina venga caricata nel Compositore esperienza visivo, o anche quando non è possibile caricarla. Le azioni che non possono essere modificate prima del caricamento del sito vengono disabilitate nell&#39;interfaccia.

Per scenari più avanzati, vedere [Argomenti avanzati per il Compositore esperienza visivo per applicazioni a pagina singola](/help/main/c-experiences/spa-advanced-topics.md).

## Attività supportate

| Tipo di attività | Supportate? |
| --- | --- |
| [Test A/B](/help/main/c-activities/t-test-ab/test-ab.md) | Sì |
| [Consigli come offerta](/help/main/c-recommendations/recommendations-as-an-offer.md)<br>in attività di test A/B e targeting delle esperienze (XT) | Sì |
| [Allocazione automatica](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Sì |
| [Targeting esperienza](/help/main/c-activities/t-experience-target/experience-target.md) | Sì |
| [Test multivariato](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | No |
| [Targeting automatico](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | No |
| [Personalizzazione automatizzata](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | No |
| [Consigli](/help/main/c-recommendations/recommendations.md) | No |

Il Compositore esperienza visivo per applicazioni a pagina singola non supporta il Targeting automatico, ma è comunque possibile eseguire attività A/B di Targeting automatico su un sito in cui è installato at.js 2.x e `triggerView()` è implementato.

## Integrazioni supportate

| Integrazione | Supportate? |
| --- | --- |
| [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) | Sì |
| [Experience Cloud Audiences](/help/main/c-integrating-target-with-mac/mmp.md) | Sì |
| [Attributi del cliente](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=it){target=_blank} | Sì |
| [Frammenti esperienza AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) | Sì |

## Funzioni supportate {#supported-features}

| Funzione | Supportate? |
| --- | --- |
| [Aree di lavoro e proprietà](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) | Sì |
| [Collegamenti QA](/help/main/c-activities/c-activity-qa/activity-qa.md) | Sì |
| [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md) | No |
| [Codice personalizzato &#x200B;](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) | Sì |
| [Opzioni VEC](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md) | Tutte |
| [Tracciamento dei clic](/help/main/c-activities/r-success-metrics/click-tracking.md) | Sì |
| [Consegna di più attività](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md) | Sì |

## Video di formazione: Utilizzo del Compositore esperienza visivo per le applicazioni a pagina singola in Adobe Target

>[!VIDEO](https://video.tv.adobe.com/v/328139?captions=ita)

Per ulteriori informazioni, vedere [Utilizzo del Compositore esperienza visivo per le applicazioni a pagina singola in Adobe Target](https://helpx.adobe.com/target/kt/using/visual-experience-composer-for-single-page-applications-feature-video-use.html).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-visual-experience-composer.md}}
