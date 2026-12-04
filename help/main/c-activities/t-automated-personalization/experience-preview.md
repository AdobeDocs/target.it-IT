---
keywords: Anteprima esperienza;URL esperienza;generare URL;visualizzare gli URL esperienza
description: Scopri come utilizzare gli URL di anteprima dell’esperienza per le attività Automated Personalization di Adobe [!DNL Target] per visualizzare il contenuto dell’esperienza direttamente sul sito prima che l’attività venga pubblicata.
title: Come posso utilizzare gli URL di anteprima dell’esperienza nelle attività di Automated Personalization?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=it#premium newtab=true" tooltip="Scopri cosa è incluso in Target Premium."
feature: Automated Personalization
role: User
level: Intermediate
exl-id: 9f329b8a-5f86-4cae-a3be-eed24fa0a9cd
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '774'
ht-degree: 39%
---
# Anteprima delle attività Automated Personalization con URL di anteprima dell’esperienza {#experience-preview}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come generare URL di anteprima dell&#39;esperienza per le attività **[!UICONTROL Automated Personalization]** per visualizzare le esperienze sul tuo sito prima che l&#39;attività sia attiva.

>[!ENDSHADEBOX]

Gli URL di anteprima dell&#39;esperienza possono essere generati per le attività [!DNL Target] **[!UICONTROL Automated Personalization]** per visualizzare il contenuto dell&#39;esperienza direttamente sul sito prima che l&#39;attività venga pubblicata, per scopi di anteprima e controllo qualità. Gli URL di anteprima esperienza ignorano il targeting per forzare la visualizzazione di una particolare esperienza.

>[!NOTE]
>
>È possibile creare URL di anteprima esperienza per altri tipi di attività [!DNL Target]. Tuttavia, il processo è leggermente diverso. Per ulteriori informazioni, consulta [Controllo qualità delle attività](/help/main/c-activities/c-activity-qa/activity-qa.md#section_1C59BAA247B247BDB125D1BE8EAD4547).

Utilizza gli URL di anteprima dell’esperienza per condividere le esperienze con i membri del gruppo e per eseguire il controllo qualità delle esperienze tra browser e ambienti diversi, senza creare un’attività di controllo qualità separata. Questa funzione è particolarmente utile in caso di siti complessi o se le policy di sicurezza non consentono la visualizzazione del sito in un simulatore.

1. Crea un’[attività di personalizzazione automatizzata](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) oppure fai clic sull’attività per aprirla.

   L&#39;attività non deve essere live per visualizzare un&#39;anteprima dell&#39;esperienza.

1. Nella pagina Panoramica attività, fai clic sui tre punti verticali, quindi fai clic su **[!UICONTROL Visualizza URL esperienza]**.

1. Rivedi e/o definisci gli URL.

   * Se si utilizza il **[!UICONTROL Compositore esperienza visivo]**, l&#39;URL predefinito specificato per l&#39;attività viene immesso automaticamente e viene generato un collegamento per ogni esperienza dell&#39;attività. Se lo desideri, puoi modificare questo URL e aggiungerne altri.
   * Se si utilizza il **[!UICONTROL Compositore esperienza basato su moduli]**, non verrà immesso automaticamente alcun URL predefinito. Se non hai creato in precedenza gli URL di anteprima dell&#39;esperienza, fai clic su **Aggiungi nuovo URL**. Devi specificare tutti gli URL che desideri visualizzare in anteprima e un nome per ognuno.

   Puoi aggiungere più URL, tale opzione è utile quando esegui un test a più pagine o un test modello e desideri visualizzare in anteprima l&#39;attività su più di una pagina.

   Una finestra modale visualizza i collegamenti alle esperienze sul sito per ottenere una &quot;anteprima fedele&quot; al di fuori del Compositore esperienza visivo [!DNL Target]. Per condividere l’anteprima, è necessario condividere i collegamenti dal messaggio. Non è possibile fare clic su un collegamento e quindi copiare l&#39;URL risultante dalla pagina, perché l&#39;URL contiene un parametro che visualizza la pagina correttamente solo quando si accede alla pagina dal collegamento nel messaggio. Invece, copia il testo nella finestra modale e invialo all&#39;intero team.

1. Fai clic su **[!UICONTROL Genera tutto]**, quindi su ogni esperienza per visualizzarne l&#39;anteprima.

   Se in seguito apporti modifiche all&#39;esperienza, assicurati di generare nuovi collegamenti di anteprima per il tuo team tornando alla finestra modale e facendo clic su **Rinnova collegamenti** per ottenere nuovi collegamenti.

   >[!NOTE]
   >
   >I collegamenti di anteprima si aprono in nuove schede e richiedono la disabilitazione del blocco dei popup nel browser.

1. Fai clic su ogni nome di esperienza per visualizzare l’anteprima dell’attività.

   L’attività viene visualizzata nella pagina.

1. Fai clic su **[!UICONTROL Fine]** per tornare al riepilogo attività.

## Considerazioni {#example_9F2B333BC63143FF99AE331F57E8BA4C}

**Generazione degli URL di anteprima esperienza**

* L’URL di anteprima dell’esperienza non è interessato dalla divisione del traffico tra le esperienze.
* Il targeting a livello di pubblico non influisce sull’anteprima.
* Puoi generare automaticamente un massimo di 300 URL di esperienza per ogni attività. Dopo di che, dovrai generare gli URL manualmente.
* A seconda del numero di esperienze, la generazione degli URL può richiedere fino a cinque minuti. Non chiudere la finestra di dialogo altrimenti gli URL generati andranno persi.
* I collegamenti di anteprima generati sono validi per due mesi. Al termine di questo periodo, dovrai generarli di nuovo.
* Devi generare di nuovo URL ogni volta che un’esperienza viene cambiata.

**Condivisione degli URL di anteprima esperienza**

* Puoi visualizzare in anteprima un esperienza anche se non fai parte del pubblico di destinazione.
* Puoi condividere gli URL di anteprima dell&#39;esperienza con colleghi che non hanno accesso a [!DNL Adobe Target].

**Visualizzazione di esperienze con URL di anteprima esperienza**

* L’anteprima funziona per qualsiasi attività salvata, purché la pagina non sia stata modificata.
* L’URL di anteprima dell’esperienza è disponibile indipendentemente dal fatto che l’attività sia attiva o inattiva.
* Impossibile visualizzare in anteprima un&#39;esperienza con stato **[!UICONTROL Bozza]**.
* La visualizzazione degli URL di anteprima dell’esperienza non influisce sul reporting.

**Risoluzione dei problemi relativi agli URL di anteprima esperienza**

* Se non puoi visualizzare l’anteprima nella nuova scheda (a causa della cache del browser), prova ad aggiornare due o tre volte oppure copia il collegamento e aprilo in un nuovo browser, una nuova sessione o in modalità browser privato.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-experience-preview.md}}
