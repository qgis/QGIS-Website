---
HasBanner: false
archived: true
date: 2015-03-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/italy_igag1.png
title: QGIS-modell för bearbetning som förenklar analys av seismisk mikrozonering
  på första nivån
type: case-study

---
{{<content-start >}}
# QGIS-modell för bearbetning som förenklar analys av seismisk mikrozonering på första nivån
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 mars 2015</span>
</p>

Institute of Environmental Geology and Geoengineering (IGAG) vid Italiens nationella forskningsråd (CNR) ligger i Rom, i forskningsområdet ”Roma 1”. Institutet bildades 2002 genom att fem tidigare forskningsinstitut och centrum slogs samman. De hade varit verksamma inom sina respektive områden i över 40 år. IGAG täcker många geovetenskapliga ämnen med särskild inriktning på
- Miljögeokemi och sanering av förorenad mark och vatten;
- Mineralfyndigheter och mineralberedning, inklusive behandling av avloppsvatten;
- Geoteknik och säkerhet vid bergschakt;
- Geologisk utveckling i nutid;
- Minskning av naturrelaterade risker;
- Geoarkeologi och arkeometri.
- Marin geologi,
- geomatik samt GIS-analys och GIS-utveckling.

Studien av seismisk mikrozonering på nivå 1 i Pietramontecorvino i Apulien i södra Italien, längs centrala och södra Apenninerna, ingår i ett projekt för seismisk mikrozonering av 63 kommuner i Foggiaområdet. Projektet genomfördes tillsammans med Apuliens avrinningsmyndighet (Puglia AdB) och institutionen för geologi och geofysik (DGG) vid universitetet i Bari. Italiens civilskyddsdepartement (DPC) främjade arbetet och den interministeriella kommittén för ekonomisk planering finansierade det (CIPE nr 20/2004).
## QGIS-verktyg för bearbetning vid studier av seismisk mikrozonering på första nivån
Seismisk mikrozonering bedömer seismisk fara lokalt genom att identifiera områden med likartat seismiskt beteende. På nivå 1 är syftet att fastställa de geologiska enheternas litologiska egenskaper och geometri i dessa områden, mikrozonerna.

Skador efter en jordbävning varierar ofta lokalt. Skillnaderna beror både på geologiska strukturer och på byggnadernas varierande kvalitet och konstruktion, vilket ger olika seismisk risk.

Seismisk mikrozonering bedömer den lokala risken för jordbävningar genom att identifiera områden med likartat seismiskt beteende.

Riktlinjerna och kriterierna för seismisk mikrozonering från 2008 (<http://www.protezionecivile.gov.it/jcms/it/view_pub.wp?contentId=PUB1137>) anger standarder för studier i Italien och skiljer mellan tre nivåer med ökande detaljeringsgrad.

Seismisk mikrozonering på första nivån omfattar att skapa tre tematiska kartor:
1. Undersökningskarta med mätningar för studier av seismisk mikrozonering;
2. En geolitologisk karta som bygger på detaljerade geologiska och geomorfologiska kartor och sammanför befintliga litologiska, stratigrafiska och geotekniska uppgifter från undersökningarna.
3. En karta över seismisk mikrozonering på nivå 1, det huvudsakliga resultatet på denna nivå, som delar in mikrozonerna i tre kategorier efter lokal fara:
   - Stabila zoner;
   - Stabila zoner med risk för förstärkning av markrörelser;
   - Instabila zoner.

Arbetet syftar till att bidra till en metod för att bearbeta topografiska, geologiska, geofysiska och geotekniska data för kartor över seismisk mikrozonering på nivå 1 med verktyg med öppen källkod.

Det grafiska modelleringsverktyget i QGIS, version 2.8.1 vid skrivtillfället, användes för att skapa en enkel geobearbetningsmodell. Verktyget kan automatisera en vanlig analys när kartor över seismisk mikrozonering på nivå 1 tas fram, närmare bestämt identifiering av instabila zoner som polygonobjekt.

Modellen använder flera fria program och bibliotek (GRASS, GDAL, QGIS) och visar hur QGIS kan fungera som ett förenklat, gemensamt gränssnitt för olika fria geoverktyg med öppen källkod (GFOSS), se figur 1.

<figure>
<img src="../images/italy_igag1.png" class="align-right" alt="italy_igag1.png" />
<figcaption>(Figur 1) Skärmbild av geobearbetningsmodellen.</figcaption>
</figure>

Modellen tar emot följande indata (figur 2):
- En shapefil med höjdkurvor och ett fält med höjdvärden;
- Namnet på fältet som innehåller höjdvärden;
- Önskad rasterupplösning i meter för höjdmodell och lutning (standardvärde 10);
- En shapefil med polygoner från vilken objekt som skär områden med en lutning över 15 grader ska extraheras;
- Namnet på det resulterande polygonlagret.

<figure>
<img src="../images/italy_igag2.png" class="align-right" alt="italy_igag2.png" />
<figcaption>(Figur 2) Formulär för modelldata (vänster) och körningslogg (höger).</figcaption>
</figure>
</figure>\n
När modellen startas utför den följande operationer:
- GRASS-verktyget v.to.rast.attribute konverterar höjdkurvor till raster med höjdkurvornas shapefil, namnet på z-fältet och rasterupplösningen som indata;
- GRASS-verktyget r.surf.contour skapar höjdmodellen utifrån det rasteriserade mellanresultatet från föregående steg och rasterupplösningen;
- GDAL-verktyget ”gdaldem” beräknar lutningen i grader från höjdmodellen;
- GRASS-verktyget r.mapcalculator skapar ett enbitsraster som identifierar områden med mer än 15 graders lutning. Värdet är fastställt i riktlinjerna för mikrozonering. Följande uttryck används:

if(A\>15,1,null())

där A är det tillfälliga lutningsraster som gdaldem skapat;
- GDAL-verktyget ”gdal_polygonize” konverterar 1-bitsrastret till polygoner;
- QGIS-verktyget ”Skärning” används för att lägga områden med en lutning över 15 grader över det valda skärningslagret.

Resultatet är ett polygonlager med områden som riskerar att bli instabila eftersom lutningen överstiger 15 grader. Områdena extraheras automatiskt från en tematisk karta, till exempel ett polygonlager med jordskred (figur 3) eller en litologisk karta.

<figure>
<img src="../images/italy_igag3.png" class="align-right" alt="italy_igag3.png" />
<figcaption>(Figur 3) Modellens resultat (rött) visar mycket instabila områden som extraherats från ett skredlager (orange).</figcaption>
</figure>

## Slutsatser
Arbetet visar tydligt att GIS-verktyg med öppen källkod som QGIS, GRASS och GDAL/OGR kan användas för rumslig analys och databearbetning vid seismisk mikrozonering på nivå 1. Här användes QGIS som ett förenklat och gemensamt gränssnitt för olika högkvalitativa fria geoverktyg. Med det grafiska modelleringsverktyget kan man intuitivt skapa geobearbetningsmodeller som enkelt kan delas som portabla verktyg för flera plattformar utan dyra programlicenser. Verktyget låter användaren grafiskt länka algoritmer och ange in- och utdataparametrar medan programmet hanterar mellanresultaten. För att använda GRASS-algoritmer behöver man inte definiera och använda en GRASS-databas och en kartuppsättning, vilket förenklar modelldesignen avsevärt. Framtida arbete omfattar ett paket med verktyg och modeller med öppen källkod som kan förenkla och påskynda de rumsliga analyser som krävs för mikrozoneringsstudier.
## Referenser
- G. Baldassarre; Gallicchio, S.; Giannandrea, P. & Tropeano, M.: \"Relazione Finale Geolitologica per la microzonazione sismica di livello 1dei Comuni della Provincia di Foggia Dipartimento di Geologia e Geofisica dell\'Università di Bari, 2011\"
- Cavinato,G.P.; Cavuoto, G.; Coltella, M.; Cosentino, G.; Paolucci, E.; Peronace, E. & Simionato, M.: \"Studio di fattibilità per il monitoraggio e la messa in sicurezza delle aree urbane a rischio di stabilità statica e vulnerabilità strutturale del Comune e della Provincia di Foggia -CIPE 20/2004 Consiglio Nazionale delle Ricerche - Istituto di Geologia Ambientale e Geoingegneria, 2013, 526\"
- Contributi per l\'aggiornamento degli \"Indirizzi e criteri per la microzonazione sismica \" 2008. Ingegneria sismica, Pàtron Editore Bologna, 2011 (<http://www.protezionecivile.gov.it/jcms/it/view_pub.wp?contentId=PUB28083>)
- Gruppo di lavoro MS, 2008. Indirizzi e criteri per la microzonazione sismica. Conferenza delle Regioni e delle Province autonome - Dipartimento della protezione civile, Roma, 3 vol. e Dvd, Presidenza del Consiglio dei Ministri, Dipartimento di Protezione Civile, 2008, 424. (<http://www.protezionecivile.gov.it/jcms/it/view_pub.wp?contentId=PUB1137>)

## Författare
Den här artikeln skickades in i mars 2015 av Giuseppe Cosentino och Francesco Pennica (www.igag.cnr.it).

<figure>
<img src="../images/guiseppe_cosentino.png" class="align-left" height="200" alt="guiseppe_cosentino.png" />
<figcaption>Giuseppe Cosentino</figcaption>
</figure>

Giuseppe Cosentino \<<g.cosentino@igag.cnr.it>\> är geolog och teknolog med inriktning på geografiska informationssystem för hantering av geologiska och ingenjörstekniska risker. Han arbetar för närvarande med seismisk mikrozonering och miljöteknisk karakterisering av förorenade områden. Hans intresseområden är geologiska och miljörelaterade risker, kartografi, strukturgeologi och undersökningsborrning.

<figure>
<img src="../images/francesco_pennica.png" class="align-left" height="200" alt="francesco_pennica.png" />
<figcaption>Francesco Pennica</figcaption>
</figure>

Francesco Pennica arbetar med GIS- och webbGIS-utveckling och datahantering, bland annat GeoServer, MapServer, ArcGIS Server och OGC-standardbaserade tjänster i GeoNetwork. Han använder Java, HTML, CSS, JavaScript, Python och PHP med tillhörande ramverk. Han utvecklar webbGIS-gränssnitt med OpenLayers, ExtJS, GeoExt, jQuery, GWT, Ext-GWT, Google Maps API och SQL samt hanterar geografiska databaser i PostgreSQL och PostGIS. Han arbetar också med analys och skript i ArcGIS, GRASS och andra fria geoverktyg samt konfiguration och hantering av program på servrar och datorer med Linux eller Windows.

{{<content-end >}}
