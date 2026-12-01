---
keywords: a/b;a/a;aa;
description: Scopri cos’è un test A/A, perché potresti voler eseguire un test A/A, per quanto tempo dovresti eseguire il test e come interpretare i risultati.
title: Cos’è il test A/A?
feature: A/B Tests
role: User
level: Intermediate
exl-id: 7489f4f5-3655-45f9-a743-651ba1c23c53
TQID: 'https://experienceleague.adobe.com/-kLz0mG8LaFqEbB-9M89vJWTFjfypupbcOQ3MjQz-jQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ab2570eb-4844-49aa-8334-e91a345525e5
    internal-label: A/B Tests
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '915'
ht-degree: 1%
---
# Test A/A {#aa-testing}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri cos&#39;è un test A/A, perché potresti eseguirne uno, perché potresti vedere l&#39;incremento tra esperienze identiche e la best practice per eseguire un test A/A in [!DNL Target].

>[!ENDSHADEBOX]

Un test A/A suddivide il traffico tra due esperienze identiche, pertanto è un modo per verificare che l’attività, l’implementazione e i rapporti funzionino come previsto. Tuttavia, esperienze identiche a volte possono mostrare una differenza nell’incremento. Comprendere il motivo per cui consente di eseguire il test e interpretarne correttamente i risultati.

## Cos’è il test A/A? {#what-is-aa}

Un test A/A differisce da un test A/B standard nel modo in cui viene allocato il traffico e in ciò che desideri apprendere:

* **Test A/B:** Il traffico è allocato a due o più esperienze diverse. Un’esperienza è in genere il &quot;controllo&quot; e le varianti dell’esperienza vengono testate rispetto al controllo per vedere quale esperienza crea il maggior incremento in una data metrica. In genere, si desidera individuare un incremento nella conversione.
* **Test A/A:** il traffico è allocato a due esperienze identiche, in genere con una suddivisione 50/50 del traffico. L&#39;obiettivo è in genere quello di determinare una differenza di *no* tra le esperienze identiche.

## Perché eseguire un test A/A? {#why-aa}

Alcune organizzazioni eseguono test A/A quando implementano un nuovo strumento di test, ad esempio [!DNL Target], per determinare se:

* L’attività è stata impostata correttamente
* Il codice è stato implementato correttamente
* Il reporting è accurato

Anche se poche organizzazioni eseguono test A/A, è buona prassi eseguirli come esperimenti di controllo dell’integrità per creare fiducia dopo l’implementazione dello strumento o prima di eseguire test A/B che potrebbero influire sulla conversione e sui ricavi.

## Perché esperienze identiche possono mostrare incremento {#why-lift}

Ci sono due motivi principali per cui potresti vedere l’incremento in un’esperienza rispetto a un’altra esperienza (identica):

### Il test A/A è stato monitorato continuamente {#data-peeking}

Un problema comune nell’esecuzione di qualsiasi tipo di test, incluso un test A/A, consiste nell’esaminare i risultati in modo continuo e nell’interrompere anticipatamente un test quando si rileva una significatività statistica e si dichiara un’esperienza vincente. Gli analisti fanno spesso ciò che viene chiamato &quot;sbirciamento dei dati&quot;. Il peking dei dati comporta l’esame dei dati del test in anticipo e con frequenza, cercando di determinare quale esperienza funziona meglio. Il rischio è quello di interrompere prematuramente il test, il che potrebbe invalidare i risultati.

In un test A/A, il data peking può spesso causare la visualizzazione dell’incremento da parte degli analisti in un’esperienza, quando in realtà non dovrebbe esserci alcuna differenza, perché le due esperienze sono identiche. Infatti, con un peeking continuo, i test A/A sono *garantiti* per mostrare una &quot;significatività statistica&quot; (vale a dire, un&#39;affidabilità al di sopra di una certa soglia, ad esempio il 95%) ad un certo punto durante il test.

### La rilevanza statistica influisce sui risultati dei test {#statistical-significance}

Il livello di significatività di un test determina la probabilità che il test riporti una differenza significativa nei tassi di conversione tra due esperienze diverse, quando in realtà non c’è alcuna differenza reale. Questo è noto come falso positivo o errore di tipo I. Il livello di significatività è una soglia specificata dall’utente ed esiste un compromesso tra la tolleranza per i falsi positivi e il numero di visitatori che devono essere inclusi nel test per scegliere il livello di significatività corretto.

Un livello di significatività comunemente utilizzato nei test A/A e A/B è 5%, che corrisponde a un livello di affidabilità del 95% (livello di affidabilità = 100% - livello di significatività). Un livello di affidabilità del 95% significa che ogni volta che esegui un test, esiste una probabilità del 5% di rilevare un incremento statisticamente significativo anche se non vi è alcuna differenza tra le esperienze.

Supponi di voler raggiungere un livello di affidabilità del 95% con il test A/A. Con un livello di affidabilità del 95%, 1 test A/A su 20 potrebbe mostrare un incremento statisticamente significativo nelle conversioni. Con un livello di affidabilità del 90%, 1 test su 10 potrebbe mostrare un incremento delle conversioni durante il test di esperienze identiche.

## Best practice {#best-practice}

Se ritieni necessario un test A/A nell’organizzazione, tieni presente che le esperienze identiche potrebbero mostrare temporaneamente una differenza rispetto al controllo. Questo può essere normale, a seconda del tempo in cui il test può essere eseguito. La differenza dovrebbe ridursi con l’aumentare del tempo e dei visitatori. A seconda del livello di significatività del test, esiste anche la possibilità che un’esperienza mostri una differenza in termini di incremento e venga addirittura dichiarata vincitrice.

Utilizza una metodologia di test A/B regolare:

1. Decidi in anticipo la dimensione del campione da utilizzare, in base alla dimensione dell’effetto minimo (l’incremento minimo al di sotto del quale un effetto non è importante per la tua azienda), alla potenza e ai livelli di significatività che ritieni accettabili. Il **[!UICONTROL calcolatore delle dimensioni del campione di Adobe Target]** è uno strumento importante per determinare la dimensione del campione da prendere in considerazione e per quanto tempo si deve eseguire il test. Consulta il [Calcolatore dimensioni campione Adobe Target](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6).

1. Concedi tempo e visitatori adeguati prima di raggiungere qualsiasi conclusione. In un test A/A, l&#39;obiettivo è *non* visualizzare un risultato statisticamente significativo dopo che il test ha raggiunto la dimensione di campione desiderata.

Per informazioni sulla durata di un’attività e altri suggerimenti utili, consulta i seguenti articoli:

* [Per quanto tempo si deve eseguire un test A/B?](/help/main/c-activities/t-test-ab/sample-size-determination.md)
* [Dieci insidie A/B comuni e come evitarle](/help/main/c-activities/t-test-ab/common-ab-testing-pitfalls.md)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-test-ab-aa-testing.md}}
