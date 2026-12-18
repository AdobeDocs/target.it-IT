---
keywords: Adobe Target;Collaboratore;IA;abilità;sperimentazione;Consigli
title: Competenze dei collaboratori per Adobe Target
description: Scopri le competenze di Collaboratore disponibili per Adobe Target, tra cui l’individuazione delle attività, la creazione di test, l’analisi, la composizione del pubblico e la risoluzione dei problemi relativi ai Consigli.
feature: Overview
role: User
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
source-git-commit: becb999cbae913fa02a5dc3b72e7fc3a8306f049
workflow-type: tm+mt
source-wordcount: '848'
ht-degree: 2%
---

# Competenze dei collaboratori per Adobe Target {#coworker-skills}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri le abilità di coorker disponibili per Adobe Target, incluse le abilità per esplorare attività e pubblico, creare e configurare test, analizzare le prestazioni, comporre tipi di pubblico e gestire consigli.

>[!ENDSHADEBOX]

Le competenze dei collaboratori consentono ai professionisti di Adobe Target di utilizzare il linguaggio naturale per esplorare i programmi di test e personalizzazione, creare e configurare attività, analizzare i risultati e risolvere problemi di consegna. In Chat con i collaboratori, descrivi l’attività, quindi controlla i consigli, la configurazione o l’analisi restituiti prima di agire.

Gli strumenti MCP di [!DNL Adobe Target] e il collaboratore sono documentati separatamente e forniscono diverse funzionalità:

* [MCP](/help/main/c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md) di destinazione documenta i singoli strumenti esposti dal server MCP diretto, inclusi i tipi di attività, i parametri, le autorizzazioni e l&#39;ambito di lettura o scrittura supportati.
* [Collaboratore](https://experienceleague.adobe.com/it/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/use-cases/overview#target-activities-and-audiences) fornisce un livello di orchestrazione del linguaggio naturale separato che può combinare le funzionalità e applicare flussi di lavoro aggiuntivi.

La tabella seguente presenta un confronto ad alto livello delle funzionalità correlate.

| Funzionalità | MCP di destinazione | Coworker |
|---|---|---|
| Elencare esperimenti in esecuzione, pubblico, offerte o elementi modificati di recente | Sì | Sì |
| Creare un’attività di Automated Personalization | No | No |
| Creare un pubblico Target | Sì | Sì |
| Creare un’attività VEC di Target, un’attività Targeting esperienza o un test A/B | Sì | Sì |
| Creare un’attività Consigli di Target | Sì | Sì |
| Creare un’offerta HTML o JSON in Target | Sì | Sì |
| Trova un elemento di pagina descritto in linguaggio semplice e visualizza in anteprima una modifica prima di salvarla | No | Sì |
| Utilizzare un frammento di contenuto di AEM in un’attività Target | No | Sì |
| Consigliare cosa funziona e cosa testare dopo | Nessun consiglio o consiglio generico | Sì |

## Plug-in di Target {#target-plugin}

Le seguenti abilità sono disponibili nel plug-in **Target**.

| Competenza | Funzionamento | Esempi di prompt |
|---|---|---|
| **Sfoglia entità di destinazione** | Rilevamento, ispezione e conteggio in sola lettura delle entità Target, incluse attività, tipi di pubblico, offerte e configurazione correlata. | &quot;Elencare le attività attive.&quot;<br>&quot;Quante attività sono attualmente in esecuzione?&quot;<br>&quot;Visualizzare i tipi di pubblico e le offerte utilizzati da questa attività.&quot; |
| **Verdetto attività Target** | Determina se un&#39;attività è pronta per essere spedita, deve attendere ulteriori dati, deve arrestarsi o richiede una correzione, utilizzando calcoli di significatività e controlli di configurazione. | &quot;È necessario spedire questo test?&quot;<br>&quot;L&#39;attività è pronta per essere interrotta?&quot;<br>&quot;La configurazione dell&#39;attività corrente presenta problemi?&quot; |
| **Gestione entità di destinazione** | Crea e configura attività e offerte, genera URL di controllo qualità e crea o ottimizza il contenuto delle offerte. | &quot;Creare un test A/B per la home page.&quot;<br>&quot;Creare un&#39;offerta per l&#39;esperienza del visitatore di ritorno.&quot;<br>&quot;Generare un URL di controllo qualità per questa attività.&quot; |
| **Compositore esperienza visivo di Target** | Crea e modifica le attività del Compositore esperienza visivo e i relativi tipi di pubblico per la consegna delle pagine, con anteprime prima e dopo. | &quot;Crea un test A/B del Compositore esperienza visivo per la home page.&quot;<br>&quot;Modifica il titolo principale dell&#39;attività del Compositore esperienza visivo.&quot;<br>&quot;Crea un pubblico per la consegna delle pagine per questa attività del Compositore esperienza visivo.&quot; |
| **Pagina di destinazione** | Legge una pagina Web, trova gli elementi descritti e pianifica le modifiche con un&#39;anteprima prima e dopo l&#39;approvazione prima del salvataggio. | &quot;Che cosa c&#39;è in `<URL>`?&quot;<br>&quot;Trova la home page principale CTA.&quot;<br>&quot;Cambia il testo del CTA principale in Shop Summer.&quot; |
| **Configura attività di destinazione** | Le guide completano la creazione di attività A/B, Targeting esperienza o Compositore esperienza visivo, inclusi i prerequisiti, la pianificazione, il QA e l’attivazione. | &quot;Aiutami a creare il mio primo test.&quot;<br>&quot;Di cosa ho bisogno prima di creare un&#39;attività Targeting esperienza?&quot;<br>&quot;Descrivimi la pianificazione, il controllo qualità e l&#39;attivazione di questa attività.&quot; |
| **Informazioni di Target** | Audit Programmi di Target per rischi, collisioni, configurazioni errate, problemi di igiene e risultati positivi rapidi. | &quot;Controlla le attività Target.&quot;<br>&quot;Trovare conflitti o rischi di configurazione tra le attività.&quot;<br>&quot;Quali risultati positivi in breve tempo possono migliorare l&#39;igiene del programma Target?&quot; |
| **Strategia di destinazione** | Analizza i dati storici di Target per i pattern vincenti e consiglia test futuri. | &quot;Quale test devo eseguire successivamente in base ai risultati passati?&quot;<br>&quot;Quali modelli vengono visualizzati nei test con le prestazioni più elevate?&quot;<br>&quot;Consigliare un test di follow-up in base ai risultati di questa attività.&quot; |
| **Calcola dimensione test di destinazione** | Pianifica la dimensione del campione A/B/n, la durata e l&#39;incremento rilevabile per le metriche di conversione e ricavi, con la correzione Bonferroni per più confronti. | &quot;Di quale dimensione campione ho bisogno?&quot;<br>&quot;Per quanto tempo devo eseguire questo test A/B per rilevare un incremento del 5%?&quot;<br>&quot;Quale incremento rilevabile posso misurare con questo traffico?&quot; |
| **Report Portfolio di destinazione** | Fornisce aggregazioni delle prestazioni di sola lettura a livello di programma, analisi delle tendenze delle attività e dello slancio. | &quot;Quali sono i test migliori e peggiori?&quot;<br>&quot;Visualizza le tendenze delle prestazioni nelle attività.&quot;<br>&quot;Quali attività hanno guadagnato o perso slancio di recente?&quot; |
| **Componi pubblico di destinazione** | Crea o modifica i tipi di pubblico nativi di Target da descrizioni in linguaggio naturale o da regole esplicite. | &quot;Crea un pubblico per i visitatori di ritorno da dispositivi mobili.&quot;<br>&quot;Modifica questo pubblico per includere i visitatori della ricerca organica.&quot;<br>&quot;Crea un pubblico Target per i visitatori che hanno visualizzato la pagina dei prezzi.&quot; |
| **Gestisci consigli di Target** | Gestisce e lavora con le attività e le configurazioni di Target Recommendations. | &quot;Creare un&#39;attività Consigli.&quot;<br>&quot;Visualizza le attività e le configurazioni dei Consigli personali.&quot;<br>&quot;Aggiorna le impostazioni per questa attività Consigli.&quot; |
| **Diagnostica consigli di destinazione** | Diagnostica i problemi relativi a distribuzione, configurazione, catalogo e feed dei consigli. | &quot;Perché i miei consigli non vengono visualizzati?&quot;<br>&quot;Eseguire la diagnostica della configurazione del feed e del catalogo per questa attività Consigli.&quot;<br>&quot;I problemi di consegna o configurazione influiscono sui miei consigli?&quot; |

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-coworker-skills.md}}
