---
draft: false
sidebar: true
subtitle: ''
title: Česta pitanja
type: page

---
{{<content-start >}}
# Česta pitanja
Ovde prikupljamo odgovore na veoma česta pitanja.
## Korisnička pitanja
### Problemi preuzimanja
Ako pokušavate da preuzmete QGIS, a deluje da se ništa ne dešava, otvorite upravljač preuzimanjima pregledača. Obično je ikona strelice, štoperice ili kružnog grafikona gore desno. Kliknite za napredak ili otkazivanje. Pregledač obično prvo traži mesto čuvanja fajla, a zatim morate sačekati kraj preuzimanja. QGIS instalacioni paketi mogu biti veliki, zavisno od sistema, od nekoliko stotina megabajta do više od gigabajta za Windows MSI, pa budite strpljivi. Zavisno od brzine veze i opterećenja servera preuzimanje može trajati od nekoliko minuta do nekoliko sati.
### Da li moram da doniram da bih preuzeo QGIS?
To je povremena zabluda, ali nije tačna. Doniranje QGIS-u je dobrovoljno. Pri preuzimanju se prikazuje podsetnik za opcionu donaciju, ali možete zatvoriti poruku i nastaviti bez problema. Želimo da QGIS bude dostupan svima bez obzira na finansijski položaj. Ako ga prvi put koristite, prvo ga preuzmite, instalirajte i isprobajte da vidite da li odgovara zadacima. Tek ako vam se dopada i znatno pomaže u poslu ili radu, razmislite o donaciji ili stalnoj podršci članstvom.
### Kako postaviti QGIS pitanje?
Pri postavljanju pitanja na [dopisnim listama]({{< ref "community/organisation/mailinglists" >}}) pružite dovoljno informacija za lako razumevanje problema. Bez jasnog i preciznog pitanja teško je odgovoriti, ili to dugo traje zbog dopunskih pitanja. Navedite:
- po mogućnosti opisni naslov poruke
- tačnu QGIS verziju koju ste koristili
- šta očekujete da dobijete
- ako je primenljivo, šta ste pokušali i koji rezultat dobili
- ako nešto ne radi, dodajte:
  - tačnu grešku, ako je moguće snimak ekrana, trag steka ili kopiju poruke
  - operativni sistem i verziju
  - način instaliranja (OSGeo4W, samostalni instalater, sopstvena izgradnja)
  - kada je prestalo da radi (ponovna ili nova instalacija, ažuriranje sistema, promene projekta)

Što je pitanje preciznije, odgovor može biti brži i tačniji.

{{<rich-box-start icon="💁" layoutClass="tips" mode="html" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Napomena
Za neispravnu funkciju pre slanja poruke pogledajte [QGIS prijave problema](https://github.com/qgis/QGIS/issues). Više informacija na [prijavljivanju grešaka]({{< ref "resources/support/bug-reporting" >}}).

{{<rich-content-end >}}

{{<rich-box-end >}}
### Kako se biraju imena QGIS izdanja?
Posle uspešnog sastanka programera u Cirihu, Švajcarska, odlučili smo da sledeće izdanje bude povezano sa tim mestom. Od tada izdanja nose imena mesta naših sastanaka.
### Mogu li otvoriti ECW fajlove u QGIS-u?
ECW je vlasnički format; uslove upotrebe proverite na [stranici licence](https://supportsi.hexagon.com/s/article/License-for-reading-or-writing-ECW-in-third-party-software). U [GDAL dokumentaciji](https://gdal.org/en/stable/drivers/raster/ecw.html#creation-options-1) pročitajte uključivanje licenciranih mogućnosti za plaćenu verziju. ECW podrška nije podrazumevano uključena u sve binarne QGIS verzije za sve platforme.

**Napomene za platforme:**

***Windows***: Ako koristite Windows i preuzeli ste **instalatere van mreže**, ponuđene dugmadima **Verzija sa dugoročnom podrškom za Windows ({{< param "ltrversion" >}} {{< param "ltrnote" >}})** i **Najnovija verzija za Windows ({{< param "version" >}})**, ECW čitanje uključeno je podrazumevano.

Ako koristite **OSGeo4W mrežni instalater**, ECW podrška instalira se pri brzoj instalaciji. Pri ručnom izboru komponenti uključite paket `gdal-ecw` da biste obezbedili podršku.

***macOS***: DMG fajl dostupan je na [QGIS preuzimanjima](https://qgis.org/download/), sa podrazumevanom ECW podrškom.

***Linux***: Binarni QGIS paketi većine Linux distribucija podrazumevano *ne* uključuju ECW. Rasprave i rešenja za dodavanje podrške dostupni su u različitim izvorima.

Za Ubuntu, na primer, pogledajte:
- [GitHub — GDAL: otvaranje ECW karata u QGIS 3.22](https://github.com/OSGeo/gdal/issues/8239)
- [Reddit — QGIS: problem učitavanja ECW fajla na Ubuntu-u (Linux)](https://www.reddit.com/r/QGIS/comments/icw98f/problem_loading_ecw_file_in_ubuntu_linux/?rdt=54968)
- [GIS Stack Exchange: instaliranje QGIS-a sa ECW podrškom na Ubuntu 20.04](https://gis.stackexchange.com/questions/429214/installing-qgis-with-ecw-support-on-ubuntu-20-04/434980#434980).

### Kako dobiti VPAT / HECVAT / drugi američki obrazac usaglašenosti ili informacije?
Obratite se američkoj korisničkoj grupi, koja razmatra ove teme. Informacije i kontakt: https://www.qgis-us.org
## Pitanja programera
### Mogu li sam da kompajliram QGIS?
Da, kompajliranje iz izvora moguće je na Windows-u, macOS-u i Linux-u. Pročitajte [Izgradnja QGIS-a iz izvornog koda](https://github.com/qgis/QGIS/blob/master/INSTALL.md)
## Informacije za citiranje
### Kako citirati QGIS?
Ako treba da citirate QGIS u radu ili zadatku, koristite najprikladniji način citiranja:

Slede opcije za citiranje celog softverskog projekta, određene korišćene verzije ili dokumentacije radi ponovljivosti:

**QGIS kao softverski projekat koji se razvija, nezavisno od određenog izdanja, pomoću digitalnog identifikatora objekta (konceptualni DOI)**

Koristite konceptualni DOI [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.6139224.svg)](https://doi.org/10.5281/zenodo.6139224) kada
- pominjete QGIS softver uopšteno, na primer u uvodu ili pregledu teme
- opisujete postupke u kojima tačna verzija nije presudna
- citirate QGIS kao dugoročnu istraživačku alatku ili infrastrukturu

Konceptualni DOI uvek upućuje na najnoviju QGIS verziju i pruža stabilnu referencu na projekat tokom vremena.

**Određena QGIS izdanja pomoću digitalnog identifikatora objekta (DOI verzije)**

Svako QGIS izdanje od 3.22.4 (2022) ima sopstveni DOI koji označava tačan arhivirani snimak softvera. Svi DOI-jevi verzija povezani su sa konceptualnim DOI-jem projekta.

Sve DOI-jeve određenih verzija pogledajte na [QGIS Zenodo stranici](https://zenodo.org/search?q=parent.id%3A6139224&f=allversions%3Atrue&l=list&p=1&s=10&sort=version).
- QGIS 4.0.0 [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18889261.svg)](https://doi.org/10.5281/zenodo.18889261)
- QGIS 3.44 LTR [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15705458.svg)](https://doi.org/10.5281/zenodo.15705458)

**Citiranje QGIS projekta uopšteno**

QGIS.org, {{< yeartag >}}. QGIS Geographic Information System. QGIS Association. http://www.qgis.org

**Citiranje priručnika za QGIS programere**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Geographic Information System Developers Manual. QGIS Association. Elektronski dokument: {{< param-link "devcite" >}}

**Citiranje vodiča za QGIS instalaciju**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Geographic Information System Installation Guide. QGIS Association. Elektronski dokument: https://github.com/qgis/QGIS/blob/master/INSTALL.md

**Citiranje QGIS korisničkog vodiča**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Geographic Information System User Guide. QGIS Association. Elektronski dokument: {{< param-link "userguidecite" >}}

**Citiranje dokumentacije QGIS Server-a**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Geographic Information System API Documentation. QGIS Association. Elektronski dokument: {{< param-link "servercite" >}}

**Citiranje dokumentacije QGIS API-ja**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Geographic Information System API Documentation. QGIS Association. Elektronski dokument: {{< param-link "apicite" >}}

**Poželjni format:** [BibTeX](https://en.wikipedia.org/wiki/BibTeX)

Primer BibTeX zapisa:
```
@Manual{QGIS_software,
  title = {QGIS Geographic Information System},
  author = {{QGIS Development Team}},
  organization = {QGIS Association},
  year = {{{< yeartag >}}},
  url = {https://www.qgis.org},
}
```
**Citiranje QGIS rada u časopisu Patterns**
```
@article{graser2025,
  title = {The QGIS project: Spatial without compromise},
  journal = {Patterns},
  volume = {6},
  number = {7},
  pages = {101265},
  year = {2025},
  issn = {2666-3899},
  doi = {https://doi.org/10.1016/j.patter.2025.101265},
  url = {https://www.sciencedirect.com/science/article/pii/S2666389925001138},
  author = {Anita Graser and Tim Sutton and Marco Bernasocchi}
}
```
### Napravio sam kartu QGIS-om, moram li da ga pomenem?
Nije obavezno pominjanje QGIS-a na kartama napravljenim njime. Naravno, dobrodošla je napomena da je karta napravljena u QGIS-u. „Napravljeno pomoću QGIS-a” ili „Karta izrađena slobodnim QGIS softverom otvorenog koda” dobri su primeri.

{{<rich-box-start icon="✋" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Napomena
Ne pišite ©QGIS, jer QGIS nema autorska prava na vaš rad.

{{<rich-content-end >}}

{{<rich-box-end >}}

{{<content-end >}}
