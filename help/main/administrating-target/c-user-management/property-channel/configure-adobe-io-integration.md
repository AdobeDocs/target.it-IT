---
keywords: integrazione;ruoli;autorizzazioni utente;admin console
description: Scopri come consentire alle integrazioni Adobe I/O esistenti di accedere a tutte le aree di lavoro con il ruolo desiderato in Adobe Target.
title: Consentire alle integrazioni Adobe I/O di accedere alle aree di lavoro e assegnare ruoli
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 62f6399f-c590-470c-ac3b-e0c84db63112
TQID: 'https://experienceleague.adobe.com/8WUCeb4ztjDdWUEtawLYeC-4FDgn1SiGarmS1hqGNgI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '397'
ht-degree: 16%
---
# Consentire alle integrazioni Adobe I/O di accedere alle aree di lavoro e assegnare ruoli {#grant-io-access}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come concedere alle integrazioni Adobe I/O esistenti l&#39;accesso alle aree di lavoro di un&#39;organizzazione e assegnare loro un ruolo in [!DNL Target Premium].

>[!ENDSHADEBOX]

**[!UICONTROL Autorizzazioni Enterprise]** consente a [!DNL Target] clienti di utilizzare una singola organizzazione, ma di suddividerla in più aree di lavoro per i diversi team o flussi di lavoro. Questa funzione facilita l’efficace scalabilità dei programmi di ottimizzazione tra i team.

>[!NOTE]
>
>La funzionalità Proprietà e Autorizzazioni è disponibile come parte della soluzione [Target Premium](/help/main/c-intro/intro.md#premium). Non sono disponibili in [!DNL Target Standard] senza una licenza [!DNL Target Premium].

## Azione necessaria {#action-needed}

I clienti che attualmente utilizzano le API per operazioni CRUD su risorse (attività, tipi di pubblico, offerte e rapporti) in tutte le aree di lavoro devono concedere all’integrazione Adobe I/O esistente l’accesso a tutte le aree di lavoro con il ruolo desiderato, in base al caso d’uso. A tale scopo, selezionare ogni [!DNL Target] **[!UICONTROL profilo prodotto]** in [!DNL Adobe Admin Console] e aggiungere le integrazioni nella scheda **[!UICONTROL Integrazione]**. Prima della versione di settembre, tutte le integrazioni funzionavano con accesso **[!UICONTROL Approvatore]**, indipendentemente dall&#39;opzione effettuata nell&#39;elenco a discesa **[!UICONTROL Ruolo prodotto]**. Ora è possibile scegliere il ruolo desiderato.

>[!NOTE]
>
>Se questa azione non viene eseguita, dopo la versione di [!DNL Target] di settembre 2019, i controlli di accesso attivano e l&#39;accesso è limitato all&#39;area di lavoro predefinita, se questa è l&#39;impostazione corrente dell&#39;organizzazione. La configurazione anticipata delle integrazioni non comporta alcun impatto negativo, quindi quanto prima viene apportato questo cambiamento tanto meglio sarà. A seconda del numero di aree di lavoro nell’organizzazione, questo processo richiede solo pochi clic per aggiungere un’integrazione esistente alle aree di lavoro con il ruolo desiderato.

## Concedere l’accesso e assegnare ruoli {#grant-access}

1. Apri **[Adobe Admin Console](https://adminconsole.adobe.com)**.

1. Fare clic sulla scheda **[!UICONTROL Prodotti]** e quindi selezionare il nome del prodotto desiderato.

   ![Scegliere il prodotto in Adobe Admin Console](/help/main/administrating-target/c-user-management/property-channel/assets/io-choose-product.png)

1. Seleziona l’area di lavoro desiderata (Profilo prodotto).

   ![Selezionare il profilo prodotto](/help/main/administrating-target/c-user-management/property-channel/assets/io-select-product-profile.png)

1. Fai clic sulla scheda **[!UICONTROL Integrazioni]**.

1. (Condizionale) Per aggiungere una nuova integrazione, fare clic su **[!UICONTROL Aggiungi integrazione]**, selezionare l&#39;integrazione desiderata, quindi fare clic su **[!UICONTROL Salva]**.

1. Dall&#39;elenco a discesa **[!UICONTROL Ruolo prodotto]**, selezionare il ruolo desiderato per l&#39;area di lavoro. Per la descrizione di ogni ruolo, vedere [Termini e definizioni](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-configure-adobe-io-integration.md}}
