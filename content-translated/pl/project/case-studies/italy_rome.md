---
HasBanner: false
archived: true
date: 2015-03-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/italy_igag1.png
title: Model geoprzetwarzania QGIS upraszczający analizę mikrorejonizacji sejsmicznej
  pierwszego poziomu
type: case-study

---
{{<content-start >}}
# Model geoprzetwarzania QGIS upraszczający analizę mikrorejonizacji sejsmicznej pierwszego poziomu
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 marca 2015</span>
</p>

Instytut Geologii Środowiskowej i Geoinżynierii (IGAG) Narodowej Rady Badań Naukowych (CNR) mieści się w Rzymie, w ośrodku badawczym \"Roma 1\". Powstał w 2002 roku z połączenia pięciu wcześniejszych instytutów i ośrodków badawczych, które działały w swoich dziedzinach od ponad 40 lat. IGAG zajmuje się szerokim zakresem zagadnień naukowych z dziedziny nauk o Ziemi, koncentrując się przede wszystkim na badaniu następujących zagadnień:
- Geochemia środowiska oraz remediacja zanieczyszczonych gleb i wód;
- Złoża kopalin i przeróbka kopalin, w tym oczyszczanie ścieków;
- Geoinżynieria i bezpieczeństwo wyrobisk skalnych;
- Najnowsza ewolucja geologiczna;
- Ograniczanie zagrożeń naturalnych;
- Geoarcheologia i archeometria.
- Geologia morza
- Geomatyka, analiza i rozwój GIS.

Opracowanie mikrorejonizacji sejsmicznej poziomu 1 dla obszaru Pietramontecorvino (Apulia, południowe Włochy, wzdłuż środkowo-południowej części łańcucha Apeninów) jest częścią projektu realizowanego we współpracy z Zarządem Dorzeczy Apulii (Puglia AdB) oraz Wydziałem Geologii i Geofizyki (DGG) Uniwersytetu w Bari, którego celem jest mikrorejonizacja sejsmiczna 63 gmin w rejonie Foggii. Działania te zainicjował włoski Departament Ochrony Ludności (DPC), a sfinansował Międzyministerialny Komitet Planowania Gospodarczego (CIPE nr 20/2004).
## Narzędzie geoprzetwarzania QGIS do badań mikrorejonizacji sejsmicznej pierwszego poziomu
Mikrorejonizacja sejsmiczna służy ocenie zagrożenia sejsmicznego w skali lokalnej i ma na celu identyfikację obszarów o jednorodnym zachowaniu sejsmicznym. Pierwszy poziom mikrorejonizacji sejsmicznej ma na celu określenie właściwości litologicznych i geometrii jednostek geologicznych, które charakteryzują te obszary (mikrostrefy).

Obserwacja szkód spowodowanych trzęsieniem ziemi często wykazuje zróżnicowanie w skali lokalnej, wynikające nie tylko ze struktur geologicznych, ale także z różnej jakości i rodzaju konstrukcji budowlanych, co przekłada się na zróżnicowane zagrożenie sejsmiczne.

Mikrorejonizacja sejsmiczna służy ocenie lokalnego zagrożenia sejsmicznego poprzez identyfikację obszarów o jednorodnym zachowaniu sejsmicznym.

Wytyczne i kryteria mikrorejonizacji sejsmicznej z 2008 roku (<http://www.protezionecivile.gov.it/jcms/it/view_pub.wp?contentId=PUB1137>) określają standardy badań z zakresu mikrorejonizacji sejsmicznej na terytorium Włoch; wyróżniają trzy poziomy o rosnącym stopniu szczegółowości (od 1 do 3).

Pierwszy poziom mikrorejonizacji sejsmicznej polega na opracowaniu trzech map tematycznych:
1. Mapa badań przedstawiająca badania na potrzeby mikrorejonizacji sejsmicznej;
2. Mapa geologiczno-litologiczna, opracowana na podstawie wielkoskalowych map geologicznych i geomorfologicznych z uwzględnieniem istniejących danych litologicznych, stratygraficznych i geotechnicznych związanych z badaniami;
3. Mapa mikrorejonizacji sejsmicznej poziomu 1 (główny produkt mikrorejonizacji poziomu 1), wyróżniająca mikrostrefy należące do trzech kategorii lokalnych zagrożeń:
   - Strefy stabilne;
   - Strefy stabilne podatne na wzmocnienie drgań gruntu;
   - Strefy niestabilne.

Celem tej pracy jest wniesienie wkładu w opracowanie metodyki przetwarzania danych topograficznych, geologicznych, geofizycznych i geotechnicznych na potrzeby sporządzania mapy mikrorejonizacji sejsmicznej poziomu 1, z wykorzystaniem narzędzi otwartego oprogramowania.

Graficzny projektant modeli, zintegrowany z najnowszą wersją QGIS (2.8.1 w chwili pisania tego tekstu), posłużył do stworzenia prostego modelu geoprzetwarzania. Narzędzie to pozwala zautomatyzować jedną z analiz powszechnie wykonywanych przy tworzeniu map mikrozonacji sejsmicznej poziomu 1, w szczególności w celu identyfikacji stref niestabilnych jako obiektów poligonowych.

Model wykorzystuje różne otwarte oprogramowanie i biblioteki (GRASS, GDAL, QGIS), co pokazuje przydatność QGIS jako uproszczonego i ujednoliconego interfejsu dla różnorodnych narzędzi GFOSS (wolnego i otwartego oprogramowania geoprzestrzennego) (rys. 1).

<figure>
<img src="../images/italy_igag1.png" class="align-right" alt="italy_igag1.png" />
<figcaption>(Rys. 1) Zrzut ekranu modelu geoprzetwarzania.</figcaption>
</figure>

Model przyjmuje na wejściu (rys. 2):
- Plik Shapefile z warstwicami, zawierający pole z wartościami wysokości;
- Nazwę pola zawierającego wartości wysokości;
- Żądaną rozdzielczość rastrów NMT i nachylenia w metrach (domyślnie 10);
- Poligonowy plik Shapefile, z którego zostaną wyodrębnione obiekty przecinające obszary o nachyleniu większym niż 15 stopni;
- Nazwę wynikowej warstwy poligonowej.

<figure>
<img src="../images/italy_igag2.png" class="align-right" alt="italy_igag2.png" />
<figcaption>(Rys. 2) Formularz danych wejściowych modelu (po lewej) i dziennik wykonania (po prawej).</figcaption>
</figure>

Po uruchomieniu model wykonuje następujące operacje:
- Narzędzie GRASS v.to.rast.attribute przekształca warstwice w raster, przyjmując na wejściu plik Shapefile z warstwicami, nazwę pola z oraz rozdzielczość rastra;
- Narzędzie GRASS r.surf.contour generuje model wysokościowy, przyjmując jako dane wejściowe tymczasowy wynik rasteryzacji z poprzedniego kroku oraz rozdzielczość rastra;
- Narzędzie GDAL "gdaldem" oblicza na podstawie modelu wysokościowego nachylenie wyrażone w stopniach;
- Narzędzie GRASS r.mapcalculator służy do generowania 1-bitowego rastra wskazującego obszary o nachyleniu większym niż 15 stopni (wartość ta jest określona w wytycznych dotyczących mikrozonacji, więc jest stała) za pomocą wyrażenia:

if(A\>15,1,null())

gdzie A to tymczasowy raster nachylenia wygenerowany przez gdaldem;
- Narzędzie GDAL "gdal_polygonize" przekształca 1-bitowy raster w poligony;
- Narzędzie QGIS "Przecięcie" służy do nakładania obszarów o nachyleniu większym niż 15 stopni na wybraną warstwę przecięcia.

Wynikiem jest warstwa poligonowa z obszarami podatnymi na utratę stateczności z powodu nachylenia większego niż 15 stopni, automatycznie wyodrębnionymi z mapy tematycznej, takiej jak poligonowa warstwa osuwisk (rys. 3) lub mapa litologiczna.

<figure>
<img src="../images/italy_igag3.png" class="align-right" alt="italy_igag3.png" />
<figcaption>(Rys. 3) Wynik działania modelu (na czerwono) przedstawia obszary o bardzo niskiej stateczności wyodrębnione z warstwy osuwisk (na pomarańczowo).</figcaption>
</figure>

## Wnioski
Praca ta wyraźnie pokazuje, że otwarte narzędzia GIS, takie jak QGIS, GRASS czy GDAL/OGR, można z powodzeniem wykorzystywać do analiz przestrzennych i przetwarzania danych na potrzeby badań mikrozonacji sejsmicznej pierwszego poziomu. W tym przykładzie QGIS posłużył jako uproszczony i ujednolicony interfejs dla różnych wysokiej jakości narzędzi GFOSS; graficzny Projektant modeli pozwala intuicyjnie tworzyć modele geoprzetwarzania, które można łatwo udostępniać jako przenośne, wieloplatformowe narzędzia niewymagające drogich licencji na oprogramowanie. Narzędzie wykorzystuje możliwości modelowania w QGIS do graficznego łączenia różnych algorytmów oraz definiowania parametrów wejściowych i wyjściowych, pozostawiając oprogramowaniu zarządzanie pośrednimi danymi wynikowymi. Korzystanie z algorytmów GRASS nie wymaga definiowania ani używania bazy danych i zestawu map GRASS, co znacznie upraszcza projektowanie modelu. Dalszy rozwój obejmuje utworzenie pakietu narzędzi i modeli opartych na otwartym oprogramowaniu, które będzie można wykorzystać do uproszczenia i przyspieszenia analiz przestrzennych niezbędnych w badaniach mikrozonacji sejsmicznej.
## Odniesienia
- G. Baldassarre; Gallicchio, S.; Giannandrea, P. & Tropeano, M.: \"Relazione Finale Geolitologica per la microzonazione sismica di livello 1dei Comuni della Provincia di Foggia Dipartimento di Geologia e Geofisica dell\'Università di Bari, 2011\"
- Cavinato,G.P.; Cavuoto, G.; Coltella, M.; Cosentino, G.; Paolucci, E.; Peronace, E. & Simionato, M.: \"Studium wykonalności monitorowania i zabezpieczania obszarów miejskich zagrożonych utratą stateczności statycznej i uszkodzeniami konstrukcji w gminie i prowincji Foggia -CIPE 20/2004 Krajowa Rada Badań Naukowych - Instytut Geologii Środowiskowej i Geoinżynierii, 2013, 526\"
- Materiały do aktualizacji \"Wytycznych i kryteriów mikrorejonizacji sejsmicznej \" 2008. Ingegneria sismica, Pàtron Editore Bologna, 2011 (<http://www.protezionecivile.gov.it/jcms/it/view_pub.wp?contentId=PUB28083>)
- Grupa robocza MS, 2008. Wytyczne i kryteria mikrorejonizacji sejsmicznej. Konferencja Regionów i Prowincji Autonomicznych - Departament Ochrony Ludności, Rzym, 3 tomy i DVD, Prezydium Rady Ministrów, Departament Ochrony Ludności, 2008, 424. (<http://www.protezionecivile.gov.it/jcms/it/view_pub.wp?contentId=PUB1137>)

## Autorzy
Artykuł przekazali w marcu 2015 roku Giuseppe Cosentino i Francesco Pennica (www.igag.cnr.it).

<figure>
<img src="../images/guiseppe_cosentino.png" class="align-left" height="200" alt="guiseppe_cosentino.png" />
<figcaption>Giuseppe Cosentino</figcaption>
</figure>

Giuseppe Cosentino \<<g.cosentino@igag.cnr.it>\> jest geologiem i technologiem specjalizującym się w systemach informacji geograficznej służących do zarządzania zagrożeniami geologicznymi i inżynierskimi. Obecnie zajmuje się mikrorejonizacją sejsmiczną i charakterystyką środowiskową gruntów na terenach zanieczyszczonych. Obszary zainteresowań: zagrożenia geologiczne i środowiskowe, kartografia, geologia strukturalna, wiercenia rozpoznawcze.

<figure>
<img src="../images/francesco_pennica.png" class="align-left" height="200" alt="francesco_pennica.png" />
<figcaption>Francesco Pennica</figcaption>
</figure>

Francesco Pennica zajmuje się tworzeniem oprogramowania GIS i WebGIS oraz zarządzaniem danymi: GeoServer, MapServer, ArcGIS Server, GeoNetwork, usługi WebGIS oparte na standardach OGC, języki i frameworki Java, HTML, CSS, Javascript, Python, PHP, tworzenie interfejsów użytkownika WebGIS z wykorzystaniem OpenLayers, ExtJS, GeoExt, JQuery, GWT, Ext-GWT, Google Maps API SQL, zarządzanie geobazami danych, PostgreSQL, PostGIS, analizy i tworzenie skryptów w oprogramowaniu GIS na komputery osobiste (ArcGIS, GRASS, narzędzia GFOSS), konfiguracja oprogramowania i zarządzanie nim na serwerach i komputerach osobistych z systemami Linux i Windows.

{{<content-end >}}
