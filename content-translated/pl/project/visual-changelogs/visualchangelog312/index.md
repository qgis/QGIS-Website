---
HasBanner: false
draft: false
releaseDate: '2020-02-21'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.12
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.12{#changelog312 }
![obraz1](images/projects/dbf38cfe3b603e7e0b840336d39b399a1a46e52d.png)

Data wydania: 2020-02-21

Jeśli szukasz nowych funkcji i mnóstwa poprawek błędów, to wydanie wywoła uśmiech od ucha do ucha! QGIS 3.12 wzbogaca niemal każdą część QGIS o nowe, rozbudowane możliwości. Od masek etykiet, przez natywnego dostawcę danych PG Raster, po niesamowite nowe możliwości warstw siatkowych i wiele, wiele więcej — w tym wydaniu każdy znajdzie coś dla siebie. Jak zawsze przypominamy, że QGIS jest projektem o otwartym kodzie źródłowym. Jeśli możesz, rozważ wsparcie naszej pracy poprzez darowizny, sponsoring lub wkład w dokumentację kodu, stronę internetową i tak dalej.

**Podziękowania**

Chcielibyśmy podziękować programistom, autorom dokumentacji, testerom i wszystkim licznym osobom, które dobrowolnie poświęcają swój czas i wysiłek (lub finansują pracę innych). W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie Ci do gustu! Jeśli chcesz poświęcić czas, przekazać pieniądze lub w inny sposób zaangażować się w ulepszanie QGIS, zajrzyj na qgis.org i pomóż!

QGIS jest wspierany przez darczyńców i sponsorów. Aktualny wykaz darczyńców, którzy wsparli projekt dużymi i małymi kwotami, można znaleźć na naszej liście darczyńców. Jeśli chcesz zostać oficjalnym sponsorem projektu, odwiedź naszą stronę poświęconą sponsoringowi, aby poznać szczegóły. Sponsorowanie QGIS pomaga nam finansować spotkania programistów odbywające się co pół roku, utrzymywać infrastrukturę projektu i finansować naprawianie błędów. Poniżej znajduje się pełna lista obecnych sponsorów — wszystkim naszym sponsorom serdecznie dziękujemy!

{{<fund type="active" >}}

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego — wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do jego używania niezależnie od sytuacji finansowej czy statusu społecznego — wierzymy, że udostępnienie ludziom narzędzi wspomagających podejmowanie decyzji przestrzennych przyczyni się do budowy lepszego społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## Narzędzia mapy
### Funkcja: QgsMapLayerAction: dodanie pozycji w menu kontekstowym legendy do wykonywania akcji na zaznaczeniu
Do menu kontekstowego drzewa warstw dodano nową pozycję (Akcje na zaznaczeniu). Jest ona widoczna tylko wtedy, gdy jest potrzebna (warstwa zawiera zaznaczone obiekty i można na niej wykonywać akcje).

![obrazQ1](https://user-images.githubusercontent.com/127259/74035907-7f334580-49bb-11ea-8d2d-b99eaa10aa89.png)

Tę funkcję opracował [Denis Rouzaud](https://api.github.com/users/3nids)
### Funkcja: wyświetlanie odległości od pozycji wyznaczonej przez GPS do bieżącej pozycji kursora
Gdy odbiornik GPS jest podłączony, przy każdym ruchu kursora w widoku mapy komunikat na pasku stanu wyświetla na bieżąco odległość i azymut od kursora do pozycji wyznaczonej przez GPS.

Przy wyświetlaniu tych informacji uwzględniane są ustawienia odległości i azymutu w projekcie.

![Peek 2020-01-14 16-06](https://user-images.githubusercontent.com/1829991/72318360-cd6c6600-36e7-11ea-9f2d-9a47d8772623.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: dodanie do projektów ustawienia formatu wyświetlania azymutów
Karta Ustawienia - Ustawienia - Narzędzia mapy zawiera nowe ustawienie domyślnego formatu wyświetlania azymutów w nowo tworzonych projektach. Każdy nowy projekt dziedziczy to ustawienie domyślne.

Okno dialogowe Właściwości projektu zawiera także nowe ustawienie formatu azymutu dla danego projektu.

Założenie jest takie, że azymuty wyświetlane w QGIS będą zawsze formatowane zgodnie z ustawieniami formatu azymutu bieżącego projektu.

Dodano też wiele przydatnych rozszerzeń API, które zapewniają stabilne, łatwe do znalezienia miejsce do określania i odczytywania ustawień, takich jak format azymutu.

![Peek 2020-01-09 11-08](https://user-images.githubusercontent.com/1829991/72029046-5fcbce80-32d0-11ea-8571-0ae8fa8e3bb0.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Interfejs użytkownika
### Funkcja: Odznaczanie tabel po kliknięciu przycisku dodawania danych PostgreSQL.
Podczas dodawania danych PostgreSQL w Menedżerze źródeł danych QGIS powinien odznaczać wcześniej zaznaczone tabele po naciśnięciu przycisku dodawania.

Tę funkcję sfinansowała firma [Kartoza](http://kartoza.com/)

Tę funkcję opracował [Samweli Mwakisambwe](http://samweli.github.io/)
### Funkcja: Wyświetlanie całkowitej odległości i azymutu przesunięcia na pasku stanu
Dodaliśmy wyświetlanie całkowitej odległości i azymutu przesunięcia na pasku stanu podczas przesuwania widoku mapy. Pozwala to użytkownikom dokładnie określić, jak daleko (i w jakim kierunku) przeciągnęli mapę.

![obraz5](images/entries/48c75d20d3805af3dad8c7faae3c3786a8f6fed0.gif)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Nowa opcja ustawiania domyślnego formatu pliku projektu (qgs/qgz)
Dodano nową opcję globalną pozwalającą określić preferowany format pliku projektu

![obrazQ2](https://user-images.githubusercontent.com/127259/72597971-2bc75d80-390f-11ea-84af-7f2c25d5568a.png)

Tę funkcję sfinansowała fundacja GEM

Tę funkcję opracował [Denis Rouzaud](https://api.github.com/users/3nids)
### Funkcja: Okno dialogowe poprawiania nieprawidłowych atrybutów podczas kopiowania do innej warstwy
Można kopiować obiekty z jednej warstwy do drugiej. Jeśli w warstwie docelowej istnieją takie same pola, ich atrybuty są pobierane z oryginalnego obiektu. Jeśli nie, pobierana jest wartość domyślna. W przeciwnym razie nowy atrybut ma wartość null.

Jeśli pola w warstwie docelowej mają ograniczenia, należy je teraz spełnić lub świadomie zignorować. Nie można już po prostu kopiować nieprawidłowych wartości, jak to było wcześniej.

Dlatego teraz atrybuty są sprawdzane pod kątem zgodności z ograniczeniami. Dla wszystkich nieprawidłowych obiektów pojawia się okno dialogowe.

![okno kopiowania 2](https://user-images.githubusercontent.com/28384354/72243171-7e410b00-35eb-11ea-8903-11bd56cd9da6.gif)

A przy wklejaniu tylko jednego obiektu dostępnych jest mniej opcji:

![kopiowanie i wklejanie pojedynczego obiektu](https://user-images.githubusercontent.com/28384354/72243125-5ce01f00-35eb-11ea-897e-0bccdcf083d7.png)

Tę funkcję opracował [signedav](https://api.github.com/users/signedav)
### Funkcja: Możliwość upuszczenia warstwy mapy z drzewa warstw na widżet wyboru odwzorowania
\...aby ustawić odwzorowanie zgodne z odwzorowaniem tej warstwy. Drobne ułatwienie oszczędzające czas!

![Peek 2019-12-20 11-27](https://user-images.githubusercontent.com/1829991/71222288-b7070080-231b-11ea-89f4-af856dece4c3.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Kalkulator rastrów w narzędziach przetwarzania: dodanie brakujących przycisków i sprawdzania poprawności
Dodaj brakujące przyciski ABS/MIN/MAX i sprawdź poprawność wyrażenia.

![obraz10](https://user-images.githubusercontent.com/142164/68952420-1bd0b780-07c0-11ea-88d1-2ad0a8b5591e.gif)

Tę funkcję opracował Alessandro Pasotti
## Styl
### Funkcja: Animacja śladów wektorów i linie prądu dla warstwy siatki
Moduł renderujący wektory siatki może teraz wizualizować linie prądu i cząstki, oprócz dotychczasowego trybu \"strzałek\".

![obraz11](images/entries/5b772e74d433e766b50023cd107aad9cb1d68de6.webp)

Tę funkcję sfinansowała firma [TUFLOW](http://www.tuflow.com)

Tę funkcję opracował [Vincent Cloarec (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Funkcja: Selektywne maskowanie
Dodano nową, zaawansowaną funkcję renderowania: selektywne maskowanie. Pozwala ona definiować obszary \'masek\' wokół etykiet lub znaczników punktowych. Maski te będą \"wymazywać\" tylko niektóre, wybrane przez użytkownika warstwy symboli innych warstw leżących poniżej.

![obraz12](https://user-images.githubusercontent.com/1618556/62111873-d68c8680-b2b1-11e9-8cd4-19077f99a8ff.gif)

Tę funkcję sfinansowali [QGIS.CH i inni w ramach kampanii współfinansowania](https://oslandia.com/en/offre-qgis/selective-masking/)

Tę funkcję opracował [Hugo Mercier (Oslandia)](https://www.oslandia.com)
### Funkcja: Gdy nie można obliczyć obrotu w stopniach dziesiętnych, używana jest wartość stała
Legenda wreszcie działa poprawnie także z obrotem definiowanym danymi. QGIS już wcześniej umożliwiał stosowanie obrotu definiowanego danymi do symboli i poszczególnych warstw symbolu, ale powodowało to błędne wyświetlanie legendy. Obrót symboli (i ich części zdefiniowanych w warstwach symbolu) w legendzie można teraz kontrolować, zmieniając wartości domyślne obok właściwości definiowanych danymi.

Wcześniej w razie błędu wyrażenia zawsze używana była wartość 0. W niektórych przypadkach utrudniało to utworzenie poprawnej legendy.

np. gdy dwie warstwy symbolu miały następujące wyrażenia określające ich obrót

    "orientation"
    
I

    90 + "orientation"
    
co dawałoby dwie prostopadłe warstwy symbolu (np. oznaczające kąt prosty), obracane zgodnie z wartością pola orientation.

W takiej sytuacji w legendzie (i w podglądzie symbolu) obie warstwy byłyby wyświetlane z obrotem równym 0, ponieważ nie ma powiązanego obiektu z polem orientation.

Nowe zachowanie polega na użyciu ustawionych wartości stałych, dzięki czemu konfiguracja legendy w takich przypadkach jest bardzo intuicyjna.

**Przed**

![Peek 2019-12-08 09-18](https://user-images.githubusercontent.com/588407/70386652-acec1600-199b-11ea-8457-f9dd54c84272.gif)

**Po**

![Peek 2019-12-08 09-16](https://user-images.githubusercontent.com/588407/70386651-acec1600-199b-11ea-8ce2-27798aec38a7.gif)

Tę funkcję opracował [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Nowość: Dodano określanie liczby punktów na podstawie gęstości we wypełnieniu losowymi znacznikami
Ta funkcja dodaje do nowego wypełnienia losowymi znacznikami metodę określania liczby punktów na podstawie gęstości.

![obraz15](https://user-images.githubusercontent.com/1728657/67672096-c2881c00-f9a9-11e9-8394-d73505d05309.gif)

Tę funkcję opracował Mathieu Pellerin
### Nowość: Typ warstwy symbolu „Wypełnienie losowymi znacznikami”
Ta funkcja dodaje nowy typ warstwy symbolu wypełnienia \"Wypełnienie losowymi znacznikami\". Umożliwia renderowanie obiektów poligonowych za pomocą symbolu znacznika umieszczanego w losowych miejscach wewnątrz granicy poligonu.

Ustawienia obejmują:
- liczbę symboli znaczników renderowanych dla poligonu
- przycinanie znaczników renderowanych w pobliżu krawędzi poligonów do granicy poligonu lub pozostawianie ich bez przycięcia
- opcjonalne ziarno generatora liczb losowych, zapewniające stałe rozmieszczenie znaczników przy każdym odświeżeniu map (umożliwia także poprawną współpracę losowego rozmieszczenia z QGIS Server i renderowaniem kafelkowym)

![obraz16](https://user-images.githubusercontent.com/1829991/66734145-51267480-eea5-11e9-9e0a-3bfeee15f976.png)

Tę funkcję sfinansował [SLYR](https://north-road.com/slyr/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Dodanie opcji ustawiania koloru wyświetlania pikseli bez danych w warstwach rastrowych
Umożliwia nadanie pikselom rastra bez danych określonego (nieprzezroczystego) koloru. Odpowiada opcji \"Wyświetl wartość tła\" w ArcMap.

![obraz17](https://user-images.githubusercontent.com/1728657/64846100-f4c9fe00-d635-11e9-8acb-367ad2dd2915.png)

Tę funkcję sfinansował [SLYR](https://north-road.com/slyr/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
## Etykietowanie
### Funkcja: Możliwość usuwania niestandardowego położenia etykiety
Dodaliśmy opcję usuwania niestandardowego położenia etykiety przez naciśnięcie klawisza DEL podczas jej przesuwania.

![obraz18](images/entries/e8064c56705b7a74befa85e8a34e7b7311626f0a.gif)

Tę funkcję opracował [Denis Rouzaud](https://www.opengis.ch)
## Kartodiagram
### Funkcja: Obsługa efektów rysowania w module renderującym diagramy
ta nowa funkcja umożliwia stosowanie efektów rysowania w diagramach, w tym cieni, poświaty zewnętrznej itp.\...

![obraz19](images/entries/37d0a22707eca463e5aba7c0a349b2d8029fb823.gif)

Tę funkcję sfinansował [SLYR](https://north-road.com/slyr/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Nowy typ diagramu \"słupki skumulowane\"
Dzięki tej nowej funkcji użytkownicy będą mogli tworzyć skumulowane słupki o różnych kolorach dla poszczególnych atrybutów, układane pionowo lub poziomo. Funkcję zaprojektowano jako odpowiednik opcji \"Skumulowany\" mechanizmu renderowania wykresów dostępnej w ArcGIS.

![obraz20](images/entries/933c25cf0cd8997e177eee809b4fa26462b6d8c2.webp)

Tę funkcję sfinansował [SLYR](https://north-road.com/slyr/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Opcja odstępów między słupkami diagramów słupkowych warstwy wektorowej
Umożliwia użytkownikowi ustawianie odstępów między poszczególnymi słupkami wykresu.

![obraz21](images/entries/7906ea6467d1d5ea19550ce1711fcc277df709a0.webp)

Tę funkcję sfinansował [SLYR](https://north-road.com/slyr/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Nowa opcja sterowania kierunkiem rysowania diagramu kołowego
Ta funkcja pozwala określić, czy wycinki są renderowane zgodnie z ruchem wskazówek zegara, czy przeciwnie do ruchu wskazówek zegara.

![obraz22](images/entries/c2484d36648c335d16d1e3a45ac1a132ca2baafe.webp)

Tę funkcję sfinansował [SLYR](https://north-road.com/slyr/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
## Renderowanie
### Funkcja: Przyciski odtwarzania/zatrzymania dla warstwy siatki
Za pomocą przycisku odtwarzania/zatrzymania można przełączać kroki czasowe zestawów danych warstwy siatki. Ustawienia odtwarzania można dostosować w oknie dialogowym ustawień czasu.

![obraz23](images/entries/4799685965addef6ca2c788d82eea77e67e2f1f3.webp)

Tę funkcję sfinansowała firma [Lutra Consulting](http://www.lutraconsulting.co.uk)

Tę funkcję opracowała firma [Lutra Consulting](http://www.lutraconsulting.co.uk)
### Funkcja: Przepróbkowanie w locie danych zdefiniowanych na ścianach do wierzchołków (warstwa siatki)
W przypadku zestawów danych zdefiniowanych na ścianach można wybrać interpolację danych do wierzchołków metodą średniej z sąsiadów. Gdy nie wybrano żadnej metody interpolacji danych, wszystkie piksele na danej ścianie mają tę samą wartość/kolor. W przypadku danych zdefiniowanych na wierzchołkach wartość wyświetlana dla każdego piksela jest interpolowana z wartości w wierzchołkach, co daje gładsze obrazy.

Użyj panelu stylizacji warstwic siatki, aby przełączać się między metodami interpolacji danych.

![obraz24](images/entries/c9c38ee8c59693b2971ab6269db22681a61002a1.webp)

Tę funkcję sfinansowało [austriackie Ministerstwo Rolnictwa, Leśnictwa, Środowiska i Gospodarki Wodnej](https://www.bmlfuw.gv.at)

Tę funkcję opracował [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Funkcja: Obsługa czasu odniesienia siatki
W przypadku różnych typów zestawów danych, na przykład GRIB i NetCDF, czas odniesienia w oknie dialogowym ustawień czasu QGIS jest wstępnie wypełniany na podstawie surowych danych i nie trzeba go ustawiać ręcznie. Naprawiliśmy też różne błędy związane z parsowaniem czasu, więc w QGIS 3.12 powinno być możliwe prawidłowe formatowanie i wyświetlanie czasu na wykresach/animacjach:
- Jeśli wraz z grupami zestawów danych podano prawidłowy czas odniesienia, jest on używany do wyświetlania czasu (jako czasu bezwzględnego).
- Jeśli nie podano czasu odniesienia, czas jest wyświetlany jako względny, a użytkownik może ustawić czas odniesienia, aby wyświetlać czas bezwzględny.
- Gdy nie podano czasu odniesienia, domyślnie przyjmowana jest bieżąca data z godziną ustawioną na 00:00:00.

Dodano przycisk umożliwiający w razie potrzeby ponowne wczytanie czasu odniesienia podanego wraz z grupami zestawów danych.

Dodano również nową funkcję, która pozwala użytkownikowi ustawić jednostkę czasu dostawcy danych za pomocą pola kombi, jeśli jednostka ta jest inna niż godziny.

![obrazQ3](https://user-images.githubusercontent.com/7416892/70955568-bb939680-2047-11ea-9857-8aba122e43dd.png)

Tę funkcję sfinansowała firma [TUFLOW](http://www.tuflow.com)

Tę funkcję opracował [Vincent Cloarec (Lutra Consulting)](http://www.lutraconsulting.co.uk)
## Funkcje 3D
### Funkcja: moduł renderujący warstwę siatki jako teren w 3D
Warstwę siatki można renderować w widoku 3D jako teren.

Użytkownik może włączać i wyłączać wygładzanie trójkątów oraz widok szkieletowy. Można wybrać szerokość i kolor linii szkieletu, zmienić skalę pionową i wybrać styl renderowania (jednolity kolor lub cieniowanie z użyciem palety kolorów).

Warstwę siatki można renderować w widoku 3D na dwa sposoby:
- wybierz siatkę jako teren w widżecie konfiguracji
- aktywuj widok 3D we właściwościach warstwy.

Użytkownik może wybrać następujące ustawienia:
- włącz/wyłącz wygładzanie trójkątów
- włącz/wyłącz widok szkieletowy
- wybierz szerokość i kolor linii szkieletu
- zmień skalę pionową
- wybierz styl renderowania: jednolity kolor lub cieniowanie z użyciem palety kolorów
- ustaw cieniowanie z użyciem palety kolorów tak jak dla warstwy rastrowej

Na razie siatkę można renderować jako TIN, ale renderowanie zestawu danych nie jest obsługiwane. Infrastruktura jest jednak przystosowana do kolejnego etapu prac.

![ustawienia siatki 3D](https://user-images.githubusercontent.com/7416892/72482783-41d10300-37d5-11ea-9a21-8f906abcb14a.gif)

![obraz 27](images/entries/f19c25acbd1eb462cdc0365d3af3f706c1b4d2fe.gif)

Tę funkcję sfinansowała firma [TUFLOW](http://www.tuflow.com)

Tę funkcję opracował [Vincent Cloarec (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Funkcja: Wczytywanie danych warstw wektorowych 3D w tle + podział na kafelki
Dodano obsługę wczytywania w tle danych z warstw wektorowych do widoków mapy 3D. Dotychczas wczytywanie (i teselacja) całkowicie blokowało interfejs graficzny — w zależności od złożoności danych wejściowych mogło to trwać wiele sekund.

Podstawowy moduł renderujący warstwy wektorowe oraz moduł renderujący oparty na regułach zmodyfikowano tak, aby korzystały z QgsChunkedEntity, używanego już do renderowania terenu. Oprócz odblokowania interfejsu graficznego wprowadzono jeszcze dwa usprawnienia:
- proces wczytywania jest wielowątkowy, zamiast wykorzystywać tylko jeden rdzeń
- wczytywanie odbywa się kafelkami — dzięki temu można zobaczyć pojawiające się kafelki z danymi 3D, gdy pozostałe dane są jeszcze wczytywane

W zakładce 3D warstw wektorowych pojawiła się nowa opcja konfiguracji — określa ona głębokość drzewa czwórkowego. Na przykład jeden poziom powiększenia oznacza, że cała warstwa będzie miała jeden kafelek. Trzy poziomy powiększenia oznaczają 16 kafelków na poziomie liści (każdy dodatkowy poziom powiększenia mnoży tę liczbę przez 4, więc ograniczyłem interfejs graficzny do maks. 8 poziomów, co daje \~16K kafelków, a to już sporo).

Sposób wypełniania drzewa czwórkowego kafelków warstwy wektorowej: wszystkie wewnętrzne węzły drzewa są puste, więc scena mapy 3D próbuje natychmiast zastąpić je ich węzłami potomnymi — proces ten trwa aż do osiągnięcia liści. Obecnie tylko węzły na poziomie liści zawierają jakiekolwiek dane. Może się to zmienić w przyszłości, gdy wprowadzimy bardziej zaawansowane strategie — na przykład węzły wewnętrzne mogą zawierać niewielki odsetek obiektów z węzłów potomnych (pozwoliłoby nam to wyświetlać coś przy znacznym oddaleniu widoku, bez konieczności wczytywania wszystkich danych).

Do debugowania służy również nowa opcja konfiguracji \"pokaż prostokąty ograniczające\". Pozwala ona zobaczyć prostokąt ograniczający każdego kafelka (jest to szczególnie przydatne, gdy kafelki nie pojawiają się wtedy, gdy powinny).

Tę funkcję sfinansowano z grantu QGIS.org.

Tę funkcję opracował [Martin Dobias](https://api.github.com/users/wonder-sk)
## Układy wydruku
### Funkcja: Przeciąganie i upuszczanie obrazów w układach map
Ta nowa funkcja pozwala użytkownikowi np. przeciągnąć plik SVG z eksploratora plików do układu, aby utworzyć nowy element obrazu zawierający ten obraz SVG.

![obraz28](images/entries/21b9f2fba7bf1576f794410fd238ef7553154d53.gif)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Nowy typ elementu układu: ręcznie tworzone tabele statyczne
Ten nowy typ elementu umożliwia tworzenie tabel z treścią wprowadzaną ręcznie przez użytkowników (tj. jak w arkuszu kalkulacyjnym), dzięki czemu mogą oni tworzyć tabele w pełni dostosowane do swoich potrzeb. Pozwala określać własną zawartość komórek, kolory tekstu i tła (a wkrótce także ustalać wysokości wierszy i kolumn). Dodano zupełnie nowe okno dialogowe projektanta tabel, które umożliwia ich dostosowywanie.

![obraz29](images/entries/95cfa9a8c44fb0141474d80e4b3a5e7f98352e70.webp)

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Umożliwienie użytkownikowi dostosowywania formatów liczb w podziałce
Teraz możesz określić format liczb używany przez podziałkę w układzie.

Możesz zarządzać wszystkimi właściwościami formatowania liczb w podziałkach, w tym stosowaniem separatora tysięcy, miejsc dziesiętnych, notacji naukowej itp. To bardzo przydatne podczas tworzenia map dla odbiorców korzystających z innych ustawień regionalnych niż bieżące ustawienia QGIS lub gdy po prostu wolisz styl inny niż domyślny dla danych ustawień regionalnych (np. dodawać separatory tysięcy, gdy ustawienia regionalne domyślnie je ukrywają).

![obraz30](images/entries/99c97baaee3e5930bca0cb63db1391b6fd49b34f.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Możliwość stosowania w tabelach atrybutów w układzie kolorów pierwszego planu i tła z pasujących stylów warunkowych
Po włączeniu nowej opcji \"Zastosuj kolory stylów warunkowych warstwy\" w ustawieniach tabeli atrybutów w układzie wszystkie reguły stylów warunkowych zdefiniowane w warstwie zostaną zastosowane w tabeli atrybutów w układzie (na razie tylko kolory pierwszego planu i tła!).

![obraz31](images/entries/baded0d05539439d58e6df5a8f24157293cf8022.gif)

Tę funkcję sfinansowało miasto Canning

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Dodanie pola wyszukiwania do menedżera układów
Umożliwia filtrowanie listy układów w projekcie według nazwy, co przydaje się, gdy projekt zawiera wiele układów!

![obraz32](images/entries/fb510c6c079d55dab2dd22f02c7c5355b317ac47.webp)

Tę funkcję opracował Nyall Dawson
## Wyrażenia
### Funkcja: Znaczniki ułatwiające wyszukiwanie funkcji
Znaczniki przypisane do statycznych funkcji wyrażeń ułatwiają ich wyszukiwanie. Funkcje takie jak array_to_string pojawiają się na liście, gdy użytkownik wpisze \"split\" lub \"convert\" albo — tak jak wcześniej — część nazwy funkcji.

![obraz33](images/entries/689a669fe84721d7574aba7e595e019a9936f0b9.gif)

Tę funkcję sfinansowało [SwissTierras-Colombia](https://www.proadmintierra.info)

Tę funkcję opracował [David Signer (OPENGIS.ch)](http://www.opengis.ch)
### Funkcja: Lista wartości z powiązanej warstwy
Gdy pole ma typ RelationReference, ValueRelation lub ValueMap, można wyświetlać nie tylko wartości z bieżącej warstwy, ale także możliwe wartości z powiązanej warstwy / skonfigurowane wartości.

![obraz34](images/entries/394c762c41e71764d9be397b718252eddb2dbd3e.gif)

Tę funkcję sfinansowało [SwissTierras-Colombia](https://www.proadmintierra.info)

Tę funkcję opracował [David Signer (OPENGIS.ch)](http://www.opengis.ch)
### Funkcja: Nowe wyrażenia
- `is_empty(geom)`, sprawdza, czy geometria jest pusta (nie zawiera współrzędnych)
- `is_empty_or_null(geom)`, sprawdza, czy geometria jest pusta lub ma wartość NULL (brak geometrii)
- `hash`, kryptograficzne funkcje skrótu korzystające z [QCryptographicHash](https://doc.qt.io/qt-5/qcryptographichash.html). Zastosowanie jest takie samo jak w przypadku PgCrypto, ale po stronie klienta, dla wszystkich obsługiwanych formatów.

Tę funkcję opracował [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
### Funkcja: Nowy algorytm \"Zmień nazwę pola tabeli\"
Przyjmuje warstwę wejściową, istniejące pole i nową nazwę tego pola, a następnie tworzy nową warstwę ze zmienioną nazwą wybranego pola.

Choć ten sam wynik można uzyskać za pomocą algorytmu Przekształć pola, nie nadaje się on zbyt dobrze do użycia w modelach. Opiera się na stałej, niezmiennej strukturze tabeli i nie potrafi dostosować się do tabel wejściowych o różnych strukturach pól.

Natomiast ten prosty algorytm Zmień nazwę pola dobrze nadaje się do użycia w modelach, ponieważ działa tylko na jednym polu i pozostawia wszystkie pozostałe pola bez zmian.

![obraz35](images/entries/c01edc8ee51dff2b4df8f825e0dcaf27940e4aba.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Zapisane wyrażenia
- Zapisywanie wyrażeń użytkownika
- Ikona/akcja czyszczenia edytora

![zapisywanie wyrażeń](https://user-images.githubusercontent.com/142164/70983414-faae0000-20b8-11ea-9f25-14b338d4c680.gif)

Zobacz także QEP <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/135>

Tę funkcję sfinansował [Salvatore Fiandaca](https://pigrecoinfinito.com/2019/12/14/field-calc-di-qgis-save-expressions-crowdfunding/)

Tę funkcję opracował [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funkcja: Wyświetlanie wartości z powiązanej warstwy w kreatorze wyrażeń
Gdy pole ma typ RelationReference, ValueRelation lub ValueMap, można wyświetlać nie tylko wartości z bieżącej warstwy, ale także możliwe wartości z powiązanej warstwy / skonfigurowane wartości.

*age* to ValueMap, *species* to ValueRelation, a *island_id* to RelationReference

![unikalne wartości](https://user-images.githubusercontent.com/28384354/70978774-ab63d180-20b0-11ea-901b-d51d44fa8fa4.gif)

W przykładzie mamy następujące osoby:
- *George (na Kubie, po dwudziestce, człowiek) Paul (w Wietnamie, po trzydziestce, człowiek) Ringo (w Wenezueli, po czterdziestce, kot) John (również w Wietnamie, po czterdziestce, stół)*
- A wpisy w warstwie krajów to *ZSRR, Kuba, Wietnam, Birma, Wenezuela, Korea Północna*

Tę funkcję opracował [signedav](https://api.github.com/users/signedav)
### Funkcja: Dodanie funkcji wyrażeń do konwersji do/z WKB
- `geom_from_wkb( geom_to_wkb( make_point(4,5) ) ) → a point geometry object` Zwraca geometrię utworzoną z reprezentacji Well-Known Binary (WKB).
- `geom_to_wkb( $geometry ) → binary blob containing a geometry object` Zwraca reprezentację geometrii w formacie Well-Known Binary (WKB) jako binarny obiekt blob.

Dodano geom_from_wkb i geom_to_wkb, które działają analogicznie do istniejących funkcji geom_from_wkt/geom_to_wkt, ale dla reprezentacji geometrii w formacie WKB.

Od wersji 3.6 QGIS dobrze obsługuje binarne wartości typu blob w wyrażeniach i jako wartości pól, więc dodanie tych funkcji umożliwia użytkownikom pracę z polami typu binarny blob zawierającymi reprezentacje geometrii w formacie WKB (np. z użyciem generatora geometrii wyświetlającego zakodowane geometrie)

Tę funkcję sfinansował [SLYR](https://north-road.com/slyr/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Wyrażenie is_valid
`is_valid(geom_from_wkt('LINESTRING(0 0, 1 1, 2 2, 0 0)')) → true` Zwraca true, jeśli geometria jest poprawna, czyli prawidłowo zbudowana w 2D zgodnie z regułami OGC

Dodano do wyrażeń funkcję is_valid, która wykorzystuje funkcję sprawdzania poprawności z biblioteki GEOS i zwraca true, jeśli geometria jest poprawna, czyli prawidłowo zbudowana w 2D zgodnie z regułami OGC.

Tę funkcję opracował Pete King
### Nowość: dodanie funkcji wyrażeń datetime_from_epoch (milisekundy od epoki)
`datetime_from_epoch(1483225200000) → 2017-01-01T00:00:00` Zwraca wartość daty i czasu odpowiadającą liczbie milisekund (msecs), które upłynęły od 1970-01-01T00:00:00.000 uniwersalnego czasu koordynowanego (Qt.UTC), po przeliczeniu na Qt.LocalTime.

Tę funkcję opracował Richard Duivenvoorde
### Nowość: funkcja wyrażeń rotate()
`rotate($geometry, 45, make_point(4, 5)) → geometry rotated 45 degrees clockwise around the (4, 5) point` Zwraca obróconą wersję geometrii. Obliczenia są wykonywane w układzie współrzędnych tej geometrii.

Tę funkcję opracowali Raymond Nijssen i Nyall Dawson
### Nowość: możliwość podania ziarna dla funkcji losowych
- `rand(10, 80, 1) → 30` Zwraca losową liczbę całkowitą z zakresu określonego przez argumenty minimum i maksimum (włącznie). Jeśli podano ziarno, zwracana wartość będzie zawsze taka sama dla danego ziarna.
- `randf(10, 80, 1) → 19.37136508087729` Zwraca losową liczbę zmiennoprzecinkową z zakresu określonego przez argumenty minimum i maksimum (włącznie). Jeśli podano ziarno, zwracana wartość będzie zawsze taka sama dla danego ziarna.

Ta funkcjonalność dodaje opcjonalny parametr ziarna do funkcji rand() i randf(). Jest to bardzo przydatne, jeśli chcesz uzyskać deterministyczny wynik, na przykład przypisać obiektom losowe, ale stałe kolory. Użycie color_hsb(rand(0,360,\$id),50,50) daje na przykład zawsze ten sam kolor dla tego samego obiektu. Poprawiliśmy również funkcję rand(), która nie działała dla dużych wartości (powyżej 32000), zastępując qrand generatorem QRandomGenerator z Qt (qrand najwyraźniej oznaczono jako niezalecany w Qt 5.11).

Tę funkcję opracował olivierdalang
### Nowość: obsługa języków w funkcjach format_date() i to\_{date,datetime,time}()
- `format_date('2012-05-15','d MMMM yyyy','fr') → '15 mai 2012'`
- `format_date('2012-05-15','d MMMM yyyy','it') → '15 maggio 2012'`
- `format_date('2012-05-15','d MMMM yyyy','en') → '15 May 2012'` Formatuje wartość typu data lub ciąg znaków do ciągu znaków w niestandardowym formacie. Korzysta z ciągów formatujących datę i czas w Qt. Zobacz QDateTime::toString.

Domyślnie te wyrażenia korzystają z ustawień regionalnych aplikacji. Dodanie opcjonalnego parametru języka umożliwia obsługę dat niezgodnych z tymi domyślnymi ustawieniami regionalnymi (np. gdy w QGIS uruchomionym w anglojęzycznym systemie próbujemy przekształcić ciąg znaków w formacie francuskim w obiekt daty).

Tę funkcję opracował Mathieu Pellerin
## Wektoryzacja
### Nowość: Edycja nieprawidłowych atrybutów podczas kopiowania i wklejania do innej warstwy
Podczas kopiowania i wklejania obiektów z jednej warstwy do drugiej, jeśli w warstwie docelowej obowiązują ograniczenia (np. zakaz wartości null), których nie można automatycznie spełnić za pomocą wartości domyślnych, pojawia się okno dialogowe pozwalające poprawić nieprawidłowe atrybuty lub świadomie zignorować ograniczenia.

![obraz38](images/entries/5bd43dd39955e37ace130038b968550c6fa260c5.gif)

Tę funkcję sfinansował [Urząd ds. Lasów i Dzikiej Zwierzyny w Zug](https://www.zg.ch/behoerden/direktion-des-innern/wald-und-wild)

Tę funkcję opracował [David Signer (OPENGIS.ch)](http://www.opengis.ch)
### Nowość: Równoległe tworzenie pamięci podręcznej przyciągania
W poprzedniej wersji QGIS pamięć podręczna indeksu przyciągania była tworzona sekwencyjnie i przed rozpoczęciem edycji trzeba było poczekać na zindeksowanie wszystkich warstw. Dzięki programowi grantowemu QGIS.org QGIS tworzy teraz pamięć podręczną indeksu przyciągania równolegle dla każdej warstwy, co przyspiesza cały proces. Złagodzono również wymagania dotyczące przyciągania: nie trzeba już czekać na utworzenie całej pamięci podręcznej — można rozpocząć edycję, a informacje o przyciąganiu pojawią się, gdy tylko będą gotowe.

![obraz39](images/entries/d77958db7175267448d9b94950532dee8b90145c.webp)

Ta funkcja została sfinansowana przez [QGIS.org](https://qgis.org)

Tę funkcję opracował [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
## Zarządzanie danymi
### Funkcja: Usprawnienia eksportu do DXF
Przebudowaliśmy proces eksportu do DXF. Zwiększa to niezawodność eksportu i zapewnia nowe funkcje.
- Style geometrii są eksportowane, a bloki są wykorzystywane
- Współrzędna Z geometrii 3D jest zachowywana
- Etykiety są eksportowane z uwzględnieniem ich punktów zaczepienia oraz ustawień wyrównania w poziomie i pionie lub kwadrantu

Cały proces eksportu do DXF został też przygotowany do uruchamiania w wątku. Dzięki temu już tylko krok dzieli go od uruchamiania w tle, możliwości anulowania trwającego eksportu czy udostępnienia jako algorytmu przetwarzania.

Tę funkcję sfinansował [kanton Szafuza](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-1262910-DE.html)

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Formularze i widżety
### Funkcja: Tworzenie obiektu z geometrią z poziomu edytora relacji
Dodaliśmy możliwość dodawania nowego obiektu i digitalizacji jego geometrii bezpośrednio w widżecie edytora relacji. Teraz łatwiej dodać obiekt z geometrią powiązany z aktualnie wyświetlanym obiektem nadrzędnym.

![obraz40](images/entries/fe03aefab87464e54b70569e6d05ad09a1b8fae5.gif)

Tę funkcję sfinansowała [grupa użytkowników QWAT](http://qwat.org/about/)

Tę funkcję opracował [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funkcja: Ulepszenie okna dialogowego wyboru obiektów
W widżecie edytora relacji można powiązać aktualnie wyświetlany obiekt z istniejącymi obiektami. Okno dialogowe wyboru obiektów pozwala wybrać te obiekty. Dzięki grupie użytkowników QWAT wybór obiektów jest teraz wspólny z wyborem w widoku mapy, co ułatwia odnalezienie i wskazanie obiektu, który chcesz powiązać. Dodaliśmy też możliwość filtrowania wyświetlanych obiektów (zaznaczonych, widocznych na mapie, pasujących do wyrażenia\...) z wykorzystaniem tych samych widżetów, które są już dostępne w formularzu atrybutów.

![obraz41](images/entries/a65364e6a48857a8720643c41a3cb17461d9e16a.gif)

Tę funkcję sfinansowała [grupa użytkowników QWAT](http://qwat.org/about/)

Tę funkcję opracował [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funkcja: Usprawnienia obsługi projektanta formularzy typu „przeciągnij i upuść”
W projektancie formularzy typu „przeciągnij i upuść” wprowadzono kilka przydatnych usprawnień obsługi
- Obie listy (dostępnych pól i drzewa układu) są teraz zsynchronizowane: po zaznaczeniu pozycji na jednej liście pasujący element zostaje zaznaczony na drugiej.
- Ukryte okna dialogowe konfiguracji (dostępne po podwójnym kliknięciu) przeniesiono do prawego panelu

![obraz42](images/entries/5f47cb6311a9bffef94128a703719d709deb995a.gif)

Tę funkcję sfinansowano ze środków QGIS.org na poprawianie błędów

Tę funkcję opracował [Denis Rouzaud, OPENGIS.ch](https://opengis.ch)
## Legenda warstwy
### Funkcja: Obsługa wyświetlania grafik legend WMTS w drzewie warstw
Dodaliśmy obsługę wyświetlania grafik legend WMTS bezpośrednio w drzewie warstw, tak jak ma to już miejsce w przypadku grafik legend WMS.

Przykład:

![obrazQ4](https://user-images.githubusercontent.com/1298852/72462785-33351c80-37d2-11ea-98f2-ce0d5221e1f5.png)

Przykładowe zastosowanie: <https://wmts10.geo.admin.ch/EPSG/2056/1.0.0/WMTSCapabilities.xml>

Tę funkcję opracował [Sandro Mani](https://api.github.com/users/manisandro)
## Narzędzia analizy
### Funkcja: Eksport wygładzonych warstwic z warstwy siatki
Do API biblioteki analitycznej QGIS dodano nowy algorytm do bezpośredniego eksportu warstwic i poligonów. Metoda ta nie opiera się na algorytmach GDAL, lecz bezpośrednio wykorzystuje metody interpolacji na siatce trójkątnej warstwy siatki. Jest szybka i daje wygładzone kształty, zgodne z obrazami renderowanymi w QGIS. Nowy algorytm przetwarzania można wypróbować w panelu algorytmów Crayfish.

![obraz44](images/entries/044ad55bfb4287026b4e002c46c8687093488d22.webp)

Tę funkcję sfinansowało [austriackie Ministerstwo Rolnictwa, Leśnictwa, Środowiska i Gospodarki Wodnej](https://www.bmlfuw.gv.at)

Tę funkcję opracował [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Funkcja: Obsługa zestawów danych zdefiniowanych na ścianach w kalkulatorze siatki QGIS
Kalkulatora siatki można używać do wszystkich typów zestawów danych, zdefiniowanych zarówno na ścianach, jak i w wierzchołkach. Dodatkowo umożliwia on użytkownikom zapisanie wyniku obliczeń pod inną nazwą lub w innym formacie. Pozwala to na przykład pracować z danymi FLO-2D lub HEC-RAS w kalkulatorze siatki QGIS

![obraz45](images/entries/044d52fe937887854583ecfdc551e73eafb94a41.webp)

Tę funkcję sfinansowało [austriackie Ministerstwo Rolnictwa, Leśnictwa, Środowiska i Gospodarki Wodnej](https://www.bmlfuw.gv.at)

Tę funkcję opracował [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
## Processing
### Funkcja: Pakietowanie nowych warstw do istniejącego pliku GeoPackage
Ulepszyliśmy istniejący algorytm przetwarzania *Pakietuj warstwy*, aby umożliwić dodawanie nowych warstw do istniejących plików GeoPackage. Aby z tego skorzystać, wystarczy wyłączyć parametr OVERWRITE i wskazać istniejący plik GeoPackage.

![obraz46](images/entries/35d87f4826aad132de4a0b99ac7c775f6aa9b029.webp)

Tę funkcję sfinansowała firma [BikePlan](https://www.bikeplan.ch/)

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Funkcja: Logika rozmyta — rozmywanie rastra (liniowa funkcja przynależności)
Algorytm Rozmywanie rastra (liniowa funkcja przynależności) jest natywną implementacją algorytmu logiki rozmytej. Przekształca raster wejściowy w raster rozmyty, przypisując wartości od 0 do 1 zgodnie z liniową funkcją przynależności do zbioru rozmytego. Wartość 0 oznacza brak przynależności do zdefiniowanego zbioru rozmytego, a wartość 1 — pełną przynależność. Pomiędzy nimi stopień przynależności wartości rastra zmienia się zgodnie z liniową funkcją przynależności.

![obraz47](images/entries/bfb37d710293c252dae11b67b25bdc1431f13815.webp)

Tę funkcję opracował [Clemens Raffler](https://github.com/root676)
### Nowość: Logika rozmyta - Rozmywanie rastra (potęgowa funkcja przynależności)
Algorytm Rozmywanie rastra (potęgowa funkcja przynależności) jest natywną implementacją algorytmu logiki rozmytej. Przekształca raster wejściowy w raster rozmyty, przypisując wartości od 0 do 1 zgodnie z potęgową funkcją przynależności rozmytej. Wartość 0 oznacza brak przynależności do zdefiniowanego zbioru rozmytego, a wartość 1 — pełną przynależność. Pomiędzy nimi stopień przynależności wartości rastra zmienia się zgodnie z potęgową funkcją przynależności.

![obraz48](images/entries/7a81ecd4414ee39b37e575863687615c88e9a856.webp)

Tę funkcję opracował [Clemens Raffler](https://github.com/root676)
### Nowość: Logika rozmyta - Rozmywanie rastra (funkcja przynależności typu „małe”)
Algorytm Rozmywanie rastra (funkcja przynależności typu „małe”) jest natywną implementacją algorytmu logiki rozmytej. Przekształca raster wejściowy w raster rozmyty, przypisując wartości od 0 do 1 zgodnie z funkcją przynależności rozmytej typu \'małe\'. Wartość 0 oznacza brak przynależności do zdefiniowanego zbioru rozmytego, a wartość 1 — pełną przynależność. Pomiędzy nimi stopień przynależności wartości rastra zmienia się zgodnie z funkcją przynależności typu \'małe\'. Funkcja typu \'małe\' jest konstruowana na podstawie dwóch określonych przez użytkownika wartości rastra wejściowego, które wyznaczają punkt połowicznej przynależności (punkt środkowy, dla którego wynik wynosi 0.5) oraz wstępnie zdefiniowany parametr rozpiętości funkcji, który kontroluje tempo jej zmian.

![obraz49](images/entries/2bef948a7b02bd26208ca98e9ddb243d46d104a6.webp)

Tę funkcję opracował [Clemens Raffler](https://github.com/root676)
### Nowość: Logika rozmyta - rozmywanie rastra (przynależność dla dużych wartości)
Algorytm rozmywania rastra (przynależność dla dużych wartości) jest natywną implementacją algorytmu logiki rozmytej. Przekształca raster wejściowy w raster rozmyty, przypisując mu wartości od 0 do 1 zgodnie z funkcją przynależności rozmytej \'duże wartości\'. Wartość 0 oznacza brak przynależności do zdefiniowanego zbioru rozmytego, a wartość 1 — pełną przynależność. Dla wartości pośrednich stopień przynależności wartości rastra jest zgodny z funkcją przynależności \'duże wartości\'. Funkcja \'duże wartości\' jest tworzona na podstawie dwóch wartości rastra wejściowego zdefiniowanych przez użytkownika, które określają punkt połowicznej przynależności (punkt środkowy, dla którego wynik wynosi 0.5) oraz zadany rozrzut funkcji, który steruje jej narastaniem.

![obraz50](images/entries/10963d11812664a76d4fc3fac72777c34a08c767.webp)

Tę funkcję opracował [Clemens Raffler](https://github.com/root676)
### Nowość: Logika rozmyta - rozmywanie rastra (przynależność Gaussa)
Algorytm rozmywania rastra (przynależność Gaussa) jest natywną implementacją algorytmu logiki rozmytej. Przekształca raster wejściowy w raster rozmyty, przypisując mu wartości od 0 do 1 zgodnie z funkcją przynależności rozmytej \'Gaussa\'. Wartość 0 oznacza brak przynależności do zdefiniowanego zbioru rozmytego, a wartość 1 — pełną przynależność. Dla wartości pośrednich stopień przynależności wartości rastra jest zgodny z funkcją przynależności \'Gaussa\'. Funkcja Gaussa jest tworzona na podstawie dwóch wartości wejściowych zdefiniowanych przez użytkownika, które określają punkt środkowy funkcji Gaussa (punkt środkowy, dla którego wynik wynosi 1) oraz zadany rozrzut funkcji, który steruje jej rozrzutem.

![obraz51](images/entries/58068dc6518a0df20a39df69ea4175f7b196b049.webp)

Tę funkcję opracował [Clemens Raffler](https://github.com/root676)
### Nowość: Logika rozmyta - rozmywanie rastra (przynależność według bliskości)
Algorytm rozmywania rastra (przynależność według bliskości) jest natywną implementacją algorytmu logiki rozmytej. Przekształca raster wejściowy w raster rozmyty, przypisując mu wartości od 0 do 1 zgodnie z funkcją przynależności rozmytej \'bliskość\'. Wartość 0 oznacza brak przynależności do zdefiniowanego zbioru rozmytego, a wartość 1 — pełną przynależność. Dla wartości pośrednich stopień przynależności wartości rastra jest zgodny z funkcją przynależności \'bliskość\'. Funkcja bliskości jest tworzona na podstawie dwóch wartości wejściowych zdefiniowanych przez użytkownika, które określają punkt środkowy funkcji bliskości (punkt środkowy, dla którego wynik wynosi 1) oraz zadany rozrzut funkcji, który steruje jej rozrzutem.

![obraz52](images/entries/a4873da4c5e782a14caaa02f279ef92ba5bf5a38.webp)

Tę funkcję opracował [Clemens Raffler](https://github.com/root676)
### Nowość: Przeniesienie algorytmu Zagęść według liczby do C++
Przenieśliśmy algorytm Zagęść według liczby do C++, aby przyspieszyć jego działanie w porównaniu z poprzednią implementacją w Pythonie. Nowy algorytm udostępnia również parametr liczby jako parametr dynamiczny, dzięki czemu można nim sterować za pomocą wyrażeń lub wartości pól.

![obraz53](images/entries/680eb97f65d08de5541f4b1f5ac4425f45988cc2.webp)

Tę funkcję opracował [Clemens Raffler](https://github.com/root676)
### Funkcja: Przeniesienie algorytmu „Losowe punkty w zasięgu” do C++
Przenieśliśmy algorytm „Losowe punkty w zasięgu” do C++. Dzięki temu działa on szybciej niż poprzednia implementacja w Pythonie. Nowy algorytm udostępnia również zaawansowany parametr określający maksymalną liczbę ponownych prób wyszukiwania losowo rozmieszczonych punktów z zachowaniem określonej odległości między wszystkimi punktami.

![obraz54](images/entries/c452431d9a2cd9f9f76869cf98e09e18bf2a81a4.webp)

Tę funkcję opracował [Clemens Raffler](https://github.com/root676)
### Funkcja: Algorytm obliczania gęstości linii
W tej wersji dodaliśmy natywny algorytm obliczania gęstości linii w postaci rastra. Algorytm ten oblicza gęstość linii na podstawie promienia wyszukiwania i wag linii znajdujących się w jego obrębie. Algorytm został przeniesiony, aby udostępnić w QGIS więcej funkcji z rozszerzenia ArcGIS Spatial Analyst.

![obraz55](images/entries/b28bbe3d5129ccc5dd61585dc1a9e31383a59c6f.webp)

Tę funkcję opracował [Clemens Raffler](https://github.com/root676)
### Funkcja: Nowy algorytm \"Napraw plik Shapefile\"
Dodaliśmy nowy algorytm, który wykorzystuje GDAL do naprawy plików Shapefile z uszkodzonym lub brakującym plikiem .SHX.

![obraz56](images/entries/c3a6a174187284126ea0af289614505ab8c0c593.webp)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Dodanie nowego algorytmu \"Wykryj zmiany w zestawie danych\"
Ten algorytm porównuje dwie warstwy wektorowe i określa, które obiekty pozostały niezmienione, zostały dodane lub usunięte. Służy do porównywania dwóch różnych wersji tego samego zestawu danych.

Podczas porównywania obiektów geometrie obiektów pierwotnych i zmienionych będą porównywane ze sobą. W zależności od ustawienia „Sposób porównywania geometrii” porównanie będzie dokładne (geometrie muszą być dokładnie takie same, włącznie z kolejnością i liczbą wierzchołków) lub wyłącznie topologiczne (geometrie są uznawane za równe, jeśli wszystkie ich krawędzie składowe się pokrywają. Na przykład linie o tych samych położeniach wierzchołków, ale przeciwnych kierunkach będą w tej metodzie uznawane za równe). Jeśli wybrano porównanie topologiczne, wartości z lub m obecne w geometriach nie będą porównywane.

Domyślnie algorytm porównuje wszystkie atrybuty obiektów pierwotnych i zmienionych. Jeśli parametr „Atrybuty uwzględniane przy dopasowywaniu” zostanie zmieniony, porównywane będą tylko wybrane atrybuty (co pozwala użytkownikom np. pominąć pole znacznika czasu lub ID, które zgodnie z oczekiwaniami zmienia się między wersjami).

Jeśli jakiekolwiek obiekty w warstwach pierwotnych lub zmienionych nie mają przypisanej geometrii, należy zadbać o to, aby miały unikalny zestaw wartości atrybutów wybranych do porównania. Jeśli ten warunek nie zostanie spełniony, pojawią się ostrzeżenia, a uzyskane wyniki mogą być mylące.

Algorytm tworzy trzy warstwy: jedną zawierającą wszystkie obiekty uznane za niezmienione między wersjami, drugą zawierającą obiekty usunięte z warstwy pierwotnej, których nie ma w warstwie zmienionej, oraz trzecią zawierającą obiekty dodane do warstwy zmienionej, których nie ma w warstwie pierwotnej.

![obraz57](images/entries/e38dcea12e1198341eb9f0bd45a33ebf7eda390b.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Nowy tryb w narzędziu \"Złącz atrybuty według lokalizacji\", pobierający atrybuty tylko z pasującego obiektu o największej powierzchni nakładania się
Pozwala to łatwo wykonywać złączenia poligon-\>poligon, gdy oczekujemy tylko jednego pasującego obiektu i nie chcemy uwzględniać obiektów, które jedynie się stykają lub nakładają się tylko niewielkimi skrawkami poligonów.

![obraz58](images/entries/27b8e5e11deca93ffade31b86edc712ce918d179.webp)

Tę funkcję sfinansowano ze środków SMEC/SJ

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Dodano natywny algorytm transformacji afinicznej dla danych wektorowych
Oferuje następujące korzyści w porównaniu z wersjami GRASS/SAGA:
- Pełna obsługa wartości z/m i geometrii krzywoliniowych bez utraty krzywych
- Działa ze wszystkimi natywnymi typami danych, bez potrzeby konwersji formatu
- Obsługuje dynamiczne parametry przesunięcia/skalowania/obrotu (definiowane przez dane, osobno dla każdego obiektu)
- Umożliwia transformację i skalowanie zarówno wartości Z, jak i M (jeśli występują)
- Obsługuje tryb edycji w miejscu

![obraz59](images/entries/1bfee3c2e208ecca6c235d96f83966ec808a0b1c.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Dodanie algorytmu gdal_viewshed
Udostępnienie nowego narzędzia gdal_viewshed w panelu algorytmów przetwarzania. Uwaga: wymaga to GDAL \>= 3.1.

Tę funkcję opracował Alexander Bruy
## Przeglądarka
### Funkcja: Dostosowywanie elementów wyświetlanych w przeglądarce
Dodanie możliwości dostosowywania elementów wyświetlanych w przeglądarce w oknie dialogowym dostosowywania interfejsu. Użytkownik może ukryć niektóre elementy najwyższego poziomu w panelu przeglądarki (np. Ulubione, dostawcę PostGIS, MSSQL, Oracle, Woluminy, \...)

![obraz60](images/entries/5e8e9037420b83cd44d4e1994d4119e4ae92c8aa.webp)

Tę funkcję sfinansowała [Rada Miasta i Hrabstwa Limerick](https://www.limerick.ie/council)

Tę funkcję opracował [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Funkcja: Wyświetlanie plików html w panelu przeglądarki
Ta funkcja umożliwia wyświetlanie i otwieranie plików .htm(l) z panelu przeglądarki. Są one często używane do dokumentowania plików danych lub projektów kartograficznych.

![obraz61](images/entries/0db8930d20ca6f2fbf5b29593afdcf59e1af8d1e.webp)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Wyświetlanie działania \"Otwórz dokument\...\" w przeglądarce
Kliknięcie prawym przyciskiem myszy niektórych plików w przeglądarce umożliwia ich otwarcie w domyślnej aplikacji zewnętrznej dla danego typu pliku

Na przykład pliki PDF otworzą się w domyślnej zewnętrznej przeglądarce plików PDF.

Działa z plikami PDF, ODS, XLS(X), CSV, TXT, PNG, JPEG, TIFF, SVG (inne typy będą prawdopodobnie wymagały więcej pracy, ponieważ obecnie nie są wyświetlane w przeglądarce).

![obraz62](images/entries/447f201d2342a64912bbef1e1d0aa3ebb8963ae4.gif)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)
### Funkcja: Możliwość dostosowywania elementów wyświetlanych w przeglądarce
Możesz teraz dostosowywać elementy wyświetlane w przeglądarce. Użytkownik może zdecydować (w oknie dialogowym dostosowywania interfejsu) o ukryciu niektórych głównych elementów panelu przeglądarki (np. Ulubionych lub dostawcy PostGIS, \...)

![Zrzut ekranu z 2020-01-09 o 09 17 05](https://user-images.githubusercontent.com/804608/72050388-466f5600-32c1-11ea-94f5-092cc8471243.png)

Tę funkcję sfinansowała Rada Miasta i Hrabstwa Limerick

Tę funkcję opracował [Peter Petrik](https://api.github.com/users/PeterPetrik)
### Funkcja: Dodanie akcji Odśwież do usług OGC
Możesz teraz odświeżać usługi OGC w przeglądarce. Poniższy zrzut ekranu pokazuje przykład działania tej funkcji dla połączeń WMS/WMTS:

![Odświeżanie usług OGC](https://user-images.githubusercontent.com/2663775/71974919-cfd04b00-3223-11ea-834d-ff016c70a8c6.gif)

Tę funkcję opracował [Samweli Mwakisambwe](https://api.github.com/users/Samweli)
## Źródła danych
### Funkcja: Zmiana ikony kolekcji warstw WMTS
Zmieniono ikonę elementu kolekcji warstw WMTS — wcześniej zamiast ikony związanej z WMTS używano ikony schematu bazy danych. Teraz używana jest ogólna ikona WMS.

Tę funkcję sfinansowała firma [Kartoza](http://kartoza.com/)

Tę funkcję opracował [Samweli Mwakisambwe](http://samweli.github.io/)
### Funkcja: Dodanie właściwości URL metadanych w zakładce metadanych warstwy dla usług WMS / WMTS i WCS
Tę funkcję sfinansowała firma [Kartoza](http://kartoza.com/)

Tę funkcję opracował [Samweli Mwakisambwe](http://samweli.github.io/)
### Funkcja: Pobieranie i wyświetlanie metadanych wymiarów w metadanych warstwy WMS
![obraz65](images/entries/d058ac6b89a8d06169b06580843967ad26e1ef54.webp)

Tę funkcję sfinansowała firma [Kartoza](http://kartoza.com/)

Tę funkcję opracował [Samweli Mwakisambwe](http://samweli.github.io/)
### Funkcja: Dodanie akcji odświeżania do wpisów usług OGC
![obraz66](images/entries/7ce331ee78be7f8b0693c653ecc58916d70a1a92.gif)

Tę funkcję sfinansowała firma [Kartoza](http://kartoza.com/)

Tę funkcję opracował [Samweli Mwakisambwe](http://samweli.github.io/)
### Funkcja: Siatki 3D ułożone warstwowo
MDAL i QGIS obsługują teraz warstwowe siatki 3D, zwłaszcza w formacie TUFLOW-FV. W tym wydaniu należy wybrać odpowiednią metodę uśredniania w interfejsie QGIS, a dane można przeglądać tak jak każdy inny zestaw danych 2D.

![obraz67](images/entries/dc3d85153d9bcecdf7ebbc6433c7cb40319e00dd.webp)

Tę funkcję sfinansowała firma [TUFLOW](http://www.tuflow.com)

Tę funkcję opracował [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Funkcja: Naprawa licznych problemów z kodowaniem plików Shapefile
Ta zmiana naprawia (wadliwą z założenia?) obsługę kodowania plików Shapefile, która od lat stanowiła problem w QGIS.

Zobacz dyskusję:
- [#21264](https://github.com/qgis/QGIS/issues/21264)
- <http://osgeo-org.1560.x6.nabble.com/Shapefile-with-file-cpg-codepage-td5275106.html>
- <http://osgeo-org.1560.x6.nabble.com/QGIS-ignore-the-cpg-files-when-loading-shapefiles-td5348021.html>

(+ inne!)

Dotychczas mieliśmy dwie różne ścieżki kodu do dekodowania atrybutów po stronie GDAL LUB po stronie QGIS. Niestety są one ze sobą niezgodne, a ze względu na API GDAL służące do tego celu nie możemy ujednolicić obu podejść. (Więcej szczegółów technicznych w opisie zatwierdzenia!)

Teraz więc:
- zawsze dekodujemy po stronie QGIS. Pozwala to użytkownikom ręcznie zmienić zadeklarowane kodowanie pliku Shapefile, ponieważ takie deklaracje są często niepoprawne!
- korzystamy z przeniesionej z GDAL logiki wykrywania plików Shapefile (nie jest ona udostępniana w API GDAL, więc musiałem ją tutaj ponownie zaimplementować), aby domyślnie odczytywać pliki Shapefile z uwzględnieniem osadzonych informacji o kodowaniu (z plików CPG lub informacji LDID w DBF)
- Całkowicie usuwamy mylącą i niedziałającą opcję \"Ignoruj deklarację kodowania pliku Shapefile\", ponieważ nie jest już potrzebna \-- użytkownicy ZAWSZE mogą w razie potrzeby ręcznie zmienić kodowanie warstw Shapefile
- Zawsze pokazujemy użytkownikom wykryte osadzone kodowanie we właściwościach warstwy, zamiast zawsze wyświetlać \"UTF-8\", gdy wykorzystywane są osadzone informacje o kodowaniu

Powinno to połączyć zalety obu podejść \-- zapewnić dobre domyślne zachowanie, dzięki któremu pliki Shapefile są odczytywane z prawidłowym kodowaniem, a jednocześnie nadal pozwalać użytkownikom w razie potrzeby zmieniać je dla poszczególnych warstw.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Obsługa edycji typów krzywych w Oracle
We wcześniejszych wersjach QGIS nie można było edytować niektórych typów geometrii pochodzących z bazy danych Oracle. Dodaliśmy więc obsługę edycji następujących typów geometrii:
- CircularString(Z)
- CompoundCurve(Z)
- MultiCurve(Z)
- CurvePolygon(Z)
- MultiSurface(Z)

Tę funkcję sfinansowała Lille Metropole

Tę funkcję opracował [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funkcja: Obsługa rastrów MBtiles w dostawcy danych WMS
Ta funkcja dodaje obsługę kafelkowych map rastrowych MBtiles do dostawcy danych WMS, dzięki czemu wykorzystuje on te same ścieżki kodu co w przypadku kafelków WMTS lub XYZ. Oto zalety rozwiązania opartego na dostawcy danych WMS:
- prawidłowe skalowanie kafelków na ekranach o wysokim dpi
- lepszy wygląd, gdy poziom powiększenia nie odpowiada natywnej rozdzielczości kafelków. Dostawca danych WMS stosuje skalowanie z wygładzaniem, podczas gdy GDAL domyślnie używa interpolacji metodą najbliższego sąsiada.
- wyświetlanie kafelka mapy już podczas renderowania (w przypadku GDAL mapa pozostaje pusta, dopóki wszystko nie zostanie wczytane)
- możliwość korzystania z panelu z suwakiem skali kafelków
- szybsze działanie - głównie dzięki wczytywaniu mniejszej liczby kafelków na ekranach o wysokim dpi

Tę funkcję opracował [Martin Dobias](https://api.github.com/users/wonder-sk)
### Funkcja: Natywny dostawca danych rastrowych PostGIS
Jest to implementacja dostawcy danych rastrowych PostGIS w rdzeniu QGIS. Kafelki są buforowane w pamięci RAM.

Tę funkcję sfinansowała firma Christmas Holidays Inc.

Tę funkcję opracował [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funkcja: Wyświetlanie metadanych wymiarów w metadanych warstwy WMS
![Metadane warstwy czasowej WMS w QGIS](https://user-images.githubusercontent.com/2663775/71542497-37f77500-2978-11ea-854b-d9a9ca2d6c77.png)

Tę funkcję opracował [Samweli Mwakisambwe](https://api.github.com/users/Samweli)
### Funkcja: Inne metody uśredniania siatki 3D
QGIS zawiera teraz liczne metody uśredniania warstw siatkowych (zob. [powiązaną propozycję QEP](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/158), a opis metod w [dokumentacji TUFLOW](https://fvwiki.tuflow.com/index.php?title=Depth_Averaging_Results)).
- SingleLevelAverageMethod (od góry)
- SingleLevelAverageMethod (od dołu)
- MultiLevelsFromTopAveragingMethod
- MultiLevelsFromBottomAveragingMethod
- SigmaAveragingMethod
- DepthAveragingMethod
- HeightAveragingMethod
- ElevationAveragingMethod

![Zrzut ekranu 2019-12-19 o 13 59 47](https://user-images.githubusercontent.com/804608/71175509-068bf480-2268-11ea-9d60-adad896912e2.png)

Tę funkcję opracował [Peter Petrik](https://api.github.com/users/PeterPetrik)
### Funkcja: Dostawca danych OGC API - Features
Ten nowy dostawca danych jest implementacją po stronie klienta niedawno przyjętej specyfikacji [OGC API - Obiekty - Część 1: Rdzeń](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html), znanej wcześniej jako WFS3. Jest zintegrowany z graficznym interfejsem użytkownika dostawcy WFS i wykorzystuje jego podstawowe mechanizmy do pobierania obiektów w tle ze stronicowaniem oraz lokalnego buforowania już pobranych obiektów, co zapewnia płynniejszą interaktywną pracę z zestawami danych.

![obraz70](images/entries/d74a13f520336e0c2e44469ee4e527188e2466de.webp)

Tę funkcję sfinansowała firma [Planet](https://planet.com)

Tę funkcję opracował [Even Rouault (Spatialys)](https://www.spatialys.com)
## QGIS Server
### Funkcja: Aplikacja serwera deweloperskiego QGIS
**Deweloperski serwer HTTP QGIS**

Jest to niewielka, niezależna aplikacja wiersza poleceń, która implementuje minimalny deweloperski serwer HTTP dla QGIS Server.

Może być przydatna podczas tworzenia i testowania projektów, modułów i wtyczek QGIS Server bez konieczności korzystania z pełnego stosu serwera WWW/FCGI.

![qgismapserver](https://user-images.githubusercontent.com/142164/73081781-84c36280-3ec8-11ea-9285-ab4c41e3082c.gif)
``` bash
Usage: qgis\_mapserver [options] [address:port]
QGIS Development Server

Options:
-h, --help Displays this help.
-v, --version Displays version information.
-l Sets log level (default: 0)
0: INFO
1: WARNING
2: CRITICAL
-p Path to a QGIS project file (*.qgs or* .qgz),
if specified it will override the query string MAP argument
and the QGIS\_PROJECT\_FILE environment variable

Arguments:
addressAndPort Listen to address and port (default: "localhost:8000")
address and port can also be specified with the environment
variables QGIS\_SERVER\_ADDRESS and QGIS\_SERVER\_PORT
```
Przykładowe dane wyjściowe:

`bash QGIS Development Server listening on http://localhost:8000 CTRL+C to exit 127.0.0.1 [lun gen 20 15:16:41 2020] 5140 103ms "GET /wfs3/?MAP=/home/ale/dev/QGIS/tests/testdata/qgis_server/test_project.qgs HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:41 2020] 3298 2ms "GET /wfs3/static/jsonFormatter.min.js HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:41 2020] 1678 3ms "GET /wfs3/static/jsonFormatter.min.css HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:41 2020] 1310 5ms "GET /wfs3/static/style.css HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:43 2020] 4285 13ms "GET /wfs3/collections?MAP=/home/ale/dev/QGIS/tests/testdata/qgis_server/test_project.qgs HTTP/1.1" 200`

Tę funkcję opracował [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funkcja: Dodanie parametrów NO_MTEXT i FORCE_2D do eksportu DXF na serwerze
QGIS Server obsługuje teraz nowe parametry `NO_MTEXT` i `FORCE_2D`, które pozwalają sterować symbolizacją tekstu i linii w generowanych plikach DXF. Dodano brakujące parametry do żądania GetDxf

Tę funkcję opracował [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Funkcja: Dodanie obsługi JSON w żądaniu WMS GetLegendGraphic
Ta funkcja dodaje obsługę odpowiedzi GetLegendGraphic zakodowanych w formacie JSON. Opiera się na wcześniejszych pracach \@pblottiere, który dodał QgsLegendRenderer::exportLegendToJson właśnie w tym celu.

Na przykład żądanie GetLegendGraphic z parametrem FORMAT=image/png, które generuje obraz

![obraz72](https://user-images.githubusercontent.com/76594/64876231-fbb13a80-d64e-11e9-83e5-120fb1bc0ea8.png)

z parametrem FORMAT=application/json wygeneruje następujący wynik

Obraz ikony jest zakodowany w base64 i można go wyświetlić bezpośrednio na stronie internetowej.

Tę funkcję opracował Éric Lemoine
## Programowalność
### Funkcja: Udostępnienie metod digitalizacji kształtów w QgisInterface
Akcje uruchamiające narzędzia rysowania nie były udostępnione w API, więc aby utworzyć akcję dla jednego z tych narzędzi, trzeba było odtwarzać klasy. Wywołanie takie jak `qgis.utils.iface.actionCircleCenterPoint().trigger()` ułatwia więc programowanie.

Tę funkcję sfinansowała grupa QWAT/QGEP

Tę funkcję opracował [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Stephena Knoxa
| Tytuł błędu | URL zgłoszenia (jeśli zgłoszono) | URL PR lub commitu |----|----|----|----| | Umożliwienie edycji pól JSON postgres w widżecie edycji tekstu | [#29361](https://github.com/qgis/QGIS/issues/29361) | [#30758](https://github.com/qgis/QGIS/pull/30758)

Tę funkcję opracował Stephen Knox
### Funkcja: Poprawki błędów autorstwa Alessandra Pasottiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Grupa \"Ostatnie\" nie pojawia się po otwarciu okna dialogowego \"Zaznacz za pomocą wyrażenia\" | [#33791](https://github.com/qgis/QGIS/issues/33791) | [PR #33922](https://github.com/qgis/QGIS/pull/33922) | [PR #33922](https://github.com/qgis/QGIS/pull/33922) |
| Serwer QGIS nie może znaleźć pliku shp; próbuje go otworzyć ze ścieżki bezwzględnej zamiast względnej | [#33200](https://github.com/qgis/QGIS/issues/33200) | [PR #33925](https://github.com/qgis/QGIS/pull/33925) | ryzykowne |
| niezgłoszone: błędny link na stronie elementów WFS3 serwera (zbyt wiele ukośników) | nie zgłoszono | [PR #33926](https://github.com/qgis/QGIS/pull/33926) | ryzykowne |
| QGIS skanuje tabele rastrowe podczas łączenia z PostGIS | [#33885](https://github.com/qgis/QGIS/issues/33885) | [PR #33922](https://github.com/qgis/QGIS/pull/33922) | [PR #34288](https://github.com/qgis/QGIS/pull/34288) |
| Zakładka Informacje we właściwościach warstwy - problemy z formatowaniem | [#33862](https://github.com/qgis/QGIS/issues/33862) | [PR #33955](https://github.com/qgis/QGIS/pull/33955) | [PR #34289](https://github.com/qgis/QGIS/pull/34289) |
| Nie można ustawić wartości min/max na liczby z częścią ułamkową w symbolizacji rastra w wersjach QGIS dla Linuksa | [#33859](https://github.com/qgis/QGIS/issues/33859) | u mnie działa w bieżącej gałęzi głównej |  |
| Metoda readStyle klasy QgsVectorLayer nie odczytuje widoczności zależnej od skali | [#33840](https://github.com/qgis/QGIS/issues/33840) | [PR #33987](https://github.com/qgis/QGIS/pull/33987) | [PR #34289](https://github.com/qgis/QGIS/pull/34289) |
| Symbolizacja sklasyfikowana nie działa dla kolumn typu bigint w QGIS | [#33585](https://github.com/qgis/QGIS/issues/33585) | [PR #33992](https://github.com/qgis/QGIS/pull/33992) | [PR #34290](https://github.com/qgis/QGIS/pull/34290) |
| QGIS nie stosuje pliku stylu do rastrów | [#29427](https://github.com/qgis/QGIS/issues/29427) | zmiana nie jest wymagana, ale analiza nadal trwa |  |
| kopiowanie / wklejanie obiektów nie działa poprawnie dla MultilinestringZ | [#33977](https://github.com/qgis/QGIS/issues/33977) | u mnie działa w bieżącej gałęzi głównej |  |
| Formularz edycji wyświetla i zapisuje surowe wartości domyślne z GeoPackage, SpatiaLite lub sqlite | [#33383](https://github.com/qgis/QGIS/issues/33383) | [PR #34012](https://github.com/qgis/QGIS/pull/34012) | [PR #34298](https://github.com/qgis/QGIS/pull/34298) |
| Nie można odznaczyć warstw w panelu kolejności warstw | [#33854](https://github.com/qgis/QGIS/issues/33854) | [PR #34015](https://github.com/qgis/QGIS/pull/34015) | [PR #34288](https://github.com/qgis/QGIS/pull/34288) |
| Kolumna tożsamościowa PostgreSQL nie jest poprawnie rozpoznawana | [#29560](https://github.com/qgis/QGIS/issues/29560) | [PR #34017](https://github.com/qgis/QGIS/pull/34017) | [PR #34291](https://github.com/qgis/QGIS/pull/34291) |
| Dostawca danych SpatiaLite nie rozpoznaje kluczy głównych z autoinkrementacją, gdy w definicji tabeli użyto grawisów | [#34085](https://github.com/qgis/QGIS/issues/34085) | [PR #34012](https://github.com/qgis/QGIS/pull/34012) | [PR #34298](https://github.com/qgis/QGIS/pull/34298) |
| Awaria QGIS, gdy klikam przycisk \"Zarządzaj motywami mapy\" | [#33295](https://github.com/qgis/QGIS/issues/33295) | [PR #34090](https://github.com/qgis/QGIS/pull/34090) | [PR #34098](https://github.com/qgis/QGIS/pull/34098) |
| QGIS Server - żądanie WMS GetPrint z parametrem ATLAS_PK kończy się niepowodzeniem | [#30817](https://github.com/qgis/QGIS/issues/30817) | u mnie działa w bieżącej gałęzi głównej |  |
| QGIS 3.10.2 zastępuje 0 wartością NULL | [#34118](https://github.com/qgis/QGIS/issues/34118) | [PR #34152](https://github.com/qgis/QGIS/pull/34152) | [PR #34292](https://github.com/qgis/QGIS/pull/34292) |
| Niespójne używanie/wyświetlanie reprezentacji wartości NULL | [#28643](https://github.com/qgis/QGIS/issues/28643) | [PR #34157](https://github.com/qgis/QGIS/pull/34157) | [PR #34293](https://github.com/qgis/QGIS/pull/34293) |
| DB Manager w wersji 3.11 Master nie może połączyć się z bazą danych z włączonym rozszerzeniem PostGIS | [#34132](https://github.com/qgis/QGIS/issues/34132) | [PR #34171](https://github.com/qgis/QGIS/pull/34171) | N/A |
| QGIS nie przestrzega wytycznych OGC dotyczących parametrów KVP | [#34148](https://github.com/qgis/QGIS/issues/34148) | [PR #34175](https://github.com/qgis/QGIS/pull/34175) | [PR #34294](https://github.com/qgis/QGIS/pull/34294) |
| QGIS 3.10 nie może znaleźć klucza głównego widoków PostgreSQL | [#34167](https://github.com/qgis/QGIS/issues/34167) | [PR #34179](https://github.com/qgis/QGIS/pull/34179) | [PR #34295](https://github.com/qgis/QGIS/pull/34295) |
| Duplikowanie warstwy tymczasowej pomija dodane pola | [#34134](https://github.com/qgis/QGIS/issues/34134) | [PR #34199](https://github.com/qgis/QGIS/pull/34199) | [PR #34203](https://github.com/qgis/QGIS/pull/34203) |
| XML projektu w QGIS z gałęzi master jest nieprawidłowy | [#34218](https://github.com/qgis/QGIS/issues/34218) | [PR #34219](https://github.com/qgis/QGIS/pull/34219) | [PR #34297](https://github.com/qgis/QGIS/pull/34297) |
| Formatowanie warunkowe całych wierszy formatuje niewłaściwe wiersze | [#34122](https://github.com/qgis/QGIS/issues/34122) | [PR #34305](https://github.com/qgis/QGIS/pull/34305) | [PR #34315](https://github.com/qgis/QGIS/pull/34315) |
| Wyrażenie filtra zwraca true w razie błędu | [#34259](https://github.com/qgis/QGIS/issues/34259) | [PR #34309](https://github.com/qgis/QGIS/pull/34309) | [PR #34512](https://github.com/qgis/QGIS/pull/34512) |
| Pola są przesunięte podczas importowania warstwy z atrybutem FID do GeoPackage | [#32927](https://github.com/qgis/QGIS/issues/32927) | [PR #32934](https://github.com/qgis/QGIS/pull/32934) | N/A |
| Operacja \"Podziel obiekty\" na warstwach PostGIS działa wolno od wersji 3.6 | [#34326](https://github.com/qgis/QGIS/issues/34326) | zamknięte: nie można odtworzyć problemu na żadnym z (kilku) dostarczonych zestawów danych |  |
| Nie można dodać/zapisać więcej niż 1 rekordu/obiektu w warstwie/tabeli SpatiaLite | [#34379](https://github.com/qgis/QGIS/issues/34379) | [PR #34423](https://github.com/qgis/QGIS/pull/34423) | [PR #34513](https://github.com/qgis/QGIS/pull/34513) |
| QGIS ulega awarii przy zmianie \"wartości domyślnej\" we właściwościach tymczasowej warstwy punktowej po edycji obiektu | [#34404](https://github.com/qgis/QGIS/issues/34404) | [PR #34428](https://github.com/qgis/QGIS/pull/34428) | [PR #34514](https://github.com/qgis/QGIS/pull/34514) |
| Kalkulator rastra nadaje jednemu wierszowi pikseli wartość nodata | [#34435](https://github.com/qgis/QGIS/issues/34435) | [PR #34460](https://github.com/qgis/QGIS/pull/34460) | [PR #34511](https://github.com/qgis/QGIS/pull/34511) |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it/)
### Funkcja: Poprawki błędów — Sandro Santilli
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| pliki repozytorium modyfikowane przez \'make check\' | [#25830](https://github.com/qgis/QGIS/issues/25830) |  |  |
| Uruchamianie zestawu testów pozostawia setki katalogów w \~/.local/share | [#34185](https://github.com/qgis/QGIS/issues/34185) | [Zmiana 96a7fb8](https://github.com/qgis/QGIS/commit/96a7fb8f5acf3a278919f88c7c5abc4d20b8b6c2) | N/A |
| Rezygnacja z używania niezalecanego konstruktora QgsCoordinateReferenceSystem | [PR #34186](https://github.com/qgis/QGIS/pull/34186) | [Zmiana b4fa419](https://github.com/qgis/QGIS/commit/b4fa419f7654ea7d1bce666b99f0534c415d8634) | N/A |
| Wyszukiwanie pointcloud tylko w schemacie, w którym zainstalowano to rozszerzenie | [#33509](https://github.com/qgis/QGIS/issues/33509) | [Zmiana 1f44b29](https://github.com/qgis/QGIS/commit/1f44b29933bff3b8806bba75b761dd47b6c349c8) | N/A |
| QGIS 3.10 nie może wczytać tabeli PostGIS w systemie MacOS Catalina | [#32558](https://github.com/qgis/QGIS/issues/32558) | [Zmiana d15ce6b](https://github.com/qgis/QGIS/commit/d15ce6b4c30f9faed8b818c575d6b729192fa064) | [Zmiana a06b164](https://github.com/qgis/QGIS/commit/a06b164b5465ee7a0f8509e737d7c71ea7c166db) |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował Sandro Santilli
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Awaria przy stosowaniu nieprawidłowego filtra do warstwy OAFeat | [#33878](https://github.com/qgis/QGIS/issues/33878) | [PR #33927](https://github.com/qgis/QGIS/pull/33927) | [PR #33958](https://github.com/qgis/QGIS/pull/33958) |
| Dostawca danych Oracle: usunięcie ostrzeżeń kompilatora | - | [PR #33930](https://github.com/qgis/QGIS/pull/33930) | - |
| Nie można zaimportować danych wektorowych 3D do źródła danych SpatiaLite (działa dla GPKG) | [#33883](https://github.com/qgis/QGIS/issues/33883) | [PR #33938](https://github.com/qgis/QGIS/pull/33938) | [PR #33945](https://github.com/qgis/QGIS/pull/33945) |
| \[Oracle\] Naprawa obsługi MultiSurface z poligonem o prostych krawędziach | - | [PR #33959](https://github.com/qgis/QGIS/pull/33959) | niewykonalne |
| Geometrie zapisane w tabeli Oracle nie przechodzą sprawdzenia sdo_geom.validate_geometry_with_context(..) | [#29085](https://github.com/qgis/QGIS/issues/29085) | [PR #33959](https://github.com/qgis/QGIS/pull/33959) | niewykonalne |
| QGIS WFS / OGC API -- Features nie wyświetla poprawnie atrybutów typu lista | [#33758](https://github.com/qgis/QGIS/issues/33758) | [PR #33983](https://github.com/qgis/QGIS/pull/33983) | N/A |
| Legenda powoduje awarię | [#32913](https://github.com/qgis/QGIS/issues/32913) | [PR #34004](https://github.com/qgis/QGIS/pull/34004) | [PR #34063](https://github.com/qgis/QGIS/pull/34063) |
| Ustawienie jednostek efektów rysowania nie jest zachowywane | [#34089](https://github.com/qgis/QGIS/issues/34089) | [PR #34135](https://github.com/qgis/QGIS/pull/34135) | [PR #34151](https://github.com/qgis/QGIS/pull/34151) |
| Nieprawidłowa georeferencja plików OZI .map | [#34299](https://github.com/qgis/QGIS/issues/34299) | [Zmiana w GDAL](https://github.com/OSGeo/gdal/commit/7bedf61bbb8d8c331642b44f30c083abb43f4085) | - |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Even Rouault](http://www.spatialys.com/)
### Nowość: Poprawki błędów autorstwa Alexandra Bruya
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Usuń rozwlekłe sformułowania z przycisków paska narzędzi układu | [#30161](https://github.com/qgis/QGIS/issues/30161) | [PR #33912](https://github.com/qgis/QGIS/pull/33912) |  |
| Nie można wkleić warstwy do pustego projektu | [#26710](https://github.com/qgis/QGIS/issues/26710) | [PR #33961](https://github.com/qgis/QGIS/pull/33961) | [PR #33965](https://github.com/qgis/QGIS/pull/33965) |
| DB Manager: okno dialogowe tworzenia warstwy powinno zostać zamknięte lub wyczyszczone po wygenerowaniu nowej warstwy | [#25535](https://github.com/qgis/QGIS/issues/25535) | [PR #33910](https://github.com/qgis/QGIS/pull/33910) |  |
| Dwa różne domyślne skróty klawiszowe panelu Stylizacja warstw (F7 i Ctrl+3) | [#26696](https://github.com/qgis/QGIS/issues/26696) | [PR #33984](https://github.com/qgis/QGIS/pull/33984) |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował Alexander Bruy
### Funkcja: Poprawki błędów autorstwa Paula Blottiere’a
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Naprawia kompilację w systemie Arch Linux | Nie zgłoszono | [PR #34110](https://github.com/qgis/QGIS/pull/34110) | [PR #34146](https://github.com/qgis/QGIS/pull/34146) |

| Przesuwanie etykiet nie działa z GPKG w QGIS 3.4 | [#30408](https://github.com/qgis/QGIS/issues/30408) | Zamknięte (działa w gałęzi głównej i w wersji 3.10) | - |

| Nie można korzystać z pamięci zewnętrznej w warstwie niebędącej w trybie edycji | [#30376](https://github.com/qgis/QGIS/issues/30376) | Informacja zwrotna (działa w gałęzi głównej i wersji 3.10) | - |

| Ustawienia DD bufora etykiet nie mają ustawionych pól i nie są renderowane w obszarze mapy | [#28544](https://github.com/qgis/QGIS/issues/28544) | [PR #34153](https://github.com/qgis/QGIS/pull/34153) | ryzykowne |

| QGIS nie wczytuje osadzonych warstw podczas otwierania projektów | [#34060](https://github.com/qgis/QGIS/issues/34060) | [PR #34311](https://github.com/qgis/QGIS/pull/34311) | [PR #34706](https://github.com/qgis/QGIS/pull/34706) |

| Osadzone warstwy są duplikowane po otwarciu | Niezgłoszone | [PR #34311](https://github.com/qgis/QGIS/pull/34311) | [PR #34706](https://github.com/qgis/QGIS/pull/34706) |

| Podniesienie poziomu wpisu w dzienniku dotyczącego wyjątku serwera | [Omówiono na liście qgis-developers](https://lists.osgeo.org/pipermail/qgis-developer/2020-February/060108.html) | [PR #34256](https://github.com/qgis/QGIS/pull/34256) | [PR #34539](https://github.com/qgis/QGIS/pull/34539) |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Paul Blottiere](https://hytech-imaging.fr/)
### Funkcja: Poprawki błędów autorstwa Denisa Rouzauda
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Awaria przy korzystaniu z relacji | [#33120](https://github.com/qgis/QGIS/issues/33120) | [PR #34255](https://github.com/qgis/QGIS/pull/34255) | - |
| Awaria przy korzystaniu z relacji V2 | [#33120](https://github.com/qgis/QGIS/issues/33120) | [PR #34403](https://github.com/qgis/QGIS/pull/34403) | gotowe |
| Naprawa wyświetlania akcji warstwy mapy w tabeli atrybutów | Nie zgłoszono | [PR #34266](https://github.com/qgis/QGIS/pull/34266) | gotowe |
| Ulepszenia DnD (synchronizacja zaznaczeń) | [#28570](https://github.com/qgis/QGIS/issues/28570) | [PR #34411](https://github.com/qgis/QGIS/pull/34411) | Do zrobienia? |
| Ulepszenia DnD (konfiguracja kontenera) | [#29063](https://github.com/qgis/QGIS/issues/29063) | [PR #34433](https://github.com/qgis/QGIS/pull/34433) |  |
| Ulepszenia DnD (bez ukrywania funkcji za dwukrotnym kliknięciem) | [#29063](https://github.com/qgis/QGIS/issues/29063) | [PR #34479](https://github.com/qgis/QGIS/pull/34479) |  |
| wyłączenie automatycznego przesuwania/zmiany skali podczas przeglądania tabeli atrybutów, gdy wyświetlane są tylko widoczne obiekty | [#34486](https://github.com/qgis/QGIS/issues/34486) | [PR #34493](https://github.com/qgis/QGIS/pull/34493) |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Denis Rouzaud](https://www.opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Juliena Cabiecesa
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Przyciąganie i narzędzie wierzchołków nie działają z niektórymi warstwami, jeśli przyciąganie było włączone podczas ich wczytywania | [#33449](https://github.com/qgis/QGIS/issues/33449) | [Propozycja zmian #33757](https://github.com/qgis/QGIS/pull/33757) | N/A |
| Przyciąganie niemożliwe w nowym projekcie z nową warstwą | [#32969](https://github.com/qgis/QGIS/issues/32969) | Duplikat | - |
| Pamięć podręczna narzędzia wierzchołków nie odświeża się po zmianach w obiektach liniowych | [#33947](https://github.com/qgis/QGIS/issues/33947) | Nie zostanie naprawione | - |
| \"Wypełnij pierścień\" nie uruchamia poprawnego obliczania pola powierzchni w wyrażeniu \"wartość domyślna\" | [#32377](https://github.com/qgis/QGIS/issues/32377) | Zamknięte (naprawione w wersji 3.10 i gałęzi głównej) | - |
| \"Wyświetl formularz obiektu\" otwiera niewłaściwy obiekt/rekord | [#33880](https://github.com/qgis/QGIS/issues/33880) | [PR #34009](https://github.com/qgis/QGIS/pull/34009) | Do zrobienia |
| setFilterExpression i filtr QGIS dają różne wyniki | [#33454](https://github.com/qgis/QGIS/issues/33454) | Zamknięte (nie jest to problem QGIS) | - |
| Awaria podczas korzystania z widoków Oracle z kluczem głównym zdefiniowanym jako number bez określonej dokładności | [#31626](https://github.com/qgis/QGIS/issues/31626) | [PR #34312](https://github.com/qgis/QGIS/pull/34312) | Do zrobienia |
| Klient WCS przestał działać z konkretną usługą po przejściu z wersji 2.18 na 3.x | [#33339](https://github.com/qgis/QGIS/issues/33339) | [PR #34300](https://github.com/qgis/QGIS/pull/34300) | Do zrobienia |
| Awaria w teście odwołania do relacji | [#34779](https://github.com/qgis/QGIS/issues/34779) | [PR #34822](https://github.com/qgis/QGIS/pull/34822) | Do zrobienia |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Julien Cabieces](https://www.oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Bertranda Rixa
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Przyciąganie i narzędzie wierzchołków nie działają z niektórymi warstwami, jeśli przyciąganie było włączone podczas ich wczytywania | [#33449](https://github.com/qgis/QGIS/issues/33449) | [Propozycja zmian #33757](https://github.com/qgis/QGIS/pull/33757) | N/A |
| Przyciąganie niemożliwe w nowym projekcie z nową warstwą | [#32969](https://github.com/qgis/QGIS/issues/32969) | Duplikat | - |
| Pamięć podręczna narzędzia wierzchołków nie odświeża się po zmianach w obiektach liniowych | [#33947](https://github.com/qgis/QGIS/issues/33947) | Nie zostanie naprawione | - |
| \"Wypełnij pierścień\" nie uruchamia poprawnego obliczania pola powierzchni w wyrażeniu \"wartość domyślna\" | [#32377](https://github.com/qgis/QGIS/issues/32377) | Zamknięte (naprawione w wersji 3.10 i gałęzi głównej) | - |
| \"Wyświetl formularz obiektu\" otwiera niewłaściwy obiekt/rekord | [#33880](https://github.com/qgis/QGIS/issues/33880) | [PR #34009](https://github.com/qgis/QGIS/pull/34009) | Do zrobienia |
| setFilterExpression i filtr QGIS dają różne wyniki | [#33454](https://github.com/qgis/QGIS/issues/33454) | Zamknięte (nie jest to problem QGIS) | - |
| Awaria podczas korzystania z widoków Oracle z kluczem głównym zdefiniowanym jako number bez określonej dokładności | [#31626](https://github.com/qgis/QGIS/issues/31626) | [PR #34312](https://github.com/qgis/QGIS/pull/34312) | Do zrobienia |
| Klient WCS przestał działać z konkretną usługą po przejściu z wersji 2.18 na 3.x | [#33339](https://github.com/qgis/QGIS/issues/33339) | [PR #34300](https://github.com/qgis/QGIS/pull/34300) | Do zrobienia |
| Awaria w teście odwołania do relacji | [#34779](https://github.com/qgis/QGIS/issues/34779) | [PR #34822](https://github.com/qgis/QGIS/pull/34822) | Do zrobienia |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Bertrand Rix](https://www.oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Loïca Bartolettiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Zamykanie linii w wierzchołku podczas edycji | [#32359](https://github.com/qgis/QGIS/issues/32359) | [PR #34217](https://github.com/qgis/QGIS/pull/34217) | [PR #34285](https://github.com/qgis/QGIS/pull/34285) |
| Naprawa linkowania GRASS w systemie FreeBSD | zgłoszono na liście mailingowej FreeBSD | [PR #34088](https://github.com/qgis/QGIS/pull/34088) | [PR #34238](https://github.com/qgis/QGIS/pull/34238) |
| \[Kształt regularny\] Umożliwienie cofania kliknięć podczas digitalizacji nowych obiektów | [#25597](https://github.com/qgis/QGIS/issues/25597) | [PR #34080](https://github.com/qgis/QGIS/pull/34080) | [PR #34302](https://github.com/qgis/QGIS/pull/34302) |
| Usuwanie dodanego wierzchołka podczas korzystania z narzędzia Dodaj ciąg łuków | [#29688](https://github.com/qgis/QGIS/issues/29688) | [PR #34058](https://github.com/qgis/QGIS/pull/34058) | [PR #34301](https://github.com/qgis/QGIS/pull/34301) |
| Obrys pomocniczy nie działa prawidłowo podczas digitalizacji \"Kształtów\" w obróconym oknie mapy | [#33287](https://github.com/qgis/QGIS/issues/33287) | Duplikat |  |
| Digitalizacja: LineStringZ nie dziedziczy współrzędnych Z z punktów, jeśli tworzenie linii rozpoczyna się od przyciągnięcia do punktu bez współrzędnej Z | [#33201](https://github.com/qgis/QGIS/issues/33201) | [PR #33642](https://github.com/qgis/QGIS/pull/33642) | [PR #33951](https://github.com/qgis/QGIS/pull/33951) |
| Podział obiektu powoduje awarię QGIS 3.4.6 | [#33408](https://github.com/qgis/QGIS/issues/33408) | Już naprawiono |  |
| Naprawa algorytmu zorientowanego minimalnego prostokąta ograniczającego | [#33532](https://github.com/qgis/QGIS/issues/33532) | [PR #34334](https://github.com/qgis/QGIS/pull/34334) | [PR #34338](https://github.com/qgis/QGIS/pull/34338) |
| błąd kąta zwracanego przez orientedMinimumBoundingBox() | [#31371](https://github.com/qgis/QGIS/issues/31371) | Zamknięto. Brak informacji zwrotnej |  |
| Naprawa kompilacji z txt2tags \>= 3.5 | zgłoszono bezpośrednio przez opiekuna QGIS we FreeBSD | [PR #34377](https://github.com/qgis/QGIS/pull/34377) | [PR #34389](https://github.com/qgis/QGIS/pull/34389) |
| Naprawa menu identyfikacji, gdy jako nazwa wyświetlana używane jest wyrażenie | nie zgłoszono | [PR #34361](https://github.com/qgis/QGIS/pull/34361) | [PR #34402](https://github.com/qgis/QGIS/pull/34402) |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Loïc Bartoletti](https://www.oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Sebastiena Peilleta
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Wydłużanie linii nie działa w warstwie compoundCurvedZ | [#32080](https://github.com/qgis/QGIS/issues/32080) | [PR #34055](https://github.com/qgis/QGIS/pull/34055) |  |
| Błąd projektowy w wyborze atrybutów obiektu | [#29542](https://github.com/qgis/QGIS/issues/29542) | [PR #34359](https://github.com/qgis/QGIS/pull/34359) |  |
| Nie można dodać nowego obiektu przy łączeniu dwóch tabel PostGIS | [#33148](https://github.com/qgis/QGIS/issues/33148) | [PR #34216](https://github.com/qgis/QGIS/pull/34216) |  |
| Kopiowanie/wklejanie z jednej warstwy do drugiej nie działa, gdy warstwa ma ograniczenia NOT NULL i włączone są grupy transakcji | [#29603](https://github.com/qgis/QGIS/issues/29603) | Już naprawiono w [PR #33688](https://github.com/qgis/QGIS/pull/33688) |  |
| QGIS zawiesza się podczas tworzenia nowych plików Shapefile | [#32069](https://github.com/qgis/QGIS/issues/32069) | Już naprawiono |  |
| Oracle : tabele są wyświetlane raz dla poligonów i raz dla multipoligonów, ale w obu przypadkach pokazują wszystkie geometrie | [#32521](https://github.com/qgis/QGIS/issues/32521) | [PR #34358](https://github.com/qgis/QGIS/pull/34358) |  |
| BŁĄD: naprawa zwracania nieprawidłowej warstwy w wersjach Oracle starszych niż 12 | nie zgłoszono | [PR #34546](https://github.com/qgis/QGIS/pull/34546) |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Funkcję opracował [Sebastien Peillet](https://www.oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Nyalla Dawsona
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Poprawka obliczania wartości wyrażeń IN/NOT IN dla bardzo długich ciągów znaków przypominających liczby | [#34314](https://github.com/qgis/QGIS/issues/34314) | [Zmiana 167e0de](https://github.com/qgis/QGIS/commit/167e0de65b0106a3c19181a2c415c2b0ba0da117) | [Zmiana aca059a](https://github.com/qgis/QGIS/commit/aca059a82021cb05b58664d3b0f2db751b8f37df) |
| \[przetwarzanie\] Narzędzie Definiuj odwzorowanie warstwy powinno zapisywać pliki .prj w formacie ESRI WKT1 | [#34007](https://github.com/qgis/QGIS/issues/34007) | [Zmiana f41dd11e](https://github.com/qgis/QGIS/commit/f41dd11e9214b4d6ca5dcc31c6612a65d134ce83) | Przesłano |
| Wyświetl \'nieznany układ współrzędnych\' na pasku stanu zamiast pustego tekstu, gdy w projekcie ustawiono nieznany układ współrzędnych | [#33458](https://github.com/qgis/QGIS/issues/33458) | [Zmiana c6319b2](https://github.com/qgis/QGIS/commit/c6319b263992c9d52646096d851cab6c674125ff) | Przesłano |
| Nie zmuszaj użytkowników do dokonywania wyboru w oknie dialogowym transformacji układu odniesienia | [#34234](https://github.com/qgis/QGIS/issues/34234) | [Zmiana 644a552](https://github.com/qgis/QGIS/commit/644a5525ec08a77b4c703a7066c94802bbfa1036) | Przesłano |
| Napraw awarię podczas zmiany źródła danych rastrowych | [#34231](https://github.com/qgis/QGIS/issues/34231) | [Zmiana caf334e6](https://github.com/qgis/QGIS/commit/caf334e65b11f9ee1590f74fe395e97d92bbe699) | [Zmiana b4142c3](https://github.com/qgis/QGIS/commit/b4142c3832b9f14de97df08caf20a06dee12c02f) |
| Obsługa jednostki typu \"m\" w niestandardowych ciągach WKT w kompilacjach z PROJ 6 | [#34196](https://github.com/qgis/QGIS/issues/34196) | [Zmiana bb20cee](https://github.com/qgis/QGIS/commit/bb20cee00a931da46b830f0d1e9565d9863f9ba3) | [Zmiana 97c50f9](https://github.com/qgis/QGIS/commit/97c50f929fbbdd9b3eaef8f8bdf423f9daa3a163) |
| Wyświetlanie pełnego zapisu WKT niestandardowego układu współrzędnych we właściwościach warstwy | [#33862](https://github.com/qgis/QGIS/issues/33862) | [Zmiana 19d58bda](https://github.com/qgis/QGIS/commit/19d58bda08c202b29020a3e9c485fac80350fc79) | [Zmiana 2908227](https://github.com/qgis/QGIS/commit/2908227f91ccfde245a0a608b50b7758b3eba8dd) |
| \[przetwarzanie\] Naprawiono rysowanie przez projektant modeli linii do niewłaściwego wyjścia podczas łączenia zielonych ramek wyjściowych | Nie zgłoszono | [Zmiana 5ae9807](https://github.com/qgis/QGIS/commit/5ae9807303e909a504288d97a2efc4cc04a62670) | [Zmiana 528a45d](https://github.com/qgis/QGIS/commit/528a45d7453b7cbeb44450d5c81de80c8dd66611) |
| \[przetwarzanie\] Naprawiono obsługę geometrii wieloczęściowych w algorytmie „Punkty wzdłuż geometrii” | [#34022](https://github.com/qgis/QGIS/issues/34022) | [Zmiana 3fb18a2](https://github.com/qgis/QGIS/commit/3fb18a2260cbc432e892a4dacbae0092a775ec9d) | [Zmiana ac3b446](https://github.com/qgis/QGIS/commit/ac3b446aead90d5ea5cab101807859e5ce6f1b44) |
| \[przetwarzanie\] Naprawiono błąd polegający na nieakceptowaniu wartości QStringList jako prawidłowych wartości parametrów wyboru wielu pól | Nie zgłoszono | [Zmiana abcb8d2](https://github.com/qgis/QGIS/commit/abcb8d20c66b3c235802b10e68d6abc34736e2c5) | [Zmiana d421313](https://github.com/qgis/QGIS/commit/d421313f05fd0e5a6974568eccd36c4213f41f8f) |
| \[przetwarzanie\] Naprawiono odrzucanie niektórych nazw pól w Projektancie modeli dla parametrów przyjmujących pojedyncze pole | Nie zgłoszono | [Zmiana 9bcd980](https://github.com/qgis/QGIS/commit/9bcd98094c015265e7e94c55f248248e56c24e51) | Nie dotyczy - tylko 3.12 |
| Naprawiono awarię w obsłudze informacji o obiektach na serwerze | Nie zgłoszono | [Zmiana b3f37fde](https://github.com/qgis/QGIS/commit/b3f37fde9bc4785aebca29e6553d6c1de715f523) | Przesłano |
| Naprawiono przepełnienie przy przypisywaniu maksymalnej wartości typu double do typu float oraz nieprawidłową wartość minimalną | Nie zgłoszono | [Zmiana 2b15e255](https://github.com/qgis/QGIS/commit/2b15e255eaf63f1d45b8e963fca7f9f9e4bf8d40) | Nie dotyczy - tylko 3.12 |
| Naprawiono awarię w QgsGeometryDuplicateCheck spowodowaną użyciem pamięci na stercie po jej zwolnieniu | Nie zgłoszono | [Zmiana 195576e](https://github.com/qgis/QGIS/commit/195576e57f0aff064e962ce16b37533ab4924dce) | [Zmiana dc647bc](https://github.com/qgis/QGIS/commit/dc647bc56fb37207a75d55638926e7a2db75a8be) |
| Naprawiono błąd powodujący awarię podczas niszczenia obiektu QgsPointLocator, gdy obiekt jest niszczony w trakcie indeksowania w tle | Nie zgłoszono | [Zatwierdzenie 08adb23](https://github.com/qgis/QGIS/commit/08adb23a7ec284a2f84ecf7ac469fbe9004ab57e) | Nie dotyczy - tylko 3.12 |
| Naprawiono błędy powodujące awarie podczas odczytu niektórych plików rastrowych po przepróbkowaniu | [#33711](https://github.com/qgis/QGIS/issues/33711) | [Zatwierdzenie b2c5a45](https://github.com/qgis/QGIS/commit/b2c5a456fa4e9613ac33b8aaaed774ad3b7293a1) | [Zatwierdzenie 388277e](https://github.com/qgis/QGIS/commit/388277e642d99b93bd7f25197d6418b5dfb888bd) |
| Naprawiono błąd dostępu do zwolnionej pamięci w symbolu punktowym 3D | Nie zgłoszono | [Zatwierdzenie df7979c](https://github.com/qgis/QGIS/commit/df7979cf94c43352cd10db97c16075b8816ec6c4) | [Zatwierdzenie 7204de2](https://github.com/qgis/QGIS/commit/7204de27f3305146fbd6f8e32355c365030afc31) |
| Usunięto wycieki pamięci w warstwie symbolu generatora geometrii | Nie zgłoszono | [Zatwierdzenie 1610fb8](https://github.com/qgis/QGIS/commit/1610fb8766a13351bb303ee3bfd6301dbdc6648b) | [Zatwierdzenie 3944db4](https://github.com/qgis/QGIS/commit/3944db47dda6b08ea4b22f61c5e72d97597362b1) |
| Naprawiono awarię podczas renderowania w kompilacjach z PROJ 6 | [#33902](https://github.com/qgis/QGIS/issues/33902) | [Zmiana 8a71091](https://github.com/qgis/QGIS/commit/8a7109163a9362af2a5e0187cf2b57fc0219fe59) | [Zmiana f41076d](https://github.com/qgis/QGIS/commit/f41076d45f5f259c50e3ead2cac4d664be11bbfb) |
| Nie próbuj etykietować pustych geometrii | [#33931](https://github.com/qgis/QGIS/issues/33931) | [Zmiana 1144974](https://github.com/qgis/QGIS/commit/11449743788f3fd346c01c46cff01bcf3f84edf0) | Nie dotyczy - tylko 3.12 |
| Naprawiono awarie przy próbie eksportu warstw rastrowych po zmianie układu współrzędnych | [#33801](https://github.com/qgis/QGIS/issues/33801) | [Zmiana bbd055c](https://github.com/qgis/QGIS/commit/bbd055ca13a3d6ee150251222d73e3b9e76d94c5) | [Zmiana 2fff8e1](https://github.com/qgis/QGIS/commit/2fff8e1205daffafa257b9312cc2c005b5e3017e) |
| Naprawiono problemy z kodowaniem plików Shapefile | [#21264](https://github.com/qgis/QGIS/issues/21264) | Przesłano | Odłożono do wersji 3.10.4 |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
