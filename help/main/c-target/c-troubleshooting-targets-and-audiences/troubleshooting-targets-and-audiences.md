---
keywords: risoluzione dei problemi;domande frequenti;FAQ;targeting;tipi di pubblico
description: Visualizza le domande frequenti sul targeting dell'esperienza e sui tipi di pubblico utilizzati nelle attività di Adobe [!DNL Target].
title: Dove posso trovare domande e risposte su Target e tipi di pubblico?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f829bd4a-852a-4eb1-85d1-89e74c14b37e
TQID: https://experienceleague.adobe.com/WI8A9wqYpjiCCUABg5cBxJ92WwFLYN7qM-0DeYkrxOk
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1019'
ht-degree: 20%
---
# Domande frequenti su destinazioni e pubblico {#targets-audiences-faq}

>[!BEGINSHADEBOX]

**In questa pagina:** Trova le risposte alle domande più frequenti sul targeting delle esperienze e sui tipi di pubblico in [!DNL Adobe Target].

>[!ENDSHADEBOX]

Le domande seguenti vengono spesso poste in merito al targeting dell&#39;esperienza e ai tipi di pubblico e al modo in cui [!DNL Target] valuta i valori utilizzati per eseguirne il targeting.

## Valuta URL e valori {#evaluate}

+++ In che modo [!DNL Target] valuta gli URL nel targeting?

[!DNL Target] valuta gli URL in modo diverso a seconda che venga utilizzato il targeting degli URL del pubblico durante la creazione di un&#39;attività o che venga utilizzato il targeting degli URL durante la creazione di un pubblico.

Considera il seguente URL:

`http://www.example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`

**Destinazione URL pubblico**

Per applicare il targeting dell&#39;URL del pubblico durante la creazione di un&#39;attività, nella pagina **[!UICONTROL Esperienze]** (passaggio 1 del flusso di lavoro guidato in tre passaggi) fai clic sull&#39;icona **[!UICONTROL Configura]** ( ![icona Configura](/help/main/assets/icons/Setting.svg) ), fai clic su **[!UICONTROL Consegna pagine]**, quindi specifica l&#39;URL desiderato.

![URL di consegna pagina](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/activity-url.png)

Il targeting degli URL del pubblico cerca una corrispondenza URL esatta. Se l&#39;URL corrisponde, [!DNL Target] non considera ulteriore logica. Nell&#39;URL precedente, se l&#39;attività è impostata per essere attivata il `www.example.com`, l&#39;URL corrisponde ai seguenti URL perché il targeting degli URL del pubblico è indipendente dalle query:

* `www.example.com?query=something`
* `www.example.com?query=anything`
* `www.example.com?query=nothing&qa=true&stuff=random&product=shoes&height=superTall`

Oltre al targeting di pubblico sull’URL, è possibile specificare anche valori specifici che possono essere presenti nella query.

Il targeting degli URL del pubblico e il targeting degli URL aggiunti tramite **[!UICONTROL Regole modello]** vengono valutati come targeting degli URL (vedi il targeting degli URL di seguito).

**Destinazione URL**

Per applicare il targeting degli URL durante la creazione di un pubblico, trascina **[!UICONTROL Pagine del sito]** e rilascialo nel riquadro **[!UICONTROL Crea pubblico]**, fai clic su **[!UICONTROL Pagine del sito]**, seleziona un&#39;opzione dal primo elenco a discesa (**[!UICONTROL Pagina corrente]**, **[!UICONTROL Pagina precedente]** o **[!UICONTROL Pagina di destinazione]**), seleziona **[!UICONTROL URL]** dal secondo elenco a discesa, specifica un valutatore, quindi specifica l&#39;URL desiderato.

![Pagine del sito > Pagina corrente > URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/site-url.png)

Il targeting degli URL trasforma l’URL in un set di regole per valutare:

* URL = `example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`
* Dominio = `example.com`
* Percorso = `path1/path2/path3`
* Query = `queryStringParam1=test123&queryStringParam2=test7`

+++

+++ Durante la creazione di stringhe URL complesse, [!DNL Target] valuta l&#39;intero URL?

Se lo stesso nome di parametro viene utilizzato più volte in una stringa URL, HTTP considera il nome del parametro e ignora i parametri successivi con lo stesso nome.

Ad esempio, nella seguente stringa URL:

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438&Category=C000047`

la prima istanza del parametro `Category` viene valutata e il secondo parametro `Category` viene ignorato.

Si consiglia di associare più valori a una singola categoria, come illustrato di seguito:

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438,C000047`

+++

+++ In che modo [!DNL Target] confronta le stringhe che rappresentano numeri?

Le stringhe che rappresentano numeri (compresi i numeri a virgola mobile) sono considerate numeri. Se la parte sinistra e quella destra delle espressioni “uguale a” possono essere analizzate come un numero, le due parti vengono confrontate come numeri, non come stringhe.

Ad esempio:

| Valore | Criteri di targeting | Risultato |
| --- | --- | --- |
| 1,0 | è uguale a 1 | true |
| 1 | equalsIgnoreCase 1,0 | true |
| 1,230 | è uguale a 1 | true |
| 1,500 | è uguale a 1,5 | true |
| 1,200 | è inferiore a 2 | true |
| 2 | è maggiore di 3,0 | false |
| 045 | è uguale a 45 | true |

I numeri scritti in notazione scientifica vengono sempre confrontati come stringhe. Ad esempio, &quot;4e-2&quot; è uguale solo a &quot;4e-2&quot;. *not* è uguale a &quot;0,04&quot;.

+++

## Tipi di pubblico e profili {#audiences-profiles}

+++ Quando si creano tipi di pubblico, perché i tipi di pubblico predefiniti nella libreria [!DNL Target] si trovano in altre categorie?

I tipi di pubblico predefiniti nella categoria Libreria di Target sono tipi di pubblico legacy e sono presenti in altre categorie. Ad esempio, per il pubblico legacy Libreria di Target > Nuovi visitatori, è presente una controparte aggiornata: Profilo visitatore > Nuovo visitatore.

Si consiglia di utilizzare i tipi di pubblico più recenti, perché offrono prestazioni migliori. Alcuni clienti utilizzano tipi di pubblico legacy predefiniti, pertanto non sono stati rimossi dall&#39;interfaccia [!DNL Target].

+++

+++ Perché esistono nomi diversi per uno stesso pubblico in [!DNL Target], Adobe Audience Manager (AAM) e nella Libreria tipi di pubblico nei servizi di base?

I nomi del pubblico in [!DNL Target] sono univoci. In [!DNL AAM] e [!DNL Audience Library], tuttavia, lo stesso nome può essere utilizzato per più tipi di pubblico (se si trovano in cartelle diverse). Quando [!DNL Target] rileva un nome di pubblico che corrisponde a un pubblico [!DNL AAM] o [!DNL Audience Library], [!DNL Target] aggiunge &quot;#&lt;numero>&quot; al nome.

Ad esempio, potrebbero essere visualizzati i seguenti tipi di pubblico: &quot;Utenti PC&quot; (in [!DNL AAM]) e &quot;Utenti PC #1&quot; (in [!DNL Target]).

+++

+++ Perché non posso rinominare un pubblico?

Alcuni tipi di pubblico di [!DNL Target] sono predefiniti, ad esempio &quot;Nuovi visitatori&quot; e &quot;Visitatori di ritorno&quot;. Questi non possono essere rinominati dagli utenti.

+++

+++ Perché non tutti i parametri di profilo sono visualizzati nell&#39;interfaccia utente [!DNL Target]?

[!DNL Target] ha un limite di 50 attributi di profilo univoci per chiamata mbox. Se devono essere passati più di 50 attributi di profilo a [!DNL Target], passali utilizzando il metodo API **[!UICONTROL Aggiornamento profilo]**. Per ulteriori informazioni, vedere [Aggiornamento profilo](https://developers.adobetarget.com/api/#authentication-tokens).

+++

+++ Perché le modifiche apportate ai tipi di pubblico creati tramite API non vengono riportate nell&#39;interfaccia utente [!DNL Target]?

A differenza delle offerte e degli script di profilo, le modifiche apportate dall&#39;API ai tipi di pubblico creati tramite [!DNL Target Standard] non sono attualmente sincronizzate nell&#39;interfaccia utente [!DNL Target].

+++

## Esperienze e traffico {#experiences-traffic}

+++ Come faccio a sapere come verrà suddiviso il traffico tra i tipi di pubblico?

Per impostazione predefinita, il traffico viene suddiviso in modo uniforme tra le varie esperienze. Tuttavia, è possibile specificare i target percentuali per ogni esperienza. In questo caso, viene generato un numero casuale, utilizzato per scegliere l’esperienza da visualizzare. Le percentuali risultanti potrebbero non corrispondere esattamente ai target specificati, ma più traffico significa che le esperienze sono divise più vicino agli obiettivi target.

+++

+++ Quale esperienza viene visualizzata se un utente è idoneo per unʼattività che contiene più esperienze con più di un pubblico ideoneo?

L&#39;utente è idoneo per la prima esperienza/pubblico visualizzata nella pagina **[!UICONTROL Target]** dell&#39;attività.

Si supponga, ad esempio, che in Esperienza/pubblico Windows sia elencato come Esperienza A, iOS come Esperienza B e California come Esperienza C. Un utente della California che utilizza un dispositivo Windows è idoneo sia per l’Esperienza A (pubblico Windows) che per l’Esperienza C (pubblico California). Questo utente visualizza l&#39;Esperienza A perché viene visualizzato nell&#39;elenco sopra l&#39;Esperienza C nella pagina **[!UICONTROL Target]**.

+++

+++ Perché i visitatori visualizzano esperienze per un&#39;attività di Personalizzazione automatizzata che non dovrebbero vedere?

Le attività di personalizzazione automatizzata vengono valutate una volta per sessione. Se c’erano sessioni attive idonee per una particolare esperienza e da allora sono state aggiunte nuove offerte, gli utenti visualizzano il nuovo contenuto insieme alle offerte precedentemente mostrate. Gli utenti che in precedenza si sono qualificati per tali esperienze continuano a vederle per la durata della sessione. Per valutarlo a ogni visita di una singola pagina, modifica il tipo di attività Targeting esperienza.

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-troubleshooting-targets-and-audiences-troubleshooting-targets-and-audiences.md}}
