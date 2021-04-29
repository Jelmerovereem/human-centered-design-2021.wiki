## Wat ga ik testen?
Ik heb nagedacht hoe mijn audioboek website in elkaar moet gaan zitten. Dit heb ik gedaan door middel van een flowchart. Flowcharts zijn heel handig om de flow van je project uit te denken. En zeker als je werkt met audio-user-input!  
<img src="https://user-images.githubusercontent.com/58043913/116534235-902ee600-a8e2-11eb-81e9-85364e337ad9.jpg" width="400">  
[Open foto](https://user-images.githubusercontent.com/58043913/116534235-902ee600-a8e2-11eb-81e9-85364e337ad9.jpg)

Hierna ben ik snel aan de slag gegaan met het bouwen van mijn prototype.  
Ik heb gekeken naar wat de mogelijkheden zijn met audio-user-input. Er zit dus in de browser een [_web speech api_](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition). Hiermee kan je opnemen wat de gebruiker zegt en dit opvangen als tekst.  
Ik heb hier al wel eerder wat mee gedaan, maar ik heb dit eerst even uitgeprobeerd en wat verschillende opties getest zodat het aansloot bij de behoeften van de prototype.  
Nadat ik dit heb getest heb ik uitgeschreven wat de navigatie/website moet vertellen aan Roger en waar hij dan uit kan kiezen:

<details>
<summary>Intro</summary>
<i>Welkom Roger bij AudioBook! Als je de uitleg van AudioBook wilt horen, zeg dan “uitleg” of druk op de enter-toets. Wil je meteen doorgaan naar een boek kiezen? Zeg dan “boek kiezen” of druk op de spatiebalk.</i>
</details>

<details>
<summary>Tutorial</summary>
<i>Je hebt gekozen voor de uitleg van AudioBook. AudioBook is een website met audio boeken. Speciaal voor jou is de navigatie gebasseerd op spraak en toetscombinaties.
De navigatie lijkt erg op een keuzemenu als je met een klantenservice belt. Je krijgt een vraag met mogelijke antwoorden en de bijbehorende toetscombinaties, daarna hoor je een geluidje en kan je je antwoord inspreken. Het kan zijn dat de website niet goed je spraak pakt, in dat geval kan je de toetscombinaties gebruiken. Wil je doorgaan naar een boek kiezen? Zeg dan “boek kiezen” of druk op de enter toets. Wil je de uitleg nog een keer horen? Zeg dan “uitleg” of druk op de spatie balk.
</i>
</details>

<details>
<summary>ChooseBook</summary>
<i>Je kan nu je boek gaan kiezen. Wil je tussen je opgeslagen boeken kijken? Zeg dan “opgeslagen” of klik op enter. Wil je zoeken op categorie? Spreek dan één van de volgende categorieën uit of druk op de het bijbehorende nummertoets van de categorie: 1 actie, 2 sport.</i>
</details>

<details>
<summary>Savedbooks</summary>
<i>Je hebt gekozen voor opgeslagen boeken. Spreek de titel van één van de volgende boeken uit of druk op de bijbehorende nummertoets: 1 De Ooggetuige van Simone van der Vlugt</i>
</details>

<details>
<summary>Books</summary>
<i>Spreek de titel van één van de volgende boeken uit of druk op de bijbehorende nummertoets: 1 De Ooggetuige van Simone van der Vlugt</i>
</details>

<details>
<summary>finishedBook</summary>
<i>Het boek is afgelopen. Bedankt voor het luisteren! Je wordt terug gestuurd naar het boek kiezen.</i>
</details>

Deze teksten heb ik een paar keer verbeterd en veranderd, maar ik heb ze uiteindelijk allemaal zelf opgenomen met mijn eigen stem en als audio bestanden opgeslagen.
Hierbij focus ik op de 2 principes: ["Be inconsistent/innovative"](https://vasilis.nl/nerd/exclusive-design-principles/) & ["Add nonsense"](https://exclusive-design.vasilis.nl/).  
![mic drop](https://media.giphy.com/media/vIZ0U63Ig0uOI/giphy.gif)

**Feedback**  
Zodra de website spreekt wordt het scherm blauw, zodra Roger kan kiezen hoort hij een geluidje en wordt het scherm groen. Als er wat mis gaat wordt het scherm rood. De website geeft ook weer welke optie er is gekozen en/of wat de website heeft opgevangen qua spraak.
Ik heb hier een beetje gekeken naar ["Ignore conventions"](https://exclusive-design.vasilis.nl/), want "normaal" gezien zou je iets subtieler/anders laten zien dat iets aan het opnemen is, maar omdat het voor Roger lastig is om kleine hints of bewegende beelden te zien, heb ik gekozen voor hele achtergrond kleuren die veranderen.  
<img src="https://user-images.githubusercontent.com/58043913/116540660-c2dcdc80-a8ea-11eb-8839-faecd34616e3.png" width="400">
<img src="https://user-images.githubusercontent.com/58043913/116540662-c40e0980-a8ea-11eb-9da5-9f359acb7b34.png" width="400">

Na heel wat gecodeerd te hebben heb ik een protoype neergezet waar hij met spraak en/of toetscombinaties kan door navigeren.

## Welke verwachtingen heb ik?
Ik verwacht dat hij het leuk vind om een natuurlijke/persoonlijke stem te horen en dat hij dit als een positief punt ervaart.  
Ik denk wel dat het niet helemaal goed gaat met de spraak en/of toetscombinaties, want bij vorige testen ging dit beide niet helemaal lekker. Dit kwam waarschijnlijk door SuperNova(screenreader) en doordat de microfoon ook in de meeting aan staat.

## Hoe ging het testen?
Algemeen gezien vond ik deze test erg positief gaan! Roger vond het inderdaad erg leuk om een persoonlijke stem te horen. Dit noemde hij ook specifiek meteen. Roger begreep in het begin niet precies wat hij moest inspreken en er ontstond een beetje verwarring. Alleen dit pakte hij snel weer op. Eerst ving de website zijn stem inderdaad niet goed op. Maar na een refresh en nog een keer proberen ging dat wel weer goed!
Helaas werden de toetscombinaties genegeerd(waarschijnlijk door SuperNova, bij andere testen ging dit ook mis) en werkte dit dus niet.  
De feedback die de website gaf vond hij fijn. De kleuren waren niet te fel en goed te begrijpen.

## Welke conclusies kan ik trekken?
Roger vind het erg leuk als het een persoonlijke/menselijke ervaring heeft. Dit heb ik dus kunnen bereiken.  
Alleen het spreken en toetscombinaties ging niet altijd lekker. Dus het zou fijn zijn als daar nog een back-up functie voor is.  
![options](https://media.giphy.com/media/5t3POlVgm29ZiERRXT/giphy.gif)

## Wat ga ik nu doen?
Ik ga ervoor zorgen dat Roger een extra optie krijgt naast het spreken en de toetscombinaties.
Ik ga ook nog een test moment inplannen omdat in de 2e testweek ik niet getest had. In deze test ga ik dus mijn iteratie testen op die extra optie.