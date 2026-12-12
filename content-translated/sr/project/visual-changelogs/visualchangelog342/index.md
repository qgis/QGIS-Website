---
HasBanner: false
draft: false
releaseDate: '2025-02-21'
section: project
sidebar: true
title: Pregled izmena za QGIS 3.42
type: visual-changelog

---
{{<content-start >}}
# Pregled izmena za QGIS 3.42{#changelog342 }
![](images/projects/b5beabaeef257557086b43ccdceffed3c78d8676.png)

Datum izdanja: 2025-02-21

Projekat QGIS sa ponosom objavljuje QGIS 3.42, značajan korak napred u razvoju slobodnih geografskih informacionih sistema otvorenog koda. Ovo izdanje nadograđuje čvrste temelje prethodnih verzija i donosi uzbudljive nove mogućnosti i unapređenja koja pojednostavljuju rad i pomažu korisnicima u prostornim analizama.

Značajno su unapređene mogućnosti koje prevazilaze tradicionalni okvir karte, poput različitih aspekata 3D prikaza, grafikona i profila, uz novi vidžet pregleda virtuelnog oblaka tačaka za lakšu navigaciju složenim skupovima podataka. Veća kontrola dostupna je za kartografiju, uključujući svojstva oznaka zasnovana na CSS-u i proširenja Python API-ja, a unapređeni su i napredni tipovi podataka poput mreža i oblaka tačaka.

U alatke obrade dodat je novi skup alatki za metapodatke, uz razne druge novine i poboljšanja, a nova mogućnost omogućava označavanje piksela rasterskih podataka. Unapređene su i alatke rasporeda, dok QGIS Python konzola dobija novu interaktivnu pomoć neposredno povezanu sa izvorima projektne dokumentacije, radi lakšeg razvoja.

Za brz pregled svih novih mogućnosti pogledajte [video sa najvažnijim novinama na YouTube-u](https://www.youtube.com/watch?v=v6Ejov4u7xk).

[![](https://img.youtube.com/vi/v6Ejov4u7xk/0.jpg)](https://www.youtube.com/watch?v=v6Ejov4u7xk)

QGIS je zajednički poduhvat i želimo da izrazimo veliku zahvalnost programerima, autorima dokumentacije, testerima i mnogim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da bi ova izdanja bila moguća. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili na drugi način doprinesete da QGIS bude još bolji, posetite [QGIS.ORG](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i članovi koji pružaju stalnu finansijsku podršku. Aktuelna lista donatora koji su projektu dali veće ili manje finansijske priloge dostupna je na našoj [listi donatora](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Ako želite da postanete zvanični član koji pruža stalnu podršku, detalje potražite na [stranici za članove koji pružaju podršku](https://qgis.org/en/site/about/sustaining_members.html). Podrškom QGIS-u pomažete finansiranje redovnih sastanaka programera, održavanje projektne infrastrukture i ispravljanje grešaka. Potpuna lista sadašnjih sponzora navedena je ispod — veliko hvala svim sponzorima!

{{<fund type="active" level="flagship" >}}

[Pogledajte sve članove pokrovitelje]({{< ref "/funding/membership/members.md" >}})

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.
## Симбологија
### Mogućnost: Podesivi bafer obuhvata za simbole
U prethodnim verzijama QGIS-a, pod određenim uslovima su se za iscrtavanje razmatrali samo objekti unutar obuhvata prikaza karte.

To je izazivalo probleme sa određenom simbolikom, naročito uz složene generatore geometrije. Objekti nisu bili vidljivi kada bi se iscrtani simbol pojavio u prikazu karte, ali sam izvorni objekat nije bio unutar njega.

Na primer, pri korišćenju tačkastog objekta za generisanje poligonskog bafera, poput `buffer(@geometry, 7)`, bafer se nije iscrtavao ako je tačka bila izvan obuhvata prikaza karte.

Nova opcija podešavanja simbola omogućava proširivanje obuhvata prikaza karte baferom radi uključivanja dodatnih objekata unutar korisnički zadatih granica, uz ravnotežu između performansi i zahteva složene vizuelizacije podataka.

![](images/entries/bf954ba6632135c099f5e5d7f8db594e19dc01a2.png)

Razvoj ove mogućnosti finansirala je Nacionalna geodetska uprava Finske.

Ovu mogućnost je razvio [Juho Ervasti](https://github.com/JuhoErvasti)
## Postavljanje oznaka
### Mogućnost: Označavanje rastera
QGIS sada omogućava označavanje rasterskih piksela vrednošću iz rasterskog kanala. Oznake se registruju u mehanizmu za postavljanje oznaka, pa učestvuju u rešavanju sukoba i izbegavanju preklapanja. Opcije obuhvataju:
- Izbor kanala iz kog se preuzimaju vrednosti
- Korišćenje QgsNumericFormat za prilagođavanje brojčanog formata oznaka
- Korišćenje iscrtavača teksta, pa su podržani baferi teksta, senke i drugo
- Приоритет ознаке
- Vidljivost zavisna od razmere
- Opcionu vidljivost zavisnu od veličine piksela, npr. prikaz samo kada su pikseli veličine &gt; 4 mm
- Kontrolu Z indeksa i režima izbegavanja preklapanja
- Opciju prikaza vrednosti ponovo uzorkovanih preko susednih piksela

![](images/entries/0ac302054a6a0e64bc140f4e7ebd403f0894a634.png)

Razvoj ove mogućnosti finansirao je Canton de Neuchâtel

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Prilagođena tabulatorska rastojanja za oznake
Omogućava zadavanje liste prilagođenih rastojanja tabulatorskih pozicija u oznakama, umesto samo jednog rastojanja. Tako se između preloma mogu koristiti različiti pragovi.

![](images/entries/fb24a7593018d5732f9e3b64a68912e38d431dd3.png)

Razvoj ove mogućnosti finansirao je grad Freiburg im Breisgau

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: CSS svojstvo pozadine u oznakama i iscrtavaču teksta
QGIS sada podržava CSS svojstva background-color i background-image u HTML oznakama.
- Pozadine su podržane za blokovske stavke (npr. `<div>`) i stavke unutar reda (npr. `<span>`)
- Za slike CSS treba zapisati u obliku background-image: url(xx). Podržane su lokalne putanje fajlova, HTTP veze i base64 ugrađeni sadržaj
- Pozadine nisu podržane za zakrivljeni tekst
- HTML pozadine uvek se iscrtavaju iznad pozadinskog oblika oznake, a ispod senki i bafera teksta

Razvoj ove mogućnosti finansirao je grad Freiburg im Breisgau

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: CSS margine za blokovske elemente u HTML oznakama
QGIS sada podržava CSS svojstva margina za blokovske elemente u iscrtavaču teksta. Konkretno:
- Dostupno je samo za blokovske elemente, npr. DIV, P i H1-H6.
- Margine NISU dostupne za span i drugi neblokovski sadržaj, zbog ograničenja Qt-a
- Margine se mogu zadati samo u jedinicama pt
- Margine se mogu zadati pomoću "margin-left: 5pt; margin-right: 10pt" i sličnog ili pomoću "margin: 5pt 0pt 10pt 0pt"
- Negativne margine podržane su SAMO za donju marginu, zbog ograničenja Qt-a

Razvoj ove mogućnosti finansirao je grad Freiburg im Breisgau

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: CSS line-height u HTML oznakama
QGIS sada podržava CSS svojstvo line-height u oznakama formatiranim kao HTML.

Podržava line-height u tipografskim tačkama ili procentima, npr. "line-height: 40pt" ili "line-height: 40%"

Razvoj ove mogućnosti finansirao je grad Freiburg im Breisgau

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Мрежа
### Mogućnost: Podešavanje obuhvata iscrtavanja mreže
Postavke iscrtavača mreže sada uključuju zadavanje minimalne i maksimalne granice iscrtavača preliva boja prema trenutnom obuhvatu prikaza karte. To se može zaključati na određeni prikaz ili menjati prema aktivnom prikazu, uz isto ponašanje kao kod rasterskih slojeva.

![](images/entries/36f92b26c173dbaddf798eb572e795a1759b2b5e)

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Deloneovo poboljšavanje pri uređivanju mreže
Uređivanje mreže sada uključuje novu opciju Deloneovog poboljšavanja. Pri dodavanju temena površini mreže ova mogućnost automatski poboljšava susedne trougaone površine mreže. Algoritam proverava da li ivice susednih površina zadovoljavaju Deloneov uslov i, ako ne zadovoljavaju, automatski ih preokreće radi poboljšanja kvaliteta mreže.

![](images/entries/80bfb4d962708d894f5ae8735a8cf19d5de14dad.gif)

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Kontrole grupa skupova podataka za slojeve mreže
Slojevi mreže sada pružaju prilagodljivije upravljanje grupama skupova podataka. Mogu se dodavati istoimene grupe, mada ne sa istog URI-ja. Da bi se izbegla zabuna, dupliranim imenima automatski se dodaje broj, npr. "Original Name\_1".

Pored toga, korisnici sada mogu uklanjati grupe skupova podataka iz sloja mreže. Mogu se uklanjati samo naknadno dodate grupe, koje nisu povezane sa izvornim fajlom mreže, čime se sprečava slučajno brisanje osnovnih podataka.

![](images/entries/dc92e7714bf34361837b67c23cd3faf1ea5bb797)

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Radnje izbora na mreži
Dodate su dve nove radnje za izbor temena slojeva mreže:
- izbor izdvojenih temena koja nisu deo nijedne površine mreže
- izbor svih temena sloja mreže

Time korisnici dobijaju veću kontrolu nad kriterijumima izbora određenih temena.

![](images/entries/537402aa2d62c6db821d0f6eea457785adfbfc86)

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: Režimi dodeljivanja visine dodatim temenima mreže
Alatka „Digitalizuj element mreže” ima dodatni meni za izbor metode dodeljivanja Z vrednosti novim temenima. Nove opcije obuhvataju:
- Prednost mreži, pa Z vidžetu: interpolira z vrednost iz mreže ako je teme unutar površine mreže, a inače koristi vrednost Z vidžeta
- Prednost mreži, pa terenu: interpolira z vrednost iz mreže ako je teme unutar površine mreže, a inače koristi vrednost terena
- Teren projekta: uvek koristi Z vrednost terena projekta
- Z vidžet: uvek preuzima Z vrednosti iz vidžeta

Panel „Transformiši temena mreže” takođe ima novo dugme za postavljanje Z vrednosti izabranih temena na izvedene vrednosti prema postavkama terena projekta.

![](images/entries/134e4b88cb478ff8c1d72fc1eb35cf873e416ab4.png)

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
## 3D mogućnosti
### Mogućnost: Vidžet za otklanjanje grešaka u 3D prikazima
Novi bočni panel za otklanjanje grešaka u 3D prikazima karte objedinjuje sve odgovarajuće postavke na jednom mestu.

![](images/entries/b676f80f03eeac81a44dd5d95c21a1dd1d968d42)

Ovu mogućnost je razvio [Matej Bagar](https://github.com/Withalion)
## Oblaci tačaka
### Mogućnost: Pregledi virtuelnog oblaka tačaka u 2D
Podrazumevano iscrtavanje VPC-a promenjeno je tako da se prikazuje pregled kada postoji, a inače se pri udaljavanju prikazuju obuhvati. Podešavanje sloja u panelu stilizovanja daje naprednu kontrolu željenog ponašanja, uz lako prebacivanje između prikaza samo obuhvata, samo pregleda ili njihove kombinacije.

![](images/entries/76df45b4beff919f1428f39e13370c5bd48facb1.png)

Razvoj ove mogućnosti finansirao je Klimadatastyrelsen

Ovu mogućnost je razvio [Matej Bagar](https://github.com/Withalion)
## Rasporedi za štampu
### Mogućnost: Dvostruki klik na ručicu oznake rasporeda prilagođava veličinu tekstu
Dvostruki klik na ručicu automatski prilagođava veličinu oznake njenom tekstu, povećavanjem ili smanjivanjem po potrebi. Suprotna strana oznake ostaje na mestu, pa, na primer, dvostruki klik na donju desnu ručicu pomera donji desni ugao oznake.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Radnja pri dvostrukom kliku na stavku rasporeda
QGIS API je proširen događajem dvostrukog klika za elemente rasporeda za štampu, što omogućava uvođenje naprednijih mogućnosti u budućnosti, poput uređivanja stavke dvostrukim klikom.

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Bolje pravljenje stavki čvorova u rasporedu
Pri digitalizaciji oblika alatkama rasporeda ponašanje je izmenjeno da bude bolje usklađeno sa postojećim alatkama za digitalizaciju, omogućavajući uklanjanje pogrešno unetih temena oblika.

![](images/entries/65a754c47bc5d678e9716fc168d3802a96b04a2e.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Primena veličine stranice rasporeda na sve stranice
Panelu svojstava stranice u višestraničnim rasporedima dodato je dugme „Primeni na sve stranice”, koje olakšava menjanje svojstava složenih rasporeda.

![](images/entries/17edee9a6187866ed824fe92134f088e32327056)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Novi parametar kvaliteta za JPG izvoz rasporeda
Opcijama izvoza JPEG/JPG slike u rasporedima za štampu dodat je novi parametar kvaliteta radi veće kontrole nad izvozom.

![](images/entries/ddc1fa979771c938ec22dabcadefda2cd79aa96b)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Digitalizacija
### Mogućnost: Isticanje ravni preseka pri skraćivanju i produžavanju
Stil i ponašanje skraćivanja i produžavanja izmenjeni su radi boljeg usklađivanja sa alatkama napredne digitalizacije, tako da se granice geometrije jasnije prikazuju korisniku.

![](images/entries/afff864bb555fcfba93b700cf4f63c7e2eb65390)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Upravljanje podacima
### Mogućnost: Prijanjanje u georeferenceru
Interfejsu georeferencera dodati su panel napredne digitalizacije i opcije prijanjanja, što pruža veću kontrolu nad referentnim tačkama pri poravnavanju skupova podataka.

![](images/entries/5d2403406b6bf2644f6ba0d60a77364dc80b4c7b.png)

Ovu mogućnost je razvio [Denis Rouzaud](https://github.com/3nids)
### Mogućnost: Poboljšanja STAC-a u upravljaču izvorima podataka
Nadovezujući se na STAC klijent uveden u QGIS 3.40 kao deo [QEP\#300](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/300), QGIS STAC klijent sada podržava i:
- Pretragu STAC kataloga unutar upravljača izvorima podataka
- Napredno filtriranje vraćenih rezultata
- Prikazivanje ili skrivanje otisaka stavki rezultata pretrage u prikazu karte
- Isticanje otiska izabrane stavke

![](images/entries/86d59b6e6bbcafcd505cc6301d26f55b295566db)

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
## Obrasci i vidžeti
### Mogućnost: Dodatne opcije sortiranja u vidžetu veze vrednosti
Vidžet veze vrednosti sada uključuje nekoliko novih opcija sortiranja:
- obrnut redosled
- sortiranje po određenom polju

![](images/entries/ea40b733da3f998b83590ce985986cf8438fe2d7)

Razvoj ove mogućnosti finansirao je Consorzio della Bonifica Renana

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Kopiranje i nalepljivanje podešavanja vidžeta pri dizajniranju obrazaca
Panelu `Available Widgets` u dijalogu svojstava vektorskog sloja dodat je kontekstni meni. On omogućava kopiranje i nalepljivanje podešavanja vidžeta između polja istog sloja, polja različitih slojeva QGIS projekta ili polja slojeva u različitim instancama QGIS-a.

![Kontekstni meni za kopiranje i nalepljivanje](images/entries/copy_paste_widget_configuration)

Razvoj ove mogućnosti finansirao je grad Pully (Švajcarska)

Ovu mogućnost je razvio [Germán Carrillo](https://github.com/gacarrillor)
## Обрада
### Mogućnost: Alatke obrade metapodataka
U alatke obrade dodati su novi izvorni algoritmi za bolji rad sa metapodacima slojeva.
- Kopiraj metapodatke sloja — kopira metapodatke sa ulaznog na ciljni sloj
- Primeni metapodatke sloja — postavlja metapodatke sloja iz QMD fajla
- Izvezi metapodatke sloja — izvozi metapodatke u QMD fajl
- Dodaj metapodatke istorije — dodaje novu stavku istorije postojećim stavkama sloja
- Ažuriraj metapodatke sloja — kopira neprazna polja metapodataka sa ulaznog na ciljni sloj, a ciljna polja koja su prazna u ulazu ostavlja nepromenjena
- Postavi polja metapodataka — postavlja jednostavna polja metapodataka (identifikator, identifikator nadređenog, naslov, tip, kodiranje, jezik, CRS, sažetak, naknade)

![](images/entries/a61da0150028588dafa6e2fb98c0f71d628bdd29.png)

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
### Mogućnost: Sadržaj pri prelasku pokazivača zasnovan na izrazima u dijagramima rasipanja
Nove opcije algoritma obrade za dijagram rasipanja vektorskog sloja omogućavaju opciono dodavanje teksta koji se prikazuje pri prelasku pokazivača, pomoću QGIS izraza.

![](images/entries/43b93ee8f5a7632654207f5d31345ea9a66ec538)

Ovu mogućnost je razvio [Florian Neukirchen](https://github.com/florianneukirchen)
### Mogućnost: Opcija za uključivanje atributa 'layer' i 'path' u alatki za spajanje vektorskih slojeva
Alatki obrade za spajanje vektorskih slojeva dodata je nova opcija u polju za potvrdu. Ona omogućava izbor da li u spojeni sloj treba uključiti atribute layer i path iz pojedinačnih ulaznih vektorskih slojeva. Podrazumevano je uključena radi kompatibilnosti sa ranijim ponašanjem.

Ovu mogućnost je razvio [Nass](https://github.com/lanckmann)
### Mogućnost: Premeštanje provere geometrije u alatke obrade
U skladu sa ciljevima [QEP\#236](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/236), koji nastoji da uskladi i objedini sve metode provere geometrije i topologije, provera geometrije sada je integrisana u QGIS alatke obrade.

Ovi algoritmi dodati su u odgovarajuće kategorije „Proveri geometriju” i „Popravi geometriju”. Svi pružaju dosledan način rada sa jednim ulaznim i dva izlazna sloja.

Za algoritme provere izlazi su:
- sloj istog tipa kao ulazni, koji sadrži samo neispravne geometrije
- tačkasti sloj sa lokacijama grešaka i informacijama, poput identifikatora objekta, dela i broja temena

Za algoritme popravke izlazi su:
- popravljeni sloj istog tipa kao ulazni, sa objektima ispravljenim prema izabranoj metodi
- tačkasti sloj sa lokacijama grešaka i izveštajem o popravci: da li je uspela i porukom o obrađenom objektu

![](images/entries/f1b235d2feb5b4fe396603fc0f0bbc039f9321fd.png)

Razvoj ove mogućnosti finansirali su QGIS (Grant OpenSource 2023) i Oslandia

Ovu mogućnost je razvio [Jacky Volpes](https://github.com/Djedouas)
### Mogućnost: Naslov, naslovi osa i logaritamske ose na grafikonima
Algoritmi crtanja grafikona u odeljku „Grafikoni” alatki obrade prošireni su novim mogućnostima.

Algoritmi za dijagram rasipanja, stubičasti dijagram i dijagram sa kutijama sada omogućavaju opciono zadavanje naslova grafikona i naslova osa. Ako su naslovi osa prazni, podrazumevano se koristi ime polja.

Ako se unese jedan razmak, naslov ose se ne prikazuje, čime se vraća prethodno ponašanje.

Dijagrami rasipanja sada podržavaju i logaritamske razmere na bilo kojoj osi.

![](images/entries/5c84aa9c7e5fc0f4dcf6ba72b6f721a10380777a)

Ovu mogućnost je razvio [Florian Neukirchen](https://github.com/florianneukirchen)
### Mogućnost: Algoritam zonalnog minimuma i maksimuma rastera
Dodat je novi algoritam koji izdvaja tačkaste objekte za najmanje i najveće vrednosti piksela unutar poligonskih zona.

Izlaz sadrži po jednu tačku za najmanju i najveću rastersku vrednost za svaki pojedinačni zonski objekat poligonskog sloja.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Algoritam za izdvajanje piksela sa najmanjom i najvećom vrednošću iz rastera
Dodat je novi algoritam koji izdvaja ekstremne, najmanje i najveće vrednosti iz zadatog kanala ulaznog rasterskog sloja.

Izlaz je vektorski sloj sa tačkastim objektima za izabrane ekstreme, postavljenim u centar odgovarajućeg piksela.

Ako više piksela rastera ima istu najmanju ili najveću vrednost, samo jedan od njih uključuje se u izlaz.

Algoritam koristi iterator rastera radi efikasnog rada sa ogromnim rasterima i ne zahteva čitanje celog rastera u memoriju

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Novi algoritam za generisanje slika visinskog profila
Napravljen je novi algoritam obrade koji omogućava generisanje slika visinskog profila. Može se uspešno koristiti u modelima i omogućava efikasan izvoz visinskih profila za više krivih.

![](images/entries/e1ed046394798d715f1f08a00bc0233668b860b9)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Novi algoritam mreže — površina u poligon
Za skupove podataka mreže dodat je novi algoritam obrade koji izvozi površinu mreže u izlaz tipa MultiPolygon.

![](images/entries/9c057e645861d7ac5f6e83128845095e60c9cf35)

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
## Grafikoni profila
### Mogućnost: Prilagođena tolerancija za vektorske slojeve
Korisnici mogu definisati prilagođenu toleranciju dodavanjem svojstva `custom tolerance` u svojstva visine sloja. Kada je postavljeno, ono zamenjuje globalni parametar tolerancije iz vidžeta visinskog profila.

![](images/entries/235450d3d9a4e73de42c567c3fc7120b31b5185f)

Ovu mogućnost je razvio [Jean Felder](https://github.com/ptitjano)
## Dobavljači podataka
### Mogućnost: Izvršavanje SQL-a iz kontekstnog menija sloja
Korisnici sada mogu izvršavati SQL neposredno nad podržanim slojevima iz stabla sadržaja projekta.

![](images/entries/17dd1deefc986be713c4c6b007ed345dbde449d2)

Ovu mogućnost je razvio [Jürgen Fischer](https://github.com/jef-n)
### Mogućnost: Postgres dobavljač rastera — čuvanje stila rastera u bazi
Ova izmena omogućava čuvanje rasterskih stilova u PostGIS bazi podataka.

Razvoj ove mogućnosti finansirao je Ocean Winds.

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
### Mogućnost: PostgreSQL/PostGIS dobavljač podataka — skrivanje pregleda rastera
Dodaje opciju PostGIS veze da se tabele pregleda rastera ne prikazuju u pregledaču. Lista tabela pregleda rastera dobija se iz PostGIS pogleda raster_overviews.

![](images/entries/401532722-4fab3810-07d9-453e-beb0-9efe1e397bfd)

Razvoj ove mogućnosti finansirao je Ocean Winds.

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
## Додаци
### Višeredni komentari tabela u DB Manager-u
Komentari tabela u DB Manager-u sada su višeredni, zamenom izvornog QLineEdit sa QTextEdit. Ispravljena je i manja greška zbog koje se komentar nije ispravno ažurirao pri drugom otvaranju prozora „Svojstva tabele”.

![](images/entries/395182951-bffa7117-bc19-41a6-952a-adc0ed6187ae)

![](images/entries/395182959-9b082901-56a7-4465-ba46-d1c6c10b896a)

Razvoj ove mogućnosti finansirao je Ocean Winds.

Ovu mogućnost je razvio [Jan Caha](https://github.com/JanCaha)
## Mogućnosti programiranja
### Mogućnost: Pristup klasi QgsGeos iz PyQGIS-a
Mogućnosti specifične za GEOS koje nisu dostupne kroz osnovnu klasu QgsGeometryEngine sada su neposredno dostupne preko nove klase QgsGeos.

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Pristup Z i M vrednostima preko QgsGeometry.as\_numpy()
U prethodnim verzijama QGIS-a metoda `QgsGeometry.as_numpy()` vraćala je koordinate samo sa XY vrednostima.

U ovom izdanju `as_numpy` je izmenjen tako da se koordinate geometrija sa z i/ili m vrednostima vraćaju u odgovarajućem obliku xyz, xym ili xyzm.

Ovu mogućnost je razvio [Till Frankenbach](https://github.com/merydian)
### Mogućnost: Interaktivna pomoć Python konzole
Pritiskom na F1 u Python konzoli QGIS automatski otvara API stranicu koja odgovara:
- izabranom tekstu, ako postoji, ILI
- reči na položaju miša, ako je to uključeno u postavkama navedenim ispod, ILI
- reči na položaju tekstualnog kursora

Dokumentacija se otvara u novom odeljku dokumentacije dodatom panelu alatki za razvoj i otklanjanje grešaka. Tako programeri mogu lako pristupiti API dokumentaciji trenutnih objekata koda neposredno u aplikaciji.

Dodate su i nove QGIS postavke kojima programeri mogu lakše prilagoditi ovo ponašanje svom načinu rada.

![](images/entries/e5590d57719aa11a7cdefd0014fa56ea830c535c.png)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault (Spatialys)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Omogućavanje dodatnih polja u pristupnim podacima veze skladišta u oblaku (ili, šire, GDAL pristupnim podacima) | [#60174](https://github.com/qgis/QGIS/issues/60174) | [GDAL PR 11699](https://github.com/OSGeo/gdal/pull/11699) | Није доступно |
| Dodavanje metode geometryColumnName() za WFS i OAPIF dobavljače | [#60055](https://github.com/qgis/QGIS/issues/60055) | [PR #60191](https://github.com/qgis/QGIS/pull/60191) | Није доступно |
| OAPIF: izraz CQL filtera sloja ne koristi se u zahtevu | [#60092](https://github.com/qgis/QGIS/issues/60092) | Nije greška |  |
| Podrška za izvoz i pretvaranje u .gpkg.zip fajlove | [#59959](https://github.com/qgis/QGIS/issues/59959) | [PR #60202](https://github.com/qgis/QGIS/pull/60202) | Није доступно |
| WMS-T sa vremenskom vrednošću YYYY | [#60264](https://github.com/qgis/QGIS/issues/60264) | [PR #60290](https://github.com/qgis/QGIS/pull/60290) | [PR #60307](https://github.com/qgis/QGIS/pull/60307) |
| GDAL odsecanje rastera slojem maske ne uspeva kada je zadat GeoPackage sloj sa dijakritičkim znacima u imenu | [#59573](https://github.com/qgis/QGIS/issues/59573) | Površno istraživanje |  |
| XML veb veza neispravan je zbog nedostajućeg prefiksa prostora imena | [#60242](https://github.com/qgis/QGIS/issues/60242) | [PR #60293](https://github.com/qgis/QGIS/pull/60293) | [PR #60353](https://github.com/qgis/QGIS/pull/60353) |
| „Nepodržan izvor podataka” pri dodavanju GDAL AWS S3 rasterskih slojeva sa opcijama pristupnih podataka | [#60288](https://github.com/qgis/QGIS/issues/60288) | [GDAL Commit 4d2e65347ee0207328b14753ee2ea5628ced7d17](https://github.com/OSGeo/gdal/commit/4d2e65347ee0207328b14753ee2ea5628ced7d17) | Није доступно |
| Pravljenje shapefile sloja: omogućavanje Bool polja | [#60324](https://github.com/qgis/QGIS/issues/60324) | [PR #60327](https://github.com/qgis/QGIS/pull/60327) | [PR #60332](https://github.com/qgis/QGIS/pull/60332) |
| [Sređivanje] Ograničavanje broja fiksno zadatih tekstova za tip sloja korišćenjem QgsMapLayerFactory::typeToString() | Без | [PR #60360](https://github.com/qgis/QGIS/pull/60360) | Није доступно |
| Dodavanje rasterskog sloja: ne uključivati pristupne podatke u ime sloja | [#60292](https://github.com/qgis/QGIS/issues/60292) | [PR #60380](https://github.com/qgis/QGIS/pull/60380) | [PR #60387](https://github.com/qgis/QGIS/pull/60387) |
| QgsMapLayer::publicSource(): skrivanje ili uklanjanje GDAL pristupnih podataka | [#60292](https://github.com/qgis/QGIS/issues/60292) | [PR #60384](https://github.com/qgis/QGIS/pull/60384) | [PR #60400](https://github.com/qgis/QGIS/pull/60400) |
| QgsLayoutExporter: izbegavanje ispisivanja GDAL poruke o grešci "ERROR 6: The PNG driver does not support update access to existing datasets." | [PR #60208](https://github.com/qgis/QGIS/pull/60208) | [GDAL PR 11708](https://github.com/OSGeo/gdal/pull/11708) | Није доступно |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti (QCooperative)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Tačka-zarez posle prilagođenog SQL upita dovodi do toga da QGIS napravi neispravan sloj | [#56993](https://github.com/qgis/QGIS/issues/56993) | [PR #60209](https://github.com/qgis/QGIS/pull/60209) | [PR #60230](https://github.com/qgis/QGIS/pull/60230) |
| QGIS Server ne uvažava transformaciju geodetskog datuma | [#60216](https://github.com/qgis/QGIS/issues/60216) | [PR #60239](https://github.com/qgis/QGIS/pull/60239) | [PR #60302](https://github.com/qgis/QGIS/pull/60302) |
| [OGR] Ispravka transakcionog uređivanja za GPKG/SQLite | [PR #60198](https://github.com/qgis/QGIS/pull/60198) | [PR #60198](https://github.com/qgis/QGIS/pull/60198) | Не |
| QGIS Server: podrazumevana tolerancija GetFeatureInfo može biti premala za linijske i tačkaste objekte | [#59818](https://github.com/qgis/QGIS/issues/59818) | [PR #60243](https://github.com/qgis/QGIS/pull/60243) | [PR #60259](https://github.com/qgis/QGIS/pull/60259) |
| Nedostaje operacija ažuriranja za WFS slojeve bez geometrije | [#60185](https://github.com/qgis/QGIS/issues/60185) | [PR #60266](https://github.com/qgis/QGIS/pull/60266) | [PR #60271](https://github.com/qgis/QGIS/pull/60271) |
| QGIS Server OGC: zanemarivanje opcije „Koristi postavke obrasca atributa u odgovoru GetFeatureInfo” u GML izlazu | [#59355](https://github.com/qgis/QGIS/issues/59355) | [PR #60281](https://github.com/qgis/QGIS/pull/60281) | Не |
| Prvo polje tabele atributa prazni se pri izboru kada je tip vidžeta postavljen na datum/vreme | [#60223](https://github.com/qgis/QGIS/issues/60223) | Nije moguće reprodukovati | Не |
| Upravljač izvorima podataka pri pokretanju povezuje se sa svim PostgreSQL vezama | [#60018](https://github.com/qgis/QGIS/issues/60018) | [PR #60319](https://github.com/qgis/QGIS/pull/60319) | [PR #60326](https://github.com/qgis/QGIS/pull/60326) |
| Virtuelni sloj sa JOIN nad PostGIS slojevima više ne radi | [#60104](https://github.com/qgis/QGIS/issues/60104) | Nije moguće reprodukovati | Не |
| Uključivanje OpenCL ubrzanja izaziva nepredvidivo ponašanje rasterskih operacija | [#60077](https://github.com/qgis/QGIS/issues/60077) | [PR #60339](https://github.com/qgis/QGIS/pull/60339) | [PR #60347](https://github.com/qgis/QGIS/pull/60347) |
| QGIS Server OGC: prikazno ime nije dostupno u JSON/GML odgovoru GetFeatureInfo | [#59353](https://github.com/qgis/QGIS/issues/59353) | [PR #60343](https://github.com/qgis/QGIS/pull/60343) | Не |
| Izvorna geometrija MultiPolygon čita se kao Polygon u MapInfo TAB formatu | [#60396](https://github.com/qgis/QGIS/issues/60396) | [PR #60410](https://github.com/qgis/QGIS/pull/60410) | Не |
| Provera geometrije prihvata neispravan poligon | [#60464](https://github.com/qgis/QGIS/issues/60464) | Nije moguće reprodukovati | Не |
| Oznake sa decimalnim vrednostima ne koriste lokalne postavke kada se decimala koristi u tekstualnom izrazu | [#60440](https://github.com/qgis/QGIS/issues/60440) | Nije sigurno da je greška, otvoreno za diskusiju [PR #60479](https://github.com/qgis/QGIS/pull/60479) | Не |
| Nove veze sa OGC servisima zastaju u profilima sa PostGIS vezama | [#60335](https://github.com/qgis/QGIS/issues/60335) | [PR #60495](https://github.com/qgis/QGIS/pull/60495) | Treba uraditi |
| [Regresija] Zahtevi OGC-Features API-ja ne šalju zaglavlje Authorization u verziji 3.40.3 | [#60473](https://github.com/qgis/QGIS/issues/60473) | [PR #60511](https://github.com/qgis/QGIS/pull/60511) | Treba uraditi |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Julien Cabieces (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Qt6: skripta migracije nameće Qt module koje qgis.PyQt ne obuhvata | [#59351](https://github.com/qgis/QGIS/issues/59351) | [PR #60280](https://github.com/qgis/QGIS/pull/60280) | [PR #60298](https://github.com/qgis/QGIS/pull/60298) |
| Nije moguće napraviti ZIP ili izvoz u PDF/sliku | [#59911](https://github.com/qgis/QGIS/issues/59911) | Nije greška | Није доступно |
| QgisVectorLayerEditUtils addTopologicalPoints izaziva preklapanja | [#58350](https://github.com/qgis/QGIS/issues/58350) | Nije greška | Није доступно |
| QGIS nikada ne treba da proverava PostGIS/WMS/WFS i slične veze ako to nije izričito zatraženo | [#58303](https://github.com/qgis/QGIS/issues/58303) | Nije moguće reprodukovati | Није доступно |
| Maskiranje oznaka ne radi sa označavanjem zasnovanim na pravilima | [#46402](https://github.com/qgis/QGIS/issues/46402) | [PR #60325](https://github.com/qgis/QGIS/pull/60325) | [PR #60458](https://github.com/qgis/QGIS/pull/60458) |
| [Clang] Uklanjanje pojedinih upozorenja o zastarelosti | Neprijavljeno | [PR #60428](https://github.com/qgis/QGIS/pull/60428) | Није доступно |
| Maska oznake u GeoPackage-u | [#59245](https://github.com/qgis/QGIS/issues/59245) | Nije moguće reprodukovati | Није доступно |
| Dodatak QMS ruši se na grani master | [#60286](https://github.com/qgis/QGIS/issues/60286) | [PR #60363](https://github.com/qgis/QGIS/pull/60363) | Није доступно |
| Zastarela Sip anotacija izaziva pad QGIS-a | Neprijavljen problem u SIP-u | [SIP PR #67](https://github.com/Python-SIP/sip/pull/67) | Није доступно |
| Maskiranje oznaka ne radi sa označavanjem zasnovanim na pravilima | [#46402](https://github.com/qgis/QGIS/issues/46402) | [PR #60490](https://github.com/qgis/QGIS/pull/60490) | [PR #60509](https://github.com/qgis/QGIS/pull/60509) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Mogućnost: Ispravke grešaka koje je uradio Jacky Volpes (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Sortiranje simbolike zasnovane na pravilima sa svim poljima u legendi kada su uključene samo povezane karte | [#60383](https://github.com/qgis/QGIS/issues/60383) | [PR #60536](https://github.com/qgis/QGIS/pull/60536) |  |
| Ispravka pogrešnih rezultata preklapanja sa objektima QgsRange i izvedenim tipovima (celobrojni opseg, opseg datuma...) | neprijavljeno | [PR #60139](https://github.com/qgis/QGIS/pull/60139) | [PR #60532](https://github.com/qgis/QGIS/pull/60532) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jacky Volpes (Oslandia)](https://oslandia.com/en/)
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson (North Road)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Ispravka curenja memorije u kodu učitavanja definicije sloja | neprijavljeno | [PR #60650](https://github.com/qgis/QGIS/pull/60650) | Na čekanju |
| Ispravka zanemarenih zamena definisanih podacima u formatu teksta legende | [#60628](https://github.com/qgis/QGIS/issues/60628) | [PR #60632](https://github.com/qgis/QGIS/pull/60632) | Na čekanju |
| Ispravka normalizacione konstante u jezgru četvrtog stepena | [#60616](https://github.com/qgis/QGIS/issues/60616) | [PR #60631](https://github.com/qgis/QGIS/pull/60631) | [PR #60633](https://github.com/qgis/QGIS/pull/60633) |
| Ispravka pogrešnog kompajliranja izraza "field IN (...) or field NOT IN (...)" | neprijavljeno | [PR #60630](https://github.com/qgis/QGIS/pull/60630) | Није доступно |
| Brojne ispravke curenja memorije | neprijavljeno | [PR #60629](https://github.com/qgis/QGIS/pull/60629) | [PR #60651](https://github.com/qgis/QGIS/pull/60651) |
| [stac] Prenošenje dodatnih API delova na unique_ptr | neprijavljeno | [PR #60627](https://github.com/qgis/QGIS/pull/60627) | Није доступно |
| Ispravka sporog rada markera rasterske slike | [#51273](https://github.com/qgis/QGIS/issues/51273) | [PR #60604](https://github.com/qgis/QGIS/pull/60604) | previše rizično |
| Ispravka zastoja kada projekat sa mnogo slojeva ima spojeve na iste slojeve | [#55026](https://github.com/qgis/QGIS/issues/55026) | [PR #60577](https://github.com/qgis/QGIS/pull/60577) | Na čekanju |
| Ispravka usporavanja aplikacije kada je u panelu mrežnog/baznog dnevnika vidljivo mnogo upita | neprijavljeno | [PR #60576](https://github.com/qgis/QGIS/pull/60576) | [PR #60583](https://github.com/qgis/QGIS/pull/60583) |
| Ispravka redosleda iscrtavanja slojeva simbola za podsimbol ispunjenog markera, ispunjene linije i strelice | neprijavljeno | [PR #60575](https://github.com/qgis/QGIS/pull/60575) | [PR #60613](https://github.com/qgis/QGIS/pull/60613) |
| Oblik markera romboidne zvezde nije zatvoren | neprijavljeno | [PR #60574](https://github.com/qgis/QGIS/pull/60574) | [PR #60579](https://github.com/qgis/QGIS/pull/60579) |
| Ispravka artefakata pri iscrtavanju simbola ispunjene linije | [#59689](https://github.com/qgis/QGIS/issues/59689) | [PR #60554](https://github.com/qgis/QGIS/pull/60554) | [PR #60578](https://github.com/qgis/QGIS/pull/60578) |
| Ispravka omotača pretraživačkog vidžeta polja za potvrdu za logičke tipove polja | [#60152](https://github.com/qgis/QGIS/issues/60152) | [PR #60552](https://github.com/qgis/QGIS/pull/60552) | [PR #60558](https://github.com/qgis/QGIS/pull/60558) |
| [Obrada] Koristi vrednost panela uređivača matrice ako je otvoren | [#60442](https://github.com/qgis/QGIS/issues/60442) | [PR #60551](https://github.com/qgis/QGIS/pull/60551) | [PR #60556](https://github.com/qgis/QGIS/pull/60556) |
| [Obrada] Ispravka izuzetka kada algoritam nema izlazne slojeve | neprijavljeno | [PR #60550](https://github.com/qgis/QGIS/pull/60550) | [PR #60560](https://github.com/qgis/QGIS/pull/60560) |
| Ispravka prikaza koordinata na statusnoj traci kada projekat nema CRS | [#56954](https://github.com/qgis/QGIS/issues/56954) | [PR #60549](https://github.com/qgis/QGIS/pull/60549) | [PR #60561](https://github.com/qgis/QGIS/pull/60561) |
| Ispravke za slojeve sa složenim CRS-om | [#55173](https://github.com/qgis/QGIS/issues/55173) | [PR #60548](https://github.com/qgis/QGIS/pull/60548) | [PR #60557](https://github.com/qgis/QGIS/pull/60557) |
| [oracle] Ispravka dodavanja objekata sa null atributima | neprijavljeno | [PR #60540](https://github.com/qgis/QGIS/pull/60540) | [PR #60566](https://github.com/qgis/QGIS/pull/60566) |
| [ams] Ispravka pada kada identifikatori slojeva nisu uzastopni | [#60483](https://github.com/qgis/QGIS/issues/60483) | [PR #60520](https://github.com/qgis/QGIS/pull/60520) | [PR #60538](https://github.com/qgis/QGIS/pull/60538) |
| Ispravka nalepljivanja nesačuvanih izmena kao privremenih radnih slojeva | [#38913](https://github.com/qgis/QGIS/issues/38913) | [PR #60474](https://github.com/qgis/QGIS/pull/60474) | previše rizično |
| Opisnije greške pri raščlanjivanju izraza kada funkcija nije pronađena | neprijavljeno | [PR #60472](https://github.com/qgis/QGIS/pull/60472) | [PR #60475](https://github.com/qgis/QGIS/pull/60475) |
| Ispravka efekata crtanja koji ponekad dovode do nazubljenog iscrtavanja | neprijavljeno | [PR #60453](https://github.com/qgis/QGIS/pull/60453) | [PR #60468](https://github.com/qgis/QGIS/pull/60468) |
| Dodatne ispravke korišćenja neposredno ugrađenih podataka za SVG sadržaj | [#60427](https://github.com/qgis/QGIS/issues/60427) | [PR #60448](https://github.com/qgis/QGIS/pull/60448) | [PR #60452](https://github.com/qgis/QGIS/pull/60452) |
| Ispravka mogućih padova kada se obriše ciljna grupa za umetanje u stablo slojeva | neprijavljeno | [PR #60446](https://github.com/qgis/QGIS/pull/60446) | [PR #60449](https://github.com/qgis/QGIS/pull/60449) |
| Pri prebacivanju pravougaone tekstualne anotacije u režim fiksne veličine koristiti trenutnu veličinu | [#59189](https://github.com/qgis/QGIS/issues/59189) | [PR #60424](https://github.com/qgis/QGIS/pull/60424) | [PR #60451](https://github.com/qgis/QGIS/pull/60451) |
| Ispravka pada iscrtavača teksta pri prelamanju jedne reči u malom pravougaoniku | [#60256](https://github.com/qgis/QGIS/issues/60256) | [PR #60423](https://github.com/qgis/QGIS/pull/60423) | [PR #60450](https://github.com/qgis/QGIS/pull/60450) |
| [sensorthings] Ponuda MultiDatastreams kao važećih ciljeva proširivanja | [#59531](https://github.com/qgis/QGIS/issues/59531) | [PR #60420](https://github.com/qgis/QGIS/pull/60420) | [PR #60426](https://github.com/qgis/QGIS/pull/60426) |
| [sensorthings] Ispravka dobavljača koji ne radi sa metodom podešavanja oauth2 | [#60407](https://github.com/qgis/QGIS/issues/60407) | [PR #60419](https://github.com/qgis/QGIS/pull/60419) | [PR #60425](https://github.com/qgis/QGIS/pull/60425) |
| [sensorthings] Dozvoliti uklanjanje proširenja samo sa kraja tabele | [#59532](https://github.com/qgis/QGIS/issues/59532) | [PR #60403](https://github.com/qgis/QGIS/pull/60403) | [PR #60405](https://github.com/qgis/QGIS/pull/60405) |
| [sensorthings] Uklanjanje opcije osnovne autentifikacije | [#59721](https://github.com/qgis/QGIS/issues/59721) | [PR #60376](https://github.com/qgis/QGIS/pull/60376) | [PR #60421](https://github.com/qgis/QGIS/pull/60421) |
| [sensorthings] Ponuda geometrije za Datastream entitete | [#59525](https://github.com/qgis/QGIS/issues/59525) | [PR #60375](https://github.com/qgis/QGIS/pull/60375) | previše rizično |
| [sensorthings] Skrivanje pomoćnih polja intervala u uređivaču filtera | [#59528](https://github.com/qgis/QGIS/issues/59528) | [PR #60374](https://github.com/qgis/QGIS/pull/60374) | [PR #60457](https://github.com/qgis/QGIS/pull/60457) |
| [sensorthings] Izbor tipova geometrije koji nisu poligoni za multidatastreams | [#59719](https://github.com/qgis/QGIS/issues/59719) | [PR #60373](https://github.com/qgis/QGIS/pull/60373) | previše rizično |
| [sensorthings] Ne dozvoljavati proširivanje nazad na osnovni tip entiteta | [#59722](https://github.com/qgis/QGIS/issues/59722) | [PR #60372](https://github.com/qgis/QGIS/pull/60372) | [PR #60398](https://github.com/qgis/QGIS/pull/60398) |
| Ažuriranje slojeva prikaza karte kada sloj pređe iz neprostornog u prostorni | [#59723](https://github.com/qgis/QGIS/issues/59723) | [PR #60371](https://github.com/qgis/QGIS/pull/60371) | previše rizično |
| Obezbeđivanje determinističkih rešenja postavljanja oznaka | neprijavljeno | [PR #60369](https://github.com/qgis/QGIS/pull/60369) | [PR #60388](https://github.com/qgis/QGIS/pull/60388) |
| Uklanjanje suvišnog postavljanja opsega sloja za vektore | [#60112](https://github.com/qgis/QGIS/issues/60112) | [PR #60367](https://github.com/qgis/QGIS/pull/60367) | previše rizično |
| Korišćenje dugmeta fonta u vidžetima anotacija umesto celog vidžeta tekstualnog formata | neprijavljeno | [PR #60354](https://github.com/qgis/QGIS/pull/60354) | [PR #60368](https://github.com/qgis/QGIS/pull/60368) |
| Ispravka pogrešno prikazanog HTML-a anotacije pri prelasku između anotacija | neprijavljeno | [PR #60333](https://github.com/qgis/QGIS/pull/60333) | [PR #60365](https://github.com/qgis/QGIS/pull/60365) |
| Prepuštanje transformacije graničnog pravougaonika biblioteci PROJ | [#59821](https://github.com/qgis/QGIS/issues/59821) | [PR #60331](https://github.com/qgis/QGIS/pull/60331) | [PR #60439](https://github.com/qgis/QGIS/pull/60439) |
| Ispravka logike ažuriranja napretka u zadatku PDAL indeksiranja | neprijavljeno | [PR #60312](https://github.com/qgis/QGIS/pull/60312) | [PR #60315](https://github.com/qgis/QGIS/pull/60315) |
| Ispravka obrade više uzastopnih tabulatora pri iscrtavanju HTML teksta | [#60098](https://github.com/qgis/QGIS/issues/60098) | [PR #60299](https://github.com/qgis/QGIS/pull/60299) | [PR #60422](https://github.com/qgis/QGIS/pull/60422) |
| Izričito blokiranje initQgis i exitQgis iz same aplikacije | [#60025](https://github.com/qgis/QGIS/issues/60025) | [PR #60297](https://github.com/qgis/QGIS/pull/60297) | previše rizično |
| Ispravka mogućeg, malo verovatnog pada u algoritmu konkavnog omotača | [#59778](https://github.com/qgis/QGIS/issues/59778) | [PR #60296](https://github.com/qgis/QGIS/pull/60296) |  |
| Hvatanje grešaka transformacije u QgsWFSProvider::getCapabilities | [#60622](https://github.com/qgis/QGIS/issues/60622) | [PR #60653](https://github.com/qgis/QGIS/pull/60653) | Na čekanju |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Ispravke grešaka koje je uradio Alexander Bruy (QCooperative)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Neupotrebljivi rezultati zonalnog histograma ako ulazni raster ima mnogo decimalnih mesta | [#30822](https://github.com/qgis/QGIS/issues/30822) | [PR#60212](https://github.com/qgis/QGIS/pull/60212) | [PR#60234](https://github.com/qgis/QGIS/pull/60234) |
| PyQGIS / Obrada: QgsProcessingParameterMapLayer ne uvažava QgsProcessing.TypeVector | [#56344](https://github.com/qgis/QGIS/issues/56344) | [PR#60213](https://github.com/qgis/QGIS/pull/60213) | [PR#60305](https://github.com/qgis/QGIS/pull/60305) |
| „Ime sloja” je zapravo naslov sloja | [#28857](https://github.com/qgis/QGIS/issues/28857) | [PR#60215](https://github.com/qgis/QGIS/pull/60215) | не |
| WMS slojevi dodati iz panela pregledača zanemaruju postavke formata slike i koriste PNG | [#57666](https://github.com/qgis/QGIS/issues/57666) | [PR#60221](https://github.com/qgis/QGIS/pull/60221) | [PR#60309](https://github.com/qgis/QGIS/pull/60309) |
| Izgleda da postoji problem sa načinom rada algoritma spajanja oblaka tačaka u dizajneru modela | [#57550](https://github.com/qgis/QGIS/issues/57550) | [PR#60236](https://github.com/qgis/QGIS/pull/60236) | [PR#60304](https://github.com/qgis/QGIS/pull/60304) |
| TypeError: nepodržani tipovi operanada za +: 'Modifier' i 'Key' | [#60063](https://github.com/qgis/QGIS/issues/60063) | [PR#60289](https://github.com/qgis/QGIS/pull/60289) | [PR#60294](https://github.com/qgis/QGIS/pull/60294) |
| Algoritmi „TIN interpolacija” i „IDW interpolacija” uvek daju ASCII grid (AAIGrid) raster, bez obzira na ekstenziju izlaznog fajla | [#56653](https://github.com/qgis/QGIS/issues/56653) | [PR#60320](https://github.com/qgis/QGIS/pull/60320) | [PR#60351](https://github.com/qgis/QGIS/pull/60351) |
| Pri uređivanju veze Scene umesto toga se pravi nova veza Scene | [#57570](https://github.com/qgis/QGIS/issues/57570) | [PR#60321](https://github.com/qgis/QGIS/pull/60321) | [PR#60329](https://github.com/qgis/QGIS/pull/60329) |
| Problemi izvršavanja SQL-a u SpatiaLite-u | [#53904](https://github.com/qgis/QGIS/issues/53904) | [PR#60337](https://github.com/qgis/QGIS/pull/60337) | [PR#60348](https://github.com/qgis/QGIS/pull/60348) |
| Izabrana podstavka spoja ne uzima se u obzir pri uređivanju | [#29709](https://github.com/qgis/QGIS/issues/29709) | [PR#60338](https://github.com/qgis/QGIS/pull/60338) | [PR#60356](https://github.com/qgis/QGIS/pull/60356) |
| Alatka obrade za izvoz informacija o slojevima predlaže nepodržani sloj anotacija kao ulaz | [#49010](https://github.com/qgis/QGIS/issues/49010) | [PR#60341](https://github.com/qgis/QGIS/pull/60341) | [PR#60460](https://github.com/qgis/QGIS/pull/60460) |
| Dodavanje opcije zapisivanja BIGTIFF u georeferencer | [#47362](https://github.com/qgis/QGIS/issues/47362) | [PR#60344](https://github.com/qgis/QGIS/pull/60344) | не |
| Postavke ponovnog uzorkovanja rastera ne primenjuju se pri uvozu stila | [#56771](https://github.com/qgis/QGIS/issues/56771) | [PR#60358](https://github.com/qgis/QGIS/pull/60358) | [PR#60377](https://github.com/qgis/QGIS/pull/60377) |
| Vraćanje na stil razmernika sa poljima nakon prelaska na šuplji stil ne vraća četkicu ispune | [#37413](https://github.com/qgis/QGIS/issues/37413) | [PR#60430](https://github.com/qgis/QGIS/pull/60430) | [PR#60471](https://github.com/qgis/QGIS/pull/60471) |
| Neuspešno zapisivanje vektorskog fajla: putanja odgovarajućeg vektorskog fajla nije prikazana | [#49567](https://github.com/qgis/QGIS/issues/49567) | [PR#60433](https://github.com/qgis/QGIS/pull/60433) | [PR#60444](https://github.com/qgis/QGIS/pull/60444) |
| WFS zahtev GetFeature ne koristi CRS projekta iako ga WFS nudi | [#44325](https://github.com/qgis/QGIS/issues/44325) | [PR#60476](https://github.com/qgis/QGIS/pull/60476) | [PR#60505](https://github.com/qgis/QGIS/pull/60505) |
| Ispravka nedostajućeg uvoza i pogrešnog poziva getThemeIcon() | neprijavljeno | [PR#60480](https://github.com/qgis/QGIS/pull/60480) | [PR#60484](https://github.com/qgis/QGIS/pull/60484) |
| Promenljiva "CRS" ne radi u kalkulatoru izraza obrade pri zadavanju izlaznog imena u grupnom režimu | [#58313](https://github.com/qgis/QGIS/issues/58313) | [PR#60485](https://github.com/qgis/QGIS/pull/60485) | не |
| [WMS] Nije moguće „Zanemariti prijavljene obuhvate slojeva” | [#60496](https://github.com/qgis/QGIS/issues/60496) | [PR#60513](https://github.com/qgis/QGIS/pull/60513) | [PR#60529](https://github.com/qgis/QGIS/pull/60529) |
| Alternativni naziv polja ne izvozi se algoritmom za izvoz u tabelarni dokument kada se koristi vidžet veze vrednosti | [#59403](https://github.com/qgis/QGIS/issues/59403) | [PR#60542](https://github.com/qgis/QGIS/pull/60542) | [PR#60544](https://github.com/qgis/QGIS/pull/60544) |
| Veličina slike pri pravljenju „Konstantnog rastera” razlikuje se od algoritma „Rasterizuj” | [#43547](https://github.com/qgis/QGIS/issues/43547) | [PR#60587](https://github.com/qgis/QGIS/pull/60587) | [PR#60608](https://github.com/qgis/QGIS/pull/60608) |
| [pregledač] „uređivanje” više veza odjednom? | [#31928](https://github.com/qgis/QGIS/issues/31928) | [PR#60639](https://github.com/qgis/QGIS/pull/60639) | [PR#60648](https://github.com/qgis/QGIS/pull/60648) |
| Uklanjanje SVIH referenci na dodatak | [#56808](https://github.com/qgis/QGIS/issues/56808) | Nije greška |  |
| native:savefeatures ne omogućava zadavanje izlaznog sloja | [#56517](https://github.com/qgis/QGIS/issues/56517) | Nije moguće reprodukovati |  |
| Rasterski kalkulator obrade ne radi u grafičkom modelaru | [#37831](https://github.com/qgis/QGIS/issues/37831) | Nije moguće ponoviti problem, ispravljeno u izvornom algoritmu |  |
| [Obrada] Rasterski kalkulator u ugrađenom modelu ne može da upućuje na ulaz ugrađenog modela | [#42825](https://github.com/qgis/QGIS/issues/42825) | Nije moguće ponoviti problem, ispravljeno u izvornom algoritmu |  |
| Rasterski kalkulator u grafičkom modelaru obrće definicije slojeva pri svakom otvaranju programa | [#33338](https://github.com/qgis/QGIS/issues/33338) | Nije moguće ponoviti problem, ispravljeno u izvornom algoritmu |  |
| Modelar i rasterski kalkulator ne uspevaju da izvrše izračunavanje | [#32753](https://github.com/qgis/QGIS/issues/32753) | Nije moguće ponoviti problem, ispravljeno u izvornom algoritmu |  |
| Senčenje reljefa ne pravi se pri korišćenju „Sačuvaj fajl kao” | [#57247](https://github.com/qgis/QGIS/issues/57247) | Nije greška |  |
| Prilagođavanje: alatke izabrane hvatačem vidžeta ostaju izabrane čak i kada se dijalog otkaže | [#23199](https://github.com/qgis/QGIS/issues/23199) | [PR#60643](https://github.com/qgis/QGIS/pull/60643) | [PR#60678](https://github.com/qgis/QGIS/pull/60678) |
| Isključivanje podrazumevanih radnji za neprostorne tabele | [#57916](https://github.com/qgis/QGIS/issues/57916) | [PR#60657](https://github.com/qgis/QGIS/pull/60657) | [PR#60670](https://github.com/qgis/QGIS/pull/60670) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Mathieu Pellerin (OPENGIS)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Regresija naknadne obrade algoritma zbog koje se projektu dodaje samo jedan izlaz | Neprijavljeno | [PR #60624](https://github.com/qgis/QGIS/pull/60624) | [PR #60626](https://github.com/qgis/QGIS/pull/60626) |
| Vrednost `$id` u izrazu može se preliti zbog pogrešnog pretvaranja u int | Neprijavljeno | [PR #60521](https://github.com/qgis/QGIS/pull/60521) | - |
| Dijalog izbora simbola ne prosleđuje svoj kontekst svom vidžetu | [#58985](https://github.com/qgis/QGIS/issues/58985) | [PR #60482](https://github.com/qgis/QGIS/pull/60482) | [PR #60667](https://github.com/qgis/QGIS/pull/60667) |
| Nedostaje promenljiva `cluster_size` u dijalogu uređivača izraza za simbol grupe | [#58985](https://github.com/qgis/QGIS/issues/58985) | [#58985](https://github.com/qgis/QGIS/issues/58985) | [Commit 068e27c](https://github.com/qgis/QGIS/commit/068e27c0d30babc6582e2db511cd848ec6f0095c) |
| Jedinice fiksne veličine anotacije nisu ispravno postavljene u interfejsu | [#59188](https://github.com/qgis/QGIS/issues/59188) | [PR #60392](https://github.com/qgis/QGIS/pull/60392) | [PR #60397](https://github.com/qgis/QGIS/pull/60397) |
| MBTiles ne učitava nivoe zumiranja veće od 14 | [#59309](https://github.com/qgis/QGIS/issues/59309) | [PR #60391](https://github.com/qgis/QGIS/pull/60391) | [PR #60395](https://github.com/qgis/QGIS/pull/60395) |
| Usidreni georeferencer ne otvara se ponovo nakon zatvaranja | [#60382](https://github.com/qgis/QGIS/issues/60382) | [PR #60390](https://github.com/qgis/QGIS/pull/60390) | [PR #60401](https://github.com/qgis/QGIS/pull/60401) |
| Nije moguće menjati redosled poddijagrama u dijalogu složenih dijagrama | [#59505](https://github.com/qgis/QGIS/issues/59505) | [PR #60278](https://github.com/qgis/QGIS/pull/60278) | [PR #60519](https://github.com/qgis/QGIS/pull/60519) |
| Nije moguće sačuvati posle greške provere geometrije | [#59688](https://github.com/qgis/QGIS/issues/59688) | [PR #60263](https://github.com/qgis/QGIS/pull/60263) | [PR #60303](https://github.com/qgis/QGIS/pull/60303) |
| Jedva vidljiva ikona u Python uređivaču u sivoj temi | [#59772](https://github.com/qgis/QGIS/issues/59772) | [PR #60261](https://github.com/qgis/QGIS/pull/60261) | [PR #60352](https://github.com/qgis/QGIS/pull/60352) |
| Prozor Pomoć->O programu prikazuje neažuriranu listu aktivnih Python dodataka nakon uključivanja, isključivanja, instaliranja ili uklanjanja dodataka | [#59779](https://github.com/qgis/QGIS/issues/59779) | [PR #60257](https://github.com/qgis/QGIS/pull/60257) | [PR #60270](https://github.com/qgis/QGIS/pull/60270) |
| QGIS obrada preusmeravanja mrežnih zahteva ne radi pod Qt6 | [#60235](https://github.com/qgis/QGIS/issues/60235) | [PR #60238](https://github.com/qgis/QGIS/pull/60238) | [PR #60269](https://github.com/qgis/QGIS/pull/60269) |
| Gubitak podataka novih redova ako se kolona doda posle reda u tabeli atributa | [#59783](https://github.com/qgis/QGIS/issues/59783) | [PR #60226](https://github.com/qgis/QGIS/pull/60226) | [PR #60310](https://github.com/qgis/QGIS/pull/60310) |
| Tekst anotacija koje nisu formatirane kao HTML briše se pri svakoj promeni postavke | [#59804](https://github.com/qgis/QGIS/issues/59804) | [PR #60222](https://github.com/qgis/QGIS/pull/60222) | [PR #60334](https://github.com/qgis/QGIS/pull/60334) |
| `outputCrs` je nepoznat imenovani argument u QgsRasterCalculator | [#59890](https://github.com/qgis/QGIS/issues/59890) | [PR #60218](https://github.com/qgis/QGIS/pull/60218) | - |
| Neispravan CRS posle zapisivanja u QgsRasterCalculator | [#59898](https://github.com/qgis/QGIS/issues/59898) | [PR #60214](https://github.com/qgis/QGIS/pull/60214) | [PR #60253](https://github.com/qgis/QGIS/pull/60253) |
| Izraz definisan podacima za „tabulatorsko rastojanje” oznaka izgleda ne radi | [#60004](https://github.com/qgis/QGIS/issues/60004) | [PR #60211](https://github.com/qgis/QGIS/pull/60211) | Nije potrebno |
| QGIS se ruši zbog pogrešnog obuhvata ili neispravnog CRS-a u algoritmima pravljenja XYZ-a | [#60069](https://github.com/qgis/QGIS/issues/60069) | [PR #60199](https://github.com/qgis/QGIS/pull/60199) | [PR #60220](https://github.com/qgis/QGIS/pull/60220) |
| Polje „Samo izabrani objekti” pogrešno je onemogućeno ili omogućeno iako sloj ima ili nema izabrane objekte | [#60108](https://github.com/qgis/QGIS/issues/60108) | [PR #60197](https://github.com/qgis/QGIS/pull/60197) | [PR #60306](https://github.com/qgis/QGIS/pull/60306) |
| Modelar — iteracija objekata ne radi | [#60131](https://github.com/qgis/QGIS/issues/60131) | [PR #60194](https://github.com/qgis/QGIS/pull/60194) | [PR #60300](https://github.com/qgis/QGIS/pull/60300) |
| Izmene obrasca podrazumevano se ne primenjuju | [#60181](https://github.com/qgis/QGIS/issues/60181) | [PR #60192](https://github.com/qgis/QGIS/pull/60192) | [PR #60591](https://github.com/qgis/QGIS/pull/60591) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Mathieu Pellerin (OPENGIS)](https://opengis.ch/)
### Mogućnost: Ispravke grešaka koje je uradio Stefanos Natsis (LutraConsulting)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Oblak tačaka — pretvaranje LAZ u COPC.LAZ: informacije o CRS-u gube se u COPC.LAZ fajlu | [#59662](https://github.com/qgis/QGIS/issues/59662) | [hobuinc/untwine PR #189](https://github.com/hobuinc/untwine/pull/189) | - |
| Gubitak CRS-a u .copc.laz napravljenom iz .laz prevlačenjem | [#57983](https://github.com/qgis/QGIS/issues/57983) | [hobuinc/untwine PR #189](https://github.com/hobuinc/untwine/pull/189) | - |
| Untwine ne uspeva ako putanja sadrži švedske znakove | [#57913](https://github.com/qgis/QGIS/issues/57913) | [hobuinc/untwine PR #191](https://github.com/hobuinc/untwine/pull/191) | - |
| Nakon učitavanja mreže na trenutnoj grani master panel Stilizovanje sloja postaje neupotrebljiv | [#60083](https://github.com/qgis/QGIS/issues/60083) | Već ispravljeno | - |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Ispravke grešaka koje je uradio Loïc Bartoletti (Oslandia)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Dodavanje CMAKE opcije za potpuno isključivanje Python-a | security@ | [PR #60463](https://github.com/qgis/QGIS/pull/60463) | - |
| Omogućavanje prijanjanja tačke sa različitim CRS-om | [#59792](https://github.com/qgis/QGIS/issues/59792) | [PR #60456](https://github.com/qgis/QGIS/pull/60456) | [PR #60478](https://github.com/qgis/QGIS/pull/60478) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Loïc Bartoletti (Oslandia)](https://oslandia.com/en/)
### Mogućnost: Ispravke grešaka koje je uradio Germán Carrillo (OPENGIS)
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.40 (GitHub) |
| --- | --- | --- | --- |
| Prevlačenje klasa simbolike ne radi ispravno <br> Nije moguće pomerati stavke legende pri klasifikaciji <br> Prevlačenje u klasifikaciji oblaka tačaka je zbunjujuće | [#50823](https://github.com/qgis/QGIS/issues/50823) <br> [#55267](https://github.com/qgis/QGIS/issues/55267) <br> [#60559](https://github.com/qgis/QGIS/issues/60559) | [PR #60546](https://github.com/qgis/QGIS/pull/60546) | [PR #60750](https://github.com/qgis/QGIS/pull/60750) |
| I dalje nije moguće menjati redosled poddijagrama u dijalogu složenih dijagrama | [#60596](https://github.com/qgis/QGIS/issues/60596) | [PR #60600](https://github.com/qgis/QGIS/pull/60600) | [PR #61126](https://github.com/qgis/QGIS/pull/61126) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Germán Carrillo (OPENGIS)](https://opengis.ch/)

{{<content-end >}}
