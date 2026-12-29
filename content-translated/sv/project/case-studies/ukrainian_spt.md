---
HasBanner: false
archived: true
date: 2022-12-31
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/ukraine_spt1.png
title: Ukrainskt öppet initiativ för att skapa verktyg för fysisk planering i QGIS-miljön
type: case-study

---
{{<content-start >}}
# Ukrainskt öppet initiativ för att skapa verktyg för fysisk planering i QGIS-miljön
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>31 december 2022</span>
</p>

## Introduktion
Julie’s Data grundades 2018 och är en ukrainsk konsultbyrå som tillhandahåller lösningar med öppen källkod för bred offentlig användning. Vi arbetar främst med strategiska miljöbedömningar i GIS, stadsplanering, att skapa och hålla QGIS-kurser samt att driva det projekt med bidrag från allmänheten som beskrivs nedan.

Under de senaste åren har Julie’s Data arbetat med lokalsamhällen och utformat ett sätt att lösa vissa problem inom den offentliga förvaltningen som beror på bristen på moderna verktyg för geodatahantering. Ett sådant problem är bristen på högkvalitativa, tillgängliga och rättsligt giltiga lokala geodata från fastighetsregistren. Sådana data gör det möjligt för samhällena att synas på den globala investeringskartan och konkurrera på lika villkor med sina förslag till hållbar utveckling.

I februari 2022, två dagar före Rysslands fullskaliga angrepp, antog Ukrainas regering ett dekret som fastställde den obligatoriska strukturen för databaser för fysisk planering, den främsta källan för att fylla och driva fastighetsregistren.

I linje med sin syn på öppen källkod startade Julie’s Data (<https://juliesdata.com/>) i början av juni ett initiativ med bidrag från allmänheten för att genomföra den beskrivna strukturen med verktyg med öppen källkod. Alla bjöds in att bidra till utvecklingen av GIS-baserade verktyg för fysisk planering med QGIS.
## Verktyg för fysisk planering blir verklighet
Initiativet fick stort gensvar från allmänheten. Över 100 personer från olika delar av Ukraina ville delta, bland annat från regionerna Cherson, Zaporizjzja, Charkiv, Tjernihiv, Kyiv, Lviv, Ivano-Frankivsk, Poltava och Vinnytsia.

Resultatet blev en grupp med 62 deltagare med olika specialområden, däribland arkitekter, geodeter, lantmätare, kartografer, GIS-specialister, ekologer, forskare och företrädare för lokala myndigheter. Målet var att skapa högkvalitativa verktyg för fysisk planering (SPT) utifrån den godkända geodatabasstrukturen. Då kan alla intresserade använda dem fritt och utan onödiga driftskostnader inom professionell stadsplanering, forskning, utbildning eller samhällsverksamhet. Därför beslöt gruppen att publicera kommande SPT under licensen CC BY-SA.

QGIS valdes för att utveckla verktygen eftersom det uppfyller deltagarnas två viktigaste krav. Varje deltagare skulle kunna medverka utan hinder och alla skulle kunna använda de utvecklade verktygen utan onödiga hinder och kostnader. De flesta deltagarna lärde känna QGIS under projektet och började använda det i sitt yrkesarbete.

Initiativgruppen samordnades av organisatörerna, som höll regelbundna möten där uppgifter, förslag, frågor och problem som uppstod under arbetet diskuterades. Merparten av kommunikationen skedde i en meddelandechatt där deltagarna förde konstruktiva diskussioner för att komma fram till svar.

Arbetsgruppen genomförde databasstrukturen i PostgreSQL och GeoPackage och skapade formulär för klasserna (lagren), inklusive de regler för dataintegritet som godkänts i kraven på geodatabasen och som ställdes in i QGIS. Symbolbiblioteket med regelbaserad symbolik för varje klass (lager) konfigurerades i projektfilen .qgs. Varje lagers stilinställningar testades och sparades i verktygens geodatabas.

<figure>
<img src="../images/ukraine_spt1.png" class="align-left" alt="ukraine_spt1.png" />
<figcaption><em>Ett exempel ur symbolbiblioteket</em></figcaption>
</figure>


Initiativgruppens aktuella resultat presenterades den 19 oktober 2022 vid det öppna webbinariet ”Kostnadsfria verktyg för att ta fram stadsplaneringsunderlag. Presentation av det första steget”, som samlade specialister och samhällsrepresentanter från hela Ukraina.

Under webbinariet delade projektmedlemmarna både sina erfarenheter av att delta i projektet och av att använda QGIS samt sina första resultat från arbetet med stadsplaneringsunderlag med de verktyg som tagits fram.

<figure>
<img src="../images/ukraine_spt2.png" class="align-left" alt="ukraine_spt2.png" />
<figcaption><em>Ett exempel på en stadsplan som skapats med SPT</em></figcaption>
</figure>


Vi förstår att Ukraina behöver en stark gemenskap kring öppen källkod för att GIS ska kunna införas brett i förvaltningen. Bland andra bjöd vi därför in Anita Grazer, som berättade hur österrikiska lokala myndigheter använder lösningar med öppen källkod och hur dessa bidrar till ett hållbart samhälle med förmåga att möta utmaningar.

De åsikter som framfördes under webbinariet vann gehör hos åhörarna. Det framgår av fler än 600 förfrågningar om att få verktygen från arkitekter, markförvaltare, företrädare för lokala myndigheter, universitetslärare och forskare. Alla kan få de aktuella verktygen genom att fylla i webbformuläret här: <https://juliesdata.com/form/zapit-na-otrimannya-bgd-mistobud>. Inspelningen av webbinariet finns på YouTube (<https://youtu.be/ZRX1nI5Tkv0/>).
## Slutsatser
Vårt initiativ lever vidare och vi bjuder in alla som vill delta. De viktigaste frågorna inför nästa steg gäller relationerna mellan geodatabasens klasser, verktyg för att kontrollera de topologiregler som lagen kräver samt att utveckla en minimiuppsättning funktioner för effektiv hantering av lokala samhällens planeringsunderlag.

I dessa tider av omvälvande förändringar ser vi hur sårbara samhällen blir när de bygger på centraliserad datainfrastruktur och deras existens är beroende av infrastrukturägarnas vilja.

Vi tror att vårt SPT blir ett praktiskt verktyg som ger frihet att utforska och skapa geografiska data och delta i politiskt beslutsfattande.
## Författare
Yuliia Maksymova, teknologie kandidat, assistent vid KNUBA:s avdelning för geoinformatik och fotogrammetri, medgrundare och GIS-specialist på Julie’s Data. Facebooksida <https://www.facebook.com/profile.php?id=100006853998055>. E-post: <office@juliesdata.com>

Oleksii Boiko, GIS-specialist och medgrundare av Julie’s Data, e-post: <contact@juliesdata.com>.

{{<content-end >}}
