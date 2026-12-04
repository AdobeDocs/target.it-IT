---
keywords: inserire nell'elenco Consentiti;offerta remota;amministrazione;pattern URL;convalida;attività;offerte;carattere jolly;regex
description: Scopri come visualizzare, cercare, aggiungere ed eliminare URL inseriti nell'elenco Consentiti per le offerte remote nella sezione Amministrazione di Adobe Target, incluso il comportamento di convalida e l’ambito a livello di account.
title: URL INSERITI NELL'ELENCO CONSENTITI
feature: Administration & Configuration
topic: Implementation
role: Admin
level: Intermediate
solution: Target
product: Target
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 0%
---
# URL INSERITI NELL&#39;ELENCO CONSENTITI {#allowlisted-urls}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come visualizzare, cercare, aggiungere ed eliminare i pattern URL inseriti nell&#39;elenco Consentiti per le offerte remote.

>[!ENDSHADEBOX]

Gli URL inseriti nell&#39;elenco Consentiti definiscono i pattern di URL attendibili in cui un&#39;organizzazione può creare ed eseguire [!DNL Adobe Target] esperienze, anche quando vengono utilizzate offerte remote o di reindirizzamento. L&#39;elenco funziona insieme alla [gestione host](/help/main/administrating-target/hosts.md) e agli [ambienti](/help/main/administrating-target/environments.md), ma si applica in modo specifico ai modelli di URL dell&#39;offerta remota consentiti e alle convalide correlate.

Per gestire gli URL inseriti nell&#39;elenco Consentiti, fare clic su **[!UICONTROL Amministrazione]** > **[!UICONTROL URL Inseriti nell&#39;elenco Consentiti]**.

![Pagina URL Inseriti nell&#39;elenco Consentiti con elenco URL, campo di ricerca e controllo Aggiungi URL](../administrating-target/assets/allowlist-1.png)

## Gestire gli URL inseriti nell&#39;elenco Consentiti {#add-url}

La tabella principale elenca ogni pattern inserito nell&#39;elenco Consentiti in una singola colonna. Le voci supportate possono includere URL esatti, percorsi con caratteri jolly o altri formati di pattern accettati dall’organizzazione per le esperienze remote.

Per aggiungere un URL:

1. Fare clic su **[!UICONTROL Aggiungi URL]**.

   ![](../administrating-target/assets/allowlist-2.png)

1. Nella finestra di dialogo, immetti l’URL o il pattern consentito dall’organizzazione.

   ![](../administrating-target/assets/allowlist-3.png)

1. Salva le modifiche.

   Dopo aver inserito nell&#39;elenco Consentiti il modello, gli utenti possono creare o eseguire attività e offerte che si basano su tale URL, nel rispetto delle altre regole [!DNL Target].

Per eseguire ricerche nell&#39;elenco, utilizzare il campo **[!UICONTROL Cerca URL]** per filtrare la tabella.

Per eliminare un URL, individua la riga per il pattern non più necessario e fai clic sull&#39;icona ![Elimina](../administrating-target/assets/do-not-localize/Smock_Delete_18_N.svg).

![](../administrating-target/assets/allowlist-4.png)
