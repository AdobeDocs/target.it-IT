---
keywords: report;targeting automatico;targeting automatico;AT;report
description: Scopri come interpretare il rapporto di riepilogo del Targeting automatico in Adobe Target. Da questo rapporto puoi passare ai rapporti Segmenti automatizzati e Attributi importanti.
title: Come si utilizza il rapporto di riepilogo del Targeting automatico?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 098fcc0e-8e17-4898-ab2f-ec74472562ff
TQID: 'https://experienceleague.adobe.com/de9ST0undYRSL-BMmwEhvbU7PsfHgYieNAWY-qsQ-Z8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '699'
ht-degree: 5%
---
# [!UICONTROL Rapporto di riepilogo del Targeting automatico] {#auto-target-summary-report}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come visualizzare e interpretare il rapporto **[!UICONTROL Riepilogo targeting automatico]**, che confronta le prestazioni di esperienze personalizzate e distribuite in modo casuale.

>[!ENDSHADEBOX]

Il report **[!UICONTROL Riepilogo targeting automatico]** mostra le prestazioni dell&#39;algoritmo di personalizzazione di un&#39;attività **[!UICONTROL Targeting automatico]** rispetto alle esperienze distribuite in modo casuale. Consente di valutare i risultati dell&#39;attività in [!DNL Adobe Target].

>[!NOTE]
>
>**[!UICONTROL Targeting automatico]** è disponibile come parte della soluzione [!DNL Target Premium]. Non è disponibile in [!DNL Target Standard] senza una [licenza Target Premium](/help/main/c-intro/intro.md#premium).

## Visualizzare il rapporto

Il report è disponibile dalla scheda **[!UICONTROL Report]** dell&#39;attività.

1. Dalla pagina **[!UICONTROL Attività]**, fai clic sull&#39;attività **[!UICONTROL Targeting automatico]** desiderata. Per filtrare un lungo elenco di attività, vedere [Visualizzare un report](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).
1. Fai clic sulla scheda **[!UICONTROL Rapporti]**, quindi fai clic sull&#39;icona della visualizzazione che desideri visualizzare:

   | Icona | Rapporto |
   |--- |--- |
   | **[!UICONTROL Vista tabella]** ( ![Icona Vista tabella](/help/main/assets/icons/Table.svg) ) | Il rapporto sotto forma di tabella. Vedi [Vista tabella](#table-view). |
   | **[!UICONTROL Vista grafico]** ( ![Icona Vista grafico](/help/main/assets/icons/GraphTrend.svg) ) | Il rapporto sotto forma di grafico. Vedi [Vista grafico](#graph-view). |
   | **[!UICONTROL Segmenti automatizzati]** ( ![Rapporto Segmenti automatizzati](/help/main/assets/icons/AutomatedSegment.svg) ) | Il report [**[!UICONTROL Segmenti automatizzati &#x200B;]**](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md). |
   | **[!UICONTROL Attributi importanti]** ( ![Icona Attributi importanti](/help/main/assets/icons/ViewList.svg) ) | Il report [**[!UICONTROL Attributi importanti &#x200B;]**](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). |

## Vista tabella {#table-view}

Le sezioni seguenti forniscono suggerimenti e considerazioni per interpretare la **[!UICONTROL Vista tabella]** di un report **[!UICONTROL Targeting automatico]**.

### Righe e colonne della tabella

Le righe della tabella consentono di comprendere le prestazioni dell’attività:

* Le prime due righe mostrano i risultati di un test A/B tra i visitatori assegnati al controllo (ovvero, esperienze distribuite in modo casuale) e i visitatori assegnati all’algoritmo di personalizzazione. Queste informazioni misurano le prestazioni dell’algoritmo di personalizzazione rispetto al controllo fornito in modo casuale.
* Le righe restanti mostrano risultati a livello di esperienza. Per ogni esperienza, confrontano la risposta media dei visitatori a cui è stata mostrata l’esperienza come controllo casuale con la risposta media dei visitatori a cui è stata mostrata l’esperienza dall’algoritmo di personalizzazione.

Le colonne della tabella mostrano il numero di visite, il tasso di conversione, l’incremento medio e il livello di affidabilità e l’affidabilità. Per ulteriori informazioni, vedere [Calcoli statistici nei test A/B](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

### Icone del modello

Un’icona di spunta verde accanto a un’esperienza indica che per quell’esperienza è stato generato un modello di apprendimento automatico personalizzato. Un&#39;icona orologio indica che non è stato distribuito abbastanza traffico per generare il modello.

Il modello è stato creato in base all’esperienza, quindi alcune esperienze possono visualizzare un segno di spunta verde e altre un’icona con l’orologio. In questo caso, viene inviato ulteriore traffico alle esperienze con modelli non generati, per velocizzare la creazione di modelli per tutte le esperienze. Per iniziare la personalizzazione, almeno due esperienze devono avere modelli generati (spunta verde).

### Interpretare l’incremento

* Confrontare il tasso di conversione dell&#39;esperienza A con quello dell&#39;esperienza B non è il confronto corretto in **[!UICONTROL Targeting automatico]**. La domanda è se l&#39;esperienza A funziona meglio quando viene fornita in modo intelligente rispetto a quando viene fornita in modo casuale (in altre parole, rispetto al controllo). Presta attenzione quando interpreti l’incremento di singole esperienze, perché l’algoritmo di personalizzazione tenta di ottimizzare la metrica di successo sull’intera attività, non su ogni singola esperienza.
* Le esperienze con l&#39;incremento maggiore possono essere considerate come quelle che presentano la più alta differenziazione all&#39;interno della popolazione. In altre parole, l’algoritmo ha trovato un segmento che preferisce di più quella particolare esperienza.

## Vista grafico {#graph-view}

Utilizza i due elenchi a discesa del grafico per scegliere le metriche desiderate, la metodologia di conteggio e altro ancora. Per ulteriori informazioni, vedere [Introduzione alle impostazioni dei report](/help/main/c-reports/c-report-settings/report-settings.md).

## Rapporti Approfondimenti personalizzazione

Le icone **[!UICONTROL Segmenti automatizzati]** e **[!UICONTROL Attributi importanti]** aprono i due report **[!UICONTROL Personalization Insights]**. Il rapporto **[!UICONTROL Segmenti automatizzati]** mostra la risposta dei segmenti automatizzati definiti dai modelli di personalizzazione [!DNL Target] alle offerte ed esperienze nell&#39;attività. Il report **[!UICONTROL Attributi importanti]** mostra gli attributi principali che hanno influenzato il modello e la loro importanza relativa. Per ulteriori informazioni, consulta [Rapporti Approfondimenti Personalization](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md).

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-auto-target-summary-report.md}}
