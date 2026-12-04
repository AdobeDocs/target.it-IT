---
keywords: offerta json;creare offerta json
description: Scopri come creare offerte JSON in [!DNL Adobe Target] e come recuperarne il contenuto in una pagina o in un'applicazione.
title: Creare offerte JSON
feature: Experiences and Offers
role: User, Developer
level: Experienced
exl-id: 793665a4-4cd6-458f-8225-ba23e503a115
TQID: 'https://experienceleague.adobe.com/BI7N44iK4Ce2xOiz1vgh4O9efGZFAvK83RsL1368ItU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '540'
ht-degree: 3%
---
# Creare offerte JSON {#create-json-offers}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come creare offerte JSON in [!DNL Adobe Target] e come recuperarne il contenuto in una pagina o in un&#39;applicazione.

>[!ENDSHADEBOX]

Le offerte JSON vengono create nella **[!UICONTROL Libreria di offerte]** di [!DNL Adobe Target] per l&#39;utilizzo nel **[!UICONTROL Compositore esperienza basato su moduli]**. Nelle attività basate su moduli sono supportati i casi di utilizzo in cui il processo decisionale [!DNL Target] deve inviare un&#39;offerta in formato JSON per l&#39;utilizzo in un framework SPA o in integrazioni lato server.

## Considerazioni JSON

Le seguenti informazioni si applicano alle offerte JSON:

* Le offerte JSON sono attualmente disponibili solo per le attività **[!UICONTROL Test A/B]**, **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Targeting esperienza]** (XT).
* Le offerte JSON possono essere utilizzate solo in [attività basate su moduli](/help/main/c-experiences/form-experience-composer.md).
* Le offerte JSON possono essere recuperate direttamente con le [API lato server e gli SDK Mobile Node.js, Java, .NET e Python](https://experienceleague.adobe.com/en/docs/target-dev/developer/server-side/server-side-overview){target=_blank}.
* Nel browser, è possibile recuperare le offerte JSON solo con at.js 1.2.3 o versione successiva, tramite [getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}, filtrando le azioni sull&#39;azione `setJson`.
* Le offerte JSON vengono consegnate come oggetti JSON nativi anziché come stringhe. I consumatori di questi oggetti non devono più gestirli come stringhe e convertirli in oggetti JSON.
* A differenza di altre offerte, come quelle di HTML, le offerte JSON non vengono applicate automaticamente, in quanto non sono visive. Gli sviluppatori devono scrivere il codice che ottenga esplicitamente l&#39;offerta con [getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}.

## Creare un’offerta JSON {#section_BB9C72D59DEA4EFB97A906AE7569AD7A}

Un&#39;offerta JSON contiene il contenuto JSON che [!DNL Target] Decisioning invia a un framework SPA o a un&#39;integrazione lato server.

1. Fai clic su **[!UICONTROL Offerte]** > **[!UICONTROL Offerte codice]**.

1. Fai clic su **[!UICONTROL Crea offerta]** > **[!UICONTROL Offerta JSON]**.

   ![Finestra di dialogo Cambia offerta di reindirizzamento con un&#39;offerta di reindirizzamento selezionata e il pulsante Aggiungi](assets/json_offer.png)

1. Immetti un nome per l’offerta.

1. (Condizionale) Per un account [[!DNL Target Premium] account](/help/main/c-intro/intro.md#premium), selezionare l&#39;[area di lavoro](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).
1. (Condizionale) Seleziona gli attributi del profilo.

   Gli attributi del profilo Real-Time CDP possono essere condivisi con [!DNL Target] per l&#39;utilizzo nelle offerte HTML e JSON. Consulta [Condividi attributi profilo Real-Time CDP con [!DNL Target]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#rtcdp-profile-attributes).

1. Digita o incolla il codice JSON nella casella **[!UICONTROL Codice]**.

   ![Finestra di dialogo Crea offerta JSON con i campi Nome e Workspace, elenco Attributi profilo con le cartelle Adobe Experience Platform e Adobe Target e la casella Codice](/help/main/c-experiences/c-manage-content/assets/json-example.png)

1. Fai clic su **[!UICONTROL Crea]**.

Per visualizzare solo le offerte JSON nella libreria **[!UICONTROL Offerte]**, fai clic sull&#39;icona **[!UICONTROL Mostra filtri]** ( ![Mostra icona filtri](/help/main/assets/icons/Filter.svg) ), quindi seleziona la casella di controllo **[!UICONTROL Offerte JSON]**.

## Struttura dell’array di azioni {#section_A54F7BB2B55D4B7ABCD5002E0C72D8C9}

Le offerte JSON sono supportate solo nelle attività create con il [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md). Attualmente, le offerte JSON possono essere utilizzate solo tramite chiamate dirette API o SDK.

Le azioni passate al callback di successo sono un array di oggetti. Ad esempio, una singola offerta JSON può avere il seguente contenuto:

```json
{ 
  "demo": {"a": 1, "b": 2} 
}
```

L’array di azioni presenta quindi la seguente struttura:

```javascript
[ 
 { 
   action: "setJson", 
   content: [{ 
     "demo": {"a": 1, "b": 2} 
   }] 
 }  
]
```

Per estrarre l&#39;offerta JSON, scorrere le azioni, trovare l&#39;azione con l&#39;azione `setJson`, quindi scorrere l&#39;array di contenuto.

## Esempio: accedere a un attributo {#section_85B07907B51A43239C8E3498EF58B1E5}

In questo esempio, la seguente offerta JSON viene distribuita a una pagina web:

```json
{ 
    "_id": "5a65d24d8fafc966921e9169", 
    "index": 0, 
    "guid": "7c006504-c6f7-468d-a46f-f72531ea454c", 
    "isActive": true, 
    "balance": "$2,075.06", 
    "picture": "https://placehold.it/32x32", 
    "tags": [ 
      "esse", 
      "commodo", 
      "excepteur"
    ], 
    "friends": [ 
      { 
        "id": 0, 
        "name": "Carla Lyons" 
      }, 
      { 
        "id": 1, 
        "name": "Ollie Mooney" 
      } 
    ], 
    "greeting": "Hello, Stephenson Fernandez! You have 4 unread messages.", 
    "favoriteFruit": "strawberry" 
} 
  
```

Il codice seguente accede all&#39;attributo `greeting`:

```javascript
adobe.target.getOffer({   
  "mbox": "name_of_mbox", 
  "params": {}, 
  "success": function(offer) {           
        console.log(offer[0].content[0].greeting); 
  },   
  "error": function(status, error) {           
      console.log('Error', status, error); 
  } 
});
```

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-create-json-offer.md}}
