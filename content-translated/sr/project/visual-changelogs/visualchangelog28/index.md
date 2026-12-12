---
HasBanner: false
draft: false
releaseDate: '2015-02-20'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 2.8
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 2.8{#changelog28 }
Datum objavljivanja: 2015-02-20

Ovo je dnevnik sledećeg izdanja QGIS-a 2.8 „Wien”. Wien je nemački naziv Beča, domaćina sastanaka programera u novembru 2009. i martu 2014.

**Dugoročno podržano izdanje**

Ovo je posebno, dugoročno podržano izdanje (LTR). Godinu dana dobijaće prenete ispravke grešaka, uz nepromenjen skup mogućnosti: dodaju se samo ispravke i sitna ažuriranja.

LTR pruža stabilnu platformu koja se ređe menja za organizacije koje ne žele da ažuriraju obuku i veštine korisnika češće od jednom godišnje. Uspeh zavisi od podrške korisnika u finansiranju ispravki i od ugovora sa pružaocima podrške koji zahtevaju da se ispravke primene i na LTR i na redovnu razvojnu granu.

Ako vam je LTR važan, razmotrite direktnu podršku QGIS-u ili podstaknite komercijalnog dobavljača da na njemu zasnuje rešenje, kako bi svi koristili stabilnu i stalno unapređivanu platformu. Redovna izdanja na četiri meseca nastavljaju se za one koji žele najnovije mogućnosti.

**Nove mogućnosti**

QGIS 2.8 je poseban i zbog brojnih odličnih novih mogućnosti i unapređenja koja najpopularniji slobodni desktop GIS čine još bogatijim i korisnijim.

Svaka nova softverska mogućnost donosi i mogućnost novih grešaka. Ako naiđete na problem sa ovim izdanjem, prijavite ga [u sistemu za praćenje grešaka QGIS-a](http://hub.qgis.org).

**Zahvalnice**

Želimo da zahvalimo programerima, autorima dokumentacije, testerima i svim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da to rade.

QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili se drugačije uključite u unapređivanje QGIS-a, posetite [qgis.org](https://qgis.org) i pridružite nam se!

Na kraju zahvaljujemo našim zvaničnim sponzorima na neprocenjivoj finansijskoj podršci projektu:
- **ZLATNI sponzor: Asia Air Survey, Japan** <http://www.asiaairsurvey.com/>
- SREBRNI sponzor: [Sourcepole AG, Švajcarska](http://www.sourcepole.com/)
- SREBRNI sponzor: [Pokrajina Forarlberg, Austrija](http://www.vorarlberg.at/)
- SREBRNI sponzor: [Uprava za javne radove, Irska, Irska](http://www.opw.ie/)
- BRONZANI sponzor: [GIS3W, Italija](http://www.gis3w.it/)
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
- BRONZANI sponzor: [Fakultet geologije, geofizike i zaštite životne sredine Univerziteta nauke i tehnologije AGH, Poljska](http://www.wggios.agh.edu.pl/en)

Aktuelna [lista donatora](https://qgis.org/en/site/about/sponsorship.html#list-of-donors) sadrži sve koji su projektu uplatili veće ili manje priloge. Za zvanično sponzorstvo posetite [stranicu o sponzorstvu](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Podrška finansira polugodišnje sastanke programera, održavanje infrastrukture i ispravljanje grešaka.

Ako uživate u QGIS-u, razmotrite doprinos projektu [novcem](https://qgis.org/en/site/getinvolved/donations.html) ili [vremenom i veštinama](https://qgis.org/en/site/getinvolved/index.html)! Podstičemo vas i da podržite [posebnu kampanju](http://blog.vitu.ch/10102014-1046/crowdfunding-initiative-automated-testing) našeg programera za funkcionalan skup testova, kako bismo unapredili proveru kvaliteta i pružili najbolja moguća izdanja.

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Опште
### Mogućnost: Unos izraza u numerička polja
Pri uređivanju atributa u **tabeli ili obrascu** sada se direktno u numerička polja mogu uneti izrazi, poput `5 * 2.5`, koji se automatski izračunavaju.

![](images/entries/e094287244ee1fe161c8ca95951c2d11ca1e6cdd.webp)
### Mogućnost: Uvoz i izvoz obeleživača
Obeleživači se mogu sačuvati i učitati iz datoteke, radi deljenja lokacija i prenosa između računara.

**Ovu mogućnost je razvio:** Salvatore Larosa

![](images/entries/e3d35c32da659821bc0c657b8e7ba40587a1bfb2.webp)
### Mogućnost: Unapređenja izraza
- **Deljenje celih brojeva daje decimalni rezultat kada je potrebno**: Ranije je deljenje dva cela broja uvek davalo ceo broj, na primer `5 / 2 = 2`. Sada po potrebi daje rezultat dvostruke preciznosti, `5 / 2 = 2.5`, što korisnici očekuju. Novi operator celobrojnog deljenja `//` zadržava staro ponašanje: `5 // 2 = 2`.
- **Nova funkcija if()**: Dostupan je izraz `if(cond, true, false)`
- **Odloženo izračunavanje izraza**
- **Dobijanje i transformacija geometrije**: Nove ključne reči mogu se koristiti uz `getFeature` za provere presecanja, ukrštanja, sadržavanja i druge.
- `geometry` - vraća geometriju objekta
- `transform` - vraća transformisanu geometriju

![](images/entries/ec56f9b8331e619ad1a44970fde655b68125f9d8.webp)
### Mogućnost: Kontinuirano testiranje i unapređenja provere kvaliteta
Radi stabilnosti i kvaliteta svaka izmena sada se proverava rastućim skupom testova, koji automatski otkriva regresije. Na slici desno lista GitHub zahteva automatski dobija oznaku uspeha ili neuspeha prema izvršavanju testova na [Travis.ci](https://travis-ci.org/qgis/QGIS) pri izradi ili ažuriranju zahteva.

Redovno se sprovodi i Coverity analiza koda. Otkriveno je i ispravljeno više od 1000 problema, uključujući curenja memorije i moguće padove. Gustina grešaka QGIS-a je 0,01, dok je prosek za programe slične veličine oko 1,0.

![](images/entries/4ec86080ff150743f1bdc88d3ac7881a6cd405de.webp)
## Alatke za analizu
### Mogućnost: Unapređenja dijaloga merenja
Alatka merenja sada omogućava izbor jedinica u dijalogu. Novi informacioni odeljak prikazuje podešavanja korišćena pri proračunu.

![](images/entries/67a001d3d800feec8805de698ed364e91d00daab.webp)
## Претраживач
### Odzivniji pregledač
Stavke QGIS pregledača sada se proširuju u sopstvenim nitima, što ubrzava učitavanje i poboljšava odziv. Kretanje kroz PostGIS izvore znatno je brže. Animacija desno, dostupna klikom na sliku, prikazuje paralelno učitavanje dva spora WMS servera. Stanje stabla vraća se pri pokretanju.

**Ovu mogućnost razvio je:** Radim Blazek

![](images/entries/c8df646572084b8f12027fd54c1210f14c80c8e1.gif)
## Dobavljači podataka
### Mogućnost: Kontekstne WMS legende
Ako WMS server podržava kontekstne legende, sada ih možete koristiti u QGIS-u. To su getLegendGraphic zahtevi koji vraćaju samo legendu za tekući obuhvat, bez stavki koje nisu vidljive na karti.

**Razvoj ove mogućnosti finansirao je:** [Regione Toscana](http://www.regione.toscana.it/)

**Ovu mogućnost razvio je:** [Faunalia](http://www.faunalia.eu/)

![](images/entries/e516a25492b547113c487d00475cfe07bc7b131e.webp)
## Upravljanje podacima
### Mogućnost: Prilagođeni prefiks spojeva
U upravljaču spojevima svojstava sloja sada možete definisati prefiks koji će se prikazivati uz nazive spojenih atributa u tabeli.

![](images/entries/372e6561a4db3ed3ca3d418c946f81bce0d0d134.webp)
### Mogućnost: Izrada privremenih memorijskih slojeva
Osnovni QGIS sada podržava nove privremene radne slojeve, dostupne preko `Layer --> Create layer --> New Temporary Scratch Layer`.

![](images/entries/bddbbd6cb55e9a19441ea564275dd480661e61de.webp)
### Mogućnost: Proračuni nad izabranim redovima
U tabeli atributa sada možete računati samo za izabrane redove, zahvaljujući novom dugmetu trake kalkulatora polja.

![](images/entries/1b7ead001901ed4242d26556abac055834e367b2.webp)
## Digitalizacija
### Mogućnost: Napredne alatke za digitalizaciju
Ako ste želeli potpuno paralelne ili upravne linije, zaključavanje na određene uglove i slične mogućnosti u QGIS-u, sada ih imate! Napredne alatke prenete su iz dodatka CADinput u novi panel, aktivan pri crtanju novih geometrija ili njihovih delova.

![](images/entries/50f726e5899eb72dcec76e4bed1936bcf957e75f.webp)
### Mogućnost: Unapređena alatka pojednostavljivanja
Prerađena alatka dodaje:
- podršku za reprojekciju u hodu
- zadavanje tačne tolerancije umesto nejasne relativne vrednosti
- toleranciju u jedinicama karte, sloja ili pikselima
- čuvanje podešavanja tolerancije
- istovremeno pojednostavljivanje više objekata prevlačenjem pravougaonika
- podršku za višedelne objekte
- statistiku smanjenja broja temena

**Razvoj ove mogućnosti finansirao je:** [Tracks for Africa](http://tracks4africa.com/)

**Ovu mogućnost razvio je:** [Lutra Consulting](http://www.lutraconsulting.co.uk/) u saradnji sa [Kartoza](http://kartoza.com/)

![](images/entries/20b7f96ffc7d37b8c2ae09189d7957a929a716e5.webp)
### Mogućnost: Unapređenja prijanjanja
Novi režim **prijanjanja na sve slojeve** brzo uključuje prijanjanje između svih slojeva. Osnovna arhitektura potpuno je prerađena, pa je prijanjanje na velikim projektima brže i preciznije. Manje je i zabune između jedinica karte i sloja, pa očekivana tolerancija od jednog metra neće neprimetno postati jedan stepen.

**Razvoj ove mogućnosti finansirali su:** [Ville de Vevey, SITNyon](http://www.vevey.ch/) i [QGIS Usergroup Switzerland](http://www.qgis.ch/)

**Ovu mogućnost razvio je:** [Lutra Consulting](http://www.lutraconsulting.co.uk/)

![](images/entries/8454af2743154585eb82325ab2694e50e7d9efcd.webp)
## Легенда слоја
### Mogućnost: Legenda iscrtavača zasnovanog na pravilima kao stablo
Pravila naprednog iscrtavača sada su prikazana kao stablo u legendi. Svaki čvor **stabla** može se zasebno **uključiti ili isključiti**, pružajući veliku prilagodljivost izbora podslojeva za prikaz.

**Razvoj ove mogućnosti finansirao je:** [SIGE](http://www.sige.ch/)

**Ovu mogućnost razvio je:** [Lutra Consulting](http://www.lutraconsulting.co.uk/) u saradnji sa [Kartoza](http://kartoza.com/)

![](images/entries/0d39448aa0893d7a71c5241aa2181750535e62c3.webp)
## Uređivač rasporeda karte
### Mogućnost: Unapređenja interfejsa rasporeda
- Opcija menija Prikaz za **skrivanje graničnih okvira** izabranih stavki omogućava rad sa njima uz tačan pregled konačnog izvoza, bez velikih okvira koji zaklanjaju prikaz.
- **Prikaz rasporeda preko celog ekrana**
- **Uključivanje i isključivanje panela** dostupno je kroz `view menu`, prečicom `F10` i tasterom `Tab` kada je prikaz rasporeda izabran. Time se povećava prostor za planiranje rasporeda.

![](images/entries/10677c6e1612a4392e8bca0a9cbe31126426becf.webp)
### Mogućnost: Unapređenja mreže
U rasporedu sada preciznije kontrolišete okvir i oznake. Ranije su rotirane karte i reprojektovane mreže prikazivale sve koordinate na svakoj strani, mešajući širinu/y i dužinu/x. Sada za svaku stranu birate sve koordinate, samo širinu ili samo dužinu. Slične opcije kontrolišu i podelu okvira mreže.

Dodat je silazni vertikalni smer oznaka mreže. Ranije je podržan samo uzlazni vertikalni tekst.

![](images/entries/288d533cbed1f6beeef17004897060c8639bbbb4.webp)
### Mogućnost: Margine oznaka
- Sada odvojeno kontrolišete horizontalne i vertikalne **margine oznaka**, umesto jednog zajedničkog podešavanja.
- Mogu se zadati i negativne margine, čime se **tekst iscrtava malo izvan granica stavke**. To omogućava poravnanje stavki uz optičko poravnanje teksta.

![](images/entries/7f4905d74ca140ed369bea8866357b9d952ee212.webp)
## Додаци
### Mogućnost: Unapređenja Python konzole
Python skripte prevučene u QGIS prozor automatski se izvršavaju. Dodati su ikonica na traci dodataka i prečica `Ctrl-Alt-P` za brz pristup konzoli.

![](images/entries/03be8f30ce341816bd3bcd1a58f3b913ddcea07c.webp)
## Обрада
### Mogućnost: Novi tip parametra geometrijskog predikata
Ovim parametrom u algoritmima **Izaberi po lokaciji, Izdvoji po lokaciji** i **Spoji atribute po lokaciji** korisnik precizno bira prostorni operator.

**Razvoj ove mogućnosti finansiralo je:** [francusko Ministarstvo ekologije, održivog razvoja i energetike](http://www.developpement-durable.gouv.fr/)

**Ovu mogućnost razvio je:** [Camptocamp](http://www.camptocamp.com)

![](images/entries/cd198b98cf28e611f5c2e3be93bc5ec90dd0a5b4.webp)
### Mogućnost: Novi algoritmi
Okviru obrade dodati su novi algoritmi:
- **Pravilne tačke** (rešava #5953)
- **Simetrična razlika** (rešava #5953)
- **Podela vektora** (rešava #5953)
- **Vektorska mreža** (rešava #5953)
- Izračunavanje **hipsometrijskih krivih**
- **Podela linija linijama**
- Obrada atributa **Preuredi polja**

![](images/entries/b2403fae20cd24cfb1883d24e97de6fc51e40c88.webp)
## Mogućnosti programiranja
### Mogućnost: Komentari u izrazima
Komentari se dodaju SQL prefiksom `--`.

![](images/entries/e1579eec6d8ab74330fb2f784c68ed16c83bb79d.webp)
### Mogućnost: Uređivač prilagođenih funkcija izraza
Prilagođene funkcije sada se definišu u vidžetu izraza. Više detalja nalazi se u [ovom članku](http://nathanw.net/2015/01/19/function-editor-for-qgis-expressions/).

![](images/entries/503dd9dadec4fb85ee5ab6335e4f03979a8e7d77.webp)
### Mogućnost: Podrška za Qt5
QGIS se sada može izgraditi uz Qt5 biblioteke, mada većina binarnih paketa i dalje podrazumevano koristi Qt4.

![](images/entries/c702d89260cbab35323c052a15ab5c5728fc7115.webp)
### Mogućnost: Grupno učitavanje prostornog indeksa
API sada podržava grupno učitavanje prostornog indeksa, znatno brži način njegove inicijalizacije. U Python-u dovoljno je:

`index = QgsSpatialIndex( layer.getFeatures() )`

Jednostavan test sa 50.000 tačaka memorijskog sloja:

**grupno učitavanje \~ 100 ms**

ubacivanje objekata \~ 600 ms

Stablo indeksa bi u teoriji trebalo biti bolje strukturirano i omogućiti brže pretrage.

![](images/entries/80cea18c68b7885cb71c1682ca3777caa048ff9e.webp)
### Mogućnost: Izvršavanje samo izabranog dela SQL upita
U SQL uređivaču upravljača bazama možete označiti deo SQL-a i izvršiti samo njega tasterom `F5` ili dugmetom `run`

![](images/entries/0d1343e84aa0946becab1e37880a58ceeffbd491.webp)
## QGIS Server
### Mogućnost: Python dodaci servera
Podrška za Python dodatke QGIS servera omogućava brz i efikasan razvoj i primenu novih serverskih mogućnosti.

**Ovu mogućnost razvio je:** [Alessandro Pasotti (ItOpen)](http://www.itopen.it/)
### Mogućnost: Podrška za stilove slojeva
- QGIS Server podržava unapred zadate stilove u GetMap zahtevima
- QGIS Server podržava više stilova u GetStyles zahtevu, videti odeljak simbolike

### Mogućnost: Metoda DescribeLayer za WMS
**Profil Styled Layer Descriptor servisa Web Map Service: DescribeLayer**

<http://www.opengeospatial.org/standards/sld>

Definisanje korisničkog stila zahteva podatke o objektima koji se stilizuju ili bar njihov tip objekta ili pokrivača. Pošto se korisnički stil primenjuje na imenovani sloj, klijentu je potreban mehanizam da dobije njegov tip. Time se povezuju WMS pojmovi slojeva i stilova sa WFS/WCS pojmovima tipa objekta i pokrivača. Zato WMS može opciono podržati zahtev **DescribeLayer**.

Metoda DescribeLayer zamišljena je kao bolje rešenje od daljeg preopterećivanja WMS dokumenta mogućnosti.

Opis svakog imenovanog sloja treba da naznači da li je zasnovan na objektnim podacima i, ako jeste, odgovarajući WFS/WCS URL prefiks i tipove objekata ili pokrivača. Sasvim je ispravno i da se sloj ne može ovako opisati.
## Симбологија
### Mogućnost: Ispuna rasterskom slikom
Novi tip sloja simbola omogućava ispunu poligona ponavljanom rasterskom slikom.

Opcije uključuju naziv datoteke definisan podacima, neprozirnost, veličinu slike u pikselima, milimetrima ili jedinicama karte, koordinatni režim objekta ili prikaza i rotaciju.

![](images/entries/3c372b247f1f5583768532c2be96f169dcff1e8f.webp)
### Mogućnost: Dinamički iscrtavač toplotne karte
Novi vektorski iscrtavač omogućava dinamičke toplotne karte tačkastih slojeva.

Opcije uključuju poluprečnik u pikselima, milimetrima ili jedinicama karte, preliv boja, težine tačaka prema polju i odnos brzine i kvaliteta na klizaču.

![](images/entries/a13862e4cf8707ec70ddb37a8e3e824db6af883d.webp)
### Mogućnost: Više stilova po sloju
Sloj sada može imati više stilova sa jednostavnim prebacivanjem. U `legend context menu --> styles sub-menu` dodajete, uklanjate i brzo menjate stilove. Skupovi slojeva pamte stilove, a različiti stilovi mogu se primeniti na pojedine karte rasporeda. Dostupni su i kada se projekat pruža kao WMS preko QGIS servera. Više pročitajte u [ovom članku](http://www.lutraconsulting.co.uk/blog/2015/02/19/towering-qgis-release/).

**Razvoj ove mogućnosti finansirao je:** [Regione Toscana](http://www.regione.toscana.it/)

**Ovu mogućnost razvili su:** [Gis3W](http://www.gis3w.it/), [Lutra Consulting](http://www.lutraconsulting.co.uk/)

![](images/entries/e6d0058bbae51c52fb9fffc79d4cc459fbaf853b.webp)
### Mogućnost: Više podešavanja simbolike definisanih podacima
Interfejs je unapređen pomeranjem opcije definisanja podacima uz svako odgovarajuće svojstvo, kao kod oznaka. Mnoga nova svojstva simbolike sada podržavaju podatke. Odmah se vidi da li je zamena definisana, a podešavanja su lakše dostupna.

![](images/entries/1af9b133ea80a4469e9be81107449b0e22df442b.webp)
### Mogućnost: DXF izvoz sa boljim izvozom markera
DXF izvoz unapređen je vernijim prenošenjem markera iz izvorne QGIS simbolike.
### Mogućnost: Rotacija prikaza karte i bolja rotacija rasporeda
Izdanje donosi početnu podršku za rotiranje prikaza novim vidžetom na statusnoj traci. Rotacija je unapređena i u rasporedu radi ispravnog rada oznaka i simbolike.

**Razvoj ove mogućnosti finansirao je:** [Japan Space Imaging Corporation (JSI)](http://www.spaceimaging.co.jp/)

**Ovu mogućnost razvio je:** [Faunalia](http://www.faunalia.eu/)

![](images/entries/b655549a3336c2fb16eef87f6f30fe50f5abe9f9.webp)
## Korisnički interfejs
### Mogućnost: Bolji i dosledniji izbor projekcije
Svi dijalozi koriste isti vidžet za izbor projekcije, sa brzim izborom nedavno korišćenih i standardnih projekcija projekta i QGIS-a.

![](images/entries/7a9b103d6b537f8fd6d2c53b81dc4f9a2e3f736c.webp)

.

{{<content-end >}}
