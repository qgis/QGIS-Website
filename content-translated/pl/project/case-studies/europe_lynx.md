---
HasBanner: false
archived: true
date: 2015-02-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/europe_lynx1.png
title: Analiza siedlisk rysia w Karpatach Południowych
type: case-study

---
{{<content-start >}}
# Analiza siedlisk rysia w Karpatach Południowych
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 lutego 2015</span>
</p>

Studium przypadku, które ma pomóc studentom zrozumieć podstawy modelowania siedlisk dzikich zwierząt na podstawie otwartych danych.
## Wprowadzenie
Grupa studentów leśnictwa na studiach pierwszego stopnia na Uniwersytecie Zrównoważonego Rozwoju w Eberswalde (HNEE), po raz pierwszy mierząc się z zadaniem modelowania z wykorzystaniem GIS, przeprowadziła przegląd literatury dotyczącej przydatności siedlisk i zachowania rysia euroazjatyckiego (*Lynx lynx*). W ramach modułu „Zastosowanie GIS w zarządzaniu zasobami naturalnymi”, pod kierunkiem prof. Munda, studenci szybko odkryli złożoność tematu, zwłaszcza w odniesieniu do zdolności gatunków do przystosowania się do zmieniającego się środowiska. Ze względu na niewielką liczbę badań dotyczących siedlisk rysia po stronie rumuńskiej opublikowanych w języku angielskim kontynuowaliśmy projekt, opierając się wyłącznie na swobodnie dostępnych zbiorach danych i otwartym oprogramowaniu. Naszym celem było poznanie koncepcyjnych podstaw modelowania siedlisk, doskonalenie umiejętności korzystania z powszechnie stosowanych narzędzi QGIS oraz stworzenie w trakcie tych prac **podstawowego modelu eksperckiego**.
## Metodologia
Wszystkie zebrane dane przetworzono w QGIS 2.6 i 2.8, przekształcono do układu ETRS89 / ETRS-LAEA i zapisano zgodnie z dyrektywą INSPIRE, aby spełnić normy UE. Zdefiniowano ogólny **dyskretny indeks wag** i zastosowano go do wszystkich danych wejściowych.

<figure>
<img src="../images/europe_lynx1.png" alt="europe_lynx1.png" />
<figcaption>Rysunek 1: Przebieg prac — model ekspercki siedlisk rysia</figcaption>
</figure>

**Opis przebiegu prac**
- Obszar zainteresowania \[Etapy I -- II\]: Na podstawie obszarów wybranych parków narodowych, po dodaniu bufora o szerokości 10 kilometrów, utworzono minimalny prostokąt ograniczający \[α\] i przycięto go obrysem Dunaju (uzyskanym z danych Corine Land Cover 2006). W ramach wstępnego przygotowania do wszystkich dodatkowych danych zastosowano kolejne narzędzia przycinania \[β\] (rysunek 2)
- Model przydatności pokrycia terenu \[Etap IX\]: \[γ\] Dane wejściowe III i IV przekształcono do plików Shapefile za pomocą wbudowanej funkcji #Polygonize. Dane Corine Landcover (2006) poddano reklasyfikacji za pomocą kalkulatora pól, aby pogrupować klasy użytkowania terenu i przypisać im odpowiednie wartości indeksu. Podobnie przetworzono dane Hansen Forestcover (2000), wyodrębniając jedynie obszary o pokryciu równym lub większym niż 75 %. Podmodel IX utworzono za pomocą funkcji #Merge Shapes, łącząc III z IV, oraz funkcji #Rasterize

*Uwaga: Klasy pokrycia terenu pogrupowano według możliwego występowania rysia i działalności człowieka. Choć informacje dotyczące wartości pokrycia lasem pochodziły ze starszego okresu, włączono je, aby wskazać poprawę stanu siedlisk oraz przedstawić ogólny przykład łączenia zbiorów danych przestrzennych*
- Model przydatności siedliskowej \[Krok X\]: \[δ\] Na podstawie AsterDEM 2.0 \[VI\] wyznaczono wysokościowy wskaźnik przydatności i wraz ze wskaźnikiem gęstości zaludnienia \[V\] włączono go do końcowego modelu przydatności siedliskowej (rysunek 3) za pomocą narzędzia #Kalkulator rastra

```
    Cover Suitability Model * Population Density Index * Elevation Suitability Index
```
*Uwaga:Uznanie lasu (\>= 75 % pokrycia) za najbardziej odpowiednie siedlisko oraz wykorzystanie danych wysokościowych do obniżenia wartości wskaźnika powyżej przyjętej granicy lasu wiąże się koncepcyjnie z siedliskiem jeleniowatych jako głównej zdobyczy*
- Model potencjalnej dostępności terenu dla myśliwych \[Krok XI\]: Za pomocą narzędzia #Analiza terenu \[ε\] z danych NMT uzyskano warstwę nachylenia i połączono ją \[η\] z warstwą odległości od dróg, którą utworzono przez przetworzenie zrasteryzowanych danych o drogach z OSM za pomocą funkcji #Odległość rastrowa, a wartości wskaźnika przypisano za pomocą narzędzia #Reklasyfikacja wartości siatki

```
                          Slopelayer
    Road distance * ( 1 + ----------- )
                             100
```
- Model wartości ochronnej \[Krok XII\]: Jest wynikiem działania funkcji #Kalkulator rastra: (rysunek 4)

```
    (Habitat Suitability Model * Hunter Accessibility Model)
    --------------------------------------------------------
                           2
```
*Uwaga: Model dostępności terenu dla myśliwych ma wskazywać malejące prawdopodobieństwo dotarcia myśliwych na dany obszar wraz ze wzrostem odległości od dróg i nachylenia terenu*

<figure>
<img src="../images/europe_lynx2.png" alt="europe_lynx2.png" />
<figcaption>Rysunki 2, 3 i 4</figcaption>
</figure>

## Wnioski
Sądząc po wyniku końcowym (rysunek 3), wstępną analizę potencjalnych siedlisk można było uznać za wiarygodną i udaną, jednak co ważniejsze, samo podstawowe modelowanie okazało się mniej trudne, niż początkowo oczekiwano. Decyzja o dodaniu podmodelu dostępności terenu dla myśliwych pozwoliła nam uwzględnić dodatkowy wymiar oceny zagrożeń dla siedlisk, który można łatwo włączyć do istniejącego już scenariusza i wykorzystać do określenia potrzeb ochrony z uwzględnieniem np. rozwoju infrastruktury. Jednak niektórych kluczowych informacji o siedliskach, takich jak struktura lasu (uznanego przez nas za najbardziej odpowiednie siedlisko), nie można uzyskać z dostępnych zbiorów danych, co w połączeniu ze złożonym zachowaniem gatunku sprawia, że wynik należy traktować jako podstawowy i niepełny. Dodatkowe czynniki nieuwzględnione na tym etapie to śmiertelność na drogach, szorstkość terenu i szczegółowe dane o występowaniu zwierząt stanowiących zdobycz.

QGIS jest otwartym, swobodnie dostępnym oprogramowaniem, które w ostatnich latach znacznie się rozwinęło. Mamy bardzo pozytywne doświadczenia z integracją panelu narzędzi, umożliwiającego korzystanie z różnych narzędzi GRASS i SAGA nawet niedoświadczonym użytkownikom. Mimo częstego przechodzenia między różnymi wersjami nie wystąpiły żadne problemy ze zgodnością, a ogólny brak ograniczeń administracyjnych może być dużą zaletą podczas intuicyjnej pracy ze zbiorami danych. Z niecierpliwością czekamy na dalsze ulepszenia, zwłaszcza dotyczące zintegrowanego kreatora modeli.
## Odniesienia
- Kaczensky, P., Chapron, G.,von Avrx, M., Huber, D., Andrén, H. & Linnell, J. (grudzień 2012): Status, zarządzanie i rozmieszczenie dużych drapieżników w Europie. Dokument Komisji Europejskiej.
- Schadt, S., Revilla, E., Wiegand, T., Knauer, F., Kaczensky, P., Breitenmoser, U., Bufka, L., Cerveny, J., Koubek, P., Huber, T., Stanisa, C. & Trepl, L. (2002): Ocena przydatności krajobrazów Europy Środkowej do reintrodukcji rysia euroazjatyckiego. Artykuł w Journal of Applied Ecology.
- Salvatori, V. (2004): Obszary ochrony dużych drapieżników w Karpatach. Rozprawa doktorska.
- Podgórski, T., Schmidt, K., Kowalczyk, R. & Gulczyñska, A. (2008): Wybór mikrosiedlisk przez rysia euroazjatyckiego i jego konsekwencje dla ochrony gatunku. Acta Theriologica 53: 97--110.
- Boutros, D. (marzec 2002): Charakterystyka i ocena przydatności miejsc rozrodu rysia euroazjatyckiego (Lynx lynx). Raport KORA nr 12e, praca dyplomowa.

### Autorzy
Angela Dichte, Luca Ehrminger, Silvana Garcia Travesi Reyes, Tobias Hoppe i David Winger są studentami czwartego semestru studiów na kierunku międzynarodowe zarządzanie ekosystemami leśnymi (B.Sc.), Anne Gnilke studiuje natomiast leśnictwo niemieckie, a Henri Hiltunen jest studentem z wymiany z Uniwersytetu Nauk Stosowanych w Mikkeli w Finlandii. Prof. Mund od 2010 roku wykłada GIS i teledetekcję w HNE Eberswalde, a w ramach projektu zapewniał opiekę merytoryczną i wsparcie techniczne.

Aby uzyskać więcej informacji, prosimy o kontakt pod adresem Luca.Ehrminger(at)hnee.de, David.Winger(at)hnee.de lub z prof. dr. Janem-Peterem Mundem: Jan-Peter.Mund(at)hnee.de.

{{<content-end >}}
