---
keywords: pubblico;propensione;attributo di profilo;confrontare;confronto;creare pubblico;creazione di pubblico
description: Scopri come definire un pubblico per confrontare due attributi di profilo.
title: È possibile confrontare due attributi di profilo da utilizzare nei tipi di pubblico?
feature: Audiences
role: User
level: Intermediate
exl-id: 033e90f1-5a05-4fce-a520-68826860a908
TQID: https://experienceleague.adobe.com/ri17ME4xHa-HoBjcwOg4fnG7QwIoy2r9Pa3-tB-ECJ8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '447'
ht-degree: 25%
---
# Creare un pubblico per il confronto degli attributi di profilo {#profile-attribute-comparison-audience}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come definire un pubblico che confronta dinamicamente i valori di due attributi di profilo.

>[!ENDSHADEBOX]

Definisci un pubblico in [!DNL Adobe Target] per confrontare due attributi di profilo, per la [Libreria tipi di pubblico](/help/main/c-target/c-audiences/audiences.md) o come [pubblico per sola attività](/help/main/c-target/creating-activity-only-audience.md). Operatori quali maggiore di, minore o uguale a confrontano dinamicamente i valori di due attributi di profilo diversi.

>[!NOTE]
>
>Questa funzionalità è disponibile solo per la categoria [**[!UICONTROL Profilo visitatore]**](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md#visitor-profile).

## Quando utilizzare un confronto degli attributi di profilo {#when-to-use}

Se una delle regole di un pubblico utilizza la categoria **[!UICONTROL Profilo visitatore]**, la regola può essere basata su un valore specifico di un attributo del profilo visitatore oppure può confrontare il valore di tale attributo con un altro attributo del profilo visitatore.

Ad esempio, una società di mobili ha caricato due punteggi di tendenza del cliente in [!DNL Target]:

* Probabilità di acquisto di mobili per la sala da pranzo nei prossimi 90 giorni
* Probabilità di acquisto di mobili per il soggiorno nei prossimi 90 giorni

Un pubblico può essere definito come la propensione ad acquistare mobili per la sala da pranzo che è maggiore della propensione ad acquistare mobili per il soggiorno. [!DNL Target] confronta quindi dinamicamente i punteggi di propensione per la sala da pranzo e il soggiorno di un visitatore specifico per determinare se quel visitatore è idoneo per questo pubblico.

Per ulteriori informazioni, vedere [Metodi per immettere i dati in Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=it){target=_blank}.

## Creare un pubblico per il confronto degli attributi di profilo {#create}

Crea il pubblico per confrontare dinamicamente due attributi del profilo visitatore, in modo che i visitatori si qualifichino in base a come i propri valori si relazionano tra loro.

1. Fai clic su **[!UICONTROL Tipi di pubblico]** > **[!UICONTROL Crea pubblico]**.
1. Assegna un nome al pubblico e aggiungi una descrizione facoltativa.
1. Trascina e rilascia **[!UICONTROL Profilo visitatore]** nel riquadro generatore di pubblico.
1. Scegliere un attributo dall&#39;elenco a discesa **[!UICONTROL Profilo visitatore]**.

   ![Punteggio tendenza 1](assets/propensity_score_1.png)

1. Scegli il valutatore.

   ![Punteggio tendenza 2](assets/propensity_score_2.png)

1. Dall&#39;elenco a discesa **[!UICONTROL Scegli il tipo di confronto]**, scegli **[!UICONTROL Attributo]**.

   Il tipo di confronto &quot;valore statico&quot; confronta l’attributo del profilo del visitatore con valori specifici.

   ![Punteggio tendenza 3](assets/propensity_score_3.png)

   >[!NOTE]
   >
   >Le categorie di profilo visitatore predefinite, ad esempio Nuovo visitatore o Visitatore di ritorno, supportano solo l’opzione del valore statico. Le opzioni di confronto dinamiche non sono disponibili per le categorie predefinite. Gli altri esempi in cui le opzioni di confronto dinamiche non sono disponibili includono “Prima pagina di sessione”, “Non in altri test”, “Diverso dalla prima pagina di sessione” e “Affinità categoria”.

1. Scegliere l&#39;attributo aggiuntivo da confrontare con quello iniziale.

   ![immagine propensity_score_4](assets/propensity_score_4.png)

1. Fai clic su **[!UICONTROL Fine]**.

## Video di formazione {#training-video}

+++ Confronto degli attributi del profilo

Per ulteriori informazioni e uno scenario in cui può essere utilizzata questa funzione, guarda il video seguente:

>[!VIDEO](https://video.tv.adobe.com/v/329907?captions=ita)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-creating-a-profile-attribute-comparison-audience.md}}
