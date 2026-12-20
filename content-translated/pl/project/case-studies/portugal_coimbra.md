---
HasBanner: false
archived: true
date: 2014-07-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/portugal_coimbra1.png
title: Wykorzystanie otwartych narzędzi do charakterystyki krajobrazu. Wtyczka LecosS
type: case-study

---
{{<content-start >}}
# Wykorzystanie otwartych narzędzi do charakterystyki krajobrazu. Wtyczka LecosS
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 lipca 2014</span>
</p>

Niniejsze studium przypadku powstało na podstawie końcowej wersji pracy ze studiów z zakresu systemów informacji geograficznej prowadzonych przez GeoPoint. Zaproponowaliśmy zbadanie krajobrazu za pomocą wtyczki Landscape Ecology (LecoS) w QGIS 2.01 Dufour. Badanie przeprowadzono w środkowej Portugalii, w gminie Coimbra, o łącznej powierzchni 31940ha i współrzędnych geograficznych 40°12\'11.84\" szerokości północnej, 8°24\'37.15\" długości zachodniej. W wyniku nowej reorganizacji administracyjnej gmina ta jest podzielona na 18 jednostek administracyjnych (freguesias), które w większości są obszarami miejskimi (rysunek 1).

<figure>
<img src="../images/portugal_coimbra1.png" class="align-left" alt="portugal_coimbra1.png" />
<figcaption>Położenie geograficzne gminy Coimbra.</figcaption>
</figure>

Charakterystykę krajobrazu przeprowadza się za pomocą wskaźników ilościowych opracowanych w ramach metryk krajobrazowych. Wskaźniki te służą następnie do opisu cech strukturalnych krajobrazu, dokumentowania zmian oraz ich relacji z występowaniem różnych gatunków lub grup gatunków (Turner et al, 2001;. Olsen et al, 2007;. Fidalgo et al. , 2009). Liczba metryk jest bardzo duża i można je obliczać na poziomie krajobrazu, klasy i płatu (Turner et al, 2001;. Fidalgo et al, 2009.). Metryki można obliczać na podstawie danych Corine Land Cover, danych o użytkowaniu terenu (COS 90 i COS2006) lub samodzielnie opracowanych map pokrycia terenu. Według Martina Junga (2012) Landscape Ecology Stistics (Lecos) to moduł QGIS służący do obliczania metryk krajobrazowych dla warstw rastrowych. Wynik może być dostępny w formacie CSV.
## Metody
Metryki krajobrazowe obliczono na podstawie danych Corine Land Cover (CLC) z lat 1990 i 2006. W tym celu konieczne było przekształcenie pokryć do formatu rastrowego o rozmiarze komórki 50x50 metrów. Wykorzystaliśmy narzędzie r.to.raster z modułu GRASS GIS, dostępne w panelu narzędzi przetwarzania, oraz pierwszy poziom klasyfikacji CLC. Po przekształceniu pokryć obliczyliśmy metryki we wtyczce Landscape Ecology (LecoS), korzystając z graficznego projektanta modeli (rysunek 2).

<figure>
<img src="../images/portugal_coimbra3.png" class="align-left" alt="portugal_coimbra3.png" />
<figcaption>Metryki krajobrazowe obliczone dla różnych lat (1990 i 2006).</figcaption>
</figure>

Obliczyliśmy powierzchnię pokrycia terenu, udział w krajobrazie, gęstość krawędzi, liczbę płatów, powierzchnię największego płatu, powierzchnię najmniejszego płatu , średnią odległość między płatami oraz efektywny rozmiar siatki (tabela 1). Jako miary różnorodności krajobrazu obliczono wskaźnik Shannona, równomierność oraz wskaźnik Simpsona.
## Wyniki
Analiza obliczonych metryk krajobrazowych wykazała, że w latach 1990–2006 wzrósł stopień ingerencji człowieka, a tym samym zwiększyła się fragmentacja form użytkowania terenu. Liczba płatów „Lasów i obszarów półnaturalnych” oraz „Obszarów rolnych” zmniejszyła się w latach 1990–2006 (tabela 1). Metryka ta może dostarczyć nam pewnych wskazówek dotyczących procesów ekologicznych wzmacniających lub osłabiających relacje między populacjami a siedliskami (Viana i Aranha, 2008). Na uwagę zasługuje również średnia odległość między płatami — miara pozwalająca zrozumieć stopień fragmentacji krajobrazu — oraz zmniejszenie powierzchni „Lasów i obszarów półnaturalnych” w latach 1990–2006 na rzecz wzrostu powierzchni „Terenów antropogenicznych” (tabela 1).

<figure>
<img src="../images/portugal_coimbra2.png" class="align-left" alt="portugal_coimbra2.png" />
<figcaption>Model do obliczania metryk krajobrazowych dla 1990 roku.</figcaption>
</figure>

W latach 1990–2006 różnorodność wzrosła, wiadomo jednak, że wynik ten jest bezpośrednio związany z przejściami między kategoriami pokrycia terenu, w szczególności z utratą „Obszarów rolnych” oraz „Lasów i obszarów półnaturalnych”. Podobnie było z równomiernością.
## Wnioski
Za pomocą wtyczki LecoS udało się wyznaczyć metryki krajobrazowe i stwierdzić, że badany obszar boryka się z problemem fragmentacji wynikającym z dużego stopnia ingerencji człowieka. QGIS okazał się dość intuicyjny i bardzo praktyczny w obliczaniu metryk krajobrazowych, bez żadnych ograniczeń. Jest to rzeczywiście solidne i użyteczne rozwiązanie w porównaniu z oprogramowaniem własnościowym. W przyszłości zamierzamy zastosować tę metodę na obszarach, na których występują problemy z gatunkami inwazyjnymi, aby zbadać ich zachowanie w krajobrazie.
## Odniesienia
- Fidalgo, B., R. Salas, i in. (2009). \"Szacowanie różnorodności roślin w zalesionym krajobrazie mozaikowym: rola cech krajobrazu, siedlisk i płatów.\" Revista Latinoamericana de Recursos Naturales 5 (2): 65-73.
- Viana, Hélder; Aranha, José (2008) - Badanie zmian pokrycia terenu w Parku Narodowym Peneda-Gerês (1995 i 2007). Analiza czasowa wzorców przestrzennych i ilościowa ocena struktury krajobrazu. X Spotkanie Użytkowników Systemów Informacji Geograficznej, 14 do 16 maja 2008 -- Oeiras.
- Martin Jung (2012) LecoS - Wtyczka QGIS do analiz statystycznych z zakresu ekologii krajobrazu, <http://plugins.qgis.org/plugins/LecoS>.
- Olsen, L., V. Dale, i in. (2007). \"Wzorce krajobrazowe jako wskaźniki zmian ekologicznych w Fort Benning, Georgia, USA.\" Landscape and urban planning 79: 137-149.
- Turner, M. G., R. Gardner, i in. (2001). Ekologia krajobrazu w teorii i praktyce: wzorzec i proces. Nowy Jork.

## Autorzy
<figure>
<img src="../images/portugal_coimbra4.png" class="align-left" alt="portugal_coimbra4.png" />
<figcaption>André Duarte</figcaption>
</figure>

Artykuł nadesłał w lipcu 2014 roku André Duarte. Uzyskał tytuły inżyniera i magistra w dziedzinie zasobów leśnych w Escola Superior Agrária de Coimbra. Ukończył kształcenie w zakresie systemów informacji geograficznej w Geopoint. Obecnie współpracuje z Grupo Portucel Soporcel.

{{<content-end >}}
