---
keywords: Panoramica e riferimenti;tipi di attività;introduzione
description: Scopri le nozioni di base di Adobe Target. Questo articolo presenta Target, i suoi tipi di attività e altre funzioni.
title: Come si utilizza Target?
feature: Overview
role: User
level: Beginner
exl-id: c9555d79-d505-41ff-ba4b-ab94793f9efa
TQID: 'https://experienceleague.adobe.com/l4bZ9esCTiZNakTrNp89n5mAeFci5dp0HCLZYV-GleA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b077c1f1-7e5f-4dbf-a193-70e9fe784bb2
    internal-label: Analytics data
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: c2923fce-066f-4e68-bc28-ac56b57ccb5c
    internal-label: Custom segments
  - id: ca2e0bf6-f9f8-4b6b-a630-a3c4b1455817
    internal-label: Reusable audiences
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: f2d0aafb-18af-41a0-a32e-2788eafacc2b
    internal-label: Auto-allocate
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 9cae5f17730b26a3c4f080bb63bbd4a25e4624e0
workflow-type: tm+mt
source-wordcount: '1540'
ht-degree: 82%
---
# Concetti chiave di Target

Informazioni sui concetti chiave utili a comprendere le funzionalità di [!DNL Adobe Target].

## Attività e test {#section_BEA0A0C51A8847579B566060206DE7E8}

Un’attività determina le esperienze potenziali di un visitatore del sito.

Ad esempio, puoi progettare un&#39;attività che sottopone a test due diverse pagine di destinazione, una con informazioni in evidenza sulle scarpe estive da donna e un&#39;altra con in evidenza abbigliamento estivo generico. L&#39;attività determina le condizioni che controllano quando ciascuna di queste pagine di destinazione viene visualizzata e le metriche che determinano quale pagina ha più successo. L’attività è configurata per iniziare e terminare quando vengono soddisfatte determinate condizioni. Queste condizioni possono includere l’avvio e la fine dell’attività entro date specifiche, oppure l’inizio quando l’attività viene approvata e la fine quando viene disattivata.

Pianifica con attenzione durante la progettazione di un’attività. Determina quando deve iniziare l’attività e per quanto tempo dura. Quindi, crea un elenco delle offerte e assegna un tipo di pubblico a ciascuna.

Target include diversi tipi di attività. La tabella seguente fornisce una panoramica di ogni tipo di attività con collegamenti per ulteriori informazioni. Per aiutarti a scegliere meglio il tipo di attività più appropriato, il team di Target ha anche creato la [Guida alle attività di Adobe Target](/help/main/c-activities/target-activities-guide.md).

| Tipo di attività | Descrizione |
|--- |--- |
| [Test A/B](/help/main/c-activities/t-test-ab/test-ab.md) | Il test A/B confronta due o più versioni del contenuto del sito Web per vedere quale versione migliora meglio le conversioni durante un periodo di test predefinito.<br>**Nota:** Ora puoi includere [consigli nelle attività di test A/B](/help/main/c-recommendations/recommendations-as-an-offer.md). Questa funzionalità richiede una [licenza di Target Premium](/help/main/c-intro/intro.md#premium). |
| [Allocazione automatica](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | L&#39;allocazione automatica identifica un vincitore tra due o più esperienze e, di conseguenza, ridistribuisce automaticamente più traffico per aumentare le conversioni, mentre il test continua a essere eseguito e ad apprendere.<br>**Nota:** Ora puoi includere [consigli nelle attività di allocazione automatica](/help/main/c-recommendations/recommendations-as-an-offer.md). Questa funzionalità richiede una [licenza di Target Premium](/help/main/c-intro/intro.md#premium). |
| [Targeting automatico](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<br>![Target Premium](/help/main/assets/premium.png) | La funzione Targeting automatico utilizza l’apprendimento automatico avanzato per identificare più esperienze ad alte prestazioni definite dall’addetto al marketing. Le attività di Targeting automatico forniscono a ogni visitatore l&#39;esperienza più personalizzata in base al suo profilo cliente individuale e al comportamento dei visitatori precedenti con profili simili, al fine di personalizzare i contenuti e favorire le conversioni.<br>**Nota:** ora puoi includere [consigli nelle attività di Targeting automatico](/help/main/c-recommendations/recommendations-as-an-offer.md). Questa funzionalità richiede una [licenza di Target Premium](/help/main/c-intro/intro.md#premium). |
| [Utilizzo dei dati di Analytics](/help/main/c-activities/t-test-ab/t-test-create-ab/create-a4t.md) (A4T) | Puoi configurare un&#39;attività per utilizzare [!DNL Adobe Analytics] come origine per i rapporti. Questo tipo di attività richiede di collegare il tuo account [!DNL Adobe Experience Cloud] sia con [!DNL Analytics] sia con [!DNL Target]. |
| [Test multivariato](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Il test multivariato (Multivariate Testing, MVT) confronta le combinazioni di offerte negli elementi di una pagina per determinare quale combinazione funziona al meglio per un pubblico specifico e identifica quale elemento influisce maggiormente sul successo dell’attività. |
| [Targeting esperienza](/help/main/c-activities/t-experience-target/experience-target.md) | La funzione Targeting esperienza (XT) fornisce contenuti a un pubblico specifico in base a una serie di regole e criteri definiti dall&#39;addetto al marketing.<br>**Nota:** ora puoi includere [consigli nelle attività di Targeting esperienza](/help/main/c-recommendations/recommendations-as-an-offer.md). Questa funzionalità richiede una [licenza di Target Premium](/help/main/c-intro/intro.md#premium). |
| [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>![Target Premium](/help/main/assets/premium.png) | Automated Personalization (AP) combina offerte o messaggi e utilizza l’apprendimento automatico avanzato per abbinare diverse varianti a ciascun visitatore in base al suo profilo cliente, per personalizzare i contenuti e promuovere le conversioni. |
| [Consigli](/help/main/c-recommendations/recommendations.md)<br>![Target Premium](/help/main/assets/premium.png) | Un consiglio determina il modo in cui un prodotto viene suggerito a un utente del sito web, a seconda delle attività dell&#39;utente sul sito.<br>Ad esempio, potrebbe essere utile incoraggiare l&#39;acquirente di uno zaino a considerare l&#39;acquisto di scarpe e bastoncini da trekking. Puoi creare un consiglio che mostra gli elementi spesso acquistati insieme con l&#39;algoritmo “Chi ha acquistato questo ha acquistato anche”. In alternativa, potrebbe essere utile incoraggiare i visitatori a dedicare più tempo al sito multimediale consigliando un video simile a quello che stanno guardando, utilizzando l&#39;algoritmo &quot;Persone che hanno visualizzato questo hanno visto quello&quot;.<br>**Nota:** Ora puoi includere i consigli nelle attività di test A/B (tra cui Allocazione automatica e Targeting automatico) e targeting delle esperienze (XT). Consulta [Consigli come offerta](/help/main/c-recommendations/recommendations-as-an-offer.md). |

## Posizioni {#section_F18FBF1ED23340ED9F39C51971A4E874}

Il termine “posizione” si riferisce in genere a una pagina del sito web. Ma può anche riferirsi a un’ubicazione in un’app mobile, un messaggio e-mail o qualsiasi altro ambito in cui si esegue un’ottimizzazione.

Le posizioni sono elementi essenziali per le attività e le esperienze. Sarai tu a decidere se per una posizione devono essere eseguite le attività seguenti, solo una di esse o nessuna:

* Visualizzare e sostituire il contenuto per i visitatori.
* Registrare il comportamento dei visitatori.

In [!DNL Target Standard], una posizione può essere un qualsiasi elemento in una pagina, purché la pagina contenga una singola riga di codice che abilita [!DNL Target] nella sezione `<head>` di ogni pagina da monitorare. Questa riga di codice richiama le librerie JavaScript necessarie per raccogliere le informazioni e trasmettere esperienze mirate ai visitatori.

Le posizioni vengono combinate con i tipi di pubblico per fornire un numero praticamente infinito di opzioni per indirizzare le informazioni ai clienti. Ad esempio, se un visitatore non è mai stato prima sul tuo sito, puoi presentargli un buono sconto speciale per i nuovi clienti. Allo stesso modo, la pagina potrebbe essere modificata con offerte ottimizzate per i clienti che ritornano.

È inoltre possibile utilizzare le posizioni per monitorare l’avanzamento di un visitatore all’interno del sito Web. Puoi anche utilizzare le posizioni per monitorare se il visitatore completa una metrica di successo specifica, ad esempio l’aggiunta di un articolo al carrello o il completamento di un acquisto.

## Esperienze e progettazioni di pagine {#section_B806FB752EC1470784755C1EB3D4AC70}

Un’esperienza, a volte detta “ricetta”, definisce il contenuto visualizzato sulla pagina e altri elementi della pagina stessa, ad esempio i collegamenti.

Un’esperienza determina quale offerta viene visualizzata in una determinata posizione quando vengono soddisfatte specifiche condizioni di targeting. Ad esempio, per i visitatori che ritornano al sito, l’esperienza fa sì che nella parte superiore della pagina venga presentata un’offerta di spedizione rapida. Se invece si tratta della prima visita di un visitatore, l’esperienza fa sì che nella stessa posizione venga presentato uno sconto del 10%.

Un’esperienza è costituita da offerte, risorse immagine o altri elementi HTML (come i collegamenti) che vengono visualizzati sulla pagina allo scopo di dirigere il visitatore verso il risultato desiderato. [!DNL Target] combina posizioni, offerte ed esperienze per determinare quali contenuti visualizzare sul sito durante uno specifico test.

Un’esperienza può essere rappresentata anche da una diversa progettazione di pagina. Ad esempio, è possibile che un’esperienza includa un insieme di collegamenti nella parte superiore della pagina, e un’altra includa collegamenti diversi o gli stessi disposti in un diverso ordine. Potrebbe essere utile verificare se un’immagine fornisce un incremento maggiore di un’altra, o se è più probabile che venga fatto clic su un annuncio nella parte superiore della pagina piuttosto che un’altra posizione.

[!DNL Target] ottimizza le esperienze per ogni visitatore nei tuoi punti di contatto digitali e le sottopone a test per determinare quale avrà maggior successo. Mediante un targeting delle esperienze attentamente pianificato, puoi fare in modo che i visitatori del sito ricevano le offerte più rilevanti nelle posizioni migliori sulla pagina, ottimizzando le probabilità di successo di una visita.

## Offerte {#section_973D4CC4CEB44711BBB9A21BF74B89E9}

Un’offerta è il contenuto visualizzato sulle pagine web durante le campagne o le attività.

Quando esegui un test sulle pagine web, misuri il successo di ogni esperienza con offerte diverse nelle tue posizioni.

Un’offerta può contenere diversi tipi di contenuto, inclusi:

* Immagine
* Testo
* HTML
* Collegamento
* Pulsante

Ad esempio, una pagina web può visualizzare una tra due offerte, sulla base di un’eventuale precedente visita sul tuo sito da parte del visitatore.

Una *esperienza* determina quale contenuto visualizzare quando vengono soddisfatte determinate condizioni.

## Tipi di pubblico {#section_3F32DA46BDF947878DD79DBB97040D01}

Ottimizza i contenuti destinati ai partecipanti all’attività che soddisfano criteri specifici.

I tipi di pubblico definiscono a chi si rivolge l’attività e sono utilizzati ovunque sia disponibile il targeting.

Il pubblico di [!DNL Target] è un insieme di criteri definiti e collegati ai visitatori. Puoi eseguire il targeting delle offerte per tipi di pubblico (o segmenti) specifici. Solo i visitatori che appartengono a quel pubblico visualizzeranno l’esperienza a loro destinata.

Ad esempio, puoi eseguire il targeting di un’attività per un pubblico composto dai visitatori che usano un particolare sistema operativo o browser.

In alternativa, puoi eseguire il targeting di un’attività per i visitatori provenienti da una determinata area geografica o per chi accede alla pagina da un determinato motore di ricerca.

I tipi di pubblico possono essere salvati e riutilizzati in più attività, oppure possono essere creati per un’attività specifica.

| Tipo di pubblico | Descrizione |
|--- |--- |
| Pubblico riutilizzabile | I tipi di pubblico riutilizzabili possono essere selezionati per qualsiasi attività. Se modifichi uno di questi tipi di pubblico, la modifica viene applicata a tutte le attività che lo utilizzano. |
| Segmenti personalizzati | I segmenti personalizzati (o segmenti specifici della campagna) sono specifici per una determinata campagna in Target Classic. Vengono creati come parte della campagna e non possono essere riutilizzati in altre campagne. |
| Pubblico condiviso | Il pubblico può essere condiviso tra le diverse soluzioni [!DNL Adobe Experience Cloud]. Consulta [Tipi di pubblico](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=it) per alcuni esempi. |

Per informazioni su come il profilo visitatore tiene traccia delle informazioni sui visitatori del sito, consulta [Profili dei visitatori](/help/main/c-target/c-visitor-profile/visitor-profile.md#concept_5E53D1A6DF224D7BAE76F4AE390B9DA1).

## Video di formazione:

I video seguenti contengono ulteriori informazioni sui concetti descritti in questo articolo.

### Tipi di attività (9:03) ![Icona panoramica](/help/main/assets/overview.png)

Questo video spiega i tipi di attività disponibili in [!DNL Target Standard/Premium].

* Descrizione dei tipi di attività inclusi in [!DNL Adobe Target]
* Selezionare il tipo di attività appropriato per i tuoi obiettivi
* Descrizione del flusso di lavoro guidato in tre passaggi da applicare a tutti i tipi di attività

>[!VIDEO](https://video.tv.adobe.com/v/36365?captions=ita)

### Utilizzo dei tipi di pubblico in Adobe Target (6:21) ![Icona Panoramica](/help/main/assets/overview.png)

Questo video spiega come utilizzare i tipi di pubblico in [!DNL Target Standard/Premium].

* Spiegazione del termine “pubblico”
* Spiegazione dei due modi in cui il pubblico viene utilizzato per lʼottimizzazione
* Trovare un pubblico nellʼelenco Tipi di pubblico
* Indirizzare unʼattività a un pubblico
* Utilizzare i tipi di pubblico per la reportistica passiva in un’attività

>[!VIDEO](https://video.tv.adobe.com/v/36328?captions=ita)

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-key-concepts.md}}
