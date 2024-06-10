## Pull Request & Commits
- Pull request naam is de branch naam, de descriptie is wat je gaat pushen
- Pull requests volgen dezelfde regels als commits, duidelijk en beknopt houden
- Pull requests gaan richting de 'develop branch' voordat ze naar 'main' gaan. Als dat klaar is dan wordt alles overgesuurd naar 'main'
- Pull requests moeten eerst nagekeken worden door de Lead Developer voordat de merge kan beginnen.
- Onder de develop branch maken wij setups zodat dingen één voor één bij elkaar toegevoegd kunnen worden en niet te veel druk valt op de develop branch als er meerdere features binnen komen

- Duidelijk en beknopt de commits houden
### Naam voorbeeld: 
- _"Movement Update"_
- _"Attack Softlock Bugfix"_

### Descriptie voorbeeld:
- _Speler kan bewegen door middel van pijltjes (Movement.cs)_
- _Prefab aangepast (PRE_Hero.prefab)_
- _Weapon prefab gemaakt (PRE_Weapon.prefab)_

## Branches
- Bij het maken van een branch beginnen we met 'feature/' (en in het geval van een bug fix doen wij 'bugfix/')

### Voorbeeld
- main
- develop
- implementing/'feature naam'
- feature/'feature naam'
- bugfix/'bug naam'
- balance/'feature balance naam'


**Push process**
- feature/combat > develop > implementing/combat > develop 

_Als alles af is dan pushen we het naar main._
