---
keywords: Analytics come origine per la generazione di rapporti;a4t;A4T;requirements
description: Scopri come configurare i requisiti dell’account utente necessari per creare un’attività basata su Adobe Analytics in Adobe [!DNL Target] utilizzando Analytics for [!DNL Target] (A4T).
title: Quali requisiti di autorizzazione utente sono necessari per A4T?
feature: Analytics for Target (A4T)
role: Admin
level: Intermediate
solution: Target,Analytics
exl-id: f56fc525-92da-4814-86c1-18b3a2765f37
TQID: 'https://experienceleague.adobe.com/SGNIoARqe3yN4WvKF4JPIp0t0JCMiSgj--zrjt-ZXJQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '308'
ht-degree: 31%
---
# Requisiti delle autorizzazioni utente

Informazioni sui requisiti dell’account utente per creare un’attività basata su [!DNL Adobe Analytics] in [!DNL Adobe Target] (A4T).

Prima di poter selezionare una suite di rapporti durante la definizione di un’attività di [!DNL Analytics], devi disporre di un account utente sia per [!DNL Analytics] che per [!DNL Target].

Gli account utente devono essere configurati come descritto nelle sezioni seguenti:

## Adobe Experience Cloud {#section_3931A2FAD38F4A4FA92CC77B92AF3F0D}

Completa le seguenti attività in [!DNL Adobe Experience Cloud] [Admin Console](https://adminconsole.adobe.com):

### Collegare gli account di soluzioni all’Adobe ID

Gli account utente [!DNL Analytics] e [!DNL Target] devono essere collegati al tuo Adobe ID.

Per ulteriori informazioni, vedere [Organizzazioni e collegamento account](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=it).

### Configurare l’iscrizione al gruppo Experience Cloud

Devi essere membro di uno o più gruppi di [!DNL Experience Cloud] che hanno accesso a [!DNL Analytics] e a [!DNL Target].

Per ulteriori informazioni, consulta [Gestione di utenti e prodotti Experience Cloud](https://experienceleague.adobe.com/docs/core-services/interface/manage-users-and-products/admin-getting-started.html?lang=it).

## Adobe Analytics {#section_8F404FDE9A634534AB0AA4CB3075582B}

Per utilizzare A4T in una determinata suite di rapporti, è necessario avere accesso a tale suite di rapporti e concedere l&#39;accesso al gruppo [!DNL Web Services Access].

1. In **[!UICONTROL Admin Console]**, fai clic su un profilo di prodotto [!DNL Analytics], quindi sulla scheda **[!UICONTROL Autorizzazioni]**.

   Puoi quindi vedere a quali suite di rapporti il profilo ha accesso.

1. Assicurati che la suite di rapporti a cui desideri avere accesso in [!DNL Target] sia una di quelle elencate nel profilo di prodotto di cui fai parte.

   L’illustrazione seguente è un esempio di un profilo di prodotto che ha accesso a tutte le suite di rapporti:

   ![Scheda Autorizzazione Admin Console](/help/main/c-integrating-target-with-mac/a4t/assets/permissions-tab.png)

1. Configura l&#39;accesso al gruppo [!UICONTROL Accesso ai servizi Web].

   Per poter utilizzare [!DNL Analytics] come origine per la generazione di rapporti per [!DNL Target], è necessario accedere al gruppo [!UICONTROL Accesso ai servizi Web] in [!DNL Analytics].


## Adobe [!DNL Target] {#section_26BA212D8D40443E9EE2AB327091425C}

Non sono necessari privilegi aggiuntivi.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-account-reqs.md}}
