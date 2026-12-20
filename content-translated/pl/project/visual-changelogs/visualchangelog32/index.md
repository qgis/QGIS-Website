---
HasBanner: false
draft: false
releaseDate: '2018-06-22'
section: projekt
sidebar: true
title: Dziennik zmian QGIS 3.2
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian QGIS 3.2{#changelog32 }
![obraz1](images/projects/8f04d904f903b8bff930e6c968fe46928e6cc012.png)

Data wydania: 2018-06-22

Najlepsze wydanie QGIS w historii! QGIS 3.2 przynosi ogromną listę zmian — najważniejsze z nich spróbujemy tutaj omówić. Jak zawsze przypominamy, że QGIS jest projektem otwartego oprogramowania. Jeśli możesz, rozważ wsparcie naszej pracy poprzez [darowizny]({{< ref "/funding/donate.md" >}}), [członkostwo wspierające]({{< ref "/funding/membership.md" >}}) lub wkład w dokumentację kodu, stronę internetową itd.

**Podziękowania**

Chcielibyśmy podziękować programistom, autorom dokumentacji, testerom i wszystkim licznym osobom, które poświęcają swój czas i wysiłek w ramach wolontariatu (lub finansują pracę innych). W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie Wam do gustu! Jeśli chcesz poświęcić czas, przekazać pieniądze lub w inny sposób zaangażować się w ulepszanie QGIS, zajrzyj na [qgis.org](https://qgis.org) i pomóż nam!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy przekazali na rzecz projektu duże i małe kwoty, znajdziesz na naszej [liście darczyńców]({{< ref "/funding/donate.md" >}}). Jeśli chcesz zostać oficjalnym członkiem wspierającym, odwiedź [naszą stronę członków wspierających]({{< ref "/funding/membership.md" >}}), aby poznać szczegóły. Wsparcie QGIS pomaga nam finansować spotkania programistów odbywające się co pół roku, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów. Pełną listę obecnych członków wspierających zamieszczamy poniżej — serdecznie dziękujemy wszystkim, którzy nas wspierają!

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za jego używanie  - w rzeczywistości chcemy zachęcić ludzi aby go używano wszędzie,  niezależnie od statusu finansowego i społecznego - wierzymy, że wyposażanie ludzi w narzędzia do podejmowania decyzji przestrzennych doprowadzi do ulepszenia społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## Sponsorzy QGIS w wersji 3.2
Szczególne podziękowania dla wszystkich naszych [członków wspierających, sponsorów i darczyńców]({{< ref "/funding/membership.md" >}}) za pomoc, dzięki której to wydanie mogło powstać!
## General
### Funkcja: Nowy format spakowanych plików projektu .qgz jest teraz formatem domyślnym
QGZ dodano jako opcjonalny format w wersji 3.0. Ustawienie go jako formatu domyślnego znacznie ułatwi przejście na kontener umożliwiający osadzanie zasobów takich jak SVG, dane offline w GPKG, palety kolorów, wtyczki czy skrypty.

![obraz29](images/entries/15e0d291ccc9722a61ed5d2611d3ac4c0eef3685.png.400x300_q85_crop.webp)

Tę funkcję opracował [OSLANDIA - Paul Blottiere](https://github.com/pblottiere)
### Funkcja: Filtrowanie wartości pól w Kreatorze zapytań
Podczas tworzenia nowego filtra opartego na wyrażeniu w Kreatorze zapytań możesz teraz filtrować zawartość panelu podglądu wartości pola.

![obraz30](images/entries/731d930d07ca6d35f6bff727ef94a6322fcf21d0.gif.400x300_q85_crop.webp)

Tę funkcję opracował [Salvatore Larosa](https://github.com/slarosa)
### Funkcja: Mapa na PEŁNYM ekranie za pomocą Ctrl-Shift-Tab
Oprócz Ctrl-Tab możesz teraz użyć Ctrl-Shift-Tab, aby wyświetlić mapę i TYLKO mapę, bez pasków narzędzi i przycisków (a w połączeniu z F11 nawet bez paska tytułu okna). Świetnie sprawdza się to przy wyświetlaniu mapy na pełnym ekranie za pomocą projektora lub na dużych ekranach. Nadal możesz zmieniać skalę i przesuwać mapę! (Na podstawie pracy Mathieu Pellerina)

![obraz31](images/entries/e05bfa8d423465a0ec6697fac1d21dfeee177aea.png.400x300_q85_crop.webp)

Tę funkcję opracował Richard Duivenvoorde
## Narzędzia mapy
### Funkcja: Narzędzie upraszczania obiektów na mapie umożliwia teraz także ich wygładzanie
Narzędzie „Uprość obiekty” zmieniło nazwę na \"Uprość/wygładź obiekty\" i obsługuje teraz interaktywne wygładzanie obiektów.

![obraz2](images/entries/eca7851f8710661b929a99722afd28707f5926b3.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Narzędzie identyfikacji z dodatkowymi ustawieniami
Dzięki nowym ulepszeniom użytkownik może teraz identyfikować wiele obiektów za pomocą narzędzi podobnych do narzędzi zaznaczania.

Tę funkcję sfinansowały Rada Hrabstwa Leicestershire i Rada Dystryktu East Hampshire

Tę funkcję opracowali [Martin Dobias i Viktor Sklencar](https://www.lutraconsulting.co.uk)
### Funkcja: Zapisywanie również stanu rozwinięcia/zwinięcia węzłów w motywach mapy
Każdy motyw mapy będzie też zapisywać, które warstwy, grupy i elementy legendy są rozwinięte, dzięki czemu po wybraniu motywu mapy stany rozwinięcia i zwinięcia zostaną zastosowane w drzewie warstw.

![obraz3](images/entries/0cfc7d80448436d67a4b1e92773e66eda5900a57.PNG.400x300_q85_crop.webp)

Tę funkcję sfinansowała [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) w ramach projektu ERIKUS](https://www.arpa.piemonte.it/)

Tę funkcję opracowali [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) i [Faunalia](https://www.faunalia.eu)
### Funkcja: Automatyczny tryb \"Powiększ do zaznaczenia\" dla nowych widoków mapy
Nowy widok mapy można skonfigurować tak, aby automatycznie powiększał do bieżącego zaznaczenia. Można to połączyć z różnymi motywami mapy, jak w tym przykładzie.

![obraz4](images/entries/17848d809ce5a999115619ace229b6f07dba272a.PNG.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [Technology One](https://www.technologyonecorp.com/)

Autorem tej funkcji jest [Nathan Woodrow](https://nathanw.net/)
### Funkcja: Wybór metody uproszczenia w narzędziu upraszczania na mapie
Pozwala to stosować różne techniki upraszczania w interaktywnym narzędziu upraszczania na mapie, w tym algorytm upraszczania \"Visvalingam\", dający bardziej estetyczne wyniki kartograficzne.

![obraz5](images/entries/085ad891fdc2b416a89603a6962544d165f2cef1.PNG.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Dodanie w formularzach powiększania do powiązanego obiektu
Po zaznaczeniu jednego lub więcej rekordów w powiązanej tabeli w podformularzu atrybutów obiektu pojawia się nowy przycisk. Przycisk przybliża mapę do tych obiektów, jeśli mają one geometrie.

![obraz6](images/entries/697d671bf6227445e10f9c899c0740b4225c1e7f.PNG.400x300_q85_crop.webp)

Tę funkcję opracował Jürgen Fischer
### Funkcja: Kartezjańskie pola powierzchni/długości/obwody w wynikach identyfikacji
W QGIS 3.2 wyświetlamy teraz w panelu wyników identyfikacji osobno elipsoidalne i kartezjańskie pola powierzchni, długości i obwody. Widok tych dwóch odrębnych pomiarów pozwala użytkownikom lepiej zrozumieć potencjalne problemy przy obliczaniu pola powierzchni lub odległości wynikające z niewłaściwego wyboru odwzorowania lub elipsoidy.

![obraz7](images/entries/28e185f928be7d08fd2971828a1daed53c224394.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Wyrażenia
### Nowość: Nowe funkcje wyrażeń
- color_grayscale_average()
- color_mix_rgb()
- flip_coordinates()
- wedge_buffer()
- tapered_buffer()
- buffer_by_m()

Nowe zmienne:
- \@project_home
- \@project_author
- \@project_abstract
- \@project_creation_date
- \@project_identifier
- \@project_keywords

Tę funkcję opracowali Mathieu Pellerin, Nyall Dawson
### Nowość: Bardziej pomocny kreator wyrażeń
Kreator wyrażeń ułatwia teraz tworzenie wyrażeń w QGIS!
- Kreator wyświetla teraz opis wartości definiowanych na podstawie danych, w tym zakres wartości oczekiwanych jako wynik wyrażenia
- Kliknięcie nazwy funkcji w bieżącym wyrażeniu z wciśniętym klawiszem Ctrl automatycznie otworzy pomoc dla tej funkcji
- Wyświetla teraz wskaźniki przy częściach wyrażeń zawierających błędy
- Wyświetla pełną listę komunikatów o błędach uzyskanych podczas analizy składniowej wyrażenia

![obraz8](images/entries/a296b411a0950f6bbd9af3c3cffec90b509b6e78.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [Technology One](https://www.technologyonecorp.com/)

Autorem tej funkcji jest [Nathan Woodrow](https://nathanw.net/)
## Interfejs użytkownika
### Funkcja: Panel warstw: wskaźniki dla filtrowanych warstw mapy
Widok drzewa warstw (TOC) w głównym oknie zyskuje obsługę wskaźników wyświetlanych po zastosowaniu filtra do warstwy wektorowej. Dzięki temu użytkownicy mogą łatwiej rozpoznać, że oglądają podzbiór wszystkich danych. Kliknięcie ikony wskaźnika otwiera Kreator zapytań.

Wprowadza to niewielki mechanizm wyświetlania dodatkowych ikon w widokach drzewa warstw obok nazw warstw i grup. Ze wskaźnikami można powiązać tekst podpowiedzi, aby nadać im dodatkowy kontekst. Ponadto kliknięcie wskaźnika przez użytkownika powoduje wyemitowanie sygnału i można zdefiniować własne akcje. W zamyśle wskaźniki mogą w przyszłości służyć do dyskretnego przekazywania różnych informacji, na przykład:
- warstwa mapy z nieprawidłowymi geometriami
- warstwa mapy z wyjątkami podczas reprojekcji w locie
- warstwa mapy z brakującym źródłem danych
- warstwa mapy z nieprawidłowym układem współrzędnych

![obraz9](images/entries/ff2206aa7147ca68357ea4e3a1354bc231fb49cc.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) w ramach projektu ERIKUS](https://www.arpa.piemonte.it/)

Tę funkcję opracowali [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) i [Faunalia](https://www.faunalia.eu)
### Funkcja: Możliwość dostosowywania przedrostków filtrów lokalizatora
Przedrostki filtrów lokalizatora można teraz dostosowywać w ustawieniach aplikacji na zakładce \"Lokalizator\"

![obraz10](images/entries/d45b0ff62c8013eed8171c3bc42c9cdacc7dac10.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała [Szwajcarska Grupa Użytkowników QGIS](https://qgis.ch)

Tę funkcję opracował [Denis Rouzaud, OPENGIS.ch](https://opengis.ch)
### Funkcja: Otwieranie danych wektorowych i rastrowych przechowywanych na serwerach HTTP(S), FTP lub w usługach chmurowych
W wersji 3.2 zaktualizowano panele danych wektorowych i rastrowych w Menedżerze źródeł danych, aby uprościć otwieranie zestawów danych wektorowych i rastrowych przechowywanych na serwerach HTTP(S), FTP lub w usługach chmurowych. Dodano obsługę podstawowego uwierzytelniania HTTP(S).

![obraz11](images/entries/06e06201fb4db385ae14d6932353ce0b0b035e83.jpg.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Szybki kalkulator w pasku wyszukiwania lokalizatora
QGIS 3.2 umożliwia obliczanie wartości prostych wyrażeń (a właściwie DOWOLNEGO wyrażenia QGIS\... więc jeśli naprawdę chcesz, możesz używać funkcji agregujących i tym podobnych!) przez wpisanie w pasku lokalizatora \"= \", a następnie wyrażenia. Po wpisaniu poprawnego wyrażenia użytkownicy mogą skopiować wynik do schowka.

Np. wpisanie \"= 10/3\" wyświetla w lokalizatorze pozycję \"Kopiuj \'3.3333333\' do schowka\".

![obraz12](images/entries/873ea8846c5f2f2cea56e8d4602bb41ac0567d7d.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Skróty do pokazywania i ukrywania paneli
Skrót Ctrl+{no}

Tę funkcję sfinansowała firma [Technology One](https://www.technologyonecorp.com/)

Autorem tej funkcji jest [Nathan Woodrow](https://nathanw.net/)
### Funkcja: Wyszukiwanie zakładek w lokalizatorze
Umożliwia wyszukiwanie zakładek przestrzennych. Dwukrotne kliknięcie wyniku wyszukiwania przybliży widok do zakładki.

Krótki film: <https://www.youtube.com/watch?v=ymW4TU8QWy4>

Nowy filtr ma przedrostek \"b\" i wyświetlaną nazwę tr( \"Zakładki przestrzenne\" ).

Tę funkcję opracował Klavs Pihlkjær
### Funkcja: Działania zamykania i przywracania projektu
Do menu \"Projekt\" dodano dwa nowe działania
- \"Zamknij\": Zamyka aktywny projekt i przywraca listę \"Ostatnie projekty\" w oknie QGIS
- \"Przywróć\": Przywraca aktywny projekt do ostatnio zapisanego stanu, odrzucając wszystkie niezapisane zmiany

![obraz13](images/entries/3801ee06f51aa6517fd1c4a5de5eafffd4114f71.png.400x300_q85_crop.webp)

Tę funkcję opracowali Nathan Woodrow, Nyall Dawson
### Funkcja: Wskaźnik niezapisanych zmian na pasku tytułu
QGIS 3.2 stosuje teraz standardowy sposób sygnalizowania w interfejsie użytkownika, że bieżący projekt zawiera niezapisane zmiany: dodaje przedrostek \"\*\" do nazwy projektu na pasku tytułu aplikacji. Dzięki temu wystarczy rzut oka, by sprawdzić, czy masz niezapisane zmiany!

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Konfigurowalne opóźnienie wyświetlania podpowiedzi mapy
Opracowanie funkcji: jdugge
### Funkcja: Przenoszenie warstwy lub grupy na górę panelu warstw
Przenosi zaznaczone warstwy lub grupy na górę panelu warstw.

Opracowanie funkcji: Mie Winstrup
### Funkcja: Przycisk kopiowania zawartości panelu statystyk do schowka
Można teraz skopiować tabelę wynikową z panelu statystyk do schowka.

![obraz14](images/entries/0d1f4be90052251c05a1fc351dd099aaa92c65f7.png.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Wyszukiwanie stron ustawień, opcji i właściwości projektu z poziomu lokalizatora
Krótki film: <https://www.youtube.com/watch?v=duB2YekUmV0>

Nowy filtr ma przedrostek \"s\" i wyświetlaną nazwę tr( \"Settings\" ).

Tę funkcję opracował Klavs Pihlkjær
### Funkcja: Wskaźniki osadzonych warstw i grup
Osadzone w projekcie warstwy i grupy są teraz oznaczane przydatnym wskaźnikiem \"osadzone\", dzięki czemu użytkownicy od razu widzą, które warstwy i grupy zostały osadzone w projekcie.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Styl
### Funkcja: Ładniejsze kolory nowych warstw
\"Losowe\" kolory przypisywane nowym warstwom mapy nie są już \"losowe\", lecz losowo wybierane z gotowej palety \"przyjemnych dla oka\" kolorów. Pożegnaj się z brzydkimi warstwami w zielonym kolorze niemowlęcych wymiocin!

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Renderowanie
### Funkcja: Ulepszony ozdobnik mapy z informacją o prawach autorskich
- Obsługa wyrażeń w tekście informacji o prawach autorskich.
- Ulepszone ustawienia formatowania tekstu, w tym cieni, obrysów, tła itp.

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Możliwość dostosowania rozmiaru i rodziny czcionki podziałki w oknie głównym
Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Własna ścieżka do pliku SVG i rozmiar ozdobnika strzałki północy
Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
## Zarządzanie danymi
### Funkcja: Odświeżanie widoku zmaterializowanego
Możesz teraz odświeżyć widok zmaterializowany w przeglądarce, klikając go prawym przyciskiem myszy.

![obraz15](images/entries/125ee6837700d992fb8b6452ab1b346ba96c5cce.png.400x300_q85_crop.webp)

Tę funkcję opracował [Etienne Trimaille](https://github.com/Gustry)
### Funkcja: Obsługa Z i M podczas edycji offline
Edycja offline obsługuje teraz także warstwy ze współrzędnymi Z i M.

Tę funkcję sfinansowała firma [Oester Messtechnik](https://messtechnik.ch/)

Tę funkcję opracował [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Funkcja: Metadane projektów QGIS
W ramach prac nad metadanymi rozpoczętych w QGIS 3.0 wersja 3.2 obsługuje teraz metadane projektów QGIS. Pozwala to określić szczegółowe metadane we właściwościach projektu, w tym streszczenia, słowa kluczowe, dane kontaktowe, linki itp.

![obraz16](images/entries/eb1394b46bf05e8a9b6be480cac4382c2f22a865.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) w ramach projektu ERIKUS

Tę funkcję opracowali [Nyall Dawson (North Road)](https://north-road.com) i [Faunalia](https://www.faunalia.eu)
## Formularze i widżety
### Funkcja: Wielokolumnowy układ widżetu relacji wartości z wielokrotnym wyborem
Widżet relacji wartości z włączonym wielokrotnym wyborem obsługuje teraz wiele kolumn. Pozwala to lepiej wykorzystać szerokość ekranu.

![obraz17](images/entries/5fb9e551ed835b45161f3a2e9a94320dc50d5b97.gif.400x300_q85_crop.webp)

Tę funkcję sfinansował [Urząd Ksiąg Wieczystych i Geodezji Kantonu Zug](https://www.zg.ch/behoerden/direktion-des-innern/grundbuch-und-vermessungsamt/gis-fachstelle)

Tę funkcję opracował [David Signer, OPENGIS.ch](https://opengis.ch)
### Funkcja: Możliwość użycia adresu URL dla niestandardowych formularzy atrybutów (plik UI)
Plik UI będzie pobierany przy pierwszym użyciu w każdej sesji. Umożliwia to łatwe udostępnianie klientom zaktualizowanych plików UI.

Tę funkcję sfinansowała firma [SIRS](http://www.sirs-fr.com)

Tę funkcję opracował [Denis Rouzaud, OPENGIS.ch](https://opengis.ch)
### Funkcja: Formularze z filtrowaniem hierarchicznym (kaskadowym)
QGIS 3.2 wprowadza obsługę formularzy z filtrowaniem hierarchicznym (kaskadowym), w których wartości dostępne w jednym polu zależą od wartości innych pól. Funkcja ta pozwala użytkownikom tworzyć wyrażenia „relacji wartości” na podstawie bieżącej wartości innego pola w tym samym formularzu. Gdy użytkownik zmienia wartość pola, opcje dostępne we wszystkich powiązanych polach są filtrowane tak, aby pasowały do nowej wartości -- umożliwia to hierarchiczne filtrowanie (wgłębne lub kaskadowe) w obrębie formularza.

![obraz18](images/entries/5990ff168d5b6b41176de4fa487964b97c32fafc.gif.400x300_q85_crop.webp)

Tę funkcję sfinansowali: Grant Boxer, NaturalGIS, Tudor Bărăscu, NotioGIS, République et canton de Neuchâtel, Arpa Piemonte, Nelson Silva, QGIS Danish User Group, Bo Victor Thomsen i Lene Fischer, North River Geographic

Tę funkcję opracował [Alessandro Pasotti (North Road)](https://north-road.com)
## Legenda warstwy
### Funkcja: Opcjonalny tekst nakładany na symbole warstw wektorowych
Ta funkcja pozwala użytkownikom dodawać dodatkowe informacje do symboli w legendzie.

![obraz19](images/entries/2e1e6a3c4b154c35642096a4c2235c2b2d706200.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) w ramach projektu ERIKUS](https://www.arpa.piemonte.it/)

Tę funkcję opracowali [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) i [Faunalia](https://www.faunalia.eu)
### Funkcja: Kopiowanie i wklejanie grup/warstw z jednego projektu QGIS do innego.
Umożliwia kopiowanie i wklejanie grup lub warstw między projektami i profilami.

Tę funkcję opracował [Salvatore Larosa](https://github.com/slarosa)
## Wydruki map
### Funkcja: Źródło tabeli definiowane na podstawie danych dla elementów tabeli atrybutów
Gdy jako źródło tabeli atrybutów ustawiono \"Obiekty warstwy\", ta nowa funkcja pozwala definiować na podstawie danych warstwę wektorową, z której pobierane są obiekty.

(Wszystkie istniejące atrybuty tabeli (ustawienia kolumn) pozostają bez zmian, więc wskazanie warstwy z innymi polami jako źródła tabeli sterowanej danymi spowoduje pojawienie się pustych kolumn w tabeli.)

Ta funkcja została sfinansowana przez [Kartoza/InaSAFE](http://kartoza.com/en/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Metadane projektu osadzone w eksportowanych układach
Zapisanie układu wydruku do pliku SVG, PDF lub obrazu spowoduje teraz osadzenie metadanych projektu w utworzonym pliku. Obsługa poszczególnych elementów metadanych zależy od formatu eksportu.

Tę funkcję sfinansowała Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) w ramach projektu ERIKUS

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Lepsze formatowanie tekstu podziałki
QGIS 3.2 umożliwia stosowanie pełnego zakresu ustawień formatowania tekstu podziałki, np. buforów, cieni i kształtów tła.

Nieczytelny tekst podziałki to już przeszłość!

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Processing
### Funkcja: Ulepszony algorytm \'Złącz według tabeli atrybutów\'
Algorytm \'Złącz według tabeli atrybutów\' został rozszerzony o obsługę złączeń jeden do wielu (tj. tworzenie osobnych obiektów dla każdego pasującego obiektu) oraz opcję odrzucania rekordów, których nie udało się złączyć. Dodatkowo można teraz określić opcjonalny przedrostek dla dołączanych pól.

![obraz20](images/entries/93dd2a52ae3ed2b7a3842f6379d033fabc7932fe.png.400x300_q85_crop.webp)

Autorzy tej funkcji: [Mathieu Pellerin, Nyall Dawson](http://www.imhere-asia.com/)
### Funkcja: Wczytywanie skryptu z szablonu
Nowa opcja wczytywania skryptów przetwarzania z własnego szablonu

![obraz21](images/entries/fce801da5d7b82a1038f19d603d64046e6a399a0.gif.400x300_q85_crop.webp)

Tę funkcję opracował [Matteo Ghetta (Faunalia)](http://www.faunalia.eu/)
### Funkcja: Algorytm filtrowania obiektów dla modeli przetwarzania
Dodano nowy algorytm filtrowania obiektów do projektanta modeli przetwarzania. Umożliwia on filtrowanie obiektów ze źródła na podstawie wyrażeń i kierowanie pasujących obiektów do różnych wyjść jako wyników końcowych lub do różnych ciągów algorytmów w celu dalszego przetwarzania.

Więcej informacji znajdziesz w tym [wpisie na blogu](http://www.opengis.ch/2018/05/28/how-to-filter-features-in-qgis-using-the-graphical-processing-modeler/).

![obraz22](images/entries/3b1e5e0d5b1874d2e3f0cbb8070eb82dedd89a4e.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała [Szwajcarska Grupa Użytkowników QGIS](https://qgis.ch)

Tę funkcję opracował [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Funkcja: Histogram strefowy
Ten nowy algorytm dodaje pola z liczbą wystąpień każdej unikalnej wartości z warstwy rastrowej w obrębie stref zdefiniowanych jako poligony.

![obraz23](images/entries/577c3ed7ed7875d51e968a135bfd532f97d692c8.jpg.400x300_q85_crop.webp)

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Przeniesienie algorytmów „Połącz w sumę”, „Różnica” i „Przecięcie” do C++
Natywne algorytmy geoprzetwarzania QGIS przeniesiono z Pythona do C++. Oprócz zwiększenia wydajności w tej aktualizacji naprawiono kilka błędów.

Tę funkcję sfinansowano ze środków [InaSAFE DFAT](https://www.dfat.gov.au/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Nowość: Algorytm \'Rzutuj punkty (kartezjańsko)\'
Ten nowy algorytm przetwarzania przesuwa punkty z wejściowej warstwy punktowej o określoną odległość w określonym kierunku (azymucie). Obsługuje dynamiczne parametry odległości i kierunku, dzięki czemu ich wartości można pobierać z pól lub wyrażeń.

Tę funkcję sfinansował [Nyall Dawson (North Road)](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: Dynamiczne wartości parametrów w kolejnych algorytmach
QGIS 3.2 kontynuuje prace rozpoczęte w wersji 3.0 nad obsługą \"dynamicznych\" parametrów w wybranych algorytmach przetwarzania. Parametry dynamiczne umożliwiają użytkownikom określanie wartości parametru za pomocą wyrażeń lub wartości pól podczas wykonywania algorytmu, dzięki czemu np. rozmiar bufora można obliczać dynamicznie dla każdego buforowanego obiektu z osobna.

W wersji 3.2 następujące algorytmy obsługują teraz parametry dynamiczne:
- Usuń pierścienie wewnętrzne
- Usuń powielone wierzchołki
- Uprość geometrię
- Wygładź
- Przyciągaj do siatki
- Podziel na mniejsze części
- Przetnij (transekt)
- Przesuń

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Nowość: Algorytm bufora wielopierścieniowego (stała odległość)
Ten nowy algorytm oblicza bufor wielopierścieniowy (\'oponki\') dla wszystkich obiektów warstwy wejściowej, korzystając ze stałych lub dynamicznych wartości odległości i liczby pierścieni.

Tę funkcję opracował Alex Bruy
### Nowość: Nowe algorytmy \"segmentacji\"
W QGIS 3.2 do narzędzi przetwarzania dodano dwa nowe algorytmy segmentyzacji geometrii krzywoliniowych.

\"Segmentyzuj według maksymalnej odległości\": segmentyzacja polega na określeniu maksymalnej dopuszczalnej odległości między oryginalną krzywą a jej reprezentacją złożoną z odcinków.

\"Segmentyzuj według maksymalnego kąta\": segmentyzacja polega na określeniu maksymalnego dopuszczalnego kąta między promieniami prowadzącymi do wierzchołków geometrii po linearyzacji (np. kąta łuku wyznaczonego przez promienie biegnące od środka oryginalnego łuku do kolejnych wierzchołków wynikowych geometrii po linearyzacji).

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Opcja tworzenia punktów na wszystkich częściach poligonów
Algorytmy \"Centroid\" i \"Punkt na powierzchni\" mają nową opcję tworzenia punktów dla każdej części geometrii wejściowych.

Tę funkcję opracował [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funkcja: Algorytm obracania obiektów
Ten nowy algorytm umożliwia obracanie obiektów o zadany kąt. Obrót może odbywać się wokół wcześniej określonego punktu lub centroidu każdego obiektu.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Krętość linii w algorytmie \"Dodaj atrybuty geometrii\"
Algorytm \"Dodaj atrybuty geometrii\" oblicza teraz krętość linii i odległość w linii prostej dla warstw liniowych.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Import zdjęć z geotagami
W QGIS 3.2 do narzędzi przetwarzania dodano nowy algorytm \"Importuj zdjęcia z geotagami\". Pozwala on wybrać katalog, który przeszuka pod kątem plików jpg z geotagami, i tworzy wynikową warstwę PointZ z atrybutami zawierającymi ścieżkę do zdjęcia, wysokość, kierunek i znacznik czasu.

Opcjonalnie przeszukiwanie może być rekurencyjne. Można też utworzyć tabelę zdjęć, których nie udało się odczytać lub które nie miały geotagów.

Algorytm automatycznie konfiguruje tabelę wynikową tak, aby używała widżetu zasobu zewnętrznego do wyświetlania powiązanych zdjęć w formularzu atrybutów.

![obraz24](images/entries/399ace1f3d437044b9fb478afb820372195b79d8.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Algorytm zamiany wartości współrzędnych x/y
Algorytm zamienia wartości współrzędnych X i Y w geometrii wejściowej. Może być używany do naprawy geometrii, którym przypadkowo odwrócono wartości szerokości i długości geograficznej.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Opcja kolejności sortowania w algorytmie \"Dodaj pole autoincrementacji\"
Ta zmiana pozwala użytkownikom opcjonalnie określić kolejność sortowania stosowaną przy przypisywaniu wartości w algorytmie Dodaj pole autoincrementacji. Wcześniej wartości były zawsze dodawane zgodnie z pierwotną kolejnością obiektów. Dzięki tej zmianie użytkownicy mogą decydować o kolejności, w jakiej obiektom przypisywane są wartości.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Wskaźnik jednostek parametru odległości
Gdy algorytm używa parametru typu \"odległość\", obok tego parametru są teraz wyświetlane jednostki. Pozwala to uniknąć nieporozumień podczas uruchamiania algorytmów wykorzystujących odległości, których jednostka zależy od parametru warstwy lub układu współrzędnych - np. parametr odległości w algorytmie buforowania określa odległość w jednostkach warstwy\... dlatego teraz w QGIS 3.2 wyświetlamy te jednostki bezpośrednio w oknie dialogowym. Mamy nadzieję, że ograniczy to nieporozumienia i przypadkowe tworzenie \"buforów o promieniu 1000 stopni\"!

Dodatkowo - jeśli jednostką są stopnie, obok parametru wyświetlana jest mała ikona ostrzeżenia. Podpowiedź tej ikony zaleca użytkownikom przekształcenie danych do odpowiedniego lokalnego układu współrzędnych odwzorowanych.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Możliwość zapisywania/czyszczenia/kopiowania dziennika algorytmu
W oknie dialogowym uruchamiania algorytmu dodano nowe przyciski, które pozwalają użytkownikom zapisać bieżący dziennik (do plików tekstowych lub HTML), skopiować jego zawartość do schowka i wyczyścić dziennik.

Tę funkcję sfinansowano ze środków SMEC/SJ

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Algorytm bufora klinowego
Ten nowy algorytm tworzy bufory w kształcie klina na podstawie punktów wejściowych.

Parametr azymutu określa kąt (w stopniach), w którego kierunku ma być zwrócony środek klina. Szerokość bufora (w stopniach) określa parametr szerokości. Należy pamiętać, że klin rozciąga się o połowę szerokości kątowej po obu stronach kierunku azymutu. Zewnętrzny promień bufora określa parametr promienia zewnętrznego; opcjonalnie można również określić promień wewnętrzny.

Algorytm obsługuje dynamiczne parametry azymutu, szerokości i promienia.

Natywnym wynikiem tego algorytmu są geometrie CurvePolygon, ale w zależności od formatu wyjściowego mogą one zostać automatycznie przekształcone w poligony przez podział krzywych na odcinki.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Bufory o zmiennej szerokości
Dodano nowe algorytmy przetwarzania do tworzenia buforów o zmiennej szerokości, w tym buforów zwężanych (o określonej średnicy początkowej i końcowej) oraz buforów o zmiennej szerokości na podstawie wartości m linii.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Algorytmy reklasyfikacji rastrów
Do narzędzi przetwarzania dodano dwa nowe natywne algorytmy QGIS do reklasyfikacji rastrów. Są proste w użyciu, a przy tym szybkie i stabilne oraz działają z KAŻDYM typem warstwy rastrowej obsługiwanym przez QGIS!
- Reklasyfikacja według warstwy: reklasyfikuje raster przy użyciu zakresów określonych w polach min/max/value tabeli wektorowej
- Reklasyfikacja według tabeli: reklasyfikuje raster przy użyciu stałej tabeli wprowadzonej przez użytkowników w oknie dialogowym algorytmu

Tę funkcję sfinansowano ze środków SMEC/SJ

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Algorytm „Połącz w sumę” z jedną warstwą
Algorytm „Połącz w sumę” można teraz uruchomić z jedną warstwą wejściową, aby rozdzielić wszelkie nakładające się części obiektów tej warstwy. Na przykład, jeśli dany obszar pokrywają trzy obiekty, zostanie on wycięty z tych obiektów, a następnie dodane zostaną trzy nowe obiekty z atrybutami skopiowanymi z obiektów pierwotnych.

![obraz25](images/entries/a32fa9ccc63bd3f91e6696ee8f9aef32f61b4691.png.400x300_q85_crop.webp)

Tę funkcję sfinansowano ze środków [InaSAFE DFAT](https://www.dfat.gov.au/)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Opcje projektu i programu
### Funkcja: Wymagane warstwy w projekcie
Wymaganych warstw nie można usunąć z projektu. To dodatkowe zabezpieczenie chroni użytkowników projektu przed usunięciem warstw, które mogą uważać za niepotrzebne (np. używanych w złączeniach, relacjach, wyrażeniach).

![obraz26](images/entries/b65c47d1a41ab4a7ad545696b4985ebd7edb9f75.png.400x300_q85_crop.webp)

Tę funkcję sfinansowała [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) w ramach projektu ERIKUS](https://www.arpa.piemonte.it/)

Tę funkcję opracowali [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) i [Faunalia](https://www.faunalia.eu)
### Funkcja: Zapisywanie i wczytywanie projektów w bazie danych PostgreSQL
Użytkownicy mogą teraz zapisywać swoje projekty w bazie danych PostgreSQL. Projekt można zapisać za pomocą menu **Projekty \> Zapisz do \> PostgreSQL**, a wczytać za pomocą menu **Projekty \> Wczytaj z \> PostgreSQL**. Projekty zapisane w bazie danych można również wczytać z panelu przeglądarki (projekty są widoczne w schemacie, w którym zostały zapisane, razem z innymi warstwami).

Zapisywanie/wczytywanie projektów QGIS trzeba jawnie włączyć w ustawieniach połączenia PostgreSQL: służy do tego nowa opcja \"Zezwalaj na zapisywanie/wczytywanie projektów QGIS w bazie danych\", która jest domyślnie wyłączona.

Wprowadzono nowe API, które umożliwia tworzenie własnych implementacji przechowywania projektów (mogą z niego korzystać wtyczki). Powiązana propozycja QEP: <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/118>

Tę funkcję sfinansowała [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) w ramach projektu ERIKUS](https://www.arpa.piemonte.it/)

Funkcję opracowali [Martin Dobias, Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk) oraz [Faunalia](https://www.faunalia.eu)
## Przeglądarka
### Funkcja: Zapisywanie/wczytywanie połączeń z kafelkami XYZ
W panelu przeglądarki można eksportować/importować wpisy kafelków XYZ do/z pliku XML.

![obraz27](images/entries/678a1f4686de353f4a04fc83877e27c18d2fca7d.png.400x300_q85_crop.webp)

Tę funkcję opracował [Salvatore Larosa](https://github.com/slarosa)
### Funkcja: Możliwość ręcznego ustawienia ścieżki katalogu domowego projektu
Ta nowa funkcja w QGIS 3.2 pozwala użytkownikom ustawić ścieżkę katalogu domowego projektu (używaną przez przeglądarkę do tworzenia elementu \'Katalog domowy projektu\'), zamiast zawsze korzystać z lokalizacji, w której zapisano projekt.

Pozwala to użytkownikom ustawić jako katalog domowy projektu katalog zawierający dane i inne treści. Jest to szczególnie przydatne w organizacjach, w których projekty QGIS nie są przechowywane w katalogu głównym \'projektu\' realizowanego przez organizację.

Ścieżki katalogu domowego projektu można również ustawić jako ścieżki względne — będą one wówczas określane względem lokalizacji zapisanego projektu.

Ścieżkę można ustawić w oknie dialogowym Właściwości projektu lub klikając prawym przyciskiem myszy element Katalog domowy projektu w przeglądarce i wybierając \'Ustaw katalog domowy projektu\'.

![obraz28](images/entries/db297eb148a7d62dd58aab40dca32ee91d148831.png.400x300_q85_crop.webp)

Tę funkcję sfinansowano ze środków SMEC/SJ

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Źródła danych
### Funkcja: Obsługa warstw siatkowych
Wykonano wstępne prace nad wprowadzeniem warstw siatkowych, które obok warstw rastrowych i wektorowych umożliwiają wyświetlanie danych na siatkach strukturalnych lub niestrukturalnych (siatkach). Prace nadal trwają, a pełną gotowość tej funkcji przewiduje się w QGIS 3.4. Dotychczasowe prace doprowadziły do powstania nowej biblioteki MDAL do obsługi różnych formatów danych siatkowych oraz wprowadzenia nowych interfejsów API w wewnętrznej części programu, jednak interfejs użytkownika nie został jeszcze zaimplementowany.

Więcej informacji:

<https://github.com/qgis/QGIS-Enhancement-Proposals/issues/119>

and

<https://github.com/lutraconsulting/MDAL>

![obraz32](images/entries/91c7bf725bc4afecc9efbeaedc8e98ad153b73b4.png.400x300_q85_crop.webp)

Tę funkcję opracowali [Peter Petrik i Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Funkcja: Automatyczne ustawianie domyślnego stylu warstw z serwera ArcGIS Feature Server
Po wczytaniu warstw z serwera Feature Server do QGIS 3.2 automatycznie zostanie do nich zastosowany styl określony dla danej warstwy na serwerze, dzięki czemu będą wyglądały tak samo jak po wczytaniu do ArcGIS.

Tę funkcję sfinansowano ze środków SMEC/SJ

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Szybsze zapytania do Oracle
Niektóre operacje na warstwach Oracle są znacznie szybsze, np. dopasowywanie wartości obiektów bez uwzględniania wielkości liter.

Tę funkcję sfinansowała firma [North Road](https://north-road.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Ograniczanie listy tabel dla połączenia z bazą danych Oracle do wcześniej wskazanego schematu
Ta zmiana pozwala wskazać schemat we właściwościach połączenia z bazą danych Oracle. Jeśli schemat zostanie wskazany, dla tego połączenia będą skanowane i wyświetlane na liście tylko tabele z tego schematu.

Wcześniej istniała opcja ograniczenia skanowania do tabel należących do użytkownika, ale nie obsługuje ona sytuacji, w której połączenie musi zapewniać dostęp do tabel innego użytkownika, a domyślne ustawienie \"skanuj wszystko\" jest zbyt kosztowne (ponieważ skanowanie często trwa wiele minut, zwłaszcza gdy wyświetlane są tabele bez geometrii).

Tę funkcję sfinansowała firma [Open Spatial](http://www.openspatial.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
### Funkcja: Obsługa geometrii krzywoliniowych Oracle tylko do odczytu
Wcześniej te geometrie były pomijane bez powiadomienia.

Tę funkcję sfinansowała firma [Open Spatial](http://www.openspatial.com)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com)
## Wtyczki
### Funkcja: Dodanie historii zapytań w DB Manager
W wersji 3.2 można zapisywać zapytania SQL. Historia zapytań jest dostępna w zakładce Okno SQL wtyczki DB Manager.

![obraz33](images/entries/9c6074aaf1e989c460833535788d0b396a677e34.png.400x300_q85_crop.webp)

Tę funkcję opracował [Salvatore Larosa](https://github.com/slarosa)
### Funkcja: Wykonywanie zapytań SQL w tle w DB Manager
Tę funkcję opracował Paul Blottiere
## Funkcje 3D
### Funkcja: Poligony 3D: Opcjonalne generowanie tylnych ścian
Czasami zestawy danych z poligonami 3D nie mają spójnej kolejności wierzchołków (zgodnie z ruchem wskazówek zegara lub przeciwnie do niego), co powodowało nieoptymalne wyniki w widoku 3D: przy włączonym odrzucaniu tylnych ścian wydaje się, że brakuje niektórych poligonów (ścian), a przy wyłączonym odrzucaniu tylnych ścian niektóre poligony są nieprawidłowo cieniowane. Po włączeniu nowej opcji **Dodaj tylne ściany** teselator wygeneruje trójkąty skierowane w obie strony (przód i tył), co znacznie poprawia jakość renderowania takich zestawów danych.

Jedyną wadą korzystania z tej opcji jest większe zużycie pamięci graficznej (dwukrotnie więcej danych wierzchołków). Przy korzystaniu z tej opcji pamiętaj, aby ustawić tryb odrzucania na \"Tył\", w przeciwnym razie nie będzie widocznej różnicy, ponieważ poligony w scenie nadal będą renderowane z nieprawidłowym cieniowaniem.

Obraz przedstawia ogólnodostępny zestaw danych budynków 3D Pragi.

![obraz34](images/entries/875e423e7a857a509812da6f46d468486fb7fd99.png.400x300_q85_crop.webp)

Tę funkcję opracował [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)

{{<content-end >}}
