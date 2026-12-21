---
draft: 'true'

---
# Kartowanie siedlisk i awifauny rezerwatu leśnego Amurum w Nigerii za pomocą QGIS
Rezerwat leśny Amurum znajduje się w pobliżu miasta Jos w stanie Plateau w Nigerii. Utworzono go wraz z uruchomieniem Instytutu Badań Ornitologicznych im. A.P. Leventisa (APLORI) w celu ochrony przyrody, edukacji i prowadzenia badań. APLORI działa przy Katedrze Zoologii Uniwersytetu w Jos. Co roku grupa około ośmiu silnie zmotywowanych studentów z całej Nigerii kształci się w zakresie biologii konserwatorskiej, statystyki (z wykorzystaniem R), a od 2011 roku także GIS. Przez dwa tygodnie w grudniu 2011 roku poznawaliśmy podstawowe pojęcia GIS i stosowaliśmy je w QGIS do różnych zadań związanych z ochroną przyrody. W tym artykule opisujemy, jak wykorzystaliśmy QGIS do kartowania siedlisk rezerwatu Amurum i czynników je warunkujących oraz jak podstawowe mapy siedlisk posłużyły do wydzielenia warstw w celu sprawnego określenia przestrzennego rozmieszczenia awifauny, w tym jej różnorodności biologicznej.

![Grupa szkoleniowa](./images/nigeria_jos1.jpg){.align-right}
## Kartowanie wysokości, cieniowania rzeźby terenu, nachylenia i siedlisk
1) Kartowanie wysokości i weryfikacja terenowa: Pobraliśmy (bezpłatne) dane wysokościowe pochodzące z misji NASA Shuttle Radar Topographic Mission (SRTM) dla obszaru, na którym znajduje się Amurum. (Informacje o globalnym zbiorze danych wysokościowych można znaleźć tutaj: <http://www.cgiar-csi.org/data/elevation/item/45-srtm-90m-digital-elevation-database-v41>).
2) Za pomocą GDALTools połączyliśmy źródłowe zbiory danych i przycięliśmy je do mniejszego obszaru obejmującego rezerwat, aby rastrowe zbiory danych pozostały stosunkowo niewielkie. Za pomocą GPS zmierzyliśmy wysokości w różnych miejscach rezerwatu.
3) Ogólnie wysokości ze zbioru danych SRTM były zgodne z wysokościami zmierzonymi za pomocą GPS. Modele terenu w GDALTools posłużyły do obliczenia cieniowania rzeźby terenu i nachylenia dla tego obszaru. Zmienne te są ważne z ekologicznego punktu widzenia, ponieważ są silnie związane z typem siedliska.

![Zrzut ekranu QGIS](./images/nigeria_jos2.jpg){.align-right}
4) Ponieważ chcieliśmy opracować estetyczną mapę, poddaliśmy interpolacji oryginalną (przyciętą) mapę wysokościową, aby uzyskać mapę o wyższej rozdzielczości. Użyliśmy narzędzia warp w GDALTools. Za pomocą narzędzia do tworzenia warstwic uzyskaliśmy gładkie warstwice.
5) Współrzędne granicy rezerwatu zebrano, idąc wzdłuż jego granic z odbiornikiem GPS. Punkty nawigacyjne i ślady zapisane w odbiorniku GPS bez problemu zaimportowano za pomocą Narzędzi GPS. Zaimportowane punkty nawigacyjne i ślady posłużyły do utworzenia poligonowego pliku Shapefile. W podobny sposób zmapowano ścieżki wewnątrz rezerwatu.
6) Udało nam się szybko i precyzyjnie opracować mapę siedlisk Amurum na podstawie obrazu satelitarnego Google, który wczytaliśmy do obszaru roboczego za pomocą wtyczki Openlayers. W rezerwacie występują trzy odrębne typy siedlisk: sawanna, las galeriowy i wychodnie skalne. Na podstawie obrazu satelitarnego narysowaliśmy w edytorze poligony wyznaczające te trzy siedliska. Prawidłowe skonfigurowanie ustawień przyciągania pozwoliło utworzyć poligony, które nie nakładały się na siebie.

## Mapowanie rozmieszczenia i różnorodności ptaków
Mapy siedlisk posłużyły do wygenerowania losowych lokalizacji. Na podstawie powierzchni poszczególnych typów siedlisk wygenerowano liczbę lokalizacji proporcjonalną do powierzchni każdego typu siedliska (stratyfikacja).

![Grupa uczestników szkolenia](./images/nigeria_jos3.jpg){.align-right}

W tym celu użyto narzędzia do generowania losowych punktów w fTools. Wszystkie lokalizacje odwiedziły w ciągu dwóch poranków cztery grupy studentów (po 2 osoby w grupie), co dało łącznie 38 losowych lokalizacji rozproszonych po całym rezerwacie. Dane z obserwacji wprowadzono do arkusza kalkulacyjnego i przeanalizowano w R. Dodatkowo w R obliczono wskaźnik różnorodności Shannona-Wienera. Po połączeniu pliku lokalizacji z uzyskanymi danymi z obserwacji wyeksportowano go jako plik csv, który następnie wczytano do QGIS za pomocą narzędzia „Dodaj warstwę tekstową rozdzielaną separatorami”. Na podstawie wymienionych wyżej warstw opracowano mapę przedstawiającą niektóre z najważniejszych obiektów krajobrazu oraz różnorodność ptaków rezerwatu Amurum.
## Wnioski
Ogólnie rzecz biorąc, kurs okazał się wielkim sukcesem. My - grupa studentów bez wcześniejszego doświadczenia w GIS \-\-- z dużą przyjemnością pracowaliśmy w QGIS. W ciągu zaledwie dwóch tygodni udało nam się opracować niezwykle przydatną mapę rezerwatu. Określiliśmy między innymi zasięgi poszczególnych siedlisk, co pozwala na stratyfikację, a tym samym na lepsze szacowanie liczebności różnych rodzajów organizmów. Zasadniczo możemy teraz prowadzić lepsze badania ekologiczne, korzystając z QGIS jako platformy otwartego oprogramowania.

![Mapa QGIS: Różnorodność rezerwatu leśnego Amurum](./images/nigeria_jos4.png){.align-right}
## Autorzy
Abengowe Elmond Chiadikaobi, Adeyanju Temidayo Esther, Akiemen Nerioya, Albert Malangale Tauje, Azi Abok Joel, Echude Daniel, Eelke Folmer, Nwaogu Chima Josiah, Onoja Joseph Daniel, Yadok Biplang Godwill
