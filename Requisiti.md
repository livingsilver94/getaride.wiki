Il car sharing è una piattaforma web che ha come obiettivo la condivisione di autovetture private per 
contenere le spese del viaggio. La piattaforma consente agli utenti registrati di fornire o richiedere 
un passaggio.

Il servizio è in grado di :

-  gestire la registrazione degli utenti e la loro indicizzazione all'inteno del database.

-  permettere all'utente passeggero di eseguire una ricerca per trovare il guidatore che soddisfi le   
   sue esigenze

-  gestire fermate intermedie purchè entro una distanza e un tempo massimo (scelti dal guidatore) dal
   tragitto prefissato.



Use case

Creare una tratta: 
Un GUIDATORE decide di mettere a disposizione i posti vuoti in auto ad altre persone. Si registra sul 
sito specificando la città di partenza, la città di arrivo e, se non coincidono, alcuni punti 
intermedi per creare un percorso di viaggio. Successivamente indicherà la sua disponibilità ad 
effettuare deviazioni dal tragitto indicato ed infine inserirà il prezzo che vorrebbe ricevere da 
ciascun passeggero.



Ricercare tratta comune:

Portata: sistema car sharing
Livello: obiettivo utenti
Attore primario: Passeggero
Stakeholders: Guidatore

Prerequisisti: Entrambi gli utenti devono essere correttamente registrati

Scenario principale di successo:

1)  il passeggero inserisce una località di partenza e una di destinazione ed effettua la ricerca
2)  il sistema trova uno o più guidatori che soddisfino i parametri di ricerca
3)  il passeggero sceglie tra i guidatori proposti quello che preferisce e il sistema invia una 
    notifica a quest'ultimo.
4)  il guidatore accetta il trasporto.

In caso il guidatore rifiutasse il trasporto, i punti 3 e 4 si ripetono fino a quando il guidatore non 
accetta o fino a quando non ci sono più guidatori disponibili

Estensioni:
*a) Se arrivo e partenza del guidatore e del passeggero non coincidono

	- l'elenco dei guidatori disponibili viene ridotto a quelli che hanno dato il consenso a fare
	  soste intermedie o deviazioni.

*b) se la ricerca non rileva nessun guidatore disponibile

	- è possibile per il passeggero ampliare il raggio di ricerca fino a 10km 
	- si ripetono i punti 3 e 4 dello scenario di successo

*c) la partenza o la destinazione non compaiono nella mappa

	- viene visualizzato un messaggio di errore con la possibilità di ricominciare la ricerca