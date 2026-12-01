---
keywords: ottimizzazione;personalizzazione;adobe percorsi optimizer;ajo;casi d'uso;scenari;aggiungere contenuto;nascondere contenuto;aggiungere componenti;nascondere componenti;optimization;personalization;adobe optimizer;ajo;use case;scenarios;add content;hide content;add components;hide components
description: Scopri come aggiungere o nascondere componenti nella pagina Web utilizzando [!DNL Adobe Journey Optimizer].
title: Aggiungere O Nascondere Componenti Alla Pagina Web In [!DNL Adobe Journey Optimizer]
badgeBeta: label="Beta" type="Informative" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=it#beta newtab=true" tooltip="Quali sono le funzionalità di Beta in [!DNL Adobe Target]."
feature: Integrations
role: User
level: Intermediate
hide: true
hidefromtoc: true
exl-id: 8c4fba88-908e-4742-ac4b-bdf7f4c882db
TQID: https://experienceleague.adobe.com/sTvR771HCE-lkk9Fg7wXkP2p2ORPYehO23d76hVCOZU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '697'
ht-degree: 2%
---
# Aggiungere o nascondere componenti alla pagina web

Questo caso d&#39;uso consente di sbloccare i segreti per testare le modifiche effettive al contenuto A/B in [!DNL Adobe Journey Optimizer].

In questo caso d&#39;uso viene illustrato come eseguire attività familiari, ad esempio test A/B con un&#39;attività Test [A/B](/help/main/c-activities/t-test-ab/test-ab.md), utilizzando [!DNL Journey Optimizer] anziché [!DNL Adobe Target].

Questo caso d&#39;uso è progettato per dimostrare come eseguire attività familiari che potrebbero essere state eseguite utilizzando [!DNL Adobe Target], test A/B utilizzando un&#39;[attività Test A/B](/help/main/c-activities/t-test-ab/test-ab.md), ma utilizzando [!DNL Journey Optimizer].

## Vantaggi e valore

* **Migliora il coinvolgimento degli utenti**: attira l&#39;attenzione degli utenti con una progettazione di pagina ottimizzata che evidenzia informazioni rilevanti, come le promozioni.
* **Migliore individuabilità**: posizionamento strategico di nuovi componenti o contenuti nelle app Web o mobili per semplificare le azioni e migliorare la navigazione.
* **Aumento di punti di contatto aggiuntivi**: guida efficacemente gli utenti verso eventi di conversione e obiettivi per accelerare l&#39;impatto aziendale.

## Scenari possibili

* Una società di servizi finanziari prevede di aggiungere una nuova sezione sulla sua homepage per accedere rapidamente al calcolatore del prestito, riducendo i tempi di ricerca e aumentando le applicazioni di prestito.

* Un’azienda di abbigliamento ha aumentato le conversioni aggiungendo un nuovo pulsante call-to-action sulla sua pagina web.

## Passaggi

>[!NOTE]
>
>Le istruzioni in questa sezione evidenziano i passaggi necessari per modificare un’immagine e utilizzare gli attributi del profilo per personalizzare i messaggi di testo. Per ulteriori informazioni sulle opzioni disponibili nel Web Designer [!DNL Journey Optimizer], vedere [Utilizzare il Web Designer](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/channels/web/author-web-pages/web-visual-editor){target=_blank} nella *documentazione di Journey Optimizer*.
>
>Il video nella parte inferiore della pagina è particolarmente utile.

Per aggiungere o nascondere componenti nella pagina Web, effettua le seguenti operazioni:

1. In [!DNL Adobe Journey Optimizer], fai clic su **Campagne** nella barra a sinistra per visualizzare la pagina [!UICONTROL Campagne].

   ![Pagina di destinazione di Adobe Journey Optimizer con scheda Campagne evidenziata.](/help/main/c-integrating-target-with-mac/ajo/assets/ajo-landing-page.png)

1. Fai clic su **[!UICONTROL Crea campagna]** nell&#39;angolo superiore destro della pagina [!UICONTROL Campagne].

1. Seleziona **[!UICONTROL Pianificato - Marketing]** (impostazione predefinita), quindi fai clic su **Crea** per visualizzare la pagina dei dettagli di [!UICONTROL Campaign].

   ![Pagina dettagli campagna in Adobe Journey Optimizer](/help/main/c-integrating-target-with-mac/ajo/assets/campaign-details.png)

1. Nella sezione **[!UICONTROL Proprietà]**, fornisci un nome descrittivo e una descrizione facoltativa per la campagna.

1. (Condizionale) Nella sezione **[!UICONTROL Pubblico]**, fai clic su **[!UICONTROL Seleziona pubblico]** e scegli il pubblico desiderato.

   Per questo caso d&#39;uso, puoi attivare la campagna per [!UICONTROL Tutti i visitatori] (impostazione predefinita).

1. Nella sezione **[!UICONTROL Azione]**, scegli **[!UICONTROL Web]** dall&#39;elenco a discesa **[!UICONTROL Azione]**, quindi seleziona o crea una nuova configurazione Web.

   Una configurazione web, o superficie di canale, è una configurazione definita da un amministratore di sistema. La configurazione web contiene tutti i parametri tecnici per l’invio del messaggio, ad esempio il parametro di intestazione, il sottodominio, le app mobili e così via.

   Per ulteriori informazioni, vedere [Configurare le superfici di canale](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/configuration/channel-surfaces#set-up-channel-surfaces){target=_blank} nella *documentazione di Journey Optimizer*.

1. Nella sezione **[!UICONTROL Azione]**, fai clic su **[!UICONTROL Modifica contenuto]** per aprire il sito Web nella finestra di progettazione Web [!DNL Journey Optimizer].

   ![Pagina di destinazione dello yoga sul sito Web LUMA](/help/main/c-integrating-target-with-mac/ajo/assets/luma-yoga-landing.png)

1. Per aggiungere un elemento nascosto, fare clic su **[!UICONTROL Modifica pagina Web]** nella barra a destra.

1. Fai clic sull&#39;elemento che desideri nascondere, quindi fai clic sul pulsante [!UICONTROL Nascondi] nella barra a destra.

   Nella barra a destra viene visualizzata l’opzione che è possibile eseguire sull’elemento selezionato. Queste opzioni variano a seconda dell’elemento selezionato.

   ![Nascondi pulsante elemento](/help/main/c-integrating-target-with-mac/ajo/assets/hide-element.png)

1. Fare clic sulla freccia indietro nell&#39;angolo superiore sinistro per tornare al Web Designer.

   ![Freccia indietro](/help/main/c-integrating-target-with-mac/ajo/assets/back-arrow.png)

1. Fai clic su **[!UICONTROL Rivedi per attivare]**, verifica che tutto appaia come previsto, quindi fai clic su **Attiva**.

## Visualizzazione dei rapporti

Fai clic sul pulsante [!UICONTROL Rapporti], quindi fai clic sul periodo di reporting desiderato:

* [!UICONTROL Visualizza report completo]
* [!UICONTROL Visualizza report delle ultime 24 ore]

Per ulteriori informazioni, vedere [Introduzione alla nuova interfaccia di reporting](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/channel-report/report-gs-cja){target=_blank} nella *documentazione di Journey Optimizer*.

>[!MORELIKETHIS]
>
>[Utilizzare la finestra di progettazione Web](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/channels/web/author-web-pages/web-visual-editor){target=_blank} nella *documentazione di Journey Optimizer*
>[Crea una campagna](https://experienceleague.adobe.com/en/docs/journey-optimizer-learn/tutorials/create-campaigns/create-a-campaign){target=_blank} in *Esercitazioni Journey Optimizer*

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-add-hide-content-using-ajo.md}}
