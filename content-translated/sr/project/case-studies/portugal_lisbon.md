---
HasBanner: false
archived: true
date: 2012-01-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/portugal_lisbon1.jpg
title: Korišćenje QGIS-a za kartiranje područja ključnih za biodiverzitet i usluge
  ekosistema (HABEaS)
type: case-study

---
{{<content-start >}}
# Korišćenje QGIS-a za kartiranje područja ključnih za biodiverzitet i usluge ekosistema (HABEaS)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. januar 2012.</span>
</p>

HABEaS — Hotspot Areas for Biodiversity and Ecosystem Services je geografski informacioni sistem na internetu (WebGIS), koji su izradili [Centar za primenjenu ekologiju](http://www.isa.utl.pt/ceabn/content/2/123/homepage) ([Instituto Superior de Agronomia](http://www.isa.utl.pt/home/), Tehnički univerzitet u Lisabonu), Svetski fond za prirodu (WWF) i Faunalia.

Glavni cilj ove platforme je da omogući slobodan pristup širokom spektru podataka o biodiverzitetu i uslugama ekosistema Sredozemnog basena, koji su bili rasuti po brojnim javnim i privatnim organizacijama. Trenutno HABEaS WebGIS obuhvata jug Portugala, ali će do kraja 2012. ili početka 2013. biti proširen na sever Portugala i Tuzlanski kanton u Bosni i Hercegovini. Dugoročno želimo da ovu alatku proširimo na ceo Sredozemni basen.

![](../images/portugal_lisbon1.jpg)

Pošto je glavni cilj ove alatke da podstakne slobodan i lak pristup informacijama o biodiverzitetu i uslugama ekosistema, odlučili smo da koristimo isključivo slobodan softver otvorenog koda, koji svaka osoba ili organizacija može koristiti bez obzira na lokaciju i finansijska ograničenja. Sajt na kome je dostupan HABEaS WebGIS nalazi se na serveru sa Debian Linux-om i izrađen je pomoću Drupal CMS-a. Za čuvanje podataka korišćen je PostgreSQL/PostGIS, a QGIS je služio za obradu i analizu GIS podataka dobijenih od različitih organizacija. Koristili smo i izvorne QGIS alatke i alatke GRASS GIS-a i SAGA GIS-a kroz dodatak GRASS i panel alatki SEXTANTE.

![](../images/portugal_lisbon2.jpg)

WWF je geografske informacije iz HABEaS-a koristio i za podršku prepoznavanju šuma visoke vrednosti za očuvanje (HCVF) na jugu Portugala, što je obavezan korak za vlasnike zemljišta koji žele da njihove šume dobiju sertifikat Saveta za odgovorno upravljanje šumama (FSC).

![](../images/portugal_lisbon3.jpg)

Da bismo utvrdili koje su vrednosti za očuvanje zastupljene na svakom posedu, koristili smo modelar SEXTANTE za izradu skripte koja preseca sve HABEaS slojeve sa granicama poseda. Istom alatkom uspeli smo da napravimo i skriptu koja automatski izračunava količinu ugljenika trenutno uskladištenog na svakom posedu.

![](../images/portugal_lisbon4.jpg)
## Zaključci
QGIS je jednostavan za korišćenje i ima veoma moćne mogućnosti geoobrade. Integracija alatki GRASS GIS-a i SAGA GIS-a kroz panel alatki SEXTANTE omogućila nam je sprovođenje brojnih složenih prostornih analiza i njihovo povezivanje u tok rada pomoću modelara SEXTANTE. Bilo je veoma lako i izraditi kvalitetne karte pomoću novog uređivača za štampu i izvesti ih u SVG formatu radi dalje obrade u Inkscape-u, moćnom uređivaču vektorske grafike otvorenog koda.

Uopšteno govoreći, naše iskustvo sa QGIS-om veoma je pozitivno: softver radi nesmetano, a zajednica je veoma aktivna i spremna da pomogne. Greške se obično otklanjaju ubrzo nakon što ih korisnici prijave, a QGIS programeri uvek su voljni da saslušaju potrebe i predloge krajnjih korisnika.
## Autor
<figure>
<img src="../images/portugal_lisbonaut.jpg" class="align-left" height="200" alt="portugal_lisbonaut.jpg" />
<figcaption>Filipe Dias</figcaption>
</figure>

Filipe Dias je doktorand u Centru za primenjenu ekologiju (Instituto Superior de Agronomia, Tehnički univerzitet u Lisabonu) i konsultant Mediteranskog programa Svetskog fonda za prirodu (WWF).

{{<content-end >}}
