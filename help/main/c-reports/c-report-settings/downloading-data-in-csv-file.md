---
keywords: rapporti;scaricare rapporti;CSV;metriche di successo;dettagli ordine
description: Scopri come scaricare i dati dalle attività di Adobe [!DNL Target] in formato CVS per l’importazione rapida in Excel, Access o altri programmi di analisi dei dati.
title: Come posso scaricare i dati del rapporto in un file CSV?
feature: Reports
role: User
level: Intermediate
exl-id: b4387184-8730-4367-8bc3-52d8fbe2583e
TQID: 'https://experienceleague.adobe.com/-1FEosKnw-h8hRoK-VTO9VZsi5vIghnMnZp-fUUXo2U'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 16%
---
# Scaricare dati in un file CSV {#download-csv}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come scaricare i dati del rapporto in formato CSV, cosa contiene ogni rapporto esportato e quali limitazioni si applicano.

>[!ENDSHADEBOX]

Il download dei dati del report in formato .csv consente di importarli rapidamente in [!DNL Excel], [!DNL Access] o altri programmi di analisi dei dati.

## Best practice

* Passa il parametro `orderTotal` per registrare un ordine.
* I valori trasmessi attraverso il parametro mbox `ProductPurchasedId` sono elencati nel report **[!UICONTROL Dettagli ordine]**.
* Includi un `orderID` e un `orderTotal`, in modo che gli ordini duplicati vengano ignorati automaticamente.

## Avvertenze {#section_49B9590904A645B18E694B4EFFFC1DEF}

Le seguenti avvertenze si applicano all&#39;opzione **[!UICONTROL Scarica]**:

| Avvertenza | Dettagli |
|--- |--- |
| Rapporti disponibili per il download | È possibile scaricare entrambi i rapporti per **[!UICONTROL attività Test A/B]**, **[!UICONTROL Automated Personalization]**, **[!UICONTROL Targeting esperienza]** e **[!UICONTROL attività multivariate]**. Impossibile scaricare il report **[!UICONTROL Metriche di successo]** per le attività **[!UICONTROL Consigli]**. |
| Esperienze senza dati | Le esperienze a cui non sono associati dati non vengono registrate nel rapporto scaricato. |
| Tipi di pubblico | I tipi di pubblico applicati nell&#39;interfaccia utente di reporting di [!DNL Target] non vengono trasferiti al report scaricato. |
| Metriche multiple | I rapporti generati per il download come file .csv non sono coerenti se l’attività utilizza più di una metrica. Il rapporto scaricabile viene generato solo in base alle impostazioni del rapporto e considera lo stesso valore per tutte le altre metriche utilizzate. L&#39;origine di riferimento è sempre il report visualizzato nell&#39;interfaccia utente [!DNL Target]. |

## Scaricare un rapporto

Sono disponibili due rapporti per il download. Select corrisponde all’analisi che desideri eseguire.

1. Fai clic su **[!UICONTROL Attività]**, quindi sull’attività desiderata tra quelle elencate. Per filtrare un lungo elenco di attività, vedere [Visualizzare un report](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).
1. Fai clic sulla scheda **[!UICONTROL Rapporti]**.
1. Fai clic sull&#39;icona **[!UICONTROL Scarica]** ( ![Icona Scarica](/help/main/assets/icons/Download.svg) ), quindi seleziona il tipo di report da scaricare per l&#39;analisi in [!DNL Excel] e altri strumenti:

   * [**[!UICONTROL Esportare un rapporto in formato CSV]**](#section_38BD9743EB254453B5F4A0A6F2720CD3)
   * [**[!UICONTROL Esportare i dettagli ordine in CSV]**](#section_96B3F578F91F4CA3AFE38BACA2A0F11E)

   ![Menu Download](assets/download.png)

## [!UICONTROL Esportare un rapporto in formato CSV] {#section_38BD9743EB254453B5F4A0A6F2720CD3}

Il report **[!UICONTROL Metriche di successo]** fornisce informazioni sulle metriche di successo e le metriche seguenti non disponibili nell&#39;interfaccia utente di [!DNL Target]:

* Tempo medio di conversione in ore: indica il tempo necessario al visitatore medio per raggiungere il punto di conversione.
* Somma dei ricavi, al quadrato, per i calcoli di affidabilità statistica offline.

I dati vengono salvati fino alla fine dell’attività.

>[!NOTE]
>
>Il rapporto CSV include solo dati non elaborati. Non include metriche calcolate come ricavi per visitatore, incremento o l’affidabilità utilizzata per i test A/B. Per calcolare queste metriche, scarica il file Excel del [!DNL Target] [calcolatore di affidabilità completo](/help/main/assets/complete_confidence_calculator.xlsx) e immetti i valori dell&#39;attività, oppure controlla [i calcoli statistici nei test A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

## [!UICONTROL Esportare i dettagli ordine in CSV] {#section_96B3F578F91F4CA3AFE38BACA2A0F11E}

Il report **[!UICONTROL Dettagli ordine]** fornisce informazioni sugli ordini. Funziona solo se hai degli ordini. Nella tabella seguente vengono descritte le informazioni in essa contenute:

| Informazioni | Dettagli |
|--- |--- |
| Data e ora dell’ordine | La data e l’ora in cui è stato effettuato l’ordine. |
| Importo ordine | Disponibile se è stata inserita una mbox Inserisci ordine. |
| Flag ordine | Indica ordini duplicati o estremi. Per le regole che determinano quando un ordine viene contrassegnato come estremo, vedere [Escludere i valori estremi](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values). |
| ID prodotto | La lunghezza totale degli ID prodotto, concatenati con virgole, non deve superare i 255 caratteri. In caso contrario, gli ID non vengono visualizzati correttamente nel rapporto. Ad esempio, se l’ordine contiene prodotti con ID &quot;aa, bb&quot;, la lunghezza totale è &quot;aa,bb&quot; = 5. |
| Esperienza | Nel report **[!UICONTROL Dettagli ordine]** per le attività **[!UICONTROL Test A/B]**, **[!UICONTROL Targeting esperienza]** (XT) e **[!UICONTROL Test multivariato]** (MVT), la colonna **[!UICONTROL Esperienza]** contiene l&#39;esperienza `localId`. Si tratta del valore restituito da `$campaign.recipe.id` nei token dell’offerta.Le attività di <br>**[!UICONTROL Automated Personalization &#x200B;]**(AP) non hanno una colonna&#x200B;**[!UICONTROL &#x200B; Experience &#x200B;]**. La colonna&#x200B;**[!UICONTROL &#x200B; Nome algoritmo &#x200B;]**&#x200B;è stata sostituita con la terminologia &quot;Controllo&quot; rispetto a &quot;Destinato&quot;, come mostrato altrove in [!DNL Target].<br>**[!UICONTROL Le attività Consigli]** non sono state interessate. |

>[!NOTE]
>
>* I dati del rapporto di ordine includono quattro settimane di dati per l’ambiente predefinito (gruppo host) e due settimane per tutti gli ambienti non predefiniti.
>* Le metriche dei ricavi impostate su **[!UICONTROL Incrementa il conteggio e mantieni l&#39;utente nei dettagli dell&#39;ordine del registro attività]** solo per il primo ordine effettuato dallo stesso visitatore. Tutti gli ordini successivi aumentano il conteggio delle conversioni, ma non aggiungono ricavi a RPV, AOV o Vendite e non sono inclusi nel report **[!UICONTROL Dettagli ordine]**.


{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-downloading-data-in-csv-file.md}}
