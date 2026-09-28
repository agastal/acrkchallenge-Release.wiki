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
- **Registra da solo quando il gioco è aperto**: spenta di serie. Accesa, la registrazione parte quando
  apri Assetto Corsa Rally e si ferma quando lo chiudi. Se la fermi a mano con il gioco aperto,
  riparte alla prossima apertura del gioco.
- **Scorciatoie**: due tasti globali che funzionano con il gioco in primo piano.

| Comando | Predefinita |
| --- | --- |
| Avvia sessione | Ctrl+Maiusc+F9 |
| Ferma sessione | Ctrl+Maiusc+F10 |

- Fai clic su un campo e premi la nuova combinazione; **Cancella** la toglie, **Predefiniti**
  ripristina entrambe. Un tasto premuto senza Ctrl o Alt diventa Ctrl+Alt+tasto.
- La stessa combinazione per Avvia e Ferma la trasforma in un interruttore.
- Una combinazione già usata da un altro programma viene rifiutata con un messaggio. Mentre
  acrk-tray è attivo, il gioco non riceve i tasti usati come scorciatoie.

Servono di rado: con la registrazione automatica non c'è niente da avviare, e armare un
tentativo di una sfida avvia la registrazione da solo (e la ferma quando il tentativo finisce, se
il gioco non la tiene attiva). Una sessione avviata a mano resta attiva finché non la fermi, e
ogni prova al suo interno arriva al time attack.

## Suoni

Mentre guidi l'app non si vede, e Windows trattiene le notifiche quando un gioco è a schermo
intero: per questo quello che conta ha anche un suono.

| Suono | Quando |
| --- | --- |
| due note in salita / in discesa | una sessione parte / si ferma (scorciatoia o clic sull'icona) |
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
| Scarica l'aggiornamento X.Y.Z... | solo quando esce una versione più recente: apre la sua pagina |
| Avvia / Ferma sessione | la registrazione |
| Collega al sito... / Collegato come ... | vedi [Collegamento al sito](Collegamento-al-sito) |
| Sfide... | vedi [Sfide](Sfide) |
| Impostazioni... | questa pagina |
| Apri la cartella delle sessioni | `%TEMP%\acr-sessions`, una cartella per sessione registrata |
| acrk-tray X.Y.Z | la versione che hai |
| Esci | ferma l'eventuale registrazione e chiude l'app |

L'icona nell'area di notifica è il cronometro dell'app in grigio quando è ferma, un pallino ambra
in attesa del gioco, un pallino rosso durante la registrazione.

Le impostazioni sono salvate in `%LOCALAPPDATA%\acrk-tray\config.ini`; l'avvio all'accesso è il
valore `acrk-tray` in `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`.
