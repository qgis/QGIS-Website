---
HasBanner: false
archived: false
date: '2025-06-08'
draft: false
featured: true
section: project
sidebar: true
thumbnail: images/portugal_trees_inventory3.webp
title: Korišćenje QGIS-a i Mergin Maps-a za izradu katastra gradskog drveća u Portugalu
type: case-study

---
{{<content-start >}}
# Korišćenje QGIS-a i Mergin Maps-a za izradu katastra gradskog drveća u Portugalu
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>8. jun 2025.</span>
</p>

NaturalGIS \[<https://www.naturalgis.pt>\] je portugalska kompanija specijalizovana za geografske informacione sisteme (GIS), sa posebnim naglaskom na tehnologije QGIS i PostGIS. Njena osnovna delatnost obuhvata tehničku podršku, obuku i razvoj prilagođenih GIS rešenja, uključujući WebGIS platforme i QGIS dodatke.

Mergin Maps \[<https://merginmaps.com>\] je platforma za prostorne podatke koja omogućava terensko prikupljanje i sinhronizaciju podataka pomoću QGIS-a. Njena osnovna delatnost je pružanje alatki za mobilno kartiranje bez internet veze i zajednički GIS rad. Servis se široko koristi u praćenju životne sredine, telekomunikacijama, poljoprivredi i upravljanju imovinom.

Portugalska vlada je 2021. usvojila zakon o upravljanju drvećem u urbanim područjima koji zahteva da opštine objave popis svih stabala na javnom gradskom zemljištu. NaturalGIS koristi QGIS i Mergin Maps za terensko prikupljanje podataka i izradu katastra gradskog drveća u nekoliko portugalskih opština, među kojima su Mação, Palmela, Lourinhã i Soure. Kombinacija QGIS-a i Mergin Maps-a omogućava izradu prilagođene strukture podataka koja ispunjava zahteve propisa i istovremeno pruža jednostavan mobilni interfejs kojim i korisnici bez tehničkog predznanja mogu prikupiti tačne terenske podatke.

<figure>
  <img src="../images/portugal_trees_inventory1.webp" class="align-right" alt="Simple user interface makes Mergin Maps easy to use for non-technical users" />
  <figcaption>Jednostavan interfejs olakšava korišćenje Mergin Maps-a korisnicima bez tehničkog predznanja</figcaption>
</figure>

## Projektovanje popisa drveća u skladu sa propisima pomoću QGIS-a
Propis nalaže prikupljanje sledećih informacija za svako stablo na opštinskom zemljištu:
- Vrsta ili druga posebna kategorija
- Dimenzije (ukupna visina, prečnik itd.)
- Približna starost
- Zdravstveno stanje
- Geografski položaj
- Razlozi za status zaštite (ako postoje)

Radi potvrde pravilne identifikacije stabala fotografišu se i deblo, grane, lišće i eventualni plodovi ili šišarke. Prikupljaju se i dodatni podaci, poput vrste zemljišta na kome je stablo posađeno, sistema za navodnjavanje, veličine krošnje, znakova bolesti, oštećenja ili nepovoljnih uslova i drugih informacija.

Projekat je osmišljen u QGIS-u, a podaci su smešteni na sopstvenom serveru sa instaliranim izdanjem Mergin Maps Community Edition (CE), verzijom Mergin Maps-a objavljenom pod licencom GNU AGPL-3.

U podešavanju projekta korišćena je uslovna vidljivost i vidžeti za prilaganje fotografija. Zbog velikog broja fotografija potrebnih za projekat, upotrebljena je mogućnost Mergin Maps-a koja ograničava preuzimanje fotografija na svakom uređaju. Radi dodatne uštede prostora na uređajima, svakodnevno je pokretana skripta koja pomoću Mergin Maps CLI alatki (interfejsa komandne linije) uklanja fotografije iz projekta i čuva ih na veb serveru. Veza do fotografije zatim je čuvana u namenskom polju sloja popisa, što je omogućilo njen pregled u aplikaciji.

<figure>
  <img src="../images/portugal_trees_inventory2.webp" class="align-right" alt="Mobile forms were set up in QGIS project and transferred to Mergin Maps" />
  <figcaption>Mobilni obrasci podešeni su u QGIS projektu i preneti u Mergin Maps</figcaption>
</figure>

## Prikupljanje podataka prilagođeno mobilnim uređajima
Podatke su u svakoj opštini prikupljali timovi od dva do četiri terenska popisivača. U proseku su obično uspevali da prikupe podatke za oko 150 stabala dnevno. Interfejs Mergin Maps-a prilagođen mobilnim uređajima omogućio je korisnicima bez tehničkog predznanja da brzo savladaju metode prikupljanja podataka.

Kada bi tim završio početni popis, sprovodio je primopredaju uz obuku lokalnog opštinskog tima za upravljanje projektom u QGIS-u i ažuriranje podataka u aplikaciji prema potrebi. Upotreba QGIS-a i Mergin Maps-a obezbedila je tačno i blagovremeno prikupljanje podataka za katastar drveća.

<figure>
  <img src="../images/portugal_trees_inventory3.webp" class="align-right" alt="The QGIS project used for the inventory" />
  <figcaption>QGIS projekat korišćen za popis</figcaption>
</figure>

## Autor
Giovanni Manghi, diplomirani biolog, suvlasnik je i tehnički direktor kompanije NaturalGIS u Evori u Portugalu.

{{<content-end >}}
