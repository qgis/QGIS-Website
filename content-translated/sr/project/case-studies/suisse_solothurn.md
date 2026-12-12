---
HasBanner: false
archived: true
date: 2009-05-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/suisse_solothurn1.png
title: QGIS u skupu FOSSGIS rešenja uprave kantona Zoloturn u Švajcarskoj
type: case-study

---
{{<content-start >}}
# QGIS u skupu FOSSGIS rešenja uprave kantona Zoloturn u Švajcarskoj
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. maj 2009.</span>
</p>

![](../images/suisse_solothurn1.png)

Kanton Zoloturn pruža usluge i infrastrukturu za 250.000 stanovnika. Kantonalni parlament je 2001. odlučio da pređe sa Windows-a na Linux. Razlozi su bili nezavisnost od jednog dobavljača, podsticanje slobodnog preduzetništva i smanjenje troškova licenci. Zato je kantonalno odeljenje SO!GIS počelo da zadovoljava GIS potrebe više od 3500 zaposlenih primenom FOSSGIS strategije.

Prvi korak bio je uvođenje UMN MapServer-a i izrada klijenta SO!MAP, jednostavnog WebGIS klijenta za svih 3500 zaposlenih. Drugi korak bio je prenos svih prostornih podataka iz shapefile datoteka u prostornu bazu PostGIS. Uvođenje je bilo veoma uspešno, ali je nedostajao desktop GIS jednostavan za korišćenje.

Posle procene različitih desktop GIS rešenja odlučili smo da 2006. koristimo QGIS zajedno sa GRASS-om, kao zamenu za ESRI ArcInfo i ArcView3.

Odluku su odredili sledeći faktori:
- Pošto desktop GIS koristimo u okruženju Linux terminalskog servera, Java nije dolazila u obzir.
- Organizacija projekta u okviru OSGeo-a
- Grafički interfejs preveden na nemački
- Dokumentacija napisana na nemačkom
- Aktivan programer (Marco Hugentobler) u blizini Zoloturna u Švajcarskoj.
- Mogli smo da angažujemo Marca Hugentoblera za razvoj nedostajućih ili nedovoljno razvijenih mogućnosti, poput digitalizacije i pripreme karata za štampu.
- Razvoj aplikacija i dodataka pomoću Python-a
- Rastuća zajednica korisnika
- Veoma aktivna zajednica programera
- Nezavisnost od jednog operativnog sistema

## Gde koristimo QGIS
Za razliku od interaktivnih karata koje pruža UMN MapServer, desktop GIS mora da omogući prilagodljiv pregled prostornih podataka Zoloturna. Više od 50 korisnika svakodnevno radi u desktop GIS-u QGIS. Međutim, mnogi od njih nisu GIS stručnjaci. Žele da prikazuju i/ili prikupljaju prostorne podatke putem intuitivnog korisničkog interfejsa.

Jedno od najvažnijih pitanja pri korišćenju desktop GIS-a glasi: „Kako da iz skladišta prostornih podataka PostGIS dobijem potrebne informacije?” Pošto naši krajnji korisnici ne poznaju modele podataka i unutrašnju strukturu prostorne baze, nismo mogli da im ponudimo samo neposrednu vezu sa PostGIS bazom. Imamo bazu metapodataka SO!DATA, koja čuva opise svih produkcionih podataka.

SO!DATA sadrži razumljiv pregled modela podataka, pa korisnik koji nije GIS stručnjak može u toj bazi da pronađe potrebne informacije.

<figure>
<img src="../images/suisse_solothurn2.png" class="align-right" alt="suisse_solothurn2.png" />
<figcaption>Dodatak „SO!GIS Layer”, razvijen u kantonu Zoloturn</figcaption>
</figure>

Da krajnji korisnici ne bi morali direktno da rade sa PostGIS vezama i dijalozima za izbor tabela, razvijen je dodatak u Python-u. Zove se „SO!GIS Layer” (videti sliku 1). Dodatak se povezuje sa PostGIS skladištem SO!GIS, preuzima iz SO!DATA informacije o svim objavljenim slojevima prostornih podataka i pruža grafički interfejs za pronalaženje potrebnih slojeva. Uz ovu infrastrukturu korisnici su zadovoljni — mogu na svoj način da pripreme geoobradu, uređivanje i raspored karata.

<figure>
<img src="../images/suisse_solothurn3.png" class="align-right" alt="suisse_solothurn3.png" />
<figcaption>Dodatak „SO!GIS Suche”, razvijen u kantonu Zoloturn</figcaption>
</figure>

Još jedan potreban QGIS dodatak koji smo izradili zove se „SO!GIS Suche”. On omogućava pretraživanje lokacija, poput naselja, adresa ili katastarskih parcela (videti sliku 2). Tako korisnik veoma lako može da pređe na područje koje ga zanima.

Trenutno se razvija mnogo drugih dodataka. Oni će podržati obradu podataka, analizu i kartiranje u različitim projektima. Dodaci u razvoju obuhvataju teme poput prirodnih rezervata, zaštite zemljišta, provere katastarskih podataka, upravljanja kriznim situacijama, napuštenih lokacija i drugih oblasti.
## Zaključak
Danas možemo reći da je izbor QGIS-a bio ispravna odluka. QGIS pruža većinu mogućnosti koje naši korisnici traže. Razvoj onih koje nedostaju kanton Zoloturn ugovara sa komercijalnim pružaocima podrške. PyQgis i PyQt pružaju odlične mogućnosti za jednostavan interni razvoj aplikacija zasnovanih na QGIS-u. Ogromna prednost je neograničen broj instalacija. Svako kome je QGIS potreban može da ga koristi bez ograničenja. Radi podsticanja razvoja QGIS-a, kanton Zoloturn od 2007. godišnje ulaže približno \$30,000. To je mnogo efikasnije i usmerenije na cilj od plaćanja podrške kroz netransparentni sistem našeg prethodnog dobavljača softvera. Pored upotrebe FOSSGIS-a, kanton Zoloturn besplatno objavljuje javne prostorne podatke putem veb portala SO!ONLINE.
## Autor
<figure>
<img src="../images/suisse_solothurnaut.jpg" class="align-left" height="200" alt="suisse_solothurnaut.jpg" />
<figcaption>Horst Düster</figcaption>
</figure>

Ovaj članak je u maju 2009. priložio dr Horst Düster. On je GIS koordinator Odeljenja za geoinformacije kantona Zoloturn u Švajcarskoj.

{{<content-end >}}
