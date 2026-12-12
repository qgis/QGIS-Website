---
HasBanner: false
draft: false
releaseDate: '2021-02-19'
section: project
sidebar: true
title: Pregled izmena za QGIS 3.18
type: visual-changelog

---
{{<content-start >}}
# Pregled izmena za QGIS 3.18{#changelog318 }
![image1](images/projects/606afcefcc3f5fd4ff00db9b4cb04b22485044db.png)

Datum objavljivanja: 2021-02-19

Posle izdanja [QGIS 3.14](https://qgis.org/en/site/forusers/visualchangelog314/) i [QGIS 3.16](https://qgis.org/en/site/forusers/visualchangelog316/) prepunih novih mogućnosti, QGIS 3.18 donosi brojna unapređenja i novine, uključujući dugo očekivanu ugrađenu podršku za oblake tačaka! Zahvaljujući radu kompanija [Lutra](https://www.lutraconsulting.co.uk/), [North Road](https://north-road.com/) i [Hobu](https://hobu.co/), QGIS sada može uvoziti i iscrtavati oblake tačaka u različitim formatima pomoću biblioteke otvorenog koda PDAL. Ova funkcionalnost uvedena je zahvaljujući uspešnoj [kampanji zajedničkog finansiranja](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-qgis/) i ne bi bila moguća bez podrške QGIS zajednice i saradnika. Hvala svima koji su učestvovali u ostvarivanju ovog izuzetnog koraka!

Dok QGIS Desktop 3.18 prestaje da podržava DB2 dobavljača podataka, uvodi podršku za korisnike sistema baze podataka SAP HANA.

QGIS ekosistem doživeo je i uzbudljive promene kroz [QGIS HUB](https://plugins.qgis.org/), proširenje sajta dodataka koje sada podržava distribuciju [stilova](https://plugins.qgis.org/styles/), [projekata](https://plugins.qgis.org/geopackages/) i čak [modela obrade](https://plugins.qgis.org/models/) koje razvija zajednica.

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/Yeo6sXVpXvA" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Želimo i da se od srca zahvalimo programerima, autorima dokumentacije, testerima i svima koji dobrovoljno ulažu svoje vreme i trud, ili finansiraju druge da to rade, kako bi ova izdanja bila moguća. QGIS zajednica se nada da ćete uživati u ovom izdanju! Ako želite da poklonite vreme, novac ili se na drugi način uključite u unapređivanje QGIS-a, posetite [QGIS.ORG](https://www.qgis.org/) i pridružite nam se!

QGIS podržavaju donatori i članovi pokrovitelji. Aktuelni spisak donatora koji su uplatili veće ili manje priloge nalazi se na našoj [listi donatora](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors). Ako želite da postanete zvanični član pokrovitelj, detalje potražite na [stranici o članstvu pokrovitelja](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships). Sponzorisanje QGIS-a pomaže nam da finansiramo redovne sastanke programera, održavamo infrastrukturu i plaćamo ispravljanje grešaka. Potpun spisak sadašnjih sponzora dat je u nastavku — veliko hvala svima!

{{<fund type="active" >}}

QGIS je slobodan softver i nemate obavezu da plaćate njegovo korišćenje. Naprotiv, podstičemo ljude širom sveta da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da dostupnost alatki za odlučivanje o prostoru doprinosi boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Korisnički interfejs
### Mogućnost: skrivanje izvedenih atributa u rezultatima identifikacije
Ranije je QGIS Desktop alat *Identifikuj* prikazivao veliki broj izvedenih atributa, poput informacija o geometriji. Iako veoma korisne, te informacije su za mnoge potrebe preopširne. Korisnici sada mogu uključiti ili isključiti prikaz izvedenih atributa i dobiti sažetije rezultate identifikacije.

![image2](images/entries/96178054-1aa78d80-0f2f-11eb-8d75-299bfd6aa73e.webp)

![image3](images/entries/c9eea14d2c01670795967bd1e42fcb8777330718.webp)

Ovu mogućnost razvio je [Richard Duivenvoorde](https://api.github.com/users/rduivenvoorde)
### Mogućnost: istovremeno zatvaranje svih kartica u interfejsu dnevnika poruka
QgsMessageLogViewer sada u kontekstnom meniju panela dnevnika ima opciju **„Isprazni karticu i zatvori ostale“**, koja omogućava brže čišćenje interfejsa tokom otklanjanja grešaka.

![image4](images/entries/5adbd9ce0bfeb73ec308ed003603aacceab728d4.webp)

Ovu mogućnost razvio je [Olivier Dalang](https://api.github.com/users/olivierdalang)
### Mogućnost: API za elemente izvora sloja
U grafički interfejs pružaoca podataka dodat je API za pravljenje prilagođenog elementa sa opcijama za podešavanje i promenu izvora sloja. Na primer, pružalac podataka zasnovan na fajlu može ponuditi birač nove putanje, a mrežni pružalac elemente za promenu servera ili podataka za autentifikaciju.

Dodate su dve implementacije:
1. Birač fajlova za GDAL slojeve zasnovane na fajlovima.
2. Element za prilagođavanje svojstava XYZ sloja.

![image5](images/entries/24c8af6d1314e7a22f8f70a7628f3aeae9b3ce1a-1.webp)

![image6](images/entries/14df1b85a3e3ada3024a39499a245bbdd7e2ca64-1.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: grafički interfejs za dinamičke SVG slike
QGIS sada podržava dinamičke SVG elemente, kao što je opisano u [QEP #199](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/199). To omogućava dinamičku zamenu atributa ili vrednosti čvorova u XML-u SVG slike i primenu vrednosti određenih podacima. QGIS Desktop dobio je i grafički uređivač kako bi korisnici mogli pravilno iskoristiti novu funkcionalnost.

![image7](images/entries/c6d55ffc6be5f0e4962d9b971cac6e54ab316717.webp)

Ovu mogućnost je razvio [Denis Rouzaud](https://api.github.com/users/3nids)
### Mogućnost: uvećavanje na više slojeva
Funkcija „Uvećaj na sloj“, dostupna iz kontekstnog menija, menija Prikaz i trake alata za navigaciju kartom, sada može uvećati prikaz na obuhvat svih izabranih slojeva u stablu slojeva.

![image8](images/entries/101234295-f1cc8a80-368b-11eb-9b52-8f42a4f994a2.gif)

Ovu mogućnost razvio je [Patrice Pineault](https://api.github.com/users/TurboGraphxBeige)
### Mogućnost: uvećavanje i pomeranje na izbor iz više slojeva
Funkcije „Uvećaj na izbor“ i „Pomeri kartu na izbor“, dostupne iz kontekstnog menija, menija Prikaz ili alata za navigaciju kartom, sada omogućavaju prelazak na obuhvat izabranih objekata iz izabranih slojeva u stablu slojeva.

![image9](images/entries/a76fca5cfc367779584da0655cd18474e4518329-1.gif)

Ovu mogućnost razvio je [Patrice Pineault](https://api.github.com/users/TurboGraphxBeige)
### Mogućnost: uvećavanje i umanjivanje točkićem miša preko panela pregleda karte
Korisnici sada mogu uvećavati i umanjivati prikaz iz panela pregleda karte točkićem miša.

![image10](images/entries/77b55b4c85c9c4f5076b1a735f7971819cc2a2ee.gif)

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Pristupačnost
### Mogućnost: poboljšana simulacija poremećaja raspoznavanja boja
Izmenjena je ranija podrška za sive tonove i LMS simulaciju protanopije i deuteranopije, radi usklađivanja sa metodom koju trenutno koriste Chromium i Firefox. QGIS sada koristi ažurirano izračunavanje luminanse sivih tonova, preimenovano u ahromatopsiju, unapred izračunate matrice protanopije i deuteranopije i dodatni režim tritanopije sa sličnom matricom.

Ovu mogućnost razvio je [Will Cohen](https://api.github.com/users/willcohen)
### Mogućnost: element rotacije u georeferenceru
Platno georeferencera sada se može rotirati radi lakšeg postavljanja referentnih tačaka. To je posebno korisno za skenirane slike čija orijentacija nije ujednačena.

![image11](images/entries/aba35ba4bb5ff0f2a8c1afcb55673e496efea18a.gif)

Ovu mogućnost razvio je [uclaros](https://api.github.com/users/uclaros)
## Симбологија
### Mogućnost: ukupna neprozirnost simbola određena podacima
Ranije se neprozirnost boja pojedinačnih slojeva simbola mogla zadati izrazima određenim podacima. Sada se takvim izrazom može upravljati ukupnom neprozirnošću simbola.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: otvaranje galerije stilova iz upravljača stilovima
Interfejs upravljača stilovima sada ima dugme za otvaranje [galerije stilova](https://plugins.qgis.org/styles/) sa QGIS HUB-a.

![image12](images/entries/0d6dd72f8089ee52196001751451d42c7107fbe8.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Мрежа
### Mogućnost: novi algoritmi izvoza mreže
Dodate su nove opcije za izvoz slojeva mreže u vektorske slojeve:
- Izvoz površina mreže
- Izvoz ivica jednodimenzionalne mreže
- Izvoz u pravilnu mrežu

![image13](images/entries/4738ffe8180f8fc320cf464121ec10fc27bd4c33.webp)

Razvoj ove mogućnosti finansirao je [Lutra Consulting](https://www.lutraconsulting.co.uk)

Ovu mogućnost razvio je [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/projects/mdal/)
### Mogućnost: ugrađeni izvoz slojeva mreže
Ranije verzije QGIS-a zahtevale su dodatak Crayfish, ali je ova funkcionalnost sada uključena u jezgro i omogućava izvoz slojeva mreže u vektore, uz vrednost skupa podataka kao atribut.

![image14](images/entries/41bdfc3d3c6afabc0e3e23986e42dbc22eb794df.gif)

Razvoj ove mogućnosti finansirao je [Lutra Consulting](https://www.lutraconsulting.co.uk)

Ovu mogućnost razvio je [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/projects/mdal/)
### Mogućnost: pojednostavljivanje mreže za 3D
Podaci mreže sada se mogu pojednostaviti zadavanjem nivoa detalja za 3D iscrtavanje. To poboljšava performanse složenih skupova podataka i obezbeđuje uglađeniju 3D navigaciju.

![image15](images/entries/6461d329ef7d4936ddbc932b0bf96edcb071b398.gif)

Ovu mogućnost razvio je [Vincent Cloarec](https://api.github.com/users/vcloarec)
### Mogućnost: više ugrađenih algoritama obrade mreže
Iz dodatka Crayfish preneto je više novih algoritama obrade, uključujući:
- Rasterizacija sloja mreže
- Izvoz kontura u vektorske slojeve
- Izvoz poprečnog profila u tekstualni fajl (csv)
- Izvoz vremenskog niza u tekstualni fajl (csv)

![image16](images/entries/3acf2cfe05dc7550f16e183026350914d028a6da.webp)

Razvoj ove mogućnosti finansirao je [Lutra Consulting](https://www.lutraconsulting.co.uk)

Ovu mogućnost razvio je [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/projects/mdal/)
## Приказивање
### Mogućnost: iscrtavanje spojenih objekata za poligonske i linijske slojeve
Nova opcija iscrtavanja omogućava stapanje površinskih i linijskih objekata u jedan objekat pre iscrtavanja, kako bi složeni simboli ili preklopljeni objekti bili predstavljeni ujednačenim i neprekinutim kartografskim simbolom.

![image17](images/entries/4f1a29b4c0552c362d0bd87f3034af0ef07b642c.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: pametnije ponovno iscrtavanje karte
Ranije se pri ponovnom iscrtavanju pokušavalo iscrtati sve elemente okvira. Iscrtavanje je značajno poboljšano i sada ponovo koristi postojeće elemente okvira karte. Rad je završen u okviru [QEP #181](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/181), uz finansiranje kroz QGIS program grantova za 2020.

Sledeći prikaz pokazuje ponašanje ponovnog iscrtavanja pre unapređenja:

![image18](images/entries/7d0a503ab9ae05427e42e2987335ef569c761a3e-1.gif)

Razvoj ove mogućnosti finansiran je kroz [QGIS grant 2020](https://qgis.org/)

Ovu mogućnost razvio je [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk/)
## 3D mogućnosti
### Mogućnost: Eye Dome osvetljenje
Eye Dome osvetljenje (EDL) je efekat naknadne obrade koji poredi dubinu svakog piksela, odnosno udaljenost od kamere, sa dubinama susednih piksela i ističe ivice prema izračunatim razlikama.

Na karticu naprednih podešavanja u prozoru podešavanja 3D prikaza dodat je element za EDL. Jačina EDL-a povećava kontrast i poboljšava opažanje dubine, što može zahtevati prilagođavanje pri uvećavanju. EDL rastojanje određuje udaljenost korišćenih piksela od središnjeg piksela i utiče na debljinu ivica.

Eye Dome osvetljenje je u osnovi tehnika iscrtavanja zasnovana na slici, slična SSAO-u, odnosno ambijentalnoj okluziji u prostoru ekrana. Zato deluje na celu scenu i ne pravi razliku između oblaka tačaka i običnih 3D objekata.

![image19](images/entries/4e7b365e9e991bf06f15a3ad15ff50a0ac9692e2.webp)

Razvoj ove mogućnosti finansirao je [Lutra Consulting](https://www.lutraconsulting.co.uk)

Ovu mogućnost razvio je [Lutra Consulting (Nedjima Belgacem)](https://www.lutraconsulting.co.uk)
### Mogućnost: boje 3D materijala određene podacima
Boje 3D materijala sada mogu biti određene podacima, pa se boje objekata mogu zadavati vrednošću atributa ili izrazom.

Poligoni se trenutno mogu iscrtavati pomoću više tipova materijala, sa različitim izgledom i podešavanjima boja:
- Realistični materijal Phong — izračunava se pomoću tri boje, difuzne, ambijentalne i refleksne, i koristi podešavanja osvetljenja 3D prikaza
- CAD materijal Gooch — izračunava se pomoću četiri boje, difuzne, tople, hladne i refleksne, i zanemaruje podešavanja osvetljenja 3D prikaza

Materijali sa teksturama trenutno nisu podržani.

![image20](images/entries/97449982-9da1ee00-1908-11eb-9276-32c863c3f6e1.webp)

![image21](images/entries/504010202dcff6a9b78450fedfa493b6e726b5c0.webp)

Razvoj ove mogućnosti finansirao je [Kristianstad](https://www.kristianstad.se)

Ovu mogućnost razvio je [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Mogućnost: podrška za ortografsku 3D projekciju
QGIS sada podržava ortografsku projekciju 3D scena, često traženu u arhitekturi, arheologiji i drugim oblastima.

![image22](images/entries/7e43323cea578f6f50e83de6307c22bdef948f8d.gif)

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Oblaci tačaka
### Mogućnost: podrška za oblake tačaka
Nakon uspešne [kampanje zajedničkog finansiranja](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-qgis/) podrške za oblake tačaka u QGIS-u, inženjeri kompanija Lutra, North Road i Hobu uveli su mogućnost uvoza i iscrtavanja podataka oblaka tačaka.

To obuhvata dodavanje slojeva oblaka tačaka u QGIS projekte, uz podršku za EPT format i iscrtavanje u 2D i 3D prikazima.

![image23](images/entries/3d87d5647d363b53b1a19ffd67de7406632df572.webp)

Razvoj ove mogućnosti finansiran je kroz [podršku za podatke oblaka tačaka u QGIS-u](https://www.lutraconsulting.co.uk/blog/2021/02/18/qgis-3-18-point-cloud/)

Ovu mogućnost razvio je [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk)
### Mogućnost: oblaci tačaka u pregledaču
QGIS pregledač i interfejs za upravljanje izvorima podataka sada podržavaju osnovnu strukturu slojeva oblaka tačaka koje podržava PDAL.

![image24](images/entries/96aca5c2d2f428f0aa7fee0d11b5c8600c5c523c.webp)

Razvoj ove mogućnosti finansiran je kroz [kampanju zajedničkog finansiranja podrške za oblake tačaka u QGIS-u](https://www.lutraconsulting.co.uk/blog/2021/02/18/qgis-3-18-point-cloud/)

Ovu mogućnost razvio je [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk/)
### Mogućnost: integracija Untwine-a sa PDAL pružaocem podataka
Mogućnost generisanja EPT indeksa za manje laz fajlove neposredno u QGIS-u pomoću biblioteke [untwine](https://github.com/hobu/untwine)

Razvoj ove mogućnosti finansiran je kroz [kampanju zajedničkog finansiranja podrške za oblake tačaka u QGIS-u](https://www.lutraconsulting.co.uk)

Ovu mogućnost razvio je [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk)
## Rasporedi za štampu
### Mogućnost: legende zasnovane na gradijentnoj skali boja
Dodata je nova klasa QgsColorRampLegendNode za pravljenje čvorova legende zasnovanih na prelivu boja. Sada se koristi za rasterske slojeve pri iscrtavanju pseudobojom sa linearnom interpolacijom ili jednokanalnim sivim tonovima, kao i za oblake tačaka čije se iscrtavanje zasniva na prelivu boja.

U legendi rasporeda stavka skale boja nasleđuje podrazumevanu širinu i visinu simbola legende, ali se to ponašanje može opciono zameniti.

Uključene su oznake minimalne i maksimalne vrednosti skale, iscrtane istim podešavanjima fonta kao ostali tekst stavki legende:

![image25](images/entries/86e6d57200857c701d9438eabe246289e74f5194-1.gif)

Poravnanje oznaka prati podešavanja legende:

![image26](images/entries/7c80cc107b0e3fb1098d416834463478367b555e-1.gif)

Naravno, ove stavke pravilno rade i u legendama sa više kolona:

![image27](images/entries/145e2d7f00d3a2b33f383e3cbd808a6b21a792c4-1.gif)

![image28](images/entries/0dad8d8307a3c3fe1f5b28aa56790b307c090f33-1.gif)

Razvoj ove mogućnosti finansirao je [Hans van der Kwast](https://www.youtube.com/c/HansvanderKwast)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: poboljšanja legende skale boja
Stavke legende skale boja sada podržavaju sledeća podešavanja:
- Prefiks i sufiks teksta skale
- Formatiranje brojeva
- Smer skale
- Prilagođavanje formatiranja teksta
- Pravljenje horizontalnih traka.

Korisnici mogu dodatno prilagoditi ova podešavanja za određenu stavku legende u rasporedu. Funkcionalnost je dostupna za sve stavke skale boja, uključujući rastere, oblake tačaka i slojeve mreže.

![image29](images/entries/9a48f9d2970e50c7d4f70358b6cfd870033427a5-1.gif)

![image30](images/entries/fb52826e81fd08763c269aaab50ea0c25b7af9b8-1.gif)

Razvoj ove mogućnosti finansirao je [Hans van der Kwast](https://www.youtube.com/c/HansvanderKwast)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: unapred podešeni dinamički tekstovi
Novi meni *Dodaj stavku -\> Dinamički tekst* sadrži unapred podešene izraze dinamičkog teksta, kojima korisnici mogu umetnuti oznaku sa odgovarajućim izrazom.

Na primer, dinamički tekst **Naziv rasporeda** umeće oznaku sa izrazom \[% \@layout_name %\]. Time se olakšava otkrivanje ove mogućnosti i pristup dinamičkim atributima.

![image31](images/entries/c41a7d2a5ec018bfba237429aa5d125d11ad9310.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Izrazi
### Mogućnost: opciono formatiranje UUID rezultata
Za funkciju `uuid()` u QGIS izrazima sada postoji parametar tekstualnog formata. Korisnici mogu zadati format vraćene UUID vrednosti pomoću sledećih opcija:
- `uuid()`: **{0bd2f60f-f157-4a6d-96af-d4ba4cb366a1}**
- `uuid('WithoutBraces')`: **0bd2f60f-f157-4a6d-96af-d4ba4cb366a1**
- `uuid('Id128')`: **0bd2f60ff1574a6d96afd4ba4cb366a1**

![image32](images/entries/3f0471353b72cffc4b69defb87cea2d7a1c44017.webp)

Ovu mogućnost je razvio [signedav](https://api.github.com/users/signedav)
### Mogućnost: promenljiva koordinatnog referentnog sistema sloja u izrazima
QGIS izrazi sada podržavaju promenljivu *layer_crs*, koja vraća AuthID koordinatnog referentnog sistema određenog sloja. To omogućava dinamičko prepoznavanje sistema sloja i izvođenje transformacija bez njegovog ručnog zadavanja.

Ovu mogućnost razvio je [Alex](https://api.github.com/users/roya0045)
### Mogućnost: funkcije minimuma, maksimuma, većine, zbira, srednje vrednosti i medijane za numeričke nizove
QGIS izrazi sada uključuju agregatne funkcije za nizove, koje olakšavaju dohvatanje određenih vrednosti iz niza za korišćenje, na primer, u simbolici. Uvedene su sledeće funkcije:
- array_min
- array_max
- array_majority
- array_sum
- array_mean
- array_median

Ovu mogućnost razvio je [uclaros](https://api.github.com/users/uclaros)
### Mogućnost: negativni indeks u funkciji array_get
Funkcija array_get sada podržava negativne indekse.

Ovu mogućnost razvio je [Alex](https://api.github.com/users/roya0045)
### Mogućnost: funkcija map_credits
Dodata je funkcija *map_credits*, koja prikuplja listu tekstova o autorstvu iz metapodataka svih slojeva prikazanih unutar određene stavke karte.

Na primer:

    array_to_string( map_credits( 'Main Map' ) )
    
Vraća listu podataka o autorstvu slojeva prikazanih u stavci rasporeda Main Map, razdvojenih zarezima, na primer CC-BY-NC, CC-BY-SA

Opcioni argument *include_layer_names* omogućava uključivanje naziva slojeva ispred njihovih podataka o autorstvu:

    array_to_string( map_credits( 'Main Map',
       include_layer_names := true,
       layer_name_separator := ': ' ) )
    
Ovo bi vratilo listu naziva slojeva i njihovih podataka o autorstvu za slojeve prikazane u stavci rasporeda Main Map, razdvojenu zarezima, na primer Railway lines: CC-BY-NC, Basemap: CC-BY-SA

Razvoj ove mogućnosti finansirao je [SLYR](https://north-road.com/slyr/)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Digitalizacija
### Mogućnost: izbor objekata iz kontekstnog menija
Objekti se sada mogu birati pomoću kontekstnog menija na platnu karte. Desni klik na kartu prepoznaje objekte ispod kursora miša i omogućava njihovo dodavanje ili uklanjanje iz trenutnog izbora. Kada postoji više objekata, može doći do kratkog zastoja dok sistem traži dostupne objekte za izbor u podmeniju. Korisnici mogu i jednostavno koristiti funkciju *Izaberi sve* da izaberu sve objekte na datom položaju.

![image33](images/entries/edec99086412445b929c0926f69600279e56d4fb.gif)

Razvoj ove mogućnosti finansirao je [Kristianstad](https://www.kristianstad.se)

Ovu mogućnost razvio je [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Mogućnost: podešavanja praćenja krivih u korisničkom interfejsu
Postojeća podešavanja praćenja krivih [uvedena su ranije](https://github.com/qgis/QGIS/pull/37826), a sada su dostupna u korisničkom interfejsu radi postepenog prilagođavanja i postizanja boljih rezultata pri prikupljanju podataka o krivama.

![image34](images/entries/29b75d5574181d5b7570090b9801ede92bec2fcd.webp)

Ovu mogućnost razvio je [Olivier Dalang](https://api.github.com/users/olivierdalang)
### Mogućnost: alat za skaliranje objekata
Novi alat za digitalizaciju omogućava skaliranje izabranih objekata u režimu uređivanja. Implementacija se zasniva na radu autora [\@roya0045](https://github.com/roya0045) u [#40650](https://github.com/qgis/QGIS/pull/40650).

![image35](images/entries/16ac8bca1e78da740dc8ea8b6b46a916f8f0b83d.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Upravljanje podacima
### Mogućnost: novi algoritam izvoza u tabelarni dokument
Korisnici mogu izvesti izabrane vektorske slojeve kao listove novog tabelarnog dokumenta ili ih dodati kao nove listove postojećem dokumentu

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: reprojekcija koordinata u georeferenceru
Georeferencer sada reprojektuje kontrolne tačke u željenu izlaznu projekciju umesto da njihov položaj određuje koordinatnim referentnim sistemom platna karte. To daje veću fleksibilnost i kontrolu pri prikupljanju kontrolnih tačaka.

![image36](images/entries/50d4d1d6353ebfa251c53ea29c28821bf4c5ac18.gif)

Ovu mogućnost razvio je [Alex](https://api.github.com/users/roya0045)
### Mogućnost: polimorfne relacije i sistem upravljanja dokumentima
Dostupan je novi grafički interfejs za upravljanje polimorfnim relacijama, implementiran u okviru dinamičkih relacija opisanih u [QEP #79](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/79).

Dugme „Dodaj relaciju“ u upravljaču relacijama sada ima dodatne opcije za dodavanje i uređivanje polimorfnih relacija:

Opcije „Dodaj polimorfnu relaciju“ i „Uredi polimorfnu relaciju“ otvaraju isti prozor, ali se u drugom slučaju on automatski popunjava postojećim vrednostima.

Nakon čuvanja, lista relacija prikazuje se kao stablo, u kome su generisane relacije polimorfne relacije prikazane kao podređene stavke. Nazivi generisanih relacija ne mogu se menjati.

Polimorfne relacije čuvaju se u projektu i trenutno se ne mogu izvoziti.

![image37](images/entries/6628cd483a00a52f51cd963febd883d2756eb299.webp)

Ovu mogućnost je razvio [Ivan Ivanov](https://api.github.com/users/suricactus)
## Obrasci i vidžeti
### Mogućnost: blaga i stroga ograničenja u obrascima
Ranije su obavezna polja u potpunosti sprečavala čuvanje obrasca. Blaga ograničenja obaveštavaju korisnika o izostavljenim očekivanim podacima, ali ne sprečavaju slanje obrasca. Stroga ograničenja rade kao ranija obavezna polja i sprečavaju slanje dok podaci ne budu pravilno uneti.

Razvoj ove mogućnosti finansirao je [Lutra Consulting](https://www.lutraconsulting.co.uk)

Ovu mogućnost razvio je [Lutra Consulting (Viktor Sklencar)](https://www.lutraconsulting.co.uk)
## Alatke za analizu
### Mogućnost: API Nominatim geokodera
Iako nije dostupan kroz lokator niti kao algoritam, QGIS sada sadrži klasu geokodera za Nominatim API. Njena implementacija podrazumevano kešira rezultate i ograničava učestalost zahteva kako bi poštovala uslove korišćenja fondacije OpenStreetMap.

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Обрада
### Mogućnost: izraz za polja redosleda u algoritmu PointsToPath
`$id` se može koristiti kao izraz za CSV sa uređenim vrednostima, a algoritmu PointsToPath dodat je parametar `ORDER_EXPRESSION`.

Ovu mogućnost je razvio [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Mogućnost: zamena koordinatnog referentnog sistema izlaza rastera odsečenog prema obuhvatu
U nekim slučajevima algoritam **Odseci raster prema obuhvatu** može dati izlaz bez koordinatnog referentnog sistema. To se sada može promeniti izričitim zahtevanjem da izlaz nasledi sistem ulaznog sloja.

Ovu mogućnost razvio je [rldhont](https://api.github.com/users/rldhont)
### Mogućnost: algoritam „Zadrži polja“
Omogućava izbor liste polja koja treba zadržati, dok se sva ostala uklanjaju iz sloja. Korisno za fleksibilne modele čiji ulazni skupovi podataka imaju različita polja, od kojih treba zadržati samo određeni podskup. Rad je inspirisan izmenom [#39114](https://github.com/qgis/QGIS/pull/39114)

![image38](images/entries/c02ae93517a537925c870d3a9d477cc26af5f9e7.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: zajednički parametar polja za više slojeva
Parametri polja alata za obradu mogu podržavati obradu zajedničkog polja za više vektorskih slojeva, po uzoru na neke algoritme obrade u Orfeo ToolBox-u.

Ovu mogućnost razvio je [Julien Cabieces](https://api.github.com/users/troopa81)
### Mogućnost: exif_orientation pri uvozu georeferenciranih fotografija
Alat za uvoz georeferenciranih fotografija sada izdvaja vrednost parametra exif_orientation u izlaznu tabelu. To omogućava da se saveti na karti i drugi HTML elementi podese da pravilno transformišu i prikazuju fotografije prema vrednosti orijentacije.

Ovu mogućnost razvio je [Pelle Rosenbeck Gøeg](https://api.github.com/users/pellegoeg)
### Mogućnost: algoritam izvoza informacija o slojevima
Dodat je novi algoritam za izvoz informacija o slojevima u kutiji alata za obradu. On pravi poligonski sloj koji odgovara obuhvatu korisnički izabranih slojeva, uz dodatne detalje sloja kao atribute svakog poligonskog objekta. Trenutno se prikupljaju sledeći podaci:
- CRS
- Naziv pružaoca podataka
- Путања датотеке
- Назив слоја
- Филтер подскупа
- Резиме
- Приписивање ауторства

Ovu mogućnost je razvio [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Mogućnost: algoritmi percentila i procentualnog ranga steka ćelija
Funkcionalnost alata **Statistika ćelija** preslikana je i prilagođena za tri nova algoritma obrade. Oni omogućavaju QGIS-u da izračunava statistike ćelija slično uobičajenim procentualnim funkcijama programa za tabelarne proračune. Novi algoritmi su:
- **Percentil steka ćelija**
- **Procentualni rang steka ćelija iz vrednosti**
- **Procentualni rang steka ćelija iz rasterskog sloja**

Dok algoritam percentila omogućava izračunavanje samo na osnovu ulaznog udela između 0 i 1, raster procentualnog ranga može se izračunati i na osnovu ulaznog rastera vrednosti. Time korisnik može izračunati rang svake ćelije na osnovu ulaza određenog skupom podataka, na primer uzoračkih slojeva.

Svi algoritmi pružaju različite metode izračunavanja percentila i procentualnih rangova:

**Percentil:** - Najbliži rang - Uključiva linearna interpolacija (funkcija *PERCENTILE.INC* u LibreOffice-u i Microsoft Excel-u) - Isključiva linearna interpolacija (funkcija *PERCENTILE.EXC* u tim programima)

**Procentualni rang:** - Uključiva linearna interpolacija (funkcija *PERCENTRANK.INC* u LibreOffice-u i Microsoft Excel-u) - Isključiva linearna interpolacija (funkcija *PERCENTRANK.EXC* u tim programima)

![image39](images/entries/febde74bab33bb165971509e90fb112c4b643001.webp)

Ovu mogućnost razvio je [Clemens Raffler](https://api.github.com/users/root676)
### Mogućnost: algoritam obrade za pretvaranje tačaka u linije
Dodat je ugrađeni c++ algoritam obrade koji pravi linijske slojeve od tačkastih, slično postojećem Python algoritmu *Tačke u putanju*, ali sa proširenim mogućnostima:
- Dodata podrška za *prirodno sortiranje* ( \'10\' \> \'9\' )
- Izbegavanje pravljenja neispravnih linija sa jednim čvorom
- Izbegavanje pravljenja zatvorenih linija sa dva čvora

Ovu mogućnost razvio je [uclaros](https://api.github.com/users/uclaros)
## Opcije aplikacije i projekta
### Mogućnost: skriveni slojevi
QGIS projekti sada podržavaju skrivene slojeve, koji su uključeni u projekat, ali nisu vidljivi u listi sadržaja.

Svojstvo sloja podešava se na kartici **Izvori podataka** u svojstvima projekta i uključuje API podršku za filtriranje teksta.

![image40](images/entries/95af3e621abc52bc04d94eca629279df2b987961.gif)

Razvoj ove mogućnosti finansirala je **ARPA Piemonte**

Ovu mogućnost je razvio [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Mogućnost: prilagođena definicija punog obuhvata
U svojstva projekta dodata je nova kartica „Podešavanja prikaza“, sa opcijom ručnog definisanja punog obuhvata projekta. Taj obuhvat koristi se pri uvećavanju na celu kartu umesto izračunatog ili maksimalnog obuhvata svih slojeva. Koristan je za zadavanje određene oblasti interesovanja projekta i ne sprečava korisnika da dodatno umanji prikaz van zadatog obuhvata.

![image41](images/entries/d0109e9db23e15765f201c3b292f23fa4230b608.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: uključivanje mrežnog keširanja u QgsNetworkAccessManager
Polje za potvrdu u panelu beležnika mrežnih zahteva sada omogućava privremeno isključivanje mrežnog keša. To je korisno pri otklanjanju grešaka mrežne aktivnosti QGIS-a ili testiranju izmena na serveru.

Podešavanje je namerno privremeno i zaboravlja se čim se QGIS zatvori.

![image42](images/entries/0115a38666f35166fa9e6fd53791a7bc8f73b6dc.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Претраживач
### Mogućnost: objedinjene veze sa ArcGIS Feature Service i ArcGIS Map Service u pregledaču
Odvojene veze pregledača sa servisima ArcGIS Feature Service i ArcGIS Map Service zamenjene su jedinstvenom vezom i čvorom **„ArcGIS REST serveri“**, koji pruža celovit pregled servera i oba tipa servisa.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: pregled ArcGIS REST sadržaja prema grupama
Veze sa ArcGIS Feature Service servisima koje imaju zadate URL adrese odgovarajućih Portal krajnjih tačaka mogu se istraživati prema grupama sadržaja u panelu pregledača.

Ako veza ima zadate Portal krajnje tačke, njenim proširivanjem u pregledaču pojavljuju se folderi „Grupe“ i „Servisi“, umesto uobičajene pune liste servisa. Proširivanjem foldera grupa prikazuju se sve grupe sadržaja čiji je korisnik član, a svaka grupa može se proširiti radi prikaza njenih servisa.

Razvoj ove mogućnosti finansirao je [SRK Consulting](https://www.srk.com)

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Dobavljači podataka
### Mogućnost: ugrađeni algoritam DXF izvoza
Omogućava izvoz jednog ili više slojeva u jedan DXF fajl. Za svaki ulazni sloj korisnici mogu izabrati atribut prema kome se on deli na više izlaznih slojeva.

Implementira ugrađeni algoritam DXF izvoza pomoću funkcionalnosti `QgsDxfExport`, koju koristi i `Project -> Import/Export -> Export Project to DXF`.

![image43](images/entries/7800af6d2597ad04650532f201c8d4ee005c8e53.gif)

Ovu mogućnost razvio je [Alexander Bruy](https://api.github.com/users/alexbruy)
### Mogućnost: dodatni tipovi geometrije za PostGIS izvoz
Neki dostupni tipovi geometrije iz GDAL ogr2ogr operacije za izvoz u PostGIS baze dodati su u interfejs alata. Funkcionalnost uključuje i zadavanje dimenzija vektorskih podataka pri izvozu i rešava problem [39003](https://github.com/qgis/QGIS/issues/39003).

![image44](images/entries/48415fefe669fa93d5c7e13959c4a35e6dab60e2.gif)

Ovu mogućnost razvio je [mazano](https://api.github.com/users/NyakudyaA)
### Mogućnost: poboljšani mrežni zahtevi sa GDAL-om
Dodata je pomoćna klasa QgsCPLHTTPFetchOverrider i upotrebljena u OGR pružaocu podataka za preusmeravanje GDAL CPL HTTP poziva kroz QgsBlockingNetworkRequest. Time GDAL koristi QGIS mrežni mehanizam umesto slanja zahteva preko cURL-a. U QgsBlockingNetworkRequest dodati su i metodi head(), put() i deleteResource().

Ovu mogućnost razvio je [Even Rouault](https://api.github.com/users/rouault)
### Mogućnost: generisana polja samo za čitanje
Dodat je API metod kojim se obezbeđuje da generisane kolone samo za čitanje ne budu dostupne u uređivačima.

Ovu mogućnost razvio je [Julien Cabieces](https://api.github.com/users/troopa81)
### Mogućnost: brže MSSQL učitavanje sa unapred zadatim parametrima
Radi smanjenja vremena učitavanja slojeva, obuhvat sloja karte može se unapred izračunati, a primarni ključevi zadati, tako da QGIS ne mora sam da ih određuje.

To se postiže proširivanjem tabela dbo.geometry_columns sledećim dodatnim kolonama, koje administratori baze mogu odgovarajuće popuniti:
- Obuhvat: qgis_xmin, qgis_xmax, qgis_ymin, qgis_ymax
- Primarni ključ: qgis_pkey

U elementu podešavanja veze sa bazom sada postoje dva dodatna polja za potvrdu koja koriste ove parametre:
- Koristi obuhvat sloja iz dodatnih kolona
- Koristi primarni ključ iz dodatne kolone

![image45](images/entries/3d77459436d542190afa88f6d927be7f8245dbf0.gif)

Razvoj ove mogućnosti finansirao je [ms.GIS](http://msgis.com/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: filtriranje šema za MS SQL
Korisnici sada mogu filtrirati dostupne šeme za MS SQL veze. Podešavanja veze sa bazom sadrže opcije filtriranja, tako da u QGIS pregledaču budu dostupne samo očekivane šeme.

![image46](images/entries/1e2fe1a94747c9aa2fbbaab3053bfc6631cfbb22.gif)

Razvoj ove mogućnosti finansirao je [ms.GIS](http://msgis.com/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Mogućnost: podrška za SAP HANA baze podataka
QGIS sada podržava SAP HANA baze podataka. SAP HANA je memorijska baza podataka sa prostornim mehanizmom usklađenim sa OGC-om i besplatnim express izdanjem dostupnim na www.sap.com

Ovu mogućnost razvio je [Maxim Rylov](https://api.github.com/users/mrylov)
### Mogućnost: zastarevanje podrške za DB2
**DB2 pružalac podataka označen je kao zastareo** i podrazumevano je skriven u QGIS interfejsu.

QGIS postepeno uklanja neodržavane osnovne pružaoce podataka. Korisnici zastarelih pružalaca mogu ponovo uključiti podršku postavljanjem skrivenog ključa podešavanja providers/showDeprecated na *true*.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Mogućnost: API Oracle veze
QGIS API sada uključuje *QgsAbstractDatabaseProviderConnection* za Oracle dobavljača podataka.

Razvoj ove mogućnosti finansirala je Metropole de Lille

Ovu mogućnost razvio je [Julien Cabieces](https://api.github.com/users/troopa81)
### Mogućnost: napredne opcije uvoza rasterskih podataka
Uvedena je nova funkcionalnost za zadavanje naprednih parametara pri uvozu slojeva preko GDAL pružaoca podataka. Time se otvaraju brojne mogućnosti, posebno za zaobilaženje očekivanih problema i nedostataka skupova podataka.

![image47](images/entries/5d7ccf71a162d927706fd6e6517a67452ec653e1.webp)

Ovu mogućnost razvio je Mathieu Pellerin
## QGIS Server
### Mogućnost: razmera simbola u GetLegendGraphics
WMS GetLegendGraphics zahtev QGIS Server-a sada podržava uključivanje minimalnog i maksimalnog imenioca razmere u JSON izvoz simbola

Ovu mogućnost je razvio [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Mogućnost: prevlačenje za WMS GetFeatureInfo odgovor
Uređivač obrazaca prevlačenjem omogućava promenu redosleda atributa i dodavanje grupa i podgrupa unutar obrasca. Ova mogućnost proširena je i na WMS GetFeatureInfo odgovor, koji sada može uključivati grupe i podgrupe, a sadržaj i redosled odgovora mogu se menjati kroz uređivač obrasca pomoću prevlačenja.

Ovu mogućnost razvio je [mhugent](https://api.github.com/users/mhugent)
## Mogućnosti programiranja
### Mogućnost: izvršavanje više stavki iz prozora istorije komandi
QGIS Python konzola sada podržava izvršavanje više izabranih komandi iz prozora istorije pomoću novog dugmeta **Nalepi**.

![image48](images/entries/1de42c7dc35c2b73dce1605a3c36b97166d81850.webp)

Ovu mogućnost razvio je [Salvatore Larosa](https://api.github.com/users/slarosa)
### Mogućnost: uključivanje i isključivanje dodataka iz komandne linije
Alatu komandne linije qgis_process dodate su nove komande za uključivanje i isključivanje dodataka:
- `qgis_process plugins enable plugin_name`: uključuje imenovani dodatak
- `qgis_process plugins disable plugin_name`: isključuje imenovani dodatak

Ovo unapređuje automatizaciju QGIS-a i omogućava korišćenje dodataka u okruženjima bez grafičkog interfejsa pomoću alata qgis_process.

Ovu mogućnost je razvio [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) |
| --- | --- | --- | --- |
| Pad sa VRT slojevima koji koriste Python funkcije piksela | [#41048](https://github.com/qgis/QGIS/issues/41048) | Kod mene radi |  |
| Nije moguće uneti atribute i sačuvati izmene u PostGIS tabeli kada korisnik ima samo INSERT pravo | [#40922](https://github.com/qgis/QGIS/issues/40922) | [PR #41059](https://github.com/qgis/QGIS/pull/41059) | не |
| Naziv GeoPackage sloja se skraćuje kada naziv fajla sadrži više tačaka | [#40864](https://github.com/qgis/QGIS/issues/40864) | [PR #41061](https://github.com/qgis/QGIS/pull/41061) | не |
| Nije moguće kliknuti desnim tasterom na GeoPackage tabelu u pregledaču | [#40856](https://github.com/qgis/QGIS/issues/40856) | Kod mene radi |  |
| Prazan privremeni sloj pretvoren u trajni ne može se uređivati | [#38834](https://github.com/qgis/QGIS/issues/38834) | [PR #41075](https://github.com/qgis/QGIS/pull/41075) | не |
| Ažuriranje MXE izgradnje, više problema | više problema | [Commit afff8ba7be2794fe521a462feaf83b1a5d7cce63](https://github.com/qgis/QGIS/commit/afff8ba7be2794fe521a462feaf83b1a5d7cce63) [PR #40923](https://github.com/qgis/QGIS/pull/40923) | da (CI) |
| nije moguće promeniti vrednost u uređivaču čvorova ako lokalna podešavanja koriste zarez kao decimalni separator | [#29682](https://github.com/qgis/QGIS/issues/29682) | [PR #41082](https://github.com/qgis/QGIS/pull/41082) | [PR #41607](https://github.com/qgis/QGIS/pull/41607) |
| Prazan tekst \'\' prikazuje se kao NULL u SpatiaLite sloju preko OGR pružaoca | [#41076](https://github.com/qgis/QGIS/issues/41076) | [PR #41109](https://github.com/qgis/QGIS/pull/41109) | [PR #41123](https://github.com/qgis/QGIS/pull/41123) |
| Pogrešan WFS 2.0.0 zahtev vraća duplirane objekte | [#41087](https://github.com/qgis/QGIS/issues/41087) | [PR #41169](https://github.com/qgis/QGIS/pull/41169) | не |
| Serverski WMS GetFeatureInfo: nedoslednosti identifikatora objekata | [#41124](https://github.com/qgis/QGIS/issues/41124) | [PR #41137](https://github.com/qgis/QGIS/pull/41137) | [PR #41148](https://github.com/qgis/QGIS/pull/41148) |
| WMS prijavljuje LayerNotDefined kada naziv sloja sadrži znak plus (+) | [#41116](https://github.com/qgis/QGIS/issues/41116) | [PR #41211](https://github.com/qgis/QGIS/pull/41211) | [PR #41331](https://github.com/qgis/QGIS/pull/41331) |
| QGIS Server WFS 1.1: problem redosleda osa | [#36584](https://github.com/qgis/QGIS/issues/36584) | [PR #41242](https://github.com/qgis/QGIS/pull/41242) | [PR #41608](https://github.com/qgis/QGIS/pull/41608) |
| izvoz rastera radnjom Sačuvaj kao ne radi ako lokalna podešavanja QGIS-a koriste zarez kao decimalni separator | [#41284](https://github.com/qgis/QGIS/issues/41284) | [PR #41316](https://github.com/qgis/QGIS/pull/41316) | [PR #41330](https://github.com/qgis/QGIS/pull/41330) |
| QGIS Server WFS vraća neispravan GML pri kaskadnom WFS-u | [#41292](https://github.com/qgis/QGIS/issues/41292) | [PR #41335](https://github.com/qgis/QGIS/pull/41335) | [PR #41387](https://github.com/qgis/QGIS/pull/41387) |
| Bolje rukovanje dupliranim FID vrednostima u GPKG fajlovima | [#41156](https://github.com/qgis/QGIS/issues/41156) | Kod mene radi |  |
| Nije moguće napraviti nove tabele u GeoPackage-u iz pregledača | [#41342](https://github.com/qgis/QGIS/issues/41342) | [PR #41355](https://github.com/qgis/QGIS/pull/41355) | [PR #41403](https://github.com/qgis/QGIS/pull/41403) |
| QGIS pada pri otkazivanju obrasca za dodavanje podređenog objekta | [#41295](https://github.com/qgis/QGIS/issues/41295) | [PR #41375](https://github.com/qgis/QGIS/pull/41375) | Није доступно |
| Grupa nema naziv pri uvozu podslojeva iz panela pregledača | [#41343](https://github.com/qgis/QGIS/issues/41343) | [PR #41379](https://github.com/qgis/QGIS/pull/41379) | [PR #41402](https://github.com/qgis/QGIS/pull/41402) |
| Alat za identifikaciju više ne radi na slojevima ArcGIS Map Service servisa | [#41311](https://github.com/qgis/QGIS/issues/41311) | [PR #41427](https://github.com/qgis/QGIS/pull/41427) | [PR #41430](https://github.com/qgis/QGIS/pull/41430) |
| Signal committedAttributeValuesChanges ne emituje se kada je projekat u režimu automatskih transakcija | [#41477](https://github.com/qgis/QGIS/issues/41477) | [PR #41539](https://github.com/qgis/QGIS/pull/41539) | rizično |
| Fajl projekta ne čuva promenljive sa formatiranim tekstom | [#41541](https://github.com/qgis/QGIS/issues/41541) | Greška u izvornom Qt-u |  |
| Nova prostorna tabela sa indeksom u GeoPackage-u uvek prijavljuje upozorenje | [#41436](https://github.com/qgis/QGIS/issues/41436) | [PR #41556](https://github.com/qgis/QGIS/pull/41556) | [PR #41609](https://github.com/qgis/QGIS/pull/41609) |
| Prazna lista izbora slojeva za isključivanje u prozoru serverskih podešavanja pri korišćenju projekata sačuvanih u GPKG fajlovima ili PGSQL bazama | [#40552](https://github.com/qgis/QGIS/issues/40552) | [PR #41605](https://github.com/qgis/QGIS/pull/41605) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Peter Petrik
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) |
| --- | --- | --- | --- |
| Preskakanje nepoznatog tipa sloja circle u vektorskim pločicama | [#41529](https://github.com/qgis/QGIS/issues/41529) | [PR #41584](https://github.com/qgis/QGIS/pull/41584) | za uraditi |
| Lozinke se ne mogu sačuvati u keychain na macOS-u sa QGIS-om 3.16 | [#40541](https://github.com/qgis/QGIS/issues/40541) | [QGIS-Mac-Packager PR #112](https://github.com/qgis/QGIS-Mac-Packager/pull/112) | automatski |
| Simbol nije pronađen: \_curl_mime_addpart pri GDAL spajanju | [QGIS-Mac-Packager Issue #111](https://github.com/qgis/QGIS-Mac-Packager/issues/111) | [QGIS-Mac-Packager PR #112](https://github.com/qgis/QGIS-Mac-Packager/pull/112) | automatski |
| initGUI() izaziva grešku segmentacije na macOS-u u samostalnom PyQGIS-u | [#40378](https://github.com/qgis/QGIS/issues/40378) | odgovoreno ispravkom skripte |  |
| Instanca QgsCompoundColorWidget pada kada je QgsApplication::colorSchemeRegistry() prazan \\ | [#28208](https://github.com/qgis/QGIS/issues/28208) | nekorektno |  |
| Uključivanje nedostajućih fontova u izdanje | [QGIS-Mac-Packager Issue #105](https://github.com/qgis/QGIS-Mac-Packager/issues/105) | [PR #41412](https://github.com/qgis/QGIS/pull/41412) | nije potrebno? |
| Nepravilna obrada vrednosti GRIB podataka | [#37504](https://github.com/qgis/QGIS/issues/37504) | nije moguće reprodukovati u QGIS-u 3.16 na macOS-u |  |
| Greška pri otvaranju .2dm i .xmdf podataka mreže | [#40385](https://github.com/qgis/QGIS/issues/40385) | [PR libspatialindex #221](https://github.com/libspatialindex/libspatialindex/pull/221) | automatski |
| Greška r.watershed na macOS-u | [#40996](https://github.com/qgis/QGIS/issues/40996) | [QGIS-Mac-Packager Commit 7238782](https://github.com/qgis/QGIS-Mac-Packager/commit/7238782f4b3408f1d69b2adbafe52d9698c4f20c) | [QGIS-Mac-Packager Commit 7238782](https://github.com/qgis/QGIS-Mac-Packager/commit/7238782f4b3408f1d69b2adbafe52d9698c4f20c) |
| OpenCL ubrzanje nije pronađeno na macOS-u | [#41182](https://github.com/qgis/QGIS/issues/41182) | [PR #41374](https://github.com/qgis/QGIS/pull/41374) | [GitHub izmena](https://github.com/nyalldawson/QGIS/commit/997d3c1ab8386a5035b70a65e9843ec64feaa377) |
| Proj.db nije pronađen za SAGA alate u noćnom Mac izdanju QGIS-a 3.17 | [#41606](https://github.com/qgis/QGIS/issues/41606) | [QGIS-Mac-Packager Commit 7a71390](https://github.com/qgis/QGIS-Mac-Packager/commit/7a713903cf001a9e156eac60e25e84789e1e534a) | automatski |
| \[mreža\]\[interfejs\] Promena podešavanja bojenja skale boja 2D kontura prikazuje zbunjujuće elemente interfejsa | \"[#39571](https://github.com/qgis/QGIS/issues/39571) | [PR #41442](https://github.com/qgis/QGIS/pull/41442) | nije potrebno? |
| QGIS pada kada se iz kontekstnog menija nedavnih projekata izabere „Otvori direktorijum“ | [PR #41591](https://github.com/qgis/QGIS/pull/41591) | [PR #41591](https://github.com/qgis/QGIS/pull/41591) | za uraditi |
| Podešavanje određeno podacima u HTML okviru ne radi | [#41590](https://github.com/qgis/QGIS/issues/41590) | istraživanje završeno |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) |
| --- | --- | --- | --- |
| PostgreSQL pružalac podataka ne podržava posebne znakove za autentifikaciju na Windows-u | [#41132](https://github.com/qgis/QGIS/issues/41132) | [PR #41144](https://github.com/qgis/QGIS/pull/41144) | [PR #41179](https://github.com/qgis/QGIS/pull/41179) |
| Uvoz WMS/WFS veza iz XML-a ne uspeva bez upozorenja ako dve veze imaju isti naziv | [#39758](https://github.com/qgis/QGIS/issues/39758) | [PR #41145](https://github.com/qgis/QGIS/pull/41145) | [PR #41195](https://github.com/qgis/QGIS/pull/41195) |
| QgsAttributeWidgetRelationEditWidget::setRelationEditorConfiguration(): izbegavanje pada zbog oštećene relacije | [#40495](https://github.com/qgis/QGIS/issues/40495) | [PR #41147](https://github.com/qgis/QGIS/pull/41147) | [PR #41175](https://github.com/qgis/QGIS/pull/41175) |
| \[Obrada\] Promena opsega vrednosti rastera daje pogrešne rezultate | [#41084](https://github.com/qgis/QGIS/issues/41084) | [PR #41155](https://github.com/qgis/QGIS/pull/41155) | [PR #41194](https://github.com/qgis/QGIS/pull/41194) |
| QGIS ne koristi PostGIS prostorni indeks kolone geography | [#39453](https://github.com/qgis/QGIS/issues/39453) | [PR #41296](https://github.com/qgis/QGIS/pull/41296) | [PR #41301](https://github.com/qgis/QGIS/pull/41301) |
| GeoPackage sa DateTime poljem i vremenskim izborom ponaša se različito pri iscrtavanju i u atributskoj tabeli | [#41074](https://github.com/qgis/QGIS/issues/41074) | Analiza problema |  |
| Pad sa VRT slojevima koji koriste Python funkcije piksela | [#41048](https://github.com/qgis/QGIS/issues/41048) | [GDAL PR 3424](https://github.com/OSGeo/gdal/pull/3424) | [GDAL Commit a2ed089](https://github.com/OSGeo/gdal/commit/a2ed0894b83e023e21a6dfa19fa399d0784b339a) |
| Prazni nazivi slojeva pri dodavanju rasterskog sloja preko GDAL / OGCAPI drajvera | [#41428](https://github.com/qgis/QGIS/issues/41428) | [PR #41452](https://github.com/qgis/QGIS/pull/41452) | nije odgovarajuće |
| Uvezeni GeoTIFF ne koristi obuhvat podataka za izbor koordinatnog referentnog sistema — NAD83 naspram NAD83(CSRS) | [#41456](https://github.com/qgis/QGIS/issues/41456) | nekorektno |  |
| Georeferencer: ispravka pada sa .points fajlovima generisanim starijim verzijama QGIS-a | nije prijavljeno | [PR #41480](https://github.com/qgis/QGIS/pull/41480) | Није доступно |
| Pad pri pokušaju učitavanja vektorskih pločica ArcGIS karte zajednice | [#41401](https://github.com/qgis/QGIS/issues/41401) | [PR #41481](https://github.com/qgis/QGIS/pull/41481) | [PR #41516](https://github.com/qgis/QGIS/pull/41516) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost razvio je [Even Rouault](http://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Julien Cabieces
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) |
| --- | --- | --- | --- |
| Regresija broja zapisa u pogledima | [#41188](https://github.com/qgis/QGIS/issues/41188) | Neće biti ispravljeno |  |
| Greške prekoračenja celobrojnih vrednosti pri pravljenju i čuvanju virtuelnih slojeva | [#40503](https://github.com/qgis/QGIS/issues/40503) | [PR #41332](https://github.com/qgis/QGIS/pull/41332) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Alat za čvorove koristi stare keširane podatke, što oštećuje podatke u bazi | [#40720](https://github.com/qgis/QGIS/issues/40720) | [PR #41357](https://github.com/qgis/QGIS/pull/41357) | [PR #41509](https://github.com/qgis/QGIS/pull/41509) |
| Metapodaci WMS sloja — pogrešan broj dostupnih koordinatnih referentnih sistema | [#40318](https://github.com/qgis/QGIS/issues/40318) | [PR #41363](https://github.com/qgis/QGIS/pull/41363) |  |
| Promenljive sloja nedostaju u algoritmu kalkulatora polja u QGIS-u 3.16.1 | [#40255](https://github.com/qgis/QGIS/issues/40255) | [PR #41417](https://github.com/qgis/QGIS/pull/41417) | [PR #41510](https://github.com/qgis/QGIS/pull/41510)/ |
| Filter se ne primenjuje na duplirane slojeve | [#40349](https://github.com/qgis/QGIS/issues/40349) | Povratne informacije |  |
| Nije moguće sačuvati rezultate u PostgreSQL bazu pri iteraciji kroz objekte u algoritmima obrade | [#39620](https://github.com/qgis/QGIS/issues/39620) | [PR #41446](https://github.com/qgis/QGIS/pull/41446) |  |
| Zatvoreno: Python poziv \--processing.run(\'qgis:fieldcalculator\'\-- ne hvata deljenje nulom | [#37737](https://github.com/qgis/QGIS/issues/37737) | Već ispravljeno |  |
| Element izraza ne prikazuje polja kada je uključena opcija samo izabranih objekata | [#40055](https://github.com/qgis/QGIS/issues/40055) | [PR #41457](https://github.com/qgis/QGIS/pull/41457) | [PR #41511](https://github.com/qgis/QGIS/pull/41511) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost razvio je [Julien Cabieces](https://oslandia.com/en/)
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) |
| --- | --- | --- | --- |
| Ispravka omotača elementa za unos teksta koji pogrešno prikazuje tekst NULL za neodređeno stanje | nije prijavljeno | [Commit fa91357](https://github.com/qgis/QGIS/commit/fa9135792574ff5dbbd1ab53d15faec3d190e3db) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| \[rasporedi\] Odgovarajući kontekst izraza u elementima formatiranja teksta atributskih i ručnih tabela | nije prijavljeno | [Commit f337271](https://github.com/qgis/QGIS/commit/f3372716060f2c1eecff46c99c999b66505504fc) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Ispravka pogrešne greške pri čuvanju izmena atributa u slojevima sa pridruživanjima | nije prijavljeno | [Commit 01889d9](https://github.com/qgis/QGIS/commit/01889d96b22757028e62c156a945ae8b86e69a68) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Ispravka zbunjujuće JSON poruke o grešci kada atributski obrazac ne uspe da sačuva izmene | nije prijavljeno | [Commit fd657be](https://github.com/qgis/QGIS/commit/fd657bee96c2b58c035a69a71fd58d1cb409770e) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Ispravka projektnog podešavanja za izbegavanje artefakata pločica koje nema uticaja na serveru | [#37679](https://github.com/qgis/QGIS/issues/37679) | [Commit 04d6ea9](https://github.com/qgis/QGIS/commit/04d6ea99b43fb8e426dc1cb31b2b7e913aca203c) | Nije odgovarajuće |
| Izbegavanje pada pri pravljenju relacije čiji se nazivi polja razlikuju u veličini slova od naziva polja sloja | nije prijavljeno | [Commit 0f49cb9](https://github.com/qgis/QGIS/commit/0f49cb909732882e4c0b3ba26a6987fff95e29ea) | [Commit c708ca58](https://github.com/qgis/QGIS/commit/c708ca58e81734abed0193d596a451609edd295a) |
| Ispravka dugmadi za dodavanje i uklanjanje bez ikona u prozorima za pravljenje relacija | nije prijavljeno | [Commit 2e81dbc](https://github.com/qgis/QGIS/commit/2e81dbcc50e510afc9033be9a99bfcb2512f6fd9) | Није доступно |
| Ispravka vraćanja prethodnih opcija pravljenja GDAL rastera pri pokretanju algoritma iz istorije obrade | nije prijavljeno | [Commit 645397e](https://github.com/qgis/QGIS/commit/645397e83d88c124e8ca8faa46b304c2e74ec3e9) | [Commit c708ca5](https://github.com/qgis/QGIS/commit/c708ca58e81734abed0193d596a451609edd295a) |
| Ispravka zadavanja trenutnih opcija GDAL profila koje privremeno prepisuje definiciju jednog sačuvanog profila | [#41378](https://github.com/qgis/QGIS/issues/41378) | [Commit 7ff0187](https://github.com/qgis/QGIS/commit/7ff01871d0c72b92070aed3b66f95f7f268ce6e0) | [Commit c708ca58e](https://github.com/qgis/QGIS/commit/c708ca58e81734abed0193d596a451609edd295a) |
| Ispravka pada pri izvršavanju modela iz fajla preko qgis_process sa opcijom \--json | nije prijavljeno | [Commit ccd4fb6](https://github.com/qgis/QGIS/commit/ccd4fb67eb309a077e959df60c0d3556321453da) | [Commit 8bda37c](https://github.com/qgis/QGIS/commit/8bda37ca0f2b914fa5fe9916398a2d08c1ef774d) |
| Kada označavanje dugo traje, ne prazniti platno karte između završenog iscrtavanja slojeva i konačnog stanja | nije prijavljeno | [Commit 1beb1bd](https://github.com/qgis/QGIS/commit/1beb1bdc788ba64f826c54d3ab587fcc5289afb4) | Није доступно |
| Ne prolaziti više puta kroz sve izabrane objekte, po jednom za svako polje, pri otvaranju atributskog obrasca | [#41366](https://github.com/qgis/QGIS/issues/41366) | [Commit c661359](https://github.com/qgis/QGIS/commit/c6613593c72ac0411417d5a9aacf0335d52c4e66) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Ispravka pogrešnog izraza filtera zahteva za objekte kada iscrtavanje zasnovano na pravilima koristi pravilo NOT IN | nije prijavljeno | [Commit a895598](https://github.com/qgis/QGIS/commit/a89559879743242d2b7138c2d3d73179c380af97) | [Commit 5eec9e4](https://github.com/qgis/QGIS/commit/5eec9e42f3e4ddeb17f63a194df7a1f9ccb2e5e5) |
| Tražiti postojeća odredišna polja za rezultate algoritama zbira dužina linija i brojanja tačaka u poligonima pri izvršavanju u režimu izmene na mestu | [#39807](https://github.com/qgis/QGIS/issues/39807) | [Commit 12e8130](https://github.com/qgis/QGIS/commit/12e8130beb0836fe18bf741f5ad26bf599feb84f) | Nije odgovarajuće |
| Ispravka pada kada u projektu nema slojeva | nije prijavljeno | [Commit 039bc20](https://github.com/qgis/QGIS/commit/039bc202733d57e5daaa13d417eb78b2c072851d) | Није доступно |
| \[obrada\] Ispravka izuzetka u filteru lokatora algoritama kada algoritam nema zadatu grupu | nije prijavljeno | [Commit 46dbd8b](https://github.com/qgis/QGIS/commit/46dbd8b2d6275256779c14938de7424ab1053d7a) | [Commit 7ef7b17](https://github.com/qgis/QGIS/commit/7ef7b17f2601bd8ee8f31dc5be7a69b90c89550f) |
| Dodatne metode ponovnog uzorkovanja koje podržava GDAL kao opcije ranog ponovnog uzorkovanja rastera | [#40746](https://github.com/qgis/QGIS/issues/40746) | [Commit 13fbcd1c](https://github.com/qgis/QGIS/commit/13fbcd1cff3dfa31a7c592566de9d2f5be1cf965) | Nije odgovarajuće |
| \[obrada\] Komande alata qgis_process za uključivanje i isključivanje dodataka iz komandne linije | [#41218](https://github.com/qgis/QGIS/issues/41218) | [Commit d140970](https://github.com/qgis/QGIS/commit/d1409703fbc1eff1c80cc0895e53e2764f332e92) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Ispravka providnosti ImageServer slojeva dodatih kroz pregledač | [#41126](https://github.com/qgis/QGIS/issues/41126) | [Commit 9fb554f](https://github.com/qgis/QGIS/commit/9fb554fde0348c3a78aad6070c6c83986e5470ab) | Nije odgovarajuće |
| \[server\] Preskočiti neispravne projekte na početnoj stranici umesto blokiranja cele stranice | nije prijavljeno | [Commit e4a4b83](https://github.com/qgis/QGIS/commit/e4a4b832dff47e552271c8b024eb8105b88483cb) | Nije odgovarajuće |
| Automatsko ažuriranje platna karte i rasporeda koji koriste korisnički koordinatni referentni sistem kada korisnik promeni njegovu definiciju | nije prijavljeno | [Commit ea57cfe](https://github.com/qgis/QGIS/commit/ea57cfea1ff4320b2bd6b7e6be5aea699bdeabe3) | Nije odgovarajuće |
| Ne prikazivati duplirane redove izvora i putanje za lokalne fajlove | nije prijavljeno | [Commit 8aa9c6a](https://github.com/qgis/QGIS/commit/8aa9c6a142523aed85ce74d70b93c04553e13dc0) | Није доступно |
| Ispravka dohvatanja SQL rezultata iz GeoPackage-a | [#40856](https://github.com/qgis/QGIS/issues/40856) | [Commit f65fe3d](https://github.com/qgis/QGIS/commit/f65fe3dbc95a7f38b24271e9fb979eed68823cff) |  |
| Ne birati ulazno polje kao podrazumevano za opcione parametre izraza | [#41063](https://github.com/qgis/QGIS/issues/41063) | [Commit 1fed902](https://github.com/qgis/QGIS/commit/1fed9020a21a3f3deb9cece03ebb533aeae8c6a2) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| \[rasporedi\] Uvek ažurirati oznaku nakon promene teksta | [#40203](https://github.com/qgis/QGIS/issues/40203) | [Commit 5d14c61](https://github.com/qgis/QGIS/commit/5d14c61f224e0f3621f701f96aa499ab355e1888) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Ispravka prikaza svojstava namenjenih samo simbolima ispune, poput filtera prstenova, za linijske simbole u pojedinim kontekstima. | [#33398](https://github.com/qgis/QGIS/issues/33398) | [Commit 9cba248](https://github.com/qgis/QGIS/commit/9cba2489bcde55ee6e072dc7690ff2401928c507) | Nije odgovarajuće |
| Ažuriranje panela stila sloja pri uključivanju i isključivanju stavki legende iz menija stabla slojeva | [#40630](https://github.com/qgis/QGIS/issues/40630) | [Commit 457d661](https://github.com/qgis/QGIS/commit/457d6618ad6e9843b785854cf85ab5a0b815cd8c) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Ispravka iscrtavanja sloja simbola markera vektorskog polja kada je karta rotirana | [#40916](https://github.com/qgis/QGIS/issues/40916) | [Commit 157bdca](https://github.com/qgis/QGIS/commit/157bdcab884dde6523e78897ec1a8618a26b6d06) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Ispravka sloja simbola linije markera koji iscrtava čvorove segmentizovane krive umesto stvarnih čvorova | [#39750](https://github.com/qgis/QGIS/issues/39750) | [Commit 71090b0](https://github.com/qgis/QGIS/commit/71090b077f6968eef2c428d2de74c63c78f3f3a1) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Ispravka dekoracije razmernika koja koristi pogrešan obuhvat karte pri vraćanju projekta | [#40748](https://github.com/qgis/QGIS/issues/40748) | [Commit f1ea5a9](https://github.com/qgis/QGIS/commit/f1ea5a9c560eaba6f3947cc8447d6f25226c2b5d) | [Commit 6b1e67d](https://github.com/qgis/QGIS/commit/6b1e67dd947e41359a7ad3d1a8f44ef1ec20b442) |
| Ispravka nedostajućih stavki menija na desni klik u rezultatima identifikacije nevektorskih slojeva | nije prijavljeno | [Commit 176e972](https://github.com/qgis/QGIS/commit/176e9728c5ebb24f309369878664c2c49dc6eb16) | Nije odgovarajuće |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
