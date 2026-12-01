---
keywords: offerta remota;contenuto memorizzato nella cache;contenuto dinamico;tipo url
description: Scopri come creare offerte remote che distribuiscono contenuti in hosting al di fuori di [!DNL Target] e come scegliere tra offerte remote memorizzate nella cache e dinamiche.
title: Creare offerte remote
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: 6a5283ee-c1fb-49f7-8e7f-c23ccde26ade
TQID: 'https://experienceleague.adobe.com/maKcis5ROOKMcc3-axxGv1qJIQzC6o-Qc-Cjl8clQ1I'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '1278'
ht-degree: 6%
---
# Creare offerte remote {#create-remote-offers}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come creare offerte remote che distribuiscono contenuti in hosting al di fuori di [!DNL Target] e come scegliere tra offerte remote memorizzate nella cache e dinamiche.

>[!ENDSHADEBOX]

Un&#39;offerta remota contiene contenuto ospitato al di fuori di [!DNL Adobe Target]. [!DNL Target] fa riferimento a questo contenuto e lo distribuisce ai siti Web. I contenuti possono trovarsi in un sistema di gestione dei contenuti (CMS) o in un altro sistema, per motivi di facilità d’uso o di sicurezza.

Esempi di offerte remote includono:

* Versioni diverse di cross-selling
* Messaggi dinamici per il carrello acquisti
* Moduli
* Calcolatori
* Aggiornamenti del tasso di interesse
* E-mail
* Chioschi
* Assistenti vocali

>[!NOTE]
>
>Le offerte remote possono essere create nella pagina **[!UICONTROL Offerte]** > **[!UICONTROL Offerte codice]** o nel [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md). Non possono essere create o applicate nel [!UICONTROL Compositore esperienza visivo] (VEC), perché il contenuto viene inserito nei percorsi di richiesta [!DNL Target], che molto probabilmente non sono appropriati per una richiesta [!DNL Target] globale.

## Best practice per l’utilizzo delle offerte remote {#section_7718512D08E14121B6F6B8C38134F4BC}

Le seguenti best practice si applicano alle offerte remote nelle attività di.

* Le offerte remote sono supportate in:

  * Attività A/B
  * Attività di Targeting di esperienza (XT)
  * Flussi di lavoro basati su moduli

* Le offerte remote non sono supportate in:

  * [Funzionalità Premium](/help/main/c-intro/intro.md#premium): Automated Personalization (AP), Targeting automatico e Consigli
  * Multivariate Testing (MVT), che si basa sul Compositore esperienza visivo e non supporta le offerte remote

* Quando l&#39;offerta si trova nello stesso dominio delle richieste [!DNL Target], l&#39;opzione **[!UICONTROL In sede nella cache]** consente URL relativi per la posizione dell&#39;offerta. Quando l’attività si sposta dai server di staging alla produzione, il contenuto rimane accessibile senza una modifica manuale dell’URL.

* Per un test che coinvolge dati generati dinamicamente dal server, l&#39;opzione **[!UICONTROL Dinamico nel sito]** potrebbe essere la scelta giusta.
* Per verificare solo l&#39;aspetto del contenuto dell&#39;offerta remota esistente, utilizzare il [!UICONTROL Compositore esperienza visivo] per modificare l&#39;aspetto del contenuto restituito dal sistema di gestione dei contenuti.
* La [matrice di selezione delle offerte remote](#reference_B23BEDD29DDD47709A7651AFD27E776B) consente di scegliere il tipo di offerta più adatto a un caso specifico. Per eventuali domande, consulta il rappresentante dell’account.

## [!UICONTROL URL dinamici in loco] e [!UICONTROL URL in loco] memorizzati nella cache {#url-type}

Il tipo di URL di un&#39;offerta remota determina se il contenuto viene distribuito da [!DNL Target] o dal sistema che la ospita.

### [!UICONTROL URL in cache] nel sito {#onsite-cached}

Il contenuto di un&#39;offerta remota memorizzata nella cache viene servito da [!DNL Target].

Ogni due ore, [!DNL Target] recupera il contenuto dall&#39;URL remoto e lo archivia in [!DNL Target]. Quando i visitatori caricano un sito con un&#39;esperienza che include l&#39;offerta remota, [!DNL Target] consegna l&#39;offerta.

Le offerte remote memorizzate nella cache forniscono una protezione avanzata: un utente connesso a [!DNL Target] non può modificare il contenuto. Per modificare il contenuto è necessario effettuare l&#39;accesso al sistema di gestione dei contenuti o a un altro sistema e modificarlo in tale sistema.

Un’offerta remota memorizzata nella cache accetta un URL assoluto o relativo.

### [!UICONTROL URL dinamico nel sito] {#onsite-dynamic}

Un&#39;offerta remota dinamica viene distribuita dal sistema di gestione dei contenuti o da un altro sistema anziché da [!DNL Target].

Invece dei contenuti memorizzati periodicamente nella cache e consegnati da [!DNL Target] ogni volta che i visitatori caricano il sito, un&#39;offerta remota dinamica chiama il sistema che ospita il contenuto. È possibile trasmettere informazioni specifiche in tale chiamata, pertanto l’offerta restituita può essere dinamica o diversa per ogni utente. Ad esempio, quando un utente accede al sito web di una carta di credito con un’esperienza che include un’offerta remota dinamica, i parametri con le informazioni sull’account dell’utente possono essere trasmessi nell’URL. Il sito web può quindi fornire informazioni specifiche per l’utente, ad esempio il saldo dell’account.

Per aggiungere una o più richieste [!DNL Target] o parametri di richiesta, fare clic su **[!UICONTROL Aggiungi parametro]**.

### Funzionamento delle offerte remote dinamiche {#concept_CC2A969420B34364A9FA78C1CE251818}

Le offerte remote dinamiche utilizzano la tecnologia di pagina dinamica del sito per trasmettere valori all’offerta.

L’offerta viene eseguita dopo il rendering della pagina. Un iFrame invisibile raccoglie i dati, li copia dal frame e li inserisce nella pagina con i valori passati.

![Diagramma dei cinque passaggi di un&#39;offerta remota dinamica tra il browser del visitatore, il sito Web e Target](assets/remote_offer_howitworks_2.png)

1. Il browser del visitatore richiede una pagina dal server.
1. Il browser esegue il rendering della pagina, incluse le mbox.
1. La chiamata `mboxCreate` include i parametri necessari per il rendering del contenuto dinamico.
1. [!DNL Target] restituisce un URL con la posizione del contenuto dinamico e i relativi parametri e imposta un iFrame nell&#39;area mbox.
1. Il browser richiede l’URL ed esegue il rendering del contenuto della pagina.

### Matrice per la selezione dell’offerta remota {#reference_B23BEDD29DDD47709A7651AFD27E776B}

La matrice di selezione delle offerte remote consente di decidere il tipo di offerta remota da scegliere: **[!UICONTROL Posta nella cache in loco]** o **[!UICONTROL Dinamica in loco]**.

| Funzione | Memoria nella cache nel sito | Dinamico nel sito |
|--- |--- |--- |
| Aggiornamenti ogni volta che un visitatore effettua una richiesta | No | Sì |
| Aggiornamenti di contenuto | Memorizzazione nella cache ogni due ore | Aggiornamento immediato ad ogni richiesta |
| Tempo di caricamento | Più veloce | Più lento a causa della richiesta di elaborazione |
| Può vedere JavaScript a pagina | Sì | No, ma può passare tramite URL |
| Le offerte possono includere JavaScript | Sì | Sì |
| URL di offerta | Assoluto o relativo | Relativo |
| Richiesta computer | Server Adobe | Il computer del visitatore, che contiene i cookie del visitatore |

## Crea un&#39;offerta remota dalla pagina [!UICONTROL Offerte codice] {#create-from-code-offers}

Un&#39;offerta remota creata nella pagina [!UICONTROL Offerte codice] fa riferimento a contenuto ospitato in un CMS o in un altro sistema, in modo che [!DNL Target] possa distribuire tale contenuto nelle attività.

1. Fai clic su **[!UICONTROL Offerte]**, quindi seleziona la scheda **[!UICONTROL Offerte di codice]**.
1. Fai clic su **[!UICONTROL Crea offerta]** > **[!UICONTROL Offerta remota]**.

   ![Finestra di dialogo Cambia offerta di reindirizzamento con un&#39;offerta di reindirizzamento selezionata e il pulsante Aggiungi](assets/remote_offer_2.png)

1. Nella finestra di dialogo **[!UICONTROL Crea offerta remota]**, immetti un nome descrittivo per l&#39;offerta.

   Un nome descrittivo consente agli utenti di individuare rapidamente l&#39;offerta nella libreria [!UICONTROL Offerte].

1. (Condizionale) Per un account [[!DNL Target Premium] account](/help/main/c-intro/intro.md#premium), selezionare l&#39;[area di lavoro](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#section_B82EB409B67C4D9D9D20CE30E48DB1DC).

1. Selezionare il tipo di URL, **[!UICONTROL In sede memorizzato nella cache]** o **[!UICONTROL In sede dinamico]**. Consulta [URL interni alla cache e URL interni alla sede](#url-type).

   ![Finestra di dialogo Cambia offerta di reindirizzamento con un&#39;offerta di reindirizzamento selezionata e il pulsante Aggiungi](assets/remote_offer_1.png)

1. Immetti l’URL remoto dell’offerta.

1. Fai clic su **[!UICONTROL Crea]**.

## Crea un&#39;offerta remota nel [!UICONTROL Compositore esperienza basato su moduli] {#create-from-form-composer}

È inoltre possibile creare un&#39;offerta remota mentre un&#39;attività viene generata nel [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md), per utilizzare il contenuto ospitato direttamente in una posizione dell&#39;attività.

1. Durante la creazione dell&#39;attività, selezionare il percorso in cui visualizzare la sezione **[!UICONTROL Contenuto]**.

1. Fai clic sull&#39;elenco a discesa **[!UICONTROL Contenuto]**, fai clic sull&#39;icona **[!UICONTROL Altre azioni]** ( ![Altre azioni](/help/main/assets/icons/MoreSmallList.svg) ), quindi fai clic su **[!UICONTROL Modifica offerta remota]**.

   ![Finestra di dialogo Cambia offerta di reindirizzamento con un&#39;offerta di reindirizzamento selezionata e il pulsante Aggiungi](assets/remote_offer_3.png)

1. Fai clic su **[!UICONTROL Crea offerta]** > **[!UICONTROL Offerta remota]**.

   ![Finestra di dialogo Cambia offerta di reindirizzamento con un&#39;offerta di reindirizzamento selezionata e il pulsante Aggiungi](assets/remote_offer_4.png)

1. Immetti un nome descrittivo per l’offerta.

   Un nome descrittivo consente agli utenti di individuare rapidamente l&#39;offerta nella libreria [!UICONTROL Assets].

1. (Condizionale) Per un account [[!DNL Target Premium] account](/help/main/c-intro/intro.md#premium), selezionare l&#39;[area di lavoro](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#section_B82EB409B67C4D9D9D20CE30E48DB1DC).

1. Selezionare il tipo di URL, **[!UICONTROL In sede memorizzato nella cache]** o **[!UICONTROL In sede dinamico]**. Consulta [URL interni alla cache e URL interni alla sede](#url-type).

   ![Finestra di dialogo Cambia offerta di reindirizzamento con un&#39;offerta di reindirizzamento selezionata e il pulsante Aggiungi](assets/remote_offer_1.png)

1. Immetti l’URL remoto dell’offerta.

1. Fai clic su **[!UICONTROL Crea]**.

## Utilizzare le offerte remote nelle attività {#use-remote-offers}

Le offerte remote vengono applicate con [[!UICONTROL Compositore esperienza basato su moduli]](/help/main/c-experiences/form-experience-composer.md), un&#39;interfaccia non visiva per la creazione di esperienze e offerte. Il compositore è utile nelle attività [!UICONTROL Test A/B], [!UICONTROL Targeting esperienza] (XT), [!UICONTROL Automated Personalization] (AP) e [!UICONTROL Consigli] quando il [!UICONTROL Compositore esperienza visivo] non è disponibile o pratico, ad esempio per creare esperienze che utilizzano offerte remote. Al momento non è possibile applicare le offerte remote nel [!UICONTROL Compositore esperienza visivo].

1. Crea o modifica un&#39;attività nel [!UICONTROL Compositore esperienza basato su moduli].

   Per istruzioni dettagliate, consulta [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md).

1. Specifica la posizione e aggiungi eventuali perfezionamenti del pubblico necessari.

1. Fai clic sull&#39;elenco a discesa **[!UICONTROL Contenuto]**, fai clic sull&#39;icona **[!UICONTROL Altre azioni]** ( ![Altre azioni](/help/main/assets/icons/MoreSmallList.svg) ), quindi fai clic su **[!UICONTROL Modifica offerta remota]**.

   ![Finestra di dialogo Cambia offerta di reindirizzamento con un&#39;offerta di reindirizzamento selezionata e il pulsante Aggiungi](assets/remote_offer_3.png)

1. Seleziona l&#39;offerta remota nella finestra di dialogo **[!UICONTROL Modifica offerta remota]**, quindi fai clic su **[!UICONTROL Aggiungi]**.

1. Termina la configurazione dell’attività.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-about-remote-offers.md}}
