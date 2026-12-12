---
HasBanner: false
draft: false
releaseDate: '2024-10-25'
section: project
sidebar: true
title: Pregled izmena za QGIS 3.40
type: visual-changelog

---
{{<content-start >}}
# Pregled izmena za QGIS 3.40{#changelog340 }
![](images/projects/83f1bc659777bc49e8e237625dfaa08f054e929c.png)

Datum izdanja: 2024-10-25

Projekat QGIS sa zadovoljstvom objavljuje QGIS 3.40, koji unapređuje mogućnosti platforme za profesionalce i entuzijaste u oblasti geoprostornih podataka i potvrđuje posvećenost pružanju inovativnih alatki za istraživanje prostora.

Ovo izdanje donosi značajan napredak u upravljanju bojama, opisan u [QEP283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283), uz podršku za CMYK boje i definisanje profila boja Međunarodnog konzorcijuma za boje (ICC). Oni se koriste u vidžetima, izrazima i kartografskim postupcima radi tačnog predstavljanja boja na različitim vrstama medija.

Pored toga, QGIS sada uključuje izvornu integraciju sa [STAC](https://stacspec.org/en/) izvorima podataka radi lakšeg pristupa udaljenim izvorima kroz QGIS pregledač. Nova mogućnost čuvanja prilagođenih PyQGIS izraza i metoda neposredno u fajlovima projekta pruža veću fleksibilnost pri radu sa podacima. Ona otvara i nove mogućnosti automatizacije, povećava produktivnost i olakšava saradnju timova.

Ovo izdanje donosi i brojne druge nove mogućnosti, uključujući poboljšanja oznaka, 3D prikaza, mrežnog rada, tabela atributa i mnogo čega drugog.

Za brz pregled svih novih mogućnosti pogledajte [video sa najvažnijim novinama na YouTube-u](https://www.youtube.com/watch?v=2Pk-etS1HNo).

[![](https://img.youtube.com/vi/2Pk-etS1HNo/0.jpg)](https://www.youtube.com/watch?v=2Pk-etS1HNo)

QGIS je zajednički poduhvat i želimo da izrazimo veliku zahvalnost programerima, autorima dokumentacije, testerima i mnogim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da bi ova izdanja bila moguća. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili na drugi način doprinesete da QGIS bude još bolji, posetite [QGIS.ORG](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i članovi koji pružaju stalnu finansijsku podršku. Aktuelna lista donatora koji su projektu dali veće ili manje finansijske priloge dostupna je na našoj [listi donatora](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Ako želite da postanete zvanični član koji pruža stalnu podršku, detalje potražite na [stranici za članove koji pružaju podršku](https://qgis.org/en/site/about/sustaining_members.html). Podrškom QGIS-u pomažete finansiranje redovnih sastanaka programera, održavanje projektne infrastrukture i ispravljanje grešaka. Potpuna lista sadašnjih sponzora navedena je ispod — veliko hvala svim sponzorima!

{{<fund type="active" level="flagship" >}}

[Pogledajte sve članove pokrovitelje]({{< ref "/funding/membership/members.md" >}})

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.
## Алати карте
### Mogućnost: Uvažavanje vertikalnog geodetskog datuma sloja i projekta u rezultatima identifikacije
Kada vektorski sloj i projekat imaju različite vertikalne geodetske datume, za identifikovane objekte prikazuje se i transformisana Z vrednost u geodetskom datumu projekta.

![](images/entries/2249cc72d87c0b0542213451037df8bbefbad6ba.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Prikaz referencirajućih relacija u alatki za informacije
U ranijim izdanjima QGIS-a pri istraživanju objekta alatkom za informacije korisniku su prikazivane samo referencirane relacije, odnosno povezani objekti na koje trenutni objekat pokazuje. Sada su podržane i referencirajuće relacije, odnosno povezani objekti koji pokazuju na trenutni objekat, i to na proizvoljnom nivou ugnežđivanja.

Pored toga, rad sa povezanim objektima u alatki za identifikaciju poboljšan je na više načina:
- sprečavanje dupliranih referenci relacija
- učitavanje relacija samo pri proširivanju čvora, čime se sprečava prekomerno učitavanje povezanih referenci
- kontrola za uključivanje ili isključivanje referenci relacija
- stavka kontekstnog menija „Identifikuj objekat” za učitavanje ugnežđenog povezanog objekta u koren konteksta alatke za identifikaciju

![](images/entries/c9580e44b7f4f2ec945843c468b661ded749b8a5.webp)

Ovu mogućnost je razvio [Even Rouault](https://github.com/rouault)
## Korisnički interfejs
### Mogućnost: Opciono podrazumevano prilagođavanje širine svih kolona pri otvaranju tabele atributa
Nova opcija na kartici Izvori podataka u dijalogu Opcije, koji se otvara iz menija Podešavanja, omogućava da QGIS pri otvaranju tabele atributa uvek prilagodi širinu kolona sadržaju.

![](images/entries/eb2cc3cadf1ebb453de585e564fb0a56ff1c6ccf.gif)

Ovu mogućnost je razvio [Ben Wirf](https://github.com/benwirf)
### Mogućnost: Dugme za dupliranje u dijalogu radnji
Dijalog radnji u svojstvima sloja dobio je dugme za dupliranje.

![](images/entries/6f0479c9233e8193625e98494da97029a6d0d30b.webp)

Ovu mogućnost je razvio [Speedrace4](https://github.com/Speedrace4)
## Симбологија
### Mogućnost: Kategorije stilova za rasterske slojeve
QGIS sada podržava kategorije za kopiranje svojstava i stilova između rasterskih slojeva, umesto ranije obavezne upotrebe `AllStyleCategories`, i uključuje sledeće kategorije rasterskih podataka:
- `LayerConfiguration`
- `Temporal`
- `Elevation`
- `MapTips`
- `Notes`
- `CustomProperties`
- `Symbology`
- `Rendering`

Pored toga, ovi stilovi podržani su pri uvozu i izvozu definicija slojeva i fajlova stilova QML/SLD, čime upravljanje rasterskim slojevima postaje usklađenije sa radom sa vektorskim slojevima.

![](images/entries/0a6aeadd40690988d3560966b673045e568f86a7.webp)

Razvoj ove mogućnosti finansirao je [kanton Zoloturn](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Ovu mogućnost je razvio [Dave Signer (OPENGIS.ch)](https://opengis.ch)
### Mogućnost: Novi tip sloja simbola „Linearno referenciranje”
Ovaj novi tip sloja simbola omogućava postavljanje tekstualnih oznaka u pravilnim razmacima duž linije ili na položajima postojećih temena. Položaji se mogu izračunavati pomoću kartezijanskih rastojanja ili interpolirati iz z/m vrednosti.

Mogućnosti obuhvataju:
- Oznake se mogu postaviti na fiksnim kartezijanskim 2D rastojanjima, u pravilnim linearno interpoliranim razmacima izračunatim iz Z ili M vrednosti geometrija ili na postojećim temenima
- Oznake mogu prikazivati tekuće ukupno rastojanje ili linearno interpoliranu Z/M vrednost
- Za crtanje oznaka koristi se iscrtavač teksta, pa su dostupne sve njegove mogućnosti, uključujući bafere teksta, senke i drugo
- Za formatiranje brojeva kao teksta koriste se QGIS klase brojčanih formata, pa korisnici imaju sve mogućnosti prilagođavanja, npr. broja decimalnih mesta
- Opciona postavka „preskoči umnoške od”. Kada je postavljena, preskaču se oznake koje su umnošci te vrednosti. To omogućava složene referentne oznake, na primer simbol sa dva sloja linearnog referenciranja: jednim koji označava svakih 100 m sitnim fontom uz preskakanje umnožaka od 1000, i drugim koji označava svakih 1000 m velikim podebljanim fontom
- Oznake se iscrtavaju pod uglom izračunatim usrednjavanjem linije, pa oštri sitni prelomi ne izazivaju neuredno rotiranje oznaka
- Opciono se markeri mogu postaviti na referencirane tačke linije pomoću potpunog QGIS simbola markera, što, na primer, omogućava poprečnu crticu na označenoj tački za liniju u stilu lenjira
- Kontrola definisana podacima za razmake postavljanja, preskakanje umnožaka, vidljivost markera i dužinu izračunavanja prosečnog ugla

Napomene:
- Pri postavljanju ili označavanju na osnovu rastojanja koriste se samo 2D kartezijanska izračunavanja, zasnovana na izvornom CRS-u sloja. To bi se u budućnosti moglo proširiti opcijama za 3D kartezijanska rastojanja ili elipsoidna izračunavanja rastojanja.

![](images/entries/ac3d8027aaa1dce55a600831bbe0a51d890f9206.webp)

Razvoj ove mogućnosti finansirala je [švajcarska korisnička grupa QGIS-a](https://www.qgis.ch/de/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Interpolacija preliva boja za CMYK
Razvoj ove mogućnosti finansirao je Bordeaux Métropôle

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
### Mogućnost: Pregled CMYK boja
Pregledi CMYK boja prikazuju vrednost boje kao listu decimalnih vrednosti

![](images/entries/bf96aab2e61c942bc43fbdab4f00d3f90ad5818d.webp)

Razvoj ove mogućnosti finansirao je Métropôle de Bordeaux

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
### Mogućnost: Izbor komponente boje kao decimalne vrednosti
QGIS vidžet boja sada podržava izbor komponente boje kao decimalne vrednosti sa dva decimalna mesta

![](images/entries/ac91b68a5cbaf6376aa12091077f7b5133d2049b.webp)

Razvoj ove mogućnosti finansirao je Bordeaux Métropôle

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
### Mogućnost: Markeri krajnje tačke pokazne linije u obliku oblačića
Omogućava iscrtavanje simbola markera ispod krajnje tačke pokazne linije u obliku oblačića. Time se može postići isti izgled kao kod stavki starijeg sistema anotacija.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Baferi za simbole markera
QGIS sada uključuje bafere za simbole markera. Kao i baferi teksta oznaka, oni stvaraju oreol oko simbola markera radi bolje čitljivosti na različitim pozadinama.

Baferi simbola se definišu na nivou simbola, a ne po sloju simbola, i izračunavaju i crtaju prema obliku SVIH slojeva simbola u markeru. Zato se veoma lako podešavaju, dok bi ručno postizanje istog rezultata zahtevalo mnogo dupliranih slojeva simbola i njihovih postavki!

Ova izmena popunjava jednu od veoma retkih preostalih velikih razlika u simbolici između ArcMap-a i QGIS-a: ArcMap već decenijama podržava jednobojne oreole oko markera.

![](images/entries/391b7def075a5dcdc026d0e625bb3f6483bc580a.webp)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Tolerancije vrednosti piksela za QgsRasterTransparency
Omogućava da se i pikseli čije komponente boje neznatno odstupaju od zadatih RGB vrednosti smatraju providnim

Korisno za fotografije ili komprimovane rastere u kojima treba učiniti providnim opseg vrednosti boja.

![](images/entries/73a7b62e6c22c27056a35c9d827f8ac3955f7b57.webp)

Razvoj ove mogućnosti finansirao je [Middle Third Geological](https://www.linkedin.com/in/deryk-forster-44a415104/?original_referer=https%3A%2F%2Fwww%2Egoogle%2Ecom%2F&originalSubdomain=au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Напомене
### Mogućnost: Automatsko pretvaranje SVG i tekstualnih anotacija u stavke sloja anotacija pri učitavanju projekta
Poboljšali smo rad sa projektima koji sadrže stare stavke anotacija. U prethodnim verzijama QGIS-a stare anotacije (tekst, HTML, SVG i obrasci) nisu bile prenete u novi sistem, što je otežavalo rad. U verziji 3.40 usredsredili smo se na važnije stavke, tekst i SVG, pa je sistem ažuriran i dodate su nedostajuće mogućnosti. Pri učitavanju starih projekata sve stare SVG i tekstualne anotacije sada se automatski, bez dodatnih poruka, pretvaraju u nove tipove anotacija slike i pravougaonog teksta.
- Usput su ispravljene razne greške i dodate sledeće funkcije:
- Pokazne linije za anotacije, uključujući tekst na tački, pravougaoni tekst i slike.
- Simbol markera koji se crta kao deo pokazne linije u obliku oblačića
- Pridruženi „sloj vidljivosti” za anotacije
- Vidžet uređivača obogaćenog teksta za interaktivno pravljenje HTML sadržaja za tekst na tački i pravougaoni tekst
- Doterivanje korisničkog interfejsa

Razvoj ove mogućnosti finansirao je [QGIS Grant Programme 2024](https://github.com/qgis/PSC/issues/60)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Podrška za pokazne linije kod teksta na tački, pravougaonog teksta i slika
Omogućava pravljenje pokaznih linija ili oblačića koji povezuju tekst sa lokacijom na karti. Korisnik bira tekstualnu stavku i prevlači središnji čvor x na željenu krajnju tačku pokazne linije.

Stilovi pokaznih linija mogu se menjati u panelu stilizovanja sloja.

![](images/entries/87e3c18cbb4eb5bdb2ee4a2a690ffbb1f6ae2bde.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Opcija povezanog sloja za slojeve anotacija
U skladu sa [QEP\#269](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/269), na stranicu iscrtavanja slojeva anotacija dodata je nova postavka „Povezani sloj”. Korisnici opciono mogu zadati sloj od čije vidljivosti zavisi sloj anotacija. Kada je postavljen, anotacije se crtaju samo kada je povezani sloj vidljiv na karti.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Novi tip anotacije slike
Omogućava iscrtavanje SVG ili rasterskih slika kao stavki sloja anotacija. Dostupne su opcije za:
- Zaključavanje odnosa širine i visine slike
- Crtanje sa simbolom pozadine
- Crtanje sa simbolom ivice
- Povezane ili ugrađene slike
- Iscrtavanje sa veličinama zavisnim od razmere ili fiksnim veličinama

![](images/entries/14d168314617843058d4cfe38b8c15abb96114b4.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson (North Road)] (https://north-road.com)
## Postavljanje oznaka
### Mogućnost: Horizontalno poravnanje u HTML oznakama
Za višeredne oznake omogućeno je korišćenje:
- HTML atributa
- CSS-a "text-align: xxx"
- Pojedinih HTML tekstualnih oznaka

Podržana poravnanja su levo, desno, centrirano i obostrano

Horizontalno poravnanje može se koristiti svuda gde se iscrtava HTML tekst, OSIM za zakrivljene oznake, jer su ograničene na jedan red

Razvoj ove mogućnosti finansirao je grad Freiburg im Breisgau

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Formatiranje HTML naslova u HTML oznakama
U HTML oznakama sada su podržane oznake naslova (h1/h2/.../h6) i pripadajuće formatiranje.

Razvoj ove mogućnosti finansirao je grad Freiburg im Breisgau

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Podrška za CSS word-spacing u HTML oznakama
QGIS-u je dodata podrška za CSS word-spacing u HTML oznakama i drugim mestima koja prihvataju HTML formatiranje. To omogućava CSS pravila kao što je "word-spacing: 12" za povećavanje razmaka između reči u delu HTML teksta. Razmak između reči uvek se tumači u tipografskim tačkama.

Razvoj ove mogućnosti finansirao je grad Freiburg im Breisgau

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Pravila mehanizma za postavljanje oznaka
U skladu sa [QEP\#299](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/299), uveden je novi API okvir za zadavanje naprednih pravila mehanizma za postavljanje oznaka u projektu, sa četiri početna tipa pravila:
- QgsLabelingEngineRuleMinimumDistanceLabelToFeature: sprečava postavljanje oznaka *preblizu* objektima drugog sloja
- QgsLabelingEngineRuleMaximumDistanceLabelToFeature: sprečava postavljanje oznaka *predaleko* od objekata drugog sloja
- QgsLabelingEngineRuleMinimumDistanceLabelToLabel: sprečava postavljanje oznaka preblizu oznakama drugog sloja
- QgsLabelingEngineRuleAvoidLabelOverlapWithFeature: sprečava preklapanje oznaka sa objektima drugog sloja

Prva tri pravila zahtevaju izdanje zasnovano na GEOS &gt;= 3.10 i nisu dostupna sa starijim verzijama GEOS-a.

Uveden je i registar za čuvanje dostupnih klasa pravila, kao i serijalizacija pravila i podešavanja u QGIS projektima.

![](images/entries/f65ac82ccaa14f9017904db8badb25afc6e87bc5.webp)

Razvoj ove mogućnosti finansirao je Rubicon Concierge Real Estate

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Podrška za img oznake u HTML tekstu oznaka
Omogućava korišćenje img oznaka u HTML sadržaju oznaka. Primenjuje se sledeća logika:
- Putanja slike zadaje se atributom src="xxx". Dozvoljene su lokalne, HTTP i base64 kodirane putanje
- Može se koristiti svaki format slike koji QGIS može da pročita
- Veličine slika mogu se zadati atributima width="\#\#" i height="\#\#". Ako širina ili visina nije zadata, automatski se izračunava iz izvorne veličine slike
- Ako su širina ili visina zadate, tumače se u TIPOGRAFSKIM TAČKAMA
- CSS postavke width/height NE primenjuju se (ograničenje Qt-a)
- Slike nisu podržane za zakrivljene tekstualne oznake
- Slike se postavljaju samo unutar reda; plutajuće slike nisu podržane

Razvoj ove mogućnosti finansirao je grad Freiburg im Breisgau

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Дијаграми
### Mogućnost: Složeni dijagrami
Složeni dijagrami omogućavaju strukturisanje više susednih „poddijagrama”, poređanih vodoravno ili uspravno, za jedan objekat. Tako se mogu praviti složeni dijagrami, poput populacionih piramida.

Uvedeno je više novih postavki za podešavanje složenih dijagrama i poddijagrama, a modalni dijalog podešavanja dijagrama premešten je u usidreni vidžet Stilizovanje.

![](images/entries/798c8f7ffe9acd928e7df5820212b39f22ef42fd.webp)

Razvoj ove mogućnosti finansirao je [Landesamt für Vermessung und Geoinformation (LVG) Vorarlberg u saradnji sa švajcarskom korisničkom grupom QGIS-a.](https://vorarlberg.at/-/landesamt-fuer-vermessung-und-geoinformation-l-1)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
## Мрежа
### Mogućnost: Grafički interfejs za dodavanje Quantized Mesh slojeva
Dostupni su novi elementi grafičkog interfejsa za učitavanje Quantized Mesh izvora podataka i slojeva u panelu QGIS pregledača i upravljaču izvorima podataka.

![](images/entries/9873b9077c396a54266bed908c8b68a46e5ecd5c.webp)

Razvoj ove mogućnosti finansirala je švajcarska grupa korisnika QGIS-a

Ovu mogućnost je razvio [David Koňařík](https://github.com/dvdkon)
## Приказивање
### Mogućnost: Više izvora za vektorske pločice
QGIS je proširen za učitavanje vektorskih pločica koje u jednoj definiciji stila uključuju više izvora ili URL adresa.

![](images/entries/c52b6dfb4751aed9c39b719d8d4c44c3eaec3a32.webp)

Ovu mogućnost je razvio [Denis Rouzaud](https://github.com/3nids)
## 3D mogućnosti
### Mogućnost: Uvažavanje vertikalnog CRS-a vektorskog sloja u 3D prikazima karte
Podešavanje vertikalnog CRS-a na nivou sloja primenjivaće se u 3D prikazima karte ako projekat ima zadat negeografski 2D CRS i vertikalni CRS.

Ovo utiče samo na novonapravljene 3D prikaze karte; korisnicima trenutno nije dostupna postavka za izmenu CRS-a postojećih 3D prikaza.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Rastojanje odsecanja 3D scene
Nova opcija za zadavanje `gl_clipistance` u 3D prikazima na odgovarajući način filtrira temena objekata izvan zadatog obuhvata, praktično odsecajući prikaz po više ravni.

Ovom postavkom upravlja se metodama `enableClipping()` i `disableClipping()` na objektima `Qgs3DMapScene`.

![](images/entries/4ec6126f373e56755809edbabc74b0cd5a5ee160.webp)

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)
## Rasporedi za štampu
### Mogućnost: Spajanje ćelija u ručnim tabelama
Omogućava spajanje susednih ćelija u stavkama ručnih tabela rasporeda.

U uređivaču tabele izaberite više ćelija u obliku pravougaonika, a zatim u meniju Tabela kliknite na „Spoji izabrane ćelije”. Spojene ćelije mogu se ponovo razdvojiti radnjom „Razdvoji izabrane ćelije”.

![](images/entries/12309cc445c6d00d56ef0f724be0828bb3e094d0.webp)

Razvoj ove mogućnosti finansirao je FLYGHT7

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Generisanje ispravnih PDF/X-4 fajlova
U skladu sa [QEP\#283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283), QGIS generiše ispravan PDF/X-4 fajl ako je prostor boja zadat

Razvoj ove mogućnosti finansirao je Bordeaux Métropôle

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
### Mogućnost: Ime grupe geoprostornog PDF-a za stavke
Ova nova postavka u odeljku „Iscrtavanje” stavke rasporeda omogućava opciono zadavanje imena grupe za izvoz u geoprostorni PDF. Kada je zadata, u izvezenom PDF-u pravi se odgovarajuća grupa stabla slojeva, a stavka je vidljiva samo kada je ta grupa uključena.

To omogućava preglednicima geoprostornog PDF-a selektivno prikazivanje sadržaja kao grupe. Na primer, dodatni sadržaj rasporeda, poput opisnih oznaka ili legendi, može se prikazivati samo kada su vidljivi slojevi te grupe, čime izvoz u geoprostorni PDF postaje mnogo prilagodljiviji.

![](images/entries/a0f64c99c2a62dee9681d01dec7a39d991377a85.webp)

Razvoj ove mogućnosti finansirao je Rubicon Concierge Real Estate Services

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Svojstva stranice u glavnom meniju rasporeda
Glavnom meniju interfejsa rasporeda za štampu dodata je opcija za otvaranje svojstava stranice.

![](images/entries/44407afcb40294680e8aad845bb2cf0060cfe034.webp)

Ovu mogućnost je razvio [Vedran Stojnović](https://github.com/phidrho)
### Mogućnost: Izbor metode razmere za razmernike u rasporedu
Dostupna je nova opcija za izbor korisnički zadate metode izračunavanja razmere karte u rasporedima za štampu. Razmera se može izračunavati:
- duž donje ivice okvira karte
- duž sredine okvira karte
- duž gornje ivice okvira karte
- kao prosek sva tri merenja

Novi razmernici podrazumevano koriste prosečnu metodu umesto ranije metode „duž donje ivice”. Ona bolje obrađuje situacije u kojima se razmera pri vrhu ili dnu karte ne može izračunati, na primer kada taj deo karte izlazi iz važeće oblasti CRS-a karte.

![](images/entries/ff809eacb3e8701d38d43292ae3d5694cb16076d.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Izrazi
### Mogućnost: Brojčani format „Prilagođeni izraz”
Ovaj brojčani format omogućava pravljenje prilagođenog QGIS izraza za formatiranje brojeva. Izraz može koristiti promenljivu @value da preuzme vrednost koju treba formatirati, a zatim bilo koju standardnu funkciju QGIS izraza za željeno oblikovanje.

Može se koristiti svuda gde je prihvaćen QgsNumericFormat, kao što su razmernici, grafikoni visinskog profila, tabele rasporeda i legende preliva boja

Razvoj ove mogućnosti finansirala je švajcarska grupa korisnika QGIS-a

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Izrazi line\_interpolate\_point\_by\_m i line\_locate\_m
Mehanizam izraza dobio je dve nove funkcije za rad sa M vrednostima duž linija:
- `line_interpolate_point_by_m`: vraća tačkastu geometriju odgovarajuće m vrednosti interpoliranu duž linije koja sadrži m dimenziju.
- `line_locate_m`: vraća rastojanje od početka linije na kome je pronađena odgovarajuća m vrednost.

Ove funkcije korisne su pri radu sa vremenskim podacima, poput linije koja predstavlja GPS trag čija M vrednost predstavlja vremensku oznaku u odnosu na epohu. Mogu se uspešno koristiti zajedno sa vremenskim kontrolerom za pravljenje lepih animacija koje su ranije zahtevale više rada.

![](images/entries/43d4feab4f7d4fb0fe167c7120b19a7cae13fc47.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Proširena podrška za vrednosti boja
U skladu sa [QEP\#283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283), nove funkcije izraza omogućavaju preuzimanje boja i uključuju:
- color\_rgbf
- color\_cmykf
- color\_hsvf
- color\_hslf

Ove funkcije razlikuju se od postojećih funkcija za preuzimanje boja, poput color\_rgb, time što vraćaju boje sa drugačijim internim tipovima podataka. Time se poboljšavaju performanse i vernost prikaza izbegavanjem nepotrebnih pretvaranja boja u određenim kontekstima, poput zapisivanja PDF-ova sa izvornim CMYK bojama izvedenim iz vrednosti izraza.

Razvoj ove mogućnosti finansirao je Bordeaux Métropôle

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
### Mogućnost: Čuvanje funkcija izraza u QGIS fajlu projekta
Novi element `[Project Functions]` sada je dostupan u dijalogu uređivača izraza, omogućavajući QGIS-u da čuva prilagođene korisničke funkcije ugrađene u fajl projekta.

Time se smanjuje potreba za ručnim deljenjem isečaka Python koda i njihovim kopiranjem u direktorijum korisničkog profila ili uvozom u dijalog uređivača izraza.

Funkcije projekta uklanjaju se pri zatvaranju projekta, a korisničke funkcije ponovo se učitavaju kako bi se izbeglo njihovo moguće prepisivanje aktiviranim funkcijama projekta.

Iz bezbednosnih razloga korisničke postavke omogućavaju podešavanje učitavanja ovih funkcija pri otvaranju projekta, po istom principu kao za upravljanje makroima projekta.

![](images/entries/fb459ca9362a65771713ed9b571b12a265e0b45d.webp)

Razvoj ove mogućnosti finansirala je [švajcarska korisnička grupa QGIS-a](https://qgis.ch)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
### Mogućnost: Informacije o podržanom „dijalektu izraza” u dijalogu filtera
Uređivač upita za unos izraza filtera vektorskih slojeva sada prikazuje podržani dijalekt izraza.

![](images/entries/1bd0096fbd0fac4d612b2ca98bc7ef86cedac36e.webp)

Razvoj ove mogućnosti finansirao je WhereGroup GmbH.

Ovu mogućnost je razvio [Hannes](https://github.com/kannes)
### Mogućnost: Funkcije project\_color\_object i ramp\_color\_object
U skladu sa [QEP\#283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283), nove funkcije izraza podržavaju zadavanje boja projekta i preliva boja pomoću CMYK vrednosti u izrazima

Razvoj ove mogućnosti finansirao je Bordeaux Metropole

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
## Digitalizacija
### Mogućnost: Alatka za digitalizaciju preseka krugova
Nova alatka napredne digitalizacije omogućava izbor ili digitalizaciju tačke na preseku dva kruga

Da bi se ovo podržalo, QGIS API proširen je novom apstraktnom klasom za sličan „COGO” razvoj u budućnosti, kao i Python vezama za razvoj alatki i dodataka za naprednu digitalizaciju.

![](images/entries/990ee4bd78f0d0732ca02562ce953bed4c9443a8.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Vizuelne konstrukcione vođice za naprednu digitalizaciju
Usidrenom vidžetu napredne digitalizacije dodate su vizuelne konstrukcione vođice, zasnovane na postojećem CAD konstrukcionom režimu.

Pri snimanju konstrukcionih vođica QGIS iscrtava sve izvedene konstrukcione korake isprekidanim linijama, koje ostaju vidljive dok je napredna digitalizacija uključena. Uz vođice se može prijanjati, pa novi konstrukcioni koraci mogu početi i usred prethodno izvedenih koraka.

Konstrukcione vođice čuvaju se u vektorskom sloju dostupnom kroz usidreni vidžet napredne digitalizacije. To omogućava njihovo dalje prilagođavanje drugim delovima aplikacije, poput Python dodataka.

![](images/entries/d77759a3bc23a050b3e8e9cc5a5d3bb5cc91dff3.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Upravljanje podacima
### Mogućnost: Zadavanje VSI pristupnih podataka pri učitavanju OGR/GDAL slojeva
Opcije VSI pristupnih podataka sada su dostupne korisnicima pri dodavanju OGR vektorskih i GDAL rasterskih slojeva kroz upravljač izvorima podataka. Tako se pristupni podaci mogu zadati za svaki sloj preuzet iz servisa u oblaku, umesto korišćenja jednog skupa podataka za celu QGIS sesiju preko promenljive okruženja ili sličnog pristupa.

Zahteva GDAL 3.5+

![](images/entries/e824e2a5aef50de87656d6beced8ea0ae0f60e41.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Obrasci i vidžeti
### Mogućnost: Promena redosleda polja u dijalozima novih vektorskih slojeva
Pri pravljenju novog vektorskog sloja, uključujući privremene slojeve, SHP, GPKG i SpatiaLite, korisnici sada mogu menjati redosled definicija polja.

![](images/entries/3623fff590c84705c9e75fa22c3e0cc9c537c9e0.webp)

Razvoj ove mogućnosti finansirala je danska korisnička grupa QGIS-a

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Postavka metapodataka za zamenu omotača vidžeta parametra
Ranije je bilo moguće dodavati nove omotače vidžeta za parametre obrade, ali nije bilo moguće zameniti standardne omotače definisane za svaki tip parametra.

Dodata je nova postavka metapodataka parametra "widget\_type", koja programerima omogućava zamenu standardnog omotača vidžeta parametra radi veće kontrole nad dijalozima aplikacije.

`param.setMetadata( } )`

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
## Обрада
### Mogućnost: Algoritam za otvaranje fajla ili URL-a
Dodat je jednostavan izvorni algoritam za otvaranje lokalnih fajlova odgovarajućim sistemskim programima ili URL adresa u veb pregledaču.

Koristan je u kombinaciji sa algoritmom za preuzimanje fajla radi otvaranja dobijenog fajla ili za prikaz rezultata modela koji pokreću spoljne sisteme.

![](images/entries/2ab9a02e47e9d3dc7a0c4e1dc5f65d195244869b.webp)

Razvoj ove mogućnosti finansirao je [kanton Zoloturn](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Ovu mogućnost je razvio [Dave Signer (OPENGIS.ch)](https://opengis.ch)
### Mogućnost: Tipovi parametara obrade za površinu i zapreminu
Dodati su posebni tipovi parametara za vrednosti površine i zapremine.

Oblikovani su prema postojećem tipu parametra za rastojanje.

![](images/entries/8324f615ac89f6d617619f34f6cc37ee2ae55a2a.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Ažurirani algoritmi „Informacije o vektoru”
GDAL algoritam obrade za informacije o vektoru izmenjen je da podrži dodatne parametre komandne linije. Dostupan je i novi algoritam **Informacije o vektoru (JSON)**, koji koristi opciju [`-json`](https://gdal.org/programs/ogrinfo.html#cmdoption-ogrinfo-json) programa ogrinfo za pravljenje izlaznog JSON fajla sa informacijama o sloju ili skupu podataka.

![](images/entries/b890a9ff0af7e1ef313c620c48150f871f1177f0.webp)

Ovu mogućnost je razvio [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Mogućnost: Dodavanje alatki obrade u omiljene
Nova mogućnost „Omiljeno” za algoritme obrade omogućava korisnicima da izabrane algoritme trajno zakače u poseban odeljak na vrhu alatki radi lakšeg pristupa.

![](images/entries/2108d8a4104ef9d50f44a72171274469bde1e429.webp)

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Opcije pravljenja u pojedinim izvornim rasterskim algoritmima obrade
Izvornim algoritmima obrade dodato je više opcija pravljenja rastera radi veće kontrole izlaznog formata, poput nivoa kompresije i generisanja world fajla. Obuhvaćeni algoritmi uključuju:
- Статистика ћелија
- Konstantni raster
- Izvoz mreže
- Popunjavanje vrednosti bez podataka
- Fazifikacija rastera
- Густина линија
- Случајни растер
- DTM filter (на основу нагиба)
- Учесталост једнакости
- Rastersko logičko I/ILI
- Položaj u rasterskom stogu
- Reklasifikacija
- Promena skale
- Заобљено

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Prevlačenje za parametre sa više slojeva
Omogućava prevlačenje slojeva iz QGIS pregledača ili pregledača fajlova u panel parametra sa više slojeva. Praktično je kada treba dodati mnogo slojeva i lakše je izabrati ih van dijaloga obrade.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Opcije aplikacije i projekta
### Mogućnost: Pametno određivanje veličine keša
QGIS sada bolje upravlja mrežnim kešom na disku koristeći logiku pametne veličine keša koju primenjuju savremeni veb pregledači.

Keš može dinamički menjati veličinu prema raspoloživom prostoru na disku. Većina korisnika tako podrazumevano dobija veći keš i bolje mrežne performanse, uz manje opterećenje spoljnih dobavljača i servisa XYZ pločica.

Korisnici mogu isključiti logiku pametne veličine keša i izabrati fiksnu veličinu u ažuriranom dijalogu Opcije.

![](images/entries/80e1931b0152bfe035105520396a775b6f9bfbaf.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Vidžet izbora vertikalnog CRS-a u svojstvima vektorskog sloja
Vektorski slojevi sada mogu imati zasebne postavke vertikalnog referentnog sistema.

Definisanje vertikalnog referentnog sistema sloja prati isto ponašanje kao postavke projekta:
- Ako sloj ima zadat 3D CRS, vidžet je isključen uz objašnjenje
- Ako sloj ima zadat 2D CRS, korisnik može izabrati odgovarajući vertikalni CRS

Uključeno je objašnjenje delova aplikacije koji uvažavaju postavke vertikalnog CRS-a, kao i upozorenje da dodaci i druge alatke možda neće uvažavati vertikalni CRS sloja.

![](images/entries/54fd7f19dfda59d13b32525efe28d75af4f72adc.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Vidžet svojstava režima boja projekta
Dodati su vidžeti podešavanja svojstava projekta za upravljanje režimima i profilima boja na nivou projekta.

Pri učitavanju ICC profila QGIS obezbeđuje usklađenost modela boja i prostora boja.

**Deo vidžeta za ICC profil nije vidljiv osim ako je QGIS izgrađen sa Qt 6.8.0 ili novijim**

![](images/entries/c763da512666981c58d3fe8b5dbfa5982ff53d4b.webp)

Razvoj ove mogućnosti finansirao je Bordeaux Métrôpole\*\*

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
## Grafikoni profila
### Mogućnost: Promena imena visinskog profila
U podmeni Opcije vidžeta visinskog profila dodata je stavka „Promeni ime profila”, koja omogućava promenu imena prozora profila.

![](images/entries/81d350164ce88101c33692b9665063970ce72791.webp)

Ovu mogućnost je razvio [Simon](https://github.com/Simon-Lopez)
### Mogućnost: Uvažavanje vertikalnih geodetskih datuma sloja i karte u visinskim profilima vektorskih slojeva
Ako karta ili sloj imaju podešen vertikalni referentni sistem (3D CRS), on se uvažava na grafikonima profila

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Претраживач
### Mogućnost: Interfejs za učitavanje MVT slojeva samo pomoću URL-a stila
Ako se sloj vektorskih pločica napravi sa URL-om stila, ali bez izvora, stil se preuzima i iz njega se izdvajaju izvori.

Evo demonstracije sa slojem koji ima dva izvora: https://vectortiles.geo.admin.ch/styles/ch.swisstopo.lightbasemap.vt/style.json

https://github.com/user-attachments/assets/948db86c-e79f-40cd-9060-6bc84a31fc2a

Ovu mogućnost je razvio [Denis Rouzaud](https://github.com/3nids)
### Mogućnost: Dupliranje stavki veza u pregledaču
QGIS sada uključuje radnju „Dupliraj vezu” u kontekstnom meniju stavki veza pregledača. To omogućava brzo pravljenje kopije veze ka istom izvoru podataka kada se razlikuje samo nekoliko detalja, na primer druga PostGIS baza na istom serveru.

![](images/entries/44b28c871c4d86b6f2c52b326fea88b7e8c1c24e.webp)

Razvoj ove mogućnosti finansirao je [NaturalGIS](https://www.naturalgis.pt/)

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Izmene radnji kontekstnog menija „Napravi bazu podataka” za GeoPackage
U prethodnim verzijama QGIS-a pravljenje nove SpatiaLite baze ovom radnjom davalo je praznu bazu i dodavalo novu vezu u pregledač, dok je ista radnja za GeoPackage fajlove pravila bazu sa slojem.

Dodate su nove radnje „Napravi bazu podataka” i „Napravi bazu podataka i sloj” radi jasnijeg i doslednijeg izbora pri pravljenju baza.

![](images/entries/0473ab08a8dd2cae040855020d570535088c4268.webp)

Razvoj ove mogućnosti finansirao je [NaturalGIS](https://www.naturalgis.pt)

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Veze ka dobavljačima skladišta u oblaku u pregledaču
QGIS sada izvorno podržava čuvanje i pregled veza sa skladištima u oblaku u panelu pregledača. Vektorski i rasterski izvori koje podržava GDAL mogu se učitavati neposredno iz oblaka. Podržani su svi GDAL VSI rukovaoci oblakom, uključujući S3, Azure, Google Drive i druge.

Veze se takođe mogu praviti, menjati, uklanjati i izvoziti u XML fajlove ili uvoziti iz njih.

![](images/entries/e6758adb24f9db8651516fc25ae8eac0670988bd.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Integracija sa STAC-om
Završen je prvi deo implementacije [QEP300](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/300), koji omogućava izvorni rad sa STAC katalozima i elementima u QGIS-u pomoću pregledača.

Nova STAC stavka u pregledaču omogućava povezivanje sa statičkim katalozima i krajnjim tačkama STAC API-ja.

STAC stavke koje sadrže resurse optimizovane za oblak (npr. COG, COPC, EPT) mogu se dodavati kao slojevi karte prevlačenjem.

U STAC kontekstnom meniju dostupan je dijalog „Preuzmi resurse”, koji omogućava čuvanje stavki u lokalnom skladištu.

Sva svojstva kataloga, kolekcija i stavki mogu se pregledati u dijalogu detalja STAC objekta.

![](images/entries/c6899bc85d87fc36edba1bb71c4613e4b68a6cbe.gif)

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
## Dobavljači podataka
### Mogućnost: Podrška za poliedarske površine i TIN
QGIS sada podržava jednostavne objekte `POLYHEDRALSURFACE` i `TIN`, uvođenjem novih tipova geometrije `QgsPolyhedralSurface` i `QgsTriangulatedSurface`:
- `QgsPolyhedralSurface` nasleđuje `QgsSurface`
- `QgsTriangulatedSurface` nasleđuje `QgsPolyhedralSurface` kao poseban slučaj koji sadrži samo trouglove.

Ova mogućnost uklanja potrebu za ranijim zaobilaznim rešenjima: - TIN je sada višedelni oblik trougla - Pri uvozu ovih tipova podataka iz PostGIS-a više nije potrebno pretvarati poliedarsku površinu ili TIN u višestruki poligon.

Razvoj ove mogućnosti finansirali su CEA/DAM, CP4SC i Oslandia

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)
## QGIS Server
### Mogućnost: Definisanje WFS naslova slojeva
Kao odgovor na [\#55317](https://github.com/qgis/QGIS/issues/55317), slojevi sada imaju dodatno svojstvo serverskih metapodataka WFS naslov. Ono omogućava razlikovanje različitih kolekcija slojeva objavljenih preko WFS-a na QGIS Server-u.

Ovu mogućnost je razvio [Jürgen Fischer](https://github.com/jef-n)
## Mogućnosti programiranja
### Mogućnost: Izuzeci u metodama QgsDistanceArea
Pri greškama u metodama QgsDistanceArea sada se podiže QgsCsException, kako bi se sprečili obmanjujući rezultati analize i ispravno obradilo prosleđivanje grešaka kroz aplikaciju

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Pretvaranje QgsRasterLayer u NumPy niz
Kao deo realizacije [QEP 227](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/227), QGIS sada uključuje novu metodu `as_numpy` na objektima `QgsRasterLayer` u PyQGIS-u. Ona olakšava pretvaranje rasterskog sloja u NumPy niz radi bolje integracije i analize rasterskih podataka pomoću NumPy-ja. Biblioteka NumPy je opciona zavisnost koja se ne isporučuje sa QGIS aplikacijom.

Ovu mogućnost je razvio [Till Frankenbach](https://github.com/merydian)
### Mogućnost: Pretvaranje QgsGeometry u Shapely i NumPy
Kao deo realizacije [QEP 227](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/227), QGIS sada uključuje metode `as_numpy` i `as_shapely` na objektima `QgsGeometry` u PyQGIS-u. One olakšavaju pretvaranje geometrije u NumPy nizove ili Shapely objekte, odnosno njihove liste, radi bolje integracije. Odgovarajuće biblioteke su opcione zavisnosti koje se ne isporučuju sa QGIS aplikacijom.

Ovu mogućnost je razvio [Till Frankenbach](https://github.com/merydian)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault (Spatialys)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Izvoz GeoPackage-a u File Geodatabase pravi fid tipa real, zbog čega kasnija pretvaranja vektora ne uspevaju | [#58690](https://github.com/qgis/QGIS/issues/58690) | [PR #58705](https://github.com/qgis/QGIS/pull/58705) | Није доступно |
| U QGIS 3.38.2 pri brisanju atributa iz GDB fajla brišu se i sva polja preostalih atributa | [#58669](https://github.com/qgis/QGIS/issues/58669) | [PR #58733](https://github.com/qgis/QGIS/pull/58733) | [PR #58769](https://github.com/qgis/QGIS/pull/58769) |
| test_provider_ogr.py: ne menjati izvorne podatke testova kako bi 'git status' ostao čist | Neprijavljeno | [PR #58734](https://github.com/qgis/QGIS/pull/58734) | Није доступно |
| GeoJSON: izmene se ne čuvaju | [#58261](https://github.com/qgis/QGIS/issues/58261) | [GDAL PR 10794](https://github.com/OSGeo/gdal/pull/10794) | Није доступно |
| GeoJSON: izmene se ne čuvaju | [#58261](https://github.com/qgis/QGIS/issues/58261) | [PR #58740](https://github.com/qgis/QGIS/pull/58740) | Није доступно |
| U Qgis 3.34.4 čuvanje privremenog vektorskog radnog sloja kao GeoJSON-a razdvojenog novim redovima dovodi do greške „Nedostupan sloj!” | [#58760](https://github.com/qgis/QGIS/issues/58760) | [PR #58768](https://github.com/qgis/QGIS/pull/58768) | [PR #58771](https://github.com/qgis/QGIS/pull/58771) |
| Parquet fajl izvezen iz QGIS-a izaziva pad pri učitavanju u projekat | [#58086](https://github.com/qgis/QGIS/issues/58086) | [GDAL PR 10815](https://github.com/OSGeo/gdal/pull/10815) | Није доступно |
| U Qgis 3.34.4 / 3.38.3 vektorski sloj sačuvan kao KML ne dozvoljava brisanje poligonskih objekata | [#58780](https://github.com/qgis/QGIS/issues/58780) | [GDAL PR 10840](https://github.com/OSGeo/gdal/pull/10840) | Није доступно |
| Korisničke beleške sloja dostupne su samo za QgsVectorLayer pri čitanju projekta sa zastavicom QgsProject.FlagDontResolveLayers | [#58818](https://github.com/qgis/QGIS/issues/58818) | [PR #58835](https://github.com/qgis/QGIS/pull/58835) | Није доступно |
| Polje sloja QgsJsonExporter sa ValueMap | [#58861](https://github.com/qgis/QGIS/issues/58861) | [PR #58864](https://github.com/qgis/QGIS/pull/58864) | Није доступно |
| Izvoz rastera u geoprostorni PDF NE radi | [#58891](https://github.com/qgis/QGIS/issues/58891) | [PR #58895](https://github.com/qgis/QGIS/pull/58895) | [PR #58903](https://github.com/qgis/QGIS/pull/58903) |
| QGIS ne prepoznaje CRS "EPSG:3301 - Estonian Coordinate System of 1997" u MapInfo mid/mif i tab formatima | [#58283](https://github.com/qgis/QGIS/issues/58283) | [GDAL PR 10920](https://github.com/OSGeo/gdal/pull/10920) | Није доступно |
| Ne koristiti reč koja se ne sme koristiti | Nije prijavljeno (odnosno, prijavljeno preko neprijateljskih kanala) | [PR #59017](https://github.com/qgis/QGIS/pull/59017) | Није доступно |
| U Qgis 3.34.4 / 3.38.3 vektorski sloj sačuvan kao KML ne dozvoljava brisanje poligonskih objekata | [#58780](https://github.com/qgis/QGIS/issues/58780) | [GDAL PR 10991](https://github.com/OSGeo/gdal/pull/10991) | Није доступно |
| [BUGFIX] [PostgreSQL] Ispravno uzimanje u obzir tipa 'name' | Neprijavljeno | [PR #59147](https://github.com/qgis/QGIS/pull/59147) | Treba uraditi |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti (itOpen / qcooperative)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Filter QGIS Server-a ne radi očekivano za filtere preseka | [#58220](https://github.com/qgis/QGIS/issues/58220) | Nije moguće reprodukovati |  |
| [Raspored] Nedostaju atributi sloja atlasa u grupi izraza „Polja i vrednosti” za stavku fiksne tabele | [#58774](https://github.com/qgis/QGIS/issues/58774) | [PR #58778](https://github.com/qgis/QGIS/pull/58778) | Не |
| Brisanje izraza podrazumevane vrednosti ne može se otkazati ili opozvati | [#58767](https://github.com/qgis/QGIS/issues/58767) | [PR #58787](https://github.com/qgis/QGIS/pull/58787) | Не |
| PostgreSQL autentifikacija vraća se na osnovnu ako se sloj otvori pomoću „izvrši SQL” iz QGIS panela pregledača | [#58784](https://github.com/qgis/QGIS/issues/58784) | Nije moguće reprodukovati |  |
| QGIS Server: fiksna širina od 200 px za legende kaskadnih WMS slojeva | [#57422](https://github.com/qgis/QGIS/issues/57422) | [PR #58790](https://github.com/qgis/QGIS/pull/58790) | Не |
| Nasumične tačke u poligonima ponašaju se neočekivano | [#58737](https://github.com/qgis/QGIS/issues/58737) | [PR #58815](https://github.com/qgis/QGIS/pull/58815) | Не |
| Pri upotrebi izračunatog ili virtuelnog polja koje upućuje na istoimena polja drugih slojeva vraća se pogrešna vrednost | [#49469](https://github.com/qgis/QGIS/issues/49469) | [PR #58819](https://github.com/qgis/QGIS/pull/58819) | Treba uraditi |
| QGIS ne može da traži PostGIS izvan šeme public | [#58577](https://github.com/qgis/QGIS/issues/58577) | Nije greška (zatvorio autor prijave) |  |
| Napredna digitalizacija koristi metre umesto stopa kada su stope postavljene kao podrazumevana jedinica | [#58620](https://github.com/qgis/QGIS/issues/58620) | [PR #58844](https://github.com/qgis/QGIS/pull/58844) | Na čekanju |
| U filteru sloja funkcija "lower" ne radi sa dijakritičkim znacima | [#58893](https://github.com/qgis/QGIS/issues/58893) | Nije moguće reprodukovati |  |
| Brisanje izraza u podrazumevanoj vrednosti i klik na drugo polje u upravljaču obrascem atributa izazivaju pad | [#58887](https://github.com/qgis/QGIS/issues/58887) | [PR #58911](https://github.com/qgis/QGIS/pull/58911) | Није доступно |
| Brisanje opcije „sve ostale vrednosti” narušava kategorizovanu simboliku | [#58875](https://github.com/qgis/QGIS/issues/58875) | [PR #58916](https://github.com/qgis/QGIS/pull/58916) | Na čekanju |
| SLD, Server - Service=WMS&Request=GetStyles: neispravan rad LabelPlacement/Displacement | [#58862](https://github.com/qgis/QGIS/issues/58862) | [PR #58945](https://github.com/qgis/QGIS/pull/58945) | Na čekanju |
| Pravljenje tabele u MSSQL-u postavlja dužine kolona varchar i nvarchar na 1 bez obzira na unos u interfejsu | [#58809](https://github.com/qgis/QGIS/issues/58809) | [PR #58955](https://github.com/qgis/QGIS/pull/58955) | Na čekanju |
| Pri izvozu u GeoPackage dodaje se neželjeno ograničenje jedinstvenosti ako je ograničenje obavezne vrednosti primenjeno kroz podrazumevani stil | [#58431](https://github.com/qgis/QGIS/issues/58431) | [PR #58986](https://github.com/qgis/QGIS/pull/58986) | Rizično? |
| Georeferencer ne koristi lokalne postavke u GCP tabeli | [#58765](https://github.com/qgis/QGIS/issues/58765) | [PR #59025](https://github.com/qgis/QGIS/pull/59025) | Na čekanju |
| Osnovno uređivanje uz „Automatske grupe transakcija” izaziva kritičnu grešku | [#58845](https://github.com/qgis/QGIS/issues/58845) | [PR #59076](https://github.com/qgis/QGIS/pull/59076) | Na čekanju |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Julien Cabieces (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Ponovljeni padovi pri korišćenju alatke za preoblikovanje objekta | [#57225](https://github.com/qgis/QGIS/issues/57225) | [PR #58779](https://github.com/qgis/QGIS/pull/58779) | [PR #58792](https://github.com/qgis/QGIS/pull/58792) |
| pyqt5_to_pyqt6.py ne uspeva zbog beskonačne rekurzije | [#58659](https://github.com/qgis/QGIS/issues/58659) | [PR #58785](https://github.com/qgis/QGIS/pull/58785) | Не |
| Legenda u atlasu karata usidrena dole levo ili dole desno ne menja ispravno položaj u PDF-u | [#37566](https://github.com/qgis/QGIS/issues/37566) (Regression) | [PR #58798](https://github.com/qgis/QGIS/pull/58798) | [PR #58920](https://github.com/qgis/QGIS/pull/58920) |
| Višestruko pozivanje waitForFinished na zadatku izaziva uzajamno blokiranje | Neprijavljeno | [PR #58799](https://github.com/qgis/QGIS/pull/58799) | Не |
| Kompajliranje za Debian sid Qt6 ne uspeva pri izgradnji sip-a, Python veze | [#57760](https://github.com/qgis/QGIS/issues/57760) | Sada radi sa ažuriranim Debian-om |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces (Oslandia)](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson (North Road)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Ispravka iscrtavanja simbola smera linije u oznakama i delimično sređivanje koda za iscrtavanje oznaka | [#59107](https://github.com/qgis/QGIS/issues/59107) | [PR #59114](https://github.com/qgis/QGIS/pull/59114) | Није доступно |
| [gps] Tolerisanje identifikatora NMEA izvora koji ne počinju slovom 'G' | Prijavljeno privatno | [PR #59124](https://github.com/qgis/QGIS/pull/59124) | Није доступно |
| Ispravka nebezbedne upotrebe QgsProject::instance iz klasa vektorskog sloja | Neprijavljeno | [PR #59118](https://github.com/qgis/QGIS/pull/59118) | Previše rizično |
| Pri isključivanju testova izostavljati samo tačna poklapanja | Neprijavljeno | [PR #59116](https://github.com/qgis/QGIS/pull/59116) | Није доступно |
| Prikazivanje upozorenja kada su postavke razmernika u rasporedu neispravne | Neprijavljeno | [PR #59088](https://github.com/qgis/QGIS/pull/59088) | Није доступно |
| Brojne cppcheck ispravke radi ponovnog uspešnog prolaska CI provera | Označavanje svih bool operatora kao eksplicitnih i povezane ispravke | [PR #59086](https://github.com/qgis/QGIS/pull/59086) | Није доступно |
| Ispravka nasumičnih padova | [#36125](https://github.com/qgis/QGIS/issues/36125) | [PR #59080](https://github.com/qgis/QGIS/pull/59080) | [PR #59087](https://github.com/qgis/QGIS/pull/59087) |
| Optimizacija iscrtavanja mreže kao dekoracije | Prijavljeno privatno | [PR #59044](https://github.com/qgis/QGIS/pull/59044) | Није доступно |
| Optimizacija iscrtavanja teksta za čest slučaj | Prijavljeno privatno | [PR #59037](https://github.com/qgis/QGIS/pull/59037) | Није доступно |
| Ne menjati pokazivač u alatki karte za pričvršćivanje oznaka | [#59016](https://github.com/qgis/QGIS/issues/59016) | [PR #59033](https://github.com/qgis/QGIS/pull/59033) | [PR #59035](https://github.com/qgis/QGIS/pull/59035) |
| Ispravka zastoja pri pretrazi izraza pomoću regularnih izraza | [#59002](https://github.com/qgis/QGIS/issues/59002) | [PR #59019](https://github.com/qgis/QGIS/pull/59019) | Није доступно |
| Ispravka agregatne funkcije koja vraća pogrešne rezultate | [#58221](https://github.com/qgis/QGIS/issues/58221) | [PR #59000](https://github.com/qgis/QGIS/pull/59000) | [PR #59085](https://github.com/qgis/QGIS/pull/59085) |
| Ispravka sporog filtriranja tabele u rasporedu pomoću filtera tačkaste geometrije atlasa | [#58274](https://github.com/qgis/QGIS/issues/58274) | [PR #58999](https://github.com/qgis/QGIS/pull/58999) | [PR #59030](https://github.com/qgis/QGIS/pull/59030) |
| Dodavanje razumljivih upozorenja pri otvaranju rasporeda sa HTML stavkama u izdanjima bez WebKit-a | [#58975](https://github.com/qgis/QGIS/issues/58975) | [PR #58997](https://github.com/qgis/QGIS/pull/58997) | Није доступно |
| Ispravka radnji uređivanja, kopiranja i nalepljivanja simbola za slojeve sa iscrtavačem obrnutih poligona | [#55426](https://github.com/qgis/QGIS/issues/55426) | [PR #58967](https://github.com/qgis/QGIS/pull/58967) | [PR #59034](https://github.com/qgis/QGIS/pull/59034) |
| Režim stapanja koji nije podrazumevani treba da nametne rastersko iscrtavanje sloja | [#55629](https://github.com/qgis/QGIS/issues/55629) | [PR #58966](https://github.com/qgis/QGIS/pull/58966) | [PR #59036](https://github.com/qgis/QGIS/pull/59036) |
| Glavni sloj anotacija iscrtavati samo u glavnom prikazu karte ili usidrenim kartama | [#58766](https://github.com/qgis/QGIS/issues/58766) | [PR #58964](https://github.com/qgis/QGIS/pull/58964) | Није доступно |
| Ponovno generisanje primarnog ključa pri pretvaranju sloja u trajni ako je odgovarajuće svojstvo sloja postavljeno | [#58942](https://github.com/qgis/QGIS/issues/58942) | [PR #58954](https://github.com/qgis/QGIS/pull/58954) | Није доступно |
| QgsMapLayer::setDataSource ne zahteva ime sloja ni dobavljača | Neprijavljeno | [PR #58953](https://github.com/qgis/QGIS/pull/58953) | Није доступно |
| Ispravka nekompatibilnosti prelamanja teksta i HTML formatiranja | Neprijavljeno | [PR #58952](https://github.com/qgis/QGIS/pull/58952) | Није доступно |
| Ispravka korišćenja vrednosti prilagođenih objekata iz QGIS izraza u virtuelnim slojevima | [#58644](https://github.com/qgis/QGIS/issues/58644) | [PR #58939](https://github.com/qgis/QGIS/pull/58939) | Није доступно |
| [Obrada] Ispravka prevoda tekstova proteklog vremena | [#58635](https://github.com/qgis/QGIS/issues/58635) | [PR #58928](https://github.com/qgis/QGIS/pull/58928) | Није доступно |
| Ispravka uzajamnog blokiranja pri izvozu atlasa sa legendom preko PyQGIS-a | [#58496](https://github.com/qgis/QGIS/issues/58496) | [PR #58927](https://github.com/qgis/QGIS/pull/58927) | [PR #58969](https://github.com/qgis/QGIS/pull/58969) |
| Ispravka odsečenog iscrtavanja pri korišćenju simbola generatora geometrije u stavkama rasporeda | [#58909](https://github.com/qgis/QGIS/issues/58909) | [PR #58926](https://github.com/qgis/QGIS/pull/58926) | Није доступно |
| Prikazivanje upozorenja u pomoći algoritama sa poznatim problemima ili bezbednosnim rizikom | Prijavljeno privatno | [PR #58925](https://github.com/qgis/QGIS/pull/58925) | Није доступно |
| [Obrada] Zamena formata čuvanja parametara grupne obrade | Prijavljeno privatno | [PR #58923](https://github.com/qgis/QGIS/pull/58923) | Није доступно |
| Ispravka nedostajućih promenljivih prikaza karte u pojedinim uređivačima izraza | Neprijavljeno | [PR #58907](https://github.com/qgis/QGIS/pull/58907) | [PR #58934](https://github.com/qgis/QGIS/pull/58934) |
| Ne vraćati oštećene veličine i položaje pri obnavljanju stavki rasporeda | [#55240](https://github.com/qgis/QGIS/issues/55240) | [PR #58906](https://github.com/qgis/QGIS/pull/58906) | [PR #59103](https://github.com/qgis/QGIS/pull/59103) |
| Dodavanje izbora metode razmere za razmernike u rasporedu | [#55240](https://github.com/qgis/QGIS/issues/55240) | [PR #58904](https://github.com/qgis/QGIS/pull/58904) | Није доступно |
| Sprečavanje povećavanja razmernika u rasporedu na ogromne širine u ekstremnim situacijama | [#55240](https://github.com/qgis/QGIS/issues/55240) | [PR #58794](https://github.com/qgis/QGIS/pull/58794) | Није доступно |
| Metode QgsDistanceArea treba da podignu QgsCsException pri pojavi greške | Neprijavljeno | [PR #58795](https://github.com/qgis/QGIS/pull/58795) | Није доступно |
| Ne primenjivati logiku vraćanja koraka na nulu u brojčanim poljima kada nije zadat tekst posebne vrednosti | Neprijavljeno | [PR #58836](https://github.com/qgis/QGIS/pull/58836) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Ispravke grešaka koje je uradio Loïc Bartoletti (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Problem preciznosti koordinata tačke preseka dva kruga | [#59039](https://github.com/qgis/QGIS/issues/59039) | [PR #59155](https://github.com/qgis/QGIS/pull/59155) | Није доступно |
| Alatka za deljenje u naprednoj digitalizaciji postavlja M vrednosti na nulu u PolyLineZ shapefile-u | [#49971](https://github.com/qgis/QGIS/issues/49971) | Ne ispravljati (GEOS problem sa M) |  |
| QGIS alatke za deljenje zakrivljenih poligona | [#57021](https://github.com/qgis/QGIS/issues/57021) | Ne ispravljati (GEOS problem sa podrškom za krive) |  |
| Neispravan smer, orijentacija ili redosled temena poligona u memorijskim slojevima | [#58333](https://github.com/qgis/QGIS/issues/58333) | [PR #59156](https://github.com/qgis/QGIS/pull/59156) | Previše rizično? |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Loïc Bartoletti (Oslandia)](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Stefanos Natsis (LutraConsulting)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Promena redosleda slojeva ne ažurira 3D prikaz | [#51291](https://github.com/qgis/QGIS/issues/51291) | [PR #59026](https://github.com/qgis/QGIS/pull/59026) | [PR #59187](https://github.com/qgis/QGIS/pull/59187) |
| Neželjena temena pri praćenju | [#52935](https://github.com/qgis/QGIS/issues/52935) | [PR #59055](https://github.com/qgis/QGIS/pull/59055) | Није доступно |
| Dodatna temena nastaju u svim slojevima pri korišćenju praćenja | [#59041](https://github.com/qgis/QGIS/issues/59041) | [PR #59055](https://github.com/qgis/QGIS/pull/59055) | Није доступно |
| QGIS izostavlja dodatna bajtna polja iz LAZ-a (char i unsigned char) | [#56945](https://github.com/qgis/QGIS/issues/56945) | [PR #59160](https://github.com/qgis/QGIS/pull/59160) | Није доступно |
| 3D prikaz — potpuno ravne geometrije MultiPolygonZ ne prikazuju boju ispravno | [#52832](https://github.com/qgis/QGIS/issues/52832) | Na čekanju |  |
| Alatka za izgradnju virtuelnog oblaka tačaka (VPC) ne uspeva pri dodavanju više od 250 datoteka ili direktorijuma sa mnogo datoteka | [#58894](https://github.com/qgis/QGIS/issues/58894) | [PR #59200](https://github.com/qgis/QGIS/pull/59200) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Ispravke grešaka koje je uradio Jacky Volpes (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Ispravka upotrebe QgsReferencedGeometry u izrazima | Neprijavljeno | [PR #59180](https://github.com/qgis/QGIS/pull/59180) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Mathieu Pellerin (OPENGIS)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Skraćivanje dugih WKT tekstova za parametre geometrije pomoću našeg vidžeta geometrije | Neprijavljeno | [PR #59209](https://github.com/qgis/QGIS/pull/59209) | Није доступно |
| Instaliranje fonta Open Sans nije uspelo | [#58988](https://github.com/qgis/QGIS/issues/58988) | [PR #59142](https://github.com/qgis/QGIS/pull/59142) | [PR #59152](https://github.com/qgis/QGIS/pull/59152) |
| Raspored za štampu: kod rotirane karte uključivanje opcije „Kontroliše atlas” (atlasScalingMode = Auto podrazumevano) zamrzava upravljač rasporedima i oštećuje fajl projekta | [#58245](https://github.com/qgis/QGIS/issues/58245) | [PR #58749](https://github.com/qgis/QGIS/pull/58749) | Није доступно |
| Dodatna vrednost NoData ne čuva se ispravno u svojstvima rasterskog sloja | [#58293](https://github.com/qgis/QGIS/issues/58293) | [PR #58748](https://github.com/qgis/QGIS/pull/58748) | [PR #58751](https://github.com/qgis/QGIS/pull/58751) |
| Ne kopirati kolonu geometrije iz slojeva bez geometrije | [#58725](https://github.com/qgis/QGIS/issues/58725) | [PR #58746](https://github.com/qgis/QGIS/pull/58746) | [PR #58752](https://github.com/qgis/QGIS/pull/58752) |
| Tabela atributa: pad i neobično ponašanje kada polje ima prazno ime | [#58738](https://github.com/qgis/QGIS/issues/58738) | [PR #58745](https://github.com/qgis/QGIS/pull/58745) | [PR #58757](https://github.com/qgis/QGIS/pull/58757) |
| Loš izgled traka za pomeranje u dijalogu upravljača dodacima | Neprijavljeno | [PR #58713](https://github.com/qgis/QGIS/pull/58713) | [PR #58721](https://github.com/qgis/QGIS/pull/58721) |
| Postavke „Osvežavaj sloj u intervalima” ne čuvaju se u QML-u | [#58656](https://github.com/qgis/QGIS/issues/58656) | [PR #58686](https://github.com/qgis/QGIS/pull/58686) | [PR #58714](https://github.com/qgis/QGIS/pull/58714) |
| Dugme „Dodaj zapis” ne reaguje pri uređivanju sloja bez geometrije | [#55092](https://github.com/qgis/QGIS/issues/55092) | [PR #58680](https://github.com/qgis/QGIS/pull/58680) | [PR #58710](https://github.com/qgis/QGIS/pull/58710) |
| -- | [PR \#58747](https://github.com/qgis/QGIS/pull/58747) | -- | -- |
| Algoritmi sa parametrom izlaznog direktorijuma ne izvršavaju se ako je izlazni direktorijum postavljen na „Sačuvaj u privremenu fasciklu” | [#58345](https://github.com/qgis/QGIS/issues/58345) | [PR #58619](https://github.com/qgis/QGIS/pull/58619) | [PR #58626](https://github.com/qgis/QGIS/pull/58626) |
| Tekst u okviru poruke „Instaliranje fonta nije uspelo” slabo je čitljiv u temi Night Mapping | [#57290](https://github.com/qgis/QGIS/issues/57290) | [PR #58618](https://github.com/qgis/QGIS/pull/58618) | [PR #58628](https://github.com/qgis/QGIS/pull/58628) |
| Loš izgled upravljača dodacima u tamnim temama | Neprijavljeno | [PR #58606](https://github.com/qgis/QGIS/pull/58606) |  |
| Dekoracije su premale pri izvozu slika vremenskog kontrolera na Mac-u | [#58469](https://github.com/qgis/QGIS/issues/58469) | [PR #58605](https://github.com/qgis/QGIS/pull/58605) | [PR #58613](https://github.com/qgis/QGIS/pull/58613) |
| Sloj sa simbolikom definisanom podacima ne pojavljuje se pri otvaranju QGIS-a | [#58508](https://github.com/qgis/QGIS/issues/58508) | [PR #58603](https://github.com/qgis/QGIS/pull/58603) | [PR #58615](https://github.com/qgis/QGIS/pull/58615) |
| QGIS (3.38.1) se ruši pri pokušaju prikaza oznaka sloja. QGIS je prekinut signalom 11. | [#58570](https://github.com/qgis/QGIS/issues/58570) | [PR #58602](https://github.com/qgis/QGIS/pull/58602) | Није доступно |
| Ispravka pregleda iscrtavanja XYZ slojeva sa poznatim DPI-jem pločica u stavci karte rasporeda | Neprijavljeno | [PR #58543](https://github.com/qgis/QGIS/pull/58543) | [PR #58566](https://github.com/qgis/QGIS/pull/58566) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Mathieu Pellerin (OPENGIS)](https://www.opengis.ch/)
### Mogućnost: Ispravke grešaka koje je uradio Jean Felder (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Preostala privremena linija i podaci grafikona nakon čišćenja alatke profila | [#50766](https://github.com/qgis/QGIS/issues/50766) | [PR #59181](https://github.com/qgis/QGIS/pull/59181) | Није доступно |
| Ispravka nevidljivih vertikalnih linija u alatki visinskog profila | neprijavljeno | [PR #58959](https://github.com/qgis/QGIS/pull/58959) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jean Felder (Oslandia)](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Germán Carrillo (OPENGIS)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.34 (GitHub) |
| --- | --- | --- | --- |
| Nedoslednosti vidljivosti zavisne od razmere na granicama intervala razmera (simbolika, oznake, dijagrami) | [#58150](https://github.com/qgis/QGIS/issues/58150) <br> [#42443](https://github.com/qgis/QGIS/issues/42443) | [PR #58968](https://github.com/qgis/QGIS/pull/58968) <br> [PR #59022](https://github.com/qgis/QGIS/pull/59022) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Germán Carrillo (OPENGIS)](https://opengis.ch/)

{{<content-end >}}
