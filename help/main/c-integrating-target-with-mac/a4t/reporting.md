---
keywords: analytics for target;a4t;analytics come origine per la generazione di rapporti;analytics
description: Scopri come utilizzare Analytics per [!DNL Target] (A4T). A4T fornisce l'accesso ai rapporti di Analytics per le attività [!DNL Target] che utilizzano metriche di Analytics e segmenti di pubblico.
title: Come si utilizza la generazione di rapporti in A4T?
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1320'
ht-degree: 40%
---
# Generazione di rapporti per A4T

L&#39;utilizzo di [!DNL Adobe Analytics] come origine per la generazione di rapporti per [!DNL Adobe Target] (A4T) consente di accedere ai rapporti di [!DNL Analytics] per le attività di [!DNL Target].

Puoi visualizzare i report per le attività in [!DNL Analytics] e [!DNL Target].

Per le best practice sul reporting che utilizzano [!DNL Analytics] per [!DNL Target], [visita questa pagina Adobe Spark](https://spark.adobe.com/page/Lo3Spm4oBOvwF/).

## Panoramica {#section_035A62D65608423285D8A5A54731E2C5}

Sia il report [!DNL Analytics] che il report [!DNL Target] misurano i partecipanti (le persone che partecipano ai test), anziché i visitatori del sito.

Ogni volta che un visitatore visualizza il contenuto dell&#39;attività sulla pagina, [!DNL Target] effettua una chiamata diretta da server a server a [!DNL Analytics], inclusa l&#39;attività e l&#39;esperienza viste dal visitatore. [!DNL Target] chiama anche [!DNL Analytics] ogni volta che viene effettuata la conversione. [!DNL Analytics] aggiunge la conversione come nuovo evento specifico di [!DNL Analytics] denominato &quot;Conversione attività&quot;, che viene tracciato insieme ad altri dati raccolti da [!DNL Analytics].

Se si utilizza l&#39;operazione [!UICONTROL Select] e si esegue l&#39;ordinamento in base a *Partecipanti*, nei report verranno visualizzate solo le esperienze che hanno ricevuto partecipanti durante il periodo di tempo selezionato.

>[!NOTE]
>
>I report basati su [!DNL Target] hanno una latenza di quattro minuti. Per le attività basate su A4T, in entrambi i rapporti [!DNL Target] e [!DNL Analytics], possono essere necessarie fino a 24 ore dopo il salvataggio iniziale dell&#39;attività prima che i dati del rapporto possano essere suddivisi per esperienze. I dati raccolti nelle prime 24 ore sono comunque precisi e vengono attribuiti all’esperienza corretta.

## Rapporti in Analytics {#analytics}

In [!DNL Analytics] sono disponibili diverse dimensioni e metriche dopo l&#39;abilitazione dell&#39;integrazione A4T.

### Dimensioni

* [!UICONTROL Analytics for Target]: l&#39;ID padre trasmesso tramite l&#39;integrazione. Il formato di questa dimensione è `Activity ID:Experience ID:3rd ID`. Le dimensioni seguenti sono classificazioni di questa dimensione.
* [!UICONTROL Attività Target]
* [!UICONTROL Esperienze Target]
* [!UICONTROL Attività Target] > [!UICONTROL Esperienza]
* [!UICONTROL 3rd ID] - può essere ignorato

### Metriche

* [!UICONTROL Impression attività] - Corrisponde al numero [!UICONTROL Partecipanti] nel report [!DNL Target].
* [!UICONTROL Conversioni attività] - Corrisponde al numero [!UICONTROL Conversioni personalizzate] nel report [!DNL Target].

In [!DNL Analysis Workspace], utilizza il pannello [!UICONTROL Analytics for Target] per analizzare le attività e le esperienze [!DNL Target] con incremento e affidabilità. Per ulteriori informazioni, vedere [Pannello Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=it) nella *Guida agli strumenti di Analytics*.

>[!IMPORTANT]
>
>Se il report [!UICONTROL Attività di Target] in [!DNL Analytics] elenca &quot;non specificato&quot; invece di elencare le attività, è necessario aggiornare l&#39;account con provisioning. Contatta il servizio clienti per risolvere il problema.

Per informazioni ed esempi dettagliati, apri l&#39;esercitazione [Analytics &amp; Target: Best Practices for Analysis](https://spark.adobe.com/page/Lo3Spm4oBOvwF/), fornita da Adobe Experience League.

## Rapporti in [!DNL Target] {#section_C0D1F17F88374B6690BF904D7B83B42E}

Quando [!DNL Analytics] viene utilizzato come origine per la generazione di rapporti, i rapporti in [!DNL Target] mostrano i dati raccolti da [!DNL Analytics]. Il report è leggermente diverso dagli altri report [!DNL Target]:

* L&#39;elenco [!UICONTROL Tipi di pubblico] mostra i tipi di pubblico disponibili per la suite di rapporti [!DNL Analytics].
* L&#39;elenco [!UICONTROL Metrica] mostra tutte le metriche disponibili tramite [!DNL Analytics].

  Ogni metrica è disponibile, comprese quelle personalizzate o calcolate che sono integrate in [!DNL Analytics].

  Eventuali numeri che aumentano vengono visualizzati come positivi nel rapporto, anche quando un aumento è indesiderato. Ad esempio, anche se si desidera una percentuale di mancato recapito più bassa, la percentuale più elevata viene visualizzata come vincitore con l’incremento più alto. Considera queste metriche e ad altre simili, e se preferisci aumentare o diminuire i numeri, quando prendi decisioni in base ai rapporti.

Puoi applicare la metrica o il pubblico al rapporto in [!DNL Target] dopo l&#39;inizio dell&#39;attività o anche dopo il completamento del test. Non è necessario sapere esattamente cosa si desidera misurare in anticipo.

Fare clic per visualizzare il report completo [!DNL Analytics] direttamente dalla pagina del report attività.

## Creazione di attività {#section_311586E3FF5541E7A91D1A3CE5F9ACE3}

Durante la creazione di attività, devi specificare un obiettivo per l’attività nella pagina [!UICONTROL Impostazioni]. Questo obiettivo diventa la metrica predefinita per il rapporto e viene sempre indicato come prima opzione nel selettore delle metriche. Non puoi selezionare i segmenti per il rapporto come faresti per una normale attività di Target. Un test con [!DNL Analytics] utilizza [!DNL Adobe Analytics] segmenti invece di [!DNL Target] tipi di pubblico.

## Esecuzione di calcoli offline per Analytics for Adobe Target (A4T) {#section_B34BD016C8274C97AC9564F426B9607E}

È possibile eseguire calcoli offline per intervalli di affidabilità e affidabilità per A4T utilizzando il file Excel del [!DNL Target] [Calcolatore affidabilità completo](/help/main/assets/complete_confidence_calculator.xlsx), ma è necessario un passaggio con esportazioni di dati in [!DNL Analytics].

Per A4T viene utilizzato il calcolo del test t [&#128279;](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank} di Welch per variabili continue (anziché metriche binarie). In Analytics, un visitatore viene sempre tracciato e ogni azione intrapresa viene conteggiata. Pertanto, se il visitatore effettua più acquisti o visita una metrica di successo più volte, tali hit aggiuntivi vengono conteggiati. Questo rende la metrica una variabile continua. Per eseguire il calcolo del test t di Welch, è necessaria la &quot;somma dei quadrati&quot; per calcolare la varianza, che viene utilizzata nel denominatore della statistica t. [I calcoli statistici nei test A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md) spiegano i dettagli delle formule matematiche utilizzate. La somma dei quadrati può essere recuperata da [!DNL Analytics]. Per ottenere la somma dei quadrati è necessario eseguire un’esportazione a livello del visitatore per la metrica che desideri ottimizzare, per un periodo di tempo campione.

Ad esempio, se ottimizzi le visualizzazioni di pagina per visitatore, puoi esportare un campione del numero totale di visualizzazioni di pagina per visitatore per un intervallo di tempo specificato, ad esempio un paio di giorni (sono sufficienti poche migliaia di punti dati). Dovresti poi quadrare ogni valore e sommare i totali (è importante eseguire le operazioni in questo ordine). Questo valore di “somma dei quadrati” viene quindi utilizzato nel Calcolatore di affidabilità completo. Per questi valori consulta la sezione “ricavi” del foglio di calcolo.

**Per eseguire la funzione di esportazione dei dati di [!DNL Analytics]:**

1. Accedi a [!DNL Adobe Analytics].
1. Fai clic su **[!UICONTROL Strumenti]** > **[!UICONTROL Data Warehouse]**.
1. Compila i campi nella scheda di **[!UICONTROL Richiesta Data Warehouse]**.

   Per ulteriori informazioni su ogni campo, consulta “Descrizioni di Data Warehouse” in [Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse.html?lang=it).

   | Campo | Istruzioni |
   |--- |--- |
   | Request Name (Nome richiesta) | Specifica un nome per la richiesta. |
   | Reporting Date (Data rapporto) | Specifica un periodo di tempo e una granularità.<br>Per la prima richiesta si consiglia di scegliere non più di un’ora o un giorno di dati.  L’elaborazione dei file di Data Warehouse richiede più tempo per periodo di tempo più lunghi, pertanto è sempre consigliabile richiedere prima dati per un periodo di tempo breve, per assicurarsi che il file restituisca il risultato atteso. Quindi, passa a Request Manager (Gestione richieste), duplica la richiesta e richiedi più dati la seconda volta. Inoltre, se si imposta la granularità su un valore diverso da &quot;None&quot;, la dimensione del file aumenterà drasticamente.<br>![Data Warehouse](/help/main/c-reports/assets/datawarehouse.png) |
   | Available Segments (Segmenti disponibili) | Applica un segmento, se necessario. |
   | Breakdowns (Suddivisioni) | Seleziona le dimensioni desiderate: Standard è pronto all’uso (OOTB), mentre Personalizzato include eVar e proprietà. Se sono necessarie informazioni a livello di ID visitatore, è consigliabile utilizzare &quot;ID visitatore&quot; anziché &quot;ID visitatore Experience Cloud&quot;.<ul><li>ID visitatore è l’ID finale utilizzato da Analytics. Si tratterà di AID (se il cliente è un’azienda) o MID (se il cliente è nuovo o se ha cancellato i cookie da quando è stato avviato il servizio ID visitatore di MC).</li><li>L’ID visitatore di Experience Cloud sarà impostato solo per i clienti che sono nuovi o che hanno cancellato i cookie da quando è stato avviato il servizio ID visitatore di MC.</li></ul> |
   | Metrics (Metriche) | Seleziona la metrica desiderata. La metrica standard è OOTB, mentre quella personalizzata include eventi personalizzati. |
   | Report Preview (Anteprima rapporto) | Rivedi le impostazioni prima di pianificare il rapporto.<br>![Data Warehouse 2](/help/main/c-reports/assets/datawarehouse2.png) |
   | Schedule Delivery (Pianifica consegna) | Immetti un indirizzo e-mail a cui inviare il file, assegna un nome al file, quindi seleziona [!UICONTROL Invia immediatamente].<br>Nota: il file può essere consegnato tramite FTP in [!UICONTROL Opzioni di consegna avanzate]<br>![Pianifica consegna](/help/main/c-reports/assets/datawarehouse3.png). |

1. Fai clic su **[!UICONTROL Request this Report]** (Richiedi questo rapporto).

   La consegna dei file può richiedere fino a 72 ore, a seconda della quantità di dati richiesti. Puoi controllare l’avanzamento della richiesta in qualsiasi momento facendo clic su [!UICONTROL Tools] > [!UICONTROL Data Warehouse] > [!UICONTROL Request Manager] (Strumenti > Data Warehouse > Gestione richieste).

   Se desideri richiedere nuovamente i dati che hai richiesto in passato, puoi duplicare una richiesta precedente da [!UICONTROL Gestione richieste], in base alle esigenze.

Per ulteriori informazioni su [!DNL Data Warehouse], consulta i seguenti collegamenti nella documentazione di [!DNL Analytics]:

* [Crea una richiesta Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/t-dw-create-request.html?lang=it)
* [Best practice per Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse-bp.html?lang=it)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-reporting.md}}
