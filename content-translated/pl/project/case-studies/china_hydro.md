---
HasBanner: false
archived: false
date: 2015-01-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/china_hydro1.jpg
title: Tworzenie w QGIS wyników podobnych do uzyskiwanych w arcHYDRO
type: case-study

---
{{<content-start >}}
# Tworzenie w QGIS wyników podobnych do uzyskiwanych w arcHYDRO
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 stycznia 2015</span>
</p>

Pracuję w firmie urbanistycznej w Chinach. Często trudno jest zaprojektować odpowiednie rozwiązania w zakresie ochrony środowiska, ponieważ typowe źródła danych mogą być objęte tajemnicą państwową lub mogą w ogóle nie istnieć. Często zleca się nam przygotowanie projektów bez odpowiednich danych pomiarowych. Ponadto zwykle brakuje czasu na przeprowadzenie rzetelnych badań. Mam wykształcenie w zakresie urbanistyki, z dodatkową specjalizacją w naukach o środowisku.

![](../images/china_hydro1.jpg)

Zadanie polegało na zaplanowaniu parku ochrony przyrody po chińskiej stronie rzeki Ili, która dostarcza 80% wody do jeziora Bałchasz. Wolne i otwarte oprogramowanie GIS + otwarte zasoby danych GIS + edukacja w zakresie wolnego i otwartego GIS miały kluczowe znaczenie dla odtworzenia i modelowania procesów hydrologicznych i ekologicznych niezbędnych do rzetelnego planowania ochrony przyrody. Jako osobie niebędącej naukowcem, bez wcześniejszego przeszkolenia ani doświadczenia, nie udałoby mi się tego zrobić bez wszystkich trzech elementów. Moja firma nie zapłaciła i nie zamierzała zapłacić za zakup oprogramowania GIS potrzebnego do uruchomienia arcHYDRO, będącego standardem branżowym.

![](../images/china_hydro2.jpg)
## Przebieg prac
Metodą prób i błędów udało mi się uzyskać w QGIS wyniki podobne do tych z arcHYDRO. Zacząłem od NMT USGS Hydrosheds, który przekształciłem w powierzchnię interpolowaną metodą regularyzowanego splajnu z naprężeniem, korzystając z funkcji GRASS dostępnych w QGIS i ze szkolenia prowadzonego przez Helenę Mitsovą. Powierzchnię RST przeanalizowałem, aby wyznaczyć zlewnie i ścieżki spływu, a następnie poprawiłem topologię uzyskanych danych wektorowych w QGIS, aby utworzyć sieć hydrologiczną, a także zbudować tabele atrybutów.

![](../images/china_hydro3.jpg)

Ciekom w tej sieci nadano rzędy według klasyfikacji Hortona i Hacka za pomocą rozszerzenia r.stream w GRASS. Następnie wygenerowano siatkę odległości do odpływu i przeanalizowano ją za pomocą statystyk strefowych, aby znaleźć najdalszy punkt. W kolejnym kroku użyto r.drain w GRASS do wyznaczenia linii czasu koncentracji. Na koniec za pomocą v.net w GRASS zbudowano sieć punktów odpływu, ścieżek spływu, ścieżek TOC i HMDP dla każdej zlewni. W tym toku pracy nieocenione okazało się narzędzie QGIS do przypisywania atrybutów według lokalizacji.

![](../images/china_hydro4.jpg)

Po ukończeniu podstawowej sieci hydrologicznej wykorzystałem bazę danych gleb FAO ONZ wraz ze złączeniami tabel do sklasyfikowania gleb. Następnie za pomocą funkcji zapytań w QGIS przekształciłem klasyfikację gleb FAO w klasyfikację USDA. Pobrana wcześniej siatka USGS ETM7+ została sklasyfikowana za pomocą i.cluser i r.maxlik w GRASS, tworząc siatkę NLCD. Za pomocą tabel reklasyfikacji przekształciłem pokrycie terenu w siatkę wartości współczynnika n Manninga dla spływu powierzchniowego. Na koniec zapisałem tabelę przyporządkowań w r.mapcalc i połączyłem siatki gleb oraz pokrycia terenu, uzyskując wartości parametru CN według NRCS TR-55 zgodnie z metodyką arcHYDRO.

![](../images/china_hydro5.jpg)

Aby utworzyć siatki opadów, przeprowadziłem analizę statystyczną tabel GHCN w celu określenia wysokości opadów miarodajnych o okresach powtarzalności 1,2,5,10,50,100 lat. Następnie pobrałem bezpłatną przykładową siatkę PRISM dla Chin i, zakładając relację liniową, przeliczyłem średnie wartości w komórkach na wartości maksymalne, aby utworzyć siatki maksymalnego natężenia opadów.
## Wnioski
Zacząłem używać QGIS z desperacji, ponieważ nie miałem dostępu do arcMAP, ale teraz już nigdy nie chcę do niego wracać. Warto poświęcić czas na naukę wolnego i otwartego oprogramowania, ponieważ można z niego korzystać w każdej kolejnej pracy. Połączenie GRASS, QGIS i PostGIS zapewnia pełną funkcjonalność drogich systemów GIS. Dostępne materiały edukacyjne online były równie cenne jak samo oprogramowanie. Udało mi się nauczyć obsługi QGIS na tyle szybko, by zrealizować świetny projekt w dynamicznych warunkach rzeczywistej pracy w branży.
## Autor
<figure>
<img src="../images/china_hydro6.jpg" class="align-left" height="220" alt="china_hydro6.jpg" />
<figcaption>Robert Ward</figcaption>
</figure>

Robert Ward jest urbanistą i analitykiem GIS w Parsons Brinkerhoff, pracującym na styku zaawansowanych technologii i sztuki wysokiej. Wykładał na Uniwersytecie Tongji i Autodesk University. Interesuje się modelowaniem hydrologicznym i hydraulicznym opartym na GIS, modelowaniem ekologii krajobrazu, wyceną ekosystemów, modelowaniem transportu oraz wizualizacją projektów z wykorzystaniem GIS.

{{<content-end >}}
