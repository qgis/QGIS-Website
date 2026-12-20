---
HasBanner: false
archived: true
date: 2014-08-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/australia_snowyhydro1.jpg
title: Wykorzystanie panelu narzędzi przetwarzania do automatyzacji klasyfikacji śniegu
type: case-study

---
{{<content-start >}}
# Wykorzystanie panelu narzędzi przetwarzania do automatyzacji klasyfikacji śniegu
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 sierpnia 2014</span>
</p>

Snowy Hydro Limited (SHL) to producent energii elektrycznej na potrzeby szczytowego zapotrzebowania, z siedzibą w Górach Śnieżnych w Nowej Południowej Walii w Australii. Choć Snowy Hydro Limited posiada różnorodne instalacje wytwórcze w całym kraju, firma jest najbardziej znana z zarządzania jednym z symboli australijskiej infrastruktury — kompleksem hydroenergetycznym Snowy Mountains Hydro Electric Scheme.

Funkcjonowanie kompleksu Snowy Mountains Hydro Electric Scheme jest możliwe dzięki sezonowym opadom śniegu w regionie alpejskim Nowej Południowej Walii. Woda z wiosennych roztopów służy do wytwarzania energii elektrycznej pokrywającej szczytowe zapotrzebowanie na krajowym rynku energii. Jednocześnie jest kierowana do bardziej suchych obszarów w głębi lądu południowo-wschodniej Australii na potrzeby nawadniania i rolnictwa.

Klasyfikacja pokrywy śnieżnej w miesiącach zimowych pozwala SHL monitorować cykl zmian obszaru pokrytego śniegiem, archiwizować jego zasięgi na potrzeby dokumentacji historycznej oraz przekazywać zespołowi służb hydrograficznych statystyki pokrycia śniegiem do prognozowania ilości pozyskiwanej i magazynowanej wody.

<figure>
<img src="../images/australia_snowyhydro1.jpg" class="align-center" height="43400" alt="images/australia_snowyhydro1.jpg" />
<figcaption>Mapa 1.1 Mapa zlewni Snowy</figcaption>
</figure>

## Tło
Co roku w miesiącach zimowych (od 1 czerwca do 31 października) SHL pozyskuje jak najwięcej bezchmurnych obrazów z satelity MODIS Terra (EOS AM). Obrazy te są następnie przetwarzane algorytmem znanym jako znormalizowany różnicowy wskaźnik śniegu (NDSI), który służy do wskazywania obszarów występowania śniegu. Choć algorytm ten nie jest przypisany do jednego konkretnego czujnika, wybrano instrument MODIS ze względu na jego odpowiednią rozdzielczość przestrzenną i codzienne pokrycie obszaru projektu (Mapa 1.1 Zlewnia Snowy).
## Cel
Celem tego projektu jest automatyzacja procedury obliczania NDSI w postaci modelu w panelu narzędzi przetwarzania QGIS. Wymaganym wynikiem jest poligon wektorowy przedstawiający zasięg pokrywy śnieżnej w obrębie zlewni Snowy, wraz z atrybutami opisującymi całkowitą powierzchnię pokrytą śniegiem w kilometrach kwadratowych.
## Metoda
Sam algorytm NDSI jest dość prosty (przedstawiono go poniżej w Formule 1.1 — Znormalizowany różnicowy wskaźnik śniegu (NDSI)), a kolejne kroki wymagane do wyodrębnienia pokrywy śnieżnej w formacie wektorowym również dobrze nadają się do ujęcia w modelu w panelu narzędzi przetwarzania.

<figure>
<img src="../images/australia_snowyhydro8.png" alt="australia_snowyhydro8.png" />
<figcaption>Formuła 1.1 - Znormalizowany różnicowy wskaźnik śniegu (NDSI)</figcaption>
</figure>

Algorytm NDSI zwraca wyniki od -1 do 1, przy czym za wskazujące na śnieg uznaje się zazwyczaj wartości większe niż 0.4. Przykładowy wynik NDSI przedstawiono poniżej (Mapa 1.3 - Wynik NDSI), obok obrazu w barwach naturalnych (Mapa 1.2 - MODIS w barwach naturalnych) z 13 lipca 2014. Jak widać na tych obrazach, wynik NDSI pozwala bardzo dobrze odróżnić obszary pokryte śniegiem od innych rodzajów pokrycia terenu i chmur. Może jednak błędnie klasyfikować części dużych zbiorników wodnych jako śnieg, co wynika z właściwości absorpcyjnych wody w zakresie bliskiej podczerwieni. Ta cecha NDSI wskazuje na potrzebę uwzględnienia maski wody na pewnym etapie modelu.

<figure>
<img src="../images/australia_snowyhydro2.jpg" class="align-left" width="300" alt="australia_snowyhydro2.jpg" />
<figcaption>Mapa 1.2 - MODIS w barwach naturalnych</figcaption>
</figure>

<figure>
<img src="../images/australia_snowyhydro3.jpg" class="align-center" width="300" alt="australia_snowyhydro3.jpg" />
<figcaption>Mapa 1.3 - Wynik obliczenia NDSI</figcaption>
</figure>

<figure>
<img src="../images/australia_snowyhydro4.jpg" class="align-left" width="300" alt="australia_snowyhydro4.jpg" />
<figcaption>Mapa 1.4 - Przekodowane klasy "Śnieg" i "Brak śniegu"</figcaption>
</figure>

Wynik obliczenia NDSI powstaje dzięki bardzo prostym działaniom na kanałach z użyciem modułu GRASS \"r.mapcalculator\". Po uzyskaniu siatki NDSI należało zastosować próg NDSI równy 0.4, aby otrzymać siatkę o wartościach logicznych przedstawiającą obszary \"Śnieg\" i \"Brak śniegu\". Do uzyskania tej klasyfikacji wykorzystano inny moduł GRASS, \"r.recode\", który dał wynik pokazany powyżej na mapie 1.4 - Przekodowane klasy 'Śnieg' i 'Brak śniegu'.

Przekodowaną siatkę przekształcono następnie w wektorowy zestaw danych poligonowych i wyodrębniono obszary pokryte śniegiem (pokazane poniżej, mapa 1.5 - Wyodrębniona pokrywa śnieżna). Obszary pokryte śniegiem przycięto następnie do granic zlewni Snowy (pokazano poniżej, mapa - 1.6 Śnieg w granicach SWC), po czym za pomocą maski wyłączono duże zbiorniki wodne (pokazano poniżej, mapa 1.7 - Końcowy obszar pokryty śniegiem), a na koniec wygenerowano statystyki powierzchni obszaru pokrytego śniegiem.

<figure>
<img src="../images/australia_snowyhydro5.jpg" class="align-left" width="300" alt="australia_snowyhydro5.jpg" />
<figcaption>Mapa 1.5 - Wyodrębniona pokrywa śnieżna</figcaption>
</figure>

<figure>
<img src="../images/australia_snowyhydro6.jpg" class="align-center" width="300" alt="australia_snowyhydro6.jpg" />
<figcaption>Mapa 1.6 - Śnieg w granicach SWC</figcaption>
</figure>

<figure>
<img src="../images/australia_snowyhydro7.jpg" class="align-left" width="300" alt="australia_snowyhydro7.jpg" />
<figcaption>Mapa 1.7 - Końcowy obszar pokryty śniegiem</figcaption>
</figure>

Wynikiem działania modelu jest poligon wektorowy przedstawiający obszar pokryty śniegiem w granicach zlewni Snowy. Atrybuty poligonu obejmują powierzchnię pokrytą śniegiem oraz procentowy udział tej powierzchni w obszarze zlewni. Cały model można zobaczyć poniżej na ilustracji \"Obraz 1.1 - Znormalizowany różnicowy wskaźnik śniegu (NDSI) - model panelu algorytmów QGIS\".

<figure>
<img src="../images/australia_snowyhydro.png" class="align-center" width="600" alt="australia_snowyhydro.png" />
<figcaption>Obraz 1.1 - Znormalizowany różnicowy wskaźnik śniegu (NDSI) - model panelu algorytmów QGIS</figcaption>
</figure>

## Wyniki/Wnioski
Panel algorytmów QGIS daje duże możliwości automatyzacji przebiegu pracy, takiego jak opisana klasyfikacja śniegu. Pokazany powyżej model skutecznie automatyzuje proces klasyfikacji śniegu i dostarcza zestaw danych GIS, który można wykorzystać do wizualizacji oraz jako dane wejściowe do dalszych analiz statystycznych. Skutecznie eliminuje błędy wynikające z subiektywnych ocen użytkownika, związane z metodami stosowanymi wcześniej przez SHL, a jednocześnie zapewnia narzędzie do powtarzalnej i spójnej klasyfikacji. Niektóre wyniki sezonowe można zobaczyć tutaj.
### Autor
Andrew Jeffrey jest analitykiem GIS w Snowy Hydro Limited w Cooma w Nowej Południowej Walii w Australii. W 2004 roku ukończył studia licencjackie (Bsc) na kierunku systemy informacji przestrzennej na Uniwersytecie Charlesa Sturta w Wagga Wagga. Pracując w Snowy Hydro Limited, miał okazję zapewniać wsparcie geoprzestrzenne przy interesujących projektach, takich jak eksperyment z zasiewaniem chmur, oraz w codziennej działalności organizacji.

{{<content-end >}}
