---
keywords: incremento ricavi;ricavi;stima incremento ricavi;calcolo ricavi;valore stimato
description: Stimare l’incremento che potrebbe essere raggiunto se ogni visitatore vede l’esperienza vincente, se le tendenze continuano come hanno fatto durante il test.
title: Stimare l’Incremento dei ricavi
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: a3c5e20e-f5d5-4b6f-b169-59d5916584ab
TQID: 'https://experienceleague.adobe.com/eWWLgz5vRvlFKz5k52nASWHGRx4uzbxbPqcWD8sSzBE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '510'
ht-degree: 11%
---
# Stimare l’Incremento dei ricavi {#estimating-lift}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come [!DNL Target] stima l&#39;incremento dei ricavi se tutti i visitatori visualizzano l&#39;esperienza vincente e quando la stima non viene visualizzata.

>[!ENDSHADEBOX]

>[!NOTE]
>
>L&#39;incremento stimato non è al momento disponibile per le attività **[!UICONTROL Targeting esperienza]** (XT).

[!DNL Adobe Target] può stimare l&#39;incremento dei ricavi che si otterrebbe se tutti i visitatori visualizzassero l&#39;esperienza vincente e le tendenze continuassero come durante il test. La stima si basa sull’incremento ottenuto dall’esperienza vincente e sul numero totale di visitatori nell’arco della durata dell’attività.

>[!IMPORTANT]
>
>L’incremento stimato è solo una stima. La sua precisione dipende da una serie di fattori, inclusi i dati previsionali basati sulla continuità delle tendenze correnti. I valori si basano sulle prestazioni passate e non devono essere utilizzati a scopo di orientamento finanziario. I risultati futuri possono variare.

La funzione per la stima dell’incremento è disattivata per impostazione predefinita. Solo gli utenti amministratori [!DNL Experience Cloud] possono abilitarla o disabilitarla nelle preferenze dell&#39;account. Per ulteriori informazioni, vedere [Configurare la generazione di rapporti](/help/main/administrating-target/reporting.md). Quando la funzione è disattivata, i campi corrispondenti non vengono visualizzati nell’interfaccia. La disattivazione di questa funzione non si traduce in una perdita di dati, inclusi i dati utilizzati per le stime, perché tali dati vengono raccolti indipendentemente dal fatto che la funzione sia abilitata o meno.

## Modalità di calcolo della stima

L&#39;incremento stimato dei ricavi si basa sul Ricavo per visita (RPV) della metrica **[!UICONTROL Obiettivo primario]**, utilizzando la formula seguente:

`(<winning experience RPV> - <control experience RPV>) * <total number of visitors in the activity>`

Il risultato viene condensato e arrotondato al massimo a una cifra decimale quando la forma condensata ha solo una cifra prima del decimale. Ad esempio: $ 1,6 M, $ 60 K, $ 900, $ 8,5 K, $ 205 K.

Prendi in considerazione gli esempi seguenti:

* L’esperienza vincente mostra un incremento di $ 0,59 e l’esperienza di controllo mostra un incremento di $ 0,15, una differenza di $ 0,44 per visitatore. Con 75.000 visitatori, l’aumento dei ricavi è di $ 33.000 se tutti i visitatori vedono l’esperienza vincente e le tendenze correnti continuano.
* L’esperienza vincente mostra un incremento di 0,17 $ rispetto all’esperienza di controllo e il test ha avuto 192.000 visitatori. L&#39;aumento dei ricavi previsto è di $ 32.640 se le tendenze correnti continuano.

I ricavi stimati se il 100% dei visitatori visualizza l&#39;esperienza vincente vengono visualizzati nella parte superiore dei rapporti [!DNL Target].

## Valore stimato di un obiettivo

Quando si impostano gli obiettivi di un&#39;attività, il campo **[!UICONTROL Valore stimato]** fornisce un valore monetario per l&#39;obiettivo. Questo valore consente a [!DNL Target] di calcolare l&#39;incremento stimato dei ricavi. Il campo è facoltativo, ma i ricavi incrementali di qualsiasi metrica non relativa ai ricavi non possono essere calcolati senza di esso. Il tipo di dati è valuta e il campo viene visualizzato progressivamente dopo che l’utente indica l’azione intrapresa per soddisfare l’obiettivo.

L’incremento stimato nel campo delle entrate mostra &quot;—&quot; nelle seguenti circostanze:

* Non ci sono stati abbastanza visitatori per calcolare una stima ragionevole.
* Nella pagina di impostazione della metrica non è stato fornito alcun valore stimato per la metrica.
* L’esperienza con le prestazioni migliori è il controllo.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-r-target-account-preferences-estimating-lift-in-revenue.md}}
