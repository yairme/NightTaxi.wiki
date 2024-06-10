## Gameloop
In onze game ben jij een taxi chauffeur die zo snel mogelijk probeert passagiers naar de juiste plekken te brengen. De passagiers worden in het midden opgehaald en er passen een totaal van 3 passagiers in jou taxi. Elke passagier heeft zijn eigen locatie waar hij/zij heen moet. Na het weg brengen van één passagier heb jij de keuze om door te gaan naar de volgende locatie of terug te gaan naar het midden om een nieuwe passagier op te halen. Het spel is gebaseerd op een timer die constant door tikt en als je een passagier oppikt krijg je een beetje extra tijd. De win conditie is om een zo hoog mogelijke score te halen voordat de tijd voorbij is.

![Mockup_2](https://github.com/yairme/NightTaxi/assets/70896922/26c01eb3-f615-4885-a2a4-bc243b9aef6e)

### Movement
De taxi beweegd via de pijltjes toetsen en draaid richting van het pijltje op. Acheruit gaan van de taxi gebeurd gelijk want als je vooruit kan kun je ook achteruit. Alleen als die naar links/rechts wilt wacht de taxi tot er een bocht is zodat de taxi niet de muur in gaat. Als je rechtdoor tegen een muur aanrijd stopt de taxi met rijden en wacht de taxi op input van de player. De snelheid is 100% of 0% en hoeft niet op te starten of af te remmen.

### Passagiers
De game draait om het heen en weer brengen van passagiers in jou taxi. Dit systeem gaat opgebroken worden in twee scripts. Het eerste script gaat over het detecteren van de passagiers om opgepikt en  afgezet te worden door de player. Het tweede script maakt afzet punten gelijk aan het aantal passagiers wat jij meeneemt.

### Time
De timer is de ‘lose condition’ van onze game. Je krijgt een minuut aan de start en wanneer het 0 bereikt is het spel voorbij. Je kan meer tijd verdienen door het objective van de game te voltooien, dat is mensen rond brengen naar de juiste plekken. Elke keer wanneer je weer mensen op pakt in het midden krijg je 15 seconden erbij. Probeer dit zo veel mogelijk te balanceren om zo lang mogelijk te blijven spelen.

### Score
De win conditie zit grotendeels achter de score, deze win conditie is dan dus een hoge score halen. Wanneer het spel voorbij is dan krijg je een display van je score en kan je terug gaan naar het Main Menu.
