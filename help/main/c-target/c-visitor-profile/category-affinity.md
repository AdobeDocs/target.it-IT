---
keywords: affinità;affinità tra categorie
description: Scopri l'affinità tra categorie in [!DNL Adobe Target] che acquisisce automaticamente le categorie che un utente visita e quindi calcola l'affinità dell'utente per la categoria in modo che possa essere usata come destinazione e applicata ai segmenti.
title: Che Cos’È L’Affinità Tra Categorie?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 9478a7fb-e4b5-46d9-be73-b72cb99c3e5e
TQID: https://experienceleague.adobe.com/B5H-MhD005gmDbRErDOmfifwk-WIsOubWUYpQagRKgU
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
source-wordcount: '961'
ht-degree: 15%
---
# Affinità tra categorie {#category-affinity}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come l&#39;affinità tra categorie acquisisce le categorie visualizzate da un visitatore, come viene calcolato il punteggio di affinità e come eseguire il targeting dei visitatori in base a esso.

>[!ENDSHADEBOX]

La caratteristica di affinità tra categorie in [!DNL Adobe Target] acquisisce automaticamente le categorie di un sito visitato da un utente e quindi calcola l&#39;affinità dell&#39;utente per ogni categoria, in modo che possa essere utilizzata come destinazione e applicata ai segmenti. L’affinità tra categorie consente di garantire che il targeting del contenuto sia rivolto ai visitatori per i quali la probabilità di azione su tali informazioni è più elevata.

## Quando utilizzare l’affinità tra categorie {#when-to-use}

L’attività di un visitatore in una sessione, ad esempio la categoria visualizzata più di frequente, può essere utilizzata per il targeting nelle visite successive. Viene acquisita ogni pagina di categoria visualizzata da un visitatore durante una sessione e la categoria &quot;preferita&quot; del visitatore viene calcolata in base a un modello di frequenza e attualità. Quindi, ogni volta che il visitatore ritorna alla home page, l’area dell’immagine protagonista può essere mirata per mostrare contenuti relativi alla categoria preferita di tale utente.

Ad esempio, un venditore online di strumenti musicali vuole indirizzare le promozioni di vendita sulle chitarre basse a visitatori che hanno già espresso interesse per le chitarre in passato. Utilizzando l’affinità tra categorie, è possibile creare offerte che vengono visualizzate solo per i visitatori con questa affinità tra categorie.

## Trasmettere le informazioni sull&#39;affinità tra categorie a [!DNL Target] {#pass-category-information}

Ogni volta che un utente visita il sito, i parametri di profilo specifici per il visitatore vengono registrati nel database [!DNL Target]. Questi dati sono associati al cookie dell’utente. Un parametro utile è `user.categoryId`, un parametro mbox assegnato a una pagina di prodotto. Quando il visitatore continua a navigare, o torna per un’altra sessione, è possibile registrare le categorie di prodotti che l’utente visualizza. Le informazioni sulle categorie possono anche essere registrate trasmettendole in uno dei seguenti modi:

* Come parametro mbox `user.categoryId` in qualsiasi mbox (inclusa una mbox nidificata).
* Parametro URL `user.categoryId`.
* In [!DNL Target] parametri di pagina con una mbox globale.

Per ulteriori informazioni, consulta il rappresentante dell’account.

Per includere un elemento in più categorie, separa le categorie con una virgola. Ad esempio:

* `user.categoryId=clothing,shoes,nike,running,nike clothing,nike shoes,nike running shoes`

In base alla frequenza e alla frequenza delle visite alle categorie di prodotti, viene registrata l’eventuale affinità tra categorie di un utente. L’affinità tra categorie può essere utilizzata per eseguire il targeting delle popolazioni per le attività.

Utilizza `user.categoryAffinities[]` in uno script di profilo per restituire una matrice delle affinità che un visitatore ha popolato. Per ulteriori informazioni, vedere [user.categoryAffinities in Oggetti e metodi in Attributi profilo](/help/main/c-target/c-visitor-profile/profile-parameters.md#objects).

>[!IMPORTANT]
>
>L&#39;attributo `user.categoryId` utilizzato per l&#39;algoritmo di affinità tra categorie è diverso dall&#39;attributo `entity.categoryId` utilizzato per i prodotti e contenuti consigliati di [!DNL Adobe Target Recommendations]. `user.categoryId` è richiesto per tenere traccia della categoria preferita di un utente. `entity.categoryId` è richiesto per basare i consigli sulla categoria della pagina corrente o dell&#39;elemento corrente. Passa entrambi i valori a [!DNL Target] per utilizzare entrambe le funzionalità.

## Algoritmo di affinità tra categorie {#algorithm}

L’algoritmo di affinità tra categorie funziona come segue:

* 10 punti per la prima categoria visualizzata
* Cinque punti per ogni categoria selezionata dopo la prima
* Quando si fa clic su una nuova categoria, viene sottratto 1 da tutte le categorie precedentemente selezionate
* Se hai già fatto clic su una categoria (visualizzata), facendo nuovamente clic su di essa non viene sottratto 1 da tutte le altre categorie
* Se fai clic su una sesta categoria, la categoria con il punteggio inferiore tra le prime cinque categorie viene eliminata dal calcolo
* Al termine della sessione, tutti i valori sono divisi per 2

>[!NOTE]
>
>Quando diverse categorie vengono passate all&#39;interno di una singola chiamata mbox, l&#39;ordine delle categorie in `categoryAffinities` non è garantito. Una categoria arbitraria viene registrata per prima e riceve un punteggio di 10.

### Esempio: algoritmo di affinità tra categorie {#algorithm-example}

Nella prima sessione, un utente visualizza la categoria `mens-clothing`, quindi `accessories`, `jewelry` e di nuovo `accessories`. Quando la sessione termina e l’utente ritorna al sito in un secondo momento, i punteggi vengono dimezzati:

| Categoria | Punteggio alla fine della sessione | Calcolo | Punteggio dopo il dimezzamento |
| --- | --- | --- | --- |
| `accessories` | 9 | +5 - 1 + 5 | 4.5 (9/2) |
| `mens-clothing` | 8 | +10 - 1 - 1 | 4 (8/2) |
| `jewelry` | 5 | +5 | 2.5 (5/2) |

Nella sessione successiva, l&#39;utente visualizzerà quindi, nell&#39;ordine, `jewelry`, `accessories`, `beauty`, `shoes` e `womens-clothing`. Al termine della sessione e quando l’utente ritorna sul sito in un secondo momento, i punteggi vengono nuovamente dimezzati:

| Categoria | Punteggio alla fine della sessione | Calcolo | Punteggio dopo il dimezzamento |
| --- | --- | --- | --- |
| `accessories` | 6.5 | 4,5 + 5 - 1 - 1 - 1 | 3.3 (6.5/2) |
| `womens-clothing` | 5 | +5 | 2.5 (5/2) |
| `jewelry` | 4.5 | 2,5 + 5 - 1 - 1 - 1 | 2.3 (4.5/2) |
| `shoes` | 4 | +5 - 1 | 2 (4/2) |
| `beauty` | 3 | +5 - 1 - 1 | 1.5 (3/2) |

La categoria `mens-clothing` viene eliminata dopo il clic finale di `womens-clothing`, come categoria con punteggio inferiore con un punteggio pari a 1 (4 - 1 - 1 - 1).

## Utilizzare Affinità tra categorie per il targeting {#targeting}

Utilizza un pubblico di affinità tra categorie per il targeting in un’attività.

### Creare un pubblico da utilizzare per Affinità tra categorie {#create-audience}

Crea il pubblico per indirizzare i visitatori in base alle categorie che visualizzano più spesso.

1. Scegliere una delle opzioni seguenti:

   * **Crea un nuovo pubblico:** Dall&#39;elenco **[!UICONTROL Tipi di pubblico]**, fai clic su **[!UICONTROL Crea pubblico]**.
   * **Copia un pubblico esistente:** Dall&#39;elenco **[!UICONTROL Tipi di pubblico]**, passa il puntatore del mouse sul pubblico desiderato, quindi fai clic sull&#39;icona **[!UICONTROL Copia]**. La copia può quindi essere modificata per creare un pubblico simile.

1. Inserisci un nome descrittivo per il pubblico.

1. Fai clic su **[!UICONTROL + Aggiungi regola]** > **[!UICONTROL Profilo visitatore]**.

1. Nellʼelenco a discesa **[!UICONTROL Profilo visitatore]**, seleziona **[!UICONTROL Affinità tra categorie]**.

   ![Profilo visitatore > Affinità tra categorie](assets/affinity.png)

1. Select la categoria desiderata: Categoria preferita, Prima categoria, Seconda categoria, Terza categoria, Quarta categoria o Quinta categoria. Le opzioni &quot;Categoria preferita&quot; e &quot;Prima categoria&quot; sono equivalenti.

   ![Affinità tra categorie > Categoria](assets/affinity-category.png)

1. Scegli l’analizzatore: Contiene (senza distinzione maiuscole/minuscole), Non contiene (senza distinzione maiuscole/minuscole) o È uguale a.

1. Specifica ogni nuovo valore su una riga separata (ad esempio, &quot;scarpe&quot;).

1. Fai clic su **[!UICONTROL Salva]**.

### Utilizzare il pubblico di affinità tra categorie in un’attività {#use-in-activity}

I tipi di pubblico di affinità tra categorie possono essere utilizzati in qualsiasi attività. Durante il flusso di lavoro guidato in tre passaggi, scegli il pubblico desiderato nel passaggio **[!UICONTROL Target]**.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-category-affinity.md}}
