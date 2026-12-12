---
HasBanner: false
draft: false
releaseDate: '2021-10-22'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 3.22
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 3.22{#changelog322 }
![image1](images/projects/badbeb89221e014ed31e7ea07919c9e734df39b2.png)

Datum objavljivanja: 2021-10-22

QGIS 3.22 Białowieża obeležava stogodišnjicu [Nacionalnog parka Bjalovježa](https://en.wikipedia.org/wiki/Bia%C5%82owie%C5%BCa_National_Park) u Poljskoj, osnovanog 1921. [Bjalovješka šuma](https://en.wikipedia.org/wiki/Bia%C5%82owie%C5%BCa_Forest), na granici Poljske i Belorusije, jedna je od poslednjih prašuma sveta i retkih prirodnih starih šuma u nizijskoj Evropi umerenog pojasa. Zaštićena je više od 600 godina. Njena izuzetna vrednost priznata je uvrštavanjem na [UNESCO listu svetske prirodne baštine](https://whc.unesco.org/en/list/33).

Šuma je dobila naziv po selu Bjalovježa u svom središtu, jednom od najstarijih naselja područja, danas središtu istraživanja i turizma. U selu su tri ustanove: [Geobotanička stanica Bjalovježa Univerziteta u Varšavi](https://bsg.bialowieza.pl/en/), [Institut za istraživanje sisara Poljske akademije nauka](https://ibs.bialowieza.pl/en/) i [Institut za istraživanje šuma, Odsek prirodnih šuma](https://www.ibles.pl/en/web/guest/home). Dolaze i brojni naučnici iz Poljske i sveta, pa u području ima drugih korisnika QGIS-a i projekata otvorenih podataka i softvera, poput [Open Forest Data](https://openforestdata.pl/).

Više o projektu i ovom izdanju QGIS-a nalazi se na namenskom sajtu <https://qgisbialowieza.pl>.

Ovo bogato izdanje donosi brojna poboljšanja korisničkog iskustva i kontrola naprednih funkcija. Pored novih mrežastih funkcija i operativnih unapređenja, QGIS Desktop sada ima alatke za napomene i podršku za slojeve napomena, uz još mnogo toga. Kratak pregled novih mogućnosti pogledajte na <https://youtu.be/U-RHBt6WZi8>

Želimo i da se od srca zahvalimo programerima, autorima dokumentacije, testerima i svima koji dobrovoljno ulažu svoje vreme i trud, ili finansiraju druge da to rade, kako bi ova izdanja bila moguća. QGIS zajednica se nada da ćete uživati u ovom izdanju! Ako želite da poklonite vreme, novac ili se na drugi način uključite u unapređivanje QGIS-a, posetite [QGIS.ORG](https://www.qgis.org/) i pridružite nam se!

QGIS podržavaju donatori i članovi pokrovitelji. Aktuelni spisak većih i manjih donacija nalazi se na [listi donatora]({{< ref "/funding/donate/donors.md" >}}). Za zvanično članstvo pokrovitelja pogledajte [stranicu članstva]({{< ref "/funding/membership.md" >}}). Sponzorisanje finansira redovne sastanke programera, infrastrukturu i ispravljanje grešaka. Potpun spisak sadašnjih sponzora nalazi se u nastavku — veliko hvala svima!

{{<fund type="active" >}}

QGIS je slobodan softver i nemate obavezu da plaćate korišćenje. Želimo da ga ljudi svuda koriste bez obzira na finansijski ili društveni položaj, jer verujemo da dostupnost alatki za prostorno odlučivanje doprinosi boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Напомене
### Mogućnost: Svojstva i efekti slojeva napomena
Dodatna svojstva slojeva napomena obuhvataju:
- Prozor svojstava sa osnovnim informacijama o sloju i podešavanjem raspona razmera, neprozirnosti, režima mešanja i efekata iscrtavanja
- Pregled svojstava glavnog sloja napomena kroz traku alatki za napomene; taj skriveni sloj uvek je iznad ostalih i ne može se otvoriti kroz stablo slojeva
- Interaktivno podešavanje neprozirnosti, mešanja i efekata u panelu stilizovanja sloja

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Uređivanje čvorova stavke napomene
Alatka izmene napomena sada uređuje čvorove klikom na postojeći čvor i njegovim pomeranjem, prema standardnim QGIS pravilima:
- Levi klik započinje pomeranje
- Drugi levi klik primenjuje izmene
- Desni klik otkazuje
- Izbor čvora i Delete uklanjaju čvor
- Dvostruki klik na segment dodaje čvor

![image2](images/entries/4510afc65b63bab4ab46e0408a6c4c4207aff40f.gif)

Razvoj ove mogućnosti finansirala je švajcarska grupa korisnika QGIS-a.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Pomeranje izabrane napomene tasterima strelica
Izabrana stavka napomene može se pomerati tasterima strelica.

Podržane su i prečice prema istom obrascu kao kod stavki rasporeda:
- `shift + cursor`: veliko pomeranje
- `alt + cursor`: pomeranje za 1 piksel

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Alatke za izradu linijskih i poligonskih napomena
Alatkama za napomene dodate su funkcije izrade linijskih i poligonskih stavki.

Podržavaju isti rad kao crtanje vektorskih objekata: prijanjanje, praćenje, CAD panel, uklanjanje temena tasterom Backspace, zakrivljenu i neprekidnu digitalizaciju i drugo.

Razvoj ove mogućnosti finansirala je švajcarska grupa korisnika QGIS-a

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Nova alatka za tekst u tački
Izrađen je okvir alatki karte za pravljenje stavki napomena, uključujući novu tekstualnu napomenu u tački.

![image3](images/entries/4822b0a64c8a57a049ae15acb8c77a27709172d5.gif)

Razvoj ove mogućnosti finansirala je švajcarska grupa korisnika QGIS-a

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Traka alatki za napomene
Nova traka alatki za napomene sadrži sledeće radnje:
- Izrada novog praznog sloja napomena u projektu.
- Alatka „Izmeni napomene” sa interfejsom za uređivanje postojećih napomena.

Podržane operacije izmene napomena obuhvataju:
- Klik na napomenu bira je i prikazuje svojstva u panelu stilizovanja sloja, uključujući simbol, referentnu razmeru, z-indeks i drugo
- Levi klik na izabranu napomenu započinje pomeranje. Desni klik ili Escape otkazuje, a drugi levi klik potvrđuje pomeranje.
- Delete briše izabranu napomenu

Razvoj ove mogućnosti finansirala je švajcarska grupa korisnika QGIS-a

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Алати карте
### Mogućnost: Alatka za merenje azimuta
Radi slično alatki za merenje ugla, ali zahteva samo dve tačke na karti i prikazuje azimut između njih.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Korisnički interfejs
### Mogućnost: Uključivanje uređivanja više izabranih slojeva
Radnja *uključivanja uređivanja* sada deluje na sve izabrane slojeve, radi istovremenog pokretanja i završavanja uređivanja. Iako slojevi mogu biti u različitim stanjima, svi prelaze u stanje suprotno trenutnom stanju aktivnog sloja. To važi za meni *Sloj > Uključi uređivanje*, dugme na traci za digitalizaciju i stavku kontekstnog menija slojeva.

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
### Mogućnost: Identifikacija grupa i svih izabranih slojeva
Režim „tekući sloj” alatke identifikacije proširen je na grupe i identifikuje objekte svih izabranih slojeva. U grupi se obrađuju samo vidljivi slojevi.

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
### Mogućnost: Radnja „Prikaži u datotekama” za sve datoteke u pregledaču
Otvara prozor upravljača datotekama i neposredno bira datoteku

Ispravljena je i radnja svojstava datoteke, koja se sada prikazuje nezavisno od tipa i više se ne pojavljuje pogrešno u određenim okolnostima.

![image4](images/entries/f80090adb3c2f85fa81b5689741afd936f8d5439.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Симбологија
### Mogućnost: Prilagođene jedinice slojeva simbola generatora geometrija
Generatori geometrija sada nude izbor jedinica izlaznih geometrija umesto samo jedinica CRS-a sloja. To je naročito korisno za simbole koji nisu povezani sa slojem, poput stavki rasporeda.

Dostupan je sledeći izbor jedinica:
- Jedinice karte, podrazumevane i ranije korišćene
- Милиметри
- пиксели
- Инчи
- Тачке

Kada se izaberu milimetri, pikseli, inči ili tačke, promenljiva \@map_geometry sadrži geometriju u tim jedinicama u odnosu na okvir karte, dok \$geometry ostaje u jedinicama CRS-a sloja.

![image5](images/entries/d1c6b0c69cf9dd8247d1dc0e370d0182b550f48a.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Referentna razmera simbolike vektorskih slojeva
Dostupna je opcija podešavanja referentnih razmera simbolike objekata vektorskih slojeva.

Ona definiše razmeru karte na kojoj veličine simbola i oznaka odgovaraju papirnim jedinicama, poput milimetara ili tačaka. Zatim se automatski menjaju prema odnosu referentne i trenutne razmere prikaza.

Na primer, linija široka 2 mm pri referentnoj razmeri 1:2000 iscrtava se sa 4 mm pri 1:1000, odnosno 1 mm pri 1:4000.

Razvoj ove mogućnosti finansirao je North Road zahvaljujući SLYR-u

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Inverzija boja pri iscrtavanju rastera
Nova opcija omogućava invertovanje boja iscrtavanog rastera. Na primer, svetla rasterska osnovna karta brzo se pretvara u tamnu bez izrade novog skupa podataka.

![image6](images/entries/0fc6bce9e9240b7e354b84d7477439798fd64a59.gif)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
## Postavljanje oznaka
### Mogućnost: Jedinica rotacije oznaka definisane podacima
Zadavanje jedinice ugla rotacije oznaka definisane podacima

![image](images/entries/126294292-06c91bd5-83d2-4d6f-88a2-38fa2d303c86.webp)

![Peek 2021-08-29 14-38](images/entries/131250678-52360214-31a9-4cf9-ad84-b10a4f78c431.gif)

Ovu mogućnost je razvio [Damiano Lombardi](https://github.com/domi4484)
## Мрежа
### Mogućnost: Izrada novog mrežastog sloja
QGIS sada podržava izradu novih mrežastih slojeva.

Podržani su sledeći načini izrade mreže:
- Novi prazan mrežasti sloj
- Novi okvir mreže prema postojećoj mreži u projektu
- Novi okvir mreže prema postojećoj mreži iz datoteke

![image9](images/entries/8ba4033bf4f8eea7e3776db420b34d6c51358859.gif)

Razvoj ove mogućnosti finansirao je [Hydrotec](https://www.hydrotec.de/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Uređivanje okvira mreže
QGIS sada podržava uređivanje okvira mreže, uz očuvanje doslednosti mreže i poništavanje i ponavljanje operacija.

Python API dobio je klasu `QgsMeshEditor` za uređivanje i internu klasu QgsTopologicalMesh, nedostupnu Python-u, koja održava topološku ispravnost elemenata i izvršava izmene podataka.

![image10](images/entries/71bed70b1ced3fef5e3b8190cc613f3cb60f0fac.gif)

Razvoj ove mogućnosti finansirao je [Hydrotec](https://www.hydrotec.de/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Životni ciklus uređivanja okvira mreže
Mogućnost je deo [QEP 228](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/228), koji definiše alatke uređivanja mreža, promene interfejsa i nove API funkcije.

Uređivanje okvira mreže sada podržava ceo životni ciklus: početak, potvrđivanje, vraćanje i otkazivanje, slično vektorskim slojevima.

![image11](images/entries/9463f4559796ff4808fcd05d1ffbec3aa6d6bae4.gif)

Razvoj ove mogućnosti finansirao je [Hydrotec](https://www.hydrotec.de/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Alatka karte za uređivanje mreže
Mogućnost je deo [QEP 228](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/228), koji uvodi alatke za uređivanje mreža.

Alatka uređivanja mreže sada podržava:
- Dodavanje temena i površina mreže
- Izbor temena i površina mreže
- Uklanjanje temena i površina mreže
- Promenu Z vrednosti temena
- Pomeranje temena
- Rad sa ivicama
- Deljenje površina mreže

![image12](images/entries/ce164b754aff6438bb6db52a4d5c2eb3e103af62.gif)

Razvoj ove mogućnosti finansirao je [Hydrotec](https://www.hydrotec.de/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Napredno uređivanje mreže
Mogućnost je deo [QEP 228](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/228), koji definiše alatke uređivanja mreža, promene interfejsa i nove API funkcije.

Interfejs QGIS-a pruža Delaunayevu triangulaciju i usitnjavanje površina mreže kroz kontekstni meni karte kada su izabrana temena i/ili površine mreže. Posle uvođenja dodatnih funkcija te opcije mogu postati dugmad trake mreže.

![usitnjavanje površina mreže](images/entries/125721486-055c4cc3-5309-4455-bc5c-e00d6f349bc4.gif)

API je proširen apstraktnom klasom QgsMeshAdvancedEditing. Izvedene klase mogu realizovati napredne izmene: generisanje novih površina mreže ili posebne operacije nad više površina mreže i temena. Instanca se prosleđuje QgsMeshEditor-u, a izmene se primenjuju kao ostale operacije uređivanja.

Realizovane su dve napredne funkcije uređivanja:
- Delaunay триангулација
- Usitnjavanje površina mreže

![image14](images/entries/a914bfb8a85bf2ab2232e8bfad6c3af3cdd751cb.gif)

Razvoj ove mogućnosti finansirao je [Hydrotec](https://www.hydrotec.de/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Izbor elemenata mreže poligonom
Pri uređivanju mreže elementi se mogu izabrati unutar nacrtanog područja. Levi klik dodaje teme poligona, a desni ga završava i bira površine mreže i temena koja ga presecaju. Backspace uklanja poslednje teme, a Escape vraća običan režim digitalizacije.

Podržana su dva režima sa različitim uslovima izbora:
- Dodirivanje ili delimično uključivanje bira elemente koji presecaju područje; podrazumevano, zeleni privremeni poligon.
- Sadržavanje bira potpuno uključene elemente; plavi privremeni poligon.

![image15](images/entries/6a687b260a4d3a41c432360336393ee2746997c8.gif)

Razvoj ove mogućnosti finansirao je [Hydrotec](https://www.hydrotec.de/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Izbor elemenata mreže postojećim geometrijama
Dodate su dve radnje za izbor elemenata mreže prema geometrijama postojećih vektorskih slojeva.

Posle izbora vektorskih geometrija ove alatke biraju elemente mreže prema dodirivanju ili sadržavanju.

![image16](images/entries/4a918fc1feabd7e3c68282b1b6d052c8504d6013.gif)

Razvoj ove mogućnosti finansirao je [Hydrotec](https://www.hydrotec.de/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Izbor elemenata mreže izrazom
Izrađen je interfejs za izbor elemenata mreže izrazom tokom uređivanja. Dodat je kontekstni izraz `$face_area`, koji vraća površinu mrežne ćelije.

![image17](images/entries/141acf32014c3ce387ff61e39cabf3e04c6d3896.gif)

Razvoj ove mogućnosti finansirao je [Hydrotec](https://www.hydrotec.de/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Transformacija jednog temena
Novi režim alatke za transformaciju mreže omogućava uvoz koordinata jednog izabranog temena.

Dugme gore desno u prozoru transformacije temena uključuje režim. Izbor jednog temena automatski popunjava dostupna polja radi prilagođavanja koordinata.

![image18](images/entries/2148b3024a51a218bafafbbe26f74c30692222f6.gif)

Razvoj ove mogućnosti finansirao je [Hydrotec](https://www.hydrotec.de/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Ponovno indeksiranje i numerisanje mrežastog sloja
Tokom uređivanja sada se mogu ponovo numerisati temena i površine mrežastog sloja. To je optimizacija mreže algoritmom Cuthill–McKee.

![image19](images/entries/5da7e6705568488c08fbf7faaf311b2eca46c9da.gif)

Razvoj ove mogućnosti finansirao je [Hydrotec](https://www.hydrotec.de/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Prilagođavanje mreže polilinijama
Pri uređivanju mreže objekti se mogu prinudno prilagoditi površini definisanoj postojećim polilinijama ili prelomnim linijama. Površine prate te linije, odnosno ivice zahvaćenih površina moraju ležati na njima. Izabrane geometrije prelomnih linija i namensko dugme transformišu presečene elemente mreže.

Transformacija pruža opcije:
- Dodavanje temena kada linije seku unutrašnje ivice
- Interpolacija Z vrednosti novih temena na mreži ili iz linija
- Tolerancija za pomeranje postojećih temena i sprečavanje izrade novih duž linije unutar zadatog rastojanja

![prilagođavanje prelomnoj liniji](images/entries/132239197-096d733b-b519-4aab-9384-79724fd84331.gif)

Prelomne linije obično trajno ograničavaju površinu ili TIN na zadate položaje i često su deo same mreže. Ova funkcija, međutim, transformiše površinu statički: buduće operacije nisu ograničene linijama korišćenim za transformaciju.

![image21](images/entries/704c731583ce48d963fe9878177bc40639ae3078.webp)

Razvoj ove mogućnosti finansirao je [Hydrotec](https://www.hydrotec.de/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Transformacija mreže izrazom
Izrazom se mogu promeniti koordinate temena i geometrijski transformisati mreža. Sve koordinate X,Y,Z izabranih temena izračunavaju se izrazom, uz očuvanje ispravnosti mreže.

Uz ispravan izraz, „Pregled transformacije” računa nove koordinate i utvrđuje da li je transformacija ispravna i primenljiva.

Zeleni pregled označava ispravnu mrežu i dopušta primenu. Crveni pregled označava neispravnu mrežu i onemogućava primenu.

Posle primene operacija se može poništiti ili ponoviti.

![image22](images/entries/04937a2d9bba1e27712351f52e6b6f4d5fc0be4d.gif)

Razvoj ove mogućnosti finansirao je [Hydrotec](https://www.hydrotec.de/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
## Приказивање
### Mogućnost: Fizički DPI za prikaz karte
Novo podešavanje koristi fizički DPI ekrana umesto logičkog, tako da se simboli jednako prikazuju na povezanim ekranima visoke i niske gustine i u mobilnim aplikacijama poput QField-a.

Podrazumevano je isključeno da se simboli ne bi drugačije skalirali nego u prethodnim verzijama.

Ovu mogućnost je razvio [Matthias Kuhn](https://github.com/m-kuhn)
### Mogućnost: Neprozirnost rastera definisana podacima
Nova kontrola omogućava definisanje neprozirnosti rastera podacima, radi različitog prikaza u različitim kontekstima: po stranicama atlasa, prema vidljivosti drugog sloja ili vremenskim promenljivama.

Dodat je i vremenski režim „ponovo iscrtaj samo sloj”, koji raster ponovo iscrtava u svakom kadru animacije, kao kod vektora. Koristan je za vremenske izraze, na primer neprozirnost definisanu podacima radi postepenog pojavljivanja i nestajanja rastera.

![image23](images/entries/881acd52afafba75698f1d7668794b80b594baef.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Rasporedi za štampu
### Mogućnost: Unapred zadate razmere atlasa vođenih tačkama
Stavke karte u rasporedu sada podržavaju unapred zadate razmere kod atlasa vođenih tačkama. Time je ponašanje ispravno i za višetačkaste objekte sa promenljivom površinom omotača.

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Uvlačenje grupa i podgrupa legende
Odeljku razmaka u svojstvima legende dodate su dve stavke:
- Увлачење ставки групе
- Увлачење ставки подгрупе

Stavke grupa i podgrupa pomeraju se udesno za zadatu vrednost. Ako su uzorci legende levo od stavki, i oni se uvlače.

![image24](images/entries/3792e9ae5124b81f1b4289cab220fdbb237851a8.webp)

Ovu mogućnost je razvio [Jürnjakob Dugge](https://github.com/jdugge)
## Izrazi
### Mogućnost: Izrazi mreže vertex_as_point i vertex_z
Dodati su izrazi za mrežaste slojeve, sa funkcijama koje vraćaju vrednosti tekućeg temena:
- `$vertex_as_point`: vraća tekuće teme kao tačkastu geometriju
- `$vertex_z`: vraća Z vrednost tekućeg temena.

Funkcije su kontekstne i dodaju se u `QgsExpressionContext` pomoću `QgsExpressionContextUtils::meshExpressionScope()` radi izrade posebnog `QgsExpressionScope`.

Razvoj ove mogućnosti finansirao je [Hydrotec](https://www.hydrotec.de/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Funkcija izraza za \$z
Z vrednost tekućeg objekta u kontekstu izraza sada se dobija pomoću `$z`

Razvoj ove mogućnosti finansirao je [Hydrotec](https://www.hydrotec.de/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Izraz afine transformacije
QGIS izrazima dodata je funkcija affine_transform.

Ovu mogućnost je razvio [Antoine Facchini](https://github.com/Koyaani)
### Mogućnost: Izraz straight_distance2d
Funkcija straight_distance2d vraća neposredno Euklidsko rastojanje između prvog i poslednjeg temena zakrivljene geometrije.

Ovu mogućnost je razvio [Antoine Facchini](https://github.com/Koyaani)
### Mogućnost: Izraz vijugavosti
QGIS izrazima dodata je funkcija sinuosity.

Ovu mogućnost je razvio [Loïc Bartoletti](https://github.com/lbartoletti)
### Mogućnost: Nove funkcije exif() i exif_geotag()
Mehanizmu izraza dodate su dve funkcije za čitanje EXIF oznaka slika:
- exif(path, tag): vraća vrednost zadate oznake slike na navedenoj putanji. Ako opcioni drugi parametar nije zadat, vraća mapu sa *svim* EXIF oznakama i vrednostima.
- exif_geotag(path): vraća tačkastu geometriju iz EXIF geografskih oznaka slike na zadatoj putanji.

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
## Digitalizacija
### Mogućnost: Optimizacija prijanjanja geometrija
Algoritam prijanjanja geometrija ponovo je optimizovan i sada je izuzetno brz. Beskonačni zastoji sa malim rastojanjima prijanjanja odlaze u prošlost.

Razvoj ove mogućnosti finansirao je [SwissTierras Colombia](https://www.swisstierrascolombia.com/)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Pretvaranje u krivu alatkom za temena
Alatka za temena sada podržava pretvaranje temena u zakrivljena i obrnuto, tasterima „C” i „O”.

API je dobio metode `convertVertex()` za objekte `QgsGeometry` i `QgsCompoundCurve`.

![image25](images/entries/fcc006352c7b09e37d6d8511ecb7fe2ae6a8be50.gif)

Razvoj ove mogućnosti finansirala je [švajcarska grupa korisnika QGIS-a](https://qgis.ch/)

Ovu mogućnost je razvio [Olivier Dalang](https://github.com/olivierdalang)
### Mogućnost: Z/M podrška u naprednoj digitalizaciji
Napredne alatke digitalizacije sada podržavaju unos korisničkih Z i M vrednosti, što znatno poboljšava kontrolu novih objekata, poput komponenti 3D mreža.

![image26](images/entries/287d041be909700393995e3018fba76f41e09a67.gif)

Razvoj ove mogućnosti finansirala je Métropole Européenne de Lille \@Jean-Roc

Ovu mogućnost je razvio [Loïc Bartoletti](https://github.com/lbartoletti)
## Upravljanje podacima
### Mogućnost: Prevlačenje u vidžet datoteke spoljnog skladišta
Korisnici sada mogu prevlačiti stavke u vidžet spoljnog resursa kada je spoljno skladište pravilno definisano i podešeno.

![image27](images/entries/038bb187a174a4c491f3f2db6ef03cec5b75e43d.gif)

Razvoj ove mogućnosti finansirao je [Lille Metropole](https://www.lillemetropole.fr/)

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
### Mogućnost: Veličina datoteka i datum izmene u svojstvima sloja
Informativni panel svojstava sloja sada prikazuje veličinu i datum poslednje izmene datotečnih skupova podataka. Podaci su dostupni i u informativnom odeljku pregledača. Za skupove sa više datoteka veličina je zbir svih pripadajućih pomoćnih datoteka.

![image28](images/entries/10c72ab958bb1e7a59f8f81afb81d33780ed0834.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Preimenovanje datoteka u QGIS pregledaču
Podmeniju upravljanja datotekama dodata je radnja preimenovanja. Ako skup ima više pratećih datoteka, i one se odgovarajuće preimenuju.

Ako je datoteka sloj tekućeg projekta, korisnik dobija upozorenje i pitanje da li automatski ažurirati sve njegove putanje.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Dodavanje GPX sloja premešteno u upravljač izvorima podataka
Funkcija dodavanja GPX slojeva iz GPS dodatka premeštena je na novu stranicu „Dodaj GPS podatke” upravljača izvorima.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Učitavanje projekata iz GPKG-a prevlačenjem
Ranije su se pri prevlačenju GPKG-a nudili samo slojevi objekata za učitavanje.

QGIS sada prikazuje i projekte ugrađene u GPKG pri prevlačenju datoteke na kartu.

![image29](images/entries/3672e8bb8d50bf1593252343da8fd8ff78a46535.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Podrška za spoljna skladišta
QGIS sada ima API za spoljna skladišta, prema predlogu [QEP 196](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/196).

Realizacija obuhvata:
- API za spoljna skladišta
- Registar svih pozadinskih sistema spoljnih skladišta
- Spoljno skladište SimpleCopy koje čuva izabrani resurs na određenom mestu diska
- Podršku za WebDAV

Dodat je vidžet za podešavanje i prikaz pozadinskih sistema i komponenti. Režim datoteke ili direktorijuma trenutno nije vidljiv kada je izabrano spoljno skladište, a relativne putanje su skrivene jer se na njega ne odnose.

![image30](images/entries/c16663cabec529b113bb73919141bf50bf142c9e.gif)

Razvoj ove mogućnosti finansirao je [Lille Metropole](https://www.lillemetropole.fr/)

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
## Obrasci i vidžeti
### Mogućnost: Radnje obrazaca u uređivaču sa prevlačenjem
Radnje sloja sada su dostupne u obrascima uređivača sa prevlačenjem

![image31](images/entries/d8af279071ac38fdc63fbd3980077155db39bd0f.gif)

Razvoj ove mogućnosti finansirao je [kanton Zoloturn, Amt für Geoinformation](https://geo.so.ch/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Легенда слоја
### Mogućnost: Zamenska ikonica u legendi rasterskih slojeva
Nova opcija omogućava izbor zamenske slike za stavku legende rastera ili vektora. Korisna je, na primer, za rastere QGIS servera jer umesto dugih spiskova vrednosti palete u GetLegendGraphic daje prilagođeni rezultat.

![image32](images/entries/f06524b9f422ee1ced55d9d79b816cabc5ea212d.webp)

Razvoj ove mogućnosti finansirao je [kanton Glarus](https://www.gl.ch/verwaltung/bau-und-umwelt/hochbau/raumentwicklung-und-geoinformation/geoportal-kanton-glarus.html/808)

Ovu mogućnost je razvio [mhugent](https://github.com/mhugent)
## Alatke za analizu
### Mogućnost: Funkcija if() u rasterskom kalkulatoru
Dugo očekivana mogućnost je podrška za jednostavne if() uslove u rasterskom kalkulatoru.

Iako su uslovni izrazi odavno podržani u rasterskom kalkulatoru, njihova sintaksa i struktura često su bile opširne i složene.

Rasterski kalkulator sada podržava jednostavnu sintaksu `if ( condition , option1 , option2 )`: ako je uslov tačan, koristi se prva opcija, inače druga.

![image33](images/entries/c5d6968380879133ddb31ab2d0f755d6d2048402.gif)

Ovu mogućnost je razvio [Francesco Bursi](https://github.com/Franc-Brs)
### Mogućnost: Virtuelni rasteri u rasterskom kalkulatoru
Rasterski kalkulator dobio je podršku za virtuelnog dobavljača, pa se operacije mogu izvoditi bez zadavanja izlazne datoteke ili upisa rezultata na disk.

Opcija se uključuje poljem „Izradi raster u hodu umesto upisa sloja na disk” i podržana je kroz PyQGIS API.

Rezultujući slojevi mogu se koristiti u daljim analizama i dobiti korisnički naziv. Ako naziv nije zadat, dobija se prema formuli izrade.

![image34](images/entries/844b2b463a26d035fe25d43d7221a24a570ac615.gif)

Ovu mogućnost je razvio [Francesco Bursi](https://github.com/Franc-Brs)
## Обрада
### Mogućnost: Parametar sloja napomena za obradu
Okvir obrade dobio je tip parametra za sloj napomena i algoritam za prenos stavki glavnog sloja u sporedne slojeve napomena. To omogućava promenu njihovog položaja među slojevima.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: POST u algoritmu FileDownloader
Pri preuzimanju datoteke alatkom FileDownloader sada se bira GET ili POST zahtev.

Ako je zadat POST parametar, upitu se mogu dodati DATA podaci.

To je korisno, na primer, za duže zahteve Overpass API-ju pri preuzimanju OSM podataka.

![image35](images/entries/89bee20177cb03e453300ae291ae879649e963ab.webp)

Razvoj ove mogućnosti finansirao je [3Liz](https://www.3liz.com)

Ovu mogućnost je razvio [Étienne Trimaille](https://github.com/Gustry)
### Mogućnost: Algoritmi „Izaberi unutar rastojanja” i „Izdvoji unutar rastojanja”
Novi algoritmi biraju ili izdvajaju objekte jednog sloja unutar zadatog rastojanja od objekata drugog referentnog sloja.

Provera rastojanja temeljno je optimizovana prostornim indeksima radi ograničenja broja preuzetih objekata i automatskog prepuštanja provere serveru za PostGIS slojeve.

Parametar rastojanja može biti i definisan podacima.

Razvoj ove mogućnosti finansirao je QTIBIA Engineering

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Parametar oblaka tačaka u obradi
Okvir obrade dobio je parametar oblaka tačaka, koji filtrira takve slojeve u parametrima sloja i više slojeva. To omogućava izvorne algoritme oblaka tačaka i bolju podršku drugih dobavljača.

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Uklanjanje dodatka GPS importer
Preostale funkcije GPS alatki prenete su u tri nova algoritma obrade:
- Претвори GPS податке
- Пошаљи GPS податке на уређај
- Преузми GPS податке са уређаја

Zato je dodatak za GPS uvoz postao suvišan i potpuno je uklonjen.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Algoritam pretvaranja tipa GPX objekta
Alatka pretvaranja tipa GPX objekta preneta je u algoritam obrade koji koristi GPSBabel za pretvaranje tipova, na primer svih putnih tačaka u objekat rute.

Predviđen je kao neposredna zamena prethodnog toka rada GPS dodatka, uz sve prednosti i poboljšanja okvira obrade.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Dodavanje rastućeg polja sa opcijom modulo
Algoritam dodaje celobrojnu kolonu sa vrednostima koje rastu od START do granice, uz grupisanje koje ponovo počinje od START za sledeću grupu.

Opcija „modulo brojač” vraća brojač na početnu vrednost kada se dostigne zadati modulo. Vrednost 0 isključuje opciju.

Ovu mogućnost je razvio [Loïc Bartoletti](https://github.com/lbartoletti)
### Mogućnost: Parametar trajanja
Okviru obrade dodat je novi parametar trajanja radi lakše izrade vremenskih algoritama.

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Prostorno-vremensko grupisanje ST-DBSCAN
QGIS 3.22 ima novi prostorno-vremenski ST-DBSCAN algoritam, koji grupiše tačkaste objekte pomoću 2D realizacije grupisanja prema prostorno-vremenskoj gustini sa šumom.

Za detalje pogledajte sledeće radove:
- Ester, M., H. P. Kriegel, J. Sander, and X. Xu, \"A Density-Based Algorithm for Discovering Clusters in Large Spatial Databases with Noise\". In: Proceedings of the 2nd International Conference on Knowledge Discovery and Data Mining, Portland, OR, AAAI Press, pp. 226-231. 1996
- Birant, Derya, and Alp Kut. \"ST-DBSCAN: An algorithm for clustering spatial--temporal data.\" Data & Knowledge Engineering 60.1 (2007): 208-221.
- Peca, I., Fuchs, G., Vrotsou, K., Andrienko, N. V., & Andrienko, G. L. (2012). Scalable Cluster Analysis of Spatial Events. In EuroVA@ EuroVis.

![image36](images/entries/10136b7563df169c40e2c20a96fe75b6ed93e16f.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Neizvorni dobavljači obrade izdvojeni u zasebne dodatke
Prema diskusiji u [QEP 226](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/226), SAGA, GRASS i OTB izdvojeni su u nezavisne dodatke.

To sprečava probleme učitavanja Obrade ako je neki dobavljač neispravan i olakšava buduće pretvaranje u spoljne dodatke.

SAGA i GRASS uključeni su podrazumevano, pa se korisničko iskustvo ne menja. OTB se po potrebi uključuje u upravljaču dodacima, koji sada kontroliše uključivanje i isključivanje svih ovih dobavljača.

Promena je uglavnom interna: korisnici samo primenjuju upravljač dodacima za aktiviranje i deaktiviranje SAGA, GRASS i OTB dobavljača.

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
## Opcije aplikacije i projekta
### Mogućnost: Izvoz svih prečica tastature u XML ili PDF
Ranije su se u XML izvozile samo korisničke prečice. Bez prilagođenih prečica nastajala je prazna datoteka.

Nova opcija izvozi sve dostupne prečice u XML ili generiše PDF spisak svih definisanih QGIS prečica.

![image37](images/entries/1822a5ace82d1e8030ed3d563c07f6b9b6fc3901.webp)

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Podešavanje GPSBabel uređaja premešteno u globalna podešavanja
GPSBabel podešavanja premeštena su iz zastarelog GPS dodatka na novu stranicu glavnog dijaloga podešavanja.

![image38](images/entries/d61c12a455d85b290431d5ff461de15db0afb446.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Podrazumevana struktura putanja novih projekata
QGIS je u svojstvima projekta dopuštao izbor apsolutnih ili relativnih putanja, ali su podrazumevane uvek bile relativne.

Nova opcija programa zadaje apsolutne ili relativne putanje za nove projekte. Kao podrazumevani format qgz ili qgs, čuva se globalno za svaki korisnički profil.

Ovu mogućnost je razvio [mhugent](https://github.com/mhugent)
### Mogućnost: Najveća veličina keša u QGIS podešavanjima
U datoteci `qgis_global_settings.ini` može se zadati najveća veličina keša slika u bajtovima.

Keš čuva simboliku i slike rasporeda. Za slike visoke rezolucije u štampi treba povećati ovu vrednost.

Podrazumevana vrednost je 100 MB.

Razvoj ove mogućnosti finansirao je [3Liz](https://www.3liz.com/)

Ovu mogućnost je razvio [David Marteau](https://github.com/dmarteau)
## Претраживач
### Mogućnost: Bolje brisanje datoteka u pregledaču
Radnja brisanja u QGIS pregledaču unapređena je na više načina:
- Dosledno se primenjuje na sve tipove datoteka
- Podržano je brisanje više izabranih datoteka uz potvrdu
- Pre brisanja proverava se da li projekat koristi datoteke. Ako ih koristi, korisnik bira otkazivanje, brisanje uz uklanjanje slojeva ili brisanje uz zadržavanje slojeva.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Vidžet rezultata API-ja veza
U okviru prenosa upravljanja tabelama iz upravljača bazama u pregledač, prema [QEP 205](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/205), novi SQL dijalog pregledača izvršava upite i naredbe nad:
- Vezama sa bazama
- Stavkama šema
- Stavkama tabela

Podržane su i napredne mogućnosti:
- Preuzimanje API tokena i redova u više niti bez blokiranja interfejsa
- Potpuno prekidiv API
- Postepeno učitavanje objekata u rezultatima (fetchMore API)

![image39](images/entries/a4d260146fe4267a34d9db97495df2b244f5d7ff.gif)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Dobavljači podataka
### Mogućnost: Transakcije u MSSQL dobavljaču
MSSQL dobavljaču dodata je podrška za transakcije.

Interfejs se ne menja: transakciono uređivanje uključuje se kao kod drugih dobavljača, opcijom „Automatski izrađuj grupe transakcija gde je moguće” na kartici izvora podataka u svojstvima projekta.

MSSQL transakcija podrazumevano blokira pristup istim podacima drugim klijentima. Ako klijent započne transakciju i doda ili izmeni objekat, ostali ne mogu pročitati tabelu do završetka transakcije.

Postoji podešavanje baze `READ_COMMITTED_SNAPSHOT`, podrazumevano `OFF`.

Uključivanjem baza radi slično PostgreSQL-u: transakcije ne blokiraju i podržane su višestruke verzije podataka. Ovo podešava administrator i QGIS ga ne može automatski promeniti pri povezivanju, ali se može uključiti sledećim upitom:
``` sql
ALTER DATABASE my_db SET READ_COMMITTED_SNAPSHOT ON
```
U većini slučajeva sa transakcijama preporučuje se uključivanje da bi se izbegli zastoji QGIS-a ili drugih klijenata.

Razvoj ove mogućnosti finansirao je [ms.GIS](http://www.msgis.com)

Ovu mogućnost je razvio [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Sistemske i interne tabele pri izboru podslojeva
Dijalogu izbora podslojeva dodata je opcija prikaza sistemskih i internih tabela. Podrazumevano je isključena, ali pomaže korisnicima kojima su takve tabele potrebne za pregled i obradu.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Automatsko čitanje i pretvaranje ESRI Personal Geodatabase metapodataka
Pored File Geodatabase i shp.xml metapodataka, sada su podržane i ESRI lične geobaze, odnosno .mdb datoteke

Zahteva GDAL 3.4+

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Opšti dobavljač stavki za sve datotečne izvore podataka
Dobavljač koristi QgsProviderRegistry::querySublayers za automatsku izradu odgovarajućih stavki pregledača svih datotečnih izvora, nezavisno od dobavljača mdal, gdal, ogr, pdal ili ept.

Izvori koje podržava više dobavljača tako se objedinjuju u jednu proširivu stavku pregledača sa svim povezanim ili ugnježđenim elementima. GeoPDF i KML/KMZ često sadrže i rastere i vektore, dok se .nc može čitati kao mreža ili raster.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## QGIS Server
### Mogućnost: Više MetadataUrl adresa
QGIS Server ranije je podržavao samo jedan URL metapodataka, a sada dopušta više krajnjih tačaka u definiciji servisa.

![image40](images/entries/8e644bb4823b8da291e1e2b2dd1ca472d3d57246.webp)

Razvoj ove mogućnosti finansirao je [Ifremer](https://wwz.ifremer.fr/)

Ovu mogućnost je razvio [Étienne Trimaille](https://github.com/Gustry)
### Mogućnost: Verzija u komandnim alatkama QGIS Server-a
Komandne alatke često imaju argumente `-v` i `--version`. Zato su dodati `--version` i njegov alias `-v` za prikaz verzije QGIS-a u sledećim alatkama:
- qgis_process
- qgis_mapserv.fcgi
- qgis_mapserver

Razvoj ove mogućnosti finansirao je [3Liz](https://www.3liz.com/)

Ovu mogućnost je razvio [Étienne Trimaille](https://github.com/Gustry)
## Mogućnosti programiranja
### Mogućnost: Skriptabilni koder vektorskih pločica
Dodata metoda `writeSingleTile` klase `QgsVectorTileWriter` omogućava kodiranje jedne vektorske pločice u memorijski bafer, za PyQGIS i QGIS Server tokove rada sa vektorskim pločicama.

Ovu mogućnost je razvio [David Marteau](https://github.com/dmarteau)
### Mogućnost: Kodiranje i upis vektorskih pločica u CRS-u različitom od EPSG:3857
QGIS API proširen je za kodiranje i upis vektorskih pločica u druge CRS-ove osim EPSG:3857.

Prema Mapbox Vector Tile specifikaciji pločica predstavlja podatke kvadratnog obuhvata u projekciji. Treba da sadrži informacije o granicama i projekciji, ali format pretpostavlja da ih dekoder zna pre dekodiranja.

Razvoj ove mogućnosti finansirao je Ifremer

Ovu mogućnost je razvio [rldhont](https://github.com/rldhont)
### Mogućnost: Filter DistanceWithin u QgsFeatureRequest
QgsFeatureRequest dobio je opciju za traženje objekata unutar zadatog rastojanja od referentne geometrije

Novi enum Qgis::SpatialFilterType određuje da li zahtev nema prostorni filter, koristi BoundingBox kroz setFilterRect ili novi DistanceWithin.

Na primer, sledeći zahtev dobija sve objekte unutar 50 jedinica karte od zadatog linijskog niza:
``` python
QgsFeatureRequest().setDistanceWithin(QgsGeometry.fromWkt('LineString(0 0, 10 0, 12 1)'), 50)
```
Filteri rastojanja, kao filteri graničnog okvira, nezavisni su od atributskih i identifikatorskih filtera, poput izraza i ID-jeva objekata.

Iteratori dobavljača mogu prepustiti pretragu bazi. PostgreSQL dobavljač, na primer, može koristiti `ST_DWithin` radi najboljeg iskorišćenja indeksa.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: API za unapred zadate vrednosti kombinovanog polja
Novi API prikazuje tekstualni parametar kao kombinovano polje sa zadatim izborima u grafičkim alatkama obrade.

Ponekad je poželjno ograničiti tekstualni unos na unapred utvrđene važeće vrednosti koje se razlikuju među instalacijama.

Na primer, parametar naziva štampača treba da nudi instalirane štampače, ali se njihovi nazivi razlikuju i enum nije prikladan.

To se podržava opcijom „value_hints” u metapodacima omotača vidžeta, kao u primeru ispod.

Ovo usmerava korisnike ka važećim vrednostima u grafičkom interfejsu, ali ne ograničava tekst prihvaćen kroz PyQGIS ili drugo pokretanje bez interfejsa. Algoritmi treba ispravno da obrade i ostale vrednosti.
``` python
param = QgsProcessingParameterString( 'PRINTER_NAME', 'Printer name')
# show only printers which are available on the current system as options
# for the string input.
param.setMetadata( {'widget_wrapper': { 'value_hints': ['Inkjet printer', 'Laser printer'] } })
```
Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: QgsExifTools dobija vrednosti oznaka
Klasa QgsExifTools sada čita pojedinačne EXIF oznake slika funkcijom readTag.

Na primer: `QgsExifTools.readTag('/my/photo/0997.JPG'), 'Exif.Image.DateTime')`

Poznate EXIF vremenske oznake automatski se pretvaraju u Q{Date,Time,DateTime} objekte, olakšavajući rad i povezivanje sa ostatkom API-ja.

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
## Značajne ispravke
### Ispravke grešaka autora Even Rouault
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) | Napomena |
| --- | --- | --- | --- | --- |
| Problem parsiranja WFS/GML, ali QGIS ispravno učitava GML kao datoteku? | [#45017](https://github.com/qgis/QGIS/issues/45017) | Nije greška |  |  |
| POST zahtev izmene vremenske oznake ne poštuje zadati format | [#44990](https://github.com/qgis/QGIS/issues/44990) | Neće se ispravljati / nije greška |  |  |
| Upozorenje „Nije moguće napraviti privremeni SpatiaLite keš” pri dodavanju mnogo WFS slojeva | [#44971](https://github.com/qgis/QGIS/issues/44971) | Дупликат |  |  |
| QGIS pravi neispravan filter WFS GetFeature zahteva | [#43957](https://github.com/qgis/QGIS/issues/43957) | [PR #45043](https://github.com/qgis/QGIS/pull/45043) | [PR #45053](https://github.com/qgis/QGIS/pull/45053) |  |
| WFS sloj se ne iscrtava kada se traženi CRS razlikuje od CRS-a projekta i uključeno je traženje samo objekata u vidljivom obuhvatu | [#44054](https://github.com/qgis/QGIS/issues/44054) | [PR #45044](https://github.com/qgis/QGIS/pull/45044) | [PR #45047](https://github.com/qgis/QGIS/pull/45047) |  |
| WFS sloj sa filterom za nepostojeći atribut postaje neispravan | [#43950](https://github.com/qgis/QGIS/issues/43950) | [PR #45045](https://github.com/qgis/QGIS/pull/45045) | [PR #45052](https://github.com/qgis/QGIS/pull/45052) |  |
| Novi shapefile sloj neprimetno prepisuje postojeće datoteke | [#44299](https://github.com/qgis/QGIS/issues/44299) | [PR #45207](https://github.com/qgis/QGIS/pull/45207) | [PR #45240](https://github.com/qgis/QGIS/pull/45240) |  |
| QGIS na Linux-u se ruši pri istovremenom otvaranju više GeoPackage datoteka | [#43620](https://github.com/qgis/QGIS/issues/43620) | [PR #45211](https://github.com/qgis/QGIS/pull/45211) | Не |  |
| Pad u QgsPointCloudLayerRenderer pri zatvaranju tokom iscrtavanja | [#44144](https://github.com/qgis/QGIS/issues/44144) | [PR #45227](https://github.com/qgis/QGIS/pull/45227) | [PR #45241](https://github.com/qgis/QGIS/pull/45241) |  |
| Alatke geoobrade izazivaju SIGBUS u libgeos-u | [#45226](https://github.com/qgis/QGIS/issues/45226) | [geos PR 481](https://github.com/libgeos/geos/pull/481) | Није доступно |  |
| QGIS se ruši posle učitavanja WMS-a skriptom i zumiranja | [#44095](https://github.com/qgis/QGIS/issues/44095) | [PR #45254](https://github.com/qgis/QGIS/pull/45254) | Не | Uglavnom problem korišćenja |
| Neočekivano veliki ceo broj u GeoPackage-u | [#45178](https://github.com/qgis/QGIS/issues/45178) | Nije greška |  |  |
| Atributi: dugme Ažuriraj sve pravi oštećena polja u GeoJSON datoteci | [#45139](https://github.com/qgis/QGIS/issues/45139) | [GDAL PR 4552](https://github.com/OSGeo/gdal/pull/4552) | Није доступно |  |
| Upravljač WFS vezama nedosledno koristi URL-ove GetCapabilities dokumenta | [#45242](https://github.com/qgis/QGIS/issues/45242) | [PR #45267](https://github.com/qgis/QGIS/pull/45267) | [PR #45273](https://github.com/qgis/QGIS/pull/45273) |  |
| QGIS se ruši ako se mrežna veza izgubi dok je rasterski sloj učitan | [#45293](https://github.com/qgis/QGIS/issues/45293) | [GDAL PR 4560](https://github.com/OSGeo/gdal/pull/4560) | Није доступно |  |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://www.qgis.org/)

Greške je ispravio [Even Rouault](https://www.spatialys.com/)
### Ispravke grešaka autora Alessandro Pasotti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) | Napomena |
| --- | --- | --- | --- | --- |
| Upravljač izvorima: dijalog ArcGIS REST servera zatvara se pri dodavanju sloja | [#45050](https://github.com/qgis/QGIS/issues/45050) | [PR #45059](https://github.com/qgis/QGIS/pull/45059) | n/a |  |
| Opcija prikaza vrednosti bez podataka nije dostupna u svojstvima rastera | [#44949](https://github.com/qgis/QGIS/issues/44949) | [PR #45063](https://github.com/qgis/QGIS/pull/45063) | Nije kritično |  |
| Raster se ne iscrtava posle promene izvora u kombinaciji sa određenom stavkom rasporeda | [#44929](https://github.com/qgis/QGIS/issues/44929) | [PR #45074](https://github.com/qgis/QGIS/pull/45074) | [PR #45083](https://github.com/qgis/QGIS/pull/45083) |  |
| Ažuriranje izabranih ID-jeva objekata pre emitovanja featuresDeleted | [#44921](https://github.com/qgis/QGIS/issues/44921) | [PR #45078](https://github.com/qgis/QGIS/pull/45078) | Nije kritično |  |
| sample() i identify() iz QgsRasterDataProvider ne daju uvek istu vrednost | [#44902](https://github.com/qgis/QGIS/issues/44902) | [PR #45086](https://github.com/qgis/QGIS/pull/45086) | [PR #45145](https://github.com/qgis/QGIS/pull/45145) |  |
| Kopiranje objekata sa višerednim tekstom u drugi projekat ne radi ispravno | [#44989](https://github.com/qgis/QGIS/issues/44989) | [PR #45129](https://github.com/qgis/QGIS/pull/45129) | Nije kritično |  |
| Projektovanje koordinata oznaka za višetačkastu geometriju ruši QGIS | [#45148](https://github.com/qgis/QGIS/issues/45148) | [PR #45150](https://github.com/qgis/QGIS/pull/45150) | Не |  |
| Kopiranju i nalepljivanju kategorije stila „Obrazac” nedostaju neka podešavanja | [#45146](https://github.com/qgis/QGIS/issues/45146) | Možda se neće ispravljati; proverava se sa m-kuhn i 3nids |  |  |
| Dodavanje tačke u memorijski višetačkasti sloj ruši QGIS | [#45152](https://github.com/qgis/QGIS/issues/45152) | [PR #45157](https://github.com/qgis/QGIS/pull/45157) |  |  |
| Atributi: dugme Ažuriraj sve pravi oštećena polja u GeoJSON datoteci | [#45139](https://github.com/qgis/QGIS/issues/45139) | [PR #45174](https://github.com/qgis/QGIS/pull/45174) | Не |  |
| Nadređeni WMS sloj dodat kroz pregledač ne koristi podrazumevani stil | [#45192](https://github.com/qgis/QGIS/issues/45192) | [PR #45209](https://github.com/qgis/QGIS/pull/45209) | Не |  |
| Vidžet boje prikaza vrednosti bez podataka ne ažurira se automatski u panelu stilizovanja | [#45132](https://github.com/qgis/QGIS/issues/45132) | [PR #45264](https://github.com/qgis/QGIS/pull/45264) | n/a |  |
| PostGIS greška pri izmeni atributa i geometrije: pripremljena naredba „updatefeature” već postoji | [#45100](https://github.com/qgis/QGIS/issues/45100) | [PR #45266](https://github.com/qgis/QGIS/pull/45266) | Na čekanju |  |
| Zamena stila fonta tabele atributa u rasporedu ne prikazuje polja | [#45098](https://github.com/qgis/QGIS/issues/45098) | [PR #45269](https://github.com/qgis/QGIS/pull/45269) | Na čekanju |  |
| WFS sloj QGIS servera ne iscrtava se zbog redosleda koordinatnih osa | [#45216](https://github.com/qgis/QGIS/issues/45216) | [PR #45270](https://github.com/qgis/QGIS/pull/45270) | Nije kritično |  |
| Raster izrađen pomoću rasterio sa transformacijom identiteta ne iscrtava se | [#45324](https://github.com/qgis/QGIS/issues/45324) | Provereno, verovatno nije greška |  |  |
| SQL upit upravljača bazama izvršava se dvaput | [#45318](https://github.com/qgis/QGIS/issues/45318) | [PR #45351](https://github.com/qgis/QGIS/pull/45351) | Na čekanju |  |
| Virtuelni sloj ne podržava slojeve čiji naziv počinje brojem | [#45347](https://github.com/qgis/QGIS/issues/45347) | [PR #45354](https://github.com/qgis/QGIS/pull/45354) | Na čekanju |  |
| Prikaz broja objekata broji NULL u nultoj kategoriji | [#45280](https://github.com/qgis/QGIS/issues/45280) | [PR #45361](https://github.com/qgis/QGIS/pull/45361) | Na čekanju |  |
| Kopiranje tabele prevlačenjem u Pregledaču (2) ne kopira ispravno strukturu | [#45286](https://github.com/qgis/QGIS/issues/45286) | [PR #45375](https://github.com/qgis/QGIS/pull/45375) | Не |  |
| Pogrešan histogram za rasterske podatke tipa byte | [#45379](https://github.com/qgis/QGIS/issues/45379) | [PR #45400](https://github.com/qgis/QGIS/pull/45400) | Na čekanju |  |
| Nedoslednost obrazaca za QgsServerOgcApiHandler | [#45439](https://github.com/qgis/QGIS/issues/45439) | [PR #45450](https://github.com/qgis/QGIS/pull/45450) | Na čekanju |  |
| QGIS Server — WMS GetPrint zahtev ne uspeva sa ATLAS_PK | [#30817](https://github.com/qgis/QGIS/issues/30817) | [PR #45521](https://github.com/qgis/QGIS/pull/45521) | Na čekanju |  |
| Ključ projectsInDatabase ne čuva se u XML-u PostGIS veza | [#45508](https://github.com/qgis/QGIS/issues/45508) | [PR #45523](https://github.com/qgis/QGIS/pull/45523) | Na čekanju |  |
| Promena vrednosti u obrascu tabele atributa ne aktivira dugme Sačuvaj | [#45527](https://github.com/qgis/QGIS/issues/45527) | [PR #45532](https://github.com/qgis/QGIS/pull/45532) | Na čekanju |  |
| Izrada Spatialite okidača kroz upravljač bazama ne radi | [#45420](https://github.com/qgis/QGIS/issues/45420) | [PR #45553](https://github.com/qgis/QGIS/pull/45553) | Не |  |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://www.qgis.org/)

Greške je ispravio [Alessandro Pasotti](https://www.qcooperative.net/)
### Ispravke grešaka autora Peter Petrik
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) | Napomena |
| --- | --- | --- | --- | --- |
| QGIS 3.20 na Mac-u se ruši pri emitovanju određenih Qt signala | [#44182](https://github.com/qgis/QGIS/issues/44182) | [QGIS-Mac-Packager Commit bf925f311](https://github.com/qgis/QGIS-Mac-Packager/commit/bf925f3118a5d51080dfed46dddcb7cba3bbbc00) | n/a |  |
| Nije moguć pregled LAS datoteka zapisanih u koordinatama WGS84 (EPSG:4326) | [#44755](https://github.com/qgis/QGIS/issues/44755) | Duplikat prijave [#41765](https://github.com/qgis/QGIS/issues/41765) |  |  |
| macOS: simbol \_\_cg_jpeg_resync_to_restart nije pronađen pri reprojektovanju rastera alatkom GDAL warp | [#40164](https://github.com/qgis/QGIS/issues/40164) | не | не | Više nije problem u noćnoj verziji (qgis-deps-0.9) |
| Upravljač izvorima podataka pogrešno određuje obuhvat PostGIS rastera na macOS-u | [#43042](https://github.com/qgis/QGIS/issues/43042) | [PR #45322](https://github.com/qgis/QGIS/pull/45322) | Na čekanju |  |
| Ikonice nisu vidljive u beleškama sloja | [#44425](https://github.com/qgis/QGIS/issues/44425) | [PR #45332](https://github.com/qgis/QGIS/pull/45332) | n/a |  |
| Nije moguće otvoriti ASCII FLO-2D datoteke kao mrežasti sloj | neprijavljeno | [PR #45349](https://github.com/qgis/QGIS/pull/45349) | n/a |  |
| Problem kodiranja pri korišćenju GRASS obrade na macOS-u | [#41870](https://github.com/qgis/QGIS/issues/41870) | [PR #45399](https://github.com/qgis/QGIS/pull/45399) | Nije kritično — postoji zaobilazno rešenje |  |
| Uvoz Matplotlib QT pozadine ne radi na macOS-u | [#45398](https://github.com/qgis/QGIS/issues/45398) | Istraga |  |  |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://www.qgis.org/)

Greške je ispravio [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk/)
### Greške je ispravio Sandro Santilli
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) | Napomena |
| --- | --- | --- | --- | --- |
| QgsGeos::prepareGeometry i QgsGeos::cacheGeos učinjeni idempotentnim | neprijavljeno | [PR #45147](https://github.com/qgis/QGIS/pull/45147) |  |  |
| Dodata metoda distanceWithin virtuelnoj klasi QgsGeometryEngine | neprijavljeno | [PR #45057](https://github.com/qgis/QGIS/pull/45057) |  |  |
| Omogućeno pozivanje testdata_pg.sh iz bilo kog direktorijuma | neprijavljeno | [PR #45378](https://github.com/qgis/QGIS/pull/45378) |  |  |
| TestPyQgsPostgresProvider.testGeneratedColumns učinjen idempotentnim | neprijavljeno | [PR #45415](https://github.com/qgis/QGIS/pull/45415) |  |  |
| Unapređeni dokumentacija i skripta pripreme PostgreSQL testne baze | neprijavljeno | [PR #45413](https://github.com/qgis/QGIS/pull/45413) |  |  |
| Dodat GEOS DistanceWithin API | [GEOS Ticket #1124](https://trac.osgeo.org/geos/ticket/1124) | [GEOS commit #ba10ba4508a](https://trac.osgeo.org/geos/changeset/ba10ba4508af887a1a78bbc632ab45d89ce3242c/git) | [GEOS Issue #472](https://github.com/libgeos/geos/issues/472) |  |
| Test Postgres dobavljača učinjen idempotentnim | [#45417](https://github.com/qgis/QGIS/issues/45417) | [PR #45418](https://github.com/qgis/QGIS/pull/45418) |  |  |
| Korišćenje GEOSDistanceWithin kada je dostupan | neprijavljeno | [PR #45340](https://github.com/qgis/QGIS/pull/45340) |  |  |
| Smanjenje broja GEOS pretvaranja i priprema geometrija | neprijavljeno | [PR #45195](https://github.com/qgis/QGIS/pull/45195) |  |  |
| Više heuristika za odluku da li prolaziti kroz ciljni izvor | neprijavljeno | [PR #45339](https://github.com/qgis/QGIS/pull/45339) |  |  |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://www.qgis.org/)

Greške je ispravio [Sandro Santilli](https://strk.kbt.io/)
### Greške je ispravio Loïc Bartoletti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) | Napomena |
| --- | --- | --- | --- | --- |
| Više const odrednica u geometriji | Nije prijavljeno / performanse | [PR #45217](https://github.com/qgis/QGIS/pull/45217) |  |  |
| QgsFeature::setId: unapređena dokumentacija sa upozorenjem | [#44898](https://github.com/qgis/QGIS/issues/44898) | [PR #45189](https://github.com/qgis/QGIS/pull/45189) | [PR #45229](https://github.com/qgis/QGIS/pull/45229) |  |
| Provera geometrija: proširen FeatureID | [#44250](https://github.com/qgis/QGIS/issues/44250) | [PR #45191](https://github.com/qgis/QGIS/pull/45191) | [PR #45229](https://github.com/qgis/QGIS/pull/45229) |  |
| Alatka za temena: ispravka pomeranja na Z sloju sa različitim CRS-ovima, sa Vincentom Cloarecom | Nije prijavljeno | [PR #45020](https://github.com/qgis/QGIS/pull/45020) | Nije preneto u stariju verziju. Uvodi nove metode. |  |
| Ispravka URI-ja dimenzija Z/M kroz upravljač bazama. | [#34894](https://github.com/qgis/QGIS/issues/34894) | [PR #45223](https://github.com/qgis/QGIS/pull/45223) | [PR #45304](https://github.com/qgis/QGIS/pull/45304) |  |
| \[ISPRAVKA\] Podrška za krive pri inicijalizaciji GeometryValidator-a | Nije prijavljeno | [PR #45272](https://github.com/qgis/QGIS/pull/45272) |  |  |
| Izgradnja ne uspeva: „None” nije član „QgsField::ConfigurationFlags” | [#44681](https://github.com/qgis/QGIS/issues/44681) | Neće se ispravljati / nije greška |  |  |
| Unija ne uspeva sa tačkastim i poligonskim slojem | [#44801](https://github.com/qgis/QGIS/issues/44801) | Razlika između GEOS-a 3.8 i 3.9 |  |  |
| Redosled prstenova u MultiPolygon WKT-u može ostaviti preklapanja pri brisanju rupa (native:deleteholes) | [#44424](https://github.com/qgis/QGIS/issues/44424) | Za sada bez ispravke. GEOS može rešiti problem, ali uklanja Z/M i segmentira luk. |  |  |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://www.qgis.org/)

Greške je ispravio [Loïc Bartoletti](https://www.oslandia.com/)
### Ispravke grešaka autora Denis Rouzaud
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) | Napomena |
| --- | --- | --- | --- | --- |
| Regresija: pretvaranje višedelnih u jednodelne objekte izaziva Python grešku | [#45331](https://github.com/qgis/QGIS/issues/45331) | [PR #45348](https://github.com/qgis/QGIS/pull/45348) |  |  |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://www.qgis.org/)

Greške je ispravio [Denis Rouzaud](https://www.opengis.ch/)
### Ispravke grešaka autora Julien Cabieces
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) | Napomena |
| --- | --- | --- | --- | --- |
| Stilovi u bazi ne rade sa Postgres dobavljačem i slojevima bez geometrije | [#44749](https://github.com/qgis/QGIS/issues/44749) | [PR #45075](https://github.com/qgis/QGIS/pull/45075) | [PR #45102](https://github.com/qgis/QGIS/pull/45102) |  |
| Ikonica beleški sloja ne prikazuje se pri kopiranju i nalepljivanju stila | [#44692](https://github.com/qgis/QGIS/issues/44692) | [PR #45302](https://github.com/qgis/QGIS/pull/45302) | Nije potrebno |  |
| Nejasne JSON greške | [#42832](https://github.com/qgis/QGIS/issues/42832) | Nije moguće ponoviti |  |  |
| Tabela atributa: nedostaju objekti pri kopiranju iz privremenog sloja | [#42798](https://github.com/qgis/QGIS/issues/42798) | Nije moguće ponoviti (zatvoreno) |  |  |
| Prikaz obrasca pokazuje pogrešne priložene slike pri prolasku kroz objekte | [#42705](https://github.com/qgis/QGIS/issues/42705) | Već ispravljeno |  |  |
| Izrada virtuelnog rastera dodaje još jedan sloj pri izboru i promeni redosleda slojeva | [#44270](https://github.com/qgis/QGIS/issues/44270) | [PR #45092](https://github.com/qgis/QGIS/pull/45092) | [PR #45102](https://github.com/qgis/QGIS/pull/45102) |  |
| Opcije vidžeta priloga resetuju se pri ponovnom otvaranju njegovih svojstava | [#45089](https://github.com/qgis/QGIS/issues/45089) | Дупликат |  |  |
| Obrisani atributi se ne ponašaju kao obrisani i sprečavaju čuvanje sloja | [#39146](https://github.com/qgis/QGIS/issues/39146) | [PR #45176](https://github.com/qgis/QGIS/pull/45176) | [PR #45292](https://github.com/qgis/QGIS/pull/45292) |  |
| \[Postgres\] Podrazumevana vrednost prikazuje se umesto NULL | [#45198](https://github.com/qgis/QGIS/issues/45198) | [PR #45199](https://github.com/qgis/QGIS/pull/45199) | [PR #45291](https://github.com/qgis/QGIS/pull/45291) |  |
| Kopiranje objekta u GeoPackage-u postavlja NULL polje na podrazumevanu vrednost | [#44544](https://github.com/qgis/QGIS/issues/44544) | Pitanje: da li pri kopiranju objekta izračunavamo podrazumevanu vrednost NULL polja? |  |  |
| Uređivač QGIS izraza ne razrešava ispravno PostgreSQL tekstualne nizove | [#45290](https://github.com/qgis/QGIS/issues/45290) | [PR #45321](https://github.com/qgis/QGIS/pull/45321) |  |  |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://www.qgis.org/)

Greške je ispravio [Julien Cabieces](https://www.oslandia.com/)
### Ispravke grešaka autora Nyall Dawson
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) | Napomena |
| --- | --- | --- | --- | --- |
| Bez resetovanja stila mrežastog sloja pri promeni izvora | [#45391](https://github.com/qgis/QGIS/issues/45391) | [PR #45392](https://github.com/qgis/QGIS/pull/45392) | Није доступно |  |
| Ispravka pada pri iscrtavanju isečenih objekata i rezultata oblika | [#45190](https://github.com/qgis/QGIS/issues/45190) | [Izmena 6a4cdb36](https://github.com/qgis/QGIS/commit/6a4cdb36c91085c5bb1544fb02da1f83467a29d7) | [PR #45422](https://github.com/qgis/QGIS/pull/45422) |  |
| Ispravka pada alatki oznaka karte u projektima sa vektorskim pločicama | [#44486](https://github.com/qgis/QGIS/issues/44486) | [PR #45311](https://github.com/qgis/QGIS/pull/45311) | [PR #45390](https://github.com/qgis/QGIS/pull/45390) |  |
| Ispravka veličina simbola u metrima pri razmeri koje ne mogu biti negativne | [#45298](https://github.com/qgis/QGIS/issues/45298) | [Izmena 360351a](https://github.com/qgis/QGIS/commit/360351a02704c370545fb8f92c0bdafbdfa35b2e) | Nije prikladno za prenos u stariju verziju |  |
| Ispravka prepisivanja podrazumevanog stila GeoPackage slojeva | [#42811](https://github.com/qgis/QGIS/issues/42811) | [Izmena eef6939b96](https://github.com/qgis/QGIS/commit/eef6939b96407b3d050988be4a0eeb692ffc5b68) | [PR #45107](https://github.com/qgis/QGIS/pull/45107) |  |
| Ispravka zastoja pri iscrtavanju linija sa šarom crtica sastavljenom od nula | [#41994](https://github.com/qgis/QGIS/issues/41994) | [Izmena f4e2e900](https://github.com/qgis/QGIS/commit/f4e2e900eed16633ef0198f7b9a9152f395e173a) | [PR #45107](https://github.com/qgis/QGIS/pull/45107) |  |
| Ažuriranje podrazumevanih položaja traka alatki | neprijavljeno | [Izmena 77be95feac](https://github.com/qgis/QGIS/commit/77be95feac7391e58f6bd487f30e09ed8ed63651) | Није доступно |  |
| Bez prepisivanja postojećih izraza svojstava definisanih podacima pri interaktivnom pomeranju, rotaciji ili uređivanju oznaka | [PR #45279](https://github.com/qgis/QGIS/pull/45279) | [Izmena b30c17f0](https://github.com/qgis/QGIS/commit/b30c17f07d00850597d8bb1b2cfb1f454498b391) | Није доступно |  |
| Ispravka pada pri izlasku sa otvorenim CAD panelom | neprijavljeno | [Izmena 1fb21f69f](https://github.com/qgis/QGIS/commit/1fb21f69fede05cabb8f1d27a8ad24564ae16f3d) | Није доступно |  |
| Ispravka simbolike prema pravilima za kolone sa znakom „-” u nazivu | [#44379](https://github.com/qgis/QGIS/issues/44379) | [Izmena 51fa9840](https://github.com/qgis/QGIS/commit/51fa9840248135a7fe7ee181b7d645f3c591c9cc) | [Izmena 797367dde](https://github.com/qgis/QGIS/commit/797367dde65d6ab06f39f5c4636c2127c67aa9d1) |  |
| Sprečavanje zastoja pri crtanju ikonica simbola neprikladnih veličina u jedinicama karte | [#41149](https://github.com/qgis/QGIS/issues/41149) | [PR #45233](https://github.com/qgis/QGIS/pull/45233) | Nije prikladno za prenos u stariju verziju |  |
| Ispravka neprikladnog prikaza z/m vrednosti u CAD panelu za sloj bez z/m | neprijavljeno | [Izmena 55a76d1d](https://github.com/qgis/QGIS/commit/55a76d1d867c32f52ae4bd38ed671d44aa3ae92e) | Није доступно |  |
| Brže otkazivanje iscrtavanja karata sa složenim efektima | [#41149](https://github.com/qgis/QGIS/issues/41149) | [PR #45212](https://github.com/qgis/QGIS/pull/45212) | Nije prikladno za prenos u stariju verziju |  |
| CAD panel dostupan za geografski CRS, ali samo sa ograničenjima x/y/z/m | neprijavljeno | [PR #45185](https://github.com/qgis/QGIS/pull/45185) | Nije prikladno za prenos u stariju verziju |  |
| Ispravka pada pri otvaranju simbolike sloja sa nepodržanim ugrađenim iscrtavačem | [#45159](https://github.com/qgis/QGIS/issues/45159) | [PR #45193](https://github.com/qgis/QGIS/pull/45193) | Није доступно |  |
| Ispravka koordinata QgsMapToolCapture vezanog za nevektorski sloj kada CRS sloja nije CRS karte | neprijavljeno | [PR #45183](https://github.com/qgis/QGIS/pull/45183) | Није доступно |  |
| Ispravka generatora geometrija van vektorskih slojeva | [#39159](https://github.com/qgis/QGIS/issues/39159) | [PR #45165](https://github.com/qgis/QGIS/pull/45165) | Nije prikladno za prenos u stariju verziju |  |
| Ispravka gubitka prilagođenih boja pri podešavanju iscrtavača sa generatorima geometrija | [#38377](https://github.com/qgis/QGIS/issues/38377) | [PR #45166](https://github.com/qgis/QGIS/pull/45166) | Nije prikladno za prenos u stariju verziju |  |
| Ispravka interpoliranih linijskih simbola van vektorskih slojeva | [#45028](https://github.com/qgis/QGIS/issues/45028) | [PR #45164](https://github.com/qgis/QGIS/pull/45164) | Није доступно |  |
| Ispravka dokumentacije QgsGeometry.fromPolygonXY | [#45099](https://github.com/qgis/QGIS/issues/45099) | [Izmena 3d599fe4](https://github.com/qgis/QGIS/commit/3d599fe4b5574e7c916133171e097163cae51e32) | Није доступно |  |
| Ispravka digitalizacije CAD panelom kada se CRS sloja i karte razlikuju | neprijavljeno | [PR #45108](https://github.com/qgis/QGIS/pull/45108) | Није доступно |  |
| Ispravka pomerene pozadine rotiranog teksta | [#44907](https://github.com/qgis/QGIS/issues/44907) | [PR #45425](https://github.com/qgis/QGIS/pull/45425) | Na čekanju |  |
| Ispravno zaštićivanje složenih izvornih tekstova u istoriji obrade | [#45403](https://github.com/qgis/QGIS/issues/45403) | [PR #45426](https://github.com/qgis/QGIS/pull/45426) | Na čekanju |  |
| Ispravka rada sa ADF datotekama u pregledaču | neprijavljeno | [PR #45393](https://github.com/qgis/QGIS/pull/45393) | Nije prikladno za prenos u stariju verziju |  |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://www.qgis.org/)

Greške je ispravio [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
