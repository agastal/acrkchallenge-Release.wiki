# Profilo pilota

Dalla 0.23.0 ogni pilota collegato ha una pagina sul sito con i numeri delle sue prove. È **privata di serie**:
la vedono tutti solo se attivi *Profilo pubblico sul sito* in [Impostazioni](Impostazioni-e-scorciatoie), e
*Il mio profilo* nel menu la apre per te anche quando è privata (vedi [Privacy e dati](Privacy-e-dati#profilo-pubblico-sul-sito)).

Tutto è calcolato dal sito con le prove che l'app gli ha già mandato: non serve fare niente. La pagina si aggiorna
alla tua prova successiva, e comunque entro un'ora (le prove degli altri spostano i piazzamenti).

## Cosa mostra, in ordine di importanza

1. **Real Rally**: vittorie, podi e Real Rally disputati.
2. **Weekly**: vittorie, podi e weekly disputate (i vecchi multi-stage a parte, se ne hai corsi).
3. **Record**: le combinazioni stage + auto del time attack in cui sei primo, e il tuo posto nella classifica a punti
   del time attack.
4. **Km guidati e grado**, poi prove, stage e auto diversi, gli stage e le auto che usi di più, la costanza.

Vittorie e podi contano solo a sfida **chiusa**: una sfida ancora aperta compare nell'elenco, ma il piazzamento non
è definitivo.

## Km guidati

I km sono la somma, prova per prova, della lunghezza dello stage:

- contano le prove **concluse e accettate** dal sito, su **qualsiasi stage**: quelli del gioco, quelli dei mod
  riconosciuti e gli [stage della community](Stage-della-community). Non solo i nostri;
- non contano le prove interrotte (restart, uscita al menu, ritiri), né quelle ancora in attesa (nomi da
  riconoscere, prove non salvate dal gioco da convalidare) finché l'organizzatore non le sistema;
- contano solo le prove registrate da acrk-tray dopo il collegamento al sito: quelle guidate prima, o con l'app
  spenta, il sito non le conosce;
- la lunghezza di uno stage è quella misurata dal gioco durante le prove (la traccia più lunga registrata lì); finché
  nessuno l'ha misurata vale la lunghezza del catalogo.

## Grado

Il grado dipende **solo dai km guidati**, e **sale soltanto**: se una prova viene tolta e i km scendono, il grado
raggiunto resta.

| Grado | Da |
| --- | --- |
| Novizio | 0 km |
| Amatore | 200 km |
| Esperto | 500 km |
| Professionista | 1000 km |
| Campione | 2000 km |
| Leggenda | 3500 km |

Quando una prova ti fa salire di grado l'app te lo dice. Con il profilo pubblico, nelle classifiche accanto al tuo
nome c'è il badge del grado.

## Costanza

Quanto la tua media si allontana dal tuo tempo migliore, in percentuale: **+0%** vuol dire che ogni prova è veloce
quanto la migliore. Si calcola sulle combinazioni stage + auto che hai guidato **almeno 3 volte**, pesando ognuna per
il numero di prove. Con meno prove compare «—».

## Record e piazzamenti

- **Record**: per ogni stage + auto che hai guidato, il tuo miglior tempo, la media, quante prove e il posto nella
  classifica del time attack (che non guarda il meteo).
- **Piazzamenti**: ogni weekly, multi-stage e Real Rally pubblicato in cui compari in classifica, con posto, tempo o
  ritiro.
