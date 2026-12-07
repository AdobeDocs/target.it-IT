---
keywords: opzioni browser;tipo;tipo di browser;lingua del browser;lingua;versione;versione del browser
description: Scopri come creare tipi di pubblico in [!DNL Adobe Target] per indirizzare l'attività agli utenti che visitano la pagina utilizzando un browser specifico o opzioni specifiche del browser.
title: Posso indirizzare i visitatori in base al tipo di browser?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 8420bbe3-b58a-4ddb-89bb-0265dab6b5fc
TQID: https://experienceleague.adobe.com/D7cLw1OVT61u8SgkjpzEvWylcX1uz14Ia4rf8jAJyXs
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 8f73984fe921e25296d5b7d30f186936c127a3ea
workflow-type: tm+mt
source-wordcount: '831'
ht-degree: 20%
---
# [!UICONTROL Browser] {#browser}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come indirizzare o escludere i visitatori in un pubblico in base al browser utilizzato, alla lingua o alla versione e come sono stati aggiornati gli attributi iPad e iPhone.

>[!ENDSHADEBOX]

La categoria [!UICONTROL Browser] del generatore di pubblico esegue il targeting degli utenti che utilizzano un browser specifico o opzioni specifiche del browser quando visitano una pagina. È possibile indirizza l’attività ai seguenti browser:

* **[!UICONTROL Chrome]**
* **[!UICONTROL Firefox]**
* **[!UICONTROL Safari]**
* **[!UICONTROL Internet Explorer]**
* **[!UICONTROL Microsoft Edge]**
* **[!UICONTROL Opera]**
* [!DNL iPad]
* [!DNL iPhone]

## Scegli come indirizzare i browser {#how-to-target}

Esistono due modi per eseguire il targeting dei browser.

### Pubblico predefinito {#pre-built-audience}

Utilizza il pubblico predefinito per eseguire il targeting solo dei visitatori che utilizzano un browser specifico per visitare il sito. Ad esempio, per un&#39;estensione [!DNL Chrome], eseguire il targeting solo di [!DNL Chrome] utenti.

Quando imposti l’attività, seleziona il browser dall’elenco a discesa. Questa opzione indirizza l’attività solo ai visitatori che utilizzano il browser specificato.

![Utenti Chrome di destinazione](/help/main/c-target/c-audiences/c-target-rules/assets/target-chrome.png)

### Regola di pubblico del browser personalizzato {#customized-rule}

Un pubblico personalizzato è destinato a più browser o imposta regole o esclusioni per specifici browser, versioni o lingue del browser. Questa funzionalità offre una flessibilità significativa quando esegui il targeting di un’attività in base agli attributi del browser.

1. Nell&#39;interfaccia [!DNL Target], fare clic su **[!UICONTROL Tipi di pubblico]** > **[!UICONTROL Crea pubblico]**.

1. Assegna un nome al pubblico e aggiungi una descrizione facoltativa.

1. Trascina e rilascia **[!UICONTROL Browser]** nel riquadro generatore di pubblico.

   ![Regole > Browser](assets/target_browser.png)

1. Fai clic su **[!UICONTROL Select]**, quindi seleziona una delle seguenti opzioni. Per ulteriori informazioni, vedere [Opzioni browser](#browser-options).

   * **Tipo**: Includi o escludi gli utenti che usano un determinato browser.
   * **Lingua:** Includi o escludi alcuni browser impostati per l&#39;utilizzo di lingue specifiche.
   * **Versione:** includi o escludi una determinata versione del browser.

1. (Facoltativo) Imposta regole aggiuntive per il pubblico.

1. Fai clic su **[!UICONTROL Fine]**.

L&#39;esempio seguente mostra un pubblico che include [!DNL Microsoft Edge] utenti nelle versioni 91 o 92:

![Edge 91 o 92](assets/target_edge.png) di destinazione

## Opzioni browser {#browser-options}

Puoi indirizzare o escludere i partecipanti all’attività in base al tipo, alla lingua o alla versione del browser utilizzato. Le opzioni multiple sono collegate con l’operatore O.

| Opzione | Utilizzala per | Operatori |
| --- | --- | --- |
| **[!UICONTROL Tipo]** | Includi o escludi gli utenti che usano un determinato browser. Seleziona uno o più browser. | **[!UICONTROL È uguale a]** esegue il targeting dei browser selezionati. **[!UICONTROL È diverso da]** esclude i browser selezionati. |
| **[!UICONTROL Lingua]** | Includi o escludi alcuni browser impostati per una specifica lingua. Seleziona una o più lingue. | **[!UICONTROL È uguale a]** esegue il targeting delle lingue del browser selezionate. **[!UICONTROL Does not equal]** esclude le lingue del browser selezionate. |
| **[!UICONTROL Versione]** | Includi o escludi una determinata versione del browser. | **[!UICONTROL Uguale a]**, **[!UICONTROL Diverso da]**, **[!UICONTROL Maggiore di]**, **[!UICONTROL Maggiore o uguale a]**, **[!UICONTROL Minore di]** e **[!UICONTROL Minore o uguale a]** |

### Lingua {#language}

Ad esempio, se un’offerta è disponibile solo in inglese, esegui il targeting dei browser con la lingua impostata su Inglese. In alternativa, se una pagina non è abilitata per il doppio byte, escludere i browser impostati sulle lingue dell&#39;Asia orientale.

L’inclusione o l’esclusione in base alla lingua del browser può permetterti di definire meglio i visitatori a cui ti rivolgi rispetto a parametri basati sulla località geografica nei casi in cui la lingua riveste un ruolo più importante della posizione geografica. Ad esempio, per offrire un articolo scritto in inglese, effettua il targeting nei paesi di lingua inglese o rivolgiti a browser impostati per l’inglese. Con il targeting in base al browser, l’articolo sarà disponibile per gli anglofoni che si collegano da paesi in cui l’inglese non è la lingua principale.

È possibile eseguire o escludere il targeting delle seguenti lingue del browser: inglese, francese, tedesco, giapponese, coreano, portoghese, russo, spagnolo e cinese tradizionale.

### Versione {#version}

Ad esempio, se una pagina non viene visualizzata correttamente in [!DNL Internet Explorer] versione 11 o precedente, crea un pubblico che escluda tali versioni. Imposta una regola in cui il tipo di browser è uguale a [!DNL Internet Explorer] e aggiungi una seconda regola in cui la versione è minore o uguale a 11.

In questo campo di testo è possibile immettere solo le versioni principali. La versione specificata include tutte le eventuali versioni secondarie di tale versione principale. Ad esempio, se si specifica la versione 10, sono inclusi anche i visitatori della versione 10.1.

### Tipi di pubblico creati tramite l&#39;interfaccia utente [!DNL Target] {#ui}

In futuro sarà possibile utilizzare le seguenti impostazioni:

* **Per le corrispondenze del browser[!DNL Apple]**: **[!UICONTROL Mobile]** > **[!UICONTROL Device Vendor]** **[!UICONTROL matches]** [!DNL Apple]

  ![Apple](/help/main/r-release-notes/assets/apple.png)

* **Per le corrispondenze del browser con il tablet**: **[!UICONTROL Mobile]** > **[!UICONTROL is Tablet]** > **[!UICONTROL true]**

  ![Il dispositivo mobile è un tablet](/help/main/r-release-notes/assets/is-tablet.png)

* **Per il browser corrisponde a iPad**: **[!UICONTROL Mobile]** > **[!UICONTROL Device Marketing Name]** **[!UICONTROL corrisponde]** [!DNL iPad] con un contenitore And con **[!UICONTROL Mobile]** > **[!UICONTROL Is Tablet]** is [!DNL true]

  ![iPad](/help/main/r-release-notes/assets/ipad.png)

* **Per il browser corrisponde a iPhone**: **[!UICONTROL Mobile]** > **[!UICONTROL Device Marketing Name]** **[!UICONTROL corrisponde]** [!DNL iPhone] con un contenitore And con **[!UICONTROL Mobile]** > **[!UICONTROL Is Mobile Phone]** is [!DNL true]

  ![iPhone](/help/main/r-release-notes/assets/iphone.png)

Sono possibili molte altre impostazioni, ad esempio quando le condizioni vengono negate. Esempi di condizioni negate includono:

* **Per il browser non corrisponde a iPhone**: **[!UICONTROL Mobile]** > **[!UICONTROL Device Vendor]** **[!UICONTROL non corrisponde]** **[!UICONTROL Apple]** con un contenitore Or con **[!UICONTROL Mobile]** > **[!UICONTROL Is Mobile Phone]** is **[!UICONTROL false]**

  ![Non telefono cellulare](/help/main/r-release-notes/assets/mobile-phone-false.png)

* **Per il browser non corrisponde a iPad**: **[!UICONTROL Mobile]** > **[!UICONTROL Device Vendor]** **[!UICONTROL non corrisponde]** **[!UICONTROL Apple]** con un contenitore Or con **[!UICONTROL Mobile]** > **[!UICONTROL Is Tablet]** is **[!UICONTROL false]**

  ![Non tablet](/help/main/r-release-notes/assets/tablet-false.png)

### Tipi di pubblico creati mediante script di profilo {#profile-scripts}

Se `user.browserType` viene utilizzato in tipi di pubblico legacy [!DNL Target Classic] o in script di profilo, apporta le seguenti modifiche:

* **BrowserType è iPhone:** Sostituisci `user.browserType=="iphone"` con `profile.mobile.deviceVendor == "Apple" && profile.mobile.isMobilePhone`.
* **BrowserType non è iPhone:** Sostituisci `user.browserType!="iphone"` con `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isMobilePhone`.
* **BrowserType è iPad:** Sostituisci `user.browserType=="ipad"` con `profile.mobile.deviceVendor == "Apple" && profile.mobile.isTablet`.
* **BrowserType non è iPad:** Sostituisci `user.browserType!="ipad"` con `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isTablet`.

## Video di formazione {#training-video}

+++ Creazione di un pubblico

Questo video include informazioni sull’utilizzo delle categorie di pubblico:

* Creazione di un pubblico
* Definizione delle categorie di pubblico

>[!VIDEO](https://video.tv.adobe.com/v/3507776?captions=ita)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-browser.md}}
