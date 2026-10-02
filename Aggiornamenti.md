# Aggiornamenti

*[English](Updates)*

Dalla versione 0.11.0 acrk-tray **installa da sé i suoi aggiornamenti**: con un clic, o da sola se
glielo permetti. Prima della 0.11.0 il nuovo setup lo installi a mano, una volta.

## Come trova una nuova versione

Una ventina di secondi dopo l'avvio, e poi una volta al giorno, l'app chiede a GitHub l'ultima
release di questo repository. Quando è più recente della tua, una notifica dice *Aggiornamento
disponibile*, e in cima al menu compare **Installa l'aggiornamento X.Y.Z**.

## Con un clic

Fai clic su **Installa l'aggiornamento X.Y.Z**. L'app scarica il nuovo setup dalla release, ne
controlla la firma e lo installa: l'app si chiude, la nuova versione prende il suo posto e si
riavvia da sola dopo qualche secondo, con un avviso che dice quale versione hai ora (un clic apre
le novità). Impostazioni, collegamento al sito e sessioni restano come sono.

L'app non si aggiorna mentre c'è qualcosa in corso, perché l'installazione la chiude per un
momento. Se il gioco è aperto, se stai registrando i tempi, se un tentativo di una sfida è armato o
in corso, o se un tempo aspetta ancora di essere inviato, dice *Non adesso* e aspetta: finisci, poi
fai di nuovo clic.

## Da sola

Nelle *Impostazioni*, sotto **Controlla una volta al giorno se ci sono nuove versioni**, spunta
**Installale da sola, a gioco chiuso** (spenta di serie). Allora non c'è niente da cliccare: quando
esce una nuova versione, l'app la installa appena non c'è niente in corso (riguarda ogni pochi
minuti), e l'avviso dopo il riavvio ti dice che è successo.

## La firma

Ogni setup è firmato dall'organizzatore con una chiave che non lascia mai i suoi PC; l'app ha
l'altra metà della chiave e installa solo un setup la cui firma torna. Un file rovinato durante il
download, o modificato da chiunque altro, viene rifiutato: l'app lo dice e non installa niente. Il
setup e la sua firma (`acrk-tray-X.Y.Z-setup.exe.sig`) sono entrambi nella pagina della release.

## A mano

Puoi sempre scaricare `acrk-tray-X.Y.Z-setup.exe` dalla pagina
[Releases](https://github.com/agastal/acrkchallenge-Release/releases) ed eseguirlo, come prima: il
setup chiude l'app in esecuzione (una registrazione in corso viene fermata correttamente), la
sostituisce e avvia quella nuova.

Il controllo si può spegnere nelle *Impostazioni* (**Controlla una volta al giorno se ci sono nuove
versioni**); l'app allora non chiede niente a GitHub, non installa niente, e le nuove versioni le
trovi nella pagina Releases.

La versione che hai è indicata nel menu (*acrk-tray X.Y.Z*) e nelle proprietà del file. Le
novità di ogni versione: [CHANGELOG](https://github.com/agastal/acrkchallenge-Release/blob/main/CHANGELOG.it.md).
