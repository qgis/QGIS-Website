---
HasBanner: false
archived: true
date: 2011-04-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/suisse_uster1.png
title: Wykorzystanie QGIS w infrastrukturze danych przestrzennych miasta Uster
type: case-study

---
{{<content-start >}}
# Wykorzystanie QGIS w infrastrukturze danych przestrzennych miasta Uster
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 kwietnia 2011</span>
</p>

Miasto Uster korzysta z QGIS od 2007 roku. Zachęcone decyzją kantonu Solura o wykorzystaniu QGIS jako desktopowego systemu GIS w miejsce ArcView, Uster postanowiło również go wypróbować. Miasto włączyło się w dalszy rozwój aplikacji QGIS, proponując i testując nowe funkcje oraz wspierając finansowo prace rozwojowe. W zamian Uster otrzymuje szybko rozwijające się, niezależne od platformy rozwiązanie desktopowego GIS i WebGIS, wspierane przez światową społeczność użytkowników i programistów.

![](../images/suisse_uster1.png)

PostGIS/PostgreSQL służy jako centralna hurtownia danych przestrzennych. Inne bazy danych i źródła danych są replikowane do PostgreSQL w regularnych odstępach czasu za pomocą narzędzi takich jak OGR i FME. Początkowo QGIS służył głównie jako przeglądarka danych. Pierwszym użytkownikiem QGIS był rolnik, którego zadaniem było kontrolowanie deklaracji składanych przez miejscowych rolników w celu uzyskania dopłat rolnych. Później, wraz z udoskonalaniem narzędzi edycji i kompozytora wydruków, QGIS wprowadzono również jako edytor danych i platformę do publikowania map. Wraz z innymi szwajcarskimi użytkownikami QGIS (Solura, Thun i CDE (Uniwersytet w Bernie)) koordynujemy i finansujemy udoskonalanie tych narzędzi, a także niektóre usprawnienia symbolizacji opartej na danych, automatycznego etykietowania, obsługi atrybutów i formularzy.

![](../images/suisse_uster2.png)

Administracja miejska korzysta również z komercyjnego oprogramowania GIS: Autodesk Topobase do pozyskiwania i edycji danych katastralnych oraz danych o infrastrukturze kanalizacyjnej, a także GE Smallworld do zarządzania sieciami gazowymi, wodociągowymi i elektroenergetycznymi. Są to jednak systemy specjalistyczne, z których korzysta odpowiednio przeszkolony personel. Wszystkie pozostałe projekty GIS oraz przeglądanie wszystkich danych obsługuje QGIS.

W drugiej połowie 2010 roku przeprowadzono pierwsze testy QGIS Server. W 2011 roku wdrożyliśmy nowy system WebGIS oparty na serwerze WMS QGIS i GeoExt/OpenLayers jako kliencie internetowym. Głównym powodem decyzji o wykorzystaniu QGIS Server była znaczna oszczędność czasu dzięki ponownemu wykorzystaniu istniejących konfiguracji projektów QGIS Desktop, bez konieczności równoległego zarządzania konfiguracjami projektów internetowych. Dodatkowe zalety to bogaty zestaw ustawień symbolizacji i etykietowania oraz spójne renderowanie map w desktopowej aplikacji GIS i w WebGIS. Klienta internetowego QGIS można przetestować i używać pod adresem <http://gis.uster.ch/>

![](../images/suisse_uster3.png)

Obecnie QGIS jest wykorzystywany w następujących projektach GIS:
- przeglądanie danych dotyczących kanalizacji, integracja dodatkowych baz danych i bezpośredni dostęp do nagrań wideo z kanałów oraz protokołów inspekcji
- przeglądanie i edycja na potrzeby monitorowania oraz planowania środowiskowego i urbanistycznego systemów kanalizacyjnych i hydrologicznych (niem.: Genereller Entwässerungsplan)
- przeglądanie danych ewidencji podziemnego uzbrojenia terenu (sieci kanalizacyjne, wodociągowe, gazowe i elektroenergetyczne, później także telekomunikacyjne) (niem.: Leitungskataster)
- przeglądanie danych katastralnych i geodezyjnych
- przeglądanie i edycja gminnej inwentaryzacji chronionych obszarów przyrodniczych
- przeglądanie i edycja danych dotyczących planowania urbanistycznego i regionalnego
- przeglądanie i edycja danych o infrastrukturze drogowej
- przeglądanie statystyk generowanych bezpośrednio z bazy danych obecnych i byłych mieszkańców
- planowanie i wizualizacja na potrzeby planowania energetycznego (obszary zaopatrzenia w gaz, wykorzystanie ciepła ze ścieków, płytka geotermia, ciepłownie osiedlowe itp.)

Obecnie trwają prace nad kolejnymi projektami.

![](../images/suisse_uster4.png)

W 2007 roku nie było do końca jasne, w jakim tempie QGIS będzie dalej rozwijany i jak będzie się rozwijać zarówno wsparcie społeczności, jak i wsparcie komercyjne. Dziś można stwierdzić, że tempo rozwoju i ulepszenia wprowadzone przez społeczność QGIS przekroczyły nasze oczekiwania. Wsparcie społeczności oraz wsparcie komercyjne ze strony firm Sourcepole i Norbit jest doskonałe. Możemy komunikować się bezpośrednio z programistami, bez pośrednictwa zespołów zarządzania produktem czy sprzedaży. Programiści tych dwóch firm są również głównymi programistami projektu QGIS i doskonale znają jego kod.

Błędy są często naprawiane w ciągu kilku godzin lub dni od zgłoszenia, a nowe rozwiązania są wdrażane w krótkim czasie. Nowe funkcje można testować natychmiast po ich opracowaniu i udostępniać użytkownikom, gdy tylko ich jakość jest wystarczająco dobra dla użytkownika końcowego. Nie trzeba czekać na oficjalne wydania oprogramowania. Cenimy sobie swobodę wpływania na projekt i instalowania oprogramowania na dowolnej liczbie komputerów bez konieczności zarządzania licencjami. Z radością oczekujemy dalszej współpracy ze społecznością QGIS i firmami zapewniającymi nam wsparcie komercyjne na rzecz rozwoju projektu QGIS.
## Autor
<figure>
<img src="../images/suisse_usteraut.jpg" class="align-left" height="200" alt="suisse_usteraut.jpg" />
<figcaption>Andreas Neumann</figcaption>
</figure>

Artykuł przekazał w kwietniu 2011 roku dr Andreas Neumann, koordynator GIS w mieście Uster w Szwajcarii.

{{<content-end >}}
