---
keywords: risoluzione dei problemi;discrepanze metriche;FAQ;rapporti;nuovo visitatore;nuovi visitatori;visitatore di ritorno;visitatori di ritorno;visita di ritorno;nuova visita
description: Esplora un elenco delle domande e risposte più frequenti sul reporting di Adobe [!DNL Target].
title: Dove posso trovare le risposte alle domande sul reporting di [!DNL Target]?
feature: Reports
role: User
level: Intermediate
exl-id: 1a345a67-5050-4bd3-858d-99731d2c1dd3
TQID: 'https://experienceleague.adobe.com/Gy7-jh5QTTwq8xAkwkQKSkZ0rCnEef92NfnjeAQxnDM'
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
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1382'
ht-degree: 9%
---
# Domande frequenti sulla generazione di rapporti {#reporting-faq}

>[!BEGINSHADEBOX]

**In questa pagina:** Trova le risposte alle domande frequenti sul modo in cui [!DNL Adobe Target] conta i visitatori e le visite e sui dati visualizzati nei report.

>[!ENDSHADEBOX]

Questa pagina risponde alle domande frequenti sulla generazione di rapporti in [!DNL Adobe Target]. La prima sezione spiega come vengono conteggiate le metriche Nuovi visitatori e Visitatori di ritorno e le domande che seguono descrivono dati dei rapporti mancanti, inferiori o irregolari.

## Come vengono conteggiati i nuovi visitatori e i visitatori di ritorno {#methodology}

La prima visita di un nuovo visitatore dura finché il visitatore è attivo sul sito. Se il visitatore è inattivo per 30 minuti o più, la sessione viene reimpostata. Dopo il ripristino, il visitatore diventa un visitatore di ritorno alla visita successiva o quando il visitatore torna attivo dopo 30 minuti di inattività.

Se un visitatore si sposta all’interno del sito ogni 29 minuti per un giorno intero, viene conteggiato come nuovo visitatore per l’intero giorno. La sessione non viene mai reimpostata, perché il visitatore non supera mai la soglia di 30 minuti.

Le sezioni seguenti spiegano più dettagliatamente come vengono conteggiati i nuovi visitatori e i visitatori di ritorno, con esempi che spiegano perché la somma di questi due segmenti non sempre corrisponde al numero totale di visitatori.

### Visitatori nuovi

Un visitatore viene incluso nel segmento Nuovi visitatori se viene soddisfatta una delle seguenti condizioni:

* È la prima volta che il visitatore visita il sito.
* È la prima volta che visita il sito dopo aver cancellato i cookie.
* È la prima volta che il visitatore visita il sito da quando la [durata del profilo del visitatore](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md) è scaduta.

### Visitatori di ritorno

Un visitatore viene incluso nel segmento Visitatori di ritorno se ha già visitato il sito, è uscito da almeno 30 minuti ed è tornato sul sito con gli stessi cookie. Se un visitatore ritorna entro la durata del profilo, è un Visitatore di ritorno.

Ad esempio, supponiamo che la durata del profilo sia impostata su 14 giorni (impostazione predefinita). Un visitatore viene incluso nel segmento Visitatori di ritorno se sono soddisfatte le seguenti condizioni:

* Il visitatore visita il sito per la prima volta e viene registrato come nuovo visitatore.
* Il visitatore lascia il sito, ma ritorna dopo sei giorni.

La durata del profilo è impostata su 14 giorni, pertanto il visitatore viene incluso nel segmento Visitatori di ritorno. Se il visitatore ha eliminato dei cookie entro tale periodo di sei giorni, viene incluso nel segmento Nuovi visitatori.

### Esempi di discrepanze tra i conteggi delle metriche

**Esempio 1**: se questi due segmenti sono applicati a un&#39;attività, la somma dei segmenti Nuovi visitatori e Visitatori di ritorno non corrisponde sempre al numero totale di visitatori. Considera l’esempio seguente, in base alle condizioni descritte in precedenza per Nuovi visitatori e Visitatori di ritorno:

* Un visitatore visita il sito per la prima volta e viene conteggiato come nuovo visitatore.
* Il visitatore ritorna al sito dopo che sono state soddisfatte le condizioni per Visitatori di ritorno e viene conteggiato come Visitatore di ritorno.

Questo visitatore viene conteggiato come un singolo visitatore nel conteggio complessivo dei visitatori dell’attività, anche se il visitatore viene conteggiato sia nel segmento Nuovi visitatori che nel segmento Visitatori di ritorno.

**Esempio 2**: le discrepanze tra i conteggi per Nuovi visitatori e Visitatori di ritorno dipendono anche da come configuri le [metriche di successo](/help/main/c-activities/r-success-metrics/success-metrics.md) dell&#39;attività. Ad esempio:

Diversi nuovi visitatori visitano il tuo sito e si qualificano per un&#39;attività. Questi nuovi visitatori vengono conteggiati nel segmento Nuovi visitatori e tutti registrano anche una visita in tale attività.

Alcuni visitatori raggiungono la metrica di conversione configurata come **[!UICONTROL Incrementa il conteggio e mantieni l&#39;utente nell&#39;attività]**. Se alcuni di questi visitatori raggiungono la metrica di conversione più volte, la metrica di conversione non aumenta. Con questa configurazione, tuttavia, alcuni visitatori potrebbero raggiungere la metrica di conversione e quindi tornare alla home page, che li qualifica nuovamente per l’attività e registra una nuova visita.

## Altre domande

+++ I rapporti Targeting esperienza (XT) contengono metriche per le esperienze di controllo

Nelle attività Targeting esperienze (XT) deve essere sempre presente un’esperienza di controllo. Se utilizzi un&#39;attività XT in modo simile a un&#39;attività **[!UICONTROL A/B Test]**, come spesso avviene, i dati sull&#39;esperienza di controllo sono utili. Puoi ignorare i dati sull’esperienza di controllo se non sono utili nei rapporti.

+++

+++ Il numero di visite in Target è inferiore rispetto ad altre soluzioni Adobe Experience Cloud

I numeri della metrica segnalati da [!DNL Target], ad esempio le visite, sono sempre inferiori ai numeri riportati in altre soluzioni di [!DNL Experience Cloud], per i seguenti motivi:

* [!DNL Target] conta le visite solo per i visitatori che si qualificano per l’attività. Altre soluzioni contano le visite per i visitatori che visualizzano la pagina, indipendentemente dall’attività che li ha portati alla pagina.
* Attività diverse potrebbero competere per la stessa posizione (reciprocamente esclusive). Di conseguenza, i visitatori visualizzano contenuti diversi in una pagina web, che influiscono sui numeri della metrica riportati da [!DNL Target].

+++

+++ Nessun dato disponibile per il rapporto di un’attività

Se il contenuto di un’attività è stato recapitato correttamente ai visitatori ma il relativo rapporto non contiene dati, è possibile che venga visualizzato il seguente messaggio di errore: &quot;Non sono disponibili dati per le impostazioni di rapporto selezionate&quot;.

I dati possono mancare nel rapporto di un’attività per i seguenti motivi:

| Causa | Cosa controllare |
|--- |--- |
| L’ambiente corretto non è selezionato nelle impostazioni del rapporto | Verificare che nelle impostazioni del report sia selezionato l&#39;ambiente corretto ([gruppo host](/help/main/administrating-target/hosts.md)). I dati del rapporto potrebbero non essere disponibili se è selezionato un ambiente di sviluppo. Per ulteriori informazioni sugli ambienti, vedi [Host](/help/main/administrating-target/hosts.md#hosts). |
| Nessun traffico allocato all’esperienza di controllo | Assicurati di utilizzare un’esperienza con il traffico come esperienza di controllo. Per ulteriori informazioni su come aggiornare un&#39;attività di **[!UICONTROL Automated Personalization]** (AP) e modificare l&#39;esperienza di controllo in un&#39;esperienza che riceve il traffico, vedere [Selezionare l&#39;esperienza di controllo](/help/main/c-activities/t-automated-personalization/experience-as-control.md). |

Per correggere una delle cause nelle impostazioni del report:

1. Fai clic su **[!UICONTROL Attività]**, scegli l’attività desiderata dall’elenco, quindi fai clic sulla scheda **[!UICONTROL Rapporti]**.
1. Fai clic sull’icona a forma di ruota dentata per configurare le impostazioni del rapporto.

   ![Finestra di dialogo Impostazioni A/B](/help/main/c-reports/c-report-settings/assets/ab_settings_dialog.png)

1. Aggiorna l’impostazione applicabile:

   * Dall&#39;elenco a discesa **[!UICONTROL Controllo]**, seleziona un&#39;esperienza che riceve traffico.
   * Dall’elenco a discesa **[!UICONTROL Ambiente]**, seleziona **[!UICONTROL Produzione]**.

1. Fai clic su **[!UICONTROL Salva]**.

+++

+++ La suddivisione del traffico tra le esperienze è irregolare in un’attività A/B o MVT

Ad esempio, la suddivisione del traffico è impostata su 50/50 o 25/25/25/25, ma la distribuzione tra le esperienze nel reporting è molto diversa. Ci sono diversi motivi spiegabili per i conteggi irregolari dei visitatori nel reporting di [!DNL Target]:

* Quando viene avviata un&#39;attività [!DNL Target], la distribuzione del traffico può essere irregolare a causa dell&#39;architettura dei nodi perimetrali utilizzata da [!DNL Target] per ottimizzare la distribuzione delle esperienze. La best practice prevede di concedere all’attività un po’ di tempo per raccogliere più dati e la distribuzione si normalizza. Per ulteriori informazioni sull&#39;architettura di [!DNL Adobe Target] e sui nodi perimetrali, vedere [Come funziona Adobe Target](/help/main/c-intro/how-target-works.md).
* [!DNL Target] è un sistema basato su visitatore e la distribuzione del traffico per un test A/B o MVT viene assegnata a livello di visitatore. Se ti trovi in [!DNL Target] o [!DNL Analytics] e utilizzi la metrica **[!UICONTROL Visite]**, la distribuzione del traffico potrebbe quindi apparire irregolare, perché alcuni visitatori potrebbero avere più visite. Visitatori è la metrica di normalizzazione standard quando si valutano le prestazioni di un’attività.
* La best practice per i test A/B e MVT consiste nel mantenere uniformi le suddivisioni del traffico. La modifica della distribuzione del traffico tra le esperienze durante un test (ad esempio, da 10/09 a 50/50) può causare visitatori irregolari tra le esperienze. L’esperienza con traffico ridotto potrebbe non &quot;recuperare&quot; mai.

Se segui queste best practice e la suddivisione del traffico non si normalizza nel tempo, verifica quanto segue:

* Stai utilizzando la libreria at.js più recente? Per ulteriori informazioni sulla versione corrente e sulle relative note sulla versione, consulta [Dettagli sulla versione di at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=it){target=_blank}.
* È un test di reindirizzamento? La tempistica errata dei tag attivati sulla pagina può causare divisioni del traffico irregolari, soprattutto quando [!DNL Analytics] è l&#39;origine dati di un&#39;attività [!DNL Target]. Per informazioni su come risolvere il problema della distribuzione irregolare del traffico in un&#39;attività di reindirizzamento con Analytics for Target (A4T), consulta [Offerte di reindirizzamento - Domande frequenti su A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md).

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-reporting-frequently-asked-questions.md}}
