---
keywords: script di profilo;attributi script di profilo;attività reciprocamente esclusive
description: Scopri come utilizzare gli attributi del profilo per impostare in Adobe [!DNL Target] test che confrontano più attività ma non permettono agli stessi visitatori di partecipare a ogni attività.
title: Posso utilizzare gli script di profilo per testare attività reciprocamente esclusive?
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: b0b23887-3339-411e-9f5c-64f9d1ba778c
TQID: https://experienceleague.adobe.com/9BA1U7UXUyrBWjUohZpXj-v-O-DepEISMFgkaDnVuPU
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
source-wordcount: '750'
ht-degree: 23%
---
# Utilizzare gli script di profilo per testare attività reciprocamente esclusive {#mutually-exclusive-activities}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come utilizzare gli attributi del profilo in [!DNL Adobe Target] per impostare test che confrontino due o più attività senza consentire agli stessi visitatori di partecipare a ogni attività.

>[!ENDSHADEBOX]

La verifica delle attività reciprocamente esclusive impedisce al visitatore di un’attività di influenzare i risultati del test per le altre attività. Quando un visitatore partecipa a più attività, può essere difficile determinare se un incremento positivo o negativo è derivato dall’esperienza del visitatore con una attività o se le interazioni tra più attività hanno influenzato i risultati di una o più attività.

Ad esempio, è possibile testare due aree di un sistema di e-commerce: rendendo il pulsante &quot;Aggiungi al carrello&quot; rosso invece di blu e un nuovo processo di pagamento che riduce il numero di passaggi da cinque a due. Se entrambe le attività hanno lo stesso evento di successo (un acquisto completato), può essere difficile determinare se il pulsante rosso migliora le conversioni o se le stesse conversioni sono state aumentate a causa del miglioramento del processo di pagamento. Separando i test in attività che si escludono a vicenda, ogni modifica può essere testata in modo indipendente.

## Prima di iniziare {#before-you-begin}

Quando utilizzi questi script di profilo, tieni presenti le seguenti informazioni:

* Lo script di profilo deve essere eseguito prima dell’avvio dell’attività e deve rimanere invariato per tutta la durata dell’attività.
* Questa tecnica riduce la quantità di traffico nell’attività, il che potrebbe richiedere un’esecuzione più lunga. Tenere conto di questo fatto nella stima della durata dell’attività.

## Configurare due attività {#two-activities}

Imposta due attività che vedano ciascuna un gruppo diverso di visitatori, in modo che nessun visitatore partecipi a entrambe le attività.

1. Per ordinare i visitatori in gruppi che vedono ciascuno una diversa attività, crea un attributo di profilo. Un attributo di profilo può indirizzare un visitatore verso uno di due o più gruppi. Per impostare un attributo di profilo denominato “twogroups”, crea lo script seguente:

   ```javascript
   if (!user.get('twogroups')) { 
       var ran_number = Math.floor(Math.random() * 100); 
       if (ran_number <= 49) { 
           return 'GroupA'; 
       } else { 
           return 'GroupB'; 
       } 
   }
   ```

   Le seguenti righe dello script determinano il gruppo del visitatore:

   | LINE | Funzionamento |
   | --- | --- |
   | `if (!user.get('twogroups'))` | Determina se l&#39;attributo di profilo *twogroups* è impostato per il visitatore corrente. Se l’attributo è già impostato, non è necessaria alcuna ulteriore azione. |
   | `var ran_number=Math.floor(Math.random() *100)` | Dichiara una nuova variabile chiamata ran_number, imposta il suo valore su un decimale casuale tra 0 e 1, quindi lo moltiplica per 100 e lo arrotonda verso il basso per creare un intervallo di 100 (0-100). Questo intervallo è utile per specificare una percentuale di visitatori che visualizzano l’attività. |
   | `if (ran_number <= 49)` | Inizia una routine che determina il gruppo a cui appartiene il visitatore. Se il numero restituito è 0-49, il visitatore viene assegnato a GroupA. Se il numero è 50-100, il visitatore viene assegnato a GroupB. Il gruppo determina l’attività che verrà visualizzata dal visitatore. |

1. Dopo aver creato l&#39;attributo profile, impostare la prima attività per eseguire il targeting della popolazione desiderata richiedendo che il parametro del profilo utente `user.twogroups` corrisponda al valore specificato per GroupA.

   >[!NOTE]
   >
   >Scegli una mbox all’inizio della pagina. Questo codice determina se un visitatore riceve l’attività. Se il browser incontra subito una mbox, questa può essere utilizzata per impostare questo valore.

1. Impostare la seconda attività in modo che il parametro del profilo utente `user.twogroups` corrisponda al valore specificato per GroupB.

## Impostare tre o più attività {#three-or-more}

L’impostazione di tre o più attività reciprocamente esclusive è simile all’impostazione di due, ma è necessario modificare l’attributo di profilo JavaScript per creare un gruppo separato per ogni attività e determinare chi visualizzerà ciascuna. La generazione di numeri casuali è diversa, a seconda che venga creato un numero di gruppi pari o dispari.

Ad esempio, per creare quattro gruppi, utilizza il seguente JavaScript:

```javascript
if (!user.get('fourgroups')) { 
    var ran_number = Math.floor(Math.random() * 100); 
    if (ran_number <= 24) { 
        return 'GroupA'; 
    } else if (ran_number <= 49) { 
        return 'GroupB'; 
    } else if (ran_number <= 74) { 
        return 'GroupC'; 
    } else { 
        return 'GroupD'; 
    } 
}
```

In questo esempio, la matematica utilizzata per generare il numero casuale che assegna un visitatore a un gruppo è identica a quella con solo due gruppi. Si genera un decimale casuale, che viene quindi arrotondato per creare un numero intero.

### Usa un numero dispari di gruppi {#odd-groups}

Se viene creato un numero dispari di gruppi o un numero qualsiasi in cui 100 non viene diviso in modo uniforme, non arrotondare il decimale per difetto a un numero intero. Se non si arrotonda il decimale, è possibile specificare intervalli non interi. A questo scopo, modifica la seguente riga:

| | LINE |
| --- | --- |
| Sostituisci | `var ran_number=Math.floor(Math.random()*100);` |
| Con | `var ran_number=Math.random()*100;` |

Ad esempio, per suddividere i visitatori in tre gruppi uguali, utilizza il codice seguente:

```javascript
if (!user.get('threegroups')) { 
    var ran_number = Math.random() * 100; 
    if (ran_number <= 32.33) { 
        return 'GroupA'; 
    } else if (ran_number <= 65.66) { 
        return 'GroupB'; 
    } else { 
        return 'GroupC'; 
    } 
}
```

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-use-profile-scripts-to-test-mutually-exclusive-activities.md}}
