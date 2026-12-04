---
keywords: a4t;analytics;analytics for target;origine per la generazione di rapporti analytics;adobe analytics come origine per la generazione di rapporti per target;atjs;at.js;adobe experience platform web sdk;platform web sdk;platform sdk
description: Utilizza [!DNL Analytics] per [!DNL Target] (A4T) per creare attività basate su [!DNL Analytics] metriche di conversione e segmenti di pubblico e utilizza [!DNL Analytics] rapporti per esaminare i risultati.
title: Introduzione a A4T
feature: Analytics for Target (A4T)
role: User, Admin
level: Beginner, Intermediate
exl-id: 5bb80b03-8209-4932-a838-0e11c5865133
TQID: 'https://experienceleague.adobe.com/KZaqBS6BDJwdXJ3x1ltBoRS6eeCr4POuSp9Bkhqt1-8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1113'
ht-degree: 17%
---
# Introduzione a A4T {#get-started-a4t}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri cos&#39;è [!DNL Analytics for Target] (A4T), cosa porta al reporting delle attività di, quali tipi di attività lo supportano e come vengono visualizzati i rapporti A4T in [!DNL Target].

>[!ENDSHADEBOX]

[!DNL Adobe Analytics for Target] (A4T) è un&#39;integrazione tra soluzioni che consente alle attività di [!DNL Target] di basarsi su metriche di conversione e segmenti di pubblico di [!DNL Analytics] e di esaminare i risultati nei report di [!DNL Analytics]. Quando [!DNL Analytics] è l&#39;origine per la generazione di rapporti di un&#39;attività, la generazione di rapporti e la segmentazione di tale attività dipendono interamente dalla raccolta dati [!DNL Analytics].

## Panoramica {#section_92B66069210C40DBA937790E8CC596CF}

L&#39;integrazione di [!DNL Analytics for Target] tra [!DNL Analytics] e [!DNL Target] fornisce strumenti di analisi e di risparmio di tempo per un programma di ottimizzazione.

L&#39;utilizzo dei dati di [!DNL Analytics] in [!DNL Target] offre tre vantaggi principali:

* Gli addetti al marketing possono applicare [!DNL Analytics] metriche di successo o segmenti di reporting ai rapporti delle attività di [!DNL Target] in qualsiasi momento, pertanto non è necessario specificare tutto prima che l&#39;attività venga eseguita.
* Una singola origine di dati rimuove la varianza che si verifica quando i dati vengono raccolti in due sistemi separati.
* L&#39;implementazione [!DNL Analytics] esistente raccoglie tutti i dati richiesti, pertanto non è necessario implementare mbox sulle pagine solo per raccogliere i dati per i report.

Tutte le metriche [!DNL Analytics], incluse quelle personalizzate e calcolate, sono disponibili in [!DNL Target] e nel report **[!UICONTROL Attività Target]** in [!DNL Analytics]. L&#39;unica eccezione è rappresentata dalle metriche calcolate per **[!UICONTROL Incremento e affidabilità]**, che non sono supportate. Qualsiasi segmento disponibile in [!DNL Analytics] può essere applicato anche in entrambe le soluzioni. È possibile applicare una metrica o un pubblico al rapporto in [!DNL Target] dopo l&#39;avvio dell&#39;attività o anche dopo il suo completamento.

Una volta trascorso il periodo di classificazione, i dati vengono visualizzati in questi rapporti circa un’ora dopo essere stati raccolti dal sito web. Tutte le metriche, i segmenti e i valori nei rapporti provengono dalla suite di rapporti selezionata al momento della configurazione dell’attività.

L&#39;implementazione di A4T con at.js e [!DNL Adobe Experience Platform Web SDK] è descritta in [Analytics per [!DNL Target] implementazione](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md).

## Considerazioni {#a4t-considerations}

Rivedi i seguenti punti prima di utilizzare A4T come origine per la generazione di rapporti di un’attività:

* L&#39;utilizzo di [!DNL Analytics] come origine per la generazione di rapporti per [!DNL Target] richiede che sia l&#39;utente che la società abbiano accesso a [!DNL Analytics] e a [!DNL Target]. Per ottenere una di queste soluzioni, [contatta il rappresentante dell&#39;account](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB).
* L’origine per la generazione di rapporti è impostata per ogni attività. [!DNL Target] continua a raccogliere dati per il reporting, pertanto [!DNL Target] dati rimangono disponibili quando un&#39;attività è basata su dati raccolti da [!DNL Target].
* Ogni attività utilizza un’unica origine per la generazione di rapporti. Non è possibile raccogliere dati per la stessa attività da entrambe le origini.
* Con A4T, tutte le metriche di successo disponibili per un&#39;attività sono [!DNL Analytics] metriche. Con at.js, tuttavia, la metrica di obiettivo può essere basata su una chiamata mbox. Ad esempio, le funzionalità di tracciamento dei clic predefinite di [!DNL Target] possono essere utilizzate con A4T, pertanto non è necessario implementare alcun codice di tracciamento dei clic di [!DNL Analytics].
* Nell&#39;interfaccia utente [!DNL Target], il reporting di un&#39;attività A4T visualizza [!DNL Analytics] dati. Ad esempio, la metrica **[!UICONTROL Visitatore]** è la metrica [!DNL Analytics] **[!UICONTROL Visitatore]**, non la metrica [!DNL Target] **[!UICONTROL Visitatori]**, che ora è denominata **[!UICONTROL Partecipanti]**. Questa differenza è più significativa per le metriche relative al traffico di base (**[!UICONTROL Visitatori]**, **[!UICONTROL Visite]**, **[!UICONTROL Visualizzazioni pagina]**) e per le metriche di conversione.
* Le attività [!DNL Target] esistenti continuano a utilizzare la raccolta dati [!DNL Target] e l&#39;abilitazione di A4T non influisce su di esse.
* Un’attività può utilizzare una sola metrica basata su mbox con A4T.
* Una chiamata da server a server da [!DNL Target] a [!DNL Analytics] invia le informazioni sull&#39;attività e sull&#39;esperienza a [!DNL Analytics]. L&#39;integrazione non aggiunge chiamate server per [!DNL Target] o [!DNL Analytics].

  In alcune situazioni, la classificazione da [!DNL Target] a [!DNL Analytics] non riesce, pertanto le attività non visualizzano i dati in [!DNL Analytics]. Per la risoluzione dei problemi, consulta [Risoluzione dei problemi relativi all&#39;integrazione di Analytics e Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md). Per ulteriore assistenza, [contatta l&#39;Assistenza clienti](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB).

## Tipi di attività supportati {#section_F487896214BF4803AF78C552EF1669AA}

Nella tabella seguente sono elencati i tipi di attività che supportano A4T con [!DNL Adobe Experience Platform Web SDK] o at.js:

| Tipo di attività | A4T compatibile | Note |
|--- |--- |--- |
| [Attività A/B con suddivisione manuale del traffico](/help/main/c-activities/t-test-ab/test-ab.md) | Sì |  |
| [Attività A/B con allocazione automatica](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Sì | Consulta [Supporto A4T per attività di allocazione automatica e targeting automatico](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md). |
| [Attività A/B con targeting automatico](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Sì | Il supporto A4T per le attività di Targeting automatico è disponibile per [!DNL Platform Web SDK] e at.js. |
| [Targeting delle esperienze (XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Sì |  |
| [Test multivariato (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Sì | Il report **[!UICONTROL Contribution]** elemento richiede una metrica obiettivo basata su mbox. Il report **[!UICONTROL Contributo elemento]** non supporta attualmente le metriche [!DNL Analytics]. |
| [Attività di Automated Personalization (AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | No |  |
| [Attività di Consigli](/help/main/c-recommendations/recommendations.md) | Sì |  |
| [Qualsiasi attività con un’offerta di reindirizzamento](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md) | Sì |  |

Non tutti i tipi di attività supportano ancora A4T, quindi mantieni o implementa le mbox di conversione importanti, come la mbox `orderConfirmPage`.

## Esempi di rapporti A4T {#section_F0A43A1CB2F04E8282B909E4D7034361}

I report A4T sono disponibili in [!DNL Target] e possono essere aperti anche in [!DNL Analytics].

Per visualizzare i report A4T in [!DNL Target], fai clic su **[!UICONTROL Attività]**, su un&#39;attività che utilizza [!DNL Analytics] come origine per la generazione di rapporti, quindi fai clic sulla scheda **[!UICONTROL Rapporti]**.

>[!NOTE]
>
>Nell&#39;elenco a discesa **[!UICONTROL Reporting Source]** nella parte superiore della pagina **[!UICONTROL Attività]** vengono visualizzate solo le attività che utilizzano A4T.

Per passare dalla **[!UICONTROL Vista tabella]** alla **[!UICONTROL Vista grafico]** del report, fai clic sull&#39;icona corrispondente in alto a destra del report.

La figura seguente mostra la **[!UICONTROL Vista grafico]** di un report A4T, con l&#39;elenco a discesa **[!UICONTROL Metrica rapporto]** contenente le metriche obiettivo [!DNL Analytics] disponibili:

![Visualizzazione grafico di un report A4T con l&#39;elenco a discesa Metrica rapporto aperto nell&#39;elenco delle metriche obiettivo di Analytics](assets/a4t_report_graph2.png)

La figura seguente illustra la **[!UICONTROL Vista tabella]** di un rapporto A4T:

![Vista tabella di un rapporto A4T con le colonne Visitatori univoci, Tasso di conversione, Incremento e Affidabilità per ogni esperienza](assets/a4t_report_graph1.png)

Per visualizzare il report in [!DNL Analytics] invece di [!DNL Target], fai clic su **[!UICONTROL Visualizza in Analytics]** nella parte superiore del report.

## Tutorial sulle best practice per l’analisi {#section_3438E6E77A464424B717A4FD333B84B2}

L&#39;esercitazione [Analytics &amp; Target: Best Practices for Analysis](https://express.adobe.com/page/Lo3Spm4oBOvwF/), fornita da [!DNL Adobe Experience League], descrive l&#39;analisi dei dati A4T.

## Video di formazione

I video seguenti contengono ulteriori informazioni sui concetti di questa pagina.

### Analytics for Adobe Target (A4T) (4:32) ![Badge panoramica](/help/main/assets/overview.png)

Questo video spiega come utilizzare [!DNL Analytics] come origine per la generazione di rapporti in [!DNL Target] per l&#39;analisi del programma di ottimizzazione. Esso comprende:

* Cos’è A4T e perché utilizzarlo
* Come funziona A4T
* Prerequisiti di A4T

>[!VIDEO](https://video.tv.adobe.com/v/3421726?captions=ita)

### Integrazione di Analytics e Adobe Target (A4T) (40:33) ![Icona esercitazione](/help/main/assets/tutorial.png)

Questo video è una registrazione di &quot;[Office Hours](/help/main/cmp-resources-and-contact-information.md#concept_58EA30379D3B48C4848BA2A8C464A5B7)&quot;, un&#39;iniziativa condotta dal team di assistenza clienti Adobe. Esso comprende:

* Come impostare l’integrazione e verificarne il funzionamento
* Funzionamento dell&#39;integrazione
* Rapporti ideali da utilizzare in Analytics
* Risposte alle domande più frequenti su A4T

[Integrazione di Analytics e Target (A4T), Office Hours](https://helpx.adobe.com/it/customer-care-office-hours/target/analytics-target-A4T-integration.html)

>[!MORELIKETHIS]
>
>* [Implementazione di Analytics for  [!DNL Target] &#x200B;](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md): contiene informazioni sull’implementazione per at.js e Platform Web SDK.
>* [Offerte di reindirizzamento: domande frequenti su A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
>* [Cos’è Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=it): contiene informazioni generali su Platform Web SDK.
>* [Panoramica di Target](https://experienceleague.adobe.com/docs/experience-platform/edge/personalization/adobe-target/target-overview.html?lang=it): contiene informazioni specifiche di [!DNL Target] e [!DNL Platform Web SDK].

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t.md}}
