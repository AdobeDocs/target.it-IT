---
keywords: server di tracciamento di analytics;A4T;segmenti di analytics;suite di rapporti;dati non corretti;orfani;sdid;VisitorAPI.js;mboxMCSDID;phantom;non specificata
description: Esplora i problemi comuni riscontrati dai clienti durante l'utilizzo di Analytics per [!DNL Target] (A4T).
title: Come posso risolvere i problemi relativi all'integrazione di Analytics e [!DNL Target] (A4T)?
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '972'
ht-degree: 78%
---
# Risoluzione dei problemi relativi all’integrazione di Analytics e [!DNL Target] (A4T)

In questo argomento vengono descritti alcuni problemi che sono stati riscontrati durante l’utilizzo di [!DNL Adobe Analytics] come origine per la generazione di rapporti per [!DNL Adobe Target] (A4T).

## Le attività non mostrano dati in Analytics, ma sono elencate come “non specificate”. {#unspecified}

Ci sono diversi motivi per cui i dati possono apparire come “non specificati”:

* Classificazione in [!DNL Target] non completamente elaborata.

  In genere la classificazione impiega da 24 a 72 ore per classificare i rapporti dopo il primo salvataggio.

* La suite di rapporti non contiene dati, ma [!DNL Target] ha tentato di classificare gli hit. [!DNL Target] non può classificare i dati finché non si verifica il primo hit.

  Assicurati che la suite di rapporti abbia avuto almeno un hit.

* La chiamata di classificazione da [!DNL Target] ad [!DNL Analytics] non è riuscita.

  [Contatta l’Assistenza clienti](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

Se suddividi la riga “Non specificata” per la dimensione “Analytics for Target” e non presenta alcun ID attività, significa che tutto è classificato correttamente. Se sono elencati gli ID attività, ciò indica un problema di classificazione.

>[!NOTE]
>
>A volte i dati vengono visualizzati correttamente nei rapporti, ma successivamente vengono elencati come &quot;non specificato&quot; perché è stata aggiunta una nuova attività per la quale non è stata completata la classificazione. Tieni presente che in genere la classificazione impiega da 24 a 72 ore per classificare i rapporti dopo il primo salvataggio.
>
>Quando compare la dicitura “non specificato” non viene perso alcun dato. I dati vengono assegnati correttamente all’attività o all’esperienza appropriata dopo l’esecuzione della classificazione.

## I rapporti sulle attività A4T includono una riga con molti eventi “non specificati”. {#added_unspecified_events}

Nel report potrebbe essere visualizzata una riga di eventi &quot;[!UICONTROL Non specificato]&quot;, a seconda della metrica con cui visualizzi i dati.

In genere, questa riga viene visualizzata se si sceglie una metrica comune nel report che non è specifica di [!DNL Target] (ad esempio, [!UICONTROL Visualizzazioni pagina], [!UICONTROL Visite], [!UICONTROL Visitatori univoci] e così via). In questo caso, la riga [!UICONTROL &quot;Non specificato&quot;] include tutte le [!UICONTROL Visualizzazioni pagina], [!UICONTROL Visite] e [!UICONTROL Visitatori univoci] non associati alle [!DNL Target] attività.

La riga non conterrà alcuna informazione associata a [!DNL Target] (ad esempio, nessun visitatore, visita o impression). Per ulteriori informazioni, consulta [“Non specificato”, “Nessuno,” “Altro,” e “Sconosciuto” nel reporting](https://experienceleague.adobe.com/docs/analytics/technotes/unspecified.html?lang=it) nelle *Note tecniche di Analytics*.

Se scegli una metrica specifica per [!DNL Target] nel report, la riga [!UICONTROL &quot;Non specificato&quot;] non viene visualizzata. L’unico modo per evitare di averla nel rapporto è impostare una chiamata [!DNL Target] su ogni richiesta inviata da quella pagina, che non è comune o necessaria.

## L’incremento stimato nella metrica delle entrate non mostra dati corretti. {#section_35D766E5E4D347C39E15D08AA883FBB0}

I dettagli dell’incremento e dell’affidabilità di Target non sono disponibili in Analytics. Sono, tuttavia, disponibili nei rapporti di Target.

## Le attività non vengono visualizzate nei rapporti di Analytics. {#section_F7001EB4670F4B3497CC7DA60BBDA6D5}

Le attività A4T richiedono che sia stato specificato un server di tracciamento di Analytics. Consulta [Utilizzo di un server di tracciamento di Analytics](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#task_72077BA7E93C4A65A715A18F32228823) per assicurarti che il server di tracciamento di Analytics sia configurato correttamente.

>[!NOTE]
>
>Se utilizzi la versione 0.9.1 (o successiva) di at.js, non devi specificare un server di tracciamento durante la creazione dell’attività. La libreria at.js invia automaticamente i valori del server di tracciamento a [!DNL Target]. Durante la creazione di attività, puoi lasciare vuoto il campo [!UICONTROL Server di tracciamento] nella pagina [!UICONTROL Obiettivi e impostazioni].

## I miei segmenti di Analytics non vengono visualizzati in Target. {#section_DEE87F1557834F448E99381D3D02EEEF}

Assicurati di disporre delle autorizzazioni necessarie prima di iniziare a creare attività A4T:

* Devi appartenere al gruppo di accesso ai servizi web in Adobe Analytics per poter utilizzare Analytics come origine per la generazione di rapporti per Target
* Devi essere membro di uno o più gruppi Experience Cloud che hanno accesso ad Analytics e a Target.
* Verifica che Analytics e Target siano visualizzati nella sezione App marketing del menu di navigazione di sinistra.

## Le metriche per percentuale di mancato recapito, mancato recapito e uscite sembrano positive nei rapporti. {#section_B5C3D56EF0344407AE67ABEB93037F5A}

Queste metriche che sembrano positive nei rapporti sono un problema noto.

Anche se queste metriche sono negative, nei rapporti di Target l’incremento è mostrato come se fossero positive. Ad esempio, anche se si desidera una percentuale di mancato recapito più bassa, la percentuale più elevata viene visualizzata come vincitore con l’incremento più alto. Considera queste metriche e ad altre simili, e se preferisci aumentare o diminuire i numeri, quando prendi decisioni in base ai rapporti.

## La suite di rapporti di cui ho bisogno non viene visualizzata. {#section_BD8F956E41D6475B98B7BF0C74CC387C}

L’elenco delle suite di rapporti visualizzate in [!DNL Target Standard/Premium] corrisponde alle suite di rapporti configurate per [!DNL Analytics] come origine per la generazione di rapporti per [!DNL Target] (A4T). Potresti non visualizzare tutte le suite di rapporti disponibili.

Se utilizzi più origini per la generazione di rapporti, le suite di rapporti devono essere presenti anche nell’origine predefinita impostata in [!DNL Target]. Le suite di rapporti non vengono visualizzate se non sono presenti nell’origine per la generazione di rapporti predefinita.

Se ancora non trovi la suite di rapporti che stai cercando, contatta l&#39;[Assistenza clienti](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) per abilitarla.

## Nei rapporti non trovo la quantità di dati che mi aspettavo. {#section_75002584FA63456D8D9086172925DD8D}

Controlla l’implementazione, in particolare nelle pagine in cui i visitatori possono qualificarsi per le esperienze, e assicurati che gli ID dei dati supplementari corrispondano alle chiamate di [!DNL Target] e [!DNL Analytics].

* **at.js 1.x**: nella chiamata di [!DNL Target], l’ID supplementare è contenuto nel parametro `mboxMCSDID`. Nella chiamata di [!DNL Analytics], l’ID supplementare è contenuto nel parametro `sdid`.
* **at.js 2.x**: nella chiamata [!DNL Target], l’ID supplementare viene restituito nell’intestazione HTTP come valore di `experienceCloud.analytics.supplementalDataId`. Nella chiamata di [!DNL Analytics], l’ID supplementare è contenuto nel parametro `sdid`.

Il modo più semplice per esaminare l’ID supplementare è utilizzare Adobe Experience Platform Debugger.

Se non hai installato il debugger, consulta la pagina di [introduzione ad Adobe Experience Platform Debugger](https://experienceleague.adobe.com/docs/platform-learn/tutorials/data-ingestion/web-sdk/introduction-to-the-experience-platform-debugger.html?lang=it).

![Strumento di debug](/help/main/c-integrating-target-with-mac/a4t/assets/debugger.png)

Se nella chiamata [!DNL Target] non è presente alcun ID di dati supplementare, verifica che il file [!DNL VisitorAPI.js] sia stato caricato prima di [!DNL at.js]. Se nella chiamata di [!DNL Analytics] non è presente alcun ID di dati supplementare, verifica che la chiamata di [!DNL Target] venga attivata prima della chiamata di [!DNL Analytics].

Per ulteriori informazioni, consulta [Implementazione di Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#concept_CE78750AC2A4487D8ACD9369B3EAC85A) o contatta l’[Assistenza clienti](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-c-a4t-troubleshooting-a4t-troubleshooting.md}}
