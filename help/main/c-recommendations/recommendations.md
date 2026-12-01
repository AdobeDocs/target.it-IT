---
keywords: Recommendations;consigli;criteri Recommendations;criteri consigli;algoritmi Recommendations;algoritmi consigli:attività;criteri;recommendations targeting;targeting consigli
description: Scopri le attività Consigli in Adobe [!DNL Target] che consentono di visualizzare automaticamente contenuti che potrebbero interessare ai clienti in base alle loro attività precedenti o ad altri algoritmi.
title: Cos'è [!DNL Target] Recommendations?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=it#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
feature: Recommendations
role: User
level: Beginner
exl-id: 0d986e17-bc99-4c08-a963-7f9a6619609a
TQID: 'https://experienceleague.adobe.com/gR3x6ABhdZNZ4lKvBHpJ-edRj7ZdCKBklMITXaLUhTA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 1a728b8cbedd47b1ecd6f3030d4853b444f5791b
workflow-type: tm+mt
source-wordcount: '861'
ht-degree: 66%
---
# Introduzione alla funzione Consigli {#recommendations}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri cosa fa [!DNL Adobe Target Recommendations], come funziona un consiglio e i termini utilizzati in questa sezione.

>[!ENDSHADEBOX]

Le attività [!DNL Adobe Target Recommendations] consentono di visualizzare automaticamente prodotti, servizi o contenuti che potrebbero interessare i visitatori in base alle loro attività precedenti, preferenze o ad altri algoritmi. [!DNL Recommendations] indirizza i visitatori a elementi rilevanti di cui potrebbero non essere a conoscenza e fornisce contenuti rilevanti al momento giusto e nel posto giusto.

>[!NOTE]
>
>Le attività [!DNL Recommendations] sono disponibili come parte della soluzione [Target Premium](/help/main/c-intro/intro.md#premium). Non sono disponibili in [!DNL Target Standard] senza una licenza [!DNL Target Premium].
>
>Se al momento disponi di [!DNL Recommendations Classic], consulta [Confronto tra Recommendations Classic e le attività Consigli di Target Premium](/help/main/c-recommendations/c-recommendations-faq/recommendations-classic-versus-recommendations-activities-target-premium.md) per ulteriori informazioni sulle due soluzioni.

[!DNL Recommendations] ottimizza e personalizza suggerimenti in tempo reale per diversi canali, app, pagine, messaggi di posta elettronica e altre opzioni di recapito per aumentare il coinvolgimento e la conversione riducendo al contempo il carico di gestione. Con [!DNL Recommendations] è possibile:

* Crea criteri (regole) sofisticati per automatizzare i consigli.
* Visualizza automaticamente i consigli utilizzando alcuni snippet di JavaScript.
* Test e ottimizzazione dei criteri e delle progettazioni che visualizzano i consigli.
* Generare rapporti sui risultati delle attività di generazione dei consigli.

Nella figura seguente vengono illustrati i consigli in una pagina web:

![immagine velocity_example](assets/velocity_example.png)

Un consiglio determina in che modo un prodotto viene suggerito a un visitatore, in base alle sue attività sul sito. Ad esempio:

| Azione desiderata | Consiglio |
|--- |--- |
| Incoraggiare chi acquista uno zaino a considerare l’acquisto di scarpe e bastoncini da trekking. | Creare un consiglio che mostra gli elementi acquistati spesso insieme, utilizzando i criteri “Chi ha acquistato questo ha acquistato anche”. |
| Aumentare il tempo che i visitatori passano su un sito multimediale consigliando contenuti simili a quelli che stanno guardando. | Creare un consiglio che suggerisce altri video, utilizzando i criteri “Chi ha visualizzato questo ha visualizzato anche”. |
| Suggerire ai clienti che hanno visualizzato informazioni su piani di risparmio di una banca di consultare anche le informazioni sui conti IRA. | Mostrare altri elementi acquistati dai visitatori dopo aver visualizzato un prodotto, senza mostrare il primo prodotto nei consigli, utilizzando i criterio “Chi ha visualizzato questo ha acquistato anche”. |

Per ulteriori informazioni su questi e altri criteri di [!DNL Recommendations], consulta [Criteri](/help/main/c-recommendations/c-algorithms/algorithms.md).

## Termini

Prima di utilizzare [!DNL Recommendations], acquisire familiarità con i termini utilizzati in questa sezione. Questi termini diventano più chiari quando si configurano le attività [!DNL Recommendations].

| Termine | Definizione |
| --- | --- |
| Attività | Le attività in [!DNL Target] ti consentono di personalizzare il contenuto per tipi di pubblico specifici e di testare le progettazioni di pagine. [!DNL Recommendations] è uno dei tipi di attività disponibili in [!DNL Target]. Per ulteriori informazioni, consulta [Tipi di attività di Target](/help/main/c-activities/target-activities-guide.md). |
| Entità | Le entità si riferiscono agli elementi che desideri consigliare. Le entità possono essere qualsiasi cosa, ad esempio prodotti, contenuti (articoli, presentazioni, immagini, filmati e programmi TV), annunci di lavoro, ristoranti e così via. Per ulteriori informazioni, consulta [Entità](/help/main/c-recommendations/c-products/products.md). |
| Feed | I feed vengono utilizzati per importare le entità in [!DNL Recommendations]. Le entità possono essere inviate tramite file CSV, il formato feed di Google Product Search e le classificazioni di prodotto Adobe Analytics. Per ulteriori informazioni, consulta [Feed](/help/main/c-recommendations/c-products/feeds.md). |
| Catalogo | I cataloghi si riferiscono all’intero set di prodotti (entità). Il catalogo può contenere molte raccolte, e consente di organizzare i prodotti in bucket o raggruppamenti logici. |
| Raccolta | Le raccolte si riferiscono a un insieme di elementi simili o correlati, ad esempio una singola categoria di prodotti. Tuttavia, puoi raggruppare qualsiasi elemento in una categoria adatta alla tua attività specifica, come prodotti in una determinata fascia di prezzo o colore o che possono essere di interesse in una particolare area geografica. Per ulteriori informazioni, consulta [Raccolte](/help/main/c-recommendations/c-products/collections.md). |
| Criteri | I criteri sono regole che determinano i prodotti da consigliare in base a un set predeterminato di comportamenti dei visitatori.<br>Alcuni esempi di criteri includono: <ul><li>Chi ha comprato questo ha acquistato anche quello</li><li>Chi ha visualizzato questo ha visualizzato anche quello</li><li>Articoli con attributi simili</li><li>Ultimo articolo acquistato</li><li>Categoria preferita</li></ul>  Per ulteriori informazioni, consulta [Criteri](/help/main/c-recommendations/c-algorithms/algorithms.md). |
| Progettazioni | Le progettazioni definiscono l’aspetto dei consigli in un’attività [!DNL Recommendations], ad esempio una riga, una colonna, una tabella o una griglia. L’illustrazione nella parte superiore di questo articolo mostra una progettazione 4x1. Per ulteriori informazioni, consulta [Creare una progettazione](/help/main/c-recommendations/c-design-overview/create-design.md). |
| Posizioni | Le posizioni si riferiscono a un’area di contenuto specifica su una pagina web, un’app mobile o un’e-mail in cui esegui un’attività a scopo di personalizzazione e ottimizzazione. |
| Tipi di pubblico | I tipi di pubblico sono gruppi di partecipanti a un’attività simili che visualizzano un’attività mirata. Un pubblico è un gruppo di persone con le stesse caratteristiche, ad esempio nuovi visitatori, visitatori di ritorno o visitatori provenienti da una specifica area geografica. La funzione Pubblico consente di indirizzare contenuti ed esperienze diversi a tipi di pubblico specifici per ottimizzare le attività di marketing digitale presentando al momento giusto i messaggi più appropriati ai vari visitatori. Per ulteriori informazioni, consulta [Tipi di pubblico](/help/main/c-target/target.md). |
| Consigli come offerta | Funzione che consente di includere i consigli all’interno di attività di test A/B (tra cui Allocazione automatica e Targeting automatico) e di Targeting esperienza (XT). Per ulteriori informazioni, consulta [Consigli come offerta](/help/main/c-recommendations/recommendations-as-an-offer.md). |

## Video di formazione: Tipi di attività ![Icona Panoramica](/help/main/assets/overview.png)

Questo video spiega i tipi di attività disponibili in [!DNL Target Standard/Premium]. [!DNL Recommendations] è discusso a partire dal minuto 7:20.

* Descrizione dei tipi di attività inclusi in [!DNL Adobe Target]
* Selezionare il tipo di attività appropriato per i tuoi obiettivi
* Descrizione del flusso di lavoro guidato in tre passaggi da applicare a tutti i tipi di attività

>[!VIDEO](https://video.tv.adobe.com/v/36365?captions=ita)

<!--
## Adobe Target Basics Webinar: Introduction to Recommendations ![Tutorial badge](/help/main/assets/tutorial.png) {#intro-to-recs}

The *Introduction to Recommendations* webinar includes an in-depth exploration of how to leverage the value of [!DNL Adobe Target Recommendations]. Find out how this [!DNL Target] activity automatically displays products or content that might interest your customers by optimizing real-time suggestions based on previous visits. Further, dive into the [!DNL Target] UI for a step-by-step overview of how to build a [!DNL Recommendations] activity.

[Introduction to Recommendations](https://adobecustomersuccess.adobeconnect.com/p8gt31drhs3e/?OWASP_CSRFTOKEN=4bd6cac5d0806167ee0a5449ba93d6300548d09c922bcb751c38973897a5703a)
-->

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-recommendations.md}}
