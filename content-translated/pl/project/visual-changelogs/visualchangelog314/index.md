---
HasBanner: false
draft: false
releaseDate: '2020-06-19'
section: projekt
sidebar: true
title: Wykaz zmian dla QGIS 3.14
type: visual-changelog

---
{{<content-start >}}
# Wykaz zmian dla QGIS 3.14{#changelog314 }
![obraz1](images/splash.jpeg)

Data wydania: 2020-06-19

Kolejne wspaniałe wydanie w serii znakomitych wydań QGIS, które przygotowaliśmy przez 18 lat rozwoju. To wydanie jest tak pełne nowych funkcji oraz dużych i małych usprawnień, że trudno zdecydować, od czego zacząć. Do najważniejszych nowości należą obsługa kafelków wektorowych, ogromne postępy w obsłudze mdal / siatek oraz natywna obsługa danych czasowych w WMS-T, PG Raster, dostawcach danych wektorowych i warstwach siatki. Nie zapomnieliśmy też o użytkownikach zajmujących się kartografią i digitalizacją — dla was również przygotowaliśmy wiele nowych ustawień!

**Podziękowania**

Chcielibyśmy podziękować programistom, autorom dokumentacji, testerom i wszystkim osobom, które dobrowolnie poświęcają swój czas i wysiłek (lub finansują pracę innych). W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie wam do gustu! Jeśli chcecie poświęcić czas, przekazać pieniądze lub w inny sposób pomóc w ulepszaniu QGIS, zajrzyjcie na [QGIS.ORG](https://www.qgis.org/) i dołączcie do nas!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualną listę darczyńców, którzy przekazali na projekt duże i małe kwoty, można znaleźć na naszej [liście darczyńców](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, szczegóły znajdziesz na naszej [stronie członkostwa wspierającego](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships). Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad poprawianiem błędów. Pełną listę aktualnych sponsorów zamieszczamy poniżej — wszystkim naszym sponsorom bardzo dziękujemy!

{{<fund type="active" >}}

QGIS jest wolnym oprogramowaniem i nie masz obowiązku płacić za korzystanie z niego — wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do jego używania niezależnie od sytuacji finansowej czy statusu społecznego — wierzymy, że udostępnienie ludziom narzędzi wspomagających podejmowanie decyzji przestrzennych przyczyni się do budowy lepszego społeczeństwa dla całej ludzkości.

{{<table-of-contents >}}
## General
### Funkcja: Nowe ustawienia czcionki adnotacji ozdobnika siatki
Adnotacje ozdobnika siatki w obszarze mapy można teraz w pełni dostosować, w tym kolor czcionki, bufor itp.

![obraz8](images/entries/14b7cf800ef293ac3ea3f00d12a30022876e713c.webp)

Tę funkcję sfinansowało iMHere Asia

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Czas
### Funkcja: Ustawienie skumulowanego zakresu czasowego w kontrolerze czasowym
Dodano ustawienie w kontrolerze czasowym, które pozwala ustawić zakres czasowy animacji jako skumulowany. Oznacza to, że wszystkie klatki animacji będą miały tę samą datę i godzinę początkową, ale różne daty i godziny końcowe.

Przydaje się to, gdy chcesz kumulować dane w wizualizacji czasowej zamiast pokazywać „ruchome okno czasowe” przesuwające się po danych.

![obraz2](images/entries/90da13821bfde46aa6d9d951fb9a31bf27d85656.gif)

Tę funkcję sfinansowała [Kanadyjska Służba Meteorologiczna](https://weather.gc.ca)

Tę funkcję opracowali [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
### Funkcja: Dodanie nowego trybu \"Tylko przerysuj warstwę\" dla czasowych warstw wektorowych
W tym trybie warstwa będzie automatycznie przerysowywana przy każdej zmianie zakresu czasowego, ale obiekty nie będą filtrowane na podstawie czasu.

Ta konfiguracja jest przydatna, gdy ustawienia symbolizacji warstwy zmieniają się w zależności od zakresu czasowego. Na przykład gdy warstwa korzysta z zależnych od czasu wyrażeń w mechanizmie renderowania opartym na regułach lub z wyrażeń symbolizacji opartej na danych.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Dodanie podstawowej obsługi czasu dla warstw wektorowych
Udostępnia to kilka podstawowych, wbudowanych możliwości obsługi czasu dla warstw wektorowych:
- Stały zakres czasowy warstwy (odpowiadający możliwościom warstw rastrowych) — ustawia jeden stały zakres czasowy obowiązujący dla całej warstwy. Wszystkie obiekty z warstwy będą wyświetlane, gdy zakres czasowy widoku mapy będzie się pokrywał przynajmniej częściowo z zakresem czasowym warstwy
- \"Pojedyncze pole typu DateTime\": Umożliwia wybór jednego pola typu Date lub DateTime z warstwy. Obiekty będą wyświetlane, gdy wartość tego pola będzie mieścić się w zakresie czasowym widoku mapy
- \"Oddzielne pola daty/czasu początku i końca\": Umożliwia wybór z warstwy pól typu Date/DateTime określających początek i koniec. Obiekty będą wyświetlane, gdy przedział czasu obliczony na podstawie tych pól będzie się pokrywał przynajmniej częściowo z zakresem czasowym widoku mapy

Powinniśmy rozważyć rozszerzenie tej funkcji w przyszłości, np. o tryby takie jak \"czas początkowy + stały czas trwania\", \"czas początkowy + czas trwania z pola\", \"czas początkowy i końcowy określone wyrażeniami\" itp.

Niektóre znane ograniczenia/problemy z wydajnością:
- Obecnie można używać tylko pól typu Date/DateTime. Zrobiono to, aby uprościć obsługę formatów i uniknąć problemów z polami tekstowymi zawierającymi różne formaty DateTime. W przyszłości powinniśmy umożliwić wybór pól tekstowych i pozwolić użytkownikom wprowadzać własny ciąg określający format DateTime
- W odróżnieniu od podejścia zastosowanego we wtyczce Time Manager przyjęte tutaj rozwiązanie opiera filtrowanie całkowicie na wyrażeniach QGIS i żądaniach pobrania obiektów (Time Manager używa ciągów filtrujących warstwy i próbuje ustawić natywną składnię filtra SQL, aby filtrowanie odbywało się po stronie backendu). Jest to celowe, ponieważ zapewnia jednolite podejście do filtrowania niezależnie od używanego dostawcy danych (tj. nie musimy się martwić różnicami w składni SQL używanej natywnie przez poszczególnych dostawców). Zalety kompilacji wyrażeń w żądaniach pobrania obiektów **powinny** sprawiać, że wyrażenia QGIS są magicznie przekształcane w natywne zapytania backendu, ALEEEEEEEEEEE\... ponieważ w wyrażeniach QGIS brakuje obsługi literałów DateTime, obecnie polegamy na funkcji wyrażeń \"to_datetime\" i konwertujemy wszystko za pośrednictwem ciągów znaków. Żaden z kompilatorów wyrażeń nie obsługuje tej funkcji, więc obecnie \*całe\* filtrowanie odbywa się po stronie QGIS. Musimy dodać funkcje do zoptymalizowanego tworzenia literałów DateTime, a następnie zadbać o to, by poszczególne kompilatory poprawnie przekładały te literały na składnię filtrów backendu, tak aby całe filtrowanie mogło odbywać się po stronie bazy danych\...

Obecnie wydajność przy dużych warstwach jest więc znacznie gorsza niż we wtyczce Time Manager (a zestaw dostępnych funkcji jest mniejszy, np. brakuje obsługi interpolacji), ale zaletą jest to, że możemy korzystać z natywnego mechanizmu obsługi czasu i animować warstwy wektorowe wraz z warstwami siatkowymi i rastrowymi!

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Obsługa API czasowego dla rastrów Postgres
Zintegrowano obsługę czasu dla rastrów Postgres.

![obraz3](images/entries/78421839-37e3d100-765b-11ea-83e5-e7e3e519155e.webp)

![obraz4](images/entries/a8347da9570ae597bc17e23236e4eb4d57efb1d1.gif)

Tę funkcję sfinansowała ARPA Piemonte

Tę funkcję opracował [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funkcja: Ustawienia czasowe projektu QGIS
Ta funkcja dodaje możliwość konfigurowania ustawień czasowych projektu.

Będzie można ustawić zakres czasowy projektu ręcznie lub obliczyć go na podstawie warstw czasowych bieżącego projektu. W tym drugim przypadku wystarczy kliknąć przycisk \"Oblicz na podstawie warstw\".

Ta implementacja przygotowuje grunt pod dodanie funkcji animacji warstw czasowych w QGIS.

Oto przykład ustawiania zakresu czasowego projektu. ![obraz5](images/entries/74980472-93f2ed00-5441-11ea-8765-f35d1f69b144.gif)

Wcześniejsze dyskusje na temat obsługi czasu w QGIS można znaleźć [tutaj](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/161) i [tutaj](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/128).

Tę funkcję sfinansowała [Kanadyjska Służba Meteorologiczna](https://weather.gc.ca)

Tę funkcję opracowali [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
### Funkcja: Obsługa ograniczeń czasowych warstw WMS-T
Ta funkcja dodaje możliwość ograniczania warstw WMS z obsługą czasu (WMS-T) w QGIS. Będzie można ograniczyć zakres dat i czasu dowolnej warstwy czasowej od dostawców WMS-T.

Ta implementacja pozwala użytkownikowi określić wymagany zakres dat i czasu dla warstwy na zakładce Źródło w oknie dialogowym właściwości warstwy.

Poniżej przedstawiono przykładowy przebieg pracy. ![obraz6](images/entries/74638436-ee0f5c00-517c-11ea-938e-cec23c61ba29.gif)

**Uwaga:** *W przypadku żądań dotyczących konkretnej chwili określenie takiej samej daty i czasu początku oraz końca zakresu spowoduje użycie wskazanej chwili zamiast zakresu.*

![obraz7](images/entries/b86eea9111e33e6aea345b0e0759de48eaceade9.gif)

Tę funkcję sfinansowała [Kanadyjska Służba Meteorologiczna](https://weather.gc.ca)

Tę funkcję opracowali [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
### Funkcja: API obsługi czasu
Ta funkcja udostępnia implementację API do obsługi czasu w QGIS.

API dla Pythona można znaleźć, wyszukując \'Temporal\' w dokumentacji Pythona ([link](https://qgis.org/pyqgis/master/search.html?q=Temporal&check_keywords=yes&area=default)).

Tę funkcję sfinansowała [Kanadyjska Służba Meteorologiczna](https://weather.gc.ca)

Tę funkcję opracowali [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
## Narzędzia mapy
### Funkcja: Obsługa warstw kafelków wektorowych QGIS w narzędziu Identyfikuj.
Narzędzie identyfikacji na mapie umożliwia teraz przeglądanie atrybutów obiektów w kafelkach wektorowych.

![obraz9](images/entries/79157425-d3501100-7dd4-11ea-8395-5c8ff1dce449.webp)

Tę funkcję sfinansowało [wielu darczyńców](https://www.lutraconsulting.co.uk/blog/2020/04/02/vectortiles-donors/)

Ta funkcja została opracowana przez [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Funkcja: Wyświetlanie menu obok przycisków widżetu skali, umożliwiającego ustawienie w nim skali bezpośrednio na podstawie mapy w układzie wydruku
Nagranie ekranu mówi więcej niż tysiąc słów:

![obraz10](images/entries/78198825-34bada80-74cd-11ea-803a-90afea085b38.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Dodanie przycisku narzędzia \"Odznacz obiekty w bieżącej aktywnej warstwie\"
![obraz11](images/entries/76692569-26616780-6661-11ea-9071-fd4c712860db.gif)

Tę funkcję opracował [Ivan Ivanov](https://api.github.com/users/suricactus)
## Interfejs użytkownika
### Funkcja: Możliwość przeciągania i upuszczania warstwy między kilkoma instancjami QGIS
![obraz12](images/entries/77666018-b5834f00-6f80-11ea-971e-c6d7d996d37d.gif)

Tę funkcję sfinansowała [szwajcarska grupa użytkowników QGIS](https://www.qgis.ch)

Tę funkcję opracował [Denis Rouzaud](https://api.github.com/users/3nids)
### Funkcja: Otwieranie tabel atrybutów jako zakładek
Jeśli opcja \"Otwórz nowe tabele atrybutów jako okna dokowane\" jest aktywna, nowe tabele atrybutów będą otwierane jako zakładki nad istniejącymi tabelami atrybutów.

![obraz13](images/entries/80049561-d8017d00-84d8-11ea-826e-d7092ac7a5c6.gif)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
## Styl
### Funkcja: Mechanizm renderowania warstwic dla warstw rastrowych
Ten nowy mechanizm renderujący rysuje warstwice obliczane w locie na podstawie źródłowego kanału rastra. Można ustawić odstęp między warstwicami oraz symbol używany do ich rysowania.

Dodatkowo obsługiwane są \"warstwice główne\" - warstwice o większych odstępach, zwykle rysowane grubszym symbolem linii.

Gdybyśmy generowali warstwice na wejściowych blokach rastra o takim samym rozmiarze jak wyjściowy blok rastra, wygenerowane linie zawierałyby zbyt wiele szczegółów. Szczegółowość tę można zmniejszyć za pomocą współczynnika \"zmniejszenia rozdzielczości\" - spowoduje to żądanie niższej rozdzielczości rastra źródłowego.

![obraz14](images/entries/77861880-17111b00-7218-11ea-95ba-410c97830b93.webp)

Tę funkcję opracował [Martin Dobias](https://api.github.com/users/wonder-sk)
### Funkcja: Dodanie procentowej jednostki rozmiaru w symbolizacji warstw typu Znacznik rastrowy i Wypełnienie rastrowe.
Zgodnie z [propozycją funkcji](https://github.com/qgis/QGIS/issues/30057) ta poprawka dodaje nową jednostkę rozmiaru wyrażoną w procentach (oryginalnego rozmiaru obrazu) dla warstw typu **Znacznik rastrowy** i **Wypełnienie rastrowe** (zgodnie z sugestią [nirvn](https://github.com/qgis/QGIS/pull/34869#issuecomment-595090465)).

Na przykład warstwa zawiera obrazy rastrowe o różnych rozmiarach i proporcjach:

![obraz15](images/entries/77845535-6e3fcd00-71d1-11ea-8760-b477e75f7a3a.webp) ![obraz16](images/entries/77845539-726bea80-71d1-11ea-9512-0a8e6cde7b3c.webp)

Jeśli użyjemy dotychczasowych wartości **jednostki rozmiaru** znacznika w postaci obrazu rastrowego, warstwa będzie wyglądać tak (z krokodylem normalnej wielkości, ale ogromną żyrafą):

![obraz17](images/entries/77846711-bfec5580-71d9-11ea-9afe-a52af9b2784e.webp)

lub tak (z żyrafą normalnej wielkości, ale malutkim krokodylem):

![obraz18](images/entries/77846764-1eb1cf00-71da-11ea-9d6d-f468708ea726.webp)

Nowa opcja **procenty** wśród jednostek rozmiaru ma rozwiązać ten problem.

Oba testy jednostkowe \"qgis_rasterfilltest\" i \"qgis_rastermarkertest\" zostały przepisane z wykorzystaniem zestawu nowych obrazów kontrolnych do testowania proponowanej opcji **procenty** wśród jednostek rozmiaru.

Funkcja została opracowana przez [beketata](https://api.github.com/users/beketata)
### Funkcja: Dodanie właściwości opartej na danych dla rodziny/stylu czcionki znaczników czcionkowych
Dodano właściwości oparte na danych dla rodziny czcionki znaczników czcionkowych oraz dla zupełnie nowych właściwości stylu czcionki. Może się to przydać w wielu sytuacjach, w tym w kontekście wielojęzycznym, gdzie właściwość oparta na danych pozwala uniknąć powielania zestawów danych.

![obraz19](images/entries/1ded1a8bbec9eeebafad96b7616e963847961e14.webp)

Tę funkcję sfinansowało iMHere Asia

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Funkcja: Nowe ustawienie stylu czcionki dla znaczników z czcionki
Dzięki temu zupełnie nowemu ustawieniu stylu czcionki użytkownicy mogą wybierać niedostępne wcześniej, niedomyślne style rodzin czcionek.

![obraz20](images/entries/e387c3745d49a36116908dffc1126befae7d1b1f.webp)

Tę funkcję sfinansowało iMHere Asia

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Etykietowanie
### Funkcja: Uwzględnianie kolorów HTML w etykietach
Po włączeniu tej opcji treść etykiety będzie traktowana jako HTML, a wszelkie ustawienia formatowania HTML ZWIĄZANE Z KOLOREM PIERWSZEGO PLANU będą uwzględniane w renderowanej etykiecie.

Uwaga: UWZGLĘDNIANE SĄ TYLKO ZNACZNIKI KOLORÓW HTML. To NIE jest błąd — funkcję tę zaprojektowano jako \"badanie gruntu\" pod formatowanie HTML w etykietach, dlatego wzięto pod uwagę tylko ustawienia formatowania, które nie zmieniają kształtu czcionki.

Zaletą jest to, że działa poprawnie ze WSZYSTKIMI pozostałymi ustawieniami etykiet, w tym cieniami, buforami, etykietami zakrzywionymi itp.!

A teraz kilka ładnych obrazów:

![obraz21](images/entries/81377287-84359b80-9148-11ea-95f4-9d7917d62cf9.webp)

![obraz22](images/entries/81377294-88fa4f80-9148-11ea-9036-2a597b064bbc.webp)

Tę funkcję sfinansowała [geoProRegio AG](http://www.geoproregio.ch)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Automatyczne rozmieszczanie etykiet poza poligonami
Ta funkcja umożliwia automatyczne umieszczanie etykiet poza obiektami poligonowymi.

Udostępniono ją na kilka sposobów:
1. Nowy tryb rozmieszczania, który zawsze umieszcza etykiety poligonów danej warstwy poza obiektami: ![obraz23](images/entries/80680381-faf7e680-8b01-11ea-8612-b0f543bfd943.webp) ![obraz24](images/entries/80680391-00553100-8b02-11ea-8e56-21b57964f765.webp)
2. Podczas korzystania z innych trybów rozmieszczania etykiet poligonów można zaznaczyć nowe pole wyboru \"Zezwalaj na umieszczanie etykiet poza poligonami\", aby umożliwić umieszczanie etykiet na zewnątrz, gdy nie można ich umieścić wewnątrz poligonu: ![obraz25](images/entries/80680478-30043900-8b02-11ea-8bd5-3325fc0a5021.webp) ![obraz26](images/entries/80680488-37c3dd80-8b02-11ea-98bb-e0882e6ab9ab.webp)

Stan pola wyboru \"zezwalaj na umieszczanie etykiet na zewnątrz\" można definiować za pomocą danych, co pozwala użytkownikom zezwalać na umieszczanie etykiet na zewnątrz, zabraniać tego lub wymuszać takie umieszczanie dla każdego obiektu z osobna.

Algorytm rozmieszczania opiera się na zmodyfikowanym algorytmie Rylova i Reimera (2016) z pracy \"*A practical algorithm for the external annotation of area features*\". Rylov i Reimer proponują wybór kandydatów na punkty umieszczenia etykiet z wykorzystaniem poziomej linii zamiatającej, ale w praktyce stwierdziłem, że dawało to gorsze wyniki (i było wolniejsze) niż samo przechodzenie wzdłuż zewnętrznego pierścienia poligonu i generowanie punktów kandydujących w regularnych odstępach (zwłaszcza w przypadku wąskich, niemal poziomych poligonów).

Jak widać na powyższym zrzucie ekranu z wyspami, tryb umieszczania etykiet na zewnątrz działa zgodnie z oczekiwaniami z trybem wyrównania tekstu wielowierszowego \"Zgodnie z położeniem etykiety\".

Tę funkcję sfinansowała [szwajcarska grupa użytkowników QGIS](https://www.qgis.ch/)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Warstwa kafelków wektorowych - część 4 (etykietowanie)
Kontynuowano prace nad implementacją warstwy kafelków wektorowych.

Dodano obsługę etykietowania warstw kafelków wektorowych. Na razie działa ona tylko w qgis_core\... Obsługa w GUI pojawi się w następnej kolejności. Etykietowanie opiera się na tych samych zasadach co renderowanie kafelków wektorowych: mamy listę stylów etykietowania, z których każdy jest zdefiniowany przez nazwę podwarstwy, typ geometrii, wyrażenie filtra, zakres powiększenia i oczywiście konfigurację stylu etykiety (QgsPalLayerSettings).

Warto zauważyć, że przy etykietowaniu pojawia się \"problem jajka i kury\": dla kafelków wektorowych tworzymy QgsFields dla podwarstwy na podstawie pól wymaganych przez moduł renderujący i etykietowanie, ale w przypadku etykietowania nie można było uzyskać wymaganych pól, jeśli nie były już dostępne w kontekście wyrażenia (stąd drobne uzupełnienia w QgsProperty, QgsPropertyCollection i QgsPalLayerSettings, które pozwalają uzyskać nazwy wymaganych pól bez jednoczesnego przygotowywania wewnętrznych wyrażeń).

![obraz27](images/entries/78723460-bf676380-792b-11ea-9cab-a6732e20033a.webp)

Przykład konfiguracji powyższego etykietowania w konsoli Pythona:

    s = QgsVectorTileBasicLabelingStyle()
    s.setLayerName("place")
    s.setGeometryType(QgsWkbTypes.PointGeometry)
    s.setFilterExpression("rank = 1 AND class = 'country'")
    ls=QgsPalLayerSettings()
    ls.drawLabels=True
    ls.fieldName="name"
    ls.placement = QgsPalLayerSettings.OverPoint s.setLabelSettings(ls)
    labeling = QgsVectorTileBasicLabeling()
    labeling.setStyles([s])
    iface.activeLayer().setLabeling(labeling)
    
Tę funkcję sfinansowało [wielu darczyńców](https://www.lutraconsulting.co.uk/blog/2020/04/02/vectortiles-donors/)

Ta funkcja została opracowana przez [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Funkcja: Dodano możliwość ustawiania punktu zaczepienia odnośnika na etykiecie
Użytkownicy mogą teraz określić, w którym miejscu odnośnik ma łączyć się z tekstem etykiety (wcześniej można było określić jedynie miejsce połączenia odnośnika z geometrią odpowiedniego obiektu).

Dostępne opcje:
- Najbliższy punkt (poprzednie zachowanie)
- Centroid etykiety
- Stałe narożniki: lewy górny/prawy górny/lewy dolny/prawy dolny/itd.

Punkt zaczepienia na etykiecie można również ustawiać na podstawie danych.

Pomaga to poprawić wygląd niektórych odnośników!

Poprzedni wynik (tryb najbliższego punktu):

![obraz28](images/entries/76173692-5a660400-61ed-11ea-87dd-74a4db5cf0ce.webp)

Z nowym sposobem umiejscowienia \"centroid\":

![obraz29](images/entries/76173706-6d78d400-61ed-11ea-89c1-ce4e2477dfef.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Siatka
### Funkcja: Używanie tylko wskazanej grupy zestawów danych
Ta funkcja pozwala użytkownikowi wybrać używane grupy zestawów danych. Można to zrobić w oknie dialogowym właściwości warstwy siatki, na zakładce źródła.

Nowy widok drzewa wyświetla wszystkie dostępne grupy zestawów danych od dostawcy danych. Grupy zestawów danych można zaznaczać i odznaczać oraz zmieniać ich nazwy.

Ten widżet udostępnia również przyciski do wczytywania dodatkowych grup zestawów danych z plików, rozwijania i zwijania drzewa, zaznaczania i odznaczania wszystkich elementów oraz przywracania ustawień domyślnych dostawcy (na razie tylko pierwotnej nazwy).

Tylko zaznaczona grupa zestawów danych będzie wyświetlana w widżecie aktywnego zestawu danych w ustawieniach modułu renderującego.

![obraz30](images/entries/81516813-3a46e400-9307-11ea-9621-a27d5a8c86f2.gif)

Tę funkcję sfinansował [Deltares](https://www.deltares.nl/en/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Ustawienia kolorów wartości skalarnych zależne od klasyfikacji
Dzięki tej funkcji MDAL odczytuje sklasyfikowane wartości skalarne w zestawie danych. Gdy wartości są sklasyfikowane, w domyślnych ustawieniach renderowania wartości skalarnych moduł cieniujący palety kolorów i etykiety są ustawiane zgodnie ze sklasyfikowanymi wartościami.

![obraz31](images/entries/81480226-42fbc500-91f6-11ea-91fd-3d430693d551.webp)

Tę funkcję sfinansował [Deltares](https://www.deltares.nl/en/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Przyciąganie do elementów siatki
Dodaje do API metodę przyciągania do elementów siatki.

Metoda zwraca położenie przyciągniętego punktu na najbliższym elemencie siatki :
- Dla wierzchołka położenie po przyciągnięciu jest położeniem tego wierzchołka
- Dla krawędzi położenie po przyciągnięciu jest rzutem punktu na krawędź lub końcem krawędzi, jeśli rzut wypada poza nią
- Dla ściany położenie po przyciągnięciu jest centroidem tej ściany

Zwracane położenie jest wyrażone we współrzędnych mapy.

![obraz32](images/entries/f11b278c71fecee8445ff29077bfddef543b564d.gif)

Tę funkcję sfinansował [Deltares](https://www.deltares.nl/en/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Zmienna szerokość i kolor siatki 1D
Ta funkcja zapewnia nowy sposób renderowania siatki 1D, w którym szerokość krawędzi może się zmieniać w zależności od wartości. Teraz szerokość i kolor zmieniają się więc w zależności od wartości na krawędziach lub w wierzchołkach.

Użytkownik może skonfigurować renderowanie, określając minimalną i maksymalną wartość oraz minimalną i maksymalną szerokość.

W przypadku koloru użytkownik może zdefiniować moduł cieniowania oparty na palecie kolorów (tak jak dla siatki 2D i rastra).

Na potrzeby tego nowego sposobu renderowania wprowadzono nowe klasy ogólnego przeznaczenia, które można by wykorzystać poza mechanizmem obsługi siatek.

![obraz33](images/entries/80013358-bb475400-849c-11ea-95c8-71b04382a927.gif)

Tę funkcję sfinansował [Deltares](https://www.deltares.nl/en/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Obsługa wielu siatek (od MDAL 0.5.91)
Oprócz aktualizacji do MDAL 0.5.91 ta funkcja umożliwia wczytanie kilku siatek z jednego pliku.

Plik jest analizowany i otwierane jest okno dialogowe podwarstw, według tej samej logiki co w przypadku warstw wektorowych lub rastrowych.

![obraz34](images/entries/78789841-b1413380-797b-11ea-9c7b-f31cb9756809.gif)

Tę funkcję sfinansował [Deltares](https://www.deltares.nl/en/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Integracja warstwy siatki z mechanizmem obsługi czasu w QGIS
![obraz35](images/entries/77872855-31e29000-7216-11ea-80fb-82e351dbb4a2.gif)
#### Obsługa czasu w warstwie siatki
Czas w warstwie siatki określają :
- Czas odniesienia podany w danych, w projekcie lub przez użytkownika
- Z każdym zestawem danych powiązane są czasy względne
- Zakres czasowy wyznaczają pierwszy i ostatni czas ze wszystkich zestawów danych

```
    Reference time :          AT
    Dataset 1 time            o---RT------RT-----RT-----------RT
    Dataset 2 time            o-------RT------RT--------RT
    Dataset 3 time            o--------------------------RT-------RT------RT
    Time extent of layer      o----<---------------------------------------->

    -  AT : absolute time (QDateTime)
    -  RT : relative time (qint64)
```
Klasa **QgsMeshDataprovidertemporalCapabilities** przechowuje czas odniesienia podany w danych oraz wszystkie czasy względne zestawu danych. Klasa ta może zwrócić indeks zestawu danych na podstawie indeksu grupy zestawów danych i czasu względnego liczonego od czasu odniesienia. Czas odniesienia (który może się różnić od czasu odniesienia dostawcy danych) oraz bezwzględny zakres czasowy są przechowywane w klasie **QgsMeshTemporalProperties**

Ustawienia czasowe w widżecie właściwości obejmują tylko czas odniesienia i jednostkę czasu dostawcy danych: ![obraz36](images/entries/77871643-bf23e580-7212-11ea-9b92-82c906c19c22.webp)

Domyślny czas odniesienia warstwy jest ustalany następująco (według priorytetu):
- Na podstawie danych od dostawcy, jeśli czas odniesienia jest w nich określony
- Na podstawie projektu, jeśli określono w nim czas odniesienia
- Na podstawie bieżącej daty z godziną 00h00

Użytkownik może go zmienić, jeśli chce.
#### Zasada renderowania
Moduły renderujące 2D i 3D pobierają z warstwy indeks aktywnego zestawu danych na podstawie zakresu czasu zapisanego w `QgsContextRenderer` i w `Qgs3DMapSettings` : Czas względny jest obliczany jako różnica między zakresem czasu w `QgsContextRenderer` a czasem odniesienia zapisanym przez `QgsMeshTemporalProperties`. Indeks zestawu danych pochodzi z `QgsMeshDataproviderTemporalCapabilities`, który przyporządkowuje czasowi względnemu indeks zestawu danych.

Dane są pobierane od dostawcy na podstawie indeksu zestawu danych.
#### Statyczny zestaw danych
Można również ustawić statyczny zestaw danych, czyli wybrać zestaw, który będzie renderowany niezależnie od kontrolera czasu QGIS. W tym celu użytkownik może zaznaczyć pole wyboru u dołu strony ustawień czasowych w widżecie właściwości: ![obraz37](images/entries/77871772-20e44f80-7213-11ea-8988-a51ec78c1320.webp) Na razie, ponieważ było to prostsze do zaimplementowania i pozwala bezpośrednio wybrać wymagany zestaw danych, użytkownik może niezależnie wybrać zestaw danych skalarnych i zestaw danych wektorowych z pól kombi zawierających czas powiązany z każdym zestawem (czas względny dla danych bez czasu odniesienia). W razie potrzeby można by zaimplementować jeden wspólny czas, ale mogłoby to prowadzić do niespójnych wyników w przypadku niezsynchronizowanych zestawów danych. Ustawienia statycznego zestawu danych znajdują się na stronie ustawień czasowych, ale w razie potrzeby można je łatwo przenieść na stronę źródła.

Tę funkcję sfinansowała firma [Lutra Consulting](https://www.lutraconsulting.co.uk)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Przepróbkowanie wartości z wierzchołków na ściany
Przepróbkowanie jest dostępne dla zestawów danych zdefiniowanych na ścianach, np. wartość w wierzchołkach jest obliczana na podstawie wartości na ścianach.

Ta funkcja umożliwia przepróbkowanie wartości z wierzchołków na ściany metodą średniej z sąsiedztwa.

Domyślną metodą przepróbkowania z wierzchołków na ściany jest \"brak\", a ze ścian na wierzchołki — \"średnia z sąsiedztwa\". Dzięki temu domyślne renderowanie jest zawsze wygładzone. ![obraz38](images/entries/77320848-acc41c00-6ce7-11ea-85af-2bff553ecbb5.gif)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Kolorowanie zestawu danych wektorowych siatki za pomocą modułu cieniującego z paletą kolorów
Ta funkcja pozwala użytkownikowi kolorować zestaw danych wektorowych warstwy siatki (strzałki, linie prądu, ślady) za pomocą modułu cieniującego z paletą kolorów, w zależności od długości wektora.

![obraz39](images/entries/77156534-ed1c6380-6a75-11ea-8b97-a13d3ea27ede.webp)

![obraz40](images/entries/77156669-2c4ab480-6a76-11ea-9209-d0144fbfc3f0.webp)

![obraz41](images/entries/77156736-5bf9bc80-6a76-11ea-827b-bb55ce52b814.webp)

Tę funkcję sfinansował [Deltares](https://www.deltares.nl/en/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Zapisywanie stylu warstwy siatki
Ta funkcja dodaje możliwość zapisywania stylu warstwy siatki w pliku qml, tak jak w przypadku warstw wektorowych i rastrowych.

Zmiana ta obejmuje również przebudowę menu stylu we właściwościach warstw rastrowych i wektorowych. ![obraz42](images/entries/76421493-1fdda200-637a-11ea-9e4b-71a596b18dd9.webp)

Tę funkcję sfinansowała firma [Artelia Group](https://www.arteliagroup.com/en)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Funkcja: Moduł renderujący siatki 1D
Aktualizacja do [MDAL 0.5.90](https://github.com/lutraconsulting/MDAL/releases/tag/0.5.90)

Wstępna implementacja [obsługi elementów 1D w warstwach siatki](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/164)

Siatki 1D składają się z wierzchołków i krawędzi. Krawędź łączy dwa wierzchołki i może mieć przypisane dane (skalary lub wektory). Sieć siatki 1D można wykorzystać na przykład do modelowania miejskiego systemu odwadniania.

W zakładce szkieletu siatki dostępne są nowe ustawienia wyświetlania siatki 1D (krawędzi) ![obraz43](images/entries/75885078-2aea7c80-5e26-11ea-8435-eef74afce7b7.webp)

Również dla danych na siatce 1D (na krawędziach lub w wierzchołkach) dostępne są nowe ustawienia w zakładce warstwic

![obraz44](images/entries/75885122-3b9af280-5e26-11ea-96a3-f4a4e48c040e.webp)

Należy pamiętać, że nie wszystkie funkcje dostępne dla siatek 2D są tu dostępne, w szczególności
- Obsługa siatek 1D w kalkulatorze siatki
- Renderowanie siatek 1D w 3D
- Identyfikacja i wykresy w Crayfish (zostaną dodane później w kolejnym PR)

Niektóre funkcje nie są potrzebne w przypadku siatek 1D, w szczególności
- Eksport warstwic siatki

Tę funkcję opracował [Peter Petrik](https://api.github.com/users/PeterPetrik)
### Funkcja: Uproszczenie siatki
Ponieważ warstwa siatki może zawierać miliony trójkątów, renderowanie może być bardzo powolne, zwłaszcza że w widoku wyświetlane są wszystkie trójkąty, nawet gdy są zbyt małe, by można je było dostrzec.

W takich sytuacjach funkcja ta umożliwia uproszczenie siatki. W wyniku uproszczenia powstaje jedna lub więcej uproszczonych siatek reprezentujących poziomy szczegółowości. Podczas renderowania siatki wybierany jest odpowiedni poziom szczegółowości, aby dostosować renderowanie do widoku.

Nowa zakładka w widżecie właściwości warstwy siatki pozwala użytkownikowi zmieniać ustawienia :
- Współczynnik redukcji służy do upraszczania siatki; liczba trójkątów na każdym poziomie szczegółowości jest w przybliżeniu równa liczbie trójkątów na poprzednim poziomie szczegółowości podzielonej przez współczynnik redukcji
- Maksymalna rozdzielczość siatki: jest to średni rozmiar (w pikselach) trójkątów, które mogą być wyświetlane; jeśli średni rozmiar siatki jest mniejszy od tej wartości, wyświetlana jest siatka o niższym poziomie szczegółowości, tj. siatka o średnim rozmiarze nieznacznie większym od maksymalnej rozdzielczości siatki.

![obraz45](images/entries/74750757-9e936380-5242-11ea-98cf-a0e3e6694831.webp)

Ta funkcja pozwala przyspieszyć renderowanie, co pokazują poniższe tabele (wyniki w milisekundach): ![obraz46](images/entries/74750903-d69aa680-5242-11ea-9be3-0af7b2beacaf.webp)

Demonstracja GIF przed zmianą: ![obraz47](images/entries/74751034-0cd82600-5243-11ea-8a02-de78a337f299.gif)

Po zmianie: ![obraz48](images/entries/74751042-12357080-5243-11ea-80cb-2a3217d03a78.gif)

Tę funkcję sfinansowało [BMT](https://www.bmt.org/)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
## Funkcje 3D
### Funkcja: Strzałki w renderowaniu 3D zestawu danych warstwy siatki
Ta funkcja dodaje opcję wyświetlania strzałek na obiekcie 3D zestawu danych warstwy siatki, na podstawie wektorowego zestawu danych.

Do renderowania strzałek używany jest zestaw danych wybrany do renderowania wektorów w widoku 2D.

Podobnie kolor strzałek określa się w ustawieniach renderowania 2D wektorowego zestawu danych.

W ustawieniach 3D użytkownik może określić odstępy między strzałkami oraz to, czy ich rozmiar jest stały, czy skalowany według wartości wektora.

To ustawienie odstępów określa również maksymalny rozmiar strzałek, ponieważ strzałki nie mogą na siebie nachodzić. ![obraz49](images/entries/76225819-6a80e200-61f3-11ea-88da-43e70c358530.webp)

Tę funkcję opracował [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
## Układy wydruku
### Funkcja: Ustawienia czasowe elementów mapy w układzie
Ta funkcja dodaje do widżetu elementu mapy w układzie zwijaną sekcję, która umożliwia użytkownikom włączenie i ustawienie zakresu czasowego używanego podczas renderowania zawartości mapy.

Wartości początkowej i końcowej daty i czasu mogą być oparte na danych, co przydaje się w połączeniu z obiektami atlasu.

![obraz50](images/entries/265d07738c1cec8a398ce5503330a520f98d4526.gif)

Tę funkcję sfinansowało iMHere Asia

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Funkcja: Możliwość sortowania tabeli atrybutów według pola niewyświetlanego w tabeli
Zamiast jednego modelu danych dla kolumn wyświetlanych i kolumn używanych do sortowania stosowane są teraz dwa modele danych. Korzystają one z tego samego API / tej samej klasy bazowej, ponieważ są bardzo podobne.

Tę funkcję opracował [Denis Rouzaud](https://api.github.com/users/3nids)
### Funkcja: Sterowanie podziałem legendy warstwy osobno dla każdej warstwy
Umożliwia to użytkownikom ręczne zastąpienie domyślnego ustawienia legendy \"Podziel warstwy\" osobno dla każdej warstwy przez dwukrotne kliknięcie warstwy w panelu legendy układu i wybranie, czy ta warstwa:
- Stosuje domyślne ustawienie podziału legendy
- Może ZAWSZE być dzielona na wiele kolumn (niezależnie od ustawienia legendy)

lub
- NIGDY nie może być dzielona na wiele kolumn (niezależnie od ustawienia legendy)

Sponsor: SLYR

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Dostosowywanie symboli podziałów głównych i pomocniczych niezależnie od symbolu linii poziomej podziałki kreskowej
Umożliwia nadawanie symbolom podziałów głównych i pomocniczych innego stylu niż symbolowi linii poziomej w podziałce kreskowej

Sponsor: SLYR

Rozwija efekty ciężkiej pracy wykonanej przez \@agiudiceandrea!

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Możliwość zastąpienia domyślnego symbolu węzła legendy
Umożliwia użytkownikom opcjonalne dostosowanie wyglądu symbolu węzła legendy, np. zmianę kolorów lub rozmiarów symboli, aby uzyskać bardziej \"reprezentatywny\" kształt symbolu w legendzie w porównaniu z rzeczywistym wyglądem odpowiadających mu obiektów na mapie.

Przydaje się to do zwiększania szerokości symboli lub ręcznego dostosowywania kolorów symboli półprzezroczystych, tak aby kolory odzwierciedlały rzeczywisty wygląd symboli renderowanych na tle treści mapy. Można też dostosować odstęp/przesunięcie znaczników w liniach ze znacznikami, tak aby znaczniki były estetycznie rozmieszczone w obrębie kształtu symbolu w legendzie.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Ręczne wstawianie podziałów kolumn w legendach
Dodaje opcję wstawienia podziału kolumny przed konfigurowanym elementem legendy, co powoduje przeniesienie go do nowej kolumny.

Umożliwia użytkownikowi kontrolowanie zawartości kolumn w przypadkach, gdy automatyczne generowanie kolumn nie daje pożądanych wyników.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Podziały pomocnicze w segmentach prawej części podziałki kreskowej
Dodaje możliwość tworzenia podziałów pomocniczych w segmentach znajdujących się w prawej części podziałki kreskowej.

Linia z kreskami w górę ![obraz51](images/entries/80860629-47116b00-8c69-11ea-83d8-61f27cb77e68.webp)

Linia z kreskami pośrodku ![obraz52](images/entries/80860663-6c9e7480-8c69-11ea-94a3-8d0e8544867d.webp)

Linia z kreskami w dół ![obraz53](images/entries/80860675-7b852700-8c69-11ea-984d-584eff1e3c95.webp)

Właściwości elementu podziałki - grupa Segmenty ![obraz54](images/entries/81009703-653bbe80-8e55-11ea-9286-4850b32edb23.webp)

Zachowanie segmentów po lewej stronie podziałki pozostaje bez zmian.

Tę funkcję opracował [Andrea Giudiceandrea](https://api.github.com/users/agiudiceandrea)
### Funkcja: Możliwość nadpisywania rozmiaru kształtu symbolu dla poszczególnych elementów legendy
Pozwala użytkownikom zmieniać rozmiar kształtu symbolu dla poszczególnych węzłów legendy przez dwukrotne kliknięcie węzła

Szerokość i wysokość można zmieniać niezależnie. Jeśli nie ustawiono własnej wartości danego wymiaru, węzeł używa domyślnej szerokości lub wysokości.

Sponsorem jest SLYR ![obraz55](images/entries/80325577-0edce780-8879-11ea-82bd-8f323a4c68ab.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Możliwość regulacji odstępu w poziomie przed grupami/podgrupami/symbolami legendy
Umożliwia elastyczne \"zagnieżdżanie\" grup/podgrup/symboli legendy i daje znacznie większą kontrolę nad rozmieszczeniem elementów legendy.

Sponsor: SLYR

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Zarządzanie kształtami symboli legendy w menedżerze stylów
Ta aktualizacja kończy ostatnie prace nad dostosowywaniem kształtów symboli legendy, dodając do menedżera stylów obsługę własnych kształtów symboli legendy!

Teraz potrzebujemy już tylko naprawdę ładnego zestawu domyślnych kształtów do dołączenia do programu!!

![obraz56](images/entries/79927419-0c4a4e80-8483-11ea-9b87-7ed8b393d349.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Możliwość konfigurowania kształtów symboli legendy przez dwukrotne kliknięcie jej elementów
Pozwala użytkownikom ustawiać własne kształty symboli dla elementów legendy przez wprowadzenie ciągu znaków WKT opisującego geometrię kształtu.

Sponsor: SLYR

![obraz57](images/entries/79714030-ea31be80-8312-11ea-8b6f-f40e3eea04b1.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Obsługa wklejania obrazów bezpośrednio do układów
Osadza wklejony obraz w układzie.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Synchronizacja obrotu elementów znaczników z mapami
Umożliwia to tworzenie strzałek północy z symboli znaczników i udostępnia te same ustawienia co w przypadku elementów obrazów pełniących funkcję strzałek północy.

Gdy znacznik pełni funkcję strzałki północy, obrót mapy jest DODAWANY do istniejącego obrotu symbolu znacznika (np. jeśli trzeba obrócić znacznik trójkąta o 90%, aby wskazywał pionowo w górę, nadal będzie on prawidłowo działać w trybie strzałki północy!)

![obraz58](images/entries/78468312-2c2b0400-775a-11ea-926e-2acf7ec15aa4.webp)

Sponsor: SLYR

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Nowy typ elementu dla symboli znaczników
Umożliwia umieszczanie symboli znaczników bezpośrednio w układach, np. w celu ręcznego rozmieszczania znaczników na elemencie mapy lub tworzenia zaawansowanych, niestandardowych legend.

Wcześniej wymagało to obejść, np. rysowania prostokątów z użyciem symboli wypełnienia centroidem. Znacznie wygodniej mieć przeznaczony do tego typ elementu, który pozwala na bardziej szczegółowe dostosowanie ustawień (już wkrótce!)

Sponsor: SLYR

![obraz59](images/entries/78419618-c885d580-768a-11ea-959a-8459e19e05df.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Importowanie zawartości ze schowka do elementów tabeli stałej
Do edytora tabel QGIS dodano nową funkcję importowania zawartości ze schowka, aby umożliwić szybszą edycję i tworzenie elementów tabeli stałej w układzie.

![obraz60](images/entries/e7f2b64e48b0726bc03e2d4fa9424feabde1808d.gif)

Tę funkcję sfinansowało iMHere Asia

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Funkcja: Dodano styl formatowania liczb \"ułamek\"
Ten styl przedstawia liczby dziesiętne jako ułamki zwykłe, np. \"3/4\" zamiast 0.75.

Ustawienia obejmują użycie znaków Unicode w indeksie górnym i dolnym dla estetyczniejszej typografii, np. ¹⁷/₂₃ (jest to tryb domyślny; wyłączenie tej opcji powoduje użycie formatu \"17/23\"). Dostępna jest też opcja używania specjalnych znaków Unicode dla określonych ułamków (jeśli istnieje odpowiedni znak Unicode), np. ½ lub ¾.

Pozwala to tworzyć podziałki z odległościami wyrażonymi w postaci ułamków, np. 0 \-\-\-\-- ½ \-\-\-\-- 1 km (zamiast 0 \-\-\-\-\-- 0.5 \-\-\-\-\-- 1km)

Sponsor: SLYR

![obraz61](images/entries/77267662-0c71f580-6cef-11ea-9956-917e1d6ef496.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Dodano style podziałki \"linia schodkowa\" i \"pusty\"
Dodano dwa nowe style podziałki (dostępne w ArcMap, ale wcześniej niemożliwe do odtworzenia w QGIS)

Styl linii schodkowej:

![obraz62](images/entries/77247015-c1b59680-6c78-11ea-92a9-7bbb2ba8638a.webp)

Styl pusty (zwany też \"południowoafrykańskim\"):

![obraz63](images/entries/77247024-dc880b00-6c78-11ea-827a-344645cec248.webp)

Sponsor: SLYR

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Ustawianie stylu linii podziałki za pomocą standardowych symboli linii QGIS
Zamiast dotychczasowych ustawień koloru, szerokości i stylu zakończenia linii podziałki udostępniamy teraz pełny symbol linii, co pozwala na bardziej zaawansowaną stylizację.

Uporządkowano też nieco kod.

Sponsor: SLYR

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Przebudowa interfejsu i zmiana zachowania elementu obrazu
Dodaje możliwość jawnego wyboru między źródłem obrazu SVG a rastrowym, co pozwala nam uporządkować panel konfiguracji obrazów w układzie przez ukrycie ustawień, które nie mają zastosowania do danego źródła obrazu. Pozwala nam też:
- Ponownie wykorzystać standardowy widżet drzewa wyboru SVG, który wczytuje obrazy w wątku działającym w tle
- Wykorzystać standardowe pole edycyjne do wyboru plików SVG i obrazów, które obsługuje metodę „przeciągnij i upuść” oraz udostępnia ustawienia osadzania obrazów i łączenia ze źródłami internetowymi

Ostatecznie motywacją do tych zmian jest chęć umożliwienia użytkownikom osadzania obrazów w układach i szablonach układów

Sponsor: SLYR

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Sterowanie układem współrzędnych za pomocą zmiennej
Pozwala to sterować układem współrzędnych mapy za pomocą zmiennej.

![obraz64](images/entries/74844265-348ac500-52fb-11ea-9198-78f4f9022ac1.webp)

Powiązane z #34547

Tę funkcję opracował [Alex](https://api.github.com/users/roya0045)
## Wyrażenia
### Funkcja: Nowe wyrażenia
- `ascii`
- `make_interval` Umożliwia bezpośrednie tworzenie wartości interwału z wartości lat/miesięcy/tygodni/dni/godzin/minut/sekund, bez konieczności wcześniejszego tworzenia tekstowej reprezentacji interwału
- `maptip`
- `layer_property('distance_units')`
- `display_expression`
- `eval_template`
- `make_date`
- `make_time`
- `make_datetime`
- `close_line`
- `is_multipart`
- minimalne i maksymalne wartości Z i M geometrii
- `@frame_number`
- `@frame_rate`
- `@frame_duration`
- `@map_start_time` Początek zakresu czasowego mapy (jako wartość daty i czasu)
- `@map_end_time` Koniec zakresu czasowego mapy (jako wartość daty i czasu)
- `@map_interval:` Czas trwania zakresu czasowego mapy (jako wartość interwału)
- `@animation_start_time`
- `@animation_end_time`

Tę funkcję opracowali Etienne Trimaille, Jan Caha, Julien Monticolo i Nyall Dawson
### Funkcja: Przeglądarka obiektów do podglądu w kreatorze wyrażeń
Dodano przeglądarkę obiektów do kreatora wyrażeń, aby można było przeglądać obiekty i sprawdzać wynik wyrażenia ![obraz65](images/entries/80604352-e6e4b400-8a31-11ea-8f3b-8c864e124c78.webp)

Dodano nowy widżet: `QgsFeaturePickerWidget`. Na razie jest to proste pole kombi (ale dziedziczy po widżecie, więc później możemy dodać przycisk wyboru na mapie). Działa tak samo jak pole w widżecie odwołania do relacji (edytowalne pole kombi).

Opiera się na tym samym modelu bazowym (`QgsFeatureFilterModel`). Nowa klasa abstrakcyjna `QgsFeaturePickerModelBase` skupia logikę, a nowy model nosi nazwę `QgsFeaturePickerModel`. Zasadniczo `QgsFeaturePickerModel` używa identyfikatora obiektu do identyfikacji obiektów, podczas gdy `QgsFeatureFilterModel` używa listy atrybutów (kluczy obcych relacji). Porządkuje to nieco dotychczasowy model, który był dość\...nieuporządkowany.

Na marginesie: próbowałem użyć szablonów w `QgsFeaturePickerModelBase`, ale ponieważ szablonów nie można łączyć z Q_OBJECT, alternatywne rozwiązania wydawały się prowadzić do mniej czytelnego kodu.

Dodano testy.

Prace sponsorowała **szwajcarska grupa użytkowników QGIS**!

Tę funkcję opracował [Denis Rouzaud](https://api.github.com/users/3nids)
### Nowość: Możliwość usuwania własnych funkcji
Dodano przycisk usuwania na zakładce Edytor funkcji w oknie dialogowym kreatora wyrażeń, aby umożliwić usuwanie funkcji użytkownika z QGIS bez konieczności przechodzenia do katalogu profilu użytkownika.

Autorem tej funkcji jest [Alexander Bruy](https://api.github.com/users/alexbruy)
### Nowość: Możliwość edycji, importu i eksportu wyrażeń użytkownika
Dodano nowy przycisk umożliwiający edycję zapisanych wyrażeń. Jest aktywny tylko wtedy, gdy w drzewie wyrażeń wybrano wyrażenie użytkownika. Po naciśnięciu otwiera okno umożliwiające edycję aktualnie wybranego wyrażenia użytkownika. Zmiana etykiety wyrażenia tworzy kopię istniejącego wyrażenia. [Demonstracja](https://imgur.com/w3UEOoR)

**Import/Eksport**

Dodano nowy przycisk z menu, który umożliwia import wyrażeń użytkownika z pliku JSON i ich eksport do pliku JSON. Kliknięcie dowolnej z pozycji menu otwiera okno wyboru źródłowego lub docelowego pliku JSON z wyrażeniami. W przypadku konfliktu etykiet dodatkowe okno dialogowe pyta, jak postąpić — nadpisać czy pominąć bieżące wyrażenie. [Demonstracja importu i eksportu](https://imgur.com/0eiaFfu)

Tę funkcję opracował [Ivan Ivanov](https://api.github.com/users/suricactus)
## Wektoryzacja
### Funkcja: Wydzielony tryb unikania przecięć/nakładania się geometrii
Ta wersja QGIS wprowadza nowe ustawienie: wydzielony tryb unikania przecięć/nakładania się geometrii podczas digitalizacji obiektów.

| Dostępne są trzy tryby:

|

Zezwalaj na przecięcia/nakładanie się

|

Unikaj przecięć/nakładania się na aktywnej warstwie

|

Unikaj przecięć/nakładania się na warstwach z listy zdefiniowanej przez użytkownika.

|

Listę warstw dla trzeciego trybu użytkownik ustawia za pomocą widżetów zaawansowanej konfiguracji przyciągania.

![obraz66](images/entries/caa646295d6f1cf6297864810637e9f8ceddc102.webp)

Tę funkcję sfinansowano dzięki [OpenGIS.ch](http://www.opengis.ch/)

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Funkcja: Nowe tryby przyciągania: centroid i środek odcinka (punkt środkowy)
Ta funkcja ma na celu ulepszenie [trybów przyciągania w QGIS](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/107), tak aby praca z nimi bardziej przypominała korzystanie z narzędzi CAD.

Dodaje dwa nowe tryby: przyciąganie do środka geometrii (centroidu) i do środka segmentu.

Aby umożliwić wybór tych nowych trybów, można teraz wybierać kilka trybów przyciągania jednocześnie.

![obraz67](images/entries/71798125-35201280-3051-11ea-959d-a5897ca3391a.webp)

Kolejność priorytetów przyciągania jest następująca: - Wierzchołek, przecięcie - Środek segmentu - Centroid - Krawędź - Obszar

![obraz68](images/entries/71799417-7e726100-3055-11ea-8e07-3792dbc741c2.gif)

Sponsorzy: grupa Qwat / miasto Lozanna ( \@ponceta \@dsavary ) / Oslandia i trochę wolnego czasu

Funkcja została opracowana przez [lbartoletti](https://api.github.com/users/lbartoletti)
### Funkcja: Przyciąganie do aktualnie digitalizowanego obiektu
Przyciąganie działa teraz także dla aktualnie digitalizowanego obiektu. Tę opcję włącza się i wyłącza nowym przyciskiem na pasku narzędzi przyciągania.

Daje to bardzo przydatne możliwości edycji podobne do tych w narzędziach CAD, takie jak zamykanie obiektów pod kątem 90° czy precyzyjne wyrównywanie segmentów wewnątrz obiektu. Praca jest bardzo wydajna, gdy przywyknie się do używania skrótu alt+a do blokowania kąta.

![obraz69](images/entries/81065380-a37bc100-8edb-11ea-8aed-6fd52d843a26.gif)

Funkcja została sfinansowana przez kanton Solura i kraj związkowy Vorarlberg

Tę funkcję opracował [Olivier Dalang](https://api.github.com/users/olivierdalang)
### Funkcja: Trasowanie obsługuje teraz geometrie krzywoliniowe
Narzędzie trasowania tworzy teraz geometrie krzywoliniowe podczas pracy na warstwie obsługującej takie geometrie.

![obraz70](images/entries/79769829-e3b04080-832c-11ea-9029-981e3a3ecf1b.gif)

Obsługa ta jest nadal eksperymentalna, więc tę funkcję trzeba włączyć w ustawieniach digitalizacji.

Tę funkcję sfinansowały ecoptima i Planteam

Tę funkcję opracował [Olivier Dalang (OPENGIS.ch)](https://api.github.com/users/olivierdalang)
## Formularze i widżety
### Funkcja: Możliwość edycji linków w widżecie pliku
W formularzu można teraz edytować linki w widżecie pliku (gdy widżet nie jest w trybie tylko do odczytu).

![obraz71](images/entries/81038564-bcb64a80-8ea6-11ea-8289-46340dee9a88.gif)

Sponsor: szwajcarska grupa użytkowników QGIS

Tę funkcję opracował [Denis Rouzaud](https://api.github.com/users/3nids)
### Funkcja: Etykiety (aliasy) sterowane wyrażeniami
Ta nowa funkcja umożliwia wyznaczanie treści etykiet formularza (aliasów) w kontekście formularza.

![obraz72](images/entries/78998144-46912300-7b48-11ea-9fbf-232d11fbeff6.webp)

![obraz73](images/entries/78904645-26486200-7a7d-11ea-84b0-b9e96c0c9797.gif)

Tę funkcję sfinansowała [ARPA Piemonte](http://www.arpa.piemonte.it/)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it)
### Funkcja: Dodawanie opisu do widżetu relacji wartości
Dodaje opcję przypisania opisu do każdej wartości w widżecie relacji wartości. Opis będzie wyświetlany jako podpowiedź

Prosimy wybaczyć użycie różnych języków w filmie demonstracyjnym.

![obraz74](images/entries/76538031-f195ba80-647e-11ea-9a41-271576e315bc.gif)

Tę funkcję opracował [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Funkcja: Nowy widżet nazwy tabeli bazy danych
W QGIS dodano nowy widżet do wyboru nowej tabeli w ramach istniejącego połączenia DB:

![obraz75](images/entries/76504669-70233580-6448-11ea-9194-173ae0d344ce.gif)

Tę funkcję opracował [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funkcja: Pobieranie bieżących wartości formularza nadrzędnego w formularzach potomnych
Ta funkcja dodaje możliwość używania bieżących wartości z formularza \"nadrzędnego\" w wyrażeniach filtrujących (na razie tylko w widżetach relacji wartości: do stosowania w filtrach kaskadowych).

Dodano nowy zakres \"parentForm\" oraz nowy zestaw funkcji i zmiennych umożliwiających dostęp do elementu nadrzędnego z poziomu osadzonego formularza potomnego. Nowe funkcje i zmienne wzorowano na istniejących \"current_value\", \"current_feature\" itp.

Nowe funkcje i zmienne są również dostępne, gdy formularz nadrzędny jest otwierany dla nowego obiektu (niezapisanego, nieumieszczonego w buforze), co ułatwia tworzenie filtrów kaskadowych opartych na wartościach elementu nadrzędnego podczas dodawania obiektów potomnych z niezapisanego formularza nadrzędnego.
### Przykład
![obraz76](images/entries/75692656-28f9af80-5ca6-11ea-8dd6-9a4bf454f5b7.gif)
### Nowe funkcje i zmienne
![obraz77](images/entries/75693398-2ba8d480-5ca7-11ea-8be0-9643f8841c89.webp) ![obraz78](images/entries/75693402-2cda0180-5ca7-11ea-9d65-f0c00e26180e.webp) ![obraz79](images/entries/75693404-2d729800-5ca7-11ea-889d-5aa73bc131ce.webp)

Sfinansowane przez: **ARPA Piemonte**

Tę funkcję sfinansowała [ARPA Piemonte](http://www.arpa.piemonte.it/)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it)
### Funkcja: Widżet relacji: dodanie pola wyboru do ukrywania przycisku zapisu zmian w obiektach potomnych
Jest to bardzo przydatne w osadzonych formularzach.

Sfinansowane przez: **ARPA Piemonte**

![obraz80](images/entries/75524592-82e04800-5a0e-11ea-9333-461a0d02a1c0.webp)

Tę funkcję sfinansowała [ARPA Piemonte](http://www.arpa.piemonte.it/)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it)
### Funkcja: Wymuszenie blokowania wyskakującego formularza w widżecie relacji
Dodaje w konfiguracji widżetu relacji opcję blokowania otwierania wyskakującego formularza podczas dodawania nowych obiektów w kontekście osadzonego formularza.

Ta opcja nadpisuje ustawienie na poziomie formularza (którego działanie może nadal być pożądane, gdy formularz jest używany samodzielnie).

![obraz81](images/entries/75249972-9786cb00-57d7-11ea-8100-3426d32831db.webp)

Uwaga: ostateczna etykieta to **Wymuś ukrycie formularza przy dodawaniu obiektu**

Tę funkcję sfinansowała [ARPA Piemonte](http://www.arpa.piemonte.it/)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it)
## Legenda warstwy
### Funkcja: Dodano polecenie przenoszenia na dół w menu kontekstowym drzewa warstw
Opcja *Przenieś na górę* ułatwiła przenoszenie warstw w dużych projektach, ale nadal trzeba było ręcznie przenosić mapy podkładowe na dół listy warstw, co było uciążliwe w rozbudowanych drzewach warstw. Ta funkcja dodaje do menu kontekstowego drzewa warstw opcję *Przenieś na dół*, która działa tak samo jak Przenieś na górę.

Tę funkcję opracował [uclaros](https://api.github.com/users/uclaros)
### Funkcja: Przycisk Dodaj grupę działa jak Grupuj zaznaczone, gdy liczba zaznaczonych warstw \>= 2
Gdy zaznaczona jest więcej niż jedna warstwa, a użytkownik naciśnie przycisk *Dodaj grupę*, powstaje nowa grupa, do której trafiają też zaznaczone warstwy! ![obraz82](images/entries/76710403-f624d200-670f-11ea-9a41-13420c7940e3.gif)

Tę funkcję opracował [uclaros](https://api.github.com/users/uclaros)
### Funkcja: Możliwość zmiany nazwy bieżącego motywu mapy
Dodano możliwość zmiany nazwy motywu mapy z rozwijanego menu motywów mapy.

![obraz83](images/entries/78195435-e29f9800-747f-11ea-95d2-604be58cf229-1.gif)

Tę funkcję opracował [Harrissou Sant-anna](https://api.github.com/users/DelazJ)
### Funkcja: Włączanie/wyłączanie WSZYSTKICH zaznaczonych warstw klawiszem \"Spacja\"
Przełączanie widoczności aktualnie zaznaczonych warstw lub grup za pomocą klawisza spacji: ![obraz84](images/entries/77874799-cff64a80-7256-11ea-974b-c4084d1e01ae.gif)

Tę funkcję opracował [Ivan Ivanov](https://github.com/suricactus)
## Narzędzia analizy
### Funkcja: Rejestrator ruchu sieciowego — więcej możliwości
Dodano kolejne przydatne narzędzia do rejestratora ruchu sieciowego:
- Kopiuj URL
- Kopiuj żądanie jako JSON
- Zapisz dziennik do pliku (po wyświetleniu użytkownikom wyraźnego ostrzeżenia, że dziennik może zawierać informacje wrażliwe i należy traktować go jako poufny)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Wbudowane narzędzie do rejestrowania ruchu sieciowego
To narzędzie, dostępne w nowym panelu \"narzędzia deweloperskie\" (F12), jest natywną wersją wtyczki do rejestrowania ruchu sieciowego autorstwa \@rduivenvoorde.

Wyświetla listę trwających i zakończonych żądań sieciowych wraz z mnóstwem przydatnych szczegółów, takich jak stan żądań i odpowiedzi, nagłówki, błędy, błędy konfiguracji SSL, przekroczenia limitu czasu, stan pamięci podręcznej itp.

Jest też dopracowane i oferuje wiele przydatnych możliwości, takich jak filtrowanie żądań według podciągów adresów URL i stanu. Można też kliknąć żądania prawym przyciskiem myszy, aby otworzyć adres URL w przeglądarce lub skopiować je jako polecenie cURL.

Dlaczego chcemy mieć to jako narzędzie natywne, a nie wtyczkę? Oto powody:
- Jest niezwykle przydatne, więc dobrze mieć je dostępne od razu po instalacji
- Przenosząc je do c++, możemy uruchomić proces rejestrowania znacznie wcześniej, niż jest to możliwe w przypadku wtyczki. Dzięki temu dziennik może zawierać dodatkowe informacje, takie jak żądania wysyłane przez inne wtyczki, zanim zostanie wczytana wtyczka do rejestrowania ruchu sieciowego (a także inne żądania wysyłane przez wbudowane funkcje, np. kanał aktualności)
- Wydajność wtyczki napisanej w Pythonie była nieustannym problemem. Choć jest to przeniesienie kodu niemal 1:1, wszystkie problemy z wydajnością zniknęły jak za dotknięciem czarodziejskiej różdżki. Klasy wykonują bardzo obciążające operacje na listach, co prawdopodobnie jest przyczyną słabej wydajności w Pythonie.

![obraz85](images/entries/77712469-95ef3380-701f-11ea-8fec-3eded258b4e9.gif)

Tę funkcję sfinansowała [Kanadyjska Służba Meteorologiczna](https://weather.gc.ca)

Tę funkcję opracował [Nyall Dawson (dla Kartoza)](https://api.github.com/users/nyalldawson)
## Processing
### Funkcja: Zestaw algorytmów generowania losowych rastrów
W ramach tej funkcji dodaliśmy obszerny zestaw algorytmów generowania rastrów z liczbami losowymi. Algorytmy te tworzą rastry z wartościami losowymi zgodnymi z określonymi rozkładami prawdopodobieństwa. Dostępne są następujące rozkłady:
1. Tworzenie losowej warstwy rastrowej (rozkład dwumianowy)
2. Tworzenie losowej warstwy rastrowej (rozkład wykładniczy)
3. Tworzenie losowej warstwy rastrowej (rozkład gamma)
4. Tworzenie losowej warstwy rastrowej (ujemny rozkład dwumianowy)
5. Tworzenie losowej warstwy rastrowej (rozkład normalny)
6. Tworzenie losowej warstwy rastrowej (rozkład Poissona)
7. Tworzenie losowej warstwy rastrowej (rozkład jednostajny)

![obraz86](images/entries/6304472935d29f8292cf24c7cb0198e95a4de137.webp)

Tę funkcję opracował [Clemens Raffler](https://api.github.com/users/root676)
### Nowość: Warstwa kafelków wektorowych - część 8 (zapis w module Przetwarzanie)
Ta funkcja umożliwia zapisywanie kafelków wektorowych w module Przetwarzanie. Jest to jedynie nakładka na istniejącą klasę QgsVectorTileWriter.

Nowe algorytmy w panelu Algorytmy przetwarzania:

![obraz87](images/entries/81117303-224a1b80-8f27-11ea-851d-f4271ce66ed3.webp)

Parametry algorytmu dla XYZ:

![obraz88](images/entries/81117371-4279da80-8f27-11ea-9d8b-bbe1c78d9bf1.webp)

Parametry algorytmu dla MBTiles:

![obraz89](images/entries/81117466-6ccb9800-8f27-11ea-85e7-9c9a1df87920.webp)

Lista warstw wejściowych:

![obraz90](images/entries/81117708-d6e43d00-8f27-11ea-866a-0c3bdbd97291.webp)

Szczegóły warstwy wejściowej:

![obraz91](images/entries/81117621-ae5c4300-8f27-11ea-993b-782d7de4a10e.webp)

Tę funkcję sfinansowała [społeczność QGIS](https://www.lutraconsulting.co.uk/crowdfunding/vectortile-qgis/)

Ta funkcja została opracowana przez [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Nowość: Nowy algorytm projektanta modeli do tworzenia gałęzi warunkowych
Ten algorytm umożliwia użytkownikom zdefiniowanie wielu warunków (za pomocą wyrażeń QGIS), które powodują wykonanie lub pominięcie odpowiadających im gałęzi modelu w zależności od wyniku obliczenia wyrażenia.

![obraz92](images/entries/79409609-b6d4f400-7fe1-11ea-8f7a-f42542f3fbfe.gif)

Tę funkcję sfinansował Andreas Neumann

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Nowość: Możliwość zmiany kolejności wejść modelu
Zamiast wymuszać niemal losową kolejność wejść modelu, ta funkcja udostępnia w oknie projektowania modelu nową opcję \"Zmień kolejność wejść modelu\", która pozwala użytkownikom dokładnie ustalić kolejność wejść wyświetlanych użytkownikom ich modelu.

Koniec z nielogiczną kolejnością, taką jak wyświetlanie wyboru pola przed wyborem warstwy, z której to pole pochodzi!

Sponsor: NaturalGIS

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Nowość: Odroczenie sprawdzania poprawności modelu
Zamiast wymagać, by wszystkie algorytmy potomne były od razu poprawne i miały prawidłowo wypełnione wszystkie parametry, ta funkcja odracza sprawdzanie poprawności modelu do chwili jego uruchomienia lub wywołania nowej akcji \"Sprawdź poprawność modelu\".

Częstym źródłem frustracji w narzędziu Projektowanie modelu w QGIS jest ciągłe wymaganie poprawności modeli, nawet tych, nad którymi praca jeszcze trwa. Oznacza to, że nie można dodać elementu do modelu i tylko częściowo uzupełnić jego ustawień --- trzeba od razu wypełnić wszystko. Jeśli w trakcie tej czynności zdasz sobie sprawę, że musisz wprowadzić zmianę w innym miejscu modelu, nie możesz tego zrobić bez anulowania i utraty wszystkich już skonfigurowanych ustawień.

Ta zmiana odracza sprawdzanie poprawności modelu do chwili jego uruchomienia. Modele mogą być tymczasowo niepoprawne (np. zawierać tylko częściowo skonfigurowane elementy algorytmów). Brakujące wymagane wartości można teraz uzupełnić na późniejszym etapie, bez utraty dotychczasowych ustawień. Po uruchomieniu niepoprawnego modelu użytkownik otrzymuje szczegółowe ostrzeżenie informujące o zmianach, które musi wprowadzić, aby dokończyć konfigurację modelu.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Dodano obsługę różnych typów danych rastrowych w algorytmie Utwórz warstwę rastrową o stałej wartości
W ramach tej funkcji dodaliśmy nowy zaawansowany parametr **OUTPUT_TYPE** do algorytmu *Utwórz warstwę rastrową o stałej wartości*. Za jego pomocą można teraz określić wyjściowy typ danych dla warstw rastrowych o stałej wartości.
- Bajt
- Liczba całkowita 16-bitowa
- Liczba całkowita 16-bitowa bez znaku
- Liczba całkowita 32-bitowa
- Liczba całkowita 32-bitowa bez znaku
- Liczba zmiennoprzecinkowa 32-bitowa
- Liczba zmiennoprzecinkowa 64-bitowa

![obraz93](images/entries/b7b0b73f7d48104cb49f33ed2d453a70d188cbd6.webp)

Tę funkcję opracował [Clemens Raffler](https://api.github.com/users/root676)
### Funkcja: Dodano algorytm zaokrąglania rastra
Dzięki temu nowemu algorytmowi przetwarzania QGIS może **zaokrąglać wartości rastra**.

Główną funkcją algorytmu jest standardowe zaokrąglanie zmiennoprzecinkowych wartości komórek w górę/do najbliższej liczby całkowitej/w dół lub zaokrąglanie do potęg podstawy *n* określonej przez użytkownika. Algorytm można stosować do rastrów wszystkich typów (nawet bajtowych/całkowitoliczbowych przy zaokrąglaniu do potęg n), a wynikowy raster zachowuje typ danych rastra wejściowego. Standardowe zaokrąglanie zmiennoprzecinkowe rastra całkowitoliczbowego spowoduje jego skopiowanie i wyświetlenie ostrzeżenia.

Przykład przedstawia raster wynikowy zaokrąglony do wielokrotności 10

![obraz94](images/entries/650983141141fc954abc96f79e5255e4634c5051.webp)

Tę funkcję opracował [Clemens Raffler](https://api.github.com/users/root676)
### Funkcja: Możliwość kopiowania/wycinania/wklejania elementów modelu
Ta funkcja umożliwia użytkownikom kopiowanie i wklejanie elementów modelu zarówno w obrębie tego samego modelu, jak i między różnymi modelami

![obraz95](images/entries/78641463-a099aa80-78f4-11ea-8c0b-c6b6b72f0e7d.gif)

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Możliwość dopisywania wyników przetwarzania do istniejących warstw
Podczas dopisywania wyników użytkownicy mają do dyspozycji panel mapowania pól, w którym mogą ręcznie określić, jak pola są przyporządkowywane do pól warstwy docelowej:

![obraz96](images/entries/78631098-b9976100-78de-11ea-8f18-f7c7473e0945.gif)

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Możliwość tworzenia ramek grupujących w modelach
Dodaje następujące funkcje do okna projektowania modelu:
- Możliwość dostosowania koloru poszczególnych komentarzy w modelu
- Możliwość tworzenia \"ramek grupujących\" w modelach, które wizualnie wskazują logicznie powiązane elementy modelu (np. \'Etapy przygotowania danych\', \'Etapy obliczania NDVI\', \... itd.). Użytkownicy mogą dostosować kolor i tytuł ramek grupujących.
- Możliwość przechodzenia bezpośrednio do ramek grupujących z menu Widok, co ułatwia poruszanie się po złożonych modelach.

![obraz97](images/entries/78090538-bba87e00-740d-11ea-9476-144163d8f1ca.gif)

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Przetwarzanie: wyświetlanie wartości wejściowych i wyjściowych algorytmów potomnych po uruchomieniu modelu w oknie projektowania modelu
Ilustracja wyjaśnia to najlepiej! Po uruchomieniu algorytmu w oknie projektowania modelu widzisz teraz wartości obliczone dla wejść i wyjść każdego algorytmu potomnego:

![obraz98](images/entries/77991113-5d749000-7366-11ea-986c-652f6e2229e7.webp)

Jest to bardzo przydatne przy debugowaniu modeli \-- znacznie wyraźniej widać przepływ wartości przez model.

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Dodanie algorytmu \"Zapisz dziennik do pliku\" do użytku w modelach
Ten algorytm zapisuje do pliku zawartość dziennika wykonania (aż do momentu w modelu, w którym wykonywany jest algorytm \'zapisz dziennik\').

Można go używać do automatycznego zapisywania dziennika debugowania podczas uruchamiania modeli, aby móc później do niego zajrzeć i zapewnić przejrzystość.

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Uruchamianie algorytmów bezpośrednio na źródłach bazodanowych (i innych źródłach niedyskowych) bez wcześniejszego wczytywania ich do projektów
Ta zmiana pozwala użytkownikom bezpośrednio przeglądać niedyskowe źródła warstw dla dowolnych wejść przetwarzania typu źródło obiektów. Umożliwia pobieranie tych danych wejściowych bezpośrednio z warstw postgres, sql server, oracle, wfs, afs itp., bez konieczności wcześniejszego wczytywania ich do projektu!

Aby to umożliwić, w pełni wykorzystujemy przeglądarkę QGIS:

![obraz99](images/entries/77508685-fca50d80-6eb6-11ea-8190-a447847f55d9.gif)

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Udostępnienie zaawansowanych ustawień dla poszczególnych źródeł obiektów wejściowych w przetwarzaniu
Ta funkcja udostępnia zaawansowane ustawienia dla poszczególnych źródeł obiektów, takie jak:
- Możliwość ograniczenia liczby obiektów odczytywanych ze źródła. (Przydatne podczas tworzenia modeli — można łatwo testować ich działanie na niewielkim podzbiorze warstwy wejściowej)
- Możliwość nadpisania globalnego ustawienia przetwarzania dotyczącego obsługi nieprawidłowych geometrii dla poszczególnych wejść. Teraz można bezpiecznie pozostawić domyślne ustawienie przetwarzania na ostrożnej wartości \"Zatrzymaj wykonywanie algorytmu, gdy geometria jest nieprawidłowa\", a jednocześnie łatwo tymczasowo nadpisać je dla jednego konkretnego wejścia!

![obraz100](images/entries/77395930-64dbec80-6dee-11ea-9590-b7fadcd242c1.gif)

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Przyciąganie do siatki dla modeli w modelarzu
Ta aktualizacja wprowadza dwie funkcje \"przyciągania\" w narzędziu Projektowanie modelu modułu przetwarzania:
1. Użytkownicy mogą wybrać nową opcję \"Włącz przyciąganie\" z menu Widok, dzięki czemu wszystkie operacje przesuwania lub zmiany rozmiaru komponentów będą automatycznie przyciągane do siatek
2. Po zaznaczeniu komponentów użytkownicy mogą wybrać Edycja -\> Przyciągnij zaznaczone komponenty do siatki, aby ręcznie przyciągnąć do siatki tylko te komponenty.

Dodatkowo dodałem przydatną akcję \"zaznacz wszystko\", która pozwala szybko zaznaczyć wszystkie komponenty modelu.

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Dodanie algorytmów \"Filtruj według typu geometrii\" i \"Filtruj według typu warstwy\" do modułu przetwarzania
Ta aktualizacja dodaje dwa nowe algorytmy do modułu przetwarzania:
- \"Filtruj według typu geometrii\": Ten algorytm filtruje obiekty według ich typu geometrii. Obiekty wejściowe będą kierowane do różnych wyjść w zależności od tego, czy mają geometrię punktową, liniową czy poligonową. Pozwala to tworzyć modele, które reagują na różne typy geometrii warstw wejściowych, stosując różną logikę w zależności od typu geometrii wejściowej.
- \"Filtruj według typu warstwy\": Ten algorytm umożliwia warunkowe rozgałęzianie modelu na podstawie typu warstwy wejściowej. Na przykład pozwala modelowi dostosować się do rzeczywistego typu warstwy przekazanej przez ogólny parametr wejściowy \"warstwa mapy\" i na tej podstawie zdecydować, którą gałąź modelu uruchomić.

Dodaje również wymagane API, które pozwala algorytmom \"przycinać\" gałęzie modelu na podstawie obliczonych wyników. Na przykład model zwracający nową flagę *FlagPruneModelBranchesBasedOnAlgorithmResults* spowoduje całkowite pominięcie wszystkich pozostałych części modelu zależnych od wyjść danego algorytmu, JEŚLI algorytm nie zwróci danego wyjścia. (Jest to komponent niezbędny dla przyszłego, ogólnego algorytmu \"warunkowego rozgałęziania na podstawie wyrażenia\", a także wykorzystywany przez algorytm \"Filtruj według typu warstwy\" do sterowania przepływem modelu na podstawie typu warstwy wejściowej)

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Algorytm \"Usuń geometrie null\" może również usuwać PUSTE geometrie
Puste geometrie nie zawierają współrzędnych. Zatem, podobnie jak geometrie *null*, puste geometrie nie są danymi przestrzennymi w ścisłym tego słowa znaczeniu. Aby ułatwić użytkownikom oczyszczanie warstwy wektorowej, algorytm *Usuń geometrie null* ma teraz opcję \"**Usuń również puste geometrie**\".

![obraz101](images/entries/76703713-81b34a00-66a1-11ea-9818-ebf771885206.webp)

Tę funkcję sfinansowała [SwissTierras Colombia](https://swisstierrascolombia.com/)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
### Funkcja: Dodanie obsługi zaznaczania wielu elementów w projektowaniu modelu i interaktywnej zmiany rozmiaru
Dodano:
- Możliwość zaznaczania wielu elementów naraz w projektowaniu modelu
- Możliwość zmiany rozmiaru pojedynczych lub wielu elementów
- Możliwość usuwania wielu zaznaczonych elementów
- Usprawniona obsługa \"narzędzi\" w projektowaniu modelu, wzorowana na projektowaniu układu (np. alt + space = tryb powiększania przez przeciąganie, a narzędzia zaznaczania działają tak jak ich odpowiedniki w układach, więc shift+zaznaczenie dodaje do zaznaczenia, ctrl+zaznaczenie usuwa z niego itd.)
- Zaznaczone elementy można przesuwać klawiszami strzałek

Odniesienie do umowy NRCan nr 3000707093

Tak to wygląda w działaniu (na wyjątkowo brzydkim modelu testowym, którego używam!)

![obraz102](images/entries/76388083-f9d4f380-63b3-11ea-8f06-97249e85ac2e.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Dodanie obsługi poleceń cofnij/ponów w projektowaniu modelu
Dzięki temu QGIS więcej wybacza użytkownikom!

Odniesienie do umowy NRCan nr 3000707093

Działa dokładnie tak, jak oczekujesz:

![obraz103](images/entries/76176510-c8fe8e00-61fc-11ea-90e1-91cbeadcbd4f.gif)

Pamiętaj, że na stosie cofania zapisujemy całą definicję modelu, a nie tylko zmiany w poszczególnych komponentach.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Zapamiętywanie wartości parametrów między uruchomieniami narzędzia Projektowanie modelu
Podczas projektowania modelu użytkownicy zazwyczaj muszą go wielokrotnie uruchamiać w miarę dostosowywania jego struktury.

Dzięki tej zmianie parametry używane podczas uruchamiania modelu z okna projektowania modelu są zapamiętywane i zapisywane w modelu, więc przy każdym kolejnym uruchomieniu z tego okna nie musisz ponownie ustawiać wszystkich parametrów wejściowych na żądane wartości testowe.

To TAK bardzo ułatwia iteracyjne projektowanie modeli!

Sponsor: Alta Ehf

Obejmuje także częściowe przeniesienie okna dialogowego projektowania modelu z Pythona do c++, ponieważ c++ \>\> Python.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Komentarze w modelach przetwarzania
Umożliwia to użytkownikom tworzenie komentarzy przypisanych do komponentów modelu (wejść, algorytmów lub wyjść). Komentarze są wyświetlane z połączeniem do odpowiedniego komponentu i można je swobodnie przesuwać w obrębie modelu.

![obraz104](images/entries/75851342-26799000-5e35-11ea-8895-a310f01b3823.gif)

Sfinansowane przez Fisel + König

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Nowe samodzielne narzędzie konsolowe do uruchamiania algorytmów przetwarzania
Nowe narzędzie qgis_process pozwala użytkownikom uruchamiać algorytmy przetwarzania (zarówno wbudowane, jak i dostarczane przez wtyczki) bezpośrednio z konsoli.

Uruchomienie:
- `qgis_process list` wyświetli pełną listę wszystkich dostępnych algorytmów, pogrupowanych według dostawcy.
- `qgis_process plugins` wyświetla listę dostępnych i aktywowanych wtyczek, które deklarują opcję hasProcessingProvider w metadanych (narzędzie wczytuje tylko te wtyczki)
- `qgis_process help algid` wyświetla pomoc i opisy danych wejściowych dla wskazanego algorytmu, np. `qgis_process help native:centroids`

`qgis_process run`: uruchamia algorytm. Parametry podaje się przy użyciu składni `--param=value`. Np.

    qgis_process run native:centroids --INPUT="my_shapefile.shp" --OUTPUT="centroids.kml"
    
lub

    qgis_process run native:buffer --INPUT=/home/me/my.shp --DISTANCE=20 --OUTPUT=/home/me/buffered.shp
    
Podczas wykonywania algorytmu wyświetlany jest tekstowy pasek postępu, a operację można anulować za pomocą CTRL+C

Sponsorowane przez szwedzką grupę użytkowników

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Nowy typ parametru dla wartości daty i czasu (lub samej daty albo samego czasu)
Dodaje nowy typ parametru QgsProcessingParameterDateTime do obsługi wartości daty, daty i czasu oraz czasu.

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Dodanie algorytmów do zgłaszania ostrzeżeń i wyjątków z modeli
Te algorytmy zgłaszają własne ostrzeżenie w dzienniku przetwarzania OR zgłaszają wyjątek, który powoduje przerwanie wykonywania modelu.

Można określić opcjonalne wyrażenie warunkowe, które decyduje, czy ostrzeżenie lub wyjątek zostaną zgłoszone. Pozwala to stosować logikę taką jak \"jeśli warstwa wyjściowa z innego algorytmu zawiera więcej niż 10 obiektów, przerwij wykonywanie modelu\".

Sponsor: Fisel + König

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Dodanie algorytmu Wypełnij komórki NoData
W nowej wersji QGIS wprowadzamy nowy algorytm przetwarzania do wypełniania komórek NoData w rastrowym zestawie danych stałą wartością liczbową podaną na wejściu.

Algorytm wyszukuje komórki NoData w wejściowym rastrowym zestawie danych i wypełnia je wartością zdefiniowaną przez użytkownika. Uwzględnia przy tym typ danych rastra wejściowego, dzięki czemu np. liczby zmiennoprzecinkowe zostaną odpowiednio obsłużone w przypadku rastra o wartościach całkowitych. Wynikowy zestaw danych nie będzie zawierał żadnych komórek NoData.

![obraz105](images/entries/6cbf249116a09b4d342729da1e09060b9f0ec52f.webp)

Tę funkcję opracował [Clemens Raffler](https://api.github.com/users/root676)
### Funkcja: Różne poprawki w module przetwarzania
- Dokończenie prac nad obsługą parametrów zakresu w algorytmach GRASS;
- Naprawa niedziałającego algorytmu r.series
- Drobne poprawki w r.rescale i r.rescale.eq
- Poprawka w narzędziu do rasteryzacji
- Uporządkowanie testów GRASS GIS

Autorem tej funkcji jest [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funkcja: Wyświetlanie ograniczeń pól \"warstwy szablonowej\" w interfejsie algorytmu \"Przekształć pola\"
Podczas migracji danych ważna jest znajomość ograniczeń warstw docelowych (zwanych też szablonowymi).

Algorytm \"Przekształć pola\" wyróżnia teraz ograniczenia, a nawet pozwala dowiedzieć się o nich więcej dzięki podpowiedziom.

![obraz106](images/entries/75100644-6079a500-559e-11ea-91b6-f99fa05451de.webp)

Tę funkcję sfinansowała [SwissTierras Colombia](https://swisstierrascolombia.com/)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
### Funkcja: Nowy algorytm konwersji na krzywe
Dodaliśmy nowy algorytm do konwersji geometrii złożonych z odcinków na geometrie krzywoliniowe.

Algorytm uznaje, że kolejne punkty reprezentują krzywą, jeśli są rozmieszczone w równych odstępach i mieszczą się w granicach tolerancji.

![obraz107](images/entries/c747d86081f3862d9d4bbb2ab067103daceab724.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Opcje projektu i programu
### Funkcja: Dodanie zmiennych \@layers, \@layer_ids o zasięgu projektu
Dodano zmienne \@layers, \@layer_ids o zasięgu projektu, które zawierają listy warstw mapy i ich identyfikatorów obejmujące wszystkie warstwy bieżącego projektu

Działają one podobnie do istniejących zmiennych \@map_layers, \@map_layer_ids, ale w przeciwieństwie do wariantów \@map zwracają WSZYSTKIE warstwy projektu, a nie tylko te powiązane z ustawieniami mapy w bieżącym kontekście.

Sponsor: SLYR

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Źródła danych
### Funkcja: Możliwość dodawania atrybutów w oknie dialogowym Nowa warstwa tymczasowa
Umożliwia użytkownikowi dodawanie atrybutów bezpośrednio w oknie dialogowym Nowa warstwa tymczasowa, co zwiększa jego spójność z innymi oknami dialogowymi, takimi jak Nowa warstwa Shapefile/GeoPackage. ![obraz108](images/entries/81394331-76711d80-912a-11ea-8b86-4f2789adff08.webp)

Nadal można utworzyć warstwę tymczasową bez żadnych atrybutów, nie dodając żadnych pól do listy.

Autorem tej funkcji jest [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funkcja: Możliwość tworzenia tabel DBF bez geometrii w oknie dialogowym Nowa warstwa Shapefile
Umożliwia tworzenie \"zwykłych\" plików DBF bez powiązanych geometrii w oknie dialogowym Nowa warstwa Shapefile.

![obraz109](images/entries/81068877-be553200-8ee9-11ea-9a06-a4d30e773cf6.webp)

Tworzenie tabel DBF może być przydatne w niektórych przypadkach, a konieczność korzystania w tym celu z narzędzi innych firm zamiast bezpośrednio z QGIS jest niewygodna. Dzięki tej zmianie okno dialogowe Nowy Shapefile jest też bardziej spójne z oknem dialogowym Nowy GeoPackage, które już umożliwia tworzenie tabel \"bez geometrii\".

Autorem tej funkcji jest [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funkcja: Filtrowanie listy WM(T)S w oknie dialogowym źródła
Dodano możliwość filtrowania listy w oknie dialogowym źródła do usług WMS lub WMTS

WMS ![obraz110](images/entries/80964825-d0fc3800-8e11-11ea-9961-34edb623458c.webp)

WMTS ![obraz111](images/entries/80964191-b4abcb80-8e10-11ea-8b80-395dbb37b45c.webp)

Sponsor: szwajcarska grupa użytkowników QGIS

Tę funkcję opracował [Denis Rouzaud](https://api.github.com/users/3nids)
### Funkcja: Dodanie kafelków wektorowych do okna dialogowego Menedżer źródeł danych i menu Warstwy
Dodano nową zakładkę w oknie dialogowym Menedżer źródeł danych, która umożliwia użytkownikowi zarządzanie połączeniami z kafelkami wektorowymi i ich dodawanie, w tym import/eksport. Dodano też odpowiednią pozycję w menu Warstwy.

Autorem tej funkcji jest [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funkcja: Import/eksport połączeń ArcGIS Map i FeatureServer
Dodano brakującą funkcję importu/eksportu połączeń ArcGIS MapServer i FeatureServer.

Autorem tej funkcji jest [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funkcja: Dodanie kafelków XYZ do okna dialogowego Menedżer źródeł danych i menu Warstwy
Dodano nową zakładkę w oknie dialogowym Menedżer źródeł danych, która umożliwia zarządzanie połączeniami XYZ i ich dodawanie. Dodano też odpowiednią pozycję w menu Warstwy.

Autorem tej funkcji jest [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funkcja: Grupa transakcji SpatiaLite
Implementacja transakcji dla natywnego dostawcy danych SpatiaLite.

Tę funkcję sfinansowała [ARPA Piemonte](http://www.arpa.piemonte.it/)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it)
### Funkcja: Zapisywanie wyników bezpośrednio w większej liczbie formatów baz danych (i inne przydatne usprawnienia)
Ta aktualizacja pozwala użytkownikom zapisywać wektorowe wyniki przetwarzania bezpośrednio w większej liczbie formatów baz danych.

Wcześniej wyniki można było zapisywać bezpośrednio tylko w bazach danych Postgres. Dzięki tej zmianie funkcja ta stała się bardziej elastyczna i obsługuje teraz bezpośredni zapis za pośrednictwem dowolnego dostawcy danych bazodanowych, który implementuje API połączeń (obecnie Postgres, GeoPackage, SpatiaLite i SQL Server)

W efekcie udostępnia to nową możliwość bezpośredniego zapisywania wyników w bazach danych SQL Server lub SpatiaLite (oprócz dostępnych już wcześniej możliwości zapisu w GPKG i Postgres)

(Gdy tylko API połączeń zostanie zaimplementowane dla Oracle, DB2, \... od razu zyskamy obsługę bezpośredniego zapisu również do tych baz!)

Służy do tego wygodna wersja nowego widżetu \"nazwa nowej tabeli bazy danych\", umieszczona w wierszu.

![obraz112](images/entries/77608752-dab89300-6f69-11ea-9c48-eefca7a4d199.gif)

Inne przydatne usprawnienia to:
- Możesz teraz przeciągać pliki lub katalogi z eksploratora lub przeglądarki QGIS i upuszczać je w polach parametrów wyjściowych, aby łatwo nadpisywać te pliki (lub zapisywać w danym katalogu), tak jak w przypadku parametrów wejściowych
- W rzeczywistości możesz pisać skrypty, które zapisują wyniki bezpośrednio za pośrednictwem DOWOLNEGO dostawcy danych QGIS (w tym Oracle i DB2)\... po prostu te możliwości nie są widoczne w interfejsie użytkownika, ponieważ ci dostawcy nie obsługują jeszcze API połączeń

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Dodanie wydzielonego typu parametru dla połączeń z bazami danych
Umożliwia wybór spośród zarejestrowanych połączeń z bazami danych dla określonego typu dostawcy baz danych (dostawca musi implementować API połączeń).

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: PG: udostępnienie tabel obcych
Udostępnienie tabel obcych w przeglądarce i oknie dialogowym wyboru źródła danych.

Tę funkcję opracował [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Funkcja: Rastry PG — udostępnienie ustawiania filtra w aplikacji
Powinna to być ostatnia zmiana w dostawcy danych rastrowych PG. Udostępnia ona ustawienia filtra:
- Filtr można ustawić w oknie dialogowym źródła danych (tak jak dla warstw wektorowych)
- Filtr można ustawić z menu kontekstowego drzewa legendy (tak jak dla warstw wektorowych)
- Po zmianie filtra aktualizowane są również mechanizm renderujący, zasięg i statystyki min/max
- Nowe testy sprawdzające nowe zachowanie

![obraz113](images/entries/75894983-49a43f80-5e35-11ea-95a8-a86276b39bbc.gif)

Tę funkcję sfinansowała [ARPA Piemonte](http://www.arpa.piemonte.it/)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it)
### Funkcja: Postgres: zapisywanie obiektów w tabelach z polami generowanymi
Umożliwiono aktualizowanie i wstawianie obiektów w tabelach PostgreSQL z polami generowanymi. Kolumny GENERATED to funkcja wprowadzona w PostgreSQL 12, która pozwala generować wartości kolumn na podstawie innych kolumn w tej samej tabeli; zastępuje to tworzenie wyzwalaczy, na przykład w celu automatycznego wypełniania i aktualizowania kolumny centroidów lub pól powierzchni poligonów z głównej kolumny geometrii.

Tę funkcję opracował [José de Paula Rodrigues N. Assis](https://api.github.com/users/espinafre)
### Funkcja: Dodano obsługę pól typu Date i DateTime u dostawców danych SpatiaLite i tekstu rozdzielanego
Dostawcy danych SpatiaLite i tekstu rozdzielanego obsługują teraz pola typu Date i DateTime.

Tę funkcję opracował [Mathieu Pellerin](https://api.github.com/users/nirvn)
## QGIS Server
### Funkcja: Dodano opcję konfiguracyjną QGIS_SERVER_IGNORE_BAD_LAYERS
Umożliwia zmianę domyślnego zachowania w przypadku nieprawidłowych warstw (którym jest unieważnienie całego projektu).

Po ustawieniu wartości TRUE nieprawidłowe warstwy są pomijane, a pozostała część projektu staje się dostępna.

Tę funkcję sfinansowała firma [Geoinformatikbüro Dassau GmbH](https://www.gbd-consult.de/home.html)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it)
### Funkcja: Ustawienia projektu na serwerze, dodano atrybut \'expanded\'
Oprócz atrybutów \'visible\' i \'mutuallyExclusive\' ta aktualizacja dodaje atrybut \'expanded\' do odpowiedzi serwera na żądanie GetProjectSettings. Aktualizacja pozwala klientowi internetowemu sprawdzić, które elementy drzewa warstw są rozwinięte / zwinięte, a następnie przedstawić je w ten sam sposób na liście warstw mapy internetowej.

Tę funkcję opracował [mhugent](https://api.github.com/users/mhugent)
### Funkcja: Dodanie parametrów NO_MTEXT i FORCE_2D do eksportu DXF na serwerze
QGIS Server obsługuje teraz nowe parametry `NO_MTEXT` i `FORCE_2D`, które pozwalają sterować symbolizacją tekstu i linii w generowanych plikach DXF.

Dodaje brakujące parametry do żądania GetDxf.

Tę funkcję opracował [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Funkcja: Walidator projektów WMS
Walidator QGIS Server został poddany przeglądowi. To narzędzie przydaje się, gdy chcesz opublikować projekt QGIS przy użyciu protokołu WMS.

Programiści mogą teraz wywoływać walidator także z poziomu PyQGIS, dzięki czemu mogą z niego korzystać również wtyczki.

Tę funkcję sfinansowała firma [3Liz](https://www.3liz.com)

Tę funkcję opracował [Etienne Trimaille](https://github.com/Gustry)
### Funkcja: Webp
> WebP to nowoczesny format obrazów, który zapewnia lepszą kompresję bezstratną i stratną obrazów w internecie. WebP tworzy mniejsze, bogatsze obrazy, które przyspieszają działanie stron internetowych.
> 
> Obrazy WebP z kompresją bezstratną są o 26% mniejsze od obrazów PNG. Obrazy WebP z kompresją stratną są o 25-34% mniejsze od porównywalnych obrazów JPEG przy tej samej wartości wskaźnika jakości SSIM.

Źródło: <https://developers.google.com/speed/webp>

Dzięki WebP QGIS Server obsługuje teraz format, który zapewnia mniejsze rozmiary plików przy tej samej jakości, a nawet obsługuje przezroczystość.

Tę funkcję sfinansowała firma [OPENGIS.ch](https://www.opengis.ch)

Tę funkcję opracował [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Wtyczki
### Funkcja: Możliwość rejestrowania przez wtyczki własnych procedur obsługi \"otwierania projektu\"
Umożliwiają one wtyczkom rozszerzanie okna dialogowego \"Otwórz projekt\" o obsługę nowych filtrów plików, które pojawiają się na rozwijanej liście formatów obok istniejącej pozycji \"Projekty QGS\".

Niestandardowe procedury otwierania projektów jako pierwsze podejmują wówczas próbę wczytania plików projektu.

Pozwala to wtyczkom rozszerzać możliwości QGIS o zintegrowaną obsługę otwierania projektów w formatach innych niż QGS/QGZ, np. umożliwiając użytkownikom otwieranie dokumentów ArcGIS MXD lub obszarów roboczych MapInfo WOR bezpośrednio z okna dialogowego otwierania projektu.

Te projekty w formatach innych niż natywne są również dodawane do listy ostatnich projektów i ekranu powitalnego, co zapewnia im w pełni równorzędną obsługę w QGIS.

Sponsor: SLYR

![obraz114](images/entries/78514331-1833e080-77f4-11ea-9c8d-a5e9ead7dc1a.gif)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Możliwość instalowania stabilnych lub eksperymentalnych wersji wtyczek
Ta aktualizacja usprawnia menedżer wtyczek, umożliwiając użytkownikom wybór między instalacją stabilnej a eksperymentalnej wersji wtyczki.

Pozwala to udostępniać w repozytorium przedpremierowe wersje wtyczek do testowania przez zaawansowanych użytkowników, a jednocześnie nadal umożliwia im łatwy powrót do wersji stabilnych bez konieczności odznaczania globalnej opcji *włącz wersje eksperymentalne*.

Ta zmiana nie ma wpływu na użytkowników, którzy nie zaznaczyli opcji *włącz wersje eksperymentalne*.

![obraz115](images/entries/75906887-b1638600-5e47-11ea-98c6-06fb664ab177.webp)

Tę funkcję sfinansowała [Szwajcarska Grupa Użytkowników QGIS](https://www.qgis.ch/)

Tę funkcję opracował [Olivier Dalang](https://api.github.com/users/olivierdalang)
## Programowalność
### Funkcja: Obsługa dodawania dokowalnych widżetów jako zakładek: addTabifyDockWidget()
Widżety dokowalne świetnie nadają się do wyświetlania złożonych interfejsów rozszerzających funkcjonalność QGIS.

Teraz zarówno twórcy rdzenia programu, jak i wtyczek mogą dodawać swoje widżety dokowalne jako karty nad już istniejącymi. Mogą nawet wybrać, nad którym widżetem dokowalnym ma się pojawić ich własny.

![obraz116](images/entries/80051225-4b0cf280-84dd-11ea-9016-84a4303f230f.gif)

Tę funkcję sfinansowała [SwissTierras Colombia](https://swisstierrascolombia.com/)

Tę funkcję opracował [Germán Carrillo](https://github.com/gacarrillor)
### Funkcja: Przeniesienie klas opakowujących parametry wyjściowe do nowego API
Przenosi klasy opakowujące parametry wyjściowe (zasobniki oraz docelowe warstwy wektorowe, rastry, pliki i katalogi) do nowego API c++ dla okien dialogowych i Projektanta modeli.

Otwiera to szereg nowych możliwości, w tym:
- Modele ze stałymi wyjściami algorytmów potomnych, np. zawsze zapisujące wynik algorytmu potomnego do warstwy GeoPackage lub Postgres
- Modele z wartościami wyjściowymi algorytmów potomnych opartymi na wyrażeniach, np. automatycznie generujące nazwę pliku na podstawie dzisiejszej daty i zapisujące wyniki do tego pliku

![obraz117](images/entries/78028688-bbbf6400-73a2-11ea-9b7f-a7d81133d321.gif)

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Przeniesienie ostatnich pozostałych parametrów wejściowych do nowego API
Ta aktualizacja przenosi parametry wejściowe kanału rastra i wielu warstw do nowego API C++.

Korzyści obejmują:
- Listy kanałów/warstw oparte na wyrażeniach w modelach
- Wbudowane (nieblokujące) listy dla parametrów wielokrotnego wyboru (pola, kanały, listy warstw, typy wyliczeniowe)
- Zmiana kolejności danych wejściowych dla parametrów wielowarstwowych w modelach w celu ustalenia określonej kolejności warstw

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Przeniesienie parametrów źródła obiektów oraz warstw rastrowych, wektorowych i siatkowych do nowego API
W modelach przetwarzania można teraz używać źródeł warstw opartych na wyrażeniach.

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Warstwa kafelków wektorowych - część 1
To wstępne prace nad obsługą warstw kafelków wektorowych.

![obraz118](images/entries/77539757-2d2e7c80-6ea2-11ea-9098-c6c0924f9d59.webp) (Czerwone linie nie są artefaktami renderowania — narysowano je celowo, aby pokazać granice kafelków.)
### Podsumowanie
Na razie obejmuje to jedynie zmiany w bibliotece qgis_core.

Główne dodatki do publicznego API:
- QgsVectorTileLayer - główna klasa warstwy mapy
- QgsVectorTileRenderer - klasa bazowa dla implementacji klas modułów renderujących kafelki wektorowe
- QgsVectorTileBasicRenderer - domyślna implementacja modułu renderującego

Nowe klasy prywatne (w razie potrzeby mogą zostać dodane do publicznego API):
- QgsVectorTileLoader - obsługuje pobieranie kafelków z sieci / MBtiles
- QgsVectorTileMVTDecoder - obsługuje dekodowanie surowych danych kafelków do obiektów
- QgsVectorTileLayerRenderer - odpowiada za cały proces renderowania (pobieranie + dekodowanie + rysowanie)
- QgsVectorTileUtils - różne przydatne funkcje

Kilka nowych klas, które mogą być wspólne dla kafelków wektorowych i rastrowych:
- QgsTileXYZ - położenie kafelka w zestawie macierzy kafelków (poziom powiększenia, kolumna, wiersz)
- QgsTileRange - prostokątne zaznaczenie w macierzy kafelków (początkowa/końcowa kolumna i początkowy/końcowy wiersz)
- QgsTileMatrix - opis macierzy kafelków (zasięg mapy, poziom powiększenia, skala, liczba wierszy/kolumn)

(również QgsTileMatrixSet zostanie dodana później, gdy wprowadzimy obsługę zestawów macierzy kafelków innych niż tylko GoogleCRS84Quad)
### Testowanie
Możesz wczytać warstwę kafelków wektorowych z konsoli Pythona, np.:

    ds = QgsDataSourceUri() ds.setParam("type","xyz")
    ds.setParam("url", "https://api.maptiler.com/tiles/v3/{z}/{x}/{y}.pbf?key=YOUR_FREE_API_KEY") 
    uri = bytes(ds.encodedUri()).decode('utf-8')
    vtl = QgsVectorTileLayer(uri, "Vector Tiles Test")
    QgsProject.instance().addMapLayer(vtl)
    
Można również wczytać kafelki wektorowe z lokalnego pliku MBTiles — dla \"type\" użyj \"mbtiles\", a dla \"url\" podaj lokalną ścieżkę (np. \"/home/martin/x.mbtiles\").

Etykietowanie nie jest obecnie obsługiwane.
### Podziękowania
Ogromne podziękowania dla wszystkich darczyńców, którzy wsparli zbiórkę społecznościową i umożliwili realizację tych prac — <https://www.lutraconsulting.co.uk/blog/2020/04/02/vectortiles-donors>

Tę funkcję sfinansowała [społeczność QGIS](https://www.lutraconsulting.co.uk/crowdfunding/vectortile-qgis/)

Tę funkcję opracowała firma [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk)
### Funkcja: Przeniesienie parametru zasięgu algorytmów przetwarzania do nowego API i wiele innych ulepszeń
Ta aktualizacja ostatecznie przenosi parametr zasięgu do nowego API c++, a przy okazji:
- Zmienia strukturę istniejącego widżetu interfejsu graficznego \"QgsExtentGroupBox\", przenosząc jego wewnętrzną logikę do \"QgsExtentWidget\" (co pozwala używać go tam, gdzie ramka grupująca jest nieodpowiednia lub źle wygląda). Dodaje też nowy tryb \"zwarty\" dla tego widżetu, ponieważ w domyślnym wyglądzie zajmuje on bardzo dużo miejsca.
- Nowy widżet parametru korzysta z tego wspólnego widżetu QgsExtentWidget, dzięki czemu usuwamy cały powielony kod używany wcześniej przez starą nakładkę w Pythonie
- Umożliwia przeciąganie warstw mapy projektu z drzewa warstw i upuszczanie ich na widżet QgsExtentWidget, aby automatycznie dopasować zasięg do warstwy
- Umożliwia opcjonalne dopuszczenie wartości NULL w widżecie QgsExtentWidget
- Umożliwia ustawianie wartości QgsGeometry jako wartości parametrów zasięgu. Ma to ułatwić korzystanie z parametrów zasięgu w trybie \"wartość obliczona wstępnie\" w modelach \-- można teraz używać wszystkich funkcji geometrii dostępnych w wyrażeniach do obliczenia geometrii, której prostokąt ograniczający jest używany jako wartość parametru w algorytmie potomnym

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Interfejs i API dla ujednoliconych narzędzi programistycznych i do debugowania
Dodaje punkty zaczepienia w interfejsie, które umożliwiają wtyczkom (oraz kodowi c++) rejestrowanie narzędzi \"programistycznych/do debugowania\"

Narzędzia te pojawiają się w nowym panelu Narzędzia programistyczne i do debugowania, co zapewnia im ujednoliconą obsługę i wspólne miejsce w interfejsie użytkownika.

Celem jest przeniesienie do tego wspólnego interfejsu specjalistycznych narzędzi programistycznych i do debugowania, np.
- Rejestrator ruchu sieciowego
- Inspektor zmiennych lokalnych Pythona w stylu First Aid
- Narzędzia do debugowania czasu uruchamiania
- Narzędzia do debugowania czasu wczytywania i renderowania warstw \... ?

Oto przykład działania narzędzia programistycznego \"Zmienne lokalne Pythona\":

![obraz119](images/entries/77492080-55f74780-6e8b-11ea-9141-1b96c42c29eb.webp)

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Funkcja: Obsługa typów danych w QgsProcessingParameterMapLayer
Umożliwia określenie akceptowanych typów warstw dla `QgsProcessingParameterMapLayer`. Jest to przydatne, gdy algorytm może pracować z różnymi typami warstw (na przykład punktami i rastrami), i pozwala uniknąć powielania tego samego algorytmu dla różnych danych wejściowych.

Jest to ulepszenie API, niewidoczne dla zdecydowanej większości użytkowników.

Autorem tej funkcji jest [Alexander Bruy](https://api.github.com/users/alexbruy)
### Funkcja: Dodanie typów parametrów przetwarzania dla schematu bazy danych i nazwy tabeli
Zastępuje dotychczasowe, tworzone doraźnie w Pythonie klasy opakowujące widżety PostGIS pełnoprawnymi parametrami C++ przeznaczonymi do schematów i tabel, z klasami opakowującymi opartymi na API połączeń rdzenia.

Odniesienie do umowy NRCan nr 3000707093

Tę funkcję opracował [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Ważniejsze poprawki
### Funkcja: Poprawki błędów autorstwa Alessandra Pasottiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Getfeatureinfo nie wyświetla elementów odwołań do relacji w QGIS Server | [#36549](https://github.com/qgis/QGIS/issues/36549) | Okazało się prośbą o dodanie funkcji | N/A |
| Metoda QgsOgrProvider::changeAttributeValues dostawcy OGR zwraca true w przypadku błędów | [#36583](https://github.com/qgis/QGIS/issues/36583) | [PR #36620](https://github.com/qgis/QGIS/pull/36620) | N/A |
| Grupy transakcji GPKG są przechowywane z pustą drugą parą klucza | [#36525](https://github.com/qgis/QGIS/issues/36525) | [PR #36660](https://github.com/qgis/QGIS/pull/36660) | [PR #37157](https://github.com/qgis/QGIS/pull/37157) |
| Symbolizacja wykorzystująca relacje nie jest propagowana w QGIS Server | [#36614](https://github.com/qgis/QGIS/issues/36614) | nie można odtworzyć | N/A |
| \"Wczytywanie rastra PostGIS w QGIS 3.12.3 powoduje awarię\" | [#36689](https://github.com/qgis/QGIS/issues/36689) | [PR #36702](https://github.com/qgis/QGIS/pull/36702) | nie dotyczy |
| Wartość Fid w GetFeatureInfo różni się między application/json a application/vnd.ogc.gml | [#36262](https://github.com/qgis/QGIS/issues/36262) | [PR #36733](https://github.com/qgis/QGIS/pull/36733) | [PR #37158](https://github.com/qgis/QGIS/pull/37158) |
| Ograniczenia unikalności na poziomie DB w GPKG (i SpatiaLite) nie są obsługiwane przez dostawców OGR (i SpatiaLite) | [#36468](https://github.com/qgis/QGIS/issues/36468) | [PR #36802](https://github.com/qgis/QGIS/pull/36802) | N/A |
| brak wartości w formularzu atrybutów, jeśli wartości nie ma na mapie wartości | [#32756](https://github.com/qgis/QGIS/issues/32756) | [PR #36804](https://github.com/qgis/QGIS/pull/36804) | N/A |
| DB Manager nie wyświetla już wyników zapytań | [#36205](https://github.com/qgis/QGIS/issues/36205) | [PR #36823](https://github.com/qgis/QGIS/pull/36823) | N/A |
| DB Manager nie wyświetla już wyników zapytań | [#36205](https://github.com/qgis/QGIS/issues/36205) | [PR #36831](https://github.com/qgis/QGIS/pull/36831) | N/A |
| Przeciąganie i upuszczanie GPKG w przeglądarce nie działa | nie zgłoszono | [PR #36972](https://github.com/qgis/QGIS/pull/36972) | [PR #37159](https://github.com/qgis/QGIS/pull/37159) |
| nie można zapisać projektu w GeoPackage | [#36832](https://github.com/qgis/QGIS/issues/36832) | [PR #36980](https://github.com/qgis/QGIS/pull/36980) | N/A |
| Widżet edycji daty/czasu pozwala zapisać tekst w polu liczbowym, choć nie powinno to być możliwe | [#36715](https://github.com/qgis/QGIS/issues/36715) | [#36715](https://github.com/qgis/QGIS/issues/36715) | N/A |
| Tworzenie obiektów jest bardzo powolne przy korzystaniu ze złączeń | [#36167](https://github.com/qgis/QGIS/issues/36167) | [PR #36866](https://github.com/qgis/QGIS/pull/36866), [PR #36963](https://github.com/qgis/QGIS/pull/36963) | N/A |
| QGIS Server: żądanie WFS nie używa SrsName dla geometrii | [#36398](https://github.com/qgis/QGIS/issues/36398) | [PR #36926](https://github.com/qgis/QGIS/pull/36926), [PR #37071](https://github.com/qgis/QGIS/pull/37071) | niekrytyczny |
| Nie można usunąć zapisanego połączenia GeoPackage z przeglądarki | [#36930](https://github.com/qgis/QGIS/issues/36930) | [PR #36937](https://github.com/qgis/QGIS/pull/36937) | [PR #37166](https://github.com/qgis/QGIS/pull/37166) |
| Ograniczenia: ograniczenie unikalności nie jest poprawnie sprawdzane dla wartości 0 | [#36962](https://github.com/qgis/QGIS/issues/36962) | [PR #36967](https://github.com/qgis/QGIS/pull/36967) | N/A |
| PyQgis: brak pól OriginJoin w kontenerze QgsFields obiektu QgsLayerVector dla warstw GeoPackage | [#36977](https://github.com/qgis/QGIS/issues/36977) | nie udało się odtworzyć | N/A |
| Nie można edytować złączonych tabel, nawet gdy zaznaczona jest opcja \"edytowalna warstwa złączenia\" | [#36934](https://github.com/qgis/QGIS/issues/36934) | nie udało się odtworzyć/w toku | N/A |
| Usunięcie nieużywanego \'allowMethod\' z qgisservice/qgisserverapi | [#36163](https://github.com/qgis/QGIS/issues/36163) | [PR #36997](https://github.com/qgis/QGIS/pull/36997) | N/A |
| Ujednolicenie tytułu okna | [#35761](https://github.com/qgis/QGIS/issues/35761) | [PR #36998](https://github.com/qgis/QGIS/pull/36998) | N/A |
| Etykietowanie: problem z aktywowaniem i wyszarzaniem opcji wyrównania opartego na danych | [#37003](https://github.com/qgis/QGIS/issues/37003) | [PR #37006](https://github.com/qgis/QGIS/pull/37006) | [PR #37167](https://github.com/qgis/QGIS/pull/37167) |
| QGIS zgłasza \"brak warstw\" w GeoPackage, gdy katalog GeoPackage jest chroniony przed zapisem | [#36574](https://github.com/qgis/QGIS/issues/36574) | [PR #37018](https://github.com/qgis/QGIS/pull/37018) | niekrytyczny (tylko UX) |
| Nie można edytować złączonych tabel, nawet gdy zaznaczona jest opcja \"edytowalna warstwa złączenia\" | [#36934](https://github.com/qgis/QGIS/issues/36934) | nie zostanie naprawione | N/A |
| Znaczniki czasu PostGIS z zapytania w DB Manager wyświetlane jako \`PyQT5.QTCore.QDateTime(2020, 3, 17 | [#35140](https://github.com/qgis/QGIS/issues/35140) | [PR #37042](https://github.com/qgis/QGIS/pull/37042) | N/A |
| Nieprawidłowy podgląd obrazu i rozmiar podglądu obrazu w formularzu | [#33682](https://github.com/qgis/QGIS/issues/33682) | [PR #37093](https://github.com/qgis/QGIS/pull/37093) | [PR #37168](https://github.com/qgis/QGIS/pull/37168) |
| nie można zmienić wartości w edytorze wierzchołków, jeśli ustawienia \"regionalne\" używają przecinka jako separatora dziesiętnego | [#29682](https://github.com/qgis/QGIS/issues/29682) | [PR #37135](https://github.com/qgis/QGIS/pull/37135) | [PR #37169](https://github.com/qgis/QGIS/pull/37169) |
| Identyfikacja obiektów na warstwie WMS w formacie \"feature\" powoduje awarię QGIS | [#29443](https://github.com/qgis/QGIS/issues/29443) | [PR #37171](https://github.com/qgis/QGIS/pull/37171) | [PR #37210](https://github.com/qgis/QGIS/pull/37210) |
| Próba utworzenia nowego obiektu w SpatiaLite z grupą transakcji i ograniczeniem NOT NULL kończy się niepowodzeniem | [#37236](https://github.com/qgis/QGIS/issues/37236) | nie zostanie naprawione | N/A |
| Użycie \"Dodaj obiekt\" do utworzenia obiektu i obiektu potomnego z grupą transakcji powoduje błąd klucza obcego | [#37222](https://github.com/qgis/QGIS/issues/37222) | [PR #37249](https://github.com/qgis/QGIS/pull/37249) | niekrytyczny |
| Brakujące obiekty i niespójna liczba obiektów w warstwie wektorowej ze SpatiaLite | [#29264](https://github.com/qgis/QGIS/issues/29264) | [PR #37277](https://github.com/qgis/QGIS/pull/37277) | Do zrobienia |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Alessandro Pasotti](https://www.itopen.it/)
### Funkcja: Poprawki błędów autorstwa Loïca Bartolettiego
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Naprawa błędu występującego, gdy warstwa wektorowa ma wymiar Z | [#32016](https://github.com/qgis/QGIS/issues/32016) | [PR #36553](https://github.com/qgis/QGIS/pull/36553) | [PR #36595](https://github.com/qgis/QGIS/pull/36595) |
| Naprawiono tworzenie prostokąta z 3 punktów | [#35043](https://github.com/qgis/QGIS/issues/35043), [#35671](https://github.com/qgis/QGIS/issues/35671) | [PR #36523](https://github.com/qgis/QGIS/pull/36523) | [PR #36560](https://github.com/qgis/QGIS/pull/36560) |
| Umożliwiono wyszukiwanie qmlplugindump w różnych ścieżkach | N/A | [PR #36513](https://github.com/qgis/QGIS/pull/36513) | N/A |
| Naprawiono brak tekstu w widżecie konfiguracji zaawansowanej | [PR #35643](https://github.com/qgis/QGIS/pull/35643)#issuecomment-610215386 | [PR #36511](https://github.com/qgis/QGIS/pull/36511) | N/A |
| Naprawiono interpolację przy dzieleniu geometrii | [PR #36514](https://github.com/qgis/QGIS/pull/36514) | [#33489](https://github.com/qgis/QGIS/issues/33489) | N/A |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Loïc Bartoletti](https://www.oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Evena Rouaulta
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Błędna interpretacja kodu EPSG z pliku PRJ w QGIS-dev (proj v7.1.0) | [#36111](https://github.com/qgis/QGIS/issues/36111) | [PROJ PR 2240](https://github.com/OSGeo/PROJ/pull/2240) | Nie dotyczy: problem w PROJ |
| QGIS ulega awarii podczas dodawania pliku do GeoPackage -\> warstwa -\> pole(BLOB) | [#30210](https://github.com/qgis/QGIS/issues/30210) | [PR #36722](https://github.com/qgis/QGIS/pull/36722) | [PR #36737](https://github.com/qgis/QGIS/pull/36737) |
| Nieprawidłowy komunikat o błędzie przy nieudanym połączeniu WFS | [#29866](https://github.com/qgis/QGIS/issues/29866) | [PR #36717](https://github.com/qgis/QGIS/pull/36717) | [PR #36735](https://github.com/qgis/QGIS/pull/36735) |
| QGIS ulega awarii podczas ponownego renderowania mapy po zmianie układu współrzędnych | [#29672](https://github.com/qgis/QGIS/issues/29672) | nie można odtworzyć | N/A |
| QGIS ulega awarii po wybraniu opcji \"Otwórz katalog\" z menu kontekstowego ostatnich projektów | [#31630](https://github.com/qgis/QGIS/issues/31630) | [Propozycja zmian #36738](https://github.com/qgis/QGIS/pull/36738) | [Propozycja zmian #36755](https://github.com/qgis/QGIS/pull/36755) |
| Problem z reprojekcją rastrów w układach współrzędnych 54019 i 54042 | [#35512](https://github.com/qgis/QGIS/issues/35512) | [PROJ: propozycja zmian 2243](https://github.com/OSGeo/PROJ/pull/2243) | Nie dotyczy: problem w PROJ |
| Dostawca WFS OSTRZEŻENIE - Nie można utworzyć tymczasowej pamięci podręcznej SpatiaLite w wersji zainstalowanej przez flatpak | [#36545](https://github.com/qgis/QGIS/issues/36545) | [Propozycja zmian #36745](https://github.com/qgis/QGIS/pull/36745) | N/A |
| Operacja Transaction usługi WFS korzystająca z URI GetCapabilities | [#34307](https://github.com/qgis/QGIS/issues/34307) | [Propozycja zmian #36746](https://github.com/qgis/QGIS/pull/36746) | N/A |
| QGIS 3.10.2 ulega awarii podczas wyświetlania dwóch warstw rastrowych PostGIS | [#34456](https://github.com/qgis/QGIS/issues/34456) | - | N/A |
| Awarie QGIS 3.4.10 - Python | [#31304](https://github.com/qgis/QGIS/issues/31304) | już naprawiono w gałęzi głównej | [PR #36751](https://github.com/qgis/QGIS/pull/36751) |
| Dostawca WMS wymaga słowa kluczowego SERVICE=WMTS zapisanego wielkimi literami, aby wykryć WMTS | [#36659](https://github.com/qgis/QGIS/issues/36659) | [PR #36752](https://github.com/qgis/QGIS/pull/36752) | [PR #36766](https://github.com/qgis/QGIS/pull/36766) |
| Pole origin w odpowiedzi WCS DescribeCoverage jest zawsze puste | [#36504](https://github.com/qgis/QGIS/issues/36504) | [PR #36754](https://github.com/qgis/QGIS/pull/36754) | [PR #36781](https://github.com/qgis/QGIS/pull/36781) |
| Nieprawidłowy zasięg, jeśli warstwa zawiera punkt o współrzędnych 0,0 | [#33823](https://github.com/qgis/QGIS/issues/33823) | To nie jest błąd QGIS. Naprawiono w GDAL 3.1 | N/A |
| Nierozpoznawane odwzorowanie po konwersji z Mapinfo | [#34471](https://github.com/qgis/QGIS/issues/34471) | [Propozycja zmian #36758](https://github.com/qgis/QGIS/pull/36758) | [Propozycja zmian #36783](https://github.com/qgis/QGIS/pull/36783) |
| QGIS ulega awarii/zawiesza się podczas dodawania dużego pliku CSV jako warstwy tekstu rozdzielanego | [#36392](https://github.com/qgis/QGIS/issues/36392) | [Propozycja zmian #36778](https://github.com/qgis/QGIS/pull/36778) | [Propozycja zmian #36810](https://github.com/qgis/QGIS/pull/36810) |
| QGIS 3.12 — nieznany układ współrzędnych lub Wybierz transformację | [#36837](https://github.com/qgis/QGIS/issues/36837) | [Zmiana 68133b8 w GDAL](https://github.com/OSGeo/gdal/commit/68133b8b6f724a581a5dcb19fbdcd657ddbd6c4c) | [Zmiana 6ae7f60 w GDAL](https://github.com/OSGeo/gdal/commit/6ae7f60a5914a2f16b8b1a94758f10e6621e4aca) |
| Błąd BIGTIFF nie jest wyraźnie widoczny w dzienniku przetwarzania | [#36867](https://github.com/qgis/QGIS/issues/36867) | [Zmiana w GDAL cfc8e61](https://github.com/OSGeo/gdal/commit/cfc8e613ad86dd4b00604dd64df239916ccda135) | [Zmiana w GDAL fb88e3c](https://github.com/OSGeo/gdal/commit/fb88e3ca5c8905fbcaab79e96a2bfc1c36f72d08) |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Even Rouault](http://www.spatialys.com/)
### Funkcja: Poprawki błędów autorstwa Paula Blottiere’a
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Napraw błąd segmentacji podczas dodawania warstwy | [Lista dyskusyjna](https://lists.osgeo.org/pipermail/qgis-developer/2020-June/061421.html) | [PR #36910](https://github.com/qgis/QGIS/pull/36910) | N/A |
| Napraw połączenie sygnału | Niezgłoszony problem | [PR #35836](https://github.com/qgis/QGIS/pull/35836) | N/A |
| Zaktualizuj API do eksportu legendy w formacie JSON | Niezgłoszony problem z wiązaniami | [PR #36370](https://github.com/qgis/QGIS/pull/36370) | N/A |
| Zrzut pamięci, gdy warstwa kafelków wektorowych (plik) staje się niedostępna | [#36821](https://github.com/qgis/QGIS/issues/36821) | nie można odtworzyć | N/A |
| Awaria podczas otwierania projektu, gdy zasięg obszaru mapy = nan | [#35899](https://github.com/qgis/QGIS/issues/35899) | nie można odtworzyć | N/A |
| Użycie niektórych funkcji w kalkulatorze rastra powoduje awarię QGIS | [#35583](https://github.com/qgis/QGIS/issues/35583) | [PR #37273](https://github.com/qgis/QGIS/pull/37273) | N/A |
| Nie można korzystać z pamięci zewnętrznej w nieedytowalnej warstwie | [#30376](https://github.com/qgis/QGIS/issues/30376) | Już naprawiono. Zamknięto. | N/A |
| Napraw kompilację z GCC 10, Qt/PyQt 5.15.0 i SIP 4.19.23 | [#37072](https://github.com/qgis/QGIS/issues/37072) | [PR #37116](https://github.com/qgis/QGIS/pull/37116) | [PR #37250](https://github.com/qgis/QGIS/pull/37250) |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Paul Blottiere](https://hytech-imaging.fr/)
### Funkcja: Poprawki błędów autorstwa Juliena Cabiecesa
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Odtwarzalna awaria podczas używania QgsMapCanvas.items() z warstwami Oracle | [#33791](https://github.com/qgis/QGIS/issues/33791) | [PR #36240](https://github.com/qgis/QGIS/pull/36240) | [PR #36246](https://github.com/qgis/QGIS/pull/36246) |
| Podziały wierszy są ignorowane w panelu pomocy wyrażeń użytkownika | [#36191](https://github.com/qgis/QGIS/issues/36191) | [PR #36249](https://github.com/qgis/QGIS/pull/36249) | [PR #36387](https://github.com/qgis/QGIS/pull/36387) |
| \"Edytuj wyrażenie użytkownika\" nie pozwala zmienić nazwy wyrażenia użytkownika | [#36192](https://github.com/qgis/QGIS/issues/36192) | [PR #36349](https://github.com/qgis/QGIS/pull/36349) | N/A |
| Nie można zmienić etykiet klas symbolizacji rastra | [#36172](https://github.com/qgis/QGIS/issues/36172) | [PR #36376](https://github.com/qgis/QGIS/pull/36376) | [PR #36533](https://github.com/qgis/QGIS/pull/36533) |
| Awaria, gdy warstwa jest niedostępna | [#33300](https://github.com/qgis/QGIS/issues/33300) | Nie można odtworzyć | N/A |
| Zaznaczanie wyrażeniem zwraca błędne wyniki przy dzieleniu wartości pola całkowitoliczbowego w plikach Shapefile | [#35449](https://github.com/qgis/QGIS/issues/35449) | [PR #2531](https://github.com/OSGeo/gdal/pull/2531) | N/A |
| Użycie concat(field1, field2) powoduje dołączenie 0 zamiast pustego ciągu znaków (\'\'), jeśli którekolwiek z pól ma wartość NULL | [#36112](https://github.com/qgis/QGIS/issues/36112) | [PR #36521](https://github.com/qgis/QGIS/pull/36521) | [PR #36529](https://github.com/qgis/QGIS/pull/36529) |
| Zablokowanie w oknie ostatnich projektów podczas otwierania pustego pliku w wersji 3.10.3 | [#34809](https://github.com/qgis/QGIS/issues/34809) | Nie można odtworzyć | N/A |
| QGIS ulega awarii podczas pobierania elementów sceny mapCanvas, jeśli obiekty są zidentyfikowane | [#34457](https://github.com/qgis/QGIS/issues/34457) | [PR #36439](https://github.com/qgis/QGIS/pull/36439) | [PR #36450](https://github.com/qgis/QGIS/pull/36450) |
| sortowanie według kolumny z relacją wartości jest niespójne | [#36114](https://github.com/qgis/QGIS/issues/36114) | [PR #36776](https://github.com/qgis/QGIS/pull/36776) | [PR #36887](https://github.com/qgis/QGIS/pull/36887) |
| Brakujące punkty (w zależności od skali widoku mapy) w warstwie wirtualnej opartej na pliku sqlite | [#36054](https://github.com/qgis/QGIS/issues/36054) | [PR #36792](https://github.com/qgis/QGIS/pull/36792) | [PR #36718](https://github.com/qgis/QGIS/pull/36718) |
| Projekt jest modyfikowany natychmiast po poruszeniu kursorem w widoku mapy | [#36796](https://github.com/qgis/QGIS/issues/36796) | [PR #36797](https://github.com/qgis/QGIS/pull/36797) | [PR #36718](https://github.com/qgis/QGIS/pull/36718) |
| Ustawiony filtr stosowany do niewłaściwej \"wersji\" tabeli w przypadku wielu typów geometrii | [#34982](https://github.com/qgis/QGIS/issues/34982) | [PR #36801](https://github.com/qgis/QGIS/pull/36801)[PR #36718](https://github.com/qgis/QGIS/pull/36718) |  |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Julien Cabieces](https://www.oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Bertranda Rixa
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Narzędzie wierzchołków nadpisuje globalne parametry przyciągania | [#36229](https://github.com/qgis/QGIS/issues/36229) | [PR #36231](https://github.com/qgis/QGIS/pull/36231) | N/A |
| Awaria QGIS przy wywołaniu metody QgsGeometry dla pustej kolekcji | [#36142](https://github.com/qgis/QGIS/issues/36142) | [PR #36351](https://github.com/qgis/QGIS/pull/36351) | N/A |
| Maskowanie selektywne: widmowe linie na ciemnym tle | [#34650](https://github.com/qgis/QGIS/issues/34650) | [PR #36697](https://github.com/qgis/QGIS/pull/36697) | N/A |
| Maskowanie selektywne: problem z kryciem maski | [#34947](https://github.com/qgis/QGIS/issues/34947) | [PR #36697](https://github.com/qgis/QGIS/pull/36697) | N/A |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Bertrand Rix](https://www.oslandia.com/)
### Funkcja: Poprawki błędów autorstwa Sebastiena Peilleta
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| \[Oracle\]Błąd przy zapisie geometrii z powodu nieprawidłowych wartości domyślnych #34482 | [#34482](https://github.com/qgis/QGIS/issues/34482) | [PR #36769](https://github.com/qgis/QGIS/pull/36769) | N/A |
| Nieprawidłowe zapytanie o wartość domyślną kolumny daty w warstwie Oracle | [#32401](https://github.com/qgis/QGIS/issues/32401) | [PR #36769](https://github.com/qgis/QGIS/pull/36769) | N/A |
| Brak pól w ustawieniu „Widoczność według wyrażenia” dla grupy w formularzu typu „przeciągnij i upuść” | [#35196](https://github.com/qgis/QGIS/issues/35196) | [PR #36824](https://github.com/qgis/QGIS/pull/36824) | N/A |
| Niestandardowe skale projektu są wyświetlane w notacji naukowej | [#36859](https://github.com/qgis/QGIS/issues/36859) | [PR #36860](https://github.com/qgis/QGIS/pull/36860) | N/A |
| Oracle : tabele są wyświetlane raz dla poligonów i raz dla multipoligonów, ale w obu przypadkach pokazują wszystkie geometrie | [#32521](https://github.com/qgis/QGIS/issues/32521) | [PR #34358](https://github.com/qgis/QGIS/pull/34358) | N/A |
| Nie można ustawić wartości min/max na liczby z częścią ułamkową w symbolizacji rastra w wersjach QGIS dla Linuksa | [#33859](https://github.com/qgis/QGIS/issues/33859) | [PR #37136](https://github.com/qgis/QGIS/pull/37136) | N/A |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Funkcję opracował [Sebastien Peillet](https://www.oslandia.com/)
### Nowość: Poprawki błędów autorstwa Alexandra Bruya
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Kopiowanie skróconej zmiennej kopiuje skrócony tekst zamiast oryginalnego | [#30641](https://github.com/qgis/QGIS/issues/30641) | [PR #36554](https://github.com/qgis/QGIS/pull/36554) | [PR #36576](https://github.com/qgis/QGIS/pull/36576) |
| Wyłączenie trybu edycji wielu obiektów nie przywraca widoku tabeli | [#25099](https://github.com/qgis/QGIS/issues/25099) | [PR #36541](https://github.com/qgis/QGIS/pull/36541) | [PR #36630](https://github.com/qgis/QGIS/pull/36630) |
| Przetwarzanie GRASS: brak nazwy parametru | [#36520](https://github.com/qgis/QGIS/issues/36520) | [PR #36644](https://github.com/qgis/QGIS/pull/36644) | [PR #36690](https://github.com/qgis/QGIS/pull/36690) |
| Naprawiono przekierowywanie wyników ze standardowego wyjścia (stdout) do plików tymczasowych w algorytmach przetwarzania GRASS | nie zgłoszono | [PR #36618](https://github.com/qgis/QGIS/pull/36618) | [PR #36684](https://github.com/qgis/QGIS/pull/36684) |
| Naprawiono algorytm r.tileset z GRASS | nie zgłoszono | [PR #36645](https://github.com/qgis/QGIS/pull/36645) | [PR #36695](https://github.com/qgis/QGIS/pull/36695) |
| QgsRasterTerrainAnalysisPlugin: sprawdzanie wartości zwracanej przez QgsRelief::processRaster() | [#17452](https://github.com/qgis/QGIS/issues/17452) | [PR #36731](https://github.com/qgis/QGIS/pull/36731) | [PR #36740](https://github.com/qgis/QGIS/pull/36740) |
| Histogram dla stylu stopniowanego we właściwościach warstwy znika, gdy okno właściwości warstwy jest zbyt małe | [#25197](https://github.com/qgis/QGIS/issues/25197) | [PR #36732](https://github.com/qgis/QGIS/pull/36732) | [PR #36749](https://github.com/qgis/QGIS/pull/36749) |
| Eksportowanie obrazu z opcją atlasu \"Zapisz plik georeferencji\" prowadzi do nieprawidłowego nadawania nazwy plikowi georeferencji (brakuje tekstu po kropce) | [#34523](https://github.com/qgis/QGIS/issues/34523) | [PR #36742](https://github.com/qgis/QGIS/pull/36742) | [PR #36748](https://github.com/qgis/QGIS/pull/36748) |
| \"Ponowne uruchomienie QGIS\" z okna dialogowego raportu o awarii nie otwiera ponownie projektu | [#25532](https://github.com/qgis/QGIS/issues/25532) | [PR #36736](https://github.com/qgis/QGIS/pull/36736) | [PR #36750](https://github.com/qgis/QGIS/pull/36750) |
| Eksport stylu rastra do SLD działa tylko wtedy, gdy plik wynikowy ma przyrostek .sld | [#35944](https://github.com/qgis/QGIS/issues/35944) | [PR #36774](https://github.com/qgis/QGIS/pull/36774) | [PR #36795](https://github.com/qgis/QGIS/pull/36795) |
| \[Menedżer stylów\] Brak kategorii Ulubione w oknie dialogowym \"Wybierz według grupy\" otwieranym z \"Eksportuj symbole\" | [#27315](https://github.com/qgis/QGIS/issues/27315) | [PR #36793](https://github.com/qgis/QGIS/pull/36793) | niekrytyczny |
| Interpolacja TIN - problemy z formatem i rozmiarem rastra wynikowego | [#31970](https://github.com/qgis/QGIS/issues/31970) | [PR #36822](https://github.com/qgis/QGIS/pull/36822) | [PR #36844](https://github.com/qgis/QGIS/pull/36844) |
| Panel warstw: \"Edytuj symbol\" nie działa, jeśli dla reguły nie zdefiniowano symbolu (w renderowaniu opartym na regułach) | [#23048](https://github.com/qgis/QGIS/issues/23048) | [PR #36954](https://github.com/qgis/QGIS/pull/36954) | niekrytyczny |
| Przesunięcie atrybutów w wynikach algorytmu Obszar obsługi | nie zgłoszono | [PR #37074](https://github.com/qgis/QGIS/pull/37074), [PR #37097](https://github.com/qgis/QGIS/pull/37097) | N/A |
| Środowisko testowe modułu przetwarzania nie zaokrągla wartości rzutowanych na liczby | nie zgłoszono | [PR #37234](https://github.com/qgis/QGIS/pull/37234) | N/A |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował Alexander Bruy
### Funkcja: Poprawki błędów autorstwa Nyalla Dawsona
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Naprawiono wyciek pamięci w module renderującym siatkę 3D | nie zgłoszono | [Zmiana 4b5a63d](https://github.com/qgis/QGIS/commit/4b5a63d11b7ea5baf6931c8abf86e132c706c1be) | N/A |
| Naprawiono zawieszanie się programu podczas renderowania podglądów symboli o rozmiarach w jednostce „Metry w jednostkach mapy” | [#28690](https://github.com/qgis/QGIS/issues/28690) | [Zmiana 7c6286f](https://github.com/qgis/QGIS/commit/7c6286f8dfb7cc24e5b06c9ab950d9dd55fac517) | Nie \-- zbyt daleko idące zmiany |
| Naprawiono czcionkę w edytorze kodu CSS | nie zgłoszono | [Zmiana 63cb42c](https://github.com/qgis/QGIS/commit/63cb42c298ef5ab732274bce205e49171b797ae4) | niekrytyczny |
| Naprawiono renderowanie wyrażeń generatora geometrii, które zwracają kolekcje geometrii | [#35356](https://github.com/qgis/QGIS/issues/35356) | [Zmiana be281c49](https://github.com/qgis/QGIS/commit/be281c49b7932a1d0d0e3cb4dce7af17f5b201a9) | Nie \-- zbyt daleko idące zmiany |
| \[przetwarzanie\] Poprawnie udostępniono wejścia daty i czasu (i szereg innych) jako wejścia dla wyrażeń w modelu | [#37219](https://github.com/qgis/QGIS/issues/37219) | [Zmiana 281356a](https://github.com/qgis/QGIS/commit/281356aa4e951db5cd2782b53a7261c7343c4ca7) | N/A |
| Usunięcie wszystkich ostrzeżeń o użyciu przestarzałych elementów Qt 5.14 | nie zgłoszono | [Zmiana 3717adc](https://github.com/qgis/QGIS/commit/3717adcef6315f4b9a0089bfc2393cede937b644) | Nie \-- zbyt daleko idące zmiany |
| \[symbolizacja\] Zapewnienie, że podczas renderowania geometrii wieloczęściowej symbol generatora geometrii jest renderowany tylko raz, a nie osobno dla każdej części | [#23730](https://github.com/qgis/QGIS/issues/23730) | [Zmiana d98fe9f](https://github.com/qgis/QGIS/commit/d98fe9f989f3b0677282acdf2ba99f4aa4fa08cc) | Nie \-- zbyt daleko idące zmiany |
| \[układ\] Zastosowanie działania przycisku \"pokaż liczbę obiektów\" do wszystkich zaznaczonych indeksów | [#37194](https://github.com/qgis/QGIS/issues/37194) | [Zmiana 671cebc](https://github.com/qgis/QGIS/commit/671cebcf817e2b6fc17ce0307edf7fa377b665d3) | Nie \-- zbyt daleko idące zmiany |
| Naprawa błędu powodującego utratę ustawienia kontenera \"pokaż jako ramkę grupy\" przy zamykaniu okna dialogowego właściwości warstwy | [#37205](https://github.com/qgis/QGIS/issues/37205) | [Zatwierdzenie 803f507](https://github.com/qgis/QGIS/commit/803f507d45f99534dbc03ab5300e6137da36cd59) | N/A |
| Użyj jeszcze bardziej stanowczych sformułowań, aby zniechęcić użytkowników do tworzenia własnych odwzorowań za pomocą ciągów znaków Proj | [#37204](https://github.com/qgis/QGIS/issues/37204) | [Zatwierdzenie 7ec4968](https://github.com/qgis/QGIS/commit/7ec4968aa9dcb2107b00c1caaeb6ae575498bc3c) | Nie \-- zmiana tekstu |
| Używaj konsekwentnie terminu \"znaczniki\" w widżecie wypełnienia centroidem | [#37106](https://github.com/qgis/QGIS/issues/37106) | [Zatwierdzenie 2596b6b](https://github.com/qgis/QGIS/commit/2596b6be858a17533d1e16fca8ff8afc5d222564) | Nie \-- zmiana tekstu |
| Poprawki obsługi list numerowanych w dox/PyQGIS API | nie zgłoszono | [Zatwierdzenie 74400c7](https://github.com/qgis/QGIS/commit/74400c7ff88d563dad74dad41860f9b603214973) | Nie |
| Napraw odsyłacze w dokumentacji PyQGIS | nie zgłoszono | [Zatwierdzenie 81a9db9](https://github.com/qgis/QGIS/commit/81a9db9f57706cba9b11e4372dd1bf50fcd7bc6a) | Nie |
| \[układy\] Naprawiono błąd, przez który połączenie sortowania tabeli atrybutów z filtrem obiektów skutkowało pustymi tabelami | [#36341](https://github.com/qgis/QGIS/issues/36341) | [Zmiana 24897ab](https://github.com/qgis/QGIS/commit/24897ab86a7f11be196d8d705fa3307b05e0e53d) | N/A |
| Naprawiono renderowanie odnośników do obróconych etykiet | [#36681](https://github.com/qgis/QGIS/issues/36681) | [Zmiana 2bb4aad](https://github.com/qgis/QGIS/commit/2bb4aad8c9b7238bd6ff6dc9a90a28c8625e859e) | N/A |
| Naprawiono obsługę wyników GRASS w modelach przetwarzania | [#36379](https://github.com/qgis/QGIS/issues/36379) | [Zmiana ef19911](https://github.com/qgis/QGIS/commit/ef19911f1132dc5720a4068f059a0322d7511e2b) |  |
| Naprawiono nieprawidłowe upraszczanie wektorowych zestawów danych do prostokątów w widokach z niektórymi układami współrzędnych | [#36898](https://github.com/qgis/QGIS/issues/36898) | [Zmiana 47fba10](https://github.com/qgis/QGIS/commit/47fba106dd9d057e6691dcca392efacbe31ad9ff) | Nie \-- zbyt daleko idące zmiany |
| Naprawiono formatowanie elementów list w dokumentacji PyQGIS | nie zgłoszono | [Zmiana 84ec481](https://github.com/qgis/QGIS/commit/84ec481aa8f3d3bb487272122414c765e77a2ea2) | N/A |
| \[przetwarzanie\] Naprawiono ręczne wprowadzanie wartości zasięgu w widżecie | [#36787](https://github.com/qgis/QGIS/issues/36787) | [Zmiana ccc34c7](https://github.com/qgis/QGIS/commit/ccc34c76e714e5f6f87d2a329ca048896eb4c87f) | N/A |
| \[ozdobniki\] Używaj poprawnej metody obliczania długości na elipsoidzie przy wyznaczaniu rozmiaru ozdobnika podziałki | [#28407](https://github.com/qgis/QGIS/issues/28407) | [Zatwierdzenie af19cea](https://github.com/qgis/QGIS/commit/af19cea5acc90a6cc19d116dd35739059d0c5f83) | [PR 36718 Zatwierdzenie a91309d](https://github.com/qgis/QGIS/pull/36718/commits/a91309ddbc0a430dc3bbcf48070bc565296ac551) |
| Napraw zbieranie geometrii typu Triangle po teselacji | [#36638](https://github.com/qgis/QGIS/issues/36638) | [Zatwierdzenie df46fba](https://github.com/qgis/QGIS/commit/df46fba33823415b8310c986795f8c51550a0fa6) | Nie \-- zbyt daleko idące zmiany |
| Napraw błąd zapisu geometrii typu trójkąt za pomocą QgsVectorFileWriter | [#36638](https://github.com/qgis/QGIS/issues/36638) | [Zatwierdzenie e0c03f9](https://github.com/qgis/QGIS/commit/e0c03f9f0848490f358876ae5be6973961700bc9) | Nie \-- zbyt daleko idące zmiany |
| Napraw pogorszenie jakości wyników teselacji | [#37077](https://github.com/qgis/QGIS/issues/37077) | [Zatwierdzenie 61e7a5f](https://github.com/qgis/QGIS/commit/61e7a5fc90154bd4d35fea7d6cbd413ce61fa02e) | N/A |
| Naprawiono ignorowanie ciągu znaków definiującego podzbiór warstwy, gdy OGR odmawia przyjęcia skompilowanego wyrażenia żądania obiektów | [#37073](https://github.com/qgis/QGIS/issues/37073) | [Zatwierdzenie b5b4221](https://github.com/qgis/QGIS/commit/b5b42218af5cbfca82f3b0a4d5a521e3d330f550) | [PR 36718 Zatwierdzenie f486cf6](https://github.com/qgis/QGIS/pull/36718/commits/f486cf6e6dadb2d0690f167620c90f4efddb3c4a) |
| \[legendy\] Naprawiono błędne renderowanie legendy sterowane danymi w projektancie układu | [#36765](https://github.com/qgis/QGIS/issues/36765) | [Zatwierdzenie 8d00ae8](https://github.com/qgis/QGIS/commit/8d00ae8638a09cb9a4c9ecd5d1fec3b352050cdd) | Nie \-- zbyt daleko idące zmiany |
| Wyeliminowano niektóre ostrzeżenia podczas uruchamiania QGIS | nie zgłoszono | [Zatwierdzenie 013f682](https://github.com/qgis/QGIS/commit/013f682bd3c6addd163a78d3776c578ae37377c6) | N/A |
| Umieszczono zakładkę 3D we właściwym miejscu we właściwościach warstwy wektorowej | [#35010](https://github.com/qgis/QGIS/issues/35010) | [Zatwierdzenie ce9f5194](https://github.com/qgis/QGIS/commit/ce9f519468d46bb6fe6dd0bc68efd7d58129be68) | N/A |
| Naprawiono błąd, przez który zakładka 3D nie była aktywowana przy ponownym otwieraniu właściwości warstwy wektorowej | [#35011](https://github.com/qgis/QGIS/issues/35011) | [Zmiana 3c0ecbf](https://github.com/qgis/QGIS/commit/3c0ecbfd79e1924cd01143324cdc26fe4a68f748) | N/A |
| \[etykietowanie\] Naprawiono nieprawidłowe rozmieszczanie etykiet po przesunięciu \'nieumieszczonej\' etykiety | nie zgłoszono | [Zmiana cbfb7f4](https://github.com/qgis/QGIS/commit/cbfb7f4ce25e10aab5f7b8cee147afb801042704) | [PR 36718 Zmiana 9189dec](https://github.com/qgis/QGIS/pull/36718/commits/9189dec7633b2eb6a1075bb35c2f90f6b90ba63a) |
| Nie blokuj tworzenia nowych plików GeoPackage w oknie dialogowym „Zapisz jako” dla warstwy wektorowej | nie zgłoszono | [Zmiana 8ccd127](https://github.com/qgis/QGIS/commit/8ccd127f4d8bf66fb04b6484147ed116acf66d91) | N/A |
| \[przeglądarka\] Udoskonalono metodę refreshConnections, aby uniknąć wywoływania pełnego odświeżania CAŁEJ zawartości przeglądarki | [#37007](https://github.com/qgis/QGIS/issues/37007) | [Zmiana a9d6b04](https://github.com/qgis/QGIS/commit/a9d6b04f776b80acd1a97f48c7ed10e3599618b6) | Nie \-- zbyt daleko idące zmiany |
| \[3D\] Podczas wyświetlania krawędzi nie uwzględniano wysokości poligonu określonej na podstawie danych | nie zgłoszono | [Zatwierdzenie e516231](https://github.com/qgis/QGIS/commit/e516231bb2854405ea78a0cec40ad96295e9f8c6) | N/A |
| Poprawki trybu etykietowania \"Pokaż wszystkie\" | nie zgłoszono | [Zatwierdzenie 2b91bd0](https://github.com/qgis/QGIS/commit/2b91bd0cafff66f14ceb49b104bf2f2cc6ae714d) | N/A |
| \[3d\] Naprawa błędu powodującego brak wyświetlania obiektów po reprojekcji | [#34824](https://github.com/qgis/QGIS/issues/34824) | [Zatwierdzenie 62bd026](https://github.com/qgis/QGIS/commit/62bd0267439a65f94a5cd9cb886bbb4e4780cdf0) | N/A |
| \[przetwarzanie\] Dodanie ustawienia w metadanych parametrów pliku docelowego, które pozwala uniknąć monitu o potwierdzenie nadpisania pliku | [#37011](https://github.com/qgis/QGIS/issues/37011) | [Zatwierdzenie e81af2c](https://github.com/qgis/QGIS/commit/e81af2c9e10dc2a2e220c815cb9e531f7dba838d) | N/A |
| Zapobieganie błędnemu stosowaniu antyaliasingu podczas renderowania niektórych obiektów (takich jak etykiety mapy), gdy nie jest to pożądane | [#36964](https://github.com/qgis/QGIS/issues/36964) | [Zatwierdzenie bab83844](https://github.com/qgis/QGIS/commit/bab838444cb55fc479d2f3dfa3b19d8ce80e73af) | Nie \-- zbyt daleko idące zmiany |
| Zapewnienie pobierania podczas renderowania pól wymaganych przez tła etykiet wykorzystujące symbole znaczników | [#36944](https://github.com/qgis/QGIS/issues/36944) | [Zmiana 8fb8e45](https://github.com/qgis/QGIS/commit/8fb8e45d516611f09bf28e3832c3c6214f16c4a2) | Nie \-- zbyt daleko idące zmiany |
| \"Naprawa niedziałających przycisków \"\"powiększ do obiektów\"\" i \"\"migaj obiektami\"\" po otwarciu trybu filtrowania w formularzu atrybutów\" | [#34506](https://github.com/qgis/QGIS/issues/34506) | [Zmiana 6b2795](https://github.com/qgis/QGIS/commit/6b27958948db2c88ae72b0b9ff99fc8aa8522bf2) | N/A |
| Zapobieganie uszkodzeniom miniaturek projektu w niektórych okolicznościach | nie zgłoszono | [Zmiana f404e6e](https://github.com/qgis/QGIS/commit/f404e6e162df954ffb200d550b6c32375b7270c1) | N/A |
| Automatyczne przenoszenie fokusu do pola wyszukiwania po otwarciu okna dialogowego \"dodaj warstwę do legendy\" | [#36905](https://github.com/qgis/QGIS/issues/36905) | [Zmiana 019e494](https://github.com/qgis/QGIS/commit/019e494f1d61851ea192900a2cc9cce460d1ea73) | niekrytyczny |
| \[przetwarzanie\] Ustawienie prawidłowego typu warstwy wynikowej dla algorytmu Punkt do warstwy | [#36941](https://github.com/qgis/QGIS/issues/36941) | [Zmiana 7ee85cd](https://github.com/qgis/QGIS/commit/7ee85cd93cb5e0b623feaad2ef1ce9ea8f654bac) | N/A |
| \"Ograniczenie działania skrótu Ctrl+C do widoku mapy przy kopiowaniu obiektów, a w konsoli Pythona do widżetu konsoli\" | [#27035](https://github.com/qgis/QGIS/issues/27035) (i wiele innych) | [Zmiana 873716c](https://github.com/qgis/QGIS/commit/873716c6fa17298868060a6517205ad7bea78a72) | Nie \-- zbyt daleko idące zmiany |
| Zapamiętywanie położenia okien projektanta układów | [#36907](https://github.com/qgis/QGIS/issues/36907) | [Zmiana 97d31d0](https://github.com/qgis/QGIS/commit/97d31d025fe2264afadcf6afcb3eb6ebcfe9e91d) | niekrytyczny |
| Naprawa awarii przy nadmiernym powiększaniu etykiet | [#36346](https://github.com/qgis/QGIS/issues/36346) | [Zmiana 3aa5e56](https://github.com/qgis/QGIS/commit/3aa5e56d3c3dbb61f2a28c4874593aa401957ed3) | [Zmiana a22635b](https://github.com/qgis/QGIS/commit/a22635bb64ae6d2a46715bd1208463e22b6080ae) |
| \[przetwarzanie\] Umożliwienie określenia warstwy nadrzędnej dla wejść mapowania pól w modelach | [#26493](https://github.com/qgis/QGIS/issues/26493) | [Zmiana b8d4a39](https://github.com/qgis/QGIS/commit/b8d4a39b58465f93f45ed886e77411c194f44132) | Nie \-- zbyt daleko idące zmiany |
| Popraw położenie strzałki menu \'wyczyść wszystko\' na pasku komunikatów na ekranach HiDPI | nie zgłoszono | [Zmiana 8a9975b](https://github.com/qgis/QGIS/commit/8a9975b4ff6b7a8a79bef05230db28754500fa40) | niekrytyczny |
| Zawsze odświeżaj repozytoria wtyczek, gdy użytkownik ręcznie wywoła odświeżanie | [#34351](https://github.com/qgis/QGIS/issues/34351) | [Zmiana 98603b7](https://github.com/qgis/QGIS/commit/98603b78660e05334c7b34ea3722533164f9553b) | [PR 36718 Zmiana 0fcf6dc](https://github.com/qgis/QGIS/pull/36718/commits/0fcf6dc08289fb549c9bace24a70ed4a50bdd959) |
| \[3D\] Udostępnij dostawcę algorytmów 3D w Pythonie | [#36661](https://github.com/qgis/QGIS/issues/36661) | [Zmiana 1f835df](https://github.com/qgis/QGIS/commit/1f835dfa9af51204ea1182df7bf722d84b223645) | Nie \-- zbyt daleko idące zmiany |
| \[symbolizacja\] Nie wymuszaj rasteryzacji przy eksporcie wypełnień wzorem punktowym | [#16100](https://github.com/qgis/QGIS/issues/16100) | [Zmiana 23396b7c](https://github.com/qgis/QGIS/commit/23396b7c864d00fc164db8c80d704a1ffc430ac1) | Nie \-- zbyt daleko idące zmiany |
| \[układy\] Nie odświeżaj obszaru mapy wielokrotnie podczas eksportu atlasu | [#30144](https://github.com/qgis/QGIS/issues/30144) | [Zmiana 57519e9](https://github.com/qgis/QGIS/commit/57519e9faa95fbfe6196134d9128caee48cb4b84) | niekrytyczny |
| \[przetwarzanie\] Naprawiono błąd dwukrotnego obliczania parametru wyjściowego algorytmu warp | [#30095](https://github.com/qgis/QGIS/issues/30095) | [Zmiana adeca2f](https://github.com/qgis/QGIS/commit/adeca2f586203913ae3702531b32579ed4c14344) |  |
| Poprawiono nieprawidłowy komunikat ostrzegawczy przy wyłączaniu podglądu atlasu | nie zgłoszono | [Zmiana 3b0af960](https://github.com/qgis/QGIS/commit/3b0af960dd90af15cbe32e2fd7642408031e70f5) | N/A |
| Przyspieszono działanie paska komunikatów, gdy wyświetlanych jest wiele komunikatów | [#29698](https://github.com/qgis/QGIS/issues/29698) | [Zmiana 5dd29f0](https://github.com/qgis/QGIS/commit/5dd29f065e57fde532a21ae1bc9311aef9378455) | Nie \-- zbyt daleko idące zmiany |
| Naprawiono błąd obliczania zorientowanego minimalnego prostokąta ograniczającego występujący w niektórych przypadkach | [#36632](https://github.com/qgis/QGIS/issues/36632) | [Zmiana 97d0988](https://github.com/qgis/QGIS/commit/97d098884a7889346739d61bd9048e9dcf942d11) | [PR 36718, zmiana 68c6a0e](https://github.com/qgis/QGIS/pull/36718/commits/68c6a0e31dc58fa23621e872739df9efded6e6b7) |
| Zapewniono, że krycie symbolu jest zawsze ignorowane dla zaznaczeń | [#27859](https://github.com/qgis/QGIS/issues/27859) | [Zmiana 4de6a53](https://github.com/qgis/QGIS/commit/4de6a53235a6f7bd657c60d4f4d7160ed371d9df) | [PR 36718, zmiana 99eb710](https://github.com/qgis/QGIS/pull/36718/commits/99eb710f89be0c6adc9acfdd888e366e6f2b796f) |
| Usunięto problem losowej kolejności sortowania symboli w oknie dialogowym eksportu symboli | [#20572](https://github.com/qgis/QGIS/issues/20572) | [Zmiana 987310f](https://github.com/qgis/QGIS/commit/987310fe90de2b21deb5c2564eb051e1d72548b2) | [PR 36718, zmiana bfa6058](https://github.com/qgis/QGIS/pull/36718/commits/bfa60586e10735a6b670cd349dd8b9efd2ab2762) |
| Umożliwiono wyczyszczenie pola wag mapy cieplnej | [#20256](https://github.com/qgis/QGIS/issues/20256) | [Zmiana 3961fa2](https://github.com/qgis/QGIS/commit/3961fa26f53e411c5c83b50e006df739ebda4c3e) | [PR 36718 Zmiana d2600d6](https://github.com/qgis/QGIS/pull/36718/commits/d2600d6d2cb765cb0641347ac342a74f663e4ba5) |
| Oznaczono algorytm SAGA \'Złącz warstwy\' jako mający znane problemy | [#36375](https://github.com/qgis/QGIS/issues/36375) | [Zmiana f676c821](https://github.com/qgis/QGIS/commit/f676c821d9d9ff2d6e509d881ba2ea1853a34051) | N/A |
| Zastosowano obejście nietypowego błędu w bibliotece Qt, w wyniku którego mechanizm rysujący używający półprzezroczystego pędzla o wzorze innym niż pełne wypełnienie nieprawidłowo stosuje krycie pędzla do pióra podczas eksportu na urządzenia drukujące | [#36580](https://github.com/qgis/QGIS/issues/36580) | [Zmiana 38c8218](https://github.com/qgis/QGIS/commit/38c82187a65d8b4833f2c633a69a4d937a8725eb) | [PR 36718 Zmiana a562b67](https://github.com/qgis/QGIS/pull/36718/commits/a562b678438d26c1f80486fdfff422d70c8c6329) |
| Poprawiono komunikat mechanizmu nadzorowania wtyczek i wygodę jego obsługi | nie zgłoszono | [Zmiana 150b373](https://github.com/qgis/QGIS/commit/150b373c7ae61c0548ab0803f9b30a36b15e7ab4) | Nie \-- zbyt daleko idące zmiany |
| \"\[układy\] Dodano ostrzeżenie wyświetlane, gdy podczas podglądu atlasu napotkano obiekt bez geometrii, a co najmniej jedna mapa jest sterowana obiektem atlasu\" | [#36556](https://github.com/qgis/QGIS/issues/36556) | [Zmiana 6ce84d2](https://github.com/qgis/QGIS/commit/6ce84d2c347f49c9aae0c1953e2b2529228db430) | Nie \-- zbyt daleko idące zmiany |
| Unikaj ostrzeżeń PROJ \'obiekt nie jest operacją złożoną\' | nie zgłoszono | [Zmiana 6baa209](https://github.com/qgis/QGIS/commit/6baa209285f452e5996537b1b0f1b5d924d5c59b) |  |
| \"Napraw błąd powodujący utratę definicji układu współrzędnych przez warstwy tymczasowe, jeśli z układem nie jest powiązana instytucja definiująca\" | [#36241](https://github.com/qgis/QGIS/issues/36241) | [Zmiana e23a49a](https://github.com/qgis/QGIS/commit/e23a49a6b858cad9373c3bfb9ad66525622ce9ee) | [PR 36718 Zmiana c9350eb](https://github.com/qgis/QGIS/pull/36718/commits/c9350eb7439a29ac8ff3734cd7866f2403e3646e) |
| Zaimplementuj wykrywanie indeksu przestrzennego dla dostawcy danych OGR | [#30530](https://github.com/qgis/QGIS/issues/30530) | [Zmiana f20801a](https://github.com/qgis/QGIS/commit/f20801a8bb3f23576e5e0d2abc6d3229e5044200) | [PR 36718 Zmiana 536906e](https://github.com/qgis/QGIS/pull/36718/commits/536906ec6375b70d88767e58a08550369a25d1a0) |
| Napraw nieprawidłowy tytuł okna dialogowego właściwości warstwy rastrowej | [#35510](https://github.com/qgis/QGIS/issues/35510) | [Zmiana 2099261](https://github.com/qgis/QGIS/commit/2099261230f82c5cd4439538e38754947c8f6bd6) | [PR 36718 Zmiana e809f48](https://github.com/qgis/QGIS/pull/36718/commits/e809f48cb9aaf03dfe8671c2d885f99b4a91922b) |
| Nie próbuj identyfikować układów współrzędnych utworzonych wyłącznie na potrzeby definicji elipsoid | nie zgłoszono | [Zmiana 15b318b](https://github.com/qgis/QGIS/commit/15b318b50de9131ed1dd6bbf73ae5eb7572579a7) | Nie \-- zbyt daleko idące zmiany |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Nyall Dawson](https://north-road.com/)
### Funkcja: Poprawki błędów autorstwa Denisa Rouzauda
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| umożliw sortowanie tabeli atrybutów według pola niewidocznego w tabeli | [#25671](https://github.com/qgis/QGIS/issues/25671) | [PR #36236](https://github.com/qgis/QGIS/pull/36236) | N/A |
| napraw zależności w drzewie warstw (wyświetlanie symboli i warstwy głównej) | nie zgłoszono | [PR #37000](https://github.com/qgis/QGIS/pull/37000) | N/A |
| napraw edytor wyrażeń: sprawdzanie składni nie działa, gdy tabela jest pusta | [#37100](https://github.com/qgis/QGIS/issues/37100) | [PR #37137](https://github.com/qgis/QGIS/pull/37137) | N/A |
| Naprawa ustawiania obiektu w widżecie podglądu wyrażenia | [#37214](https://github.com/qgis/QGIS/issues/37214) | [PR #37221](https://github.com/qgis/QGIS/pull/37221) | N/A |
| Zawieszanie się podczas wyświetlania tabeli atrybutów warstwy WFS | [#37224](https://github.com/qgis/QGIS/issues/37224) | jeszcze nie naprawiono | N/A |
| Wyszukiwanie w tabelach zawierających więcej niż 100 wpisów wyświetla błędną wartość w elementach formularza „Odwołanie do relacji” | [#37266](https://github.com/qgis/QGIS/issues/37266) | [PR #37280](https://github.com/qgis/QGIS/pull/37280) | [PR #37286](https://github.com/qgis/QGIS/pull/37286) |

Tę funkcję sfinansowało [QGIS.ORG (z darowizn i składek za członkostwo wspierające)](https://www.qgis.org/)

Tę funkcję opracował [Denis Rouzaud](https://www.opengis.ch/)
### Funkcja: Poprawki błędów autorstwa Auduna Ellertsena
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.10 (GitHub) |
| --- | --- | --- | --- |
| Obsługa importu warstw z polami binarnymi w SpatiaLite | [#36705](https://github.com/qgis/QGIS/issues/36705) | [PR #36744](https://github.com/qgis/QGIS/pull/36744) | N/A |
| Obsługa importu warstw z polami binarnymi w PostGIS | [#36705](https://github.com/qgis/QGIS/issues/36705) | [PR #36708](https://github.com/qgis/QGIS/pull/36708) | [PR #36720](https://github.com/qgis/QGIS/pull/36720) |

Tę funkcję sfinansowała firma [Kongsberg Digital](https://www.kongsberg.com/digital/)

Tę funkcję opracował [Audun Ellertsen](https://github.com/audun/)

{{<content-end >}}
