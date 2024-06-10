## Movement
De movement gaat volledig vanuit de taxi. Deze zal altijd vooruit rijden, als die bij een bocht komt word er gekenen of er input is, is er input draaid de taxi die kant op als er geen muur is. De input houden we bij doormiddel van ENUMS of de taxi links, rechts, of niks wilt doen. Ook houden we de huidige richting bij met een aparte ENUM zodat je makkelijk naar achter kan. Hiervoor hebben we gekozen zodat de taxi los staat van de map.
Het TriggerPoint(de bochten) en de taxi hebben een kleine collider als de colliders elkaar aanraken word de taxi op de plek van het TriggerPoint gezet. Zodat de taxi na een bocht altijd in het midden van de weg is. Om te kijken of een bocht ook gemaakt kan worden of als de taxi tegen een muur dreigd te rijden word gecheckt met raycasts.
### Movement Update
De movement werk niet meer vanuit de taxi maar vanuit de wereld met maar 1 soort ENUM. Waardoor de raycasts/bochten makkelijker te maken zijn omdat de waardes vast zijn, en de code minder verwarrend. Nadeel is wel dat de camera niet mag draaien want dan kloppen de inputs niet meer. 

## Timer Technische Ontwerp
Het timer systeem staat los van de ‘lose UI’ en bestaat uit twee scripts, De timer zelf en het display van de timer. Het timer script zelf houdt de tijd zelf in de gaten en geeft de mogelijkheid om tijd weer toe te kunnen voegen aan de timer. De display laat het visueel van de timer zien. Het pakt de waardes van het Timer script en zorgt ervoor dat het displayed kan worden in UI + rood wordt als je weinig tijd over hebt.
### Timer Ontwerp Update
Het concept is grotendeels hetzelfde gebleven. Naast een paar aanpassingen die zijn gemaakt om het script netter en kleiner te maken (minder checks en beter het werk over de twee scripts splitsen).
