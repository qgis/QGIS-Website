---
HasBanner: false
archived: true
date: 2011-01-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/australia_queens1.jpg
title: QGIS i GRASS w tworzeniu map zagrożenia pożarami buszu przez samorządy
type: case-study

---
{{<content-start >}}
# QGIS i GRASS w tworzeniu map zagrożenia pożarami buszu przez samorządy
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 stycznia 2011</span>
</p>

## Wprowadzenie
Rada Regionu Southern Downs (SDRC) to małej lub średniej wielkości jednostka samorządu lokalnego w południowo-wschodniej części stanu Queensland w Australii. Obszar podlegający radzie, głównie jego południowa część, cierpi z powodu rozległych pożarów buszu. Pożary te stanowią realne i aktualne zagrożenie dla mieszkańców i właścicieli gruntów w regionie Southern Downs i już spowodowały straty w ludziach i mieniu.

Projekt ten pozwoli radzie i mieszkańcom regionu lepiej zrozumieć ryzyko i podejmować trafniejsze decyzje w przyszłości.

![](../images/australia_queens1.jpg)
## Projekt
Ponieważ pożary buszu są problemem nie tylko dla SDRC, lecz także dla całego stanu Queensland, rząd stanowy wymaga od każdego samorządu lokalnego określenia zagrożenia pożarami buszu na swoim obszarze zgodnie ze Stanową polityką planowania 1/03 „Łagodzenie negatywnych skutków powodzi, pożarów buszu i osuwisk” \[1\]. Tego rodzaju zadanie zwykle zlecono by konsultantom, jednak rada wykonała je samodzielnie, korzystając z połączenia QGIS i GRASS.

Część projektu związaną z GIS podzielono na 6 głównych etapów
- Ocena i kartowanie nachylenia terenu
- Ocena i kartowanie ekspozycji stoków
- Ocena i kartowanie roślinności
- Łączenie ocen w celu określenia stopnia zagrożenia pożarami buszu
- Weryfikacja terenowa i ocena jakościowa
- Mapy końcowe

## Wykorzystanie QGIS i GRASS
![](../images/australia_queens2.jpg)

Wybrano QGIS z wtyczką GRASS, ponieważ zapewniał narzędzia potrzebne do wykonania zadania, a współpraca między QGIS i GRASS ułatwiała przetwarzanie map rastrowych i prezentowanie ich użytkownikom w zrozumiały sposób. SDRC używa MapInfo jako głównego systemu GIS, jednak dodatki do MapInfo nie oferowały tak dużych możliwości przetwarzania rastrów jak GRASS GIS.

Za pomocą wtyczki GRASS w QGIS zaimportowano do GRASS warstwice o cięciu 5 metrów dla całego regionu, a następnie przekształcono je w rastrową mapę warstwic za pomocą r.surf.contour. Następnie na podstawie rastrowej mapy warstwic wygenerowano mapy nachylenia i ekspozycji za pomocą r.slope.aspect. Różnym zakresom nachylenia i ekspozycji przypisano kategorie i nadano im punktową ocenę zagrożenia. Obszarom pokrytym roślinnością również przypisano różne oceny zagrożenia. Wszystkie wynikowe mapy rastrowe połączono następnie za pomocą mapcalc i nadano im końcową punktową ocenę zagrożenia. Oceny te dzieli się następnie na trzy główne kategorie: wysokie; średnie; i niskie.

Ostatnim etapem procesu była weryfikacja terenowa przeprowadzona przez wiejską straż pożarną. Po zakończeniu weryfikacji użyto QGIS do wydrukowania ostatecznych map do prezentacji.

Ponieważ wszystkie polecenia GRASS można uruchamiać z wiersza poleceń, zapisano wszystkie polecenia potrzebne do wygenerowania map zagrożenia pożarami buszu — w celach dokumentacyjnych oraz na wypadek, gdyby w przyszłości trzeba było ponownie wygenerować te mapy.
## Wnioski
Ogólnie rzecz biorąc, praca z QGIS i wtyczką GRASS była bardzo udana i przyniosła świetne wyniki samorządowi, który samodzielnie opracował mapy zagrożenia pożarami buszu. Wtyczka GRASS zapewnia bardzo łatwy w obsłudze interfejs do GRASS w QGIS. Ponieważ QGIS natywnie obsługuje otwieranie rastrów w formacie GRASS, integracja przebiega bardzo płynnie, a tworzenie map jest łatwe.

Projekt otrzymał wyróżnienie w stanowym konkursie planistycznym Planning Institute of Australia w Queensland w 2010 roku \[2\]
## Odniesienia
- \[1\] <http://www.emergency.qld.gov.au/publications/spp/>
- \[2\] <http://digital.crowtherblayne.com.au/default.aspx?xml=crowther_pia.xml>

## Autor
<figure>
<img src="../images/australia_queensaut.jpg" class="align-left" height="200" alt="australia_queensaut.jpg" />
<figcaption>Nathan Woodrow</figcaption>
</figure>

Artykuł nadesłał w styczniu 2011 roku Nathan Woodrow. Nathan jest specjalistą GIS w samorządzie regionu Southern Downs i studiuje nauki geoprzestrzenne w ramach programu associate degree na University of Souther Queensland

{{<content-end >}}
