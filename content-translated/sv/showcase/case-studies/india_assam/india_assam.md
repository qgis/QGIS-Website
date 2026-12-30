---
draft: 'true'

---
# QGIS för övervakning av tigrar med kamerafällor i Nameri Tiger Reserve, Sonitpur, Assam, Indien
Nameri Tiger Reserve (NTR) är ett av Assams tre tigerreservat och ligger i norra delen av distriktet Sonitpur vid foten av östra Himalaya. Reservatet omfattar 344 kvadratkilometer och har en rik mångfald av växter och djur. Kärnområdet, som utgör Nameri nationalpark, avgränsas av floden Jia-Bhoreli i väster och Bor-Dikorai i öster. Norr om Nameri ligger Pakke Tiger Reserve i Arunachal Pradesh.

![](./images/india_assam1.png){.align-right}

Bland de arter som är viktiga för naturvården i landskapet finns bengalisk tiger, asiatisk elefant, gaur, leopard, trädleopard, dhole, sambarhjort, muntjaker, svinhjort och vildsvin samt flera andra arter. Fler än 370 fågelarter har hittills identifierats i NTR. Reservatet förvaltas av Assams skogsmyndighet.
## QGIS för utformning av en studie med kamerafällor
Från och med 2011 kräver Indiens National Tiger Conservation Authority (NTCA) att alla landets tigerreservat övervakar tigrar med kamerafällor. Enligt det nya protokollet installeras 25 kamerapar per 100 km² tigerreservat och provtagningsperioden är 40–60 dagar. Det nya övervakningsprotokollet bygger i hög grad på GIS.

![Bild av en hane av tiger som fångats på bild av en kamerafälla](./images/india_assam2.png){.align-right}

Under 2012–2013 införde vi det nya övervakningsprotokollet i NTR med hjälp av QGIS. Först digitaliserade vi reservatets gräns i QGIS och sparade den som en polygon. Gränspolygonen exporterades till GPS för navigering under fältundersökningarna. Vi gjorde en omfattande inventering av tecken på tigerförekomst, såsom tassavtryck, rivmärken och spillning. GPS-koordinater för tecknen och lämpliga platser för kamerafällor registrerades. Efter undersökningen överfördes uppgifterna till QGIS med GPS-verktygen för vidare bearbetning och slutligt val av platser för kamerafällorna. En shapefil med tecken på tigerförekomst och möjliga kameraplatser skapades.

![Fördelning av kamerafällor per block och tilldelning till olika skogsläger med hjälp av Voronoi-polygoner och avstånd till nav.](./images/india_assam3.png)

Därefter skapade vi ett rutnätslager med rutor på 4 kvadratkilometer med mmqgis-insticksmodulen. Shape-filen med spårinventeringen lades ovanpå rutnätet för att visa kamerafällornas fördelning i NTR. Avståndsmatrisen bland vektoranalysverktygen var till stor hjälp för att bestämma avstånden mellan kamerorna. Platser med mindre än 1,8 kilometers avstånd till en annan kamera togs bort för att följa protokollet. Eftersom kamerorna inte räckte för hela reservatet samtidigt delade vi in det i två block på vardera 100 kvadratkilometer. Blockens gränser digitaliserades och sparades i separata shape-filer. Med RGB-kompositionsmodulen skapade vi en falskfärgsbild av reservatet och lade spårlagret ovanpå för att bedöma vilka livsmiljöer tigrarna använde. Fältpersonalen behöver kontrollera kamerafällorna ofta under studien. För att planera logistiken använde vi verktyget för Voronoipolygoner bland geometriverktygen och avstånd till nav i mmqgis. Kamerornas geografiska koordinater behövs för att uppskatta tigertätheten och modellera andra arters förekomst. Koordinaterna skapades enkelt från kamerornas shape-filer med vektorverktygets ”Exportera/lägg till geometrikolumner”.

![Undersökningsrutor med förekomst av tiger](./images/india_assam4.png){.align-right}
## Slutsats
För första gången i detta lilla tigerreservats historia i nordöstra Indien kunde tigrar övervakas med kamerafällor, främst tack vare QGIS. Resultaten tyder på att 8–15 tigrar finns i landskapet. Flera svårupptäckta arter dokumenterades också på bild. Utöver tigerövervakningen använder vi QGIS för att planera skötsel av livsmiljöer, se över patrullscheman och skapa besökskartor. Det lättanvända gränssnittet, de många funktionerna, den utförliga dokumentationen, stödet på nätet och principen om fri programvara och öppen källkod gjorde att vi valde QGIS framför annan proprietär programvara. Vi tror att QGIS kan ge personer och institutioner som bevarar hotade djur i utvecklingsländer tillgång till GIS-teknik till mycket låg eller ingen kostnad.
## Författare
![Rajendra Garawad](./images/india_assamaut.png){.align-left height="200px"}

Artikeln skrevs av Rajendra G. Garawad i mars 2013. Han är fältdirektör för Nameri Tiger Reserve i Assam, Indien. Han har masterexamina i skogsvetenskap samt naturvård och markförvaltning.
