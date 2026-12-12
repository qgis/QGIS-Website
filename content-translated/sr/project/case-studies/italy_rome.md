---
HasBanner: false
archived: true
date: 2015-03-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/italy_igag1.png
title: Model geoprostorne obrade u QGIS-u za jednostavniju seizmičku mikrozonaciju
  prvog nivoa
type: case-study

---
{{<content-start >}}
# Model geoprostorne obrade u QGIS-u za jednostavniju seizmičku mikrozonaciju prvog nivoa
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. mart 2015.</span>
</p>

Institut za geologiju životne sredine i geoinženjerstvo (IGAG) Nacionalnog istraživačkog saveta (CNR) nalazi se u Rimu, u istraživačkom području „Roma 1”. Osnovan je 2002. spajanjem pet ranijih istraživačkih instituta i centara sa više od 40 godina iskustva. Obuhvata širok raspon tema u geonaukama, uglavnom usmerenih na proučavanje:
- Geohemije životne sredine i sanacije zagađenog zemljišta i voda;
- Ležišta mineralnih sirovina i njihove prerade, uključujući prečišćavanje otpadnih voda;
- Geoinženjerstva i bezbednosti iskopa u stenama;
- Novije geološke evolucije;
- Ublažavanja prirodnih opasnosti;
- Geoarheologije i arheometrije.
- Geologija mora
- Geomatika, GIS analiza i razvoj.

Studija seizmičke mikrozonacije prvog nivoa područja Pjetramontekorvina (Apulija, južna Italija, uz centralno-južni apeninski lanac) deo je projekta mikrozonacije 63 opštine područja Fođe, u saradnji sa Upravom slivova Apulije (Puglia AdB) i Odeljenjem za geologiju i geofiziku Univerziteta u Bariju (DGG). Aktivnost je pokrenulo italijansko Odeljenje za civilnu zaštitu (DPC), a finansirao Međuministarski odbor za ekonomsko planiranje (CIPE br. 20/2004).
## Alat za geoprostornu obradu QGIS-a za studije seizmičke mikrozonacije prvog nivoa
Seizmička mikrozonacija procenjuje opasnost od zemljotresa na lokalnom nivou, izdvajajući područja sa ujednačenim seizmičkim ponašanjem. Prvi nivo služi određivanju litoloških svojstava i geometrije geoloških jedinica koje karakterišu te delove teritorije, odnosno mikrozone.

Posmatranje štete od zemljotresa često pokazuje lokalne razlike izazvane ne samo geološkim strukturama nego i različitim kvalitetom i vrstama građevinskih konstrukcija, što dovodi do različitih seizmičkih opasnosti.

Seizmička mikrozonacija procenjuje lokalnu opasnost od zemljotresa utvrđivanjem područja sa ujednačenim seizmičkim ponašanjem.

Smernice i kriterijumi za seizmičku mikrozonaciju iz 2008. (<http://www.protezionecivile.gov.it/jcms/it/view_pub.wp?contentId=PUB1137>) propisuju standarde za studije na teritoriji Italije i razlikuju tri nivoa rastuće detaljnosti (od 1 do 3).

Seizmička mikrozonacija prvog nivoa obuhvata izradu tri tematske karte:
1. Karte istražnih radova za studije seizmičke mikrozonacije;
2. Geolitološke karte, izvedene iz detaljnih geoloških i geomorfoloških karata uz uključivanje postojećih litoloških, stratigrafskih i geotehničkih podataka iz istraživanja;
3. Karte seizmičke mikrozonacije prvog nivoa (glavnog proizvoda ovog nivoa), koja razvrstava mikrozone u tri kategorije lokalne opasnosti:
   - Stabilne zone;
   - Stabilne zone podložne pojačanju seizmičkog dejstva;
   - Nestabilne zone.

Cilj rada je doprinos metodologiji obrade topografskih, geoloških, geofizičkih i geotehničkih podataka za izradu karte seizmičke mikrozonacije prvog nivoa pomoću alata otvorenog koda.

Grafički alat za modeliranje iz najnovije verzije QGIS-a (2.8.1 u vreme pisanja) korišćen je za jednostavan model geoprostorne obrade. Alat automatizuje jednu od uobičajenih analiza za izradu karata mikrozonacije prvog nivoa, konkretno izdvajanje nestabilnih zona kao poligonskih objekata.

Model koristi različit softver i biblioteke otvorenog koda (GRASS, GDAL, QGIS), pokazujući da QGIS može služiti kao jednostavan, jedinstven interfejs za različite alate slobodnog geoprostornog softvera otvorenog koda (GFOSS) (slika 1).

<figure>
<img src="../images/italy_igag1.png" class="align-right" alt="italy_igag1.png" />
<figcaption>(Slika 1) Snimak ekrana modela geoprostorne obrade.</figcaption>
</figure>

Model kao ulaz prima (slika 2):
- Shapefile izohipsi sa poljem koje sadrži vrednosti nadmorske visine;
- Naziv polja sa vrednostima nadmorske visine;
- Željenu rezoluciju rastera u metrima za DEM i nagib (podrazumevano 10);
- Poligonski shapefile iz kojeg se izdvajaju objekti koji seku područja sa nagibom većim od 15 stepeni;
- Naziv izlaznog poligonskog sloja.

<figure>
<img src="../images/italy_igag2.png" class="align-right" alt="italy_igag2.png" />
<figcaption>(Slika 2) Obrazac ulaza modela (levo) i dnevnik izvršavanja (desno).</figcaption>
</figure>

Po pokretanju model izvršava sledeće:
- Alat GRASS v.to.rast.attribute pretvara izohipse u raster, koristeći shapefile izohipsi, naziv polja z i rezoluciju rastera kao ulaze;
- Alat GRASS r.surf.contour generiše visinski model iz privremenog rasterizovanog izlaza prethodnog koraka i rezolucije rastera;
- Alat GDAL „gdaldem” generiše nagib u stepenima iz visinskog modela;
- Alat GRASS r.mapcalculator generiše jednobitni raster područja sa nagibom većim od 15 stepeni (vrednost je propisana smernicama i zato je fiksna), pomoću izraza:

if(A\>15,1,null())

gde je A privremeni raster nagiba koji generiše gdaldem;
- Alat GDAL „gdal_polygonize” pretvara jednobitni raster u poligone;
- Alat QGIS-a „Presek” preklapa područja sa nagibom većim od 15 stepeni sa izabranim slojem preseka.

Rezultat je poligonski sloj područja podložnih nestabilnosti zbog nagiba većeg od 15 stepeni, automatski izdvojenih iz tematske karte poput poligonskog sloja klizišta (slika 3) ili litološke karte.

<figure>
<img src="../images/italy_igag3.png" class="align-right" alt="italy_igag3.png" />
<figcaption>(Slika 3) Izlaz modela (crveno) prikazuje izrazito nestabilna područja izdvojena iz sloja klizišta (narandžasto).</figcaption>
</figure>

## Zaključci
Rad jasno pokazuje da se GIS alati otvorenog koda, poput QGIS-a, GRASS-a i GDAL/OGR-a, uspešno koriste za prostornu analizu i obradu podataka za seizmičku mikrozonaciju prvog nivoa. QGIS je poslužio kao jednostavan i jedinstven interfejs za različite kvalitetne GFOSS alate. Grafički modelar omogućava intuitivnu izradu modela koji se lako dele kao prenosivi alati za više platformi, bez skupih licenci. Alat koristi modeliranje QGIS-a za grafičko povezivanje algoritama i određivanje ulaznih i izlaznih parametara, dok softver upravlja međurezultatima. Upotreba algoritama GRASS-a ne zahteva definisanje baze i skupa karata GRASS-a, što znatno pojednostavljuje model. Budući razvoj obuhvata paket alata i modela otvorenog koda za pojednostavljenje i ubrzavanje prostornih analiza potrebnih za seizmičku mikrozonaciju.
## Референце
- G. Baldassarre; Gallicchio, S.; Giannandrea, P. & Tropeano, M.: \"Relazione Finale Geolitologica per la microzonazione sismica di livello 1dei Comuni della Provincia di Foggia Dipartimento di Geologia e Geofisica dell\'Università di Bari, 2011\"
- Cavinato,G.P.; Cavuoto, G.; Coltella, M.; Cosentino, G.; Paolucci, E.; Peronace, E. & Simionato, M.: \"Studio di fattibilità per il monitoraggio e la messa in sicurezza delle aree urbane a rischio di stabilità statica e vulnerabilità strutturale del Comune e della Provincia di Foggia -CIPE 20/2004 Consiglio Nazionale delle Ricerche - Istituto di Geologia Ambientale e Geoingegneria, 2013, 526\"
- Contributi per l\'aggiornamento degli \"Indirizzi e criteri per la microzonazione sismica \" 2008. Ingegneria sismica, Pàtron Editore Bologna, 2011 (<http://www.protezionecivile.gov.it/jcms/it/view_pub.wp?contentId=PUB28083>)
- Gruppo di lavoro MS, 2008. Indirizzi e criteri per la microzonazione sismica. Conferenza delle Regioni e delle Province autonome - Dipartimento della protezione civile, Roma, 3 vol. e Dvd, Presidenza del Consiglio dei Ministri, Dipartimento di Protezione Civile, 2008, 424. (<http://www.protezionecivile.gov.it/jcms/it/view_pub.wp?contentId=PUB1137>)

## Autori
Članak su u martu 2015. pripremili Giuseppe Cosentino i Francesco Pennica (www.igag.cnr.it).

<figure>
<img src="../images/guiseppe_cosentino.png" class="align-left" height="200" alt="guiseppe_cosentino.png" />
<figcaption>Giuseppe Cosentino</figcaption>
</figure>

Giuseppe Cosentino \<<g.cosentino@igag.cnr.it>\> je geolog i tehnolog specijalizovan za geografske informacione sisteme za upravljanje geološkim i inženjerskim opasnostima. Trenutno radi na seizmičkoj mikrozonaciji i ekološkom određivanju svojstava zemljišta na zagađenim lokacijama. Oblasti interesovanja: geološke i ekološke opasnosti, kartografija, strukturna geologija i istražna bušenja.

<figure>
<img src="../images/francesco_pennica.png" class="align-left" height="200" alt="francesco_pennica.png" />
<figcaption>Francesco Pennica</figcaption>
</figure>

Francesco Pennica bavi se razvojem GIS i WebGIS softvera i upravljanjem podacima: GeoServer, MapServer, ArcGIS Server, GeoNetwork i WebGIS servisi zasnovani na OGC standardima; jezici i programski okviri Java, HTML, CSS, Javascript, Python i PHP; razvoj korisničkog dela WebGIS-a pomoću OpenLayers, ExtJS, GeoExt, JQuery, GWT, Ext-GWT i Google Maps API; SQL, geobaze, PostgreSQL i PostGIS; analize i skriptovanje u desktop GIS softveru (ArcGIS, GRASS, GFOSS alati); podešavanje i upravljanje softverom na Linux i Windows serverima i računarima.

{{<content-end >}}
