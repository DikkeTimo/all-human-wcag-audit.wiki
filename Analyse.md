# Artis

Vond Artis een leuke website om te testen omdat ik hier laatst was. 

## Score lighthouse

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