---
keywords: offerta remota;contenuto memorizzato nella cache;contenuto dinamico;tipo url
description: Scopri come sfruttare le offerte remote in [!DNL Target] per ospitare contenuti esterni da un CMS o da altri sistemi.
title: Come si creano le offerte remote?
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
source-git-commit: 28d8fe7a7465ca7b725f504720045ec4bf0519d9
workflow-type: tm+mt
source-wordcount: '1148'
ht-degree: 24%
---
# Creare offerte remote

Utilizzare le offerte remote per l&#39;hosting di contenuto esterno a [!DNL Adobe Target], consentendo a [!DNL Target] di fare riferimento a tali contenuti e di distribuirli ai siti Web degli utenti. Questi contenuti possono trovarsi in un sistema di gestione dei contenuti (CMS) o in un altro sistema per motivi di facilità d’uso o sicurezza.

Le offerte remote possono essere create nella pagina [!UICONTROL Offerte] > [!UICONTROL Offerte codice] o nel [Compositore esperienza basato su Forms](/help/main/c-experiences/form-experience-composer.md). Impossibile creare o applicare offerte remote nel [!UICONTROL Compositore esperienza visivo]. Il contenuto viene inserito nei percorsi di richiesta [!DNL Target], pertanto è molto probabile che questi percorsi non siano appropriati per una richiesta globale di [!DNL Target].

Alcuni esempi di offerte remote includono:

* Diverse versioni di cross-selling
* Messaggi dinamici per il carrello acquisti
* Moduli
* Calcolatori
* Aggiornamenti del tasso di interesse
* E-mail
* Chioschi
* Assistenti vocali

## Best practice per l’utilizzo delle offerte remote {#section_7718512D08E14121B6F6B8C38134F4BC}

Best practice per l’utilizzo delle offerte remote nelle attività:

* Le offerte remote sono supportate in:

  * Attività A/B
  * Attività di Targeting di esperienza (XT)
  * Flussi di lavoro basati su moduli

* Le offerte remote non sono supportate in:

  * [Funzionalità Premium](/help/main/c-intro/intro.md#premium) (Automated Personalization (AP), Targeting automatico e Consigli)
  * Multivariate Testing (MVT), a causa della dipendenza dal Compositore esperienza visivo, che non supporta le offerte remote.

* Se l&#39;offerta si trova nello stesso dominio delle richieste [!DNL Target], l&#39;utilizzo dell&#39;opzione [!UICONTROL Memorizzata in cache] consente di utilizzare URL relativi per descrivere la posizione dell&#39;offerta.

  Ciò significa che quando si sposta l’attività dai server di staging alla produzione, il contenuto è automaticamente accessibile senza dover modificare manualmente l’URL.

* Se il test include dati generati dinamicamente dal server, l’opzione [!UICONTROL Dinamico] potrebbe essere la scelta giusta.
* Se si prevede di testare solo l’aspetto del contenuto dell’offerta remota esistente, utilizza il [!UICONTROL Compositore esperienza visivo] per modificare l’aspetto del contenuto restituito dal sistema di gestione dei contenuti.
* Utilizza la [matrice per la selezione delle offerte remote](#reference_B23BEDD29DDD47709A7651AFD27E776B) (di seguito) per aiutarti a scegliere l&#39;offerta più adatta al tuo caso specifico. Se hai domande, rivolgiti al rappresentante del tuo account.

## Crea un&#39;offerta remota dalla pagina [!UICONTROL Offerte codice]

1. Fai clic su **[!UICONTROL Offerte]**, quindi seleziona la scheda **[!UICONTROL Offerte di codice]**.

1. Fai clic su **[!UICONTROL Crea offerta]** > **[!UICONTROL Offerta remota]**.

1. Nella finestra di dialogo [!UICONTROL Crea offerta remota], specifica un nome descrittivo per l&#39;offerta.

   Un nome descrittivo consente a te e agli altri utenti di trovare rapidamente l&#39;offerta nella libreria [!UICONTROL Offerte].

1. (Condizionale) Se disponi di un [account Target Premium](/help/main/c-intro/intro.md#premium), seleziona l&#39;[area di lavoro](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md##section_B82EB409B67C4D9D9D20CE30E48DB1DC) desiderata.

1. Specifica il tipo di URL di reindirizzamento.

   Per ulteriori informazioni, vedi [Tipo di URL di reindirizzamento: [!UICONTROL In sede, memorizzato nella cache] o [!UICONTROL Dinamico in sede]](#url-type) di seguito.

1. Specifica l’URL remoto assoluto per l’offerta remota.

1. Fai clic su **[!UICONTROL Crea]**.

## Crea un&#39;offerta remota utilizzando [!UICONTROL Compositore esperienza basato su moduli]

1. Durante la creazione di un&#39;attività tramite il [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md), seleziona il percorso in cui visualizzare la sezione **[!UICONTROL Contenuto]**.
1. Fai clic sull&#39;elenco a discesa **[!UICONTROL Contenuto]**, fai clic sull&#39;icona **[!UICONTROL Elenco]** ( ![Elenco](/help/main/assets/icons/MoreSmallList.svg) ), quindi fai clic su **[!UICONTROL Cambia offerta remota]**.

1. Fai clic su **[!UICONTROL Crea offerta]** > **[!UICONTROL Offerta remota]**.

1. Inserisci un nome descrittivo per l’offerta.

   Un nome descrittivo è utile per ritrovare rapidamente l’offerta nella libreria [!UICONTROL Risorse].

1. (Condizionale) Se disponi di un [account Target Premium](/help/main/c-intro/intro.md#premium), seleziona l&#39;[area di lavoro](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md##section_B82EB409B67C4D9D9D20CE30E48DB1DC) desiderata.

1. Specifica il tipo di URL di reindirizzamento.

   Per ulteriori informazioni, vedi [Tipo di URL di reindirizzamento: [!UICONTROL In sede, memorizzato nella cache] o [!UICONTROL Dinamico in sede]](#url-type) di seguito.

1. Specifica l’URL remoto per l’offerta remota.

1. Fai clic su **[!UICONTROL Crea]**.

## Tipo di URL di reindirizzamento: [!UICONTROL In sede memorizzato nella cache] o [!UICONTROL Dinamico in sede] {#url-type}

Le seguenti informazioni sono utili per comprendere le differenze tra le due opzioni:

### [!UICONTROL URL in cache] nel sito

Il contenuto di un&#39;offerta remota memorizzata nella cache è servito da [!DNL Target].

Ogni due ore, [!DNL Target] recupera il contenuto dall&#39;URL remoto e quindi lo archivia in [!DNL Target]. Quando i visitatori caricano un sito con un&#39;esperienza che include un&#39;offerta remota, [!DNL Target] consegna l&#39;offerta.

Le offerte remote memorizzate nella cache forniscono un livello di protezione maggiore perché il contenuto non può essere modificato da qualcuno che ha effettuato l&#39;accesso a [!DNL Target]. Per modificare il contenuto, è necessario accedere al sistema di gestione dei contenuti o a un altro sistema e modificare il contenuto da tale ambiente.

L’URL di un’offerta remota memorizzata nella cache può essere assoluto o relativo.

### [!UICONTROL URL dinamico nel sito]

Un&#39;offerta remota dinamica viene distribuita dal sistema di gestione dei contenuti o da un altro sistema anziché da [!DNL Target].

È possibile che non si desideri che il contenuto venga periodicamente memorizzato nella cache e quindi consegnato da [!DNL Target] ogni volta che un visitatore carica un sito con un&#39;esperienza che include un&#39;offerta remota. Piuttosto, desideri chiamare il sistema che ospita il contenuto e possibilmente passare informazioni specifiche in modo che l’offerta restituita possa essere dinamica (o diversa) per ogni utente. Ad esempio, se un utente accede al sito web della sua carta di credito e il sito include un’esperienza con un’offerta remota dinamica, puoi passare nell’URL parametri specifici per informazioni sul conto dell’utente. Quindi il sito web potrebbe fornire informazioni specifiche per questo utente, ad esempio il saldo del conto.

È possibile fare clic su **[!UICONTROL Aggiungi parametro]** per aggiungere una o più [!DNL Target] richieste o parametri di richiesta.

## Utilizzare le offerte remote nelle attività

Applica le offerte remote utilizzando [!UICONTROL Compositore esperienza basato su moduli]. Al momento non è possibile applicare offerte remote utilizzando [!UICONTROL Compositore esperienza visivo].

Il [!DNL Adobe Target] [!UICONTROL Compositore esperienza basato su moduli] è un&#39;interfaccia non visiva per la creazione di esperienze, utile per creare le esperienze da utilizzare nelle attività [!UICONTROL Test A/B], [!UICONTROL Targeting esperienza] (XT), [!UICONTROL Automated Personalization] (AP) e [!UICONTROL Consigli] quando il [!UICONTROL Compositore esperienza visivo] non è disponibile o se non risulta pratico. Ad esempio, puoi utilizzare il [!UICONTROL Compositore esperienza basato su moduli] per creare esperienze che utilizzano offerte remote.

1. Crea o modifica un&#39;attività nel [!UICONTROL Compositore esperienza basato su moduli].

   Per istruzioni dettagliate, consulta [Compositore esperienza basato su moduli](/help/main/c-experiences/form-experience-composer.md).

1. Specifica la posizione desiderata e aggiungi eventuali perfezionamenti del pubblico secondo necessità.

1. Fai clic sull&#39;elenco a discesa **[!UICONTROL Contenuto]**, fai clic sull&#39;icona **[!UICONTROL Elenco]** ( ![Elenco](/help/main/assets/icons/MoreSmallList.svg) ), quindi fai clic su **[!UICONTROL Cambia offerta remota]**.

1. Seleziona l&#39;offerta remota desiderata dalla finestra di dialogo [!UICONTROL Cambia offerta remota], quindi fai clic su **[!UICONTROL Crea offerta]** > **[!UICONTROL Offerta remota]**.

1. Termina la configurazione dell’attività.

## Funzionamento delle offerte remote dinamiche {#concept_CC2A969420B34364A9FA78C1CE251818}

Nelle offerte remote dinamiche, i valori necessari vengono passati all’offerta tramite la tecnologia per pagina dinamica.

L’offerta viene eseguita dopo aver effettuato il rendering della pagina. Un iFrame invisibile raccoglie i dati, li copia dal frame e li inserisce nella pagina, caricando i valori passati.

![immagine remote_offer_howitworks_2](assets/remote_offer_howitworks_2.jpeg)

1. Il browser del visitatore richiede una pagina dal server.

2. Il browser esegue il rendering della pagina, comprese le mbox.

3. La chiamata `mboxCreate` include i parametri necessari per il rendering del contenuto dinamico.

4. [!DNL Target] restituisce un URL con la posizione del contenuto dinamico e i relativi parametri. Imposta un iFrame nell&#39;area mbox.

5. Il browser richiede l’URL ed esegue il rendering nella pagina.

## Matrice per la selezione dell’offerta remota {#reference_B23BEDD29DDD47709A7651AFD27E776B}

La matrice di selezione dell&#39;offerta remota consente di decidere il tipo di offerta remota da scegliere: [!UICONTROL Posta nella cache in loco] o [!UICONTROL Dinamica in loco].

| Funzione | Memoria nella cache nel sito | Dinamico nel sito |
|--- |--- |--- |
| Aggiornamenti ogni volta che un visitatore effettua una richiesta | No | Sì |
| Aggiornamenti di contenuto | Memorizzazione nella cache ogni due ore | Aggiornamento immediato ad ogni richiesta |
| Tempo di caricamento | Più veloce | Più lento a causa della richiesta di elaborazione |
| Può vedere JavaScript a pagina | Sì | No, ma può passare tramite URL |
| Le offerte possono includere JavaScript | Sì | Sì |
| URL di offerta | Assoluto o relativo | Relativo |
| Richiesta computer | Server Adobe | Il computer del visitatore, che trasporta i suoi cookies |

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-about-remote-offers.md}}
