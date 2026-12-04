---
keywords: interfaccia utente di target;interfaccia utente;domande frequenti;faq
description: Domande e risposte sull'interfaccia utente [!DNL Target] aggiornata.
title: Dove posso trovare le domande frequenti sull'interfaccia utente [!DNL Target] aggiornata?
feature: Overview
hide: true
hidefromtoc: true
role: User, Admin, Developer
level: Intermediate
exl-id: 75db4791-ca51-472d-99dd-583f7a74b222
TQID: 'https://experienceleague.adobe.com/yMMNq7GL-lvpzJL9nw9mPm8QHmp0A0hgDK3spB1Z2r0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2010'
ht-degree: 1%
---
# Domande frequenti sull&#39;aggiornamento dell&#39;interfaccia utente [!DNL Target]

Novità del 2025, l&#39;interfaccia utente riprogettata di [!DNL Adobe Target] offre un&#39;esperienza più pulita e intuitiva per tutti gli utenti. Queste domande frequenti riguardano gli aggiornamenti chiave dell&#39;interfaccia utente [!DNL Target] e del **[!UICONTROL Compositore esperienza visivo]**, incluse le modifiche alla navigazione, il posizionamento delle funzioni e la rimozione dell&#39;interruttore temporaneo dell&#39;interfaccia utente. Sia che siate un addetto al marketing, uno sviluppatore o un amministratore, è la vostra guida per una transizione fluida e flussi di lavoro più intelligenti.

## È stata aggiornata la timeline per rendere obsolete le opzioni di attivazione/disattivazione della versione dell’interfaccia utente di Target?

+++Vedi i dettagli
Il team [!DNL Target] offre una funzionalità temporanea che consente di passare dall&#39;interfaccia utente [!DNL Target] aggiornata alla versione precedente utilizzando un pulsante di attivazione/disattivazione. Questa opzione è disponibile solo durante la fase finale del rollout dell’interfaccia utente.

![Attivazione/disattivazione versione interfaccia utente di Target](/help/main/r-release-notes/assets/toggle.png)

Una volta completato il rollout, l’interruttore viene rimosso e tutti gli utenti passano definitivamente all’interfaccia utente aggiornata. [!DNL Adobe] consiglia di pianificare in anticipo, in quanto questa funzione verrà gradualmente eliminata a breve.

### Timeline obsoleto

A causa dei problemi recenti identificati, principalmente correlati a complesse personalizzazioni dei clienti, il team [!DNL Target] ha regolato la timeline di obsolescenza:

* **17 giugno 2025**: tutte le organizzazioni IMS sono state abilitate per l&#39;interfaccia utente [!DNL Target] aggiornata, per utenti specifici o a livello di organizzazione, per iniziare a testare la nuova esperienza.

* **30 giugno 2025**: l&#39;esperienza [aggiornata [!DNL Target] interfaccia utente](/help/main/c-intro/understand-the-target-ui.md) è diventata predefinita per tutte le organizzazioni IMS che hanno attivato l&#39;interruttore della versione dell&#39;interfaccia utente.

  * Per impostazione predefinita, i clienti che attualmente vedono l’interfaccia utente legacy visualizzano ora l’interfaccia utente aggiornata al momento dell’accesso.
  * L’interruttore della versione dell’interfaccia utente rimane disponibile fino alla fine di luglio e consente agli utenti di tornare indietro se necessario.

  >[!IMPORTANT]
  >
  > [!DNL Adobe] consiglia vivamente di utilizzare l&#39;interfaccia utente [!DNL Target] aggiornata. Torna all&#39;interfaccia utente legacy solo se si verifica un problema di blocco, a causa di [limitazioni del comportamento di attivazione/disattivazione](#limitations).

* **dal 15 luglio al 30 luglio 2025**: l&#39;attivazione/disattivazione della versione dell&#39;interfaccia utente verrà disabilitata in modo permanente in più fasi. Le organizzazioni IMS interessate non sono più in grado di ripristinare l’interfaccia utente legacy.

  * Le eccezioni vengono esaminate caso per caso.
  * I ritardi nell’attivazione/disattivazione dell’impostazione obsoleta vengono concessi solo brevemente (alcuni giorni), mentre i problemi di blocco vengono risolti.

Contatta l&#39;[Assistenza clienti Adobe](/help/main/cmp-resources-and-contact-information.md#/help/main/cmp-resources-and-contact-information.md) per qualsiasi problema o se prevedi problemi durante questa transizione.

### Limitazioni del comportamento di attivazione/disattivazione dell’interfaccia utente {#limitations}

Le informazioni seguenti descrivono i limiti di cui tenere conto quando si sceglie di utilizzare l’interruttore di versione:

* **Visibilità delle nuove attività**: le attività create nell&#39;interfaccia utente aggiornata non saranno visibili se si torna all&#39;interfaccia precedente.
* **Modifica di attività esistenti**: le modifiche apportate alle attività esistenti (originariamente create nell&#39;interfaccia utente legacy) durante l&#39;utilizzo dell&#39;interfaccia utente aggiornata vengono pubblicate nel sito Web. Tuttavia, se passi all’interfaccia precedente, questi aggiornamenti non sono visibili; in questa finestra vengono visualizzati solo gli ultimi aggiornamenti apportati dall’interfaccia precedente.
* **Coerenza dei dettagli dell&#39;attività**: le modifiche più recenti, indipendentemente dall&#39;interfaccia utente utilizzata, si riflettono sul sito Web attivo. Tuttavia, nell’interfaccia utente legacy vengono visualizzate solo le modifiche più recenti apportate all’interno di tale versione. Questa situazione potrebbe causare confusione se le attività modificate nell’interfaccia utente aggiornata hanno un aspetto diverso da quello visualizzato nell’interfaccia utente precedente.

### Altre risorse sull’interfaccia utente aggiornata

* [[!DNL Target] Domande frequenti sull&#39;aggiornamento dell&#39;interfaccia utente](/help/main/c-intro/updated-ui-faq.md): queste domande frequenti riguardano le domande comuni sulla nuova interfaccia utente [!DNL Target] e sul **[!UICONTROL Compositore esperienza visivo]**, incluse le modifiche alla navigazione, le posizioni delle funzionalità e l&#39;attivazione/disattivazione della versione temporanea dell&#39;interfaccia utente. Che tu sia un addetto marketing, uno sviluppatore o un amministratore, queste domande frequenti consentono una transizione fluida e di sfruttare al massimo l’interfaccia utente aggiornata.
* [[!DNL Target Standard/Premium] 25.2.1 (17 febbraio 2025) - Note sulla versione](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-2): fornisce un riepilogo delle modifiche chiave apportate all&#39;interfaccia utente in [!DNL Target] per **[!UICONTROL Attività]**, **[!UICONTROL Consigli]** e **[!UICONTROL Compositore esperienza visivo]**.
* [[!DNL Target Standard/Premium] 25.1.1 (9 gennaio 2025) note sulla versione](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1): fornisce un riepilogo delle modifiche all&#39;interfaccia utente chiave in [!DNL Target] per la **[!UICONTROL Libreria offerte]**.
* [Comprendere l&#39;interfaccia utente [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md): fornisce una breve panoramica per acquisire familiarità con [!DNL Target] e fornisce collegamenti per informazioni più approfondite e istruzioni dettagliate.
* [[!UICONTROL Modifiche al Compositore esperienza visivo]](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md): la versione [!DNL Adobe Target Standard/Premium] 25.2.1 (17 febbraio 2015) introduce una versione aggiornata del **[!UICONTROL Compositore esperienza visivo]**. Questo articolo spiega le differenze tra le versioni legacy e aggiornata del Compositore esperienza visivo.
* [[!UICONTROL Opzioni del Compositore esperienza visivo]](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md): questo articolo illustra l&#39;interfaccia utente del Compositore esperienza visivo aggiornata e le relative opzioni.

+++

## Dove posso trovare ulteriori informazioni sull&#39;interfaccia utente aggiornata di [!DNL Target]?

+++Dettagli
Le risorse seguenti forniscono informazioni per ulteriori informazioni sull&#39;interfaccia utente [!DNL Target] aggiornata:

* [[!DNL Target Standard/Premium] 25.1.1 (9 gennaio 2025) note sulla versione](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1): fornisce un riepilogo delle modifiche all&#39;interfaccia utente chiave in [!DNL Target] per la **[!UICONTROL Libreria offerte]**.

* [Comprendere l&#39;interfaccia utente [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md): fornisce una breve panoramica per acquisire familiarità con [!DNL Target] e fornisce collegamenti per informazioni più approfondite e istruzioni dettagliate.

* [[!UICONTROL Modifiche al Compositore esperienza visivo]](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md): la versione [!DNL Adobe Target Standard/Premium] 25.2.1 (17 febbraio 2015) introduce una versione aggiornata del **[!UICONTROL Compositore esperienza visivo]**. Questo articolo spiega le differenze tra le versioni legacy e aggiornata del Compositore esperienza visivo.

* [[!UICONTROL Opzioni del Compositore esperienza visivo]](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md): questo articolo illustra l&#39;interfaccia utente del Compositore esperienza visivo aggiornata e le relative opzioni.

+++

## L&#39;interfaccia utente aggiornata è disponibile per tutti i clienti [!DNL Target] correnti, [!UICONTROL Standard] e [!UICONTROL Premium]?

+++Dettagli
L&#39;interfaccia utente aggiornata è disponibile per tutti i [!DNL Target] clienti, **[!UICONTROL Standard]** e **[!UICONTROL Premium]**. Non è richiesta alcuna licenza o SKU aggiornata.

Per ulteriori informazioni sul rollout e sulla rimozione dell&#39;interruttore della versione temporanea dell&#39;interfaccia utente, vedere [Aggiornamenti sensibili al tempo che è necessario conoscere](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## L’elenco corrente dei bug verrà corretto prima che l’interfaccia utente legacy diventi obsoleta?

+++Dettagli
Il team [!DNL Target] sta affrontando attivamente i problemi relativi al nuovo rollout dell&#39;interfaccia utente. Gli aggiornamenti e i miglioramenti in corso sono descritti in dettaglio nelle note sulla versione.

Per ulteriori informazioni sul rollout e sulla rimozione dell&#39;interruttore della versione temporanea dell&#39;interfaccia utente, vedere [Aggiornamenti sensibili al tempo che è necessario conoscere](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## I clienti possono richiedere la versione dell’interfaccia utente per rimanere nei loro account se preferiscono rimanere nell’interfaccia precedente?

+++Dettagli
L&#39;interruttore della versione dell&#39;interfaccia utente è una funzione temporanea che consente di passare dall&#39;interfaccia aggiornata di [!DNL Target] alla versione precedente utilizzando un pulsante di attivazione/disattivazione. Questa opzione è disponibile solo durante la fase finale del rollout dell’interfaccia utente. Una volta completato il rollout, l’interruttore viene rimosso e tutti gli utenti passano definitivamente all’interfaccia utente aggiornata.

L’utilizzo dell’interruttore della versione dell’interfaccia utente presenta diverse limitazioni, tra cui la visibilità delle nuove attività, la modifica di quelle esistenti e la coerenza dei dettagli delle attività.

Per ulteriori informazioni, consulta [Aggiornamenti sensibili al tempo da conoscere](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## [!DNL Adobe] può ritardare la migrazione all&#39;interfaccia utente aggiornata fino al completamento del rollout completo?

+++Dettagli
[!DNL Target] non offre la possibilità di ritardare o personalizzare la tempistica delle migrazioni dell&#39;interfaccia utente. I clienti vengono trasferiti in più fasi e la pianificazione del rollout è gestita da [!DNL Adobe]. Per gli ultimi aggiornamenti, consulta le note sulla versione.

L’utilizzo dell’interruttore della versione dell’interfaccia utente presenta diverse limitazioni, tra cui la visibilità delle nuove attività, la modifica di quelle esistenti e la coerenza dei dettagli delle attività.

Per ulteriori informazioni, consulta [Aggiornamenti sensibili al tempo da conoscere](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## In che modo il Compositore esperienza visivo aggiornato gestisce le opzioni di ridisposizione, ridimensionamento, spostamento, nascondere e rimozione e in che modo differiscono da quelle del Compositore esperienza visivo legacy? {#options}

+++Dettagli
**[!UICONTROL Ridisponi]**: nel Compositore esperienza visivo legacy, l&#39;opzione Ridisponi utilizzava una sovrapposizione per consentire agli utenti di riposizionare un elemento all&#39;interno del relativo gruppo di pari livello. Il movimento era limitato a modificare l&#39;ordine tra gli elementi di pari livello.

Nel Compositore esperienza visivo aggiornato, questa funzionalità è semplificata dalle azioni Sposta in avanti e Indietro. Questi controlli consentono di regolare la posizione di un elemento nel layout, sia orizzontalmente che verticalmente, spostandolo in avanti o all&#39;indietro nell&#39;ordine di sovrapposizione.

**Ridimensiona**: la funzionalità **[!UICONTROL Ridimensiona]** si trova nel pannello **[!UICONTROL Proprietà]** nella sezione **[!UICONTROL Dimensioni]**. Gli utenti possono regolare direttamente la larghezza e l’altezza di un elemento. Le impostazioni avanzate includono:

* Controlli larghezza e altezza min/max
* Impostazioni del comportamento di overflow.
* Opzioni di adattamento degli oggetti per gli elementi multimediali

Questi strumenti forniscono un controllo preciso sulle dimensioni degli elementi e sul comportamento del layout.

**Sposta**: l&#39;opzione **[!UICONTROL Sposta]** si trova nel pannello **[!UICONTROL Proprietà]** nella sezione **[!UICONTROL Posizione]**. Questa opzione consente agli utenti di:

* Imposta la posizione dell’elemento (ad esempio assoluto, relativo, fisso)
* Definire l&#39;indice z per la creazione dei livelli
* Scegli un tipo di posizionamento

La barra **[!UICONTROL Proprietà]** aggiornata supporta anche stili in linea personalizzati, offrendo flessibilità quando le opzioni predefinite non soddisfano le esigenze di layout.

**[!UICONTROL Nascondi]**: la funzionalità **[!UICONTROL Nascondi]** si trova nel pannello **[!UICONTROL Proprietà]**. Dopo aver selezionato un elemento, fare clic su **[!UICONTROL Nascondi elemento]** per rimuoverlo dalla visualizzazione senza eliminarlo. Questa opzione è utile per gestire la visibilità durante la progettazione o l&#39;anteprima.

**[!UICONTROL Rimuovi]**: la funzionalità **[!UICONTROL Rimuovi]** è accessibile tramite il pannello **[!UICONTROL Proprietà]**. Dopo aver selezionato un elemento, fai clic su Rimuovi elemento per eliminarlo dalla pagina. Questa azione rimuove definitivamente l’elemento dal layout.

+++

## È possibile comprimere le barre di [!UICONTROL Componenti], [!UICONTROL Modifiche] e [!UICONTROL Proprietà] per ingrandire il pannello [!UICONTROL Progettazione]? {#collapse}

+++Dettagli

Sì, è possibile comprimere queste barre per espandere l&#39;area di lavoro **[!UICONTROL Progettazione]** per semplificare la modifica. effettuando le seguenti operazioni:

>[!NOTE]
>
>L&#39;icona **[!UICONTROL Mostra componenti]** ( ![Mostra icona componenti](/help/main/assets/icons/Add.svg) ) e l&#39;icona **[!UICONTROL Mostra modifiche]** ( ![Mostra barra modifiche](/help/main/assets/icons/History.svg) ) consentono di visualizzare le opzioni appropriate.

**Comprimi la barra [!UICONTROL Componenti]**

Per comprimere la barra **[!UICONTROL Components]** e ingrandire l&#39;area di lavoro **[!UICONTROL Design]**, mentre la barra **[!UICONTROL Components]** è aperta, fare clic sull&#39;icona ( ![icona Mostra componenti](/help/main/assets/icons/Add.svg) ).

**Comprimi la barra [!UICONTROL Modifiche]**

Per comprimere la barra **[!UICONTROL Modifiche]** e ingrandire l&#39;area di lavoro **[!UICONTROL Progettazione]**, mentre la barra **[!UICONTROL Modifiche]** è aperta, fare clic sull&#39;icona **[!UICONTROL Mostra modifiche]** ( ![Mostra barra Modifiche](/help/main/assets/icons/History.svg) ).

**Comprimi la barra [!UICONTROL Proprietà]**

Per comprimere la barra **[!UICONTROL Proprietà]** e ingrandire l&#39;area di lavoro **[!UICONTROL Progettazione]**, fare clic sull&#39;icona **[!UICONTROL Mostra/Nascondi proprietà]** ( ![icona Proprietà](/help/main/assets/icons/Propertie.svg) ) a destra della barra per comprimere o visualizzare la barra **[!UICONTROL Proprietà]**.

+++

## Gli stati [!UICONTROL Salva come bozza] e [!UICONTROL Sincronizzazione] sono ancora disponibili?

+++Dettagli
Con gli ultimi aggiornamenti all&#39;interfaccia utente, gli stati **[!UICONTROL Salva come bozza]** e **[!UICONTROL Sincronizzazione]** non sono più disponibili. Per ulteriori informazioni, vedere Stati in [Applica filtri all&#39;elenco Attività](/help/main/c-activities/activities.md#filters).

+++

## Come posso sapere se un’attività è stata creata o modificata nell’interfaccia utente legacy o nell’interfaccia utente aggiornata?

+++Dettagli
Le attività create o modificate nell’interfaccia utente aggiornata seguono lo stesso flusso di lavoro guidato in tre passaggi e possono includere metadati specifici dell’interfaccia utente o formattazione non presente nelle attività create in versioni precedenti. Anche se nell’interfaccia non è presente alcun tag o etichetta visibile, le differenze di layout, struttura o opzioni disponibili (ad esempio funzioni avanzate di targeting o anteprima) possono indicare l’interfaccia utente utilizzata. Per un’identificazione dettagliata, controlla la cronologia delle modifiche dell’attività o consulta i registri di implementazione.

+++

## Quali sono le differenze tra la creazione di offerte nell’interfaccia utente legacy e quella aggiornata? Sono necessari attributi aggiuntivi?

+++Dettagli
L&#39;interfaccia utente della **[!UICONTROL Libreria offerte]** richiede definizioni di attributi coerenti per tutte le offerte. Quando crei un’offerta per sola attività (ad hoc), gli utenti devono specificare anche un nome di offerta. Queste informazioni vengono visualizzate nel **[!UICONTROL Compositore esperienza basato su moduli]**, semplificando l&#39;identificazione delle offerte senza rivedere il codice o il contenuto.

+++

## Cos’è successo ai collegamenti di anteprima delle offerte nell’interfaccia utente aggiornata?

+++Dettagli
I collegamenti di anteprima di **[!UICONTROL Frammento esperienza]** sono disponibili nel popover **[!UICONTROL Informazioni rapide]**, visualizzato quando si fa clic sull&#39;icona delle informazioni ( ![Icona informazioni](/help/main/assets/icons/InfoOutline.svg) ) corrispondente al frammento selezionato.

+++

## È necessario disabilitare [!UICONTROL Compositore esperienza avanzato] quando si modificano attività esistenti con l&#39;interfaccia utente aggiornata. [!DNL Adobe] ha osservato un comportamento simile con altri clienti?

+++Dettagli
Sì. Quando si utilizza [!DNL Adobe Experience Cloud] [!DNL Visual Editing Helper extension], potrebbe essere necessario disabilitare **[!UICONTROL Compositore esperienza avanzato]** (EEC).

Per ulteriori informazioni, consulta [Estensione Helper per editing video](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md).

+++

## Puoi indicarmi i dettagli dei nuovi IP per la inserisce nell&#39;elenco Consentiti di?

+++Dettagli
Per ulteriori informazioni sugli indirizzi IP che è possibile inserire nell&#39;elenco Consentiti, consulta i seguenti articoli:

* **Compositore esperienza avanzato**: vedere [Il Compositore esperienza avanzato non caricherà un URL di controllo qualità interno non accessibile nell&#39;IP pubblico](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshooting-issues-related-to-the-enhanced-experience-composer-eec.md#eec-ip-addresses)
* **[!UICONTROL Recommendations]**: vedi [Indirizzi IP utilizzati dai server di elaborazione dei feed Recommendations](/help/main/c-recommendations/c-recommendations-faq/ip-addresses-marketing-cloud.md).

+++

## Per impostazione predefinita, nella nuova interfaccia utente Consigli, l’ambiente viene reimpostato sullo staging?

+++Dettagli
Ora per impostazione predefinita gli ambienti sono gli ultimi utilizzati dal cliente. Per cambiare ambiente, utilizza il selettore **[!UICONTROL Ambiente]** nell&#39;angolo superiore destro dell&#39;interfaccia utente **[!UICONTROL Ricerca nel catalogo]**.

![Opzione ambiente](/help/main/c-intro/assets/environmnent.png)

+++

## Quanto è complesso connettere [!DNL Adobe Analytics] o [!DNL Customer Journey Analytics] a [!DNL Target]?

+++Dettagli
L&#39;integrazione di [!DNL Adobe Analytics] (AA) o [!DNL Customer Journey Analytics] (CJA) con [!DNL Target] può variare da uno sforzo moderato a uno avanzato, a seconda della configurazione corrente. Se utilizzi [!DNL Adobe Experience Platform] e hai implementato [!DNL Platform Web SDK], l&#39;integrazione è più semplice. Tuttavia, le implementazioni legacy che utilizzano at.js o AppMeasurement possono richiedere una configurazione aggiuntiva, tra cui:

* Abilita l&#39;integrazione di [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)
* Integra [[!DNL Target] reporting in [!DNL Adobe Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md).
* Mappatura di suite di rapporti e visualizzazioni dati
* Garanzia di una risoluzione coerente delle identità (ECID)
* Convalidare le impostazioni di raccolta dati e attribuzione

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-updated-ui-faq.md}}
