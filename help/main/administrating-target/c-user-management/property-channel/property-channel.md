---
keywords: aree di lavoro;gestire proprietà;autorizzazioni;configurazione prodotto;profilo prodotto;ruoli;progetto;osservatore;editor;approvatore;publisher
description: Scopri come creare aree di lavoro separate (profili di prodotto) e quindi assegnare agli utenti ruoli e autorizzazioni diversi per singole pagine, proprietà o siti web.
title: Autorizzazioni per gli utenti Enterprise
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=it#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 838abe87-dba7-4274-97b4-31a7905846dc
TQID: https://experienceleague.adobe.com/-BGfedOu33CmhLMoKT543SebVtnp-H3DiWhmwO9OkCw
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
  - id: e22d67ea-317b-44f8-abd1-52e07f636ca8
    internal-label: Reporting
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '2994'
ht-degree: 21%
---
# Autorizzazioni per gli utenti Enterprise {#enterprise-permissions}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come funzionano le autorizzazioni per gli utenti aziendali in [!DNL Target Premium]: termini, modello di autorizzazioni, scenari di esempio, avvertenze e risposte alle domande comuni.

>[!ENDSHADEBOX]

>[!NOTE]
>
>La funzionalità **[!UICONTROL Proprietà e autorizzazioni]** è disponibile come parte della soluzione [!DNL Target] Premium. Non sono disponibili in [!DNL Target] Standard senza una licenza [!DNL Target] Premium.
>
>L&#39;implementazione [!DNL Target] può utilizzare qualsiasi versione di at.js o [!DNL Adobe Experience Platform Web SDK].

Le autorizzazioni per gli utenti Enterprise rappresentano un mezzo per amministrare formalmente l&#39;accesso degli utenti a [!DNL Adobe Target] a livello aziendale. Aggiungere utenti a [!DNL Target], assegnare le autorizzazioni in base ai ruoli e creare aree di lavoro per i team in base a reparti, posizioni globali, canali e altri raggruppamenti logici. Agli utenti possono essere assegnati i ruoli di **[!UICONTROL Osservatore]**, **[!UICONTROL Editor]**, **[!UICONTROL Approvatore]** o **[!UICONTROL Editore]**.

{{permissions-update}}

I clienti [!DNL Target Premium] seguono le istruzioni contenute in questo articolo e in [Configurare le autorizzazioni Enterprise](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md). Per sapere quale licenza si applica all&#39;organizzazione, vedere [Gestione utenti](/help/main/administrating-target/c-user-management/c-user-management/user-management.md).

>[!IMPORTANT]
>
>Leggi la sezione [Avvertenze](#caveats) prima di procedere con le autorizzazioni Enterprise.

## Termini e definizioni {#terms}

I termini seguenti vengono utilizzati in questo articolo e potrebbero essere nuovi per gli utenti che desiderano utilizzare la funzionalità Proprietà e autorizzazioni in [!DNL Target] Premium.

| Termine | Definizione |
|---|---|
| Proprietà | Le proprietà sono simili per natura alle proprietà all&#39;interno di [!DNL Adobe Experience Platform] in quanto utilizzano uno snippet di codice univoco per differenziarle. Una proprietà web è una libreria di regole e un codice di incorporamento e può essere qualsiasi raggruppamento di uno o più domini e sottodomini.<br><br>Le proprietà vengono abilitate aggiungendo una coppia nome/valore specifica come parametro con qualsiasi chiamata (chiamata Target, chiamata API e così via) a [!DNL Target]. Le proprietà appartengono a canali specifici (web, mobile, email o API/altro). |
| Area di lavoro (profilo prodotto) | Un’area di lavoro consente a un’azienda di assegnare un gruppo specifico di utenti a un insieme specifico di proprietà. Un’area di lavoro è simile per vari aspetti a una suite di rapporti di [!DNL Adobe Analytics]. Le aree di lavoro sono note come **[!UICONTROL Profili di prodotto]** in [!DNL Adobe Admin Console for Enterprise].<br><br>Gli utenti possono far parte di più aree di lavoro e possono anche avere ruoli diversi all&#39;interno di ogni area di lavoro. Gli utenti possono avere visualizzazioni diverse di [!DNL Adobe Target] spostandosi tra le aree di lavoro, in modo analogo a come [!DNL Analytics] utenti hanno visualizzazioni diverse di [!DNL Analytics] spostandosi tra le suite di rapporti. Le aree di lavoro possono includere tipi di pubblico, offerte di codice e attività completamente diversi.<br><br>Tutti i tipi di pubblico e le attività creati prima della migrazione al nuovo modello di autorizzazioni Enterprise sono raggruppati nel &quot;Workspace predefinito&quot;. Tutte le attività create tramite [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] e [!DNL Adobe Target Classic] fanno parte del &quot;Workspace predefinito&quot;. |
| Area di lavoro predefinita | Tutte le aree di lavoro esistenti (profili prodotto) in [!DNL Admin Console] vengono unite in un&#39;unica area di lavoro denominata &quot;Default Workspace&quot; durante la migrazione di un&#39;organizzazione al nuovo modello di autorizzazioni Enterprise. Tutti i ruoli utente e l&#39;accesso a tutte le funzionalità [!DNL Target] rimangono invariati rispetto a prima della migrazione. |
| Gruppi di utenti | È possibile creare gruppi di utenti, ad esempio sviluppatori, analisti, addetti al marketing e dirigenti, e assegnare privilegi a più prodotti Adobe e aree di lavoro. Assegnare a un nuovo membro del team tutti i privilegi appropriati tra i diversi prodotti Adobe è facile come aggiungere il membro del team a un gruppo di utenti specifico. |
| Ruoli e autorizzazioni | I ruoli e le autorizzazioni determinano i livelli di accesso che gli utenti devono creare e gestire le attività nell&#39;implementazione [!DNL Target]. I ruoli sono descritti nella tabella seguente. |
| Canale | Il canale si riferisce al tipo di contenuto in cui vengono consegnate le attività [!DNL Target]: pagine Web, app mobili, messaggi e-mail e così via. Un’attività viene creata nell’area di lavoro attualmente selezionata e la prima finestra di dialogo offre opzioni di selezione del canale per scegliere il canale desiderato per l’attività: Web, App mobile, E-mail o Altro/API. |

>[!IMPORTANT]
>
>Non eliminare l’area di lavoro predefinita.

In [!DNL Target] i ruoli includono:

| Ruolo | Descrizione |
|---|---|
| **[!UICONTROL Approvatore]** | Può creare, modificare, attivare o interrompere le attività. |
| **[!UICONTROL Editor]** | Può creare e modificare le attività prima che siano in diretta, ma non può approvare l’avvio di un’attività. |
| **[!UICONTROL Osservatore]** | Può visualizzare le attività, ma non può crearle o modificarle. |
| **[!UICONTROL Editore]** | Simile al ruolo **[!UICONTROL Osservatore]** (può visualizzare le attività, ma non può crearle o modificarle). Tuttavia, il ruolo **[!UICONTROL Editore]** dispone dell&#39;autorizzazione aggiuntiva per attivare le attività. |

## Panoramica sulle autorizzazioni {#permissions-overview}

Le informazioni seguenti spiegano il modo in cui le autorizzazioni sono state applicate in precedenza in [!DNL Target] e come vengono applicate con la funzionalità **[!UICONTROL Proprietà]** e **[!UICONTROL Autorizzazioni]**.

Il modello [!DNL Target] **[!UICONTROL Autorizzazioni]** dispone dei seguenti ruoli di autorizzazione: osservatore, editor e approvatore. Il ruolo Osservatore non viene mostrato nelle illustrazioni di questo articolo.

![autorizzazioni_1 immagine](assets/permissions_1.png)

Ogni ruolo dispone di diversi livelli di autorizzazioni, come descritto in [Termini e definizioni](#terms).

### Precedentemente {#permissions-previous}

Il ruolo di ogni utente applicato a ogni pagina, proprietà o sito dell&#39;account che include [!DNL Target] tag, come illustrato di seguito:

![autorizzazioni_2 immagine](assets/permissions_2.png)

### Ora {#permissions-now}

La nuova funzionalità **[!UICONTROL Autorizzazioni]** consente la creazione di progetti diversi (denominati &quot;profili di prodotto&quot; in [!DNL Adobe Admin Console for Enterprise]). I progetti consentono di assegnare a un singolo utente diverse autorizzazioni che ne determinano i diritti di accesso per ciascun progetto. Questi progetti distinti possono essere paragonati al modo in cui le suite di rapporti funzionano in [!DNL Adobe Analytics]. In ogni progetto possono essere inclusi utenti specifici con ruoli specifici applicabili a un insieme di proprietà. Il risultato è che i clienti possono limitare l’accesso alla visualizzazione, alla modifica e all’approvazione dei propri utenti in base all’area geografica, all’ambiente (dev/stage/prod), al canale o ad altri criteri personalizzati, come illustrato di seguito:

![immagine autorizzazioni](assets/permissions.png)

Ad esempio, un utente specifico potrebbe avere accesso “approvato” ai siti Web americani, ma solo un accesso di “visualizzazione” sull&#39;applicazione mobile europea. Lo stesso utente potrebbe non avere alcun accesso neppure per visualizzare le attività offerte sulle proprietà Web e mobile nella regione APAC.

Il nuovo modello [!DNL Target] **[!UICONTROL Autorizzazioni]** ha gli stessi tre ruoli di autorizzazione (osservatore, editor e approvatore). Tuttavia, i ruoli di autorizzazione di un utente possono essere assegnati separatamente per singole pagine, proprietà o siti, come illustrato di seguito:

![autorizzazioni_3 immagine](assets/permissions_3.png)

In questo esempio, Jan dispone delle autorizzazioni da approvatore per la Homepage e il sito internet degli Stati Uniti e le autorizzazioni da osservatore per il sito francese.

Inoltre Jan non è in grado di visualizzare pagine, proprietà o siti di [!DNL Target] per i quali non dispone dell&#39;autorizzazione di visualizzazione, come illustrato di seguito:

![autorizzazioni_4 immagine](assets/permissions_4.png)

In questo esempio Jan non può visualizzare le pagine dei prodotti, il sito russo e il sito carriere.

## Scenari di utilizzo {#use-cases}

I seguenti casi d&#39;uso possono essere utili per comprendere come le proprietà, i progetti, i ruoli e le autorizzazioni possono aiutare a raggiungere gli obiettivi di marketing con [!DNL Target]:

### Organizzazione multinazionale

Un&#39;organizzazione multinazionale potrebbe disporre di un&#39;area di lavoro per le pagine Web, le proprietà o i siti europei e di un&#39;altra area di lavoro per le pagine Web, le proprietà o i siti americani. Dopo una riorganizzazione, utilizzando gli utenti tipo nelle illustrazioni precedenti, le aree di lavoro e le autorizzazioni potrebbero essere impostate in modo simile al seguente:

* **Gen:** Jan è il capo dell&#39;ottimizzazione nel centro di eccellenza per le pagine Web, le proprietà e i siti degli Stati Uniti della sua organizzazione. Probabilmente dispone dei diritti di amministratore di sistema in [!DNL Adobe Experience Cloud].

  Nel suo ruolo, ha le autorizzazioni di approvatore per la homepage degli Stati Uniti e il sito statunitense. Con l&#39;autorizzazione dell&#39;approvatore, può creare, modificare, attivare o interrompere le attività.

  Jan si consulta anche con il team di ottimizzazione in Francia e, pertanto, dispone dei permessi di osservatore per il sito France, che le consentono un accesso in sola lettura alle attività. Jan può visualizzare le attività, ma non può crearle o modificarle.

  Siccome Jan non ha un ruolo che richiede la sua visualizzazione delle pagine dei prodotti, del sito Russia, o del sito carriere, lei non può vedere le attività per quei siti.

* **Ernie:** Ernie è un Marketing Manager per l&#39;organizzazione ed è responsabile del marketing negli Stati Uniti.

  Siccome Ernie è entrato di recente nell&#39;organizzazione e non ha esperienza con [!DNL Target], dispone dei permessi editor per la homepage degli Stati Uniti, il sito degli Stati Uniti e le pagine dei prodotti. Con le autorizzazioni dell’editor, Ernie può creare e modificare le attività prima che siano live. Non può approvare l’avvio di un’attività. Un utente con l’autorizzazione Approvazione, come Jan, deve approvare l’attività prima che possa essere messa in produzione.

  Siccome Ernie non ha un ruolo che richiede la sua visualizzazione del sito Russia, del sito Francia, o del sito carriere, non può vedere le attività per quei siti.

* **Diana:** Diana è ora un&#39;analista per l&#39;organizzazione e le sono stati concessi i permessi di osservatore per la homepage degli Stati Uniti, il sito degli Stati Uniti, le pagine dei prodotti, il sito Russia e il sito di Francia, che le consentono un accesso in sola lettura alle attività. Diana può visualizzare le attività, ma non può crearle o modificarle.

  Poiché Diana non ha alcun ruolo che le richieda di vedere il sito carriere, non può vedere le attività per quel sito.

### Organizzazione multi-brand

Un’organizzazione multi-brand può avere un’area di lavoro separata per le pagine web, le proprietà o i siti di ogni marchio. Dopo una riorganizzazione, utilizzando gli utenti tipo nelle illustrazioni precedenti, i progetti e le autorizzazioni potrebbero essere impostati in modo simile ai seguenti:

* **Gen:** Jan è il capo dell&#39;ottimizzazione nel centro di eccellenza di un&#39;organizzazione sanitaria che opera nell&#39;ambito dei prodotti ospedalieri e dei prodotti di consumo. Probabilmente dispone dei diritti di amministratore di sistema in [!DNL Adobe Experience Cloud].

  Nel suo ruolo dispone delle autorizzazioni di approvatore per il sito ospedaliero. Con l&#39;autorizzazione dell&#39;approvatore, può creare, modificare, attivare o interrompere le attività.

  Jan consulta anche il team di ottimizzazione nello spazio dei prodotti di consumo e, pertanto, dispone dei permessi di osservatore per tale sito, che le consentono un accesso in sola lettura alle attività di. Jan può visualizzare le attività, ma non può crearle o modificarle.

* **Ernie:** Ernie è un Marketing Manager per l&#39;organizzazione ed è responsabile del nell&#39;ambito dei prodotti di consumo.

  Poiché Ernie è entrato di recente nell&#39;organizzazione e non ha esperienza con [!DNL Target], dispone dell&#39;autorizzazione Editor per il sito consumer. Con le autorizzazioni dell’editor, Ernie può creare e modificare le attività prima che siano live. Non può approvare l’avvio di un’attività. Un utente con autorizzazioni di approvazione per il sito consumatore, ma non Jan in questo scenario, deve approvare l’attività prima che possa essere messa in produzione.

  Siccome Ernie non ha un ruolo che richiede la sua visualizzazione del sito dell&#39;ospedale, non può vedere le attività per quel sito.

* **Diana:** Diana è ora un&#39;analista per l&#39;organizzazione e le sono stati concessi i permessi di osservatore per il sito dell&#39;ospedale e il sito consumatore, che le consentono un accesso in sola lettura alle attività. Diana può visualizzare le attività, ma non può crearle o modificarle.

## Punti di contatto dell&#39;interfaccia utente [!DNL Target] per proprietà e autorizzazioni {#touch-points}

La nuova funzionalità Autorizzazioni è visibile in varie posizioni nell&#39;interfaccia utente [!DNL Target]:

* **Elenco a discesa nell&#39;area di lavoro (profilo prodotto):** l&#39;elenco a discesa nell&#39;area di lavoro viene visualizzato nella parte superiore delle pagine **[!UICONTROL Attività]**, **[!UICONTROL Audience]** e **[!UICONTROL Offerte]**. Select l&#39;area di lavoro desiderata per filtrare l&#39;elenco in modo da visualizzare solo gli elementi in tale area di lavoro.
* **Creazione attività:** Un&#39;attività viene creata nell&#39;area di lavoro attualmente selezionata. La prima finestra di dialogo offre opzioni di selezione del canale per scegliere il canale desiderato per l’attività: web, app mobile, e-mail o altro/API.
* **Creazione del pubblico:** un pubblico viene creato nell&#39;area di lavoro attualmente selezionata.
* **Elenco tipi di pubblico:** È possibile spostare i tipi di pubblico tra aree di lavoro utilizzando l&#39;opzione **[!UICONTROL Altre azioni]** > [!DNL Move] nella pagina **[!UICONTROL Tipi di pubblico]**.
* **Creazione offerta:** Un&#39;offerta viene creata nell&#39;area di lavoro attualmente selezionata.
* **Pagina delle proprietà (Amministrazione > Proprietà):** Utilizzare la casella **[!UICONTROL Cerca]** per cercare nell&#39;elenco **[!UICONTROL Proprietà]**.

## Avvertenze {#caveats}

Quando si utilizzano o si configurano proprietà e autorizzazioni in [!DNL Target] Premium, tenere presente quanto segue.

**Aree di lavoro**

* **Importante:** non eliminare le aree di lavoro con le attività. Se un’area di lavoro con attività viene eliminata, contatta l’Assistenza clienti per recuperare tali attività.
* Gli utenti non possono spostare le risorse da un&#39;area di lavoro (profilo prodotto) a un&#39;altra. Copy, tuttavia, è supportato.
* Quando usi la vista Tutte le aree di lavoro:

  * Attività, tipi di pubblico e offerte sono visibili per tutte le aree di lavoro a cui l’utente ha i ruoli e le autorizzazioni appropriati per accedere.
  * Selezionando la visualizzazione **[!UICONTROL Tutte le aree di lavoro]**, viene aggiunta una colonna alle pagine Attività, Tipi di pubblico e Offerte. In questa colonna sono elencate l&#39;area di lavoro dell&#39;elemento e l&#39;autorizzazione utente associata all&#39;elemento (osservatore, editor o approvatore).
  * Quando crei un&#39;attività, un pubblico o un&#39;offerta nella vista Tutte le aree di lavoro, è necessario selezionare l&#39;area di lavoro in cui creare l&#39;elemento. È possibile selezionare solo le aree di lavoro per le quali l&#39;utente dispone dell&#39;autorizzazione Editor o Approvatore.
  * Quando si copia un&#39;attività, un pubblico o un&#39;offerta nella vista Tutte le aree di lavoro, è necessario selezionare l&#39;area di lavoro in cui copiare l&#39;elemento. È possibile selezionare solo le aree di lavoro per le quali l&#39;utente dispone dell&#39;autorizzazione Editor o Approvatore.

**Impostazioni di amministrazione**

* Qualsiasi impostazione nelle seguenti **[!UICONTROL Pagine di amministrazione]** può essere controllata da qualsiasi **[!UICONTROL Approvatore]** in qualsiasi area di lavoro: **[!UICONTROL Compositore esperienza visivo]**, **[!UICONTROL Generazione rapporti]**, **[!UICONTROL Configurazione Scene7]**, **[!UICONTROL Implementazione]**, **[!UICONTROL Proprietà]**, **[!UICONTROL Host]**, **[!UICONTROL Ambienti]**, **[!UICONTROL Token di risposta]** e **[!UICONTROL Utenti]**.

**Risorse nel modello di autorizzazioni Enterprise**

* Le attività, i tipi di pubblico e le offerte basate su codice creati in [!DNL Target Standard] o [!DNL Target Premium] sono disponibili per l&#39;utilizzo dopo che il cliente è stato abilitato per le autorizzazioni. I clienti devono avere diritto a [!DNL Target Premium].
* Le proprietà possono essere aggiunte alle attività esistenti nel Workspace predefinito. Tuttavia, questo approccio è soggetto a modifiche.
* Solo le nuove risorse (ad esempio attività, offerte di codice e tipi di pubblico) create in [!DNL Target Premium] dopo l&#39;abilitazione delle autorizzazioni Enterprise possono essere limitate dalle autorizzazioni.
* Le risorse esterne sono disponibili solo per gli utenti nell&#39;area di lavoro predefinita. Il ruolo di un utente nel Workspace predefinito si applica a livello globale (a tutte le [!DNL Target] richieste e a tutte le [!DNL Target] risorse).

**Risorse esterne al modello di autorizzazioni Enterprise**

* Offerte di immagini. Assets archiviato in `https://[tenantName].marketing.adobe.com/content/mac/[tenantName]/target/offers.html#image-library` non può essere attualmente controllato dal modello di autorizzazioni Enterprise.
* Tutte le risorse di Recommendations, inclusi Libreria criteri, Libreria progettazioni, Catalogo e Configurazione consigli.
* Le risorse esistenti (ad esempio attività, offerte di codice e tipi di pubblico) create in [!DNL Target Premium] prima di abilitare le autorizzazioni Enterprise possono essere copiate ma non possono essere spostate in altre aree di lavoro.
* Le attività, i tipi di pubblico, le offerte basate su codice, le offerte immagini o qualsiasi altra risorsa creata con le soluzioni o i metodi seguenti non possono essere controllate dal modello di autorizzazioni Enterprise, ma fanno parte del Workspace predefinito: [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] e le risorse create tramite API. Le risorse create tramite API includono attività, tipi di pubblico, offerte basate su codice e offerte di immagini.
* La funzionalità Autorizzazioni Enterprise non è supportata nelle chiamate API di Adobe Developer.

**Tracciamento dei clic e reindirizzamenti**

* `clickTracking` e reindirizzamenti funzionano quando il collegamento di destinazione o la pagina di destinazione fa parte di una proprietà inclusa nell&#39;attività. Inoltre, `clickTracking` potrebbe non funzionare quando si utilizza la funzione `targetPageParams()`. La funzione `targetPageParamsAll()` è consigliata.
* [!DNL Target] attualmente richiede un token `at_property` per essere presente in qualsiasi pagina in cui si verifica il tracciamento. Se il token è (1) non presente, (2) non rilevato al momento della configurazione dell&#39;attività (all&#39;interno del Compositore esperienza visivo), o (3) non passato alla chiamata `clickTracking` [!DNL Target] tramite la funzione `targetPageParamsAll()`, la metrica non viene incrementata e viene visualizzata come &quot;0&quot;.
* Lo stesso vale per le attività che utilizzano i reindirizzamenti. La pagina di destinazione deve avere un token `at_property` ed essere riconosciuta al momento della configurazione all&#39;interno di Compositore esperienza visivo.
* In una versione futura, [!DNL Target] funzionerà su pagine in cui non è presente alcun token `at_property` o su pagine in cui è presente un token `at_property` diverso.

**Problema noto**

* Quando si visualizzano i tipi di pubblico dalla pagina **[!UICONTROL Tipi di pubblico]**, questa viene caricata più lentamente del previsto. Interagire in qualsiasi modo con la barra di ricerca rende i tipi di pubblico più veloci. Questo problema è noto e verrà risolto in un prossimo aggiornamento. Non influisce sulla selezione dei tipi di pubblico durante il flusso di lavoro per la creazione di attività.

## Domande frequenti {#faqs}

+++ Cosa succede se un utente ha più ruoli e autorizzazioni? {#multiple-roles}

Se un utente dispone di più ruoli e autorizzazioni, viene applicato il ruolo con l’autorizzazione più elevata. Ad esempio, se un utente ha i ruoli **[!UICONTROL Osservatore]** e **[!UICONTROL Approvatore]**, viene applicato il ruolo **[!UICONTROL Approvatore]**.

+++

+++ Posso spostare un&#39;attività da un&#39;area di lavoro a un&#39;altra?

Le attività non possono essere spostate da un’area di lavoro a un’altra. Tuttavia, un’attività può essere copiata in qualsiasi area di lavoro, ma i dati di reporting non vengono trasferiti. Per ulteriori informazioni, vedere [Copia/modifica di un&#39;attività durante l&#39;utilizzo delle aree di lavoro](/help/main/c-activities/edit-activity.md#section_45A92E1DD3934523B07E71EF90C4F8B6).

Le attività create prima della migrazione continuano a essere eseguite nello stesso modo nell&#39;area di lavoro predefinita, a meno che non siano proprietà modificate e assegnate. Le attività in un’area di lavoro specifica rispettano la proprietà assegnata a tale area di lavoro e, pertanto, il comportamento potrebbe non rimanere invariato rispetto a prima della migrazione.

+++

+++ Posso spostare un pubblico da un’area di lavoro a un’altra? {#move-audience}

Sì, è possibile spostare i tipi di pubblico tra aree di lavoro utilizzando l&#39;opzione **[!UICONTROL Altre azioni]** nella pagina **[!UICONTROL Tipi di pubblico]**.

1. Fare clic sul pulsante **[!UICONTROL Altre azioni]** (i tre puntini di sospensione) e quindi su **[!UICONTROL Sposta]**.

   ![Altre azioni > Sposta](/help/main/administrating-target/c-user-management/property-channel/assets/move-audience.png)

1. Select l&#39;area di lavoro desiderata dall&#39;elenco a discesa **[!UICONTROL Workspace]**, quindi fare clic su **[!UICONTROL Sposta]**.

   ![Selezionare il pubblico desiderato per passare alla nuova area di lavoro](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-move.png)

>[!NOTE]
>
>L’utente deve disporre dei diritti appropriati per modificare un pubblico. Inoltre, il pubblico non deve essere utilizzato in altre attività. Se il pubblico viene utilizzato in altre attività e deve ancora essere spostato in un’altra area di lavoro, rimuovilo dalle altre attività in cui viene utilizzato.

+++

+++ Perché viene visualizzato un messaggio di errore a indicare che nessuna proprietà è associata a questa attività, anche se è stata assegnata una proprietà?

Se [!DNL Target] è stato implementato con i tag in [!DNL Adobe Experience Platform] e un messaggio di errore indica che non esiste alcuna proprietà associata all&#39;attività, passare il parametro `at_property` con la funzione `targetPageParams`.

+++

+++ Se una pagina reindirizzata e l’URL attività appartengono a proprietà diverse, vengono registrate le conversioni con tracciamento dei clic?

Il tracciamento dei clic non viene registrato nelle pagine in cui la pagina e l’URL attività appartengono a proprietà diverse.

Considera lo scenario seguente:

* Pagina1 appartiene a Proprietà1.
* Pagina2 appartiene a Proprietà2.
* Nell’attività, la Pagina 1 reindirizzerà a Pagina 2, contenente le tracce di clic.

Quando un visitatore apre Pagina1 in un browser, viene reindirizzato a Pagina2. Poiché la pagina 2 non è qualificata per consegnare l&#39;attività, la chiamata [!DNL Target] non contiene le tracce di clic nella risposta.

Se la pagina di reindirizzamento e l’URL attività appartengono alla stessa proprietà, le tracce di clic funzionano come previsto. Per ulteriori informazioni, consulta [Tracciamento dei clic](/help/main/c-activities/r-success-metrics/click-tracking.md).

+++

## Video di formazione {#training-videos}

I video seguenti contengono ulteriori informazioni sui concetti descritti in questo articolo.

+++ Video di formazione sulle autorizzazioni Enterprise

Finalità di apprendimento:

* I tre livelli di ruolo che [!DNL Adobe Target] utenti possono mantenere
* I concetti di Proprietà e aree di lavoro e il funzionamento di questi limiti e raggruppamenti per consentire il controllo dei livelli di accesso degli utenti
* Diversi esempi di proprietà che un’organizzazione deve considerare

>[!VIDEO](https://video.tv.adobe.com/v/3421738?captions=ita)

+++

+++ Orario ufficio: aree di lavoro di Target Premium

Questo video è una registrazione di “Office Hours”, un’iniziativa condotta dal team di assistenza clienti di Adobe. Vengono trattati i seguenti argomenti:

* Creare un’area di lavoro (profilo prodotto)
* Creazione delle proprietà
* Aggiunta di utenti
* Aggiornamento dell’implementazione

L&#39;interfaccia utente del menu [!DNL Target] **[!UICONTROL Amministrazione]** (in precedenza **[!UICONTROL Configurazione]**) è stata riprogettata per fornire prestazioni migliori, ridurre il tempo di manutenzione necessario per il rilascio di nuove funzionalità e migliorare l&#39;esperienza utente nel prodotto. Le informazioni contenute nel video seguente sono corrette, ma le opzioni potrebbero trovarsi in posizioni leggermente diverse.

>[!VIDEO](https://video.tv.adobe.com/v/23643/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-property-channel.md}}
