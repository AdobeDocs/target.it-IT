---
keywords: ambiente;risoluzione dei problemi;best practice;ubox;reindirizzamenti;reindirizzamento;whitelist;blacklist;inserisco nell'elenco Bloccati di;inserisco nell'elenco Consentiti di
description: Scopri come utilizzare gli ambienti in Adobe [!DNL Target] per organizzare siti e ambienti di pre-produzione per semplificare la gestione e creare rapporti separati.
title: Cosa sono gli ambienti e come li utilizzo?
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
source-git-commit: 3c19f1871b617d86c6ba2ce7842db3aa6e03edab
workflow-type: tm+mt
source-wordcount: '711'
ht-degree: 43%
---
# Ambienti

Organizza siti e ambienti di preproduzione per gestirli facilmente e per generare rapporti separati.

Per facilitare la gestione, gli host sono raccolti in ambienti. Ad esempio, si potrebbero avere decine di host raggruppati in due o tre ambienti. Gli ambienti predefiniti includono [!UICONTROL Produzione], [!UICONTROL Gestione temporanea] e [!UICONTROL Sviluppo]. È anche possibile aggiungere nuovi ambienti e rinominare gli ambienti.

Un ambiente, quello predefinito, è denominato [!UICONTROL Produzione]. Questo ambiente predefinito non può essere eliminato, anche se lo si rinomina. [!DNL Target] presuppone che è qui che verranno eseguiti attività e test finali e approvati.

Quando si riceve una richiesta [!DNL Target] da nuovi siti Web o domini, questi nuovi domini vengono sempre visualizzati nell&#39;ambiente [!UICONTROL Produzione]. L&#39;ambiente [!UICONTROL Produzione] non può avere le impostazioni modificate, pertanto i siti sconosciuti o nuovi sono certi di visualizzare solo il contenuto attivo e pronto. La gestione degli host consente inoltre di garantire facilmente la qualità di nuove attività e contenuti nei test, nella gestione temporanea (staging) e negli ambienti di sviluppo prima di attivare le attività.

{{permissions-update}}

Per gestire gli ambienti, fare clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Ambienti]**.

## Aggiungere un ambiente {#section_32097D0993724DF3A202D164D3F18674}

1. Nell&#39;elenco [!UICONTROL Ambienti] fare clic su **[!UICONTROL Aggiungi ambiente]**.
1. Specifica un nome descrittivo per l’ambiente.
1. Specifica la modalità attiva desiderata per l’ambiente: [!UICONTROL Attività attive] o [!UICONTROL Attività attive e inattive].

   Se si specifica [!UICONTROL Attività attive e inattive], gli host di questo ambiente visualizzano anche le attività inattive.

1. Fai clic su **[!UICONTROL Salva]**.

## Impostare l’ambiente predefinito per il reporting {#section_4F8539B07C0C45E886E8525C344D5FB0}

È possibile selezionare l’ambiente che si desidera utilizzare come impostazione predefinita per tutti i rapporti di attività.

Se utilizzi [!UICONTROL Produzione] come impostazione predefinita, tutti gli host sconosciuti vengono aggiunti automaticamente qui e i dati del report da essi provenienti vengono inclusi nella visualizzazione del report predefinita. Invece, la creazione di un ambiente “pulito” assicura che siano inclusi solo i siti e domini principali.

Per impostare l’ambiente predefinito per la segnalazione:

1. Nell&#39;elenco [!UICONTROL Ambienti] fare clic sull&#39;icona a forma di stella

>[!NOTE]
>
>Se gli host passano ad altri gruppi host, gli utenti che usano la funzionalità [!DNL Recommendations] devono rigenerare il database dei comportamenti e quello dei prodotti.
>
>Se si specifica un [ambiente predefinito in un [!DNL Adobe Experience Platform] flusso di dati](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=en#target){target=_blank}, questa impostazione ha la precedenza su quella in [!DNL Target].

## Modificare il nome di un ambiente {#section_9F5F94285F8E495E9CE69810CE94CA08}

1. Nell&#39;elenco [!UICONTROL Ambiente] fare clic sull&#39;icona **[!UICONTROL Modifica]**.
1. Modifica il nome dell’ambiente.
1. Fai clic su **[!UICONTROL Salva]**.

## Eliminare un ambiente {#section_737F8869612047868D03FC755B1223D3}

Quando un ambiente non è più necessario, è possibile eliminarlo.

1. Nell&#39;elenco [!UICONTROL Ambiente] fare clic sull&#39;icona **[!UICONTROL Elimina]**.
1. Fai clic su **[!UICONTROL Elimina]** per confermare l’eliminazione.

>[!NOTE]
>
>Non è possibile eliminare l&#39;ambiente [!UICONTROL Produzione], ma è possibile rinominarlo.

## [!BADGE Premium]{type=Positive url="/help/main/c-intro/intro.md#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."} Recommendations: filtrare raccolte ed esclusioni per ambiente (gruppo di host)

Puoi visualizzare in anteprima il contenuto delle raccolte ed esclusioni di Consigli per un ambiente selezionato (gruppo di host).

{{premium-note}}

È possibile utilizzare un ambiente per separare gli elementi disponibili nel catalogo per usi diversi. Ad esempio, puoi utilizzare i gruppi di host per gli ambienti [!UICONTROL Sviluppo] e [!UICONTROL Produzione], per marchi diversi o per aree geografiche diverse. Per impostazione predefinita, i risultati dell&#39;anteprima in Ricerca nel catalogo, Raccolte ed Esclusioni si basano sul gruppo di host predefinito. Puoi anche selezionare un gruppo di host diverso per visualizzare in anteprima i risultati, utilizzando il filtro Ambiente. Per impostazione predefinita, gli elementi appena aggiunti sono disponibili in tutti i gruppi di host, a meno che non venga specificato un ID ambiente al momento della creazione o dell’aggiornamento dell’elemento.

>[!NOTE]
>
>I consigli distribuiti dipendono dal gruppo di host o dall’ID ambiente specificato nella richiesta.


Se i prodotti non vengono visualizzati, assicurati di utilizzare il gruppo host corretto. Ad esempio, se imposti che il consiglio usi un ambiente di gestione temporanea e imposti il gruppo host su Gestione temporanea, potrebbe essere necessario ricreare le raccolte nell&#39;ambiente di gestione temporanea perché si visualizzino i prodotti. Per visualizzare i prodotti disponibili in ogni ambiente, utilizza Ricerca catalogo con ogni ambiente. Puoi anche visualizzare in anteprima il contenuto delle raccolte ed esclusioni di Consigli per un ambiente selezionato (gruppo di host).

>[!NOTE]
>Dopo aver modificato l’ambiente selezionato, fai clic su Cerca per aggiornare i risultati restituiti.

Il filtro [!UICONTROL Ambiente] è disponibile nelle seguenti posizioni nell&#39;interfaccia utente di Target:

* Ricerca nel catalogo ([!UICONTROL Consigli > Ricerca nel catalogo])
* Finestra di dialogo Crea raccolta ([!UICONTROL Recommendations > Raccolte > Crea nuova])
* Finestra di dialogo Aggiorna raccolta ([!UICONTROL Recommendations > Raccolte > Modifica])
* Finestra di dialogo Crea esclusione ([!UICONTROL Recommendations > Esclusioni > Crea nuova])
* Finestra di dialogo Aggiorna esclusione ([!UICONTROL Recommendations > Esclusioni > Modifica])

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-environments.md}}
