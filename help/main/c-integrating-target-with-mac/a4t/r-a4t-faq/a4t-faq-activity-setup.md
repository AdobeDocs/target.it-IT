---
keywords: FAQ;domande frequenti;analytics for target;a4t;configurazione delle attività
description: Risposte alle domande sulla configurazione delle attività durante l'utilizzo di Analytics per [!DNL Target] (A4T). A4T abilita il reporting di Analytics per le attività [!DNL Target].
title: Impostazioni delle attività - Domande frequenti su A4T
feature: Analytics for Target (A4T)
role: User, Admin
level: Intermediate
exl-id: 8a8cdbb9-89f6-4e4a-a53e-8f33adab4d61
TQID: 'https://experienceleague.adobe.com/y4pSMxqYoXPMyrkG7ZW9XuJP-R2iVaH2OqhcXn02Vs8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 9%
---
# Impostazioni delle attività - Domande frequenti su A4T {#a4t-faq-activity-setup}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri le risposte alle domande frequenti sulla configurazione dell&#39;attività, l&#39;origine per la generazione di rapporti e le metriche dell&#39;obiettivo quando [!DNL Analytics] viene utilizzato come origine per la generazione di rapporti per [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Questa pagina risponde alle domande frequenti sulla configurazione dell&#39;attività e sull&#39;utilizzo di [!DNL Adobe Analytics] come origine per la generazione di rapporti per [!DNL Adobe Target] (A4T).

## Tipi di attività, nomi e obiettivi

+++ Tipi di attività che supportano Analytics come origine per la generazione di rapporti (A4T)

Per un elenco completo, consulta “Tipi di attività supportati” in [Adobe Analytics come origine per la generazione di rapporti per Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md#get-started-a4t).

+++

+++ Stesso nome attività per due attività da aree di lavoro separate

Non utilizzare lo stesso nome attività per due attività di [aree di lavoro](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) separate che utilizzano la generazione di rapporti A4T.

Anche se questo è supportato quando [!DNL Target] è l&#39;origine per la generazione di rapporti, l&#39;utilizzo dello stesso nome di attività per due attività non è supportato quando **[!UICONTROL Analytics for Target]** è l&#39;origine per la generazione di rapporti.

+++

+++ Impostazioni avanzate non accessibili per le metriche dell’obiettivo

Per le attività che utilizzano [!DNL Analytics] come origine per la generazione di rapporti (A4T), la metrica di obiettivo utilizza le impostazioni **[!UICONTROL Incrementa il conteggio e mantieni l&#39;utente nell&#39;attività]** e **[!UICONTROL Su ogni impression]**. Queste impostazioni sono *non* configurabili.

Per ulteriori informazioni, consulta &quot;Impostazioni avanzate non accessibili per le metriche obiettivo&quot; in [Definizioni delle metriche - Domande frequenti su A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md).

+++

## Origine per la generazione di rapporti e dati

+++ Non è possibile selezionare Analytics come origine per la generazione di rapporti quando viene creata un’attività

Le opzioni **[!UICONTROL Impostazioni report]** possono essere modificate in **[!UICONTROL Amministrazione]**.

1. In [!DNL Target], fare clic su **[!UICONTROL Amministrazione]**.

1. Nell’elenco a discesa **[!UICONTROL Soluzione Experience Cloud utilizzata per i rapporti]**, fai clic su **[!UICONTROL Seleziona per attività]**.

   ![immagine di selezione per attività](assets/select-per-activity.png)

L&#39;elenco a discesa **[!UICONTROL Source]** per la generazione di rapporti è quindi abilitato nella schermata **[!UICONTROL Obiettivi e impostazioni]** per la creazione e la modifica delle attività.

Per utilizzare sempre [!DNL Analytics] come origine per la generazione di rapporti, selezionare **[!UICONTROL Adobe Analytics]** dall&#39;elenco a discesa in **[!UICONTROL Amministrazione]**.

+++

+++ Nessun dato in arrivo per un&#39;attività appena creata

Quando viene creata un&#39;attività, [!DNL Target] invia un file di classificazione a [!DNL Analytics]. Anche se [!DNL Analytics] sta acquisendo ed elaborando i dati, nei rapporti non viene visualizzato questo messaggio fino a quando il file di classificazione non viene aggiornato. Questo processo può richiedere da 24 a 72 ore. Se i dati non vengono ancora visualizzati dopo 72 ore, [contatta l&#39;Assistenza clienti](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

Quando è nota la data di avvio di un’attività, l’attività può essere creata con qualche giorno di anticipo e le classificazioni vengono inviate al momento del salvataggio dell’attività. e in questo modo al momento dell’avvio i dati potranno essere visualizzati nei rapporti. L&#39;elaborazione dei dati in [!DNL Analytics] richiede dai 45 ai 90 minuti.

+++

## Targeting automatico e allocazione automatica

+++ Visitatori che passano da un’esperienza con targeting a un’esperienza di controllo in un’attività di Targeting automatico che utilizza A4T

Di seguito è riportato un valore true se l’ID visitatore non cambia per un visitatore tra una visita e l’altra.

Se la percentuale di allocazione del traffico viene regolata a metà attività, è possibile che un visitatore si sposti tra esperienze con targeting e esperienze di controllo.

Se le percentuali non vengono modificate nel corso dell’attività intermedia, un visitatore che inizialmente vede il controllo viene sempre inviato al controllo. Un visitatore che viene inviato a esperienze mirate viene sempre inviato a tali esperienze.

* Dopo essere stato nel &quot;bucket&quot; di traffico mirato, il visitatore può essere inviato a un’esperienza diversa da visita a visita se i modelli di apprendimento automatico determinano che un’esperienza diversa è rilevante per la nuova visita.
* Dopo essere stato assegnato al &quot;bucket&quot; di controllo del traffico, un visitatore vede sempre la stessa esperienza, perché l’assegnazione dell’esperienza è basata su un hash pseudo-casuale deterministico del visitorId.

+++

+++ Metrica di analisi binomiale con un segmento come obiettivo di ottimizzazione in un’attività di allocazione automatica

Impossibile utilizzare una metrica [!DNL Analytics] con un segmento applicato come obiettivo di ottimizzazione in un&#39;attività **[!UICONTROL Allocazione automatica]**. Come soluzione alternativa, definisci un evento personalizzato che raggiunga lo stesso obiettivo e utilizzalo come metrica di obiettivo di ottimizzazione.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-activity-setup.md}}
