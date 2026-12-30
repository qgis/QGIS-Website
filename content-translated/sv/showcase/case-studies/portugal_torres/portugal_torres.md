---
draft: 'true'

---
# QGIS och GRASS vid paleontologisk kartläggning i västra Portugal
Associação Leonel Trindade – Sociedade de História Natural (ALT-SHN) är en ideell institution med huvudkontor i Torres Vedras i Portugal som är specialiserad på paleontologi. Den förvaltar en stor fossilsamling, främst från yngre jura. En viktig uppgift är att bedöma det geografiska sammanhanget för fyndplatserna, hundratals platser med tusentals olika exemplar.
## Projektet
![](./images/portugal_torres1.jpg){.align-right}

År 2008 fick vi idén att undersöka hur GIS-teknik kunde stödja forskningen och ge ett helhetsperspektiv på vårt paleontologiska arv. Idén gav upphov till SIGAP-projektet (GIS inom paleontologi) \[2\]. Projektet fick stöd från offentliga och privata aktörer, främst kommunen, Digiterra.hu och arméns geografiska institut (IGeoE), och hade tre mål:
- Fältmätning med differentiell GPS för att samla in platsernas koordinater
- Skapa en riskmodell för att identifiera hot mot det paleontologiska arvet och förebygga dem genom regelbundna fältundersökningar.
- Skapa en geografisk databas för all information och påbörja inventeringen av samlingen.

## Programvara vi använde
QGIS var projektets huvudsakliga program. Data importerades direkt till QGIS och redigerades och bearbetades för att ge önskade resultat. GRASS-insticksmodulen i QGIS gjorde det möjligt att utföra komplexa rumsliga rasteranalyser för den riskmodell som behövdes vid planering av fältarbete och framtida prospektering. Vi kunde också importera PostGIS-lager och visa dem i QGIS.

![Redigering och visualisering av vektorpunktdata](./images/portugal_torres2.jpg){.align-right}

Stödet för flera plattformar bidrog också till valet av QGIS. Institutionen har tre anläggningar med olika system. Vi har Mac, Windows-datorer och Linux-datorer, så det är mycket viktigt att vi fritt kan installera programmet på valfri dator och inte blir bundna till en viss dator.

![Paleontologisk riskkarta](./images/portugal_torres3.jpg){.align-right}
## Slutsats
Helhetsupplevelsen av QGIS kan bara beskrivas som mycket bra, och vi rekommenderar det gärna. Den största fördelen är enligt oss att det är en produktivitetssvit för geografiska data. Från QGIS kan vi arbeta med GRASS, PostGIS, GPS-data, webbtjänster och tiotals användbara insticksmoduler som utvecklats av användare världen över. Det användarvänliga gränssnittet är också en stor fördel, särskilt när man som vi behöver utbilda förstagångsanvändare. Gränssnittets enkelhet gör kartframställning till en vardagssyssla och får fler att arbeta rumsligt \[3\].
## Referenser
- \[1\] www.alt-shn.org (endast på portugisiska)
- \[2\] MANO, André. (2009) -- Sistema de Informação Geográfica Aplicado à Paleontologia. Paleolusitana: Revista de Paleontologia e Paleoecologia, Torres Vedras: Alt-Sociedade de História Natural. ISSN 1647-2756, n.º 1, p. 245-250.
- \[3\] Mano, André. (2010) -- Projecto SIGAP, Trabalho de Projecto apresentado como requisito parcial para a obtenção do grau de Mestre em Ciência e Sistemas de Informação Geográfica. ISEGI -- UNL, Lisboa, 2010

## Författare
![André Mano](./images/portugal_torresaut.png){.align-left height="200px"}

Artikeln skrevs i november 2010 av André Mano. Han ansvarar för den geografiska avdelningen vid Associação Leonel Trindade – Sociedade de História Natural och är särskilt intresserad av geoteknikens tillämpningar inom paleontologi, arkeologi och kulturarv.
