---
keywords: report;metodologia statistica;calcoli statistici;statistiche;media;tasso di conversione;ricavi per visitatore;rpv;intervallo di affidabilità;incremento;test t welch;offline calcoli
description: Scopri i calcoli statistici utilizzati nelle attività manuali [!UICONTROL Test A/B] in [!DNL Adobe Target].
title: Come posso ottenere informazioni sui calcoli statistici utilizzati nelle attività [!UICONTROL A/B Test]?
feature: Reports
role: User
level: Experienced
exl-id: 5f7377b9-0567-4b6f-8968-4696b2088d0a
TQID: 'https://experienceleague.adobe.com/LEFFg6KjhxYM0jMRGOPcHwLzZ07SOBh-Faf3JK3Pfn4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 0%
---
# Calcoli statistici nei test A/Bn {#statistical-calculations}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come [!DNL Adobe Target] calcola il tasso di conversione, l&#39;incremento e l&#39;affidabilità dei test A/Bn manuali con le metodologie di test t e Bayesian di Welch.

>[!ENDSHADEBOX]

Questo articolo documenta i calcoli statistici dettagliati utilizzati nei test A/Bn manuali in [!DNL Adobe Target]. Fornisce le definizioni per **[!UICONTROL Tasso di conversione]**, **[!UICONTROL Intervallo di affidabilità del Tasso di conversione]**, **[!UICONTROL Incremento]**, **[!UICONTROL Intervallo di affidabilità per Incremento]**, **[!UICONTROL Affidabilità]** e le metriche di decisione **[!UICONTROL Bayesiano]**.

## Metodologie statistiche

Un&#39;attività **[!UICONTROL Test A/B]** (Manuale) supporta due metodologie statistiche selezionate per attività in [Obiettivi e impostazioni](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology):

| Metodologia | Dettagli | Disponibilità |
|--- |--- |--- |
| [Test t di Welch](#welchs-t-test) | Metodologia frequente che riporta una percentuale di **[!UICONTROL affidabilità]** e un intervallo di affidabilità, in base a un test di ipotesi a dimensione campione fissa. | Utilizzato per attività con un obiettivo primario di **[!UICONTROL Ricavi]** o **[!UICONTROL Coinvolgimento]**. |
| [Bayesiano](#bayesian-statistics) | Una metodologia che riporta i risultati come probabilità, ad esempio **[!UICONTROL Possibilità di controllo del battito]** e intervalli credibili, calcolati dalla distribuzione posteriore completa della metrica obiettivo di ogni esperienza. | Disponibile solo per le attività la cui metrica obiettivo principale è **[!UICONTROL Conversione]**. |

## Test t di Welch {#welchs-t-test}

Nelle sezioni seguenti vengono illustrati i calcoli alla base delle colonne del rapporto illustrate nella figura seguente.

![Report di destinazione che mostra il [!UICONTROL Tasso di conversione], [!UICONTROL Incremento medio e intervallo di affidabilità] e [!UICONTROL Affidabilità] di un&#39;attività Test A/B.](/help/main/c-reports/statistical-methodology/img/target_report.png)

### Tasso di conversione e ricavo per visitatore (RPV)

La figura seguente mostra il **[!UICONTROL Tasso di conversione]**, l&#39;**[!UICONTROL Intervallo di affidabilità del tasso di conversione]** e il numero di **[!UICONTROL Conversioni]** in un report [!DNL Target]. Ad esempio, la prima riga mostra che, per l&#39;Esperienza A, il **[!UICONTROL Tasso di conversione]** è 25,81%, il **[!UICONTROL Intervallo di affidabilità]** è ±7,7% e sono state registrate 32 conversioni. Dato che 124 visitatori hanno visto l&#39;esperienza, questo equivale a 32/124 = 25,81%.

<p style="text-align:center;"><img width="25%" src="img/conv_rate.png"></p>

Il tasso di conversione, o **media**, *μ<sub></sub>*, di ogni esperienza ** in un esperimento è definito come il rapporto tra la somma della metrica e il numero di unità assegnate a quella metrica, *N<sub></sub>*:

<p style="text-align:center;"><img width="125px" src="img/mean_definition.png"></p>

In questa formula:

* *Y<sub>i</sub>* è il valore della metrica per ogni unità *i* assegnata a una determinata esperienza **.

* La somma delle unità *i* dipende dalla scelta della metodologia di conteggio:

  * Se si utilizza **[!UICONTROL Visitatori]** come metodologia di conteggio, ogni unità è un visitatore univoco, definito come partecipante univoco all&#39;attività per tutta la durata dell&#39;attività.
  * Se si utilizza **[!UICONTROL Visite]** come metodologia di conteggio, ogni unità è una visita univoca, definita come partecipante univoco a un&#39;esperienza durante una sessione di [!DNL Target] (con un `sessionId` univoco). Quando `sessionId` cambia o il visitatore raggiunge il passaggio di conversione, viene conteggiata una nuova visita.
  * Se si utilizza **[!UICONTROL Activity Impression]** come metodologia di conteggio, ogni unità è un&#39;impression univoca, definita come ogni volta che un visitatore carica una pagina dell&#39;attività.

### Intervallo di confidenza della media (tasso di conversione)

L’intervallo di confidenza del tasso di conversione è l’intervallo di possibili tassi di conversione coerenti con i dati sottostanti.

Quando esegui un esperimento, il tasso di conversione di un’esperienza è una *stima* del tasso di conversione &quot;true&quot;. Per quantificare l&#39;incertezza in questa stima, [!DNL Target] utilizza un intervallo di affidabilità. [!DNL Target] segnala sempre un intervallo di affidabilità del 95%, il che significa che, alla fine, il 95% degli intervalli di affidabilità calcolati include l&#39;effettivo tasso di conversione dell&#39;esperienza.

Un intervallo di affidabilità del 95% del tasso di conversione *μ<sub></sub>* è definito come l&#39;intervallo di valori:

<p style="text-align:center;"><img width="30%" src="img/confidence_interval.png"></p>

L’errore standard per la media è definito come segue:

<p style="text-align:center;"><img width="75px" src="img/se_conv_continuous.png"></p>

Si utilizza una stima imparziale della deviazione standard del campione:

<p style="text-align:center;"><img width="200px" src="img/stdev_definition.png"></p>

Quando la campagna è un tasso di conversione (ovvero, quando la metrica di conversione è binaria), l’errore standard si riduce a:

<p style="text-align:center;"><img width="150px" src="img/se_conv.png"></p>

### Incremento

La figura seguente mostra l&#39;incremento **[!UICONTROL Lift]** e l&#39;intervallo di affidabilità **[!UICONTROL di Lift]** in un report [!DNL Target]. Il numero rappresenta la media dell&#39;intervallo dei limiti di incremento e la freccia indica se l&#39;incremento è positivo o negativo. La freccia viene visualizzata in grigio fino a quando l’affidabilità non supera il 95%. Una volta superata la soglia di affidabilità, la freccia è verde o rossa, in base a un incremento positivo o negativo.

<p style="text-align:center;"><img width="35%" src="img/lift.png"></p>

L&#39;incremento tra un&#39;esperienza ** e l&#39;esperienza di controllo *<sub>0</sub>* è il &quot;delta&quot; relativo nei tassi di conversione, definito come:

<p style="text-align:center;"><img width="15%" src="img/lift_definition.png"></p>

I singoli tassi di conversione sono come definiti sopra. Più semplicemente:

```
Lift(Experience N) = (Performance_Experience_N - Performance_Control)/ Performance_Control
```

Se il tasso di conversione dell&#39;esperienza di controllo *<sub>0</sub>* è 0, non vi è alcun incremento.

### [!DNL Confidence Interval of Lift]

Il grafico boxplot nella colonna **[!UICONTROL Incremento medio e intervallo di affidabilità]** rappresenta il valore medio e l&#39;intervallo di affidabilità **[!UICONTROL del 95% dell&#39;incremento]**. Il grafico a caselle è grigio quando l’intervallo di affidabilità di un’esperienza non di controllo si sovrappone all’intervallo di affidabilità dell’esperienza di controllo. Il grafico a caselle è verde o rosso quando l’intervallo di affidabilità di un’esperienza è superiore o inferiore a quello dell’esperienza di controllo.

L&#39;errore standard dell&#39;incremento tra un&#39;esperienza ** e l&#39;esperienza di controllo *<sub>0</sub>* è definito come:

<p style="text-align:center;"><img width="35%" src="img/se_lift.png" alt="media metrica"></p>

L’intervallo di affidabilità del 95% dell’incremento è quindi:

<p style="text-align:center;"><img width="40%" src="img/lift_CI.png"></p>

Questo calcolo utilizza il metodo &quot;Delta&quot;, descritto [più dettagliatamente in questo documento](/help/main/assets/confidence_interval_lift.pdf).

### [!UICONTROL Affidabilità]

L&#39;ultima colonna di un report [!DNL Target] mostra l&#39;affidabilità. Viene segnalato un numero di **[!UICONTROL affidabilità]** accanto all&#39;esperienza attualmente leader o vincente. Questa cifra viene segnalata solo finché l&#39;**[!UICONTROL affidabilità]** dell&#39;esperienza principale non raggiunge almeno il 60%. Se nell’attività sono presenti due esperienze, il numero rappresenta il livello di affidabilità con cui le prestazioni dell’esperienza sono migliori rispetto all’altra esperienza. Se sono presenti più di due esperienze, il numero rappresenta il livello di affidabilità con cui le prestazioni dell’esperienza sono migliori rispetto all’esperienza di &quot;controllo&quot; definita. Se l&#39;esperienza &quot;Controllo&quot; sta vincendo, non viene segnalato alcun valore di **[!UICONTROL Affidabilità]**.

L’affidabilità di un’esperienza è una probabilità (espressa in percentuale) di ottenere un risultato estremo quanto quello osservato, dato che l’ipotesi nulla è vera. In termini di valori p, l&#39;affidabilità visualizzata è *1 - valore p*. Intuitivamente, una maggiore affidabilità significa che è meno probabile che le esperienze di controllo e non di controllo abbiano tassi di conversione uguali.

[!DNL Target] esegue un **test t di Welch** a due code tra l&#39;esperienza di test e l&#39;esperienza di controllo per verificare se le medie delle due esperienze sono le stesse. Le dimensioni del campione e le varianze dei due gruppi in genere non sono note come uguali prima dell’esecuzione dell’esperimento e [!DNL Target] consente inoltre di inviare percentuali di traffico diverse a ogni esperienza. Per questi motivi, non si presume che la varianza di ogni esperienza sia uguale e si sceglie il test t di Welch invece del test t di Student.

Il calcolo prevede quattro passaggi:

1. Calcola la *t*-statistica. Viene definita come la differenza delle medie di due variabili casuali indipendenti, ** e *<sub>0</sub>*, divisa per l&#39;errore standard della differenza:

   <p style="text-align:center;"><img width="100px" src="img/t_value.png"></p>

   In questo caso, *μ<sub>v</sub>* e *μ<sub>v0</sub>* sono le medie rispettivamente di *μ* e *<sub>0</sub>* e l&#39;errore standard della differenza tra *μ<sub>v</sub>* e *μ<sub>v0</sub>* è dato da:

   <p style="text-align:center;"><img width="150px" src="img/standard_error_diff.png"></p>

   In questo caso, le *mancanti<sup>2</sup><sub>v</sub>* e *mancanti<sup>2</sup><sub>v<sub>0</sub></sub>* sono le varianze delle due esperienze **&#x200B; e *0</sub>* rispettivamente e *N<sub>v</sub>* e *N<sub>v<sub>0</sub></sub>* sono le dimensioni campione di &#x200B;** e *Venti<sub>0</sub>* rispettivamente.<sub>

1. Calcola i gradi di libertà. Per il test t di Welch, i gradi di libertà sono calcolati come segue:

   <p style="text-align:center;"><img width="180px" src="img/degree_of_freedom.png"></p>

   I gradi di libertà di ** e *<sub>0</sub>* sono definiti come segue:

   <p style="text-align:center;"><img width="100px" src="img/df_v.png"></p>

   <p style="text-align:center;"><img width="100px" src="img/df_v0.png"></p>

1. Calcola il valore p dall&#39;area nelle code della distribuzione *t*:

   <p style="text-align:center;"><img width="20%" src="img/p_value.png"></p>

1. Calcola l&#39;affidabilità segnalata in [!DNL Target]:

   <p style="text-align:center;"><img width="20%" src="img/confidence.png"></p>

## Statistiche bayesiane {#bayesian-statistics}

Invece di calcolare un valore p da una distribuzione approssimativa, il report di un&#39;attività **[!UICONTROL bayesiana]** esprime i risultati come probabilità, calcolate dalla distribuzione posteriore completa della metrica obiettivo di ogni esperienza. Di conseguenza, puoi monitorare continuamente un report **[!UICONTROL Bayesiano]**, poiché non esiste alcuna penalità statistica per la verifica dei risultati prima che venga raggiunta una dimensione di campione fissa e può convergere più velocemente su campioni più piccoli rispetto al test t di **[!UICONTROL Welch]**.

La metodologia **[!UICONTROL Bayesiana]** consente inoltre agli addetti al marketing di avanzare un&#39;ipotesi basata sulla loro precedente sperimentazione e sui risultati per la variante di controllo.

La metodologia **[!UICONTROL Bayesiana]** è disponibile solo per le attività la cui metrica obiettivo principale è **[!UICONTROL Conversione]**. Le attività con obiettivo primario **[!UICONTROL Ricavi]** o **[!UICONTROL Coinvolgimento]** utilizzano sempre il test t di **[!UICONTROL Welch]**. Per ulteriori informazioni sulla selezione di una metodologia, vedere [Obiettivi e impostazioni](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology).

### Incremento medio e intervallo credibile

<p style="text-align:center;"><img width="35%" src="img/bayesian_1.png"></p>

L&#39;incremento medio e l&#39;intervallo credibile misurano insieme il miglioramento delle prestazioni e la relativa incertezza in un&#39;attività **[!UICONTROL bayesiana]**. L&#39;incremento medio è la variazione percentuale media tra un trattamento e il controllo, mentre l&#39;intervallo credibile definisce l&#39;intervallo entro il quale l&#39;incremento reale rientra a una probabilità specificata.

### [!UICONTROL Possibilità di controllo battute]

<p style="text-align:center;"><img width="35%" src="img/bayesian_2.png"></p>

**[!UICONTROL Possibilità di controllo battute]** è la probabilità che la metrica obiettivo di un&#39;esperienza superi le prestazioni dell&#39;esperienza **[!UICONTROL Controllo]**, ad esempio &quot;92% possibilità B batta A&quot;. Questa è la metrica di decisione principale per un&#39;attività **[!UICONTROL Bayesiana]**: un&#39;esperienza sfidante è candidata a sostituire **[!UICONTROL Controllo]** quando la sua **[!UICONTROL Possibilità di controllo battute]** soddisfa la soglia di decisione dell&#39;attività.

## Eseguire calcoli offline

Il [report CSV scaricato](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) include solo dati non elaborati. Non include metriche calcolate come ricavi per visitatore, incremento o l’affidabilità utilizzata per i test A/B.

Per calcolare queste quantità statistiche, scarica il file Excel del [!DNL Target] [calcolatore di affidabilità completo](/help/main/assets/complete_confidence_calculator.xlsx) e immetti i valori dell&#39;attività.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-statistical-methodology-statistical-calculations.md}}
