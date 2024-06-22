### Frontend news: abonneren op Frontend focus en CSS weekly

Ik heb me ingeschreven voor twee nieuwsbrieven: Frontend focus en CSS weekly. Deze nieuwsbrieven houden me op de hoogte van de laatste ontwikkelingen en trends in de frontend wereld.

#### Wat zijn Frontend focus en CSS weekly?

Frontend focus en CSS weekly zijn nieuwsbrieven die wekelijks updates sturen over belangrijke veranderingen, nieuwe technieken en interessante artikelen in de frontenddev. Ze bevatten samenvattingen van blogposts, tutorials en nieuws over CSS, JavaScript en webdev in het algemeen. In deze wiki ga ik mijn bevindingen documenteren.

***

## A modern approach to browser support
https://clagnut.com/blog/2431

Een interessant artikel dat ik las via Frontend focus is "A modern approach to browser support" van Clearleft.

### Samenvatting

Clearleft ontdekte tijdens acceptatietests voor een klant dat hun code ondersteund moest worden door de twee nieuwste versies van webbrowsers. Dit bracht hen ertoe om na te denken over hun eigen browsersupport beleid. Traditioneel betekende dit vaak ondersteuning voor specifieke versies van browsers zoals Internet explorer. Tegenwoordig, met updates van browsers zoals Chrome, is dat echter niet meer praktisch.

Clearleft besloot om in plaats daarvan te focussen op de capaciteiten van browsers door gebruik te maken van de baseline initiatieven van Google, Microsoft, Apple en Mozilla. Deze initiatieven categoriseren browsersupport voor webstandaarden in twee hoofdcategorieën:

- Newly available: Ondersteund door de nieuwste versies van alle kernbrowsers.
- Widely available: Ondersteund door alle kernbrowsers gedurende minstens 30 maanden.

Clearleft hanteert het principe van PE. Ze gebruiken nieuwe functies als PE, zolang ze browsers die de functie niet ondersteunen, niet schaden. Hun beleid benadrukt dat de inhoud en kernfunctionaliteit van websites toegankelijk moeten zijn voor iedereen, en dat het acceptabel is als websites er in verschillende browsers anders uitzien, zolang de content en functionaliteit niet worden beïnvloed.

`Reflectie`
Dit artikel was bijzonder nuttig omdat het een moderne benadering van browsersupport beschrijft die zich richt op gebruikerservaring in plaats van specifieke browserversies. Dit perspectief helptdevelopers om flexibeler te zijn en nieuwe functies sneller te implementeren zonder de toegankelijkheid te beinvloeden. Door te focussen op progressive enhancement en het gebruik van de baseline initiatieven, kunnen we ervoor zorgen dat onze websites zowel modern als breed toegankelijk blijven.

***

## Inline conditionals in CSS
https://lea.verou.me/blog/2024/css-conditionals/

Een interessant artikel dat ik las via frontend focus is "Inline conditionals in CSS?" door Lea Verou.

### Samenvatting

Lea Verou besprak een nieuwe toevoeging aan CSS, namelijk de inline `if()`. Deze functie maakt het mogelijk om inline conditionals te gebruiken in CSS, wat betekent dat je conditionele logica kunt toepassen binnen CSS stijlen zonder JavaScript te gebruiken. Dit kan de flexibiliteit van styling behoorlijk vergroten.

`Belangrijke punten uit het artikel zijn:`

- De inline `if()` functie zal CSS niet veranderen in een programmeertaal, maar biedt meer mogelijkheden voor conditionele styling.
- Deze functie is nog niet beschikbaar in browsers en zal waarschijnlijk pas over ongeveer twee jaar volledig worden geïmplementeerd.
- De `if()` functie kan media queries en supports voorwaarden bevatten, wat het nog veelzijdiger maakt.

Lea benadrukte dat de `if()` functie vooral nuttig zal zijn voor het instellen van hogere niveau custom properties die meerdere waarden beïnvloeden. Dit kan de consistentie en het beheer van stijlen in grote projecten verbeteren.

`Reflectie`

Dit artikel vond ik bijzonder interessant omdat het laat zien hoe CSS zich blijft ontwikkelen om complexere en dynamische stijlen mogelijk te maken zonder afhankelijk te zijn van JavaScript. 


***
