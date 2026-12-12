---
HasBanner: false
draft: false
releaseDate: '2021-06-18'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 3.20
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 3.20{#changelog320 }
![image1](images/projects/712c5f48a25ce79a413e9cc34336e05100b7f0c1.png)

Datum objavljivanja: 2021-06-18

Početni ekran QGIS-a 3.20 Odense prikazuje deo [najstarije karte](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object80440/en/) trećeg najvećeg danskog grada, [Odensea](https://en.wikipedia.org/wiki/Odense), iz 1593. Kartu je objavio [Georg Braun](https://en.wikipedia.org/wiki/Georg_Braun) (1541–1622) u delu *Civitates orbis terrarum* (Gradovi sveta). Sve Braunove karte su prelepe i izrađene na visokom kartografskom nivou za to vreme. *Civitates orbis terrarum* dugo je bio glavni izvor karata svetskih gradova, kao što su [Pariz](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62269/en/), [London](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62684/en/), [Meksiko Siti](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62261/en/) i [Aden](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62257/en/).

Odense doslovno znači „Odinov hram” i mesto je prvobitno možda bilo svetilište paganskog boga Odina. Dole levo na karti vide se ruševine jedne od velikih prstenastih tvrđava vikinškog doba, koje je u Danskoj gradio kralj [Harald Plavozubi](https://en.wikipedia.org/wiki/Harald_Bluetooth) (umro oko 985/86). Tvrđava u Odenseu zove se [Nonnebakken](https://odensebysmuseer.dk/nonnebakken-the-viking-ring-fortress-in-time-and-space/?lang=en).

Ovo izdanje donosi brojne sitne promene i unapređenja stabilnosti, nadograđujući bogat skup naprednih mogućnosti prethodnih izdanja. Uključena su brojna unapređenja upravljanja podacima, sa naprednim promenama upravljanja i prikaza CRS sistema i informacija o projekcijama. Osnovna podrška za koordinatnu epohu dinamičkih CRS sistema i napredna upozorenja o tačnosti postavljaju QGIS 3.20 u sam vrh GIS prakse i upravljanja visokopreciznim podacima.

Korisnici mogu očekivati i bolje upravljanje metapodacima i rad sa određenim tipovima podataka i metapodataka. Posebno se izdvaja ugrađena integracija geokoderskog servisa [nominatim](https://nominatim.org/), koji omogućava pretragu lokacija i adresa prema podacima OpenStreetMap-a direktno iz QGIS pretraživača.

QGIS zajednica beleži i veću aktivnost na [QGIS HUB-u](https://plugins.qgis.org/) i virtuelnim otvorenim danima QGIS-a. Na događaju [Cutting Edge Open Day](https://github.com/qgis/qgis/wiki/QHF-May-2021) prikazane su brojne demonstracije bogatih funkcija uvedenih u novijim izdanjima.

Želimo i da se od srca zahvalimo programerima, autorima dokumentacije, testerima i svima koji dobrovoljno ulažu svoje vreme i trud, ili finansiraju druge da to rade, kako bi ova izdanja bila moguća. QGIS zajednica se nada da ćete uživati u ovom izdanju! Ako želite da poklonite vreme, novac ili se na drugi način uključite u unapređivanje QGIS-a, posetite [QGIS.ORG](https://www.qgis.org/) i pridružite nam se!

QGIS podržavaju donatori i članovi pokrovitelji. Aktuelni spisak donatora koji su uplatili veće ili manje priloge nalazi se na našoj [listi donatora](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors). Ako želite da postanete zvanični član pokrovitelj, detalje potražite na [stranici o članstvu pokrovitelja](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships). Sponzorisanje QGIS-a pomaže nam da finansiramo redovne sastanke programera, održavamo infrastrukturu i plaćamo ispravljanje grešaka. Potpun spisak sadašnjih sponzora dat je u nastavku — veliko hvala svima!

{{<fund type="active" >}}

QGIS je slobodan softver i nemate obavezu da plaćate njegovo korišćenje. Naprotiv, podstičemo ljude širom sveta da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da dostupnost alatki za odlučivanje o prostoru doprinosi boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Опште
### Mogućnost: Dodatne opcije za otvaranje tabela atributa
Postojeće prečice za otvaranje tabela atributa sa prikazom samo izabranih stavki ili objekata vidljivih na karti uključene su u traku menija radi lakšeg korišćenja i boljeg korisničkog iskustva, naročito sa velikim skupovima podataka.

![image2](images/entries/571fda8da2dc36cc6032354e4249ac9f642aad02.webp)

Ovu mogućnost je razvio [Raymond Nijssen](https://github.com/raymondnijssen)
### Mogućnost: Podešavanje veličine svih kolona tabele atributa
Postojeće opcije zadavanja širine i automatskog prilagođavanja kolona proširene su tako da promene jednog polja mogu važiti za sve kolone.

To uključuje fiksnu širinu ili automatsko prilagođavanje svih kolona. Radnje su dostupne u kontekstnom meniju zaglavlja tabele, desnim klikom na zaglavlje polja.

![image3](images/entries/424dea8c61279f20c7f3ca5bf3cd13c21f999987.webp)

Ovu mogućnost je razvio [Ben Wirf](https://github.com/benwirf)
### Mogućnost: Jednostavan izvoz i uvoz podešavanja autentifikacije
Od QGIS-a 3.20 korisnici lako izvoze i uvoze podešavanja autentifikacije pomoću dve radnje u panelu autentifikacije. Izvezena podešavanja mogu se zaštititi lozinkom radi sprečavanja otkrivanja osetljivih podataka.

To znatno olakšava deljenje podešavanja autentifikacije među korisnicima QGIS-a, naročito kod složenijih metoda poput oauth2.

Razvoj ove mogućnosti finansirao je grad Yverdon-les-Bains

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
## Временско
### Mogućnost: Koraci vremenskog kretanja
Vremenskom kontroleru dodata je opcija koraka prema izvornim vremenskim oznakama. Kada je izabrana, kretanje prolazi kroz sve dostupne vremenske raspone slojeva projekta. Korisna je za slojeve sa isprekidanim vremenima dostupnosti, poput WMS-T servisa sa snimcima neredovnih datuma: prelazi se samo na raspone u kojima postoji sledeći snimak.

![image4](images/entries/09959743079b809c8969b49f5fbbffe774aeb644.gif)

Razvoj ove mogućnosti finansirali su Prirodni resursi Kanade, ugovor: 3000720707

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Unapređena WMS-T podešavanja
WMS-T podešavanja su pojednostavljena i dodate su kontrole za lakši izbor željenog vremena kod nekih dobavljača.

Promenama su ostvareni sledeći ciljevi:
- Jasnije je šta svako podešavanje kontroliše
- Jasnije su međusobne veze različitih podešavanja
- Jasno je koja podešavanja važe nezavisno od upravljanja vremenskim kontrolerom, a koja samo za statične WMS-T slojeve
- Za servere sa isprekidanim skupom datuma i vremena, umesto raspona, postoji padajuća lista koja uklanja potrebu za ručnim unosom važećih datuma

Primer podešavanja servera sa rasponom dostupnih datuma:

![dostupno](images/entries/5959d2a149797fdbd8108653dad86b4ba93d54a1.gif)

Primer podešavanja servera koji daje samo spisak pojedinačnih datuma i vremena:

![datum i vreme](images/entries/f8d2510c5cdf7241f1ed61a9bdd0211f1d6fb0f7.gif)

![image7](images/entries/f8ab8c722dde210f851f838752916bfe76147420.webp)

Razvoj ove mogućnosti finansirali su Prirodni resursi Kanade, ugovor: 3000720707

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Vremensko kretanje horizontalnim točkićem miša
Horizontalno pomeranje točkićem miša, gde je podržano, sa kursorom na karti omogućava pomeranje klizača vremenske navigacije napred i nazad.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Алати карте
### Mogućnost: Integracija geokodera Nominatim
Geokoder Nominatim sada je ugrađen u QGIS! Dostupni su filter pretraživača Nominatim i alatka za grupno geokodiranje lokacija.

*Filter pretraživača Nominatim*

Traka QGIS pretraživača, podrazumevano dole levo uz prečicu CTRL+K, sada podržava Nominatim geokoderske pretrage pomoću prefiksa „>”.

Korisnici pretražuju lokacije unosom `> search string` i dobijaju izbor rezultata. Izbor rezultata pomera obuhvat karte na tu lokaciju.

*Grupni geokoder Nominatim*

Panelu obrade, u odeljku vektorskih alatki, dodat je algoritam „Grupni geokoder Nominatim” za istovremeno geokodiranje više lokacija.

Nominatim koristi podatke projekta OpenStreetMap. Važe ograničenja korišćenja i učestalosti, jedan upit u sekundi, prema pravilima Fondacije OpenStreetMap (OSMF), a podaci su pod licencom ODbl. Upiti servisu mogu uključivati i telemetrijske informacije.

Podrazumevana isporuka ovog odličnog servisa ne bi bila moguća bez velikodušnosti i učešća OSMF-a.

![image8](images/entries/bd1b0900b9e2b2756dbc9c9aa90f8b8f34ef166e.gif)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Korisnički interfejs
### Mogućnost: Unapređenja dijaloga istorije obrade
Dijalog istorije obrade dobio je niz poboljšanja interfejsa, uključujući smisleno grupisanje algoritama u direktorijume i njihove pojedinačne ikonice. Pronalaženje algoritma pokrenutog prošle nedelje nikada nije bilo lakše!

![image9](images/entries/4e8fa82827363fa9b82ed5b79c1b84f12a220465.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Ikonice slojeva karte u uređivaču izraza
Uređivač izraza sada prikazuje ikonice uz spisak slojeva u grupi „Slojevi karte”, što ubrzava snalaženje i pruža dodatni kontekst.

![image10](images/entries/2128b48e7c773959e0305181db1b4da9c917889d.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Filtriranje SVG pregledača
SVG pregledač sada podržava jednostavno tekstualno filtriranje dostupnih SVG slika prema zadatom tekstu.

![image11](images/entries/3e4dfa0a3e25db1821ae914eeec5c34d7c125ebf.gif)

Ovu mogućnost je razvio [Denis Rouzaud](https://github.com/3nids)
## Симбологија
### Mogućnost: Interpolirana linija kao tip sloja simbola vektorskih slojeva
Novi tip sloja simbola „Interpolirana linija” iscrtava liniju promenljive boje i/ili širine.

Simbol je veoma podesiv i omogućava povezivanje atributa ili izraza sa krajevima linije ili krive, pored drugih opcija. Vrednosti se interpoliraju duž linijskog niza između krajeva. Boja se podešava vidžetom za preliv boja.

![image12](images/entries/ebfd1d989cdb0d61ab56ab5a629a82a716446666.gif)

Razvoj ove mogućnosti finansirao je [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Ovu mogućnost je razvio [Vincent Cloarec](https://github.com/vcloarec)
### Mogućnost: Skraćivanje jednostavnog linijskog simbola
Dodata je opcija skraćivanja početka i kraja jednostavnih linijskih simbola za zadato rastojanje. Korisna je za složene simbole kada linija ne treba da prekriva markere postavljene na početku ili kraju objekta, na primer transportne trase. Rastojanje podržava više jedinica, uključujući procenat ukupne dužine, i može se definisati podacima.

Galerija primera primene:

![image13](images/entries/f0cad8bbc2de6c44b22c4875c45ed6e24e9f4bf6.webp)

![image14](images/entries/14f48f5bcc891d1c97a8b187f53bb21c6dd6dff6.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Novi iscrtavač ugrađenih stilova uz podršku za OGR stilove objekata
Novi iscrtavač ugrađenih stilova izlaže OGR stilove objekata i omogućava automatsku simboliku tipova podataka sa ugrađenim stilovima, poput KML ili TAB datoteka.

Ova mogućnost realizuje [QEP-209](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/209)

Podrška bi trebalo automatski da obuhvati sve GDAL drajvere koji realizuju API OGR stilova objekata.

Trenutno je podržano samo pretvaranje linijskih simbola, dok se podrška za tačke i poligone razvija.

![image15](images/entries/44767fa890705c09d9c4b21b998807c7999ddde4.gif)

Podržano je i direktno pretvaranje iscrtavača ugrađenih simbola u kategorisane ili zasnovane na pravilima. QGIS tako automatski izrađuje kategorije ili pravila simbolike prema odgovarajućim identifikatorima objekata:

![image16](images/entries/3a408fbcff1ee8d5889c3fe30c0d9d831b050698.gif)

![image17](images/entries/be73e288ed1f46860868a6ae49e7d1f8604082b9.webp)

Razvoj ove mogućnosti finansirala je danska grupa korisnika QGIS-a

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Novi oblici i završeci eliptičnih markera
Sloju simbola eliptičnog markera dodati su oblici poluluka i strelica, kao i podešavanje završetka poteza kod elipsi bez ispune.

![image18](images/entries/3b34a6b8ceb5cad5a423a10562511457c0c21396.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Završeci poteza jednostavnih markera
QGIS sada omogućava zadavanje završetka poteza za jednostavne markere. To je korisno za simbole bez ispune, poput krstića i vrhova strelica, kada su zaobljeni završeci pogodniji od četvrtastih.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Završeci poteza slojeva eliptičnih markera
Eliptični markeri sada takođe podržavaju promenu završetka poteza.

![image19](images/entries/5d01d2759751cf797586797a74beea3c9561677d.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Promenljiva \@geometry_ring_num poligonskih prstenova
Nova promenljiva `@geometry_ring_num` dostupna je za stilizovanje definisano podacima pri iscrtavanju poligonskih prstenova, na primer jednostavne linije ili linije markera. Vrednost je 0 za spoljašnji prsten, a za uzastopne unutrašnje prstenove raste redom: 1, 2, 3 i dalje.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Postavljanje oznaka
### Mogućnost: Simboli ispune za pozadinske štitove oznaka
Štitovi oznaka sada mogu koristiti simbole ispune za pravougaonik, kvadrat, krug i elipsu.

Umesto samo jednostavne ispune i poteza, sada se mogu koristiti sve mogućnosti QGIS simbolike za iscrtavanje štitova, uključujući sačuvane stilove.

![image20](images/entries/5698488e5fae8bdd876dfe754b56bfad0c3fd950.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Režimi mešanja za pokazne linije oznaka
Pokazne linije oznaka sada mogu koristiti napredne režime mešanja QGIS-a

![image21](images/entries/4dd84f1e0b5ec295da997ffd84fb15b2cae25b13.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Vezivanje linijskih oznaka prema celoj liniji
Prethodno je QGIS pri izračunavanju položaja oslonca linijske oznake uzimao u obzir samo vidljivi deo objekta, što je ponekad menjalo očekivani položaj. Novo podešavanje „Koristi celu liniju” omogućava da se pre postavljanja oznake razmatra ceo objekat, umesto samo trenutno vidljivog dela.

![image22](images/entries/1a1788cc98f860e53b8ba3b1b2d7ad5b0969179f.webp)

Razvoj ove mogućnosti finansirao je grad Cirih

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Poluprečnik uglova oblačića oznaka
Stilovi oblačića sada podržavaju zaobljene uglove pomoću opcije poluprečnika ugla, što olakšava izradu vizuelno prijatnih prikaza.

![image23](images/entries/9c3d5b37de37e8db7168e68229a6bb3cd02138e6.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Oblačići za oznake
Dostupan je novi stil pokazne linije oznake u obliku govornog oblačića.

![image24](images/entries/7dcb80eacfb6e10dc6b6b05a160421a93ee78d14.webp)

Razvoj ove mogućnosti finansirao je SLYR

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Zakrivljene pokazne linije oznaka
Novi stil zakrivljene linije omogućava kartografski skladne zakrivljene pokazne linije između oznaka i objekata

Opcije obuhvataju:
- Izbor smera krivine, u smeru kazaljke ili suprotno
- Automatski izbor najboljeg smera za svaku pojedinačnu oznaku
- Kontrola stepena zakrivljenosti pokaznih linija.

![zakrivljena pokazna linija](images/entries/fd1a05c782e4e2e487a5ed876dc6c396269b0acf.gif)

![image26](images/entries/42e4e2dd600bceda0ff426996577761d9e8b1638.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Isticanje pričvršćenih početnih i krajnjih tačaka pokaznih linija
Kada je uključena opcija prikaza pričvršćenih oznaka, QGIS sada ističe i pričvršćene početne i krajnje tačke pokaznih linija. Korisnici odmah vide koje su tačke ručno postavljene, a koje automatski.

![image27](images/entries/e1de38ee6adde2a016b8d4550111ff766211f0f7.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Automatska izrada pomoćnih polja pokaznih linija
QGIS sada automatski izrađuje pomoćna polja pri interaktivnom pomeranju početka ili kraja pokazne linije. Pomeranje pokazne linije ponaša se isto kao pomeranje oznake, bez zahteva da se pomoćna polja unapred naprave.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Prijanjanje pokaznih linija
Pri interaktivnom pomeranju pokazne linije držanje tastera Shift uključuje prijanjanje na uglove u koracima od 15 stepeni.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Prečica za uključivanje i isključivanje oznaka sloja
Kontekstnom meniju vektorskih slojeva u panelu slojeva dodata je radnja za brzo uključivanje i isključivanje oznaka bez gubitka podešavanja. Ako oznake još nisu podešene, uključivanje radnje pokušava da primeni jednostavno postavljanje sa podrazumevanim parametrima.

![image28](images/entries/023bb952056e1d7f41e7a06590000f17b76d6d45.gif)

Razvoj ove mogućnosti finansirali su Prirodni resursi Kanade, ugovor: 3000720707

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Početne i krajnje tačke pokaznih linija definisane podacima
Pokazne linije oznaka sada mogu imati početak i kraj definisane podacima, što je korisno za precizno ručno postavljanje pojedinačnih pokaznih linija.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Interaktivno pomeranje pokaznih linija alatkom za pomeranje oznaka
Interaktivna alatka za pomeranje oznaka sada pomera i krajnje tačke pokazne linije kada su podešena njena polja početka ili odredišta definisana podacima.

![image29](images/entries/8bb0e3614666059f3fe66065173f207d335d3800.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Oblaci tačaka
### Mogućnost: Podrška za udaljene skupove podataka (EPT)
Oblaci tačaka obrađeni u [EPT formatu](https://entwine.io/entwine-point-tile.html) mogu se učitati sa udaljenih HTTP(S) servera, slično rasterskim ili vektorskim pločicama. Velikim skupovima tako se pristupa bez prethodnog preuzimanja LAS/LAZ datoteka. EPT je optimizovan za pločice i tok podataka, pa QGIS preuzima samo malu količinu potrebnu za trenutni prikaz i rezoluciju, u 2D i 3D.

LAS/LAZ oblaci tačaka mogu se pretvoriti u EPT pomoću programa [Entwine](https://github.com/connormanning/entwine) ili [Untwine](https://github.com/hobu/untwine), koji se takođe isporučuje uz QGIS.

Korišćenje: Upravljač izvorima podataka > kartica Oblak tačaka > kao tip izvora izaberite „Protokol” i unesite URL skupa, koji se obično završava sa „ept.json”.

Isprobajte [USGS LiDAR podatke](https://usgs.entwine.io/), koristeći vezu iz kolone „EPT” nekog skupa. Primeri krajnjih tačaka:
- [Čikago](https://s3-us-west-2.amazonaws.com/usgs-lidar-public/USGS_LPC_IL_4County_Cook_2017_LAS_2019/ept.json)
- [Maunt Bejker](https://s3-us-west-2.amazonaws.com/usgs-lidar-public/USGS_LPC_WA_MtBaker_2015_LAS_2017/ept.json)
- [Danska](https://na-c.entwine.io/dk/ept.json)
- [Holandija AHN2](https://na-c.entwine.io/ahn/ept.json)

Svaki oblak tačaka koji QGIS učita prethodno se obrađuje u EPT, u poddirektorijumu „ept_XXX” pored izvornih podataka. Zato taj direktorijum možete samo kopirati na HTTP(S) server i odmah koristiti ovu mogućnost.

![image30](images/entries/50ed450146655afb5c6ae68f0ead344cfc9eea73.webp)

Razvoj ove mogućnosti finansirao je [Hobu](https://hobu.co/)

Ovu mogućnost je razvio [Belgacem Nedjima (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Rasporedi za štampu
### Mogućnost: Opcija pretvaranja u statični tekst
Za dinamičke oznake zasnovane na izrazima sada postoji opcija „Pretvori u statični tekst” u padajućem meniju pored „Umetni/uredi izraz…” u svojstvima oznake rasporeda.

Opcija izračunava sve dinamičke delove sadržaja oznake i zamenjuje ih trenutnim vrednostima.

Tako se dinamičke oznake lako pretvaraju u statične i rezultati po potrebi ručno doteruju.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Bolji pregled XYZ slojeva u stavkama karte
Pregled XYZ slojeva u kartama rasporeda sada usklađuje nivoe zumiranja pločica sa izvezenim rasporedom pri uvećavanju i umanjivanju u uređivaču. Korisnici lakše preciziraju položaj oznaka, legende, slika i drugih stavki prema pregledu koji bolje odgovara konačnom izlazu.

Razvoj ove mogućnosti finansirao je kanton Cug - Amt für Raum und Verkehr (ARV)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
## Izrazi
### Mogućnost: Funkcija length3D
Dodata funkcija „length3D” vraća kartezijansku 3D dužinu linijske geometrije. Ako geometrija nije 3D linijski objekat, vraća njenu 2D dužinu.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Proširene funkcije izraza za nizove
Dodati su sledeći izrazi za nizove:
- array_count
- array_prioritize
- array_replace

Razvoj ove mogućnosti finansirao je kanton Lucern

Ovu mogućnost je razvio [Damiano Lombardi](https://github.com/domi4484)
### Mogućnost: Funkcija izraza za MIME tip
Nova funkcija izraza `mime_type( bytes )` vraća MIME tip, odnosno [tip medija](https://en.wikipedia.org/wiki/Media_type), ulaznog objekta bajtova

![image31](images/entries/c6aa4689915ec3337efac4284ed39a15e8cadddf.webp)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Digitalizacija
### Mogućnost: Izbor atributa najveće geometrije pri spajanju
Dijalogu potvrde pri spajanju objekata poligonskih i linijskih slojeva dodato je dugme za preuzimanje atributa najveće geometrije.

![image32](images/entries/e27a6a42f878cdfec87021d53241457aa1d8845f.webp)

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
### Mogućnost: Režim neprekidne digitalizacije
U režimu neprekidne digitalizacije tačke se automatski dodaju prateći kursor miša, kao pri slobodoručnom crtanju.

Taster „R” tokom digitalizacije prebacuje između neprekidnog i običnog, odnosno kružnog režima.

Radi sa različitim alatkama, uključujući izradu linija i poligona, dodavanje prstena ili dela, preoblikovanje, deljenje objekata i delova i druge.

![image33](images/entries/854b65b029335216c7e37c89168389f945e62fe2.gif)

Razvoj ove mogućnosti finansirali su Prirodni resursi Kanade, ugovor: 3000720707

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Prijanjanje samo na krajeve linija
Kada je ovaj režim uključen, prijanja se samo na prvo ili poslednje teme linije. Kod poligonskog sloja prijanja se samo na prvo teme prstena.

Razvoj ove mogućnosti finansirali su Prirodni resursi Kanade, ugovor: 3000720707

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Izbor temena poligonom
Korisnici sada mogu birati temena poligonom uz taster ALT tokom digitalizacije.

To olakšava izbor određenih temena alatkom za temena, smanjujući potrebu za ponavljanjem uz SHIFT ili CTRL radi dodavanja i uklanjanja iz izbora.

Smanjuje se i potreba za rotiranjem karte radi poravnanja temena za izbor. Na primer, lakše je izabrati temena zakrivljenog puta samo sa jedne strane.

Podržane su sledeće operacije:
- Alt+klik alatkom za temena započinje crtanje poligona.
- Svaki naredni klik dodaje teme privremenom poligonu.
- Backspace ili Delete uklanja poslednje dodato teme privremenog poligona.
- Esc otkazuje režim izbora poligonom, kao i uklanjanje svih temena tasterom Backspace ili Delete.
- Desni klik završava crtanje i bira sva temena unutar privremenog poligona.

![image34](images/entries/d4a70011e9064862c99827f5b940805dd2d45182.gif)

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
## Upravljanje podacima
### Mogućnost: Ikonica upozorenja u stablu slojeva za netačne CRS-ove
Nova opcija „Prikaži upozorenja o tačnosti CRS-a za slojeve u legendi projekta” uključuje ikonicu upozorenja za slojeve čiji CRS ima probleme sa tačnošću.

Primeri su dinamički CRS bez koordinatne epohe ili CRS zasnovan na ansamblu geodetskih datuma čija je tačnost lošija od granice koju je korisnik zadao.

Opcija je podrazumevano isključena i namenjena inženjerstvu, BIM-u i drugim oblastima u kojima su netačnosti metarskog ili submetarskog nivoa veoma opasne.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Osnovna podrška za koordinatnu epohu dinamičkog CRS-a
Dodata je osnovna podrška za koordinatnu epohu dinamičkih CRS-ova koji nisu vezani za ploču, u skladu sa odgovarajućim izmenama [GDAL-a](https://github.com/OSGeo/gdal/pull/3810).

QGIS sada poštuje izvornu ili odredišnu koordinatnu epohu pri transformaciji iz dinamičkog CRS-a ili u njega.

Ako se pokuša transformacija između dinamičkih CRS-ova različitih epoha, koju PROJ još ne podržava, korisnik dobija upozorenje da rezultati mogu biti obmanjujući i ne treba ih koristiti za visokoprecizan rad.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Unapređenja informacija o projekciji
Unapređeni su rad sa informacijama o projekciji i njihov prikaz u QGIS-u, uključujući:
- API za dobijanje detalja PROJ operacija za CRS-ove
- Proširene informacije o CRS-u sloja na informativnoj kartici njegovih svojstava, uključujući upozorenja o tačnosti
- Promenljiva `@map_crs_projection` za dobijanje čitljivog naziva projekcije karte, na primer „Albers Equal Area”

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Upozorenja za CRS zasnovan na ansamblu geodetskih datuma
QGIS sada prikazuje upozorenje u biraču projekcije kada se izabere CRS zasnovan na ansamblu geodetskih datuma, ukazujući na svojstveno ograničenje tačnosti tog CRS-a.

![image35](images/entries/b99e932e308d3b6d2b3868a88f3528386adb3d1f.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Zadržavanje metapodataka sloja u izvozu vektorskih datoteka
Dijalogu izvoza vektorskih datoteka dodata je opcija zadržavanja metapodataka sloja. Kada je uključena, metapodaci izvornog sloja kopiraju se u odredišnu datoteku.

Podrazumevano je uključena i obezbeđuje prenos metapodataka u nove stavke, naročito pri korišćenju GPKG formata.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Beleške sloja
QGIS sada podržava beleške sloja, koje se izrađuju radnjom „Dodaj beleške sloja” u njegovom kontekstnom meniju.

Beleške se čuvaju za svaki sloj u okviru projekta. Mogu sadržati važne poruke korisnicima, poput spiskova zadataka, uputstava za obradu ili upravljanje i drugih tekstualnih metapodataka.

Ikonica beležnice u panelu slojeva označava slojeve sa beleškama. Klik na nju otvara belešku za uređivanje.

O ovoj mogućnosti raspravljalo se u [QEP-206](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/206)

Beleške se mogu kopirati i nalepiti uobičajenim postupkom prenosa stilova između slojeva.

Beleške su podržane i čuvaju se i u QML datotekama stilova i QLR datotekama definicije sloja.

![image36](images/entries/250d188c3987a1247b9e3a414d5d72c9c681b0ad.webp)

Razvoj ove mogućnosti finansirala je Alta Ehf

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Automatsko učitavanje .shp.xml metapodataka
QGIS sada automatski učitava i pretvara ESRI metapodatke iz prateće datoteke .shp.xml. Ako postoji pri učitavanju shapefile-a, učitava se automatski i odgovarajuće popunjava dostupne metapodatke sloja.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Automatsko pretvaranje podataka ESRI Filegeodatabases u QGIS metapodatke sloja
Pri učitavanju .gdb datoteke QGIS automatski pokušava da prenese što više izvornih ESRI metapodataka u QGIS metapodatke, da budu odmah dostupni.

Razvoj ove mogućnosti finansirao je North Road / SLYR

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Čitanje domena polja iz skupova podataka
Za formate sa ugrađenim domenima polja, trenutno GPKG i GDB, QGIS automatski pretvara domen u odgovarajuće podešavanje uređivača polja.

GPKG/GDB sa kodiranim domenima automatski dobija ispravno podešen vidžet mape vrednosti, pa korisnici vide opise umesto sirovih kodova. Domen raspona minimum/maksimum pretvara se u vidžet raspona.

Razvoj ove mogućnosti finansirao je North Road

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Učitavanje GPKG slojeva tipa GEOMETRY
GeoPackage podržava slojeve opšteg tipa geometrije. U QGIS-u 3.20 sada se mogu učitati uz zadavanje željenog tipa geometrije, kao kod PostGIS-a.

![image37](images/entries/a37aab7ea49b4870a931206e88811ebabcff6546.webp)

Ovu mogućnost je razvio [Marco Bernasocchi (OPENGIS.ch)](https://www.opengis.ch)
### Mogućnost: Uređivanje bez internet veze za polja lista tekstova i brojeva
Dobra vest za PostGIS korisnike: uređivanje bez internet veze sada podržava i tipove polja sa listama tekstova i brojeva.

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
## Obrasci i vidžeti
### Mogućnost: Ponovna upotreba poslednjih vrednosti po polju za nove objekte
Proširena je kontrola ponovne upotrebe poslednjih unetih vrednosti pri izradi objekata: sada se zasebno podešava za svako atributsko polje svakog sloja.

Ranije je globalna opcija pamtila i ponovo koristila SVE vrednosti polja SVIH slojeva pri izradi novih objekata u QGIS sesiji.

To daje precizniju kontrolu obrazaca: neke vrednosti se ponovo koriste, dok se druge brišu ili dobijaju podrazumevanu vrednost iz izraza.

![image38](images/entries/73f699bdf27a1b3b35de96e7a233d12a49b585d9.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Vidžet JSON prikaza
Novi vidžet pregledno prikazuje JSON podatke kao tekst sa istaknutom sintaksom ili kao stablo.

![image39](images/entries/1061561e58e1b0807158ab415f4a13b43589d824.gif)

Razvoj ove mogućnosti finansirao je [kanton Zoloturn](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/geoportal/)

Ovu mogućnost je razvio [Damiano Lombardi](http://damiano@opengis.ch)
## Легенда слоја
### Mogućnost: Stavke legende za oznake vektorskih slojeva
QGIS sada podržava stavke legende oznaka sloja, sa prikazom stila fonta i klasa oznaka vektorskih objekata.

Korisnici tako mogu prepoznati objekte prema stilu oznake, čak i bez simbolike objekata.

Kontrola je dostupna kroz opciju „Prikaži legendu oznaka” na kartici legende u svojstvima vektorskog sloja.

![image40](images/entries/89218cecca8823903e432b9cd1a38280cc5101a9.webp)

Razvoj ove mogućnosti finansirao je kanton Glarus

Ovu mogućnost je razvio [mhugent](https://github.com/mhugent)
## Обрада
### Mogućnost: Čuvanje metapodataka sloja u algoritmu pakovanja slojeva
Nova opcija kopira metapodatke izvornog sloja u GeoPackage kao njegove podrazumevane metapodatke.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Algoritam svojstava rasterskog sloja
Algoritam dobija osnovna svojstva rastera: veličinu u pikselima, dimenzije piksela u jedinicama karte, broj kanala i vrednost bez podataka.

Namenjen je izdvajanju tih svojstava kao ulaza za druge algoritme modela, na primer prosleđivanju dimenzija piksela postojećeg rastera GDAL algoritmu.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Unapređena rasterizacija sa 3D podrškom
GDAL rasterizacija, pretvaranje vektora u raster, sada podržava 3D podatke i korišćenje Z vrednosti objekta, odnosno visine, kao vrednosti upisa.

Ova opcija određuje izdvajanje vrednosti upisa iz Z koordinata objekta. Radi sa tačkama i linijama, uz linearnu interpolaciju duž segmenata. Za poligone radi ispravno samo ako su ravni, sa istom Z vrednošću svih temena.

Ovu mogućnost je razvio [talledodiego](https://github.com/talledodiego)
### Mogućnost: Čuvanje samo izabranih objekata u algoritmu pakovanja slojeva
Algoritam pakovanja slojeva prilagođen je da podrži čuvanje samo izabranih objekata

Ovu mogućnost je razvio [Stefan Conrads](https://github.com/stefancon)
### Mogućnost: Nivoi dnevnika u kontekstu obrade
Klasi QgsProcessingContext dodato je svojstvo nivoa dnevnika

Algoritmi tako prilagođavaju izlaz prema nivou evidentiranja.

Komandna alatka qgis_process dobila je prekidač \--verbose za opširan dnevnik.

Razvoj ove mogućnosti finansirali su Prirodni resursi Kanade, ugovor: 3000720411

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Prerada prijanjanja geometrija donosi veliko ubrzanje
U ovom razvojnom ciklusu prerađen je algoritam prijanjanja geometrija QGIS-a i znatno ubrzan. Skupovi za koje je bilo potrebno više od 10 minuta sada se obrađuju za manje od 10 sekundi.

Razvoj ove mogućnosti finansirao je [SwissTierras Colombia](https://www.swisstierrascolombia.com)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Funkcija last_value u algoritmu agregacije
Alatka agregacije sada uključuje funkciju `last_value`, naročito korisnu kada redosled ulaznih podataka ima značenje.

![image41](images/entries/77afe9dba20e9134db3a1c628c5eeebab275b87a.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
## Opcije aplikacije i projekta
### Mogućnost: Globalno isključivanje praćenja direktorijuma
Korisnici mogu ručno isključiti podrazumevano praćenje direktorijuma u pregledaču, a organizacije ga mogu onemogućiti u svojim instalacijama.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: API-ji za XML izvoz i uvoz podešavanja autentifikacije
Upravljač autentifikacijom sada ima funkcije izvoza i uvoza koje još nisu izložene korisničkom interfejsu. Složena podešavanja, poput OAuth2, mogu se po želji šifrovati ili čuvati kao običan tekst radi lakšeg upravljanja.

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Претраживач
### Mogućnost: Prilagođene boje ikonica direktorijuma u pregledaču
Korisnici sada mogu zadati različite boje ikonica direktorijuma i tako ih označiti radi bržeg snalaženja u složenim strukturama.

![image42](images/entries/5135bb429434786f87aca3d2deeb980ce874ae44.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Grupa OWS uklonjena iz QGIS pregledača
Nefunkcionalna i suvišna grupa „OWS” uklonjena je iz panela QGIS pregledača.

Ovu mogućnost je razvio [Loïc Bartoletti](https://github.com/lbartoletti)
## Dobavljači podataka
### Mogućnost: Podrška za liste tipova integer, real i integer64 u OGR-u
OGR drajver dobio je dodatne tipove polja lista za podržane formate, kao što je Geojson.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Prošireno čitanje svojstava sloja na druge tipove
Pristup QGIS-a informacijama iz metapodataka sloja, na primer čitanje obuhvata, ranije je bio ograničen na vektorske slojeve. Sada je proširen na rastere, oblake tačaka i druge tipove slojeva.

Razvoj ove mogućnosti finansirao je Ifremer

Ovu mogućnost je razvio [rldhont](https://github.com/rldhont)
## QGIS Server
### Mogućnost: Neprozirnost spoljnog sloja
Podrška za kontrolu neprozirnosti spoljnih ili udaljenih slojeva koje pruža QGIS Server

Ovu mogućnost je razvio [mhugent](https://github.com/mhugent)
### Mogućnost: Podesivi URL servisa
QGIS Server dobio je dodatne opcije za bolje GetCapabilities odgovore bez popunjavanja raznih polja projekta. Mnoge opcije mogu se zadati promenljivama okruženja ili zaglavljima posredničkog servera.

Server razrešava dodate opcije sledećim redom:
- Vrednost zadata za servis u projektu.
- Promenljiva okruženja `<service>_SERVICE_URL`.
- Promenljiva okruženja `SERVICE_URL`.
- Prilagođeno zaglavlje `X-Qgis-<service>-Service-Url`.
- Prilagođeno zaglavlje `X-Qgis-Service-Url`.
- Formiranje iz standardnog zaglavlja `Forwarded`.
- Formiranje iz približno standardnih zaglavlja `X-Forwarded-Host` i `X-Forwarded-Proto`.
- Formiranje iz standardnog zaglavlja `Host` i protokola servera.
- Formiranje iz naziva i protokola servera.

Ovu mogućnost je razvio [Stéphane Brunner](https://github.com/sbrunner)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault
| Naziv greške | URL (ako je prijavljeno, Github) | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) |
| --- | --- | --- | --- |
| Upozorenje prevodioca u QgsMeshDatasetGroupStore::readXml() | neprijavljeno | [PR #43304](https://github.com/qgis/QGIS/pull/43304) | Није доступно |
| QGIS se ruši sa GDAL-om 3.3 | [#43224](https://github.com/qgis/QGIS/issues/43224) | [PR #43306](https://github.com/qgis/QGIS/pull/43306) | [PR #43323](https://github.com/qgis/QGIS/pull/43323) |
| Podaci se oštećuju pri brisanju polja u određenom GeoPackage sloju | [#42768](https://github.com/qgis/QGIS/issues/42768) | [PR #43309](https://github.com/qgis/QGIS/pull/43309) | [PR #43322](https://github.com/qgis/QGIS/pull/43322) |
| PyQGIS: URI WMS-T sloja bez timeDimensionExtent ruši QGIS | [#43158](https://github.com/qgis/QGIS/issues/43158) | [PR #43310](https://github.com/qgis/QGIS/pull/43310) | [PR #43324](https://github.com/qgis/QGIS/pull/43324) |
| Oštećenje podataka: neuspešno prepisivanje GPKG OID/FID preliva vrednost u sledeću atributsku kolonu | [#42274](https://github.com/qgis/QGIS/issues/42274) | [PR #43311](https://github.com/qgis/QGIS/pull/43311) | [PR #43360](https://github.com/qgis/QGIS/pull/43360) |
| „Podeli objekte” izaziva gubitak podataka | [#41283](https://github.com/qgis/QGIS/issues/41283) | [PR #43328](https://github.com/qgis/QGIS/pull/43328) | [PR #43340](https://github.com/qgis/QGIS/pull/43340) |
| Provere ograničenja stranih ključeva zanemaruju se u GPKG-u | [#34728](https://github.com/qgis/QGIS/issues/34728) | [PR #43330](https://github.com/qgis/QGIS/pull/43330) | Nije odgovarajuće |
| Neobična poruka greške iz sastavljača SQL upita u WFS klijentu | [#42985](https://github.com/qgis/QGIS/issues/42985) | [PR #43334](https://github.com/qgis/QGIS/pull/43334) | [PR #43341](https://github.com/qgis/QGIS/pull/43341) |
| Obrada WFS 1.1.0 ExceptionReport odgovora: QGIS traži atribut „exceptionCode”, a specifikacija navodi „code” | [#42196](https://github.com/qgis/QGIS/issues/42196) | [PR #43335](https://github.com/qgis/QGIS/pull/43335) | [PR #43342](https://github.com/qgis/QGIS/pull/43342) |
| Izvoz izbora iz velikog WFS sloja ne uspeva | [#42049](https://github.com/qgis/QGIS/issues/42049) | [PR #43336](https://github.com/qgis/QGIS/pull/43336) | [PR #43343](https://github.com/qgis/QGIS/pull/43343) |
| Dugačak (?) WKT dovodi do neuspeha sloja razgraničenog teksta u verzijama 3.16 i 3.18 | [#43256](https://github.com/qgis/QGIS/issues/43256) | [PR #43337](https://github.com/qgis/QGIS/pull/43337) | [PR #43339](https://github.com/qgis/QGIS/pull/43339) |
| Pogrešan SRS pri čitanju PostGIS sloja | neprijavljeno | [PR #43338](https://github.com/qgis/QGIS/pull/43338) | Nije odgovarajuće |
| Mrežasti podaci ERA5 u GRIB formatu | [#41809](https://github.com/qgis/QGIS/issues/41809) | [GDAL PR 3875](https://github.com/OSGeo/gdal/pull/3875) | [GDAL PR 3877](https://github.com/OSGeo/gdal/pull/3877) |
| Dva filtrirana OGR sloja istog izvornog skupa ne vraćaju ispravan broj objekata i obuhvat pri ponovnom učitavanju projekta | [#43361](https://github.com/qgis/QGIS/issues/43361) | [PR #43372](https://github.com/qgis/QGIS/pull/43372) | [PR #43394](https://github.com/qgis/QGIS/pull/43394) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Even Rouault](https://www.spatialys.com/en/home/)
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti
| Naziv greške | URL (ako je prijavljeno, Github) | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) |
| --- | --- | --- | --- |
| Upravljač izvorima podataka ne prepoznaje tačan 3D tip geometrije PostGIS tabela GeometryZ | [#43268](https://github.com/qgis/QGIS/issues/43268) | [PR #43326](https://github.com/qgis/QGIS/pull/43326) |  |
| Uslovno oblikovanje tabele atributa ne radi uz uslov \$geometry is NULL | [#43252](https://github.com/qgis/QGIS/issues/43252) | Kod mene radi |  |
| Nepotpuni izlazi QgsZonalStatistics.calculateStatistics() | [#43245](https://github.com/qgis/QGIS/issues/43245) | [PR #43332](https://github.com/qgis/QGIS/pull/43332) | [PR #43378](https://github.com/qgis/QGIS/pull/43378) |
| Neispravan zahtev na feed.qgis.org | [#43232](https://github.com/qgis/QGIS/issues/43232) | [PR #43333](https://github.com/qgis/QGIS/pull/43333) | Nije relevantno |
| Server: WFS3/API Features — kolone i sadržaj se preklapaju na HTML stranicama stavki podataka | [#42269](https://github.com/qgis/QGIS/issues/42269) | [PR #43363](https://github.com/qgis/QGIS/pull/43363) | [PR #43380](https://github.com/qgis/QGIS/pull/43380) |
| Transformacija geodetskog datuma prilagođenom GSB mrežom ne radi za WMS sloj u QGIS Server-u | [#43072](https://github.com/qgis/QGIS/issues/43072) | [PR #43365](https://github.com/qgis/QGIS/pull/43365) | Nije relevantno |
| Server: ispravka neprijavljenog problema QGIS_OPTIONS_PATH koji zapravo ne radi za proj | neprijavljeno | [PR #43366](https://github.com/qgis/QGIS/pull/43366) | Nije odgovarajuće |
| Kaskadni WFS getfeatureinfo ne uspeva | [#42062](https://github.com/qgis/QGIS/issues/42062) | Kod mene radi |  |
| Samostalni server: ispravka neprijavljene nepodržanosti skladišta projekata sa -p | neprijavljeno | [PR #43381](https://github.com/qgis/QGIS/pull/43381) | [PR #43464](https://github.com/qgis/QGIS/pull/43464) |
| QGIS Server GetPrint: HIGHLIGHT_GEOM se ne štampa kada slojevi prate temu karte | [#34178](https://github.com/qgis/QGIS/issues/34178) | [PR #43391](https://github.com/qgis/QGIS/pull/43391) | Rizično |
| Broj objekata je pogrešan pri dodavanju iz tabele sa mešovitim geometrijama | [#43199](https://github.com/qgis/QGIS/issues/43199) | Kod mene radi |  |
| Nisu pronađeni svi tipovi geometrije u PostGIS tabeli prostornog tipa Geometry | [#43186](https://github.com/qgis/QGIS/issues/43186) | [PR #43419](https://github.com/qgis/QGIS/pull/43419) | Rizično |
| Ikonica se ne ažurira pri čuvanju privremenog sloja | neprijavljeno | [PR #43431](https://github.com/qgis/QGIS/pull/43431) | [PR #43463](https://github.com/qgis/QGIS/pull/43463) |
| Ispravka spiska protokola u prilagođenim SSH podešavanjima | neprijavljeno | [PR #43432](https://github.com/qgis/QGIS/pull/43432) | Nije odgovarajuće |
| Pad kada tabela sa prikazom samo vidljivih objekata i spojevima ostane otvorena pri izlasku iz QGIS-a | [#43287](https://github.com/qgis/QGIS/issues/43287) | [PR #43434](https://github.com/qgis/QGIS/pull/43434) | Nije odgovarajuće |
| „Prikaži oznaku” je isključeno u uređivaču vidžeta, ali se oznaka i dalje prikazuje u obrascu atributa ako je vidžet polja smešten na karticu uređivača sa prevlačenjem | [#43103](https://github.com/qgis/QGIS/issues/43103) | [PR #43435](https://github.com/qgis/QGIS/pull/43435) | Treba uraditi |
| Pregledač dodaje slojeve u projekte sa početnim razmakom | [#43129](https://github.com/qgis/QGIS/issues/43129) | [PR #43436](https://github.com/qgis/QGIS/pull/43436) | Nije odgovarajuće |
| Greška saveStyleToDatabase() pri čuvanju više slojeva u GPKG | [#42988](https://github.com/qgis/QGIS/issues/42988) | Kod mene radi |  |
| Parametri vidžeta relacija ne ostaju sačuvani u uređivaču sa prevlačenjem | [#43123](https://github.com/qgis/QGIS/issues/43123) | [PR #43468](https://github.com/qgis/QGIS/pull/43468) | Nije odgovarajuće |
| Iscrtavanje prema pravilima ponekad ne prikazuje sve rezultate | [#43181](https://github.com/qgis/QGIS/issues/43181) | [PR #43502](https://github.com/qgis/QGIS/pull/43502) | Rizično |
| Ispravka neprijavljenih nedostajućih statistika rasterskih kanala u informativnom panelu | neprijavljeno | [PR #43507](https://github.com/qgis/QGIS/pull/43507) |  |
| Rasterski kalkulator ne izrađuje i ne čuva statistike izlaznih rastera | [#42835](https://github.com/qgis/QGIS/issues/42835) | [PR #43512](https://github.com/qgis/QGIS/pull/43512) | Nije prioritet |
| Veza vrednosti u obrascu atributa ne poštuje podrazumevanu vrednost kolone | [#41951](https://github.com/qgis/QGIS/issues/41951) | Kod mene radi |  |
| Tabela atributa u prikazu obrasca može prikazivati „fantomske” atribute | [#43477](https://github.com/qgis/QGIS/issues/43477) | [PR #43533](https://github.com/qgis/QGIS/pull/43533) | Nije prioritet |
| Problem podrazumevane klauzule PG identity | <https://lists.osgeo.org/pipermail/qgis-user/2021-June/048983.html> | [PR #43529](https://github.com/qgis/QGIS/pull/43529) | Nije odgovarajuće |
| PyQGIS 3.18.3: greška pri dodavanju WMS sloja | [#43580](https://github.com/qgis/QGIS/issues/43580) | [PR #43581](https://github.com/qgis/QGIS/pull/43581) | Treba uraditi |
| „Ponovo koristi poslednje unete vrednosti atributa” usporava izradu objekata u velikom vektorskom sloju | [#42909](https://github.com/qgis/QGIS/issues/42909) | [PR #43584](https://github.com/qgis/QGIS/pull/43584) | Treba uraditi |
| Brisanje „svih ostalih vrednosti” kvari kategorisanu simboliku zasnovanu na datumu | [#43651](https://github.com/qgis/QGIS/issues/43651) | [GDAL PR 3978](https://github.com/OSGeo/gdal/pull/3978) |  |
| Ispravka izgradnje dokumentacije sa doctest proverama | <https://github.com/qgis/QGIS-Documentation/pull/6747> | <https://github.com/qgis/QGIS-Documentation/pull/6747> | Nije relevantno |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Paul Blottiere
| Naziv greške | URL (ako je prijavljeno, Github) | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) |
| --- | --- | --- | --- |
| VERSION je sada obavezan u WMS 1.3.0 GetMap zahtevima | neprijavljeno | [PR #43459](https://github.com/qgis/QGIS/pull/43459) | [PR #43467](https://github.com/qgis/QGIS/pull/43467) |
| WMTS GetCapabilities i redosled osa | [#34826](https://github.com/qgis/QGIS/issues/34826) | [PR #43280](https://github.com/qgis/QGIS/pull/43280) | [PR #43772](https://github.com/qgis/QGIS/pull/43772) |
| Korišćenje najniže verzije pri WMS pregovaranju | [#41051](https://github.com/qgis/QGIS/issues/41051) | [PR #41376](https://github.com/qgis/QGIS/pull/41376) | Rizično |
| QGIS se u nekim okolnostima ruši pri dodavanju zapisa u tabelu memorijskog privremenog sloja | [#42578](https://github.com/qgis/QGIS/issues/42578) | Kod mene radi |  |
| QGIS neprimetno ne uspeva kada ne može da napravi pomoćni sloj | neprijavljeno | [PR #43543](https://github.com/qgis/QGIS/pull/43543) | [PR #43773](https://github.com/qgis/QGIS/pull/43773) |
| Nije moguće sačuvati pomoćno skladište | [#26365](https://github.com/qgis/QGIS/issues/26365) | [PR #43560](https://github.com/qgis/QGIS/pull/43560) | Rizično |
| WMS GetFeatureInfo nad vremenski omogućenim slojem ne prosleđuje parametar TIME | [#42141](https://github.com/qgis/QGIS/issues/42141) | [PR #43599](https://github.com/qgis/QGIS/pull/43599) | [PR #43774](https://github.com/qgis/QGIS/pull/43774) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Paul Blottiere](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Denis Rouzaud
| Naziv greške | URL (ako je prijavljeno, Github) | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) |
| --- | --- | --- | --- |
| Parametri vidžeta relacija ne ostaju sačuvani u uređivaču sa prevlačenjem | [#43123](https://github.com/qgis/QGIS/issues/43123) | [PR #43479](https://github.com/qgis/QGIS/pull/43479) | nije relevantno |
| Upotreba tekstualnog polja samo za čitanje umesto padajuće liste u referenci relacije ne omogućava dodavanje podređenog objekta iz nadređenog | [#42813](https://github.com/qgis/QGIS/issues/42813) | [PR #43509](https://github.com/qgis/QGIS/pull/43509) | Previše rizično / nije vredno truda |
| Filter pretraživača objekata svih slojeva nema otvaranje obrasca, dok aktivni filter ima; prikaz obrasca umesto greške za slojeve bez geometrije | neprijavljeno | [PR #43462](https://github.com/qgis/QGIS/pull/43462) | ? |
| Nije moguće dodati polimorfne relacije | [#41959](https://github.com/qgis/QGIS/issues/41959) | [PR #43488](https://github.com/qgis/QGIS/pull/43488) | nije relevantno |
| Izraz filtera iz vidžeta reference relacije u obrascu atributa ne radi ispravno | [#42803](https://github.com/qgis/QGIS/issues/42803) | [PR #43523](https://github.com/qgis/QGIS/pull/43523) | да |
| Ispravka stavke slike u rasporedu koja ne obrađuje ispravno nepostojeću putanju dobijenu izrazom | [#42280](https://github.com/qgis/QGIS/issues/42280) | [PR #43119](https://github.com/qgis/QGIS/pull/43119) |  |
| Greška relacija: nestaje dugme za zumiranje na podređeni objekat | [#34477](https://github.com/qgis/QGIS/issues/34477) | Kod mene radi |  |
| Vidžeti veze vrednosti i reference relacije: stavke se sortiraju iako opcija „Sortiraj po vrednosti” NIJE uključena | [#26468](https://github.com/qgis/QGIS/issues/26468) | Za sada nije jasno kako to ispraviti |  |
| Greške pri dodavanju objekta sa polimorfnom relacijom | [#41962](https://github.com/qgis/QGIS/issues/41962) | Ispravljeno |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Denis Rouzaud](https://www.opengis.ch/)
### Mogućnost: Ispravke grešaka koje je uradio Loïc Bartoletti
| Naziv greške | URL (ako je prijavljeno, Github) | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) |
| --- | --- | --- | --- |
| QgsProjectionSelectionWidget::selectCrs() ne može se redefinisati u Python-u | [#43019](https://github.com/qgis/QGIS/issues/43019) | Kod mene radi. |  |
| Greška? u FindPyQt5.py | [#41913](https://github.com/qgis/QGIS/issues/41913) | [#41913](https://github.com/qgis/QGIS/issues/41913) | nije relevantno |
| Nedostaje ikonica osnovnog dodatka za proveru geometrija | [#42708](https://github.com/qgis/QGIS/issues/42708) | [PR #43536](https://github.com/qgis/QGIS/pull/43536) | [PR #43549](https://github.com/qgis/QGIS/pull/43549) |
| Uklanjanje nefunkcionalne OWS grupe iz QGIS pregledača | [#24841](https://github.com/qgis/QGIS/issues/24841) | [PR #43559](https://github.com/qgis/QGIS/pull/43559) | Nije odgovarajuće |
| Izgradnja ne uspeva sa spoljnim qwtpolar-om | [#41910](https://github.com/qgis/QGIS/issues/41910) | [PR #43551](https://github.com/qgis/QGIS/pull/43551) | [PR #43583](https://github.com/qgis/QGIS/pull/43583) |
| Alatka za proveru geometrija ne čuva izmene podrazumevane radnje | [#42489](https://github.com/qgis/QGIS/issues/42489) | [PR #43550](https://github.com/qgis/QGIS/pull/43550) | [PR #43568](https://github.com/qgis/QGIS/pull/43568) |
| Pogrešna izlazna lokacija grešaka pri proveri ispravnosti podataka sa određenom 3D greškom | [#43582](https://github.com/qgis/QGIS/issues/43582) | [PR #43588](https://github.com/qgis/QGIS/pull/43588) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Loïc Bartoletti](https://www.oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Julien Cabieces
| Naziv greške | URL (ako je prijavljeno, Github) | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) |
| --- | --- | --- | --- |
| PostgreSQL tabele sa intarray poljima kao primarnim ključem izazivaju probleme u Python skriptama | [#42778](https://github.com/qgis/QGIS/issues/42778) | [PR #43493](https://github.com/qgis/QGIS/pull/43493) | [PR #43510](https://github.com/qgis/QGIS/pull/43510) |
| Nije moguće napraviti QgsFeatureFilterModel u PyQGIS-u | [#42488](https://github.com/qgis/QGIS/issues/42488) | [PR #43494](https://github.com/qgis/QGIS/pull/43494) | [PR #43516](https://github.com/qgis/QGIS/pull/43516) |
| QGIS se ruši pri učitavanju UI datoteke | [#42379](https://github.com/qgis/QGIS/issues/42379) | Radi |  |
| Polje QVariantList ne prikazuje ništa u tabeli atributa kada lista ima jednu vrednost | [#33108](https://github.com/qgis/QGIS/issues/33108) | [PR #43508](https://github.com/qgis/QGIS/pull/43508) | [PR #43530](https://github.com/qgis/QGIS/pull/43530) |
| Kopiranje CRS-a u ostavu pri kopiranju izabranih objekata | [#40117](https://github.com/qgis/QGIS/issues/40117) | [PR #43527](https://github.com/qgis/QGIS/pull/43527) | [PR #43532](https://github.com/qgis/QGIS/pull/43532) |
| Otvoren zadatak veze u izvršavanju onemogućava izlazak iz QGIS-a | [#40001](https://github.com/qgis/QGIS/issues/40001) | [PR #43587](https://github.com/qgis/QGIS/pull/43587) |  |
| Upravljač dodacima ne radi sa posredničkim serverom | [#43284](https://github.com/qgis/QGIS/issues/43284) | Povratne informacije |  |
| Obrazac ne uspeva da inicijalizuje \$geometry | [#34791](https://github.com/qgis/QGIS/issues/34791) | [PR #43617](https://github.com/qgis/QGIS/pull/43617) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces](https://www.oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Peter Petrik
| Naziv greške | URL (ako je prijavljeno, Github) | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) |
| --- | --- | --- | --- |
| Lozinke se ne mogu sačuvati u keychain na macOS-u sa QGIS-om 3.16 | [#40541](https://github.com/qgis/QGIS/issues/40541) | Povratne informacije |  |
| Neispravan profil pokreće dve instance | [#29379](https://github.com/qgis/QGIS/issues/29379) | Više nije problem |  |
| Greška inicijalizacije GRASS dodatka na macOS-u | [#41782](https://github.com/qgis/QGIS/issues/41782) | Kod mene radi. |  |
| Upravljač izvorima podataka pogrešno određuje obuhvat PostGIS rastera na macOS-u | [#43042](https://github.com/qgis/QGIS/issues/43042) | Istraga |  |
| Pad sa oblacima tačaka pri zumiranju u 3D pregledniku \[Mac\] | [#41903](https://github.com/qgis/QGIS/issues/41903) | [PR #43743](https://github.com/qgis/QGIS/pull/43743) | nije relevantno |
| Pad pri uključivanju opcije „Prikaži granične okvire” u 3D podešavanjima | [#40766](https://github.com/qgis/QGIS/issues/40766) | [PR #43755](https://github.com/qgis/QGIS/pull/43755) | backport_bot |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson
| Naziv greške | URL (ako je prijavljeno, Github) | URL izmene (GitHub) | Izmena preneta u 3.16 (GitHub) |
| --- | --- | --- | --- |
| Ispravka zastoja QGIS-a pri pretraživanju udaljenih lokacija u pregledaču | Više zahteva za izmenu |  |  |
| \[3d\] Ispravka prikaza zakrivljenih linija jednostavnim linijskim iscrtavačem | neprijavljeno | [Izmena 700390a](https://github.com/qgis/QGIS/commit/700390abff6928636de010c49746a10129c215eb) |  |
| Ispravka pregleda sloja kroz panel pregledača | [#43303](https://github.com/qgis/QGIS/issues/43303) | [Izmena 7bf85a0](https://github.com/qgis/QGIS/commit/7bf85a0cccc105208a0a9563396ad8ca10a38810) |  |
| \[izrazi\] Ispravka izračunavanja round(\...) kada je ulaz tekst sa decimalnim brojem | [#36467](https://github.com/qgis/QGIS/issues/36467) | [Izmena 42c2061](https://github.com/qgis/QGIS/commit/42c2061c5418bbcfa2fde8aac35486ac7fcb26b1) |  |
| Ispravka gubitka podešavanja maskiranja oznaka za slojeve sa znakovima „,” ili „;” u tekstu | [#37473](https://github.com/qgis/QGIS/issues/37473) | [Izmena 3d4e2f4](https://github.com/qgis/QGIS/commit/3d4e2f460f5ca04a469a2549c69b96dea889b174) |  |
| Ispravka zaostalog maskiranja simbola koje može prinudno rasterizovati kartu | neprijavljeno | [Izmena ffc500d](https://github.com/qgis/QGIS/commit/ffc500d79de02d9f83d36a8fa40b4436079be04d) |  |
| Ispravka izbora objekata koji koriste promenljive u pravilima filtera | [#42006](https://github.com/qgis/QGIS/issues/42006) | [Izmena d41c234](https://github.com/qgis/QGIS/commit/d41c2342676098e9c9991305711b9eea748bb858) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| \[oznake\] Podrazumevano rastojanje „od granica simbola” pri kartografskom postavljanju oznaka tačaka | [#25866](https://github.com/qgis/QGIS/issues/25866) | [Izmena 4ad5d36](https://github.com/qgis/QGIS/commit/4ad5d36d93df8eaf0105aed2c9918197f5bf67ef) |  |
| Ispravka PyQGIS konstruktora QgsLineString koji prihvata samo liste QgsPoint, a ne QgsPointXY kao u dokumentaciji | [#43200](https://github.com/qgis/QGIS/issues/43200) | [Izmena 2b6c3c1](https://github.com/qgis/QGIS/commit/2b6c3c1db2cc3c8214a6c019c2c044b8bae712f2) |  |
| Ispravka pada pri promeni nivoa simbola u panelu stilova | [#42671](https://github.com/qgis/QGIS/issues/42671) | [Izmena f3f4c17](https://github.com/qgis/QGIS/commit/f3f4c17c5fa1d71670d505a2938da2345c683909) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Omogućeno poništavanje podešavanja dugmadi za svojstva definisana podacima koja upućuju na nepostojeća polja. | neprijavljeno | [Izmena ee03ad5](https://github.com/qgis/QGIS/commit/ee03ad5991094ec975118c986075d0e830dec469) |  |
| \[obrada\] Python stavka u istoriji treba da bude red processing.run, a ne processing.execAlgorithmDialog | neprijavljeno | [Izmena 61ac64c](https://github.com/qgis/QGIS/commit/61ac64c5a146adc72d38eaf5ab3fe35a6f51be20) |  |
| Sprečavanje pada zbog iscrtavanja fontovskih markera ogromnom veličinom fonta | [#42270](https://github.com/qgis/QGIS/issues/42270) | [Izmena 12d1078](https://github.com/qgis/QGIS/commit/12d1078a8bc11caef7002629e6315cf50522e732) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Ispravka nedostupnosti Qgis::MessageLevel::None u PyQGIS-u | [#42996](https://github.com/qgis/QGIS/issues/42996) | [Izmena 02266ef](https://github.com/qgis/QGIS/commit/02266ef8e66ef6613d27e7818e0e7adf0d5a3271) |  |
| Ispravka granica markera koje pogrešno uključuju isključene slojeve simbola | neprijavljeno | [Izmena ca54e8f](https://github.com/qgis/QGIS/commit/ca54e8f8520453954e06e4d91adbd375287ddadd) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Ispravka zastoja pri iscrtavanju spojenih slojeva | [#38551](https://github.com/qgis/QGIS/issues/38551) | [Izmena ca00377](https://github.com/qgis/QGIS/commit/ca00377027dc7ae6066d8ca5fc3da35ad46dd7c2) | [Izmena cdbf722](https://github.com/qgis/QGIS/commit/cdbf7224f716a7272e89239895ae254d2ee31bcd) |
| \[vreme\] Ispravka animacija sa necelobrojnim intervalom, na primer 1,5 sat | neprijavljeno | [Izmena 81ec79c](https://github.com/qgis/QGIS/commit/81ec79c0e5d31f0e56413fdb01af320fbc00c564) |  |
| Ispravka izbora atributa za naziv DXF sloja | [#42575](https://github.com/qgis/QGIS/issues/42575) | [Izmena 66c6ef9](https://github.com/qgis/QGIS/commit/66c6ef96bcd4bcce4fa06cfc4ea62c87ac2898c9) |  |
| Ispravka sitne greške vidžeta oznaka prema pravilima koja dopušta isključivanje i filtera i opcije inače | neprijavljeno | [Izmena 1fcb9752](https://github.com/qgis/QGIS/commit/1fcb97522c34d319c18bab13e4ccc64d6161bbef) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Ispravka nemogućnosti vraćanja pravila „inače” na obično pravilo oznaka | neprijavljeno | [Izmena de92ca0](https://github.com/qgis/QGIS/commit/de92ca034714452e8de139584518277092ea6c3c) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Ispravka pogrešnih vrednosti svojstava definisanih podacima kada povezano polje ima NULL vrednost | neprijavljeno | [Izmena 4e25c6b](https://github.com/qgis/QGIS/commit/4e25c6bcf413c8d93a09839696dbc93ae0e55f64) | [Izmena 2a3bcc3](https://github.com/qgis/QGIS/commit/2a3bcc365d901c3d69270fd9c4a9a2165c2cbd31) |
| Ispravka transformacije koordinata pri izvozu objekata u DXF | [#43449](https://github.com/qgis/QGIS/issues/43449) | [Izmena 65c02e0](https://github.com/qgis/QGIS/commit/65c02e024a767ccc57283ec29a9c1b6d6ef8003f) | [Izmena 044f6a1](https://github.com/qgis/QGIS/commit/044f6a1ec2d96314805ee9ab9be73d8d25e38597) |
| \[obrada\] Izlazi podalgoritama modela ne nude se kao izbor za ulazne parametre sa više slojeva pri pokretanju modela | [#41210](https://github.com/qgis/QGIS/issues/41210) | [Izmena f4477b2](https://github.com/qgis/QGIS/commit/f4477b2cc4f29553ceb8c3d2d82139bc955ffd0c) |  |
| Proširena dokumentacija QgsPoint/QgsPointXY objašnjava kada koristiti koju klasu | [#43598](https://github.com/qgis/QGIS/issues/43598) | [Izmena ae83444](https://github.com/qgis/QGIS/commit/ae83444c9f0c5ce8056ac7b282d6fb1dedc43ad4) |  |
| Ispravka pada pri otkazivanju alatke unije | [#43553](https://github.com/qgis/QGIS/issues/43553) | [Izmena b1f50bb](https://github.com/qgis/QGIS/commit/b1f50bbc2cefe593918b73af7d2b92ffac9b764d) | [Izmena 1f25ba5](https://github.com/qgis/QGIS/commit/1f25ba5dbc58bc2f2efd1d930a6104110abe1569) |
| Ispravka neispravnog kopiranja podešavanja prinudnog rasterskog iscrtavanja sloja | [#43535](https://github.com/qgis/QGIS/issues/43535) | [Izmena 1313786](https://github.com/qgis/QGIS/commit/131378650ff47f35588eed04162a7e2f2c728abf) | [Izmena dcd016b](https://github.com/qgis/QGIS/commit/dcd016bace01506aa283aa7e6760ebe13bfa0d73) |
| Ispravka velike regresije performansi tabele atributa | neprijavljeno | [Izmena 5fdb88b](https://github.com/qgis/QGIS/commit/5fdb88bae3e40316a489d71594f17548f7a55f00) | [Izmena 4970c3a](https://github.com/qgis/QGIS/commit/4970c3a9dbc66d1b2d155e3cdd07df200ee1c14a) |
| Ispravka sporog rada tabele atributa sa filterom izmenjenih ili novih objekata | neprijavljeno | [Izmena af021f1](https://github.com/qgis/QGIS/commit/af021f10fb73d4850a0486527775e7fdc101ef47) |  |
| Ispravka pogrešne poruke greške pri izradi izraza za tekstualnu stavku rasporeda | [#42884](https://github.com/qgis/QGIS/issues/42884) | [Izmena db74013](https://github.com/qgis/QGIS/commit/db74013c7fc5966436fc41b3d912e93367bbec23) |  |
| Jasnije oznake u vremenskom kontroleru | neprijavljeno | [Izmena ed346d8](https://github.com/qgis/QGIS/commit/ed346d88fd3ebdf16839fa5b750dc92731cecfb6) |  |
| Ispravno ponovno iscrtavanje karte pri primeni izmena svojstava projekta | neprijavljeno | [Izmena 41f9842](https://github.com/qgis/QGIS/commit/41f98420e028c251cd0619242b5c1e8d01f5d41e) | [Izmena 607b44b](https://github.com/qgis/QGIS/commit/607b44b1e0175a97c103eb7c04f2450c1ff924d3) |
| Ispravan rad interaktivnih alatki oznaka sa svojstvima definisanim podacima koja nisu povezana sa poljima | neprijavljeno | [Izmena c6bd366](https://github.com/qgis/QGIS/commit/c6bd366112f92e836dd071dd395f8b3dbf982d50) |  |
| Ispravka pada pri oznakama sa x/y definisanim podacima kada transformacija tih koordinata izazove grešku projekcije | neprijavljeno | [Izmena 8943ac7](https://github.com/qgis/QGIS/commit/8943ac76d598f96c59d59a2ed530a972f07f89a1) | [Izmena 2fe68cc](https://github.com/qgis/QGIS/commit/2fe68cc2f9c776f12fb94886d9c5d660a7d2a99f) |
| \[vreme\] Ispravka generisanja filtera vremenskih vektorskih slojeva | [#38468](https://github.com/qgis/QGIS/issues/38468) | [Izmena 544708f](https://github.com/qgis/QGIS/commit/544708f4aade5c4451463e045fd23c168552ab40) |  |
| Ispravka oblikovanja blokova izuzetaka u PyQGIS dokumentaciji | neprijavljeno | [Izmena 8359281](https://github.com/qgis/QGIS/commit/835928101213484c23f46e5c91b8329102478534) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Ispravka transformacija koordinata u zonskoj statistici | [#26858](https://github.com/qgis/QGIS/issues/26858) | [Izmena e70cf8d](https://github.com/qgis/QGIS/commit/e70cf8da2747c13e02866bc940ce4dbb3af41815) | [Izmena c82678d](https://github.com/qgis/QGIS/commit/c82678dd6136de79cd76206c9ca25b1f9e34abd2) |
| Bez pretpostavke da je dostupan owslib \>= 0.20 | [#38074](https://github.com/qgis/QGIS/issues/38074) | [Izmena 3cf9083](https://github.com/qgis/QGIS/commit/3cf9083743de2a72893d2efeddcfb29f3ea7130f) | [Izmena eb1a55a](https://github.com/qgis/QGIS/commit/eb1a55a146d1dddb7ddf52da9c961e4c5a8cce96) |
| Ispravka pada provere geometrija pri pronalaženju praznih geometrija | [#38983](https://github.com/qgis/QGIS/issues/38983) | [Izmena 73a4948](https://github.com/qgis/QGIS/commit/73a49489c857ec492f62bb8ef0ec2494d93d368a) | [Izmena 6938593](https://github.com/qgis/QGIS/commit/69385937d842cfa88ff65663591049ca210403b8) |
| \[vreme\] Ispravka pogrešnog trajanja poslednjeg kadra animacije | [#40777](https://github.com/qgis/QGIS/issues/40777) | [Izmena f76747b](https://github.com/qgis/QGIS/commit/f76747b8b1ffd93844767ad9b66e3601b96a98a2) |  |
| Podrazumevani raspon poslednja 24 sata, u koracima od jednog sata, umesto zbunjujućeg raspona nulte dužine | [#40868](https://github.com/qgis/QGIS/issues/40868) | [Izmena 5f5a3a7](https://github.com/qgis/QGIS/commit/5f5a3a7e46fac5a4939d90f2eaf57a8b61008789) |  |
| Ispravka resetovanja vremenskih polja ako prethodno nisu imala vrednost | [#43643](https://github.com/qgis/QGIS/issues/43643) | [Izmena 9de5d25](https://github.com/qgis/QGIS/commit/9de5d2500bd358c1214b17434424d1c301444b03) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| \[obrada\] Ispravka pokretanja modela kroz pregledač i prevlačenjem | [#43698](https://github.com/qgis/QGIS/issues/43698) | [Izmena cbe2678](https://github.com/qgis/QGIS/commit/cbe2678e34767f01dd3d2578261c4e55e40a00ba) | [Izmena 9e0cdcb](https://github.com/qgis/QGIS/commit/9e0cdcba48de04a3fb3a6aa81276e68a0447a6fd) |
| Ispravka QgsDistanceArea.bearing() | neprijavljeno | [Izmena 0b499d3](https://github.com/qgis/QGIS/commit/0b499d3a0058dbb234ce54f6329015818a9ccde7) |  |
| Dodavanje izabranih CRS-ova u nedavne nije ograničeno samo na nekoliko dijaloga | neprijavljeno | [Izmena 870945c](https://github.com/qgis/QGIS/commit/870945c476c1a429eb410af2a793644a7b1db85f) |  |
| \[obrada\] Ispravka vrednosti parametara definisanih podacima pri neposrednom uređivanju objekata | [#43758](https://github.com/qgis/QGIS/issues/43758) | [Izmena 3ae9625](https://github.com/qgis/QGIS/commit/3ae96253de7efc5e8921e776ae91de4b9281d90c) |  |
| \[rasporedi\] Ispravka graničnog pravougaonika oblika koji posle učitavanja iz XML-a ne uključuje širinu poteza | [#43748](https://github.com/qgis/QGIS/issues/43748) | [Izmena fad1800](https://github.com/qgis/QGIS/commit/fad18003b3560e6daa1c47080f5b2fe10ddef9e6) |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG kroz donacije i članarine pokrovitelja](https://www.qgis.org/)

Ovu mogućnost je razvio [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
