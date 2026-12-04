---
keywords: Targeting;AP reports;automated personalization reports;activity level report;offer level report;offer detail report;faq
description: Scopri come interpretare il rapporto di riepilogo di Automated Personalization in Adobe Target. Da questo rapporto puoi passare ai rapporti Segmenti automatizzati e Attributi importanti.
title: Come si utilizzano i rapporti di riepilogo di Automated Personalization?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=it#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 2708eba4-72d5-4e6b-b01b-d27de03463b2
TQID: 'https://experienceleague.adobe.com/Gj9Jo0NHnSxGE4BpvFbd0SudYjbkP4yrV3GFHWHNPjw'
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
source-wordcount: '758'
ht-degree: 6%
---
# Rapporto di riepilogo per Automated Personalization {#ap-summary-reports}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come visualizzare e interpretare i report di riepilogo del **[!UICONTROL Livello attività]** e del **[!UICONTROL Livello offerta]** di un&#39;attività **[!UICONTROL Automated Personalization]**.

>[!ENDSHADEBOX]

I report di riepilogo specializzati sono disponibili per gli utenti di **[!UICONTROL attività Automated Personalization]** in [!DNL Adobe Target]. Confrontano le prestazioni dell’algoritmo di personalizzazione con i contenuti distribuiti in modo casuale, a livello di attività e a livello di ogni offerta.

>[!NOTE]
>
>**[!UICONTROL Automated Personalization]** è disponibile nella soluzione [!DNL Target Premium]. Non è disponibile in [!DNL Target Standard] senza una [licenza Target Premium](/help/main/c-intro/intro.md#premium).

## Visualizzare i rapporti

I report sono disponibili dalla scheda **[!UICONTROL Report]** dell&#39;attività.

1. Accedi al menu **[!UICONTROL Attività]** e seleziona l&#39;attività **[!UICONTROL Automated Personalization]** desiderata dall&#39;elenco.

1. Accedi al menu **[!UICONTROL Rapporti]**.

1. (Facoltativo) Fai clic sull&#39;icona **[!UICONTROL Scarica]** ( ![Icona Scarica](/help/main/assets/icons/Download.svg) ) per scaricare la visualizzazione di riepilogo (ad esempio, il confronto tra traffico di controllo e di destinazione), suddivisa per tutte le metriche di successo disponibili.

La funzione **[!UICONTROL Personalizzazione automatizzata]** fornisce i seguenti rapporti:

| Rapporto | Dettagli |
|--- |--- |
| **[!UICONTROL Livello di attività]** | Consulta [Report livello attività](#section_6F72FC5C790B4492B3DCECBFFA971337). |
| **[!UICONTROL Livello di offerta]** | Consulta [Rapporto Livello di offerta](#section_CAA6409879E349C6906E2BE8156D87A1). |
| **[!UICONTROL Segmenti automatizzati]** | Consulta [Rapporti di Personalization Insights](#personalization-insights-reports). |
| **[!UICONTROL Attributi importanti]** | Consulta [Rapporti di Personalization Insights](#personalization-insights-reports). |

Le icone che aprono i rapporti sono evidenziate nella figura seguente:

![Barra degli strumenti Report di un&#39;attività di Automated Personalization con le icone di visualizzazione evidenziate](/help/main/c-reports/assets/summary-report-ap.png)

## Report Activity Level (Livello di attività) {#section_6F72FC5C790B4492B3DCECBFFA971337}

Il report **[!UICONTROL Livello attività]** confronta le prestazioni aggregate di un algoritmo **[!UICONTROL Automated Personalization]** con quelle del contenuto (controllo) distribuito in modo casuale.

Si applicano comunque le regole standard di interpretazione dei risultati per il test A/B, tra cui incremento, affidabilità, trend, durata e così via. Per ulteriori informazioni sull&#39;interpretazione dei risultati, vedere [Calcoli statistici nei test A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

## Report Offer Level (Livello di offerta) {#section_CAA6409879E349C6906E2BE8156D87A1}

Il rapporto **[!UICONTROL Livello offerta]** per l&#39;esperienza Foresta casuale confronta le prestazioni di ogni offerta applicata dall&#39;algoritmo con la stessa offerta distribuita in modo casuale (Controllo). Per questo motivo, in questa visualizzazione non confrontare le offerte tra loro.

Fai clic sull&#39;algoritmo dell&#39;esperienza (Foresta casuale o controllo) per visualizzare il rapporto **[!UICONTROL Livello offerta]**. Le icone seguenti indicano lo stato del modello di algoritmo:

| Icona | Significato |
|--- |--- |
| Orologio | Il modello dell’algoritmo è ancora in fase di creazione. |
| Segno di spunta | L’algoritmo di base è stato stabilito. |

Le offerte possono essere visualizzate all&#39;interno di [gruppi di reporting](/help/main/c-activities/t-automated-personalization/offer-reporting-groups-in-automated-personalization.md) e questi gruppi di reporting possono essere compressi ed espansi. Fare clic su **[!UICONTROL Controllo]** o **[!UICONTROL Destinato]** nella tabella per visualizzare le informazioni raggruppate per gruppo di reporting, anziché per offerta.

## Rapporti Approfondimenti personalizzazione {#personalization-insights-reports}

Le icone **[!UICONTROL Segmenti automatizzati]** e **[!UICONTROL Attributi importanti]** aprono i due report **[!UICONTROL Personalization Insights]**. Il rapporto **[!UICONTROL Segmenti automatizzati]** mostra la risposta dei segmenti automatizzati definiti dai modelli di personalizzazione [!DNL Target] alle offerte ed esperienze nell&#39;attività. Il report **[!UICONTROL Attributi importanti]** mostra gli attributi principali che hanno influenzato il modello e la loro importanza relativa. Per ulteriori informazioni, consulta il [rapporto Segmenti automatizzati](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) e il [rapporto Attributi importanti](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md).

## Differenze tra i dati a livello di attività e a livello di offerta

I dati dei due rapporti differiscono, perché ogni rapporto conta un elemento diverso.

### Report Activity Level (Livello di attività)

Le visite registrate nel report **[!UICONTROL Livello di attività]** sono il numero di visite all&#39;esperienza (o alle esperienze) di controllo rispetto al traffico &quot;mirato&quot;. Il traffico mirato include una combinazione di traffico di esplorazione e traffico personalizzato.

### Report Offer Level (Livello di offerta)

Le impression registrate nel rapporto **[!UICONTROL Livello offerta]** corrispondono al numero di impression di ogni offerta. In un&#39;attività con più posizioni, il numero totale di visite registrate nel report **[!UICONTROL Livello offerta]** in tutti i gruppi di reporting è quindi uguale al numero di visite registrate per il traffico di controllo o di destinazione nel report **[!UICONTROL Livello attività]**, moltiplicato per il numero totale di posizioni nell&#39;attività.

Le impression del contenuto predefinito che si verificano nelle posizioni in cui il contenuto predefinito era un’opzione disponibile vengono registrate nel gruppo di offerte &quot;Contenuto predefinito&quot;. Le impression delle offerte che non sono state assegnate a un gruppo di reporting sono registrate nel gruppo di offerte &quot;Non raggruppate&quot;.

>[!NOTE]
>
>Il numero di impression registrate nel report **[!UICONTROL Livello offerta]** potrebbe non essere un numero intero esatto multiplo del numero di visite registrate nel report **[!UICONTROL Livello attività]**. Ciò è dovuto a lievi discrepanze che si verificano nell’acquisizione del traffico di dati di segnalazione su Internet (il tasso di discrepanza tipico è inferiore al 5%). Inoltre, il numero di impression non è un multiplo esatto quando il numero di posizioni disponibili nell’attività è cambiato dopo l’attivazione dell’attività.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-reports-ap.md}}
