---
keywords: Automated Personalization;ap;caricare dati;dati offline;algoritmo di personalizzazione;targeting automatico;targeting automatico;best practice
description: Scopri come caricare dati offline durante la creazione di modelli di personalizzazione nelle attività [!DNL Adobe Target] [!UICONTROL Automated Personalization] (AP) e [!UICONTROL Targeting automatico].
title: Come posso caricare dati per gli algoritmi Personalization?
feature: Automated Personalization, Auto-Target
role: Developer, User
level: Intermediate, Experienced
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
exl-id: c750e0e5-8ebd-49a2-9705-05f593aaf0b9
TQID: 'https://experienceleague.adobe.com/B1vwWrii4DfQzXftwcmgzbhBkDAZFo5mDRn3a7dULj0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '365'
ht-degree: 7%
---
# Carica dati per gli algoritmi di personalizzazione [!DNL Target] {#upload-data-personalization}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come inviare dati offline e personalizzati agli algoritmi **[!UICONTROL Automated Personalization]** e **[!UICONTROL Targeting automatico]** e le best practice da seguire.

>[!ENDSHADEBOX]

I dati offline, ad esempio le informazioni CRM o i punteggi di propensione di abbandono dei clienti, possono essere estremamente utili quando si creano modelli di personalizzazione nelle attività [!DNL Adobe Target] **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Targeting automatico]**.

Esistono diversi modi per immettere dati negli algoritmi di personalizzazione **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Targeting automatico]**. Oltre ai metodi in [Metodi per ottenere dati in Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=it){target=_blank}, negli algoritmi [!DNL Target] vengono utilizzati anche i tipi di pubblico condivisi [!DNL Experience Cloud] (**[!UICONTROL Adobe Analytics]**, [!DNL Audience Manager]) e i tipi di pubblico di reporting all&#39;interno delle attività.

Per informazioni sui dati raccolti e utilizzati automaticamente dagli algoritmi di personalizzazione **[!UICONTROL Automated Personalization]** e **[!UICONTROL Targeting automatico]**, vedi [Raccolta dati di Automated Personalization](/help/main/c-activities/t-automated-personalization/ap-data.md).

## Best practice {#section_DE96C7B7D114491DBB67FB5B7DA3D37B}

Segui queste best practice durante il caricamento dei dati per gli algoritmi di personalizzazione [!DNL Target]:

* Più dati di alta qualità sono disponibili per gli algoritmi di personalizzazione [!DNL Target], migliore è la qualità dei modelli risultanti nelle attività **[!UICONTROL Automated Personalization]** e **[!UICONTROL Targeting automatico]**.
* Limita l’utilizzo di più script di profilo o attributi che hanno lo stesso scopo.
* Non trasmettere un ID univoco, ad esempio un ID sessione, se non è necessario.
* Esaminare i dati che [!DNL Target] raccoglie automaticamente ([Raccolta dati per gli algoritmi di Personalization di Target](/help/main/c-activities/t-automated-personalization/ap-data.md)) in modo da non inviare informazioni duplicate. Ad esempio, [!DNL Target] utilizza indirizzi IP per determinare i codici postali dei visitatori. Non è necessario trasmettere queste informazioni come variabili separate.
* Non trasmettere più valori nello stesso attributo o variabile. Se vengono concatenate più variabili, gli algoritmi di personalizzazione [!DNL Target] considerano ogni stringa come un valore univoco, che riduce il valore delle informazioni per la personalizzazione.
* Utilizza una convenzione per i nomi facile da ricordare e significativa per rendere i tuoi [rapporti Personalization Insights](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md) più comprensibili.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-uploading-data-for-the-target-personalization-algorithms.md}}
