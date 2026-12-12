---
HasBanner: false
draft: false
releaseDate: '2015-10-23'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 2.12
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 2.12{#changelog212 }
![image1](images/projects/3648539707d0789903fdfedac3705584f12fa6ac.png)

Datum objavljivanja: 2015-10-23

Ovo je dnevnik izmena sledećeg izdanja QGIS-a, verzije 2.12.0 „Lyon”, nazvane po gradu domaćinu našeg sastanka programera u aprilu 2012.

**Nove mogućnosti u QGIS-u 2.12 „Lyon”**

Ovo je sledeće izdanje u našem ciklusu objavljivanja na četiri meseca. Pruža pristup novim mogućnostima na kojima smo radili i predstavlja najnovija dostignuća razvoja QGIS-a.

QGIS „Lyon” prepun je odličnih novih mogućnosti. Posebno se izdvajaju oznake zasnovane na pravilima, stilizovanje tabela atributa prema pravilima, napredna provera geometrija, digitalizacija zakrivljenih geometrija, bolje upravljanje autentifikacijom i još mnogo toga! U QGIS-u 2.12 ispravljene su i brojne greške i curenja memorije. Njegove mogućnosti biće uključene u sledeće LTR izdanje, planirano za 2016, pa korišćenje ovog izdanja pruža odličnu priliku da proverite novine koje će u njega ući.

Svaka nova softverska mogućnost donosi i mogućnost novih grešaka. Ako naiđete na problem sa ovim izdanjem, prijavite ga [u sistemu za praćenje grešaka QGIS-a](http://hub.qgis.org). Ako radite u produkcionom okruženju i želite opreznije uvođenje novih mogućnosti korisnicima, nudimo i dugoročno podržano izdanje QGIS-a (LTR). Trenutno LTR izdanje je 2.8.3 i dostupno je na [download.qgis.org](http://download.qgis.org).

**Zahvalnice**

Želimo da zahvalimo programerima, autorima dokumentacije, testerima i svim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da to rade.

QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili se drugačije uključite u unapređivanje QGIS-a, posetite [qgis.org](https://qgis.org) i pridružite nam se!

Na kraju zahvaljujemo našim zvaničnim sponzorima na neprocenjivoj finansijskoj podršci projektu:
- **ZLATNI sponzor:** [Asia Air Survey, Japan](http://www.asiaairsurvey.com/)
- SREBRNI sponzor: [Univerzitet nauke i tehnologije AGH, Krakov, Poljska](http://www.agh.edu.pl/en)
- SREBRNI sponzor: [Pokrajina Forarlberg, Austrija](http://www.vorarlberg.at/)
- SREBRNI sponzor: [Uprava za javne radove, Irska, Irska](http://www.opw.ie/)
- SREBRNI sponzor: [Sourcepole AG, Švajcarska](http://www.sourcepole.com/)
- BRONZANI sponzor: [Lutra Consulting, Ujedinjeno Kraljevstvo](http://www.lutraconsulting.co.uk/)
- BRONZANI sponzor: [WhereGroup GmbH & Co. KG, Nemačka](http://wheregroup.com/)
- BRONZANI sponzor: [Nicholas Pearson Associates, Ujedinjeno Kraljevstvo](http://www.npaconsult.co.uk/)
- BRONZANI sponzor: [QGIS Poland, Poljska](http://qgis-polska.org/)
- BRONZANI sponzor: [www.terrelogiche.com, Italija](http://www.terrelogiche.com/)
- BRONZANI sponzor: [GeoSynergy, Australija](http://www.geosynergy.com.au/)
- BRONZANI sponzor: [Gaia3D, Južna Koreja](http://www.gaia3d.com/)
- BRONZANI sponzor: [Kraljevska opština Vindzor i Mejdenhed, Ujedinjeno Kraljevstvo](http://www.rbwm.gov.uk/)
- BRONZANI sponzor: [Chartwell Consultants Ltd, Kanada](http://www.chartwell-consultants.com/)
- BRONZANI sponzor: [Trage Wegen vzw, Belgija](http://www.tragewegen.be/)
- BRONZANI sponzor: [GFI - Gesellschaft fr Informations technologie mbH, Nemačka](http://www.gfi-gis.de/)
- BRONZANI sponzor: [GKG Kassel,(Dr.-Ing. Claas Leiner), Nemačka](http://www.gkg-kassel.de/)
- BRONZANI sponzor: [GIS-Support, Poljska](http://www.gis-support.com/)
- BRONZANI sponzor: [ADLARES GmbH, Nemačka](http://www.adlares.com/)
- BRONZANI sponzor: [www.molitec.it, Italija](http://www.molitec.it/)
- BRONZANI sponzor: [www.argusoft.de, Nemačka](http://www.argusoft.de)
- BRONZANI sponzor: [Customer Analytics, SAD](http://www.customeranalytics.com/)
- BRONZANI sponzor: [Avioportolano Italia, Italija](http://www.avioportolano.it/)
- BRONZANI sponzor: [Fakultet geologije, geofizike i zaštite životne sredine Univerziteta nauke i tehnologije AGH, Poljska](http://www.wggios.agh.edu.pl/en)
- BRONZANI sponzor: [Urbsol, Australija](http://www.urbsol.com.au/)
- BRONZANI sponzor: [MappingGIS, Španija](http://www.mappinggis.com/)
- BRONZANI sponzor: [GIS3W, Italija](http://www.gis3w.it/)

Aktuelni spisak donatora koji su projektu uplatili veće ili manje novčane priloge nalazi se na našoj [listi donatora](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Ako želite da postanete zvanični sponzor projekta, dodatne informacije potražite na [stranici o sponzorstvu](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Sponzorisanje QGIS-a pomaže nam da finansiramo polugodišnje sastanke programera, održavamo infrastrukturu projekta i plaćamo ispravljanje grešaka.

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Опште
### Mogućnost: Novi početni ekran
Umesto praznog belog prikaza, QGIS sada prikazuje spisak najskorijih projekata sa sličicama pregleda, kako biste se brzo i lako vratili poslu koji ste ostavili u prethodnoj sesiji.

**Ovu mogućnost je razvio:** Matthias Kuhn iz [OPENGIS.ch](http://www.opengis.ch)

![image11](images/entries/30f2ab32f4ae0d135a26b6a6ddb6705f0f6dd74a.webp)
### Mogućnost: Stalno unapređivanje kvaliteta koda
Upotrebom biblioteke AddressSanitizer otkrivene su i ispravljene stotine curenja memorije. Redovno se sprovode automatske analize koda pomoću Coverity Scan-a radi otkrivanja mogućih problema, a gustina grešaka po njegovom izveštaju sada je izuzetno mala: samo 0,02 greške na 1000 redova koda. Skup automatskih jediničnih testova takođe je znatno proširen tokom razvoja verzije 2.12, pa se više regresija odmah otkriva i ispravlja. U verziji 2.12 dodali smo i kontinuirano testiranje na OSX-u, tako da se svaka izmena proverava skupom jediničnih testova i na Linux-u i na OSX-u.

![image12](images/entries/774d1839283f357009c64811bd000e2f8ad97c7a.webp)
### Mogućnost: Napredni uređivač podešavanja
U dijalog podešavanja dodat je novi panel koji omogućava uređivanje svih opcija već definisanih u vašem profilu. Namenjen je samo iskusnim korisnicima, jer promene bez potpunog razumevanja mogu izazvati neočekivano ponašanje QGIS-a.

**Ovu mogućnost je razvio:** Matthias Kuhn iz [OpenGIS-a](http://www.opengis.ch/)

![image13](images/entries/6d59988bf11726192579915cff18f2b81e3f9c8f.webp)
### Mogućnost: Grupe stabla slojeva sa međusobno isključivom vidljivošću
Ova mogućnost omogućava izradu grupa u kojima u svakom trenutku može biti vidljiv samo jedan sloj. Uključuje se zasebno za svaku grupu u kontekstnom meniju stabla slojeva.

**Ovu mogućnost je razvio:** Martin Dobias iz [Lutra Consulting-a](http://www.lutraconsulting.co.uk/), kao podizvođač za [Gis3W](http://www.gis3w.it/)

**Razvoj ove mogućnosti finansirala je:** regija Toskana (Italija) - SITA (CIG: 63526840AE)

![image14](images/entries/5c68a4deab4d6058d05d3129fec89c6f9abb8530.webp)
### Mogućnost: Filtriranje vrednosti polja u vidžetu izraza
Pri izradi izraza koji koristi vrednosti polja sada možete filtrirati panel za pregled tih vrednosti.

**Ovu mogućnost je razvio:** Salvatore Larosa

![image15](images/entries/5d41174bdf2a059d41824590520857002a70a056.webp)
### Mogućnost: Podrška za teme korisničkog interfejsa
QGIS 2.12 sada podržava teme kojima možete prilagoditi izgled pozadina prozora, dugmadi i drugih elemenata. Podrazumevano se isporučuju dve teme: **Podrazumevana** i **Noćno kartiranje**. Druga je tamna tema koja može odgovarati korisnicima kojima svetle teme zamaraju oči. Ako znate malo CSS-a, prilično lako možete napraviti i sopstvene teme\...

Više o podršci za teme pročitajte u [članku Nathana Woodrowa](http://nathanw.net/2015/08/29/ui-theme-support-now-core-in-qgis/).

**Ovu mogućnost je razvio:** [Nathan Woodrow](http://nathanw.net/)

![image16](images/entries/2ec302b12a3b0db8e7a66465afccb227bc543a3e.webp)
### Mogućnost: Nove funkcije izraza u verziji 2.12
Dodat je skup funkcija za približno podudaranje. Obuhvataju utvrđivanje sličnosti dva teksta i fonetskog podudaranja, pa omogućavaju filtriranje zapisa koji se skoro podudaraju sa zadatim tekstom.

Dodato je još funkcija za rad sa geometrijom, uključujući:
- `num_points(geom)` za izračunavanje broja čvorova geometrije
- `area(geom)`, `length(geom)` i `perimeter(geom)` za izračunavanje površine, dužine i obima bilo kog geometrijskog objekta. Ranije su se površina, dužina i obim mogli izračunati samo za geometriju tekućeg objekta.
- `start_point(geom)`, `end_point(geom)`, `point_n(geom, n)` za dobijanje prve, poslednje i tačke sa zadatim rednim brojem iz geometrije
- `make_point(x,y)` za ručnu izradu tačkaste geometrije
- `x(geom)`, `y(geom)` vraćaju koordinate x i y tačkastih geometrija ili koordinate x i y centroida ostalih geometrija

Dodata je nova funkcija `project_color`, koja omogućava preuzimanje boje iz šeme boja projekta prema nazivu. Time možete praviti povezane boje: boja simbola ili elemenata oznaka može se vezati za boju u šemi projekta. Kada ažurirate boju u šemi, sve povezane boje automatski se usklađuju!

Iz dodatka expressions+ preneti su i neki veoma korisni izrazi, uključujući:
- `color_part`: omogućava dobijanje određene komponente boje, na primer crvene, tona ili alfa komponente
- `set_color_part`: omogućava zamenu određene komponente boje, na primer promenu alfa vrednosti, odnosno neprozirnosti
- `day_of_week`: vraća redni broj dana u nedelji iz datuma

Unapređena je i kontekstna pomoć za funkcije izraza radi bolje čitljivosti.

![image17](images/entries/b56f529af78b2d970f057c2c25ba89b87a85ce85.webp)
### Mogućnost: Promenljive u izrazima
Sada možete definisati sopstvene promenljive za korišćenje u izrazima. Mogu se definisati globalno za aplikaciju, na nivou projekta, sloja i rasporeda. Kao kod CSS kaskadnih pravila, promenljive se mogu zameniti: na primer, promenljiva na nivou projekta zamenjuje istoimenu globalnu promenljivu aplikacije. Njima možete graditi tekstualne nizove i druge prilagođene izraze. Na primer, u uređivaču rasporeda možete napraviti oznaku sa sledećim sadržajem:

`This map was made using QGIS [% @qgis_version %].` `The project file for this map is: [% @project_path %]`

Oznaka će biti prikazana ovako:

`This map was made using QGIS 2.12.` `The project file for this map is: /gis/qgis-user-conference-2015.qgs`

Globalnim promenljivama upravlja se iz menija `Settings -> Options`, a promenljivama projekta iz `Project properties`, gde se mogu dodavati i sopstvene promenljive.

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

![image18](images/entries/19aca1d680543a4013c53ba80406bdd5ebff88c5.webp)
## Alatke za analizu
### Mogućnost: Broj temena dodat izvedenim poljima alatke za identifikaciju
Korišćenje alatke za identifikaciju na linijskom objektu sada prikazuje broj njegovih temena kao dodatni izvedeni atribut.
### Mogućnost: Alatka za poravnavanje rastera
Ova nova alatka biblioteke qgis_analysis može da primi više rastera i:
- reprojektuje ih u isti CRS
- preuzorkuje ih na istu veličinu ćelije i pomeraj u mreži
- iseče ih na područje od interesa
- skalira vrednosti kada je potrebno

**Ovu mogućnost je razvio:** Martin Dobias iz [Lutra Consulting-a](http://www.lutraconsulting.co.uk/), kao podizvođač za [Kartoza](http://kartoza.com/)

**Razvoj ove mogućnosti finansirao je:** [DFAT](http://dfat.gov.au) za [projekat InaSAFE](http://inasafe.org/)

![image2](images/entries/c613bb210ba0e85eb3b479ab79cd895827c22602.webp)
### Mogućnost: Dodaci za proveru geometrija i prijanjanje geometrija
Za proveru i ispravljanje geometrija dostupna su dva nova dodatka, koja treba ručno uključiti u upravljaču dodacima. Dodatak **Provera geometrija** (prikazan desno) proverava vektorski skup podataka radi otkrivanja različitih sistematskih grešaka i pokušava da ih ispravi. Posle svake ispravke spisak grešaka automatski se ažurira: ako otklanjanje jedne greške istovremeno reši i druge, sve se uklanjaju sa spiska.

Alatkom **Prijanjanje geometrija** možete poravnati ivice i temena jednog vektorskog sloja sa ivicama i temenima drugog, uz toleranciju koju sami zadate.

**Ovu mogućnost je razvio:** Sandro Mani iz [Sourcepole AG](http://www.sourcepole.ch/)

**Razvoj ove mogućnosti finansirao je:** [kanton Zoloturn](http://www.sogis.so.ch/)

![image3](images/entries/319136e65a51c7a8d76adac7aef89806db170c2e.webp)
## Opcije aplikacije i projekta
### Mogućnost: Upravljanje šifrovanim lozinkama
QGIS 2.12 uvodi novi sistem autentifikacije (videti [PR 2330, QEP 14](https://github.com/dakcarto/QGIS-Enhancement-Proposals/blob/auth-system/qep-14-authentication-system.rst)). Obuhvata sledeće:
- Podešavanja autentifikacije šifrovana glavnom lozinkom i sačuvana u SQLite bazi
- Arhitektura dodataka za metode autentifikacije, nalik dobavljačima podataka
- Dodatak za osnovnu metodu autentifikacije
- Dodatak za osnovnu autentifikaciju povezan sa PostGIS i OWS vezama dobavljača
- Usklađenost sa postojećim podešavanjem korisničkog imena i lozinke, koje ostaje potpuno funkcionalno
- Podešavanja SSL veza sa serverima: čuvanje izuzetaka i prilagođenih podešavanja za greške SSL povezivanja

U vezi sa PKI autentifikacijom:
- Uvoz dodatnih sertifikacionih tela, posrednih izdavalaca sertifikata i paketa ličnog identiteta
- Upravljanje komponentama sertifikata kao u Firefox-u
- Dodaci metoda autentifikacije za PEM i PKCS#12 pakete na disku i za sačuvane lične identitete
- Integracija sa OWS vezama dobavljača; za PostGIS i druge baze potrebno je još rada

Za deljene projekte, uključujući rad sa mrežnog diska, identifikator podešavanja autentifikacije (authcfg) možete promeniti u vrednost zajedničku svim korisnicima.

Pošto je authcfg ID ugrađen u projektnu datoteku, svaki korisnik treba samo da napravi podešavanje autentifikacije sa sopstvenim pristupnim podacima za taj resurs i da mu pri izradi ili kasnije dodeli isti ID kao u projektu. Pri učitavanju resursa QGIS svakog korisnika zatim traži isto podešavanje, ali koristi njegove pristupne podatke za izabranu metodu autentifikacije.

U dijalogu za neispravne slojeve korisnici mogu dodavati, uređivati i uklanjati podešavanja autentifikacije, uz odgovarajuće ažuriranje URI-ja izvora podataka. Tako korisnik deljenog projekta može odmah pri učitavanju dodati odgovarajuće novo podešavanje i videti tačno koji zajednički authcfg ID treba da koristi.

Glavna lozinka trenutno se može automatski postaviti pri pokretanju pomoću Python-a ili prilagođenog C++ dodatka, pozivom `QgsAuthManager::instance()->setMasterPassword( "mypassword", true )`, ili preko promenljive okruženja QGIS_AUTH_PASSWORD_FILE, koja zadaje putanju do datoteke sa glavnom lozinkom.

**Napomena:** Za server možete koristiti i QGIS_AUTH_DB_DIR_PATH da zadate putanju do direktorijuma sa qgis-auth.db, a QGIS_AUTH_PASSWORD_FILE za putanju do datoteke sa glavnom lozinkom na serveru.

Dokumentacija sa PKI primerom: <https://github.com/dakcarto/QGIS-Enhancement-Proposals/blob/auth-system/extras/auth-system/pkiuser.rst>

**Ovu mogućnost je razvio:** Larry Shaffer

**Razvoj ove mogućnosti finansirala je:** [Boundless Spatial, Inc.](http://boundlessgeo.com/)

![image4](images/entries/d6c9305a8dcaea3a5a6c039dec40d50e0caf23ff.webp)
## Претраживач
### Mogućnost: Unapređene PostGIS veze u pregledaču
QGIS pregledač sada podržava dodatne funkcije PostGIS veza, uključujući **izradu, preimenovanje i brisanje šema**, **preimenovanje i pražnjenje slojeva** i **kopiranje tabela iz jedne šeme u drugu**.

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

**Kopiranje tabela razvio je:** Jürgen Fischer iz [norBIT GmbH](http://www.norbit.de/)

![image5](images/entries/00820dbcf67c97b61154e7e1f41af0397009b548.webp)
## Dobavljači podataka
### Mogućnost: Unapređenja PostGIS dobavljača
PostGIS dobavljač dobio je sledeća unapređenja:
- bolje performanse iscrtavača zasnovanog na pravilima za PostGIS slojeve
- podrška za složene ključeve u pogledima

**Složene ključeve razvio je:** Jürgen Fischer iz [norBIT GmbH](http://www.norbit.de/)

![image6](images/entries/bc56564581d97034137956cd27e945b3d3ceb3df.webp)
## Upravljanje podacima
### Mogućnost: Unapređenja upravljača bazama podataka
Alatka za upravljanje bazama podataka dobila je niz unapređenja:
- U upravljaču bazama sada možete izvoziti podatke u bilo koji format koji podržava OGR, umesto samo u shapefile, kao u prethodnoj verziji.
- Upravljač bazama sada podržava Oracle Spatial
- Pri uvozu podataka u tabelu možete ograničiti uvoz novom opcijom **uvezi samo izabrane objekte**.
- Novi prozori upita sada se otvaraju kao kartice radi manjeg broja dijaloga

![image7](images/entries/daa22cc4517b58f2457d78781d4dbab12663ce9d.webp)
### Mogućnost: Uslovno oblikovanje ćelija tabele atributa
Ovo je značajno unapređenje prikaza tabele atributa u QGIS-u. Ćelije sada možete stilizovati prema pravilima. Na primer, sve ćelije sa brojem stanovnika manjim od 50.000 možete obojiti crveno. Opcija se uključuje novom ikonicom na traci alatki u gornjem desnom delu prozora tabele atributa. Više pročitajte u [članku Nathana Woodrowa](http://nathanw.net/2015/08/20/mixing-a-bit-of-excel-into-qgis-conditional-formatted-table-cells/).

**Ovu mogućnost je razvio:** [Nathan Woodrow](http://nathanw.net/)

![image8](images/entries/ae9afefda043d31ef7718528d506d98e90e7a1f7.webp)
### Mogućnost: Podrška za relativne putanje u vidžetima
Za sledeće tipove vidžeta za uređivanje:
- Назив датотеке
- Fotografija
- Веб-приказ

Ako se putanja izabrana u pregledaču datoteka nalazi u istom direktorijumu kao projektna datoteka .qgs ili u njegovim poddirektorijumima, pretvara se u relativnu putanju. To povećava prenosivost QGIS projekta sa priloženim multimedijalnim sadržajem.

**Ovu mogućnost je razvio:** Matthias Kuhn iz [OpenGIS-a](http://www.opengis.ch/)

**Razvoj ove mogućnosti finansirala je:** [Alta ehf](http://www.alta.is/)

![image9](images/entries/fcf703990b5cb743ffa5cc7778cb151022ff2d20.webp)
## Digitalizacija
### Mogućnost: Unapređenja digitalizacije
U QGIS-u 2.10 pomenuli smo novu arhitekturu geometrija, ali i to da alatke za digitalizaciju ne podržavaju sve njene mogućnosti. QGIS 2.12 sada pruža podršku za **izradu krivih, odnosno kružnih nizova**. Ponovo napominjemo da morate koristiti dobavljača podataka koji podržava krive, na primer PostGIS, GML ili WFS. U QGIS-u 2.12 dodata su i sledeća unapređenja alatki za digitalizaciju:
- alatka za dodavanje kružnih nizova pomoću dve tačke i poluprečnika
- alatka za dodavanje kružnih nizova pomoću početne tačke, tačke na krivoj i krajnje tačke
- otkazivanje crtanja novih objekata tasterom Escape
- prikaz tabele čvorova tokom uređivanja alatkom za čvorove, uz ručni unos tačnih koordinata x i y, kao i vrednosti z i m, zavisno od tipa sloja

Još alatki za uređivanje i izmenu geometrija prilagođeno je ispravnom radu sa slojevima koji imaju dimenzije z ili m.

**Ovu mogućnost je razvio:** Marco Hugentobler iz [Sourcepole AG](http://www.sourcepole.ch/)

**Razvoj ove mogućnosti finansirao je:** [kanton Zoloturn](http://www.sogis.so.ch/)

![image10](images/entries/215ead2dd5e43e394d47169a7fd82aa5cc08b6b6.webp)
## Postavljanje oznaka
### Mogućnost: Kvadrant definisan podacima u režimu „oko tačke”
Kada je oznaka tačke podešena za postavljanje oko tačke, sada se može zadati kvadrant definisan podacima. Tako možete ručno odrediti kvadrant za određenu oznaku, dok se ostale i dalje postavljaju automatski.

Više detalja nalazi se u [ovom članku](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/).

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

![image19](images/entries/27a58b65cf449505c92cc6c8470a93d1f09893a1.webp)
### Mogućnost: Iscrtavanje samo oznaka koje staju unutar poligona
Poligonskim slojevima dodata je opcija za iscrtavanje samo onih oznaka koje u potpunosti staju unutar poligonskih objekata.

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

![image20](images/entries/5c8461abe3aa5483c3243c0f145940b0d5fd1310.webp)
### Mogućnost: Kontrola prioriteta prepreka za oznake
U verziji 2.12 sada se može zadati prioritet prepreka za oznake. Time se određuje da oznake radije prekrivaju objekte nekih slojeva nego drugih. Prioritet može biti i definisan podacima, pa će određeni objekti imati veću verovatnoću da budu prekriveni. Izrazima ili poljima možete odrediti i da li će konkretan objekat sloja predstavljati prepreku za oznake.

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

![image21](images/entries/f07a082bd4e62f059788c18a9de353107b8bdc44.webp)
### Mogućnost: Nove opcije za poligonske slojeve kao prepreke
Dodate su opcije kojima se kontroliše postavljanje oznaka radi izbegavanja preklapanja sa objektima poligonskih slojeva. Može se izbegavati postavljanje preko unutrašnjosti poligona ili preko njihovih granica. Izbegavanje granica korisno je za slojeve regionalnih granica, čiji objekti prekrivaju celo područje. U tom slučaju nemoguće je izbeći postavljanje oznaka unutar objekata, a znatno lepše izgleda kada se izbegavaju granice između njih. Rezultat je bolje kartografsko postavljanje oznaka.

Više detalja nalazi se u [ovom članku](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/).

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

![image22](images/entries/e37943c654080e33219acb5e519970cf748c87bf.webp)
### Mogućnost: Prioritet oznaka definisan podacima
Ova često tražena mogućnost omogućava zadavanje prioriteta pojedinačnih oznaka. U prethodnim izdanjima QGIS je dozvoljavao određivanje prioriteta celog sloja, bez kontrole prioriteta pojedinih objekata u njemu. Sada pomoću izraza ili polja možete dati prednost oznakama određenih objekata u odnosu na ostale u istom sloju!

Više detalja nalazi se u [ovom članku](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/)

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

![image23](images/entries/bd185cde38420f50fb540d742d178768d28ac577.webp)
### Mogućnost: Slojevi koji služe samo kao prepreke
Ovo omogućava da sloj služi samo kao prepreka oznakama drugih slojeva, bez iscrtavanja sopstvenih oznaka. Sloj bez oznaka tako sprečava postavljanje oznaka drugih slojeva preko njegovih objekata. Time se unapređuje automatsko postavljanje oznaka i izbegava njihovo preklapanje sa objektima drugih slojeva.

Na snimku ekrana vidi se da je za ulice uključena opcija „Izbegavaj prekrivanje objekata ovog sloja drugim oznakama”. Crvene oznake poligonskih geometrija zato se postavljaju tako da ne presecaju ose ulica. Za ispravan rezultat na poligonskom sloju treba uključiti „Horizontalno” ili „Slobodno” postavljanje.

Imajte u vidu da sloj može istovremeno imati oznake i služiti kao prepreka: uključite polje „Izbegavaj prekrivanje objekata oznakama” na kartici za iscrtavanje u podešavanjima oznaka.

Više detalja nalazi se u [ovom članku](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/).

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

![image24](images/entries/de1eae1359ce92045d51c6fa9bc3f014a3f3ae67.webp)
### Mogućnost: Oznake zasnovane na pravilima
Oznake objekata sada se mogu stilizovati pravilima, što daje još veću kontrolu nad njihovim položajem i izgledom. Kao kod kartografskog iscrtavanja zasnovanog na pravilima, pravila oznaka mogu se ugnježđavati radi izuzetno prilagodljivog stilizovanja. Na primer, oznake možete iscrtavati različito prema veličini objekta u koji se postavljaju, kao na snimku ekrana.

Više detalja nalazi se u [članku na blogu](http://www.lutraconsulting.co.uk/blog/2015/10/25/rule-based-labeling/)

**Ovu mogućnost je razvio:** Martin Dobias iz [Lutra Consulting-a](http://www.lutraconsulting.co.uk/), kao podizvođač za [Gis3W](http://www.gis3w.it/)

**Razvoj ove mogućnosti finansirala je:** regija Toskana (Italija) - SITA (CIG: 63526840AE)

![image25](images/entries/8846f57f0395e7f6b2543a92a5c55b67e8b19923.webp)
## Uređivač rasporeda karte
### Mogućnost: Unapređeno kretanje kroz atlas
Sada možete zadati polje ili izraz kao naziv stranice u rasporedima atlasa. Na traku alatki atlasa dodato je kombinovano polje za broj stranice, koje prikazuje brojeve i nazive dostupnih stranica. Tako možete preći direktno na određenu stranicu atlasa.

Naziv stranice može se koristiti i u izrazima za simboliku i oznake, radi naprednog stilizovanja objekata atlasa prema nazivu stranice.

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

![image26](images/entries/bbf6147ef8be9d209fa188d6c524bce9d13d5ba8.webp)
### Mogućnost: Prilagođeni format oznaka mreže
Oznake mreže karte u uređivaču rasporeda sada se mogu oblikovati prilagođenim formatima koji se izračunavaju mehanizmom izraza. Možete koristiti čak i sasvim neuobičajene formate numerisanja mreže koje vaše karte zahtevaju!

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

![image27](images/entries/a6cd03594ca802015ef4a5bf7806cc1ce291214b.webp)
### Mogućnost: Višeredni tekst i automatski prelom u tabelama atributa rasporeda
Tabele atributa u rasporedu sada u potpunosti podržavaju višeredni tekst. Dodata je kontrola vertikalnog poravnanja teksta u ćeliji, uz prelom na određenim znakovima i automatsko prilagođavanje preloma širini kolona. Da biste uključili automatski prelom sa automatskom visinom redova, postavite fiksnu širinu kolone.

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

**Razvoj ove mogućnosti finansirao je:** [grad Uster](http://gis.uster.ch/)

![image28](images/entries/db66b56f79949779ea32126bd22f2f1c9d4b55e6.webp)
### Mogućnost: Napredno prilagođavanje boje pozadine ćelija
Ova promena omogućava zadavanje različitih boja za naizmenične redove i kolone, prvi i poslednji red ili kolonu i red zaglavlja u tabelama atributa rasporeda.

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

**Razvoj ove mogućnosti finansirao je:** [grad Morges](http://www.morges.ch/)

![image29](images/entries/68266f6b11599dfa226952455ca150448a5d082a.webp)
### Mogućnost: Prilagođavanje stranice sadržaju i isecanje izvoza na sadržaj
U panel rasporeda dodata je opcija za prilagođavanje njegove veličine sadržaju, po potrebi uz dodatne margine.

Izvoz rasporeda takođe se može iseći na sadržaj. Kada je ova opcija izabrana, izlazne slike obuhvataju samo područje rasporeda sa sadržajem. Po potrebi se mogu dodati margine oko granica stavki.

Ako raspored ima jednu stranicu, izlaz će obuhvatiti SVE u rasporedu. Ako ima više stranica, svaka se iseca tako da obuhvati samo svoje područje sa stavkama.

Radi toga dodat je novi dijalog opcija izvoza slike, koji sadrži i praktične prečice za promenu rezolucije štampe ili dimenzija izvezene slike.

**Sponzor:** [NIWA](https://www.niwa.co.nz/)

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

![image30](images/entries/38572cf4aa662cc4463c2a29f3d5ca38aa382632.webp)
### Mogućnost: Prinudno iscrtavanje vektorskih slojeva kao rasterskih slika
Na karticu iscrtavanja u svojstvima sloja dodata je opcija koja primorava vektorski sloj da se iscrta kao raster. Izuzetno detaljni slojevi, na primer poligoni sa ogromnim brojem čvorova, mogu dati veoma velike PDF i SVG izvoze rasporeda jer se svi čvorovi uključuju u datoteku. Takve datoteke mogu se i veoma sporo otvarati i obrađivati u drugim programima. Sada možete uključiti rasterizaciju za pojedinačne slojeve, pa izvozne datoteke ne moraju da sadrže sve njihove čvorove. Rezultat su manje datoteke i brže otvaranje PDF i SVG dokumenata.

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

![image31](images/entries/0127fe10ecae31dbcd133492c93f33b0d569dcba.webp)
### Mogućnost: Slojevi karte i pripremljeni stilovi definisani podacima
Dodate su kontrole definisane podacima za slojeve i pripremljene stilove koji se prikazuju na karti u rasporedu. Izraz za slojeve treba da vrati spisak njihovih naziva razdvojenih znakom \|, dok izraz za pripremljeni stil treba da vrati naziv postojećeg pripremljenog stila.

Ovakva kontrola omogućava atlase zasnovane na slojevima, u kojima se slojevi menjaju između stranica umesto obuhvata karte ili zajedno sa njim. Primer je atlas koji prolazi kroz različite administrativne jedinice i istovremeno kroz više istorijskih karata ili avionskih snimaka.

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

**Razvoj ove mogućnosti finansirao je:** [grad Uster](http://gis.uster.ch/)

![image32](images/entries/a8dc3b35df4020897e39c81bd22a469ab5ea6225.webp)
### Mogućnost: Skrivanje stranica pri pregledu i izvozu
Sada postoji opcija za skrivanje stranica pri uređivanju i izvozu rasporeda. Korisna je za rasporede koji nisu namenjeni štampi i nisu vezani za unapred zadate veličine stranica. Možete sakriti stranice, a zatim proizvoljno dodavati stavke i menjati im veličinu bez vizuelnog ometanja granicama stranica!

**Sponzor:** [NIWA](https://www.niwa.co.nz/)

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)
## Додаци
### Mogućnost: Ažuriranje dodatka GRASS
Dodatak GRASS ažuriran je radi podrške za GRASS 7. GRASS slojevi mogu se pregledati i učitavati iz QGIS pregledača i njegovog panela. GRASS vektorski podaci mogu se uređivati direktno u QGIS-u. Projekat obuhvata sledeće radne celine:
- Nadogradnja biblioteke dodatka i izgradnja za više verzija
- Integracija sa QGIS pregledačem i njegovim panelom
- Podrška za skupove karata, module i komandnu ljusku radi analize podataka
- uređivanje vektorskih podataka

I korisnici GRASS-a 6 i GRASS-a 7 primetiće znatno bolju povezanost GRASS-a i QGIS-a. GRASS slojeve možete praviti direktno u panelu QGIS pregledača, stilizovati GRASS vektorske slojeve standardnim QGIS alatkama i koristiti poznate alatke za digitalizaciju za izradu novih vektorskih geometrija u GRASS skupu karata.

Pogledajte i [stranicu projekta nadogradnje dodatka QGIS GRASS](http://www.gissula.eu/qgis-grass-plugin-crowdfunding/) i [izveštaj o napretku](http://www.gissula.eu/qgis-grass-plugin-crowdfunding/progress.html)

**Ovu mogućnost je razvio:** [Radim Blazek](http://www.gissula.eu/)

**Razvoj ove mogućnosti finansiran je:** grupnim finansiranjem; videti [stranicu projekta](http://www.gissula.eu/qgis-grass-plugin-crowdfunding/)

![image33](images/entries/fb9ac25e9ca6c5e4030167e289435e995f5af8f5.webp)
## Mogućnosti programiranja
### Mogućnost: Alatke karte premeštene iz app u gui
Ova promena omogućava ponovnu upotrebu alatki karte u PyQGIS skriptama i Python dodacima.

**Ovu mogućnost je razvio:** Matthias Kuhn iz [OpenGIS-a](http://www.opengis.ch/)

**Razvoj ove mogućnosti finansirao je:** [SIGE](http://www.sige.ch/)
### Mogućnost: Uređivanje slojeva pomoću \`with edit(layer):\`
Primer:

    from qgis.core import edit
    
    with edit(layer):
       f=layer.getFeatures().next()
       f[0]=5
       layer.updateFeature(f)
    
Na kraju se automatski poziva commitChanges(). Ako se dogodi izuzetak, rollBack() vraća sve izmene.

**Ovu mogućnost je razvio:** Matthias Kuhn iz [OpenGIS-a](http://www.opengis.ch/)
### Mogućnost: Novi API mehanizma za oznake (QgsLabelingEngineV2)
Cilj je da mehanizam bude prilagodljiviji od realizacije QgsPalLabeling:
> - odvajanje rada sa tekstualnim oznakama i dijagramima od samog mehanizma
> - omogućavanje više tipova oznaka po sloju
> - podrška za prilagođene dobavljače oznaka, na primer iz dodataka
> - nezavisnost mehanizma za oznake od mehanizma za iscrtavanje karte
> - jednostavnije automatsko testiranje mehanizma za oznake i njegovih komponenti

Više detalja nalazi se u [članku na blogu](http://www.lutraconsulting.co.uk/blog/2015/10/25/rule-based-labeling/)

**Ovu mogućnost je razvio:** Martin Dobias iz [Lutra Consulting-a](http://www.lutraconsulting.co.uk/), kao podizvođač za [Gis3W](http://www.gis3w.it/)

**Razvoj ove mogućnosti finansirala je:** regija Toskana (Italija) - SITA (CIG: 63526840AE)
### Mogućnost: Otvaranje skripti u spoljnom uređivaču
Ljubitelji Python-a mogu da se raduju: novo dugme u konzoli omogućava otvaranje skripti u spoljnom uređivaču.

**Ovu mogućnost je razvio:** [Nathan Woodrow](http://nathanw.net/)

![image34](images/entries/78acf0058f4306bf408a58df3762dff5986633a7.webp)
### Mogućnost: Nove klase za PyQGIS programe
Dodata je nova klasa QgsStringUtils, koja PyQGIS skriptama omogućava korišćenje novih algoritama za približno podudaranje iz verzije 2.12. Obuhvataju funkcije za Levenštajnovo rastojanje uređivanja između dva teksta i izračunavanje njihove fonetske predstave algoritmom soundex. Algoritmi su temeljno optimizovani za brzinu, pa su spremni za približno podudaranje miliona tekstova!

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)
## QGIS Server
### Mogućnost: Python API za QGIS Server
QGIS Server sada se isporučuje kao biblioteka sa početnim, ali rastućim API-jem i Python povezivanjem. Novi API omogućio nam je skup Python testova za glavnu komponentu servera i serverske dodatke. Pozivanje servera iz Python-a sada je jednostavno:

    from qgis.server import QgsServer
    headers, body =  QgsServer().handleRequest(my_query_string)
    
Više informacija nalazi se u [ovom članku](http://www.itopen.it/qgis-server-binding-news/)

**Ovaj rad razvio je i finansirao**: Alessandro Pasotti iz [ItOpen-a](http://www.itopen.it/)
### Mogućnost: getMap u DXF formatu
Rezultat WMS zahteva GetMap sada se može dobiti u DXF formatu. Podržane su iste mogućnosti i opcije kao u desktop QGIS-u, uz ista ograničenja.

| Primer URL-a: | `http://yourserver.org/cgi-bin/qgismapserver.fcgi?` | `map=/path/to/your/projectfile.qgs&` | `SERVICE=WMS&` | `VERSION=1.3.0&` | `REQUEST=GetMAP&` | `FORMAT=application/dxf&` | `FORMAT_OPTIONS=SCALE:500;MODE:SYMBOLLAYERSYMBOLOGY&` | `FILE_NAME=youroutputfilename.dxf&` | `CRS=EPSG:EPSG:21781&` | `BBOX=695558.73070825,244430.77224034,697158.88528251,245722.25976142&` | `WIDTH=1042&` | `HEIGHT=841&` | `LAYERS=yourdxfexportlayers`

Sve dostupne opcije opisane su i u odeljku [QGIS kao OGC server podataka](http://docs.qgis.org/2.18/en/docs/user_manual/working_with_ogc/ogc_server_support.html#dxf-export).

Na snimku ekrana levo je QGIS Web Client sa DXF izvozom preko QGIS servera, a desno isti obuhvat prikazan u Autodesk TrueView-u.

**Ovu mogućnost je razvio:** Marco Hugentobler iz [Sourcepole AG](http://www.sourcepole.ch/)

**Razvoj ove mogućnosti finansirao je:** [grad Uster](http://gis.uster.ch/)

![image35](images/entries/beb2e9c00102c67ae703eac097ffba8866379609.webp)
## Симбологија
### Mogućnost: Izvoz sličica iz upravljača stilovima
Upravljač stilovima sada omogućava izvoz sličica izabranih stilova kao SVG ili PNG slika.

**Ovu mogućnost je razvio:** [Nathan Woodrow](http://nathanw.net/)

![image36](images/entries/8861a040751804f6c2691ee4d93d410efd6d99ac.webp)
### Mogućnost: Ograničavanje veličine u milimetrima pri korišćenju jedinica karte
Ranije se mogao ograničiti samo raspon razmera za veličine zadate u jedinicama karte. Sada možete ograničiti i odgovarajuću iscrtanu veličinu u milimetrima.

![image37](images/entries/b822235ddb09b4184b926bf2e0acc5c892147d0b.webp)
### Mogućnost: Unapređenja iscrtavača sa pomeranjem tačaka
- Tolerancija u milimetrima ili pikselima za iscrtavač sa pomeranjem tačaka
- Podešavanje providnosti boja
- Režim postavljanja u koncentrične prstenove, koji omogućava zbijeniji prikaz nego samo u prstenove

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

![image38](images/entries/33b5f15429279a7ec75dd1f6a2e01b1a7df789ca.webp)
### Mogućnost: Svi prelivi boja sada se mogu uređivati
U QGIS-u 2.12 dodata su dugmad za uređivanje pored svakog izbora preliva boja. Tako lako možete izmeniti postojeći preliv bez izrade novog i prepisivanja starog.

![image39](images/entries/6ca1426e6e9bfd5500b08fb2185ae50a77258892.webp)
### Mogućnost: Bolji rad sa konturama SVG markera
QGIS 2.12 ispravlja niz problema u radu sa konturama SVG markera i simbola SVG ispune.

Prethodne verzije QGIS-a iscrtavale su konture znatno manjom veličinom od zadate, a iscrtavanje SVG-a sa širinom konture u jedinicama karte nije radilo ispravno.

Ovi problemi su ispravljeni u QGIS-u 2.12, ali ćete možda morati da ažurirate simboliku projekta ako ste ranije prevelikim konturama zaobilazili te greške. Slika poredi SVG markere QGIS-a 2.12 i 2.10 u dijalozima slojeva simbola.

![image40](images/entries/a678d22393345b4fcc07b5bd023babe383151b46.webp)
### Mogućnost: Pikseli kao jedinica za sve veličine simbolike
Svi vidžeti za unos veličine sada imaju i treću opciju, „piksel”, pored „mm” i „jedinice karte”. To obuhvata veličine simbola, širine poteza, dužine crtica, pomeraje i drugo. Korisno je kada pripremate prikaz za ekran.

**Ovu mogućnost je razvio:** [Nyall Dawson](http://nyalldawson.net/)

![image41](images/entries/cbc683061bcc06764361ab79874f1020ccfe8eb7.webp)

{{<content-end >}}
