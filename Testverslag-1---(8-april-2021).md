## Het samenkomen
We gingen eerst kennismaken met Roger. Na deze kennismaking kon ik een goede [user scenario](https://github.com/Jelmerovereem/human-centered-design-2021/wiki/User-scenario) opstellen.

## Wat ga ik testen?
We hadden eerst nog geen kennis gemaakt met Roger, waardoor het lastig te peilen was wat goed was om Roger voor te leggen. Gelukkig stonden er in de opdracht van dit vak een paar uitgangspunten:

<details>
<summary>Hoe werkt een grafiek als je hem niet kunt zien?</summary>
<p>Een goede grafiek kan in één oogopslag een verhaal vertellen. Maar hoe vertel je dat verhaal als er geen oogopslag is?
</details>

<details>
<summary>Hoe werkt een tabel met data als je hem niet kunt zien?</summary>
<p>Voor Roger bevatten tabellen belangrijke informatie. Hij moet ze kunnen begrijpen. Een HTML-tabel is theoretisch toegankelijk te maken door de juiste attributen op te zetten. Maar hoe je een ingewikkelde tabel goed en liefst ook prettig bruikbaar maakt, dat is nog niet bekend.
</details>

<details>
<summary>Onzichtbare datavisualisatie</summary>
<p>Sommigen van jullie hebben hiervoor gewerkt aan datavisualisaties. Prachtige produkten zijn daar uitgekomen. Maar hoe zouden die interactieve datavisualisaties werken en er uitzien als de doelgroep alleen bestond uit Roger Ravelli?
</details>

Ookal lijken 3 opties best op elkaar, ik heb gekozen voor de 1e optie, wat kan je doen met een grafiek als je die niet echt kan zien? Hoe behaal je hetzelfde effect?  
Omdat Roger slechtziend is, was een, voor de hand liggend, idee om te werken met spraak/geluid.  
Dus ik ging kijken naar hoe je accessible grafieken kan maken.  
Om grafieken te maken werk je al snel met bepaalde libraries zoals [d3.js](https://d3js.org/) en [chart.js](https://www.chartjs.org/).
Helaas worden grafieken gemaakt met of `<svg>` of `<canvas>`, deze elementen zijn niet echt toegankelijk.

Gelukkig heb ik al wel wat ervaring met deze libraries, dus 2 grafieken neerzetten ging best snel:  
<img src="https://user-images.githubusercontent.com/58043913/116529949-c453d800-a8dd-11eb-837c-7368f38ee8f9.png" width="500">  
De bovenste grafiek is gemaakt met chart.js en de onderste met d3.js, ik merkte al meteen met inzoomen dat de grafiek van d3.js veel beter meeschaald, waardoor die al meteen meer toegankelijk is.
Om een grafiek toegankelijk te maken voor screenreaders is het goed om een tabel-variant te maken van de grafiek, dan kan de screenreader die tabel oplezen, daardoor staat er ook een tabel bij mijn test.

## Welke verwachtingen heb ik?
Ik verwacht dat de grafiek voor Roger in het algemeen wel opvalt, maar het lastig wordt om de labels en waarden af te lezen. Hierbij zou de screenreader van pas komen om de tabel-variant voor te lezen. Dan heeft Roger een idee welke steden een grotere populatie hebben dan andere steden. Omdat ik verwacht dat hij de grafiek in het algemeen wel redelijk kan zien, kan hij de verhoudingen tussen deze steden wel opvatten.

## Hoe ging het testen?
Tijdens het testen had Roger verteld dat dark-modus erg fijn vond, daarom heb ik snel voordat ik aan de beurt was dark-modus toegevoegd. De "Ignore situation" van de [exclusive design principles](https://vasilis.nl/nerd/exclusive-design-principles/) komt hiernaar voren. Dit vond hij erg fijn! Dat viel hem meteen op en zei dat dit fijn voor zijn ogen was. Mijn verwachtingen klopte voor 50%, hij kon de grafiek redelijk goed opvatten door de kleuren en de grootte. Alleen de screenreader las niet helemaal goed de tabel op, waardoor het lastig was om de grafiek echt goed te begrijpen.  
![read small letters](https://media.giphy.com/media/HTCafkojTcKU8/giphy.gif)

## Welke conclusies kan ik trekken?
De conclusie die ik kon trekken is dat een screenreader heel lastig is om voor te ontwerpen. We kwamen tijdens het testen veel obstacels tegen omtrend de screenreader. Als ik hiermee verder wil gaan moet ik dat echt beter gaan uitzoeken.

## Wat ga ik nu doen?
Roger vertelde dat hij arbeidsongeschikt was verklaard en dus niet meer werkte met data & grafieken etc. Hierdoor kwam ik een beetje in de knoop qua concept. Ik wil graag iets testen en maken waar Roger wat aan kan gaan hebben. Dus ik ging hierop brainstormen en nadenken om te kijken wat ik nu kon gaan doen qua concept.