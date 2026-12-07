---
keywords: script di profilo;attributi degli script di profilo;best practice per gli script di profilo;debug;eseguire il debug;script;script di profilo;attributi;attributo;parametro
description: Scopri gli attributi specifici del visitatore memorizzati nel suo profilo in modo da fornire informazioni che puoi usare nelle attività di Adobe [!DNL Target].
title: Cosa sono gli attributi del profilo?
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: 6c689629-bbd3-461e-9a68-5b16d4eb4250
TQID: https://experienceleague.adobe.com/jW4BCxf12N2GRN4ZsxNR1xBd0upkEc-FjuTEQ4KvKis
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '2439'
ht-degree: 53%
---
# Attributi del profilo {#profile-attributes}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri gli attributi di profilo specifici del visitatore in [!DNL Adobe Target], come creare ed eseguire il debug degli script di profilo, nonché le best practice e il riferimento JavaScript per gli script.

>[!ENDSHADEBOX]

Gli attributi del profilo in [!DNL Adobe Target] sono parametri specifici di un visitatore. Questi attributi vengono memorizzati nel profilo del visitatore in modo da fornire informazioni che è possibile utilizzare nelle attività.

Un profilo utente contiene informazioni demografiche e comportamentali relative a un visitatore di una pagina web. Queste informazioni possono includere età, genere, prodotti acquistati, ultima visita e così via. [!DNL Target] utilizza queste informazioni per personalizzare il contenuto fornito al visitatore. Quando un visitatore naviga nel sito web o ritorna per un’altra sessione, puoi usare gli attributi del profilo salvati per presentargli contenuti specifici oppure per registrare informazioni per filtrare i segmenti.

## Tipi di attributi del profilo {#attribute-types}

Sono disponibili i seguenti tipi di attributi di profilo:

| Tipo di parametro | Descrizione |
|--- |--- |
| mbox | Passaggio diretto attraverso il codice della pagina quando viene creata la mbox. Vedi [Trasmettere parametri a una mbox globale](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=it){target=_blank}.<P>**Nota**: [!DNL Target] ha un limite di 50 attributi di profilo univoci per chiamata mbox. Se devono essere passati più di 50 attributi di profilo a [!DNL Target], passarli utilizzando il metodo **[!UICONTROL API aggiornamento profilo]**. Per ulteriori informazioni, vedere [Aggiorna profili](https://experienceleague.adobe.com/docs/target-dev/developer/api/profile-apis/profile-api-overview.html?lang=it){target=_blank}. |
| Profilo | Definito direttamente con uno snippet di codice JavaScript. Questi snippet possono memorizzare i totali correnti come il denaro totale speso dal consumatore e sono eseguiti dietro ogni richiesta mbox. Consulta [Script di profilo](#profile-scripts). |

## Script di profilo {#profile-scripts}

Definizione di un attributo di script del profilo con il relativo frammento di codice JavaScript associato. Gli script di profilo acquisiscono gli attributi del visitatore in più visite. Si tratta di snippet di codice definiti in [!DNL Target] mediante una forma di JavaScript lato server. Ad esempio, uno script di profilo può acquisire la frequenza con cui un visitatore visita il sito e quando è stata effettuata l’ultima visita.

Gli script di profilo sono diversi dai parametri di profilo. I parametri di profilo acquisiscono informazioni sui visitatori utilizzando l’implementazione del codice mbox di [!DNL Target].

### Creare uno script di profilo {#create}

Crea uno script di profilo per acquisire un attributo visitatore con uno snippet di codice JavaScript. Gli script di profilo sono disponibili nella scheda **[!UICONTROL Tipi di pubblico]** nell&#39;interfaccia [!DNL Target].

1. Fai clic su **[!UICONTROL Tipi di pubblico]** > **[!UICONTROL Script di profilo]**.

   ![Scheda Script di profilo](/help/main/c-target/c-visitor-profile/assets/create-script.png)

1. Scegliere una delle opzioni seguenti:

   * **Crea un nuovo script di profilo:** Fai clic su **[!UICONTROL Crea script]**, quindi scrivi lo script.

     ![Finestra di dialogo Crea script profilo](/help/main/c-target/c-visitor-profile/assets/profile-script.png)

   * **Copia uno script di profilo esistente:** Dall&#39;elenco **[!UICONTROL Script di profilo]**, fare clic sul menu avanzato dello script desiderato, quindi su **[!UICONTROL Duplica]**. La copia può quindi essere modificata per creare uno script di profilo simile.

     ![Finestra di dialogo Crea script profilo](/help/main/c-target/c-visitor-profile/assets/profile-script-2.png)

### Esecuzione degli script di profilo {#how-scripts-run}

Gli script di profilo eseguono dei “catcher” per acquisire attributi di profilo per ogni richiesta di posizione. Quando viene ricevuta una richiesta di posizione, [!DNL Target] determina l’attività da eseguire e visualizza il contenuto appropriato per l’attività e l’esperienza. [!DNL Target] tiene inoltre traccia del successo dell’attività ed esegue eventuali script di profilo pertinenti. Questo processo consente di tenere traccia di informazioni sulla visita: la posizione del visitatore, l’ora del giorno, quante volte ha visitato il sito, se ha effettuato acquisti in passato e così via. Queste informazioni vengono quindi aggiunte al profilo del visitatore per monitorare meglio l’attività del visitatore sul sito.

Gli attributi degli script di profilo hanno il tag `user.` inserito prima del nome dell’attributo. Ad esempio:

```
if (mbox.name == 'Track_Interest') { 
    if (profile.get('model') == "A5" &&; profile.get('subcat') == "KS6") { 
        return (user.get('A5KS6') || 0) + 1; 
    } 
}
```

Considera le seguenti informazioni:

* Fai riferimento agli attributi dello script di profilo (incluso se stesso) nel codice con `user.get('parameterName')`.
* Salva le variabili che possono essere accessibili alla successiva esecuzione dello script (alla successiva richiesta mbox) con `user.setLocal('variable_name', 'value')`. Fai riferimento alla variabile con `user.getLocal('variable_name')`. Questo processo è utile per le situazioni che richiedono la data e l’ora dell’ultima richiesta.

  Questi valori persistono come uno script di profilo, ma sono accessibili solo all’interno dello script in cui sono stati impostati.

* I parametri e i valori sono soggetti a distinzione maiuscole/minuscole. Usa le stesse maiuscole e minuscole dei parametri e dei valori ricevuti durante l’attività o il test.
* Per ulteriori informazioni sulla sintassi JavaScript, vedere il riferimento a [JavaScript per i parametri del profilo di script](#javascript-reference).
* Il parametro rimane nel profilo dopo aver disabilitato lo script. Gli utenti i cui profili contengono già un parametro utilizzato nel pubblico di un’attività si qualificano in tale attività.
* Non è possibile eliminare gli script di profilo mentre sono utilizzati in un’attività.
* La creazione di script di profilo dipendenti che utilizzano il risultato di uno script di profilo in un altro script di profilo non è consigliata. L’ordine di esecuzione dello script di profilo non è garantito.

### Schede informative sugli script di profilo {#info-cards}

Le schede a comparsa contenenti le informazioni sullo script di profilo, simili alle schede informative, mostrano le attività che fanno riferimento allo script di profilo selezionato, insieme ad altri metadati. Per aprire una scheda, fai clic sull&#39;icona **[!UICONTROL Informazioni]** per lo script di profilo desiderato nell&#39;elenco (**[!UICONTROL Tipi di pubblico]** > **[!UICONTROL Script di profilo]**).

La scheda **[!UICONTROL Informazioni script]** contiene il nome, la descrizione e il codice dello script di profilo.

![Scheda di informazioni Script di profilo](assets/profile_script_info_card.png)

La scheda **[!UICONTROL Utilizzo script]** mostra i tipi di pubblico e le attività che fanno riferimento allo script di profilo selezionato. Fare clic su **[!UICONTROL Visualizza dettagli completi]** per aprirlo.

![Scheda di informazioni Script di profilo > scheda Utilizzo script](assets/profile_script_info_card_usage_tab.png)

>[!NOTE]
>
>Nella scheda **[!UICONTROL Utilizzo script]** non vengono visualizzate le attività che fanno riferimento allo script di profilo selezionato nelle situazioni seguenti:
>
> * L&#39;attività è nello stato **[!UICONTROL Bozza]**.
> * Il contenuto o l’offerta utilizzati nell&#39;attività impiegano variabili di script (un’offerta in linea all’interno dell’attività o un’offerta nella libreria Offerte).

### Script di profilo disabilitati da Target {#disabled}

[!DNL Target] disabilita automaticamente gli script di profilo in determinate situazioni, ad esempio se richiedono troppo tempo o hanno troppe istruzioni.

Quando uno script di profilo è disabilitato, accanto allo script di profilo nell&#39;interfaccia utente di Target viene visualizzata un&#39;icona di avviso gialla ![immagine &lbrace;profile_script_invalid](assets/profile_script_invalid.png), come illustrato di seguito:

Al passaggio del mouse puoi visualizzare dettagli sugli errori, come illustrato di seguito:

![immagine profile_script_hover](assets/profile_script_hover.png)

Il sistema disabilita gli script di profilo in alcune circostanze. I motivi più frequenti sono:

* Viene fatto riferimento a una variabile non definita.
* Riferimento a un valore non valido. Questo errore è spesso causato dal riferimento a valori URL e ad altri dati immessi dall’utente senza una corretta convalida.
* Troppe istruzioni JavaScript utilizzate. [!DNL Target] ha un limite di 2.000 istruzioni JavaScript per ogni script, ma questo limite non può essere calcolato leggendo manualmente il JavaScript. Ad esempio, Rhino tratta tutte le chiamate di funzione e le chiamate “nuove” come 100 istruzioni. Qualsiasi chiamata a qualsiasi funzione richiede 100 istruzioni. Inoltre, la dimensione dei dati immessi, ad esempio i valori URL, può influire sul conteggio delle istruzioni.
* Gli elementi evidenziati nella sezione [best practice](#best) non sono seguiti.

## Best practice {#best}

Le seguenti linee guida aiutano a scrivere script di profilo semplificati che hanno esito negativo in modo da consentire l’elaborazione degli script senza forzare l’arresto degli script di sistema. Queste linee guida derivano da best practice che si sono dimostrate efficaci e che devono essere applicate insieme ai principi e alle raccomandazioni della comunità di sviluppo di Rhino.

### Scrittura di script semplici {#write-simple}

* Impostare il valore dello script corrente su una variabile locale nello script utente e impostare un failover su una stringa vuota.
* Convalida la variabile locale verificando che non si tratti di una stringa vuota.
* Utilizza funzioni di manipolazione basate su stringhe invece di espressioni regolari.
* Utilizzare limitato per i loop invece di quelli aperti per o mentre i loop.
* Mantieni gli script di profilo piccoli e il più semplici possibile.
* Evita espressioni regolari o utilizza solo espressioni regolari semplici. Anche le espressioni semplici possono richiedere molte istruzioni per la valutazione.
* In un’espressione regex, non è quasi mai necessario iniziare con punto-asterisco (ad esempio: `/.*match/`, `/a|.*b/`). La ricerca regex inizia da tutte le posizioni in una stringa (a meno che non sia delimitata con `^`), e punto-asterisco è quindi implicito. L’esecuzione dello script può essere interrotta se a un’espressione regex corrispondono dati di input sufficientemente lunghi (anche solo di qualche centinaia di caratteri).
* Evita la ricorsione.
* Se gli script di profilo diventano troppo complessi, puoi utilizzare al loro posto i [token di risposta](/help/main/administrating-target/response-tokens.md).

### Restare entro i limiti {#limits}

Gli script di profilo possono eseguire un numero limitato di istruzioni. Il conteggio del numero di istruzioni non è ovvio, ma gli script che superano le 2.000 istruzioni vengono disattivati automaticamente.

| Limite | Valore |
| --- | --- |
| Caratteri in uno script | Non superare 1,300 |
| Ciclo iterazioni in uno script | Non superare i 50 |
| Istruzioni JavaScript per script | Non superare i 2.000. Per il conteggio delle istruzioni, vedi [Script di profilo disabilitati da Target](#disabled). |
| istruzioni JavaScript in totale | [!DNL Adobe] consiglia meno di 5.000 |
| Script di profilo attivi | Non deve superare i 300 |

Presta attenzione non solo alle prestazioni di uno script, ma anche alle prestazioni combinate di tutti gli script. Ogni script viene eseguito con ogni singola chiamata mbox, in modo da eseguire solo il numero di script necessario.

### Errori di test e gestione {#test-failures}

* Script di profilo di test delle prestazioni prima di aggiungerli a [!DNL Target]. Tutti gli script di profilo vengono eseguiti dietro ogni richiesta mbox. Se gli script di profilo non vengono eseguiti correttamente, l’esecuzione delle richieste mbox richiede più tempo, il che può influire sul traffico e sulla conversione.
* In caso di esito negativo, racchiudi lo script in un try/catch.

Per ulteriori informazioni, consulta la documentazione sul motore JS Rhino.

## Debug degli script di profilo {#debug}

>[!NOTE]
>
>L’uso di [!DNL console.log] all’interno di uno script di profilo non genera il valore del profilo, perché gli script di profilo vengono eseguiti dal lato server.

Per eseguire il debug degli script di profilo possono essere utilizzati i seguenti metodi:

* **Aggiungi script di profilo come token di risposta:** In [!DNL Target], fai clic su **[!UICONTROL Amministrazione]**, fai clic su **[!UICONTROL Token di risposta]**, quindi abilita lo script di profilo per eseguire il debug.

  Ogni volta che viene caricata una pagina del sito con [!DNL Target], parte della risposta di [!DNL Target] contiene il valore dello script di profilo specificato, come illustrato di seguito:

  ![immagine debug_profile_script_1](assets/debug_profile_script_1.png)

* **Utilizza lo strumento di debug mboxTrace:** Questo metodo richiede un token di autorizzazione che può essere generato facendo clic su **[!UICONTROL Target]** > **[!UICONTROL Amministrazione]** > **[!UICONTROL Implementazione]** > **[!UICONTROL Genera token di autorizzazione]** nella sezione **[!UICONTROL Strumenti di debug]**.

  Quindi aggiungi questi due parametri all&#39;URL della pagina dopo il &quot;?&quot;: `mboxTrace=window&authorization=YOURTOKEN`.

  L’aggiunta di questi parametri fornisce qualche informazione in più rispetto al token di risposta, perché mostra un’istantanea del profilo precedente all’esecuzione e una successiva. Vengono inoltre visualizzati tutti i profili disponibili.

  ![immagine debug_profile_script_2](assets/debug_profile_script_2.png)

## Acquisire dati da un livello dati {#data-layer}

Gli script di profilo non sono in grado di leggere direttamente una pagina, inclusa una pagina che risiede in un livello dati, perché vengono eseguiti dal lato server. I dati devono essere trasmessi tramite una richiesta mbox o altri [metodi per ottenere dati in Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=it){target=_blank}. Una volta che i dati sono in [!DNL Target], gli script di profilo possono leggerli come un parametro mbox o un parametro di profilo.

## Riferimento JavaScript per i parametri del profilo di script {#javascript-reference}

È necessaria una conoscenza di base di JavaScript per utilizzare in modo efficace i parametri del profilo di script. Questa sezione funge da riferimento rapido per questa funzionalità.

I parametri del profilo di script si trovano nella scheda mbox/profiles. È possibile scrivere programmi JavaScript che restituiscano qualsiasi tipo di JavaScript (stringa, numero intero, matrice e così via).

### Esempi di parametri di profilo di script {#examples}

**Nome:** *user.recency*

```
var dayInMillis = 3600 * 24 * 1000;
if (mbox.name == 'orderThankyouPage') {
    user.setLocal('lastPurchaseTime', new Date().getTime());
}
var lastPurchaseTime = user.getLocal('lastPurchaseTime');
if (lastPurchaseTime) {
    return ((new Date()).getTime() - lastPurchaseTime) / dayInMillis;
}
```

Crea una variabile per il giorno misurato in millisecondi. Se il nome della mbox è `orderThankyouPage`, imposta un attributo locale (invisibile) del profilo utente denominato `lastPurchaseTime` per mostrare il valore della data e dell’ora corrente. Il valore dell’ultimo orario di acquisto viene letto e, se è definito, [!DNL Target] restituisce il tempo trascorso dall’ultimo acquisto, diviso per il numero di millisecondi in un giorno (che si traduce nel numero di giorni dall’ultimo acquisto).

**Nome:** *user.frequency*

```
var frequency = user.get('frequency') || 0;
if (mbox.name == 'orderThankyouPage') {
    return frequency + 1;
}
```

Crea una variabile denominata `frequency`, inizializzandola al valore precedente oppure a 0, in assenza di un valore precedente. Se il nome della mbox è `orderThankyouPage`, viene restituito il valore incrementale.

**Nome:** *user.monetaryValue*

```
var monetaryValue = user.get('monetaryValue') || 0;
if (mbox.name == 'orderThankyouPage') {
    return monetaryValue + parseInt(mbox.param('orderTotal'));
}
```

Crea una variabile chiamata `monetaryValue`, che cerca il valore corrente per un visitatore specificato (o impostata su 0 in assenza di un valore precedente). Se il nome della mbox è `orderThankyouPage`, viene restituito nuovo valore monetario aggiungendo il precedente e il valore del parametro `orderTotal` trasmesso alla mbox.

**Nome:** adobeQA

```
if (page.param("adobeQA"))
     return page.param("adobeQA");
else if (page.param("adobeqa"))
     return page.param("adobeqa");
else if (mbox.param("adobeQA"))
     return mbox.param("adobeQA");
```

Crea una variabile denominata `adobeQA` per monitorare un utente per il [Controllo di qualità attività](/help/main/c-activities/c-activity-qa/activity-qa.md).

### Oggetti e metodi {#objects}

I parametri del profilo di script possono fare riferimento agli oggetti e ai metodi seguenti:

| Oggetto o metodo | Dettagli |
| --- | --- |
| `page.url` | L’URL corrente. |
| `page.protocol` | Il protocollo utilizzato per la pagina (http o https). |
| `page.domain` | Il dominio dell’URL corrente (tutto ciò che precede la prima barra). Ad esempio, `www.acme.com` in `http://www.acme.com/categories/men_jeans?color=blue&size=small`. |
| `page.query` | La stringa di query per la pagina corrente. Tutto ciò che segue il segno “?”. Ad esempio, `blue&size=small` in `http://www.acme.com/categories/mens_jeans?color=blue&size=small`. |
| `page.param('<par_name>')` | Il valore del parametro indicato da `<par_name>`. Ad esempio, per l&#39;URL `http://www.google.com/search?hl=en& q=what+is+asdf&btnG=Google+Search`, `page.param('hl')` restituisce &quot;en&quot;. |
| `page.referrer` | Le stesse operazioni di cui sopra valgono per la pagina di provenienza e quella di destinazione (ad esempio, referrer.url è l’indirizzo URL della pagina di provenienza). |
| `landing.url`, `landing.protocol`, `landing.query` e `landing.param` | Simile a quella della pagina, ma per la pagina di destinazione.<P>Affinché l’URL della pagina di destinazione funzioni come previsto, imposta la variabile `context` > `browser` > `host`. |
| `mbox.name` | Il nome della mbox attiva. |
| `mbox.param('<par_name>')` | Un parametro mbox in base al nome specificato nella mbox attiva. |
| `profile.get('<par_name>')` | Il parametro del profilo utente creato dal client in base al nome `<par_name>`. Ad esempio, se l’utente imposta un parametro di profilo denominato “gender”, il valore può essere estratto utilizzando &quot;profile.gender&quot;. Restituisce il valore del “`profile.<par_name>`” impostato per il visitatore corrente; restituisce null se non è stato impostato alcun valore. Tieni presente che `profile.get(<par_name>)` è qualificato come chiamata di funzione. |
| `user.get('<par_name>')` | Restituisce il valore del “`user.<par_name>`” impostato per il visitatore corrente; restituisce null se non è stato impostato alcun valore. |
| `user.categoryAffinity` | Restituisce il nome della categoria migliore. |
| `user.categoryAffinities` | Restituisce un array con le categorie migliori. |
| `user.isFirstSession` | Restituisce true se è la prima sessione del visitatore. |
| `user.browser` | Restituisce l’agente utente nell’intestazione HTTP. Ad esempio, una destinazione espressione può essere impostata solo per gli utenti Safari: `if (user.browser != null && user.browser.indexOf('Safari') != -1) { return true; }` |

### Operatori comuni {#operators}

Tutti gli operatori JavaScript standard sono presenti e utilizzabili. Gli operatori JavaScript possono essere utilizzati su stringhe e numeri (e su altri tipi di dati). Una rapida descrizione:

| Operatore | Descrizione |
| --- | --- |
| `==` | Indica uguaglianza. È vero se gli operandi da entrambe le parti sono uguali. |
| `!=` | Indica disuguaglianza. È vero se gli operandi da entrambe le parti non sono uguali. |
| `<` | Indica che la variabile a sinistra è inferiore alla variabile a destra. Restituisce false se le variabili sono uguali. |
| `>` | Indica che la variabile a sinistra è maggiore della variabile a destra. Restituisce false se le variabili sono uguali. |
| `<=` | Come `<` a meno che le variabili non siano uguali, nel qual caso restituisce true. |
| `>=` | Come `>` a meno che le variabili non siano uguali, nel qual caso restituisce true. |
| `&&` | Stabilisce una relazione logica di tipo “AND” tra le espressioni alla sua sinistra e alla sua desta: restituisce true solo quando entrambe le parti sono vere (in caso contrario restituisce false). |
| `\|\|` | Stabilisce una relazione logica di tipo “OR” tra le espressioni alla sua sinistra e alla sua desta: restituisce true solo quando una delle parti è true (in caso contrario restituisce false). |
| `//` | Controlla se l&#39;origine contiene tutti gli elementi del formato booleano di destinazione (origine array, destinazione array).<br>`//` estrae la sottostringa dalla destinazione (corrispondente a regexp) e la decodifica `Array/*String*/ decode(String encoding, String regexp, String target)`.<br>La caratteristica supporta anche l&#39;uso di valori stringa costanti, raggruppamenti (`condition1 \|\| condition2) && condition3`) ed espressioni regolari (`/[^a-z]$/.test(landing.referring.url)`). |

## Video di formazione {#training-video}

+++ Script di profilo

Questo video include informazioni sull’utilizzo e la creazione di script di profilo:

* Cos’è uno script di profilo
* Differenza tra script di profilo e parametro di profilo
* Creare uno script di profilo semplice
* Utilizzare il menu Token disponibile per accedere alle opzioni disponibili
* Abilitare e disabilitare gli script di profilo

>[!VIDEO](https://video.tv.adobe.com/v/3507913?captions=ita)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-profile-parameters.md}}
