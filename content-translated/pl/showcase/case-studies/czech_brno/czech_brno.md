---
draft: 'true'

---
# QGIS jako główne oprogramowanie GIS w Laboratorium Geografii Eksperymentalnej i Stosowanej
## Wprowadzenie
Laboratorium Geografii Eksperymentalnej i Stosowanej (LEAG) jest częścią Wyższej Szkoły Zarządzania w Hotelarstwie i Biznesie, sp. z o.o. w Brnie w Czechach (Vysoká škola obchodní a hotelová, s.r.o.), która oferuje studia w zakresie turystyki oraz zarządzania biznesem i hotelarstwem. LEAG zajmuje się modelowaniem społeczno-ekonomicznych procesów przestrzennych, analizą wzorców przestrzennych oraz opisywaniem i monitorowaniem rzeczywistości miejscowości i regionów.

![QGIS while modeling 3D objects (interpolation), terrain analysis](./images/czech_brno1.jpg){.align-right}

LEAG plays important role in academic research held in College of Business and Hotel Management. The need of spatial modeling requires also excellent software. The philosophy of minimum cost and maximum efficiency led to choice of open source solutions. This step resulted in using core open source SW such as LibreOffice, GIMP, Inkscape and QGIS. QGIS does not stand alone --\-- we use MapWindow, OpenJump, gvSIG, SAGA and others. But QGIS plays the major role.
## Wykorzystanie QGIS
QGIS jest głównym oprogramowaniem i pozostaje nim w bieżących wersjach (ze względu na „eksperymentalny” charakter LEAG używamy najnowszych niestabilnych wydań zamiast wersji LTS) z kilku powodów:
- Graficzny interfejs użytkownika (zbliżony do produktów komercyjnych)
- Szybki rozwój i wprowadzanie funkcji oczekiwanych przez użytkowników
- Stabilność i interoperacyjność (korzystamy z systemów Windows i Ubuntu Linux)
- Inne powody (wymienione np. w studium przypadku autorstwa doktora Horsta Düstera)

Analizy przestrzenne wykonujemy głównie przy użyciu podstawowych funkcji geoprzetwarzania i wtyczek napisanych w Pythonie. Ostatnie projekty, w których wykorzystano QGIS:
- Modelowanie zależności między lokalizacją przestrzenną a mieszkańcami
- Tworzenie modeli 3D do wizualizacji terenu (i dalszego wykorzystania do cieniowania rzeźby terenu)
- Przechowywanie, tworzenie i edycja bazy danych małych i średnich przedsiębiorstw (+ dalsza wizualizacja)
- Ujednolicanie danych przestrzennych dostępnych do swobodnego wykorzystania i tworzenie „banku danych przestrzennych” dla studentów i badaczy z College of Business and Hotel Management

QGIS jest używany w połączeniu z innymi otwartymi programami. Na przykład ostateczny układ tworzymy najczęściej w programach Inkscape lub GIMP (rzadziej w LibreOffice Draw). Mapy internetowe edytujemy w programie Inkscape (po eksporcie do SVG), a mapy rastrowe poddajemy wstępnej edycji w programie GIMP.

QGIS jest również świetnym narzędziem edukacyjnym. College of Business and Hotel Management oferuje studentom przedmioty takie jak „Systemy informacji geograficznej I i II” czy „Wybrane zagadnienia z podstaw geoinformatyki”, na których QGIS jest główną platformą do nauki korzystania z GIS i tworzenia wysokiej jakości map. Niedawno QGIS był głównym programem wykorzystywanym podczas Dnia GIS, który odbył się na naszej uczelni w listopadzie 2010 roku.

![Using diagrams comparing population between two censuses](./images/czech_brno2.jpg){.align-right}
## Wnioski
With no cost and high efficiency the Laboratory on Experimental and Applied Geography produces high-quality analysis, maps and visualizations. Using QGIS large databases are being created and further testing of new functions are being done. Finally, one of the highest impact of using QGIS could be seen in education \-\-- QGIS is the first software, which is presented to students. During regular workshops students learn how to legally work with QGIS and how to create their own maps.
## Autor
![Jakub Trojan](./images/czech_brnoaut.jpg){.align-left height="200px"}

Autorem artykułu, przekazanego w listopadzie 2010 roku, jest Jakub Trojan. Jest pracownikiem naukowym Wyższej Szkoły Biznesu i Hotelarstwa, sp. z o.o. (Brno, Czechy), gdzie założył i prowadzi Laboratorium Geografii Eksperymentalnej i Stosowanej. Jest również doktorantem w Instytucie Geografii na Wydziale Nauk Przyrodniczych Uniwersytetu Masaryka (Brno, Czechy).
