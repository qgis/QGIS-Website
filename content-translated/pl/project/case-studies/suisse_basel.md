---
HasBanner: false
archived: true
date: 2010-06-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/suisse_basel1.jpg
title: QGIS —— interesujące narzędzie do opracowywania koncepcji planowania leśnego
  na poziomie lokalnym i regionalnym
type: case-study

---
{{<content-start >}}
# QGIS —— interesujące narzędzie do opracowywania koncepcji planowania leśnego na poziomie lokalnym i regionalnym
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 czerwca 2010</span>
</p>

Lasy pokrywają niemal 35% powierzchni Szwajcarii. Zmieniające się wymagania wobec lasów i zła sytuacja finansowa przedsiębiorstw leśnych w Szwajcarii doprowadziły około piętnastu lat temu do opracowania nowej koncepcji planowania leśnego. Koncepcja ta wprowadziła wyraźne rozróżnienie między planowaniem na poziomie władz a planowaniem na poziomie właścicieli1. Jako nowe biuro planowania leśnego guaraci działa przede wszystkim w regionie Bazylei (Szwajcaria) na obu wspomnianych poziomach planowania. Niniejsze studium przypadku omawia wykorzystanie QGIS na poziomie właściciela lasu. Na tym poziomie do opracowania planu urządzenia lasu wymagany jest prosty, dynamiczny i kompatybilny system informacji geograficznej. Plan ten obejmuje około 1000 ha lasów, będzie obowiązywał przez około 20 lat i jest wdrażany przez lokalnego zarządcę lasu. Obszar znajduje się w regionie Bazylei (zob. Mapy Google).
## Jak wykorzystano QGIS
W całym procesie planowania QGIS wykorzystano do następujących czterech zadań:
- Import istniejących danych. Dane obejmują mapy podkładowe z georeferencją (\*.tif) oraz pliki Shapefile z poligonami, liniami i punktami. Wizualizacja istniejących danych tematycznych (na przykład zasobów wód podziemnych i wody pitnej, stref ochrony przyrody) jest ważna w codziennej pracy zarządcy lasu.
- Digitalizacja. Zabiegi leśne zaplanowane przez zarządcę lasu zostały zdigitalizowane. Narzędzia digitalizacji w QGIS z zaawansowanymi ustawieniami przyciągania są bardzo przydatne i przyjazne dla użytkownika. Wtyczka „Tekst rozdzielany” umożliwiła import dodatkowych tabel danych.
- Analiza. Obliczono powierzchnie poszczególnych kategorii zabiegów. Na podstawie wybranych obiektów liniowych, takich jak tory kolejowe czy drogi, wyznaczono za pomocą bufora odpowiednie lasy ochronne.
- Drukowanie i eksport. Kompozytor wydruków posłużył do przygotowania układu mapy. Mapę wyeksportowano do plików PDF i plików graficznych.

<figure>
<img src="../images/suisse_basel1.jpg" class="align-right" alt="suisse_basel1.jpg" />
<figcaption>Fragment mapy zabiegów leśnych</figcaption>
</figure>

## Wnioski
QGIS jest interesującym narzędziem zarówno dla małych biur planistycznych, takich jak guaraci, jak i dla zarządców oraz właścicieli lasów. Można go wykorzystywać w pracy zawodowej, a przedstawiony wynik doceniły wszystkie zaangażowane strony. Do wspomnianych zadań obecna wersja QGIS 1.4 „Enceladus” oferuje wszystkie niezbędne narzędzia GIS. Najważniejszymi zaletami QGIS są intuicyjny interfejs użytkownika i zgodność z różnymi formatami plików. Jest to idealne narzędzie do projektów, które z jednej strony opierają się na istniejących danych geograficznych, a z drugiej wymagają pozyskiwania nowych danych. Podręcznik użytkownika jest pomocny i łatwy do zrozumienia. Zarówno pod względem technicznym, jak i finansowym QGIS jest interesującą alternatywą dla innego oprogramowania GIS.
## Perspektywy
Podstawowe zadania związane z opracowaniem koncepcji zagospodarowania lasu można wykonać za pomocą wspomnianych podstawowych narzędzi GIS. Guaraci będzie nadal korzystać z QGIS do planowania gospodarki leśnej na poziomie właściciela lasu. Na podstawie doświadczeń z przedstawionego projektu QGIS można również polecić do opracowywania koncepcji zagospodarowania lasu na poziomie władz lokalnych. Większe i bardziej złożone projekty, wymagające szczegółowych analiz, można by realizować, łącząc QGIS z serwerem przestrzennej bazy danych PostGIS. Nowe obszary pozyskiwania drewna, a także rezerwaty leśne i strefy ochronne można łatwo digitalizować. Miejmy nadzieję, że właściciele i zarządcy lasów będą coraz częściej wykorzystywać potencjał QGIS również do corocznego planowania oraz dokumentowania swoich działań w lasach.
## Autor
<figure>
<img src="../images/suisse_baselaut.jpg" class="align-left" height="200" alt="suisse_baselaut.jpg" />
<figcaption>Raphael Häner</figcaption>
</figure>

Artykuł nadesłał w czerwcu 2010 roku Raphael Häner. Jest dyplomowanym inżynierem leśnictwa ETH Zürich w Szwajcarii, a w 2009 roku założył jednoosobową firmę guaraci.

{{<content-end >}}
