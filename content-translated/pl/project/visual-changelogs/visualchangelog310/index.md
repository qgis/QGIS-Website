---
HasBanner: false
draft: false
releaseDate: '2019-10-25'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.10
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.10{#changelog310 }
![obraz1](images/projects/ce6ba8fc893e51ec721c9dded4dd98d11806a223.png)

Data wydania: 2019-10-25

QGIS 3.10 przynosi obszerną listę zmian i wiele udoskonaleń istniejących funkcji — najważniejsze z nich postaramy się tutaj przedstawić. Jak zawsze przypominamy, że QGIS jest projektem otwartego oprogramowania. Jeśli masz taką możliwość, rozważ wsparcie naszej pracy darowizną lub wkładem w dokumentację kodu, stronę internetową i inne obszary projektu.

**Podziękowania**

Chcielibyśmy podziękować programistom, autorom dokumentacji, testerom i wszystkim licznym osobom, które poświęcają swój czas i wysiłek (lub finansują pracę innych). W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie Ci do gustu! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc w dalszym ulepszaniu QGIS, zajrzyj na qgis.org i dołącz do nas!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy przekazali na rzecz projektu duże i małe kwoty, znajdziesz na naszej [liście darczyńców]({{< ref "/funding/donate.md" >}}). Jeśli chcesz zostać oficjalnym członkiem wspierającym, odwiedź [naszą stronę członków wspierających]({{< ref "/funding/membership.md" >}}), aby poznać szczegóły. Wsparcie QGIS pomaga nam finansować spotkania programistów odbywające się co pół roku, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów. Pełną listę obecnych członków wspierających zamieszczamy poniżej — serdecznie dziękujemy wszystkim, którzy nas wspierają!

{{<fund type="active" >}}

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za jego używanie  - w rzeczywistości chcemy zachęcić ludzi aby go używano wszędzie,  niezależnie od statusu finansowego i społecznego - wierzymy, że wyposażanie ludzi w narzędzia do podejmowania decyzji przestrzennych doprowadzi do ulepszenia społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## Narzędzia mapy
### Nowość: długości linii 3D w wynikach narzędzia identyfikacji
Użycie narzędzia Identyfikuj obiekty dla linii 3D uwzględnia teraz w wynikach kartezjańską długość linii w 3D (obok dotychczasowych długości kartezjańskiej i elipsoidalnej w 2D).

![obraz2](images/entries/b1aba6e9334ee1d862bde8f66f9ae4d30d945703.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Styl
### Funkcja: Domyślne ustawienie resamplingu dla nowo dodawanych warstw rastrowych
W QGIS 3.10 dodaliśmy nowe ustawienie domyślnego trybu resamplingu dla nowo dodawanych zestawów danych rastrowych. (Ustawienie to można znaleźć w panelu renderowania w oknie dialogowym ustawień).

![obraz3](images/entries/07ae51e244cc5b1d6a971e386ea98f1314a3dfb1.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Ulepszone kopiowanie i wklejanie symboli
Z pasją rozwijamy QGIS jako przyjazne użytkownikowi narzędzie kartograficzne, z którym praca sprawia przyjemność, dlatego dodaliśmy w całym interfejsie szereg nowych skrótów umożliwiających kopiowanie i wklejanie symboli z jednej części QGIS do innej. Możesz na przykład skopiować symbol z kategorii i wkleić go bezpośrednio do innej kategorii, do elementu kształtu w układzie lub w oknie dialogowym menedżera stylów!

![obraz4](images/entries/79f8365571da7b6c60f001f388d9c02d9e8920b2.webp)

Tę funkcję sfinansowało [SMEC/SJ](https://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Tryb rozmieszczania \"Środek segmentu\" dla warstw symbolu linii ze znacznikami i linii z kreskami
Dodaliśmy zupełnie nowy tryb \"Środek segmentu\" do rozmieszczania symboli linii ze znacznikami lub linii z kreskami. Umożliwia on umieszczanie znaczników lub kresek w punkcie środkowym poszczególnych segmentów linii, co pozwala uzyskać wcześniej niedostępne efekty kartograficzne (a także poprawia jakość warstw konwertowanych z ArcMap za pomocą narzędzia [SLYR](https://north-road.com/slyr/)).

![obraz5](images/entries/c1f50067d50b909e38b7333ad5d8d415e763801d.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Większa elastyczność wyrażeń definiujących przesunięcie na podstawie danych
W poprzednich wydaniach QGIS przesunięcia symboli i etykiet oparte na danych mogły przyjmować jedynie wartości tekstowe w formacie \'x,y\'. Uwzględniliśmy opinie użytkowników, dla których było to mylące, i w QGIS 3.10 dopuszczamy teraz tablice liczb jako prawidłowy wynik wyrażenia określającego przesunięcie. Np. \"array(3,5)\".

![obraz6](images/entries/1ccab8f4328238f5275e41c3d466bf27a5d097a2.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Etykietowanie
### Funkcja: Tworzenie formatów tekstu i ustawień etykiet oraz zarządzanie nimi w stylach QGIS
W QGIS 3.10 wreszcie wdrożyliśmy długo oczekiwaną funkcję, która pozwala użytkownikom zarządzać własnymi bibliotekami niestandardowych formatów tekstu i ustawień etykiet obok istniejących bibliotek symboli!

Teraz okno dialogowe Menedżera stylów pozwala zarządzać formatami tekstu (które przechowują czcionkę, kolor, bufory, cienie i tła formatów tekstu) oraz ustawieniami etykiet dla całej warstwy. (\"Format tekstu\" obejmuje tylko ustawienia czcionki i inne ustawienia wyglądu, natomiast \"ustawienie etykiety\" obejmuje również ustawienia właściwe dla danego typu warstwy, takie jak rozmieszczenie etykiet, priorytet i ustawienia renderowania).

Formaty tekstu i ustawienia etykiet oferują te same funkcje, które znasz z zarządzania symbolami i paletami kolorów w stylach, w tym import i eksport do plików XML, przypisywanie tagów, grupy inteligentne, dodawanie do ulubionych itp\...

![obraz7](images/entries/bf657c21ba6deaff10ff80611a77b435e12155e5.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracowała firma [North Road](http://north-road.com)
### Funkcja: Symbole znaczników jako tła etykiet
Oprócz wszystkich pozostałych ciekawych ulepszeń etykietowania, które wprowadziliśmy w wersji 3.10, umożliwiamy teraz używanie symboli znaczników jako tła etykiet. Pozwala to wykorzystać wszystkie bogate możliwości symboli znaczników do tworzenia tła etykiet i uzupełnia dotychczasowy wybór teł w postaci kształtów i grafik SVG!

![obraz8](images/entries/3a9fd11192cdbdaa2f139a28d63cc33e1d10c3bc.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracowała firma [North Road](http://north-road.com)
### Funkcja: Odnośniki etykiet!
Przy rozmieszczaniu etykiet na zatłoczonej mapie często stosuje się \'odnośniki\' — etykiety umieszczone poza powiązanym z nimi obiektem (lub odsunięte od niego), z linią łączącą etykietę z obiektem. W QGIS 3.10 dodaliśmy natywną obsługę szybkiego i łatwego tworzenia estetycznych odnośników etykiet (koniec z kombinowaniem z wyrażeniami i ręcznym rysowaniem!).

Dodaliśmy wiele ustawień pozwalających dokładnie określić sposób rysowania odnośników etykiet. Oczywiście w odnośnikach można w pełni wykorzystać bogate możliwości symboli liniowych QGIS! Obejmują one wszystkie istniejące style symboli liniowych, efekty warstw, a nawet obsługę ustawień opartych na danych!

W wersji 3.10 udostępniamy do wyboru style odnośników: \"prosty\" (bezpośrednia linia) lub \"Manhattan\" (linie proste). Jeśli chcesz sfinansować dodatkowe style odnośników w przyszłym wydaniu, skontaktuj się z zespołem QGIS, aby dowiedzieć się, jak możesz się do tego przyczynić!

![obraz9](images/entries/7bcc02d06eb7030a289e129b9bed2656d6c6fefb.webp)

Tę funkcję sfinansowało [SMEC/SJ](https://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Zmiana wyrównania tekstu wielowierszowego w poszczególnych etykietach
Dodaliśmy opcję umożliwiającą ustawienie wyrównania tekstu wielowierszowego osobno dla każdej etykiety. Wystarczy włączyć narzędzie Właściwości etykiety i kliknąć etykietę na mapie, aby uzyskać dostęp do nowego ustawienia wyrównania tekstu.

![obraz10](images/entries/14b307efef5de1085e4c402d3e06e5dd10a64ae2.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Pokaż nierozmieszczone etykiety
Jeśli kiedykolwiek martwiło Cię, że automatyczne rozmieszczanie etykiet ukrywa ważne etykiety na mapie \-- ta funkcja jest dla Ciebie! W QGIS 3.10 dodaliśmy opcję wyświetlania \"Nierozmieszczonych etykiet\" na mapie, dzięki której od razu zobaczysz, co dokładnie zostało ukryte (czyli \"zobaczysz to, czego inni nie widzą\")!

To nowe ustawienie (dostępne na pasku narzędzi Etykietowanie) renderuje nierozmieszczone etykiety na czerwono (kolor można jednak zmienić w oknie dialogowym Ustawienia etykiet projektu). Po zidentyfikowaniu brakujących etykiet na mapie zalecamy użycie istniejących narzędzi etykietowania, takich jak \"przesuń etykietę\" lub \"pokaż/ukryj etykietę\", aby zmienić rozmieszczenie etykiet na mapie i przywrócić ich widoczność.

![obraz11](images/entries/4e53a6482dacb6e2d6d1ff2a8c4592d98f82430a.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Odległość wysunięcia etykiet poza linię
Wiemy, że stworzenie kartograficznego arcydzieła to wymagające zadanie, dlatego w QGIS 3.10 rozszerzyliśmy możliwości etykiet zakrzywionych, dodając nowe ustawienie \"odległość wysunięcia\". Pozwala ono dokładnie określić, jak daleko zakrzywiona etykieta może wystawać poza końce obiektu liniowego. Zwiększenie tej odległości daje mechanizmowi etykietowania większą swobodę rozmieszczania etykiet, dzięki czemu na mapie pojawi się ich więcej i w lepszych miejscach! Sukces! Ustawienie działa zarówno w trybie etykiet zakrzywionych, jak i równoległych oraz obsługuje odległości w mm/jednostkach mapy/pikselach/itd., a także odległości oparte na danych.

![obraz12](images/entries/0b830e5ea769aacfd9c5bf9d8028ed278590d803.gif)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Sterowanie ustawieniem \"etykietuj każdą część obiektów wieloczęściowych\" w oparciu o dane
Opcja \"etykietuj każdą część\" była jednym z nielicznych ustawień etykiet, których wcześniej nie można było definiować w oparciu o dane. Uzupełniliśmy ten brak w QGIS 3.10 i teraz możesz dla każdego obiektu z osobna określić, czy wszystkie jego części mają być etykietowane!

![obraz13](images/entries/9db2c54c0d65bc61da8c0c46cfefcbab96c833df.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Sterowanie opcją \"etykietuj wszystkie części\" za pomocą narzędzia właściwości etykiety
Nie kłamiemy, mówiąc, że QGIS 3.10 to list miłosny do etykietowania map! Kolejną nową opcją, którą dodaliśmy w tej wersji, jest możliwość interaktywnego określania za pomocą narzędzia Właściwości etykiety, czy wszystkie części obiektu mają być etykietowane.

![obraz14](images/entries/737cd2f8bc569ee9ad7df9aee02eec83b4e6facd.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Pionowa orientacja tekstu
Od wersji 3.10 QGIS jest w pełni przygotowany do renderowania etykiet zorientowanych pionowo. Do naszych chińskich, japońskich i koreańskich użytkowników: przekażcie tę wieść dalej! :)

Możesz wybrać jeden z dwóch trybów orientacji pionowej: pierwszy zawsze renderuje etykiety pionowo, a drugi dynamicznie dobiera orientację w zależności od obrotu etykiety.

![obraz15](images/entries/e49baccdb83da1b88433e2c7718642ae4a78810d.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Kontrola kerningu czcionek
Kolejną opcją, którą dodaliśmy, aby usprawnić konwersję symbolizacji z ArcMap do QGIS (za pomocą [SLYR](https://north-road.com/slyr/)), jest nowe ustawienie pozwalające określić, czy stosować kerning w czcionkach etykiet (czy nie).

![obraz16](images/entries/b2a650a874e263173a56d93b046df7f031eb8d6e.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Renderowanie
### Funkcja: Renderowanie warstw rastrowych poza zgłaszanym zasięgiem
W zależności od zastosowanej technologii serwera zasięg mapy zgłaszany przez warstwy rastrowe może być czasem mniejszy niż rzeczywisty obszar, który można wyrenderować (jest to szczególnie widoczne w przypadku serwerów WMS z symbolizacją zajmującą więcej miejsca niż zasięg danych). Poprzednia wersja QGIS przycinała warstwy rastrowe do zgłaszanych zasięgów, co powodowało obcinanie symboli na krawędziach tych warstw. Teraz dostępna jest nowa opcja, która pozwala zmienić to zachowanie i ignorować zgłaszany zasięg w przypadku serwerów, których dotyczy ten problem.

Tę funkcję opracował Matthias Kuhn (Opengis.ch)
### Funkcja: Nadawanie georeferencji plikom PDF i TIF przy zapisywaniu widoku mapy jako obrazu/PDF
W QGIS 3.10 wdrożyliśmy obsługę osadzania georeferencji w plikach PDF i TIF podczas zapisywania \[widoku mapy\] jako obrazu lub pliku PDF.

![obraz17](images/entries/1030adf0c9c0c46ff5a38a09ae16a735bdff3684.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Nowy ozdobnik widoku mapy — obraz
Dodaliśmy zupełnie nowy ozdobnik do głównego widoku mapy QGIS, który pozwala nakładać na okno mapy obrazy w postaci map bitowych i plików SVG (logo, legendę itp.).

Podobnie jak w innych częściach QGIS, ozdobnik w postaci obrazu pozwala dostosować kolor wypełnienia i obrysu w plikach SVG obsługujących parametry.

![obraz18](images/entries/41ab256b477b0baf0971b398f882a6633cd12615.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Klasyfikacja w skali logarytmicznej
Teraz podczas tworzenia zakresów dla symbolizacji stopniowanej można korzystać z klasyfikacji opartej na skali logarytmicznej.

![obraz19](images/entries/bb6303d9589972781988549283ef150700ba5863.webp)

Tę funkcję opracował [OPENGIS.ch](https://www.opengis.ch)
## Funkcje 3D
### Funkcja: Narzędzie pomiarowe w widoku mapy 3D
Teraz możesz mierzyć odległości w widokach mapy 3D! To nowe narzędzie jest dostępne na pasku narzędzi widoku mapy 3D i obsługuje się je tak samo jak narzędzie pomiarowe 2D (z tymi samymi ustawieniami koloru tymczasowego obrysu, jednostek, liczby miejsc po przecinku itp.). Działa ono również tak samo (kliknij lewym przyciskiem myszy, aby dodać nowy punkt, środkowym, aby usunąć ostatni punkt, a prawym, aby rozpocząć pomiar od nowa). Pozwala to mierzyć odległości w 3d, np. odległość między dachami dwóch budynków lub długość rzeki spływającej z góry. Zobacz narzędzie pomiarowe 3D w działaniu:

Tę funkcję sfinansował [program Google Summer of Code](https://summerofcode.withgoogle.com/projects/#5265985207009280)

Tę funkcję opracował [Ismail Sunni](http://ismailsunni.id)
### Funkcja: Renderowanie punktów w formie billboardów
Dodaliśmy nowy rodzaj stylu renderowania dla warstw punktowych. Pozwala on wyświetlać punkt za pomocą symbolu QGIS (np. znacznika, SVG itp.), który jest zawsze zwrócony w stronę użytkownika i zawsze ma ten sam rozmiar. Przykładowe zastosowanie możesz zobaczyć na filmie.

Tę funkcję sfinansował [program Google Summer of Code](https://summerofcode.withgoogle.com/projects/#5265985207009280)

Tę funkcję opracował [Ismail Sunni](http://ismailsunni.id)
### Funkcja: Ekranowa nawigacja 3D
Już we wcześniejszych wersjach QGIS można było poruszać się po świecie 3D za pomocą myszy i klawiatury. Niestety nowemu użytkownikowi niełatwo zacząć z nich korzystać! Ekranowa nawigacja 3D pomoże poruszać się po świecie 3D. Dostępne są przyciski do przybliżania/oddalania, pochylania w górę/dół, przesuwania w górę/dół/lewo/prawo oraz obracania widoku mapy 3D. Tę funkcję można włączyć z paska narzędzi widoku mapy 3D. Zobacz, jak z niej korzystać, na tym filmie:

![obraz20](images/entries/570ff6f8c365a78d05bb56cfdbd8647f83aac331.webp)

Tę funkcję sfinansował [program Google Summer of Code](https://summerofcode.withgoogle.com/projects/#5265985207009280)

Tę funkcję opracował [Ismail Sunni](http://ismailsunni.id)
## Układy wydruku
### Funkcja: Układ legend od prawej do lewej
Dzięki finansowaniu od użytkowników korzystających z ustawień regionalnych z pisownią od prawej do lewej dodaliśmy nową możliwość rozmieszczenia elementów legendy. Obejmuje ona symbole po lewej LUB po prawej stronie tekstu legendy oraz ustawienia wyrównania grup, podgrup i tekstu pozycji.

Ta funkcja pozwala tworzyć legendy dostosowane do ustawień regionalnych z pisownią od prawej do lewej. Aby ułatwić użytkownikom pracę, przy tworzeniu nowych legend z takimi ustawieniami regionalnymi (RTL) stosujemy nawet domyślnie wyrównanie od prawej do lewej.

![obraz21](images/entries/420b784c4fc79a09358201c8814cfe48b82dbbca.webp)

Tę funkcję sfinansowała firma [Kaplan Open Source](https://kaplanopensource.co.il/)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Regulacja marginesu pod nagłówkami grup i podgrup legendy
Jeśli chcesz kontrolować wygląd legendy z dokładnością do piksela \-- ta funkcja jest dla Ciebie! QGIS 3.10 pozwala teraz dostosować odstęp pod nagłówkami grup lub podgrup.

![obraz22](images/entries/78263d3350afd05147928378f81dddba13961acc.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Ustawienia oparte na danych w formatach tekstu
Ponieważ tak wiele możliwości kartograficznych QGIS wynika z elastyczności ustawień symboli opartych na danych, umożliwiliśmy teraz ich stosowanie również w formatach tekstu! Oznacza to, że możesz teraz używać właściwości opartych na danych wszędzie tam, gdzie stosowane są formaty tekstu, np. w tekście podziałki w układzie.

![obraz23](images/entries/69961f6faa732b683ccfb1ab539250b21ea5bd26.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Zmienna \@scale_value
Aby uzupełnić nową obsługę ustawień opartych na danych w formatach tekstu, dodaliśmy nową zmienną wyrażenia \@scale_value. Można jej używać podczas obliczania opartych na danych właściwości formatu tekstu przy renderowaniu tekstu podziałki. Pozwala to dostosować format tekstu osobno dla każdej etykiety podziałki (np. wyświetlać niektóre etykiety odległości pogrubioną czcionką).

![obraz24](images/entries/ec2940b4222b8172403b20b0f70af0588c38f0cc.gif)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Ustawienia rozmieszczenia etykiet podziałki
Rozszerzyliśmy możliwości stylizacji podziałek w układach, dodając dwa ustawienia pozwalające precyzyjnie określić rozmieszczenie etykiet podziałki. Teraz możesz określić, czy etykiety mają być wyświetlane nad podziałką, czy pod nią, a także ustawić, czy mają być wyśrodkowane w segmencie, czy umieszczone na jego końcu.

![obraz25](images/entries/e571fc1811ccf58e007a7913600b65377e31ed41.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Uproszczenie przy eksporcie do PDF lub SVG
Poprzednie wersje QGIS często generowały OGROMNE pliki PDF (lub SVG), ponieważ zawierały one wiele zbędnych wierzchołków, których nie dało się rozróżnić przy rozdzielczości DPI eksportu. Teraz podczas zapisywania plików PDF lub SVG domyślnie stosujemy uproszczenie, które upraszcza geometrie i automatycznie usuwa zbędne wierzchołki (np. jeśli rozdzielczość eksportu wynosi 300 dpi, wierzchołki oddalone od siebie o mniej niż 1/600 cala zostaną usunięte).

To nowe ustawienie, \"Uprość geometrie, aby zmniejszyć rozmiar pliku wynikowego\", jest dostępne w oknach dialogowych ustawień eksportu SVG lub PDF, wyświetlanych podczas eksportowania układu/atlasu/raportu do PDF lub SVG.

Koniec z absurdalnie złożonymi i dużymi plikami eksportowanych układów wydruku QGIS! Oprócz problemów z rozmiarem plików sprawiają one również trudności przy próbie wczytania do innych aplikacji, np. Inkscape, który dławi się ogromną liczbą wierzchołków i zaczyna działać w żółwim tempie\.... auć!

![obraz26](images/entries/7eea84e316a148c6872369d3df5fb63a6bc2f043.webp)

Tę funkcję sfinansowała grupa ds. eksportu GeoPDF: kraj związkowy Vorarlberg; kantony Zug, Turgowia i Neuchâtel; miasta Wiedeń i Dornbirn; Biodiversity Information Service for Powys & Brecon Beacons National Park

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Ulepszony eksport do SVG z warstwami
Z opinii użytkowników dowiedzieliśmy się, że sposób, w jaki tworzyliśmy pliki SVG z warstwami w poprzednich wersjach, utrudniał pracę z nimi i wywoływał frustrację. Dlatego w QGIS 3.10 przebudowaliśmy tę funkcję i teraz nazwy warstw SVG będą odpowiadać nazwom warstw w QGIS, co znacznie ułatwi projektantom zrozumienie zawartości dokumentu! Więcej o tej i powiązanych funkcjach przeczytasz [tutaj](https://north-road.com/2019/09/03/qgis-3-10-loves-geopdf/).

![obraz27](images/entries/dac35ad47f56dd24456df6d318359a0d70efeb15.webp)

Tę funkcję sfinansowała grupa ds. eksportu GeoPDF

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Wskaźnik odświeżania mapy w układzie wydruku
We wcześniejszych wersjach QGIS nie można było stwierdzić, czy odświeżanie mapy w oknie projektanta układów wydruku QGIS już się zakończyło. Dodaliśmy więc nowy wskaźnik na pasku stanu, który pokazuje, kiedy odświeżanie trwa w tle. Koniec z dezorientacją użytkowników!

![obraz28](images/entries/8c6426a723b9fdc1cead1949f3304db4763ecb9c.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Eksport GeoPDF
Podczas eksportowania plików PDF z QGIS możesz teraz wybrać eksport do formatu GeoPDF. Jeśli otworzysz taki plik PDF w zgodnej przeglądarce PDF, będzie można włączać i wyłączać warstwy, przesuwać i powiększać widok dokumentu PDF oraz interaktywnie sprawdzać informacje o obiektach! Ponadto możesz ponownie zaimportować te dokumenty GeoPDF do QGIS jako warstwy wektorowe i zobaczyć wszystkie obiekty w ich pierwotnych lokalizacjach oraz z pierwotnymi wartościami atrybutów.

Eksport GeoPDF jest dostępny zarówno dla układów wydruku, jak i przy eksporcie widoku mapy. Zadbaliśmy o dużą elastyczność tej nowej opcji, np. dzięki ustawieniom pozwalającym określić, które warstwy zostaną wyeksportowane jako warstwy interaktywne. Możesz nawet wyeksportować wiele motywów mapy do jednego dokumentu GeoPDF, aby czytelnicy mogli interaktywnie przełączać się między nimi! (Wow!)

Pamiętaj, że eksport GeoPDF wymaga kompilacji QGIS opartej na GDAL 3.0 lub nowszym.

Przeczytaj więcej w artykule [QGIS 3.10 kocha GeoPdf](https://north-road.com/2019/09/03/qgis-3-10-loves-geopdf/)

![obraz29](images/entries/9f73cce9c3f3ff81c6b66adab654ff4e23524ae1.webp)

Tę funkcję sfinansowała grupa ds. eksportu GeoPDF: kraj związkowy Vorarlberg; kantony Zug, Turgowia i Neuchâtel; miasta Wiedeń i Dornbirn; Biodiversity Information Service for Powys & Brecon Beacons National Park

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Sterowanie właściwościami siatki na podstawie danych
Dodaliśmy sterowanie oparte na danych dla siatek map w układzie, aby zapewnić większą elastyczność w dostosowywaniu wyglądu i zachowania tych siatek oraz umożliwić tworzenie szablonów układów i atlasów z siatkami, które dynamicznie reagują na zmiany skali mapy.

Teraz możesz ustawić sterowanie oparte na danych dla:
- stanu włączenia siatki
- odstępów siatki w osiach x/y
- przesunięć siatki w osiach x/y
- rozmiaru i marginesu ramki siatki
- odległości adnotacji od ramki siatki
- rozmiaru krzyżyków siatki
- grubości linii ramki siatki

![obraz30](images/entries/e219a18e997a6506314c1777c94050bf4a69cf9b.webp)

Tę funkcję sfinansował Andreas Neumann

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Nowość: Dynamiczne rozmiary segmentów siatki
Podobnie jak istniejące ustawienie podziałki o tej samej nazwie, to nowe ustawienie pozwala określić zakres odstępów siatki mapy oparty na rozmiarze strony. Odstęp siatki będzie obliczany dynamicznie na podstawie zasięgu i skali mapy, tak aby wybrać największy możliwy \"ładny\" odstęp, przy którym rozmiary siatki mieszczą się w żądanym zakresie.

Ta zmiana pozwala tworzyć układy i szablony układów z siatkami, które elegancko dostosowują się do szerokiego zakresu skal mapy!

![obraz31](images/entries/245ada907ba2e14ad291dae54b93adb327b64225.webp)

Tę funkcję sfinansował Andreas Neumann

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Zakładki przestrzenne dla map w układach
Kolejną od dawna oczekiwaną funkcją, którą wdrożyliśmy w QGIS 3.10, jest nowy przycisk na pasku narzędzi właściwości elementu mapy w układzie, który pozwala bezpośrednio ustawić zasięg tego elementu na zasięg zakładki przestrzennej!

![obraz32](images/entries/4b8ed681a38435a2f0bf299fd28f299e2873848c.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## Wyrażenia
### Nowość: Nowe funkcje wyrażeń
- **attributes()**: zwraca mapę zawierającą wszystkie atrybuty obiektu, z nazwami pól jako kluczami mapy. Mamy teraz elastyczną i solidną obsługę wartości map w wyrażeniach, co pozwala szybko przekształcić wszystkie atrybuty obiektu w mapę i używać jej z tymi przydatnymi funkcjami!
- Do funkcji **to_date**, **to_datetime** i **to_time** dodano nowe opcjonalne parametry \"format\"
- | **collect_geometries**: ta nowa funkcja zbiera zestaw geometrii w obiekt o geometrii wieloczęściowej. Części geometrii można podać jako osobne argumenty funkcji lub — co zapewnia większą elastyczność — jako tablicę części geometrii. Funkcja ta pozwala generować geometrie przy użyciu iteratorów, na przykład przez przekształcanie tablicy wygenerowanej za pomocą generate_series, np.: | `collect_geometries( array_foreach( generate_series( 0, 330, 30), project($geometry, .2, radians(@element)) ) )` | Użyta jako generator geometrii MultiPoint daje ładny efekt promienistego rozmieszczenia punktów wokół centralnego punktu obiektu
- Nowy wariant funkcji wyrażeń **make_line**, który przyjmuje tablicę punktów. Pozwala to tworzyć linie ze zmiennej liczby punktów oraz z sekwencji pochodzących z agregacji lub generowanych dynamicznie.

## Wektoryzacja
### Funkcja: Obsługa znaczników czasu GPS
W QGIS 3.10 gruntownie przebudowaliśmy dotychczasowe funkcje oparte na GPS, dodając nowe ustawienia automatycznego pobierania i zapisywania znaczników czasu GPS wraz z obiektami pozyskanymi za pomocą GPS.

Tę funkcję sfinansowała [NIWA](https://niwa.co.nz/)

Tę funkcję opracował [Alessandro Pasotti (North Road)](http://north-road.com)
### Funkcja: Wyjątki dla dozwolonych luk
W QGIS 3.4 wprowadziliśmy możliwość skonfigurowania warstw QGIS tak, aby przy każdym zapisie przeprowadzane były kontrole topologiczne. W wersji 3.10 dodaliśmy nową opcję kontroli \"luk\", która pozwala samodzielnie oznaczać niektóre luki jako dozwolone. Wyjątki te będą zapisywane na osobnej, konfigurowalnej warstwie. Po wykryciu luki można ją naprawić albo jednym naciśnięciem przycisku dodać do dozwolonych wyjątków.

![obraz33](images/entries/4a7b306942755ac96cfa9bc97abbfd7815d17ad4.webp)

Tę funkcję sfinansował [kanton Solura](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Zarządzanie danymi
### Funkcja: Złożone klucze obce
W QGIS 3.10 dodaliśmy możliwość tworzenia relacji między warstwami z wykorzystaniem złożonych kluczy obcych. QGIS w pełni obsługuje teraz edycję obiektów nadrzędnych i potomnych powiązanych za pomocą więcej niż jednego atrybutu. Ta funkcja jest dostępna na zakładce Właściwości projektu -\> Relacje.

![obraz34](images/entries/6b2177a5781bc2d5cdfb63f121501a734897e4a1.webp)

Tę funkcję sfinansowała [Kalifornijska Służba Geologiczna](https://www.conservation.ca.gov/cgs)

Tę funkcję opracował [OPENGIS.ch](https://www.opengis.ch)
### Funkcja: Dodawanie cyklicznych zależności danych
Zdarzyły ci się problemy z przyciąganiem podczas edycji obiektu modyfikowanego przez kogoś innego (lub złośliwy wyzwalacz bazy danych)? Zależności danych pozwalają odświeżać zawartość zależnych warstw po zmianie danych. Usprawniliśmy obsługę zależności w QGIS, umożliwiając odświeżanie samej modyfikowanej warstwy, co stanowi pewnego rodzaju zależność cykliczną (na przykład warstwa punktowa i warstwa liniowa zależne od siebie nawzajem). Koniec z przyciąganiem do obiektów widm!

Więcej informacji w [propozycji zmian](https://github.com/qgis/QGIS/pull/30947)

![obraz35](images/entries/3b93e7b25eef3e3f149ba8db022e467258a74116.webp)

Ta funkcja została sfinansowana przez [QGIS.org](https://qgis.org)

Tę funkcję opracował [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
## Formularze i widżety
### Funkcja: Aktualizacja zależnych widżetów w czasie rzeczywistym
Aktualizuje wartości widżetów w czasie rzeczywistym podczas edycji pól, do których się odwołują. Gdy widżet A zawiera wartość domyślną zależną od widżetu B, jest ona aktualizowana natychmiast po edycji widżetu B.

![obraz36](images/entries/0f24e8e2746cb4b7890d015c2ae476f1f1bf96ef.webp)

Tę funkcję sfinansował [kanton Szafuza](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Tę funkcję opracował [David Signer (OPENGIS.ch)](http://www.opengis.ch)
## Narzędzia analizy
### Funkcja: Zapisane wyrażenia filtrujące dla tabel atrybutów
Poprzednie wersje QGIS pozwalały filtrować tabele atrybutów za pomocą własnych wyrażeń, ale wyrażenia te były tracone po każdym zamknięciu tabeli atrybutów. Teraz dodaliśmy do okna dialogowego tabeli atrybutów możliwość zapisywania własnych filtrów opartych na wyrażeniach i zarządzania nimi. Możesz teraz tworzyć własny zbiór przydatnych filtrów, które zawsze będą dostępne do ponownego użycia za pomocą kilku prostych kliknięć myszą!

![obraz37](images/entries/d6791d32d649fdc3b2e86aa257a33796391e13e0.webp)

Tę funkcję sfinansował [kanton Szafuza](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Tę funkcję opracował [David Signer (OPENGIS.ch)](https://www.opengis.ch)
### Funkcja: Nowe operatory w kalkulatorze rastra
Prosicie, a my słuchamy: `abs` , `min` i `max` są już dostępne w interfejsie użytkownika kalkulatora rastra!

![obraz38](images/entries/8a0081e087a6f9ff9180615f34bb56ea6dccc649.webp)

Tę funkcję opracował [Alessandro Pasotti](https://www.qcooperative.net)
## Processing
### Funkcja: Nowy algorytm \"Punkt na warstwę\"
Ten algorytm tworzy nową warstwę wektorową zawierającą pojedynczy obiekt o geometrii odpowiadającej parametrowi punktowemu. Można go używać w modelach do przekształcania punktu wejściowego w warstwę, którą następnie można wykorzystać w innych algorytmach wymagających warstwy na wejściu.

![obraz39](images/entries/9f61759f0b8d6a61ea070a5328c4f641c582778e.webp)

Tę funkcję opracował Olivier Dalang
### Funkcja: Zaawansowane parametry modelu
Tworząc wejścia modelu przetwarzania, możesz teraz oznaczyć te parametry wejściowe jako ustawienia \"Zaawansowane\". (Zaawansowane parametry są domyślnie ukryte, gdy użytkownicy uruchamiają Twój model z panelu algorytmów przetwarzania)

![obraz40](images/entries/d9224e26da62b092d56fd091195942d4142e9bd7.webp)

Tę funkcję opracował Alex Bruy
### Funkcja: Wszystkie algorytmy oparte na GDAL obsługują teraz dowolnie wpisywane \"dodatkowe parametry\"
Dodaliśmy opcjonalny parametr \"Dodatkowe parametry wiersza poleceń\" do wszystkich algorytmów GDAL , przydatny, gdy trzeba przekazać określony argument lub argumenty wiersza poleceń, które nie są dostępne w interfejsie algorytmu.

![obraz41](images/entries/18f42d184246ed167be10dee72f5000671d7ac01.webp)

Tę funkcję opracował Alex Bruy
### Funkcja: Rozmiar metakafelka dla kafelków XYZ
Podczas generowania kafelków XYZ można teraz określić własny rozmiar metakafelka. Większe wartości mogą przyspieszyć renderowanie kafelków i poprawić etykietowanie (mniej luk bez etykiet) kosztem większego zużycia pamięci.

![obraz42](images/entries/471f15d2616ffc1531c8eef95d4d8ed87d161998.webp)

Autorem tej funkcji jest Martin Dobias
### Funkcja: Nowy typ parametru dla kolorów
QGIS 3.10 wprowadza nowy typ parametru do stosowania w modelach i skryptach przetwarzania, który pozwala użytkownikom wskazać wartość koloru. Przydatny we wszystkich modelach i algorytmach, które wymagają wartości koloru jako danych wejściowych!

![obraz43](images/entries/87cae0401b93aa308c156a615e63a71e98d25980.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Nowy algorytm \"Utwórz bazę danych stylów z projektu\"
Ten algorytm wyodrębnia wszystkie obiekty stylów (symbole, palety kolorów, formaty tekstu i ustawienia etykiet) z projektu QGIS i zapisuje je w nowej bazie danych stylów w formacie XML, którą można następnie zarządzać i importować za pomocą okna dialogowego Menedżera stylów.

![obraz44](images/entries/8d6075eb1c4fc38b76f9761836048e940be408f8.webp)

Tę funkcję sfinansowało [SMEC/SJ](https://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Filtr plików i wartości domyślne dla wejść plikowych i katalogowych w modelach
Dla wejść plikowych i katalogowych w modelach przetwarzania dodaliśmy nowe ustawienie filtra plików (z kilkoma standardowymi formatami plików dostępnymi jako opcjonalne ustawienia wstępne), a także umożliwiliśmy ustawienie wartości domyślnej dla tych wejść.

![obraz45](images/entries/94fe90f54308a81c5f031066c132e1ad5e8e6ac2.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Nowy algorytm \"Połącz bazy danych stylów\"
Nowy algorytm \"Połącz bazy danych stylów\" łączy wiele baz danych stylów QGIS w jedną wynikową bazę danych stylów. Jeśli w różnych źródłowych bazach danych występują symbole o tych samych nazwach, ich nazwy zostaną zmienione tak, aby były unikalne w wynikowej, połączonej bazie danych. Algorytm ma ułatwić użytkownikom łączenie wielu oddzielnych baz danych stylów w jedną wspólną bazę danych.

Świetnie sprawdza się przy łączeniu wyników uzyskanych przez uruchomienie algorytmu \"Utwórz bazę danych stylów z projektu\" w trybie wsadowym!

![obraz46](images/entries/479f2a711f8c4b254e72348eda3c79187d4117f2.webp)

Tę funkcję sfinansowało [SMEC/SJ](https://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Generowanie kafelków XYZ przy użyciu wielu wątków
Istniejący algorytm Generuj kafelki XYZ został zoptymalizowany i może teraz generować kafelki przy użyciu wielu wątków przetwarzania.

![obraz47](images/entries/60aac076d447f244dd232a8e8766a109032a9540.webp)

Funkcję opracował Isghj5
### Funkcja: Nowe algorytmy do eksportowania zakładek do warstw mapy i importowania zakładek z warstw mapy
Aby uzupełnić gruntowne zmiany w obsłudze zakładek przestrzennych w QGIS 3.10, dodaliśmy nowe algorytmy przetwarzania, które umożliwiają tworzenie wielu nowych zakładek odpowiadających obiektom z warstwy lub eksportowanie zasięgów istniejących zakładek przestrzennych do nowej warstwy poligonowej.

![obraz48](images/entries/d0471bc7ea65e476537c8828a7850a64ca9120ef.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Nowy algorytm \"Podziel obiekty według znaku\"
Ten zupełnie nowy algorytm dzieli obiekty na wiele obiektów wyjściowych, rozdzielając wartość pola za pomocą wskazanego znaku.

Na przykład, jeśli warstwa zawiera obiekty z wieloma wartościami rozdzielonymi przecinkami w jednym polu, ten algorytm pozwala rozdzielić te wartości między wiele obiektów wyjściowych. Geometrie i pozostałe atrybuty pozostają w wyniku bez zmian.

Opcjonalnie ciąg znaków separatora może być wyrażeniem regularnym, co zapewnia większą elastyczność.

Ten algorytm zaprojektowano do użytku w modelach, które muszą przetwarzać pliki wejściowe z wieloma połączonymi wartościami w jednym atrybucie, np. podczas geokodowania tabeli z ciągami znaków w formacie \"address1,address2,address3\".

![obraz49](images/entries/a0adf902641c8ace142d9749e632e114262342cd.webp)

Tę funkcję sfinansowało [SMEC/SJ](https://www.smec.com/en_au)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Nowy algorytm Przewyższenia wzdłuż linii
Algorytm \"Przewyższenia wzdłuż linii\", wcześniej dostępny jako wtyczka, dodano do standardowego zestawu narzędzi QGIS. Algorytm oblicza skumulowane różnice wysokości dla linii w wejściowej warstwie liniowej na podstawie wartości Z wierzchołków linii. Zwraca kopię wejściowej warstwy liniowej z dodatkowymi atrybutami zawierającymi sumy podejść i zejść oraz minimalne i maksymalne wartości Z dla każdej linii.

![obraz50](images/entries/1b68212fa4a991c79f7d352b5ee3798d0e9a10a3.webp)

Tę funkcję opracowali [Håvard Tveite (NMBU) i Matteo Ghetta (Faunalia)](https://www.faunalia.eu)
### Funkcja: Przeniesienie algorytmu Utwórz siatkę do C++
Przenieśliśmy algorytm Utwórz siatkę z Pythona do C++, aby przyspieszyć jego działanie. Algorytm działa teraz znacznie szybciej, a także potrafi w rozsądnym czasie tworzyć regularne siatki wektorowe z punktów\|linii\|prostokątów\|rombów\|sześciokątów o wysokiej rozdzielczości i ogromnym zasięgu (np. obejmującym całe kraje).

![obraz51](images/entries/6ef35bc88e69aaf92f5f223249bf792ffd4d28d5.webp)

Tę funkcję sfinansował [Clemens Raffler](https://twitter.com/root676)

Tę funkcję opracował [Clemens Raffler](https://github.com/root676)
## Przeglądarka
### Funkcja: Wyodrębnianie symboli z projektów QGIS w przeglądarce
Panel przeglądarki QGIS zyskuje coraz więcej możliwości! W wersji 3.10 dodaliśmy nową opcję dostępną po kliknięciu projektu QGIS prawym przyciskiem myszy w przeglądarce: \"Wyodrębnij symbole\". Wybranie tej opcji otwiera okno dialogowe menedżera stylów ze wszystkimi symbolami, paletami kolorów, formatami tekstu i ustawieniami etykiet z wybranego projektu, umożliwiając łatwe eksportowanie i przeglądanie tych symboli.

![obraz52](images/entries/4c9dd54203cbce44f91e85ed1ff01f1cbb4a40c5.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
## General
### Funkcja: Wyświetlanie aktualności na stronie powitalnej
Na stronie powitalnej jest teraz wyświetlany kanał z wybranymi aktualnościami QGIS. Wreszcie mamy bezpośredni kanał przekazywania wiadomości o projekcie WSZYSTKIM naszym użytkownikom! Spodziewajcie się wielu ciekawych aktualności, wskazówek i informacji o wydarzeniach związanych z QGIS!

![obraz53](images/entries/d3822539302bcd15ae05ef697abafaa1aa5c3ae4.webp)

Tę funkcję sfinansowało QGIS.org

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Jednostki tysiącznych (według definicji SI) i tysiącznych (NATO)
QGIS 3.10 umożliwia pomiar kątów w dwóch nowych jednostkach: tysiącznych (według definicji SI) i tysiącznych (NATO).

![obraz54](images/entries/f208b7c32bfe608a448dc2e9359de20e3e4397dd.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Filtrowanie w oknie dialogowym dostosowywania interfejsu
W oknie dialogowym dostosowywania interfejsu dodaliśmy nowe pole \"wyszukiwania\", które pozwala filtrować widżety i łatwo znaleźć ten, który chcesz dostosować\...

![obraz55](images/entries/57f395b303ba963e67242e0f2cfe7104e61f2ad0.webp)

Autor tej funkcji: DelazJ
### Funkcja: Ulepszone automatyczne naprawianie niedziałających warstw
Po naprawieniu ścieżki warstwy w projekcie QGIS 3.10 automatycznie przejrzy wszystkie pozostałe niedziałające ścieżki i spróbuje naprawić te, które również wskazywały na tę samą pierwotną, niedziałającą ścieżkę pliku. Naszym zdaniem każda zmiana, która przyspiesza naprawianie niedziałających ścieżek warstw, jest mile widziana!

![obraz56](images/entries/0119e6f0b3d950d613d224d7bbd53a38575b3579.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Zakładki przestrzenne z nowymi możliwościami!
W QGIS 3.10 całkowicie przebudowaliśmy sposób wyświetlania zakładek przestrzennych i zarządzania nimi. Zakładki przestrzenne są teraz widoczne w panelu przeglądarki i można je przegrupowywać we własne foldery tematyczne. Znacznie ułatwia to przeglądanie zakładek i zarządzanie nimi.

Dodaliśmy również zupełnie nowe okno dialogowe edytora zakładek z widżetem zasięgu, który znacznie ułatwia edycję zakładek.

Zakładki można teraz również przeciągać i upuszczać na widoki mapy, co pozwala przybliżać dodatkowe widoki do określonej zakładki. Dzięki temu zakładki dobrze sprawdzają się w projektach z wieloma widokami mapy — wystarczy upuścić zakładkę na wybrany widok, aby go przybliżyć.

![obraz57](images/entries/8329961bfa04631c5a970888f9a21bad66ddc6fa.webp)

Tę funkcję opracowali Mathieu Pellerin, Nyall Dawson
### Funkcja: Działanie \"Ponownie zaznacz obiekty\" w menu Edycja -\> Zaznacz
Zdarzyło ci się przez 10 minut mozolnie zaznaczać obiekty interaktywnie, tylko po to, by przypadkowym kliknięciem myszy odznaczyć je wszystkie? Jeśli tak, ta funkcja jest właśnie dla ciebie! Teraz możesz przywrócić zaznaczenie obiektów warstwy po jego wyczyszczeniu za pomocą nowej opcji \"Ponownie zaznacz obiekty\" w menu Edycja.

![obraz58](images/entries/e1234a3ca30866b91f64f97b83fdf0fb90838cb6.webp)

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Równoległe budowanie indeksu przyciągania
Celem było zrównoleglenie obliczeń pamięci podręcznej przyciągania dla poszczególnych warstw (obecnie wykonywanych sekwencyjnie) i sprawienie, by nie blokowały pracy. Dzięki temu można nadal korzystać z QGIS, nawet gdy trwa budowanie pamięci podręcznej przyciągania. Użytkownik może na przykład rozpocząć edycję węzła w trakcie budowania tej pamięci.

Tę funkcję opracowała firma Oslandia
### Funkcja: Szablony projektów QGIS
QGIS 3.10 umożliwia korzystanie z szablonów projektów bezpośrednio ze strony powitalnej. Ponadto można teraz udostępniać szablony projektów całej organizacji, umieszczając je w katalogu systemowym, obok istniejącej już możliwości umieszczania ich w katalogu profilu użytkownika.

![obraz59](images/entries/5adaa5a973e0b232bae3a8dbab8739c8887ac70e.webp)

Tę funkcję sfinansował [projekt QGIS](https://www.qgis.org)

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Źródła danych
### Funkcja: Obsługa odczytu i zapisu plików .shz i .shp.zip
W kompilacjach QGIS opartych na GDAL 3.1 można teraz otwierać i edytować jednowarstwowe pliki Shapefile skompresowane w formacie ZIP (.shz) oraz ich wielowarstwowe odpowiedniki (.shp.zip). Niezależnie od tego, po której stronie stoisz w sporze Shapefile kontra GeoPackage, z pewnością docenisz możliwość uporządkowania katalogów i przechowywania plików Shapefile w jednym pliku!

Tę funkcję opracował Even Rouault
### Funkcja: Uwierzytelnianie w dostawcy danych Oracle
Zaktualizowaliśmy dostawcę danych bazy Oracle, dodając pełną obsługę wbudowanego systemu uwierzytelniania QGIS.

Tę funkcję opracował Jürgen Fischer
### Funkcja: Ulepszona obsługa rastrów PostGIS
Warstwy rastrowe PostGIS są teraz widoczne w panelu przeglądarki oraz w oknie dialogowym Menedżera źródeł danych, co pozwala łatwo nimi zarządzać i dodawać je do projektów. Obecnie przeglądarka obsługuje tylko odczyt — nie można za jej pomocą przeciągać rastrów do bazy danych PostGIS.

Tę funkcję opracował Alessandro Pasotti
### Funkcja: Oracle - Obsługa transakcji bazodanowych
W wersji 3.10 ulepszyliśmy dostawcę danych Oracle i dodaliśmy obsługę edycji warstw za pomocą transakcji.

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Wymiary Z/M w warstwach tekstu rozdzielanego
Dodaliśmy opcjonalną obsługę pól Z i M do dostawcy danych tekstu rozdzielanego w QGIS, co pozwala tworzyć warstwy z wymiarem Z lub M bezpośrednio z plików CSV.

![obraz60](images/entries/bfaa5fc4c03d27e5345475172f5e7bdb20a4f6ff.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Statyczni dostawcy danych
Jedną z ogromnych prac wykonanych przez nas na potrzeby QGIS 3.10, choć niewidocznych dla użytkowników, była refaktoryzacja infrastruktury dostawców danych. Teraz dostawcy danych umożliwiają zarówno linkowanie dynamiczne, jak i statyczne. Był to warunek konieczny do kompilowania bibliotek QGIS na platformach, które nie obsługują linkowania dynamicznego (iOS), a zarazem pozwala to dystrybuować narzędzia oparte na QGIS, takie jak aplikacja Input do zbierania danych, na urządzenia z systemem iOS!

Tę funkcję sfinansowała firma [Lutra Consulting Ltd.](http://www.lutraconsulting.co.uk)

Tę funkcję opracowali [Peter Petrik, Martin Dobias](http://www.lutraconsulting.co.uk/about)
## QGIS Server
### Funkcja: Korzystanie z SVG w QGIS Server
Wcześniejsze wersje QGIS Server miały problemy z renderowaniem, gdy w projekcie używano zdalnych plików SVG (np. udostępnianych przez zewnętrzne serwery http). Ulepszyliśmy sposób pobierania tych zasobów przez QGIS Server. Teraz można używać w warstwach ścieżek do zdalnych plików SVG i publikować te warstwy jako WMS bez problemów z renderowaniem w QGIS Server.

![obraz61](images/entries/71d731c71f864fcb542f2f7ec52c68e4c03068d3.webp)

Tę funkcję sfinansował [Ifremer](https://sextant.ifremer.fr/)

Tę funkcję opracował [René-Luc D\'Hont (3Liz)](https://www.3liz.com/)
### Funkcja: Wymiar WMS
W QGIS 3.10 serwer WMS może obsługiwać różne typy wymiarów, takie jak czas, wysokość i inne. Wymiar musi być zdefiniowany na poziomie warstwy i może być używany przez klienta WMS do filtrowania żądanych informacji. WMS Time jest częścią WMS Dimension.

![obraz62](images/entries/45744c5a4a4c94e1c71a91bcfa7b672333002e75.webp)

Tę funkcję sfinansował [Ifremer](https://sextant.ifremer.fr/)

Tę funkcję opracował [René-Luc D\'Hont (3Liz)](https://www.3liz.com/)
### Funkcja: Obsługa OAPIF (znanego też jako WFS3) na serwerze
QGIS Server 3.10 jest jednym z pierwszych serwerów geoprzestrzennych obsługujących nowy standard [OGC API - Obiekty - Część 1: Rdzeń](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html) (znany również jako WFS3)!

Jest to zupełnie nowa implementacja, która udostępnia usługę opartą na HTML i JSON do tworzenia internetowych aplikacji mapowych, w tym prosty interfejs WebGIS, dostępny od razu i łatwy do dostosowania dzięki systemowi szablonów HTML.

Więcej informacji można znaleźć w [dokumentacji](https://docs.qgis.org/testing/en/docs/user_manual/working_with_ogc/server/services.html#wfs3-ogc-api-features)

![obraz63](images/entries/81af9beefcd8522ecc0f953b2a6b9b4895e35675.webp)

Tę funkcję opracował [Alessandro Pasotti](https://www.qcooperative.net)
## Programowalność
### Funkcja: Nowa klasa QgsBookmarkManager
Ta nowa klasa, powiązana z QgsProject i QgsApplication, zapewnia stabilny, wspierany sposób zarządzania zakładkami projektu i zakładkami globalnymi (w przeciwieństwie do starego, nieudokumentowanego i niestabilnego podejścia polegającego na bezpośrednim modyfikowaniu kluczy projektu lub bazy danych sqlite). Teraz Twoje wtyczki i skrypty mogą odczytywać i modyfikować zakładki przestrzenne oraz nimi zarządzać!

Tę funkcję sfinansowała firma [North Road](http://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](http://north-road.com)
### Funkcja: Nowe API dostawców do obsługi połączeń z bazami danych
Dzięki finansowaniu z programu grantowego QGIS możesz teraz używać [nowego API](https://github.com/qgis/QGIS/pull/31190) do zarządzania połączeniami z DB w jednolity sposób. Nowe API połączeń udostępnia również zestaw przydatnych metod, których autorzy wtyczek mogą używać do uzyskiwania informacji o tabelach, schematach itp., a także do wykonywania dowolnych zapytań SQL i odbierania wyników w wygodnej w użyciu tablicy Pythona.

Tę funkcję sfinansował QGIS

Tę funkcję opracował [Alessandro Pasotti](https://www.qcooperative.net)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Alessandra Pasottiego
| Tytuł błędu | URL zgłoszenia (jeśli zgłoszono) | URL PR lub commitu | PR lub commit z poprawką przeniesioną do wersji 3.4 |
| --- | --- | --- | --- |
| Awaria podczas usuwania elementów układu wydruku | [#31549](https://github.com/qgis/QGIS/issues/31549) |  |  |
| Błąd Pythona w DB Managerze | [#31457](https://github.com/qgis/QGIS/issues/31457) |  |  |
| QGIS 3.4.11: Kliknięcie adresu URL pliku PDF w odpowiedzi GetFeatureInfo powoduje błąd | [#31542](https://github.com/qgis/QGIS/issues/31542) | Już naprawione (przeze mnie) w wersji 3.8 i gałęzi głównej |  |
| Monitorowanie pliku nie dodaje nowych kolumn | [#31452](https://github.com/qgis/QGIS/issues/31452) |  |  |
| Utrata tła etykiet ze starszego projektu/stylu | [#31427](https://github.com/qgis/QGIS/issues/31427) | [PR #3164](https://github.com/qgis/QGIS/pull/31647) |  |
| Okno dialogowe \"Formaty tekstu\" wyświetla edytowalne właściwości bufora, mimo że opcja \"Rysuj bufor tekstu\" jest niezaznaczona | [#31428](https://github.com/qgis/QGIS/issues/31428) | [PR #3173](https://github.com/qgis/QGIS/pull/31734) |  |
| Widżet zakładki Symbolizacja nie rozszerza się w poziomie do szerokości okna dialogowego właściwości warstwy | [#31449](https://github.com/qgis/QGIS/issues/31449) | [PR #3166](https://github.com/qgis/QGIS/pull/31665) |  |
| Monitorowanie pliku nie dodaje nowych kolumn | [#31452](https://github.com/qgis/QGIS/issues/31452) |  |  |
| Niezgłoszony błąd, ale powiązany z #31452 | [PR #3168](https://github.com/qgis/QGIS/pull/31688) |  |  |
| Nie można dodać usługi WMS w QGIS, ten sam URL działa w innych klientach | [#31661](https://github.com/qgis/QGIS/issues/31661) |  |  |
| QGIS Server - Pobranie informacji o możliwościach usługi nie powiodło się: negocjacja SSL nie powiodła się | [#31675](https://github.com/qgis/QGIS/issues/31675) |  |  |
| prawdopodobna regresja przy mnożeniu wyrażeń warunkowych w kalkulatorze rastrów | [#31193](https://github.com/qgis/QGIS/issues/31193) | [PR #3169](https://github.com/qgis/QGIS/pull/31690) |  |
| Niedziałające akcje GPKG w przeglądarce | [#31730](https://github.com/qgis/QGIS/issues/31730) | [PR #3173](https://github.com/qgis/QGIS/pull/31731) |  |
| Zmiana rozmiaru okna dialogowego Menedżera źródeł danych nie zmienia rozmiaru nieaktywnych paneli | [#31732](https://github.com/qgis/QGIS/issues/31732) | [PR #3174](https://github.com/qgis/QGIS/pull/31741) |  |
| Przetwarzanie w miejscu geometrii wieloczęściowych na jednoczęściowe nie obsługuje ograniczeń unikalności | [#31634](https://github.com/qgis/QGIS/issues/31634) | [PR #3175](https://github.com/qgis/QGIS/pull/31750) | [PR #3181](https://github.com/qgis/QGIS/pull/31810) |
| awaria podczas dodawania legendy za pomocą Pythona | [#31713](https://github.com/qgis/QGIS/issues/31713) |  |  |
| Interfejs: legenda nie odświeża się po zmianie granic klas | [#31643](https://github.com/qgis/QGIS/issues/31643) | Problem nie występuje | [PR #3183](https://github.com/qgis/QGIS/pull/31834) |
| Interfejs: komunikat o błędzie warstwy PostGIS jest niepomocny, znika i nie powinien się pojawiać | [#31799](https://github.com/qgis/QGIS/issues/31799) | [PR #3184](https://github.com/qgis/QGIS/pull/31841) |  |
| Kontekstowe żądanie GetLegendGraphics (BBOX) na serwerze kończy się błędem, jeśli nie podano WIDTH i HEIGHT | [#31846](https://github.com/qgis/QGIS/issues/31846) | [PR #3186](https://github.com/qgis/QGIS/pull/31865) | [PR #3188](https://github.com/qgis/QGIS/pull/31882) |
| Awaria podczas wydłużania/przycinania | [#31864](https://github.com/qgis/QGIS/issues/31864) |  |  |
| Interfejs: każde kliknięcie strzałki zmiany liczby klas wyzwala działanie dwukrotnie | [#31635](https://github.com/qgis/QGIS/issues/31635) | [PR #3187](https://github.com/qgis/QGIS/pull/31871) |  |
| Projekt GPKG nie jest oznaczany jako zmieniony po usunięciu go z magazynu | [#30550](https://github.com/qgis/QGIS/issues/30550) | [PR #3187](https://github.com/qgis/QGIS/pull/31876) |  |
| Napraw niezgłoszony problem z konwersją QVariantList do JSON w QgsJsonUtils | nie zgłoszono | [PR #3192](https://github.com/qgis/QGIS/pull/31920) |  |
| Awaria podczas dodawania WMS | [#31927](https://github.com/qgis/QGIS/issues/31927) | [#31927](https://github.com/qgis/QGIS/issues/31927) | [PR #3197](https://github.com/qgis/QGIS/pull/31979) |
| Zmiana znaku w kalkulatorze rastra nie działa przy włączonym OpenCL | [#32023](https://github.com/qgis/QGIS/issues/32023) | [PR #3202](https://github.com/qgis/QGIS/pull/32026) |  |
| Jednostki mapy dla przyciągania są zawsze wyświetlane jako \"metry, nawet gdy projekt używa innych jednostek | [#31961](https://github.com/qgis/QGIS/issues/31961) | [PR #3201](https://github.com/qgis/QGIS/pull/32018) |  |
| Kalkulator rastra QGIS tworzy rastry zawierające wyłącznie wartości NoData | [#32025](https://github.com/qgis/QGIS/issues/32025) | [PR #3202](https://github.com/qgis/QGIS/pull/32026) |  |
| Problem z otwieraniem projektów z PostgreSQL | [#32050](https://github.com/qgis/QGIS/issues/32050) | [PR #3206](https://github.com/qgis/QGIS/pull/32062) |  |
| GetLegendGraphic wyświetla wszystkie symbole jako identyczne w legendzie opartej na zawartości | [#32020](https://github.com/qgis/QGIS/issues/32020) |  |  |
| WFS nie rozpoznaje deklarowanego ciągu znaków outputFormat dla GeoJSON | [#32065](https://github.com/qgis/QGIS/issues/32065) | [PR #3210](https://github.com/qgis/QGIS/pull/32106) |  |
| tworzenie indeksów w GeoPackage kończy się niepowodzeniem (QGIS 3.8.3) | [#32094](https://github.com/qgis/QGIS/issues/32094) |  |  |
| Opcja importu \"Twórz geometrie jednoczęściowe zamiast wieloczęściowych\" w DB Manager nie działa | [#32089](https://github.com/qgis/QGIS/issues/32089) | [PR #3210](https://github.com/qgis/QGIS/pull/32108) |  |
| GetLegendGraphic wyświetla wszystkie symbole jako identyczne w legendzie opartej na zawartości | [#32020](https://github.com/qgis/QGIS/issues/32020) | [PR #3212](https://github.com/qgis/QGIS/pull/32120) |  |
| Problem z legendą kontekstową WFS, gdy układ współrzędnych widoku mapy różni się od układu współrzędnych warstwy | nie zgłoszono | [PR #3212](https://github.com/qgis/QGIS/pull/32120) |  |
| PostGIS/geojson: Nie można wprowadzać liczb ujemnych w polach typu int | [#32149](https://github.com/qgis/QGIS/issues/32149) | [PR #3216](https://github.com/qgis/QGIS/pull/32161) |  |
| Zakładka Informacje we właściwościach warstwy WMS nie reaguje, jeśli usługa WMS zawiera wiele warstw | [#32213](https://github.com/qgis/QGIS/issues/32213) | [PR #3226](https://github.com/qgis/QGIS/pull/32269) |  |
| Interfejs źródła danych - wielowierszowe komentarze tabel PostgreSQL utrudniają odczyt tabeli w widoku siatki | [#32257](https://github.com/qgis/QGIS/issues/32257) | [PR #3233](https://github.com/qgis/QGIS/pull/32336) |  |
| Kolejne przypadki dereferencji pustych wskaźników przy wyłączonych wtyczkach | [#32347](https://github.com/qgis/QGIS/issues/32347) | [PR #3235](https://github.com/qgis/QGIS/pull/32351) |  |
| dereferencje pustych wskaźników, gdy wtyczki są wyłączone | [#32338](https://github.com/qgis/QGIS/issues/32338) | [PR #3234](https://github.com/qgis/QGIS/pull/32345) |  |
| W narzędziach \"Połącz obiekty\" i \"połącz atrybuty obiektów\" nie działają funkcje numeryczne | [PR #3236](https://github.com/qgis/QGIS/pull/32360) | [PR #3236](https://github.com/qgis/QGIS/pull/32360) |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it/)
### Nowość: Poprawki błędów autorstwa Alexandra Bruya
| Tytuł błędu | URL zgłoszenia (jeśli zgłoszono) | URL PR lub commitu | PR lub commit z poprawką przeniesioną do wersji 3.4 |
| --- | --- | --- | --- |
| Skrypty GDAL w module Przetwarzanie wymagają ujmowania nazw atrybutów w cudzysłowy | [#30878](https://github.com/qgis/QGIS/issues/30878) | [PR #3171](https://github.com/qgis/QGIS/pull/31712) | [PR #3171](https://github.com/qgis/QGIS/pull/31717) |
| Algorytmy GDAL w module przetwarzania nie obsługują poprawnie wejściowych warstw WFS | [#29663](https://github.com/qgis/QGIS/issues/29663) | [PR #3173](https://github.com/qgis/QGIS/pull/31735) |  |
| Plików shp w archiwach zip nie można używać w module przetwarzania z zewnętrznymi dostawcami (SAGA, GRASS\...) | [#29001](https://github.com/qgis/QGIS/issues/29001) | [PR #3174](https://github.com/qgis/QGIS/pull/31744) | [PR #3178](https://github.com/qgis/QGIS/pull/31787) |
| Nie można przełączać opcji używania zaznaczonych obiektów w polu kombi wyboru warstwy w module przetwarzania | [#30636](https://github.com/qgis/QGIS/issues/30636) | [PR #3173](https://github.com/qgis/QGIS/pull/31739) |  |
| Łączenie z bazą danych PostGIS przez \"Warstwa - Dodaj warstwę PostGIS\" nie działa w przypadku baz danych z nietypowymi nazwami tabel | [#27040](https://github.com/qgis/QGIS/issues/27040) | [PR #3176](https://github.com/qgis/QGIS/pull/31763) |  |
| GRASS v.build.polylines nie działa w QGIS 3.4.10 | [#31037](https://github.com/qgis/QGIS/issues/31037) |  |  |
| Algorytmy przetwarzania napisane z użyciem dekoratora \@alg nie otrzymują ikony koła zębatego | [#31252](https://github.com/qgis/QGIS/issues/31252) | [PR #3188](https://github.com/qgis/QGIS/pull/31887) |  |
| v.drape - brak eksportu 25D w formacie SpatiaLite | [#30066](https://github.com/qgis/QGIS/issues/30066) |  |  |
| Adres URL usługi nie może zawierać niestandardowych parametrów zapytania | [#26761](https://github.com/qgis/QGIS/issues/26761) |  |  |
| Przetwarzanie: błąd Pythona podczas uruchamiania | [#29535](https://github.com/qgis/QGIS/issues/29535) |  |  |
| Zapis danych wyjściowych algorytmu przetwarzania „Pakietuj warstwy” do domyślnej lokalizacji tymczasowej nie daje żadnego wyniku | [#30535](https://github.com/qgis/QGIS/issues/30535) |  |  |
| \[Georeferencja\] Skrypt GDAL nie ustawia docelowego SR | [#31353](https://github.com/qgis/QGIS/issues/31353) | [PR #3189](https://github.com/qgis/QGIS/pull/31898) |  |
| Algorytm przetwarzania \"Utwórz wirtualną warstwę wektorową\" nie działa teraz w niektórych przypadkach | [#29336](https://github.com/qgis/QGIS/issues/29336) | [PR #3190](https://github.com/qgis/QGIS/pull/31901) |  |
| Niezgłoszony problem z brakującym importem w oknie dialogowym algorytmów przetwarzania | nie zgłoszono | [PR #3190](https://github.com/qgis/QGIS/pull/31902) |  |
| DB Manager: błąd Pythona po kliknięciu \"Edytuj tabelę\", gdy tabela jest rastrem PostGIS | [#30214](https://github.com/qgis/QGIS/issues/30214) | [PR #3190](https://github.com/qgis/QGIS/pull/31904) |  |
| DB Manager: zmiana nazwy kolumny geometrii PostGIS powoduje utratę jej typu geometrii i SRS | [#27613](https://github.com/qgis/QGIS/issues/27613) | [PR #3192](https://github.com/qgis/QGIS/pull/31929) |  |
| Georeferencja nieprawidłowo wyświetla ostatni obraz po ponownym otwarciu | [#26700](https://github.com/qgis/QGIS/issues/26700) | [PR #3193](https://github.com/qgis/QGIS/pull/31932) |  |
| DB Manager: okno dialogowe tworzenia warstwy powinno zostać zamknięte lub wyczyszczone po wygenerowaniu nowej warstwy | [#25535](https://github.com/qgis/QGIS/issues/25535) | [PR #3195](https://github.com/qgis/QGIS/pull/31956) |  |
| \[Zapisz warstwę wektorową jako\...\] Rozszerzenie w nazwie pliku nie jest zastępowane przy zmianie formatu | [#26054](https://github.com/qgis/QGIS/issues/26054) | [PR #3196](https://github.com/qgis/QGIS/pull/31960) |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował Alexander Bruy
### Funkcja: Poprawki błędów autorstwa Petera Petrika
| Tytuł błędu | URL zgłoszenia (jeśli zgłoszono) | URL PR lub commitu | PR lub commit z poprawką przeniesioną do wersji 3.4 |
| --- | --- | --- | --- |
| Odtwarzalna awaria: pobieranie instancji QgsHighlight zapisanej jako właściwość widżetu | [#30766](https://github.com/qgis/QGIS/issues/30766) | [PR #3173](https://github.com/qgis/QGIS/pull/31733) | [PR #3197](https://github.com/qgis/QGIS/pull/31977) |
| Stylizacja warstw: warstwa siatki nie reaguje na zmianę palety kolorów (za pierwszym razem) | [#29188](https://github.com/qgis/QGIS/issues/29188) | [PR #3198](https://github.com/qgis/QGIS/pull/31981) |  |
| QGIS uległ awarii podczas zamykania w QSortFilterProxyModel | [#31721](https://github.com/qgis/QGIS/issues/31721) |  |  |
| QGIS zawiesza się | [#29742](https://github.com/qgis/QGIS/issues/29742) |  |  |
| Awaria podczas próby zapisania projektu | [#29896](https://github.com/qgis/QGIS/issues/29896) |  |  |
| Awaria przy zamykaniu z aktywną zaawansowaną digitalizacją | [#29143](https://github.com/qgis/QGIS/issues/29143) |  |  |
| Zmiana nazwy aplikacji w macOS powoduje błąd uwierzytelniania | [#32163](https://github.com/qgis/QGIS/issues/32163) |  |  |
| Nie można otworzyć QGIS po aktualizacji do Mac OS Catalina | [#32167](https://github.com/qgis/QGIS/issues/32167) |  |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta
| Tytuł błędu | URL zgłoszenia (jeśli zgłoszono) | URL PR lub commitu | PR lub commit z poprawką przeniesioną do wersji 3.4 |
| --- | --- | --- | --- |
| Awaria QGIS z gałęzi głównej podczas zamykania @ QgsCoordinateTransformPrivate::freeProj w systemie Windows | [#31762](https://github.com/qgis/QGIS/issues/31762) | [PR #3176](https://github.com/qgis/QGIS/pull/31764) | [Zatwierdzenie 08bb3fe](https://github.com/qgis/QGIS/commit/08bb3fea3fc3f574755ecc0a7dc8381a9822e4cd) |
| Awaria QGIS z gałęzi głównej podczas zamykania @ QgsCoordinateTransformPrivate::freeProj w systemie Windows | [#31762](https://github.com/qgis/QGIS/issues/31762) | [PR #3184](https://github.com/qgis/QGIS/pull/31848) | [PR #3185](https://github.com/qgis/QGIS/pull/31850) |
| Usuwanie pary KVP viewparam z żądań obiektów WFS przez QGIS | [#31026](https://github.com/qgis/QGIS/issues/31026) | [PR #3176](https://github.com/qgis/QGIS/pull/31765) | [Propozycja zmian #3188](https://github.com/qgis/QGIS/pull/31883) |
| Awaria: kliknij prawym przyciskiem myszy na obrazie -\>eksport -\>zapisz jako-\>\"zapisz warstwę rastrową jako\" | [#30937](https://github.com/qgis/QGIS/issues/30937) | [Propozycja zmian #3176](https://github.com/qgis/QGIS/pull/31766) | [Propozycja zmian #3178](https://github.com/qgis/QGIS/pull/31780) |
| awaria podczas wykrywania relacji dla warstw PostgreSQL | [#31213](https://github.com/qgis/QGIS/issues/31213) | [Propozycja zmian #3176](https://github.com/qgis/QGIS/pull/31768) | [Propozycja zmian #3177](https://github.com/qgis/QGIS/pull/31779) |
| Eksport rastra jako surowych danych do GeoPackage kończy się niepowodzeniem bez komunikatu o błędzie | [#30644](https://github.com/qgis/QGIS/issues/30644) | [Propozycja zmian #3177](https://github.com/qgis/QGIS/pull/31771) | [Propozycja zmian #3178](https://github.com/qgis/QGIS/pull/31781) |
| QGIS ulega awarii po wyłączeniu sterownika GDAL używanego w projekcie | [#29212](https://github.com/qgis/QGIS/issues/29212) | [Propozycja zmian #3177](https://github.com/qgis/QGIS/pull/31772) | [Propozycja zmian #3180](https://github.com/qgis/QGIS/pull/31802) |
| Awaria podczas eksportu do formatu GS7BG | [#31775](https://github.com/qgis/QGIS/issues/31775) | [PR #3178](https://github.com/qgis/QGIS/pull/31785) | [PR #3183](https://github.com/qgis/QGIS/pull/31836) |
| pgdump nie jest już rozpoznawany jako format przez algorytm konwersji formatu GDAL/OGR | [#31421](https://github.com/qgis/QGIS/issues/31421) | [PR #3181](https://github.com/qgis/QGIS/pull/31811) | nie warto |
| Pliki PBF nie wczytują się poprawnie | [#31062](https://github.com/qgis/QGIS/issues/31062) | [PR #3181](https://github.com/qgis/QGIS/pull/31812) | [PR #31835](https://github.com/qgis/QGIS/pull/31835) |
| Błąd importowania pokrycia z usługi WFS serwera Geoserver | [#29844](https://github.com/qgis/QGIS/issues/29844) | [PR #31813](https://github.com/qgis/QGIS/pull/31813) | [PR #31867](https://github.com/qgis/QGIS/pull/31867) |
| Liczba obiektów z GeoJSON dostępnego online nie jest aktualizowana po odświeżeniu | [#30518](https://github.com/qgis/QGIS/issues/30518) | [PR #31860](https://github.com/qgis/QGIS/pull/31860) | nie warto |
| Zmiany w źródłach danych GeoJSON nie są już zapisywane | [#28580](https://github.com/qgis/QGIS/issues/28580) | GDAL <https://github.com/OSGeo/gdal/pull/1846> | Przeniesiono do gałęzi utrzymaniowych GDAL 3.0 i 2.4 |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Even Rouault](http://www.spatialys.com/)
### Funkcja: Poprawki błędów — Sandro Santilli
| Tytuł błędu | URL zgłoszenia (jeśli zgłoszono) | URL PR lub commitu | PR lub commit z poprawką przeniesioną do wersji 3.4 |
| --- | --- | --- | --- |
| Dodawanie rastrów PostGIS z DB Manager wymaga podania hasła przy każdym dodaniu | [#31162](https://github.com/qgis/QGIS/issues/31162) |  |  |
| \[przetwarzanie\] segmentizebymaxdistance wprowadza QGIS w nieskończoną pętlę obciążającą procesor | [#31832](https://github.com/qgis/QGIS/issues/31832) | [Zmiana 6942b4b9](https://github.com/qgis/QGIS/commit/6942b4b93d252bc3a031db08a34f378d8d3c726d) | [Zmiana 3225f491](https://github.com/qgis/QGIS/commit/3225f4911a1199fc217aeca9fa63d9bf3d1b82c0) |
| Polecenie file INSTALL nie może znaleźć doc/api/html | [#31842](https://github.com/qgis/QGIS/issues/31842) | [Zmiana 3225f491](https://github.com/qgis/QGIS/commit/3225f4911a1199fc217aeca9fa63d9bf3d1b82c0) | n/a |
| QGIS zakończył działanie po otrzymaniu sygnału 11 \# podczas uruchamiania | [#31350](https://github.com/qgis/QGIS/issues/31350) |  |  |
| Pliki repozytorium modyfikowane przez `make check` | [#25830](https://github.com/qgis/QGIS/issues/25830) | [PR #31980](https://github.com/qgis/QGIS/pull/31980) |  |
| Błąd CMake w cmake/FindGEOS.cmake:162 | [#32170](https://github.com/qgis/QGIS/issues/32170) | [Zatwierdzenie bc9bb888](https://github.com/qgis/QGIS/commit/bc9bb8880a3db5a05c697f5d56708757a2ce999d) | [Zatwierdzenie 27f13936](https://github.com/qgis/QGIS/commit/27f13936afd970d766f398584a1ea509dc15b907) |
| Nieprawidłowe zgłaszanie powodzenia przez committChanges dostawcy ogr | [#32144](https://github.com/qgis/QGIS/issues/32144) | [Zatwierdzenie f421dc4f](https://github.com/qgis/QGIS/commit/f421dc4f92cfc019eec9823556d3c8f3e9589d95) | [Zatwierdzenie 136cec24](https://github.com/qgis/QGIS/commit/136cec244111748627c59db151002fddfc5f1708) |
| TestSagaAlgorithms: linia 139, w check_algorithm: obiekt \'NoneType\' nie ma atrybutu \'checkParameterValues\' | [#32143](https://github.com/qgis/QGIS/issues/32143) | [Zatwierdzenie 76b39de1](https://github.com/qgis/QGIS/commit/76b39de1b85375f48d7a5d35ebe39a52224d1809) | n/a |
| Dane PostGIS wczytują się niezwykle wolno | [#26186](https://github.com/qgis/QGIS/issues/26186) | [PR #31858](https://github.com/qgis/QGIS/pull/31858) |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Sandro Santilli](http://strk.kbt.io/)
### Funkcja: Poprawki błędów autorstwa Matthiasa Kuhna
| Tytuł błędu | URL zgłoszenia (jeśli zgłoszono) | URL PR lub commitu | PR lub commit z poprawką przeniesioną do wersji 3.4 |
| --- | --- | --- | --- |
| Awaria przy otwieraniu zakładki symbolizacji nieprawidłowej warstwy | [#32041](https://github.com/qgis/QGIS/issues/32041) | [#32041](https://github.com/qgis/QGIS/issues/32041) | n/a |
| Przeglądy PR | Wiele :D |  |  |
| Pliki qgz są oznaczane jako tymczasowe w systemie Windows | [#32118](https://github.com/qgis/QGIS/issues/32118) |  |  |
| Umożliwienie wyboru typu geometrii w kontekście | [#32121](https://github.com/qgis/QGIS/issues/32121) | [PR #32125](https://github.com/qgis/QGIS/pull/32125) | n/a |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Matthias Kuhn](https://www.opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Paula Blottiere’a
| Tytuł błędu | URL zgłoszenia (jeśli zgłoszono) | URL PR lub commitu | PR lub commit z poprawką przeniesioną do wersji 3.4 |
| --- | --- | --- | --- |
| Naprawa nieprawidłowego schemaLocation w dokumencie GetCapabilities | [#32085](https://github.com/qgis/QGIS/issues/32085) | [PR #32352](https://github.com/qgis/QGIS/pull/32352) |  |
| Nieprawidłowa odpowiedź WMS GetFeatureInfo przy info_format ustawionym na json | [#32326](https://github.com/qgis/QGIS/issues/32326) | [PR #32386](https://github.com/qgis/QGIS/pull/32386)/files |  |
| Parametr SELECTION w QGIS Server nie działa z identyfikatorami Postgres typu bigint lub text | [#29779](https://github.com/qgis/QGIS/issues/29779) |  |  |
| Regresja obsługi krycia w żądaniu WMS GetPrint | [#29317](https://github.com/qgis/QGIS/issues/29317) |  |  |
| Niezgłoszona regresja: nieprawidłowy typ modułu renderującego po wczytaniu pliku stylu QML | niezgłoszona regresja | [PR #32388](https://github.com/qgis/QGIS/pull/32388) |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował Paul Blottiere
### Funkcja: Poprawki błędów autorstwa Nyalla Dawsona
| Tytuł błędu | URL zgłoszenia (jeśli zgłoszono) | URL PR lub commitu | PR lub commit z poprawką przeniesioną do wersji 3.4 |
| --- | --- | --- | --- |
| Naprawiono awarię podczas usuwania układów z okna projektanta | [#32465](https://github.com/qgis/QGIS/issues/32465) | [Zatwierdzenie e643e7f6](https://github.com/qgis/QGIS/commit/e643e7f6abe63aff123e07a0137afdda3987d4e6) | n/a |
| Naprawiono konwersję modelu do kodu Pythona, gdy model nie ma parametrów wejściowych | [Zatwierdzenie 6f1c42e7](https://github.com/qgis/QGIS/commit/6f1c42e7bc9fa6ddfae3bbc1304ebeb53fe6a014) | n/a |  |
| Naprawiono obsługę znaków ucieczki w ciągach znaków podczas konwersji modeli do kodu Pythona | [#32451](https://github.com/qgis/QGIS/issues/32451) | [Zatwierdzenie e3eb4f54](https://github.com/qgis/QGIS/commit/e3eb4f54abdd8c6d4f4de443e3517775e9e565e1) | n/a |
| Naprawiono wyciek pamięci | [Zatwierdzenie 5be31915](https://github.com/qgis/QGIS/commit/5be319157f112a2fdbab7f03d0010d69f1e79157) | n/a |  |
| Naprawiono potencjalne przepełnienie w module renderującym rastry | [Zatwierdzenie 1ba8db41](https://github.com/qgis/QGIS/commit/1ba8db41b67c7c481affd5271864cc2318ce06e4) | n/a |  |
| Przywrócono zmienne projektu na wczesnym etapie jego odczytu | [#32382](https://github.com/qgis/QGIS/issues/32382) | [Zmiana d76835fe](https://github.com/qgis/QGIS/commit/d76835fec5a9217a5ea1996374d142f7319f8d08) | n/a |
| Poprawiono dokumentację narzędzia złączania według najbliższego obiektu, dodano ostrzeżenie w dzienniku | [#32317](https://github.com/qgis/QGIS/issues/32317) | [Zmiana 670c81f9](https://github.com/qgis/QGIS/commit/670c81f9212ada60f56c1c70ee9d37280052622c) | n/a |
| Przechwycono niektóre wyjątki transformacji układu współrzędnych podczas renderowania rastra | [#32301](https://github.com/qgis/QGIS/issues/32301) | [Zmiana 1dfc0c1e](https://github.com/qgis/QGIS/commit/1dfc0c1e4eb8be26bb7214e3978aa6d80974c221) | n/a |
| \[etykietowanie\] Naprawiono niedziałające ustawienia formatowania liczb, dodano testy | [#32393](https://github.com/qgis/QGIS/issues/32393) | [Zmiana b58dd674](https://github.com/qgis/QGIS/commit/b58dd6745fabf8bccd6dbeb684b37393d5953cb7) | n/a |
| Naprawiono obsługę nieprzechwyconego wyjątku transformacji podczas wyznaczania zasięgu warstwy AFS | nie zgłoszono | [Zmiana 857697dd](https://github.com/qgis/QGIS/commit/857697dd9919e80fc03e0c2059e56ce7311e9b49) | n/a |
| Usunięto przyczynę ostrzeżenia Qt pojawiającego się podczas konwersji projektu z wersji 2.18 | nie zgłoszono | [Zmiana 12ad9fca](https://github.com/qgis/QGIS/commit/12ad9fca1ed5027129161ee5b5c764b8374d0b51) | n/a |
| Dodano opcję niepodejmowania żadnego działania (\"Pozostaw jako nieznany układ współrzędnych\") przy wczytywaniu warstwy bez układu współrzędnych | #19762, #27634, #24815 (i prawdopodobnie inne) | [Zmiana ffe66bff](https://github.com/qgis/QGIS/commit/ffe66bff82be16dd90cd95f13331e5be7ca2c628) | n/a |
| Nie wymuszaj użycia WGS84 jako układu zastępczego dla warstw o nieznanym układzie współrzędnych | nie zgłoszono | [Zmiana 93741566](https://github.com/qgis/QGIS/commit/937415663f609fa7e41056aeb1176a0a145accc1) | n/a |
| Naprawiono błąd uniemożliwiający warstwom tymczasowym używanie kodów układów współrzędnych spoza EPSG | niezgłoszony, ale prawdopodobnie stanowiący przyczynę wielu błędów | [Zmiana 2dad68f7](https://github.com/qgis/QGIS/commit/2dad68f76396a419b25fa8dad2b7b16552086740) | n/a |
| Naprawiono awarię po usunięciu sekcji raportu | [#31302](https://github.com/qgis/QGIS/issues/31302) | [Zmiana 3356460c](https://github.com/qgis/QGIS/commit/3356460ce70af15105880d135271595dccfc397c) | [Zmiana d3230ac0](https://github.com/qgis/QGIS/commit/d3230ac0c545604a97fa3028ca3e846bff65004c) |
| Zapewniono, że pierścienie poligonów generowane do renderowania są zawsze zamknięte | nie zgłoszono | [Zmiana a69e38d9](https://github.com/qgis/QGIS/commit/a69e38d9c358faea5ae4a8628add1e6721cc23e8) | n/a |
| Zapobieżono awarii QgsTessellator po dodaniu pustego poligonu | nie zgłoszono | [Zmiana 761b2e77](https://github.com/qgis/QGIS/commit/761b2e778594f4051a72d02b898354f501e336fe) | n/a |
| Naprawiono awarię we wtyczce Kontrola topologii po anulowaniu sprawdzania | nie zgłoszono | [Zmiana 606bcd35](https://github.com/qgis/QGIS/commit/606bcd35143d09cca5b1ec45bdb5b13236e4376b) | n/a |
| Naprawiono sprawdzanie geometrii wieloczęściowych we wtyczce Kontrola topologii | [#28361](https://github.com/qgis/QGIS/issues/28361) | [Zmiana 5101386b](https://github.com/qgis/QGIS/commit/5101386b37fb4d180d32d31663404e3bcc647cec) | n/a |
| Naprawiono awarię przy zamykaniu programu, gdy panel Kontrola topologii jest otwarty i wyświetla wyniki | nie zgłoszono | [Zmiana 64375ad4](https://github.com/qgis/QGIS/commit/64375ad4d28597eb97808f64e1481915df7a676c) | n/a |
| Wyłączono wczytywanie układów wydruku podczas otwierania elementów projektów w przeglądarce | pocztą elektroniczną | [Zmiana 9f1ce084](https://github.com/qgis/QGIS/commit/9f1ce08418db9545ed18d6711c472833f9889e1d) | n/a |
| Dodano flagę QgsProject pozwalającą pominąć wczytywanie układów wydruku podczas odczytu pliku projektu, co zapobiega awariom przy wczytywaniu projektu w wątku działającym w tle | pocztą elektroniczną | [Zmiana d0ed3746](https://github.com/qgis/QGIS/commit/d0ed3746629ae9c9349fe2e9c75550679120026d) | n/a |
| Zrezygnowano z prób wczytywania treści HTML, gdy układ jest tworzony w wątku działającym w tle | pocztą elektroniczną | [Zmiana 53252496](https://github.com/qgis/QGIS/commit/532524961c0880b33e1d7ed4a3ce0805d7f0bc71) | [Zmiana 5fcab0e7](https://github.com/qgis/QGIS/commit/5fcab0e713a1e9ffde8b049f620d4a5cd6a81ff3) |
| Znacznie przyspieszono działanie QgsTessellator | [Zmiana 577e1e96](https://github.com/qgis/QGIS/commit/577e1e962d4004f9cd11a169860e0b099216c963) | n/a |  |
| \[przetwarzanie\] Zapewniono poprawny import wszystkich obiektów używanych przez model | [#32004](https://github.com/qgis/QGIS/issues/32004) | [Zmiana e5e3fe47](https://github.com/qgis/QGIS/commit/e5e3fe473e8e6764f528b4a40095a7a047e9c357) | n/a |
| \[przetwarzanie\] Wyeliminowano mylące użycie parametru typu wyrażenie w algorytmie Losowe punkty w poligonie | [#27640](https://github.com/qgis/QGIS/issues/27640) | [Zmiana 196e15a0](https://github.com/qgis/QGIS/commit/196e15a0ff974622bfa1e7dfdeb9fe8567a7f3b7) | n/a |
| \[układy\] Aktualizacja zmiennych ustawień mapy w interfejsie użytkownika przy zmianie zasięgu lub obrotu mapy | [#24136](https://github.com/qgis/QGIS/issues/24136) | [Zmiana 86c83537](https://github.com/qgis/QGIS/commit/86c83537f9b03816ba5b8f90c8cf8a2820077441) | n/a |
| \[układy\] Naprawiono błąd, przez który zmienne układu ustawione programowo nie były wyświetlane w interfejsie graficznym | [#28837](https://github.com/qgis/QGIS/issues/28837) | [Zmiana 1afdd935](https://github.com/qgis/QGIS/commit/1afdd935cf84cbd702093935a676672d1e349da1) | n/a |
| \[układy\] Zapewniono aktualizację paneli zmiennych po zmianie właściwości układu lub atlasu | [#26402](https://github.com/qgis/QGIS/issues/26402) | [Zmiana 2b31e03a](https://github.com/qgis/QGIS/commit/2b31e03ad0659500a733d71c10c54e17e6817c10) | n/a |
| \[układy\] Przeniesiono ustawienie tła strony do opcji ustawianych osobno dla każdej strony | [#25695](https://github.com/qgis/QGIS/issues/25695) | [Zmiana 45e847ef](https://github.com/qgis/QGIS/commit/45e847ef69b56b4c12774363e20a7a05f49e8618) | n/a |
| Optymalizacja QgsContrastEnhancementFunction | [Zmiana f5c21a0f](https://github.com/qgis/QGIS/commit/f5c21a0fbd72fe840900e0ad35c4af285fbd8a79) | n/a |  |
| \[układy\] Uniemożliwiono usunięcie ostatniej pozostałej strony układu | pocztą elektroniczną | [Zmiana e6ecfdd3](https://github.com/qgis/QGIS/commit/e6ecfdd39bc2ae842c437700508899a9e1aa9dcd) | [Zmiana b65f23f8](https://github.com/qgis/QGIS/commit/b65f23f86b4630b4b5157400a713c36081bd56b9) |
| \[układy\] Naprawiono awarię podczas eksportowania układu bez stron | pocztą elektroniczną | [Zatwierdzenie b784d698](https://github.com/qgis/QGIS/commit/b784d6982826039bd9fa35b7ecd1a362e29c0b04) | [Zatwierdzenie f8355cbb](https://github.com/qgis/QGIS/commit/f8355cbbbe4bdbbae9c3f1b135ed59bbc51226a2) |
| Naprawiono problemy panelu formatowania warunkowego przy wysokim dpi | [Zatwierdzenie 1f033fe8](https://github.com/qgis/QGIS/commit/1f033fe83d63a2edb6ddc2b6d90169e3b814764e) | n/a |  |
| Naprawiono utratę ustawienia czcionki podczas edycji formatowania warunkowego | [Zatwierdzenie 72efc1ed](https://github.com/qgis/QGIS/commit/72efc1edde693800b6604e8ec3afcc892ea5239e) | n/a |  |
| Zapobieżono przepełnieniu w QgsImageOperation | [Zatwierdzenie aefbf662](https://github.com/qgis/QGIS/commit/aefbf6627256637cf455b2df409b3a4bf8171b33) | [Zatwierdzenie 9f4d3a87](https://github.com/qgis/QGIS/commit/9f4d3a8745b2d89faeb6a9272369eaa772e3638c) |  |
| \[przetwarzanie\] Rozszerzono API do pobierania warstwy w zgodnym formacie | za pośrednictwem systemu zgłaszania błędów wtyczki zewnętrznej | [Zmiana 651c5071](https://github.com/qgis/QGIS/commit/651c5071806d6f4f4dafc800e6b0d67f043a9ef0) | n/a |
| Napraw brak aktualizacji stylów warunkowych w widoku listy obiektów po zmianie stylów warunkowych warstwy | [Zmiana bccd5a46](https://github.com/qgis/QGIS/commit/bccd5a46106d7c5a63b3bd8c64ad1491a60205af) | n/a |  |
| Napraw nieprawidłowe wyświetlanie stylów warunkowych w widoku listy obiektów | [Zmiana 5f7264d4](https://github.com/qgis/QGIS/commit/5f7264d4d18d6894c4d33017439dc517a932fd75) | n/a |  |
| Napraw nieprawidłowe stosowanie stylów warunkowych do wierszy w niektórych przypadkach | [Zmiana c15c7271](https://github.com/qgis/QGIS/commit/c15c72718909f4bce2d172b819c74ec7d8d4d9b3) | n/a |  |
| Użyj nieprawidłowych kolorów zamiast przezroczystych do oznaczania nieustawionych kolorów w formatach warunkowych; naprawia to stosowanie niewłaściwych kolorów w wierszach ze stylami warunkowymi | [Zmiana bc82cffd](https://github.com/qgis/QGIS/commit/bc82cffd85342d92435600547c220eb1eaf90257) | n/a |  |
| \"\[etykietowanie\] Gdy etykietowana jest wyjątkowo duża liczba obiektów z jednej warstwy, wprowadź dodatkowe ograniczenia na maksymalną liczbę |  |  |  |
| kandydatów na położenie etykiet generowanych dla obiektów w tej warstwie\" | [Zmiana 61bfced6](https://github.com/qgis/QGIS/commit/61bfced6a7ae109bc97a0924eae108c0e51916d5) | n/a |  |
| \[układy\] Naprawiono nieprawidłowe wyrównywanie elementów podczas używania narzędzi wyrównywania lub rozmieszczania dla elementów z punktem odniesienia innym niż lewy górny róg | [#31900](https://github.com/qgis/QGIS/issues/31900) | [Zmiana b4550dc4](https://github.com/qgis/QGIS/commit/b4550dc4c06eec23ace4cbc5c6f1f8b23c8ee14f) | n/a |
| \[przetwarzanie\] Uwzględniono ustawiony przez użytkownika domyślny format wyjściowych danych wektorowych w algorytmie podziału danych wektorowych | [Zmiana 90bac82f](https://github.com/qgis/QGIS/commit/90bac82f124ccb53e43bb99f5d483105bea1c967) | n/a |  |
| Naprawiono brak aktualizacji interfejsu graficznego, gdy atlas układu jest ustawiony na używanie domyślnego wyrażenia nazwy pliku | [#20786](https://github.com/qgis/QGIS/issues/20786) | [Zmiana a4da849e](https://github.com/qgis/QGIS/commit/a4da849e9d190ece1b748303cc8f68333f1e0e78) | n/a |
| \[raporty\] Usunięto zbędny dodatkowy zestaw akcji eksportu | [#26384](https://github.com/qgis/QGIS/issues/26384) | [Zmiana d6b41813](https://github.com/qgis/QGIS/commit/d6b4181349a274e8d34196a340f4b806403af06b) | n/a |
| \[raporty\] Naprawiono awarię występującą po kliknięciu przycisku drukowania przed otwarciem sekcji raportu | nie zgłoszono | [Zmiana c93fd0a4](https://github.com/qgis/QGIS/commit/c93fd0a4350ea14db9728ad17ada06e70eb9ffd6) | n/a |
| \[raporty\] Zmniejsz minimalną szerokość panelu organizatora raportów | [#25916](https://github.com/qgis/QGIS/issues/25916) | [Zmiana 7c490848](https://github.com/qgis/QGIS/commit/7c4908481269f38e1b96c730542d5299903963fb) | n/a |
| \[układy\] Dodaj pole kombi do wyboru numeru strony u góry panelu menedżera prowadnic | [#25700](https://github.com/qgis/QGIS/issues/25700) | [Zmiana 2f22aeaf](https://github.com/qgis/QGIS/commit/2f22aeaf276785867ed850f54c691a0a5b7c0aeb) | n/a |
| Pokaż styl przycisku koloru \"Wskaż kolor\" i \"Wybierz kolor\" oraz menu przycisku symbolu | [#25696](https://github.com/qgis/QGIS/issues/25696) | [Zmiana 39cfd0f9](https://github.com/qgis/QGIS/commit/39cfd0f935bb8c6669237bc7abe6ca89c6a82a32) | n/a |
| Napraw brak synchronizacji granic układu po usunięciu strony | [#26665](https://github.com/qgis/QGIS/issues/26665) | [Zmiana d498eed0](https://github.com/qgis/QGIS/commit/d498eed0a5caf01b914a2c25f0c1d255d955b4a9) | n/a |
| \[układy\] Naprawiono nietypowe zachowanie zaznaczenia, gdy klawisze modyfikujące są wciśnięte w chwili zakończenia zaznaczania prostokątem | [Zmiana 37b5af54](https://github.com/qgis/QGIS/commit/37b5af54d9423563d17422f5b90d6a7dbdfe0299) | n/a |  |
| Naprawiono interakcję z elementami grupy w panelu elementów | [#26674](https://github.com/qgis/QGIS/issues/26674) | [Zmiana 5154240f](https://github.com/qgis/QGIS/commit/5154240fa94401952329138300dd2035e5519d5e) | n/a |
| \[układ\] Naprawiono nieprawidłowy eksport do SVG przy uwzględnianiu metadanych | [#28130](https://github.com/qgis/QGIS/issues/28130) | [Zmiana cc94aebc](https://github.com/qgis/QGIS/commit/cc94aebc6fa2e53adc99902b7f7ac4f87e0361db) | n/a |
| \[legendy\] Naprawiono brak symboli warstw odwróconych poligonów przy filtrowaniu według zawartości mapy | [#22718](https://github.com/qgis/QGIS/issues/22718) | [Zmiana abc9f47c](https://github.com/qgis/QGIS/commit/abc9f47ca471540c9b0f9dd6159d3ac7f9791a3c) | n/a |
| Zastosowano nieco większy rozmiar czcionki w szczegółach układu współrzędnych w systemie Windows | [#31297](https://github.com/qgis/QGIS/issues/31297) | [Zmiana 757017c2](https://github.com/qgis/QGIS/commit/757017c2c29a0ea4b72527e4cd98e700c720022c) | n/a |
| \[przetwarzanie\] Dodano ostrzeżenie przy pakietowaniu pliku GeoPackage bez warstw | [#31888](https://github.com/qgis/QGIS/issues/31888) | [Zmiana f11e6603](https://github.com/qgis/QGIS/commit/f11e6603957f69a34ad7aa9893aa144cc5020ca4) | n/a |
| \[układy\] Naprawiono awarię podczas otwierania układu z dynamicznym obrazem w etykiecie HTML | [#28996](https://github.com/qgis/QGIS/issues/28996) | [Zmiana 5db6165f](https://github.com/qgis/QGIS/commit/5db6165fb597c2db278e678953578992789fa38b) | [Zmiana e29865cd](https://github.com/qgis/QGIS/commit/e29865cd485c3576db27aab4cad86614f3eff2f3) |
| Udostępniono ustawienia obiektu raportu, gdy tabela atrybutów jest używana w atlasie | [#28441](https://github.com/qgis/QGIS/issues/28441) | [Zmiana 9fd17c8f](https://github.com/qgis/QGIS/commit/9fd17c8f3cce8fb5864db137da71c3cb61b44510) | n/a |
| \[układy\] Naprawiono ignorowanie marginesu komórki w tabeli atrybutów przy tekście wyrównanym do góry/do dołu | [#31259](https://github.com/qgis/QGIS/issues/31259) | [Zmiana 7b356fe4](https://github.com/qgis/QGIS/commit/7b356fe4cde1b030ddfb589a22cb59229311074e) | n/a |
| Naprawiono przycinanie obramowań symboli w legendzie, gdy warstwa ma ustawione krycie | [Zmiana 30e14938](https://github.com/qgis/QGIS/commit/30e149387bcccbd14f057a16cb27729c57c9a210) | n/a |  |
| Naprawiono bardzo wolne dodawanie/przesuwanie legendy w dużych projektach | [#29058](https://github.com/qgis/QGIS/issues/29058) | [Zmiana 758ac909](https://github.com/qgis/QGIS/commit/758ac9092f9fac3f7533766f329f17832b2dcd35) | n/a |
| \[raporty\] Naprawiono niezgodność trybu predefiniowanej skali z wynikami raportów | [#29196](https://github.com/qgis/QGIS/issues/29196) | [Zmiana fcd21e48](https://github.com/qgis/QGIS/commit/fcd21e485068d8082bdef0a5a7393b57fe5bf3c1) | n/a |
| Zapewniono dostęp do zakresu warstwy pokrycia podczas obliczania wyrażeń atlasu | [#31807](https://github.com/qgis/QGIS/issues/31807) | [Zmiana 3de05939](https://github.com/qgis/QGIS/commit/3de059395706a225ca137b3d4a7a34b27d3cc9ae) | n/a |
| Dopasowywanie rozmiaru stron do zawartości nie powinno nadawać im zerowego rozmiaru, jeśli nie ma żadnych elementów | [#29034](https://github.com/qgis/QGIS/issues/29034) | [Zmiana 421e68cf](https://github.com/qgis/QGIS/commit/421e68cf5ae5637001765842e257caf6becdb876) | n/a |
| Naprawiono brak natychmiastowego przywracania obrotu mapy w raportach | [#31217](https://github.com/qgis/QGIS/issues/31217) | [Zmiana f5afebe5](https://github.com/qgis/QGIS/commit/f5afebe5dd0228ceb612a9823a80c77ccd51a1e6) | n/a |
| Nie zwracaj wartości nan, gdy asystent jest używany przy min val == max val | [#31242](https://github.com/qgis/QGIS/issues/31242) | [Zmiana 97923751](https://github.com/qgis/QGIS/commit/979237515ce2921b9552a99eda071e9e9a14297a) | n/a |
| \[układy\] Naprawiono brak aktualizacji elementów etykiet przy kryciu \< 100 | [#29079](https://github.com/qgis/QGIS/issues/29079) | [Zmiana f9a47738](https://github.com/qgis/QGIS/commit/f9a47738aaaec7504f912b2442195662a216b9e3) | n/a |
| Naprawiono błąd, przez który wskaźnik stanu wczytywania projektu mógł się \"zawiesić\" po wczytaniu projektu | nie zgłoszono | [Zmiana 40d95b69](https://github.com/qgis/QGIS/commit/40d95b69d91ade71473f5ea0182040d8398cc668) | n/a |
| Naprawiono uszkodzone wyrażenia w podpowiedziach wskaźnika filtra | [Zmiana 393e623b](https://github.com/qgis/QGIS/commit/393e623ba7d278eabc4f09aeaabb92f56fa269c9) | [Zmiana 8e0e368f](https://github.com/qgis/QGIS/commit/8e0e368f255ba10c530afd445ecd1ab53bf266bb) |  |
| Naprawiono błąd uniemożliwiający rysowanie obiektów wielopoligonowych/wieloliniowych za pomocą panelu GPS | [#29144](https://github.com/qgis/QGIS/issues/29144) | [Zmiana dc2b209d](https://github.com/qgis/QGIS/commit/dc2b209da3609a47b1457c0cb12417afbcb36344) | n/a |
| Naprawiono utratę ustawień tła etykiet podczas przywracania projektów. | [#31427](https://github.com/qgis/QGIS/issues/31427) | [Zmiana aa4a8da3](https://github.com/qgis/QGIS/commit/aa4a8da3a713b6961fccce019c5e9b5778f68b23) | n/a |
| Naprawiono awarię w mechanizmie renderującym z przesuwaniem punktów | [Zmiana 7043933f](https://github.com/qgis/QGIS/commit/7043933ff2bed42df5ae3439867330e39fe60f53) | n/a |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
