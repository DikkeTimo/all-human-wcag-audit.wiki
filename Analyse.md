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

* Afbeeldingen die geen alt attribute hebben is erg hinderlijk, screenreaders lezen daardoor de afbeelding code op. Deze is vaak lang en staat geen nuttige info in.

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

De afbeeldingen hebben geen duidelijke alt tittles, hierdoor is het erg onduidelijk wat voor afbeeldingen er worden laten zien sommige afbeeldingen hebben helemaal geen alt attribute, dan leest de reader de broncode voor. De links zijn wel duidelijk.

## Interactive element 

Voor de screenreader is het duidelijk als je over een link of buttons gaat dat deze clickable zijn. Hiermee weet de gebruiker dat je hier op kan klikken en doorgestuurd wordt naar een andere pagina.

## Headings & Landmarks


