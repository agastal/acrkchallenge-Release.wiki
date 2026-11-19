# Stage della community

*[English](Community-stages)*

Oltre agli stage del gioco, ACRK Challenge ha stage suoi: i primi sono gli 8 della **Sardegna**
(Monte Lerno, Argentiera, Aggius, Capo Caccia, ognuno nei due sensi). acrk-tray li scarica e li
installa nel gioco, e li toglie quando vuoi.

## Installarli

1. Chiudi il gioco.
2. Menu dell'app → **Stage della community...**: la finestra elenca gli stage, quanto c'è da
   scaricare (circa 1,6 GB) e quanto spazio occupano nel gioco (circa 3,7 GB).
3. **Installa**. L'app scarica i file, ne controlla l'integrità e li copia nella cartella `~mods`
   del gioco. Se chiudi l'app a metà, il download riprende da dove era rimasto.
4. Apri il gioco: gli stage sono nel menu, sotto la località **Sardegna**.

Gli stage sono fatti per una versione precisa del gioco. Quando Steam aggiorna Assetto Corsa
Rally, l'app li spegne da sola (uno stage vecchio può mandare in errore il gioco) e te lo dice;
quando esce la loro versione nuova, **Aggiorna** scarica solo quello che è cambiato.

Un Real Rally sugli stage della community si prepara solo con gli stage installati:
**Prepara il rally** te lo dice prima di scrivere il calendario.

## Toglierli

Menu → **Stage della community...** → **Disinstalla**, a gioco chiuso. L'app toglie solo i file
che ha messo lei (gli altri mod restano) e il gioco torna com'era. Anche disinstallando acrk-tray
ti chiede se togliere gli stage.

## Se hai già Sando Rally (o altri stage aggiunti)

Il gioco accetta **un solo elenco di stage aggiunti**: chi aggiunge stage sostituisce l'intero
elenco del gioco. Sando Rally (Chile BioBio) ha il suo, gli stage della community hanno il loro,
e insieme non possono stare. Finché c'è l'altro elenco, la finestra **Stage della community...**
mostra un riquadro rosso con i nomi dei file e la cartella, e **Installa** resta spento.

Per passare agli stage della community:

1. Chiudi il gioco.
2. Togli l'elenco di Sando con il **suo** programma, *Sando Rally Original Stage Manager*:
   **Clean up everything** (o la disinstallazione del suo stage). Toglie i suoi file e lascia gli
   altri mod come sono. Tieni lo zip di Sando che avevi scaricato: ti serve per rimetterlo.

   Senza il manager di Sando, a mano: fai clic sul riquadro rosso, si apre la cartella `~mods`
   del gioco con il file già selezionato. Sposta **fuori da `~mods`** (in una cartella tua, non
   nel cestino) tutti i file con quel nome: sono tre, `.pak`, `.utoc` e `.ucas`. La cartella è di
   solito

   `C:\Program Files (x86)\Steam\steamapps\common\Assetto Corsa Rally\acr\Content\Paks\~mods`

3. Riapri **Stage della community...**: il riquadro rosso è sparito, fai clic su **Installa**.

Per tornare a Sando: **Disinstalla** nella finestra degli stage della community, poi reinstalla
Sando con il suo manager.

Lo stesso vale per gli stage di **ACR Extra Stages** installati da te.

Anche gli **stage convertiti da WRC Generations** (*Sando Rally Stage Export Tool*) hanno un
elenco loro, ma **non stanno in `~mods`**: il programma li mette nella cartella `Paks` del gioco,
un livello sopra, come `pakchunk99-WrcgStages_P.pak`, `.ucas` e `.utoc`. A gioco chiuso sposta
quei tre file fuori da

`C:\Program Files (x86)\Steam\steamapps\common\Assetto Corsa Rally\acr\Content\Paks`

in una tua cartella, e rimettili quando vuoi di nuovo quegli stage (gli stage della community
saranno allora nascosti). Dalla prossima versione l'app li vede anche lei: il riquadro rosso li
nomina, e un rally sugli stage della community non viene preparato finché li nascondono.

Finché hai installati gli stage della community, Chile BioBio non è nel menu del gioco, quindi
non puoi guidarlo nel time attack del sito.
