---
keywords: Targeting;pubblico;creazione di rapporti;metrica di successo
description: Scopri come scegliere una metrica di successo in [!DNL Adobe Target] che qualifichi l'utente per il pubblico di reportistica.
title: Posso applicare un pubblico di reportistica a una metrica di successo?
feature: Success Metrics
role: User
level: Intermediate
exl-id: 6b2f6669-6178-4da4-850d-8b1ce796a50d
TQID: 'https://experienceleague.adobe.com/n3iyCzlY5oDOrCEqvo6nO51PvknlySPCMasQZ0JfIEM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 3%
---
# Applicare un pubblico di reportistica a una metrica di successo {#apply-reporting-audience}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come applicare un pubblico di reportistica a una metrica di successo, in modo che il reporting mostri i dati per quel pubblico dal punto scelto dell&#39;attività in poi.

>[!ENDSHADEBOX]

Per tutte le attività, l&#39;elenco a discesa **[!UICONTROL Applicato alle]** applica un pubblico a una metrica di successo, in modo che i numeri di reporting possano essere visualizzati dopo che la metrica è stata raggiunta e per le azioni successive. Ad esempio, un’attività esegue il targeting di tutti i visitatori che entrano dalla pagina Home e raggiungono la pagina di conversione. Per approfondire i visitatori che hanno aggiunto più di 50 $ al carrello prima della conversione, applica il pubblico alla metrica di successo raggiunta a quel punto.

![immagine di successo](assets/success_metric.png)

## Scegli dove applicare il pubblico {#applied-at}

L&#39;elenco a discesa **[!UICONTROL Applicato alle]** fornisce potenzialmente tre categorie. Ogni categoria corrisponde a una mbox che il visitatore deve aver raggiunto.

| Categoria | Il visitatore deve aver raggiunto |
| --- | --- |
| Qualsiasi visitatore dell’attività | Una mbox nella pagina di ingresso dell’attività |
| Solo i visitatori che raggiungono un determinato passaggio nell’attività | Una mbox che definisce un punto al centro dell’attività |
| Solo i visitatori che raggiungono la conversione | Mbox di conversione alla fine dell’attività |

>[!NOTE]
>
>[Le metriche di successo](/help/main/c-activities/r-success-metrics/success-metrics.md#overview) sono disponibili solo se sono configurate per l&#39;attività. Se non sono definite metriche di successo, nell&#39;elenco a discesa vengono visualizzate solo due opzioni: **[!UICONTROL Voce campagna]** e **[!UICONTROL Conversione]**.

## In che modo il pubblico filtra i dati {#how-it-filters}

Le metriche vengono considerate nel loro ordine nella definizione dell&#39;attività, con l&#39;obiettivo **[!UICONTROL principale]** che è l&#39;ultimo. Solo le metriche di successo che iniziano da quella a cui è applicato il pubblico mostrano dati di reporting segmentati dal pubblico. Le metriche di successo che lo precedono non vengono segmentate dal pubblico e mostrano tutti i dati dei visitatori.

Ad esempio, considera un’attività con Metrica di successo1, Metrica di successo2, Metrica di successo3 e Obiettivo principale. Reporting Audience1 è impostato su &quot;Entry&quot; e reporting Audience2 è impostato su Success Metric2. I tipi di pubblico filtrano i dati di reporting come segue:

|  | Visitatori | Metrica di successo1 | Metrica di successo 2 | Metrica di successo3 | Obiettivo principale |
|---|---|---|---|---|---|
| Pubblico1 | Applicato | Applicato | Applicato | Applicato | Applicato |
| Pubblico2 | Non applicato | Non applicato | Applicato | Applicato | Applicato |

## Visualizzare la segmentazione nel reporting {#view-segmentation}

Per visualizzare la segmentazione nel reporting, seleziona il pubblico desiderato dall&#39;elenco a discesa **[!UICONTROL Pubblico]** nel rapporto dell&#39;attività.

![immagine a discesa reporting_audience](assets/reporting_audience_dropdown.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-apply-reporting-audience-success-metric.md}}
