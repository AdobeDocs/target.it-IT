---
keywords: pagine del sito;pagine del sito target;targeting;pagina corrente;pagina corrente target;pagina precedente;pagina precedente target;pagina precedente;pagina di destinazione target;pagina di destinazione target;intestazione http
description: Scopri come eseguire il targeting dei visitatori che utilizzano [!DNL Adobe Target] e si trovano in una pagina specifica del tuo sito.
title: Posso indirizzare i visitatori in base alle pagine del sito?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 4c770b7b-775f-4483-aced-43f18a9a68c1
TQID: https://experienceleague.adobe.com/ROMKabnbH3yE-W61IQk9CtNpKMg7zA6-qdxu272EVOI
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '967'
ht-degree: 9%
---
# Pagine del sito {#site-pages}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come eseguire il targeting dei visitatori in un pubblico in base alla pagina che visualizzano, alla pagina da cui provengono, alla pagina a cui sono arrivati o all&#39;intestazione HTTP della richiesta.

>[!ENDSHADEBOX]

La categoria [!UICONTROL Pagine del sito] del generatore di tipi di pubblico include i visitatori che accedono a una pagina specifica di un sito utilizzando [!DNL Adobe Target].

## Creare un pubblico destinato alle pagine del sito {#create}

Crea il pubblico per indirizzare i visitatori in base alle pagine visitate o alle informazioni nell’intestazione HTTP della richiesta.

1. Nell&#39;interfaccia [!DNL Target], fare clic su **[!UICONTROL Tipi di pubblico]** > **[!UICONTROL Crea pubblico]**.

1. Assegna un nome al pubblico e aggiungi una descrizione facoltativa.

1. Trascina e rilascia **[!UICONTROL Pagine del sito]** nel riquadro generatore di pubblico.

   ![Pubblico per pagine del sito](assets/target_site_pages.png)

1. Fai clic sull&#39;elenco a discesa **[!UICONTROL Select]**, seleziona una delle opzioni descritte in [Opzioni pagina sito](#site-page-options), quindi configura la regola come desiderato.

   Le opzioni e i valutatori disponibili nei successivi elenchi a discesa della regola variano a seconda dell’opzione selezionata. Nella figura seguente sono illustrate le opzioni disponibili se si sceglie **[!UICONTROL Pagina corrente]**:

   ![Pagina corrente](assets/current-page.png)

1. (Facoltativo) Imposta regole aggiuntive per il pubblico.

1. Fai clic su **[!UICONTROL Fine]**.

## Opzioni pagina del sito {#site-page-options}

Le seguenti opzioni sono disponibili nell&#39;elenco a discesa iniziale quando si sceglie **[!UICONTROL Select]**.

| Opzione | Target | Opzioni nel secondo elenco a discesa |
| --- | --- | --- |
| **[!UICONTROL Pagina corrente]** | Pagina visualizzata dall&#39;utente. | **[!UICONTROL URL]**, **[!UICONTROL Dominio]**, **[!UICONTROL Query]**, **[!UICONTROL Sottodominio]**, **[!UICONTROL Dominio di primo livello]**, **[!UICONTROL Percorso]**, **[!UICONTROL Frammento hash (#)]** |
| **[!UICONTROL Pagina precedente]** | La pagina che l’utente stava visualizzando prima di fare clic su per passare alla pagina corrente. | **[!UICONTROL URL]**, **[!UICONTROL Dominio]**, **[!UICONTROL Query]**, **[!UICONTROL Sottodominio]**, **[!UICONTROL Dominio di primo livello]**, **[!UICONTROL Percorso]** |
| **[!UICONTROL Pagina di destinazione]** | La prima pagina che il visitatore vede quando accede al sito. | **[!UICONTROL URL]**, **[!UICONTROL Dominio]**, **[!UICONTROL Query]**, **[!UICONTROL Sottodominio]**, **[!UICONTROL Dominio di primo livello]**, **[!UICONTROL Percorso]**, **[!UICONTROL Frammento hash (#)]** |
| **[!UICONTROL Intestazione HTTP]** | Informazioni nell&#39;intestazione HTTP della richiesta [!DNL Target]. | Le intestazioni HTTP elencate in [Intestazione HTTP](#http-header) |

Per ulteriori informazioni sulla valutazione degli URL da parte di [!DNL Target], vedere [Domande frequenti su destinazioni e pubblico](/help/main/c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md).

### Pagina precedente {#previous-page}

Per tenere traccia della pagina, l’utente deve fare clic sulla pagina precedente per passare alla pagina corrente. La pagina precedente non viene tracciata se l’utente digita un nuovo URL nel browser. Il contenuto effettivo di questa pagina dipende dalla progettazione del sito. Ad esempio, se nella pagina corrente sono visualizzate informazioni su un prodotto specifico, la pagina precedente potrebbe essere una pagina di categoria in cui il visitatore seleziona l’elemento specifico (ad esempio, una pagina contenente diverse videocamere di un determinato tipo), oppure la pagina iniziale potrebbe portare alla pagina finale.

### Pagina di destinazione {#landing-page}

La pagina di destinazione è la prima pagina che il visitatore vede quando accede al sito. Ad esempio, se il visitatore fa clic su un collegamento su Google che porta a una pagina di categoria, la pagina di categoria è la pagina di destinazione. Se il collegamento porta alla home page, quest’ultima corrisponde alla pagina di destinazione. La pagina di destinazione viene ricordata per la sessione del visitatore, pertanto il targeting più approfondito nel sito può essere basato sulla pagina di destinazione del visitatore in questa sessione.

>[!NOTE]
>
>L’oggetto `landing.url` viene reimpostato in caso di modifica del sottodominio o di sostituzione diretta dell’URL.

### Intestazione HTTP {#http-header}

Questa opzione valuta le informazioni nell&#39;intestazione HTTP della richiesta [!DNL Target]. Ad esempio, se l&#39;intestazione HTTP contiene informazioni sulla lingua, una regola contenente la condizione `Accept-Language: es` è destinata ai visitatori che accedono alla pagina in spagnolo.

+++ Intestazioni HTTP disponibili

**[!UICONTROL Accept]**, **[!UICONTROL Accept-Charset]**, **[!UICONTROL Accept-Encoding]**, **[!UICONTROL Accept-Language]**, **[!UICONTROL Authorization]**, **[!UICONTROL Cache-Control]**, **[!UICONTROL Connection]**, **[!UICONTROL Content-Length]**, **[!UICONTROL Content-MDS]**, **[!UICONTROL Content-Type]**, **[!UICONTROL Date]**, **[!UICONTROL Expect]**, **[!UICONTROL From]**, **[!UICONTROL Host]**, **[!UICONTROL If-Match]**, **[!UICONTROL If-Modified-Since]**, **[!UICONTROL If-None-Match]**, **[!UICONTROL If-Range]**, **[!UICONTROL If-Unmodified-Since]**, **[!UICONTROL Max-Forwards]**, **[!UICONTROL Pragma]**, **[!UICONTROL Proxy-Authorization]**, **[!UICONTROL Intervallo]**, **[!UICONTROL Referrer]**, **[!UICONTROL TE]**, **[!UICONTROL Aggiornamento]**, **[!UICONTROL Agente-utente]**, **[!UICONTROL Via]** e **[!UICONTROL Avviso]**

+++

### Dominio e query {#domain-query}

Se si sceglie **[!UICONTROL Pagina corrente]**, **[!UICONTROL Pagina precedente]** o **[!UICONTROL Pagina di destinazione]**, sono disponibili le opzioni **[!UICONTROL Dominio]** e **[!UICONTROL Query]**. Quando si selezionano queste opzioni, tenere presente quanto segue:

* **Dominio:** il dominio completo della pagina. Nella specificazione di un dominio, è consigliabile utilizzare “contiene”, Ad esempio, &quot;Dominio è uguale a facebook.com&quot; non accetta `m.facebook.com` o `www.facebook.com`. &quot;Il dominio contiene facebook.com&quot; accetta qualsiasi variante di facebook.com.
* **Query:** il contenuto dell&#39;URL dopo il primo punto interrogativo (?).

  `foo.html?e0a72cb2a2c7`

### Intestazioni e parametri di query definiti dall&#39;utente {#user-defined}

I tipi di pubblico delle pagine del sito possono essere creati anche utilizzando un &quot;parametro di query definito dall’utente&quot; o un &quot;intestazione definita dall’utente&quot;. Utilizza:

* Parametro di query se la regola selezionata dall&#39;utente è **[!UICONTROL Pagina corrente]**, **[!UICONTROL Pagina di destinazione]** o **[!UICONTROL Pagina precedente]**
* Intestazione se la regola selezionata dall’utente è un’intestazione HTTP

## Risoluzione dei problemi relativi al {#ts}

* Affinché i tipi di pubblico della pagina di destinazione funzionino correttamente, le richieste devono avere il parametro `mboxReferrer` impostato (per l’API di consegna, il parametro `context.address.referringUrl`) che la libreria JavaScript at.js prende dalla pagina utilizzando l’attributo `document.referrer`. Questo attributo `HTMLDocument` restituisce l&#39;URI della pagina da cui l&#39;utente è passato. Il valore di questo attributo è una stringa vuota quando l’utente passa direttamente alla pagina (non tramite un collegamento, ma, ad esempio, tramite un segnalibro).

  Se questo comportamento non soddisfa i requisiti, è consigliabile eseguire una delle azioni seguenti:

  * Passa [parametri mbox](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=it){target=_blank} a [!DNL Target] per utilizzarli a scopo di targeting.
  * Utilizza un&#39;attività Test [A/B](/help/main/c-activities/t-test-ab/test-ab.md) invece di un&#39;attività pagina di destinazione. Le attività di test A/B non cambiano le esperienze per lo stesso visitatore.
  * Utilizza invece un [profilo visitatore](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md).

* Quando si utilizzano i valutatori &quot;starts/ends with&quot; sulle stringhe contenenti virgole, queste stringhe vengono valutate come una matrice di valori, in cui viene valutato ogni valore separato da una virgola. Ad esempio, il valore `Accept-Language: en,zh;q=0.9,en-IN;q=0.8,zh-CN;q=0.7` di un&#39;intestazione è idoneo per condizioni come:

  * inizia con zh,
  * inizia con en,
  * termina con 0,7,
  * termina con 0,8.

## Video di formazione {#training-video}

+++ Creazione di un pubblico

Questo video include informazioni sull’utilizzo delle categorie di pubblico:

* Creazione di un pubblico
* Definizione delle categorie di pubblico

>[!VIDEO](https://video.tv.adobe.com/v/3507776?captions=ita)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-site-pages.md}}
