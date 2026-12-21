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

![Edycja i wizualizacja wektorowych danych punktowych](./images/portugal_torres2.jpg){.align-right}

Do wyboru QGIS zachęciła nas również obsługa wielu platform. Instytucja ma trzy odrębne placówki, a w każdej z nich używa się innych systemów \---- mamy komputery Mac oraz komputery PC z systemami Windows i Linux, dlatego niezwykle ważna jest dla nas swoboda instalowania oprogramowania na dowolnym komputerze, aby nie być przywiązanym do jednej konkretnej maszyny.

![Mapa ryzyka paleontologicznego](./images/portugal_torres3.jpg){.align-right}
## Wnioski
Ogólnie pracę z QGIS możemy ocenić jedynie jako bardzo dobrą i godną polecenia. Z naszego punktu widzenia główną zaletą QGIS jest to, że nie jest to tylko oprogramowanie GIS --\-- to pakiet narzędzi do wydajnej pracy z danymi przestrzennymi. Pozwolił nam korzystać z innych zaawansowanych narzędzi w jednym środowisku pracy. Z poziomu QGIS można pracować z GRASS, PostGIS, danymi GPS, usługami sieciowymi oraz dziesiątkami przydatnych wtyczek opracowanych przez użytkowników z całego świata. Przyjazny interfejs jest również dużą zaletą, zwłaszcza gdy trzeba szkolić początkujących użytkowników, tak jak my to robiliśmy. Prostota interfejsu sprawia, że tworzenie map staje się codziennym zadaniem, i przybliżyła ludziom podejście przestrzenne \[3\].
## Odniesienia
- \[1\] www.alt-shn.org (tylko w języku portugalskim)
- \[2\] MANO, André. (2009) -- Sistema de Informação Geográfica Aplicado à Paleontologia. Paleolusitana: Revista de Paleontologia e Paleoecologia, Torres Vedras: Alt-Sociedade de História Natural. ISSN 1647-2756, n.º 1, p. 245-250.
- \[3\] Mano, André. (2010) -- Projecto SIGAP, Trabalho de Projecto apresentado como requisito parcial para a obtenção do grau de Mestre em Ciência e Sistemas de Informação Geográfica. ISEGI -- UNL, Lisboa, 2010

## Autor
![André Mano](./images/portugal_torresaut.png){.align-left height="200px"}

Artykuł ten nadesłał w listopadzie 2010 roku André Mano. Odpowiada on za Dział Geograficzny w Associação Leonel Trindade -- Sociedade de História Natural. Jego zainteresowania skupiają się na zastosowaniach geotechnologii w paleontologii, archeologii i dziedzictwie kulturowym.
