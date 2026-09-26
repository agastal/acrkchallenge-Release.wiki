# Sfide

*[English](Challenges)*

ACR Challenge ha tre tipi di eventi:

- **Time attack**: sempre aperto. Ogni prova, auto, condizione e direzione ha la sua classifica,
  e ogni prova che guidi conta da sola. Nell'app non c'è niente da fare.
- **Weekly**: una prova in una finestra di tempo.
- **Multi-prova**: più prove, ognuna con la sua finestra, a volte da guidare in ordine o con
  l'auto della prima prova.

Una weekly o un evento multi-prova può contare **ogni prova** nella finestra, oppure dare un
numero limitato di **tentativi** (uno solo, o il migliore di N). Con i tentativi limitati devi
**armare** il tentativo nell'app prima di guidare: a questo serve la finestra Sfide.

![Finestra Sfide](https://raw.githubusercontent.com/agastal/acrkchallenge-Release/main/media/challenges-it.png)

## La finestra

Si apre dal menu del pallino: **Sfide...** (serve che l'app sia
[collegata](Collegamento-al-sito)). Ogni scheda è una prova:

- l'evento in alto, la prova sotto (`SS2` in un evento multi-prova);
- condizioni, auto ammesse, data di chiusura e tentativi;
- lo stato a destra:

| Stato | Significato |
| --- | --- |
| **Pronta** | puoi armare un tentativo |
| **Armato** / **In corso** | il tentativo è armato / lo stai guidando |
| **Fatta** | l'hai conclusa |
| **Ritirato** | il tentativo è finito senza un arrivo valido |
| **Tentativi finiti** | hai usato tutti i tentativi |
| **Ogni prova conta** | niente da armare: conta il tuo miglior tempo nella finestra |
| **Non ancora aperta** / **Chiusa** | fuori dalla finestra della prova |
| **Chiudi prima la speciale precedente** | un evento multi-prova da guidare in ordine |

Il riquadro sotto l'elenco riporta la regola della prova selezionata. **Aggiorna** ricarica
l'elenco.

## Guidare un tentativo

1. Seleziona una prova **Pronta** e premi **Avvia il mio tentativo** (o fai doppio clic).
2. Conferma. L'avviso è esplicito apposta: con un solo tentativo un riavvio è un ritiro.
3. L'app arma il tentativo sul sito, avvia la registrazione se non era attiva e mostra
   *Tentativo armato: fai la prova adesso, senza riavviare*.
4. Nel gioco carica **quella prova, con un'auto ammessa e le condizioni della sfida**, e
   guidala fino all'arrivo.
5. Dopo l'arrivo (una ventina di secondi, il tempo che il gioco impiega a salvare) una notifica
   dice *Tentativo chiuso* con il tempo che conta.

Un tentativo armato che non hai ancora iniziato si può abbandonare con **Annulla tentativo**.

## Cosa ritira un tentativo

| Motivo | Quando |
| --- | --- |
| riavvio a metà prova | hai riavviato la prova |
| uscito dalla prova | sei tornato al menu, o hai fermato la registrazione, prima dell'arrivo |
| prova / condizioni / auto sbagliate | la prova non corrisponde alla sfida |
| auto cambiata rispetto alla prima speciale | un evento multi-prova che vincola l'auto della SS1 |
| tempo massimo scaduto | un tentativo iniziato senza risultato dopo 45 minuti |

Una pausa non è un ritiro. Un tentativo armato che nessuno inizia decade dopo 6 ore o alla
chiusura della prova. L'organizzatore può restituire un tentativo se qualcosa è andato storto
dal lato dell'app.

Il gioco mostra i nomi di prove e auto nella tua lingua, quindi l'app non può ancora avvisarti
*prima* della partenza che la prova o l'auto non sono quelle della sfida: il sito ritira il
tentativo dopo la prova. Controllale nella schermata della sessione del gioco prima di partire.
