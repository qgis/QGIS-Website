---
HasBanner: false
archived: true
date: 2013-01-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/italy_turin1.jpg
title: Istraživački institut za geohidrološku zaštitu u Torinu — upravljanje arhivom
  avionskih snimaka
type: case-study

---
{{<content-start >}}
# Istraživački institut za geohidrološku zaštitu u Torinu — upravljanje arhivom avionskih snimaka
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. januar 2013.</span>
</p>

Istraživački institut za geohidrološku zaštitu u Torinu (IRPI), član italijanskog Nacionalnog istraživačkog saveta (CNR), počeo je rad 1970. Njegova stručnost obuhvata različite oblasti, poput proučavanja geoloških i hidrogeoloških osobina sistema Alpi–reka Po u severnoj Italiji i praćenja, predviđanja i sprečavanja prirodnih katastrofa. Koristi multidisciplinarni pristup koji uključuje geonauke, inženjerstvo i geomatiku.

Za sveobuhvatna istraživanja i studije, uz terensko izviđanje, modeliranje i analizu istorijskih zapisa, koriste se avionski snimci. Njihova upotreba varira od jednostavne vizuelne analize do složene obrade poput stereorestitucije i segmentacije slike.

Institut u arhivi čuva oko 170.000 novijih i istorijskih snimaka, od kojih najstariji potiču iz 1920-ih (slika 1). Oni prikazuju sliv reke Po ili njegove delove u različitim godinama. Neki pokrivaju i druge slivove severne Italije. Arhiva sadrži i planove letova za navedene snimke (slika 1).

<figure>
<img src="../images/italy_turin1.jpg" class="align-left" alt="italy_turin1.jpg" />
<figcaption>Avionski snimak iz 1929. (levo) i plan leta iz 1954. (desno).</figcaption>
</figure>

## Upravljanje arhivom
Za upravljanje tolikom količinom podataka usvojen je GIS pristup. Najpre je svaki plan leta sa obuhvatima snimaka skeniran, georeferenciran i digitalizovan u shapefile format. Zatim su snimci skenirani na 600 dpi, a datoteke imenovane šifrom koja sadrži list karte, godinu snimanja, broj niza, serijski broj snimka i oznaku vlasništva (IRPI ili spoljašnje).

Svaki obuhvat u digitalizovanom planu leta dobio je navedene šifre u atributima radi povezivanja shapefile datoteke sa skeniranim snimcima pomoću dodatka eVis (Horning i dr., 2009) i obezbeđivanja jednostavnog interfejsa za pretragu i pregled (slika 2). Šifre snimaka sačuvane su u atributskoj tabeli, a kalkulatorom polja napravljeno je polje „Link” sa putanjama do datoteka snimaka.

<figure>
<img src="../images/italy_turin2.jpg" class="align-left" alt="italy_turin2.jpg" />
<figcaption>Prikaz avionskog snimka (dodatak eVis)</figcaption>
</figure>

Zbog velike količine pretraživih podataka razvijen je interfejs za geografsku pretragu. Pomoću grafičkog modelara u dodatku Processing, ranije SEXTANTE, napravljen je alat sa obrascima izbora i poljima za unos. Korisnik bira jedan od tri sloja (upravne granice, listove karata ili reke), upitom u tabeli pronalazi objekat i njime prostorno pretražuje digitalizovani plan leta kako bi odabrao obuhvate snimaka koji ga seku (slika 3). Potom može istaći izabrane snimke, prikazati ih prethodno opisanim alatom ili preko naziva i putanja izdvojiti datoteke za dalju obradu.

<figure>
<img src="../images/italy_turin3.jpg" class="align-left" alt="italy_turin3.jpg" />
<figcaption>Šema grafičkog modelara u alatu za izbor (u pozadini: ljubičasti poligoni — listovi karata; označeni narandžasti poligoni — obuhvati snimaka; smeđi poligoni — upravne granice opština)</figcaption>
</figure>

Zbirka avionskih snimaka veoma je značajna i za istraživače (npr. Godone i dr., 2014) i za stručnu praksu (slika 4). Zahvaljujući opisanim postupcima i alatima sada je potpuno dostupna, a od 2009. snimci su korišćeni u brojnim unutrašnjim i spoljašnjim projektima instituta. Mogućnosti i dodaci QGIS-a omogućili su razvoj alata i postupaka za unapređenje upravljanja arhivom i njenog korišćenja.

<figure>
<img src="../images/italy_turin4.jpg" class="align-left" alt="italy_turin4.jpg" />
<figcaption>Kružni dijagram oblasti primene avionskih snimaka u 2013.</figcaption>
</figure>

## Референце
- Godone D., Garbarino M., Sibona E., Garnero G., Godone F. (2014) "Progressive fragmentation of a traditional Mediterranean landscape by hazelnut plantations: The impact of CAP over time in the Langhe region (NW Italy)", Land use policy, ISSN: 0264-8377
- Horning N., Koy K., Ersts P. (2009) "eVis (v1.1.0) User\'s Guide. American Museum of Natural History, Center for Biodiversity and Conservation" Available from <http://biodiversityinformatics.amnh.org/>

## Везе
- Veb-sajt arhive avionskih snimaka: <http://www.irpi.to.cnr.it/index_en.php?page=aerofototeca_en>

## Autori
<figure>
<img src="../images/italy_turinaut1.jpg" class="align-left" height="120" alt="italy_turinaut1.jpg" />
<figcaption>Danilo Godone</figcaption>
</figure>

Danilo Godone je stipendista na postdoktorskim studijama Univerziteta u Torinu i proučava doprinos geomatike praćenju klizišta, glečera i prirodnih katastrofa uopšte. Član je centra NATRISK za istraživanje prirodnih rizika u planinskim i brdskim područjima na istom univerzitetu. Radi i kao samostalni konsultant u ovim oblastima.

<figure>
<img src="../images/italy_turinaut2.jpg" class="align-left" width="120" alt="italy_turinaut2.jpg" />
<figcaption>Franco Godone</figcaption>
</figure>

Franco Godone je specijalizovani tehničar u Istraživačkom institutu za geohidrološku zaštitu u Torinu (IRPI-CNR) od 1972. Bavi se topografskim i aerofotogrametrijskim snimanjem i analizom podataka u alpskim područjima.

{{<content-end >}}
