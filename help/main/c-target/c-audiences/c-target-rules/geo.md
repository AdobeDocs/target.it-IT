---
keywords: targeting;a4t;geo;geotargeting;precisione geotargeting;paese;stato;città;codice postale;DMA;gestore telefonia mobile;codici città;codici area geografica;codici paese;codici metropolitana;script profilo;script profilo geotargeting;geotargeting mobile
description: Scopri come creare tipi di pubblico in [!DNL Adobe Target] per indirizzare gli utenti in base alla loro posizione geografica.
title: Posso indirizzare i visitatori in base alla posizione?
feature: Audiences
role: User, Developer
level: Intermediate
solution: Target,Analytics
exl-id: e4a71a4d-e8f3-4f94-a1a7-fd250f4d5095
TQID: https://experienceleague.adobe.com/1ksd0-jtTMia-wqAfr6SxPqGVgd9t17dKSEyYrfYp1U
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1106'
ht-degree: 20%
---
# Geo {#geo}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come eseguire il targeting degli utenti di un pubblico in base alla loro posizione geografica, come è preciso il geotargeting e come utilizzare le informazioni geografiche negli script e nei token di profilo.

>[!ENDSHADEBOX]

I parametri di geolocalizzazione eseguono il targeting di attività ed esperienze in base alla posizione geografica dei visitatori. I visitatori possono essere inclusi o esclusi in base al loro paese, stato/provincia, città, codice postale, latitudine, longitudine, DMA o gestore di telefonia mobile. Questi dati vengono inviati con ogni richiesta [!DNL Target] e si basano sull&#39;indirizzo IP del visitatore. Questi parametri vengono selezionati come qualsiasi altro valore di targeting.

## Creare un pubblico con il geotargeting {#create}

Crea il pubblico da cui includere o escludere i visitatori in base al luogo da cui accedono a un’attività.

1. Nell&#39;interfaccia [!DNL Target], fare clic su **[!UICONTROL Tipi di pubblico]** > **[!UICONTROL Crea pubblico]**.

1. Assegna un nome al pubblico e aggiungi una descrizione facoltativa.

1. Trascina e rilascia **[!UICONTROL Geo]** nel riquadro generatore di pubblico.

1. Fai clic su **[!UICONTROL Seleziona]**, quindi scegli una delle seguenti opzioni:

   * **[!UICONTROL Paese]**
   * **[!UICONTROL Stato]**
   * **[!UICONTROL Città]**
   * **[!UICONTROL Codice postale]**
   * **[!UICONTROL Longitudine]**
   * **[!UICONTROL Latitudine]**
   * **[!UICONTROL DMA]**
   * **[!UICONTROL Gestore di telefonia mobile]**

1. Specifica un operatore e il valore appropriato.

1. (Facoltativo) Imposta regole aggiuntive per il pubblico.

1. Fai clic su **[!UICONTROL Fine]**.

L’illustrazione seguente mostra un pubblico che include gli utenti che accedono all’attività da una latitudine superiore a 44° e una longitudine inferiore a 22°.

![immagine target_geo](assets/target_geo.png)

### Come vengono determinate le informazioni geografiche {#geo-determined}

Le informazioni geografiche di un visitatore sono determinate dall&#39;indirizzo IP di origine di una richiesta di posizione [!DNL Target] (richiesta mbox). La risoluzione IP-to-geo viene eseguita per la prima chiamata di una nuova sessione. Ciò significa che se l’indirizzo IP di un visitatore cambia durante una sessione, le informazioni geografiche si basano ancora sull’indirizzo IP della prima chiamata.

Per **[!UICONTROL Gestore di telefonia mobile]**, [!DNL Target] utilizza i dati di registrazione dell&#39;indirizzo IP (chi possiede il blocco di indirizzi IP) per determinare il gestore di telefonia mobile appropriato utilizzando [codici nazionali (MCC) e codici di rete mobile (MNC)](https://www.mcc-mnc.com).

## Precisione {#accuracy}

La precisione del geotargeting dipende da diversi fattori:

* Le connessioni Wi-Fi sono più accurate delle reti cellulari. Le connessioni di rete basate su stazioni cellulari possono essere meno precise delle connessioni cablate o Wi-Fi.
* Quando un visitatore utilizza una connessione dati cellulare, la precisione della ricerca geografica può essere influenzata dalla posizione, dalla relazione dati del provider con [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester) e da altri fattori.
* L’indirizzo IP di un visitatore potrebbe essere mappato sulla posizione dell’ISP del visitatore, che potrebbe non essere la stessa della posizione effettiva del visitatore.

Alcuni problemi di geolocalizzazione mobile possono essere risolti utilizzando [API di geolocalizzazione](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API).

Nella seguente tabella viene mostrata la precisione delle informazioni geografiche basate su IP da [DigitalEnvoy](https://www.digitalelement.com/solutions/) per connessioni internet cablate o Wi-Fi. La precisione globale supera il 99,9% a livello nazionale e arriva fino al 97% a livello di città. Le informazioni di precisione non si applicano alle reti basate su stazioni cellulari.

| Paese | Stato | Città | Area geografica |
|--- |--- |--- |--- |
| Stati Uniti | 99,99% | 96% | 94% |
| Canada | 99,99% | 96% | 94% |
| Europa | 99,99% |  |  |
| Regno Unito | 99,99% |  | 87% |
| Germania | 99,99% | 95% | 93% |
| Scandinavia | 99% | Circa 90-93% | Circa 84-86% |
| Spagna | 99,99% | Circa 90% | Circa 95-99% |
| Asia | 99% | Circa 94-96% | Circa 90-93% |
| Giappone | 99,99% | Circa 94-96% | Circa 90-93% |
| Australia | 99,99% | 94% | 91% |

## Utilizzare le informazioni geografiche negli script e nei token di profilo {#profile-scripts-tokens}

Le informazioni geografiche possono essere utilizzate negli script di profilo e i valori `profile.geolocation` possono essere utilizzati direttamente come token in offerte, plug-in e altre posizioni.

| Valore | Script di profilo | Token |
| --- | --- | --- |
| Paese | `profile.geolocation.country` | `${profile.geolocation.country}` |
| Stato | `profile.geolocation.state` | `${profile.geolocation.state}` |
| Città | `profile.geolocation.city` | `${profile.geolocation.city}` |
| Codice postale | `profile.geolocation.zip` | `${profile.geolocation.zip}` |
| DMA | `profile.geolocation.dma` | `${profile.geolocation.dma}` |
| Nome dominio | `profile.geolocation.domainName` | `${profile.geolocation.domainName}` |
| Nome ISP | `profile.geolocation.ispName` | `${profile.geolocation.ispName}` |
| Velocità di connessione | `profile.geolocation.connectionSpeed` | `${profile.geolocation.connectionSpeed}` |
| Operatore mobile | `profile.geolocation.mobileCarrier` | `${profile.geolocation.mobileCarrier}` |
| Latitudine | | `${profile.geolocation.latitude}` |
| Longitudine | | `${profile.geolocation.longitude}` |

Ad esempio, un’espressione di destinazione denominata &quot;From North America&quot; (Dal Nord America) può essere scritta con il seguente codice:

`return profile.geolocation.country == 'united states' || profile.geolocation.country == 'canada' || profile.geolocation.country == 'mexico';`

## Domande frequenti sul geotargeting {#faq}

Di seguito sono riportate le domande frequenti sul geotargeting.

+++ Come si specificano latitudine e longitudine?

* I valori di latitudine e longitudine devono essere un valore numerico espresso in gradi.
* I valori di latitudine e longitudine possono avere una precisione massima di cinque cifre decimali.
* Il valore della latitudine deve essere compreso tra -90 e 90.
* Il valore della longitudine deve essere compreso tra -180 e 180.

+++

+++ Come funziona il geotargeting per i dispositivi mobili?

La maggior parte degli utenti di dispositivi mobili accede ai contenuti tramite WiFi, il che significa che il geotargeting basato su IP di [!DNL Target] è accurato come su un desktop. Le connessioni basate su tower celle potrebbero essere meno precise in quanto l&#39;indirizzo IP del visitatore si basa sulla torre in cui viene acquisito il segnale. Alcuni problemi di geolocalizzazione mobile possono essere risolti utilizzando [API di geolocalizzazione](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API).

+++

+++ In che modo la funzione Geo gestisce i visitatori provenienti da AOL?

A causa del modo in cui AOL esegue il proxy del traffico, [!DNL Target] può eseguire il targeting solo a livello di paese. Ad esempio, una campagna indirizzata alla Francia ha come target gli utenti AOL in Francia. Tuttavia, una campagna indirizzata a Parigi non ha come obiettivo gli utenti AOL a Parigi. Per eseguire il targeting specifico degli utenti AOL, imposta il campo region su &quot;aol&quot;. Ad esempio, gli utenti AOL degli Stati Uniti possono essere indirizzati specificando due condizioni di targeting: il paese corrisponde esattamente a &quot;stati Uniti&quot; e la regione corrisponde esattamente a &quot;aol&quot;.

+++

+++ Qual è il livello di dettaglio sulla posizione fornito dal geotargeting?

* Paese: globale
* Stato/provincia/regione: globale
* Città: globale
* Codice postale: Stati Uniti, Germania, Canada
* DMA/ITV (Regno Unito): Stati Uniti, Regno Unito
* Gestore di telefonia mobile: globale

+++

+++ Come possono essere testate le attività come se il visitatore provenisse da una posizione diversa?

* **at.js 1.*x***: sovrascrivere l&#39;indirizzo IP con un indirizzo IP di una posizione diversa utilizzando il parametro URL `mboxOverride.browserIp`. Ad esempio, se un&#39;azienda si trova nel Regno Unito ma la sua campagna globale è indirizzata a visitatori di Auckland in Nuova Zelanda, utilizza lo stile di URL seguente, supponendo che `60.234.0.39` sia un indirizzo IP di Auckland:

  `https://www.mycompany.com?mboxOverride.browserIp=60.234.0.39`

  Cancella i cookie prima di testare l’attività.

  >[!NOTE]
  >
  >`mboxOverride.browserIp` è supportato solo in at.js 1.*x*. Questa funzionalità non è supportata in at.js 2.*x*.

* **at.js 2.*x***: per ignorare l&#39;indirizzo IP con at.js 2.*x*, installa un&#39;estensione del browser o un plug-in (ad esempio X-Forwarded-For Header for Chrome o Firefox). Questa estensione trasmette l’intestazione x-inoltrato-per nelle richieste di pagina.

+++

+++ In che modo territori, come ad esempio Porto Rico e Hong Kong, vengono mappati nella struttura del geotargeting?

Porto Rico, Hong Kong e altri territori vengono considerati valori “Paese” separati.

+++

+++ [!DNL Target] acquisisce (e archivia) informazioni come il codice postale quando l&#39;attività è mirata con funzionalità di targeting di geolocalizzazione?

No, [!DNL Target] utilizza i dati geografici solo durante la sessione, quindi i dati vengono eliminati.

+++

## Video di formazione {#training-video}

+++ Creazione di un pubblico

Questo video include informazioni sull’utilizzo delle categorie di pubblico:

* Creazione di un pubblico
* Definizione delle categorie di pubblico

>[!VIDEO](https://video.tv.adobe.com/v/3507776?captions=ita)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-geo.md}}
