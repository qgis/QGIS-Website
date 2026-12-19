---
HasBanner: false
draft: false
sidebar: true
title: Dodaj swoją organizację do grona współtwórców QGIS
type: page

---
{{<content-start >}}
# Dodaj swoją organizację do grona współtwórców QGIS
Witamy! Jeśli twoja organizacja wnosi wkład w projekt QGIS, może zostać przedstawiona na naszej [stronie współtwórców](/community/contributors/). Wykonaj te proste kroki:
____
## Krok 1: Przygotuj informacje o swojej organizacji
### Potrzebne będą:
- ✅ Nazwa twojej organizacji, jej hasło i adres URL strony internetowej
- ✅ Krótki opis zaangażowania twojej organizacji w QGIS
- ✅ Nazwy użytkowników GitHub członków zespołu, którzy wnoszą wkład w QGIS
- ✅ Logo twojej organizacji (PNG lub SVG, zoptymalizowane do publikacji w internecie)

____
## Krok 2: Wypełnij szablon
Skopiuj ten szablon i uzupełnij go informacjami o swojej organizacji:
```
{
  "name": "Your Organization Name",
  "subtitle": "Your tagline or motto",
  "image": "img/contributors/your-logo.png",
  "width": "200px",
  "url": "https://your-website.com",
  "description": "Brief description of your organization and how you contribute to QGIS.",
  "members": [
    {
      "username": "github_username",
      "author_names": "Full Name",
      "from": "2020-01-15",
      "to": null
    }
  ],
  "contributions": {
    "documentation": { "commits": 0, "last_contribution": null },
    "qgis_core": { "commits": 0, "last_contribution": null },
    "web_sites": { "commits": 0, "last_contribution": null }
  }
}
```
### Opis pól:
| Pole | Opis | Przykład |
| --- | --- | --- |
| **name** | Pełna nazwa Twojej organizacji | `"Kartoza"` |
| **subtitle** | Krótkie hasło lub motto | `"Mapping the Future"` |
| **image** | Nazwa pliku logo (dodaj do `static/img/contributors/`) | `"img/contributors/kartoza-logo.png"` |
| **width** | Szerokość wyświetlania logo | `"200px"` (pozostaw bez zmian) |
| **url** | Twoja witryna internetowa | `"https://kartoza.com"` |
| **description** | Krótki opis (2-3 zdania) | `"Kartoza provides open-source GIS solutions..."` |
| **members** | Nazwy użytkowników członków Twojego zespołu w serwisie GitHub | Zobacz poniżej |
| **contributions** | Pozostaw bez zmian—aktualizowane automatycznie przez skrypty | Zachowaj zera i wartości null |

### Objaśnienie tablicy members:
- **username**: Nazwa użytkownika w GitHubie (musi być dokładnie zgodna)
- **author_names**: Pełne imię i nazwisko w postaci występującej w commitach Git. `"Jean Luc"` lub `"Jean Luc,Jean Lucas"` w przypadku wielu nazw.
- **from**: Data, od której ta osoba zaczęła wnosić wkład w imieniu twojej organizacji (YYYY-MM-DD)
- **to**: Pozostaw `null`, jeśli ta osoba nadal jest aktywna, lub dodaj datę zakończenia (YYYY-MM-DD)

💡 **Wskazówka:** Możesz dodać wielu członków, wystarczy powielić obiekt członka dla każdej osoby.
____
## Krok 3: Prześlij zmiany przez pull request w GitHubie
### Opcja A: Użyj edytora internetowego GitHuba (najłatwiejsza)
1. **Kliknij tutaj, aby edytować plik bezpośrednio:** [Edytuj organizations.json](https://github.com/qgis/QGIS-Website/edit/main/data/contributors/organizations.json)
   - GitHub automatycznie utworzy dla ciebie fork repozytorium
2. **Przewiń na koniec** pliku
3. **Dodaj przecinek** po ostatnim znaku `}` poprzedniego wpisu
4. **Wklej wpis swojej organizacji** (z kroku 2)
5. **Kliknij "Commit changes"** i podaj opis, np.: *"Dodaj [Your Org Name] do grona współtwórców"*
6. **Utwórz pull request**, klikając zielony przycisk

### Opcja B: Utworzenie forka i klonowanie (dla zaawansowanych użytkowników)
1. Utwórz fork [repozytorium QGIS-Website](https://github.com/qgis/QGIS-Website/)
2. Sklonuj swój fork lokalnie
3. Dodaj swój wpis do pliku `data/contributors/organizations.json`
4. Dodaj swoje logo do `static/img/contributors/` (zoptymalizuj rozmiar pliku!)
5. Zatwierdź i wyślij swoje zmiany
6. [Utwórz pull request](https://github.com/qgis/QGIS-Website/pulls)

⚠️ **Ważne:** Upewnij się, że Twój JSON jest poprawny! W razie potrzeby użyj [walidatora JSON](https://jsonlint.com/).
____
## Krok 4: Dodaj swoje logo
Prześlij swoje logo do folderu `static/img/contributors/`:
- **Format:** PNG lub SVG
- **Rozmiar:** Zoptymalizuj do publikacji w internecie (postaraj się uzyskać rozmiar poniżej 100 KB)
- **Wymiary:** Dobrze sprawdza się szerokość około 400-600 px
- **Nazwa pliku:** Używaj małych liter i łączników (np. `acme-geospatial.png`)

____
## Krok 5: Weryfikacja i zatwierdzenie
✨ Po zgłoszeniu propozycji zmian:
1. Zespół witryny QGIS sprawdzi twoje zgłoszenie
2. Możemy poprosić o drobne poprawki
3. Po zatwierdzeniu i scaleniu zmian twoja organizacja pojawi się na [stronie współtwórców](/community/contributors/)!

____
Dziękujemy za wkład w rozwój QGIS! 🎉

{{<content-end >}}
