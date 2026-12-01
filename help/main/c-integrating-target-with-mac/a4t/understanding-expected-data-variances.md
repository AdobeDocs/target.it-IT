---
keywords: varianze di dati;analytics;differenze;varianza;a4t;analytics for target;analytics come origine per la generazione di rapporti;discrepanze;discrepanza
description: Scopri le varianze di dati previste tra Adobe [!DNL Target] e Analytics quando non si utilizza Analytics per [!DNL Target] (A4T), eliminando completamente la varianza di dati.
title: Varianze di dati previste tra Target e Analytics
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 9e63f309-8ec1-4ed5-a1f9-6c3098a7b8f6
TQID: 'https://experienceleague.adobe.com/ElzOVANCbFvKaQX5D9-gyhWTjAA1rRU1BZZj-tkpdQg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '722'
ht-degree: 15%
---
# Varianze di dati previste tra [!DNL Target] e [!DNL Analytics] {#expected-data-variances}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri le varianze di dati previste tra [!DNL Adobe Target] e [!DNL Adobe Analytics] quando [!DNL Analytics] viene utilizzato e non viene utilizzato come origine per la generazione di rapporti (A4T).

>[!ENDSHADEBOX]

Sono previste varianze di dati tra [!DNL Target] e [!DNL Analytics] quando Analytics è *non* utilizzato come origine per la generazione di rapporti. A4T riduce in modo significativo la varianza dei dati.

## Varianza dei dati prevista quando si utilizza A4T {#expected-using-a4t}

Con A4T, i rapporti delle attività di [!DNL Analytics] e [!DNL Target] utilizzano esclusivamente dati di [!DNL Analytics], pertanto c&#39;è una piccola varianza tra le soluzioni nei rapporti delle attività di [!DNL Target]. In alcune circostanze, tuttavia, i clienti confrontano i dati [!DNL Target] con i dati [!DNL Analytics] al di fuori dell&#39;ambito dell&#39;integrazione A4T e, pertanto, riscontrano i problemi di varianza descritti in questa sezione.

A4T prevede la possibilità che si verifichi un hit [!DNL Target] (nella parte superiore della pagina), ma non un hit [!DNL Analytics] (nella parte inferiore della pagina). Ad esempio, un visitatore carica la pagina, ma chiude il browser prima che venga attivata la chiamata [!DNL Analytics]. In questi casi, A4T esclude l&#39;hit [!DNL Target] dai dati. Consentendo a [!DNL Target] hit (nella parte superiore della pagina) di conteggiare come [!DNL Analytics] hit in assenza di una chiamata [!DNL Analytics] effettiva, si creano incoerenze con i dati impostati in [!DNL Analytics] (inflazione visitatori e così via).

Se in [!DNL Target] è configurato un test di reindirizzamento per dividere il traffico 50/50 (o 25/25/25/25 e così via), il comportamento dell&#39;utente potrebbe non essere diviso in modo uniforme. Una suddivisione irregolare indica che un gruppo di utenti non è riuscito a eseguire una chiamata [!DNL Analytics] sulla pagina di destinazione più spesso degli altri gruppi. La mancata esecuzione della chiamata [!DNL Analytics] per un gruppo ha causato l&#39;esclusione dell&#39;hit [!DNL Target] per l&#39;utente, creando una discrepanza.

Adobe spera di affrontare questo problema in futuro, mentre i team di Adobe lavorano per A4T su Adobe Experience Platform. I team di Adobe stanno determinando come gestire questi diversi eventi che si verificano in momenti diversi della pagina.

## Varianza dei dati prevista quando non si utilizza A4T {#expected-not-using-a4t}

Se [!DNL Analytics] non viene utilizzato come origine per la generazione di rapporti, la varianza prevista dipende dal conteggio dei due sistemi.

| Varianza | Significato |
|---|---|
| 15-20% | Normale, anche con set di dati simili. |
| 35-50% | Possibile con sistemi che contano in modo diverso. |
| Superiore | A volte, le varianze possono essere anche più elevate. |

Anche se i dati reali possono variare significativamente, le tendenze di solito sono costanti. Fintanto che le differenze e le tendenze rimangono coerenti, i dati rimangono preziosi e utili. Se le differenze e le tendenze sono incoerenti, potrebbe significare che qualcosa è impostato in modo errato. In questo caso, contatta il rappresentante dell’account per assistenza.

[!DNL Analytics] utilizza un sistema basato su visite e transazioni, mentre [!DNL Target] utilizza metriche basate sui visitatori. Ogni volta che un visitatore apre una pagina, conta una visita in [!DNL Analytics], ma [!DNL Target] non conta la visita finché non vengono soddisfatte le condizioni impostate nell&#39;attività.

I rapporti in [!DNL Target] mostrano le prestazioni in base alla mbox di conversione selezionata quando l&#39;attività è definita. Tuttavia, questi dati della mbox di conversione non vengono inviati a [!DNL Analytics], che dispone di proprie variabili di conversione definite dall&#39;implementazione di assegnazione tag [!DNL Analytics]. Se sono previsti dati identici (ad esempio, se la pagina di conferma dell&#39;ordine di un retailer contiene sia una mbox di conversione che un evento di acquisto [!DNL Analytics]), i dati possono differire a causa del posizionamento di questi tag. In generale, le tendenze nelle relazioni dei due prodotti sono simili.

Le varianze di dati previste possono essere causate da differenze tecniche e di business.

### Esempi di varianze tecniche {#section_C3B50ED2E2F9416FAC91437CF1A87369}

I seguenti elementi possono causare varianze di dati in base a differenze tecniche:

* [!DNL Target] visitatori devono consentire i cookie e JavaScript.
* I cookie di prima parte e di terze parti vengono elaborati in modo diverso. Di conseguenza, i dati di questi tipi di cookie non corrispondono.
* Posizione relativa dei tag sulle pagine e &quot;perdita&quot; causata dai visitatori che escono dalla pagina prima del caricamento completo.
* Considerazioni sul fuso orario.
* Differenze tra i dispositivi conteggiabili.

### Esempi di varianze di business {#section_2E1EB5E15BB64A1A80E4CDB1A5062AEE}

I seguenti elementi possono causare varianze di dati in base a differenze di business:

* Differenze tra le metriche visitatore e visita.
* Il targeting delle attività esclude alcuni visitatori.
* Una singola mbox su più pagine, contando i visitatori su ciascuna di esse.
* Le priorità delle attività possono includere alcuni visitatori ed escluderne altri in una pagina.
* I visitatori che si sono convertiti una volta possono essere conteggiati nuovamente quando rientrano nell’attività.
* [!DNL Analytics] conta tutte le conversioni per tutte le visite e i visitatori, ma [!DNL Target] conta solo le conversioni per le visite e i visitatori inclusi nell&#39;attività.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-understanding-expected-data-variances.md}}
