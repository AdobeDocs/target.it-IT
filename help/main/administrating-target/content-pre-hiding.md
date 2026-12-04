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
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '640'
ht-degree: 0%
---
# Pre-hiding dei contenuti per esperienze personalizzate {#content-pre-hiding}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come il contenuto pre-hiding riduce la visualizzazione momentanea di altri contenuti e come abilitarlo per un account e per singole attività.

>[!ENDSHADEBOX]

Quando un visitatore carica una pagina, il contenuto predefinito può essere visualizzato brevemente e poi sostituito da contenuto personalizzato di [!DNL Adobe Target]. Questo parametro visibile è spesso denominato **visualizzazione momentanea di altri contenuti** ed è un problema comune per i programmi di personalizzazione.

Il pre-hiding dei contenuti gestisce lo sfarfallio nascondendo solo le parti della pagina che le attività personalizzano durante il caricamento della pagina, in modo che i clienti vedano meno sfarfallio e meno tempo di visualizzazione vuoto.

## Funzionamento del pre-hiding dei contenuti

Il pre-hiding dei contenuti funziona dall’impostazione predefinita dell’account tramite l’implementazione della pagina e le scelte per attività:

1. Il pre-hiding del contenuto è abilitato affinché l’account possa impostare l’impostazione predefinita globale. È disattivata per impostazione predefinita. Per ulteriori informazioni, vedere [Abilitare il pre-hiding del contenuto per l&#39;account](#content-pre-hiding-enable-account).
1. La libreria di pre-hiding dei contenuti viene aggiunta a `<head>` di tutte le pagine in cui vengono eseguite le attività di personalizzazione.
1. [!DNL Target] crea un set di regole dalle attività live di **[!UICONTROL Compositore esperienza visivo]** e **[!UICONTROL Compositore esperienza avanzato]**. Il set di regole elenca i selettori e le aree che la consegna può modificare. **[!UICONTROL Le attività del Compositore basato su moduli]**, il codice personalizzato e le esperienze di reindirizzamento non sono supportati.
1. La libreria recupera tale set di regole dalla rete CDN di Adobe e nasconde preventivamente gli elementi corrispondenti solo durante il caricamento del contenuto personalizzato.
1. In **[!UICONTROL Obiettivi e impostazioni]**, **[!UICONTROL Il contenuto pre-hiding]** può essere disabilitato per le singole attività, ma solo se è abilitato a livello di account. Per ulteriori informazioni, vedere [Abilitare il pre-hiding del contenuto per un&#39;attività](#content-pre-hiding-activity).

## Abilita pre-hiding del contenuto per l’account {#content-pre-hiding-enable-account}

>[!IMPORTANT]
>
>Solo un **amministratore** può abilitare il contenuto nascosto per l&#39;istanza.

Il pre-hiding del contenuto è disattivato per l’istanza fino a quando non viene abilitato. Utilizza **[!UICONTROL Amministrazione]** > **[!UICONTROL Implementazione]** per attivare la funzione, impostare le impostazioni predefinite e accedere al download per il team di implementazione.

1. In [!DNL Target], fare clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Implementazione]**.
1. Dal menu **[!UICONTROL Contenuto pre-hiding]**, abilita l&#39;opzione di pre-hiding contenuto.

   ![](assets/content-pre-hiding-1.png)

1. Se necessario, aggiorna **[!UICONTROL Timeout per nascondere anticipatamente]** in secondi.
1. Fai clic su **[!UICONTROL Salva]** per applicare le impostazioni di gestione della visualizzazione momentanea di altri contenuti all&#39;istanza.
1. Fare clic su **[!UICONTROL Scarica]**, quindi aggiungere il file alla pagina `<head>` in modo che venga caricato prima di [!DNL at.js] o di [!DNL Web SDK]. Per istruzioni complete sull&#39;implementazione, vedere [Contenuto che nasconde preventivamente SDK](https://experienceleague.adobe.com/it/docs/target-dev/developer/client-side/prehide-sdk).

   ![](assets/content-pre-hiding-2.png)

L’istanza ora utilizza le impostazioni predefinite per il pre-hiding e il timeout del contenuto salvato per le attività che acconsentono.

## Abilitare il pre-hiding del contenuto per un&#39;attività {#content-pre-hiding-activity}

Con il pre-hiding abilitato per l&#39;istanza, ogni attività può dare o rinunciare a **[!UICONTROL Obiettivi e impostazioni]**. Le attività per le quali è abilitato il pre-hiding sono incluse nel comportamento di destinazione quando sono live. [!DNL Target] crea quindi un set di regole leggere dalle attività live create nel **[!UICONTROL Compositore esperienza visivo]** (VEC), descrivendo i selettori e le aree che la consegna può modificare.

Durante la creazione o la modifica di un’attività:

1. Apri l’attività per abilitare l’opzione di pre-hiding per.
1. Fai clic sul menu a discesa **[!UICONTROL Modifica attività]** e seleziona **[!UICONTROL Modifica obiettivi e impostazioni]**.

   ![](assets/content-pre-hiding-3.png)

1. Dal menu **[!UICONTROL Contenuto pre-hiding]**, attiva l&#39;opzione **[!UICONTROL Abilita pre-hiding del contenuto]** per attivare o disattivare il pre-hiding dell&#39;attività.

   ![](assets/content-pre-hiding-4.png)

1. Fai clic su **[!UICONTROL Salva e chiudi]**.

Dopo che l’attività è stata salvata e le attività vengono pubblicate o disattivate, il set di regole viene aggiornato in modo che il pre-hiding rimanga allineato con ciò che viene effettivamente consegnato, senza apportare modifiche al codice della pagina per ogni lancio. Sul lato visitatore, la libreria recupera il set di regole dalla rete CDN di Adobe a ogni caricamento di pagina e nasconde preventivamente gli elementi corrispondenti solo quando necessario, fino a quando il contenuto personalizzato non è pronto.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-content-pre-hiding.md}}
