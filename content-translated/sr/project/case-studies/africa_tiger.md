---
HasBanner: false
archived: true
date: 2012-06-30
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/africa_tiger1.jpg
title: 'Sistem za osmatranje i informacije o vodama: omogućavanje korišćenja podataka
  osmatranja Zemlje za integralno upravljanje vodnim resursima u Africi'
type: case-study

---
{{<content-start >}}
# Sistem za osmatranje i informacije o vodama: omogućavanje korišćenja podataka osmatranja Zemlje za integralno upravljanje vodnim resursima u Africi
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>30. jun 2012.</span>
</p>

Sistem za osmatranje i informacije o vodama (Water Observation and Information System, WOIS) je softverski alat otvorenog koda za ekonomično praćenje, procenu i inventarisanje vodnih resursa pomoću podataka osmatranja Zemlje (EO). WOIS je razvijen u okviru projekta TIGER-NET, značajne komponente inicijative TIGER Evropske svemirske agencije (ESA), čiji je glavni cilj jačanje afričkih kapaciteta za osmatranje Zemlje radi praćenja vodnih resursa. TIGER-NET podržava satelitsku procenu i praćenje vodnih resursa od nivoa slivnog područja do prekograničnih slivova, obezbeđujući afričkim nadležnim organima besplatan i moćan softverski paket i prateću izgradnju kapaciteta.
## Opis sistema
WOIS se može posmatrati kao višenamenski sistem koji čine prostorna baza podataka, alati za izdvajanje i obradu podataka osmatranja Zemlje i integrativni alati i modeli za podršku odlučivanju, poput hidrološkog modeliranja i alata za vizuelizaciju i analizu ugrađenih u GIS. WOIS je zasnovan na QGIS-u, koji služi kao grafički korisnički interfejs (GUI). QGIS je izabran kao centralna platforma za povezivanje zbog jasnog i pristupačnog interfejsa, snažne razvojne zajednice, jednostavnog dodavanja mogućnosti putem Python dodataka i visokog nivoa interoperabilnosti sa glavnim formatima GIS podataka zahvaljujući biblioteci GDAL/OGR.

Pored toga, ugrađena kutija alata za obradu, ranije poznata kao SEXTANTE, omogućava jednostavno uključivanje algoritama za geoprostornu obradu iz različitih aplikacija u QGIS. Ona je zajedničko spremište širokog raspona algoritama, nekih izvornih za QGIS, a drugih uvezenih iz spoljašnjih aplikacija poput GRASS GIS-a ili paketa Orfeo Toolbox. Tokom razvoja WOIS-a dodata je podrška za algoritme iz softvera ESA BEAM, NEST i Sentinel-1 Toolbox, kao i za podešavanje i izvršavanje hidroloških modela zasnovanih na SWAT-u. Kutija alata omogućava i lako uključivanje prilagođenih R i Python skripti. Ulazi i izlazi algoritama mogu se proceniti pomoću mogućnosti QGIS-a za unos i izvoz podataka, iscrtavanje i izradu karata.

Ključna prednost kutije alata za obradu jeste nesmetano korišćenje mogućnosti različitih dobavljača algoritama za obradu i analizu podataka. To omogućava izradu automatskih modela obrade i, preko dodatka za QGIS razvijenog u projektu TIGER-NET, povezivanje algoritama različitih dobavljača u nizove obrade zasnovane na čarobnjaku. Ova mogućnost upotrebljena je za izradu biblioteke standardizovanih radnih tokova sa uputstvima za uobičajene, ali složene zadatke analize podataka osmatranja Zemlje u upravljanju vodnim resursima.

<figure>
<img src="../images/africa_tiger1.jpg" class="align-center" style="width:100.0%" alt="africa_tiger1.jpg" />
<figcaption>Grafički korisnički interfejs WOIS-a sa ugrađenom bibliotekom radnih tokova (u sredini) i radnim tokom obrade zasnovanim na čarobnjaku (desno)</figcaption>
</figure>

Operativna i praktična upotreba WOIS-a za podršku integralnom upravljanju vodnim resursima u Africi prikazana je nizom demonstracionih primera prilagođenih korisnicima, koji pokrivaju širok raspon tema i informacionih proizvoda. To uključuje kvalitet jezerske vode, praćenje poplava, degradaciju zemljišta i određivanje zemljišnog pokrivača, kartiranje vodnih tela i hidrološko modeliranje. Demonstracije imaju više faza. Najpre se razvijaju prilagođeni radni tokovi obrade od početka do kraja za tražene proizvode i primene. Zatim se ti tokovi koriste za izradu proizvoda za značajne oblasti i vremenske periode prema zahtevima korisnika. U završnoj fazi se, u bliskoj saradnji sa korisnicima, ocenjuju radni tokovi (njihova stabilnost, učinak i jednostavnost korišćenja) i dobijeni proizvodi.

<figure>
<img src="../images/africa_tiger2.jpg" class="align-center" style="width:100.0%" alt="africa_tiger2.jpg" />
<figcaption>Praćenje poplava pomoću Sentinel-1 u poplavnoj ravnici Kaprivi u Namibiji.</figcaption>
</figure>

## Zaključak
Razvoj WOIS-a predstavlja uspešan primer saradničkog razvojnog modela vođenog potrebama korisnika, u kojem su mogućnosti osmišljene, razvijene i ocenjene kroz primere koje su odredili korisnici radi pokazivanja stvarnog uticaja sistema na unapređenje upravljanja vodama i planova integralnog upravljanja vodnim resursima. WOIS je već primenjen u velikim afričkim upravama rečnih slivova, više afričkih ministarstava i agencija, kao i u istraživačkim i humanitarnim organizacijama. Zato će se dalje razvijati prema stalnim zahtevima korisnika za novim mogućnostima i poboljšanjima, kao i zahvaljujući opštem napretku softvera, algoritama i metoda.

Posebna pažnja biće posvećena podršci i uvođenju kapaciteta za obradu podataka novog satelitskog sistema Sentinel, uključivanjem ESA alata Sentinel u WOIS i razvojem namenskih radnih tokova za proizvodnju podataka. Sledeće izdanje WOIS-a (planirano za drugu polovinu aprila 2015) već će uključivati Sentinel-1 Toolbox i niz radnih tokova koji koriste ove nove radarske podatke za praćenje poplava, kartiranje vodnih tela itd. Time će WOIS postati potpuno operativan sistem praćenja. Obezbeđivanjem ovog moćnog i proširivog sistema bez troškova licence, uz nastavak izgradnje kapaciteta i obuke, projekat nastoji da stvori osnovu za širenje na druge zemlje i regione Afrike i šire.
## Референце
- Bauer-Gottwein, P., Jensen, I. H., Guzinski, R., Bredtoft, G. K. T., Hansen, S., & Michailovsky, C. I. (2015). Operational river discharge forecasting in poorly gauged basins: the Kavango River basin case study. Hydrology and Earth System Sciences, 19(3), 1469-1485.
- Guzinski, R.; Kass, S.; Huber, S.; Bauer-Gottwein, P.; Jensen, I.H.; Naeimi, V.; Doubkova, M.; Walli, A.; Tottrup, C. Enabling the Use of Earth Observation Data for Integrated Water Resource Management in Africa with the Water Observation and Information System. Remote Sens. 2014, 6, 7819-7839.
- Walli, A., Tottrup, C., Naeimi, V., Bauer-Gottwein, P., Bila, M., Mufeti, P., Tumbulto, J.W., Rajah, C., Moloele, L.S. & Koetz, B. "TIGER-NET---Enabling an earth observation capacity for integrated water resource management in Africa," presented at the ESA Living Planet Symp., Edinburgh, U.K., Sep. 11--13, 2013.

## Везе
- Više informacija o softveru WOIS i projektu TIGER-NET dostupno je na veb-sajtu projekta: www.tiger-net.org
- Više informacija o inicijativi TIGER Evropske svemirske agencije dostupno je na njenom veb-sajtu: <http://www.tiger.esa.int/> WOIS se može preuzeti (nakon registracije) sa veb-sajta TIGER (<http://www.tiger.esa.int/page_eoservices_wois.php>), dok je izvorni kod razvijenih dodataka, skripti, modela i radnih tokova dostupan na GitHub stranici projekta (<https://github.com/TIGER-NET>)
- Više informacija o novim satelitima Sentinel dostupno je na veb-sajtu ESA: <http://www.esa.int/Our_Activities/Observing_the_Earth/Copernicus/Overview4>

### Autor
Ovaj članak pripremio je Radoslaw Guzinski (programer softvera WOIS), uz doprinose tehničkih timova TIGER-NET-a iz DHI-GRAS-a (www.dhi-gras.com), GeoVille-a (www.geoville.com), tehničkih univerziteta u Beču (<http://rs.geo.tuwien.ac.at/>) i Kopenhagenu (<http://www.env.dtu.dk/>), kao i Evropske svemirske agencije ( www.esa.int).

{{<content-end >}}
