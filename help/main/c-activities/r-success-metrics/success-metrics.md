---
keywords: Targeting;successo;metrica conversione;metrica punteggio pagina;metrica visualizzazioni pagina;metrica ricavi;metrica tempo sul sito;valore stimato;impostazioni avanzate;metriche successo;impostazioni avanzate;dipendenza;dipendente;Incrementa il conteggio e mantieni l'utente nell'attività;Incrementa il conteggio, rilascia l'utente e consenti il reinserimento;incrementa il conteggio, rilascia l'utente e impedisci reinserimento
description: Scopri le metriche di successo che ti aiutano a determinare il successo di un’attività. Le metriche di successo includono Conversione, Entrate, Visualizzazioni pagina, Punteggio personalizzato e Tempo sul sito.
title: Cosa Sono Le Metriche Di Successo?
feature: Success Metrics
role: User
level: Beginner, Intermediate
exl-id: 38d5314d-4950-4106-a058-0d221faf5a24
TQID: 'https://experienceleague.adobe.com/utsuikYtBrKHv0bbdIu1KmlFyjXMgoC-2yaOP3-QJr8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1507'
ht-degree: 16%
---
# [!UICONTROL Metriche di successo] {#success-metrics}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri le metriche di successo disponibili in [!DNL Adobe Target] (Conversione, Entrate e Coinvolgimento), come creare metriche personalizzate e come le impostazioni avanzate cambiano il modo in cui una metrica viene conteggiata.

>[!ENDSHADEBOX]

Le metriche di successo in [!DNL Adobe Target] sono indicatori chiave che consentono di misurare le prestazioni delle attività. Queste metriche acquisiscono risultati di business importanti, come conversioni, ricavi per visitatore e coinvolgimento dei clienti, consentendoti di valutare l’impatto di esperienze o offerte specifiche.

Ad esempio, puoi tenere traccia se una nuova promozione aumenta i ricavi per visitatore o porta a più articoli aggiunti ai carrelli. Le metriche di successo consentono inoltre di identificare i problemi nei flussi di utenti, come la registrazione, il pagamento o i processi di acquisto, fornendo nel contempo informazioni sul comportamento complessivo dei visitatori.

* [Metriche di successo disponibili](#overview): conversione, ricavi e coinvolgimento
* [Metriche di successo personalizzate](#custom-metrics)
* [Impostazioni avanzate](#section_7CE95A2FA8F5438E936C365A6D43BC5B): dipendenze, cosa accade dopo un obiettivo e come viene incrementato il conteggio

## Metriche di successo disponibili {#overview}

In [!DNL Target], le metriche di successo sono preconfigurate con le impostazioni consigliate per garantire un reporting accurato e un tracciamento efficace.

Per impostazione predefinita, gli eventi di conversione utilizzano l&#39;impostazione **[!UICONTROL Incrementa il conteggio e mantieni l&#39;utente nell&#39;attività].** Questa impostazione significa che ogni visitatore viene conteggiato come conversione una sola volta. Non vengono conteggiate conversioni ripetute. Questi visitatori continuano a visualizzare il contenuto dell’attività per tutta la sessione.

Per le metriche dei ricavi che utilizzano la stessa impostazione, solo il primo ordine di un visitatore registra i dettagli dell’ordine. Anche se gli ordini successivi aumentano il conteggio delle conversioni, non contribuiscono a metriche basate sui ricavi come **[!UICONTROL Ricavo per visitatore (RPV)]**, **[!UICONTROL Valore medio dell&#39;ordine (AOV)]** o [!DNL Total Sales]. Anche questi ordini aggiuntivi sono esclusi dal report **[!UICONTROL Dettagli ordine]**.

>[!NOTE]
>
>Per le attività che utilizzano [Analytics come origine per la generazione di rapporti](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), la metrica di obiettivo utilizza sempre le impostazioni &quot;**[!UICONTROL Incrementa il conteggio e mantieni l&#39;utente nell&#39;attività]**&quot; e &quot;**[!UICONTROL Su ogni impression]**&quot;. Queste impostazioni sono *non* configurabili.

Le metriche di successo seguenti possono essere configurate nella sezione **[!UICONTROL Impostazioni reporting]** della pagina **[!UICONTROL Impostazioni attività]**, nel passaggio **[!UICONTROL Obiettivi e impostazioni]**.

| Metrica di successo | Approccio di misurazione | Definizione |
|--- |--- |--- |
| **[!UICONTROL Conversione]** | Basato su conversione | La conversione si verifica quando un visitatore esegue sul tuo sito un’azione da te definita, ad esempio <ul><li>Visualizzazione di una pagina</li><li>Visualizzazione di una mbox</li><li>Clic su un elemento</li></ul>Una conversione può essere conteggiata una volta per visitatore o ogni volta che un visitatore completa una conversione. |
| **[!UICONTROL Ricavi]** | Basato su conversione | Ricavi generati dalla visita. Puoi scegliere una sola metrica di ricavo, in base a una mbox visualizzata. La visualizzazione dei ricavi (Ricavo per visitatore, Ricavo per visitatore, Vendite totali o Ordini) è selezionata nella sezione **[!UICONTROL Rapporti]** anziché durante la configurazione dell&#39;attività. Vedi [Passare da una visualizzazione all&#39;altra per la generazione di rapporti sui ricavi](#revenue-views). |
| **[!UICONTROL Coinvolgimento]** | Basato su coinvolgimento | Coinvolgimento generato dalla visita. Puoi scegliere una delle metriche di coinvolgimento seguenti:<ul><li>**[!UICONTROL Visualizzazioni pagina]**: ogni visita univoca viene conteggiata come conversione.</li><li>**[!UICONTROL Punteggio personalizzato]**: Punteggio aggregato basato sul valore assegnato alle pagine visitate sul sito, dal momento in cui il visitatore vede per la prima volta la prima richiesta [!DNL Target] di visualizzazione dell&#39;attività. Vedi [Punteggio di acquisizione](/help/main/c-activities/r-success-metrics/capture-score.md).</li><li>**[!DNL Time on Site]**: tempo trascorso nella visita (in secondi) dal momento in cui il visitatore vede la prima richiesta di visualizzazione [!DNL Target] dell&#39;attività al caricamento della pagina finale con una richiesta nella sessione.</li></ul> |

Per le metriche basate sul coinvolgimento (a differenza delle metriche basate sulla conversione e sui ricavi), i visitatori devono riqualificarsi per l’attività in ogni visita per incrementare il conteggio per quella sessione. La metrica associata inizia ad aumentare dopo la riqualificazione e termina alla fine di ogni sessione del visitatore. Una visita termina dopo 30 minuti di inattività. Pertanto, non vengono visualizzati immediatamente i risultati durante il test; tuttavia, tutti i risultati di quella sessione sono disponibili entro pochi minuti dalla fine della sessione.

## Metriche di successo personalizzate {#custom-metrics}

Inoltre puoi creare metriche di successo personalizzate. Dopo aver selezionato la metrica di successo, seleziona l’azione eseguita da un visitatore per raggiungere l’obiettivo. Ad esempio, scegli una metrica di **[!UICONTROL conversione]**, impostala per essere conteggiata una volta per visitatore e imposta se il risultato viene raggiunto quando un visitatore visualizza una determinata pagina (o set di pagine), visualizza una richiesta [!DNL Target] specifica o fa clic su un collegamento specifico. Per i passaggi, consulta [Impostare le metriche](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-set-metrics.md).

Se attivato, il campo **[!UICONTROL Valore stimato di una conversione]** fornisce un valore per l&#39;obiettivo, ma non per altre metriche:

* Il valore consente a [!DNL Target] di calcolare un incremento stimato dei ricavi.
* Il campo è facoltativo; tuttavia, i ricavi incrementali per qualsiasi metrica non relativa ai ricavi non possono essere calcolati senza di esso.
* Il campo non è disponibile per le metriche **[!UICONTROL Punteggio di pagina]**.
* Per tutte le metriche relative ai ricavi (**[!UICONTROL Ricavi per visitatore]**, **[!UICONTROL Valore medio ordine]**, **[!UICONTROL Vendite totali]** e **[!UICONTROL Ordini]**), la stima utilizza **[!UICONTROL Ricavi per visitatore]**. Il tipo di dati è valuta.

Consulta [Stima dell’incremento dei ricavi](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md) per maggiori informazioni.

Le metriche di successo scelte per l’attività sono disponibili nelle impostazioni del rapporto quando si visualizza un rapporto per l’attività. Alcune metriche, come **[!UICONTROL Punteggio personalizzato]** e **[!UICONTROL Ricavo per visitatore]**, richiedono un&#39;implementazione personalizzata che trasmette le informazioni, ad esempio i totali degli ordini e gli ID degli ordini.

### Passare da una visualizzazione all’altra per la generazione di rapporti sui ricavi {#revenue-views}

I rapporti sui ricavi sono aperti per impostazione predefinita nella visualizzazione **[!UICONTROL Ricavo per visita (RPV)]**, pertanto non è necessaria alcuna selezione durante la configurazione dell&#39;attività. È possibile passare a una visualizzazione diversa in qualsiasi momento durante la revisione dei risultati.

Per passare da una visualizzazione di reporting sui ricavi a un&#39;altra:

1. Apri la **[!UICONTROL attività]** e passa alla sezione **[!UICONTROL Rapporti]**.

1. Fare clic su ![](assets/Smock_Gears_18_N.png) e selezionare la visualizzazione metrica richiesta:

   * **[!UICONTROL Ricavo per visitatore (RPV)]**
   * **[!UICONTROL Valore medio ordine (AOV)]**
   * **[!UICONTROL Vendite totali]**
   * **[!UICONTROL Percentuale ordini]**

   ![](assets/change-view.png)

**[!UICONTROL Ricavo per visita (RPV)]** rimane la visualizzazione visualizzata a meno che non sia selezionata un&#39;altra opzione. Questa selezione influisce solo sulla metrica visualizzata nel rapporto e non sulle metriche di consegna.

## Impostazioni avanzate {#section_7CE95A2FA8F5438E936C365A6D43BC5B}

Con le impostazioni avanzate puoi gestire il modo in cui viene misurato il successo. Le opzioni includono l’aggiunta delle dipendenze, la scelta di mantenere l’utente nell’attività o rimuoverlo e se contare la metrica una volta per partecipante o su ogni impression.

Per accedere alle opzioni **[!UICONTROL Impostazioni avanzate]**, fai clic sull&#39;icona **[!UICONTROL Altre azioni]** (![Altre azioni](/help/main/assets/icons/MoreSmallListVert.svg) ), quindi fai clic su **[!UICONTROL Impostazioni avanzate]**.

![Menu Impostazioni avanzate](/help/main/c-activities/r-success-metrics/assets/advanced-settings-refresh.png)

>[!NOTE]
>
>Se utilizzi [!DNL Adobe Analytics] come origine per la generazione dei rapporti, le impostazioni vengono gestite dal server [!DNL Analytics]. Opzione **[!UICONTROL Impostazioni avanzate]** non disponibile. Per ulteriori informazioni, vedere [Adobe Analytics come origine per la generazione di rapporti per Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md).

Per ulteriori informazioni sulle opzioni &quot;**[!UICONTROL Cosa succederà quando un utente incontrerà questo obiettivo]**&quot; e &quot;**[!UICONTROL Come verrà incrementato il conteggio]**&quot;, vedi [Cosa succederà dopo che un utente incontra questa metrica di obiettivo?](#what-happens).

### Aggiungi dipendenza {#add-dependency}

Puoi utilizzare le impostazioni avanzate per creare metriche di successo dipendenti, incrementando una metrica solo se un visitatore ha già raggiunto un’altra metrica. Ad esempio, potresti rendere valida una conversione di test solo se un visitatore fa clic sull’offerta o raggiunge una determinata pagina prima della conversione.

La funzionalità di dipendenza *non* è supportata per:

* **[!UICONTROL Attività Recommendations]**. Questa funzionalità è supportata da tutti gli altri tipi di attività.
* Se utilizzi [Analytics come origine per la generazione di rapporti](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T).
* Il tipo di metrica &quot;Visualizzazione di una pagina&quot;.
* Il tipo di metrica &quot;Clic su un elemento&quot; per le attività del Compositore esperienza visivo.
* Una metrica di successo la cui opzione avanzata **[!UICONTROL Come verrà incrementato il conteggio]** è impostata su &quot;a ogni impression&quot; o &quot;a ogni impression (esclusi aggiornamenti)&quot;, quando ne dipende un&#39;altra metrica.

  Quando una metrica di successo è impostata per essere incrementata a ogni impression, [!DNL Target] conta nuovamente il visitatore ogni volta che visita questa metrica di successo. [!DNL Target] reimposta quindi su 0 la metrica di successo &quot;appartenenza&quot; in modo che possa contare di nuovo sull&#39;impression successiva. Pertanto, se un&#39;altra metrica richiede che questa metrica sia stata vista per prima, [!DNL Target] non riconosce mai che l&#39;utente ha visto la prima metrica.

Le metriche di successo dipendenti non vengono convertite nei casi seguenti:

* Se crei una dipendenza circolare in cui metric1 dipende da metric2 e metric2 dipende da metric1, nessuna delle due metriche viene convertita.
* Le attività di **[!UICONTROL Automated Personalization]** rilasciano gli utenti e riavviano l&#39;attività quando vengono raggiunte le metriche di conversione, pertanto le metriche dipendenti dalla metrica di conversione non vengono convertite.

### Cosa accade dopo che un utente incontra questa metrica per obiettivo? {#what-happens}

Utilizza le impostazioni avanzate per determinare cosa succede dopo che un utente raggiunge la metrica obiettivo. Nella tabella seguente sono illustrate le opzioni disponibili:

| Quando un utente raggiunge la metrica obiettivo | Opzioni |
|--- |--- |
| **[!UICONTROL Incrementa il conteggio e mantieni utente attivo]** | Specifica come viene incrementato il conteggio:<ul><li>Una volta per partecipante (impostazione predefinita)</li><li>A ogni impression, escluso l’aggiornamento della pagina</li><li>A ogni impression</li></ul> |
| **[!UICONTROL Incrementa il conteggio, rilascia l&#39;utente e consenti nuovo accesso]** | Seleziona l’esperienza che il visitatore vede se accede nuovamente all’attività:<ul><li>Stessa esperienza (impostazione predefinita)</li><li>Esperienza casuale</li><li>Esperienza non visualizzata</li></ul> |
| **[!UICONTROL Incrementa il conteggio, rilascia l&#39;utente e impedisci nuovo accesso]** | Determina ciò che l’utente vede al posto del contenuto dell’attività:<ul><li>Stessa esperienza, senza tracciamento (impostazione predefinita)</li><li>Contenuto predefinito o contenuto di altra attività</li></ul> |

>[!NOTE]
>
>Se configuri una metrica in una delle opzioni **[!UICONTROL Conteggio incrementi]** (menzionato sopra), il conteggio della metrica incrementa correttamente una volta per partecipante solo a livello di visitatore. Il conteggio delle metriche incrementa una volta per visita per ogni nuova sessione a livello di visita.

### Come viene incrementato il conteggio? {#count-increment}

Scegli il comportamento desiderato:

* Una volta per partecipante
* A ogni impression (esclusi aggiornamenti pagina)
* A ogni impression

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-r-success-metrics-success-metrics.md}}
