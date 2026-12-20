---
HasBanner: false
archived: true
date: 2017-12-31
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/usa_polczynski_table1.png
title: Historyczny słownik geograficzny Krymu
type: case-study

---
{{<content-start >}}
# Historyczny słownik geograficzny Krymu
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>31 grudnia 2017</span>
</p>

Każdego dnia osmaniści na całym świecie tworzą cenne materiały w ramach swoich badań naukowych, ale materiały te nie zawsze są łatwo dostępne dla badaczy o podobnych zainteresowaniach. Celem OpenOttoman (Amy Singer, OpenOttoman: A Collaborative Platform for Digital Scholarship, https://networks.hnet.org/node/11419/discussions/166360/openottoman-collaborative-platform-digital-scholarship, 2017) jest pobudzanie tworzenia takich materiałów oraz zapewnianie otwartego i wygodnego dostępu do nich. Portal OpenOttoman (http://www.openottoman.org) (OOP) jest jednym ze sposobów dostępu do tych materiałów. Materiały udostępniane za pośrednictwem OOP obejmują bazy danych, których ważnym przykładem są słowniki geograficzne miejsc świata osmańskiego. Przedstawiamy tu Historyczny słownik geograficzny Krymu (HGC), prototypowy słownik geograficzny OOP, który obejmuje miejscowości, okręgi i prowincje Krymu istniejące u schyłku Chanatu Krymskiego.

Głównym źródłem danych dla baz HGC jest słownik Jankowskiego poświęcony miejscowościom Krymu z okresu przed panowaniem rosyjskim (Henryk Jankowski, Historical-Etymological Dictionary of Pre-Russian Habitation Names of the Crimea, Brill, Leiden, 2006). Źródło to zawiera mapę przedstawiającą położenie 137 miejscowości, z których 99 powiązano z istniejącymi miejscowościami ujętymi w bazie danych GeoNames. To one stanowią wpisy dotyczące miejscowości w HGC, a ich szerokość i długość geograficzną zaczerpnięto z bazy danych GeoNames.

Mapa Jankowskiego przedstawia również granice sześciu prowincji i 43 okręgów. Położenie tych obiektów w HGC określono jako centroidy regionów, wyznaczone w przybliżeniu na podstawie granic przedstawionych na mapie Jankowskiego. HGC zawiera wpisy dotyczące 14 z 16 rzek przedstawionych na mapie Jankowskiego oraz 61 dodatkowych rzek uwzględnionych, aby ułatwić ustalanie położenia miejscowości oraz granic okręgów i prowincji.

Dane o wysokości terenu (dane Shuttle Radar Topography Mission (SRTM), dostępne pod adresem <https://lta.cr.usgs.gov/SRTM1Arc>) włączono do mapy podkładowej regionu objętego mapą Jankowskiego. Granice okręgów i prowincji wyznaczono w przybliżeniu na podstawie mapy Jankowskiego, a tam, gdzie trudno było prześledzić ich przebieg na tej mapie, posłużono się również elementami terenu, takimi jak rzeki, linie grzbietowe i doliny. Położenie rzek w słowniku geograficznym określają szerokość i długość geograficzna ich ujść, zaczerpnięte z bazy danych GeoNames. Zgodnie z tabelą 1 HGC obejmuje trzy odrębne zestawy baz danych, które są dostępne pod adresem <http://epublications.marquette.edu/ottoman_crimea/>. Ta strona internetowa zapewnia również dostęp do projektu o nazwie HGC-QGIS-Project.qgs. Otwarcie projektu w QGIS daje wynik przedstawiony na rysunku 1. Na potrzeby baz danych rzek w formatach KML i Shapefile rzeki zwektoryzowano w QGIS na podstawie mapy fizycznej Google Maps.

<figure>
<img src="../images/usa_polczynski_table1.png" class="align-right" alt="usa_polczynski_table1.png" />
<figcaption>Tabela 1: Bazy danych słownika geograficznego</figcaption>
</figure>

Otwarcie projektu w QGIS daje wynik pokazany na rysunku 1. Na potrzeby baz danych rzek w formatach KML i Shapefile przebieg rzek zdigitalizowano w QGIS na podstawie mapy fizycznej Google Maps.

<figure>
<img src="../images/usa_polczynski_figure1.png" class="align-right" alt="usa_polczynski_figure1.png" />
<figcaption>Rysunek 1: HGC-QGIS-Project.qgs otwarty w QGIS.</figcaption>
</figure>

Tabela 2 przedstawia pola bazy danych HGC. Warto zwrócić uwagę na sposób przypisywania unikalnego ID każdemu miejscu w bazie danych. Ponieważ każde miejsce ze słownika Jankowskiego jest powiązane z miejscem w bazie danych GeoNames, a każde miejsce w bazie GeoNames ma unikalne ID w postaci adresu URL, adres URL tego miejsca w GeoNames służy jako unikalny identyfikator miejsca w HGC.

<figure>
<img src="../images/usa_polczynski_table2.png" class="align-right" alt="usa_polczynski_table2.png" />
<figcaption>Tabela 2: Pola bazy danych HGC.</figcaption>
</figure>

Warto zauważyć, że ID można otworzyć w przeglądarce internetowej, co powoduje automatyczne wyświetlenie mapy GeoNames z miejscowością w jej centrum, jak pokazano na rysunku 2.

<figure>
<img src="../images/usa_polczynski_figure2.png" class="align-right" alt="usa_polczynski_figure2.png" />
<figcaption>Rysunek 2: Otwieranie identyfikatora URL miejscowości Qarağy w przeglądarce internetowej.</figcaption>
</figure>

Jak pokazano w tabeli 2, pola w bazach danych okręgów, prowincji i rzek są takie same jak pola dotyczące miejscowości, z tą różnicą, że pole Strona pozostaje puste, ponieważ okręgi, prowincje i rzeki nie występują jako hasła w słowniku Jankowskiego. Okręgom, prowincjom i rzekom przypisuje się identyfikatory URL w taki sam sposób jak miejscowościom. Zatem w tabeli 2 pole Część dla miejscowości Qarağy zawiera adres URL w GeoNames dla Tarɣan — okręgu, w którym ta miejscowość się znajduje. W polach Kod i Klasa stosuje się nazewnictwo używane w bazie danych GeoNames. W podanym przykładzie kod P odnosi się ogólnie do miejscowości, a klasa PPLH (podkod) — do miejscowości historycznych, które już nie istnieją.

Pole Wiarygodność odzwierciedla poziom wiarygodności danych zapisanych w danym rekordzie bazy danych. Ponieważ wszystkie miejscowości w HGC można powiązać z istniejącymi miejscami w bazie danych GeoNames, przypisano im poziom wiarygodności 1. Rzekom również przypisano poziom wiarygodności 1, ponieważ ich przebieg zdigitalizowano bezpośrednio na podstawie Google Maps.

HGC jest użytecznym słownikiem geograficznym, ale jednym z głównych celów jego powstania było stworzenie środowiska testowego i przykładu zastosowania pokazującego, jak inne słowniki geograficzne świata osmańskiego można włączyć do OOP. Na podstawie doświadczeń zdobytych w tym projekcie rozpoczęto nowy projekt, którego celem jest ustalenie lokalizacji około 3,000 miejscowości, rzek, brodów rzecznych, bystrzy, wysp, lasów, gór i dolin przedstawionych na zbiorze map Ukrainy z 17. wieku, opracowanych przez Guillaume’a Le Vasseura, sieur de Beauplan. Projekt ten bezpośrednio wspiera badania jednego z głównych badaczy nad pograniczem Rzeczypospolitej Obojga Narodów i Imperium Osmańskiego. W szerszym ujęciu praca ta odpowiada na potrzebę tworzenia słowników geograficznych świata osmańskiego, wyrażoną przez inicjatywę OpenOttoman (<http://openottoman.org>).
## Autorzy
Rysunek 3: Michael i Mark Polczynski

<figure>
<img src="../images/usa_polczynski_authors.jpg" class="align-left" alt="usa_polczynski_authors.jpg" />
<figcaption>Michael i Mark Polczynski</figcaption>
</figure>

Michael Polczynski (<Michael.Polczynski@georgetown.edu>) wykłada na Uniwersytecie Georgetown, gdzie zajmuje się wczesnonowożytną historią Imperium Osmańskiego i Europy Wschodniej oraz Środkowej, historią pograniczy, geografią historyczną, dyplomacją i historią intelektualną. Michael bada również późnośredniowieczną historię Eurazji oraz europejskich emigrantów w Imperium Osmańskim w 19. wieku, a także szeroko wykorzystuje GIS historyczny i zarządza kilkoma internetowymi społecznościami akademickimi.

Mark Polczynski (<mark.polczynski@marquette.edu>) jest emerytowanym pracownikiem Wydziału Inżynierii Uniwersytetu Marquette, a obecnie zapewnia wsparcie techniczne OpenOttoman (openottoman.org), rozwijającej się ponadnarodowej inicjatywie współpracy w środowisku cyfrowym, skupionej na badaniach naukowych i historii publicznej świata osmańskiego.

{{<content-end >}}
