---
keywords: ambiente;risoluzione dei problemi;best practice;ubox;reindirizzamenti;reindirizzamento;whitelist;blacklist;inserisco nell'elenco Bloccati di;inserisco nell'elenco Consentiti di
description: Scopri come utilizzare gli ambienti in Adobe [!DNL Target] per organizzare i siti e gli ambienti di pre-produzione per semplificare la gestione e creare rapporti separati.
title: Ambienti
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 820a116a-15f9-4ba0-94f3-8e35aa0f90da
TQID: 'https://experienceleague.adobe.com/ve3zhtylLWwRv890FaptsA9shmINkioM6-Yrq-nmmm0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '712'
ht-degree: 9%
---
# Ambienti {#environments}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come aggiungere, rinominare ed eliminare ambienti, impostare l&#39;ambiente predefinito per i rapporti e filtrare raccolte ed esclusioni di Consigli in base all&#39;ambiente.

>[!ENDSHADEBOX]

Organizza i siti e gli ambienti di pre-produzione per gestirli facilmente e per creare rapporti separati.

Per facilitare la gestione, gli host sono raccolti in ambienti. Ad esempio, decine di host possono essere raggruppati in due o tre ambienti. Gli ambienti predefiniti sono **[!UICONTROL Produzione]**, **[!UICONTROL Gestione temporanea]** e **[!UICONTROL Sviluppo]**. È possibile aggiungere nuovi ambienti e rinominare quelli esistenti.

Un ambiente, quello predefinito, è denominato **[!UICONTROL Produzione]**. Questo ambiente predefinito non può essere eliminato, anche se è stato rinominato. [!DNL Target] presuppone che sia qui che vengono serviti le attività e i test finali e approvati.

Quando si riceve una richiesta [!DNL Target] da un nuovo sito Web o dominio, il dominio viene sempre visualizzato nell&#39;ambiente **[!UICONTROL Produzione]**. Le impostazioni dell&#39;ambiente **[!UICONTROL Produzione]** non possono essere modificate, pertanto i siti sconosciuti o nuovi sono certi di visualizzare solo il contenuto attivo e pronto. La gestione degli host assicura inoltre la qualità delle nuove attività e dei nuovi contenuti negli ambienti di test, staging e sviluppo prima dell’attivazione delle attività.

{{permissions-update}}

Per gestire gli ambienti, fare clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Ambienti]**.

## Gestire gli ambienti {#manage-environments}

>[!NOTE]
>
>Impossibile eliminare l&#39;ambiente **[!UICONTROL Produzione]**, ma è possibile rinominarlo.

I nuovi ambienti raggruppano gli host oltre il predefinito **[!UICONTROL Ambienti di produzione]**, **[!UICONTROL Gestione temporanea]** e **[!UICONTROL Ambienti di sviluppo]**, per semplificare la gestione e separare i rapporti. È inoltre possibile rinominare o eliminare gli ambienti quando non sono più necessari.

Per aggiungere un ambiente:

1. Nell&#39;elenco **[!UICONTROL Ambienti]** fare clic su **[!UICONTROL Aggiungi ambiente]**.

   ![](assets/env_create_1.png)

1. Specifica un nome descrittivo per l’ambiente.

1. Specifica la modalità attiva desiderata per l’ambiente: **[!UICONTROL Attività attive]** o **[!UICONTROL Attività attive e inattive]**.

   Quando si specificano **[!UICONTROL Attività attive e inattive]**, gli host di questo ambiente visualizzano anche le attività inattive.

   ![](assets/env_create_2.png)

1. Fai clic su **[!UICONTROL Salva]**.

1. Per gestire l&#39;**[!UICONTROL Ambiente]** creato, fai clic sull&#39;icona **[!UICONTROL Modifica]**.

   ![](assets/env_create_3.png)

1. Per eliminare un ambiente quando non è più necessario, fare clic sull&#39;icona **[!UICONTROL Elimina]**.

1. Fai clic su **[!UICONTROL Elimina]** per confermare l’eliminazione.

## Impostare l’ambiente predefinito per il reporting {#default-environment}

È possibile selezionare un ambiente come predefinito per tutti i rapporti di attività. Quando **[!UICONTROL Produzione]** è il valore predefinito, tutti gli host sconosciuti vengono aggiunti automaticamente e i dati del report di tali host vengono inclusi nella visualizzazione del report predefinita. La creazione di un ambiente &quot;pulito&quot; assicura invece che siano inclusi solo i siti e i domini principali.

Per impostare l&#39;ambiente predefinito per il reporting, dall&#39;elenco **[!UICONTROL Ambienti]** fare clic sull&#39;icona a forma di stella.

![](assets/env_create_4.png)

>[!NOTE]
>
>Se gli host passano ad altri gruppi host, gli utenti che usano la funzionalità [!DNL Recommendations] devono rigenerare il database dei comportamenti e quello dei prodotti.
>
>Quando un ambiente predefinito [è specificato in un  [!DNL Adobe Experience Platform] flusso di dati](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=en#target){target=_blank}, questa impostazione ha la precedenza su quella in [!DNL Target].

## [!BADGE Premium]{type=Positive url="/help/main/c-intro/intro.md#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."} Recommendations: filtrare raccolte ed esclusioni per ambiente (gruppo di host) {#recs-environment}

{{premium-note}}

È possibile visualizzare in anteprima il contenuto delle raccolte ed esclusioni di Recommendations per un ambiente selezionato (gruppo di host). Un ambiente può essere utilizzato per separare gli elementi disponibili nel catalogo per usi diversi, ad esempio gli ambienti **[!UICONTROL Sviluppo]** e **[!UICONTROL Produzione]**, marchi diversi o aree geografiche diverse.

Per impostazione predefinita, i risultati dell’anteprima in Ricerca nel catalogo, Raccolte ed Esclusioni si basano sul gruppo di host predefinito. È possibile selezionare un gruppo host diverso per visualizzare in anteprima i risultati utilizzando il filtro **[!UICONTROL Ambiente]**. Dopo aver modificato l&#39;ambiente selezionato, fare clic su **[!UICONTROL Cerca]** per aggiornare i risultati restituiti.

Per impostazione predefinita, gli elementi appena aggiunti sono disponibili in tutti i gruppi di host, a meno che non venga specificato un ID ambiente al momento della creazione o dell’aggiornamento dell’elemento.

>[!NOTE]
>
>I consigli distribuiti dipendono dall’ID del gruppo host o dell’ambiente specificato nella richiesta.

Quando i prodotti non sono visibili, assicurati di utilizzare il gruppo host corretto. Ad esempio, se un consiglio è configurato per l’utilizzo di un ambiente di staging e il gruppo host è impostato su Staging, potrebbe essere necessario ricreare le raccolte nell’ambiente di staging affinché i prodotti vengano visualizzati. Per visualizzare i prodotti disponibili in ogni ambiente, utilizza Ricerca catalogo con ogni ambiente.

Il filtro **[!UICONTROL Ambiente]** è disponibile nelle seguenti posizioni nell&#39;interfaccia utente [!DNL Target]:

* Ricerca nel catalogo (**[!UICONTROL Recommendations]** > **[!UICONTROL Ricerca nel catalogo]**)
* Finestra di dialogo Crea raccolta (**[!UICONTROL Recommendations]** > **[!UICONTROL Raccolte]** > **[!UICONTROL Crea nuova]**)
* Finestra di dialogo Aggiorna raccolta (**[!UICONTROL Recommendations]** > **[!UICONTROL Raccolte]** > **[!UICONTROL Modifica]**)
* Finestra di dialogo Crea esclusione (**[!UICONTROL Recommendations]** > **[!UICONTROL Esclusioni]** > **[!UICONTROL Crea nuova]**)
* Finestra di dialogo Aggiorna esclusione (**[!UICONTROL Consigli]** > **[!UICONTROL Esclusioni]** > **[!UICONTROL Modifica]**)

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-environments.md}}
