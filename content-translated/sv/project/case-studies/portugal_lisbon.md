---
HasBanner: false
archived: true
date: 2012-01-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/portugal_lisbon1.jpg
title: Användning av QGIS för att kartlägga särskilt viktiga områden för biologisk
  mångfald och ekosystemtjänster (HABEaS)
type: case-study

---
{{<content-start >}}
# Användning av QGIS för att kartlägga särskilt viktiga områden för biologisk mångfald och ekosystemtjänster (HABEaS)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 januari 2012</span>
</p>

HABEaS (Hotspot Areas for Biodiversity and Ecosystem Services) är ett geografiskt informationssystem på nätet (WebGIS) som skapades av [Centre for Applied Ecology](http://www.isa.utl.pt/ceabn/content/2/123/homepage) vid [Instituto Superior de Agronomia](http://www.isa.utl.pt/home/), Tekniska universitetet i Lissabon, tillsammans med Världsnaturfonden (WWF) och Faunalia.

Plattformens främsta mål är att ge fri tillgång till många slags data om biologisk mångfald och ekosystemtjänster i Medelhavsområdet som tidigare var spridda hos offentliga och privata aktörer. HABEaS WebGIS täcker nu södra Portugal men ska till slutet av 2012 eller början av 2013 utvidgas till norra Portugal och kantonen Tuzla i Bosnien och Hercegovina. På längre sikt vill vi täcka hela Medelhavsområdet.

![](../images/portugal_lisbon1.jpg)

Eftersom verktyget ska främja fri och enkel tillgång till information om biologisk mångfald och ekosystemtjänster valde vi enbart fria program med öppen källkod som alla kan använda oavsett plats eller ekonomiska resurser. Webbplatsen för HABEaS WebGIS finns på en server med Debian Linux och utvecklades med innehållshanteringssystemet Drupal. PostgreSQL/PostGIS användes för att lagra data och QGIS för att bearbeta och analysera de geografiska data vi fick från olika aktörer. Vi använde både QGIS egna verktyg och verktyg från GRASS GIS och SAGA GIS via GRASS-insticksmodulen och SEXTANTE:s verktygslåda.

![](../images/portugal_lisbon2.jpg)

WWF har också använt HABEaS geografiska information för att stödja identifieringen av skogar med höga bevarandevärden (HCVF) i södra Portugal. Det är ett obligatoriskt steg för markägare som vill få sina skogar certifierade av Forest Stewardship Council (FSC).

![](../images/portugal_lisbon3.jpg)

För att avgöra vilka bevarandevärden som finns på varje fastighet använde vi SEXTANTE:s modellbyggare för att skapa ett skript som skär alla HABEaS-lager mot fastighetsgränserna. Med samma verktyg skapade vi också ett skript som automatiskt beräknar hur mycket kol som för närvarande lagras på varje fastighet.

![](../images/portugal_lisbon4.jpg)
## Slutsatser
QGIS är lättanvänt och har kraftfulla verktyg för geobearbetning. Genom att integrera verktyg från GRASS GIS och SAGA GIS via SEXTANTE kunde vi utföra flera komplexa rumsliga analyser och länka dem till arbetsflöden i SEXTANTE Modeler. Det var också enkelt att skapa kartor av hög kvalitet med den nya utskriftskompositören och exportera dem i SVG-format för vidare redigering i Inkscape, en kraftfull vektorgrafikredigerare med öppen källkod.

Våra erfarenheter av QGIS är överlag mycket goda. Programmet fungerar smidigt och gemenskapen är aktiv och hjälpsam. Rapporterade fel brukar rättas kort efter att användarna har anmält dem och QGIS utvecklare lyssnar alltid på slutanvändarnas behov och förslag.
## Skapare
<figure>
<img src="../images/portugal_lisbonaut.jpg" class="align-left" height="200" alt="portugal_lisbonaut.jpg" />
<figcaption>Filipe Dias</figcaption>
</figure>

Filipe Dias är doktorand vid Center for Applied Ecology (Instituto Superior de Agronomia, Tekniska universitetet i Lissabon) och konsult åt Världsnaturfondens (WWF) Medelhavsprogram.

{{<content-end >}}
