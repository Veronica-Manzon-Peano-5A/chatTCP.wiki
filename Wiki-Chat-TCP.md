# CHAT TCP CLIENT/SERVER

## **Scopo**
Il progetto (chatTCP) permette a più client, collegati ad un unico server, di comunicare tra loro; **simulando una chat**. La chat permetterà, quindi, l'invio e la ricezione di più messaggi da più utenti. 
Il server dev'essere in grado di **gestire più client** che si collegano e inviare a quest'ultimi i messaggi che lui stesso riceve da un solo utente. 
Invece il client deve rimanere **sempre in ascolto** anche se non invia nulla perché attraverso il server (anch'esso sempre in ascolto) può ricevere messaggi da altri utenti (client).

## **Differenza tra TCP e UDP**
TCP e UDP sono due protocolli molto utilizzati per l'invio di dati e lavorano su IP.
TCP sta per _Transmission Control Protocol_ mentre UDP sta per _User Datagram Protocol_. Il più affidabile e, comunemente, usato è il TCP che garantisce una completa sicurezza.
**Il protocollo TCP verifica sempre che il destinatario abbia ricevuto i "dati"** mentre l'UDP, al contrario, non controlla pienamente gli errori ma è rispettivamente più veloce nella comunicazione.
Inoltre **TCP è un protocollo orientato alla connessione**, ovvero prima di poter trasmettere dati deve stabilire la comunicazione tra mittente e destinatario che rimane attiva anche in assenza di scambio di dati e viene esplicitamente chiusa quando non più necessaria (metodo implementato su JAVA). Al contrario UDP si occupa solo di inviare datagrammi (DatagramPacket); è senza connessione.

## **CLASSI create per il progetto**
Nel client:
* ClientTCP
* Listener

Nel server:
* ServerTCP
* gestioneMessaggio
* socketWork

### CLIENT
Come scritto precedentemente, per realizzare il client si sono usate due classi: _ClientTCP_ (main) e _Listener_.
* Nella classe _ClientTCP_ viene inizializzato l'indirizzo per collegarsi al server (in questo caso 127.0.0.1) e il numero della porta, sempre del server. Per quanto riguarda **l'indirizzo**, prima viene scritto come stringa e poi convertito in un InetAddress. Utilizzando l'indirizzo e la porta, il client crea un _clientSocket_ che stabilisce la connessione con il server.
Il linguaggio JAVA mette a disposizione la **classe Socket** e la **classe InetAddress**. 
**Da questa classe sarà possibile scrivere da tastiera un messaggio e inviarlo al server.** Per permettere ciò, con il protocollo TCP si devono creare due flussi: _PrintWriter_ e _BufferedReader_. Il primo servirà per l'invio dei messaggi da mittente a destinatario (client --> server) mentre il secondo servirà per leggere da tastiera ciò che l'utente inserisce.
Tutti gli errori (**metodo: printStackTrace**) vengono gestiti!
* La classe _Listener_ è utilizzata come **thread** ed infatti **implementa anche la classe Runnable**. Al suo interno quindi, è presente il metodo **run()** che, per prima cosa, inizializza un flusso di lettura per i client. Questo serve a tutti client per ricevere i messaggi di testo che il server inoltra durante la chat. !ATTENZIONE! Il server non ha la possibilità di scrivere da tastiera ma, solo la funzione di inoltrare a tutti gli utenti (clients) ciò che riceve da ogni singolo. 
Infine si occupa anche di analizzare i messaggi che invia l'utente, con l'uso di un if (condizione), se il messaggio consiste in "_Ciao_", la connessione tra client e server viene chiusa (**client.close()**).
![Immagine: ](https://github.com/Veronica-Manzon-Peano-5A/chatTCP/blob/master/Immagine.png)

### SERVER
Per realizzare il server le classi utilizzate sono state _ServerTCP_ (main), _socketWork_ e _gestioneMessaggio_.
* La classe ServeTCP è quella che contiene il main quindi dove avvengono tutte le inizializzazioni. Viene inserita la porta (uguale a quella indicata nel client) e creato il socket s nel seguente modo: `ServerSocket s= new ServerSocket(port);`.
Prima di iniziare a comunicare, scambiarsi messaggi, il server deve accettare la connessione; ricordiamo infatti che il protocollo TCP è orientato alla connessione!
Dal momento in cui il client e il server si collegano ("Server in ascolto..."), viene creato un socketWork (`w= new socketWork(newS);`); ogni client ha il proprio thread.
Come tutte le altri classi anche questa gestisce errori e li rende visibili all'utente.  
* Quando nella classe precedente viene creato l'oggetto _w_, nella classe socketWork viene avviata l'esecuzione del metodo run(). La classe socketWork oltre ad implementare l'interfaccia **Runnable**(thread), implementa anche l'interfaccia **inviaMex** e **riceviMex** creati entrambi nell'ultima classe: gestioneMessaggio.     E' fondamentale per l'invio e la ricezione dei messaggi infatti permette di inoltrare ciò che riceve, stamparlo sul proprio terminale e comunicare al client cosa riceverà il destinatario. (Vedi immagini che seguono)
![](https://github.com/Veronica-Manzon-Peano-5A/chatTCP/blob/master/Immagine1.PNG)
![](https://github.com/Veronica-Manzon-Peano-5A/chatTCP/blob/master/Immagine2.PNG)
![](https://github.com/Veronica-Manzon-Peano-5A/chatTCP/blob/master/Immagine3.PNG)

* Infine è presente, sempre nel progetto ServerTCP, la classe _gestioneMessaggio_. **Possiamo dire che aiuta la classe socketWork nella gestione dei messaggi e dei client.** All'interno abbiamo creato un **ArrayList** che contiene tutti i client collegati in quel momento e le loro relative informazioni (es. la porta del client). Correlato a ciò sono presenti due metodi (_addClient() e removeClient()_) che vengono utilizzati dal socketWork; già dal nome possiamo definire la loro funzione.
In seguito sono presenti le due interfacce create e, in seguito, implementate nella classe socketWork: _inviaMex_ e _riceviMex_. Infine troviamo un metodo che viene usato dopo l'implementazione delle interfacce è permette l'invio di ogni messaggio a tutti i client presenti nella lista **workers**. Questo metodo è **synchronized** perché cerca di evitare conflitti; il server quando riceve più messaggi da più utenti, ne preleva uno per volta e lo inoltra. Garantisce una maggior sicurezza.