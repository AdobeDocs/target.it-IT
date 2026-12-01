---
keywords: faq;domande frequenti;analytics for target;a4t;incremento;ad hoc;report builder;affidabilità
description: Risposte alle domande su incremento e affidabilità durante l'utilizzo di Analytics per [!DNL Target] (A4T). A4T abilita il reporting di Analytics per le attività [!DNL Target].
title: Incremento e affidabilità - Domande frequenti su A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 42fd179b-944a-4a0a-b299-85ea4a7ea244
TQID: 'https://experienceleague.adobe.com/QirHdzsM8SfNeGdQPEPM51KUqD5TDFUQmaB4th4-htY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '537'
ht-degree: 4%
---
# Incremento e affidabilità - Domande frequenti su A4T {#a4t-faq-lift-and-confidence}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri le risposte alle domande frequenti su incremento e affidabilità quando [!DNL Analytics] viene utilizzato come origine per la generazione di rapporti per [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Questa pagina risponde alle domande frequenti su incremento e affidabilità quando [!DNL Adobe Analytics] viene utilizzato come origine per la generazione di rapporti per [!DNL Adobe Target] (A4T).

+++ Calcoli offline per A4T

I calcoli offline possono essere eseguiti per A4T, ma richiedono un passaggio con esportazioni di dati in [!DNL Analytics]. Per ulteriori informazioni, vedere [Calcoli statistici nei test A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

+++

+++ Come vengono calcolati incremento e affidabilità

**Incremento** è la differenza percentuale tra i risultati della pagina di controllo e una variante di test riuscita.

**Affidabilità** è una probabilità, espressa in percentuale, che è uguale a `1 - p-value`, dove `p-value` viene calcolato da un test t. Per ulteriori informazioni, vedere [Calcoli statistici nei test A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

+++

+++ Incremento e affidabilità non disponibili per le metriche calcolate

Le metriche calcolate non sono attualmente supportate nelle funzioni Incremento e Affidabilità. [!DNL Analytics] calcola le metriche a livello aggregato, anziché a livello di visitatore. Confidence, in particolare, è un calcolo a livello di visitatore.

Gli eventi non calcolati (standard) sono supportati in incremento e affidabilità. Diventano il numeratore nella funzione lift. Il numeratore non può essere un calcolo di per sé. Il denominatore è la metrica di normalizzazione (impression, visite o visitatori). Alcuni esempi di eventi standard includono ordini, ricavi, conversioni di attività, eventi personalizzati da 1 a 1000 e così via. Le metriche di ottimizzazione comuni, come il tasso di conversione (Ordini/Visitatore) e RPV (Ricavo/Visitatore), sono supportate in incremento e affidabilità.

Esempi di metriche o casi d’uso non supportati includono:

* Valore medio ordine (ricavi/ordine, per visitatore). AOV non è supportato perché il numeratore è una metrica calcolata. Al contrario, si consiglia di considerare le due metriche che influenzano l’AOV: Ricavo per visitatore e Tasso di conversione.
* Metriche calcolate che corrispondono alla somma degli eventi standard. Ad esempio, è possibile tenere traccia di dieci diversi moduli lead in dieci eventi separati e quindi aggiungerli per ottenere il totale degli invii di lead. Un metodo consigliato per tenere traccia di questi eventi consiste nell&#39;implementare un singolo evento di invio lead in [!DNL Analytics] e quindi utilizzare un eVar per raccogliere il tipo di modulo lead. Questo metodo richiede un numero inferiore di variabili e garantisce che la metrica di invio del singolo lead possa essere utilizzata nelle funzioni di incremento e affidabilità.

+++

+++ Calcoli dell’affidabilità in A4T

[!DNL Adobe Analytics] tratta tutte le metriche come non binarie e quindi calcola l&#39;affidabilità e i valori p in modo diverso rispetto all&#39;utilizzo di metriche binarie in un normale test t. In particolare, i calcoli utilizzati da A4T consentono a ogni utente di avere un risultato metrico continuo (non solo 1 o 0 per ogni utente), in modo che la varianza (o, in relazione, la deviazione standard) per ogni esperienza debba essere calcolata in modo appropriato. Gli ordini estremi non vengono considerati. Inoltre, il calcolo dell’affidabilità non applica una correzione Bonferroni per offerte multiple.

+++

+++ Incremento e affidabilità in Ad Hoc Analysis e Report Builder

Incremento e affidabilità non funzionano in Ad Hoc Analysis o Report Builder e non possono essere calcolati manualmente per variabili continue. È possibile calcolarli manualmente per le metriche binarie.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-lift-and-confidence.md}}
