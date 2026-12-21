---
draft: 'true'

---
# QGIS jako główne oprogramowanie GIS w Laboratorium Geografii Eksperymentalnej i Stosowanej
## Wprowadzenie
Laboratorium Geografii Eksperymentalnej i Stosowanej (LEAG) jest częścią Wyższej Szkoły Zarządzania w Hotelarstwie i Biznesie, sp. z o.o. w Brnie w Czechach (Vysoká škola obchodní a hotelová, s.r.o.), która oferuje studia w zakresie turystyki oraz zarządzania biznesem i hotelarstwem. LEAG zajmuje się modelowaniem społeczno-ekonomicznych procesów przestrzennych, analizą wzorców przestrzennych oraz opisywaniem i monitorowaniem rzeczywistości miejscowości i regionów.

![QGIS podczas modelowania obiektów 3D (interpolacja), analiza terenu](./images/czech_brno1.jpg){.align-right}

LEAG odgrywa ważną rolę w badaniach naukowych prowadzonych w Wyższej Szkole Biznesu i Hotelarstwa. Modelowanie przestrzenne wymaga również doskonałego oprogramowania. Filozofia minimalnych kosztów i maksymalnej wydajności doprowadziła do wyboru otwartych rozwiązań. Krok ten zaowocował wykorzystaniem podstawowego otwartego oprogramowania, takiego jak LibreOffice, GIMP, Inkscape i QGIS. QGIS nie jest jedynym narzędziem --\-- używamy MapWindow, OpenJump, gvSIG, SAGA i innych. Jednak to QGIS odgrywa główną rolę.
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

![Wykorzystanie diagramów do porównania liczby ludności w dwóch spisach powszechnych](./images/czech_brno2.jpg){.align-right}
## Wnioski
Bez ponoszenia kosztów i z dużą wydajnością Laboratorium Geografii Eksperymentalnej i Stosowanej opracowuje wysokiej jakości analizy, mapy i wizualizacje. Za pomocą QGIS tworzone są duże bazy danych i prowadzone są dalsze testy nowych funkcji. Wreszcie, jeden z najważniejszych efektów wykorzystania QGIS można dostrzec w edukacji \-\-- QGIS jest pierwszym programem prezentowanym studentom. Podczas regularnych warsztatów studenci uczą się, jak legalnie pracować z QGIS i jak tworzyć własne mapy.
## Autor
![Jakub Trojan](./images/czech_brnoaut.jpg){.align-left height="200px"}

Autorem artykułu, przekazanego w listopadzie 2010 roku, jest Jakub Trojan. Jest pracownikiem naukowym Wyższej Szkoły Biznesu i Hotelarstwa, sp. z o.o. (Brno, Czechy), gdzie założył i prowadzi Laboratorium Geografii Eksperymentalnej i Stosowanej. Jest również doktorantem w Instytucie Geografii na Wydziale Nauk Przyrodniczych Uniwersytetu Masaryka (Brno, Czechy).
