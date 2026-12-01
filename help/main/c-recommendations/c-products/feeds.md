---
keywords: feed consigli;feed;SAINT;ftp;sftp;csv;classificazioni;classificazioni analytics
description: Scopri come i feed importano le entità in [!DNL Adobe Target] [!DNL Recommendations] utilizzando file CSV, il formato di feed [!DNL Google Product Search] e le classificazioni di prodotto [!DNL Analytics].
title: Come si utilizzano [!UICONTROL feed] in [!DNL Target Recommendations]?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=it#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
feature: Recommendations
role: User, Developer
level: Intermediate, Experienced
exl-id: 7b336a9e-23f4-4b09-9c8f-b9cb68162b1b
TQID: 'https://experienceleague.adobe.com/lXXX8XEXGtt1DDMI63Ck4AbCGDjzkxs60oW2nEnc0Go'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 1a728b8cbedd47b1ecd6f3030d4853b444f5791b
workflow-type: tm+mt
source-wordcount: '2810'
ht-degree: 25%
---
# Feed {#feeds}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come i feed importano le entità in [!DNL Adobe Target Recommendations], quali tipi di origine sono disponibili e come creare e monitorare un feed.

>[!ENDSHADEBOX]

Utilizzare i feed per importare le entità in [!DNL Adobe Target Recommendations]. Le entità possono essere inviate tramite file CSV, il formato di feed [!DNL Google Product Search] e le classificazioni di prodotto [!DNL Adobe Analytics].

## Panoramica sui feed {#concept_D1E9C7347C5D4583AA69B02E79607890}

I feed consentono di trasmettere [entità](/help/main/c-recommendations/c-products/products.md) o di aumentare i dati mbox con informazioni non disponibili nella pagina o per le quali l&#39;invio diretto dalla pagina non è sicuro. Ad esempio, margine, costo merce venduta (Costo merce venduta, COGS) e così via. I feed consentono inoltre di passare informazioni dettagliate sull&#39;elemento in [!DNL Recommendations], ad esempio ID prodotto, categoria, nome, messaggio e altri attributi.

Dal file di classificazioni di prodotto [!DNL Target] o dal file [!DNL Google Product Search] puoi selezionare le colonne che desideri inviare al server [!DNL Recommendations].

Questi dati su ciascun elemento possono quindi essere utilizzati per:

* Visualizza valori nelle progettazioni
* Definire le regole di inclusione dei criteri
* Ordinare gli elementi in diverse raccolte
* Applicare esclusioni ai consigli

Le descrizioni degli elementi possono essere trasmesse in [!DNL Target] tramite feed o mbox. Se [!DNL Target] raccoglie dati utilizzando sia un feed di entità che una mbox, vincono i dati più recenti. Solitamente i dati più recenti provengono da una mbox, in quanto questa viene visualizzata più spesso. Nel raro caso in cui i dati del feed di entità e i dati della mbox vengano inviati contemporaneamente, verranno utilizzati i secondi.

Le entità e gli attributi di entità caricati scadono dopo 61 giorni. Ciò significa che:

* Il feed deve essere eseguito almeno una volta al mese per garantire che il contenuto del catalogo non scada.

* La rimozione di un elemento dal file di feed non ne comporta la rimozione dal catalogo. Per rimuovere l&#39;elemento dal catalogo, eliminarlo manualmente tramite l&#39;interfaccia utente o l&#39;API [!DNL Target]. In alternativa, modificare gli attributi dell&#39;articolo (ad esempio l&#39;inventario) per assicurarsi che l&#39;articolo sia escluso dal corrispettivo.

* Carica il file di feed almeno ogni 60 giorni per evitare un’interruzione delle attività di Consigli. Se un elemento non è incluso in un file di feed (o in un altro metodo di aggiornamento entità) almeno una volta ogni 60 giorni, [!DNL Target] deduce che l&#39;elemento non è più rilevante e lo rimuove dal catalogo.

### Elenco feed

L&#39;elenco dei [!UICONTROL feed] (**[!UICONTROL Consigli]** > **[!UICONTROL feed]**) fornisce informazioni su eventuali feed creati. Contiene le seguenti colonne:

| Colonna | Descrizione |
|---|---|
| **Nome** | Nome del feed specificato durante la creazione. Per modificare il nome di un feed, dovrai modificare il feed stesso. Quando salvi il feed con il nuovo nome, il feed viene aggiornato. |
| **Stato** | Il [stato](/help/main/c-recommendations/c-products/feeds.md#concept_E475986720D1400999868B3DFD14A7A0) corrente del feed. |
| **Tipo** | I tipi includono [Classificazioni CSV](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA), [[!DNL Google Product Feed]](/help/main/c-recommendations/c-products/feeds.md#section_8EFA98B5BC064140B3F74534AA93AFFF) e [Analytics](/help/main/c-recommendations/c-products/feeds.md#section_79E430D2C75443BEBC9AA0916A337E0A). |
| **Elementi** | Visualizza il numero di elementi nel feed. |
| **Pianificazione** | Visualizza la pianificazione di aggiornamento per il feed: **[!UICONTROL Giornaliero]**, **[!UICONTROL Settimanale]**, **[!DNL Every 2 Weeks]** o **[!UICONTROL Mai]**. |
| **Ultimo aggiornamento** | Visualizza la data e l’ora dell’ultimo aggiornamento del feed e il nome della persona che lo ha eseguito. |

* Fai clic sull&#39;icona **[!UICONTROL Personalizza tabella]** ( ![Personalizza tabella icona](/help/main/assets/icons/ColumnSetting.svg) ) per selezionare o deselezionare le colonne da visualizzare.
* Fai clic sull&#39;icona **[!UICONTROL Informazioni]** ( ![Icona Informazioni](/help/main/assets/icons/InfoOutline.svg) ) per visualizzare una scheda con la data dell&#39;ultimo caricamento e l&#39;URL del feed.
* Fai clic sull&#39;icona **[!UICONTROL Altre azioni]** ( ![Icona Altre azioni](/help/main/assets/icons/MoreSmallList.svg) ) per accedere alle azioni seguenti: **[!UICONTROL Disattiva]**, **[!DNL Edit]**, **[!UICONTROL Copia]** e **[!UICONTROL Elimina]**.

## Tipi di Source {#source-types}

Nelle sezioni seguenti vengono descritti i tipi di origine che è possibile utilizzare per inviare entità.

### CSV {#section_65CC1148C7DD448FB213FDF499D35FCA}

È possibile creare un file .csv utilizzando il formato di caricamento CSV proprietario [!DNL Adobe]. Nel file sono contenute informazioni sulla visualizzazione degli attributi riservati e personalizzati per i prodotti. Per caricare attributi specifici nell’implementazione, sostituisci `CustomN` nella riga di intestazione con il nome dell’attributo che desideri utilizzare. Nell’esempio di seguito, `entity.Custom1` è stato sostituito da: `entity.availability`. Successivamente, puoi utilizzare il metodo di caricamento collettivo per caricare il file nel server della funzionalità [!DNL Recommendations].

L&#39;utilizzo del formato .csv presenta i seguenti vantaggi rispetto al formato di feed [!DNL Google]:

* Il formato .csv non richiede mappature di campi.
* Il formato .csv supporta attributi con più valori (vedi l’esempio di seguito).
* Il formato .csv supporta fino a 100 attributi personalizzati. Se ti servono più di 100 attributi personalizzati, puoi specificarne un altro set con un secondo file di feed.

Utilizza il metodo di caricamento in blocco per inviare informazioni di visualizzazione se non hai mbox sulla pagina o se desideri integrare le informazioni di visualizzazione con elementi non disponibili sul sito. Ad esempio, puoi inviare informazioni di inventario non pubblicate sul sito.

Tutti i dati caricati utilizzando il file .csv, il feed di prodotto Google o il feed di classificazione di prodotto [!DNL Analytics] sovrascrivono il valore dell’attributo dell’entità esistente nel database. Se invii informazioni sul prezzo tramite richieste mbox e poi invii diversi valori prezzo nel file, questi valori sovrascrivono quelli impostati con la richiesta mbox. Fa eccezione l’attributo dell’entità `categoryId` dove i valori della categoria vengono aggiunti invece di essere sovrascritti fino al limite di 250 caratteri.

>[!IMPORTANT]
>
>Non racchiudere i valori tra virgolette doppie (&quot;) nel file .csv, a meno che queste non siano intenzionali. Se racchiudi i valori tra virgolette doppie, devi racchiuderli in un altro insieme di virgolette doppie. In caso contrario, il feed dei consigli non verrà caricato correttamente.

Ad esempio, la sintassi seguente non è corretta:

```
"Apples "Bananas" Grapes"",
```

La sintassi corretta è:

```
"Apples ""Bananas"" Grapes""",
```

Non è possibile sovrascrivere un valore esistente con un valore vuoto. Passa un altro valore al suo posto per sovrascrivere il valore esistente. Nel caso di un prezzo di vendita, una soluzione comune è quella di passare un &quot;NULL&quot; effettivo o qualche altro messaggio. Puoi quindi scrivere una regola di modello per escludere gli elementi con tale valore.

Il prodotto è disponibile nell’interfaccia di amministrazione circa due ore dopo il corretto caricamento della relativa entità.

+++ File .csv di esempio

```
## RECSRecommendations Upload File 
## RECS''## RECS'' indicates a Recommendations pre-process header. Please do not remove these lines. 
## RECS 
## RECSUse this file to upload product display information to Recommendations. Each product has its own row. Each line must contain 19 values and if not all are filled a space should be left. 
## RECSThe last 100 columns (entity.custom1 - entity.custom100) are custom. The name 'customN' can be replaced with a custom name such as 'onSale' or 'brand'. 
## RECSIf the products already exist in Recommendations then changes uploaded here will override the data in Recommendations. Any new attributes entered here will be added to the product''s entry in Recommendations. 
## RECSentity.id,entity.name,entity.categoryId,entity.message,entity.thumbnailUrl,entity.value,entity.pageUrl,entity.inventory,entity.margin,entity.last_updated_by,entity.multi_english,entity.availability,entity.tax_country,entity.tax_region,entity.tax_rate,entity.product_type,entity.item_group_id,entity.color,entity.size,entity.brand,entity.gtin 
na3456,RipCurl Watch with Titanium Dial,Watches & Sport,Cutting edge titanium with round case,https://example.com/s7/na3456_Viewer,425,https://example.com/shop/en-us/na3456_RipCurl,24,0.25,csv,"[""New"",""Web"",""Sales"",""[1,2,34,5]""]",in stock,US,CA,9.25,Shop by Category > Watches,dz1,Titanium,44mm,RipCurl,"075380 01050 5" 
na3457,RipCurl Watch with Black Dial,Watches & Sport,Cutting edge matte black with round case,https://example.com/s7/na3457_Viewer,275,https://example.com/shop/en-us/na3457_RipCurl,24,0.27,csv,"[""New"",""Web"",""Sales"",""[1,2,34,5]""]",in stock,US,CA,9.25,Shop by Category > Watches,dz1,Black,44mm,RipCurl,"075340 01060 7"
```

+++

### [!DNL Google] {#section_8EFA98B5BC064140B3F74534AA93AFFF}

>[!NOTE]
>
>Non è necessario inviare i dati a [!DNL Google]. Puoi importare i tuoi dati e pianificare gli aggiornamenti, purché il file utilizzi i nomi di attributo predefiniti di [!DNL Google].

Il tipo di feed [!DNL Google Product Search] utilizza il formato [!DNL Google] anziché il formato CSV proprietario [!DNL Adobe]. È possibile riutilizzare un [!DNL Google Product Feed] esistente per importare i dati di prodotto in [!DNL Recommendations].

[!DNL Recommendations] accetta i file xml, txt e tsv che seguono le specifiche del feed [!DNL Google] e utilizzano gli [attributi definiti da Google](https://support.google.com/merchants/answer/188494?hl=en&topic=2473824&ctx=topic#US). Specificare l&#39;URL o il percorso FTP del feed in modo che il server [!DNL Recommendations] possa recuperare il file e generare il catalogo.

Il server che ospita il feed [!DNL Google] deve consentire il metodo POST.

Considera i seguenti requisiti e limitazioni:

* È ancora necessario un mbox per pagina di prodotto per visualizzare i consigli su tale pagina o tenere traccia delle visualizzazioni del prodotto per gli algoritmi basati sulla visualizzazione.
* I feed [!DNL Google] non supportano più valori per un attributo personalizzato.

Il feed viene eseguito quando lo si salva e lo si attiva, quindi ogni giorno un’ora dopo rispetto al tempo di esecuzione iniziale.

+++ Feed [!DNL Google Product Search] di esempio in formato .xml

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?> 
<feed xmlns="https://www.w3.org/2005/Atom" xmlns:ns2="https://base.google.com/ns/1.0" xmlns:ns3="https://base.google.com/cns/1.0"> 
    <title>Product Feed</title> 
    <link href="https://example.com"/> 
    <updated>2017-12-13T08:45:04.918-08:00</updated> 
    <author> 
        <name>Product Feed Author</name> 
    </author> 
    <id>https://example.com</id> 
    <entry> 
        <title>RipCurl Watch with Titanium Dial</title> 
        <description>Cutting edge Titanium with Round case</description> 
        <ns2:id>na3452</ns2:id> 
        <ns2:link>https://example.com/shop/en-us/na3452_RipCurl</ns2:link> 
        <ns2:availability>in stock</ns2:availability> 
        <ns2:condition>NEW</ns2:condition> 
        <ns2:google_product_category>Watches &amp; Sport</ns2:google_product_category> 
        <ns2:gtin>075380 01050 5</ns2:gtin> 
        <ns2:image_link>https://example.com/s7/na3452_Viewer</ns2:image_link> 
        <ns2:mobile_link>https://m.example.com/s7/na3452_Viewer</ns2:mobile_link> 
        <ns2:mpn>71050</ns2:mpn> 
        <ns2:price>425</ns2:price> 
        <ns2:product_review_average>5.0</ns2:product_review_average> 
        <ns2:product_review_count>30</ns2:product_review_count> 
        <ns2:product_type>Shop by Category > Watches </ns2:product_type> 
        <ns2:brand>RipCurl</ns2:brand> 
        <ns2:sale_price>375</ns2:sale_price> 
        <ns2:tax> 
          <ns2:country>US</ns2:country> 
          <ns2:region>CA</ns2:region> 
          <ns2:rate>9.25</ns2:rate> 
          <ns2:tax_ship>y</ns2:tax_ship> 
        </ns2:tax> 
        <ns2:is_bundle>N</ns2:is_bundle> 
    </entry> 
    <entry> 
        <title>RipCurl Watch with Black Dial</title> 
        <description>Cutting edge matte black with Round case</description> 
        <ns2:id>na3453</ns2:id> 
        <ns2:link>https://example.com/shop/en-us/na3453_RipCurl</ns2:link> 
        <ns2:availability>in stock</ns2:availability> 
        <ns2:condition>NEW</ns2:condition> 
        <ns2:google_product_category>Watches &amp; Sport</ns2:google_product_category> 
        <ns2:gtin>075380 013450 5</ns2:gtin> 
        <ns2:image_link>https://example.com/s7/na3453_Viewer</ns2:image_link> 
        <ns2:mobile_link>https://m.example.com/s7/na3453_Viewer</ns2:mobile_link> 
        <ns2:mpn>71050</ns2:mpn> 
        <ns2:price>275</ns2:price> 
        <ns2:product_review_average>4.8</ns2:product_review_average> 
        <ns2:product_review_count>23</ns2:product_review_count> 
        <ns2:product_type>Shop by Category > Watches </ns2:product_type> 
        <ns2:brand>RipCurl</ns2:brand> 
        <ns2:sale_price>249</ns2:sale_price> 
        <ns2:tax> 
          <ns2:country>US</ns2:country> 
          <ns2:region>CA</ns2:region> 
          <ns2:rate>9.25</ns2:rate> 
          <ns2:tax_ship>y</ns2:tax_ship> 
        </ns2:tax> 
        <ns2:is_bundle>N</ns2:is_bundle> 
    </entry> 
</feed> 
```

+++

+++ Feed [!DNL Google Product Search] di esempio in formato .tsv

```
id    title    description    link    price    condition    availability    image_link    tax    shipping_weight    shipping    google_product_category    product_type    item_group_id    color    size    gender    age_group    pattern    brand    gtin    mpn 
na3454    RipCurl Watch with Titanium Dial    Cutting edge titanium with round case    https://example.com/shop/en-us/na3454_RipCurl    425    new    in stock    https://example.com/s7/na3452_Viewer    US:CA:9.25:y    1.5 oz    US:::0.00 USD    Watches & Sport    Shop by Category > Watches    dz1    Black    44mm    male    adult    Solid    RipCurl    075380 01050 5    DZ1437 
na3455    RipCurl Watch with Black Dial    Cutting edge matte black with round case    https://example.com/shop/en-us/na3455_RipCurl    275    new    in stock    https://example.com/s7/na3452_Viewer    US:CA:9.25:y    1.5 oz    US:::0.00 USD    Watches & Sport    Shop by Category > Watches    dz1    Black    44mm    male    adult    Solid    RipCurl    075340 01060 7    DZ1446
```

+++

### [!DNL Analytics] classificazioni prodotto {#section_79E430D2C75443BEBC9AA0916A337E0A}

La classificazione di prodotto [!DNL Adobe Analytics] è l&#39;unica classificazione disponibile per i consigli. Per ulteriori informazioni su questo file di classificazione, vedere [Informazioni sulle classificazioni](https://experienceleague.adobe.com/docs/analytics/components/classifications/c-classifications.html?lang=it) nella *Guida ai componenti di Analytics*. È possibile che non tutte le informazioni necessarie per i consigli siano disponibili nell’implementazione corrente. Per aggiungere elementi al file delle classificazioni, consulta quindi questa guida utente.

>[!IMPORTANT]
>
>Prima di importare i dati dell&#39;entità in [!DNL Recommendations] utilizzando le classificazioni di prodotto [!DNL Analytics], è opportuno tenere presente che questo non è il metodo preferito.
>
> In particolare, tieni conto dei seguenti aspetti:
>
>* Gli aggiornamenti agli attributi di entità subiscono un ritardo aggiuntivo fino a 24 ore.
>* [!DNL Target] supporta solo **[!UICONTROL classificazioni prodotto]**. Lo SKU del prodotto [!DNL Analytics] deve essere mappato allo stesso livello di [!DNL Recommendations] `entity.id`. Le classificazioni [!DNL Analytics] personalizzate possono essere progettate utilizzando **[!UICONTROL Adobe Consulting Services]**. Per qualsiasi domanda, contatta il tuo Account Manager.

## Creare un feed {#steps}

Crea un feed per inserire le informazioni sui prodotti o i servizi in [!DNL Recommendations].

L&#39;origine determina dove [!DNL Recommendations] recupera i dati dell&#39;entità che genera il catalogo.

1. Dall&#39;interfaccia [!DNL Target], fare clic su **[!UICONTROL Recommendations]** > **[!UICONTROL Feed]** > **[!UICONTROL Create Feed]**.

   ![Crea pagina feed](../assets/feeds_1.png)

1. Specifica un nome descrittivo per il feed.

1. Selezionare un tipo di **[!UICONTROL Source]**.

   * **[!UICONTROL CSV]**
   * **[!UICONTROL Feed prodotto Google]**
   * **[!UICONTROL Classificazioni Analytics]**

   Per informazioni sui tipi di feed **[!UICONTROL CSV]** e **[!UICONTROL Feed prodotto Google]**, vedere [Tipi Source](#source-types). Puoi anche [scaricare una guida ai modelli CSV](/help/main/c-recommendations/c-products/assets/EntityFileUploadTemplate.csv) per formattare correttamente il feed.

   ![Crea pagina feed](../assets/feeds_2.png)

1. (Condizionale) Se hai selezionato **[!UICONTROL CSV]** o **[!UICONTROL Feed prodotto Google]**, specifica il percorso in cui il feed è accessibile.

   * **FTP**: se hai selezionato FTP, indica le informazioni relative al server FTP, le credenziali di accesso, il nome del file e la directory FTP. Per caricamenti più sicuri, puoi utilizzare l’FTP con SSL (FTPS).

     +++ Impostazioni del server FTP supportate

     * FTP e FTPS devono essere impostati per FTP passivo.
     * Per FTPS, configura il server per accettare connessioni FTPS esplicite.
     * È possibile specificare manualmente una porta su cui avviare la connessione (ad esempio, `ftp://ftp.yoursite.com:2121`). Se non specifichi una porta, viene usata la porta FTP o FTPS predefinita.

     +++

   * **SFTP**: immetti il nome host o l&#39;indirizzo IP del server SFTP, la porta (impostazione predefinita: 22), il nome utente, la directory e il nome file. Per l’autenticazione, specifica una password, una chiave privata SSH o entrambe.

     +++ Impostazioni e limitazioni del server SFTP supportate

     * L’autenticazione utilizza una password, una chiave privata SSH o entrambe. È necessario specificarne almeno uno.
     * Il cliente genera e possiede la coppia di chiavi. Installa la chiave pubblica nel file `authorized_keys` dell&#39;utente SFTP, quindi incolla la chiave privata in Target come testo PEM. I tipi di chiave accettati sono RSA, Ed25519 ed ECDSA, in formato PEM (`-----BEGIN RSA PRIVATE KEY-----`), PKCS#8 (`-----BEGIN PRIVATE KEY-----`) o OpenSSH (`-----BEGIN OPENSSH PRIVATE KEY-----`).
     * Le chiavi private protette da passphrase non sono supportate. Impossibile salvare un feed con una di esse.
     * Target memorizza la chiave privata crittografata e non la visualizza più. Per ruotarlo, modifica il feed e immetti il nuovo tasto.
     * Immettere un nome host o un indirizzo IP vuoto, senza il prefisso `sftp://`, la porta o il percorso. Utilizzare il campo Porta per una porta non predefinita.
     * La chiave host del server viene accettata alla prima connessione e non è necessario alcuno scambio di impronte digitali con Adobe.
     * SFTP è disponibile nell’interfaccia di Target e nell’API di Recommendations, ma non nell’interfaccia di amministrazione legacy di Recommendations Classic. Adobe non ospita un endpoint SFTP, utilizza un server ospitato dal cliente.
     * Il server SFTP deve essere raggiungibile da Internet e consentire connessioni in entrata dagli indirizzi di download di Adobe Target.

     +++

   * **URL**: se selezioni **[!UICONTROL URL]**, specifica l&#39;URL.

1. (Condizionale) Se hai selezionato **[!UICONTROL Classificazioni Analytics]**, scegli la suite di rapporti dal relativo elenco a discesa.

1. Fai clic sulla freccia **[!UICONTROL Avanti]** per visualizzare le opzioni **[!UICONTROL Pianifica]** e seleziona un&#39;opzione di aggiornamento:

   * **[!UICONTROL Giornaliero]**
   * **[!UICONTROL Settimanale]**
   * **[!UICONTROL Ogni 2 Settimane]**
   * **[!UICONTROL Mai]**: non pianificare un aggiornamento. Scegli questa opzione se non desideri eseguire il feed.

   ![Crea pagina feed](../assets/feeds_3.png)

1. Specifica l’ora in cui desideri eseguire il feed.

   Questa opzione si basa sul fuso orario utilizzato nel browser. Se desideri utilizzare l’orario di un fuso orario diverso, dovrai calcolarlo in base al tuo fuso orario attuale.

1. Fai clic sulla freccia **[!UICONTROL Successivo]** per visualizzare le opzioni **[!UICONTROL Mappatura]**, quindi specifica come mappare i dati alle definizioni [!DNL Target].

   ![Crea pagina feed](../assets/feeds_4.png)

1. (Facoltativo) Se desideri che il feed appartenga a un ambiente (gruppo di host), seleziona il gruppo di host.

   Per impostazione predefinita, il feed appartiene a tutti i gruppi di host. Gli elementi contenuti in questo feed saranno quindi sempre disponibili, in qualsiasi ambiente. Per ulteriori informazioni, consulta [Host](/help/main/administrating-target/hosts.md#concept_516BB01EBFBD4449AB03940D31AEB66E).

1. Fai clic su **[!UICONTROL Salva]**.

Dopo aver creato o modificato un feed, questo viene eseguito immediatamente e quindi aggiornato in base alle impostazioni. Il feed deve essere sincronizzato, elaborato e indicizzato prima che i relativi dati siano disponibili. L&#39;elaborazione continua anche se chiudi [!DNL Target] e puoi seguire lo stato di avanzamento nell&#39;elenco **[!UICONTROL Feed]** con [stato feed](/help/main/c-recommendations/c-products/feeds.md#status).

Durante l’indicizzazione, i prodotti e le intestazioni dei feed vengono visualizzati prima dei singoli valori, per cui puoi già cercare i prodotti e creare raccolte, esclusioni, progettazioni e attività.

Lo stato &quot;Completato&quot; indica che il file è stato trovato e analizzato correttamente. I dati sono disponibili solo dopo l’indicizzazione, che richiede più tempo per i file di grandi dimensioni. Un errore può essere dovuto a un URL o a informazioni FTP errati, a un file mancante o a un errore di analisi.

## Stati e indicatori dei feed {#concept_E475986720D1400999868B3DFD14A7A0}

Questa sezione descrive i possibili stati dei feed e i relativi indicatori.

### Stati dei feed {#status}

Di seguito sono riportati gli stati possibili per un feed:

| Stato | Descrizione |
|--- |--- |
| **[!UICONTROL Sincronizzazione]** | I dettagli di configurazione dei feed vengono salvati in [!DNL Target]. |
| **[!UICONTROL Sincronizzazione non riuscita]** | Impossibile salvare i dettagli di configurazione dei feed in [!DNL Target]. Riprova. |
| **[!UICONTROL Nessuna esecuzione di feed]** | Hai creato un feed che non è stato pianificato (la frequenza è impostata su Mai). |
| Pianificato per *data e ora* | Il feed non è stato eseguito, ma è pianificato per essere eseguito alla data e all’ora specificate. |
| **[!UICONTROL In attesa di download]** | [!DNL Target] si sta preparando a scaricare il file di feed. |
| **[!UICONTROL Download del file di feed]** | [!DNL Target] sta scaricando il file di feed. |
| **[!UICONTROL Importazione elementi]** | [!DNL Target] sta importando elementi dal file di feed. |
| Feed importato correttamente alle *ora* | [!DNL Target] ha importato il file di feed nel proprio sistema di distribuzione dei contenuti. Le modifiche apportate agli attributi degli elementi sono state inserite nel sistema di distribuzione dei contenuti e presto saranno applicate ai consigli consegnati. Se le modifiche previste non vengono visualizzate, riprovare e aggiornare la pagina contenente i consigli.<br>Note:<ul><li>Se le modifiche apportate agli attributi di un elemento ne determinano l’esclusione dai consigli, tale esclusione viene applicata immediatamente. Se un elemento è stato aggiunto di recente, oppure se a causa delle modifiche apportate agli attributi un elemento non viene più *escluso* dai consigli, questo verrà applicato al successivo aggiornamento dell&#39;algoritmo, che si verifica entro 24 ore.</li><li>Quando viene visualizzato questo stato, è possibile che gli aggiornamenti non siano ancora visibili nell&#39;interfaccia utente di **[!UICONTROL Ricerca nel catalogo]**. In **[!UICONTROL Ricerca nel catalogo]** è elencato uno stato separato che indica l&#39;ultima volta che il catalogo ricercabile è stato aggiornato.</li></ul> |
| Importazione parziale non riuscita | Non tutte le righe del file di feed sono state caricate. Vedere [Importazione parziale non riuscita](#partial-import-failed). |
| **[!UICONTROL Impossibile indicizzare]** | L’operazione di indicizzazione non è riuscita. Riprova. |
| **[!UICONTROL Server non trovato]** | Le posizioni FTP, SFTP o URL non sono valide o altrimenti non raggiungibili. |

#### Importazione parziale non riuscita {#partial-import-failed}

In precedenza, quando non tutte le righe venivano caricate, il feed veniva comunque contrassegnato come completato. Questo dava la falsa impressione che tutte le righe fossero state caricate. Il messaggio ora indica cosa è successo: il feed è contrassegnato come importazione parziale non riuscita invece di riuscita.

Lo scenario seguente mostra il motivo per cui può verificarsi un’importazione di feed parziale:

* Hai caricato un file di feed per l’ambiente di produzione, ad esempio 100 righe.
* Il feed ha eseguito e caricato 80 di queste righe e ha rilasciato 20 righe a causa di formattazione errata, campo che ha superato i caratteri e così via.
* Il feed è stato contrassegnato come riuscito nell’interfaccia utente, dando l’impressione che tutte le 100 righe siano state caricate.
* Alcuni di questi 20 prodotti sono previsti nella consegna di un’attività, ma non si verifica.
* Il feed caricato contiene i dettagli del prodotto per i prodotti in questione, ma non li vedi nel back-end quando esegui una query tramite l’API di entità, che mostra che non si trovano nel back-end.

Per aggiornare un feed (ad esempio, per apportare modifiche alla configurazione del feed o al file di feed), aprilo, apporta le modifiche desiderate e fai clic su **[!UICONTROL Salva]**. Le entità caricate scadono dopo 61 giorni. Consulta la nota in [Panoramica sui feed](#concept_D1E9C7347C5D4583AA69B02E79607890) per informazioni sulla frequenza di caricamento.

### Indicatori di stato dei feed {#section_3C8A236C5CB84C769A9E9E36B8BFABA4}

I seguenti indicatori di stato dei feed vengono visualizzati nella colonna **[!UICONTROL Stato]**:

| Indicatore di stato | Descrizione |
|--- |--- |
| Indicatore di stato verde | Quando l’indicizzazione del feed viene terminata con successo, viene visualizzato un indicatore di stato verde. |
| Indicatore di stato giallo | Quando un feed o l’indice di un feed viene ritardato del 25% rispetto alla sua frequenza, viene visualizzato un indicatore di stato giallo. Ad esempio, viene visualizzato un punto giallo per una serie di feed da eseguire giornalmente se l’indice non è stato completato sei ore dopo l’ora pianificata. Nota: una volta che lo stato del feed è &quot;In attesa della coda indice&quot;, i valori appena aggiornati sono disponibili nell’elaborazione della consegna e dei criteri. |
| Indicatore di stato bianco | Quando un feed non è pianificato, viene visualizzato un indicatore di stato bianco a indicare che il feed non è ancora stato eseguito. |
| Indicatore di stato rosso | Se il feed non riesce a caricare i dati sul server, viene visualizzato un indicatore di stato rosso. |

Prendi in considerazione gli esempi seguenti:

**Esempio 1:**

* Primo giorno: i processi di alimentazione giornalieri sono effettuati alle 9.00 PST.
* Secondo giorno: sono le 15:30 e da ieri alle 09:00 il feed non viene più eseguito.

Lo stato visualizzato sarà giallo, perché l’indice doveva essere eseguito circa 6 ore e 30 minuti fa. 6 ore e 30 minuti + 24 ore rappresentano il 127% della finestra del feed.

**Esempio 2:**

* 1 gennaio: processi di feed mensili alle 9:00 PST.
* 3 febbraio: sono le 10:00 e il feed non è stato eseguito per un mese, un giorno e un’ora fa.

Lo stato visualizzato sarà giallo, perché l’indice doveva essere eseguito circa un giorno e un’ora fa. Anche se questo rappresenta solo l’1,03% delle impostazioni di frequenza [(31 + (1/25))/30 = 1,03%], il ritardo massimo di un giorno è stato superato.

## Video di formazione

I video seguenti contengono ulteriori informazioni sui concetti descritti in questo articolo.

+++ Informazioni sui feed in Recommendations

Questo video contiene le seguenti informazioni:

* Comprendere lo scopo dei feed
* Comprendere il valore dei feed

>[!VIDEO](https://video.tv.adobe.com/v/328597?captions=ita)

+++

+++ Creare un feed

Questo video contiene le seguenti informazioni:

* Impostare un feed
* Quale tipo di feed usare

>[!VIDEO](https://video.tv.adobe.com/v/328596?captions=ita)

+++

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-c-products-feeds.md}}
