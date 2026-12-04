---
keywords: Targeting;rapporto AP;rapporti di personalizzazione automatizzata;targeting automatico;auto targeting;rapporto di targeting automatico;report di targeting automatico;personalizzazione;approfondimenti;FAQ;domande frequenti;attributi importanti
description: Scopri come utilizzare il rapporto [!UICONTROL Attributi importanti] che mostra gli attributi principali che hanno influenzato il modello di personalizzazione e la loro importanza relativa.
title: Cos’è il rapporto Attributi importanti?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=it#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: c1069ca7-e221-4865-a82e-6cff5b4c0055
TQID: 'https://experienceleague.adobe.com/4G8mYap2O5RW5wr9YvXEaHm2k-oNQVVCHyKv4ltaNHo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '659'
ht-degree: 7%
---
# [!UICONTROL Rapporto Attributi importanti] {#important-attributes-report}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come accedere e interpretare il rapporto **[!UICONTROL Attributi importanti]**, che mostra gli attributi che hanno maggiormente influenzato il modello di personalizzazione di un&#39;attività di Personalizzazione automatizzata (AP) o Targeting automatico (AT).

>[!ENDSHADEBOX]

Il report **[!UICONTROL Attributi importanti]** è uno dei due report **[!UICONTROL Personalization Insights]** disponibili per gli utenti di **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Targeting automatico]** (AT) attività. Nelle diverse attività, i diversi attributi sono più o meno importanti per il modo in cui il modello decide di personalizzare e questo rapporto mostra i principali attributi che hanno influenzato il modello e la loro importanza relativa.

Per informazioni sui requisiti che un&#39;attività deve soddisfare per visualizzare il report, vedere [Considerazioni](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations).

## Accedere al rapporto {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

Per accedere al report, seguire i passaggi descritti in [Accedere ai report](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports) e fare clic sull&#39;icona **[!UICONTROL Attributi importanti]** ( ![Icona Attributi importanti](/help/main/assets/icons/ViewList.svg) ). Il rapporto non è disponibile per almeno 15 giorni dopo l’attivazione dell’attività.

![Icona Attributi importanti](../assets/attributes_report.png)

Gli intervalli di date disponibili sono 15, 30 e 60 giorni. Quando scarichi il rapporto in formato CSV, il download include l’elenco completo dei primi 100 attributi, mentre il rapporto nell’interfaccia utente include solo i primi 10. Se un attributo che stai cercando non è nel rapporto, ciò non significa che l’attributo non abbia influenzato l’attività. Significa solo che l’attributo non è incluso nell’elenco dei primi 100 attributi.

## Interpretare il rapporto

La tabella seguente spiega come interpretare il rapporto e ne descrive gli elementi:

| Elemento | Dettagli |
|--- |--- |
| Grafico a barre | Il grafico a barre multicolore nella parte superiore dello schermo consente di visualizzare i punteggi di importanza relativa. Ogni colore è mappato al punto accanto al rispettivo attributo nella tabella. Puoi anche passare il cursore su un colore specifico nel grafico a barre per visualizzare l’attributo che rappresenta. I punteggi di importanza dei 100 attributi principali totalizzano fino al 100%. Per ulteriori informazioni su come aggiungere attributi utilizzabili dai modelli di personalizzazione [!DNL Target], vedere [Caricamento di dati per gli algoritmi Personalization di destinazione](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md). |
| Grafico Ranking attributi del modello | Il grafico **Classifica attributi modello** include i primi 10 attributi più importanti per il modo in cui il modello di personalizzazione [!DNL Target] ha deciso il contenuto da mostrare a ogni visitatore. Il punteggio di importanza mostra l’importanza di un attributo specifico per i modelli di personalizzazione in questa attività, rispetto ai primi 100 attributi. |

## Domande frequenti {#section_740910A52FA646B4AC9452F98C2F5719}

Le seguenti domande si applicano al report **[!UICONTROL Attributi importanti]**. Per le domande applicabili a entrambi i report **[!UICONTROL Personalization Insights]**, vedi [Domande frequenti](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions).

+++ Qual è il punteggio di importanza dell&#39;attributo nel rapporto Attributi importanti?

Il punteggio di importanza nella parte **Classifica di importanza attributi** del rapporto mostra le variabili considerate più importanti dall&#39;algoritmo quando ha determinato come dividere tutti i visitatori nei segmenti identificati. A ciascuno dei primi 100 attributi utilizzati dal modello viene assegnato un punteggio percentuale.

+++

+++ È possibile rimuovere un attributo che non si desidera utilizzare per l’apprendimento del modello?

Sì. L&#39;API **[!UICONTROL Models]**, denominata anche API di Inserisce nell&#39;elenco Bloccati di Automated Personalization, consente agli utenti di visualizzare e gestire l&#39;elenco di attributi (o funzionalità) utilizzati nei modelli di apprendimento automatico per le attività **&#x200B;**&#x200B;(AP) e **[!UICONTROL Targeting automatico]** (AT). Per escludere uno o più attributi dall’utilizzo da parte dei modelli, utilizza Models API per aggiungere tali attributi al inserisco nell&#39;elenco Bloccati di.

Per informazioni dettagliate, consulta [Panoramica di Models API](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api.html?lang=it){target=_blank}. Per utilizzare l&#39;API per bloccare gli attributi, vedere [Models API](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api-overview.html?lang=it){target=_blank}.

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-important-attributes-report.md}}
