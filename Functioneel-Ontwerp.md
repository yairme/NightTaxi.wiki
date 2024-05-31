## Volledige gameloop
In onze game ben jij een hero die de wereld wil verkennen en sterker wil worden. Je begint in een klein dorpje waar je bent opgegroeid en gaat vervolgens op reis van dorp naar dorp om te
laten zien dat jij de sterkste hero zal worden. Dit doe je door middel van enemy battles en sidequests te voltooien op jou reis. Op jou reis kom je obstakels tegen die je zullen tegenhouden
en jij moet overwinnen, dit is door middel van main quests. Als je dood gaat op jou reis dan zal je terug gebracht worden naar het laatste dorp waar je bent geweest. Terwijl je reist kan je
items tegenkomen die je helpen op jou reis.

## Items
Er zijn twee type items, equipable en consumable items. Beide type items kan je vinden in je inventory.

Voor equipable items zijn er 3 verschillende varianten: Ringen, kettingen en relics. Elk krijgt zijn eigen slot in jou inventory om deze items te kunnen equipen, je mag maar 1 van elke type dragen.

Voor consumable items zijn er items die je kunnen healen en exp kunnen geven. Beide type items kan je alleen gebruiken buiten combat dus denk goed na voordat je combat start.
 

## Combat
Wanneer je een enemy tegenkomt dan start je een RPG-style combat. Tijdens combat zijn er 3 stats van belang die beide jij en de enemy bezitten: Attack (ATK), Health (HP) en Speed (SPD).
-ATK zorgt er voor dat je harder slaat wanneer je slaat
-HP laat zien hoe veel health je over hebt. Als dit getal 0 bereikt dan verlies je de combat en wordt je terug gestuurd naar het laatste dorp wat je hebt bezocht
-SPD wordt gebruikt voor als je uit een gevecht wil wegrennen. Als je health te laag is of de situatie te moeilijk eruit ziet dan heb je de mogelijkheid om weg te rennen uit combat.
Hoe hoger jou SPD is (en hoe lager de enemy's SPD is) hoe groter de kans is dat het lukt om weg te rennen

De combat werkt als volgt: Wanneer je combat start kan je kiezen tussen 'Steen, papier en schaar'. Als jij de Steen, papier, schaar wint tegen de enemy dan doe jij damage tegen de enemy,
maar als je het faalt dan neem jij damage. Als jullie allebij hetzelfde kiezen dan nemen jullie beide een kwart van de damage die jullie normaal zouden doen tegen elkaar als je had gewonnen.

Wanneer de combat over is dan krijg je EXP en een kans op items.

## Enemy
Tussen dorpen kan je hoog gras vinden, als je door dit hoge gras heen loopt heb je een kans om in combat te gaan met een enemy. De enemies die je kan tegenkomen in hoog gras en het level 
van de enemies hangt af van waar je bent.

De enemies hebben hun eigen sprite en eigen attack patroon. Dit patroon bepaald hoe ze hun steen, papier, schaar attacks doen waardoor er meer skill en variatie zit tussen de enemies.
Daarnaast hebben ze ook hun eigen ATK, HP en SPD stats die gebonden zijn aan hun level. Enemies kunnen ook een item bij zich hebben, als je ze verslaat dan is er een kans dat ze hun item
los laten.

In de game kom je ook Mini bosses tegen die een equipable item vast hebben. Deze equipable items hebben vaak een boon waar de mini boss in hun gevecht ook gebruik van maakt. Deze mini
bosses zijn stationary in de overworld en kunnen je pad blokeren of optioneel zijn (dit hangt af van of het een side quest of main quest mini boss is). Als de de mini boss verslaat dan
droppen ze hun item 100%.


## Dorpen
De dorpen bestaan uit huisjes en een heal punt, het heal punt is een plek op de grond waar als je er over heen loopt je jou health terug krijgt en dit is ook het punt waar je respawned
als je dood gaat in combat. Binnen deze dorpen ben je compleet veilig van combat.


## Quests
De main quest is story-driven en is altijd aanwezig voor de speler, het doel van de quest is om de sterkste baas (sterkste miniboss) te verslaan aan het einde van de game. 
Tussendoor krijg je minibosses die in jou weg staan van jou pad naar het einde van de game.

Er zijn ook sidequests die je zelf moet zoeken en zullen jou main quest niet tegen houden. Deze kunnen ook mini bosses hebben en zullen je belonen met extra items die je anders niet zou
kunnen vinden op jou main quest. Side quests kan je vinden door tegen NPCs te praten met een side quest icoontje (Dit lijkt op een '!').



## Prototype Plan
Voor ons project gaan wij aan de slag met een prototype van het gameloop concept hierboven, wij gaan 2 dorpen maken (eentje waar je in spawned en de andere waar je naar toe gaat) en het path
met enemies in het midden. We zorgen er voor dat het combat systeem geheel aanwezig en werkend is volgens de gameloop en zullen 3 unieke enemies maken voor de speler om tegen te vechten in
het wild. We gaan ook 1 miniboss toevoegen. Je start met 1 equipable item aan het begin van de game.

We zullen vervolgens aanpassingen maken op feedback van onze user testers. Wanneer de combat en items werken kunnen we beginnen met user tests.