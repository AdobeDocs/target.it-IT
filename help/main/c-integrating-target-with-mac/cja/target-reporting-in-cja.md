---
keywords: analisi del percorso di clienti;analisi del percorso di clienti per target;origine per la generazione di rapporti analisi del percorso di clienti;analisi del percorso di clienti come origine per la generazione di rapporti per target;generazione di rapporti target in cja; generazione di rapporti target in Customer Journey Analytics
description: Utilizza il reporting [!DNL Target] in [!DNL Adobe Customer Journey Analytics] per creare attività basate su [!DNL Customer Journey Analytics] metriche di conversione e segmenti di pubblico e utilizza i report [!DNL Customer Journey Analytics] per esaminare i risultati.
title: Cosa è il reporting di [!DNL Target] in [!DNL Adobe Customer Journey Analytics]?
feature: Integrations
role: User, Admin
level: Intermediate, Experienced
exl-id: 67b20bf6-ffbe-4220-9455-cb3886bb9227
TQID: https://experienceleague.adobe.com/bEwtqdwOsXyDbBUdxZKMl3I3LLTgxdxURvXjrfco-WI
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1935'
ht-degree: 20%
---
# Generazione rapporti per [!DNL Target] in [!DNL Adobe Customer Journey Analytics]

L&#39;integrazione tra [Adobe Customer Journey Analytics](https://experienceleague.adobe.com/en/docs/customer-journey-analytics){target=_blank} e [!DNL Target] offre potenti strumenti di analisi che consentono di risparmiare tempo per il programma di ottimizzazione.

I vantaggi principali dell’utilizzo di [!DNL Customer Journey Analytics] come origine di reporting per [!DNL Target] sono:

* Gli addetti al marketing possono applicare dinamicamente le metriche di successo di [!DNL Customer Journey Analytics] ai rapporti delle attività di [!DNL Target] in qualsiasi momento. Non è necessario specificare tutte le impostazioni prima di eseguire l’attività.
* Gli addetti al marketing possono sfruttare le funzionalità di [!DNL Customer Journey Analytics], ad esempio il [pannello Sperimentazione](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-workspace/panels/experimentation){target=_blank}, per analizzare ulteriormente la personalizzazione del sito Web.
* Gli addetti al marketing possono avere un&#39;unica origine per la generazione di rapporti per [!DNL Adobe Journey Optimizer] e [!DNL Target]. Entrambi i prodotti di personalizzazione possono essere collegati a [!DNL Customer Journey Analytics] per una visione più olistica della personalizzazione web.

## Considerazioni

Prima di utilizzare l&#39;integrazione di [!DNL Customer Journey Analytics] e [!DNL Target], considera le seguenti informazioni:

>[!IMPORTANT]
>
>Questa integrazione è diversa da [[!UICONTROL Adobe Analytics for Target]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). I tipi di implementazione e attività supportate sono diversi. Assicurati di aver letto attentamente questo articolo prima di utilizzare questa integrazione per le attività di [!DNL Target].

* Per utilizzare [!DNL Customer Journey Analytics] come origine per la generazione di rapporti per [!DNL Target], sia tu che la tua società dovete avere accesso ad [!DNL Customer Journey Analytics] e a [!DNL Target]. Se hai bisogno di accedere a una delle soluzioni, contatta l’amministratore della tua organizzazione o il rappresentante del tuo account.
* Per creare attività [!DNL Target] con reporting [!DNL Customer Journey Analytics], è necessario avere il ruolo &quot;[!UICONTROL Approvatore]&quot; o &#39;[!UICONTROL Editor]&quot; in [!DNL Target].
  * Se la tua organizzazione dispone di un account [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905), consulta [Specificare ruoli e autorizzazioni](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions) in *Utenti*.
  * Se si dispone di un account [Target Premium](/help/main/c-intro/intro.md#premium), consulta [Ruoli e autorizzazioni](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#roles-permissions) in *Autorizzazioni per gli utenti Enterprise*.

* Essere parte di un ruolo in [!DNL Adobe Experience Platform] per impostare un&#39;attività [!DNL Target] con [!DNL Customer Journey Analytics] come origine per la generazione di rapporti. Per ulteriori informazioni, vedere [Aggiungere un ruolo in [!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/en/docs/platform-learn/getting-started-for-data-architects-and-data-engineers/configure-permissions#add-a-role-in-adobe-experience-platform-requires-a-system-administrator-or-product-admin){target=_blank} in *Configurare le autorizzazioni* nell&#39;esercitazione *Architetto dati e ingegnere.*
* A seconda delle impostazioni, il reporting può essere modificato per attività o a livello di organizzazione. Consulta [Soluzione Reporting Cloud](/help/main/administrating-target/reporting.md#solution) in *Configurare il reporting in Target*.
* Per la generazione dei rapporti, utilizza un’origine o l’altra. Non è possibile raccogliere dati per una singola attività da diverse origini di reporting.
* Quando imposti [!DNL Customer Journey Analytics] come origine di reporting, ti viene richiesto di specificare la sandbox per la generazione dei rapporti. Per le attività A/B con suddivisione manuale del traffico o [!UICONTROL Allocazione automatica], puoi anche selezionare una visualizzazione dati e una metrica [!DNL Customer Journey Analytics] in [!DNL Target]. Queste opzioni di selezione non sono disponibili per le attività [!UICONTROL Targeting esperienza], [!UICONTROL Test multivariato] o [!UICONTROL Consigli]. Durante la configurazione, vengono visualizzate solo le sandbox e le visualizzazioni dati a cui hai accesso.
* Tutte le attività [!DNL Target] esistenti continuano a utilizzare la raccolta dati [!DNL Target] e non sono interessate dall&#39;abilitazione di questa integrazione.
* Per utilizzare questa integrazione, il metodo di implementazione preferito ha [[!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/en/docs/experience-platform){target=_blank} e [!DNL Target] implementati tramite [[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}.

  Se al momento non hai implementato [!DNL Adobe Experience Platform Web SDK], puoi anche creare una [[!DNL Adobe Analytics] connessione di origine](https://experienceleague.adobe.com/en/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics) per inserire i dati in [!DNL Adobe Experience Platform]. Se prevedi di utilizzare questo metodo, devi selezionare una suite di rapporti [!DNL Analytics] insieme alla sandbox [!DNL Adobe Experience Platform] utilizzata con [!DNL Customer Journey Analytics].

  ![Opzione Sandbox nella finestra di dialogo Impostazioni reporting](/help/main/c-integrating-target-with-mac/cja/assets/aep-sandbox.png)

  >[!NOTE]
  >
  >Se si utilizza una connessione di origine [!DNL Adobe Analytics], sono presenti report in [!DNL Adobe Analytics] e [!DNL Customer Journey Analytics]. Tuttavia, a causa di diversi algoritmi tra queste due soluzioni, è improbabile che i risultati corrispondano.

* Per qualsiasi domanda sulla tempistica, vedi [Considerazioni sulla latenza](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-overview/cja-faq#latency){target=_blank} in *Domande frequenti* nella *[!DNL Adobe Customer Analytics]Guida*.

## Tipi di attività supportati {#supported-activities}

I seguenti tipi di attività sono supportati quando si utilizza [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank} o la libreria JavaScript [at.js](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/overview){target=_blank}:

| Tipi di attività | Supportate? | Visualizzazione dati supportata? |
|--- |--- |--- |
| [Attività A/B con suddivisione manuale del traffico](/help/main/c-activities/t-test-ab/test-ab.md) | Sì | Sì |
| [Attività A/B con allocazione automatica](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Sì | Sì |
| [Attività A/B con targeting automatico](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | No | No |
| [Targeting delle esperienze (XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Sì | No |
| [Test multivariato (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Sì | No |
| [Attività di Automated Personalization (AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | No | No |
| [Attività di Consigli](/help/main/c-recommendations/recommendations.md) | Sì | No |

Le attività [!UICONTROL Targeting automatico] e [!UICONTROL Automated Personalization] non supportano ancora [!DNL Customer Journey Analytics] come origine per la generazione di rapporti.

## Creare un’attività che utilizza [!DNL Customer Journey Analytics] come origine di reporting {#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source}

La creazione di un’attività [!DNL Target] che utilizza [!DNL Customer Journey Analytics] come origine di reporting è simile alla configurazione di una normale attività [!DNL Target]. Questo flusso di lavoro si applica a tutti i tipi di attività supportati nella tabella precedente, inclusi i test A/B di [!UICONTROL Allocazione automatica].

>[!TIP]
>
>È inoltre possibile specificare che [!DNL Target] utilizza la creazione di rapporti in [!DNL Customer Journey Analytics] per tutte le attività create nel tuo account (**[!UICONTROL Amministrazione]** > **[!UICONTROL Generazione rapporti]** > **[!UICONTROL Soluzione Experience Cloud per la generazione di rapporti]**). Per ulteriori informazioni, consulta *Soluzione Reporting Cloud* in [Configurare la generazione di rapporti in [!DNL Target]](/help/main/administrating-target/reporting.md#solution).

1. Dall&#39;elenco **[!UICONTROL Attività]**, fai clic su **[!UICONTROL Crea attività]**, quindi seleziona il tipo di attività (in base al [grafico attività supportato sopra](#supported-activities)) e inizia a configurare l&#39;attività.

1. Quando si accede alla pagina **[!UICONTROL Obiettivi e impostazioni]** del flusso di lavoro di creazione attività in tre parti, selezionare **[!DNL Customer Journey Analytics]** come origine per la generazione di rapporti.

   ![Customer Journey Analytics come opzione di origine di reporting](/help/main/c-integrating-target-with-mac/cja/assets/cja-as-reporting-source.png)

   >[!NOTE]
   >
   >Impossibile modificare l’origine di reporting quando l’attività [!DNL Target] è già live.

1. Selezionare la sandbox [!DNL Adobe Experience Platform] che corrisponde ai dati utilizzati per il reporting di [!DNL Customer Journey Analytics]. In questo elenco a discesa sono visualizzate solo le sandbox a cui hai accesso. Se una o più delle sandbox a cui hai accesso non è presente nell’elenco, verifica di avere l’accesso. Contatta l’[Assistenza clienti](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) se i problemi persistono.

   ![Seleziona opzione sandbox](/help/main/c-integrating-target-with-mac/cja/assets/sandbox.png)

1. Per le attività A/B con suddivisione manuale del traffico o [!UICONTROL Allocazione automatica], seleziona una **[!UICONTROL Visualizzazione dati]**. Una visualizzazione dati funziona come una suite di rapporti [!DNL Analytics] per [!DNL Customer Journey Analytics]. Vengono visualizzate solo le visualizzazioni dati nella sandbox selezionata a cui hai accesso.

   La visualizzazione dati è necessaria per le attività [!UICONTROL Allocazione automatica]. È facoltativo per le attività A/B con suddivisione manuale del traffico.

   ➡️ [Ulteriori informazioni sulla visualizzazione dati nella documentazione di Adobe Customer Journey Analytics](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-dataviews/data-views)

1. Specifica la metrica di obiettivo. Scegliere una delle opzioni seguenti:

   * **[!UICONTROL Conversione]**: scegli l&#39;azione che il pubblico deve intraprendere per indicare che l&#39;obiettivo è stato raggiunto. [Ulteriori informazioni sulle metriche di successo](/help/main/c-activities/r-success-metrics/success-metrics.md).

   * **[!UICONTROL Usa una metrica di Customer Journey Analytics]**: disponibile solo per attività A/B con suddivisione manuale del traffico o [!UICONTROL Allocazione automatica]. Scegliere una metrica [!DNL Customer Journey Analytics] o una metrica calcolata dalla visualizzazione dati selezionata. Questa metrica funge da criterio di ottimizzazione. Il modello viene eseguito sui dati [!DNL Customer Journey Analytics] e aggiorna i dati sulle prestazioni con la stessa frequenza utilizzata per il reporting [!DNL Customer Journey Analytics].

     La metrica è obbligatoria per le attività [!UICONTROL Allocazione automatica]. È facoltativo per le attività A/B con suddivisione manuale del traffico. Se scegli una metrica, devi selezionare anche una visualizzazione dati.

   ![Utilizza un’opzione di metrica di Customer Journey Analytics in Metrica per obiettivo](/help/main/c-integrating-target-with-mac/cja/assets/goal-metric.png)

1. Fai clic su **[!UICONTROL Salva e chiudi]**.

## Configurare una connessione a [!DNL Customer Journey Analytics]

Dopo aver creato l&#39;attività [!DNL Target], configurare [!DNL Customer Journey Analytics] per estrarre i dati per il reporting. La configurazione segue il flusso di lavoro di connessione standard [!DNL Customer Journey Analytics]. Se hai già configurato una connessione, puoi usare quella esistente e passare a [Configura visualizzazioni dati](#set-up-data-views).

1. In [!DNL Customer Journey Analytics], vai a **[!UICONTROL Gestione dati]** > **[!UICONTROL Connessioni]**, quindi fai clic su **[!UICONTROL Crea una nuova connessione]**.

   ![Crea nuovo collegamento connessione in [!DNL Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/assets/create-connection.png)

1. Configura la [connessione e le impostazioni dei dati](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-connections/overview){target=_blank} con le informazioni corrette, inclusa la stessa sandbox [!DNL Adobe Experience Platform] selezionata per l&#39;attività.
1. Aggiungi il set di dati evento utilizzato durante la configurazione dello stream di dati.
1. Aggiungi il set di dati di ricerca **[!UICONTROL Adobe Target Classification Events]**, quindi fai clic su **[!UICONTROL Next]**.

   ![Finestra di dialogo Aggiungi set di dati in Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/add-datasets.png)

1. Configura il set di dati evento.

   Per ulteriori informazioni, vedere [Aggiungere e configurare i set di dati](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-connections/create-connection#add-dataset){target=_blank} in *Creare una connessione* nella Guida di *[!DNL Adobe Customer Journey Analytics]*.

1. Configura il set di dati di ricerca con il campo [!UICONTROL Chiave] come &quot;chiave&quot; e il campo chiave [!UICONTROL Corrispondente] con il seguente percorso:

   ```
   _experience.decisioning.propositions.scopeDetails.correlationID
   ```

   ![Finestra di dialogo dell’evento Classificazioni di Adobe Target in Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/classifications-events.png)

1. Fai clic su **[!UICONTROL Aggiungi set di dati]**, quindi fai clic su **[!UICONTROL Salva]** nella schermata successiva per completare la connessione.

## Impostare le visualizzazioni dati {#set-up-data-views}

Configurare una visualizzazione dati in [!DNL Customer Journey Analytics] che punti alla connessione creata. Una visualizzazione dati garantisce che i dati della connessione possano essere utilizzati correttamente per l&#39;analisi e per il pannello [!UICONTROL Sperimentazione].

1. Configura la visualizzazione dati e accertati che punti alla connessione creata in precedenza.

   Per ulteriori informazioni, vedere [Creare o modificare una visualizzazione dati](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-dataviews/create-dataview){target=_blank} nella Guida di *[!DNL Adobe Customer Journey Analytics]*.

1. Per visualizzare correttamente i dati di [!DNL Target] in [!DNL Customer Journey Analytics], aggiungi i seguenti campi del set di dati di ricerca come dimensioni (incluso [!UICONTROL Experience ID] e [!UICONTROL Activity ID]):

   * [!UICONTROL Nome esperienza]
   * [!UICONTROL ID esperienza]
   * [!UICONTROL Nome attività]
   * [!UICONTROL ID attività]

   ![Opzioni per nomi e ID in Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/names-and-ids.png){width="600" zoomable="yes"}

1. Per garantire che [!DNL Customer Journey Analytics] attribuisca le metriche all&#39;esperienza [!DNL Target] corretta nel percorso di visitatori, configura la persistenza per le dimensioni [!UICONTROL Nome attività] e [!UICONTROL ID attività].

   Senza la persistenza configurata, [!DNL Customer Journey Analytics] collega solo le metriche che si verificano sullo stesso evento dell&#39;esperienza [!DNL Target]. Ad esempio, se un visitatore visualizza un’esperienza Target sulla pagina home, la metrica di ricavo del visitatore derivante da un acquisto effettuato in una pagina successiva non viene attribuita all’attività Target.

   Per ulteriori informazioni sulla persistenza, consulta la [documentazione di Adobe Customer Journey Analytics](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}.

1. Per utilizzare le dimensioni [!DNL Target] nel pannello [!UICONTROL Sperimentazione], imposta le seguenti etichette di contesto:

   * Per [!UICONTROL Nome attività], utilizzare &quot;Sperimentazione&quot;.
   * [!UICONTROL Nome esperienza], utilizza &quot;Variante sperimentazione&quot;.

   ![Etichette di contesto nel pannello Sperimentazione](/help/main/c-integrating-target-with-mac/cja/assets/context-labels.png){width="600" zoomable="yes"}

1. Termina la configurazione di altri campi, quindi al termine fai clic su **[!UICONTROL Salva e continua]**.

## Crea e visualizza i report attività in [!DNL Customer Journey Analytics]

>[!BEGINSHADEBOX]

Questa integrazione è diversa da [!UICONTROL Adobe Analytics for Target] (A4T).

* L&#39;integrazione di [!DNL Target]/[!DNL Customer Journey Analytics] non include un rapporto predefinito come A4T. I report attività devono essere generati in [!DNL Customer Journey Analytics].

* Se [!UICONTROL Utilizza una metrica di CJA] come metrica di obiettivo dell&#39;attività è selezionata, questa opzione offre flessibilità quando è necessario definire metriche di successo specifiche. La metrica di successo viene selezionata durante la configurazione del pannello [!UICONTROL Sperimentazione]. Incremento e affidabilità vengono calcolati dalla metrica CJA selezionata.

>[!ENDSHADEBOX]

Dopo che l&#39;attività è attiva e hai completato la connessione e la configurazione della visualizzazione dati, i dati di reporting sono disponibili in [!DNL Customer Journey Analytics]. Dalla scheda **[!UICONTROL Report]** dell&#39;attività in [!DNL Target], utilizzare **[!UICONTROL Visualizza in Customer Journey Analytics]** per aprire [!DNL Customer Journey Analytics] per l&#39;analisi. Attualmente, questo collegamento ti reindirizza alla pagina di destinazione principale [!DNL Customer Journey Analytics].

![Collegamento per la generazione di rapporti di CJA](/help/main/c-integrating-target-with-mac/cja/assets/report-link.png)

1. In [!DNL Customer Journey Analytics], crea un pannello Sperimentazione, quindi seleziona l&#39;attività dal menu a discesa **[!UICONTROL Esperimento]**.

   Per ulteriori informazioni, consulta la documentazione del [pannello Sperimentazione](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-workspace/panels/experimentation?lang=en#use){target=_blank}.

   ![Pannello Sperimentazione in Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/experimentation-panel.png)

   >[!IMPORTANT]
   >
   >Se l&#39;attività non viene visualizzata nell&#39;elenco a discesa [!UICONTROL Esperimento], verificare che sia selezionata la visualizzazione dati corretta e che le dimensioni [!DNL Target] includano le etichette di contesto richieste (vedere il passaggio 3 in [Configurare le visualizzazioni dati](https://experienceleague.adobe.com/en/docs/target/using/integrate/cja/target-reporting-in-cja#set-up-data-views){target=_blank}).

1. Fai clic su **[!UICONTROL Genera]**.

   Il pannello [!UICONTROL Sperimentazione] restituisce un set completo di dati e visualizzazioni per consentirti di comprendere meglio le prestazioni degli esperimenti. Per ulteriori informazioni, vedere [[!UICONTROL Output pannello]](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-workspace/panels/experimentation#panel-output){target=_blank} in *Pannello sperimentazioni* nella guida di *[!DNL Customer Journey Analytics]*.

   ![Sperimentazione](/help/main/c-integrating-target-with-mac/cja/assets/experimentation.png)

Se il pannello [!UICONTROL Sperimentazione] mostra 0 per le colonne della metrica di successo [!UICONTROL Conversione], [!UICONTROL Incremento] e [!UICONTROL Affidabilità], la metrica di successo potrebbe non verificarsi nello stesso evento dell&#39;attività [!DNL Target]. Verifica se [persistenza](#set-up-data-views) è abilitato per le dimensioni [!DNL Target] e se è appropriato per il tuo caso d&#39;uso. Per ulteriori informazioni, vedere [Persistenza](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-cja-target-reporting-in-cja.md}}
