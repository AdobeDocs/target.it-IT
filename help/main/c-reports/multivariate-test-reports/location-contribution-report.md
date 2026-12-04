---
keywords: MVT;test multivariato;rapporto contributo posizione
description: Scopri come utilizzare il rapporto Contributo posizione per le attività di Adobe [!DNL Target] [!UICONTROL Targeting esperienza] che mostrano le prestazioni di ogni elemento e di ogni offerta.
title: Come si utilizza il report [!UICONTROL Contributo posizione] per [!UICONTROL attività Test multivariato]?
feature: Reports
role: User
level: Intermediate
exl-id: 2fb7d2b3-d981-44fd-9bb2-021903605a09
TQID: 'https://experienceleague.adobe.com/oS9GtjO8wG2bcAWQWj3IWtwAgtfGHnHMYwPd-8u0zjc'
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
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 10%
---
# [!UICONTROL Rapporto Contributo Posizione] (MVT) {#location-contribution-report}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come leggere il report **[!UICONTROL Contributo posizione]** di un test multivariato, inclusa la tabella degli elementi e la tabella delle offerte.

>[!ENDSHADEBOX]

Il report **[!UICONTROL Contributo posizione]** mostra le prestazioni di ogni elemento e di ogni offerta di un&#39;attività Test multivariato (MVT). La parte superiore del rapporto mostra la metrica, le date di inizio e di fine e il pubblico utilizzato nel rapporto. Puoi modificare ciascuno di questi fattori.

Per visualizzare il report, fai clic sull&#39;icona **[!UICONTROL Contributo posizione]** ( ![Icona Contributo posizione](/help/main/assets/icons/LocationContribution.svg) ) nella scheda **[!UICONTROL Rapporti]** dell&#39;attività. Per altre visualizzazioni e report, vedere [Visualizzazione di un report](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).

## Considerazioni

Tieni presente le seguenti informazioni mentre lavori con il rapporto **[!UICONTROL Contributo posizione]**:

* I selettori di pubblico e metriche sono disponibili solo se [!DNL Analytics] è utilizzato come origine per la generazione di rapporti (A4T).
* I dati per il report vengono recuperati dal backend [!DNL Target], anche se l&#39;attività è configurata per utilizzare **[!UICONTROL Analytics come origine per la generazione di rapporti]** (A4T).
* I dati per il report vengono recuperati per l&#39;ambiente &quot;Produzione&quot;, anche se a livello di account [!DNL Target] è definito un ambiente predefinito diverso.

## Tabelle dei rapporti

Il report **[!UICONTROL Contributo posizione]** include due tabelle.

### Tabella degli elementi

La prima tabella mostra l’influenza relativa di ogni elemento. Mostra quali degli elementi in cui hai aggiunto le offerte generano il maggior numero di conversioni.

![Rapporto Contributo posizione con il grafico di influenza e la tabella degli elementi](/help/main/c-reports/assets/locationcontributiontop.png)

### Tabella delle offerte

La seconda tabella fornisce un rapporto a livello di offerta. Mostra il tasso di conversione, l’incremento e l’affidabilità di ogni offerta in ogni elemento. Questa tabella consente di determinare quali offerte sono più efficaci. La seconda colonna mostra i valori della metrica selezionata (tasso di conversione, RPV, AOV, ordini o metriche di coinvolgimento) per l’offerta e una standardizzazione.

![Rapporto Contributo posizione con tabella delle offerte](/help/main/c-reports/assets/locationcontributionbottom.png)

## Video di formazione: Creare un test MVT

Questo video illustra come creare un test multivariato utilizzando il flusso di lavoro guidato in tre passaggi di [!DNL Target]. Il report **[!UICONTROL Contributo posizione]** è descritto a partire dalle 8:45.

>[!VIDEO](https://video.tv.adobe.com/v/36329?captions=ita)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-location-contribution-report.md}}
