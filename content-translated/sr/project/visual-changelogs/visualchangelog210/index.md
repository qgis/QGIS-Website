---
HasBanner: false
draft: false
releaseDate: '2015-06-26'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 2.10
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 2.10{#changelog210 }
Datum objavljivanja: 2015-06-26

Ovo je dnevnik izmena sledećeg izdanja QGIS-a, verzije 2.10.0 „Pisa”, nazvane po gradu domaćinu našeg sastanka programera u martu 2010.

**Najnovije izdanje**

Ovo je sledeće izdanje u našem ciklusu objavljivanja na četiri meseca. Pruža rani pristup novim mogućnostima na kojima smo radili i predstavlja najnovija dostignuća razvoja QGIS-a. Ako radite u produkcionom okruženju i želite opreznije uvođenje novih mogućnosti korisnicima, nudimo i dugoročno podržano izdanje QGIS-a (LTR). Trenutno LTR izdanje je 2.8.2 i dostupno je na [download.qgis.org](http://download.qgis.org). LTR izdanja dobijaju prenete ispravke grešaka godinu dana, a skup mogućnosti ostaje nepromenjen: dodaju se samo ispravke i sitna ažuriranja. Mogućnosti iz QGIS-a 2.10 „Pisa” biće uključene u sledeće LTR izdanje, planirano za 2016, pa ovo izdanje pruža odličnu priliku da proverite novine koje će u njega ući.

**Nove mogućnosti u QGIS-u 2.10 „Pisa”**

QGIS 2.10.0 sadrži mnoge odlične nove mogućnosti, dorade i unapređenja koja najpopularniji slobodni desktop GIS čine još bogatijim i korisnijim. Svaka nova softverska mogućnost donosi i mogućnost novih grešaka. Ako naiđete na problem sa ovim izdanjem, prijavite ga [u sistemu za praćenje grešaka QGIS-a](http://hub.qgis.org).

**Zahvalnice**

Želimo da zahvalimo programerima, autorima dokumentacije, testerima i svim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da to rade.

QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili se drugačije uključite u unapređivanje QGIS-a, posetite [qgis.org](https://qgis.org) i pridružite nam se!

Na kraju zahvaljujemo našim zvaničnim sponzorima na neprocenjivoj finansijskoj podršci projektu:
- **ZLATNI sponzor:** [Asia Air Survey, Japan,](http://www.asiaairsurvey.com/)
- SREBRNI sponzor: [Sourcepole AG, Švajcarska](http://www.sourcepole.com/)
- SREBRNI sponzor: [Pokrajina Forarlberg, Austrija](http://www.vorarlberg.at/)
- SREBRNI sponzor: [Uprava za javne radove, Irska, Irska](http://www.opw.ie/)
- SREBRNI sponzor: [Univerzitet nauke i tehnologije AGH, Krakov, Poljska](http://www.agh.edu.pl/en)
- BRONZANI sponzor: [www.molitec.it, Italija](http://www.molitec.it/)
- BRONZANI sponzor: [www.argusoft.de, Nemačka](http://www.argusoft.de)
- BRONZANI sponzor: [www.openrunner.com, Francuska](http://www.openrunner.com)
- BRONZANI sponzor: [GKG Kassel,(Dr.-Ing. Claas Leiner), Nemačka](http://www.gkg-kassel.de/)
- BRONZANI sponzor: [Customer Analytics, SAD](http://www.customeranalytics.com/)
- BRONZANI sponzor: [Urbsol, Australija](http://www.urbsol.com.au/)
- BRONZANI sponzor: [MappingGIS, Španija](http://www.mappinggis.com/)
- BRONZANI sponzor: [Lutra Consulting, Ujedinjeno Kraljevstvo](http://www.lutraconsulting.co.uk/)
- BRONZANI sponzor: [ADLARES GmbH, Nemačka](http://www.adlares.com/)
- BRONZANI sponzor: [Avioportolano Italia, Italija](http://www.avioportolano.it/)
- BRONZANI sponzor: [GeoSynergy, Australija](http://www.geosynergy.com.au/)
- BRONZANI sponzor: [Gaia3D, Južna Koreja](http://www.gaia3d.com/)
- BRONZANI sponzor: [Kraljevska opština Vindzor i Mejdenhed, Ujedinjeno Kraljevstvo](http://www.rbwm.gov.uk/)
- BRONZANI sponzor: [Chartwell Consultants Ltd, Kanada](http://www.chartwell-consultants.com/)
- BRONZANI sponzor: [Trage Wegen vzw, Belgija](http://www.tragewegen.be/)
- BRONZANI sponzor: [GIS-Support, Poljska](http://www.gis-support.com/)
- BRONZANI sponzor: [GIS3W, Italija](http://www.gis3w.it/)
- BRONZANI sponzor: [GFI - Gesellschaft fr Informations technologie mbH, Nemačka](http://www.gfi-gis.de/)
- BRONZANI sponzor: [Fakultet geologije, geofizike i zaštite životne sredine Univerziteta nauke i tehnologije AGH, Poljska](http://www.wggios.agh.edu.pl/en)

Aktuelni spisak donatora koji su projektu uplatili veće ili manje novčane priloge nalazi se na našoj [listi donatora](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Ako želite da postanete zvanični sponzor projekta, dodatne informacije potražite na [stranici o sponzorstvu](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Sponzorisanje QGIS-a pomaže nam da finansiramo polugodišnje sastanke programera, održavamo infrastrukturu projekta i plaćamo ispravljanje grešaka.

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Опште
### Mogućnost: Parametri spajanja sada se mogu uređivati
Parametri spajanja, poput prefiksa ili kolona za spajanje, sada se mogu uređivati i posle uspostavljanja spoja. Ranije je bilo neophodno obrisati i ponovo napraviti ceo spoj.

![image14](images/entries/bb09241b7b997dfa07942ee5172ad466ebb777f7.webp)
### Mogućnost: Slojevi sa spojevima sada se mogu filtrirati
Pre verzije 2.10 sloj nije mogao da se filtrira ako je imao makar jedan spoj. Sada je filtriranje moguće, ali samo prema kolonama iz izvorne glavne tabele.

![image15](images/entries/a2a93d4e621c1a2cfd976f3b0ec9673739aafda3.webp)
### Mogućnost: Opšta unapređenja
Pored brojnih stavki navedenih u nastavku, uvedena su i sledeća unapređenja:
- Podrška za slojeve oblaka tačaka u PostGIS-u
- Unapređene trake ikonica i ikonice u usidrivim vidžetima, radi manjeg zauzeća ekrana i boljeg izgleda na OSX-u
- Unapređenja dodatka i dobavljača GRASS
- Podrška za nelatinična pisma kod zakrivljenih oznaka
- Znatno unapređene i pouzdanije alatke rasterskog kalkulatora i georeferencera
- Unapređen interfejs i tok rada u prozoru svojstava oznaka definisanih podacima

![image16](images/entries/db0cb94196fd524d93236131418f6e5f3bbf6f25.webp)
### Mogućnost: Bolje upravljanje mogućim prepisivanjem projektnih datoteka
QGIS 2.10 sada upozorava pri pokušaju čuvanja projekta ako se datum poslednje izmene učitane projektne datoteke promenio. To je korisno kada više korisnika ili sesija ima otvorenu istu datoteku i pokušava da sačuva izmene u njoj.

**Ovu mogućnost je razvio:** [Jürgen Fischer (norBIT)](http://www.norbit.de/)

![image17](images/entries/c30c07afc9123db564b766339daefe53af3cd348.webp)
### Mogućnost: Novi mehanizam za geometrije
QGIS 2.10 ima novi mehanizam za geometrije. Za sada u korisničkom interfejsu uglavnom nećete primetiti velike razlike, ali time se postavlja temelj za mnogo bogatije prostorne mogućnosti u budućnosti. Nova realizacija podržava tipove zakrivljenih geometrija, pa se, na primer, kružni tok može predstaviti krugom umesto poligonom od segmenata koji liči na krug. U osnovi sistema podržane su i z/m vrednosti u geometrijama. Za korišćenje krivih u QGIS-u potreban je PostGIS ili slično skladište podataka koje podržava zakrivljene geometrije. Ako želite da isprobate, u svojoj PostGIS bazi možete uraditi jednostavnu vežbu poput ove:

    -- Table: curves DROP TABLE curves;
    CREATE TABLE curves (
       id bigserial NOT NULL,
       geometry geometry(CURVEPOLYGON, 4326),
       name text,
       CONSTRAINT p_key PRIMARY KEY (id)
       );
    
    INSERT INTO curves VALUES ( 1, st_geomfromtext(
       'CURVEPOLYGON(CIRCULARSTRING(1 1,1 2, 2 2, 2 1, 1 1))', 4326), 'test');
    
Zatim dodajte sloj `curves` u projekat.

**Ovu mogućnost je razvio:** [Marco Hugentobler (Sourcepole AG)](http://www.sourcepole.ch/)

**Razvoj ove mogućnosti finansirao je:** [kanton Zoloturn, Švajcarska](http://www.sogis.ch/)

![image18](images/entries/4f070e4075b4703edb40d8cb91d5fb527d1d3a93.webp)
## Alatke za analizu
### Mogućnost: Novi usidrivi vidžet sa statističkim pregledom
Može da prikaže zbirne statistike, na primer srednju vrednost i standardnu devijaciju, za polje ili izraz iz vektorskog sloja ili izabranih objekata. Dostupan je u novom usidrivom panelu koji se uključuje kroz meni `View -> Panels -> Statistics`. Imajte u vidu da statistike možete generisati samo za **vektorske slojeve** sa **numeričkom kolonom**.

![image1](images/entries/7d52fdffac5546ea3f39ee4dac5dbe19f961703a.webp)
### Mogućnost: Logaritamske funkcije u rasterskom kalkulatoru
Rasterski kalkulator (`Raster -> Raster Calculator` u QGIS meniju) omogućava matrične operacije nad jednim ili više rasterskih slojeva. U QGIS-u 2.10 sada možete da koristite funkcije `LN` i `LOG10` u rasterskom kalkulatoru.

![image2](images/entries/13c65100ab57ed8f97fa23b08704ca726a7c33da.webp)
### Mogućnost: Nove opcije zonske statistike
Zonska statistika omogućava izdvajanje zbirnih vrednosti piksela ispod poligona. Našoj alatki za zonsku statistiku dodate su sledeće mogućnosti:
- sada možete izabrati statistike koje želite da izračunate
- dodate su nove statistike: medijana, standardna devijacija, minimum, maksimum, raspon, najmanje i najčešće zastupljena vrednost i broj različitih vrednosti
- izbor rasterskog kanala za izračunavanje statistike

Zonska statistika je osnovni dodatak koji se isporučuje sa QGIS instalacionim paketom, ali je podrazumevano isključena. Uključite ga u upravljaču dodacima, pa će se stavka za zonsku statistiku pojaviti u meniju `Raster`.

![image3](images/entries/d86b8eb8a72d26a0fcb0bf043c9189e14a4ae125.webp)
## Претраживач
### Mogućnost: Novi vidžet svojstava u pregledaču
U panelima QGIS pregledača (`View -> Panels -> Browser`) sada možete uključiti vidžet svojstava pri dnu stabla sistema datoteka. Svojstva svakog izvora podataka na koji kliknete prikazuju se u tom panelu. To omogućava brz i praktičan pregled osnovnih informacija o izabranom skupu podataka. Za uključivanje ili isključivanje pregleda svojstava koristite ikonicu `i` pri vrhu panela pregledača.

![image4](images/entries/2f3fed9a32d761418704da2a7da378ba172164da.webp)
### Mogućnost: Nova ikonica pregledača
QGIS pregledač je zasebna, samostalna aplikacija za pregledanje i prikaz dostupnih GIS skupova podataka iz sistema datoteka, veza sa bazama podataka, veb servisima i drugih izvora. U prethodnim izdanjima koristili smo ikonicu veoma sličnu ikonici samog QGIS-a, što je zbunjivalo mnoge korisnike. Da bismo smanjili mogućnost pokretanja pogrešne aplikacije, napravili smo novu ikonicu za QGIS pregledač.

![image5](images/entries/e76e98dffc99404f3cad540c42baebb434a696fe.webp)
## Dobavljači podataka
### Mogućnost: Unapređenja DXF izvoza
DXF izvoz kontinuirano je unapređivan tokom poslednje tri verzije QGIS-a. Ova verzija poboljšava pretvaranje SVG i jednostavnih markera u DXF blokove i ispravlja nekoliko grešaka i problema koji su dovodili do nepotpunih, nečitljivih DXF datoteka. Na snimku ekrana levo je izvorni prikaz u QGIS-u, a desno prikaz izvezene DXF datoteke u Autodesk TrueView-u.

Pogledajte i [ovaj članak na qgis.ch](http://www.qgis.ch/en/projects/dxf-export), koji objašnjava šta je podržano, a šta nije.

**Ovu mogućnost je razvio:** [Jürgen Fischer (norBIT)](http://www.norbit.de/)

**Razvoj ove mogućnosti finansirali su:** opštine Morges, Uster i Vevey i SIGE

![image6](images/entries/b5ee8bd7a3412e429782a5e56954dabee05c36ff.webp)
### Mogućnost: Filteri izraza na strani PostGIS dobavljača
U QGIS-u 2.10 sada možete da filtrirate objekte na serveru baze podataka. Bazi se šalju samo podržani izrazi. Izrazi sa nepodržanim operatorima ili funkcijama automatski se izračunavaju lokalno.

Za korišćenje ove mogućnosti uključite je u `Settings -> Options -> data sources`. Ako je izraz filtera usklađen sa PostgreSQL-om, automatski će se izvršiti na serveru. Mogućnost se može koristiti i kroz Python API, na primer sledećim pozivima.

`QgsFeatureRequest().setFilterExpression( expression )`

or

`QgsVectorLayer::getFeatures( expression )`

![image7](images/entries/4d4076579ecc0b5aace30fa2743f616a9b691a02.webp)
## Upravljanje podacima
### Mogućnost: Virtuelna polja sada se mogu ažurirati
Pre verzije 2.8 bilo je potrebno obrisati i ponovo napraviti virtuelna polja da biste promenili izraz za njihovo izračunavanje. U verziji 2.10 možete otvoriti karticu `Fields` i pritisnuti malo dugme `Expression` da biste otvorili uređivač izraza i ažurirali izraz virtuelnog polja.

**Ovu mogućnost je razvio:** [Matthias Kuhn (OpenGIS)](http://www.opengis.ch/)

**Razvoj ove mogućnosti finansirao je:** [grad Uster, Švajcarska](http://gis.uster.ch/)

![image8](images/entries/f45d5a4447f28d96a2c5c4cc6c27b84285096a02.webp)
### Mogućnost: Tekstualni unos sa automatskim dopunjavanjem u vidžetu veze vrednosti
Vidžet veze vrednosti za vektorske slojeve (`Layer -> Properties -> Fields -> Edit Widget -> Value Relation`) sada se može podesiti da automatski dopunjava tekst tokom unosa u polje koje pravi na obrascu objekta.

![image9](images/entries/4610dc0ab64a85ae020aeb22b4cbfcc8d45d0df3.webp)
### Mogućnost: Unapređenja upravljača bazama podataka
Upravljač bazama podataka ima dve nove mogućnosti:

**Za učitavanje upita kao sloja više nije potrebna jedinstvena celobrojna kolona**

Za učitavanje SQL upita kao QGIS sloja više nije potrebna kolona sa jedinstvenim celobrojnim vrednostima. Umesto nje koristiće se automatski rastuća vrednost.

**Ugrađeni alat za sastavljanje SQL upita**

Novi prozor upravljača bazama olakšava sastavljanje SQL upita pomoću vidžeta u kojima korisnik bira nazive tabela, kolona i funkcija. Prenet je iz dodatka QSpatialite i radi sa dobavljačima PostGIS i Spatialite.

**Razvoj ovih mogućnosti finansiralo je**: MEDDE (francusko Ministarstvo održivog razvoja)

**Ove mogućnosti razvili su**: Hugo Mercier / Oslandia

![image10](images/entries/f5ad9f81ac37ff4dcfa754f83d23c2700ad4c9f8.webp)
### Mogućnost: Ulančavanje filtera u vidžetu reference relacije
Vidžeti reference relacije omogućavaju izbor povezanih zapisa iz drugih tabela. Elementi se mogu izabrati grafički na karti ako povezani objekat ima geometriju ili izborom povezanog identifikatora. Radi lakšeg neprostornog izbora sada je moguće suziti dostupne opcije filterima, ulančanim ili nezavisnim. Kod nezavisnih filtera izbori se kombinuju operatorom „AND” da bi se odredile dostupne opcije. Ako je uključeno ulančavanje, filteri se postupno sužavaju: svaki prikazuje samo zapise koji odgovaraju prethodnom filteru. To je korisno pri izboru iz hijerarhijskih podataka, poput Grad — Ulica — Broj.

**Ovu mogućnost je razvio:** [Matthias Kuhn (OpenGIS)](http://www.opengis.ch/)

**Razvoj ove mogućnosti finansirao je:** [SIGE](http://www.sige.ch/)

![image11](images/entries/fd0d2e726135033e8e5a61b8a718535074a2ac0c.webp)
## Дијаграми
### Mogućnost: Unapređenja dijagrama
Dijagrami u QGIS-u omogućavaju postavljanje malih kružnih dijagrama ili histograma preko objekata na karti. U ovom izdanju podrška za dijagrame dobila je sledeća unapređenja:
- Dijagrami se mogu isključiti bez gubitka podešavanja
- Dodato je polje za potvrdu kojim se dijagrami sloja uvek prikazuju
- Korisnički interfejs dijagrama je osvežen radi jednostavnijeg i pristupačnijeg dijaloga
- Klase dijagrama sada se prikazuju u legendi sloja

![image12](images/entries/cc5753de0538c89e3231f18c7ce62c7bc0afa5e8.webp)
## Digitalizacija
### Mogućnost: Unapređena alatka za rotiranje geometrije
Alatka za rotiranje geometrije je napredna alatka za digitalizaciju koja omogućava proizvoljno rotiranje geometrije objekta. Dobila je sledeća unapređenja:
- sada možete koristiti numerički unos pri rotiranju na karti
- uglove možete podesiti pomoću kombinovanog polja
- dodata je podrška za prijanjanje na uglove (neposredno uključena pri `using`shift + click\`\`)
- oslonac rotacije definiše se kombinacijom `CTRL+click`, umesto pomeranjem miša

![image13](images/entries/7ff32dd8c7ead358f9ffab4576dff33503154eb2.webp)
## Postavljanje oznaka
### Mogućnost: Poravnanje višerednih oznaka prema tački
U ovom režimu poravnanje teksta oznake zavisi od njenog konačnog položaja u odnosu na tačku. Na primer, oznaka levo od tačke biće poravnata udesno, a oznaka desno od tačke ulevo. To znatno poboljšava izgled višerednih oznaka tačkastih slojeva.

![image19](images/entries/851e7234a9509e2452dee69939d9de933a8bb90a.webp)
## Uređivač rasporeda karte
### Mogućnost: Režim dimenzionisanja razmernika prema željenoj širini
U prethodnim verzijama QGIS-a grafički razmernici bili su nezgodni kada je raspon mogućih razmera bio velik. Razmernik bi brzo postao preširok ili preuzak, pa je posle svake promene razmere trebalo ručno prilagoditi veličinu segmenata, odnosno broj jedinica po segmentu. Zbog toga se praktično nisu mogli koristiti pri serijskom štampanju atlasa ili sa QGIS serverom kada konačna razmera karte nije poznata. U QGIS-u 2.10 sada se mogu zadati najmanja i najveća dužina segmenta u milimetrima, a QGIS automatski prilagođava broj jedinica po segmentu, zadržavajući zaokružene vrednosti.

Ne zaboravite da podesite i poravnanje razmernika, naročito ako želite da bude centriran ili poravnat udesno!

**Ovu mogućnost je razvio:** [Sandro Mani (Sourcepole AG)](http://www.sourcepole.ch/)

**Razvoj ove mogućnosti finansirao je:** [kanton Glarus, Švajcarska](http://geo.gl.ch/)

![image20](images/entries/d435d4f94cf3d70a97c8d373aa08c28f8685defd.webp)
## Mogućnosti programiranja
### Mogućnost: Unapređenja za programere
Uveli smo niz promena i unapređenja zanimljivih programerima:
- Minimalnu zahtevanu verziju Qt4 podigli smo na 4.8. Qt4 je jedan od glavnih C++ skupova alatki i biblioteka koje koristimo za izradu QGIS-a.
- Nova klasa `QgsStatisticalSummary` za izračunavanje statistike iz liste brojeva.
- Omogućena je promena izvora podataka vektorskog sloja.
- Implicitno deljenje klasa: `QgsField`, `QgsFields`, `QgsDataDefined`, `QgsFeature`, `QgsGeometry`.
- Dodaci sada mogu praviti sopstvene stavke u vidžetu pregledača pomoću dve nove klase: `QgsDataItemProvider` i `QgsDataItemProviderRegistry`.

![image21](images/entries/c702d89260cbab35323c052a15ab5c5728fc7115.webp)
## QGIS Server
### Mogućnost: Parametar tolerancije u WMS GetFeatureInfo zahtevima
Pri korišćenju WMS slojeva koje pruža QGIS Server sada možete odrediti na kojoj udaljenosti od mesta klika GetFeatureInfo zahtevi treba da traže objekte. To je važno na mobilnim uređajima, na kojima je teže precizno izabrati objekat. Pre ove mogućnosti bilo je praktično nemoguće identifikovati tačkaste i linijske objekte na mobilnom uređaju sa QGIS serverom. U GetFeatureInfo zahteve možete dodati sledeće parametre:

FI_POINT_TOLERANCE=16&FI_LINE_TOLERANCE=8&FI_POLYGON_TOLERANCE=4

i prilagoditi vrednosti tolerancije u pikselima svojim potrebama.

**Ovu mogućnost je razvio:** [Marco Hugentobler (Sourcepole AG)](http://www.sourcepole.ch/)

**Razvoj ove mogućnosti finansirao je:** [grad Uster, Švajcarska](http://gis.uster.ch/)

![image22](images/entries/29470cc51906dffe3a96d3e17a7e8c83b4504a18.webp)
## Симбологија
### Mogućnost: Usklađivanje kategorija sa postojećim stilovima
Dodate su opcije u naprednom meniju kategorisanog iscrtavača za dodeljivanje simbolima kategorija odgovarajućih simbola istog naziva iz biblioteke stilova ili XML datoteke stilova.

![image23](images/entries/c3fe0d0389c267271cbd47b8c44f52ac079961d7.webp)
### Mogućnost: Promena veličine simbola u stepenovanom iscrtavaču
Iscrtavači su podsistem QGIS-a koji omogućava bogate kartografske prikaze podataka. Stepenovani iscrtavač menja simboliku prema vrednosti koja se neprekidno menja u vektorskom sloju. U prethodnim verzijama QGIS-a mogla se menjati samo boja, na primer izborom boje duž preliva. U QGIS-u 2.10 stepenovani iscrtavač sada omogućava promenu veličine *ili* boje. Za tačkaste slojeve možete menjati veličinu tačke, a za linijske širinu linije. Kod poligonskih slojeva i dalje je moguća samo promena boje; promena širine linije još nije podržana.

**Ovu mogućnost je razvio:** [Vincent Mora (Oslandia)](http://www.oslandia.com/)

**Razvoj ove mogućnosti finansirala je:** [Agence de l'eau Adour-Garonne](http://www.eau-adour-garonne.fr/)

![image24](images/entries/1d170efe9ca0c76e971cfe0f1d0adb7c4e14f08f.webp)
### Mogućnost: Nova opcija za sprečavanje automatskog isecanja objekata na obuhvat karte
Ova opcija, dostupna u naprednom meniju simbola, isključuje automatsko isecanje linija i poligona na obuhvat prikaza. U nekim slučajevima takvo isecanje daje nepovoljnu simboliku, na primer kod ispune centroidom, gde centroid uvek mora da bude stvarni centroid objekta.

![image25](images/entries/ecd30b6893fd93d65c95df8f069cc3c3e0fff7be.webp)
### Mogućnost: Skaliranje veličine i rotacija uklonjeni iz naprednog menija
Uklonili smo `SizeScale` i `Rotation` iz `` `Layer -> Properties -> Symbology tab -> Advanced Menu ``. Umesto toga, rotaciju treba zadati *za svaki sloj simbola* pomoću izraza ili polja. Izrazi iz starih projekata pretvaraju se u svojstva **veličine i ugla definisanih podacima** na nivou simbola.

**Ovu mogućnost je razvio:** [Vincent Mora (Oslandia)](http://www.oslandia.com/)

**Razvoj ove mogućnosti finansirala je:** [Agence de l'eau Adour-Garonne](http://www.eau-adour-garonne.fr/)

![image26](images/entries/2e02fb11f0f967b1ea17331d9af3d5a22a63fed1.webp)
### Mogućnost: Svojstva fontovskog markera definisana podacima
Većina svojstava fontovskog markera sada se može definisati podacima, uključujući veličinu, rotaciju i znak markera.

![image27](images/entries/9ffd9d3284adcc85d6434f0b97f2db8974a7f647.webp)
### Mogućnost: Prikaz i izmena stepenovanog iscrtavača pomoću histograma
Stepenovanom iscrtavaču dodata je nova kartica sa interaktivnim histogramom vrednosti dodeljenog polja ili izraza. Pomoću histograma mogu se pomerati i dodavati granice klasa.

**Razvoj ove mogućnosti finansirala je:** [ADUGA](http://www.aduga.org)

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

![image28](images/entries/b519e61b5b50de563203adf8ef35a7c037536332.webp)
### Mogućnost: Izrazi za veličinu, rotaciju i širinu poteza na nivou liste simbola
Veličina i rotacija mogu se definisati izrazom za sve nivoe simbola koji čine marker. Širina se može definisati izrazom za sve simbole koji čine liniju.

Za simbole se generiše legenda različitih veličina. Time se omogućava legenda za višepromenljivu analizu kada se koriste klasifikovane ili stepenovane boje.

Pomoćnik sa pregledom dostupan je preko dugmeta za definisanje podacima i pomaže korisniku da odredi izraz za veličinu. Dostupne su tri metode: Flaneri, površina i poluprečnik.

**Ovu mogućnost je razvio:** [Vincent Mora (Oslandia)](http://www.oslandia.com/)

**Razvoj ove mogućnosti finansirala je:** [Agence de l'eau Adour-Garonne](http://www.eau-adour-garonne.fr/)

![image29](images/entries/30f4392583400a0ed2fbdae3468265b91f39e675.webp)
### Mogućnost: Dinamički efekti za slojeve i slojeve simbola
Dinamički efekti proširuju već bogate kartografske mogućnosti QGIS-a dodavanjem različitih efekata u lanac iscrtavanja. Možete, na primer, postaviti bačenu senku ispod simbola, iskositi ga ili smicati njegov prikaz. Efekti se mogu slagati jedan preko drugog i podesiti da deluju postupno, na dotad iscrtani rezultat, ili nezavisno, ponovnim unošenjem izvorne geometrije u lanac iscrtavanja.

**Napomena**: Ova funkcionalnost namenjena je naprednim korisnicima. Preterana upotreba može znatno usporiti iscrtavanje, pa razmotrite različite profile simbolike za sloj: jedan za izradu konačnih kvalitetnih karata i drugi za radne nacrte.

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

**Razvoj ove mogućnosti finansiran je:** [inicijativom grupnog finansiranja](https://www.kickstarter.com/projects/41633306/a-christmas-gift-for-qgis-live-layer-effects-for-q)

![image30](images/entries/2ce331bd884c14764989c1bc5e3c4d1f80ec588c.webp)

{{<content-end >}}
