---
keywords: scene7;dynamic media classic;gestione risorse digitali;digital asset management;risorse;assets;dam;libreria contenuti;cambiare immagine
description: Connetti Adobe Target a Adobe Dynamic Media Classic (Scene7) per consentire agli autori di utilizzare le offerte di immagini e scambiare immagini dalle risorse Experience Cloud nelle attività.
landing-page-description: Configura la configurazione Scene7 in Amministrazione per abilitare le offerte di immagini, i flussi di lavoro DAM della libreria dei contenuti e le azioni di scambio delle immagini nel Compositore esperienza visivo e nel Compositore esperienza basato su moduli.
short-description: Configura la configurazione Scene7 in Amministrazione per abilitare le offerte di immagini, i flussi di lavoro DAM della libreria dei contenuti e le azioni di scambio delle immagini nel Compositore esperienza visivo e nel Compositore esperienza basato su moduli.
title: Configurare Dynamic Media Classic (Scene7)
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 315670ca-a4d1-4808-b3ec-f2ac195c281a
TQID: 'https://experienceleague.adobe.com/LKbjwlGIxrgaU-2i6Ddn1wi-VjsSmpQPAxYkFHRNOYQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: da3860b0-d637-47df-bef0-273751180266
    internal-label: Digital asset management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '530'
ht-degree: 3%
---
# Configurare Dynamic Media Classic (Scene7) {#scene7-settings}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri cosa consente l&#39;integrazione di Dynamic Media Classic (Scene7), quali account e risorse supporta e come connetterla a [!DNL Target].

>[!ENDSHADEBOX]

Utilizzare la scheda **[!UICONTROL Configurazione Scene7]** in **[!UICONTROL Amministrazione]** per connettere [!DNL Adobe Target] a [!DNL Adobe Dynamic Media Classic] (in precedenza [!DNL Scene7]). L&#39;integrazione porta Digital Asset Management (DAM) nella **[!UICONTROL Libreria contenuti]** e abilita i flussi di lavoro di scambio immagini nelle attività.

Per informazioni sulla compatibilità di questa scheda con le altre attività di amministrazione, vedere [Introduzione all&#39;amministrazione di Target](/help/main/administrating-target/administrating-target.md). Per individuare **[!UICONTROL Amministrazione]** nell&#39;interfaccia, vedere [Comprendere l&#39;interfaccia utente [!DNL Target] 4&rbrace;.](/help/main/c-intro/understand-the-target-ui.md)

{{permissions-update}}

## Funzionalità dell&#39;integrazione {#what-it-enables}

Quando è configurata la configurazione **[!UICONTROL Scene7]**, gli autori possono utilizzare le immagini caricate nella cartella delle risorse [!DNL Adobe Experience Cloud] nelle attività [!DNL Target]. L&#39;opzione **[!UICONTROL Scambia offerta immagine]** viene visualizzata nel flusso di lavoro dell&#39;attività, incluso nel [Compositore esperienza visivo e Compositore esperienza basato su moduli](/help/main/c-experiences/experiences.md#experiences-overview). Per informazioni sul comportamento di scambio nel Compositore esperienza visivo, consulta [Opzioni del Compositore esperienza visivo](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md). Se questa impostazione non è configurata, **[!UICONTROL L&#39;offerta di scambio immagine]** non è disponibile durante la creazione dell&#39;attività.

L’integrazione distribuisce le risorse che fanno parte delle attività dalla cartella risorse di Experience Cloud. **not** espone ogni risorsa in [!DNL Dynamic Media Classic] per l&#39;utilizzo in [!DNL Target] attività.

Dopo la configurazione, gestisci le offerte di immagini nella libreria **[!UICONTROL Offerte]**. Per ulteriori informazioni, vedere [Gestione contenuto](/help/main/c-experiences/c-manage-content/manage-content.md).

## Account e credenziali {#account-and-credentials}

Un account [!DNL Dynamic Media] esistente è stato immesso nella pagina **[!UICONTROL Configurazione Scene7]** con le relative credenziali.

Adobe non esegue più il provisioning degli account [!DNL Dynamic Media Classic] con utilizzo limitato e senza addebiti per i nuovi clienti [!DNL Target] o i nuovi utenti. Le credenziali di accesso esistenti per questa integrazione continuano a funzionare. Per domande sull&#39;account, contattare un rappresentante [!DNL Adobe].

## Linee guida sull’utilizzo {#usage-guidelines}

Quando utilizzi le immagini con questa integrazione, tieni presente i seguenti vincoli:

* **Le offerte di immagini, non gli URL di archiviazione:** [!DNL Dynamic Media] gli URL di archiviazione e gli URL di consegna pubblicati sono diversi. Non creare offerte dai collegamenti di archiviazione, perché la consegna non riesce. Utilizza invece [offerte immagine](/help/main/c-experiences/c-manage-content/manage-content.md) e flussi di lavoro di scambio immagini.
* **URL pubblici nel codice personalizzato:** Per fare riferimento a un URL immagine pubblico direttamente in un&#39;offerta o codice personalizzato, ospitare l&#39;immagine sui propri server Web dell&#39;organizzazione e utilizzare tale URL. Impossibile ottenere un URL pubblicato per un&#39;immagine caricata in Experience Cloud per l&#39;utilizzo al di fuori dei flussi di lavoro di targeting [!DNL Target], perché tale utilizzo non è consentito dal contratto.
* **Risorse idonee:** solo le risorse caricate nella cartella delle risorse di Experience Cloud (e i flussi di lavoro supportati da questa integrazione) sono inclusi nell&#39;ambito, non nel catalogo [!DNL Dynamic Media Classic] completo.

## Configurare Scene7 in Target {#configure-scene7}

Utilizzare i passaggi seguenti per connettere [!DNL Dynamic Media Classic] ([!DNL Scene7]):

1. Fare clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Configurazione Scene7]**.
1. Immettere le informazioni sull&#39;account [!DNL Dynamic Media Classic]:

   | Campo | Descrizione |
   |---|---|
   | **Area** | Area dell&#39;account [!DNL Dynamic Media]: Nord America, Europa o Asia. |
   | **Cartella ad hoc** | Percorso del contenuto esterno alla cartella di destinazione caricato manualmente in [!DNL Dynamic Media]. |
   | **Indirizzo e-mail** | Indirizzo e-mail utilizzato per accedere a [!DNL Dynamic Media Classic] ([!DNL Scene7]). |
   | **Password** | Password utilizzata per accedere a [!DNL Dynamic Media Classic] ([!DNL Scene7]). |

   ![Campi di configurazione Scene7](/help/main/administrating-target/assets/scene7-1.png)

1. Fate clic su **[!UICONTROL Submit]** (Invia).

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-scene7-settings.md}}
