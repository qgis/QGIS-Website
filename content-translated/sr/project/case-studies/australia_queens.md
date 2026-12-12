---
HasBanner: false
archived: true
date: 2011-01-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/australia_queens1.jpg
title: QGIS i GRASS u kartiranju opasnosti od požara rastinja za lokalnu upravu
type: case-study

---
{{<content-start >}}
# QGIS i GRASS u kartiranju opasnosti od požara rastinja za lokalnu upravu
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. januar 2011.</span>
</p>

## Uvod
Regionalni savet Southern Downs (SDRC) mala je do srednje velika lokalna uprava u jugoistočnom Kvinslendu, u Australiji. Područje saveta, naročito južni deo, trpi velike požare rastinja. Oni predstavljaju stvarnu i neposrednu pretnju stanovnicima i vlasnicima zemljišta u regionu Southern Downs i već su izazvali gubitke života i imovine.

Ovaj projekat omogućiće savetu i stanovništvu regiona bolju svest o riziku i kvalitetnije odlučivanje u budućnosti.

![](../images/australia_queens1.jpg)
## Projekat
Pošto požari rastinja nisu problem samo SDRC-a nego celog Kvinslenda, državna uprava zahteva da svaka lokalna uprava utvrdi opasnost od požara na svom području u skladu sa Državnom politikom planiranja 1/03 o ublažavanju štetnih posledica poplava, požara rastinja i klizišta \[1\]. Takav posao obično bi radili konsultanti, ali ga je savet sam obavio kombinovanjem QGIS-a i GRASS-a.

GIS deo projekta podeljen je u šest glavnih koraka
- Procena i kartiranje nagiba
- Procena i kartiranje ekspozicije
- Procena i kartiranje vegetacije
- Kombinovanje ocena radi utvrđivanja stepena opasnosti od požara rastinja
- Terenska provera i kvalitativna procena
- Konačne karte

## Korišćenje QGIS-a i GRASS-a
![](../images/australia_queens2.jpg)

Izabran je QGIS sa dodatkom GRASS jer je pružao potrebne alate, a njihova povezanost olakšavala je obradu rasterskih karata i smislen prikaz korisnicima. SDRC kao glavni GIS koristi MapInfo, ali njegovi dodaci nisu bili jednako moćni kao GRASS GIS za rastersku obradu.

Dodatak GRASS u QGIS-u korišćen je za uvoz izohipsi sa ekvidistancijom od 5 metara za ceo region u GRASS, gde su pomoću r.surf.contour pretvorene u rastersku kartu reljefa. Zatim su iz nje pomoću r.slope.aspect napravljene karte nagiba i ekspozicije. Različitim rasponima nagiba i ekspozicije dodeljene su kategorije i ocene opasnosti. I vegetacijskim područjima dodeljene su različite ocene rizika. Sve dobijene rasterske karte kombinovane su pomoću mapcalc i dodeljena im je konačna ocena opasnosti. Ocene rizika zatim su podeljene u tri glavne kategorije: visoku, srednju i nisku.

Završni deo postupka bila je terenska provera preko vatrogasne službe za ruralna područja. Nakon pregleda, QGIS je korišćen za štampanje konačnih karata za predstavljanje.

Pošto se sve naredbe GRASS-a mogu izvršavati iz komandne linije, zabeležene su sve naredbe potrebne za izradu karata opasnosti od požara, radi dokumentovanja i eventualne ponovne izrade karata u budućnosti.
## Zaključak
QGIS je zajedno sa dodatkom GRASS pružio odlično iskustvo i konačan rezultat savetu koji je sam kartirao opasnosti od požara. Dodatak nudi veoma jednostavan interfejs za GRASS kroz QGIS. Pošto QGIS izvorno otvara rasterski format GRASS-a, povezivanje je nesmetano, a karte se lako izrađuju.

Projekat je 2010. dobio podsticajnu nagradu na dodeli nagrada za prostorno planiranje australijskog Instituta za planiranje u Kvinslendu \[2\]
## Референце
- \[1\] <http://www.emergency.qld.gov.au/publications/spp/>
- \[2\] <http://digital.crowtherblayne.com.au/default.aspx?xml=crowther_pia.xml>

## Autor
<figure>
<img src="../images/australia_queensaut.jpg" class="align-left" height="200" alt="australia_queensaut.jpg" />
<figcaption>Nathan Woodrow</figcaption>
</figure>

Članak je u januaru 2011. pripremio Nathan Woodrow. Nathan je GIS službenik u Regionalnom savetu Southern Downs i studira prostorne nauke na dvogodišnjim studijama Univerziteta Južnog Kvinslenda

{{<content-end >}}
