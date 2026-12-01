---
keywords: Analytics come origine per la generazione di rapporti;a4t;A4T;requirements
description: Scopri come configurare i requisiti dell’account utente necessari per creare un’attività basata su Adobe Analytics in Adobe [!DNL Target] utilizzando Analytics for [!DNL Target] (A4T).
title: Requisiti delle autorizzazioni utente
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
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '375'
ht-degree: 6%
---
# Requisiti delle autorizzazioni utente {#a4t-permissions}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri i requisiti dell&#39;account utente per creare un&#39;attività basata su [!DNL Adobe Analytics] in [!DNL Adobe Target] (A4T).

>[!ENDSHADEBOX]

La creazione di un&#39;attività basata su [!DNL Analytics] in [!DNL Target] richiede sia un account utente [!DNL Analytics] che un account utente [!DNL Target]. Entrambi gli account devono essere configurati prima di poter selezionare una suite di rapporti quando viene definita un&#39;attività [!DNL Analytics]. Nella tabella seguente vengono riepilogati i requisiti e le sezioni successive vengono descritte le modalità per soddisfarli.

| Prodotto | Requisito |
|---|---|
| [!DNL Adobe Experience Cloud] | Gli account utente [!DNL Analytics] e [!DNL Target] sono collegati ad Adobe ID e l&#39;utente è membro di uno o più gruppi [!DNL Experience Cloud] che hanno accesso a [!DNL Analytics] e [!DNL Target]. |
| [!DNL Adobe Analytics] | L&#39;utente ha accesso alla suite di rapporti e al gruppo [!DNL Web Services Access] è concesso l&#39;accesso. |
| [!DNL Adobe Target] | Non sono necessari privilegi aggiuntivi. |

## Adobe Experience Cloud {#section_3931A2FAD38F4A4FA92CC77B92AF3F0D}

Le seguenti attività collegano gli account utente e ne configurano l’appartenenza al gruppo. Completali in [!DNL Adobe Experience Cloud] [Admin Console](https://adminconsole.adobe.com).

### Collegare gli account della soluzione ad Adobe ID

Gli account utente [!DNL Analytics] e [!DNL Target] devono essere collegati all&#39;Adobe ID.

Per ulteriori informazioni, vedere [Organizzazioni e collegamento account](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=it).

### Configurare l’iscrizione al gruppo Experience Cloud

L&#39;utente deve essere membro di uno o più gruppi [!DNL Experience Cloud] con accesso a [!DNL Analytics] e [!DNL Target].

Per ulteriori informazioni, consulta [Gestione di utenti e prodotti Experience Cloud](https://experienceleague.adobe.com/docs/core-services/interface/manage-users-and-products/admin-getting-started.html?lang=it).

## Adobe Analytics {#section_8F404FDE9A634534AB0AA4CB3075582B}

Per utilizzare A4T in una determinata suite di rapporti, l&#39;utente deve avere accesso a tale suite di rapporti e l&#39;accesso deve essere concesso al gruppo [!DNL Web Services Access]. I passaggi seguenti controllano l’accesso alla suite di rapporti e configurano l’accesso al gruppo.

1. In **[!UICONTROL Admin Console]**, fai clic su un profilo di prodotto **[!DNL Analytics]**, quindi sulla scheda **[!UICONTROL Autorizzazioni]**. La scheda elenca le suite di rapporti a cui il profilo ha accesso.

1. Assicurarsi che la suite di rapporti da utilizzare in [!DNL Target] sia una delle suite di rapporti elencate nel profilo di prodotto dell&#39;utente.

   La figura seguente mostra un profilo di prodotto con accesso a tutte le suite di rapporti:

   ![Scheda Autorizzazione Admin Console](/help/main/c-integrating-target-with-mac/a4t/assets/permissions-tab.png)

1. Configura l&#39;accesso al gruppo **[!UICONTROL Accesso ai servizi Web]**. Questo accesso è necessario per utilizzare [!DNL Analytics] come origine per la generazione di rapporti per [!DNL Target].

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-account-reqs.md}}
