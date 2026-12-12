---
HasBanner: false
archived: true
date: 2014-08-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/australia_snowyhydro1.jpg
title: Automatizacija klasifikacije snega pomoću kutije alata za obradu
type: case-study

---
{{<content-start >}}
# Automatizacija klasifikacije snega pomoću kutije alata za obradu
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. avgust 2014.</span>
</p>

Snowy Hydro Limited (SHL) je proizvođač električne energije za vršna opterećenja sa sedištem u Snežnim planinama Novog Južnog Velsa, u Australiji. Iako poseduje različite proizvodne objekte širom zemlje, najpoznatiji je po upravljanju znamenitim delom australijske infrastrukture — hidroenergetskim sistemom Snežnih planina.

Hidroenergetski sistem Snežnih planina omogućen je sezonskim snežnim padavinama u alpskoj oblasti Novog Južnog Velsa. Voda od prolećnog topljenja snega koristi se za proizvodnju električne energije radi pokrivanja vršne potražnje na nacionalnom tržištu, a istovremeno se preusmerava u suvlju unutrašnjost jugoistočne Australije za navodnjavanje i poljoprivredu.

Klasifikacija snežnog pokrivača tokom zimskih meseci omogućava SHL-u da prati životni ciklus površine pod snegom, arhivira obuhvate za istorijsku evidenciju i timu hidrografskih službi pruži statistiku za prognoze dotoka i zaliha vode.

<figure>
<img src="../images/australia_snowyhydro1.jpg" class="align-center" height="43400" alt="images/australia_snowyhydro1.jpg" />
<figcaption>Karta 1.1 — karta sliva reke Snoui</figcaption>
</figure>

## Позадина
Svake godine tokom zimskih meseci (od 1. juna do 31. oktobra) SHL nabavlja što više snimaka bez oblaka sa satelita MODIS Terra (EOS AM). Snimci se zatim obrađuju algoritmom normalizovanog diferencijalnog indeksa snega (NDSI), koji ukazuje na područja sa snegom. Iako algoritam nije vezan za jedan senzor, instrument MODIS izabran je zbog odgovarajuće prostorne rezolucije i svakodnevnog pokrivanja područja projekta (karta 1.1 — sliv reke Snoui).
## Cilj
Cilj projekta je automatizacija radnog toka NDSI-ja kao modela u kutiji alata za obradu QGIS-a. Potreban izlaz je vektorski poligon koji prikazuje snežni pokrivač u slivu reke Snoui, uz atribut koji opisuje ukupnu pokrivenu površinu u kvadratnim kilometrima.
## Метода
Sam algoritam NDSI prilično je jednostavan (prikazan ispod u formuli 1.1 — normalizovani diferencijalni indeks snega (NDSI)), a i naredni koraci za izdvajanje snežnog pokrivača u vektorskom obliku veoma su pogodni za model kutije alata za obradu.

<figure>
<img src="../images/australia_snowyhydro8.png" alt="australia_snowyhydro8.png" />
<figcaption>Formula 1.1 — normalizovani diferencijalni indeks snega (NDSI)</figcaption>
</figure>

Algoritam NDSI daje vrednosti između -1 i 1, pri čemu se sneg obično prepoznaje pri vrednostima većim od 0,4. Primer izlaza NDSI-ja prikazan je ispod (karta 1.3 — izlaz NDSI-ja), uz snimak u prirodnim bojama (karta 1.2 — MODIS u prirodnim bojama) za 13. jul 2014. Kao što se vidi, NDSI veoma dobro razlikuje snežne površine od drugih vrsta zemljišnog pokrivača i oblaka. Ipak, delove velikih vodnih tela može pogrešno klasifikovati kao sneg, jer voda apsorbuje zračenje u bliskom infracrvenom delu spektra. Zbog toga u nekoj fazi modela treba uključiti masku vode.

<figure>
<img src="../images/australia_snowyhydro2.jpg" class="align-left" width="300" alt="australia_snowyhydro2.jpg" />
<figcaption>Karta 1.2 — MODIS u prirodnim bojama</figcaption>
</figure>

<figure>
<img src="../images/australia_snowyhydro3.jpg" class="align-center" width="300" alt="australia_snowyhydro3.jpg" />
<figcaption>Karta 1.3 — izlaz NDSI-ja</figcaption>
</figure>

<figure>
<img src="../images/australia_snowyhydro4.jpg" class="align-left" width="300" alt="australia_snowyhydro4.jpg" />
<figcaption>Karta 1.4 — reklasifikovane oblasti „sneg” i „bez snega”</figcaption>
</figure>

Izlaz NDSI-ja pravi se jednostavnim računanjem nad kanalima pomoću modula GRASS „r.mapcalculator”. Kada je NDSI raster dostupan, primenjuje se prag od 0,4, čime se dobija logički raster koji prikazuje područja „sneg” i „bez snega”. Za tu klasifikaciju korišćen je drugi modul GRASS-a, „r.recode”, a rezultat je prikazan iznad na karti 1.4 — reklasifikovane oblasti „sneg” i „bez snega”.

Reklasifikovani raster zatim je pretvoren u vektorske poligone i izdvojene su površine pod snegom (ispod, karta 1.5 — izdvojeni sneg). Površine su potom odsečene prema slivu reke Snoui (karta 1.6 — sneg unutar sliva), velika vodna tela isključena su maskom (karta 1.7 — konačna površina pod snegom), a na kraju je izračunata statistika površine snežnog pokrivača.

<figure>
<img src="../images/australia_snowyhydro5.jpg" class="align-left" width="300" alt="australia_snowyhydro5.jpg" />
<figcaption>Karta 1.5 — izdvojeni sneg</figcaption>
</figure>

<figure>
<img src="../images/australia_snowyhydro6.jpg" class="align-center" width="300" alt="australia_snowyhydro6.jpg" />
<figcaption>Karta 1.6 — sneg unutar sliva SWC</figcaption>
</figure>

<figure>
<img src="../images/australia_snowyhydro7.jpg" class="align-left" width="300" alt="australia_snowyhydro7.jpg" />
<figcaption>Karta 1.7 — konačna površina pod snegom</figcaption>
</figure>

Izlaz modela je vektorski poligon koji prikazuje površinu pod snegom unutar sliva reke Snoui. Njegovi atributi uključuju površinu pod snegom i procenat sliva koji ona pokriva. Ceo model prikazan je ispod na slici 1.1 — model normalizovanog diferencijalnog indeksa snega (NDSI) u kutiji alata za obradu QGIS-a.

<figure>
<img src="../images/australia_snowyhydro.png" class="align-center" width="600" alt="australia_snowyhydro.png" />
<figcaption>Slika 1.1 — model normalizovanog diferencijalnog indeksa snega (NDSI) u kutiji alata za obradu QGIS-a</figcaption>
</figure>

## Rezultati i zaključak
Kutija alata za obradu QGIS-a moćan je način automatizacije radnog toka poput ove klasifikacije snega. Prikazani model uspešno automatizuje postupak i daje GIS skup podataka za vizuelizaciju i dalju statističku obradu. Uspešno uklanja subjektivne korisničke greške povezane sa ranijim metodama SHL-a, a pruža ponovljiv i dosledan alat za klasifikaciju. Neki sezonski rezultati dostupni su ovde.
### Autor
Andrew Jeffrey je GIS analitičar u kompaniji Snowy Hydro Limited u Kumi, Novi Južni Vels, Australija. Diplomirao je 2004. na Univerzitetu Čarls Sturt u Vaga Vagi, na smeru prostorni informacioni sistemi. U kompaniji Snowy Hydro Limited pružao je prostornu podršku zanimljivim projektima poput eksperimenta zasejavanja oblaka, kao i svakodnevnim poslovima organizacije.

{{<content-end >}}
