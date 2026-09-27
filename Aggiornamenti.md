# Aggiornamenti

*[English](Updates)*

acrk-tray controlla da solo se ci sono nuove versioni e **non installa mai niente da solo**.

- Una ventina di secondi dopo l'avvio, e poi una volta al giorno, l'app chiede a GitHub l'ultima
  release di questo repository.
- Quando è più recente della tua, una notifica dice *Aggiornamento disponibile*, e in cima al
  menu compare **Scarica l'aggiornamento X.Y.Z...**. Un clic su una delle due apre la pagina
  della release.
- Scarica `acrk-tray-X.Y.Z-setup.exe` ed eseguilo. Il setup chiude l'app in esecuzione (una
  registrazione in corso viene fermata correttamente), la sostituisce e avvia quella nuova.
  Impostazioni, collegamento al sito e sessioni restano come sono.

Il controllo si può spegnere nelle *Impostazioni* (**Controlla una volta al giorno se ci sono
nuove versioni**); l'app allora non chiede niente a GitHub, e le nuove versioni le trovi nella
pagina [Releases](https://github.com/agastal/acrkchallenge-Release/releases).

Evita di aggiornare nel mezzo di un tentativo di una sfida: chiudere l'app mentre lo guidi
vale come uscita dalla prova.

La versione che hai è indicata nel menu (*acrk-tray X.Y.Z*) e nelle proprietà del file. Le
novità di ogni versione: [CHANGELOG](https://github.com/agastal/acrkchallenge-Release/blob/main/CHANGELOG.it.md).
