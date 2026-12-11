---
keywords: note sulla versione;nuove funzioni;versioni;aggiornamenti;aggiornamento;versione;miglioramenti;correzioni;correzioni di bug;aggiornamenti;aggiornamenti;aggiornamenti correnti
description: Scopri le nuove funzioni, i miglioramenti e le correzioni inclusi nella versione corrente di [!DNL Adobe Target], compresi SDK, API e librerie JavaScript.
landing-page-description: Scopri le nuove funzioni, i miglioramenti e le correzioni inclusi nella versione corrente di [!DNL Adobe Target].
short-description: Scopri le nuove funzioni, i miglioramenti e le correzioni inclusi nella versione corrente di [!DNL Target].
title: Cosa è incluso nella versione corrente?
feature: Release Notes
exl-id: 3ffead4f-113c-4153-b0b1-fc2aff710063
TQID: 'https://experienceleague.adobe.com/-Unx6cVsw3wch2LJgPtvBYPe-10rdpiJ4v9F7tMSP08'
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
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 7e6fdc08939caf6dfa19d5d414bfa555ac56749c
workflow-type: tm+mt
source-wordcount: '1165'
ht-degree: 14%
---
# Note sulla versione (corrente) di [!DNL Target]

Esplora le funzioni, i miglioramenti e le correzioni più recenti in [!DNL Adobe Target]. Queste note sulla versione descrivono anche gli aggiornamenti alle API [!DNL Target], agli SDK, a [!DNL Adobe Experience Platform Web SDK], at.js e ad altri componenti della piattaforma, se applicabili.

I numeri del problema, ad esempio TGT-12345, sono per uso interno di [!DNL Adobe].

## [!DNL Target Standard/Premium] 26.12.2 (11 dicembre 2026)

<table>
<thead>
<tr>
<th><strong>Priorità utilizzabili aggiunte al menu Attività</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>La nuova pagina <strong>Priorità utilizzabili</strong> centralizza le situazioni nell'account [!DNL Target] che richiedono una decisione o un'azione, eliminando la necessità di rivedere ogni attività singolarmente. [!DNL Target] analizza quotidianamente i dati del tuo account e visualizza ogni situazione rilevata come una scheda che la descrive e consiglia il passaggio successivo.</p>
<ul>
<li>La scheda <strong>Richiede attenzione</strong> identifica i test live pronti per una decisione, che hanno tendenza a un vincitore o che difficilmente producono un risultato conclusivo.</li>
<li>La scheda <strong>Candidati test</strong> identifica le posizioni a traffico elevato che nessuna attività utilizza e le funzionalità di personalizzazione che il tuo account non utilizza ancora.</li>
<li>Nella scheda <strong>Pulizia</strong> sono elencati i tipi di pubblico salvati che non sono più modificati o utilizzati, in modo da poterli riutilizzare o eliminare.</li>
<li>Dalle schede è possibile diagnosticare un test, progettare un test o esaminare i tipi di pubblico inutilizzati con [!DNL Coworker].</li>
</ul>
<p>Per accedere a questa pagina, seleziona <strong>Attività</strong> &gt; <strong>Priorità fruibili</strong>.</p>
<p>Per ulteriori informazioni, fare riferimento alla <a href="../c-activities/actionable-priorities.md">pagina Priorità utilizzabili</a>.</p>
<p>Riferimento problema: TGT-56868</p>
</td>
</tr>
</tbody>
</table>

<!--
<table>
<thead>
<tr>
<th><strong>Recommendations added to the Experiment Status Banner</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>The Experiment Status Banner on the <strong>AI Insights</strong> tab of eligible manual A/B activities now shows the status of the activity, recommendations, and warnings to help you decide what to do next. It replaces the previous conclusiveness and estimated time banner.</p>
<ul>
<li>The status shows the statistical significance, the leading experience, and the estimated time to significance.</li>
<li>Recommendations suggest, for example, deploying the winning experience or stopping an activity that is unlikely to reach significance.</li>
<li>Warnings flag issues such as missing views or outcomes, slowed traffic, or high negative lift.</li>
</ul>
<p>The advice is informational only. [!DNL Target] does not stop an activity or deploy an experience automatically.</p>
<p>Issue reference: TOP-6063</p>
</td>
</tr>
</tbody>
</table>
-->

<table>
<thead>
<tr>
<th><strong>È stato aggiunto il messaggio di errore Test connessione e caricamento ai feed di Recommendations</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot of the Test Connection button and the feed details panel here -->
<p>[!DNL Target] fornisce ora un feedback più dettagliato sugli upload di [!DNL Recommendations] feed. Quando un caricamento non riesce o viene importato solo parzialmente, l'interfaccia utente [!DNL Target] indica la causa del problema e il passaggio successivo consigliato, che consente di risolvere i problemi dei feed prima che influiscano sui consigli.</p>
<ul>
<li>Un pulsante <strong>Verifica connessione</strong> controlla che [!DNL Target] possa raggiungere il feed prima di salvarlo.</li>
<li>I dettagli del feed mostrano l’ultimo tentativo di caricamento, gli elementi non riusciti di un’importazione parziale con il motivo di ogni errore e la cronologia di caricamento del feed.</li>
<li>Se la tua organizzazione ha accesso a [!DNL Coworker], <strong>Chiedi aiuto al collega</strong> ti aiuta a correggere l'errore.</li>
</ul>
<p>Per ulteriori informazioni, vedere <a href="../c-recommendations/c-products/feed-statuses.md#upload-errors">Informazioni sul motivo per cui un feed non è riuscito</a>.</p>
<p>Riferimento problema: TAPER-8762</p>
</td>
</tr>
</tbody>
</table>

| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Rapporti] | **Sovrapposizione dei segmenti nel pannello laterale dei rapporti di segmenti automatizzati**<br>&#x200B;È stato risolto un problema che causava la sovrapposizione dei dettagli del segmento nel pannello laterale del rapporto di segmenti automatizzati, rendendoli illeggibili. | TGT-56780 |

## [!DNL Target Standard/Premium] 26.12.1 (3 dicembre 2026)

<table>
<thead>
<tr>
<th><strong>Menu del collaboratore aggiunto alle librerie Tipi di pubblico e Offerte</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Se la tua organizzazione ha accesso a [!DNL Coworker], ogni pubblico nella libreria <strong>Tipi di pubblico</strong> e ogni offerta di codice nella libreria <strong>Offerte</strong> ha ora un menu <strong>Chiedi a coadiuvante</strong>. Scegli una domanda per aprire [!DNL Coworker] con un prompt relativo al pubblico o all'offerta selezionata oppure scegli l'ultimo elemento per avviare una chat con il pubblico o l'offerta come contesto.</p>
<ul>
<li>Per i tipi di pubblico creati in [!DNL Target], il menu consente di spiegare le regole di un pubblico, creare una copia migliorata, trovare tipi di pubblico duplicati o sovrapposti e verificare dove viene utilizzato un pubblico. Per ulteriori informazioni, consulta <a href="../c-target/c-audiences/audiences.md#coworker">Utilizzare Coworker dall'elenco Tipi di pubblico</a>.</li>
<li>Per le offerte basate su codice, il menu consente di individuare eventuali errori in un’offerta, scrivere varianti di test A/B, personalizzare un’offerta per il pubblico, copiare un’offerta in un’altra area di lavoro e controllare dove viene utilizzata un’offerta. Per ulteriori informazioni, fare riferimento a <a href="../c-experiences/c-manage-content/assets-working.md#coworker">Utilizzare Coworker dalla libreria Offerte codice</a>.</li>
</ul>
<img src="../r-release-notes/assets/offer-coworker.gif">
<p>Riferimento problema: TGT-56798</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.11.1 (12 novembre 2026)

<table>
<thead>
<tr>
<th><strong>Punti di ingresso del collega aggiunti all’elenco Attività</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Coworker entry points in the Activities list here, for example <p><img src="assets/do-not-localize/coworker-entry-points.gif"></p> -->
<p>Se la tua organizzazione ha accesso a [!DNL Coworker], l'elenco <strong>Attività</strong> ora include un pulsante <strong>Rivedi i miei test live</strong> e un menu <strong>Chiedi a Collaboratore</strong> per ogni attività. Utilizzale per fare in modo che [!DNL Coworker] riveda le tue attività live o risponda alle domande su un'attività specifica.</p>
<p>Per ulteriori informazioni, consulta l'<a href="../c-activities/activities.md#coworker">elenco Attività</a>.</p>
<p>Riferimento problema: TGT-56536</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.10.2 (15 ottobre 2026)

<table>
<thead>
<tr>
<th><strong>Supporto Safari aggiunto ad Adobe Target</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Safari overlay in the VEC here, for example <p><img src="assets/do-not-localize/safari-support.gif"></p> -->
<p>[!DNL Target] è ora supportato nel browser [!DNL Safari]. Compositore esperienza visivo e [!DNL Enhanced Experience Composer] non sono supportati in [!DNL Safari]. Di conseguenza, in [!DNL VEC] viene ora visualizzata una sovrapposizione per avvisare gli utenti che devono passare a [!DNL Chrome] per utilizzare l'editor.</p>
<p>Per ulteriori informazioni, consultare i <a href="../c-experiences/c-visual-experience-composer/visual-experience-composer.md#browser-requirements">requisiti del browser</a>.</p>
<p>Riferimento problema: TGT-55853</p>
</td>
</tr>
</tbody>
</table>

| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Attività] | **Impostazioni obiettivo errate visualizzate nella panoramica attività**<br>&#x200B;È stato risolto un problema che impediva la corretta visualizzazione delle impostazioni obiettivo nella pagina **[!UICONTROL Panoramica]** di un&#39;attività. Ad esempio, `https://` è stato aggiunto all&#39;URL della pagina e la condizione **[!UICONTROL URL contiene]** non è stata visualizzata, anche se la configurazione effettiva dell&#39;obiettivo era corretta. | TGT-56326 |
| [!UICONTROL Funzione Consigli] | **Consigli di backup visualizzati dopo l&#39;aggiornamento di una promozione in un&#39;attività live**<br>&#x200B;È stato risolto un problema a causa del quale la modifica di una promozione in un&#39;attività live [!DNL Recommendations] causava la creazione di nuove promozioni e unità di consigli da parte di [!DNL Target], anche se la loro definizione non cambiava. | TGT-56369 |
| [!UICONTROL Rapporti] | **Predefiniti per rapporti eliminati dopo due settimane**<br>&#x200B;È stato risolto un problema che causava l&#39;eliminazione automatica dei predefiniti per rapporti salvati dagli utenti per un&#39;attività dopo circa due settimane. | TGT-56374 |

## [!DNL Target Standard/Premium] 26.10.1 (13 ottobre 2026)

| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Analytics per Target] | **La generazione di rapporti A4T non riesce e viene visualizzato l&#39;errore &quot;Si è verificato un errore&quot;**<br>&#x200B;È stato risolto un problema a causa del quale [!DNL A4T] attività che utilizzano una suite di rapporti appena aggiunta mostravano un errore &quot;Si è verificato un errore&quot; nel rapporto [!DNL Target] anziché nei risultati. Facendo clic su **[!UICONTROL Visualizza in Analytics]** viene visualizzato anche il messaggio &quot;Suite di rapporti non compatibile&quot; con informazioni di classificazione [!DNL Analytics for Target] mancanti. | TGT-56389 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **È stato visualizzato un HTML non elaborato invece del nome dell&#39;offerta per [!DNL Experience Fragments] consegnato tramite una mbox**<br>&#x200B;È stato risolto un problema a causa del quale nel pannello **[!UICONTROL Modifiche]** veniva visualizzato codice/HTML non elaborato invece del nome dell&#39;offerta quando un [!DNL Experience Fragment] veniva consegnato tramite una mbox. | TGT-56241 |

## Aggiornamenti urgenti da conoscere {#time-sensitive}

>[!IMPORTANT]
>
>Per gli aggiornamenti sensibili al tempo relativi a [!DNL Adobe Target] e alla tua implementazione, [!DNL Adobe] fornisce note dettagliate sulla versione e documentazione tramite [!UICONTROL Experience League]. Esamina i seguenti elementi chiave rilevanti per la tua implementazione.

### La versione dell&#39;interfaccia utente [!DNL Target] è deprecata

Per ulteriori informazioni, vedere [[!DNL Target] Domande frequenti sull&#39;aggiornamento dell&#39;interfaccia utente](/help/main/c-intro/updated-ui-faq.md).

## Risorse aggiuntive

| Risorsa | Dettagli |
|---|---|
| [Note sulla versione: Adobe Target Platform Experience Web SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=it) | Dettagli sulle modifiche apportate a ogni versione di Platform Web SDK. |
| [Dettagli sulle versioni di at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=it){target=_blank} | Dettagli sulle modifiche in ogni versione della libreria JavaScript at.js di [!DNL Adobe Target]. |
| [Modifiche alla documentazione](/help/main/r-release-notes/doc-change.md) | Informazioni dettagliate sugli aggiornamenti di questa guida non inclusi nelle presenti note sulla versione. |
| [Note sulla versione per le versioni precedenti](/help/main/r-release-notes/release-notes-for-previous-releases.md) | Informazioni sulle nuove funzioni e sui miglioramenti delle versioni precedenti di Target Standard e Target Premium. |
| [Note sulla versione di Adobe Experience Cloud](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=it){target=_blank} | Note aggiornate sulla versione delle soluzioni Adobe Experience Cloud. |

## Informazioni pre-release {#section_5D588F0415A2435B851A4D0113ACA3A0}

Le risorse seguenti ti permettono di vedere cosa sta per succedere nella prossima versione di [!DNL Target].

| Risorsa | Dettagli |
|---|---|
| [Adobe Priority Product Update](https://www.adobe.com/it/subscription/priority-product-update.html){target=_blank} | Notifiche anticipate sui miglioramenti dei prodotti in arrivo per [!DNL Target] e altre soluzioni [!DNL Adobe Experience Cloud]. |
| [Note sulla versione di Target: pre-release](/help/main/r-release-notes/target-release-notes.md){target=_blank} | Informazioni sulle versioni [!DNL Target] del mese corrente, incluse le informazioni prerelease. |
