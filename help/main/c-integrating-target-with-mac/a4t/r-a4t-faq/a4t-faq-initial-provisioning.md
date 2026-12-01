---
keywords: faq;domande frequenti;analytics for target;a4t;provisioning;adobe experience cloud
description: Risposte alle domande più frequenti sul provisioning di Analytics per [!DNL Target] (A4T), che consente di utilizzare il reporting di Analytics per le attività di [!DNL Target].
title: Dove posso trovare informazioni sul provisioning iniziale di A4T?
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '479'
ht-degree: 57%
---
# Provisioning iniziale - Domande frequenti su A4T

Questo argomento contiene le risposte alle domande più frequenti sul provisioning di [!DNL Adobe Analytics] come origine per la generazione di rapporti per [!DNL Adobe Target] (A4T).

## Come posso impostare un’attività A4T con più pagine?

+++Risposta
Per implementare un caso di utilizzo A4T di base con più pagine:

* Implementa le librerie JavaScript per Target e Analytics sull’URL/pagina di destinazione dell’attività. L’implementazione di entrambe le soluzioni unisce i dati di Target con quelli di Analytics per ogni visitatore. Questi dati rimangono in Analytics finché non raggiungeranno la scadenza predefinita impostata su 90 giorni.

* Sulle pagine rimanenti del sito, dove saranno tracciate solo le metriche Analytics, implementa Analytics. Non è necessario implementare Target sulle pagine in questione. Le metriche Analytics acquisite in queste pagine vengono automaticamente legate all’attività Target per la quale l’utente si è inizialmente qualificato, in base alle informazioni di Target collegate al visitatore del passaggio precedente.

+++

## Come posso sapere se A4T è abilitato sul mio account [!DNL Target]? {#section_4437D284448F4313BF953D4B6EDBACA6}

+++Risposta
Prima di poter selezionare una suite di rapporti durante la definizione di un’attività di analisi, è necessario disporre sia di un account utente Analytics che di un account utente Target. Gli account utente devono essere configurati come descritto nella documentazione. Consulta [Requisiti delle autorizzazioni utente](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md#concept_4BC06CAB00BF46FF9362AFE98656B083).

Se sei membro di uno o più gruppi Experience Cloud con accesso ad Analytics e Target e a tutte le suite di rapporti, dovresti vedere l&#39;opzione per creare un test A/B con Analytics in **[!UICONTROL Crea attività]**.

Se si verificano problemi di provisioning, verifica se il provisioning di A4T è stato eseguito correttamente.

+++

## Perché le suite di rapporti non vengono caricate? {#section_6CC8B2B3568A46C499895EB9811FDC2E}

+++Risposta
Controlla quanto segue se si verifica uno di questi problemi:

* Assicurati che gli account Analytics e Target siano collegati in Experience Cloud.
* Alcuni clienti utilizzano più accessi alla società Analytics nella stessa società Experience Cloud. Se utilizzi più accessi, accertati che l’ultima società Analytics a cui hai effettuato l’accesso sia quella associata all’account Target per l’integrazione.
* Se sei stato connesso a Experience Cloud per diverse ore, la sessione di Analytics potrebbe essere scaduta. Disconnettiti, accedi di nuovo e riprova.

+++

## Perché non vedo le opzioni di Analytics in Target? {#section_EDD996AFB08B4DB196DD934BE55BF48D}

+++Risposta
Consulta “Perché le suite di rapporti non vengono caricate?” Sopra. La causa principale di questo problema è la stessa.

+++

## Perché non vedo i rapporti A4T in Analytics? {#section_FEB41E7B7E4F4F78897E4D9F021DEA59}

+++Risposta
Consulta “Perché le suite di rapporti non vengono caricate?” qui sopra. La causa principale di questo problema è la stessa.

+++

## Perché i miei report in [!DNL Target] sono vuoti? {#section_3837104757464CB488C5A83014A669A1}

+++Risposta
Consulta “Perché le suite di rapporti non vengono caricate?” qui sopra. La causa principale di questo problema è la stessa.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-initial-provisioning.md}}
