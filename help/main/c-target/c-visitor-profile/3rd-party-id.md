---
keywords: mbox;mbox3rdPartyId;sincronizzazione profilo;sincronizzare profilo;PCID
description: Scopri come utilizzare mbox3rdPartyId, che corrisponde all’ID visitatore dell’organizzazione, ad esempio l’ID di iscrizione o del programma fedeltà.
title: Come si utilizza la sincronizzazione dei profili in tempo reale per mbox3rdPartyId?
feature: Audiences
role: Developer
level: Intermediate, Experienced
exl-id: ed409225-fa35-49da-87d1-1770221f2ae0
TQID: https://experienceleague.adobe.com/72tenrUdLD52p36hO1O70-zhr1Cg0jTVLfKXUR7iNhU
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
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '781'
ht-degree: 31%
---
# Sincronizzazione dei profili in tempo reale per mbox3rdPartyId {#real-time-profile-syncing}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come [!DNL Adobe Target] unisce il profilo di un visitatore che accede a `mbox3rdPartyId` e come inviare gli ID cliente a [!DNL Target].

>[!ENDSHADEBOX]

`mbox3rdPartyId` in [!DNL Adobe Target] è l&#39;ID visitatore di un&#39;azienda, ad esempio l&#39;ID di iscrizione al programma fedeltà dell&#39;azienda.

Quando un visitatore accede al sito di un’azienda, l’azienda in genere crea un ID associato all’account, alla carta fedeltà, al numero di iscrizione o ad altri identificatori applicabili del visitatore.

Quando un visitatore accede a una pagina sulla quale è abilitato [!DNL Target], a tale visitatore viene assegnato un PCID di [!DNL Target]. Se il visitatore effettua l&#39;accesso e l&#39;implementazione passa `mbox3rdPartyId` a [!DNL Target], [!DNL Target] collega `mbox3rdPartyId` del visitatore con il PCID di [!DNL Target].

## Unione dei profili {#how-merged}

Le seguenti regole si applicano quando il PCID e il `mbox3rdPartyId` di un visitatore sono connessi:

* Gli aggiornamenti vengono sincronizzati con l’archivio dei profili ogni 5-10 minuti.
* Al termine della sessione del visitatore, i dati uniti sostituiscono quelli precedenti associati a `mbox3rdPartyId`, creando un record completo delle azioni del visitatore.
* Se lo stesso attributo esiste in entrambi gli ID, l&#39;attributo memorizzato in `mbox3rdPartyId` sovrascrive l&#39;attributo dal PCID. Ad esempio, il PCID ha category=hats e `mbox3rdPartyId` ha category=skis oppure il visitatore ha visualizzato l&#39;esperienza A prima di effettuare l&#39;accesso, ma l&#39;esperienza B è memorizzata in `mbox3rdPartyId`.
* Se il visitatore si trovava in un’attività o esperienza prima di effettuare l’accesso, ma l’attività e l’esperienza memorizzate in `mbox3rdPartyId` risultano diverse, dopo l’accesso tale visitatore viene inserito nell’attività ed esperienza di `mbox3rdPartyId`.

| PCID (non connesso) | mbox3rdPartyId (connesso) | Uniti e salvati in mbox3rdPartyId |
|---|---|---|
| category=hats | category=skis | category=skis |
|   | store=94103 | store=94103 |
| Attività 1, Esperienza A | Attività 1, Esperienza B | Attività 1, Esperienza B |
| Attività 1 |  | Attività 1 |

Quando il visitatore si disconnette, il profilo unito viene mantenuto.

## Limitazioni con altri identificatori {#limitations}

Per distinguere tra utenti autenticati (connessi) e utenti non autenticati, utilizza [!DNL Adobe Experience Cloud Identity Service] (ECID) invece di mbox3rdPartyID. Dopo che un utente è associato a mbox3rdPartyID, questo rimane associato all’utente anche dopo la disconnessione.

Gli obiettivi di [!DNL Adobe Analytics] non vengono tracciati nei casi in cui l&#39;ID [!DNL Adobe Experience Cloud] (ECID) cambia (ad esempio, il visitatore cambia dispositivo), anche se il profilo [!DNL Target] potrebbe essere unito in base al valore mbox3rdPartyId e contiene ancora informazioni sull&#39;attività. Per i visitatori identificati con lo stesso ECID (che accedono alla pagina con lo stesso dispositivo), [!DNL Analytics for Target] (A4T) funziona come previsto.

## Considerazioni {#considerations}

### Pagine con diverse mbox {#several-mboxes}

Se una pagina contiene più mbox e solo alcune utilizzano `3rdPartyID`, [!DNL Target] non ha un profilo/contesto visitatore separato per ogni richiesta visitatore. Il contesto `3rdPartyID` ha priorità rispetto al contesto PCID. È sufficiente che una mbox passi `3rdPartyId` perché il suo contesto abbia priorità rispetto al PCID.

Ad esempio, un visitatore accede a una pagina prima di effettuare l’accesso e visualizza un’esperienza. la mbox globale non utilizza `3rdPartyID`. Dopo che avrà eseguito l’accesso, il visitatore visualizza una di tre esperienze con mbox secondarie, alcune delle quali usano `3rdPartyID`. Il visitatore visita diverse pagine sul sito, quindi utilizza il pulsante Indietro per tornare alla pagina principale che aveva visitato prima di eseguire l’accesso, e visualizza un’esperienza diversa. In questo scenario, la mbox globale non passa `3rdPartyID`, che era invece stato passato da una o più delle mbox secondarie. `3rdPartyID` ha quindi precedenza rispetto a PCID.

### Invia ID cliente a [!DNL Target] {#send-customer-ids}

Gli ID cliente dei visitatori possono essere inviati a [!DNL Target] utilizzando due approcci:

| | `mbox3rdPartyId`/`thirdPartyId` | `setCustomerId`/`customerIds` |
| --- | --- | --- |
| **Nomi parametro** | `mbox3rdPartyId` è il nome del parametro quando si utilizza `targetPageParams` o `targetPageParamsAll`. `thirdPartyId` è il nome del parametro impostato direttamente nel payload dell&#39;API di consegna. | `setCustomerId` è una funzione che può essere utilizzata sulle implementazioni lato client (browser) quando VisitorAPI.js è disponibile sulla pagina. `customerIds` è il nome del parametro utilizzato quando è impostato direttamente nel payload dell&#39;API di consegna, di solito su implementazioni lato server o IOT (Internet of Things). |
| **Numero di ID** | È possibile inviare un solo valore in questo parametro. | È possibile inviare più ID come elenco. [!DNL Target] supporta un solo ID cliente per ogni ID TnT, quindi utilizza il primo ID dell&#39;elenco con un alias noto (alias configurato nell&#39;interfaccia utente Attributi del cliente). |
| **Quando utilizzare** | Se [!DNL Target] è l&#39;unica soluzione [!DNL Adobe Experience Cloud] e Attributi cliente non è utilizzato. | Per tutti gli altri casi, utilizza `setCustomerId`/`customerIds` per inviare gli ID cliente. |

>[!IMPORTANT]
>
>Utilizzando entrambi gli approcci in modo intercambiabile per un singolo visitatore, è possibile che si verifichino unioni di profili [!DNL Target] non autenticati e autenticati.
>
>Adobe consiglia di non utilizzare insieme `mbox3rdPartyId`/`thirdPartyId` e `setCustomerID`/`customerIds`.
>
>Se entrambi gli approcci devono essere utilizzati in modo intercambiabile, verificare che il primo ID nell&#39;elenco utilizzato da `setCustomerID`/`customerIds` sia quello utilizzato da `thirdPartyId`/`mbox3rdPartyId` e viceversa.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-3rd-party-id.md}}
