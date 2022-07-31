La comunicazione all’interno della rete IPFS avviene secondo la seguente modalità:

Un nodo, identificato attraverso un codice univoco noto come PeerID (hash della sua chiave pubblica), inoltra la richiesta per la ricerca del contenuto all'interno della rete.

L’instradamento delle richieste avviene per mezzo di tabelle distribuite (Distributed Hash Table) contenenti coppie di PeerID e dei CIDs da loro posseduti; tramite l’interrogazione di queste tabelle è quindi possibile risalire ai nodi in possesso dei contenuti richiesti.

Prima dell’invio i peers in possesso dei blocchi richiesti codificano il contenuto con la chiave pubblica del peer che ha eseguito la richiesta, in questo modo solo con la chiave privata corretta sarà possibile decodificare correttamente il contenuto dei blocchi ricevuti.

La comunicazione tra i nodi viene gestita automaticamente per mezzo di Libp2p, uno stack di rete modulabile che supporta la gestione dei protocolli di rete che regolano il funzionamento del sistema peer-to-peer: attraverso lo stack libp2p i peers possono ‘ascoltare’ il flusso di pacchetti che circolano a livello TCP/IP instaurando un ‘dialogo’ sicuro con gli altri nodi IPFS.

Libp2p si definisce modulabile in quanto supporti molteplici moduli e protocolli per il funzionamento della rete peer-to-peer (Peer Discovery, Peer Routing, Content Routing, Transports, Stream and Protocol Multiplexers, Encryption, Authentication, PubSub, ecc.) e permetta agli sviluppatori di scegliere quale protocollo di trasporto utilizzare (TCP-UDP/IP, QUIC, Ethernet) ed eventualmente supportare più trasporti contemporaneamente.  

Libp2p è progettato per essere riprodotto su qualsiasi dispositivo, sia in server che in macchine con un indirizzo pubblico stabile.

La componente libp2p responsabile della gestione del trasporto è chiamata ‘switch’ e fornisce un unico "punto di ingresso" per l’ascolto e il dialogo liberando il codice dell'applicazione dal doversi preoccupare di trasporti specifici e di altri pezzi dello "stack di connessione" utilizzati in background.

Lo switch coordina principalmente tre servizi distinti: Network (instaurazione di una comunicazione sicura), Routing (instradamento delle richieste) ed Exchange (scambio di blocchi). 

_________________________________________________________________________
I protocolli supportati da libp2p sono:

Exchange: BitTorrent, BitSwap, FTP, HTTP

Routing: Gossip, Chord, Kad DHT, mDNS, Delegato, [I2P, TOR]

Network: CJDNS, UDT, uTP, WebRTC, QUIC, TCP, WebSockets, [I2P, TOR]
_________________________________________________________________________

## Protocollo di rete (network)

Il protocollo di rete libp2p si occupa di instaurare un dialogo tra i peers in ascolto stabilendo una comunicazione sicura. Per far ciò si serve di tre strategie, ovvero negoziazione del protocollo (protocol negotiation), identificazione univoca dei peer (peer identity o PeerID) e utilizzo di prefissi multiaddress.

### Negoziazione del protocollo (protocol negotiation)

Ogni protocollo è identificato attraverso un protocol id:
```
/my-app/amazing-protocol/1.0.1
```
in cui viene riportata anche la versione, ogni aggiornamento al protocollo porterà ad una versione successiva.
Quando inizia il dialogo tra due peer, libp2p invia in rete il protocol id del protocollo che si vuole utilizzare; se i peer in ascolto non supportano il protocollo allora il dialogo viene chiuso e viene riprovato in seguito. Se invece il protocollo è supportato, il peer in ascolto risponderà inviando lo stesso protocol id in modo da impostare i parametri per le connessioni future.

Durante il dialogo si può offrire una lista di protocolli, quando si offre una lista di protocol ids saranno provati tutti in successione e il primo protocollo supportato verrà utilizzato per la comunicazione. 

### PeerID - Peer Identity

Un PeerID è un codice che permette di identificare univocamente un peer all’interno della rete IPFS. 

All’inizializzazione di un nodo ad un peer viene assegnata una coppia di chiavi: 
- Chiave Pubblica: l’impronta digitale (multihash) della chiave pubblica di un peer viene utilizzata per identificare univocamente il nodo;
- Chiave Privata: viene utilizzata dal peer per convertire in modo corretto i contenuti codificati dal mittente con la sua chiave pubblica;

L’impronta digitale della chiave pubblica viene infine convertita in stringa attraverso l’applicazione della funzione base58, un PeerID apparirà quindi come:
```
/p2p/12D3KooWRAsbSi73Pu8VAai4Z7JtZUdxnp5iPvvrpqpS9Z2gk5LS/
```

### Multiaddress

Per stabilire come raggiungere gli altri peers libp2p usa una convenzione denominata ‘multiaddress’ o multiaddr: una stringa autodescrittiva che contiene al proprio interno sia l’indirizzo IP che la porta TCP del peer
```
/ip4/1.2.3.4/tcp/6543/ 
```

Un indirizzo multiaddress è rappresentabile come:
```
/ip4/1.2.3.4/tcp/6543/p2p/12D3KooWRAsbSi73Pu8VAai4Z7JtZUdxnp5iPvvrpqpS9Z2gk5LS/
```
L’identificazione dei peers attraverso il proprio indirizzo TCP/IP e la loro impronta digitale criptata rende impossibile l’impersonificazione in quanto anche disponendo di IP e porta il PeerID non coinciderebbe.

## Routing (instradamento)

Per la ricerca e lo scambio di dati all’interno della rete peer-to-peer è necessario stabilire il sistema attraverso cui individuare risorse e nodi all’interno della rete. Per ottenere dalla rete la risorsa richiesta è necessario capire quali nodi sono in possesso di quella risorsa; un peer può comunicare con un peer remoto servendosi di peers di terzi che fungono da trasmettitori (routers). La crittografia end-to-end impedisce ai trasmettitori di comprendere il messaggio trasmesso.

Può essere inteso come router qualsiasi nodo collegato alla rete: alcuni router supportano protocolli di configurazione automatici (Upnp, nat-pmp), questi router permettono a libp2p di configurarsi automaticamente per ascoltare il traffico in arrivo.

I peers sono in grado di indirizzare le richieste direttamente ai nodi in possesso di quelle risorse attraverso l’utilizzo di un Distributed Hash Table (DHT).

DHT funziona per mezzo dell’algoritmo Kademlia grazie al quale è possibile definire a chi chiedere e a chi riferire la posizione dei contenuti all’interno della rete di peers; tale algoritmo permette infatti di costituire delle tabelle di hash distribuite attraverso cui è possibile archiviare e ricercare coppie di key/value, ovvero coppie di funzioni crittografiche relative ai contenuti e ai peer che li posseggono: 

![DHT](https://github.com/logo94/IPFS-Wayback/blob/master/docs/DHT.png)

alla richiesta di un file un nodo interroga quindi la DHT per trovare i nodi in possesso di quelle risorse. 

## Scambio (Exchange)

Il protocollo utilizzato per lo scambio di dati (blocchi) è BitSwap:
- i file vengono suddivisi in blocchi di dati, ovvero le unità più piccole trasferibili;
- mentre BitTorrent tiene separati i gruppi di peers (swarm) in base ai file, IPFS utilizza un unico gruppo (swarm) di peer per tutti i dati condivisi dagli utenti, per questo la rete ipfs può essere vista come una sottorete di BitTorrent;
- i blocchi vengono richiesti e inviati attraverso un’interfaccia API essenziale
	`get(CID)`
	`put(CID)`
- i file richiesti vengono ricercati a livello locale, nel caso il contenuto non sia presente, sia avvia una sessione BitSwap;
- un peer invia alla rete un messaggio WANT-HAVE che include una ‘wantlist’; inizialmente una wantlist contiene esclusivamente i root CIDs e non è a conoscenza del resto dei blocchi che compongono il DAG;
- i peer in possesso dei contenuti richiesti rispondo alla richiesta;
- le richieste successive vengono inoltrate ai peer presenti nella sessione, questi saranno in possesso del resto dei blocchi necessari a ricomporre i DAG dei root CIDs richiesti

![BitSwap1](https://github.com/logo94/IPFS-Wayback/blob/master/docs/BitSwap1.png)

- mentre il messaggio WANT-HAVE è utilizzato per scoprire chi è in possesso dei contenuti, WANT-BLOCK inoltra direttamente la richiesta di invio dei contenuti; 
- una volta ottenuti i blocchi desiderati per terminare la comunicazione il peer invia ai nodi presenti nella sessione il messaggio CANCEL

![BitSwap2](https://github.com/logo94/IPFS-Wayback/blob/master/docs/BitSwap2.png)

Il funzionamento del protocollo BitSwap può essere raffigurato come:

![BitSwap](https://github.com/logo94/IPFS-Wayback/blob/master/docs/BitSwap.png)