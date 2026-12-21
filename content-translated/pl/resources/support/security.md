---
Reviewed: 5 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Bezpieczeństwo
type: page

---
{{<content-start >}}
# Bezpieczeństwo
## Informacje o bezpieczeństwie
Społeczność QGIS poważnie traktuje bezpieczeństwo. Zdajemy sobie sprawę, że QGIS jest wdrażany w środowiskach wymagających szczególnej ochrony. Ta strona przedstawia, jak projekt QGIS reaguje na podatności i kwestie bezpieczeństwa.
### Czym jest podatność w QGIS?
QGIS to projekt, który można wykorzystywać w wielu kontekstach i który oferuje bogaty zestaw funkcji. Aby je zapewnić, korzysta z wielu komponentów, opierając się na rozbudowanym zbiorze zależności zewnętrznych (np. GDAL, PROJ, bibliotekach Pythona, Qt itd.). Problemy z bezpieczeństwem w QGIS mogą występować w różnych sytuacjach, między innymi z powodu podatności w jego zależnościach, problemów w samym kodzie QGIS lub niewłaściwego użycia jego interfejsu do Pythona. Oto główne kategorie:
#### Podatności w bibliotekach bazowych
Jeśli uruchomisz skaner kodu, większość wykazanych podatności nie będzie dotyczyć QGIS, lecz jego zależności. Konkretne wersje zależności dostarczanych z QGIS zależą od używanego systemu operacyjnego i systemu pakietowania.

**W systemie Windows** QGIS.org korzysta z projektu OSGeo4W do dystrybucji kompletnego środowiska. Utrzymaniem kompilacji OSGeo4W w całości zajmuje się projekt QGIS.

OSGeo4W udostępnia skrypty aktualizacji, które pozwalają zaktualizować tylko niezbędne biblioteki bez konieczności ponownego pobierania całego pakietu. Więcej informacji o konfigurowaniu tych skryptów na potrzeby danego wdrożenia znajdziesz w [dokumentacji OSGeo4W](https://trac.osgeo.org/osgeo4w/).

Dla **[Ubuntu / Debian](/resources/installation-guide/#debian--ubuntu)** udostępniamy pliki binarne QGIS i ściśle współpracujemy z osobami przygotowującymi pakiety bibliotek OSGEO (GDAL / PROJ / GRASS). W przypadku bibliotek Python i Qt, które zależą od systemu operacyjnego, zadbaj o ich regularne aktualizowanie za pomocą systemowego menedżera aktualizacji. W Ubuntu/Debian zwykle służą do tego polecenia takie jak `sudo apt update` i `sudo apt upgrade`.

Inne pakiety dla dystrybucji Linuksa, takie jak Conda, FlatPak itp., są utrzymywane przez społeczność. Wszelkie problemy należy zgłaszać opiekunom tych pakietów.
#### Wyniki fałszywie dodatnie
Ostrzeżenia ze skanera kodu mogą budzić niepokój, ale wiele z obecnych alertów to wyniki fałszywie dodatnie, więc zachowaj spokój i nie panikuj.

Na przykład częstym wynikiem fałszywie dodatnim może być oznaczenie biblioteki klienckiej PostgreSQL (libpq) jako podatnej na zagrożenia po stronie serwera, które nie dotyczą sposobu jej wykorzystania w QGIS.

Gdy odkryjesz potencjalną podatność, przeczytaj raport CVE, przejdź do opisu CVE w projekcie źródłowym i zweryfikuj, czy rzeczywiście dotyczy ona QGIS.

Przekaż również te ustalenia dostawcy skanera kodu, aby mógł zaktualizować katalog i zmniejszyć liczbę wyników fałszywie dodatnich generowanych w przyszłości.

Współtwórcy QGIS niewiele mogą zrobić, aby rozwiązać problemy opisane w raportach, gdy klasyfikacja zależności w bazie danych CVE jest nieprawidłowa.
### Podatności samego QGIS
Są one niezwykle rzadkie, ale mogą wystąpić (jak w każdym oprogramowaniu).

QGIS Server i QGIS Desktop napisano tak, aby ograniczyć możliwość wstrzykiwania SQL i wykorzystywania różnych znanych wektorów ataku. Od wielu lat korzystają z nich duże korporacje i instytucje rządowe.
## Co zrobić, jeśli podejrzewasz, że wykryto problem z bezpieczeństwem
Jeśli uważasz, że udało ci się wykryć problem z bezpieczeństwem, na przykład podatności w QGIS lub jego zależnościach, wykonaj następujące czynności:
- Sprawdź, czy używasz najnowszej wersji QGIS, i przyjrzyj się wersji nocnej pod kątem ewentualnych bieżących zmian (poprawek lub regresji).
- Sprawdź, czy problem dotyczy QGIS Desktop czy QGIS Server.
- Sprawdź w naszym [systemie śledzenia błędów](https://github.com/qgis/QGIS/issues), czy mamy już potencjalną poprawkę.
- Jeśli nadal musisz zgłosić problem, przekaż go poufnie zespołom ds. bezpieczeństwa za pośrednictwem [naszej strony bezpieczeństwa w serwisie GitHub](https://github.com/qgis/QGIS/security). Nie ujawniaj publicznie podatności, dopóki nie zostanie usunięta, aby zapobiec jej ewentualnemu wykorzystaniu.

#### Uruchamianie kodu Pythona w QGIS
Wiązania Pythona pozwalają rozszerzać QGIS przez pisanie wtyczek, modeli geoprzetwarzania, akcji i makr projektów, a nawet napisać na nowo całą aplikację.

W środowisku pulpitu każdy język skryptowy ma zazwyczaj pełny dostęp do zasobów użytkownika i może wykonywać dowolny kod z jego uprawnieniami. Uruchomienie zewnętrznego kodu może spowodować wiele szkód.

Każdy może publikować swoje prace w [repozytorium wtyczek QGIS](https://plugins.qgis.org). Zgłoszenia sprawdzamy ręcznie. Nie przeprowadzamy zaawansowanych ocen jakości kodu wtyczek. Wtyczki nie powinny zawierać skompilowanego kodu, dzięki czemu wiesz, co otrzymujesz w każdej wtyczce, i możesz swobodnie przeprowadzić audyt kodu.

Jeśli pracujesz w środowisku wymagającym szczególnej ochrony, zalecamy :
- Dokładnie sprawdź każdą wtyczkę w odizolowanym środowisku, zanim pozwolisz swoim użytkownikom z niej korzystać.
- Wdróż własne repozytorium wtyczek, aby kontrolować, które wtyczki są dostępne dla twoich użytkowników.
- Wykorzystaj zaawansowane możliwości dostosowywania QGIS, aby ograniczyć ustawienia dotyczące połączeń, uwierzytelniania itp.
- Nie skupiaj się wyłącznie na naruszeniach bezpieczeństwa związanych z kodem, lecz także na zachowaniu użytkowników w odniesieniu do danych uwierzytelniających oraz na ryzyku wycieku tych danych z plików projektów, jeśli użytkownicy upierają się przy korzystaniu z uwierzytelniania podstawowego (co spowoduje zapisanie danych uwierzytelniających w plikach projektów w postaci jawnego tekstu).

### Czy tworzymy wpisy Common Vulnerabilities and Exposures (CVE)?
Możemy nadać identyfikatory CVE, jeśli zgłosisz wykrytą podatność za pośrednictwem [komunikatów bezpieczeństwa GitHub](https://github.com/qgis/QGIS/security). Nie będziemy wpływać na CVE, jeśli podatność dotyczy zależności zewnętrznej.
### Procesy zarządzania podatnościami i ich ujawniania
Zgłoszenia podatności są omawiane w prywatnych [komunikatach bezpieczeństwa GitHub](https://github.com/qgis/QGIS/security)

Poprawki są udostępniane jak najszybciej w wydaniach poprawkowych - zależnie od tego, jak krytyczny jest problem.

Jeśli chcesz zabezpieczyć firmowe wdrożenie QGIS, upewnij się, że możesz szybko wdrażać poprawki na zarządzanych przez siebie komputerach.

OSGeo4W udostępnia skrypty aktualizacyjne, które mogą działać bez nadzoru. Skrypty te umożliwiają również aktualizację tylko niezbędnych bibliotek bez konieczności ponownego pobierania całego pakietu. Więcej informacji o konfigurowaniu tych skryptów na potrzeby twojego wdrożenia znajdziesz w [dokumentacji OSGeo4W](https://trac.osgeo.org/osgeo4w/).
### Czy dostępne są niezależne audyty bezpieczeństwa?
Najnowszy publicznie dostępny audyt został przeprowadzony przez szwajcarskie Narodowe Centrum Cyberbezpieczeństwa (NCSC) w ramach [pilotażowego projektu badania podatności w otwartym oprogramowaniu](https://www.bacs.admin.ch/en/25-ntc-oss-en).

{{<rich-list listLink="../media/ntc-test-report-qgis-v1-2025-10-13.pdf" linkAttr="download" layoutClass="third" listTitle="Audyt bezpieczeństwa QGIS Server i QWC2 - raport z testów 2025.10.13 NCSC" listSubtitle="Pobierz PDF" >}}

Wiele organizacji przeprowadziło niepubliczne oceny QGIS, niekiedy w bardzo wrażliwych obszarach — od zarządzania bezpieczeństwem po sieci infrastruktury technicznej.<br />QGIS Server, jako serwer internetowy współpracujący z bazami danych, jest najbardziej krytycznym elementem. Wzmocniono jego zabezpieczenia przed atakami SQL injection.
### Czy przeprowadzono testy penetracyjne?
QGIS Desktop to narzędzie działające na komputerze użytkownika, a nie oprogramowanie w modelu SaaS. Nie wymaga zdalnej infrastruktury.

QGIS Server przetestowano pod kątem podatności i stosuje się w nim standardową procedurę ich ujawniania i usuwania.
### Praktyki bezpiecznego tworzenia oprogramowania i przeglądu kodu
Ogólny przegląd naszego bezpieczeństwa można uzyskać za pomocą [narzędzia raportującego OpenSSF Scorecard](https://securityscorecards.dev/viewer/?uri=github.com/qgis/QGIS).

W naszych repozytoriach na Github obowiązuje uwierzytelnianie wieloskładnikowe.
### Integralność wydań oprogramowania i mechanizmy weryfikacji
Każdy [dostępny pakiet](https://www.qgis.org/resources/installation-guide/) jest udostępniany z sumą kontrolną. Pakiety dla MacOS są notaryzowane. Zdajemy sobie sprawę z ryzyka ataku na łańcuch dostaw podobnego do ataku na XZ. Współtwórcy mogą uzyskać uprawnienia dopiero po długim okresie zaangażowanej pracy oraz osobistym udziale w naszych spotkaniach współtwórców.
### Jaka jest polityka dotycząca wspieranych wersji, poprawek bezpieczeństwa i zakończenia wsparcia (EOL)
Zobacz <https://www.qgis.org/resources/roadmap/>.
### Jak zarządza się bezpieczeństwem zależności od oprogramowania stron trzecich?
QGIS.org rekomenduje wyłącznie pakietowanie dla systemów Ubuntu/Debian i Windows.

Zależności w systemach Ubuntu/Debian zależą od dystrybucji użytkownika i nie są objęte odpowiedzialnością QGIS.org.

Instalator dla systemu Windows zawiera bibliotekę pakietowaną za pośrednictwem [projektu OSGeo4W](https://trac.osgeo.org/osgeo4w). Nasi opiekunowie zobowiązują się reagować tak szybko, jak to możliwe, w zależności od wagi podatności.
### Mechanizmy kontroli bezpieczeństwa lub procesy przeglądu dotyczące wtyczek QGIS innych podmiotów
QGIS Desktop jest dostarczany z instalatorem wtyczek Pythona, który pozwala użytkownikom instalować rozszerzenia innych podmiotów, podobnie jak w przeglądarkach internetowych.

Zobacz <https://plugins.qgis.org/docs/security-scanning>

Ponieważ kod Pythona uruchamiany w środowisku pulpitu dziedziczy wszystkie uprawnienia użytkownika, przy wdrażaniu w środowiskach wymagających szczególnej ochrony należy wyłączyć bezpośredni dostęp do tego repozytorium i zastąpić je repozytorium wewnętrznym, dopuszczającym wyłącznie wtyczki poddane audytowi.
### Czy zapewniacie certyfikację ISO 27001, SOC 2 oraz poświadczenie zgodności z CRA?
Nie, nie zapewniamy. Jeśli ich potrzebujesz, skontaktuj się z nami i rozważ wsparcie finansowe QGIS.org, aby pokryć nakład pracy, jaki nakładają na nas te wymogi zgodności. QGIS.org nie jest usługodawcą, a QGIS jest dostępny na warunkach licencji GPL 2.
### Czy QGIS.org może wypełnić mój własny formularz zgodności?
QGIS.org to fundacja utrzymywana z darowizn i składek członkowskich. Dysponujemy ograniczonymi zasobami kadrowymi — zarówno wśród wolontariuszy, jak i płatnych pracowników. Obecnie obserwujemy tendencję do tworzenia przez każdą organizację własnego formularza. Nie możemy wypełniać ich za Ciebie, ale zamieścimy tutaj, na stronie internetowej, jak najwięcej informacji, aby pomóc Ci je wypełnić. Gdy tylko te formularze będą zgodne z krajową lub międzynarodową normą, z wielką chęcią opublikujemy je w internecie.

Na przykład amerykańskie formularze HECVAT i VPAT, którymi zarządza grupa użytkowników ze Stanów Zjednoczonych, znajdziesz pod adresami <https://www.qgis-us.org/hecvat/> i <https://www.qgis-us.org/vpat/>.

{{<content-end >}}
