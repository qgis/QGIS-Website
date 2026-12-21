---
draft: false
sidebar: true
subtitle: ''
title: Polityka prywatności
type: page

---
{{<content-start >}}
# Nasza polityka prywatności
## Kanał aktualności QGIS i panel analityczny
**Panel analityczny kanału aktualności QGIS** ([https://analytics.qgis.org](https://analytics.qgis.org)) gromadzi minimalny zakres danych o użytkowaniu, które nie pozwalają na identyfikację użytkowników, aby pomóc w ulepszaniu projektu QGIS. Gdy QGIS sprawdza nowe wiadomości na [stronie internetowej kanału aktualności QGIS](https://feed.qgis.org), rejestrowane są następujące informacje:
- **Data żądania** (zaokrąglona do najbliższego dnia)
- Używana **wersja QGIS**
- **Kraj użytkownika** (ustalany na podstawie adresu IP, który jest natychmiast usuwany)
- **Platforma systemu operacyjnego**

Żadne trwałe informacje ani informacje umożliwiające identyfikację osoby nie są przechowywane ani udostępniane. Adres IP służy wyłącznie do ustalenia kraju i nie jest zachowywany. Dane są co godzinę agregowane w tabelach podsumowujących według daty, kraju, wersji QGIS i platformy. Pomaga to zespołowi QGIS zrozumieć wzorce użytkowania i ustalać priorytety prac rozwojowych.

**Udział jest opcjonalny:** Użytkownicy mogą w dowolnym momencie wyłączyć kanał aktualności w QGIS.

W razie pytań lub wątpliwości prosimy o kontakt z Komitetem Sterującym Projektu QGIS pod adresem [info@qgis.org](mailto:info@qgis.org).
## Panel analityczny wtyczek QGIS
**Panel analityczny wtyczek QGIS** ([https://plugins-analytics.qgis.org](https://plugins-analytics.qgis.org)) gromadzi minimalną ilość danych niepozwalających na identyfikację za każdym razem, gdy wtyczka jest pobierana za pośrednictwem Menedżera wtyczek QGIS lub [strony internetowej wtyczek QGIS](https://plugins.qgis.org). Rejestrowane są następujące informacje:
- **Data pobrania** (zaokrąglona do najbliższego dnia)
- Pobrana **wersja wtyczki**
- **Kraj użytkownika** (ustalany na podstawie adresu IP, który jest natychmiast usuwany)

Żadne trwałe informacje ani informacje umożliwiające identyfikację osoby nie są przechowywane ani udostępniane. Adres IP służy wyłącznie do ustalenia kraju i nie jest zachowywany.
- **Aktywność związana z pobieraniem** jest rejestrowana od **16 lipca 2024**
- **Statystyki w podziale na kraje** są zbierane od **30 maja 2024**

Popularność wtyczki oblicza się za pomocą formuły:
```
downloads * (1 + (rating_score / (rating_votes + 0.01) / 3))
```
Dane te pomagają zespołowi QGIS zrozumieć, jak używane są wtyczki, i ulepszać ich ekosystem.

W razie pytań lub wątpliwości skontaktuj się z Komitetem Sterującym Projektu QGIS pod adresem [info@qgis.org](mailto:info@qgis.org).

{{<content-end >}}
