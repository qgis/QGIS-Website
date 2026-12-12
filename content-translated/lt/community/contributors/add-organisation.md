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
## Step 2: Fill Out the Template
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
### Field Guide:
| Laukas | Aprašymas | Example |
| --- | --- | --- |
| **name** | Your organization's full name | `"Kartoza"` |
| **subtitle** | Short tagline or motto | `"Mapping the Future"` |
| **image** | Logo filename (add to `static/img/contributors/`) | `"img/contributors/kartoza-logo.png"` |
| **width** | Logo display width | `"200px"` (keep as is) |
| **url** | Your website | `"https://kartoza.com"` |
| **description** | Brief description (2-3 sentences) | `"Kartoza provides open-source GIS solutions..."` |
| **members** | GitHub usernames of your team members | See below |
| **contributions** | Leave as is—auto-updated by scripts | Keep zeros and null values |

### Members Array Explained:
- **username**: GitHub username (must match exactly)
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
## Step 4: Add Your Logo
Upload your logo to the `static/img/contributors/` folder:
- **Format:** PNG or SVG
- **Size:** Optimize for web (aim for under 100KB)
- **Dimensions:** Width around 400-600px works well
- **Naming:** Use lowercase and hyphens (e.g., `acme-geospatial.png`)

____
## Step 5: Review & Approval
✨ Once you submit your Pull Request:
1. The QGIS website team will review your submission
2. We may ask for minor adjustments
3. Once approved and merged, your organization will appear on the [contributors page](/community/contributors/)!

____
Thank you for contributing to QGIS! 🎉

{{<content-end >}}
