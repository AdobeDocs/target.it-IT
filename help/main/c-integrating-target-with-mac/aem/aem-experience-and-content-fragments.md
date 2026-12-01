---
keywords: aem;experience manager;adobe experience manager;integrare;integrazione;frammenti di esperienza;frammenti di contenuto
description: Scopri come utilizzare i frammenti di esperienza e di contenuto [!DNL Adobe Experience Manager] nelle attività di [!DNL Adobe Target].
title: Come si utilizzano [!DNL Adobe Experience Manager] (AEM) [!UICONTROL Frammenti esperienza] e [!UICONTROL Frammenti contenuto]?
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '412'
ht-degree: 35%
---
# Introduzione a [!UICONTROL Frammenti di esperienza] e [!UICONTROL Frammenti di contenuto] in AEM

Utilizza [!UICONTROL Frammenti di esperienza] (XF) e [!UICONTROL Frammenti di contenuto] (CF) creati in [!DNL Adobe Experience Manager] (AEM) in [!DNL Target] attività per facilitare l&#39;ottimizzazione e la personalizzazione.

L&#39;utilizzo di [!UICONTROL Frammenti di esperienza] e [!UICONTROL Frammenti di contenuto] creati in [!DNL AEM] nelle attività [!DNL Target] consente di combinare la facilità d&#39;uso e la potenza di [!DNL AEM] con le potenti capacità dell&#39;intelligenza artificiale (IA) e dell&#39;apprendimento automatico (ML) in [!DNL Target] per testare e personalizzare le esperienze su larga scala.

[!DNL AEM] riunisce tutti i contenuti e le risorse in una posizione centrale per alimentare la tua strategia di personalizzazione. [!DNL AEM] consente di creare facilmente contenuti per desktop, tablet e dispositivi mobili in un&#39;unica posizione senza scrivere codice. Non è necessario creare pagine per ogni dispositivo. [!DNL AEM] regola automaticamente ogni esperienza per ogni dispositivo che utilizza il contenuto.

[!DNL Target] consente di fornire esperienze personalizzate su grande scala in base a una combinazione di approcci di apprendimento automatico basato su regole e su intelligenza artificiale tenendo conto di variabili comportamentali, contestuali e offline.

[!UICONTROL Frammenti di esperienza] e [!UICONTROL Frammenti di contenuto] rappresentano un enorme passo avanti per collegare i creatori e i manager di contenuti/esperienze ai professionisti dell&#39;ottimizzazione e della personalizzazione che stanno guidando i risultati aziendali utilizzando [!DNL Target].

## Considerazioni

Durante l&#39;utilizzo di AEM [!UICONTROL Frammenti esperienza] e [!UICONTROL Frammenti contenuto] in [!DNL Target], considera quanto segue:
* Queste funzionalità sono disponibili solo per chi è cliente [!DNL Adobe Experience Manager] (AEM). Assicurati di soddisfare i requisiti di ogni tipo di frammento: [Frammento di esperienza](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md#requirements) o [Frammento di contenuto](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md#requirements).
* [!UICONTROL Frammenti di esperienza] e [!UICONTROL Frammenti di contenuto] sono disponibili per i seguenti tipi di attività:

  * [[!UICONTROL Test A/B]](/help/main/c-activities/t-test-ab/test-ab.md)
  * [[!UICONTROL Allocazione automatica]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
  * [[!UICONTROL Targeting automatico]](/help/main/c-activities/auto-target/auto-target-to-optimize.md)
  * [[!UICONTROL Automated Personalization] (AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md)
  * [[!UICONTROL Targeting dell’esperienza] (XT)](/help/main/c-activities/t-experience-target/experience-target.md)

* [!UICONTROL Frammenti di esperienza] e [!UICONTROL Frammenti di contenuto] non sono disponibili per i seguenti tipi di attività:

  * [[!UICONTROL Test multivariato] (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)
  * [[!UICONTROL Funzione Consigli]](/help/main/c-recommendations/recommendations.md)

* È possibile utilizzare [!UICONTROL Frammenti di esperienza] in [!DNL Target] attività utilizzando il [Compositore esperienza visivo](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) e il [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md).
* Puoi utilizzare [!UICONTROL Frammenti di contenuto] in [!DNL Target] attività utilizzando solo il [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md).

## Qual è la differenza tra [!UICONTROL Frammenti esperienza] e [!UICONTROL Frammenti contenuto]?

[!DNL Adobe Experience Manager] [!UICONTROL Frammenti di esperienza] e [!UICONTROL Frammenti di contenuto] possono sembrare simili in superficie, ma ogni tipo di frammento svolge ruoli chiave in casi d&#39;uso diversi.

Per ulteriori informazioni su come [!UICONTROL Frammenti di esperienza] e [!UICONTROL Frammenti di contenuto] sono simili, diversi, e quando e come utilizzarli, consulta [Comprendere [!UICONTROL Frammenti di contenuto] e [!UICONTROL Frammenti di esperienza]](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/content-fragments/understand-content-fragments-and-experience-fragments.html?lang=it){target=_blank} nella [Guida ai video e alle esercitazioni di AEM Sites](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/overview.html?lang=it){target=_blank}.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-aem-experience-and-content-fragments.md}}
