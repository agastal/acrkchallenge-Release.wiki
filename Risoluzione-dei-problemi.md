# Risoluzione dei problemi

*[English](Troubleshooting)*

**Non trovo l'icona.** Windows nasconde le nuove icone sotto la freccia `^` accanto
all'orologio: trascina il cronometro grigio sulla barra delle applicazioni. Avviare l'app una seconda
volta dice *Già in esecuzione*.

**Edge o Chrome bloccano il download.** Il setup non ha una firma digitale e lo scaricano in
pochi: tienilo dalla lista dei download (Ctrl+J). I passaggi per i due browser sono in
[Installazione](Installazione#se-il-browser-blocca-il-download), insieme a un comando PowerShell
che scarica il setup senza passare dal browser.

**SmartScreen blocca il setup.** Il setup non ha una firma digitale: **Ulteriori
informazioni**, poi **Esegui comunque**. Nel dubbio confronta il file con `SHA256SUMS.txt`
([Installazione](Installazione#verificare-il-download)).

**Non vedo le notifiche mentre guido.** Windows le trattiene mentre un gioco è a schermo intero
(*Non disturbare* automatico). Le trovi dopo nel centro notifiche; intanto l'app emette un
suono per ogni esito (vedi [Impostazioni e scorciatoie](Impostazioni-e-scorciatoie#suoni)).

**Il menu dice di nuovo "Collega al sito...".** Il sito non accetta più questo PC, oppure il
collegamento non è mai stato approvato. Collega di nuovo e chiedi all'organizzatore di approvare
il codice.

**Un tempo non è arrivato.**
- Il gioco scrive il risultato 15-20 secondi dopo l'arrivo: aspetta prima di chiudere il gioco o
  fermare la registrazione.
- L'app era collegata e in registrazione (pallino rosso)? Armare una sfida
  avvia la registrazione; per il time attack serve la registrazione tempi avviata a mano (clic sull'icona o
  scorciatoia), oppure la registrazione automatica nelle Impostazioni.
- Senza rete i risultati aspettano in `%LOCALAPPDATA%\acrk-tray\outbox` e partono dopo.
- *in attesa che la prova sia aggiunta*: l'organizzatore deve aggiungere al sito quella prova o
  quell'auto.

**"Prova non salvata dal gioco".** Ogni tanto il gioco conclude una prova ma non ne conserva il
risultato nel salvataggio: l'app non ha niente da inviare, e te lo dice un minuto dopo l'arrivo.
Ripeti la prova; se succede spesso, invia i dati per l'assistenza (sotto).

**Stage della community: riquadro rosso, «c'è già un altro elenco di stage».** Hai installato
Sando Rally o altri stage aggiunti, e il gioco ne accetta un elenco solo: come passare dall'uno
all'altro è in [Stage della community](Stage-della-community#se-hai-già-sando-rally-o-altri-stage-aggiunti).

**Non vedo l'overlay.** Compare solo con una prova caricata e la finestra del gioco sullo schermo,
e non a schermo intero esclusivo: usa la finestra senza bordi. Di proposito non compare negli
screenshot né nelle registrazioni.

**Il tentativo è stato ritirato per prova, auto o condizioni sbagliate.** Il sito confronta la
prova con la sfida dopo l'arrivo. Controlla prova, auto e meteo nella schermata della sessione
del gioco prima di partire. Se ha sbagliato l'app, chiedi all'organizzatore: può restituire il
tentativo.

**Una scorciatoia non funziona.** Un altro programma usa quella combinazione (i pannelli dei
driver grafici prendono spesso Ctrl+Alt+tasti F): scegline un'altra nelle *Impostazioni*.

**Lo screenshot è nero.** Il gioco è a schermo intero esclusivo: passa alla modalità finestra
senza bordi.

**Un tempo o una sfida non arrivano, e non capisci perché.** Menu → **Invia dati per
l'assistenza...**, scrivi nella casella cos'è successo (prova, auto, ora) → *Invia*. Dopo un minuto una notifica ti dà un codice: comunicalo
all'organizzatore. Se l'invio non riesce, lo zip è sul Desktop: mandalo tu. Cosa contiene è in
[Privacy e dati](Privacy-e-dati#dati-per-lassistenza).

**Segnalare un problema.** Apri una [issue](https://github.com/agastal/acrkchallenge-Release/issues)
con la versione dell'app (dal menu) e, se puoi, l'`events.log` della sessione (in
`%TEMP%\acr-sessions`, la cartella con data e ora della sessione), oppure invia i dati per
l'assistenza dal menu.
