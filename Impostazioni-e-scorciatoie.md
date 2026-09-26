# Impostazioni e scorciatoie

*[English](Settings-and-shortcuts)*

**Impostazioni...** nel menu del pallino contiene:

- **Nome pilota**: obbligatorio, al massimo 60 caratteri; il nome nelle classifiche.
- **Lingua**: *Automatica* segue la lingua di Windows quando è italiano, inglese, francese,
  tedesco o spagnolo, altrimenti inglese. La finestra cambia appena la scegli (Annulla torna
  indietro).
- **Schermata iniziale** all'avvio: attiva di serie.
- **Scorciatoie**: tre tasti globali che funzionano con il gioco in primo piano.

| Comando | Predefinita |
| --- | --- |
| Avvia sessione | Ctrl+Maiusc+F9 |
| Ferma sessione | Ctrl+Maiusc+F10 |
| Aggiungi marcatore | Ctrl+Maiusc+F11 |

- Fai clic su un campo e premi la nuova combinazione; **Cancella** la toglie, **Predefiniti**
  ripristina tutte e tre. Un tasto premuto senza Ctrl o Alt diventa Ctrl+Alt+tasto.
- La stessa combinazione per Avvia e Ferma la trasforma in un interruttore.
- Una combinazione già usata da un altro programma viene rifiutata con un messaggio. Mentre
  acrk-tray è attivo, il gioco non riceve i tasti usati come scorciatoie.
- Ogni scorciatoia emette un suono, visto che l'app non si vede: ascendente per l'avvio,
  discendente per l'arresto, un bip breve per il marcatore, un tono basso quando il comando non
  si può eseguire.

Servono di rado: armare un tentativo di una sfida avvia la registrazione da solo, e la ferma
quando il tentativo finisce. Una sessione avviata a mano resta attiva finché non la fermi, e
ogni prova al suo interno arriva al time attack.

## Il menu

| Voce | Cosa fa |
| --- | --- |
| Scarica l'aggiornamento X.Y.Z... | solo quando esce una versione più recente: apre la sua pagina |
| Avvia / Ferma sessione, Aggiungi marcatore | la registrazione (il marcatore segna il campione successivo, per la diagnosi) |
| Collega al sito... / Collegato come ... | vedi [Collegamento al sito](Collegamento-al-sito) |
| Sfide... | vedi [Sfide](Sfide) |
| Impostazioni... | questa pagina |
| Apri la cartella delle sessioni | `%TEMP%\acr-sessions`, una cartella per sessione registrata |
| acrk-tray X.Y.Z | la versione che hai |
| Esci | ferma l'eventuale registrazione e chiude l'app |

Le impostazioni sono salvate in `%LOCALAPPDATA%\acrk-tray\config.ini`.
