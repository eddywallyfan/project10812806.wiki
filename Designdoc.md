#Welcome to the project10812806 wiki!
##John Wesselingh
##Webshop app voor boomkwekerij

###Achtergrond idee:  
Ik werk op een boomkwekerij. Toen bekend werd dat ik me met apps ging bemoeien is mij gevraagd of een bestelapp mogelijk was, ik dacht van wel en daarom dit idee. De app moet het voor klanten makkelijker maken om een bestelling te plaatsen. Veel bestellingen worden geplaatst via email en fax. Dit is niet ideaal voor de klant aangezien je dan altijd richting een computer moet om te bestellen. Daarom wordt soms via de telefoon besteld, dit is echter niet ideaal voor de kweker omdat hij dan zelf de bestelling moet onthouden en doorvoeren in de voorraad en het boekhoudsysteem. Waardoor de kweker weer naar een computer moet. Een app kan er voor zorgen dat aan beide kanten tijd wordt bespaard.

###Features app:  
Mininale features
- De app moet een lijst inladen van planten en het beschikbare aantal per soort.
- Deze lijst moet ingeladen worden via JSON van een website. Dit JSON bestand wordt doorgestuurd vanuit het systeem aan de serverside. Hij is dus altijd up-to-date 
- Nadat er op een item is geklikt moet de plant in een winkelwagentje.
- Het winkelwagentje kan vervolgens geleegd worden, er kunnen meer producten in het wagentje of er kan besteld worden.
- Als er besteld wordt gaat er een mailtje met de inhoud van het winkelwagentje en de gegevens van de klant. In dit geval zal de klant dat zelf moeten invullen.
- Zorg dat er correcte foto's van de planten bij de planten staan, deze staan op webpagina's waarvan de URL in het meegeleverde excel bestand zit.  
- Bij het eerste gebruik de gegevens vragen en opslaan zodat er een handeling minder verricht hoeft te worden om te bestellen.

Nice to have features
- Schrijf de bestelling weg in een excel bestand zodat het voor de verkopende partij makkelijk door te voeren is.
- Maak een kalender waarop aangegeven kan worden wanneer de bestelling geleverd of opgehaald moet worden: z.s.m. of kies datum
- Pas de voorraadlijsten na bestelling aan door te zeggen: ...aantal planten... gereserveerd via app. Niet mogelijk
- Zoekfunctie in de lijst, misschien optioneel sorteren per soort
###Mockup
![](https://github.com/eddywallyfan/project10812806/blob/master/doc/project%20mockup.jpg)
![](https://github.com/eddywallyfan/project10812806/blob/master/doc/project%20mockup1.jpg)

###Data
- Alle data die ik nodig heb (planten, aantallen, links naar foto's) krijg ik via de kwekerij waarvoor ik werk.
Deze data krijg ik in excel bestanden aangeleverd. Morgen ga ik uitzoeken in hoeverre dit al op een server en in een database staat, als dit niet het geval is moet ik zelf een SQL database aanmaken, dit op een webserver zetten en het excel bestand inladen in de database. Op deze manier blijft de app up-to-date.
- Verder kunnen de klantgegevens ook in een database, maar deze vullen ze zelf in. Dus om deze data te verkrijgen zal geen extra moeite gedaan hoeven worden 

###Onderdelen app
- Een database waarin excel bestanden worden ingelezen
- Er moeten foto's uit URL's gehaald kunnen worden (minimaal een link naar een URL waarop de foto te zien is)
- Er moet een email gestuurd worden, met de klantgegevens uit de database en de namen en aantallen van de planten

###API's, databronnen en ondersteuning
- Er moet gecontroleerd worden of de gebruiker verbinding met internet heeft, anders kan er niet besteld worden.
Vraag hiervoor een permission
- Er komt een SQLite database om klantgegevens in op te slaan.
- Er moet een connectie gemaakt worden met een database op een server.
- Bij de server moet ik een programma maken dat het excelbestand automatisch upload in de database. Op internet heb ik code gevonden waarmee ik een heel eind moet komen.
- Er moeten foto's uit URL's gefilterd worden, hier zijn geen aanvullende API's voor nodig
- Er moet automatisch een email aangemaakt worden die bij voorkeur de bestelling in een excel bestand meestuurt als bijlage. Voor een CSV bijlage hoeft geen extra API gebruikt te worden

###Mogelijke problemen  
- Er kunnen bij gelijktijdige bestelling 200 planten gereserveerd worden terwijl er maar 100 over zijn. Hoe dit op te lossen is kan ik nu zo gek nog niet bedenken. Ik denk wel dat dit in de praktijk niet veel voor gaat komen wegens grote voorraad en een beperkt aantal klanten (zo min mogelijk particulieren). Ook komt dit probleem nu ook al voor met bestellingen via fax en email.
- Er zal zuinig omgesprongen moeten worden met het geheugen; De app mag niet traag zijn, anders heeft hij geen toegevoegde waarde. Maar er zijn wel een paar honderd soorten die ingeladen moeten worden met foto en al. Ik verwacht dat dit best wel veel ruimte in kan nemen. 
- Verder kunnen er nog allerlei problemen opduiken tijdens het maken van de app

###Gelijkende apps
- In principe is dit 'gewoon' een webshop in appvorm, waar er meer van zijn, zoals de bol.com app of de appie app. Het idee is dus in ieder geval uitvoerbaar, het is voor deze app wel zaak dat er zo min mogelijk onderhoud aanzit.
