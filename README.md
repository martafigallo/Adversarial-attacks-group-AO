# Adversarial-attacks-group-AO
 
## Dataset puliti
 
La pulizia (`main.ipynb`) produce due dataset con le stesse righe:
 
| File | Righe | Colonne | Feature | Contenuto |
|---|---|---|---|---|
| `data_clean/df1.parquet` | 365.518 | 53 | 51 | Dataset pulito |
| `data_clean/df2.parquet` | 365.518 | 51 | 49 | Come `df1`, senza 2 colonne che una rete neurale può ricavare facilmente |
 
In entrambi, oltre alle feature, ci sono:
- `Timestamp`: serve solo per lo split, **va tolta prima dell'addestramento**
- 10 colonne in onehot encoding delle app
 
### Come ottenere i dati
 
 
1. Scarica `Dataset-Unicauca-Version2-87Atts.csv` da [Kaggle](https://www.kaggle.com/datasets/jsrojas/ip-network-traffic-flows-labeled-with-87-apps) e mettilo accanto a `main.ipynb`.
2. Esegui tutto `main.ipynb`: i due file vengono creati in `data_clean/`.
 
### Come caricarli
 
Serve `pyarrow` (una volta sola): `pip install pyarrow`
 
```python
# all'inizio degli altri notebook: ricarica
df1 = pd.read_parquet("data_clean/df1.parquet")
df2 = pd.read_parquet("data_clean/df2.parquet")
```
 
Se il notebook è in una sottocartella, usa `../data_clean/df1.parquet`.
 

 
## Pulizia dei dati
 
Dataset originale: 3.577.296 righe × 87 colonne.
 
### Righe rimosse
 
| Passo | Rimosse | Restano | Perché |
|---|---|---|---|
| Solo le 10 app scelte | 3.072.411 | 504.885 | Le altre app non fanno parte del problema |
| Duplicati esatti | 36 | 504.849 | Stessi IP, porte, orario e valori: è lo stesso flusso registrato due volte |
| Flussi UDP | 365 | 504.484 | Sono tutti DNS (porta 53), non traffico delle app |
| Flussi senza dati (`Max.Packet.Length` ≤ 6) | 138.966 | 365.518 | 84.695 hanno zero byte; 54.271 hanno pacchetti di al massimo 6 byte, quasi certamente riempimento Ethernet e non dati dell'app |
 
Non ci sono valori mancanti.
 
### Colonne rimosse da entrambi i dataset
 
| Colonne | N. | Perché |
|---|---|---|
| `Bwd.PSH.Flags`, `Fwd.URG.Flags`, `Bwd.URG.Flags`, `CWE.Flag.Count`, `Fwd.Avg.Bytes.Bulk`, `Fwd.Avg.Packets.Bulk`, `Fwd.Avg.Bulk.Rate`, `Bwd.Avg.Bytes.Bulk`, `Bwd.Avg.Packets.Bulk`, `Bwd.Avg.Bulk.Rate`, `Label` | 11 | Hanno un solo valore: nessuna informazione |
| `Fwd.Header.Length.1`, `SYN.Flag.Count`, `Subflow.Fwd.Packets`, `Subflow.Bwd.Packets`, `Subflow.Fwd.Bytes`, `Subflow.Bwd.Bytes` | 6 | Copie identiche di altre colonne |
| `Avg.Fwd.Segment.Size`, `Avg.Bwd.Segment.Size` | 2 | Uguali a `Fwd/Bwd.Packet.Length.Mean`, salvo arrotondamenti |
| `ECE.Flag.Count` | 1 | Diversa da `RST.Flag.Count` in sole 2 righe |
| `Average.Packet.Size` | 1 | Quasi uguale a `Packet.Length.Mean` (correlazione 0,999) |
| `Packet.Length.Variance` | 1 | È il quadrato di `Packet.Length.Std`: stessa informazione su un'altra scala |
| `Idle.Max`, `Idle.Min` | 2 | Correlazione > 0,95 con `Idle.Mean` |
| `Fwd.Header.Length`, `Bwd.Header.Length` | 2 | Correlazione > 0,95 con il numero di pacchetti nella stessa direzione |
| `Source.IP`, `Destination.IP`, `Flow.ID` | 3 | Il modello imparerebbe gli indirizzi invece del traffico (`Flow.ID` è formato da IP, porte e protocollo) |
| `L7Protocol` | 1 | È il codice dell'app da predire: data leakage |
| `Protocol` | 1 | Costante dopo aver tolto UDP |
| `Init_Win_bytes_forward`, `Init_Win_bytes_backward`, `min_seg_size_forward` | 3 | Dipendono soprattutto dal sistema operativo, non dall'app |
| `Source.Port`, `Destination.Port` | 2 | Sostituite da `Port_80` e `Port_443` (0/1): le altre porte sono quasi sempre casuali o del proxy (3128) |
 
Conteggio di `df1`: 87 − 36 rimosse + 2 create = **53 colonne**.
 
### Colonne rimosse solo da `df2`
 
| Colonna | Come si ricava |
|---|---|
| `Flow.Packets.s` | `Fwd.Packets.s + Bwd.Packets.s` |
| `Max.Packet.Length` | Massimo tra `Fwd.Packet.Length.Max` e `Bwd.Packet.Length.Max` |
 
Una rete neurale impara facilmente somme e massimi. Le colonne ricavabili solo con prodotti o divisioni (`Fwd.IAT.Total`, `Bwd.IAT.Total`, `Flow.IAT.Mean`, `Flow.Bytes.s`) sono più difficili da ricostruire, quindi restano in entrambi.
 
Conteggio di `df2`: 53 − 2 = **51 colonne**.
 