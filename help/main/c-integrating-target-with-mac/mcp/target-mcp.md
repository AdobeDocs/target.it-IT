---
solution: Target
product: target
title: Panoramica del server Adobe Target MCP
description: Scopri cos’è il server MCP di Adobe Target, cosa può fare e come connette Target a un assistente AI.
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
source-wordcount: '1057'
ht-degree: 0%
---
# Server MCP [!DNL Adobe Target] {#target-mcp}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri cosa è il server MCP [!DNL Adobe Target], cosa può fare e come connette [!DNL Target] a un assistente AI.

>[!ENDSHADEBOX]

L&#39;integrazione MCP [!DNL Adobe Target] consente a un assistente di IA di accedere direttamente ai test A/B e alle attività di personalizzazione, per esaminarli, analizzarli e gestirli. I dati di sperimentazione e personalizzazione di [!DNL Target] diventano disponibili tramite flussi di lavoro in linguaggio semplice: controllo del portfolio di esperimenti, revisione dei rapporti sulle prestazioni, esplorazione di tipi di pubblico e offerte, creazione di attività ed esecuzione di aggiornamenti, senza navigare nell&#39;interfaccia utente o scrivere chiamate API.

>[!AVAILABILITY]
>
>Il server MCP [!DNL Adobe Target] è attualmente supportato in **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** e **ChatGPT**. Il supporto per ulteriori applicazioni compatibili con MCP verrà aggiunto nelle prossime versioni.

## Che cos&#39;è Model Context Protocol? {#mcp-overview}

I team di marketing e ottimizzazione si affidano sempre più alle applicazioni basate su chat e agli strumenti per sviluppatori, come Anthropic Claude, OpenAI ChatGPT, Cursor e Microsoft Copilot Studio, per il loro lavoro quotidiano. Queste applicazioni supportano **Model Context Protocol (MCP)**, uno standard aperto che consente alle applicazioni di esporre gli strumenti back-end a modelli LLM (Large Language Model) in modo uniforme.

[!DNL Adobe Target] fornisce un server MCP che rende disponibili le operazioni di sperimentazione e personalizzazione all&#39;interno di qualsiasi applicazione compatibile con MCP. [!DNL Adobe Target] funge da livello di decisione ed esecuzione e l&#39;assistente AI gestisce il ragionamento e la spiegazione. I team raggiungono quindi le informazioni sull&#39;ottimizzazione senza passare da diverse schermate di prodotto o scrivere query sull&#39;API REST [!DNL Adobe Target].

>[!IMPORTANT]
>
>Il Model Context Protocol (MCP) è uno standard open source emergente e può presentare rischi per la sicurezza o l&#39;affidabilità. Le integrazioni server MCP di Adobe e la relativa documentazione vengono fornite &quot;così come sono&quot;, senza garanzie di alcun tipo.
>
>La connessione di client o server MCP ai prodotti Adobe è una configurazione scelta dal cliente e i clienti sono responsabili della valutazione della sicurezza e dell’idoneità di qualsiasi integrazione MCP. Adobe non è responsabile dei problemi derivanti da configurazione errata, utilizzo errato di MCP, vulnerabilità in implementazioni di terze parti o azioni non intenzionali eseguite tramite flussi di lavoro abilitati per MCP.
>
>Per ridurre i rischi, Adobe incoraggia a testare le integrazioni in un ambiente sandbox prima di utilizzarle in modo produttivo e a rivedere e convalidare attentamente tutte le azioni e le risposte avviate da MCP prima di confermarle o di fare affidamento su di esse.

## Funzionalità principali {#mcp-capabilities}

Il server MCP [!DNL Adobe Target] fornisce accesso in lettura e scrittura ad attività, tipi di pubblico, offerte e configurazione dell&#39;implementazione. L’integrazione supporta le seguenti attività:

* **Esperimenti di ispezione e controllo**: ottieni lo stato, le prestazioni, la cronologia delle modifiche e i collegamenti di anteprima Controllo di qualità di qualsiasi attività senza esplorare l&#39;interfaccia utente.
* **Analizza risultati**: recupera rapporti su prestazioni, ricavi e A4T per attività A/B, XT, AP e Targeting automatico.
* **Esplora le attività**: elenca, esamina e analizza le attività A/B e XT.
* **Crea e aggiorna attività**: crea attività A/B e Targeting esperienza, aggiorna le configurazioni, gestisci le suddivisioni del traffico, aggiungi o rimuovi varianti e controlla lo stato dell&#39;attività (attiva, sospendi, disattiva).
* **Esplora e gestisci tipi di pubblico e offerte**: elenca, esamina, crea e aggiorna tipi di pubblico, offerte HTML e offerte JSON.
* **Gestisci consigli**: elenca, esamina, crea e aggiorna criteri, raccolte, progettazioni, promozioni ed esclusioni ed effettua ricerche nel catalogo prodotti. È necessario un diritto [!DNL Target Premium].
* **Controlla l&#39;implementazione**: controlla le impostazioni at.js, i token di risposta e la cronologia delle revisioni di ogni entità.

Il server MCP [!DNL Adobe Target] espone 62 strumenti in 11 categorie, dalla creazione di attività e reporting alla gestione dell&#39;audience, alle anteprime di controllo qualità e alla configurazione di Recommendations. Per il riferimento completo ai parametri, vedere [Riferimento agli strumenti server MCP](target-mcp-tools-reference.md).

Per esempi di attività con il server MCP [!DNL Adobe Target], incluse le procedure dettagliate dettagliate dettagliate, vedere [Casi d&#39;uso e procedure dettagliate](target-mcp-use-cases.md).

Per la connessione del server MCP [!DNL Adobe Target] a un assistente AI, inclusi i prerequisiti, la configurazione specifica del client e la risoluzione dei problemi, vedere [Introduzione](target-mcp-get-started.md).

## Domande frequenti {#mcp-faq}

+++Quali client MCP sono supportati?

Il server MCP [!DNL Adobe Target] è attualmente disponibile per **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** e **ChatGPT**. Il supporto per ulteriori applicazioni compatibili con MCP potrà essere aggiunto nelle prossime versioni.
+++

+++Quali oggetti [!DNL Adobe Target] sono disponibili tramite MCP?

Il server MCP consente di accedere ad attività (A/B, XT, AP), tipi di pubblico, offerte, proprietà, mbox, token di risposta, configurazione at.js, rapporti A4T, cronologia delle revisioni di entità e configurazione di Recommendations (criteri, raccolte, progettazioni, promozioni, esclusioni e ricerca nel catalogo). I suoi 62 strumenti coprono le operazioni di lettura e scrittura. Gli strumenti Consigli richiedono un diritto di [!DNL Target Premium] e non sono disponibili su altri account.
+++

+++Il server MCP può creare o modificare le attività?

Sì. Il server MCP supporta le operazioni di scrittura, inclusa la creazione di attività A/B e Targeting esperienza, l’aggiornamento delle configurazioni delle attività, la gestione delle suddivisioni del traffico, l’aggiunta o la rimozione di varianti e l’attivazione, la sospensione e la disattivazione di attività. Le operazioni di scrittura richiedono il ruolo Editor o superiore e l&#39;attivazione e la disattivazione richiedono il ruolo Approvatore.
+++

+++Per utilizzare il server MCP è necessario l&#39;accesso per sviluppatori?

No. Il server MCP è progettato per utenti tecnici e di marketing. Gli addetti al marketing interagiscono con esso attraverso prompt in linguaggio naturale in qualsiasi client MCP supportato e gli sviluppatori possono utilizzarlo in strumenti come Claude Code o Cursor.
+++

+++I dati [!DNL Adobe Target] vengono inviati al provider client MCP?

Quando viene inviato un prompt, il client MCP può inviare il contesto rilevante, inclusi i dati [!DNL Adobe Target] restituiti dal server MCP, al proprio modello per l&#39;elaborazione. Rivedi le politiche sulla privacy e la gestione dei dati del provider client MCP prima di connetterti ai dati di produzione. La gestione dei dati di Adobe è disciplinata dalle [Informativa sulla privacy di Adobe](https://www.adobe.com/it/privacy.html) e dalle [Condizioni sulla protezione dei dati](https://www.adobe.com/go/dpt-ww).
+++

+++Le operazioni di scrittura possono causare modifiche non desiderate alle attività live?

Gli strumenti di scrittura includono annotazioni di sicurezza e gate di conferma, pertanto non viene eseguita alcuna azione di modifica dello stato senza una conferma esplicita da parte dell’utente. Adobe consiglia di testare le integrazioni in un ambiente sandbox prima di utilizzare gli strumenti di scrittura in produzione e di rivedere attentamente tutte le azioni avviate da MCP prima di confermarle.
+++

+++Quali autorizzazioni sono necessarie in [!DNL Adobe Target]?

Il ruolo **Osservatore** o superiore consente l&#39;accesso a tutti gli strumenti di sola lettura. Per gli strumenti di scrittura (creazione, aggiornamento) è necessario il ruolo **Editor** o versione successiva. Il ruolo **Approvatore** è obbligatorio per gli strumenti di modifica dello stato (attivazione, disattivazione). In caso di dubbi sul livello di accesso corrente, contattare l&#39;amministratore [!DNL Adobe Target].
+++

+++Il server MCP può funzionare su più organizzazioni o proprietà di Target?

Il server MCP limita le operazioni all’organizzazione associata alle credenziali Adobe IMS autenticate. Con l&#39;accesso a diverse proprietà all&#39;interno di tale organizzazione, lo strumento `list_target_properties` le elenca e le seguenti richieste possono essere filtrate per proprietà.
+++

## Risorse correlate {#mcp-related}

* [Introduzione](target-mcp-get-started.md)
* [Casi d’uso e procedure dettagliate](target-mcp-use-cases.md)
* [Riferimento strumenti server MCP](target-mcp-tools-reference.md)
* [Documentazione di Model Context Protocol](https://modelcontextprotocol.io/introduction){target="_blank"}
* [Riferimento API amministratore [!DNL Adobe Target]](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}
* [Documentazione del cursore](https://docs.cursor.com/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp.md}}
