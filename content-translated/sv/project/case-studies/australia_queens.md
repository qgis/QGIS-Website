---
HasBanner: false
archived: true
date: 2011-01-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/australia_queens1.jpg
title: QGIS och GRASS för kartläggning av skogsbrandsrisker i kommuner
type: case-study

---
{{<content-start >}}
# QGIS och GRASS för kartläggning av skogsbrandsrisker i kommuner
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 januari 2011</span>
</p>

## Introduktion
Southern Downs Regional Council (SDRC) är en liten till medelstor kommun i sydöstra Queensland i Australien. Kommunen, framför allt dess södra del, drabbas av stora skogsbränder. Bränderna är en påtaglig oro för invånare och markägare i regionen Southern Downs och har orsakat förlust av människoliv och egendom.

Projektet ska öka fullmäktiges och invånarnas medvetenhet om riskerna och ge bättre underlag för framtida beslut.

![](../images/australia_queens1.jpg)
## Projektet
Eftersom skogsbränder är ett problem i hela Queensland, inklusive SDRC, kräver delstatsregeringen att varje kommun identifierar skogsbrandsrisken i sitt område enligt State Planning Policy 1/03 Mitigating the Adverse Impacts of Flood, Bushfire and Landslide \[1\]. Sådant arbete utförs normalt av konsulter, men här gjorde kommunen det själv med QGIS och GRASS.

GIS-delen av projektet delades upp i sex steg
- Bedömning och kartläggning av lutning
- Bedömning och kartläggning av sluttningsriktning
- Kartläggning och bedömning av vegetation
- Kombinera riskpoäng för att bedöma skogsbrandsrisken
- Verifiering i fält och kvalitativ bedömning
- Slutliga kartor

## Användningen av QGIS och GRASS
![](../images/australia_queens2.jpg)

QGIS med GRASS-insticksmodulen valdes eftersom programmen gav de verktyg som behövdes och samspelet mellan QGIS och GRASS gjorde det enkelt att bearbeta rasterkartorna och presentera dem på ett meningsfullt sätt för användarna. SDRC använder MapInfo som sitt huvudsakliga GIS, men dess tillägg var inte lika kraftfulla som GRASS GIS för rasterbearbetning.

GRASS-insticksmodulen i QGIS användes för att importera regionens nivåkurvor med fem meters ekvidistans till GRASS. De omvandlades sedan till ett höjdraster med r.surf.contour. Därefter skapades en karta över lutning och sluttningsriktning från höjdrastret med r.slope.aspect. Olika intervall för lutning och sluttningsriktning fick kategorier och riskpoäng. Även vegetationsområden fick olika riskpoäng. Alla rasterkartor kombinerades sedan med mapcalc och fick en slutlig riskpoäng. Riskpoängen delades in i tre huvudkategorier: hög, medelhög och låg.

Den sista delen i processen var fältverifiering via den lokala brandorganisationen. Efter en genomgång så användes QGIS till att skriva ut de slutliga kartorna för presentation.

Eftersom alla GRASS-kommandon kan köras från kommandoraden dokumenterades alla kommandon som behövdes för att skapa skogsbrandsriskkartorna för dokumentation och för att kartorna skulle kunna återskapas senare.
## Slutsats
Sammantaget gav QGIS tillsammans med GRASS-insticksmodulen kommunen ett bra stöd och ett gott slutresultat när den kartlade skogsbrandsrisken på egen hand. Insticksmodulen ger ett lättanvänt gränssnitt till GRASS via QGIS. Eftersom QGIS kan öppna GRASS-rasterformatet direkt fungerar integrationen smidigt och kartor kan skapas enkelt.

Projektet fick ett uppmuntringspris vid Queensland Planning Institute of Australias delstatliga planeringsutmärkelser 2010 \[2\]
## Referenser
- \[1\] <http://www.emergency.qld.gov.au/publications/spp/>
- \[2\] <http://digital.crowtherblayne.com.au/default.aspx?xml=crowther_pia.xml>

## Författare
<figure>
<img src="../images/australia_queensaut.jpg" class="align-left" height="200" alt="australia_queensaut.jpg" />
<figcaption>Nathan Woodrow</figcaption>
</figure>

Denna artikel skrevs i januari 2011 av Nathan Woodrow. Nathan är GIS-handläggare vid Southern Downs Regional Council och studerar för en kortare högskoleexamen i geografisk vetenskap vid University of Southern Queensland.

{{<content-end >}}
