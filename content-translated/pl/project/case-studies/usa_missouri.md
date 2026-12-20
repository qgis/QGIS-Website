---
HasBanner: false
archived: true
date: 2013-02-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/usa_missouri1.png
title: QGIS przedstawia na mapach historyczne dane o występowaniu płazów i gadów (w
  Missouri, USA)
type: case-study

---
{{<content-start >}}
# QGIS przedstawia na mapach historyczne dane o występowaniu płazów i gadów (w Missouri, USA)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 lutego 2013</span>
</p>

Projekt atlasu herpetologicznego Missouri (Missouri Herpetological Atlas Project, MOHAP) rozpoczęto w 1997 roku z chęci uzyskania i łatwego aktualizowania szczegółowych map rozmieszczenia płazów i gadów w stanie Missouri (Stany Zjednoczone Ameryki). Utworzono bazę danych do przechowywania wszystkich potwierdzonych stanowisk, uwzględniając dane opublikowane w dawnej literaturze oraz okazy dokumentacyjne ze zbiorów muzealnych. Na podstawie tej bazy można tworzyć serie map przedstawiających zarówno stanowiska, jak i \"stwierdzenia w hrabstwach\" dla każdego gatunku.

MOHAP prowadzi stronę internetową pod adresem <http://atlas.moherp.org/>, która szczegółowo opisuje projekt i prezentuje różne mapy statyczne, wszystkie utworzone w QGIS. Atlas w postaci pliku PDF do pobrania ukazuje się okresowo jako bezpłatna publikacja w duchu otwartego dostępu do badań naukowych (Daniel, R.E. and B.S. Edmond. 2012. Atlas of Missouri Amphibians and Reptiles for 2011. \<<http://atlas.moherp.org/pubs/atlas11.pdf>\>). Z opublikowanych map korzystają biolodzy terenowi, zarządcy gruntów i inne osoby, aby lepiej zrozumieć rozmieszczenie gatunków w Missouri.

W lutym 2013 roku baza danych MOHAP zawierała 31,495 wpisów dotyczących okazów przechowywanych w 34 kolekcjach muzealnych i wymienionych w 32 dawnych źródłach literaturowych; 5,118 udokumentowanych stwierdzeń w hrabstwach; 6,884 unikalne stanowiska; oraz 12,866 unikalnych kombinacji gatunek / stanowisko. Herpetofauna tego stanu liczy 113 gatunków.
## Generowanie i eksport map statycznych
Proces tworzenia map w QGIS rozpoczyna się od danych przechowywanych w kilku tabelach PostgreSQL, dla których obsługę danych przestrzennych zapewnia PostGIS. Ponieważ mapy są statyczne i docelowo przeznaczone do publikacji w internecie lub drukowanym atlasie, generuje się je automatycznie dla każdego gatunku za pomocą specjalnie napisanej w Pythonie wtyczki QGIS (rysunki 1,2).

<figure>
<img src="../images/usa_missouri1.png" class="align-right" alt="usa_missouri1.png" />
<figcaption>Specjalnie opracowany interfejs użytkownika do generowania i eksportu map. Mapy są generowane i eksportowane w trybie wsadowym.</figcaption>
</figure>

Gotowe mapy gatunków mają przejrzysty i profesjonalny wygląd (rysunek 3). Aby lepiej zrozumieć rozmieszczenie gatunków, tworzy się także serię map podkładowych i dodaje do nich etykiety (rysunek 4). Dzięki sposobowi zarządzania stylami w poszczególnych warstwach danych warstwy map podkładowych można również włączyć do zestawu map gatunków niewielkim dodatkowym nakładem pracy.

<figure>
<img src="../images/usa_missouri2.png" class="align-right" alt="usa_missouri2.png" />
<figcaption>Mapy są wyświetlane jako obrazy statyczne.</figcaption>
</figure>

<figure>
<img src="../images/usa_missouri3.png" class="align-right" alt="usa_missouri3.png" />
<figcaption>Mapa ekoregionów poziomu III dla Missouri i sąsiednich stanów, z etykietami.</figcaption>
</figure>

## Wnioski
Na początku projektu MOHAP do przechowywania i przetwarzania danych oraz tworzenia map do publikacji używano kilku narzędzi komercyjnych i własnościowych. W 2007 roku zaczęliśmy przenosić wszystkie aspekty projektu na otwarte oprogramowanie. QGIS wraz z PHP, PostgreSQL, PostGIS, Pythonem i ReportLab stanowi otwarty fundament MOHAP, skutecznie umożliwiając funkcjonowanie projektu i wszystkich danych bez zależności od oprogramowania własnościowego.

QGIS ma wbudowaną obsługę PostGIS oraz architekturę wtyczek w Pythonie, które były niezbędne do zautomatyzowania generowania i eksportu map. Obszerna dokumentacja API wraz z poradnikiem dla twórców wtyczek posłużyły do stworzenia dokładnie tego, czego potrzebowaliśmy do automatyzacji. Wsparcie społeczności jest również bardzo dobre i obejmuje ogromny wybór udostępnionych, gotowych do użycia wtyczek.

Choć korzystamy z QGIS w niewielkim zakresie i w specyficzny sposób, jego możliwości oraz możliwość rozbudowy za pomocą Pythona z nawiązką wystarczają do realizacji większych i bardziej złożonych projektów.
## Autor
<figure>
<img src="../images/usa_missouriaut.jpg" class="align-left" height="200" alt="usa_missouriaut.jpg" />
<figcaption>Brian Edmond</figcaption>
</figure>

Artykuł nadesłał Brian Edmond w lutym 2013 roku. Jest starszym analitykiem systemowym w dziale usług informatycznych Missouri State University. Uzyskał stopień licencjata z biologii dzikich zwierząt na University of Missouri i przez całą karierę zawodową pracował na styku biologii i technologii.

{{<content-end >}}
