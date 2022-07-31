## Installazione

InterPlanetary Wayback (ipwb) utilizza Python 3.7+. In alternativa è disponibile l'immagine Docker (vedi [Sezione dedicata](https://github.com/logo94/IPFS-Wayback/wiki#utilizzo-tramite-docker)).

L'installazione tradizionale può essere effettuata per mezzo del comando pip:
```
$ pip install ipwb
```
La versione di sviluppo contenente gli aggiornamenti non ancora pubblicati ufficilamente può essere invece essere installata con i seguenti comandi:
```
$ git clone https://github.com/oduwsdl/ipwb
$ cd ipwb
$ pip install ./
```

## Prerequisiti
Per il corretto funzionamento di ipwb deve essere installato e in funzione IPFS daemon. Per l'istallazione di IPFS vedere la [pagina ufficiale](https://docs.ipfs.tech/install/).

Una volta installato IPFS sul proprio dispositivo per avviare il programma eseguire:
```
$ ipfs daemon
```
Qualora dovessero risultare conflitti con la porta API 5001, prima di avviare il demone è necessario modificare le impostazioni di IPFS affinchè sia dato l'accesso a una porta a propria scelta (nell'esempio seguente la porta 5002):
```
$ ipfs config Addresses.API /ip4/127.0.0.1/tcp/5002
```

## Indicizzazione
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

## Replay
Per il replay di un file WARC è necessario fornire a ipwb un indice CDXJ in modo da permettere al programma di ricomporre HTTP header e HTTP payload in un unico file. Per far ciò tra i parametri del comando deve essere riportato il path del file:
```
$ ipwb replay <path cdxj>
```
Qualora il file CDXJ sia disponibile online, è possibile passare al programma direttamente l'inidirizzo HTTP della risorsa:
```
$ ipwb replay http://myDomain/files/myIndex.cdxj
```
oppure, se conosciuto, il CID del file CDXJ:
```
$ ipwb replay QmYwAPJzv5CZsnANOTaREALhashYgPpHdWEz79ojWnPbdG
```
Una volta eseguito il comando la versione archiviata della risorsa sarà visibile tramite web browser all'indirizzo `http://localhost:2016` (o alla porta scelta)

Per eseguire il comando ad un indirizzo diverso da localhost (127.0.0.1) è necessario utilizzare un reverse proxy che supporti il protocollo HTTPS.

Per permettere a ipwb di riconoscere il proxy è necessario includere all'interno del comando i parametri `--proxy` o `-P` seguiti dall'URL del proxy, come riportato nel seguente esempio:
```
$ ipwb replay --proxy=https://ipwb.example.com <path cdxj>
```

## Utilizzo tramite Docker
Per l'utilizzo tramite Docker è disponibile un'immagine precompilata, eseguibile con il comando:
```
$ docker container run -it --rm -p 2016:2016 oduwsdl/ipwb
```
Il container avvia un'istanza IPFS daemon, esegue l'inidicizzazione di un file WARC d'esempio e ne esegue il replay utilizzando il file CDXJ creato. Dopo pochi secondi il replay sarà accesssibile tramite web browser all'indirizzo `hhtp://localhost:2016/`.

Per indicizzare e riprodurre file WARC custoditi localmente è necessario eseguire all'interno del container il muonting della cartella in cui sono contenuti tramite il parametro -v (o --volume) insieme ai relativi comandi. L'immagine Docker fa riferimento alla cartella di defualt `/data` in cui sono riportate le cartelle `warc`, `cdxj` e `ipfs`. Per passare i propri file WARC è sufficiente eseguire il muont della relativa cartella all'interno della directory `warc`.

Per la documentazione completa sull'utilizzo di Docker si rimanda al [repository ufficiale](https://github.com/oduwsdl/ipwb#using-docker).

## Elenco comandi
La lista di tutti i comandi supportati dal programma può essere ottenuta per mezzo del parametro `-h` oppure `--help`:
```
$ ipwb -h
usage: ipwb [-h] [-d DAEMON_ADDRESS] [-v] [-u] {index,replay} ...

InterPlanetary Wayback (ipwb)

optional arguments:
  -h, --help            show this help message and exit
  -d DAEMON_ADDRESS, --daemon DAEMON_ADDRESS
                        Multi-address of IPFS daemon (default
                        /dns/localhost/tcp/5001/http)
  -v, --version         Report the version of ipwb
  -u, --update-check    Check whether an updated version of ipwb is available

ipwb commands:
  Invoke using "ipwb <command>", e.g., ipwb replay <cdxjFile>

  {index,replay}
    index               Index a WARC file for replay in ipwb
    replay              Start the ipwb replay system

```
```
$ ipwb index -h
usage: ipwb [-h] [-e] [-c] [--compressFirst] [-o OUTFILE] [--debug]
            index <warc_path> [index <warc_path> ...]

Index a WARC file for replay in ipwb

positional arguments:
  index <warc_path>      Path to a WARC[.gz] file

optional arguments:
  -h, --help            show this help message and exit
  -e                    Encrypt WARC content prior to adding to IPFS
  -c                    Compress WARC content prior to adding to IPFS
  --compressFirst       Compress data before encryption, where applicable
  -o OUTFILE, --outfile OUTFILE
                        Path to an output CDXJ file, defaults to STDOUT
  --debug               Convenience flag to help with testing and debugging
```
```
$ ipwb replay -h
usage: ipwb replay [-h] [-P [<host:port>]] [index]

Start the ipwb relay system

positional arguments:
  index                 path, URI, or multihash of file to use for replay

optional arguments:
  -h, --help            show this help message and exit
  -P [<host:port>], --proxy [<host:port>]
                        Proxy URL

```
