---
HasBanner: false
archived: true
date: 2013-01-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/italy_turin1.jpg
title: Instytut Badawczy Ochrony Geohydrologicznej w Turynie —— Zarządzanie archiwum
  zdjęć lotniczych
type: case-study

---
{{<content-start >}}
# Instytut Badawczy Ochrony Geohydrologicznej w Turynie —— Zarządzanie archiwum zdjęć lotniczych
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 stycznia 2013</span>
</p>

Instytut Badawczy Ochrony Geohydrologicznej w Turynie (IRPI), należący do włoskiej Krajowej Rady Badań Naukowych (CNR), rozpoczął działalność w 1970 roku. Kompetencje zgromadzone od chwili jego powstania obejmują różne dziedziny badawcze, np. badanie cech geologicznych i hydrogeologicznych alpejsko-padańskiego systemu rzecznego (północne Włochy) czy monitorowanie i przewidywanie klęsk żywiołowych oraz zapobieganie im. Zadania te realizuje się z zastosowaniem podejścia interdyscyplinarnego, obejmującego nauki o Ziemi, inżynierię i geomatykę.

Aby prowadzić wszechstronne badania i studia, oprócz pomiarów terenowych, modelowania i analizy zapisów historycznych wykorzystuje się zdjęcia lotnicze. Ich zastosowania są różnorodne: od "prostych" analiz wizualnych po złożone przetwarzanie, takie jak opracowanie stereofotogrametryczne czy segmentacja obrazu.

Do opisanych celów instytut przechowuje w swoim archiwum około 170000 współczesnych i historycznych fotogramów —— najstarszy pochodzi z lat 20. XX wieku (rysunek 1) —— obejmujących w różnych latach dorzecze Padu lub jego część. Niektóre fotogramy obejmują inne dorzecza w północnych Włoszech. Ponadto w archiwum przechowywane są plany nalotów, podczas których wykonano opisane fotogramy (rysunek 1).

<figure>
<img src="../images/italy_turin1.jpg" class="align-left" alt="italy_turin1.jpg" />
<figcaption>Fotogram z 1929 roku (po lewej) i plan nalotu z 1954 roku (po prawej).</figcaption>
</figure>

## Zarządzanie archiwum
Aby poradzić sobie z taką ilością danych, zastosowano podejście oparte na GIS. Najpierw każdy plan nalotu, przedstawiający zasięgi fotogramów, zeskanowano, nadano mu georeferencję i zwektoryzowano do formatu Shapefile. Następnie zeskanowano fotogramy w rozdzielczości 600 DpI, a plikom nadano nazwy zgodnie z kodem obejmującym arkusz mapy, rok pozyskania, numer szeregu, numer seryjny fotogramu oraz kod własności (IRPI lub podmiotu zewnętrznego).

Każdemu zasięgowi fotogramu na zwektoryzowanym planie nalotu przypisano w atrybutach opisane wcześniej kody, aby za pomocą wtyczki eVis (Horning i in., 2009) powiązać plik Shapefile z zeskanowanymi fotogramami i zapewnić przyjazny dla użytkownika interfejs do ich wyszukiwania i przeglądania (rysunek 2). Dane składające się na kod fotogramu zapisano w polach tabeli atrybutów, a następnie za pomocą kalkulatora pól utworzono pole "Link", przechowujące ścieżki do plików fotogramów.

<figure>
<img src="../images/italy_turin2.jpg" class="align-left" alt="italy_turin2.jpg" />
<figcaption>Wyświetlanie fotogramu (wtyczka eVis)</figcaption>
</figure>

Ponadto, ze względu na ilość danych, które można przeszukiwać, opracowano interfejs wyszukiwania geograficznego. Dzięki możliwościom graficznego projektanta modeli (we wtyczce Processing, dawniej SEXTANTE) opracowane narzędzie pozwala użytkownikowi, za pomocą różnych masek wyboru i pól wejściowych, wybrać jedną z trzech warstw (granice administracyjne, arkusze map i rzeki), znaleźć obiekt za pomocą zapytania do jego tabeli, a następnie użyć go w zapytaniu przestrzennym do zwektoryzowanego planu nalotu, aby zaznaczyć zasięgi fotogramów przecinające się z wybranym obiektem (rysunek 3). Dzięki tej procedurze można następnie wskazać wybrane fotogramy i łatwo wyświetlić je za pomocą opisanego wcześniej narzędzia lub wyodrębnić pliki fotogramów do dalszego przetwarzania na podstawie ich nazw i ścieżek.

<figure>
<img src="../images/italy_turin3.jpg" class="align-left" alt="italy_turin3.jpg" />
<figcaption>Schemat graficznego projektanta modeli użyty w narzędziu zaznaczania (w tle: fioletowe poligony-arkusze map; pomarańczowe poligony z etykietami-zasięgi fotogramów; brązowe poligony-granice administracyjne gmin)</figcaption>
</figure>

Zbiór fotogramów budzi duże zainteresowanie zarówno w środowisku naukowym (np. Godone i in., 2014), jak i wśród praktyków (rysunek 4). Obecnie dzięki opisanym procedurom i narzędziom zbiór jest w pełni dostępny, a od 2009 roku fotogramy wykorzystano w kilku projektach, zarówno wewnętrznych, jak i zewnętrznych wobec instytutu. Funkcje i wtyczki QGIS pozwoliły opracować narzędzia i procedury służące optymalizacji archiwum fotogramów, zarówno pod względem wdrażania zarządzania nim, jak i jego wykorzystania.

<figure>
<img src="../images/italy_turin4.jpg" class="align-left" alt="italy_turin4.jpg" />
<figcaption>Wykres kołowy przedstawiający różne dziedziny, w których wykorzystywano fotogramy w 2013 roku</figcaption>
</figure>

## Odniesienia
- Godone D., Garbarino M., Sibona E., Garnero G., Godone F. (2014) "Postępująca fragmentacja tradycyjnego krajobrazu śródziemnomorskiego przez plantacje leszczyny: wpływ WPR w czasie w regionie Langhe (północno-zachodnie Włochy)", Land use policy, ISSN: 0264-8377
- Horning N., Koy K., Ersts P. (2009) "eVis (v1.1.0) Podręcznik użytkownika. Amerykańskie Muzeum Historii Naturalnej, Centrum Różnorodności Biologicznej i Ochrony Przyrody" Dostępny pod adresem <http://biodiversityinformatics.amnh.org/>

## Linki
- Strona internetowa archiwum zdjęć lotniczych: <http://www.irpi.to.cnr.it/index_en.php?page=aerofototeca_en>

## Autorzy
<figure>
<img src="../images/italy_turinaut1.jpg" class="align-left" height="120" alt="italy_turinaut1.jpg" />
<figcaption>Danilo Godone</figcaption>
</figure>

Danilo Godone jest stypendystą podoktorskim na Uniwersytecie Turyńskim i bada zastosowanie geomatyki w monitorowaniu osuwisk, lodowców i, szerzej, klęsk żywiołowych. Jest członkiem NATRISK —— Centrum Badań nad Zagrożeniami Naturalnymi na Obszarach Górskich i Pagórkowatych na tej samej uczelni. W tych dziedzinach działa również jako niezależny konsultant.

<figure>
<img src="../images/italy_turinaut2.jpg" class="align-left" width="120" alt="italy_turinaut2.jpg" />
<figcaption>Franco Godone</figcaption>
</figure>

Franco Godone od 1972 roku pracuje jako technik specjalista w Instytucie Badawczym Ochrony Geohydrologicznej w Turynie (IRPI-CNR). Zajmuje się pomiarami topograficznymi i aerofotogrametrycznymi oraz analizą danych na obszarach alpejskich.

{{<content-end >}}
