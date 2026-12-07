---
keywords: profilo visitatore;targeting profilo visitatore
description: Scopri come creare tipi di pubblico in [!DNL Adobe Target] per eseguire il targeting dei visitatori che soddisfano parametri di profilo specifici, come visitatori nuovi o di ritorno, affinità tra categorie e altro ancora.
title: Profilo visitatore
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: aca45b80-660d-4b8e-a0d7-84627b8fd77b
TQID: https://experienceleague.adobe.com/lGNJLzHHa7aBUY3ZzJUU-9I8aPNsZgye1zmnN2mGHc4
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
source-wordcount: '285'
ht-degree: 16%
---
# Profilo visitatore {#visitor-profile}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare tipi di pubblico rivolti ai visitatori che soddisfano parametri di profilo specifici.

>[!ENDSHADEBOX]

La categoria [!UICONTROL Profilo visitatore] del generatore di pubblico in [!DNL Adobe Target] è destinata ai visitatori che soddisfano parametri di profilo specifici, ad esempio visitatori nuovi o di ritorno, affinità tra categorie e altro ancora. I parametri del profilo del visitatore vengono trasmessi tramite mbox (profilo).

1. Nell&#39;interfaccia [!DNL Target], fare clic su **[!UICONTROL Tipi di pubblico]** > **[!UICONTROL Crea pubblico]**.

1. Assegna un nome al pubblico e aggiungi una descrizione facoltativa.

1. Trascina e rilascia **[!UICONTROL Profilo visitatore]** nel riquadro generatore di pubblico.

   ![Categoria profilo visitatore nel generatore di pubblico](assets/target_visitor_profile.png)

1. Fare clic su **[!UICONTROL Select]** e quindi selezionare una delle opzioni seguenti. Puoi eseguire il targeting dei visitatori nuovi o di ritorno, oppure includere tutti gli utenti.

   * **[!UICONTROL Nuovo visitatore]**
   * **[!UICONTROL Visitatore di ritorno]**
   * **[!UICONTROL In Altri Test]**
   * **[!UICONTROL Non In Altri Test]**
   * **[!UICONTROL Prima pagina della sessione]**
   * **[!UICONTROL Non prima pagina della sessione]**
   * **[!UICONTROL Affinità tra categorie]**

   Un profilo visitatore viene creato nella memoria Edge locale per ogni chiamata mbox con nuovo `mboxPC`. Dopo 30 minuti di inattività, il profilo viene salvato nel database [!DNL Target] ed è accessibile da altri server Edge.

   Quando un visitatore del sito accede a metà sessione e ottiene un `3rdpartyId`, tutti gli attributi di profilo precedentemente caricati associati a `3rdPartyId` sono immediatamente disponibili.

   È inoltre possibile eseguire il targeting di parametri di profilo personalizzati e parametri `user.`. Scegli il parametro da utilizzare per eseguire il targeting dell’attività. Se il parametro desiderato non viene visualizzato, significa che non è stato attivato da una mbox.

   ![Categoria profilo visitatore nel generatore di pubblico](assets/target_visitor_profile_2.png)

1. (Facoltativo) Imposta regole aggiuntive per il pubblico.
1. Fai clic su **[!UICONTROL Fine]**.

## Video di formazione {#training-video}

+++ Creazione di un pubblico

Questo video include informazioni sull’utilizzo delle categorie di pubblico:

* Creazione di un pubblico
* Definizione delle categorie di pubblico

>[!VIDEO](https://video.tv.adobe.com/v/3507776?captions=ita)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-visitor-profile.md}}
