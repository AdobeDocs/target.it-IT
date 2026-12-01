---
keywords: vec spa;triggerView;views;at.js 2.x;react;single page apps
description: Scopri come installare at.js 2.x e chiamare triggerView() sulle visualizzazioni di un’applicazione a pagina singola in modo che gli esperti di marketing possano utilizzarle nel Compositore esperienza visivo di Adobe [!DNL Target].
title: Implementare le visualizzazioni per il Compositore esperienza visivo per applicazioni a pagina singola
feature: Visual Experience Composer (VEC)
role: Developer
level: Experienced
exl-id: 2eadb51c-4532-44af-8489-af74e9c8d130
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
source-wordcount: '604'
ht-degree: 4%
---
# Implementare le visualizzazioni per il Compositore esperienza visivo per applicazioni a pagina singola {#implement-views}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come installare at.js 2.x e chiamare `triggerView()` sulle visualizzazioni di un&#39;applicazione a pagina singola, in modo che gli addetti al marketing possano utilizzarle nel [!DNL Adobe Target] **[!UICONTROL Compositore esperienza visivo]** (VEC).

>[!ENDSHADEBOX]

Il Compositore esperienza visivo rileva solo le visualizzazioni definite nel codice dell’applicazione a pagina singola. Questa configurazione per sviluppatori una tantum rende le visualizzazioni disponibili per gli esperti di marketing, che le utilizzano per eseguire test A/B e XT nel Compositore esperienza visivo.

## Installare at.js 2.x

at.js 2.x è stato sviluppato pensando alle applicazioni a pagina singola. Le versioni precedenti di at.js non supportano le visualizzazioni e il Compositore esperienza visivo per le applicazioni a pagina singola.

Scarica at.js 2.x dall&#39;interfaccia [!DNL Target], in **[!UICONTROL Amministrazione]** > **[!UICONTROL Implementazione]**.

![Finestra di dialogo dei dettagli dell&#39;implementazione](/help/main/c-experiences/assets/imp-200.png)

at.js 2.x può essere distribuito anche tramite tag in [Adobe Experience Platform](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-using-adobe-launch.html?lang=it){target=_blank}. Tuttavia, l&#39;estensione [!DNL Adobe Target] per i tag non è aggiornata o supportata.

## Chiama triggerView() su ogni visualizzazione {#trigger-view}

Una volta definite le visualizzazioni dell&#39;applicazione a pagina singola che eseguono un test A/B o XT, chiama la funzione [triggerView()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-triggerview-atjs-2.html){target=_blank} di at.js 2.x per ogni visualizzazione, con il nome della visualizzazione passato come parametro. Questa chiamata consente agli addetti al marketing di progettare ed eseguire test per tali visualizzazioni nel Compositore esperienza visivo.

Quando `triggerView()` non viene chiamato per una visualizzazione, il Compositore esperienza visivo non la rileva, pertanto gli addetti al marketing non possono utilizzarla in un test A/B o XT.

**`adobe.target.triggerView(viewName, options)`**

La funzione accetta due parametri:

* `viewName` (stringa, obbligatorio): qualsiasi stringa che rappresenta la visualizzazione. Questo nome viene visualizzato nel pannello **[!UICONTROL Modifiche]** del Compositore esperienza visivo, in cui gli addetti al marketing creano azioni ed eseguono le attività A/B e XT. Il nome deve soddisfare le seguenti regole:

  * Non ha spazi finali e non è vuoto.
  * È univoco per tutte le pagine.
  * Non inizia o termina con `/` (vedi l&#39;avviso seguente).
  * La stessa visualizzazione non viene attivata consecutivamente più volte con l&#39;opzione `{page: true}`.

* `options` (oggetto, facoltativo): contiene la seguente opzione:

  * `page` (booleano, facoltativo): controlla se la chiamata conta come impression. Nella tabella seguente sono elencati i valori.

>[!WARNING]
>
>Il nome della visualizzazione viene generalmente estratto dal percorso URL e &quot;home&quot; e &quot;`/home`&quot; sono nomi di visualizzazione diversi.

| Valore `page` | Effetto |
|---|---|
| **TRUE** (impostazione predefinita) | Si inviano notifiche ai server Edge per incrementare il conteggio delle impression. |
| **FALSE** | Non vengono inviate notifiche per incrementare il conteggio delle impression. Utilizza questo valore per eseguire nuovamente il rendering solo di un componente di una pagina con un’offerta. |

Gli esempi seguenti chiamano `triggerView()` in React per l&#39;ipotetica applicazione a pagina singola per e-commerce.

+++ Home page

Per eseguire test A/B sull’intero sito principale, la visualizzazione può essere denominata &quot;home&quot;, che viene estratta dall’URL.

![Sito principale in React](/help/main/c-experiences/assets/react1.png)

```javascript
function targetView() {
  var viewName = window.location.hash; // or use window.location.pathName if router works on path and not hash

  viewName = viewName || 'home'; // view name cannot be empty

  // Sanitize viewName to get rid of any trailing symbols derived from URL
  if (viewName.startsWith('#') || viewName.startsWith('/')) {
    viewName = viewName.substr(1);
  }

  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

// react router v4
const history = syncHistoryWithStore(createBrowserHistory(), store);
history.listen(targetView);

// react router v3
<Router history={hashHistory} onUpdate={targetView} >
```

+++

+++ Sito del prodotto

Per personalizzare la seconda riga del sito prodotti, ad esempio modificando il colore dell&#39;etichetta del prezzo in rosso dopo che un visitatore ha fatto clic su **[!UICONTROL Carica altro]**, la visualizzazione viene attivata quando si fa clic su tale pulsante.

![Sito prodotti in React](/help/main/c-experiences/assets/react4.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Products extends Component {
  render() {
    return (
      <button type="button" onClick={this.handleLoadMoreClicked}>Load more</button>
    );
  }

  handleLoadMoreClicked() {
    var page = this.state.page + 1; // assuming page number is derived from component's state
    this.setState({page: page});
    targetView('PRODUCTS-PAGE-' + page);
  }
}
```

+++

+++ Cassa

Per personalizzare il contenuto in base alla preferenza di consegna selezionata, viene creata una visualizzazione per ogni preferenza: &quot;Consegna normale&quot; quando è selezionata l&#39;opzione **[!UICONTROL Consegna normale]** e &quot;Consegna express&quot; quando è selezionata l&#39;opzione **[!UICONTROL Consegna express]**.

![Estrazione in React](/help/main/c-experiences/assets/react6.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Checkout extends Component {
  render() {
    return (
      <div onChange={this.onDeliveryPreferenceChanged}>
        <label>
          <input type="radio" id="normal" name="deliveryPreference" value={"Normal Delivery"} defaultChecked={true}/>
          <span> Normal Delivery (7-10 business days)</span>
        </label>

        <label>
          <input type="radio" id="express" name="deliveryPreference" value={"Express Delivery"}/>
          <span> Express Delivery* (2-3 business days)</span>
        </label>
      </div>
    );
  }
  onDeliveryPreferenceChanged(evt) {
    var selectedPreferenceValue = evt.target.value;
    targetView(selectedPreferenceValue);
  }
}
```

+++

Una volta implementate le Visualizzazioni, gli addetti al marketing possono creare attività per conto loro. Per ulteriori informazioni, consulta [Creare attività nel Compositore esperienza visivo](/help/main/c-experiences/spa-visual-experience-composer.md#create-spa-activities).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-implement-views.md}}
