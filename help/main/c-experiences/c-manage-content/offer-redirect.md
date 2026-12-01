---
keywords: offerta di reindirizzamento;creare offerta di reindirizzamento;aggiungere offerta HTML;trasmettere tutti i parametri URL nel reindirizzamento
description: Scopri come creare offerte di reindirizzamento per indirizzare facilmente i browser alle nuove pagine.
title: Come si creano le offerte di reindirizzamento?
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
source-git-commit: 28d8fe7a7465ca7b725f504720045ec4bf0519d9
workflow-type: tm+mt
source-wordcount: '1191'
ht-degree: 24%
---
# Creare offerte di reindirizzamento

Scopri come creare offerte di reindirizzamento per indirizzare facilmente i browser alle nuove pagine.

Supponi di dover sottoporre a test due pagine completamente diverse, anziché semplici contenuti all&#39;interno di una pagina. In questo caso, il test A/B confronta la pagina A con la pagina B. Configura un&#39;attività [!UICONTROL Test A/B] con due esperienze: una che punta alla pagina predefinita A e l&#39;altra con reindirizza alla pagina B. L’offerta è configurata per reindirizzare il visitatore a una pagina diversa.

>[!NOTE]
>
> * Le offerte di reindirizzamento possono essere create nella pagina [!UICONTROL Offerte] > [!UICONTROL Offerte codice] o nel [Compositore esperienza basato su Forms](/help/main/c-experiences/form-experience-composer.md). Impossibile creare o applicare offerte di reindirizzamento nel [!UICONTROL Compositore esperienza visivo]. Il contenuto viene inserito nei percorsi di richiesta [!DNL Target], pertanto è molto probabile che questi percorsi non siano appropriati per una richiesta globale di [!DNL Target].
>
>* Non è possibile utilizzare le offerte di reindirizzamento nelle mbox di AJAX (`mboxUpdate`).
>
>* Per le offerte di reindirizzamento in attività che utilizzano [[!UICONTROL Analytics come origine per la generazione di rapporti]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), l&#39;implementazione deve soddisfare determinati requisiti minimi. Inoltre, è necessario conoscere alcune informazioni importanti. Vedi [Offerte di reindirizzamento - Domande frequenti su A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md#concept_21BF213F10E1414A9DCD4A98AF207905).
>
>* Per informazioni sulla configurazione di un’esperienza che effettua un redirect, consulta [Reindirizzare a un URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md#redirect-to-url).

Nell&#39;offerta di reindirizzamento viene eseguito il codice JavaScript per reindirizzare il browser. Tale codice utilizza il metodo `window.location.replace();`, in modo che la pagina a cui il visitatore è reindirizzato non venga memorizzata nella cronologia del browser. Questo processo consente ai visitatori di utilizzare il pulsante Indietro nei loro browser.

>[!NOTE]
>
>Se desideri trasmettere il valore referente della pagina di destinazione, utilizza un’offerta HTML anziché un’offerta di reindirizzamento.

## Crea un&#39;offerta di reindirizzamento dalla pagina [!UICONTROL Offerte codice]

1. Fai clic su **[!UICONTROL Offerte]**, quindi seleziona la scheda **[!UICONTROL Offerte di codice]**.
1. Fai clic su **[!UICONTROL Crea offerta]** > **[!UICONTROL Offerta di reindirizzamento]**.
1. Inserisci un nome descrittivo per l’offerta.

   Un nome descrittivo è utile per ritrovare rapidamente l’offerta nella libreria [!UICONTROL Risorse].

1. (Condizionale) Se disponi di un [account Target Premium](/help/main/c-intro/intro.md#premium), seleziona l&#39;[area di lavoro](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md##section_B82EB409B67C4D9D9D20CE30E48DB1DC) desiderata.

1. Specifica l’URL per il contenuto o la destinazione univoca a cui desideri reindirizzare. Questo URL deve essere assoluto.

   >[!NOTE]
   >
   >Le offerte di reindirizzamento si traducono in un ciclo infinito se anche l’URL di reindirizzamento rende l’utente idoneo per la stessa attività. Per evitare questo problema, aggiungere un parametro di query all&#39;URL di reindirizzamento, ad esempio `?redirect=true`. Quindi, nel pubblico dell’attività o nella regola del modello, verifica che questo parametro di query non sia presente. In questo modo l’utente non sarà più qualificato per l’attività dopo essere stato reindirizzato.

1. Seleziona le opzioni desiderate per personalizzare l&#39;offerta di reindirizzamento:

   * **[!UICONTROL Includi tutti i parametri URL]:** Abilita questa opzione se vuoi che tutti i parametri URL presenti nella pagina precedente vengano propagati alla pagina reindirizzata.

     Ad esempio, si desidera reindirizzare le persone direttamente dalla pagina degli uomini a una pagina di categoria camicie maschili. Inoltre, desideri che vengano trasmessi i parametri dinamici nell’URL, perché questo è il metodo con cui puoi monitorare se le persone hanno raggiunto il tuo sito tramite e-mail, banner pubblicitario, annunci di ricerca o in modo organico. Attivando questa opzione, l&#39;offerta di reindirizzamento a pagina `https://www.mycompany.com/mens.html?emailId=123` diventa automaticamente `https://www.mycompany.com/mensShirts.html?emailId=123` quando tutto quello che hai immesso nella casella URL è `https://www.mycompany.com/mensShirts.html`.

   * **[!UICONTROL Passa l&#39;ID sessione mbox]:** Necessario per reindirizzare a un dominio diverso. Fare scorrere l&#39;interruttore per attivare questa opzione se si desidera includere automaticamente `sessionId` nel reindirizzamento. Questa opzione è necessaria solo quando esegui un test sui clic da un messaggio e-mail o sui clic da un dominio all’altro. L&#39;`sessionId` corrisponde al cookie del visitatore grazie a cui il visitatore continua a essere monitorato e può visualizzare il contenuto corretto.

     Se utilizzi la configurazione dei cookie di prima parte e di terze parti, non è necessario trasmettere l’ID sessione mbox quando si attraversano i domini. È ripetuto nel cookie di terze parti, quindi non è necessario nell&#39;URL.

1. Fai clic su **[!UICONTROL Crea]**.

>[!IMPORTANT]
>
>Chiedi al tuo consulente di implementazione prima di lanciare questi test.

## Crea un&#39;offerta di reindirizzamento utilizzando [!UICONTROL Compositore esperienza basato su moduli]

1. Durante la creazione di un&#39;attività tramite il [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md), seleziona il percorso in cui visualizzare la sezione **[!UICONTROL Contenuto]**.
1. Fai clic sull&#39;elenco a discesa **[!UICONTROL Contenuto]**, fai clic sull&#39;icona **[!UICONTROL Elenco]** ( ![Elenco](/help/main/assets/icons/MoreSmallList.svg) ), quindi fai clic su **[!UICONTROL Modifica offerta di reindirizzamento]**.
1. Fai clic su **[!UICONTROL Crea offerta]** > **[!UICONTROL Offerta di reindirizzamento]**.
1. Inserisci un nome descrittivo per l’offerta.

   Un nome descrittivo è utile per ritrovare rapidamente l’offerta nella libreria [!UICONTROL Risorse].

1. Specifica l’URL per il contenuto o la destinazione univoca a cui desideri reindirizzare. Questo URL deve essere assoluto.

   >[!NOTE]
   >
   >Le offerte di reindirizzamento si traducono in un ciclo infinito se anche l’URL di reindirizzamento rende l’utente idoneo per la stessa attività. Per evitare questo problema, aggiungere un parametro di query all&#39;URL di reindirizzamento, ad esempio `?redirect=true`. Quindi, nel pubblico dell’attività o nella regola del modello, verifica che questo parametro di query non sia presente. In questo modo l’utente non sarà più qualificato per l’attività dopo essere stato reindirizzato.

1. Seleziona le opzioni desiderate per personalizzare l&#39;offerta di reindirizzamento:

   * **[!UICONTROL Includi tutti i parametri URL]:** Sposta l&#39;interruttore per attivare questa opzione se desideri che tutti i parametri URL presenti nella pagina precedente vengano propagati alla pagina reindirizzata.

     Ad esempio, si desidera reindirizzare le persone direttamente dalla pagina degli uomini a una pagina di categoria camicie maschili. Inoltre, desideri che vengano trasmessi i parametri dinamici nell’URL, perché questo è il metodo con cui puoi monitorare se le persone hanno raggiunto il tuo sito tramite e-mail, banner pubblicitario, annunci di ricerca o in modo organico. Attivando questa opzione, l&#39;offerta di reindirizzamento a pagina `https://www.mycompany.com/mens.html?emailId=123` diventa automaticamente `https://www.mycompany.com/mensShirts.html?emailId=123` quando tutto quello che hai immesso nella casella URL è `https://www.mycompany.com/mensShirts.html`.

   * **[!UICONTROL Passa l&#39;ID sessione mbox]:** Necessario per reindirizzare a un dominio diverso. Fare scorrere l&#39;interruttore per attivare questa opzione se si desidera includere automaticamente `sessionId` nel reindirizzamento. Questa opzione è necessaria solo quando esegui un test sui clic da un messaggio e-mail o sui clic da un dominio all’altro. L&#39;`sessionId` corrisponde al cookie del visitatore grazie a cui il visitatore continua a essere monitorato e può visualizzare il contenuto corretto.

     Se utilizzi la configurazione dei cookie di prima parte e di terze parti, non è necessario trasmettere l’ID sessione mbox quando si attraversano i domini. È ripetuto nel cookie di terze parti, quindi non è necessario nell&#39;URL.

1. Fai clic su **[!UICONTROL Crea]**.

>[!IMPORTANT]
>
>Chiedi al tuo consulente di implementazione prima di lanciare questi test.

## Utilizzare le offerte di reindirizzamento nelle attività

Applica le offerte di reindirizzamento utilizzando [[!UICONTROL Compositore esperienza basato su moduli]](/help/main/c-experiences/form-experience-composer.md). Al momento non è possibile applicare offerte di reindirizzamento utilizzando [!UICONTROL Compositore esperienza visivo].

Il [!DNL Adobe Target] [!UICONTROL Compositore esperienza basato su moduli] è un&#39;interfaccia non visiva per la creazione di esperienze, utile per creare le esperienze da utilizzare nelle attività [!UICONTROL Test A/B], [!UICONTROL Targeting esperienza] (XT), [!UICONTROL Automated Personalization] (AP) e [!UICONTROL Consigli] quando il [!UICONTROL Compositore esperienza visivo] non è disponibile o se non risulta pratico. Ad esempio, puoi utilizzare il [!UICONTROL Compositore esperienza basato su moduli] per creare esperienze che utilizzano le offerte di reindirizzamento.

1. Crea o modifica un&#39;attività nel [!UICONTROL Compositore esperienza basato su moduli].

   Per istruzioni dettagliate, consulta [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md).

1. Specifica la posizione desiderata e aggiungi eventuali perfezionamenti del pubblico secondo necessità.

1. Fai clic sull&#39;elenco a discesa **[!UICONTROL Contenuto]**, fai clic sull&#39;icona **[!UICONTROL Elenco]** ( ![Elenco](/help/main/assets/icons/MoreSmallList.svg) ), quindi fai clic su **[!UICONTROL Modifica offerta di reindirizzamento]**.
1. Seleziona l&#39;offerta di reindirizzamento desiderata dalla finestra di dialogo [!UICONTROL Seleziona offerta di reindirizzamento], quindi fai clic su **[!UICONTROL Aggiungi]**.
1. Termina la configurazione dell’attività.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-offer-redirect.md}}
