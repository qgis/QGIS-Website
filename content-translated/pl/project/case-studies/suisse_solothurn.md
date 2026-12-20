---
HasBanner: false
archived: true
date: 2009-05-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/suisse_solothurn1.png
title: QGIS w zestawie oprogramowania FOSSGIS administracji kantonu Solura w Szwajcarii
type: case-study

---
{{<content-start >}}
# QGIS w zestawie oprogramowania FOSSGIS administracji kantonu Solura w Szwajcarii
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 maja 2009</span>
</p>

![](../images/suisse_solothurn1.png)

Kanton Solura zapewnia usługi i infrastrukturę 250,000 mieszkańców. W 2001 roku parlament kantonu zdecydował o przejściu z systemu Windows na Linux. Powodem była chęć uniezależnienia się od jednego dostawcy, wspierania wolnej przedsiębiorczości i obniżenia kosztów licencji. W rezultacie wydział SO!GIS kantonu Solura zaczął zaspokajać potrzeby ponad 3500 pracowników w zakresie GIS, stosując strategię FOSSGIS.

Pierwszym krokiem było wdrożenie UMN MapServer i stworzenie SO!MAP — łatwego w obsłudze klienta WebGIS dla wszystkich 3500 pracowników. Drugim krokiem było przeniesienie wszystkich naszych danych geoprzestrzennych z plików Shapefile do silnika przestrzennej bazy danych PostGIS. Wdrożenie było bardzo udane, ale brakowało łatwego w obsłudze desktopowego oprogramowania GIS.

Po ocenie różnych desktopowych programów GIS zdecydowaliśmy się w 2006 roku zastąpić ESRI ArcInfo i ArcView3 oprogramowaniem QGIS w połączeniu z GRASS.

O decyzji zadecydowały następujące czynniki:
- Ponieważ korzystaliśmy z desktopowego oprogramowania GIS w środowisku serwera terminali Linux, Java nie wchodziła w grę.
- Organizacja projektu w ramach OSGeo
- Graficzny interfejs użytkownika przetłumaczony na język niemiecki
- Dokumentacja napisana w języku niemieckim
- Aktywny programista (Marco Hugentobler) w pobliżu Solothurn w Szwajcarii.
- Mogliśmy zlecić Marcowi Hugentoblerowi zaimplementowanie brakujących funkcji, takich jak digitalizacja i tworzenie kompozycji map.
- Tworzenie aplikacji i wtyczek w Pythonie
- Rosnąca społeczność użytkowników
- Bardzo aktywna społeczność programistów
- Niezależność od jednego systemu operacyjnego

## Gdzie używamy QGIS
W przeciwieństwie do interaktywnych map udostępnianych przez UMN MapServer desktopowy system GIS musi zapewniać elastyczny wgląd w dane geoprzestrzenne kantonu Solothurn. Z QGIS Desktop korzysta w codziennej pracy ponad 50 użytkowników. Wielu z nich nie jest jednak ekspertami GIS. Chcą wizualizować i/lub pozyskiwać dane geoprzestrzenne za pomocą intuicyjnego interfejsu użytkownika.

Jedną z najważniejszych kwestii związanych z desktopowym systemem GIS jest pytanie: \"Jak uzyskać potrzebne mi informacje z repozytorium geodanych PostGIS?\". Ponieważ nasi użytkownicy końcowi nie znają modeli danych ani struktur naszej przestrzennej bazy danych, udostępnienie im bezpośredniego połączenia z bazą danych PostGIS nie wchodziło w grę. Mamy bazę metadanych o nazwie \'SO!DATA\', która przechowuje opisy wszystkich danych produkcyjnych.

SO!DATA zawiera inwentaryzację modeli danych w formie czytelnej dla człowieka, a użytkownik niebędący ekspertem GIS może korzystać z tej bazy danych, aby znaleźć potrzebne informacje.

<figure>
<img src="../images/suisse_solothurn2.png" class="align-right" alt="suisse_solothurn2.png" />
<figcaption>Wtyczka "SO!GIS Layer" opracowana w kantonie Solothurn</figcaption>
</figure>

Aby użytkownicy końcowi nie musieli bezpośrednio obsługiwać połączeń z PostGIS ani okien dialogowych wyboru tabel, opracowano wtyczkę w języku Python. Wtyczka nosi nazwę \"SO!GIS Layer\" (zob. rysunek 1). Łączy się z repozytorium PostGIS SO!GIS, pobiera z SO!DATA informacje o wszystkich opublikowanych warstwach danych geoprzestrzennych i udostępnia użytkownikowi graficzny interfejs do wyszukiwania potrzebnych warstw danych. Dzięki tej infrastrukturze nasi użytkownicy są zadowoleni —— mogą na swój sposób przygotować się do geoprzetwarzania, edycji i komponowania map.

<figure>
<img src="../images/suisse_solothurn3.png" class="align-right" alt="suisse_solothurn3.png" />
<figcaption>Wtyczka "SO!GIS Suche" opracowana w kantonie Solothurn</figcaption>
</figure>

Kolejna potrzebna nam wtyczka QGIS, którą stworzyliśmy, nosi nazwę \'SO!GIS Suche\'. Umożliwia wyszukiwanie lokalizacji, takich jak gminy, adresy czy działki ewidencyjne (zob. rysunek 2). Dzięki temu użytkownik może bardzo łatwo przejść do interesującego go obszaru.

Obecnie trwają prace nad wieloma innymi wtyczkami. Będą one wspierać przetwarzanie danych, analizy lub tworzenie map w różnych projektach. Opracowywane przez nas wtyczki obejmują takie zagadnienia jak rezerwaty przyrody, ochrona gleb, weryfikacja danych ewidencyjnych, zarządzanie kryzysowe, opuszczone tereny i tak dalej.
## Wnioski
Dziś możemy powiedzieć, że wybór QGIS był dla nas właściwą decyzją. QGIS oferuje większość funkcji, których potrzebują nasi użytkownicy. Kanton Solothurn zleca tworzenie brakujących funkcji QGIS firmom świadczącym komercyjne wsparcie. PyQgis i PyQt zapewniają doskonałe możliwości łatwego tworzenia własnych aplikacji opartych na QGIS. Ogromną zaletą jest nieograniczona liczba instalacji. Każdy, kto potrzebuje QGIS, może go używać bez żadnych ograniczeń. Aby wspierać rozwój QGIS, kanton Solothurn od 2007 roku inwestuje w niego co roku około \$30,000. Jest to znacznie bardziej efektywne i ukierunkowane na cel niż opłacanie wsparcia u naszego poprzedniego dostawcy oprogramowania, którego działania pozostawały dla nas czarną skrzynką. Oprócz korzystania z FOSSGIS kanton Solothurn udostępnia również bezpłatnie publiczne geodane za pośrednictwem portalu internetowego SO!ONLINE.
## Autor
<figure>
<img src="../images/suisse_solothurnaut.jpg" class="align-left" height="200" alt="suisse_solothurnaut.jpg" />
<figcaption>Horst Düster</figcaption>
</figure>

Autorem artykułu, nadesłanego w maju 2009 roku, jest dr Horst Düster. Jest on koordynatorem GIS w Wydziale Geoinformacji kantonu Solura w Szwajcarii.

{{<content-end >}}
