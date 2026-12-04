---
keywords: faq;domande frequenti;analytics for target;a4T;classificazioni;classificazione;classificazioni importazione;post-tnt-action;codici evento
description: Risposte alle domande sulle classificazioni e sull'utilizzo di [!UICONTROL Analytics for Target] (A4T).
title: Classificazioni - Domande frequenti su A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 875f6c1c-1bda-40a9-96f2-d58c00d91d20
TQID: 'https://experienceleague.adobe.com/-BIklVbPaO9QGmnjN0eQdbLFXGA7c2sR-3s6OUli8BM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '343'
ht-degree: 7%
---
# Classificazioni - Domande frequenti su A4T {#a4t-faq-classifications}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come associare il valore `post_tnt_action` a un nome di attività utilizzando le classificazioni di [!DNL Analytics] per [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Dopo aver utilizzato la **[!UICONTROL funzione di importazione classificazioni]** per scaricare le classificazioni, è possibile associare il valore `post_tnt_action` a un nome di attività. Questa pagina spiega come e descrive il formato della stringa TNT.

## Scaricare le classificazioni

Le classificazioni per la stringa A4T/TNT possono essere scaricate dagli strumenti di amministrazione [Importazione classificazioni](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/c-working-with-saint.html?lang=it). La variabile è denominata &quot;TNT&quot; nell’elenco di esportazione. I dati scaricati includono i nomi descrittivi per attività, esperienze e così via.

Questo file di ricerca è utile per i clienti che ricevono il feed di dati clickstream di [!DNL Adobe]. Il file fornisce nomi descrittivi per le colonne `post_tnt` e `post_tnt_action`.

## Formato stringa TNT {#tnt-string-format}

Il formato della stringa TNT dipende dal tipo di attività.

| Tipo di attività | Formato |
|---|---|
| Test **[!UICONTROL A/B standard]** e **[!UICONTROL Targeting esperienza]** (XT) | `activityID:experienceID:targettype\|event` |
| **[!UICONTROL Allocazione automatica]** e **[!UICONTROL Targeting automatico]** | `activityId:experienceId:targettype:algorithmId\|event` |

I valori `targettype` e `algorithmId` sono identificatori interni utilizzati dalle attività **[!UICONTROL Allocazione automatica]** e **[!UICONTROL Targeting automatico]**.

Il valore `event` è uno dei seguenti:

| Evento | Significato |
|---|---|
| 0 | Un’entrata esperienza. |
| 1 | Una visita di esperienza. |
| 2 | Un’impression dell’attività. |
| 3-32766 | ID metrica di successo [!DNL Analytics]. |
| 32767 | Una conversione di attività. |
| -1 o 65535 | L’utente viene rimosso dall’attività o dall’esperienza. Questa situazione si verifica spesso quando il visitatore si converte. Il visitatore viene rilasciato dall’esperienza ed è ora disponibile per qualificarsi per qualsiasi altra esperienza. |

## Importare il file di classificazione

Il file di classificazione può essere importato frequentemente dall&#39;interfaccia utente tramite [importazione browser](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/browser-import.html?lang=it) o [importazione FTP](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/import-file.html?lang=it). Engineering Services può anche essere coinvolto per ottenere il file come tabella di ricerca insieme a un feed di dati clickstream.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-classifications.md}}
