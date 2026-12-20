---
HasBanner: false
archived: true
date: 2015-10-30
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/italy_cesena1.png
title: QGIS do opisu murów miejskich Ceseny
type: case-study

---
{{<content-start >}}
# QGIS do opisu murów miejskich Ceseny
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>30 października 2015</span>
</p>

UNIWERSYTET ECAMPUS powstał jako uczelnia internetowa i został uznany przez MIUR (włoskie Ministerstwo Edukacji, Szkolnictwa Wyższego i Badań Naukowych) na mocy dekretu ministerialnego z 30 stycznia 2006 roku. Utworzono go, aby za pośrednictwem platformy e-learningowej zapewnić dostęp do studiów młodym ludziom, specjalistom, przedsiębiorcom, kadrze kierowniczej oraz przedstawicielom biznesu i kultury, wspierając w ten sposób rynek pracy. Siedziba uczelni, znana również jako Milan International Campus lub Campus of Novedrate, mieści się w dawnym centrum szkoleniowym IBM w Novedrate (Como, Włochy), na kampusie w spokojnej, zielonej Brianzie.

Uniwersytet ma 5 wirtualnych wydziałów: Inżynierii, Ekonomii, Psychologii, Sztuki i Prawa. MAPY HISTORYCZNE I PROJEKT QGIS Mury miejskie są charakterystycznym elementem Ceseny. Mają kształt skorpiona i oddzielają historyczne centrum od nowej części miasta.

Historyczne dokumenty kartograficzne opisują rozwój murów i ich zniszczenia. Program QGIS pozwala mi porównywać różne mapy historyczne, ponieważ dzięki wtyczce do georeferencji umożliwia przeniesienie wszystkich map do tego samego układu odniesienia. Jako materiały referencyjne wykorzystano otwartą warstwę Google Satellite oraz otwartą warstwę Open Street Map, aby nadać wszystkim mapom historycznym odniesienie do układu EPSG: 3857 (Web Mercator lub Pseudo Mercator).

QGIS był dla mnie podstawowym narzędziem do opracowywania, analizowania i porównywania tych map z nadaną georeferencją za pomocą warstw wektorowych lub plików Shapefile, w których udało mi się zapisać wszystkie elementy map, takie jak drogi, budynki, parki i ogrody, mury miejskie, dawne baszty obronne i dawne bramy miejskie. Do tego celu posłużyły mi warstwy punktowe, liniowe i poligonowe. Do porównania tych warstw wykorzystane zostały narzędzia analizy, wyszukiwania, geoprzetwarzania, geometrii i zarządzania danymi (rys. 1).

<figure>
<img src="../images/italy_cesena1.png" style="width:100.0%" alt="italy_cesena1.png" />
<figcaption>Rys. 1 Mapa pojęciowa projektu QGIS</figcaption>
</figure>

Dzięki tym narzędziom udało mi się uzyskać informacje o:
- Dokładności pomiarów topograficznych Leonarda da Vinci, wykonanych w 1502 roku, w tym o tym, ile punktów tych pomiarów jest poprawnych (rys. 2);
- Rozwój murów miejskich Ceseny od czasów rzymskich do 15. wieku;
- Rozbiórki murów miejskich Ceseny od 19. wieku do początku 20. wieku;
- Zmiany morfologiczne murów miejskich, takie jak rozbiórki dawnych baszt obronnych i bram miejskich;
- Rozwój urbanistyczny Ceseny od 16. wieku do dziś;

<figure>
<img src="../images/italy_cesena2.png" style="width:100.0%" alt="italy_cesena2.png" />
<figcaption>Rys. 2: Openlayer Google Satellite z nałożonymi danymi zapisanymi na różnych warstwach: obecne mury miejskie na czarno, pomiar topograficzny murów miejskich wykonany przez Leonarda da Vinci na pomarańczowo, punkty pomiarowe Leonarda da Vinci na żółto oraz zachowane dawne bramy miejskie na czerwono.</figcaption>
</figure>

QGIS oferuje wiele narzędzi, a niektóre z nich posłużyły mi do utworzenia:
- Odnośników łączących każdy odcinek warstwy liniowej przedstawiającej obecne mury miejskie ze zdjęciami ukazującymi aktualny stan zachowania;
- Mapy Ceseny w 19. wieku za pomocą kompozytora wydruku;
- Modelu 3D Ceseny za pomocą wtyczki qgis2threejs (rys. 3);

<figure>
<img src="../images/italy_cesena3.png" style="width:100.0%" alt="italy_cesena3.png" />
<figcaption>Rys. 3: Model 3D obecnych murów miejskich i budynków Ceseny wewnątrz i poza obrębem murów. Zaznaczono dawne baszty obronne i bramy miejskie.</figcaption>
</figure>

## Wnioski
Mapy historyczne są ważnymi dokumentami, choć ich dokładności nie można porównywać z dokładnością współczesnych opracowań kartograficznych. Są też bardzo czytelną formą przekazu dla osób, które nie specjalizują się w przedstawieniach geograficznych. QGIS był jedynym narzędziem, które pozwoliło mi wykorzystać dane liczbowe zawarte w mapach historycznych do stworzenia skutecznej i wymownej prezentacji.
## Wykaz bibliograficzny
Mapy historyczne zaczerpnięto z:
- \"Costruzione, alterazione e recupero del centro storico di Cesena\", Ballardini, Cantori, Pezzi, Righetti, Tossani, Bruno Ghigi Editore, 1977
- \"La cinta muraria di Cesena\", Pino Montalti, Edizioni Panini, 1986

Informacje historyczne zaczerpnięto z:
- \"La cartografia in Italia: nuovi metodi e nuovi strumenti dal Settecento ad Oggi\", Andrea Cantile, IGM Firenze, 2007
- \"Lineamenti di storia della cartografia italiana, volume secondo, dal Seicento al Novecento\" Andrea Cantile, Geoweb, 2013
- \"I rilievi cartografici di Leonardo per Cesena ed Urbino contenuti nel manoscritto \'L\' dell\'Istituto di Francia\", Nando De Toni, G. Barbéra Editore, 1965
- \"La città da guerra\", Amelio Fara, Einaudi, 1993
- \"La cartografia dall\'antichità fino al XVIII secolo\", Carlo Monti, Maggioli Editore, 2011

## Autor
Camilla Fabbri ma dyplom ukończenia studiów pierwszego stopnia na kierunku budownictwo i inżynieria środowiska. Pracę dyplomową poświęconą historycznej kartografii murów Ceseny przygotowała z wykorzystaniem programu QGIS pod kierunkiem Alessandry Borghi, która prowadzi zajęcia z topografii i mechaniki teoretycznej na studiach pierwszego stopnia na kierunku budownictwo i inżynieria środowiska na Uniwersytecie eCampus.

{{<content-end >}}
