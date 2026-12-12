---
HasBanner: false
draft: false
sidebar: true
title: Dodajte svoju organizaciju među saradnike QGIS-a
type: page

---
{{<content-start >}}
# Dodajte svoju organizaciju među saradnike QGIS-a
Dobro došli! Ako vaša organizacija doprinosi QGIS-u, može biti predstavljena na našoj [stranici saradnika](/community/contributors/). Pratite ove jednostavne korake:
____
## Korak 1: Pripremite podatke o svojoj organizaciji
### Šta vam je potrebno:
- ✅ Naziv, slogan i URL veb-sajta vaše organizacije
- ✅ Kratak opis vašeg učešća u razvoju QGIS-a
- ✅ Korisnička imena na GitHub-u članova tima koji doprinose QGIS-u
- ✅ Logotip vaše organizacije (PNG ili SVG, optimizovan za veb)

____
## Korak 2: Popunite šablon
Kopirajte ovaj šablon i prilagodite ga podacima o svojoj organizaciji:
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
### Objašnjenje polja:
| Поље | Опис | Primer |
| --- | --- | --- |
| **name** | Pun naziv vaše organizacije | `"Kartoza"` |
| **subtitle** | Kratak slogan ili moto | `"Mapping the Future"` |
| **image** | Naziv datoteke logotipa (dodajte je u `static/img/contributors/`) | `"img/contributors/kartoza-logo.png"` |
| **width** | Širina prikaza logotipa | `"200px"` (ostavite kako jeste) |
| **url** | Vaš veb-sajt | `"https://kartoza.com"` |
| **description** | Kratak opis (2–3 rečenice) | `"Kartoza provides open-source GIS solutions..."` |
| **members** | Korisnička imena članova vašeg tima na GitHub-u | Pogledajte ispod |
| **contributions** | Ostavite kako jeste — skripte automatski ažuriraju ovo polje | Zadržite nule i vrednosti null |

### Objašnjenje niza članova:
- **username**: Korisničko ime na GitHub-u (mora se potpuno podudarati)
- **author_names**: Puno ime onako kako se pojavljuje u Git izmenama. `"Jean Luc"` ili `"Jean Luc,Jean Lucas"` za više imena.
- **from**: Datum kada je ova osoba počela da doprinosi u ime vaše organizacije (YYYY-MM-DD)
- **to**: Ostavite `null` ako je osoba i dalje aktivna ili unesite datum prestanka (YYYY-MM-DD)

💡 **Savet:** Možete dodati više članova — samo napravite kopiju objekta člana za svaku osobu.
____
## Korak 3: Pošaljite zahtev za uključivanje izmena preko GitHub-a
### Opcija A: Koristite GitHub-ov veb-uređivač (najlakše)
1. **Kliknite ovde da direktno uredite datoteku:** [Uredi organizations.json](https://github.com/qgis/QGIS-Website/edit/main/data/contributors/organizations.json)
   - GitHub će automatski napraviti vašu kopiju repozitorijuma
2. **Pomerite se do dna** datoteke
3. **Dodajte zarez** posle poslednje `}` prethodne stavke
4. **Nalepite stavku svoje organizacije** (iz koraka 2)
5. **Kliknite na „Commit changes”** i unesite opis poput: *„Dodavanje organizacije [Naziv vaše organizacije] među saradnike”*
6. **Napravite zahtev za uključivanje izmena** klikom na zeleno dugme

### Opcija B: Napravite svoju kopiju i klonirajte je (za napredne korisnike)
1. Napravite svoju kopiju [repozitorijuma QGIS-Website](https://github.com/qgis/QGIS-Website/)
2. Klonirajte svoju kopiju lokalno
3. Dodajte svoju stavku u `data/contributors/organizations.json`
4. Dodajte svoj logotip u `static/img/contributors/` (optimizujte veličinu datoteke!)
5. Zabeležite i pošaljite svoje izmene
6. [Otvorite zahtev za uključivanje izmena](https://github.com/qgis/QGIS-Website/pulls)

⚠️ **Važno:** Proverite da li je vaš JSON ispravan! Po potrebi koristite [validator za JSON](https://jsonlint.com/).
____
## Korak 4: Dodajte svoj logotip
Otpremite svoj logotip u fasciklu `static/img/contributors/`:
- **Format:** PNG ili SVG
- **Veličina:** Optimizujte za veb (nastojte da bude manja od 100 KB)
- **Dimenzije:** Širina od oko 400–600 px daje dobre rezultate
- **Imenovanje:** Koristite mala slova i crtice (npr. `acme-geospatial.png`)

____
## Korak 5: Pregled i odobravanje
✨ Kada pošaljete zahtev za uključivanje izmena:
1. Tim za veb-sajt QGIS-a pregledaće vaš predlog
2. Možemo zatražiti manje ispravke
3. Kada zahtev bude odobren i izmene uključene, vaša organizacija će se pojaviti na [stranici saradnika](/community/contributors/)!

____
Hvala vam što doprinosite QGIS-u! 🎉

{{<content-end >}}
