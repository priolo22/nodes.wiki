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
- Un **Object** puo' NON implementare un metodo. In questo caso il nodo manda un action ai nodi collegati per tentare di eseguire il metodo
