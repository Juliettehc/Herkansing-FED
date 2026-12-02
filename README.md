# Procesverslag
Markdown is een simpele manier om HTML te schrijven.  
Markdown cheat cheet: [Hulp bij het schrijven van Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).

Nb. De standaardstructuur en de spartaanse opmaak van de README.md zijn helemaal prima. Het gaat om de inhoud van je procesverslag. Besteedt de tijd voor pracht en praal aan je website.

Nb. Door *open* toe te voegen aan een *details* element kun je deze standaard open zetten. Fijn om dat steeds voor de relevante stuk(ken) te doen.





## Jij

<details open>
  <summary>uitwerken voor kick-off werkgroep</summary>

  ### Auteur:
 Juliette Young

  #### Je startniveau:
  Blauwe piste

  #### Je focus:
  Surface plane

  #### Gekozen website:
  https://cabaulifestyle.com/nl 
 
</details>





## Je website

<details open>
  <summary>uitwerken voor kick-off werkgroep</summary>

  ### Je opdracht:
  link naar de website die je gaat namaken óf de naam/omschrijving van je eigen ontwerp

  #### Screenshot(s) van de eerste pagina (small screen): 
  hier de naam van de pagina  
  <img src="readme-images/website-fotos/homepage.PNG" width="375px" alt="omschrijving van de pagina">

  #### Screenshot(s) van de tweede pagina (small screen):
  hier de naam van de pagina  
  <img src="readme-images/website-fotos/bloomclub.PNG" width="375px" alt="omschrijving van de pagina">
 
</details>



## Toegankelijkheidstest 1/2 (week 1)

<details>
  <summary>uitwerken na test in 2<sup>e</sup> werkgroep</summary>

  ### Bevindingen
  Lijst met je bevindingen die in de test naar voren kwamen:


  Samen met Madelief heb ik de originele website van Cabau Lifestyle getest op toegankelijkheid. Hiervoor hebben we VoiceOver op een Mac en de WCAG-checklist gebruikt.


  Tijdens de VoiceOver-test merkten we dat de website niet altijd logisch werd voorgelezen. Sommige links werden als knoppen benoemd en andersom. Ook begon VoiceOver video's op te noemen terwijl we nog niet bij dat gedeelte van de website waren. Daarnaast werden sommige kopjes overgeslagen of niet goed voorgelezen.

  Uit de WCAG-checklist kwamen meerdere aandachtspunten:

  - De website bevat twee H1-koppen.
  - De alternatieve teksten bij afbeeldingen voldeden niet aan de controles.
  - Bij het navigeren met het toetsenbord was de focus niet altijd duidelijk zichtbaar en was de volgorde niet logisch.
  - Video's speelden automatisch af en de mediacontroles werden niet goedgekeurd.
  - Verschillende controles voor knoppen en links werden niet goedgekeurd.

  Er gingen ook dingen goed. De website scoorde goed op de mobiele controles en de gecontroleerde kleurcontrasten.

  ### Verbeterpunten voor mijn website

  Bij het nabouwen van de website wil ik extra letten op een logische HTML-structuur, duidelijke links en knoppen en goede alternatieve teksten bij afbeeldingen. Ook wil ik ervoor zorgen dat de website met het toetsenbord te bedienen is en dat de voorleesvolgorde van VoiceOver logisch is.
  

</details>



## Breakdownschets (week 1)

<details>
  <summary>uitwerken na afloop 3<sup>e</sup> werkgroep</summary>

  ### de home page 1/2: 
  <img src="readme-images/website-fotos/breakdown-home-1.jpg" width="375px" alt="deel 1 van de breakdown home page">

  ### de home page 2/2: 
  <img src="readme-images/website-fotos/breakdown-home-2.jpg" width="375px" alt="deel 2 van de breakdown home page">

  ### de bloomclub page 1/2: 
  <img src="readme-images/website-fotos/breakdown-bloomclub-1.jpg" width="375px" alt="deel 1 van de breakdown bloomclub page">

  ### de bloomclub page 2/2: 
  <img src="readme-images/website-fotos/breakdown-bloomclub-2.jpg" width="375px" alt="deel 2 van de breakdown bloomclub page">

</details>





## Voortgang 1 (week 2)

<details>
  <summary>uitwerken voor 1<sup>e</sup> voortgang</summary>

  ### Stand van zaken
  hier dit ging goed & dit was lastig (neem ook screenshots op van delen van je website en code)


   ### Verbeterpunten homepage (index.html) (Claude)

- De teksten op de knoppen duidelijker gemaakt, bijvoorbeeld 'Vorig product' in plaats van 'Vorige'.

- De favorietknoppen een aria-label gegeven met de naam van het product, zodat iemand met een screenreader ook weet om welk product het gaat.

- De sterrenbeoordelingen uitgeschreven als tekst, zodat ze ook begrijpelijk zijn voor iemand met een screenreader.

- Een aantal onderdelen toegevoegd die ik nog was vergeten.
   


### Verbeterpunten Bloom Club (bloomclub.html) (Claude)

- De teksten op de knoppen duidelijker gemaakt, bijvoorbeeld 'Volgend ledenvoordeel'.

- Beter gelet op dezelfde opbouw van de header en footer op beide pagina's.

### Mijn eigen keuzes en aanpassingen
- Ik heb ervoor gekozen om één videocarrousel na te maken in plaats van twee. Omdat de werking hetzelfde is, wil ik mijn tijd liever besteden aan andere micro-interacties.

- Ik gebruik `<hgroup>` om een kop en de bijbehorende kleine tekst bij elkaar te houden. Dit element kende ik eerst nog niet.

- AI adviseerde mij om `<del>` te gebruiken voor de oude productprijzen. Ik heb dit zelf in twijfel getrokken en AI gecorrigeerd. Het element `<s>` past hier beter, omdat de oude prijs niet meer actueel is en niet uit het document is verwijderd.

### Mijn reflectie

Ik heb vooral geleerd dat ik beter moet nadenken over hoe iemand met een screenreader of spraakbediening mijn website gebruikt. Kleine dingen, zoals de tekst op een knop, kunnen hierin al een verschil maken. Hier had ik zelf nog niet genoeg over nagedacht.

Ook heb ik gemerkt dat AI niet altijd het juiste antwoord geeft. Bij het gebruik van `<del>` kwam ik er zelf achter dat `<s>` beter paste. Ik vind het daarom belangrijk om de feedback van AI kritisch te bekijken en te begrijpen waarom ik bepaalde HTML-elementen gebruik.

Daarnaast heb ik geleerd dat ik beter moet letten op de consistentie tussen mijn twee pagina's.



  ### Agenda voor meeting
  samen met je groepje opstellen

  | student 1      | student 2          | student 3    | student 4        |
  | ---            | ---                | ---          | ---              |
  | dit bespreken  | en dit             | en ik dit    | en dan ik dat    |
  | en dat ook nog | dit als er tijd is | nog een punt | dit wil ik zeker |
  | ...            | ...                | ...          | ...              |


  ### Verslag van meeting
  hier na afloop snel de uitkomsten van de meeting vastleggen

  - punt 1
  - punt 2
  - nog een punt
  - ...

</details>





## Voortgang 2 (week 3)

<details>
  <summary>uitwerken voor 2<sup>e</sup> voortgang</summary>

  ### Stand van zaken
  hier dit ging goed & dit was lastig (neem ook screenshots op van delen van je website en code)


  ### Agenda voor meeting
  samen met je groepje opstellen

  | student 1      | student 2          | student 3    | student 4        |
  | ---            | ---                | ---          | ---              |
  | dit bespreken  | en dit             | en ik dit    | en dan ik dat    |
  | en dat ook nog | dit als er tijd is | nog een punt | dit wil ik zeker |
  | ...            | ...                | ...          | ...              |


  ### Verslag van meeting
  hier na afloop snel de uitkomsten van de meeting vastleggen

  - punt 1
  - punt 2
  - nog een punt
- ...

</details>





## Toegankelijkheidstest 2/2 (week 4)

<details>
  <summary>uitwerken na test in 9<sup>e</sup> werkgroep</summary>

  ### Bevindingen
  Lijst met je bevindingen die in de test naar voren kwamen (geef ook aan wat er verbeterd is):

</details>





## Voortgang 3 (week 4)

<details>
  <summary>uitwerken voor 3<sup>e</sup> voortgang</summary>

  ### Stand van zaken
  hier dit ging goed & dit was lastig (neem ook screenshots op van delen van je website en code)


  ### Agenda voor meeting
  samen met je groepje opstellen

  | student 1      | student 2          | student 3    | student 4        |
  | ---            | ---                | ---          | ---              |
  | dit bespreken  | en dit             | en ik dit    | en dan ik dat    |
  | en dat ook nog | dit als er tijd is | nog een punt | dit wil ik zeker |
  | ...            | ...                | ...          | ...              |


  ### Verslag van meeting
  hier na afloop snel de uitkomsten van de meeting vastleggen

  - punt 1
  - punt 2
  - nog een punt
  - ...

</details>





## Eindgesprek (week 5)

<details>
  <summary>uitwerken voor eindgesprek</summary>

  ### Je uitkomst - karakteristiek screenshots:
  <img src="readme-images/dummy-plaatje.jpg" width="375px" alt="uitomst opdracht 1">


  ### Dit ging goed/Heb ik geleerd: 
  Korte omschrijving met plaatjes

  <img src="readme-images/dummy-plaatje.jpg" width="375px" alt="top">


  ### Dit was lastig/Is niet gelukt:
  Korte omschrijving met plaatjes

  <img src="readme-images/dummy-plaatje.jpg" width="375px" alt="bummer">
</details>





## Bronnenlijst

<details open>
  <summary>continu bijhouden terwijl je werkt</summary>

  Nb. Wees specifiek ('css-tricks' als bron is bijv. niet specifiek genoeg). 
  Nb. ChatGpT en andere AI horen er ook bij.
  Nb. Vermeld de bronnen ook in je code.

  1. bron 1
  2. Claude (AI) – Gevraagd om de HTML van mijn homepage (index.html) en Bloom Club-pagina (bloomclub.html) te controleren op semantiek en toegankelijkheid, feedback te geven en de verbeterpunten overzichtelijk op een rijtje te zetten.
  3. https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/hgroup 
  4. Google – Zoekopdracht: 'Welke code in HTML gebruiken voor oude prijzen?'. Gebruikt om te achterhalen waarom `<s>` beter past dan `<del>` bij oude productprijzen.

</details>