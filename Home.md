# OPGAVE KLOOSTER

> Ontwerp op basis van onderstaande tekst een aantal klassen die met elkaar samenwerken om een paterorde te modelleren van paters die bidden, nadenken en elkaar inspireren. We helpen je een handje, door dingen die zeker een klasse moeten worden met Hoofdletter te spellen. State variables en methods herken je doordat ze in _cursief_ staan. Methods worden bovendien van haakjes() voorzien.

> Je kunt steeds de werking testen van de klassen die je reeds hebt, door in Program rechtstreeks objecten van je gemaakte klassen aan te maken met de new operator, door er methods op uit te voeren, en door ze af te beelden via de toString() method.

> Later kun je hiermee een Windows-GUI ontwerpen die als game interface fungeert van een simulator van een paterorde waar gedachten circuleren.

## Beschrijving van het te modelleren systeem

We proberen te bestuderen hoe _Gedachte_'s ontstaan, veranderen en zich verspreiden in een groep Pater's, door deze als klassen te modelleren. Daarna kunnen we met deze klassen als bouwstenen bijvoorbeeld een game bouwen om een paterorde en de evolutie van hun _Gedachte_'s te simuleren.

Een Pater heeft een _naam_, een _Persoonlijkheid_ en een aantal _Gedachte_'s (maximum 20) in zijn hoofd.

Zijn _Persoonlijkheid_ is iets dat we met twee getallen van 0 tot 99 voorstellen. Enerzijds _goedheid_: 0 = pure evil, 99 = absolutely good. Anderzijds _creativiteit_: 0 = lawful, 99 = chaotic. Dit mogen gerust ints zijn. Waarden 0 t/m 33 stellen op de ene as "evil" en op de andere as "lawful" voor. 34 t/m 66 stellen op beide assen "neutral" voor. 67 t/m 99 stellen "good" resp. "chaotic" voor. De _toString()_ method moet iets als "chaotic good" of "lawful evil" kunnen afbeelden aan de hand van beide opgeslagen Persoonlijkheid-waarden.

> Merk op dat evil niet betekent dat de Pater _Gedachten_ van criminele aard heeft. Wel zal hij _Gedachten_ op een meer egoistische manier interpreteren, en de good pater zal eerder een altruistische invalshoek hanteren. Maar de gedachte "gij zult niet doden" zal ook door een evil _Persoonlijkheid_ uit eigenbelang geëerbiedigd worden.

> Een _Gedachte_ is iets dat in het hoofd van een Pater zit. Een Gedachte slaat altijd op een _concept_, zoals manier van omgaan met elkaar, wraak, welke daden slecht of goed zijn, ... We stellen een concept gewoon voor als een getal, van 1 tot en met 9 (er zijn dus 9 mogelijke concepten). Bijvoorbeeld: concept 1 zou kunnen zijn "hoe sta ik tegenover wraak?", concept 2 kan zijn "wanneer gaat een ouder zijn kind straffen?", ...

> Tevens heeft de Pater een bepaalde mening over dat _concept_. De Gedachte in het hoofd van een Pater stelt die mening eveneens voor in de vorm van een _Persoonlijkheid_, net zoals de Pater zelf ook al algemeen een _Persoonlijkheid_ (good, evil, lawful, chaotic) heeft. Je kunt de _Persoonlijkheid_-klasse dus herbruiken in _Gedachte_.

> Dit betekent dat een _Gedachte_ in het hoofd van de Pater in conflict kan zijn met zijn _Persoonlijkheid_. Het zou kunnen dat die erg vergevingsgezind is (lawful good _Persoonlijkheid_), maar wel omtrent het concept "wraak" de mening heeft dat je soms wraak mag nemen als je onrecht aangedaan is (wat eigenlijk eerder chaotic neutral is). Of een chaotische Pater zou zijn kind normaal misschien speelser straffen en een good Pater zou zijn kind misschien ook al eens belonen wanneer het iets goeds doet, maar het kan best zijn dat hij hierover toch een andere mening heeft, doordat de _Gedachte_ een _Persoonlijkheid_ heeft die verschilt van de algemene _Persoonlijkheid_ van de Pater.

Nu we het gehad hebben over de Pater en wat er in zijn hoofd omgaat, kunnen we ons misschien de vraag stellen waar die _Gedachte_'s vandaan komen. Een _Gedachte_ ontstaat in het hoofd van de Pater en komt erbij bovenop de reeds aanwezige gedachten door te _bid()_'en. Wanneer we nu (bv vanuit Program) een Pater die we gemaakt hebben laten _bid()_'en, dan zal die eerst aan de _Inspiratie_ vragen: _inspireerMij()_ - dat bepaalt over welk concept het _Gedacht_ dat in de Pater opkomt zal gaan. Het alzo ontstane _Gedacht_ neemt als _Persoonlijkheid_ de _Persoonlijkheid_ van de _bid()_'ende Pater over.

Wat is nu die _Inspiratie_? Dit is iets abstracts; er bestaat er maar 1 van en je Program moet het gewoon aanmaken met behulp van de new constructor, helemaal bij de start. Wanneer je je door _Inspiratie_ laat inspireren (_inspireerMij()_), zal die simpelweg elke keer een ander conceptnummer (van 1 tot en met 9) returnen; de eerste oproep 1, de volgende 2 enzovoort, en na 9 terug 1.

Elke Pater heeft _Inspiratie_ nodig want anders kan hij niet bidden, want de _Inspiratie_ verschaft hem een concept voor de nieuwe _Gedachte_ die na het bidden in zijn hoofd bijgekomen is. ~~De constructor van Pater verwacht dus een instantie van _Inspiratie_ te ontvangen zodat de Pater die kan bijhouden en gebruiken wanneer nodig.~~

Nu je terug bezig bent met constructors voor Pater: elke constructor hoort een _naam_ te ontvangen zodat we geen Paters kunnen aanmaken die geen naam hebben. Zorg dat er een constructor is die een _Persoonlijkheid_-object ontvangt, maar ook een zonder. In dat geval wordt de _Persoonlijkheid_ random toegekend. Maak het jezelf gemakkelijk door dit over te laten aan de constructor van de _Persoonlijkheid_-klasse: ~~de lege constructor~~ maakt gewoon een _Persoonlijkheid_ met random values voor _goedheid_ (good-evil) en _creativiteit_ (lawful-chaotic).

De Pater zal zijn Gedachte's ook willen verspreiden door te _spreek()_'en. Bij het spreken ontstaat Woord. Het Woord is de verklanking van zijn _Gedachte_'s. Je kunt een _Gedachte_ dus _verwoord()_'en. Welke _Gedachte_ gaat hij uitkiezen om uit te spreken? Neem gewoon elke keer hij spreekt de volgende, en begin opnieuw bij de eerste _Gedachte_ als je voorbij het huidige aantal _Gedachten_ zit. ~~Indien de Pater geen _Gedachten_ in zijn hoofd heeft, dan wordt een Exception gethrowd: Pater heeft niets te zeggen.~~

In feite houdt Woord gewoon dezelfde info bij die nodig is om een _Gedacht_ op te slaan, maar daarnaast ook een waarde _begeestering_. In feite is dit gewoon nog een _Persoonlijkheid_-object, waar je een kopie van de _Persoonlijkheid_ van de Pater opslaat op het moment dat hij sprak. Maw: de _Persoonlijkheid_ van de Pater schijnt door in zijn Woord'en, zelfs als die qua opvatting iets totaal anders zeggen (vergelijk het met iets vertellen zonder overtuiging). _verwoord()_ verwacht dus die _Persoonlijkheid_ te ontvangen als parameter om die als waarde voor _begeestering_ te nemen.

Een Pater kan ook _luister()_'en naar Woord. In dat geval wordt - via een gepaste constructor voor _Gedachte_ - een _Gedachte_ gemaakt die aan het lijstje _Gedachte_'s in zijn hoofd toegevoegd wordt. De _Persoonlijkheid_ van de _Gedachte_ wordt niet klakkeloos overgenomen. Het gemiddelde wordt genomen van de scores (_goedheid_, _creativiteit_) van de 3: de _Gedachte_, de _begeestering_ en de _Persoonlijkheid_ van de _luister()_'ende pater.

~~Het gevaar bestaat dat, door te veel bidden en luisteren, het hoofd van de Pater op den duur vol zit. Dan zal hij een Exception throwen: hoofd zit vol.~~

Om dit te vermijden moet hij af en toe nadenken - _denkNa()_. Dan zal hij de _Gedachten_ in zijn hoofd op orde zetten. Alle _Gedachten_ die op hetzelfde _concept_ slaan moeten 1 _Gedacht_ worden. Dit kan op 3 manieren. Ofwel wordt de _Gedachte_ behouden waarvan de _goedheid_-score meest aansluit bij de _Persoonlijkheid_ van de Pater. Ofwel deze waar de _creativiteit_ het meest overeen komt. Ofwel krijgt het nieuw _Gedacht_ als _Persoonlijkheid_ het gemiddelde van alle waardes voor goedheid resp. _creativiteit_. Welke van die drie manieren gebruik je? Neem elke keer een andere, niet random maar eerst manier 1, volgende keer manier 2, volgende keer manier 3, dan weer manier 1 enzovoort.

Nadenken heeft nog een ander effect. De _Persoonlijkheid_ van de Pater zal evolueren in de richting van de _Gedachten_ die in zijn hoofd zitten. Elke keer dat nagedacht wordt moet, na ordenen van de _Gedachten_, de _Persoonlijkheid_ opgeschoven worden met een tiende van het verschil tussen zijn waarde en de gemiddelde waarde van de Gedachten in zijn hoofd.

### Hints

* Indien een nieuw Gedacht (door te bidden of luisteren) leidt tot een vol hoofd in een method van de Pater, probeer hem dan eerst te laten nadenken; zit het nog steeds te vol, ~~throw dan pas een Exception~~
* Gemiddelde berekenen van _Persoonlijkheid_ van de Pater, _Persoonlijkheid_ van het _Gedacht_ en _begeestering_ (ook een Persoonlijkheid-object): implementeer dit als een method genaamd _combineer()_ die 2 parameters van het type Persoonlijkheid verwacht (nl _begeestering_ en _Persoonlijkheid_ van de oorspronkelijke Gedachte)
* Nadenken implementeren: steek eerst de huidige _Gedachtes_ in een andere variabele, en maak een nieuwe lijst _Gedachtes_ aan die aanvankelijk leeg is. Loop over elk mogelijk _concept_, en per _concept_ over alle _Gedachtes_ over dat _concept_. Hou per _concept_ 1 _Gedacht_ over (op 1 van de 3 manieren, de eerste keer manier 1, volgende keer dat hij nadenkt manier 2, dan manier 3, dan terug 1 enz.)
* Een private method _voegGedachtToe()_ in Pater zal van pas komen
* Maak een method _veranderPersoonlijkheid()_ die je op het einde van _denkNa()_ oproept
* Laat elke method - bidden, spreken, luisteren, nadenken - output genereren met ~~Console.WriteLine()~~
* Zorg dat elke klasse mooi als string uitgebeeld kan worden dmv de _toString()_ method (behalve Inspiratie).
* Na genoeg nadenken en _Gedachten_ uitwisselen zal je zien dat de _Persoonlijkheid_ van de Paters soms evolueert