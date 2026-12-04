---
keywords: Target Standard;Recommendations;consigli;Target Premium;Automated Personalization;personalizzazione automatizzata;targeting automatico;auto-targeting;autorizzazioni;cos’è adobe target;
description: Scopri le nozioni di base di Adobe [!DNL Target] Standard e Adobe [!DNL Target] Premium. [!DNL Target] Premium include funzioni avanzate non disponibili nel prodotto Standard.
landing-page-description: Personalizza l’esperienza dei clienti per massimizzare le entrate tramite siti web, app mobili, social media e altri canali digitali.
short-description: Personalizza l’esperienza dei clienti per massimizzare le entrate tramite siti web, app mobili, social media e altri canali digitali.
title: Cos’è Target?
feature: Overview
role: User, Leader
level: Beginner
exl-id: 0e729c71-618b-4ab8-93a3-d37e73ec2740
TQID: 'https://experienceleague.adobe.com/Mr8fwY1FNfJShSezC50YX1QeBagmuovUySsQUO8jPqo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1635'
ht-degree: 47%
---
# Introduzione a [!DNL Target] {#intro-target}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri cosa è [!DNL Adobe Target], come differiscono [!DNL Target Standard] e [!DNL Target Premium] e dove trovare il kit di benvenuto e le risorse di formazione.

>[!ENDSHADEBOX]


>[!CONTEXTUALHELP]
>id="target_sample_size_ab_daily_traffic"
>title="Traffico giornaliero"
>abstract="Numero di utenti che entrano ogni giorno nell’esperimento. Se non conosci il tuo traffico giornaliero, seleziona “Volume di traffico” qui sopra e il calcolatore lo risolverà utilizzando gli altri input."

>[!CONTEXTUALHELP]
>id="target_sample_size_setup"
>title="Configurare il test"
>abstract="Questi campi definiscono il test A/B, ciò che ti aspetti di ottenere e il livello di affidabilità del risultato. Il campo associato a quanto selezionato in precedenza verrà risolto automaticamente. Compila il resto con i valori previsti."

>[!CONTEXTUALHELP]
>id="target_sample_size_number_experiences"
>title="Numero di esperienze"
>abstract="Numero di varianti nell’esperimento, incluso il controllo. Un test A/B ha 2 bracci. Cinque varianti più un controllo equivalgono a 6. Un numero maggiore di bracci richiede proporzionalmente un maggiore traffico per mantenere la potenza statistica."

>[!CONTEXTUALHELP]
>id="target_sample_size_duration"
>title="Durata del test A/B"
>abstract="Numeri di giorni di esecuzione dell’esperimento. Durate più lunghe offrono all’esperimento più tempo per raccogliere i dati, consentendo di rilevare in modo affidabile effetti più piccoli. Durate più brevi richiedono effetti più grandi o un maggiore traffico giornaliero per raggiungere un risultato affidabile."

>[!CONTEXTUALHELP]
>id="target_sample_size_minimum_detectable_effect"
>title="Effetto rilevabile minimo"
>abstract="Il miglioramento più piccolo che vale la pena rilevare, la modifica minima della metrica su cui agiresti. Si tratta dell’entità di incremento in punti percentuali, non della variazione percentuale rispetto alla linea di base. Ad esempio, se la linea di base di riferimento è 5% e consideri rilevante un incremento di 1 punto percentuale, immetti 1."

>[!CONTEXTUALHELP]
>id="target_sample_size_expected_improvement"
>title="Miglioramento previsto"
>abstract="Il miglioramento che, secondo le tue stime, possa essere prodotto dall’esperimento."

>[!CONTEXTUALHELP]
>id="target_sample_size_variance"
>title="Varianza"
>abstract="Dispersione dei valori della metrica (non la loro media). Una metrica come il tasso di clic (per lo più 0 e 1) ha una varianza bassa; una metrica come le entrate generate per utente (pochi acquirenti generano entrate elevate, molti generano entrate basse) può avere una varianza molto più elevata. In caso di dubbi, lascia il valore predefinito 1."

>[!CONTEXTUALHELP]
>id="target_sample_size_confidence_level"
>title="Livello di affidabilità"
>abstract="Con quanta certezza un risultato possa essere ritenuto reale, e non solo una possibilità casuale; soglia di significatività statistica. Un livello di affidabilità del 95% significa che la probabilità di falsi positivi non supera il 5%. Con valori più alti si riducono i falsi positivi, ma sono necessari più dati."

>[!CONTEXTUALHELP]
>id="target_sample_size_statistical_power"
>title="Potenza statistica"
>abstract="Probabilità di rilevare un effetto, se ne esiste veramente uno; sensibilità dell’esperimento. Con una potenza statistica pari a 80%, c&#39;è una possibilità dell’80% di rilevare un effetto reale. Una potenza più alta riduce i falsi negativi, ma richiede più traffico o un tempo di esecuzione più lungo."

>[!CONTEXTUALHELP]
>id="target_sample_size_traffic_mode"
>title="Modalità Traffico"
>abstract="In che modo avviene l’ingresso degli utenti nell’esperimento. Continuo: l’ingresso degli utenti avviene su base giornaliera, per tutta la durata dell’esperimento. Man mano che arrivano i risultati, il traffico viene indirizzato automaticamente verso le varianti dalle prestazioni migliori."

>[!CONTEXTUALHELP]
>id="target_sample_size_metric_type"
>title="Tipo di metrica"
>abstract="Che tipo di metrica stai misurando. Percentuale: utilizza questa opzione per risultati binari come clic o conversioni, in cui ogni utente esegue o meno un’operazione. Numero: utilizza questa opzione per metriche quali entrate o visualizzazioni di pagina, in cui il valore può variare notevolmente da utente a utente."

>[!CONTEXTUALHELP]
>id="target_sample_size_auto_daily_traffic"
>title="Traffico giornaliero"
>abstract="Numero di utenti che entrano ogni giorno nell’esperimento. Utilizzato per esperimenti continui che si svolgono su più giorni, in cui il traffico viene indirizzato automaticamente verso le varianti dalle prestazioni migliori man mano che arrivano i risultati."

>[!CONTEXTUALHELP]
>id="target_sample_size_baseline_metric_rate"
>title="Tasso della metrica linea di base"
>abstract="Prestazioni correnti prima dell’inizio dell’esperimento; la media del braccio di controllo. Sempre obbligatorio. Per le metriche percentuali, immetti un valore percentuale: se il 5% dei visitatori fa clic su Acquista subito, immetti 5. Per le metriche di conteggio, inserisci il valore decimale non elaborato."


[!DNL Adobe Target], parte di [!DNL Adobe Experience Cloud], fornisce strumenti per personalizzare le esperienze dei clienti su siti Web, mobili, app, social media e altri canali digitali. [!DNL Target] consente di massimizzare i ricavi e può essere concesso in licenza come [!DNL Target Standard] o [!DNL Target Premium].

Nel diagramma seguente vengono riepilogate le caratteristiche delle due licenze:

![Panoramica di Adobe Target: caratteristiche di Target Standard e Target Premium](/help/main/c-intro/assets/target-overview.png)

## [!UICONTROL Target Standard] {#section_ACD5EFF17AAB4E979CBEFA0145CCD905}

[!DNL Target Standard] è il front-end di [!DNL Adobe Target]. Consente la creazione e la gestione visiva di test A/B e attività di targeting basate su regole. [!DNL Target] supporta l&#39;inserimento di codice personalizzato all&#39;interno e all&#39;esterno del flusso di lavoro [**[!UICONTROL Compositore esperienza visivo]**](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md). [!DNL Target Standard] offre una strategia di implementazione semplificata per le proprietà digitali, con una sola riga di codice in ogni pagina che gestisce tutte le comunicazioni tra il sito e [!DNL Target].

Le best practice di settore sono integrate in [!DNL Target Standard], il che lo rende adatto sia agli utenti nuovi che a quelli esperti. È possibile condividere dati e risultati e collaborare con i membri del team utilizzando [!DNL Adobe Experience Cloud].

## [!DNL Target Premium] {#premium}

[!BADGE Premium]{type=Positive}

[!DNL Target Premium] è un&#39;offerta avanzata che richiede una licenza per aggiungere funzionalità Premium a [!DNL Target Standard]. Tutti gli articoli [!DNL Target Premium] nelle guide di [!DNL Target] includono il contrassegno **[!UICONTROL Premium]** nella parte superiore di ogni pagina o in linea vicino al testo interessato. È possibile fare clic sul badge **[!UICONTROL Premium]** e creare collegamenti a questa sezione.

[!DNL Target Premium] include le seguenti funzionalità:

| Funzione | Dettagli |
|--- |--- |
| [**[!UICONTROL Automated Personalization]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) (AP) | Utilizza algoritmi avanzati di apprendimento automatico per fornire esperienze personalizzate e migliorare i tassi di conversione per le interazioni digitali. AP registra l’attività dei visitatori e crea profili per eseguire il targeting dei contenuti per visitatori simili. Tiene traccia delle risposte ai contenuti per i singoli utenti e per la popolazione e utilizza la modellazione per eseguire automaticamente il targeting di ogni visitatore in base a tutto ciò che sa su di lui. AP è completamente automatizzato e apprende continuamente con un&#39;analisi umana minima. Genera modelli che determinano i prodotti che potrebbero interessare un visitatore e raccoglie e memorizza le informazioni nei profili dei visitatori. Gli algoritmi multipli garantiscono il modello migliore per il sistema. |
| [**[!UICONTROL Targeting automatico]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Utilizza l’apprendimento automatico avanzato per identificare esperienze ad alte prestazioni definite dall’addetto al marketing. In seguito, distribuisce a ogni visitatore l’esperienza più personalizzata in base ai profili dei singoli clienti e al comportamento dei visitatori precedenti con profili simili. **[!UICONTROL Targeting automatico]** consente di personalizzare il contenuto e favorire le conversioni. |
| [**[!UICONTROL Funzione Consigli]**](/help/main/c-recommendations/recommendations.md) | Attività che visualizzano automaticamente prodotti o contenuti che potrebbero interessare i clienti, in base alle loro precedenti attività. **[!UICONTROL Consigli]** aiutano a indirizzare i clienti verso elementi rilevanti di cui potrebbero non essere a conoscenza. Consulta [Esempi di consigli](#recommendations-examples). |
| [**[!UICONTROL Consigli come offerta]**](/help/main/c-recommendations/recommendations-as-an-offer.md) | Consente di includere i consigli nelle attività **[!UICONTROL Test A/B]**, **[!UICONTROL Allocazione automatica]**, **[!UICONTROL Targeting automatico]** e **[!UICONTROL Targeting esperienza]** (XT). Consulta [Consigli come offerta](#recommendations-as-an-offer). |
| [**[!UICONTROL Autorizzazioni utente Enterprise]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions) | Consente di creare progetti diversi e assegnare autorizzazioni diverse a un singolo utente per ciascun progetto. Consulta [Autorizzazioni per gli utenti Enterprise](#enterprise-user-permissions). |

### Esempi di consigli {#recommendations-examples}

Un consiglio determina il modo in cui un prodotto viene suggerito a un cliente, a seconda delle attività di quel cliente sul sito. Nella tabella seguente sono riportati alcuni esempi:

| Obiettivo | Consiglio |
|--- |--- |
| Incoraggiare chi acquista uno zaino a considerare l’acquisto di scarpe e bastoncini da trekking. | Creare un consiglio che mostra gli elementi acquistati spesso insieme, utilizzando i criteri “Chi ha acquistato questo ha acquistato anche”. |
| Aumenta il tempo che i visitatori trascorrono sul sito multimediale consigliando contenuti video simili a quelli che stanno guardando attualmente. | Creare un consiglio che suggerisce altri video, utilizzando i criteri “Chi ha visualizzato questo ha visualizzato anche”. |
| Suggerire ai clienti che hanno visualizzato informazioni su piani di risparmio di una banca di consultare anche le informazioni sui conti IRA. | Crea un consiglio che mostri altri prodotti acquistati dopo aver visualizzato un prodotto, senza mostrare il primo prodotto nei consigli, utilizzando i criteri &quot;persone che hanno visualizzato questo hanno acquistato anche&quot;. |

### Consigli come offerta {#recommendations-as-an-offer}

[**[!UICONTROL Consigli come offerta]**](/help/main/c-recommendations/recommendations-as-an-offer.md) consente di includere i consigli nelle attività **[!UICONTROL Test A/B]**, **[!UICONTROL Allocazione automatica]**, **[!UICONTROL Targeting automatico]** e **[!UICONTROL Targeting esperienza]** (XT). Offre le seguenti funzionalità:

* Contenuto relativo e non relativo a consigli di test e targeting all’interno della stessa attività.
* Prova a inserire i consigli nella pagina, incluso l’ordine di più consigli.
* Invio automatico di traffico all&#39;esperienza di consigli con le prestazioni migliori tramite **[!UICONTROL Allocazione automatica]**.
* Assegnazione dinamica di visitatori a esperienze di consigli su misura in base ai singoli profili tramite **[!UICONTROL Targeting automatico]**.

### Autorizzazioni per gli utenti Enterprise {#enterprise-user-permissions}

[**[!UICONTROL Autorizzazioni per gli utenti Enterprise]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions) consente di creare progetti diversi (denominati &quot;profili di prodotto&quot; in [!DNL Adobe Admin Console for Enterprise]). Puoi assegnare a un singolo utente diverse autorizzazioni per definire i diritti di accesso di tale utente per ciascun progetto.

Questi progetti possono essere paragonati al modo in cui le suite di rapporti funzionano in [!DNL Adobe Analytics]. In ogni progetto possono essere inclusi utenti specifici con ruoli specifici applicabili a un insieme di proprietà. Di conseguenza, puoi limitare l’accesso degli utenti alla visualizzazione, alla modifica, all’approvazione e alla pubblicazione. È possibile limitare gli utenti in base all’area geografica, all’ambiente (dev/stage/prod), al canale o ad altri criteri personalizzati.

## Funzioni di Beta {#beta}

[!BADGE Beta]{type=Informative}

Il team [!DNL Adobe Target] spesso abilita nuove funzionalità per determinati clienti a scopo di test e feedback. Al termine del periodo di test, queste funzioni vengono abilitate per tutti i clienti nelle prossime versioni di [!DNL Target Standard/Premium] e annunciate nelle note sulla versione.

Gli articoli nelle guide di [!DNL Target] che descrivono le funzioni di Beta includono il badge Beta nella parte superiore di ogni pagina o in linea vicino al testo interessato. Il badge Beta è cliccabile e include un collegamento a questa sezione.

## Recommendations Classic {#section_9554068100054D2DBDB298CBE5A0E413}

>[!IMPORTANT]
>
>[!DNL Recommendations Classic] è un prodotto legacy e non dispone più della licenza per i nuovi clienti. Per una migliore esperienza [!DNL Recommendations], effettua l&#39;aggiornamento alle attività [!DNL Recommendations] disponibili in [!DNL Adobe Target Premium], descritte nella sezione [Target Premium](#premium).

[!DNL Recommendations Classic] visualizza automaticamente prodotti o contenuti che potrebbero interessare i clienti, in base alla precedente attività dell&#39;utente sul sito Web. I consigli aiutano a indirizzare i clienti verso articoli di cui potrebbero non essere a conoscenza, migliorando le vendite generate sul tuo sito web.

Per ulteriori informazioni, consulta la [documentazione di Recommendations Classic](/help/main/assets/adobe-recommendations-classic.pdf).

## Experience League: kit di benvenuto per Adobe [!DNL Target] {#kit}

Crea il tuo programma di ottimizzazione e personalizzazione su [!DNL Adobe Target] con il kit di benvenuto. Il kit di benvenuto include informazioni chiave, strumenti e risorse utili per preparare e avviare la prima attività [!DNL Target], nonché idee per risultati rapidi a breve termine e strategie di ottimizzazione a lungo termine.

[Kit di benvenuto Adobe Target](/help/main/c-intro/target-welcome-kit.md)

## Video di formazione: Tipi di attività (9:03) ![Icona panoramica](/help/main/assets/overview.png)

Il seguente video spiega i tipi di attività disponibili in [!DNL Target Standard/Premium] e come raggiungere gli obiettivi del sito con il flusso di lavoro guidato in tre passaggi [!DNL Target]. Dopo aver guardato il video, puoi:

* Descrivere i tipi di attività inclusi in [!DNL Adobe Target].
* Seleziona il tipo di attività appropriato per raggiungere gli obiettivi.
* Descrivi il flusso di lavoro guidato in tre passaggi applicabile a tutti i tipi di attività.

>[!VIDEO](https://video.tv.adobe.com/v/36365?captions=ita)

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-intro.md}}
