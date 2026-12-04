---
keywords: report;report;reporting;soluzione experience cloud;fuso orario;fuso orario;valuta;escludere gli IP;incremento stimato dei ricavi;ricavi;incremento dei ricavi;priorità dettagliate;fine-grained
description: Utilizza [!DNL Target], [!DNL Adobe Analytics] o [!DNL Adobe Customer Journey Analytics] come origine per la generazione di rapporti, specifica il fuso orario e il formato di valuta predefiniti, aggiungi indirizzi IP da escludere dalla generazione di rapporti e altro ancora.
title: Configura reporting in [!DNL Target]
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: fd83e60e-64a6-4d0e-909f-480d13bac32b
TQID: 'https://experienceleague.adobe.com/Vdi1o6bvCbgrhWUrJfCOyxqN3JkhEe3Rd9J-3NmLVyY'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '686'
ht-degree: 6%
---
# Configura reporting in [!DNL Target] {#reporting}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come configurare le impostazioni di reporting a livello di account: la soluzione di reporting, il fuso orario e la valuta, gli indirizzi IP da escludere, l&#39;incremento stimato dei ricavi e le priorità dettagliate.

>[!ENDSHADEBOX]

Configurare le impostazioni generali utilizzate nel reporting di [!DNL Adobe Target]. Queste impostazioni si applicano all&#39;intero account [!DNL Target].

{{permissions-update}}

Per accedere alla pagina di configurazione **[!UICONTROL Reporting]**, fare clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL Reporting].**

>[!NOTE]
>
>Il fuso orario, la valuta e gli indirizzi IP da escludere si applicano alle attività che utilizzano la generazione rapporti [!DNL Target]. Queste impostazioni non si applicano alle attività che utilizzano [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) o [!DNL Customer Journey Analytics] come origine per la generazione di rapporti.

![Pagina di reporting](/help/main/administrating-target/assets/reporting.png)

In questa pagina sono disponibili le seguenti impostazioni, oltre alla [soluzione per la generazione di rapporti](#solution):

* **Fuso orario per il reporting:** Specificare il fuso orario da utilizzare per il reporting.
* **Valuta per il reporting:** Specificare la valuta da utilizzare per il reporting.
* **IP da escludere dai dati di reporting di [!DNL Target]:** Specificare gli indirizzi IP da escludere dai dati di reporting, immettendo ogni indirizzo IP in una nuova riga. Ad esempio, l’esclusione degli indirizzi aziendali interni contribuisce a garantire che i dati di reporting riflettano le interazioni dei clienti sul sito web.
* **Mostra incremento stimato dei ricavi:** L&#39;incremento stimato dei ricavi può essere visualizzato quando si immette un valore monetario per l&#39;obiettivo. [!DNL Target] può stimare l&#39;incremento dei ricavi che si otterrebbe se tutti gli utenti visualizzassero l&#39;esperienza vincente. La funzione di stima dell&#39;incremento è disabilitata per impostazione predefinita.

  Solo [!DNL Experience Cloud] utenti amministratori possono abilitare o disabilitare questa funzione. Quando l’incremento stimato è disattivato, i campi corrispondenti non vengono visualizzati nell’interfaccia. La disattivazione della funzione non comporta una perdita di dati, inclusi i dati utilizzati per le stime, poiché le stime si basano su dati raccolti indipendentemente dal fatto che la funzione sia abilitata o meno. Per ulteriori informazioni, consulta [Stimare l&#39;incremento dei ricavi](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md).

* **Abilita priorità precise:** consente voci di priorità numeriche da 0 a 999. A seconda delle impostazioni, l&#39;interfaccia utente e le opzioni per **[!UICONTROL Priorità]** variano: sono disponibili le impostazioni legacy Bassa, Medium o Alta oppure è possibile abilitare priorità precise da 0 a 999.

  La priorità è utilizzata se più attività vengono assegnate alla stessa posizione con lo stesso pubblico. Se due o più attività vengono assegnate alla posizione, viene visualizzata l’attività con priorità maggiore.

## Soluzione di reporting {#solution}

Impostare le opzioni che determinano i dati utilizzati per i risultati e i rapporti.

Select è l&#39;origine per la generazione di rapporti per le attività: [!DNL Target], [!DNL Adobe Analytics] o [!DNL Adobe Customer Journey Analytics]. L’origine per la generazione di rapporti può essere selezionata anche per attività nel flusso di lavoro guidato in tre parti durante la creazione dell’attività.

L’impostazione a livello di account determina quali attività possono essere create e attivate:

| Impostazione a livello di account | Attività che possono essere create e attivate |
|---|---|
| **[!DNL Adobe Target]** | Attività che utilizzano il reporting [!DNL Target] |
| **[!DNL Adobe Analytics]** | Attività che utilizzano il reporting di [!DNL Analytics] (A4T) |
| **[!DNL Adobe Customer Journey Analytics]** | Attività che utilizzano il reporting [!DNL Customer Journey Analytics] |
| **[!UICONTROL Select per attività]** | Qualsiasi attività supportata dall’origine per la generazione di rapporti selezionata per essa |

Per utilizzare un&#39;attività con un&#39;origine per la generazione di rapporti diversa dall&#39;impostazione a livello di account, modificare l&#39;impostazione in **[!UICONTROL Select per attività]**.

Alcuni tipi di attività presentano eccezioni:

* **[!UICONTROL Automated Personalization]** (AP): creazione e attivazione consentite indipendentemente dall&#39;origine per la generazione di rapporti selezionata. Le attività di Personalizzazione automatizzata non sono supportate quando per un&#39;attività viene scelto [!DNL Analytics] ([Adobe Analytics come origine per la generazione di rapporti per Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)) o [!DNL Customer Journey Analytics] ([Adobe Customer Journey Analytics come origine per la generazione di rapporti](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md)). Anche se uno dei due è specificato come origine per la generazione di rapporti, [!DNL Target] viene utilizzato come origine per la generazione di rapporti per le attività di Personalizzazione automatizzata.
* **[!UICONTROL Targeting automatico]**: la creazione e l&#39;attivazione sono consentite indipendentemente dall&#39;origine per la generazione di rapporti selezionata a livello di account. Le attività di Targeting automatico non sono supportate quando [!DNL Customer Journey Analytics] viene scelto come origine per la generazione di rapporti per un&#39;attività. Se [!DNL Customer Journey Analytics] è specificato come origine per la generazione di rapporti per le attività di Targeting automatico, è possibile utilizzare [!DNL Target] o [!DNL Analytics] come origine per la generazione di rapporti.
* **[!UICONTROL Allocazione automatica]**: queste attività possono utilizzare [!DNL Customer Journey Analytics] come origine per la generazione di rapporti. Vedi [Crea un&#39;attività che utilizza [!DNL Customer Journey Analytics] come origine per la generazione di rapporti](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source).

Per una matrice delle attività supportate, vedere [Tipi di attività supportati](/help/main/c-integrating-target-with-mac/a4t/a4t.md#section_F487896214BF4803AF78C552EF1669AA) per [!DNL Analytics] (A4T) e [Tipi di attività supportati](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#supported-activities) per [!DNL Customer Journey Analytics].

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-reporting.md}}
