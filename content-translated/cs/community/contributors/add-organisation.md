---
HasBanner: false
draft: false
sidebar: true
title: Přidejte svou organizaci mezi přispěvatele QGIS
type: page

---
{{<content-start >}}
# Přidejte svou organizaci mezi přispěvatele QGIS
Welcome! If your organization contributes to QGIS, you can be featured on our [contributors page](/community/contributors/). Follow these simple steps:
____
## Krok 1: Připravte si údaje o vaší organizaci
### Co budete potřebovat:
- ✅ Název vaší organizace, slogan a webová adresa
- ✅ Stručný popis vaší činnosti v rámci projektu QGIS
- ✅ Uživatelská jména členů týmu na GitHubu, kteří přispívají do projektu QGIS
- ✅ Logo vaší organizace (PNG nebo SVG, optimalizované pro web)

____
## Krok 2: Vyplňte šablonu
Copy and customize this template with your organization's information:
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
### Praktický průvodce:
| Pole | Popis | Příklad |
| --- | --- | --- |
| **název** | Celé jméno vaší organizace | `"Kartoza"` |
| **podtitul** | Krátký slogan nebo motto | `"Mapujeme budoucnost"` |
| **obrázek** | Název souboru s logem (uložit do složky `static/img/contributors/`) | `"img/contributors/kartoza-logo.png"` |
| **šířka** | šířka zobrazení loga | `"200px"` (nechat beze změny) |
| **URL** | Vaše webová stránka | `"https://kartoza.com"` |
| **popis** | Stručný popis (2-3 věty) | `"Kartoza poskytuje open-source řešení v oblasti GIS..."` |
| **členové** | Uživatelská jména členů vašeho týmu na GitHubu | Viz níže |
| **příspěvky** | Nechat beze změny – automaticky aktualizováno skripty | Zachovat nuly a prázdné hodnoty |

### Members Array Explained:
- **uživatelské jméno**: Uživatelské jméno na GitHubu (musí se přesně shodovat)
- **author_names**: Full name as it appears in Git commits. `"Jean Luc"` or `"Jean Luc,Jean Lucas"` for multiple names.
- **from**: Date when this person started contributing for your org (YYYY-MM-DD)
- **to**: Leave as `null` if still active, or add end date (YYYY-MM-DD)

💡 **Tip:** You can add multiple members—just duplicate the member object for each person.
____
## Step 3: Submit via GitHub Pull Request
### Option A: Use GitHub's Web Editor (Easiest)
1. **Click here to edit the file directly:** [Edit organizations.json](https://github.com/qgis/QGIS-Website/edit/main/data/contributors/organizations.json)
   - GitHub will automatically fork the repository for you
2. **Scroll to the bottom** of the file
3. **Add a comma** after the last `}` of the previous entry
4. **Paste your organization entry** (from Step 2)
5. **Click "Commit changes"** and provide a description like: *"Add [Your Org Name] to contributors"*
6. **Create a Pull Request** by clicking the green button

### Option B: Fork and Clone (For Advanced Users)
1. Fork the [QGIS-Website repository](https://github.com/qgis/QGIS-Website/)
2. Clone your fork locally
3. Add your entry to `data/contributors/organizations.json`
4. Add your logo to `static/img/contributors/` (optimize file size!)
5. Commit and push your changes
6. [Open a Pull Request](https://github.com/qgis/QGIS-Website/pulls)

⚠️ **Important:** Make sure your JSON is valid! Use a [JSON validator](https://jsonlint.com/) if needed.
____
## Krok 4: Přidat vaše logo
Nahrát vaše logo do složky `static/img/contributors/`:
- **Formát:** PNG nebo SVG
- **Velikost:** Optimalizovat pro web (nejlépe do 100KB)
- **Dimensions:** Width around 400-600px works well
- **Naming:** Use lowercase and hyphens (e.g., `acme-geospatial.png`)

____
## Krok 5: Kontrola a schválení
✨ Once you submit your Pull Request:
1. The QGIS website team will review your submission
2. We may ask for minor adjustments
3. Once approved and merged, your organization will appear on the [contributors page](/community/contributors/)!

____
Děkujeme, že přispíváte k projektu QGIS! 🎉

{{<content-end >}}
