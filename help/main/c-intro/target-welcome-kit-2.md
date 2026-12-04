---
keywords: kit di benvenuto;kit di benvenuto target;intro;introduzione;guida introduttiva
description: Dai uno sguardo ad alto livello ad Adobe Target. Scopri le attività, i canali, l’implementazione, le integrazioni disponibili e altro ancora.
title: 'Capitolo 2: panoramica di Target'
feature: Overview
role: User
level: Beginner
exl-id: 19238d4c-b7e1-418d-96e5-c46a3769f7bf
TQID: 'https://experienceleague.adobe.com/nPXW07lMjkfeUeuElqoTVYd7-JG7N7uVVZ-m9cOKE8w'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f599e456-545c-47e5-8e50-b7dfe3579517
    internal-label: Governance and control
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: a94ced60-8199-4549-b453-ede2acb4101e
    internal-label: Hybrid implementation
  - id: b06652e6-189f-46a9-90c5-677f6d9cc699
    internal-label: Adobe Admin Console for Enterprise
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2464'
ht-degree: 17%
---

# Capitolo 2: panoramica di Target {#welcome-kit-2}

>[!BEGINSHADEBOX]

**In questa pagina:** Ottieni una panoramica di alto livello di [!DNL Adobe Target]: funzionalità, canali, opzioni di implementazione, elementi di attività, strumenti di creazione attività, funzionalità di governance e integrazioni.

>[!ENDSHADEBOX]

Questo capitolo offre una panoramica di alto livello di [!DNL Adobe Target]: le sue funzionalità chiave, i punti di contatto del brand in cui può essere utilizzato, le opzioni di implementazione, le funzioni e i flussi di lavoro importanti dell&#39;interfaccia utente, le funzioni di governance e il suo ruolo generale in [!DNL Adobe Experience Cloud].

>[!NOTE]
>
>A meno che non siano indicati come funzionalità di [!DNL Adobe Target Premium], gli elementi descritti in questo capitolo sono disponibili sia con [!DNL Adobe Target Premium] che con [!DNL Adobe Target Standard]. Per ulteriori informazioni su Target, vedi [Introduzione a Target](/help/main/c-intro/intro.md).

## Capacità e attività

I test e la personalizzazione sono i due tipi di funzionalità che [!DNL Target] offre durante la creazione di un&#39;&quot;attività&quot;. Il termine &quot;test&quot; a volte viene utilizzato in modo intercambiabile con &quot;ottimizzazione&quot; e &quot;personalizzazione&quot; con &quot;targeting&quot;.

In un’attività di test, una variante di un’esperienza digitale viene confrontata con una o più altre varianti per scoprire quella che determina l’azione desiderata dal maggior numero di visitatori. [!DNL Target] offre le seguenti funzionalità di test: Test A/B, Multivariate testing (MVT) e Allocazione automatica.

Un’attività di personalizzazione offre un’esperienza digitale personalizzata per un gruppo specifico di visitatori o per ogni singolo visitatore. [!DNL Target] offre le seguenti funzionalità di personalizzazione: Targeting esperienza, Targeting automatico, Automated Personalization e Consigli.

| Tipo di attività | Dettagli |
|---|---|
| Test A/B | Confronta due o più varianti di esperienze o offerte su un sito web o su un altro punto di contatto digitale del cliente per vedere quale variazione migliora maggiormente le misure aziendali chiave durante un periodo di test pre-specificato. I test A/B sono particolarmente adatti per modifiche di grandi dimensioni, ad esempio nuovi layout di pagine web, diversi approcci alla navigazione del sito o per trattamenti drasticamente diversi dei singoli elementi di un’esperienza digitale come copia, immagini e pulsanti call-to-action. [Per saperne di più](/help/main/c-activities/t-test-ab/test-ab.md). |
| Allocazione automatica | Identifica l’esperienza con le prestazioni migliori tra due o più esperienze e ridistribuisce automaticamente più traffico per aumentare le conversioni, mentre il test continua a essere eseguito e ad apprendere. Utilizza l&#39;intelligenza artificiale fornita da [!DNL Adobe AI]. [Per saperne di più](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md). |
| Targeting automatico<br>(Premium) | Utilizza [!DNL Adobe AI] in [!DNL Target] per determinare e fornire la migliore di più esperienze a ogni visitatore, in base al profilo del singolo cliente e al comportamento dei visitatori precedenti con profili simili. Il Targeting automatico consente la personalizzazione su larga scala. [Per saperne di più](/help/main/c-activities/auto-target/auto-target-to-optimize.md). |
| Automated Personalization<br>(Premium) | Utilizza algoritmi di apprendimento automatico avanzati e automazione basati su [!DNL Adobe AI] per rivedere diverse combinazioni di immagini, copie e altri elementi in un&#39;offerta e fornire la migliore combinazione a ogni visitatore, in base al migliore raggiungimento degli obiettivi aziendali, come un aumento delle conversioni o dei ricavi per visitatore. [Per saperne di più](/help/main/c-activities/t-automated-personalization/automated-personalization.md). |
| Targeting esperienza (XT) | Fornisce contenuti a un pubblico specifico, in base a una serie di regole e criteri definiti dall&#39;utente. **[!UICONTROL Targeting esperienza]** è utile per indirizzare un&#39;esperienza o un contenuto specifico a un determinato pubblico quando il pubblico è noto per essere prezioso e c&#39;è un buon senso di quale esperienza risuona con esso. [Per saperne di più](/help/main/c-activities/t-experience-target/experience-target.md). |
| Multivariate Testing (MVT) | Confronta tutte le possibili combinazioni di varianti di elementi in una pagina o esperienza digitale, ad esempio tre diverse immagini di sfondo, due varianti di copia e due diversi colori di pulsante. MVT determina quale combinazione funziona meglio per un pubblico specifico e quali elementi influiscono maggiormente sui risultati. [Per saperne di più](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md). |
| Consigli<br>(Premium) | Utilizza [!DNL Adobe AI] per suggerire automaticamente prodotti o contenuti che potrebbero interessare ai clienti, in base alla loro attività precedente e a quella di altri clienti. [Per saperne di più](/help/main/c-recommendations/recommendations.md). |

Per informazioni più approfondite su quando e come utilizzare ciascuna funzionalità, consulta [Tipi di attività di Target](/help/main/c-activities/target-activities-guide.md).

## Canali

[!DNL Target] può testare e personalizzare le esperienze digitali sui punti di contatto digitali tradizionali, ad esempio un sito Web, un sito mobile e un&#39;app mobile, nonché su punti di contatto quali chioschi, e-mail, dispositivi IoT, console di gioco e assistenti vocali come Alexa e Cortana. Molte aziende iniziano sul loro sito web. Tuttavia, ricerche recenti indicano che più persone visitano i brand dai loro dispositivi mobili, quindi l’ottimizzazione dei canali mobili è ora essenziale. Idealmente, le esperienze di un visitatore sono collegate in tutti i punti di contatto per offrire un’esperienza fluida e coerente.

| Canale | Dettagli |
|---|---|
| Sito web | [!DNL Target] può eseguire attività di test A/B, Multivariate Testing, Targeting esperienza, Allocazione automatica, Targeting automatico, Automated Personalization e Consigli su pagine di siti Web mobili e applicazioni a pagina singola (SPA) e multipagina per migliorare il coinvolgimento di visitatori e clienti, aumentare le conversioni e far crescere i ricavi. |
| Web per dispositivi mobili | [!DNL Target] può eseguire tutti gli stessi tipi di attività di un sito Web sulle pagine di siti Web mobili, per migliorare in modo simile il coinvolgimento di visitatori e clienti, aumentare le conversioni e far crescere i ricavi. |
| App mobile | [!DNL Target] può testare e personalizzare le esperienze delle app mobili in base al comportamento degli utenti e al contesto mobile. Fornisce interazioni che coinvolgono e convertono mediante test iterativi, Targeting esperienza e personalizzazione basata su AI. L&#39;utilizzo di [!DNL Target] in un&#39;app mobile richiede Adobe Mobile Services SDK. |
| IoT/Ovunque | [!DNL Target] offre un&#39;implementazione lato server in modo che le stesse funzionalità di test e personalizzazione utilizzate in un sito Web tradizionale, un sito mobile e app mobili possano essere utilizzate nelle e-mail e nei punti di contatto privi di browser o privi di codice JavaScript, ad esempio per testare e personalizzare chioschi, set-top box, console di gioco, assistenti vocali e altri punti di contatto non tradizionali. |

## Implementazioni

[!DNL Target] può testare e personalizzare molti diversi punti di contatto digitali, tra cui i punti di contatto web e mobili tradizionali e i punti di contatto privi di browser o privi di codice JavaScript. In alcuni casi, le regole interne o esterne richiedono ulteriori livelli di controllo e sicurezza e alcuni processi devono essere eseguiti su un server back-end per motivi di prestazioni. Per soddisfare questa varietà di utilizzi, [!DNL Target] può essere implementato in diversi modi: lato client, lato server o una combinazione dei due.

### Lato client

Con un&#39;implementazione lato client, [!DNL Target] distribuisce le esperienze associate a un&#39;attività direttamente al browser client. Il browser determina quale esperienza visualizzare e la visualizza. Le esperienze possono essere create con un editor di WYSIWYG, il **[!UICONTROL Compositore esperienza visivo]** o un&#39;interfaccia non visiva, il **[!UICONTROL Compositore esperienza basato su moduli]**. [Per saperne di più](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=it){target=_blank}.

### Lato server

In un&#39;implementazione lato server, un dispositivo client richiede un&#39;esperienza tramite il server, il server invia tale richiesta a [!DNL Target], [!DNL Target] invia nuovamente la risposta al server e il server decide quale esperienza distribuire al dispositivo client affinché esegua il rendering. Non è necessario che l’esperienza venga visualizzata in un browser. Può essere visualizzato in un’e-mail o un chiosco, tramite un assistente vocale o tramite altre esperienze non visive o su un dispositivo non basato su browser. Poiché il server risiede tra il client e [!DNL Target], questo tipo di implementazione è ideale anche quando sono necessari maggiore controllo e sicurezza o quando è necessario eseguire processi di back-end complessi sul server. [Per saperne di più](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=it){target=_blank}.

### Implementazione ibrida

In un’implementazione ibrida, viene scelto l’approccio migliore per un dato caso d’uso. Ad esempio, un’implementazione lato client può testare A/B un’offerta in un hero banner sulla home page, mentre un’implementazione lato server determina i risultati della ricerca interna da visualizzare su un browser client, l’esperienza da visualizzare su un dashboard smart car o la risposta vocale da fornire da un assistente vocale.

## Elementi dell’attività

In [!DNL Target] è possibile creare un&#39;attività di personalizzazione, un&#39;attività di ottimizzazione o un&#39;attività che ottimizza un approccio di personalizzazione. Ogni attività ha elementi chiave: le esperienze o le offerte in fase di test o di personalizzazione, i tipi di pubblico o i singoli utenti a cui viene consegnata un’esperienza, le metriche che misurano l’impatto dell’attività e i rapporti che visualizzano visivamente tale impatto.

| Tipo di elemento | Dettagli |
|---|---|
| Esperienze | Un’offerta, un’immagine, un testo, un pulsante, un video, una combinazione di questi elementi su una pagina, un’intera pagina web o un set di pagine, ad esempio un funnel di acquisto o altra sequenza logica di pagine. Può essere anche la risposta di un assistente vocale o di uno script di servizio clienti, o addirittura un gusto personalizzato da un distributore di bevande. Le esperienze sono testate o personalizzate nelle attività [!DNL Target]. [Per saperne di più](/help/main/c-experiences/experiences.md). |
| Offerte | Un blocco di contenuto che può contenere immagini, testo, HTML, collegamenti, video, un pulsante di chiamata all’azione, una risposta dell’assistente vocale o qualsiasi altro tipo di contenuto. Un’offerta potrebbe essere per uno sconto, la spedizione gratuita e così via. Un’offerta può essere visualizzata su una pagina web, ma può anche essere sperimentata su qualsiasi punto di contatto del cliente, come un assistente vocale o una console di gioco. Quando un’offerta viene testata, il suo successo viene misurato rispetto ad altre offerte o a nessuna offerta. [Per saperne di più](/help/main/c-experiences/c-manage-content/manage-content.md). |
| Tipi di pubblico | Gruppo di persone con le stesse caratteristiche, ad esempio nuovi visitatori, visitatori di ritorno o visitatori provenienti da una specifica area geografica. La funzione Pubblico indirizza contenuti ed esperienze diversi a tipi di pubblico specifici per ottimizzare il marketing digitale presentando al momento giusto i messaggi più appropriati ai vari visitatori. Se un visitatore viene identificato come parte di un pubblico, [!DNL Target] determina quale esperienza mostrare, in base ai criteri stabiliti durante la creazione dell’attività. [Per saperne di più](/help/main/c-target/target.md). |
| Metriche di successo | Misure aziendali chiave che determinano il successo di una determinata esperienza o offerta in un&#39;attività [!DNL Target]. Ad esempio, una metrica di successo può mostrare se una nuova offerta aumenta i ricavi per visitatore o richiede ai visitatori di aggiungere un articolo al carrello. Le metriche di successo possono essere utili per individuare problemi relativi alla registrazione, agli ordini o ai funnel di acquisto, nonché al coinvolgimento di visitatori o clienti. [Per saperne di più](/help/main/c-activities/r-success-metrics/success-metrics.md). |
| Rapporti | Informazioni sull’avanzamento e i risultati delle attività a supporto di decisioni basate sui dati. I dati dei rapporti possono aiutare a decidere quando terminare un test, mostrare quale esperienza o offerta è la vincente e fornire le informazioni o gli insegnamenti necessari per determinare le azioni successive. [Per saperne di più](/help/main/c-reports/reports.md). |

## Strumenti per la creazione di attività

[!DNL Target] offre tre modi principali per configurare le attività di test e personalizzazione: **[!UICONTROL Compositore esperienza visivo]** (VEC), **[!UICONTROL Compositore esperienza basato su moduli]** e **[!UICONTROL Compositore esperienza visivo per applicazione a pagina singola]**. Tutti e tre guidano il processo di configurazione dell’attività in tre passaggi: definendo le esperienze, selezionando o definendo i tipi di pubblico e selezionando le metriche di successo primarie e secondarie in base alle quali vengono misurati i risultati dell’attività.

| Strumento | Dettagli |
|---|---|
| **[!UICONTROL Compositore esperienza visivo]** (VEC) | Interfaccia utente di WYSIWYG per la creazione e la verifica di esperienze e offerte personalizzate nel contesto del sito. Le esperienze e le offerte per le attività [!DNL Target] vengono create trascinando, scambiando e modificando il layout e il contenuto di una pagina Web (o offerta) o di una pagina Web per dispositivi mobili. [Per saperne di più](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md). |
| **[!UICONTROL Compositore esperienza basato su moduli]** | Interfaccia non visiva per la creazione di esperienze, utile per creare esperienze per test A/B, Targeting esperienza, Automated Personalization e attività Consigli quando il Compositore esperienza visivo non è disponibile o se non risulta pratico. Ad esempio, il compositore basato su moduli può creare esperienze e offerte da distribuire tramite e-mail, chioschi e assistenti vocali. [Per saperne di più](/help/main/c-experiences/form-experience-composer.md). |
| **[!UICONTROL Compositore esperienza visivo per applicazione a pagina singola]** | Il Compositore esperienza visivo per le applicazioni a pagina singola consente agli addetti al marketing di creare test e di personalizzare contenuti nelle applicazioni a pagina singola in modalità fai-da-te, senza dover dipendere sempre dagli sviluppatori. Può essere utilizzato per creare attività di Test A/B e Targeting delle esperienze (XT) sui framework più diffusi, come React e Angular. [Per saperne di più](/help/main/c-experiences/spa-visual-experience-composer.md). |

## Governance e controllo

[!DNL Target] dispone di una console di amministrazione per fornire alle persone giuste i ruoli appropriati e i livelli di accesso e autorizzazioni associati. Per **[!UICONTROL utenti Target Premium]**, **[!UICONTROL Autorizzazioni Enterprise]** offrono governance e controllo più dettagliati.

| Strumento | Dettagli |
|---|---|
| **[!UICONTROL Adobe Admin Console per Enterprise]** | Aggiunge utenti ad Adobe Target e assegna le autorizzazioni da Adobe Admin Console. [Per saperne di più](/help/main/administrating-target/c-user-management/c-user-management/user-management.md). |
| **[!UICONTROL Autorizzazioni Enterprise]**<br>(Premium) | Un mezzo per amministrare formalmente l&#39;accesso degli utenti a livello aziendale a [!DNL Target]. Gli utenti vengono aggiunti a [!DNL Target], le autorizzazioni vengono assegnate in base ai ruoli e le aree di lavoro vengono create per i team in base a reparti, posizioni globali, canali e altri raggruppamenti logici. Agli utenti possono essere assegnati i ruoli di Osservatore, Editor, Editore o Approvatore. [Per saperne di più](/help/main/administrating-target/c-user-management/property-channel/property-channel.md). |

## Integrazioni

[!DNL Target] può integrarsi con molti sistemi di prime, seconde e terze parti. Queste integrazioni consentono di accedere ai dati dei visitatori e dei clienti disponibili da tali sistemi, da utilizzare nella creazione di tipi di pubblico per test e personalizzazione. Come parte di [!DNL Adobe Experience Cloud], [!DNL Target] si integra strettamente con le soluzioni [!DNL Experience Cloud] e i relativi servizi principali.

| Integrazione | Dettagli |
|---|---|
| Adobe Experience Cloud | [!DNL Target] dispone di funzionalità incorporate con altre soluzioni [!DNL Adobe Experience Cloud] per personalizzare le esperienze su larga scala. [!DNL Target] può essere utilizzato insieme a [Adobe Analytics](/help/main/c-integrating-target-with-mac/a4t/a4t.md), [Experience Cloud Audiences](/help/main/c-integrating-target-with-mac/mmp.md), [Adobe Campaign](/help/main/c-integrating-target-with-mac/campaign-and-target.md), [Adobe Audience Manager](/help/main/c-integrating-target-with-mac/audience-manager-target-integration.md) (AAM) e [Adobe Experience Manager](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) (AEM). |
| API di Target (Premium) | [!DNL Target] offre più di 40 API per l&#39;integrazione di [!DNL Adobe Target] con sistemi di prime, seconde e terze parti. [Per saperne di più](/help/main/api/api-overview.md). |

## Nota bene

Prima di passare al [Capitolo 3: Sviluppa le tue idee di test e personalizzazione](/help/main/c-intro/target-welcome-kit-3.md), considera le seguenti idee.

### Best practice per l’ottimizzazione

* **Buona strategia:** L&#39;obiettivo e l&#39;ipotesi sono definiti e allineati. Ad esempio, per aumentare le richieste di prestito, l’ipotesi è che la riduzione del numero di campi nel modulo di richiesta lo faccia.
* **Metodologia disciplinata:** Il test inizia nelle posizioni corrette. Ad esempio, le posizioni richiedono traffico sufficiente e devono influire sulle metriche rilevanti per l’azienda.
* **Configurazione corretta:** L&#39;attività è impostata per raggiungere l&#39;obiettivo. Ad esempio, per aumentare le richieste di prestito, rivolgiti alle persone interessate ai prestiti e misura i clic del pulsante &quot;Invia&quot;.
* **Analisi approfondita:** L&#39;attività di test è stata completata e i risultati sono stati compresi. Esegui l’attività fino a raggiungere un’affidabilità statistica compresa tra il 95% e il 99%. Documenta il motivo per cui l’esperienza ha vinto e applica quanto hai appreso altrove.
* **Test iterativi:** Ogni attività si basa sugli insegnamenti delle attività precedenti. Se viene trovata una tattica vincente, prova a migliorarla o a apportare modifiche che la rendano più efficace per migliorare ulteriormente la metrica di successo.

### Le opinioni possono influenzare negativamente i risultati

* Opinioni quali l’opinione della persona più pagata (HIPPO), atteggiamenti e pregiudizi possono avere un impatto negativo sull’efficacia. Ad esempio, l’amministratore delegato vuole ridurre le dimensioni della casella di ricerca per liberare spazio su ogni pagina. Un test mostra se riduce il numero di ricerche.
* Agire sulle opinioni suona così: &quot;Non mi piace l&#39;aspetto che ha questo test.&quot; &quot;Al cliente non piacerà affatto questa esperienza.&quot; Anche se l’intuizione è utile, i test A/B hanno dimostrato più volte che non è sempre azzeccata.
* Una mentalità orientata all’ottimizzazione suona così: &quot;Sono entusiasta di vedere quale esperienza vince&quot;. &quot;Abbiamo abbastanza opzioni da testare?&quot;

### Le supposizioni possono anche influenzare negativamente i risultati

* Ipotesi come la mentalità del gregge (&quot;è così che lo fanno i nostri concorrenti&quot;) possono avere un impatto negativo sull&#39;efficacia. Ad esempio, tutti i concorrenti usano hero banner con immagini rotanti, quindi anche noi dovremmo.
* Supponendo che qualcosa funzioni o meno, o supponendo che qualcosa non debba essere testato, ha lo stesso effetto. Ad esempio, per impostazione predefinita, le camere di hotel sono sempre elencate dal prezzo più alto a quello più basso.
* Agire in base a supposizioni suona così: &quot;Non abbiamo bisogno di testarlo, abbiamo controllato le analisi&quot;. La storia potrebbe essere più complicata di quanto rivelino le analisi.
* Una mentalità di ottimizzazione suona così: &quot;Noi testiamo tutto&quot;.

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-2.md}}
