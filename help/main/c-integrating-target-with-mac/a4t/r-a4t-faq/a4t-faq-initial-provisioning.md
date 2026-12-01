---
keywords: faq;domande frequenti;analytics for target;a4t;provisioning;adobe experience cloud
description: Trova le risposte alle domande più frequenti sul provisioning di Analytics per [!DNL Target] (A4T), che abilita la generazione di rapporti di Analytics per le attività [!DNL Target].
title: Provisioning iniziale - Domande frequenti su A4T
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate
exl-id: 4b098444-3e5b-45e3-b635-1857c2c8d183
TQID: 'https://experienceleague.adobe.com/O2NhhiytLUaXarno3zH4DHi4EechHxUCMr8QifbEltw'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '410'
ht-degree: 9%
---
# Provisioning iniziale - Domande frequenti su A4T {#a4t-faq-initial-provisioning}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come impostare un&#39;attività A4T con più pagine, come verificare che A4T sia abilitato e come risolvere i problemi di provisioning.

>[!ENDSHADEBOX]

Questa pagina risponde alle domande frequenti sul provisioning di [!DNL Adobe Analytics] come origine per la generazione di rapporti per [!DNL Adobe Target] (A4T).

+++ Configurare un’attività A4T con più pagine

Un caso di utilizzo A4T di base con più pagine è implementato come segue:

* Implementare le librerie JavaScript per [!DNL Target] e [!DNL Analytics] sull&#39;URL o sulla pagina di destinazione dell&#39;attività. L&#39;implementazione di entrambe le soluzioni unisce i dati [!DNL Target] con i dati [!DNL Analytics] per ogni visitatore. Questi dati rimangono in [!DNL Analytics] fino alla scadenza, con scadenza predefinita impostata su 90 giorni.

* Per le pagine rimanenti del sito, in cui è necessario tenere traccia solo delle metriche [!DNL Analytics], implementare [!DNL Analytics]. Non è necessario implementare [!DNL Target] su queste pagine. Le metriche [!DNL Analytics] acquisite in queste pagine vengono automaticamente legate all&#39;attività [!DNL Target] per la quale il visitatore si è inizialmente qualificato, in base alle informazioni [!DNL Target] collegate al visitatore dalla pagina di destinazione.

+++

+++ Verifica se A4T è abilitato su un account Target {#section_4437D284448F4313BF953D4B6EDBACA6}

Prima di poter selezionare una suite di rapporti quando viene definita un&#39;attività [!DNL Analytics], è necessario disporre di un account utente [!DNL Analytics] e di un account utente [!DNL Target]. Gli account utente devono essere configurati come descritto in [Autorizzazioni per A4T](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md#a4t-permissions).

Dopo che l&#39;utente è membro di uno o più gruppi [!DNL Experience Cloud] che hanno accesso a [!DNL Analytics] e [!DNL Target] e a tutte le suite di rapporti, l&#39;opzione per creare un test A/B che utilizza [!DNL Analytics] deve essere visualizzata in **[!UICONTROL Crea attività]**.

Se si verificano problemi di provisioning, verifica se il provisioning di A4T è stato eseguito correttamente.

+++

+++ Le suite di rapporti non vengono caricate, le opzioni di Analytics o i rapporti A4T mancano oppure i rapporti di Target sono vuoti

I seguenti problemi hanno la stessa causa principale:

* Le suite di rapporti non vengono caricate.
* Le opzioni [!DNL Analytics] non vengono visualizzate in [!DNL Target].
* I report A4T non vengono visualizzati in [!DNL Analytics].
* I report in [!DNL Target] sono vuoti.

Quando si verifica uno di questi problemi, verifica quanto segue:

* Verificare che gli account [!DNL Analytics] e [!DNL Target] siano collegati in [!DNL Experience Cloud].
* Alcuni clienti utilizzano più accessi a [!DNL Analytics] società nella stessa società [!DNL Experience Cloud]. Con più accessi, assicurati che l&#39;ultima società [!DNL Analytics] che ha effettuato l&#39;accesso a sia quella associata all&#39;account [!DNL Target] per l&#39;integrazione.
* Dopo diverse ore dall&#39;accesso a [!DNL Experience Cloud], a volte la sessione [!DNL Analytics] può scadere. Disconnettiti, accedi di nuovo e riprova.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-initial-provisioning.md}}
