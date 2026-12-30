---
HasBanner: false
archived: true
date: 2011-04-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/suisse_uster1.png
title: QGIS i infrastrukturen för geografiska data i staden Uster
type: case-study

---
{{<content-start >}}
# QGIS i infrastrukturen för geografiska data i staden Uster
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 april 2011</span>
</p>

Staden Uster har använt QGIS sedan 2007. Uppmuntrad av kantonen Solothurns beslut att använda QGIS som GIS för skrivbordet i stället för ArcView beslöt även Uster att prova. Staden bidrog till utvecklingen av QGIS genom att föreslå och testa nya funktioner samt finansiera utvecklingen. I gengäld får Uster en snabbt utvecklad, plattformsoberoende lösning för skrivbords-GIS och WebGIS med stöd av en världsomspännande användar- och utvecklargemenskap.

![](../images/suisse_uster1.png)

PostGIS/PostgreSQL används som centralt geodatalager. Andra databaser och datakällor replikeras regelbundet till PostgreSQL med verktyg som OGR och FME. Till en början användes QGIS främst för visning. Den första QGIS-användaren var en jordbrukare som skulle kontrollera lokala jordbrukares ansökningar om jordbruksstöd. Senare började QGIS också användas för dataredigering och kartpublicering i takt med att redigeringsverktygen och kartutläggaren förbättrades. Tillsammans med andra schweiziska QGIS-användare (Solothurn, Thun och CDE vid universitetet i Bern) samordnar och sponsrar vi förbättringar av dessa verktyg samt av datastyrd symbolisering, automatisk etikettering, attributhantering och formulär.

![](../images/suisse_uster2.png)

Stadsförvaltningen använder också kommersiella GIS-program. Autodesk Topobase används för att samla in och redigera fastighets- och avloppsdata och GE Smallworld för att hantera gas-, vatten- och elnät. Dessa expertsystem används dock av särskilt utbildad personal. Alla andra GIS-projekt och all datavisning hanteras i QGIS.

Under andra halvåret 2010 genomfördes de första testerna med QGIS Server. År 2011 införde vi ett nytt webb-GIS baserat på QGIS WMS-server och GeoExt/OpenLayers som webbklient. Det främsta skälet att välja QGIS Server var att det sparade mycket tid att återanvända befintliga projektkonfigurationer från QGIS på skrivbordet, i stället för att underhålla parallella webbprojekt. Andra fördelar är det stora utbudet av alternativ för symbolisering och etikettering samt att kartorna återges likadant i skrivbordsprogrammet och webb-GIS. QGIS webbklient kan testas och användas på <http://gis.uster.ch/>.

![](../images/suisse_uster3.png)

I dag används QGIS i följande GIS-projekt:
- visning av avloppsdata, integrering av ytterligare databaser och direktåtkomst till avloppsfilmer
- visning och redigering för övervakning och miljö- och stadsplanering av avlopps- och vattensystemen (tyska: Genereller Entwässerungsplan)
- visning av underjordiska fastighetsdata om avlopps-, vatten-, gas- och elnät, senare även andra ledningar
- visning av fastighets- och mätningsdata
- visning och redigering av kommunens inventering av skyddade naturområden
- visning och redigering av stads- och regionplaneringsdata
- visning och redigering av data om väginfrastrukturen
- visning av statistik direkt från databasen över nuvarande och tidigare invånare
- planering och visualisering av energiplanering, exempelvis gasförsörjningsområden, värmeutvinning ur avloppsvatten, ytlig geotermisk energi och lokala värmecentraler

Ytterligare projekt håller på att utvecklas.

![](../images/suisse_uster4.png)

År 2007 var det oklart hur snabbt QGIS skulle utvecklas och hur gemenskapens och det kommersiella stödet skulle utvecklas. I dag kan vi konstatera att utvecklingstakten och gemenskapens förbättringar överträffat våra förväntningar. Stödet från gemenskapen och företagen Sourcepole och Norbit är utmärkt. Vi kommunicerar direkt med utvecklarna utan att gå via produktledning eller säljteam. Företagens utvecklare är också ledande QGIS-utvecklare och känner kodbasen väl.

Fel rättas ofta inom några timmar eller dagar efter rapportering och nya funktioner införs snabbt. De kan testas direkt efter utvecklingen och göras tillgängliga för användarna så snart kvaliteten räcker. Vi behöver inte vänta på officiella utgåvor. Vi uppskattar friheten att påverka projektet och installera programmet på så många datorer vi vill utan licenshantering. Vi ser fram emot fortsatt samarbete med QGIS-gemenskapen och våra kommersiella stödleverantörer.
## Författare
<figure>
<img src="../images/suisse_usteraut.jpg" class="align-left" height="200" alt="suisse_usteraut.jpg" />
<figcaption>Andreas Neumann</figcaption>
</figure>


Artikeln skrevs i april 2011 av dr Andreas Neumann. Han är GIS-samordnare i staden Uster i Schweiz.

{{<content-end >}}
