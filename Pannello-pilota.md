# Pannello pilota

*[English](Driver-panel)*

Il **pannello pilota** è una finestra larga e bassa per un secondo monitor: avvii una prova e
tieni d'occhio l'essenziale senza uscire dal gioco. È **spento di serie**: lo apri dal menu (clic
destro sull'icona) → **Pannello pilota...**.

![Il pannello pilota](https://raw.githubusercontent.com/agastal/acrkchallenge-Release/main/media/driver-panel-it.png)

Da sinistra:

- **Il pulsante AVVIA/FERMA**. Cosa fa dipende da cosa hai scelto nella combo:
  - **Time attack**, o una sfida in cui conta ogni prova: **AVVIA** fa partire la registrazione,
    **FERMA** la ferma.
  - **Una sfida a tentativo unico o best-of-N**: **AVVIA** arma il tentativo (la registrazione
    parte da sola); **FERMA** rinuncia a un tentativo armato. Mentre un tentativo è in corso il
    pulsante è disabilitato, così non lo ritiri per sbaglio.
  Puoi premere AVVIA anche prima di aprire il gioco: il registratore lo aspetta.
- **La combo** per scegliere il time attack o una delle tue sfide aperte (lo stesso elenco della
  finestra [Sfide](Sfide)).
- **I dati**, con il gioco in esecuzione: la condizione richiesta dalla sfida, il cronometro della
  prova, il **distacco dal tuo record** (sotto), velocità e marcia, e due barre che crescono con
  l'**acceleratore** (verde) e il **freno** (rosso). Prima che il gioco sia aperto mostra *in attesa
  del gioco*.

## Il distacco dal tuo record

Accanto al cronometro il pannello mostra quanto sei avanti (**−1.234**, in verde) o indietro
(**+0.560**, in rosso) rispetto al tuo miglior tempo sulla stessa prova speciale, con la stessa auto
e la stessa condizione; in alto a destra dice con quale tempo ti confronta (*vs il mio record
2:33.663 · asciutto*). All'arrivo resta fermo sul distacco finale fino alla partenza successiva.

Il gioco non dà intertempi durante la prova, quindi il pannello registra lui il tuo tempo metro per
metro e confronta allo stesso punto della strada. Il riferimento si crea così:

- serve una prova **finita con il pannello aperto e la registrazione dei tempi accesa**: il tuo
  record di prima di questa versione non ha una traccia, e la prima prova finita diventa il
  riferimento;
- da lì, ogni prova più veloce sulla stessa prova speciale, auto e condizione lo sostituisce;
- il meteo di una prova si conosce solo quando è il tuo record su quella prova speciale e auto
  (lo dice il salvataggio del gioco); le altre restano un riferimento *meteo sconosciuto*. In time
  attack il pannello confronta con il più veloce dei tuoi riferimenti; in una sfida solo con quello
  della condizione richiesta.

Questi riferimenti restano sul tuo PC (`%LOCALAPPDATA%\acrk-tray\traces`). A parte, dalla 0.16.0 la
registrazione invia la traccia di ogni prova conclusa con il suo tempo, pannello aperto o no: vedi
[Privacy e dati](Privacy-e-dati).

Il gioco non espone il meteo in tempo reale, quindi il pannello mostra la **condizione richiesta
dalla sfida**, non il meteo intorno a te.

## Posizione, dimensione e sempre in primo piano

Trascina la finestra sul monitor che vuoi e regolane la larghezza (l'altezza è fissa). Il pannello
**ricorda posizione e dimensione**, e se era aperto, così torna dove l'hai lasciato al prossimo
avvio dell'app — un pannello messo su un secondo monitor resta lì.

Di serie resta **sopra le altre finestre**; lo disattivi in
[Impostazioni](Impostazioni-e-scorciatoie) (*Tieni il pannello pilota sopra le altre finestre*).

## L'overlay sul gioco

Menu → **Overlay sul gioco** mette un piccolo riquadro trasparente sopra il gioco stesso, con quello
che l'HUD del gioco non mostra (cronometro, velocità e marcia restano al gioco):

- un **pallino** per la registrazione: giallo quando i tempi non vengono registrati, verde quando
  vengono registrati e sei pronto, rosso mentre una prova è in corso;
- il **tentativo** della sfida (*tentativo 1/2 · armato*) o la **condizione** che chiede;
- il **distacco dal tuo record**, grande, verde o rosso come nel pannello, con la sua tendenza negli
  ultimi secondi; il tuo **record** e il tempo d'**arrivo** se il distacco resta quello;
- una riga in basso quando la prova caricata **non è quella della sfida**, oppure con che fine ha
  fatto la tua ultima prova: invio in corso, in attesa di invio (offline), inviata con la posizione
  in classifica, non inviata e perché, tentativo valido o ritirato.

Compare solo con una prova caricata e il gioco sullo schermo, e i clic lo attraversano fino al
gioco. Non compare negli screenshot, nell'immagine che l'app prende della schermata della sessione,
né nelle registrazioni o nelle dirette dello schermo. Meglio con il gioco in finestra senza bordi.

**Posizionarlo**: menu → **Posiziona l'overlay**, oppure la scorciatoia (Ctrl+Maiusc+F8 di serie,
[Impostazioni](Impostazioni-e-scorciatoie)). Trascinalo dove vuoi, poi doppio clic o di nuovo la
scorciatoia per fissarlo. Mentre lo posizioni, il pallino è un pulsante che avvia e ferma la
registrazione tempi. L'overlay ricorda dove l'hai messo e se era acceso.

L'overlay usa gli stessi dati del pannello, quindi il pannello non deve essere aperto.

Il pannello è un extra: l'icona, il menu e la finestra [Sfide](Sfide) continuano a funzionare come
prima, e legge la stessa memoria condivisa che l'app già usa durante la registrazione — non invia
niente di suo (vedi [Privacy e dati](Privacy-e-dati)).
