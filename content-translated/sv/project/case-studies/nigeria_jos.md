---
HasBanner: false
archived: true
date: 2011-12-31
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/nigeria_jos1.jpg
title: Kartläggning av livsmiljöer och fågelfauna i Amurum Forest Reserve i Nigeria
  med QGIS
type: case-study

---
{{<content-start >}}
# Kartläggning av livsmiljöer och fågelfauna i Amurum Forest Reserve i Nigeria med QGIS
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>31 december 2011</span>
</p>

Skogsreservatet Amurum ligger nära staden Jos i delstaten Plateau i Nigeria. Det inrättades tillsammans med A.P. Leventis Ornithological Research Institute (APLORI) för naturvård, utbildning och forskning. APLORI finns vid zoologiska institutionen vid University of Jos. Varje år får omkring åtta motiverade studenter från hela Nigeria utbildning i bevarandebiologi, statistik med R och sedan 2011 även GIS. Under två veckor i december 2011 studerade vi grundläggande GIS-begrepp och tillämpade dem i QGIS för olika naturvårdsändamål.

<figure>
<img src="../images/nigeria_jos1.jpg" class="align-right" alt="nigeria_jos1.jpg" />
<figcaption>Utbildningsgruppen</figcaption>
</figure>


## Kartläggning av höjd, terrängskuggning, lutning och livsmiljöer
1) Kartläggning av höjd och fältkontroll: Vi hämtade kostnadsfria höjddata från NASA:s Shuttle Radar Topographic Mission (SRTM) för området kring Amurum. Information om den globala höjddatabasen finns här: <http://www.cgiar-csi.org/data/elevation/item/45-srtm-90m-digital-elevation-database-v41>.
2) Med GdalTools slogs de ursprungliga dataseten samman och ett mindre område kring reservatet klipptes ut för att hålla rasterfilerna små. Med GPS mätte vi höjden på flera platser i reservatet.
3) Höjderna i SRTM-datamängden stämde överlag väl med GPS-mätningarna. Med terrängmodellerna i GdalTools beräknades terrängskuggning och lutning för området. Dessa variabler är ekologiskt viktiga eftersom de har stark koppling till typen av livsmiljö.

<figure>
<img src="../images/nigeria_jos2.jpg" class="align-right" alt="nigeria_jos2.jpg" />
<figcaption>Skärmbild från QGIS</figcaption>
</figure>


4) För att få en mer lättläst karta interpolerade vi den ursprungliga, utklippta höjdkartan till högre upplösning. Vi använde skevningsverktyget i GdalTools. Med verktyget för höjdkurvor fick vi jämna kurvor.
5) Reservatsgränsens koordinater samlades in genom att gå längs gränsen med GPS. Brytpunkter och spår från GPS-enheten importerades enkelt med GPS-verktygen och användes för att skapa en polygon i en shape-fil. Stigarna inne i reservatet kartlades på liknande sätt.
6) Vi kunde snabbt och noggrant skapa en karta över Amurums livsmiljöer med en satellitbild från Google som vi lade till i arbetsytan med OpenLayers-insticksmodulen. Reservatet har tre tydliga livsmiljöer, savann, galleriskog och klipphällar. Med satellitbilden som underlag ritade vi polygoner runt de tre miljöerna i redigeraren. Genom att ställa in fästningen rätt kunde vi undvika överlappande polygoner.

## Kartläggning av fåglars utbredning och mångfald
Kartorna över livsmiljöer användes för att generera slumpmässiga platser. Antalet platser för varje typ av livsmiljö anpassades till dess yta (stratifiering).

<figure>
<img src="../images/nigeria_jos3.jpg" class="align-right" alt="nigeria_jos3.jpg" />
<figcaption>Utbildningsgruppen</figcaption>
</figure>

För detta använde vi verktyget för slumpmässiga punkter i fTools. Fyra studentgrupper med två personer i varje besökte samtliga platser under två förmiddagar. Totalt besöktes 38 slumpmässiga platser utspridda i reservatet. Observationerna fördes in i ett kalkylblad och analyserades med R. Vi beräknade också Shannon–Wieners diversitetsindex i R. När platsfilen hade slagits samman med observationerna exporterades den som CSV och lästes in i QGIS med verktyget ”Lägg till avgränsat textlager”. Utifrån lagren skapades en karta som visar några av Amurumreservatets viktigaste landskapselement och fåglarnas mångfald.
## Slutsats
Kursen blev en stor framgång. Vi var en grupp studenter utan tidigare GIS-erfarenhet och uppskattade verkligen att arbeta med QGIS. På bara två veckor kunde vi ta fram en mycket användbar karta över reservatet. Bland annat fastställdes livsmiljöernas utbredning, vilket möjliggör stratifiering och bättre uppskattningar av olika organismers förekomst. Nu kan vi bedriva bättre ekologisk forskning med QGIS som plattform med öppen källkod.

<figure>
<img src="../images/nigeria_jos4.png" class="align-right" alt="nigeria_jos4.png" />
<figcaption>QGIS-karta: mångfalden i Amurums skogsreservat</figcaption>
</figure>


## Författare
Abengowe Elmond Chiadikaobi, Adeyanju Temidayo Esther, Akiemen Nerioya, Albert Malangale Tauje, Azi Abok Joel, Echude Daniel, Eelke Folmer, Nwaogu Chima Josiah, Onoja Joseph Daniel, Yadok Biplang Godwill

{{<content-end >}}
