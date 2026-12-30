---
HasBanner: false
archived: true
date: 2014-07-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/portugal_coimbra1.png
title: Karakterisering av ett landskap med verktyg med öppen källkod. Insticksmodulen
  LecosS
type: case-study

---
{{<content-start >}}
# Karakterisering av ett landskap med verktyg med öppen källkod. Insticksmodulen LecosS
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 juli 2014</span>
</p>

Fallstudien kommer från avslutningsarbetet på GeoPoints forskarutbildning i geografiska informationssystem. Vi föreslog en landskapsstudie med insticksmodulen Landscape Ecology (LecoS) i QGIS 2.01 Dufour. Studien genomfördes i kommunen Coimbra i centrala Portugal. Kommunen omfattar totalt 31 940 hektar och ligger vid 40°12'11,84" nordlig bredd och 8°24'37,15" västlig längd. Efter den nya administrativa indelningen har kommunen 18 församlingar, främst i stadsområden (figur 1).

<figure>
<img src="../images/portugal_coimbra1.png" class="align-left" alt="portugal_coimbra1.png" />
<figcaption>Kommunen Coimbras geografiska läge.</figcaption>
</figure>


Ett landskap karakteriseras med kvantitativa index för landskapsmått. Indexen beskriver landskapets strukturella egenskaper, dokumenterar förändringar och deras samband med förekomsten av arter eller artgrupper (Turner m.fl. 2001, Olsen m.fl. 2007, Fidalgo m.fl. 2009). Ett stort antal mått kan beräknas på landskaps-, klass- och fläcknivå (Turner m.fl. 2001, Fidalgo m.fl. 2009). De kan beräknas från Corine Land Cover, markanvändningsdata (COS 90 och COS 2006) eller egna marktäckeskartor. Enligt Martin Jung (2012) är Landscape Ecology Statistics (LecoS) en QGIS-modul som beräknar landskapsmått i rasterlager. Resultaten kan sparas i CSV-format.
## Metoder
Landskapsmåtten beräknades med Corine Land Cover (CLC) för 1990 och 2006. Först behövde kartlagren omvandlas till raster med cellstorleken 50 × 50 meter. Vi använde GRASS GIS-verktyget r.to.rast i bearbetningsverktygslådan och den första klassificeringsnivån i CLC. Därefter beräknade vi måtten med insticksmodulen Landscape Ecology (LecoS) i det grafiska modelleringsverktyget (figur 2).

<figure>
<img src="../images/portugal_coimbra3.png" class="align-left" alt="portugal_coimbra3.png" />
<figcaption>Beräknade landskapsmått för 1990 och 2006.</figcaption>
</figure>


Vi beräknade marktäckets areal, landskapsandel, kanttäthet, antal fläckar, största och minsta fläckareal, genomsnittligt avstånd mellan fläckar och effektiv maskstorlek (tabell 1). Landskapets mångfald beräknades med Shannons index, jämnhet och Simpsons index.
## Resultat
Analysen av landskapsmåtten visade att den mänskliga påverkan ökade och att markanvändningen blev mer fragmenterad mellan 1990 och 2006. Antalet fläckar med ”Skog och halvnaturliga områden” och ”Jordbruksområden” minskade under perioden (tabell 1). Måttet kan ge en antydan om ekologiska processer som stärker eller försvagar sambanden mellan populationer och livsmiljöer (Viana och Aranha 2008). Även medelavståndet mellan fläckarna är ett mått på landskapets fragmentering. Skog och halvnaturliga områden minskade mellan 1990 och 2006 till förmån för anlagda områden (tabell 1).

<figure>
<img src="../images/portugal_coimbra2.png" class="align-left" alt="portugal_coimbra2.png" />
<figcaption>Modell för beräkning av landskapsmått 1990.</figcaption>
</figure>


Mångfalden ökade mellan 1990 och 2006, men resultatet är direkt kopplat till förändringar i marktäckets fördelning, särskilt minskningen av ”Jordbruksområden” och ”Skog och halvnaturliga områden”. Detsamma gällde jämnheten.
## Slutsats
Landskapsmåtten kunde beräknas med LecoS-insticksmodulen. Studieområdet uppvisar fragmenteringsproblem på grund av den stora mänskliga påverkan. QGIS visade sig intuitivt och praktiskt för beräkningarna. Det är ett robust och användbart alternativ till proprietär programvara. Framöver vill vi tillämpa metoden på områden med problem med invasiva arter för att studera deras beteende i landskapet.
## Referenser
- Fidalgo, B., R. Salas, et al. (2009). \"Estimation of plant diversity in a forested mosaic landscape: the role of landscape, habitat and patch features.\" Revista Latinoamericana de Recursos Naturales 5 (2): 65-73.
- Viana, Hélder; Aranha, José (2008) - Estudo da alteração da cobertura do solo no Parque Nacional da Peneda Gerês (1995 e 2007). Análise temporal dos padrões espaciais e avaliação quantitativa da estrutura da paisagem. X Encontro de Utilizadores de Sistemas de Informação Geográfica, 14 a 16 de Maio de 2008 -- Oeiras.
- Martin Jung (2012) LecoS – en QGIS-insticksmodul för landskapsekologisk statistik, <http://plugins.qgis.org/plugins/LecoS>.
- Olsen, L., V. Dale, et al. (2007). \"Landscape patterns as indicators of ecological change at Fort Benning, Georgia, USA.\" Landscape and urban planning 79: 137-149.
- Turner, M. G., R. Gardner, et al. (2001). Landscape ecology in theory and practice: pattern and process. New York.

## Författare
<figure>
<img src="../images/portugal_coimbra4.png" class="align-left" alt="portugal_coimbra4.png" />
<figcaption>André Duarte</figcaption>
</figure>

Artikeln skrevs i juli 2014 av André Duarte. Han är ingenjör och har en masterexamen i skogsresurser från Escola Superior Agrária de Coimbra. Han har utbildat sig i geografiska informationssystem vid Geopoint och samarbetar för närvarande med Grupo Portucel Soporcel.

{{<content-end >}}
