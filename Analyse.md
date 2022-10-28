# Artis

Vond Artis een leuke website om te testen omdat ik hier laatst was. 

## Score lighthouse Audit

<img width="50%" alt="Screenshot 2022-10-24 at 10 04 55" src="https://user-images.githubusercontent.com/62908209/197485102-4c49e7d2-1aa7-4568-a829-90e7ad20ef93.png">

De site heeft volgens lighthouse de volgende toegankelijkheids problemen:

### Namen & labels

* Afbeeldingen hebben geen alt
* Links geen herkenbare namen

### Praktische tips 

* Zoomfunctie is uitgezet.

***

## Uitleg

* Afbeeldingen die geen alt attribute hebben is erg hinderlijk, screenreaders lezen daardoor de afbeelding url op. Deze is vaak lang en staat geen nuttige info in.

* Als links geen herkenbare namen hebben is het lastig zoeken voor de degene die een screenreader gebruikt. De screenreader zal vaak hetzelfde zeggen.

* Slechtzienden die een zoomfunctie gebruiken is het van belang dat dit gebruikt kan worden, zij zijn hier van afhankelijk soms.

## Oplossing

* Bij de afbeeldingen kan heel makkelijk een alt attribute worden toegevoegd, dit kan worden gedaan in de img element.

* Links moeten betere namen krijgen, dit is te verhelpen door deze goede en duidelijke namen te geven.

* Zoomfunctie is essentieel voor slechtzienden, dit stuk code moet weggehaald worden om ervoor te zorgen dat dit wel werkt: user-scalable="no"


***


# Handmatige test

## Keyboard 

Er is geen focus tijdens het tabben op de website, je ziet linksonder dat er dingen worden geselecteerd maar je weet niet welke. Dit is gewoon niet goed. Het is dus totaal niet toegankelijk voor mensen die alleen het toetsenbord kunnen gebruiken, je bent alleen maar aan het tabben zonder dat er iets gebeurd.

Met de pijltjes kan je door de pagina heen verticaal, je kan alleen geen enter gebruiken. Met enter ga je namelijk ook verticaal naar beneden. 

## Screenreaders

De afbeeldingen hebben geen duidelijke alt titles, hierdoor is het erg onduidelijk wat voor afbeeldingen er worden laten zien sommige afbeeldingen hebben helemaal geen alt attribute, dan leest de reader de broncode voor. De links zijn wel duidelijk.

## Interactive element 


Er zijn best veel non-interactive elements, menubalk, mijnartis en zoekbalk zijn erg duidelijk. Alleen in het menu kan je niet zien wat je selecteert. 

## Headings & Landmarks

De site is niet lekker opgebouwd, alles staat in een main element. Er wordt dus geen gebruikt gemaakt van articles. Het is opgebouwd uit een header, main en footer.

Er wordt ook gebruikt gemaakt van h1 en h5, het is dus duidelijk wat belangrijk is en wat zij willen laten zien aan de bezoeker. Maar met een screenreader is moeilijk om door de pagina heen te gaan omdat je eigenlijk alleen een header, main en footer hebt.

## Conclusie

Met een score van 77% is veel te verbeteren op deze site voor toegankelijkheid, iemand die geen muis kan bedienen zal niet door de website heen kunnen. Doordat er geen goede alt attributes zijn is het erg vervelend dat de screenreader hele broncode van de img voor gaat lezen. 

Het is dus in het algemeen lastig om door de website heen te gaan, omdat het niet goed is opgebouwd.


