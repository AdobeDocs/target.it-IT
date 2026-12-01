---
keywords: kit di benvenuto;kit di benvenuto target;intro;introduzione;guida introduttiva
description: Dai uno sguardo ad alto livello ad Adobe Target. Scopri le attività, i canali, l’implementazione, le integrazioni disponibili e altro ancora.
title: Dove posso trovare un’introduzione ad alto livello per Target?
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
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '2620'
ht-degree: 72%
---
# Capitolo 2: Panoramica di Adobe [!DNL Target]

Prima di iniziare a utilizzare [!DNL Adobe Target], potrebbe essere utile ottenere una panoramica ad alto livello della soluzione. In questo capitolo, scopri le funzionalità chiave della soluzione, i punti di contatto del brand su cui puoi utilizzarla, le opzioni di implementazione, le funzioni e i flussi di lavoro importanti dell&#39;interfaccia utente, le funzioni di governance e il suo ruolo generale in [!DNL Adobe Experience Cloud]. A meno che non siano indicati come funzionalità di [!DNL Adobe Target Premium], gli elementi descritti in questo capitolo sono disponibili sia con [!DNL Adobe Target Premium] che con [!DNL Adobe Target Standard]. Per ulteriori informazioni su Target, vedi [Introduzione a Target](/help/main/c-intro/intro.md).

## Capacità e attività

I test e la personalizzazione sono i due tipi di funzionalità che [!DNL Target] offre e che puoi utilizzare quando crei un&#39;attività in [!DNL Target]. Potresti vedere il termine &quot;test&quot; utilizzato in modo intercambiabile con &quot;ottimizzazione&quot; e &quot;personalizzazione&quot; utilizzato in modo intercambiabile con &quot;targeting&quot;.

In un’attività di test, confronti una variante di un’esperienza digitale con una o più altre varianti per scoprire quella che determina l’azione desiderata dal maggior numero di visitatori. [!DNL Target] offre le seguenti funzionalità di test: Test A/B, Multivariate testing (MVT) e Allocazione automatica.

Con un’attività di personalizzazione, distribuisci un’esperienza digitale personalizzata per un gruppo specifico di visitatori o per ogni singolo visitatore. [!DNL Target] offre le seguenti funzionalità di personalizzazione: Targeting esperienza, Targeting automatico, Automated Personalization e Consigli.

Per informazioni più approfondite su quando e come utilizzare ciascuna funzionalità, consulta [Tipi di attività di Target](/help/main/c-activities/target-activities-guide.md).

| Tipo di attività | Dettagli |
| --- | --- |
| Test A/B | Confronta due o più varianti di esperienze o offerte sul tuo sito web o altri punti di contatto digitali per vedere quale variazione migliora maggiormente le misure aziendali chiave durante un periodo di test pre-specificato. I test A/B sono particolarmente adatti per modifiche di grandi dimensioni, come i nuovi layout di pagine web, diversi approcci alla navigazione del sito o per trattamenti drasticamente diversi dei singoli elementi di un’esperienza digitale come copia, immagini e pulsanti di invito all’azione. [Per saperne di più](/help/main/c-activities/t-test-ab/test-ab.md). |
| Allocazione automatica | Tra due o più esperienze, identifica quella che porta i migliori risultati e, di conseguenza, ridistribuisci il traffico verso la più efficace per aumentare le conversioni, mentre il test continua a essere eseguito e ad apprendere. Utilizza l’intelligenza artificiale fornita da [!DNL Adobe Adobe AI]. [Per saperne di più](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md). |
| Targeting automatico<br>(Premium) | Sfrutta Adobe AI in [!DNL Target] per determinare e fornire la migliore esperienza per diversi visitatori in base al loro profilo cliente individuale e al comportamento dei visitatori precedenti con profili simili. Il Targeting automatico consente la personalizzazione su larga scala. [Per saperne di più](/help/main/c-activities/auto-target/auto-target-to-optimize.md). |
| Automated Personalization<br>(Premium) | Utilizza algoritmi di machine learning avanzati e automazione basati su [!DNL Adobe Adobe AI] per rivedere diverse combinazioni di immagini, testi e altri elementi in un’offerta e fornire la migliore combinazione a ogni visitatore in base al migliore raggiungimento degli obiettivi aziendali, come un aumento delle conversioni o dei ricavi per visitatore. [Per saperne di più](/help/main/c-activities/t-automated-personalization/automated-personalization.md). |
| Targeting esperienza (XT) | Fornisci contenuti a un pubblico specifico sulla base di una serie di regole e criteri definiti dagli utenti. **[!UICONTROL Targeting esperienza]** è utile per indirizzare un&#39;esperienza o un contenuto specifico a un determinato pubblico quando si capisce che un pubblico è prezioso e si ha una buona sensazione delle ripercussioni dell&#39;esperienza su di esso. [Per saperne di più](/help/main/c-activities/t-experience-target/experience-target.md). |
| Multivariate Testing (MVT) | Confronta tutte le possibili combinazioni di varianti di elementi sulla pagina o esperienza digitale, ad esempio tre diverse immagini di sfondo, due varianti di testo e due diversi colori di pulsante. MVT determina quale combinazione funziona al meglio per un pubblico specifico e quali elementi influiscono maggiormente sui risultati. [Per saperne di più](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md). |
| Consigli<br>(Premium) | Utilizza Adobe AI per suggerire automaticamente prodotti o contenuti che potrebbero interessare ai clienti in base alla loro attività precedente e a quella di altri clienti. [Per saperne di più](/help/main/c-recommendations/recommendations.md). |

## Canali

Puoi utilizzare [!DNL Target] per testare e personalizzare le esperienze digitali praticamente ovunque: punti di contatto digitali tradizionali come sito web, sito mobile e app mobile, ma anche su punti di contatto come chioschi, e-mail, dispositivi IoT, console di gioco e persino assistenti vocali come Alexa e Cortana. Molte aziende iniziano a utilizzare [!DNL Target] sul proprio sito web. Tuttavia, ricerche recenti indicano che più persone visitano i brand dai loro dispositivi mobili. L’ottimizzazione dei canali mobili è ora essenziale. Idealmente, puoi collegare le esperienze del visitatore a tutti i tuoi punti di contatto per fornire un’esperienza fluida e coerente.

| Canale | Dettagli |
| --- | --- |
| Sito web | [!DNL Target] può essere utilizzato per eseguire attività di test A/B, Multivariate Testing, Targeting esperienza, Allocazione automatica, Targeting automatico, Automated Personalization e Consigli su pagine di siti web mobili e applicazioni a pagina singola (SPA) e multipagina per migliorare il coinvolgimento di visitatori e clienti, aumentare le conversioni e far crescere i ricavi. |
| Web per dispositivi mobili | [!DNL Target] può essere utilizzato per eseguire tutti gli stessi tipi di attività che esegui sul sito web sulle pagine del sito web mobile in modo da migliorare in modo simile il coinvolgimento di visitatori e clienti, aumentare le conversioni e far crescere i ricavi. |
| App mobile | [!DNL Target] può essere utilizzato per testare e personalizzare le esperienze delle app mobili in base al comportamento degli utenti e al contesto mobile. Con [!DNL Target] puoi fornire interazioni che coinvolgono e convertono mediante test iterativi ma anche Targeting esperienza e personalizzazione basata su AI. Per utilizzare [!DNL Target] nell’app mobile, devi usare l’SDK di Adobe Mobile Services. |
| IoT/Ovunque | [!DNL Target] offre un&#39;implementazione lato server che consente di utilizzare le stesse funzionalità di test e personalizzazione nelle attività utilizzate sul sito Web tradizionale, sul sito mobile e sulle app mobili nelle e-mail e nei punti di contatto privi di browser o privi di codice JavaScript. Ad esempio, puoi testare e personalizzare chioschi, set-top box, console di gioco, assistenti vocali e altri punti di contatto non tradizionali. |

## Implementazioni

Molti di voi potrebbero voler utilizzare [!DNL Target] per testare e personalizzare i diversi punti di contatto digitali, inclusi i punti di contatto web e mobili tradizionali, ma anche i punti di contatto privi di browser o privi di codice JavaScript. In alcuni casi, le regole interne o esterne richiedono livelli aggiuntivi di controllo e sicurezza. È inoltre possibile che siano presenti processi che devono essere eseguiti su un server back-end per motivi di prestazioni. Per soddisfare questa ampia varietà di utilizzi, è possibile implementare [!DNL Target] in diversi modi: lato client, lato server o una combinazione dei due.

| Tipo di implementazione | Dettagli |
| --- | --- |
| Lato client | In un’implementazione lato client di [!DNL Target], [!DNL Target] distribuisce le esperienze associate a un’attività direttamente al browser client. Il browser determina quale esperienza visualizzare e la visualizza. Con un&#39;esperienza lato client, puoi utilizzare un editor di WYSIWYG, il **[!UICONTROL Compositore esperienza visivo]**, o un&#39;interfaccia non visiva, il **[!UICONTROL Compositore esperienza basato su moduli]**, per creare esperienze di test e personalizzazione. [Per saperne di più](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=it){target=_blank}. |
| Lato server | In questo tipo di implementazione di [!DNL Target], un dispositivo client richiede un’esperienza tramite il server, il server invia la richiesta a [!DNL Target], [!DNL Target] invia nuovamente la risposta al server e il server decide quale esperienza distribuire al dispositivo client affinché esegua il rendering. L’esperienza non deve necessariamente essere visualizzata in un browser; può essere visualizzata in un’e-mail o un chiosco, tramite un assistente vocale oppure tramite altre esperienze non visive o su un dispositivo non basato su browser. Poiché il server risiede tra il client e [!DNL Target], questo tipo di implementazione è ideale anche se hai bisogno di maggiore controllo e sicurezza oppure in presenza di processi di backend complessi che devono essere eseguiti sul server. [Per saperne di più](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=it){target=_blank}. |
| Implementazione ibrida | In questa implementazione, scegli l’approccio di implementazione più adatto per un dato caso d’uso. Ad esempio, puoi utilizzare un’implementazione lato client per eseguire test A/B su un’offerta in un hero banner hero sulla pagina home, ma anche un’implementazione lato server per determinare i risultati della ricerca interna da visualizzare su un browser client, un’esperienza da visualizzare su una dashboard smart car o una risposta vocale da consegnare tramite assistente vocale. |

## Elementi dell’attività

In [!DNL Target] puoi creare un’attività di personalizzazione, un’attività di ottimizzazione o un’attività che ottimizza il tuo approccio di personalizzazione. Ogni attività dispone di elementi chiave: le esperienze o le offerte che stai testando o personalizzando, i tipi di pubblico o i singoli utenti di un’esperienza, le metriche in base alle quali misuri l’impatto dell’attività e i rapporti che visualizzano visivamente tale impatto.

| Tipo di elemento | Dettagli |
| --- | --- |
| Esperienze | Un’offerta, un’immagine, un testo, un pulsante, un video, una combinazione di questi vari elementi su una pagina, un’intera pagina web o un set di pagine, ad esempio un funnel di acquisto o altra sequenza logica di pagine. Può essere anche la risposta di un assistente vocale o di uno script di servizio clienti, o addirittura un gusto personalizzato da un distributore di bevande. Puoi testare o personalizzare le esperienze nelle attività di [!DNL Target]. [Per saperne di più](/help/main/c-experiences/experiences.md). |
| Offerte | Un blocco di contenuto che può contenere immagini, testo, HTML, collegamenti, video, un pulsante di chiamata all’azione, una risposta dell’assistente vocale o qualsiasi altro tipo di contenuto. Un’offerta potrebbe essere per uno sconto, la spedizione gratuita e così via. Un’offerta può essere visualizzata su una pagina web, ma può anche essere sperimentata su qualsiasi punto di contatto del cliente, come un assistente vocale o una console di gioco. Quando sottoponi a test un’offerta, ne misuri il successo rispetto ad altre offerte o a nessuna offerta. [Per saperne di più](/help/main/c-experiences/c-manage-content/manage-content.md). |
| Tipi di pubblico | Gruppo di persone con le stesse caratteristiche, ad esempio nuovi visitatori, visitatori di ritorno o visitatori provenienti da una specifica area geografica. La funzione Pubblico consente di indirizzare contenuti ed esperienze diversi a tipi di pubblico specifici per ottimizzare le attività di marketing digitale presentando al momento giusto i messaggi più appropriati ai vari visitatori. Se un visitatore viene identificato come parte di un pubblico, [!DNL Target] determina quale esperienza mostrare, in base ai criteri stabiliti durante la creazione dell’attività. [Per saperne di più](/help/main/c-target/target.md). |
| Metriche di successo | Misure aziendali chiave che consentono di determinare il successo di un’esperienza o un’offerta specifica in un’attività [!DNL Target] Ad esempio, puoi determinare se una nuova offerta o l’aggiunta di un articolo al carrello può aumentare il tuo ricavo per visitatore. Le metriche di successo possono essere utili per individuare problemi a livello di registrazione, ordini o funnel di acquisto, o anche semplicemente il livello di coinvolgimento di visitatori o clienti. [Per saperne di più](/help/main/c-activities/r-success-metrics/success-metrics.md). |
| Rapporti | Informazioni sull’avanzamento e i risultati delle attività, utili per prendere decisioni basate sui dati. I dati dei rapporti possono aiutarti a decidere quando terminare un test, a individuare l’esperienza o l’offerta vincente e a ottenere informazioni o risultati utili per determinare le azioni successive. [Per saperne di più](/help/main/c-reports/reports.md). |

## Strumenti per la creazione di attività

[!DNL Target] offre tre modi principali per configurare le attività di test e personalizzazione, il [!UICONTROL Compositore esperienza visivo], il [!UICONTROL Compositore esperienza basato su moduli] e il [!UICONTROL Compositore esperienza visivo per applicazione a pagina singola]. Entrambi ti guidano attraverso il processo di configurazione dell’attività in tre passaggi: definire le esperienze, selezionare o definire i tipi di pubblico e selezionare le metriche di successo primarie e secondarie in base alle quali misurare i risultati dell’attività.

| Strumento | Dettagli |
| --- | --- |
| [!UICONTROL Compositore esperienza visivo] (VEC) | Interfaccia utente WYSIWYG che consente di creare e testare offerte ed esperienze personalizzate nel contesto del sito. Puoi creare esperienze e offerte per le attività di [!DNL Target] trascinando, scambiando e modificando il layout e il contenuto di una pagina web (o offerta) oppure di una pagina web per dispositivi mobili. [Per saperne di più](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md). |
| [!UICONTROL Compositore esperienza basato su moduli] | Interfaccia non visiva per la creazione di esperienze, utile per creare le esperienze da utilizzare nelle attività di Test A/B, Targeting esperienza, Automated Personalization e Consigli quando il Compositore esperienza visivo non è disponibile o se non risulta pratico. Ad esempio, puoi utilizzare il compositore basato su moduli per creare esperienze e offerte da distribuire tramite e-mail, chioschi e assistenti vocali. [Per saperne di più](/help/main/c-experiences/form-experience-composer.md). |
| [!UICONTROL Compositore esperienza visivo per applicazione a pagina singola] | Il Compositore esperienza visivo per le applicazioni a pagina singola consente agli addetti al marketing di creare test e di personalizzare contenuti nelle SPA in modalità fai-da-te senza dover dipendere sempre dagli sviluppatori. Il Compositore esperienza visivo può essere utile per creare test A/B e attività di Targeting delle esperienze (XT) sui framework più diffusi, come React e Angular. [Per saperne di più](/help/main/c-experiences/spa-visual-experience-composer.md). |

## Governance e controllo

Per garantire alle persone giuste i ruoli appropriati e i livelli associati di accesso e autorizzazioni a [!DNL Target], disponiamo di una console amministrativa. Per [!UICONTROL utenti Target Premium], offriamo governance e controllo più dettagliati
con [!UICONTROL autorizzazioni Enterprise].

| Strumento | Dettagli |
| --- | --- |
| [!UICONTROL Adobe Admin Console per Enterprise] | Aggiungi utenti ad Adobe Target e assegna le autorizzazioni da Adobe Admin Console. [Per saperne di più](/help/main/administrating-target/c-user-management/c-user-management/user-management.md). |
| [!UICONTROL Autorizzazione Enterprise]s<br>(Premium) | Un mezzo per l’amministrazione formale dell’accesso degli utenti a livello aziendale a [!DNL Target]. Puoi aggiungere utenti a [!DNL Target], assegnare le autorizzazioni in base ai ruoli e creare workspace per i team in base a reparto, posizione globale, canale e altri raggruppamenti logici. Puoi assegnare agli utenti i ruoli di Osservatore, Editor, Editore o Approvatore. [Per saperne di più](/help/main/administrating-target/c-user-management/property-channel/property-channel.md). |

## Integrazioni

[!DNL Target] può integrarsi con molti sistemi di prime, seconde e terze parti. Questi
le integrazioni possono essere utili per consentirti di accedere ai dati dei visitatori e dei clienti disponibili da tali sistemi per utilizzarli nella creazione di tipi di pubblico per test e personalizzazione. Come parte di [!DNL Adobe Experience Cloud], [!DNL Target] si integra strettamente con le soluzioni [!DNL Experience Cloud] e i relativi servizi principali.

| Integrazione | Dettagli |
| --- | --- |
| Adobe Experience Cloud | [!DNL Target] dispone di funzionalità incorporate con altre soluzioni [!DNL Adobe Experience Cloud] per personalizzare le esperienze su larga scala. Sfrutta la potenza di [!DNL Target] insieme a [Adobe Analytics](/help/main/c-integrating-target-with-mac/a4t/a4t.md), [Experience Cloud Audiences](/help/main/c-integrating-target-with-mac/mmp.md), [Adobe Campaign](/help/main/c-integrating-target-with-mac/campaign-and-target.md), [Adobe Audience Manager](/help/main/c-integrating-target-with-mac/audience-manager-target-integration.md) (AAM) e [Adobe Experience Manager](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) (AEM). |
| API di Target (Premium) | [!UICONTROL Target] offre più di 40 API che puoi utilizzare per integrare Adobe Target con sistemi di prime, seconde e terze parti. [Per saperne di più](/help/main/api/api-overview.md). |

## Nota bene

Considera le seguenti idee prima di passare al prossimo capitolo: “Sviluppa i tuoi progetti di test e personalizzazione”.

### Best practice per l’ottimizzazione

* **Buona strategia**: quali sono il nostro obiettivo e le nostre ipotesi? Sono allineate? Ad esempio, vogliamo aumentare le richieste di prestito, quindi ipotizziamo che serva la riduzione del numero di campi nel modulo di richiesta.
* **Metodologia Disciplinata** Stiamo cominciando a testare nei posti giusti? Ad esempio, sono necessarie posizioni con traffico sufficiente e con un impatto sulle metriche rilevanti per il business.
* **Configurazione corretta** L’attività è impostata al raggiungimento dell’obiettivo? Ad esempio, se stiamo cercando di aumentare le richieste di prestito, dovremmo rivolgerci alle persone interessate ai prestiti e misurare i clic del pulsante &quot;Invia&quot;.
* **Analisi approfondita**: l’attività di test è stata completata? Cosa dicono i risultati? Esegui l’attività fino a raggiungere un’affidabilità statistica compresa tra il 95% e il 99%. Documenta il motivo per cui pensi che l’esperienza sia vincente e applica quanto hai appreso in occasioni diverse.
* **Test iterativi**: ci stiamo basando sugli insegnamenti delle attività precedenti? Se trovi una tattica vincente, prova a migliorarla o a apportare modifiche che la rendano più efficace per migliorare ulteriormente la metrica di successo.

### Le opinioni possono influenzare negativamente i risultati

* Opinioni che possono avere un impatto negativo sull’efficacia. Parere, atteggiamenti e pregiudizi della persona più pagata (HIPPO). Ad esempio, l’amministratore delegato vuole ridurre le dimensioni della casella di ricerca per liberare spazio su ogni pagina. Dovremmo eseguire un test per assicurarci che non riduca il numero di ricerche.
* Stai agendo sulle opinioni? Non mi piace l&#39;aspetto di quel test. Al cliente non piacerà per niente questa esperienza. Anche se l’intuizione è utile, i test A/B hanno dimostrato più volte che non è sempre azzeccata.
* O hai una mentalità orientata all’ottimizzazione? Sono emozionato di vedere quale esperienza vince. Abbiamo abbastanza opzioni da testare?

### Le supposizioni possono anche influenzare negativamente i risultati

* Ipotesi che possono avere un impatto negativo sull’efficacia. La mentalità del mandriano (i nostri concorrenti fanno così). Ad esempio, tutti i nostri concorrenti usano banner hero con immagini rotanti, quindi anche noi dovremmo fare altrettanto.
* Supponendo di sapere perché qualcosa funziona o no. Supponendo che non sia necessario testare qualcosa. Ad esempio, elenchiamo sempre le camere di hotel in ordine dal prezzo più alto a quello più basso come impostazione predefinita.
* Ti stai basando su supposizioni? Non abbiamo bisogno di testarlo, abbiamo controllato l&#39;analisi. (Sì, ma ci può essere dell’altro oltre a quello che ci rivelano le analisi.)
* O hai una mentalità orientata all’ottimizzazione? Noi testiamo tutto.

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-2.md}}
