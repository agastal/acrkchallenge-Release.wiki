# Privacy e dati

*[English](Privacy-and-data)*

**acrk-tray non raccoglie dati personali.** Non chiede e-mail, account o password, non legge
niente sul tuo PC (nome del computer, utente Windows, hardware) e non traccia come lo usi. Il
setup mostra questa pagina prima dell'installazione.

## Cosa viene inviato al sito

Niente, finché non [colleghi l'app](Collegamento-al-sito). Dopo, soltanto:

| Dato | Quando | Perché |
| --- | --- | --- |
| il nome pilota che scegli | al collegamento | il nome nelle classifiche: va bene un soprannome |
| tempo, tempi intermedi, penalità, prova, auto, meteo, ora del giorno, data della prova, versione dell'app | dopo ogni prova conclusa | le classifiche e le sfide |
| la traccia della prova: la distanza percorsa circa quattro volte al secondo, dal via all'arrivo (nessuna posizione sulla mappa, niente sterzo, acceleratore o freno); il sito la conserva solo per il tuo miglior tempo su ogni prova, auto e condizioni | dopo ogni prova conclusa (dalla 0.16.0) | il distacco da quel tempo durante la guida, anche per altri piloti che lo sfidano |
| il tempo del cronometro dell'app, prova e auto come le mostra il gioco | dopo una prova conclusa che il gioco non ha salvato | l'organizzatore, che la controlla prima che conti |
| screenshot della schermata della sessione del gioco | quando si carica una prova | verificare la configurazione della prova (sotto) |
| armamento, partenza, riavvio o uscita di un tentativo | durante un tentativo | le regole della sfida |
| le regole di gara del Rally Weekend (danni, usura, guasti, penalità, riavvio, Hardcore) | dopo una prova di un rally preparato dall'app (dalla 0.19.0) | verificare che siano quelle del rally |

Il sito (ACRK Challenge, ospitato su Cloudflare) non registra indirizzi IP. Tempi e nomi pilota
sono pubblici nelle classifiche.

## Screenshot automatici

Il gioco non salva sempre il meteo di una prova: lo tiene solo per il tuo miglior tempo con
quell'auto su quella prova. Per questo, quando avvii una prova dalla **schermata della
sessione** del gioco ("Prove libere", con prova, auto, meteo previsto e ora del giorno, prima
del caricamento), acrk-tray cattura un'immagine di quella schermata e la invia insieme alle
prove di quella speciale. L'organizzatore la usa per verificare prova, auto, meteo e ora del
giorno.

- Cattura **solo la finestra di Assetto Corsa Rally**, e solo mentre il gioco è in primo piano.
  Mai il desktop, altri programmi o altri schermi.
- Mostra quello che mostra il gioco in quel momento, **compreso il nome del tuo profilo di
  gioco** se il gioco lo visualizza lì.
- È un JPEG di circa 150 KB, largo 1600 pixel.
- **La vede solo l'organizzatore**, nella console del sito. Non compare nelle pagine pubbliche.
- Una copia resta nella cartella della sessione sul tuo PC.
- L'app osserva quella schermata finché è aperta, anche quando non registra, così una
  registrazione avviata quando sei già nella prova ha comunque l'immagine. Finché non viene
  inviata una prova, l'immagine resta nella memoria dell'app e non va da nessuna parte.

L'app cattura anche **due piccole immagini della finestra di gioco** (800 pixel di larghezza): una
sulla linea di partenza, prima del via, e una qualche secondo dopo ogni arrivo, mentre rallenti dopo
il traguardo. Vanno con quella prova accanto alla schermata della sessione: mostrano quanta neve o
acqua c'è sulla strada, e se è cambiata durante la prova, che la schermata della sessione non dice.
Quella dopo l'arrivo non viene presa se riavvii o torni al menu subito dopo il traguardo. Valgono le
stesse regole qui sopra (dalla 0.12.0).

Quando l'app non ha visto la schermata della sessione prima del caricamento (un'altra modalità,
l'app avviata dentro la prova, il gioco non in primo piano), quell'immagine dopo l'arrivo la
sostituisce, intera: la strada mostra il meteo, e l'interfaccia del gioco l'ora del giorno e il
tempo. Con quella, o senza alcuna immagine, va una breve nota tecnica sul perché mancava la
schermata (dimensioni della finestra, il colore dove si cerca la barra rossa, se la cattura è
risultata nera), che vede solo l'organizzatore (la nota dalla 0.9.0; fino alla 0.11 l'immagine
veniva presa sulla linea di partenza).

A schermo intero esclusivo la cattura può risultare nera; la modalità finestra senza bordi lo
evita.

## Rally preparati dall'app

Dalla 0.19.0, per un rally del sito, *Prepara il rally* nella finestra [Sfide](Sfide) scrive il rally
(prove, meteo e ora di ognuna, auto, regole di gara) nel **Rally Weekend del salvataggio del gioco**
(`PlayerDataSaveSlot.sav`), dopo una conferma e **a gioco chiuso**: il gioco riscrive il salvataggio
quando si chiude. Dalla 0.20.0 lo fa anche da sola, per il Real Rally aperto: all'avvio dell'app, alla
chiusura del gioco e ogni 30 minuti, sempre a gioco chiuso (si spegne in Impostazioni, *Prepara da sola
il Real Rally aperto*). Un Rally Weekend tuo in corso non viene toccato; un rally del sito già chiuso e
ancora in corso nel gioco viene sostituito, e le sue prove non corse valgono come ritiro. Prima l'app ne tiene una copia in
`%LOCALAPPDATA%\acrk-tray\save-backups` (le ultime 15), che puoi rimettere al suo posto a mano.
Cambia solo il Rally Weekend: i risultati di prove libere e time attack restano come sono.

## Cosa resta sul tuo PC

| Dati | Dove | Lascia il PC? |
| --- | --- | --- |
| impostazioni (nome pilota, lingua, scorciatoie) | `%LOCALAPPDATA%\acrk-tray\config.ini` | no |
| chiave di collegamento, protetta con Windows DPAPI (leggibile solo dal tuo account Windows) | `%LOCALAPPDATA%\acrk-tray\account.ini` | no: il sito ne tiene solo un'impronta |
| risultati in attesa di invio | `%LOCALAPPDATA%\acrk-tray\outbox` | sì, come elencato sopra |
| le tracce del [pannello pilota](Pannello-pilota) (il tuo tempo metro per metro sui tuoi record, per il distacco) | `%LOCALAPPDATA%\acrk-tray\traces` | no |
| copie del salvataggio del gioco prima di preparare un rally (le ultime 15) | `%LOCALAPPDATA%\acrk-tray\save-backups` | no |
| cosa ha fatto la preparazione dei rally (nomi dei rally, scritto o perché no) | `%LOCALAPPDATA%\acrk-tray\rally.log` | solo con i dati per l'assistenza |
| sessioni registrate: telemetria, copie del salvataggio del gioco, screenshot, un registro; cancellate dall'app dopo 30 giorni o oltre 500 MB (dalla 0.6.2) | `%TEMP%\acr-sessions` | no, a parte risultati e screenshot elencati sopra |

Per aprirla scrivi `%TEMP%\acr-sessions` nella barra degli indirizzi di Esplora file. Puoi cancellarla quando vuoi. La
disinstallazione propone di cancellare entrambe le cartelle.

## Profilo pubblico sul sito

Dalla 0.23.0. **Spento per default.** Solo se lo attivi tu in [Impostazioni](Impostazioni-e-scorciatoie)
(*Profilo pubblico sul sito*), il sito mostra a tutti una pagina con i numeri delle tue prove: km guidati e grado,
prove, stage e auto preferiti, costanza (la media contro il migliore), record e piazzamenti nelle sfide e nei Real
Rally. Nelle classifiche il tuo nome porta a quella pagina, con il badge del grado. Sono calcolati da quello che il
sito ha già: l'app manda solo la scelta, acceso o spento.

Lo spegni quando vuoi, e la pagina smette subito di essere visibile; tempi e piazzamenti restano nelle classifiche come
sempre, come per chi non l'ha mai acceso. Se lo cambi con l'app offline, la scelta parte al primo collegamento.
*Il mio profilo* nel menu apre la tua pagina con un link personale valido 24 ore, che la mostra a te anche quando è
privata. Come si calcolano i numeri: [Profilo pilota](Profilo-pilota).

## Stage della community

Solo se lo scegli dal menu (*Stage della community...*), l'app scarica da GitHub (il repository
pubblico [agastal/acrkchallenge-Stages](https://github.com/agastal/acrkchallenge-Stages)) gli stage
fatti dall'organizzatore, ne controlla la firma e lo SHA-256 di ogni file e li copia, a gioco chiuso,
nella cartella del gioco (`acr\Content\Paks\~mods`, file `zz_acrxs_*`). Non viene inviato niente che ti
riguardi. I file scaricati restano in `%LOCALAPPDATA%\acrk-tray\stages`.

Con degli stage installati, all'avvio e alla chiusura del gioco l'app chiede a GitHub se ce ne sono di
nuovi, e li toglie dal gioco se Steam lo ha aggiornato, finché non escono quelli per la nuova versione.
*Disinstalla* nella stessa finestra, o la disinstallazione dell'app, li tolgono dal gioco. Vedi
[Stage della community](Stage-della-community).

## Dati per l'assistenza

Quando un tempo o un tentativo non arriva al sito, **Invia dati per l'assistenza...** nel menu
manda all'organizzatore quello che gli serve per capire perché. Solo quando lo scegli tu, e dopo
una conferma, dove una casella ti lascia descrivere il problema (facoltativo). Lo zip contiene:

- quello che hai scritto in quella casella, se hai scritto qualcosa (`message.txt`);
- il registro (`events.log`), i risultati letti e la telemetria delle tue ultime sessioni, con le
  ultime copie del salvataggio e gli screenshot della schermata della sessione;
- le impostazioni dell'app (`config.ini`), cosa ha fatto la preparazione dei rally (`rally.log`) e i
  tempi ancora da inviare (`outbox`, compresi quelli rifiutati con il motivo);
- il salvataggio del gioco (`PlayerDataSaveSlot.sav`);
- un rapporto: versione dell'app e di Windows, lingua, ora e fuso orario, se il gioco è aperto,
  stato del collegamento (se la chiave c'è e si decifra, **mai la chiave**), l'elenco dei file di
  quelle cartelle, e dove è installato il gioco (le librerie di Steam, la cartella e la versione del
  gioco) con i file della sua cartella `~mods` e gli [stage della community](Stage-della-community)
  che l'app ci ha messo.

La cartella dell'utente Windows nei percorsi compare come `%USERPROFILE%`. Telemetria e
salvataggio vengono dal gioco e possono contenere il nome del tuo profilo di gioco. **Lo vede solo
l'organizzatore**, nella console del sito, e viene cancellato dopo 30 giorni. Se l'invio non
riesce, lo zip resta sul tuo Desktop e decidi tu se mandarlo.

## Controllo aggiornamenti

Una volta al giorno, a partire da 20 secondi dopo l'avvio, acrk-tray chiede a GitHub
(`api.github.com`) l'ultima release di questo repository. La richiesta non contiene niente che
ti riguardi; GitHub la vede come una qualsiasi richiesta web. Quando c'è una versione più
recente l'app te lo dice. Installarla (un clic nel menu, o da sola a gioco chiuso se lo attivi)
scarica il setup dalla stessa release su GitHub, anche qui senza niente che ti riguardi, e lo
esegue solo se porta la firma dell'organizzatore. Il controllo si spegne nelle *Impostazioni*. Vedi [Aggiornamenti](Aggiornamenti).

## Domande

Apri una [issue](https://github.com/agastal/acrkchallenge-Release/issues) in questo repository.
