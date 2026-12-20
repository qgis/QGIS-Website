---
HasBanner: false
draft: false
releaseDate: '2014-10-31'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 2.6
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 2.6{#changelog26 }
Data wydania: 2014-10-31

Dziennik zmian kolejnego wydania QGIS 2.6.0. Dodaliśmy wiele nowych funkcji, poprawek i ulepszeń, aby najpopularniejszy wolny desktopowy system GIS miał jeszcze więcej możliwości i był jeszcze bardziej użyteczny.

Dodawanie nowych funkcji do oprogramowania zawsze wiąże się z możliwością pojawienia się nowych błędów — jeśli napotkasz problemy z tym wydaniem, zgłoś je [w systemie śledzenia błędów QGIS](http://hub.qgis.org).

Dziękujemy programistom, osobom piszącym dokumentację, testerom i wszystkim osobom, które  w ramach wolontariatu poświęcają swój czas i wysiłek (lub znajdują chętnych do pomocy).

Jako społeczność QGIS mamy nadzieję, że to wydanie przypadnie Ci do gustu! Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc ulepszać QGIS, zajrzyj na [qgis.org](https://qgis.org) i włącz się w prace!

Dziękujemy również naszym oficjalnym sponsorom za nieocenione wsparcie finansowe, które przekazują na rzecz rozwoju projektu:
- **ZŁOTY Sponsor: Asia Air Survey, Japonia** <http://www.asiaairsurvey.com/>
- SREBRNY sponsor: [Sourcepole AG, Szwajcaria](http://www.sourcepole.com/)
- SREBRNY sponsor: [Kraj związkowy Vorarlberg, Austria](http://www.vorarlberg.at/)
- BRĄZOWY sponsor: [Lutra Consulting, Wielka Brytania](http://www.lutraconsulting.co.uk/)
- BRĄZOWY sponsor: [www.molitec.it, Włochy](http://www.molitec.it/)
- BRĄZOWY sponsor: [www.argusoft.de, Niemcy](http://www.argusoft.de)
- BRĄZOWY sponsor: [www.openrunner.com, Francja](http://www.openrunner.com)
- BRĄZOWY Sponsor: [GKG Kassel,(Dr.-Ing. Claas Leiner), Niemcy](http://www.eschenlaub.de/)

Aktualną listę darczyńców, którzy wsparli projekt większymi i mniejszymi kwotami, można znaleźć na naszej [liście darczyńców](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Jeśli chcesz zostać oficjalnym sponsorem projektu, odwiedź [naszą stronę poświęconą sponsoringowi](https://qgis.org/en/site/about/sponsorship.html#sponsorship), aby poznać szczegóły. Sponsorowanie QGIS pomaga nam finansować odbywające się co pół roku spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów.

Jeśli lubisz korzystać z QGIS, rozważ wsparcie projektu — [finansowo](https://qgis.org/en/site/getinvolved/donations.html) lub poświęcając [swój czas i umiejętności](https://qgis.org/en/site/getinvolved/index.html)! Na koniec chcielibyśmy również zachęcić Cię do wsparcia finansowego [specjalnej kampanii](http://blog.vitu.ch/10102014-1046/crowdfunding-initiative-automated-testing) jednego z naszych programistów QGIS, której celem jest stworzenie działającego zestawu testów dla QGIS, abyśmy mogli usprawnić nasz proces zapewniania jakości i dostarczać Ci jak najlepsze wydania.

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za jego używanie  - w rzeczywistości chcemy zachęcić ludzi aby go używano wszędzie,  niezależnie od statusu finansowego i społecznego - wierzymy, że wyposażanie ludzi w narzędzia do podejmowania decyzji przestrzennych doprowadzi do ulepszenia społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## General
### Funkcja: Nazwa pliku projektu we właściwościach
Teraz w oknie dialogowym właściwości projektu możesz zobaczyć pełną ścieżkę do pliku projektu QGIS.

![](images/entries/8662dc4a69298f603dd9038d1199ab16fd25f786.webp)
### Funkcja: Usuwanie ostatniego punktu podczas pomiaru klawiszami Del/Backspace
Teraz podczas pomiaru powierzchni i odległości możesz usuwać niepotrzebne wierzchołki z linii pomiarowej za pomocą klawiszy Delete lub Backspace.

![](images/entries/ed471908937cb068e2f004e7b3311f2bdf307042.webp)
### Funkcja: Wybieranie powiązanego obiektu na mapie z poziomu widżetu odwołania do relacji
### Funkcja: Widżety edycji
Wprowadziliśmy szereg ulepszeń w widżetach edycji:
- nowy widżet edycji daty i czasu umożliwiający ustawianie wartości NULL dla dat
- pole tekstowe filtrowania
- Prawidłowa obsługa wartości NULL w widżetach edycji
- Widżet zdjęć zachowuje wartość NULL
- Widżet stron internetowych zachowuje wartość NULL
- Tabela atrybutów rozróżnia 0 i NULL
- Dodano obsługę przyrostków w widżecie zakresu

![](images/entries/78fd27b2cf736f37bdf97694a5018f29c609c6cb.webp)
### Funkcja: Możliwość użycia tylko podzbioru pól ze złączonej warstwy
Możesz teraz użyć tylko podzbioru powiązanych pól podczas tworzenia złączenia wektorowego.

![](images/entries/14023cf2ee768960d9c4a43da6e2a1624d10b3c3.webp)
### Funkcja: Pole oparte na wyrażeniu (pola wirtualne)
Czasem potrzebujesz atrybutu, który jest obliczany i zawsze pozostaje \'świeży\' - odzwierciedla bieżący stan właściwości obiektu. Teraz możesz dodawać do tabeli pola wirtualne oparte na wyrażeniu.

![](images/entries/5fe53ad54b8d0cf8b7a22b90e733a421bb929506.webp)
### Funkcja: Akcje mogą teraz mieć przypisaną ikonę
Tworząc własną akcję dla warstwy wektorowej, możesz teraz także określić ikonę, która będzie używana dla tej akcji.

![](images/entries/e7bd5b306e3a72cc111a81f86a053b42679aa2f8.webp)
### Funkcja: Dodatkowe typy i ustawienia wyrażeń
- Umożliwiono używanie `+` do łączenia ciągów znaków.
- Nowe słowo kluczowe: `attribute( feature, attribute_name )` - pobiera wskazany atrybut obiektu.
- Nowe słowo kluczowe: `$currentfeature` - zwraca bieżący obiekt.
- Nowe słowo kluczowe: `$atlasfeature` - zwraca obiekt atlasu.
- Nowe słowo kluczowe: `getFeature` - pobiera pasujący obiekt z warstwy.

![](images/entries/e2e079bec87be65ccc97055251fc2544be91aaab.webp)
### Funkcja: Możliwość włączania i wyłączania klas w renderowaniu stopniowym i skategoryzowanym
Możesz teraz wyłączać wybrane klasy w renderowaniu stopniowym i skategoryzowanym bez ich usuwania.

![](images/entries/84d11c6d978775d92f6a1902092795735d1f32b3.webp)
### Funkcja: Usprawnienia legendy
Zakończono drugi etap przebudowy legendy / drzewa warstw. Obejmuje on:
- Uporządkowanie API (dla programistów)
- Grupy widoczności warstw mapy w drzewie warstw. Nowy przycisk na pasku narzędzi pozwala szybko przełączać się między grupami warstw, które mają być widoczne.
- Możliwość zarządzania grupami warstw z paska narzędzi legendy
- Nowa opcja filtrowania legendy na pasku narzędzi legendy usuwa z niej pozycje odpowiadające klasom, które nie występują w bieżącym zasięgu widoku. To świetne usprawnienie, ponieważ zapewnia, że legenda mapy nie zawiera pozycji odpowiadających elementom, których aktualnie nie ma w widoku mapy. Opcja ta jest dostępna w głównej legendzie mapy, w kompozytorze wydruków oraz dla warstw WMS.
- Legendy mechanizmu renderującego opartego na regułach można teraz wyświetlać w postaci pseudodrzewa

![](images/entries/363048a7d08ac76d35463abbef514c65031922e7.webp)
## Źródła danych
### Funkcja: Usprawnienia eksportu do DXF
- widok drzewa i wybór atrybutu do przypisania warstwy w oknie dialogowym
- obsługa wypełniania poligonów/HATCH
- zapis tekstów jako MTEXT zamiast TEXT (z uwzględnieniem czcionki, pochylenia i grubości)
- obsługa kolorów RGB, gdy nie ma dokładnego dopasowania koloru
- użycie formatu AutoCAD 2000 DXF (R15) zamiast R12
- usunięcie metod testowych R18

![](images/entries/4f615505e3fd6ec0b619278e42ecc5a3e79ac827.webp)
## Wydruki map
### Nowość: Kontrola nad ukrywaniem elementów kompozytora wydruków na wydrukach i przy eksporcie
Dodaliśmy pole wyboru i przycisk definiowania na podstawie danych, które pozwalają kontrolować, czy element jest pomijany przy eksporcie i drukowaniu z kompozytora. Niezaznaczony element będzie widoczny tylko podczas projektowania kompozycji.

![](images/entries/f334447d13ee49a6c4c5cb4322e3f12824643416.webp)
### Funkcja: Kontrola drukowania stron z pustymi ramkami w kompozytorze wydruków
W przypadku ramek tabel lub HTML pole wyboru określa teraz, czy strona zawierająca ramkę ma być eksportowana, gdy ramka jest pusta.

![](images/entries/1500ba6abdf5b314c760ebfc63e460731dcc5110.webp)
### Funkcja: Panel drzewa elementów
Panel drzewa elementów w kompozytorze wydruków umożliwia zaznaczanie elementów, ich ukrywanie i pokazywanie, blokowanie i odblokowywanie oraz edycję ID elementu dwukrotnym kliknięciem. Możesz także zmieniać kolejność elementów metodą „przeciągnij i upuść”.

![](images/entries/52b70bdf87d21a13c00798458bab6347dddd7910.webp)
### Funkcja: Większa kontrola nad wyglądem strzałek i linii w kompozytorze wydruków
- Styl linii można ustawić w oknie dialogowym stylu symbolu linii
- Użytkownik może określić kolory wypełnienia i obrysu grotu strzałki
- Użytkownik może określić szerokość obrysu grotu strzałki

![](images/entries/49757b3cc09839edb8af38f1cb1317458f279110.webp)
### Funkcja: Sterowanie elementami kompozytora wydruków na podstawie danych
Wieloma właściwościami elementów kompozytora wydruków można teraz sterować za pomocą powiązań z danymi. Należą do nich:
- Przezroczystość i tryb mieszania.
- Obrót elementu.
- Skala, zasięg i obrót mapy.
- Margines wokół obiektu atlasu.
- Rozmiar i położenie elementu.
- Rozmiar i orientacja strony oraz liczba stron.

![](images/entries/9f321489cd9c90eb4d66e577680fc5467756e58e.webp)
### Nowość: Obrazy w kompozytorze wydruków można wskazywać za pomocą zdalnych adresów URL
Elementy obrazu w kompozytorze wydruków obsługują teraz zdalne adresy URL jako źródło obrazu. Źródło to można również definiować na podstawie danych.

![](images/entries/05cd7008c231df3b3af874753b840669a605cb0f.webp)
### Nowość: Ulepszenia tabel w kompozytorze wydruków
- Można teraz ustawiać kolory czcionek nagłówka i zawartości tabeli.
- Tabele można teraz dzielić na wiele ramek, co pozwala rozmieścić ich zawartość w kolumnach lub na różnych stronach.
- Dodano opcję wyświetlania nagłówków w pierwszej ramce, we wszystkich ramkach lub w żadnej.
- Umożliwiono ręczne ustawianie szerokości kolumn.
- Nowe ustawienia źródła tabeli, w tym bieżący obiekt atlasu i obiekty potomne z relacji.
- Wybór zachowania dla pustych tabel, w tym ukrywanie całej tabeli, wyświetlanie pustych komórek lub określonego komunikatu w treści tabeli.
- Dodano pole wyboru pozwalające filtrować obiekty w tabeli tak, aby pozostały tylko te, które przecinają się z bieżącym obiektem atlasu.
- Dodano pole wyboru umożliwiające usuwanie powtarzających się wierszy z tabeli.

Należy pamiętać, że tabele w istniejących projektach nie są automatycznie aktualizowane do nowego formatu tabel obsługującego te funkcje. Aby pojawiły się nowe ustawienia, trzeba ponownie dodać tabele do kompozycji.

![](images/entries/9ccb75b2110daf0c95a3fba31ac18144c1345f0e.webp)
### Funkcja: Ulepszenia kompozytora wydruków
W QGIS 2.6 wprowadzono szereg ulepszeń w kompozytorze wydruków (służącym do przygotowywania kompozycji map do druku).
- Można teraz zmieniać drugi kolor wypełnienia podziałek
- Przytrzymanie klawisza Shift podczas rysowania linii/strzałek ogranicza rysowanie do kierunków poziomego, pionowego lub pod kątem 45 stopni
- Przytrzymanie klawisza Shift podczas rysowania innych nowych elementów ogranicza ich kształt do kwadratu, a przytrzymanie klawisza Alt powoduje rysowanie elementu od środka
- Kliknięcie prawym przyciskiem myszy nie blokuje już ani nie odblokowuje elementów — służy do tego teraz nowy panel elementów. Zablokowanych elementów nie można już zaznaczać w obszarze kompozytora wydruków, co pozwala pracować z elementami znajdującymi się pod nimi.
- Przytrzymanie klawisza Alt podczas naciskania klawiszy strzałek powoduje przesuwanie elementów o 1px
- Usunięto destrukcyjną pozycję menu \'Wczytaj z szablonu\', zastępując ją nową, niedestrukcyjną operacją \'Dodaj elementy z szablonu\'

![](images/entries/a7267ed637121bc9be70c5fa0afd2a63f9790bc7.webp)
### Funkcja: Ulepszone przyciąganie elementów
Progi przyciągania ustawia się teraz w pikselach, co pozwala precyzyjniej przesuwać elementy i zmieniać ich rozmiar po powiększeniu kompozycji. Elementy należące do grupy nie są już wykorzystywane do wyznaczania automatycznych linii przyciągania.

![](images/entries/8e43479380c28942345f3d9500dd956bd13f43e8.webp)
### Funkcja: Wiele podglądów dla jednego elementu mapy
Czasami przydaje się możliwość wyświetlenia więcej niż jednej ramki podglądu dla jednej ramki mapy. Na przykład użycie wielu map podglądu może pomóc pokazać położenie mapy w kontekście lokalnym, regionalnym i globalnym. Od wersji QGIS 2.6 można to osiągnąć, przypisując dowolnej liczbie map w kompozycji rolę \'podglądu\'.

![](images/entries/88b55cc5f5e7cfb62486fe3b4867b7133ae66953.webp)
### Funkcja: Ulepszenia elementu HTML
Element HTML w kompozytorze wydruków ma szereg przydatnych nowych ustawień:
- Możliwość ręcznego wprowadzania kodu źródłowego HTML
- Wyrażenia QGIS w kodzie źródłowym HTML mogą być obliczane przed renderowaniem treści HTML
- Adres URL źródła HTML definiowany na podstawie danych
- Możliwość tworzenia arkusza styli użytkownika, który nadpisuje style HTML

![](images/entries/7ed388f0c775b738648b2bd6eb6be0a75fa5816a.webp)
### Funkcja: Ulepszenia siatki mapy w kompozytorze wydruków
- Możesz teraz korzystać z wielu siatek o różnych właściwościach.
- Możesz łączyć siatki o zmienionym odwzorowaniu z siatkami szerokości i długości geograficznej.
- Możesz używać standardowej symbolizacji QGIS dla linii siatki itp.
- Dostępny jest nowy styl siatki: tylko ramka/adnotacje. Po wybraniu tego stylu rysowane są tylko ramka i adnotacje, bez linii siatki ani innych oznaczeń na mapie.
- Dostępne są teraz ustawienia pozwalające określić, po której stronie elementu mapy rysowana jest ramka.
- Dostępne są nowe style kresek podziałki ramki: kreski wewnętrzne, zewnętrzne oraz jednocześnie wewnętrzne i zewnętrzne.
- Udoskonaliliśmy adnotacje siatki, dodając między innymi wiele nowych formatów adnotacji.
- W adnotacjach siatki używane są teraz poprawne typograficznie symbole prim i bis.

![](images/entries/eeb61d7da3d3f95283b1bb47545cbdff9cc334ae.webp)
## Processing
### Funkcja: Internetowy zbiór modeli i skryptów
Modele i skrypty można pobierać z internetowego zbioru i instalować bezpośrednio z interfejsu modułu przetwarzania. Zbiór będzie poszerzany o nowe skrypty i modele dostarczane przez użytkowników modułu przetwarzania.

![](images/entries/23e357ca0e559a33a7872206b306c0b1fbdb4b7d.webp)
### Funkcja: Nowa implementacja Projektanta modeli
Projektant modeli został napisany od nowa i oferuje teraz dodatkowe funkcje, takie jak zagnieżdżanie modeli bez ograniczenia głębokości. Modele są teraz zapisywane jako pliki JSON. Zachowano zgodność wsteczną, więc nadal można używać wszystkich modeli. Można też teraz przeciągać elementy z wejść i algorytmów i upuszczać je na graf Projektanta modeli.

![](images/entries/72bb8beaf97133424d1e68da67ae6fe79ea6faf6.webp)
## Programowalność
### Funkcja: Zmiany w API widżetów QGIS
Aby ujednolicić nazewnictwo widżetów QGIS, wprowadzono drobne zmiany w API. Zmieniono nazwy niemal wszystkich widżetów edycyjnych, dodając \"Wrapper\" na końcu ich nazw. Dotyczy to w szczególności:
- QgsCheckboxWidget -\> QgsCheckboxWidgetWrapper
- QgsClassificationWidget -\> QgsClassificationWidgetWrapper
- QgsColorWidget -\> QgsColorWidgetWrapper
- QgsEnumerationWidget -\> QgsEnumerationWidgetWrapper
- QgsFilenameWidget -\> QgsFilenameWidgetWrapper
- QgsHiddenWidget -\> QgsHiddenWidgetWrapper
- QgsPhotoWidget -\> QgsPhotoWidgetWrapper
- QgsRangeWidget -\> QgsRangeWidgetWrapper
- QgsTexteditWidget -\> QgsTexteditWrapper
- QgsUniquevalueWidget -\> QgsUniquevalueWidgetWrapper
- QgsUuidWidget -\> QgsUuidWidgetWrapper
- QgsValuemapWidget -\> QgsValuemapWidgetWrapper
- QgsValuerelationWidget -\> QgsValuerelationWidgetWrapper
- QgsWebviewWidget -\> QgsWebviewWidgetWrapper

## QGIS Server
### Funkcja: Ulepszenia wyszukiwania za pomocą żądania GetFeatureInfo
<https://github.com/qgis/QGIS/commit/8888c5f0c0e0ffdf23453a20addf6abaf125845d>
### Funkcja: Dodanie ustawienia dokładności atrybutów geometrii w GetFeatureInfo
## Styl
### Funkcja: Lepszy losowy dobór kolorów
Ulepszyliśmy algorytm losowego doboru kolorów w mechanizmie renderującym według klas, dzięki czemu generowane kolory wyraźniej różnią się od siebie.

![](images/entries/ec29c9d6eb23d01b4dbbae32a6e20fe0b1f48198.webp)
### Funkcja: Ulepszenia interfejsu użytkownika w zakresie symbolizacji
- Tam, gdzie to możliwe, właściwości warstwy symbolu są zachowywane przy zmianie jej typu.
- Dodano przycisk edycji palet kolorów dla wypełnienia gradientem od krawędzi i wypełnienia gradientowego.
- Automatyczna aktualizacja etykiety i granic sąsiednich zakresów.
- Klasy z symbolizacji sklasyfikowanej i stopniowanej są automatycznie przekształcane przy przełączaniu na mechanizm renderujący oparty na regułach.
- Dodano jednostki i liczbę miejsc dziesiętnych do etykiet mechanizmu renderującego z symbolami stopniowanymi.
- Poprawiono szybkość reakcji na zmianę palety kolorów, odwrócenie palety kolorów i zmianę innych ustawień w interfejsie graficznym.
- Zachowanie symbolu przy przełączaniu między prostym, stopniowanym, sklasyfikowanym i innymi mechanizmami renderującymi.
- Poprawiono etykiety trybu obliczeń odchylenia standardowego.

![](images/entries/08305d5131c28c45b400662267ff0d174ef9c8ce.webp)
## Interfejs użytkownika
### Funkcja: Edytor kodu z podświetlaniem składni
Dla edytorów skryptów Pythona, kreatora wyrażeń, okna filtrowania oraz edytorów HTML i CSS w kompozytorze wydruków

![](images/entries/54b470a064d65d6d65aa66a8feece43ba8cbf6c4.webp)
### Funkcja: Palety kolorów
Możesz teraz definiować własne palety kolorów do użytku w QGIS.
- Własna globalna paleta kolorów użytkownika (w oknie dialogowym ustawień).
- Paleta kolorów dla danego projektu (w oknie dialogowym właściwości projektu).
- Kolory są wyświetlane w menu przycisków wyboru koloru oraz w nowym oknie dialogowym próbnika kolorów.
- Możesz importować kolory z pliku palety GPL i eksportować je do niego.

![](images/entries/a156f408d7a87fc930095c8fd68e9fba0fc0a817.webp)
### Funkcja: Nowe okno dialogowe próbnika kolorów
QGIS ma nowe, własne okno dialogowe próbnika kolorów. Oferuje ono:
: - Suwaki odcienia, nasycenia, wartości oraz składowych koloru: czerwonej, zielonej i niebieskiej.
  - Suwak kanału alfa.
  - Możliwość kopiowania/wklejania kodów kolorów HTML (w różnych formatach).
  - Podgląd koloru przed zmianą i po niej, z podglądem kanału alfa.
  - Interaktywny widżet palety kolorów 2D.
  - Widżet koła/trójkąta odcieni.
  - Edytowalne palety kolorów, z możliwością tworzenia nowych palet oraz importowania/eksportowania kolorów do pliku palety GPL.
  - Próbnik kolorów działający na żywo, z możliwością pobierania koloru z obszaru o zadanym promieniu (zależnie od obsługi przez system operacyjny).
  - Obsługa współpracy z innymi aplikacjami przez przeciąganie i upuszczanie kolorów (zależnie od obsługi przez system operacyjny).
  - Możliwość wyłączenia tego okna dialogowego i używania zamiast niego systemowego okna dialogowego próbnika kolorów.

![](images/entries/7189c0fe2d1ff3fdc63c531a02f74b5d32b70bfd.webp)
### Funkcja: Narzędzie zaznaczania pojedynczego obiektu włączone do narzędzia zaznaczania prostokątem
Połączyliśmy narzędzie zaznaczania pojedynczego obiektu z narzędziem zaznaczania prostokątem. Aby zaznaczyć pojedynczy obiekt, wystarczy włączyć narzędzie zaznaczania prostokątem, a następnie kliknąć obiekt jeden raz (zamiast przeciągać prostokąt).

![](images/entries/f8a68fcdfcaa59e6162185acb5c92edb9145c881.webp)
### Funkcja: Działanie opcji dodawania warstwy do obszaru mapy
W wielu oknach dialogowych QGIS, które tworzą nową warstwę, pole wyboru \'Dodaj warstwę do obszaru mapy\' jest teraz domyślnie zaznaczone, dzięki czemu nowa warstwa jest automatycznie dodawana do mapy.

![](images/entries/f36f5912d2422a439d67b1a743fe81588e709dfb.webp)
### Funkcja: Dodanie rozmiarów ikon 48 i 64
Jeśli używasz QGIS na urządzeniach dotykowych (lub po prostu lubisz duże, wyraziste ikony), możesz teraz ustawić rozmiar ikon nawet na 64 x 64 piksele.

![](images/entries/3be3f51da2f54a8395f054f757f9fae1948a6103.webp)
### Funkcja: Nowe przyciski koloru
To prawdopodobnie jedna z najbardziej przydatnych nowych funkcji w QGIS 2.6 — zwłaszcza jeśli dużo zajmujesz się kartografią. Przycisk koloru używany w całym QGIS został wzbogacony o rozwijane menu, próbki kolorów, kolory domyślne itp. Kliknij element rozwijający menu po prawej stronie przycisku koloru, aby zobaczyć szybkie ustawienia. Kliknij przycisk po lewej stronie widżetu koloru, aby otworzyć standardowe okno dialogowe wyboru koloru.

![](images/entries/54c211513bc86d00a5bce01a17476481937e0fbe.webp)
### Funkcja: Menu kontekstowe narzędzia identyfikacji
Podczas korzystania z narzędzia identyfikacji możesz teraz kliknąć prawym przyciskiem myszy w obszarze mapy, aby użyć tego narzędzia w trybie kontekstowym. W wyświetlonym menu możesz określić, które typy obiektów chcesz zidentyfikować (również wszystkie, jeśli chcesz).

![](images/entries/c395c2ce4964826458a721a8a3f89cb7dc2853b5.webp)

{{<content-end >}}
