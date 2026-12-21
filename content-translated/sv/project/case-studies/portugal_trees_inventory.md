---
HasBanner: false
archived: false
date: '2025-06-08'
draft: false
featured: true
section: projekt
sidebar: true
thumbnail: images/portugal_trees_inventory3.webp
title: Skapa inventeringar av stadsträd i Portugal med QGIS och Mergin Maps
type: case-study

---
{{<content-start >}}
# Skapa inventeringar av stadsträd i Portugal med QGIS och Mergin Maps
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>8 juni 2025</span>
</p>

NaturalGIS \[<https://www.naturalgis.pt>\] är ett portugisiskt företag som specialiserar sig på geografiska informationssystem (GIS), särskilt QGIS och PostGIS. Kärnverksamheten omfattar teknisk support, utbildning och utveckling av anpassade GIS-lösningar, inklusive WebGIS-plattformar och QGIS-insticksmoduler.

Mergin Maps \[<https://merginmaps.com>\] är en plattform för geodata som gör det möjligt att samla in och synkronisera fältdata med QGIS. Kärnverksamheten är att tillhandahålla verktyg för mobil kartläggning utan nätanslutning och gemensamma GIS-arbetsflöden. Tjänsten används flitigt inom miljöövervakning, telekommunikation, jordbruk och tillgångsförvaltning.

År 2021 antog Portugals regering en lag om förvaltning av träd i tätorter. Den kräver att kommunerna publicerar en inventering av alla träd på allmän kommunal mark i tätorterna. NaturalGIS använder QGIS och Mergin Maps för inventeringar av stadsträd i flera portugisiska kommuner, bland annat Mação, Palmela, Lourinhã och Soure. Kombinationen gör det möjligt att skapa en anpassad datastruktur som uppfyller regelkraven och ett enkelt mobilt gränssnitt där användare utan teknisk bakgrund kan samla in noggranna uppgifter.

<figure>
  <img src="../images/portugal_trees_inventory1.webp" class="align-right" alt="Enkelt gränssnitt gör Mergin Maps lättanvänt för personer utan teknisk bakgrund" />
  <figcaption>Ett enkelt gränssnitt gör Mergin Maps lättanvänt för personer utan teknisk bakgrund</figcaption>
</figure>


## Utforma en trädinventering som följer föreskrifterna med QGIS
Enligt föreskrifterna måste följande uppgifter samlas in för varje träd på kommunal mark:
- Art eller annan särskild klass
- Dimensioner (totalhöjd, diameter med mera)
- Ungefärlig ålder
- Hälsotillstånd
- Geografiskt läge
- Skäl till skyddsstatus (om sådana finns)

För att säkerställa att träden identifieras korrekt fotograferas också stammen, grenarna, bladen och eventuella frukter eller kottar. Dessutom samlas uppgifter om bland annat jordtyp, bevattningssystem, kronans storlek och tecken på sjukdom, stress eller skador.

Projektet utformades i QGIS och uppgifterna lagrades på organisationens egen server med Mergin Maps Community Edition (CE), en version som publiceras under licensen GNU AGPL-3.

I projektet användes villkorsstyrd visning och widgetar för bifogade foton. Eftersom så många foton behövde samlas in användes en funktion i Mergin Maps som begränsar fotohämtningen för varje enhet. För att spara ytterligare lagringsutrymme kördes dagligen ett skript med Mergin Maps kommandoradsverktyg (CLI) som flyttade fotona från projektet till en webbserver. En länk till fotot sparades sedan i ett särskilt fält i inventeringslagret så att bilden kunde förhandsvisas i appen.

<figure>
  <img src="../images/portugal_trees_inventory2.webp" class="align-right" alt="Mobilformulären skapades i QGIS-projektet och överfördes till Mergin Maps" />
  <figcaption>Mobilformulären skapades i QGIS-projektet och överfördes till Mergin Maps</figcaption>
</figure>


## Datainsamling optimerad för mobil användning
I varje kommun samlade team med 2–4 inventerare in uppgifterna. I genomsnitt hann de normalt med omkring 150 träd per dag. Mergin Maps mobilanpassade gränssnitt gjorde det enkelt även för personer utan teknisk bakgrund att snabbt lära sig metoderna.

När teamet hade slutfört den första inventeringen överlämnade de projektet och utbildade kommunens personal i att hantera det i QGIS och uppdatera uppgifterna i appen vid behov. Med QGIS och Mergin Maps kunde träduppgifterna samlas in noggrant och inom kort tid.

<figure>
  <img src="../images/portugal_trees_inventory3.webp" class="align-right" alt="QGIS-projektet som användes för inventeringen" />
  <figcaption>QGIS-projektet som användes för inventeringen</figcaption>
</figure>


## Skapare
Giovanni Manghi, fil.kand. i biologi, är delägare och teknikchef på NaturalGIS i Évora, Portugal.

{{<content-end >}}
