---
HasBanner: false
archived: true
date: 2013-03-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/india_assam1.png
title: QGIS w monitorowaniu tygrysów (z wykorzystaniem fotopułapek w rezerwacie tygrysów
  Nameri, Asam, Indie, dystrykt Sonitpur)
type: case-study

---
{{<content-start >}}
# QGIS w monitorowaniu tygrysów (z wykorzystaniem fotopułapek w rezerwacie tygrysów Nameri, Asam, Indie, dystrykt Sonitpur)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 marca 2013</span>
</p>

Rezerwat tygrysów Nameri (NTR) jest jednym z 3 rezerwatów tygrysów w Asamie i leży w północnej części dystryktu Sonitpur w Asamie, u podnóża Himalajów Wschodnich. NTR zajmuje obszar 344 km kw. i wyróżnia się bogactwem flory i fauny. Centralną część rezerwatu, którą stanowi „Park Narodowy Nameri”, ograniczają rzeka Jia-Bhoreli na zachodzie i rzeka Bor-Dikorai na wschodzie. Na północ od Nameri leży rezerwat tygrysów Pakke w stanie Arunachal Pradesh.

![](../images/india_assam1.png)

Na tym obszarze do najważniejszych gatunków z punktu widzenia ochrony przyrody należą tygrys bengalski, słoń indyjski, gaur indyjski, lampart plamisty, pantera mglista, cyjon rudy, sambar jednobarwny, mundżak, aksis bengalski, dzik i kilka innych gatunków. Różnorodność ptaków w NTR również robi spore wrażenie — dotychczas stwierdzono tu ponad 370 gatunków ptaków. Rezerwatem zarządza Departament Leśnictwa Asamu, podlegający rządowi Asamu.
## Zastosowanie QGIS do planowania badań z użyciem fotopułapek
Od 2011 roku indyjski Krajowy Urząd Ochrony Tygrysów (NTCA) wprowadził obowiązek monitorowania tygrysów za pomocą fotopułapek we wszystkich rezerwatach tygrysów w kraju. Zgodnie z tą nową metodyką na każde 100 km kw. rezerwatu tygrysów zostanie zainstalowanych 25 par kamer, a okres zbierania danych wynosi 40-60 dni. Ta nowa metodyka monitorowania tygrysów opiera się w dużej mierze na GIS.

<figure>
<img src="../images/india_assam2.png" class="align-right" alt="india_assam2.png" />
<figcaption>Zdjęcie samca tygrysa zarejestrowane przez jedną z fotopułapek</figcaption>
</figure>

W latach 2012-13 wdrożyliśmy tę nową metodykę monitorowania tygrysów w NTR, korzystając z QGIS. Na początek zwektoryzowaliśmy granicę NTR w QGIS i zapisaliśmy ją jako poligon. Ten poligon graniczny wyeksportowaliśmy do odbiornika GPS, aby służył do nawigacji podczas badań terenowych. Przeprowadziliśmy w NTR szeroko zakrojone poszukiwania śladów obecności tygrysów, takich jak odciski łap, zadrapania i odchody. Rejestrowaliśmy współrzędne GPS śladów tygrysów oraz miejsc odpowiednich do ustawienia fotopułapek. Po zakończeniu badań przenieśliśmy dane do QGIS za pomocą narzędzi GPS w celu dalszego przetwarzania i ostatecznego ustalenia lokalizacji fotopułapek. Przygotowaliśmy plik Shapefile zawierający ślady tygrysów i potencjalne lokalizacje fotopułapek.

<figure>
<img src="../images/india_assam3.png" alt="india_assam3.png" />
<figcaption>Rozmieszczenie fotopułapek w poszczególnych blokach i przypisanie ich do różnych obozów leśnych za pomocą poligonów Woronoja &amp; odległości do hubów.</figcaption>
</figure>

Następnie przygotowaliśmy warstwę siatki o oczkach o powierzchni 4 km kw., korzystając z wtyczki mmqgis. Plik Shapefile zawierający wyniki poszukiwań śladów nałożyliśmy na siatkę 4 kw., aby zobrazować rozmieszczenie fotopułapek w NTR. Opcja macierzy odległości w narzędziach analizy wektorowej okazała się bardzo przydatna do określania odległości między kamerami. Usunęliśmy lokalizacje kamer oddalone od siebie o mniej niż 1.8 km, aby spełnić wymogi metodyki monitorowania. Ze względu na brak wystarczającej liczby kamer do jednoczesnego monitorowania całego rezerwatu postanowiliśmy podzielić jego obszar na 2 bloki po 100 km kw. każdy. Granice tych bloków zwektoryzowaliśmy i zapisaliśmy w osobnych plikach Shapefile dla każdego z nich. Za pomocą wtyczki RGB composition utworzyliśmy kompozycję barwną rezerwatu w barwach umownych i nałożyliśmy na nią plik Shapefile z wynikami poszukiwań śladów, aby ocenić typy siedlisk wykorzystywanych przez tygrysy. W okresie badań personel terenowy musi intensywnie kontrolować fotopułapki. Aby zapewnić sprawny przebieg monitorowania, do planowania potrzeb logistycznych wykorzystaliśmy funkcję tworzenia poligonów Woronoja z narzędzi geometrii oraz funkcję odległości do hubów z wtyczki mmqgis. Współrzędne geograficzne fotopułapek są wymagane do szacowania zagęszczenia tygrysów i modelowania zajęcia siedlisk przez inne gatunki. Te dane o współrzędnych łatwo wygenerowaliśmy z plików Shapefile z lokalizacjami fotopułapek za pomocą funkcji „Eksportuj/ dodaj kolumny geometrii” w wektorowych narzędziach geometrii.

<figure>
<img src="../images/india_assam4.png" class="align-right" alt="india_assam4.png" />
<figcaption>Pola siatki badawczej, w których stwierdzono obecność tygrysów</figcaption>
</figure>

## Wnioski
Po raz pierwszy w historii tego niewielkiego rezerwatu tygrysów w północno-wschodnich Indiach udało się monitorować tygrysy za pomocą fotopułapek, głównie dzięki QGIS. Wyniki tego monitoringu wskazują na obecność 8-15 tygrysów na tym obszarze. Oprócz tygrysów na zdjęciach udokumentowano również kilka gatunków trudnych do zaobserwowania. Poza monitorowaniem tygrysów używamy QGIS także do planowania prac związanych z zarządzaniem siedliskami, aktualizowania harmonogramów patroli i projektowania map dla odwiedzających. Przyjazny interfejs, bogate funkcje, szczegółowa dokumentacja, wsparcie online oraz filozofia wolnego i otwartego oprogramowania to niektóre z cech QGIS, które skłoniły nas do wybrania go zamiast innych, własnościowych programów. Wierzymy, że QGIS ma duży potencjał wspierania osób i instytucji zajmujących się ochroną zagrożonych dzikich zwierząt w krajach rozwijających się, oferując technologię GIS niewielkim kosztem lub bezpłatnie.
## Autor
<figure>
<img src="../images/india_assamaut.png" class="align-left" height="200" alt="india_assamaut.png" />
<figcaption>Rajendra Garawad</figcaption>
</figure>

Autorem artykułu, nadesłanego w marcu 2013 roku, jest Rajendra G. Garawad. Pełni on funkcję dyrektora terenowego rezerwatu tygrysów Nameri w stanie Asam w Indiach. Uzyskał tytuły magistra w dziedzinach leśnictwa oraz ochrony przyrody i gospodarowania gruntami.

{{<content-end >}}
