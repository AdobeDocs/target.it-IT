---
keywords: offerta di reindirizzamento;creare offerta di reindirizzamento;aggiungere offerta HTML;trasmettere tutti i parametri URL nel reindirizzamento
description: Scopri come creare offerte di reindirizzamento per inviare visitatori a una pagina diversa e come applicarle alle attività.
title: Creare offerte di reindirizzamento
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: b7b960cb-5057-455b-8fab-86dd37343a04
TQID: 'https://experienceleague.adobe.com/-kFkgCCbzb34aNAxW-Q1CqmyK9rETL0qVMQeEP9JtrY'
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1076'
ht-degree: 1%
---
# Creare offerte di reindirizzamento {#create-redirect-offers}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare offerte di reindirizzamento per inviare visitatori a una pagina diversa e come applicarle alle attività.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Consulta il consulente per l’implementazione prima di avviare test che utilizzano le offerte di reindirizzamento.

Un’offerta di reindirizzamento invia i visitatori a una pagina diversa invece di modificare parti di contenuto all’interno di una pagina. Si adatta al confronto di due pagine completamente diverse, dove un test A/B confronta la pagina A con la pagina B. L&#39;attività **[!UICONTROL A/B Test]** dispone di due esperienze: una punta alla pagina predefinita A e l&#39;altra utilizza un&#39;offerta di reindirizzamento per inviare il visitatore alla pagina B.

L’offerta di reindirizzamento esegue il codice JavaScript che reindirizza il browser. Il codice utilizza il metodo `window.location.replace();`, pertanto la pagina a cui il visitatore è reindirizzato non viene memorizzata nella cronologia del browser. I visitatori possono quindi continuare a utilizzare il pulsante Indietro del browser. Per trasmettere il valore referente della pagina di destinazione, utilizza un’offerta HTML invece di un’offerta di reindirizzamento.

>[!NOTE]
>
>* Le offerte di reindirizzamento possono essere create nella pagina **[!UICONTROL Offerte]** > **[!UICONTROL Offerte codice]** o nel [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md). Non possono essere create o applicate nel **[!UICONTROL Compositore esperienza visivo]** (VEC), perché il contenuto viene inserito nei percorsi di richiesta [!DNL Target], che molto probabilmente non sono appropriati per una richiesta [!DNL Target] globale.
>
>* Le offerte di reindirizzamento non possono essere utilizzate nelle mbox di AJAX (`mboxUpdate`).
>
>* Le offerte di reindirizzamento in attività che utilizzano [**[!UICONTROL Analytics come origine per la generazione di rapporti]**](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) richiedono un&#39;implementazione che soddisfi i requisiti minimi e vengono applicate ulteriori informazioni importanti. Vedi [Offerte di reindirizzamento - Domande frequenti su A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md).
>
>* Per impostare un&#39;esperienza che reindirizza, vedere [Reindirizzare a un URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md#redirect-to-url).


## URL di reindirizzamento e opzioni {#redirect-url-and-options}

L’URL e le opzioni di un’offerta di reindirizzamento definiscono dove vengono inviati i visitatori e quali informazioni vengono passate alla pagina di destinazione. Entrambe le procedure di creazione di questa pagina le utilizzano.

L’URL di reindirizzamento deve essere un URL assoluto.

>[!NOTE]
>
>Un’offerta di reindirizzamento causa un ciclo infinito se anche l’URL di reindirizzamento qualifica il visitatore per la stessa attività. Per evitare il loop, aggiungi un parametro di query all&#39;URL di reindirizzamento (ad esempio, `?redirect=true`), quindi archivia il pubblico dell&#39;attività o nella regola del modello per verificare che il parametro non sia presente. Il visitatore quindi non si qualifica di nuovo per l’attività dopo il reindirizzamento.

Le seguenti opzioni personalizzano un’offerta di reindirizzamento:

* **[!UICONTROL Includi tutti i parametri URL]:** propaga tutti i parametri URL presenti nella pagina precedente alla pagina reindirizzata.

  Ad esempio, un reindirizzamento da una pagina uomo a una pagina di categoria di camicie da uomo può mantenere i parametri dinamici dell’URL, che consentono di verificare se i visitatori hanno raggiunto il sito tramite e-mail, banner pubblicitari, annunci di ricerca o in modo organico. Se questa opzione è abilitata, l&#39;offerta di reindirizzamento sulla pagina `https://www.mycompany.com/mens.html?emailId=123` diventa automaticamente `https://www.mycompany.com/mensShirts.html?emailId=123` quando nella casella URL è stato immesso solo `https://www.mycompany.com/mensShirts.html`.

* **[!UICONTROL Passa ID sessione mbox]:** Include `sessionId` automaticamente nel reindirizzamento. Questa opzione è necessaria per reindirizzare a un dominio diverso, ma solo quando si esegue il test dei clic da un messaggio e-mail o dei clic da un dominio all’altro. `sessionId` corrisponde al cookie del visitatore, pertanto il visitatore continua a essere monitorato e viene visualizzato il contenuto corretto.

  Con la configurazione dei cookie di prima parte e di terze parti, non è necessario passare l’ID sessione mbox quando si attraversano i domini. L’ID persiste sul cookie di terze parti, pertanto non è necessario nell’URL.

## Crea un&#39;offerta di reindirizzamento dalla pagina [!UICONTROL Offerte codice] {#create-from-code-offers}

Un&#39;offerta di reindirizzamento creata nella pagina **[!UICONTROL Offerte codice]** invia i visitatori a una pagina diversa, ad esempio per confrontare due pagine completamente diverse in un test A/B.

1. Fai clic su **[!UICONTROL Offerte]**, quindi seleziona la scheda **[!UICONTROL Offerte di codice]**.

1. Fai clic su **[!UICONTROL Crea offerta]** > **[!UICONTROL Offerta di reindirizzamento]**.

   ![Scheda Offerte di codice della pagina Offerte con il menu Crea offerta aperto ed Offerta di reindirizzamento evidenziata](assets/offer_redirect_1.png)

1. Immetti un nome descrittivo per l’offerta.

   Un nome descrittivo consente agli utenti di individuare rapidamente l&#39;offerta nella libreria **[!UICONTROL Assets]**.

1. (Condizionale) Per un account [[!DNL Target Premium] account](/help/main/c-intro/intro.md#premium), selezionare l&#39;[area di lavoro](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace).

1. Immetti l’URL assoluto del contenuto o della destinazione a cui reindirizzare.

1. Seleziona le opzioni per personalizzare l’offerta di reindirizzamento. Vedi [URL di reindirizzamento e opzioni](#redirect-url-and-options).

   ![Finestra di dialogo Crea offerta di reindirizzamento con i campi Nome, Workspace e URL di reindirizzamento. Sono evidenziati i campi Includi tutti i parametri URL e Passa ID sessione mbox](assets/offer_redirect_2.png)

1. Fai clic su **[!UICONTROL Crea]**.

## Crea un&#39;offerta di reindirizzamento nel [!UICONTROL Compositore esperienza basato su moduli] {#create-from-form-composer}

È inoltre possibile creare un&#39;offerta di reindirizzamento mentre un&#39;attività viene generata nel [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md), per inviare i visitatori di una posizione in tale attività a una pagina diversa.

1. Durante la creazione dell&#39;attività, selezionare il percorso in cui visualizzare la sezione **[!UICONTROL Contenuto]**.

1. Fai clic sull&#39;elenco a discesa **[!UICONTROL Contenuto]**, fai clic sull&#39;icona **[!UICONTROL Altre azioni]** ( ![Altre azioni](/help/main/assets/icons/MoreSmallList.svg) ), quindi fai clic su **[!UICONTROL Modifica offerta di reindirizzamento]**.

   ![Menu Contenuto di una posizione nel Compositore esperienza basato su moduli con Modifica offerta di reindirizzamento evidenziato](assets/offer_redirect_3.png)

1. Fai clic su **[!UICONTROL Crea offerta]** > **[!UICONTROL Offerta di reindirizzamento]**.

   ![Finestra di dialogo Modifica offerta di reindirizzamento con il menu Crea offerta aperto ed Offerta di reindirizzamento evidenziata](assets/offer_redirect_4.png)

1. Immetti un nome descrittivo per l’offerta.

   Un nome descrittivo consente agli utenti di individuare rapidamente l&#39;offerta nella libreria **[!UICONTROL Assets]**.

1. Immetti l’URL assoluto del contenuto o della destinazione a cui reindirizzare.

1. Seleziona le opzioni per personalizzare l’offerta di reindirizzamento. Vedi [URL di reindirizzamento e opzioni](#redirect-url-and-options).

   ![Finestra di dialogo Crea offerta di reindirizzamento con i campi Nome, Workspace e URL di reindirizzamento. Sono evidenziati i campi Includi tutti i parametri URL e Passa ID sessione mbox](assets/offer_redirect_2.png)

1. Fai clic su **[!UICONTROL Crea]**.

## Utilizzare le offerte di reindirizzamento nelle attività {#use-redirect-offers}

Le offerte di reindirizzamento vengono applicate con [[!UICONTROL Compositore esperienza basato su moduli]](/help/main/c-experiences/form-experience-composer.md), un&#39;interfaccia non visiva per la creazione di esperienze e offerte. Il compositore è utile nelle attività **[!UICONTROL Test A/B]**, **[!UICONTROL Targeting esperienza]** (XT), **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Consigli]** quando **[!UICONTROL Compositore esperienza visivo]** non è disponibile o pratico, ad esempio per creare esperienze che utilizzano offerte di reindirizzamento. Al momento non è possibile applicare le offerte di reindirizzamento nel **[!UICONTROL Compositore esperienza visivo]**.

1. Crea o modifica un&#39;attività nel **[!UICONTROL Compositore esperienza basato su moduli]**.

   Per istruzioni dettagliate, consulta [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md).

1. Specifica la posizione e aggiungi eventuali perfezionamenti del pubblico necessari.

1. Fai clic sull&#39;elenco a discesa **[!UICONTROL Contenuto]**, fai clic sull&#39;icona **[!UICONTROL Altre azioni]** ( ![Altre azioni](/help/main/assets/icons/MoreSmallList.svg) ), quindi fai clic su **[!UICONTROL Modifica offerta di reindirizzamento]**.

   ![Menu Contenuto di una posizione nel Compositore esperienza basato su moduli con Modifica offerta di reindirizzamento evidenziato](assets/offer_redirect_3.png)

1. Select l&#39;offerta di reindirizzamento nella finestra di dialogo **[!UICONTROL Modifica offerta di reindirizzamento]**, quindi fare clic su **[!UICONTROL Aggiungi]**.

   ![Finestra di dialogo Cambia offerta di reindirizzamento con un&#39;offerta di reindirizzamento selezionata e il pulsante Aggiungi](assets/offer_redirect_5.png)

1. Termina la configurazione dell’attività.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-offer-redirect.md}}
