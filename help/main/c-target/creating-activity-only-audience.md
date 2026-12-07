---
keywords: pubblico;regole pubblico;creare pubblico;creazione di pubblico;solo attività;per una sola attività;ad hoc
description: Scopri come creare in Adobe Target tipi di pubblico per sola attività utilizzati in una sola attività.
title: Creare un pubblico per sola attività
feature: Audiences
role: User
level: Intermediate
exl-id: 5fe0507a-75d1-47bc-a941-8c8eeeaf3b75
TQID: https://experienceleague.adobe.com/IWQT8Lw7uXxY8znUlzOIB-92M2sdjvMj91Ut-gAvZVU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '499'
ht-degree: 15%
---
# Creare un pubblico per sola attività {#activity-only-audience}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare un pubblico utilizzato solo in un&#39;attività e cosa considerare quando si lavora con tipi di pubblico per sola attività.

>[!ENDSHADEBOX]

I tipi di pubblico per sola attività vengono creati nel flusso di lavoro guidato in tre passaggi di [!DNL Adobe Target] durante la creazione di un&#39;attività. Questi tipi di pubblico specifici possono essere riutilizzati all&#39;interno della stessa attività, ma non sono memorizzati nella **[!UICONTROL Libreria tipi di pubblico]**, pertanto non possono essere utilizzati da altre attività.

I tipi di pubblico per sola attività forniscono i seguenti vantaggi:

* Sono utili quando un pubblico è necessario una sola volta. Evitano che la **[!UICONTROL Libreria tipi di pubblico]** sia riempita di tipi di pubblico che non verranno mai più utilizzati.
* Non sono visibili nella **[!UICONTROL Libreria tipi di pubblico]**, pertanto sono protetti da modifiche indesiderate da parte di altri utenti dell&#39;organizzazione.

## Creare un pubblico per sola attività {#create}

Crea un pubblico per sola attività quando il pubblico è necessario solo in una attività, in modo che non venga memorizzato nella **[!UICONTROL Libreria tipi di pubblico]** e non possa essere modificato da altri utenti dell&#39;organizzazione.

1. Durante la creazione di una [attività](/help/main/c-activities/activities.md), nella pagina **[!UICONTROL Targeting]**, seleziona il pubblico e fai clic su **[!UICONTROL Sostituisci pubblico]** nel menu del riquadro a destra.

   ![Opzione Sostituisci pubblico](assets/edit_audience.png)

1. Fai clic su **[!UICONTROL Crea pubblico]**.

1. Fare clic su **[!UICONTROL Solo questa attività]**.

   ![Opzione solo questa attività](assets/activity-only-aud.png)

1. Inserisci un nome descrittivo per il pubblico.

1. Trascina e rilascia gli attributi desiderati nel generatore di pubblico.

   Le regole consentono di limitare il pubblico a un sottoinsieme dei visitatori del sito. Ogni tipo di regola ha i propri parametri. Per ulteriori informazioni, consulta [Categorie di pubblico](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories).

1. Fai clic su **[!UICONTROL Fine]**.

## Considerazioni {#considerations}

Quando lavori con tipi di pubblico per sola attività, tieni presenti le seguenti informazioni.

### Dove vengono creati tipi di pubblico per sola attività {#where-created}

* I tipi di pubblico per sola attività possono essere creati nel **[!UICONTROL Compositore esperienza visivo]** o nel **[!UICONTROL Compositore esperienza basato su moduli]**. Questa funzionalità sostituisce le regole di ottimizzazione delle versioni precedenti di [!DNL Target].
* I perfezionamenti per le attività esistenti vengono trasferiti ai tipi di pubblico per sola attività.
* Una volta salvato il pubblico, non è possibile modificare il tipo di pubblico (solo libreria o attività).

### Stato e visibilità {#status}

* I tipi di pubblico per sola attività hanno lo stato **[!UICONTROL Usato]** o **[!UICONTROL Non utilizzato]**. I tipi di pubblico per sola attività non utilizzati vengono visualizzate finché l’attività non viene salvata. Se un pubblico viene lasciato inutilizzato durante il salvataggio dell’attività, un messaggio di avviso indica che i tipi di pubblico non utilizzati per sola attività verranno eliminati.
* I dettagli della definizione del pubblico possono essere visualizzati su una scheda a comparsa accessibile dal selettore del pubblico, senza aprire il pubblico.

### Combinare tipi di pubblico ed escludere regole {#combine-exclude}

* Più tipi di pubblico possono essere [combinati](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) per creare un pubblico per sola attività.
* I tipi di pubblico per sola attività non supportano le regole di esclusione. Le seguenti alternative consentono l’utilizzo di regole di esclusione:

  * [Crea e utilizza un pubblico della libreria](/help/main/c-target/c-audiences/create-audience.md) invece di un pubblico per sola attività.
  * [Combina più](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) (fino a 20) tipi di pubblico della libreria in un pubblico per sola attività. Quando si combinano tipi di pubblico, è possibile utilizzare le regole di inclusione ed esclusione nei singoli tipi di pubblico della libreria anche quando il pubblico combinato viene salvato come pubblico per sola attività.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-creating-activity-only-audience.md}}
