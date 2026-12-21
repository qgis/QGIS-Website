---
author: 'Prof. Alberto Vázquez i Mauro Novara '
categories:
- Studia przypadków
date: '2011-09-01'
description: 'W naszym regionie, argentyńskiej Patagonii, mamy bardzo niewiele materiałów
  na temat zastosowania GIS w szkole średniej do budowania wiedzy geograficznej jako
  sposobu radzenia sobie z problemami przestrzennymi i środowiskowymi. '
draft: 'true'
heroImage: ''
tags:
- edukacja
- argentyna
- studium-przypadku
- przykłady-zastosowań
thumbnail: argentinia_thumbnail.png
title: 'QGIS w szkole średniej: miejskie tereny zieleni w nadmorskim mieście Rada
  Tilly, w prowincji Chubut w Argentynie'
type: showcase/case-studies

---
{{<content-start classes="notification is-light" >}}
## Wprowadzenie
W naszym regionie, argentyńskiej Patagonii, mamy bardzo niewiele informacji o zastosowaniu GIS w szkole średniej do budowania wiedzy geograficznej jako sposobu radzenia sobie z problemami przestrzennymi i środowiskowymi. Analiza miejskich terenów zieleni w nadmorskiej miejscowości Rada Tilly przeprowadzona w QGIS ma pokazać metodykę ćwiczenia szkolnego, które może znaleźć szerokie zastosowanie w kształtowaniu myślenia geograficznego uczniów klasy 12. szkoły im. Abrahama Lincolna.

Zaczęliśmy od obserwacji (inwentaryzacji), digitalizując bloki katastralne i tereny zieleni (korony drzew) na podstawie obrazów satelitarnych z Google Earth. W ramach wprowadzenia teoretycznego prowadziliśmy wykłady o projektowaniu kartograficznym, odczytywaniu i interpretacji obrazów satelitarnych, a zwłaszcza o analizie lokalizacji, aby porównać powierzchnię miejskich terenów zieleni przypadającą na mieszkańca nadmorskiej miejscowości Rada Villa (w m^2^) z wartościami sugerowanymi przez Światową Organizację Zdrowia, WHO (minimum 9 m^2^ terenów zieleni na osobę na obszarach miejskich).
## O projekcie
Głównym celem przedsięwzięcia było zapoznanie uczniów klasy 12. z implementacją GIS jako narzędzia służącego optymalizacji i usprawnieniu zarządzania informacją przestrzenną oraz wspieraniu procesu podejmowania decyzji.

**Cele szczegółowe:**
- Zgłębienie przez uczniów lokalnego problemu (terenów zieleni w Rada Tilly w odniesieniu do proponowanych przez WHO 9 m^2^ na mieszkańca) z perspektywy geograficznej za pomocą narzędzi GIS.
- Wykorzystanie GIS jako narzędzia technicznego do weryfikacji hipotez społeczno-przestrzennych.
- Sprawdzenie możliwości pozyskiwania, przetwarzania, przechowywania, analizy, odzyskiwania i aktualizacji danych przestrzennych za pomocą wolnego i otwartego oprogramowania QGIS.

**Metodyka:**

Przy realizacji projektu stosowaliśmy następującą metodykę:
- Zajęcia praktyczne i teoretyczne; głównie na temat korzystania z QGIS oraz korzyści płynących z miejskich terenów zieleni i ich znaczenia dla przestrzeni.
- Modelowanie kartograficzne, definiowanie warstw wektorowych, tworzenie baz danych GIS.
- Prace terenowe (rejestracja danych o drzewach i ich lokalizacji GPS).
- Wektoryzacja miejskich kwartałów ewidencyjnych i koron drzew na podstawie obrazu z Google Earth (GeoEye). Aby uwzględnić liczbę mieszkańców w poszczególnych kwartałach ewidencyjnych, przyjęliśmy średnio 4 mieszkańców na działkę.
- Prezentacja wyników za pomocą map tematycznych.

![Tabela atrybutów warstwy wektorowej „kwartały”](argentinia_chubut1.png)
## Wnioski
Przyjmując średnio 4 mieszkańców na działkę ewidencyjną, oszacowaliśmy, że obecna (2010) liczba ludności miejskiej Rada Tilly sięgałaby około 9.600 mieszkańców. Osoby te mieszkają w 209 kwartałach zajmujących 157.6 hektarów. Średnia gęstość zaludnienia wynosiłaby 61 mieszkańców na hektar.

Łączna powierzchnia zinwentaryzowanych terenów zieleni sięga 150.736 m^2^ (15 hektarów). Możemy zatem uznać, że powierzchnia zieleni przypadająca na mieszkańca na badanym obszarze wynosi 15.7 m^2^ (wartość sugerowana przez WHO to 9 m^2^ zieleni na mieszkańca). Wartość ta świadczy o bardzo korzystnej sytuacji pod względem korzyści środowiskowych, jakie drzewa zapewniają mieszkańcom tego nadmorskiego miasta.

![Rozmieszczenie miejskich terenów zieleni (kolor zielony) i gęstość zaludnienia w podziale na kwartały zabudowy (od bieli do brązu) w nadmorskim mieście Rada Tilly, w prowincji Chubut w Argentynie.](./images/argentinia_chubut2.png){.align-right}

Choć projekt był ćwiczeniem dydaktycznym w szkole średniej, bardzo cenimy wyniki inwentaryzacji uzyskane za pomocą QGIS. Uczniowie pracowali z pełną naukową rzetelnością i powagą, wykazując się opanowaniem zarówno tematyki (miejskie tereny zieleni), jak i narzędzia (QGIS). Było to bardzo wzbogacające doświadczenie dla nich, a także dla zaangażowanej kadry nauczycielskiej.

Po doświadczeniach z projektu możemy zapewnić, że QGIS, będący wolnym i otwartym oprogramowaniem, jest szczególnie godną polecenia alternatywą do szybkiego i sprawnego pozyskiwania, przetwarzania, przechowywania, analizy, odzyskiwania i aktualizacji danych przestrzennych. Oprogramowanie wywarło na nas tak pozytywne wrażenie, że zaczniemy używać QGIS na naszych zajęciach uniwersyteckich, zastępując dotychczas używane własnościowe oprogramowanie GIS.
## Autorzy
Artykuł nadesłali we wrześniu 2011 roku Mauro Novara i Alberto Vázquez z Argentyny.

![Mauro Novara](argentinia_chubutaut1.png)

Mauro Novara jest profesorem prowadzącym kurs systemów informacji o terenie. Wykładowca i badacz na Narodowym Uniwersytecie Patagonii San Juan Bosco, na Wydziale Nauk Humanistycznych i Społecznych, w Katedrze Geografii. Comodoro Rivadavia, prowincja Chubut, Argentyna.

![Alberto Vázquez](argentinia_chubutaut2.png)

Prof. Alberto Vázquez jest asystentem dydaktycznym na kursie systemów informacji o terenie. Narodowy Uniwersytet Patagonii San Juan Bosco, Wydział Nauk Humanistycznych i Społecznych. Katedra Geografii. Comodoro Rivadavia, prowincja Chubut, Argentyna.

{{<content-end >}}
