---
HasBanner: false
archived: true
date: 2014-05-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/india_pune1.png
title: Priprema karte za rad bez mreže iz WMS-a pomoću Python konzole (preuzimanje
  pločica)
type: case-study

---
{{<content-start >}}
# Priprema karte za rad bez mreže iz WMS-a pomoću Python konzole (preuzimanje pločica)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. maj 2014.</span>
</p>

Ova studija objašnjava pripremu karata za rad bez mreže iz WMS/WFS-a ili bilo koje karte učitane u prikaz QGIS-a, preuzimanjem pločica pomoću skripte u Python konzoli. Skripta takođe pravi mozaik svih pločica za dalju upotrebu.

Pristup rasterskim i vektorskim kartama preko servisa Web Mapping Service (WMS) veoma je uobičajen i efikasan. Prednosti su bezbednost i centralizovani, prilagodljivi stilovi karata. Primeri su Google Maps, Yahoo, Bing, MODIS, Landsat i karte NASA-e i indijskog NRSC-a. Ograničenje WMS-a jeste rad preko interneta ili intraneta. Veza nije uvek dostupna, naročito tokom terenskih istraživanja. WMS je i sporiji od lokalnih formata slike poput GeoTIFF-a, jpg-a ili img-a.
## Korišćenje QGIS-a
QGIS nudi alat za povezivanje sa bilo kojim WMS servisom. Veza se zasniva na jednostavnom URL-u, a po povezivanju karta se vidi u prikazu QGIS-a. Ako vidljivi obuhvat sačuvamo kao jpg (Datoteka \> Sačuvaj kao sliku), nastaje i world datoteka sa geografskim koordinatama područja. Na primer, sample.jpg je karta, a sample.jpgw sadrži koordinate. To znači da je preuzeta slika georeferencirana. Pločice možemo ručno preuzeti u mrežnom rasporedu i kasnije koristiti bez mreže. Ručno preuzimanje izvodljivo je za malo područje ili kada su dovoljne slike niske rezolucije.

<figure>
<img src="../images/india_pune1.png" class="align-left" alt="india_pune1.png" />
<figcaption>QGIS sa WMS pločicama</figcaption>
</figure>

## Python конзола
Kratka skripta napisana je u Python konzoli uz pomoć zvaničnog priručnika PyQGIS Developer Cookbook. U osnovi se sastoji od četiri komponente:
1. Koordinate X,Y (gore levo i dole desno) prve pločice
2. Veličina pločice za preuzimanje (npr. 0,001 × 0,001 stepeni)
3. Broj pločica za preuzimanje (izračunat prema ukupnom obuhvatu karte i veličini pločice)
4. Izlazna fascikla za čuvanje pločica i datoteka

Skripta koristi dve jednostavne for petlje koje određuju obuhvat karte u QGIS-u i prolaze kroz redove i kolone. Nakon postavljanja obuhvata karta se učitava. Pre čuvanja u jpg u korisničkoj fascikli uvedena je pauza od tri sekunde, u zavisnosti od internet veze. Nakon izvršavanja sve pločice iz fascikle mogu se neposredno učitati u QGIS ili spojiti u mozaik putem Raster \> Razno \> Spoji ili Napravi virtuelni raster (katalog). Oba alata prave mozaik, ali Spoji stvara sliku nezavisnu od pločica, dok virtuelni raster povezuje pojedinačne pločice, pa one moraju ostati dostupne.

<figure>
<img src="../images/india_pune2.png" class="align-left" alt="india_pune2.png" />
<figcaption>Python skripta i fascikla u kojoj se čuvaju pločice</figcaption>
</figure>

Ograničenje metode je što se promene karte na serveru ne odražavaju na preuzetu kartu. Korisnik tada mora ponoviti postupak i napraviti novu kartu za rad bez mreže. Drugo ograničenje je format slike, koji se ne može neposredno koristiti za tematsko kartiranje ili klasifikaciju snimaka. Uz dodatni trud neke karte korišćenja zemljišta mogu se pretvoriti u vektore uz određeni gubitak podataka.
## Намена
Dobijeni mozaik je samo slika, čak i kada je preuzet sa tematske karte sa 7–8 boja. Naprednim alatima, poput reklasifikacije i slaganja slojeva ili kanala, raster se može pretvoriti u poligonski vektor. WMS podržava zahteve poput getcapabilities, getmap i getfeatureinfo. Zahtevom getgeatureinfo mogu se dobiti atributi svakog poligona. Skripta se može pretvoriti u dodatak kako bi je koristili i ljudi bez znanja skriptovanja.
## Zaključak
Ova iskustva pokazuju da QGIS omogućava i veoma naprednu upotrebu. Uz osnovne programerske veštine može se napisati mala skripta ili dodatak za kvalitetniji rad i uštedu vremena. Pristup repozitorijumu dodataka iz celog sveta jedna je od najboljih osobina QGIS-a. PyQGIS Developer Cookbook odličan je izvor za skriptovanje, a rasterska obrada sada je mnogo lakša uz GDAL alate.
## Autori
Članak je u maju 2014. pripremio Prashant Kadgi iz Pune u Indiji, konsultant u GIS APP Consultancy Services. Od 2009. koristi GIS i daljinsku detekciju u upravljanju prirodnim resursima, šumarstvu, elektronskoj upravi i razvoju softvera u različitim delovima Indije i sveta.
- Kontakt: <kadgiprashant@gmail.com>
- Veb-sajt www.gisappco.com (u izradi)

{{<content-end >}}
