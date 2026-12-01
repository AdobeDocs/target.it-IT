---
keywords: ajo;adobe percorsi optimizer;adobe percorsi optimizer integrazione target;recommendations;target recommendations;integrazione
description: Integrare [!DNL Adobe Target Recommendations] con [!DNL Adobe Journey Optimizer].
title: Integrare Target Recommendations e Adobe Journey Optimizer
feature: Integrations
role: User
level: Intermediate
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
badgeBeta: label="Beta" type="Informative" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=it#beta newtab=true" tooltip="Quali sono le funzionalità di Beta in [!DNL Adobe Target]."
hide: true
hidefromtoc: true
exl-id: 81bbbd51-47fc-4e23-a1cb-7c18fea1c159
TQID: https://experienceleague.adobe.com/JA--Ll80bDZwn9WtGqIb-z3YxyJLOvOYPzuhZeKA17w
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '701'
ht-degree: 3%
---
# Integrare [!DNL Adobe Target Recommendations] e [!DNL Adobe Journey Optimizer] {#recs-ajo-integration}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come [!DNL Adobe Target Recommendations] si integra con [!DNL Adobe Journey Optimizer], inclusi i requisiti e i casi d&#39;uso di esempio.

>[!ENDSHADEBOX]

Questa pagina fornisce casi d&#39;uso e indicazioni per l&#39;integrazione di [!DNL Adobe Target Recommendations] con [!DNL Adobe Journey Optimizer], al fine di fornire esperienze cliente connesse, contestuali e personalizzate.

L’integrazione aiuta a promuovere più conversioni e mostra l’impatto dei messaggi e-mail che contengono consigli personalizzati.

## Requisiti {#requirements}

I seguenti requisiti si applicano all&#39;integrazione di [!DNL Target Recommendations] e [!DNL Adobe Journey Optimizer].

| Requisito | Dettagli |
|---|---|
| [!DNL Adobe Target] | [[!DNL Adobe Target Premium]](/help/main/c-intro/intro.md#premium) implementato utilizzando [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}. Questa funzione non è disponibile con una licenza [!DNL Target Standard] o quando [!DNL Target] è implementato con at.js o altri SDK [!DNL Target]. |
| [!DNL Adobe Journey Optimizer] | [[!DNL Adobe Journey Optimizer]](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/ajo-home){target=_blank}. |

## Casi d’uso di esempio {#sample-use-cases}

I seguenti casi di utilizzo sono alcuni dei possibili casi di utilizzo per l&#39;integrazione di [!DNL Target Recommendations] con [!DNL Adobe Journey Optimizer].

### E-mail personalizzata dopo l’abbandono del carrello

[!DNL Adobe Journey Optimizer] invia un&#39;e-mail personalizzata dopo l&#39;abbandono del carrello. Questo caso d’uso si basa sulla visita di un cliente a un sito web, sul posizionamento di articoli nel carrello e sulla successiva uscita dal sito senza completare la procedura di acquisto.

Dopo un determinato periodo, forse alcune ore o un giorno, un&#39;azione personalizzata in [!DNL Journey Optimizer] effettua una chiamata a [!DNL Target Recommendations] per determinare il contenuto del carrello abbandonato utilizzando un algoritmo di [consigli basati su carrello](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md). [!DNL Journey Optimizer] invia quindi al visitatore un&#39;e-mail personalizzata per ricordare che il processo di acquisto non è stato completato, insieme a immagini e collegamenti agli elementi abbandonati.

Ad esempio, un visitatore visita il sito web di un’azienda di abbigliamento e inserisce due cappotti invernali e una felpa nel carrello. Il visitatore viene quindi distratto e lascia il sito web, oppure non è sicuro degli acquisti e chiude il browser o l’app.

### Invia un messaggio e-mail in blocco dopo le visite al sito per ricordare ai visitatori quali elementi sono stati visualizzati

[!DNL Adobe Journey Optimizer] invia un&#39;e-mail in blocco dopo le visite al sito per ricordare ai visitatori quali elementi sono stati visualizzati. Questo caso d’uso si basa sui visitatori che visitano un sito web, visualizzano vari elementi e poi abbandonano il sito o l’app senza inserire elementi nel carrello.

Dopo un periodo specificato, un&#39;azione personalizzata in [!DNL Journey Optimizer] effettua una chiamata a [!DNL Target Recommendations] per determinare gli elementi visualizzati da ogni visitatore, utilizzando l&#39;identificatore [!DNL Adobe Experience Cloud Identifier] (ECID) di ogni visitatore, il profilo [!DNL Target] del visitatore e un algoritmo [basato sull&#39;utente](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md). [!DNL Adobe Journey Optimizer] invia quindi a ogni membro del pubblico qualificato un&#39;e-mail personalizzata con immagini e collegamenti agli elementi visualizzati dal visitatore, per chiedere a quest&#39;ultimo di tornare e fare un acquisto.

In questo scenario, l&#39;**[!UICONTROL ID visitatore di Experience Cloud]** (ECID) e il contenuto del profilo [!DNL Target] di ciascun visitatore vengono utilizzati per generare il consiglio in base all&#39;algoritmo visualizzato di recente.

Ad esempio, un visitatore visita un sito web per la vendita al dettaglio e visualizza diversi orologi. Il profilo [!DNL Target] di questo visitatore è stato aggiornato con un elenco degli orologi visualizzati. Utilizzando ECID e il profilo [!DNL Target] del visitatore, [!DNL Target] invia il consiglio a [!DNL Journey Optimizer]. [!DNL Journey Optimizer] invia quindi un messaggio e-mail contenente immagini e collegamenti agli orologi visualizzati dal visitatore, utilizzando l&#39;algoritmo visualizzato di recente. Un altro visitatore riceve un messaggio e-mail personalizzato contenente immagini e collegamenti agli elementi visualizzati dal visitatore. Ogni messaggio e-mail è personalizzato per ogni visitatore.

### E-mail in blocco a visitatori qualificati dopo le visite al sito per suggerire articoli popolari

[!DNL Adobe Journey Optimizer] invia un&#39;e-mail in blocco ai visitatori qualificati dopo le visite al sito per suggerire gli elementi più popolari. Questo caso d’uso si basa sulla visita di un visitatore a un sito web, ma non sulla visualizzazione di elementi particolari. L’e-mail viene inviata in blocco a tutti i visitatori idonei per un determinato pubblico.

Ad esempio, un visitatore non visualizza alcun orologio particolare. Forse il visitatore ha semplicemente fatto clic intorno al sito e ha visualizzato pagine di categorie o post di blog. Di conseguenza, il profilo [!DNL Target] non contiene informazioni specifiche sugli elementi visualizzati di recente. In questa situazione, [!DNL Target Recommendations] utilizza un [consiglio di backup](/help/main/c-recommendations/c-algorithms/backup-recs.md) in modo che [!DNL Journey Optimizer] possa inviare un&#39;e-mail con immagini e collegamenti agli elementi più popolari sul sito Web, per ottenere il ritorno del visitatore ed eventualmente effettuare un acquisto.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-recs-ajo-integration.md}}
