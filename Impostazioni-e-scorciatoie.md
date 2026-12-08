# Impostazioni e scorciatoie

*[English](Settings-and-shortcuts)*

**Impostazioni...** nel menu contiene:

- **Nome pilota**: obbligatorio, al massimo 60 caratteri; il nome nelle classifiche.
- **Lingua**: *Automatica* segue la lingua di Windows quando è italiano, inglese, francese,
  tedesco o spagnolo, altrimenti inglese. La finestra cambia appena la scegli (Annulla torna
  indietro).
- **Mostra la schermata iniziale all'avvio**: attiva di serie.
- **Avvia acrk-tray all'accesso a Windows**: l'app parte da sola, senza schermata iniziale.
  L'opzione *Avvia con Windows* del setup imposta la stessa cosa; qui la cambi quando vuoi.
- **Controlla una volta al giorno se ci sono nuove versioni**: attiva di serie. Spenta, l'app
  non chiede niente a GitHub (vedi [Aggiornamenti](Aggiornamenti)).
  - **Installale da sola, a gioco chiuso**: spenta di serie. Accesa, una nuova versione viene
    installata appena non c'è niente in corso, senza clic.
- **Registra da solo quando il gioco è aperto**: spenta di serie. Accesa, la registrazione parte quando
  apri Assetto Corsa Rally e si ferma quando lo chiudi. Se la fermi a mano con il gioco aperto,
  riparte alla prossima apertura del gioco.
- **Prepara da sola il Real Rally aperto, a gioco chiuso**: attiva di serie (dalla 0.20.0). Scrive nel
  salvataggio del gioco il Real Rally aperto e accende la registrazione quando lo inizi (START RALLY) o
  carichi una sua prova; vedi
  [Sfide](Sfide#real-rally).
- **Tieni il pannello pilota sopra le altre finestre**: attiva di serie; vedi [Pannello pilota](Pannello-pilota).
- **Sposta il puntatore del mouse in un angolo al via della prova**: spenta di serie. Accesa, quando parte
  il cronometro il puntatore va nell'angolo in basso a destra dello schermo del gioco, fuori dai piedi per
  tutta la prova (dalla 0.12.0; funziona mentre l'app registra, e non tocca un puntatore su un altro monitor).
- **Profilo pubblico sul sito**: spenta di serie (dalla 0.23.0). Accesa, il sito mostra a tutti la pagina con i tuoi
  numeri (km e grado, prove, preferiti, record, piazzamenti) e nelle classifiche il tuo nome porta lì; vedi
  [Privacy e dati](Privacy-e-dati#profilo-pubblico-sul-sito). *Il mio profilo* nel menu la apre comunque per te.
- **Scorciatoie**: tasti globali che funzionano con il gioco in primo piano.

| Comando | Predefinita |
| --- | --- |
| Avvia registrazione tempi | Ctrl+Maiusc+F9 |
| Ferma registrazione tempi | Ctrl+Maiusc+F10 |
| Posiziona l'overlay | Ctrl+Maiusc+F8 |

- Fai clic su un campo e premi la nuova combinazione; **Cancella** la toglie, **Predefiniti**
  le ripristina tutte. Un tasto premuto senza Ctrl o Alt diventa Ctrl+Alt+tasto.
- La stessa combinazione per Avvia e Ferma la trasforma in un interruttore.
- Una combinazione già usata da un altro programma viene rifiutata con un messaggio. Mentre
  acrk-tray è attivo, il gioco non riceve i tasti usati come scorciatoie.

Servono di rado: con la registrazione automatica non c'è niente da avviare, e armare un
tentativo di una sfida avvia la registrazione da solo (e la ferma quando il tentativo finisce, se
il gioco non la tiene attiva). Una registrazione avviata a mano resta attiva finché non la fermi, e
ogni prova al suo interno arriva al time attack.

## Suoni

Mentre guidi l'app non si vede, e Windows trattiene le notifiche quando un gioco è a schermo
intero: per questo quello che conta ha anche un suono.

| Suono | Quando |
| --- | --- |
| due note in salita / in discesa | la registrazione tempi parte / si ferma (scorciatoia o clic sull'icona) |
| un tono basso | una scorciatoia non può agire (già in registrazione, niente da fermare, manca il nome) |
| una nota breve e acuta | un tempo è arrivato al sito |
| tre note in salita | un tentativo di una sfida si è chiuso con un tempo valido |
| due note in discesa | un tentativo è stato ritirato |
| tre note uguali | avviso prima della partenza: la prova che si sta caricando non è quella della sfida |

## Il menu

Il **clic destro** sull'icona apre il menu. Il **clic sinistro** avvia o ferma la registrazione;
con un tentativo armato o in corso apre il menu, per non ritirarlo per sbaglio.

| Voce | Cosa fa |
| --- | --- |
| Installa l'aggiornamento X.Y.Z | solo quando esce una versione più recente: la installa subito, vedi [Aggiornamenti](Aggiornamenti) |
| Avvia / Ferma registrazione tempi | registra le prove che guidi, per il time attack e per le sfide in cui conta ogni prova |
| Collega al sito... / Collegato come ... | vedi [Collegamento al sito](Collegamento-al-sito) |
| Sfide... | vedi [Sfide](Sfide) |
| Pannello pilota... | apre il [pannello pilota](Pannello-pilota) per un secondo monitor |
| Overlay sul gioco | accende o spegne l'[overlay sul gioco](Pannello-pilota#loverlay-sul-gioco) |
| Posiziona l'overlay | solo con l'overlay acceso: lo rende trascinabile finché non lo fissi |
| Impostazioni... | questa pagina |
| acrk-tray X.Y.Z | la versione che hai |
| Esci | ferma l'eventuale registrazione e chiude l'app |

L'icona nell'area di notifica è il cronometro dell'app in grigio quando è ferma, un pallino ambra
in attesa del gioco, un pallino rosso durante la registrazione.

Le impostazioni sono salvate in `%LOCALAPPDATA%\acrk-tray\config.ini`; l'avvio all'accesso è il
valore `acrk-tray` in `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`.
