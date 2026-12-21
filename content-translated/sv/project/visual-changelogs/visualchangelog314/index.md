---
HasBanner: false
draft: false
releaseDate: '2020-06-19'
section: projekt
sidebar: true
title: Ändringslogg för QGIS 3.14
type: visual-changelog

---
{{<content-start >}}
# Ändringslogg för QGIS 3.14{#changelog314 }
![bild1](images/splash.jpeg)

Utgivningsdatum: 2020-06-19

Ännu en fantastisk version i raden av fina QGIS-versioner som vi har tagit fram under 18 års utveckling. Den här versionen är så full av nya funktioner och förbättringar, stora som små, att det är svårt att veta var man ska börja. Bland de främsta nyheterna finns stöd för vektorplattor, stora framsteg för MDAL och meshlager samt inbyggt stöd för tidsdata i WMS-T, vektorleverantörer och meshlager och stöd för PG Raster. För dig som arbetar med kartografi och digitalisering finns också många nya alternativ!

**Tack**

Vi vill tacka utvecklarna, dokumentationsförfattarna, testarna och alla andra som frivilligt lägger ner tid och arbete eller finansierar andras insatser. Vi i QGIS-gemenskapen hoppas att du får glädje av den här versionen! Om du vill bidra med tid eller pengar eller på annat sätt hjälpa till att göra QGIS ännu bättre kan du besöka [QGIS.ORG](https://www.qgis.org/) och hjälpa till!

QGIS får stöd av givare och stödmedlemmar. På vår [givarlista](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors) finns en aktuell förteckning över dem som har bidragit ekonomiskt till projektet med stora och små belopp. Om du vill bli officiell stödmedlem i projektet kan du läsa mer på sidan om [stödmedlemskap](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships). Stödet till QGIS hjälper oss att finansiera våra regelbundna utvecklarmöten, underhålla projektets infrastruktur och bekosta felrättningar. Nedan finns en fullständig lista över nuvarande sponsorer. Ett varmt tack till er alla!

{{<fund type="active" >}}

QGIS är fri programvara och du behöver inte betala något för att använda det. Vi vill tvärtom att människor överallt ska kunna använda det oavsett ekonomisk eller social ställning. Vi tror att verktyg för rumsligt beslutsfattande kan bidra till ett bättre samhälle för hela mänskligheten.

{{<table-of-contents >}}
## Allmänt
### Funktion: Nya teckensnittsinställningar för rutnätsdekorationens anteckningar
Anteckningarna för kartdukens rutnätsdekoration kan nu anpassas helt, inklusive teckensnittsfärg, buffert och annat.

![bild8](images/entries/14b7cf800ef293ac3ea3f00d12a30022876e713c.webp)

Funktionen finansierades av iMHere Asia

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Tid
### Funktion: Inställning för kumulativt tidsintervall i tidskontrollen
Lägger till en inställning i tidshanteraren som gör animationens tidsintervall kumulativt. Alla bildrutor får då samma startdatum och starttid men olika slutdatum och sluttider.

Detta är användbart om du vill samla data i din tidsvisualisering i stället för att visa ett ”rörligt tidsfönster” över dina data.

![bild2](images/entries/90da13821bfde46aa6d9d951fb9a31bf27d85656.gif)

Den här funktionen finansierades av [Meteorological Service of Canada](https://weather.gc.ca)

Den här funktionen utvecklades av [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
### Funktion: Lägg till läget ”Rita om enbart lagret” för tidsberoende vektorlager
I detta läge ritas lagret automatiskt om när tidsintervallet ändras, men objekten filtreras inte efter tid.

Den här inställningen är användbar när lagrets symbolik varierar med tidsintervallet, till exempel när lagret använder tidsberoende regelbaserade renderaruttryck eller uttryck för datadefinierad symbolik.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Lägg till grundläggande tidsstöd för vektorlager
Detta ger vektorlager några grundläggande inbyggda tidsfunktioner:
- Statiskt tidsintervall för lagret (som för rasterlager). Här anges ett enda statiskt tidsintervall som gäller hela lagret. Alla objekt i lagret visas när kartvyns tidsintervall överlappar lagrets tidsintervall
- ”Ett fält med datum och tid”: Gör det möjligt att välja ett enda Date- eller DateTime-fält i lagret. Objekten visas när fältvärdet ligger inom kartvyns tidsintervall
- ”Separata fält för start- och slutdatum/tid”: Gör det möjligt att välja start- och slutdatum/tid från lagret. Objekten visas när det beräknade tidsintervallet överlappar kartvyns tidsintervall

Vi bör överväga att utöka detta i framtiden, till exempel med lägen som ”starttid + fast varaktighet”, ”starttid + varaktighet från fält” och ”start- och sluttid via uttryck”.

Några kända begränsningar och ineffektiviteter:
- För närvarande går det bara att använda Date- och DateTime-fält. Det förenklar format­hanteringen och gör att vi slipper hantera strängfält med olika DateTime-format. I framtiden bör vi tillåta val av strängfält och låta användare ange en egen DateTime-formatsträng
- Till skillnad från insticksmodulen Time Manager bygger den här metoden helt på QGIS-uttryck och objektförfrågningar för filtrering. Time Manager använder lagerfiltersträngar och försöker ange en inbyggd SQL-filtersyntax så att filtreringen sker på serversidan. Avsikten är att ge en enhetlig filtreringsmetod oavsett leverantör. Då behöver vi inte ta hänsyn till de olika SQL-syntaxer som leverantörerna använder. Kompileringen av uttryck i objektförfrågningar **bör** omvandla QGIS-uttrycken till inbyggda frågor hos leverantören, men eftersom QGIS-uttryck saknar stöd för DateTime-literaler använder vi för närvarande uttrycksfunktionen ”to_datetime” och omvandlar allt via strängar. Ingen av uttryckskompilatorerna hanterar den här funktionen, så *all* filtrering sker för närvarande i QGIS. Vi behöver lägga till funktioner för optimerat skapande av DateTime-literaler och sedan säkerställa…

Prestandan för stora lager är alltså mycket sämre än i Time Manager för närvarande, och färre funktioner finns tillgängliga, till exempel saknas interpolering. Fördelen är att vi kan använda det inbyggda tidsramverket och animera vektorlager tillsammans med mesh- och rasterlager!

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Stöd för tids-API för Postgres-raster
Stöd för tidsfunktioner har integrerats för Postgres-raster.

![bild3](images/entries/78421839-37e3d100-765b-11ea-83e5-e7e3e519155e.webp)

![bild4](images/entries/a8347da9570ae597bc17e23236e4eb4d57efb1d1.gif)

Funktionen finansierades av ARPA Piemonte

Den här funktionen utvecklades av [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funktion: Tidsinställningar för QGIS-projekt
Funktionen lägger till tidsinställningar för projekt.

Du kan ange projektets tidsintervall manuellt eller beräkna det utifrån de tidsberoende lagren i det aktuella projektet. För det senare klickar du på knappen ”Beräkna från lager”.

Implementeringen lägger grunden för en animeringsfunktion för tidsberoende lager i QGIS.

Här är ett exempel på hur projektets tidsintervall anges. ![image5](images/entries/74980472-93f2ed00-5441-11ea-8765-f35d1f69b144.gif)

Tidigare diskussioner om tidsstöd i QGIS finns [här](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/161) och [här](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/128).

Den här funktionen finansierades av [Meteorological Service of Canada](https://weather.gc.ca)

Den här funktionen utvecklades av [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
### Funktion: Stöd för tidsbegränsningar i WMS-T-lager
Den här funktionen gör det möjligt att begränsa WMS-lager med tidsstöd (WMS-T) i QGIS. Du kan begränsa datum- och tidsintervallet för alla tidsberoende lager från WMS-T-leverantörer.

Du kan ange det önskade datum- och tidsintervallet för lagret på källfliken i dialogrutan för lageregenskaper.

Nedan visas ett exempel på arbetsflödet. ![image6](images/entries/74638436-ee0f5c00-517c-11ea-938e-cec23c61ba29.gif)

**Obs!** *Vid förfrågningar om en enskild tidpunkt används den angivna tidpunkten om intervallets start- och sluttid är lika.*

![bild7](images/entries/b86eea9111e33e6aea345b0e0759de48eaceade9.gif)

Den här funktionen finansierades av [Meteorological Service of Canada](https://weather.gc.ca)

Den här funktionen utvecklades av [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
### Funktion: Tids-API
Funktionen tillhandahåller ett API för tidsstöd i QGIS.

Du hittar Python-API:et genom att söka efter ”Temporal” i Pythondokumentationen ([länk](https://qgis.org/pyqgis/master/search.html?q=Temporal&check_keywords=yes&area=default)).

Den här funktionen finansierades av [Meteorological Service of Canada](https://weather.gc.ca)

Den här funktionen utvecklades av [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
## Kartverktyg
### Funktion: Stöd för identifieringsverktyget för QGIS vektorrutlager.
Kartverktyget för identifiering kan nu granska attribut för objekt i vektorrutor.

![bild9](images/entries/79157425-d3501100-7dd4-11ea-8395-5c8ff1dce449.webp)

Den här funktionen finansierades av [många bidragsgivare](https://www.lutraconsulting.co.uk/blog/2020/04/02/vectortiles-donors/)

Den här funktionen utvecklades av [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Funktion: Visa en meny bredvid knapparna i skalwidgeten så att skalan kan hämtas direkt från en karta i utskriftslayouten
En skärminspelning säger mer än tusen ord:

![bild10](images/entries/78198825-34bada80-74cd-11ea-803a-90afea085b38.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Lägg till en verktygsknapp för ”Avmarkera objekt i det aktiva lagret”
![bild11](images/entries/76692569-26616780-6661-11ea-9071-fd4c712860db.gif)

Den här funktionen utvecklades av [Ivan Ivanov](https://api.github.com/users/suricactus)
## Användargränssnitt
### Funktion: Tillåt att ett lager dras och släpps mellan flera QGIS-instanser
![bild12](images/entries/77666018-b5834f00-6f80-11ea-971e-c6d7d996d37d.gif)

Den här funktionen finansierades av [QGIS Swiss user group](https://www.qgis.ch)

Funktionen utvecklades av [Denis Rouzaud](https://api.github.com/users/3nids)
### Funktion: Öppna attributtabeller som flikar
Om alternativet ”Öppna nya attributtabeller som dockningsfönster” är aktiverat öppnas nya attributtabeller som flikar ovanpå befintliga attributtabeller.

![bild13](images/entries/80049561-d8017d00-84d8-11ea-826e-d7092ac7a5c6.gif)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
## Symbolik
### Funktion: Konturrenderare för rasterlager
Den här nya renderaren ritar konturlinjer som beräknas löpande från rasterbandet i källan. Det går att ange avståndet mellan konturlinjerna och symbolen som används för att rita dem.

Det finns även stöd för ”indexkonturer”, konturlinjer med större intervall som vanligtvis ritas med en bredare linjesymbol.

Om vi genererar konturlinjer från indatarasterblock som är lika stora som vårt utdata­rasterblock skulle linjerna bli alltför detaljerade. Det går att minska detaljrikedomen med faktorn ”nedskalning”, som begär lägre upplösning för källrastret.

![bild14](images/entries/77861880-17111b00-7218-11ea-95ba-410c97830b93.webp)

Funktionen utvecklades av [Martin Dobias](https://api.github.com/users/wonder-sk)
### Funktion: Lägg till procent som storleksenhet för rasterbildmarkörer och rasterfyllningslager.
Enligt [funktionsförslaget](https://github.com/qgis/QGIS/issues/30057) lägger den här ändringen till procent av originalbildens storlek som storleksenhet för lagren **Raster Image Marker** och **Raster fill** (enligt [nirvn:s](https://github.com/qgis/QGIS/pull/34869#issuecomment-595090465) förslag).

Ett lager kan till exempel innehålla rasterbilder med olika storlekar och proportioner:

![image15](images/entries/77845535-6e3fcd00-71d1-11ea-8760-b477e75f7a3a.webp) ![image16](images/entries/77845539-726bea80-71d1-11ea-9512-0a8e6cde7b3c.webp)

Med befintliga värden för **storleksenhet** för rasterbildmarkörer ser lagret ut så här (normalstor krokodil men enorm giraff):

![bild17](images/entries/77846711-bfec5580-71d9-11ea-9afe-a52af9b2784e.webp)

eller så här (normalstor giraff men liten krokodil):

![bild18](images/entries/77846764-1eb1cf00-71da-11ea-9d6d-f468708ea726.webp)

Det nya värdet **procent** för storleksenheter är avsett att lösa problemet.

Båda enhetstesterna ”qgis_rasterfilltest” och ”qgis_rastermarkertest” skrevs om med nya kontrollbilder för att testa det föreslagna värdet **procent** för storleksenheten.

Den här funktionen utvecklades av [beketata](https://api.github.com/users/beketata)
### Funktion: Lägg till datadefinierad egenskap för teckensnittsfamilj och stil för teckensnittsmarkörer
Datadefinierade egenskaper har lagts till för teckensnittsmarkörernas teckensnittsfamilj och den nya teckensnittsstilen. Det kan vara användbart i många situationer, bland annat i flerspråkiga sammanhang där en datadefinierad egenskap kan göra att datamängder inte behöver dupliceras.

![bild19](images/entries/1ded1a8bbec9eeebafad96b7616e963847961e14.webp)

Funktionen finansierades av iMHere Asia

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Funktion: Ny inställning för teckensnittsstil för teckensnittsmarkörer
Med den nya inställningen kan användaren välja andra stilar i teckensnittsfamiljer som tidigare inte var tillgängliga.

![bild20](images/entries/e387c3745d49a36116908dffc1126befae7d1b1f.webp)

Funktionen finansierades av iMHere Asia

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Etikettering
### Funktion: Ta hänsyn till HTML-färger i etiketter
När alternativet är aktiverat behandlas etikettinnehållet som HTML och alla HTML-formateringsalternativ för förgrundsfärg används i den renderade etiketten.

Obs! ENDAST HTML-TAGGAR FÖR FÄRG BEAKTAS. Det här är avsiktligt. Funktionen utformades för att pröva HTML-formatering i etiketter och därför beaktades bara formateringsalternativ som inte ändrar teckensnittens form.

Dessutom fungerar det med ALLA andra etikettinställningar, inklusive skuggor, buffertar och böjda etiketter!

Nu några fina bilder:

![bild21](images/entries/81377287-84359b80-9148-11ea-95f4-9d7917d62cf9.webp)

![bild22](images/entries/81377294-88fa4f80-9148-11ea-9036-2a597b064bbc.webp)

Den här funktionen finansierades av [geoProRegio AG](http://www.geoproregio.ch)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Automatisk placering av etiketter utanför polygoner
Funktionen gör det möjligt att automatiskt placera etiketter utanför polygonobjekt.

Detta kan ställas in på flera sätt:
1. Ett nytt placeringsläge som alltid placerar lagrets polygonetiketter utanför objekten: ![image23](images/entries/80680381-faf7e680-8b01-11ea-8612-b0f543bfd943.webp) ![image24](images/entries/80680391-00553100-8b02-11ea-8e56-21b57964f765.webp)
2. När andra placeringslägen för polygoner används kan du markera den nya kryssrutan ”Tillåt placering av etiketter utanför polygoner”. Då får etiketter placeras utanför när de inte får plats inuti polygonen: ![image25](images/entries/80680478-30043900-8b02-11ea-8bd5-3325fc0a5021.webp) ![image26](images/entries/80680488-37c3dd80-8b02-11ea-98bb-e0882e6ab9ab.webp)

Kryssrutan ”Tillåt placering av etiketter utanför” kan datadefinieras, så att du för varje objekt kan tillåta, förhindra eller kräva placering av etiketter utanför.

Placeringsalgoritmen bygger på en modifiering av Rylov och Reimer (2016), ”*A practical algorithm for the external annotation of area features*”. Rylov och Reimer föreslår en metod med en horisontell sveplinje för att välja möjliga etikettpunkter. I praktiken gav den sämre resultat och var långsammare än att gå längs polygonens yttre ring och skapa kandidatpunkter med jämna mellanrum, särskilt för smala, nästan horisontella polygoner.

Som bilden med öarna ovan visar fungerar läget för yttre placering som väntat med flerradsjusteringen ”Följ etikettplacering”.

Den här funktionen finansierades av [Swiss QGIS user group](https://www.qgis.ch/)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Vektorrutlager – del 4 (etikettering)
Fortsatt arbete med implementeringen av vektorrutlager.

Det här lägger till stöd för etikettering av vektorplattelager. Än så länge fungerar det bara i qgis_core… Stöd i gränssnittet kommer härnäst. Etiketteringen använder samma principer som renderingen av vektorplattor. Vi har en lista med etikettstilar där varje stil definieras av underlagrets namn, geometrityp, filteruttryck, zoomintervall och givetvis etikettstilens konfiguration (QgsPalLayerSettings).

Det finns ett ”hönan och ägget-problem” med etikettering. För vektorplattor skapar vi QgsFields för ett underlager utifrån de fält som renderaren och etiketteringen begär. Etiketteringen kunde dock inte hämta de fält som behövdes om de inte redan fanns i uttryckskontexten. Därför gjordes några mindre tillägg i QgsProperty, QgsPropertyCollection och QgsPalLayerSettings så att de kan hämta nödvändiga fältnamn utan att samtidigt förbereda interna uttryck.

![bild27](images/entries/78723460-bf676380-792b-11ea-9cab-a6732e20033a.webp)

Exempel på hur etiketteringen ovan ställs in i Python-konsolen:

    s = QgsVectorTileBasicLabelingStyle()
    s.setLayerName("place")
    s.setGeometryType(QgsWkbTypes.PointGeometry)
    s.setFilterExpression("rank = 1 AND class = 'country'")
    ls=QgsPalLayerSettings()
    ls.drawLabels=True
    ls.fieldName="name"
    ls.placement = QgsPalLayerSettings.OverPoint s.setLabelSettings(ls)
    labeling = QgsVectorTileBasicLabeling()
    labeling.setStyles([s])
    iface.activeLayer().setLabeling(labeling)
    
Den här funktionen finansierades av [många bidragsgivare](https://www.lutraconsulting.co.uk/blog/2020/04/02/vectortiles-donors/)

Den här funktionen utvecklades av [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Funktion: Styr förankringspunkten för etikettens hänvisningslinje
Det här ger användare kontroll över var en anropslinje ska ansluta till etikettens text. Tidigare gick det bara att styra var linjen anslöt till motsvarande objekts geometri.

Alternativen omfattar följande:
- Närmaste punkt (tidigare beteende)
- Etikettens tyngdpunkt
- Fasta hörn: övre vänster/övre höger/nedre vänster/nedre höger osv.

Det går också att styra etikettens förankring med datadefinierade värden.

Det hjälper till att förbättra utseendet på vissa hänvisningslinjer!

Tidigare resultat (närmaste punkt):

![bild28](images/entries/76173692-5a660400-61ed-11ea-87dd-74a4db5cf0ce.webp)

Med den nya placeringen ”tyngdpunkt”:

![bild29](images/entries/76173706-6d78d400-61ed-11ea-89c1-ce4e2477dfef.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Mesh
### Funktion: Använd endast angivna datamängdsgrupper
Funktionen låter användaren välja vilka datamängdsgrupper som används. Det görs på källfliken i dialogrutan för meshlagrets egenskaper.

En ny trädvy visar alla tillgängliga datamängdsgrupper från dataleverantören. Grupperna kan markeras, avmarkeras och få nya namn.

Komponenten har också knappar för att läsa in fler datamängdsgrupper från filer, fälla ut eller ihop trädet, markera eller avmarkera alla poster och återställa leverantörens standardvärden (för närvarande endast ursprungsnamnet).

Endast markerade datamängdsgrupper visas i widgeten för aktiv datamängd i renderarens inställningar.

![bild30](images/entries/81516813-3a46e400-9307-11ea-9621-a27d5a8c86f2.gif)

Den här funktionen finansierades av [Deltares](https://www.deltares.nl/en/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Skalära färginställningar beroende på klassificering
Med den här funktionen läser MDAL klassificerade skalärvärden i datamängden. När värdena är klassificerade ställs färgrampsskuggningen och etiketterna i standardinställningarna för skalär rendering in enligt de klassificerade värdena.

![bild31](images/entries/81480226-42fbc500-91f6-11ea-91fd-3d430693d551.webp)

Den här funktionen finansierades av [Deltares](https://www.deltares.nl/en/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Snappa till mesh-element
Lägger till en metod i API:et för snappning till mesh-element.

Metoden returnerar den snappade punktens position på närmaste mesh-element:
- För ett hörn är den snappade positionen hörnets position
- För en kant är den snappade positionen den projicerade punkten på kanten, eller kantens ändpunkt om projektionen ligger utanför kanten
- För en yta är den snappade positionen ytans tyngdpunkt

Den returnerade positionen anges i kartkoordinater.

![bild32](images/entries/f11b278c71fecee8445ff29077bfddef543b564d.gif)

Den här funktionen finansierades av [Deltares](https://www.deltares.nl/en/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Varierande bredd och färg för 1D-mesh
Den här funktionen ger ett nytt sätt att rendera en 1D-mesh med kantbredder som kan variera beroende på värde. Bredden och färgen varierar nu med värdet på kanterna eller hörnen.

Användaren kan ange minimi- och maximivärden samt minsta och största bredd för renderingen.

För färgen kan användaren ange en färgrampsskuggning, precis som för 2D-mesh och raster.

För den nya renderingen införs generiska klasser som även kan användas utanför mesh-ramverket.

![bild33](images/entries/80013358-bb475400-849c-11ea-95c8-71b04382a927.gif)

Den här funktionen finansierades av [Deltares](https://www.deltares.nl/en/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Stöd för flera mesh (sedan MDAL 0.5.91)
Utöver uppdateringen till MDAL 0.5.91 gör funktionen det möjligt att läsa in flera mesh från en fil.

Filen tolkas och en dialogruta för underlager öppnas enligt samma logik som för vektor- eller rasterlager.

![bild34](images/entries/78789841-b1413380-797b-11ea-9c7b-f31cb9756809.gif)

Den här funktionen finansierades av [Deltares](https://www.deltares.nl/en/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Anslut meshlager till QGIS tidsramverk
![bild35](images/entries/77872855-31e29000-7216-11ea-80fb-82e351dbb4a2.gif)
#### Tidshantering i meshlager
Tiden i ett meshlager definieras av:
- En referenstid som anges av data, projektet eller användaren
- Varje datamängd är kopplad till relativa tider
- Tidsutbredningen bestäms av den första och sista tiden för alla datamängder

```
    Reference time :          AT
    Dataset 1 time            o---RT------RT-----RT-----------RT
    Dataset 2 time            o-------RT------RT--------RT
    Dataset 3 time            o--------------------------RT-------RT------RT
    Time extent of layer      o----<---------------------------------------->

    -  AT : absolute time (QDateTime)
    -  RT : relative time (qint64)
```
Klassen **QgsMeshDataprovidertemporalCapabilities** lagrar referenstiden som anges av data och alla relativa tider för datamängden. Klassen kan returnera ett datamängdsindex utifrån ett datamängdsgruppsindex och en relativ tid sedan referenstiden. Referenstiden, som kan skilja sig från leverantörens referenstid, och den absoluta tidsutsträckningen lagras i klassen **QgsMeshTemporalProperties**

Tidsinställningarna i egenskapskomponenten omfattar bara referenstiden och leverantörens tidsenhet: ![image36](images/entries/77871643-bf23e580-7212-11ea-9b92-82c906c19c22.webp)

Lagrets standardreferenstid väljs enligt följande prioritetsordning:
- Från dataleverantören om den anges i data
- Från projektet om den anges där
- Från dagens datum med klockslaget 00.00

Användaren kan ändra den vid behov.
#### Renderingsprincip
2D- och 3D-renderarna hämtar indexet för den aktiva datamängden från lagret med hjälp av tidsintervallet som lagras i `QgsContextRenderer` och `Qgs3DMapSettings` enligt följande: Den relativa tiden beräknas som skillnaden mellan tidsintervallet i `QgsContextRenderer` och referenstiden som lagras av `QgsMeshTemporalProperties`. Datamängdsindexet hämtas från `QgsMeshDataproviderTemporalCapabilities`, som kopplar relativ tid till datamängdsindex.

Data hämtas från leverantören med datamängdens index.
#### Statisk datamängd
Det går också att ange en statisk datamängd, det vill säga välja en datamängd som renderas oberoende av QGIS tidshanterare. Markera då kryssrutan längst ned på tidsfliken i egenskapskomponenten: ![image37](images/entries/77871772-20e44f80-7213-11ea-8988-a51ec78c1320.webp) För närvarande kan du välja skalär- och vektordatamängd oberoende av varandra i kombinationsrutorna med tillhörande tider. För data utan referenstid visas den relativa tiden. Vid behov skulle en gemensam tid kunna införas, men det kan ge inkonsekventa resultat för datamängder som inte är synkroniserade. Inställningarna finns på tidsfliken men kan enkelt flyttas till källfliken om så önskas.

Den här funktionen finansierades av [Lutra Consulting](https://www.lutraconsulting.co.uk)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Omsampling från hörnvärden till ytvärden
Omsampling är tillgänglig för datamängder som definieras på ytor. Värden i hörnen beräknas exempelvis från ytornas värden.

Funktionen implementerar omsampling från hörnvärden till ytvärden med metoden för medelvärde av grannar.

Standardmetoden är ”ingen” för omsampling från hörn till ytor och ”medelvärde av grannar” för omsampling från ytor till hörn. Standardrenderingen blir då alltid utjämnad. ![image38](images/entries/77320848-acc41c00-6ce7-11ea-85af-2bff553ecbb5.gif)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Färglägg vektordatamängder i mesh med färgrampsskuggning
Funktionen låter användaren färglägga meshlagrets vektordatamängd (pilar, strömlinjer, spår) med en färgrampsskuggning utifrån vektorns storlek.

![bild39](images/entries/77156534-ed1c6380-6a75-11ea-8b97-a13d3ea27ede.webp)

![bild40](images/entries/77156669-2c4ab480-6a76-11ea-9209-d0144fbfc3f0.webp)

![bild41](images/entries/77156736-5bf9bc80-6a76-11ea-827b-bb55ce52b814.webp)

Den här funktionen finansierades av [Deltares](https://www.deltares.nl/en/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Spara stil för meshlager
Funktionen lägger till möjligheten att spara ett meshlagers stil i en QML-fil, som för vektor- och rasterlager.

Funktionen omstrukturerar också stilmenyn i egenskaperna för raster- och vektorlager. ![image42](images/entries/76421493-1fdda200-637a-11ea-9e4b-71a596b18dd9.webp)

Den här funktionen finansierades av [Artelia Group](https://www.arteliagroup.com/en)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funktion: Renderare för 1D-mesh
Uppdatering till [MDAL 0.5.90](https://github.com/lutraconsulting/MDAL/releases/tag/0.5.90)

Första implementationen av [stöd för 1D-element i meshlager](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/164)

1D-meshar består av hörn och kanter. En kant förbinder två hörn och kan ha tilldelade data (skalärer eller vektorer). Nätverket i en 1D-mesh kan till exempel användas för att modellera ett urbant avvattningssystem.

Det finns nya alternativ för att visa 1D-mesh (kanter) på fliken Meshram:![image43](images/entries/75885078-2aea7c80-5e26-11ea-8435-eef74afce7b7.webp)

Även för data på 1D-mesh (kanter eller hörn) finns nya alternativ på konturfliken

![bild44](images/entries/75885122-3b9af280-5e26-11ea-96a3-f4a4e48c040e.webp)

Observera att inte alla funktioner för 2D-mesh är tillgängliga, särskilt
- Stöd för Meshkalkylatorn för 1D-mesh
- 3D-rendering av 1D-mesh
- Identifiering och diagram i Crayfish (läggs till senare i följande pullbegäran)

Vissa funktioner behövs inte för 1D-mesh, särskilt
- Export av meshkonturer

Den här funktionen utvecklades av [Peter Petrik](https://api.github.com/users/PeterPetrik)
### Funktion: Förenkling av mesh
Eftersom ett meshlager kan innehålla miljontals trianglar kan renderingen gå mycket långsamt, särskilt när alla trianglar visas i vyn även om de är för små för att synas.

För sådana situationer ger funktionen möjlighet att förenkla meshen. Förenklingen skapar en eller flera förenklade meshar som motsvarar olika detaljnivåer. Vid rendering väljs en lämplig detaljnivå utifrån vyn för att ge en bra bild.

En ny flik i widgeten för meshlagrets egenskaper låter användaren ändra inställningarna:
- Reduktionsfaktorn används för att förenkla en mesh. Antalet trianglar för varje detaljnivå är ungefär lika med antalet trianglar på föregående detaljnivå dividerat med reduktionsfaktorn
- Maximal meshupplösning: Det här är den genomsnittliga storleken i pixlar på de trianglar som får visas. Om meshen har en mindre genomsnittlig storlek visas en mesh med lägre detaljnivå, det vill säga en mesh vars genomsnittliga storlek är strax över den maximala meshupplösningen.

![bild45](images/entries/74750757-9e936380-5242-11ea-98cf-a0e3e6694831.webp)

Den här funktionen påskyndar renderingen, vilket tabellerna visar (resultat i millisekunder): ![image46](images/entries/74750903-d69aa680-5242-11ea-9be3-0af7b2beacaf.webp)

Demonstrations-GIF före: ![image47](images/entries/74751034-0cd82600-5243-11ea-8a02-de78a337f299.gif)

Efter: ![image48](images/entries/74751042-12357080-5243-11ea-80cb-2a3217d03a78.gif)

Den här funktionen finansierades av [BMT](https://www.bmt.org/)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
## 3D-funktioner
### Funktion: Pilar vid rendering av datamängder för 3D-meshlager
Funktionen lägger till ett alternativ för att visa pilar på ett meshlagers 3D-objekt utifrån en vektordatamängd.

Datamängden som används för att rendera pilar är den som valts för vektorer i 2D-renderingen.

På samma sätt anges pilarnas färg i 2D-renderingsinställningarna för vektordatamängden.

I 3D-inställningarna kan användaren ange avståndet mellan pilarna och om storleken ska vara fast eller skalas efter vektorns storlek.

Avståndsinställningen anger också pilarnas maximala storlek eftersom pilarna inte får överlappa varandra. ![image49](images/entries/76225819-6a80e200-61f3-11ea-88da-43e70c358530.webp)

Den här funktionen utvecklades av [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
## Utskriftslayouter
### Funktion: Tidsinställningar för kartobjekt i layouter
Funktionen lägger till ett infällbart avsnitt i kartobjektets widget där användaren kan aktivera och ange ett tidsintervall för kartinnehållet.

Start- och sluttid kan anges datadefinierat, vilket är praktiskt tillsammans med atlasobjekt.

![bild50](images/entries/265d07738c1cec8a398ce5503330a520f98d4526.gif)

Funktionen finansierades av iMHere Asia

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Funktion: Tillåt sortering av attributtabeller efter fält som inte visas i tabellen
I stället för att använda samma datamodell för visnings- och sorteringskolumnerna används nu två datamodeller. De använder samma API och basklass eftersom de är mycket lika.

Funktionen utvecklades av [Denis Rouzaud](https://api.github.com/users/3nids)
### Funktion: Styr hur teckenförklaringen delas upp för varje lager
Du kan manuellt åsidosätta teckenförklaringens standardinställning för ”dela lager” för varje lager. Dubbelklicka på ett lager i layoutens teckenförklaringspanel och välj om lagret:
- Följer standardinställningen för uppdelning av teckenförklaringen
- Kan ALLTID delas upp i flera kolumner (oavsett teckenförklaringens inställning)

eller
- Kan ALDRIG delas upp i flera kolumner (oavsett teckenförklaringens inställning)

Sponsrat av SLYR

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Anpassa symboler för indelningar och underindelningar separat från skalstockens horisontella streck
Gör det möjligt att stilsätta symboler för indelningar och underindelningar på annat sätt än den horisontella linjesymbolen i en skalstock med streck.

Sponsrat av SLYR

Bygger vidare på det gedigna arbetet av \@agiudiceandrea!

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Tillåt att standardsymbolen för en post i teckenförklaringen åsidosätts
Den här funktionen låter dig anpassa symbolens utseende för en teckenförklaringsnod, till exempel färger eller symbolstorlekar, så att den ”representativa” symbolrutan bättre motsvarar hur de aktuella objekten faktiskt visas på kartan.

Det är användbart för att överdriva symbolbredder eller justera färgerna hos halvgenomskinliga symboler manuellt så att färgerna motsvarar symbolernas faktiska utseende när de renderas ovanpå kartinnehållet. Du kan också justera markörintervallet eller förskjutningen i markörlinjer så att markörerna får jämna mellanrum i teckenförklaringens symbolruta.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Tillåt manuella kolumnbrytningar i teckenförklaringar
När ett objekt i teckenförklaringen konfigureras går det att lägga en kolumnbrytning före objektet, så att det hamnar i en ny kolumn.

Det ger användaren kontroll över kolumninnehållet när den automatiska kolumngenereringen inte ger önskat resultat.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Lägg till underindelningar i skalstockens högra strecksegment
Det går att skapa underindelningar för segmenten på höger sida av skalstocken med streck.

Linjemarkeringar uppåt ![image51](images/entries/80860629-47116b00-8c69-11ea-83d8-61f27cb77e68.webp)

Linjemarkeringar i mitten ![image52](images/entries/80860663-6c9e7480-8c69-11ea-94a3-8d0e8544867d.webp)

Linjemarkeringar nedåt ![image53](images/entries/80860675-7b852700-8c69-11ea-984d-584eff1e3c95.webp)

Skalstocksobjektets egenskaper – gruppen Segment ![image54](images/entries/81009703-653bbe80-8e55-11ea-9286-4850b32edb23.webp)

Beteendet för segmenten på skalstockens vänstra sida är oförändrat.

Den här funktionen utvecklades av [Andrea Giudiceandrea](https://api.github.com/users/agiudiceandrea)
### Funktion: Tillåt separat storlek på varje symbolruta i teckenförklaringen
Användaren kan åsidosätta symbolrutans storlek för enskilda poster i teckenförklaringen genom att dubbelklicka på posten.

Bredd och höjd kan åsidosättas var för sig. Om inget värde anges används standardbredden eller standardhöjden.

Sponsrat av SLYR ![image55](images/entries/80325577-0edce780-8879-11ea-82bd-8f323a4c68ab.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Styr det vågräta avståndet före grupper, undergrupper och symboler i teckenförklaringen
Ger möjlighet att ”nästla” grupper, undergrupper och symboler och ger större kontroll över placeringen i teckenförklaringen.

Sponsrat av SLYR

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Hantera symbolrutornas former i stilhanteraren
Uppdateringen slutför arbetet med anpassade symbolrutor genom att lägga till stöd för deras former i stilhanteraren!

Nu behövs bara en bra uppsättning standardformer!

![bild56](images/entries/79927419-0c4a4e80-8483-11ea-9b87-7ed8b393d349.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Konfigurera symbolrutornas former genom att dubbelklicka på poster i teckenförklaringen
Användaren kan ange en anpassad form för en symbolruta genom att skriva en WKT-sträng som beskriver geometrin.

Sponsrat av SLYR

![bild57](images/entries/79714030-ea31be80-8312-11ea-8b6f-f40e3eea04b1.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Klistra in bilder direkt i layouter
Den inklistrade bilden bäddas in i layouten.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Låt markörobjekt synkronisera rotation med kartor
Det går att skapa norrpilar av markörsymboler med samma alternativ som för bildobjekt som används som norrpilar.

När en markör fungerar som norrpil LÄGGS kartans rotation till markörsymbolens befintliga rotation. Om du till exempel måste rotera triangelmarkören 90 grader för att få den att peka rakt upp fungerar den fortfarande bra som norrpil.

![bild58](images/entries/78468312-2c2b0400-775a-11ea-926e-2acf7ec15aa4.webp)

Sponsrat av SLYR

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Ny objekttyp för markörsymboler
Markörsymboler kan placeras direkt i layouter, till exempel manuellt över ett kartobjekt eller för att skapa avancerade anpassade teckenförklaringar.

Tidigare fick man kringgå begränsningen, till exempel genom att rita rektanglar med tyngdpunktsfyllnadssymboler. En särskild objekttyp gör det enklare och ger utrymme för mer specifik anpassning, som kommer snart

Sponsrat av SLYR

![bild59](images/entries/78419618-c885d580-768a-11ea-959a-8459e19e05df.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Importera innehåll från urklipp till fasta tabellobjekt
Tabellredigeraren i QGIS har fått en funktion för att importera innehåll från urklipp, vilket gör det snabbare att redigera och skapa fasta tabellobjekt i layouter.

![bild60](images/entries/e7f2b64e48b0726bc03e2d4fa9424feabde1808d.gif)

Funktionen finansierades av iMHere Asia

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Funktion: Ny stil för talformatet ”Bråk”
Stilen visar decimaltal som vanliga bråk, till exempel ”3/4” i stället för 0.75.

Du kan använda Unicode-tecken som upphöjda och nedsänkta siffror för snyggare typografi, till exempel ¹⁷/₂₃. Det är standardläget. Om alternativet inaktiveras används formatet ”17/23”. Det går också att använda särskilda Unicode-tecken för vissa bråk, när sådana finns, till exempel ½ eller ¾.

Det här gör det till slut möjligt att skapa skalstockar med avstånd i bråkform, till exempel 0 \–\–\–\– ½ \–\–\–\– 1 km (i stället för 0 \–\–\–\– 0.5 \–\–\–\– 1km)

Sponsrat av SLYR

![bild61](images/entries/77267662-0c71f580-6cef-11ea-9956-917e1d6ef496.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Lägg till skalstocksstilarna ”Stegad linje” och ”Kontur”
Lägger till två skalstocksstilar som finns i ArcMap men tidigare inte gick att återskapa i QGIS.

Stilen Stegad linje:

![bild62](images/entries/77247015-c1b59680-6c78-11ea-92a9-7bbb2ba8638a.webp)

Konturstilen (även kallad ”sydafrikansk”):

![bild63](images/entries/77247024-dc880b00-6c78-11ea-827a-344645cec248.webp)

Sponsrat av SLYR

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Ange skalstockens linjestil med vanliga QGIS-linjesymboler
Tidigare angavs skalstockens linjefärg, bredd och ändstilar separat. Nu kan en fullständig linjesymbol användas för mer avancerad stilsättning.

Även en del kod har städats upp.

Sponsrat av SLYR

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Omforma bildobjektets gränssnitt och beteende
Lägger till ett uttryckligt val mellan SVG- och rasterbilder. Då kan konfigurationspanelen för layoutbilder förenklas genom att dölja alternativ som inte gäller för den valda bildkällan. Det gör också följande möjligt:
- Återanvänder standardträdet för SVG-val, som läser in bilder i en bakgrundstråd
- Använder standardfältet för SVG- och bildval, som stöder dra och släpp av bilder och erbjuder alternativ för att bädda in bilder och länka till källor på nätet

Syftet är att låta användare bädda in bilder i layouter och layoutmallar.

Sponsrat av SLYR

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Gör CRS styrbart med en variabel
Detta gör att kartans CRS kan styras med en variabel.

![bild64](images/entries/74844265-348ac500-52fb-11ea-9198-78f4f9022ac1.webp)

Relaterat till #34547

Den här funktionen utvecklades av [Alex](https://api.github.com/users/roya0045)
## Uttryck
### Funktion: Nya uttryck
- `ascii`
- `make_interval` Gör det möjligt att skapa intervallvärden direkt från värden för år, månader, veckor, dagar, timmar, minuter och sekunder utan att först skapa en sträng som beskriver intervallet
- `maptip`
- `layer_property('distance_units')`
- `display_expression`
- `eval_template`
- `make_date`
- `make_time`
- `make_datetime`
- `close_line`
- `is_multipart`
- Minimi- och maximivärden för geometrins Z och M
- `@frame_number`
- `@frame_rate`
- `@frame_duration`
- `@map_start_time` Starten på kartans tidsintervall (som ett datum- och tidsvärde)
- `@map_end_time` Slutet på kartans tidsintervall (som ett datum- och tidsvärde)
- `@map_interval:` Varaktigheten för kartans tidsintervall (som ett intervallvärde)
- `@animation_start_time`
- `@animation_end_time`

Den här funktionen utvecklades av Etienne Trimaille, Jan Caha, Julien Monticolo och Nyall Dawson
### Funktion: Objektbläddrare för förhandsvisning i uttrycksbyggaren
Det här lägger till en objektbläddrare i uttrycksbyggaren så att du kan bläddra bland objekten och se uttryckets resultat. ![image65](images/entries/80604352-e6e4b400-8a31-11ea-8f3b-8c864e124c78.webp)

En ny komponent har lagts till: `QgsFeaturePickerWidget`. För närvarande är den en enkel kombinationsruta, men den ärver från widget så att vi senare kan lägga till en knapp för kartval. Den fungerar som den redigerbara kombinationsrutan i komponenten för relationsreferenser.

Den bygger på samma basmodell (`QgsFeatureFilterModel`). En ny abstrakt klass, `QgsFeaturePickerModelBase`, samlar logiken och den nya modellen heter `QgsFeaturePickerModel`. I huvudsak använder `QgsFeaturePickerModel` objektets ID för att identifiera objekten medan `QgsFeatureFilterModel` använder en lista med attribut, relationens främmande nycklar. Det gör den tidigare modellen lite mer lättöverskådlig.

Jag försökte använda mallar för `QgsFeaturePickerModelBase`, men eftersom mallar inte kan kombineras med Q_OBJECT verkade alternativen göra koden mindre läsbar.

Tester har lagts till.

Sponsrat av **QGIS Swiss User Group**!

Funktionen utvecklades av [Denis Rouzaud](https://api.github.com/users/3nids)
### Funktion: Ta bort egna funktioner
Lägger till en knapp för att ta bort användarfunktioner på fliken Funktionsredigerare i dialogrutan med uttrycksbyggaren. Då behöver du inte gå till användarprofilens katalog för att ta bort dem från QGIS.

Den här funktionen utvecklades av [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funktion: Redigera, importera och exportera användaruttryck
En ny knapp gör det möjligt att redigera sparade uttryck. Den är bara aktiv när ett användaruttryck är markerat i uttrycksträdet. När du trycker på knappen öppnas ett fönster där du kan redigera det markerade uttrycket. Om du ändrar uttryckets etikett skapas en kopia av det befintliga uttrycket. [Demonstration](https://imgur.com/w3UEOoR)

**Import/export**

En ny knapp med en meny har lagts till för att importera och exportera användaruttryck till och från en JSON-fil. När du väljer något av alternativen öppnas en fildialogruta för uttryckens JSON-käll- eller målfil. Om etiketter krockar frågar en extra dialogruta om du vill skriva över eller hoppa över det aktuella uttrycket. [Demonstration av import/export](https://imgur.com/0eiaFfu)

Den här funktionen utvecklades av [Ivan Ivanov](https://api.github.com/users/suricactus)
## Digitalisering
### Funktion: Särskilt läge för att undvika geometriska skärningar och överlappningar
Den här versionen av QGIS har en ny inställning för att undvika geometriska skärningar och överlappningar när objekt digitaliseras.

| De tre tillgängliga lägena är:

|

Tillåt skärningar och överlappningar

|

Undvik skärningar och överlappningar i aktivt lager

|

Undvik skärningar och överlappningar i användarens lista över lager.

|

Lagren för det tredje läget anges i widgetarna för avancerad snappningskonfiguration.

![bild66](images/entries/caa646295d6f1cf6297864810637e9f8ceddc102.webp)

Den här funktionen finansierades av [OpenGIS.ch](http://www.opengis.ch/)

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Funktion: Nya snappningslägen: tyngdpunkt och segmentmitt
Syftet är att förbättra [fästlägena i QGIS](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/107) så att de fungerar mer som i CAD-verktyg.

Två nya lägen läggs till. Snappning till geometrins centrum (tyngdpunkten) och till mitten av ett segment.

Flera snappningslägen kan väljas samtidigt för att möjliggöra de nya lägena.

![bild67](images/entries/71798125-35201280-3051-11ea-959d-a5897ca3391a.webp)

Snappning prioriteras i följande ordning: vertex, skärning, mittpunkt, tyngdpunkt, kant, yta

![bild68](images/entries/71799417-7e726100-3055-11ea-8e07-3792dbc741c2.gif)

Sponsrat av: Qwat group / Ville de Lausanne ( @ponceta @dsavary ) / Oslandia och lite ledig tid

Den här funktionen utvecklades av [lbartoletti](https://api.github.com/users/lbartoletti)
### Funktion: Snappa till objektet som just digitaliseras
Snappning stöder nu även det objekt som digitaliseras. Alternativet aktiveras eller avaktiveras med en ny knapp i verktygsfältet för snappning.

Det här ger praktiska CAD-liknande redigeringsmöjligheter, till exempel att sluta objekt i 90 graders vinkel eller rikta in segment exakt inuti ett objekt. Det är mycket effektivt när du har vant dig vid att använda kortkommandot Alt+A för att låsa vinkeln.

![bild69](images/entries/81065380-a37bc100-8edb-11ea-8aed-6fd52d843a26.gif)

Den här funktionen finansierades av Kanton Solothurn och Land Vorarlberg

Den här funktionen utvecklades av [Olivier Dalang](https://api.github.com/users/olivierdalang)
### Funktion: Spårning stöder nu böjda geometrier
Spårningsverktyget skapar nu böjda geometrier när du arbetar i ett lager som stöder dem.

![bild70](images/entries/79769829-e3b04080-832c-11ea-9029-981e3a3ecf1b.gif)

Stödet är fortfarande experimentellt och måste aktiveras i digitaliseringsalternativen.

Den här funktionen finansierades av ecoptima och Planteam

Den här funktionen utvecklades av [Olivier Dalang (OPENGIS.ch)](https://api.github.com/users/olivierdalang)
## Formulär och komponenter
### Funktion: Tillåt redigering av länkar i filwidgeten
Länkar kan nu redigeras i filwidgeten i ett formulär när widgeten inte är skrivskyddad.

![bild71](images/entries/81038564-bcb64a80-8ea6-11ea-8289-46340dee9a88.gif)

Sponsrat av QGIS Swiss user group

Funktionen utvecklades av [Denis Rouzaud](https://api.github.com/users/3nids)
### Funktion: Uttrycksstyrda etiketter (alias)
Formuläretiketter (alias) kan nu utvärderas i formulärets sammanhang.

![bild72](images/entries/78998144-46912300-7b48-11ea-9fbf-232d11fbeff6.webp)

![bild73](images/entries/78904645-26486200-7a7d-11ea-84b0-b9e96c0c9797.gif)

Den här funktionen finansierades av [ARPA Piemonte](http://www.arpa.piemonte.it/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
### Funktion: Lägg till beskrivning i widgeten för värderelationer
Lägger till ett alternativ för att ge varje värde i widgeten för värderelationer en beskrivning. Beskrivningen visas som ett verktygstips.

Ursäkta att demovideon innehåller olika språk.

![bild74](images/entries/76538031-f195ba80-647e-11ea-9a41-271576e315bc.gif)

Funktionen utvecklades av [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Funktion: Ny widget för databastabellnamn
En ny widget i QGIS gör det möjligt att välja en ny tabell från en befintlig databasanslutning:

![bild75](images/entries/76504669-70233580-6448-11ea-9194-173ae0d344ce.gif)

Den här funktionen utvecklades av [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funktion: Hämta aktuella värden från överordnat formulär i underordnade formulär
Den här funktionen gör det möjligt att använda aktuella värden från det ”överordnade” formuläret i filteruttryck: för närvarande gäller det bara komponenter för värderelationer och används för stegvisa filter.

Ett nytt omfång, ”parentForm”, har lagts till tillsammans med nya funktioner och variabler för att komma åt det överordnade formuläret inifrån ett inbäddat underformulär. De nya funktionerna och variablerna har utformats efter de befintliga ”current_value”, ”current_feature” med flera.

De nya funktionerna och variablerna är också tillgängliga när det överordnade formuläret öppnas från ett nytt objekt som ännu inte har sparats eller buffrats. Det gör det enklare att skapa stegvisa filter utifrån det överordnade objektets värden när du lägger till underordnade objekt från ett osparat formulär.
### Exempel
![bild76](images/entries/75692656-28f9af80-5ca6-11ea-8dd6-9a4bf454f5b7.gif)
### Nya funktioner och variabler
![image77](images/entries/75693398-2ba8d480-5ca7-11ea-8be0-9643f8841c89.webp) ![image78](images/entries/75693402-2cda0180-5ca7-11ea-9d65-f0c00e26180e.webp) ![image79](images/entries/75693404-2d729800-5ca7-11ea-889d-5aa73bc131ce.webp)

Finansierat av **ARPA Piemonte**

Den här funktionen finansierades av [ARPA Piemonte](http://www.arpa.piemonte.it/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
### Funktion: Relationswidgeten får en kryssruta för att dölja knappen Spara underordnade ändringar
Detta är särskilt användbart för inbäddade formulär.

Finansierat av **ARPA Piemonte**

![bild80](images/entries/75524592-82e04800-5a0e-11ea-9333-461a0d02a1c0.webp)

Den här funktionen finansierades av [ARPA Piemonte](http://www.arpa.piemonte.it/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
### Funktion: Relationswidgeten kan tvinga fram dolt popupfönster
Lägger till ett alternativ i relationswidgetens inställningar för att förhindra att ett formulär öppnas i ett popupfönster när nya objekt läggs till i ett inbäddat formulär.

Alternativet åsidosätter formulärets egen inställning, som fortfarande kan vara önskvärd när formuläret används fristående.

![bild81](images/entries/75249972-9786cb00-57d7-11ea-8100-3426d32831db.webp)

Obs! Den slutliga etiketten är **Force hide form on add feature**

Den här funktionen finansierades av [ARPA Piemonte](http://www.arpa.piemonte.it/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
## Lagerpanelen
### Funktion: Flytta längst ned har lagts till i lagerträdets snabbmeny
Alternativet *Flytta längst upp* gjorde det enklare att flytta lager i stora projekt, men bakgrundskartor behövde fortfarande flyttas manuellt längst ned i lagerlistan. Det är omständligt i stora lagerträd. Den här funktionen lägger till alternativet *Flytta längst ned* i lagerträdets snabbmeny och fungerar på samma sätt som Flytta längst upp.

Den här funktionen utvecklades av [uclaros](https://api.github.com/users/uclaros)
### Funktion: Låt knappen Lägg till grupp fungera som Gruppera markerade när antalet markerade lager är \>= 2
När flera lager är markerade och du trycker på knappen *Lägg till grupp* skapas en ny grupp som också innehåller de markerade lagren! ![image82](images/entries/76710403-f624d200-670f-11ea-9a41-13420c7940e3.gif)

Den här funktionen utvecklades av [uclaros](https://api.github.com/users/uclaros)
### Funktion: Tillåt namnbyte på det aktuella karttemat
Det går nu att byta namn på ett karttema från karttemats rullgardinsmeny.

![bild83](images/entries/78195435-e29f9800-747f-11ea-95d2-604be58cf229-1.gif)

Den här funktionen utvecklades av [Harrissou Sant-anna](https://api.github.com/users/DelazJ)
### Funktion: Aktivera eller avaktivera ALLA markerade lager med blankstegstangenten
Med blankstegstangenten växlar du synligheten för de markerade lagren eller grupperna: ![image84](images/entries/77874799-cff64a80-7256-11ea-974b-c4084d1e01ae.gif)

Den här funktionen utvecklades av [Ivan Ivanov](https://github.com/suricactus)
## Analysverktyg
### Funktion: Fler funktioner i nätverksloggen
Lägger till fler användbara verktyg i nätverksloggen:
- Kopiera URL
- Kopiera begäran som JSON
- Spara loggen till en fil (efter en tydlig varning om att loggen kan innehålla känslig information och ska behandlas konfidentiellt)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Inbyggt verktyg för nätverksloggning
Verktyget finns i den nya panelen ”Utvecklarverktyg” (F12) och är en inbyggd portning av nätverksloggens insticksmodul av \@rduivenvoorde.

Det visar en lista över pågående och avslutade nätverksförfrågningar med en mängd användbara detaljer, till exempel status för förfrågningar och svar, huvuden, felmeddelanden, problem med SSL-konfigurationen, tidsgränser och cachestatus.

Det har också många användbara finesser. Du kan till exempel filtrera förfrågningar efter delar av URL:en och efter status. Genom att högerklicka på en förfrågan kan du öppna URL:en i en webbläsare eller kopiera den som ett cURL-kommando.

Varför vill vi ha detta som ett inbyggt verktyg i stället för en insticksmodul? Jo:
- Det är mycket användbart och därför bra att ha tillgängligt direkt.
- Genom att flytta det till C++ kan vi starta loggningen mycket tidigare än vad en insticksmodul kan. Då kan loggen innehålla ytterligare information, till exempel förfrågningar från andra insticksmoduler innan nätverksloggarens insticksmodul har lästs in och andra inbyggda förfrågningar, till exempel nyhetsflödet
- Prestandan har länge varit ett problem med Python-insticksmodulen. Det här är en så gott som exakt portning, men prestandaproblemen har försvunnit. Klasserna har mycket krävande listoperationer, vilket troligen är orsaken till den dåliga prestandan i Python: en förklaring till skillnaden.

![bild85](images/entries/77712469-95ef3380-701f-11ea-8fec-3eded258b4e9.gif)

Den här funktionen finansierades av [Meteorological Service of Canada](https://weather.gc.ca)

Den här funktionen utvecklades av [Nyall Dawson (för Kartoza)](https://api.github.com/users/nyalldawson)
## Bearbetning
### Funktion: Samling algoritmer för att skapa slumpmässiga raster
Med den här funktionen lade vi till en stor samling algoritmer för att skapa raster med slumptal. Algoritmerna kan skapa slumpmässiga raster enligt särskilda sannolikhetsfördelningar. Följande fördelningar finns:
1. Skapa slumpmässigt rasterlager (binomialfördelning)
2. Skapa slumpmässigt rasterlager (exponentialfördelning)
3. Skapa slumpmässigt rasterlager (gammafördelning)
4. Skapa slumpmässigt rasterlager (negativ binomialfördelning)
5. Skapa slumpmässigt rasterlager (normalfördelning)
6. Skapa slumpmässigt rasterlager (Poissonfördelning)
7. Skapa slumpmässigt rasterlager (likformig fördelning)

![bild86](images/entries/6304472935d29f8292cf24c7cb0198e95a4de137.webp)

Den här funktionen utvecklades av [Clemens Raffler](https://api.github.com/users/root676)
### Funktion: Vektorrutlager – del 8 (skrivare i Bearbetning)
Funktionen integrerar skrivning av vektorrutor i Bearbetning genom ett gränssnitt till den befintliga klassen QgsVectorTileWriter.

Nya algoritmer i verktygslådan för bearbetning:

![bild87](images/entries/81117303-224a1b80-8f27-11ea-851d-f4271ce66ed3.webp)

Algoritmens parametrar för XYZ:

![bild88](images/entries/81117371-4279da80-8f27-11ea-9d8b-bbe1c78d9bf1.webp)

Algoritmens parametrar för MBTiles:

![bild89](images/entries/81117466-6ccb9800-8f27-11ea-85e7-9c9a1df87920.webp)

Lista över indatalager:

![bild90](images/entries/81117708-d6e43d00-8f27-11ea-866a-0c3bdbd97291.webp)

Information om indatalager:

![bild91](images/entries/81117621-ae5c4300-8f27-11ea-993b-782d7de4a10e.webp)

Den här funktionen finansierades av [QGIS Community](https://www.lutraconsulting.co.uk/crowdfunding/vectortile-qgis/)

Den här funktionen utvecklades av [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Funktion: Ny modellbyggaralgoritm för att skapa villkorsgrenar
Algoritmen låter användare ange flera villkor med QGIS-uttryck. Beroende på resultatet av uttryckens utvärdering körs eller hoppas motsvarande grenar i modellen över.

![bild92](images/entries/79409609-b6d4f400-7fe1-11ea-8f7a-f42542f3fbfe.gif)

Funktionen finansierades av Andreas Neumann

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Tillåt omordning av modellens indata
I stället för att tvinga fram en närmast slumpmässig ordning för modellernas indata lägger funktionen till alternativet ”Ändra ordning på modellens indata” i modelldesignern. Där kan du styra exakt i vilken ordning modellens indata visas för användarna.

Nu behöver du inte längre välja ett fält innan du har valt lagret som fältet tillhör!

Sponsrat av NaturalGIS

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Skjut upp modellvalideringen
I stället för att kräva att alla underalgoritmer genast är giltiga och har alla parametrar korrekt ifyllda skjuter funktionen upp modellvalideringen till körning eller tills den nya åtgärden ”Validera modell” används.

En vanlig källa till frustration i QGIS modelldesigner är att även modeller som fortfarande bearbetas hela tiden måste vara giltiga. Det går därför inte att lägga till en komponent och bara delvis fylla i dess inställningar. Allt måste anges direkt. Om du under tiden upptäcker att du behöver ändra något annat i modellen måste du avbryta och förlorar då alla inställningar du redan har gjort.

Nu skjuts modellvalideringen upp till körning. Modeller får tillfälligt vara ogiltiga, till exempel när algoritmkomponenter bara är delvis konfigurerade. Du kan fylla i de obligatoriska värden som saknas senare utan att förlora befintliga inställningar. Om en ogiltig modell körs får du en beskrivande varning om vilka ändringar som behövs för att slutföra konfigurationen.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Stöd för olika rasterdatatyper i algoritmen Skapa konstant rasterlager
Med den här funktionen lade vi till den nya avancerade parametern **OUTPUT_TYPE** för algoritmen *Skapa konstant rasterlager*. Med parametern kan du nu ange en datatyp för utdata för dina konstanta rasterlager.
- Byte
- 16-bitars heltal
- 16-bitars heltal utan tecken
- 32-bitars heltal
- 32-bitars heltal utan tecken
- 32-bitars flyttal
- 64-bitars flyttal

![bild93](images/entries/b7b0b73f7d48104cb49f33ed2d453a70d188cbd6.webp)

Den här funktionen utvecklades av [Clemens Raffler](https://api.github.com/users/root676)
### Funktion: Ny algoritm för att avrunda raster
Med den nya bearbetningsalgoritmen kan QGIS **avrunda rastervärden**.

Algoritmen kan antingen avrunda flyttalsvärden i celler uppåt, till närmaste heltal eller nedåt, eller avrunda till potenser av en angiven bas *n*. Den fungerar med alla rastertyper, även byte- och heltalsraster vid avrundning till potenser av n, och ger samma rasterdatatyp som utdata. Vid vanlig flyttalsavrundning av ett heltalsraster kopieras rastret och en varning visas.

Exemplet visar ett utdata-raster avrundat till multiplar av 10

![bild94](images/entries/650983141141fc954abc96f79e5255e4634c5051.webp)

Den här funktionen utvecklades av [Clemens Raffler](https://api.github.com/users/root676)
### Funktion: Tillåt kopiering, urklippning och inklistring av modellkomponenter
Användare kan kopiera och klistra in modellkomponenter både inom samma modell och mellan olika modeller

![bild95](images/entries/78641463-a099aa80-78f4-11ea-8c0b-c6b6b72f0e7d.gif)

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Tillåt att bearbetningsresultat läggs till i befintliga lager
När resultat läggs till kan användaren välja en panel för fältmappning och manuellt ange hur fälten ska motsvara mållagrets fält:

![bild96](images/entries/78631098-b9976100-78de-11ea-8f18-f7c7473e0945.gif)

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Tillåt grupperingsrutor i modeller
Lägger till följande funktioner i modelldesignern:
- Möjlighet att anpassa färgen på enskilda kommentarer i en modell
- Tillåt ”grupprutor” i modeller som visuellt visar vilka modellkomponenter som hör ihop, till exempel ”Dataförberedelser” och ”NDVI-beräkningar”. Du kan anpassa grupprutornas färg och titel.
- Gör det möjligt att gå direkt till grupperingsrutor från menyn Visa, vilket underlättar navigering i komplexa modeller.

![bild97](images/entries/78090538-bba87e00-740d-11ea-9476-144163d8f1ca.gif)

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Bearbetning visar in- och utdatavärden för underordnade algoritmer efter körning i designern
En bild förklarar bäst! När du har kört algoritmen i designern visas nu de beräknade in- och utdatavärdena för varje underordnad algoritm:

![bild98](images/entries/77991113-5d749000-7366-11ea-986c-652f6e2229e7.webp)

Detta är mycket användbart vid felsökning av modeller eftersom värdenas flöde genom modellen blir tydligare.

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Lägg till algoritmen ”Spara logg till fil” för modeller
Algoritmen sparar körningsloggens innehåll till en fil, fram till den punkt i modellen där loggsparandet körs.

Den kan automatiskt spara felsökningsloggen vid modellkörningar för senare granskning och transparens.

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Tillåt körning av algoritmer direkt på databaskällor och andra källor utanför disken utan att först läsa in dem i projektet
Med den här ändringen kan användare bläddra direkt till lagerkällor som inte är diskbaserade för alla objektkällor i bearbetningen. Indata kan hämtas direkt från exempelvis Postgres-, SQL Server-, Oracle-, WFS- och AFS-lager utan att först läsas in i ett projekt!

Vi utnyttjar QGIS webbläsare fullt ut för detta:

![bild99](images/entries/77508685-fca50d80-6eb6-11ea-8190-a447847f55d9.gif)

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Visa avancerade alternativ per objektkälla för indata i Bearbetning
Funktionen visar avancerade alternativ per objektkälla, till exempel:
- Möjlighet att begränsa antalet objekt som läses från källan. Det är användbart vid modellutveckling eftersom du enkelt kan testköra modeller med en liten del av ett indatalager.
- Möjligheten att för varje indata åsidosätta den globala bearbetningsinställningen för ogiltiga geometrier. Du kan lämna standardinställningen på det försiktiga alternativet ”Stoppa algoritmkörningen när en geometri är ogiltig” och tillfälligt åsidosätta den för en viss indata!

![bild100](images/entries/77395930-64dbec80-6dee-11ea-9590-b7fadcd242c1.gif)

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Aktivera snappning till rutnät i modelldesignern
Uppdateringen inför två snappningsfunktioner i bearbetningens modelldesigner:
1. Användare kan aktivera det nya alternativet ”Aktivera snappning” i menyn Visa, så att alla flyttningar och storleksändringar av komponenter automatiskt snappas till rutnätet
2. När komponenter har markerats kan användaren välja Redigera → Snappa markerade komponenter till rutnät för att snappa dem manuellt.

Dessutom har jag lagt till åtgärden ”Markera alla” för att snabbt markera alla komponenter i en modell.

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Lägg till algoritmerna ”Filtrera efter geometrityp” och ”Filtrera efter lagertyp” i Bearbetning
Uppdateringen lägger till två nya algoritmer i Bearbetning:
- ”Filtrera efter geometrityp”: Algoritmen filtrerar objekt efter geometrityp. Inkommande objekt styrs till olika utdata beroende på om de har punkt-, linje- eller polygongeometri. Det gör att modeller kan tillämpa olika logik beroende på indatalagrets geometrityp.
- ”Filtrera efter lagertyp”: Algoritmen gör det möjligt att förgrena modellen villkorligt utifrån typen av indatalager. En modell kan till exempel anpassa sig till den faktiska lagertypen för en allmän parameter av typen ”kartlager” och avgöra vilken gren som ska köras.

Den lägger också till det API som krävs för att algoritmer ska kunna ”beskära” modellgrenar utifrån beräknade resultat. Om en modell exempelvis returnerar den nya flaggan *FlagPruneModelBranchesBasedOnAlgorithmResults* hoppas alla återstående delar som är beroende av ett visst utdata över om algoritmen inte returnerar det. Detta är en förutsättning för en framtida generell algoritm för ”villkorlig förgrening med uttryck” och används också av ”Filtrera efter lagertyp” för att styra modellflödet

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Algoritmen ”Ta bort null-geometrier” kan även ta bort tomma geometrier
Tomma geometrier innehåller inga koordinater. Precis som NULL-geometrier är de därför i strikt mening inga rumsliga data. För att göra det enklare att rensa vektorlager har algoritmen *Ta bort NULL-geometrier* nu alternativet ”**Ta även bort tomma geometrier**”.

![bild101](images/entries/76703713-81b34a00-66a1-11ea-9818-ebf771885206.webp)

Den här funktionen finansierades av [SwissTierras Colombia](https://swisstierrascolombia.com/)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
### Funktion: Lägg till flermarkering och interaktiv storleksändring i modelldesignern
Lägger till följande:
- Möjlighet att markera flera objekt samtidigt i modelldesignern
- Möjlighet att ändra storlek på ett eller flera objekt
- Möjlighet att ta bort flera markerade objekt
- Förbättrad hantering av modelldesignerns ”verktyg” enligt samma principer som i layoutdesignern. Alt + blanksteg aktiverar till exempel zoomning genom dragning, och urvalsverktygen fungerar som i layouter. Skift + markering lägger till i urvalet och Ctrl + markering tar bort
- Markerade objekt kan flyttas med piltangenterna

Referens: NRCan Contract#3000707093

Så här ser det ut i praktiken (med en särskilt ful testmodell som jag använder!)

![bild102](images/entries/76388083-f9d4f380-63b3-11ea-8f06-97249e85ac2e.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Lägg till stöd för ångra och gör om i modelldesignern
Det gör QGIS mer förlåtande för användarna!

Referens: NRCan Contract#3000707093

Det fungerar precis som väntat:

![bild103](images/entries/76176510-c8fe8e00-61fc-11ea-90e1-91cbeadcbd4f.gif)

Observera att hela modelldefinitionen sparas i ångrahistoriken, inte bara ändringarna av den berörda komponenten.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Kom ihåg parametervärden mellan körningar i modelldesignern
När användare utformar en modell behöver de vanligtvis köra den många gånger medan de justerar strukturen.

Den här ändringen gör att parametrarna som används vid körning från designern sparas i modellen. Då behöver du inte ställa in alla indataparametrar till de önskade testvärdena på nytt varje gång du kör modellen från designern.

Det gör iterativ modelldesign MYCKET enklare!

Sponsrat av Alta Ehf

Innehåller också en delvis portning av modelldesignerns dialogruta från Python till C++, eftersom C++ >> Python.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Kommentarer i bearbetningsmodeller
Du kan skapa kommentarer som är knutna till modellkomponenter, indata, algoritmer eller utdata. Kommentarerna visas med en länk till den tillhörande komponenten och kan flyttas fritt i modellen.

![bild104](images/entries/75851342-26799000-5e35-11ea-8895-a310f01b3823.gif)

Finansierat av Fisel + König

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Nytt fristående konsolverktyg för att köra bearbetningsalgoritmer
Det nya verktyget qgis_process låter användare köra bearbetningsalgoritmer direkt från konsolen, både inbyggda och sådana som tillhandahålls av insticksmoduler.

Körning:
- `qgis_process list` skriver ut en fullständig lista över tillgängliga algoritmer, grupperade efter leverantör.
- `qgis_process plugins` listar tillgängliga och aktiverade insticksmoduler som anger metadataalternativet hasProcessingProvider. Endast dessa läses in av verktyget.
- `qgis_process help algid` skriver ut hjälpen och indatabeskrivningarna för den angivna algoritmen, till exempel `qgis_process help native:centroids`

`qgis_process run` kör en algoritm. Parametrar anges med syntaxen `--param=value`. Till exempel

    qgis_process run native:centroids --INPUT="my_shapefile.shp" --OUTPUT="centroids.kml"
    
eller

    qgis_process run native:buffer --INPUT=/home/me/my.shp --DISTANCE=20 --OUTPUT=/home/me/buffered.shp
    
Under körningen visas en textbaserad förloppsindikator och åtgärden kan avbrytas med Ctrl+C

Sponsrat av den svenska användargruppen

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Ny parametertyp för datum och tid (eller enbart datum eller tid)
Lägger till parametertypen QgsProcessingParameterDateTime för värden av typen datum, datum och tid eller tid.

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Lägg till algoritmer för varningar och undantag i modeller
Algoritmerna visar antingen en anpassad varning i bearbetningsloggen eller utlöser ett undantag som avslutar modellkörningen.

Du kan ange ett valfritt villkorsuttryck som styr om varningen eller undantaget ska utlösas. Det går till exempel att avbryta modellkörningen om utdatalagret från en annan algoritm innehåller fler än 10 objekt.

Sponsrat av Fisel + König

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Lägg till algoritmen Fyll celler utan data
Den nya QGIS-versionen inför en bearbetningsalgoritm som fyller celler utan data i en rasterdatamängd med ett konstant talvärde.

Algoritmen söker efter NoData-celler i indatarastret och fyller dem med det värde som användaren anger. Den tar hänsyn till indatarastrets datatyp så att exempelvis flyttal hanteras korrekt för heltalsraster. Den resulterande datamängden innehåller inga NoData-celler.

![bild105](images/entries/6cbf249116a09b4d342729da1e09060b9f0ec52f.webp)

Den här funktionen utvecklades av [Clemens Raffler](https://api.github.com/users/root676)
### Funktion: Flera rättningar i Bearbetning
- Slutför stödet för intervallparametrar i GRASS-algoritmer
- Åtgärdar den trasiga algoritmen r.series
- Mindre rättningar i r.rescale och r.rescale.eq
- Rättning i rasteriseringsverktyget
- Städning av GRASS GIS-tester

Den här funktionen utvecklades av [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funktion: Visa fältbegränsningarna för ”mallager” i gränssnittet för algoritmen ”Omstrukturera fält”
När du migrerar data är det viktigt att känna till begränsningarna i mållagren (även kallade mallager).

Algoritmen ”Omstrukturera fält” markerar nu begränsningar och visar mer information om dem i verktygstips.

![bild106](images/entries/75100644-6079a500-559e-11ea-91b6-f99fa05451de.webp)

Den här funktionen finansierades av [SwissTierras Colombia](https://swisstierrascolombia.com/)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
### Funktion: Ny algoritm för konvertering till kurvor
Vi har lagt till en algoritm som konverterar segmenterade geometrier till kurvgeometrier.

Algoritmen betraktar följande punkter som en kurva om de är jämnt fördelade och ligger inom toleransen.

![bild107](images/entries/c747d86081f3862d9d4bbb2ab067103daceab724.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Program- och projektalternativ
### Funktion: Lägg till projektvariablerna \@layers och \@layer_ids
Lägg till projektvariablerna \@layers och \@layer_ids som innehåller listor över kartlager och deras id:n i det aktuella projektet

Det här motsvarar de befintliga @map_layers och @map_layer_ids, men till skillnad från map-varianterna returneras ALLA projektlager, även de som inte hör till kartinställningarna i den aktuella kontexten.

Sponsrat av SLYR

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Dataleverantörer
### Funktion: Tillåt att attribut läggs till i dialogrutan Nytt tillfälligt lager
Du kan nu lägga till attribut direkt i dialogrutan Nytt tillfälligt lager. Därmed liknar den mer andra dialogrutor, till exempel Ny shapefil och Ny GeoPackage-fil. ![image108](images/entries/81394331-76711d80-912a-11ea-8b86-4f2789adff08.webp)

Det går fortfarande att skapa ett tillfälligt lager utan attribut genom att låta bli att lägga till fält i listan.

Den här funktionen utvecklades av [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funktion: Tillåt geometrilösa DBF-tabeller i dialogrutan Ny shapefil
Tillåt att ”vanliga” DBF-filer utan tillhörande geometrier skapas från dialogrutan Ny shapefil.

![bild109](images/entries/81068877-be553200-8ee9-11ea-9a06-a4d30e773cf6.webp)

Det kan vara användbart att skapa DBF-tabeller i vissa fall, och det är omständligt att behöva använda tredjepartsverktyg i stället för att göra det i QGIS. Det här gör också dialogrutan Ny shapefil mer konsekvent med dialogrutan Ny GeoPackage-fil, som redan kan skapa ”geometrilösa” tabeller.

Den här funktionen utvecklades av [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funktion: Tillåt filtrering av WM(T)S-listan i källdialogrutan
Gör det möjligt att filtrera mellan listorna över WMS och WMTS i källdialogrutan

WMS ![image110](images/entries/80964825-d0fc3800-8e11-11ea-9961-34edb623458c.webp)

WMTS ![image111](images/entries/80964191-b4abcb80-8e10-11ea-8b80-395dbb37b45c.webp)

Sponsrat av QGIS Swiss user group

Funktionen utvecklades av [Denis Rouzaud](https://api.github.com/users/3nids)
### Funktion: Lägg till vektorrutor i Datakällhanteraren och menyn Lager
En ny flik i datahanterarens dialogruta gör det möjligt att hantera och lägga till anslutningar till vektorplattor, inklusive import och export. Ett motsvarande alternativ läggs också till på menyn Lager.

Den här funktionen utvecklades av [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funktion: Import/export för ArcGIS Map- och FeatureServer-anslutningar
Lägg till den saknade funktionen för import/export av ArcGIS MapServer- och FeatureServer-anslutningar.

Den här funktionen utvecklades av [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funktion: Lägg till XYZ-rutor i Datakällhanteraren och menyn Lager
Lägger till en flik i Datakällhanteraren för att hantera och lägga till XYZ-anslutningar samt en motsvarande post i menyn Lager.

Den här funktionen utvecklades av [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funktion: Transaktionsgrupp för SpatiaLite
Implementering av transaktioner för den inbyggda SpatiaLite-leverantören.

Den här funktionen finansierades av [ARPA Piemonte](http://www.arpa.piemonte.it/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
### Funktion: Spara utdata direkt till fler databasformat och andra förbättringar
Uppdateringen gör det möjligt att spara vektorutdata från Bearbetning direkt till fler databasformat.

Tidigare kunde utdata bara skrivas direkt till Postgres-databaser. Nu är funktionen mer flexibel och stöder direkt skrivning till alla databasleverantörer som implementerar anslutnings-API:et, för närvarande Postgres, GeoPackage, SpatiaLite och SQL Server

Det innebär att du nu kan spara utdata direkt till SQL Server- eller SpatiaLite-databaser, utöver de befintliga alternativen GPKG och Postgres

Så snart Oracle, DB2 med flera har stöd för anslutnings-API:et får vi även direkt skrivstöd för dem!

Det gör vi med en inbäddad version av den nya widgeten ”Nytt databastabellnamn”.

![bild112](images/entries/77608752-dab89300-6f69-11ea-9c48-eefca7a4d199.gif)

Andra förbättringar omfattar följande:
- Du kan nu dra och släppa filer eller kataloger från filhanteraren eller QGIS webbläsare till utdataparametrar för att enkelt skriva över filerna eller spara i katalogen, på samma sätt som för indata
- Det går att skriva skript som skickar utdata direkt till VALFRI QGIS-dataleverantör, även Oracle och DB2. De visas bara inte i gränssnittet ännu eftersom de inte stöder anslutnings-API:et

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Lägg till en särskild parametertyp för databasanslutningar
Gör det möjligt att välja bland registrerade databasanslutningar för en viss databasleverantör. Leverantören måste ha stöd för anslutnings-API:et.

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: PG – visa främmande tabeller
Visa främmande tabeller i webbläsaren och dialogrutan för val av datakälla.

Den här funktionen utvecklades av [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funktion: PG-raster – gör filterinställningen tillgänglig i programmet
Detta bör vara den sista ändringen i dataleverantören för PG-raster och gör följande filteralternativ tillgängliga:
- Filter kan anges i datakälldialogrutan (som för vektorlager)
- Filter kan anges från teckenförklaringens snabbmeny (som för vektorlager)
- Renderaren, utbredningen och minimi- och maximistatistiken uppdateras också när filtret ändras
- Nya tester för det nya beteendet

![bild113](images/entries/75894983-49a43f80-5e35-11ea-95a8-a86276b39bbc.gif)

Den här funktionen finansierades av [ARPA Piemonte](http://www.arpa.piemonte.it/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
### Funktion: Postgres – spara objekt i tabeller med genererade fält
Gör det möjligt att uppdatera och infoga objekt i PostgreSQL-tabeller med genererade fält. GENERATED-kolumner infördes i PostgreSQL 12 och gör att kolumnvärden kan genereras från andra kolumner i samma tabell. Därmed behövs inga utlösare för att exempelvis automatiskt fylla i och hålla en kolumn med polygonernas tyngdpunkter eller areor uppdaterad utifrån geometrikolumnen.

Den här funktionen utvecklades av [José de Paula Rodrigues N. Assis](https://api.github.com/users/espinafre)
### Funktion: Stöd för fälttyperna Date och DateTime i SpatiaLite och Avgränsad text
Leverantörerna för SpatiaLite och Avgränsad text stöder nu fälttyperna Date och DateTime.

Den här funktionen utvecklades av [Mathieu Pellerin](https://api.github.com/users/nirvn)
## QGIS Server
### Funktion: Lägg till konfigurationsalternativet QGIS_SERVER_IGNORE_BAD_LAYERS
Gör det möjligt att åsidosätta standardbeteendet när lager är ogiltiga, vilket annars gör hela projektet ogiltigt.

När värdet är TRUE hoppas ogiltiga lager över och resten av projektet blir tillgängligt.

Den här funktionen finansierades av [Geoinformatikbüro Dassau GmbH](https://www.gbd-consult.de/home.html)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it)
### Funktion: Serverns projektinställningar får attributet ”expanded”
Utöver attributen ”visible” och ”mutuallyExclusive” lägger uppdateringen till ”expanded” i serverns svar på GetProjectSettings. Då kan en webbklient se vilka element i lagerträdet som är utfällda eller hopfällda och visa dem på samma sätt i webbplatsens kartlagerlista.

Den här funktionen utvecklades av [mhugent](https://api.github.com/users/mhugent)
### Funktion: Lägg till serverparametrarna NO_MTEXT och FORCE_2D för DXF-export
QGIS Server stöder nu de nya parametrarna `NO_MTEXT` och `FORCE_2D` för att styra text- och linjesymboler i skapade DXF-filer.

Lägger till saknade parametrar i GetDxf-begäran.

Funktionen utvecklades av [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Funktion: Projektvalidator för WMS
Validatorn i QGIS Server har setts över. Verktyget är användbart när du vill publicera ett QGIS-projekt via WMS-protokollet.

Validatorn kan nu också anropas från PyQGIS, så insticksmoduler kan använda den.

Den här funktionen finansierades av [3Liz](https://www.3liz.com)

Funktionen utvecklades av [Etienne Trimaille](https://github.com/Gustry)
### Funktion: WebP
> WebP är ett modernt bildformat med effektiv komprimering för webben, både med och utan förlust. WebP ger mindre och innehållsrika bilder som gör webben snabbare.
> 
> Förlustfritt komprimerade WebP-bilder är 26 % mindre än PNG-bilder. WebP-bilder med förlustkomprimering är 25–34 % mindre än jämförbara JPEG-bilder vid samma SSIM-kvalitetsindex.

Källa: <https://developers.google.com/speed/webp>

Med WebP stöder QGIS Server nu ett format som ger mindre filer med samma kvalitet och även stöder transparens.

Den här funktionen finansierades av [OPENGIS.ch](https://www.opengis.ch)

Funktionen utvecklades av [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Insticksmoduler
### Funktion: Tillåt att insticksmoduler registrerar egna hanterare för ”Öppna projekt”
Det gör att insticksmoduler kan utöka dialogrutan Öppna projekt med nya filfilter som visas i formatlistan bredvid det befintliga alternativet ”QGS-projekt”.

Egna projekthanterare får då först försöka läsa in projektfilerna.

Insticksmoduler kan därmed utöka QGIS stöd med integrerad öppning av projekt i andra format än QGS/QGZ, till exempel ArcGIS MXD-dokument och MapInfo WOR-arbetsytor direkt från dialogrutan för att öppna projekt.

Dessa projekt i andra format läggs också till i listan över senaste projekt och på välkomstskärmen, så att de behandlas som förstklassiga projekt i QGIS.

Sponsrat av SLYR

![bild114](images/entries/78514331-1833e080-77f4-11ea-9c8d-a5e9ead7dc1a.gif)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Låt användare installera stabila eller experimentella insticksmoduler
Insticksmodulhanteraren låter nu användaren välja mellan en stabil och en experimentell version av en insticksmodul.

Det går därmed att ha förhandsversioner av insticksmoduler i förrådet för avancerade användare att testa. De kan också enkelt byta tillbaka till stabila versioner utan att avmarkera det globala alternativet *Aktivera experimentella*.

Ändringen påverkar inte användare som inte har markerat alternativet *Aktivera experimentella*.

![bild115](images/entries/75906887-b1638600-5e47-11ea-98c6-06fb664ab177.webp)

Den här funktionen finansierades av [Swiss QGIS User Group](https://www.qgis.ch/)

Den här funktionen utvecklades av [Olivier Dalang](https://api.github.com/users/olivierdalang)
## Programmerbarhet
### Funktion: Stöd för att lägga till dockningspaneler som flikar: addTabifyDockWidget()
Dockningspaneler lämpar sig väl för komplexa gränssnitt som utökar funktionaliteten i QGIS.

Nu kan både utvecklare av kärnan och av insticksmoduler lägga sina dockningskomponenter som flikar ovanpå befintliga. De kan till och med välja vilken befintlig dockningskomponent deras egen ska visas ovanpå.

![bild116](images/entries/80051225-4b0cf280-84dd-11ea-9016-84a4303f230f.gif)

Den här funktionen finansierades av [SwissTierras Colombia](https://swisstierrascolombia.com/)

Den här funktionen utvecklades av [Germán Carrillo](https://github.com/gacarrillor)
### Funktion: Flytta utdataparametrarnas omslag till det nya API:et
Omslagen för utdataparametrar, inklusive mål för objekt, vektor, raster, filer och kataloger, har flyttats till det nya C++-API:et för dialogrutan och modelldesignern.

Det här ger flera nya möjligheter, till exempel:
- Modeller med statiska utdata för underalgoritmer, till exempel att alltid spara en underalgoritms utdata till ett GeoPackage- eller Postgres-lager
- Modeller med uttrycksbaserade utdatavärden för underalgoritmer, till exempel att automatiskt skapa ett filnamn utifrån dagens datum och spara utdata i den filen

![bild117](images/entries/78028688-bbbf6400-73a2-11ea-9b7f-a7d81133d321.gif)

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Flytta de sista återstående indataparametrarna till det nya API:et
Uppdateringen portar indataparametrarna Rasterband och Flera lager till det nya C++-API:et.

Fördelarna omfattar följande:
- Uttrycksbaserade listor över band och lager i modeller
- Inbäddade, icke-blockerande listor för parametrar med flerval (fält, band, lagerlistor, uppräkningar)
- Omordning av indata för flerlagerparametrar i modeller för att ange en viss lagerordning

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Porta parametrarna Objektkälla, Rasterlager, Vektorlager och Meshlager till det nya API:et
Det går nu att använda uttrycksbaserade lagerkällor i bearbetningsmodeller.

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Vektorrutlager – del 1
Detta är det inledande arbetet med stöd för vektorrutlager.

![image118](images/entries/77539757-2d2e7c80-6ea2-11ea-9098-c6c0924f9d59.webp) (De röda linjerna är inte renderingsartefakter. De har ritats avsiktligt för att visa rutornas gränser.)
### Sammanfattning
Hittills omfattar detta bara ändringar i biblioteket qgis_core.

Viktigaste tilläggen till det offentliga API:et:
- QgsVectorTileLayer – den huvudsakliga kartlagerklassen
- QgsVectorTileRenderer – basklass för renderare av vektorrutor
- QgsVectorTileBasicRenderer – standardrenderare

Nya privata klasser (kan läggas till i det offentliga API:et vid behov):
- QgsVectorTileLoader – hämtar rutor från nätverket eller MBTiles
- QgsVectorTileMVTDecoder – avkodar råa rutdata till objekt
- QgsVectorTileLayerRenderer – sköter hela renderingen (hämta, avkoda och rita)
- QgsVectorTileUtils – olika användbara funktioner

Några nya klasser som kan delas av vektor- och rasterrutor:
- QgsTileXYZ – en rutas position i en rutmatris (zoomnivå, kolumn, rad)
- QgsTileRange – rektangulärt urval i en rutmatris (start- och slutkolumn samt rad)
- QgsTileMatrix – beskrivning av en rutmatris (kartutbredning, zoomnivå, skala, antal rader och kolumner)

(QgsTileMatrixSet läggs också till senare när fler rutmatrisuppsättningar än GoogleCRS84Quad stöds)
### Testning
Du kan läsa in ett vektorrutlager från Python-konsolen, till exempel:

    ds = QgsDataSourceUri() ds.setParam("type","xyz")
    ds.setParam("url", "https://api.maptiler.com/tiles/v3/{z}/{x}/{y}.pbf?key=YOUR_FREE_API_KEY") 
    uri = bytes(ds.encodedUri()).decode('utf-8')
    vtl = QgsVectorTileLayer(uri, "Vector Tiles Test")
    QgsProject.instance().addMapLayer(vtl)
    
Du kan också läsa in vektorrutor från en lokal MBTiles-fil. Använd ”mbtiles” för ”type” och en lokal sökväg för ”url”, till exempel ”/home/martin/x.mbtiles”.

Det finns för närvarande inget stöd för etikettering.
### Tack
Stort tack till alla finansiärer som bidrog till insamlingen och gjorde detta möjligt – <https://www.lutraconsulting.co.uk/blog/2020/04/02/vectortiles-donors>

Den här funktionen finansierades av [QGIS Community](https://www.lutraconsulting.co.uk/crowdfunding/vectortile-qgis/)

Den här funktionen utvecklades av [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk)
### Funktion: Porta utbredningsparametern i Bearbetning till det nya API:et och gör fler förbättringar
Uppdateringen portar utbredningsparametern till det nya C++-API:et och gör samtidigt följande:
- Den befintliga grafiska komponenten ”QgsExtentGroupBox” omstruktureras så att kärnfunktionaliteten flyttas till ”QgsExtentWidget”. Då kan den användas där en gruppruta är olämplig eller ser illa ut. Ett nytt ”kompakt” läge läggs också till eftersom standardutseendet tar mycket plats.
- Den nya parameterwidgeten använder den gemensamma QgsExtentWidget så att all duplicerad kod i det gamla Python-gränssnittet kan tas bort
- Gör det möjligt att dra kartlager från lagerträdet till QgsExtentWidget för att automatiskt anpassa utbredningen
- Gör det möjligt för QgsExtentWidget att ha null som värde
- Gör det möjligt att ange QgsGeometry-värden för utbredningsparametrar. Det underlättar användningen av dem i läget ”förberäknat värde” i modeller. Du kan nu använda alla uttryckets geometrifunktioner för att beräkna en geometri vars omslutande rektangel används som parametervärde i underalgoritmen

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Gränssnitt och API för gemensamma utvecklings- och felsökningsverktyg
Lägger till gränssnittskrokar så att insticksmoduler och C++-kod kan registrera utvecklings- och felsökningsverktyg

Verktygen visas i en ny dockningspanel för utveckling och felsökning, vilket ger dem en gemensam plats och hantering i gränssnittet.

Avsikten är att flytta specialiserade utvecklings- och felsökningsverktyg till det gemensamma gränssnittet, till exempel:
- Nätverkslogg
- Inspektör för lokala Python-variabler
- Verktyg för felsökning av starttider
- Verktyg för felsökning av lagrens inläsnings- och renderingstider …?

Här är en demonstration som visar ett utvecklarverktyg för ”Python locals”:

![bild119](images/entries/77492080-55f74780-6e8b-11ea-9141-1b96c42c29eb.webp)

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funktion: Stöd för datatyper i QgsProcessingParameterMapLayer
Gör det möjligt att definiera vilka lagertyper `QgsProcessingParameterMapLayer` accepterar. Det är användbart när en algoritm kan arbeta med olika lagertyper, till exempel punkter och raster, och undviker att samma algoritm behöver dupliceras för olika indata.

Detta är en API-förbättring som de flesta användare inte ser.

Den här funktionen utvecklades av [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funktion: Lägg till bearbetningsparametrar för databasschema och tabellnamn
Ersätter de tidigare tillfälliga Python-omslagen för PostGIS-komponenter med särskilda C++-parametrar för scheman och tabeller, med omslag byggda på kärnans anslutnings-API.

Referens: NRCan Contract#3000707093

Funktionen utvecklades av [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Viktiga rättelser
### Funktion: Felrättningar av Alessandro Pasotti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för bakåtportering till 3.10 (GitHub) |
| --- | --- | --- | --- |
| GetFeatureInfo visar inte relationsreferenser för QGIS Server | [#36549](https://github.com/qgis/QGIS/issues/36549) | Det visade sig vara ett funktionsönskemål | Ej tillämpligt |
| OGR-leverantörens QgsOgrProvider::changeAttributeValues returnerar true vid fel | [#36583](https://github.com/qgis/QGIS/issues/36583) | [PR #36620](https://github.com/qgis/QGIS/pull/36620) | Ej tillämpligt |
| GPKG-transaktionsgrupper lagras med ett tomt andra nyckelpar | [#36525](https://github.com/qgis/QGIS/issues/36525) | [PR #36660](https://github.com/qgis/QGIS/pull/36660) | [PR #37157](https://github.com/qgis/QGIS/pull/37157) |
| Symbologi som använder relationer sprids inte i QGIS Server | [#36614](https://github.com/qgis/QGIS/issues/36614) | Kan inte återskapa felet | Ej tillämpligt |
| ”Inläsning av PostGIS-raster med QGIS 3.12.3 orsakar en krasch” | [#36689](https://github.com/qgis/QGIS/issues/36689) | [PR #36702](https://github.com/qgis/QGIS/pull/36702) | Inte relevant |
| Fid-värdet i GetFeatureInfo skiljer sig mellan application/json och application/vnd.ogc.gml | [#36262](https://github.com/qgis/QGIS/issues/36262) | [PR #36733](https://github.com/qgis/QGIS/pull/36733) | [PR #37158](https://github.com/qgis/QGIS/pull/37158) |
| OGR- och SpatiaLite-leverantörerna stöder inte unika begränsningar på databasnivå i GPKG respektive SpatiaLite | [#36468](https://github.com/qgis/QGIS/issues/36468) | [PR #36802](https://github.com/qgis/QGIS/pull/36802) | Ej tillämpligt |
| Inget värde visas i attributformuläret om värdet saknas i värdekartan | [#32756](https://github.com/qgis/QGIS/issues/32756) | [PR #36804](https://github.com/qgis/QGIS/pull/36804) | Ej tillämpligt |
| DB Manager visar inte längre frågeresultat | [#36205](https://github.com/qgis/QGIS/issues/36205) | [PR #36823](https://github.com/qgis/QGIS/pull/36823) | Ej tillämpligt |
| DB Manager visar inte längre frågeresultat | [#36205](https://github.com/qgis/QGIS/issues/36205) | [PR #36831](https://github.com/qgis/QGIS/pull/36831) | Ej tillämpligt |
| Dra och släpp fungerar inte i GPKG-webbläsaren | Ej rapporterat | [PR #36972](https://github.com/qgis/QGIS/pull/36972) | [PR #37159](https://github.com/qgis/QGIS/pull/37159) |
| Det går inte att spara ett projekt i GeoPackage | [#36832](https://github.com/qgis/QGIS/issues/36832) | [PR #36980](https://github.com/qgis/QGIS/pull/36980) | Ej tillämpligt |
| Det går att lagra text i ett numeriskt fält med redigeringswidgeten för datum och tid, trots att det inte borde vara möjligt | [#36715](https://github.com/qgis/QGIS/issues/36715) | [#36715](https://github.com/qgis/QGIS/issues/36715) | Ej tillämpligt |
| Det går mycket långsamt att skapa objekt när sammanfogningar används | [#36167](https://github.com/qgis/QGIS/issues/36167) | [PR #36866](https://github.com/qgis/QGIS/pull/36866), [PR #36963](https://github.com/qgis/QGIS/pull/36963) | Ej tillämpligt |
| QGIS Server: WFS-begäran använder inte SrsName för geometrin | [#36398](https://github.com/qgis/QGIS/issues/36398) | [PR #36926](https://github.com/qgis/QGIS/pull/36926), [PR #37071](https://github.com/qgis/QGIS/pull/37071) | Inte kritiskt |
| Det går inte att ta bort en sparad GeoPackage-anslutning från webbläsaren | [#36930](https://github.com/qgis/QGIS/issues/36930) | [PR #36937](https://github.com/qgis/QGIS/pull/36937) | [PR #37166](https://github.com/qgis/QGIS/pull/37166) |
| Begränsningar: Unikhetsbegränsningen utvärderas felaktigt för 0 | [#36962](https://github.com/qgis/QGIS/issues/36962) | [PR #36967](https://github.com/qgis/QGIS/pull/36967) | Ej tillämpligt |
| PyQGIS: OriginJoin-fält saknas i QgsFields för QgsLayerVector för GeoPackage-lager | [#36977](https://github.com/qgis/QGIS/issues/36977) | Kan inte återskapas | Ej tillämpligt |
| Sammanfogade tabeller kan inte redigeras trots att alternativet ”Redigerbart sammanfogat lager” är markerat | [#36934](https://github.com/qgis/QGIS/issues/36934) | Kan inte återskapas/pågår | Ej tillämpligt |
| Tar bort oanvända ”allowMethod” från qgisservice/qgisserverapi | [#36163](https://github.com/qgis/QGIS/issues/36163) | [PR #36997](https://github.com/qgis/QGIS/pull/36997) | Ej tillämpligt |
| Enhetlig fönstertitel | [#35761](https://github.com/qgis/QGIS/issues/35761) | [PR #36998](https://github.com/qgis/QGIS/pull/36998) | Ej tillämpligt |
| Etikettering: Problem med aktivering av gråmarkerad datadefinierad justering | [#37003](https://github.com/qgis/QGIS/issues/37003) | [PR #37006](https://github.com/qgis/QGIS/pull/37006) | [PR #37167](https://github.com/qgis/QGIS/pull/37167) |
| QGIS rapporterar ”inga lager” i GeoPackage när GeoPackage-katalogen är skrivskyddad | [#36574](https://github.com/qgis/QGIS/issues/36574) | [PR #37018](https://github.com/qgis/QGIS/pull/37018) | Inte kritiskt (enbart användarupplevelse) |
| Sammanfogade tabeller kan inte redigeras trots att alternativet ”Redigerbart sammanfogat lager” är markerat | [#36934](https://github.com/qgis/QGIS/issues/36934) | Åtgärdas inte | Ej tillämpligt |
| Tidsstämplar från PostGIS-frågor i DB Manager visas som `PyQT5.QTCore.QDateTime(2020, 3, 17 | [#35140](https://github.com/qgis/QGIS/issues/35140) | [PR #37042](https://github.com/qgis/QGIS/pull/37042) | Ej tillämpligt |
| Felaktig bildförhandsvisning och storlek på bildförhandsvisningen i formuläret | [#33682](https://github.com/qgis/QGIS/issues/33682) | [PR #37093](https://github.com/qgis/QGIS/pull/37093) | [PR #37168](https://github.com/qgis/QGIS/pull/37168) |
| Det går inte att ändra värdet i vertexredigeraren när språkinställningarna använder kommatecken som decimalavgränsare | [#29682](https://github.com/qgis/QGIS/issues/29682) | [PR #37135](https://github.com/qgis/QGIS/pull/37135) | [PR #37169](https://github.com/qgis/QGIS/pull/37169) |
| QGIS kraschar vid identifiering i ett WMS-lager med formatet ”feature” | [#29443](https://github.com/qgis/QGIS/issues/29443) | [PR #37171](https://github.com/qgis/QGIS/pull/37171) | [PR #37210](https://github.com/qgis/QGIS/pull/37210) |
| Försök att skapa ett nytt objekt i SpatiaLite med transaktionsgrupp och NOT NULL-begränsning misslyckas | [#37236](https://github.com/qgis/QGIS/issues/37236) | Åtgärdas inte | Ej tillämpligt |
| När ”Lägg till objekt” används för att skapa ett objekt och ett underordnat objekt med en transaktionsgrupp uppstår ett främmande nyckelfel | [#37222](https://github.com/qgis/QGIS/issues/37222) | [PR #37249](https://github.com/qgis/QGIS/pull/37249) | Inte kritiskt |
| Objekt saknas och objektantalet är inkonsekvent i ett vektorlager från SpatiaLite | [#29264](https://github.com/qgis/QGIS/issues/29264) | [PR #37277](https://github.com/qgis/QGIS/pull/37277) | Återstår |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Alessandro Pasotti](https://www.itopen.it/)
### Funktion: Felrättningar av Loïc Bartoletti
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för bakåtportering till 3.10 (GitHub) |
| --- | --- | --- | --- |
| Åtgärdar fel när vektorlagret har Z-värden | [#32016](https://github.com/qgis/QGIS/issues/32016) | [PR #36553](https://github.com/qgis/QGIS/pull/36553) | [PR #36595](https://github.com/qgis/QGIS/pull/36595) |
| Åtgärdar rektangel från tre punkter | [#35043](https://github.com/qgis/QGIS/issues/35043), [#35671](https://github.com/qgis/QGIS/issues/35671) | [PR #36523](https://github.com/qgis/QGIS/pull/36523) | [PR #36560](https://github.com/qgis/QGIS/pull/36560) |
| Tillåt sökning efter qmlplugindump i olika sökvägar | Ej tillämpligt | [PR #36513](https://github.com/qgis/QGIS/pull/36513) | Ej tillämpligt |
| Åtgärdar att ord saknas i widgeten för avancerade inställningar | [PR #35643](https://github.com/qgis/QGIS/pull/35643)#issuecomment-610215386 | [PR #36511](https://github.com/qgis/QGIS/pull/36511) | Ej tillämpligt |
| Åtgärdar interpolering vid delning av geometrier | [PR #36514](https://github.com/qgis/QGIS/pull/36514) | [#33489](https://github.com/qgis/QGIS/issues/33489) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Loïc Bartoletti](https://www.oslandia.com/)
### Funktion: Felrättningar av Even Rouault
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för bakåtportering till 3.10 (GitHub) |
| --- | --- | --- | --- |
| Felaktig tolkning av EPSG-kod från en PRJ-fil i QGIS-dev (PROJ 7.1.0) | [#36111](https://github.com/qgis/QGIS/issues/36111) | [PROJ PR 2240](https://github.com/OSGeo/PROJ/pull/2240) | Ej tillämpligt: PROJ-problem |
| QGIS kraschar när en fil läggs till i GeoPackage → lager → fält (BLOB) | [#30210](https://github.com/qgis/QGIS/issues/30210) | [PR #36722](https://github.com/qgis/QGIS/pull/36722) | [PR #36737](https://github.com/qgis/QGIS/pull/36737) |
| Otydligt felmeddelande när WFS-anslutningen misslyckas | [#29866](https://github.com/qgis/QGIS/issues/29866) | [PR #36717](https://github.com/qgis/QGIS/pull/36717) | [PR #36735](https://github.com/qgis/QGIS/pull/36735) |
| QGIS kraschar när kartan ritas om efter byte av CRS | [#29672](https://github.com/qgis/QGIS/issues/29672) | Kan inte återskapa felet | Ej tillämpligt |
| QGIS kraschar när ”Öppna katalog” väljs i snabbmenyn för senaste projekt | [#31630](https://github.com/qgis/QGIS/issues/31630) | [PR #36738](https://github.com/qgis/QGIS/pull/36738) | [PR #36755](https://github.com/qgis/QGIS/pull/36755) |
| Problem vid omprojektion av raster till CRS 54019 och 54042 | [#35512](https://github.com/qgis/QGIS/issues/35512) | [PROJ PR 2243](https://github.com/OSGeo/PROJ/pull/2243) | Ej tillämpligt: PROJ-problem |
| WFS-leverantör VARNING – kan inte skapa tillfällig SpatiaLite-cache vid Flatpak-installation | [#36545](https://github.com/qgis/QGIS/issues/36545) | [PR #36745](https://github.com/qgis/QGIS/pull/36745) | Ej tillämpligt |
| WFS-transaktionsåtgärd som använder GetCapabilities-URI | [#34307](https://github.com/qgis/QGIS/issues/34307) | [PR #36746](https://github.com/qgis/QGIS/pull/36746) | Ej tillämpligt |
| QGIS 3.10.2 kraschar när två PostGIS-rasterlager visas | [#34456](https://github.com/qgis/QGIS/issues/34456) | - | Ej tillämpligt |
| QGIS 3.4.10 kraschar – Python | [#31304](https://github.com/qgis/QGIS/issues/31304) | Redan åtgärdat i master | [PR #36751](https://github.com/qgis/QGIS/pull/36751) |
| WMS-leverantören förväntar sig nyckelordet SERVICE=WMTS med versaler för att identifiera WMTS | [#36659](https://github.com/qgis/QGIS/issues/36659) | [PR #36752](https://github.com/qgis/QGIS/pull/36752) | [PR #36766](https://github.com/qgis/QGIS/pull/36766) |
| Ursprungspositionen saknas alltid i WCS DescribeCoverage-svaret | [#36504](https://github.com/qgis/QGIS/issues/36504) | [PR #36754](https://github.com/qgis/QGIS/pull/36754) | [PR #36781](https://github.com/qgis/QGIS/pull/36781) |
| Felaktig utbredning om lagret innehåller en punkt vid 0,0 | [#33823](https://github.com/qgis/QGIS/issues/33823) | Inte ett QGIS-fel. Åtgärdat i GDAL 3.1 | Ej tillämpligt |
| Projektion känns inte igen vid konvertering från MapInfo | [#34471](https://github.com/qgis/QGIS/issues/34471) | [PR #36758](https://github.com/qgis/QGIS/pull/36758) | [PR #36783](https://github.com/qgis/QGIS/pull/36783) |
| QGIS kraschar eller låser sig när en stor CSV-fil läggs till som lager med avgränsad text | [#36392](https://github.com/qgis/QGIS/issues/36392) | [PR #36778](https://github.com/qgis/QGIS/pull/36778) | [PR #36810](https://github.com/qgis/QGIS/pull/36810) |
| QGIS 3.12 okänt CRS eller Välj transformation | [#36837](https://github.com/qgis/QGIS/issues/36837) | [GDAL-incheckning 68133b8](https://github.com/OSGeo/gdal/commit/68133b8b6f724a581a5dcb19fbdcd657ddbd6c4c) | [GDAL-incheckning 6ae7f60](https://github.com/OSGeo/gdal/commit/6ae7f60a5914a2f16b8b1a94758f10e6621e4aca) |
| BIGTIFF-felet framgår inte tydligt av bearbetningsloggen | [#36867](https://github.com/qgis/QGIS/issues/36867) | [GDAL-incheckning cfc8e61](https://github.com/OSGeo/gdal/commit/cfc8e613ad86dd4b00604dd64df239916ccda135) | [GDAL-incheckning fb88e3c](https://github.com/OSGeo/gdal/commit/fb88e3ca5c8905fbcaab79e96a2bfc1c36f72d08) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Even Rouault](http://www.spatialys.com/)
### Funktion: Felrättningar av Paul Blottiere
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för bakåtportering till 3.10 (GitHub) |
| --- | --- | --- | --- |
| Åtgärdar segmenteringsfel när ett lager läggs till | [Sändlista](https://lists.osgeo.org/pipermail/qgis-developer/2020-June/061421.html) | [PR #36910](https://github.com/qgis/QGIS/pull/36910) | Ej tillämpligt |
| Åtgärdar signalanslutning | Ej rapporterat fel | [PR #35836](https://github.com/qgis/QGIS/pull/35836) | Ej tillämpligt |
| Uppdatera API:et så att en teckenförklaring kan exporteras som JSON | Ej rapporterat bindningsfel | [PR #36370](https://github.com/qgis/QGIS/pull/36370) | Ej tillämpligt |
| Minnesdump om vektorrutlagret (filen) blir otillgängligt | [#36821](https://github.com/qgis/QGIS/issues/36821) | Kan inte återskapa felet | Ej tillämpligt |
| Krasch när projekt öppnas och kartdukens utbredning är nan | [#35899](https://github.com/qgis/QGIS/issues/35899) | Kan inte återskapa felet | Ej tillämpligt |
| Vissa funktioner i rasterkalkylatorn får QGIS att krascha | [#35583](https://github.com/qgis/QGIS/issues/35583) | [PR #37273](https://github.com/qgis/QGIS/pull/37273) | Ej tillämpligt |
| Hjälplagring kan inte användas i ett lager som inte går att redigera | [#30376](https://github.com/qgis/QGIS/issues/30376) | Redan åtgärdat. Stängt. | Ej tillämpligt |
| Åtgärdar kompilering med GCC 10, Qt/PyQt 5.15.0 och SIP 4.19.23 | [#37072](https://github.com/qgis/QGIS/issues/37072) | [PR #37116](https://github.com/qgis/QGIS/pull/37116) | [PR #37250](https://github.com/qgis/QGIS/pull/37250) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Paul Blottiere](https://hytech-imaging.fr/)
### Funktion: Felrättningar av Julien Cabieces
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för bakåtportering till 3.10 (GitHub) |
| --- | --- | --- | --- |
| Reproducerbar krasch vid användning av QgsMapCanvas.items() med Oracle-lager | [#33791](https://github.com/qgis/QGIS/issues/33791) | [PR #36240](https://github.com/qgis/QGIS/pull/36240) | [PR #36246](https://github.com/qgis/QGIS/pull/36246) |
| Radbrytningar ignoreras i hjälppanelen för användaruttryck | [#36191](https://github.com/qgis/QGIS/issues/36191) | [PR #36249](https://github.com/qgis/QGIS/pull/36249) | [PR #36387](https://github.com/qgis/QGIS/pull/36387) |
| ”Redigera användaruttryck” tillåter inte namnbyte på användaruttrycket | [#36192](https://github.com/qgis/QGIS/issues/36192) | [PR #36349](https://github.com/qgis/QGIS/pull/36349) | Ej tillämpligt |
| Det går inte att ändra etiketterna för rastersymbologins klasser | [#36172](https://github.com/qgis/QGIS/issues/36172) | [PR #36376](https://github.com/qgis/QGIS/pull/36376) | [PR #36533](https://github.com/qgis/QGIS/pull/36533) |
| Krasch när lagret saknas | [#33300](https://github.com/qgis/QGIS/issues/33300) | Kan inte återskapa felet | Ej tillämpligt |
| Markera med uttryck ger felaktiga resultat vid division av heltalsfält för shapefiler | [#35449](https://github.com/qgis/QGIS/issues/35449) | [PR #2531](https://github.com/OSGeo/gdal/pull/2531) | Ej tillämpligt |
| concat(field1, field2) sammanfogar 0 i stället för en tom sträng ('') om något av fälten är NULL | [#36112](https://github.com/qgis/QGIS/issues/36112) | [PR #36521](https://github.com/qgis/QGIS/pull/36521) | [PR #36529](https://github.com/qgis/QGIS/pull/36529) |
| Fastnar i fönstret Senaste projekt när en tom fil öppnas i 3.10.3 | [#34809](https://github.com/qgis/QGIS/issues/34809) | Kan inte återskapa felet | Ej tillämpligt |
| QGIS kraschar när objekt i mapCanvas-scenen hämtas om objekt identifieras | [#34457](https://github.com/qgis/QGIS/issues/34457) | [PR #36439](https://github.com/qgis/QGIS/pull/36439) | [PR #36450](https://github.com/qgis/QGIS/pull/36450) |
| Sorteringen av en kolumn med en värderelation är inkonsekvent | [#36114](https://github.com/qgis/QGIS/issues/36114) | [PR #36776](https://github.com/qgis/QGIS/pull/36776) | [PR #36887](https://github.com/qgis/QGIS/pull/36887) |
| Punkter saknas beroende på kartdukens skala i ett virtuellt lager baserat på en SQLite-fil | [#36054](https://github.com/qgis/QGIS/issues/36054) | [PR #36792](https://github.com/qgis/QGIS/pull/36792) | [PR #36718](https://github.com/qgis/QGIS/pull/36718) |
| Projektet markeras som ändrat så snart markören flyttas på kartduken | [#36796](https://github.com/qgis/QGIS/issues/36796) | [PR #36797](https://github.com/qgis/QGIS/pull/36797) | [PR #36718](https://github.com/qgis/QGIS/pull/36718) |
| Ange filter tillämpas på fel ”version” av tabellen när flera geometrityper finns | [#34982](https://github.com/qgis/QGIS/issues/34982) | [PR #36801](https://github.com/qgis/QGIS/pull/36801)[PR #36718](https://github.com/qgis/QGIS/pull/36718) |  |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Julien Cabieces](https://www.oslandia.com/)
### Funktion: Felrättningar av Bertrand Rix
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för bakåtportering till 3.10 (GitHub) |
| --- | --- | --- | --- |
| Vertexverktyget åsidosätter globala snappningsparametrar | [#36229](https://github.com/qgis/QGIS/issues/36229) | [PR #36231](https://github.com/qgis/QGIS/pull/36231) | Ej tillämpligt |
| QGIS kraschar med en QgsGeometry-metod på en tom samling | [#36142](https://github.com/qgis/QGIS/issues/36142) | [PR #36351](https://github.com/qgis/QGIS/pull/36351) | Ej tillämpligt |
| Selektiv maskning: Fantomlinjer på mörk bakgrund | [#34650](https://github.com/qgis/QGIS/issues/34650) | [PR #36697](https://github.com/qgis/QGIS/pull/36697) | Ej tillämpligt |
| Selektiv maskning: Problem med maskens opacitet | [#34947](https://github.com/qgis/QGIS/issues/34947) | [PR #36697](https://github.com/qgis/QGIS/pull/36697) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Bertrand Rix](https://www.oslandia.com/)
### Funktion: Felrättningar av Sebastien Peillet
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för bakåtportering till 3.10 (GitHub) |
| --- | --- | --- | --- |
| [Oracle] Fel vid sparande av geometrier på grund av felaktiga standardvärden #34482 | [#34482](https://github.com/qgis/QGIS/issues/34482) | [PR #36769](https://github.com/qgis/QGIS/pull/36769) | Ej tillämpligt |
| Ogiltig fråga för standardvärdet i datumkolumnen i ett Oracle-lager | [#32401](https://github.com/qgis/QGIS/issues/32401) | [PR #36769](https://github.com/qgis/QGIS/pull/36769) | Ej tillämpligt |
| Fält saknas i Synlighet med uttryck för en grupp i dra och släpp-formuläret | [#35196](https://github.com/qgis/QGIS/issues/35196) | [PR #36824](https://github.com/qgis/QGIS/pull/36824) | Ej tillämpligt |
| Projektets anpassade skalor visas med vetenskaplig notation | [#36859](https://github.com/qgis/QGIS/issues/36859) | [PR #36860](https://github.com/qgis/QGIS/pull/36860) | Ej tillämpligt |
| Oracle: Tabellerna listas en gång för Polygon och en gång för MultiPolygon, men båda visar alla geometrier | [#32521](https://github.com/qgis/QGIS/issues/32521) | [PR #34358](https://github.com/qgis/QGIS/pull/34358) | Ej tillämpligt |
| Det går inte att ange minimi- och maximivärden som decimaltal i rastersymbologin i QGIS för Linux | [#33859](https://github.com/qgis/QGIS/issues/33859) | [PR #37136](https://github.com/qgis/QGIS/pull/37136) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Sebastien Peillet](https://www.oslandia.com/)
### Funktion: Felrättningar av Alexander Bruy
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för bakåtportering till 3.10 (GitHub) |
| --- | --- | --- | --- |
| Kopiering av en avkortad variabel kopierar den avkortade texten, inte originalet | [#30641](https://github.com/qgis/QGIS/issues/30641) | [PR #36554](https://github.com/qgis/QGIS/pull/36554) | [PR #36576](https://github.com/qgis/QGIS/pull/36576) |
| När fleredigeringsläget stängs av återgår visningen inte till tabellvyn | [#25099](https://github.com/qgis/QGIS/issues/25099) | [PR #36541](https://github.com/qgis/QGIS/pull/36541) | [PR #36630](https://github.com/qgis/QGIS/pull/36630) |
| GRASS-bearbetning: Parameternamn saknas | [#36520](https://github.com/qgis/QGIS/issues/36520) | [PR #36644](https://github.com/qgis/QGIS/pull/36644) | [PR #36690](https://github.com/qgis/QGIS/pull/36690) |
| Åtgärdar omdirigering av stdout-resultat till tillfälliga filer i GRASS-algoritmer | Ej rapporterat | [PR #36618](https://github.com/qgis/QGIS/pull/36618) | [PR #36684](https://github.com/qgis/QGIS/pull/36684) |
| Åtgärdar GRASS-algoritmen r.tileset | Ej rapporterat | [PR #36645](https://github.com/qgis/QGIS/pull/36645) | [PR #36695](https://github.com/qgis/QGIS/pull/36695) |
| QgsRasterTerrainAnalysisPlugin: Kontrollera returvärdet från QgsRelief::processRaster() | [#17452](https://github.com/qgis/QGIS/issues/17452) | [PR #36731](https://github.com/qgis/QGIS/pull/36731) | [PR #36740](https://github.com/qgis/QGIS/pull/36740) |
| Histogrammet för graderad stil i lageregenskaperna försvinner när egenskapsfönstret är för litet | [#25197](https://github.com/qgis/QGIS/issues/25197) | [PR #36732](https://github.com/qgis/QGIS/pull/36732) | [PR #36749](https://github.com/qgis/QGIS/pull/36749) |
| När en bild exporteras med atlasalternativet ”Spara världsfil” får världsfilen fel namn (texten efter punkten saknas) | [#34523](https://github.com/qgis/QGIS/issues/34523) | [PR #36742](https://github.com/qgis/QGIS/pull/36742) | [PR #36748](https://github.com/qgis/QGIS/pull/36748) |
| ”Starta om QGIS” i kraschrapportens dialogruta öppnar inte projektet igen | [#25532](https://github.com/qgis/QGIS/issues/25532) | [PR #36736](https://github.com/qgis/QGIS/pull/36736) | [PR #36750](https://github.com/qgis/QGIS/pull/36750) |
| Export av rasterstil till SLD fungerar bara när utdatafilen har filändelsen .sld | [#35944](https://github.com/qgis/QGIS/issues/35944) | [PR #36774](https://github.com/qgis/QGIS/pull/36774) | [PR #36795](https://github.com/qgis/QGIS/pull/36795) |
| [Stilhanteraren] Kategorien Favoriter saknas i dialogrutan ”Markera efter grupp” från ”Exportera symboler” | [#27315](https://github.com/qgis/QGIS/issues/27315) | [PR #36793](https://github.com/qgis/QGIS/pull/36793) | Inte kritiskt |
| TIN-interpolering – problem med rasterformat och storlek för utdata | [#31970](https://github.com/qgis/QGIS/issues/31970) | [PR #36822](https://github.com/qgis/QGIS/pull/36822) | [PR #36844](https://github.com/qgis/QGIS/pull/36844) |
| Lagerpanelen: ”Redigera symbol” gör inget om ingen symbol har definierats för en regel i regelbaserad rendering | [#23048](https://github.com/qgis/QGIS/issues/23048) | [PR #36954](https://github.com/qgis/QGIS/pull/36954) | Inte kritiskt |
| Attribut förskjuts i resultaten från algoritmen Serviceområde | Ej rapporterat | [PR #37074](https://github.com/qgis/QGIS/pull/37074), [PR #37097](https://github.com/qgis/QGIS/pull/37097) | Ej tillämpligt |
| Ramverket för bearbetningstester avrundar inte värden som konverterats till tal | Ej rapporterat | [PR #37234](https://github.com/qgis/QGIS/pull/37234) | Ej tillämpligt |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av Alexander Bruy
### Funktion: Felrättningar av Nyall Dawson
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för bakåtportering till 3.10 (GitHub) |
| --- | --- | --- | --- |
| Åtgärdar minnesläcka i 3D-renderaren för mesh | Ej rapporterat | [Incheckning 4b5a63d](https://github.com/qgis/QGIS/commit/4b5a63d11b7ea5baf6931c8abf86e132c706c1be) | Ej tillämpligt |
| Åtgärdar låsning vid rendering av symbolförhandsvisningar med meter som kartenhet | [#28690](https://github.com/qgis/QGIS/issues/28690) | [Incheckning 7c6286f](https://github.com/qgis/QGIS/commit/7c6286f8dfb7cc24e5b06c9ab950d9dd55fac517) | Nej – för påträngande |
| Åtgärdar teckensnittet i CSS-kodredigeraren | Ej rapporterat | [Incheckning 63cb42c](https://github.com/qgis/QGIS/commit/63cb42c298ef5ab732274bce205e49171b797ae4) | Inte kritiskt |
| Åtgärdar rendering av geometrigeneratoruttryck som returnerar geometrisamlingar | [#35356](https://github.com/qgis/QGIS/issues/35356) | [Incheckning be281c49](https://github.com/qgis/QGIS/commit/be281c49b7932a1d0d0e3cb4dce7af17f5b201a9) | Nej – för påträngande |
| [Bearbetning] Gör datum- och tidsindata och flera andra indata tillgängliga korrekt för uttryck i modeller | [#37219](https://github.com/qgis/QGIS/issues/37219) | [Incheckning 281356a](https://github.com/qgis/QGIS/commit/281356aa4e951db5cd2782b53a7261c7343c4ca7) | Ej tillämpligt |
| Åtgärdar alla utfasningsvarningar för Qt 5.14 | Ej rapporterat | [Incheckning 3717adc](https://github.com/qgis/QGIS/commit/3717adcef6315f4b9a0089bfc2393cede937b644) | Nej – för påträngande |
| [Symbologi] Se till att geometrigeneratorsymbolen bara renderas en gång för en flerdelad geometri, inte en gång per del | [#23730](https://github.com/qgis/QGIS/issues/23730) | [Incheckning d98fe9f](https://github.com/qgis/QGIS/commit/d98fe9f989f3b0677282acdf2ba99f4aa4fa08cc) | Nej – för påträngande |
| [Layout] Låt knappen ”Visa antal objekt” gälla alla markerade index | [#37194](https://github.com/qgis/QGIS/issues/37194) | [Incheckning 671cebc](https://github.com/qgis/QGIS/commit/671cebcf817e2b6fc17ce0307edf7fa377b665d3) | Nej – för påträngande |
| Åtgärdar att behållarinställningen ”Visa som gruppruta” försvinner när dialogrutan för lageregenskaper stängs | [#37205](https://github.com/qgis/QGIS/issues/37205) | [Incheckning 803f507](https://github.com/qgis/QGIS/commit/803f507d45f99534dbc03ab5300e6137da36cd59) | Ej tillämpligt |
| Använd ännu tydligare formuleringar för att avråda användare från att skapa anpassade projektioner med PROJ-strängar | [#37204](https://github.com/qgis/QGIS/issues/37204) | [Incheckning 7ec4968](https://github.com/qgis/QGIS/commit/7ec4968aa9dcb2107b00c1caaeb6ae575498bc3c) | Nej – ändra strängen |
| Använd termen ”markörer” konsekvent i widgeten för tyngdpunktsfyllning | [#37106](https://github.com/qgis/QGIS/issues/37106) | [Incheckning 2596b6b](https://github.com/qgis/QGIS/commit/2596b6be858a17533d1e16fca8ff8afc5d222564) | Nej – ändra strängen |
| Rättningar av numrerade listor i dox/PyQGIS API | Ej rapporterat | [Incheckning 74400c7](https://github.com/qgis/QGIS/commit/74400c7ff88d563dad74dad41860f9b603214973) | Nej |
| Åtgärdar korsreferenser i PyQGIS-dokumentationen | Ej rapporterat | [Incheckning 81a9db9](https://github.com/qgis/QGIS/commit/81a9db9f57706cba9b11e4372dd1bf50fcd7bc6a) | Nej |
| [Layouter] Åtgärdar att sorteringsordning tillsammans med objektfilter ger tomma attributtabeller | [#36341](https://github.com/qgis/QGIS/issues/36341) | [Incheckning 24897ab](https://github.com/qgis/QGIS/commit/24897ab86a7f11be196d8d705fa3307b05e0e53d) | Ej tillämpligt |
| Åtgärdar rendering av hänvisningslinjer till roterade etiketter | [#36681](https://github.com/qgis/QGIS/issues/36681) | [Incheckning 2bb4aad](https://github.com/qgis/QGIS/commit/2bb4aad8c9b7238bd6ff6dc9a90a28c8625e859e) | Ej tillämpligt |
| Åtgärdar hantering av GRASS-utdata i bearbetningsmodeller | [#36379](https://github.com/qgis/QGIS/issues/36379) | [Incheckning ef19911](https://github.com/qgis/QGIS/commit/ef19911f1132dc5720a4068f059a0322d7511e2b) |  |
| Åtgärdar att vektordatamängder felaktigt förenklas till rektanglar i vissa CRS-vyer | [#36898](https://github.com/qgis/QGIS/issues/36898) | [Incheckning 47fba10](https://github.com/qgis/QGIS/commit/47fba106dd9d057e6691dcca392efacbe31ad9ff) | Nej – för påträngande |
| Åtgärdar formatering av listposter i PyQGIS-dokumentationen | Ej rapporterat | [Incheckning 84ec481](https://github.com/qgis/QGIS/commit/84ec481aa8f3d3bb487272122414c765e77a2ea2) | Ej tillämpligt |
| [Bearbetning] Åtgärdar manuell inmatning av utbredningsvärden i widgeten | [#36787](https://github.com/qgis/QGIS/issues/36787) | [Incheckning ccc34c7](https://github.com/qgis/QGIS/commit/ccc34c76e714e5f6f87d2a329ca048896eb4c87f) | Ej tillämpligt |
| [Dekorationer] Använd korrekt ellipsoidisk längdberäkning för skalstocksdekorationens storlek | [#28407](https://github.com/qgis/QGIS/issues/28407) | [Incheckning af19cea](https://github.com/qgis/QGIS/commit/af19cea5acc90a6cc19d116dd35739059d0c5f83) | [PR 36718, incheckning a91309d](https://github.com/qgis/QGIS/pull/36718/commits/a91309ddbc0a430dc3bbcf48070bc565296ac551) |
| Åtgärdar insamling av geometritypen Triangle efter tessellering | [#36638](https://github.com/qgis/QGIS/issues/36638) | [Incheckning df46fba](https://github.com/qgis/QGIS/commit/df46fba33823415b8310c986795f8c51550a0fa6) | Nej – för påträngande |
| Åtgärdar att skrivning av geometritypen Triangle via QgsVectorFileWriter misslyckas | [#36638](https://github.com/qgis/QGIS/issues/36638) | [Incheckning e0c03f9](https://github.com/qgis/QGIS/commit/e0c03f9f0848490f358876ae5be6973961700bc9) | Nej – för påträngande |
| Åtgärdar försämrade tesselleringsresultat | [#37077](https://github.com/qgis/QGIS/issues/37077) | [Incheckning 61e7a5f](https://github.com/qgis/QGIS/commit/61e7a5fc90154bd4d35fea7d6cbd413ce61fa02e) | Ej tillämpligt |
| Åtgärdar att lagrets delmängdssträng ignoreras när OGR inte godtar ett kompilerat objektförfrågningsuttryck | [#37073](https://github.com/qgis/QGIS/issues/37073) | [Incheckning b5b4221](https://github.com/qgis/QGIS/commit/b5b42218af5cbfca82f3b0a4d5a521e3d330f550) | [PR 36718, incheckning f486cf6](https://github.com/qgis/QGIS/pull/36718/commits/f486cf6e6dadb2d0690f167620c90f4efddb3c4a) |
| [Teckenförklaringar] Åtgärdar felaktig rendering av datadefinierade teckenförklaringar i layoutdesignern | [#36765](https://github.com/qgis/QGIS/issues/36765) | [Incheckning 8d00ae8](https://github.com/qgis/QGIS/commit/8d00ae8638a09cb9a4c9ecd5d1fec3b352050cdd) | Nej – för påträngande |
| Undvik vissa varningar vid start av QGIS | Ej rapporterat | [Incheckning 013f682](https://github.com/qgis/QGIS/commit/013f682bd3c6addd163a78d3776c578ae37377c6) | Ej tillämpligt |
| Placera 3D-fliken på rätt plats i vektoregenskaperna | [#35010](https://github.com/qgis/QGIS/issues/35010) | [Incheckning ce9f5194](https://github.com/qgis/QGIS/commit/ce9f519468d46bb6fe6dd0bc68efd7d58129be68) | Ej tillämpligt |
| Åtgärdar att 3D-fliken inte aktiveras när vektorlagrets egenskaper öppnas igen | [#35011](https://github.com/qgis/QGIS/issues/35011) | [Incheckning 3c0ecbf](https://github.com/qgis/QGIS/commit/3c0ecbfd79e1924cd01143324cdc26fe4a68f748) | Ej tillämpligt |
| [Etikettering] Åtgärdar felaktig etikettplacering efter flytt av en ”oplacerad” etikett | Ej rapporterat | [Incheckning cbfb7f4](https://github.com/qgis/QGIS/commit/cbfb7f4ce25e10aab5f7b8cee147afb801042704) | [PR 36718, incheckning 9189dec](https://github.com/qgis/QGIS/pull/36718/commits/9189dec7633b2eb6a1075bb35c2f90f6b90ba63a) |
| Blockera inte skapande av nya GeoPackage i dialogrutan Spara vektor som | Ej rapporterat | [Incheckning 8ccd127](https://github.com/qgis/QGIS/commit/8ccd127f4d8bf66fb04b6484147ed116acf66d91) | Ej tillämpligt |
| [Webbläsare] Förfina metoden refreshConnections så att den inte utlöser en fullständig uppdatering av ALLT webbläsarinnehåll | [#37007](https://github.com/qgis/QGIS/issues/37007) | [Incheckning a9d6b04](https://github.com/qgis/QGIS/commit/a9d6b04f776b80acd1a97f48c7ed10e3599618b6) | Nej – för påträngande |
| [3D] Vid visning av kanter beaktades inte datadefinierad polygonhöjd | Ej rapporterat | [Incheckning e516231](https://github.com/qgis/QGIS/commit/e516231bb2854405ea78a0cec40ad96295e9f8c6) | Ej tillämpligt |
| Rättningar för etiketteringsläget ”Visa alla” | Ej rapporterat | [Incheckning 2b91bd0](https://github.com/qgis/QGIS/commit/2b91bd0cafff66f14ceb49b104bf2f2cc6ae714d) | Ej tillämpligt |
| [3D] Åtgärdar att inga objekt visas efter omprojektion | [#34824](https://github.com/qgis/QGIS/issues/34824) | [Incheckning 62bd026](https://github.com/qgis/QGIS/commit/62bd0267439a65f94a5cd9cb886bbb4e4780cdf0) | Ej tillämpligt |
| [Bearbetning] Lägg till en metadatainställning för filmålsparametrar så att frågan om att skriva över filer kan undvikas | [#37011](https://github.com/qgis/QGIS/issues/37011) | [Incheckning e81af2c](https://github.com/qgis/QGIS/commit/e81af2c9e10dc2a2e220c815cb9e531f7dba838d) | Ej tillämpligt |
| Undvik oönskad kantutjämning vid rendering av vissa objekt, till exempel kartetiketter | [#36964](https://github.com/qgis/QGIS/issues/36964) | [Incheckning bab83844](https://github.com/qgis/QGIS/commit/bab838444cb55fc479d2f3dfa3b19d8ce80e73af) | Nej – för påträngande |
| Säkerställ att fält som behövs för markörsymbolers bakgrunder i etiketter hämtas vid rendering | [#36944](https://github.com/qgis/QGIS/issues/36944) | [Incheckning 8fb8e45](https://github.com/qgis/QGIS/commit/8fb8e45d516611f09bf28e3832c3c6214f16c4a2) | Nej – för påträngande |
| Knapparna ”Zooma” och ”Blinka” för objekt har ingen effekt när filtreringsläget öppnas i attributformuläret | [#34506](https://github.com/qgis/QGIS/issues/34506) | [Incheckning 6b2795](https://github.com/qgis/QGIS/commit/6b27958948db2c88ae72b0b9ff99fc8aa8522bf2) | Ej tillämpligt |
| Undvik skadade projektminiatyrer under vissa omständigheter | Ej rapporterat | [Incheckning f404e6e](https://github.com/qgis/QGIS/commit/f404e6e162df954ffb200d550b6c32375b7270c1) | Ej tillämpligt |
| Fokusera automatiskt sökrutan när dialogrutan ”Lägg till lager i teckenförklaringen” öppnas | [#36905](https://github.com/qgis/QGIS/issues/36905) | [Incheckning 019e494](https://github.com/qgis/QGIS/commit/019e494f1d61851ea192900a2cc9cce460d1ea73) | Inte kritiskt |
| [Bearbetning] Ange rätt utdatalagertyp för algoritmen Punkt till lager | [#36941](https://github.com/qgis/QGIS/issues/36941) | [Incheckning 7ee85cd](https://github.com/qgis/QGIS/commit/7ee85cd93cb5e0b623feaad2ef1ce9ea8f654bac) | Ej tillämpligt |
| Begränsa Ctrl+C för kopiering av objekt till kartduken och för Python-konsolen till konsolwidgeten | [#27035](https://github.com/qgis/QGIS/issues/27035) (och många andra också) | [Incheckning 873716c](https://github.com/qgis/QGIS/commit/873716c6fa17298868060a6517205ad7bea78a72) | Nej – för påträngande |
| Kom ihåg layoutdesignerns fönsterpositioner | [#36907](https://github.com/qgis/QGIS/issues/36907) | [Incheckning 97d31d0](https://github.com/qgis/QGIS/commit/97d31d025fe2264afadcf6afcb3eb6ebcfe9e91d) | Inte kritiskt |
| Åtgärdar krasch vid alltför kraftig inzoomning på etiketter | [#36346](https://github.com/qgis/QGIS/issues/36346) | [Incheckning 3aa5e56](https://github.com/qgis/QGIS/commit/3aa5e56d3c3dbb61f2a28c4874593aa401957ed3) | [Incheckning a22635b](https://github.com/qgis/QGIS/commit/a22635bb64ae6d2a46715bd1208463e22b6080ae) |
| [Bearbetning] Tillåt att ett överordnat lager anges för indata med fältmappning i modeller | [#26493](https://github.com/qgis/QGIS/issues/26493) | [Incheckning b8d4a39](https://github.com/qgis/QGIS/commit/b8d4a39b58465f93f45ed886e77411c194f44132) | Nej – för påträngande |
| Åtgärdar placeringen av menypilen för ”Rensa alla” i meddelandefältet på skärmar med hög bildpunktstäthet | Ej rapporterat | [Incheckning 8a9975b](https://github.com/qgis/QGIS/commit/8a9975b4ff6b7a8a79bef05230db28754500fa40) | Inte kritiskt |
| Uppdatera alltid insticksmodulförråd när användaren begär det manuellt | [#34351](https://github.com/qgis/QGIS/issues/34351) | [Incheckning 98603b7](https://github.com/qgis/QGIS/commit/98603b78660e05334c7b34ea3722533164f9553b) | [PR 36718, incheckning 0fcf6dc](https://github.com/qgis/QGIS/pull/36718/commits/0fcf6dc08289fb549c9bace24a70ed4a50bdd959) |
| [3D] Gör leverantören för 3D-algoritmer tillgänglig i Python | [#36661](https://github.com/qgis/QGIS/issues/36661) | [Incheckning 1f835df](https://github.com/qgis/QGIS/commit/1f835dfa9af51204ea1182df7bf722d84b223645) | Nej – för påträngande |
| [Symbologi] Tvinga inte fram rasterutdata vid export av punktmönsterfyllningar | [#16100](https://github.com/qgis/QGIS/issues/16100) | [Incheckning 23396b7c](https://github.com/qgis/QGIS/commit/23396b7c864d00fc164db8c80d704a1ffc430ac1) | Nej – för påträngande |
| [Layouter] Uppdatera inte kartduken flera gånger vid atlasexport | [#30144](https://github.com/qgis/QGIS/issues/30144) | [Incheckning 57519e9](https://github.com/qgis/QGIS/commit/57519e9faa95fbfe6196134d9128caee48cb4b84) | Inte kritiskt |
| [Bearbetning] Åtgärdar dubbel utvärdering av utdataparametern för warp | [#30095](https://github.com/qgis/QGIS/issues/30095) | [Incheckning adeca2f](https://github.com/qgis/QGIS/commit/adeca2f586203913ae3702531b32579ed4c14344) |  |
| Åtgärdar felaktigt varningsmeddelande när atlasförhandsvisningen stängs av | Ej rapporterat | [Incheckning 3b0af960](https://github.com/qgis/QGIS/commit/3b0af960dd90af15cbe32e2fd7642408031e70f5) | Ej tillämpligt |
| Påskyndar åtgärder i meddelandefältet när många meddelanden visas | [#29698](https://github.com/qgis/QGIS/issues/29698) | [Incheckning 5dd29f0](https://github.com/qgis/QGIS/commit/5dd29f065e57fde532a21ae1bc9311aef9378455) | Nej – för påträngande |
| Åtgärdar felaktig beräkning av minsta orienterade begränsningsruta i vissa fall | [#36632](https://github.com/qgis/QGIS/issues/36632) | [Incheckning 97d0988](https://github.com/qgis/QGIS/commit/97d098884a7889346739d61bd9048e9dcf942d11) | [PR 36718, incheckning 68c6a0e](https://github.com/qgis/QGIS/pull/36718/commits/68c6a0e31dc58fa23621e872739df9efded6e6b7) |
| Säkerställ att symbolens opacitet alltid ignoreras för markeringar | [#27859](https://github.com/qgis/QGIS/issues/27859) | [Incheckning 4de6a53](https://github.com/qgis/QGIS/commit/4de6a53235a6f7bd657c60d4f4d7160ed371d9df) | [PR 36718, incheckning 99eb710](https://github.com/qgis/QGIS/pull/36718/commits/99eb710f89be0c6adc9acfdd888e366e6f2b796f) |
| Åtgärdar slumpmässig sorteringsordning för symboler i dialogrutan Exportera symboler | [#20572](https://github.com/qgis/QGIS/issues/20572) | [Incheckning 987310f](https://github.com/qgis/QGIS/commit/987310fe90de2b21deb5c2564eb051e1d72548b2) | [PR 36718, incheckning bfa6058](https://github.com/qgis/QGIS/pull/36718/commits/bfa60586e10735a6b670cd349dd8b9efd2ab2762) |
| Tillåt att viktfältet för värmekartan töms | [#20256](https://github.com/qgis/QGIS/issues/20256) | [Incheckning 3961fa2](https://github.com/qgis/QGIS/commit/3961fa26f53e411c5c83b50e006df739ebda4c3e) | [PR 36718, incheckning d2600d6](https://github.com/qgis/QGIS/pull/36718/commits/d2600d6d2cb765cb0641347ac342a74f663e4ba5) |
| Markera SAGA-algoritmen ”Sammanfoga lager” som behäftad med kända problem | [#36375](https://github.com/qgis/QGIS/issues/36375) | [Incheckning f676c821](https://github.com/qgis/QGIS/commit/f676c821d9d9ff2d6e509d881ba2ea1853a34051) | Ej tillämpligt |
| Kringgå ett märkligt problem i Qt där en målare med en halvgenomskinlig pensel utan heldraget mönster felaktigt tillämpar penselns opacitet på pennan vid export till skrivarenheter | [#36580](https://github.com/qgis/QGIS/issues/36580) | [Incheckning 38c8218](https://github.com/qgis/QGIS/commit/38c82187a65d8b4833f2c633a69a4d937a8725eb) | [PR 36718, incheckning a562b67](https://github.com/qgis/QGIS/pull/36718/commits/a562b678438d26c1f80486fdfff422d70c8c6329) |
| Förbättra meddelandet och användarupplevelsen för insticksmodulernas bevakare | Ej rapporterat | [Incheckning 150b373](https://github.com/qgis/QGIS/commit/150b373c7ae61c0548ab0803f9b30a36b15e7ab4) | Nej – för påträngande |
| [Layouter] Varna vid atlasförhandsvisning när ett objekt saknar geometri och en eller flera kartor styrs av atlasobjektet | [#36556](https://github.com/qgis/QGIS/issues/36556) | [Incheckning 6ce84d2](https://github.com/qgis/QGIS/commit/6ce84d2c347f49c9aae0c1953e2b2529228db430) | Nej – för påträngande |
| Undvik PROJ-varningar om att objektet inte är en sammansatt operation | Ej rapporterat | [Incheckning 6baa209](https://github.com/qgis/QGIS/commit/6baa209285f452e5996537b1b0f1b5d924d5c59b) |  |
| Åtgärdar att minneslager förlorar sin CRS-definition om den saknar associerad auktoritet | [#36241](https://github.com/qgis/QGIS/issues/36241) | [Incheckning e23a49a](https://github.com/qgis/QGIS/commit/e23a49a6b858cad9373c3bfb9ad66525622ce9ee) | [PR 36718, incheckning c9350eb](https://github.com/qgis/QGIS/pull/36718/commits/c9350eb7439a29ac8ff3734cd7866f2403e3646e) |
| Implementera identifiering av spatialt index för OGR-leverantören | [#30530](https://github.com/qgis/QGIS/issues/30530) | [Incheckning f20801a](https://github.com/qgis/QGIS/commit/f20801a8bb3f23576e5e0d2abc6d3229e5044200) | [PR 36718, incheckning 536906e](https://github.com/qgis/QGIS/pull/36718/commits/536906ec6375b70d88767e58a08550369a25d1a0) |
| Åtgärdar felaktig dialogrutetitel för rasterlageregenskaper | [#35510](https://github.com/qgis/QGIS/issues/35510) | [Incheckning 2099261](https://github.com/qgis/QGIS/commit/2099261230f82c5cd4439538e38754947c8f6bd6) | [PR 36718, incheckning e809f48](https://github.com/qgis/QGIS/pull/36718/commits/e809f48cb9aaf03dfe8671c2d885f99b4a91922b) |
| Försök inte identifiera CRS som skapats enbart för ellipsoiddefinitioner | Ej rapporterat | [Incheckning 15b318b](https://github.com/qgis/QGIS/commit/15b318b50de9131ed1dd6bbf73ae5eb7572579a7) | Nej – för påträngande |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Funktionen utvecklades av [Nyall Dawson](https://north-road.com/)
### Funktion: Felrättningar av Denis Rouzaud
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för bakåtportering till 3.10 (GitHub) |
| --- | --- | --- | --- |
| Tillåt sortering av attributtabellen efter fält som inte visas i tabellen | [#25671](https://github.com/qgis/QGIS/issues/25671) | [PR #36236](https://github.com/qgis/QGIS/pull/36236) | Ej tillämpligt |
| Åtgärda lagerträdets beroenden mellan symbolvisningen och huvudlagret | Ej rapporterat | [PR #37000](https://github.com/qgis/QGIS/pull/37000) | Ej tillämpligt |
| Åtgärda uttrycksredigeraren: Syntaxkontrollen misslyckas om tabellen är tom | [#37100](https://github.com/qgis/QGIS/issues/37100) | [PR #37137](https://github.com/qgis/QGIS/pull/37137) | Ej tillämpligt |
| Åtgärda inställning av objekt i uttryckets förhandsvisningswidget | [#37214](https://github.com/qgis/QGIS/issues/37214) | [PR #37221](https://github.com/qgis/QGIS/pull/37221) | Ej tillämpligt |
| Programmet låser sig när attributtabellen för ett WFS-lager visas | [#37224](https://github.com/qgis/QGIS/issues/37224) | Inte åtgärdat ännu | Ej tillämpligt |
| Uppslag i tabeller med fler än 100 poster visar fel värde i formulärdelar med relationsreferens | [#37266](https://github.com/qgis/QGIS/issues/37266) | [PR #37280](https://github.com/qgis/QGIS/pull/37280) | [PR #37286](https://github.com/qgis/QGIS/pull/37286) |

Funktionen finansierades av [QGIS.ORG (genom donationer och stödmedlemskap)](https://www.qgis.org/)

Den här funktionen utvecklades av [Denis Rouzaud](https://www.opengis.ch/)
### Funktion: Felrättningar av Audun Ellertsen
| Felrubrik | URL till issues.qgis.org (om rapporterat) | URL till incheckning (GitHub) | Incheckning för bakåtportering till 3.10 (GitHub) |
| --- | --- | --- | --- |
| Stöd i SpatiaLite för import av lager med binära fält | [#36705](https://github.com/qgis/QGIS/issues/36705) | [PR #36744](https://github.com/qgis/QGIS/pull/36744) | Ej tillämpligt |
| Stöd i PostGIS för import av lager med binära fält | [#36705](https://github.com/qgis/QGIS/issues/36705) | [PR #36708](https://github.com/qgis/QGIS/pull/36708) | [PR #36720](https://github.com/qgis/QGIS/pull/36720) |

Den här funktionen finansierades av [Kongsberg Digital](https://www.kongsberg.com/digital/)

Den här funktionen utvecklades av [Audun Ellertsen](https://github.com/audun/)

{{<content-end >}}
