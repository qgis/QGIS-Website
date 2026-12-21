---
HasBanner: false
archived: true
date: 2011-04-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/suisse_uster1.png
title: Användning av QGIS i staden Usters infrastruktur för geodata
type: case-study

---
{{<content-start >}}
# Användning av QGIS i staden Usters infrastruktur för geodata
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 april 2011</span>
</p>

Staden Uster har använt QGIS sedan 2007. Uppmuntrad av kantonen Solothurns beslut att använda QGIS som ersättning för ArcView på skrivbordet beslöt även Uster att prova. Staden bidrog till vidareutvecklingen av QGIS genom att föreslå och testa nya funktioner och genom att ge ekonomiskt stöd till utvecklingen. I gengäld får Uster en snabbt utvecklad och plattformsoberoende lösning för GIS på skrivbordet och webben, med stöd av en världsomspännande användar- och utvecklargemenskap.

![](../images/suisse_uster1.png)

PostGIS/PostgreSQL används som centralt geodatalager. Andra databaser och datakällor replikeras regelbundet till PostgreSQL med verktyg som OGR och FME. Till en början användes QGIS främst för att visa data. Den första QGIS-användaren var en jordbrukare som skulle granska lokala jordbrukares ansökningar om jordbruksstöd. När redigeringsverktygen och utskriftslayouten förbättrades började QGIS också användas för dataredigering och kartpublicering. Tillsammans med andra schweiziska QGIS-användare (Solothurn, Thun och CDE vid Berns universitet) samordnar och finansierar vi förbättringar av dessa verktyg och av datastyrd symbolisering, automatisk etikettering, attributhantering och formulär.

![](../images/suisse_uster2.png)

Stadsförvaltningen använder också kommersiella GIS-program. Autodesk Topobase används för att samla in och redigera fastighets- och avloppsdata, medan GE Smallworld används för att förvalta gas-, vatten- och elnät. Det är dock expertsystem som används av särskilt utbildad personal. Alla andra GIS-projekt och visningen av samtliga data hanteras i QGIS.

Under andra halvåret 2010 genomfördes de första testerna med QGIS Server. År 2011 införde vi ett nytt webb-GIS baserat på QGIS WMS-server och GeoExt/OpenLayers som webbklient. Det främsta skälet att välja QGIS Server var att det sparade mycket tid att återanvända befintliga projektkonfigurationer från QGIS på skrivbordet, i stället för att underhålla parallella webbprojekt. Andra fördelar är det stora utbudet av alternativ för symbolisering och etikettering samt att kartorna återges likadant i skrivbordsprogrammet och webb-GIS. QGIS webbklient kan testas och användas på <http://gis.uster.ch/>.

![](../images/suisse_uster3.png)

I dag används QGIS för följande GIS-projekt:
- visning av avloppsdata, integrering av ytterligare databaser och direkt åtkomst till filmer från ledningar och inspektionsprotokoll
- visning och redigering för övervakning och miljö- och stadsplanering av avlopps- och hydrologisystemen (tyska: Genereller Entwässerungsplan)
- visning av underjordiska ledningsdata (avlopp, vatten, gas och el, senare även telekommunikation) (tyska: Leitungskataster)
- visning av fastighets- och mätningsdata
- visning och redigering av kommunens förteckning över skyddade naturområden
- visning och redigering av stads- och regionplaneringsdata
- visning och redigering av vägarnas infrastrukturdata
- visning av statistik som genereras direkt från databasen över nuvarande och tidigare invånare
- planering och visualisering för energiplanering (gasförsörjningsområden, värmeutvinning ur avloppsvatten, ytlig geotermisk energi, kvarterscentraler med mera)

Ytterligare projekt håller på att utvecklas.

![](../images/suisse_uster4.png)

År 2007 var det inte helt klart hur snabbt QGIS skulle utvecklas eller hur stödet från gemenskapen och kommersiella leverantörer skulle utvecklas. I dag kan vi konstatera att utvecklingstakten och förbättringarna från QGIS-gemenskapen överträffade våra förväntningar. Stödet från gemenskapen och företagen Sourcepole och Norbit är utmärkt. Vi har direktkontakt med utvecklarna utan att behöva gå via produktledning eller säljteam. Utvecklarna på dessa två företag är också ledande utvecklare i QGIS-projektet och har mycket goda kunskaper om kodbasen.

Fel rättas ofta inom några timmar eller dagar efter att de rapporterats, och ny funktionalitet införs snabbt. Nya funktioner kan testas direkt efter utvecklingen och göras tillgängliga för användarna så snart kvaliteten är tillräckligt god. Vi behöver inte vänta på officiella programversioner. Vi uppskattar friheten att kunna påverka projektet och installera programmet på så många datorer vi vill utan att behöva hantera licenser. Vi ser fram emot fortsatt samarbete med QGIS-gemenskapen och våra kommersiella stödleverantörer för att föra QGIS-projektet framåt.
## Skapare
<figure>
<img src="../images/suisse_usteraut.jpg" class="align-left" height="200" alt="suisse_usteraut.jpg" />
<figcaption>Andreas Neumann</figcaption>
</figure>


Artikeln skickades in i april 2011 av dr Andreas Neumann. Han är GIS-samordnare i staden Uster, Schweiz.

{{<content-end >}}
