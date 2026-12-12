---
HasBanner: false
archived: true
date: 2015-02-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/europe_lynx1.png
title: Analiza staništa risa u Južnim Karpatima
type: case-study

---
{{<content-start >}}
# Analiza staništa risa u Južnim Karpatima
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. februar 2015.</span>
</p>

Studija slučaja koja studentima približava osnove modeliranja staništa divljih životinja pomoću otvorenih podataka.
## Uvod
Suočena prvi put sa GIS modeliranjem, radna grupa studenata osnovnih studija šumarstva Univerziteta za održivi razvoj u Ebersvaldu (HNEE) istražila je literaturu o pogodnosti staništa i ponašanju evroazijskog risa (*Lynx lynx*). U modulu „Primenjeni GIS u upravljanju prirodnim resursima”, pod vođstvom prof. Munda, studenti su brzo uočili složenost teme, naročito prilagodljivost vrsta promenama okruženja. Pošto je malo istraživanja rumunskih staništa risa objavljeno na engleskom, projekat smo nastavili isključivo na osnovu slobodno dostupnih skupova podataka i softvera otvorenog koda, sa ciljem sticanja konceptualnog znanja o modeliranju staništa, usavršavanja rada sa često korišćenim alatima QGIS-a i izrade **osnovnog ekspertskog modela**.
## Metodologija
Svi prikupljeni podaci obrađeni su u QGIS-u 2.6 i 2.8, projektovani u ETRS89 / ETRS-LAEA i sačuvani prema direktivi INSPIRE kako bi odgovarali standardima EU. Definisan je opšti **diskretni indeks težina** i primenjen na sve ulazne podatke.

<figure>
<img src="../images/europe_lynx1.png" alt="europe_lynx1.png" />
<figcaption>Slika 1: Radni tok — ekspertski model staništa risa</figcaption>
</figure>

**Opis radnog toka**
- Područje od interesa \[koraci I–II\]: Na osnovu izabranih nacionalnih parkova i dodatog pojasa od 10 kilometara napravljen je minimalni obuhvatni pravougaonik \[α\], a zatim odsečen granicom reke Dunav (izvedenom iz Corine Land Cover 2006). Dodatni alati za odsecanje \[β\] primenjeni su na sve ostale podatke kao početni pripremni korak (slika 2)
- Model pogodnosti zemljišnog pokrivača \[korak IX\]: \[γ\] Ulazi III i IV pretvoreni su u shapefile datoteke ugrađenom funkcijom #Polygonize. Podaci Corine Landcover (2006) reklasifikovani su kalkulatorom polja radi grupisanja klasa korišćenja zemljišta i dodele odgovarajućih vrednosti indeksa. Slično su obrađeni podaci Hansen Forestcover (2000), uz izdvajanje samo područja sa pokrivenošću od najmanje 75%. Podmodel IX napravljen je funkcijama #Merge Shapes za spajanje III i IV i #Rasterize

*Napomena: Klase zemljišnog pokrivača grupisane su prema mogućem prisustvu risa i ljudskim aktivnostima. Iako su starijeg porekla, podaci o šumskom pokrivaču uključeni su radi pokazivanja poboljšanja staništa i kao opšti primer povezivanja prostornih skupova podataka*
- Model pogodnosti staništa \[korak X\]: \[δ\] Indeks pogodnosti nadmorske visine izveden je iz AsterDEM 2.0 \[VI\] i zajedno sa indeksom gustine naseljenosti \[V\] uključen u konačni model pogodnosti staništa (slika 3) pomoću funkcije #Raster calculator

```
    Cover Suitability Model * Population Density Index * Elevation Suitability Index
```
*Napomena: Određivanje šume (\>= 75% pokrivenosti) kao najpogodnijeg staništa i upotreba visinskih podataka za smanjenje indeksa iznad pretpostavljene gornje granice šume konceptualno su povezani sa staništem jelena kao glavnog plena*
- Model potencijalne dostupnosti lovcima \[korak XI\]: Alatom #Terrain analysis \[ε\] iz DEM-a je izveden sloj nagiba i kombinovan \[η\] sa slojem udaljenosti od puteva, dobijenim obradom rasterizovanih puteva OSM-a funkcijom #Proximity i dodelom vrednosti indeksa pomoću #Reclassify grid values

```
                          Slopelayer
    Road distance * ( 1 + ----------- )
                             100
```
- Model vrednosti za zaštitu \[korak XII\]: Rezultat funkcije #Raster calculator (slika 4)

```
    (Habitat Suitability Model * Hunter Accessibility Model)
    --------------------------------------------------------
                           2
```
*Napomena: Model dostupnosti lovcima treba da pokaže opadanje verovatnoće njihovog pristupa području sa povećanjem udaljenosti od puteva i nagiba*

<figure>
<img src="../images/europe_lynx2.png" alt="europe_lynx2.png" />
<figcaption>Slike 2, 3 i 4</figcaption>
</figure>

## Zaključak
Konačan izlaz (slika 3) pokazuje da je prva analiza potencijalnog staništa dala uverljiv rezultat, a još važnije, osnovno modeliranje bilo je jednostavnije nego što smo očekivali. Dodavanjem podmodela dostupnosti lovcima uključili smo dodatnu dimenziju procene rizika za stanište, koja se lako uklapa u postojeći scenario i može se koristiti za određivanje potrebe za zaštitom, na primer u odnosu na razvoj infrastrukture. Ipak, ključne informacije poput strukture šume, našeg najpogodnijeg staništa, ne mogu se dobiti iz dostupnih podataka. Zato, uz složeno ponašanje vrste, rezultat treba smatrati osnovnim i nepotpunim. U ovoj fazi nisu uključeni ni smrtnost na putevima, razuđenost terena ni detaljno prisustvo plena.

Pored slobodne dostupnosti i otvorenog koda, QGIS je poslednjih godina znatno napredovao. Imali smo veoma pozitivno iskustvo sa ugrađenom kutijom alata koja čak i neiskusnim korisnicima omogućava različite alate GRASS-a i SAGA-e. Uprkos čestom prelasku između verzija nije bilo problema sa kompatibilnošću, a odsustvo administrativnih ograničenja može biti velika prednost pri intuitivnom radu sa skupovima podataka. Radujemo se daljim unapređenjima, naročito ugrađenog alata za izradu modela.
## Референце
- Kaczensky, P., Chapron, G.,von Avrx, M., Huber, D., Andrén, H. & Linnell, J. (December 2012): Status, management and distribution of large carnivores in Europe. Document European Commission.
- Schadt, S., Revilla, E., Wiegand, T., Knauer, F., Kaczensky, P., Breitenmoser, U., Bufka, L., Cerveny, J., Koubek, P., Huber, T., Stanisa, C. & Trepl, L. (2002): Assessing the suitability of central European landscapes for the reintroduction of Eurasian lynx. Article Journal of Applied Ecology.
- Salvatori, V. (2004): Conservation areas for large carnivores in the Carpathian Mountains. PhD Thesis.
- Podgórski, T., Schmidt, K., Kowalczyk, R. & Gulczyñska, A. (2008): Microhabitat selection by Eurasian lynx and its implications for species conservation. Acta Theriologica 53: 97--110.
- Boutros, D. (March 2002): Characterization and assessment of suitability of Eurasian lynx (Lynx lynx) den sites. KORA Report No. 12e, Diploma thesis.

### Autori
Angela Dichte, Luca Ehrminger, Silvana Garcia Travesi Reyes, Tobias Hoppe i David Winger studenti su četvrtog semestra osnovnih studija Međunarodnog upravljanja šumskim ekosistemima, Anne Gnilke studira nemačko šumarstvo, a Henri Hiltunen je student na razmeni sa Univerziteta primenjenih nauka u Mikeliju, u Finskoj. Prof. Mund predaje GIS i daljinsku detekciju na HNE Ebersvalde od 2010. i pružio je projektu usmeravanje i tehničku podršku.

Za dodatne informacije obratite se na Luca.Ehrminger(at)hnee.de, David.Winger(at)hnee.de ili prof. dr Janu-Peteru Mundu: Jan-Peter.Mund(at)hnee.de.

{{<content-end >}}
