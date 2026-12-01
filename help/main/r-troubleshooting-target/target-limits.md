---
keywords: limite di caratteri;parametri mbox;api di distribuzione in batch;parametri di profilo;limiti;profili incorporati;numero massimo;limite;vincolo;carattere;best practice;orderid;orderTotal;mbox3rdPartyID;categoria;categoryID;risoluzione dei problemi
description: Visualizzare un elenco dei limiti dei caratteri e di altri limiti che influiscono sulle attività e su altri elementi in [!DNL Adobe Target].
title: Quali sono i vari caratteri, dimensioni e altri limiti in [!DNL Adobe Target]?
feature: Troubleshooting
role: Admin, Developer
level: Intermediate
mini-toc-levels: 3
exl-id: b318ab16-1382-4f3a-8764-064adf384d6b
TQID: 'https://experienceleague.adobe.com/C9NXf7sgqNPwX-vH5VmU-GhJApj-tHzQcf7t7w-P8i4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: b1d5cd6a-4ed3-43f6-9a52-2721acea1129
    internal-label: Troubleshooting
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 78675558699fbebbce7e203beabc4e97da6e2d0b
workflow-type: tm+mt
source-wordcount: '1772'
ht-degree: 73%
---
# Limiti

Limiti dei caratteri e altri limiti (dimensioni dell’offerta, pubblico, profili, valori, parametri, ecc.) che influenzano le attività e altri elementi in [!DNL Adobe Target].

>[!NOTE]
>
>I limiti elencati di seguito devono essere considerati come limiti “rigorosi”, a meno che non sia indicato “consigliato”.
>
>Quando si raggiungono i superano i limiti indicati come “consigliati”, si può verificare un deterioramento delle prestazioni. Un rallentamento nei tempi di caricamento dell’interfaccia può essere anche dovuto ad attività molto complesse, ad esempio se un’attività contiene molti tipi di pubblico, obiettivi ed esperienze.
>
>Le attività molto complesse dovrebbero essere esaminate con consulenza [!DNL Adobe] e testate in un ambiente limitato prima di essere rilasciate in un ambiente di produzione.

## Attività

### Nomi di attività

* **Limite**: 250 caratteri.

### Numero di attività per account

* **Limite consigliato**: 10.000 attività live attive.

* **Limite consigliato**: 10.000 attività salvate (e non terminate) primarie.

## Chiamate API di Target

* **Limite**: 50 chiamate al minuto per le API di amministrazione, reporting e aggiornamento in blocco dei profili. Questo limite non si applica alle API di aggiornamento di Consegna e profilo singolo.

  Se effettui più di 50 chiamate API al minuto, [!DNL Target] restituisce un messaggio di errore “503 HTTP status”.

## Tipi di pubblico

### Nomi di pubblico

* **Limite**: 255 caratteri.

### Tipi di pubblico riutilizzabili per account

* **Limite consigliato**: 20,000 tipi di pubblico.

### Numero di tipi di pubblico per mbox, metrica ed esperienza

* **Limite**: 50 tipi di pubblico

## Parametro categoryId

* **Limite**: 256 caratteri.

## Consegna dei contenuti {#content-delivery}

* **Limite**: 100 richieste simultanee[!DNL Target] di consegna contenuti per sessione utente.

  Se un cliente supera le 100 richieste simultanee di consegna contenuti [!DNL Target] per una determinata sessione utente, tutte le richieste successive nella stessa sessione utente vengono bloccate. Due o più richieste sono considerate simultanee se vengono tutte inviate al server [!DNL Target] prima che venga ricevuta la risposta per una di esse. [!DNL Target] elabora in sequenza le richieste simultanee per la stessa sessione.

  * **Comportamento di errore**:

    * API di consegna e Batch Mbox v2:
      * Codice di errore: HTTP 420 - Troppe richieste
      * Messaggio di errore: “Troppe richieste con lo stesso ID sessione”

    * API mbox legacy:
      * Contenuto predefinito con commento “Troppe richieste con lo stesso ID sessione”

    * at.js:
      * Contenuto predefinito visualizzato

* **Limite**: 50 mbox per [!DNL Target] richiesta mbox batch di consegna contenuto.

  Il superamento di 50 mbox per richiesta mbox batch di consegna contenuti [!DNL Target] genera un codice di errore di risposta `HTTP 400` con il messaggio di errore `size must be between 0 and 50`.

  Le richieste Batch Mbox vengono elaborate in sequenza, aumentando il tempo di risposta complessivo con ogni iterazione. Più mbox nella richiesta batch, più latenza di risposta è prevista e quindi possibili timeout. Se il rendering dell’esperienza è bloccato su queste richieste batch ad alta latenza, la latenza potrebbe ridurre l’esperienza utente in attesa del rendering delle esperienze.

* **Limite**: dimensioni del corpo del POST HTTP di 60 MB per [!DNL Target] richieste di consegna contenuto.

  Se si superano i 60 MB sulla dimensione del corpo del POST HTTP di una richiesta di distribuzione di contenuti [!DNL Target], viene restituito un codice di errore di risposta `HTTP 413 Request Entity Too Large`.

* **Limite consigliato**: 50 notifiche per [!DNL Target] richiesta batch di consegna.

  È probabile che il superamento delle 50 notifiche per richiesta batch di consegna [!DNL Target] determini un aumento della latenza di risposta e timeout.

  Le richieste di notifica batch vengono elaborate in sequenza, aumentando il tempo di risposta complessivo con ogni iterazione. Maggiore è il numero di notifiche nella richiesta batch, maggiore è la latenza di risposta prevista e quindi possibili timeout. Alcuni clienti possono accettare una latenza aggiuntiva nelle richieste di notifica in batch, ma tieni presente che i timeout e gli eventuali nuovi tentativi successivi potrebbero causare una latenza ancora maggiore.

## Attributi del cliente

### Nomi di attributi cliente

* **Limite**: 250 caratteri tramite feed o API.

### ID alias di attributo cliente

* **Limite**: 50 caratteri.

### Attributi del cliente, caricamento

* **Dimensione massima del file per ogni caricamento tramite il metodo HTTP**: 100 MB.
* **Dimensione massima del file per ogni caricamento tramite il metodo FTP**: 4 GB.
* **Numero di attributi ammessi per la sottoscrizione**: 5 per [!DNL Target Standard] e 200 per [!DNL Target Premium].

## Entità

### Numero di entità

* Il numero massimo di entità a cui puoi fare riferimento in una progettazione, tramite codifica fissa o cicli, è 99.
* Per prestazioni ottimali, si consiglia di mantenere il catalogo entro il limite di un milione di elementi per ambiente e di dieci milioni di elementi per tutti gli ambienti.
* Il limite massimo è di dieci milioni di elementi per ambiente e 100 milioni di elementi per tutti gli ambienti. Se hai tra un milione e dieci milioni di elementi per ambiente, le prestazioni dell&#39;interfaccia utente di [!UICONTROL Ricerca nel catalogo] ne risentono. Tuttavia, [!DNL Target Recommendations] continua a produrre e a fornire i consigli.

### Attributi personalizzati entità

* **Attributi di entità personalizzati**: 100.

* **Limite carattere**: la lunghezza massima dipende dalla lingua.

  * 15.000 caratteri (valore singolo, lingue a uno o due byte)
  * 500 valori, 100 caratteri per valore (multivalore)

  La lunghezza massima degli attributi personalizzati delle entità con valore singolo è di 15.000 caratteri (per lingue con codifica UTF-8 a uno e due byte, come inglese e altre lingue basate su alfabeto latino) oppure 10.000 caratteri (per lingue con codifica UTF-8 a tre byte come cinese, giapponese e coreano).

  Gli attributi personalizzati delle entità con più valori possono contenere un massimo di 500 valori. Ogni singolo valore è limitato a 100 caratteri. Il numero totale di caratteri su tutti i valori deve rispettare le limitazioni di lunghezza massima degli attributi personalizzati delle entità a valore singolo (vedi sopra).

### entity.id

* **Limite per le implementazioni che richiedono l’acquisizione di informazioni di acquisto**: 50 caratteri.

  Questo limite viene applicato perché il parametro mbox `productPurchasedId` acquisisce entity.ids, che prevede un limite massimo di 50 caratteri.

* **Limite per le implementazioni che richiedono solo algoritmi basati sulla visualizzazione**: 1.000 caratteri.

  Gli algoritmi basati sulla visualizzazione includono visualizzazione/visualizzazione, più visualizzate, visualizzate di recente e così via.

## excludedIds {#excludedid}

* **Limite**: 5 KB per richieste POST. 2.083 caratteri meno la lunghezza dell’URL per le richieste GET.

  Per le richieste GET, anche se il limite è di 5 KB, a causa del fatto che Microsoft Internet Explorer limita l’URL a 2.083 caratteri, il limite realistico è di 2.083 caratteri meno la lunghezza corrente dell’URL.

## Esperienze

### Nomi di esperienza

* **Limite**: 50 caratteri.

### Esperienze per attività

* **Limite**: 2.000 esperienze per [!UICONTROL Targeting esperienza] (XT), [!UICONTROL Test A/B], [!UICONTROL Test multivariato] (MVT) e [!UICONTROL Attività Targeting automatico].

  30.000 esperienze per attività Automated Personalization.

### Modifiche per esperienza

* **Limite**: 50 per esperienza per qualsiasi attività

## mbox

### Valore dell’attributo del profilo In-mbox {#in-mbox}

* **Limite**: 256 caratteri.

  I valori con più di 256 caratteri vengono troncati quando si utilizza at.js 1.*x*. Viene visualizzato un messaggio di errore quando si inviano valori con più di 256 caratteri quando si utilizza at.js 2.*x* o [!DNL Adobe Experience Platform Web SDK]. I valori non vengono troncati automaticamente.

### Nomi di profilo In-mbox

* **Limite**: 128 caratteri.

### nomi mbox {#mbox-names}

* **Limite**: 250 caratteri.

  Per le integrazioni [!DNL Delivery API] (at.js 2.*x*), Batch mbox V2 e [!DNL Adobe Experience Platform Web SDK] (alloy.js), i nomi mbox *possono* contenere caratteri alfanumerici (A-Z, a-z, 0-9) e uno dei seguenti caratteri:

  ```
  - , . _ / = ` : ; & ! @ # $ % ^ & * ( ) _ + | ? ~ [ ] { }
  ```

  Per le integrazioni at.js 1.*x*, i nomi mbox *non possono* contenere i seguenti caratteri:

  ```
  ' " %22 %27 < > %3C %3E 
  ```

### Parametri mbox {#mbox-parameters}

* **Limite**: i seguenti limiti si applicano ai parametri mbox:

  Per le chiamate mbox standard:

  * Parametri mbox: 500 parametri per mbox.
  * Parametri profilo: 500 parametri profilo per mbox.
  * Altri parametri (URL, URL di riferimento, ecc.): 50 per mbox per ciascun altro tipo di parametro.

  Questi limiti possono essere applicati a meno che la richiesta non venga ridotta a causa di limiti del browser web.

  Se utilizzi l’API di distribuzione in batch, il limite è 50 mbox per richiesta batch.

  Se utilizzi l’API di distribuzione in batch nel SDK di Mobile Services, il limite di 50 parametri mbox, 50 parametri del profilo e 50 per altri tipi di parametri sono limitazioni dell’API stessa. Non è possibile inviare una richiesta contenente numeri superiori a questi utilizzando l&#39;API di distribuzione in batch. Se una richiesta supera tali limiti, l’API restituisce il seguente messaggio di errore:

  “Il numero di mboxParameters non può essere superiore a 50”.

  Limiti impostati per gli endpoint:

  **Batch mbox v2**:

  * Parametri mbox: 100
  * Lunghezza massima del nome del parametro mbox: 128
  * Il valore del parametro mbox non può essere null
  * Valore del parametro mbox: 5000
  * Parametri del profilo: 50
  * Lunghezza massima del nome del parametro: 128
  * Il valore del parametro di profilo non può essere null
  * Lunghezza massima valore del parametro del profilo: 256

  **Endpoint API di consegna**:

  * Parametri mbox: 100
  * Lunghezza massima del nome del parametro mbox: 128
  * Il valore del parametro mbox non può essere null
  * Valore del parametro mbox: 5000
  * Parametri del profilo: 50
  * Lunghezza massima del nome del parametro: 128
  * Il valore del parametro di profilo non può essere null
  * Lunghezza massima valore del parametro del profilo: 256

### URL richieste mbox

* **Limite**: 2.083 caratteri.

  Questo limite è dovuto alle limitazioni sulla lunghezza URL di Microsoft Internet Explorer.

### Parametro mbox3rdPartyId

* **Limite**: 256 caratteri.

## Offerte

### Nomi di offerta

* **Limite**: 250 caratteri.

### Numero di offerte

* **Limite**: 150.000 offerte totali.

  Gli errori di sincronizzazione delle attività si verificano se viene superato il limite di 150.000 offerte.

### Dimensione offerta {#offer-size}

I seguenti limiti di dimensione si applicano alle offerte:

* 1024 KB per le offerte HTML.
* 1024 KB (per ogni esperienza) per le offerte visive dall’interfaccia utente.
* 1024 KB dall’API.

  Se utilizzi una mbox globale, il limite è per l’intero insieme di contenuti restituiti per la pagina. È utile limitare le dimensioni dell’offerta per migliorare i tempi di caricamento della pagina. Se il limite viene superato, viene visualizzato un messaggio di tipo:

  “Il contenuto per l’esperienza è troppo grande per essere consegnato. Modifica l’esperienza in modo da interessare meno codice sulla pagina.”

## Parametro orderId

* **Limite consigliato**: 120 caratteri.

## Parametro orderTotal

* **Limite consigliato**: 120 caratteri.

## Parametro productPurchasedId

* **Limite**: 50 caratteri per valore separato da virgole e 250 caratteri in totale. Singoli valori che superano i 50 caratteri possono essere troncati dal sistema. Un totale di caratteri superiore a 250 può generare un errore 400.

## Script di profilo

* **Limite consigliato per gli script di profilo attivi (abilitati)**: 300

* **Limite consigliato di script di profilo totali per account**: 2.000

* **Consigli per limitare la complessità degli script di profilo**: gli script di profilo possono eseguire un numero limitato di istruzioni. Per ulteriori informazioni, consulta [Best practice](/help/main/c-target/c-visitor-profile/profile-parameters.md#best) in *Attributi del profilo*.

## Proprietà

* **Limite consigliato**: 5.000 proprietà.

## Tipi di pubblico/Segmenti di reporting

* **Limite**: 50 tipi di pubblico/segmenti di reporting per attività.

## sessionID

L’ID sessione può essere una stringa stampabile qualsiasi, ad eccezione di uno spazio, un punto interrogativo ( ? ), parentesi graffe ( { } ) o una barra ( / ). La lunghezza deve essere compresa tra 1 e 128 caratteri.

## Casella di immissione profilo di script nell’interfaccia utente di [!DNL Target]

* **Limite consigliato**: 2.000 caratteri.

  Dipende dalla dimensione della stringa codificata, che potrebbe essere molto più lunga della stringa non elaborata. Se la stringa è troppo grande, non riesce prima di arrivare a [!DNL Adobe Target].

## Profili script

### Nomi di profilo script

* **Limite**: 50 caratteri.

### Valori profilo script

* **Limite**: 2.048 caratteri.

  Per motivi di prestazioni, si consiglia di restituire un valore restituito non superiore ai 256 caratteri.

  Per un valore di ritorno Stringa, se la dimensione del valore restituito supera i 2.048 caratteri, il sistema disabilita lo script.

  Per un valore di ritorno Array, se la dimensione dei valori concatenati dell’array supera i 2.048 caratteri, il sistema disabilita lo script.

## Metriche di successo

* **Limite**: 200 per attività.

## Targeting

### Condizioni di destinazione

* **Limite consigliato**: 1.000 valori.

  Si riferisce al numero di valori separati da riga nell’area di testo di destinazione. Ad esempio, se si inseriscono 1.000 codici postali in un campo di destinazione CAP.

### Regole di targeting {#targeting-rules}

* **Limite consigliato**: 2.500 caratteri per valore della regola di targeting.
* **Limite consigliato**: 50.000 valori univoci per pubblico in tutte le regole di targeting.
* **Limite consigliato**: 100.000 valori di regole di targeting univoci per attività.

{{$include /help/_includes/do-not-localize/r-troubleshooting-target/ai-augmented-target-limits.md}}
