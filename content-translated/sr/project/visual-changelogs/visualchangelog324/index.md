---
HasBanner: false
draft: false
releaseDate: '2022-02-18'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 3.24
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 3.24{#changelog324 }
![image1](images/projects/dce49bc182a307d8b4d60cfa0ba8caede109cf69.png)

Datum objavljivanja: 2022-02-18

In memoriam: izdanje je nazvano „Tisler” po malom norveškom ostrvu koje je rado posećivao Håvard Tveite, preminuo u maju 2021. Bio je veoma aktivan u QGIS zajednici: doprinosio je dokumentaciji, razvio brojne dodatke i brinuo o skladištu za deljenje QGIS resursa, između ostalog. Kartu za orijentiring na početnom ekranu QGIS-a 3.24 izradio je Håvard. Svake godine rado je provodio vreme izrađujući karte na Tisleru.

Želimo i da se od srca zahvalimo programerima, autorima dokumentacije, testerima i svima koji dobrovoljno ulažu svoje vreme i trud, ili finansiraju druge da to rade, kako bi ova izdanja bila moguća. QGIS zajednica se nada da ćete uživati u ovom izdanju! Ako želite da poklonite vreme, novac ili se na drugi način uključite u unapređivanje QGIS-a, posetite [QGIS.ORG](https://www.qgis.org/) i pridružite nam se!

Brz pregled novih funkcija pogledajte na YouTube-u: <https://youtu.be/gVgR4Oxqtkk>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/gVgR4Oxqtkk" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

QGIS podržavaju donatori i članovi pokrovitelji. Aktuelni spisak donatora koji su uplatili veće ili manje priloge nalazi se na našoj [listi donatora](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors). Ako želite da postanete zvanični član pokrovitelj, detalje potražite na [stranici o članstvu pokrovitelja](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships). Sponzorisanje QGIS-a pomaže nam da finansiramo redovne sastanke programera, održavamo infrastrukturu i plaćamo ispravljanje grešaka. Potpun spisak sadašnjih sponzora dat je u nastavku — veliko hvala svima!

{{<fund type="active" >}}

QGIS je slobodan softver i nemate obavezu da plaćate njegovo korišćenje. Naprotiv, podstičemo ljude širom sveta da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da dostupnost alatki za odlučivanje o prostoru doprinosi boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Korisnički interfejs
### Mogućnost: Preuzimanje obuhvata direktno iz karata rasporeda i obeleživača
Praktična ušteda vremena: vidžet obuhvata sada neposredno preuzima i usklađuje obuhvat sa kartama obeleživača i rasporeda projekta.

![image3](images/entries/2dc42086879501e4645c8f6b7bbaba0f90fa4164.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Lakša izrada prilagođenih koordinatnih referentnih sistema
Pri izboru CRS-a nova opcija omogućava neposredan unos prilagođene definicije iz proj ili WKT teksta, bez prethodnog dodavanja u bazu projekcija.

To je jednostavnije za jednokratnu prilagođenu projekciju, na primer preglednu kartu sa projekcijom određenom za zadatu geografsku širinu i dužinu.

![image4](images/entries/c0053c5fd55a77bc13f8e92bbf9d27ecd57535e4.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Симбологија
### Mogućnost: Pomeraj markera i crtica duž linije u procentu dužine, uključujući negativne pomeraje
*Pomeraj duž linije* sada se može zadati procentualno za linije markera i crtica, prema ukupnoj dužini linije.

Kada je pomeraj veći od dužine **zatvorenog** prstena, nastavlja se kružno oko njega. Na primer, 150% odgovara pomeraju od 50% dužine zatvorenog prstena.

Mogući su i negativni *pomeraji duž linije* zatvorenog prstena, koji se računaju unazad.

![image5](images/entries/78402d91402744c434c0501a4fa078b686f31251.webp)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Primena prvog i poslednjeg temena na svaki deo višedelnih geometrija
Nova opcija linija markera i crtica određuje da li se prvo i poslednje teme odnose na svaki deo višedelne linije ili poligona zasebno ili samo na prvo i poslednje teme cele geometrije.

![image6](images/entries/49ea4f5c6e67426b41fefcdcb38cb3625e03bd34.gif)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Postavljanje „na temena” zamenjeno postavljanjem „na unutrašnja temena”
Novi režim *Na unutrašnjim temenima* postavlja simbole samo na **unutrašnja** temena, bez prvog i poslednjeg.

Stari režim stavljao je simbole i na krajnja i na unutrašnja temena, pa je bilo gotovo nemoguće dati krajevima **drugačiji** marker. Nova opcija to lako omogućava!

Uz nove opcije sa poljima za potvrdu, za prikaz na svim temenima uključite prvo, poslednje i unutrašnja temena.

![image7](images/entries/4eaf67cc6d084f5f22f2dea6bdac9b62ab0ae25a.webp)

Razvoj ove mogućnosti finansirao je North Road zahvaljujući SLYR-u

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Opcije položaja linija markera i crtica sada su polja za potvrdu umesto međusobno isključivih dugmadi
Lakše se izrađuju linije sa markerima na prvom **i** poslednjem temenu, uz druge korisne kombinacije!

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Model boja za interpolaciju preliva
Interpolacija pojedinačnih crvenih, zelenih i plavih kanala ponekad daje mutne sive srednje tonove. Alternativna interpolacija tona, zasićenosti i svetline ili vrednosti izbegava nezasićene srednje tonove i daje prijatnije prelive.

Model se sada može zadati za svaku tačku višestepenog preliva, radi kontrole tehnike interpolacije. Može se odrediti i smer interpolacije tona u HSL/HSV modelu, da bi se izbegao neželjeni prolazak kroz ceo dugini spektar.

Ovaj [video](https://user-images.githubusercontent.com/1829991/140872101-b6d7dd66-3595-4584-8e1a-0a384f5ec82d.mp4) poredi mutne srednje tonove RGB interpolacije sa živim tonovima HSL/HSV interpolacije.

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Podesive sličice u upravljaču stilovima
Novi klizač kontroliše veličinu sličica u upravljaču stilovima, jer su ponekad premale za dobar prikaz simbola.

![image8](images/entries/48ee80e3b2307562c724664ce3d59fa8ac7cf477.webp)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Simboli „Lineburst”
Novi tip sloja simbola „Lineburst” iscrtava preliv preko **širine** linije, za razliku od interpolirane linije sa prelivom duž **dužine**. To je linijska varijanta Shapeburst ispune!

![image9](images/entries/e205aa8113a089b9911726a45b0c198e79af0b6b.webp)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u!](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Simboli rasterske linije
Novi tip linijskog simbola iscrtava rastersku sliku prateći oblik linije. Otvara mnoge mogućnosti simbolike, naročito za karte u stilu ručnog crteža ili slike.

Mogu se podesiti:
- putanja slike, uključujući definisanje podacima
- širina linije
- neprozirnost
- stilovi spoja i završetka linije

![image10](images/entries/fa66229ff4db5e654b673579cde7d58dff4cc85d.webp)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Ponašanje isecanja ispune linijskom šarom
Sada kontrolišete kako se linije šare isecaju na poligon. Opcije su:
- **Iseci samo tokom iscrtavanja**: linije pokrivaju ceo *granični okvir*, a zatim se isecaju pri crtanju. Njihovi krajevi nisu vidljivi, kao u starijim izdanjima.
- **Iseci linije pre iscrtavanja**: linije se pre crtanja isecaju na *tačan oblik* poligona. Krajevi, uključujući stilove i markere, vidljivi su i ponekad prelaze granicu, zavisno od podešavanja.
- **Bez isecanja**: linije pokrivaju ceo granični okvir objekta

![image11](images/entries/d6195c4a0b58fd7a1f076e7d74dc82d85f453fcc.webp)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Bolje iscrtavanje ispuna linijskom šarom
Pri vektorskom izvozu u PDF/SVG ili dinamičkim svojstvima linijskog podsimbola sada se automatski prelazi na iscrtavanje pojedinačnih linija. Ranije su se uvek koristile pločice šare, često sa neželjenim artefaktima i vidljivim spojevima.

Prednosti promene uključuju:
- Manje PDF/SVG datoteke, jer se linijske šare ne čuvaju kao rasterske slike
- Lakšu naknadnu izmenu PDF/SVG-a u Inkscape-u ili Adobe Illustrator-u, jer se svaka linija može zasebno urediti.
- Kvalitetniji PDF/SVG izlaz nezavisan od DPI-ja i stepena uvećanja
- Bez vidljivih artefakata pri određenim uglovima, rastojanjima ili stilovima linije

Otvara i nove stilove simbola, na primer:
- šare u kojima pojedinačne linije menjaju boju, širinu, crtice i drugo
- šare sa linijama markera u središnjoj tački i slično
- efekte generatora geometrija po liniji: talasaste šare, ručno crtane stilove i drugo

![image12](images/entries/ddab2e2d054c9535c86e7a94c2045e9ffa2b0b48.webp)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Ugao rotacije tačkastih šara
Sada se može zadati ugao rotacije cele tačkaste šare, što je veoma korisno pri preklapanju više takvih ispuna!

![image13](images/entries/f43cb7d8a69d6765a0873888cbe6cc7f17bb8c51.gif)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Nasumični pomeraji tačaka šare
Opciono podešavanje nasumično pomera svaku tačku šare do zadatog rastojanja po x ili y. Najveći pomeraj može biti u milimetrima, tačkama, jedinicama karte ili procentu širine ili visine šare.

Opciono seme slučajnih brojeva sprečava skakanje šare pri osvežavanju. Podržane su i vrednosti definisane podacima.

Za razliku od *ispune nasumičnim markerima*, pomerena tačkasta šara zadržava približno pravilan raspored jer je ograničena mrežom. Tako nastaju polunasumične ispune bez praznina i preklapanja, dok potpuno nasumična ispuna ponekad daje grupe tačaka ili neželjene praznine.

![image14](images/entries/1ccd4651fd333335c687c1195322df4b49f59b6f.webp)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Koordinatni referentni režim linijskih i tačkastih šara
Novi koordinatni režim podešava oslonac linijske i tačkaste šare, omogućavajući lepo poravnanje preko susednih i preklopljenih objekata.

![reljef](https://changelog.qgis.orgimages/entries/e36d0e51676a76cf1655adc1453fd2a2e8a449b6.gif)

![image16](images/entries/afd8b9d9b32f494472a3787323764d9266f6f6ff.gif)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Isecanje markera tačkaste šare
Nova opcija određuje kako se markeri tačkaste šare isecaju:
- **Iseci na oblik**: granica oblika odseca markere, kao u ranijim verzijama
- **Centroid markera unutar oblika**: marker se crta samo ako mu je centroid unutar oblika i **ne** iseca se granicom
- **Ceo marker unutar oblika**: marker se crta samo ako potpuno staje u oblik
- **Bez isecanja**: ceo marker crta se ako je **bilo koji** njegov deo unutar oblika

![image17](images/entries/4fcff106088f49e8828b8dfcbaa0867c7735aa71.webp)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Izrazi za trouglaste, četvrtaste i zakrivljene talase
Nove funkcije izraza prave talasaste linije duž granica geometrije. Dostupno je više oblika, uključujući:
- Talas nalik sinusnom
- Троугаоно
- Квадрат

Dodate su i funkcije za pravilne ili nasumične talase.

Sa generatorima geometrija ovi izrazi omogućavaju veoma napredne kartografske efekte!

![image18](images/entries/fc0f7dd38a16926620e0d1d62cce022b9d2618e5.webp)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Postavljanje oznaka
### Mogućnost: Procenti za veličinu tekstualnog bafera, pomeraj i zamućenje senke
Veličina bafera teksta, pomeraj senke i poluprečnik zamućenja sada se mogu zadati kao procenat veličine fonta. Komponente se tako usklađeno skaliraju pri promeni veličine teksta umesto zasebnog ručnog prilagođavanja.

![image19](images/entries/4e05a38133304694f05b0c70e73750436581f3ef.gif)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Položaji oznaka definisani tačkastim geometrijama
Položaj oznake definisan podacima sada se može vezati za polje ili izraz tačkaste geometrije, umesto samo dva zasebna numerička polja x i y.

Alatkom *Pomeri oznaku* tada se menja položaj i čuva kao tačkasta geometrija u tom atributu.

![image20](images/entries/0d4347d53e5b2383aab0b5207dcc9dd6317faf3f.webp)

Razvoj ove mogućnosti finansirala je švajcarska grupa korisnika QGIS-a

Ovu mogućnost je razvio [Damiano Lombardi](http://OPENGIS.ch)
### Mogućnost: Razvučen tekst oznaka i tekstualnih formata
Tekst se može horizontalno razvući ili sabiti procentualnim faktorom. Umerena primena pomaže da stane dodatni tekst, ali preterivanje može dati veoma loše rezultate!

**Napomena:** Zahteva Qt 6.3+ ili KDE granu 5.15. U ostalim izgradnjama opcije su skrivene.

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Приказивање
### Mogućnost: Iscrtavanje slojeva kao grupe
Još jedno kartografsko unapređenje koje otvara nove mogućnosti simbolike i vizuelizacije!

Ranije su grupe u stablu samo organizovale projekat, bez uticaja na iscrtavanje članova. U QGIS-u 3.24 opcija *Iscrtaj kao grupu* prikazuje sve članove kao jedinstven spljošten objekat.

Opcija je u panelu stilizovanja pri izboru grupe. Podešavaju se i ukupna neprozirnost, mešanje i efekti cele grupe.

Za članove grupe sa opcijom *Iscrtaj kao grupu* dostupni su dodatni režimi mešanja koji isecaju sadržaj. Na primer, prikaz jednog sloja može se iseći sadržajem drugog sloja maske!

![image21](images/entries/aa14990a802d70d0302c5441ea955248bc1dd40d.webp)

Razvoj ove mogućnosti finansirao je Andrew Fletcher.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Linijske šare pri pretvaranju Mapbox GL stilova vektorskih pločica
Novi rasterski linijski simbol omogućava ispravan prikaz Mapbox GL linijskih šara novih vektorskih pločica.

![image22](images/entries/8a1550b27e8d8252b4b79267b0cef1c72ff10659.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Pozadinski stilovi Mapbox GL vektorskih pločica
Unapred zadate pozadine Mapbox GL stilova sada se ispravno iscrtavaju, što znatno poboljšava tamne stilove!

![image23](images/entries/38d362b08812fcb3d9129f2f8881d3bf02e77703.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
## 3D mogućnosti
### Mogućnost: Z redosled oblaka tačaka u 2D
Oblaci tačaka mogu se iscrtavati prema Z vrednosti. Redosled *odozdo nagore* stavlja više tačke preko nižih i daje izgled prave ortofoto slike. Obrnuti redosled *odozgo nadole* prikazuje scenu kao gledanu odozdo.

![image24](images/entries/7edd9bfb77f56b17d2c74c43a8ca1a8ab7456298.webp)

Razvoj je finansiran [grupnim finansiranjem unapređenja visinskih podataka i oblaka tačaka u QGIS-u](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis/)

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Usidravanje i izdvajanje 3D prikaza
Usidrivi 3D vidžeti ponekad se nezgodno pomeraju i menjaju veličinu jer se ponovo usidre. U QGIS-u 3.24 mogu se pretvoriti u samostalne prozore i vratiti, pa se njima upravlja kao običnim prozorima aplikacije.

![image25](images/entries/0ee88178c41fb6f57e0cc9ebe92256c58cfd9f55.gif)

Razvoj je finansiran [grupnim finansiranjem unapređenja visinskih podataka i oblaka tačaka u QGIS-u](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis/)

Ovu mogućnost je razvio [Nedjima Belgacem (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Upravljač 3D prikazima
Ranije bi zatvoren 3D prikaz i sva njegova podešavanja nestali posle čuvanja i ponovnog otvaranja projekta. Novi *upravljač 3D prikazima* vodi spisak i omogućava uklanjanje, preimenovanje i dupliranje!

Novi meni *3D prikazi karte* sadrži sve napravljene 3D prikaze za brz pristup!

![image26](images/entries/4a38d45cc87a5068e3729f2d0091067178975164.webp)

Razvoj je finansiran [grupnim finansiranjem unapređenja visinskih podataka i oblaka tačaka u QGIS-u](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis/)

Ovu mogućnost je razvio [Nedjima Belgacem (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Bolje kretanje kamerom
Prethodni podrazumevani režim ponekad se neobično ponašao pri pomeranju, rotaciji i zumiranju. Posle brojnih unapređenja, od verzije 3.24 kretanje je prirodnije i slično drugim 3D GIS programima.

Detalji: [Ispravljanje problema terena i kamere u 3D](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/215)

Razvoj ove mogućnosti finansiran je grantom QGIS.org (2021)

Ovu mogućnost je razvio [Nedjima Belgacem (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Rasporedi za štampu
### Mogućnost: Potpuno oblikovanje teksta oznaka rasporeda
Umesto zaobilaznih HTML/CSS postupaka za senke i slične efekte, u verziji 3.24 poznata svojstva teksta oznaka dostupna su i u rasporedima: senke, baferi, pozadine, razmaci slova i reči i drugo.

![image27](images/entries/42e4f30b9e1adc647a7b7ef774186d8b90374a9f.gif)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Izrazi
### Mogućnost: Funkcija geometry_type
Nova funkcija `geometry_type` vraća opšti tip geometrije: „Point”, „Line” ili „Polygon”.

![image28](images/entries/503ad2cbcbf9b3ac0b46a624fe4d501dbf2db89d.webp)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Sortiranje overlay_intersects prema veličini preseka
Funkciji `overlay_intersects` dodata su dva opciona argumenta:
- **return_details**: važi samo sa izrazom; true vraća listu mapa sa ključevima „id” objekta, „result” izraza i „overlap”, a za poligon i „radius” najvećeg upisanog kruga.
- **sort_by_intersection_size**: važi samo sa izrazom; true sortira rezultate opadajuće prema vrednosti preklapanja.

![image29](images/entries/74ef8569e9142ace7235302fd562a6729821ee7e.webp)

Razvoj ove mogućnosti finansirao je [kanton Zoloturn, Amt für Geoinformation](https://geo.so.ch/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Nazivi svih polja pri izradi izraza
Radi uštede vremena uređivač izraza sada nudi nazive svih polja svih slojeva projekta. Dvostruki klik dodaje naziv kao tekstualnu vrednost (`'field_name'`).

![image30](images/entries/e08ee30c934aa44f05b3037531e9502fd0d1feee.webp)

Razvoj ove mogućnosti finansirala je ARPA Piemonte

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Funkcija represent_attributes
Funkcija vraća mapu sa nazivima atributa kao ključevima i njihovim podešenim prikaznim vrednostima, koje zavise od vidžeta svakog atributa.

Funkcija prima nula, jedan ili više argumenata:
- Bez parametara vraća prikaz atributa **tekućeg objekta** tekućeg sloja.
- Samo sa parametrom „feature” vraća prikaz atributa zadatog objekta tekućeg sloja.
- Sa parametrima „layer” i „feature” vraća prikaz atributa zadatog objekta zadatog sloja.

![image31](images/entries/2d81dc010346379fa47fb7f2e301f41d0b7f42fb.webp)

Razvoj ove mogućnosti finansirao je kanton Zoloturn

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Najmanja površina preklapanja i poluprečnik kruga u overlay_intersection
Funkciji `overlay_intersection()` dodata su dva opciona argumenta:
- `min_overlap`: za poligone najmanja površina preseka u kvadratnim jedinicama tekućeg objekta; za linije najmanja dužina u njegovim jedinicama. Ako presek ima više delova, vraća se kada bar jedan dostiže zadatu vrednost.
- `min_inscribed_circle_radius`: samo za poligone, najmanji poluprečnik najvećeg upisanog kruga preseka u jedinicama objekta. Kod više poligona bar jedan mora dostići vrednost. Osnovni GEOS predikat opisan je u PostGIS funkciji ST_MaximumInscribedCircle.

![image32](images/entries/c94c8c8c3879b90c6c0a602d8d932c505a9a6868.webp)

Razvoj ove mogućnosti finansirao je kanton Zoloturn

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Funkcija map_prefix_keys
Nova funkcija `map_prefix_keys` prima mapu i prefiks i vraća mapu sa prefiksom ispred svih ključeva.

Primer: `map_prefix_keys(map('1','one','2','two'), 'prefix-')`

vraća: `{ 'prefix-1': 'one', 'prefix-2': 'two' }`

![image33](images/entries/f8f2becdcaaa40fb07b3bb875928b3edcbdedcfc.webp)

Razvoj ove mogućnosti finansirao je kanton Zoloturn

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Funkcije densify_by_count i densify_by_distance
Ove mogućnosti, ranije dostupne samo u Obradi, sada se mogu koristiti u izrazima!

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Nezavisna rotacija delova višedelnih geometrija izrazom rotate
Nova opcija „per_part” funkcije „rotate” rotira svaki deo oko sopstvenog središta, umesto centra cele geometrije. Namenjena je kartografskom korišćenju rotacije u generatorima geometrija.

![image34](images/entries/c70899168f010b55fedad4b28e90aab687158a80.gif)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Funkcija apply_dash_pattern
Nova funkcija primenjuje šaru crtica na geometriju i vraća MultiLineString sa iscrtkanim linijama ili prstenovima ulaza.

Pravilima se podešava šara na krajevima linija. Uz početno ili krajnje pravilo opcija prilagođavanja određuje da li se menjaju i crtice i praznine ili samo jedne.

Može se zadati i pomeraj početka unutar šare.

![image35](images/entries/ba54e83091593860e9e61425565b085ad082f5ff.webp)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Funkcija scale
Nova funkcija skalira geometriju. Kao rotate, prihvata opcionu tačku oslonca; ako nije zadata, koristi središte graničnog okvira.

![image36](images/entries/6dd5dd5783c501d294a289cfbdabf9ce58b4c481.webp)

Razvoj ove mogućnosti finansirao je [North Road zahvaljujući SLYR-u](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Filtriranje po više atributa u get_feature
Funkcija `get_feature` sada podržava više atributa prosleđivanjem niza vrednosti filtera.

Ovu mogućnost je razvio [Alex](https://github.com/roya0045)
## Upravljanje podacima
### Mogućnost: Višestruko uređivanje relacija
Novi režim uređivača relacija brzo dodaje podređene objekte većem broju nadređenih. Na primer, izaberete više stabala i jednim klikom svima dodate stavku održavanja.

![image37](images/entries/c610c679ea1906d12ca9d4893e60796fd8a3ecab.gif)

Razvoj ove mogućnosti finansirao je [QGIS Model Baker](https://opengisch.github.io/QgisModelBaker)

Ovu mogućnost je razvio [Damiano Lombardi, OPENGIS.ch](https://github.com/domi4484)
## Metapodaci i MetaSearch
### Mogućnost: OGC API - Records u MetaSearch-u
MetaSearch sada podržava standard [OGC API - Records](https://ogcapi.ogc.org/records) (OARec), naslednika OGC:CSW u razvoju OGC API-ja, kao što je OGC API - Features naslednik WFS-a.

Standard je još u razvoju, a javni OGC RFC planiran je za prvi kvartal 2022. Imajte u vidu da se nacrt može menjati narednih meseci. Treba dodatno razraditi izvršive veze, što bi trebalo znatno da unapredi CSW postupak objavi/pronađi/poveži.

Ovo je veliki dobitak za jednostavniju pretragu i dugoročno pomaže korisnicima i dobavljačima.

![image38](images/entries/5422b5fd0f6fce0bff486b0268a425f7498b1efc.webp)

Ovu mogućnost je razvio [Tom Kralidis](https://github.com/tomkralidis)
## Obrasci i vidžeti
### Mogućnost: Slanje obrazaca HTTP POST radnjama
QGIS 3.24 ima dve nove HTTP POST radnje, nalik postojećoj `Open` radnji koja koristi HTTP GET.

Razlikuju se kodiranjem podataka obrasca:
1. application/x-www-form-urlencoded
2. multipart/form-data

U oba slučaja podaci se prosleđuju radnji u URL-kodiranom URL-u.

Nova funkcija `url_encode(<map>)` pretvara rečnik, odnosno mapu, u kodirani format.

Odgovor se čuva u privremenoj datoteci, a zatim otvara kroz sistemski `QDesktopServices::openUrl()`.

![image39](images/entries/7d4d7ec8aa1eb9c16be7e2e8dad3af8c6fc900a1.webp)

Razvoj ove mogućnosti finansirao je kanton Zoloturn

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Dugme za tabelu atributa filtriranih objekata
Obrascu atributa u režimu pretrage dodato je dugme koje otvara tabelu samo sa podudarnim objektima.

![image40](images/entries/1dfb86fa1bec6a73056c703ae49504cc2b61fb7a.gif)

Razvoj ove mogućnosti finansirala je ARPA Piemonte

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Alatke za analizu
### Mogućnost: Metoda zaobljenosti zakrivljenog poligona
Klasa `QgsCurvePolygon` dobila je metodu zaobljenosti po formuli `Roundness = (4 * pi * Area) / Perimeter^2`.

Dodati su i izraz i algoritam obrade. Algoritam pravi novi sloj sa zaobljenošću svakog objekta u novom polju.

![image41](images/entries/0ebc31c2437a3f5595257edd778d3f2fcbca9486.webp)

Ovu mogućnost je razvio [Antoine Facchini](https://github.com/Koyaani)
## Обрада
### Mogućnost: Algoritam izdvajanja oznaka
Nova alatka „Izdvoji oznake” izdvaja podatke oznaka iz iscrtane karte zadatog obuhvata i razmere.

Podaci uključuju položaj kao tačkastu geometriju, naziv sloja, ID objekta i izgled: rotaciju, tekst, poravnanje, porodicu, veličinu i debljinu fonta i drugo.

Algoritam pravi i podrazumevani stil bez simbola, sa oznakama, pa se sačuvani sloj može prevući u projekat i dobiti isti prikaz oznaka.

Ako je zadata tema karte, oznake prate njenu vidljivost i simboliku. U suprotnom koriste trenutno vidljive slojeve projekta.

![image42](images/entries/b2149ac307c233bac0cfcb25166a573c8d55d200.webp)

Razvoj ove mogućnosti finansirao je [TEKSI](https://www.teksi.ch/)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Opcioni izlazni obuhvat GDAL rasterskog kalkulatora
Sa GDAL-om 3.3 ili novijim algoritam rasterskog kalkulatora prima opcioni izlazni obuhvat. Za velike skupove time se često izbegava izrada posrednog isečenog rastera.

![image43](images/entries/7ebbfa145decc6a81678410d53e4d96709d6b2c7.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Opcioni obuhvat GDAL isecanja rastera maskom
Algoritmu GDAL isecanja maskom dodat je opcioni obuhvat, koristan za velike rastere.

![image44](images/entries/08731bc9d93110cb048f5ac8c9256c9b7556694d.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Prerada istorije obrade
QGIS 3.24 delimično realizuje okvir [QEP 130](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/130) i prenosi istoriju obrade u njega.

Fleksibilniji pristup dopušta neograničene dodatne podatke o alatki: sve ulazne parametre, rezultate i ceo tekst dnevnika. Istorija se sada čuva u SQLite bazi umesto teksta, radi efikasnijeg čuvanja, dobijanja i filtriranja.

Okvir se može proširiti i na druge korisničke radnje, poput izmena projekta i izvoza rasporeda!

U budućnosti ćemo dalje širiti dijalog istorije. U verziji 3.24 dodate su mogućnosti:
- Desni klik na zapis nudi kopiranje parametara kao odgovarajuće komandne linije „qgis_process”, radi lakog izvršavanja iz terminala.
- Desni klik nudi i „Kopiraj kao JSON” za ulazne parametre i podešavanja algoritma

![image45](images/entries/d20797cd802b8ecea77a8e1e1d96bf5fcc075f86.webp)

Razvoj je finansirao [Istraživački institut za prirodu i šume](https://www.inbo.be/en), flamanska vlada

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Napredne radnje dijaloga obrade
Dodate su radnje **kopiraj kao qgis_process komandu** i **kopiraj/nalepi kao JSON**. Zajedno omogućavaju:
- Jednostavno kopiranje odgovarajuće PyQGIS komande sa parametrima dijaloga
- Jednostavnu izradu qgis_process komandi kroz interfejs, i za složene vrednosti poput određenih izlaznih slojeva GeoPackage-a
- Kopiranje podešavanja dijaloga kao teksta, radi čuvanja i kasnijeg vraćanja nalepljivanjem.
- Kopiranje u JSON format koji qgis_process prihvata, sa jasnim oblikom i za složene parametre poput TIN interpolacije.

![image46](images/entries/d372e3463624cffbf522dd16d72d17570a7c511b.webp)

Razvoj je finansirao [Istraživački institut za prirodu i šume](https://www.inbo.be/en), flamanska vlada

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Jedna PDF datoteka iz algoritma izvoza atlasa
Algoritam izvoza atlasa kao PDF-a sada može ceo raspored izvesti u jednu objedinjenu datoteku.

![image47](images/entries/ced24ad63c3ff2bf6d47b975a965e6a0b9b28466.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Modeli projekta u meniju Projekat
Novi podmeni Projekta prikazuje modele obrade sačuvane u projektu za brzo pojedinačno ili grupno pokretanje!

![image48](images/entries/46c8c42ecd96ab046c3e8fcf944607621f43b2f8.webp)

Razvoj ove mogućnosti finansirao je kanton Zoloturn

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Parametar odredišta i izlaz oblaka tačaka u obradi
Podrška oblacima tačaka proširena je:
- Ispravkom filtriranja oblaka tačaka u parametrima vidžeta zasnovanog na `QgsProcessingMapLayerComboBox`
- Novim tipovima odredišnog parametra i izlaza oblaka tačaka sa vidžetima, trenutno korisnim spoljnim dobavljačima i dodacima
- Izlaganjem novih parametara omotaču `algfactory`

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Podrška za polja nizova
U QGIS-u 3.24 polja nizova potpuno su podržana u sledećim algoritmima obrade:
- Preuredi polja;
- Agregacija;
- Dodaj polje u tabelu atributa;
- Algoritam kalkulatora polja; i
- Napredni Python kalkulator polja

Razvoj ove mogućnosti finansirao je [SwissTierras Colombia](https://www.swisstierrascolombia.com/)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
## Opcije aplikacije i projekta
### Mogućnost: Argument qgis_process \--no-python
Novi opcioni komandni parametar preskače pokretanje Obrade sa Python podrškom kada nije potrebna, što znatno ubrzava pokretanje qgis_process-a!

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Isključivanje obrade neispravnih slojeva pri pokretanju
Nova komandna opcija programa `qgis` isključuje podrazumevani dijalog projekta sa nedostajućim ili neispravnim slojevima:

    [--skipbadlayers]       don't prompt for missing layers
    
Primer poziva: `./qgis --skipbadlayers` ili `./qgis -B`

Korisno je za automatizaciju i naknadne postupke koji ne treba da budu prekinuti pri pokretanju. Nedostajući slojevi se zanemaruju, ali ostaju označeni kao neispravni na spisku.

Mogućnost je predložio Giuseppe Baiamonte i programirana je uživo tokom otvorenog dana QGIS-a 17. decembra 2021.

![image49](images/entries/3b60790eb1b2f970940e9280d3eccee6a6f2b8f9.webp)

Ovu mogućnost je razvio [Tim Sutton](https://github.com/timlinux)
### Mogućnost: Parametri qgis_process-a kao JSON objekat kroz stdin
Novi mehanizam podržava složene ulazne parametre algoritama komandne alatke qgis_process.

Da bi se parametri zadali kroz stdin, komanda mora imati oblik
``` 
qgis_process run algid -
```
sa završnim `-` umesto uobičajenog spiska argumenata.

JSON objekat mora sadržati ključ „inputs”, mapu ulaznih vrednosti.
``` 
echo "{"inputs": {\"INPUT\": \"my_shape.shp\", DISTANCE: 5}}" | qgis_process run native:buffer -
```
Može uključiti i dodatna podešavanja: jedinice rastojanja i površine, elipsoid i putanju projekta:
``` 
{
    'ellipsoid': 'EPSG:7019',
    'distance_units': 'feet',
    'area_units': 'ha',
    'project_path': 'c:/temp/my_project.qgs'
    'inputs': {'DISTANCE': 5, ..... }
}
```
Zadavanje parametara kroz stdin automatski uključuje \--json format rezultata.

Važan razlog unapređenja je podrška tipovima parametara poput agregacija u R bibliotekama qgis_process!

Razvoj je finansirao [Istraživački institut za prirodu i šume](https://www.inbo.be/en), flamanska vlada

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Direktno pokretanje Python algoritama kroz qgis_process
qgis_process sada pokreće Python algoritam navođenjem putanje .py datoteke umesto ID-ja algoritma ili putanje modela!

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Dobavljači podataka
### Mogućnost: Razumljivije greške XYZ rastera, WMS-a i vektorskih pločica
Greške servera u XYZ, vektorskim i WMS zahtevima prikazuju se u traci poruka. Opisi su jasniji i korisniji, uz izvorni tekst greške odgovora kad god je moguće!

![image50](images/entries/006a532d89422cfe5ddb6638ae635384e4f8b8f2.gif)

Razvoj ove mogućnosti finansirao je [MapTiler](https://www.maptiler.com/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Mogućnost: Ugrađena veza Mapzen Global Terrain pločica
QGIS podržava Terrarium DEM format WMS/XYZ slojeva i neposredno dodavanje Mapzen Global Terrain pločica sa AWS-a. Nova MapZen stavka nalazi se u XYZ odeljku pregledača, kao odmah dostupan globalni DEM izvor. Pogledajte i <https://registry.opendata.aws/terrain-tiles/>

![image51](images/entries/68cfde8b146eb42d4e75fd089adb2fbe8e7e5012.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: HMAC SHA256 autentifikacija za MapTiler
Nova metoda autentifikacije za MapTiler koristi token šifrovan HMAC-SHA256 metodom.

![image52](images/entries/3f4f8ef8eef605c25bf84e0e86420c6493e02729.webp)

Razvoj ove mogućnosti finansirao je [MapTiler](https://www.maptiler.com/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Mogućnost: Parametar šablona {usage} za XYZ rasterske i vektorske pločice
Pored {x}, {y}, {z}, XYZ rasteri i vektorske pločice sada podržavaju {usage}, koji se zamenjuje kontekstom zahteva.

Moguće vrednosti konteksta su:
- **view** - zahtev iz 2D ili 3D prikaza karte
- **export** - izvoz sloja ili kvalitetnog rasporeda za štampu; pregledi u uređivaču rasporeda smatraju se prikazom „view”
- **unknown** - drugi, nepoznat izvor zahteva

MapTiler tako prepoznaje kontekst korišćenja pločica radi odgovarajućeg obračuna.

Razvoj ove mogućnosti finansirao je [MapTiler](https://www.maptiler.com/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Mogućnost: Pretvaranje WMTS/XYZ rastera u teren (DEM)
QGIS 3.24 pretvara WMTS/XYZ skupove u jednokanalni raster pokretnog zareza prema unapred zadatoj šemi kodiranja.

Opcija i šema, trenutno „MapTiler Terrain RGB” ili „Terrarium Terrain RGB”, biraju se u izvornim podešavanjima XYZ veze ili upravljaču pri dodavanju WMST sloja.

Izabrani pretvarač menja RGB vrednosti u brojeve pokretnog zareza za svaki piksel. Sloj je zatim spreman za pseudoboje ili senčeni reljef!

![image53](images/entries/6010ce9b5ad8a9d4bc3130b537c74a567be6df23.webp)

Razvoj ove mogućnosti finansirao je [MapTiler](https://www.maptiler.com/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Mogućnost: Polja nizova u privremenim slojevima
Polja nizova sada možete neposredno dodati pri izradi privremenog sloja. Ranije su bila podržana, ali nije bilo načina za dodavanje pri izradi.

![image54](images/entries/57bd4059d12ad5ef94acb42989824a746de92582.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: JSON polja novih GeoPackage slojeva
JSON polja sada se mogu neposredno izraditi pri pravljenju GeoPackage sloja, što ranije nije bilo moguće iako ih je format podržavao.

![image55](images/entries/a96a3edb24bb7e7132fdb353b77ea1a1c98ed9ef.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Promena tipova razgraničenog teksta i druga unapređenja
Dobavljač razgraničenog teksta dobio je više unapređenja u verziji 3.24:

**Podrška i automatsko prepoznavanje logičkog tipa**

Logički tipovi automatski se prepoznaju kada svi zapisi kolone sadrže neku od sledećih vrednosti, bez razlikovanja veličine slova:
- t/f
- true/false
- yes/no
- 0/1

Logička polja prepoznaju se i iz CSVT datoteke, GDAL/GeoCSV formata, na primer

`Integer(Boolean)`

Mogu se dodati sopstveni tekstualni prikazi TRUE/FALSE, na primer lokalizovano „da” i „ne”.

**Promena tipa kolone**

Tipovi se prvo brzo određuju ograničenim pregledom, zatim punim pregledom u posebnoj, prekidivoj niti bez blokiranja interfejsa. Prikazuju se kao padajuće liste i korisnik ih može promeniti.

**Bolja CSVT podrška**.

CoordX, CoordY, Point(X/Y) i WKT prepoznaju se prema <https://giswiki.hsr.ch/GeoCSV>

![image56](images/entries/998275eaa241752a63c889c4c428948f6702d7ed.webp)

Razvoj ove mogućnosti finansirao je grad Freiburg im Breisgau

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: HTTP autentifikacija prilagođenim zaglavljima
Nova metoda mrežnih zahteva podržava autentifikaciju korisnički zadatim HTTP zaglavljima, uključujući više prilagođenih zaglavlja.

Korisna je, na primer, za WMS sa API ključem u zaglavlju `X-API-KEY`, koje QGIS sada može slati radi autentifikacije.

![image57](images/entries/72f6e13c97be1a5e3e4d3aafdee9eef6d77a5bfe.webp)

Ovu mogućnost je razvio [Tom C](https://github.com/Cumminsc9)
### Mogućnost: Dodatne PostGIS geometrijske kolone kao referencirane geometrije
Prema [ovoj diskusiji](https://github.com/qgis/QGIS/pull/45007), dodatne geometrijske kolone Postgres dobavljača dostupne su kao QgsReferencedGeometry. To olakšava API pristup i korišćenje za položaj oznaka umesto geometrije objekta. U tabeli se prikazuju kao `WKT [CRS User-Friendly Identifier]`.

Mogu se koristiti u izrazima i svojstvima položaja oznaka, vezivanjem svojstva tačke za drugu geometrijsku kolonu. Ako je tip Geometry, pomeranje oznake automatski ažurira kolonu. Tekstualna kolona takođe može predstavljati drugu geometriju, na primer:

    geom_from_wkt("my wkt string field")
    
Tada je kolona samo za čitanje.

Na primer, sa dodatnom geometrijskom kolonom u izrazima sada možete:

    buffer("my_second_geom_column", 10)
    
i to će raditi.

{{<rich-box-start icon="⚠️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-6" >}}
##### Упозорење
Ovo menja ponašanje postojećih projekata.

{{<rich-content-end >}}

{{<rich-box-end >}}

![image58](images/entries/2f2169f6a9927916d3841b63333982a5417a3a0c.webp)

Razvoj ove mogućnosti finansirao je [OPENGIS.ch](https://www.opengis.ch)

Ovu mogućnost je razvio [Matthias Kuhn, OPENGIS.ch](https://github.com/m-kuhn)
## QGIS Server
### Mogućnost: Bolja kontrola lanca serverskih filtera i odgovora
Novi filteri kontrolišu lanac poziva povratnim funkcijama koje vraćaju vrednost za zaustavljanje prosleđivanja, radi bolje kontrole toka podataka i odgovora.
- Zastarele su metode `bool QgsFilter::onRequestReady()`, `bool QgsFilter::onSendResponse()`, `bool QgsFilter::onResponseComplete()`
- Dodate metode `bool QgsFilter::onRequestReady()`, `bool QgsFilter::onSendResponse()`, `bool QgsFilter::onResponseComplete()` vraćaju logičke vrednosti za kontrolu toka
- Kontrola toka u `QgsFilterResponseDecorator::flush()`

Ovu mogućnost je razvio [David Marteau](https://github.com/dmarteau)
## Značajne ispravke
### Ispravke grešaka autora Alessandro Pasotti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| Pogrešna projekcija rastera na HiDPI ekranima | [#46882](https://github.com/qgis/QGIS/issues/46882) | [PR #46931](https://github.com/qgis/QGIS/pull/46931) | Treba uraditi |
| Naslov upravljača izvorima podataka nije prevodiv | [#46929](https://github.com/qgis/QGIS/issues/46929) | [PR #46932](https://github.com/qgis/QGIS/pull/46932) | Treba uraditi |
| QGIS 3.22 — isti nazivi karata u uređivaču rasporeda | [#46927](https://github.com/qgis/QGIS/issues/46927) | Kod mene radi |  |
| Podebljani i kurzivni atributi oznaka se ponovo inicijalizuju | [#46896](https://github.com/qgis/QGIS/issues/46896) | Kod mene radi |  |
| NameError: naziv „QGISAPP” nije definisan pri korišćenju stop_app() | [#46883](https://github.com/qgis/QGIS/issues/46883) | Kod mene radi na Linux-u/master; možda samo Windows |  |
| Virtuelni sloj se ne učitava ispravno posle ponovnog otvaranja projekta | [#46834](https://github.com/qgis/QGIS/issues/46834) | [PR #46938](https://github.com/qgis/QGIS/pull/46938) | Treba uraditi |
| QGIS se ruši pri pozivu readLayerXml() | [#46741](https://github.com/qgis/QGIS/issues/46741) | Kod mene radi |  |
| Pad pri promeni orijentacije stranice rasporeda | [#46575](https://github.com/qgis/QGIS/issues/46575) | [PR #46972](https://github.com/qgis/QGIS/pull/46972) | Treba uraditi |
| Sortiranje tabele atributa sortira numerička polja kao tekst | [#34935](https://github.com/qgis/QGIS/issues/34935) | [PR #47035](https://github.com/qgis/QGIS/pull/47035) | Treba uraditi |
| OAPIF: api-key se ne uključuje u zahteve krajnjoj tački /collections | [#46535](https://github.com/qgis/QGIS/issues/46535) | [PR #47145](https://github.com/qgis/QGIS/pull/47145) | Treba uraditi |
| Nedostaje XML zapis u oblačićima dijaloga upisa vektorske datoteke | [#46508](https://github.com/qgis/QGIS/issues/46508) | [PR #47148](https://github.com/qgis/QGIS/pull/47148) | Treba uraditi |
| Zanemarivanje vrednosti van raspona u interpoliranom iscrtavaču stvara artefakte kada je početna vrednost izvan raspona | [#46362](https://github.com/qgis/QGIS/issues/46362) | [PR #47174](https://github.com/qgis/QGIS/pull/47174) | Treba uraditi |
| Početna širina \> krajnje širine zanemaruje se pri tačnoj interpolaciji boja | [#46371](https://github.com/qgis/QGIS/issues/46371) | [PR #47195](https://github.com/qgis/QGIS/pull/47195) | Treba uraditi |
| Rasporedi: URL HTML izvora definisan podacima ne radi | [#34395](https://github.com/qgis/QGIS/issues/34395) | Kod mene radi (zatvoreno, nije greška) |  |
| Prinudno skrivanje ili otkrivanje obrasca u vidžetu relacije | [#47226](https://github.com/qgis/QGIS/issues/47226) | [PR #47245](https://github.com/qgis/QGIS/pull/47245) | Treba uraditi |
| OAuth2 u QGIS-u 3.22.1 ne poštuje zadati port URL-a preusmeravanja | [#46354](https://github.com/qgis/QGIS/issues/46354) | Kod mene radi (ostavljeno otvoreno) |  |
| HTML ili tekstualni QByteArray iz funkcije izraza kvari pregled izraza | [#46174](https://github.com/qgis/QGIS/issues/46174) | [PR #47229](https://github.com/qgis/QGIS/pull/47229) | Treba uraditi |
| Raster izvezen u GeoPackage sa znakom „ß” u nazivu ne učitava se odmah u projekat | [#45965](https://github.com/qgis/QGIS/issues/45965) | Kod mene radi (zatvoreno) |  |
| Sortiranje tabele atributa u rasporedu ne radi ako naziv kolone sadrži razmake | [#43744](https://github.com/qgis/QGIS/issues/43744) | [PR #47249](https://github.com/qgis/QGIS/pull/47249) | Treba uraditi |
| Pogrešna legenda raspona razmera posle logaritamske stepenovane simbolike | [#45454](https://github.com/qgis/QGIS/issues/45454) | [PR #47259](https://github.com/qgis/QGIS/pull/47259) | Rizično? |
| Ispravka pada servera | neprijavljeno | [PR #47271](https://github.com/qgis/QGIS/pull/47271) | Treba uraditi |
| Učitavanje QGIS projekta iz PostgreSQL-a komandnom linijom | [#47270](https://github.com/qgis/QGIS/issues/47270) | [PR #47272](https://github.com/qgis/QGIS/pull/47272) | Treba uraditi |
| Agregatna funkcija sa filterom ne radi u upravljaču rasporedima | [#45552](https://github.com/qgis/QGIS/issues/45552) | Kod mene radi (zatvoreno) |  |
| Vidžet mape vrednosti: nedoslednost vrednosti i opisa u tabeli rasporeda | [#41798](https://github.com/qgis/QGIS/issues/41798) | [PR #47300](https://github.com/qgis/QGIS/pull/47300) | Treba uraditi |
| Nedostaju stavke tabele atributa atlasa na prelomu stranice | [#44086](https://github.com/qgis/QGIS/issues/44086) | [PR #47303](https://github.com/qgis/QGIS/pull/47303) | Treba uraditi |
| Server OAPIF: bbox filter ne radi ako izvorni CRS nije EPSG:4326/WGS84 | [#47302](https://github.com/qgis/QGIS/issues/47302) | [PR #47318](https://github.com/qgis/QGIS/pull/47318) | Treba uraditi |
| Vidljivost obrasca izrazom polje IS NOT NULL ne radi kada je polje podešeno kao HTML | [#47363](https://github.com/qgis/QGIS/issues/47363) | [PR #47432](https://github.com/qgis/QGIS/pull/47432) | Rizično? |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://qgis.org/)

Greške je ispravio [Alessandro Pasotti](https://www.qcooperative.net/)
### Greške je ispravio Sandro Santilli
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| DistanceWithin ne uspeva sa PostgreSQL dobavljačem | [#45352](https://github.com/qgis/QGIS/issues/45352) | [PR #46971](https://github.com/qgis/QGIS/pull/46971) | [PR #47076](https://github.com/qgis/QGIS/pull/47076) |
| GH_WORKSPACE -\> QGIS_WORKSPACE | [PR #47060](https://github.com/qgis/QGIS/pull/47060) |  |  |
| Bolja dokumentacija pokretanja testova | [PR #47057](https://github.com/qgis/QGIS/pull/47057) |  |  |
| Promenljive za podešavanje PostgreSQL veze u authmanager testu | [PR #47059](https://github.com/qgis/QGIS/pull/47059) |  |  |
| Ponovna upotreba eventualno keširanog postgis_version iz metode opisa pgsql | [PR #47393](https://github.com/qgis/QGIS/pull/47393) | [PR #47401](https://github.com/qgis/QGIS/pull/47401) |  |
| Poverenje u primarni ključ slojeva dodatka DBManager TopoViewer | [#47389](https://github.com/qgis/QGIS/issues/47389) | [PR #47390](https://github.com/qgis/QGIS/pull/47390) | [PR #47403](https://github.com/qgis/QGIS/pull/47403) |
| Bolji dijagnostički izlaz klase QgsPostgresConn | [PR #47396](https://github.com/qgis/QGIS/pull/47396) |  |  |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://qgis.org/)

Greške je ispravio [Sandro Santilli](https://strk.kbt.io/)
### Ispravke grešaka autora Even Rouault
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| QGIS 3.21.0: transformacija zahteva „nehpgn.gsb”, ali preuzima neispravni „nehpgn.tif” | [#45470](https://github.com/qgis/QGIS/issues/45470) | [PR #46918](https://github.com/qgis/QGIS/pull/46918) | [PR #46952](https://github.com/qgis/QGIS/pull/46952) |
| Raster se pomera kada je bbox veći od projektovanog rastera | [#34518](https://github.com/qgis/QGIS/issues/34518) | [PR #46939](https://github.com/qgis/QGIS/pull/46939) | [PR #46956](https://github.com/qgis/QGIS/pull/46956) |
| Filter WFS sloja: nedostaje dugme Tabele | [#46887](https://github.com/qgis/QGIS/issues/46887) | Nije greška |  |
| Nešto jednostavnije od SQL-a za filtriranje WFS sloja | [#46888](https://github.com/qgis/QGIS/issues/46888) | [PR #47056](https://github.com/qgis/QGIS/pull/47056) | [PR #47132](https://github.com/qgis/QGIS/pull/47132) |
| Preimenovanje i brisanje kolona dugo traje na velikim vektorima | [#47012](https://github.com/qgis/QGIS/issues/47012) | [GDAL PR 5193](https://github.com/OSGeo/gdal/pull/5193) | [GDAL PR 5204](https://github.com/OSGeo/gdal/pull/5204) |
| Otvaranje vektorskog GeoPackage-a menja datoteku i bez korisničkih izmena | [#23991](https://github.com/qgis/QGIS/issues/23991) | [PR #47098](https://github.com/qgis/QGIS/pull/47098) | [PR #47301](https://github.com/qgis/QGIS/pull/47301) |
| MapInfo CRS nije ispravno prepoznat | [GDAL issue #5217](https://github.com/OSGeo/gdal/issues/5217) | [PR #47149](https://github.com/qgis/QGIS/pull/47149) | [PR #47157](https://github.com/qgis/QGIS/pull/47157) |
| Pad pri DXF izvozu simbolikom sloja simbola | [#46245](https://github.com/qgis/QGIS/issues/46245) | [PR #47277](https://github.com/qgis/QGIS/pull/47277) | [PR #47297](https://github.com/qgis/QGIS/pull/47297) |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://qgis.org/)

Greške je ispravio [Even Rouault](https://www.spatialys.com/)
### Ispravke grešaka autora Denis Rouzaud
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| Dodavanje GPKG-a iz upravljača izvorima ruši QGIS master | [#46463](https://github.com/qgis/QGIS/issues/46463) | [PR #46928](https://github.com/qgis/QGIS/pull/46928) | nije relevantno |
| Prikazni naziv u svojstvima sloja nije automatski popunjen | [#28353](https://github.com/qgis/QGIS/issues/28353) | [PR #47016](https://github.com/qgis/QGIS/pull/47016) |  |
| Ispravke QgsGeometry::addPart i novi testovi | neprijavljeno | [PR #47009](https://github.com/qgis/QGIS/pull/47009) |  |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://qgis.org/)

Greške je ispravio [Denis Rouzaud](http://www.opengis.ch/)
### Greške je ispravio Alex Bruy
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| Slika rasporeda: SVG parametre definisane podacima treba isključiti za nepodržane slike | [#26524](https://github.com/qgis/QGIS/issues/26524) | [PR #46976](https://github.com/qgis/QGIS/pull/46976) |  |
| TypeError u MetaSearch-u pri dodavanju WFS podataka | [#46135](https://github.com/qgis/QGIS/issues/46135) | [PR #46993](https://github.com/qgis/QGIS/pull/46993) | [PR #47003](https://github.com/qgis/QGIS/pull/47003) |
| Podela vektorskog sloja ne izvozi i NULL i prazne vrednosti | [#38105](https://github.com/qgis/QGIS/issues/38105) | [PR #46997](https://github.com/qgis/QGIS/pull/46997) | [PR #47030](https://github.com/qgis/QGIS/pull/47030) |
| Upravljač izvorima ne otvara odgovarajući podmeni za oblak tačaka | [#42881](https://github.com/qgis/QGIS/issues/42881) | [PR #46998](https://github.com/qgis/QGIS/pull/46998) | [PR #47002](https://github.com/qgis/QGIS/pull/47002) |
| SLD uvoz ne prepoznaje HTML kodiranje referenci TTF fonta | [#27263](https://github.com/qgis/QGIS/issues/27263) | [PR #46975](https://github.com/qgis/QGIS/pull/46975) | [PR #47040](https://github.com/qgis/QGIS/pull/47040) |
| Greška pri otvaranju dijaloga učitavanja podataka iz MetaSearch-a | [#40490](https://github.com/qgis/QGIS/issues/40490) | Kod mene radi |  |
| Prikazni naziv u svojstvima sloja nije automatski popunjen | [#28353](https://github.com/qgis/QGIS/issues/28353) | [PR #46978](https://github.com/qgis/QGIS/pull/46978) |  |
| MVT paket u mbtiles datoteci može se dodati samo prevlačenjem | [#36449](https://github.com/qgis/QGIS/issues/36449) | [PR #47028](https://github.com/qgis/QGIS/pull/47028) | [PR #47068](https://github.com/qgis/QGIS/pull/47068) |
| GDAL rasterizacija sa prepisivanjem atributom ne osvežava izlaz | [#45729](https://github.com/qgis/QGIS/issues/45729) | [PR #47055](https://github.com/qgis/QGIS/pull/47055) | [PR #47105](https://github.com/qgis/QGIS/pull/47105) |
| Brisanje kolone matričnog parametra grafičkog modelara ne radi | [#45694](https://github.com/qgis/QGIS/issues/45694) | [PR #47064](https://github.com/qgis/QGIS/pull/47064) | [PR #47067](https://github.com/qgis/QGIS/pull/47067) |
| Pogrešan potpis QgsProcessingParameterMeshDatasetGroups pri izvozu u Python | neprijavljeno | [PR #47152](https://github.com/qgis/QGIS/pull/47152) | [PR #47156](https://github.com/qgis/QGIS/pull/47156) |
| Poruka greške kada se GRASS alatke ne mogu pokrenuti sada je pogrešna | [#46052](https://github.com/qgis/QGIS/issues/46052) | [PR #47163](https://github.com/qgis/QGIS/pull/47163) |  |
| Mesto podešavanja zanemarivanja neispravnih ulaznih objekata je obmanjujuće | [#42557](https://github.com/qgis/QGIS/issues/42557) | [PR #47163](https://github.com/qgis/QGIS/pull/47163) |  |
| Nedosledan broj decimala u alatki identifikacije | [#27929](https://github.com/qgis/QGIS/issues/27929) | [PR #47173](https://github.com/qgis/QGIS/pull/47173) |  |
| qgis_process ne prikazuje dobavljače algoritama iz Python dodatka | [#41120](https://github.com/qgis/QGIS/issues/41120) | [PR #47258](https://github.com/qgis/QGIS/pull/47258) | [PR #47263](https://github.com/qgis/QGIS/pull/47263) |
| Nije moguće obrisati .shp i .dbf datoteke Python kodom removeMapLayers i deleteShapeFile | [#39428](https://github.com/qgis/QGIS/issues/39428) | Kod mene radi |  |
| Opcija ekstenzije QgsProcessingParameterFile | [#45633](https://github.com/qgis/QGIS/issues/45633) | Nije greška |  |
| Vidžet uređivanja pravila oznaka treba da bude pravi dijalog sa dugmadima | [#36761](https://github.com/qgis/QGIS/issues/36761) | [PR #47305](https://github.com/qgis/QGIS/pull/47305) |  |
| Zabuna tabulatora i razmaka u Python uređivaču obrasca | [#46988](https://github.com/qgis/QGIS/issues/46988) | [PR #47345](https://github.com/qgis/QGIS/pull/47345) | [PR #47352](https://github.com/qgis/QGIS/pull/47352) |
| Greška bafera praznog sloja sa uključenim rastapanjem rezultata | [#46396](https://github.com/qgis/QGIS/issues/46396) | [PR #47348](https://github.com/qgis/QGIS/pull/47348) | [PR #47384](https://github.com/qgis/QGIS/pull/47384) |
| QGIS ne zamenjuje zareze u nazivima DXF slojeva i nije kompatibilan sa AutoCAD-om | [#47381](https://github.com/qgis/QGIS/issues/47381) | [PR #47418](https://github.com/qgis/QGIS/pull/47418) | [PR #47430](https://github.com/qgis/QGIS/pull/47430) |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://qgis.org/)

Greške je ispravio Alex Bruy
### Ispravke grešaka autora Paul Blottiere
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| Ispravka parsiranja WFS EXP_FILTER u GetFeature zahtevu | [dopisna lista](https://www.mail-archive.com/qgis-user@lists.osgeo.org/msg50029.html) | [PR #47029](https://github.com/qgis/QGIS/pull/47029) | Previše rizično |
| Ispravka naziva rastera sačuvanog u formatu bez ekstenzije | neprijavljeno | [PR #46992](https://github.com/qgis/QGIS/pull/46992) | Treba uraditi |
| WFS GetFeature dokument i izuzeci | neprijavljeno | [PR #47198](https://github.com/qgis/QGIS/pull/47198) | Treba uraditi |
| Isključivanje rasporeda u svojstvima projekta za server ne sprečava GetPrint zahtev za njega | [#46140](https://github.com/qgis/QGIS/issues/46140) | [PR #47199](https://github.com/qgis/QGIS/pull/47199) | Treba uraditi |
| Server: nije moguće uključiti WFS3 ažuriranje PUT/PATCH za slojeve bez geometrije | [#46119](https://github.com/qgis/QGIS/issues/46119) | Kod mene radi |  |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://qgis.org/)

Greške je ispravio [Pau Blottiere](https://hytech-imaging.fr/)
### Ispravke grešaka autora Matthias Kuhn
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| Ispravka višedelnih HTTP POST zahteva | [#46989](https://github.com/qgis/QGIS/issues/46989) | [PR #47006](https://github.com/qgis/QGIS/pull/47006) | Nije potrebno |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://qgis.org/)

Greške je ispravio [Matthias Kuhn](https://www.opengis.ch/)
### Ispravke grešaka autora Nyall Dawson
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| Ekstenzija .tsv dodata filteru podržanih datoteka razgraničenog teksta | Prijavljeno u YouTube snimku ekrana | [PR #47181](https://github.com/qgis/QGIS/pull/47181) | Na čekanju |
| Ispravka obrnutog oslonca linijskih oznaka ispod linije | neprijavljeno | [PR #47181](https://github.com/qgis/QGIS/pull/47181) | [PR #47181](https://github.com/qgis/QGIS/pull/47181) |
| Ispravka povratnog koda QgsProcessingModelAlgorithm::fromFile za nepostojeću datoteku | neprijavljeno | [PR #47161](https://github.com/qgis/QGIS/pull/47161) | [PR #47162](https://github.com/qgis/QGIS/pull/47162) |
| Ispravke brojnih regresija georeferencera | Više | neprijavljeno | Na čekanju |
| Sprečavanje neželjenih dijaloga neobrađenog izuzetka pri pomeranju miša | Prijavljeno u YouTube snimku ekrana | [PR #47138](https://github.com/qgis/QGIS/pull/47138) | [PR #47154](https://github.com/qgis/QGIS/pull/47154) |
| Bez prilagođene palete dijaloga pada koja čini tekst nečitljivim u tamnim temama | [#47065](https://github.com/qgis/QGIS/issues/47065) | [PR #47110](https://github.com/qgis/QGIS/pull/47110) | [PR #47136](https://github.com/qgis/QGIS/pull/47136) |
| Bez blagog bojenja ikonica izabranih stavki liste | [#47065](https://github.com/qgis/QGIS/issues/47065) | [PR #47133](https://github.com/qgis/QGIS/pull/47133) | Nije prikladno |
| Ispravka Python izuzetka posle neposrednog algoritma bez parametara | Prijavljeno u YouTube snimku ekrana | [PR #47108](https://github.com/qgis/QGIS/pull/47108) | [PR #47130](https://github.com/qgis/QGIS/pull/47130) |
| Ispravka oznaka objekata izvan vremenskog raspona kontrolera | [#45160](https://github.com/qgis/QGIS/issues/45160) | [PR #47119](https://github.com/qgis/QGIS/pull/47119) | [PR #47126](https://github.com/qgis/QGIS/pull/47126) |
| Ispravka orijentacije zakrivljenih oznaka zavisne od linije | [#45051](https://github.com/qgis/QGIS/issues/45051) | [PR #47118](https://github.com/qgis/QGIS/pull/47118) | [PR #47137](https://github.com/qgis/QGIS/pull/47137) |
| Pri pokretanju Obrade u spoljnim skriptama GRASS, SAGA i OTB podrazumevano su uključeni | [#45935](https://github.com/qgis/QGIS/issues/45935) | [PR #47114](https://github.com/qgis/QGIS/pull/47114) | [PR #47121](https://github.com/qgis/QGIS/pull/47121) |
| Opisna greška kada neispravni izrazi onemoguće rotaciju oznaka | [#47091](https://github.com/qgis/QGIS/issues/47091) | [PR #47112](https://github.com/qgis/QGIS/pull/47112) | Nije prikladno |
| QgsRasterDataProvider.block() vraća neispravan QgsRasterBlock za prevelik zahtevani blok | [#47097](https://github.com/qgis/QGIS/issues/47097) | [PR #47106](https://github.com/qgis/QGIS/pull/47106) | [PR #47129](https://github.com/qgis/QGIS/pull/47129) |
| Ispravka nedostajućih ikonica polja nizova | [#47078](https://github.com/qgis/QGIS/issues/47078) | [PR #47086](https://github.com/qgis/QGIS/pull/47086) | Nije prikladno |
| Ispravno uklanjanje veze polja položaja oznake pri brisanju pomoćne kolone | [#46403](https://github.com/qgis/QGIS/issues/46403) | [PR #47085](https://github.com/qgis/QGIS/pull/47085) | [PR #47088](https://github.com/qgis/QGIS/pull/47088) |
| Ispravka sortiranja atlasa sa složenim nazivima polja | [#40332](https://github.com/qgis/QGIS/issues/40332) | [PR #47083](https://github.com/qgis/QGIS/pull/47083) | [PR #47103](https://github.com/qgis/QGIS/pull/47103) |
| Bolji rad sa poljima pri pretvaranju u pravila | [#46459](https://github.com/qgis/QGIS/issues/46459) | [PR #47081](https://github.com/qgis/QGIS/pull/47081) | [PR #47104](https://github.com/qgis/QGIS/pull/47104) |
| Ispravka opcija čuvanja svih ili tekućeg stila koje se pojavljuju tek posle ponovnog otvaranja svojstava | [#46596](https://github.com/qgis/QGIS/issues/46596) | [PR #47080](https://github.com/qgis/QGIS/pull/47080) | Nije prikladno |
| Bolja čitljivost teksta tamnih tema | [#47065](https://github.com/qgis/QGIS/issues/47065) | [PR #47071](https://github.com/qgis/QGIS/pull/47071) | [PR #47074](https://github.com/qgis/QGIS/pull/47074) |
| Ispravka SQLite grešaka pri pokretanju zbog uvoza podrazumevane baze stilova | neprijavljeno | [PR #47070](https://github.com/qgis/QGIS/pull/47070) | Nije prikladno |
| Ispravka vidžeta boja koji menjaju boju pri prelasku miša | neprijavljeno | [PR #47069](https://github.com/qgis/QGIS/pull/47069) | [PR #47077](https://github.com/qgis/QGIS/pull/47077) |
| Sprečavanje grešaka definicije CRS-a pri zatvaranju opcija | [#47014](https://github.com/qgis/QGIS/issues/47014) | [PR #47061](https://github.com/qgis/QGIS/pull/47061) | n/a |
| Ispravka upozorenja o dvostruko registrovanoj prečici pri pokretanju | neprijavljeno | [PR #46983](https://github.com/qgis/QGIS/pull/46983) | Nije prikladno |
| Ispravka zaglavljenih događaja točkića pri dnu oblasti za pomeranje | neprijavljeno | [PR #46958](https://github.com/qgis/QGIS/pull/46958) | [PR #46987](https://github.com/qgis/QGIS/pull/46987) |
| Označavanje slučajeva pogodnih za približne transformacije bez upozorenja | [#45621](https://github.com/qgis/QGIS/issues/45621) | [PR #46957](https://github.com/qgis/QGIS/pull/46957) | [PR #46961](https://github.com/qgis/QGIS/pull/46961) |
| Ispravka padova pri čuvanju stilova sloja | [#46954](https://github.com/qgis/QGIS/issues/46954) | [PR #46955](https://github.com/qgis/QGIS/pull/46955) | Nije prikladno |
| Ispravka alatke za spajanje objekata | neprijavljeno | [PR #46924](https://github.com/qgis/QGIS/pull/46924) | n/a |
| \[mssql\] Ispravka dobavljača za baze koje razlikuju veličinu slova | [#46907](https://github.com/qgis/QGIS/issues/46907) | [PR #46923](https://github.com/qgis/QGIS/pull/46923) | [PR #46949](https://github.com/qgis/QGIS/pull/46949) |
| \[mssql\] Ispravka dodavanja objekata kada naziv primarnog ključa ima posebne znakove | [#42290](https://github.com/qgis/QGIS/issues/42290) | [PR #46876](https://github.com/qgis/QGIS/pull/46876) | [PR #46903](https://github.com/qgis/QGIS/pull/46903) |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://qgis.org/)

Greške je ispravio [Nyall Dawson](https://north-road.com/)
### Greške je ispravio Damiano Lombardi
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| Ispravka #47089: pogrešno središte rotacije u pregledu alatke za rotiranje oznaka | [#47089](https://github.com/qgis/QGIS/issues/47089) | [PR #47124](https://github.com/qgis/QGIS/pull/47124) |  |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://qgis.org/)

Greške je ispravio [Damiano Lombardi](https://www.opengis.ch/)

{{<content-end >}}
