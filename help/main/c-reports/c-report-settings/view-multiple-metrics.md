---
keywords: Target;report;impostazioni report;metriche multiple;metriche;metriche visualizzate;metriche nascoste;Target;reports;report settings;multiple metrics;metrics;viewed metrics;hidden metrics
description: Scopri come selezionare più metriche da visualizzare in un rapporto utilizzando Adobe Target.
title: Come si visualizzano più metriche in un rapporto?
feature: Reports
role: User
level: Beginner
exl-id: 8d8aedd8-4583-4131-8ae0-df14e071940a
TQID: 'https://experienceleague.adobe.com/mXLlrS1wwfISfxWxq2c-sMDJP1vqxQjbqM-DsLJK9bY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '488'
ht-degree: 17%
---
# Visualizzare più metriche in un rapporto {#view-multiple-metrics}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come selezionare più metriche da visualizzare in un report e come visualizzarle nelle visualizzazioni tabella e grafico.

>[!ENDSHADEBOX]

È possibile selezionare più metriche da visualizzare in un report [!DNL Adobe Target]. Le metriche selezionate vengono visualizzate sia nella **[!UICONTROL Vista tabella]** che nella **[!UICONTROL Vista grafico]** del report.

## Considerazioni

Tieni presente le informazioni seguenti quando lavori con più metriche nei rapporti:

* La possibilità di visualizzare più metriche è disponibile solo per le attività [Test A/B](/help/main/c-activities/t-test-ab/test-ab.md), [Allocazione automatica](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), [Targeting automatico](/help/main/c-activities/auto-target/auto-target-to-optimize.md) e [Targeting esperienza](/help/main/c-activities/t-experience-target/experience-target.md) (XT).
* Impossibile aggiungere più di 20 metriche a un report per un&#39;attività che utilizza [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). Per le attività che *non* utilizzano A4T, puoi aggiungere ai rapporti tante metriche quante ne hai nell&#39;attività.
* Se hai selezionato più metriche, non puoi utilizzare l&#39;[opzione di download](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) per scaricare i rapporti in formato CSV. Selezionare una singola metrica per abilitare l&#39;opzione **[!UICONTROL Scarica]**.
* Non è possibile visualizzare più metriche per le attività create prima della versione di [!DNL Target] di luglio 2015 (30 luglio 2015).

## Select le metriche {#select-multiple-metrics}

Le metriche da visualizzare sono selezionate dall&#39;elenco a discesa **[!UICONTROL Metrica rapporto]** del rapporto.

1. Per visualizzare un rapporto, fai clic su **[!UICONTROL Attività]**, scegli l’attività desiderata dall’elenco, quindi fai clic sulla scheda **[!UICONTROL Rapporti]**.
1. Fai clic sull&#39;elenco a discesa **[!UICONTROL Metrica rapporto]** per visualizzare gli elenchi **[!UICONTROL Metriche visualizzate]** e **[!UICONTROL Metriche nascoste]**.

   Puoi utilizzare la casella **[!UICONTROL Cerca]** per trovare rapidamente le metriche disponibili da aggiungere all&#39;elenco **[!UICONTROL Metriche visualizzate]**. Puoi selezionare più metriche sia nella **[!UICONTROL Vista tabella]** che nella **[!UICONTROL Vista grafico]** del rapporto.

   ![Elenco a discesa Metrica rapporto con gli elenchi Metriche visualizzate e Metriche nascoste](/help/main/c-reports/c-report-settings/assets/multiple_metrics.png)

1. Sposta le metriche desiderate dall&#39;elenco **[!UICONTROL Metriche nascoste]** alle **[!UICONTROL Metriche visualizzate]**.

1. (Facoltativo) Trascina le metriche nell&#39;elenco **[!UICONTROL Metriche visualizzate]** nell&#39;ordine desiderato. L&#39;ordine selezionato si riflette nella **[!UICONTROL Vista tabella]** e nella **[!UICONTROL Vista grafico]**. Per rimuovere una metrica dall&#39;elenco **[!UICONTROL Metriche visualizzate]**, posiziona il puntatore del mouse sulla metrica, quindi fai clic sull&#39;icona **X**.

1. Al termine, fai clic su **[!UICONTROL Salva]**.

## Visualizzare le metriche {#view-the-metrics}

Dopo aver salvato la selezione, il rapporto visualizza le metriche selezionate. Il modo in cui si lavora con loro dipende dalla vista.

### Vista tabella

Quando visualizzi il report nella **[!UICONTROL Vista tabella]**, passa il puntatore del mouse sull&#39;intestazione di colonna di una metrica per visualizzare una freccia blu. Fai clic sulla freccia per espandere la tabella e visualizzare l&#39;**[!UICONTROL Incremento]** e l&#39;**[!UICONTROL Affidabilità]** di quella metrica. Puoi espandere solo una metrica (colonna) alla volta.

### Vista grafico

Quando visualizzi il rapporto nella **[!UICONTROL Vista grafico]**, puoi selezionare le singole metriche da visualizzare dall&#39;elenco a discesa.

![Visualizzazione grafico con elenco a discesa delle metriche](/help/main/c-reports/c-report-settings/assets/multiple_metrics_graph.png)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-view-multiple-metrics.md}}
