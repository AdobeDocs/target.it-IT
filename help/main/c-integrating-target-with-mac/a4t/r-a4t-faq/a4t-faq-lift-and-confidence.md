---
keywords: faq;domande frequenti;analytics for target;a4t;incremento;ad hoc;report builder;affidabilità
description: Risposte alle domande su incremento e affidabilità durante l'utilizzo di Analytics per [!DNL Target] (A4T). A4T consente di utilizzare il reporting di Analytics per le attività [!DNL Target].
title: Dove posso trovare informazioni su incremento e affidabilità con A4T?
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 21%
---
# Incremento e affidabilità - Domande frequenti su A4T

Questo argomento contiene le risposte alle domande che vengono spesso poste in merito all&#39;incremento e all&#39;affidabilità quando si utilizza [!DNL Adobe Analytics] come origine per la generazione di rapporti per [!DNL Adobe Target] (A4T).

## Posso eseguire calcoli offline per A4T? {#section_55B5B750E17D414CAECBEECE27B15D81}

+++Risposta
Puoi eseguire calcoli offline per A4T, ma è necessario un ulteriore passaggio di esportazione dei dati di [!DNL Analytics]. Per ulteriori informazioni, vedere [Calcoli statistici nei test A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

+++

## Come viene calcolato l’incremento? {#section_8CAE788EED5646C4B1D64A0D22070734}

+++Risposta
L’incremento è la differenza percentuale tra i risultati della pagina di controllo e una variante di test riuscita.

+++

## Come viene calcolata l’affidabilità? {#section_97DB24D833E742988318CA65DA65DAD9}

+++Risposta
Il livello di affidabilità è una probabilità, espressa in percentuale, che è uguale a `1 - p-value`, dove `p-value` viene calcolato da un test t. Vedi [Calcoli statistici nei test A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

+++

## Perché non riesco a vedere l’incremento e l’affidabilità sulle metriche calcolate? {#lift-confidence}

+++Risposta
Le metriche calcolate non sono attualmente supportate nelle funzioni Incremento e Affidabilità. Analytics calcola le metriche a livello aggregato, anziché a livello di visitatore. Confidence, in particolare, è un calcolo a livello di visitatore.

Gli eventi non calcolati (standard) sono supportati in incremento e affidabilità. Essi diventano il numeratore nella funzione lift; il numeratore non può essere un calcolo di per sé. Il denominatore è la metrica di normalizzazione (impression, visite o visitatori). Alcuni esempi di eventi standard includono ordini, ricavi, conversioni di attività, eventi personalizzati da 1 a 1000 e così via. Le metriche di ottimizzazione comuni, come il tasso di conversazione (Ordini/Visitatore) e RPV (Ricavo/Visitatore), sono supportate in incremento e affidabilità.

Esempi di metriche o casi d’uso non supportati includono:

* Valore medio ordine (ricavi/ordine, per visitatore). AOV non è supportato perché il numeratore è una metrica calcolata. Al contrario, si consiglia di considerare le due metriche che influenzano l’AOV: Ricavo per visitatore e Tasso di conversione.
* Metriche calcolate che corrispondono alla somma degli eventi standard. Ad esempio, puoi tenere traccia di dieci diversi moduli lead in dieci eventi separati, quindi aggiungerli per ottenere l’invio totale di lead. Un metodo consigliato per tenere traccia di questi eventi consiste nell’implementare un singolo evento di invio di lead in Analytics, quindi utilizzare un’eVar per raccogliere il tipo di modulo del lead. L’utilizzo di questo metodo richiede meno variabili e garantisce che sia possibile utilizzare la metrica di invio del singolo lead nelle funzioni di incremento e affidabilità.

+++

## Come gestisce A4T i calcoli di affidabilità? {#section_66115EAF1BA34F7A8FCED7B08DA4F99C}

+++Risposta
[!DNL Adobe Analytics] tratta tutte le metriche come non binarie e pertanto calcola i valori di affidabilità/p in modo diverso rispetto all&#39;utilizzo delle metriche binarie in un normale test t. In particolare, i calcoli utilizzati da A4T consentono a ogni utente di avere un risultato metrico continuo (non solo 1 o 0 per ogni utente), in modo che la varianza (o, in relazione, la deviazione standard) per ogni esperienza debba essere calcolata in modo appropriato. Gli ordini estremi non vengono considerati. Inoltre, il calcolo dell’affidabilità non applica una correzione Bonferroni per offerte multiple.

+++

## L’incremento e l’affidabilità funzionano in Ad Hoc e Report Builder? Se non è una funzione nativa, posso intervenire io? {#section_D8BB69AE700B4C5CB5FD28DB51F9A4E9}

+++Risposta
Incremento e affidabilità non funzionano in Ad Hoc e Report Builder e non puoi calcolarli per variabili continue. È possibile calcolarli manualmente per metriche binarie.
+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-lift-and-confidence.md}}
