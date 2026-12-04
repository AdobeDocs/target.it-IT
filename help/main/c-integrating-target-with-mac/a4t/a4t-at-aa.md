---
keywords: a4t;A4T;Analytics come origine per la generazione di rapporti per Target;Analytics for target
description: Scopri come creare [!UICONTROL attività Allocazione automatica] e [!UICONTROL Targeting automatico] in [!DNL Target] che utilizzano [!DNL Analytics] come origine per la generazione di rapporti (A4T).
title: Supporto A4T per [!UICONTROL attività Allocazione automatica] e [!UICONTROL Targeting automatico]
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 3302f26d-c445-4779-8435-be142d5cea8c
TQID: 'https://experienceleague.adobe.com/VVbjMp7jYDyslZ8ubn8ntPufLK8nKGI9k3ZGh1DLWWs'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 4%
---
# Supporto A4T per [!UICONTROL attività Allocazione automatica] e [!UICONTROL Targeting automatico] {#a4t-auto-allocate-auto-target}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come impostare le attività **[!UICONTROL Allocazione automatica]** e **[!UICONTROL Targeting automatico]** che utilizzano [!DNL Analytics] come origine per la generazione di rapporti (A4T), quali metriche obiettivo sono supportate e quali limitazioni applicare.

>[!ENDSHADEBOX]

L&#39;integrazione da [!DNL Adobe Target] a [!DNL Adobe Analytics], nota come [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), supporta **[!UICONTROL le attività Allocazione automatica]** e **[!UICONTROL Targeting automatico]**. L’integrazione di A4T consente di:

* La funzionalità multi-armed bandit di [Allocazione automatica](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) indirizza il traffico verso esperienze vincenti.
* L&#39;algoritmo di machine learning [Targeting automatico](/help/main/c-activities/auto-target/auto-target-to-optimize.md) sceglie l&#39;esperienza migliore per ogni visitatore. **[!UICONTROL Targeting automatico]** sceglie l&#39;esperienza migliore in base al profilo, al comportamento e al contesto di ogni utente, utilizzando una metrica di obiettivo [!DNL Adobe Analytics] e le funzionalità di reporting e analisi di [!DNL Adobe Analytics].

## Prima di iniziare {#before-you-begin}

A4T deve essere [implementato per l&#39;utilizzo con attività di Test A/B ed Experience Targeting](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md). Quando si utilizza `analyticsLogging = client_side`, anche il valore `sessionId` deve essere passato a [!DNL Analytics]. Per ulteriori informazioni, consulta [Generazione rapporti di Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=it){target=_blank}.

## Configurare l’attività {#set-up-activity}

Nei passaggi seguenti viene creata un&#39;attività **[!UICONTROL Allocazione automatica]** o **[!UICONTROL Targeting automatico]** che utilizza [!DNL Analytics] come origine per la generazione di rapporti.

1. Durante la [creazione di un&#39;attività **[!UICONTROL Test A/B]**](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md), fai clic sul controllo **[!UICONTROL Allocazione traffico]** nella pagina **[!UICONTROL Targeting]**, quindi scegli **[!UICONTROL Allocazione automatica all&#39;esperienza migliore]** o **[!UICONTROL Targeting automatico per esperienze personalizzate]** nel riquadro a destra.

   ![Impostazioni del metodo di allocazione traffico](/help/main/c-activities/assets/auto-target.png)

   Per ulteriori informazioni sui metodi, vedere la [[!UICONTROL panoramica dell&#39;allocazione automatica]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) e la [panoramica del targeting automatico](/help/main/c-activities/auto-target/auto-target-to-optimize.md). Per istruzioni dettagliate, consulta [Creare un&#39;attività di allocazione automatica](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md) e [Creare un&#39;attività di targeting automatico](/help/main/c-activities/auto-target/create-auto-target.md).

1. Nella pagina **[!UICONTROL Obiettivi e impostazioni]**, seleziona **[!UICONTROL Adobe Analytics]** per **[!UICONTROL Reporting Source]**, quindi seleziona la società e la suite di rapporti che corrispondono all&#39;obiettivo di ottimizzazione.

   ![Sezione di reporting su Source nella pagina Obiettivi e impostazioni](/help/main/c-integrating-target-with-mac/a4t/assets/a4t-select.png)

1. Specifica il server di tracciamento e la sandbox.

1. Scegli una metrica dell&#39;**[!UICONTROL obiettivo principale]**. Per i tipi di metrica, vedere [Metriche obiettivo supportate](#supported).

   * Per utilizzare [!DNL Adobe Target] per specificare l&#39;obiettivo di ottimizzazione, scegliere **[!UICONTROL Conversione]**.
   * Per utilizzare una metrica [!DNL Analytics] come obiettivo di ottimizzazione, scegli **[!UICONTROL Usa una metrica di Analytics]**, quindi seleziona una metrica da [!DNL Analytics]. È possibile utilizzare una metrica di conversione [!DNL Analytics] predefinita o un evento personalizzato [!DNL Analytics].

1. Salva e attiva l’attività.

   **[!UICONTROL Allocazione automatica]** utilizza la metrica selezionata per ottimizzare l&#39;attività, spingendo i visitatori all&#39;esperienza che massimizza la metrica dell&#39;obiettivo. **[!UICONTROL Targeting automatico]** utilizza la metrica selezionata per ottimizzare l&#39;attività, portando i visitatori a una migliore esperienza personalizzata.

1. Utilizza la scheda **[!UICONTROL Rapporti]** per visualizzare i rapporti dell&#39;attività in base alle metriche [!DNL Adobe Analytics] scelte. Fai clic su **[!UICONTROL Visualizza in Analytics]** per analizzare ulteriormente i dati e segmentare i dati di reporting.

## Metriche obiettivo supportate {#supported}

**[!UICONTROL A4T]** per **[!UICONTROL Allocazione automatica]** e **[!UICONTROL Targeting automatico]** consente uno qualsiasi dei tipi di metrica seguenti come metrica di obiettivo principale per l&#39;ottimizzazione:

* [!DNL Adobe Target] metriche di conversione
* [!DNL Adobe Analytics] metriche di conversione
* [!DNL Adobe Analytics] eventi personalizzati

>[!NOTE]
>
>Dopo aver selezionato **[!UICONTROL Usa una metrica di Analytics]**, seleziona **[!UICONTROL Massimizza tasso di conversione visitatore univoco]** per visualizzare le metriche di conversione [!DNL Adobe Analytics] disponibili e **[!UICONTROL Massimizza valore metrica per visitatore]** per esplorare [!DNL Adobe Analytics] eventi personalizzati.

[!DNL Target] consente metriche basate su eventi binomiali o su eventi continui quando **[!UICONTROL A4T]** viene utilizzato per **[!UICONTROL attività Allocazione automatica]** e **[!UICONTROL Targeting automatico]**.

| Tipo di metrica | Descrizione | Esempi |
|---|---|---|
| Metriche basate su eventi binomiali | Un evento binomiale si verifica o meno. Questi eventi sono anche chiamati eventi di Bernoulli, binari o discreti. | Un clic, una conversione, un ordine |
| Metriche basate su eventi continui | Queste metriche sono anche denominate metriche non binomiali o non di Bernoulli. | Ricavi, numero di prodotti ordinati, durata della sessione, numero di visualizzazioni di pagina nella sessione |

### Metriche non supportate {#unsupported-metrics}

>[!IMPORTANT]
>
>A partire dalla versione 22.15.1 di [!DNL Adobe Target Standard/Premium] (8 e 9 marzo 2023), [!DNL Target] continua a supportare le attività esistenti con le metriche non supportate (elencate nelle tabelle seguenti). Dopo il 9 settembre 2023, queste metriche non sono più supportate nelle attività esistenti e tutte le attività che utilizzano metriche non supportate vengono interrotte, per forzare la migrazione delle attività esistenti al nuovo comportamento.

+++ Impatto sulle [!UICONTROL attività Allocazione automatica]

| Nome metrica | Non più supportato in: |
| --- | --- |
| **[!UICONTROL averagepagedepth]** | Tasso di conversione, massimizzare il valore della metrica |
| **[!UICONTROL averagetimespentonsite]** | Tasso di conversione, massimizzare il valore della metrica |
| **[!UICONTROL rimbalzo]** | Tasso di conversione, massimizzare il valore della metrica |
| **[!UICONTROL mancati recapiti]** | Tasso di conversione, massimizzare il valore della metrica |
| **[!UICONTROL voci]** | Tasso di conversione, massimizzare il valore della metrica |
| **[!UICONTROL uscite]** | Tasso di conversione, massimizzare il valore della metrica |
| **[!UICONTROL visualizzazioni pagina]** | Massimizzare il valore della metrica |
| **[!UICONTROL ricarica]** | Massimizzare il valore della metrica |
| **[!UICONTROL visitatori]** | Tasso di conversione, massimizzare il valore della metrica |
| **[!UICONTROL visite]** | Massimizzare il valore della metrica |

+++

+++ Impatto sulle [!UICONTROL attività Targeting automatico]

| Nome metrica | Non più supportato in: |
| --- | --- |
| **[!UICONTROL cartremovals]** | Massimizzare il valore della metrica |
| **[!UICONTROL visualizzazioni pagina]** | Massimizzare il valore della metrica |
| **[!UICONTROL visitatori]** | Tasso di conversione, massimizzare il valore della metrica |
| **[!UICONTROL visite]** | Massimizzare il valore della metrica |

+++

## Limitazioni e note {#limitations}

Alcune limitazioni e note si applicano sia alle attività **[!UICONTROL Allocazione automatica]** che alle attività **[!UICONTROL Targeting automatico]**. Altre limitazioni e note si applicano a un tipo di attività o all’altro.

### Allocazione automatica e targeting automatico {#both}

* Quando [!DNL Adobe Analytics] è l&#39;origine per la generazione di rapporti per **[!UICONTROL Allocazione automatica]** o **[!UICONTROL Targeting automatico]**, i rapporti devono essere sempre visualizzati in [!DNL Analytics].
* Impossibile modificare l&#39;origine per la generazione di rapporti da [!DNL Analytics] a [!DNL Target] o viceversa dopo l&#39;attivazione di un&#39;attività.
* Le metriche calcolate non sono supportate come metriche obiettivo primarie, ma spesso è possibile ottenere il risultato desiderato selezionando un evento personalizzato come metrica obiettivo principale. Ad esempio, per ottimizzare per una metrica come &quot;completamenti modulo per visitatore&quot;, seleziona un evento personalizzato che corrisponda a &quot;completamenti modulo&quot; come metrica di obiettivo principale. [!DNL Target] normalizza automaticamente le metriche di conversione in base alla visita per tenere conto della distribuzione irregolare del traffico, pertanto una metrica calcolata non è necessaria per eseguire la normalizzazione.

### Allocazione automatica {#aa}

+++ Frequenza del corso di formazione

I modelli di **[!UICONTROL Allocazione automatica]** continuano ad addestrarsi ogni ora, come al solito.

+++

+++ Modelli di attribuzione

[!DNL Target] utilizza il modello di attribuzione predefinito [!DNL Adobe Analytics] per le attività **[!UICONTROL Allocazione automatica]** che utilizzano A4T.

+++

+++ Affidabilità

La formula di affidabilità utilizzata dalle attività **[!UICONTROL Allocazione automatica]** è diversa dalla formula visualizzata per impostazione predefinita nel pannello [!DNL Adobe Analytics] **[!UICONTROL A4T]**. [Come descritto](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), **[!UICONTROL L&#39;allocazione automatica]** utilizza intervalli di attendibilità più prudenti rispetto alle normali attività di **[!UICONTROL Test A/B]**. Questi livelli di affidabilità conservativi compensano le valutazioni ripetute (peeks) dei dati. Di conseguenza, il report predefinito in [!DNL Adobe Analytics] mostra intervalli di attendibilità più brevi rispetto agli intervalli utilizzati dall&#39;algoritmo **[!UICONTROL Allocazione automatica]**. L’esperienza preferita dagli algoritmi può ancora essere determinata dall’esperienza che riceve più visitatori univoci.

+++

+++ Stato vincitore

Attualmente, i badge [&#x200B; &quot;Ancora nessun vincitore&quot; e &quot;Vincitore&quot;](/help/main/c-activities/automated-traffic-allocation/determine-winner.md) non sono disponibili nel pannello **[!UICONTROL A4T]** in [!DNL Analysis Workspace]. Questi badge non sono inoltre disponibili quando lo stesso report viene visualizzato in [!DNL Target]. Un badge vincitore &quot;star&quot; visualizzato in un report [!DNL Target] per un&#39;attività **[!UICONTROL Allocazione automatica]** che utilizza A4T deve essere ignorato. Questo badge riflette i normali calcoli di affidabilità, non i calcoli utilizzati da **[!UICONTROL Allocazione automatica]**.

+++

### Targeting automatico {#at}

+++ Frequenza di addestramento e ritardo dei dati

I modelli di **[!UICONTROL Targeting automatico]** continuano ad addestrarsi ogni 24 ore, come al solito. Tuttavia, i dati dell&#39;evento di conversione provenienti da [!DNL Analytics] subiscono un ritardo di 6-24 ore. Di conseguenza, la distribuzione del traffico per [!DNL Target] tiene traccia degli ultimi eventi registrati in [!DNL Analytics]. Questo ritardo ha l’effetto maggiore nelle prime 48 ore dopo l’attivazione iniziale di un’attività. Trascorsi cinque giorni, le prestazioni dell&#39;attività rispecchiano più fedelmente il comportamento di conversione [!DNL Analytics].

Valuta di utilizzare **[!UICONTROL Allocazione automatica]** invece di **[!UICONTROL Targeting automatico]** per attività di breve durata in cui la maggior parte del traffico si verifica entro i primi cinque giorni dell&#39;attività.

+++

+++ Durata sessione

Quando [!DNL Analytics] è l&#39;origine dati per un&#39;attività di **[!UICONTROL Targeting automatico]**, le sessioni terminano dopo sei ore. Le conversioni che si verificano dopo sei ore non vengono conteggiate.

Per ulteriori informazioni, consulta [Modelli di attribuzione e intervalli di lookback](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/attribution/models.html?lang=it).

+++

## Esercitazioni {#tutorials}

[!DNL Adobe Analytics] **[!UICONTROL Analysis Workspace]** fornisce funzionalità di analisi estese, ma sono necessarie alcune modifiche al pannello predefinito **[!UICONTROL Analytics for Target]** per interpretare correttamente le attività **[!UICONTROL Allocazione automatica]** e **[!UICONTROL Targeting automatico]**. Le modifiche sono necessarie a causa delle differenze tra le attività di sperimentazione (A/B manuale e **[!UICONTROL Allocazione automatica]**) e le attività di personalizzazione (**[!UICONTROL Targeting automatico]**). Ciascuna delle seguenti esercitazioni illustra le modifiche consigliate per l&#39;analisi delle attività in [!DNL Analysis Workspace].

| Tipo di attività | Tutorial |
|---|---|
| **[!UICONTROL Allocazione automatica]** | [Come impostare rapporti A4T in Analysis Workspace per attività di allocazione automatica](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-allocate-activities.html?lang=it){target=_blank} |
| **[!UICONTROL Targeting automatico]** | [Come impostare rapporti A4T in Analysis Workspace per le attività di Targeting automatico](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=it){target=_blank} |

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t-at-aa.md}}
