#Welcome to the project10812806 wiki!
##John Wesselingh
##Webshop app voor boomkwekerij

###Achtergrond idee:  
Ik werk op een boomkwekerij. Toen bekend werd dat ik me met apps ging bemoeien is mij gevraagd of een bestelapp mogelijk was, ik dacht van wel en daarom dit idee. De app moet het voor klanten makkelijker maken om een bestelling te plaatsen. Veel bestellingen worden geplaatst via email en fax. Dit is niet ideaal voor de klant aangezien je dan altijd richting een computer moet om te bestellen. Daarom wordt soms via de telefoon besteld, dit is echter niet ideaal voor de kweker omdat hij dan zelf de bestelling moet onthouden en doorvoeren in de voorraad en het boekhoudsysteem. Waardoor de kweker weer naar een computer moet. Een app kan er voor zorgen dat aan beide kanten tijd wordt bespaard.

###Features app:  
- De app moet een lijst inladen van planten en het beschikbare aantal per soort.
- Deze lijst moet ingeladen worden via JSON van een website. Dit JSON bestand wordt doorgestuurd vanuit het systeem aan de serverside. Hij is dus altijd up-to-date 
- Nadat er op een item is geklikt moet de plant in een winkelwagentje.
- Het winkelwagentje kan vervolgens geleegd worden, er kunnen meer producten in het wagentje of er kan besteld worden.
- Als er besteld wordt gaat er een mailtje met de inhoud van het winkelwagentje en de gegevens van de klant. In dit geval zal de klant dat zelf moeten invullen.
- Zorg dat er correcte foto's van de planten bij de planten staan, deze staan op webpagina's waarvan de URL in het meegeleverde JSON bestand zit.  
- Bij het eerste gebruik de klantgegevens vragen en opslaan zodat er een handeling minder verricht hoeft te worden om te bestellen.
- Als de gebruiker geen verbinding heeft met het internet wordt de gebruiker hiervan op de hoogte gesteld

###Mockup
![](https://github.com/eddywallyfan/project10812806/blob/master/doc/project%20mockup.jpg)
![](https://github.com/eddywallyfan/project10812806/blob/master/doc/project%20mockup1.jpg)

###Data
- Alle data die ik nodig heb (planten, aantallen, links naar foto's) krijg ik via de kwekerij waarvoor ik werk.
Deze data krijg ik in JSON aangeleverd. 
- Verder worden de klantgegevens in shared preferences opgelagen, maar deze vullen ze zelf in. Dus om deze data te verkrijgen zal geen extra moeite gedaan hoeven worden 

###Onderdelen app
- Er wordt een lijst van een webserver ingeladen
- Er worden foto's uit URL's gehaald.
- Er wordt een email gestuurd met de klantgegevens uit de shared preferences en de namen, aantallen en potmaten van de planten

###API's, databronnen en ondersteuning
- Er moet gecontroleerd worden of de gebruiker verbinding met internet heeft, anders kan er niet besteld worden.
Vraag hiervoor een permission
- Er wordt gebruik gemaakt van shared preferences om klantgegevens in op te slaan.
- Er wordt een connectie gemaakt worden met een webserver.
- Er worden foto's uit URL's gefilterd worden, hiervoor wordt gebruik gemaakt van de Picasso library
- Er wordt automatisch een email aangemaakt die alle klant- en plantgegevens al in zich heeft, de gebruiker kan deze indien nodig nog aanpassen.

###Stap voor stap met screenshots
![](https://github.com/eddywallyfan/project10812806/blob/master/doc/Screenshot_2015-01-29-16-37-40.png)  

MainActivity: Dit is het homescherm, vanuit dit scherm kun je bij de contactpagina komen en het assortiment opvragen. Als er geen werkende internetverbinding is krijgt de gebruiker hierover een melding  

![](https://github.com/eddywallyfan/project10812806/blob/master/doc/Screenshot_2015-01-29-17-17-30.png)
ContactActivity: Dit is een scherm met contactgegevens, verder gebeuren hier weinig spannende dingen  

![](https://github.com/eddywallyfan/project10812806/blob/master/doc/Screenshot_2015-01-29-17-01-29.png)  

Hier wordt met hulp van de UrlFetcher JSON ingeladen en in een ListView gezet door de CustomListAdapter.
Als op een item gedrukt wordt start de PlantActivity  

![](https://github.com/eddywallyfan/project10812806/blob/master/doc/Screenshot_2015-01-29-17-02-10.png)
![](https://github.com/eddywallyfan/project10812806/blob/master/doc/Screenshot_2015-01-29-17-02-10.png)  

PlantActivity: Hier kan het gewenste aantal planten gekozen worden en de plant in de winkelwagen gezet worden. Dit wordt opgeslagen in de Orderline class, die benaderd en aangepast kan worden in de Order class
![](https://github.com/eddywallyfan/project10812806/blob/master/doc/Screenshot_2015-01-29-17-12-53.png)  

DataActivity: Een paar EditText vakjes die na invulling opgeslagen worden in shared preferences. Deze activity wordt alleen gestart als de sharedpreferences leeg zijn. Nadat er op opslaan gedrukt wordt kom je in de ShoppingCartActivity.
![](https://github.com/eddywallyfan/project10812806/blob/master/doc/Screenshot_2015-01-29-17-15-55.png)  

ShoppingCartActivity: Alle items uit Orderline worden in een ListView gezet door de CartAdapter. Als lang op een item gedrukt wordt verdwijnt het uit de lijst. Als op de bestelknop gedrukt wordt worden alle gegevens uit de sharedpreferences en de Ordeline bij elkaar gevoegd in een enkele String. Dit wordt vervolgens in een email gezet die wordt verstuurd via een, op de telefoon geïnstalleerd, email programma (de data is met opzet verkeerd ingevuld, dit wordt niet afgevangen)  

![](https://github.com/eddywallyfan/project10812806/blob/master/doc/Screenshot_2015-01-29-17-16-10.png)
![](https://github.com/eddywallyfan/project10812806/blob/master/doc/Screenshot_2015-01-29-17-16-52.png)
![](https://github.com/eddywallyfan/project10812806/blob/master/doc/Screenshot_2015-01-29-17-17-01.png)