---
solution: Target
product: target
title: Casi d’uso e procedure dettagliate per il server MCP di Adobe Target
description: Esplora i casi d’uso comuni e le procedure dettagliate per la richiesta di informazioni dettagliate per il server MCP di Adobe Target.
feature: Integrations
topic: Experimentation, Personalization, Artificial Intelligence
role: User, Developer
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '925'
ht-degree: 1%
---
# Casi d&#39;uso e procedure dettagliate per il server MCP [!DNL Adobe Target] {#target-mcp-use-cases}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri le attività eseguite dal server MCP [!DNL Adobe Target] dai prompt in linguaggio naturale, con i prompt di esempio e gli strumenti utilizzati dall&#39;assistente AI.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Il server MCP [!DNL Adobe Target] è disponibile per tutti i clienti in **Beta pubblico**. Attualmente è supportato in **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** e **ChatGPT**.

Il server MCP [!DNL Adobe Target] gestisce le attività espresse come prompt in linguaggio naturale, dalle ricerche rapide all&#39;analisi e al reporting in più passaggi.

>[!IMPORTANT]
>
>Il Model Context Protocol (MCP) è uno standard open source emergente e può presentare rischi per la sicurezza o l&#39;affidabilità. Le integrazioni server MCP di Adobe e la relativa documentazione vengono fornite &quot;così come sono&quot;, senza garanzie di alcun tipo.
>
>La connessione di client o server MCP ai prodotti Adobe è una configurazione scelta dal cliente e i clienti sono responsabili della valutazione della sicurezza e dell’idoneità di qualsiasi integrazione MCP. Adobe non è responsabile dei problemi derivanti da configurazione errata, utilizzo errato di MCP, vulnerabilità in implementazioni di terze parti o azioni non intenzionali eseguite tramite flussi di lavoro abilitati per MCP.
>
>Per ridurre i rischi, Adobe incoraggia a testare le integrazioni in un ambiente sandbox prima di utilizzarle in modo produttivo e a rivedere e convalidare attentamente tutte le azioni e le risposte avviate da MCP prima di confermarle o di fare affidamento su di esse.

## Casi d’uso {#mcp-use-cases}

I seguenti prompt di esempio descrivono le attività principali del server MCP [!DNL Adobe Target]:

| Obiettivo | Esempio di prompt |
|---|---|
| **Verifica stato esperimento** | &quot;Quali test A/B sono attualmente attivi nella home page? Mostrami lo stato, l’allocazione del traffico e per quanto tempo ciascuno è in esecuzione.&quot; |
| **Valutazione delle prestazioni** | &quot;Mostrami tutti i test attivi che hanno raggiunto una rilevanza statistica — quali esperienze sono vincenti?&quot; |
| **Analisi ricavi** | &quot;Ottieni il rapporto sugli ordini e sui ricavi per l’attività AT4821 e riepiloga quale esperienza genera il maggior numero di ricavi per visitatore.&quot; |
| **Generazione rapporti A4T** | &quot;Estrai il rapporto A4T per il test di ottimizzazione del pagamento e riepiloga i dati di conversione lato Analytics.&quot; |
| **Informazioni sull&#39;attività** | &quot;Ottieni informazioni sul test &#39;Banner per la vendita estiva&#39;: come sono le prestazioni e ci sono anomalie?&quot; |
| **Gestione dell&#39;audience** | &quot;Elenca tutti i tipi di pubblico destinati agli utenti di dispositivi mobili e mostra a quali attività sono associati.&quot; |
| **Controllo qualità e anteprima** | &quot;Genera URL di anteprima Controllo di qualità per le 12345 di attività in modo da poter esaminare tutte le varianti prima dell’attivazione.&quot; |
| **Audit dell&#39;implementazione** | &quot;Quale versione di at.js è configurata e quali token di risposta sono attualmente attivi?&quot; |
| **Modifica controllo** | &quot;Mostra tutte le modifiche apportate alle 98765 attività negli ultimi 30 giorni e chi le ha apportate&quot;. |
| **Creare un test A/B** | &quot;Crea un test A/B denominato &quot;Test immagine principale homepage&quot; con due esperienze: &quot;Controllo&quot; e &quot;Variante&quot; con targeting per la mbox principale homepage.&quot; |
| **Crea un&#39;offerta** | &quot;Crea un&#39;offerta HTML denominata &#39;Banner sulla vendita estiva&#39; con un banner promozionale &#39;20% di sconto su tutti gli articoli estivi&#39;.&quot; |
| **Crea un pubblico** | &quot;Crea un pubblico denominato &quot;Visitatori mobili dalla California&quot; destinato agli utenti di dispositivi mobili in CA.&quot; |
| **Creare un&#39;attività XT** | &quot;Crea un’attività Targeting esperienze denominata &quot;Geo Personalization&quot; che mostra diversi banner principali ai visitatori provenienti da aree geografiche diverse.&quot; |
| **Pianifica un&#39;attività** | &quot;Aggiornare la pianificazione dell&#39;attività 12345 iniziare il 1° giugno e terminare il 30 giugno.&quot; |
| **Attiva o sospendi** | &quot;Attiva 12345 attività&quot; o &quot;Sospendi il test principale della pagina iniziale&quot;. |
| **Aggiorna la suddivisione del traffico** | &quot;Modificare la suddivisione del traffico per il 12345 attività impostandola su Controllo 70% e Variante A 30%.&quot; |
| **Aggiungi una variante** | &quot;Aggiungi una nuova variante denominata &quot;Tema festività&quot; all’attività A/B 12345’utilizzo del 67890 di offerta.&quot; |

<!-- | **Recommendations review** | "List all Recommendations criteria configured in this account and summarize the algorithm types in use." | -->

## Procedure dettagliate sui casi d’uso {#mcp-use-case-walkthroughs}

Ogni procedura dettagliata fornisce un prompt per un’attività comune e lo strumento utilizzato dall’assistente AI per completarla.

+++Creare un test A/B

**Richiesta:**
&quot;Crea un test A/B denominato &quot;Homepage Hero Image Test&quot; con due esperienze: &quot;Control&quot; che mostra l’eroe corrente e &quot;Variant&quot; che mostra una nuova immagine protagonista a tema estivo. Eseguire il targeting della mbox della pagina home.&quot;

L&#39;assistente AI utilizza lo strumento `create_ab_activity` per creare l&#39;attività con la configurazione descritta. Lo strumento restituisce l’ID della nuova attività e una conferma delle esperienze create.

+++

+++Controllare le prestazioni di un’attività

**Richiesta:**
&quot;Mostra le metriche delle prestazioni per l&#39;attività &#39;Ottimizzazione del flusso di cassa&#39; negli ultimi 30 giorni.&quot;

L&#39;assistente AI utilizza `get_ab_performance_report` o `get_xt_performance_report`, a seconda del tipo di attività, per recuperare i tassi di conversione, i conteggi dei visitatori e altre metriche per l&#39;intervallo di tempo specificato.

+++

+++Gestire le offerte

**Richiesta:**
&quot;Crea un&#39;offerta HTML denominata &#39;Banner sulla vendita estiva&#39; con un banner promozionale che riporta &#39;Sconto del 20% su tutti gli articoli estivi&#39;.&quot;

L&#39;assistente AI utilizza lo strumento `create_target_offer` per creare l&#39;offerta con il contenuto HTML specificato e restituisce una conferma con l&#39;ID della nuova offerta.

+++

+++Creare un pubblico

**Richiesta:**
&quot;Crea un pubblico denominato &quot;Mobile Visitors from California&quot; (Visitatori mobili dalla California) che esegue il targeting degli utenti su dispositivi mobili situati in California.&quot;

L&#39;assistente AI utilizza lo strumento `create_target_audience` con regole di targeting derivate dalla descrizione.

+++

+++Genera collegamenti di anteprima Controllo di qualità

**Richiesta:**
&quot;Genera URL di anteprima per 12345 attività in modo da poter testare ogni esperienza.&quot;

L&#39;assistente AI utilizza lo strumento `preview_activity` per generare URL cliccabili che ignorano il targeting del pubblico, in modo che ogni esperienza possa essere visualizzata direttamente nel browser.

+++

+++Creare un’attività Targeting esperienze

**Richiesta:**
&quot;Crea un’attività Targeting esperienze denominata &quot;Geo Personalization&quot; che mostra diversi banner principali ai visitatori provenienti da aree geografiche diverse.&quot;

L&#39;assistente AI utilizza `create_xt_activity` per generare l&#39;attività, con una mappatura dell&#39;esperienza basata sul pubblico che segue le aree descritte.

+++

+++Pianificare un’attività

**Richiesta:**
&quot;Aggiornare la pianificazione delle 12345 di attività che inizieranno il 1° maggio e termineranno il 31 maggio.&quot;

L&#39;assistente AI utilizza lo strumento `update_activity_schedule` per applicare le nuove date di inizio e fine all&#39;attività.

+++

## Risorse correlate {#mcp-use-cases-related}

* [Panoramica](target-mcp.md)
* [Introduzione](target-mcp-get-started.md)
* [Riferimento strumenti server MCP](target-mcp-tools-reference.md)
* [Documentazione di Model Context Protocol](https://modelcontextprotocol.io/introduction){target="_blank"}
* [Riferimento API amministratore [!DNL Adobe Target]](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-use-cases.md}}
