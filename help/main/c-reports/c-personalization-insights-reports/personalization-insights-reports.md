---
keywords: Targeting;rapporto AP;rapporti di personalizzazione automatizzata:targeting automatico;auto targeting;rapporto di targeting automatico;report di targeting automatico;personalizzazione;approfondimenti;segmenti automatizzati;FAQ;domande frequenti;attributi importanti
description: 'Scopri come utilizzare i rapporti specializzati per le attività di Automated Personalization (AP) e Targeting automatico (AT): Segmenti automatizzati e Attributi importanti.'
title: Come si utilizzano i rapporti Approfondimenti Personalization?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=it#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 89295d95-f179-4277-ae63-453350e1bba8
TQID: 'https://experienceleague.adobe.com/qDaIhyfV-m3oHJArqg8TKMAe-k5QwjEUjGzhZrPSTEI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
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
source-wordcount: '2045'
ht-degree: 19%
---

# Introduzione ai report [!UICONTROL Personalization Insights] {#get-started-personalization-insights}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri cosa mostrano i rapporti di **[!UICONTROL Personalization Insights]**, quando sono disponibili, come accedervi e come interpretare gli attributi visualizzati.

>[!ENDSHADEBOX]

Per gli utenti di **[!UICONTROL attività di Automated Personalization]** (AP) e **[!UICONTROL Targeting automatico]** (AT) sono disponibili due rapporti specializzati: il rapporto [**[!UICONTROL Segmenti automatizzati &#x200B;]**](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) e il rapporto [**[!UICONTROL Attributi importanti]**](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). Insieme, forniscono ulteriori informazioni su come i modelli di personalizzazione [!DNL Target] dietro le attività di AP e AT personalizzano il traffico del visitatore. L&#39;[algoritmo Foresta casuale](/help/main/c-activities/t-automated-personalization/algo-random-forest.md) è la base di questi modelli.

Sono disponibili due rapporti di **[!UICONTROL Personalization Insights]**:

| Rapporto | Dettagli |
|--- |--- |
| **[!UICONTROL Segmenti automatizzati]** | I vari visitatori rispondono in modo diverso alle offerte ed esperienze nell&#39;attività di AP o AT. Questo report mostra come i diversi segmenti automatizzati definiti dai modelli di personalizzazione [!DNL Target] hanno risposto alle offerte e alle esperienze dell&#39;attività. |
| **[!UICONTROL Attributi importanti]** | Nelle varie attività, i vari attributi possono essere più o meno importanti per il modo in cui il modello decide di personalizzare. Questo rapporto mostra gli attributi principali che hanno influenzato il modello e la loro importanza relativa. |

I rapporti spiegano come i modelli di personalizzazione [!DNL Target] hanno deciso di inviare quale visitatore a quale contenuto. Per questo motivo, riflettono solo un sottosegmento di tutto il traffico gestito dall’attività di AP o AT: il traffico che ha utilizzato il modello di personalizzazione. I rapporti non considerano il traffico di controllo o il traffico gestito dal modello vincitore complessivo.

## Considerazioni

Quando si utilizzano i report **[!UICONTROL Personalization Insights]**, considera quanto segue:

* Le attività di AP e AT sono disponibili come parte della [[!DNL Target Premium] soluzione](/help/main/c-intro/intro.md#premium). Non sono disponibili in [!DNL Target Standard] senza una licenza di [!DNL Target Premium].

* I report **[!UICONTROL Personalization Insights]** sono disponibili solo per le attività di Personalizzazione automatizzata e Targeting automatico configurate come segue:

  * [!DNL Target] generazione rapporti > **[!UICONTROL Conversione]**

    Ad esempio:

    ![Generazione rapporti di Target > Conversione](/help/main/c-reports/assets/conversion.png)

  * [!DNL Analytics] generazione rapporti > [!DNL Conversion]

    Ad esempio:

    ![Reporting analitico > Conversione](/help/main/c-reports/assets/analytics-reporting-conversion.png)

  * [!DNL Analytics] creazione di rapporti > **[!UICONTROL Usa una metrica di Analytics]** > **[!UICONTROL Massimizza tasso di conversione visita]**

    Ad esempio:

    ![Usa una metrica di Analytics > Massimizza tasso di conversione visita](/help/main/c-reports/assets/maximize-visit-conversion-rate.png)

* Anche le attività in cui l&#39;obiettivo di ottimizzazione è stato modificato in conversione da ricavi dopo che l&#39;attività era già attiva non sono supportate.

* I rapporti di **[!UICONTROL Personalization Insights]** sono disponibili solo se l&#39;**[!UICONTROL Obiettivo principale]** è selezionato dall&#39;elenco a discesa **[!UICONTROL Metrica rapporto]**.

* I rapporti di **[!UICONTROL Personalization Insights]** sono supportati solo nell&#39;[ambiente predefinito](/help/main/administrating-target/hosts.md).

* I report **[!UICONTROL Personalization Insights]** vengono generati solo per le attività che si trovano nello stato **[!UICONTROL Live]** e che sono state attivate e ricevono traffico per almeno 15 giorni.

## Accedere ai rapporti {#access-the-reports}

Entrambi i rapporti sono disponibili dalla scheda **[!UICONTROL Rapporti]** dell&#39;attività, 15 giorni dopo l&#39;attivazione dell&#39;attività.

1. Fai clic su **[!UICONTROL Attività]**, quindi sull&#39;attività [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) o [Targeting automatico](/help/main/c-activities/auto-target/auto-target-to-optimize.md) desiderata tra quelle elencate.

   Per filtrare un lungo elenco di attività, vedere [Visualizzare un report](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).

1. Fai clic su **[!UICONTROL Report]**.

   ![Generazione rapporti di Target > Conversione](/help/main/c-reports/assets/personalize_report.png)

1. Viene visualizzato il report [Riepilogo Automated Personalization](/help/main/c-reports/personalization-reports/reports-ap.md) o [Riepilogo Targeting automatico](/help/main/c-reports/personalization-reports/auto-target-summary-report.md), che fornisce informazioni sulle prestazioni delle attività, rappresentate dall&#39;icona della prima schermata. Le due icone aggiuntive rappresentano i due rapporti **[!UICONTROL Personalization Insights]**: **[!UICONTROL Segmenti automatizzati]** ( ![Rapporto Segmenti automatizzati](/help/main/assets/icons/AutomatedSegment.svg) ) e **[!UICONTROL Attributi importanti]** ( ![Icona Attributi importanti](/help/main/assets/icons/ViewList.svg) ). **[!UICONTROL Targeting automatico]** ha un&#39;ulteriore icona di grafico per la visualizzazione grafica del report **[!UICONTROL Riepilogo]**.

   >[!IMPORTANT]
   >
   >I rapporti di **[!UICONTROL Personalization Insights]** non sono disponibili per almeno 15 giorni dopo l&#39;attivazione dell&#39;attività. Durante questo periodo iniziale, non è possibile accedere ai rapporti o fare clic sulle relative icone. Trascorsi 15 giorni, i rapporti sono disponibili, supponendo che la tua attività abbia un traffico personalizzato sufficiente.

   ![Generazione rapporti di Target > Conversione](/help/main/c-reports/assets/personalize_report_2.png)

1. A 15 giorni dall&#39;attivazione dell&#39;attività, fai clic sull&#39;icona del rapporto che desideri visualizzare.

1. Seleziona l&#39;intervallo di date desiderato.

   A differenza del rapporto **[!UICONTROL Riepilogo]** (rapporto sulle prestazioni), **[!UICONTROL Personalization Insights]** è disponibile solo per intervalli di date fissi, a cui è possibile accedere dall&#39;elenco a discesa **[!UICONTROL Intervallo date predefinito]**. Questi intervalli di date fissi consentono a **[!UICONTROL Registri di personalizzazione]** di utilizzare una gamma di dati abbastanza ampia da ridurre la probabilità di trarre informazioni da un modello di breve durata all&#39;interno dell&#39;attività.

   Puoi scegliere due impostazioni per l&#39;intervallo di date: **Data di fine** e **Durata**. La data **Inizio** è disattivata perché cambia automaticamente in base alle selezioni effettuate per la data di fine e la durata.

1. Esamina i dati del rapporto.

1. (Facoltativo) Fai clic sull&#39;icona **[!UICONTROL Scarica]** ( ![Icona Scarica](/help/main/assets/icons/Download.svg) ) per [scaricare il rapporto in formato CSV](/help/main/c-reports/c-report-settings/report-settings.md#report-toolbar) per l&#39;analisi in Excel e altri strumenti.

   Il rapporto nell’interfaccia utente contiene informazioni selezionate, mentre il file CSV scaricabile contiene ulteriori dettagli. I dettagli di ogni rapporto sono descritti sulla propria pagina.

## Interpreta attributi in [!UICONTROL Informazioni su Personalization] {#section_B5C45E723EC941BDA2A7A642EEB30E4D}

Esistono due tipi di attributi rappresentati nei report **[!UICONTROL Personalization Insights]** utilizzati nei modelli AP o AT:

* **Attributi raccolti automaticamente da Target:** [!DNL Target] utilizza un set di dati base per creare gli algoritmi di personalizzazione nelle attività di AP e AT che si riflettono in **[!UICONTROL Personalization Insights]**. Consulta [Raccolta dati per gli algoritmi Personalization](/help/main/c-activities/t-automated-personalization/ap-data.md) di Target per i tipi di dati, gli attributi di esempio e la relativa convenzione di denominazione **[!UICONTROL Personalization Insights]**. Anche se questi attributi vengono considerati, i modelli di una singola attività potrebbero non utilizzarli tutti nel modello finale.
* **Attributi passati a Target:** Consulta [Caricamento dei dati per gli algoritmi di Personalization di Target](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md).

[!DNL Target] offre diversi modi per trasmettere dati aggiuntivi per arricchire il set di dati base utilizzato per creare gli algoritmi di personalizzazione nelle attività di AP e AT:

| Tipo di dati | Descrizione | Convenzione sulla denominazione del tipo di dati |
|--- |--- |--- |
| Attributi profilo, inclusi gli script del profilo, API di aggiornamento profilo e attributi del profilo in-page | Tutte le informazioni che si è deciso di includere nel profilo utente [!DNL Target].<br>Queste informazioni possono provenire da script di profilo, informazioni caricate utilizzando l’API di aggiornamento del profilo o parametri di profilo nella mbox con il prefisso “profile”. | `Custom - Profile - [parameter name]` |
| Parametri di pagina (detti anche &quot;parametri mbox&quot;) | Coppie di nome/valore trasmesse direttamente attraverso il codice di pagina che non sono memorizzate nel profilo del visitatore per un utilizzo futuro. | `Custom - Mbox Parameter - [parameter name]` |
| Attributi del cliente | Gli attributi dei clienti consentono di caricare i dati del profilo visitatori tramite FTP nell&#39;Experience Cloud. Una volta caricati, puoi utilizzare i dati in [!DNL Adobe Analytics] e [!DNL Adobe Target]. | `Custom - Customer Attributes - [parameter name]` |
| Pubblico condiviso ([!DNL Adobe Audience Manager] o [!DNL Adobe Analytics]) | Tipi di pubblico creati tramite [!DNL Adobe Audience Manager] o [!DNL Adobe Analytics] e condivisi con [!DNL Target]. | `Custom - Experience Cloud Segment - [segment name]` |
| Tipi di pubblico condivisi ([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | Tipi di pubblico creati tramite [!DNL Adobe Experience Platform]/[!DNL Real-time CDP] e condivisi con [!DNL Target] tramite Destinazioni. | `Custom - Adobe Experience Platform Segment - [segment name]` |
| Attributi condivisi ([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | Attributi creati tramite [!DNL Adobe Experience Platform]/[!DNL Real-time CDP] e condivisi con [!DNL Target] tramite Destinazioni. Questa funzione è attualmente in Beta. | `Custom - Adobe Experience Platform Attribute - [attribute name]` |
| Tipi di pubblico/Segmenti di reporting in-attività | I tipi di pubblico definiti nell&#39;attività di Personalizzazione automatizzata e Targeting automatico durante l&#39;impostazione in &quot;Obiettivi e metriche&quot;. | `Custom - Reporting Segment - [segment name]` |

## Domande frequenti

Le seguenti domande si applicano a entrambi i report **[!UICONTROL Personalization Insights]**.

+++ Perché i rapporti Approfondimenti Personalization non sono ancora disponibili per la mia attività?

Ci sono diversi motivi per cui i rapporti di **[!UICONTROL Personalization Insights]** potrebbero non essere ancora disponibili per la tua attività:

* Sono trascorsi meno di 15 giorni dall’attivazione dell’attività.
* L&#39;attività non ha avuto traffico a sufficienza durante l’arco temporale specificato. Trascorsi 15 giorni, i rapporti saranno disponibili se l&#39;attività contiene [traffico personalizzato sufficiente](/help/main/c-activities/auto-target/auto-target-to-optimize.md#section_BA4D83BE40F14A96BE7CBC7C7CF2A8FB) per generare i modelli di personalizzazione.
* L&#39;attività ha un obiettivo di ottimizzazione dei profitti. Attualmente, **[!UICONTROL Registri di personalizzazione]** è disponibile solo per le attività con obiettivo di ottimizzazione della conversione. In una versione futura, Adobe aggiungerà il supporto per le attività con obiettivo di ottimizzazione dei ricavi.

+++

+++ Che cos’è un attributo?

Un attributo è un&#39;informazione su un visitatore o sulla sua visita specifica che gli algoritmi di personalizzazione utilizzano per imparare a personalizzare il traffico. Ad esempio, un attributo potrebbe essere il tipo di browser, la posizione o l’ora del giorno della visita.

Per ulteriori informazioni sugli attributi utilizzati da [!DNL Target] nei modelli di personalizzazione, consulta [Raccolta di dati per gli algoritmi di personalizzazione di Target](/help/main/c-activities/t-automated-personalization/ap-data.md). Per ulteriori informazioni su come caricare nuovi attributi in [!DNL Target] da utilizzare nei modelli di personalizzazione, vedere [Metodi per immettere i dati in Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=it){target=_blank}.

+++

+++ Le informazioni contenute nei rapporti sono le stesse del file CSV scaricabile?

No, il rapporto dell&#39;interfaccia utente contiene specifiche informazioni. Il file CSV scaricabile contiene ulteriori dettagli. Il download del rapporto di **[!UICONTROL Segmenti automatizzati]** include altri segmenti automatizzati oltre ai segmenti principali inclusi nell&#39;interfaccia utente, insieme alle prestazioni di tali segmenti rispetto alle offerte o esperienze. Il download del rapporto di **[!UICONTROL Attributi importanti]** include i primi 100 attributi del visitatore e la loro importanza relativa, mentre l&#39;interfaccia utente include solo i primi 10 attributi del visitatore.

+++

+++ Posso visualizzare Personalization Insights per un intervallo di date personalizzato?

No. Il reporting di **[!UICONTROL Personalization Insights]** (entrambi **[!UICONTROL Segmenti automatizzati]** e **[!UICONTROL Attributi importanti]**) è disponibile solo per intervalli di date fissi. Questi intervalli di date fissi consentono a **[!UICONTROL Registri di personalizzazione]** di utilizzare una gamma di dati abbastanza ampia da ridurre la probabilità di trarre informazioni da un modello di breve durata all&#39;interno dell&#39;attività. Puoi selezionare queste durate per qualsiasi data di fine, in cui l’attività contiene dati sufficienti per soddisfare la durata.

+++

+++ Come viene creato Personalization Insights?

**[!UICONTROL Registri di personalizzazione viene creato tramite una tecnica di Adobe in attesa di licenza denominata MAGIX (Model Agnostic Globally Interpretable Explanations).]** Per ulteriori informazioni su MAGIX, consulta il documento pubblicato del team di ricerca Adobe sul [arXiv.org sito Web](https://arxiv.org/abs/1706.07160).

+++

+++ Perché le offerte o le esperienze con un tasso di conversione inferiore ricevono più traffico per un determinato segmento automatizzato?

Ci sono diversi motivi per cui potresti vedere più visite a un’offerta o esperienza a basso tasso di conversione all’interno di un segmento automatizzato:

* Un piccolo numero di visualizzazioni per alcune o tutte le offerte o esperienze per un determinato segmento automatizzato.
* Attività dal volume ridotto con alcune offerte o esperienze prive di modelli.
* Attività dal volume ridotto in cui i modelli sono stati creati prima per alcune offerte o esperienze rispetto ad altre. Ad esempio, supponiamo che un modello aggiuntivo sia stato creato il giorno 22 e che si stiano esaminando i dati dal giorno 10 al giorno 24.
* Regole di targeting per un’offerta specifica che limitano i visitatori che possono vedere quali offerte o esperienze.
* Assenza di intervalli di affidabilità nella generazione dei rapporti Approfondimenti. Tuttavia, se i tassi di conversione sono abbastanza vicini, il modello potrebbe distribuire il traffico in modo che sia più alto nella quantità di punti, ma non sono numeri statisticamente diversi.

Ogni individuo viene servito in base al suo profilo totale. Tuttavia, i report **[!UICONTROL Personalization Insights]** generalizzano questo comportamento per renderlo più interpretabile da un utente. Di conseguenza, i segmenti non si escludono a vicenda, il che può comportare la visualizzazione di questo tipo di comportamento da parte di singoli segmenti, in quanto la stessa persona può apparire in più segmenti.

+++

+++ Come posso utilizzare le informazioni in Personalization Insights?

* Scopri nuovi tipi di pubblico di destinazione: se vedi un particolare segmento automatizzato con prestazioni ottimali, puoi creare un pubblico per riutilizzare tale segmento in altri rapporti.
* Prova le tue ipotesi sul tipo di visitatori che rispondono a quale delle tue esperienze.
* Derivare insight in cosa il contenuto ha funzionato per che tipo di visitatori: quali offerte sono state responsabili dell’incremento in quali visitatori.
* Individua il contenuto con le prestazioni più basse.
* Scopri gli attributi cruciali per l&#39;apprendimento del modello.
* Scopri gli attributi utilizzati nei modelli di personalizzazione e la loro importanza.
* Identifica le opportunità per punti dati aggiuntivi che puoi passare a [!DNL Target] per informare ulteriormente la tua personalizzazione.

+++

+++ Per quanto tempo persistono i dati per i modelli di Automated Personalization (AP) e Targeting automatico?

I modelli **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Targeting automatico]** sono stati addestrati negli ultimi 45 giorni di comportamento dell&#39;utente (profili utente, eventi di impression ed eventi di conversione) per l&#39;attività.

I modelli AP e AT mantengono il comportamento degli utenti, i record di formazione e i dati di decisione del modello per 90 giorni per produrre **[!UICONTROL report Approfondimenti]**. Dopo 90 giorni, i documenti relativi alla formazione e i modelli decisi vengono eliminati. I modelli AP e AT conservano inoltre, per due anni, dati aggregati sull’esperienza e sull’impression a livello di offerta e sulla conversione a scopo di reporting. Questi dati sono solo dati a livello aggregato e non contengono dati di profilo a livello individuale.

+++

## Video di formazione: Utilizzo dei rapporti Approfondimenti Personalization ![Icona esercitazione](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/329906?captions=ita)

Per ulteriori informazioni, vedere [Utilizzo dei rapporti Approfondimenti Personalization in Adobe Target](https://helpx.adobe.com/target/kt/using/personalization-insights-report-feature-video-use.html).

## Blog di Adobe

* Parte 1: [Estrarre il mistero dalla magia del Personalization basato sull&#39;intelligenza artificiale](https://theblog.adobe.com/taking-mystery-magic-ai-driven-personalization-part-1/)
* Parte 2: [Uno sguardo dietro la cortina dell&#39;intelligenza artificiale per Personalization in Adobe Target](https://theblog.adobe.com/a-peek-behind-the-curtain-of-ai-for-personalization-in-adobe-target/)
* Parte 3: [MAGIX — la soluzione al problema Black Box di Personalization basato sull&#39;intelligenza artificiale](https://theblog.adobe.com/magix-the-solution-to-the-black-box-issue-of-ai-driven-personalization/)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-personalization-insights-reports.md}}
