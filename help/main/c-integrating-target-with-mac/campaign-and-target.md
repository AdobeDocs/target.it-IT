---
keywords: Panoramica e riferimento
description: Scopri come utilizzare Adobe [!DNL Target] con Adobe Campaign per ottimizzare il contenuto delle e-mail.
title: Integrare Target con Adobe Campaign
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 605b8fe4-e32f-43bc-9131-245008b655e1
TQID: https://experienceleague.adobe.com/RMW9ijj8UqzrDr1-PKwwfw5aWfH4YmtSi1HR7rLDSZ4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '422'
ht-degree: 29%
---
# Integrare [!DNL Target] con Adobe Campaign {#campaign-target-integration}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come [!DNL Target] e [!DNL Adobe Campaign] collaborano per ottimizzare il contenuto delle e-mail, incluse le limitazioni e i passaggi per includere un&#39;offerta [!DNL Target] in un messaggio e-mail.

>[!ENDSHADEBOX]

[!DNL Target] con [!DNL Adobe Campaign] ottimizza il contenuto delle e-mail. Un&#39;offerta di reindirizzamento viene creata in [!DNL Target] e [!DNL Adobe Campaign] gestisce le offerte e-mail. Ad esempio, è possibile visualizzare offerte diverse per i destinatari maschi e femmine.

## Funzionamento dell&#39;integrazione {#how-it-works}

L’integrazione avviene all’apertura dell’e-mail. Quando il cliente apre l&#39;e-mail, viene effettuata una chiamata a [!DNL Target] e viene visualizzata una versione dinamica del contenuto. Il contenuto è costituito da un’immagine statica supportata da tutti i browser. [!DNL Target] tiene traccia della reazione all&#39;offerta a livello di pubblico o di sessione e i dati sono disponibili nei report [!DNL Target].

[!DNL Target] può tenere traccia dei seguenti dati:

* Agente utente
* Indirizzo IP
* Posizione geografica
* Segmento associato all&#39;ID del visitatore in [!DNL Target] (soggetto ad approvazione legale)
* Dati dal data mart [!DNL Campaign]

Entrambe le soluzioni vengono utilizzate per impostare diverse parti dell’integrazione:

| Soluzione | Parte dell’integrazione |
|---|---|
| [!DNL Target] | La casella non elaborata e l’esperienza |
| [!DNL Campaign] | La consegna |

>[!NOTE]
>
>Quando utilizzi una rawbox e [!DNL Target], consulta l’importante avviso di sicurezza in [Creare elenchi di Consentiti che specificano gli host autorizzati per l’invio di chiamate mbox a Target](/help/main/administrating-target/hosts.md#allowlist).

## Limitazioni {#limitations}

L’integrazione presenta le seguenti limitazioni:

* Non è possibile personalizzare il contenuto, perché è possibile utilizzare solo un’immagine.
* Il tracciamento non è consolidato in [!DNL Adobe Campaign].
* Non esiste un’esperienza utente unificata.

## Prima di iniziare {#section_FF19BF1BCA064260930BF6C141313B0E}

Prima che [!DNL Adobe Campaign] venga utilizzato per impostare le offerte e-mail mirate, configura quanto segue in [!DNL Target]:

* Due o più offerte di reindirizzamento [!DNL Target]

  Vedi [Crea offerta di reindirizzamento](/help/main/c-experiences/c-manage-content/offer-redirect.md).

* Un&#39;attività [!DNL Target] con un&#39;esperienza per ogni offerta e la [metrica di successo](/help/main/c-activities/r-success-metrics/success-metrics.md) desiderata.

  Consulta [Reindirizza all’URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md).

Avvia l&#39;attività in [!DNL Target] prima di configurare la parte [!DNL Campaign] dell&#39;integrazione.

## Includi un&#39;offerta [!DNL Target] in un&#39;e-mail [!DNL Adobe Campaign] {#section_B201BBE27A704E18AF0D553F35695837}

Un&#39;offerta [!DNL Target] è inclusa in un&#39;e-mail in [!DNL Adobe Campaign] come immagine dinamica fornita da [!DNL Adobe Target].

1. Crea un&#39;e-mail in [!DNL Adobe Campaign].

1. In proprietà e-mail, fai clic su **[!UICONTROL Includi]** > **[!UICONTROL Immagine dinamica fornita da Adobe Target]**.

1. Seleziona l’immagine predefinita dalle risorse condivise.

1. Specifica la posizione (rawbox).

1. Aggiungi qualsiasi altro parametro decisionale, ad esempio il genere del destinatario.

1. Visualizza in anteprima l’e-mail, selezionando almeno un destinatario per ogni offerta (in questo caso, un uomo e una donna).

1. In [!DNL Campaign], definire il server Edge [!DNL Target] utilizzato per controllare l&#39;attività e il nome del tenant.

1. Specificare l&#39;account esterno utilizzato per [!DNL Adobe Experience Cloud], in modo che sia possibile accedere alle risorse in [!DNL Experience Cloud].

Per ulteriori informazioni, consultare la documentazione di [!DNL Adobe Campaign].

## Video: Integrare [!DNL Target] con [!DNL Campaign] {#video}

>[!VIDEO](https://video.tv.adobe.com/v/3508012?captions=ita)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-campaign-and-target.md}}
