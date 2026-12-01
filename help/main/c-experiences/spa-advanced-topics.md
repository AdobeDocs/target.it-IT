---
keywords: vec spa;getOffers;applyOffers;A4T;page delivery;views
description: Scopri come recuperare le visualizzazioni con dati di profilo aggiornati, utilizzare A4T e configurare le impostazioni di Consegna pagine per il Compositore esperienza visivo per applicazioni a pagina singola di Adobe [!DNL Target].
title: Argomenti avanzati per Compositore esperienza visivo per applicazioni a pagina singola
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: df418dc5-f41a-4094-b463-18e1a050c898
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
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 2%
---
# Argomenti avanzati per Compositore esperienza visivo per applicazioni a pagina singola {#spa-advanced-topics}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come recuperare le visualizzazioni con dati di profilo aggiornati, utilizzare Analytics for Target (A4T) e configurare le impostazioni di Consegna pagine per il Compositore esperienza visivo per applicazioni a pagina singola.

>[!ENDSHADEBOX]

## Recuperare le visualizzazioni con i dati di profilo aggiornati {#getoffers-applyoffers}

Con at.js 2.x, tutte le visualizzazioni e le azioni vengono memorizzate nella cache al caricamento del sito, in modo che le azioni degli utenti successivi non attivino le chiamate al server per recuperare le offerte. Per recuperare le visualizzazioni che dipendono dai dati di profilo più aggiornati, che le azioni utente successive potrebbero aver modificato, chiamare `getOffers()` e `applyOffers()` con i dati di pubblico o profilo più recenti.

+++ Esempio: un’applicazione a pagina singola per telecomunicazioni

Ad esempio, un’azienda di telecomunicazioni dispone di un’applicazione a pagina singola che utilizza at.js 2.x e ha i seguenti obiettivi:

* Per un utente disconnesso o anonimo, mostrare la promozione più recente dell&#39;azienda, ad esempio un&#39;offerta &quot;Primo mese gratis&quot; come immagine protagonista su `http://www.telecom.com/home`.
* Per un utente connesso, mostrare un’offerta promozionale di aggiornamento agli utenti con contratti in scadenza, ad esempio &quot;Potresti avere un telefono gratis!&quot; su `http://www.telecom.com/loggedIn/home`.

Gli sviluppatori denominano le visualizzazioni e chiamano `triggerView()` come segue:

* Per `http://www.telecom.com/home`, il nome della visualizzazione è &quot;Logged Out Home&quot; e `triggerView("Logged Out Home")` viene richiamato.
* Per `http://www.telecom.com/loggedIn/home`, il nome della visualizzazione è &quot;Logged In Home&quot; e `triggerView("Logged In Home")` viene richiamato alla modifica del percorso.

Gli addetti al marketing eseguono le seguenti attività A/B nel Compositore esperienza visivo:

* Un&#39;attività A/B con l&#39;offerta &quot;Primo mese gratuito&quot;, per i tipi di pubblico con il parametro &quot;`loggedIn= false`&quot;, visualizzata in `http://www.telecom.com/home`, dove il nome della visualizzazione è Logged Out Home.
* Un’attività A/B con l’offerta &quot;Potresti avere un telefono gratis!&quot; offerta, per i tipi di pubblico con il parametro &quot;`loggedIn=true`&quot;, visualizzata in `http://www.telecom.com/loggedIn/home`, dove il nome della visualizzazione è Logged In Home.

Considera il seguente flusso di utenti:

1. Un utente disconnesso anonimo arriva sulla pagina.
1. Con at.js 2.x, il parametro &quot;`loggedIn = false`&quot; viene passato al caricamento della pagina per recuperare tutte le visualizzazioni delle attività attive che si qualificano per tale parametro.
1. at.js 2.x recupera la Visualizzazione Home disconnessa e l’azione che mostra l’offerta &quot;Primo mese gratuito&quot; e li memorizza nella cache.
1. Quando viene richiamato `triggerView("Logged Out Home")`, l&#39;offerta &quot;Primo mese gratuito&quot; viene recuperata dalla cache e visualizzata senza una chiamata al server.
1. L&#39;utente fa clic su **Accedi** e fornisce le credenziali.
1. Il sito web è un’applicazione a pagina singola, quindi non si verifica alcun caricamento di pagina completo. L&#39;utente viene indirizzato a `http://www.telecom.com/loggedIn/home`.

Il problema si verifica a questo punto. Il codice che richiama `triggerView("Logged In Home")` viene inserito alla modifica del percorso. Indica a at.js 2.x di recuperare la visualizzazione e le azioni dalla cache, ma l’unica visualizzazione nella cache è Logged Out Home. La visualizzazione Logged In Home deve essere recuperata per mostrare il messaggio &quot;Potresti avere un telefono gratis!&quot; offerta. Inoltre, tutte le azioni successive vengono eseguite dalla prospettiva dell’accesso, pertanto devono anche tradursi in offerte personalizzate per gli utenti connessi.

Le funzioni `getOffers()` e `applyOffers()` di at.js 2.x risolvono il problema:

```javascript
adobe.target.getOffers({
  request: {
  prefetch: {
    "views": [
      {
        "parameters": {
          "loggedIn": true
        },
      }
    ]
  },
});
```

Passa la risposta di `getOffers()` a `applyOffers()`. Tutte le visualizzazioni e azioni associate a &quot;loggedIn = true&quot;, quindi aggiorna la cache di at.js. In altre parole, at.js 2.x recupera visualizzazioni, azioni e offerte con i dati del pubblico più aggiornati su richiesta.

+++

## Analytics for Target (A4T) {#spa-a4t}

at.js 2.x supporta A4T per applicazioni a pagina singola tramite la funzione `triggerView()`, purché Adobe Analytics e il servizio ID visitatori di Experience Cloud siano implementati. Il diagramma seguente mostra il flusso e la tabella descrive ogni passaggio.

![Flusso di destinazione](/help/main/c-experiences/assets/atjs-spa-flow.png)

| Passaggio | Descrizione |
| --- | --- |
| 1 | Chiamata di `triggerView()` nell&#39;applicazione a pagina singola per eseguire il rendering di una visualizzazione e applicare le azioni che modificano gli elementi visivi associati alla visualizzazione. |
| 2 | Il contenuto di destinazione per la visualizzazione viene letto dalla cache. |
| 3 | Il contenuto mirato viene mostrato il più rapidamente possibile, senza che venga visualizzato momentaneamente il contenuto predefinito. |
| 4 | Viene inviata una richiesta di notifica all’archivio profili di Target per conteggiare il visitatore nell’attività e nelle metriche incrementali. |
| 5 | I dati di Analytics vengono inviati ai server di raccolta dati. |
| 6 | I dati di Target vengono confrontati con i dati di Analytics tramite SDID ed elaborati nell’archivio dei rapporti di Analytics. I dati di Analytics possono quindi essere visualizzati sia in Analytics che in Target tramite i rapporti A4T. |

>[!NOTE]
>
>Per evitare di inviare una notifica ad Adobe Analytics per il conteggio delle impression ogni volta che si attiva una visualizzazione, passa `{page: false}` alla funzione `triggerView()`. Questa opzione evita il conteggio eccessivo delle impression quando una visualizzazione viene attivata più volte per un componente riprodotto costantemente. Ad esempio:
>
>`adobe.target.triggerView("PRODUCTS-PAGE-2", {page:false})`

## Impostazioni Consegna pagine per Compositore esperienza visivo per applicazioni a pagina singola {#page-delivery-settings}

Le impostazioni di **[!UICONTROL Consegna pagine]** configurano le regole che determinano quando un&#39;attività [!DNL Target] si qualifica come idonea e viene eseguita per un pubblico. Per aprirli dal flusso di lavoro guidato in tre passaggi per la creazione di attività del Compositore esperienza visivo, passa al passaggio **[!UICONTROL Esperienze]**, quindi fai clic su **[!UICONTROL Configura]** (icona a forma di ingranaggio) > **[!UICONTROL Consegna pagine]**.

![Finestra di dialogo delle opzioni di Consegna pagine](/help/main/c-experiences/assets/page-delivery.png)

Con le impostazioni di **[!UICONTROL Consegna pagine]** mostrate sopra, un&#39;attività [!DNL Target] si qualifica come idonea e viene eseguita quando un visitatore arriva direttamente a `https://www.adobe.com/it` *o* su qualsiasi URL che contiene `https://www.adobe.com/it/products`. Questa configurazione funziona per qualsiasi applicazione multipagina in cui ogni interazione con la pagina richiama un ricaricamento della stessa, perché at.js recupera quindi le attività che si qualificano come idonee per l’URL a cui passa l’utente.

Poiché le applicazioni a pagina singola funzionano diversamente, le impostazioni di **[!UICONTROL Consegna pagine]** devono essere configurate in modo da consentire che tutte le azioni vengano applicate alle visualizzazioni definite nell&#39;attività del Compositore esperienza visivo per applicazioni a pagina singola.

### Caso d’uso di esempio

In questo esempio sono state apportate le seguenti modifiche:

![Pannello Modifiche del Compositore esperienza visivo per applicazioni a pagina singola](/help/main/c-experiences/assets/page-delivery-example.png)

* Il colore di sfondo è stato modificato nella visualizzazione Home, che si trova nell&#39;URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`.
* Il colore del pulsante è stato modificato nella visualizzazione Prodotti, che si trova nell&#39;URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.

Considera il caso in cui le impostazioni **[!UICONTROL Consegna pagine]** includono solo `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/` in un&#39;applicazione a pagina singola con at.js 2.*x*.

![Finestra di dialogo Consegna pagine](/help/main/c-experiences/assets/spa-page-delivery.png)

La figura seguente mostra il flusso di Target per una richiesta di caricamento pagina in at.js 2.*x*.

![Flusso di Target: richiesta di caricamento pagina in at.js 2.0](/help/main/c-experiences/assets/page-load-request.png)

+++ Percorso di utenti 1

* Un utente passa direttamente a `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`.
* at.js 2.*x* esegue una query in Edge per stabilire se è necessario eseguire un&#39;attività per tale URL.
* Nel passaggio 6, l&#39;Edge [!DNL Target] restituisce le azioni per le visualizzazioni Home e Prodotti, in modo che vengano memorizzate nella cache del browser.

**Risultato**: l&#39;utente visualizza il colore di sfondo verde nella visualizzazione Home. Quando l&#39;utente passa a `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`, viene visualizzato il colore di sfondo blu del pulsante, perché l&#39;azione è memorizzata nella cache nel browser nella visualizzazione Prodotti.

La navigazione alla pagina Prodotti non ha attivato alcun caricamento di pagina.

+++

+++ Percorso utenti 2

* Un utente passa direttamente a `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.
* at.js 2.*x* esegue una query in Edge per stabilire se è necessario eseguire un&#39;attività per tale URL.
* Nessuna attività è idonea per tale URL.
* Nessuna attività è qualificata, quindi nessuna azione e visualizzazione è memorizzata nella cache affinché at.js 2.*x* possa essere attivato.

**Risultato**: anche quando per la visualizzazione Prodotti è definito `triggerView()` ed è stata eseguita un&#39;azione sulla visualizzazione Prodotti nel Compositore esperienza visivo per applicazioni a pagina singola, l&#39;azione prevista non viene visualizzata. Nessuna regola nelle impostazioni **[!UICONTROL Consegna pagine]** include `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.

+++

### Best practice

Gli utenti possono passare a qualsiasi URL di un’applicazione a pagina singola e passare a qualsiasi altra pagina, rendendo difficile la gestione del percorso di utenti. Specifica una regola di **[!UICONTROL Consegna pagine]** che includa l&#39;URL di base, in modo che la regola copra l&#39;intera applicazione a pagina singola. Quindi non è necessario considerare tutti i percorsi e i percorsi che un utente potrebbe seguire per raggiungere una pagina in cui viene eseguita un’attività Test A/B o Targeting esperienza.

Ad esempio, per risolvere il problema dell&#39;esempio precedente, specifica l&#39;URL di base nelle impostazioni **[!UICONTROL Consegna pagine]**.

![Finestra di dialogo Consegna pagine](/help/main/c-experiences/assets/conclusion.png)

Con questa regola, le azioni vengono applicate ogni volta che un visitatore arriva all’applicazione a pagina singola e poi passa alla pagina Home o alla visualizzazione Prodotti.

Ogni volta che un&#39;azione viene aggiunta a una visualizzazione nel Compositore esperienza visivo per applicazioni a pagina singola, un messaggio a comparsa ricorda all&#39;utente di considerare le **[!UICONTROL regole di Consegna pagine]**. Il messaggio viene visualizzato quando si aggiunge la prima azione a una visualizzazione, per ogni nuova attività, e garantisce che tutti nell’organizzazione imparino a applicare correttamente queste regole.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-advanced-topics.md}}
