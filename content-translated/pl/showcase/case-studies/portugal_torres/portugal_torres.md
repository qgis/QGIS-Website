---
draft: 'true'

---
# QGIS i GRASS w badaniach paleontologicznych w zachodniej Portugalii
Associação Leonel Trindade -- Sociedade de História Natural (ALT-SHN) to instytucja non profit z siedzibą w Torres Vedras w Portugalii, specjalizująca się w paleontologii. Instytucja zarządza dużą kolekcją skamieniałości, głównie z górnej jury. Jednym z kluczowych zagadnień w zarządzaniu dziedzictwem paleontologicznym jest ocena kontekstu przestrzennego stanowisk, z których pozyskuje się skamieniałości -- setek stanowisk, z których pochodzą tysiące różnych okazów.
## Projekt
![](./images/portugal_torres1.jpg){.align-right}

W 2008 roku wpadliśmy na pomysł wykorzystania technologii GIS do wsparcia badań i uzyskania bardziej całościowego obrazu dziedzictwa, którym się zajmowaliśmy. Pomysł ten dał impuls projektowi SIGAP (GIS w paleontologii) \[2\]. Projekt, wspierany przez podmioty publiczne i prywatne -- głównie władze miejskie, Digiterra.hu oraz Wojskowy Instytut Geograficzny (IGeoE), miał trzy cele:
- Przeprowadzenie pomiarów terenowych z użyciem różnicowego GPS w celu zebrania współrzędnych stanowisk;
- Zbudowanie modelu ryzyka w celu identyfikacji zagrożeń dla dziedzictwa paleontologicznego i zapobiegania im poprzez regularne badania terenowe;
- Stworzyć przestrzenną bazę danych do zarządzania wszystkimi informacjami i rozpocząć inwentaryzację zbiorów.

## Oprogramowanie, z którego korzystaliśmy
QGIS stanowił podstawę całego projektu. Dane wczytywano bezpośrednio do QGIS, a następnie edytowano i przetwarzano, aby uzyskać pożądane wyniki. Interfejs GRASS dostępny w QGIS pozwolił nam przeprowadzić złożone analizy przestrzenne rastrów, aby uzyskać model ryzyka potrzebny do planowania prac terenowych i przyszłych poszukiwań. Ponadto umożliwił nam importowanie warstw PostGIS i ich wizualizację w QGIS.

![Vector point data editing and visualization](./images/portugal_torres2.jpg){.align-right}

The choice for QGIS was also encouraged by the multi platform support. The institution has three distinct facilities, and each of those facilities has different systems \---- we have Mac, Windows PC and Linux PC, therefore it\'s of extreme importance that we have the freedom to install the software on any machine we want so we don\'t get stuck to a particular computer.

![Paleontological Risk Map](./images/portugal_torres3.jpg){.align-right}
## Wnioski
The overall experience with QGIS can only be rated has being very good and recommendable. From our point of view, the main advantage of QGIS is that it\'s not just a GIS software --\-- it\'s a productivity suite for spatial data. It allowed us to take advantage of other powerful tools within a single work environment. From QGIS you can work with GRASS, with PostGIS, with GPS data, with webservices and with tens of useful plug-ins developed by users worldwide. The user friendly interface is also a big advantage, especially if you have to train first time users has we\'ve done. The easyness of the interface makes production of maps an everyday task and brought people closer to spatial approaches \[3\].
## Odniesienia
- \[1\] www.alt-shn.org (tylko w języku portugalskim)
- \[2\] MANO, André. (2009) -- Sistema de Informação Geográfica Aplicado à Paleontologia. Paleolusitana: Revista de Paleontologia e Paleoecologia, Torres Vedras: Alt-Sociedade de História Natural. ISSN 1647-2756, n.º 1, p. 245-250.
- \[3\] Mano, André. (2010) -- Projecto SIGAP, Trabalho de Projecto apresentado como requisito parcial para a obtenção do grau de Mestre em Ciência e Sistemas de Informação Geográfica. ISEGI -- UNL, Lisboa, 2010

## Autor
![André Mano](./images/portugal_torresaut.png){.align-left height="200px"}

Artykuł ten nadesłał w listopadzie 2010 roku André Mano. Odpowiada on za Dział Geograficzny w Associação Leonel Trindade -- Sociedade de História Natural. Jego zainteresowania skupiają się na zastosowaniach geotechnologii w paleontologii, archeologii i dziedzictwie kulturowym.
