---
HasBanner: false
draft: false
releaseDate: '2023-10-29'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 3.34
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 3.34{#changelog334 }
![image0](images/entries/334splash.webp)

Datum objavljivanja: 2023-10-29

Predstavljamo QGIS 3.34, glavno izdanje projekta koje znatno unapređuje mogućnosti ovog softvera otvorenog koda za analizu i prikaz prostornih podataka.

Izdanje unapređuje API-je, izraze, alatke, rasporede za štampu i opcije iscrtavanja u 2D i 3D.

Kratak pregled svih novih funkcija pogledajte na YouTube-u: <https://www.youtube.com/watch?v=LHFVo0edaXE>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/LHFVo0edaXE" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

QGIS je zajednički poduhvat i želimo da izrazimo veliku zahvalnost programerima, autorima dokumentacije, testerima i mnogim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da bi ova izdanja bila moguća. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili na drugi način doprinesete da QGIS bude još bolji, posetite [QGIS.ORG](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i članovi pokrovitelji. Aktuelni spisak donatora sa većim i manjim novčanim prilozima nalazi se na [listi donatora](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Za zvanično članstvo pokrovitelja pogledajte [stranicu članstva](https://qgis.org/en/site/about/sustaining_members.html). Sponzorisanje finansira redovne sastanke programera, održavanje infrastrukture i ispravke grešaka. Potpun spisak sadašnjih sponzora nalazi se u nastavku — veliko hvala svima!

{{<fund type="active" level="flagship" >}}

[Pogledajte sve članove pokrovitelje]({{< ref "/funding/membership/members.md" >}})

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.
## Cesium 3D плочице
Zahvaljujući podršci ekosistema projekta [Cesium](https://www.cesium.com/), QGIS sada učitava sadržaj u formatu Cesium 3D Tiles! Pločice mogu biti lokalne ili udaljene, uključujući Cesium ion i fotorealistične Google Earth pločice, i vide se u 2D i 3D. U 2D se prikazuju izvornim teksturama ili žičanim geometrijama, a nivo detalja podešava se u oba prikaza.

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/lvl8zVZ8glY" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Ovu mogućnost razvili su [Martin Dobias](https://github.com/wonder-sk) i [Nyall Dawson](https://github.com/nyalldawson)
## Алати карте
### Mogućnost: Prinudna decimalna tačka u alatki za merenje
Nova opcija `Always use decimal point` obezbeđuje kopiranje merenja i koordinata sa decimalnom tačkom, čak i kada regionalna podešavanja koriste zarez.

Tako se CSV podaci odvojeni zarezima mogu kopirati i kada regionalna podešavanja koriste zarez kao decimalni separator.

![image1](images/entries/ec6084247b2b698045a783e2b007b0e0dde90ddd.webp)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Isticanje identifikovanih rasterskih piksela
QGIS sada u prikazu karte pokazuje geometriju identifikovanog rasterskog piksela, kao već za vektore, vektorske pločice i oblake tačaka.

Korisno je kada raster sadrži oblasti sličnih boja pa je teško videti tačan obuhvat piksela.

![image2](images/entries/dc219caa150c9bbcb15aece90744f63e54ec25a1.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Red i kolona rastera u rezultatima identifikacije
Izvedeni rezultati identifikacije rastera sada uključuju broj reda i kolone piksela.

![image3](images/entries/0889d275dfefea4c7c7d13ebc5dc6fd237573076.webp)

Ovu mogućnost razvili su [Hannes i Nyall Dawson](https://github.com/kannes)
## Симбологија
### Mogućnost: Zamena boje i simbola izbora vektorskih slojeva
Nova podešavanja sloja određuju boju i simbol isticanja izabranih objekata umesto sistemskih ili projektnih vrednosti.

Zadaju se po sloju i poboljšavaju vidljivost izbora izričitom simbolikom.

Korisno je, na primer, kada:
- boja ili stil sloja odgovara simbolici izbora, pa izbor nije vidljiv
- linija ima tanak simbol i sama promena boje nije dovoljna
- složena simbolika, poput rastera, preliva i shapeburst ispune, ne prima podrazumevanu boju izbora; sada se može zadati jednostavniji simbol

![image4](images/entries/c648e5905c6c69e7a1e7c1dc91e3a15de1c8d523.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Postavljanje oznaka
### Mogućnost: Uključivanje oznaka vektorskih pločica
Oznake se uključuju i isključuju u panelu stilizovanja i kontekstnom meniju vektorskih pločica, kao kod vektorskih slojeva.

Nove funkcije API-ja `QgsVectorTileLayer` preuzimaju postojeće mogućnosti klase `QgsVectorLayer`.

![image5](images/entries/9e04c9c98886edf1d34eeb9750dc8f5c94946b51.gif)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Приказивање
### Mogućnost: Nepomične dekoracije karte
Dinamičke dekoracije iscrtavaju se na providnom preklopu, bez ponovnog iscrtavanja naslova i razmernika tokom navigacije. `QgsMapDecoration` sada ima i `hasFixedMapPosition` za vezivanje za geografsku lokaciju.

![image6](images/entries/00e6bc11fa3025317740f955962ef50cc1b95336.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Profiler iscrtavanja karte
Alatke za razvojno profilisanje dobile su profil iscrtavanja karte, pored postojećih profila pokretanja i učitavanja projekta.

Korisnik tako pronalazi uska grla i slojeve koji usporavaju ponovno iscrtavanje.

![image7](images/entries/50fd809522d42944942ca7a059807f59fdcec5d2.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Dva režima osvežavanja sloja u intervalu
Ranije je periodično osvežavanje vektora samo ponovo crtalo sloj za animacije, bez osvežavanja izvora podataka.

Novi vidžet bira režim prema potrebi:
- „Ponovo učitaj podatke”: sve se osvežava, keš odbacuje i ponovo preuzima. Može usporiti osvežavanje karte.
- „Samo ponovo iscrtaj sloj”: za animacije ili periodične promene stila. Ažuriranja prikaza se odlažu radi izbegavanja ponavljanja kada više slojeva ima automatski interval.

![image8](images/entries/e0b0d4561cf7963d9a16bef9f77ea8214fe15f7b.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## 3D mogućnosti
### Mogućnost: Podešavanje ograničenja GPU memorije
Ograničenje GPU memorije sada se podešava po sloju; ranije je bilo fiksno 500 MB po entitetu ili sloju.

Pri dostizanju granice prikazuje se upozorenje radi dijagnostike velikih scena.

Korisno je za velike 3D scene koje iscrpljuju GPU memoriju.

![image9](images/entries/161c61a6ec3ca078e4483279c54f25319bed2c20.webp)

Ovu mogućnost je razvio [Martin Dobias](https://github.com/wonder-sk)
### Mogućnost: Podrška za boundingbox3d
Odgovarajuće klase geometrije dobile su metode `boundingBox3D` i `calculateBoundingBox3D`, a `boundingBoxIntersects` podržava proveru preseka 3D graničnih okvira.

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)
## Rasporedi za štampu
### Mogućnost: Izbor više stavki rasporeda
Lista stavki rasporeda sada podržava istovremeni izbor više stavki.

Vizuelni višestruki izbor usklađuje se sa listom, čime se olakšava rad.

![image10](images/entries/85d915ba102341669b4ccccab308a987b0927d68.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Broj stranice rasporeda u svojstvima
Kod rasporeda sa više stranica, zaglavlje svojstava prikazuje tekuću stranicu u obliku `page_number`/`pagecount`.

![image11](images/entries/367986f087f878b47fe1296fcd8143ef677b3430.webp)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Automatsko otvaranje izvezenih rasporeda
Nova potvrda otvaranja posle izvoza u PDF, SVG i sliku pokušava da otvori datoteku čim se izvoz završi.

Koristi podrazumevani sistemski program za taj tip preko `QDesktopServices::openUrl`. Izbor se pamti u aktivnom korisničkom profilu.

![image12](images/entries/502d122401e26d6dca10146dbdb9ccd1b01e8bd3.webp)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Izrazi
### Mogućnost: Funkcija izraza bearing
Nova funkcija `bearing` računa azimut između dve tačke u radijanima.

Azimut se određuje u zadatom CRS-u i meri u smeru kazaljke sata na zadatom elipsoidu.

![image13](images/entries/a1d3176b8434f43bb248926df46c406f4b5f2625.webp)

Ovu mogućnost je razvio [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Mogućnost: layer_crs_ellipsoid
Izrazi imaju promenljivu sloja `layer_crs_ellipsoid` i svojstvo `crs_ellipsoid` funkcije `layer_property`. Vraća se skraćenica elipsoida CRS-a sloja.

![image14](images/entries/25fa0e9a64d6d1ea6b22e0e9b29ced356bbc96c8.webp)

Ovu mogućnost je razvio [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Digitalizacija
### Mogućnost: Bolje uvažavanje tipova pri izbegavanju preklapanja
Pri digitalizaciji sa izbegavanjem preklapanja unapređeno je automatsko prilagođavanje tipa objekta i obaveštavanje korisnika.

Na primer, višedelni poligon ne može da se sačuva u jednodelnom sloju. QGIS sada zadržava samo najveći deo i nudi vraćanje ostalih kao zasebnih jednodelnih poligona.

Time se sprečavaju uski ostaci poligona i problemi sa pogrešnim tipovima.

![image15](images/entries/e86392da95484a83eb7edbfd554526865d4195ff.gif)

Ovu mogućnost je razvio [Matthias Kuhn](https://github.com/m-kuhn)
## Upravljanje podacima
### Mogućnost: Bolje čuvanje vektorskih objekata u postojeće datoteke
Algoritam obaveštava o podrazumevanom prepisivanju datoteke i nudi druge postupke, poput prepisivanja sloja ili dodavanja objekata postojećem sloju.

To olakšava upravljanje formatima poput GeoPackage-a uz manji rizik gubitka podataka i neželjenih posledica.

![image16](images/entries/2eaef470fbd823689e50cfd9fde3a747b888bc83.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Očuvanje relacija kopiranih objekata
Kopirani objekti istog sloja sada poštuju jačinu projektnih relacija.

Pri kopiranju kroz kartu, tabelu atributa ili alatku kopiranja/pomeranja, QGIS prati relacije otvorenog projekta i duplira objekte uz njihovo očuvanje.

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Alatke za analizu
### Mogućnost: Opisi rasterskih kanala
Kartica simbolike rastera sada prikazuje i opis kanala pored broja.

![image17](images/entries/5a45eb1db489ef62f677a745efcca6c07935c4e8.webp)

Razvoj ove mogućnosti finansiralo je Sve toplije i toplije leto.

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Обрада
### Mogućnost: Podešavanje uglađivanja ivica pri obradi rasterskih pločica
Alatka generisanja XYZ pločica dobila je parametar uključivanja uglađivanja ivica.

Podrazumevano je uključen kao ranije, ali korisnik može isključiti uglađivanje sadržaja karte.

![image18](images/entries/9c9b07222673e23caf2dcc73ff1db8a8f9257106.webp)

Ovu mogućnost je razvio [ASAI Hitoshi](https://github.com/hito-asa)
### Mogućnost: Polja row_index i col_index pri izradi mreže
Izlazi algoritma izrade mreže dobili su `row_index` i `col_index` za tačke, pravougaonike i šestouglove.

Celobrojne vrednosti počinju od 0 i rastu sleva nadesno za kolone, odnosno odozgo nadole za redove.

![image19](images/entries/54157595e9bf9c58b4b906ea28b3c335a737696b.webp)

Ovu mogućnost je razvila [Celia Buira](https://github.com/CeliaBuira)
### Mogućnost: Novi algoritam izračunavanja izraza za modele
Novi algoritam izračunava QGIS izraz i daje rezultat drugim delovima modela.

Izbegava ponavljanje istog izraza i omogućava, na primer, jednu stalnu vremensku oznaku za ceo model.

![image20](images/entries/90b9d8da0ec1f13c638525cedd360a5c65d89c1a.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Pretvaranje GLTF/GLB sadržaja u standardne vektorske objekte
QGIS sada pretvara sadržaj 3D pločica GLTF i GLB formata u vektorske objekte koji se mogu uređivati.

![image21](images/entries/6c95d6382b9e6abe72607df57dfefb8a4d9e8442.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: SAGA filter DTM-a prema nagibu kao ugrađeni QGIS algoritam
SAGA [alatka DTM filtera](https://saga-gis.sourceforge.io/saga_tool_doc/8.1.0/grid_filter_7.html) preneta je u ugrađeni QGIS algoritam.

![image22](images/entries/740fdd036b19e5e0d2c13493d66e785fca89b46a.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Opcije aplikacije i projekta
### Mogućnost: Čišćenje liste nedavno otvorenih projekata
Nova radnja na dnu menija `Project → Open Recent` uklanja sve nepričvršćene projekte.

Kontekstni meni omogućava pojedinačno uklanjanje i pričvršćivanje ili otpuštanje stavki.

Stanje se sinhronizuje između menija i početne stranice QGIS-a.

![image23](images/entries/4ff4dd8614e4857810fc1b636d8700b143ec98b6.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: OAUTH2 PKCE autorizacioni kod
Dodata je podrška za Proof Key for Code Exchange (PKCE, [RFC 7636](http://tools.ietf.org/html/rfc7636)) u OAUTH2 tokovima [autorizacionog koda](https://oauth.net/2/grant-types/authorization-code/), radi otpornosti na CSRF i ubacivanje koda.

Razvoj ove mogućnosti finansirao je grad Rim

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Podrazumevane vrednosti obrade iz QGIS podešavanja
Podrazumevane vrednosti grafičkih alatki obrade sada se zadaju parametrima datoteke QGIS.ini.

Tako pojedinac ili organizacija podešavaju algoritme. Na primer, za podrazumevani GRID_SIZE parametar preciznosti preseka dodaje se sledeće u `QGIS/QGIS3.ini` korena aktivnog profila:

    [Processing]
    DefaultGuiParam\native%3Aintersection\GRID_SIZE=0.01
    
Pri otvaranju algoritma korisniku se automatski postavlja ta podrazumevana vrednost.

Ovu mogućnost je razvio [mhugent](https://github.com/mhugent)
## Grafikoni profila
### Mogućnost: Boja pozadine grafikona visinskog profila
Nova kartica Podešavanja → Opcije → Visina omogućava zadavanje pozadinske boje profila.

Time se poboljšava čitljivost, na primer kod RGB oblaka čije su tačke slične podrazumevanoj pozadini.

Opcija se posebno uključuje; podrazumevano ostaje sistemska pozadina.

![image24](images/entries/e3bae5cc601894eca9775d5603cc3af6bd03c747.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Dobavljači podataka
### Mogućnost: Otkrivanje relacija Oracle dobavljača
QGIS sada automatski otkriva relacije Oracle izvora.

![image25](images/entries/951d7ccce5b34532595a21373d721f581938c65b.webp)

Razvoj ove mogućnosti finansirala je Métropole de Lille

Ovu mogućnost je razvio [Jacky Volpes](https://github.com/Djedouas)
## Додаци
### Mogućnost: Uklanjanje interaktivne ljuske iz GRASS C++ dodatka
Zbog održavanja uklonjeni su interaktivna ljuska i ugrađeni QTermWidget iz budućih izdanja.

Prednost u razvoju i održavanju treba da dobije dodatak GRASS obrade. Interaktivna ljuska nije ključna funkcija QGIS-a i može se koristiti spolja.

Detalji čišćenja opisani su u [zahtevu za izmenu](https://github.com/qgis/QGIS/pull/53597).

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Mogućnosti programiranja
### Mogućnost: Tekstualni izvoz sadržaja modela profilera
Nova funkcija izvozi sadržaj tekućeg modela izvršnog profilera (`QgsRuntimeProfiler`) kao višeredni tekst.

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti (itOpen / qcooperative)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| QGIS ne može da se poveže sa MySQL-om ako lozinka sadrži zareze. | [#54493](https://github.com/qgis/QGIS/issues/54493) | [PR #54573](https://github.com/qgis/QGIS/pull/54573) | Не |
| QGIS WFS server traži .qgz na pogrešnom mestu ako putanja sadrži „map” | [#54533](https://github.com/qgis/QGIS/issues/54533) | [PR #54639](https://github.com/qgis/QGIS/pull/54639) | [PR #54855](https://github.com/qgis/QGIS/pull/54855) |
| Providnost/neprozirnost rastera ne čuva se u stilu | [#54496](https://github.com/qgis/QGIS/issues/54496) | [PR #54644](https://github.com/qgis/QGIS/pull/54644) | [PR #54854](https://github.com/qgis/QGIS/pull/54854) |
| WMS GetPrint sa ATLAS_PK ima pogrešnu vidljivost slojeva u verzijama \>= 3.22 | [#54475](https://github.com/qgis/QGIS/issues/54475) | [PR #54651](https://github.com/qgis/QGIS/pull/54651) | [PR #54663](https://github.com/qgis/QGIS/pull/54663) |
| Greška pri čuvanju PostGIS geometrije kada tabela sadrži i geography | [#54572](https://github.com/qgis/QGIS/issues/54572) | [PR #54664](https://github.com/qgis/QGIS/pull/54664) | [PR #54714](https://github.com/qgis/QGIS/pull/54714) |
| Sabiranje i oduzimanje uglova ne radi od dodavanja simbola stepena | [#54501](https://github.com/qgis/QGIS/issues/54501) | [PR #54687](https://github.com/qgis/QGIS/pull/54687) | Није доступно |
| WCS: zadrži nedostupne slojeve | [#54702](https://github.com/qgis/QGIS/issues/54702) | [PR #54707](https://github.com/qgis/QGIS/pull/54707) | Није доступно |
| Taksonomska legenda karte sa atlasom | [#54654](https://github.com/qgis/QGIS/issues/54654) | [PR #54692](https://github.com/qgis/QGIS/pull/54692) | Није доступно |
| Brojčano polje razmaka kolona legende ne dozvoljava više od 99,99 jedinica | [#54682](https://github.com/qgis/QGIS/issues/54682) | [PR #54709](https://github.com/qgis/QGIS/pull/54709) | Није доступно |
| Greška geometrije SpatiaLite baze | [#54662](https://github.com/qgis/QGIS/issues/54662) | [PR #54734](https://github.com/qgis/QGIS/pull/54734) | Није доступно |
| Deljenje MultiLineString geometrija daje neobične rezultate | [#54155](https://github.com/qgis/QGIS/issues/54155) | [PR #54744](https://github.com/qgis/QGIS/pull/54744) | [PR #54851](https://github.com/qgis/QGIS/pull/54851) |
| Posle otvaranja projekta i svojstava sloja i njihovog zatvaranja, QGIS smatra da ima izmena | [#54741](https://github.com/qgis/QGIS/issues/54741) | [PR #54757](https://github.com/qgis/QGIS/pull/54757) | Није доступно |
| Polje širine tabele atributa rasporeda koristi regionalna podešavanja samo tokom uređivanja | [#54204](https://github.com/qgis/QGIS/issues/54204) | [PR #54769](https://github.com/qgis/QGIS/pull/54769) | [PR #54781](https://github.com/qgis/QGIS/pull/54781) |
| Upravljač izvorima — pregledač: nedostaju dugmad Zatvori i Pomoć | [#54171](https://github.com/qgis/QGIS/issues/54171) | [PR #54770](https://github.com/qgis/QGIS/pull/54770) | Није доступно |
| Port 0 u OAuth2 povratnom URI-ju | [#54562](https://github.com/qgis/QGIS/issues/54562) | Nije moguće reprodukovati | Није доступно |
| QGIS se ruši pri istovremenom uređivanju više objekata sa poljem veze vrednosti | [#54164](https://github.com/qgis/QGIS/issues/54164) | [PR #54889](https://github.com/qgis/QGIS/pull/54889) | Treba uraditi |
| Pad pri radu sa dupliranim legendama rasporeda | [#52268](https://github.com/qgis/QGIS/issues/52268) | [PR #54947](https://github.com/qgis/QGIS/pull/54947) |  |
| QGIS ne uspeva da zatraži više WMS slojeva | [#55042](https://github.com/qgis/QGIS/issues/55042) | [PR #55064](https://github.com/qgis/QGIS/pull/55064) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault (Spatialys)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| qgsgeos.cpp: ispravka upozorenja -Wunused-variable | neprijavljeno | [PR #54612](https://github.com/qgis/QGIS/pull/54612) | Није доступно |
| qgsvirtualpointcloudprovider.cpp: dodavanje nedostajuće inicijalizacije promenljive | neprijavljeno | [PR #54613](https://github.com/qgis/QGIS/pull/54613) | Није доступно |
| OAPIF ne poštuje obuhvat prikaza | [QGIS korisnička dopisna lista](https://lists.osgeo.org/pipermail/qgis-user/2023-September/053400.html) | [PR #54617](https://github.com/qgis/QGIS/pull/54617) | [PR #54792](https://github.com/qgis/QGIS/pull/54792) |
| Da li QGIS zahteva jedinice „m” za promenljive koordinata projekcije u netCDF/CF datoteci? | [QGIS korisnička dopisna lista](https://lists.osgeo.org/pipermail/qgis-user/2023-September/053413.html) | [GDAL PR 8407](https://github.com/OSGeo/gdal/pull/8407) | Није доступно |
| Sintaksna greška zbog == umesto = za poređenje u WHERE klauzuli | [#54608](https://github.com/qgis/QGIS/issues/54608) | Već ispravljeno | Ne mogu da se upišu dodatni slojevi u postojeći FGDB |
| Dodavanje minimalnih CRS informacija u SQLite izvoze | [#54560](https://github.com/qgis/QGIS/issues/54560) | [PR #54630](https://github.com/qgis/QGIS/pull/54630) | [PR #54715](https://github.com/qgis/QGIS/pull/54715) |
| Složeni atributi OGC API Feature-Items imaju prazan sadržaj | [#54275](https://github.com/qgis/QGIS/issues/54275) | [PR #54631](https://github.com/qgis/QGIS/pull/54631) | [PR #54679](https://github.com/qgis/QGIS/pull/54679) |
| GPX dobavljač: nedostaje element pri uvozu GPX-a | [#54119](https://github.com/qgis/QGIS/issues/54119) | [PR #54632](https://github.com/qgis/QGIS/pull/54632) | Није доступно |
| Čuvanje izmena velikih vektorskih slojeva je sporo | [#53043](https://github.com/qgis/QGIS/issues/53043) | [PR #54633](https://github.com/qgis/QGIS/pull/54633) | Није доступно |
| QgsVectorLayerSaveAsDialog: isključivanje dodavanja sačuvane datoteke na kartu pri izboru PGDump drajvera (refs #54548) | [PR #54647](https://github.com/qgis/QGIS/pull/54647) | [PR #54647](https://github.com/qgis/QGIS/pull/54647) | Nije vredno |
| Neispravno prostorno filtriranje višedelnih poligona shapefile skupa | [GDAL issue 8481](https://github.com/OSGeo/gdal/issues/8481) | Nije greška |  |
| QGIS ne pronalazi poligon klikom na novonapravljeni deo višedelne geometrije | [#54537](https://github.com/qgis/QGIS/issues/54537) | [PR #54761](https://github.com/qgis/QGIS/pull/54761) | [PR #54782](https://github.com/qgis/QGIS/pull/54782) |
| QGIS ne pronalazi poligon klikom na novonapravljeni deo višedelne geometrije | [#54537](https://github.com/qgis/QGIS/issues/54537) | [GDAL PR 8483](https://github.com/OSGeo/gdal/pull/8483) | [GDAL PR 8503](https://github.com/OSGeo/gdal/pull/8503) |
| Izvoz praznih tabela ili slojeva u tabelarni dokument pravi XLSX sa greškama | [#42945](https://github.com/qgis/QGIS/issues/42945) | [GDAL PR 8484](https://github.com/OSGeo/gdal/pull/8484) | [GDAL PR 8515](https://github.com/OSGeo/gdal/pull/8515) |
| Pogrešan izvoz graničnog okvira kada objekat prelazi 180. meridijan | [#42827](https://github.com/qgis/QGIS/issues/42827) | [GDAL PR 8485](https://github.com/OSGeo/gdal/pull/8485) | Nije vredno |
| QgsVectorDataProvider.changeAttributeValues() vraća True i kada ne uspe | [#54816](https://github.com/qgis/QGIS/issues/54816) | [PR #54905](https://github.com/qgis/QGIS/pull/54905) | [PR #54909](https://github.com/qgis/QGIS/pull/54909) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Paul Blottiere (Hytech-imaging)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Ispravka greške segmentacije transformacije koordinata | neprijavljeno | [PR #54609](https://github.com/qgis/QGIS/pull/54609) | Није доступно |
| Pogrešno iscrtavanje za HIGHLIGHT_LABEL_ROTATION preko 89° | [#54598](https://github.com/qgis/QGIS/issues/54598) | [PR #54667](https://github.com/qgis/QGIS/pull/54667) | Није доступно |
| Tekst veze sa bazom vidljiv je na traci poruka i u dnevnicima | [#54437](https://github.com/qgis/QGIS/issues/54437) | [PR #54650](https://github.com/qgis/QGIS/pull/54650) | Није доступно |
| Uloga sesije PostGIS veze ne zadržava se | [#54638](https://github.com/qgis/QGIS/issues/54638) | [PR #54681](https://github.com/qgis/QGIS/pull/54681) | Није доступно |
| Primeri se instaliraju serverskom izgradnjom, i to na pogrešno mesto | [#54423](https://github.com/qgis/QGIS/issues/54423) | [PR #54708](https://github.com/qgis/QGIS/pull/54708) | Није доступно |
| Alatka tačaka u putanju ruši QGIS | [#54686](https://github.com/qgis/QGIS/issues/54686) | [PR #54710](https://github.com/qgis/QGIS/pull/54710) | [PR #54784](https://github.com/qgis/QGIS/pull/54784) |
| QGS/QGZ projekat ne čuva ispravno simboliku mreže | [#54384](https://github.com/qgis/QGIS/issues/54384) | [PR #54711](https://github.com/qgis/QGIS/pull/54711) | Није доступно |
| Beskrajna petlja kada se profil crta van obuhvata sloja | [#54349](https://github.com/qgis/QGIS/issues/54349) | [PR #54745](https://github.com/qgis/QGIS/pull/54745) | Није доступно |
| Server: nije moguće uključiti WFS3 ažuriranje PUT/PATCH za slojeve bez geometrije | [#46119](https://github.com/qgis/QGIS/issues/46119) | [PR #54789](https://github.com/qgis/QGIS/pull/54789) | Није доступно |
| Zaštita opcije -of u GDAL komandi grupne obrade | [#54122](https://github.com/qgis/QGIS/issues/54122) | [PR #54800](https://github.com/qgis/QGIS/pull/54800) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Paul Blottiere (Hytech-imaging)](https://hytech-imaging.fr/)
### Mogućnost: Ispravke grešaka koje je uradio Sandro Santilli (strk)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Ispis null QgsRectangle pravougaonika kao EMPTY u WKT-u | neprijavljeno | [PR #54831](https://github.com/qgis/QGIS/pull/54831) | Није доступно |
| Ispravka odnosa stranica u QgsLayoutItemMap::zoomToExtent | neprijavljeno | [PR #54827](https://github.com/qgis/QGIS/pull/54827) | Није доступно |
| Ne uključivati BoundingBox u GetFeatureInfo kada je null | neprijavljeno | [PR #54858](https://github.com/qgis/QGIS/pull/54858) | Није доступно |
| Pokretanje provere pravopisa i ljuske kad je moguće, inače upozorenje | neprijavljeno | [PR #54847](https://github.com/qgis/QGIS/pull/54847) | Није доступно |
| Prilagođavanje rada sa null pravougaonikom | neprijavljeno | [PR #54872](https://github.com/qgis/QGIS/pull/54872) | Није доступно |
| Provera pravopisa samo promenjenih datoteka u prepare_commit.sh | neprijavljeno | [PR #54893](https://github.com/qgis/QGIS/pull/54893) | Није доступно |
| Ispravka prepare_commit.sh | neprijavljeno | [PR #54918](https://github.com/qgis/QGIS/pull/54918) | Није доступно |
| Ispravka računanja obuhvata u QgsSpatiaLiteProvider | neprijavljeno | [PR #54917](https://github.com/qgis/QGIS/pull/54917) | Није доступно |
| Ne forsirati opširan izlaz mingw izgradnje | [#54932](https://github.com/qgis/QGIS/issues/54932) | [PR #54924](https://github.com/qgis/QGIS/pull/54924) | Није доступно |
| Jasniji tekstualni ispis praznog QgsBookmark | neprijavljeno | [PR #54923](https://github.com/qgis/QGIS/pull/54923) | Није доступно |
| Ispravka obuhvata u QgsAFSProvider | neprijavljeno | [PR #54944](https://github.com/qgis/QGIS/pull/54944) | Није доступно |
| Dodavanje cilja izgradnje `tags` | neprijavljeno | [PR #54948](https://github.com/qgis/QGIS/pull/54948) | Није доступно |
| Podrška null pravougaonicima u QgsExtentWidget::outputExtent | neprijavljeno | [PR #54953](https://github.com/qgis/QGIS/pull/54953) | Није доступно |
| Podrška null vrednostima u QgsRectangle grow() i include() | neprijavljeno | [PR #54955](https://github.com/qgis/QGIS/pull/54955) | Није доступно |
| Dodavanje QgsRectangle::setNull() i označavanje setMinimal() kao zastarelog | neprijavljeno | [PR #54934](https://github.com/qgis/QGIS/pull/54934) | Није доступно |
| Podrška null pravougaoniku u QgsRectangle::buffered | neprijavljeno | [PR #54967](https://github.com/qgis/QGIS/pull/54967) | Није доступно |
| Ispravka obuhvata u QgsVirtualLayerProvider | neprijavljeno | [PR #54976](https://github.com/qgis/QGIS/pull/54976) | Није доступно |
| Dodavanje privremene statičke metode QgsRectangle::createNull() | neprijavljeno | [PR #55008](https://github.com/qgis/QGIS/pull/55008) | Није доступно |
| Ispravka testRegisterFeatureUnprojectible korišćenjem važećeg obuhvata | neprijavljeno | [PR #55011](https://github.com/qgis/QGIS/pull/55011) | Није доступно |
| QgsGeometry::boundingBox vraća null pravougaonik za null geometriju | neprijavljeno | [PR #55012](https://github.com/qgis/QGIS/pull/55012) | Није доступно |
| QgsGeometry::fromRect(NULL RECT) vraća null geometriju | neprijavljeno | [PR #54954](https://github.com/qgis/QGIS/pull/54954) | Није доступно |
| Rectangle(0,0,0,0) više se ne smatra null vrednošću, kao ni Rectangle(1,1,1,1) | [#45563](https://github.com/qgis/QGIS/issues/45563) | [PR #54646](https://github.com/qgis/QGIS/pull/54646) | Није доступно |
| Pokretanje doxygen provere rasporeda u prepare-commit kada je moguće | neprijavljeno | [PR #54936](https://github.com/qgis/QGIS/pull/54936) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Sandro Santilli (strk)](http://strk.kbt.io/)
### Mogućnost: Ispravke grešaka koje je uradio Jean Felder (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| qgs3daxissettings: ispravno čitanje odnosa prikaza sačuvanog projekta | neprijavljeno | [PR #54870](https://github.com/qgis/QGIS/pull/54870) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jean Felder (Oslandia)](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson (North Road)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Ne prikazivati pomoć algoritama koji ne rade u qgis_process | [#54914](https://github.com/qgis/QGIS/issues/54914) | [PR #54920](https://github.com/qgis/QGIS/pull/54920) | Na čekanju |
| Ispravke padova uređivača rasporeda | [#52079](https://github.com/qgis/QGIS/issues/52079) | [PR #54907](https://github.com/qgis/QGIS/pull/54907) | Previše nametljivo |
| Ispravka prilagođavanja veličine oznake rasporeda tekstu | neprijavljeno | [PR #54896](https://github.com/qgis/QGIS/pull/54896) | Na čekanju |
| Ispravka promene vidljivosti grupe koja resetuje režime mešanja maski podređenih slojeva | [#53088](https://github.com/qgis/QGIS/issues/53088) | [PR #54897](https://github.com/qgis/QGIS/pull/54897) | Није доступно |
| Ispravno isticanje identifikacije veoma providnih simbola | [#54830](https://github.com/qgis/QGIS/issues/54830) | [PR #54864](https://github.com/qgis/QGIS/pull/54864) | [PR #54883](https://github.com/qgis/QGIS/pull/54883) |
| Ispravka karata rasporeda koje prisilno rasterizuju ceo raspored kada stavka ima providnost | neprijavljeno | [PR #54882](https://github.com/qgis/QGIS/pull/54882) | Previše nametljivo |
| Ispravka pada dijaloga spajanja objekata kada polje ima ograničenje jedinstvenosti | [#54856](https://github.com/qgis/QGIS/issues/54856) | [PR #54862](https://github.com/qgis/QGIS/pull/54862) | [PR #54878](https://github.com/qgis/QGIS/pull/54878) |
| Ispravka početnog zuma prozora uređivača rasporeda | [#44421](https://github.com/qgis/QGIS/issues/44421) | [PR #54849](https://github.com/qgis/QGIS/pull/54849) | [PR #54880](https://github.com/qgis/QGIS/pull/54880) |
| Ispravka zastoja pri izvozu 3D karata | [#50067](https://github.com/qgis/QGIS/issues/50067) | [PR #54845](https://github.com/qgis/QGIS/pull/54845) | Previše rizično |
| Ispravka poluprovidnih oznaka rasporeda koje ne reaguju odmah na izmene | neprijavljeno | [PR #54839](https://github.com/qgis/QGIS/pull/54839) | [PR #54863](https://github.com/qgis/QGIS/pull/54863) |
| Ispravka pada pri otvaranju svojstava rastera sa neispravnim izvorom | [#49176](https://github.com/qgis/QGIS/issues/49176) | [PR #54812](https://github.com/qgis/QGIS/pull/54812) | [PR #54838](https://github.com/qgis/QGIS/pull/54838) |
| Ispravka izuzetka izvršavanja SQL-a | [#54833](https://github.com/qgis/QGIS/issues/54833) | [PR #54837](https://github.com/qgis/QGIS/pull/54837) | [PR #54842](https://github.com/qgis/QGIS/pull/54842) |
| Čišćenje svih dijaloga svojstava slojeva pregledača pre izlaska | [#39094](https://github.com/qgis/QGIS/issues/39094) | [PR #54808](https://github.com/qgis/QGIS/pull/54808) | [PR #54822](https://github.com/qgis/QGIS/pull/54822) |
| Sprečavanje gubitka atributa pri izračunavanju polja | [#47385](https://github.com/qgis/QGIS/issues/47385) | [PR #54815](https://github.com/qgis/QGIS/pull/54815) | [PR #54879](https://github.com/qgis/QGIS/pull/54879) |
| Ispravka pada pri prelasku između slojeva koji se mogu i ne mogu uređivati | [#54802](https://github.com/qgis/QGIS/issues/54802) | [PR #54813](https://github.com/qgis/QGIS/pull/54813) | Није доступно |
| Ispravka QgsField::ConfigurationFlag::None koji izaziva sintaksnu grešku pri pokretanju PyQGIS-a | neprijavljeno | [PR #54809](https://github.com/qgis/QGIS/pull/54809) | Није доступно |
| Obrada sql=\'\' ili sql=\"\" kao praznog SQL teksta umesto literala \'\' / \"\" | [#53736](https://github.com/qgis/QGIS/issues/53736) | [PR #54806](https://github.com/qgis/QGIS/pull/54806) | [PR #54826](https://github.com/qgis/QGIS/pull/54826) |
| Ispravka pada pri zatvaranju QGIS-a ili otvaranju projekta dok su određene stranice simbola otvorene u panelu stila | neprijavljeno | [PR #54749](https://github.com/qgis/QGIS/pull/54749) | Previše nametljivo |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Ispravke grešaka koje je uradio Julien Cabieces (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Maskiranje SVG simbolom ne radi | [#54926](https://github.com/qgis/QGIS/issues/54926) | [PR #54927](https://github.com/qgis/QGIS/pull/54927) |  |
| Greška stepenovane simbolike francuskog QGIS-a 3.28.10 | [#54549](https://github.com/qgis/QGIS/issues/54549) | [PR #54943](https://github.com/qgis/QGIS/pull/54943) | [PR #54963](https://github.com/qgis/QGIS/pull/54963) |
| QGIS se ruši pri poništavanju pomeranja elemenata rasporeda | [#52740](https://github.com/qgis/QGIS/issues/52740) | [PR #54959](https://github.com/qgis/QGIS/pull/54959) | [PR #54969](https://github.com/qgis/QGIS/pull/54969) |
| QGIS se ruši pri PDF izvozu rasporeda sa ispunom nasumičnim tačkama | [#54065](https://github.com/qgis/QGIS/issues/54065) | Problem u poly2tri <https://github.com/jhasse/poly2tri/issues/55> |  |
| Izraz oznake duži od 32767 znakova postaje neispravan posle povratka iz uređivača u svojstva sloja | [#54141](https://github.com/qgis/QGIS/issues/54141) | [PR #55051](https://github.com/qgis/QGIS/pull/55051) | [PR #55052](https://github.com/qgis/QGIS/pull/55052) |
| Uključivanje notify/listen ruši QGIS | [#54260](https://github.com/qgis/QGIS/issues/54260) | [PR #55062](https://github.com/qgis/QGIS/pull/55062) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces (Oslandia)](https://oslandia.com/)

{{<content-end >}}
