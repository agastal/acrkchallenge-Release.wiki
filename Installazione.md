# Installazione

*[English](Installation)*

## Requisiti

- Windows 10 o 11 a 64 bit.
- Assetto Corsa Rally sullo stesso PC. È consigliata la modalità finestra senza bordi
  ("schermo intero in finestra"): a schermo intero esclusivo lo screenshot della schermata della
  sessione può risultare nero.

Memoria, CPU, spazio su disco e rete: [Requisiti e risorse](Requisiti-e-risorse).

## Installare

1. Scarica `acrk-tray-<versione>-setup.exe` dalla pagina
   [Releases](https://github.com/agastal/acrkchallenge-Release/releases). È l'unica fonte ufficiale.
   Se Edge o Chrome bloccano il download, vedi [sotto](#se-il-browser-blocca-il-download).
2. Eseguilo. Il setup non ha una firma digitale, quindi SmartScreen può dire *Windows ha protetto
   il PC*: scegli **Ulteriori informazioni**, poi **Esegui comunque**.
3. La prima pagina spiega cosa fa l'app con i tuoi dati (vedi [Privacy e dati](Privacy-e-dati)).
   Leggila e prosegui.
4. Scegli se **avviare acrk-tray con Windows** (attivo di serie; lo cambi poi nelle Impostazioni)
   e se vuoi un'icona sul desktop.
5. Alla fine lascia spuntato **Avvia acrk-tray**.

L'app viene installata in `%LOCALAPPDATA%\Programs\acrk-tray`, solo per il tuo utente Windows;
non servono i diritti di amministratore. Compare nel menu Start e in *Impostazioni > App > App
installate*.

## Se il browser blocca il download

Edge e Chrome bloccano gli eseguibili senza firma digitale che poche persone hanno scaricato, e
il setup di acrk-tray è uno di questi. Non vuol dire che contenga un virus: è un avviso sulla
*provenienza*, non sul contenuto. Se vuoi esserne sicuro, confronta il file con `SHA256SUMS.txt`
([sotto](#verificare-il-download)).

**Microsoft Edge**

1. Apri i download: l'icona in alto a destra, oppure **Ctrl+J**.
2. Passa con il mouse sul file bloccato e fai clic su **…** (*Altre azioni*), poi **Mantieni**.
3. Nella finestra che si apre fai clic su **Mostra altro**, poi **Mantieni comunque**.

**Google Chrome**

1. Apri i download: l'icona in alto a destra, oppure **Ctrl+J**.
2. Sul file bloccato scegli l'opzione per tenerlo: a seconda della versione di Chrome si chiama
   **Mantieni**, **Scarica comunque** o **Scarica file non verificato**. Se chiede conferma,
   conferma.

Poi eseguilo come al punto 2 sopra (e, se compare, supera SmartScreen allo stesso modo).

**In alternativa, senza browser**

Apri **PowerShell** (tasto Windows, scrivi `PowerShell`, Invio), incolla questo comando e premi
Invio. Scarica l'ultima versione del setup dalla pagina
[Releases](https://github.com/agastal/acrkchallenge-Release/releases) nella cartella Download e la
avvia:

```powershell
$ProgressPreference='SilentlyContinue'; [Net.ServicePointManager]::SecurityProtocol='Tls12'; $r=Invoke-RestMethod https://api.github.com/repos/agastal/acrkchallenge-Release/releases/latest; $a=$r.assets | ?{$_.name -like '*-setup.exe'}; $f="$env:USERPROFILE\Downloads\$($a.name)"; Invoke-WebRequest $a.browser_download_url -OutFile $f; Start-Process $f
```

Scaricato così, il setup non passa dal controllo del browser e di solito nemmeno SmartScreen
avvisa. Per controllarlo prima di eseguirlo, togli `; Start-Process $f` dalla fine e confronta
l'impronta ([sotto](#verificare-il-download)).

Se invece l'avviso parla di un **virus** o di una **minaccia** (Windows Defender, per esempio
*Trojan:Win32/...*), non forzarlo: scrivi all'organizzatore o apri una
[issue](https://github.com/agastal/acrkchallenge-Release/issues), così il falso positivo viene
segnalato a Microsoft.

## Primo avvio

- Per qualche secondo compare una schermata iniziale (si può disattivare nelle Impostazioni).
- Nell'area di notifica, accanto all'orologio, compare il cronometro dell'app. Windows può
  nasconderlo sotto
  la freccia `^`: trascinalo sulla barra delle applicazioni per tenerlo in vista.
- La prima volta si aprono da sole le **Impostazioni**: inserisci il tuo **nome pilota**, quello
  che compare nelle classifiche. Senza non si registra niente.

Poi [collega l'app al sito](Collegamento-al-sito).

L'icona indica lo stato: il cronometro **grigio** fermo, un pallino **ambra** in attesa del gioco, un pallino **rosso**
in registrazione.

## Disinstallare

Da *Impostazioni > App > App installate > acrk-tray > Disinstalla*, o dal menu Start. Il
programma di disinstallazione chiude l'app e chiede se cancellare anche impostazioni,
collegamento al sito e sessioni registrate (di serie restano, così una reinstallazione ritrova
tutto).

## Verificare il download

`SHA256SUMS.txt`, allegato a ogni release, contiene l'impronta del setup. In PowerShell:

```powershell
Get-FileHash .\acrk-tray-0.5.0-setup.exe -Algorithm SHA256
```

Il valore deve coincidere con quello del file.
