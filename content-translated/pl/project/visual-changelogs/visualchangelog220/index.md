---
HasBanner: false
draft: false
releaseDate: '2014-02-22'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 2.2
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 2.2{#changelog22 }
Data wydania: 2014-02-22

Dziennik zmian kolejnego wydania QGIS 2.2.0. W tym wydaniu położyliśmy szczególny nacisk na dopracowanie i wydajność - dodaliśmy wiele nowych funkcji, drobnych zmian i ulepszeń, aby interfejs użytkownika był bardziej spójny i wyglądał bardziej profesjonalnie (i, mamy nadzieję, był łatwiejszy w obsłudze). Dużo pracy włożono w kompozytor wydruków (służący do tworzenia map gotowych do druku), aby lepiej nadawał się do tworzenia znakomitych opracowań kartograficznych.

Dodawanie nowych funkcji do oprogramowania zawsze wiąże się z możliwością pojawienia się nowych błędów — jeśli napotkasz problemy z tym wydaniem, zgłoś je [w systemie śledzenia błędów QGIS](http://hub.qgis.org).

Dziękujemy programistom, osobom piszącym dokumentację, testerom i wszystkim osobom, które  w ramach wolontariatu poświęcają swój czas i wysiłek (lub znajdują chętnych do pomocy).

Jako społeczność QGIS mamy nadzieję, że to wydanie przypadnie Ci do gustu! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc ulepszać QGIS, zajrzyj na [qgis.org](https://qgis.org) i włącz się w prace!

Dziękujemy również naszym oficjalnym sponsorom za nieocenione wsparcie finansowe, które przekazują na rzecz rozwoju projektu:
- ZŁOTY Sponsor: [Asia Air Survey, Japonia](http://www.asiaairsurvey.com/)
- SREBRNY Sponsor: [G.A.I.A. mbH, Niemcy](http://www.gaia-mbh.de/)
- SREBRNY sponsor: [Kraj związkowy Vorarlberg, Austria](http://www.vorarlberg.at/)
- BRĄZOWY sponsor: [www.molitec.it, Włochy](http://www.molitec.it/)
- BRĄZOWY sponsor: [www.argusoft.de, Niemcy](http://www.argusoft.de)

Aktualny wykaz darczyńców, którzy wsparli projekt dużymi i małymi kwotami, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sponsorship.html#list-of-donors).

Jeśli chcesz przekazać darowiznę lub sponsorować nasz projekt, odwiedź [naszą stronę poświęconą sponsoringowi](https://qgis.org/en/site/about/sponsorship.html#sponsorship), aby poznać szczegóły. QGIS jest wolnym oprogramowaniem i nie masz obowiązku wspierać go finansowo. Sponsorowanie QGIS pomaga nam finansować spotkania programistów odbywające się co sześć miesięcy, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów.

{{<table-of-contents >}}
## Opcje projektu i programu
### Funkcja: Obsługa pomiarów w milach morskich
Żeglarze, możecie teraz mierzyć odległości w milach morskich. Aby włączyć tę możliwość, użyjcie panelu ustawień `Settings -> Options -> Map Tools`.

![obraz1](images/entries/e1115ca7d43ec24fceaee93f976848583148724f.webp)
## Źródła danych
### Funkcja: Obsługa relacji jeden do wielu
To wydanie umożliwia definiowanie relacji 1:n. Relacje definiuje się w oknie dialogowym właściwości projektu. Po zdefiniowaniu relacji dla warstwy nowy element interfejsu użytkownika w widoku formularza (np. podczas identyfikowania obiektu i otwierania jego formularza) wyświetli listę powiązanych obiektów. Daje to duże możliwości przedstawiania np. historii przeglądów odcinka rurociągu lub drogi. Więcej o obsłudze relacji dowiesz się [tutaj](http://blog.vitu.ch/10112013-1201/qgis-relations).

![obraz2](images/entries/0e5e0d1b9dfafe9d64dd5b79866877980f03d099.webp)
### Funkcja: Narzędzie eksportu do DXF
Do menu `Project` dodano nowe narzędzie do eksportowania plików DXF

![obraz3](images/entries/452e7692b5b8d2704b4d31067265eb71986d969f.webp)
### Funkcja: Wklej jako nową warstwę wektorową
Częstą czynnością w GIS jest tworzenie zaznaczenia podrzędnego, a następnie nowej warstwy na podstawie tego zaznaczenia. W QGIS można już użyć polecenia `save selection as`, aby zapisać zaznaczenie jako warstwę, a teraz program oferuje także funkcję tworzenia nowej warstwy w pliku lub warstwy tymczasowej z zawartości schowka. Wystarczy zaznaczyć kilka obiektów, skopiować je do schowka, a następnie wybrać `Edit -> Paste features as` i wskazać w podmenu `New vector layer` lub `New memory layer`. Najlepsze w tej nowej funkcji jest to, że jeśli w schowku znajdują się obiekty w formacie Well Known Text (WKT) z innej aplikacji, można je teraz po prostu wkleić do QGIS jako nową warstwę.

![obraz4](images/entries/636db14446809f9e284013113a7b881868591ed3.webp)
### Funkcja: Grafika legendy WMS w drzewie warstw i kompozytorze wydruków
Przed wersją QGIS 2.2 dostawca danych WMS nie mógł wyświetlać legendy na liście warstw w drzewie warstw. Podobnie nie można było wyświetlać legendy w kompozytorze wydruków. QGIS 2.2 rozwiązuje oba te problemy.

Kliknięcie legendy warstwy otworzy ramkę z legendą w pełnej rozdzielczości. Legenda będzie wyświetlać informacje kontekstowe na podstawie bieżącej skali. Legenda WMS będzie widoczna tylko wtedy, gdy serwer WMS obsługuje GetLegendGraphic. Rozdzielczość legendy można zmienić w ustawieniach „Obszar mapy i legenda”.

![obraz5](images/entries/6e7cd4849824a802558c0e029f605145d5c885aa.webp)
## Wektoryzacja
### Funkcja: Narzędzie digitalizacji „Wypełnij pierścień”
To nowe narzędzie służy do wycinania dziur w poligonach i automatycznego wypełniania ich nowymi obiektami. Jeśli podczas kończenia tworzenia obiektu przytrzymasz `Ctrl`, atrybuty zostaną pobrane z obiektu nadrzędnego.

![obraz6](images/entries/a8c671765578b660cb5d33cca51efa66ecdb17a4.webp)
## General
### Funkcja: Zapisywanie ostatnio używanych wyrażeń
Kreator wyrażeń będzie teraz zapamiętywać 20 ostatnio używanych wyrażeń.

![obraz7](images/entries/90a6b4d181fb2dc7699402d17c1f31522c4f3409.webp)
### Funkcja: Wklejanie WKT ze schowka
QGIS może teraz wklejać dane WKT ze schowka i tworzyć na ich podstawie nowy obiekt. Wystarczy skopiować dane WKT i wkleić je do warstwy w trybie edycji. Możesz też utworzyć nową warstwę, wybierając `Edit -> Paste As -> New Memory Layer`
## Wydruki map
### Nowość: Ulepszenia ramki mapy w stylu zebry
Możesz teraz ustawiać kolory ramki `Zebra` elementu mapy w kompozytorze wydruków.

![obraz8](images/entries/682c36e3ac96b491e2e0a99a7ff9d94b9e0dc4e5.webp)
### Nowość: Obsługa obrotu elementów
W kompozytorze wydruków można teraz obracać elementy każdego typu, w tym podziałki, tabele i legendy. Możesz na przykład obrócić etykietę w kompozycji, aby lepiej pasowała do układu strony (jak na ilustracji). Ulepszono również zmianę rozmiaru obróconych elementów.

![obraz9](images/entries/700e0999552bc2e2bb2cef86ed14240b05f1da4e.webp)
### Nowość: Dodanie skali w kompozytorze wydruków i ulepszenia linijek
Ulepszono wygląd linijek, dostosowując sposób skalowania, dodając drobniejsze podziałki i obracając tekst na pionowych linijkach. Dodano także nową funkcję kompozytora do ukrywania i wyświetlania linijek. Nowe narzędzie `Zoom to 100%` na pasku narzędzi pozwala szybko ustawić skalę strony na 100%. W oknie kompozytora można teraz szybko zmieniać skalę strony za pomocą nowej listy rozwijanej skali na pasku stanu. Dodano również wskaźnik pokazujący dokładną pozycję kursora w pikselach. Przyciski `Close` i `Help` usunięto z dolnej części okna kompozytora, aby zapewnić jak najwięcej miejsca na pracę z kompozycjami.

![obraz10](images/entries/8b148acf4ef24204b42f14ee7cec43d57c87911a.webp)
### Nowość: Generowanie pliku georeferencji
W kompozytorze wydruków możesz teraz tworzyć mapy z georeferencją! Wystarczy upewnić się, że w `Composition tab` wybrano właściwy element mapy, a następnie wyeksportować mapę do pliku PNG. Zostanie zapisany towarzyszący plik georeferencji, który pozwoli wczytać wyeksportowaną kompozycję do QGIS jako warstwę rastrową.

![obraz11](images/entries/d5887511afbe8379f9e240c3763f6b68766cac88.webp)
### Funkcja: Praca z wieloma elementami
Dodano możliwość jednoczesnego przesuwania i zmiany rozmiaru wielu elementów. Możesz teraz przytrzymać Shift podczas zmiany rozmiaru, aby zachować proporcje elementu, lub Ctrl, aby zmieniać rozmiar względem jego środka. Skróty klawiszowe działają także podczas przesuwania elementów: przytrzymanie Shift ogranicza ruch do poziomu lub pionu, a przytrzymanie Ctrl tymczasowo wyłącza przyciąganie elementów. Możesz również przytrzymać Shift podczas naciskania klawisza strzałki, aby przesunąć wszystkie zaznaczone elementy o większą odległość.
### Funkcja: Ulepszenia atlasu
Możesz teraz przeglądać poszczególne strony atlasu map, który zostanie wygenerowany w kompozytorze wydruków. W trybie podglądu atlasu możesz wygenerować bieżącą stronę bez generowania całego atlasu. Podczas podglądu strony atlasu możesz też dostosować zasięg lub skalę mapy dla każdego obiektu. Ustawienia mapy atlasu przeniesiono z panelu atlasu do panelu właściwości mapy, dzięki czemu generowanie atlasu może teraz sterować więcej niż jedną mapą. Dostępna jest nowa opcja automatycznego centrowania mapy podglądu, przydatna przy tworzeniu map opartych na atlasie. Dostępnych jest teraz więcej informacji kontekstowych, dzięki którym możesz dostosować symbolizację w zależności od tego, czy dany obiekt jest bieżącym obiektem atlasu. Więcej informacji znajdziesz w [tym artykule](http://nathanw.net/2013/12/02/waiting-for-qgis-22-highlighting-current-atlas-feature/).

![obraz12](images/entries/fe668e5f257efec81db855a91fc7d6febc221261.webp)
### Funkcja: Ulepszone zaznaczanie elementów
Możesz teraz zaznaczyć więcej niż jeden element, klikając i przeciągając ramkę zaznaczenia. Dostępne są też skróty do dodawania do zaznaczenia (przytrzymanie Shift podczas przeciągania), odejmowania od zaznaczenia (przytrzymanie Ctrl podczas przeciągania) i przełączania na tryb zaznaczania „wewnątrz” (przytrzymanie Alt podczas przeciągania). Kliknięcie już zaznaczonego elementu z przytrzymanym Shift usunie go z zaznaczenia. Dostępne są także skróty i pozycje menu do zaznaczania wszystkich elementów, czyszczenia zaznaczenia i odwracania zaznaczenia. Można teraz również zaznaczać elementy ukryte pod innymi elementami, klikając element z przytrzymanym Ctrl lub korzystając z polecenia „Zaznacz następny element powyżej/poniżej” w nowym menu Edycja kompozytora wydruków.
### Funkcja: Lepsza nawigacja w kompozycjach
QGIS 2.2 zawiera wiele ulepszeń ułatwiających nawigację w kompozycjach. Możesz teraz przybliżać lub oddalać widok kompozycji za pomocą rolki myszy. Dodano osobne narzędzie przesuwania, które umożliwia przeciąganie widoku kompozycji. Możesz też natychmiast przełączyć się na tryb przesuwania, przytrzymując spację lub rolkę myszy. Dostępne jest także nowe narzędzie powiększania, które pozwala precyzyjnie przybliżyć wybrany obszar kompozycji. Możesz również w dowolnej chwili przełączyć się na tryb powiększania, przytrzymując Ctrl i spację oraz rysując w kompozycji obszar do powiększenia.
### Funkcja: Ulepszone nadawanie stylu stronom i kształtom
Możesz teraz określać styl tła kompozycji, korzystając z pełnego zakresu ustawień symbolizacji QGIS. Możliwy jest teraz eksport kompozycji z przezroczystym (lub półprzezroczystym) tłem. Elementom w postaci kształtów (prostokątom, trójkątom i elipsom) można również nadawać styl za pomocą tych samych ustawień co poligonowym warstwom mapy. Możesz nawet nadawać styl tłu strony lub kształtom za pomocą ustawień definiowanych danymi bieżącego obiektu atlasu! Dostępna jest także nowa opcja zaokrąglania narożników prostokątów.
## QGIS Server
### Nowość: Dodano obsługę WCS w QGIS Server
QGIS Server obsługuje już standardy: Web Map Service (WMS w wersjach 1.3.0 i 1.1.1), Web Feature Service (WFS w wersji 1.0.0) oraz Web Feature Service with Transaction (WFS-T). W nowym wydaniu QGIS możesz teraz udostępniać warstwy rastrowe przy użyciu standardu Web Coverage Service (WCS w wersji 1.0.0)).

![obraz13](images/entries/b93abbe00e7a32ffb06144ac839619ab50521e5c.webp)
## Styl
### Nowość: Obsługa wypełnienia gradientowego
Nowa funkcja wypełnienia gradientowego pozwala tworzyć jeszcze lepsze mapy niż dotychczas. Funkcja ta oferuje liczne ustawienia, które dają dużą swobodę w stosowaniu gradientów do obiektów. Obejmują one:
- Wypełnienia oparte na dwóch kolorach lub na rampie kolorów
- Początek gradientów określany względem widoku mapy lub obiektu
- Gradienty rozpoczynające się w centroidzie obiektu
- Gradienty stożkowe, liniowe i radialne
- Ustawienia zależne od danych (wykorzystujące wyrażenie lub kolumnę tabeli) dla wszystkich właściwości gradientu.

Więcej o korzystaniu z wypełnień gradientowych przeczytasz [tutaj](http://nyalldawson.net/2014/01/waiting-for-qgis-2-2-gradient-fills/).

![obraz14](images/entries/7c4cb6c7ce981ca88b27cd2ae55bc4e503a1234f.webp)
### Funkcja: Obsługa etykiet dla rastrów z paletą kolorów
Rastrom korzystającym ze stałej palety kolorów (typowej np. dla map pokrycia terenu) można teraz przypisywać etykiety kategorii, które będą wyświetlane w legendzie mapy i w legendzie w kompozytorze wydruków.

![obraz15](images/entries/232d60f2aa3accb19eb4da3a08b75ad4c15d068a.webp)
### Funkcja: Możliwość odwracania palet kolorów
W oknach dialogowych symbolizacji dotyczących palet kolorów dodano nową opcję umożliwiającą odwrócenie palety kolorów podczas jej tworzenia.

![obraz16](images/entries/3b1e65705f751bb468cc6495267633d613edbe34.webp)
### Funkcja: Kopiowanie i wklejanie w module renderującym opartym na regułach
W module renderującym opartym na regułach możesz teraz kliknąć regułę prawym przyciskiem myszy, a następnie skopiować ją i wkleić jako nową regułę.

![obraz17](images/entries/8e69ef57ed6ae838e813d798312d7d1e39913749.webp)
### Funkcja: Generalizacja obiektów w locie
QGIS 2.2 wprowadza obsługę generalizacji obiektów w locie. Może to skrócić czas renderowania podczas rysowania wielu złożonych obiektów w małych skalach. Funkcję tę można włączyć lub wyłączyć w ustawieniach warstwy. Dostępne jest też nowe ustawienie globalne, które domyślnie włącza generalizację dla nowo dodawanych warstw. **Uwaga:** Generalizacja obiektów może w niektórych przypadkach powodować artefakty w renderowanym obrazie. Mogą to być skrawki między poligonami oraz niedokładności renderowania przy użyciu warstw symbolu z przesunięciem.

![obraz18](images/entries/baa801841f58883d93d0ea6ecb5363da963e4ee2.webp)
### Funkcja: Możliwość ustawiania punktów zaczepienia dla warstw znaczników
Definiując symbolizację z użyciem warstw znaczników (np. warstwy punktowej symbolizowanej znacznikami SVG), możesz teraz określić, która część obrazu ma odpowiadać \'punktowi zaczepienia\'. Możesz na przykład wskazać, że lewy dolny narożnik obrazu ma pokrywać się z położeniem obiektu. Możesz też użyć `data defined properties`, aby ta właściwość była ustawiana podczas renderowania na podstawie atrybutu w tabeli danych tej warstwy (lub dowolnego wyrażenia).

![obraz19](images/entries/ecac63dad2e0da0702b2fe5bc361d68f0c0c6a0f.webp)
### Funkcja: Mapy tematyczne oparte na wyrażeniach
Mapy tematyczne z symbolami sklasyfikowanymi i stopniowanymi można teraz tworzyć na podstawie wyniku wyrażenia. W oknie dialogowym właściwości warstw wektorowych narzędzie wyboru atrybutu zostało rozszerzone o kreator wyrażeń. Nie musisz więc już zapisywać atrybutu klasyfikacji w nowej kolumnie tabeli atrybutów, jeśli chcesz, aby był on połączeniem wielu pól lub pewnego rodzaju formułą.

![obraz20](images/entries/cc5cad88da77d1868e394a115606f4b1e6ee8c29.webp)
### Funkcja: Obsługa wyrażeń określających rozmiar i atrybuty diagramów symbolowych
Korzystając z możliwości tworzenia diagramów w QGIS, możesz teraz używać wyrażeń do określania rozmiaru i atrybutów. Więcej informacji znajdziesz w propozycji zmian [Propozycja zmian 1039](https://github.com/qgis/QGIS/pull/1039)

![obraz21](images/entries/547b5058efeca906c00ee65ee2504f2669ff52f9.webp)
### Funkcja: Reguła ELSE w mechanizmie renderującym opartym na regułach
Mechanizm renderujący oparty na regułach obsługuje teraz regułę ELSE, która zostanie wykonana, jeśli żadna z pozostałych reguł na danym poziomie nie zostanie dopasowana. Reguły ELSE można zagnieżdżać tak jak wszystkie inne reguły.

Przykład może wyglądać tak:

| `type = 'water' (style grey)` | `ELSE (style red)`

![obraz22](images/entries/4c38bdd63e64274d22e6a57a6541920ed47bc4be.webp)
### Funkcja: Obsługa wewnętrznego obrysu poligonów
Dodano możliwość ograniczenia obrysu poligonu do jego wnętrza (tak aby nie wychodził na sąsiedni poligon).

Więcej informacji o tej funkcji znajdziesz w [drugiej części tego artykułu](http://nyalldawson.net/2014/01/qgis-two-neat-features-in-2-2/).

![obraz23](images/entries/81597f0bc2b848fe39e078a2684c57d44fbda79d.webp)
## Interfejs użytkownika
### Funkcja: Ulepszone okna dialogowe właściwości
We wszystkich oknach dialogowych właściwości zaktualizowaliśmy główne menu właściwości, nadając im bardziej elegancki wygląd dzięki paskowi bocznemu o odwróconej kolorystyce. To zmiana czysto kosmetyczna, ale powinna ułatwić rozpoznanie bieżącego kontekstu w oknie dialogowym.

![obraz24](images/entries/9d817847f89a3ea7836f86ddff3317040543a78f.webp)
### Funkcja: Ulepszenia okna dialogowego wyrażeń
Wprowadziliśmy kilka drobnych zmian w oknie dialogowym wyrażeń - zaawansowani użytkownicy mogą teraz ukrywać przyciski operatorów. Dodaliśmy też separatory między listą funkcji a obszarem pomocy dotyczącej funkcji oraz między obszarem wyrażenia a listą funkcji. Szczegóły znajdziesz w [pierwotnym pull requeście](https://github.com/qgis/QGIS/pull/1073).

![obraz25](images/entries/150ae30a6d905e008131c28e4befe862f1bf8ed6.webp)
### Funkcja: Nowe skróty klawiszowe
Zaktualizowaliśmy skróty klawiszowe w QGIS, aby usprawnić wykonywanie powtarzalnych zadań.
- `ctrl-d` - Usuń zaznaczone warstwy z drzewa warstw
- `>` - Zaznacz następny wierzchołek podczas korzystania z narzędzia węzłów
- `<` - Zaznacz poprzedni wierzchołek podczas korzystania z narzędzia węzłów
- `Delete` lub `Backspace` - usuń zaznaczone obiekty (możesz cofnąć te działania) lub węzeł podczas korzystania z narzędzia węzłów.
- `F5` aktualizuje widok mapy (zamiast ctrl-r)

Więcej szczegółów znajdziesz także w [zgłoszeniu 9094](http://hub.qgis.org/issues/9094) i [propozycji zmian 1010](https://github.com/qgis/QGIS/pull/1010).

![obraz26](images/entries/e8766bfccf2da60b09acde28f5d766eb3d76cec9.webp)

{{<content-end >}}
