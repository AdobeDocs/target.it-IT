---
keywords: opzioni compositore esperienza visivo;opzioni compositore esperienza;opzioni esperienza;modifica testo;modifica html;modifica testo/html;modifica colore di sfondo;colore di sfondo;inserire elemento;modifica collegamento;collegamento;collegamento;collegamento compositore esperienza visivo;modifica classe css;classe css;sostituire offerta;scambiare offerta;scambiare immagine;sostituire immagine;rimuovere elemento;rimuovere elemento;nascondere elemento;nascondere elemento;nascondere elemento;ridisporre;spostare elemento;spostare elemento;ridimensionare elemento;ridimensionare elemento;elemento;espandere selezione;passare a questo collegamento;passare al collegamento;passare al collegamento;navigare;passare;collegamento;annullare;ripetere;annullare/ripetere;eventi personalizzati;componenti web;decisione offerta;decisione offerta
description: Esplora le opzioni disponibili nel [!DNL Adobe Target] [!UICONTROL Compositore esperienza visivo] (VEC).
title: Opzioni del Compositore esperienza visivo
feature: Visual Experience Composer (VEC)
role: User
level: Intermediate
exl-id: 50993d6c-5025-488a-8b33-9ed7c142de6e
TQID: 'https://experienceleague.adobe.com/pC9GSE2Uf3f-WCG72O6gUxVwgYY18y6frQ0VCk-jvpA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 3%
---
# [!UICONTROL Opzioni del Compositore esperienza visivo] {#vec-options}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri le opzioni del [!DNL Adobe Target] **[!UICONTROL Compositore esperienza visivo]** (VEC) aggiornato: le barre laterali, l&#39;area di lavoro **[!UICONTROL Progettazione]**, le opzioni di modifica per immagini, testo e HTML e il percorso DOM.

>[!ENDSHADEBOX]

Il **[!UICONTROL Compositore esperienza visivo]** (VEC) aggiornato è stato introdotto nella versione [!DNL Adobe Target Standard/Premium] 25.2.1. Questa pagina descrive la sua interfaccia e le opzioni che offre.

>[!TIP]
>
>Per informazioni sulle differenze tra il Compositore esperienza visivo aggiornato e quello legacy, consulta [Modifiche al Compositore esperienza visivo](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md).

>[!IMPORTANT]
>
>Il **[!UICONTROL Compositore esperienza visivo]** aggiornato richiede l&#39;estensione [!DNL Adobe Experience Cloud] [[!UICONTROL Helper per editing video]](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md), disponibile in [!DNL Chrome Web Store].

Il Compositore esperienza visivo si apre quando viene creata o modificata un’attività.

![Compositore esperienza visivo](/help/main/c-experiences/c-visual-experience-composer/assets/new-vec.png)

## Panoramica dell’interfaccia utente del Compositore esperienza visivo

Nelle sezioni seguenti vengono descritte le opzioni del Compositore esperienza visivo aggiornato per un&#39;attività **[!UICONTROL Test A/B]**. Le opzioni disponibili variano a seconda del tipo di attività.

### Barra [!UICONTROL Esperienze]

La barra **[!UICONTROL Esperienze]**, sul lato sinistro del Compositore esperienza visivo, gestisce le esperienze dell&#39;attività: le visualizza, crea, rinomina e rimuove.

![Barra delle esperienze](/help/main/c-experiences/c-visual-experience-composer/assets/experiences-panel.png)

Nella barra **[!UICONTROL Esperienze]** sono disponibili le seguenti opzioni:

* **Visualizza un&#39;esperienza**: fare clic sull&#39;esperienza per visualizzarla nell&#39;area di lavoro **[!UICONTROL Progettazione]**.
* **Aggiungi un&#39;esperienza**: fai clic sull&#39;icona **[!UICONTROL Aggiungi]** ( ![Aggiungi icona](/help/main/assets/icons/Add.svg) ) per creare un&#39;esperienza, quindi configurala in base alle esigenze.
* **Rinomina un&#39;esperienza**: fai clic sull&#39;icona **[!UICONTROL Rinomina]** ( ![Rinomina icona](/help/main/assets/icons/Rename.svg) ) per visualizzare la finestra di dialogo **[!UICONTROL Rinomina esperienza]**. Specifica il nuovo nome, quindi fai clic su **[!UICONTROL Salva]**.
* **Duplica, elimina o reindirizza un&#39;esperienza**: fai clic sull&#39;icona **[!UICONTROL Altre azioni]** (![Altre azioni](/help/main/assets/icons/MoreSmall.svg) ), quindi scegli **[!UICONTROL Duplica]**, **[!UICONTROL Elimina]** o **[!UICONTROL Reindirizza all&#39;URL]**.

### Impostazioni/configurazione delle attività {#settings}

Fai clic sull&#39;icona **[!UICONTROL Configura]** ( ![Icona Configura](/help/main/assets/icons/Setting.svg) ) nella parte superiore dell&#39;area di lavoro **[!UICONTROL Progettazione]** per visualizzare il menu delle proprietà dell&#39;attività.

![Opzioni di configurazione attività](/help/main/c-experiences/c-visual-experience-composer/assets/configure-options.png)

Sono disponibili le seguenti opzioni:

* **[!UICONTROL Proprietà]**: assegna proprietà all&#39;attività o rimuovine le proprietà. **[!UICONTROL Proprietà]** è una funzionalità di [[!DNL Target Premium]](/help/main/c-intro/intro.md#premium). Per ulteriori informazioni, consulta [Autorizzazioni per gli utenti Enterprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).
* **[!UICONTROL Consegna pagine]**: invia la stessa esperienza su pagine simili del sito. Questa opzione è adatta alle pagine che condividono un modello o elementi simili, per testare le varianti in elementi di pagina con struttura simile o in un intero dominio. Per ulteriori informazioni, vedere [Includere la stessa esperienza in pagine simili](/help/main/c-experiences/c-visual-experience-composer/temtest.md).
* **[!UICONTROL Preferenze sito]**: configura le preferenze del sito per specificare in che modo [!DNL Target] genera i selettori CSS. Per ulteriori informazioni, consulta _Selettori CSS_ in [Configurare il [!UICONTROL Compositore esperienza visivo]](/help/main/administrating-target/visual-experience-composer-set-up.md).
* **Aggiungi pagine aggiuntive**: aggiungi pagine all&#39;attività per creare un&#39;attività multipagina, una storia raccontata su più pagine, con una progettazione specifica per ogni pagina. Per ulteriori informazioni, vedere [Attività multipagina](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md).
* **Pubblico singolo**: utilizza un solo pubblico per l&#39;attività.
* **Più tipi di pubblico**: assegna più tipi di pubblico all&#39;attività. Fai clic sull&#39;icona Aggiungi pubblico ( ![icona Aggiungi](/help/main/assets/icons/Add.svg) ), quindi seleziona uno o più tipi di pubblico dall&#39;elenco. I tipi di pubblico possono anche essere [combinati](/help/main/c-target/combining-multiple-audiences.md) o [creati](/help/main/c-target/c-audiences/create-audience.md) dalla finestra di dialogo **[!UICONTROL Aggiungi tipi di pubblico]**.

### Modalità [!UICONTROL Progettazione]/[!UICONTROL Sfoglia]

Utilizza le opzioni **[!UICONTROL Progettazione]**/**[!UICONTROL Sfoglia]** nella parte superiore dell&#39;area di lavoro **[!UICONTROL Progettazione]** per passare dalla modalità progettazione alla modalità Sfoglia.

![Attiva/disattiva progettazione e navigazione](/help/main/c-experiences/c-visual-experience-composer/assets/design-browse-mode.png)

La modalità **[!UICONTROL Sfoglia]** consente di navigare nel sito e di scegliere la visualizzazione o la pagina da aggiornare. La modalità **[!UICONTROL Progettazione]** aggiunge o modifica le modifiche.

### [!UICONTROL Annulla]/[!UICONTROL Ripeti]

Fai clic sull&#39;icona **[!UICONTROL Annulla]** ( ![Icona Annulla](/help/main/assets/icons/Undo.svg) ) per annullare le modifiche.

![Icona Annulla nel Compositore esperienza visivo](/help/main/c-experiences/c-visual-experience-composer/assets/undo.png)

Per ripristinare un&#39;azione, espandere il gruppo di pulsanti **[!UICONTROL Annulla]**/**[!UICONTROL Ripristina]** e scegliere **[!UICONTROL Ripristina]**.

### Barra di [!UICONTROL Componenti] {#components}

La barra **[!UICONTROL Components]** inserisce i componenti nella pagina Web. I componenti inseriti possono essere modificati in base alle esigenze.

![Barra dei componenti](/help/main/c-experiences/c-visual-experience-composer/assets/components-panel.png)

>[!NOTE]
>
>Quando la barra **[!UICONTROL Modifiche]** viene visualizzata in quest&#39;area invece della barra **[!UICONTROL Componenti]**, fai clic sull&#39;icona **[!UICONTROL Mostra componenti]** ( ![Mostra icona Componenti](/help/main/assets/icons/Add.svg) ). L&#39;icona **[!UICONTROL Mostra componenti]** e l&#39;icona **[!UICONTROL Mostra modifiche]** ( ![Mostra barra delle modifiche](/help/main/assets/icons/History.svg) ) consentono di visualizzare le opzioni appropriate.
>
>Per comprimere la barra **[!UICONTROL Components]** e ingrandire l&#39;area di lavoro **[!UICONTROL Design]**, fare clic sull&#39;icona **[!UICONTROL Show Components]** ( ![Show Components icon](/help/main/assets/icons/Add.svg) ) mentre la barra è aperta.

Per aggiungere un nuovo componente a un’esperienza:

1. Fai clic sul componente da aggiungere per evidenziarlo.

   I componenti disponibili sono raggruppati in contenitori logici:

   * **[!UICONTROL Base]**
     * **[!UICONTROL Divisore]**
     * **[!UICONTROL HTML]**
     * **[!UICONTROL Immagine]**
   * **[!UICONTROL Testo]**
     * **[!UICONTROL Intestazione]**
     * **[!UICONTROL Paragrafo]**
     * **[!UICONTROL Collegamento]**
   * **[!UICONTROL Dinamico]**
     * [[!UICONTROL Consiglio]](/help/main/c-recommendations/recommendations-as-an-offer.md)
     * [[!UICONTROL Frammento esperienza]](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md)
     * [[!UICONTROL Offerta HTML]](/help/main/c-experiences/c-manage-content/manage-content.md)

1. Trascina il componente su un elemento di pagina esistente nell&#39;area di lavoro **[!UICONTROL Progettazione]**.
1. Scegli di sostituire l’elemento selezionato o di inserire il componente prima o dopo di esso.

### [!UICONTROL Barra delle modifiche]

Per aprire la barra **[!UICONTROL Modifiche]**, fai clic sull&#39;icona **[!UICONTROL Mostra modifiche]** ( ![Mostra barra Modifiche](/help/main/assets/icons/History.svg) ) nella barra **[!UICONTROL Componenti]**.

![Barra delle modifiche](/help/main/c-experiences/c-visual-experience-composer/assets/modifications-panel.png)

>[!NOTE]
>
>L&#39;icona **[!UICONTROL Mostra componenti]** ( ![Mostra icona componenti](/help/main/assets/icons/Add.svg) ) e l&#39;icona **[!UICONTROL Mostra modifiche]** ( ![Mostra barra modifiche](/help/main/assets/icons/History.svg) ) consentono di visualizzare le opzioni appropriate.
>
>Per comprimere la barra **[!UICONTROL Modifiche]** e ingrandire l&#39;area di lavoro **[!UICONTROL Progettazione]**, fare clic sull&#39;icona **[!UICONTROL Mostra modifiche]** mentre la barra è aperta.

La barra **[!UICONTROL Modifiche]** mostra tutte le modifiche apportate alla pagina nel **[!UICONTROL Compositore esperienza visivo]** e consente ulteriori modifiche, come selettore CSS, mbox e codice personalizzato.

Fai clic sull&#39;icona **[!UICONTROL Altre opzioni]** ( ![Altre azioni](/help/main/assets/icons/MoreSmall.svg) ) nell&#39;intestazione della barra per aggiungere una modifica, eliminare tutte le modifiche o eliminare tutte le modifiche non valide. Fai clic su **[!UICONTROL Seleziona]** per eseguire operazioni in blocco: **[!UICONTROL Applica a tutte le pagine]** o **[!UICONTROL Elimina]**.

Fai clic sull&#39;icona **[!UICONTROL Altre opzioni]** ( ![Altre azioni](/help/main/assets/icons/MoreSmall.svg) ) accanto a una modifica per visualizzarne le informazioni, eliminarla o applicarla a più visualizzazioni.

### [!UICONTROL Progettazione] area di lavoro

L&#39;area di lavoro **[!UICONTROL Progettazione]** consente di selezionare i riquadri di visualizzazione, inclusi Adatta allo schermo, **[!UICONTROL Desktop]**, **[!UICONTROL Tablet]**, **[!UICONTROL Orizzontale mobile]** e **[!UICONTROL Verticale mobile]**. Per impostazione predefinita, l&#39;area di lavoro adatta la pagina allo schermo, insieme ai riquadri di visualizzazione definiti nella sezione [Amministrazione](/help/main/administrating-target/visual-experience-composer-set-up.md).

![Opzioni riquadro di visualizzazione](/help/main/c-experiences/c-visual-experience-composer/assets/viewports.png)

Fai clic sulle icone di zoom per ingrandire ( ![icona Zoom avanti](/help/main/assets/icons/ZoomIn.svg) ) o zoom indietro ( ![icona Zoom indietro](/help/main/assets/icons/ZoomOut.svg) ).

Facendo clic su un elemento di pagina nell&#39;area di lavoro **[!UICONTROL Design]** viene aperto un menu con le opzioni disponibili per il tipo di elemento e viene visualizzato un percorso DOM nella parte inferiore della pagina per la navigazione nella struttura della pagina.

Il Compositore esperienza visivo raggruppa le azioni in opzioni di menu per velocizzare il lavoro:

![Menu delle opzioni del Compositore esperienza visivo](/help/main/c-experiences/c-visual-experience-composer/assets/vec-options.png)

>[!NOTE]
>
>Le opzioni disponibili dipendono dal tipo di attività e dall’elemento creato o modificato. Per ulteriori informazioni sulla modifica di immagini e offerte in un&#39;attività **[!UICONTROL A/B Test]**, vedere [Modificare elementi utilizzando l&#39;area di lavoro [!UICONTROL Design]](#design).

### Barra [!UICONTROL Proprietà]

La barra **[!UICONTROL Proprietà]** modifica le proprietà dell&#39;elemento selezionato, sia che si tratti di un elemento HTML o di un oggetto specifico di [!DNL Target], ad esempio un consiglio o un&#39;offerta.

![Barra delle proprietà](/help/main/c-experiences/c-visual-experience-composer/assets/properties-panel.png)

Le icone nella parte superiore della barra modificano il codice HTML, oppure eliminano, duplicano o nascondono l’elemento. Le modifiche risultanti vengono visualizzate nella barra **[!UICONTROL Modifiche]**.

Per ingrandire l&#39;area di lavoro **[!UICONTROL Progettazione]**, comprimere la barra **[!UICONTROL Proprietà]** con l&#39;icona **[!UICONTROL Mostra/Nascondi proprietà]** ( ![icona Proprietà](/help/main/assets/icons/Propertie.svg) ) a destra della barra. Fai di nuovo clic sull&#39;icona per visualizzare la barra.

## Modifica elementi utilizzando l&#39;area di lavoro [!UICONTROL Progettazione] {#design}

Insieme alle barre di **[!UICONTROL Componenti]**, **[!UICONTROL Modifiche]** e **[!UICONTROL Proprietà]**, l&#39;area di lavoro **[!UICONTROL Progettazione]** fornisce gli strumenti per creare le esperienze di un&#39;attività. Nelle sezioni seguenti viene descritto come modificare immagini e testo.

Immagini e testo condividono le seguenti parti del Compositore esperienza visivo in un&#39;attività **[!UICONTROL Test A/B]**:

* **[!UICONTROL Componenti] frame**: inserire gli elementi elencati nella sezione [[!UICONTROL Componenti] rail](#components) selezionando i componenti nel frame a sinistra.
* **Icone nella parte superiore del frame**: Modifica HTML ( ![Inserisci icona HTML](/help/main/assets/icons/Code.svg) ), duplica l&#39;elemento ( ![Icona Duplica](/help/main/assets/icons/Duplicate.svg) ), eliminalo ( ![Icona Elimina](/help/main/assets/icons/Delete.svg) ) o nascondilo ( ![Icona Nascondi](/help/main/assets/icons/VisibilityOff.svg) ). Per ulteriori informazioni sulla modifica di HTML, vedere [Modifica HTML](#html).
* **[!UICONTROL Proprietà] riquadro**: il riquadro a destra configura ulteriori proprietà dell&#39;elemento.

### Opzioni immagine

Quando un&#39;immagine è selezionata in un&#39;attività **[!UICONTROL Test A/B]**, il Compositore esperienza visivo ha un aspetto simile a quello dell&#39;illustrazione seguente:

![Compositore esperienza visivo con immagine selezionata](/help/main/c-experiences/c-visual-experience-composer/assets/vec-image.png)

Il menu nella parte superiore dell’immagine esegue le seguenti operazioni:

* Inserire un collegamento ( ![Icona Inserisci collegamento](/help/main/assets/icons/Link.svg) ).
* Cambia l&#39;immagine ( ![icona Scegli immagine](/help/main/assets/icons/Images.svg) ).
* Aggiungi personalizzazione ( ![Icona Aggiungi Personalization](/help/main/assets/icons/PersonalizationField.svg) ).
* Elimina l&#39;immagine ( ![Icona Elimina](/help/main/assets/icons/Delete.svg) ).

Le opzioni nel riquadro destro eseguono le seguenti operazioni:

* Modifica la classe CSS.
* Configura le proprietà dell’immagine (sorgente, titolo, testo alternativo).
* Modifica l’URL del collegamento.
* Configura le dimensioni dell’immagine (altezza e larghezza). Fai clic su **[!UICONTROL Mostra opzioni avanzate]** per configurare le dimensioni minime e massime, la larghezza, l&#39;altezza, l&#39;overflow e la larghezza massima per gli oggetti.
* Configura la posizione dell’immagine sulla pagina (assoluta, fissa, relativa, statica o fissa).
* Configura la spaziatura dell’elemento, inclusi margine e spaziatura interna.
* Configura gli effetti dell&#39;elemento (opacità). Fare clic su **[!UICONTROL Mostra opzioni avanzate]** per configurare i valori di seppia, scala di grigi, contrasto, luminosità e sfocatura dell&#39;immagine. L&#39;immagine può anche essere invertita o ruotata.
* Configura gli stili in linea dell’immagine.

### Opzioni testo

Quando si seleziona del testo in un&#39;attività **[!UICONTROL Test A/B]**, il Compositore esperienza visivo ha un aspetto simile a quello dell&#39;illustrazione seguente:

![Compositore esperienza visivo con testo selezionato](/help/main/c-experiences/c-visual-experience-composer/assets/vec-text.png)

Fai clic sull&#39;icona **[!UICONTROL Mostra modifiche]** ( ![Mostra icona modifiche](/help/main/assets/icons/History.svg) ) per visualizzare le modifiche apportate all&#39;esperienza.

Il menu nella parte superiore dell’elemento di testo esegue le seguenti operazioni:

* Configura le proprietà del testo (livello di intestazione, paragrafo, virgolette o spazio).
* Selezionare il colore del testo ( ![icona Colore testo](/help/main/assets/icons/TextColor.svg) ).
* Configurare gli attributi del testo (grassetto, corsivo, sottolineato o barrato) ( ![Icona Attributi testo](/help/main/assets/icons/Text.svg) ).
* Configurare l&#39;allineamento del testo (a sinistra, al centro, a destra o a giustificazione) ( ![Icona Allineamento testo](/help/main/assets/icons/TextAlignCenter.svg) ).
* Inserire un collegamento ( ![Icona Inserisci collegamento](/help/main/assets/icons/Link.svg) ).
* Sostituisci il contenuto con un&#39;offerta HTML, [Frammento esperienza](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) o [Consiglio](/help/main/c-recommendations/recommendations-as-an-offer.md).
* Modificare HTML ( ![Icona Inserisci HTML](/help/main/assets/icons/Code.svg) ).
* Aggiungi personalizzazione ( ![Icona Aggiungi Personalization](/help/main/assets/icons/PersonalizationField.svg) ).
* Eliminare il testo ( ![Icona Elimina](/help/main/assets/icons/Delete.svg) ).

Le opzioni nel riquadro destro eseguono le seguenti operazioni:

* Modifica la classe CSS.
* Configura il colore e l’immagine di sfondo del testo.
* Configura la composizione tipografica del testo (stile titolo, dimensione font, spessore font, altezza linea, allineamento, colore del testo e stile del testo: grassetto, corsivo, sottolineato o barrato).
* Configurare gli elenchi, inclusi gli elenchi puntati, numerati o A, B, C.
* Scegliere il colore del bordo.
* Configurare le dimensioni della casella di testo (altezza e larghezza). Fai clic su **[!UICONTROL Mostra opzioni avanzate]** per configurare le dimensioni minime e massime, la larghezza, l&#39;altezza, l&#39;overflow e la larghezza massima per gli oggetti.
* Configurate la posizione della casella di testo sulla pagina (assoluta, fissa, relativa, statica o fissa) e impostate il numero di pixel dall&#39;alto, da destra, dal basso e da sinistra.
* Configura la spaziatura dell’elemento, inclusi margine e spaziatura interna.
* Configura gli effetti dell&#39;elemento (opacità). Fare clic su **[!UICONTROL Mostra opzioni avanzate]** per configurare i valori seppia, scala di grigi, contrasto, luminosità e sfocatura. Il testo può anche essere invertito o ruotato.
* Configura gli stili in linea.

## Edit HTML (Modifica HTML) {#html}

L’editor di HTML gestisce sia il codice HTML che il JavaScript personalizzato, che può essere modificato e inserito.

Le attività **[!UICONTROL A/B]** e **[!UICONTROL Targeting esperienza]** offrono la formattazione RTF per il testo e HTML, ad esempio il font, lo stile del font, l&#39;allineamento del testo e altre opzioni standard. Quando HTML viene modificato, sono disponibili sia la vista Codice che la vista Rich Editing.

I seguenti tag HTML5 possono essere nidificati:

| Tag | Tag nidificati consentiti |
| --- | --- |
| `<a>` | `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>`, `<div>`, `<figure>`, `<figcaption>` |
| `<ins>` | `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>` |
| `<del>` | `<ul>`, `<ol>`, `<menu>`, `<h1-h6>`, `<p>` |
| `<label>` | `<p>` |

## Navigare tra gli elementi utilizzando il percorso DOM {#dom-path}

Facendo clic su un elemento nella pagina, si apre il menu delle opzioni del Compositore esperienza visivo e si visualizza il percorso DOM corrispondente nella parte inferiore della pagina.

![Percorso DOM](/help/main/c-experiences/c-visual-experience-composer/assets/dom-path-refresh.png)

Se il percorso DOM non viene visualizzato, fare clic sull&#39;icona **[!UICONTROL Mostra DOM]** ( ![Mostra icona DOM](/help/main/assets/icons/LayersBringToFront.svg) ).

Il percorso DOM mostra il tipo, l’ID e la classe dell’elemento selezionato. Spostandosi verso l&#39;alto o verso il basso, il percorso seleziona l&#39;elemento padre, di pari livello o figlio necessario.

La funzione Percorso DOM è disponibile anche quando si imposta il [tracciamento dei clic](/help/main/c-activities/r-success-metrics/click-tracking.md).

## Ulteriori informazioni sull’interfaccia utente aggiornata

* [[!DNL Target Standard/Premium] 25.2.1 (17 febbraio 2025), note sulla versione](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-2): riepilogo delle modifiche principali apportate all&#39;interfaccia utente in [!DNL Target] per **[!UICONTROL Attività]**, **[!UICONTROL Consigli]** e **[!UICONTROL Compositore esperienza visivo]**.
* [[!DNL Target Standard/Premium] 25.1.1 (9 gennaio 2025) note sulla versione](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1): riepilogo delle modifiche all&#39;interfaccia utente chiave in [!DNL Target] per la **[!UICONTROL Libreria offerte]**.
* [Comprendere l&#39;interfaccia utente [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md): una breve panoramica per acquisire familiarità con [!DNL Target], con collegamenti a informazioni più approfondite e istruzioni dettagliate.
* [[!UICONTROL Modifiche al Compositore esperienza visivo]](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md): differenze tra la versione legacy e quella aggiornata del Compositore esperienza visivo.
* [[!DNL Target] Domande frequenti sull&#39;aggiornamento dell&#39;interfaccia utente](/help/main/c-intro/updated-ui-faq.md): risposte alle domande comuni sulla nuova interfaccia utente [!DNL Target] e sul Compositore esperienza visivo **[!UICONTROL Compositore esperienza visivo]**, incluse le modifiche alla navigazione, le posizioni delle funzionalità e l&#39;attivazione/disattivazione della versione temporanea dell&#39;interfaccia utente.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-visual-experience-composer-viztarget-options.md}}
