---
keywords: feed consigli;stato feed;errore caricamento;verifica connessione;risoluzione dei problemi
description: Scopri come leggere lo stato di un feed, comprendere gli errori di caricamento e correggere gli errori comuni dei feed in [!DNL Adobe Target] [!DNL Recommendations].
title: Stati di feed ed errori di caricamento in [!DNL Target Recommendations]
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=it#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
feature: Recommendations
role: User, Developer
level: Intermediate, Experienced
hide: true
hidefromtoc: true
exl-id: 2068cbdb-da07-4013-94fe-e28d8c1b4d68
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
source-git-commit: ca9a0f01ffff5c8a32c2a9d8d36c18042587c3fa
workflow-type: tm+mt
source-wordcount: '1039'
ht-degree: 4%
---
# Stati dei feed ed errori di caricamento {#feed-statuses}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come leggere lo stato di un feed, comprendere gli errori di caricamento e correggere gli errori comuni dei feed.

>[!ENDSHADEBOX]

Utilizza gli stati e gli indicatori dei feed nell&#39;elenco **[!UICONTROL Feed]** per seguire l&#39;avanzamento di un feed. Per informazioni sulla creazione di un feed, vedere [Feed](/help/main/c-recommendations/c-products/feeds.md).

## Stati dei feed {#status}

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
| **[!UICONTROL Importazione parziale]** | Non tutte le righe del file di feed sono state caricate. Vedi [Scopri perché un feed non è riuscito](#upload-errors). |
| **[!UICONTROL Impossibile indicizzare]** | L’operazione di indicizzazione non è riuscita. Riprova. |
| **[!UICONTROL Server non trovato]** | Le posizioni FTP, SFTP o URL non sono valide o altrimenti non raggiungibili. |

## Scopri perché un feed non è riuscito {#upload-errors}

Quando un feed non riesce a caricare o importare solo alcuni dei suoi elementi, nella colonna **[!UICONTROL Stato]** dell&#39;elenco **[!UICONTROL Feed]** vengono visualizzati **[!UICONTROL Caricamento non riuscito]**, **[!UICONTROL Analisi file non riuscita]** o **[!UICONTROL Importazione parziale]**. Per individuare l&#39;errore, utilizzare una delle opzioni seguenti.

**Opzione 1: aprire i dettagli del feed**

1. Nell&#39;elenco **[!UICONTROL Feed]**, selezionare il feed con stato **[!UICONTROL Caricamento non riuscito]**, **[!UICONTROL Analisi file non riuscita]** o **[!UICONTROL Importazione parziale]**.

   La finestra di dialogo dei dettagli visualizza la data e l’ora dell’ultimo tentativo, il tipo di origine, la posizione del file di feed e il numero di elementi importati rispetto al numero di elementi nel file.

1. Per un feed parzialmente importato, fare clic su **[!UICONTROL Esamina elementi non riusciti]** per visualizzare gli elementi che non sono stati importati e il motivo di ogni errore, con la riga e l&#39;ID entità.

   ![Crea pagina feed](../assets/feeds_7.png)

1. Fai clic su **[!UICONTROL Visualizza cronologia caricamento]** per visualizzare i caricamenti precedenti del feed.

1. Se la tua organizzazione ha accesso a Collaboratore, puoi anche fare clic su **[!UICONTROL Chiedi aiuto al collega]** per ottenere aiuto per correggere l&#39;errore.

   ![Crea pagina feed](../assets/feeds_8.png)

**Opzione 2: aprire la cronologia di caricamento**

1. Nell&#39;elenco **[!UICONTROL Feed]**, fai clic sull&#39;icona **[!UICONTROL Altre azioni]** (![Altre azioni](/help/main/assets/icons/MoreSmallList.svg) ) del feed, quindi seleziona **[!UICONTROL Visualizza cronologia di caricamento]**.

   ![Crea pagina feed](../assets/feeds_5.png)

1. Errore **[!UICONTROL visualizzazione]** di Select durante l&#39;esecuzione, che non è stato in grado di individuare il motivo.

   ![Crea pagina feed](../assets/feeds_6.png)

1. Se la tua organizzazione ha accesso a Collaboratore, puoi anche fare clic su **[!UICONTROL Chiedi aiuto al collega]** per ottenere aiuto per correggere l&#39;errore.

Dopo aver individuato il motivo, fare clic su **[!UICONTROL Modifica feed]**, modificare la configurazione del feed o il file di feed, quindi fare clic su **[!UICONTROL Salva]**.

Per informazioni sulle cause degli errori più comuni, vedere [Risoluzione dei problemi relativi agli errori di caricamento dei feed](#troubleshoot-upload-errors).


## Risoluzione dei problemi di caricamento dei feed {#troubleshoot-upload-errors}

Nella tabella seguente sono elencati gli errori che possono verificarsi quando un feed non riesce a caricare o importare solo alcuni dei suoi elementi e come correggerli.

| Errore | Soluzione |
|---|---|
| **File non trovato (404)** | Nessun file trovato nell&#39;URL del feed. Verificare che il percorso del file sia corretto e che il file esista ancora. |
| **Accesso negato (403)** | Accesso negato al server che ospita il file. Verificare che il file sia accessibile al pubblico o che [!DNL Target] sia autorizzato a scaricarlo. |
| **Autenticazione non riuscita (401 o credenziali)** | [!DNL Target]: impossibile accedere al server che ospita il file. Aggiorna il nome utente e la password del feed. |
| **Server non trovato (DNS)** | Impossibile trovare l&#39;indirizzo del server. Controlla il nome host nell’URL del feed. |
| **Connessione rifiutata o scaduta** | [!DNL Target]: impossibile connettersi al server che ospita il file. Verificare che il server sia online e che accetti le connessioni. |
| **Errore del server clienti** | Errore restituito dal server che ospita il file. Verifica che il server funzioni correttamente. |
| **Download FTP o FTPS non riuscito** | [!DNL Target]: impossibile scaricare il file dal server FTP. Controlla l’host FTP, il percorso del file e le credenziali. |
| **Impossibile recuperare il file** | [!DNL Target]: impossibile recuperare il file. Verifica che l’URL del feed sia corretto e raggiungibile. |
| **Formato file non supportato** | Il formato del file non è supportato. I feed devono essere file CSV o [!DNL Google Product Feed]. |
| **Intestazione mancante o non valida** | Riga di intestazione mancante o incompleta. Assicurarsi che la prima riga contenga tutti i nomi di colonna richiesti. Visualizza il [formato CSV](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA). |
| **Cartella FTP non trovata** | Impossibile trovare la cartella FTP nelle impostazioni del feed. Controlla il percorso della cartella. |
| **Classificazione Analytics non trovata** | [!DNL Target]: impossibile trovare la classificazione [!DNL Analytics] utilizzata dal feed. Controlla la classificazione nelle impostazioni del feed. |
| **Importazione parziale** | Alcune righe sono state ignorate perché non valide, quindi [!DNL Recommendations] potrebbe perdere alcuni elementi. Rivedi gli elementi non riusciti, quindi correggi il file di origine. Visualizza il [formato CSV](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA). |
| **Scaricamento non riuscito** | Si è verificato un errore sul lato [!DNL Adobe] durante il salvataggio del feed. Crea un ticket dell’Assistenza clienti. |
| **Qualsiasi altro errore** | Se la tua organizzazione ha accesso a Collaboratore, fai clic su **[!UICONTROL Chiedi aiuto al collega]** per risolvere l&#39;errore. |

Dopo aver risolto il problema, modificare il feed e utilizzare **[!UICONTROL Verifica connessione]** per confermare che [!DNL Target] può raggiungere il feed, quindi salvarlo.
