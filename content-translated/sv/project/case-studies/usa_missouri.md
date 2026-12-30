---
HasBanner: false
archived: true
date: 2013-02-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/usa_missouri1.png
title: QGIS kartlägger historiska fynd av grod- och kräldjur i Missouri, USA
type: case-study

---
{{<content-start >}}
# QGIS kartlägger historiska fynd av grod- och kräldjur i Missouri, USA
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 februari 2013</span>
</p>

Missouri Herpetological Atlas Project (MOHAP) startades 1997 för att ta fram och enkelt uppdatera detaljerade utbredningskartor för grod- och kräldjur i Missouri i USA. En databas skapades för alla giltiga fyndlokaler, inklusive fynduppgifter i äldre litteratur och beläggexemplar från museer. Med databasen kan man skapa en serie kartor som för varje art visar både fyndlokaler och fynd på countynivå.

MOHAP har en webbplats på <http://atlas.moherp.org/> som beskriver projektet i detalj och visar olika statiska kartor, alla skapade i QGIS. Med jämna mellanrum publiceras en atlas som nedladdningsbar PDF, kostnadsfritt i en anda av öppen tillgång till forskning (Daniel, R.E. och B.S. Edmond. 2012. Atlas of Missouri Amphibians and Reptiles for 2011. <<http://atlas.moherp.org/pubs/atlas11.pdf>>). De publicerade kartorna används av fältbiologer, markförvaltare och andra för att bättre förstå arternas utbredning i Missouri.

I februari 2013 innehöll MOHAP-databasen 31 495 poster om exemplar i 34 museisamlingar och i 32 historiska litteraturkällor, 5 118 dokumenterade fynd på countynivå, 6 884 unika fyndlokaler och 12 866 unika kombinationer av art och lokal. Delstatens grod- och kräldjursfauna omfattar 113 arter.
## Skapa och exportera statiska kartor
Arbetet med kartor i QGIS börjar med data i flera PostgreSQL-tabeller med rumsligt stöd från PostGIS. Eftersom kartorna är statiska och ska publiceras på webben eller i en tryckt atlas skapas de automatiskt för varje art med en särskild QGIS-insticksmodul i Python (figurerna 1 och 2).

<figure>
<img src="../images/usa_missouri1.png" class="align-right" alt="usa_missouri1.png" />
<figcaption>Eget gränssnitt för att skapa och exportera kartor i en samlad körning.</figcaption>
</figure>


De färdiga artkartorna har ett rent och professionellt utseende (figur 3). För att bättre förstå arternas utbredning skapas och etiketteras också en serie baskartor (figur 4). Tack vare hur stilar hanteras i varje datalager kan baskartornas lager även infogas i en uppsättning artkartor med mycket liten extra arbetsinsats.

<figure>
<img src="../images/usa_missouri2.png" class="align-right" alt="usa_missouri2.png" />
<figcaption>Kartorna visas som statiska bilder.</figcaption>
</figure>


<figure>
<img src="../images/usa_missouri3.png" class="align-right" alt="usa_missouri3.png" />
<figcaption>Etiketterad karta över ekoregioner på nivå III i Missouri och angränsande delstater.</figcaption>
</figure>


## Slutsatser
I början av MOHAP användes flera kommersiella och proprietära verktyg för att lagra och bearbeta data och skapa kartor för publicering. Från 2007 började vi flytta alla delar av projektet till program med öppen källkod. QGIS utgör tillsammans med PHP, PostgreSQL, PostGIS, Python och ReportLab kärnan i MOHAP:s öppna lösning, så att projektet och alla data kan hanteras utan beroenden till proprietära program.

QGIS har inbyggt stöd för PostGIS och en arkitektur för Python-insticksmoduler, vilket var avgörande för den automatiska kartframställningen och exporten. Vi använde den omfattande API-dokumentationen och handboken för utvecklare av insticksmoduler för att skapa precis det vi behövde. Stödet från gemenskapen är också mycket bra och omfattar ett stort antal delade, färdiga insticksmoduler.

Även om vi använder QGIS på ett begränsat och specifikt sätt räcker dess funktioner och möjligheter till utbyggnad med Python mer än väl för större och mer komplexa projekt.
## Författare
<figure>
<img src="../images/usa_missouriaut.jpg" class="align-left" height="200" alt="usa_missouriaut.jpg" />
<figcaption>Brian Edmond</figcaption>
</figure>


Artikeln skrevs av Brian Edmond i februari 2013. Han är senior systemanalytiker vid datortjänsterna på Missouri State University. Han har en kandidatexamen i viltbiologi från University of Missouri och har under sin karriär arbetat i gränslandet mellan biologi och teknik.

{{<content-end >}}
