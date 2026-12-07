---
keywords: pubblico;regole del pubblico;creare pubblico;creazione pubblico
description: Scopri come creare tipi di pubblico personalizzati e salvarli nella libreria [!DNL Adobe Target] [!UICONTROL Tipi di pubblico] per utilizzarli nelle attività.
title: Come Si Creano I Tipi Di Pubblico?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 59057461-d958-4d38-9725-53aacbe1f7eb
TQID: https://experienceleague.adobe.com/-t5UqbGCl2EwCyScCq1B8X9bWxQQYWSd0e7RBoUoYQg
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
source-wordcount: '544'
ht-degree: 18%
---
# Crea tipi di pubblico in [!DNL Target] {#create-audience}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come funzionano le regole del pubblico e come creare un pubblico oppure copiarne uno esistente e salvarlo nella libreria **[!UICONTROL Tipi di pubblico]**.

>[!ENDSHADEBOX]

I tipi di pubblico personalizzati salvati nella libreria [!DNL Adobe Target] **[!UICONTROL Tipi di pubblico]** possono essere riutilizzati in qualsiasi attività. È inoltre possibile copiare e modificare un pubblico esistente per crearne uno simile e combinare più tipi di pubblico [&#128279;](/help/main/c-target/combining-multiple-audiences.md).

## Funzionamento delle regole del pubblico {#audience-rules}

I tipi di pubblico sono definiti da regole che determinano chi è incluso o escluso da un&#39;attività di [!DNL Target]. Una definizione di pubblico può includere più regole e ogni regola può includere più parametri. Le definizioni complesse del pubblico utilizzano gli operatori booleani AND e OR per combinare regole e parametri, fornendo un controllo dettagliato su quali visitatori del sito vengono conteggiati come partecipanti all’attività.

| Operatore | Un potenziale membro del pubblico viene incluso come partecipante quando | Esempio |
| --- | --- | --- |
| E | Il visitatore soddisfa *tutte* le condizioni definite. | Con una regola del sistema operativo AND una regola del browser, solo i visitatori che utilizzano sia il sistema operativo definito *che* il browser definito vengono inclusi nell&#39;attività. |
| O | Il visitatore soddisfa *qualsiasi* singola condizione definita. | Con più regole per dispositivi mobili connesse da OR, i visitatori che soddisfano *any* dei criteri definiti sono inclusi nell&#39;attività. |

Entrambi gli operatori booleani possono essere combinati per creare regole complesse, ma gli operatori allo stesso livello di regola devono corrispondere. L&#39;interfaccia utente applica automaticamente l&#39;operatore corretto.

Ad esempio, la regola seguente è destinata ai visitatori che utilizzano [!DNL Chrome] *o* [!DNL Firefox] in un computer [!DNL Windows]:

![Creare un pubblico](assets/audience_create.png)

>[!NOTE]
>
>Fai attenzione a evitare la creazione di regole che escludano tutti i potenziali membri del pubblico. Ad esempio, non è possibile che qualcuno visiti una pagina utilizzando [!DNL Chrome] *e* [!DNL Firefox] contemporaneamente.

## Creare un tipo di pubblico {#create}

Crea un pubblico per definire una volta chi deve visualizzare un&#39;esperienza e per riutilizzare tale definizione in altre attività della libreria **[!UICONTROL Tipi di pubblico]**.

1. Fai clic su **[!UICONTROL Tipi di pubblico]** nella barra dei menu superiore.

   ![immagine dell&#39;elenco dei tipi di pubblico](assets/audiences_list.png)

1. Nell&#39;elenco **[!UICONTROL Tipi di pubblico]** scegliere una delle opzioni seguenti:

   * **Crea un nuovo pubblico:** Fai clic su **[!UICONTROL Crea pubblico]**.
   * **Copia un pubblico esistente:** Fai clic sull&#39;icona **[!UICONTROL Altre azioni]** (![Altre azioni](/help/main/assets/icons/MoreSmallListVert.svg) ) per il pubblico da copiare, quindi fai clic su **[!UICONTROL Duplica]**. La copia può quindi essere modificata per creare un pubblico simile.

1. Digita un nome descrittivo e univoco per il pubblico e una descrizione facoltativa. I nomi del pubblico devono seguire queste regole:

   | Regola | Caratteri |
   | --- | --- |
   | I nomi non possono iniziare con | `=  +  -  !  @` |
   | I nomi non possono contenere nessuna delle seguenti sequenze di caratteri | `;=  ;+  ;-  ;@  ,=  ,+  ,-  ,@  ["  "]  ['  ]'` |

1. Trascina e rilascia gli attributi desiderati dall&#39;elenco **[!UICONTROL Attributi]** a sinistra nel riquadro generatore di pubblico.

   ![Trascina e rilascia gli attributi](assets/drag-attribute.png)

   Ogni tipo di regola ha i propri parametri. Per ulteriori informazioni, consulta [Categorie di pubblico](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories).

1. Definisci i parametri della regola.

   Ad esempio, il pubblico seguente include i visitatori dello Utah che utilizzano il sistema operativo [!DNL Macintosh].

   ![Pubblico Utah/Macintosh](assets/adience-builder.png)

1. (Facoltativo) Continua ad aggiungere e definire gli attributi desiderati.

   Per creare un altro contenitore, fai clic su **[!UICONTROL Aggiungi contenitore]** o trascina un altro attributo nel riquadro generatore di pubblico. Quindi regola l’operatore (AND o OR) nell’elenco a discesa.

1. Fai clic su **[!UICONTROL Fine]**.

   Il pubblico appena creato viene visualizzato nell&#39;elenco dopo alcuni secondi di ritardo dovuti all&#39;elaborazione. Se il pubblico non viene visualizzato immediatamente, cercalo o aggiorna l’elenco.

## Video di formazione {#training-video}

+++ Creazione di un pubblico

Questo video include informazioni sulla creazione di tipi di pubblico:

* Creazione di un pubblico
* Definizione delle categorie di pubblico

>[!VIDEO](https://video.tv.adobe.com/v/3507776?captions=ita)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-create-audience.md}}
