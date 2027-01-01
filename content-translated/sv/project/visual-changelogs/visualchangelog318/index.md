---
HasBanner: false
draft: false
releaseDate: '2021-02-19'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.18
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.18{#changelog318 }
![bild1](images/projects/606afcefcc3f5fd4ff00db9b4cb04b22485044db.png)

Utgivningsdatum: 2021-02-19

Efter de funktionsrika versionerna [QGIS 3.14](https://qgis.org/en/site/forusers/visualchangelog314/) och [QGIS 3.16](https://qgis.org/en/site/forusers/visualchangelog316/) kommer QGIS 3.18 med en mängd förbättringar och nya funktioner, däribland en efterlängtad funktion – inbyggt stöd för punktmoln i QGIS! Tack vare insatser från [Lutra](https://www.lutraconsulting.co.uk/), [North Road](https://north-road.com/) och [Hobu](https://hobu.co/) kan QGIS nu importera och återge punktmolnsdata i olika format med hjälp av biblioteket med öppen källkod PDAL. Funktionen har införts tack vare en framgångsrik [gräsrotsfinansieringskampanj](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-qgis/) och hade inte varit möjlig utan stödet från QGIS-gemenskapen och dess bidragsgivare. Tack till alla som bidragit till att förverkliga denna fantastiska milstolpe!

I QGIS Desktop 3.18 avvecklas DB2-datakällan samtidigt som stöd för databassystemet SAP HANA införs.

Även QGIS-ekosystemet har fått spännande nyheter genom [QGIS HUB](https://plugins.qgis.org/), en utökning av insticksmodulwebbplatsen som nu stöder distribution av gemenskapsutvecklade [stilar](https://plugins.qgis.org/styles/), [projekt](https://plugins.qgis.org/geopackages/) och till och med [bearbetningsmodeller](https://plugins.qgis.org/models/).

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/Yeo6sXVpXvA" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Vi vill också rikta ett stort tack till utvecklarna, dokumentationsförfattarna, testarna och alla andra som frivilligt lägger ner tid och arbete (eller finansierar andras insatser) för att möjliggöra dessa utgåvor. Vi i QGIS-gemenskapen hoppas att du får glädje av den här versionen! Om du vill bidra med tid, pengar eller på annat sätt göra QGIS ännu bättre kan du besöka [QGIS.ORG](https://www.qgis.org/) och hjälpa till!

QGIS får stöd av givare och stödmedlemmar. På vår [givarlista](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors) finns en aktuell förteckning över dem som har bidragit ekonomiskt till projektet med stora och små belopp. Om du vill bli officiell stödmedlem i projektet kan du läsa mer på sidan om [stödmedlemskap](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships). Stödet till QGIS hjälper oss att finansiera våra regelbundna utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över nuvarande sponsorer. Ett varmt tack till er alla!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala för att använda den. Vi vill tvärtom uppmuntra alla att använda den oavsett ekonomisk eller social ställning. Vi tror att verktyg för geografiskt beslutsfattande kan bidra till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Användargränssnitt
### Funktion: Dölj härledda attribut i identifieringsresultaten
Tidigare visade verktyget *Identifiera* i QGIS Desktop ett stort antal härledda attribut, till exempel geometriinformation. Informationen är värdefull men kan vara omfattande. Användarna kan nu visa eller dölja härledda attribut för att få en mer överskådlig vy över identifieringsresultaten.

![bild2](images/entries/96178054-1aa78d80-0f2f-11eb-8d75-299bfd6aa73e.webp)

![bild3](images/entries/c9eea14d2c01670795967bd1e42fcb8777330718.webp)

Funktionen utvecklades av [Richard Duivenvoorde](https://api.github.com/users/rduivenvoorde)
### Funktion: Stäng alla flikar på en gång i meddelandeloggen
QgsMessageLogViewer har nu alternativet **”Töm fliken och stäng övriga”** i loggpanelens snabbmeny, vilket gör det snabbare att rensa gränssnittet vid felsökning.

![bild4](images/entries/5adbd9ce0bfeb73ec308ed003603aacceab728d4.webp)

Den här funktionen utvecklades av [Olivier Dalang](https://api.github.com/users/olivierdalang)
### Funktion: API för widgetar för lagerkällor
Ett API har lagts till i dataleverantörens grafiska gränssnitt så att leverantören kan skapa en egen gränssnittskomponent med alternativ för att anpassa och ändra lagrets källa. En filbaserad lagerleverantör kan till exempel visa en komponent för att välja en ny filsökväg, medan en nätbaserad leverantör kan visa komponenter för att ändra värd eller autentiseringsuppgifter.

Två implementationer har lagts till:
1. En widget för filval för GDAL:s filbaserade lager.
2. En widget för att anpassa XYZ-lagrens egenskaper.

![bild5](images/entries/24c8af6d1314e7a22f8f70a7628f3aeae9b3ce1a-1.webp)

![bild6](images/entries/14df1b85a3e3ada3024a39499a245bbdd7e2ca64-1.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Gränssnitt för dynamiska SVG-filer
QGIS stöder nu dynamiska element i skalbar vektorgrafik enligt [QEP #199](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/199). Det gör att QGIS dynamiskt kan ersätta attribut eller nodvärden i SVG-filens XML och tillämpa datastyrda värden på SVG-element. QGIS Desktop har dessutom fått en grafisk redigerare som hjälper användarna att utnyttja den nya funktionen.

![bild7](images/entries/c6d55ffc6be5f0e4962d9b971cac6e54ab316717.webp)

Funktionen utvecklades av [Denis Rouzaud](https://api.github.com/users/3nids)
### Funktion: Zooma till flera lager
Funktionen ”Zooma till lager” i snabbmenyn, menyn Visa och verktygsfältet för kartnavigering kan nu zooma till utbredningen för alla markerade lager i lagerträdet.

![bild8](images/entries/101234295-f1cc8a80-368b-11eb-9b52-8f42a4f994a2.gif)

Funktionen utvecklades av [Patrice Pineault](https://api.github.com/users/TurboGraphxBeige)
### Funktion: Zooma och panorera till markering i flera lager
Funktionerna ”Zooma till markering” och ”Panorera kartan till markering” i snabbmenyn, menyn Visa eller verktygslådan för kartnavigering kan nu navigera till markeringens utbredning i de markerade lagren i lagerträdet.

![bild9](images/entries/a76fca5cfc367779584da0655cd18474e4518329-1.gif)

Funktionen utvecklades av [Patrice Pineault](https://api.github.com/users/TurboGraphxBeige)
### Funktion: Zooma in och ut med mushjulet över kartöversiktspanelen
Användarna kan nu zooma in och ut i kartöversiktspanelen med mushjulet.

![bild10](images/entries/77b55b4c85c9c4f5076b1a735f7971819cc2a2ee.gif)

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Tillgänglighet
### Funktion: Förbättrad simulering av nedsatt färgseende
Det tidigare stödet för gråskala och LMS-baserad simulering av protanopi och deuteranopi ändras för att följa metoden som används i Chromium och Firefox. QGIS använder nu uppdaterade beräkningar av gråskalans luminans (omdöpt till achromatopsia), en förberäknad protanopimatris (tidigare protanope), en förberäknad deuteranopimatris (tidigare deuteranope) och ett nytt läge för tritanopi med en liknande förberäknad matris.

Funktionen utvecklades av [Will Cohen](https://api.github.com/users/willcohen)
### Funktion: Rotationswidget för georefereraren
Georefererarens kartduk kan nu roteras för att underlätta placeringen av referenspunkter. Det är särskilt användbart för skannade bilder vars orientering varierar.

![bild11](images/entries/aba35ba4bb5ff0f2a8c1afcb55673e496efea18a.gif)

Den här funktionen utvecklades av [uclaros](https://api.github.com/users/uclaros)
## Symbolik
### Funktion: Datadefinierad total symbolopacitet
Tidigare gick det att ange opaciteten för enskilda symbollagers färger via datadefinierade uttryck. Nu går det också att styra hela symbolens opacitet med ett datadefinierat uttryck.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Öppna stilgalleriet från stilhanteraren
Stilhanteraren har nu en knapp som öppnar [stilgalleriet](https://plugins.qgis.org/styles/) på QGIS HUB.

![bild12](images/entries/0d6dd72f8089ee52196001751451d42c7107fbe8.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Mesh
### Funktion: Nya exportalgoritmer för nät
Nya exportalternativ har lagts till för nätlager. Följande alternativ finns när ett nät exporteras till ett vektorlager:
- Exportera ytor
- Exportera kanter (1D-nät)
- Exportera som rutnät

![bild13](images/entries/4738ffe8180f8fc320cf464121ec10fc27bd4c33.webp)

Den här funktionen finansierades av [Lutra Consulting](https://www.lutraconsulting.co.uk)

Funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/projects/mdal/)
### Funktion: Inbyggd export för nätlager
I tidigare versioner av QGIS behövdes insticksmodulen crayfish för detta. Funktionen ingår nu i QGIS kärna och gör det möjligt att exportera meshlager till vektorer och lägga till datamängdens värde som ett attribut.

![bild14](images/entries/41bdfc3d3c6afabc0e3e23986e42dbc22eb794df.gif)

Den här funktionen finansierades av [Lutra Consulting](https://www.lutraconsulting.co.uk)

Funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/projects/mdal/)
### Funktion: Förenkling av nät för 3D
Nätdata kan nu förenklas genom att ange en detaljnivå för 3D-återgivning. Det förbättrar prestandan för komplexa dataset och ger smidigare 3D-navigering.

![bild15](images/entries/6461d329ef7d4936ddbc932b0bf96edcb071b398.gif)

Den här funktionen utvecklades av [Vincent Cloarec](https://api.github.com/users/vcloarec)
### Funktion: Flera inbyggda bearbetningsalgoritmer för nät
Ett antal nya bearbetningsalgoritmer har porterats från insticksmodulen crayfish, däribland:
- Rasterisera nätlager
- Exportera konturer till vektorlager
- Exportera tvärsnitt till textfil (csv)
- Exportera tidsserie till textfil (csv)

![bild16](images/entries/3acf2cfe05dc7550f16e183026350914d028a6da.webp)

Den här funktionen finansierades av [Lutra Consulting](https://www.lutraconsulting.co.uk)

Funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/projects/mdal/)
## Rendering
### Funktion: Renderaren ”Sammanslaget objekt” för polygon- och linjelager
Ett nytt återgivningsalternativ gör att yt- och linjeobjekt kan ”lösas upp” till ett enda objekt före återgivningen, så att komplexa symboler eller överlappande objekt visas med en enhetlig och sammanhängande kartografisk symbol.

![bild17](images/entries/4f1a29b4c0552c362d0bd87f3034af0ef07b642c.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Smartare omritning av kartor
Tidigare försökte kartan rita om alla element i bildrutan vid omritning. Kartåtergivningen har förbättrats avsevärt och befintliga element i kartans bildruta används nu vid omritningen. Arbetet genomfördes som en del av [QEP #181](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/181) och finansierades av QGIS bidragsprogram för 2020.

Följande bild visar beteendet vid omritning före förbättringen:

![bild18](images/entries/7d0a503ab9ae05427e42e2987335ef569c761a3e-1.gif)

Funktionen finansierades av [QGIS bidragsprogram 2020](https://qgis.org/)

Funktionen utvecklades av [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk/)
## 3D-funktioner
### Funktion: Ögonkupolsbelysning
Eye dome lighting (EDL) är en efterbearbetningseffekt som jämför varje pixels djup (avståndet från kameran) med grannpixlarnas djup och framhäver kanter utifrån skillnaderna.

En EDL-inställning har lagts till på fliken Avancerade inställningar i dialogrutan för 3D-vyn. EDL-styrkan ökar kontrasten och ger bättre djupuppfattning, vilket kan behöva justeras vid inzoomning. EDL-avståndet anger avståndet från mittpixeln till de pixlar som används och gör kanterna tjockare.

EDL är i grunden en bildbaserad återgivningsmetod som liknar SSAO (screen space ambient occlusion). Den fungerar därför på hela scenen och gör ingen skillnad mellan punktmoln och vanliga 3D-objekt.

![bild19](images/entries/4e7b365e9e991bf06f15a3ad15ff50a0ac9692e2.webp)

Den här funktionen finansierades av [Lutra Consulting](https://www.lutraconsulting.co.uk)

Funktionen utvecklades av [Lutra Consulting (Nedjima Belgacem)](https://www.lutraconsulting.co.uk)
### Funktion: Datadefinierade färger för 3D-material
Färger för 3D-material kan nu datadefinieras så att objektens färger bestäms av ett attributvärde eller uttryck.

Polygoner kan återges med flera materialtyper som har olika utseende och färginställningar:
- Realistiskt material (Phong) – beräknas med tre färger (diffus, omgivning och speglande) och använder 3D-vyns belysningsinställningar
- CAD-material (Gooch) – beräknas med fyra färger (diffus, varm, kall och speglande) och ignorerar 3D-vyns belysningsinställningar

Texturerade material stöds för närvarande inte.

![bild20](images/entries/97449982-9da1ee00-1908-11eb-9276-32c863c3f6e1.webp)

![bild21](images/entries/504010202dcff6a9b78450fedfa493b6e726b5c0.webp)

Funktionen finansierades av [Kristianstad](https://www.kristianstad.se)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Funktion: Stöd för ortografisk 3D-projektion
QGIS erbjuder nu ortografisk projektion för 3D-scener, en ofta efterfrågad funktion inom bland annat arkitektur och arkeologi.

![bild22](images/entries/7e43323cea578f6f50e83de6307c22bdef948f8d.gif)

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Punktmoln
### Funktion: Stöd för punktmoln
Efter den framgångsrika [gräsrotsfinansieringskampanjen](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-qgis/) för stöd för punktmoln i QGIS har ingenjörerna på Lutra, North Road och Hobu kunnat införa möjligheten att importera och återge punktmolnsdata i QGIS.

Det omfattar möjligheten att lägga till punktmolnslager i QGIS-projekt, med stöd för EPT-formatet, och återge dem i 2D och 3D.

![bild23](images/entries/3d87d5647d363b53b1a19ffd67de7406632df572.webp)

Funktionen finansierades av [Point Cloud data support in QGIS](https://www.lutraconsulting.co.uk/blog/2021/02/18/qgis-3-18-point-cloud/)

Funktionen utvecklades av [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk)
### Funktion: Lägg till punktmoln i QGIS webbläsarpanel
QGIS webbläsarpanel och gränssnittet för datakällor stöder nu grundstrukturen för punktmolnslager som PDAL stöder.

![bild24](images/entries/96aca5c2d2f428f0aa7fee0d11b5c8600c5c523c.webp)

Funktionen finansierades av [Point Cloud data support in QGIS crowd funding campaign](https://www.lutraconsulting.co.uk/blog/2021/02/18/qgis-3-18-point-cloud/)

Funktionen utvecklades av [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk/)
### Funktion: Integration av PDAL-leverantören Untwine
Möjlighet att generera EPT-index för (mindre) laz-filer direkt i QGIS via biblioteket [untwine](https://github.com/hobu/untwine)

Funktionen finansierades av [Point Cloud data support in QGIS crowd funding campaign](https://www.lutraconsulting.co.uk)

Funktionen utvecklades av [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk)
## Utskriftslayouter
### Funktion: Teckenförklaringar med färgramp
En ny klass, QgsColorRampLegendNode, har lagts till för att skapa noder i teckenförklaringen baserade på färgramper. Den används nu för rasterlager med en pseudofärgsåtergivare som använder linjär interpolering eller med återgivaren för enskild grå kanal, liksom för punktmoln med rampbaserad återgivare.

I en layoutteckenförklaring ärver färgrampsobjektet standardbredden och standardhöjden för symboler i teckenförklaringen, men dessa kan åsidosättas.

Etiketter för färgrampens minimi- och maximivärden ingår och återges med samma teckensnittsinställningar som övrig text i teckenförklaringen:

![bild25](images/entries/86e6d57200857c701d9438eabe246289e74f5194-1.gif)

Etiketternas justering följer inställningarna för teckenförklaringen:

![bild26](images/entries/7c80cc107b0e3fb1098d416834463478367b555e-1.gif)

Objekten fungerar också med teckenförklaringar i flera kolumner:

![bild27](images/entries/145e2d7f00d3a2b33f383e3cbd808a6b21a792c4-1.gif)

![bild28](images/entries/0dad8d8307a3c3fe1f5b28aa56790b307c090f33-1.gif)

Funktionen finansierades av [Hans van der Kwast](https://www.youtube.com/c/HansvanderKwast)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Förbättrade färgrampsteckenförklaringar
Färgrampsobjekt i teckenförklaringen stöder nu följande inställningar:
- Prefix och suffix för ramptexten
- Talformat
- Rampens riktning
- Anpassning av textformat
- Möjlighet att skapa vågräta staplar.

Användarna kan också finjustera inställningarna för ett visst objekt i layoutens teckenförklaring. Funktionen finns för alla rampobjekt, inklusive raster-, punktmolns- och nätlager.

![bild29](images/entries/9a48f9d2970e50c7d4f70358b6cfd870033427a5-1.gif)

![bild30](images/entries/fb52826e81fd08763c269aaab50ea0c25b7af9b8-1.gif)

Funktionen finansierades av [Hans van der Kwast](https://www.youtube.com/c/HansvanderKwast)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Förinställningar för dynamisk text
Den nya menyn *Lägg till objekt -\> Dynamisk text* innehåller förinställda uttryck för dynamisk text som användare kan använda för att infoga en etikett som automatiskt innehåller motsvarande uttryck.

Om du till exempel använder det dynamiska textelementet **Layoutnamn** infogas en etikett med uttrycket \[% \@layout_name %\]. Det gör funktionen lättare att upptäcka och ger användarna ett enkelt sätt att komma åt dynamiska attribut.

![bild31](images/entries/c41a7d2a5ec018bfba237429aa5d125d11ad9310.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Uttryck
### Funktion: Valfri formatering av UUID-resultat
Funktionen `uuid()` i QGIS-uttryck har nu en parameter för strängformat. Användare kan välja mellan flera alternativ för formatet på det returnerade UUID-värdet, däribland följande:
- `uuid()`: **{0bd2f60f-f157-4a6d-96af-d4ba4cb366a1}**
- `uuid('WithoutBraces')`: **0bd2f60f-f157-4a6d-96af-d4ba4cb366a1**
- `uuid('Id128')`: **0bd2f60ff1574a6d96afd4ba4cb366a1**

![bild32](images/entries/3f0471353b72cffc4b69defb87cea2d7a1c44017.webp)

Funktionen utvecklades av [signedav](https://api.github.com/users/signedav)
### Funktion: Variabel för lagrets referenssystem i uttryck
QGIS-uttryck stöder nu variabeln *layer_crs*, som returnerar AuthID för ett visst lagers koordinatreferenssystem. Det gör att uttryck dynamiskt kan identifiera lagrets referenssystem och utföra transformationer utan att referenssystemet behöver anges manuellt.

Den här funktionen utvecklades av [Alex](https://api.github.com/users/roya0045)
### Funktion: Stöd för min, max, majoritet, summa, medelvärde och median för numeriska listor
QGIS-uttryck innehåller nu aggregatfunktioner för listor som gör det enkelt att hämta specifika värden för användning i exempelvis symbologi. Följande funktioner har införts:
- array_min
- array_max
- array_majority
- array_sum
- array_mean
- array_median

Den här funktionen utvecklades av [uclaros](https://api.github.com/users/uclaros)
### Funktion: Negativt index för array_get
Funktionen array_get stöder nu negativa indexpositioner.

Den här funktionen utvecklades av [Alex](https://api.github.com/users/roya0045)
### Funktion: Lägg till map_credits
Funktionen *map_credits* samlar alla angivelser av upphovspersoner från lagermetadata för lagren som visas i ett angivet kartobjekt.

Till exempel:

    array_to_string( map_credits( 'Main Map' ) )
    
Returnerar en kommaseparerad lista med upphovsangivelser för lagren som visas i layoutobjektet ”Main Map”, till exempel ”CC-BY-NC, CC-BY-SA”

Det finns ett valfritt argument, *include_layer_names*, som lägger till lagernamnen före deras upphovsangivelser:

    array_to_string( map_credits( 'Main Map',
       include_layer_names := true,
       layer_name_separator := ': ' ) )
    
Detta skulle returnera en kommaseparerad lista med lagernamn och deras upphovsangivelser för lagren i layoutobjektet 'Main Map', till exempel 'Järnvägslinjer: CC-BY-NC, Baskarta: CC-BY-SA'

Funktionen finansierades av [SLYR](https://north-road.com/slyr/)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Digitalisering
### Funktion: Snabbmeny för val av objekt
Det går nu att välja objekt via en snabbmeny på kartduken. Vid högerklick identifieras objekten under muspekaren och de kan läggas till eller tas bort från den aktuella markeringen. Om flera objekt finns kan en kort fördröjning uppstå medan systemet söker efter objekt som kan visas i en undermeny. Alternativt kan användaren välja *markera alla* för att välja samtliga objekt på platsen.

![bild33](images/entries/edec99086412445b929c0926f69600279e56d4fb.gif)

Funktionen finansierades av [Kristianstad](https://www.kristianstad.se)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Funktion: Inställningar för kurvspårning i gränssnittet
De befintliga inställningarna för kurvspårning [infördes tidigare](https://github.com/qgis/QGIS/pull/37826) och är nu tillgängliga i användargränssnittet. Där kan användarna stegvis ändra inställningarna för att få bättre resultat när de registrerar kurvdata.

![bild34](images/entries/29b75d5574181d5b7570090b9801ede92bec2fcd.webp)

Den här funktionen utvecklades av [Olivier Dalang](https://api.github.com/users/olivierdalang)
### Funktion: Verktyg för att skala objekt
Ett nytt digitaliseringsverktyg gör det möjligt att skala markerade objekt i redigeringsläget. Implementeringen bygger på arbetet av [\@roya0045](https://github.com/roya0045) med [#40650](https://github.com/qgis/QGIS/pull/40650).

![bild35](images/entries/16ac8bca1e78da740dc8ea8b6b46a916f8f0b83d.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Datahantering
### Funktion: Ny algoritm för export till kalkylblad
Användare kan exportera valda vektorlager som blad i en ny arbetsbok eller lägga till dem som ytterligare blad i en befintlig arbetsbok.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Omprojicera koordinater i georefereraren
Georefereraren omprojicerar nu datapunkter till önskad utdataprojektion i stället för att använda kartarbetsytans referenssystem för att bestämma punkternas positioner. Det ger användarna större flexibilitet och kontroll när de registrerar kontrollpunkter.

![bild36](images/entries/50d4d1d6353ebfa251c53ea29c28821bf4c5ac18.gif)

Den här funktionen utvecklades av [Alex](https://api.github.com/users/roya0045)
### Funktion: Polymorfa relationer/dokumenthanteringssystem
Ett nytt grafiskt gränssnitt för att hantera polymorfa relationer har införts som en del av de dynamiska relationer som beskrivs i [QEP #79](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/79).

Knappen ”Lägg till relation” i relationshanteraren har nu fler alternativ för att lägga till och redigera polymorfa relationer:

”Lägg till polymorf relation” och ”Redigera polymorf relation” öppnar samma dialogruta, men i det senare fallet fylls den automatiskt i med befintliga värden.

När relationerna har sparats visas de i ett träd där de genererade relationsobjekten för en polymorf relation är underordnade. Namnen på de genererade relationerna kan inte ändras.

Polymorfa relationer lagras i ett projekt och kan för närvarande inte exporteras.

![bild37](images/entries/6628cd483a00a52f51cd963febd883d2756eb299.webp)

Den här funktionen utvecklades av [Ivan Ivanov](https://api.github.com/users/suricactus)
## Formulär och widgetar
### Funktion: Mjuka och hårda begränsningar i formulär
Tidigare hindrade obligatoriska fält att ett formulär sparades över huvud taget. Med mjuka begränsningar kan formulär meddela användarna att förväntad information saknas utan att hindra dem från att skicka formuläret. Hårda begränsningar fungerar som de tidigare ”obligatoriska fälten” och hindrar att formuläret skickas om fältets data inte har registrerats korrekt.

Den här funktionen finansierades av [Lutra Consulting](https://www.lutraconsulting.co.uk)

Funktionen utvecklades av [Lutra Consulting (Viktor Sklencar)](https://www.lutraconsulting.co.uk)
## Analysverktyg
### Funktion: Nominatim-geokodnings-API
QGIS innehåller nu en geokodningsklass för Nominatim API, även om den inte är tillgänglig via sökverktyget eller som algoritm. Klassens implementation följer användarvillkoren från OpenStreetMap Foundation genom att som standard cachelagra resultat och begränsa antalet förfrågningar.

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Bearbetning
### Funktion: Tillåt uttryck för sorteringsfält i PointsToPath-algoritmen
`$id` kan användas som uttryck för en CSV-fil med ordnade värden, och parametern `ORDER_EXPRESSION` har lagts till i PointsToPath-algoritmen.

Funktionen utvecklades av [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Funktion: Åsidosätt CRS för utdata från Klipp raster efter utbredning
I vissa fall kan algoritmen **Beskär raster efter utbredning** skapa objekt utan angivet referenssystem. Det går nu att ändra genom att uttryckligen låta utdata ärva referenssystemet från indatalagret.

Den här funktionen utvecklades av [rldhont](https://api.github.com/users/rldhont)
### Funktion: Lägg till algoritmen ”Behåll fält”
Användare kan välja vilka fält som ska behållas, och alla andra fält tas bort från lagret. Det underlättar när man skapar flexibla modeller där indata kan innehålla olika fält och endast vissa behöver behållas. Arbetet inspirerades av [#39114](https://github.com/qgis/QGIS/pull/39114).

![bild38](images/entries/c02ae93517a537925c870d3a9d477cc26af5f9e7.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Referens till gemensam fältparameter för flera lager
Bearbetningsverktygens fältparametrar kan stödja bearbetning av ett gemensamt fält för flera vektorlager. Implementeringen inspirerades av hur vissa bearbetningsalgoritmer i Orfeo ToolBox fungerar.

Den här funktionen utvecklades av [Julien Cabieces](https://api.github.com/users/troopa81)
### Funktion: Utöka importen av geotaggade foton med exif_orientation
Verktyget ”Importera geotaggade foton” har uppdaterats så att värdet för parametern exif_orientation extraheras till utdatatabellen. Då kan karttips och andra HTML-komponenter konfigureras så att fotona omvandlas och visas korrekt utifrån orienteringsvärdet.

Funktionen utvecklades av [Pelle Rosenbeck Gøeg](https://api.github.com/users/pellegoeg)
### Funktion: Algoritm för export av lagerinformation
En ny algoritm för export av lagerinformation har lagts till i bearbetningsverktygslådan. Den skapar ett polygonlager som motsvarar utbredningen för ett eller flera användardefinierade lager, med ytterligare lageruppgifter som attribut för varje polygonobjekt. Följande information kan samlas in:
- Referenssystem
- Leverantörsnamn
- Filsökväg
- Lagernamn
- Delfilter
- Beskrivning
- Upphovsangivelse

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Funktion: Algoritmer för percentil och percentilrang i cellstapel
Funktionerna i bearbetningsverktyget **Cellstatistik** har kopierats och anpassats till tre nya algoritmer som beräknar cellstatistik på liknande sätt som vanliga procentfunktioner i kalkylprogram. De nya algoritmerna är:
- **Percentil i cellstapel**
- **Percentilrang i cellstapel från värde**
- **Percentilrang i cellstapel från rasterlager**

Percentilalgoritmen beräknar endast percentiler från ett inmatat bråkvärde mellan 0 och 1. Ett raster med percentilrang kan också beräknas utifrån ett värderaster. Då kan användaren beräkna percentilrang per cell med värden från en datamängd, till exempel ett samplingslager.

Alla algoritmer erbjuder olika metoder för att beräkna percentiler och percentilrang:

**Percentil:** - Närmaste rang - Inkluderande linjär interpolering (se funktionen *PERCENTILE.INC* i LibreOffice och Microsoft Excel) - Exkluderande linjär interpolering (se funktionen *PERCENTILE.EXC* i LibreOffice och Microsoft Excel)

**Percentilrang:** - Inkluderande linjär interpolering (se funktionen *PERCENTRANK.INC* i LibreOffice och Microsoft Excel) - Exkluderande linjär interpolering (se funktionen *PERCENTRANK.EXC* i LibreOffice och Microsoft Excel)

![bild39](images/entries/febde74bab33bb165971509e90fb112c4b643001.webp)

Den här funktionen utvecklades av [Clemens Raffler](https://api.github.com/users/root676)
### Funktion: Bearbetningsalgoritm för punkter till linjer
En inbyggd bearbetningsalgoritm i C++ skapar linjelager från punktlager. Den liknar den befintliga Python-algoritmen *Punkter till bana* men har fler funktioner:
- Lagt till stöd för *naturlig sortering* (”10” \> ”9”)
- Undvik att skapa ogiltiga linjer med en enda nod
- Undvik att skapa slutna linjer med två noder

Den här funktionen utvecklades av [uclaros](https://api.github.com/users/uclaros)
## Program- och projektalternativ
### Funktion: Dolda lager
QGIS-projekt stöder nu dolda lager som kan ingå i projektet utan att visas i innehållsförteckningen.

Lageregenskapen kan ställas in på fliken **Datakällor** i projektegenskaperna och har API-stöd för textfiltrering.

![bild40](images/entries/95af3e621abc52bc04d94eca629279df2b987961.gif)

Funktionen finansierades av **ARPA Piemonte**

Den här funktionen utvecklades av [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funktion: Anpassad definition av ”Fullständig utbredning”
En ny flik, ”Vysinställningar”, har lagts till i projektegenskaperna med möjlighet att manuellt ange projektets fulla utbredning. Den angivna utbredningen används när man zoomar till full utbredning i stället för den beräknade eller största utbredningen för alla lager. Det är användbart för att ange ett visst intresseområde för ett projekt och hindrar inte användaren från att ”zooma ut” längre än den angivna utbredningen.

![bild41](images/entries/d0109e9db23e15765f201c3b292f23fa4230b608.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Växla nätverkscache i QgsNetworkAccessManager
En kryssruta i nätverksloggens panel låter nu användarna tillfälligt inaktivera nätverkscachen, vilket är användbart vid felsökning av QGIS nätverksaktivitet eller testning av ändringar på serversidan.

Inställningen är tillfällig och glöms när QGIS avslutas.

![bild42](images/entries/0115a38666f35166fa9e6fd53791a7bc8f73b6dc.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Bläddrare
### Funktion: Samla anslutningar till ArcGIS Feature Service och ArcGIS Map Service i QGIS webbläsarpanel
De separata anslutningarna ”ArcGIS Feature Service” och ”ArcGIS Map Service” i bläddraren har ersatts med en gemensam anslutning och nod, **”ArcGIS REST-servrar”**, som ger en samlad vy över servern och visar båda tjänstetyperna.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Bläddra i ArcGIS REST efter innehållsgrupper
Anslutningar till ArcGIS Feature Service med angivna Portal-slutpunkter kan visas efter innehållsgrupp i datakällpanelen.

Om Portal-slutpunkterna är angivna visas mapparna ”Grupper” och ”Tjänster” när anslutningen expanderas i bläddraren, i stället för den vanliga fullständiga tjänstelistan. När gruppmappen expanderas visas alla innehållsgrupper som användaren tillhör. Varje grupp kan sedan expanderas för att visa dess tjänster.

Funktionen finansierades av [SRK Consulting](https://www.srk.com)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Dataleverantörer
### Funktion: Inbyggd DXF-exportalgoritm
Gör det möjligt att exportera ett eller flera lager till en enda DXF-fil. För varje indatalager kan användarna välja vilket attribut som ska användas för att dela upp ett lager i flera utdatalager.

Implementerar en inbyggd DXF-exportalgoritm med funktionaliteten i `QgsDxfExport`, som också används av `Projekt -> Importera/exportera -> Exportera projekt till DXF`.

![bild43](images/entries/7800af6d2597ad04650532f201c8d4ee005c8e53.gif)

Den här funktionen utvecklades av [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funktion: Ytterligare geometrityper för PostGIS-export
Några av de geometrityper som är tillgängliga i GDAL-kommandot ogr2ogr för export till PostGIS-databaser har lagts till i verktygets gränssnitt. Funktionen gör det också möjligt att ange vektordimensioner för exporterade data och löser ärende [39003](https://github.com/qgis/QGIS/issues/39003).

![bild44](images/entries/48415fefe669fa93d5c7e13959c4a35e6dab60e2.gif)

Funktionen utvecklades av [mazano](https://api.github.com/users/NyakudyaA)
### Funktion: Förbättrade nätverksförfrågningar med GDAL
En hjälparklass, QgsCPLHTTPFetchOverrider, har lagts till och används i OGR-leverantören för att omdirigera GDAL:s CPL HTTP-anrop via QgsBlockingNetworkRequest. Det gör att GDAL kan använda QGIS nätverksleverantör i stället för att omdirigera förfrågningar via cURL. Metoderna head(), put() och deleteResource() har lagts till i QgsBlockingNetworkRequest.

Den här funktionen utvecklades av [Even Rouault](https://api.github.com/users/rouault)
### Funktion: Skrivskyddade genererade fält
En API-metod har lagts till som ser till att skrivskyddade genererade kolumner inte visas i redigerare.

Den här funktionen utvecklades av [Julien Cabieces](https://api.github.com/users/troopa81)
### Funktion: Snabbare MSSQL-inläsning med fördefinierade parametrar
För att minska inläsningstiderna kan kartlagrets utbredning beräknas i förväg och primärnycklar anges. Då slipper QGIS beräkna dessa egenskaper och prestandan förbättras.

Detta görs genom att utöka tabellerna dbo.geometry_columns med följande extra kolumner, som databasadministratörer kan fylla i:
- Utbredning: qgis_xmin, qgis_xmax, qgis_ymin, qgis_ymax
- Primärnyckel: qgis_pkey

I widgeten för databasanslutningar finns nu två extra kryssrutor som använder dessa parametrar:
- Använd lagrets utbredning från extrakolumnerna
- Använd primärnyckeln från extrakolumnen

![bild45](images/entries/3d77459436d542190afa88f6d927be7f8245dbf0.gif)

Funktionen finansierades av [ms.GIS](http://msgis.com/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Filtrera scheman för MS SQL
Användarna kan nu filtrera tillgängliga scheman för MS SQL-anslutningar. Widgeten för databasanslutningar har alternativ för att filtrera scheman så att endast önskade scheman visas i QGIS datakällor.

![bild46](images/entries/1e2fe1a94747c9aa2fbbaab3053bfc6631cfbb22.gif)

Funktionen finansierades av [ms.GIS](http://msgis.com/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Stöd för SAP HANA-databaser
QGIS stöder nu SAP HANA-databaser. SAP HANA är en minnesbaserad databas med en OGC-kompatibel rumslig motor. En kostnadsfri expressutgåva finns på www.sap.com.

Funktionen utvecklades av [Maxim Rylov](https://api.github.com/users/mrylov)
### Funktion: Stödet för DB2 fasas ut
**DB2-datakällan har markerats som föråldrad** och är som standard dold i QGIS gränssnitt.

QGIS har valt en varsam metod för att ta bort kärnleverantörer som inte längre underhålls. Användare kan aktivera stödet för utfasade leverantörer genom att sätta den dolda inställningen `providers/showDeprecated` till *true*.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: API för Oracle-anslutningar
QGIS API innehåller nu *QgsAbstractDatabaseProviderConnection* för Oracle-datakällan.

Funktionen finansierades av Metropole de Lille

Den här funktionen utvecklades av [Julien Cabieces](https://api.github.com/users/troopa81)
### Funktion: Lägg till avancerade alternativ för import av rasterdata
En ny funktion gör det möjligt att ange avancerade parametrar när lager importeras med GDAL-datakällan. Det ger nya möjligheter, särskilt när förväntade problem och brister i datamängder behöver kringgås.

![bild47](images/entries/5d7ccf71a162d927706fd6e6517a67452ec653e1.webp)

Den här funktionen utvecklades av Mathieu Pellerin
## QGIS Server
### Funktion: Symbolskala för GetLegendGraphics
QGIS Servers WMS-begäran GetLegendGraphics stöder nu att minsta och största skalnämnare inkluderas vid export av symboler till JSON

Den här funktionen utvecklades av [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funktion: Dra och släpp för WMS-svaret GetFeatureInfo
I formulärredigeraren går det att ändra attributens ordning och lägga till grupper och undergrupper genom att dra och släppa. Funktionen har utökats så att WMS-svaret GetFeatureInfo kan innehålla grupper och undergrupper och så att innehållet kan ändras och ordnas om i formulärredigeraren.

Den här funktionen utvecklades av [mhugent](https://api.github.com/users/mhugent)
## Programmerbarhet
### Funktion: Kör flera poster från kommandohistorikens dialogruta
QGIS Python-konsol kan nu köra flera markerade kommandon från historikdialogrutan genom den nya knappen **Klistra in**.

![bild48](images/entries/1de42c7dc35c2b73dce1605a3c36b97166d81850.webp)

Funktionen utvecklades av [Salvatore Larosa](https://api.github.com/users/slarosa)
### Funktion: Aktivera eller inaktivera insticksmoduler från kommandoraden
Kommandoradsverktyget qgis_process har fått nya kommandon för att aktivera eller inaktivera insticksmoduler enligt följande:
- `qgis_process plugins enable plugin_name`: aktiverar den angivna insticksmodulen
- `qgis_process plugins disable plugin_name`: inaktiverar den angivna insticksmodulen

Detta förbättrar automatiseringen i QGIS och gör det möjligt att använda insticksmoduler utan grafiskt gränssnitt med qgis_process.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Viktiga rättningar
### Funktion: Felrättningar av Alessandro Pasotti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) |
| --- | --- | --- | --- |
| Krasch med VRT-lager som använder Python-pixelfunktioner | [#41048](https://github.com/qgis/QGIS/issues/41048) | Fungerar för mig |  |
| Kan inte ange attribut och spara ändringar i en PostGIS-tabell när användaren endast har INSERT-behörighet | [#40922](https://github.com/qgis/QGIS/issues/40922) | [PR #41059](https://github.com/qgis/QGIS/pull/41059) | Nej |
| GeoPackage-lagrets namn kortas av när filnamnet innehåller fler än en punkt | [#40864](https://github.com/qgis/QGIS/issues/40864) | [PR #41061](https://github.com/qgis/QGIS/pull/41061) | Nej |
| Det går inte att högerklicka på en GeoPackage-tabell i QGIS webbläsarpanel | [#40856](https://github.com/qgis/QGIS/issues/40856) | Fungerar för mig |  |
| Ett tomt tillfälligt arbetslager som gjorts permanent kan inte redigeras | [#38834](https://github.com/qgis/QGIS/issues/38834) | [PR #41075](https://github.com/qgis/QGIS/pull/41075) | Nej |
| Uppdatera MXE-bygget, flera problem | Flera problem | [Incheckning afff8ba7be2794fe521a462feaf83b1a5d7cce63](https://github.com/qgis/QGIS/commit/afff8ba7be2794fe521a462feaf83b1a5d7cce63) [PR #40923](https://github.com/qgis/QGIS/pull/40923) | Ja (CI) |
| Det går inte att ändra värdet i vertexredigeraren när språkinställningarna använder kommatecken som decimalavgränsare | [#29682](https://github.com/qgis/QGIS/issues/29682) | [PR #41082](https://github.com/qgis/QGIS/pull/41082) | [PR #41607](https://github.com/qgis/QGIS/pull/41607) |
| Tom sträng '' visas som NULL för ett SpatiaLite-lager som använder OGR-leverantören | [#41076](https://github.com/qgis/QGIS/issues/41076) | [PR #41109](https://github.com/qgis/QGIS/pull/41109) | [PR #41123](https://github.com/qgis/QGIS/pull/41123) |
| Felaktig WFS 2.0.0-begäran returnerar dubblerade objekt | [#41087](https://github.com/qgis/QGIS/issues/41087) | [PR #41169](https://github.com/qgis/QGIS/pull/41169) | Nej |
| Inkonsekventa objekt-id:n i serverns WMS GetFeatureInfo | [#41124](https://github.com/qgis/QGIS/issues/41124) | [PR #41137](https://github.com/qgis/QGIS/pull/41137) | [PR #41148](https://github.com/qgis/QGIS/pull/41148) |
| WMS ger LayerNotDefined när lagernamnet innehåller plustecken (+) | [#41116](https://github.com/qgis/QGIS/issues/41116) | [PR #41211](https://github.com/qgis/QGIS/pull/41211) | [PR #41331](https://github.com/qgis/QGIS/pull/41331) |
| QGIS Server WFS 1.1: problem med axelordning | [#36584](https://github.com/qgis/QGIS/issues/36584) | [PR #41242](https://github.com/qgis/QGIS/pull/41242) | [PR #41608](https://github.com/qgis/QGIS/pull/41608) |
| Rasterexport (Spara som …) fungerar inte om QGIS språkinställningar använder kommatecken som decimalavgränsare | [#41284](https://github.com/qgis/QGIS/issues/41284) | [PR #41316](https://github.com/qgis/QGIS/pull/41316) | [PR #41330](https://github.com/qgis/QGIS/pull/41330) |
| QGIS Server WFS returnerar ogiltig GML vid kedjad WFS | [#41292](https://github.com/qgis/QGIS/issues/41292) | [PR #41335](https://github.com/qgis/QGIS/pull/41335) | [PR #41387](https://github.com/qgis/QGIS/pull/41387) |
| Bättre hantering av dubblerade FID:n i GPKG-filer | [#41156](https://github.com/qgis/QGIS/issues/41156) | Fungerar för mig |  |
| Det går inte att skapa nya tabeller i en GeoPackage i QGIS webbläsarpanel | [#41342](https://github.com/qgis/QGIS/issues/41342) | [PR #41355](https://github.com/qgis/QGIS/pull/41355) | [PR #41403](https://github.com/qgis/QGIS/pull/41403) |
| QGIS kraschar när formuläret för att lägga till ett underordnat objekt avbryts | [#41295](https://github.com/qgis/QGIS/issues/41295) | [PR #41375](https://github.com/qgis/QGIS/pull/41375) | Ej tillämpligt |
| Gruppen saknar namn vid import av underlager från datakällpanelen | [#41343](https://github.com/qgis/QGIS/issues/41343) | [PR #41379](https://github.com/qgis/QGIS/pull/41379) | [PR #41402](https://github.com/qgis/QGIS/pull/41402) |
| Identifieringsverktyget fungerar inte längre på lager från ArcGIS-karttjänster | [#41311](https://github.com/qgis/QGIS/issues/41311) | [PR #41427](https://github.com/qgis/QGIS/pull/41427) | [PR #41430](https://github.com/qgis/QGIS/pull/41430) |
| Signalen committedAttributeValuesChanges skickas inte när projektet använder automatiskt transaktionsläge | [#41477](https://github.com/qgis/QGIS/issues/41477) | [PR #41539](https://github.com/qgis/QGIS/pull/41539) | Riskabelt |
| Projektfilen lagrar inte variabler med formaterad text | [#41541](https://github.com/qgis/QGIS/issues/41541) | Fel uppströms i Qt |  |
| En ny rumslig tabell med index i en GeoPackage ger alltid en varning | [#41436](https://github.com/qgis/QGIS/issues/41436) | [PR #41556](https://github.com/qgis/QGIS/pull/41556) | [PR #41609](https://github.com/qgis/QGIS/pull/41609) |
| Tom lista för ”Uteslut lager” i serverinställningarna för projekt sparade i GPKG-filer eller PostgreSQL-databaser | [#40552](https://github.com/qgis/QGIS/issues/40552) | [PR #41605](https://github.com/qgis/QGIS/pull/41605) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.qcooperative.net/)
### Funktion: Felrättningar av Peter Petrik
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) |
| --- | --- | --- | --- |
| Okänd lagertyp circle hoppas över i vektorplattor | [#41529](https://github.com/qgis/QGIS/issues/41529) | [PR #41584](https://github.com/qgis/QGIS/pull/41584) | Att göra |
| Lösenord kan inte sparas i nyckelringen i macOS med QGIS 3.16 | [#40541](https://github.com/qgis/QGIS/issues/40541) | [QGIS-Mac-Packager PR #112](https://github.com/qgis/QGIS-Mac-Packager/pull/112) | Automatiskt |
| Symbolen _curl_mime_addpart hittas inte vid GDAL-sammanslagning | [QGIS-Mac-Packager-ärende #111](https://github.com/qgis/QGIS-Mac-Packager/issues/111) | [QGIS-Mac-Packager PR #112](https://github.com/qgis/QGIS-Mac-Packager/pull/112) | Automatiskt |
| initGUI() orsakar ett segmenteringsfel i macOS med fristående PyQGIS | [#40378](https://github.com/qgis/QGIS/issues/40378) | Svarat med korrigeringen av skriptet |  |
| En instans av QgsCompoundColorWidget kraschar när QgsApplication::colorSchemeRegistry() är tom \\ | [#28208](https://github.com/qgis/QGIS/issues/28208) | Ogiltigt |  |
| Inkludera saknade teckensnitt i bygget | [QGIS-Mac-Packager-ärende #105](https://github.com/qgis/QGIS-Mac-Packager/issues/105) | [PR #41412](https://github.com/qgis/QGIS/pull/41412) | Behövs inte? |
| Felaktig hantering av GRIB-datavärden | [#37504](https://github.com/qgis/QGIS/issues/37504) | Kan inte återskapa felet i QGIS 3.16 på macOS |  |
| Fel vid öppning av nätdata i .2dm- och .xmdf-format | [#40385](https://github.com/qgis/QGIS/issues/40385) | [PR libspatialindex #221](https://github.com/libspatialindex/libspatialindex/pull/221) | Automatiskt |
| Fel i r.watershed på macOS | [#40996](https://github.com/qgis/QGIS/issues/40996) | [QGIS-Mac-Packager Incheckning 7238782](https://github.com/qgis/QGIS-Mac-Packager/commit/7238782f4b3408f1d69b2adbafe52d9698c4f20c) | [QGIS-Mac-Packager Incheckning 7238782](https://github.com/qgis/QGIS-Mac-Packager/commit/7238782f4b3408f1d69b2adbafe52d9698c4f20c) |
| OpenCL-acceleration hittas inte på macOS | [#41182](https://github.com/qgis/QGIS/issues/41182) | [PR #41374](https://github.com/qgis/QGIS/pull/41374) | [GitHub-incheckning](https://github.com/nyalldawson/QGIS/commit/997d3c1ab8386a5035b70a65e9843ec64feaa377) |
| Proj.db hittas inte för SAGA-verktygen i nattbygget av QGIS 3.17 för Mac | [#41606](https://github.com/qgis/QGIS/issues/41606) | [QGIS-Mac-Packager Incheckning 7a71390](https://github.com/qgis/QGIS-Mac-Packager/commit/7a713903cf001a9e156eac60e25e84789e1e534a) | Automatiskt |
| [Mesh][Gränssnitt] Ändring av inställningar för färgrampsskuggning av 2D-konturer visar förvirrande widgetar | \"[#39571](https://github.com/qgis/QGIS/issues/39571) | [PR #41442](https://github.com/qgis/QGIS/pull/41442) | Behövs inte? |
| QGIS kraschar när ”Öppna katalog” väljs i snabbmenyn för senaste projekt | [PR #41591](https://github.com/qgis/QGIS/pull/41591) | [PR #41591](https://github.com/qgis/QGIS/pull/41591) | Att göra |
| Datadefinierad inställning i HTML-ram fungerar inte | [#41590](https://github.com/qgis/QGIS/issues/41590) | Utredning klar |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Funktion: Felrättningar av Even Rouault
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) |
| --- | --- | --- | --- |
| PostgreSQL-leverantören stöder inte specialtecken för autentisering i Windows | [#41132](https://github.com/qgis/QGIS/issues/41132) | [PR #41144](https://github.com/qgis/QGIS/pull/41144) | [PR #41179](https://github.com/qgis/QGIS/pull/41179) |
| XML-import av WMS/WFS-anslutningar misslyckas utan meddelande om två anslutningar har samma namn | [#39758](https://github.com/qgis/QGIS/issues/39758) | [PR #41145](https://github.com/qgis/QGIS/pull/41145) | [PR #41195](https://github.com/qgis/QGIS/pull/41195) |
| QgsAttributeWidgetRelationEditWidget::setRelationEditorConfiguration(): undvik krasch vid skadad relation | [#40495](https://github.com/qgis/QGIS/issues/40495) | [PR #41147](https://github.com/qgis/QGIS/pull/41147) | [PR #41175](https://github.com/qgis/QGIS/pull/41175) |
| [Bearbetning] Skala om raster ger felaktiga resultat | [#41084](https://github.com/qgis/QGIS/issues/41084) | [PR #41155](https://github.com/qgis/QGIS/pull/41155) | [PR #41194](https://github.com/qgis/QGIS/pull/41194) |
| QGIS använder inte det spatiala PostGIS-indexet för geografikolumnen | [#39453](https://github.com/qgis/QGIS/issues/39453) | [PR #41296](https://github.com/qgis/QGIS/pull/41296) | [PR #41301](https://github.com/qgis/QGIS/pull/41301) |
| GeoPackage med DateTime-fält (tidsurval) beter sig olika vid ritning och i attributtabellen | [#41074](https://github.com/qgis/QGIS/issues/41074) | Analys av problemet |  |
| Krasch med VRT-lager som använder Python-pixelfunktioner | [#41048](https://github.com/qgis/QGIS/issues/41048) | [GDAL PR 3424](https://github.com/OSGeo/gdal/pull/3424) | [GDAL-incheckning a2ed089](https://github.com/OSGeo/gdal/commit/a2ed0894b83e023e21a6dfa19fa399d0784b339a) |
| Tomma lagernamn när rasterlager läggs till från GDAL/OGCAPI-drivrutinen | [#41428](https://github.com/qgis/QGIS/issues/41428) | [PR #41452](https://github.com/qgis/QGIS/pull/41452) | Olämpligt |
| Importerad GeoTIFF använder inte datautbredningen för att välja referenssystem – NAD83 kontra NAD83(CSRS) | [#41456](https://github.com/qgis/QGIS/issues/41456) | Ogiltigt |  |
| Georefererare: åtgärda krasch med .points-filer som skapats av äldre QGIS-versioner | Inte rapporterat | [PR #41480](https://github.com/qgis/QGIS/pull/41480) | Ej tillämpligt |
| Krasch vid inläsning av ArcGIS Community Map-vektorplattor | [#41401](https://github.com/qgis/QGIS/issues/41401) | [PR #41481](https://github.com/qgis/QGIS/pull/41481) | [PR #41516](https://github.com/qgis/QGIS/pull/41516) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Even Rouault](http://www.spatialys.com/)
### Funktion: Felrättningar av Julien Cabieces
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) |
| --- | --- | --- | --- |
| Antalet poster har försämrats för vyer | [#41188](https://github.com/qgis/QGIS/issues/41188) | Kommer inte att rättas |  |
| Heltalsöverskridanden när virtuella lager skapas och sparas | [#40503](https://github.com/qgis/QGIS/issues/40503) | [PR #41332](https://github.com/qgis/QGIS/pull/41332) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Verktyget för brytpunkter använder gamla cachade data som skadar data i databasen | [#40720](https://github.com/qgis/QGIS/issues/40720) | [PR #41357](https://github.com/qgis/QGIS/pull/41357) | [PR #41509](https://github.com/qgis/QGIS/pull/41509) |
| WMS-lagermetadata: antalet tillgängliga referenssystem är fel | [#40318](https://github.com/qgis/QGIS/issues/40318) | [PR #41363](https://github.com/qgis/QGIS/pull/41363) |  |
| Lagervariabler saknas i algoritmen Fältkalkylator i QGIS 3.16.1 | [#40255](https://github.com/qgis/QGIS/issues/40255) | [PR #41417](https://github.com/qgis/QGIS/pull/41417) | [PR #41510](https://github.com/qgis/QGIS/pull/41510)/ |
| Filtret tillämpas inte på duplicerade lager | [#40349](https://github.com/qgis/QGIS/issues/40349) | Återkoppling |  |
| Kan inte spara resultat till PostgreSQL-databasen vid iteration över objekt i bearbetningsalgoritmer | [#39620](https://github.com/qgis/QGIS/issues/39620) | [PR #41446](https://github.com/qgis/QGIS/pull/41446) |  |
| Ett avslutat Python-anrop till \--processing.run(\'qgis:fieldcalculator\'\-- fångar inte division med noll | [#37737](https://github.com/qgis/QGIS/issues/37737) | Redan åtgärdat |  |
| Uttryckskontrollen visar inga fält när alternativet Endast markerade objekt är valt | [#40055](https://github.com/qgis/QGIS/issues/40055) | [PR #41457](https://github.com/qgis/QGIS/pull/41457) | [PR #41511](https://github.com/qgis/QGIS/pull/41511) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Julien Cabieces](https://oslandia.com/en/)
### Funktion: Felrättningar av Nyall Dawson
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till ändring (GitHub) | Ändring för bakåtportering till 3.16 (GitHub) |
| --- | --- | --- | --- |
| Åtgärdar att textredigeringswidgeten visar strängen ”NULL” för obestämt tillstånd | Inte rapporterat | [Incheckning fa91357](https://github.com/qgis/QGIS/commit/fa9135792574ff5dbbd1ab53d15faec3d190e3db) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| [Layouter] Visa rätt uttryckskontext för textformatswidgetar för attribut- och manuella tabeller | Inte rapporterat | [Incheckning f337271](https://github.com/qgis/QGIS/commit/f3372716060f2c1eecff46c99c999b66505504fc) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Åtgärda felaktigt felmeddelande när attributändringar sparas i lager med sammanfogningar | Inte rapporterat | [Incheckning 01889d9](https://github.com/qgis/QGIS/commit/01889d96b22757028e62c156a945ae8b86e69a68) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Åtgärda missvisande JSON-felmeddelande när ett attributformulär inte kan spara ändringar | Inte rapporterat | [Incheckning fd657be](https://github.com/qgis/QGIS/commit/fd657bee96c2b58c035a69a71fd58d1cb409770e) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Åtgärdar att projektinställningen ”Undvik rutartefakter” inte har någon effekt på servern | [#37679](https://github.com/qgis/QGIS/issues/37679) | [Incheckning 04d6ea9](https://github.com/qgis/QGIS/commit/04d6ea99b43fb8e426dc1cb31b2b7e913aca203c) | Inte lämpligt |
| Undvik krasch när en relation skapas där fältnamnen skiljer sig i skiftläge från lagrets fältnamn | Inte rapporterat | [Incheckning 0f49cb9](https://github.com/qgis/QGIS/commit/0f49cb909732882e4c0b3ba26a6987fff95e29ea) | [Incheckning c708ca58](https://github.com/qgis/QGIS/commit/c708ca58e81734abed0193d596a451609edd295a) |
| Åtgärda att knapparna för att lägga till och ta bort saknar ikoner i dialogrutorna för att skapa relationer | Inte rapporterat | [Incheckning 2e81dbc](https://github.com/qgis/QGIS/commit/2e81dbcc50e510afc9033be9a99bfcb2512f6fd9) | Ej tillämpligt |
| Åtgärda återställning av tidigare alternativ för GDAL-algoritmens rasterskapande när en algoritm körs från bearbetningshistoriken | Inte rapporterat | [Incheckning 645397e](https://github.com/qgis/QGIS/commit/645397e83d88c124e8ca8faa46b304c2e74ec3e9) | [Incheckning c708ca5](https://github.com/qgis/QGIS/commit/c708ca58e81734abed0193d596a451609edd295a) |
| Åtgärda att inställning av aktuella GDAL-profilalternativ tillfälligt skriver över en av de sparade GDAL-profilerna | [#41378](https://github.com/qgis/QGIS/issues/41378) | [Incheckning 7ff0187](https://github.com/qgis/QGIS/commit/7ff01871d0c72b92070aed3b66f95f7f268ce6e0) | [Incheckning c708ca58e](https://github.com/qgis/QGIS/commit/c708ca58e81734abed0193d596a451609edd295a) |
| Åtgärdar krasch när en modellfil körs via qgis_process med --json | Inte rapporterat | [Incheckning ccd4fb6](https://github.com/qgis/QGIS/commit/ccd4fb67eb309a077e959df60c0d3556321453da) | [Incheckning 8bda37c](https://github.com/qgis/QGIS/commit/8bda37ca0f2b914fa5fe9916398a2d08c1ef774d) |
| När etiketteringen tar lång tid ska kartduken inte tömmas mellan avslutad lagerrendering och slutläget | Inte rapporterat | [Incheckning 1beb1bd](https://github.com/qgis/QGIS/commit/1beb1bdc788ba64f826c54d3ab587fcc5289afb4) | Ej tillämpligt |
| Iterera inte över alla markerade objekt flera gånger (en gång per fält) när attributformuläret öppnas | [#41366](https://github.com/qgis/QGIS/issues/41366) | [Incheckning c661359](https://github.com/qgis/QGIS/commit/c6613593c72ac0411417d5a9aacf0335d52c4e66) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Åtgärda felaktigt filteruttryck för objektförfrågan när den regelbaserade återgivaren använder en NOT IN-regel | Inte rapporterat | [Incheckning a895598](https://github.com/qgis/QGIS/commit/a89559879743242d2b7138c2d3d73179c380af97) | [Incheckning 5eec9e4](https://github.com/qgis/QGIS/commit/5eec9e42f3e4ddeb17f63a194df7a1f9ccb2e5e5) |
| Fråga efter befintliga målfält för resultatfälten i Summera linjelängd och Räkna punkter i polygoner vid körning på plats | [#39807](https://github.com/qgis/QGIS/issues/39807) | [Incheckning 12e8130](https://github.com/qgis/QGIS/commit/12e8130beb0836fe18bf741f5ad26bf599feb84f) | Inte lämpligt |
| Åtgärda krasch när projektet saknar lager | Inte rapporterat | [Incheckning 039bc20](https://github.com/qgis/QGIS/commit/039bc202733d57e5daaa13d417eb78b2c072851d) | Ej tillämpligt |
| [Bearbetning] Åtgärdar ett undantag i algoritmsökarens filter när en algoritm saknar grupp | Inte rapporterat | [Incheckning 46dbd8b](https://github.com/qgis/QGIS/commit/46dbd8b2d6275256779c14938de7424ab1053d7a) | [Incheckning 7ef7b17](https://github.com/qgis/QGIS/commit/7ef7b17f2601bd8ee8f31dc5be7a69b90c89550f) |
| Visa fler omsamplingsmetoder som GDAL stöder som alternativ för ”tidig” rasteromsampling | [#40746](https://github.com/qgis/QGIS/issues/40746) | [Incheckning 13fbcd1c](https://github.com/qgis/QGIS/commit/13fbcd1cff3dfa31a7c592566de9d2f5be1cf965) | Inte lämpligt |
| [Bearbetning] Lägg till kommandon i qgis_process för att aktivera eller avaktivera insticksmoduler från kommandoraden | [#41218](https://github.com/qgis/QGIS/issues/41218) | [Incheckning d140970](https://github.com/qgis/QGIS/commit/d1409703fbc1eff1c80cc0895e53e2764f332e92) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Åtgärdar transparens för ImageServer-lager som lagts till via QGIS webbläsarpanel | [#41126](https://github.com/qgis/QGIS/issues/41126) | [Incheckning 9fb554f](https://github.com/qgis/QGIS/commit/9fb554fde0348c3a78aad6070c6c83986e5470ab) | Inte lämpligt |
| [Server] Hoppa över trasiga projekt på startsidan i stället för att blockera hela sidan | Inte rapporterat | [Incheckning e4a4b83](https://github.com/qgis/QGIS/commit/e4a4b832dff47e552271c8b024eb8105b88483cb) | Inte lämpligt |
| Uppdatera automatiskt kartduken och layouterna om de använder ett användardefinierat referenssystem som ändras | Inte rapporterat | [Incheckning ea57cfe](https://github.com/qgis/QGIS/commit/ea57cfea1ff4320b2bd6b7e6be5aea699bdeabe3) | Inte lämpligt |
| Visa inte dubbla rader för ”source” och ”path” för lokala filer | Inte rapporterat | [Incheckning 8aa9c6a](https://github.com/qgis/QGIS/commit/8aa9c6a142523aed85ce74d70b93c04553e13dc0) | Ej tillämpligt |
| Åtgärda hämtning av SQL-resultat från GeoPackage-filer | [#40856](https://github.com/qgis/QGIS/issues/40856) | [Incheckning f65fe3d](https://github.com/qgis/QGIS/commit/f65fe3dbc95a7f38b24271e9fb979eed68823cff) |  |
| Använd inte indatafältet som standard för valfria uttrycksparametrar | [#41063](https://github.com/qgis/QGIS/issues/41063) | [Incheckning 1fed902](https://github.com/qgis/QGIS/commit/1fed9020a21a3f3deb9cece03ebb533aeae8c6a2) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| [Layouter] Uppdatera alltid etiketten efter textändringar | [#40203](https://github.com/qgis/QGIS/issues/40203) | [Incheckning 5d14c61](https://github.com/qgis/QGIS/commit/5d14c61f224e0f3621f701f96aa499ab355e1888) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Åtgärda att egenskaper som bara hör till fyllningssymboler, exempelvis ringfilter, visas för linjesymboler i vissa sammanhang | [#33398](https://github.com/qgis/QGIS/issues/33398) | [Incheckning 9cba248](https://github.com/qgis/QGIS/commit/9cba2489bcde55ee6e072dc7690ff2401928c507) | Inte lämpligt |
| Se till att stilpanelen för lager uppdateras när objekt i teckenförklaringen växlas via lagerträdets meny | [#40630](https://github.com/qgis/QGIS/issues/40630) | [Incheckning 457d661](https://github.com/qgis/QGIS/commit/457d6618ad6e9843b785854cf85ab5a0b815cd8c) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Åtgärdar återgivning av symbollager för vektorfältsmarkörer när kartan roteras | [#40916](https://github.com/qgis/QGIS/issues/40916) | [Incheckning 157bdca](https://github.com/qgis/QGIS/commit/157bdcab884dde6523e78897ec1a8618a26b6d06) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Åtgärda att markörlinjens symbollager återger noder för segmenterade versioner av böjda geometrier i stället för de verkliga noderna | [#39750](https://github.com/qgis/QGIS/issues/39750) | [Incheckning 71090b0](https://github.com/qgis/QGIS/commit/71090b077f6968eef2c428d2de74c63c78f3f3a1) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Åtgärda att skalstocksdekorationen använder fel kartutbredning när ett projekt återställs | [#40748](https://github.com/qgis/QGIS/issues/40748) | [Incheckning f1ea5a9](https://github.com/qgis/QGIS/commit/f1ea5a9c560eaba6f3947cc8447d6f25226c2b5d) | [Incheckning 6b1e67d](https://github.com/qgis/QGIS/commit/6b1e67dd947e41359a7ad3d1a8f44ef1ec20b442) |
| Åtgärda saknade menyalternativ vid högerklick på identifieringsresultat för andra lagertyper än vektorlager | Inte rapporterat | [Incheckning 176e972](https://github.com/qgis/QGIS/commit/176e9728c5ebb24f309369878664c2c49dc6eb16) | Inte lämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
