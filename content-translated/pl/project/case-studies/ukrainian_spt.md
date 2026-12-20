---
HasBanner: false
archived: true
date: 2022-12-31
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/ukraine_spt1.png
title: Ukraińska otwarta inicjatywa tworzenia narzędzi do planowania przestrzennego
  w środowisku QGIS
type: case-study

---
{{<content-start >}}
# Ukraińska otwarta inicjatywa tworzenia narzędzi do planowania przestrzennego w środowisku QGIS
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>31 grudnia 2022</span>
</p>

## Wprowadzenie
Założona w 2018 roku Julie\'s Data to ukraińska firma konsultingowa dostarczająca otwarte rozwiązania do powszechnego użytku. Skupiamy się głównie na strategicznej ocenie oddziaływania na środowisko z wykorzystaniem GIS, planowaniu urbanistycznym, opracowywaniu i prowadzeniu kursów QGIS oraz prowadzeniu opisanego poniżej projektu crowdsourcingowego.

Współpracując przez ostatnie kilka lat ze społecznościami lokalnymi, firma Julie\'s Data opracowała koncepcję rozwiązania określonego zestawu problemów administracji publicznej wynikających z braku nowoczesnych narzędzi do zarządzania geodanymi. Jednym z takich problemów jest brak wysokiej jakości, dostępnych i legalnych lokalnych danych geoprzestrzennych z katastrów, które umożliwiają społecznościom zaistnienie na światowej mapie inwestycyjnej i pozwalają im tworzyć warunki do zdrowej konkurencji między propozycjami zrównoważonego rozwoju.

W lutym 2022 roku, dwa dni przed rosyjską agresją na pełną skalę, ukraiński rząd przyjął dekret określający obowiązkową strukturę baz danych planowania przestrzennego — podstawowego źródła danych do zasilania i prowadzenia systemów katastralnych.

Kierując się zasadami otwartego oprogramowania, na początku czerwca firma Julie\'s Data (<https://juliesdata.com/>) uruchomiła inicjatywę crowdsourcingową mającą na celu wdrożenie wspomnianej struktury za pomocą otwartych narzędzi i zaprosiła wszystkich do wspólnego tworzenia narzędzi GIS do planowania przestrzennego z wykorzystaniem QGIS.
## Powoływanie do życia narzędzi planowania przestrzennego
Inicjatywa spotkała się z dużym odzewem społeczności — wpłynęło ponad 100 zgłoszeń od osób chętnych do udziału z różnych regionów Ukrainy, w tym z obwodów chersońskiego, zaporoskiego, charkowskiego, czernihowskiego, kijowskiego, lwowskiego, iwanofrankiwskiego, połtawskiego i winnickiego.

W rezultacie powstała grupa 62 uczestników różnych specjalności — architektów, geodetów, mierniczych, kartografów, specjalistów GIS, ekologów, naukowców, przedstawicieli samorządu lokalnego i innych. Uczestnicy postawili sobie za cel stworzenie wysokiej jakości narzędzi do planowania przestrzennego (dla wygody nazywanych SPT), opartych na zatwierdzonej strukturze geobazy, tak aby każda zainteresowana osoba mogła swobodnie i bez zbędnych kosztów eksploatacyjnych wykorzystywać je do realizacji swoich zadań — w zawodowej praktyce urbanistycznej, działalności naukowej, edukacyjnej lub publicznej. Dlatego postanowiono udostępniać przyszłe SPT na warunkach licencji CC BY-SA.

Do realizacji SPT wybrano QGIS, ponieważ spełnia dwa główne wymagania uczestników: po pierwsze - zapewnia każdemu uczestnikowi możliwość włączenia się do pracy bez przeszkód, a po drugie - daje wszystkim możliwość korzystania z opracowanych SPT bez zbędnych barier i kosztów. Większość uczestników po raz pierwszy zetknęła się z QGIS podczas projektu i zaczęła go używać w pracy zawodowej.

Prace grupy inicjatywnej koordynowali jej organizatorzy, a podczas regularnych spotkań omawiano zadania, propozycje, pytania i problemy pojawiające się w toku prac. Komunikacja odbywała się głównie na czacie w komunikatorze, gdzie uczestnicy prowadzili konstruktywne dyskusje w poszukiwaniu prawdy.

Grupa robocza z powodzeniem wdrożyła bazę danych w formatach PostgreSQL i GeoPackage oraz utworzyła formularze dla klas (warstw), uwzględniając reguły integralności danych zatwierdzone w wymaganiach dotyczących geoprzestrzennej bazy danych i skonfigurowane w QGIS. W pliku projektu .qgs skonfigurowano bibliotekę symboli z symbolizacją opartą na regułach dla każdej klasy (warstwy). Ustawienia stylu każdej warstwy przetestowano i zapisano w geoprzestrzennej bazie danych SPT.

<figure>
<img src="../images/ukraine_spt1.png" class="align-left" alt="ukraine_spt1.png" />
<figcaption><em>Przykład biblioteki symboli</em></figcaption>
</figure>

Dotychczasowe rezultaty prac grupy inicjatywnej zaprezentowano 19 października 2022 r. podczas otwartego webinarium \"Wolne narzędzia do opracowywania dokumentacji urbanistycznej. Prezentacja pierwszego etapu\", które zgromadziło szerokie grono specjalistów i przedstawicieli społeczności z całej Ukrainy.

Podczas webinarium uczestnicy projektu dzielili się nie tylko doświadczeniami z udziału w projekcie, lecz także własnymi doświadczeniami z korzystania z QGIS oraz pierwszymi osiągnięciami w opracowywaniu dokumentacji urbanistycznej za pomocą stworzonych narzędzi.

<figure>
<img src="../images/ukraine_spt2.png" class="align-left" alt="ukraine_spt2.png" />
<figcaption><em>Przykład planu urbanistycznego utworzonego za pomocą SPT</em></figcaption>
</figure>

Rozumiemy, że do szerokiego wdrożenia GIS w zarządzaniu sprawami publicznymi Ukraina potrzebuje silnej społeczności skupionej wokół otwartego oprogramowania. Dlatego wśród innych uczestników zaprosiliśmy Anitę Grazer, która podzieliła się przemyśleniami na temat tego, jak austriackie samorządy wykorzystują rozwiązania o otwartym kodzie źródłowym i jak kształtują one zrównoważone społeczeństwo odporne na wyzwania.

Opinie wyrażone podczas webinarium znalazły oddźwięk wśród słuchaczy, o czym świadczy ponad 600 próśb o udostępnienie SPT od architektów, specjalistów ds. gospodarowania gruntami, przedstawicieli władz lokalnych, nauczycieli akademickich i naukowców. Każdy może otrzymać aktualne SPT, przesyłając formularz internetowy dostępny tutaj: <https://juliesdata.com/form/zapit-na-otrimannya-bgd-mistobud>. Nagranie wideo z webinarium jest dostępne w serwisie YouTube (<https://youtu.be/ZRX1nI5Tkv0/>).
## Wnioski
Nasza inicjatywa nadal się rozwija i zapraszamy wszystkich, którzy chcą do niej dołączyć. Najważniejsze zagadnienia na kolejnym etapie to relacje między klasami geoprzestrzennej bazy danych, narzędzia do weryfikacji reguł topologii, które są wymagane prawem, a także opracowanie minimalnego zestawu funkcji SPT do efektywnej pracy z dokumentacją przestrzenną dla społeczności lokalnych.

W tych czasach radykalnych zmian dostrzegamy kruchość społeczeństw opartych na scentralizowanej infrastrukturze danych, gdy byt społeczności zależy od woli właścicieli infrastruktury.

Wierzymy, że nasze SPT staną się jednym z praktycznych narzędzi zapewniających swobodę przeglądania i tworzenia danych przestrzennych oraz udziału w podejmowaniu decyzji politycznych.
## Autorzy
Yuliia Maksymova, kandydatka nauk technicznych, asystentka w Katedrze Geoinformatyki i Fotogrametrii KNUBA, współzałożycielka i specjalistka GIS w Julie\'s Data, strona na Facebooku <https://www.facebook.com/profile.php?id=100006853998055>. e-mail: <office@juliesdata.com>

Oleksii Boiko, specjalista GIS, współzałożyciel Julie\'s Data, e-mail: <contact@juliesdata.com>.

{{<content-end >}}
