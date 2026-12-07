---
keywords: Targeting;filtro pubblico;tipi di pubblico;filtro
description: Scopri come utilizzare i filtri del pubblico in [!DNL Adobe Target] per visualizzare i dati dei visitatori che condividono le stesse caratteristiche.
title: Filtri del pubblico per la generazione di rapporti
feature: Audiences
role: User
level: Intermediate
exl-id: af8dae97-4b10-4edb-a0e6-0d8daf2f0d22
TQID: https://experienceleague.adobe.com/7h16ay64Y1IVu2CbkEJny-rnGms80q8X7G6gOM1P900
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '503'
ht-degree: 13%
---
# Filtri del pubblico per la generazione di rapporti {#audience-filters}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come utilizzare i filtri del pubblico per confrontare le prestazioni delle esperienze per gruppi specifici di visitatori e quali linee guida seguire durante la configurazione.

>[!ENDSHADEBOX]

I filtri (o tipi di pubblico) di [!DNL Adobe Target] sono gruppi di visitatori che condividono una caratteristica specifica o un insieme di caratteristiche. Specificano i tipi di pubblico utilizzati per i rapporti, in modo che le prestazioni di un pubblico possano essere confrontate con il traffico complessivo. Ad esempio, mostrano se i vincitori erano diversi per le varie fonti di traffico, rispetto al traffico generale. I filtri del pubblico aiutano a scoprire tipi di pubblico che potrebbero essere potenzialmente indirizzati a contenuti diversi, perché in molti casi un vincitore non soddisfa tutto il traffico.

Ad esempio, i visitatori che arrivano a una pagina da un determinato motore di ricerca potrebbero essere un solo pubblico. Altri tipi di pubblico possono essere basati su genere, età, posizione, stato di registrazione, cronologia degli acquisti o semplicemente su qualsiasi altro dettaglio che può essere raccolto sui visitatori. I filtri del pubblico dividono il traffico dei visitatori e confrontano le prestazioni dell’esperienza per ciascun segmento di traffico.

## Linee guida {#guidelines}

Quando si pianifica di utilizzare i filtri di pubblico per un&#39;attività, occorre prendere in considerazione le seguenti linee guida:

* **I visitatori possono essere in più tipi di pubblico.** Se sono presenti due tipi di pubblico impostati (ad esempio, &quot;nuovi visitatori&quot; e &quot;visitatori da Google&quot;) e una persona soddisfa entrambi i criteri, questo visitatore viene conteggiato e tracciato in entrambi i tipi di pubblico. Di conseguenza, la somma dei visitatori nei tipi di pubblico non corrisponde al numero di visitatori in un&#39;attività.
* **Imposta i tipi di pubblico prima di avviare l&#39;attività.** I dati sui tipi di pubblico non possono essere recuperati retroattivamente. Quando i filtri del pubblico non sono configurati prima dell’inizio dell’attività e vengono quindi utilizzati dopo che l’attività è stata eseguita per un determinato periodo di tempo, i dati per il tempo già trascorso non vengono raccolti.
* **Inizia con due o quattro tipi di pubblico.** Concentrati sulle informazioni di base, ad esempio l’origine del traffico.
* **Rinomina i tipi di pubblico in base alle esigenze.** Un pubblico può essere rinominato senza influire sui dati, per rendere il nome del pubblico più significativo per i risultati raccolti, anche se l’attività è attiva.
* **Immettere valori precisi.** I valori dei filtri dei tipi di pubblico sono sensibili all’uso di maiuscole e minuscole. Ad esempio, per un pubblico che filtra le città, utilizza la condizione &quot;OR&quot; per includere possibili variazioni di ortografia e maiuscolo, come &quot;Vienna&quot;, &quot;vienna&quot;, &quot;wien&quot; e &quot;Wien&quot;.
* **I tipi di pubblico creati dall&#39;elenco [!UICONTROL Tipi di pubblico] possono essere riutilizzati.** I tipi di pubblico creati come parte di un&#39;attività non possono essere riutilizzati.

## Impostare i tipi di pubblico e generare rapporti su di essi {#set-up-audiences}

Nella tabella seguente sono elencate le attività da impostare e creare rapporti sui tipi di pubblico, con le pagine che li descrivono:

| Attività | Argomento |
|--- |--- |
| Crea l&#39;attività o il test appropriati. | [Attività e test](/help/main/c-intro/target-key-concepts.md) |
| Crea i tipi di pubblico, se necessario. | [Creare un pubblico](/help/main/c-target/c-audiences/create-audience.md) |
| Se necessario, combina più tipi di pubblico. | [Combinare più tipi di pubblico](/help/main/c-target/combining-multiple-audiences.md) |
| Applica i tipi di pubblico nella pagina Obiettivi e impostazioni dell’attività. | Test A/B, Targeting esperienza e Test multivariato: [Obiettivi e impostazioni](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#ab-goals-and-settings)<br>Automated Personalization: [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>Consigli: [Impostazioni attività consigli](/help/main/c-recommendations/t-create-recs-activity/recs-activity-settings.md)<br>Impostazioni attività: [Impostazioni attività](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC) |
| Visualizza i rapporti con informazioni sui filtri dei tipi di pubblico. | [Impostazioni dei rapporti](/help/main/c-reports/c-report-settings/report-settings.md) |

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-managing-audience-filters.md}}
