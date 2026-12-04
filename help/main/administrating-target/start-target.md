---
keywords: Amministrazione;ruolo approvatore;approvatore
description: Esegui le prime attività che gli amministratori di Adobe Target devono intraprendere dopo aver ricevuto l’invito ad Adobe Experience Cloud.
title: Primi passaggi per l'amministratore
feature: Administration & Configuration
role: Admin
level: Beginner
exl-id: b60236da-20ae-4bab-b261-6a33d2f70e23
TQID: 'https://experienceleague.adobe.com/GfadY-knTwzXCB-n1AZ9u3PtoAyJokn1OXu3elRhgXk'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '421'
ht-degree: 4%
---
# Primi passaggi per l&#39;amministratore {#start-target}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri le prime attività che un amministratore di [!DNL Target] completa dopo aver ricevuto l&#39;invito a [!DNL Adobe Experience Cloud].

>[!ENDSHADEBOX]

Le prime attività consistono nell&#39;essere invitati, accettare l&#39;invito, collegare l&#39;account [!DNL Target] e assegnare il ruolo **[!UICONTROL Approvatore]**. Dopo queste attività, configurare gli utenti per [!DNL Target Standard] o [!DNL Target Premium] come descritto in [Gestione utenti](/help/main/administrating-target/c-user-management/c-user-management/user-management.md).

Quando si è pronti a configurare i valori predefiniti dell&#39;account, vedere [Introduzione all&#39;amministrazione di Target](/help/main/administrating-target/administrating-target.md). Per informazioni su come trovare **[!UICONTROL Amministrazione]** nell&#39;interfaccia utente, vedere [Comprendere l&#39;interfaccia utente [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md).

## Ricevi invito per [!DNL Target] {#get-invited}

Un amministratore di sistema in [!DNL Adobe Admin Console] deve aggiungere l&#39;amministratore come utente in [!DNL Target] invitandolo a partecipare. L’amministratore di sistema deve anche aggiungerli a uno o più profili di prodotto (gruppi di utenti) specifici per il ruolo. Entrambe le attività vengono eseguite in [Adobe Admin Console](https://adminconsole.adobe.com).

Per istruzioni dettagliate, consulta [Scopri come gestire utenti e profili di prodotto](https://helpx.adobe.com/it/enterprise/using/users.html) nella documentazione di Adobe Enterprise.

Al termine di questa procedura, l’amministratore di sistema invia un messaggio e-mail di invito.

## Accettare l&#39;invito {#accept-invitation}

Dopo l&#39;arrivo dell&#39;invito a partecipare a [!DNL Adobe Experience Cloud], accettarlo, accedere e accettare il **[!UICONTROL Contratto di licenza con l&#39;utente finale]** (EULA).

Utilizzare la procedura seguente per accettare l&#39;invito e collegare [!DNL Target] all&#39;account [!DNL Experience Cloud]:

1. Accetta l’invito per [!DNL Adobe Experience Cloud].
1. Quando richiesto, crea un’Adobe ID se non ne esiste ancora una oppure accedi con l’Adobe ID esistente.
1. Accetta le **[!UICONTROL Condizioni per l&#39;utilizzo]**.
1. Rivedi il riepilogo dei passaggi completati finora, quindi fai clic su **[!UICONTROL Continua per Experience Cloud]**.
1. Accedi a [!DNL Adobe Experience Cloud] e fai clic su **[!UICONTROL Collega account]**.

   >[!NOTE]
   >
   >Se l&#39;account non è collegato, impossibile accedere a [!DNL Target].

   Tutti i prodotti **[!UICONTROL Experience Cloud]** vengono visualizzati nella pagina di collegamento. Fare clic su **[!UICONTROL Collega destinazione]**, quindi immettere il nome utente e la password [!DNL Target].
1. Fai clic su **[!UICONTROL Continua su Experience Cloud]**.

   A questo punto, potrebbero non essere ancora presenti profili di prodotto con autorizzazioni da collegare. L&#39;amministratore di sistema può assegnarle a [!DNL Adobe Admin Console].
1. Se necessario, guarda il video che introduce [!DNL Adobe Experience Cloud].
1. Per aggiornare i privilegi e aprire il prodotto, disconnettersi da [!DNL Adobe Experience Cloud], quindi accedere di nuovo.

L&#39;attività successiva è [assegnare il ruolo Approvatore](#assign-approver).

## Assegnare il ruolo Approvatore {#assign-approver}

Dopo aver accettato l&#39;invito e aver effettuato l&#39;accesso, verificare che [!DNL Target] sia presente nell&#39;account [!DNL Experience Cloud], quindi assegnare il ruolo **[!UICONTROL Approvatore]** per [!DNL Target].

Le linee guida dipendono dalla licenza dell’organizzazione:

* Per una licenza di [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905), consulta [Scopri come specificare ruoli e autorizzazioni](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions).
* Per una licenza di [Target Premium](/help/main/c-intro/intro.md#premium), vedi [Passaggio 6: specificare ruoli e autorizzazioni](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#specify-roles).



{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-start-target.md}}
