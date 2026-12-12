---
HasBanner: false
archived: true
date: 2017-12-31
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/usa_polczynski_table1.png
title: Istorijski geografski imenik Krima
type: case-study

---
{{<content-start >}}
# Istorijski geografski imenik Krima
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>31. decembar 2017.</span>
</p>

Osmanisti širom sveta svakodnevno stvaraju vrednu građu u okviru svojih naučnih istraživanja, ali ona nije uvek lako dostupna naučnicima sličnih interesovanja. Cilj inicijative OpenOttoman (Amy Singer, OpenOttoman: A Collaborative Platform for Digital Scholarship, https://networks.hnet.org/node/11419/discussions/166360/openottoman-collaborative-platform-digital-scholarship, 2017) jeste da podstakne nastanak takve građe i omogući otvoren i praktičan pristup. Portal OpenOttoman (http://www.openottoman.org) (OOP) jedan je od načina pristupa toj građi. Građa dostupna preko OOP-a uključuje baze podataka, a važan primer su geografski imenici mesta osmanskog sveta. Ovde opisujemo Istorijski geografski imenik Krima (HGC), prototip imenika OOP-a koji obuhvata naselja, okruge i pokrajine Krima sa kraja postojanja Krimskog kanata.

Glavni izvor podataka za baze HGC-a je Jankovskijev rečnik naziva mesta na Krimu pre ruske vlasti (Henryk Jankowski, Historical-Etymological Dictionary of Pre-Russian Habitation Names of the Crimea, Brill, Leiden, 2006). Ovaj izvor sadrži kartu sa položajima 137 naseljenih mesta, od kojih je 99 povezano sa postojećim mestima u bazi GeoNames. Ta naselja čine zapise o naseljenim mestima u HGC-u, a njihove geografske širine i dužine preuzete su iz baze GeoNames.

Jankovskijeva karta prikazuje i granice šest pokrajina i 43 okruga. Lokacije ovih objekata u HGC-u predstavljaju centroide područja, približno određene prema granicama na Jankovskijevoj karti. HGC sadrži zapise za 14 od 16 reka prikazanih na toj karti, uz još 61 reku dodatu radi lakšeg određivanja položaja naselja i granica okruga i pokrajina.

Podaci o nadmorskoj visini terena (Shuttle Radar Topography Mission (SRTM), dostupni na <https://lta.cr.usgs.gov/SRTM1Arc>) uključeni su u osnovnu kartu područja koje obuhvata Jankovskijeva karta. Granice okruga i pokrajina približno su određene pomoću te karte i oblika terena, poput reka, grebena i dolina, tamo gde je granice na izvornoj karti bilo teško pratiti. Lokacije reka u imeniku predstavljene su geografskom širinom i dužinom njihovih ušća, preuzetim iz baze GeoNames. Kao što pokazuje tabela 1, HGC obuhvata tri odvojena skupa baza podataka, dostupna na <http://epublications.marquette.edu/ottoman_crimea/>. Na istom sajtu dostupan je i projekat HGC-QGIS-Project.qgs. Otvaranjem projekta u QGIS-u dobija se rezultat prikazan na slici 1. Za baze reka u KML i shapefile formatu, tokovi reka digitalizovani su u QGIS-u prema fizičkoj karti Google Maps-a.

<figure>
<img src="../images/usa_polczynski_table1.png" class="align-right" alt="usa_polczynski_table1.png" />
<figcaption>Tabela 1: baze geografskog imenika</figcaption>
</figure>

Otvaranjem projekta u QGIS-u dobija se rezultat prikazan na slici 1. Za baze reka u KML i shapefile formatu, tokovi reka digitalizovani su u QGIS-u prema fizičkoj karti Google Maps-a.

<figure>
<img src="../images/usa_polczynski_figure1.png" class="align-right" alt="usa_polczynski_figure1.png" />
<figcaption>Slika 1: HGC-QGIS-Project.qgs otvoren u QGIS-u.</figcaption>
</figure>

Tabela 2 prikazuje polja baze HGC. Obratite pažnju na način dodeljivanja jedinstvenog ID-a svakom mestu u bazi. Pošto je svako Jankovskijevo mesto povezano sa mestom u bazi GeoNames, a svako mesto u toj bazi ima jedinstveni ID u obliku URL-a, GeoNames URL mesta služi kao jedinstveni identifikator mesta u HGC-u.

<figure>
<img src="../images/usa_polczynski_table2.png" class="align-right" alt="usa_polczynski_table2.png" />
<figcaption>Tabela 2: polja baze HGC.</figcaption>
</figure>

ID se može otvoriti u veb pregledaču, čime se automatski prikazuje GeoNames karta sa naseljenim mestom u središtu, kao na slici 2.

<figure>
<img src="../images/usa_polczynski_figure2.png" class="align-right" alt="usa_polczynski_figure2.png" />
<figcaption>Slika 2: otvaranje URL identifikatora za Qarağy u veb pregledaču.</figcaption>
</figure>

Prema tabeli 2, polja u bazama okruga, pokrajina i reka ista su kao polja za naseljena mesta, osim što polje Page ostaje prazno, jer okruzi, pokrajine i reke nisu zasebne odrednice u Jankovskijevom rečniku. URL identifikatori dodeljuju im se na isti način kao naseljenim mestima. Tako je u tabeli 2 vrednost polja Part of za naselje Qarağy GeoNames URL okruga Tarɣan, u kome se naselje nalazi. Polja Code i Class koriste nomenklaturu baze GeoNames. U datom primeru oznaka P odnosi se uopšteno na naseljena mesta, a klasa PPLH (podoznaka) na istorijska naselja koja više ne postoje.

Polje Confidence predstavlja stepen pouzdanosti podataka u određenom zapisu baze. Pošto se sva naseljena mesta u HGC-u mogu povezati sa postojećim mestima u bazi GeoNames, dodeljen im je stepen pouzdanosti 1. Rekama je takođe dodeljen stepen pouzdanosti 1, jer su digitalizovane direktno prema Google Maps-u.

Osim pružanja korisnog geografskog imenika, osnovna namena HGC-a bila je da posluži kao ogledno okruženje i primer uključivanja drugih geografskih imenika osmanskog sveta u OOP. Na osnovu stečenog iskustva pokrenut je novi projekat za geolociranje približno 3.000 naselja, reka, rečnih prelaza, brzaka, ostrva, šuma, planina i dolina na kartama Ukrajine iz 17. veka, koje je izradio Guillaume Le Vasseur, sieur de Beauplan. Projekat neposredno podržava istraživanje jednog od glavnih istraživača o pograničju Poljsko-litvanske države i Osmanskog carstva. Šire gledano, ovaj rad odgovara na potrebu za geografskim imenicima osmanskog sveta, koju je istakla inicijativa OpenOttoman (<http://openottoman.org>).
## Autori
Slika 3: Michael i Mark Polczynski

<figure>
<img src="../images/usa_polczynski_authors.jpg" class="align-left" alt="usa_polczynski_authors.jpg" />
<figcaption>Michael i Mark Polczynski</figcaption>
</figure>

Michael Polczynski (<Michael.Polczynski@georgetown.edu>) predaje na Univerzitetu Džordžtaun, gde se bavi ranonovovekovnom istorijom Osmanskog carstva i istočne i srednje Evrope, istorijom pograničja, istorijskom geografijom, diplomatijom i intelektualnom istorijom. Proučava i kasnosrednjovekovnu istoriju Evroazije i evropske emigrante u Osmanskom carstvu u 19. veku, intenzivno radi sa istorijskim GIS-om i vodi nekoliko naučnih zajednica na internetu.

Mark Polczynski (<mark.polczynski@marquette.edu>) penzionisani je član Inženjerskog koledža Univerziteta Market. Trenutno pruža tehničku podršku inicijativi OpenOttoman (openottoman.org), transnacionalnoj digitalnoj saradnji u razvoju, posvećenoj naučnom istraživanju i javnoj istoriji osmanskog sveta.

{{<content-end >}}
