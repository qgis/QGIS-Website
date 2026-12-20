---
author: Edward Crowther
categories:
- Studia przypadków
date: '2015-04-01'
description: The Danish Demining Group (DDG), the specialised mine action unit of
  the Danish Refugee Council, has been working in Afghanistan since 1999, undertaking
  humanitarian mineclearance, unexploded ordnance (UXO) disposal and mine risk education.
draft: 'true'
heroImage: ''
tags:
- humanitarian
- afghanistan
- case-study
- showcase
thumbnail: afghanistan3.jpg
title: Danish Demining Group wykorzystuje QGIS w Afganistanie
type: showcase/case-studies

---
{{<content-start classes="notification is-light" >}}

Danish Demining Group (DDG), wyspecjalizowana jednostka Duńskiej Rady ds. Uchodźców zajmująca się działaniami przeciwminowymi, pracuje w Afganistanie od 1999 roku, prowadząc rozminowywanie humanitarne, unieszkodliwianie niewybuchów (UXO) oraz edukację na temat zagrożenia minami. DDG w Afganistanie prowadzi humanitarne działania przeciwminowe, aby ratować życie, wzmacniać poczucie bezpieczeństwa poprzez edukację o zagrożeniach i pomagać w usuwaniu przeszkód w produktywnym wykorzystaniu zasobów, przyczyniając się do realizacji potencjału rozwojowego Afganistanu. Od rozpoczęcia działań w Afganistanie DDG usunęła ponad 24,000 min lądowych i ponad 940,000 niewybuchów. Obecnie DDG pracuje w północnych prowincjach Balkh i Samangan oraz w centralnych prowincjach Kabul, Parwan i Panjshir.

W Afganistanie działania związane z rozminowywaniem koordynuje Centrum Koordynacji Działań Przeciwminowych w Afganistanie (MACCA), które gromadzi i rozpowszechnia informacje geoprzestrzenne o znanych zagrożeniach (polach minowych, polach bitew, zadaniach „punktowego” usuwania niewybuchów (UXO)) oraz aktualizuje te informacje w miarę postępów rozminowywania. MACCA regularnie udostępnia nowe pliki Shapefile z tymi „poligonami zagrożeń”, a organizacje zajmujące się rozminowywaniem mogą na ich podstawie oceniać stan rozminowania na swoich obszarach działania. DDG testuje wykorzystanie QGIS w organizacji, aby zastąpić drogie oprogramowanie komercyjne, z którego korzystała w przeszłości.

![Digital elevation models allow DDG to get an idea of the location of a minefield](afghanistan1.png)

The use of geospatial data is most useful in the planning and survey phases. In Afghanistan, security problems and rugged terrain mean that physical re-survey of known sites is not always easy. Instead, the use of a mixture of data satellite or aerial photography underlays, digitized Soviet-era topographic maps, hazard shapefiles and digital elevation models allow DDG to get an idea of the location of a minefield in relation to the terrain and surrounding natural and physical features before sending in a survey team. QGIS plugins add useful capabilities, like the ability to visualise terrain in 3D. The attached screenshot above made using the plugin Qgis2threejs shows an area just south of the Darulaman Palace in Kabul, with active minefields (along the ridgelines on the left) shown in red over a Soviet topographic raster layer combined with SRTM data. Minefields already cleared show as light green.

![Active hazardous areas shown in red. Hazardous areas already cleared show as light green.](afghanistan2.jpg)

Kabul University's campus is still contaminated with suspected hazardous areas thought to comprise of air-dropped bombs or similar ordnance. While not posing any immediate threat to students or staff, these hazards will require eventual clearance to allow future construction within an educational institution vital to Afghanistan's future development. The hazards are also notable as among the last significant remaining hazardous areas in the Kabul metropolitan area. By using QGIS to combine the hazard polygons from earlier surveys with highly accurate aerial photography provided by the USGS, discrepancies can be noted e.g. where the polygons do not match the shape of the buildings, as evident in the northwest part of the campus which can direct survey teams to places to first conduct a more accurate re-survey.

QGIS dobrze współpracuje również z danymi zbieranymi podczas prac terenowych za pomocą ręcznych odbiorników GPS firmy Garmin, co pozwala tworzyć mapy rozminowania z lokalizacjami znalezionych i zniszczonych min.

Korzystanie z QGIS, wraz z ponownym zainteresowaniem analizą danych, zainspirowało nowe sposoby patrzenia na dostępne dane i łączenia ich z innymi źródłami danych, aby lepiej ukierunkować działania związane z rozminowaniem. Przyczynia się również do zwiększenia możliwości tworzenia map w organizacji oraz lepszego informowania międzynarodowych darczyńców o efektach jej pracy. W części świata, w której trudno o „formalne” szkolenia z GIS, bardzo ceniona jest gotowość społeczności użytkowników QGIS do współpracy, ponieważ problemy techniczne często można rozwiązać, korzystając z forów internetowych. Krótko mówiąc, QGIS odgrywa rolę w działaniach na rzecz uwolnienia Afganistanu od min lądowych i niewybuchów.
## Połącz relacją
- Danish Demining Group <http://www.danishdemininggroup.dk/>

## Autor
![Edward Crowther](afghanistan3.jpg)

Edward Crowther jest zastępcą dyrektora krajowego Danish Demining Group w Afganistanie. Zanim dołączył do DDG w Afganistanie, pracował w Angoli i na Sri Lance dla The HALO Trust, organizacji zajmującej się rozminowaniem humanitarnym. Uzyskał tytuł magistra (MSc) w dziedzinie studiów nad rozwojem w School of Oriental and African Studies na Uniwersytecie Londyńskim.

{{<content-end >}}
