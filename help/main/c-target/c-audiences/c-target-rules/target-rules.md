---
keywords: Targeting;categorie di targeting;condizioni di targeting;Audience Manager;parametri di profilo personalizzati;profilo visitatore;parametri utente personalizzati;regole di targeting
description: Scopri come utilizzare le categorie (come Browser, Geo, Rete, Sistema operativo, Profilo visitatore) per eseguire il targeting del contenuto.
title: Introduzione alle categorie di pubblico
feature: Audiences
role: User
level: Beginner
exl-id: 37d6435d-4139-47c5-a871-6595e089d052
TQID: https://experienceleague.adobe.com/gdwPSImsbXfvaX2Z4bL9-hGyLwo0b0q-At0fokUfYN8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '431'
ht-degree: 11%
---
# Introduzione alle categorie di pubblico {#get-started-categories}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come indirizzare i visitatori alle categorie del generatore di pubblico, come vengono combinate le regole e come cercare e ordinare l&#39;elenco dei tipi di pubblico.

>[!ENDSHADEBOX]

[!DNL Adobe Target] può eseguire il targeting su uno qualsiasi degli attributi di categoria. Per creare regole di targeting (o gruppi) per ciascun attributo, trascina e rilascia gli attributi desiderati nel riquadro di audience builder.

![Attributi per il pubblico](/help/main/c-target/c-audiences/assets/attributes.png)

Quando viene selezionata una particolare categoria, è possibile applicare una o più condizioni di targeting. Ad esempio, nella categoria **[!UICONTROL Geo]**, definisci una regola come City=San Francisco. Dopo aver creato una regola, fai clic su **[!UICONTROL Fine]**. Accanto al collegamento di targeting per il livello di destinazione viene visualizzato un riepilogo della regola.

## Combinare condizioni e regole {#combine-rules}

È possibile perfezionare una regola aggiungendo più condizioni o creando regole aggiuntive in altre categorie:

* **Più valori in una categoria:** L&#39;aggiunta di più valori crea una condizione OR. Per soddisfare la condizione di targeting, il visitatore deve corrispondere solo a uno dei valori. Per condizioni E sullo stesso parametro, crea un target con espressione personalizzato.
* **Regole per le categorie:** Le regole create per le categorie vengono combinate con l&#39;operatore AND. Ad esempio, per eseguire il targeting solo degli utenti Firefox di San Francisco che accedono al sito da Google, imposta la categoria **[!UICONTROL Geo]** per il targeting degli utenti di San Francisco, la categoria **[!UICONTROL Browser]** per il targeting degli utenti che utilizzano Firefox e la categoria **[!UICONTROL Origini traffico]** per il targeting degli utenti provenienti da **[!UICONTROL Da Google]**. Per creare regole di targeting complesse che includono operazioni OR tra le categorie, crea un target di espressione.

## Parametri del profilo di destinazione {#profile-parameters}

È inoltre possibile eseguire il targeting di parametri di profilo personalizzati e parametri `user.`. Quando aggiungi un pubblico, trascina e rilascia **[!UICONTROL Profilo visitatore]**, quindi scegli il parametro da utilizzare per eseguire il targeting dell&#39;attività. Se il parametro desiderato non viene visualizzato, significa che non è stato attivato da una mbox.

## Cerca e ordina l’elenco dei tipi di pubblico {#search-sort}

Utilizza la casella di ricerca per cercare nell&#39;elenco **[!UICONTROL Tipi di pubblico]**. Una ricerca può utilizzare qualsiasi parte del nome di un pubblico o una stringa specifica racchiusa tra virgolette.

L&#39;elenco **[!UICONTROL Pubblico]** può essere ordinato in base al nome del pubblico o alla data dell&#39;ultima modifica. Per ordinare in base al nome o alla data, fai clic sull’intestazione di colonna, quindi seleziona per visualizzare i tipi di pubblico in ordine crescente o decrescente.

## Video di formazione {#training-video}

+++ Creazione di un pubblico

Questo video include informazioni sull’utilizzo delle categorie di pubblico:

* Creazione di un pubblico
* Definizione delle categorie di pubblico

>[!VIDEO](https://video.tv.adobe.com/v/3507776?captions=ita)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-target-rules.md}}
