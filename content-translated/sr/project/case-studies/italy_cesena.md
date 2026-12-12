---
HasBanner: false
archived: true
date: 2015-10-30
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/italy_cesena1.png
title: QGIS za opis zidina Čezene
type: case-study

---
{{<content-start >}}
# QGIS za opis zidina Čezene
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>30. oktobar 2015.</span>
</p>

UNIVERZITET ECAMPUS osnovan je kao onlajn univerzitet i priznat uredbom italijanskog Ministarstva obrazovanja, univerziteta i istraživanja (MIUR) od 30. januara 2006. Cilj je bio da putem platforme za elektronsko učenje omogući univerzitetsko obrazovanje mladima, stručnjacima, preduzetnicima, rukovodiocima i poslovnim i kulturnim akterima radi doprinosa tržištu rada. Sedište, poznato kao Milan International Campus ili kampus Novedrate, nalazi se u nekadašnjem IBM centru za obuku u Novedrateu (Komo, Italija), u mirnom i zelenom području Brijance.

Univerzitet ima pet virtuelnih fakulteta: inženjerski, ekonomski, psihološki, umetnički i pravni. ISTORIJSKE KARTE I PROJEKAT QGIS Gradske zidine određuju izgled Čezene. Njihov oblik škorpije odvaja istorijsko jezgro od novijeg dela grada.

Istorijski kartografski dokumenti opisuju razvoj i rušenje zidina. QGIS mi omogućava poređenje istorijskih karata jer ih dodatkom za georeferenciranje prevodi u isti referentni sistem. Kao osnova korišćeni su otvoreni slojevi Google Satellite i OpenStreetMap, kojima su sve istorijske karte vezane za EPSG: 3857 (Web Mercator ili Pseudo Mercator).

QGIS je bio ključan za obradu, analizu i poređenje georeferenciranih karata putem vektorskih slojeva ili shapefile datoteka u kojima sam zabeležila sve elemente: puteve, zgrade, parkove i vrtove, gradske zidine, stare odbrambene kule i gradske kapije. Koristila sam tačkaste, linijske i poligonske slojeve i poredila ih alatima za analizu, pretragu, geoprostornu obradu, geometriju i upravljanje podacima (slika 1).

<figure>
<img src="../images/italy_cesena1.png" style="width:100.0%" alt="italy_cesena1.png" />
<figcaption>Slika 1 — konceptualna mapa projekta u QGIS-u</figcaption>
</figure>

Pomoću ovih alata dobila sam informacije o:
- Preciznosti topografskog premera Leonarda da Vinčija iz 1502, uključujući broj tačnih tačaka premera (slika 2);
- Razvoju zidina Čezene od rimskog doba do 15. veka;
- Rušenju zidina Čezene od 19. do početka 20. veka;
- Morfološkim promenama zidina, poput rušenja starih odbrambenih kula i gradskih kapija;
- Urbanom razvoju Čezene od 16. veka do danas;

<figure>
<img src="../images/italy_cesena2.png" style="width:100.0%" alt="italy_cesena2.png" />
<figcaption>Slika 2: Sloj Google Satellite sa podacima iz različitih slojeva: današnje zidine crno, topografski premer zidina Leonarda da Vinčija narandžasto, njegove tačke premera žuto i preostale stare gradske kapije crveno.</figcaption>
</figure>

QGIS ima mnogo alata, a neke sam koristila da napravim:
- Veze između svakog segmenta linijskog sloja današnjih zidina i fotografija trenutnog stanja očuvanosti;
- Kartu Čezene u 19. veku pomoću uređivača rasporeda za štampu;
- 3D model Čezene dodatkom qgis2threejs (slika 3);

<figure>
<img src="../images/italy_cesena3.png" style="width:100.0%" alt="italy_cesena3.png" />
<figcaption>Slika 3: 3D model današnjih gradskih zidina i zgrada Čezene unutar i izvan zidina. Označene su stare odbrambene kule i gradske kapije.</figcaption>
</figure>

## Zaključak
Istorijske karte važni su dokumenti iako se njihova preciznost ne može porediti sa savremenim kartama. One su veoma razumljivi prikazi i ljudima koji nisu stručnjaci za geografsko predstavljanje. QGIS je bio jedino sredstvo koje mi je omogućilo da numerički sadržaj istorijskih karata upotrebim za delotvoran i smislen prikaz.
## Bibliografija
Istorijske karte preuzete su iz:
- \"Costruzione, alterazione e recupero del centro storico di Cesena\", Ballardini, Cantori, Pezzi, Righetti, Tossani, Bruno Ghigi Editore, 1977
- \"La cinta muraria di Cesena\", Pino Montalti, Edizioni Panini, 1986

Istorijske informacije preuzete su iz:
- \"La cartografia in Italia: nuovi metodi e nuovi strumenti dal Settecento ad Oggi\", Andrea Cantile, IGM Firenze, 2007
- \"Lineamenti di storia della cartografia italiana, volume secondo, dal Seicento al Novecento\" Andrea Cantile, Geoweb, 2013
- \"I rilievi cartografici di Leonardo per Cesena ed Urbino contenuti nel manoscritto \'L\' dell\'Istituto di Francia\", Nando De Toni, G. Barbéra Editore, 1965
- \"La città da guerra\", Amelio Fara, Einaudi, 1993
- \"La cartografia dall\'antichità fino al XVIII secolo\", Carlo Monti, Maggioli Editore, 2011

## Autor
Camilla Fabbri diplomirala je građevinarstvo i inženjerstvo životne sredine. Završni rad o istorijskoj kartografiji zidina Čezene izradila je pomoću QGIS-a pod mentorstvom Alessandre Borghi, predavačice topografije i teorijske mehanike na osnovnim studijama građevinarstva i inženjerstva životne sredine Univerziteta eCampus.

{{<content-end >}}
