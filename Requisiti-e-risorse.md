# Requisiti e risorse

*[English](Requirements-and-resources)*

acrk-tray è fatta per non dare fastidio mentre guidi: un solo piccolo programma, nessun
servizio, nessun driver, niente che resti attivo quando l'app è chiusa.

## Requisiti minimi

- **Windows 10 o 11 a 64 bit.** Nient'altro da installare: niente .NET, niente runtime di
  Visual C++, niente diritti di amministratore.
- **Assetto Corsa Rally** sullo stesso PC. È consigliata la modalità finestra senza bordi
  ("schermo intero in finestra"): a schermo intero esclusivo lo screenshot della schermata della
  sessione può risultare nero.
- **Circa 10 MB di disco** per il programma, più lo spazio per le sessioni registrate (sotto).
- **Una connessione a internet** solo per inviare le prove e controllare gli aggiornamenti.
  Senza rete le prove restano in attesa nell'app e partono quando la connessione torna.

Qualsiasi PC che fa girare il gioco fa girare acrk-tray: accanto al gioco, quello che chiede è
trascurabile.

## Cosa usa

Misurato sulla versione 0.6.1 (Windows 11, Intel Core i7-14700KF).

| | A riposo | In registrazione |
| --- | --- | --- |
| CPU | 0% | circa 0,05% di un core, misurato senza il gioco (con il gioco: non ancora misurato) |
| Memoria (RAM) | circa 20 MB, di cui 3 MB suoi | uguale |
| Thread | 5 | 6 |

"A riposo" è l'app ferma nell'area di notifica; "in registrazione" è una sessione in corso:
avviata a mano, da un tentativo di una sfida o, con la registrazione automatica, dall'apertura del gioco. Mentre registra, l'app legge la memoria condivisa del gioco
quattro volte al secondo e il suo salvataggio quando il gioco lo riscrive: non rallenta il gioco
e non scrive mai nei suoi file.

## Spazio su disco

| Cosa | Dimensione | Dove |
| --- | --- | --- |
| il programma | circa 6 MB (il setup è 3,4 MB) | `%LOCALAPPDATA%\Programs\acrk-tray` |
| impostazioni e collegamento al sito | pochi KB | `%LOCALAPPDATA%\acrk-tray` |
| sessioni registrate | circa 85 MB per ora di guida | `%TEMP%\acr-sessions` |

Le sessioni registrate sono la telemetria dettagliata di ogni sessione, tenuta sul tuo PC per
controllare una prova che risultasse sbagliata. **Dalla versione 0.6.2 l'app le pulisce da
sola**: all'inizio di ogni sessione cancella quelle più vecchie di 30 giorni, poi le più vecchie
finché il resto sta in 500 MB. Prima della 0.6.2 restano finché non le cancelli tu: scrivi
`%TEMP%\acr-sessions` nella barra degli indirizzi di Esplora file, e svuota la cartella quando
vuoi (mentre l'app non registra).

## Rete

| Cosa | Quanto | Quando |
| --- | --- | --- |
| una prova | circa 1 KB | dopo ogni prova conclusa |
| lo screenshot della schermata della sessione | circa 150 KB | una volta per ogni caricamento di una prova |
| controllo aggiornamenti | una piccola richiesta a GitHub | una volta al giorno, si può spegnere |

## Installare e disinstallare

**Installare** richiede pochi secondi: esegui il setup, leggi la pagina sui tuoi dati, scegli
se avviare l'app con Windows. Niente diritti di amministratore, niente riavvio. L'app va in
`%LOCALAPPDATA%\Programs\acrk-tray`, solo per il tuo utente Windows. I dettagli sono in
[Installazione](Installazione).

**Aggiornare** è eseguire il setup più recente sopra il vecchio: chiude l'app, la sostituisce e
mantiene impostazioni e collegamento. Vedi [Aggiornamenti](Aggiornamenti).

**Disinstallare**: *Impostazioni > App > App installate > acrk-tray > Disinstalla*, o dal menu
Start. Il programma di disinstallazione chiude l'app e toglie il programma, la sua voce nel menu
Start e l'avvio con Windows, poi chiede se cancellare anche impostazioni, collegamento al sito e
sessioni registrate (di serie restano, così una reinstallazione ritrova tutto). Rispondi sì e
sul PC non resta niente di acrk-tray.
