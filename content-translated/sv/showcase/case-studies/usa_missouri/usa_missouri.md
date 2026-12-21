---
draft: 'true'

---
# QGIS kartlägger historiska grod- och kräldjursfynd i Missouri, USA
Missouri Herpetological Atlas Project (MOHAP) startades 1997 för att ta fram och enkelt uppdatera detaljerade utbredningskartor för grod- och kräldjur i Missouri i USA. En databas skapades för alla giltiga fyndlokaler, inklusive fynduppgifter i äldre litteratur och beläggexemplar från museer. Med databasen kan man skapa en serie kartor som för varje art visar både fyndlokaler och fynd på countynivå.

MOHAP har en webbplats på <http://atlas.moherp.org/> som beskriver projektet i detalj och visar olika statiska kartor, alla skapade i QGIS. Med jämna mellanrum publiceras en atlas som nedladdningsbar PDF, kostnadsfritt i en anda av öppen tillgång till forskning (Daniel, R.E. och B.S. Edmond. 2012. Atlas of Missouri Amphibians and Reptiles for 2011. <<http://atlas.moherp.org/pubs/atlas11.pdf>>). De publicerade kartorna används av fältbiologer, markförvaltare och andra för att bättre förstå arternas utbredning i Missouri.

I februari 2013 innehöll MOHAP-databasen 31 495 poster om exemplar i 34 museisamlingar och i 32 historiska litteraturkällor, 5 118 dokumenterade fynd på countynivå, 6 884 unika fyndlokaler och 12 866 unika kombinationer av art och lokal. Delstatens grod- och kräldjursfauna omfattar 113 arter.
## Skapa och exportera statiska kartor
Arbetet med att skapa kartor i QGIS börjar med data som lagras i flera PostgreSQL-tabeller med rumsligt stöd från PostGIS. Eftersom kartorna är statiska och ska publiceras på webben eller i en tryckt atlas skapas de automatiskt för varje art med ett särskilt insticksmoduler i Python för QGIS (figur 1 och 2).

![Gränssnitt för att skapa och exportera anpassade kartor i en batchkörning.](./images/usa_missouri1.png){.align-right}

De färdiga artkartorna har ett rent och professionellt utseende (figur 3). För att bättre förstå arternas utbredning skapas och etiketteras också en serie baskartor (figur 4). Tack vare hur stilar hanteras i varje datalager kan baskartornas lager även infogas i en uppsättning artkartor med mycket liten extra arbetsinsats.

![Kartorna visas som statiska bilder.](./images/usa_missouri2.png){.align-right}

![Ekorregionkarta på nivå III med etiketter för Missouri och omgivande delstater.](./images/usa_missouri3.png){.align-right}
## Slutsatser
När MOHAP-projektet inleddes användes flera kommersiella och proprietära verktyg för att lagra och bearbeta data och skapa kartor för publicering. Från 2007 började vi övergå till program med öppen källkod i alla delar av projektet. QGIS utgör tillsammans med PHP, PostgreSQL, PostGIS, Python och ReportLab grunden för MOHAP:s öppna lösning, vilket gör att projektet och alla data kan hanteras utan beroenden till proprietär programvara.

QGIS har inbyggt stöd för PostGIS och en arkitektur för insticksmoduler i Python. Båda var avgörande för att automatisera skapandet och exporten av kartor. Den omfattande API-dokumentationen och handboken för utveckling av insticksmoduler användes för att skapa precis det vi behövde för automatiseringen. Stödet från gemenskapen är också mycket bra och omfattar ett stort utbud av färdiga, delade insticksmoduler.

Även om vi använder QGIS på ett begränsat och specifikt sätt räcker dess funktioner och möjligheter att utöka dem med Python mer än väl för större och mer komplexa projekt.
## Skapare
![Brian Edmond](./images/usa_missouriaut.jpg){.align-left height="200px"}

Artikeln bidrog Brian Edmond med i februari 2013. Han är senior systemanalytiker vid datortjänsterna på Missouri State University. Han har en kandidatexamen i viltbiologi från University of Missouri och har under sin karriär arbetat i gränslandet mellan biologi och teknik.
