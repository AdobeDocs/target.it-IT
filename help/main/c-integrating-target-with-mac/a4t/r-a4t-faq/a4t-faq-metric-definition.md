---
keywords: faq;domande frequenti;analytics for target;a4T;metriche;definizioni metriche
description: Risposte alle domande sulle definizioni delle metriche e sull'utilizzo di Analytics per [!DNL Target] (A4T). A4T abilita il reporting di Analytics per le attività [!DNL Target].
title: Definizioni delle metriche - Domande frequenti su A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 97442622-ba6d-46f8-bfac-72638875d889
TQID: 'https://experienceleague.adobe.com/CLUm25T-5PCOzdXVL94kCgvqM-OL3dZzWXkG1qmN8IE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '361'
ht-degree: 10%
---
# Definizioni delle metriche - Domande frequenti su A4T {#a4t-faq-metric-definition}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri le risposte alle domande frequenti sulle definizioni delle metriche quando [!DNL Analytics] viene utilizzato come origine per la generazione di rapporti per [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Questa pagina risponde alle domande frequenti sulle definizioni delle metriche quando [!DNL Adobe Analytics] viene utilizzato come origine per la generazione di rapporti per [!DNL Adobe Target] (A4T).

+++ Scadenza dell’iscrizione all’attività

La scadenza predefinita per l’attività è di 90 giorni dopo l’ultima interazione di un visitatore con l’attività. Le azioni di un visitatore vengono conteggiate nell’attività fino a quel momento, anche se il visitatore non vede più l’attività. Se necessario, questa impostazione può essere regolata dall’Assistenza clienti. Tuttavia, questa impostazione è globale per tutte le attività, quindi non deve essere regolata per un solo caso.

+++

+++ Impostazioni avanzate non accessibili per le metriche dell’obiettivo

Le opzioni **[!UICONTROL Impostazioni avanzate]** non sono disponibili per le attività che utilizzano [!DNL Analytics] come origine per la generazione di rapporti (A4T).

Per le attività che utilizzano A4T, la metrica di obiettivo utilizza sempre le impostazioni **[!UICONTROL Incrementa il conteggio e mantieni l&#39;utente nell&#39;attività]** e **[!UICONTROL Su ogni impression]**. Queste impostazioni sono *non* configurabili.

Per le attività non A4T, le [opzioni Impostazioni avanzate](/help/main/c-activities/r-success-metrics/success-metrics.md#section_7CE95A2FA8F5438E936C365A6D43BC5B) gestiscono il modo in cui viene misurato il successo. Le opzioni includono l’aggiunta di dipendenze, la scelta di mantenere l’utente nell’attività o rimuoverlo e se contare la metrica una volta per partecipante o su ogni impression. Le opzioni **[!UICONTROL Impostazioni avanzate]** sono accessibili in un&#39;attività non A4T facendo clic sui puntini di sospensione verticali > **[!UICONTROL Impostazioni avanzate]**, come illustrato di seguito:

![Impostazioni avanzate](/help/main/c-activities/r-success-metrics/assets/advanced-settings.png)

+++

+++ Metriche calcolate e mbox SiteCatalyst:Event

Le metriche calcolate creano metriche personalizzate derivate da segmenti o calcoli matematici. In passato, la mbox `SiteCatalyst:Event` è stata utilizzata dove `evar27=shoes` e l&#39;evento è `purchase`. Ora viene creato un segmento in cui `evar27=shoes`, quindi viene creata una metrica calcolata in cui l&#39;evento è `purchase`, con il segmento applicato. Queste metriche possono essere create in qualsiasi momento, anche dopo che l’attività è in corso. Possono quindi essere utilizzati in qualsiasi report in [!DNL Analytics].

+++

+++ Attribuzione delle conversioni a più campagne

Sì, A4T attribuisce conversioni a più campagne quando si utilizza l’impostazione &quot;Allocazione completa&quot;.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-metric-definition.md}}
