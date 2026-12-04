---
keywords: host;host;gruppo host;risoluzione dei problemi;best practice;ubox;reindirizzamenti;reindirizzare;whitelist;inserire nell'elenco Consentiti;blacklist;inserire nell'elenco Bloccati;host;hosts;host group;problem eshooting;best practice;ubox;redirect;whitelist;whitelist;;blacklist;
description: Scopri come organizzare i siti web e gli ambienti di pre-produzione per semplificare la gestione e creare rapporti separati in Adobe [!DNL Target].
title: Host
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 31c661c0-686d-440e-ad58-864fb853b1c4
TQID: 'https://experienceleague.adobe.com/xgqNVseu3l-0JjsJuUp74zkyYDAs3klz1YllL64vHWo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1016'
ht-degree: 6%
---
# Host {#hosts}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come [!DNL Target] riconosce gli host, come gestirli con l&#39;ordinamento, la ricerca, i e l&#39;eliminazione e come risolvere i problemi comuni relativi agli host.

>[!ENDSHADEBOX]

Organizza i siti e gli ambienti di pre-produzione per semplificare la gestione e creare rapporti separati in [!DNL Adobe Target]. L’obiettivo principale della gestione host è quello di garantire che nessun contenuto inattivo venga visualizzato accidentalmente sui siti web. La gestione host separa inoltre i dati del report per [ambiente](/help/main/administrating-target/environments.md).

Un host è qualsiasi dominio da cui viene effettuata una richiesta [!DNL Target]. In un sito Web è in genere la proprietà `location.hostname` dell&#39;URL che effettua la richiesta [!DNL Target].

Per impostazione predefinita, [!DNL Target] non limita gli host che possono effettuare [!DNL Target] richieste e ricevere [!DNL Target] risposte. Quando nuovi host effettuano richieste, queste funzionano automaticamente. Questo processo consente inoltre di eseguire test su domini diversi sconosciuti o non prevedibili. Per ignorare questo comportamento predefinito, impostare un inserisco nell&#39;elenco Consentiti di elenco Bloccati di o di per limitare gli host che funzionano con [!DNL Target].

{{permissions-update}}

Per gestire gli host, fare clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Host]**.

## Riconoscere gli host {#recognizing-hosts}

>[!NOTE]
>
>Impossibile eliminare l&#39;ambiente **[!UICONTROL Produzione]**, anche se è stato rinominato. Si presume che in questo ambiente vengano eseguite le attività e i test finali e attivi. L’ambiente predefinito non consente di visualizzare le campagne inattive.

Per riconoscere un host e aggiungerlo all&#39;elenco **[!UICONTROL Host]**, è necessario soddisfare le seguenti condizioni:

* Deve esistere almeno una richiesta [!DNL Target] nell&#39;host.
* Una pagina sull&#39;host deve avere un riferimento at.js accurato e una richiesta [!DNL Target] o una richiesta [!DNL Target] globale generata automaticamente.
* La pagina con la richiesta [!DNL Target] deve essere visualizzata in un browser.

Dopo aver visualizzato la pagina, l&#39;host è elencato nell&#39;elenco **[!UICONTROL Host]**. Questo consente di gestire l’host in un ambiente e di visualizzare in anteprima e avviare attività e test. Questo include tutti i server di sviluppo personali.

Per assicurarsi che un host venga riconosciuto dopo essere stato aggiunto all&#39;elenco **[!UICONTROL Host]**:

1. Fai clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Host]**.

   ![Menu host](assets/hosts.png)

1. Se l’host non è elencato, aggiorna il browser.

   Per impostazione predefinita, un host appena riconosciuto viene inserito nell&#39;ambiente **[!UICONTROL Produzione]**. L&#39;ambiente **[!UICONTROL Produzione]** è il più sicuro perché non consente la visualizzazione delle attività inattive da questi host.

1. Se necessario, fare clic sull&#39;icona **[!UICONTROL Sposta]** ( ![icona Sposta](/help/main/assets/icons/MoveTo.svg) ) per spostare l&#39;host in **[!UICONTROL Sviluppo]**, **[!UICONTROL Gestione temporanea]** o in un altro ambiente.

1. Per ordinare l&#39;elenco **[!UICONTROL Host]**, fare clic su un&#39;intestazione di colonna (**[!UICONTROL Nome]**, **[!UICONTROL Ambiente]** o **[!UICONTROL Ultima richiesta]**) per ordinare l&#39;elenco in ordine crescente o decrescente.

1. Per cercare nell&#39;elenco **[!UICONTROL Host]**, digitare un termine di ricerca nella casella **[!UICONTROL Cerca host]**.

1. Nell&#39;elenco **[!UICONTROL Host]** fare clic sull&#39;icona **[!UICONTROL Elimina]** ( ![Elimina icona](/help/main/assets/icons/DeleteOutline.svg) ).

1. Fai clic su **[!UICONTROL Elimina]** per confermare l’eliminazione.

   >[!NOTE]
   >
   >L&#39;host viene elencato di nuovo se qualcuno passa a una pagina che contiene una richiesta [!DNL Target] sull&#39;host.

## Creare un inserisco nell&#39;elenco Consentiti di {#allowlist}

Un di specifica gli host (domini) autorizzati a inviare [!DNL Target] richieste a [!DNL Target]. Tutti gli altri host che generano richieste ricevono una risposta di errore di autorizzazione commentata.

Per impostazione predefinita, qualsiasi host che contiene una richiesta [!DNL Target] si registra con [!DNL Target] nell&#39;ambiente **[!UICONTROL Produzione]** e ha accesso a tutte le attività attive e approvate. Se questo approccio non è desiderato, utilizzare il inserisco nell&#39;elenco Consentiti di per registrare gli host specifici idonei ad effettuare [!DNL Target] richieste e a ricevere il contenuto di [!DNL Target]. Tutti gli host continuano a essere visualizzati nell&#39;elenco **[!UICONTROL Host]** e gli ambienti possono ancora raggruppare questi host e assegnare diversi livelli a ciascuno, ad esempio se l&#39;host può visualizzare le attività attive e inattive.

>[!IMPORTANT]
>
>**Best practice per la sicurezza:** Quando si utilizza la funzionalità ubox di [!DNL Target], questo elenco Consentiti controlla anche l&#39;elenco di domini a cui possono accedere i [redirector](https://experienceleague.adobe.com/docs/target-dev/developer/implement-email/working-with-redirectors.html?lang=it){target=_blank}. Aggiungi tutti i domini a cui si desidera reindirizzare quando la ubox fa parte dell&#39;implementazione. Se il inserisco nell&#39;elenco Consentiti di viene lasciato non specificato, [!DNL Adobe] non è in grado di verificare gli URL di reindirizzamento e di proteggersi da potenziali reindirizzamenti dannosi.
>
>Il inserisco nell&#39;elenco Consentiti di ha la precedenza sugli ambienti. Deselezionare tutti gli host prima di utilizzare la funzione di inserisce nell&#39;elenco Consentiti di, in modo che nell&#39;elenco degli host vengano visualizzati solo gli host consentiti dal inserisco nell&#39;elenco Consentiti di selezione. Gli host possono quindi essere spostati nell’ambiente desiderato.

Per creare un inserisco nell&#39;elenco Consentiti di:

1. Nell&#39;elenco **[!UICONTROL Host]** fare clic su **[!UICONTROL Autorizza host]**.

   ![Menu host](assets/host_create.png)

1. Abilita l&#39;interruttore **[!UICONTROL Abilita host autorizzati per la distribuzione dei contenuti]**.

1. Aggiungere gli host desiderati nella casella **[!UICONTROL L&#39;host contiene]**.

   È possibile elencare più host, ciascuno sulla propria linea.

   ![Menu host](assets/host_create_2.png)

1. Per creare un elenco Bloccati di host (domini) che non possono inviare [!DNL Target] richieste a [!DNL Target], aggiungere gli host desiderati nella casella **[!UICONTROL L&#39;host non contiene]**.

   È possibile elencare più host, ciascuno sulla propria linea.

1. Fai clic su **[!UICONTROL Salva]**.

Se viene effettuata una richiesta [!DNL Target] su un host non autorizzato, la chiamata risponde con `/* no display - unauthorized mbox host */`.

Quando `mboxHost` viene passato in una chiamata API, la conversione viene registrata per l&#39;ambiente passato. Se non viene passato alcun ambiente, l&#39;host nella chiamata viene impostato automaticamente su **[!UICONTROL Produzione]**.

>[!NOTE]
>
>L&#39;elenco **[!UICONTROL Host autorizzati]** viene utilizzato sia per gli host [!DNL Target] che per gli host di reindirizzamento predefiniti. Aggiungi tutti i domini esistenti approvati per l&#39;utilizzo di [!DNL Adobe Target] JavaScript SDK (at.js) *e* tutti i domini utilizzati negli URL di reindirizzamento predefiniti della casella di posta. Aggiungi eventuali nuovi domini simili al inserisco nell&#39;elenco Consentiti di in futuro.


## Risoluzione dei problemi relativi agli host {#troubleshooting-hosts}

Quando si verificano problemi con gli host, prova i seguenti suggerimenti per la risoluzione dei problemi:

* **L&#39;host non viene visualizzato nell&#39;elenco per l&#39;account.**

  * Aggiorna la pagina **[!UICONTROL Host]** nel browser.
  * Verifica che la richiesta [!DNL Target] sia corretta, incluso il riferimento at.js.
  * Prova a passare a una delle [!DNL Target] richieste sull&#39;host. È possibile che in un browser non sia mai stato eseguito il rendering di alcuna richiesta [!DNL Target] sull&#39;host.

* **I domini casuali o sconosciuti vengono visualizzati nell&#39;elenco Host.**

  Un dominio viene visualizzato nell&#39;elenco quando viene effettuata una richiesta a [!DNL Target] dal dominio, ovvero quando il dominio chiama at.js. Ad esempio, quando qualcuno copia una pagina web in un altro server, tale dominio viene visualizzato nell’elenco. Potrebbero essere visualizzati anche domini provenienti da motori spider, siti di traduzione della lingua o unità disco locali. Se il dominio elencato non è quello utilizzato dal team, fare clic su **[!UICONTROL Elimina]** per rimuoverlo.

* **Una richiesta [!DNL Target] restituisce `/* no display - unauthorized mbox host */`.**

  Ciò significa che la richiesta è stata effettuata su un host non autorizzato. Vedere [Creare un inserisco nell&#39;elenco Consentiti di](#allowlist).

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-hosts.md}}
