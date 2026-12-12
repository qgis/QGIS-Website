---
HasBanner: false
archived: true
date: 2016-10-30
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/poland_ffth/toolbox.png
title: Korišćenje QGIS-a za planiranje FTTH/GPON mreža u okviru sprovođenja Evropske
  digitalne agende
type: case-study

---
{{<content-start >}}
# Korišćenje QGIS-a za planiranje FTTH/GPON mreža u okviru sprovođenja Evropske digitalne agende
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>30. oktobar 2016.</span>
</p>

## Definisanje problema
Tokom poslednjih nekoliko godina mnoge zemlje EU pokrenule su operativne programe za sprovođenje Evropske digitalne agende (EAC), koju je Evropska komisija izradila 2010. Prema njenim smernicama, do 2020. svaki građanin Evropske unije trebalo bi da ima pristup internetu brzine 30 Mbps, a najmanje polovina njih pristup brzini od najmanje 100 Mbps.

Poljska je jedna od zemalja u kojima se Agenda sprovodi. Zahvaljujući fondovima Evropske unije, mnogi lokalni operateri mogu da konkurišu velikim telekomunikacionim kompanijama u oblasti brzog širokopojasnog pristupa. Nažalost, prijavljivanje za finansiranje zahteva mnogo rada na izradi odgovarajuće dokumentacije, uključujući, između ostalog, idejne karte planirane FTTH (Fiber To The Home — optičko vlakno do doma) mreže.

Pored toga, trenutno nisu dostupne IT alatke zasnovane na GIS-u koje bi potencijalnim korisnicima sredstava pomogle u pripremi dokumentacije. Problem dodatno usložnjava činjenica da bi takav softver trebalo da omogući izradu dokumentacije u skladu sa posebnim smernicama programa, na primer obavezom povezivanja obrazovnih ustanova.

Pošto imamo bogato iskustvo u telekomunikacionoj industriji, organizacije koje konkurišu za sredstva EU zatražile su od nas da napravimo softver koji podržava izradu idejne karte FTTH mreže. Rezultati tog softvera trebalo je da znatno ubrzaju pripremu prijave.
## Opis rešenja
Zbog velike popularnosti, široke dostupnosti, otvorenosti softvera i izuzetnih funkcionalnih mogućnosti, izbor QGIS-a kao platforme na kojoj ćemo zasnovati naše rešenje bio je prirodan.

Prema smernicama organizacije FTTH Council Europe, ključno je najpre pripremiti plan koji obuhvata i tehnički aspekt (položaj kablova, spojnica i optičkih razdelnika) i ekonomski aspekt (potražnju), na osnovu stvarnih podataka o adresnim tačkama. Struktura zgrada i gustina izgrađenosti određuju način projektovanja GPON (Gigabit Passive Optical Network — gigabitna pasivna optička mreža) mreže. Za efikasno planiranje topologije mreže potrebno je, između ostalog:
- pristup GIS podacima,
- automatizacija obrade GIS podataka,
- primena algoritama za optimizaciju mreže,
- primena inženjerskih pravila za GPON mreže.

Sve ove elemente povezali smo na QGIS platformi. U nastavku je kratak opis realizacije projekta i funkcionalnih elemenata uklopljenih u jedinstveno rešenje.

Da bismo ostvarili cilj, pored standardne GIS platforme bilo nam je potrebno nekoliko funkcionalnih komponenti:
- GRASS — zbirka vektorskih i mrežnih algoritama,
- QGIS dodaci — OpenLayer, QuickOSM, Scipy Point Clustering, WorkContextTracer (naš dodatak),
- QGIS modelar — alatka za grafičko modelovanje toka rada,
- SpatiaLite — lokalna baza podataka za čuvanje ulaznih i izlaznih podataka.

Celokupno rešenje zasnovano je na konceptu takozvanih čarobnjaka koji korak po korak sprovode pripremu tehničkog koncepta FTTx mreže. Pomoću modelara geoobrade napravili smo modele koji od operatera traže samo neophodne ulazne podatke. Složenost algoritama sakrivena je unutar modela u obliku osmišljenog toka rada koji koristi postojeće QGIS algoritme i poziva namenske skripte.

![](../images/poland_ffth/toolbox.png)

Da se rezultati uzastopnih analiza ne bi mešali, obezbedili smo dodatak WorkContextTracer, koji grupiše naš rad u takozvane radne kontekste.

![](../images/poland_ffth/workorder.png)

Mrežne algoritme zasnovane na funkcijama za rad sa grafovima dostupnim u GRASS-u obogatili smo telekomunikacionim skriptama. Uveli smo koncept grupisanja potražnje, koji omogućava korišćenje i metode K-sredina i hijerarhijskih metoda za objedinjavanje tačaka potražnje.

Skripte za geoobradu, koristeći sloj trasa kablova i Dajkstrin algoritam, izrađuju predlog trase kabla sa lokacijama optičkih čvorova.

Operaterima je bila potrebna i veza između napravljenih mrežnih čvorova i adresnih tačaka, kako bi procenili pojedinačne troškove svake mrežne grane. Za to smo napravili skripte koje obavljaju ovu operaciju i čuvaju rezultate u lokalnoj bazi SpatiaLite. Podatke je trebalo omogućiti za izvoz u tabelarni dokument, pa smo za taj zahtev koristili biblioteku slobodnog softvera.
## Kako su korisnici pomoću alatke izrađivali plan FTTH/GPON mreže
Korisnik je započinjao rad otvaranjem novog radnog konteksta i navođenjem ulaznog sloja adresnih tačaka za analizu. Kroz standardni QGIS interfejs mogao je da definiše zahteve za adresne tačke i na kraju unese parametre neophodne za naredne korake algoritma.

![](../images/poland_ffth/step1_inputlayer.png)

U nedostatku podataka o postojećoj građevinskoj infrastrukturi, kao sloj za određivanje trasa korišćena je odgovarajuće filtrirana mreža puteva iz OpenStreet-a. Scipy algoritmi su, uz zadate ulazne parametre, grupisali adresne tačke u grupe potražnje, označavajući ih posebnim bojama prema pripadnosti određenoj grupi.

![](../images/poland_ffth/step1.png)

Nakon grupisanja svih adresnih tačaka, korisnik je pokretao korake okvirnog planiranja mreže, zadajući slojeve pripremljene u prethodnim koracima i sloj sa početnom tačkom GPON mreže.

![](../images/poland_ffth/step1-2_result.png)

Po završetku algoritma, u QGIS-u se pojavljuju geometrijski objekti koji predstavljaju planirane kablove i položaje spojnica. Na osnovu podataka o potražnji i topologije mreže, u bazi se čuvaju i dodatni podaci, poput dužine kabla, njegovog profila i područja koje opslužuje čvor.

![](../images/poland_ffth/step4_results.png)

U ovoj fazi korisnik je već imao sve informacije za izradu okvirnog tehničkog koncepta FTTx mreže. Završni deo bio je generisanje tabelarnog izveštaja koji prikazuje sve izračunate podatke iz nekoliko različitih uglova.

![](../images/poland_ffth/report_generated.png)

![](../images/poland_ffth/report_generated_and_tranformed.png)
## Zaključak
Zahvaljujući QGIS platformi i mogućnostima njenog proširivanja, uspeli smo da razvijemo besplatno rešenje otvorenog koda koje telekomunikacionim operaterima omogućava pripremu dokumenata potrebnih za podnošenje prijave za sufinansiranje u programu EU za sprovođenje Evropske digitalne agende.

Povezivanjem prilagodljivih vektorskih algoritama sa telekomunikacionim inženjerskim skriptama omogućili smo praktičnu primenu matematičkih algoritama u rešavanju stvarnih problema planiranja telekomunikacionih mreža. Korisnik radi sa razumljivim podacima, poput opštine, zgrade ili puta, dok je pretvaranje tih informacija u matematički model sakriveno od njega.

Korisnik je dobio brojne pogodnosti:
- Automatska izrada plana GPON mreže na osnovu javno dostupnih podataka i inženjerskih pravila GPON tehnologije.
- Mogućnost prilagođavanja alatke posebnim smernicama programa EU u određenoj zemlji.
- Visoka tačnost rezultata koji odgovaraju stvarnim dimenzijama.
- Generisanje podataka potrebnih za prijavu za sredstva EU: idejna karta mreže i izveštaj o kablovima i spojnicama sa dodeljenim područjima opsluživanja.
- Mogućnost preciznog utvrđivanja troškova izgradnje i amortizacije svakog dela mreže, uz obračun troška povezivanja svake adresne tačke.
- Mogućnost rangiranja adresnih tačaka od najisplativijih do neisplativih.
- Mogućnost procene osnovnih ekonomskih pokazatelja, poput ROI i NPV.

## Korisne veze i bibliografija
- <http://europa.eu/rapid/press-release_MEMO-10-200_en.htm> - informacije o Evropskoj digitalnoj agendi
- <http://www.ftthcouncil.eu/> - sajt organizacije FTTH Council Europe
- <https://www.scipy.org/> - sajt projekta SciPy
- <https://ksavinetworkinventory.com/en/download-geospatial-network-inventory-free/>
  - stranica za preuzimanje alatke.

## Autori
Rešenje je potpuno besplatna alatka otvorenog koda. Deo je većeg projekta zasnovanog na platformama QGIS i FreeCAD, namenjenog primeni u telekomunikacionoj industriji.

Autor ovog rešenja zasnovanog na QGIS-u je Softelnet (<https://www.softelnet.com>), kompanija koja više od 15 godina izrađuje i integriše softver za telekomunikacionu industriju.

{{<content-end >}}
