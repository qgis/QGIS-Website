---
HasBanner: false
archived: true
date: 2010-11-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/portugal_torres1.jpg
title: QGIS och GRASS vid paleontologisk kartläggning i västra Portugal
type: case-study

---
{{<content-start >}}
# QGIS och GRASS vid paleontologisk kartläggning i västra Portugal
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 november 2010</span>
</p>

Associação Leonel Trindade – Sociedade de História Natural (ALT-SHN) är en ideell institution med huvudkontor i Torres Vedras i Portugal som är specialiserad på paleontologi. Den förvaltar en stor fossilsamling, främst från yngre jura. En viktig uppgift är att bedöma det geografiska sammanhanget för fyndplatserna, hundratals platser med tusentals olika exemplar.
## Projektet
![](../images/portugal_torres1.jpg)

År 2008 fick vi idén att undersöka hur GIS-teknik kunde stödja forskningen och ge ett helhetsperspektiv på vårt paleontologiska arv. Idén gav upphov till SIGAP-projektet (GIS inom paleontologi) \[2\]. Projektet fick stöd från offentliga och privata aktörer, främst kommunen, Digiterra.hu och arméns geografiska institut (IGeoE), och hade tre mål:
- Fältmätning med differentiell GPS för att samla in platsernas koordinater
- Skapa en riskmodell för att identifiera hot mot det paleontologiska arvet och förebygga dem genom regelbundna fältundersökningar.
- Skapa en geografisk databas för all information och påbörja inventeringen av samlingen.

## Programvara vi använde
QGIS var projektets huvudsakliga program. Data importerades direkt till QGIS och redigerades och bearbetades för att ge önskade resultat. GRASS-insticksmodulen i QGIS gjorde det möjligt att utföra komplexa rumsliga rasteranalyser för den riskmodell som behövdes vid planering av fältarbete och framtida prospektering. Vi kunde också importera PostGIS-lager och visa dem i QGIS.

<figure>
<img src="../images/portugal_torres2.jpg" class="align-right" alt="portugal_torres2.jpg" />
<figcaption>Redigering och visualisering av vektorpunktdata</figcaption>
</figure>


Stödet för flera plattformar talade också för QGIS. Institutionen har tre anläggningar med olika system, macOS, Windows och Linux. Det är därför mycket viktigt att vi fritt kan installera programmet på valfri dator och slipper vara bundna till en viss dator.

<figure>
<img src="../images/portugal_torres3.jpg" class="align-right" alt="portugal_torres3.jpg" />
<figcaption>Paleontologisk riskkarta</figcaption>
</figure>


## Slutsats
Vår samlade erfarenhet av QGIS är mycket god och vi rekommenderar det varmt. Den främsta fördelen är att QGIS fungerar som en produktivitetssvit för rumsliga data. I samma arbetsmiljö kunde vi använda GRASS, PostGIS, GPS-data, webbtjänster och ett stort antal användbara insticksmoduler från utvecklare världen över. Det användarvänliga gränssnittet är en stor fördel, särskilt när man ska utbilda nya användare som vi har gjort. Det enkla gränssnittet gör kartframställning till en vardaglig uppgift. Det har också gjort det lättare för människor att arbeta med geografiska data.
## Referenser
- \[1\] www.alt-shn.org (endast på portugisiska)
- \[2\] MANO, André. (2009) -- Sistema de Informação Geográfica Aplicado à Paleontologia. Paleolusitana: Revista de Paleontologia e Paleoecologia, Torres Vedras: Alt-Sociedade de História Natural. ISSN 1647-2756, n.º 1, p. 245-250.
- \[3\] Mano, André. (2010) -- Projecto SIGAP, Trabalho de Projecto apresentado como requisito parcial para a obtenção do grau de Mestre em Ciência e Sistemas de Informação Geográfica. ISEGI -- UNL, Lisboa, 2010

## Författare
<figure>
<img src="../images/portugal_torresaut.png" class="align-left" height="200" alt="portugal_torresaut.png" />
<figcaption>André Mano</figcaption>
</figure>

Artikeln skrevs i november 2010 av André Mano. Han ansvarar för den geografiska avdelningen vid Associação Leonel Trindade – Sociedade de História Natural och är särskilt intresserad av geoteknikens tillämpningar inom paleontologi, arkeologi och kulturarv.

{{<content-end >}}
