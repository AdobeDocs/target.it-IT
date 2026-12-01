---
keywords: entità;attributi di entità;passare informazioni a Recommendations;dati comportamentali;contatore dati;definire URL relativo;visualizzare livello di inventario;definire prezzo;definire margine di profitto;attributi personalizzati
description: Scopri come utilizzare gli attributi di entità per trasmettere informazioni su prodotti o contenuti a [!DNL Target] Recommendations.
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=it#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
title: Come si utilizzano gli attributi di entità?
feature: Recommendations
role: Developer
level: Intermediate, Experienced
exl-id: 4ed5fad3-b8b6-4675-a741-9f85cf73fcf1
TQID: 'https://experienceleague.adobe.com/GXQOxQxTV0vTYsWy9Ky9wPNEqoRSAhIA5zlBd4Cr4Ec'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
source-git-commit: 1a728b8cbedd47b1ecd6f3030d4853b444f5791b
workflow-type: tm+mt
source-wordcount: '1173'
ht-degree: 30%
---
# Attributi di entità {#entity-attributes}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri quali attributi di entità trasmettono informazioni su prodotti o contenuti a [!DNL Adobe Target Recommendations] e come definirli.

>[!ENDSHADEBOX]

Utilizzare gli attributi di entità per passare informazioni su prodotti o contenuti a [!DNL Adobe Target Recommendations], dove possono essere visualizzati nelle progettazioni e utilizzati in regole di inclusione, raccolte ed esclusioni. Le entità sono gli elementi che desideri consigliare, ad esempio prodotti, contenuti (articoli, presentazioni, immagini, filmati e programmi televisivi), annunci di lavoro, ristoranti e così via. [!DNL Recommendations] invia `productId` o `productPurchasedId` (indicato come `entity.id` nel codice) utilizzato negli algoritmi.

Considera i seguenti aspetti:

* `entity.id` deve corrispondere a `productPurchasedId` inviato alla pagina di conferma dell&#39;ordine e a `productId` utilizzato nei report di prodotto di [!DNL Adobe Analytics].
* I valori degli attributi di entità passati a [!DNL Recommendations] scadono dopo 61 giorni. Adobe consiglia di passare il valore più recente di ogni attributo di entità a [!DNL Recommendations] almeno una volta al mese per ogni elemento del catalogo.

La maggior parte dei parametri predefiniti accetta un solo valore, con i nuovi valori che sovrascrivono i vecchi valori. Il parametro `categoryId` è l&#39;eccezione (vedi [entity.categoryId](#entity-category-id)).

In generale, la mbox delle informazioni di visualizzazione è simile al seguente esempio se utilizzi at.js 1.*x* con `mboxCreate`. Tutti gli attributi dei parametri di entità fanno distinzione tra maiuscole e minuscole.

Se utilizzi at.js 2.*x*, `mboxCreate` (come utilizzato nell&#39;esempio seguente) non è più supportato. Per passare informazioni sul prodotto o sul contenuto a [!DNL Recommendations] utilizzando at.js 2.*x*, utilizza [targetPageParams](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparams.html){target=_blank}. Ad esempio, consulta [Pianificare e implementare Recommendations](https://experienceleague.adobe.com/docs/target-dev/developer/recommendations.html?lang=it){target=_blank}.

+++ Esempio di una mbox che trasmette gli attributi di entità

```javascript
<div class="mboxDefault"></div><script language="JavaScript1.2"> 
 
mboxCreate('productPage', 
 
'entity.id=67833', 
 
'entity.name=GIANTS VS ROCKIES 5/12', 
 
'entity.categoryId=BASEBALL, GIANTS, SF BAY AREA', 
 
'entity.pageUrl=/help/baseball/giants-tix/giantsvrockies5.12.2000-67833', 
 
'entity.venue=AT&T PARK', 
 
'entity.secondary=ROCKIES', 
 
'entity.thumbnailUrl=/help/baseball/giants-tix/giants-136px.gif', 
 
'entity.message=FAMILY SPECIAL', 
 
'entity.value=15.99', 
 
'entity.inventory=1' 
 
); 
 
</script>
```

+++

>[!NOTE]
>
>Per `pageUrl` e `thumbnailUrl` gli URL relativi sono preferiti agli URL assoluti poiché i consigli ricevono i dati inviati da tutti gli ambienti sul sito. L&#39;utilizzo degli URL relativi evita collegamenti fissi a un server di preproduzione o di sviluppo.

Se l&#39;elemento mbox si trova su una pagina di prodotto, puoi includere sia l&#39;ID prodotto che l&#39;ID categoria. L&#39;algoritmo selezionato determina quale verrà visualizzato. L&#39;ID prodotto è utilizzato per gli algoritmi di affinità e l&#39;ID categoria per gli algoritmi di categoria.

## Variabili disponibili

Nella tabella seguente sono elencate le variabili disponibili. Le sottosezioni successive alla tabella forniscono ulteriori informazioni sulle variabili che ne hanno bisogno.

| Variabile | Valori | Descrizione | Esempio |
|---|---|---|---|
| `entity.id` | Solo valore singolo. Obbligatorio. | Identifica il prodotto. Vedi [entity.id](#entity-id). | `'entity.id=67833'` |
| `entity.name` | Solo valore singolo. | Il nome del prodotto visualizzato sul sito web quando il prodotto è consigliato. | `'entity.name=Giants& vs& Rockies& 5/12'` |
| `entity.categoryId` | Più valori (elenco delimitato da virgole). | La categoria della pagina corrente. Vedi [entity.categoryId](#entity-category-id). | `'entity.categoryId=womens:sweaters'` |
| `entity.brand` | Solo valore singolo. | Visualizza il nome del marchio di un elemento. | `'entity.brand=brandxyz'` |
| `entity.pageUrl` | Solo valore singolo. | Definisce l&#39;URL relativo della pagina nella quale l&#39;elemento può essere acquistato. | `'entity.pageUrl=baseball/giants-tix/giantsvrockies5.12.2000-67833'` |
| `entity.thumbnailUrl` | Solo valore singolo. | Definisce l&#39;URL relativo all&#39;immagine di miniatura visualizzata con l&#39;elemento. | `'entity.thumbnailUrl=baseball/giants-tix/giants-136px.gif'` |
| `entity.message` | Solo valore singolo. | Un messaggio relativo al prodotto che viene visualizzato nel consiglio, come ad esempio “in offerta” o “saldo”. Il messaggio è in genere più dettagliato rispetto al nome del prodotto. Utilizzare `entity.message` per definire informazioni aggiuntive da visualizzare con il prodotto nel modello. | `'entity.message=Family&nbsp;special'` |
| `entity.inventory` | Solo valore singolo. Richiede un valore intero o lungo. | Visualizza il livello di inventario dell&#39;elemento. Vedi [entity.inventory](#entity-inventory). | `'entity.inventory=1'` |
| `entity.value` | Solo valore singolo. | Definisce il prezzo o il valore dell&#39;elemento. È supportato solo il formato decimale (ad esempio, 15,99). Il formato virgola (15,99) non è supportato. | `'entity.value=15.99'` |
| `entity.margin` | Solo valore singolo. | Il margine di profitto o altro valore dell&#39;elemento. | `'entity.margin=1.00'` |
| `entity.`*personalizzato* | Valori multipli (array JSON). | Variabili personalizzate che forniscono informazioni aggiuntive sull’elemento. Vedi [entità.*personalizzata*](#entity-custom). | `'entity.secondary=Rockies'` |
| `entity.event.detailsOnly` | Solo valore singolo. | Impedisce a una chiamata mbox di incrementare i contatori di dati comportamentali per un algoritmo. Vedi [entity.event.detailsOnly](#entity-event-details-only). | `'entity.event.detailsOnly=true'` |

### entity.id {#entity-id}

L&#39;ID alfanumerico deve essere lo stesso in tutti i [!DNL Adobe Experience Cloud] prodotti utilizzati, incluso [!DNL Analytics], affinché i vari prodotti riconoscano l&#39;elemento e ne condividano i dati.

I valori `entity.id` devono *not* contenere spazi, barre, e commerciali, punti interrogativi, simboli percentuali, virgole o altri caratteri di punteggiatura che richiedono la codifica URL quando vengono trasmessi in una chiamata API REST. Sono consentiti trattini e trattini bassi. L’inclusione di punteggiatura non valida in un valore `entity.id` causerà il mancato funzionamento di alcune funzionalità di [!DNL Recommendations].

### entity.categoryId {#entity-category-id}

Il valore `entity.categoryId` può includere più categorie, ad esempio una sottosezione cardigan (ad esempio `womens`, `womens:sweaters`, `womens:sweaters:cardigans`). Più categorie devono essere separate da virgole. I nuovi valori `categoryId` non sovrascrivono quelli esistenti ma vengono aggiunti durante l&#39;aggiornamento dell&#39;entità. Il valore `categoryId` è limitato a 250 caratteri.

>[!NOTE]
>
>Per mostrare un consiglio basato su una categoria in una pagina **[!UICONTROL Category]**, è possibile passare un solo `categoryId` nell&#39;elemento mbox utilizzato per visualizzare tale consiglio. Il valore di `categoryId` deve corrispondere esattamente al valore di `entity.categoryId` passato nella pagina **[!UICONTROL Dettagli prodotto]**.

Esempi:

* Esempio di pagina dettagli prodotto: `womens`, `womens:sweaters`, `womens:sweaters:cardigans`
* Esempio di pagine di Sweaters categoria: `womens:sweaters`
* Esempio di cardigan pagina categoria: `womens:sweaters:cardigans`

Per i consigli basati su categorie, una virgola separa il valore della categoria. I valori separati da virgole diventano categorie. Puoi inoltre definire le sottocategorie usando un separatore diverso, ad esempio un segno di due punti (:), per separare le sottocategorie nel valore della categoria.

Ad esempio, nel codice seguente la categoria Donne è suddivisa in diverse sottocategorie:

```javascript
mboxCreate('mboxName', 'entity.id=343942-32', 'entity.categoryId= Womens, Womens:Outerwear, Womens:Outerwear:Jackets, Womens:Outerwear:Jackets:Parka, Womens:Outerwear:Jackets:Caban', 'entity.thumbnailUrl=...', 'entity.message=...');
```

Per la distribuzione mbox, viene utilizzato il nome di attributo più lungo per la chiave. Se c&#39;è un pareggio, viene utilizzato l&#39;ultimo attributo. Nell&#39;esempio precedente, la chiave della categoria è `Womens:Outerwear:Jackets:Caban`.

### entity.inventory {#entity-inventory}

**Gestione attributi inventario vuoti:** Per la consegna, se si dispone di una regola di inclusione, una regola di raccolta o un&#39;impostazione dei criteri con `entity.inventory` > 0 o `entity.inventory` = 0 e il prodotto non ha impostato l&#39;inventario, [!DNL Target] valuta questo valore su TRUE e include i prodotti in cui l&#39;inventario non è impostato. Di conseguenza, i prodotti con inventario non impostato vengono visualizzati nei risultati dei consigli.

Analogamente, se si dispone di una regola di esclusione globale con `entity.inventory` = 0 e `entity.inventory` non è impostato, [!DNL Target] valuta questa regola in modo che sia TRUE ed esclude il prodotto.

>[!NOTE]
>
>**Problema noto:** la ricerca del prodotto non è coerente con la consegna per gli attributi dei valori di inventario non impostati. Ad esempio, per una regola con `entity.inventory` = 0, la ricerca del prodotto non visualizza i prodotti in cui il valore di inventario non è impostato.

### entità.*personalizzata* {#entity-custom}

Puoi definire fino a 100 variabili personalizzate. Puoi specificare qualsiasi nome di attributo non utilizzato per ogni attributo personalizzato. Ad esempio, è possibile creare un attributo personalizzato denominato `entity.genre` per definire un libro o un film. Un venditore di biglietti può creare attributi per un luogo di un evento per un artista secondario, ad esempio una squadra in visita in un evento sportivo o un atto di apertura in un concerto.

Limitazioni:

* Non è possibile utilizzare nomi di attributi di entità predefiniti per attributi di entità personalizzati.
* L’attributo `entity.environment` è riservato dal sistema e non può essere utilizzato per gli attributi di entità personalizzati. I tentativi di passare `entity.environment` utilizzando `targetPageParams`, feed o API vengono ignorati.

Esempi:

`'entity.venue=AT&T&nbsp;Park'`

`'entity.secondary=Rockies'`

Gli attributi di entità personalizzati supportano più valori. Consulta [Attributi di entità personalizzata](/help/main/c-recommendations/c-products/custom-entity-attributes.md#limits) per i limiti di carattere e valore.

Esempio: `'entity.secondary=["band1",&nbsp;"band2"]'`

Gli attributi di entità personalizzati multivalore richiedono array JSON validi. Per informazioni sulla sintassi corretta, vedere [Attributi di entità personalizzati](/help/main/c-recommendations/c-products/custom-entity-attributes.md).

### entity.event.detailsOnly {#entity-event-details-only}

Utilizza questo parametro per impedire che una chiamata mbox incrementi i contatori di dati comportamentali per un algoritmo.

Negli esempi seguenti, la prima chiamata mbox aggiorna i dati di catalogo e comportamentali. La seconda chiamata mbox aggiorna solo il catalogo.

```javascript
mboxCreate('myMbox', 'profile.geo.city = new york', 'profile.geo.state = new york', 'entity.id = 123', 'entity.inventory = 4' )
mboxCreate('myMbox', 'profile.geo.city = new york', 'profile.geo.state = new york', 'entity.id = 123', 'entity.inventory = 4', 'entity.event.detailsOnly=true' )
```

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-c-products-entity-attributes.md}}
