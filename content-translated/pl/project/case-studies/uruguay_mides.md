---
HasBanner: false
archived: true
date: 2016-03-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/uruguay_mides1.png
title: Wykorzystanie QGIS w Ministerstwie Rozwoju Społecznego Urugwaju (MIDES)
type: case-study

---
{{<content-start >}}
# Wykorzystanie QGIS w Ministerstwie Rozwoju Społecznego Urugwaju (MIDES)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 marca 2016</span>
</p>

## Wprowadzenie
Ministerstwo Rozwoju Społecznego Urugwaju ([MIDES,](http://www.mides.gub.uy/innovaportal/v/4376/3/innova.front/mision) skrót nazwy hiszpańskiej) odpowiada za krajową politykę społeczną. MIDES odpowiada również za koordynację — zarówno na poziomie sektorowym, jak i terytorialnym — oraz powiązanie, monitorowanie, nadzór i ocenę planów, programów i projektów w obszarach swoich kompetencji, dążąc do umocnienia progresywnej, redystrybucyjnej polityki społecznej.

Krajowy Wydział Oceny i Monitorowania ([DINEM](http://dinem.mides.gub.uy/innovaportal/v/25948/11/innova.front/mision-y-cometidos) ) jest sekcją MIDES, która nadzoruje monitorowanie i ocenę planów, programów, działań, narzędzi i projektów społecznych na terenie całego kraju. DINEM również wytwarza informacje niezbędne do usprawnienia ich opracowywania i wdrażania oraz nimi zarządza.

[Departament Geografii DINEM](http://dinem.mides.gub.uy/innovaportal/v/25507/11/innova.front/departamento-de-geografia) odpowiada za wytwarzanie i analizę informacji geograficznej oraz zarządzanie nią,
## QGIS w Departamencie Geografii DINEM
Od czasu umocnienia struktur Departamentu Geografii w 2012 roku staramy się wykorzystywać otwarte oprogramowanie do realizacji naszych zadań. W szczególności do zarządzania szeroko zakrojonymi pracami terenowymi, obejmującymi około 40,000 wizyt rocznie w gospodarstwach domowych zagrożonych wykluczeniem społecznym na terenie całego kraju. Celem było utworzenie szczegółowej bazy danych z georeferencją dotyczącej gospodarstw domowych objętych działaniami, aby usprawnić realizację polityki społecznej. Dane zbierano przede wszystkim po to, by zwiększyć zasięg programów świadczeń pieniężnych ([\"Zasiłki rodzinne -- Plan równości\"](https://www.bps.gub.uy/3540/plan-de-equidad.html) oraz [\"Urugwajska karta socjalna\"](http://www.mides.gub.uy/innovaportal/v/55480/3/innova.front/tarjeta-uruguay-social-tus)). Stosowany formularz ankiety uwzględnia kwestie społeczne, mieszkaniowe i środowiskowe.

Organizacja takich prac terenowych wymagała wykorzystania pakietów statystycznych do zarządzania powstałą bazą danych, a także intensywnego korzystania z GIS do organizowania wyjazdów w teren i nadawania georeferencji zebranym danym.

<figure>
<img src="../images/uruguay_mides1.png" class="align-center" alt="uruguay_mides1.png" />
<figcaption>QGIS w praktyce: identyfikacja domów w nieformalnych osiedlach na potrzeby realizacji prac terenowych</figcaption>
</figure>

Choć na początku prac wdrożono oprogramowanie własnościowe, rozwój samych zadań stopniowo wymuszał zastąpienie go otwartym oprogramowaniem. W miarę postępującej informatyzacji całego procesu — obejmującej wdrożenie silnika przepływu pracy i geoprzestrzennej bazy danych PostGIS — wymagania licencyjne i korzyści oferowane przez wolne i otwarte oprogramowanie (FOSS) zachęciły nas do zmiany. W ten sposób, w miarę doskonalenia projektu QGIS (mniej błędów i więcej funkcji), mogliśmy zaspokajać nasze potrzeby za pomocą QGIS. Narzędzia powiązane z PostGIS pozwoliły zespołowi szybko koordynować zadania niezbędne do organizacji codziennych wyjazdów w teren, a także późniejsze analizy danych zebranych podczas prac terenowych, wkrótce po ich pozyskaniu i digitalizacji.

<figure>
<img src="../images/uruguay_mides2.png" class="align-center" alt="uruguay_mides2.png" />
<figcaption>QGIS w działaniu: Montevideo, stolica i najludniejsze miasto Urugwaju, z nałożoną warstwą PostGIS przedstawiającą wizyty do zrealizowania (głównie w gospodarstwach domowych zagrożonych wykluczeniem społecznym, na obrzeżach miasta)</figcaption>
</figure>

Oprócz zarządzania informacjami i prowadzenia prac terenowych stale korzystamy z typowych narzędzi geoprzestrzennych QGIS do tworzenia map tematycznych i wykonywania analiz przestrzennych. Te ostatnie dotyczą zarówno danych pozyskiwanych podczas prac terenowych, jak i informacji z innych programów ministerstwa, a często służą nawet wsparciu projektów międzyinstytucjonalnych. Dzięki [\"qgis2web\"](https://plugins.qgis.org/plugins/qgis2web/) mogliśmy tworzyć interaktywne mapy, które stały się głównym sposobem przekazywania wyników takich badań. Pozwalają one pracownikom innych programów i instytucji łatwo i skutecznie zarządzać większą ilością informacji niż za pomocą zbioru map statycznych, nawet jeśli osoby te nie są przyzwyczajone do odczytywania danych przestrzennych.
## Wnioski
QGIS stał się podstawowym oprogramowaniem Działu Geografii DINEM. Zapewnia doskonałą wydajność podczas pracy z dużymi plikami oraz współpracy z PostGIS i naszym silnikiem przepływu pracy. Pozwala nam to znakomicie zarządzać danymi geograficznymi, a także tworzyć mapy podkładowe i tematyczne o wysokiej jakości.

Jednocześnie dużą wartość mają dla nas dodatkowe funkcje dostępne dzięki wtyczkom. Należą do nich między innymi możliwość eksportowania przeglądarek map \"leaflet\", a także wczytywania zobrazowań satelitarnych o wysokiej rozdzielczości bezpośrednio do obszaru roboczego GIS za pomocą "OpenLayers" w celu ręcznej wektoryzacji informacji.

To właśnie ta różnorodność możliwości pozwoliła nam opracować konkretne, a zarazem bardzo różne rozwiązania techniczne, których programy i instytucje potrzebowały w minionych latach.Jak wspomniano w tym artykule, możemy stwierdzić, że QGIS spełnia wymagania niezbędne do wykorzystania w administracji publicznej jako desktopowe oprogramowanie GIS. Odegrał też kluczową rolę, pomagając tej instytucji uruchomić mapę internetową udostępniającą ogółowi społeczeństwa wiele informacji o kwestiach społecznych ([SIG MIDES](https://mapas.mides.gub.uy/), internetowy system GIS oparty na OpenLayers, opracowany przez dział informatyczny).
## Autorzy
Guillermo D\'Angelo - kierownik Działu Geografii (DINEM-MIDES, Urugwaj). Absolwent studiów geograficznych.

Richard Detomasi - doradca w Sekcji Analiz Przestrzennych Działu Geografii (DINEM-MIDES, Urugwaj). Doktorant nauk społecznych w zakresie badań ludnościowych. Magister współczesnych studiów latynoamerykańskich. Absolwent studiów w zakresie nauk antropologicznych.

Martín Hahn - doradca w Sekcji Analiz Przestrzennych Działu Geografii (DINEM-MIDES, Urugwaj). Bach., obecnie studiuje geografię.

Choć ten artykuł napisały trzy wymienione wyżej osoby, w opisany w nim proces zaangażowanych jest ponad sto osób, więc praca ta jest przede wszystkim ich zasługą.

Kontakt: <mapas@mides.gub.uy>

{{<content-end >}}
