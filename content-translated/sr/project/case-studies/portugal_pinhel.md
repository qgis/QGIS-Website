---
HasBanner: false
archived: false
date: 2015-01-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/portugal_pinhel1.jpg
title: QGIS i kartiranje rizika od šumskih požara u Portugalu
type: case-study

---
{{<content-start >}}
# QGIS i kartiranje rizika od šumskih požara u Portugalu
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. januar 2015.</span>
</p>

Portugal su pogađali veliki požari koji su izazivali ogromne gubitke, ne samo ekološke već i ekonomske i društvene. Da bi se suočila sa tim rizikom, portugalska vlada je pre nekoliko godina, preko Nacionalne uprave za šume (AFN), odlučila da pri lokalnim samoupravama osnuje stručne službe koje, između ostalog, moraju da pripremaju opštinske planove zaštite od šumskih požara i operativnog reagovanja.

Radi podrške izradi tih dokumenata, AFN je obezbedio stručne vodiče sa metodologijom za izračunavanje i kartiranje opasnosti i rizika od šumskih požara. Ponuđena su i uputstva za primenu te metodologije pomoću vlasničkog softvera. Međutim, troškovi nabavke i licenciranja tog softvera nepriuštivi su većini manjih lokalnih uprava, pa je odlučeno da se izradi i objavi vodič sa metodologijom za kartiranje opasnosti i rizika isključivo pomoću slobodnog softvera otvorenog koda \[<http://goo.gl/TSv2E>\].

Predloženo je korišćenje sledećeg skupa softvera: QGIS, GRASS GIS, gvSIG i biblioteke GDAL/OGR. Vodič opisuje sve zadatke geoobrade neophodne za izradu planova zaštite od šumskih požara i operativnog reagovanja, prema metodologiji AFN-a. Veliki deo zadataka urađen je u QGIS-u, a prostorne analize rasterskih podataka u GRASS-u. gvSIG je korišćen za mrežnu analizu uz proširenje Network Analysis, dok su biblioteke GDAL/OGR služile za transformacije između koordinatnih referentnih sistema.

Posle opsežnog niza provera metodologije i tri godine stvarne primene pri pripremi operativnog plana za opštinu Pinhel, može se reći da predložena alternativna rešenja omogućavaju zamenu vlasničkog softvera koji se obično koristi za ovaj zadatak, uz brojne prednosti. Provera rezultata pokazuje da je, uprkos relativnoj jednostavnosti konceptualnog modela, njegova moć predviđanja veoma dobra i da primena modela u softveru otvorenog koda ne utiče negativno na rezultate, naprotiv.
> ![](../images/portugal_pinhel1.jpg)

<figure>
<img src="../images/portugal_pinhel2.jpg" class="align-right" alt="portugal_pinhel2.jpg" />
<figcaption>Karte opasnosti i rizika od šumskih požara za Pinhel, izrađene softverom otvorenog koda.</figcaption>
</figure>

U drugoj fazi pokušali smo da ubrzamo proces korišćenjem modela za uspostavljanje toka rada koji izvršava veliki broj zadataka gotovo bez ljudske intervencije. Ta faza se uglavnom sastojala od automatizacije celokupnog postupka opisanog u praktičnom vodiču nastalom u prvoj fazi. Takva automatizacija mogla bi da skrati nekoliko sati intenzivnog rada stručnjaka koji svake godine izrađuje planove zaštite šuma na svega nekoliko minuta, pri čemu se ljudska intervencija svodi na izbor ulaznih podataka i mesta za čuvanje izlaznih podataka.

<figure>
<img src="../images/portugal_pinhel3.png" class="align-right" alt="portugal_pinhel3.png" />
<figcaption>Interfejs Sextante modela za izračunavanje verovatnoće opasnosti od šumskih požara.</figcaption>
</figure>

U sprovođenju druge faze koristili smo Python verziju softvera Sextante, koja je integrisana u QGIS i objedinjuje veliki broj nezavisnih aplikacija (GRASS GIS, SAGA GIS, OTB, R, GDAL/OGR, Pymorph, LASTools, Python skripte itd.) u jedinstvenom interfejsu, pružajući korisnicima QGIS-a ogroman skup alatki za geoobradu. Osim integracije tih aplikacija u QGIS, Sextante ima alatku za izradu modela koja koristi module bilo kog od objedinjenih programa. Zato smo napravili model za automatizaciju izrade karata opasnosti i rizika od šumskih požara, koristeći alatke GRASS, SAGA, fTools i MMQGIS.

<figure>
<img src="../images/portugal_pinhel4.png" class="align-right" alt="portugal_pinhel4.png" />
<figcaption>Deo modela razvijenog za automatizaciju izrade karata opasnosti i rizika od šumskih požara.</figcaption>
</figure>

Dosadašnji rezultati veoma su obećavajući, jer je već moguće automatski izraditi karte opasnosti i rizika \[2\]. Pošto je Python verzija Sextante-a još veoma nova i intenzivno se razvija, postoje problemi koje je potrebno ispraviti da bi se modeli dovršili. To će se svakako dogoditi veoma brzo, s obzirom na zamah projekta Sextante. U narednom radu nameravamo da automatizujemo i primenu simbolike na rezultate, kao i pripremu konačnih rasporeda u QGIS uređivaču za štampu, spremnih za izvoz i/ili štampanje. Kada završimo drugu fazu i sprovedemo dovoljno provera za potvrdu dobijenih rezultata, nameravamo da model učinimo slobodno i besplatno dostupnim.
## Zaključci
Ispitana alternativna rešenja pokazala su izuzetan kvalitet i omogućila sve operacije preporučene u stručnim vodičima Nacionalne uprave za šume, u mnogim slučajevima efikasnije od vlasničkog softvera. Što se tiče jednostavnosti korišćenja, uočeno je da ovaj softver ni na koji način nije složeniji od vlasničkog. Zahteva samo bolje tehničko poznavanje primenjenih modela i algoritama, koji zauzvrat pružaju veći stepen slobode i omogućavaju istraživanje i fino prilagođavanje modela svakoj konkretnoj situaciji. Postupak kartiranja opasnosti i rizika od šumskih požara isključivo pomoću softvera otvorenog koda potpuno je razrađen posle višegodišnjih provera i primene u opštini Pinhel.

To što se softver otvorenog koda zasniva na standardima i podržava većinu otvorenih formata podataka omogućava potpunu interoperabilnost programa, pa korisnik u svakom trenutku može da izabere najprikladniji. Iako naš predlog obuhvata određeni skup softvera, ništa ne sprečava njegovu zamenu nekim od brojnih drugih slobodnih rešenja otvorenog koda za prostorne podatke. Ipak, QGIS se sve više izdvaja kao najpotpunije, najstabilnije i najjednostavnije FOSS4G rešenje, sa veoma dinamičnim razvojem, brzim ispravljanjem grešaka i gotovo svakodnevnim uvođenjem novih dodataka koji donose posebne funkcije za najrazličitije oblasti rada.
## Autor
<figure>
<img src="../images/portugal_pinhelaut.png" class="align-left" height="200" alt="portugal_pinhelaut.png" />
<figcaption>Pedro Venâncio</figcaption>
</figure>

Pedro Venâncio je diplomirao geologiju, završio poslediplomske studije slobodnog softvera i stekao master diplomu iz geografskih informacionih sistema. Radio je kao istraživač u Centru za geofiziku Univerziteta u Koimbri i Nacionalnoj laboratoriji za građevinarstvo, a trenutno rukovodi službom za kartografiju i geografske informacione sisteme opštine Pinhel.

{{<content-end >}}
