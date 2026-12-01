---
keywords: Note sulla versione;note sulla versione prerelease;miglioramenti futuri;correzioni future;funzioni future;prossima versione
description: Visualizza un elenco di funzioni, miglioramenti e correzioni inclusi nelle versioni precedenti di Adobe Target.
title: Quali funzioni sono incluse nelle versioni precedenti?
feature: Release Notes
exl-id: e4d261a1-d3aa-46ea-b1ce-efa76a90dc71
TQID: 'https://experienceleague.adobe.com/cjheajZKokzwCNspfQckh6PHh5ecetdj7vZrrq9IqXw'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: e9001ce2-5245-4a8e-8601-dd958009072f
    internal-label: Web experience
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 32d9f9b0ebb37f558bce5ea327eba5c7388cfd20
workflow-type: tm+mt
source-wordcount: '6542'
ht-degree: 4%
---
# Note sulla versione per le versioni precedenti

Note sulle versioni precedenti di [!DNL Adobe Target], incluse le note di rilascio per [!DNL Target Standard/Premium], la piattaforma [!DNL Target] e le librerie JavaScript (at.js) di [!DNL Target].

Le note sulla versione sono elencate in ordine decrescente per mese e anno di rilascio.

[!BADGE Nuovo]{type=Positive} contrassegna una nuova funzionalità o un miglioramento. I numeri del problema, ad esempio TGT-12345, sono per uso interno di [!DNL Adobe].

>[!NOTE]
>
>Consulta [Note sulla versione di Target (corrente)](/help/main/r-release-notes/release-notes.md) per informazioni sulle versioni di Target del mese corrente (piattaforma e Target Standard/Premium).

## Note sulla versione - 2026

## [!DNL Target Standard/Premium] 26.9.8 (30 settembre 2026)

### Funzioni

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Calcolatore dimensioni campione</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Il Calcolatore dimensione campione consente di pianificare gli esperimenti prima del lancio stimando il traffico necessario, la durata del test, il numero di esperienze o l’effetto minimo rilevabile in modo affidabile. Disponibile dal menu Attività, utilizza i tuoi input per aiutarti a determinare le risorse e il runtime necessari per il test.</p>
<p>La funzione del Calcolatore dimensione campione è attualmente disponibile come funzione beta.</p>
<p>Per ulteriori informazioni, consulta la <a href="../c-activities/sample-size-calculator.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Informazioni IA</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Gli insights sull’intelligenza artificiale forniscono insegnamenti sugli esperimenti generati dall’intelligenza artificiale e opportunità di ottimizzazione per le attività di test A/B con allocazione manuale del traffico. Quando un esperimento raggiunge la rilevanza statistica, le informazioni evidenziano gli attributi dell’esperienza vincente che probabilmente hanno contribuito alla sua performance. Le opportunità suggerite includono nuove idee di esperienza, ipotesi e linee guida sull’implementazione per contribuire a migliorare i tassi di conversione.</p>
<p>La funzione Informazioni sull’intelligenza artificiale è attualmente disponibile come funzione beta.</p>
<p>Per ulteriori informazioni, consulta la <a href="../c-activities/ai-insights.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

### Migliori

| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Amministrazione] | **Impossibile concedere le autorizzazioni di IA agli utenti**<br> Gli utenti con accesso amministratore di prodotto e amministratore di sistema non possono concedere le autorizzazioni di IA ad altri utenti. Il tentativo di abilitare l&#39;autorizzazione AI ha restituito un errore `Unauthorized`, anche quando l&#39;intelligenza artificiale era abilitata per l&#39;organizzazione. | TGT-56261 |

## [!DNL Target Standard/Premium] 26.9.7 (28 settembre 2026)


| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Funzione Consigli] | **Errore &quot;Input utente non valido&quot; nel Compositore esperienza visivo**<br> Durante la modifica di un&#39;attività Consigli nel Compositore esperienza visivo, veniva visualizzato un errore &quot;Input utente non valido&quot; durante il tentativo di salvare e chiudere l&#39;attività. |  |


## [!DNL Target Standard/Premium] 26.9.6 (24 settembre 2026)

| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Ciclo di reindirizzamento senza fine durante l&#39;accesso a una pagina autenticata da SSO tramite il Compositore esperienza visivo**<br> Quando l&#39;URL di una pagina caricato nel Compositore esperienza visivo passa attraverso un flusso di reindirizzamento SSO/login, il Compositore esperienza visivo entra in un ciclo di reindirizzamento senza fine e non raggiunge mai la pagina desiderata. | TGT-56233 |

## [!DNL Target Standard/Premium] 26.9.5 (21 settembre 2026)

### Funzione

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Contenuto pre-hiding</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Il pre-hiding dei contenuti aiuta a ridurre lo sfarfallio della pagina nascondendo solo le sezioni che la personalizzazione Adobe Target sta per modificare, fornendo un’esperienza più fluida durante il caricamento dei contenuti. Questo approccio evita di nascondere l’intera pagina e aiuta a ridurre al minimo lo sforzo di implementazione quando vengono avviate nuove attività.</p>
<p>Precedentemente rilasciata in Disponibilità limitata, questa funzionalità è ora disponibile per tutti gli ambienti (Disponibilità generale).</p>
<p>Per ulteriori informazioni, consulta la <a href="../administrating-target/content-pre-hiding.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

### Migliori

| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Analytics per Target] | **Collegamento report A4T non generato nell&#39;interfaccia utente [!DNL Target]**<br> Per le attività [!DNL A4T], il collegamento report non è stato generato nella sezione **[!UICONTROL Report]**, anche se i dati del report sottostante erano visibili sia nell&#39;interfaccia utente [!DNL Target] che nell&#39;interfaccia utente [!DNL Adobe Analytics]. | TGT-56247 |

## [!DNL Target Standard/Premium] 26.9.4 (17 settembre 2026)

| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Compositore esperienza visivo] (VEC) | **[!UICONTROL Inserisci prima] controllo inaccessibile per [!DNL Experience Fragments] nell&#39;elemento pagina più in alto**<br> Nel Compositore esperienza visivo, selezionando l&#39;elemento più in alto in una pagina, la pagina è scorsa verso l&#39;alto, causando il rendering del controllo **[!UICONTROL Inserisci prima]** sopra il riquadro di visualizzazione visibile in cui non è stato possibile selezionarlo. | TGT-55829 |

## [!DNL Target Standard/Premium] 26.9.3 (16 settembre 2026)

| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Generazione di rapporti] | **Valori mancanti di [!UICONTROL Lift] e [!UICONTROL Confidence] in alcuni [!DNL A4T Auto-Target] report**<br> Per [!DNL A4T Auto-Target] attività che utilizzano l&#39;obiettivo di ottimizzazione del **[!UICONTROL Maximize Visit Conversion Rate]**, la metrica predefinita del report **[!UICONTROL My Primary Metric]** non è stata risolta correttamente, lasciando vuoti **[!UICONTROL Lift]** e **[!UICONTROL Confidence]**. | TGT-56137 |
| [!UICONTROL Analytics per Target] | **[!UICONTROL Il campo Source] per la generazione di rapporti è ora di sola lettura per le attività live senza accesso [!DNL Analytics]**<br> In precedenza, quando il proprietario di un&#39;attività live non aveva accesso a [!DNL Adobe Analytics], il campo **[!UICONTROL Source]** per la generazione di rapporti e il relativo campo rimanevano modificabili. | TGT-56089 |

## [!DNL Target Standard/Premium] 26.9.2 (8 settembre 2026)


| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Funzione Consigli] | L&#39;interfaccia utente **[!DNL New]non codifica correttamente gli URL del feed**<br> Durante la creazione di un feed di consigli da un URL nella nuova interfaccia [!DNL Target], l&#39;URL del feed non è stato codificato correttamente. La creazione del feed non è riuscita a causa di un errore sconosciuto. | TGT-56084 |
| [!UICONTROL Generazione di rapporti] | **Il rapporto Segmenti automatizzati non visualizza in modo coerente i valori degli attributi**<br> Il rapporto Segmenti automatizzati visualizza in modo incoerente i valori degli attributi e gli intervalli per le attività [!DNL Automated Personalization] e [!DNL Auto-Target]. Alcuni segmenti automatizzati mostravano solo il nome dell’attributo invece del valore o dell’intervallo associato. | TGT-55855 |

## [!DNL Target Standard/Premium] 26.9.1 (1° settembre 2026)

| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Pubblico] | **Non è possibile salvare la copia di un&#39;attività con un pubblico per sola attività**<br> Quando un&#39;attività A/B utilizza una regola di pubblico per sola attività (con ambito locale) e una modifica del codice personalizzato, la copia e il salvataggio della copia non riescono e viene visualizzato un errore di tipo &quot;ID pubblico non validi&quot;. | TGT-55785 |

<table>
<thead>
<tr>
<th>Server MCP [!BADGE New]{type=Positive} <strong>[!DNL Adobe Target] — Strumenti Consigli (Beta pubblico)</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Il server MCP [!DNL Adobe Target] ora espone gli strumenti Consigli, consentendo di elencare, esaminare, creare e aggiornare criteri, raccolte, progettazioni, promozioni ed esclusioni e di eseguire ricerche nel catalogo prodotti direttamente dall'assistente AI.</p>
<p>Questa funzionalità richiede un tenant abilitato per Recommendations con <strong>Target Premium</strong>; non è disponibile per account non Premium.</p>
<p>Per ulteriori informazioni, vedere <a href="../c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md">Riferimento strumenti server MCP</a>.</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.8.5 (18 agosto 2026)

| Area | Modifica | Problema |
|---|---|---|
| Consigli | **Filtro con valore nullo per esclusioni e raccolte**<br>&#x200B;È ora possibile utilizzare **Il valore è presente** e **Il valore non è presente** operatori durante la definizione delle regole di esclusione e dei filtri di raccolta in [!DNL Recommendations]. | TGT-55790 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Gli elementi delle metriche di clic non vengono visualizzati nell&#39;editor del Compositore esperienza visivo dopo il salvataggio dell&#39;attività**<br>&#x200B;È stato risolto un problema che impediva la visualizzazione delle metriche di clic configurate in precedenza durante la modifica degli obiettivi e delle metriche per un&#39;attività nel [!UICONTROL Compositore esperienza visivo], anche se le metriche continuavano a essere tracciate correttamente nei rapporti delle attività. | TGT-55826 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Messaggio intermittente &quot;Nessuna modifica&quot; nel Compositore esperienza visivo**<br>&#x200B;È stato risolto un problema che causava la visualizzazione intermittente di &quot;Nessuna modifica&quot; nel pannello **[!UICONTROL Modifiche]** per le modifiche esistenti nelle attività di targeting delle esperienze attive. | TGT-55842 |

## [!DNL Target Standard/Premium] 26.8.3 (13 agosto 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività, offerte e pubblico | **Modifica abilitata per le attività, le offerte e i tipi di pubblico creati da API/MCP**<br> Le attività, le offerte e i tipi di pubblico creati tramite l&#39;API di amministrazione [!DNL Adobe Target] e MCP [!DNL Target] possono ora essere modificati nell&#39;interfaccia utente [!DNL Target]. Dopo aver modificato un’attività creata dall’API nell’interfaccia utente, questa viene considerata modificata dall’interfaccia utente. Le azioni con restrizioni precedenti, tra cui [!UICONTROL Copia] e [!UICONTROL Elimina], diventano disponibili in base alle autorizzazioni e allo stato dell&#39;attività. | TGT-55116 |

## [!DNL Target Standard/Premium] 26.8.2 (11 agosto 2026)

| Area | Modifica | Problema |
|---|---|---|
| Tipi di pubblico | **Impossibile copiare e salvare una modifica del codice personalizzato in un&#39;attività utilizzando un pubblico per sola attività**<br>&#x200B;È stato risolto un problema che impediva il salvataggio con un errore &quot;ID pubblico non validi&quot; della copia di un&#39;attività che utilizzava un pubblico per sola attività dopo l&#39;aggiunta di una modifica del codice personalizzato. | TGT-55785 |
| Localizzazione | **Caratteri multibyte danneggiati nell&#39;URL attività**<br>&#x200B;È stato risolto un problema che causava il danneggiamento dei caratteri multibyte nell&#39;URL attività in [!UICONTROL Compositore esperienza visivo] e nella scheda **[!UICONTROL Conflitti]**. | TGT-55708 |
| Localizzazione | **Messaggio di errore non localizzato durante l&#39;apertura di una progettazione eliminata**<br>&#x200B;È stato risolto un problema che impediva di trovare la **[!UICONTROL risorsa richiesta]**. Il messaggio di errore non era localizzato quando si tentava di aprire una progettazione eliminata da un altro utente. | TGT-50902 |

## [!DNL Target Standard/Premium] 26.8.1 (4 agosto 2026)

| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Icone troncate nel pannello [!UICONTROL Tipi di pubblico esperienza]**<br>&#x200B;È stato risolto un problema a causa del quale le icone **[!UICONTROL Aggiungi]** ed espandi/comprimi erano nascoste o troncate nel pannello **[!UICONTROL Tipi di pubblico esperienza]** durante la creazione dell&#39;attività. | TGT-55372 |

## [!DNL Target Standard/Premium] 26.7.5 (30 luglio 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività | **Le statistiche bayesiane per le attività [!DNL A/B Test (Manual)]**<br>[!DNL A/B Test (Manual)] supportano ora le statistiche bayesiane in alternativa al test t di Welch. Scegli la metodologia statistica in [!UICONTROL Obiettivi e impostazioni]: il rapporto di un&#39;attività bayesiana mostra metriche decisionali basate sulla probabilità, ad esempio [!UICONTROL Possibilità di controllo battute], e intervalli credibili invece dell&#39;intervallo di attendibilità del frequentatore. |  |
| Attività | La generazione di rapporti **[!DNL Customer Journey Analytics]per le attività [!DNL Auto-Allocate]**<br>[!DNL Auto-Allocate] ora può utilizzare [!DNL Customer Journey Analytics] come origine per la generazione di rapporti, oltre a [!DNL Target] e [!DNL Adobe Analytics] (A4T). |  |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Impossibile selezionare o modificare le offerte HTML nell&#39;attività**<br>&#x200B;È stato risolto un problema che causava l&#39;arresto anomalo del [!UICONTROL Compositore esperienza visivo] a causa dell&#39;aggiunta di alcune offerte HTML o di frammenti di esperienza, impedendo la selezione o la modifica delle offerte. | TGT-55732 |

## [!DNL Target Standard/Premium] 26.7.4 (23 luglio 2026)

| Area | Modifica | Problema |
|---|---|---|
| Generazione di rapporti | **Grafico del tasso di conversione non disponibile per un pubblico specifico di dispositivi mobili**<br>&#x200B;È stato risolto un problema a causa del quale il grafico [!UICONTROL Tasso di conversione] non veniva riprodotto per alcuni tipi di pubblico di dispositivi mobili. | TGT-55611 |
| Generazione di rapporti | **Obiettivo di conversione &quot;Visualizzazione di una mbox&quot; non funzionante se selezionato dal menu a discesa**<br>&#x200B;È stato risolto un problema che impediva la registrazione delle conversioni quando si selezionava una mbox dal menu a discesa in [!UICONTROL Obiettivi e impostazioni] per un obiettivo di conversione &quot;Visualizzazione di una mbox&quot;. Il nome della mbox veniva salvato in modo errato. | TGT-55588 |
| Tipi di pubblico | **Problema di layout nella pagina Libreria tipi di pubblico**<br>&#x200B;È stato risolto un problema di layout che si verificava quando i filtri erano abilitati nella [!UICONTROL pagina Libreria tipi di pubblico] mentre la navigazione laterale era compressa. | TGT-55502 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **La versione di Mobile non viene caricata correttamente**<br>&#x200B;È stato risolto un problema che impediva il corretto caricamento della visualizzazione mobile in quanto il [!UICONTROL Compositore esperienza visivo] non offriva la possibilità di aggiornare. | TGT-54408 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Modifica o elimina azioni di modifica non funzionanti**<br>&#x200B;È stato risolto un problema che impediva il funzionamento della modifica o dell&#39;eliminazione di una modifica dalla visualizzazione [!UICONTROL Modifica esperienza]. | TGT-55250 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **La modalità Sfoglia non risponde dopo il caricamento dell&#39;attività**<br>&#x200B;È stato risolto un problema che causava la mancata risposta della modalità [!UICONTROL Sfoglia] per le esperienze contenenti una modifica, impedendo ulteriori attività di navigazione e creazione. | TGT-55306 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Impossibile selezionare elementi in Salesforce LWC (Shadow DOM)**<br>&#x200B;È stato risolto un problema che impediva al [!UICONTROL Compositore esperienza visivo] di selezionare elementi nidificati in Salesforce Lightning Web Components tramite Shadow DOM. Si è verificato un errore di tipo &quot;selettore non trovato&quot;. | TGT-54956 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Sono state visualizzate offerte duplicate nel [!UICONTROL Compositore esperienza visivo]**<br>È stato risolto un problema a causa del quale le modifiche e le offerte venivano visualizzate in modo intermittente e venivano duplicate nell&#39;interfaccia utente di creazione delle attività. | TGT-55685 |
| Amministrazione | **L&#39;Assistente alla generazione dei contenuti è stato rinominato [!UICONTROL Genera contenuto]**<br>La funzionalità di generazione dei contenuti &quot;Assistente IA&quot; è stata rinominata [!UICONTROL Genera contenuto] su [!DNL Target] superfici dell&#39;interfaccia utente. | TGT-55689 |
| Consigli | **Consigli basati sulla popolarità che utilizzano gli attributi del profilo**<br>[!DNL Target] ora supporta il raggruppamento dei consigli di popolarità, Più visualizzati e Più venduti, in modo dinamico in base agli attributi del profilo del visitatore come paese, lingua preferita o livello di iscrizione. (TAPER-7614) |  |
| Consigli | **Mancata corrispondenza tra la raccolta dei consigli [!UICONTROL Raccolte] e la configurazione dell&#39;attività**<br>&#x200B;È stato risolto un problema a causa del quale una raccolta [!UICONTROL Consigli] restituiva entità aggiuntive non qualificate nella visualizzazione dalla configurazione dell&#39;attività rispetto alla visualizzazione [!UICONTROL Consigli] > [!UICONTROL Raccolte]. | TGT-55554 |

## [!DNL Target Standard/Premium] 26.7.2 (16 luglio 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività | **Informazioni sull&#39;obiettivo non corrette nella pagina [!UICONTROL Panoramica attività]**<br>&#x200B;È stato risolto un problema che causava la visualizzazione di obiettivi aggiuntivi nella pagina [!UICONTROL Panoramica attività] per [!DNL Automated Personalization] attività, anziché l&#39;obiettivo di ottimizzazione. | TGT-55553 |
| Attività | **Schermata non reattiva durante la navigazione nelle pagine in modalità [!UICONTROL Sfoglia]**<br>&#x200B;È stato risolto un problema che causava la mancata risposta della schermata durante la navigazione tra le pagine in modalità [!UICONTROL Sfoglia]. | TGT-55565 |
| Home page | **Modifica dell&#39;interfaccia utente per [!UICONTROL Migliori esecutori] e [!UICONTROL Salva]**<br>Aggiornamento dell&#39;interfaccia utente per i migliori esecutori e salvataggio dell&#39;esperienza. | TGT-54975 |
| Tipi di pubblico | **Stringhe non localizzate nella [!UICONTROL finestra di dialogo Crea script di profilo]**<br>&#x200B;È stato risolto un problema che impediva la localizzazione delle stringhe nella finestra di dialogo [!UICONTROL Crea script di profilo]. | TGT-51527 |

## [!DNL Target Standard/Premium] 26.7.1 (9 luglio 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività | **Visualizzazione origine incoerente nelle [!UICONTROL Attività], [!UICONTROL Tipi di pubblico] e [!UICONTROL Offerte] pagine**<br>&#x200B;È stato risolto un problema che causava la visualizzazione incoerente dell&#39;origine nelle [!UICONTROL Attività], [!UICONTROL Tipi di pubblico] e [!UICONTROL Offerte] pagine. | TGT-55247 |
| Attività | **Modifiche all&#39;origine dell&#39;attività durante la modifica tramite l&#39;interfaccia utente**<br>&#x200B;È stato risolto un problema che causava la modifica dell&#39;origine dell&#39;attività originale da parte della modifica di un&#39;attività tramite l&#39;interfaccia utente. | TGT-55248 |
| Tipi di pubblico | **Area di lavoro predefinita non corretta durante la modifica di un pubblico**<br>&#x200B;È stato risolto un problema che impediva la corretta impostazione dell&#39;area di lavoro predefinita dopo la modifica di un pubblico. | TGT-55510 |
| Generazione di rapporti | **Errore di download CSV per i report di maggio**<br>&#x200B;È stato risolto un problema che impediva il download di un report CSV di maggio. | TGT-55524 |

## [!DNL Target Standard/Premium] 26.6.8 (24 giugno 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività | **Filtro Source per le risorse API e MCP create**<br>&#x200B;È stato risolto un problema che impediva il funzionamento del filtro in base all&#39;[!UICONTROL API Adobe Target] o [!UICONTROL MCP Adobe Target] nelle pagine di elenco di attività, tipi di pubblico e offerte. | TGT-55236 |
| Attività | **Valori filtro origine attività**<br>&#x200B;È stato risolto un problema che impediva la visualizzazione dei nuovi tipi di pubblico creati dall&#39;API [!UICONTROL Adobe Target API] o dal filtro origine [!UICONTROL Adobe Target MCP]. | TGT-55237 |
| Localizzazione | **Stringhe non localizzate nella [!UICONTROL Crea offerta JSON] modale**<br>&#x200B;È stato risolto un problema che impediva la localizzazione delle stringhe nella [!UICONTROL Crea offerta JSON] modale, incluse [!UICONTROL Nome] e [!UICONTROL Workspace], durante la creazione dell&#39;attività. | TGT-50084 |
| Localizzazione | **Messaggio popup non localizzato in un&#39;attività [!UICONTROL Consigli]**<br>&#x200B;È stato risolto un problema che causava la visualizzazione di un messaggio popup non localizzato durante l&#39;aggiunta di consigli in un&#39;attività [!UICONTROL Consigli] basata su modulo. | TGT-50463 |
| Localizzazione | **Stringa non localizzata nelle finestre di dialogo [!UICONTROL Raccolte] e [!UICONTROL Esclusioni]**<br>&#x200B;È stato risolto un problema che impediva la localizzazione della stringa &quot;Payload elemento&quot; nelle finestre di dialogo [!UICONTROL Raccolte] e [!UICONTROL Esclusioni] in [!UICONTROL Consigli]. | TGT-51542 |
| Localizzazione | **Stringa &quot;Approvatore&quot; non localizzata nella scheda [!UICONTROL Tipi di pubblico]**<br>&#x200B;È stato risolto un problema che impediva la localizzazione della stringa &quot;Approvatore&quot; nella colonna [!UICONTROL Workspace] della pagina [!UICONTROL Libreria tipi di pubblico]. | TGT-51751 |

## [!DNL Target Standard/Premium] 26.6.5 (17 giugno 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività | **Errore durante l&#39;utilizzo da parte di un&#39;attività di tipi di pubblico eliminati all&#39;origine**<br>&#x200B;È stato risolto un problema che indicava che un&#39;attività utilizza uno o più tipi di pubblico eliminati all&#39;origine. | TGT-55272 |
| [!UICONTROL Analytics for Target] (A4T) | **Rapporti A4T non visibili**<br>&#x200B;È stato risolto un problema che impediva la visualizzazione dei rapporti di [!UICONTROL Analytics for Target] (A4T). | TGT-55432 |

## [!DNL Target Standard/Premium] 26.6.4 (16 giugno 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività | **[!UICONTROL Salva e chiudi] nell&#39;interfaccia utente [!DNL Target] aggiornata**<br>&#x200B;È stata ripristinata l&#39;opzione **[!UICONTROL Salva e chiudi]** nell&#39;interfaccia utente [!DNL Target] aggiornata. | TGT-55152 |
| Attività | **URL di controllo qualità nell&#39;interfaccia utente [!DNL Target] aggiornata**<br>&#x200B;È stato risolto un problema che impediva il corretto funzionamento degli URL di controllo qualità nell&#39;interfaccia utente [!DNL Target] aggiornata. ([TGT-55110](https://jira.corp.adobe.com/browse/TGT-55110)) |  |
| Localizzazione | **Formato percentuale non localizzato nei report grafico panoramica attività**<br>&#x200B;È stato risolto un problema che impediva la localizzazione del formato percentuale nel grafico in **[!UICONTROL Visualizzazione grafico]** nella scheda **[!UICONTROL Report]** della pagina **[!UICONTROL Panoramica attività]**. | TGT-50100 |
| Localizzazione | **Caratteri giapponesi nell&#39;URL attività**<br>&#x200B;È stato risolto un problema a causa del quale i caratteri giapponesi nell&#39;URL attività risultavano danneggiati nella pagina **[!UICONTROL Panoramica attività]** e nell&#39;elenco attività dopo il salvataggio di un&#39;attività. | TGT-53459 |
| Localizzazione | **Timestamp non localizzato nel nome attività predefinito**<br>&#x200B;È stato risolto un problema a causa del quale il timestamp non era localizzato nel titolo dell&#39;attività quando è stato mantenuto il nome attività predefinito durante la creazione dell&#39;attività. | TGT-53273 |
| [!UICONTROL Funzione Consigli] | **Caratteri multibyte nell&#39;URL dopo la creazione dei feed**<br>&#x200B;È stato risolto un problema che causava il danneggiamento dei caratteri multibyte nell&#39;URL dopo la creazione dei feed. | TGT-54793 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.6.3 (11 giugno 2026)

| Area | Modifica | Problema |
|---|---|---|
| Localizzazione | **Primo giorno della settimana non localizzato nei moduli di calendario del pubblico durante la creazione dell&#39;attività**<br>&#x200B;È stato risolto un problema che impediva di localizzare il primo giorno della settimana nel calendario dei moduli **[!UICONTROL Crea]**, **[!UICONTROL Modifica]** e **[!UICONTROL Duplica pubblico]** durante la creazione dell&#39;attività. | TGT-50510 |
| Localizzazione | **Formato percentuale non localizzato nei report di panoramica attività**<br>&#x200B;È stato risolto un problema a causa del quale il formato percentuale non era localizzato in una tabella nella scheda **[!UICONTROL Report]** della pagina **[!UICONTROL Panoramica attività]**. | TGT-50094 |
| Localizzazione | **Formato numero non localizzato nella finestra di dialogo [!UICONTROL Crea criterio]**<br>&#x200B;È stato risolto un problema che impediva la localizzazione del formato numero nella finestra di dialogo **[!UICONTROL Crea criterio]** in **[!UICONTROL Consigli]**. | TGT-52250 |

## [!DNL Target Standard/Premium] 26.6.1 (4 giugno 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività | **URL attività incompleto in [!UICONTROL Panoramica attività]**<br>È stato risolto un problema che impediva alla [!UICONTROL Panoramica attività] di visualizzare l&#39;URL completo di un&#39;attività. | TGT-54029 |
| Attività | **Formato data non localizzato nei report attività**<br>&#x200B;È stato risolto un problema a causa del quale il formato data non era localizzato nella scheda **[!UICONTROL Report]** quando si è scelta l&#39;opzione **Ultimi X giorni** dall&#39;elenco a discesa **[!UICONTROL Intervallo date predefinito]**. | TGT-51637 |
| Attività | **Impossibile salvare l&#39;attività basata su modulo con alcuni caratteri GB18030 in [!UICONTROL Posizione]**<br>È stato risolto un problema che impediva il salvataggio di un&#39;attività basata su modulo se il campo&#x200B;**[!UICONTROL &#x200B; Posizione &#x200B;]**&#x200B;conteneva caratteri GB18030 specifici. | TGT-46980 |
| [!UICONTROL Tipi di pubblico] | **Calendario non localizzato nel flusso Crea pubblico per Cinese semplificato e tradizionale**<br>&#x200B;È stato risolto un problema che impediva la localizzazione del calendario nei campi **[!UICONTROL Inizio]** e **[!UICONTROL Fine]** degli attributi **[!UICONTROL Intervallo di tempo]** nelle lingue Cinese semplificato (CHS) e Cinese tradizionale (CHT) durante il flusso Crea pubblico. | TGT-50619 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Descrizioni comandi non localizzate nel generatore attività aggiornato**<br> Sono stati risolti dei problemi di localizzazione in cui **[!UICONTROL Perfezionamenti]** e **[!UICONTROL Contenuto]** le descrizioni comandi delle informazioni non erano localizzate nel generatore attività [!UICONTROL Visual Experience Composer] aggiornato. | TGT-53721 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **[!UICONTROL Tutti i visitatori] non localizzati in [!UICONTROL Tipi di pubblico esperienza]**<br>È stato risolto un problema a causa del quale la stringa&#x200B;**[!UICONTROL &#x200B; Tutti i visitatori &#x200B;]**&#x200B;in&#x200B;**[!UICONTROL &#x200B; Tipi di pubblico esperienza &#x200B;]**&#x200B;nella barra a sinistra non era localizzata in [!UICONTROL Compositore esperienza visivo]. | TGT-50086 |
| [!UICONTROL Rapporti] | **Formato data non localizzato nella finestra [!UICONTROL Crea predefinito]**<br>&#x200B;È stato risolto un problema che impediva la localizzazione del formato data nel campo **[!UICONTROL Intervallo date]** della finestra **[!UICONTROL Crea predefinito]**. | TGT-49239 |
| Localizzazione | **GB18030 visualizzazione caratteri in più aree**<br> Sono stati risolti alcuni problemi che impedivano la corretta visualizzazione di alcuni caratteri dell&#39;area di utilizzo privato come lettere nell&#39;interfaccia utente **[!UICONTROL Pubblico]**, **[!UICONTROL Amministrazione]** > **[!UICONTROL Proprietà]**, nella configurazione del riquadro di visualizzazione mobile e nelle notifiche popup. | TGT-49622, TGT-49623, TGT-49624 e TGT-49625 |

## [!DNL Target Standard/Premium] 26.5.2 (14 maggio 2026)

| Area | Modifica | Problema |
|---|---|---|
| Amministrazione | **Convalida Regex per URL consentiti**<br>&#x200B;È stato risolto un problema che impediva l&#39;immissione di espressioni regolari non valide nel campo **[!UICONTROL URL consentiti]** senza la convalida corretta. | TGT-55095 |
| Tipi di pubblico | **I pulsanti nella [!UICONTROL finestra di dialogo Modifica pubblico]**<br> hanno risolto un problema a causa del quale i pulsanti nella **[!UICONTROL finestra di dialogo Modifica pubblico]** non venivano più visualizzati correttamente. | TGT-54638 |

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>[!DNL Adobe Target] server MCP (Beta pubblico)</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>[!DNL Adobe Target] ora fornisce un server MCP (Model Context Protocol) che riunisce le operazioni di sperimentazione, personalizzazione e reporting direttamente all’interno di qualsiasi applicazione compatibile con MCP. Con questa integrazione, gli utenti tecnici e di marketing possono esaminare i test A/B, analizzare i rapporti sulle prestazioni ed esplorare tipi di pubblico e offerte, il tutto utilizzando prompt in linguaggio naturale anziché navigare su più schermate dell'interfaccia utente o scrivere query rispetto all'API REST [!DNL Adobe Target]. Questa funzionalità è attualmente disponibile in <strong>Claude Web</strong>, <strong>Claude Desktop</strong>, <strong>Claude Code</strong>, <strong>Cursor</strong> e <strong>ChatGPT</strong>.</p>
<p>Questa funzionalità è disponibile per tutti i clienti di Public Beta.</p>
<p>Per ulteriori informazioni, vedere [[!DNL Adobe Target] server MCP](../c-integrating-target-with-mac/mcp/target-mcp.md).</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.5.3 (21 maggio 2026)

| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Novità] pagina | **Nuova [!UICONTROL Novità] pagina**<br> Aggiunta di una nuova pagina **[!UICONTROL Novità]** nell&#39;interfaccia utente di [!DNL Adobe Target] per individuare le funzionalità, i miglioramenti e gli aggiornamenti più recenti senza uscire dal prodotto. | TGT-55137 |
| Attività | **Selezione di un&#39;esperienza errata durante la modifica del targeting nelle [!UICONTROL attività di Automated Personalization]**<br> Risoluzione di un problema che poteva provocare la selezione di un&#39;esperienza errata durante la modifica del passaggio **[!UICONTROL Targeting]** in un&#39;attività di [!UICONTROL Automated Personalization] (AP). | TGT-55176 |
| Attività | **Data precedente durante la chiusura di un&#39;attività pianificata**<br>&#x200B;È stato risolto un problema che impediva la selezione di una data precedente per la chiusura di un&#39;attività pianificata. | TGT-55163 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.5.1 (7 maggio 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività | **[!UICONTROL Visualizzazione grafico] non sincronizzata con la tabella e il download**<br>&#x200B;È stato risolto un problema che causava la visualizzazione di metriche mancanti o nulle nei report attività in **[!UICONTROL Visualizzazione grafico]** per alcuni intervalli di date, anche se **[!UICONTROL Visualizzazione tabella]** e il report scaricato mostravano ancora i valori corretti. | TGT-54998 |
| [!UICONTROL Tipi di pubblico] | **Elenco di utilizzo del pubblico non completamente renderizzato**<br>&#x200B;È stato risolto un problema a causa del quale la sezione **[!UICONTROL Utilizzo]** nei dettagli del pubblico poteva visualizzare solo un sottoinsieme di attività mappate, anche quando a quel pubblico erano associate attività aggiuntive. | TGT-55094 |
| [!UICONTROL Amministrazione] | **Conferma più chiara per l&#39;offuscamento dell&#39;ultimo ottetto dell&#39;IP**<br> Quando modifichi **[!UICONTROL Offusca indirizzi IP visitatore]** in **[!UICONTROL Ultimo ottetto]** in **[!UICONTROL Amministrazione]** > **[!UICONTROL Implementazione]**, la finestra di dialogo di conferma ora spiega che [!DNL Target] nasconde l&#39;ultimo ottetto dell&#39;indirizzo IP del visitatore. | TGT-44821 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Pagina vuota o incompleta con Compositore esperienza avanzato**<br>&#x200B;È stato risolto un problema che impediva il caricamento del sito nell&#39;editor da parte del [!UICONTROL Compositore esperienza visivo] quando **[!UICONTROL Compositore esperienza avanzato]** era abilitato. | TGT-54576 |

## [!DNL Target Standard/Premium] 26.4.4 (28 aprile 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività | **Errore con il filtro del pubblico nei report**<br>&#x200B;È stato risolto un problema che causava un errore nella sezione dei report dell&#39;interfaccia utente [!DNL Target] in seguito alla modifica del filtro del pubblico all&#39;interno di **[!UICONTROL Obiettivi e impostazioni]**. | TGT-55006 |
| Attività | **Ordina le attività per priorità**<br>&#x200B;È stato aggiunto l&#39;ordinamento per priorità nell&#39;elenco delle attività utilizzando l&#39;intestazione di colonna **[!UICONTROL Priorità]**, con ordine crescente e decrescente coerente con le altre colonne ordinabili. | TGT-54948 |
| Attività | **Proprietà aggiuntive dell&#39;attività non mantenute dopo il salvataggio**<br>&#x200B;È stato risolto un problema che impediva la persistenza di alcune selezioni di **[!UICONTROL Proprietà]** dopo il salvataggio e la riapertura di un&#39;attività. | TGT-53889 |
| Localizzazione | **Etichette giapponesi per [!UICONTROL Operatori di regole di consegna pagine]**<br> Sono state corrette le stringhe illeggibili o danneggiate per le etichette degli operatori di regole di consegna pagine nell&#39;interfaccia utente giapponese. | TGT-53097 |
| API | **Supporto API per reporting [!DNL GraphQL] per `segmentId`**<br>Aggiunta di `segmentId` all&#39;API per reporting [!DNL GraphQL]. | TGT-55021 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Modifiche visualizzate sull&#39;esperienza errata nell&#39;editor**<br>&#x200B;È stato risolto un problema che poteva causare un&#39;eliminazione o altra modifica nell&#39;esperienza errata dopo il passaggio tra le esperienze nel [!UICONTROL Compositore esperienza visivo]. | TGT-54955 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Modifiche rimosse durante l&#39;eliminazione di Inserisci HTML**<br>&#x200B;È stato risolto un problema a causa del quale l&#39;eliminazione del blocco aggiuntivo **[!UICONTROL HTML]** aggiunto con **[!UICONTROL Inserisci prima]** o **[!UICONTROL Inserisci dopo]** causava anche la rimozione di una modifica collegata priva di selettore CSS. | TGT-54530 |

## [!DNL Target Standard/Premium] 26.4.3 (9 aprile 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività | **Posizione mancante in alcune attività**<br>&#x200B;È stato risolto un problema che causava la mancanza di **[!UICONTROL Posizione]** in alcune attività. | TGT-54951 |
| Attività | **Ordine delle colonne delle metriche di reporting**<br> L&#39;interfaccia aggiornata di [!DNL Target] consente di riordinare le metriche di reporting senza cancellare la selezione completa e aggiungere nuovamente le metriche in sequenza. In precedenza, gli utenti dovevano deselezionare tutte le metriche e selezionarle nuovamente nell’ordine desiderato, operazione che richiedeva tempo quando molte metriche erano abilitate e quando si regolava la posizione delle colonne per limitare lo scorrimento orizzontale. | TGT-53044 |

<!--
|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.4.2 (7 aprile 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività | **Il codice personalizzato viene mantenuto quando applicato ad altre visualizzazioni**<br>&#x200B;È stato risolto un problema che impediva la rimozione del codice personalizzato applicato a una **[!UICONTROL visualizzazione]** durante l&#39;aggiunta o il salvataggio del codice personalizzato per un&#39;altra **[!UICONTROL visualizzazione]** nella stessa **[!UICONTROL attività]**. | TGT-53933 |

## [!DNL Target Standard/Premium] 26.4.1 (2 aprile 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività | **Attributi del pubblico visibili nella visualizzazione Attività**<br>&#x200B;È stato risolto un problema a causa del quale i dettagli della regola del pubblico visualizzati da una **[!UICONTROL Attività]** non presentavano alcuni attributi visualizzati all&#39;apertura dello stesso pubblico dalla sezione **[!UICONTROL Tipi di pubblico]**. | TGT-54742 |
| Attività | **Esporta CSV nella pagina dell&#39;elenco Attività**<br>&#x200B;È stata aggiunta un&#39;azione **[!UICONTROL Esporta CSV]** che consente di esportare gli elenchi di attività dall&#39;interfaccia utente, anche quando vengono applicati i filtri, senza affidarsi solo alle API per le esportazioni di routine. | TGT-51466 |
| Attività | **Modifiche dell&#39;esperienza contrassegnate quando i selettori non vengono trovati**<br> Le modifiche dell&#39;esperienza ora eseguono una verifica della presenza del selettore. Quando un selettore non viene trovato nella pagina, la modifica viene contrassegnata come non valida. | TGT-54815 |
| Attività | **[!UICONTROL Personalizzazione automatizzata] attività**<br> Sono stati risolti alcuni problemi relativi all&#39;interfaccia e al caricamento delle attività che impedivano agli utenti di creare, modificare o gestire in modo affidabile le attività di personalizzazione automatizzata, che bloccavano la configurazione delle campagne e ritardavano i casi di utilizzo della personalizzazione. | TGT-54421 |
| Tipi di pubblico | **Nome e descrizione del pubblico visibili durante la creazione di tipi di pubblico da un&#39;attività**<br>&#x200B;È stato risolto un problema a causa del quale i campi **[!UICONTROL Nome]** e **[!UICONTROL Descrizione]** del pubblico non emergevano chiaramente durante la creazione o la modifica di un pubblico dal flusso di attività, rispetto alla creazione del pubblico direttamente in **[!UICONTROL Tipi di pubblico]**. | TGT-54837 |
| Insight | **[!UICONTROL Le attività live] sono conteggiate in Insights**<br>&#x200B;È stato risolto un problema a causa del quale la metrica **[!UICONTROL Attività live]** nella dashboard Approfondimenti poteva riportare un totale maggiore del numero di attività visualizzate come live in **[!UICONTROL Tutte le attività]**. | TGT-54788 |
| Consigli | **Elenchi di ID lunghi in [!UICONTROL Esclusioni globali]**<br>È stato risolto un problema che poteva causare il troncamento dell&#39;elenco di ID nell&#39;interfaccia aggiornata se si incollava o si immetteva un lungo elenco di ID in&#x200B;**[!UICONTROL &#x200B; Esclusioni globali &#x200B;]**&#x200B;rispetto alla versione precedente, causando un elenco di esclusione incompleto. | TGT-54422 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Indicatore di stato del Compositore esperienza avanzato nel [!UICONTROL Compositore esperienza visivo]**<br>L&#39;indicatore del Compositore esperienza avanzato indica se il Compositore esperienza avanzato è abilitato. La sua presentazione è stata rivista in modo che non assomigli più a un interruttore interattivo, in quanto funge solo da visualizzazione di stato non interattivo. | TGT-54828 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Barra a sinistra comprimibile in [!UICONTROL Compositore esperienza visivo]**<br>È ora possibile comprimere la barra a sinistra mentre un&#39;attività è aperta per la modifica. Ciò migliora l&#39;accesso a&#x200B;**[!UICONTROL &#x200B; Componenti &#x200B;]**&#x200B;e&#x200B;**[!UICONTROL &#x200B; Proprietà&#x200B;]**&#x200B;per le attività che includono più tipi di pubblico e pagine, anche su schermi più piccoli. | TGT-54269 |

## [!DNL Target Standard/Premium] 26.3.7 (26 marzo 2026)

| Area | Modifica | Problema |
|---|---|---|
| Tipi di pubblico | **Precisione dell&#39;etichetta dell&#39;origine del pubblico nell&#39;interfaccia Tipi di pubblico**<br>&#x200B;È stato risolto un problema che causava la visualizzazione del pubblico proveniente dalla destinazione Adobe Target v2 in Adobe Experience Platform con **Adobe Experience Cloud** come origine invece di **Adobe Experience Platform**. Questo aggiornamento migliora la coerenza dell’etichetta sorgente durante il filtraggio e la revisione dei tipi di pubblico. | TGT-54802 |

## [!DNL Target Standard/Premium] 26.3.6 (23 marzo 2026)

| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Schermata grigia intermittente dopo l&#39;autenticazione nella nuova interfaccia utente del Compositore esperienza visivo**<br>&#x200B;È stato risolto un problema che impediva ulteriori modifiche agli utenti di visualizzare a intermittenza una schermata grigia dopo l&#39;accesso al nuovo Compositore esperienza visivo. Questo aggiornamento migliora l’affidabilità del caricamento dopo l’autenticazione. | TGT-54626 |

## [!DNL Target Standard/Premium] 26.3.4 (19 marzo 2026)

| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Selezione della modalità Progettazione/Sfoglia visibile nell&#39;editor Web del Compositore esperienza visivo**<br> Questa correzione risolve un problema per cui il passaggio tra le modalità Progettazione, Sfoglia e Anteprima funzionava correttamente, ma la modalità attiva non era chiaramente indicata nell&#39;interfaccia. La modalità selezionata è ora evidenziata in modo visibile per consentirti di vedere in quale modalità ti trovi. | TGT-54790 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Gli URL di rete privata nel Compositore esperienza visivo (Chrome)**<br> Chrome può bloccare le pagine di una rete privata a meno che non sia consentito l&#39;accesso alla rete locale. Il **[!UICONTROL Compositore esperienza visivo]** ora richiede tale autorizzazione nel frame utilizzato da Experience Cloud, in modo che Chrome possa mostrare un prompt di autorizzazione invece di generare un errore in modo invisibile all&#39;utente. Dopo aver consentito l’accesso, gli URL interni possono essere caricati nel Compositore esperienza visivo quando l’ambiente lo supporta. | TGT-54346 |

## [!DNL Target Standard/Premium] 26.3.2 (10 marzo 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività | **Le modifiche dirette delle offerte nell&#39;esperienza non vengono salvate**<br> Questa correzione risolve un problema a causa del quale le modifiche apportate alle offerte dirette all&#39;interno di un&#39;esperienza di attività non venivano salvate. In precedenza, quando gli utenti aprivano un’offerta diretta, apportavano modifiche e la salvavano, le modifiche apparivano inizialmente riflesse ma andavano perse quando riaprivano l’offerta. La correzione assicura che le modifiche apportate alle offerte dirette vengano salvate correttamente e persistano alla riapertura dell’offerta. | TGT-54653 |
| Implementazione | **Aggiungi attivazione/disattivazione gestione visualizzazione momentanea di altri contenuti nella schermata Implementazione**<br>&#x200B;È stata aggiunta una nuova opzione alla schermata [!UICONTROL Implementazione] per controllare l&#39;attivazione dell&#39;impostazione di gestione della visualizzazione momentanea di altri contenuti. Questa opzione consente agli amministratori di configurare la gestione della visualizzazione momentanea di altri contenuti direttamente dalla schermata Implementazione. | TGT-52247 |
| Panoramica | **Mostra il nome completo del pubblico e dell&#39;esperienza nella pagina Panoramica**<br> Questo miglioramento aggiorna la pagina [!UICONTROL Panoramica] per visualizzare il nome completo dei tipi di pubblico e delle esperienze. In precedenza, i nomi lunghi venivano troncati e non erano completamente visibili; per visualizzarli, era necessario fare clic tre volte per selezionare tutto il testo. L’aggiornamento garantisce che siano visibili i nomi completi di pubblico ed esperienza, facilitando l’identificazione e la revisione delle configurazioni delle attività da parte degli utenti. | TGT-53323 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Modifiche del Compositore esperienza visivo non applicate ai siti che utilizzano il modello DOM shadow (Salesforce Lightning Web Components)**<br> Questa correzione consente di risolvere un problema a causa del quale le modifiche apportate in Adobe Target (ad esempio le modifiche del colore di CTA) non venivano salvate o applicate al sito attivo per i siti basati su Salesforce che utilizzano Lightning Web Components (LWC). CMS non accettava aggiornamenti dalle attività di Target e questo problema si verificava in modo coerente tra i test A/B e altri tipi di attività. | TGT-54059 |

### [!DNL Target Standard/Premium] 26.3.1 (3 marzo 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività | **Il codice personalizzato viene perso quando viene applicato ad altre visualizzazioni**<br> Questa correzione risolve un problema che causava la perdita del codice personalizzato applicato ad una visualizzazione quando si aggiungeva e si applicava il codice personalizzato ad un&#39;altra visualizzazione. In precedenza, quando gli utenti applicavano il codice personalizzato a più viste in un’attività, il codice personalizzato precedentemente applicato scompariva. La correzione assicura che il codice personalizzato venga mantenuto correttamente in tutte le viste quando si applicano modifiche alle viste aggiuntive. | TGT-54230 |
| Criteri | **Il parametro di profilo &#39;In Between&#39; non viene salvato nei criteri**<br> Questa correzione risolve un problema a causa del quale le regole dei criteri che utilizzano l&#39;operatore **In Between** per i parametri di profilo non venivano salvate correttamente. In precedenza, quando gli utenti configuravano una regola con l&#39;operatore **In Between** e immettevano valori di intervallo, i criteri venivano salvati correttamente, ma la regola scompariva alla riapertura o alla modifica dei criteri. La correzione assicura che **In Between** le regole vengano salvate correttamente e che persistano quando i criteri vengono riaperti. | TGT-54498 |
| Insight | **Modifica posizione pagina Approfondimenti dopo tutte le attività**<br> La posizione **Pagina Approfondimenti** è stata aggiornata per essere visualizzata dopo la pagina **Tutte le attività** nella navigazione. La pagina Tutte le attività è ora la pagina predefinita dell’applicazione Target. | TGT-54672 |
| Navigazione | **Comprimi il pannello di navigazione a sinistra**<br> Il pannello di navigazione a sinistra è ora comprimibile ed espandibile per tutte le schede. Se compresse, le icone vengono visualizzate con le descrizioni. Quando è espansa, vengono visualizzate sia icone che testo. Questo miglioramento offre agli utenti più spazio sullo schermo, se necessario, mantenendo al contempo un accesso rapido alle opzioni di navigazione. | TGT-54608 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **ExperienceEditorType predefinito su &quot;visual&quot; quando il backend restituisce null**<br> Questa correzione risolve un problema che causava la restituzione del valore `experienceEditorType` come null in alcuni scenari, causando un comportamento non previsto nell&#39;interfaccia utente in cui il tipo di editor non era stato inizializzato correttamente. | TGT-54690 |

### [!DNL Target Standard/Premium] 26.2.2 (16 febbraio 2026)

| Area | Modifica | Problema |
|---|---|---|
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Impossibile aggiungere immagini alle attività - Errore sconosciuto**<br> Questa correzione risolve un problema in cui gli utenti hanno riscontrato un &quot;errore sconosciuto&quot; durante il tentativo di aggiungere o sostituire immagini nelle attività. Il problema era relativo a errori di sincronizzazione URL e autenticazione di Scene7. La correzione assicura che le immagini possano essere aggiunte e sostituite correttamente nel Compositore esperienza visivo. | TGT-54137 |

### [!DNL Target Standard/Premium] 26.2.1 (8 febbraio 2026)

| Area | Modifica | Problema |
|---|---|---|
| Proprietà | **Token di proprietà non aggiunto automaticamente dopo la rimozione**<br> Questa correzione risolve un problema a causa del quale i token di proprietà deselezionati dagli utenti venivano aggiunti automaticamente durante la modifica di un&#39;attività. In precedenza, quando gli utenti rimuovevano una proprietà rilevata automaticamente e passavano da una fase all’altra, il sistema reintroduceva la proprietà rimossa senza alcun avviso o richiesta, consentendo l’attivazione di attività su proprietà impreviste. L’aggiornamento assicura che, una volta rimosso, il token di proprietà rimanga rimosso durante tutte le modifiche e le attività di navigazione successive. | TGT-54040 |

### [!DNL Target Standard/Premium] 26.1.2 (30 gennaio 2026)

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Dashboard di Adobe Target Insights</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Adobe Target ora include una nuova dashboard di approfondimenti che fornisce una visualizzazione di alto livello del modo in cui la tua organizzazione utilizza Target per la sperimentazione e la personalizzazione. La dashboard mostra metriche chiave quali attività live, attività live e modificate, attività completate, attività pubblicate e attività di test A/B. Utilizza il selettore dell’intervallo di tempo per esplorare le tendenze su diversi periodi, inclusa una visualizzazione di riepilogo per il 2025. Questa dashboard rimane disponibile come metodo continuo per monitorare l’adozione e l’attività nel tempo.</p>
<p>Vedi <a href="/help/main/c-activities/insights-dashboard.md">Dashboard di Adobe Target Insights</a></p>
</td>
</tr>
</tbody>
</table>

| Area | Modifica | Problema |
|---|---|---|
| Amministrazione | **Funzione di gestione URL Inseriti nell&#39;elenco Consentiti**<br> Alla sezione [!UICONTROL Amministrazione] è stata aggiunta una nuova funzione di gestione &quot;URL Inseriti nell&#39;elenco Consentiti&quot; per gestire i modelli di URL dell&#39;offerta remota consentiti. Questa funzione include la possibilità di visualizzare gli URL inseriti nell&#39;elenco Consentiti in una tabella, cercare e filtrare gli URL, aggiungere nuovi URL tramite la finestra di dialogo modale ed eliminare gli URL con una conferma. Questa funzione consente ai clienti di controllare quali URL possono essere utilizzati per le offerte remote, migliorando la sicurezza e la conformità. | TGT-54486 |
| Insight | **Supporto per il filtraggio tramite createdAt e modifiedAt in GraphQL**<br> Supporto per il filtraggio delle attività tramite `createdAt` e `modifiedAt` campi data aggiunto all&#39;API GraphQL. Questo miglioramento consente un filtro accurato nell’interfaccia utente di Target, riduce l’elaborazione dei dati lato client ed elimina la necessità di più chiamate API per recuperare i dati filtrati delle attività. | TGT-54499 |


### [!DNL Target Standard/Premium] 26.1.1 (18 gennaio 2026)

| Area | Modifica | Problema |
|---|---|---|
| Attività | **Impossibile copiare l&#39;attività - input utente non valido**<br>&#x200B;È stato risolto il problema che causava la visualizzazione di un errore non utile di &quot;input utente non valido&quot; durante la copia di un&#39;attività. In precedenza, quando un’attività veniva duplicata, le assegnazioni di proprietà specifiche per l’area di lavoro non venivano mantenute, pertanto il backend rifiutava la richiesta di salvataggio perché ABActivity richiedeva almeno una proprietà appartenente a un’area di lavoro non predefinita. Questa mancata corrispondenza ha attivato un errore generico nell’interfaccia utente, lasciando gli utenti senza indicazioni. La correzione assicura che le assegnazioni dell’area di lavoro vengano mantenute correttamente durante le operazioni di copia, consentendo agli utenti di salvare l’attività copiata senza modifiche e impedendo errori di convalida fuorvianti. | TGT-54282 |
| Attività | **Abilita la colonna dell&#39;area di lavoro nell&#39;offerta dell&#39;editor Web**<br> Questo aggiornamento risolve la confusione del cliente causata dalle offerte del [!UICONTROL Workspace predefinito] visualizzate in altre aree di lavoro nell&#39;editor Web. Anche se questo comportamento funziona come previsto, le offerte di [!UICONTROL Workspace] predefinite sono intenzionalmente visibili in tutte le aree di lavoro, i clienti hanno segnalato che l&#39;interfaccia utente non ha chiarito l&#39;origine dell&#39;area di lavoro, in particolare durante la creazione di attività in un&#39;area di lavoro non predefinita, ad esempio &quot;Approvatori&quot;. Per migliorare la chiarezza, la colonna [!UICONTROL Workspace] è stata ora abilitata nell&#39;elenco delle offerte dell&#39;editor Web, consentendo agli utenti di distinguere facilmente l&#39;area di lavoro a cui appartiene ogni offerta ed evitando interpretazioni errate delle offerte aggiuntive visualizzate. | TGT-54138 |
| Attività | **I collegamenti con target=&quot;_blank&quot; vengono aperti in una nuova scheda**<br> Questa correzione risolve un problema che causava l&#39;apertura di siti Web creati con collegamenti con ~target=&quot;_blank&quot;~ in una nuova scheda del browser se facevano clic su di essi in modalità [!UICONTROL Sfoglia], interrompendo l&#39;anteprima nell&#39;editor. Il comportamento si è verificato perché gli attributi di collegamento nativi della pagina creata non venivano intercettati dal JavaScript inserito dall’estensione, a differenza dell’interfaccia utente legacy in cui gli elementi di ancoraggio venivano trasformati e le loro destinazioni sostituite per mantenere la navigazione all’interno dell’editor. L&#39;aggiornamento garantisce che i collegamenti che utilizzano ~target=&quot;_blank&quot;~ siano ora gestiti correttamente nell&#39;editor Web, in modo che non aprano più schede esterne durante l&#39;authoring. | TGT-54134 |
| Attività | **Avviso Deseleziona proprietà**<br> Questo aggiornamento introduce un avviso visivo per informare chiaramente gli utenti quando deselezionano una proprietà rilevata automaticamente nell&#39;Editor attività. In precedenza, la rimozione di una proprietà rilevata automaticamente non forniva alcuna indicazione che la proprietà sarebbe stata eliminata definitivamente, il che poteva causare la perdita accidentale della configurazione di targeting. La correzione aggiunge un’icona di avviso, coerente con il comportamento nell’interfaccia utente legacy, per avvisare gli utenti che deselezionando la proprietà la rimuove dall’attività. | TGT-54121 |
| Attività | Il menu a discesa **[!UICONTROL Aree di lavoro] è limitato a 20 nella sezione [!UICONTROL Utenti]**<br> Questa correzione risolve un problema in cui il menu a discesa [!UICONTROL Aree di lavoro] nella sezione [!UICONTROL Amministrazione] > [!UICONTROL Utenti] mostrava solo 20 aree di lavoro, anche quando un utente aveva accesso a molte altre. Anche la chiamata GraphQL sottostante per `licenseGroups` era limitata a 20 risultati, pertanto l&#39;interfaccia utente mostrava un elenco incompleto nonostante l&#39;utente avesse accesso a più aree di lavoro nell&#39;organizzazione. L’aggiornamento rimuove questo limite rigido in modo che l’intero set di aree di lavoro disponibili ora venga restituito e visualizzato correttamente. | TGT-53820 |
| Attività | **È stato risolto un problema a causa del quale la finestra modale Offerte non mostrava la colonna dell&#39;area di lavoro**<br>&#x200B;È stato risolto un problema a causa del quale la finestra modale Offerte non visualizzava la colonna dell&#39;area di lavoro nell&#39;interfaccia utente aggiornata. Ciò ha causato confusione per i clienti perché le offerte del [!UICONTROL Workspace predefinito] sono state visualizzate insieme alle offerte dell&#39;area di lavoro selezionata senza alcuna indicazione della loro origine. La colonna dell’area di lavoro è ora abilitata in modo che i clienti possano identificare chiaramente a quale area di lavoro appartiene ogni offerta. | TGT-52320 |
| Proprietà | **Se è già stata rimossa, la modifica dell&#39;attività non deve aggiungere una proprietà rilevata automaticamente**<br> Questa correzione risolve un problema che comporta la reintroduzione automatica di una proprietà rilevata automaticamente che l&#39;utente aveva precedentemente rimosso. Quando si riapre un&#39;attività per la modifica, il sistema ha ripristinato in modo errato la proprietà rimossa, causando comportamenti incoerenti e confusione nell&#39;[!UICONTROL Elenco proprietà]. L’aggiornamento assicura che, una volta rimossa, la proprietà rilevata automaticamente rimanga rimossa durante tutte le modifiche successive e non venga nuovamente visualizzata a meno che l’utente non la aggiunga esplicitamente. | TGT-54182 |
| Proprietà | **Non aggiungere proprietà rilevate automaticamente se sono già state rimosse**<br> Questa correzione assicura che, una volta che un utente rimuove manualmente una proprietà rilevata automaticamente da un&#39;attività, il sistema non la reintroduca più durante la navigazione successiva all&#39;interno dell&#39;editor attività. In precedenza, se un utente deselezionava una proprietà rilevata automaticamente, passava al passaggio [!UICONTROL Targeting] e poi ritornava a [!UICONTROL Esperienze], l&#39;editor ripopolava la proprietà rimossa in base all&#39;elenco rilevato automaticamente archiviato nella sezione di stato dell&#39;Editor attività. La logica aggiornata ora confronta le proprietà rilevate automaticamente con le proprietà correnti nella sezione ~ActivityState~ e impedisce la reaggiunta di eventuali proprietà rilevate automaticamente già rimosse dall&#39;utente. Questo determina un comportamento coerente tra i passaggi e rispetta le intenzioni dell’utente. | TGT-54181 |
| Proprietà | **Aggiungi testo rilevato automaticamente nell&#39;elenco delle proprietà**<br> Questo miglioramento aggiorna l&#39;[!UICONTROL elenco delle proprietà] per etichettare chiaramente qualsiasi proprietà rilevata automaticamente dal sistema. Quando una proprietà rilevata automaticamente è presente anche nell&#39;[!UICONTROL Elenco proprietà] visibile all&#39;utente, ora viene visualizzato il testo &quot;(Rilevato automaticamente)&quot; accanto al nome, utilizzando il valore archiviato nello stato ~ActivityEditorSlice~. In questo modo viene rispecchiato il comportamento dell’interfaccia utente legacy e gli utenti possono distinguere facilmente tra le proprietà selezionate manualmente e quelle identificate automaticamente. | TGT-54120 |
| Proprietà | **Aggiungi [!UICONTROL Proprietà] rilevate automaticamente allo stato**<br> Questo aggiornamento garantisce che lo stato ~ActivityEditorSlice.ExperienceEditor~ mantenga costantemente un elenco aggiornato di tutti gli ID di proprietà rilevati automaticamente passati dall&#39;editor Web alla scheda [!UICONTROL Esperienze] dell&#39;attività. Ogni volta che l&#39;utente passa alla scheda [!UICONTROL Esperienze], lo stato viene aggiornato con le nuove proprietà rilevate, evitando duplicati, garantendo un tracciamento accurato e un comportamento downstream affidabile. | TGT-54119 |
| Consigli | Il menu a discesa **[!UICONTROL Ambiente] mostra solo 100 risultati**<br> Questa correzione risolve un limite per cui i clienti con più di 100 ambienti potevano visualizzare solo le prime 100 voci nel menu a discesa [!UICONTROL Ambiente] all&#39;interno di [!UICONTROL Consigli]. La query GraphQL sottostante (~getEnvironmentsV2~) è stata impaginata con una dimensione di pagina hardcoded pari a 100, causando la visualizzazione nell&#39;interfaccia utente di un elenco parziale anche quando erano disponibili pagine aggiuntive. Per i clienti che hanno più di 100 ambienti, questo problema causava opzioni mancanti e un’esperienza di selezione incompleta. L’aggiornamento aumenta il limite in modo che tutti gli ambienti vengano restituiti e visualizzati, garantendo la visibilità completa indipendentemente dal conteggio degli ambienti. | TGT-53903 |
| Rapporti | **È stato risolto un problema a causa del quale la freccia [!UICONTROL Rapporti] non indicava chiaramente le colonne espandibili**<br>&#x200B;È stato risolto un problema a causa del quale la tabella di reporting non mostrava chiaramente che era possibile espandere colonne aggiuntive nell&#39;interfaccia utente aggiornata. È stata aggiunta una descrizione comando che scompare alla freccia [!UICONTROL Rapporti] vicino alle intestazioni di colonna per aiutare i clienti a comprendere che sono disponibili più colonne. | TGT-53479 |
| Viste | **Impossibile eliminare le modifiche applicate alle visualizzazioni**<br> Questa correzione risolve un problema che impediva agli utenti di eliminare le modifiche all&#39;interno di un&#39;attività, a meno che la modifica non fosse stata riapplicata ad altre visualizzazioni. Durante la modifica di un’attività (ad esempio, 302467 ID attività), i tentativi di eliminazione di qualsiasi modifica non hanno avuto alcun effetto, impedendo agli utenti di rimuovere le modifiche indesiderate. Tuttavia, una volta riapplicata una modifica utilizzando &quot;Applica a più visualizzazioni&quot; e assegnata a un evento `Page Load`, l&#39;eliminazione ha improvvisamente funzionato come previsto. | TGT-54088 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | Il nome del **[!UICONTROL frammento di esperienza] è stato troncato nella nuova interfaccia utente del Compositore esperienza visivo**<br> | TGT-54312 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **Impossibile utilizzare [!UICONTROL Impostazioni avanzate] per la metrica [!UICONTROL Ricavi]**<br> Questa correzione risolve un problema che causava un errore 403 &quot;Accesso negato&quot; durante la configurazione delle [!UICONTROL Impostazioni avanzate] per la metrica [!UICONTROL Ricavi] in [!UICONTROL Obiettivi e impostazioni]. Il problema si verificava quando si aggiungeva una condizione di dipendenza associata all’obiettivo principale; il backend richiedeva erroneamente il privilegio dell’editor anche per gli utenti che disponevano già di autorizzazioni sufficienti per creare e modificare le attività. Di conseguenza, il salvataggio dell’attività non è riuscito nonostante la configurazione valida. L’aggiornamento corregge il controllo delle autorizzazioni in modo che gli utenti con l’accesso appropriato possano aggiungere correttamente le dipendenze della metrica Ricavi senza attivare un errore di risorsa proibita. | TGT-54092 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **È stato risolto un problema a causa del quale il pulsante Aggiungi non veniva applicato alle immagini selezionate**<br>&#x200B;È stato risolto un problema che impediva ai clienti di aggiungere determinate immagini durante la selezione o l&#39;aggiornamento di un&#39;immagine nel processo di creazione attività. Quando i clienti hanno cercato risorse specifiche, ad esempio immagini restituite durante la ricerca di &quot;ipp&quot;, facendo clic sul pulsante [!UICONTROL Aggiungi] non è stata applicata l&#39;immagine selezionata e non è stata creata alcuna modifica. La selezione di altre immagini, ad esempio `Homepage-banner-1-moz.jpg`, ha continuato a funzionare come previsto. Questo aggiornamento garantisce che tutte le immagini valide possano essere applicate in modo coerente nell’interfaccia utente aggiornata. | TGT-53610 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **È stato risolto un problema che causava la reimpostazione della configurazione della metrica obiettivo a causa dell&#39;eliminazione di una condizione URL**<br>&#x200B;È stato risolto un problema che causava la reimpostazione dell&#39;intera configurazione nell&#39;interfaccia utente aggiornata a causa della rimozione di una condizione URL singolo nella metrica [!UICONTROL Obiettivo]. Quando i clienti hanno tentato di eliminare una condizione URL salvata in [!UICONTROL Conversione] > [!UICONTROL Visualizzazione di una pagina], il tipo di obiettivo è passato in modo imprevisto a [!UICONTROL Visualizzazione di una mbox] e tutte le impostazioni configurate in precedenza sono state rimosse. Questo aggiornamento assicura che solo la condizione URL selezionata venga eliminata e che tutte le impostazioni obiettivo rimanenti rimangano intatte. | TGT-53271 |
| [!UICONTROL Compositore esperienza visivo] (VEC) | **È stato risolto un problema che impediva la ricerca nelle sottocartelle**<br>&#x200B;È stato risolto un problema che impediva alla ricerca di offerte di restituire i risultati dalle sottocartelle nell&#39;interfaccia utente aggiornata. I clienti potevano trovare un’offerta solo se passavano manualmente alla cartella in cui era memorizzata, rendendo il comportamento di ricerca incoerente con le funzionalità API. La funzione di ricerca ora supporta la ricerca ricorsiva nelle cartelle, in modo che i clienti possano individuare le offerte senza dover aprire ogni cartella singolarmente. | TGT-51954 |
