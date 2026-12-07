---
keywords: Panoramica e riferimento
description: Scopri quando scade un profilo visitatore in Adobe Target e come estenderne la durata.
title: Durata del profilo del visitatore
feature: Audiences
role: Admin
level: Beginner
exl-id: 70cb5e3b-ed6d-450d-8c6e-f1bfe8d26e54
TQID: https://experienceleague.adobe.com/yMfacKgQthOmpfhFiuO-jGGPWZh5VrliOSi0TQ-uis0
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '150'
ht-degree: 35%
---
# Durata del profilo del visitatore {#visitor-profile-lifetime}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri quando scade un profilo visitatore tra [!DNL Adobe Target] e come estendere la durata del profilo.

>[!ENDSHADEBOX]

Per impostazione predefinita, un profilo visitatore in [!DNL Adobe Target] scade dopo 14 giorni di inattività del visitatore. La durata del profilo può essere estesa fino a un massimo di 90 giorni senza costi aggiuntivi. Per estenderla, [contatta l&#39;Assistenza clienti o il consulente Adobe](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

L&#39;estensione della durata del profilo non richiede il download di un nuovo file [!DNL Platform Web SDK] o di un nuovo file at.js.

La data di scadenza non viene reimpostata per i profili esistenti:

* Se un visitatore precedente non torna per 15 giorni, il suo profilo scade.
* Se un visitatore precedente torna prima della scadenza originale del profilo, il profilo viene reimpostato sulla durata estesa.
* Tutti i nuovi profili dei visitatori sono impostati sulla durata di profilo estesa.
