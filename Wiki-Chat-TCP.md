# CHAT TCP CLIENT/SERVER

## **Scopo**
Il progetto (chatTCP) permette a più client, collegati ad un unico server, di comunicare tra loro; **simulando una chat**. La chat permetterà, quindi, l'invio e la ricezione di più messaggi da più utenti. 
Il server dev'essere in grado di **gestire più client** che si collegano e inviare a quest'ultimi i messaggi che lui stesso riceve da un solo utente. 
Invece il client deve rimanere **sempre in ascolto** anche se non invia nulla perché attraverso il server (anch'esso sempre in ascolto) può ricevere messaggi da altri utenti (client).

## **Differenza tra TCP e UDP**
TCP e UDP sono due protocolli molto utilizzati per l'invio di dati e lavorano su IP.
TCP sta per _Transmission Control Protocol_ mentre UDP sta per _User Datagram Protocol_. Il più affidabile e, comunemente, usato è il TCP che garantisce una completa sicurezza.
**Il protoccolo TCP verifica sempre che il destinatario abbia ricevuto il "pacchetto"** mentre l'UDP, al contrario, non controlla pienamente gli errori ma è rispettivamente più veloce nella comunicazione.