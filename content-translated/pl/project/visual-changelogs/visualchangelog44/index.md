---
HasBanner: false
draft: false
releaseDate: '2026-11-20'
section: projekt
sidebar: true
title: Dziennik zmian dla QGIS 4.4
type: visual-changelog

---
{{<content-start >}}
# Dziennik zmian dla QGIS 4.4{#changelog44 }
<img src="images/projects/7a3290539a5412956dd2a6f0a0775190abf5fabe.png" class="img-responsive img-rounded center-block" />

Data wydania: 2026-11-20

[QGIS](https://qgis.org) (<https://qgis.org>) jest najpopularniejszym na świecie (otwartoźródłowym) desktopowym systemem informacji geograficznej (GIS). Ludzie na całym świecie używają go do przeglądania, edytowania, analizowania i udostępniania danych przestrzennych. Umożliwia tworzenie profesjonalnych opracowań kartograficznych i obsługuje setki formatów danych przestrzennych. QGIS jest projektem członkowskim OSGEO, fundacji Open Source Geospatial Foundation, która demokratyzuje dostęp do platform przestrzennych (<https://osgeo.org>).

Z przyjemnością ogłaszamy nowe główne wydanie QGIS 4.4, które opiera się na solidnych podstawach aktualizacji do głównej wersji 4.0, w której przeniesiono rdzeń QGIS na nowoczesny framework Qt6. To wydanie jest kandydatem na wydanie z długoterminowym wsparciem (LTR) — ostateczne wydanie LTR ukaże się po 4 rundach poprawek błędów, które mają je ustabilizować i przygotować na kolejny rok stabilnego wsparcia ze strony społeczności QGIS.

Aby szybko zapoznać się ze wszystkimi nowymi funkcjami wprowadzonymi w tym wydaniu, możesz obejrzeć [film z przeglądem najważniejszych nowości w YouTube](https://www.youtube.com/watch?v=_bGc5CPNpNs).

<div class="tile video mb-3">
  <div class="youtube" data-video-id="_bGc5CPNpNs" style="background-image: url(&quot;https://img.youtube.com/vi/_bGc5CPNpNs/maxresdefault.jpg&quot;);">
    <iframe width="100%" height="100%" src="https://www.youtube.com/embed/_bGc5CPNpNs?autoplay=1" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen="true"></iframe>
  </div>
</div>

QGIS powstaje dzięki wspólnej pracy społeczności. Serdecznie dziękujemy programistom, autorom dokumentacji, testerom i wszystkim osobom, które poświęcają swój czas i wysiłek (lub finansują pracę innych), aby te wydania mogły powstawać. W imieniu społeczności QGIS mamy nadzieję, że to wydanie przypadnie wam do gustu!

Jeśli chcesz poświęcić swój czas, przekazać pieniądze lub w inny sposób pomóc nam ulepszać QGIS, zajrzyj na [QGIS.ORG](https://qgis.org/) i dołącz do pomocy!

QGIS jest wspierany przez darczyńców i członków wspierających. Aktualny wykaz darczyńców, którzy przekazali na rzecz projektu większe lub mniejsze kwoty, znajdziesz na naszej [liście darczyńców](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Jeśli chcesz zostać oficjalnym członkiem wspierającym projekt, odwiedź naszą [stronę dla członków wspierających](https://qgis.org/en/site/about/sustaining_members.html), gdzie znajdziesz więcej szczegółów. Sponsorowanie QGIS pomaga nam finansować regularne spotkania programistów, utrzymywać infrastrukturę projektu i finansować prace nad usuwaniem błędów. Pełna lista obecnych sponsorów znajduje się poniżej — wszystkim naszym sponsorom serdecznie dziękujemy!

{{<fund type="active" level="flagship" >}}

[Kliknij tutaj, aby zobaczyć wszystkich naszych członków wspierających]({{< ref "/funding/membership/members.md" >}})

QGIS jest wolnym oprogramowaniem i nie musisz nic płacić, aby z niego korzystać — wręcz przeciwnie, chcemy zachęcać ludzi na całym świecie do korzystania z niego niezależnie od ich sytuacji finansowej czy statusu społecznego — wierzymy, że udostępnianie ludziom narzędzi wspomagających podejmowanie decyzji przestrzennych przyczyni się do budowy lepszego społeczeństwa dla całej ludzkości.

{{<changelog-filter >}}

{{<changelog-category-start id="category-documentation" >}}
## Dokumentacja
{{<rich-box-start layoutClass="rounded" id="documentation-1" githubLink="https://github.com/qgis/QGIS/pull/67791" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Dodanie przycisku Pomoc do tabeli atrybutów
Tabela atrybutów ma teraz przycisk pomocy kontekstowej!<br /><img src="https://github.com/user-attachments/assets/bb85b8c7-c68c-45b1-b88e-a4dd5d198c50" width="649" height="51" alt="Obraz" />

Tę funkcję sfinansowała firma [Nelen & Schuurmans](https://www.nelen-schuurmans.nl)

Tę funkcję opracował [Ben](https://github.com/benvanbasten-ns)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-user-interface" >}}
## Interfejs użytkownika
{{<rich-box-start layoutClass="rounded" id="user-interface-1" githubLink="https://github.com/qgis/QGIS/pull/67745" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Uniezależnienie widoczności strony powitalnej przy uruchamianiu od obsługi projektu przy uruchamianiu
Widoczność strony powitalnej przy uruchamianiu aplikacji jest teraz niezależna od działań startowych związanych z szablonem i ponownym wczytywaniem ostatniego projektu.<br /><img src="https://github.com/user-attachments/assets/d54b052c-ac49-4616-88fd-6e695489628e" width="1048" height="1012" alt="obraz" /><br />Ustawienia pozwalające tym zarządzać znajdziesz w oknie dialogowym ustawień.<br /><img src="https://github.com/user-attachments/assets/7cf56256-688c-4777-b18b-cc069328a4bb" width="1876" height="1470" alt="obraz" />

Tę funkcję opracował [Mathieu Pellerin](https://github.com/nirvn)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-symbology" >}}
## Styl
{{<rich-box-start layoutClass="rounded" id="symbology-1" githubLink="https://github.com/qgis/QGIS/pull/67477" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Opcja „Nieprzezroczyste wypełnienie” w menu kolorów
Przed tą zmianą opcja „przezroczyste wypełnienie” była zawsze aktywna, nawet jeśli kolor wypełnienia był już przezroczysty. Dzięki tej zmianie, jeśli kolor jest w 100% przezroczysty, w jej miejsce pojawia się nowa opcja: „nieprzezroczyste wypełnienie”. Pozwala to szybko włączać i wyłączać wypełnienie w bardziej intuicyjny sposób.<br /><img src="https://github.com/user-attachments/assets/67a25f27-b1f2-4333-bf90-b56b1dcea659" width="437" height="305" alt="obraz" /><br /><img src="https://github.com/user-attachments/assets/83fbea68-bbe1-42b4-8894-d036e9a33a09" width="437" height="305" alt="obraz" />

Tę funkcję opracował [Denis Rouzaud](https://github.com/3nids)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="symbology-2" githubLink="https://github.com/qgis/QGIS/pull/67099" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Pola wyboru do szybkiego włączania i wyłączania warstwy symbolu
Dodaje pole wyboru obok warstwy symbolu, aby można było ją szybko włączyć lub wyłączyć bez konieczności przewijania w dół w celu jej wyłączenia.

<img src="images/entries/838842d893a18c4bbdd5a5720e613c013a3800e1.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [szwajcarska grupa użytkowników QGIS](https://www.qgis.ch/fr/)

Tę funkcję opracowała [Celia Buira](https://github.com/CeliaBuira)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-annotations" >}}
## Przypisy
{{<rich-box-start layoutClass="rounded" id="annotations-1" githubLink="https://github.com/qgis/QGIS/pull/67101" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Obrót adnotacji (część 3): narzędzia mapy uwzględniające obrót
Narzędzia mapy do obsługi adnotacji uwzględniają teraz obrót elementu, co kończy prace wydzielone<br />z \#66610 (po \#67035 i \#67036).<br />`QgsMapToolSelectAnnotation` rysuje obwiednię zaznaczenia i uchwyty obsługiwane myszą<br />obrócone wraz z elementem, a `QgsMapToolModifyAnnotation` umieszcza<br />uchwyty wierzchołków w obróconych narożnikach i umożliwia zmianę rozmiaru obróconego elementu przez<br />przeciągnięcie jednego z nich. Podczas przeciągania przeciwległy narożnik pozostaje nieruchomy na ekranie, a<br />nowe granice elementu (równoległe do osi) są odtwarzane na podstawie przekątnej po cofnięciu obrotu.<br />Aby zastosować taką zmianę rozmiaru, dodano nową operację edycji `QgsAnnotationItemEditOperationSetItemBounds`,<br />ponieważ istniejąca operacja `MoveNode` może ustawić tylko<br />jeden narożnik nieobróconych granic, co nie odpowiada wynikowi zmiany rozmiaru<br />obróconego elementu.<br />Dodano testy przesuwania elementu w obróconym widoku mapy, obracania elementu i<br />zmiany rozmiaru obróconego elementu.

<img src="images/entries/f32b672f11cfcedd9397c1ebf0e4a8068055277f.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Denis Rouzaud](https://github.com/3nids)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="annotations-2" githubLink="https://github.com/qgis/QGIS/pull/66713" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Obsługa wyrównania tekstu w adnotacjach typu tekst na linii
Umożliwia umieszczanie tekstu na końcu lub pośrodku linii w adnotacjach typu „tekst wzdłuż linii”.

Tę funkcję sfinansowała firma North Road dzięki SLYR

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-labelling" >}}
## Etykietowanie
{{<rich-box-start layoutClass="rounded" id="labelling-1" githubLink="https://github.com/qgis/QGIS/pull/67437" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Renderowanie etykiet zaznaczonych obiektów z widocznym wyróżnieniem
Etykiety w stanie zaznaczenia renderujemy z buforem w kolorze zaznaczenia warstwy. Dzięki temu od razu widać, kiedy etykieta należy do zaznaczonego obiektu.<br />Jest to szczególnie przydatne, gdy warstwa jest ustawiona tak, by wyświetlać tylko etykiety, z użyciem mechanizmu renderującego bez symbolu.

<img src="images/entries/bb5336507508e5e07f88a246c1f33682a7b02a34.png" class="img-responsive img-rounded" />

Tę funkcję sfinansował LINZ

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="labelling-2" githubLink="https://github.com/qgis/QGIS/pull/66815" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Obsługa obrotu poziomych etykiet linii
Umożliwia ustawienie kąta obrotu etykiet w trybie „poziomego” rozmieszczania etykiet linii.

Tę funkcję sfinansowała firma North Road dzięki SLYR

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-rendering" >}}
## Renderowanie
{{<rich-box-start layoutClass="rounded" id="rendering-1" githubLink="https://github.com/qgis/QGIS/pull/67112" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Usprawnienia kontrolera wysokości
Dzięki temu widżet filtra wysokości można obsługiwać bez otwierania właściwości projektu:<br />zakres wysokości można ustawić bezpośrednio w widżecie; jest on pobierany z warstw, gdy<br />projekt go nie definiuje, a wyświetlane wartości są zaokrąglone.<br /><img src="https://github.com/user-attachments/assets/f0bddbe5-8574-45b1-a803-b0df8d989e1f" width="926" height="665" alt="obraz" /><br />**Menu ustawień**<br /><img src="https://github.com/user-attachments/assets/8a75ee0a-6a30-4060-87c7-b14f78a10727" width="695" height="112" alt="obraz" /><br />Menu ustawień kontrolera wysokości ma teraz postać jednego panelu, podobnie jak w przypadku<br />kontrolera czasowego:
- **Granice**: podobnie jak w kontrolerze czasowym przycisk umożliwia określenie granic na podstawie wszystkich warstw projektu lub bieżącej warstwy.
- **Zakres**: wartość jest teraz wyświetlana nawet wtedy, gdy nie jest zablokowana; do blokowania służy teraz przycisk blokady (lub naciśnięcie klawisza Enter)
- **Odwróć kierunek**.

Pozycja *Wyłącz filtr wysokości* pozostaje.<br />**Zaokrąglone wartości**
- Granice obliczone na podstawie warstw są zaokrąglane: `1234.5 - 3456.7` zmienia się w `1200 - 3500`.
- Podczas przeciągania suwak przyciąga do zaokrąglonych wartości, więc suwak o zakresie 0 - 1000 przesuwa się co 10.
- Suwak przyciąga również do wysokości istotnych dla warstw mapy, gdy jedna z nich jest bliżej niż zaokrąglona wartość, dzięki czemu uchwyt nadal można umieścić dokładnie na powierzchni warstwy.

**Wartości początkowe**<br />Gdy projekt nie ma własnego zakresu wysokości, kontroler rozpoczyna pracę z zakresem<br />obliczonym na podstawie warstw widoku mapy zamiast arbitralnego domyślnego zakresu 0 - 100.<br />Zakres wysokości warstwy rastrowej jest teraz obliczany na podstawie statystyk kanału jej<br />powierzchni wysokościowej, więc warstwy rastrowe wnoszą rzeczywisty zakres, zamiast nie wnosić żadnego.<br />**Poprawki**
- Nietypowe wartości suwaka przy ustawianiu granic po zablokowaniu zakresu.
- Warstwy widoku mapy bez właściwości wysokości są ignorowane, co eliminuje ostrzeżenia na pasku komunikatów

**API**
- `QgsMathUtils::roundingInterval()` zwraca zaokrąglony odstęp, który dzieli przedział wartości na zadaną liczbę części
- `QgsMathUtils::roundedRange()` rozszerza zakres do zaokrąglonych wartości.
- `QgsElevationUtils::calculateZRangeForLayers()` oblicza zakres wysokości dla listy warstw
- `QgsElevationControllerWidget::setMapCanvas()` przekazuje widżetowi widok mapy, do którego widżet należy. Widok ten dostarcza warstwę dla pozycji „Bieżąca warstwa”, a jego warstwy wyznaczają początkowe granice, gdy projekt nie definiuje zakresu wysokości.
- `QgsElevationControllerSettingsAction` jest teraz oznaczony jako SIP_SKIP (ale był objęty @cond PRIVATE)

Tę funkcję opracował [Denis Rouzaud](https://github.com/3nids)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="rendering-2" githubLink="https://github.com/qgis/QGIS/pull/67486" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Mechanizm renderujący pole wektorowe dla warstw rastrowych
Po oddzieleniu kodu renderowania wektorów na siatce od warstw siatkowych możemy wreszcie wprowadzić `QgsRasterVectorFieldRenderer` — moduł renderujący rastry, który potrafi rysować strzałki, linie prądu, ślady i chorągiewki wiatru, tak jak jego odpowiednik dla warstw siatkowych!<br />Dostępne są dwa główne tryby generowania wektorów z danych rastrowych:<br />**1. Użyj dwóch odrębnych kanałów dla składowych X i Y wektorów**<br /><img src="https://github.com/user-attachments/assets/88cc24cf-3791-4515-9fa0-ea343c9b1a05" height="200" alt="obraz" /><br />**2. Użyj pojedynczego kanału z kierunkami świata zakodowanymi jako liczby całkowite**<br />(zob. https://github.com/qgis/QGIS/issues/67108#issuecomment-5340069908)<br />Wartości niezgodne ze schematem kodowania są ignorowane.<br /><img src="https://github.com/user-attachments/assets/5706df59-1070-49d2-9483-b7db53935a95" height="200" alt="obraz" /><br />Po wybraniu trybu i wymaganych kanałów pozostała część interfejsu jest wspólna dla modułów renderujących rastry i siatki.<br />**Przykłady:**<br />**Strzałki**<br /><img src="https://github.com/user-attachments/assets/26f9a85d-d7b4-4f1d-9a65-b4fedd230636" height="200" alt="obraz" /><br />**Chorągiewki wiatru**<br /><img src="https://github.com/user-attachments/assets/881b7a94-cd8d-40fc-b8b5-f3f26ae0d99e" height="200" alt="obraz" /><br />**Ślady**<br /><img src="https://github.com/user-attachments/assets/13145387-2d88-4961-9b66-cc962843cb98" height="200" alt="obraz" />

Tę funkcję sfinansowano dzięki [Hansowi van der Kwastowi i kampanii finansowania społecznościowego](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Tę funkcję opracował [Stefanos Natsis](https://github.com/uclaros)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-3d-features" >}}
## Funkcje 3D
{{<rich-box-start layoutClass="rounded" id="3d-features-1" githubLink="https://github.com/qgis/QGIS/pull/66583" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Dodanie jednokolorowego typu materiału bez oświetlenia
Ten materiał nie reaguje na źródła światła w scenie, co daje jednokolorowy, płaski obraz

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="3d-features-2" githubLink="https://github.com/qgis/QGIS/pull/67135" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Dodanie obsługi adnotacji graficznych na mapach 3D
Rozszerzyliśmy dotychczasową obsługę wyświetlania adnotacji ze znacznikami i tekstem jako billboardów 3D. Teraz można wyświetlać w ten sposób także adnotacje graficzne.<br />Można je wyświetlać jako billboardy o stałym rozmiarze, niezależnym od widoku (tak jak znaczniki i tekst), lub w rozmiarach uwzględniających perspektywę (tak jak każdy inny element 3D, który można przybliżać i oddalać).<br />Rozmiary billboardów 3D ustawia się ręcznie, co pozwala dobrać je odpowiednio do mapy 3D (zamiast ściśle trzymać się rozmiaru 2D)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="3d-features-3" githubLink="https://github.com/qgis/QGIS/pull/66981" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Widżety symbolizacji 3D: uproszczenie panelu głównego i wprowadzenie panelu zaawansowanego
Wprowadziliśmy pomysły omówione w [PR 66112](https://github.com/qgis/QGIS/pull/66112):<br />Dotychczasowe widżety symbolizacji 3D zawierały zbyt wiele informacji i parametrów. Zmniejszyliśmy liczbę wyświetlanych ustawień i przenieśliśmy je do zakładki zaawansowanej. Osiągnęliśmy to dzięki 3 głównym zmianom:
- parametry symbolizacji 3D mają teraz przycisk i menu umożliwiające przejście do ustawień zaawansowanych
- parametry materiału: domyślnie wyświetlamy mniej parametrów w nowym „kompaktowym” stylu, a wszystkie parametry są widoczne tylko w zakładce zaawansowanej. Dotyczy to linii, punktów i poligonów.

**Widżet punktów**<br /><img src="https://github.com/user-attachments/assets/14f32b39-8b3a-4c89-b127-503d35e9af92" height="200" alt="punkty" /><br />**Widżet linii**<br /><img src="https://github.com/user-attachments/assets/56703ca4-e776-4af2-bab5-ad6a9d19e5c3" height="200" alt="linia" /><br />**Widżet poligonów**<br /><img src="https://github.com/user-attachments/assets/8bc76d99-074c-4d08-a843-a18bff5ab2ff" height="200" alt="poligon" /><br />**zaawansowany panel materiału**<br /><img src="https://github.com/user-attachments/assets/5725c506-d63e-4398-86ab-164bf3244905" height="200" alt="poligon — ustawienia zaawansowane" /><br />**Materiały**<br />**Gooch**<br /><img src="https://github.com/user-attachments/assets/9a9581f6-343f-487f-9800-75dce65fae4f" height="200" alt="Gooch" /><br />**Metal**<br /><img src="https://github.com/user-attachments/assets/dde662b5-2bae-4c02-b9fa-7cd0e0ca38be" height="200" alt="metal" /><br />**Metal z teksturą**<br /><img src="https://github.com/user-attachments/assets/b93bd4ce-b593-419c-9f0d-d60deb67bd9d" height="200" alt="metal z teksturą" /><br />**Phong**<br /><img src="https://github.com/user-attachments/assets/3af9cb27-a06f-493e-9a73-03ff988581ee" height="200" alt="Phong" /><br />**Phong z teksturą**<br /><img src="https://github.com/user-attachments/assets/3823281b-a926-4cf8-8246-e7c303db1ef2" height="200" alt="Phong z teksturą" /><br />**Jeden kolor**<br /><img src="https://github.com/user-attachments/assets/4bee6f0f-b67d-42c2-a2ef-3cd79e0c8761" height="200" alt="jeden kolor" />

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="3d-features-4" githubLink="https://github.com/qgis/QGIS/pull/66112" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Dodanie obsługi tworzenia symbolizacji 3D na podstawie symbolizacji 2D
Dodaje to nową pozycję „Z symbolizacji 2D” do pola kombi symbolizacji 3D. Pozwala ona utworzyć nową symbolizację 3D na podstawie symbolizacji 2D. Jeśli symbolizacja 3D już istnieje, zostaje zastąpiona nową. Może to być przydatne do szybkiego odwzorowania reguł/kategorii 2D lub uzyskania podobnych kolorów w reprezentacjach 2D i 3D.<br />Jeśli bieżący styl symbolizacji 2D nie ma odpowiednika 3D, pozycja jest nieaktywna.<br />Na przykład jeśli symbolizacja 2D jest typu „Sklasyfikowany”, tworzona jest symbolizacja 3D typu „Sklasyfikowany”, kopiowana jest każda kategoria i podejmowana jest próba utworzenia symboli 3D na podstawie symbolu 3D.

Ponieważ właściwości symboli 2D nie mają dokładnych odpowiedników we właściwościach symboli 3D, można kopiować tylko proste właściwości:<br />\| Właściwość 2D \| Odpowiednik 3D \|<br />\|-------------------\|-------------------------------------------------------------\|<br />\| Kolor wypełnienia \| QgsMaterialSettings::setColorsFromBase(fillColor) \|<br />\| Krycie \| Krycie \|<br />\| Rozmiar punktu \| Promień kuli \|<br />\| Rozmiar kwadratu \| Rozmiar sześcianu \|<br />\| Rozmiar trójkąta \| Długość stożka / topRadius / BottomRadius \|<br />\| Style oparte na regułach \| Każda reguła 2D staje się regułą 3D z odwzorowanymi właściwościami \|<br />\| Style sklasyfikowane \| Każda kategoria 2D staje się kategorią 3D z odwzorowanymi właściwościami \|<br />**Sklasyfikowany**<br /><img src="https://github.com/user-attachments/assets/b9e92da6-e61b-4ac3-ae42-1eac897b27f5" height="200" alt="obraz" /><br />**Oparty na regułach**<br /><img src="https://github.com/user-attachments/assets/ec827505-db52-401d-8b17-ba71d78413b5" height="200" alt="obraz" /><br />**Pojedynczy symbol**<br /><img src="https://github.com/user-attachments/assets/8ee6fe47-3ed1-4932-a316-c19b744fe3a4" height="200" alt="obraz" />

Tę funkcję sfinansowało miasto Frankfurt nad Menem

Tę funkcję opracował [Jean Felder](https://github.com/ptitjano)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-print-layouts" >}}
## Układy wydruku
{{<rich-box-start layoutClass="rounded" id="print-layouts-1" githubLink="https://github.com/qgis/QGIS/pull/67392" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Dodanie możliwości ustawiania położenia jednostek podziałki w układzie
Zamiast wymuszonego umieszczania jednostek zawsze za ostatnią etykietą odległości użytkownicy mogą teraz wybrać dokładne miejsce ich wyświetlania.

Dostępne ustawienia:
- Wyśrodkowanie w pionie względem podziałki, przed jej początkiem
- Wyśrodkowanie w pionie względem podziałki, za jej końcem
- Tekst wyśrodkowany względem lewej krawędzi podziałki, nad podziałką
- Wyśrodkowanie w poziomie względem podziałki, nad podziałką
- Tekst wyśrodkowany względem prawej krawędzi podziałki, nad podziałką
- Tekst wyśrodkowany względem lewej krawędzi podziałki, pod podziałką
- Wyśrodkowanie w poziomie względem podziałki, pod podziałką
- Tekst wyśrodkowany względem prawej krawędzi podziałki, poniżej podziałki
- Umieszczona przed pierwszą etykietą odległości
- Umieszczona za ostatnią etykietą odległości
- Umieszczona na podziałce, za jej pierwszą działką
- Umieszczona przed każdą etykietą odległości (jako część tekstu etykiety odległości)
- Umieszczona za każdą etykietą odległości (jako część tekstu etykiety odległości)

Można wybrać wiele ustawień, co zapewnia pełną swobodę rozmieszczania etykiet jednostek.

<img src="images/entries/6550fd668b4b0e152e475a754923f9e3f14d3a95.png" class="img-responsive img-rounded" />

Tę funkcjonalność sfinansowała szwajcarska grupa użytkowników QGIS

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-expressions" >}}
## Wyrażenia
{{<rich-box-start layoutClass="rounded" id="expressions-1" githubLink="https://github.com/qgis/QGIS/pull/66772" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Dodanie argumentu version do funkcji wyrażeń uuid
Domyślnie tworzone są identyfikatory UUID w wersji 4. Nowy argument 'version' pozwala określić inną wersję tworzonego identyfikatora UUID. Obsługiwane wartości to 4 (obecnie domyślna) i 7.

<img src="images/entries/9b70f25047c670d893e11706c039858845adcfce.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="expressions-2" githubLink="https://github.com/qgis/QGIS/pull/66714" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Dodaj opcjonalne kąty odchylenia do funkcji wyrażeń extend
Jeśli je podano, odchylą przedłużenia na początku lub końcu o określony kąt w stopniach zgodnie z ruchem wskazówek zegara.

<img src="images/entries/d23f87740e4c95b474779dac087339923c98e7fe.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma North Road dzięki SLYR

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-digitising" >}}
## Wektoryzacja
{{<rich-box-start layoutClass="rounded" id="digitising-1" githubLink="https://github.com/qgis/QGIS/pull/67028" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Pokaż dynamiczny podgląd etykiet podczas edycji obiektów wektorowych
W przypadku etykietowanych warstw wektorowych dodaje natychmiastowy, dynamiczny podgląd położenia etykiety podczas edycji geometrii.<br />Dotyczy narzędzi przesuwania, odsuwania, obracania, skalowania i upraszczania (obsługa narzędzia wierzchołków pojawi się później).<br />Kilka uwag:
- Podczas wyświetlania podglądu nie są omijane przeszkody ani nie jest zapobiegane nakładaniu się etykiet (aby zachować wydajność), więc po zastosowaniu zmian położenie będzie inne, jeśli na drodze znajdzie się inna etykieta
- Podgląd korzysta z dokładnie tych samych reguł rozmieszczania co mechanizm etykietowania, więc wszystko wyświetla się tak, jak powinno -- tryby rozmieszczania, odstępy, powtórzenia, rzucane cienie itd.
- W tle nadal będzie widoczne bieżące położenie etykiety (podobnie jak nadal widoczna jest bieżąca geometria obiektu)

<img src="images/entries/e556e99c1e7d3b4a28950c2c46cc11e46036a75f.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-data-management" >}}
## Zarządzanie danymi
{{<rich-box-start layoutClass="rounded" id="data-management-1" githubLink="https://github.com/qgis/QGIS/pull/66462" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Obsługa profili GeoJSON (RFC7946, obsługa części podstawowej JSON-FG i JSON-FG-PLUS)
Częściowa implementacja https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-414-server-oapif-jsonfg-flatgeobuf.md<br />Eksport do GeoJSON obsługuje teraz 4 odrębne profile:
- Legacy : domyślne zachowanie QGIS od czasu tego PR (tj. obsługuje układy współrzędnych inne niż CRS84)
- RFC7946: GeoJSON zgodny z RFC7946
- JSON-FG: OGC — obiekty i geometrie w formacie JSON, część 1: rdzeń http://www.opengis.net/def/profile/OGC/0/jsonfg
- JSON-FG-PLUS: OGC — obiekty i geometrie w formacie JSON, część 1: rdzeń http://www.opengis.net/def/profile/OGC/0/jsonfg-plus

Domyślne zachowanie istniejących funkcji eksportu do JSON pozostaje bez zmian, ale nowe profile umożliwiają eksport geometrii `M` (z wartościami pomiarowymi) i `ZM`<br />Prace te są wynikiem wspólnego finansowania przez:<br />QGIS Anwendergruppe Deutschland e.V. (QGIS-DE e.V.)<br />Gis3W<br />QTIBIA<br />Oslandia

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-2" githubLink="https://github.com/qgis/QGIS/pull/66545" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Usunięcie DB Manager
Zgodnie z [QEP 426](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-426-demote_dbmanager.md) DB Manager został teraz zastąpiony elementem paska komunikatów informującym użytkowników, że powinni zamiast niego zainstalować wtyczkę w wersji społecznościowej. Wtyczka została przeniesiona do https://github.com/qgis/db_manager_plugin/tree/main, a także zgłoszona do repozytorium wtyczek pod adresem [plugins.qgis.org](https://plugins.qgis.org/plugins/db_manager_community).

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-3" githubLink="https://github.com/qgis/QGIS/pull/68110" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Możliwość zapisywania stylu w DB podczas importu warstwy
Podczas importowania warstwy do bazy danych (PostgreSQL, Oracle lub MS SQL Server) nowa opcja umożliwia zapisanie bieżącego stylu warstwy w bazie danych wraz z importowaną warstwą. API rozszerzono również o funkcję zapisywania stylu jednej warstwy jako stylu innej warstwy w bazie danych.

<img src="images/entries/9f44122bbbb369acbb0578216c2fddd5cb6c2263.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-4" githubLink="https://github.com/qgis/QGIS/pull/66246" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Oznaczanie pól z domeną pola w Przeglądarce
W panelu **Przeglądarka** ikona pola, z którym powiązana jest domena pola, jest teraz podkreślona, co ułatwia rozpoznanie pól, których wartości są kontrolowane przez domenę.

<img src="images/entries/4eab3a68aa0d45a741845a2f117ccfe4f95b725d.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-5" githubLink="https://github.com/qgis/QGIS/pull/67601" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Usuwanie piramid przy usuwaniu rastra PostGIS
Przy usuwaniu tabeli rastrowej z bazy danych PostgreSQL usuwane są teraz również wszystkie powiązane z nią tabele piramid. Jeśli nie można usunąć piramid, cała operacja jest wycofywana, aby raster nie pozostał bez piramid (ani odwrotnie).

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-forms-and-widgets" >}}
## Formularze i widżety
{{<rich-box-start layoutClass="rounded" id="forms-and-widgets-1" githubLink="https://github.com/qgis/QGIS/pull/67963" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Dodanie możliwości edycji w widżecie edytora QML formularza atrybutów
Dotychczas widżet edytora QML umożliwiał wyświetlanie wartości opartych na wyrażeniach. Nie pozwalał jednak modyfikować edytowanego obiektu.<br />W nowej wersji scena widżetu edytora QML ma dostęp do podstawowych funkcji formularza atrybutów, a także reaguje na zmiany, takie jak aktualizacja currentFormFeature czy zmiana stanu możliwości edycji formularza atrybutów.

<img src="images/entries/809c3ba2ac98fc44d543cf40a5ab0ed119fdea68.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [szwajcarska grupa użytkowników QGIS](https://www.qgis.ch/)

Tę funkcję opracował [Mathieu Pellerin](https://www.opengis.ch/)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="forms-and-widgets-2" githubLink="https://github.com/qgis/QGIS/pull/66839" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Użycie widżetu Wyliczenie dla pól z domeną
Pola z domeną wartości kodowanych są teraz automatycznie konfigurowane tak, aby używały widżetu **Wyliczenie** zamiast widżetu **Mapa wartości**. Dzięki temu wartości dostępne w polu kombi pozostają zgodne z tym, co dostawca danych pozwala zapisać. Wcześniej użytkownicy mogli zmieniać konfigurację Mapy wartości bez żadnego ostrzeżenia, co mogło powodować niepowodzenie zatwierdzania zmian. Ponadto w polu kombi można teraz wybrać wartość NULL, jeśli dane pole na to pozwala.

Tę funkcję sfinansowała firma Ocean Winds

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-processing" >}}
## Processing
{{<rich-box-start layoutClass="rounded" id="processing-1" githubLink="https://github.com/qgis/QGIS/pull/67464" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Opcjonalne „Zasięgi maksymalnego powiększenia” dla algorytmów XYZ
Pozwala użytkownikom określić podobszary zasięgu kafelków, które mają być bardziej szczegółowe (mieć wyższy poziom powiększenia), umożliwiając generowanie większej liczby kafelków w obszarach szczególnego zainteresowania.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-2" githubLink="https://github.com/qgis/QGIS/pull/67439" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Nowy algorytm tworzenia kafelków rastrowych XYZ w formacie GeoPackage
Działa podobnie do istniejących algorytmów XYZ zapisujących kafelki do MBtiles lub katalogu, ale obsługuje zapis kafelków do zestawu danych kafelków rastrowych GeoPackage.<br />Dodaje również obsługę generowania niestandardowych zestawów kafelków (tj. innych niż w odwzorowaniu Web Mercator) w algorytmach zapisu kafelków do GPKG i katalogu, umożliwiając tworzenie kafelków z niestandardowymi macierzami kafelków.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-3" githubLink="https://github.com/qgis/QGIS/pull/67408" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Możliwość wyboru webp jako formatu obrazu w algorytmach generowania kafelków XYZ
Umożliwia tworzenie kafelków w formacie webp.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-4" githubLink="https://github.com/qgis/QGIS/pull/67407" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Opcja pomijania pustych kafelków w algorytmach generowania kafelków xyz
Naprawia błąd https://github.com/qgis/QGIS/issues/35174

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-5" githubLink="https://github.com/qgis/QGIS/pull/67389" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Dodanie natywnych implementacji narzędzia SAGA 'Sieć cieków i zlewnie'
Dodano dwa nowe natywne algorytmy, które są bezpośrednimi adaptacjami narzędzia SAGA 'Sieć cieków i zlewnie':
- Sieć cieków i zlewnie na podstawie NMT: kompleksowe narzędzie wymagające jako danych wejściowych jedynie NMT
- „Sieć kanałów i zlewnie z wielu danych wejściowych”: wydajniejsza wersja narzędzia do zastosowania wtedy, gdy kierunek spływu i rzędy Strahlera zostały już obliczone.

Wynikiem są wektorowe zlewnie, kanały i węzły.

Tę funkcję sfinansowano dzięki [Hansowi van der Kwastowi i kampanii finansowania społecznościowego](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-6" githubLink="https://github.com/qgis/QGIS/pull/67388" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Przeniesienie narzędzi SAGA do wyznaczania kierunku spływu D8, łączności spływu i rzędów Strahlera do natywnych algorytmów przetwarzania
- Dodano natywny algorytm „Kierunek spływu”, który jest bezpośrednim przeniesieniem obliczeń kierunku spływu z narzędzia „Sieć kanałów i zlewnie” programu SAGA. Wydzielono go jako samodzielne narzędzie przetwarzania, aby umożliwić optymalne wykorzystanie w modelach i procesach roboczych QGIS (w odróżnieniu od implementacji łączącej wszystkie funkcje w jednym narzędziu w odpowiedniku z programu SAGA).
- Dodano natywny algorytm „Łączność spływu”, który jest bezpośrednim przeniesieniem części odpowiedzialnej za łączność spływu z narzędzia „Sieć kanałów i zlewnie” programu SAGA.
- Dodano dwa algorytmy do obliczania rzędów strumieni według Strahlera na podstawie NMT. Algorytmy te udostępniają przeniesioną logikę obliczania rzędów Strahlera z narzędzia „Sieć kanałów i zlewnie” programu SAGA. Dostępne są dwie wersje algorytmu:
- „Rząd Strahlera z NMT”: jedynymi wymaganymi danymi wejściowymi jest NMT, a algorytm wewnętrznie tworzy siatkę kierunku spływu
- „Rząd Strahlera z NMT i kierunku spływu”: wymaga zarówno NMT, jak i wcześniej obliczonego rastra kierunku spływu. Ta wersja jest wydajniejsza w sytuacjach, gdy raster kierunku spływu został już obliczony.

Wszystkie te algorytmy wydzielono jako samodzielne narzędzia przetwarzania, aby umożliwić optymalne wykorzystanie w modelach i procesach roboczych QGIS (w odróżnieniu od implementacji łączącej wszystkie funkcje w jednym narzędziu w odpowiedniku z programu SAGA).

Tę funkcję sfinansowano dzięki [Hansowi van der Kwastowi i kampanii finansowania społecznościowego](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-7" githubLink="https://github.com/qgis/QGIS/pull/67352" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Przeniesienie narzędzia SAGA „Obszar zasilania” do natywnego algorytmu przetwarzania
Dodano natywną wersję narzędzia „Obszar zasilania” z programu SAGA. Jest ono dostępne w dwóch różnych wersjach, dopracowanych do użytku w QGIS:
- „Obszar zasilania (z punktu)”: przyjmuje punkt jako parametr wejściowy, umożliwiając obliczenie obszaru zasilania dla pojedynczego punktu
- „Obszar zasilania (z warstwy)”: przyjmuje wejściową warstwę punktową i oblicza łączny obszar zasilania położony powyżej wszystkich punktów docelowych z tej warstwy

Są to NIEMAL wierne kopie 1:1 narzędzi SAGA (dostosowane do optymalnej wydajności w API QGIS), z wyjątkiem metody „Wielokrotny kierunek spływu oparty na maksymalnym gradiencie spadku”. Implementacja tej metody w SAGA zawiera błąd, przez który wszystkie komórki wynikowe mają wartość 1 lub 100. Tutaj błąd ten został naprawiony, dzięki czemu metoda jest teraz zgodna z podstawami matematycznymi przedstawionymi w oryginalnej publikacji Qin i in. (2011). (Zauważyłem to, prosząc Gemini o ocenę jakości przeniesienia w porównaniu z oryginalnym kodem SAGA oraz porównując je z oryginalnymi wersjami publikacji w formacie PDF. Sprawdziłem to ręcznie na podstawie oryginalnej publikacji i poprawka JEST prawidłowa (a wyniki są zdecydowanie bardziej poprawne) — w kodzie źródłowym wersji dla QGIS zamieściłem szczegółowe komentarze.) Zgłosiłem ten problem również zespołowi SAGA, aby mógł go naprawić (zob. https://sourceforge.net/p/saga-gis/bugs/337/)

Tę funkcję sfinansowano dzięki [Hansowi van der Kwastowi i kampanii finansowania społecznościowego](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-8" githubLink="https://github.com/qgis/QGIS/pull/67285" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Natywne narzędzia interpolacji splajnem cienkościennym z SAGA
Są to bezpośrednio przeniesione wersje narzędzia interpolacji TPS z SAGA, podzielone na dwa osobne algorytmy przetwarzania, aby lepiej dopasować je do sposobu działania algorytmów QGIS.<br />Algorytm „Interpolacja splajnem cienkościennym (globalna)” odpowiada domyślnym ustawieniom narzędzia SAGA, w których do interpolacji używany jest jeden<br />globalny splajn cienkościenny przechodzący jednocześnie przez wszystkie punkty wejściowe. Nadaje się to<br />tylko do zestawów danych z mniejszą liczbą punktów.<br />Algorytm „Interpolacja splajnem cienkościennym (lokalna)” odpowiada ustawieniu narzędzia SAGA w trybie lokalnym z maksymalną odległością wyszukiwania. Dla każdego piksela rastra tworzony jest osobny splajn TPS na podstawie najbliższych punktów znajdujących się w tej odległości wyszukiwania. Ta wersja jest zoptymalizowana do pracy z bardzo dużymi zestawami danych punktowych.

Tę funkcję sfinansowano dzięki [Hansowi van der Kwastowi i kampanii crowdfundingowej](https://www.qwast-gis.com/l/crowdfunding-native-qgis-tools-for-hydrology/)

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-9" githubLink="https://github.com/qgis/QGIS/pull/67117" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### „Autouzupełnianie” w projektowaniu modelu
Rozszerzyliśmy obsługę przeciągania i upuszczania o funkcję „autouzupełniania”. Podczas przeciągania pojawia się kontekstowy panel narzędzi, który zawiera tylko aktualnie zgodne algorytmy i parametry.<br />Dzięki temu użytkownicy mogą tworzyć modele szybciej, łatwiej i z mniejszym ryzykiem błędów.<br />Funkcja jest w dużej mierze inspirowana analogicznym rozwiązaniem w edytorze węzłów Blendera i działa również w odwrotnym kierunku, automatycznie dobierając parametry wejściowe.<br />**Jak to działa**<br />Zacznij przeciągać dowolne gniazdo i zamiast łączyć je z innym gniazdem, zwolnij przycisk myszy w dowolnym miejscu obszaru roboczego.<br />Pojawi się panel narzędzi zawierający tylko algorytmy lub parametry zgodne z przeciąganym gniazdem.<br />Po dodaniu algorytmu do obszaru roboczego zostanie on połączony z pierwszym odpowiednim gniazdem<br />Podczas rozłączania okno podręczne się nie pojawia.

<img src="images/entries/50b46aecff18c5c50c048a3dd465af2b65e96aa0.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [szwajcarska grupa użytkowników QGIS](https://www.qgis.ch/fr/)

Tę funkcję opracowała [Celia Buira](https://github.com/CeliaBuira)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-10" githubLink="https://github.com/qgis/QGIS/pull/66851" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Dodanie ustawień wyboru profilu do qgis_process
Możesz teraz uruchamiać qgis_process z określonym profilem użytkownika, korzystając z tych samych ustawień co w QGIS Desktop. `--profile name` wczytuje istniejący profil o podanej nazwie, a `--profiles-path path` (lub `-S`) wskazuje katalog zawierający katalog `profiles`. Uruchomienie według harmonogramu lub po stronie serwera może wtedy korzystać z wtyczek, skryptów i ustawień modułu przetwarzania skonfigurowanych w QGIS Desktop, bez zmiany profilu domyślnego.<br />`qgis_process` zawsze korzystał z domyślnego profilu użytkownika i domyślnej ścieżki profili, więc nie można uzyskać dostępu do skryptu, wtyczki ani ustawienia modułu przetwarzania znajdujących się w innym profilu (#44783).<br />Ta zmiana dodaje opcje wiersza poleceń `--profile <name>` i `--profiles-path <path>` (`-S`), które są już dostępne w QGIS Desktop:
- `--profile` wczytuje istniejący profil o podanej nazwie z katalogu profili.
- `--profiles-path` / `-S` określa katalog zawierający katalog `profiles` i ma pierwszeństwo przed `QGIS_CUSTOM_CONFIG_PATH`.
- Jeśli podano tylko `--profiles-path`, używany jest domyślny profil zapisany w pliku `profiles.ini` w tym katalogu głównym.
- Jeśli nie podano opcji profilu, domyślny profil jest wczytywany za pomocą tego samego pojedynczego wywołania `init()`.
- Nieistniejący profil wskazany nazwą w opcji `--profile` jest odrzucany (błąd, kod zakończenia 1) i musi zostać najpierw utworzony i skonfigurowany w QGIS Desktop. Domyślny profil jest tworzony w razie potrzeby, więc uruchomienie bez `--profile` nie wymaga wcześniejszej konfiguracji.

Profil jest ustalany przed wywołaniem `QgsApplication::init()` i wczytaniem wtyczek, ponieważ wybrany profil określa, skąd odczytywane są ustawienia i wtyczki. Skrócona ścieżka obsługi `--help`/`--version` i główny parser korzystają z tej samej obsługi opcji, więc przy poprawnej wartości zapytanie informacyjne nadal działa, gdy opcja profilu jest podana jako pierwsza, natomiast brak wartości, wartość pusta lub przypominająca opcję zawsze powoduje błąd (kod zakończenia 1). Jeśli nie można utworzyć katalogu profilu, na przykład gdy ścieżka profili nie pozwala na zapis lub jest zwykłym plikiem, program kończy działanie z podaniem przyczyny, zamiast korzystać z częściowo utworzonego profilu.<br />Wykorzystano tu nazwy opcji wiersza poleceń z QGIS Desktop oraz semantykę ścieżek `QgsUserProfileManager`. Nie odtworzono pozostałych elementów uruchamiania QGIS Desktop: globalne ustawienie `core/profilesPath`, migracja profili z QGIS 3 do 4 i zasady interaktywnego wyboru pozostają bez zmian i nadal dotyczą wyłącznie QGIS Desktop.<br />Nowe testy pliku wykonywalnego (`test_qgsprocessexecutable_pt3.py`) obejmują treść pomocy, wykrywanie skryptów w obrębie profilu, niezależność stanu włączenia wtyczek w poszczególnych profilach, izolację ścieżek profili i pierwszeństwo przed `QGIS_CUSTOM_CONFIG_PATH`, skonfigurowany profil domyślny, krótką formę `-S`, nieprawidłowe i brakujące wartości, granicę argumentów `--`, kolejność `--version`/`--help`, odrzucanie nieznanego profilu wskazanego nazwą bez tworzenia katalogu, tworzenie domyślnego profilu w razie potrzeby, dane wyjściowe JSON i ścieżki ze spacjami. Uruchomiono je lokalnie w systemie Linux; procedury pakietowania dla Windows i macOS kompilują program z `ENABLE_TESTS=OFF`, więc nie uruchamiają tego zestawu testów.<br />Ta zmiana dodaje widoczne dla użytkownika opcje CLI, więc będzie wymagała odpowiedniej aktualizacji dokumentacji.<br />Rozwiązuje problem [\#44783](https://github.com/qgis/QGIS/issues/44783)

<img src="images/entries/cec932b434ad8dfc9bcf1d29c98950cdbcb9a65b.png" class="img-responsive img-rounded" />

Opracowanie funkcji: [秀吉](https://github.com/thc1006)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-11" githubLink="https://github.com/qgis/QGIS/pull/66514" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Udostępnienie funkcji czyszczenia pokrycia z GEOS i dodanie algorytmu przetwarzania, który z niej korzysta
Udostępnia funkcję czyszczenia pokrycia z GEOS w QgsGeometry i dodaje nowy algorytm przetwarzania „Wyczyść pokrycie”, który działa na niedoskonałym pokryciu (zestawie danych poligonowych) i czyści je, usuwając nakładające się obszary i zamykając niewielkie luki między poligonami, aby uzyskać pokrycie poprawne topologicznie.<br />Wymaga wersji QGIS skompilowanej z GEOS w wersji co najmniej 3.14.0.<br />Rozwiązuje problem https://github.com/qgis/QGIS/issues/66513.

<img src="images/entries/c368d862da4b53996c70ab2744dc52da1879290a.png" class="img-responsive img-rounded" />

Tę funkcję opracował [Juho Ervasti](https://github.com/JuhoErvasti)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-application-and-project-options" >}}
## Opcje projektu i programu
{{<rich-box-start layoutClass="rounded" id="application-and-project-options-1" githubLink="https://github.com/qgis/QGIS/pull/67476" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Obsługa wielu katalogów szablonów projektów
Możesz teraz wskazać wiele katalogów szablonów projektów. Pozwala to na przykład zespołowi korzystać z własnego zestawu szablonów projektów, a także z szablonów pochodzących z innego, centralnego katalogu organizacji.<br />Podmenu tworzenia projektu z szablonu jest dostępne tylko wtedy, gdy w którymś z katalogów szablonów znajduje się co najmniej jeden szablon projektu.<br />Dodano przycisk na pasku narzędzi, aby zachować spójność z menu.<br />Zaproponowano nową ikonę szablonów projektów: <img src="https://github.com/user-attachments/assets/4e371268-1d34-494e-b0b5-c2a340ca76f5" width="33" height="33" alt="obraz" /><br />Ekran powitalny dostosowano tak, aby wyświetlał katalogi jako sekcje.

<img src="images/entries/4d462d93f23e7d7db0035cba30ad628ecbf72db2.png" class="img-responsive img-rounded" />

Tę funkcję sfinansowała [Agence de l'eau Seine Normandie](https://www.eau-seine-normandie.fr/)

Tę funkcję opracował [Jacky Volpes](https://github.com/Djedouas)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-profile-plots" >}}
## Wykresy profili
{{<rich-box-start layoutClass="rounded" id="profile-plots-1" githubLink="https://github.com/qgis/QGIS/pull/67484" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Tryb „Stała skala” dla zakresów przekroju wysokościowego w układzie
Dotychczasowy tryb, w którym użytkownik bezpośrednio ustawiał minimalne i maksymalne wartości odległości i wysokości, nosi teraz nazwę „Zakresy ręczne”. Po wybraniu nowej opcji „Stałe skale” użytkownik może ustawić konkretną skalę osobno dla osi odległości i osi wysokości.<br />Opcja „Minimalna wysokość” jest nadal dostępna w trybie „Stałe skale”, więc wciąż można rozpocząć oś wysokości od sensownej wartości minimalnej i użyć stałej skali do wyznaczenia maksymalnej wysokości dla tej osi.<br /><img src="https://github.com/user-attachments/assets/c7bfc858-9080-4d0c-9d6b-ff86f086fbba" width="367" height="174" alt="obraz" />

Tę funkcję sfinansowała Szwajcarska Grupa Użytkowników QGIS

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-qgis-server" >}}
## QGIS Server
{{<rich-box-start layoutClass="rounded" id="qgis-server-1" githubLink="https://github.com/qgis/QGIS/pull/66762" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Udostępnianie JSON-FG i czasu w OAPIF QGIS Server
Udostępnianie JSON-FG i JSON-FG-PLUS (oraz RFC7946) jako profili dla OGCAPI dla obiektów.<br />Udostępnianie również wymiaru „czas” zgodnie ze specyfikacjami:<br />https://docs.ogc.org/is/21-045r1/21-045r1.html#time<br />https://docs.ogc.org/is/23-058r2/23-058r2.html#\_primary_temporal_information<br />Ta praca jest wynikiem wspólnego finansowania przez:<br />QGIS Anwendergruppe Deutschland e.V. (QGIS-DE e.V.)<br />Gis3W<br />QTIBIA<br />Oslandia

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="qgis-server-2" githubLink="https://github.com/qgis/QGIS/pull/66495" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### QEP 414 - Różne ulepszenia, w tym schemat obiektów
Aby wesprzeć implementacje formatów JSON-FG i FlatGeobuf w OAPIF QGIS Server z [QEP 414](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-414-server-oapif-jsonfg-flatgeobuf.md), wprowadzono nowe zmiany w OGC API, które obejmują:
- schemat (w tym `x-ogc-role` , `format` i `type` dla głównych widżetów)
- odwołania (z `RelationReference` i `ValueRelation`)
- profile (dla odwołań)
- pełna obsługa układów współrzędnych w żądaniach i odpowiedziach (obejmuje `storageCrs` i `storageCrsCoordinateEpoch`, jeśli są dostępne)
- obsługa dodatkowych kolumn geometrii (Postgres), udostępnianych jako WKT (po transformacji do żądanego układu współrzędnych)
- lista kodów dla typów wyliczeniowych i `ValueMap`
- nowe klasy zgodności

Tę funkcję sfinansowała [grupa użytkowników Geogirafe / OPENGIS.ch](http://opengis.ch/)

Tę funkcję opracował [Alessandro Pasotti](https://github.com/elpaso)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="qgis-server-3" githubLink="https://github.com/qgis/QGIS/pull/67343" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Obsługa wartości "default" dla wymiaru czasu w WMS GetCapabilities
Parametr `default` jest częścią znacznika Dimension w odpowiedzi GetCapabilities. Wskazuje wartość domyślną, która zostanie użyta, jeśli żądanie GetMap nie określi wartości. Podobnie jak w przypadku warstw wektorowych można wybrać, by domyślnie wyświetlana była wartość minimalna lub maksymalna, wskazana wartość odniesienia albo "wszystkie wartości" — co odpowiada obecnej sytuacji, w której nie jest zapisywana żadna wartość domyślna.<br /><img src="https://github.com/user-attachments/assets/d91e42a0-a036-4a5d-b28c-f206f7814780" width="626" height="918" alt="wartość domyślna" /><br />**Szczegół implementacji**<br />Wykorzystujemy WmsDimensionInfo również dla grup, ponieważ przewidujemy możliwość dodania w przyszłości innych konfiguracji wymiarów dla grup i chcemy zachować spójność z warstwami wektorowymi. Obecnie dla grup można zdefiniować tylko wymiar "TIME".

Tę funkcję sfinansowała Ressources Naturelles Canada

Tę funkcję opracował [Julien Cabieces](https://github.com/troopa81)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-programmability" >}}
## Programowalność
{{<rich-box-start layoutClass="rounded" id="programmability-1" githubLink="https://github.com/qgis/QGIS/pull/67314" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Przeniesienie algorytmu SAGA 'Indeks komórek siatki rastrowej' do nowego API QgsSortedRasterBlockIndex
Tworzy płaski indeks dla QgsRasterBlock, posortowany według wartości komórek.<br />Opiera się na indeksowanym CSG_Grid z SAGA, szeroko wykorzystywanym w zestawie narzędzi SAGA do analizy terenu.<br />Obecnie zawiera również przeniesione narzędzie SAGA "Indeks komórek siatki" jako natywny algorytm "Indeks komórek siatki rastrowej". Algorytm ten nadaje rangi poprawnym komórkom siatki rastrowej o wartościach innych niż NoData według ich wartości, tworząc nową siatkę, w której każda komórka zawiera swój indeks w porządku sortowania (rangę), liczony od 0.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="programmability-2" githubLink="https://github.com/qgis/QGIS/pull/66910" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Usunięcie niezalecanych podklas WidgetWrapper w narzędziach przetwarzania
Realizuje krok 2 z https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-427-remove-deprecated-processing-gui-api.md.<br />Wtyczki, które nadal korzystały z tych niezalecanych podklas, trzeba będzie dostosować do interfejsu graficznego narzędzi przetwarzania w c++, zgodnie ze szczegółowym opisem w QEP.

Tę funkcję opracował [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-notable-fixes" >}}
## Ważniejsze poprawki
### Poprawki błędów autorstwa Alessandra Pasottiego (QCooperative)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| W systemie Windows może brakować ikony warstwy tymczasowej w drzewie warstw | [\#67531](https://github.com/qgis/QGIS/issues/67531) | [PR \#67532](https://github.com/qgis/QGIS/pull/67532) | [PR \#67556](https://github.com/qgis/QGIS/pull/67556) |
| Próba użycia polecenia „Ustaw komentarz...” dla widoku postgres w panelu Przeglądarka powoduje błąd | [\#67358](https://github.com/qgis/QGIS/issues/67358) | [PR \#67528](https://github.com/qgis/QGIS/pull/67528) | Nie |
| Grupy transakcji: po użyciu polecenia „Zapisz zmiany warstwy” nie można już wyłączyć trybu edycji warstw przez wycofanie zmian („no such savepoint”) | [\#67523](https://github.com/qgis/QGIS/issues/67523) | zgłoszenie w projekcie źródłowym GDAL [\#15294](https://github.com/OSGeo/gdal/issues/15294) | N/A |
| \[sqlite\]\[gpkg\] Punkty zapisu nie są usuwane po wykonaniu COMMIT | [\#15294](https://github.com/OSGeo/gdal/issues/15294) |  | N/A |
| \[REGRESJA\] Wczytywanie bazy danych PostgreSQL w panelu Przeglądarka jest znacznie wolniejsze w QGIS 4.2 niż w 3.44 | [\#67454](https://github.com/qgis/QGIS/issues/67454) | [PR \#67585](https://github.com/qgis/QGIS/pull/67585) | N/A |
| Okna „Ustaw komentarz” dla tabel i projektów w Postgres powinny zawijać tekst zamiast przewijać go w poziomie | [\#67357](https://github.com/qgis/QGIS/issues/67357) | [PR \#67594](https://github.com/qgis/QGIS/pull/67594) | Nie warto |
| PostgreSQL: nie wszystkie powiązane style są wczytywane wraz z warstwą | [\#67181](https://github.com/qgis/QGIS/issues/67181) | [PR \#67619](https://github.com/qgis/QGIS/pull/67619) | N/A |
| Znak zawijania tekstu etykiety jest uwzględniany po zmianie wielkości liter | [\#67501](https://github.com/qgis/QGIS/issues/67501) | [PR \#67767](https://github.com/qgis/QGIS/pull/67767/) | w toku |
| Obiekt odrzucony przez bazę danych jest uznawany za zapisany i tracony przy przełączaniu trybu edycji | [\#67474](https://github.com/qgis/QGIS/issues/67474) | [PR \#67792](https://github.com/qgis/QGIS/pull/67792) | Do zrobienia |
| Dostawca GDAL: raster w pliku GeoPackage zawierającym dane rastrowe i wektorowe otrzymuje układ współrzędnych warstw wektorowych (lub nie otrzymuje żadnego) przy użyciu GDAL \>= 3.12 | [\#67777](https://github.com/qgis/QGIS/issues/67777) | [PR \#67783](https://github.com/qgis/QGIS/pull/67783) | N/A |
| Żądanie WMS GetMap w QGIS Server zawiesza się podczas wyświetlania warstwy odwróconych poligonów z wypełnieniem gradientem od krawędzi uwzględniającym siłę rozmycia | [\#67142](https://github.com/qgis/QGIS/issues/67142) | Nie można odtworzyć, zamknięte |  |
| Obiekt odrzucony przez bazę danych jest uznawany za zapisany i tracony przy przełączaniu trybu edycji | [\#67474](https://github.com/qgis/QGIS/issues/67474) | [PR \#67792](https://github.com/qgis/QGIS/pull/67792) |  |
| Dodanie nowego obiektu za pomocą tabeli atrybutów na pustej warstwie powoduje awarię QGIS | [\#65025](https://github.com/qgis/QGIS/issues/65025) | [PR \#67816](https://github.com/qgis/QGIS/pull/67816) Zastąpiono rozwiązaniem Nyalla) |  |
| Żądanie WMS GetCapabilities kończy się błędem "Dekompresja nie powiodła się" w przypadku dużych dokumentów możliwości usługi (Qt6 decompressedSafetyCheckThreshold) | [\#66979](https://github.com/qgis/QGIS/issues/66979) | [PR \#67831](https://github.com/qgis/QGIS/pull/67831) | N/A |
| Żądanie WMS GetCapabilities kończy się błędem w przypadku odpowiedzi skompresowanej algorytmem gzip (QGIS 4.0 / Qt6) | [\#65418](https://github.com/qgis/QGIS/issues/65418) | [PR \#67854](https://github.com/qgis/QGIS/pull/67854) | N/A |
| Tabela kolorów jest ignorowana, jeśli dla obrazów TIFF istnieje pomocniczy plik XML z tabelą atrybutów | [\#62579](https://github.com/qgis/QGIS/issues/62579) | [PR \#67875](https://github.com/qgis/QGIS/pull/67875) | N/A |
| Żądanie WFS GetFeature kończy się błędem "Dekompresja nie powiodła się" w przypadku dużych odpowiedzi skompresowanych algorytmem gzip (Qt6 decompressedSafetyCheckThreshold), brak możliwości wyłączenia tego sprawdzania dla połączeń WFS | [\#67970](https://github.com/qgis/QGIS/issues/67970) | [PR \#68010](https://github.com/qgis/QGIS/pull/68010) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Poprawki błędów — Julien Cabieces (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Dostosowywanie QGIS4 nie działa | [\#67530](https://github.com/qgis/QGIS/issues/67530) | [PR \#67544](https://github.com/qgis/QGIS/pull/67544) | N/A |
| Kalkulator rastra w wersji 3.44LTR zwraca błędne wyniki | [\#67457](https://github.com/qgis/QGIS/issues/67457) | [PR \#67545](https://github.com/qgis/QGIS/pull/67545) | [PR \#67562](https://github.com/qgis/QGIS/pull/67562) |
| Pasek stanu znika po samym włączeniu dostosowywania interfejsu użytkownika | [\#67590](https://github.com/qgis/QGIS/issues/67590) | [PR \#67660](https://github.com/qgis/QGIS/pull/67660) | N/A |
| Brak tytułów dla elementu dostosowywania | Nie zgłoszono | [PR \#67662](https://github.com/qgis/QGIS/pull/67662) | N/A |
| Zakładki użytkownika nie są przenoszone do QGIS 4 | [\#67583](https://github.com/qgis/QGIS/issues/67583) | [PR \#67667](https://github.com/qgis/QGIS/pull/67667) | N/A |
| Migracja QGIS 3 -\> QGIS 4: przy pierwszym uruchomieniu QGIS interfejs jest wyświetlany w języku systemowym zamiast w języku ustawionym przez użytkownika | [\#65237](https://github.com/qgis/QGIS/issues/65237) | [PR \#67667](https://github.com/qgis/QGIS/pull/67667) | N/A |
| Migracja QGIS 3 -\> QGIS 4: ścieżki zapisane w QGIS3.ini nie są prawidłowo obsługiwane po przeniesieniu do QGIS4.ini | [\#65238](https://github.com/qgis/QGIS/issues/65238) | [PR \#67776](https://github.com/qgis/QGIS/pull/67776) | N/A |
| Migracja QGIS 3 -\> QGIS 4: przy uruchamianiu QGIS z opcjami --profiles-path i --profile plik QGIS3.ini nie jest kopiowany do QGIS4.ini, lecz zamiast tego tworzony jest nowy plik QGIS4.ini | [\#65239](https://github.com/qgis/QGIS/issues/65239) | Nie zostanie naprawione |  |
| Naprawa przeciągania i upuszczania w oknie dialogowym dostosowywania | [\#67968](https://github.com/qgis/QGIS/issues/67968) | [PR \#67709](https://github.com/qgis/QGIS/pull/67709) | N/A |
| pluginManagerInterface().pluginMetadata() zwraca pusty wynik/błąd, jeśli Menedżer wtyczek nigdy nie został otwarty | [\#67291](https://github.com/qgis/QGIS/issues/67291) | [PR \#67785](https://github.com/qgis/QGIS/pull/67785) | [PR \#67985](https://github.com/qgis/QGIS/pull/67985) |
| Dodanie zmiennej układu nie oznacza projektu jako zmodyfikowanego | [\#67261](https://github.com/qgis/QGIS/issues/67261) | [PR \#67789](https://github.com/qgis/QGIS/pull/67789) | [PR \#68004](https://github.com/qgis/QGIS/pull/68004) |
| Zmiana nadpisania zdefiniowanego przez dane w układzie nie oznacza projektu jako zmodyfikowanego | [\#67262](https://github.com/qgis/QGIS/issues/67262) | [PR \#67804](https://github.com/qgis/QGIS/pull/67804) | [PR \#67984](https://github.com/qgis/QGIS/pull/67984) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Poprawki błędów autorstwa Jeana Feldera (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Filtrowanie obiektów z warstwy WFS powoduje błąd w QGIS 4.2 | [\#67715](https://github.com/qgis/QGIS/issues/67715) | [PR \#67813](https://github.com/qgis/QGIS/pull/67813) | N/A |
| Problem z interpolacją TIN przy użyciu linii nieciągłości/strukturalnych | [\#66429](https://github.com/qgis/QGIS/issues/66429) | [PR \#67815](https://github.com/qgis/QGIS/pull/67815) | N/A |
| Błąd znacznika z czcionki w oknie profilu wysokościowego | [\#65865](https://github.com/qgis/QGIS/issues/65865) | [PR \#67818](https://github.com/qgis/QGIS/pull/67818) | N/A |
| Eksporter DXF zapisuje MTEXT w kodowaniu UTF-8, deklarując ANSI_949, gdy wybrano kodowanie CP949 | [\#67573](https://github.com/qgis/QGIS/issues/67573) | [PR \#67827](https://github.com/qgis/QGIS/pull/67827) | N/A |
| Nieprawidłowe sprawdzanie nan w QgsBox3D::isNull | Nie zgłoszono | [PR \#67852](https://github.com/qgis/QGIS/pull/67852) | [PR \#67876](https://github.com/qgis/QGIS/pull/67876) |
| Profil wysokościowy nie rozpoznaje symboli opartych na regułach | [\#56035](https://github.com/qgis/QGIS/issues/56035) | [PR \#67855](https://github.com/qgis/QGIS/pull/67855) | Do zrobienia |
| Przekrój wysokościowy z rastrowego NMT jest wyświetlany z przesunięciem | [\#58236](https://github.com/qgis/QGIS/issues/58236) | [PR \#67859](https://github.com/qgis/QGIS/pull/67859) | [PR \#67883](https://github.com/qgis/QGIS/pull/67883) |
| Profil wysokościowy: ustawienie wyglądu „Powierzchnia ciągła” nie działa już z danymi wektorowymi | [\#64302](https://github.com/qgis/QGIS/issues/64302) | [PR \#67864](https://github.com/qgis/QGIS/pull/67864) | N/A |
| Opcja „Powierzchnia ciągła” nie działa już w QGIS 3.38.1 | [\#58393](https://github.com/qgis/QGIS/issues/58393) | Nie można odtworzyć, zamknięte |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Jean Felder (Oslandia)](https://oslandia.com/en/)
### Poprawki błędów autorstwa Loïca Bartolettiego (Oslandia)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Naprawa kompilacji z LazPerf i Spatialindex | niezgłoszone na GitHubie, poprawki z FreeBSD | [PR \#67780](https://github.com/qgis/QGIS/pull/67780) | N/A |
| Naprawa fazowania/zaokrąglania | [\#67344](https://github.com/qgis/QGIS/issues/67344) | [PR \#67882](https://github.com/qgis/QGIS/pull/67882) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Loïc Bartoletti (Oslandia)](https://oslandia.com/en/)
### Poprawki błędów autorstwa Germána Carrillo (OPENGIS.ch)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Dostosowanie test_core_expression do GEOS 3.15 | Nie zgłoszono | [PR \#67592](https://github.com/qgis/QGIS/pull/67592) | N/A |
| GEOS 3.15: dzielenie kolekcji rozbija ją na części | [\#67478](https://github.com/qgis/QGIS/issues/67478) | [PR \#67650](https://github.com/qgis/QGIS/pull/67650) | N/A |
| \[geos\] Naprawa obsługi 'ZM' w konwersjach QGIS-GEOS-QGIS | Nie zgłoszono | [PR \#67747](https://github.com/qgis/QGIS/pull/67747) | N/A |
| Utrata wartości M podczas dzielenia obiektów | [\#40796](https://github.com/qgis/QGIS/issues/40796) | [PR \#67798](https://github.com/qgis/QGIS/pull/67798) | N/A |
| Kompilacja gałęzi głównej nie powodzi się przy użyciu rozwojowej wersji GEOS | [\#67886](https://github.com/qgis/QGIS/issues/67886) | [PR \#67926](https://github.com/qgis/QGIS/pull/67926) | N/A |
| Wykres kołowy nie działa w wersji 3.34.9-Prizren | [\#62904](https://github.com/qgis/QGIS/issues/62904) | To nie jest błąd | N/A |
| Dodaj obsługę geometrii Z/M w kliencie WFS | [\#57692](https://github.com/qgis/QGIS/issues/57692) | Już naprawiono | N/A |
| Różne domyślne wartości M w zależności od funkcji | [\#27792](https://github.com/qgis/QGIS/issues/27792) | Już naprawiono | N/A |
| Profil wysokościowy / QGIS 4: warstwy QgsPluginLayer nie są wyświetlane, jeśli inne warstwy są widoczne | [\#66965](https://github.com/qgis/QGIS/issues/66965) | [PR \#67967](https://github.com/qgis/QGIS/pull/67967) | N/A |
| Zlicz obiekty przechodzące przez model | [\#15085](https://github.com/qgis/QGIS/issues/15085) | Już naprawiono | N/A |
| Awaria podczas dzielenia obiektu CurvePolygon w głównej gałęzi QGIS | [\#68203](https://github.com/qgis/QGIS/issues/68203) | [PR \#68220](https://github.com/qgis/QGIS/pull/68220) | N/A |
| Scalanie obiektów CurvedPolygon zamienia rzeczywiste łuki na odcinki w QGIS | [\#60961](https://github.com/qgis/QGIS/issues/60961) | Już naprawiono | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Germán Carrillo (OPENGIS.ch)](https://opengis.ch/)
### Poprawki błędów — Alexander Bruy (QCooperative)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Eksport do GeoParquet zapisuje 0 obiektów bez żadnego komunikatu: okno dialogowe „Zapisz jako” ogranicza domyślną wartość COMPRESSION_LEVEL (-1) do 0, co jest nieprawidłowe dla domyślnego kodeka SNAPPY (GDAL 3.12) | [\#66822](https://github.com/qgis/QGIS/issues/66822) | Już naprawiono |  |
| Błąd i najdłuższy czas wykonania qgis:tilesxyzdirectory w QGIS 3.34.15-Prizren 'Prizren' (386f2583a69) | [\#60526](https://github.com/qgis/QGIS/issues/60526) | Już naprawiono |  |
| Błąd histogramu rastra | [\#38298](https://github.com/qgis/QGIS/issues/38298) | Nie można odtworzyć, zamknięte |  |
| \[Przetwarzanie\] „Odległość do najbliższego hubu” (native:distancetonearesthub) nie działa, jeśli nie ustawiono obu wyjść, choć oba są opcjonalne | [\#67548](https://github.com/qgis/QGIS/issues/67548) | [PR \#67549](https://github.com/qgis/QGIS/pull/67549) | [PR \#67551](https://github.com/qgis/QGIS/pull/67551) |
| Algorytm otoczki wklęsłej generuje nieprawidłowy wynik | [\#54561](https://github.com/qgis/QGIS/issues/54561) | Już naprawiono |  |
| Strefa czasowa jest ignorowana podczas wyświetlania listy stylów zapisanych w GeoPackage | Nie zgłoszono | [PR \#67554](https://github.com/qgis/QGIS/pull/67554) | [PR \#67579](https://github.com/qgis/QGIS/pull/67579) |
| Podczas pobierania listy stylów z GeoPackage zwracane są zduplikowane style | Nie zgłoszono | [PR \#67577](https://github.com/qgis/QGIS/pull/67577) | [PR \#67604](https://github.com/qgis/QGIS/pull/67604) |
| Nieprawidłowe wyświetlanie strony pomocy przy konfigurowaniu ustawień tworzenia GDAL | [\#47433](https://github.com/qgis/QGIS/issues/47433) | [PR \#67588](https://github.com/qgis/QGIS/pull/67588) | N/A |
| cień w obszarze wykresu histogramu rastra może wprowadzać w błąd | [\#41113](https://github.com/qgis/QGIS/issues/41113) | [PR \#67614](https://github.com/qgis/QGIS/pull/67614) | N/A |
| Dostawca danych SensorThings odczytuje ustawienia nagłówków HTTP z niewłaściwej sekcji | Nie zgłoszono | [PR \#67639](https://github.com/qgis/QGIS/pull/67639) | [PR \#67679](https://github.com/qgis/QGIS/pull/67679) |
| QGIS nie znajduje już stylów zapisanych w GeoPackage | [\#58467](https://github.com/qgis/QGIS/issues/58467) | [PR \#67607](https://github.com/qgis/QGIS/pull/67607) | [PR \#67846](https://github.com/qgis/QGIS/pull/67846) |
| Nie można odczytać XML kafelków wektorowych wygenerowanego w QGIS 3 | [\#65477](https://github.com/qgis/QGIS/issues/65477) | [PR \#67647](https://github.com/qgis/QGIS/pull/67647) | [PR \#67680](https://github.com/qgis/QGIS/pull/67680) |
| Zmiana metody wyznaczania min/max dla rastra jednokanałowego nie aktualizuje samych wartości min/max | [\#26593](https://github.com/qgis/QGIS/issues/26593) | [PR \#67666](https://github.com/qgis/QGIS/pull/67666) | N/A |
| Od QGIS 4.0 brak komunikatów dziennika z qgis.testing.start_app(): sygnał QgsMessageLog.messageReceived(message, tag, level) nigdy nie jest emitowany | [\#67668](https://github.com/qgis/QGIS/issues/67668) | [PR \#67670](https://github.com/qgis/QGIS/pull/67670) | N/A |
| W menu przepełnienia brakuje przycisków narzędzi z menu podręcznymi | [\#58641](https://github.com/qgis/QGIS/issues/58641) | [PR \#67690](https://github.com/qgis/QGIS/pull/67690) | N/A |
| WCS GetCoverage - Problem z GRIDORIGIN i GRIDOFFSETS dla układów współrzędnych szerokość/długość geograficzna (EPSG:4326 i EPSG:4617) | [\#59445](https://github.com/qgis/QGIS/issues/59445) | [PR \#67760](https://github.com/qgis/QGIS/pull/67760) | [PR \#67781](https://github.com/qgis/QGIS/pull/67781) |
| usuń QTEST_DISABLE_KEYPAD_NAVIGATION z testów (napraw błąd kompilacji z Qt 6.12) | Nie zgłoszono | [PR \#67763](https://github.com/qgis/QGIS/pull/67763) | N/A |
| Statystyki strefowe działają tylko z plikami Shapefile | [\#46602](https://github.com/qgis/QGIS/issues/46602) | [PR \#67765](https://github.com/qgis/QGIS/pull/67765) | [PR \#67850](https://github.com/qgis/QGIS/pull/67850) |
| Ostrzeżenie o przestarzałości w dostawcy GPX | Nie zgłoszono | [PR \#67782](https://github.com/qgis/QGIS/pull/67782) | N/A |
| Warstwy WCS z ciągiem zapytania tracą parametr ciągu zapytania podczas wywoływania metody GetCoverage | [\#52842](https://github.com/qgis/QGIS/issues/52842) | [PR \#67811](https://github.com/qgis/QGIS/pull/67811) | [PR \#67851](https://github.com/qgis/QGIS/pull/67851) |
| Kafelki XYZ z plików lokalnych nie działają już w wersjach z serii 4.X | [\#66518](https://github.com/qgis/QGIS/issues/66518) | [PR \#67879](https://github.com/qgis/QGIS/pull/67879) | N/A |
| Nie można wyłączyć klasyfikacji symetrycznej dla symbolu stopniowego | [\#65853](https://github.com/qgis/QGIS/issues/65853) | [PR \#67902](https://github.com/qgis/QGIS/pull/67902) | [PR \#67947](https://github.com/qgis/QGIS/pull/67947) |
| QGIS nie używa ustawienia TRANSPARENT=FALSE deklarowanego w opisie możliwości usługi WMS | [\#42951](https://github.com/qgis/QGIS/issues/42951) | Nie można odtworzyć, zamknięte |  |
| Wykresy w układzie: dla wszystkich serii wykresu kołowego używana jest tylko pierwsza paleta kolorów | [\#67159](https://github.com/qgis/QGIS/issues/67159) | [PR \#67954](https://github.com/qgis/QGIS/pull/67954) | N/A |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Autorem tej funkcji jest [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Poprawki błędów autorstwa Celii Buiry (OPENGIS.ch)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Zapobieganie nadpisywaniu zmian w modelu przez wiele okien narzędzia Projektowanie modelu | Nie zgłoszono | [PR \#68000](https://github.com/qgis/QGIS/pull/68000) |  |
| Funkcja „Wyświetl warstwy wynikowe” w oknie „Projektowanie modelu” nie działa, jeśli na warstwie wektorowej zastosowano indeks przestrzenny | [\#67743](https://github.com/qgis/QGIS/issues/67743) | [PR \#68076](https://github.com/qgis/QGIS/pull/68076) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracowała [Celia Buira (OPENGIS.ch)](http://opengis.ch/)
### Poprawki błędów autorstwa Stefanosa Natsisa (Lutra Consulting)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Zabezpieczenie przed zapisem poza granicami tablicy w array_insert | Nie zgłoszono | [PR \#67888](https://github.com/qgis/QGIS/pull/67888) | N/A |
| Naprawa identyfikowania i podświetlania punktów chmury punktów w widokach 3D o różnych układach współrzędnych | Nie zgłoszono | [PR \#67990](https://github.com/qgis/QGIS/pull/67990) | Nie |
| Zapewnienie, że strona menedżera stylów nie jest pierwszą stroną dla warstw chmur punktów | Nie zgłoszono | [PR \#67991](https://github.com/qgis/QGIS/pull/67991) | N/A |
| Naprawiono etykiety VPC, gdy układ współrzędnych warstwy różni się od układu współrzędnych mapy | Nie zgłoszono | [PR \#68009](https://github.com/qgis/QGIS/pull/68009) | Nie |
| Naprawiono edycję chmury punktów, gdy układy współrzędnych warstwy i mapy są różne | Nie zgłoszono | [PR \#68015](https://github.com/qgis/QGIS/pull/68015) | Nie |
| Poprawiono stan globalnego cieniowania mapy przy rozpoczynaniu nowego projektu | Nie zgłoszono | [PR \#68021](https://github.com/qgis/QGIS/pull/68021) | [PR \#68047](https://github.com/qgis/QGIS/pull/68047) |
| Nie można anulować przesuwania elementów adnotacji | [\#66701](https://github.com/qgis/QGIS/issues/66701) | [PR \#68028](https://github.com/qgis/QGIS/pull/68028) | N/A |
| Włączono nawigację za pomocą klawiatury na ekranie powitalnym | [\#64891](https://github.com/qgis/QGIS/issues/64891) | [PR \#68070](https://github.com/qgis/QGIS/pull/68070) | N/A |
| Ukrywanie ekranu powitalnego po kliknięciu „Nowy projekt” | Nie zgłoszono | [PR \#68071](https://github.com/qgis/QGIS/pull/68071) | N/A |
| Dodanie warstwy z niestandardowym QgsRasterDataProvider powoduje awarię QGIS | [\#59284](https://github.com/qgis/QGIS/issues/59284) | [PR \#68101](https://github.com/qgis/QGIS/pull/68101) | Nie |
| Drzewo warstw przekroju wysokościowego: warstwa dodana metodą „przeciągnij i upuść” pojawia się dwukrotnie | [\#64957](https://github.com/qgis/QGIS/issues/64957) | [PR \#68104](https://github.com/qgis/QGIS/pull/68104) | Nie |
| Naprawiono odczyt spoza dozwolonego zakresu w implementacji odległości Levenshteina | Nie zgłoszono | [PR \#68130](https://github.com/qgis/QGIS/pull/68130) | [PR \#68199](https://github.com/qgis/QGIS/pull/68199) |
| Strona powitalna: nie można otworzyć pustego projektu, gdy QGIS domyślnie uruchamia się z ostatnim projektem | [\#68121](https://github.com/qgis/QGIS/issues/68121) | [PR \#68139](https://github.com/qgis/QGIS/pull/68139) | N/A |
| Błąd asercji przy anulowaniu usuwania atrybutu używanego do sortowania | [\#68157](https://github.com/qgis/QGIS/issues/68157) | [PR \#68158](https://github.com/qgis/QGIS/pull/68158) | Nie |
| Style domyślne niedostępne | [\#68160](https://github.com/qgis/QGIS/issues/68160) | [PR \#68164](https://github.com/qgis/QGIS/pull/68164) | N/A |
| Wybierz domyślnie http/https/ftp podczas dodawania danych za pomocą protokołu | Nie zgłoszono | [PR \#68167](https://github.com/qgis/QGIS/pull/68167) | Nie |
| Siatki I3S .slpk nie działają w QGIS4 | [\#66100](https://github.com/qgis/QGIS/issues/66100) | [PR \#68185](https://github.com/qgis/QGIS/pull/68185) | Nie |
| Naprawiono renderowanie warstw I3S, dla których zdefiniowano i3s-scale_x/y | [\#66100](https://github.com/qgis/QGIS/issues/66100) | [PR \#68187](https://github.com/qgis/QGIS/pull/68187) | Nie |
| Usunięto ostrzeżenie QT dotyczące elementu nadrzędnego podmenu | Nie zgłoszono | [PR \#68188](https://github.com/qgis/QGIS/pull/68188) | Nie |
| Filtr dostawcy danych z plików CVS / tekstowych z separatorami zwraca zero obiektów, gdy w nazwie kolumny występuje spacja | [\#68189](https://github.com/qgis/QGIS/issues/68189) | [PR \#68194](https://github.com/qgis/QGIS/pull/68194) | Nie |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Poprawki błędów autorstwa Jana Cahy (Lutra Consulting)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Obsługa QgsInterval w wyrażeniach dla sterownika PG | [\#62577](https://github.com/qgis/QGIS/issues/62577) | [PR \#68066](https://github.com/qgis/QGIS/pull/68066) |  |
| Nie szacuj zasięgu dla TopoGeometry | [\#60593](https://github.com/qgis/QGIS/issues/60593) | [PR \#68057](https://github.com/qgis/QGIS/pull/68057) |  |
| Napraw problem potencjalnie długiego czasu wczytywania schematów z projektami QGIS w panelu Przeglądarka | [\#66990](https://github.com/qgis/QGIS/issues/66990) | [PR \#68052](https://github.com/qgis/QGIS/pull/68052) |  |
| Problemy z widżetem edycji chmury punktów w 3D | Nie zgłoszono | [PR \#68020](https://github.com/qgis/QGIS/pull/68020) |  |
| Algorytm „Utwórz wirtualną chmurę punktów (VPC)” powinien obsługiwać tylko VPC i VPZ | Nie zgłoszono | [PR \#68005](https://github.com/qgis/QGIS/pull/68005) |  |
| Liczba obiektów dla reguły ELSE w module renderującym opartym na regułach | [\#27893](https://github.com/qgis/QGIS/issues/27893) | [PR \#67989](https://github.com/qgis/QGIS/pull/67989) |  |
| Dodaj -cwhere dla gdalwarp podczas przycinania rastra za pomocą warstwy wektorowej z filtrem obiektów | [\#67383](https://github.com/qgis/QGIS/issues/67383) | [PR \#67928](https://github.com/qgis/QGIS/pull/67928) |  |
| gdal_connection_details_from_layer() dla źródeł GDAL/OGR z vsiPrefix | [\#61144](https://github.com/qgis/QGIS/issues/61144) | [PR \#67823](https://github.com/qgis/QGIS/pull/67823) |  |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Funkcję opracował [Jan Caha (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Poprawki błędów autorstwa Nyalla Dawsona (North Road)
| Tytuł błędu | URL zgłoszenia w issues.qgis.org (jeśli zgłoszono) | Adres URL commitu (Github) | Commit przenoszący zmiany do wersji 3.44 (GitHub) |
| --- | --- | --- | --- |
| Naprawiono błąd powodujący awarię podczas etykietowania | [\#68210](https://github.com/qgis/QGIS/issues/68210) | [PR \#68234](https://github.com/qgis/QGIS/pull/68234) | [PR \#68247](https://github.com/qgis/QGIS/pull/68247) |
| Naprawiono błąd powodujący awarię podczas dodawania pola do pustej tabeli za pośrednictwem tabeli atrybutów |  | [PR \#68146](https://github.com/qgis/QGIS/pull/68146) |  |
| Usunięto niebezpieczną logikę obsługi nazw warstw postgres |  | [PR \#68145](https://github.com/qgis/QGIS/pull/68145) |  |
| Naprawiono awarię podczas wklejania elementów do nowego, pustego modelu | [\#68100](https://github.com/qgis/QGIS/issues/68100) | [PR \#68143](https://github.com/qgis/QGIS/pull/68143) |  |
| Naprawiono awarię przy zamykaniu projektu, gdy otwarte jest okno dialogowe nowego obiektu |  | [PR \#68112](https://github.com/qgis/QGIS/pull/68112) |  |
| Naprawiono nakładanie się widżetów w oknie dialogowym konfiguracji 3D |  | [PR \#68111](https://github.com/qgis/QGIS/pull/68111) |  |
| \[afs\] Obsługa różnic w wielkości liter między nazwami obiektów na poziomie usługi a nazwami w json | [\#67979](https://github.com/qgis/QGIS/issues/67979) | [PR \#67983](https://github.com/qgis/QGIS/pull/67983) |  |
| Naprawa błędów testów - bez aktualizowania projektu podczas ustawiania początkowego stanu widżetu przyciągania na podstawie projektu |  | [PR \#67956](https://github.com/qgis/QGIS/pull/67956) |  |
| Zapobieganie rekurencji podczas edycji kolumn |  | [PR \#67949](https://github.com/qgis/QGIS/pull/67949) |  |
| Naprawiono zawieszanie się programu podczas renderowania etykiet z bardzo dużymi wartościami kąta | [\#67885](https://github.com/qgis/QGIS/issues/67885) | [PR \#67913](https://github.com/qgis/QGIS/pull/67913) | [PR \#67948](https://github.com/qgis/QGIS/pull/67948) |
| Zastosowano wydajniejszy sposób obsługi wczytywania starych projektów z poprawką dotyczącą znacznika z czcionki- \#67914 | [\#67901](https://github.com/qgis/QGIS/issues/67901) | [PR \#67914](https://github.com/qgis/QGIS/pull/67914) |  |
| Naprawiono brak liczby obiektów w modelu po zakończeniu jego wykonywania | [\#67874](https://github.com/qgis/QGIS/issues/67874) | [PR \#67896](https://github.com/qgis/QGIS/pull/67896) |  |
| Usunięto wyciek pamięci związany z obiektami QCompleter- \#67894 |  | [PR \#67894](https://github.com/qgis/QGIS/pull/67894) |  |
| Przyspieszono wykonywanie wyrażeń like |  | [PR \#67871](https://github.com/qgis/QGIS/pull/67871) |  |
| Usunięto wyciek pamięci w QgsAttributesFormLayoutModel |  | [PR \#67870](https://github.com/qgis/QGIS/pull/67870) |  |
| Przyspieszenie funkcji unaccent i przywrócenie jej użycia w wyszukiwaniu |  | [Propozycja zmian \#67868](https://github.com/qgis/QGIS/pull/67868) |  |
| Naprawa błędów w modelu tabeli atrybutów | [\#65025](https://github.com/qgis/QGIS/issues/65025) | [Propozycja zmian \#67856](https://github.com/qgis/QGIS/pull/67856) |  |
| Dodanie widżetów do wyboru strefy czasowej oraz QDateTime z jawnie określoną strefą czasową | [\#67496](https://github.com/qgis/QGIS/issues/67496) | [Propozycja zmian \#67820](https://github.com/qgis/QGIS/pull/67820) |  |
| Naprawa błędów maskowania selektywnego związanych z kryciem/trybami mieszania | [\#49488](https://github.com/qgis/QGIS/issues/49488) | [Propozycja zmian \#67810](https://github.com/qgis/QGIS/pull/67810) |  |
| Usunięcie kilku drobnych wycieków pamięci |  | [Propozycja zmian \#67808](https://github.com/qgis/QGIS/pull/67808) |  |
| Usunięcie wycieku pamięci podczas parsowania wyrażeń |  | [Propozycja zmian \#67806](https://github.com/qgis/QGIS/pull/67806) |  |
| Znaczne przyspieszenie równoległego renderowania projektów intensywnie wykorzystujących wyrażenia | [\#67718](https://github.com/qgis/QGIS/issues/67718) | [Propozycja zmian \#67771](https://github.com/qgis/QGIS/pull/67771) |  |
| Usunięcie wycieku pamięci związanego z obiektami bez obiektu nadrzędnego |  | [PR \#67770](https://github.com/qgis/QGIS/pull/67770) |  |
| Naprawiono wyciek pamięci związany z QgsVersionInfo na ekranie powitalnym |  | [PR \#67677](https://github.com/qgis/QGIS/pull/67677) |  |
| Naprawiono wyciek pamięci związany z lokalnym dla wątku obiektem QSettings |  | [PR \#67676](https://github.com/qgis/QGIS/pull/67676) |  |
| Przy zmianie sposobu wyświetlania rastra na pseudokolor pojedynczego kanału używaj domyślnej palety kolorów |  | [PR \#67674](https://github.com/qgis/QGIS/pull/67674) |  |
| \[mssql\] Naprawiono obsługę SRID |  | [PR \#67653](https://github.com/qgis/QGIS/pull/67653) | [PR \#67673](https://github.com/qgis/QGIS/pull/67673) |
| Naprawiono awarię podczas grupowania elementów układu | [\#61702](https://github.com/qgis/QGIS/issues/61702) | [PR \#67661](https://github.com/qgis/QGIS/pull/67661) |  |
| Naprawiono awarię podczas otwierania menu kontekstowego dla warstw w przeglądarce, które nie pochodzą z baz danych |  | [PR \#67658](https://github.com/qgis/QGIS/pull/67658) |  |
| Naprawiono przypisanie własności obiektów potomnych QObject warstw mapy do obiektów nadrzędnych |  | [PR \#67656](https://github.com/qgis/QGIS/pull/67656) |  |
| \[mssql\] Naprawiono utratę srid/wkbtype podczas inicjalizacji | [PR \#67672](https://github.com/qgis/QGIS/pull/67672) | [PR \#67654](https://github.com/qgis/QGIS/pull/67654) |  |
| Naprawiono brak informacji o układzie współrzędnych w podpowiedziach dla warstw z niestandardowym układem współrzędnych |  | [PR \#67652](https://github.com/qgis/QGIS/pull/67652) |  |
| Naprawiono awarię podczas przełączania między warstwami rastrowymi obsługującymi histogramy a warstwami bez ich obsługi |  | [PR \#67651](https://github.com/qgis/QGIS/pull/67651) |  |
| Naprawiono awarię podczas zmiany stylu za pomocą menedżera stylów w panelu stylu warstwy |  | [PR \#67599](https://github.com/qgis/QGIS/pull/67599) |  |
| Naprawiono błąd powodujący otwieranie zadokowanych tabel atrybutów obok siebie zamiast na kartach | [\#65633](https://github.com/qgis/QGIS/issues/65633) | [PR \#67572](https://github.com/qgis/QGIS/pull/67572) | [PR \#67644](https://github.com/qgis/QGIS/pull/67644) |
| Zapewniono, że identyfikatory warstw nigdy nie będą zbyt długie | [\#67164](https://github.com/qgis/QGIS/issues/67164) | [PR \#67570](https://github.com/qgis/QGIS/pull/67570) |  |
| Naprawiono błędy powodujące wyjątki podczas uruchamiania w trybie wsadowym algorytmów generujących pliki html |  | [PR \#67560](https://github.com/qgis/QGIS/pull/67560) | [PR \#67567](https://github.com/qgis/QGIS/pull/67567) |
| Usunięto niedziałające ustawienie skryptów uruchamianych przed wykonaniem i po nim | [\#44651](https://github.com/qgis/QGIS/issues/44651) | [PR \#67559](https://github.com/qgis/QGIS/pull/67559) | [PR \#67569](https://github.com/qgis/QGIS/pull/67569) |
| Naprawiono eksportowanie animacji w trybie Film z poziomu kontrolera czasowego |  | [PR \#67494](https://github.com/qgis/QGIS/pull/67494) |  |
| Naprawiono korzystanie z QgsAbstractProcessingParameterWidgetWrapper za pośrednictwem PyQGIS- \#67491 | [\#67401](https://github.com/qgis/QGIS/issues/67401) | [PR \#67491](https://github.com/qgis/QGIS/pull/67491) | [PR \#67511](https://github.com/qgis/QGIS/pull/67511) |

Tę funkcję sfinansowała [QGIS.ORG (z darowizn i składek członków wspierających)](https://qgis.org/)

Tę funkcję opracował [Nyall Dawson (North Road)](https://north-road.com/)

{{<changelog-category-end >}}

{{<content-end >}}
