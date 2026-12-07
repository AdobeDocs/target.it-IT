---
keywords: customer relationship management;customer record service;crs;crm;mbox3rdpartyid;attributi cliente;targeting;csv;crm;adobe experience cloud persone
description: Scopri come utilizzare i dati dei clienti aziendali da un database di gestione delle relazioni con i clienti (CRM) per il targeting dei contenuti in [!DNL Adobe Target].
title: Cosa sono gli attributi del cliente e come li utilizzo?
feature: Audiences
role: User, Admin, Developer
level: Intermediate, Experienced
exl-id: 4a36230a-ae86-42a2-b6fe-60e7ab45e1a8
TQID: https://experienceleague.adobe.com/Ahg5FSw4ugzcnpccVs6s5r5JMe37Oet4lEbC8CS21u4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 14%
---
# Attributi del cliente {#customer-attributes}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come utilizzare i dati dei clienti aziendali da un database di gestione delle relazioni con i clienti (CRM) per il targeting dei contenuti in [!DNL Adobe Target] e come risolvere i problemi più frequenti.

>[!ENDSHADEBOX]

I dati dei clienti aziendali provenienti dai database CRM (Customer Relationship Management) possono essere utilizzati per il targeting del contenuto in [!DNL Adobe Target] utilizzando il servizio Attributi cliente.

I dati dei clienti aziendali raccolti tramite più origini e memorizzati all&#39;interno dei database CRM possono essere utilizzati in [!DNL Target] per fornire in modo strategico il contenuto più pertinente ai clienti, specificatamente concentrandosi sui clienti fidelizzati. Audiences e Attributi del cliente riuniscono la raccolta e l’analisi dei dati con test e ottimizzazione, rendendo immediatamente fruibili i dati e le informazioni.

## Funzionamento degli attributi del cliente {#overview}

Il servizio [Attributi del cliente](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/attributes.html?lang=it) fa parte di [!DNL Adobe Experience Cloud] e fornisce alle aziende uno strumento per inviare i dati dei clienti alla piattaforma [!DNL Experience Cloud].

I dati inseriti nell&#39;[!DNL Experience Cloud] sono disponibili per tutti i flussi di lavoro di [!DNL Experience Cloud]. [!DNL Target] utilizza questi dati per il targeting dei clienti fidelizzati in base agli attributi. [!DNL Adobe Analytics] utilizza questi attributi che possono essere utilizzati per l&#39;analisi e la segmentazione.

![esempio crs](/help/main/c-target/c-visitor-profile/assets/crs.png)

## Prima di iniziare {#before-you-begin}

Quando si lavora con gli attributi del cliente e [!DNL Target], prendere in considerazione le informazioni seguenti.

### Prerequisiti e caricamenti {#prerequisites-uploads}

* Prima di utilizzare il servizio **[!UICONTROL Attributi del cliente]** è necessario soddisfare alcuni requisiti preliminari. Per ulteriori informazioni, vedere [Attributi del cliente](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/attributes.html?lang=it#section_BD38693AFBF34926BA28E964963B4EA0).
* Tieni presente le limitazioni relative al caricamento di file, come documentato in [File di dati e origini degli attributi del cliente](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=it). Best practice:

  * Carica singoli file di grandi dimensioni (entro i [limiti specificati](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=it)). I singoli file di grandi dimensioni sono preferiti rispetto a più file di piccole dimensioni.
  * Se il caricamento deve essere suddiviso in più file, assicurati che ogni file di un batch sia elaborato completamente prima di inviare il file successivo del batch.

### Disponibilità dei dati {#data-availability}

* [!DNL Adobe] non garantisce che il 100% dei dati dell&#39;attributo del cliente (profilo visitatore) provenienti dai database di gestione delle relazioni con i clienti sia integrato in [!DNL Experience Cloud] e sia quindi disponibile per l&#39;utilizzo per il targeting in [!DNL Target]. Nella progettazione corrente, esiste la possibilità che una piccola percentuale di dati (fino allo 0,1% dei batch di produzione di grandi dimensioni) potrebbe non essere integrata.
* La durata dei dati Attributi del cliente importati da [!DNL Experience Cloud] in [!DNL Target] dipende dalla durata del profilo del visitatore, che è di 14 giorni per impostazione predefinita. Per ulteriori informazioni, consulta [Durata del profilo del visitatore](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md#visitor-profile-lifetime).

### Identificazione visitatore {#visitor-identification}

* Se i parametri `vst.*` sono l&#39;unica cosa che identifica il visitatore, il profilo &quot;autenticato&quot; esistente non viene recuperato finché `authState` è nello stato NON AUTENTICATO (0). Il profilo entra in gioco solo se `authState` viene modificato in AUTENTICATO (1).

  Ad esempio, se il parametro `vst.myDataSource.id` viene utilizzato per identificare il visitatore (dove `myDataSource` è l&#39;alias dell&#39;origine dati) e non esiste alcun ID MCID o di terze parti, l&#39;utilizzo del parametro `vst.myDataSource.authState=0` non recupera il profilo che potrebbe essere stato creato tramite un&#39;importazione di attributi del cliente. Se il comportamento desiderato è quello di recuperare il profilo autenticato, il valore di `vst.myDataSource.authState` deve essere 1 (AUTENTICATO).

* Impossibile inviare i seguenti caratteri in `mbox3rdPartyID`: segno più (+) e barra (/).

## Usa dati CRM in [!DNL Target] {#use-crm-data}

Utilizzare i dati CRM in [!DNL Target] caricando un file di dati del cliente nel servizio [!DNL Customer Attributes] e sottoscrivendo [!DNL Target] agli attributi.

Completa i passaggi seguenti per utilizzare i dati CRM in [!DNL Target], come illustrato di seguito:

![flusso di lavoro crm](/help/main/c-target/c-visitor-profile/assets/crm_workflow.png)

Le istruzioni dettagliate per il completamento di ciascuna delle seguenti attività sono disponibili in [Creare un&#39;origine attributo del cliente e caricare il file di dati](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/t-crs-usecase.html?lang=it).

1. In [!DNL Experience Cloud], fai clic sull&#39;icona del menu ( ![icona del menu](/help/main/c-target/c-visitor-profile/assets/menu-icon.png) ), quindi fai clic su **[!UICONTROL Attributi del cliente]**.

   ![Persone](/help/main/c-target/c-visitor-profile/assets/people.png)

1. Creazione di un file di dati.

   Esporta i dati dei clienti dal CRM in formato CSV per creare un file .csv. In alternativa, puoi creare un file zip o gzip per il caricamento. Assicurati che la prima riga del file CSV sia l’intestazione e che tutte le righe (dati cliente) abbiano lo stesso numero di voci.

   Nell&#39;illustrazione seguente viene illustrato un esempio di file di dati di un cliente aziendale:

   ![esempio crs](/help/main/c-target/c-visitor-profile/assets/CRS_sample.png)

   La figura seguente mostra un esempio di file .csv di un cliente aziendale:

   ![esempio csv](/help/main/c-target/c-visitor-profile/assets/CRS_CSV_sample.png)

1. Creazione di una sorgente attributo e caricamento del file di dati.

   Specificare un nome e una descrizione dell&#39;origine dati e l&#39;ID alias. L&#39;ID alias è un ID univoco da utilizzare nel codice attributo cliente in `VisitorAPI.js`.

   >[!IMPORTANT]
   >
   >Il nome dell’origine dati e il nome dell’attributo non possono contenere un punto.

   Il file di dati deve essere conforme ai requisiti di caricamento del file e non deve superare i 100 MB. Se il file è troppo grande o i dati devono essere caricati su base periodica, i file possono essere caricati tramite FTP.

   * **HTTPS:** Trascina il file di dati .csv o fai clic su **[!UICONTROL Sfoglia]** per caricarlo dal file system.
   * **FTP:** Fai clic sul collegamento FTP per [caricare il file tramite FTP](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-upload-attributes-ftp.html?lang=it). Innanzitutto, specifica una password per il server FTP fornito da Adobe. Specifica la password, quindi fai clic su **[!UICONTROL Fine]**.

   Quindi trasferisci il file CSV, ZIP o GZIP al server FTP. Dopo il trasferimento di questo file, creare un file con lo stesso nome e un&#39;estensione `.fin`. Trasferisci questo file vuoto al server. Questo indica la fine del trasferimento e [!DNL Experience Cloud] inizia a elaborare il file di dati.

1. Convalida dello schema.

   Il processo di convalida consente di mappare i nomi visualizzati e le descrizioni agli attributi caricati (stringhe, interi, numeri e così via). Mappare ogni attributo al tipo di dati, al nome visualizzato e alla descrizione corretti.

   Fai clic su **[!UICONTROL Salva]** al termine della convalida dello schema. Il tempo di upload dei file varia a seconda delle dimensioni.

   ![Convalida schema](/help/main/c-target/c-visitor-profile/assets/SchemaValidate.png)

1. Configurazione delle sottoscrizioni e attivazione dell&#39;origine attributo.

   Fai clic su **[!UICONTROL Aggiungi sottoscrizione]**, quindi seleziona la soluzione per sottoscrivere questi attributi. [Configura sottoscrizioni](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/subscription.html?lang=it) imposta il flusso di dati tra [!DNL Experience Cloud] e le soluzioni. Attivando l&#39;origine attributo consenti la trasmissione dei dati alle soluzioni sottoscritte. I record cliente che sono stati caricati vengono associati ai segnali ID in entrata provenienti dal sito web o dall’applicazione. Per i limiti applicabili a questo passaggio, vedi [Limiti](#limits).

### Limiti {#limits}

Tieni presente le seguenti limitazioni durante il caricamento dei file di dati e l’abbonamento agli attributi:

| Limite | Valore |
| --- | --- |
| Dimensione massima del file per ogni caricamento tramite il metodo HTTP | 100 MB |
| Dimensione massima del file per ogni caricamento tramite il metodo FTP | 4 GB |
| Numero di attributi ammessi per la sottoscrizione | 5 per [!DNL Target Standard] e 200 per [!DNL Target Premium] |

## Usa attributi cliente in [!DNL Target] {#use-in-target}

Gli attributi del cliente possono essere utilizzati in [!DNL Target] nei modi seguenti.

### Creare tipi di pubblico di targeting {#targeting-audiences}

In [!DNL Target], seleziona un attributo del cliente dalla sezione **[!UICONTROL Profilo visitatore]** al momento della creazione di un pubblico. Tutti gli attributi del cliente hanno il prefisso &lt; data_source_name > nell’elenco. Per creare di tipi di pubblico combina questi attributi con altri attributi di dati.

![Pubblico di Target](/help/main/c-target/c-visitor-profile/assets/TargetAudience.png)

### Creare script di profilo utilizzando i token {#profile-scripts}

È possibile fare riferimento agli attributi del cliente negli script di profilo utilizzando il formato `crs.get('<Datasource Name>.<Attribute name>')`.

Questo script di profilo può essere utilizzato direttamente nelle offerte per la consegna degli attributi che appartengono al visitatore corrente.

### Utilizzare mbox3rdPartyID nel sito Web {#mbox3rdpartyid}

Per una corretta implementazione, passa `mbox3rdPartyId` come parametro alla mbox globale all&#39;interno del metodo `targetPageParams()`. Il valore di `mbox3rdPartyId` deve essere impostato sull&#39;ID cliente presente nel file di dati CSV.

```javascript
<script type="text/javascript">
            function targetPageParams() {
               return 'mbox3rdPartyId=2000578';
            }
</script>
```

### Utilizzare il servizio Experience Cloud ID {#experience-cloud-id}

Se utilizzi il servizio Experience Cloud ID, è necessario impostare un ID cliente e uno stato di autenticazione per utilizzare gli attributi del cliente nel targeting. Per ulteriori informazioni, consulta [ID cliente e stato di autenticazione](https://experienceleague.adobe.com/docs/id-service/using/reference/authenticated-state.html?lang=it).

Per ulteriori informazioni sull&#39;utilizzo degli attributi del cliente in [!DNL Target], vedere [Creare e caricare i dati degli attributi del cliente](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-crs-usecase.html?lang=it).

## Problemi incontrati di frequente {#issues}

Durante l&#39;utilizzo degli attributi del cliente e di [!DNL Target] potrebbero verificarsi i seguenti problemi.

| Problema | Dettagli |
| --- | --- |
| Gli attributi del cliente vengono rimossi perché il profilo è troppo grande | Non esiste alcun limite di caratteri per un particolare campo nel profilo dell’utente, ma se il profilo supera i 64 K, viene troncato rimuovendo gli attributi più vecchi fino a quando il profilo non è di nuovo inferiore a 64 K. |
| Attributi non elencati nella libreria Pubblico in [!DNL Target], anche dopo alcuni giorni | Questo è di solito un problema di connessione della pipeline. Per risolvere questo problema, chiedi al team Attributi del cliente di ripubblicare il feed. |
| La consegna non funziona in base all&#39;attributo | Il profilo non è stato ancora aggiornato alla versione più recente. Per risolvere questo problema, chiedi al team Attributi del cliente di ripubblicare il feed. |
| Problemi di implementazione | L&#39;ID visitatore non è stato passato correttamente (l&#39;ID è stato passato in `mboxMCGVID` invece di `setCustomerId`) oppure l&#39;ID visitatore è stato passato correttamente ma lo stato di autenticazione non è stato impostato su Autenticato oppure `mbox3rdPartyId` non è stato passato correttamente. |
| `mboxUpdate` non eseguito correttamente | `mboxUpdate` non eseguito correttamente con `mbox3rdPartyId`. |
| Gli attributi del cliente non vengono importati in [!DNL Target] | Se non è possibile trovare i dati Attributi del cliente in [!DNL Target], accertati che l&#39;importazione sia avvenuta negli ultimi *x* giorni, dove *x* è il valore [!DNL Target] [Durata profilo visitatore](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md) (14 giorni per impostazione predefinita). |

## Video di formazione {#training-video}

+++ Caricare dati offline utilizzando gli attributi del cliente

In questo video viene illustrato come importare dati CRM offline, da help desk, punti vendita e altri dati di marketing nel servizio [!DNL Customer Attributes] e associarli ai visitatori utilizzando i loro ID noti.

>[!VIDEO](https://video.tv.adobe.com/v/17802t1/)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-working-with-customer-attributes.md}}
