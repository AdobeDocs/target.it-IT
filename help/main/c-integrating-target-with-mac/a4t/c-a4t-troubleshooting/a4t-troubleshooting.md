---
keywords: server di tracciamento di analytics;A4T;segmenti di analytics;suite di rapporti;dati non corretti;orfani;sdid;VisitorAPI.js;mboxMCSDID;phantom;non specificata
description: Esplora i problemi comuni riscontrati dai clienti durante l'utilizzo di Analytics per [!DNL Target] (A4T).
title: Risoluzione dei problemi relativi all’integrazione di Analytics e [!DNL Target] (A4T)
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 7d155cbe-e799-43b5-afc2-1aea43f432ba
TQID: 'https://experienceleague.adobe.com/R-gDENE45OcDN1OmptsqpH3iMF9f2pllHJbJl2Vmk2o'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1016'
ht-degree: 24%
---
# Risoluzione dei problemi relativi all’integrazione di Analytics e [!DNL Target] (A4T) {#troubleshoot-a4t}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come risolvere i problemi comuni che si verificano quando [!DNL Adobe Analytics] viene utilizzato come origine per la generazione di rapporti per [!DNL Adobe Target] (A4T).

>[!ENDSHADEBOX]

Questa pagina descrive i problemi comuni riscontrati con A4T, con la causa o i controlli da eseguire per ciascuno di essi. Ciascun problema riportato di seguito inizia con una risposta breve. Espandi un problema per i dettagli.


+++ Le attività sono elencate come &quot;non specificate&quot; in Analytics

**La classificazione non è completa, la suite di rapporti non ha ancora riscontri oppure la chiamata di classificazione non è riuscita.**

Diversi motivi possono causare la visualizzazione dei dati come &quot;non specificato&quot;:

* Classificazione in [!DNL Target] non completamente elaborata. In genere la classificazione richiede da 24 a 72 ore dopo il primo salvataggio.
* La suite di rapporti non contiene dati, ma [!DNL Target] ha tentato di classificare gli hit. [!DNL Target] non può classificare i dati finché non si verifica il primo hit. Assicurati che la suite di rapporti abbia avuto almeno un hit.
* La chiamata di classificazione da [!DNL Target] ad [!DNL Analytics] non è riuscita. [Contatta l’Assistenza clienti](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

Se la riga con dicitura &quot;non specificata&quot; è suddivisa per la dimensione **[!UICONTROL Analytics for Target]** e non elenca ID attività, tutto viene classificato correttamente. Se sono elencati gli ID attività, viene segnalato un problema di classificazione.

>[!NOTE]
>
>A volte i dati vengono visualizzati correttamente nei rapporti, ma successivamente vengono elencati come &quot;non specificato&quot; perché è stata aggiunta una nuova attività per la quale non è stata completata la classificazione. In genere la classificazione richiede da 24 a 72 ore dopo il primo salvataggio.
>
>Non viene perso alcun dato se indicato come &quot;non specificato&quot;. I dati vengono assegnati correttamente all’attività o all’esperienza appropriata dopo l’esecuzione della classificazione.

+++

+++ Una riga &quot;Non specificata&quot; con molti eventi nei rapporti sulle attività A4T

**Previsto con metriche non specifiche di [!DNL Target].**

Una riga di eventi &quot;[!UICONTROL Non specificato]&quot; può essere visualizzata in un report, a seconda della metrica utilizzata per visualizzare i dati.

In genere, questa riga viene visualizzata quando nel rapporto viene scelta una metrica comune non specifica di [!DNL Target] (ad esempio, **[!UICONTROL Visualizzazioni pagina]**, **[!UICONTROL Visite]** o **[!UICONTROL Visitatori univoci]**). In questo caso, la riga &quot;[!UICONTROL Non specificato]&quot; include tutte le visualizzazioni di pagina, le visite e i visitatori univoci non associati alle attività [!DNL Target].

La riga non contiene informazioni associate a [!DNL Target] (ad esempio, nessun visitatore, visita o impression). Per ulteriori informazioni, consulta [“Non specificato”, “Nessuno,” “Altro,” e “Sconosciuto” nel reporting](https://experienceleague.adobe.com/docs/analytics/technotes/unspecified.html?lang=it) nelle *Note tecniche di Analytics*.

Quando si sceglie una metrica specifica di [!DNL Target] nel report, la riga &quot;[!UICONTROL Non specificato]&quot; non viene visualizzata. L&#39;unico modo per evitare del tutto la riga nel report è impostare una chiamata [!DNL Target] su ogni richiesta inviata da quella pagina, che non è comune o necessaria.

+++

+++ L’incremento stimato nella metrica Ricavo non mostra dati corretti

**Incremento e affidabilità sono disponibili solo in [!DNL Target] report.**

I dettagli di incremento e affidabilità non sono disponibili in [!DNL Analytics]. Sono tuttavia disponibili nei report [!DNL Target].

+++

+++ Le attività non vengono visualizzate nei rapporti di Analytics

**È necessario specificare un server di monitoraggio [!DNL Analytics].**

Le attività A4T richiedono la specifica di un server di tracciamento [!DNL Analytics]. Vedere [Utilizzare un server di tracciamento di Analytics](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server) per verificare che il server di tracciamento sia configurato correttamente.

>[!NOTE]
>
>Non è necessario specificare un server di tracciamento durante la creazione dell’attività con at.js versione 0.9.1 (o successiva). La libreria at.js invia automaticamente i valori del server di tracciamento a [!DNL Target], pertanto il campo **[!UICONTROL Server di tracciamento]** nella pagina **[!UICONTROL Obiettivi e impostazioni]** può essere lasciato vuoto durante la creazione dell&#39;attività.

+++

+++ I segmenti di Analytics non vengono visualizzati in Target

**Verifica le autorizzazioni e l&#39;accesso a [!DNL Analytics] e [!DNL Target].**

Assicurati che siano presenti le seguenti autorizzazioni prima di creare attività A4T:

* Appartenenza al gruppo con accesso ai servizi Web in [!DNL Adobe Analytics], per poter utilizzare [!DNL Analytics] come origine per la generazione di rapporti per [!DNL Target].
* Appartenenza a uno o più gruppi [!DNL Experience Cloud] con accesso a [!DNL Analytics] e [!DNL Target].
* [!DNL Analytics] e [!DNL Target] vengono visualizzati nella sezione App marketing del menu di navigazione di sinistra.

Per ulteriori informazioni, vedere [Autorizzazioni per A4T](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

+++

+++ Le metriche di percentuale di mancato recapito, mancato recapito e uscite appaiono come positive nei rapporti

**Si tratta di un problema noto. L&#39;incremento viene visualizzato come se le metriche fossero positive.**

Queste metriche che sembrano positive nei rapporti sono un problema noto.

Anche se queste metriche sono negative, l&#39;incremento viene mostrato come se fossero positive nei report [!DNL Target]. Ad esempio, anche se l’obiettivo è un tasso di mancato recapito più basso, il vincitore con l’incremento più alto viene indicato con un tasso di mancato recapito più alto. Quando prendi decisioni basate sui rapporti, presta attenzione a queste metriche e a quelle simili, e verifica se sia preferibile un aumento o una diminuzione.

+++

+++ La suite di rapporti richiesta non viene visualizzata

**Sono elencate solo le suite di rapporti configurate per A4T.**

L’elenco delle suite di rapporti visualizzate in [!DNL Target Standard/Premium] corrisponde alle suite di rapporti configurate per [!DNL Analytics] come origine per la generazione di rapporti per [!DNL Target] (A4T). Non tutte le suite di rapporti disponibili sono necessariamente elencate.

Quando si utilizzano più origini per la generazione di rapporti, le suite di rapporti devono essere presenti anche nell&#39;origine predefinita impostata in [!DNL Target]. Se le suite di rapporti non si trovano nell’origine per la generazione di rapporti predefinita, le suite di rapporti non vengono visualizzate.

Se la suite di rapporti non è ancora presente nell&#39;elenco, contatta l&#39;[Assistenza clienti](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) per abilitarla.

+++

+++ Nei rapporti sono presenti meno dati del previsto

**Gli ID dei dati supplementari devono corrispondere nelle chiamate [!DNL Target] e [!DNL Analytics].**

Esamina l&#39;implementazione, in particolare nelle pagine in cui i visitatori possono qualificarsi per le esperienze, e assicurati che gli ID dei dati supplementari corrispondano alle chiamate di [!DNL Target] e [!DNL Analytics].

* **at.js 1.x**: nella chiamata di [!DNL Target], l’ID supplementare è contenuto nel parametro `mboxMCSDID`. Nella chiamata di [!DNL Analytics], l’ID supplementare è contenuto nel parametro `sdid`.
* **at.js 2.x**: nella chiamata [!DNL Target], l’ID supplementare viene restituito nell’intestazione HTTP come valore di `experienceCloud.analytics.supplementalDataId`. Nella chiamata di [!DNL Analytics], l’ID supplementare è contenuto nel parametro `sdid`.

L&#39;ID supplementare viene esaminato più facilmente con [!DNL Adobe Experience Platform Debugger]. Se il debugger non è installato, vedere [Introduzione ad Adobe Experience Platform Debugger](https://experienceleague.adobe.com/docs/platform-learn/tutorials/data-ingestion/web-sdk/introduction-to-the-experience-platform-debugger.html?lang=it).

![Strumento di debug](/help/main/c-integrating-target-with-mac/a4t/assets/debugger.png)

Se nella chiamata [!DNL Target] non è presente alcun ID di dati supplementare, verifica che il file [!DNL VisitorAPI.js] sia stato caricato prima di [!DNL at.js]. Se nella chiamata di [!DNL Analytics] non è presente alcun ID di dati supplementare, verifica che la chiamata di [!DNL Target] venga attivata prima della chiamata di [!DNL Analytics].

Per ulteriori informazioni, consulta [Implementazione di Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#a4t-implementation) o contatta l’[Assistenza clienti](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-c-a4t-troubleshooting-a4t-troubleshooting.md}}
