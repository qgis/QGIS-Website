---
HasBanner: false
draft: false
sidebar: true
title: Harmonogram
type: page

---
{{<content-start >}}
# Harmonogram
{{<rich-box-start id="binary-availability" >}}

{{<rich-content-start themeClass="coloring-2" >}}
#### O podanych datach i dostępności pakietów binarnych
Poniższe daty dotyczą wydań **kodu źródłowego**. Instalatory binarne są tworzone przez opiekunów poszczególnych platform i zazwyczaj pojawiają się wkrótce potem, zwykle w ciągu kilku dni.

Obecnie dostępne pakiety binarne: **LTR {{< param "ltrrelease" >}}** i **Najnowsze wydanie {{< param "release" >}}**. Zobacz [stronę pobierania]({{< ref "download" >}}).

{{<rich-content-end >}}

{{<rich-box-end >}}

{{<roadmap >}}

{{<button class="is-primary1 is-rounded" link="https://qgis.org/schedule.ics" text="Subskrybuj harmonogram w formacie iCalendar" >}}

Wydania i rozwój QGIS odbywają się zgodnie z harmonogramem określającym terminy (planem rozwoju).
- Wersje o parzystych numerach (2.18, 3.2 itd.) są wersjami wydaniowymi.
- Wersje o nieparzystych numerach (2.99, 3.1 itd.) są wersjami rozwojowymi.

Nowe wydanie będzie publikowane co cztery miesiące. W pierwszych trzech miesiącach trwają prace nad nowymi funkcjami. W ostatnim miesiącu przed wydaniem następuje zamrożenie funkcji, a czas ten przeznacza się na testy, naprawianie błędów, tłumaczenie i przygotowania do wydania. W momencie publikacji wydania tworzona jest gałąź o parzystym numerze wydania, a gałąź główna przechodzi do kolejnej wersji nieparzystej. Po publikacji wydania ogłaszane jest wezwanie do pakietowania.

Co trzecie wydanie (począwszy od 2.8) jest wydaniem długoterminowym (LTR), które jest wspierane aż do kolejnego wydania długoterminowego.
## Fazy rozwoju
W fazie rozwoju programiści pracują nad dodawaniem nowych funkcji do następnego wydania. Użytkownicy chcący jak najwcześniej wypróbować nowości mogą korzystać z codziennie budowanego oprogramowania, które udostępniamy na wszystkie główne platformy, aby śledzić postępy prac, przeprowadzać wstępne testy oraz przesyłać raporty o błędach i swoje uwagi, pomagając w rozwoju.
## Zamrożenie
W fazie zamrożenia funkcji nie można już dodawać nowych funkcji, a wszyscy skupiają się na stabilizacji QGIS zamiast na jego rozbudowie. W ten sposób codziennie budowane oprogramowanie staje się też w praktyce [wydaniami przedpremierowymi](#qgis-prereleases).

**Użytkownicy** powinni rozpocząć szeroko zakrojone testy tych wydań przedpremierowych w swoim środowisku, aby zweryfikować, czy nie występują problemy, których nie chcieliby widzieć w nadchodzącym wydaniu. Wszystkie takie problemy należy zgłaszać (zob. [Błędy, funkcje i problemy]({{< ref "resources/support/bug-reporting" >}})). Wszystko, co pozostanie niezauważone, trafi również do następnego wydania. Poprawki będą przenoszone do najnowszego wydania tylko w przypadku poważnych problemów. Dlatego testowanie wydań przedpremierowych i zgłaszanie problemów jest bardzo ważne.

W fazie zamrożenia funkcji **programiści** monitorują system zgłaszania błędów, zaczynają pracować nad rozwiązywaniem zgłoszonych problemów i aktualizują **wizualny dziennik zmian**, opisując dodane przez siebie funkcje.

Wraz z rozpoczęciem zamrożenia funkcji pliki tłumaczeń zostaną zaktualizowane, aby **tłumacze** mogli rozpocząć pracę. Należy pamiętać, że proces ten może przebiegać stopniowo, ponieważ mimo zamrożenia funkcji poprawki błędów mogą nadal wprowadzać zmiany w tekstach do tłumaczenia.

Dwa tygodnie przed wydaniem rozpoczyna się ścisłe zamrożenie, po którym dozwolone są już tylko poprawki poważnych problemów i regresji wprowadzonych po zamrożeniu funkcji.

Menedżer wydania ogłasza to w momencie zamrożenia funkcji.
## Wydanie
W dniach publikacji wydań głównych i pobocznych tworzona jest gałąź wydania, wydanie jest oznaczane znacznikiem i przygotowywane są archiwa tar. Wydania poprawkowe są jedynie oznaczane znacznikiem i tworzone są dla nich archiwa tar.

Osoby przygotowujące pakiety są powiadamiane, że można rozpocząć pakietowanie.

Gdy część pakietów jest już dostępna, można ogłosić wydanie, a strona internetowa jest odpowiednio aktualizowana.
## Harmonogram wydań
Harmonogram jest tak ułożony, aby terminy w każdym roku były zbliżone, przy zachowaniu czteromiesięcznego cyklu wydań i wprowadzaniu wydań LTR do repozytorium LTR pod koniec lutego.

Począwszy od wersji następującej po 2.12, faza rozwoju trwa zawsze 12 tygodni, a faza zamrożenia co najmniej 5 tygodni. Pozostały czas służy wydłużeniu fazy zamrożenia wydań LTR.

Wydania poprawkowe będą publikowane co miesiąc z gałęzi najnowszego wydania, jeśli przeniesiono do niej poprawki z nowszych wersji. Począwszy od wydania 3.28, wydania poprawkowe są publikowane tylko wraz z nowymi najnowszymi wydaniami.

Przez pierwsze cztery miesiące od publikacji nowe wydanie LTR jest również bieżącym wydaniem LR. Na tym etapie nowe wydanie LTR nie zastępuje poprzedniego wydania LTR w repozytoriach LTR. Następuje to dopiero po opublikowaniu nowego wydania LR.

Ten harmonogram jest również dostępny w formacie [„iCalendar”](https://qgis.org/schedule.ics).
### Harmonogram
{{< csv-table file="csv/schedule.csv" />}}
### Legenda wydarzeń
| Skrót | Opis |
| --- | --- |
| LTR | Wydanie z długoterminowym wsparciem, początek nowej fazy rozwoju |
| zw. | Wydanie zwykłe, początek nowej fazy rozwoju |
| zamr. | Zamrożenie, koniec fazy rozwoju |
| pkt. | Punktowe wydanie ostatniego wydania i gałęzi LTR |
| EPR | Dodatkowe wydanie poprawkowe |
| <span class="rm-current"> bieżące </span> | <span class="rm-current"> obecnie wspierane wydania: {{< param "ltrrelease" >}} i {{< param "release" >}} </span> |
| <span class="rm-next"> nadchodzące </span> | <span class="rm-next"> nadchodzące wydania </span> |

## Położenie wydań wstępnych / conocnych kompilacji{#qgis-prereleases }
| Platforma | Lokalizacja |
| --- | --- |
| Windows | [OSGeo4W]({{< ref "resources/installation-guide#online-osgeo4w-installer" >}}) |
| Linux | [Debian/Ubuntu]({{< ref "resources/installation-guide#repositories" >}}) |

{{<content-end >}}
