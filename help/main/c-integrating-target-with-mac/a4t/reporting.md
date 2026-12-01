---
keywords: analytics for target;a4t;analytics come origine per la generazione di rapporti;analytics
description: Scopri come utilizzare Analytics per [!DNL Target] (A4T). A4T fornisce l'accesso ai rapporti di Analytics per le attività [!DNL Target] che utilizzano metriche di Analytics e segmenti di pubblico.
title: Generazione di rapporti per A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: cab5dc5f-166a-468e-8382-ae734684afdd
TQID: 'https://experienceleague.adobe.com/oYF9-9IHLmdxfWV-k3FLYd26rkXgOE9CddNTldF9TSY'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1378'
ht-degree: 12%
---
# Generazione di rapporti per A4T {#a4t-reporting}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come funzionano i report [!DNL Analytics for Target] (A4T) in [!DNL Analytics] e [!DNL Target] e come calcolare l&#39;affidabilità offline per le attività A4T.

>[!ENDSHADEBOX]

L&#39;utilizzo di [!DNL Adobe Analytics] come origine per la generazione di rapporti per [!DNL Adobe Target] (A4T) fornisce l&#39;accesso ai rapporti [!DNL Analytics] per le attività [!DNL Target]. I report di un&#39;attività possono essere visualizzati sia in [!DNL Analytics] che in [!DNL Target]. Per informazioni sulle best practice per il reporting con [!DNL Analytics] per [!DNL Target], consulta [questa pagina di Adobe Express](https://express.adobe.com/page/Lo3Spm4oBOvwF/).

## Panoramica {#section_035A62D65608423285D8A5A54731E2C5}

Sia il report [!DNL Analytics] che il report [!DNL Target] misurano i partecipanti (le persone che partecipano ai test), anziché i visitatori del sito.

Ogni volta che un visitatore visualizza il contenuto dell&#39;attività sulla pagina, [!DNL Target] effettua una chiamata diretta da server a server a [!DNL Analytics], inclusa l&#39;attività e l&#39;esperienza viste dal visitatore. [!DNL Target] chiama anche [!DNL Analytics] ogni volta che viene effettuata la conversione. [!DNL Analytics] aggiunge la conversione come nuovo evento specifico di [!DNL Analytics] denominato &quot;Conversione attività&quot;, che viene tracciato insieme agli altri dati raccolti da [!DNL Analytics].

Quando si utilizza l&#39;operazione **[!UICONTROL Select]** e il report viene ordinato per *Partecipanti*, nei report vengono visualizzate solo le esperienze che hanno ricevuto partecipanti durante il periodo di tempo selezionato.

>[!NOTE]
>
>I report basati su [!DNL Target] hanno una latenza di quattro minuti. Per le attività basate su A4T, in entrambi i rapporti [!DNL Target] e [!DNL Analytics], possono essere necessarie fino a 24 ore dopo il salvataggio iniziale dell&#39;attività prima che i dati del rapporto possano essere suddivisi per esperienze. I dati raccolti durante le prime 24 ore sono ancora accurati e assegnati all’esperienza giusta.

## Rapporti in Analytics {#analytics}

Dopo l&#39;abilitazione dell&#39;integrazione A4T, [!DNL Analytics] fornisce diverse dimensioni e metriche per i rapporti A4T.

### Dimensioni

| Dimensione | Descrizione |
|---|---|
| **[!UICONTROL Analytics per Target]** | L’ID principale trasmesso attraverso l’integrazione. Il formato di questa dimensione è `Activity ID:Experience ID:3rd ID`. Le altre dimensioni sono classificazioni di questa dimensione. |
| **[!UICONTROL Attività Target]** | Una classificazione della dimensione **[!UICONTROL Analytics for Target]**. |
| **[!UICONTROL Esperienze Target]** | Una classificazione della dimensione **[!UICONTROL Analytics for Target]**. |
| **[!UICONTROL Attività Target]** > **[!UICONTROL Esperienza]** | Una classificazione della dimensione **[!UICONTROL Analytics for Target]**. |
| **[!UICONTROL 3o ID]** | Può essere ignorato. |

### Metriche

| Metrica | Descrizione |
|---|---|
| **[!UICONTROL Impression attività]** | Corrisponde al numero **[!UICONTROL Partecipanti]** nel report [!DNL Target]. |
| **[!UICONTROL Conversioni attività]** | Corrisponde al numero di **[!UICONTROL Conversioni personalizzate]** nel report [!DNL Target]. |

In [!DNL Analysis Workspace], utilizzare il pannello **[!UICONTROL Analytics for Target]** per analizzare le attività e le esperienze [!DNL Target] con incremento e affidabilità. Per ulteriori informazioni, vedere [Pannello Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=it).

>[!IMPORTANT]
>
>Se il report **[!UICONTROL Attività di destinazione]** in [!DNL Analytics] riporta l&#39;elenco &quot;non specificato&quot; invece di elencare le attività, è necessario aggiornare l&#39;account con provisioning. Per risolvere il problema, contatta l’Assistenza clienti.

Per informazioni ed esempi dettagliati, apri l&#39;esercitazione [Analytics &amp; Target: Best Practices for Analysis](https://express.adobe.com/page/Lo3Spm4oBOvwF/), fornita da Adobe Experience League.

## Rapporti in [!DNL Target] {#section_C0D1F17F88374B6690BF904D7B83B42E}

Quando [!DNL Analytics] viene utilizzato come origine per la generazione di rapporti, i rapporti in [!DNL Target] mostrano i dati raccolti da [!DNL Analytics]. Il report è leggermente diverso dagli altri report [!DNL Target]:

* L&#39;elenco **[!UICONTROL Tipi di pubblico]** mostra i tipi di pubblico disponibili per la suite di rapporti [!DNL Analytics].
* L&#39;elenco delle **[!UICONTROL metriche]** mostra tutte le metriche disponibili tramite [!DNL Analytics], comprese le metriche personalizzate o calcolate create in [!DNL Analytics].
* Qualsiasi numero che aumenta viene visualizzato come positivo nel rapporto, anche quando un aumento è indesiderato. Ad esempio, anche se l’obiettivo è un tasso di mancato recapito più basso, il vincitore con l’incremento più alto viene indicato con un tasso di mancato recapito più alto. Quando prendi decisioni basate sui rapporti, presta attenzione a queste metriche e a quelle simili, e verifica se sia preferibile un aumento o una diminuzione.

È possibile applicare una metrica o un pubblico al rapporto in [!DNL Target] dopo l&#39;avvio dell&#39;attività o anche dopo il completamento del test. Non è necessario sapere in anticipo esattamente cosa misurare. Il report [!DNL Analytics] completo può essere visualizzato direttamente dalla pagina del report attività.

## Creazione di attività {#section_311586E3FF5541E7A91D1A3CE5F9ACE3}

Durante la creazione dell&#39;attività, è necessario specificare un obiettivo per l&#39;attività nella pagina **[!UICONTROL Impostazioni]**. Questo obiettivo diventa la metrica predefinita per il rapporto e viene sempre indicato come prima opzione nel selettore delle metriche. Impossibile selezionare i segmenti per il reporting come in una normale attività [!DNL Target], perché un test con [!DNL Analytics] utilizza [!DNL Adobe Analytics] segmenti invece di [!DNL Target] tipi di pubblico. Per la procedura completa, vedere [Creare un&#39;attività che utilizza Analytics come origine per la generazione di rapporti](/help/main/c-integrating-target-with-mac/a4t/campaign-creation.md).

## Calcoli dell’affidabilità offline {#section_B34BD016C8274C97AC9564F426B9607E}

Gli intervalli di affidabilità e affidabilità per A4T possono essere calcolati offline con il file Excel del [!DNL Target] [calcolatore di affidabilità completo](/help/main/assets/complete_confidence_calculator.xlsx). Il calcolo richiede un&#39;esportazione dei dati da [!DNL Analytics].

### Come viene calcolata l’affidabilità {#offline-concept}

Per A4T, viene utilizzato un calcolo del test t di [Welch](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank} per variabili continue (anziché metriche binarie). In [!DNL Analytics], un visitatore viene sempre tracciato e ogni azione intrapresa viene conteggiata. Pertanto, se un visitatore acquista più volte o raggiunge una metrica di successo più volte, vengono conteggiati gli hit aggiuntivi. Questo rende la metrica una variabile continua.

Per eseguire il calcolo del test t di Welch, è necessaria la &quot;somma dei quadrati&quot; per calcolare la varianza, che viene utilizzata nel denominatore della statistica t. [I calcoli statistici nei test A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md) spiegano i dettagli delle formule matematiche utilizzate. La somma dei quadrati può essere recuperata da [!DNL Analytics]. Per ottenere la somma dei dati al quadrato, è necessaria un’esportazione a livello di visitatore per la metrica che viene ottimizzata, per un periodo di tempo di esempio.

Ad esempio, durante l’ottimizzazione per visualizzazioni di pagina per visitatore, esporta un campione del numero totale di visualizzazioni di pagina per visitatore per un intervallo di tempo specificato, forse un paio di giorni (sono necessarie solo poche migliaia di punti dati). Poi quadrare ogni valore e sommare i totali (l&#39;ordine delle operazioni è critico qui). Questo valore di “somma dei quadrati” viene quindi utilizzato nel Calcolatore di affidabilità completo. Per questi valori consulta la sezione “ricavi” del foglio di calcolo.

### Esportare dati a livello di visitatore {#export-visitor-data}

Nei passaggi seguenti viene utilizzata la funzione di esportazione dei dati [!DNL Analytics] per richiedere i dati a livello di visitatore.

1. Accedi a [!DNL Adobe Analytics].

1. Fai clic su **[!UICONTROL Strumenti]** > **[!UICONTROL Data Warehouse]**.

1. Compila i campi nella scheda di **[!UICONTROL Richiesta Data Warehouse]**. Per ulteriori informazioni su ogni campo, consulta “Descrizioni di Data Warehouse” in [Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse.html?lang=it).

   +++ Campi di richiesta Data Warehouse

   | Campo | Istruzioni |
   |---|---|
   | **[!UICONTROL Nome richiesta]** | Specifica un nome per la richiesta. |
   | **[!UICONTROL Data rapporto]** | Specifica un periodo di tempo e una granularità. |
   | **[!UICONTROL Segmenti disponibili]** | Applica un segmento, se necessario. |
   | **[!UICONTROL Suddivisioni]** | Selezionate le quote desiderate. Standard è pronto all’uso (OOTB), mentre Personalizzato include eVar e proprietà. |
   | **[!UICONTROL Metriche]** | Seleziona le metriche desiderate. La metrica standard è OOTB, mentre quella personalizzata include eventi personalizzati. |
   | **[!UICONTROL Anteprima report]** | Rivedi le impostazioni prima di pianificare il rapporto. |
   | **[!UICONTROL Pianifica consegna]** | Immetti l’indirizzo email a cui deve essere consegnato il file, assegna un nome al file, quindi seleziona **[!UICONTROL Send Immediately]** (Invia subito). |

   **[!UICONTROL Data rapporto]**: come best practice, scegli non più di un&#39;ora o un giorno di dati per la prima richiesta. L’elaborazione dei file Data Warehouse richiede più tempo del periodo di tempo richiesto, pertanto è sempre consigliabile richiedere prima un periodo di tempo limitato per assicurarsi che il file restituisca il risultato previsto. Quindi, vai a Request Manager (Gestore richieste), duplica la richiesta e richiedi ulteriori dati la seconda volta. Inoltre, se la granularità è attivata su un valore diverso da &quot;None&quot;, la dimensione del file aumenta drasticamente.

   ![Data Warehouse](/help/main/c-reports/assets/datawarehouse.png)

   **[!UICONTROL Raggruppamenti]**: se sono necessarie informazioni a livello di ID visitatore, si consiglia di utilizzare &quot;ID visitatore&quot; anziché &quot;ID visitatore Experience Cloud&quot;.

   * ID visitatore è l&#39;ID finale utilizzato da [!DNL Analytics]. È AID (se il cliente è legacy) o MID (se il cliente è nuovo o ha cancellato i cookie dall&#39;avvio del servizio ID visitatore MC).
   * L’ID visitatore di Experience Cloud è impostato solo per i clienti nuovi o che hanno cancellato i cookie dall’avvio del servizio ID visitatore MC.

   **[!UICONTROL Anteprima report]**:

   ![Data Warehouse 2](/help/main/c-reports/assets/datawarehouse2.png)

   **[!UICONTROL Pianifica consegna]**: il file può essere recapitato tramite FTP in **[!UICONTROL Opzioni di consegna avanzate]**.

   ![Pianifica consegna](/help/main/c-reports/assets/datawarehouse3.png)

   +++

1. Fai clic su **[!UICONTROL Request this Report]** (Richiedi questo rapporto).

   La consegna dei file può richiedere fino a 72 ore, a seconda della quantità di dati richiesti. L&#39;avanzamento della richiesta può essere controllato in qualsiasi momento facendo clic su **[!UICONTROL Strumenti]** > **[!UICONTROL Data Warehouse]** > **[!UICONTROL Gestione richieste]**. Per richiedere nuovamente i dati richiesti in passato, duplicare la richiesta precedente di **[!UICONTROL Gestione richieste]**.

Per ulteriori informazioni su [!DNL Data Warehouse], consulta i seguenti collegamenti nella documentazione di [!DNL Analytics]:

* [Creare una richiesta Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/t-dw-create-request.html?lang=it)
* [Best practice per Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse-bp.html?lang=it)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-reporting.md}}
