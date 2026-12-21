---
author: Edward Crowther
categories:
- Studia przypadków
date: '2015-04-01'
description: Duńska Grupa Rozminowywania (DDG), wyspecjalizowana jednostka Duńskiej
  Rady ds. Uchodźców zajmująca się działaniami przeciwminowymi, działa w Afganistanie
  od 1999 roku, prowadząc rozminowywanie humanitarne, unieszkodliwianie niewybuchów
  (UXO) oraz edukację o zagrożeniach minowych.
draft: 'true'
heroImage: ''
tags:
- pomoc-humanitarna
- afganistan
- studium-przypadku
- przykłady-zastosowań
thumbnail: afghanistan3.jpg
title: Danish Demining Group wykorzystuje QGIS w Afganistanie
type: showcase/case-studies

---
{{<content-start classes="notification is-light" >}}

Danish Demining Group (DDG), wyspecjalizowana jednostka Duńskiej Rady ds. Uchodźców zajmująca się działaniami przeciwminowymi, pracuje w Afganistanie od 1999 roku, prowadząc rozminowywanie humanitarne, unieszkodliwianie niewybuchów (UXO) oraz edukację na temat zagrożenia minami. DDG w Afganistanie prowadzi humanitarne działania przeciwminowe, aby ratować życie, wzmacniać poczucie bezpieczeństwa poprzez edukację o zagrożeniach i pomagać w usuwaniu przeszkód w produktywnym wykorzystaniu zasobów, przyczyniając się do realizacji potencjału rozwojowego Afganistanu. Od rozpoczęcia działań w Afganistanie DDG usunęła ponad 24,000 min lądowych i ponad 940,000 niewybuchów. Obecnie DDG pracuje w północnych prowincjach Balkh i Samangan oraz w centralnych prowincjach Kabul, Parwan i Panjshir.

W Afganistanie działania związane z rozminowywaniem koordynuje Centrum Koordynacji Działań Przeciwminowych w Afganistanie (MACCA), które gromadzi i rozpowszechnia informacje geoprzestrzenne o znanych zagrożeniach (polach minowych, polach bitew, zadaniach „punktowego” usuwania niewybuchów (UXO)) oraz aktualizuje te informacje w miarę postępów rozminowywania. MACCA regularnie udostępnia nowe pliki Shapefile z tymi „poligonami zagrożeń”, a organizacje zajmujące się rozminowywaniem mogą na ich podstawie oceniać stan rozminowania na swoich obszarach działania. DDG testuje wykorzystanie QGIS w organizacji, aby zastąpić drogie oprogramowanie komercyjne, z którego korzystała w przeszłości.

![Numeryczne modele terenu pozwalają DDG zorientować się w położeniu pola minowego](afghanistan1.png)

Dane geoprzestrzenne są najbardziej przydatne na etapach planowania i rozpoznania. W Afganistanie problemy z bezpieczeństwem i trudny teren sprawiają, że ponowne rozpoznanie znanych miejsc w terenie nie zawsze jest łatwe. Zamiast tego połączenie podkładów ze zdjęć satelitarnych lub lotniczych, zdigitalizowanych map topograficznych z czasów radzieckich, plików Shapefile z obszarami niebezpiecznymi oraz numerycznych modeli terenu pozwala DDG zorientować się w położeniu pola minowego względem terenu oraz otaczających obiektów naturalnych i antropogenicznych przed wysłaniem zespołu rozpoznawczego. Wtyczki QGIS dodają przydatne możliwości, takie jak wizualizacja terenu w 3D. Zamieszczony powyżej zrzut ekranu, wykonany przy użyciu wtyczki Qgis2threejs, przedstawia obszar tuż na południe od pałacu Darulaman w Kabulu. Na radzieckiej topograficznej warstwie rastrowej połączonej z danymi SRTM zaznaczono na czerwono nadal zaminowane pola minowe (wzdłuż grzbietów po lewej stronie). Pola minowe już rozminowane zaznaczono na jasnozielono.

![Obszary nadal niebezpieczne zaznaczono na czerwono. Obszary już oczyszczone z niebezpiecznych pozostałości zaznaczono na jasnozielono.](afghanistan2.jpg)

Na terenie kampusu Uniwersytetu Kabulskiego nadal znajdują się obszary podejrzewane o obecność bomb lotniczych lub podobnych środków bojowych. Choć nie stanowią one bezpośredniego zagrożenia dla studentów ani pracowników, trzeba będzie je ostatecznie oczyścić, aby umożliwić przyszłe prace budowlane na terenie uczelni o kluczowym znaczeniu dla przyszłego rozwoju Afganistanu. Obszary te zasługują również na uwagę jako jedne z ostatnich pozostałych większych obszarów niebezpiecznych w aglomeracji kabulskiej. Łącząc w QGIS poligony obszarów niebezpiecznych z wcześniejszych rozpoznań z bardzo dokładnymi zdjęciami lotniczymi udostępnionymi przez USGS, można zauważyć rozbieżności, np. tam, gdzie poligony nie odpowiadają kształtom budynków, co widać w północno-zachodniej części kampusu. Może to wskazać zespołom rozpoznawczym miejsca, w których w pierwszej kolejności należy przeprowadzić ponowne, dokładniejsze rozpoznanie.

QGIS dobrze współpracuje również z danymi zbieranymi podczas prac terenowych za pomocą ręcznych odbiorników GPS firmy Garmin, co pozwala tworzyć mapy rozminowania z lokalizacjami znalezionych i zniszczonych min.

Korzystanie z QGIS, wraz z ponownym zainteresowaniem analizą danych, zainspirowało nowe sposoby patrzenia na dostępne dane i łączenia ich z innymi źródłami danych, aby lepiej ukierunkować działania związane z rozminowaniem. Przyczynia się również do zwiększenia możliwości tworzenia map w organizacji oraz lepszego informowania międzynarodowych darczyńców o efektach jej pracy. W części świata, w której trudno o „formalne” szkolenia z GIS, bardzo ceniona jest gotowość społeczności użytkowników QGIS do współpracy, ponieważ problemy techniczne często można rozwiązać, korzystając z forów internetowych. Krótko mówiąc, QGIS odgrywa rolę w działaniach na rzecz uwolnienia Afganistanu od min lądowych i niewybuchów.
## Połącz relacją
- Danish Demining Group <http://www.danishdemininggroup.dk/>

## Autor
![Edward Crowther](afghanistan3.jpg)

Edward Crowther jest zastępcą dyrektora krajowego Danish Demining Group w Afganistanie. Zanim dołączył do DDG w Afganistanie, pracował w Angoli i na Sri Lance dla The HALO Trust, organizacji zajmującej się rozminowaniem humanitarnym. Uzyskał tytuł magistra (MSc) w dziedzinie studiów nad rozwojem w School of Oriental and African Studies na Uniwersytecie Londyńskim.

{{<content-end >}}
