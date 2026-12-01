---
keywords: dati dinamici;risorse;dati;offerte;offerte personalizzate;offerte personali;sostituzione token
description: Scopri come visualizzare le informazioni su visitatori e attività nelle offerte con valori dinamici che [!DNL Adobe Target] sostituisce sul lato server.
title: Trasmettere i dati dinamici nelle offerte
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: b8f9c6eb-1000-41a2-aa3f-bc42c1ef5669
TQID: 'https://experienceleague.adobe.com/SzzxgYAYlWviRCrG-LhAixFJbgHEN73shrt7jZOmp4Y'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '587'
ht-degree: 11%
---
# Trasmettere i dati dinamici nelle offerte {#pass-dynamic-data}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come visualizzare le informazioni su visitatori e attività nelle offerte con valori dinamici che [!DNL Adobe Target] sostituisce sul lato server.

>[!ENDSHADEBOX]

Le offerte possono visualizzare le informazioni sui visitatori memorizzate nel profilo [!DNL Adobe Target]. Le informazioni sull’attività, come il nome dell’attività o dell’esperienza, possono essere utilizzate allo stesso modo. Una singola offerta restituisce quindi contenuti personalizzati in base agli interessi, al comportamento passato e al profilo complessivo di ogni visitatore.

Le preferenze, i comportamenti e lo stato di un visitatore possono essere memorizzati nel profilo, in modo che il messaggio possa essere ripetuto nelle visite successive. Anche le offerte dinamiche sono scalabili: una singola offerta all’interno di un’attività mostra messaggi personalizzati per tutti i visitatori. Quando l’intento di un visitatore cambia, il contenuto del sito web riflette automaticamente tali modifiche.

## Casi aziendali

* Promuovere un’offerta scontata per un acquisto relativo all’ultimo prodotto acquistato. Invece di un’offerta separata per ogni elemento del catalogo, un’offerta con testo dinamico legge &quot;l’ultimo prodotto acquistato&quot; dal profilo e visualizza un collegamento nell’offerta.
* Un visitatore arriva sulla pagina di destinazione con `keyword=world cup`. Nell&#39;offerta viene visualizzato il termine *World cup*.
* Personalizza un’etichetta di consigli con informazioni quali (1) l’ultimo elemento aggiunto al carrello del visitatore (Nike Air Max 1000), (2) la preferenza di colore del visitatore (nero) e (3) la categoria non relativa alla scarpa preferita del visitatore (felpe). Esempio: “Abbina a “Nike Air Max 1000” queste fantastiche “felpe” “nere””.

## Esempio

Con at.js 2.x, il parametro di profilo viene trasmesso nella richiesta di caricamento pagina con [targetPageParams()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparams.html):

```javascript
targetPageParams = function() {
  return {
    "profile.keyword": "World Cup"
  };
};
```

L’offerta utilizza quindi il parametro:

* Codice offerta HTML: `Get your ${profile.keyword} information here!`
* Testo mostrato al visitatore: Informazioni sui Mondiali di calcio

## Valori disponibili per la sostituzione del token {#token-values}

I seguenti valori possono essere sostituiti dal loro contenuto in un’offerta:

| Valore | Esempi |
|--- |--- |
| Parametri di profilo in-mbox | `${profile.age}` |
| Parametri di profilo script | `${user.lifetimeSpend}` |
| Parametri mbox | `${mbox.favoriteColor}` |
| Informazioni sulla campagna | `${campaign.name}`, `${campaign.recipe.name}`, `${campaign.id}`, `${campaign.recipe.id}`, e `${campaign.recipe.trafficType}` |
| ID visitatore univoco | `${user.pcId}` |
| ID di sessione univoco | `${user.sessionId}` |
| Prima sessione del visitatore (true o false) | `${user.isFirstSession}` |
| Comportamento passato | `${user.endpoint.lastPurchasedEntity}`, `${user.endpoint.lastViewedEntity}`, `${user.endpoint.mostViewedEntity}`, `${user.endpoint.categoryAffinity}` |

Ai fini del debug, è possibile registrare nella console informazioni quali `${campaign.name}`, `${campaign.id}`, `${campaign.recipe.name}`, `${campaign.recipe.id}`, `${offer.name}` e `${offer.id}`.

Per le progettazioni di [!DNL Recommendations], vedere gli esempi aggiuntivi in [Panoramica progettazione](/help/main/c-recommendations/c-design-overview/design-overview.md).

## Implementazione

I parametri di profilo trasmessi in una mbox utilizzano la seguente sintassi:

```text
${profile.parameter}
```

I parametri di profilo creati in uno script di profilo utilizzano la seguente sintassi:

```text
${user.parameter}
```

In una progettazione [!DNL Recommendations], un attributo dinamico viene eseguito correttamente solo con una barra rovesciata ( \ ) prima del simbolo del dollaro ( $ ):

```text
\${user.endpoint.lastViewedEntity}
```

Poiché queste variabili vengono sostituite con il relativo valore sul lato server, la visualizzazione non richiede virgolette o altri tipi di JavaScript.

Anche i valori esposti alle offerte possono avere un valore predefinito, con la seguente sintassi:

```text
${user.testAttribute default="All Items!"}
```

Se `testAttribute` non esiste o è vuoto, verrà visualizzato il messaggio &quot;All Items!&quot; è scritto. Quando un valore di attributo vuoto è valido e deve essere scritto al posto del valore predefinito, utilizza:

```text
${user.testAttribute default="All Items!" show_blank="true"}
```

I valori visualizzati possono anche essere preceduti e seguiti da un carattere di escape. Ad esempio, un valore con un apostrofo può essere escluso in modo che non interrompa il JavaScript sulla pagina: le offerte sono scritte in JavaScript, quindi un singolo apostrofo può essere confuso con una virgoletta. Ad esempio:

```text
${user.encodedValue encode="unescape"}
```

```text
${user.unencodedValue encode="escape"}
```

I parametri dell&#39;offerta (`offer.name`, `offer.id`) utilizzati nel contenuto di un&#39;offerta vengono valutati a livello di esperienza. Quando l’offerta è una delle diverse offerte impostate su un’esperienza, il parametro assume il valore dell’ultima offerta aggiunta.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-passing-profile-attributes-to-the-html-offer.md}}
