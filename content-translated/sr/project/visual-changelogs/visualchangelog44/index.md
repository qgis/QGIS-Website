---
HasBanner: false
draft: false
releaseDate: '2026-11-20'
section: project
sidebar: true
title: Pregled izmena za QGIS 4.4
type: visual-changelog

---
{{<content-start >}}
# Pregled izmena za QGIS 4.4{#changelog44 }
<img src="images/projects/7a3290539a5412956dd2a6f0a0775190abf5fabe.png" class="img-responsive img-rounded center-block" />

Datum izdanja: 2026-11-20

[QGIS](https://qgis.org) (<https://qgis.org>) je najpopularniji svetski desktop geografski informacioni sistem otvorenog koda (GIS). Ljudi širom sveta koriste ga za pregled, uređivanje, analizu i deljenje prostornih podataka. Omogućava profesionalnu kartografsku produkciju i podržava stotine formata prostornih podataka. QGIS je jedan od projekata fondacije OSGeo, fondacije za geoprostorni softver otvorenog koda koja demokratizuje pristup prostornim platformama (<https://osgeo.org>).

Sa zadovoljstvom objavljujemo novo glavno izdanje QGIS 4.4, koje nadograđuje čvrste temelje verzije 4.0 i njen prelazak na savremeni okvir Qt6. Ovo je kandidat za izdanje sa dugoročnom podrškom (LTR). Konačno LTR izdanje stiže nakon četiri kruga ispravki radi stabilizacije i pripreme za još godinu stabilne podrške QGIS zajednice.

Za brz pregled svih novih mogućnosti ovog izdanja pogledajte [video sa najvažnijim novinama na YouTube-u](https://www.youtube.com/watch?v=_bGc5CPNpNs).

<div class="tile video mb-3">
  <div class="youtube" data-video-id="_bGc5CPNpNs" style="background-image: url(&quot;https://img.youtube.com/vi/_bGc5CPNpNs/maxresdefault.jpg&quot;);">
    <iframe width="100%" height="100%" src="https://www.youtube.com/embed/_bGc5CPNpNs?autoplay=1" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen="true"></iframe>
  </div>
</div>

QGIS je rezultat zajedničkog rada i želimo da zahvalimo programerima, autorima dokumentacije, testerima i mnogim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da bi ova izdanja bila moguća. QGIS zajednica vam želi prijatan rad sa ovim izdanjem!

Ako želite da donirate vreme, novac ili na drugi način doprinesete boljem QGIS-u, posetite [QGIS.ORG](https://qgis.org/) i pomozite!

QGIS podržavaju donatori i članovi koji pružaju stalnu finansijsku podršku. Aktuelna lista donatora sa većim ili manjim prilozima projektu dostupna je na našoj [listi donatora](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Ako želite da postanete zvanični član koji pruža stalnu podršku, detalje potražite na [stranici za takve članove](https://qgis.org/en/site/about/sustaining_members.html). Podrškom QGIS-u pomažete finansiranje redovnih sastanaka programera, održavanje infrastrukture i ispravljanje grešaka. Potpuna lista sadašnjih sponzora navedena je ispod — veliko hvala svim sponzorima!

{{<fund type="active" level="flagship" >}}

[Pogledajte sve članove pokrovitelje]({{< ref "/funding/membership/members.md" >}})

QGIS je slobodan softver i niste obavezni ništa da platite za njegovo korišćenje. Naprotiv, želimo da podstaknemo što više ljudi da ga koristi bez obzira na finansijski ili društveni položaj. Verujemo da osnaživanje ljudi alatkama za prostorno odlučivanje vodi boljem društvu za celo čovečanstvo.

{{<changelog-filter >}}

{{<changelog-category-start id="category-documentation" >}}
## Документација
{{<rich-box-start layoutClass="rounded" id="documentation-1" githubLink="https://github.com/qgis/QGIS/pull/67791" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Dugme pomoći u tabeli atributa
Tabela atributa sada ima dugme kontekstne pomoći!<br /><img src="https://github.com/user-attachments/assets/bb85b8c7-c68c-45b1-b88e-a4dd5d198c50" width="649" height="51" alt="Image" />

Razvoj ove mogućnosti finansirao je [Nelen & Schuurmans](https://www.nelen-schuurmans.nl)

Ovu mogućnost je razvio [Ben](https://github.com/benvanbasten-ns)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-user-interface" >}}
## Korisnički interfejs
{{<rich-box-start layoutClass="rounded" id="user-interface-1" githubLink="https://github.com/qgis/QGIS/pull/67745" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Odvajanje prikaza početne stranice pri pokretanju od otvaranja projekta
Vidljivost početne stranice pri pokretanju sada ne zavisi od šablona i ponovnog učitavanja poslednjeg projekta.<br /><img src="https://github.com/user-attachments/assets/d54b052c-ac49-4616-88fd-6e695489628e" width="1048" height="1012" alt="image" /><br />Opcije za ovo nalaze se u dijalogu podešavanja.<br /><img src="https://github.com/user-attachments/assets/7cf56256-688c-4777-b18b-cc069328a4bb" width="1876" height="1470" alt="image" />

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-symbology" >}}
## Симбологија
{{<rich-box-start layoutClass="rounded" id="symbology-1" githubLink="https://github.com/qgis/QGIS/pull/67477" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Opcija „Neprovidna ispuna” u meniju boja
Ranije je opcija providne ispune uvek bila dostupna, čak i kada je boja ispune već providna. Sada se za potpuno providnu boju umesto nje nudi „neprovidna ispuna”, radi jednostavnijeg i intuitivnijeg uključivanja i isključivanja.<br /><img src="https://github.com/user-attachments/assets/67a25f27-b1f2-4333-bf90-b56b1dcea659" width="437" height="305" alt="image" /><br /><img src="https://github.com/user-attachments/assets/83fbea68-bbe1-42b4-8894-d036e9a33a09" width="437" height="305" alt="image" />

Ovu mogućnost je razvio [Denis Rouzaud](https://github.com/3nids)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="symbology-2" githubLink="https://github.com/qgis/QGIS/pull/67099" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Polja za brzo uključivanje i isključivanje sloja simbola
Dodaje polje za potvrdu uz sloj simbola radi brzog uključivanja i isključivanja, bez potrebe za pomeranjem do postavke pri dnu.

<img src="images/entries/838842d893a18c4bbdd5a5720e613c013a3800e1.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je [Švajcarska grupa korisnika QGIS-a](https://www.qgis.ch/fr/)

Ovu mogućnost je razvila [Celia Buira](https://github.com/CeliaBuira)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-annotations" >}}
## Напомене
{{<rich-box-start layoutClass="rounded" id="annotations-1" githubLink="https://github.com/qgis/QGIS/pull/67101" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Rotacija anotacija (treći deo): alatke karte koje uvažavaju rotaciju
Alatke anotacija sada uvažavaju rotaciju stavke, čime se dovršava rad izdvojen<br />iz \#66610 (posle \#67035 i \#67036).<br />`QgsMapToolSelectAnnotation` crta okvir izbora i njegove ručice<br />rotirane zajedno sa stavkom, a `QgsMapToolModifyAnnotation` postavlja<br />ručice temena na rotirane uglove i podržava promenu veličine rotirane stavke<br />prevlačenjem ručice. Suprotni ugao ostaje nepomičan na ekranu, a<br />nove granice stavke poravnate sa osama izvode se iz nerotirane dijagonale.<br />Za takvu promenu veličine dodata je nova operacija `QgsAnnotationItemEditOperationSetItemBounds`,<br />jer postojeća operacija `MoveNode` može postaviti samo jedan<br />ugao nerotiranih granica, što ne odgovara rezultatu promene veličine<br />rotirane stavke.<br />Dodati su testovi pomeranja stavke na rotiranom prikazu, njenog rotiranja i<br />promene veličine rotirane stavke.

<img src="images/entries/f32b672f11cfcedd9397c1ebf0e4a8068055277f.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Denis Rouzaud](https://github.com/3nids)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="annotations-2" githubLink="https://github.com/qgis/QGIS/pull/66713" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Podrška za poravnanje teksta anotacija duž linije
Omogućava postavljanje teksta na kraj ili sredinu linije za tip anotacije „tekst duž linije”.

Razvoj ove mogućnosti finansirao je North Road zahvaljujući SLYR-u

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-labelling" >}}
## Postavljanje oznaka
{{<rich-box-start layoutClass="rounded" id="labelling-1" githubLink="https://github.com/qgis/QGIS/pull/67437" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Vidljivo označavanje oznaka izabranih objekata
Oznake izabranih objekata iscrtavaju se sa baferom teksta u boji izbora sloja, pa je odmah jasno kom izabranom objektu pripadaju.<br />To je naročito korisno kada sloj prikazuje samo oznake, sa iscrtavačem bez simbola.

<img src="images/entries/bb5336507508e5e07f88a246c1f33682a7b02a34.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je LINZ

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="labelling-2" githubLink="https://github.com/qgis/QGIS/pull/66815" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Podrška za rotaciju horizontalnih linijskih oznaka
Omogućava zadavanje ugla rotacije oznaka u horizontalnom režimu postavljanja duž linije.

Razvoj ove mogućnosti finansirao je North Road zahvaljujući SLYR-u

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-rendering" >}}
## Приказивање
{{<rich-box-start layoutClass="rounded" id="rendering-1" githubLink="https://github.com/qgis/QGIS/pull/67112" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Poboljšanja kontrolera visine
Vidžet filtera visine sada se može koristiti bez otvaranja svojstava projekta:<br />visinski opseg zadaje se neposredno u vidžetu, preuzima se iz slojeva ako ga<br />projekat ne definiše, a prikazane vrednosti su zaokružene.<br /><img src="https://github.com/user-attachments/assets/f0bddbe5-8574-45b1-a803-b0df8d989e1f" width="926" height="665" alt="image" /><br />**Meni podešavanja**<br /><img src="https://github.com/user-attachments/assets/8a75ee0a-6a30-4060-87c7-b14f78a10727" width="695" height="112" alt="image" /><br />Meni podešavanja kontrolera visine sada je jedinstven panel, sličan<br />vremenskom kontroleru:
- **Granice**: kao kod vremenskog kontrolera, dugme određuje granice iz svih slojeva projekta ili trenutnog sloja.
- **Opseg**: vrednost se prikazuje i kada nije zaključana; sada se koristi dugme zaključavanja ili Enter
- **Obrni smer**.

Stavka *Isključi filter visine* ostaje.<br />**Zaokružene vrednosti**
- Granice izračunate iz slojeva zaokružuju se: `1234.5 - 3456.7` postaje `1200 - 3500`.
- Klizač pri prevlačenju prijanja uz zaokružene vrednosti, pa se klizač 0–1000 pomera u koracima od 10.
- Klizač prijanja i uz visine važne za slojeve karte kada su bliže od zaokružene vrednosti, pa se ručica i dalje može postaviti tačno na površinu sloja.

**Početne vrednosti**<br />Kada projekat nema sopstveni visinski opseg, kontroler počinje opsegom<br />izračunatim iz slojeva prikaza karte umesto proizvoljnog 0–100.<br />Visinski opseg rasterskog sloja sada se izračunava iz statistike kanala njegove<br />visinske površine, pa i rasteri doprinose stvarnim opsegom umesto ničim.<br />**Ispravke**
- Neobične vrednosti klizača kada se granice postave nakon zaključavanja opsega.
- Slojevi prikaza bez visinskih svojstava zanemaruju se, čime se uklanjaju upozorenja sa trake poruka

**API**
- `QgsMathUtils::roundingInterval()` vraća zaokruženi interval koji deli raspon vrednosti na zadati broj delova
- `QgsMathUtils::roundedRange()` proširuje opseg na zaokružene vrednosti.
- `QgsElevationUtils::calculateZRangeForLayers()` izračunava visinski opseg liste slojeva
- `QgsElevationControllerWidget::setMapCanvas()` daje vidžetu pripadajući prikaz karte. On daje sloj za stavku „Trenutni sloj”, a njegovi slojevi početne granice kada projekat nema visinski opseg.
- `QgsElevationControllerSettingsAction` sada je SIP_SKIP, mada je bio unutar @cond PRIVATE

Ovu mogućnost je razvio [Denis Rouzaud](https://github.com/3nids)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="rendering-2" githubLink="https://github.com/qgis/QGIS/pull/67486" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Iscrtavač vektorskog polja za rasterske slojeve
Pošto je kod vektorskog iscrtavanja mreže odvojen od slojeva mreže, konačno uvodimo `QgsRasterVectorFieldRenderer`, rasterski iscrtavač strelica, strujnica, tragova i strelica vetra kao kod slojeva mreže!<br />Postoje dva glavna režima generisanja vektora iz rastera:<br />**1. Dva odvojena kanala za X i Y komponente vektora**<br /><img src="https://github.com/user-attachments/assets/88cc24cf-3791-4515-9fa0-ea343c9b1a05" height="200" alt="image" /><br />**2. Jedan kanal sa celobrojno kodiranim stranama sveta**<br />(pogledajte https://github.com/qgis/QGIS/issues/67108#issuecomment-5340069908)<br />Vrednosti koje ne odgovaraju šemi kodiranja zanemaruju se.<br /><img src="https://github.com/user-attachments/assets/5706df59-1070-49d2-9483-b7db53935a95" height="200" alt="image" /><br />Posle izbora režima i potrebnih kanala ostatak interfejsa zajednički je za iscrtavače rastera i mreže.<br />**Primeri:**<br />**Strelice**<br /><img src="https://github.com/user-attachments/assets/26f9a85d-d7b4-4f1d-9a65-b4fedd230636" height="200" alt="image" /><br />**Strelice vetra**<br /><img src="https://github.com/user-attachments/assets/881b7a94-cd8d-40fc-b8b5-f3f26ae0d99e" height="200" alt="image" /><br />**Tragovi**<br /><img src="https://github.com/user-attachments/assets/13145387-2d88-4961-9b66-cc962843cb98" height="200" alt="image" />

Razvoj ove mogućnosti finansirali su [Hans van der Kwast i kampanja grupnog finansiranja](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-3d-features" >}}
## 3D mogućnosti
{{<rich-box-start layoutClass="rounded" id="3d-features-1" githubLink="https://github.com/qgis/QGIS/pull/66583" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Jednobojni tip neosvetljenog materijala
Ovaj materijal ne reaguje na svetla scene, dajući ravan jednobojni prikaz

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="3d-features-2" githubLink="https://github.com/qgis/QGIS/pull/67135" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Anotacije slika u 3D kartama
Proširena je postojeća podrška za markere i tekstualne anotacije u obliku 3D panoa. Sada se tako mogu prikazivati i slike.<br />Mogu biti nezavisne od pogleda, sa fiksnom veličinom kao markeri i tekst, ili imati perspektivno pravilnu veličinu, kao drugi 3D objekti kojima se približavate i udaljavate.<br />Veličina 3D panoa zadaje se ručno, tako da odgovara 3D karti umesto strogog praćenja 2D veličine

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="3d-features-3" githubLink="https://github.com/qgis/QGIS/pull/66981" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Vidžeti 3D simbolike: jednostavniji glavni i novi napredni panel
Ovime se sprovode ideje iz [PR 66112](https://github.com/qgis/QGIS/pull/66112):<br />Stari vidžeti 3D simbolike imali su previše informacija i parametara. Broj prikazanih opcija smanjen je njihovim premeštanjem na naprednu karticu. Tri glavne promene su:
- parametri 3D simbolike sada imaju dugme i meni za prelazak na napredna podešavanja
- parametri materijala: novi sažeti stil podrazumevano prikazuje manje parametara, a sve prikazuje na naprednoj kartici. Važi za linije, tačke i poligone.

**Vidžet tačaka**<br /><img src="https://github.com/user-attachments/assets/14f32b39-8b3a-4c89-b127-503d35e9af92" height="200" alt="points" /><br />**Vidžet linija**<br /><img src="https://github.com/user-attachments/assets/56703ca4-e776-4af2-bab5-ad6a9d19e5c3" height="200" alt="line" /><br />**Vidžet poligona**<br /><img src="https://github.com/user-attachments/assets/8bc76d99-074c-4d08-a843-a18bff5ab2ff" height="200" alt="polygon" /><br />**Napredni panel materijala**<br /><img src="https://github.com/user-attachments/assets/5725c506-d63e-4398-86ab-164bf3244905" height="200" alt="polygon-advanced" /><br />**Materijali**<br />**Gooch**<br /><img src="https://github.com/user-attachments/assets/9a9581f6-343f-487f-9800-75dce65fae4f" height="200" alt="gooch" /><br />**Metal**<br /><img src="https://github.com/user-attachments/assets/dde662b5-2bae-4c02-b9fa-7cd0e0ca38be" height="200" alt="metal" /><br />**Tekstura metala**<br /><img src="https://github.com/user-attachments/assets/b93bd4ce-b593-419c-9f0d-d60deb67bd9d" height="200" alt="metal texture" /><br />**Phong**<br /><img src="https://github.com/user-attachments/assets/3af9cb27-a06f-493e-9a73-03ff988581ee" height="200" alt="phong" /><br />**Fongova tekstura**<br /><img src="https://github.com/user-attachments/assets/3823281b-a926-4cf8-8246-e7c303db1ef2" height="200" alt="phong textured" /><br />**Jedna boja**<br /><img src="https://github.com/user-attachments/assets/4bee6f0f-b67d-42c2-a2ef-3cd79e0c8761" height="200" alt="single color" />

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="3d-features-4" githubLink="https://github.com/qgis/QGIS/pull/66112" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Pravljenje 3D simbolike iz 2D simbolike
Padajućoj listi 3D simbolike dodata je stavka „Iz 2D simbolike”. Pravi novu 3D simboliku iz 2D, zamenjujući postojeću ako postoji. Korisno je za brzo prenošenje 2D pravila i kategorija ili sličnih boja između prikaza.<br />Ako trenutni 2D stil nema 3D ekvivalent, stavka je isključena.<br />Na primer, 2D kategorizovani stil pravi 3D kategorizovani stil, kopira kategorije i pokušava da napravi 3D simbole iz odgovarajućih simbola.

Pošto svojstva 2D i 3D simbola ne odgovaraju savršeno, kopiraju se samo jednostavna svojstva:<br />\| 2D svojstvo \| 3D ekvivalent \|<br />\|-------------------\|-------------------------------------------------------------\|<br />\| Boja ispune \| QgsMaterialSettings::setColorsFromBase(fillColor) \|<br />\| Neprozirnost \| Neprozirnost \|<br />\| Veličina tačke \| Poluprečnik sfere \|<br />\| Veličina kvadrata \| Veličina kocke \|<br />\| Veličina trougla \| Dužina kupe / topRadius / BottomRadius \|<br />\| Stilovi zasnovani na pravilima \| Svako 2D pravilo postaje 3D pravilo sa preslikanim svojstvima \|<br />\| Kategorizovani stilovi \| Svaka 2D kategorija postaje 3D kategorija sa preslikanim svojstvima \|<br />**Kategorizovano**<br /><img src="https://github.com/user-attachments/assets/b9e92da6-e61b-4ac3-ae42-1eac897b27f5" height="200" alt="image" /><br />**Zasnovano na pravilima**<br /><img src="https://github.com/user-attachments/assets/ec827505-db52-401d-8b17-ba71d78413b5" height="200" alt="image" /><br />**Jedan simbol**<br /><img src="https://github.com/user-attachments/assets/8ee6fe47-3ed1-4932-a316-c19b744fe3a4" height="200" alt="image" />

Razvoj ove mogućnosti finansirao je Stadt Frankfurt am Main

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-print-layouts" >}}
## Rasporedi za štampu
{{<rich-box-start layoutClass="rounded" id="print-layouts-1" githubLink="https://github.com/qgis/QGIS/pull/67392" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Kontrola položaja jedinica razmernika u rasporedu
Umesto stalnog postavljanja jedinica posle poslednje oznake rastojanja, korisnici sada biraju tačan položaj.

Opcije su:
- Vertikalno centrirano uz razmernik, pre početka
- Vertikalno centrirano uz razmernik, posle kraja
- Tekst centriran iznad leve ivice razmernika
- Horizontalno centrirano iznad razmernika
- Tekst centriran iznad desne ivice razmernika
- Tekst centriran ispod leve ivice razmernika
- Horizontalno centrirano ispod razmernika
- Tekst centriran ispod desne ivice razmernika
- Pre prve oznake rastojanja
- Posle poslednje oznake rastojanja
- Na vrhu razmernika, posle prve podele
- Pre svake oznake rastojanja, kao deo njenog teksta
- Posle svake oznake rastojanja, kao deo njenog teksta

Može se izabrati više opcija radi potpuno prilagodljivog položaja oznake jedinice.

<img src="images/entries/6550fd668b4b0e152e475a754923f9e3f14d3a95.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je Švajcarska grupa korisnika QGIS-a

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-expressions" >}}
## Izrazi
{{<rich-box-start layoutClass="rounded" id="expressions-1" githubLink="https://github.com/qgis/QGIS/pull/66772" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Argument verzije za funkciju izraza uuid
Podrazumevano se prave UUID-ovi verzije 4. Novi argument 'version' omogućava drugu verziju; podržane su 4 i 7.

<img src="images/entries/9b70f25047c670d893e11706c039858845adcfce.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="expressions-2" githubLink="https://github.com/qgis/QGIS/pull/66714" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Opcioni uglovi skretanja za funkciju izraza extend
Ako su zadati, početni ili završni produžetak skreće za zadati ugao u stepenima u smeru kazaljke na satu.

<img src="images/entries/d23f87740e4c95b474779dac087339923c98e7fe.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je North Road zahvaljujući SLYR-u

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-digitising" >}}
## Digitalizacija
{{<rich-box-start layoutClass="rounded" id="digitising-1" githubLink="https://github.com/qgis/QGIS/pull/67028" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Dinamički pregled oznaka pri uređivanju vektorskih objekata
Za označene vektorske slojeve odmah se prikazuje dinamički pregled položaja oznaka tokom uređivanja geometrije.<br />Važi za alatke pomeranja, odstupanja, rotacije, skaliranja i pojednostavljivanja, a alatka temena sledi kasnije.<br />Napomene:
- Radi performansi se u pregledu ne izbegavaju prepreke i preklapanja, pa se konačan položaj može razlikovati ako druga oznaka smeta
- Pregled koristi istu logiku postavljanja kao mehanizam oznaka, pa su pravilno prikazani režimi, razmaci, ponavljanja, senke i drugo.
- Trenutni položaj oznake i dalje se vidi u pozadini, kao i trenutna geometrija objekta

<img src="images/entries/e556e99c1e7d3b4a28950c2c46cc11e46036a75f.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-data-management" >}}
## Upravljanje podacima
{{<rich-box-start layoutClass="rounded" id="data-management-1" githubLink="https://github.com/qgis/QGIS/pull/66462" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Podrška za GeoJSON profile (RFC7946 i osnovna podrška za JSON-FG/JSON-FG-PLUS)
Delimična implementacija https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-414-server-oapif-jsonfg-flatgeobuf.md<br />GeoJSON izvoz sada implementira četiri profila:
- Legacy: dosadašnje podrazumevano QGIS ponašanje, sa podrškom za CRS-ove različite od CRS84
- RFC7946: GeoJSON usklađen sa RFC7946
- JSON-FG: OGC Features and Geometries JSON, prvi deo: osnova http://www.opengis.net/def/profile/OGC/0/jsonfg
- JSON-FG-PLUS: OGC Features and Geometries JSON, prvi deo: osnova http://www.opengis.net/def/profile/OGC/0/jsonfg-plus

Podrazumevano ponašanje postojećeg JSON izvoza ne menja se, a novi profili omogućavaju izvoz `M` (mere) i `ZM` geometrija.<br />Rad je rezultat zajedničkog finansiranja:<br />QGIS Anwendergruppe Deutschland e.V. (QGIS-DE e.V.)<br />Gis3W<br />QTIBIA<br />Oslandia

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-2" githubLink="https://github.com/qgis/QGIS/pull/66545" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Uklanjanje DB Manager-a
U skladu sa [QEP 426](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-426-demote_dbmanager.md), DB Manager je zamenjen porukom koja obaveštava korisnike da instaliraju zamenski dodatak zajednice. Premešten je na https://github.com/qgis/db_manager_plugin/tree/main i prijavljen u repozitorijum [plugins.qgis.org](https://plugins.qgis.org/plugins/db_manager_community).

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-3" githubLink="https://github.com/qgis/QGIS/pull/68110" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Omogućeno čuvanje stila u bazi podataka pri uvozu sloja
Pri uvozu sloja u bazu podataka (PostgreSQL, Oracle ili MS SQL Server), nova opcija omogućava čuvanje trenutnog stila sloja u bazi zajedno sa uvezenim slojem. API je proširen i funkcijom za čuvanje stila jednog sloja kao stila drugog sloja u bazi podataka.

<img src="images/entries/9f44122bbbb369acbb0578216c2fddd5cb6c2263.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-4" githubLink="https://github.com/qgis/QGIS/pull/66246" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Označavanje polja sa pridruženim domenom u pregledaču
U panelu **Pregledač**, ikona polja sa pridruženim domenom polja sada je podvučena, pa se lako vidi koja polja kontroliše domen.

<img src="images/entries/4eab3a68aa0d45a741845a2f117ccfe4f95b725d.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-5" githubLink="https://github.com/qgis/QGIS/pull/67601" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Brisanje pregleda rastera pri brisanju PostGIS rastera
Pri brisanju rasterske tabele iz PostgreSQL baze sada se brišu i sve pripadajuće tabele pregleda rastera. Ako pregledi ne mogu da se obrišu, cela operacija se poništava, tako da raster ne ostane bez svojih pregleda, niti pregledi bez rastera.

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-forms-and-widgets" >}}
## Obrasci i vidžeti
{{<rich-box-start layoutClass="rounded" id="forms-and-widgets-1" githubLink="https://github.com/qgis/QGIS/pull/67963" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Mogućnosti uređivanja QML vidžeta obrasca atributa
QML vidžet ranije je prikazivao vrednosti zasnovane na izrazima, ali nije mogao menjati uređivani objekat.<br />U novoj verziji njegova scena pristupa osnovnim funkcijama obrasca atributa i reaguje na promene, poput ažuriranog currentFormFeature i stanja mogućnosti uređivanja obrasca.

<img src="images/entries/809c3ba2ac98fc44d543cf40a5ab0ed119fdea68.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je [Švajcarska grupa korisnika QGIS-a](https://www.qgis.ch/)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="forms-and-widgets-2" githubLink="https://github.com/qgis/QGIS/pull/66839" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Korišćenje vidžeta nabrajanja za polja koja kontroliše domen
Polja koja kontroliše domen polja sa kodiranim vrednostima sada se automatski podešavaju da koriste vidžet **Nabrajanje** umesto vidžeta **Mapa vrednosti**. Time vrednosti ponuđene u kombinovanom polju ostaju usklađene sa vrednostima čije čuvanje dobavljač podataka dozvoljava. Ranije su korisnici mogli bez upozorenja da menjaju podešavanja mape vrednosti, što je moglo dovesti do neuspešnog potvrđivanja izmena. Pored toga, sada se u kombinovanom polju može izabrati vrednost NULL ako je polje dozvoljava.

Razvoj ove mogućnosti finansirao je Ocean Winds

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-processing" >}}
## Обрада
{{<rich-box-start layoutClass="rounded" id="processing-1" githubLink="https://github.com/qgis/QGIS/pull/67464" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Opcioni „Obuhvati najvećeg zumiranja” za XYZ algoritme
Omogućava zadavanje podobuhvata pločica sa većim detaljima i većim nivoom zumiranja, radi više pločica u zanimljivijim oblastima.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-2" githubLink="https://github.com/qgis/QGIS/pull/67439" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Novi algoritam za GeoPackage rasterske XYZ pločice
Sličan postojećim XYZ algoritmima za MBTiles i direktorijum, ali podržava zapisivanje pločica u GeoPackage rasterski skup.<br />GPKG i direktorijumski algoritmi sada podržavaju i skupove pločica koji nisu Web Mercator, uz prilagođene matrice pločica.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-3" githubLink="https://github.com/qgis/QGIS/pull/67408" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### WebP kao format slike za generisanje XYZ pločica
Omogućava pravljenje pločica u WebP formatu.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-4" githubLink="https://github.com/qgis/QGIS/pull/67407" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Preskakanje praznih pločica u XYZ algoritmima
Ispravlja https://github.com/qgis/QGIS/issues/35174

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-5" githubLink="https://github.com/qgis/QGIS/pull/67389" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Izvorne verzije SAGA alatke „Mreža tokova i slivovi”
Dodata su dva izvorna algoritma neposredno preneta iz SAGA alatke „Mreža tokova i slivovi”:
- Mreža tokova i slivovi iz modela visina: objedinjena alatka kojoj je potreban samo digitalni model visina
- „Mreža tokova i slivovi iz više ulaza”: efikasnija verzija kada su smer toka i Štralerovi redovi već izračunati.

Izlazi su vektorski slivovi, tokovi i čvorišta.

Razvoj ove mogućnosti finansirali su [Hans van der Kwast i kampanja grupnog finansiranja](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-6" githubLink="https://github.com/qgis/QGIS/pull/67388" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Prenošenje SAGA alatki za D8 smer toka, povezanost i Štralerov red u izvorne algoritme obrade
- Dodat je izvorni algoritam „smer toka”, neposredno prenet iz izračunavanja smera toka SAGA alatke „Mreža tokova i slivovi”. Izdvojen je kao zasebna alatka obrade radi optimalne upotrebe u QGIS modelima i postupcima, za razliku od objedinjene SAGA implementacije.
- Dodat je izvorni algoritam „povezanost toka”, neposredno prenet iz odgovarajućeg dela SAGA alatke „Mreža tokova i slivovi”.
- Dodata su dva algoritma Štralerovog reda tokova iz modela visina, sa logikom prenetom iz SAGA alatke „Mreža tokova i slivovi”. Dostupne su verzije:
- „Štralerov red iz modela visina”: zahteva samo model visina i interno pravi mrežu smera toka
- „Štralerov red iz modela visina i smera toka”: zahteva model visina i unapred izračunat raster smera toka; efikasniji je kada smer toka već postoji.

Svi su izdvojeni kao zasebne alatke obrade radi optimalne upotrebe u QGIS modelima i postupcima, za razliku od objedinjene SAGA implementacije.

Razvoj ove mogućnosti finansirali su [Hans van der Kwast i kampanja grupnog finansiranja](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-7" githubLink="https://github.com/qgis/QGIS/pull/67352" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Prenošenje SAGA alatke uzvodne površine u izvorni algoritam
Dodata je izvorna verzija SAGA alatke uzvodne površine u dve varijante prilagođene QGIS-u:
- „Uzvodna površina (iz tačke)”: tačkasti ulazni parametar omogućava izračunavanje za jednu tačku
- „Uzvodna površina (iz sloja)”: ulazni tačkasti sloj omogućava izračunavanje objedinjene uzvodne doprinosne površine svih ciljnih tačaka

Ovo su GOTOVO potpuno neposredni prenosi SAGA alatki, prilagođeni performansama QGIS API-ja, osim metode višestrukog smera toka prema najvećem nizvodnom gradijentu. Njena SAGA implementacija ima grešku zbog koje sve izlazne ćelije imaju vrednost 1 ili 100. Ovde je to ispravljeno, pa metoda pravilno prati matematiku izvornog rada Qin i saradnika (2011). Problem je otkriven proverom prenosa pomoću Gemini-ja i poređenjem sa izvornim PDF radom. Autor je ručno proverio ispravku prema radu i potvrdio da JE ispravna i daje preciznije rezultate; pažljivo je opisana u QGIS izvornom kodu. Problem je prijavljen i SAGA projektu radi ispravke: https://sourceforge.net/p/saga-gis/bugs/337/

Razvoj ove mogućnosti finansirali su [Hans van der Kwast i kampanja grupnog finansiranja](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-8" githubLink="https://github.com/qgis/QGIS/pull/67285" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Izvorne SAGA alatke interpolacije splajnom tanke ploče
Neposredno preneta SAGA TPS interpolacija podeljena je u dva algoritma radi boljeg uklapanja u QGIS obradu.<br />„Interpolacija splajnom tanke ploče (globalno)” odgovara podrazumevanim SAGA postavkama, sa jednim<br />globalnim splajnom koji istovremeno prolazi kroz sve ulazne tačke. Pogodna je<br />samo za skupove sa manjim brojem tačaka.<br />„Interpolacija splajnom tanke ploče (lokalno)” odgovara lokalnom SAGA režimu sa najvećim rastojanjem pretrage. TPS se pravi za svaki piksel iz najbližih tačaka unutar tog rastojanja. Verzija je optimizovana za veoma velike tačkaste skupove.

Razvoj ove mogućnosti finansirali su [Hans van der Kwast i kampanja grupnog finansiranja](https://www.qwast-gis.com/l/crowdfunding-native-qgis-tools-for-hydrology/)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-9" githubLink="https://github.com/qgis/QGIS/pull/67117" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Automatsko dovršavanje u dizajneru modela
Prevlačenje je prošireno automatskim dovršavanjem. Pri prevlačenju pojavljuju se kontekstne alatke samo sa kompatibilnim algoritmima i parametrima.<br />To ubrzava i olakšava pravljenje modela, uz manje grešaka.<br />Nadahnuto je istom mogućnošću uređivača čvorova Blender-a i radi i obrnuto, automatskim izborom ulaznih parametara.<br />**Način rada**<br />Počnite da prevlačite priključak i pustite ga bilo gde na radnoj površini umesto na drugom priključku.<br />Prikazuju se samo algoritmi ili parametri kompatibilni sa tim priključkom.<br />Dodati algoritam automatski se povezuje sa prvim odgovarajućim priključkom.<br />Pri raskidanju veze iskačući meni se ne pojavljuje.

<img src="images/entries/50b46aecff18c5c50c048a3dd465af2b65e96aa0.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirala je [Švajcarska grupa korisnika QGIS-a](https://www.qgis.ch/fr/)

Ovu mogućnost je razvila [Celia Buira](https://github.com/CeliaBuira)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-10" githubLink="https://github.com/qgis/QGIS/pull/66851" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Opcije izbora profila za qgis_process
qgis_process sada se može pokrenuti sa određenim korisničkim profilom, istim opcijama kao QGIS Desktop. `--profile name` učitava postojeći imenovani profil, a `--profiles-path path` ili `-S` zadaje fasciklu direktorijuma `profiles`. Zakazano ili serversko izvršavanje tako koristi dodatke, skripte i postavke obrade podešene u Desktop-u bez menjanja podrazumevanog profila.<br />`qgis_process` je ranije uvek koristio podrazumevani profil i putanju, pa sadržaj drugih profila nije bio dostupan (#44783).<br />Dodate su Desktop opcije komandne linije `--profile <name>` i `--profiles-path <path>` (`-S`):
- `--profile` učitava postojeći imenovani profil iz fascikle profila.
- `--profiles-path` / `-S` zadaje fasciklu direktorijuma `profiles` i ima prednost nad `QGIS_CUSTOM_CONFIG_PATH`.
- Samo sa `--profiles-path` koristi se podrazumevani profil zapisan u `profiles.ini` tog korena.
- Bez opcije profila podrazumevani profil učitava se istim jedinstvenim pozivom `init()`.
- Nepostojeći imenovani `--profile` odbija se greškom i izlazom 1; prvo ga treba napraviti i podesiti u QGIS Desktop-u. Podrazumevani profil pravi se po potrebi, pa pokretanje bez `--profile` ne traži prethodno podešavanje.

Profil se određuje pre `QgsApplication::init()` i učitavanja dodataka, jer određuje lokacije postavki i dodataka. Prečice `--help`/`--version` i glavni parser koriste iste opcije: sa ispravnom vrednošću informativni upit radi i kada opcija profila ide prva, dok nedostajuća, prazna ili vrednost nalik opciji uvek daje grešku (izlaz 1). Ako se fascikla profila ne može napraviti, na primer jer putanja nije upisiva ili je običan fajl, prijavljuje se razlog umesto rada sa nepotpunim profilom.<br />Koriste se Desktop imena opcija i značenje putanja `QgsUserProfileManager`. Ne preuzima se ostatak Desktop pokretanja: globalna postavka `core/profilesPath`, migracija profila QGIS 3 u 4 i interaktivni izbor ostaju nepromenjeni i pripadaju samo Desktop-u.<br />Novi izvršni testovi (`test_qgsprocessexecutable_pt3.py`) proveravaju pomoć, otkrivanje skripti profila, izolaciju uključenih dodataka, izolaciju putanje i prednost nad `QGIS_CUSTOM_CONFIG_PATH`, podešeni podrazumevani profil, kratki oblik `-S`, neispravne i nedostajuće vrednosti, granicu `--`, redosled `--version`/`--help`, odbijanje nepoznatog profila bez pravljenja direktorijuma, pravljenje podrazumevanog profila po potrebi, JSON izlaz i putanje sa razmacima. Pokrenuti su lokalno na Linux-u; Windows i macOS pakovanja koriste `ENABLE_TESTS=OFF` i ne izvršavaju ih.<br />Nove korisničke CLI opcije zahtevaju odgovarajuće ažuriranje dokumentacije.<br />Ispravlja [\#44783](https://github.com/qgis/QGIS/issues/44783)

<img src="images/entries/cec932b434ad8dfc9bcf1d29c98950cdbcb9a65b.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [秀吉](https://github.com/thc1006)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-11" githubLink="https://github.com/qgis/QGIS/pull/66514" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### GEOS čišćenje pokrivača i odgovarajući algoritam obrade
QgsGeometry sada pruža GEOS čišćenje pokrivača, uz novi algoritam „Očisti pokrivač”. On uklanja preklapanja i zatvara male praznine u nesavršenom poligonskom skupu radi topološki ispravnog pokrivača.<br />Zahteva QGIS izgrađen sa GEOS verzijom najmanje 3.14.0.<br />Ispravlja https://github.com/qgis/QGIS/issues/66513.

<img src="images/entries/c368d862da4b53996c70ab2744dc52da1879290a.png" class="img-responsive img-rounded" />

Ovu mogućnost je razvio [Juho Ervasti](https://github.com/JuhoErvasti)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-application-and-project-options" >}}
## Opcije aplikacije i projekta
{{<rich-box-start layoutClass="rounded" id="application-and-project-options-1" githubLink="https://github.com/qgis/QGIS/pull/67476" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Više direktorijuma za šablone projekata
Sada se može zadati više direktorijuma šablona projekata, na primer timski skup i dodatni šabloni iz centralnog direktorijuma organizacije.<br />Podmeni pravljenja projekta iz šablona dostupan je ako postoji bar jedan šablon u nekom od direktorijuma.<br />Dodato je dugme trake alatki radi usklađenosti sa menijem.<br />Predložena je nova ikona šablona projekta: <img src="https://github.com/user-attachments/assets/4e371268-1d34-494e-b0b5-c2a340ca76f5" width="33" height="33" alt="image" /><br />Početni ekran prilagođen je prikazu direktorijuma kao odeljaka.

<img src="images/entries/4d462d93f23e7d7db0035cba30ad628ecbf72db2.png" class="img-responsive img-rounded" />

Razvoj ove mogućnosti finansirao je [Agence de l'eau Seine Normandie](https://www.eau-seine-normandie.fr/)

Ovu mogućnost je razvio [Jacky Volpes](https://github.com/Djedouas)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-profile-plots" >}}
## Grafikoni profila
{{<rich-box-start layoutClass="rounded" id="profile-plots-1" githubLink="https://github.com/qgis/QGIS/pull/67484" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Režim fiksne razmere za opsege visinskog profila u rasporedu
Raniji režim izričitog zadavanja najmanjeg i najvećeg rastojanja i visine sada se zove „Ručni opsezi”. Nova opcija „Fiksne razmere” omogućava zasebno zadavanje razmere za osu rastojanja i visine.<br />Opcija najmanje visine ostaje dostupna u režimu fiksnih razmera, pa osa može početi smislenom minimalnom vrednošću, a najveća visina odrediti se fiksnom razmerom.<br /><img src="https://github.com/user-attachments/assets/c7bfc858-9080-4d0c-9d6b-ff86f086fbba" width="367" height="174" alt="image" />

Razvoj ove mogućnosti finansirala je Švajcarska grupa korisnika QGIS-a

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-qgis-server" >}}
## QGIS Server
{{<rich-box-start layoutClass="rounded" id="qgis-server-1" githubLink="https://github.com/qgis/QGIS/pull/66762" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### JSON-FG i vreme u OAPIF-u QGIS Server-a
JSON-FG, JSON-FG-PLUS i RFC7946 dostupni su kao profili za OGC API for Features.<br />Dostupna je i dimenzija vremena prema specifikacijama:<br />https://docs.ogc.org/is/21-045r1/21-045r1.html#time<br />https://docs.ogc.org/is/23-058r2/23-058r2.html#\_primary_temporal_information<br />Rad je rezultat zajedničkog finansiranja:<br />QGIS Anwendergruppe Deutschland e.V. (QGIS-DE e.V.)<br />Gis3W<br />QTIBIA<br />Oslandia

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="qgis-server-2" githubLink="https://github.com/qgis/QGIS/pull/66495" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### QEP 414 — razna poboljšanja, uključujući šemu objekata
Radi podrške QGIS Server OAPIF formatima JSON-FG i FlatGeobuf iz [QEP 414](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-414-server-oapif-jsonfg-flatgeobuf.md), promene OGC API-ja uključuju:
- šemu, uključujući `x-ogc-role`, `format` i `type` za glavne vidžete
- reference, iz `RelationReference` i `ValueRelation`
- profile za reference
- punu CRS podršku u zahtevima i odgovorima, uključujući `storageCrs` i `storageCrsCoordinateEpoch` ako postoje
- dodatne kolone geometrije u Postgres-u, kao WKT transformisan u traženi CRS
- liste kodova za enumeracije i `ValueMap`
- nove klase usaglašenosti

Razvoj ove mogućnosti finansirali su [grupa korisnika Geogirafe / OPENGIS.ch](http://opengis.ch/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="qgis-server-3" githubLink="https://github.com/qgis/QGIS/pull/67343" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Podrazumevana vrednost vremenske dimenzije u WMS GetCapabilities
Parametar `default` pripada oznaci Dimension GetCapabilities i određuje vrednost kada je GetMap zahtev ne zadaje. Kao za vektorske slojeve, podrazumevani prikaz može biti najmanja ili najveća vrednost, zadata referentna vrednost ili „sve vrednosti”, što odgovara sadašnjem ponašanju bez upisane podrazumevane vrednosti.<br /><img src="https://github.com/user-attachments/assets/d91e42a0-a036-4a5d-b28c-f206f7814780" width="626" height="918" alt="default" /><br />**Detalj implementacije**<br />WmsDimensionInfo ponovo se koristi za grupe radi doslednosti sa vektorskim slojevima i mogućih budućih dimenzija grupa. Trenutno grupe mogu imati samo dimenziju "TIME".

Razvoj ove mogućnosti finansirao je Ressources Naturelles Canada

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-programmability" >}}
## Mogućnosti programiranja
{{<rich-box-start layoutClass="rounded" id="programmability-1" githubLink="https://github.com/qgis/QGIS/pull/67314" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Prenošenje SAGA indeksa ćelija rastera u novi QgsSortedRasterBlockIndex API
Pravi ravan indeks nad QgsRasterBlock, sortiran prema vrednostima ćelija.<br />Zasnovan je na SAGA indeksiranom CSG_Grid, često korišćenom u analizi terena.<br />Uključuje i prenos SAGA alatke „Grid Cell Index” kao izvornog algoritma indeksa ćelija rastera. On rangira važeće ćelije prema vrednosti i pravi mrežu u kojoj svaka ćelija sadrži indeks sortiranja od nule.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="programmability-2" githubLink="https://github.com/qgis/QGIS/pull/66910" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Uklanjanje zastarelih Processing WidgetWrapper potklasa
Sprovodi drugi korak https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-427-remove-deprecated-processing-gui-api.md.<br />Dodaci koji su koristili ove zastarele potklase moraju preći na C++ interfejs obrade, kako je opisano u QEP-u.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-notable-fixes" >}}
## Značajne ispravke
### Ispravke grešaka koje je uradio Alessandro Pasotti (QCooperative)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Ikona privremenog sloja u stablu može nedostajati na Windows-u | [\#67531](https://github.com/qgis/QGIS/issues/67531) | [PR \#67532](https://github.com/qgis/QGIS/pull/67532) | [PR \#67556](https://github.com/qgis/QGIS/pull/67556) |
| Pokušaj postavljanja komentara Postgres pogleda u pregledaču izaziva grešku | [\#67358](https://github.com/qgis/QGIS/issues/67358) | [PR \#67528](https://github.com/qgis/QGIS/pull/67528) | Не |
| Grupe transakcija: posle čuvanja izmena sloja više se ne može izaći iz uređivanja poništavanjem („no such savepoint”) | [\#67523](https://github.com/qgis/QGIS/issues/67523) | Problem izvornog GDAL-a [\#15294](https://github.com/OSGeo/gdal/issues/15294) | Није доступно |
| \[SQLite\]\[GPKG\] Tačke čuvanja ne uklanjaju se posle COMMIT | [\#15294](https://github.com/OSGeo/gdal/issues/15294) |  | Није доступно |
| \[REGRESIJA\] Učitavanje PostgreSQL baze u pregledaču znatno je sporije u QGIS 4.2 nego u 3.44 | [\#67454](https://github.com/qgis/QGIS/issues/67454) | [PR \#67585](https://github.com/qgis/QGIS/pull/67585) | Није доступно |
| Postgres prozori komentara tabela i projekata treba da prelamaju reči umesto horizontalnog pomeranja | [\#67357](https://github.com/qgis/QGIS/issues/67357) | [PR \#67594](https://github.com/qgis/QGIS/pull/67594) | Nije vredno |
| PostgreSQL: ne učitavaju se svi povezani stilovi sa slojem | [\#67181](https://github.com/qgis/QGIS/issues/67181) | [PR \#67619](https://github.com/qgis/QGIS/pull/67619) | Није доступно |
| Znak prelamanja reči oznake razmatra se nakon promene velikih i malih slova | [\#67501](https://github.com/qgis/QGIS/issues/67501) | [PR \#67767](https://github.com/qgis/QGIS/pull/67767/) | u toku |
| Objekat koji baza odbije smatra se sačuvanim i gubi se pri prebacivanju režima uređivanja | [\#67474](https://github.com/qgis/QGIS/issues/67474) | [PR \#67792](https://github.com/qgis/QGIS/pull/67792) | Treba uraditi |
| GDAL dobavljač: raster u GeoPackage-u sa rasterima i vektorima dobija CRS vektorskih slojeva ili ga nema, sa GDAL \>= 3.12 | [\#67777](https://github.com/qgis/QGIS/issues/67777) | [PR \#67783](https://github.com/qgis/QGIS/pull/67783) | Није доступно |
| QGIS Server WMS GetMap zastaje pri prikazu obrnutog poligona sa zrakastom ispunom i zamućenjem | [\#67142](https://github.com/qgis/QGIS/issues/67142) | Nije moguće ponoviti problem, zatvoreno |  |
| Objekat koji baza odbije smatra se sačuvanim i gubi se pri prebacivanju režima uređivanja | [\#67474](https://github.com/qgis/QGIS/issues/67474) | [PR \#67792](https://github.com/qgis/QGIS/pull/67792) |  |
| Dodavanje novog objekta kroz tabelu atributa praznog sloja ruši QGIS | [\#65025](https://github.com/qgis/QGIS/issues/65025) | [PR \#67816](https://github.com/qgis/QGIS/pull/67816) Superceeded by Nyall's solution) |  |
| WMS GetCapabilities ne uspeva uz „Decompression failed” za velike dokumente (Qt6 decompressedSafetyCheckThreshold) | [\#66979](https://github.com/qgis/QGIS/issues/66979) | [PR \#67831](https://github.com/qgis/QGIS/pull/67831) | Није доступно |
| WMS GetCapabilities ne uspeva sa gzip kodiranim odgovorom (QGIS 4.0 / Qt6) | [\#65418](https://github.com/qgis/QGIS/issues/65418) | [PR \#67854](https://github.com/qgis/QGIS/pull/67854) | Није доступно |
| Tabela boja zanemaruje se ako uz TIFF sliku postoji XML fajl sa tabelom atributa | [\#62579](https://github.com/qgis/QGIS/issues/62579) | [PR \#67875](https://github.com/qgis/QGIS/pull/67875) | Није доступно |
| WFS GetFeature ne uspeva uz „Decompression failed” za velike gzip odgovore (Qt6 decompressedSafetyCheckThreshold), bez mogućnosti isključivanja provere za WFS veze | [\#67970](https://github.com/qgis/QGIS/issues/67970) | [PR \#68010](https://github.com/qgis/QGIS/pull/68010) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Ispravke grešaka koje je uradio Julien Cabieces (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| QGIS4 prilagođavanje ne radi | [\#67530](https://github.com/qgis/QGIS/issues/67530) | [PR \#67544](https://github.com/qgis/QGIS/pull/67544) | Није доступно |
| Rasterski kalkulator u 3.44 LTR daje pogrešne rezultate | [\#67457](https://github.com/qgis/QGIS/issues/67457) | [PR \#67545](https://github.com/qgis/QGIS/pull/67545) | [PR \#67562](https://github.com/qgis/QGIS/pull/67562) |
| Statusna traka nestaje čim se uključi prilagođavanje interfejsa | [\#67590](https://github.com/qgis/QGIS/issues/67590) | [PR \#67660](https://github.com/qgis/QGIS/pull/67660) | Није доступно |
| Nedostaju naslovi stavke prilagođavanja | Neprijavljeno | [PR \#67662](https://github.com/qgis/QGIS/pull/67662) | Није доступно |
| Korisnički obeleživači ne prenose se u QGIS 4 | [\#67583](https://github.com/qgis/QGIS/issues/67583) | [PR \#67667](https://github.com/qgis/QGIS/pull/67667) | Није доступно |
| Migracija QGIS 3 -\> QGIS 4: pri prvom pokretanju interfejs je na jeziku sistema umesto korisnički podešenog jezika | [\#65237](https://github.com/qgis/QGIS/issues/65237) | [PR \#67667](https://github.com/qgis/QGIS/pull/67667) | Није доступно |
| Migracija QGIS 3 -\> QGIS 4: putanje iz QGIS3.ini ne obrađuju se pravilno pri prenosu u QGIS4.ini | [\#65238](https://github.com/qgis/QGIS/issues/65238) | [PR \#67776](https://github.com/qgis/QGIS/pull/67776) | Није доступно |
| Migracija QGIS 3 -\> QGIS 4: pri pokretanju sa --profiles-path i --profile, QGIS3.ini se ne kopira, već se pravi nov QGIS4.ini | [\#65239](https://github.com/qgis/QGIS/issues/65239) | Neće biti ispravljeno |  |
| Ispravka prevlačenja u dijalogu prilagođavanja | [\#67968](https://github.com/qgis/QGIS/issues/67968) | [PR \#67709](https://github.com/qgis/QGIS/pull/67709) | Није доступно |
| pluginManagerInterface().pluginMetadata() vraća prazno ili grešku ako upravljač dodacima nikada nije otvoren | [\#67291](https://github.com/qgis/QGIS/issues/67291) | [PR \#67785](https://github.com/qgis/QGIS/pull/67785) | [PR \#67985](https://github.com/qgis/QGIS/pull/67985) |
| Dodavanje promenljive rasporeda ne označava projekat kao izmenjen | [\#67261](https://github.com/qgis/QGIS/issues/67261) | [PR \#67789](https://github.com/qgis/QGIS/pull/67789) | [PR \#68004](https://github.com/qgis/QGIS/pull/68004) |
| Izmena zamene definisane podacima u rasporedu ne označava projekat kao izmenjen | [\#67262](https://github.com/qgis/QGIS/issues/67262) | [PR \#67804](https://github.com/qgis/QGIS/pull/67804) | [PR \#67984](https://github.com/qgis/QGIS/pull/67984) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Ispravke grešaka koje je uradio Jean Felder (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Filtriranje objekata WFS sloja daje grešku u QGIS 4.2 | [\#67715](https://github.com/qgis/QGIS/issues/67715) | [PR \#67813](https://github.com/qgis/QGIS/pull/67813) | Није доступно |
| Problem TIN interpolacije sa prelomnim i strukturnim linijama | [\#66429](https://github.com/qgis/QGIS/issues/66429) | [PR \#67815](https://github.com/qgis/QGIS/pull/67815) | Није доступно |
| Greška font markera u prozoru visinskog profila | [\#65865](https://github.com/qgis/QGIS/issues/65865) | [PR \#67818](https://github.com/qgis/QGIS/pull/67818) | Није доступно |
| DXF izvoz zapisuje MTEXT kodiran kao UTF-8, a prijavljuje ANSI_949 kada je izabrano CP949 | [\#67573](https://github.com/qgis/QGIS/issues/67573) | [PR \#67827](https://github.com/qgis/QGIS/pull/67827) | Није доступно |
| Pogrešna nan provera u QgsBox3D::isNull | Neprijavljeno | [PR \#67852](https://github.com/qgis/QGIS/pull/67852) | [PR \#67876](https://github.com/qgis/QGIS/pull/67876) |
| Visinski profil ne prepoznaje simbole zasnovane na pravilima | [\#56035](https://github.com/qgis/QGIS/issues/56035) | [PR \#67855](https://github.com/qgis/QGIS/pull/67855) | Treba uraditi |
| Visinski profil rasterskog modela visina deluje pomereno | [\#58236](https://github.com/qgis/QGIS/issues/58236) | [PR \#67859](https://github.com/qgis/QGIS/pull/67859) | [PR \#67883](https://github.com/qgis/QGIS/pull/67883) |
| Visinski profil: postavka neprekidne površine više ne radi sa vektorskim podacima | [\#64302](https://github.com/qgis/QGIS/issues/64302) | [PR \#67864](https://github.com/qgis/QGIS/pull/67864) | Није доступно |
| Opcija neprekidne površine više ne radi u QGIS 3.38.1 | [\#58393](https://github.com/qgis/QGIS/issues/58393) | Nije moguće ponoviti problem, zatvoreno |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jean Felder (Oslandia)](https://oslandia.com/en/)
### Ispravke grešaka koje je uradio Loïc Bartoletti (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Ispravka izgradnje sa LazPerf i Spatialindex | nije prijavljeno na GitHub-u, zakrpe sa FreeBSD-a | [PR \#67780](https://github.com/qgis/QGIS/pull/67780) | Није доступно |
| Ispravka zakošavanja i zaobljavanja | [\#67344](https://github.com/qgis/QGIS/issues/67344) | [PR \#67882](https://github.com/qgis/QGIS/pull/67882) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Loïc Bartoletti (Oslandia)](https://oslandia.com/en/)
### Ispravke grešaka koje je uradio Germán Carrillo (OPENGIS.ch)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Prilagođavanje test_core_expression za GEOS 3.15 | Neprijavljeno | [PR \#67592](https://github.com/qgis/QGIS/pull/67592) | Није доступно |
| GEOS 3.15: deljenje kolekcija razlaže kolekciju | [\#67478](https://github.com/qgis/QGIS/issues/67478) | [PR \#67650](https://github.com/qgis/QGIS/pull/67650) | Није доступно |
| \[GEOS\] Ispravka 'ZM' pri pretvaranju QGIS-GEOS-QGIS | Neprijavljeno | [PR \#67747](https://github.com/qgis/QGIS/pull/67747) | Није доступно |
| Gubitak M vrednosti pri deljenju objekata | [\#40796](https://github.com/qgis/QGIS/issues/40796) | [PR \#67798](https://github.com/qgis/QGIS/pull/67798) | Није доступно |
| Izgradnja master-a ne uspeva sa razvojnom verzijom GEOS-a | [\#67886](https://github.com/qgis/QGIS/issues/67886) | [PR \#67926](https://github.com/qgis/QGIS/pull/67926) | Није доступно |
| Kružni dijagram ne radi u verziji 3.34.9-Prizren | [\#62904](https://github.com/qgis/QGIS/issues/62904) | Nije greška | Није доступно |
| Podrška za Z/M geometrije u WFS klijentu | [\#57692](https://github.com/qgis/QGIS/issues/57692) | Već ispravljeno | Није доступно |
| Različite podrazumevane M vrednosti zavisno od funkcije | [\#27792](https://github.com/qgis/QGIS/issues/27792) | Već ispravljeno | Није доступно |
| Visinski profil / QGIS 4: QgsPluginLayer ne prikazuje se kada su drugi slojevi vidljivi | [\#66965](https://github.com/qgis/QGIS/issues/66965) | [PR \#67967](https://github.com/qgis/QGIS/pull/67967) | Није доступно |
| Brojanje objekata koji prolaze kroz model | [\#15085](https://github.com/qgis/QGIS/issues/15085) | Već ispravljeno | Није доступно |
| Pad pri deljenju CurvePolygon u QGIS master-u | [\#68203](https://github.com/qgis/QGIS/issues/68203) | [PR \#68220](https://github.com/qgis/QGIS/pull/68220) | Није доступно |
| Spajanje CurvedPolygon pretvara prave lukove u segmente u QGIS-u | [\#60961](https://github.com/qgis/QGIS/issues/60961) | Već ispravljeno | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Germán Carrillo (OPENGIS.ch)](https://opengis.ch/)
### Ispravke grešaka koje je uradio Alexander Bruy (QCooperative)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Izvoz u GeoParquet neprimetno zapisuje 0 objekata: dijalog „Sačuvaj kao” ograničava COMPRESSION_LEVEL sa podrazumevanog -1 na 0, što je nevažeće za SNAPPY kodek (GDAL 3.12) | [\#66822](https://github.com/qgis/QGIS/issues/66822) | Već ispravljeno |  |
| Greška i veoma dugo izvršavanje qgis:tilesxyzdirectory u QGIS 3.34.15-Prizren „Prizren” (386f2583a69) | [\#60526](https://github.com/qgis/QGIS/issues/60526) | Već ispravljeno |  |
| Greška histograma rastera | [\#38298](https://github.com/qgis/QGIS/issues/38298) | Nije moguće ponoviti problem, zatvoreno |  |
| \[Obrada\] „Rastojanje do najbližeg čvorišta” (native:distancetonearesthub) ne uspeva ako oba izlaza nisu zadata, iako su oba opciona | [\#67548](https://github.com/qgis/QGIS/issues/67548) | [PR \#67549](https://github.com/qgis/QGIS/pull/67549) | [PR \#67551](https://github.com/qgis/QGIS/pull/67551) |
| Algoritam konkavnog omotača daje pogrešan izlaz | [\#54561](https://github.com/qgis/QGIS/issues/54561) | Već ispravljeno |  |
| Vremenska zona zanemaruje se pri listanju stilova sačuvanih u GeoPackage-u | Neprijavljeno | [PR \#67554](https://github.com/qgis/QGIS/pull/67554) | [PR \#67579](https://github.com/qgis/QGIS/pull/67579) |
| Duplirani stilovi pri listanju stilova u GeoPackage-u | Neprijavljeno | [PR \#67577](https://github.com/qgis/QGIS/pull/67577) | [PR \#67604](https://github.com/qgis/QGIS/pull/67604) |
| Pogrešno iscrtavanje stranice pomoći u postavkama GDAL opcija pravljenja | [\#47433](https://github.com/qgis/QGIS/issues/47433) | [PR \#67588](https://github.com/qgis/QGIS/pull/67588) | Није доступно |
| Senka u oblasti histograma rastera može zbuniti | [\#41113](https://github.com/qgis/QGIS/issues/41113) | [PR \#67614](https://github.com/qgis/QGIS/pull/67614) | Није доступно |
| SensorThings dobavljač čita HTTP zaglavlja iz pogrešnog odeljka postavki | Neprijavljeno | [PR \#67639](https://github.com/qgis/QGIS/pull/67639) | [PR \#67679](https://github.com/qgis/QGIS/pull/67679) |
| QGIS više ne nalazi stilove sačuvane unutar GeoPackage-a | [\#58467](https://github.com/qgis/QGIS/issues/58467) | [PR \#67607](https://github.com/qgis/QGIS/pull/67607) | [PR \#67846](https://github.com/qgis/QGIS/pull/67846) |
| Nije moguće raščlaniti XML vektorskih pločica generisan u QGIS 3 | [\#65477](https://github.com/qgis/QGIS/issues/65477) | [PR \#67647](https://github.com/qgis/QGIS/pull/67647) | [PR \#67680](https://github.com/qgis/QGIS/pull/67680) |
| Ažuriranje metode minimuma/maksimuma jednog rasterskog kanala ne ažurira stvarne vrednosti | [\#26593](https://github.com/qgis/QGIS/issues/26593) | [PR \#67666](https://github.com/qgis/QGIS/pull/67666) | Није доступно |
| Dnevnik qgis.testing.start_app() ne daje izlaz od QGIS 4.0: QgsMessageLog.messageReceived(message, tag, level) nikada se ne emituje | [\#67668](https://github.com/qgis/QGIS/issues/67668) | [PR \#67670](https://github.com/qgis/QGIS/pull/67670) | Није доступно |
| Dugmad alatki sa iskačućim menijima nedostaju u menijima viška stavki | [\#58641](https://github.com/qgis/QGIS/issues/58641) | [PR \#67690](https://github.com/qgis/QGIS/pull/67690) | Није доступно |
| WCS GetCoverage — problem GRIDORIGIN i GRIDOFFSETS sa CRS-om širina/dužina (EPSG:4326 i EPSG:4617) | [\#59445](https://github.com/qgis/QGIS/issues/59445) | [PR \#67760](https://github.com/qgis/QGIS/pull/67760) | [PR \#67781](https://github.com/qgis/QGIS/pull/67781) |
| Uklanjanje QTEST_DISABLE_KEYPAD_NAVIGATION iz testova radi ispravke izgradnje na Qt 6.12 | Neprijavljeno | [PR \#67763](https://github.com/qgis/QGIS/pull/67763) | Није доступно |
| Zonalna statistika radi samo sa shapefile fajlovima | [\#46602](https://github.com/qgis/QGIS/issues/46602) | [PR \#67765](https://github.com/qgis/QGIS/pull/67765) | [PR \#67850](https://github.com/qgis/QGIS/pull/67850) |
| Upozorenje o zastarelosti u GPX dobavljaču | Neprijavljeno | [PR \#67782](https://github.com/qgis/QGIS/pull/67782) | Није доступно |
| WCS slojevi sa upitnim tekstom gube parametar upita pri pozivu metode GetCoverage | [\#52842](https://github.com/qgis/QGIS/issues/52842) | [PR \#67811](https://github.com/qgis/QGIS/pull/67811) | [PR \#67851](https://github.com/qgis/QGIS/pull/67851) |
| XYZ pločice iz lokalnih fajlova više ne rade u seriji 4.X | [\#66518](https://github.com/qgis/QGIS/issues/66518) | [PR \#67879](https://github.com/qgis/QGIS/pull/67879) | Није доступно |
| Simetrična klasifikacija u gradiranom simbolu ne može se isključiti | [\#65853](https://github.com/qgis/QGIS/issues/65853) | [PR \#67902](https://github.com/qgis/QGIS/pull/67902) | [PR \#67947](https://github.com/qgis/QGIS/pull/67947) |
| QGIS ne koristi TRANSPARENT=FALSE koji WMS prijavljuje u mogućnostima | [\#42951](https://github.com/qgis/QGIS/issues/42951) | Nije moguće ponoviti problem, zatvoreno |  |
| Grafikoni rasporeda: samo prvi preliv boja koristi se za sve serije kružnog dijagrama | [\#67159](https://github.com/qgis/QGIS/issues/67159) | [PR \#67954](https://github.com/qgis/QGIS/pull/67954) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Ispravke grešaka koje je uradila Celia Buira (OPENGIS.ch)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Sprečavanje da više prozora dizajnera modela prepiše izmene modela | Neprijavljeno | [PR \#68000](https://github.com/qgis/QGIS/pull/68000) |  |
| Prikaz izlaznih slojeva iz dizajnera modela ne radi ako je na vektorski sloj primenjen prostorni indeks | [\#67743](https://github.com/qgis/QGIS/issues/67743) | [PR \#68076](https://github.com/qgis/QGIS/pull/68076) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvila [Celia Buira (OPENGIS.ch)](http://opengis.ch/)
### Ispravke grešaka koje je uradio Stefanos Natsis (Lutra Consulting)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Zaštita od zapisivanja van granica u array_insert | Neprijavljeno | [PR \#67888](https://github.com/qgis/QGIS/pull/67888) | Није доступно |
| Ispravka identifikacije i isticanja tačaka oblaka u 3D prikazima sa različitim CRS-om | Neprijavljeno | [PR \#67990](https://github.com/qgis/QGIS/pull/67990) | Не |
| Obezbeđivanje da stranica upravljača stilovima ne bude prva za slojeve oblaka tačaka | Neprijavljeno | [PR \#67991](https://github.com/qgis/QGIS/pull/67991) | Није доступно |
| Ispravka VPC oznaka kada se CRS sloja razlikuje od CRS-a karte | Neprijavljeno | [PR \#68009](https://github.com/qgis/QGIS/pull/68009) | Не |
| Ispravka uređivanja oblaka tačaka kada se CRS sloja i karte razlikuju | Neprijavljeno | [PR \#68015](https://github.com/qgis/QGIS/pull/68015) | Не |
| Ispravka globalnog senčenja karte pri pokretanju novog projekta | Neprijavljeno | [PR \#68021](https://github.com/qgis/QGIS/pull/68021) | [PR \#68047](https://github.com/qgis/QGIS/pull/68047) |
| Nije moguće otkazati pomeranje stavki anotacija | [\#66701](https://github.com/qgis/QGIS/issues/66701) | [PR \#68028](https://github.com/qgis/QGIS/pull/68028) | Није доступно |
| Navigacija tastaturom na početnom ekranu | [\#64891](https://github.com/qgis/QGIS/issues/64891) | [PR \#68070](https://github.com/qgis/QGIS/pull/68070) | Није доступно |
| Skrivanje početnog ekrana pri kliku na novi projekat | Neprijavljeno | [PR \#68071](https://github.com/qgis/QGIS/pull/68071) | Није доступно |
| Dodavanje sloja sa prilagođenim QgsRasterDataProvider ruši QGIS | [\#59284](https://github.com/qgis/QGIS/issues/59284) | [PR \#68101](https://github.com/qgis/QGIS/pull/68101) | Не |
| Stablo slojeva visinskog profila: prevučeni sloj pojavljuje se dvaput | [\#64957](https://github.com/qgis/QGIS/issues/64957) | [PR \#68104](https://github.com/qgis/QGIS/pull/68104) | Не |
| Ispravka čitanja van granica u implementaciji Levenštajnovog rastojanja | Neprijavljeno | [PR \#68130](https://github.com/qgis/QGIS/pull/68130) | [PR \#68199](https://github.com/qgis/QGIS/pull/68199) |
| Početna stranica: nije moguće otvoriti prazan projekat kada QGIS podrazumevano pokreće skorašnji projekat | [\#68121](https://github.com/qgis/QGIS/issues/68121) | [PR \#68139](https://github.com/qgis/QGIS/pull/68139) | Није доступно |
| Aktivirana provera assert pri odustajanju od brisanja atributa korišćenog za sortiranje | [\#68157](https://github.com/qgis/QGIS/issues/68157) | [PR \#68158](https://github.com/qgis/QGIS/pull/68158) | Не |
| Podrazumevani stilovi nisu dostupni | [\#68160](https://github.com/qgis/QGIS/issues/68160) | [PR \#68164](https://github.com/qgis/QGIS/pull/68164) | Није доступно |
| Unapred izabrati http/https/ftp pri dodavanju podataka protokolom | Neprijavljeno | [PR \#68167](https://github.com/qgis/QGIS/pull/68167) | Не |
| .slpk I3S mreže ne rade sa QGIS4 | [\#66100](https://github.com/qgis/QGIS/issues/66100) | [PR \#68185](https://github.com/qgis/QGIS/pull/68185) | Не |
| Ispravka iscrtavanja I3S slojeva sa definisanim i3s-scale_x/y | [\#66100](https://github.com/qgis/QGIS/issues/66100) | [PR \#68187](https://github.com/qgis/QGIS/pull/68187) | Не |
| Ispravka Qt upozorenja o roditelju podmenija | Neprijavljeno | [PR \#68188](https://github.com/qgis/QGIS/pull/68188) | Не |
| Filter dobavljača CSV/razgraničenog teksta vraća nula objekata kada ime kolone sadrži razmak | [\#68189](https://github.com/qgis/QGIS/issues/68189) | [PR \#68194](https://github.com/qgis/QGIS/pull/68194) | Не |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Ispravke grešaka koje je uradio Jan Caha (Lutra Consulting)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Obrada QgsInterval u izrazima za PG drajver | [\#62577](https://github.com/qgis/QGIS/issues/62577) | [PR \#68066](https://github.com/qgis/QGIS/pull/68066) |  |
| Ne procenjivati obuhvat za TopoGeometry | [\#60593](https://github.com/qgis/QGIS/issues/60593) | [PR \#68057](https://github.com/qgis/QGIS/pull/68057) |  |
| Ispravka mogućeg dugog učitavanja šema sa QGIS projektima u pregledaču | [\#66990](https://github.com/qgis/QGIS/issues/66990) | [PR \#68052](https://github.com/qgis/QGIS/pull/68052) |  |
| Problemi vidžeta za 3D uređivanje oblaka tačaka | Neprijavljeno | [PR \#68020](https://github.com/qgis/QGIS/pull/68020) |  |
| Algoritam izgradnje virtuelnog oblaka tačaka treba da podržava samo VPC i VPZ | Neprijavljeno | [PR \#68005](https://github.com/qgis/QGIS/pull/68005) |  |
| Broj objekata ELSE pravila u iscrtavaču zasnovanom na pravilima | [\#27893](https://github.com/qgis/QGIS/issues/27893) | [PR \#67989](https://github.com/qgis/QGIS/pull/67989) |  |
| Dodavanje -cwhere za gdalwarp pri odsecanju rastera vektorskim slojem sa filterom objekata | [\#67383](https://github.com/qgis/QGIS/issues/67383) | [PR \#67928](https://github.com/qgis/QGIS/pull/67928) |  |
| gdal_connection_details_from_layer() za GDAL/OGR izvore sa vsiPrefix | [\#61144](https://github.com/qgis/QGIS/issues/61144) | [PR \#67823](https://github.com/qgis/QGIS/pull/67823) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jan Caha (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Ispravke grešaka koje je uradio Nyall Dawson (North Road)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.44 (GitHub) |
| --- | --- | --- | --- |
| Ispravka pada pri označavanju | [\#68210](https://github.com/qgis/QGIS/issues/68210) | [PR \#68234](https://github.com/qgis/QGIS/pull/68234) | [PR \#68247](https://github.com/qgis/QGIS/pull/68247) |
| Ispravka pada pri dodavanju polja praznoj tabeli kroz tabelu atributa |  | [PR \#68146](https://github.com/qgis/QGIS/pull/68146) |  |
| Uklanjanje nebezbedne logike imena Postgres sloja |  | [PR \#68145](https://github.com/qgis/QGIS/pull/68145) |  |
| Ispravka pada pri nalepljivanju stavki u novi prazan model | [\#68100](https://github.com/qgis/QGIS/issues/68100) | [PR \#68143](https://github.com/qgis/QGIS/pull/68143) |  |
| Ispravka pada pri zatvaranju projekta dok je otvoren dijalog novog objekta |  | [PR \#68112](https://github.com/qgis/QGIS/pull/68112) |  |
| Ispravka preklopljenih vidžeta u dijalogu 3D podešavanja |  | [PR \#68111](https://github.com/qgis/QGIS/pull/68111) |  |
| \[AFS\] Obrada razlika u velikim i malim slovima imena objekata između servisa i JSON-a | [\#67979](https://github.com/qgis/QGIS/issues/67979) | [PR \#67983](https://github.com/qgis/QGIS/pull/67983) |  |
| Ispravka neuspešnih testova — ne ažurirati projekat pri postavljanju početnog stanja vidžeta prijanjanja iz projekta |  | [PR \#67956](https://github.com/qgis/QGIS/pull/67956) |  |
| Sprečavanje rekurzije pri uređivanju kolona |  | [PR \#67949](https://github.com/qgis/QGIS/pull/67949) |  |
| Ispravka zastoja pri iscrtavanju oznaka sa ogromnim uglovima | [\#67885](https://github.com/qgis/QGIS/issues/67885) | [PR \#67913](https://github.com/qgis/QGIS/pull/67913) | [PR \#67948](https://github.com/qgis/QGIS/pull/67948) |
| Efikasnije učitavanje starih projekata sa ispravkom font markera — \#67914 | [\#67901](https://github.com/qgis/QGIS/issues/67901) | [PR \#67914](https://github.com/qgis/QGIS/pull/67914) |  |
| Ispravka nedostajućeg broja objekata modela po završetku izvršavanja | [\#67874](https://github.com/qgis/QGIS/issues/67874) | [PR \#67896](https://github.com/qgis/QGIS/pull/67896) |  |
| Ispravka curenja QCompleter objekata — \#67894 |  | [PR \#67894](https://github.com/qgis/QGIS/pull/67894) |  |
| Ubrzavanje like izraza |  | [PR \#67871](https://github.com/qgis/QGIS/pull/67871) |  |
| Ispravka curenja memorije u QgsAttributesFormLayoutModel |  | [PR \#67870](https://github.com/qgis/QGIS/pull/67870) |  |
| Ubrzavanje funkcije unaccent i vraćanje upotrebe u pretragama |  | [PR \#67868](https://github.com/qgis/QGIS/pull/67868) |  |
| Ispravke problema modela tabele atributa | [\#65025](https://github.com/qgis/QGIS/issues/65025) | [PR \#67856](https://github.com/qgis/QGIS/pull/67856) |  |
| Vidžeti za izbor vremenske zone i QDateTime sa izričitom zonom | [\#67496](https://github.com/qgis/QGIS/issues/67496) | [PR \#67820](https://github.com/qgis/QGIS/pull/67820) |  |
| Ispravka selektivnog maskiranja sa neprozirnošću i režimima stapanja | [\#49488](https://github.com/qgis/QGIS/issues/49488) | [PR \#67810](https://github.com/qgis/QGIS/pull/67810) |  |
| Ispravka manjih curenja memorije |  | [PR \#67808](https://github.com/qgis/QGIS/pull/67808) |  |
| Ispravka curenja pri raščlanjivanju izraza |  | [PR \#67806](https://github.com/qgis/QGIS/pull/67806) |  |
| Znatno ubrzavanje paralelnog iscrtavanja projekata sa mnogo izraza | [\#67718](https://github.com/qgis/QGIS/issues/67718) | [PR \#67771](https://github.com/qgis/QGIS/pull/67771) |  |
| Ispravka curenja objekata bez roditelja |  | [PR \#67770](https://github.com/qgis/QGIS/pull/67770) |  |
| Ispravka curenja QgsVersionInfo na početnom ekranu |  | [PR \#67677](https://github.com/qgis/QGIS/pull/67677) |  |
| Ispravka curenja QSettings lokalnog za nit |  | [PR \#67676](https://github.com/qgis/QGIS/pull/67676) |  |
| Pri promeni rastera u jednokanalni pseudokolor koristiti podrazumevani preliv boja |  | [PR \#67674](https://github.com/qgis/QGIS/pull/67674) |  |
| \[MSSQL\] Ispravka obrade SRID-a |  | [PR \#67653](https://github.com/qgis/QGIS/pull/67653) | [PR \#67673](https://github.com/qgis/QGIS/pull/67673) |
| Ispravka pada pri grupisanju stavki rasporeda | [\#61702](https://github.com/qgis/QGIS/issues/61702) | [PR \#67661](https://github.com/qgis/QGIS/pull/67661) |  |
| Ispravka pada pri otvaranju kontekstnog menija slojeva pregledača koji nisu iz baze |  | [PR \#67658](https://github.com/qgis/QGIS/pull/67658) |  |
| Ispravka roditeljskog vlasništva nad QObject podređenim objektima sloja karte |  | [PR \#67656](https://github.com/qgis/QGIS/pull/67656) |  |
| \[MSSQL\] Ispravka gubitka srid/wkbtype tokom inicijalizacije | [PR \#67672](https://github.com/qgis/QGIS/pull/67672) | [PR \#67654](https://github.com/qgis/QGIS/pull/67654) |  |
| Ispravka nedostajućih CRS informacija u objašnjenjima slojeva sa prilagođenim CRS-om |  | [PR \#67652](https://github.com/qgis/QGIS/pull/67652) |  |
| Ispravka pada pri prebacivanju između rastera koji podržavaju histograme i onih koji ne podržavaju |  | [PR \#67651](https://github.com/qgis/QGIS/pull/67651) |  |
| Ispravka pada pri promeni stila kroz upravljač stilovima usidrenog panela |  | [PR \#67599](https://github.com/qgis/QGIS/pull/67599) |  |
| Ispravka otvaranja usidrenih tabela atributa jednu pored druge umesto na karticama | [\#65633](https://github.com/qgis/QGIS/issues/65633) | [PR \#67572](https://github.com/qgis/QGIS/pull/67572) | [PR \#67644](https://github.com/qgis/QGIS/pull/67644) |
| Obezbeđivanje da identifikatori slojeva nikada ne postanu predugi | [\#67164](https://github.com/qgis/QGIS/issues/67164) | [PR \#67570](https://github.com/qgis/QGIS/pull/67570) |  |
| Ispravka izuzetaka pri grupnom pokretanju algoritama koji daju HTML fajlove |  | [PR \#67560](https://github.com/qgis/QGIS/pull/67560) | [PR \#67567](https://github.com/qgis/QGIS/pull/67567) |
| Uklanjanje nefunkcionalne postavke skripti pre i posle izvršavanja | [\#44651](https://github.com/qgis/QGIS/issues/44651) | [PR \#67559](https://github.com/qgis/QGIS/pull/67559) | [PR \#67569](https://github.com/qgis/QGIS/pull/67569) |
| Ispravka izvoza animacija u režimu filma iz vremenskog kontrolera |  | [PR \#67494](https://github.com/qgis/QGIS/pull/67494) |  |
| Ispravka upotrebe QgsAbstractProcessingParameterWidgetWrapper iz PyQGIS-a — \#67491 | [\#67401](https://github.com/qgis/QGIS/issues/67401) | [PR \#67491](https://github.com/qgis/QGIS/pull/67491) | [PR \#67511](https://github.com/qgis/QGIS/pull/67511) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)

{{<changelog-category-end >}}

{{<content-end >}}
