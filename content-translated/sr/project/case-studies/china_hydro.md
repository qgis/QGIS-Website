---
HasBanner: false
archived: false
date: 2015-01-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/china_hydro1.jpg
title: Izrada rezultata nalik izlazu arcHYDRO pomoću QGIS-a
type: case-study

---
{{<content-start >}}
# Izrada rezultata nalik izlazu arcHYDRO pomoću QGIS-a
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. januar 2015.</span>
</p>

Radim za urbanističku kompaniju u Kini. Često je teško osmisliti odgovarajuću zaštitu životne sredine jer uobičajeni izvori podataka mogu biti državna tajna ili uopšte ne postoje. Često se od nas traži da projektujemo bez odgovarajućih istraživačkih podataka, a obično nema ni dovoljno vremena za valjanu studiju. Obrazovan sam u oblasti urbanističkog planiranja, uz dodatno usmerenje iz nauke o životnoj sredini.

![](../images/china_hydro1.jpg)

Zadatak je bio da se isplanira zaštićeni park na kineskoj strani reke Ili, koja obezbeđuje 80% vode za jezero Balhaš. Slobodne GIS aplikacije, otvorena GIS spremišta podataka i obrazovni resursi bili su ključni za rekonstrukciju i modeliranje hidroloških i ekoloških procesa potrebnih za valjano planiranje zaštite. Kao neko ko nije naučnik i nije imao prethodnu obuku ili iskustvo, ne bih uspeo bez sva tri elementa. Moja kompanija nije platila i ne bi platila GIS softver potreban za pokretanje industrijskog standarda arcHYDRO.

![](../images/china_hydro2.jpg)
## Priča
Uz pokušaje i greške uspeo sam da u QGIS-u dobijem rezultat nalik izlazu arcHYDRO-a. Počeo sam digitalnim modelom visina USGS Hydrosheds i pretvorio ga u regularizovani splajn sa zatezanjem pomoću funkcija GRASS-a u QGIS-u i uputstava Helene Mitsove. RST površina analizirana je radi izdvajanja slivova i putanja oticanja, a dobijene vektorske topologije očišćene su u QGIS-u radi izrade hidrološke mreže i atributskih tabela.

![](../images/china_hydro3.jpg)

Mreža je rangirana proširenjem r.stream u GRASS-u radi određivanja Hortonovog i Hakovog reda vodotokova. Zatim je napravljen raster udaljenosti do izliva i analiziran zonskom statistikom radi pronalaženja najudaljenije tačke. Pomoću r.drain u GRASS-u potom je trasirana linija vremena koncentracije. Na kraju je v.net u GRASS-u korišćen za izradu mreže tačaka izliva, putanja oticanja, putanja TOC i HMDP za svaki sliv. U ovom radnom toku neprocenjiv je bio alat QGIS-a za dodelu atributa prema lokaciji.

![](../images/china_hydro4.jpg)

Nakon završetka osnovne hidrološke mreže, upotrebio sam bazu zemljišta FAO Ujedinjenih nacija i spajanje tabela radi klasifikacije zemljišta. Potom sam funkcijama upita u QGIS-u pretvorio klase zemljišta FAO u klase USDA. Ranije preuzet raster USGS ETM7+ klasifikovan je pomoću i.cluser i r.maxlik u GRASS-u u raster NLCD. Tabelama reklasifikacije pretvorio sam zemljišni pokrivač u raster Maningovog koeficijenta n za površinsko oticanje. Na kraju sam napisao tabelu preslikavanja u r.mapcalc i spojio rastere zemljišta i zemljišnog pokrivača u brojeve krive NRCS TR-55 prema metodologiji arcHYDRO.

![](../images/china_hydro5.jpg)

Za izradu padavinskih rastera statistički sam analizirao tabele GHCN-a da bih dobio visine padavina za projektne oluje sa povratnim periodima od 1, 2, 5, 10, 50 i 100 godina. Zatim sam preuzeo besplatan primer rastera PRISM za Kinu i, pretpostavljajući linearnu vezu, pretvorio srednje vrednosti ćelija u maksimalne radi izrade rastera najvećeg intenziteta padavina.
## Zaključak
Počeo sam da koristim QGIS iz očaja jer nisam imao arcMAP, ali sada ne želim da se vratim. Vreme uloženo u slobodni softver otvorenog koda vredi jer to znanje možete poneti na svaki posao. Kombinacija GRASS-a, QGIS-a i PostGIS-a pruža punu funkcionalnost skupih GIS sistema. Onlajn resursi za učenje bili su jednako vredni kao sam softver. Uspeo sam da naučim QGIS dovoljno brzo da napravim odličan projekat u dinamičnom poslovnom okruženju.
## Autor
<figure>
<img src="../images/china_hydro6.jpg" class="align-left" height="220" alt="china_hydro6.jpg" />
<figcaption>Robert Ward</figcaption>
</figure>

Robert Ward je urbanistički projektant i GIS analitičar u kompaniji Parsons Brinkerhoff, na spoju visoke tehnologije i umetnosti. Predavao je na univerzitetima Tongji i Autodesk. Zanimaju ga GIS hidrološko i hidrauličko modeliranje, modeliranje pejzažne ekologije, vrednovanje ekosistema, modeliranje saobraćaja i vizuelizacija projekata pomoću GIS-a.

{{<content-end >}}
