---
keywords: contenuto;risorse;gestione contenuto;offerte;gestione risorse;inserire modalità selezione;modalità di selezione
description: Scopri come gestire le offerte di codice e immagini nella libreria [!UICONTROL Offerte] di [!DNL Adobe Target].
title: Introduzione alle offerte
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
TQID: 'https://experienceleague.adobe.com/A8ZLHW-FrWHGPJR7P-mhl2pO6SPoDc--LWpFEjtQzBY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '813'
ht-degree: 4%
---
# Introduzione alle offerte {#manage-offers}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come gestire le offerte di codice e immagini nella libreria **[!UICONTROL Offerte]** di [!DNL Adobe Target]: sfoglia, filtra e cerca le offerte ed esegui azioni rapide su di esse.

>[!ENDSHADEBOX]

Per visualizzare la libreria **[!UICONTROL Offerte]**, fai clic sulla scheda **[!UICONTROL Offerte]** nella parte superiore dell&#39;interfaccia utente [!DNL Target].

![Pagina Offerte](assets/offers-page-new.png)

La libreria **[!UICONTROL Offerte]** contiene le offerte impostate tramite [!DNL Target Standard/Premium], [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] (AMS) e API. Le offerte create in [!DNL Target Classic] o altre soluzioni sono modificabili in [!DNL Target Standard/Premium]. Le offerte create tramite l&#39;API [!DNL Adobe Target] o il server MCP [!DNL Adobe Target] possono essere modificate anche nell&#39;interfaccia utente [!DNL Target].

La libreria offre una panoramica di tutte le offerte di codice e immagini, con i seguenti elementi, numerati nella schermata:

1. **Barra di navigazione a sinistra**: consente di passare dalla visualizzazione di **[!UICONTROL Offerte codice]** alla visualizzazione di **[!UICONTROL Offerte immagine]**.
1. **[!UICONTROL Icona Mostra cartelle] / [!UICONTROL Nascondi cartelle]** ( ![icona Mostra filtri/Nascondi filtri](/help/main/assets/icons/RailLeft.svg) ): attiva/disattiva la visualizzazione della struttura delle cartelle delle offerte. Per ulteriori informazioni, consulta [Creare cartelle di offerta](/help/main/c-experiences/c-manage-content/create-content-folder.md).
1. **[!UICONTROL Icona Mostra filtri]** ( ![icona Mostra filtri](/help/main/assets/icons/Filter.svg) ): filtra le offerte di **[!UICONTROL Tipo]**, **[!UICONTROL Source]** e **[!UICONTROL Tipo AEM]**. Per ulteriori informazioni, vedere [Filtrare la libreria delle offerte](#filters).
1. **Campi di ricerca**: i campi **[!UICONTROL Cerca in]** consentono di trovare rapidamente un&#39;offerta o di ridurre il numero di offerte visualizzate nella libreria. La ricerca riguarda **[!UICONTROL Nome offerta]**, **[!UICONTROL Percorsi AEM]** e **[!UICONTROL Tag AEM]**. Le opzioni di ricerca sono persistenti in sessione.
1. **[!UICONTROL Crea cartella]**: crea cartelle contenenti offerte di codice, offerte di immagini e altre cartelle e crea una struttura di sottocartelle. Per ulteriori informazioni, consulta [Creare cartelle di offerta](/help/main/c-experiences/c-manage-content/create-content-folder.md).
1. **[!UICONTROL Crea offerta]**: crea un&#39;offerta. Per ulteriori informazioni su ciascun tipo di offerta, consulta:

   * Offerta HTML
   * [Offerta JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md)
   * [Offerta di reindirizzamento](/help/main/c-experiences/c-manage-content/offer-redirect.md)
   * [Offerta remota](/help/main/c-experiences/c-manage-content/about-remote-offers.md)

1. **Caselle di controllo per le operazioni in blocco** ( ![icona Operazioni in blocco](/help/main/assets/icons/Rectangle.svg) ): seleziona tutte le offerte o le offerte specifiche per eseguirvi operazioni in blocco. Le azioni disponibili dipendono dalle autorizzazioni e dallo stato dell’offerta. Per ulteriori informazioni, vedere [Eseguire azioni rapide](#quick-actions).
1. **[!UICONTROL Nome]**: il nome di ogni offerta. Fai clic sull’intestazione della tabella per ordinare l’elenco in ordine alfabetico in ordine crescente o decrescente per nome. Accanto a ciascun nome sono presenti due icone:

   * L&#39;icona **[!UICONTROL Informazioni rapide]** ( ![Informazioni rapide](/help/main/assets/icons/InfoOutline.svg) ) visualizza ulteriori informazioni sull&#39;offerta in una scheda popup.
   * L&#39;icona **[!UICONTROL Altre azioni]** ( ![Icona Altre azioni](/help/main/assets/icons/MoreSmallList.svg) ) apre un menu di azioni rapide: **[!UICONTROL Modifica]**, **[!UICONTROL Copia]**, **[!UICONTROL Elimina]** e **[!UICONTROL Sposta]**, a seconda delle autorizzazioni e dello stato dell&#39;offerta.

   Per ulteriori informazioni, vedere [Eseguire azioni rapide](#quick-actions).

1. **[!UICONTROL Tipo]**: tipo di offerta: **[!UICONTROL Offerte HTML]**, [[!UICONTROL Offerte di reindirizzamento]](/help/main/c-experiences/c-manage-content/offer-redirect.md), [[!UICONTROL Offerte remote]](/help/main/c-experiences/c-manage-content/about-remote-offers.md) e [[!UICONTROL Offerte JSON]](/help/main/c-experiences/c-manage-content/create-json-offer.md).
1. **[!UICONTROL Source]**: luogo di creazione dell&#39;offerta: [!DNL Adobe Target], [!DNL Adobe Target Classic] o [!DNL Adobe Experience Manager].
1. **[!UICONTROL Ultimo aggiornamento]**: la data e l&#39;ora dell&#39;ultima modifica dell&#39;offerta e la persona che l&#39;ha effettuata. Fai clic sull’intestazione della tabella per ordinare l’elenco in ordine crescente o decrescente per data.

## Filtrare la libreria delle offerte {#filters}

L&#39;icona **[!UICONTROL Mostra filtri]** ( ![Mostra icona Filtri nella pagina Offerte](/help/main/assets/icons/Filter.svg) ) filtra le offerte in base alle categorie seguenti:

* **[!UICONTROL Tipo]**: **[!UICONTROL Offerta HTML]**, [[!UICONTROL Offerta di reindirizzamento]](/help/main/c-experiences/c-manage-content/offer-redirect.md), [[!UICONTROL Offerta remota]](/help/main/c-experiences/c-manage-content/about-remote-offers.md) e [[!UICONTROL Offerta JSON]](/help/main/c-experiences/c-manage-content/create-json-offer.md).
* **[!UICONTROL Source]**: [!DNL Adobe Target], [!DNL Adobe Target Classic] e [!DNL Adobe Experience Manager].
* **Tipo AEM**: [Frammenti di contenuto](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md) e [Frammenti di esperienza](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md). Per ulteriori informazioni sui tipi di frammenti, vedere [Panoramica sui frammenti di esperienza e sui frammenti di contenuto di AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md).

I filtri sono persistenti a livello di sessione.

## Eseguire azioni rapide {#quick-actions}

Le azioni rapide sono disponibili tramite le icone accanto a ciascuna offerta.

### Informazioni rapide {#section_6B059DD121434E6292CAB393507D010E}

L&#39;icona **[!UICONTROL Informazioni rapide]** ( ![Icona Informazioni rapide](/help/main/assets/icons/InfoOutline.svg) ) accanto al nome di un&#39;offerta visualizza la definizione dell&#39;offerta in una scheda a comparsa, senza aprire l&#39;offerta. La scheda mostra le seguenti informazioni e le opzioni disponibili dipendono dal tipo di offerta (**[!UICONTROL Offerta HTML]**, [[!UICONTROL Offerta JSON]](/help/main/c-experiences/c-manage-content/create-json-offer.md), [[!UICONTROL Offerta di reindirizzamento]](/help/main/c-experiences/c-manage-content/offer-redirect.md) o [[!UICONTROL Offerta remota]](/help/main/c-experiences/c-manage-content/about-remote-offers.md)):

* **[!UICONTROL Nome]**
* **[!UICONTROL ID offerta]**
* **[!UICONTROL Tipo]**
* **[!UICONTROL Ultima modifica]**

Il collegamento **[!UICONTROL Visualizza dettagli completi]** della scheda mostra gli attributi di un&#39;offerta di codice e le attività che vi fanno riferimento, incluse le **[!UICONTROL Attività live]** e le **[!UICONTROL Attività inattive]**. Queste informazioni consentono di evitare un impatto su altre attività quando si modifica un’offerta. Non si applica alle offerte di immagini.

### Altre azioni

Le azioni disponibili per **[!UICONTROL Offerte codice]** e per **[!UICONTROL Offerte immagine]** sono leggermente diverse.

#### [!UICONTROL Offerta codice] opzioni

L&#39;icona **[!UICONTROL Altre azioni]** ( ![Altre azioni](/help/main/assets/icons/MoreSmallList.svg) ) accanto al nome di un&#39;offerta apre un menu di azioni rapide. A seconda delle autorizzazioni e dello stato dell’offerta, sono disponibili le seguenti azioni:

* **[!UICONTROL Modifica]**
* **[!UICONTROL Copia]**
* **[!UICONTROL Elimina]**
* **[!UICONTROL Sposta]**: per spostare uno o più elementi in una cartella, fare clic su **[!UICONTROL Sposta]** accanto all&#39;elemento, fare clic sulla cartella e quindi su **[!UICONTROL Sposta]**.

Le autorizzazioni determinano le opzioni visualizzate. Ad esempio, un utente con autorizzazioni **[!UICONTROL Osservatore]** non dispone dei diritti per utilizzare l&#39;opzione **[!UICONTROL Copia]**.

Per informazioni dettagliate sulle attività disponibili per le offerte e le cartelle, vedere [Operazioni con il contenuto della raccolta](/help/main/c-experiences/c-manage-content/assets-working.md).

#### Opzioni [!UICONTROL Offerta immagine]

Nella scheda **[!UICONTROL Offerte immagine]**, passa il puntatore del mouse sull&#39;offerta immagine o sulla cartella, quindi fai clic sull&#39;icona dell&#39;attività. Sono disponibili le seguenti opzioni:

* **[!UICONTROL Select]**
* **[!UICONTROL Download]**
* **[!UICONTROL Visualizza proprietà]**
* **[!UICONTROL Altre azioni]**
* **[!UICONTROL Modifica]**
* **[!UICONTROL Annota]**
* **[!UICONTROL Copia]**

Per informazioni dettagliate sulle attività disponibili per le offerte e le cartelle, vedere [Operazioni con il contenuto della raccolta](/help/main/c-experiences/c-manage-content/assets-working.md).

>[!NOTE]
>
>Le offerte di immagini non fanno parte del modello [Autorizzazioni utente Enterprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-manage-content.md}}
