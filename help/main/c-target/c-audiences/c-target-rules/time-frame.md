---
keywords: arco temporale;data di inizio;data di fine;date di inizio/fine;pianificazione di target;ripartizione settimanale;ripartizione giornaliera;ripartizione
description: Scopri come utilizzare le date e le ore di inizio e fine per eseguire il targeting degli utenti che visitano il sito durante un intervallo di tempo specifico.
title: Posso indirizzare l’attività a visitatori che visitano il mio sito in momenti specifici?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 814d545d-baee-4f8b-a2ed-ed68fceaeb7f
TQID: https://experienceleague.adobe.com/EilEXJtLuzmytW8OmhGbhOTfsVxx4WuTKfT6zgmFYdc
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '520'
ht-degree: 9%
---
# [!UICONTROL Arco temporale] {#time-frame}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come eseguire il targeting dei visitatori che accedono a un sito durante un intervallo di tempo specifico e come impostare pattern ricorrenti con la suddivisione settimanale e giornaliera.

>[!ENDSHADEBOX]

La categoria [!UICONTROL Intervallo di tempo] del generatore di tipi di pubblico aggiunge date e ore di inizio e fine in [!DNL Adobe Target] per eseguire il targeting degli utenti che visitano un sito durante un intervallo di tempo specifico. Le opzioni di ripartizione per settimana e per giorno creano pattern ricorrenti per il targeting di pubblico.

## Creare un pubblico per un intervallo di tempo {#create}

Crea il pubblico per mostrare il contenuto solo durante un periodo specifico o in giorni specifici della settimana e ore del giorno.

1. Nell&#39;interfaccia [!DNL Target], fare clic su **[!UICONTROL Tipi di pubblico]** > **[!UICONTROL Crea pubblico]**.

1. Assegna un nome al pubblico e aggiungi una descrizione facoltativa.

1. Trascina e rilascia **[!UICONTROL Intervallo di tempo]** nel riquadro generatore di pubblico.

   ![immagine target_timeframe_dialog](assets/target_timeframe_dialog.png)

1. Specifica le date e le ore **[!UICONTROL Inizio]** e **[!UICONTROL Fine]** per il pubblico.

   Lascia vuota la data di inizio per iniziare il targeting in base alla pianificazione dell’attività. Lascia vuota la data di fine per continuare a eseguire il targeting fino alla data e all’ora di fine dell’attività.

   Anche le date di inizio e di fine possono essere lasciate vuote. Questa funzionalità consente di utilizzare lo stesso pubblico in più attività (senza creare una copia del pubblico) controllando le date di inizio e di fine a livello di attività.

   >[!NOTE]
   >
   >Considera i seguenti aspetti:
   >
   >* Il fuso orario per le date di inizio e fine viene visualizzato come GMT +/- NN:NN, dove NN:NN è lo scostamento da GMT e riflette il fuso orario a livello di account anziché quello del visitatore. Ad esempio, il fuso orario della California viene visualizzato come GMT -08:00.
   >
   >* [!DNL Target] tipi di pubblico non prendono in considerazione le modifiche dell&#39;ora legale (DST). I tipi di pubblico devono essere salvati nuovamente manualmente per tenere conto delle modifiche dell’ora legale.

1. (Condizionale) Fai clic su **[!UICONTROL Imposta frequenza]** per impostare pattern ricorrenti, inclusi giorni della settimana e ore.

   ![Ripartizione settimanale e giornaliera](assets/week_and_day_parting.png)

   Le opzioni **[!UICONTROL Frequenza]** possono essere utilizzate, ad esempio, per visualizzare un&#39;opzione &quot;Chat ora&quot; ai visitatori solo durante i giorni e le ore in cui un call center dispone di personale.

   Seleziona uno o più giorni della settimana, quindi imposta gli orari di inizio e fine. Fai clic su **[!UICONTROL Aggiungi frequenza]** per specificare altri pattern.

   >[!NOTE]
   >
   >Il fuso orario per **[!UICONTROL Ripartizione settimanale e giornaliera]** viene visualizzato come GMT +/- NN:NN, dove NN:NN è lo scostamento da GMT e riflette il fuso orario a livello di account anziché quello del visitatore. Ad esempio, il fuso orario di California per Ora legale Pacifico viene visualizzato come GMT -07:00.

1. (Facoltativo) Imposta regole aggiuntive per il pubblico.

   Il passaggio 5 può essere ripetuto per ogni regola.

1. Fai clic su **[!UICONTROL Fine]**.

## Esempio {#example}

Utilizzando la funzionalità [tipi di pubblico combinati ad hoc](/help/main/c-target/combining-multiple-audiences.md#combine-audiences), è possibile indirizzare gli utenti che spendono meno su contenuti specifici nei tre giorni precedenti al Black Friday e su altri contenuti dopo il Black Friday.

## Video di formazione {#training-video}

+++ Creazione di un pubblico

Questo video include informazioni sull’utilizzo delle categorie di pubblico:

* Creazione di un pubblico
* Definizione delle categorie di pubblico

>[!VIDEO](https://video.tv.adobe.com/v/3507776?captions=ita)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-time-frame.md}}
