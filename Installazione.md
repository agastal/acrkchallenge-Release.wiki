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
