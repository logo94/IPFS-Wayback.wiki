In un nuovo terminale rispetto a quello utilizzato per avviare ipfs daemon (o lo stesso qualora il demone sia stato avviato in background), per caricare i file WARC all'interno di IPFS e creare un indice CDXJ, eseguire il comando:
```
$ ipwb index (path del file warc oppure della versione compressa warc.gz)
```
Per esempio, utilizzando il campione di esempio del repository:
```
$ ipwb index samples/warcs/salam-home.warc
```
L'indice CDXJ generato dal comando verrà mostrato a terminale, per salvarlo all'interno di un file sarà sufficiente aggiungere il comando:
```
$ ipwb index samples/warcs/salam-home.warc >> NomeFile.cdxj
```