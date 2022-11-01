Un sistema completamente decentralizzato e accessibile a chiunque (permissionless) se da un lato porta benefici in termini di ridondanza e distribuzione dei dati; dall’altro apre le porte ad una serie di minacce:
* Non c’è alcuna garanzia che i peer conservino i blocchi di dati all’interno del proprio nodo, sia nel breve che sul lungo periodo; Filecoin introduce l’utilizzo di un collaterale in moneta virtuale come garanzia e, a intervalli di tempo regolari, esegue la verifica  dell’effettivo possesso. Se la verifica sarà positiva il peer verrà ricompensato altrimenti gli verrà sottratta una parte di deposito cauzionale.
* Mentre i contenuti sono mantenuti al sicuro tramite crittografia end-to-end, ciò non avviene per i metadati riportati nel DHT, presentando un problema di privacy in quanto tutti i nodi, seguendo la porta del peer, possono controllarne il traffico; 
* Non c’è garanzia che al momento dello scambio dei blocchi un peer invii tutti i propri i dati, o addirittura che non ricatti il destinatario per riavere i propri contenuti. 

Una rete composta da nodi ‘fidati’ permette di far fronte a queste problematiche; per questo scopo IPFS mette a disposizione degli strumenti per la costituzione e la gestione di una rete privata che può essere circoscritta ad un determinata area geografica e a cui hanno accesso esclusivamente nodi autorizzati (i nodi di una rete privata non comunicano con la rete pubblica IPFS e neanche con altre reti private IPFS). 

Per l’inizializzazione di una rete privata sono possibili due strategie:
* distribuzione di un file swarm.key, tutti i nodi in possesso del file si auto connettono alla rete privata;
* utilizzo di nodi che fanno parte della rete privata come bootstrap per i nuovi nodi (questa opzione richiede l'utilizzo della riga di comando oppure la modifica del codice di IPFS);

## IPFS Cluster ##

IPFS-Cluster deamon è un software che lavora in parallelo a IPFS deamon. Le due entità hanno PeerIDs, porte e API endpoints differenti.

Il software IPFS-Cluster lavora attraverso tre files binari:
* ipfs-cluster-service: esegue un Cluster peer (simile a IPFS deamon) usando una preconfigurazione dati e salvando alcune informazioni all’interno del disco locale;
* ipfs-cluster-ctl è utilizzato per comunicare con gli altri Cluster peers compiendo azioni come aggiungere ‘pin’ ai CIDs condivisi nel Cluster;
* ipfs-cluster-follow: permette di seguire un altro Cluster peer, può quindi sostituire ipfs-cluster-service sommando alcune funzioni service e ctl.

IPFS Cluster deamon permette quindi ad ogni peer di duplicare, distribuire e tracciare in modo controllato i pinset a livello locale e i nodi possono essere inizializzati in modo tale che non entrino mai in contatto con la rete esterna, in questo modo è possibile creare un ambiente privato sin dall’origine.


## IPFS Gateway ##

L'accesso dall'esterno può avvenire per mezzo di alcuni nodi che possono operare da ponte (gateway) tra rete privata e internet pubblico ricercando e tornando i contenuti IPFS attraverso URLs HTTP. 

Sono presenti due diverse tipologie di IPFS Gateway:
* Sola lettura: un read-only gateway permettere esclusivamente di richiedere contenuti attraverso il comando HTTP GET
* Lettura e scrittura: un writeable gateway oltre alla ricerca supporta le funzioni POST, PUT, e DELETE attraverso cui è possibile agire direttamente sui file della rete IPFS

La forma canonica di rappresentazione di un URL IPFS appare come:
```
ipfs://{CID}/{optional path to resource}
```
L’URL HTTP di un CID richiesto attraverso IPFS gateway è invece rappresentabile come:
```
https://{CID}.ipfs.{gateway URL}
```
oppure:
```
https://{gateway URL}/ipfs/{content ID}
```

IPFS Gateway può essere impostato per operare all'interno di una rete privata, quindi limitare gli accessi a specifici domini o porzioni dell'internet pubblico. Tutto il traffico che circola attraverso un IPFS Gateway può inoltre essere monitoriato in modo da tracciare gli accessi ai contenuti.
