#Introduzione

Questo codice è solo una "bozza"  
L'intento è di buttare le basi per uno sviluppo futuro più ragionato.

##Elementi

###Node
- E' un contenitore di **Object**.  
- Questi sono "aggiornati" (creati,cancellati,modificati) grazie alla **Action**.  
- Le **Action** vengono trasferite da un **Node** all'altro con i **Pipe**.  
In questa maniera se si modifica un **Object** tutti i **Node** collegati aggiornano la loro "istanza clone" di quell'oggetto.  

###Object
- Sono oggetti POCO
- Vengono "aggiornati" dal **Node** a cui appartengono  
- Grazie allo scambio di **Action** gli **Object** dovrebbero sincronizzare le loro proprietà  
- Un **Object** puo' NON implementare un metodo. 
In questo caso il **Node** manda un **Action** ai **Nodi** collegati per tentare di eseguire il metodo

###Pipe
- sono di tipo **Out** o **In**
- si collegano ad un **Node**
- permettono di inviare o ricevere le **Action**
- si occupano sia della "serializzazzione" delle **Action** che del trasporto (http, sochet, locale ...)

###Action
- vengono trasportate da un **Node** all'altro
- tramite i **Pipe**
- quando arrivano in un **Node** vengono eseguite e aggiornano gli **Object**

