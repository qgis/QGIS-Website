---
HasBanner: false
archived: true
date: 2012-01-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/malaysia_kuala1.png
title: QGIS vid det federala departementet för stads- och landsbygdsplanering på Malackahalvön
type: case-study

---
{{<content-start >}}
# QGIS vid det federala departementet för stads- och landsbygdsplanering på Malackahalvön
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 januari 2012</span>
</p>

## Introduktion
Den federala avdelningen för stads- och landsbygdsplanering i Malackahalvön (JPBD) är en myndighet som ger råd i planeringsfrågor. Dess ansvarsområde omfattar bara Malackahalvön eftersom Sabah och Sarawak i östra Malaysia har egna planeringsmyndigheter. Stads- och landsbygdsplanering är ett delat ansvarsområde enligt den federala lagstiftningen. På federal nivå ger JPBD därför råd till bostads- och kommunministern, som avdelningen sorterar under, och till det nationella fysiska planeringsrådet, som leds av premiärministern. På delstatsnivå ger delstatsdirektören råd till planeringskommittén under delstatsministern. Lokalt medverkar JPBD i arbetet med obligatoriska utvecklingsplaner och ger råd till planeringsmyndigheterna. Vid huvudkontoret utarbetar avdelningen för nationell fysisk planering den nationella planen, medan fyra regionala projektkontor hjälper till med delstaternas strukturplaner, distriktens lokala planer och planer för särskilda områden. Eftersom myndigheterna traditionellt har bildats utifrån sina specialområden är JPBD ansvarig för information om markanvändning.
## Projektet
JPBD introducerade först QGIS för Malaysias gemenskap för öppen källkod som ett alternativ till proprietära GIS för offentliga myndigheter, vid Malaysian Government Open Source Conference (MyGOSSCON) 2009 och för GIS-gemenskapen vid den fjärde nationella GIS-konferensen och utställningen (NGIS) 2010. JPBD hade traditionellt använt proprietära GIS. QGIS blev därför en ögonöppnare, både som programvara med öppen källkod och som GIS. Filosofin kring öppen källkod var främmande, och QGIS kändes ovant och osäkert. Idén fick föga internt stöd och mötte 2010 motstånd från såväl ledningen som stödpersonalen.

<figure>
<img src="../images/malaysia_kuala1.png" class="align-right" alt="malaysia_kuala1.png" />
<figcaption>MyGOSSCON 2009</figcaption>
</figure>


Samtidigt efterfrågade andra fackmyndigheter tekniska föredrag om QGIS, som JPBD höll för ministeriet för offentliga arbeten och avdelningen för bevattning och dränering. JPBD främjade också QGIS genom artiklar i nyhetsbrevet från Open Source Competency Centre (OSCC) vid premiärministerns departement, i lantmäteriavdelningens GIS-bulletin och i naturresursministeriets geospatiala bulletin för offentlig sektor. Under tiden undersökte JPBD möjligheten att utveckla en lutningsanalysmodul för QGIS på Windows och Ubuntu.

Studien belyste för- och nackdelarna med att anpassa en modul och ledningens stora engagemang som krävs för ett varaktigt införande. År 2011 började JPBD undersöka QGIS vidare som analysverktyg snarare än enbart kartverktyg för att hitta outnyttjade moduler och nya arbetssätt.

Departementet började till slut främja paketet QGIS–GRASS i stället för enbart QGIS. Det visade sig särskilt användbart för stadsplanering, exempelvis för att rätta topologifel och övervinna begränsningar i standardindata. Det var bara början.

<figure>
<img src="../images/malaysia_kuala2.png" class="align-right" alt="malaysia_kuala2.png" />
<figcaption>Det norra projektkontoret får QGIS-utbildning</figcaption>
</figure>


För att samla och dela erfarenheter av QGIS i stadsplanering, som också kan användas inom andra områden med rumslig analys, startade författaren den inofficiella bloggen ”QGIS MALAYSIA” på <http://www.qgismalaysia.blogspot.com>. Syftet var att skapa en QGIS-gemenskap i Malaysia. Externa myndigheter verkade mer intresserade av QGIS än JPBD självt. På deras begäran utbildade JPBD brand- och säkerhetsavdelningen samt utbildningsministeriet, som senare bestämde sig för att använda QGIS som sitt huvudsakliga GIS-verktyg.

När JPBD:s forsknings- och utvecklingsavdelning fick höra detta tog den initiativ till en QGIS-utbildning där 12 personer deltog. Ryktet spreds, till både glädje och ibland förtret, att QGIS var lättanvänt, jämförbart med proprietära GIS för kartläggning och kunde mäta sig med dem när GRASS-moduler användes.

Intresset för QGIS växte och 2012 genomförde avdelningen för nationell markanvändningsinformation en omfattande utbildningsinsats vid de fyra projektkontoren med stöd av samtliga kontorschefer. Där fanns flest GIS-användare. Vid slutet av 2012 väntades minst 320 anställda vid JPBD använda QGIS, omkring 90 % av departementets GIS-användare.

Även delstaternas planeringsavdelningar, bland annat Perak, har efterfrågat QGIS-utbildning. Intresset är stort också i fattigare delstater som Perlis och Kelantan. Om utvecklingen fortsätter kan QGIS bli dominerande inom delstaternas planering och nå lokala planeringsmyndigheter, varav många har begränsade resurser. JPBD undersöker samtidigt möjligheten att använda QGIS, PostgreSQL och PostGIS i varje planeringskontors klient- och geodatabaslösning som grund för det integrerade markanvändningsnätverket iPLAN.
## Resultat av att använda QGIS
- Med antagandet att varje proprietär GIS-licens kostar 10 000 ringgit kan 320 QGIS-installationer spara den federala regeringen 3 200 000 ringgit.
- Användningen av piratkopierad GIS-programvara av GIS-programvara upphör helt och förtroendet för fri programvara med öppen källkod i allmänhet, och GIS med öppen källkod i synnerhet, ökar;
- QGIS-utbildningen har blivit enklare att hantera. Det innebär att personal, avdelningar, myndigheter och lokala planeringsmyndigheter som använder QGIS lättare kan lära av varandra eftersom de använder samma GIS.
- QGIS samverkar väl med den geodatabas i PostgreSQL/PostGIS som departementet planerar att använda som grund för markanvändningsdata på hela Malackahalvön.
- Kontroll av data och rättning av topologifel går snabbare.
- Användarna blir modigare och börjar söka kompletterande information i Google Maps och andra internetkällor.
- QGIS användarvänlighet uppmuntrar användarna att utforska de många tillgängliga insticksmodulerna för att underlätta arbetet.
- Ett komplext verktyg som GIS blir en tillgång snarare än ett hinder.

## Författare
<figure>
<img src="../images/malaysia_kualaaut.jpg" class="align-left" height="200" alt="malaysia_kualaaut.jpg" />
<figcaption>Abbas Abdul Wahab</figcaption>
</figure>

Artikeln skrevs i januari 2012 av Abbas Abdul Wahab. Han utbildade sig till stadsplanerare vid Gloucestershire College of Arts & Design i Storbritannien 1980 och tog en masterexamen i GIS och geomatisk teknik vid Putra University Malaysia 2002. Han leder enheten för nationell markanvändningsinformation vid den federala avdelningen för stads- och landsbygdsplanering i västra Malaysia.

{{<content-end >}}
