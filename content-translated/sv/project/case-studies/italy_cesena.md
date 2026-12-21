---
HasBanner: false
archived: true
date: 2015-10-30
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/italy_cesena1.png
title: QGIS för att beskriva stadsmuren i Cesena
type: case-study

---
{{<content-start >}}
# QGIS beskriver stadsmuren i Cesena
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>30 oktober 2015</span>
</p>

ECAMPUS UNIVERSITY grundades som ett nätuniversitet och erkändes av MIUR, Italiens ministerium för utbildning, universitet och forskning, genom ett ministerdekret den 30 januari 2006. Syftet var att ge unga, yrkesverksamma, företagare, chefer och aktörer inom näringsliv och kultur tillgång till universitetsutbildning via en plattform för nätbaserat lärande och därigenom bidra till arbetsmarknaden. Huvudkontoret, även kallat Milan International Campus eller Campus of Novedrate, ligger i IBMs tidigare utbildningscentrum i Novedrate (Como, Italien), i den lugna och grönskande Brianza-regionen.

Universitetet har fem nätbaserade fakulteter för teknik, ekonomi, psykologi, konst och juridik. **De historiska kartorna och QGIS-projektet** Stadsmuren präglar Cesena. Dess skorpionform skiljer den historiska stadskärnan från det nyare området.

De historiska kartorna beskriver murens utveckling och rivningar. I QGIS kan jag jämföra kartorna eftersom insticksmodulen för georeferering gör det möjligt att föra över dem till samma referenssystem. Som referens använde jag kartlagren Google Satellite och OpenStreetMap för att föra alla historiska kartor till referenssystemet EPSG:3857 (Web Mercator eller Pseudo-Mercator).

QGIS var ett grundläggande verktyg för att bearbeta, analysera och jämföra de georefererade kartorna med vektorlager eller shape-filer. I dem lagrade jag kartornas olika element, såsom vägar, byggnader, parker, trädgårdar, stadsmuren, de gamla befästa tornen och stadsportarna. Jag använde punkt-, linje- och polygonlager och jämförde dem med verktygen för analys, sökning, geobearbetning, geometri och datahantering (figur 1).

<figure>
<img src="../images/italy_cesena1.png" style="width:100.0%" alt="italy_cesena1.png" />
<figcaption>Figur 1: Konceptkarta över QGIS-projektet</figcaption>
</figure>
 
Med dessa verktyg fick jag information om:
- Precisionen i Leonardo da Vincis topografiska mätning från 1502, till exempel hur många av mätningens punkter som stämmer (figur 2),
- Hur Cesenamuren utvecklades från romartiden till 1400-talet;
- Rivningarna av Cesenamuren från 1800-talet till början av 1900-talet;
- Stadsmurens förändrade form, till exempel rivningen av dess gamla befästa torn och stadsportar;
- Cesenas stadsutveckling från 1500-talet till nutid;

<figure>
<img src="../images/italy_cesena2.png" style="width:100.0%" alt="italy_cesena2.png" />
<figcaption>Figur 2: Google Satellite i ett OpenLayers-lager med information från olika lager ovanpå. Den nuvarande stadsmuren visas i svart, Leonardo da Vincis uppmätning av muren i orange, hans mätpunkter i gult och de kvarvarande gamla stadsportarna i rött.</figcaption>
</figure>
 
Det finns många verktyg i QGIS och jag använde några av dem för att skapa:
- Länkar från varje avsnitt i linjelagret för den nuvarande stadsmuren till foton som visar dess aktuella bevarandetillstånd;
- En karta över Cesena på 1800-talet med utskriftslayouten;
- En 3D-modell av Cesena med insticksmodulen qgis2threejs (figur 3);

<figure>
<img src="../images/italy_cesena3.png" style="width:100.0%" alt="italy_cesena3.png" />
<figcaption>Figur 3: 3D-modell av den nuvarande stadsmuren och byggnaderna innanför och utanför muren i Cesena. De gamla befästa tornen och stadsportarna är utmärkta.</figcaption>
</figure>
 
## Slutsats
Historiska kartor är viktiga dokument även om deras precision inte kan jämföras med dagens kartor. De förmedlar mycket också till personer utan kunskap om kartografi. QGIS var det enda verktyget som lät mig använda kartornas numeriska innehåll för en tydlig och meningsfull presentation.
## Bibliografiskt index
De historiska kartorna hämtades från:
- \"Costruzione, alterazione e recupero del centro storico di Cesena\", Ballardini, Cantori, Pezzi, Righetti, Tossani, Bruno Ghigi Editore, 1977
- \"La cinta muraria di Cesena\", Pino Montalti, Edizioni Panini, 1986

De historiska uppgifterna hämtades från:
- \"La cartografia in Italia: nuovi metodi e nuovi strumenti dal Settecento ad Oggi\", Andrea Cantile, IGM Firenze, 2007
- \"Lineamenti di storia della cartografia italiana, volume secondo, dal Seicento al Novecento\" Andrea Cantile, Geoweb, 2013
- \"I rilievi cartografici di Leonardo per Cesena ed Urbino contenuti nel manoscritto \'L\' dell\'Istituto di Francia\", Nando De Toni, G. Barbéra Editore, 1965
- \"La città da guerra\", Amelio Fara, Einaudi, 1993
- \"La cartografia dall\'antichità fino al XVIII secolo\", Carlo Monti, Maggioli Editore, 2011

## Skapare
Camilla Fabbri har en kandidatexamen i civil- och miljöteknik. Hon skrev sitt examensarbete om historisk kartografi över stadsmuren i Cesena med hjälp av QGIS. Handledare var Alessandra Borghi, universitetslärare i topografi och teoretisk mekanik på kandidatprogrammet i civil- och miljöteknik vid eCampus University.

{{<content-end >}}
