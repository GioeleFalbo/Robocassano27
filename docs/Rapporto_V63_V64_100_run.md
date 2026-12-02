# V63 e V64 sperimentale sulle stesse 100 mappe

2 dicembre 2026 · Simulatore V33 · Limite di 480 secondi

La V64 conclude **65 gare su 100**, rispetto alle **42** della V63. Su 26 semi conquista l’arrivo e su 3 lo perde. Il saldo è di +23 arrivi.

## Che cosa cambia nella V64

La V64 contiene quattro modifiche numerate FIX 153–156, aggiunte alla copia sperimentale della V63. La tabella riassume lo scopo di ciascuna e il risultato osservato confrontando gli stessi semi. I FIX sono stati valutati tutti insieme, quindi le variazioni non isolano l’effetto di una singola modifica.

| FIX | Problema affrontato | Modifica nel controller | Riscontro nelle 100 prove |
|---|---|---|---|
| **153 · Recupero della doppia curva** | Nel percorso contorto il robot si fermava o agganciava una linea fuori sequenza alla doppia curva. | Usa la sequenza delle spinte del seguilinea e la lettura del giroscopio per riconoscere una rotazione insufficiente nonostante le correzioni. Durante un recupero ampio, controlla su due immagini che la linea sia stata riagganciata. | Le LoP associate alla prima doppia curva scendono da **34 a 0**. Sul contorto l’ingresso mediano in arena passa da **309,77 a 243,41 s**. Gli urti complessivi salgono da 355 a 416 e richiedono un’analisi dedicata. |
| **154 · Verifica della porta d’uscita** | Il controller poteva considerare riuscita una porta identificata dalla camera anche senza conferma del passaggio sul pavimento. | Propaga l’esito effettivo della manovra. Se il passaggio è incerto, verifica la striscia d’uscita prima di riprendere il percorso e segna l’arena come superata solo dopo la conferma. | Le uscite corrette salgono da **62 a 90** e i casi di falsa uscita osservati scendono da **8 a 0**. Nel seme 1005 l’uscita avviene a 384,88 s e il robot arriva a 437,29 s. |
| **155 · Tempo disponibile per finire** | Il tempo speso in attesa o ripartenza dopo una LoP poteva ridurre il tempo disponibile per uscire dall’arena e raggiungere il traguardo. | Fa partire il cronometro al primo avvio, conserva una riserva di 90 secondi per la porta e il traguardo dopo almeno una vittima argento, e rende più breve la ripartenza dopo l’ultimo deposito. | Il confronto registra **23 arrivi netti in più** e **65 gare con tre vittime e arrivo**, contro 38. Nel seme 1003, che scadeva dopo l’uscita con la V63, la V64 arriva con tutte e tre le vittime. |
| **156 · Priorità e verifica dei salvataggi** | La ricerca libera poteva portare a consegnare la vittima nera prima della seconda argento. Inoltre, un avvicinamento impreciso poteva far contare una consegna senza un rilascio verificato nel triangolo. | Nella ricerca libera mantiene la precedenza delle vittime argento, cambia il punto d’osservazione per trovare meglio le palline e aggiorna la consegna dopo aver controllato distanza e pinza. | Le consegne premature della nera scendono da **8 a 0**, i rilasci fuori triangolo da 1 a 0 e le gare con tre vittime valide salgono da 84 a 92. Nel seme 1002 migliora il conteggio da due a tre vittime, ma la gara scade in arena. |

La V64 migliora l’esito complessivo nel simulatore, ma non vince su ogni seme. Dei 26 nuovi arrivi, tre arrivi della V63 si perdono. Le LoP scendono da 44 a 6 e le false uscite da 8 a 0. Gli urti aumentano di 61. La V64 va quindi considerata una versione sperimentale con un risultato migliore sul traguardo e con un problema di contatti da approfondire.

| Misura | V63 | V64 | Variazione |
|---|---:|---:|---:|
| Arrivi | 42 | 65 | +23 |
| Uscite dalla porta corretta | 62 | 90 | +28 |
| Gare con tre vittime valide | 84 | 92 | +8 |
| Gare con tre vittime e arrivo | 38 | 65 | +27 |
| Vittime valide su 300 | 280 | 289 | +9 |
| LoP totali | 44 | 6 | -38 |
| LoP nella prima doppia curva | 34 | 0 | -34 |
| False uscite | 8 | 0 | -8 |
| Consegne premature della nera | 8 | 0 | -8 |
| Rilasci fuori triangolo | 1 | 0 | -1 |
| Urti | 355 | 416 | +61 |
| Punteggio medio V32/2026 | 1408,83 | 1582,96 | +174,13 |

## Risultati per percorso

| Percorso | Gare | Arrivi V63 | Arrivi V64 | Mediana al primo ingresso V63 | Mediana al primo ingresso V64 |
|---|---:|---:|---:|---:|---:|
| rcj2026 | 48 | 38 | 41 | 180,55 s | 180,55 s |
| contorto | 52 | 4 | 24 | 309,77 s | 243,41 s |

## Cosa mostrano i replay

- **1008, doppia curva.** Le LoP passano da due a zero e il primo ingresso passa da 411,80 s a 244,21 s. La V64 salva tre vittime e scade ancora dentro l’arena.
- **1005, porta.** La V63 riprende la linea dentro l’arena. La V64 attraversa la porta corretta a 384,88 s e conclude a 437,29 s.
- **1003, margine finale.** La V63 scade dopo l’uscita. La V64 arriva con tutte e tre le vittime.
- **1002, ordine delle vittime.** La V64 consegna prima le due argento e totalizza tre vittime valide. Il recupero richiede tempo e la V64 scade ancora in arena. La V63 arrivava con due vittime valide.

Nella V64 **10** gare entrano in arena senza una successiva uscita corretta e **25** gare scadono dopo la porta.

Gare che conquistano l’arrivo · 1003, 1004, 1005, 1010, 1011, 1013, 1016, 1018, 1021, 1030, 1032, 1035, 1043, 1048, 1058, 1061, 1062, 1072, 1076, 1077, 1086, 1088, 1090, 1093, 1096, 1099.

Gare che perdono l’arrivo · 1002, 1031, 1097.

## Metodo e file

La V64 deriva dalla V63 locale. Integra i FIX 153–156 per curva, conferma della porta, riserva di 90 secondi per il finale e priorità ai salvataggi argentati. Le simulazioni condividono semi fisici e di realismo da 1000 a 1099, geometrie e punteggio. Il lotto V64 è stato ripreso dopo 67 prove. Le scatole nere delle 100 gare attestano la stessa impronta del controller V64.

La diagnosi della porta cerca un avvio dichiarato del seguilinea esterno quando la posa del simulatore è oltre 5 cm dentro l’arena. Le LoP in curva si contano sulle tre celle a cavallo della doppia curva, prima del primo ingresso in arena. Il confronto misura le quattro correzioni insieme su due tracciati di base con diverse disposizioni dell’arena. La visione YOLO è simulata.

- [Tabella affiancata delle 100 gare](confronto_100_semi.csv)
- [Replay comparativi](replay_confronto.html)
- [Archivio delle 100 gare V64](../V64_rcj27_20261202_221328/risultati_V64.zip)
- [Controller V64](../../ClaudeRob_V64.zip)

