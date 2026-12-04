---
keywords: aem;experience manager;adobe experience manager;integrare;integrazione;frammenti di esperienza;frammenti di contenuto
description: Scopri come utilizzare i frammenti di esperienza e di contenuto [!DNL Adobe Experience Manager] nelle attività di [!DNL Adobe Target].
title: Introduzione a [!UICONTROL Frammenti di esperienza] e [!UICONTROL Frammenti di contenuto] in AEM
feature: Integrations
role: User
level: Beginner, Intermediate
exl-id: 6f1a02da-8f59-4a8b-8e97-c20444ef53c8
TQID: https://experienceleague.adobe.com/OlgveSjoE0rh1orFsbEZVCSbjd3TKEk8fdBbbXtLxhA
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '390'
ht-degree: 12%
---
# Introduzione a [!UICONTROL Frammenti di esperienza] e [!UICONTROL Frammenti di contenuto] in AEM {#aem-fragments}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL Frammenti di esperienza]** e **[!UICONTROL Frammenti di contenuto]** vengono utilizzati nelle attività [!DNL Target] e dove è disponibile ogni tipo di frammento.

>[!ENDSHADEBOX]

**[!UICONTROL I frammenti di esperienza]** (XF) e **[!UICONTROL i frammenti di contenuto]** (CF) creati in [!DNL Adobe Experience Manager] (AEM) possono essere utilizzati nelle attività [!DNL Target] per facilitare l&#39;ottimizzazione e la personalizzazione.

## Panoramica {#overview}

L&#39;utilizzo di **[!UICONTROL Frammenti di esperienza]** e **[!UICONTROL Frammenti di contenuto]** creati in [!DNL AEM] nelle attività [!DNL Target] combina la facilità d&#39;uso e la potenza di [!DNL AEM] con le funzionalità di intelligenza artificiale (IA) e apprendimento automatico (ML) di [!DNL Target], per testare e personalizzare le esperienze su larga scala.

[!DNL AEM] riunisce tutti i contenuti e le risorse in una posizione centrale, alimentando la strategia di personalizzazione. [!DNL AEM] consente di creare contenuti per desktop, tablet e dispositivi mobili in un&#39;unica posizione senza scrivere codice. Non è necessario creare pagine per ogni dispositivo, perché [!DNL AEM] regola automaticamente ogni esperienza per ogni dispositivo utilizzando il contenuto.

[!DNL Target] offre esperienze personalizzate su larga scala basate su una combinazione di approcci di apprendimento automatico basati sulle regole e guidati dall&#39;intelligenza artificiale che incorporano variabili comportamentali, contestuali e offline.

**[!UICONTROL Frammenti di esperienza]** e **[!UICONTROL Frammenti di contenuto]** collegano i creatori di contenuti e di esperienze e i manager ai professionisti dell&#39;ottimizzazione e della personalizzazione che guidano i risultati di business utilizzando [!DNL Target].

## Disponibilità e requisiti {#availability}

Queste funzionalità richiedono un account cliente [!DNL Adobe Experience Manager] (AEM). I requisiti e i compositori differiscono per ciascun tipo di frammento.

| Tipo frammento | Requisiti | Compositori che possono utilizzare il frammento |
|---|---|---|
| **[!UICONTROL Frammenti esperienza]** | [Requisiti dei frammenti esperienza](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md#requirements) | Il [Compositore esperienza visivo](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) e il [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md) |
| **[!UICONTROL Frammenti di contenuto]** | [Requisiti dei frammenti di contenuto](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md#requirements) | Solo il [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md) |

La disponibilità di **[!UICONTROL Frammenti esperienza]** e **[!UICONTROL Frammenti contenuto]** dipende dal tipo di attività.

| Tipo di attività | Disponibile |
|---|---|
| [**[!UICONTROL Test A/B]**](/help/main/c-activities/t-test-ab/test-ab.md) | Sì |
| [**[!UICONTROL Allocazione automatica]**](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Sì |
| [**[!UICONTROL Targeting automatico]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Sì |
| [**[!UICONTROL Automated Personalization &#x200B;]**(AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Sì |
| [**[!UICONTROL Targeting esperienza &#x200B;]**(XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Sì |
| [**[!UICONTROL Test multivariato &#x200B;]**(MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | No |
| [**[!UICONTROL Consigli]**](/help/main/c-recommendations/recommendations.md) | No |

## Differenza tra frammenti di esperienza e frammenti di contenuto {#difference}

[!DNL Adobe Experience Manager] **[!UICONTROL Frammenti di esperienza]** e **[!UICONTROL Frammenti di contenuto]** possono sembrare simili in superficie, ma ogni tipo di frammento svolge ruoli chiave in casi d&#39;uso diversi.

Per ulteriori informazioni su come **[!UICONTROL Frammenti di esperienza]** e **[!UICONTROL Frammenti di contenuto]** sono simili e diversi e su quando e come utilizzarli, consulta [Comprendere [!UICONTROL Frammenti di contenuto] e [!UICONTROL Frammenti di esperienza]](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/content-fragments/understand-content-fragments-and-experience-fragments.html?lang=it){target=_blank}.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-aem-experience-and-content-fragments.md}}
