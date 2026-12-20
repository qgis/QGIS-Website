---
HasBanner: false
archived: false
date: 2015-01-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/portugal_pinhel1.jpg
title: QGIS i mapowanie ryzyka pożarów lasów w Portugalii
type: case-study

---
{{<content-start >}}
# QGIS i mapowanie ryzyka pożarów lasów w Portugalii
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 stycznia 2015</span>
</p>

Portugalię dotknęły rozległe pożary terenów naturalnych, powodujące ogromne straty nie tylko środowiskowe, lecz także gospodarcze i społeczne. Aby stawić czoła temu ryzyku, rząd portugalski za pośrednictwem Krajowego Urzędu Leśnego (AFN) postanowił kilka lat temu utworzyć przy samorządach lokalnych biura techniczne, które wśród swoich zadań mają obowiązek opracowywania gminnych planów ochrony przeciwpożarowej lasów i reagowania operacyjnego.

Aby wesprzeć opracowywanie tych dokumentów, AFN udostępnił poradniki techniczne z metodyką obliczania i mapowania zagrożenia pożarowego lasów oraz ryzyka pożarów. Ponadto udostępniono samouczki pokazujące, jak stosować tę metodykę z użyciem oprogramowania własnościowego. Jednak koszty pozyskania tego oprogramowania i opłat licencyjnych przekraczają możliwości finansowe większości mniejszych samorządów, dlatego postanowiono opracować i udostępnić poradnik z metodyką tworzenia map zagrożenia i ryzyka przy użyciu wyłącznie wolnego i otwartego oprogramowania \[<http://goo.gl/TSv2E>\].

Zaproponowano użycie następującego zestawu oprogramowania: QGIS, GRASS GIS, gvSIG oraz bibliotek GDAL/OGR. Poradnik opisuje wszystkie zadania geoprzetwarzania niezbędne do opracowania planów ochrony przeciwpożarowej lasów i reagowania operacyjnego zgodnie z metodyką AFN. Dużą część zadań wykonano w QGIS, a analizę przestrzenną w modelu rastrowym przeprowadzono w GRASS. Do analizy sieciowej wykorzystano gvSIG z rozszerzeniem Network Analysis, a do transformacji między układami współrzędnych — biblioteki GDAL/OGR.

Po obszernych testach metodyki i trzech latach jej praktycznego stosowania przy przygotowywaniu planu operacyjnego dla gminy Pinhel można stwierdzić, że proponowane rozwiązania alternatywne pozwalają zastąpić oprogramowanie własnościowe zwykle używane do tego zadania, przynosząc przy tym wiele korzyści. Weryfikacja wyników pokazuje, że mimo względnej prostoty modelu koncepcyjnego jego zdolność predykcyjna jest całkiem dobra, a implementacja modelu w otwartym oprogramowaniu nie wpływa negatywnie na wyniki — wręcz przeciwnie.
> ![](../images/portugal_pinhel1.jpg)

<figure>
<img src="../images/portugal_pinhel2.jpg" class="align-right" alt="portugal_pinhel2.jpg" />
<figcaption>Mapy zagrożenia pożarowego lasów i ryzyka pożarów dla Pinhel, opracowane przy użyciu otwartego oprogramowania.</figcaption>
</figure>

W drugim etapie podjęto próbę przyspieszenia tego procesu, wykorzystując modele do utworzenia przepływu pracy wykonującego szeroki zestaw zadań niemal bez udziału człowieka. Ten drugi etap polegał zasadniczo na automatyzacji całej procedury opisanej w praktycznym poradniku, który powstał w pierwszym etapie. Taka automatyzacja mogłaby skrócić czas intensywnej pracy specjalisty zamierzającego co roku opracowywać plany ochrony lasów z kilku godzin do zaledwie kilku minut, podczas których udział człowieka sprowadza się do wyboru danych wejściowych i wskazania miejsca, w którym chcemy zapisać dane wyjściowe.

<figure>
<img src="../images/portugal_pinhel3.png" class="align-right" alt="portugal_pinhel3.png" />
<figcaption>Interfejs modelu Sextante do obliczania prawdopodobieństwa zagrożenia pożarowego lasów.</figcaption>
</figure>

W ramach drugiego etapu wykorzystaliśmy wersję oprogramowania Sextante napisaną w Pythonie, która działa w integracji z QGIS i łączy w jednym interfejsie szeroki zestaw niezależnych aplikacji (GRASS GIS, SAGA GIS, OTB, R, GDAL/OGR, Pymorph, LASTools, skrypty Pythona itp.), udostępniając użytkownikom QGIS rozbudowany zestaw narzędzi do geoprzetwarzania. Oprócz integracji tych aplikacji z QGIS Sextante oferuje narzędzie do tworzenia modeli wykorzystujących moduły dowolnego z integrowanych programów. Stworzyliśmy więc model automatyzujący proces opracowywania map zagrożenia i ryzyka pożarów lasów z wykorzystaniem narzędzi GRASS, SAGA, fTools i MMQGIS.

<figure>
<img src="../images/portugal_pinhel4.png" class="align-right" alt="portugal_pinhel4.png" />
<figcaption>Część modelu opracowanego w celu automatyzacji tworzenia map zagrożenia i ryzyka pożarów lasów.</figcaption>
</figure>

Dotychczasowe wyniki są bardzo obiecujące, ponieważ już teraz można automatycznie tworzyć mapy zagrożenia i ryzyka \[2\]. Wersja Sextante napisana w Pythonie jest jeszcze bardzo nowa i intensywnie rozwijana, dlatego istnieją pewne problemy, które trzeba rozwiązać, aby można było ukończyć modele. Z pewnością nastąpi to już wkrótce, biorąc pod uwagę dynamikę rozwoju projektu Sextante. W dalszych pracach zamierzamy również automatycznie stosować symbolizację do wyników oraz przygotowywać w kompozytorze wydruków QGIS końcowe układy gotowe do eksportu i/lub druku. Po zakończeniu drugiego etapu i przeprowadzeniu wystarczającej liczby testów pozwalających zweryfikować uzyskane wyniki zamierzamy udostępnić model bezpłatnie i w sposób otwarty.
## Wnioski
Zbadane alternatywne rozwiązania okazały się bardzo wysokiej jakości, umożliwiając wykonywanie wszystkich operacji zalecanych w poradnikach technicznych Krajowego Urzędu Leśnego, pod wieloma względami wydajniej niż przy użyciu oprogramowania własnościowego. Jeśli chodzi o łatwość obsługi, zaobserwowano, że ten rodzaj oprogramowania nie jest w żadnym razie bardziej skomplikowany niż oprogramowanie własnościowe. Wymaga jedynie większej wiedzy technicznej o zaimplementowanych modelach i algorytmach, które jednak zapewniają większą swobodę, umożliwiając badanie i precyzyjne dostosowywanie modeli do każdej konkretnej sytuacji. Po kilku latach testów i stosowania w gminie Pinhel proces tworzenia map zagrożenia i ryzyka pożarów lasów wyłącznie przy użyciu otwartego oprogramowania jest już w pełni ugruntowany.

Fakt, że otwarte oprogramowanie opiera się na standardach i obsługuje większość otwartych formatów danych, zapewnia pełną interoperacyjność między programami, pozwalając użytkownikowi wybrać w danej chwili najodpowiedniejszy z nich. Choć nasza propozycja wskazuje konkretny zestaw programów, nic nie stoi na przeszkodzie, aby zastąpić je dowolnymi alternatywami z szerokiej oferty wolnego i otwartego oprogramowania geoprzestrzennego. QGIS coraz wyraźniej jawi się jednak jako najbardziej kompletne, stabilne i łatwe w użyciu rozwiązanie FOSS4G, a zarazem najbardziej dynamicznie rozwijany projekt, w którym szybko poprawia się błędy i niemal codziennie wdraża nowe wtyczki, dodające funkcje przeznaczone dla najróżniejszych dziedzin działalności.
## Autor
<figure>
<img src="../images/portugal_pinhelaut.png" class="align-left" height="200" alt="portugal_pinhelaut.png" />
<figcaption>Pedro Venâncio</figcaption>
</figure>

Pedro Venâncio ma stopień B.Sc. z geologii, ukończył studia podyplomowe z wolnego oprogramowania i uzyskał stopień M.Sc. z systemów informacji geograficznej. Pracował jako badacz w Centrum Geofizyki Uniwersytetu w Coimbrze oraz w Krajowym Laboratorium Inżynierii Lądowej, a obecnie odpowiada za dział kartografii i systemów informacji geograficznej w gminie Pinhel.

{{<content-end >}}
