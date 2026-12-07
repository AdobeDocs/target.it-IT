---
keywords: targeting;dispositivi mobili;target dispositivi mobili;deviceatlas;iphone;modelli di iphone;device atlas;displaywidth;larghezza display;altezza display;tipo di dispositivo;displayheight;telefono;tablet;modello di dispositivo
description: Scopri come creare tipi di pubblico in [!DNL Adobe Target] per eseguire il targeting di dispositivi mobili.
title: Posso indirizzare i visitatori in base alle opzioni mobile?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 73d5c80c-bfa2-4806-8c04-652781b70bf2
TQID: https://experienceleague.adobe.com/oCyCtd21XayR3G4ClrQwyqcrgyxS4nmUONE-iIwavOY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '873'
ht-degree: 23%
---
# Dispositivi mobili {#mobile}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come eseguire il targeting di dispositivi mobili in un pubblico, come funziona il targeting di dispositivi mobili e cosa considerare quando si esegue il targeting di dispositivi specifici.

>[!ENDSHADEBOX]

La categoria [!UICONTROL Mobile] del generatore di pubblico esegue il targeting dei dispositivi mobili in base a parametri quali dispositivo mobile, tipo di dispositivo, fornitore del dispositivo, dimensioni dello schermo e altro ancora.

Ad esempio, per mostrare contenuti diversi agli utenti che visitano una pagina utilizzando un telefono rispetto agli utenti che visitano utilizzando un computer, seleziona il pubblico **[!UICONTROL Mobile]**, quindi seleziona l&#39;opzione **[!UICONTROL Is Mobile Phone]**. È quindi possibile aggiungere dettagli specifici importanti per l’attività, ad esempio il tipo di telefono e le dimensioni dello schermo (in pixel).

## Creare un pubblico che esegue il targeting di dispositivi mobili {#create}

Crea il pubblico per mostrare contenuti diversi ai visitatori in base al dispositivo utilizzato.

1. Nell&#39;interfaccia [!DNL Target], fare clic su **[!UICONTROL Tipi di pubblico]** > **[!UICONTROL Crea pubblico]**.

1. Assegna un nome al pubblico e aggiungi una descrizione facoltativa.

1. Trascina e rilascia **[!UICONTROL Mobile]** nel riquadro generatore di pubblico.

1. Fai clic su **[!UICONTROL Select]**, quindi seleziona una delle seguenti opzioni. È possibile scegliere più proprietà di un dispositivo mobile e più selezioni sono unite con un operatore OR.

   * Nome marketing del dispositivo
   * Modello dispositivo
   * Produttore dispositivo
   * È un dispositivo mobile
   * È un telefono cellulare
   * È un tablet
   * Sistema operativo
   * Altezza schermo (px)
   * Larghezza schermo (px)

   >[!NOTE]
   >
   >Il targeting per gestore di dispositivi mobili è disponibile nelle [impostazioni Geo](/help/main/c-target/c-audiences/c-target-rules/geo.md#geo).

1. (Facoltativo) Imposta regole aggiuntive per il pubblico.

1. Fai clic su **[!UICONTROL Fine]**.

L’illustrazione seguente mostra un pubblico che include i visitatori che utilizzano dispositivi mobili prodotti da Google.

![Targeting di dispositivi mobili](assets/target_mobile.png)

## Come funziona il targeting per dispositivi mobili {#how-it-works}

Il targeting per i dispositivi mobili è fornito da [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester), un servizio di dotMobi. DeviceAtlas è un database completo di dispositivi mobili basato su dati compilati da numerose fonti, inclusi produttori e operatori di rete. Questi dati vengono quindi verificati, confrontati e convalidati per creare un database accurato e di grandi dimensioni per i dispositivi mobili.

Il rilevamento del dispositivo viene eseguito analizzando le stringhe Utente-Agente. Alcuni produttori di dispositivi, come ad esempio Apple, disabilitano questa funzionalità (non forniscono informazioni sufficienti nel documentazione per gli utenti). Ad esempio, i dispositivi Apple non condividono token specifici del modello di dispositivo nell’UA. Di conseguenza, non è possibile rilevare i modelli di iPhone (come iPhone 12 Pro, iPhone 12 e iPhone 11 Pro Max) utilizzando un semplice metodo basato su parole chiave.

### Parametri raccolti per dispositivi Apple {#apple-parameters}

Per rilevare con precisione iPhone e altri dispositivi Apple, [!DNL Target] raccoglie dati aggiuntivi utilizzando i seguenti parametri:

| Parametro | Tipo | Descrizione |
|--- |--- |--- |
| devicePixelRatio | Stringa | Rapporto tra pixel fisici e pixel indipendenti dalla periferica (dips) nel browser. Ad esempio, &quot;1,5&quot; o &quot;2&quot; |
| screenOrientation | Stringa | Il motore JavaScript del dispositivo e del browser supportano l&#39;Orientamento del Dispositivo. Può essere orizzontale o verticale. |
| webGLRenderer | Stringa | Rendering del browser del driver grafico. |

>[!NOTE]
>
>I clienti che utilizzano Mobile SDK non devono eseguire alcuna operazione per applicare questa funzionalità. I clienti che utilizzano at.js devono [eseguire l’aggiornamento alla versione 1.5.0 di at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=it){target=_blank} (o successiva).

I clienti che utilizzano un&#39;integrazione personalizzata (non con at.js o l&#39;SDK mobile) possono raccogliere questi parametri e trasmetterli come parametri mbox.

## Considerazioni {#considerations}

Quando esegui il targeting di dispositivi mobili, considera le seguenti informazioni.

### Targeting di dispositivi con iOS 12.2 o versione successiva

A causa delle nuove modifiche introdotte in iOS 12.2, la creazione di un pubblico con regole definite da **[!UICONTROL Nome marketing dispositivo]** e **[!UICONTROL Modello dispositivo]** che specificano modelli iPhone è interessata. [!DNL Target] non può più eseguire il targeting di utenti che dispongono di iPhone con iOS 12.2 (o versione successiva) installato su di essi. Tuttavia, se tali utenti non dispongono di iOS 12.2 (o versioni successive), il targeting del modello iPhone continua a funzionare correttamente.

L’aggiornamento iOS 12.2 (o versioni successive) non influisce sull’identificazione dei seguenti modelli, poiché questi non supportano l’aggiornamento a iOS 12.2: iPhone, iPhone 3G, iPhone 3GS, iPhone 4, iPhone 4s, iPhone 5, iPhone 5c, iPad, iPad 2, display iPad/Retina, iPad Retina (4a generazione), iPod Touch 4 e iPod Touch 5.

### Targeting di dispositivi con Safari 14.0.2 (o versione successiva)

Quando si utilizzano le regole per dispositivi mobili per eseguire il targeting di dispositivi che eseguono Safari versione 14.0.2 (o successiva) su macOS, a causa di un problema noto che coinvolge gli agenti utente e DeviceAtlas di Apple, [!DNL Target] identifica in modo errato Safari sui dispositivi Mac e iPad. Questo problema sarà affrontato in futuro.

### Script personalizzati che sovrascrivono l’agente utente {#custom-scripts-overwrite-user-agent}

Il targeting del dispositivo mobile si basa sulla stringa dell&#39;agente utente, pertanto qualsiasi script personalizzato nella pagina che modifica `navigator.userAgent` prima che [!DNL Target] lo legga può causare un errore nel targeting del dispositivo.

Se un sito Web dispone di uno script personalizzato che ascolta tutti gli eventi anziché l&#39;evento specifico necessario, lo script potrebbe intercettare involontariamente un evento [!DNL Web SDK] e sovrascrivere `navigator.userAgent`. Di conseguenza, [!DNL Target] riceve informazioni errate sul dispositivo invece del dispositivo effettivo del visitatore e l&#39;esperienza prevista non viene distribuita.

Se il targeting del dispositivo mobile non si comporta come previsto, verificare se eventuali script personalizzati o listener di eventi nella pagina modificano `navigator.userAgent` e definiscono l&#39;ambito di tali listener nel modo più restrittivo possibile in modo che non intercettino involontariamente [!DNL Target] o eventi Web SDK.

## Video di formazione {#training-video}

+++ Creazione di un pubblico

Questo video include informazioni sull’utilizzo delle categorie di pubblico:

* Creazione di un pubblico
* Definizione delle categorie di pubblico

>[!VIDEO](https://video.tv.adobe.com/v/3507776?captions=ita)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-mobile.md}}
