# Collegamento al sito

*[English](Connecting-to-the-site)*

acrk-tray non invia niente finché non lo colleghi ad ACRK Challenge. Il collegamento non richiede
account né password: un nome pilota nuovo è approvato subito, e l'organizzatore approva un
secondo PC di un nome già presente sul sito.

1. Controlla di aver impostato il **nome pilota** (*Impostazioni...*): è il nome che vede
   l'organizzatore e quello nelle classifiche.
2. Fai clic destro sull'icona dell'app e scegli **Collega al sito...**.
3. Una notifica mostra un **codice** (per esempio `ZC8-4HH`) e il menu diventa *In attesa di
   approvazione (codice)*. Comunica il codice all'organizzatore, se te lo chiede.
4. Una volta approvato, una notifica dice **Collegato**, il menu diventa *Collegato come
   &lt;nome&gt;* e nel browser si apre una pagina di benvenuto (con il gioco aperto, la apre un
   clic sulla notifica).

Il sito consegna allora all'app una chiave, una sola volta; l'app la conserva protetta con
Windows DPAPI in `%LOCALAPPDATA%\acrk-tray`, e il sito ne tiene solo un'impronta.

- **Un secondo PC**: collegalo con lo stesso nome pilota; quando l'organizzatore lo approva, entrambi i PC
  inviano i tempi dello stesso pilota.
- **Collegamento perso**: se il sito non accetta più questo PC (l'organizzatore l'ha rimosso),
  una notifica lo dice. Scegli di nuovo **Collega al sito...**.
- Una richiesta che nessuno approva scade dopo un giorno.

## Dopo ogni prova

Quando una prova finisce, il gioco riscrive il salvataggio 15-20 secondi dopo; acrk-tray legge
il risultato da lì e lo invia. Una notifica dice com'è andata:

| Notifica | Significato |
| --- | --- |
| *Risultato inviato: posizione N* | il tempo è in classifica |
| *ricevuto, in attesa che la prova sia aggiunta* | il sito non conosce ancora quella prova o quell'auto: l'organizzatore la aggiunge e da lì il tempo conta |
| *ricevuto ... il gioco non ne ha salvato il meteo* | non è il tuo miglior tempo con quell'auto su quella prova, quindi il gioco non ha tenuto il meteo: l'organizzatore lo conferma dallo screenshot |
| *Risultato rifiutato dal sito* | il motivo è nella notifica; il risultato viene messo da parte, non ritentato |

Senza rete i risultati aspettano in coda e partono appena il sito è raggiungibile.

Windows trattiene le notifiche mentre un gioco è a schermo intero: le trovi dopo nel centro
notifiche.
