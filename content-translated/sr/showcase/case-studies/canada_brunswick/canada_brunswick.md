---
draft: 'true'

---
# Izrada karte planinarske staze Fundy Footpath pomoću QGIS-a
![](./images/canada_brunswick1.jpg){.align-left}

Fundy Footpath je planinarska staza kroz divljinu duž obale zaliva Fandi u Nju Bransviku, u Kanadi. Jedan je od osnivačkih članova [UNESCO rezervata biosfere Fandi](http://fundy-biosphere.ca/en/about-us/the-reserve) i povezan je sa [NB Trails Council Inc.](http://www.sentiernbtrail.com/) i Transkanadskom stazom. Staza vodi planinare kroz priobalnu akadijsku šumu, područje sa najvišim plimama na svetu, starim šumama i više retkih i jedinstvenih vrsta biljaka i životinja.

Stazu je izgradila, održava i promoviše grupa volontera pod nazivom Fundy Hiking Trail Association Inc. (FHTA), osnovana 1975. Kao neprofitna organizacija, FHTA prikuplja sredstva prodajom vodiča koji sadrže kartu staze. Godine 2011. ponudio sam da volonterski ažuriram zvaničnu kartu. Za volontera koji izrađuje kartu za neprofitnu organizaciju QGIS je bio odgovarajući i za uređivanje podataka i za konačan raspored karte. Zajedničkim radom članova FHTA i mene nova zvanična karta staze Fundy Footpath priložena vodiču u potpunosti je izrađena u QGIS-u.

![Dodatak QGIS GPS alatke za prikupljanje podataka](./images/canada_brunswick2.jpg){.align-right}
## Projekat
Postupak izrade nove karte staze Fundy Footpath pomoću QGIS-a može se podeliti u tri dela:
- Prikupljanje podataka.
- Uređivanje i priprema podataka.
- Izrada karte.

Podaci su prikupljeni ručnim GPS uređajima i iz različitih besplatnih izvora. Podaci o stazi (npr. osovina staze, lokacije kampova i prelazi preko zona plime) prikupljeni su uređajem Garmin GPSMap 60CSX. Potom su preko GPS dodatka preneti u QGIS i pretvoreni u shapefile format. Besplatni vektorski podaci preuzeti su sa sajtova [Natural Resources Canada (NRCan) CanVec](http://geogratis.cgdi.gc.ca/geogratis/en/product/search.do?id=5460AA9D-54CD-8349-C95E-1A4D03172FDF) i [Service New Brunswick (SNB)](http://www.snb.ca/gdam-igec/e/2900e_1.asp).

![Izrada karte pešačke staze u QGIS-u](./images/canada_brunswick3.jpg){.align-right}

Za pripremu podataka za konačnu kartu korišćeni su sledeći alati QGIS-a za određene zadatke:
- Podaci prikupljeni GPS-om očišćeni su alatnom trakom za uređivanje.
- Vektorski podaci iz NRCan-a i SNB-a spojeni su, pretraženi upitima i odsečeni prema području konačne karte pomoću vektorskih alata.
- Datoteka sa vrednostima razdvojenim zarezom, dobijena od SNB-a, uvezena je u QGIS kao tačkasti sloj pomoću dodatka za dodavanje razgraničenog teksta. Dodatkom za interpolaciju napravljen je visinski raster, iz kojeg su potom pomoću rasterskih alata GDAL napravljeni senčeni reljef i sloj izohipsi.

![Karta pešačke staze u uređivaču za štampu](./images/canada_brunswick4.jpg){.align-right}

Kada su svi potrebni podaci prikupljeni i pripremljeni u upotrebljivom formatu, počela je izrada konačne karte. Podaci su simbolizovani kroz dijalog za svojstva simbola, a oznake su dodate veoma funkcionalnim mehanizmom za označavanje QGIS-a. Zatim je alat za pripremu karte korišćen za izradu rasporeda. U uređivaču rasporeda za štampu lako su dodati korisni elementi poput prilagođene strelice severa i visinskog profila. Napravljena su dva rasporeda jer je karta bila dvostrana. Oba su izvezena u PDF i poslata u štampariju.
## Zaključak
Planinarska karta odštampana je na izdržljivom vodootpornom papiru, presavijena i umetnuta na kraj novog izdanja vodiča za stazu Fundy Footpath. QGIS je bio najbolji i najfunkcionalniji izbor za njenu izradu. Kao besplatan softver odgovarao je volonteru koji radi za neprofitnu organizaciju. Ali prava prednost bila je što je sadržao sve mogućnosti i alate potrebne da se detaljna i veoma korisna planinarska karta napravi od početka do kraja. Toplo bih ga preporučio i iskusnim GIS korisnicima i početnicima.

![Konačna karta staze Fundy Footpath sa pratećim vodičem](./images/canada_brunswick5.jpg){.align-right}
## Везе
- <http://fundy-biosphere.ca/en/about-us/the-reserve>
- <http://www.sentiernbtrail.com>
- <http://www.snb.ca/gdam-igec/e/2900e_1.asp>

## Autor
![Jarrett Totton](./images/canada_brunswickaut.jpg){.align-left height="200px"}

Članak je u januaru 2013. pripremio Jarrett Totton, GIS tehnolog iz Alberte, u Kanadi.
