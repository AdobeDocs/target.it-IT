---
keywords: a4T;A4T;Analytics come fonte di origine per i rapporti per Target
description: Scopri come configurare un'attività in Adobe [!DNL Target] che utilizza Adobe Analytics come origine per la generazione di rapporti (A4T).
title: Creare un’attività che utilizza Analytics come sorgente per la generazione di rapporti
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 6a09764a-8bf1-4f69-b871-fb23136f933e
TQID: 'https://experienceleague.adobe.com/7fdf22c0HzpPYQbKgGjHEy23oJQsjQTJpfqy93mG1kI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 11%
---
# Creare un’attività che utilizza Analytics come sorgente per la generazione di rapporti {#create-a4t-activity}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come creare un&#39;attività in [!DNL Adobe Target] che utilizza [!DNL Adobe Analytics] come origine per la generazione di rapporti (A4T).

>[!ENDSHADEBOX]

Un&#39;attività in [!DNL Adobe Target] può utilizzare [!DNL Adobe Analytics] come origine per la generazione di rapporti (A4T). La creazione di tale attività è simile alla configurazione di una normale attività [!DNL Target], con alcune importanti differenze. Ad esempio, non è possibile selezionare un segmento per il reporting durante la creazione dell&#39;attività, perché tutti i segmenti disponibili in [!DNL Analytics] possono essere applicati durante la visualizzazione di un report.

## Prima di iniziare {#before-you-begin}

Prima di impostare un&#39;attività che utilizza [!DNL Analytics] come origine per la generazione di rapporti, stabilisci l&#39;obiettivo dell&#39;attività, ad esempio il miglioramento dei ricavi per visitatore (RPV) o l&#39;aumento dei clic sul carrello. Scegli una metrica di successo finale per l’attività. È possibile selezionare più metriche in qualsiasi momento in [!DNL Analytics], ma è comunque necessario specificare una particolare metrica che il test dovrebbe influenzare.

## Considerazioni {#a4t-activity-considerations}

I punti seguenti descrivono le differenze tra un’attività A4T e un’attività regolare.

### Nomi di attività

* Un nome di attività non può includere il carattere &quot;%&quot; se [!DNL Analytics] viene utilizzato come origine per la generazione di rapporti.
* Lo stesso nome di attività non deve essere utilizzato per due attività di [aree di lavoro](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) separate che utilizzano reporting A4T.

### Obiettivo dell’attività {#activity-goal}

Ogni attività richiede una metrica di successo come obiettivo. L’obiettivo è l’attività di conversione che segnala un’attività di successo. Come best practice, non eseguire mai un test senza un obiettivo di miglioramento in un modo specifico. L’impostazione di un obiettivo non impedisce l’utilizzo di un’altra metrica durante la valutazione dei risultati del test. L’obiettivo è, tuttavia, un promemoria dell’unica cosa da migliorare con l’attività.

È possibile inviare una metrica personalizzata basata su [!DNL Target] a [!DNL Analytics] anziché basarsi solo sui dati di [!DNL Analytics]. Ad esempio, è possibile monitorare il clic su una pagina, che in genere [!DNL Analytics] non tiene traccia. Questa metrica personalizzata viene inviata automaticamente a [!DNL Analytics] dal server [!DNL Target] e viene visualizzata come metrica &quot;[!DNL Target] Conversion&quot; nel selettore delle metriche in [!DNL Analytics]. La metrica di conversione [!DNL Target] è vuota quando si utilizzano [!DNL Analytics] metriche.

### Visitatori dopo l’obiettivo

Il visitatore rimane nell’attività dopo aver raggiunto l’obiettivo. Il visitatore continua a visualizzare il contenuto dell’attività, ma non viene conteggiato come nuova voce dell’attività.

### Tipi di pubblico per i rapporti

Quando un&#39;attività viene impostata dopo che [!DNL Analytics] è stato impostato come origine per la generazione di rapporti, non è possibile impostare tipi di pubblico per la generazione dei rapporti. [!DNL Analytics] segmenti sono disponibili nel rapporto Attività [!DNL Target].

## Creare l’attività {#create-activity}

I passaggi seguenti creano un&#39;attività il cui reporting è basato sui dati [!DNL Analytics]. Per le regole di denominazione A4T, vedi [Considerazioni](#a4t-activity-considerations).

1. Fai clic su **[!UICONTROL Crea attività]**.

1. Seleziona il tipo di attività e inizia a impostarla.

   Per creare un&#39;attività **[!UICONTROL Allocazione automatica]** o **[!UICONTROL Targeting automatico]**, vedere [Supporto A4T per attività di allocazione automatica e targeting automatico](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md).

1. Nel passaggio **[!UICONTROL Impostazioni]** del flusso di creazione attività, scegli **[!UICONTROL Adobe Analytics]** e specifica la società.
   ![](assets/campaign_creation_1.png)

1. Seleziona una suite di rapporti.

   È possibile scegliere qualsiasi suite di rapporti disponibile in [!DNL Analytics]. La suite di rapporti definisce dove sono disponibili i dati raccolti. Le suite di rapporti virtuali non sono incluse nell&#39;elenco suite di rapporti.

   +++ Risolvere i problemi relativi alla selezione della suite di rapporti

   **Nessuna suite di rapporti disponibile, anche se l&#39;account è configurato correttamente.** Controlla la società [!DNL Analytics]. Se l&#39;account [!DNL Adobe Experience Cloud] è associato a più società [!DNL Analytics], disconnettersi da [!DNL Target] e accedere a [!DNL Analytics] nella società corretta. Quindi torna a [!DNL Target] e le suite di rapporti vengono caricate.

   **La suite di rapporti prevista non è elencata.** È possibile selezionare solo le suite di rapporti predisposte per la connessione a [!DNL Target]. Disconnettersi e accedere nuovamente a [!DNL Adobe Experience Cloud], quindi riprovare. Se una o più suite di rapporti non sono ancora presenti nell&#39;elenco, [contatta l&#39;Assistenza clienti](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

   +++

1. Specifica il server di tracciamento. Vedi [Utilizzare un server di tracciamento di Analytics](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server).

1. Definisci l’esperienza.

1. Specifica l’obiettivo dell’attività. È possibile scegliere qualsiasi metrica [!DNL Analytics] disponibile nel selettore di metrica [!DNL Analytics]. Per ulteriori informazioni, vedere [Obiettivo attività](#activity-goal).

1. Fai clic su **[!UICONTROL Salva]**.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-campaign-creation.md}}
