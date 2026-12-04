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
source-git-commit: d0d868ba40d84043a1ca27146e363cc9c2675baf
workflow-type: tm+mt
source-wordcount: '1814'
ht-degree: 28%
---

# Limiti {#target-limits}

>[!BEGINSHADEBOX]

**In questa pagina:** Trova i limiti dei caratteri e altri limiti (dimensioni dell&#39;offerta, pubblico, profili, valori, parametri e così via) che influenzano le attività e altri elementi in [!DNL Adobe Target], raggruppati per area.

>[!ENDSHADEBOX]

Conoscere i limiti di [!DNL Adobe Target] ti aiuta a progettare attività, tipi di pubblico e implementazioni che funzionano come previsto. Nelle tabelle, la colonna **Tipo** indica se un limite è rigido o consigliato.

>[!NOTE]
>
>I limiti elencati in questa pagina sono limiti rigidi, a meno che non siano specificati come consigliato.
>
>Quando si raggiunge o si supera un limite consigliato, le prestazioni possono rallentare. Un rallentamento nei tempi di caricamento dell’interfaccia può essere anche dovuto ad attività molto complesse, ad esempio se un’attività contiene molti tipi di pubblico, obiettivi ed esperienze.
>
>Rivedi le attività molto complesse con la consulenza [!DNL Adobe] e testale in un ambiente limitato prima di rilasciarle in un ambiente di produzione.

## Attività ed esperienze

| Elemento | Limite | Tipo | Dettagli |
|---|---|---|---|
| Nomi di attività | 250 caratteri | Permanente | |
| Attività live attive per account | 10,000 | Consigliato | |
| Attività salvate (e non terminate) attive per account | 10,000 | Consigliato | |
| Nomi di esperienza | 50 caratteri | Permanente | |
| Esperienze per **[!UICONTROL Attività Targeting esperienza]** (XT), **[!UICONTROL Test A/B]**, **[!UICONTROL Test multivariato]** (MVT) e **[!UICONTROL Attività Targeting automatico]** | 2,000 | Permanente | |
| Esperienze per attività di Automated Personalization (AP) | 30,000 | Permanente | |
| Modifiche per esperienza | 50 | Permanente | Si applica a qualsiasi attività. |
| Metriche di successo per attività | 200 | Permanente | |

## Tipi di pubblico, targeting e reporting

| Elemento | Limite | Tipo | Dettagli |
|---|---|---|---|
| Nomi di pubblico | 255 caratteri | Permanente | |
| Tipi di pubblico riutilizzabili per account | 20,000 | Consigliato | |
| Tipi di pubblico per mbox, metrica o esperienza | 50 | Permanente | |
| Tipi di pubblico/segmenti di reporting per attività | 50 | Permanente | |
| Valori condizione target | 1,000 | Consigliato | Il numero di valori separati da riga nell’area di testo di targeting, ad esempio l’immissione di 1.000 codici postali in una destinazione con codice postale. |

### Regole di targeting {#targeting-rules}

| Elemento | Limite | Tipo |
|---|---|---|
| Caratteri per valore della regola di targeting | 2,500 | Consigliato |
| Valori univoci per pubblico nelle regole di targeting | 50,000 | Consigliato |
| Valori di regole di targeting univoci per attività | 100,000 | Consigliato |

## Mbox e parametri

| Elemento | Limite | Tipo |
|---|---|---|
| Nomi di profilo In-mbox | 128 caratteri | Permanente |
| URL richieste mbox | 2.083 caratteri | Permanente |
| Parametro mbox3rdPartyId | 256 caratteri | Permanente |

### nomi mbox {#mbox-names}

Il limite per i nomi mbox è di 250 caratteri (limite rigido).

Per le integrazioni [!DNL Delivery API] (at.js 2.*x*), Batch mbox V2 e [!DNL Adobe Experience Platform Web SDK] (alloy.js), i nomi mbox *possono* contenere caratteri alfanumerici (A-Z, a-z, 0-9) e uno dei seguenti caratteri:

```
- , . _ / = ` : ; & ! @ # $ % ^ & * ( ) _ + | ? ~ [ ] { }
```

Per le integrazioni at.js 1.*x*, i nomi mbox *non possono* contenere i seguenti caratteri:

```
' " %22 %27 < > %3C %3E 
```

### Valore dell’attributo del profilo In-mbox {#in-mbox}

Il limite per i valori degli attributi di profilo in-mbox è di 256 caratteri (limite rigido).

I valori con più di 256 caratteri vengono troncati quando si utilizza at.js 1.*x*. Quando si utilizza at.js 2.*x* o [!DNL Adobe Experience Platform Web SDK], l&#39;invio di valori con più di 256 caratteri restituisce un messaggio di errore. I valori non vengono troncati automaticamente.

### Parametri mbox {#mbox-parameters}

I seguenti limiti si applicano ai parametri mbox (limiti rigidi).

+++ Per chiamate mbox standard

| Tipo di parametro | Limite |
|---|---|
| Parametri mbox | 500 per mbox |
| Parametri del profilo | 500 per mbox |
| Altri parametri (URL, URL di riferimento e così via) | 50 per mbox per ogni altro tipo di parametro |

Questi limiti possono essere applicati a meno che la richiesta non venga ridotta a causa di limiti del browser web.

+++

+++ Per l’API di distribuzione in batch

Per l’API di distribuzione in batch, si applicano i seguenti limiti:

| Richiesta | Limite |
|---|---|
| API di distribuzione in batch | 50 mbox per richiesta batch |
| API di distribuzione in batch nel SDK Mobile Services | 50 parametri mbox, 50 parametri di profilo e 50 per ciascun altro tipo di parametro |

I limiti del SDK di Mobile Services sono limitazioni dell’API stessa, pertanto non è possibile inviare una richiesta che contenga più di questi numeri. Se una richiesta supera questi limiti, l’API restituisce il seguente messaggio di errore:

“Il numero di mboxParameters non può essere superiore a 50”.
+++

+++ Per gli endpoint **Batch Mbox v2** e **Delivery API**

I seguenti limiti sono impostati per gli endpoint **Batch mbox v2** e **Delivery API** (i limiti sono identici per entrambi):

| Parametro | Limite |
|---|---|
| Parametri mbox | 100 |
| Nome del parametro mbox | Lunghezza massima di 128 |
| Valore del parametro mbox | Non può essere null. Limite di 5000. |
| Parametri del profilo | 50 |
| Nome del parametro di profilo | Lunghezza massima di 128 |
| Valore parametro profilo | Non può essere null. Lunghezza massima: 256. |

+++

### sessionID

L’ID sessione può essere una stringa stampabile qualsiasi, ad eccezione di uno spazio, un punto interrogativo ( ? ), parentesi graffe ( { } ) o una barra ( / ). La lunghezza deve essere compresa tra 1 e 128 caratteri.

## Consegna dei contenuti e chiamate API

### Chiamate API di Target

Il limite è di 50 chiamate al minuto per le API di amministrazione, reporting e aggiornamento in blocco dei profili (limite rigido). Questo limite non si applica alle API di aggiornamento di Consegna e profilo singolo.

Se effettui più di 50 chiamate API al minuto, [!DNL Target] restituisce un messaggio di errore “503 HTTP status”.

### Consegna dei contenuti {#content-delivery}

| Elemento | Limite | Tipo |
|---|---|---|
| [!DNL Target] richieste simultanee di consegna contenuti per sessione utente | 100 | Permanente |
| mbox per richiesta mbox batch di consegna contenuto [!DNL Target] | 50 | Permanente |
| Dimensione corpo del POST HTTP per [!DNL Target] richieste di consegna contenuto | 60 MB | Permanente |
| Notifiche per richiesta batch di consegna [!DNL Target] | 50 | Consigliato |

#### Richieste concorrenti

Se vengono inviate più di 100 richieste simultanee [!DNL Target] di consegna contenuti per una determinata sessione utente, tutte le richieste successive per tale sessione utente vengono bloccate. Due o più richieste sono considerate simultanee se vengono tutte inviate al server [!DNL Target] prima che venga ricevuta la risposta per una di esse. [!DNL Target] elabora in sequenza le richieste simultanee per la stessa sessione.

Il comportamento di errore dipende dall’integrazione:

| Integrazione | Comportamento di errore |
|---|---|
| API di consegna e Batch Mbox v2 | Codice di errore: HTTP 420 Troppe richieste<br>Messaggio di errore: &quot;Troppe richieste con lo stesso ID sessione&quot; |
| API mbox legacy | Contenuto predefinito con commento “Troppe richieste con lo stesso ID sessione” |
| at.js | Contenuto predefinito visualizzato |

#### Richieste mbox batch

Il superamento di 50 mbox per richiesta mbox batch di consegna contenuti [!DNL Target] genera un codice di errore di risposta `HTTP 400` con il messaggio di errore `size must be between 0 and 50`.

Le richieste Batch Mbox vengono elaborate in sequenza, aumentando il tempo di risposta complessivo con ogni iterazione. Più mbox nella richiesta batch, maggiore è la latenza di risposta prevista e quindi maggiori sono le possibilità di timeout. Se il rendering dell’esperienza è bloccato su queste richieste batch ad alta latenza, la latenza potrebbe ridurre l’esperienza utente in attesa del rendering delle esperienze.

#### Dimensioni corpo della richiesta

Se si superano i 60 MB sulla dimensione del corpo del POST HTTP di una richiesta di distribuzione di contenuti [!DNL Target], viene restituito un codice di errore di risposta `HTTP 413 Request Entity Too Large`.

#### Notifiche batch

È probabile che il superamento delle 50 notifiche per richiesta batch di consegna [!DNL Target] determini un aumento della latenza di risposta e timeout.

Le richieste di notifica batch vengono elaborate in sequenza, aumentando il tempo di risposta complessivo con ogni iterazione. Maggiore è il numero di notifiche nella richiesta batch, maggiore è la latenza di risposta prevista e quindi maggiori sono le possibilità di timeout. Alcuni clienti possono accettare una latenza aggiuntiva nelle richieste di notifica in batch, ma tieni presente che i timeout e gli eventuali nuovi tentativi successivi potrebbero causare una latenza ancora maggiore.

## Offerte

| Elemento | Limite | Tipo | Dettagli |
|---|---|---|---|
| Nomi di offerta | 250 caratteri | Permanente | |
| Numero di offerte | 150.000 offerte totali | Permanente | Gli errori di sincronizzazione delle attività si verificano se viene superato il limite di 150.000 offerte. |

### Dimensione offerta {#offer-size}

I seguenti limiti di dimensione si applicano alle offerte (limiti rigidi):

* 1024 KB per le offerte HTML.
* 1024 KB (per ogni esperienza) per le offerte visive dall’interfaccia utente.
* 1024 KB dall’API.

Se utilizzi una mbox globale, il limite è per l’intero insieme di contenuti restituiti per la pagina. È utile limitare le dimensioni dell’offerta per migliorare i tempi di caricamento della pagina. Se il limite viene superato, viene visualizzato un messaggio di tipo:

“Il contenuto per l’esperienza è troppo grande per essere consegnato. Modifica l’esperienza in modo da interessare meno codice sulla pagina.”

## Profili e script

| Elemento | Limite | Tipo | Dettagli |
|---|---|---|---|
| Script di profilo attivi (abilitati) | 300 | Consigliato | |
| Totale script di profilo per account | 2,000 | Consigliato | |
| Casella di immissione profilo di script nell’interfaccia utente di [!DNL Target] | 2.000 caratteri | Consigliato | Il limite dipende dalla dimensione della stringa codificata, che potrebbe essere molto più lunga della stringa non elaborata. Se la stringa è troppo grande, non riesce prima di arrivare a [!DNL Adobe Target]. |
| Nomi di profilo script | 50 caratteri | Permanente | |
| Valori profilo script | 2.048 caratteri | Permanente | Consulta la sezione seguente. |

Gli script di profilo possono eseguire un numero limitato di istruzioni. Per ulteriori informazioni su come limitare la complessità degli script di profilo, consulta [Best practice](/help/main/c-target/c-visitor-profile/profile-parameters.md#best).

### Valori profilo script

Per motivi di prestazioni, si consiglia di restituire un valore non superiore a 256 caratteri.

* Per un valore di ritorno stringa, se la dimensione del valore restituito supera i 2.048 caratteri, il sistema disabilita lo script.
* Per un valore di ritorno Array, se la dimensione dei valori concatenati dell’array supera i 2.048 caratteri, il sistema disabilita lo script.

## Consigli

| Elemento | Limite | Tipo | Dettagli |
|---|---|---|---|
| Parametro categoryId | 256 caratteri | Permanente | |
| Parametro orderId | 120 caratteri | Consigliato | |
| Parametro orderTotal | 120 caratteri | Consigliato | |
| Parametro productPurchasedId | 50 caratteri per valore separato da virgole e 250 caratteri in totale | Permanente | Singoli valori che superano i 50 caratteri possono essere troncati dal sistema. Un totale di caratteri superiore a 250 può generare un errore 400. |

### Numero di entità

| Elemento | Limite | Tipo | Dettagli |
|---|---|---|---|
| Entità a cui si fa riferimento in una progettazione, tramite codifica fissa o cicli | 99 | Massimo | |
| Dimensione del catalogo per prestazioni ottimali | Meno di un milione di elementi per ambiente e meno di dieci milioni di elementi in tutti gli ambienti | Consigliato | |
| Dimensione catalogo | Dieci milioni di elementi per ambiente e 100 milioni di elementi per tutti gli ambienti | Massimo | Se hai tra un milione e dieci milioni di elementi per ambiente, le prestazioni dell&#39;interfaccia utente di **[!UICONTROL Ricerca nel catalogo]** ne risentono. Tuttavia, [!DNL Target Recommendations] continua a produrre e a fornire i consigli. |

### Attributi personalizzati entità

Il numero massimo di attributi di entità personalizzati è 100. La lunghezza massima dipende dal tipo di attributo e dalla lingua.

| Tipo di attributo | Limite |
|---|---|
| Valore singolo | 15.000 caratteri per lingue con codifica UTF-8 a uno e due byte, come inglese e altre lingue basate su alfabeto latino<br>10.000 caratteri per lingue con codifica UTF-8 a tre byte come cinese, giapponese e coreano |
| Più valori | 500 valori, con 100 caratteri per valore |

Il numero totale di caratteri su tutti i valori di un attributo con più valori deve essere conforme ai limiti per la lunghezza massima degli attributi personalizzati delle entità con valore singolo.

### entity.id

| Implementazione | Limite |
|---|---|
| Implementazioni che richiedono l’acquisizione di informazioni di acquisto | 50 caratteri |
| Implementazioni che richiedono solo algoritmi basati sulla visualizzazione | 1.000 caratteri |

Viene applicato il limite di 50 caratteri perché il parametro mbox `productPurchasedId` acquisisce entity.ids, che limita il numero di caratteri a 50.

Gli algoritmi basati sulla visualizzazione includono visualizzazione/visualizzazione, più visualizzate, visualizzate di recente e così via.

### excludedIds {#excludedid}

Il limite è di 5 KB per le richieste POST e 2.083 caratteri meno la lunghezza dell’URL per le richieste GET.

Per le richieste GET, anche se il limite sul back-end è di 5 KB, Microsoft Internet Explorer limita l’URL a 2.083 caratteri, pertanto il limite realistico è di 2.083 caratteri meno la lunghezza corrente dell’URL.

## Attributi e proprietà del cliente

| Elemento | Limite | Tipo | Dettagli |
|---|---|---|---|
| Nomi di attributi cliente | 250 caratteri | Permanente | Tramite feed o API. |
| ID alias di attributo cliente | 50 caratteri | Permanente | |
| Dimensione massima del file per ogni caricamento di attributi del cliente tramite il metodo HTTP | 100 MB | Permanente | |
| Dimensione massima del file per ogni caricamento di attributi del cliente tramite il metodo FTP | 4 GB | Permanente | |
| Attributi del cliente ammessi per la sottoscrizione | 5 per [!DNL Target Standard] e 200 per [!DNL Target Premium] | Permanente | |
| Proprietà | 5,000 | Consigliato | |

{{$include /help/_includes/do-not-localize/r-troubleshooting-target/ai-augmented-target-limits.md}}
