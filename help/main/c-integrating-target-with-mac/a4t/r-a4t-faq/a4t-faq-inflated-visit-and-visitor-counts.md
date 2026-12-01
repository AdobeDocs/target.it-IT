---
keywords: FAQ;domande frequenti;analytics for target;a4t;gonfiato;visita;visitatore;hit parziale;orfano
description: Risposte alle domande sui conteggi gonfiati per visite e visitatori quando si utilizza Analytics per [!DNL Target] (A4T). Scopri come ridurre al minimo i "dati parziali".
title: Dove posso trovare domande frequenti sui conteggi gonfiati per visite e visitatori con A4T?
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate
exl-id: e936b1f6-dc72-4ab2-9bb5-169d1710edbe
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '211'
ht-degree: 69%
---
# Conteggi gonfiati per visite e visitatori - Domande frequenti su A4T

Questo argomento contiene le risposte alle domande più frequenti sui conteggi gonfiati per visite e visitatori quando si utilizza Analytics come origine per la generazione di rapporti per Target (A4T).

## Vedo un’impennata nelle visite. Come posso sapere se queste visite sono causate da hit con dati parziali? {#section_28506672C6224ED18AC74F6A02F6F811}

+++Risposta
Contatta l’[Assistenza clienti Adobe](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) per recuperare un rapporto sui dati parziali. Queste informazioni non sono disponibili direttamente nell’interfaccia utente di [!DNL Analytics].

+++

## Quali sono le possibili cause di hit con dati parziali? {#section_C4BB9925CE6444BE8CB9FBEFE5085546}

+++Risposta
Gli hit con dati parziali sono spesso dovuti a un’implementazione errata, ad esempio ID di suite di rapporti non allineati correttamente. Esistono anche ragioni valide, ad esempio pagine lente, errori di pagina, offerte di reindirizzamento in un’attività o versioni obsolete della libreria.

+++

## Esistono particolari tipi di attività [!DNL Target] che hanno maggiori probabilità di causare hit con dati parziali? {#section_69837442A9B84366BEFDA4588B31E574}

+++Risposta
Le offerte con reindirizzamento inviano immediatamente un utente a una pagina diversa e questo significa che [!DNL Analytics] non si attiva sulla prima pagina.

+++
