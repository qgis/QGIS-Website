---
HasBanner: false
draft: false
sidebar: true
title: Lägg till din organisation bland QGIS-bidragsgivarna
type: page

---
{{<content-start >}}
# Lägg till din organisation bland QGIS-bidragsgivarna
Välkommen! Om din organisation bidrar till QGIS kan den visas på vår [sida för bidragsgivare](/community/contributors/). Följ dessa enkla steg:
____
## Steg 1: Förbered uppgifter om organisationen
### Det här behöver du:
- ✅ Organisationens namn, slogan och webbadress
- ✅ En kort beskrivning av organisationens engagemang i QGIS
- ✅ GitHub-användarnamn för de teammedlemmar som bidrar till QGIS
- ✅ Organisationens logotyp (PNG eller SVG, optimerad för webben)

____
## Steg 2: Fyll i mallen
Kopiera och anpassa den här mallen med organisationens uppgifter:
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
### Fältguide:
| Fält | Beskrivning | Exempel |
| --- | --- | --- |
| **name** | Organisationens fullständiga namn | `"Kartoza"` |
| **subtitle** | Kort slogan eller motto | `"Kartlägger framtiden"` |
| **image** | Logotypens filnamn (lägg filen i `static/img/contributors/`) | `"img/contributors/kartoza-logo.png"` |
| **width** | Visningsbredd för logotypen | `"200px"` (låt värdet vara oförändrat) |
| **url** | Din webbplats | `"https://kartoza.com"` |
| **description** | Kort beskrivning (2–3 meningar) | `"Kartoza tillhandahåller GIS-lösningar med öppen källkod ..."` |
| **members** | GitHub-användarnamn för teammedlemmarna | Se nedan |
| **contributions** | Lämna som det är – skripten uppdaterar värdet automatiskt | Behåll nollor och null-värden |

### Förklaring av medlemslistan:
- **username**: GitHub-användarnamn (måste stämma exakt)
- **author_names**: Fullständigt namn som det anges i Git-incheckningar. Använd `"Jean Luc"` eller `"Jean Luc,Jean Lucas"` för flera namn.
- **from**: Datum då personen började bidra till er organisation (ÅÅÅÅ-MM-DD)
- **to**: Lämna som `null` om personen fortfarande är aktiv, eller ange slutdatum (ÅÅÅÅ-MM-DD)

💡 **Tips:** Du kan lägga till flera medlemmar genom att duplicera medlemsobjektet för varje person.
____
## Steg 3: Skicka in via en pullbegäran på GitHub
### Alternativ A: Använd GitHubs webbredigerare (enklast)
1. **Klicka här för att redigera filen direkt:** [Redigera organizations.json](https://github.com/qgis/QGIS-Website/edit/main/data/contributors/organizations.json)
   - GitHub skapar automatiskt en förgrening av arkivet åt dig
2. **Bläddra längst ned** i filen
3. **Lägg till ett kommatecken** efter det sista `}` i föregående post
4. **Klistra in organisationens uppgifter** (från steg 2)
5. **Klicka på ”Commit changes”** och ange en beskrivning, till exempel *"Add [Your Org Name] to contributors"*
6. **Skapa en pullbegäran** genom att klicka på den gröna knappen

### Alternativ B: Förgrena och klona (för vana användare)
1. Förgrena [QGIS-Website-förrådet](https://github.com/qgis/QGIS-Website/)
2. Klona din förgrening lokalt
3. Lägg till posten i `data/contributors/organizations.json`
4. Lägg till logotypen i `static/img/contributors/` (optimera filstorleken!)
5. Gör en incheckning och skicka ändringarna
6. [Öppna en pullbegäran](https://github.com/qgis/QGIS-Website/pulls)

⚠️ **Viktigt:** Kontrollera att din JSON är giltig! Använd vid behov en [JSON-validerare](https://jsonlint.com/).
____
## Steg 4: Lägg till logotypen
Ladda upp logotypen till katalogen `static/img/contributors/`:
- **Format:** PNG eller SVG
- **Storlek:** Optimera för webben (sikta på under 100 kB)
- **Mått:** En bredd på omkring 400–600 px fungerar bra
- **Namngivning:** Använd små bokstäver och bindestreck (till exempel `acme-geospatial.png`)

____
## Steg 5: Granskning och godkännande
✨ När du har skickat in din pullbegäran:
1. QGIS webbplatsteam granskar ditt bidrag
2. Vi kan be om mindre justeringar
3. När bidraget har godkänts och slagits ihop visas organisationen på [sidan för bidragsgivare](/community/contributors/)!

____
Tack för ditt bidrag till QGIS! 🎉

{{<content-end >}}
