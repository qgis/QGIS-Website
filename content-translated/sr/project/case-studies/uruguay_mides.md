---
HasBanner: false
archived: true
date: 2016-03-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/uruguay_mides1.png
title: Upotreba QGIS-a u Ministarstvu socijalnog razvoja Urugvaja (MIDES)
type: case-study

---
{{<content-start >}}
# Upotreba QGIS-a u Ministarstvu socijalnog razvoja Urugvaja (MIDES)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. mart 2016.</span>
</p>

## Uvod
Ministarstvo socijalnog razvoja Urugvaja ([MIDES,](http://www.mides.gub.uy/innovaportal/v/4376/3/innova.front/mision) prema skraćenici na španskom) odgovorno je za nacionalne socijalne politike. MIDES je zadužen i za koordinaciju, povezivanje, praćenje, nadzor i evaluaciju planova, programa i projekata u oblastima svoje nadležnosti, kako na sektorskom tako i na teritorijalnom nivou, radi učvršćivanja progresivne redistributivne socijalne politike.

Nacionalna uprava za evaluaciju i praćenje ([DINEM](http://dinem.mides.gub.uy/innovaportal/v/25948/11/innova.front/mision-y-cometidos)) deo je MIDES-a koji nadgleda praćenje i evaluaciju planova, programa, aktivnosti, mehanizama i socijalnih projekata na celoj teritoriji države. DINEM takođe izrađuje i vodi informacije potrebne za unapređivanje njihovog osmišljavanja i sprovođenja.

[Odeljenje za geografiju DINEM-a](http://dinem.mides.gub.uy/innovaportal/v/25507/11/innova.front/departamento-de-geografia) odgovorno je za izradu, upravljanje i analizu geografskih informacija,
## QGIS u Odeljenju za geografiju DINEM-a
Od uspostavljanja Odeljenja za geografiju 2012. nastojimo da u svoj rad uključimo softver otvorenog koda. Posebno je važno upravljanje obimnim terenskim radom, koji podrazumeva približno 40.000 godišnjih poseta socijalno ugroženim domaćinstvima širom zemlje. Cilj je bio formiranje temeljne georeferencirane baze ciljnih domaćinstava radi unapređivanja sprovođenja socijalnih politika. Podaci su naročito prikupljani radi proširenja obuhvata programa novčanih davanja ([\"Asignaciones Familiares -- Plan de Equidad\"](https://www.bps.gub.uy/3540/plan-de-equidad.html) i [\"Tarjeta Uruguay Social\"](http://www.mides.gub.uy/innovaportal/v/55480/3/innova.front/tarjeta-uruguay-social-tus)). Anketni obrazac obuhvata socijalne, stambene i ekološke aspekte.

Logistika neophodna za takav terenski rad uključivala je statističke pakete za upravljanje nastalom bazom podataka, uz intenzivnu upotrebu GIS-a za organizovanje terenskih obilazaka i georeferenciranje prikupljenih podataka.

<figure>
<img src="../images/uruguay_mides1.png" class="align-center" alt="uruguay_mides1.png" />
<figcaption>QGIS na delu: identifikacija kuća u neformalnim naseljima radi sprovođenja terenskog rada</figcaption>
</figure>

Iako je na početku radnog procesa korišćen vlasnički softver, sami zadaci su postepeno nametnuli prelazak na softver otvorenog koda. Kako se proces sve više računarski podržavao, uključivanjem sistema za upravljanje tokom rada i prostorne baze PostGIS, uslovi licenciranja i prednosti slobodnog softvera otvorenog koda (FOSS) podstakli su nas na promenu. Tako smo, sa unapređivanjem QGIS-a, smanjivanjem broja grešaka i dodavanjem funkcija, mogli da zadovoljimo svoje potrebe pomoću njega. Alatke povezane sa PostGIS-om omogućile su radnoj grupi da brzo koordinira zadatke za svakodnevne terenske obilaske, kao i naknadne analize istih terenskih podataka ubrzo po njihovom prikupljanju i digitalizaciji.

<figure>
<img src="../images/uruguay_mides2.png" class="align-center" alt="uruguay_mides2.png" />
<figcaption>QGIS na delu: Montevideo, glavni i najnaseljeniji grad Urugvaja, sa PostGIS slojem planiranih poseta (uglavnom socijalno ugroženim domaćinstvima na periferiji)</figcaption>
</figure>

Pored upravljanja informacijama i sprovođenja terenskog rada, stalno koristimo uobičajene QGIS prostorne alatke za izradu tematskih karata i prostorne analize. Analiziramo i podatke nastale terenskim radom i informacije iz drugih programa ministarstva, a često pomažemo i projektima koji uključuju više ustanova. Pomoću dodatka [\"qgis2web\"](https://plugins.qgis.org/plugins/qgis2web/) uspeli smo da izradimo interaktivne karte koje su postale glavni način predstavljanja rezultata tih istraživanja. One zaposlenima u drugim programima i ustanovama omogućavaju da jednostavnije i efikasnije upravljaju većom količinom informacija nego zbirke statičnih karata, čak i kada ti zaposleni nisu navikli da tumače prostorne podatke.
## Zaključak
QGIS je postao osnovni softver Odeljenja za geografiju DINEM-a. Odlično radi sa velikim datotekama i sarađuje sa PostGIS-om i našim sistemom za upravljanje tokom rada. To nam omogućava odlično upravljanje geografskim podacima, kao i izradu veoma kvalitetnih osnovnih i tematskih karata.

Istovremeno su nam veoma dragocene dodatne mogućnosti koje donose dodaci. Među njima su izvoz preglednika karata „leaflet” i unošenje satelitskih snimaka visoke rezolucije direktno u GIS radni prostor pomoću dodatka „OpenLayers”, radi ručne vektorizacije podataka.

Upravo nam je ta raznovrsnost mogućnosti omogućila razvoj posebnih i istovremeno veoma različitih tehničkih rešenja koja su programima i ustanovama bila potrebna prethodnih godina. Kao što je navedeno u članku, možemo potvrditi da QGIS ispunjava uslove za korišćenje kao desktop GIS u javnoj upravi. Bio je i ključan oslonac pri uspostavljanju veb karte ove ustanove, koja stanovništvu pruža mnogo informacija o socijalnim pitanjima ([SIG MIDES](https://mapas.mides.gub.uy/), WebGIS zasnovan na OpenLayers-u, koji je razvilo IT odeljenje).
## Autori
Guillermo D'Angelo — rukovodilac Odeljenja za geografiju (DINEM-MIDES, Urugvaj). Diplomirani geograf.

Richard Detomasi — savetnik u Odseku za prostornu analizu Odeljenja za geografiju (DINEM-MIDES, Urugvaj). Doktorand društvenih nauka, studije stanovništva. Master savremenih studija Latinske Amerike. Diplomirani antropolog.

Martín Hahn — savetnik u Odseku za prostornu analizu Odeljenja za geografiju (DINEM-MIDES, Urugvaj). Završio srednju školu, trenutno studira geografiju.

Iako su ovaj članak napisala trojica navedenih autora, u opisani proces uključeno je više od stotinu ljudi, pa ovaj rad prvenstveno pripada njima.

Kontakt: <mapas@mides.gub.uy>

{{<content-end >}}
