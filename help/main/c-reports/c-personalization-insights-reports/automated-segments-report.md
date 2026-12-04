---
keywords: Targeting;rapporto AP;rapporti di personalizzazione automatizzata;targeting automatico;targeting automatico;rapporto di targeting automatico;report di targeting automatico;personalizzazione;approfondimenti;segmenti automatizzati;FAQ;domande frequenti
description: Scopri in che modo i diversi segmenti definiti dai modelli di personalizzazione Adobe [!DNL Target] rispondono alle offerte o esperienze dell'attività visualizzando il rapporto Segmenti automatizzati.
title: Cos’è il rapporto Segmenti automatizzati?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: d21517b7-770b-4618-9899-7ac4948c2a8b
TQID: 'https://experienceleague.adobe.com/ZC68Nd--YErTUrEfPs3GOVUsG03-QiTjos81TPRr2Yg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '1223'
ht-degree: 30%
---

# Rapporto [!UICONTROL Segmenti automatizzati] {#automated-segments-report}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come accedere e interpretare il rapporto **[!UICONTROL Segmenti automatizzati]**, che mostra come i diversi visitatori rispondono alle offerte ed esperienze di un&#39;attività di AP o AT.

>[!ENDSHADEBOX]

Il rapporto **[!UICONTROL Segmenti automatizzati]** è uno dei due rapporti **[!UICONTROL Informazioni di Personalization]** disponibili per gli utenti di **[!UICONTROL attività di Automated Personalization]** (AP) e **[!UICONTROL Targeting automatico]** (AT). Diversi visitatori rispondono in modo diverso alle offerte ed esperienze nell&#39;attività di AP o AT. Questo rapporto mostra la risposta dei diversi segmenti automatizzati definiti dai modelli di personalizzazione [!DNL Target].

Per informazioni sui requisiti che un&#39;attività deve soddisfare per visualizzare il report, vedere [Considerazioni](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations).

## Accedere al rapporto {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

Per accedere al report, segui i passaggi descritti in [Accedi ai report](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports) e fai clic sull&#39;icona **[!UICONTROL Segmenti automatizzati]** ( ![Rapporto Segmenti automatizzati](/help/main/assets/icons/AutomatedSegment.svg) ). Il rapporto non è disponibile per almeno 15 giorni dopo l’attivazione dell’attività.

Gli intervalli di date disponibili sono 15, 30 e 60 giorni. Quando scarichi il rapporto in formato CSV, il download include altri segmenti automatizzati oltre ai segmenti principali inclusi nell’interfaccia utente, così come le prestazioni di quei segmenti rispetto alle offerte o esperienze.

## Interpretare il rapporto

La tabella seguente spiega come interpretare il rapporto e ne descrive gli elementi:

| Elemento | Dettagli |
|--- |--- |
| Pannello laterale sinistro | Nel pannello laterale sinistro sono elencati fino a 100 dei segmenti automatizzati più grandi identificati dai modelli di personalizzazione [!DNL Target] per questa attività. Un segmento automatizzato è simile a un pubblico, ma è definito dai modelli di personalizzazione [!DNL Target] anziché dall&#39;addetto al marketing. Ciascun segmento automatizzato è composto da valori specifici (o intervalli di valore) di attributi specifici.<br>I segmenti automatizzati possono sovrapporsi. I segmenti automatizzati possono essere definiti da uno, due, tre o quattro attributi. Per ulteriori informazioni, consulta gli esempi seguenti.<br>Per ulteriori informazioni sui modelli di personalizzazione [!DNL Target], vedere [Algoritmo Foresta casuale](/help/main/c-activities/t-automated-personalization/algo-random-forest.md). Per ulteriori informazioni sugli attributi utilizzati dai modelli per creare i segmenti automatizzati, vedere [Raccolta di dati per gli algoritmi Personalization di Target](/help/main/c-activities/t-automated-personalization/ap-data.md). |
| Grafico centrale | I grafici centrali mostrano le prestazioni del contenuto dell’attività per il segmento automatico evidenziato. Quando fai clic sui vari segmenti nel pannello a sinistra, si aggiornano i grafici centrali. |
| Grafici a torta | I grafici a torta nella parte superiore del pannello centrale mostrano le dimensioni del segmento automatizzato e il numero totale di visite personalizzate nell’attività. Le visite personalizzate includono solo il traffico per il quale il modello di personalizzazione [!DNL Target] ha selezionato l&#39;offerta o l&#39;esperienza. Sono esclusi il traffico di controllo, il traffico gestito dal modello vincitore complessivo e il traffico casuale utilizzato per continuare l’addestramento dei modelli. La dimensione del segmento si basa solo su visite personalizzate.<br>![Grafico a torta](/help/main/c-reports/assets/pie.png) |
| Istogramma a doppio asse | L&#39;istogramma a doppio asse include le informazioni sulle visite e sulle conversioni dell&#39;offerta o esperienza per quel segmento automatizzato specifico. |
| Barra rosa | La barra rosa rappresenta il tasso di conversione e utilizza l&#39;asse inferiore del grafico. Posiziona il puntatore sulla barra per ulteriori informazioni. |
| Barra blu | La barra blu rappresenta il numero di visite e utilizza l&#39;asse superiore del grafico. Posiziona il puntatore sulla barra per ulteriori informazioni. |
| Linea punteggiata grigia | La linea punteggiata grigia rappresenta il tasso di conversione per tutte le visite personalizzate nell’attività, in tutte le offerte o esperienze e nei segmenti automatizzati. |

### Esempio di segmento automatizzato 1

Questo segmento automatizzato viene definito in base a un solo attributo. I visitatori inclusi nel segmento automatizzato hanno visualizzato questa attività di Personalizzazione automatizzata in un giorno feriale al di fuori del normale orario lavorativo o in un weekend.

![Esempio di rapporto Segmenti automatizzati 1](/help/main/c-reports/assets/automated_segment_example_1.png)

### Esempio di segmento automatizzato 2

Questo segmento automatizzato viene definito in base a due attributi. I visitatori inclusi in questo segmento automatizzato che hanno visualizzato questa attività di Personalizzazione automatizzata hanno effettuato meno di tre visualizzazioni nella visita in questione ed erano geograficamente localizzati a una latitudine tra 42.57 e 47.29 (all&#39;incirca tra New Hampshire/Oregon e Washington/Maine per una società con sede negli Stati Uniti).

![Rapporto Segmenti automatizzati, esempio 2](/help/main/c-reports/assets/automated_segment_example_2.png)

## Domande frequenti

Le seguenti domande si applicano al report **[!UICONTROL Segmenti automatizzati]**. Per le domande applicabili a entrambi i report **[!UICONTROL Personalization Insights]**, vedi [Domande frequenti](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions).

+++ Cos’è un segmento automatizzato?

Un segmento automatizzato è simile a un pubblico, ma è definito dai modelli di personalizzazione [!DNL Target] anziché dall&#39;addetto al marketing.

Un segmento automatizzato è composto da valori specifici (o intervalli di valore) di attributi specifici. Vedere gli esempi in [Interpretare il report](#interpret-the-report). I segmenti automatizzati non si escludono a vicenda: esistono sovrapposizioni tra di essi.

Per ulteriori informazioni sull&#39;algoritmo di personalizzazione Foresta casuale, ovvero la base dei modelli di personalizzazione [!DNL Target], vedere [Algoritmo Foresta casuale](/help/main/c-activities/t-automated-personalization/algo-random-forest.md).

+++

+++ Cosa determina l’ordine dei segmenti automatizzati?

Per ogni segmento viene calcolato un punteggio in base alle sue dimensioni e prestazioni nel contenuto dell&#39;attività. La combinazione di questi input determina l’ordine dei segmenti automatizzati, in modo che i segmenti più grandi con differenze più grandi nella risposta ai diversi contenuti vengano visualizzati più vicini all’inizio dell’elenco dei segmenti.

L’ordine degli attributi all’interno di una scheda segmento non è basato su alcuna logica. L’ordine delle schede si basa solo sulla classificazione descritta sopra.

+++

+++ Perché tutte le schede in un’esperienza di Personalizzazione automatizzata con più schede mostrano lo stesso tasso di conversione quando si utilizza &quot;Qualsiasi scheda selezionata&quot;?

In **[!UICONTROL Automated Personalization]**, l&#39;ottimizzazione e il reporting vengono valutati a livello di esperienza, non a livello di singola scheda o componente. La metrica di successo **[!UICONTROL Qualsiasi scheda selezionata]** registra una conversione quando un visitatore fa clic su almeno una scheda nell&#39;esperienza.

Poiché il clic è attribuito all&#39;esperienza nel suo complesso, tutte le schede in tale esperienza possono visualizzare gli stessi conteggi di conversione e tassi di conversione nei rapporti, inclusi **[!UICONTROL Segmenti automatizzati]**. Questo comportamento è previsto e riflette il modo in cui **[!UICONTROL Automated Personalization]** ottimizza le combinazioni di contenuto anziché le singole schede.

+++

+++ Perché nel rapporto di Segmenti automatizzati non sono visibili tutte le offerte o esperienze?

Le attività di PA e TA creano un modello per ogni offerta (nel caso di PA) e un modello per esperienze (nel caso di TA). Queste attività iniziano a gestire il traffico personalizzato e a creare **[!UICONTROL Registri di personalizzazione]** a partire da due modelli. Se non trovi tutte le offerte o le esperienze in **[!UICONTROL Personalization Insights]**, è probabile che i modelli non siano generati per tali offerte o esperienze specifiche. Per verificare, visualizza il report **[!UICONTROL Riepilogo]** della tua attività. Un’icona dell’orologio accanto a un’offerta o esperienza indica che il relativo modello non è ancora stato creato.

+++

+++ Perché il traffico totale dei visitatori nel rapporto Segmenti automatizzati non corrisponde al rapporto di riepilogo di AP o AT?

I rapporti di **[!UICONTROL Personalization Insights]** includono solo i visitatori che hanno visto un contenuto selezionato dai modelli di personalizzazione [!DNL Target]. Non considerano il traffico di controllo o il traffico gestito dal modello vincitore complessivo. Questo tipo di traffico è denominato traffico personalizzato.

Il rapporto sulle prestazioni di riepilogo in AP e AT include il controllo rispetto al traffico di destinazione. Il traffico mirato include il traffico personalizzato, nonché quello gestito tramite il modello vincitore complessivo e quello gestito in modo casuale utilizzato per continuare l&#39;apprendimento.

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-automated-segments-report.md}}
