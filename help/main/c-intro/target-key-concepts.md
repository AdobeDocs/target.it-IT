---
keywords: Panoramica e riferimenti;tipi di attività;introduzione
description: Scopri le nozioni di base di Adobe Target. Questo articolo presenta Target, i suoi tipi di attività e altre funzioni.
title: Concetti chiave di Target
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
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '1365'
ht-degree: 18%
---

# Concetti chiave di Target {#target-key-concepts}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri i concetti chiave di [!DNL Adobe Target]: attività, posizioni, esperienze, offerte e pubblico.

>[!ENDSHADEBOX]

Questi concetti sono i blocchi predefiniti di ogni test e personalizzazione in [!DNL Adobe Target]. La comprensione di ogni descrizione semplifica la pianificazione delle attività e il loro funzionamento congiunto.

## Attività e test {#activities-and-tests}

Un’attività determina le esperienze potenziali di un visitatore del sito.

Ad esempio, un’attività può testare due pagine di destinazione: una che evidenzia le scarpe estive da donna e una che evidenzia abbigliamento estivo generico. L’attività determina le condizioni che controllano quando viene visualizzata ogni pagina e le metriche che determinano quale pagina ha più successo. L’attività inizia e termina quando vengono soddisfatte determinate condizioni, ad esempio date specifiche, o quando l’attività viene approvata e successivamente disattivata.

Pianifica con attenzione durante la progettazione di un’attività. Determina quando inizia l’attività e quanto dura, quindi elenca le offerte e assegna un pubblico target a ciascuna.

### Tipi di attività {#activity-types}

[!DNL Target] include diversi tipi di attività. La tabella seguente fornisce una panoramica di ciascun tipo, con collegamenti per ulteriori informazioni. Per facilitare la scelta del tipo di attività migliore, il team [!DNL Target] ha anche creato la [Guida alle attività di Adobe Target](/help/main/c-activities/target-activities-guide.md).

| Tipo di attività | Descrizione |
|---|---|
| [Test A/B](/help/main/c-activities/t-test-ab/test-ab.md) | Confronta due o più versioni del contenuto del sito web per vedere quale versione migliora in modo più efficace le conversioni durante un periodo di test pre-specificato. |
| [Allocazione automatica](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Identifica un vincitore tra due o più esperienze e ridistribuisce automaticamente più traffico per aumentare le conversioni, mentre il test continua a essere eseguito e ad apprendere. |
| [Targeting automatico](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<br>![Target Premium](/help/main/assets/premium.png) | Utilizza l’apprendimento automatico avanzato per identificare più esperienze ad alte prestazioni definite dall’addetto al marketing. Le attività di Targeting automatico forniscono a ogni visitatore l’esperienza più personalizzata, in base al suo profilo cliente individuale e al comportamento dei visitatori precedenti con profili simili, al fine di personalizzare i contenuti e favorire le conversioni. |
| [Utilizzo dei dati di Analytics](/help/main/c-activities/t-test-ab/t-test-create-ab/create-a4t.md) (A4T) | Configura un&#39;attività per utilizzare [!DNL Adobe Analytics] come origine per la generazione di rapporti. Questo tipo di attività richiede che l&#39;account [!DNL Adobe Experience Cloud] sia collegato a [!DNL Analytics] e [!DNL Target]. |
| [Test multivariato](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Multivariate Testing (MVT) confronta le combinazioni di offerte negli elementi di una pagina per determinare quale combinazione funziona meglio per un pubblico specifico e identifica quale elemento influisce maggiormente sul successo dell’attività. |
| [Targeting esperienza](/help/main/c-activities/t-experience-target/experience-target.md) | La funzione Targeting esperienza (XT) fornisce contenuti a un pubblico specifico, in base a una serie di regole e criteri definiti dall’addetto al marketing. |
| [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>![Target Premium](/help/main/assets/premium.png) | Automated Personalization (AP) combina offerte o messaggi e utilizza l’apprendimento automatico avanzato per abbinare diverse varianti a ciascun visitatore, in base al suo profilo cliente, per personalizzare i contenuti e favorire le conversioni. |
| [Consigli](/help/main/c-recommendations/recommendations.md)<br>![Target Premium](/help/main/assets/premium.png) | Determina il modo in cui un prodotto viene suggerito a un visitatore del sito web, a seconda delle attività di quel visitatore sul sito.<br>Ad esempio, per incoraggiare l&#39;acquirente di uno zaino a considerare l&#39;acquisto di scarpe e bastoncini da trekking, un consiglio può mostrare gli articoli spesso acquistati insieme, utilizzando l&#39;algoritmo &quot;Chi ha acquistato questo ha acquistato anche quello&quot;. Per incoraggiare i visitatori a trascorrere più tempo su un sito multimediale, un consiglio può suggerire video simili a quello che viene guardato, utilizzando l’algoritmo &quot;Persone che hanno visualizzato questo hanno visualizzato anche quello&quot;. |

>[!NOTE]
>
>I consigli possono ora essere inclusi nelle attività di test A/B (tra cui Allocazione automatica e Targeting automatico) e targeting delle esperienze. Consulta [Consigli come offerta](/help/main/c-recommendations/recommendations-as-an-offer.md). Questa funzionalità richiede una [licenza Target Premium](/help/main/c-intro/intro.md#premium).

## Posizioni {#locations}

In genere, una posizione è una pagina di un sito web. Una posizione può anche essere un luogo all’interno di un’app mobile, un’e-mail o qualsiasi altro luogo in cui viene eseguita un’ottimizzazione.

Le posizioni sono elementi essenziali per le attività e le esperienze. Ogni posizione può eseguire una delle seguenti operazioni, entrambe o nessuna delle due seguenti:

* Visualizzare e sostituire il contenuto per i visitatori.
* Registrare il comportamento dei visitatori.

In [!DNL Target Standard], una posizione può essere qualsiasi elemento in una pagina, purché ogni pagina da monitorare contenga una singola riga di codice nella sezione `<head>` che abilita [!DNL Target]. Questa riga di codice richiama le librerie JavaScript necessarie per raccogliere informazioni e fornire esperienze mirate ai visitatori.

La combinazione di posizioni e pubblico offre un numero quasi infinito di opzioni per il targeting delle informazioni. Ad esempio, un visitatore che non è mai stato sul sito prima può vedere un coupon di sconto per i nuovi clienti, mentre la pagina può visualizzare offerte più ottimizzate per restituire i clienti ai visitatori che sono già stati sul sito.

Le posizioni possono anche monitorare l’avanzamento di un visitatore tramite un sito web e se il visitatore completa una metrica di successo specifica, ad esempio l’aggiunta di un articolo al carrello o il completamento di un acquisto.

## Esperienze e progettazioni di pagine {#experiences}

Un’esperienza, a volte detta ricetta, definisce il contenuto visualizzato in una pagina e in altri elementi della pagina stessa, ad esempio i collegamenti.

Un’esperienza determina quale offerta viene visualizzata in una determinata posizione quando vengono soddisfatte specifiche condizioni di targeting. Ad esempio, un’esperienza può mostrare un’offerta per la spedizione di due giorni nella parte superiore della pagina a un visitatore di ritorno e uno sconto del 10% nella stessa posizione a un nuovo visitatore.

Un’esperienza è costituita dalle offerte, dalle risorse immagine o da altri elementi HTML (come i collegamenti) visualizzati nella pagina per indirizzare il visitatore verso il risultato desiderato. [!DNL Target] combina posizioni, offerte ed esperienze per determinare quale contenuto visualizzare su un sito durante uno specifico test.

Un’esperienza può essere rappresentata anche da una diversa progettazione di pagina. Ad esempio, un’esperienza può avere un set di collegamenti nella parte superiore della pagina, mentre un’altra esperienza può avere collegamenti diversi, o gli stessi collegamenti in un ordine diverso. Un test può anche determinare se un’immagine fornisce un incremento maggiore rispetto a un’altra, o se è più probabile che un annuncio venga fatto clic vicino alla parte superiore di una pagina o in una posizione diversa.

[!DNL Target] ottimizza le esperienze per ogni visitatore nei diversi punti di contatto digitali ed esegue test su diverse esperienze per determinare quale ha più successo. Il targeting accurato delle esperienze assicura che i visitatori del sito vedano le offerte più rilevanti nelle posizioni giuste sulla pagina, migliorando le possibilità di successo di una visita.

## Offerte {#offers}

Un’offerta è costituita dal contenuto visualizzato sulle pagine web durante campagne o attività. Quando vengono testate le pagine web, il successo di ogni esperienza viene misurato con offerte diverse nelle posizioni.

Un’offerta può contenere diversi tipi di contenuto, inclusi:

* Immagine
* Testo
* HTML
* Collegamento
* Pulsante

Ad esempio, in una pagina web possono essere visualizzate due offerte, a seconda che il visitatore sia già stato sul sito in precedenza.

## Tipi di pubblico {#audiences}

I tipi di pubblico definiscono il target di un’attività e vengono utilizzati ovunque sia disponibile il targeting. Ottimizzano i contenuti mirati per i partecipanti all&#39;attività che soddisfano criteri specifici.

Il pubblico di [!DNL Target] è un insieme di criteri definiti e collegati ai visitatori. Le offerte possono essere indirizzate a tipi di pubblico specifici (o segmenti) e solo i visitatori che appartengono a tale pubblico visualizzano l’esperienza a cui sono destinate. Ad esempio, un’attività può essere indirizzata a un pubblico composto da visitatori che utilizzano un particolare browser o sistema operativo, visitatori da un’area geografica o persone che accedono alla pagina da un determinato motore di ricerca.

I tipi di pubblico possono essere salvati e riutilizzati in più attività, oppure possono essere creati per un’attività specifica.

| Tipo di pubblico | Descrizione |
|---|---|
| Pubblico riutilizzabile | Può essere selezionato per qualsiasi attività. Se modifichi uno di questi tipi di pubblico, la modifica viene applicata a tutte le attività che lo utilizzano. |
| Segmenti personalizzati | Noti anche come segmenti specifici della campagna. Specifico per una campagna in Target Classic. Creato come parte della campagna e non può essere riutilizzato in altre campagne. |
| Pubblico condiviso | Può essere condiviso tra [!DNL Adobe Experience Cloud] soluzioni. Consulta [Tipi di pubblico](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=it) per alcuni esempi. |

Per informazioni su come il profilo visitatore tiene traccia delle informazioni sui visitatori di un sito, consulta [Profili visitatore](/help/main/c-target/c-visitor-profile/visitor-profile.md).

## Video di formazione {#training-videos}

I video seguenti contengono ulteriori informazioni sui concetti descritti in questa pagina.

+++ Tipi di attività (9:03)

Questo video spiega i tipi di attività disponibili in [!DNL Target Standard/Premium].

* Descrizione dei tipi di attività inclusi in [!DNL Adobe Target]
* Selezionare il tipo di attività appropriato per i tuoi obiettivi
* Descrizione del flusso di lavoro guidato in tre passaggi da applicare a tutti i tipi di attività

>[!VIDEO](https://video.tv.adobe.com/v/36365?captions=ita)

+++

+++ Utilizzo dei tipi di pubblico in Adobe Target (6:21)

Questo video spiega come utilizzare i tipi di pubblico in [!DNL Target Standard/Premium].

* Spiegazione del termine “pubblico”
* Spiegazione dei due modi in cui il pubblico viene utilizzato per lʼottimizzazione
* Trovare un pubblico nellʼelenco Tipi di pubblico
* Indirizzare unʼattività a un pubblico
* Utilizzare i tipi di pubblico per la reportistica passiva in un’attività

>[!VIDEO](https://video.tv.adobe.com/v/36328?captions=ita)

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-key-concepts.md}}
