## Installazione

InterPlanetary Wayback (ipwb) utilizza Python 3.7+. In alternativa è disponibile l'immagine Docker (vedi Sezione dedicata).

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
Per il corretto funzionamento di ipwb deve essere installato e in funzione IPFS daemon. Per l'istallazione di IPFS vedere la pagina dedicata.

Una volta installato IPFS sul proprio dispositivo per avviare il programma eseguire:
```
$ ipfs daemon
```
Qualora dovessero risultare conflitti con la porta API 5001, prima di avviare il demone è necessario modificare le impostazioni di IPFS affinchè sia dato l'accesso a una porta a propria scelta (nell'esempio seguente la porta 5002):
```
$ ipfs config Addresses.API /ip4/127.0.0.1/tcp/5002
```
