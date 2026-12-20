---
HasBanner: false
archived: true
date: 2011-12-31
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/nigeria_jos1.jpg
title: Kartowanie siedlisk i awifauny rezerwatu leśnego Amurum w Nigerii za pomocą
  QGIS
type: case-study

---
{{<content-start >}}
# Kartowanie siedlisk i awifauny rezerwatu leśnego Amurum w Nigerii za pomocą QGIS
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>31 grudnia 2011</span>
</p>

Rezerwat leśny Amurum znajduje się w pobliżu miasta Jos w stanie Plateau w Nigerii. Utworzono go wraz z uruchomieniem Instytutu Badań Ornitologicznych im. A.P. Leventisa (APLORI) w celu ochrony przyrody, edukacji i prowadzenia badań. APLORI działa przy Katedrze Zoologii Uniwersytetu w Jos. Co roku grupa około ośmiu silnie zmotywowanych studentów z całej Nigerii kształci się w zakresie biologii konserwatorskiej, statystyki (z wykorzystaniem R), a od 2011 roku także GIS. Przez dwa tygodnie w grudniu 2011 roku poznawaliśmy podstawowe pojęcia GIS i stosowaliśmy je w QGIS do różnych zadań związanych z ochroną przyrody. W tym artykule opisujemy, jak wykorzystaliśmy QGIS do kartowania siedlisk rezerwatu Amurum i czynników je warunkujących oraz jak podstawowe mapy siedlisk posłużyły do wydzielenia warstw w celu sprawnego określenia przestrzennego rozmieszczenia awifauny, w tym jej różnorodności biologicznej.

<figure>
<img src="../images/nigeria_jos1.jpg" class="align-right" alt="nigeria_jos1.jpg" />
<figcaption>Grupa szkoleniowa</figcaption>
</figure>

## Kartowanie wysokości, cieniowania rzeźby terenu, nachylenia i siedlisk
1) Kartowanie wysokości i weryfikacja terenowa: Pobraliśmy (bezpłatne) dane wysokościowe pochodzące z misji NASA Shuttle Radar Topographic Mission (SRTM) dla obszaru, na którym znajduje się Amurum. (Informacje o globalnym zbiorze danych wysokościowych można znaleźć tutaj: <http://www.cgiar-csi.org/data/elevation/item/45-srtm-90m-digital-elevation-database-v41>).
2) Za pomocą GDALTools połączyliśmy źródłowe zbiory danych i przycięliśmy je do mniejszego obszaru obejmującego rezerwat, aby rastrowe zbiory danych pozostały stosunkowo niewielkie. Za pomocą GPS zmierzyliśmy wysokości w różnych miejscach rezerwatu.
3) Ogólnie wysokości ze zbioru danych SRTM były zgodne z wysokościami zmierzonymi za pomocą GPS. Modele terenu w GDALTools posłużyły do obliczenia cieniowania rzeźby terenu i nachylenia dla tego obszaru. Zmienne te są ważne z ekologicznego punktu widzenia, ponieważ są silnie związane z typem siedliska.

<figure>
<img src="../images/nigeria_jos2.jpg" class="align-right" alt="nigeria_jos2.jpg" />
<figcaption>Zrzut ekranu QGIS</figcaption>
</figure>

4) Ponieważ chcieliśmy opracować estetyczną mapę, poddaliśmy interpolacji oryginalną (przyciętą) mapę wysokościową, aby uzyskać mapę o wyższej rozdzielczości. Użyliśmy narzędzia warp w GDALTools. Za pomocą narzędzia do tworzenia warstwic uzyskaliśmy gładkie warstwice.
5) Współrzędne granicy rezerwatu zebrano, idąc wzdłuż jego granic z odbiornikiem GPS. Punkty nawigacyjne i ślady zapisane w odbiorniku GPS bez problemu zaimportowano za pomocą Narzędzi GPS. Zaimportowane punkty nawigacyjne i ślady posłużyły do utworzenia poligonowego pliku Shapefile. W podobny sposób zmapowano ścieżki wewnątrz rezerwatu.
6) Udało nam się szybko i precyzyjnie opracować mapę siedlisk Amurum na podstawie obrazu satelitarnego Google, który wczytaliśmy do obszaru roboczego za pomocą wtyczki Openlayers. W rezerwacie występują trzy odrębne typy siedlisk: sawanna, las galeriowy i wychodnie skalne. Na podstawie obrazu satelitarnego narysowaliśmy w edytorze poligony wyznaczające te trzy siedliska. Prawidłowe skonfigurowanie ustawień przyciągania pozwoliło utworzyć poligony, które nie nakładały się na siebie.

## Mapowanie rozmieszczenia i różnorodności ptaków
Mapy siedlisk posłużyły do wygenerowania losowych lokalizacji. Na podstawie powierzchni poszczególnych typów siedlisk wygenerowano liczbę lokalizacji proporcjonalną do powierzchni każdego typu siedliska (stratyfikacja).

<figure>
<img src="../images/nigeria_jos3.jpg" class="align-right" alt="nigeria_jos3.jpg" />
<figcaption>Grupa uczestników szkolenia</figcaption>
</figure>

W tym celu użyto narzędzia do generowania losowych punktów w fTools. Wszystkie lokalizacje odwiedziły w ciągu dwóch poranków cztery grupy studentów (po 2 osoby w grupie), co dało łącznie 38 losowych lokalizacji rozproszonych po całym rezerwacie. Dane z obserwacji wprowadzono do arkusza kalkulacyjnego i przeanalizowano w R. Dodatkowo w R obliczono wskaźnik różnorodności Shannona-Wienera. Po połączeniu pliku lokalizacji z uzyskanymi danymi z obserwacji wyeksportowano go jako plik csv, który następnie wczytano do QGIS za pomocą narzędzia „Dodaj warstwę tekstową rozdzielaną separatorami”. Na podstawie wymienionych wyżej warstw opracowano mapę przedstawiającą niektóre z najważniejszych obiektów krajobrazu oraz różnorodność ptaków rezerwatu Amurum.
## Wnioski
Ogólnie rzecz biorąc, kurs okazał się dużym sukcesem. Nam — grupie studentów bez wcześniejszego doświadczenia w GIS — praca z QGIS sprawiła wiele przyjemności. W ciągu zaledwie dwóch tygodni udało nam się opracować niezwykle przydatną mapę rezerwatu. Między innymi określono zasięgi poszczególnych siedlisk, co pozwala na stratyfikację, a tym samym na lepsze oszacowanie liczebności różnych grup organizmów. Możemy teraz prowadzić lepsze badania ekologiczne, wykorzystując QGIS jako platformę opartą na otwartym oprogramowaniu.

<figure>
<img src="../images/nigeria_jos4.png" class="align-right" alt="nigeria_jos4.png" />
<figcaption>Mapa QGIS: Różnorodność rezerwatu leśnego Amurum</figcaption>
</figure>

## Autorzy
Abengowe Elmond Chiadikaobi, Adeyanju Temidayo Esther, Akiemen Nerioya, Albert Malangale Tauje, Azi Abok Joel, Echude Daniel, Eelke Folmer, Nwaogu Chima Josiah, Onoja Joseph Daniel, Yadok Biplang Godwill

{{<content-end >}}
