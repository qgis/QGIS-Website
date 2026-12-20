---
HasBanner: false
archived: false
date: '2025-06-08'
draft: false
featured: true
section: projekt
sidebar: true
thumbnail: images/portugal_trees_inventory3.webp
title: Wykorzystanie QGIS i Mergin Maps do inwentaryzacji drzew miejskich w Portugalii
type: case-study

---
{{<content-start >}}
# Wykorzystanie QGIS i Mergin Maps do inwentaryzacji drzew miejskich w Portugalii
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>08 czerwca 2025</span>
</p>

NaturalGIS \[<https://www.naturalgis.pt>\] to portugalska firma specjalizująca się w systemach informacji geograficznej (GIS), ze szczególnym uwzględnieniem technologii QGIS i PostGIS. Jej główna działalność obejmuje wsparcie techniczne, szkolenia i tworzenie rozwiązań GIS na zamówienie, w tym platform WebGIS i wtyczek QGIS.

Mergin Maps \[<https://merginmaps.com>\] to platforma danych geoprzestrzennych, która umożliwia zbieranie danych w terenie i ich synchronizację przy użyciu QGIS. Jej głównym zadaniem jest dostarczanie narzędzi do mobilnego kartowania w trybie offline i zespołowej pracy z GIS. Usługa jest szeroko wykorzystywana w monitoringu środowiska, telekomunikacji, rolnictwie czy zarządzaniu majątkiem.

W 2021 roku rząd Portugalii przyjął ustawę regulującą zarządzanie drzewami na obszarach miejskich, która zobowiązuje gminy do publikowania inwentaryzacji wszystkich drzew na publicznych terenach miejskich. NaturalGIS wykorzystuje QGIS Mergin Maps do prowadzenia prac terenowych w celu inwentaryzacji drzew miejskich w kilku portugalskich gminach (tj. Mação, Palmela, Lourinhã i Soure). Połączenie QGIS i Mergin Maps pozwala stworzyć własną strukturę danych dopasowaną do wymogów przepisów, a jednocześnie zapewnia uproszczony interfejs mobilny, dzięki któremu użytkownicy nietechniczni mogą zbierać dokładne dane terenowe.

<figure>
  <img src="../images/portugal_trees_inventory1.webp" class="align-right" alt="Prosty interfejs użytkownika sprawia, że Mergin Maps jest łatwy w obsłudze dla osób bez wiedzy technicznej" />
  <figcaption>Prosty interfejs użytkownika sprawia, że Mergin Maps jest łatwy w obsłudze dla osób bez wiedzy technicznej</figcaption>
</figure>

## Projektowanie zgodnej z przepisami inwentaryzacji drzew w QGIS
Przepisy wymagają zebrania następujących informacji o każdym drzewie na gruncie należącym do gminy:
- Gatunek lub inna szczególna klasa
- Wymiary (całkowita wysokość, średnica itp.)
- Przybliżony wiek
- Stan zdrowotny
- Geolokalizacja
- Powody objęcia ochroną (jeśli dotyczy)

Aby potwierdzić prawidłowe rozpoznanie drzew, wykonuje się również zdjęcia pnia, pędów, liści oraz ewentualnych owoców/szyszek. Zbiera się także dodatkowe dane, takie jak rodzaj gleby, w której posadzono drzewo, system nawadniania, wielkość korony, oznaki chorób/stresu lub uszkodzeń oraz inne informacje.

Projekt opracowano w QGIS, a dane przechowywano na własnym serwerze z wdrożoną wersją Mergin Maps Community Edition (CE), opublikowaną na licencji GNU AGPL-3.

W konfiguracji projektu wykorzystano widoczność warunkową oraz widżety załączników fotograficznych. Ze względu na dużą liczbę zdjęć, które należało zebrać w ramach projektu, użyto funkcji Mergin Maps ograniczającej pobieranie zdjęć na poszczególne urządzenia. Aby dodatkowo oszczędzać miejsce na urządzeniach, codziennie uruchamiano skrypt korzystający z narzędzi Mergin Maps CLI (interfejsu wiersza poleceń), który usuwał zdjęcia z projektu i zapisywał je na serwerze internetowym. Następnie link do zdjęcia zapisywano w przeznaczonym do tego polu w warstwie inwentaryzacyjnej, co umożliwiało podgląd zdjęcia w aplikacji.

<figure>
  <img src="../images/portugal_trees_inventory2.webp" class="align-right" alt="Formularze mobilne skonfigurowano w projekcie QGIS i przeniesiono do Mergin Maps" />
  <figcaption>Formularze mobilne skonfigurowano w projekcie QGIS i przeniesiono do Mergin Maps</figcaption>
</figure>

## Zbieranie danych zoptymalizowane pod kątem urządzeń mobilnych
W każdej gminie dane zbierały zespoły liczące 2-4 osoby prowadzące inwentaryzację. Zwykle mogły one zbierać dane o średnio około 150 drzewach dziennie. Interfejs Mergin Maps zoptymalizowany pod kątem urządzeń mobilnych ułatwiał użytkownikom bez przygotowania technicznego szybkie opanowanie metod zbierania danych.

Po zebraniu danych do wstępnej inwentaryzacji zespół w ramach przekazywania projektu szkolił lokalny zespół gminny w zarządzaniu projektem w QGIS i aktualizowaniu danych w aplikacji w miarę potrzeb. Wykorzystanie QGIS i Mergin Maps w tym projekcie zapewniło możliwość dokładnego i terminowego zebrania danych do inwentaryzacji drzew.

<figure>
  <img src="../images/portugal_trees_inventory3.webp" class="align-right" alt="Projekt QGIS wykorzystany do inwentaryzacji" />
  <figcaption>Projekt QGIS wykorzystany do inwentaryzacji</figcaption>
</figure>

## Autor
Giovanni Manghi, licencjat biologii, jest współwłaścicielem i dyrektorem ds. technologii w firmie NaturalGIS z siedzibą w Évorze w Portugalii.

{{<content-end >}}
