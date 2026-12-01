---
solution: Target
product: target
title: Introduzione al server Adobe Target MCP
description: Scopri come collegare il server Adobe Target MCP all’assistente AI, compresi i prerequisiti, la configurazione client e la risoluzione dei problemi.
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
source-git-commit: e40476928a33591d0812ff466314bc714cfe131b
workflow-type: tm+mt
source-wordcount: '743'
ht-degree: 0%
---
# Introduzione al server MCP [!DNL Adobe Target] {#target-mcp-get-started}

>[!AVAILABILITY]
>
>Il server MCP [!DNL Adobe Target] è disponibile per tutti i clienti in **Beta pubblico**. Attualmente è supportato in **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** e **ChatGPT**.

In questa pagina vengono illustrati tutti gli elementi necessari per connettere il server MCP [!DNL Adobe Target] all&#39;assistente AI e verificare la configurazione.

>[!IMPORTANT]
>
>Il Model Context Protocol (MCP) è uno standard open source emergente e può presentare rischi per la sicurezza o l&#39;affidabilità. Le integrazioni server MCP di Adobe e la relativa documentazione vengono fornite &quot;così come sono&quot;, senza garanzie di alcun tipo.
>
>La connessione di client o server MCP ai prodotti Adobe è una configurazione scelta dal cliente e i clienti sono responsabili della valutazione della sicurezza e dell’idoneità di qualsiasi integrazione MCP. Adobe non è responsabile dei problemi derivanti da configurazione errata, utilizzo errato di MCP, vulnerabilità in implementazioni di terze parti o azioni non intenzionali eseguite tramite flussi di lavoro abilitati per MCP.
>
>Per ridurre i rischi, Adobe incoraggia a testare le integrazioni in un ambiente sandbox prima di utilizzarle in modo produttivo e a rivedere e convalidare attentamente tutte le azioni e le risposte avviate da MCP prima di confermarle o di fare affidamento su di esse.

## Prerequisiti {#mcp-prerequisites}

Prima di collegare il server MCP [!DNL Adobe Target] al client MCP, verificare quanto segue:

* Hai una licenza [!DNL Adobe Target] attiva (abbonamento Adobe Experience Cloud) con un&#39;organizzazione Adobe Experience Platform.
* Hai un’applicazione compatibile con MCP supportata (attualmente Claude Web, Claude Desktop, Claude Code, Cursor o ChatGPT).
* Hai [!DNL Adobe Target] autorizzazioni configurate in Adobe Admin Console. Il ruolo richiesto dipende dalle operazioni che si desidera eseguire:
  * **Ruolo osservatore** o superiore: accesso a tutti gli strumenti di sola lettura (controllo, report, controllo)
  * Ruolo **Editor** o superiore: accesso a strumenti di lettura e strumenti di scrittura (creazione, aggiornamento)
  * Ruolo **Approvatore**: accesso a tutti gli strumenti, inclusi attivazione e disattivazione

## Connetti il server MCP [!DNL Adobe Target] {#mcp-connect}

>[!NOTE]
>
>Il server MCP [!DNL Adobe Target] utilizza OAuth 2.0 per l&#39;autenticazione. Quando utilizzi uno strumento MCP di Target per la prima volta, vieni reindirizzato ad Adobe Experience Cloud per effettuare l’accesso, selezionare la tua organizzazione e concedere le autorizzazioni richieste. Non sono richieste credenziali statiche.

**Per connettersi da Claude Desktop o Claude Web:**

1. Apri le impostazioni del client MCP e aggiungi un nuovo server MCP.
1. Immettere l&#39;URL del server: `https://targetmcp.adobe.io/mcp`
1. Quando richiesto, completa l’accesso Adobe IMS OAuth con le credenziali Adobe Experience Cloud.
1. Una volta autenticati, tutti gli strumenti sono immediatamente disponibili. Prova &quot;Elenca tutte le attività Target attive&quot; per verificare la connessione.

**Per connettersi da Claude Code:**

Aggiungi quanto segue alla configurazione di Claude Code MCP:

```json
{
  "mcpServers": {
    "adobe-target": {
      "url": "https://targetmcp.adobe.io/mcp"
    }
  }
}
```

Quando richiesto al primo utilizzo, completa il flusso del browser OAuth.

**Per connettersi dal cursore:**

1. Apri **Cursore** e passa a **Impostazioni** → **MCP** → **Aggiungi nuovo server MCP globale**.
1. Aggiungi la seguente configurazione:

```json
{
  "mcpServers": {
    "target": {
      "type": "streamable-http",
      "url": "https://targetmcp.adobe.io/mcp"
    }
  }
}
```

1. Salva la configurazione. Il server MCP [!DNL Target] verrà visualizzato nei server MCP disponibili.

>[!TIP]
>
>Se vengono visualizzate attività o dati dell’organizzazione errata, esci completamente da Adobe Experience Cloud, ricollega il server MCP e seleziona con attenzione l’organizzazione corretta durante la riautenticazione.

## Risoluzione dei problemi relativi al {#mcp-troubleshooting}

+++Il flusso OAuth non riesce o viene reindirizzato in modo errato

1. Esci completamente da Adobe Experience Cloud.
1. Cancella i cookie del browser per i domini adobe.com.
1. Riprovare il flusso di autenticazione.
1. Quando richiesto, assicurati di selezionare l’organizzazione corretta.
+++

+++Vengono visualizzate le attività o i dati dell’organizzazione errata

1. Esci completamente da Adobe Experience Cloud.
1. Disconnettere e riconnettere il server MCP nelle impostazioni client.
1. Selezionare con attenzione l&#39;organizzazione corretta durante la riautenticazione.
+++

+++Uno strumento restituisce un messaggio di errore

1. Verificare di disporre del ruolo richiesto in [!DNL Adobe Target] per l&#39;operazione che si sta tentando di eseguire (vedere [Prerequisiti](#mcp-prerequisites)). Gli strumenti di sola lettura richiedono Observer o versione successiva; gli strumenti di scrittura richiedono Editor o versione successiva; l&#39;attivazione e la disattivazione richiedono Approvatore.
1. Verifica che nell’organizzazione siano presenti le risorse, ovvero attività, offerte e tipi di pubblico, a cui si fa riferimento.
1. Verifica che gli ID attività e gli altri identificatori siano corretti.
+++

+++Impossibile connettersi al server MCP

1. Verifica la connessione Internet.
1. Verifica che l’URL del server MCP sia immesso correttamente nella configurazione client.
1. Provare a rimuovere e aggiungere nuovamente il server nelle impostazioni client MCP.
+++

## Sicurezza e autorizzazioni {#mcp-security}

Il server MCP [!DNL Adobe Target] può accedere solo ai dati per i quali l&#39;account utente Adobe dispone dell&#39;autorizzazione per visualizzare o modificare. Tutte le operazioni rispettano le assegnazioni di ruolo [!DNL Target] e le autorizzazioni dell&#39;area di lavoro.

Il server richiede i seguenti ambiti OAuth:

* `AdobeID` — Identità Adobe di base
* `openid` — Autenticazione di connessione OpenID
* `additional_info.projectedProductContext` — Individuazione tenant
* `read_organizations` — Operazioni a livello di organizzazione
* `additional_info.roles` — Controllo degli accessi basato sul ruolo

I token OAuth vengono convalidati su Adobe IMS a ogni richiesta, non vengono memorizzati in modo persistente dal server MCP e tutte le comunicazioni utilizzano HTTPS.

## Risorse correlate {#mcp-get-started-related}

* [Panoramica](target-mcp.md)
* [Casi d’uso e procedure dettagliate](target-mcp-use-cases.md)
* [Riferimento strumenti server MCP](target-mcp-tools-reference.md)
* [Documentazione di Model Context Protocol](https://modelcontextprotocol.io/introduction){target="_blank"}
* [Riferimento API amministratore [!DNL Adobe Target]](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-get-started.md}}
