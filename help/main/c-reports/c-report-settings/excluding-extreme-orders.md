---
keywords: Target;rapporti;impostazioni rapporti;ordini estremi;valori estremi
description: Scopri come escludere i valori estremi dai rapporti in Adobe [!DNL Target] in modo che alcuni ordini insoliti non influiscano sui risultati dell'attività.
title: Come posso escludere i valori estremi nei rapporti?
feature: Reports
role: User
level: Intermediate
exl-id: fd2d0c18-62c0-41e0-800c-b2ae123f0e74
TQID: 'https://experienceleague.adobe.com/yQtG4u-sLVJ66PezWW9ZgmY8ZuK177m-hLdQq-zlmfI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '376'
ht-degree: 3%
---
# Escludere i valori estremi {#exclude-extreme-values}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come i valori degli ordini estremi vengono contrassegnati nei report [!DNL Adobe Target] e come escluderli dai dati del report.

>[!ENDSHADEBOX]

L&#39;esclusione dei valori estremi impedisce che alcuni ordini insoliti influiscano sui risultati di un&#39;attività nei report [!DNL Adobe Target]. Un esempio di ordine insolito è un allenatore che compra uniformi per un&#39;intera squadra, al contrario dei singoli acquirenti che acquistano uniformi individuali.

>[!NOTE]
>
>Il flag **[!UICONTROL Escludi valori estremi]** è disponibile solo per le attività con i tipi di metrica **[!UICONTROL Ricavi]** e **[!UICONTROL Coinvolgimento]**.

## Come vengono contrassegnati i valori estremi

[!DNL Target] contrassegna automaticamente i valori estremi in base alle regole seguenti. Puoi passare dalla visualizzazione all’esclusione dei valori contrassegnati nei rapporti, e viceversa.

* I valori estremi di un’attività vengono esclusi se l’attività è stata eseguita per un’ora o ha ricevuto 15 ordini, a seconda di quale dei due eventi si verifica per primo.
* Un valore è estremo quando è superiore o inferiore a 3 deviazioni standard rispetto al valore medio dell’ordine. Il calcolo utilizza l’ultimo mese di dati, fino al momento in cui viene effettuato.
* Il valore dell’ordine di un ordine contrassegnato viene sostituito con il valore medio dell’ordine dell’esperienza dell’ultimo mese, esclusi gli estremi. L&#39;ordine è inoltre contrassegnato come estremo nel rapporto **[!UICONTROL Dettagli ordine]** e nel file CSV scaricabile per i risultati giornalieri.

## Quando utilizzare il filtro

Il filtro è particolarmente utile con RPV. RPV combina tasso di conversione e valore medio dell’ordine, il che spesso espone la volatilità di entrambe le metriche. Se si utilizza il ricavo per visitatore e gli ordini non sembrano distribuiti normalmente, l&#39;applicazione del filtro degli ordini estremi può produrre risultati più normali.

## Escludere i valori estremi dai rapporti

Attiva l&#39;opzione **[!UICONTROL Escludi valori estremi]** nelle impostazioni del rapporto dell&#39;attività.

1. Apri un&#39;attività con il tipo di metrica **[!UICONTROL Ricavi]** o **[!UICONTROL Coinvolgimento]** e fai clic sulla scheda **[!UICONTROL Rapporti]**.
1. Fai clic sull&#39;icona **[!UICONTROL Impostazioni report]** ( ![Icona Impostazioni report](/help/main/assets/icons/Setting.svg) ) per aprire la finestra di dialogo **[!UICONTROL Impostazioni]**.

   ![Finestra di dialogo Impostazioni con l&#39;opzione Escludi valori estremi](/help/main/c-reports/c-report-settings/assets/exclude_extreme_values.png)

1. Imposta l&#39;opzione **[!UICONTROL Escludi valori estremi]** su Attiva o Disattiva, a seconda delle esigenze.
1. Fai clic su **[!UICONTROL Salva]**.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-excluding-extreme-orders.md}}
