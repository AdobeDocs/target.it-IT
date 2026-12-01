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
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '285'
ht-degree: 35%
---
# [!UICONTROL Rapporto Contributo Posizione] (MVT)

Il rapporto [!UICONTROL Contributo posizione] mostra le prestazioni di ogni elemento e di ogni offerta.

La parte superiore del rapporto mostra la metrica, le date di inizio e di fine e il pubblico utilizzato nel rapporto. Puoi modificare ciascuno di questi fattori.

>[!NOTE]
>
>Tieni presente le seguenti informazioni mentre lavori con il rapporto [!UICONTROL Contributo posizione]:
>
>* I selettori di pubblico e metriche sono disponibili solo se [!DNL Analytics] è utilizzato come origine per la generazione di rapporti (A4T).
>
>* I dati per il report [!UICONTROL Contributo posizione] vengono recuperati dal backend [!DNL Target] anche se l&#39;attività è configurata per utilizzare [!UICONTROL Analytics come origine per la generazione di rapporti] (A4T).
>
>* I dati per il report [!UICONTROL Contributo posizione] vengono recuperati per l&#39;ambiente &quot;Produzione&quot; anche se a livello di account [!DNL Target] è definito un ambiente predefinito diverso.

Il report [!UICONTROL Contributo posizione] include due tabelle.

La prima tabella mostra l’influenza relativa di ogni elemento. Questa tabella mostra quali degli elementi in cui sono state aggiunte le offerte generano il maggior numero di conversioni.

La seconda tabella fornisce un rapporto a livello di offerta. Mostra tasso di conversione, incremento e affidabilità per ogni offerta in ogni elemento. Questa tabella consente di determinare quali offerte sono più efficaci. La seconda colonna mostra i valori per la metrica selezionata (tasso di conversione, ricavo per visita, valore medio dell’ordine, ordini o metriche di coinvolgimento) dell’offerta e di una standardizzazione.

## Video di formazione: Creare un test MVT

Questo video illustra come creare un test multivariato utilizzando il flusso di lavoro guidato in tre passaggi di [!DNL Target]. Il rapporto Contributo posizione è descritto a partire dal minuto 8:45.

>[!VIDEO](https://video.tv.adobe.com/v/36329?captions=ita)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-location-contribution-report.md}}
