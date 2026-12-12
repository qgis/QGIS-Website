---
HasBanner: false
archived: true
date: 2013-02-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/usa_missouri1.png
title: QGIS kartira istorijske nalaze herpetofaune (u Misuriju, SAD)
type: case-study

---
{{<content-start >}}
# QGIS kartira istorijske nalaze herpetofaune (u Misuriju, SAD)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. februar 2013.</span>
</p>

Projekat herpetološkog atlasa Misurija (MOHAP) pokrenut je 1997. iz želje da se dobiju detaljne karte rasprostranjenosti vodozemaca i gmizavaca Misurija (Sjedinjene Američke Države) koje se lako ažuriraju. Uspostavljena je baza za čuvanje svih potvrđenih lokaliteta, uključujući nalaze objavljene u istorijskoj literaturi i primerke dokumentovane u muzejima. Iz baze se može izraditi niz karata koje za svaku vrstu prikazuju i nalaze na lokalitetima i nalaze po okruzima.

MOHAP ima sajt na adresi <http://atlas.moherp.org/>, koji detaljno opisuje projekat i prikazuje različite statične karte, sve izrađene u QGIS-u. Atlas u PDF formatu za preuzimanje povremeno se izdaje besplatno, u duhu otvorenog pristupa naučnim istraživanjima (Daniel, R.E. and B.S. Edmond. 2012. Atlas of Missouri Amphibians and Reptiles for 2011. \<<http://atlas.moherp.org/pubs/atlas11.pdf>\>). Objavljene karte pomažu terenskim biolozima, stručnjacima za upravljanje zemljištem i drugima da bolje razumeju rasprostranjenost vrsta u Misuriju.

U februaru 2013. baza MOHAP sadržala je 31.495 zapisa o primercima iz 34 muzejske zbirke i 32 izvora istorijske literature, 5.118 dokumentovanih nalaza po okruzima, 6.884 jedinstvena lokaliteta i 12.866 jedinstvenih kombinacija vrste i lokaliteta. Herpetofauna ove savezne države sastoji se od 113 vrsta.
## Generisanje i izvoz statičnih karata
Izrada karata u QGIS-u počinje podacima sačuvanim u nekoliko PostgreSQL tabela, kojima PostGIS dodaje prostorne mogućnosti. Pošto su karte statične i namenjene vebu ili štampanom atlasu, automatski se generišu za svaku vrstu pomoću namenskog QGIS Python dodatka (slike 1 i 2).

<figure>
<img src="../images/usa_missouri1.png" class="align-right" alt="usa_missouri1.png" />
<figcaption>Namenski korisnički interfejs za generisanje i izvoz karata; karte se generišu i izvoze grupno.</figcaption>
</figure>

Konačne karte vrsta imaju jasan i profesionalan izgled (slika 3). Radi boljeg razumevanja rasprostranjenosti vrsta izrađuje se i označava niz osnovnih karata (slika 4). Zahvaljujući načinu upravljanja stilovima u svakom sloju, slojevi osnovnih karata mogu se uz malo dodatnog rada uključiti i u skup karata vrsta.

<figure>
<img src="../images/usa_missouri2.png" class="align-right" alt="usa_missouri2.png" />
<figcaption>Karte se prikazuju kao statične slike.</figcaption>
</figure>

<figure>
<img src="../images/usa_missouri3.png" class="align-right" alt="usa_missouri3.png" />
<figcaption>Karta ekoregiona III nivoa sa oznakama za Misuri i okolne savezne države.</figcaption>
</figure>

## Zaključci
Na početku projekta MOHAP za čuvanje i obradu podataka i izradu karata za objavljivanje korišćeno je nekoliko komercijalnih i vlasničkih alatki. Od 2007. počeli smo da sve delove projekta prebacujemo na softver otvorenog koda. QGIS, zajedno sa PHP-om, PostgreSQL-om, PostGIS-om, Python-om i ReportLab-om, predstavlja oslonac MOHAP-a u otvorenom kodu, omogućavajući projektu i svim podacima da postoje bez vezanosti za vlasnički softver.

QGIS ima ugrađenu podršku za PostGIS i arhitekturu Python dodataka, što je bilo presudno za automatizovano generisanje i izvoz karata. Opsežnu API dokumentaciju koristili smo uz priručnik za razvoj dodataka kako bismo napravili upravo ono što nam je trebalo za automatizaciju. Podrška zajednice takođe je veoma dobra i uključuje ogroman broj deljenih dodataka, već izrađenih i spremnih za upotrebu.

Iako QGIS koristimo u uskom i specifičnom obimu, njegove mogućnosti i proširivost pomoću Python-a više su nego dovoljne za veće i složenije projekte.
## Autor
<figure>
<img src="../images/usa_missouriaut.jpg" class="align-left" height="200" alt="usa_missouriaut.jpg" />
<figcaption>Brian Edmond</figcaption>
</figure>

Ovaj članak je u februaru 2013. priložio Brian Edmond. On je viši sistemski analitičar u Računarskim službama Državnog univerziteta Misurija. Diplomirao je biologiju divljih životinja na Univerzitetu Misurija, a karijeru je proveo na spoju biologije i tehnologije.

{{<content-end >}}
