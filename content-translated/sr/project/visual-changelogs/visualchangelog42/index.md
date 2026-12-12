---
HasBanner: false
draft: false
releaseDate: '2026-07-03'
section: project
sidebar: true
title: Pregled izmena za QGIS 4.2
type: visual-changelog

---
{{<content-start >}}
# Pregled izmena za QGIS 4.2{#changelog42 }
<img src="images/projects/b7fa0af07e61fe7036f463d15cbba685c11baae2.png" class="img-responsive img-rounded center-block" />

Datum izdanja: 2026-07-03

[QGIS](https://qgis.org) (<https://qgis.org>) je najpopularniji svetski desktop geografski informacioni sistem otvorenog koda (GIS). Ljudi širom sveta koriste ga za pregled, uređivanje, analizu i deljenje prostornih podataka. Omogućava profesionalnu kartografsku produkciju i podržava stotine formata prostornih podataka. QGIS je jedan od projekata fondacije OSGeo, fondacije za geoprostorni softver otvorenog koda koja demokratizuje pristup prostornim platformama (<https://osgeo.org>).

Sa zadovoljstvom objavljujemo novo glavno izdanje QGIS 4.2, koje nadograđuje čvrste temelje verzije 4.0 i njen prelazak na savremeni okvir Qt6. Izdanje donosi brojna poboljšanja performansi i nove mogućnosti, uključujući više unapređenja 3D rada i alatki obrade.

Za brz pregled svih novih mogućnosti ovog izdanja pogledajte [video sa najvažnijim novinama na YouTube-u](https://www.youtube.com/watch?v=5X1JKx7CXZY).

[![](https://img.youtube.com/vi/5X1JKx7CXZY/0.jpg)](https://www.youtube.com/watch?v=5X1JKx7CXZY)

QGIS je rezultat zajedničkog rada i želimo da zahvalimo programerima, autorima dokumentacije, testerima i mnogim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da bi ova izdanja bila moguća. QGIS zajednica vam želi prijatan rad sa ovim izdanjem!

Ako želite da donirate vreme, novac ili na drugi način doprinesete boljem QGIS-u, posetite [QGIS.ORG](https://qgis.org/) i pomozite!

QGIS podržavaju donatori i članovi koji pružaju stalnu finansijsku podršku. Aktuelna lista donatora sa većim ili manjim prilozima projektu dostupna je na našoj [listi donatora](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Ako želite da postanete zvanični član koji pruža stalnu podršku, detalje potražite na [stranici za takve članove](https://qgis.org/en/site/about/sustaining_members.html). Podrškom QGIS-u pomažete finansiranje redovnih sastanaka programera, održavanje infrastrukture i ispravljanje grešaka. Potpuna lista sadašnjih sponzora navedena je ispod — veliko hvala svim sponzorima!

{{<fund type="active" level="flagship" >}}

[Pogledajte sve članove pokrovitelje]({{< ref "/funding/membership/members.md" >}})

QGIS je slobodan softver i niste obavezni ništa da platite za njegovo korišćenje. Naprotiv, želimo da podstaknemo što više ljudi da ga koristi bez obzira na finansijski ili društveni položaj. Verujemo da osnaživanje ljudi alatkama za prostorno odlučivanje vodi boljem društvu za celo čovečanstvo.
## Promene koje narušavaju kompatibilnost
### Mogućnost: Novo skladište QGIS4 postavki sa automatskom migracijom iz QGIS3
Radi sprečavanja oštećenja konfiguracionih fajlova pri menjanju korisničkih postavki u QGIS3 i QGIS4 na istom sistemu, postavke QGIS-a 4 sada su potpuno izdvojene u zaseban direktorijum.<br />**NAPOMENA: Ovo utiče na skripte automatskog instaliranja, upravljanje profilima i poslovne instalacije.**<br />Pri prvom pokretanju QGIS4 kopira podatke korisničkog profila sa postojeće QGIS3 putanje i klonira postavke na novu QGIS4 putanju. Skripte instaliranja i upravljanja profilima moraju se prilagoditi novoj lokaciji. Time se rešavaju prijavljeni problemi [\#61636](https://github.com/qgis/QGIS/issues/61636) i [\#60088](https://github.com/qgis/QGIS/issues/60088).<br />Imajte u vidu:
- Migracija se izvršava SAMO JEDNOM
- Migracija bez gubitaka čuva postojeće postavke UČITANOG KORISNIČKOG PROFILA
- Kasnije promene profila ne sinhronizuju se između QGIS3 i QGIS4

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Korisnički interfejs
### Mogućnost: Učitavanje i čuvanje stilova iz menija sloja
Opcije **Učitaj stil...** i **Sačuvaj stil...** dodate su neposredno u podmeni **Stilovi** menija sloja. Omogućavaju brzo učitavanje i čuvanje stila bez otvaranja drugog interfejsa ili menija.

<img src="images/entries/3649f31a4a1358779fd933bddce5e20161257fd9.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Uređivanje oznaka legende neposredno u panelu Slojevi
Oznake stavki legende, na primer kategorizovanih, gradiranih i iscrtavača zasnovanih na pravilima, sada se mogu preimenovati neposredno u panelu **Slojevi**. Taster **F2** na stavci legende započinje uređivanje oznake.

<img src="images/entries/35e66a67e68cb36039b4407ed01f1efe75c5445d.gif" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
## Симбологија
### Mogućnost: Kategorizovani iscrtavač za 3D simbole
Kategorizovano i na pravilima zasnovano iscrtavanje sada je dostupno za QGIS 3D simboliku.<br />Obe implementacije slične su postojećim vektorskim 2D iscrtavačima, pa korisnici imaju poznate kontrole za 3D scene. Više API unapređenja podržava ovaj moćan skup mogućnosti.

<img src="images/entries/c5fb95c208d6bc03a05ac923f019475a50310cb6.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Stadt Frankfurt am Main

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)
### Mogućnost: Fizički zasnovan materijal sa podrškom za teksture
Dodat je novi tip 3D materijala koji omogućava fizički zasnovan materijal sa punom podrškom mapa teksture.<br />Teksture se mogu zadati za:
- osnovnu boju
- metalnost
- hrapavost
- ambijentalna okluzija

<img src="images/entries/ee3d3005794174302de3f65232c8cace82357987.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Početno i završno skraćivanje linije sa crticama ili markerima
Postojeće mogućnosti jednostavne linije proširene su na slojeve simbola linija sa crticama i markerima.

<img src="images/entries/bb0088d635bc91e52e14fec777c191861410d687" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirali su Grad Frankfurt na Majni i Oslandia

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
### Mogućnost: Kontrola osnovne boje i boje emisije metalnog hrapavog materijala definisana podacima
Dodata je kontrola osnovne boje i boje emisije metalnog hrapavog materijala definisana podacima, zatvarajući jednu od retkih preostalih razlika između starih Fongovih i fizički zasnovanih materijala.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Skaliranje, rotacija i pomeraj teksture Fongovog i metalnog hrapavog materijala definisani podacima
Dodata je kontrola definisana podacima za skaliranje, rotaciju i pomeraj teksture 3D poligona koji koriste teksturirane Fongove ili metalne hrapave materijale.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Opciona jednobojna emisija metalnog hrapavog materijala
Metalnom hrapavom materijalu dodata je nova opciona jednobojna emisija sa brojčanim poljem za njenu jačinu. Praktično omogućava materijale na koje osvetljenje scene ne utiče.<br />Priložena slika poredi tamnu scenu bez emisije, sa žutom emisijom od 100% i od 1000%, pokazujući efekat ove mogućnosti.

<img src="images/entries/260c863c37dddb6f738615df50851b8eb06185bf.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Neprozirnost metalnih hrapavih materijala
Fizički zasnovani materijali sada podržavaju neprozirnost, približavajući se mogućnostima starijih Fongovih materijala.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Postavke 3D materijala u bazi stilova
QGIS sada podržava upravljanje postavkama 3D materijala u bazi stilova i dijalogu upravljača stilovima.<br />Korisnici mogu praviti unapred zadate 3D materijale i upravljati njima uz druge objekte stilova, sa metapodacima poput oznaka i omiljenih stavki.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Izbor ose nagore i unapred za 3D tačkaste modele
Umesto pretpostavke da model koristi konvenciju z nagore i y unapred, sada se obe ose mogu ručno zadati.<br />To olakšava korišćenje različitih OBJ fajlova sa interneta kao 3D tačkastih simbola. Ranije je bilo potrebno ručno rotiranje simbola, što je sprečavalo ponovnu upotrebu vrednosti rotacije i skaliranja i izraza drugih 3D tačkastih simbola.

<img src="images/entries/70b6d2509f1fb98c8a582a95c7abe3d58c22066a.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Dodatne stavke šablonskog sloja linijskog simbola
Dostupne su alatke za pravljenje, pomeranje, rotiranje i brisanje novih markera i crtica u odgovarajućim slojevima linijskih simbola.<br />Novi markeri dele stil i stanje izbora i vidljivosti izvornih markera.<br />Ovo je implementacija [QEP \#406](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/356).

<img src="images/entries/ab98e9fb9b4fd3111e4329ec44cf60c777761fd6" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirali su Grad Frankfurt na Majni i Oslandia\*\*

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
## 3D mogućnosti
### Mogućnost: Generisanje osvetljenja okruženja iz nebeskog okvira
Fizički zasnovani materijali dobili su efekte osvetljenja okruženja kada se koristi nebeski okvir sa kubnom mapom. Svetla se dinamički izračunavaju iz tekstura nebeskog okvira.<br />Koristi se aproksimacija zračenja sfernim harmonicima, bez potrebe za unapred izračunatim teksturama zračenja, radi lakše upotrebe.<br />Dostupno je samo kada se koristi nebeski okvir, ne fiksni preliv, i može se isključiti.

<img src="images/entries/80ed241c2adbea51749cc1d0d5d892ef17f7f6d6.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Instanciranje 3D modela
3D simboli dobili su podršku za instanciranje.<br />Uvedena je nova biblioteka tinyobjloader: https://github.com/tinyobjloader/tinyobjloader<br />Napravljen je qgsobj3dutils, sličan qgsgltf3dutils, koji učitava OBJ podatke u geometriju i čita i pravi teksturirani materijal ako postoji.<br />Druge izmene:
- PhongTexturedMaterial sada podržava instanciranje kroz setInstancingEnabled(), kao phong i gooch.
- HighlightMaterial je prerađen tako da se tehnika ukloni iz poziva konstruktora, a implementira i setInstacingEnabled() sa zastavicama. Time je ispravljena i greška zbog koje se 3D modeli nisu isticali u 3D prikazu kada se izaberu u 2D.

„A ako dugo gledaš u ponor, i ponor gleda u tebe”.

<img src="images/entries/71e571c0902c1d2a576fe09198e69dc0cb7d479f.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Dominik Cindric](https://github.com/ViperMiniQ)
### Mogućnost: Kontrola efekata korekcije boja 3D karte
Dostupne su nove postavke mapiranja tonova, ekspozicije i game 3D scena.<br />Njima se upravlja u novom odeljku „Korekcija boja” kartice „Efekti” 3D karte. Korisnik može postići dramatičnije boje i veći kontrast ili koristiti efekat sjaja kojim veoma jaka emitovana svetlost deluje preeksponirano u noćnoj sceni.

<img src="images/entries/460ceb890c6261ddc51ce3659dde777121d649e5.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Opcioni efekti svetlosnog sjaja
Dodat je fizički zasnovan efekat sjaja koji svetlim delovima 3D karte daje realističan sjaj. Ti delovi deluju kao da zaista emituju svetlost, a ne samo da imaju jarke boje, čineći scenu mnogo upečatljivijom.

<img src="images/entries/0c981146a38a83d08ffff1f8c49193662e5cf725.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Višestruko uzorkovanje za uklanjanje nazubljenja (MSAA)
Nova globalna 3D postavka uključuje ili isključuje višestruko uzorkovanje za uklanjanje nazubljenja u 3D kartama.

<img src="images/entries/ca69a2e049f207e2a0a57f5c5d57b3420207605c.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Dominik Cindric](https://github.com/ViperMiniQ)
### Mogućnost: Pozadina sa prelivom za 3D scenu
QGIS sada podržava podesive prelive kao pozadinske efekte 3D prikaza, pružajući efekat prilagođenog nebeskog okvira bez tekstura.

<img src="images/entries/139a726cacbde4fdffaee78e66c974efbef509c3.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Dominik Cindric](https://github.com/ViperMiniQ)
### Mogućnost: Instanciranje za 3D Tiles
Dodata je podrška za instancirane mreže u 3D Tiles, radi efikasnog prikaza ponovljenih 3D objekata, poput drveća i uličnih svetiljki, sa različitim položajima, rotacijama i faktorima skaliranja. Implementacija skriva složene strukturne razlike između 3D Tiles 1.0 i 1.1 radi neometanog iscrtavanja.
- Podržano u 2D i 3D prikazima karte.
- 3D prikazi koriste veoma efikasno GPU instancirano iscrtavanje.
- Podržava 3D Tiles 1.0 preko formata i3dm.
- Podržava 3D Tiles 1.1 preko glTF GPU instanciranja.
- Automatski ispravlja rotacije pločica za projektovane koordinatne sisteme.
- Kvantizovani položaji i oktaedarski kodirane rotacije još nisu podržani.
- Ova implementacija ne čita identifikatore objekata.

<img src="images/entries/adb08002b421eee278c571fd52325e7e93251b69.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Natural Resources Canada

Ovu mogućnost je razvio [Martin Dobias](https://github.com/wonder-sk)
### Mogućnost: Implicitne pločice za 3D Tiles
Dodata je podrška za implicitne pločice standarda 3D Tiles 1.1, koja poboljšava učitavanje i raščlanjivanje ogromnih 3D skupova pomoću strukturiranih šema podele.<br />Logika je u novoj osnovnoj klasi `QgsCesiumImplicitTiling`. Trenutno je podržana četvorostruka podela, uz moguću osmostruku u budućnosti.

<img src="images/entries/3031b5c8facbd4e11ddd450b7314d92f9684c083.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Martin Dobias](https://github.com/wonder-sk)
### Mogućnost: Dijalog kontrole 3D kamere u koordinatama karte
Novi dijalog kontroliše kameru usmerenu ka XYZ koordinatama CRS-a 3D karte, uz zadavanje nagiba, pravca i rastojanja od središnje tačke.<br />Dugme `Live update` oponaša panel stilizovanja sloja: kada je uključeno, izmene postavki odmah se odražavaju na kartu.<br />To ne utiče na ažuriranje vrednosti iz 3D karte. Pri pomeranju kamere vrednosti se ažuriraju u stvarnom vremenu bez obzira na polje `Live update`.

<img src="images/entries/1f896ef8c6f67e8a925e31712a4c543525d8987c.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Dominik Cindric](https://github.com/ViperMiniQ)
### Mogućnost: Podrška za složene 3D pločice („cmpt”)
QGIS sada podržava [složene pločice](https://github.com/CesiumGS/3d-tiles/blob/main/specification/TileFormats/Composite/README.adoc#tileformats-composite-composite) specifikacije 3D Tiles 1.0, koje kombinuju više pločica, poput b3dm i i3dm, u jedan fajl. Podržane su u 2D i 3D iscrtavanju.

<img src="images/entries/7196a54d0d5835b1cefa9efd8b4143c67130d5ab.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Martin Dobias](https://github.com/wonder-sk)
### Mogućnost: Bolja postavka „Obrni vertikalnu osu” u 3D prikazu
Postavka obrnutog Y za 3D prikaze prerađena je na QFlag podešavanje sa zasebnim bitom za svaki način navigacije: prevlačenje u režimu hodanja, zarobljeni miš u režimu hodanja i režim terena.
- Postavke se globalno uređuju kroz padajuću listu sa poljima za potvrdu.
- Ažuriran je C++ interfejs za obrnuti Y.
- Python interfejs ostaje kompatibilan zahvaljujući pristupu „duck typing”.

<img src="images/entries/9ae04d9318d5c9662a84821de7c113ed1f48eb66.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [David Koňařík](https://github.com/dvdkon)
### Mogućnost: 3D izvoz u STL
QGIS sada podržava izvoz 3D scene u [STL](https://en.wikipedia.org/wiki/STL_(file_format)) pored postojećeg `OBJ` izvoza. Format `STL` je mnogo jednostavniji od `OBJ` i ne podržava teksture.

<img src="images/entries/e0e80d41fe495959ba786ad4261a947b766ac321.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Stadt Frankfurt am Main

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)
## Oblaci tačaka
### Mogućnost: Opcioni parametar overview-length u algoritmu izgradnje VPC-a
Algoritmu izgradnje VPC-a dodat je opcioni parametar `--overview-length`

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
### Mogućnost: Čitanje VPC fajlova sa više pregleda
Umesto identifikatora „overview”, resursi pregleda sada se prepoznaju prema ulozi „overview”.<br />VPC fajlovi mogu imati više pregleda po resursu sa proizvoljnim identifikatorima. Svi resursi te uloge smatraju se pregledima i učitavaju i iscrtavaju pri udaljavanju.<br />`QgsPointCloudLayer` i `QgsVirtualPointCloudProvider` sada imaju metodu `overviews()` koja vraća listu svih pregleda, umesto jednog.

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
### Mogućnost: ZIP format virtuelnog oblaka tačaka (.vpz)
VPC fajlovi mogu biti veoma veliki, a JSON format zasnovan na ASCII tekstu ne pomaže smanjivanju veličine.<br />Uz novu podršku za čitanje udaljenih `.vpc` fajlova, potreba za manjim fajlovima postaje očiglednija. Zato je dodat `.vpz` format od komprimovanog `.vpc` fajla, slično QGIS projektima `.qgz` koji sadrže komprimovani `.qgs`.

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
### Mogućnost: Senčenje po visini za pojedinačne slojeve
QGIS sada podržava senčenje po visini pojedinačnih slojeva oblaka tačaka. To daje precizniju vizuelnu kontrolu bez artefakata stapanja i iscrtavanja koji mogu nastati pri globalnom senčenju cele scene.
- Kontroliše se proširenim interfejsom 2D simbolike.
- Potpuno izbegava artefakte globalnog senčenja po visini.
- Sprečava neželjeno stapanje različitih elemenata karte.

<img src="images/entries/41a69a819d5d1446c2bcf2ddfcc4319bdb3b9f39.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Dominik Cindric](https://github.com/ViperMiniQ)
### Mogućnost: Aritmetički operatori nad objektima boja u izrazima
QGIS sada podržava izmenu objekata boja oblaka tačaka neposredno u izrazima osnovnim aritmetičkim operacijama. Boja se automatski deli na komponente i operacija se primenjuje na svaki kanal, bez složenih formula za izdvajanje komponenti.
- Aritmetičke operacije primenjuju se neposredno na RGBA kanale.
- Množenje radi sa bojom na bilo kojoj strani.
- Ostale operacije zahtevaju boju na levoj strani.
- Ova mogućnost izbegava složene formule izdvajanja komponenti boje.
- Dinamičko senčenje prema atributima znatno je jednostavnije.

Na primer:

`@point_color * scale_linear( @NumberOfReturns, 0, 8, 0.5, 1 )`

<img src="images/entries/d215e96ce1bf086ec558dbf3587894a22cc75af1.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Dominik Cindric](https://github.com/ViperMiniQ)
### Mogućnost: Izmena boje iscrtavača izrazom
Iscrtavaču oblaka tačaka dodat je modifikator za podešavanje boja izrazima.<br />Mogu se koristiti svi atributi oblaka i osnovna boja iscrtavača. Kombinovanje osnovne boje sa atributom tačke, poput intenziteta, daje bolje rezultate klasifikacije i stilizovanja.<br />Na primer:<br />`@point_color * (@intensity / 65535)`

Ovu mogućnost je razvio [Dominik Cindric](https://github.com/ViperMiniQ)
## Rasporedi za štampu
### Mogućnost: Podaci i stil grafikona rasporeda iz iscrtavača izvornog vektorskog sloja
Stavke grafikona rasporeda dobile su nove postavke:
- „generiši kategorije iz simbolike sloja” usklađuje X osu serije grafikona sa kategorijama iscrtavača izvornog vektorskog sloja
- „primeni boje simbolike sloja” daje grafikonima boje simbola iscrtavača vektorskog sloja

Korisnik može ostaviti praznu seriju radi *brojanja* odgovarajućih objekata ili zadati prilagođeni Y izraz, od jednostavnog polja do punog izraza, radi zbirne vrednosti poput dužine linija ili atributa koji se može sabirati.

<img src="images/entries/ba82a958973bddc5c128c2b24c7cd249a81d737c.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Odsecanje slike stavkom oblika
QGIS sada omogućava odsecanje slike rasporeda stavkom oblika.<br />To je odličan način uokvirivanja zanimljivih oblika i maskiranja slikama, bilo dinamički iz atributa atlasa ili iz stalnog izvora slike.<br />Odsecanje se uključuje i podešava u novom odeljku panela svojstava slike.

<img src="images/entries/08cbd88117433df3beb02050b1e690886b7ee27b.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Bolje upravljanje slojevima geoprostornog PDF-a
Nove opcije omogućavaju izvozu u geoprostorni PDF da prati QGIS stablo slojeva, uključujući grupe, redosled, imena, vidljivost i grupne slojeve. Tako se pri izvozu čuva struktura sa ugnežđenim grupama. Podržano je u rasporedima za štampu, ali ne u standardnim zadacima iscrtavanja karte.
- Zahteva kartu bez zaključanih slojeva.
- Izvoze se vidljivi i nevidljivi slojevi projekta.
- PDF iscrtava prilagođeni redosled uz očuvanje standardne strukture stabla.
- Atributi objekata izvoze se za sve slojeve ili ni za jedan.
- Grupni slojevi podržani su kao pojedinačni slojevi karte.
- Odgovarajuće PDF grupe neposredno kontrolišu vidljivost stavki rasporeda.
- PDF grupe bez poklapanja pojavljuju se na dnu stabla.
- Međusobno isključive grupe trenutno nisu podržane.

<img src="images/entries/c4c92f09dc1381fac13768b1b52a192c9ed64eb8.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je grad Bern

Ovu mogućnost je razvio [Germap](https://github.com/gacarrillor)
### Mogućnost: Novo ponašanje uređivanja položaja vođica rasporeda
Ranije se lista vođica u panelu **Vođice** ponovo sortirala pri svakoj promeni položaja, otežavajući uređivanje. Sada se sortira tek po završetku unosa. Vođice u prikazu rasporeda i dalje se pomeraju uživo tokom promene vrednosti.

<img src="images/entries/094356e9888560e7c8219f78961d49b95c317543.gif" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
## Izrazi
### Mogućnost: Funkcija scale_cubic_bezier i kubna Bezjeova interpolacija pri pretvaranju MapBox stilova
Dopunjuje postojeće funkcije scale_linear i scale_exponential novom metodom kubne Bezjeove interpolacije. Koristi se pri pretvaranju MapBox stilova sa tipom interpolacije "cubic-bezier".

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Funkcija izraza concat_ws
Spaja sve argumente osim prvog uz razdvajače. Prvi argument koristi se kao razdvajač.<br />NULL argumenti se zanemaruju.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Upravljanje podacima
### Mogućnost: Kalkulator polja u meniju zaglavlja tabele atributa
U kontekstni meni zaglavlja kolona tabele atributa dodat je „Kalkulator polja”.<br />Prozor se otvara sa uključenom opcijom ažuriranja postojećeg polja i unapred izabranim odgovarajućim poljem.<br />Radnja je uključena samo za polja koja se mogu uređivati.

<img src="images/entries/8ade61ae18cd9ec8014958f35d175ed4e5d0ed4f.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Patrice Pineault](https://github.com/TurboGraphxBeige)
### Mogućnost: Kolona domena na kartici polja svojstava vektorskog sloja
Kartica **Polja** u **svojstvima vektorskog sloja** dobila je kolonu **Domen**, koja prikazuje ime domena povezanog sa svakim poljem. Skrivena je ako dobavljač ne podržava domene polja.

<img src="images/entries/1c3f00498dcdc50cfe69639e956828fbc74f0195.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
## Обрада
### Mogućnost: Dinamički broj objekata podređenih koraka tokom izvršavanja modela
Tokom izvršavanja modela iz dizajnera QGIS sada ažurira broj objekata koji prolaze kroz veze. Za to je uvedena prilagodljiva oznaka pridružena strelicama.<br />Napomena:
- Oznake strelica sada prikazuju i izlaze koji nisu broj objekata, na primer brojčanu vrednost povezanu sa drugim algoritmom. Tekst se skraćuje radi preglednijeg interfejsa.
- Oznake nasleđuju boju sredine pripadajuće strelice.
- Radi performansi, broj objekata ažurira se samo na svakih 100 objekata.
- Pošto ne prijavljuju svi algoritmi dinamički napredak broja objekata, na primer spoljni dodaci dok ne počnu da koriste novi API, QGIS po završetku celog modela uvek postavlja tačan konačni broj. Za takve modele broj strelice ažurira se odjednom na kraju, a ne tokom rada podređenog algoritma.

<img src="images/entries/e78e514a83f210185705a81bc6e1a8311bc025c0.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Parametar praga površine
Alatka provere rupa sada uključuje prag veličine za filtriranje rezultata. Rupa sa površinom većom od praga ne smatra se greškom.

Ovu mogućnost je razvio [Jacky Volpes](https://github.com/Djedouas)
### Mogućnost: SFCGAL parametar produžavanja do ivica u algoritmu medijalne ose
Sa SFCGAL 2.3 algoritam približne medijalne ose ima novi parametar `extendToEdges`. Kada je uključen, krajevi medijalne ose produžavaju se do granice ulaznog poligona. Priloženi prikaz poredi isključenu opciju crvenom i uključenu zelenom bojom.

<img src="images/entries/d1cf8c4c5dd1ef1d172745817db02a6e2628191e.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Stadt Frankfurt am Main

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)
### Mogućnost: Obrada u korisničkom meniju ili traci alatki
Korisnici sada mogu dodati radnju algoritma obrade u sopstveni meni ili traku alatki. Radnja otvara dijalog za zadavanje parametara i izvršavanje algoritma.

<img src="images/entries/5ae9ce29dd7d2e8a7b094e3f7c129171af8a6d8f" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirali su Grad Frankfurt na Majni i Oslandia

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
### Mogućnost: Algoritmi nasumičnih podskupova preneti u C++
Algoritmi nasumičnog izdvajanja i nasumičnog izbora unutar podskupova preneti su iz Python-a u C++ radi boljih performansi.

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
## Opcije aplikacije i projekta
### Mogućnost: Topocentrična projekcija
QGIS je dobio podršku za topocentrične CRS-ove i novi vidžet za zadavanje početne tačke projekcije, koji se uključuje kada korisnik izričito izabere topocentrični CRS u meniju izbora.

<img src="images/entries/405bc086bd84189e5113544155ac4ef7d85ed836.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Dominik Cindric](https://github.com/ViperMiniQ)
## Сензори
### Mogućnost: SensorThings 2.0 sa proširenjima Sensing, Sampling i Relations
QGIS sada podržava slojeve prema SensorThings 2.0 specifikaciji, uključujući nova proširenja Sensing, Sampling i Relations.<br />Ovi izbori dostupni su za odgovarajuće servise. Verzija servisa i proširenja određuju se dinamički pri povezivanju kroz pregledač ili upravljač izvorima.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Grafikoni profila
### Mogućnost: Kriva visinskog profila u 3D
Meni podešavanja grafikona profila sada nudi „Prikaži profil u 3D prikazima”.<br />Kriva se preuzima iz visinskog profila, a Z vrednosti određuju se iz izračunatih minimalnih i maksimalnih Z vrednosti podataka unutar krive.<br />Privremeni poligonski i linijski prikazi prate pokazivač radi označavanja trenutnog položaja u profilu.

<img src="images/entries/51b9332232c56ecf122b5d6205744c01a2371e42.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Dominik Cindric](https://github.com/ViperMiniQ)
## Претраживач
### Mogućnost: Prerađen prikaz ESRI REST servisa u pregledaču
Izmene radi preglednijeg sadržaja ESRI REST servisa obuhvataju:
- Sakrivene su duplirane stavke istog servisa kao mapserver (raster) i featureserver (vektor). Prikazuje se samo featureserver, a učitavanje kao raster premešteno je u kontekstni meni. Time se oponaša ArcPro, koji međutim dozvoljava SAMO vektorsko učitavanje i nema raster kada servis podržava upite.
- Pseudo-sloj „Svi slojevi” više se ne prikazuje za mapserver stavke. Njegova funkcija premeštena je u kontekstni meni servisa, pa sadržaj pregledača ne zatrpavaju retko korišćene stavke koje ne odgovaraju stvarnom sadržaju servisa.

Razvoj ove mogućnosti finansirao je République et canton de Genève

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Osvežavanje stavke oblaka u pregledaču
Stavka **Osveži** dodata je kontekstnom meniju stavke **Oblak** u pregledaču radi osvežavanja nje i svih podstavki.

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
## Dobavljači podataka
### Mogućnost: Znatno brži FeatureServer dobavljač za pregled karte
Prerađeni pristup preuzimanju podataka FeatureServer dobavljača znatno je efikasniji i smanjuje broj zahteva za podskup objekata unutar obuhvata karte.<br />UKUPAN broj zahteva za SVE objekte servisa ne menja se, pa otvaranje tabele atributa, na primer, daje isti ukupni broj zahteva.

<img src="images/entries/e3ea1f5568a403cb6c293d963c0b04351df8ea21.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je République et canton de Genève

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Paralelno učitavanje AFS i AMS dobavljača i povezane ispravke
Uključeno je paralelno učitavanje ArcGIS FeatureServer/MapServer dobavljača, što znatno ubrzava otvaranje projekata sa više takvih slojeva.

Razvoj ove mogućnosti finansirao je République et canton de Genève

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: STAC resursi drugih tipova optimizovanih za oblak i objektnih skladišta
QGIS je dobio podršku za STAC resurse drugih dobavljača objektnih skladišta u oblaku, uključujući Azure i Google.<br />Podržani su i tipovi osim GeoTIFF-a, poput JPEG2000, TileDB i oblaka tačaka, ako su objavljeni odgovarajućim MIME tipom označenim `cloud-optimized` ili deklaracijom podržanog tipa resursa.

Ovu mogućnost je razvio [Norman Barker](https://github.com/normanb)
## QGIS Server
### Mogućnost: WMS parametri opcija HIGHLIGHT_LABELFRAME
Novi parametri WMS servisa omogućavaju podešavanje stila okvira oznaka, uključujući:
- `HIGHLIGHT_LABELFRAMEBACKGROUNDCOLOR`
- `HIGHLIGHT_LABELFRAMEOUTLINECOLOR`
- `HIGHLIGHT_LABELFRAMEOUTLINEWIDTH`
- `HIGHLIGHT_LABELFRAMESIZE`

Na primer:

`&MAP0:HIGHLIGHT_LABELFRAMEBACKGROUNDCOLOR=%23FF0000`<br />`&MAP0:HIGHLIGHT_LABELFRAMEOUTLINECOLOR=%230000FF`<br />`&MAP0:HIGHLIGHT_LABELFRAMESIZE=5`<br />`&MAP0:HIGHLIGHT_LABELFRAMEOUTLINEWIDTH=2`

<img src="images/entries/e2ce00c7b18b3fbb012ee8e08e0def43db4959c5.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Sandro Mani](https://github.com/manisandro)
### Mogućnost: FlatGeobuf OAPIF izvoz i razne ispravke
Format izvoza FlatGeobuf dodat je OAPIF servisu QGIS Server-a u skladu sa [QEP 414](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-414-server-oapif-jsonfg-flatgeobuf.md)

Razvoj ove mogućnosti finansirala je [Nemačka grupa korisnika QGIS-a (QGIS Anwendergruppe Deutschland e.V.)](https://www.qgis.de/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Mogućnosti programiranja
### Mogućnost: Konkavni omotač poligona
QGIS sada podržava GEOS algoritam konkavnog omotača poligona, dostupan i u PyQGIS-u.
1. Algoritam konkavnog omotača po objektu prima poligonske i linijske objekte. Ranije je trebalo prvo izdvojiti temena poligona i izračunati omotač iz tačaka, ali se time zanemarivala unutrašnjost poligona.
2. Dodat je poseban algoritam „Popuni praznine između poligona”:

Za razliku od standardnog konkavnog omotača, omotač poligona je potencijalno nekonveksan poligon koji sadrži sve ulazne poligone. Popunjava praznine bez presecanja njihovih unutrašnjosti i strogo prati spoljašnje granice, čuvajući izvorne oblike. Koristan je za uopštavanje grupa obrisa zgrada, pravljenje poligona četvrti oko blokova ili uklanjanje praznina i povezivanje razdvojenih poligona.<br />Više detalja: https://lin-ear-th-inking.blogspot.com/2022/05/concave-hulls-of-polygons.html?m=1

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault (Spatialys)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Nedostaje .ASC pri izdvajanju rastera | [\#66319](https://github.com/qgis/QGIS/issues/66319) | [PR \#66368](https://github.com/qgis/QGIS/pull/66368) | Није доступно |
| \[OAPIF\] Zumiranje pokreće preuzimanje već učitanih podataka | [\#66358](https://github.com/qgis/QGIS/issues/66358) | Nije greška |  |
| GDB format u QGIS-u prikazuje i .gdbtable i .gdbtablex, a ne samo .gdb | [\#66279](https://github.com/qgis/QGIS/issues/66279) | Nije greška / nije poželjno |  |
| Dostupnost opcije AZURE_STORAGE_SAS_TOKEN u vezi skladišta oblaka pregledača | [\#66274](https://github.com/qgis/QGIS/issues/66274) | [PR \#14731](https://github.com/OSGeo/gdal/pull/14731) | Није доступно |
| Filtriranje WFS-a potpuno onemogućava prikaz sloja | [PR \#66373](https://github.com/qgis/QGIS/pull/66373) | [PR \#66373](https://github.com/qgis/QGIS/pull/66373) | [PR \#66373](https://github.com/qgis/QGIS/pull/66373) |
| \[OAPIF\]\[Server\] Straničenje ne radi sa FlatGeobuf formatom QGIS Server-a | [\#66365](https://github.com/qgis/QGIS/issues/66365) | [PR \#66399](https://github.com/qgis/QGIS/pull/66399) | Није доступно |
| Pretvaranje GML u GML uspeva, ali ulaz i izlaz nisu isti u QGIS-u | [\#66413](https://github.com/qgis/QGIS/issues/66413) | Nije greška |  |
| Nema vremenskog ograničenja za vsicurl slojeve pri učitavanju projekta | [\#66496](https://github.com/qgis/QGIS/issues/66496) | [PR \#66510](https://github.com/qgis/QGIS/pull/66510) | [PR \#66539](https://github.com/qgis/QGIS/pull/66539) |
| Tabela atributa rastera: pretvaranje praznog DateTime teksta iz GDAL-a u NULL | [\#66544](https://github.com/qgis/QGIS/issues/66544) | [PR \#66547](https://github.com/qgis/QGIS/pull/66547) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Even Rouault (Spatialys)](https://www.spatialys.com/en/home/)
### Mogućnost: Ispravke grešaka koje je uradio Denis Rouzaud (OPENGIS.ch)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| QgsSettings + QGIS4.ini + dobavljač XYZ pločica = pad | [\#66424](https://github.com/qgis/QGIS/issues/66424) | [PR \#66450](https://github.com/qgis/QGIS/pull/66450) | Није доступно |
| Nije moguće učitati VT sloj samo iz stila kroz dijalog, dok u pregledaču radi | nije prijavljeno | [PR \#66500](https://github.com/qgis/QGIS/pull/66500) | Treba uraditi |
| Ispravka: svaki unos vidžeta reference relacije prikazuje se kurzivom | nije prijavljeno | [PR \#66649](https://github.com/qgis/QGIS/pull/66649) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Denis Rouzaud (OPENGIS.ch)](http://opengis.ch/)
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti (QCooperative)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| \[OAPIF\] QGIS Server OGC API prepoznaje se kao WFS 1.1 | [\#66362](https://github.com/qgis/QGIS/issues/66362) | [PR \#66369](https://github.com/qgis/QGIS/pull/66369) | Није доступно |
| \[OAPIF\] Promena formata objekata nema efekta | [\#66359](https://github.com/qgis/QGIS/issues/66359) | [PR \#66386](https://github.com/qgis/QGIS/pull/66386) | Није доступно |
| represent_value ne radi | [\#66339](https://github.com/qgis/QGIS/issues/66339) | [PR \#66392](https://github.com/qgis/QGIS/pull/66392) | [PR \#66436](https://github.com/qgis/QGIS/pull/66436) |
| Uklanjanje &key=pk iz testova memorijskih slojeva | [\#66350](https://github.com/qgis/QGIS/issues/66350) | [PR \#66397](https://github.com/qgis/QGIS/pull/66397) | Није доступно |
| \[Server\] Ispravka postavki mrežnog keša čitanih iz okruženja | [\#59613](https://github.com/qgis/QGIS/issues/59613) | [PR \#66425](https://github.com/qgis/QGIS/pull/66425) | Није доступно |
| \[Postgres\] Ispravka dodavanja objekata json/b bytea u grupi transakcija | [\#65323](https://github.com/qgis/QGIS/issues/65323) | [PR \#66478](https://github.com/qgis/QGIS/pull/66478) | Није доступно |
| Nije moguće učitati stil iz baze izvora podataka za slojeve bez geometrije. | [\#66341](https://github.com/qgis/QGIS/issues/66341) | [PR \#66486](https://github.com/qgis/QGIS/pull/66486) | Није доступно |
| \[Izrazi\] Ispravka nodes() operatora IN | [\#66313](https://github.com/qgis/QGIS/issues/66313) | [PR \#66485](https://github.com/qgis/QGIS/pull/66485) | [PR \#66499](https://github.com/qgis/QGIS/pull/66499) |
| Nema vremenskog ograničenja za vsicurl slojeve pri učitavanju projekta | [\#66496](https://github.com/qgis/QGIS/issues/66496) | Nije moguće reprodukovati |  |
| Kalkulator polja dozvolio je operaciju tekst \* decimalni broj i program se srušio | [\#66507](https://github.com/qgis/QGIS/issues/66507) | [PR \#66508](https://github.com/qgis/QGIS/pull/66508) | Није доступно |
| Izračunavanje celobrojnog polja pomoću "id"=@row_number ruši QGIS pri čuvanju | [\#66268](https://github.com/qgis/QGIS/issues/66268) | [PR \#66508](https://github.com/qgis/QGIS/pull/66508) | Није доступно |
| Pad pri pokušaju učitavanja OpenHistoricalMap vektorskih pločica | [\#66466](https://github.com/qgis/QGIS/issues/66466) | [PR \#66533](https://github.com/qgis/QGIS/pull/66533) | Није доступно |
| Izraz zamene polja definisane podacima ne izračunava se dok se ne uredi neko polje obrasca | [\#66504](https://github.com/qgis/QGIS/issues/66504) | Nije moguće reprodukovati |  |
| Izvoz u PostgreSQL preko dostupne veze briše izvornu tabelu | [\#66228](https://github.com/qgis/QGIS/issues/66228) | [PR \#66536](https://github.com/qgis/QGIS/pull/66536) | [PR \#66570](https://github.com/qgis/QGIS/pull/66570) |
| SpatiaLite tipovi podataka ne prepoznaju se ispravno pri pravljenju upitnih slojeva SQL-om | [\#66329](https://github.com/qgis/QGIS/issues/66329) | [PR \#66538](https://github.com/qgis/QGIS/pull/66538) | Није доступно |
| Uređivanje svojstava neispravnog sloja sa oštećenim izvorom ne radi | [\#66324](https://github.com/qgis/QGIS/issues/66324) | [PR \#66607](https://github.com/qgis/QGIS/pull/66607) | Ne preporučuje se |
| QGIS ima problem iscrtavanja GeometryCollection iz GML-a, dok drugi preglednici poput sajta MyGeodata rade ispravno | [\#66225](https://github.com/qgis/QGIS/issues/66225) | Дупликат |  |
| Verzija 3.44.7-Solothurn ruši se pri pravljenju novog shapefile-a | [\#66220](https://github.com/qgis/QGIS/issues/66220) | [PR \#66609](https://github.com/qgis/QGIS/pull/66609) | [PR \#66648](https://github.com/qgis/QGIS/pull/66648) |
| Dodavanje inja funkcije escape() za HTML zaštićivanje vrednosti | [GHSA-cr49-pm9v-m788](https://github.com/qgis/QGIS/security/advisories/GHSA-cr49-pm9v-m788) | [PR \#66616](https://github.com/qgis/QGIS/pull/66616) | [PR \#66670](https://github.com/qgis/QGIS/pull/66670) |
| Regresija decimalnih i negativnih vrednosti u prelivu boja panela stila sloja | [\#65566](https://github.com/qgis/QGIS/issues/65566) | [PR \#66619](https://github.com/qgis/QGIS/pull/66619) | [PR \#66671](https://github.com/qgis/QGIS/pull/66671) |
| QGIS Server: GetProjectSettings vraća „Layer(s) not valid” sa dva WMS sloja | [\#65872](https://github.com/qgis/QGIS/issues/65872) | Nije moguće reprodukovati |  |
| Histogram rastera ne radi za raster sa faktorom skale | [\#65920](https://github.com/qgis/QGIS/issues/65920) | [PR \#66640](https://github.com/qgis/QGIS/pull/66640) | Treba uraditi |
| Plutajući panel napredne digitalizacije nije dovoljno širok za celu vrednost | [\#65171](https://github.com/qgis/QGIS/issues/65171) | [PR \#66663](https://github.com/qgis/QGIS/pull/66663) | Treba uraditi |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Julien Cabieces (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Gubitak položaja prilagođene trake alatki | [\#65862](https://github.com/qgis/QGIS/issues/65862) | [PR \#66483](https://github.com/qgis/QGIS/pull/66483) | Није доступно |
| Izvoz rasporeda u PDF menja boje | [\#42935](https://github.com/qgis/QGIS/issues/42935) | Nije greška (po mom mišljenju problem Adobe-a) |  |
| Sadržaj rasporeda preliva se preko ivice prozora karte | [\#49638](https://github.com/qgis/QGIS/issues/49638) | Фиксно |  |
| Ispravka nepouzdanog testa test_gui_fileuploader | Neprijavljeno | [PR \#66543](https://github.com/qgis/QGIS/pull/66543) |  |
| Skrivene radnje korisničke trake alatki i dalje su vidljive. | Neprijavljeno | [PR \#66620](https://github.com/qgis/QGIS/pull/66620) |  |
| QGIS nikada ne treba da proverava PostGIS/WMS/WFS i slične veze ako to nije izričito zatraženo | [\#58303](https://github.com/qgis/QGIS/issues/58303) | [PR \#66621](https://github.com/qgis/QGIS/pull/66621) | Treba uraditi |
| Lozinka se ne uklanja kada je na kraju URI-ja | Neprijavljeno | [PR \#66625](https://github.com/qgis/QGIS/pull/66625) | Treba uraditi |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Mogućnost: Ispravke grešaka koje je uradio Germán Carrillo (OPENGIS.ch)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Omogućavanje QGIS pristupa krivama iz OGC API dobavljača | Neprijavljeno | [PR \#66452](https://github.com/qgis/QGIS/pull/66452) | Није доступно |
| Visinski profil: promena simbolike sloja ruši QGIS / Pogrešan redosled iscrtavanja stavki nakon promene boje / Profil prestaje da poštuje redosled slojeva pri promeni njihovih svojstava | [\#64952](https://github.com/qgis/QGIS/issues/64952), [\#62677](https://github.com/qgis/QGIS/issues/62677), [\#64806](https://github.com/qgis/QGIS/issues/64806) | [PR \#66360](https://github.com/qgis/QGIS/pull/66360) | Није доступно |
| QGIS se ruši pri registrovanju prilagođenog izvora profila uz aktivnu sinhronizaciju slojeva sa projektom | [\#65056](https://github.com/qgis/QGIS/issues/65056) | [PR \#66455](https://github.com/qgis/QGIS/pull/66455) | Није доступно |
| QGIS se zamrzava pri otvaranju rasterskog kalkulatora (Moj QGIS se zamrzava kada pokušam da otvorim rasterski kalkulator) | [\#66327](https://github.com/qgis/QGIS/issues/66327) | Nije moguće reprodukovati |  |
| Obezbeđivanje doslednosti MultiCurve geometrija: ne dozvoljavati NurbsCurve | Neprijavljeno | [PR \#66676](https://github.com/qgis/QGIS/pull/66676) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Germán Carrillo (OPENGIS.ch)](https://opengis.ch/)
### Mogućnost: Ispravke grešaka koje je uradio David Signer (OPENGIS.ch)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Ispravka displayString polja za primitivne JSON vrednosti | Neprijavljeno | [PR \#66575](https://github.com/qgis/QGIS/pull/66575) | Није доступно |
| Ispravka pogrešnog otkrivanja vidžeta JSON polja | [\#62377](https://github.com/qgis/QGIS/issues/62377) | [PR \#66494](https://github.com/qgis/QGIS/pull/66494) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [David Signer (OPENGIS.ch)](https://opengis.ch/)
### Mogućnost: Ispravke grešaka koje je uradio Stefanos Natsis (Lutra Consulting)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| QGIS 4 na Windows-u instalira dodatak sa ACL-om bez SYSTEM i Administrators | [\#66515](https://github.com/qgis/QGIS/issues/66515) | [PR \#66576](https://github.com/qgis/QGIS/pull/66576) | Није доступно |
| Pad pri kliku na nedostupan sloj u panelu Slojevi | [\#65913](https://github.com/qgis/QGIS/issues/65913) | [PR \#66578](https://github.com/qgis/QGIS/pull/66578) | Treba uraditi |
| QGIS Server OGC API: parametri limita i pomeraja zanemaruju se kada dodatak menja parametre | [\#65858](https://github.com/qgis/QGIS/issues/65858) | Фиксно | [PR \#66480](https://github.com/qgis/QGIS/pull/66480) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Ispravke grešaka koje je uradio Loïc Bartoletti (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Vraćanje ispravnog rada QGIS-a sa GDAL \>= 3.13 | [izmena ffdb8e3](https://github.com/qgis/QGIS/commit/ffdb8e3b27035478c533f37087505e749cc15b9b) | [PR \#66615](https://github.com/qgis/QGIS/pull/66615) | Није доступно |
| concat() vraća NULL kada su svi argumenti NULL, a treba da vrati prazan tekst | [\#65808](https://github.com/qgis/QGIS/issues/65808) | [PR \#66618](https://github.com/qgis/QGIS/pull/66618) | Treba uraditi |
| Uklanjanje svih delova geometrije pravi praznu geometriju umesto NULL | [\#65453](https://github.com/qgis/QGIS/issues/65453) | Rad u toku | Treba uraditi / Nije preporučeno? |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Loïc Bartoletti (Oslandia)](https://oslandia.com/en/)
### Mogućnost: Ispravke grešaka koje je uradio Alexander Bruy (QCooperative)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Obrisana poslednja serija i dalje je vidljiva u grafikonu | [\#63466](https://github.com/qgis/QGIS/issues/63466) | Nije moguće reprodukovati |  |
| Zasivljivanje opcije korišćenja samo objekata koji presecaju atlas za stavku grafikona kada atlas nije aktivan | [\#65612](https://github.com/qgis/QGIS/issues/65612) | [PR \#66283](https://github.com/qgis/QGIS/pull/66283) | Није доступно |
| Управљач базама података | [\#59470](https://github.com/qgis/QGIS/issues/59470) | Nije moguće reprodukovati |  |
| Algoritam generisanja slike visinskog profila ne predlaže formate slike za izlazni fajl | [\#64915](https://github.com/qgis/QGIS/issues/64915) | [PR \#66286](https://github.com/qgis/QGIS/pull/66286) | [PR \#66445](https://github.com/qgis/QGIS/pull/66445) |
| Ubuntu 23.04: biblioteka /usr/lib/qgis/plugins/libplugin_grass8.so ne može se učitati | [\#55159](https://github.com/qgis/QGIS/issues/55159) | Nije greška / povratne informacije |  |
| Rezultat layer_property (layer, 'type') zavisi od jezika interfejsa | [\#65009](https://github.com/qgis/QGIS/issues/65009) | [PR \#66300](https://github.com/qgis/QGIS/pull/66300) | [PR \#66446](https://github.com/qgis/QGIS/pull/66446) |
| Plutajući panel napredne digitalizacije ne treba da dozvoljava uređivanje svih polja | [\#65173](https://github.com/qgis/QGIS/issues/65173) | [PR \#66303](https://github.com/qgis/QGIS/pull/66303) | [PR \#66447](https://github.com/qgis/QGIS/pull/66447) |
| Brojanje u spajanju atributa po lokaciji (sažetak) vraća Null | [\#40108](https://github.com/qgis/QGIS/issues/40108) | [PR \#66322](https://github.com/qgis/QGIS/pull/66322) | [PR \#66448](https://github.com/qgis/QGIS/pull/66448) |
| Prenošenje na Qt6: koristiti size_t kao povratni tip qHash() | [\#44351](https://github.com/qgis/QGIS/issues/44351) | [PR \#66477](https://github.com/qgis/QGIS/pull/66477) | Није доступно |
| Birač izvornog fajla slike ne počinje u fascikli biblioteke simbola programa (Windows) | [\#37308](https://github.com/qgis/QGIS/issues/37308) | [PR \#66342](https://github.com/qgis/QGIS/pull/66342) | [PR \#66449](https://github.com/qgis/QGIS/pull/66449) |
| TestQgsProcessingAlgsPt2::exportMeshOnGrid() | [\#48605](https://github.com/qgis/QGIS/issues/48605) | Nije moguće reprodukovati |  |
| TestQgsProcessingAlgs::convertGpsData() ne prolazi | [\#45588](https://github.com/qgis/QGIS/issues/45588) | Nije moguće ponoviti / Nije greška |  |
| Parametar OPTIONS za gdal:merge ne prikazuje se sa execAlgorithmDialog | [\#66396](https://github.com/qgis/QGIS/issues/66396) | Nije greška |  |
| projects/anonymize_saved_projects izgleda nije dostupno u novom stablu postavki | [\#65844](https://github.com/qgis/QGIS/issues/65844) | Nije greška |  |
| Greška imena .Shp fajla | [\#62655](https://github.com/qgis/QGIS/issues/62655) | Nije greška |  |
| Izgradnja virtuelnog oblaka tačaka (VPC): dijalog dodaje .las ekstenziju izlazu | [\#61934](https://github.com/qgis/QGIS/issues/61934) | Nije moguće reprodukovati |  |
| QGIS tvrdi da može otvoriti sve .jpg fajlove na Lubuntu-u | [\#60911](https://github.com/qgis/QGIS/issues/60911) | [PR \#66472](https://github.com/qgis/QGIS/pull/66472) |  |
| QGIS želi da otvara sve .json fajlove, uključujući one bez geopodataka | [\#61215](https://github.com/qgis/QGIS/issues/61215) | Nije moguće reprodukovati |  |
| Matrica rastojanja ne daje prava polja kada se koristi tip N x T | [\#29165](https://github.com/qgis/QGIS/issues/29165) | [PR \#66101](https://github.com/qgis/QGIS/pull/66101) |  |
| Matrica rastojanja vraća pogrešan zapis ili rezultat pri linearnoj matrici sa k=1 | [\#45493](https://github.com/qgis/QGIS/issues/45493) | [PR \#66101](https://github.com/qgis/QGIS/pull/66101) |  |
| QLR fajlovi nisu povezani sa QGIS-om | [\#56844](https://github.com/qgis/QGIS/issues/56844) | Nije moguće reprodukovati |  |
| TestQgsDatumTransformDialog ne prolazi | [\#48883](https://github.com/qgis/QGIS/issues/48883) | Nije moguće reprodukovati |  |
| TestProcessingGui::testDatabaseSchemaWrapper() uhvatio je neobrađen izuzetak | [\#48885](https://github.com/qgis/QGIS/issues/48885) | Nije moguće reprodukovati |  |
| Strelica rasporeda ima početni marker okrenut u pogrešnom smeru | [\#59078](https://github.com/qgis/QGIS/issues/59078) | [PR \#66558](https://github.com/qgis/QGIS/pull/66558) |  |
| Korisnički definisani CRS se gubi | [\#57806](https://github.com/qgis/QGIS/issues/57806) | [PR \#66572](https://github.com/qgis/QGIS/pull/66572) |  |
| Rasterske alatke — generisanje XYZ pločica u direktorijum uvek pravi 0 pločica | [\#60069](https://github.com/qgis/QGIS/issues/60069) | Nije greška |  |
| Greška brojanja pločica na nivoima pri generisanju XYZ pločica u direktorijum | [\#62157](https://github.com/qgis/QGIS/issues/62157) | [PR \#66606](https://github.com/qgis/QGIS/pull/66606) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson (North Road)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Ispravka uzajamnog blokiranja pri iscrtavanju slojeva anotacija | Neprijavljeno | [PR \#66712](https://github.com/qgis/QGIS/pull/66712) | [PR \#66742](https://github.com/qgis/QGIS/pull/66742) |
| Ispravka padova QgsFeatureListComboBox kada se sloj ukloni | Neprijavljeno | [PR \#66697](https://github.com/qgis/QGIS/pull/66697) | [PR \#66708](https://github.com/qgis/QGIS/pull/66708) |
| Svaki unos vidžeta reference relacije prikazuje se kurzivom | Neprijavljeno | [PR \#66649](https://github.com/qgis/QGIS/pull/66649) | Nije odgovarajuće |
| Ispravka neispravnog vidžeta boja reljefa u obradi | Neprijavljeno | [PR \#66602](https://github.com/qgis/QGIS/pull/66602) | Nije odgovarajuće |
| Ispravka pretvaranja slika sa gubicima u QgsImageCache | Neprijavljeno | [PR \#66585](https://github.com/qgis/QGIS/pull/66585) | Nije odgovarajuće |
| Ispravka pada pri zadavanju nekvadratnih tekstura za 3D nebeski okvir | [\#66560](https://github.com/qgis/QGIS/issues/66560) | [PR \#66580](https://github.com/qgis/QGIS/pull/66580) | Није доступно |
| Ispravka povremenog neuspeha GRASS rasterskih testova | Neprijavljeno | [PR \#66546](https://github.com/qgis/QGIS/pull/66546) | Није доступно |
| Ispravka veličina simbolike na ekranima visokog DPI-ja | [\#55349](https://github.com/qgis/QGIS/issues/55349) | [PR \#66531](https://github.com/qgis/QGIS/pull/66531) | Nije odgovarajuće |
| Ispravka veličina simbolike na ekranima visokog DPI-ja | [\#55349](https://github.com/qgis/QGIS/issues/55349) | [PR \#66530](https://github.com/qgis/QGIS/pull/66530) | Nije odgovarajuće |
| Ispravka neispravnog vidžeta kruga boja na uređajima sa odnosima piksela | [\#55349](https://github.com/qgis/QGIS/issues/55349) | [PR \#66529](https://github.com/qgis/QGIS/pull/66529) | Nije odgovarajuće |
| Korišćenje ispravne metode bez gubitaka za čuvanje boja metalnog hrapavog materijala | Neprijavljeno | [PR \#66521](https://github.com/qgis/QGIS/pull/66521) | Није доступно |
| Obezbeđivanje otvaranja birača boja unutar panela za 3D postavke stilova | Neprijavljeno | [PR \#66520](https://github.com/qgis/QGIS/pull/66520) | Nije odgovarajuće |
| Ispravka neporavnanja brojčanih polja u dijalogu boja | Neprijavljeno | [PR \#66498](https://github.com/qgis/QGIS/pull/66498) | Nije odgovarajuće |
| Korišćenje neosvetljenog materijala umesto Fongovog kada je prikladnije | Neprijavljeno | [PR \#66490](https://github.com/qgis/QGIS/pull/66490) | Nije odgovarajuće |
| Ublažavanje ograničenja najvećeg broja oznaka mreže za crtanje | [\#45113](https://github.com/qgis/QGIS/issues/45113) | [PR \#66403](https://github.com/qgis/QGIS/pull/66403) | Nije odgovarajuće |
| Ispravke neispravnog HTML-a metapodataka Postgres slojeva | Prijavljeno na dopisnoj listi | [PR \#66402](https://github.com/qgis/QGIS/pull/66402) | Nije primenljivo — samo Qt 6 |
| Ispravka sporog brojanja objekata filtriranih SQL Server slojeva | [\#64894](https://github.com/qgis/QGIS/issues/64894) | [PR \#66401](https://github.com/qgis/QGIS/pull/66401) | Nije odgovarajuće |
| Delimična ispravka sporog pravljenja vidžeta uređivača izraza | Neprijavljeno | [PR \#66385](https://github.com/qgis/QGIS/pull/66385) | Nije odgovarajuće |
| Korišćenje ispravnog podrazumevanog fonta za tekst legende na simbolu | Povezano sa [\#63431](https://github.com/qgis/QGIS/issues/63431) | [PR \#66384](https://github.com/qgis/QGIS/pull/66384) | Nije odgovarajuće |
| Ne prikazivati upozorenja o nedostajućem fontu za MS Shell Dlg | [\#63431](https://github.com/qgis/QGIS/issues/63431) | [PR \#66383](https://github.com/qgis/QGIS/pull/66383) | Nije odgovarajuće |
| Dodavanje eksplicitnog bool operatora za QgsLayerTreeNode | [\#65755](https://github.com/qgis/QGIS/issues/65755) | [PR \#66381](https://github.com/qgis/QGIS/pull/66381) | Samo QGIS 4 |
| WMS: čuvanje izvedenog CRS-a u izvorima dobavljača i sloja | Neprijavljeno | [PR \#66379](https://github.com/qgis/QGIS/pull/66379) | Nije odgovarajuće |
| Ispravka najvećeg preloma reči za tekst naslova, grupa i podgrupa legende | [\#66281](https://github.com/qgis/QGIS/issues/66281) | [PR \#66338](https://github.com/qgis/QGIS/pull/66338) |  |
| Ispravka previše udaljenog prikaza modela pri otvaranju dizajnera | Neprijavljeno | [PR \#66335](https://github.com/qgis/QGIS/pull/66335) | Samo QGIS 4 |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
