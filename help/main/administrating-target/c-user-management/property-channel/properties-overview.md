---
keywords: aggiungi utente;progetto;gruppo utenti;proprietà;area di lavoro;gestisci proprietà;proprietà;at_property;ruoli;autorizzazioni
description: Scopri come aggiungere utenti ad Adobe Target; creare aree di lavoro, gruppi di utenti e proprietà; aggiornare l’implementazione e specificare ruoli e autorizzazioni.
title: Configurare le autorizzazioni Enterprise
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=it#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 6494fc86-d2d3-4382-9d2e-63be435ba935
TQID: https://experienceleague.adobe.com/hMnPeT5NMMeNPLRdTtgcikwXWxcEjuMtycy1RNBi0Q4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cd7b6938-5837-4ee0-9790-5840997133d9
    internal-label: User management
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1396'
ht-degree: 21%
---
# Configurare le autorizzazioni Enterprise {#configure-enterprise-permissions}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come aggiungere utenti, creare aree di lavoro, gruppi di utenti e proprietà, aggiornare l&#39;implementazione con il parametro `at_property` e specificare ruoli e autorizzazioni per [!DNL Target Premium].

>[!ENDSHADEBOX]

La creazione di proprietà e l&#39;assegnazione di ruoli utente e autorizzazioni coinvolgono attività nell&#39;interfaccia utente di [!DNL Adobe Admin Console for Enterprise] e di [!DNL Target]. Nella tabella seguente sono elencate le attività nell&#39;ordine in cui vengono eseguite. Le sezioni che seguono descrivono ogni attività.

>[!NOTE]
>
>La funzionalità Proprietà e Autorizzazioni è disponibile come parte della soluzione [Target Premium](/help/main/c-intro/intro.md#premium). Non sono disponibili in [!DNL Target Standard] senza una licenza [!DNL Target Premium].

| Attività | Eseguito in |
|---|---|
| [Passaggio 1: aggiungere utenti (facoltativo)](#add-users) | [!DNL Adobe Admin Console for Enterprise] |
| [Passaggio 2: creare un&#39;area di lavoro (profilo prodotto)](#create-workspace) | [!DNL Adobe Admin Console for Enterprise] |
| [Passaggio 3: creare gruppi di utenti (facoltativo)](#create-user-groups) | [!DNL Adobe Admin Console for Enterprise] |
| [Passaggio 4: creare le proprietà](#create-properties) | Interfaccia utente [!DNL Target] |
| [Passaggio 5: aggiornare l&#39;implementazione per includere il parametro `at_property`](#update-implementation) | [!DNL Target] interfaccia utente, funzioni at.js o tag in [!DNL Adobe Experience Platform] |
| [Passaggio 6: specificare ruoli e autorizzazioni](#specify-roles) | [!DNL Adobe Admin Console for Enterprise] |

## Accesso ad Admin Console {#access-console}

Le attività eseguite in [!DNL Adobe Admin Console for Enterprise] richiedono l&#39;accesso alla console:

1. Utilizza uno dei seguenti metodi:
   * In [!DNL Adobe Target], fare clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Proprietà]** > **[!UICONTROL Assegna proprietà alle aree di lavoro]**.
   * Vai a [https://adminconsole.adobe.com/enterprise](https://adminconsole.adobe.com/enterprise/), quindi accedi con l&#39;Adobe ID, se non hai già effettuato l&#39;accesso.
1. Se l&#39;accesso a [!DNL Admin Console for Enterprise] esiste per più di un&#39;organizzazione, fare clic sull&#39;avatar utente nell&#39;angolo destro della barra di navigazione superiore, quindi selezionare l&#39;organizzazione desiderata.

## Passaggio 1: Aggiungere utenti (facoltativo) {#add-users}

Quando si utilizza la nuova funzionalità **[!UICONTROL Proprietà]**, tutte le operazioni di gestione degli utenti devono essere eseguite in [!DNL Adobe Admin Console for Enterprise]. Tutti gli utenti esistenti in [!DNL Target] verranno migrati da [!DNL Target] a [!DNL Admin Console for Enterprise].

1. [In Admin Console](#access-console), fai clic sulla scheda **[!UICONTROL Utenti]** nella parte superiore della pagina > **[!UICONTROL Aggiungi utenti]** per creare nuovi utenti o modificare quelli esistenti.
1. Segui le istruzioni contenute in [Gestire utenti e gruppi in Experience Cloud](https://helpx.adobe.com/it/enterprise/using/users.html).

## Passaggio 2: creare un’area di lavoro (profilo prodotto) {#create-workspace}

Un’area di lavoro (profilo prodotto) consente a un’organizzazione di assegnare un set specifico di utenti a un set specifico di proprietà. Un’area di lavoro è simile per vari aspetti a una suite di rapporti di [!DNL Analytics].

Le organizzazioni possono iniziare a sfruttare la funzionalità delle autorizzazioni Enterprise creando nuove aree di lavoro all&#39;interno di [!DNL Admin Console], assegnando proprietà [!DNL Target] a queste aree di lavoro e spostando gli utenti dalla configurazione &quot;Default Workspace&quot; a queste nuove aree di lavoro ad accesso limitato. I clienti possono utilizzare queste aree di lavoro per separare l’accesso dei diversi team per regione, business unit, sezione del sito o qualsiasi altro metodo scelto. Gli utenti possono fare parte di più aree di lavoro e possono anche avere ruoli diversi all’interno di ogni area di lavoro.

1. In [!DNL Admin Console], fare clic su **[!UICONTROL Prodotti]**, quindi selezionare il nome del prodotto desiderato.

   ![workspace](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. Creare l&#39;area di lavoro desiderata (profilo prodotto):

   * **Accesso predefinito:** tutte le attività esistenti verranno unite in un singolo progetto denominato “Accesso predefinito”. Questo non avrà alcun impatto sui clienti. Tutti i ruoli e le funzionalità dell&#39;utente rimarranno esattamente uguali a come erano prima di questa modifica.

     Tutte le attività create tramite [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] e [!DNL Target Classic] faranno parte dell’area di lavoro “Accesso predefinito”. I progetti al momento non possono essere spostati da &quot;Accesso predefinito&quot; a un altro progetto.

   * **Nuove aree di lavoro (profili prodotto):** Per iniziare a sfruttare le nuove funzionalità delle autorizzazioni, crea nuove aree di lavoro in [!DNL Admin Console for Enterprise] e assegna le proprietà [!DNL Target] alle aree di lavoro.

1. Segui le istruzioni in [Creare e gestire configurazioni di prodotto](https://helpx.adobe.com/it/enterprise/help/manage-products-and-configurations.html).

>[!NOTE]
>
>Per ulteriori informazioni sulla configurazione delle aree di lavoro, consulta i video di formazione alla fine di questo articolo.

### Ottenere l’ID dell’area di lavoro {#workspace-id}

L&#39;ID dell&#39;area di lavoro deve essere passato per sfruttare le autorizzazioni Enterprise in [API di Target](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=it){target=_blank}.

1. In [Adobe Admin Console](https://adminconsole.adobe.com), fare clic sulla scheda **[!UICONTROL Prodotti]** e quindi sul prodotto nel menu a sinistra per visualizzare l&#39;elenco di PLC (area di lavoro).
1. Fai clic sul PLC (workspace) desiderato, quindi individua l’ID &quot;profiles&quot; nell’URL, come mostrato di seguito.

   ![workspaceID](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-id-newest.png)

## Passaggio 3: creare gruppi di utenti (facoltativo) {#create-user-groups}

È possibile creare gruppi di utenti, ad esempio sviluppatori, analisti, addetti al marketing, dirigenti e così via, e assegnare privilegi a più prodotti Adobe e aree di lavoro. Assegnare a un nuovo membro del team tutti i privilegi appropriati tra i diversi prodotti Adobe è facile come aggiungere il membro del team a un gruppo di utenti specifico.

1. In Admin Console, fai clic sulla scheda **[!UICONTROL Utenti]** nella parte superiore della pagina > **[!UICONTROL Gruppi di utenti]** per creare nuovi gruppi di utenti o per modificare quelli esistenti.
1. Segui le istruzioni riportate in [Gestione utenti e gruppi nella configurazione di un prodotto](https://helpx.adobe.com/it/enterprise/help/manage-products-and-configurations.html).

## Passaggio 4: creare le proprietà {#create-properties}

Le proprietà vengono abilitate aggiungendo una coppia nome/valore specifica come parametro con qualsiasi chiamata ([!DNL Target], chiamata API e così via) a [!DNL Target]. Le proprietà appartengono a canali specifici (Web, mobile, e-mail e API/altro).

1. In [!DNL Target], fare clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Proprietà]** per visualizzare l&#39;elenco **[!UICONTROL Proprietà]**.
1. Fare clic su **Crea proprietà** e quindi compilare i campi:

   * **Nome proprietà (obbligatorio):** Specificare un nome descrittivo per la proprietà.
   * **Descrizione:** specifica una descrizione facoltativa per la proprietà.
   * **Canale:** seleziona il canale desiderato per la proprietà: Web, App mobile, E-mail o Altro/API (per esempio un set-top box o una console PlayStation).

1. Fai clic su **[!UICONTROL Copia]** per copiare il codice negli Appunti. Il codice viene utilizzato in [Passaggio 5: aggiornare l&#39;implementazione per includere il parametro at_property](#update-implementation).
1. Fai clic su **[!UICONTROL Salva]** una volta eseguito.

>[!NOTE]
>
>Per ulteriori informazioni sulla creazione di proprietà, consulta i video di formazione alla fine di questo articolo.

## Passaggio 5: aggiornare l’implementazione per includere il parametro at_property {#update-implementation}

Per utilizzare la funzionalità delle autorizzazioni utente di [!DNL Target], è necessario aggiungere il parametro `at_property` a qualsiasi chiamata che sta raggiungendo [!DNL Target] ([!DNL Target] chiamata, chiamata API e così via).

Per ottenere il codice del parametro `at_property`:

1. Utilizza il codice di implementazione copiato negli Appunti in [Passaggio 4: crea proprietà](#create-properties). Se tale codice non è disponibile, ottenerlo nuovamente:

   1. In [!DNL Target], fare clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Proprietà]** per visualizzare l&#39;elenco **[!UICONTROL Proprietà]**.
   1. Passa il puntatore del mouse sulla colonna **[!UICONTROL Ultimo aggiornamento]** per visualizzare la proprietà desiderata, quindi fai clic sull&#39;icona **[!UICONTROL Codice]** ( ![Icona codice](/help/main/assets/icons/Code.svg) ).

      ![Codice proprietà visualizzato al passaggio del mouse](/help/main/administrating-target/c-user-management/property-channel/assets/code_property_new.png)

   1. Fai clic con il pulsante destro del mouse sul codice di implementazione evidenziato per copiarlo negli Appunti.

1. Aggiorna l&#39;implementazione [!DNL Target] con il codice di implementazione ottenuto nel passaggio precedente. Esistono diversi modi per aggiornare l&#39;implementazione di [!DNL Target]. Ad esempio, è possibile utilizzare i seguenti metodi per le pagine Web:

   * **Tramite un &quot;Parametro personalizzato&quot; nei tag all&#39;interno di [!DNL Adobe Experience Platform]:** Per ulteriori informazioni, vedere [Aggiungi parametri mbox](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/target/overview.html?lang=it#add-mbox-params).
   * **Tramite la funzione targetPageParamsAll():** Inserisci il seguente codice nei tag `<head>`, sopra il riferimento at.js.

     ```javascript
     <script>
      function targetPageParamsAll() {
       return {
        "at_property": "5f8bd98b-1456-a84c-2a96-11s9b8e2b112"
       };
      }
     </script>
     ```

     Per ulteriori informazioni su come eseguire questa operazione con at.js, consulta [targetPageParamsAll](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparamsall.html?lang=en){target=_blank}.

## Passaggio 6: specificare ruoli e autorizzazioni {#specify-roles}

1. In Admin Console, fai clic su **[!UICONTROL Prodotti]**, quindi seleziona il nome del prodotto desiderato.

   ![Workspace](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. Fai clic sul nome del profilo desiderato (ad esempio, Workspace predefinito).

   ![Default Workspace (Area di lavoro predefinita)](/help/main/administrating-target/c-user-management/c-user-management/assets/default-workspace-new.png)

1. Fai clic su **[!UICONTROL Utenti]**. Nella scheda **[!UICONTROL Utenti]** sono visualizzati tutti gli utenti di quell&#39;area di lavoro.

   ![configurazione degli utenti](/help/main/administrating-target/c-user-management/c-user-management/assets/configuration_users-new-publisher.png)

1. Seleziona il ruolo di autorizzazioni desiderato (Responsabile approvazione, Editor, Osservatore o Editore) dall&#39;elenco a discesa per ogni utente nella colonna **[!UICONTROL Ruolo prodotto]**. Per la descrizione di ogni ruolo, vedere [Termini e definizioni](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).

Per ulteriori informazioni, consulta [Gestione delle autorizzazioni del prodotto e dei ruoli in Admin Console](https://helpx.adobe.com/it/enterprise/using/manage-permissions-and-roles.html).

## Video di formazione {#training-videos}

I video seguenti contengono ulteriori informazioni sui concetti descritti in questo articolo.

>[!NOTE]
>
>L&#39;interfaccia utente del menu [!DNL Target] **[!UICONTROL Amministrazione]** (in precedenza **[!UICONTROL Configurazione]**) è stata riprogettata per fornire prestazioni migliori, ridurre il tempo di manutenzione necessario per il rilascio di nuove funzionalità e migliorare l&#39;esperienza utente nel prodotto. Le informazioni contenute nei video seguenti sono generalmente corrette, ma le opzioni potrebbero trovarsi in posizioni leggermente diverse. I video aggiornati verranno pubblicati a breve.

+++ Come configurare le aree di lavoro di Adobe Target (6:55)

Questo video spiega come creare aree di lavoro:

* Accedere ad Admin Console da Adobe Target (3 modalità)
* Configura un’area di lavoro in Adobe Admin Console:
  * Aggiungere utenti alle aree di lavoro
  * Aggiungere proprietà alle aree di lavoro
* Comprendere le aree di lavoro predefinite

>[!VIDEO](https://video.tv.adobe.com/v/3421732?captions=ita)

+++

+++ Come creare proprietà in Adobe Target (3:05)

Questo video tratta i seguenti argomenti:

* Come creare una proprietà all’interno dell’interfaccia di [!DNL Adobe Target]
* Come generare un token di proprietà da includere nell’implementazione della proprietà
* I tre metodi di implementazione:
  * Web
  * App mobile
  * Posta elettronica, set top box o chiamate API

>[!VIDEO](https://video.tv.adobe.com/v/18990/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-properties-overview.md}}
