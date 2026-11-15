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
   dopo il riavvio conta come quello, e una notifica lo dice. Lo stesso dopo l'arrivo: se ti restano
   tentativi e rifai la prova senza lasciare la speciale (per esempio dalla schermata dei risultati), la
   prova che parte è il tentativo successivo, armato dall'app (dalla versione 0.21.0). Tornando al menu
   l'app smette di aspettare: per il tentativo dopo, armalo dalla finestra.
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

## Real Rally

Un **Real Rally** è un rally vero, di più giorni, da correre quando vuoi durante la settimana: si guida
nella modalità **Rally Weekend** del gioco, che ha meteo, ora e condizioni del fondo per ogni prova, i
parchi assistenza e le regole di gara (danni, usura, guasti, penalità). La guida completa per i piloti è
sul sito: <https://ch.acrkhotlap.workers.dev/real-rally>.

Serve acrk-tray **0.20.0** o successiva. Nella finestra *Sfide* il Real Rally ha una scheda sua, viola,
con lo stato di ogni prova e il pulsante **Prepara il rally**.

### Preparato dall'app

Con *Prepara da sola il Real Rally aperto* (in [Impostazioni](Impostazioni-e-scorciatoie), attiva di
serie) non c'è niente da premere: a gioco chiuso l'app scrive il Real Rally aperto nel salvataggio del
gioco (prove, meteo, ora, condizioni del fondo, auto, regole), dopo averne tenuto una copia in
`%LOCALAPPDATA%\acrk-tray\save-backups`. Ci prova all'avvio, quando chiudi il gioco e ogni 30 minuti a
gioco chiuso; un fumetto dice quando è pronto, e aprendo il gioco la registrazione dei tempi parte da
sola. Prove libere e time attack non vengono toccati.

- Un Real Rally già chiuso ancora in corso nel gioco viene sostituito da quello nuovo: le sue prove non
  corse valgono come ritiro.
- Un Rally Weekend tuo, in corso, non viene toccato: un fumetto ti chiede di finirlo o di ritirarti, e
  il Real Rally viene preparato alla chiusura successiva del gioco.

A mano: chiudi il gioco, *Sfide...* → la scheda del Real Rally → **Prepara il rally** → conferma.

### Nel gioco

1. **Racing > Rally > Rally Weekend**: trovi prove, meteo, ore e auto già impostati. **Non cambiare
   niente nel menu** (meteo, condizioni del tracciato, ora, auto, regole): la prova non conterebbe.
2. **START RALLY**, scegli le gomme (J) e **CONFIRM**.
3. Corri le prove nell'ordine. Dopo l'arrivo aspetta una ventina di secondi: il gioco salva il
   risultato, l'app lo manda e un fumetto dice se la prova è valida o perché non conta.
4. Ai parchi assistenza ripara e cambia le gomme: danni e usura si portano fino al parco successivo.

Puoi fermarti e riprendere un altro giorno, ma **solo da un parco assistenza**: esci dal gioco da lì e
il rally resta in corso. Chiudendo il gioco in altro modo (Alt+F4, o a metà prova) il gioco riparte dalla
prima prova: le prove già corse restano valide, rifarle non conta.

### Regole

- **Ogni prova al primo colpo.** Un riavvio dal menu di pausa, o il gioco chiuso a metà prova o prima
  che il risultato sia salvato, ritira la prova (*riavvio a metà prova*). Tornare al menu a metà prova è un ritiro anche per il
  gioco.
- Conta il **primo risultato** di ogni prova dentro la finestra del rally; una prova già corsa, rifatta,
  non conta (*già corsa, conta il primo risultato*).
- Meteo, ora, condizioni del fondo, auto e regole devono essere quelli del rally: altrimenti la prova è
  ritirata (*condizioni diverse da quelle della sfida*, *auto non ammessa*, *regole di gara cambiate nel
  menu*).
- Una prova non corsa entro la chiusura vale come ritiro; la classifica generale segue la regola del
  rally sui ritiri (vedi sopra, *In un evento multi-prova*), scritta nella sua pagina.
- Non c'è niente da armare. L'app però deve **registrare dall'inizio della prova**: con
  *Prepara da sola* la registrazione parte da sola quando premi START RALLY, o quando si carica una prova
  del rally con il Rally Weekend in corso (come quando lo riprendi dal parco assistenza). Aprire il gioco,
  o guidare in un'altra modalità, non la accende.
- Le prove di un Real Rally arrivano **senza foto**: meteo, ora, condizioni e regole li legge l'app dal
  salvataggio e li controlla il sito.

