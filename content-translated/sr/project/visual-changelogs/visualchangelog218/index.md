---
HasBanner: false
draft: false
releaseDate: '2016-10-21'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 2.18
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 2.18{#changelog218 }
![image1](images/projects/ac3b0a08203e87505a823b0d8a0895d44489f916.png)

Datum objavljivanja: 2016-10-21

Ovo je poslednje izdanje serije 2.x. Trenutno dugoročno podržano izdanje (LTR) ostaje 2.14.x. Izdanje donosi postepena poboljšanja prethodnog. Većina aktivnosti sada je usmerena na razvoj QGIS-a 3.0, sledeće generacije planirane za kraj prvog tromesečja 2017.

**Zahvalnice**

Zahvaljujemo programerima, autorima dokumentacije, testerima i svim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da to rade. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili se drugačije uključite u unapređivanje QGIS-a, posetite [qgis.org](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i sponzori. Spisak donatora koji su uplatili veće ili manje priloge nalazi se na [listi donatora](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Za zvanično sponzorstvo posetite [stranicu o sponzorstvu](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Podrška finansira polugodišnje sastanke programera, infrastrukturu i ispravke grešaka. Potpuna lista sadašnjih sponzora nalazi se u nastavku — veliko hvala svima!

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Sponzori QGIS verzije 2.18.0
Godišnje dobijamo podršku i od različitih organizacija koje cene naš rad i žele da omoguće trajan razvoj projekta. Navodimo ih u nastavku uz zahvalnost!

{{<fund type="changelog" relativeImgPath=true >}}
## Опште
### Mogućnost: Automatske veze u rezultatima identifikacije
Veze `http` i `mailto` u vrednostima atributa sada se automatski pretvaraju u veze koje se mogu otvoriti klikom u panelu rezultata identifikacije.

![image58](images/entries/eab95eb0acb92a68edeee71a13ea23d77b88d307.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Sandro Mani (Sourcepole)](https://sourcepole.ch/)
### Mogućnost: Točkić miša nad klizačima dijaloga boje
U QGIS-u 2.18 točkićem miša nad bilo kojim klizačem birača boje možete menjati vrednost malim koracima. To je praktična prečica za fine izmene komponenti boje.

![image59](images/entries/ab472e2c8270ba64bee64bbbf8c9f5104edc79de.gif)

Razvoj ove mogućnosti finansirao je [Nyall Dawson (North Road)](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Prilagođene šeme boja u padajućem meniju dugmeta za boju
QGIS 2.18 omogućava određivanje da li se korisnička šema boja pojavljuje u padajućim menijima dugmadi za boju. Podešavanje je u biraču boja na kartici lista. Dodajte novu šemu, pa u njenom meniju uključite „Prikaži u dugmadima”. To je praktično za skupove čestih paleta koje želite odmah dostupne u meniju boja.

![image60](images/entries/9453954d199c4950d7aecf153b6d5e53f820ff19.PNG.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Симбологија
### Mogućnost: Birač boje ugrađen u panel stilova sloja
U QGIS-u 2.18 klik na dugme boje u panelu stilova otvara birač unutar samog panela, umesto u zasebnom dijalogu. Time se omogućava interaktivna izmena boja sa trenutnim pregledom rezultata.

![image42](images/entries/3af7533f5148810d0c26a221d7acdccaf1d7a835.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Postavljanje oznaka
### Mogućnost: Lista zamena za oznake
Omogućava zadavanje liste tekstualnih zamena za oznake, na primer skraćivanje tipova ulica.

Liste zamena mogu se izvoziti i uvoziti radi lakše ponovne upotrebe i deljenja.

![image43](images/entries/a73aec5fad4c5e39800e462bbac6dd2597f98cba.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Unapređen algoritam postavljanja linijskih oznaka
Paralelno postavljanje oznaka linijskih slojeva znatno je unapređeno novim algoritmom koji izbegava nazubljene delove geometrije.

![image44](images/entries/5b77d12263e0dabfb0649f27d92188613796f409.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je Andreas Neumann

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Zakrivljene oznake duž obima poligona
Dodat je režim označavanja poligona zakrivljenim oznakama duž njegovog obima.

![image45](images/entries/c7a28cf09a0f1646210faaae85a56c2209ee15e9.PNG.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Приказивање
### Mogućnost: Pregled rasterskih pločica WMTS i XYZ slojeva
Ranije se na prikaz karte čekalo do preuzimanja svih pločica sloja. Sada se pločice pojavljuju čim budu preuzete, što znatno skraćuje čekanje. Za pregled područja čije pločice odgovarajuće rezolucije još nisu preuzete mogu se koristiti ranije preuzete pločice niže ili više rezolucije.

![image46](images/entries/007bf6d09a1f67e0c0c4ee71d48081185c0c5c84.gif)

Razvoj ove mogućnosti finansirao je [Land Information New Zealand](http://www.linz.govt.nz/)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk/)
### Mogućnost: Otkazivanje iscrtavanja rastera WMS, WMTS, WCS i XYZ slojeva
Ovo unapređuje rad sa rasterima sa udaljenih servera. Ranije je korisnik morao da sačeka završetak preuzimanja da bi ponovo zumirao ili pomerao kartu, jer je interfejs dotad bio zamrznut. Sada se iscrtavanje rastera može otkazati u bilo kom trenutku.

Razvoj ove mogućnosti finansirao je [Land Information New Zealand](http://www.linz.govt.nz/)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk/)
## Upravljanje podacima
### Mogućnost: Kopiranje samo izabranih objekata
Osnovni dodatak za uređivanje bez interneta omogućava lokalnu kopiju udaljenog skupa podataka, na primer baze, terensko uređivanje i naknadnu sinhronizaciju u kancelariji. Sada se može raditi samo sa podskupom velikih slojeva.

![image47](images/entries/ec977674f356d5376d19be49534818a4cc830c64.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je DB Fahrwegdienste GmbH

Ovu mogućnost razvio je [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
## Obrasci i vidžeti
### Mogućnost: Kontrola oznaka pojedinačnih vidžeta za uređivanje
Omogućava kontrolu oznaka pojedinačnih vidžeta obrasca. U uređivaču sa prevlačenjem dvostrukim klikom na stavku određujete da li se njena oznaka prikazuje.

Možete podesiti i prikaz dugmadi povezivanja i raskidanja veza vidžeta reference relacije. Korisno ih je sakriti u relacijama 1:n u kojima podređeni objekat ne može postojati bez nadređenog.

![image48](images/entries/6d827c6b286f137ec9de1d97a15c745764494d0a.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Kanton Zug, GIS-Fachstelle](http://geo.zg.ch/)

Ovu mogućnost razvio je [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Mogućnost: Uslovna vidljivost kartica i grupnih okvira
Dodata je opcija za uslovno prikazivanje i skrivanje kartica i grupa u obrascima sa prevlačenjem.

Podešava se dvostrukim klikom u stablu uređivača, u interfejsu podešavanja polja.

Za kontrolu vidljivosti može se uneti izraz. Ponovo se izračunava pri svakoj promeni vrednosti obrasca, a kartica ili grupa prikazuje se ili skriva prema rezultatu.

![image49](images/entries/8adda1d639ba9b46b15f8a70b38c6cfd407d2515.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Mogućnost: Podrazumevane vrednosti polja na klijentu
Polju vektorskog sloja može se zadati izraz za izračunavanje podrazumevane vrednosti. Izraz može koristiti svojstva objekta dostupna u trenutku poziva, poput digitalizovane geometrije, kao i promenljive za unos korisničkog imena, trenutnog datuma i vremena, putanje projekta i drugih podataka.

![image50](images/entries/49a9d8a5c38f04d96cf37ad190a97dd4dc4b5025.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je DB Fahrwegdienste GmbH

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Uređivač rasporeda karte
### Mogućnost: Strelice pravog severa
QGIS 2.18 omogućava usmeravanje strelica rasporeda ka pravom severu. Ranije su sve pratile sever koordinatne mreže, što nije pogodno za polarne regione ili projekcije bez severa na vrhu, poput nekih južnoafričkih sistema. Sada birate sever mreže ili pravi sever. Opcioni ugaoni pomeraj omogućava zadavanje konvergencije mreže i usmeravanje ka magnetnom severu!

![image51](images/entries/b36b83066c2361e4a9647ee830b55b01a04ce4c5.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Norwegian Polar Institute\'s Quantarctica project](http://quantarctica.npolar.no)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Обрада
### Mogućnost: Algoritam tačke na površini
Ovaj algoritam sličan je centroidima, ali, dok centroid može pasti izvan objekta, garantuje tačku unutar odgovarajućeg poligona, odnosno na odgovarajućoj liniji kod linijskih slojeva.

![image52](images/entries/133a854441e2ade7bec91a48e9a1f1d4b1d012ac.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Algoritam objedinjavanja prihvata više polja
Algoritam objedinjavanja sada može grupisati prema vrednostima više polja. Ranije je bilo moguće koristiti samo jedno polje.

![image53](images/entries/a75b372f431c98592bdaccbc0bf4e90654969fa2.PNG.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Optimizovan algoritam isecanja
Algoritam isecanja optimizovan je za česte slučajeve, sa ogromnim ubrzanjima. Na primer:

**Isecanje sloja puteva sa milion linija pomoću dva poligona**

| **Ranije verzije:** 5 minuta i 30 sekundi | **QGIS 2.18:** 10 sekundi

**Isecanje adresnog sloja sa pet miliona tačaka pomoću dva poligona**

| **Ranije verzije:** 50 minuta | **QGIS 2.18:** 30 sekundi

![image54](images/entries/f975cb641b319e952264dc1e706deafdfd2b7496.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Algoritam graničnih pravougaonika
Izračunava granični pravougaonik, odnosno omotač, svakog objekta ulaznog sloja.

![image55](images/entries/398557f0cfe897a227fea70ceef700f9ab048e2d.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Algoritam spajanja povezanih linija
Spaja sve povezane delove MultiLineString geometrija u pojedinačne LineString geometrije. Ako neki delovi nisu povezani, rezultat je MultiLineString sa svim spojenim linijama i nepovezanim delovima.

![image56](images/entries/7ebf10a71a1c3f28d48a2c19f7ad1f08ca75bf80.PNG.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Algoritam granice geometrije
Vraća zatvorenje kombinatorne granice ulaznih geometrija, odnosno njihovu topološku granicu. Za poligon je to skup linijskih nizova svih prstenova, a za liniju početna i krajnja tačka. Važi samo za poligonske i linijske slojeve.

![image57](images/entries/907b7b5c36af36547f10f33f65e9655a5cbe5a67.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Dobavljači podataka
### Mogućnost: Ugrađena podrška za XYZ slojeve pločica
Rasterske pločice u XYZ formatu sada su ugrađeno podržane kroz WMS dobavljače. Osnovne karte drugih izvora mogu se prikazivati bez dodataka QuickMapServices ili OpenLayers.

Za XYZ vezu otvorite panel pregledača, pronađite „Server pločica (XYZ)” i desnim klikom izaberite „Nova veza”. Unesite URL u kome se `{x}`, `{y}`, `{z}` zamenjuju stvarnim brojevima pločica prema prikazu. Na primer, za OpenStreetMap osnovnu kartu koristite `http://c.tile.openstreetmap.org/{z}/{x}/{y}.png`

Dobavljač podržava i kodiranje XYZ brojeva u Bing „quadkeys”. U URL-u koristite `{q}` umesto `{x}`, `{y}` i `{z}`.

![image61](images/entries/f69a3601e9201e38f9a561d40807512035da2298.gif)

Razvoj ove mogućnosti finansirao je [Lutra Consulting](http://www.lutraconsulting.co.uk/)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk/)
## QGIS Server
### Mogućnost: Segmentacija geometrije informacija o objektu na serveru
Potrebna je za geometrije sa krivama, CircularArc, CompoundCurve i CurvePolygon, kada veb klijent, poput QGIS Web Client-a, ne može da ih prikaže.

Uključuje se na kartici „OWS server” dijaloga svojstava projekta.

![image62](images/entries/f4b9cf3ba10669b933eb3f3a5c401f675ad76533.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je Andreas Neumann

Ovu mogućnost razvio je [Marco Hugentobler (Sourcepole)](http://www.sourcepole.ch/)
## Додаци
### Mogućnost: Upravljač bazama: ažuriranje SQL sloja
Korisnik može ažurirati izvor podataka sloja zasnovanog na SQL zahtevu.

Razvoj ove mogućnosti finansirao je [Ifremer](http://wwz.ifremer.fr)

Ovu mogućnost je razvio [3Liz](http://3liz.com)
## Mogućnosti programiranja
### Mogućnost: GEOS funkcija linearnog referenciranja u QgsGeometry
Nova funkcija `QgsGeometry::lineLocatePoint()` vraća rastojanje duž linijskog niza do položaja najbližeg zadatoj tački.

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Mogućnost: Nove PyQGIS klase u verziji 2.18
### Nove osnovne klase
- [QgsAnnotation](https://qgis.org/api/classQgsAnnotation.html) - interfejs za stavke napomena koje se iscrtavaju preko karte
- [QgsFeedback](https://qgis.org/api/classQgsFeedback.html) - osnovna klasa povratnih informacija za otkazivanje postupka u radnoj niti
- [QgsOptionalExpression](https://qgis.org/api/classQgsOptionalExpression.html) - izraz sa dodatnom oznakom uključenosti

### Nove GUI klase i vidžeti za ponovnu upotrebu
- [QgsExpressionLineEdit](https://qgis.org/api/classQgsExpressionLineEdit.html) - sadrži polje za unos izraza i dugme za otvaranje dijaloga izrade izraza; namenjen mestima sa malo prostora gde polja sloja nisu dostupna
- [QgsTabWidget](https://qgis.org/api/classQgsTabWidget.html) - sličan QTabWidget-u, uz dodatne metode za privremeno skrivanje i prikaz kartica

## Mogućnost: Nove funkcije izraza
QGIS 2.18 dodaje više novih funkcija, uključujući interpolaciju ugla i rastojanja.
- `line_merge`: spaja MultiLineString geometriju u povezane LineString geometrije
- `boundary`: vraća topološku granicu geometrije, na primer MultiLineString prstenova poligona
- `angle_at_vertex`: vraća srednji ugao, odnosno simetralu, geometrije na temenu zadatog indeksa
- `distance_to_vertex`: vraća rastojanje duž geometrije do temena zadatog indeksa
- `line_interpolate_angle`: računa ugao paralelan geometriji na zadatom rastojanju duž nje
- `line_interpolate_point`: vraća tačku na liniji na zadatom rastojanju
- `line_locate_point`: vraća rastojanje duž linije do položaja najbližeg zadatoj tački

Razvoj ove mogućnosti finansirao je Andreas Neumann

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)

{{<content-end >}}
