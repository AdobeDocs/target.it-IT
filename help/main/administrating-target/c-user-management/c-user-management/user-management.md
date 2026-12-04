---
keywords: aggiungere utente;gestire utente;autorizzazioni utente
description: Scopri come utilizzare [!DNL Adobe Admin Console] per gestire gli utenti e le relative autorizzazioni e diritti in [!DNL Adobe Target Standard].
title: Gestisci utenti
feature: Administration & Configuration
role: Admin
level: Beginner, Intermediate
exl-id: 535c28c7-179d-4edc-b140-880b9dfe1d59
TQID: https://experienceleague.adobe.com/DdNQ81TpmyIRuPkmy4OIOq43CXwaMtm-uH2HtPjdx10
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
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
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '1007'
ht-degree: 18%
---
# Gestisci utenti {#manage-users}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come individuare le istruzioni di gestione utente applicabili all&#39;organizzazione e come aggiungere utenti, creare gruppi di utenti e assegnare ruoli e autorizzazioni per [!DNL Target Standard] in [!DNL Adobe Admin Console].

>[!ENDSHADEBOX]

Gli utenti vengono aggiunti e le relative autorizzazioni gestite in [!DNL Adobe Admin Console]. Le istruzioni dipendono dalla licenza dell&#39;organizzazione: [!DNL Target Standard] gestisce gli utenti, mentre [!DNL Target Premium] gestisce le **[!UICONTROL proprietà]** e le **[!UICONTROL autorizzazioni]** dell&#39;organizzazione.

{{permissions-update}}

>[!NOTE]
>
>La funzionalità **[!UICONTROL Proprietà]** e **[!UICONTROL Autorizzazioni]** è disponibile come parte della soluzione [!DNL Target Premium]. Non sono disponibili in [!DNL Target Standard] senza una licenza [!DNL Target Premium]. Per ulteriori informazioni sulle funzionalità avanzate di [!DNL Target] Premium, vedere [Target Premium](/help/main/c-intro/intro.md#premium).

## Quali istruzioni sono applicabili {#license}

Per verificare se l&#39;organizzazione dispone di una licenza Standard o Premium, fare clic sul collegamento **[!UICONTROL Amministrazione]** nella parte superiore dell&#39;interfaccia utente di [!DNL Target]:

| Licenza | Schede nell&#39;interfaccia utente [!DNL Target] | Istruzioni |
|---|---|---|
| [!DNL Target Standard] | Viene visualizzata la scheda **[!UICONTROL Utenti]** (**[!UICONTROL Amministrazione]** > **[!UICONTROL Utenti]**). La scheda **[!UICONTROL Proprietà]** non viene visualizzata (**[!UICONTROL Amministrazione]** > **[!UICONTROL Proprietà]**). | Segui le istruzioni riportate nelle sezioni seguenti di questa pagina per aggiungere utenti e assegnare autorizzazioni in [!DNL Adobe Admin Console]. |
| [!DNL Target Premium] | Viene visualizzata la scheda **[!UICONTROL Proprietà]** (**[!UICONTROL Amministrazione]** > **[!UICONTROL Proprietà]**). La scheda **[!UICONTROL Utenti]** non viene visualizzata (**[!UICONTROL Amministrazione]** > **[!UICONTROL Utenti]**). | Segui le istruzioni contenute in [Autorizzazioni per gli utenti Enterprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) e [Configurare le autorizzazioni Enterprise](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md) per aggiungere utenti e assegnare le autorizzazioni in [!DNL Adobe Admin Console]. |

La figura seguente mostra la pagina **[!UICONTROL Amministrazione]** per un account [!DNL Target Premium]:

![Scheda Amministrazione](/help/main/administrating-target/assets/premium.png)

## Utenti in [!DNL Target Standard] {#standard-users}

Gli utenti e le autorizzazioni di un account [!DNL Target Standard] sono gestiti in [!DNL Adobe Admin Console]. Nell&#39;interfaccia utente di [!DNL Target] sono elencati gli utenti correnti, ma gli utenti vengono aggiunti e gestiti in Admin Console.

Per informazioni dettagliate sulla gestione di utenti e autorizzazioni, vedere [Gestione di prodotti e profili](https://helpx.adobe.com/it/enterprise/using/manage-products-and-profiles.html).

Quando si inizia con [!DNL Adobe Target], gli ID (che terminano con Adobe.com) vengono precompilati nell&#39;account [!DNL Adobe Experience Cloud]. Questi ID sono per i membri dei team [!DNL Adobe] in modo che possano fornire assistenza con il nuovo account e con l&#39;utilizzo di [!DNL Adobe Target]. Per ottenere assistenza, contatta i team di Adobe nel modo consueto.

Per impostazione predefinita, tutti gli utenti [!DNL Target] iniziano con le autorizzazioni **[!UICONTROL Osservatore]**.

Gli utenti amministratori sono identificati nell&#39;elenco **[!UICONTROL Utenti]**. Per modificare un livello di accesso, contatta uno degli utenti amministratori di sistema.

## Visualizza informazioni utente in [!DNL Target] {#view-users}

Nell&#39;interfaccia utente di [!DNL Target] sono elencati gli utenti correnti, inclusi i ruoli per area di lavoro e gli indirizzi e-mail. Per visualizzare la pagina **[!UICONTROL Utenti]**, fare clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Utenti]**.

>[!NOTE]
>
>Per gestire gli utenti esistenti o aggiungere nuovi utenti, utilizzare **[!UICONTROL Adobe Admin Console]**, come spiegato nelle sezioni seguenti.

## Accedere a [!DNL Adobe Admin Console] {#access}

Le attività che gestiscono gli utenti vengono eseguite in [!DNL Adobe Admin Console]. Per accedere alla console:

1. Utilizza uno dei seguenti metodi:
   * Da [!DNL Target], fare clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Utenti]** > **[!UICONTROL Gestione utenti]**.
   * Vai a [https://adminconsole.adobe.com/enterprise/](https://adminconsole.adobe.com/enterprise/), quindi accedi con l&#39;Adobe ID, se non hai già effettuato l&#39;accesso.
1. Se l&#39;accesso a [!DNL Admin Console for Enterprise] esiste per più di un&#39;organizzazione, fare clic sull&#39;avatar utente nell&#39;angolo destro della barra di navigazione superiore, quindi selezionare l&#39;organizzazione desiderata.

## Aggiunta di utenti {#add-users}

Tutte le operazioni di gestione dell’utente devono essere eseguite in [!DNL Adobe Admin Console for Enterprise]. Tutti gli utenti esistenti in [!DNL Target] verranno migrati da [!DNL Target] a [!DNL Admin Console for Enterprise].

1. [In Admin Console](#access), fai clic su **[!UICONTROL Utenti]** > **[!UICONTROL Utenti]** per creare nuovi utenti o modificare quelli esistenti.
1. Segui le istruzioni contenute in [Gestire utenti e gruppi in Experience Cloud](https://helpx.adobe.com/it/enterprise/using/users.html).

## Creazione di gruppi di utenti {#user-groups}

È possibile creare gruppi di utenti, ad esempio sviluppatori, analisti, addetti al marketing, dirigenti e così via, e assegnare privilegi a più prodotti [!DNL Adobe] e aree di lavoro. Assegnare a un nuovo membro del team tutti i privilegi appropriati per i diversi prodotti [!DNL Adobe] può essere semplice come aggiungere il membro del team a un gruppo di utenti specifico.

1. [In Admin Console](#access), fai clic su **[!UICONTROL Utenti]** > **[!UICONTROL Gruppi di utenti]** per creare nuovi gruppi di utenti o per modificare quelli esistenti.
1. Segui le istruzioni contenute in [Gestire utenti e gruppi in Experience Cloud](https://helpx.adobe.com/it/enterprise/using/users.html).

## Specificare ruoli e autorizzazioni {#roles-permissions}

Solo gli amministratori di sistema possono impostare i ruoli utente in [!DNL Target]. Ad esempio, un utente approvatore **[!UICONTROL Standard]** non può trasformare un osservatore in un approvatore senza disporre anche dei diritti di amministratore [!DNL Experience Cloud].

Devono essere gli utenti amministratori di sistema ad aggiungere gli utenti al sistema. Gli utenti non vengono aggiunti automaticamente. Vengono invitati via e-mail da [!DNL Experience Cloud] e dovranno confermare i propri indirizzi prima che i relativi account vengano registrati.

>[!NOTE]
>
>Per visualizzare le attività in [!DNL Target], gli utenti devono essere assegnati direttamente a un&#39;area di lavoro con almeno il ruolo **[!UICONTROL Osservatore]**. L’assegnazione tramite i soli gruppi di utenti non è sufficiente. In genere, si consiglia di concedere agli utenti l’accesso all’area di lavoro predefinita.

1. [In Admin Console](#access), fare clic su **[!UICONTROL Prodotti]**, quindi selezionare il nome del prodotto desiderato.
1. Fai clic sull’area di lavoro desiderata, ad esempio Default Workspace (Area di lavoro predefinita).

   Nella scheda **[!UICONTROL Utenti]** sono visualizzati tutti gli utenti di quell&#39;area di lavoro.

1. Select il ruolo di autorizzazioni desiderato (**[!UICONTROL Approvatore]**, **[!UICONTROL Editor]**, **[!UICONTROL Osservatore]** o **[!UICONTROL Editore]**) utilizzando l&#39;elenco a discesa per ogni utente nella colonna **[!UICONTROL Ruolo prodotto]**.

   | Ruolo | Descrizione |
   |---|---|
   | **[!UICONTROL Approvatore]** | Può creare, modificare, attivare o interrompere le attività. |
   | **[!UICONTROL Editor]** | Può creare e modificare le attività prima che siano in diretta, ma non può approvare l’avvio di un’attività. |
   | **[!UICONTROL Osservatore]** | Può visualizzare le attività, ma non può crearle o modificarle. |
   | **[!UICONTROL Editore]** | Simile al ruolo **[!UICONTROL Osservatore]** (può visualizzare le attività, ma non può crearle o modificarle). Tuttavia, il ruolo **[!UICONTROL Editore]** dispone dell&#39;autorizzazione aggiuntiva per attivare le attività. |

Per ulteriori informazioni, consulta [Gestione delle autorizzazioni del prodotto e dei ruoli in Admin Console](https://helpx.adobe.com/it/enterprise/using/manage-permissions-and-roles.html).

## Risolvere i problemi relativi alla gestione degli utenti {#troubleshoot-user-management}

Questa sezione descrive un problema che può verificarsi durante la gestione degli utenti in [!DNL Target] e il motivo per cui si verifica.

* **Un utente invitato non viene visualizzato nell&#39;elenco Utenti.**

  Un utente invitato a [!DNL Target] non viene visualizzato nell&#39;elenco **[!UICONTROL Utenti]** (**[!UICONTROL Amministrazione]** > **[!UICONTROL Utenti]**) finché l&#39;utente non accede con il proprio account [!DNL Adobe Experience Cloud] e quindi a [!DNL Target Standard] o [!DNL Target Premium].

## Video di formazione {#training-video}

+++ Configurare le aree di lavoro di Adobe Target

Sono trattati i seguenti argomenti:

* Accedere ad Admin Console dall’interfaccia di Adobe Target (tre modi)
* Configura un’area di lavoro in Adobe Admin Console:
  * Aggiungere utenti alle aree di lavoro
  * Aggiungere proprietà alle aree di lavoro
* Comprendere le aree di lavoro predefinite

L&#39;interfaccia utente del menu [!DNL Target] **[!UICONTROL Amministrazione]** (in precedenza **[!UICONTROL Configurazione]**) è stata riprogettata per fornire prestazioni migliori, ridurre il tempo di manutenzione necessario per il rilascio di nuove funzionalità e migliorare l&#39;esperienza utente nel prodotto. Le informazioni contenute nel video seguente sono generalmente corrette, ma le opzioni potrebbero trovarsi in posizioni leggermente diverse. I video aggiornati verranno pubblicati a breve.

>[!VIDEO](https://video.tv.adobe.com/v/3421732?captions=ita)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-c-user-management-user-management.md}}
