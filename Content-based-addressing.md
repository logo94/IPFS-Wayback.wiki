IPFS gestisce i file sotto forma di blocchi di dati, ogni blocco riporta due informazioni: il nome del file (Data) e il suo contenuto; tale file prende il nome di ipfs object. Nel caso in cui un file sia troppo grande per essere contenuto in un solo blocco, automaticamente il sistema crea un IPFS Object vuoto nel contenuto, ma che rimanda ai link di tutti i frammenti di file.

![IPFS Object](https://github.com/logo94/IPFS-Wayback/blob/master/docs/IPFS-Object.png)

## CID - Content Identifier

Per l’identificazione univoca di ogni blocco di dati IPFS si serve di una strategia denominata [Multiformat](https://multiformats.io/) ovvero l’impiego di prefissi in grado di auto-descrivere i valori che rappresentano. Attraverso questa soluzione il sistema IPFS è in grado di risalire al contenuto di un blocco direttamente dal proprio CID, mantenendo l’interoperabilità e l’identità dei blocchi nel tempo indipendentemente dall’introduzione di nuovi formati, linguaggi di programmazione e funzioni crittografiche. 

Un CID è quindi composto da una serie di prefissi, ognuno dei quali svolge una diversa funzione: multihash, multicodec, multibase.

### Multihash 

Prefisso che indica la funzione crittografica utilizzata per ottenere l’impronta digitale (hash) della sequenza di bit che formano un blocco; il formato multihash è auto-descrittivo in quanto contiene al proprio interno metadati che descrivono la funzione crittografica utilizzata per codificare la sequenza binaria e la sua lunghezza. 

Multihash segue il pattern TLV (type-length-value) dove:
- type (algo): identificatore della funzione crittografica utilizzata per generare l’hash 
- length: lunghezza dell’hash (sha2-256 = 256 bits)
- value: effettivo valore dell’hash

![CID example 1](https://github.com/logo94/IPFS-Wayback/blob/master/docs/CID1.png)

La funzione crittografica che genera un hash deve seguire le seguenti caratteristiche:
- Deterministica: allo stesso input corrisponde sempre lo stesso hash;
- Non-correlato: un minimo cambiamento nell’input genera hashes differenti;
- One-way: è impossibile ricostruire i dati dall’hash;
- Unico: solo un file può produrre uno specifico hash.

IPFS utilizza di default la funzione crittografica sha2-256 ma possono essere utilizzate altre funzioni come blake2b, sha3-256, sha3-512. Con il tempo e con il progredire della potenza di calcolo dei computer alcune funzioni crittografiche potrebbero non risultare più sufficientemente sicure; è quindi indispensabile il CID riporti la funzione utilizzata per la creazione di un determinato hash.

### Multicodec

Il prefisso multicodec viene utilizzato per rendere espliciti formati o linguaggi di programmazione utilizzati per codificare il blocco; 
La versione corrente, versione 1 o CIDv1, prevede l’utilizzo di un codec IPLD (vedi InterPlanetary Linked Data) in modo da esplicitare la tipologia di contenuto, e quindi il formato, dei blocchi. 

La Versione 1 di un CID può quindi essere rappresentata come: 

![CID example 2](https://github.com/logo94/IPFS-Wayback/blob/master/docs/CID2.png)

Nell’esempio riportato dag-pb corrisponde a un IPLD codec corrispondente al linguaggio neutrale di Google Protocol-Buffer utilizzato per codificare la struttura di blocchi di dati e metadati rappresentati tramite un diagramma ad albero (Merkle DAG) per ogni contenuto.

Più semplicemente il CIDv1 può quindi essere rappresentato come:
```
<multicodec-cidv1><multicodec-content-type><multihash-content-address>
```
Una lista dei codecs è disponibile al seguente [link](https://github.com/multiformats/multicodec/blob/master/table.csv)

### Multibase

Per rendere la sequenza binaria sopra riportata human-friendly tale sequenza può essere codificata con una ulteriore funzione. Un ulteriore prefisso denominato multibase indicherà quale funzione è stata usata per la codifica.

La versione 0 (CIDv0) per la conversione della sequenza binaria in stringa utilizza di default la funzione base58btc che, in quanto fissa, rimane implicita. Un esempio di CIDv0 può essere:
```
QmbWqxBEKC3P8tqsKc98xmWNzrzDtRLMiMPL8wBuTGsMnR
```
La versione 1 supporta ulteriori funzioni, un esempio di CIDv1 può infatti essere:
```
bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3
```
in cui la b iniziale corrisponde all'identificativo multibase della base di codifica base32, utilizzato per molte implementazioni su IPFS.

Gli identificatori multibase sono elencati al seguente [link](https://github.com/multiformats/multibase/blob/master/multibase.csv)

Il CIDv1 di un blocco può quindi essere rappresentato sotto forma di stringa come:
```
<multibase-prefix><multicodec-cidv1><multicodec-content-type><multihash-content-address>
```
Un blocco è quindi identificabile attraverso due versioni:
- una sequenza binaria che rappresenta i dati e la loro codifica
- un identificativo desunto dalla stessa sequenza binaria ma espresso tramite stringa alfanumerica comprensibile da agente umano (i CIDs non sono contenuti all’interno dei blocchi in quanto siano semplicemente una codifica del proprio contenuto). 

Attraverso il tool IPFS [CID Inspector](https://cid.ipfs.io/) è possibile interrogare i CIDs in modo da verificare i singoli prefissi e le altre versioni disponibili.

## Merkle DAG (Directed Acyclic Graph)

I CID non sono utili solo all’identificazione di un contenuto specifico ma sono indispensabili per la rappresentazione, organizzazione e funzionamento della struttura informativa.

Alcuni file potrebbero essere troppo grandi per essere contenuti in un singolo blocco, per questo IPFS divide i dati in blocchi di dimensione inferiore utilizzando metadati per collegarli insieme; Mutable File System (MFS) e Unix File System (UnixFS) offrono supporto nella gestione di queste procedure.

[Mutable File System](https://docs.ipfs.io/concepts/file-systems/#mutable-file-system-mfs) è un tool per IPFS che permette di trattare i file attraverso la loro forma regolare di denominazione; è quindi possibile aggiungere, rimuovere, muovere e pubblicare files MFS che si auto connettano a link e hash esistenti.

[Unix File System](https://docs.ipfs.io/concepts/file-systems/#unix-file-system-unixfs) è un sistema di gestione dei dati compatibile con [protocol-buffers](https://developers.google.com/protocol-buffers/) che permette di descrivere files, directories e [symlinks](https://en.wikipedia.org/wiki/Symbolic_link) all’interno di IPFS, è quindi utilizzato per rappresentare i links e i metadati dei files. 

Attualmente UnixFS dispone di implementazioni nei linguaggi [JavaScript](https://github.com/ipfs/js-ipfs-unixfs) e Go che permettono l’esecuzione di tre diverse funzioni:
- gestione dei diversi formati attraverso protocol-buffer
- importazione di file e directories
- esportazione di strutture di dati

Attraverso il tool IPFS [DAG Builder](https://dag.ipfs.io/) è possibile visualizzare il processo di frammentazione e connessione dei blocchi in formato UnixFS. 

Dal momento che un CID può identificare univocamente un blocco, è possibile utilizzarlo per descrivere l’associazione tra più blocchi, per far questo ci si serve di blocchi che fungono da directory, contenenti al proprio interno liste di altri CID: andando così’ a formare un diagramma ad albero denominati Merkle DAG (dal nome del ricercatore che per primo ha descritto questa tipologia di struttura).

Merkle DAG (Directed Acyclic Graph) è una struttura gerarchica di dati che garantisce affidabilità e adeguata distribuzione dei dati interconnessi: i nodi che non hanno genitori ‘parents’ sono detti root nodes, mentre quelli senza figli (children) sono detti leaf nodes, i nodi che hanno sia genitori che figli sono chiamati intermediate nodes. Un grafo si definisce aciclico se non ci sono loop nel grafo, quindi ci si può muovere soltanto da parent nodes a child nodes e non viceversa.

Per la creazione di un Merkle DAG si procede:
- codifica dei leaf nodes (file come per esempio immagini), identificati ognuno attraverso un CID; i nodi sono costituiti principalmente da due attributi: il nome del file (filename) e i dati corrispondenti al contenuto (content). Insieme questi attributi formano, come detto, un blocco di dati (bafyfg47idf….).

![DAG 1](https://github.com/logo94/IPFS-Wayback/blob/master/docs/DAG1.png)

- si comincia a costruire il DAG costituendo per primi i CID di tutti i leaf nodes (file)

![DAG 2](https://github.com/logo94/IPFS-Wayback/blob/master/docs/DAG2.png)

- si procede alla creazione dei directory nodes: il contenuto di un directory node consiste in una lista di files e directories, quindi una lista di CIDs. Un directory node si compone mediante il nome della cartella (foldername) e dai CID (link) che contiene:

![DAG 3](https://github.com/logo94/IPFS-Wayback/blob/master/docs/DAG3.png)

- partendo dai leaf node si può quindi procedere alla creazione della struttura dal basso verso l’alto:

![DAG 4](https://github.com/logo94/IPFS-Wayback/blob/master/docs/DAG4.png)

Il CID di ogni blocco dipende quindi dal nodo sovrastante, se un CID cambia, cambia anche l’intera struttura sottostante. Se per esempio un‘immagine venisse modificata verrebbe creato un altro CID e quindi l’immagine iniziale non sarebbe compromessa. Dal momento che il CID di un child node è contenuto all’interno di un parent node, se il secondo cambiasse anche il primo cambierebbe.

Per lo scambio di contenuti si utilizzano esclusivamente i root CIDs in modo da comprendere automaticamente tutta la struttura di dati e metadati sottostante.