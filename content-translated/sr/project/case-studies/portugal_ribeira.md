---
HasBanner: false
archived: true
date: 2012-07-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/portugal_ribeira1.png
title: QGIS i GRASS za modelovanje ekoloških koridora za vukove na severu Portugala
type: case-study

---
{{<content-start >}}
# QGIS i GRASS za modelovanje ekoloških koridora za vukove na severu Portugala
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. jul 2012.</span>
</p>

Iberijski vuk je podvrsta sivog vuka koja postoji samo na severu Portugala i Španije, uz male izolovane grupe južno od reke Duro. Tokom prošlog veka doživeo je veliko opadanje brojnosti i areala, pa je u Španiji „ranjiva”, a u Portugalu „ugrožena” vrsta. Danas u Portugalu ima samo oko 300 vukova, zbog intenzivnog progona i uništavanja i fragmentacije staništa.

<figure>
<img src="../images/portugal_ribeira1.png" class="align-right" alt="portugal_ribeira1.png" />
<figcaption>Područje istraživanja u Portugalu</figcaption>
</figure>

Ribeira de Pena je opština u okrugu Vila Real na severu Portugala. To je ruralna opština koju odlikuju poljoprivreda, pašnjačko stočarstvo, šume, planine, doline i raznovrsna fauna, uz malu gustinu stanovništva, što vukovima pruža sklonište i hranu. Smeštena u prelaznom području između surovog, planinskog Trás-os-Montes-a i zelenog Minjo-a, Ribeira de Pena je jedna od opština koje mogu služiti kao ekološki koridor između područja veće koncentracije vukova na severu i manje koncentracije na jugu.

Počela sam da koristim GIS softver tokom studija biologije, a još češće tokom izrade master rada. U to vreme uglavnom sam koristila vlasnički softver. Posle završetka master studija izgubila sam pristup tom softveru.

U međuvremenu sam zakoračila u novi svet Linux-a. Potom su me zamolili da istraživačima pomognem u modelovanju ekoloških koridora za vukove u opštini Ribeira de Pena pomoću GIS-a, pošto nikada nisu radili sa takvim softverom. Kako sam već koristila Linux umesto Windows-a, prvi problem bio je izbor programa. Tada sam čula za QGIS i odlučila da ga isprobam, iako je delovao veoma jednostavno i nepotpuno u poređenju sa onim što sam poznavala. Brzo sam shvatila koliko sam pogrešila i oduševila se njegovim analitičkim mogućnostima, naročito integracijom sa GRASS-om.

Za modelovanje ekoloških koridora koristili smo QGIS sa dodatkom GRASS. Upotrebili smo različite geografske informacije zajedno sa podacima o prisustvu vrste. Evo samo nekih funkcija QGIS-a i GRASS-a korišćenih u ovom slučaju:
- dodatak Interpolation u QGIS-u: za izradu digitalnog modela visina
- r.watershed u GRASS-u: za izdvajanje vodotokova iz DEM-a
- r.grow.distance u GRASS-u: generiše rasterski sloj karte rastojanja do objekata u ulaznom sloju
- r.reclass u GRASS-u: za reklasifikaciju slojeva karte
- r.slope.aspect.slope u GRASS-u: za izračunavanje nagiba iz DEM-a
- r.mapcalculator u GRASS-u: za jednostavne proračune algebre karata
- r.cost.coord u GRASS-u: izrađuje rastersku kartu kumulativnog troška kretanja između različitih geografskih lokacija na ulaznoj rasterskoj karti čije vrednosti kategorija ćelija predstavljaju trošak
- r.drain u GRASS-u: prati tok kroz model visina na rasterskoj karti — ova alatka korišćena je za izradu koridora

Ovim radom dobili smo kartu potencijalnih ekoloških koridora za vuka u opštini Ribeira de Pena. To su područja koja stručnjaci opštinske uprave treba da uzmu u obzir pri planiranju mera zaštite vrste. Ovi koridori su izuzetno važni jer mogu povezati ugrožene čopore vukova u južnom delu okruga Vila Real sa onima na severu, koji su povezani sa znatno stabilnijim populacijama iz područja Peneda-Gerês i Španije. Posebno su važni koridori koji prolaze kroz naseljena područja, poput sela i gradova, i preko puteva. Ta područja treba smatrati ključnim za zaštitu vuka i u njima primeniti mere za smanjenje uticaja čoveka na ovu vrstu.

<figure>
<img src="../images/portugal_ribeira2.png" class="align-right" style="width:100.0%" alt="portugal_ribeira2.png" />
<figcaption>Ekološki koridori i ključna područja za zaštitu vukova na severu Portugala.</figcaption>
</figure>

## Zaključak
I QGIS i dodatak GRASS veoma su intuitivni, sa pristupačnim interfejsom i svim osnovnim funkcijama za većinu analiza. Prema mom iskustvu, QGIS i GRASS rade jednako dobro kao vlasnički programi koje sam najbolje poznavala sa fakulteta. Velika prednost je što su slobodan softver otvorenog koda, koji se može koristiti na svakom računaru ili laptopu bez licenci, stalno se unapređuje i, što je najvažnije, omogućava doprinos razvoju i/ili ukazivanje programerima na potrebne funkcije.

Prelazak na Linux, a zatim na QGIS i GRASS, bio je jedna od mojih najboljih odluka. Iako možda nešto nedostaje, to se ubuduće lako može rešiti sa programerima. Ne žalim zbog svoje odluke i savetujem svima da ih koriste.
## Autor
<figure>
<img src="../images/portugal_ribeiraaut.png" class="align-left" height="200" alt="portugal_ribeiraaut.png" />
<figcaption>Monica Almeida</figcaption>
</figure>

Ovaj članak je u julu 2012. priložila Monica Almeida. Ona je biolog koji se bavi zaštitom prirode i radi u nevladinoj organizaciji na očuvanju vuka u Portugalu.

{{<content-end >}}
