---
keywords: Targeting;rete;rete di target;isp;nome di dominio;velocità di connessione;isp target;nome di dominio target;velocità di connessione target
description: Scopri come creare tipi di pubblico in [!DNL Adobe Target] in base ai dettagli della rete.
title: Posso indirizzare i visitatori in base alle opzioni di rete?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 0a479d6d-ca17-43b8-9a42-8e68f31d4d54
TQID: https://experienceleague.adobe.com/x6w2aeBu4enUJGJOFRIMidl2RaXRf-ZEwUErbB95yrY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '603'
ht-degree: 34%
---
# Rete {#network}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come creare un pubblico in [!DNL Adobe Target] in base ai dettagli di rete, come ISP, nome di dominio e velocità di connessione.

>[!ENDSHADEBOX]

La categoria [!UICONTROL Rete] del generatore di pubblico esegue il targeting dei visitatori in base ai dettagli della rete, come ISP, nome di dominio e velocità di connessione.

## Creare un pubblico in base ai dettagli della rete {#create}

Crea il pubblico per includere o escludere i visitatori in base alla rete utilizzata per accedere al sito.

1. Nell&#39;interfaccia [!DNL Target], fare clic su **[!UICONTROL Tipi di pubblico]** > **[!UICONTROL Crea pubblico]**.

1. Assegna un nome al pubblico e aggiungi una descrizione facoltativa.

1. Trascina **[!UICONTROL Rete]** nel riquadro generatore di pubblico.

1. Fai clic su **[!UICONTROL Select]**, quindi seleziona una delle seguenti opzioni. Per ulteriori informazioni, vedere [Opzioni di rete](#network-options).

   * **ISP:** organizzazione che fornisce l&#39;accesso a Internet al visitatore.
   * **Nome dominio:** Il nome di dominio per l&#39;indirizzo IP del visitatore.
   * **Velocità di connessione:** il tipo di connessione Internet del visitatore.

1. (Facoltativo) Imposta regole aggiuntive per il pubblico.

1. Fai clic su **[!UICONTROL Fine]**.

La figura seguente mostra un pubblico che include i visitatori con una connessione AT&amp;T e velocità di connessione di **[!UICONTROL Mobile]**.

![Targeting della rete](assets/target_network.png)

## Opzioni di rete {#network-options}

### ISP {#isp}

Un ISP è un’organizzazione che fornisce accesso a Internet ai suoi abbonati, di solito a una tariffa mensile o annuale. Molti ISP forniscono servizi aggiuntivi, come web hosting o e-mail. Il campo ISP è un ISP commerciale o un&#39;altra entità come un business o un istituto scolastico.

>[!NOTE]
>
>Quando esegui il targeting basato su ISP, utilizza il nome ISP, non il nome comunemente diffuso. Assicurati che la regola sia stata creata in modo da non fare distinzione tra maiuscole e minuscole o utilizza sempre le minuscole.

È possibile testare i valori dell’ISP e del nome di dominio. [https://www.whoismyisp.org](https://www.whoismyisp.org) è una buona risorsa a scopo di targeting. Utilizza gli indirizzi IP di esempio riportati nella tabella seguente oppure immetti un altro indirizzo IP. Quindi utilizzare il parametro URL `mboxOverride.browserIp=` per simulare l&#39;indirizzo IP.

Di seguito sono riportati alcuni esempi di ISP popolari negli Stati Uniti:

| Nome comune | Nome dell&#39;ISP | Nome di dominio | Indirizzo IP di esempio |
|---|---|---|---|
| Cablevision | Cablevision Systems Corp. | &#42;.optonline.net | 68.196.130.239 |
| CenturyLink | Qwest Communications Company, LLC | &#42;.centurylink.net | 64.40.65.0 |
| Charter Communications | Charter Communications | &#42;.charter.com | 71.85.225.124 |
| Comcast | Comcast Cable Communications, Inc. | &#42;.comcast.net | 76.27.24.28 |
| Cox | Cox Communications Inc. | &#42;cox.net | 68.224.174.22 |
| Speakeasy | MegaPath Corporation | &#42;.speakeasy.net | 66.93.240.0 |
| Time Warner | Time Warner Cable Internet LLC | &#42;.res.rr.com | 72.229.28.185 |
| Verizon FiOS | MCI Communications Services, Inc. d/b/a Verizon Business | &#42;.fios.verizon.net | 173.68.112.34 |
| Vivint | Smartrove Inc. | &#42;.vivintwireless.net | 170.72.26.105 |
| AT&amp;T Wireless | AT | &#42;.mycingular.net |  |
| Sprint mobile | Sprint Personal Communications Systems | Indirizzo IP |  |
| T-Mobile | T-Mobile USA, Inc. | Indirizzo IP | 208.54.86.0 |
| Verizon Wireless | Società Cellco DBA Verizon Wireless | &#42;.myvzw.com | 70.195.74.199 |

### Nome di dominio {#domain-name}

Il nome di dominio è il nome di dominio dell’indirizzo IP del visitatore. Non è il nome di dominio del sito Web utilizzato con [!DNL Target]. Questo nome di dominio è correlato all’indirizzo IP del visitatore e a volte è chiamato nome host. È simile al nome dell’ISP. A volte il nome host fa riferimento ai nomi più vecchi delle aziende che hanno modificato il loro nome ISP ma non il dominio.

### Velocità di connessione {#connection-speed}

La velocità di connessione è la velocità della connessione del visitatore a Internet. Le opzioni includono: banda larga, cavo, dialup, mobile, oc3, oc12, satellite, t1, t2, wireless e xdsl.

Questo campo si basa sul tipo di connessione e non sulla velocità effettiva. [!DNL Target] non può determinare la velocità di connessione esatta. Il tipo di connessione a banda larga viene utilizzato quando non vi è alcuna indicazione di altri tipi di connessione, pertanto non è possibile scegliere un tipo specifico.

## Video di formazione {#training-video}

+++ Creazione di un pubblico

Questo video include informazioni sull’utilizzo delle categorie di pubblico:

* Creazione di un pubblico
* Definizione delle categorie di pubblico

>[!VIDEO](https://video.tv.adobe.com/v/3507776?captions=ita)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-network.md}}
