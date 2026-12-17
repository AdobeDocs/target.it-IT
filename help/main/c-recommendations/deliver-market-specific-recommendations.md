---
keywords: recommendations;market;multi-market;region;regional;environment;collection;item attribute;profile attribute;backup
description: Scopri come mostrare ai visitatori consigli corrispondenti al loro mercato in Consigli di Adobe Target.
title: Fornire raccomandazioni specifiche per il mercato
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=it#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
hide: hide-from-toc
feature: Recommendations
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 9278d86974eaa7ae441b4a2f8da62d22f93f1e39
workflow-type: tm+mt
source-wordcount: '2425'
ht-degree: 0%
---
# Fornire raccomandazioni specifiche per il mercato

Le aziende che vendono in diversi paesi o regioni spesso hanno bisogno di ogni mercato per vedere i propri prodotti, classificati in base a ciò che gli acquirenti in quel mercato effettivamente vedono e acquistano. Senza configurazioni aggiuntive, [!DNL Adobe Target Recommendations] crea un pool di candidati per l&#39;intero catalogo, in modo che un visitatore possa ricevere un prodotto non venduto localmente o uno slot vuoto quando il catalogo locale è piccolo.

È possibile risolvere il problema con le funzionalità esistenti di [!DNL Recommendations]. Questa pagina ti aiuta a decidere quale approccio si adatta al tuo catalogo e ai tuoi siti, quindi spiega come configurarlo e come gestire i mercati con pochi dati.

## Prima di iniziare

* Il tuo account include [!DNL Target Premium], che fornisce **[!UICONTROL attività Consigli]**.
* L’implementazione può individuare il mercato in cui un visitatore fa acquisti. Basalo sulla vetrina o sull’area di spedizione selezionata dal visitatore, anziché sulla posizione fisica.
* Le impostazioni di catalogo, parametri di richiesta, attributi di profilo e attività utilizzano gli stessi valori di mercato. Gli esempi in questa pagina utilizzano `UK` e `FR` e i nomi degli attributi sono illustrativi.

Per i requisiti generali di implementazione, consulta [Pianificare e implementare Recommendations](/help/main/c-recommendations/plan-implement.md).

## Decidere quale approccio utilizzare

Un’esperienza specifica per il mercato risponde a due diverse domande:

* L’idoneità determina i prodotti che un visitatore può ricevere.

* La classificazione determina quale di questi prodotti viene visualizzato per primo e quale comportamento determina tale ordine.

Ogni approccio di seguito risponde a uno o a entrambi.

| Se la tua situazione è... | Utilizzo | Controlla |
|---|---|---|
| I prodotti hanno un attributo che dà un nome al loro mercato, e si desidera prodotti popolari da quel mercato | [Popolarità per attributo elemento](#item-attribute) | Classificazione all’interno di un gruppo di prodotti |
| Ogni mercato ha i propri domini, ad esempio `example.co.uk` e `example.fr` | [Ambienti separati](#environments) | Idoneità e classificazione, perché ogni ambiente calcola i propri risultati |
| Solo alcuni prodotti sono venduti in un dato mercato e puoi indirizzarli ai visitatori di tale mercato | [Raccolte con pubblico](#collections) | Solo idoneità |
| Desideri prodotti che siano popolari tra gli acquirenti di un mercato, ovunque provengano i prodotti | [Popolarità per attributo di profilo](#profile-attribute) | Classificazione per mercato acquirente |

I due approcci di popolarità differiscono in ciò che raggruppano. Supponiamo che un prodotto venga venduto sia nel Regno Unito che in Francia e che gli acquirenti francesi lo acquistino molto più spesso. **[!UICONTROL Popolarità per attributo di elemento]** richiede quali prodotti nel gruppo di prodotti del Regno Unito sono popolari in generale e il comportamento francese conta ancora. **[!UICONTROL Popolarità per attributo di profilo]** richiede quali prodotti sono popolari tra gli acquirenti britannici, quindi conta solo il comportamento britannico. Una raccolta non modifica mai la classificazione. Rimuove solo prodotti che il mercato non deve vedere.

Puoi combinare diversi approcci. Ad esempio, utilizza **[!UICONTROL Popolarità per attributo di profilo]** per la classificazione e una raccolta per l&#39;idoneità, in modo che gli acquirenti possano vedere i prodotti più diffusi sul mercato e disponibili.

Gli approcci basati su attributi si applicano solo ai criteri **[!UICONTROL Più visualizzati]** e **[!UICONTROL Più venduti]**. Non rendono altri algoritmi consapevoli del mercato.

## Opzione 1: Utilizzare la popolarità per attributo articolo {#item-attribute}

Scegli questo approccio quando ogni prodotto ha un attributo che nomina il proprio mercato o la propria area geografica e desideri i prodotti più visualizzati o più venduti del mercato del visitatore.

Questo approccio utilizza:

Attributo dell&#39;articolo di catalogo che rappresenta il mercato dell&#39;articolo.
Un attributo del profilo del visitatore che rappresenta il mercato selezionato del visitatore.

1. Compilare l&#39;attributo market sugli articoli del catalogo.

1. Popola un attributo di profilo visitatore con il mercato, utilizzando gli stessi valori del catalogo.

1. Accedi al menu **[!UICONTROL Consigli]** > **[!UICONTROL Criteri]** e seleziona **[!UICONTROL Crea criteri]**.

   ![](assets/uc-reco-3.png)

1. Scegli **[!UICONTROL Basato su popolarità]** come **[!UICONTROL Tipo di algoritmo]**.

1. Dal menu a discesa **[!UICONTROL Algoritmo]**, seleziona **[!UICONTROL Attributo articoli più visualizzati]** o **[!UICONTROL Attributo articoli più venduti]**.

   ![](assets/uc-reco-4.png)

1. Select il mercato **[!UICONTROL Attributo articolo]** e l&#39;attributo profilo **[!UICONTROL da abbinare]**, quindi completare le impostazioni rimanenti.

   Vedi [Creare i criteri](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md).

1. Utilizza i criteri in un’attività e testa i visitatori con valori di mercato diversi.

Ad esempio, un elemento il cui attributo di mercato è `UK` viene valutato in base al valore del profilo visitatore `UK`. Convalidare i consigli risultanti anziché basarsi solo sui nomi degli attributi.

Considera questi punti:

* L’impostazione si applica solo ai criteri basati sulla popolarità elencati sopra. Gli altri algoritmi rimangono globali.

* I due attributi svolgono parti diverse: l’attributo dell’elemento etichetta il prodotto e l’attributo del profilo fornisce il valore che l’etichetta deve corrispondere.

* Il raggruppamento segue il mercato del prodotto, non quello dell&#39;acquirente che lo ha visualizzato o acquistato. Per classificare in base al comportamento degli acquirenti in un mercato, utilizza invece [popolarità per attributo di profilo](#profile-attribute).

* Conferma con il tuo team di implementazione come vengono memorizzati e abbinati i prodotti che appartengono a diversi mercati.

* Effettua il test di visitatori ed elementi che hanno un valore di mercato mancante o imprevisto e decide cosa devono ricevere.

* La classificazione copre l’intervallo di lookback impostato e l’origine dati determina la frequenza con cui viene aggiornata. Il nuovo comportamento richiede quindi un po’ di tempo per modificare l’elenco.

Per ulteriori informazioni su questo tipo di criteri, vedere [Basare il consiglio su una chiave consiglio](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md).

## Opzione 2: utilizzare ambienti separati {#environments}

Un [ambiente](/help/main/administrating-target/environments.md) è un gruppo denominato di host all&#39;interno del tuo account [!DNL Target]. Non è un account separato e non copia le attività o i tipi di pubblico. Ogni algoritmo calcola i propri consigli separatamente per ogni ambiente, il che rende questa la forma di separazione più forte. Inoltre, aggiunge la massima manutenzione, in quanto ogni mercato ha bisogno della propria mappatura host, degli aggiornamenti del catalogo e della convalida.

Questo approccio non è adatto quando i mercati condividono un host e differiscono solo per il percorso URL o per una scelta del visitatore.

Per configurarlo:

1. Mappa ogni host di mercato su un ambiente, inclusi gli host di sviluppo e di staging.

1. Accedi al menu **[!UICONTROL Amministrazione]** > **[!UICONTROL Ambienti]** e seleziona **[!UICONTROL Aggiungi ambiente]**.

   Per gli host rivolti al cliente, seleziona **[!UICONTROL Attività attive]** come **[!UICONTROL Modalità attività]**.

   ![](assets/uc-reco-1.png)

1. Quindi, assegna gli host in **[!UICONTROL Amministrazione]** > **[!UICONTROL Host]**. Vedi [Host](/help/main/administrating-target/hosts.md).

1. Decidi in che modo gli elementi raggiungono ogni ambiente. I nuovi elementi sono disponibili in tutti i gruppi di host, a meno che non si specifichi un ID ambiente al momento della creazione o dell’aggiornamento, pertanto è necessario collaborare con il team di implementazione per configurare l’acquisizione specifica per il mercato.

1. Accedi a **[!UICONTROL Recommendations]** > **[!UICONTROL Ricerca nel catalogo]**, seleziona un ambiente e verifica che contenga gli elementi previsti. Vedi [Ricerca nel catalogo](/help/main/c-recommendations/c-products/catalog-search.md).

   ![](assets/uc-reco-2.png)

1. Configura i criteri, le raccolte e il targeting delle attività per ogni mercato. L’appartenenza a un ambiente non sostituisce le regole di qualificazione dell’attività.

1. Richiedere raccomandazioni al vero host di ciascun mercato e confermare che la richiesta sia risolta nell’ambiente previsto.

Considera questi punti:

* L&#39;assegnazione host non è un&#39;assegnazione elemento. Gli elementi esistenti rimangono dove sono e nessun elemento diventa esclusivo per un ambiente a causa degli host assegnati.

* Il gruppo di host predefinito imposta solo l&#39;ambiente visualizzato in anteprima da **[!UICONTROL Ricerca nel catalogo]**. Una richiesta di consegna utilizza ancora l’ambiente dell’host che l’ha inviata, pertanto l’anteprima non conferma cosa ricevono i visitatori.

* Lo spostamento di un host esistente in un gruppo host diverso forza la ricostruzione dei database di prodotti e consigli. Pianifica la modifica con il team di implementazione prima di implementarla.

* Se il sito seleziona l’ambiente con un ID nella chiamata API di consegna anziché nell’host, convalida tale routing autonomamente.

Per informazioni sul comportamento del catalogo e dell&#39;anteprima, vedere [Configurare le impostazioni per Recommendations](https://experienceleague.adobe.com/it/docs/target-dev/developer/recommendations#configure-recommendations-settings).

## Opzione 3: utilizzare le raccolte con i tipi di pubblico {#collections}

Scegli questo approccio quando il catalogo identifica già il mercato di ciascun prodotto e puoi riconoscere i visitatori di ciascun mercato. Il pubblico seleziona chi riceve l’esperienza. La [raccolta](/help/main/c-recommendations/c-products/collections.md) seleziona i prodotti idonei.

1. Identifica l’attributo di catalogo che contrassegna un prodotto come disponibile in un mercato e confronta la regola con articoli di catalogo reali.

1. Accedi al menu **[!UICONTROL Consigli]** > **[!UICONTROL Raccolte]** e fai clic su **[!UICONTROL Crea raccolta]**.

1. Quindi, crea una raccolta le cui condizioni selezionano i prodotti del mercato.

1. Visualizzalo in anteprima nell’ambiente giusto e conferma che i prodotti di altri mercati sono assenti.

1. Nell&#39;attività **[!UICONTROL Consigli]**, imposta il pubblico sui visitatori del mercato e seleziona la raccolta nelle opzioni dell&#39;attività. Consulta [Creare un&#39;attività Consigli](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md).

1. Aggiungi le regole di inclusione e le impostazioni di backup richieste dalle regole di disponibilità.

1. Esegui il test con un visitatore che appartiene al pubblico e uno che non lo fa.

Considera questi punti:

* Una raccolta agisce sugli elementi restituiti dai criteri. La classificazione stessa rimane globale, quindi una raccolta può nascondere i prodotti da altri mercati ma non può fare in modo che la classificazione rifletta solo il comportamento locale.

* I filtri possono lasciare un numero di elementi inferiore a quello necessario per la progettazione. Pianifica il comportamento del backup e del contenuto predefinito per tale caso.

* Anche la chiave **[!UICONTROL Articoli visualizzati di recente]** rispetta la raccolta selezionata, pertanto ad essa si applica la stessa raccolta di mercato. Includi questa chiave nei test.

* Una raccolta viene aggiornata ogni volta che vengono eseguiti i relativi criteri, in modo che un prodotto che cambia disponibilità rimanga visibile o nascosto fino all’esecuzione successiva. Confrontare il ritardo con la frequenza con cui cambia la disponibilità del mercato.

* Rivedi le regole di raccolta ogni volta che cambia il catalogo o la copertura di mercato. Per i prodotti venduti in diversi mercati, controlla in che modo l’attributo memorizza più di un valore prima di dipendere da una regola che prevede un singolo valore.

## Opzione 4: utilizzare la popolarità per attributo di profilo {#profile-attribute}

Scegli questo approccio quando desideri che gli elenchi di popolarità siano raggruppati per una caratteristica del visitatore, ad esempio il mercato in cui il visitatore fa shopping.

Si basa sui criteri **[!UICONTROL Più visualizzati per attributo profilo]** e **[!UICONTROL Più venduti per attributo profilo]**. [!DNL Target] classifica i prodotti separatamente per ogni valore dell&#39;attributo di profilo. Al momento della consegna, restituisce l’elenco che corrisponde al valore memorizzato per il visitatore.

1. Crea e attiva uno script di profilo che acquisisce il mercato. Il nome dello script deve iniziare con `recsAttribute`, ad esempio `recsAttributeRegion`, e [!DNL Target] memorizza il risultato come `user.recsAttributeRegion`. Il valore può provenire da un parametro di richiesta, un cookie o qualsiasi altra origine che lo script può leggere. Restituisce valori coerenti.

1. Se il valore proviene da un parametro di richiesta, adattare l&#39;esempio di script in [Algoritmi di attributi di profilo](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md#profile-attribute-algorithms).

1. Accedi al menu **[!UICONTROL Consigli]** > **[!UICONTROL Criteri]** e seleziona **[!UICONTROL Crea criteri]**.

   ![](assets/uc-reco-3.png)

1. Scegli **[!UICONTROL Basato su popolarità]** come **[!UICONTROL Tipo di algoritmo]**.

1. Dal menu a discesa **[!UICONTROL Algoritmo]**, seleziona **[!UICONTROL Più visualizzati per attributo profilo]** o **[!UICONTROL Più venduti per attributo profilo]**.

   ![](assets/uc-reco-4.png)

1. Select l’attributo dall’elenco. L&#39;etichetta non mostra il prefisso `recsAttribute`.

1. Imposta l’origine dati e l’intervallo di lookback, aggiungi una raccolta o regole di inclusione per l’idoneità del prodotto e configura il comportamento di backup.

1. Verifica ogni valore di mercato supportato, i visitatori che cambiano mercato e i visitatori senza valore di mercato.

Considera questi punti:

* Un elenco che riflette gli acquirenti di un mercato non dimostra che ogni prodotto è venduto lì, quindi abbinalo alle regole di idoneità come una raccolta.

* I criteri accettano solo gli attributi forniti da uno script di profilo nella regola di denominazione `recsAttribute`. Un attributo di profilo esistente, incluso quello di Adobe Experience Platform, è disponibile solo dopo la creazione dello script.

* Prima di rinominare o copiare uno script di profilo di produzione, controlla quali attività e dati di profilo memorizzati dipendono da esso.

* Un mercato con poco traffico o un comportamento poco rilevante può restituire meno elementi rispetto alle esigenze di progettazione. Imposta il comportamento di fallback e testalo, invece di aspettarti un elenco completo dall’inizio.

## Gestire i valori di mercato mancanti nelle regole di idoneità

Se utilizzi le regole di inclusione dinamica per applicare la disponibilità del mercato, configura esplicitamente il comportamento per i valori vuoti. **[!UICONTROL Corrispondenza attributo profilo]** e **[!UICONTROL Corrispondenza parametro]** sono impostati per impostazione predefinita su **[!UICONTROL Ignora questa regola di filtro]** quando il valore corrispondente è vuoto.

Per una restrizione di mercato obbligatoria, scegliere un&#39;alternativa intenzionale, ad esempio **[!UICONTROL Non mostrare alcun risultato per questo criterio]** o **[!UICONTROL Utilizza un valore statico]** che rappresenta un mercato di fallback approvato. Verifica anche il comportamento del backup e del contenuto predefinito. Un valore di mercato mancante non deve eliminare in modo invisibile all’utente una restrizione di ammissibilità.

Consulta [Utilizzare regole di inclusione dinamiche e statiche](/help/main/c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md).

## Configurare il comportamento di fallback per i mercati sparsi

Un mercato può avere troppo poco contenuto idoneo o dati comportamentali per riempire la progettazione. Decidi cosa devono vedere i visitatori in questa situazione.

### Raccomandazioni per il backup

La funzione di backup integrato utilizza i prodotti visualizzati in alto provenienti dall&#39;intero sito. I consigli di backup non sono quindi raggruppati per mercato nel modo in cui può essere utilizzato l’algoritmo principale.

Per mantenere i backup appropriati per un mercato, attenersi alle seguenti procedure:

* Utilizza la raccolta di mercato, se supportata. I consigli di backup utilizzano la raccolta selezionata per l’attività.
* Select **[!UICONTROL Applica regole di inclusione ai consigli di backup]** quando tali regole impongono l&#39;idoneità al mercato.
* Mantenere attive le esclusioni globali pertinenti.
* Verificare quali prodotti vengono effettivamente visualizzati come backup per ogni mercato. I backup non devono allentare una restrizione di mercato richiesta solo per riempire più slot.

Se le regole di idoneità lasciano troppi pochi elementi di backup, la progettazione può ancora essere sottoutilizzata o tornare al contenuto predefinito. Il contenuto di backup non garantisce un set di risultati completo.

### Rendering parziale e contenuto predefinito

La tabella seguente mostra il risultato di ogni combinazione delle opzioni **[!UICONTROL Rendering design parziale]** e **[!UICONTROL Mostra contenuto backup]**.

| [!UICONTROL Rendering design parziale] | [!UICONTROL Mostra contenuto backup] | Risultato |
|---|---|---|
| Disabilitato | Disabilitato | Se i consigli principali non possono riempire la progettazione, viene visualizzato il contenuto predefinito. |
| Abilitato | Disabilitato | La progettazione viene riprodotta con i consigli disponibili e può contenere spazi vuoti. |
| Abilitato | Abilitato | Se possibile, i backup riempiono gli slot rimanenti. Se le regole di inclusione lasciano troppi pochi backup, la progettazione viene parzialmente riprodotta. Se non ci sono consigli primari e le regole di inclusione non lasciano backup, viene visualizzato il contenuto predefinito. |
| Disabilitato | Abilitato | Se possibile, i backup riempiono gli slot rimanenti. Se le regole di inclusione lasciano troppi pochi backup per riempire la progettazione, viene invece visualizzato il contenuto predefinito. |

Scegli una progettazione che tolleri i risultati parziali o fornisca contenuto predefinito per il mercato. Consulta [Creare criteri](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md#content) e [Utilizzare un consiglio di backup](/help/main/c-recommendations/c-algorithms/backup-recs.md).

## Esegui il test prima dell’avvio

Prova l’esperienza completa anziché solo il pubblico o la regola del catalogo.

Per ogni mercato, confermare quanto segue:

* Un visitatore riceve l’esperienza prevista e solo i prodotti idonei.
* Un visitatore che cambia mercato riceve i risultati del nuovo mercato.
* Un visitatore con un mercato mancante o non riconosciuto riceve un fallback previsto e nessun prodotto dal mercato sbagliato.
* Un prodotto che appartiene a diversi mercati corrisponde a come previsto.
* Un mercato con pochi dati o un piccolo catalogo si comporta come configurato per backup, rendering parziale e contenuti predefiniti.
* I backup rimangono idonei per il mercato quando i criteri principali restituiscono un numero insufficiente di elementi.
* Una modifica nella disponibilità del prodotto raggiunge i consigli secondo la pianificazione necessaria.
* Per gli ambienti, il gruppo di host della richiesta e l’ambiente selezionato per l’anteprima sono entrambi corretti.

Se un set di risultati è vuoto o inferiore a quanto previsto, controlla il valore di mercato nella richiesta o nel profilo, gli attributi del catalogo, l’ambiente selezionato, l’appartenenza alla raccolta, le regole di inclusione, i dati comportamentali e le impostazioni di backup. Se nessuno di questi approcci si adatta alla tua situazione, contatta il team del tuo account di Adobe o il team di implementazione.
