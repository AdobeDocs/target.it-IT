---
keywords: parametri personalizzati;parametri personalizzati di target;targetpageparams;parametri mbox di targeting
description: Scopri come passare parametri personalizzati a [!DNL Adobe Target] per l'utilizzo in tipi di pubblico.
title: Posso indirizzare i visitatori in base a parametri personalizzati?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f0669888-6b9e-4738-9ed4-0418ea56fffa
TQID: https://experienceleague.adobe.com/IiMsTLXIYWfd8vXInIfyQtFZ4RDNTe28bPfvqFgi77U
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
source-wordcount: '572'
ht-degree: 11%
---
# Parametri personalizzati {#custom-parameters}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare un pubblico in base ai parametri personalizzati passati a [!DNL Adobe Target] e cosa considerare per il targeting.

>[!ENDSHADEBOX]

I parametri personalizzati sono parametri mbox in [!DNL Adobe Target]. Eventuali parametri mbox passati alle mbox o passati con la funzione `targetPageParams` vengono visualizzati nella categoria **[!UICONTROL Personalizzati]** per l&#39;utilizzo in audience. Per ulteriori informazioni, consulta [Trasmettere i parametri a una mbox globale](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=it){target=_blank}.

Durante la creazione di un pubblico personalizzato basato su un parametro mbox, `mboxParameter` non richiede più di specificare `mboxName`. Il nome dell’elemento mbox è ora facoltativo. Questa modifica consente di utilizzare parametri da più mbox o di fare riferimento a un parametro che non è ancora stato registrato sul bordo.

## Creare un pubblico in base a un parametro personalizzato {#create}

Crea il pubblico per indirizzare i visitatori in base al valore di un parametro mbox, indipendentemente dalla mbox che lo trasmette.

1. Nell&#39;interfaccia [!DNL Target], fare clic su **[!UICONTROL Tipi di pubblico]** > **[!UICONTROL Crea pubblico]**.

1. Assegna un nome al pubblico e aggiungi una descrizione facoltativa.

1. Trascina e rilascia **[!UICONTROL Personalizzato]** nel riquadro generatore di pubblico, quindi seleziona il parametro desiderato in uno dei seguenti modi:

   * Select un nome di parametro dall&#39;elenco, iniziare a digitare i primi caratteri del nome del parametro o digitare il nome completo del parametro.
   * Se il nome della mbox è noto ma non il nome del parametro, utilizza l&#39;elenco a discesa **[!UICONTROL Filtra per]** per filtrare in base a una mbox nota che trasmette il parametro desiderato.

   Con entrambi i metodi di selezione, non esiste alcun collegamento tra mbox e il parametro. Il pubblico funziona in base al parametro su tutte le mbox che trasmettono tale parametro. Se viene modificato un pubblico esistente, i criteri di filtro vengono visualizzati con il nome mbox fornito durante la creazione.

   >[!NOTE]
   >
   >La mbox selezionata dall&#39;elenco a discesa **[!UICONTROL Filtra per]** non viene salvata durante la creazione dell&#39;attività. Questa opzione filtra solo i parametri in base alla mbox selezionata.

1. Scegli un valutatore:

   * Per confrontare i valori: Contiene (senza distinzione maiuscole/minuscole), Non contiene (senza distinzione maiuscole/minuscole), È uguale a, Non uguale a, È maggiore di, È maggiore o uguale a, È minore di, È minore o uguale a, Inizia con, Termina con.
   * Per verificare se un parametro o il relativo valore esiste: il parametro è presente, il parametro non è presente, il parametro è presente, il parametro non è presente, il parametro o il valore non è presente.

   ![Parametro per pubblico Personalizzato](assets/custom.png)

1. Immetti ogni valore su una nuova riga.

1. (Facoltativo) Imposta regole aggiuntive per il pubblico.

1. Fai clic su **[!UICONTROL Fine]**.

## Scheda Definizione pubblico {#definition-card}

Nella scheda a comparsa [dettagli definizione](/help/main/c-target/c-audiences/audiences.md#section_11B9C4A777E14D36BA1E925021945780) del pubblico viene visualizzato il nome del parametro nella sezione **[!UICONTROL Rules]**. Non esiste un riferimento al mbox utilizzato per il filtraggio.

>[!NOTE]
>
>Per i tipi di pubblico personalizzati creati prima della versione 18.5.1 di [!DNL Target] (22 maggio 2018), i nomi mbox non vengono visualizzati nella scheda a comparsa di definizione del pubblico. Salva nuovamente il pubblico personalizzato per mostrare il nome mbox nella scheda.

## Considerazioni {#considerations}

* I tipi di pubblico e le attività vengono valutati per una mbox specifica. Ad esempio, se la mbox globale trasmette un determinato parametro, ma la mbox regionale no, l&#39;attività o il targeting di pubblico per tale parametro non è qualificato per la mbox regionale.
* Il targeting non viene valutato sui parametri mbox interni, come mboxPC, mboxSession, mbox3rdPartyId, mboxMCSDID, mboxMCAVID, mboxMCGVID, mboxCount, mboxId e mboxVersion.

## Video di formazione {#training-video}

+++ Creazione di un pubblico

Questo video include informazioni sull’utilizzo delle categorie di pubblico:

* Creazione di un pubblico
* Definizione delle categorie di pubblico

>[!VIDEO](https://video.tv.adobe.com/v/3507776?captions=ita)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-custom-parameters.md}}
