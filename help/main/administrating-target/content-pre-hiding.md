---
keywords: visualizzazione momentanea di altri contenuti,pre-nascondere,pre-nascondere,personalizzazione,implementazione,anti-visualizzazione momentanea di altri contenuti,Compositore esperienza visivo
description: Scopri come il pre-hiding dei contenuti riduce lo sfarfallio nascondendo solo le aree che cambieranno la personalizzazione Adobe Target attiva, utilizzando un’impostazione a livello di account, una libreria di pagine leggera e controlli per attività.
title: Pre-hiding dei contenuti per esperienze personalizzate
feature: Administration & Configuration
role: Admin
level: Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 97bd22453250c6025600854059d3d948781c4c63
workflow-type: tm+mt
source-wordcount: '594'
ht-degree: 1%
---
# Pre-hiding dei contenuti per esperienze personalizzate

Quando un visitatore carica una pagina, il contenuto predefinito può essere visualizzato brevemente e poi sostituito da contenuto personalizzato di [!DNL Adobe Target]. Tale opzione visibile è spesso denominata **visualizzazione momentanea di altri contenuti** ed è un problema comune per i programmi di personalizzazione.

Con il contenuto pre-hiding è possibile gestire lo sfarfallio nascondendo solo le parti della pagina che le attività personalizzano durante il caricamento della pagina, in modo che i clienti vedano meno sfarfallio e meno tempo di visualizzazione vuoto.

Ecco come funziona il pre-hiding del contenuto, dall’impostazione predefinita dell’account fino alle scelte di implementazione e per attività della pagina.

1. Abilita il pre-hiding del contenuto per il tuo account per impostare il valore predefinito globale. È disattivata per impostazione predefinita. [Ulteriori informazioni](#content-pre-hiding-enable-account)

1. Aggiungi la libreria per nascondere contenuti a `<head>` di tutte le pagine in cui esegui attività di personalizzazione.

1. [!DNL Target] crea un set di regole dalle attività live di [!UICONTROL Compositore esperienza visivo] e [!UICONTROL Compositore esperienza avanzato]. Il set di regole elenca i selettori e le aree che la consegna può modificare.

   [!UICONTROL Le attività del Compositore basato su moduli], il codice personalizzato e le esperienze di reindirizzamento non sono supportati.

1. La libreria recupera tale set di regole dalla rete CDN di Adobe e nasconde preventivamente gli elementi corrispondenti solo durante il caricamento del contenuto personalizzato.

1. In **[!UICONTROL Obiettivi e impostazioni]**, puoi disabilitare **[!UICONTROL Contenuto pre-hiding]** per singole attività, ma solo se è abilitato a livello di account. [Ulteriori informazioni](#content-pre-hiding-activity)

## Abilita pre-hiding del contenuto per l’istanza {#content-pre-hiding-enable-account}

>[!IMPORTANT]
>
>Per abilitare il contenuto per l&#39;istanza, è necessario essere un **amministratore**.

Il pre-hiding del contenuto è disattivato per la tua istanza fino a quando non lo abiliti. Utilizza **[!UICONTROL Amministrazione]** > **[!UICONTROL Implementazione]** per attivare la funzione, impostare le impostazioni predefinite e accedere al download per il team di implementazione.

1. In [!DNL Target], fare clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Implementazione]**.

1. Dal menu **[!UICONTROL Contenuto pre-hiding]**, abilita opzione di pre-hiding del contenuto.

   ![](assets/content-pre-hiding-1.png)

1. Se necessario, aggiorna **[!UICONTROL Timeout per nascondere anticipatamente]** in secondi.

1. Fai clic su **[!UICONTROL Salva]**. Questo applicherà le impostazioni di gestione della visualizzazione momentanea di altri contenuti all’istanza.

1. Una volta attivato, fare clic su **[!UICONTROL Scarica]**, quindi aggiungere il file alla pagina `<head>` in modo che venga caricato prima di [!DNL at.js] o di [!DNL Web SDK]. Per istruzioni complete sull&#39;implementazione, vedere [Contenuto che nasconde preventivamente SDK](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/prehide-sdk).

   ![](assets/content-pre-hiding-2.png)

La tua istanza ora utilizza le impostazioni predefinite per il pre-hiding e il timeout del contenuto salvato per le attività che acconsentono.

## Abilita pre-hiding dei contenuti per l&#39;attività {#content-pre-hiding-activity}

Con il pre-hiding abilitato per la tua istanza, scegli se ciascuna attività lo utilizza in **[!UICONTROL Obiettivi e impostazioni]**. Le attività per le quali si abilita il pre-hiding sono incluse nel comportamento di destinazione quando sono live.

[!DNL Target] crea quindi un set di regole leggere dalle attività live create nel [!UICONTROL Compositore esperienza visivo] (VEC), descrivendo i selettori e le aree che la consegna può modificare.

Quando crei o modifichi un’attività:

1. Accedi all’attività per abilitare l’opzione di pre-hiding.

1. Accedi al menu a discesa **[!UICONTROL Modifica attività]** e seleziona **[!UICONTROL Modifica obiettivi e impostazioni]**.

   ![](assets/content-pre-hiding-3.png)

1. Dal menu **[!UICONTROL Contenuto pre-hiding]**, attiva l&#39;opzione **[!UICONTROL Abilita pre-hiding del contenuto]** per attivare o disattivare questa attività di pre-hiding.

   ![](assets/content-pre-hiding-4.png)

1. Al termine, fai clic su **[!UICONTROL Salva e chiudi]**.

Dopo il salvataggio e quando le attività vengono pubblicate o disattivate, il set di regole viene aggiornato in modo che il pre-hiding rimanga allineato con ciò che viene effettivamente consegnato, senza modifiche al codice della pagina per ogni lancio.

Sul lato visitatore, la libreria recupera il set di regole dalla rete CDN di Adobe a ogni caricamento di pagina e nasconde preventivamente gli elementi corrispondenti solo quando necessario, fino a quando il contenuto personalizzato non è pronto.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-content-pre-hiding.md}}
