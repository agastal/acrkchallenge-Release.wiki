# Sfide

*[English](Challenges)*

ACRK Challenge ha tre tipi di eventi:

- **Time attack**: sempre aperto. Ogni prova, auto, condizione e direzione ha la sua classifica,
  e ogni prova che guidi conta, purché acrk-tray stia registrando (sotto).
- **Weekly**: una prova in una finestra di tempo.
- **Multi-prova**: più prove, ognuna con la sua finestra, a volte da guidare in ordine o con
  l'auto della prima prova.

Una weekly o un evento multi-prova può contare **ogni prova** nella finestra, oppure dare un
numero limitato di **tentativi** (uno solo, o il migliore di N). Con i tentativi limitati devi
**armare** il tentativo nell'app prima di guidare: a questo serve la finestra Sfide.

▶ **[Il video](https://youtu.be/zv3PF5JNkZ8)** mostra tutto questo in tre minuti: registrare il time attack,
armare un tentativo, cosa lo ritira e le regole delle multi-prova.

## Time attack

Niente da armare e niente da scegliere nella finestra Sfide: quello che conta è che acrk-tray **stia
registrando** mentre guidi.

1. Prima di guidare fai clic sull'icona dell'app, oppure scegli **Avvia registrazione tempi** dal menu (clic
   destro) o premi la scorciatoia (Ctrl+Maiusc+F9 di serie). L'icona diventa ambra, poi rossa
   quando il gioco è trovato.
2. Guida tutte le prove che vuoi: ogni prova conclusa arriva al sito con il suo tempo, e il tuo
   migliore su ogni combinazione di prova, auto, condizioni e direzione entra nella sua classifica.
3. Quando hai finito, un altro clic sull'icona, **Ferma registrazione tempi** o Ctrl+Maiusc+F10, oppure
   lasciala attiva.

Per non doverci pensare, attiva *Registra da solo quando il gioco è aperto* in
[Impostazioni](Impostazioni-e-scorciatoie): la registrazione parte quando apri il gioco e si ferma
quando lo chiudi.

Senza la registrazione tempi attiva le prove che guidi non vengono inviate. Vale lo stesso per una weekly o un
evento multi-prova che conta ogni prova. Armare un tentativo (sotto) avvia la registrazione da solo e
la ferma quando il tentativo finisce, a meno che il gioco non sia aperto e la registrazione
automatica attiva.

![Avviare e fermare la registrazione tempi dal menu dell'app](https://raw.githubusercontent.com/agastal/acrkchallenge-Release/main/media/time-attack-it.png)

---

## Weekly e multi-prova

### La finestra

Si apre dal menu dell'app: **Sfide...** (serve che l'app sia
[collegata](Collegamento-al-sito)). Ogni scheda è una prova:

- l'evento in alto, la prova sotto (`SS2` in un evento multi-prova);
- condizioni, auto ammesse, data di chiusura e tentativi;
- lo stato a destra:

| Stato | Significato |
| --- | --- |
| **Pronta** | puoi armare un tentativo |
| **Armato** / **In corso** | il tentativo è armato / lo stai guidando |
| **In attesa di convalida** | il gioco non ha salvato la tua prova: l'organizzatore la controlla e chiude il tentativo; basta aspettare |
| **Fatta** | l'hai conclusa |
| **Ritirato** | il tentativo è finito senza un arrivo valido |
| **Tentativi finiti** | hai usato tutti i tentativi |
| **Ogni prova conta** | niente da armare: conta il tuo miglior tempo nella finestra |
| **Non ancora aperta** / **Chiusa** | fuori dalla finestra della prova |
| **Chiudi prima la speciale precedente** | un evento multi-prova da guidare in ordine |

![Finestra Sfide](https://raw.githubusercontent.com/agastal/acrkchallenge-Release/main/media/challenges-it.png)

Il riquadro sotto l'elenco riporta la regola della prova selezionata. **Aggiorna** ricarica
l'elenco.

### Guidare un tentativo

1. Seleziona una prova **Pronta** e premi **Avvia il mio tentativo** (o fai doppio clic).
2. Conferma. L'avviso è esplicito apposta: con un solo tentativo un riavvio è un ritiro.
   Con più tentativi, un riavvio ritira questo e arma subito il successivo: la prova che parte
   dopo il riavvio conta come quello, e una notifica lo dice.
3. L'app arma il tentativo sul sito, avvia la registrazione se non era attiva e mostra
   *Tentativo armato: fai la prova adesso, senza riavviare*.
4. Nel gioco carica **quella prova, con un'auto ammessa e le condizioni della sfida**, e
   guidala fino all'arrivo.
5. Dopo l'arrivo (una ventina di secondi, il tempo che il gioco impiega a salvare) una notifica
   dice *Tentativo chiuso* con il tempo che conta.

Un tentativo armato che non hai ancora iniziato si può abbandonare con **Annulla tentativo**.

### Cosa ritira un tentativo

| Motivo | Quando |
| --- | --- |
| riavvio a metà prova | hai riavviato la prova |
| uscito dalla prova | sei tornato al menu, o hai fermato la registrazione, prima dell'arrivo |
| prova / condizioni / auto sbagliate | la prova non corrisponde alla sfida |
| auto cambiata rispetto alla prima speciale | un evento multi-prova che vincola l'auto della SS1 |
| gioco chiuso | il gioco è stato chiuso prima dell'arrivo |
| tempo massimo scaduto | un tentativo iniziato senza risultato dopo 45 minuti |

Una pausa non è un ritiro. Un tentativo armato che nessuno inizia decade dopo 6 ore o alla
chiusura della prova. L'organizzatore può restituire un tentativo se qualcosa è andato storto
dal lato dell'app.

**In un evento multi-prova** un ritiro, o una speciale chiusa senza averla corsa, segue la regola
dell'evento, scritta nella sua pagina:

- **rientro con penalità**: su quella speciale prendi il tempo del più lento che l'ha finita, più la
  penalità dell'evento (per esempio +5:00), e resti nella classifica generale. Finché la speciale è
  aperta quel tempo può ancora crescere;
- **fuori dal rally**: lasci la classifica generale e compari in fondo, senza posizione.

### Avviso prima della partenza

Con un tentativo armato, quando una prova inizia a caricarsi l'app la confronta con quella della
sfida. Se è chiaramente un'altra prova emette tre note uguali e mostra *Controlla la prova*: torna
al menu **prima della partenza** e carica quella giusta. Uscire prima della partenza non costa
niente; se la guidi, il sito ritira il tentativo come *prova sbagliata*.

Il controllo riguarda solo il nome della prova: la direzione (normale o inversa) e l'auto non si
distinguono da quello che mostra il gioco, perché quelle parole sono nella tua lingua. Il sito le
controlla comunque tutte dopo la prova, quindi guarda la schermata della sessione prima di
partire.

## Rally (Rally Weekend)

Dalla 0.19.0 un rally del sito si corre nel **Rally Weekend** del gioco, che ha meteo e ora per ogni
prova, il parco assistenza e le regole di gara. Nella finestra *Sfide* ha una scheda sua (viola se è
un test) e il pulsante **Prepara il rally**:

1. chiudi il gioco: l'app scrive nel salvataggio, e il gioco lo riscrive quando si chiude;
2. *Prepara il rally* e conferma: l'app tiene una copia del salvataggio in
   `%LOCALAPPDATA%\acrk-tray\save-backups`, scrive prove, meteo, ora, auto e regole nel Rally Weekend
   e avvia la registrazione dei tempi;
3. apri il gioco: **Racing > Rally > Rally Weekend > START RALLY**, scegli le gomme e conferma;
4. corri le prove nell'ordine. **Non cambiare meteo, ora, auto o regole nel menu**: la prova non
   conterebbe.

Non c'è niente da armare e i riavvii sono permessi: conta il **primo risultato salvato** di ogni prova
dentro la finestra del rally. Dopo ogni prova un fumetto dice se è valida o perché non conta (meteo,
ora, auto o regole diversi da quelli del rally). Se il rally è già in corso nel gioco, l'app ti dice
solo di continuarlo. Una prova non corsa entro la chiusura vale come ritiro.
