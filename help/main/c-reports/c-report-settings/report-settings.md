---
keywords: Target;report;impostazioni dei report;preimpostazione;predefinito;preimpostazione target;predefinito target;metrica;pubblico;intervallo di date;impostazioni;download;visualizzazione tabella;visualizzazione grafico;incremento medio;incremento;contributo posizione;media corrente;metodologia di conteggio
description: Scopri come configurare le impostazioni dei rapporti in Adobe Target, compresi metriche, tipi di pubblico, intervalli di date e altro ancora.
title: Come si configurano le impostazioni dei rapporti?
feature: Reports
role: User
level: Beginner, Intermediate
exl-id: 337579d1-c678-43b6-9e80-b5abe159c2d3
TQID: 'https://experienceleague.adobe.com/Nz7EFST7BeVE2FqfFkbWnp-hRJug7HPlOodak73H-Uo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1932'
ht-degree: 14%
---
# Introduzione alle impostazioni dei rapporti {#report-settings}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come salvare i predefiniti per rapporti, scegliere la metrica, il pubblico e l&#39;intervallo di date di un rapporto e utilizzare le impostazioni, la vista a tabella e le opzioni di visualizzazione a grafico.

>[!ENDSHADEBOX]

Le impostazioni del report determinano gli elementi visualizzati in un report in [!DNL Adobe Target], ad esempio la metrica, il pubblico, l&#39;intervallo di date, la metodologia di conteggio e la visualizzazione. Le impostazioni dei rapporti possono essere salvate come predefiniti da utilizzare in un secondo momento.

Per visualizzare un rapporto:

1. Fai clic su **[!UICONTROL Attività]**, quindi sull’attività desiderata tra quelle elencate.

1. Fai clic sulla scheda **[!UICONTROL Rapporti]**.

   ![Interfaccia utente per i rapporti](/help/main/c-reports/c-report-settings/assets/report-ui-refresh.png)

## Preimpostazione Target {#section_51F67341465045BEB4F1A2FB638A8EB1}

Dopo aver configurato il rapporto di una singola attività come desiderato (metriche, intervalli di date, tipi di pubblico, impostazioni avanzate e così via), puoi salvarne fino a dieci diversi predefiniti. Tutti gli utenti di [!DNL Target] possono visualizzare, modificare ed eliminare i predefiniti, indipendentemente da chi li ha creati.

Puoi anche salvare la configurazione come predefinito di default (preferito). Questa è la vista che compare ogni volta che visualizzi il rapporto di quell’attività.

### Creare e gestire i predefiniti

1. Configura il rapporto dell’attività come desideri.

   Le impostazioni disponibili sono descritte nelle sezioni seguenti.

1. Accanto a **[!UICONTROL Predefinito target]**, fai clic sull&#39;icona **[!UICONTROL Altre opzioni]** ( ![Icona altre opzioni](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Salva come nuovo]**.

   Viene visualizzata la finestra di dialogo **[!UICONTROL Crea predefinito]**.

   ![Finestra di dialogo Nuovo predefinito](/help/main/c-reports/c-report-settings/assets/report_preset_dialog-new.png)

1. Aggiungi un **[!UICONTROL Nome predefinito]** e controlla le informazioni nella sezione **[!UICONTROL Filtri]** per verificare che il report sia configurato come desiderato.

1. (Condizionale) Per impostare questo predefinito come visualizzazione predefinita per i rapporti, imposta il predefinito **[!UICONTROL Imposta come predefinito predefinito predefinito]** su Attivato.

1. Fai clic su **[!UICONTROL Crea]**.

1. Per lavorare con un predefinito esistente, effettuate una delle seguenti operazioni:

   * **Select un predefinito:** Select il predefinito desiderato dall&#39;elenco a discesa **[!UICONTROL Predefinito target]**.
   * **Modificare un predefinito:** Select il predefinito, quindi modificare la configurazione del rapporto come desiderato. Dopo aver modificato la configurazione e aver fatto clic su **[!UICONTROL Salva]**, viene visualizzato un asterisco ( &#42; ) dopo il nome del predefinito per indicare che è stato modificato. Per creare un nuovo predefinito dalle modifiche, fai clic sull&#39;icona **[!UICONTROL Altre opzioni]** ( ![Altre opzioni](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Aggiorna]**.

     ![Finestra di dialogo Nuovo predefinito](/help/main/c-reports/c-report-settings/assets/report_preset.png)

   * **Elimina un predefinito:** Select il predefinito, fai clic sull&#39;icona **[!UICONTROL Altre opzioni]** ( ![Altre opzioni](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Elimina]**, quindi fai di nuovo clic su **[!UICONTROL Elimina]** per confermare. Non è possibile recuperare i predefiniti eliminati.

### Gestione degli errori nei predefiniti

Gli avvisi e i messaggi all&#39;interno dei rapporti indicano quando un predefinito non è più valido. L’avviso o il messaggio indica di scegliere un pubblico, una metrica, un gruppo di host o un&#39;esperienza differenti per creare un predefinito valido.

Un predefinito può diventare non valido nelle seguenti situazioni:

* Un pubblico di reporting è stato rimosso dall’attività ma è riportato nella definizione del predefinito.
* Una o più metriche sono state eliminate ma sono presenti riferimenti nella definizione del predefinito. Ad esempio, potresti eliminare una o più metriche dall&#39;attività e aggiungerne di nuove.
* Uno o più gruppi di host (ambienti) non esistono, ma sono riportati nella definizione del predefinito.
* Una o più esperienze sono state eliminate dopo la creazione del predefinito, ma sono presenti riferimenti in tale definizione.
* Le entità di riferimento esistono ancora ma sono state aggiornate in modo da modificare il significato della definizione del predefinito. Si supponga, ad esempio, di creare un predefinito denominato &quot;Ricavi su Chrome&quot; e successivamente di aggiornare l&#39;attività per misurare la metrica **[!UICONTROL Conversione]** anziché **[!UICONTROL Ricavi]**. Questo aggiornamento invalida semanticamente la definizione del predefinito.

## Barra degli strumenti dei rapporti {#report-toolbar}

La barra degli strumenti del rapporto consente di scegliere cosa visualizzare il rapporto e come salvarlo, aggiornarlo o scaricarlo.

![Barra degli strumenti dei report](/help/main/c-reports/c-report-settings/assets/report-toolbar.png)

| # | Campo | Dettagli |
|--- |--- |--- |
| 1 | **[!UICONTROL Predefiniti]** | Select un predefinito salvato dall’elenco a discesa. Consulta [Creare e gestire i predefiniti](#create-and-manage-presets). |
| 2 | **[!UICONTROL Altre opzioni]** ( ![Icona altre opzioni](/help/main/assets/icons/MoreSmallListVert.svg) ) | Accedi alle opzioni **[!UICONTROL Salva come nuovo]** e **[!UICONTROL Elimina]**. |
| 3 | **[!UICONTROL Metrica report]** | Select: [metrica di successo](/help/main/c-activities/r-success-metrics/success-metrics.md#overview) diversa o più metriche da visualizzare nel grafico. Per impostazione predefinita, la metrica principale è quella determinata nella configurazione delle metriche di successo al momento della creazione dell’attività. Se modifichi la configurazione e salvi nuovamente l’attività, viene aggiornata la metrica principale per i rapporti. Per ulteriori informazioni sulla selezione di più metriche, vedere [Visualizzare più metriche in un report](/help/main/c-reports/c-report-settings/view-multiple-metrics.md#view-multiple-metrics). |
| 4 | **[!UICONTROL Pubblico]** | Modifica il pubblico visualizzato nel rapporto. Per ulteriori informazioni, consulta [Tipi di pubblico](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522). |
| 5 | **[!UICONTROL Intervallo date predefinito]** | Scegli un intervallo di date predefinito. Vedi [Intervallo date](#date-range). |
| 6 | **[!UICONTROL Data inizio]** | Visualizza la data di inizio dell&#39;intervallo di date corrente del rapporto. |
| 7 | **[!UICONTROL Data di fine]** | Visualizza la data di fine dell&#39;intervallo di date corrente del rapporto. Fai clic sull&#39;icona **[!UICONTROL Calendario]** ( ![Icona Calendario](/help/main/assets/icons/Calendar.svg) ) per selezionare le nuove date **[!UICONTROL Inizio]** e **[!UICONTROL Fine]**. |
| 8 | **[!UICONTROL Impostazioni report]** ( ![Icona Impostazioni report](/help/main/assets/icons/Setting.svg) ) | Configura la metodologia di conteggio, il controllo, l’ambiente e altro ancora. Vedi [Impostazioni report](#section_D99CE462107D45CABE0960F820E1E972). |
| 9 | **[!UICONTROL Scarica]** ( ![Icona Scarica](/help/main/assets/icons/Download.svg) ) | Scaricare i dati del report in formato [!DNL .csv] per l&#39;importazione rapida in Excel, Access o altri programmi di analisi dei dati. Per ulteriori informazioni, consulta [Download di dati in un file CSV](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md). |
| 10 | **[!UICONTROL Aggiorna]** ( ![Icona Aggiorna](/help/main/assets/icons/Refresh.svg) ) | Aggiorna la tabella e la visualizzazione grafica del rapporto senza aggiornare l’intera pagina, la relativa configurazione o il relativo intervallo di date. |

### Intervallo di date {#section_A410A768403C4E01891F95CB357E63ED}

Puoi selezionare l&#39;intervallo **[!UICONTROL Ultimi 7 giorni]**, **[!UICONTROL Ultimi 15 giorni]** o **[!UICONTROL Ultimi 30 giorni]** oppure l&#39;intervallo **[!UICONTROL Inizio attività]** e **[!UICONTROL Inizio attività - Fine attività]**. Questi intervalli sono continui: se la data di inizio dell’attività è inferiore al numero di giorni scelti, il calendario visualizza l’intervallo dalla data di inizio. L’intervallo viene quindi riportato in avanti una volta che la data di inizio è più vecchia del numero di giorni scelti con l’aumento della durata dell’attività.

Per i rapporti sono previste le seguenti limitazioni di data:

| Rapporto | Limitazione |
|--- |--- |
| Tutti i rapporti | La data di inizio deve essere compresa negli ultimi due anni. |
| Rapporti sui gruppi di offerte | Limitato a 99 giorni da oggi. |
| Rapporti orari | Limitato a 15 giorni. |

### Impostazioni dei rapporti {#section_D99CE462107D45CABE0960F820E1E972}

Le opzioni disponibili variano a seconda del tipo di attività selezionato. Per configurare le impostazioni del rapporto:

1. Fai clic sull&#39;icona **[!UICONTROL Impostazioni report]** ( ![Icona Impostazioni report](/help/main/assets/icons/Setting.svg) ) (**8** nell&#39;illustrazione).

1. Apporta le modifiche desiderate, come descritto nelle opzioni seguenti:

   +++ Metodologia di conteggio

   Select applica la metodologia desiderata: **[!UICONTROL Visitatori]**, **[!UICONTROL Visite]** o **[!UICONTROL Impression attività]**.

   Quando visualizzi un rapporto in modalità grafico, puoi anche scegliere la metodologia di conteggio per il grafico del rapporto. A tale scopo, fare clic sull&#39;elenco a discesa **[!UICONTROL Obiettivo principale]**, quindi selezionare la metodologia di conteggio. La metodologia è la stessa di quella selezionata nella finestra di dialogo **[!UICONTROL Impostazioni report]**. La metodologia di conteggio per i grafici non è supportata per le attività **[!UICONTROL Automated Personalization]** (AP).

   Considera le seguenti avvertenze:

   * Per le attività [**[!UICONTROL Targeting automatico &#x200B;]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md), non è possibile selezionare&#x200B;**[!UICONTROL &#x200B; Visitatori &#x200B;]**&#x200B;come metodologia di conteggio.**[!UICONTROL &#x200B; Targeting automatico &#x200B;]**&#x200B;è l&#39;unico tipo di attività che non è possibile tracciare dai visitatori.
   * Per le attività che utilizzano [Analytics come origine per la generazione di rapporti (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md), non è possibile tracciare cumulativamente visitatori, visite o impression.

   +++

   +++ Controllo

   Seleziona l’esperienza di controllo da utilizzare per calcolare e confrontare l’incremento.

   +++

   +++ Ambiente

   Seleziona l’ambiente (gruppo host) da utilizzare per il rapporto. Per ulteriori informazioni, consulta [Host](/help/main/administrating-target/hosts.md#hosts).

   Se l&#39;organizzazione utilizza [Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/landing/home.html?lang=it){target=_blank} (AEP) per inviare i dati delle metriche a [!DNL Target], l&#39;ambiente nello stream di dati di AEP deve corrispondere all&#39;ambiente nelle impostazioni del report [!DNL Target].

   +++

   +++ Escludere i valori estremi

   L&#39;opzione **[!UICONTROL Escludi valori estremi]** è applicabile solo alle attività con tipi di metrica **[!UICONTROL Ricavi]** e **[!UICONTROL Coinvolgimento]**. Per ulteriori informazioni, consulta [Esclusione di ordini estremi](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values).

   +++

   +++ Ripristina dati rapporto

   Fare clic su **[!UICONTROL Reimposta dati report]** per rimuovere i dati di reporting precedenti. I visitatori attuali rimangono nell&#39;attività. Questa opzione è disponibile solo per gli utenti con autorizzazioni **[!UICONTROL Approvatore]**.

   >[!IMPORTANT]
   >
   >Questa è un’azione permanente e non può essere annullata.

   +++

   +++ Dimensione

   Select la dimensione: Ricavo per visitatore (RPV), Tasso ordine, Valore medio ordine (AOV) o Vendite totali.

   +++

1. Fai clic su **[!UICONTROL Salva]** una volta eseguito.

## Opzioni di visualizzazione

A seconda del tipo di attività, puoi visualizzare il rapporto in vari formati. Select l’icona desiderata:

| Visualizza | Dettagli |
|--- |--- |
| **[!UICONTROL Vista tabella]** ( ![Icona Vista tabella](/help/main/assets/icons/Table.svg) ) | Visualizza il report sotto forma di tabella. |
| **[!UICONTROL Vista grafico]** ( ![Icona Vista grafico](/help/main/assets/icons/GraphTrend.svg) ) | Visualizza il rapporto sotto forma di grafico. |
| **[!UICONTROL Segmenti automatizzati]** ( ![icona Segmenti automatizzati](/help/main/assets/icons/AutomatedSegment.svg) ) | Visualizza il report [Segmenti automatizzati](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md). Disponibile solo per le attività **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Targeting automatico]** (AT). |
| **[!UICONTROL Attributi importanti]** ( ![Icona Attributi importanti](/help/main/assets/icons/ViewList.svg) ) | Visualizza il [report Attributi importanti](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). Disponibile solo per le attività **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Targeting automatico]** (AT). |

## Opzioni della vista tabella

### Incremento medio, limiti di incremento e intervallo di affidabilità {#section_0D87615B1D3344B3858BA494EEBC16FB}

I rapporti includono diversi punti di dati e visualizzazioni che mostrano i limiti di incremento e il livello di affidabilità associati all’attività. Questi elementi consentono di determinare in modo più accurato un vincitore. Per ulteriori informazioni, vedere [Calcoli statistici nei test A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

Considera i seguenti aspetti:

* Questa funzionalità è disponibile solo quando si visualizzano i report in **[!UICONTROL Vista tabella]**.
* Questa funzionalità non è disponibile per le attività che utilizzano [Analytics come origine per la generazione di rapporti (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md).

### Contributo posizione {#section_5832F126AC114AE1ABFFF4D9B904393B}

Fai clic sull&#39;icona [**[!UICONTROL Contributo posizione]**](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) ( ![Icona Contributo posizione](/help/main/assets/icons/LocationContribution.svg) ) per far sì che il rapporto mostri il contributo in base alla posizione per le attività Test multivariato (MVT).

## Opzioni vista grafico

Le opzioni seguenti sono disponibili solo quando si visualizza il report in **[!UICONTROL Visualizzazione grafico]**.

### Esperienze {#section_3A450DE1FA7E43F0AAB73165EC3D1C34}

Select o deseleziona le esperienze sul lato sinistro del grafico per visualizzarle o nasconderle.

### Media corrente {#section_59066693158C4433B87D07402C2BC6CD}

La media corrente riflette le conversioni cumulative (dall’inizio dell’intervallo di reporting alla data rappresentata sul grafico) divise per i visitatori cumulativi.

Select la visualizzazione del grafico desiderata dall’elenco a discesa. Il nome di questo elenco a discesa varia a seconda della vista selezionata ed è uno dei seguenti:

* **[!UICONTROL Media corrente]**
* **[!UICONTROL Incremento medio corrente]**
* **[!UICONTROL Giornaliero]**
* **[!UICONTROL Incremento giornaliero]**

Per impostazione predefinita, il grafico è tracciato in modalità **[!UICONTROL Giornaliero]**. Per modificare la modalità, fai clic sull&#39;elenco a discesa **[!UICONTROL Giornaliero]**, quindi seleziona un&#39;opzione cumulativa. Il nome dell’elenco a discesa varia a seconda della modalità selezionata.

Sono disponibili quattro modalità per le attività **[!UICONTROL Targeting automatico]**: **[!UICONTROL Controllo giornaliero]**, **[!UICONTROL Target giornaliero]**, **[!UICONTROL Controllo cumulativo]** e **[!UICONTROL Target cumulativo]**.

### Ordine di plottaggio

L’ordine predefinito in cui viene tracciato il grafico dipende dal tipo di attività:

| Tipo di attività | Ordine |
|--- |--- |
| **[!UICONTROL Test A/B]** (inclusi **[!UICONTROL Allocazione automatica]** e **[!UICONTROL Automated Personalization]**) | Ordine di creazione delle esperienze, in ordine decrescente. |
| **[!UICONTROL Targeting dell’esperienza]** (XT) | Ordine delle esperienze nell’attività. |
| **[!UICONTROL Test multivariato]** (MVT) | Alfabetico per nome esperienza. |
| **[!UICONTROL Funzione Consigli]** | Ordine di creazione delle esperienze, in ordine decrescente. |

### Grafici con più di 16 esperienze

Se le esperienze di un’attività sono meno di 16, ogni esperienza è rappresentata da un colore diverso nel grafico.

Se un’attività ha più di 16 esperienze, nel grafico vengono visualizzate le linee colorate delle prime 16 esperienze (alcune linee si sovrappongono, quindi sembra che siano meno di 16). In un dato momento è possibile visualizzare le linee corrispondenti a 16 esperienze. Un punto colorato accanto al nome di ogni esperienza nel riquadro **[!UICONTROL Esperienze]** a sinistra indica che la linea del tracciato dell&#39;esperienza viene visualizzata nel colore corrispondente.

Le altre esperienze sono disattivate nel riquadro **[!UICONTROL Esperienze]** e nel grafico non viene visualizzata alcuna linea corrispondente. Se scorri verso il basso nel riquadro **[!UICONTROL Esperienze]**, i nomi delle esperienze dalla 17 alla 26 sono disattivati, come illustrato nella figura seguente:

Se passi il cursore del mouse su un’esperienza in grigio, nel grafico viene visualizzata temporaneamente una nuova linea grigia corrispondente a tale esperienza.

Per visualizzare a colori la linea del tracciato di un’esperienza in grigio, deseleziona un’esperienza a colori facendo clic sul nome, quindi seleziona l’esperienza in grigio desiderata facendo clic sul nome. Ad esempio, supponiamo che si desideri visualizzare la linea del tracciato per l&#39;Esperienza R e non la si desideri visualizzare per l&#39;Esperienza P. Fai clic sul nome dell&#39;Esperienza P per deselezionarla, quindi fai clic sul nome dell&#39;Esperienza R per selezionarla, come illustrato di seguito:

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-report-settings.md}}
