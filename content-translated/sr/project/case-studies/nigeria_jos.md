---
HasBanner: false
archived: true
date: 2011-12-31
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/nigeria_jos1.jpg
title: Kartiranje staništa i faune ptica šumskog rezervata Amurum u Nigeriji pomoću
  QGIS-a
type: case-study

---
{{<content-start >}}
# Kartiranje staništa i faune ptica šumskog rezervata Amurum u Nigeriji pomoću QGIS-a
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>31. decembar 2011.</span>
</p>

Šumski rezervat Amurum nalazi se blizu grada Džos, u saveznoj državi Plato u Nigeriji. Osnovan je uporedo sa pokretanjem Ornitološkog istraživačkog instituta A. P. Leventis (APLORI), radi zaštite prirode, obrazovanja i istraživanja. APLORI deluje pri Odeljenju za zoologiju Univerziteta u Džosu. Svake godine grupa od približno osam veoma motivisanih studenata iz cele Nigerije prolazi obuku iz konzervacione biologije, statistike (uz R), a od 2011. i iz GIS-a. Tokom dve nedelje u decembru 2011. učili smo osnovne GIS koncepte i primenjivali ih u QGIS-u za različite potrebe zaštite prirode. U ovom članku opisujemo kako smo pomoću QGIS-a kartirali staništa rezervata Amurum i činioce koji ih određuju, i kako smo osnovne karte staništa koristili za izdvajanje stratuma radi efikasnog utvrđivanja prostornog rasporeda faune ptica, uključujući biodiverzitet.

<figure>
<img src="../images/nigeria_jos1.jpg" class="align-right" alt="nigeria_jos1.jpg" />
<figcaption>Grupa polaznika obuke</figcaption>
</figure>

## Kartiranje nadmorske visine, senčenog reljefa, nagiba i staništa
1) Kartiranje nadmorske visine i terenska provera: besplatno smo preuzeli podatke o nadmorskoj visini iz NASA-ine misije Shuttle Radar Topographic Mission (SRTM) za područje u kome se nalazi Amurum. (Informacije o globalnom skupu podataka o nadmorskoj visini dostupne su ovde: <http://www.cgiar-csi.org/data/elevation/item/45-srtm-90m-digital-elevation-database-v41>).
2) GdalTools smo koristili za spajanje izvornih skupova podataka i isecanje manjeg područja koje obuhvata rezervat, kako bi rasterski skupovi podataka ostali relativno mali. Pomoću GPS-a prikupili smo nadmorske visine na različitim lokacijama u rezervatu.
3) U celini, nadmorske visine iz SRTM skupa podataka dobro su se podudarale sa visinama izmerenim GPS-om. Modele terena u GdalTools koristili smo za izračunavanje senčenog reljefa i nagiba ovog područja. Ove promenljive važne su sa ekološkog stanovišta jer su tesno povezane sa tipom staništa.

<figure>
<img src="../images/nigeria_jos2.jpg" class="align-right" alt="nigeria_jos2.jpg" />
<figcaption>Snimak ekrana QGIS-a</figcaption>
</figure>

4) Pošto smo želeli da napravimo vizuelno privlačnu kartu, interpolirali smo izvornu, isečenu kartu nadmorskih visina da bismo dobili kartu više rezolucije. Koristili smo alatku za transformaciju rastera u GdalTools. Pomoću alatke za izohipse dobili smo glatke linije izohipsi.
5) Koordinate granice rezervata dobili smo hodanjem duž njegovih granica sa GPS uređajem. Putne tačke i tragove sačuvane u GPS-u lako smo uvezli pomoću GPS alatki. Uvezene putne tačke i tragove koristili smo za izradu poligonskog shapefile-a. Staze unutar rezervata kartirali smo na sličan način.
6) Mogli smo brzo i precizno da napravimo kartu staništa Amuruma pomoću Google satelitskog snimka, koji smo dodali u radni prostor dodatkom Openlayers. Rezervat ima tri jasno različita tipa staništa: savanu, galerijsku šumu i stenovite izdanke. Na osnovu satelitskog snimka nacrtali smo u uređivaču poligone koji razgraničavaju ta tri staništa. Ispravno podešavanje opcija prijanjanja omogućilo je izradu poligona bez preklapanja.

## Kartiranje rasprostranjenosti i raznovrsnosti ptica
Karte staništa koristili smo za generisanje nasumičnih lokacija. Površine različitih tipova staništa poslužile su za generisanje broja lokacija proporcionalnog površini svakog tipa staništa (stratifikacija).

<figure>
<img src="../images/nigeria_jos3.jpg" class="align-right" alt="nigeria_jos3.jpg" />
<figcaption>Grupa polaznika obuke</figcaption>
</figure>

U tu svrhu korišćena je alatka za nasumične tačke iz fTools. Sve lokacije obišle su tokom dva jutra četiri grupe studenata (po dvoje u grupi), ukupno 38 nasumičnih lokacija raspoređenih širom rezervata. Podaci o opažanjima uneti su u tabelarni dokument i analizirani u R-u. Pored toga, u R-u je izračunat Šenon–Vinerov indeks raznovrsnosti. Nakon spajanja datoteke lokacija sa dobijenim podacima o opažanjima, izvezena je CSV datoteka koja je učitana u QGIS pomoću alatke „Dodaj sloj iz razgraničenog teksta”. Na osnovu navedenih slojeva napravljena je karta koja prikazuje neke od najvažnijih osobina predela i raznovrsnost ptica rezervata Amurum.
## Zaključak
U celini, kurs je bio veoma uspešan. Mi, grupa studenata bez prethodnog iskustva sa GIS-om, veoma smo uživali u radu sa QGIS-om. Za samo dve nedelje uspeli smo da napravimo izuzetno korisnu kartu rezervata. Između ostalog, utvrdili smo prostorni obuhvat različitih staništa, što omogućava stratifikaciju i time bolje procene brojnosti različitih vrsta organizama. Sada, u osnovi, možemo da sprovodimo kvalitetnija ekološka istraživanja koristeći QGIS kao platformu otvorenog koda.

<figure>
<img src="../images/nigeria_jos4.png" class="align-right" alt="nigeria_jos4.png" />
<figcaption>QGIS karta: raznovrsnost šumskog rezervata Amurum</figcaption>
</figure>

## Autori
Abengowe Elmond Chiadikaobi, Adeyanju Temidayo Esther, Akiemen Nerioya, Albert Malangale Tauje, Azi Abok Joel, Echude Daniel, Eelke Folmer, Nwaogu Chima Josiah, Onoja Joseph Daniel, Yadok Biplang Godwill

{{<content-end >}}
