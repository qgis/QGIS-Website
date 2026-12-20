---
draft: 'true'

---
# The Research Institute for Geo-hydrological Protection of Turin \-\-- Aerial photo archive management
Instytut Badawczy Ochrony Geohydrologicznej w Turynie (IRPI), należący do włoskiej Krajowej Rady Badań Naukowych (CNR), rozpoczął działalność w 1970 roku. Kompetencje zgromadzone od chwili jego powstania obejmują różne dziedziny badawcze, np. badanie cech geologicznych i hydrogeologicznych alpejsko-padańskiego systemu rzecznego (północne Włochy) czy monitorowanie i przewidywanie klęsk żywiołowych oraz zapobieganie im. Zadania te realizuje się z zastosowaniem podejścia interdyscyplinarnego, obejmującego nauki o Ziemi, inżynierię i geomatykę.

Aby prowadzić wszechstronne badania i studia, oprócz pomiarów terenowych, modelowania i analizy zapisów historycznych wykorzystuje się zdjęcia lotnicze. Ich zastosowania są różnorodne: od "prostych" analiz wizualnych po złożone przetwarzanie, takie jak opracowanie stereofotogrametryczne czy segmentacja obrazu.

The institute, for the explained purposes, keeps in its archive about 170000, recent and historical, photograms \-\-- the oldest one dating back to 1920s (Figure 1) \-\-- covering, in different years, the Po basin or part of it. Some photograms cover other basins in northern Italy. In addition the archives keeps flight plans of the described photograms (Figure 1).

![1929 photogram (left) and 1954 flight plan (right).](./images/italy_turin1.jpg){.align-left}
## Zarządzanie archiwum
Aby poradzić sobie z taką ilością danych, zastosowano podejście oparte na GIS. Najpierw każdy plan nalotu, przedstawiający zasięgi fotogramów, zeskanowano, nadano mu georeferencję i zwektoryzowano do formatu Shapefile. Następnie zeskanowano fotogramy w rozdzielczości 600 DpI, a plikom nadano nazwy zgodnie z kodem obejmującym arkusz mapy, rok pozyskania, numer szeregu, numer seryjny fotogramu oraz kod własności (IRPI lub podmiotu zewnętrznego).

Każdemu zasięgowi fotogramu na zwektoryzowanym planie nalotu przypisano w atrybutach opisane wcześniej kody, aby za pomocą wtyczki eVis (Horning i in., 2009) powiązać plik Shapefile z zeskanowanymi fotogramami i zapewnić przyjazny dla użytkownika interfejs do ich wyszukiwania i przeglądania (rysunek 2). Dane składające się na kod fotogramu zapisano w polach tabeli atrybutów, a następnie za pomocą kalkulatora pól utworzono pole "Link", przechowujące ścieżki do plików fotogramów.

![Photogram display (eVis Plugin)](./images/italy_turin2.jpg){.align-left}

Ponadto, ze względu na ilość danych, które można przeszukiwać, opracowano interfejs wyszukiwania geograficznego. Dzięki możliwościom graficznego projektanta modeli (we wtyczce Processing, dawniej SEXTANTE) opracowane narzędzie pozwala użytkownikowi, za pomocą różnych masek wyboru i pól wejściowych, wybrać jedną z trzech warstw (granice administracyjne, arkusze map i rzeki), znaleźć obiekt za pomocą zapytania do jego tabeli, a następnie użyć go w zapytaniu przestrzennym do zwektoryzowanego planu nalotu, aby zaznaczyć zasięgi fotogramów przecinające się z wybranym obiektem (rysunek 3). Dzięki tej procedurze można następnie wskazać wybrane fotogramy i łatwo wyświetlić je za pomocą opisanego wcześniej narzędzia lub wyodrębnić pliki fotogramów do dalszego przetwarzania na podstawie ich nazw i ścieżek.

![Graphic modeler scheme used in the selection tool (in background: purple polygons-map sheets; labeled orange polygons-photogram footprints; brown polygons-municipalities administrative borders)](./images/italy_turin3.jpg){.align-left}

Zbiór fotogramów budzi duże zainteresowanie zarówno w środowisku naukowym (np. Godone i in., 2014), jak i wśród praktyków (rysunek 4). Obecnie dzięki opisanym procedurom i narzędziom zbiór jest w pełni dostępny, a od 2009 roku fotogramy wykorzystano w kilku projektach, zarówno wewnętrznych, jak i zewnętrznych wobec instytutu. Funkcje i wtyczki QGIS pozwoliły opracować narzędzia i procedury służące optymalizacji archiwum fotogramów, zarówno pod względem wdrażania zarządzania nim, jak i jego wykorzystania.

![Pie chart showing different area of interest employing photograms in year 2013](./images/italy_turin4.jpg){.align-left}
## Odniesienia
- Godone D., Garbarino M., Sibona E., Garnero G., Godone F. (2014) "Postępująca fragmentacja tradycyjnego krajobrazu śródziemnomorskiego przez plantacje leszczyny: wpływ WPR w czasie w regionie Langhe (północno-zachodnie Włochy)", Land use policy, ISSN: 0264-8377
- Horning N., Koy K., Ersts P. (2009) "eVis (v1.1.0) Podręcznik użytkownika. Amerykańskie Muzeum Historii Naturalnej, Centrum Różnorodności Biologicznej i Ochrony Przyrody" Dostępny pod adresem <http://biodiversityinformatics.amnh.org/>

## Linki
- Strona internetowa archiwum zdjęć lotniczych: <http://www.irpi.to.cnr.it/index_en.php?page=aerofototeca_en>

## Autorzy
![Danilo Godone](./images/italy_turinaut1.jpg){.align-left height="120px"}

Danilo Godone is a Postdoc grant holder, at Turin University, studying geomatic contribution in landslide, glacier and, more generally, natural disasters monitoring. He is a member of NATRISK \-\-- Research Centre on Natural Risks in Mountain and Hilly Environments, in the same University. He acts as a freelance consultant in the same topics, too.

![Franco Godone](./images/italy_turinaut2.jpg){.align-left width="120px"}

Franco Godone od 1972 roku pracuje jako technik specjalista w Instytucie Badawczym Ochrony Geohydrologicznej w Turynie (IRPI-CNR). Zajmuje się pomiarami topograficznymi i aerofotogrametrycznymi oraz analizą danych na obszarach alpejskich.
