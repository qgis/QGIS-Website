---
HasBanner: false
draft: false
sidebar: true
title: Pridėkite savo organizaciją prie QGIS talkininkų
type: page

---
{{<content-start >}}
# Pridėkite savo organizaciją prie QGIS talkininkų
Sveiki! Jei jūsų organizacija prisideda prie QGIS, jūs galite atsirasti mūsų [talkininkų puslapyje](/community/contributors/). Sekite šiuos paprastus žingsnius:
____
## Žingsnis 1: Paruoškite jūsų organizacijos informaciją
### Ko jums reikės:
- ✅ Jūsų organizacijos pavadinimo, šūkio ir svetainės URL
- ✅ Trumpas jūsų indėlio į QGIS aprašymas
- ✅ Komandos natrių, kurie prisideda prie QGIS GitHub naudotojų vardai
- ✅ Jūsų organizacijos logotipas (PNG ar SVG, optimizuotas žiniatinkliui)

____
## Žingsnis 2: Užpildykite šabloną
Nukopijuokite ir pritaikykite šį šabloną jūsų organizacijos informacijai:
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
### Laukų gidas:
| Laukas | Aprašymas | Pavyzdys |
| --- | --- | --- |
| **name** | Jūsų organizacijos pilnas pavadinimas | `"Kartoza"` |
| **subtitle** | Trumpas šūkis ar moto | `"Ateities žemėlapiai"` |
| **image** | Logo failas (pridėkite į `static/img/contributors/`) | `"img/contributors/kartoza-logo.png"` |
| **width** | Logo rodymo plotis | `"200px"` (palikti kaip yra) |
| **url** | Jūsų svetainė | `"https://kartoza.com"` |
| **description** | Trumpas aprašymas (2-3 sakiniai) | `"Kartoza provides open-source GIS solutions..."` |
| **members** | Jūsų komandos narių GitHub naudotojų vardai | Žr. žemiau |
| **contributions** | Palikite kaip yra—automatiškai užpildo skriptai | Palikite nulių ir tuščias reikšmes |

### Narių masyvo paaiškinimai:
- **username**: GitHub naudotojo vardas (turi atitikti tiksliai)
- **author_names**: Pilnas vardas, kaip jis matomas Git commit'uose. `"Jean Luc"` ar `"Jean Luc,Jean Lucas"` keliems vardams.
- **from**: Data, nuo kurios šis asmuo prisidėjo prie jūsų organizacijos (YYYY-MM-DD)
- **to**: Palikite `null` jei vis dar aktyvus, o jei ne - pridėkite pabaigos datą (YYYY-MM-DD)

💡 **Patarimas:** Jūs galite pridėti kelis narius—tiesiog kelis kartus pakartokite objektą kiekvienam asmeniui.
____
## Žingsnis 3: Pateikite per GitHub Pull Request'ą
### Variantas A: Naudokite GitHub žiniatinklio redaktorių (lengviausia)
1. **Spauskite čia, kad keistumėte failą tiesiogiai:** [Keisti organizations.json](https://github.com/qgis/QGIS-Website/edit/main/data/contributors/organizations.json)
   - GitHub automatiškai sukurs jums repozitorijos kopiją
2. **Nuslinkite į failo apačią**
3. **Pridėkite kablelį** po ankstesnio įrašo paskutinio `}`
4. **Įkelkite jūsų organizacijos įrašą** (iš 2 žingsnio)
5. **Spauskite „Įkelti pokyčius“** ir pateikite aprašymą, tokį kaip: *"Pridėti [Jūsų organizacijos pavadinimas] bendradarbiai"*
6. **Sukurkite Pull Request'ą** spausdami žalią mygtuką

### Variantas B: Sukurkite kloną (pažengusiems naudotojams)
1. Nukopijuokite [QGIS-Website repozitoriją](https://github.com/qgis/QGIS-Website/)
2. Atsisiųskite kopiją į jūsų kompiuterį
3. Pridėkite jūsų įrašą į `data/contributors/organizations.json`
4. Pridėkite jūsų logo į `static/img/contributors/` (optimizuokite failo dydį!)
5. Įrašykite ir pateikite jūsų pokyčius
6. [Atverkite Pull Request'ą](https://github.com/qgis/QGIS-Website/pulls)

⚠️ **Svarbu:** Įsitikinkite, kad jūsų JSON yra tinkamas! Naudokite [JSON tikrintoją](https://jsonlint.com/), jei reikia.
____
## Žingsnis 4: Pridėkite jūsų logo
Įkelkite jūsų logo į aplanką `static/img/contributors/`:
- **Formatas:** PNG arba SVG
- **Dydis:** Optimizuota žiniatinkliui (taikykite mažiau už 100KB)
- **Matmenys:** Tinkamas plotis yra apie 400-600px
- **Pavadinimas:** Naudokite mažąsias raides ir brūkšnelius (pvz., `acme-geospatial.png`)

____
## Žingsnis 5: Peržiūra ir patvirtinimas
✨ Kai pateikiate savo Pull Request'ą:
1. QGIS svetainės komanda išnagrinės jūsų paraišką
2. Mes galime paprašyti nedidelių pakeitimų
3. Patvirtinus ir suliejus, jūsų organizacija pasirodys [talkininkų puslapyje](/community/contributors/)!

____
Ačiū, kad prisidedate prie QGIS! 🎉

{{<content-end >}}
