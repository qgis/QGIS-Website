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

ECAMPUS UNIVERSITY skapades som ett nätbaserat universitet och erkändes av MIUR, Italiens ministerium för utbildning, universitet och forskning, genom ett ministerdekret den 30 januari 2006. Syftet var att ge unga, yrkesverksamma, företagare, chefer och aktörer inom näringsliv och kultur tillgång till högre utbildning via en e-lärplattform och därigenom bidra till arbetsmarknaden. Huvudkontoret, även känt som Milan International Campus eller Campus of Novedrate, ligger i IBMs tidigare utbildningscentrum i Novedrate (Como, Italien), i det lugna och grönskande Brianza.

Universitetet har fem virtuella fakulteter för teknik, ekonomi, psykologi, konst och juridik. Historiska kartor och QGIS-projektet: Stadsmuren präglar Cesena. Dess skorpionform skiljer den historiska stadskärnan från de nyare stadsdelarna.

De historiska kartorna beskriver murens utveckling och rivningar. Med QGIS kan jag jämföra olika historiska kartor genom att med georefereringsinsticksmodulen överföra dem till samma referenssystem. Som referens användes Google Satellite och OpenStreetMap via OpenLayers för att föra alla kartor till EPSG:3857 (Web Mercator eller Pseudo-Mercator).

QGIS har varit ett grundläggande verktyg för att bearbeta, analysera och jämföra dessa georefererade kartor med hjälp av vektorlager eller shapefiler, där jag registrerade kartornas alla element, exempelvis vägar, byggnader, parker och trädgårdar, stadsmuren, de gamla befästa tornen och stadsportarna. Jag använde punkt-, linje- och polygonlager och jämförde dem med verktygen för analys, sökning, geobearbetning, geometri och datahantering (figur 1).

<figure>
<img src="../images/italy_cesena1.png" style="width:100.0%" alt="italy_cesena1.png" />
<figcaption>Figur 1: Konceptkarta över QGIS-projektet</figcaption>
</figure>
 
Med dessa verktyg fick jag information om
- Precisionen i Leonardo da Vincis topografiska mätning från 1502, till exempel hur många av mätningens punkter som stämmer (figur 2),
- Hur Cesenamuren utvecklades från romartiden till 1400-talet;
- Rivningarna av Cesenamuren från 1800-talet till början av 1900-talet;
- Stadsmurens formförändringar, exempelvis rivningen av befästa torn och stadsportar
- Cesenas stadsutveckling från 1500-talet till nutid;

<figure>
<img src="../images/italy_cesena2.png" style="width:100.0%" alt="italy_cesena2.png" />
<figcaption>Figur 2: Google Satellite i ett OpenLayers-lager med information från olika lager ovanpå. Den nuvarande stadsmuren visas i svart, Leonardo da Vincis uppmätning av muren i orange, hans mätpunkter i gult och de kvarvarande gamla stadsportarna i rött.</figcaption>
</figure>
 
Det finns många verktyg i QGIS och jag använde några av dem för att skapa:
- Länkar från varje avsnitt i linjelagret för den nuvarande stadsmuren till foton som visar dess aktuella bevarandetillstånd;
- En karta över Cesena på 1800-talet skapad med utskriftskompositören
- En 3D-modell av Cesena med insticksmodulen qgis2threejs (figur 3)

<figure>
<img src="../images/italy_cesena3.png" style="width:100.0%" alt="italy_cesena3.png" />
<figcaption>Figur 3: 3D-modell av den nuvarande stadsmuren och byggnaderna innanför och utanför muren i Cesena. De gamla befästa tornen och stadsportarna är utmärkta.</figcaption>
</figure>
 
## Slutsats
De historiska kartorna är viktiga dokument även om deras precision inte kan jämföras med dagens kartor. De är också tydliga framställningar för personer som saknar sakkunskap om kartografi. QGIS var det enda verktyg som gjorde det möjligt för mig att använda de historiska kartornas numeriska innehåll i en effektiv och meningsfull framställning.
## Bibliografiskt index
De historiska kartorna har hämtats från
- \"Costruzione, alterazione e recupero del centro storico di Cesena\", Ballardini, Cantori, Pezzi, Righetti, Tossani, Bruno Ghigi Editore, 1977
- \"La cinta muraria di Cesena\", Pino Montalti, Edizioni Panini, 1986

De historiska uppgifterna har hämtats från
- \"La cartografia in Italia: nuovi metodi e nuovi strumenti dal Settecento ad Oggi\", Andrea Cantile, IGM Firenze, 2007
- \"Lineamenti di storia della cartografia italiana, volume secondo, dal Seicento al Novecento\" Andrea Cantile, Geoweb, 2013
- \"I rilievi cartografici di Leonardo per Cesena ed Urbino contenuti nel manoscritto \'L\' dell\'Istituto di Francia\", Nando De Toni, G. Barbéra Editore, 1965
- \"La città da guerra\", Amelio Fara, Einaudi, 1993
- \"La cartografia dall\'antichità fino al XVIII secolo\", Carlo Monti, Maggioli Editore, 2011

## Författare
Camilla Fabbri har en kandidatexamen i civil- och miljöteknik. Hon skrev sitt examensarbete om historisk kartografi över stadsmuren i Cesena med hjälp av QGIS. Handledare var Alessandra Borghi, universitetslärare i topografi och teoretisk mekanik på kandidatprogrammet i civil- och miljöteknik vid eCampus University.

{{<content-end >}}
