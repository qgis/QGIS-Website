---
draft: 'true'

---
# Wykorzystanie QGIS w planowaniu urbanistycznym w gminie Montecchio Maggiore, Vicenza, Włochy
Montecchio Maggiore to małe miasto w środkowo-zachodniej części obszaru Vicenzy (około 24.000 mieszkańców). Podobnie jak wiele innych włoskich gmin zajmuje się planowaniem przestrzennym miasta, w szczególności planowaniem urbanistycznym i tak zwanym „planem odnowy”, czyli PDR \-\-- Piani Di Recupero. To narzędzie urbanistyczne jest przeznaczone dla zabytkowego obszaru w centrum miasta i wymaga szczegółowego opracowania: określenia stanu zachowania budynków, ich przeznaczenia oraz istotnych informacji historycznych w drodze inwentaryzacji i opracowania jej wyników w celu sporządzenia rysunków rzutów i elewacji. W tym celu gmina korzystała z QGIS, a także z bazy danych Postgresql/Postgis, kodu PHP, pakietu Libreoffice i programu QCAD (LibreCAD).
## Zadanie
![Schemat przebiegu pracy](./images/italy_vicenza1.png){.align-right}

Schemat wyjaśni przebieg prac:

Dane o każdym budynku zbierano podczas inwentaryzacji i zapisywano na papierowych kartach. W biurze wprowadzano je do bazy danych Postgresql/Postgis za pomocą formularza PHP, korzystając ze standardowej przeglądarki internetowej (Firefox, a także Iceweasel). Następnie w QGIS rysowano obrys każdego budynku i łączono go z tabelą inwentaryzacji za pomocą pola klucza id (widok PostgreSQL/Postgis).

Równocześnie opracowywano rysunki elewacji budynków w QCAD (LibreCAD).

Plany PDR (piani di recupero) muszą być zgodne ze ścisłymi regułami, które wymagają określonych opracowań graficznych:
- Stan istniejący
- Stan projektowany
- Przeznaczenie (stan istniejący)
- Przeznaczenie (projektowane)
- Rodzaj dopuszczalnych działań

Dla każdego opracowania graficznego przygotowano mapy tematyczne, wykorzystując atrybuty i dane zebrane podczas inwentaryzacji (dla stanu istniejącego) oraz dane zmodyfikowane na etapie studium i projektowania.

W ten sposób z każdym budynkiem powiązano zdjęcie, co ułatwiało projektowanie i analizę w projekcie GIS (z wykorzystaniem funkcji „akcje”). Narzędzia SQL (pgquery, postgis manager, dbmanager i inne) pozwalały wykonywać bardzo zaawansowane zapytania, których wyniki były od razu widoczne w obszarze mapy, takie jak: obliczanie objętości budynków w podziale według ich przeznaczenia, obliczanie powierzchni terenów objętych standardami planistycznymi jako procentu całkowitej powierzchni obszaru objętego planem oraz inne, prostsze zapytania. Wszystkie te elementy były przydatne w pracach projektowych i planistycznych, których bez tak potężnego narzędzia jak GIS (a w szczególności QGIS) nie dałoby się przeprowadzić.

![Projekt QGIS z widokiem danych budynków](./images/italy_vicenza2.png){.align-right}

Na koniec dla każdego budynku przygotowano raport podsumowujący za pomocą pakietu LibreOffice. Raport ma postać karty zbiorczej ze zdjęciem, wycinkiem mapy pokazującym położenie budynku na tle otoczenia oraz danymi o stanie istniejącym.

![Kompozytor wydruków QGIS do przygotowania końcowego układu graficznego](./images/italy_vicenza3.png){.align-right}
## Wnioski
Mocną stroną QGIS jest bardzo przyjazny interfejs użytkownika w połączeniu z licznymi narzędziami, które oferuje. Możliwość korzystania z różnych formatów danych (plików Shapefile, baz danych SpatiaLite, baz danych PostgreSQL/PostGIS,\...) ułatwia i zwiększa interoperacyjność między różnymi środowiskami. Swoboda, jaką daje wolne oprogramowanie (QGIS, PHP, LibreOffice, QCAD), pobudza więc do działania i otwiera nowe horyzonty.

I na koniec rzecz nie mniej ważna: pracowaliśmy na różnych platformach (Windows 7 64 bit, Windows xp 32 bit, Debian jako serwer i Debian jako klient), ale nigdy nie napotkaliśmy problemów nie do pokonania.
## Autor
![Flavio Rigolon](./images/italy_vicenzaaut.png){.align-left height="200px"}

Artykuł przesłał w maju 2012 roku Flavio Rigolon. Mieszka w Vicenzy (Włochy) i pracuje w gminie Montecchio Maggiore jako menedżer SIT. Przeniósł niemal wszystkie dane GIS z platformy własnościowej na wolną platformę (QGIS, PostgreSQL/PostGIS, SpatiaLite). Od 2007 roku jest członkiem GFOSS.it (Associazione Italiana per l\'Informazione Geografica Libera), a w latach 2010–2012 był członkiem zarządu GFOSS.it.
