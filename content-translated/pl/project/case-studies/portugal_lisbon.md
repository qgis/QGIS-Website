---
HasBanner: false
archived: true
date: 2012-01-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/portugal_lisbon1.jpg
title: Wykorzystanie QGIS do mapowania gorących punktów różnorodności biologicznej
  i usług ekosystemowych (HABEaS)
type: case-study

---
{{<content-start >}}
# Wykorzystanie QGIS do mapowania gorących punktów różnorodności biologicznej i usług ekosystemowych (HABEaS)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 stycznia 2012</span>
</p>

HABEaS —— gorące punkty różnorodności biologicznej i usług ekosystemowych to internetowy system informacji geograficznej (WebGIS) stworzony przez [Centrum Ekologii Stosowanej](http://www.isa.utl.pt/ceabn/content/2/123/homepage) ([Instituto Superior de Agronomia](http://www.isa.utl.pt/home/), Uniwersytet Techniczny w Lizbonie), Światowy Fundusz na rzecz Przyrody (WWF) i firmę Faunalia.

Głównym celem tej platformy jest zapewnienie swobodnego dostępu do szerokiego zakresu danych o różnorodności biologicznej i usługach ekosystemowych basenu Morza Śródziemnego, które były rozproszone w wielu podmiotach publicznych i prywatnych. Obecnie HABEaS WebGIS obejmuje południe Portugalii, ale do końca 2012/na początku 2013 roku zostanie rozszerzony na północ Portugalii, a także na kanton Tuzla w Bośni i Hercegowinie. W dłuższej perspektywie chcemy rozszerzyć zasięg tego narzędzia na cały basen Morza Śródziemnego.

![](../images/portugal_lisbon1.jpg)

Ponieważ głównym celem tego narzędzia jest promowanie swobodnego i łatwego dostępu do informacji o różnorodności biologicznej i usługach ekosystemowych, zdecydowaliśmy się korzystać wyłącznie z wolnego i otwartego oprogramowania, którego może używać każda osoba lub podmiot niezależnie od lokalizacji czy ograniczeń finansowych. Strona internetowa udostępniająca HABEaS WebGIS działa na serwerze z systemem Debian Linux i została zbudowana przy użyciu systemu zarządzania treścią Drupal. Do przechowywania danych wykorzystaliśmy PostgreSQL/PostGIS, a do przetwarzania i analizy danych GIS uzyskanych od kilku podmiotów — QGIS. Korzystaliśmy zarówno z wbudowanych narzędzi QGIS, jak i z narzędzi GRASS GIS oraz SAGA GIS za pośrednictwem wtyczki GRASS i zestawu narzędzi SEXTANTE.

![](../images/portugal_lisbon2.jpg)

Informacje geograficzne zawarte w HABEaS zostały również wykorzystane przez WWF do wsparcia identyfikacji lasów o szczególnych walorach przyrodniczych (HCVF) na południu Portugalii. Jest to obowiązkowy etap dla właścicieli gruntów, którzy chcą uzyskać dla swoich lasów certyfikat Forest Stewardship Council (FSC).

![](../images/portugal_lisbon3.jpg)

Aby określić, jakie walory przyrodnicze występują na terenie każdej nieruchomości, użyliśmy Projektanta modeli SEXTANTE do utworzenia skryptu, który wyznacza przecięcie wszystkich warstw HABEaS z granicami nieruchomości. Za pomocą tego samego narzędzia udało nam się również utworzyć skrypt, który automatycznie oblicza ilość węgla obecnie zmagazynowanego na terenie każdej nieruchomości.

![](../images/portugal_lisbon4.jpg)
## Wnioski
QGIS jest łatwy w obsłudze i oferuje bardzo duże możliwości geoprzetwarzania. Integracja narzędzi GRASS GIS i SAGA GIS za pośrednictwem zestawu narzędzi SEXTANTE pozwoliła nam wykonać szereg złożonych analiz przestrzennych i połączyć je w ciągi operacji za pomocą Projektanta modeli SEXTANTE. Bardzo łatwe było również tworzenie wysokiej jakości map w nowym kompozytorze wydruków oraz eksportowanie ich do formatu SVG w celu dalszej edycji w programie Inkscape — rozbudowanym, otwartym edytorze grafiki wektorowej.

Ogólnie nasze doświadczenia z QGIS są bardzo pozytywne: oprogramowanie działa płynnie, a społeczność jest bardzo aktywna i chętna do pomocy. Błędy są zwykle usuwane wkrótce po zgłoszeniu ich przez użytkowników, a programiści QGIS zawsze chętnie słuchają potrzeb i sugestii „użytkowników końcowych”.
## Autor
<figure>
<img src="../images/portugal_lisbonaut.jpg" class="align-left" height="200" alt="portugal_lisbonaut.jpg" />
<figcaption>Filipe Dias</figcaption>
</figure>

Filipe Dias jest doktorantem w Centrum Ekologii Stosowanej (Instituto Superior de Agronomia, Uniwersytet Techniczny w Lizbonie) oraz konsultantem programu śródziemnomorskiego organizacji World Wide Fund for Nature (WWF).

{{<content-end >}}
