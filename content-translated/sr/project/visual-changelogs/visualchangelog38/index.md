---
HasBanner: false
draft: false
releaseDate: '2019-06-21'
section: project
sidebar: true
title: Pregled izmena za QGIS 3.8
type: visual-changelog

---
{{<content-start >}}
# Pregled izmena za QGIS 3.8{#changelog38 }
![image1](images/projects/403e44c7e958cff5d07a1eaf12af76ade88c564d.png)

Datum izdanja: 2019-06-21

QGIS 3.8 donosi obimnu listu novina i mnogo doterivanja postojećih mogućnosti. Ovde ćemo pokušati da predstavimo najvažnije. Kao i uvek, podsećamo vas da je QGIS projekat otvorenog koda. Ako ste u mogućnosti, razmislite o podršci našem radu donacijama, sponzorstvom ili doprinosima kodu, dokumentaciji, sajtu i drugim delovima projekta.

**Zahvalnice**

Hvala programerima, autorima dokumentacije, testerima i svim ljudima koji poklanjaju vreme i trud ili finansiraju druge. QGIS zajednica vam želi prijatan rad sa izdanjem! Za doprinos vremenom, novcem ili drugim radom posetite qgis.org i pridružite nam se!

QGIS podržavaju donatori i članovi koji pružaju stalnu finansijsku podršku. Aktuelna lista donatora koji su projektu dali veće ili manje priloge dostupna je na našoj [listi donatora]({{< ref "/funding/donate/donors.md" >}}). Ako želite da postanete zvanični član koji pruža stalnu podršku, detalje potražite na [našoj stranici za članove koji pružaju podršku]({{< ref "/funding/membership.md" >}}). Podrškom QGIS-u pomažete finansiranje polugodišnjih sastanaka programera, održavanje projektne infrastrukture i ispravljanje grešaka. Potpuna lista sadašnjih članova koji pružaju podršku navedena je ispod — veliko hvala svima!

{{<fund type="active" >}}

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Алати карте
### Mogućnost: Nametanje kartezijanskih merenja rastojanja i površina
U verziji 3.8 alatki za merenje dodali smo opciju koja nameće kartezijanska merenja rastojanja ili površine. Ranije su alatke uvek koristile elipsoidna/geodetska izračunavanja, ali postoje situacije u kojima to nije poželjno i korisnicima su potrebni isključivo kartezijanski proračuni.

![image2](images/entries/e912304d18194a43111a2f054b7f1dba931985d4.webp)

Razvoj ove mogućnosti finansirao je [Oslandia](https://oslandia.com)

Ovu mogućnost je razvio [Loïc Bartoletti (Oslandia)](https://oslandia.com)
## Korisnički interfejs
### Mogućnost: Dugme za čuvanje u šablon
Iako QGIS već godinama podržava šablone projekata, u verziji 3.8 ovu mogućnost smo unapredili i znatno olakšali pravljenje novih šablona. Korisnici sada mogu napraviti šablon trenutnog projekta izborom „Sačuvaj u -> Šabloni” iz menija „Projekat”.

![image3](images/entries/8a99e041656f5d3d1fa504636aa36b0046efe532.webp)

Ovu mogućnost razvio je [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Mogućnost: Poboljšano zumiranje na izvornu rezoluciju
Poboljšali smo radnju zumiranja na izvornu rezoluciju, koja sada ispravno radi sa slojevima pločica, poput WMTS/XYZ/ArcGIS MapServer-a, približavanjem najbližoj izvornoj rezoluciji pločice. Doterali smo i iscrtavanje pločica tako da prikaz pri izvornoj rezoluciji bude tačan do piksela. Rezultat su izuzetno oštre karte sa slojevima pločica!

![image4](images/entries/61f13b52d685dcd67c7c9cc8dbb6daa269ed096a.webp)
### Mogućnost: Prevlačenje slojeva u vidžete izbora sloja karte
Radi lakšeg rada sa velikim QGIS projektima, sada podržavamo neposredno prevlačenje slojeva iz stabla sadržaja projekta u svaki vidžet koji traži izbor sloja karte, na primer u algoritmima obrade. U složenim projektima lakše je pronaći i prevući sloj iz stabla sadržaja nego ga birati iz ravne padajuće liste!

Pored toga, za algoritme obrade slojevi se mogu prevući neposredno iz panela pregledača na izbore ulaznih slojeva.

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Симбологија
### Mogućnost: Višeznakovni tekst za font markere
Iako QGIS odavno podržava prikaz tačaka znakovnim markerima zasnovanim na fontu, u verziji 3.8 proširili smo tu mogućnost na višeznakovni tekst! Pošto stalno nastojimo da interfejs bude što jednostavniji i prijatniji, iskoristili smo priliku da doteramo interfejs font markera i uklonimo više neprijatnih problema prethodnih verzija.

![image5](images/entries/a0f55caed98366ae6eaa0e413d425259aa613b9b.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
### Mogućnost: Faktor rastojanja oznaka za razmeštanje tačaka
Još jedna nova mogućnost simbolike u verziji 3.8 jeste kontrola faktora rastojanja oznaka za markere razmeštenih tačaka. Ona omogućava postavljanje oznaka na rastojanju zasnovanom na stvarnoj dijagonalnoj veličini markera umesto na fiksnom rastojanju.

![image6](images/entries/7be374a464bde6d79745c1fedfc6075886f09b31.webp)

Ovu mogućnost je razvio henrik
### Mogućnost: Tip simbola linije sa crticama
QGIS voli kartografiju, a znamo da i vi volite lepe karte! Zato smo dodali potpuno novu simboliku linija sa poprečnim crticama. Ovaj tip odgovara tipu sloja simbola ArcGIS Hash Line i omogućava ponavljanje linijskog segmenta duž objekta, uz linijski podsimbol za svaki pojedinačni segment.

Sve opcije postojećeg sloja simbola linije od markera dostupne su i za linije sa crticama: prvo/poslednje teme, srednje tačke, pravilni intervali, intervali definisani podacima i druge. Dužina i ugao crtice takođe mogu biti definisani podacima i izračunavaju se za svaki segment, pa se mogu menjati duž jednog iscrtanog objekta.

![image7](images/entries/d540197d4a5088df43cac495dc1a88b931131cfe.webp)

Razvoj ove mogućnosti finansirao je anonimni donator

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Prosečni uglovi linije za simboliku markera i crtica
U prethodnim verzijama QGIS-a uglovi simbola linije od markera, pri postavljanju u intervalima ili na sredini, određivali su se tačnom orijentacijom linije na mestu simbola. To često daje neželjene efekte: sitni prelomi ili uglovi baš na mestu simbola mogu ga okrenuti pod neočekivanim uglom.

Želimo da vaše karte budu što lepše, pa se u QGIS 3.8 ugao markera izračunava usrednjavanjem linije na zadatom rastojanju sa obe strane simbola. Na primer, usrednjavanje na 4 mm uzima tačke linije po 2 mm sa obe strane mesta simbola za izračunavanje njegovog ugla. Time se ublažavaju ili uklanjaju sitna lokalna odstupanja od opšteg pravca, a markeri i crtice izgledaju mnogo skladnije.

Kao sve postavke simbola, rastojanje usrednjavanja ugla može se zadati u milimetrima, pikselima, jedinicama karte i drugim jedinicama, uz podršku za vrednosti definisane podacima. Zatvoreni prstenovi pravilno obrađuju i prelaz usrednjavanja preko početnog i završnog temena.

Opcija je dostupna za linije od markera i novi tip linije sa crticama.

![image8](images/entries/4101a09e0fa63aada9acce23092bb29e16db1114.webp)

Razvoj ove mogućnosti finansirao je anonimni donator

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Postavke pomeranja slojeva simbola ispune tačkastom šarom
Kao dodatak novim opcijama simbolike u verziji 3.8, ispuna tačkastom šarom dobila je postavku pomeranja markera u šari za unapred zadatu ili podacima definisanu vrednost. Time se otvaraju brojni ranije nedostupni načini stilizovanja i dodatno poboljšava kompatibilnost sa prenetim ArcGIS simbolima i stilovima slojeva.

![image9](images/entries/0cda10ddf2bac42e77b7cfc9ada813e4a26353a5.gif)

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
### Mogućnost: Poluprečnik zamućenja efekata sada je prilagođen visokom DPI-ju
QGIS 3.8 donosi veoma traženu ispravku poluprečnika, odnosno jačine zamućenja efekata sloja. U ranijim verzijama te postavke nisu uzimale u obzir DPI iscrtavanja karte, pa su efekti bili netačni pri izvozu karata i rasporeda u visokoj rezoluciji. U verziji 3.8 to je ispravljeno, pa se izvoz visoke rezolucije podudara sa prikazom karte i potpuno je nezavisan od rezolucije.

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
## Postavljanje oznaka
### Mogućnost: Generatori geometrije za označavanje
Ovo je velika novina! Tokom sastanka programera u A Korunji, Matthias Kuhn je iskoristio priliku da u naš mehanizam oznaka uvede često traženu mogućnost: podršku za generatore geometrije.

Kao kod generatora geometrije za simbole, putanje i položaji oznaka sada se mogu izračunavati dinamički vrednovanim geometrijskim izrazima. Možete iskoristiti bogate mogućnosti obrade geometrije QGIS izraza za RAZNE postupke pripreme geometrija pre označavanja. Želite oznake oko početne ili završne tačke linije? Ili dinamičko izglađivanje i pojednostavljivanje putanje oznake reke prema trenutnoj razmeri? Ili unutrašnji bafer poligona kao procenat njegove površine, pa označavanje oboda smanjene oblasti? Sada je SVE to moguće zahvaljujući generatorima geometrije za oznake!

![image10](images/entries/abc08ecfe2a879424b3f8e96c26b0391e342090e.webp)

Razvoj ove mogućnosti finansirala je [Švajcarska grupa korisnika QGIS-a](https://www.qgis.ch)

Ovu mogućnost je razvio [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Mogućnost: Alatke oznaka sada koriste ponašanje klik–klik
Kao druge alatke digitalizacije i karte u QGIS-u, „Pomeri oznaku” i „Rotiraj oznaku” sada koriste standardni levi klik za početak i levi klik za kraj izmene. Doslednost je dobra!
## 3D mogućnosti
### Mogućnost: Široke linije i isticanje ivica poligona
Kao u drugim skorijim izdanjima, u verziji 3.8 značajno smo unapredili QGIS 3D iscrtavanje. Nove mogućnosti uključuju:
- Podesivu širinu „jednostavnih” 3D linija u ekranskim jedinicama; ranije su uvek bile široke 1 px
- Opciono isticanje ivica 3D poligona

![image11](images/entries/6e77320c7766d11f25893f9c2de2e7de57eab488.webp)

Razvoj ove mogućnosti finansirao je Andreas Neumann

Ovu mogućnost je razvio [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Mogućnost: Izvoz 3D animacija
Još jedna uzbudljiva novina u QGIS 3.8 jeste izvoz 3D animacija! Izvoze se kao niz PNG/JPG i drugih slika koje se lako mogu spojiti u .avi ili druge standardne video fajlove pomoću spoljnih alatki.

![image12](images/entries/f0d7bb5632bfaa9c9feafb12e7b258c312ba66a6.webp)

Razvoj ove mogućnosti finansirao je [Northumberland National Park Authority](https://www.northumberlandnationalpark.org.uk/)

Ovu mogućnost je razvio [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Mogućnost: Teren iz onlajn izvora
Ova novina verzije 3.8 omogućava neposredno preuzimanje terena za 3D scene iz onlajn izvora, poput pločica na AWS-u. Više nije potrebno tražiti i pripremati rastere sa modelom visina — uključite opciju i odmah dobijate lepe 3D scene!

Razvoj ove mogućnosti finansiran je kroz [grupno finansiranje: Više QGIS 3D mogućnosti](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Ovu mogućnost je razvio [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Mogućnost: Podešavanje ugla vidnog polja kamere
U QGIS 3.8 kamera kroz koju se iscrtavaju 3D scene dobila je nove podesive postavke ugla vidnog polja.

![image13](images/entries/13a7660953586fea69df8afea7f75dd5d457fce8.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
## Rasporedi za štampu
### Mogućnost: Ravnomerno raspoređivanje razmaka između stavki
Da bismo olakšali pravljenje savršenog QGIS rasporeda za štampu, dodali smo alatke za automatsko razmeštanje stavki tako da horizontalni ili vertikalni razmaci budu jednaki. Ovaj dodatak zaokružuje postojeće opcije poravnanja i donosi još mogućnosti namenskih programa za pripremu štampe u QGIS dizajner rasporeda!

Ovu mogućnost je razvio Matteo Nastasi
### Mogućnost: Pravljenje strelice severa
Poslušali smo korisnike koji su naveli da je dotadašnje pravljenje strelica severa u rasporedima previše složeno. Zato smo u dizajner rasporeda dodali dugme za neposredno pravljenje strelice severa. Ono je prečica za dodavanje slike, postavljanje slike strelice severa i povezivanje sa kartom. Krajnji rezultat je isti, ali je početnicima mnogo jasnija posebna stavka „Strelica severa”!

I iskusni korisnici će verovatno ceniti lakši rad, uključujući automatsko povezivanje rotacije slike sa smislenim izborom karte. Ako je karta izabrana, koristi se ona; inače se koristi najviša stavka karte ispod nacrtane strelice severa. Ako nje nema, koristi se referentna ili najveća karta rasporeda.

![image14](images/entries/7a0dd68c9a38f6e4b4f0177ae53978710df89ad5.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Izrazi
### Mogućnost: Sortiranje u agregatnim funkcijama i funkcijama spajanja teksta
Pošto određeni izrazi agregiranja i spajanja zahtevaju rezultate u određenom redosledu, sada se može kontrolisati redosled dodavanja objekata agregatu pri izračunavanju izraza.

Na primer, `concatenate("Station",concatenator:=',', order_by:="Station")` daje listu imena stanica razdvojenih zarezima po abecednom redosledu, umesto redosleda objekata sloja.

![image15](images/entries/024918bb03f4620a2b5d32926322d0644c782bb8.webp)

Razvoj ove mogućnosti finansirao je [SMEC/SJ](https://www.smec.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Pojednostavljena varijanta funkcije „attribute”
Ovo poboljšanje donosi drugu varijantu postojeće funkcije „attribute”. U prethodnim izdanjima funkcija je zahtevala ciljni objekat i ime atributa. Nova verzija je jednostavnija: automatski koristi trenutni objekat i traži samo ime atributa.

Na primer:

Prethodno ponašanje:

`attribute($currentfeature, 'name' )` -\> vraća vrednost atributa 'name' trenutnog objekta

Poboljšano ponašanje:

`attribute( 'name' )` -\> vraća vrednost atributa 'name' trenutnog objekta

To je jednostavno brža skraćena verzija!

![image16](images/entries/13f09f754dea12a13b9d9aeb8606e86582e87e3f.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Preuzimanje temena od kraja geometrije
Dodali smo podršku za negativne indekse funkcijama point_n(), angle_at_vertex() i distance_to_vertex(), što omogućava preuzimanje temena brojanjem unazad od kraja geometrije.

![image17](images/entries/6eac3dcc7d9053f16733306878fb0cebf993737a.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
### Mogućnost: Nove funkcije izraza
Kao i uvek, novo QGIS izdanje donosi mnogo funkcija za mehanizam izraza. One povećavaju njegovu prilagodljivost i moć svuda u QGIS-u. Ovoga puta dodat je skup funkcija koje veoma olakšavaju rad sa imenima i putanjama fajlova.

Nove funkcije izraza razvio je Nyall Dawson iz North Road-a:
- **base_file_name:** vraća osnovno ime fajla bez direktorijuma ili sufiksa.
- **file_exists:** vraća true ako fajl postoji
- **file_name:** vraća ime fajla iz pune putanje
- **file_path:** vraća direktorijum/putanju iz pune putanje fajla
- **file_size:** vraća veličinu fajla
- **file_suffix:** vraća sufiks/ekstenziju fajla
- **is_directory:** vraća true ako je putanja direktorijum
- **is_file:** vraća true ako je putanja fajl

Nove funkcije izraza razvio je Mathieu Pellerin iz iMHere Asia:
- **array_all:** vraća true ako niz sadrži sve vrednosti zadatog niza.
- **concatenate_unique:** vraća sve jedinstvene tekstove iz polja ili izraza spojene razdvajačem.

![image18](images/entries/e83795c8c525c092fa9b68172ecdf9f713e5f15a.webp)
### Mogućnost: Nova metoda agregiranja concatenate_unique
Dodali smo funkciju `concatenate_unique()` mehanizmu izraza i algoritmu obrade „agregiraj”, radi spajanja samo jedinstvenih vrednosti liste ili skupa objekata.

![image19](images/entries/77c53d02f719feaf03e7e3d9cea8468645aa81e3.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
## Digitalizacija
### Mogućnost: Plutajući vidžet za napredni unos uz pokazivač
Radi lakše upotrebe postojećih alatki napredne digitalizacije dodata je opcija plutajućeg prikaza trenutnih vrednosti rastojanja, ugla i x/y koordinata uz pokazivač miša.

![image20](images/entries/c0703ea4a49115bfb398d174aa727c7e0fc67240.gif)

Razvoj ove mogućnosti finansirao je [kanton Šafhauzen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Ovu mogućnost su razvili [Olivier Dalang i OPENGIS.ch](https://www.opengis.ch)
### Mogućnost: Uzastopno dodavanje temena na krajnjoj tački
U QGIS 3.0 omogućili smo produžavanje postojećeg linijskog objekta klikom na pokazatelj „+” na početku ili kraju linije pomoću alatke za čvorove. Verzija 3.8 proširuje ovu mogućnost dodavanjem više od jednog temena pomoću dugmeta „+”.

![image21](images/entries/a58caabea738a7e34529b9aeb2bb1d4cd307cf50.gif)

Razvoj ove mogućnosti finansirao je [kanton Šafhauzen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Ovu mogućnost su razvili [Olivier Dalang i OPENGIS.ch](https://www.opengis.ch)
### Mogućnost: Poboljšanja uređivača temena
U ovom izdanju uređivač temena pravilno povezuje *temena izabrana u prikazu karte* sa *temenima za ručno uređivanje koordinata u tabeli*.

![image22](images/entries/e518f5fc5b2decdbaba6272249cdfb3b6c2ad2fe.gif)

Razvoj ove mogućnosti finansirala je [švajcarska grupa korisnika QGIS-a](https://qgis.ch)

Ovu mogućnost je razvio [Denis Rouzaud, OPENGIS.ch](https://www.opengis.ch)
## Obrasci i vidžeti
### Mogućnost: Pregledanje liste objekata
| strelice omogućavaju pregledanje liste objekata u prikazu obrasca tabele atributa | trenutni uređivani objekat može se istaći, a prikaz karte automatski pomeriti ili zumirati
### Mogućnost: HTML vidžet obrasca
Zahvaljujući velikodušnom sponzorstvu A.R.P.A Piemonte, jedne od italijanskih regionalnih agencija za zaštitu životne sredine, razvili smo novi vidžet obrasca sa HTML sadržajem i pristupom vrednostima i izrazima objekta.

![image23](images/entries/3932162893e8bb8d20d284d7a99ead2de9dac601.gif)

Razvoj ove mogućnosti finansirao je [A.R.P.A. Piemonte](http://www.arpa.piemonte.it)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.itopen.it)
### Mogućnost: Prilagođena boja pozadine vidžeta obrasca
Zahvaljujući velikodušnom sponzorstvu A.R.P.A Piemonte, jedne od italijanskih regionalnih agencija za zaštitu životne sredine, konačno smo vas oslobodili jednoličnih sivih pozadina.

![image24](images/entries/8627ae1acd4ed30ae116e3b79679ecb5cad3241a.gif)

Razvoj ove mogućnosti finansirao je [A.R.P.A. Piemonte](http://www.arpa.piemonte.it)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.itopen.it)
### Mogućnost: Pregledanje objekata u prikazu obrasca tabele atributa
Dodali smo mogućnost pregledanja atributa objekata sloja. To **znatno** olakšava *upravljanje imovinom*! Možete:
1. Definisati filter
2. Pregledati sve odgovarajuće objekte
3. Proveriti i prilagoditi

Pri pregledanju možete i pomeriti i zumirati kartu na geometriju objekta ili istaći trenutni objekat.

Time se prethodni dodatak ItemBrowser zamenjuje odgovarajućom ugrađenom mogućnošću.

![image25](images/entries/f034aaf2a173be885b5f8fca36e3b577795ad1de.webp)

Razvoj ove mogućnosti finansirao je [regioDATA](https://www.regiodata-gmbh.de/)

Ovu mogućnost je razvio [Denis Rouzaud, OPENGIS.ch](https://www.opengis.ch)
## Обрада
### Mogućnost: Opcija „Sačuvaj stilove slojeva u GeoPackage” u algoritmu pakovanja slojeva
QGIS voli GeoPackage, pa ne čudi što svako novo izdanje unapređuje rad sa njim! U verziji 3.8 poboljšali smo algoritam obrade „Spakuj slojeve”, koji sada omogućava neposredno ugrađivanje trenutnih stilova u upakovane slojeve!

![image26](images/entries/ebabefc4ccc4b71dcffda0508834b709fddec635.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Analiza preklapanja
Ovaj novi algoritam obrade izračunava površinu i procenat ulaznih objekata koji se preklapaju sa objektima izabranih slojeva preklapanja. Izlaznom sloju dodaju se atributi ukupne površine preklapanja i procenta ulaznog objekta koji prekriva svaki izabrani sloj.

Ovo je čest GIS zadatak, ali ima mnogo zamki za neiskusne korisnike. Obim ručne obrade koji se obično koristi za ova izračunavanja često dovodi do grešaka i netačnih rezultata. Želimo što jednostavniju i pouzdaniju prostornu analizu, pa je analiza preklapanja ugrađena kao alatka koja obavlja zadatak u jednom koraku bez rizika od ljudske greške.

![image27](images/entries/d265fa2b9bab9184d25244f0cd8aececb5136e66.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Zaokruživanje vrednosti pri izdvajanju obuhvata sloja
Algoritmu obrade „Izdvoji obuhvat sloja” dodat je parametar za zaokruživanje koordinata graničnog pravougaonika na određeni interval. Pri zaokruživanju pravougaonik se samo proširuje, da bi uvek obuhvatio ulazni skup podataka: najmanje x i y koordinate zaokružuju se naniže, a najveće naviše.

![image28](images/entries/6b783ea6f8bb83c8f45844681ed7221126be4782.webp)

Ovu mogućnost je razvio Raymond Nijssen
### Mogućnost: Nove opcije automatskog popunjavanja grupne obrade
U QGIS 3.8 postojeće popunjavanje vrednosti naniže dvostrukim klikom na zaglavlje kolone premešteno je na novo dugme „Automatski popuni” u dijalogu grupne obrade. Tako je ova mogućnost mnogo uočljivija; verovatno mnogi korisnici nisu ni znali za tu praktičnu prečicu! Pored toga, dodato je MNOGO novih mogućnosti lakog popunjavanja grupne tabele, uključujući:
- Parametri fajla ili sloja sada se mogu grupno popuniti pretragom fajlova u direktorijumu prema obrascu imena, uključujući rekurzivnu pretragu! Treba da automatski pretvorite stotine shapefile fajlova iz skupa fascikli? Sada je to lako!
- Opciju dodavanja vrednosti izračunatih QGIS izrazom, koja omogućava složene opsege vrednosti, na primer od 100 do 1000 u koracima od 50
- Opciju „Izračunaj izrazom” za ažuriranje postojećih ćelija grupne tabele rezultatima QGIS izraza. Izrazi mogu koristiti druge vrednosti parametara ulaznog reda, pa je lako napraviti tačno željeno ime izlaznog fajla na osnovu ostalih kolona tog reda.

![image29](images/entries/e20e687223b884d70737f09130f0e9792974eed6.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Generisanje rasterskih XYZ pločica
Dodali smo potpuno novi algoritam za generisanje rasterskih XYZ pločica iz trenutnog QGIS projekta. Slike pločica mogu se čuvati kao pojedinačne slike u strukturi direktorijuma ili u jednom fajlu formata MBTiles.

![image30](images/entries/b9af6c101c6c22836c4dec3b78a6ce3d6b7e1bcd.webp)

Razvoj ove mogućnosti finansirali su Hansestadt Herford, SWK mbH, Datenbankgesellschaft mbH

Ovu mogućnost je razvio [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Mogućnost: Povratak OTB dobavljača
QGIS 3.8 vraća OTB dobavljača obrade, uklonjenog pri prelasku na QGIS 3.0. Ažuriran je da koristi sve nove pogodnosti obrade u QGIS-u 3 i ponovo je spreman za vaše potrebe analize snimaka!

(*OTB je spoljna zavisnost koju korisnici moraju ručno instalirati. Uputstva za instaliranje OTB-a dostupna su \`ovde \<https://gitlab.orfeo-toolbox.org/orfeotoolbox/qgis-otb-plugin#open-processing-settings\>\`\_\_*)

![image31](images/entries/77dfad7d869283213cfc54a96e5ced2ad69d259a.webp)

Ovu mogućnost je razvio Rashad Kanavath
### Mogućnost: Promenljive izraza modela
Uređivaču modela dodat je novi usidreni panel „Promenljive modela”, za pravljenje i zadavanje prilagođenih promenljivih izraza u modelima obrade. Dostupne su svuda gde se u modelu izračunavaju izrazi, pa se mogu koristiti kao ulazni parametri podređenih algoritama, u dinamičkim parametrima definisanim podacima i drugde.

Glavni primer primene su modeli koji koriste stalnu vrednost kroz više koraka, npr. \@target_resolution kao ciljnu rezoluciju rastera ili \@max_simplification kao vrednost pojednostavljivanja ulaznih objekata iz različitih izvora. Ranije je pri izmeni trebalo pronaći i zameniti te vrednosti na više mesta. Zamenom promenljivama u modelu ostaje samo jedno mesto za njihovo podešavanje!

Promenljive modela čuvaju se u samom modelu obrade i nisu dostupne van dijaloga dizajnera modela.

![image32](images/entries/dfd820ccdc499878a5d7c818f03cd2d586311945.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Poboljšan interfejs modelara
Grafički modelar obrade dobio je brojna poboljšanja upotrebe, uključujući
- Korisna objašnjenja pri prelasku pokazivača preko komponenti modela
- Isticanje algoritama i ulaza povezanih sa komponentama modela pri prelasku pokazivača preko njegovih delova, što znatno olakšava sagledavanje toka i veza u složenim modelima
- Prikaz tipa ulaznog parametra u naslovu dijaloga njegove definicije
- Mogućnost zadavanja tipa podataka brojčanih parametara, radi ograničavanja ulaza modela na cele brojeve

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Označavanje algoritama sa poznatim problemima
Spoljni algoritmi sa poznatim problemima sada se podrazumevano skrivaju iz alatki obrade, radi izbegavanja frustracije i obmanjujućih rezultata. Nova postavka opcija obrade omogućava njihov prikaz, ali uz ikonu upozorenja. Koristite ih na sopstvenu odgovornost!

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Algoritmi rasterskog logičkog ILI/I
U verziji 3.8 dodali smo algoritme za logičko ILI ili I nad skupom ulaznih rastera. Za I, ako svi ulazi imaju nenultu vrednost piksela, izlazni piksel postavlja se na 1, a inače na 0. Za ILI, ako BILO KOJI ulaz ima nenultu vrednost piksela, izlaz je 1, a inače 0.

Parametar referentnog sloja omogućava izbor postojećeg rastera kao reference pri pravljenju izlaza. Izlazni raster ima isti obuhvat, CRS i dimenzije piksela kao taj sloj.

Podrazumevano piksel bez podataka u BILO KOM ulaznom sloju daje piksel bez podataka u izlazu. Ako uključite „Tretiraj vrednosti bez podataka kao netačno”, takvi ulazi tretiraju se kao vrednost 0.

Ovi algoritmi znatno pojednostavljuju rastersku logiku bez složenosti rasterskog kalkulatora. Mogu se dinamički prilagoditi bilo kom broju ulaznih rastera, za razliku od kalkulatora, pa su mnogo fleksibilniji u modelima obrade.

Razvoj ove mogućnosti finansirao je SMEC/SJ

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Novi tipovi ulaznih parametara za rasporede za štampu i njihove stavke
Dodavanjem novih tipova parametara za rasporede za štampu i njihove stavke, QGIS 3.8 otvara sasvim novi prostor algoritama obrade nad rasporedima. Oni omogućavaju pravljenje algoritama i grafičkih modela koji pri izvršavanju traže od korisnika izbor rasporeda i/ili njegove stavke.

Razvoj ove mogućnosti finansirao je SMEC/SJ

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Novi tip parametra za razmere karte
Dodat je tip parametra posebno za razmere karte, QgsProcessingParameterScale. Vrednosti se preuzimaju pomoću self.parameterAsDouble, koji vraća imenilac razmere, u skladu sa ostalim delovima QGIS API-ja.

Parametri razmere prikazuju se standardnim QgsScaleWidget, koji sadrži padajuću listu unapred zadatih razmera i dugme za preuzimanje trenutne razmere karte. Novi tip omogućava algoritme i modele obrade koji traže izbor razmere pri izvršavanju.

Razvoj ove mogućnosti finansirao je SMEC/SJ

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Bolji rad sa parametrom tačke
Poboljšali smo rad algoritama sa ulaznim parametrom tačke. Pri izboru koordinate tačke sa karte sada se mogu koristiti QGIS alatke prijanjanja, tako da parametar tačno odgovara granici objekta.

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Novi algoritam „Obuhvat karte rasporeda za štampu u sloj”
Koristeći novi pristup rasporedima u obradi, dodali smo algoritam koji pravi poligonski sloj sa obuhvatom stavke karte rasporeda. Izlaz sadrži i korisne atribute veličine karte u jedinicama rasporeda, razmere i rotacije.

Ako ste želeli napredni pokazatelj pregleda, a ugrađene alatke rasporeda nisu bile dovoljne, ovaj algoritam je za vas!

![image33](images/entries/a10b7ebe75528742860a666be9de2d1365de3b73.webp)

Razvoj ove mogućnosti finansirao je SMEC/SJ

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Dodavanje X/Y polja sloju
Ovaj algoritam praktična je prečica za dodavanje X i Y polja, odnosno geografske širine i dužine, tačkastom sloju. X/Y vrednosti mogu se izračunati i u CRS-u različitom od sloja, na primer za geografske koordinate sloja sa projektovanim CRS-om.

![image34](images/entries/5633452beec85bb6486092463af4553c02aa6165.webp)

Razvoj ove mogućnosti finansirao je SMEC/SJ

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: Algoritam „Spoji atribute po najbližem”
Sada možete praviti spojeve po K najbližih suseda iz alatki obrade!

QGIS 3.8 donosi algoritam koji iz ulaznog vektorskog sloja pravi novi sloj sa dodatnim atributima u tabeli. Dodatni atributi i vrednosti preuzimaju se iz drugog vektorskog sloja, pronalaženjem najbližih objekata iz svakog sloja.

Podrazumevano se spaja samo jedan najbliži objekat, a opciono se može koristiti n najbližih suseda. Ako je zadato najveće rastojanje, spajaju se samo bliži objekti.

![image35](images/entries/f78e2f7a712f8a5cc1d5e9e20b4bb378598c1180.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
### Mogućnost: GRASS algoritam r.geomorphon
GRASS tim je intenzivno radio na novom modulu za analizu terena „r.geomorphon”. U verziji 3.8 njihov rad dostupan je kroz novu alatku obrade koja izračunava geomorfone, odnosno oblike terena, i pripadajuću geometriju pristupom mašinskog učenja.

![image36](images/entries/a0026a05eea40004dfd250cf1a2ff492fdeb1b58.webp)
### Mogućnost: GDAL algoritam pankromatskog izoštravanja
Još jedna spoljna alatka dodata u QGIS 3.8 alatke obrade jeste GDAL pankromatsko izoštravanje. Sada se ova brza i moćna alatka lako koristi u skriptama i modelima analize.

![image37](images/entries/35c02288524968f8ea021f9a64fcd64b9ec328f9.webp)

Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Novi parametar prefiksa polja za algoritme preklapanja
Parametar prefiksa polja sloja preklapanja dodat je sledećim algoritmima:
- algoritam preseka
- algoritam preseka linija
- algoritam simetrične razlike
- algoritam unije

To je korisno za izbegavanje proizvoljnog preimenovanja istoimenih polja pri spajanju slojeva.

Ovu mogućnost razvio je [Mathieu Pellerin](http://imhere-asia.com/)
## Претраживач
### Mogućnost: Neposredan pristup listovima XLSX/ODS fajlova
Panel pregledača u QGIS 3.8 sada prikazuje sve listove tabelarnih fajlova, poput Microsoft Excel i LibreOffice Calc dokumenata, u svom stablu fajlova.

![image38](images/entries/f311137d05c73b9ba673d6b68669b7117589dacd.webp)

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Опште
### Mogućnost: QGIS projekti unutar GeoPackage fajlova
Da li smo već rekli da QGIS voli GeoPackage? Treba još dokaza? U QGIS 3.8 dodali smo čuvanje QGIS projekata neposredno u GeoPackage fajlovima! Sada možete napraviti potpuno samostalan GeoPackage koji sadrži QGIS projekat I sve njegove podatke. Neka shapefile pokuša da nadmaši to!

![image39](images/entries/8750f1c2e3c3919926fd2cb97488da071f7efc85.webp)

Razvoj ove mogućnosti finansirao je [QCooperative](https://www.qcooperative.net)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.itopen.it)
### Mogućnost: Znatno bolja obrada transformacija koordinata
Zahvaljujući radu neumornih PROJ i GDAL timova, QGIS sada donosi velika poboljšanja geodetskih mogućnosti i transformacija! Najvažnije uključuju:
- PROJ baza CRS-ova sada popunjava QGIS liste izbora CRS-a, umesto ranije prilagođene baze. Time SVA odgovornost za definicije CRS-ova i njihovo ažuriranje prelazi tamo gde pripada, u biblioteku PROJ. Definicije će zato bolje odgovarati zvaničnim, a nove će stizati mnogo brže. Obrada projekcija takođe se potpuno usklađuje sa drugim geoprostornim alatkama otvorenog koda koje su prešle na najnoviji PROJ, poput GDAL 3.0.
- Sada se u potpunosti oslanjamo na odličnu PROJ logiku za izbor najbolje koordinatne operacije između para CRS-ova. Tako, između ostalog, pravilno podržavamo složene operacije kojima je potreban posredni geodetski datum, poput transformacija u koordinatne sisteme GDA2020 i iz njih.
- Umesto ranijeg QGIS pristupa transformacijama geodetskog datuma sa sopstvenom tabelom upotrebe fajlova mrežnog pomaka, sada ih određuje PROJ. To značajno menja interfejs kada korisnik ručno bira transformaciju između više ponuđenih: sada se prikazuje jednostavnija lista dostupnih i nedostupnih putanja.
- PROJ bazu koristimo i za liste dostupnih elipsoida pri izračunavanju rastojanja i površina. Time je izbor elipsoida znatno sređen i dodate su mnoge nove definicije.
- Obaveštavanje o problemima transformacija znatno je poboljšano. Korisnik se, na primer, upozorava kada postoji preciznija transformacija koja se ne može koristiti zbog nedostajućih .GSB fajlova mrežnog pomaka. Gde god je moguće, nude se neposredne veze za preuzimanje potrebnih fajlova. Cilj je obavestiti korisnike o mogućem poboljšanju umesto neprimetnog prelaska na manje preciznu opciju.
- Korisnici sada mogu staviti fajlove mrežnog pomaka u fasciklu „proj” svog QGIS korisničkog profila. Time ih mogu instalirati i koristiti u QGIS-u bez administratorskih prava.
- Završen je i projekat započet pre verzije 3.0, koji obezbeđuje pravilno uvažavanje projektnih postavki transformacione putanje SVUDA gde se transformišu koordinate. Time smo spremni i za sledeću fazu vremenski zasnovanih 4D transformacija, kada počnu da stižu 2020. i kasnije.

Mnogo toga omogućila su unapređenja osnovnih biblioteka PROJ i GDAL nastala kroz zajednički GDAL razvojni napor. Na strani QGIS-a to je bilo moguće ISKLJUČIVO zahvaljujući finansiranju australijskog ICSM-a.

Razvoj ove mogućnosti finansirao je [ICSM](https://www.icsm.gov.au/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Dobavljači podataka
### Mogućnost: Postgres dobavljač — podrška za generisane identitetske kolone
Ovu mogućnost je razvio jef-n
### Mogućnost: Podrška za liste teksta u kompatibilnim slojevima
QGIS 3.8 potpuno podržava slojeve na disku sa poljima liste teksta, omogućavajući korišćenje prilagodljivog QGIS rada sa tim tipovima polja.

Ovu mogućnost razvio je Mathieu Pellerin
### Mogućnost: Znatno bolji rad sa ArcGIS MapServer-om
Preradili smo ArcGIS MapServer dobavljača, uz značajna poboljšanja:
- Slojevi pločica sada se učitavaju postepeno, sa trenutnim povratnim informacijama
- Dobavljač je znatno optimizovan, pa je ponovno iscrtavanje karte mnogo brže
- MapServer slojevi sada pravilno uvažavaju postavke autentifikacije i HTTP referera.
- „Ugnežđeni” servisi ispravno se prikazuju u QGIS panelu pregledača
- ImageServer servisi mogu se dodavati ovim dobavljačem

Krajnji rezultat: MapServer slojevi sada u QGIS-u rade izuzetno glatko!

Ovu mogućnost su razvili Nyall Dawson (North Road) & Mathieu Pellerin (iMHere Asia)
### Mogućnost: SQL Server — obrada v2 geometrija, uključujući zakrivljene i Z/M geometrije
Dobre vesti za SQL Server korisnike: QGIS sada potpuno podržava zakrivljene tipove geometrije i druga geometrijska polja „verzije 2”!

U prethodnim verzijama QGIS-a SQL Server dobavljač obrađivao je samo geometrije verzije 1 i prikazivao samo pravolinijske tipove objekata. U verziji 3.8 dodata je potpuna podrška za geometrije verzije 2, uključujući tipove sa Z ili M vrednostima! Ispravljeno je i više poznatih problema sa tipovima polja geography.

Ovu mogućnost je razvio [Tamas Szekeres](https://github.com/szekerest)
### Mogućnost: WMS — jedan filter za više slojeva
Ponekad je pri slanju WMS zahteva potrebno definisati isti filter za svaki izabrani sloj, na primer pri pristupu korisničkim podacima. U prethodnim verzijama QGIS-a filter se morao zadati u formatu:

`&FILTER=layer1:"column1" = 'value1';layer2:"column1" = 'value1';layer3:"column1" = 'value1'`

U QGIS 3.8 to je pojednostavljeno i sada je dozvoljen format filtera:

`&FILTER=layer1,layer2,layer3:"column1" = 'value1'`

Razvoj ove mogućnosti finansirao je VEOLIA

Ovu mogućnost je razvio [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Mogućnost: Podrška za krive pri izvozu u DXF
Slojevi zakrivljenih geometrija sada se mogu izvoziti u DXF bez razlaganja objekata na segmente — nema više gubitka krivih!

![image41](images/entries/d0543abc36459754e4e3630e3703f0f1169ba7b3.webp)

Razvoj ove mogućnosti finansirao je [kanton Šafhauzen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Ovu mogućnost je razvio Jürgen Fischer u saradnji sa Matthiasom Kuhnom
## QGIS Server
### Mogućnost: Podešavanje veličine za GetLegendGraphics
| U ovom izdanju poboljšali smo način na koji legenda QGIS servera obrađuje veličinu simbola skaliranih u jedinicama karte. | Kada je moguće, server određuje veličinu legende prema prikazu karte i rezoluciji. Ako te informacije nisu dostupne u zahtevu GetLegend, sada se u projektu može zadati *podrazumevana razmera*, pa se simboli legende crtaju u veličini koju imaju pri toj razmeri.

Ovu mogućnost je razvio [David Signer, OPENGIS.ch](https://www.opengis.ch)
## Додаци
### Mogućnost: Podrška za zavisnosti dodataka
U QGIS 3.8 uvedena je dugo tražena mogućnost za autore dodataka: zadavanje zavisnosti dodatka.

Za dodavanje zavisnosti koristi se novo polje metapodataka „plugin_dependencies”. Format je lista imena dodataka nalik PIP formatu, razdvojena zarezima, uz opcionu verziju. Na primer:

`plugin_dependencies=GeoCoding,IPyConsole==1.9`

Gornji primer zahteva:
- Bilo koju verziju GeoCoding-a
- Verziju 1.9 dodatka IPyConsole

Pri instaliranju dodatka metapodaci se obrađuju i korisniku se prikazuje dijalog sa listom zavisnosti. Zatim može izabrati šta da uradi sa njima:
- Инсталирај
- Nadogradi/vrati na stariju verziju
- Ne radi ništa

![image40](images/entries/28da67ad96ccda7a8a64b261db17bf33be4b3f69.gif)

Razvoj ove mogućnosti finansirao je [GISCE TI](https://gisce.net/)

Ovu mogućnost je razvio [Alessandro Pasotti](http://www.itopen.it/)
## Mogućnosti programiranja
### Mogućnost: REGEXP SQL sintaksa za SpatiaLite dobavljača i Python veze
Omogućili smo REGEX u SpatiaLite dobavljaču, što je praktično pri postavljanju filtera! Ova sintaksa podržana je i kroz Python veze napravljene API-jem „spatialite_connection” iz Qgis.utils, pa se REGEXP može koristiti u SQL upitima u DB Manager-u.

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Pretraga najbližeg suseda u QgsSpatialIndex
Dodali smo API za preciznu pretragu najbližeg suseda između QgsGeometry objekata pomoću QgsSpatialIndex. U ranijim verzijama bile su moguće samo pretrage od tačke do geometrije. Sada se QgsSpatialIndex može bezbedno i precizno koristiti za najbliže susede između bilo kojih tipova geometrije.

Razvoj ove mogućnosti finansirao je [North Road](http://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| Rasterski kalkulator daje pogrešne rezultate | [#21405](https://issues.qgis.org/issues/21405) | ispravljeno na grani master |  |
| QGIS server zanemaruje prilagođeni redosled iscrtavanja pri učitavanju nadređene grupe | [#21917](https://issues.qgis.org/issues/21917) | [PR #9878](https://github.com/qgis/QGIS/pull/9878) | Готово |
| WMS klijent: GetFeatureInfo u JSON formatu ne prikazuje brojčane vrednosti atributa | [#21735](https://issues.qgis.org/issues/21735) | [PR #9879](https://github.com/qgis/QGIS/pull/9879) | Готово |
| Pad pri dodavanju novog polja u ShapeLayer | [#22100](https://issues.qgis.org/issues/22100) |  |  |
| Prioritet oznaka nije zasivljen kada su uključene postavke definisane podacima | [#22077](https://issues.qgis.org/issues/22077) | Неважеће |  |
| \$length vraća pogrešnu vrednost | [#22105](https://issues.qgis.org/issues/22105) | kod mene radi (i kod svih drugih) |  |
| Vidžet reference relacije daje pogrešan objekat pri identifikaciji na karti | [#22071](https://issues.qgis.org/issues/22071) |  |  |
| Uređivač karte: problem HTML atributa "href" u PDF izlazu | [#22075](https://issues.qgis.org/issues/22075) | neće biti ispravljeno |  |
| Problem pri izvozu rasterskog sloja u GeoPackage | [#20848](https://issues.qgis.org/issues/20848) | [PR #10036](https://github.com/qgis/QGIS/pull/10036) | Готово |
| Pravljenje novog vektorskog shapefile-a tipa POLYGON | [#22107](https://issues.qgis.org/issues/22107) | nekorektno |  |
| Python greška pri izvozu u PostgreSQL ako ime šeme sadrži veliko slovo | [#22035](https://issues.qgis.org/issues/22035) | [PR #10063](https://github.com/qgis/QGIS/pull/10063) |  |
| Vidžet reference relacije daje pogrešan objekat pri identifikaciji na karti | [#22071](https://issues.qgis.org/issues/22071) | [PR #10047](https://github.com/qgis/QGIS/pull/10047) | Готово |
| DB Manager uvozi pogrešne podatke | [#22033](https://issues.qgis.org/issues/22033) | [PR #10077](https://github.com/qgis/QGIS/pull/10077) | Готово |
| QGIS se ruši pri filtriranju sloja sa poljem priloga | [#21775](https://issues.qgis.org/issues/21775) | Ispravio Nyall |  |
| Rasterski kalkulator: abs() ne radi | [#29824](https://github.com/qgis/QGIS/issues/29824) | [PR #29965](https://github.com/qgis/QGIS/pull/29965) | Готово |
| Ispravna file URL veza ne radi u prozoru identifikacije | [#29879](https://github.com/qgis/QGIS/issues/29879) | [PR #29967](https://github.com/qgis/QGIS/pull/29967) | Готово |
| QgsProject.instance().clear() ruši QGIS kada je otvoren prozor dizajnera rasporeda | [#29821](https://github.com/qgis/QGIS/issues/29821) | [PR #29968](https://github.com/qgis/QGIS/pull/29968) | Готово |
| QGIS Server WFS DescribeFeatureType prijavljuje virtuelna polja dvostruke preciznosti kao celobrojna | [#29767](https://github.com/qgis/QGIS/issues/29767) | [PR #29970](https://github.com/qgis/QGIS/pull/29970) | Готово |
| QGIS se ruši pri izvozu šablona | [#29798](https://github.com/qgis/QGIS/issues/29798) | [PR #29981](https://github.com/qgis/QGIS/pull/29981) | Готово |
| Izvoz atlasa kao slike ne uspeva kada izraz imena fajla sadrži tačku | [#29980](https://github.com/qgis/QGIS/issues/29980) | [PR #29983](https://github.com/qgis/QGIS/pull/29983) | Готово |
| Dugmad za veličinu markera na kartici digitalizacije opštih podešavanja ne rade | [#29987](https://github.com/qgis/QGIS/issues/29987) | [PR #29991](https://github.com/qgis/QGIS/pull/29991) |  |
| Uređivač karte ruši QGIS pri kopiranju različitih elemenata rasporeda stranice | [#29747](https://github.com/qgis/QGIS/issues/29747) | [PR #30017](https://github.com/qgis/QGIS/pull/30017) | Treba uraditi |
| QGIS se ruši sa PostgreSQL pogledima | [#29673](https://github.com/qgis/QGIS/issues/29673) | nije moguće ponoviti problem niti tražiti povratne informacije |  |
| Pregledač — prečica fascikle „Početna fascikla projekta” ne pojavljuje se pri čuvanju novog projekta | [#29919](https://github.com/qgis/QGIS/issues/29919) | [PR #30025](https://github.com/qgis/QGIS/pull/30025) | Treba uraditi |
| Pad pri pozivanju QgsRasterHistogram.histogramVector | [#29700](https://github.com/qgis/QGIS/issues/29700) | [PR #30033](https://github.com/qgis/QGIS/pull/30033) | Готово |
| Ne nuditi „Uvezi postavke iz Qgis2?” ako takve postavke ne postoje | [#30082](https://github.com/qgis/QGIS/issues/30082) | [PR #30092](https://github.com/qgis/QGIS/pull/30092) | Готово |
| U GPKG-u uređivač upita sprečava automatsko generisanje nalepljenog objekta sa istim fid kao skriveni objekat | [#30062](https://github.com/qgis/QGIS/issues/30062) | [PR #30096](https://github.com/qgis/QGIS/pull/30096) | Treba uraditi |
| Prevlačenje GeoPackage-a iz sistema fajlova na kartu izostavlja vektorske slojeve i gubi imena rasterskih slojeva | [#30050](https://github.com/qgis/QGIS/issues/30050) | [PR #30098](https://github.com/qgis/QGIS/pull/30098) | Готово |
| Qgis se ruši pri pokušaju identifikacije sloja sa dupliranim poljima | [#29937](https://github.com/qgis/QGIS/issues/29937) | [PR #30100](https://github.com/qgis/QGIS/pull/30100) | Treba uraditi |
| Svojstva oznaka ne čuvaju se u fajlovima projekta (bafer teksta i pozadina) | [#29882](https://github.com/qgis/QGIS/issues/29882) | kod mene radi na release-3_4 i master |  |
| Čuvanje izmena sloja sa JSON poljem izaziva grešku | [#30131](https://github.com/qgis/QGIS/issues/30131) | [PR #30137](https://github.com/qgis/QGIS/pull/30137) | Rizično? |
| Postavke vidžeta veze vrednosti gube se pri uvozu fajla definicije sloja | [#30115](https://github.com/qgis/QGIS/issues/30115) | [PR #30151](https://github.com/qgis/QGIS/pull/30151) | Rizično? |
| Nije moguće dodati nove objekte u QGIS-u za PostGIS tabelu koja koristi sekvencu za gid. Tip podataka serial: 'integer overflow' | [#30041](https://github.com/qgis/QGIS/issues/30041) | [PR #30184](https://github.com/qgis/QGIS/pull/30184) | Готово |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://www.itopen.it/)
### Mogućnost: Ispravke grešaka koje je uradio Alexander Bruy
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| v.net.distance — kolona troška čvora | [#22013](https://issues.qgis.org/issues/22013) | [PR #10060](https://github.com/qgis/QGIS/pull/10060) | Готово |
| Pretvaranje shapefile-a u raster ne radi | [#21922](https://issues.qgis.org/issues/21922) |  |  |
| GRASS r.in.lidar.info: mogu se izabrati samo *.txt fajlovi umesto predviđenih *.las | [#21910](https://issues.qgis.org/issues/21910) | [PR #10061](https://github.com/qgis/QGIS/pull/10061) | Готово |
| SAGA OpenCV analiza slika | [#21746](https://issues.qgis.org/issues/21746) |  |  |
| SAGA alatka „saga split rgb bands” nije ni u jednoj SAGA grupi alatki | [#21849](https://issues.qgis.org/issues/21849) | [PR #10062](https://github.com/qgis/QGIS/pull/10062) | Готово |
| r.sun se ne može izvršiti jer poziva dve nekompatibilne opcije | [#21637](https://issues.qgis.org/issues/21637) | [PR #10074](https://github.com/qgis/QGIS/pull/10074) | Готово |
| i.segment (GRASS 7.4.2) daje samo raster kvaliteta, ali ne i segmentirani raster | [#20646](https://issues.qgis.org/issues/20646) | radi ispravno na master i 3.4 |  |
| Filter većine (SAGA) daje pogrešne rezultate ako je ulaz .tif | [#22118](https://issues.qgis.org/issues/22118) | nekorektno |  |
| Interfejs grupne obrade: nema načina za povratak | [#16893](https://issues.qgis.org/issues/16893) | [PR #10080](https://github.com/qgis/QGIS/pull/10080) | Готово |
| Greška preimenovanja PostGIS kolone u DB Manager-u | [#21425](https://issues.qgis.org/issues/21425) | [PR #10082](https://github.com/qgis/QGIS/pull/10082) | Nije potrebno |
| Prelamanje reči ne radi u opisnim prozorima karte | [#21388](https://issues.qgis.org/issues/21388) | [PR #10081](https://github.com/qgis/QGIS/pull/10081) | Готово |
| Stilovi sačuvani u QML fajlovima sa istim imenom kao sloj više se ne učitavaju automatski | [#21691](https://issues.qgis.org/issues/21691) | [PR #14660](https://github.com/qgis/QGIS/pull/14660) | Готово |
| QGIS 3.4.6 se srušio pri pokušaju klasifikovanja sloja | [#21693](https://issues.qgis.org/issues/21693) | [PR #29951](https://github.com/qgis/QGIS/pull/29951) | Готово |
| Fiksna tabela ne radi pod korisnički definisanim filterom (SAGA) | [#29999](https://github.com/qgis/QGIS/issues/29999) | [PR #30001](https://github.com/qgis/QGIS/pull/30001) | Готово |
| Verzionisanje u DB Manager-u: pogled \_current nema primarni ključ | [#25888](https://github.com/qgis/QGIS/issues/25888) | [PR #30045](https://github.com/qgis/QGIS/pull/30045) |  |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost je razvio [Alexander Bruy](https://bruy.me/)
### Mogućnost: Ispravke grešaka koje je uradio Victor Olaya
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| Iteriranje u obradi više ne radi | [#21524](https://issues.qgis.org/issues/21524) | [PR #10078](https://github.com/qgis/QGIS/pull/10078) |  |
| Greška tipa parametra u SAGA Gausovom filteru | [#21797](https://issues.qgis.org/issues/21797) | [Izmena](https://github.com/qgis/QGIS/commit/83e6dd3efe302de4749d68be23217d8dd4e667d2) |  |
| Matrica rastojanja ne zadržava tip podataka i preciznost ulaznog tačkastog sloja u linearnom obliku (N\*k x 3) | [#21501](https://issues.qgis.org/issues/21501) |  |  |
| Algoritam „Izgradi virtuelni vektor” sada ne uspeva u određenim slučajevima | [#21519](https://issues.qgis.org/issues/21519) | [PR #10083](https://github.com/qgis/QGIS/pull/10083) |  |
| SAGA rasterski kalkulator učitava više mreža nego što je izabrano kada se u XGRIDS zada SDAT | [#22131](https://issues.qgis.org/issues/22131) | [PR #10085](https://github.com/qgis/QGIS/pull/10085) |  |
| Izvoz izabranih objekata: generisani linijski sloj ne može se izabrati u grafičkom modelaru | [#21705](https://issues.qgis.org/issues/21705) | [PR #10093](https://github.com/qgis/QGIS/pull/10093) |  |
| Greška grupne obrade u r.mapcalc.simple | [#29822](https://github.com/qgis/QGIS/issues/29822) |  |  |
| Pomoć algoritama nije vidljiva u modelaru | [#21536](https://issues.qgis.org/issues/21536) |  |  |
| Ispravke grešaka grupnog interfejsa koje nisu povezane sa prijavama. To su regresije uvedene skorašnjim izmenama, pronađene pri radu na drugom problemu | [PR #29948](https://github.com/qgis/QGIS/pull/29948) |  |  |
|  | [PR #29950](https://github.com/qgis/QGIS/pull/29950) |  |  |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost razvio je Victor Olaya
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| ENVI drajver pri čitanju zanemaruje metapodatke „geo point” (GCP) | [#1528](https://github.com/OSGeo/gdal/issues/1528) | [Izmena](https://github.com/rouault/gdal/commit/f2f29cd3a7708a4a9553f127b2d19b3cd72f9180) |  |
| WFS GetFeature ne uspeva sa parametrom TypeNames | [#21768](https://issues.qgis.org/issues/21768) | [PR #29946](https://github.com/qgis/QGIS/pull/29946) | Готово |
| Nije moguće automatski učitati GPX fajl posle pravljenja u QGIS 3.4.7 i QGIS 3.6.2 | [#22005](https://issues.qgis.org/issues/22005) | [PR #29947](https://github.com/qgis/QGIS/pull/29947) | Готово |
| Nije moguće napraviti privremeni SpatiaLite keš | [#29819](https://github.com/qgis/QGIS/issues/29819) | [PR #29949](https://github.com/qgis/QGIS/pull/29949) | Готово |
| PostGIS zatvoreni krug u zakrivljenom poligonu ne prikazuje se | [#29895](https://github.com/qgis/QGIS/issues/29895) | [PR #30010](https://github.com/qgis/QGIS/pull/30010) | Готово |
| Ispravka GeoJSON izlaza za MultiPolygon/MultiSurface | [PR #30012](https://github.com/qgis/QGIS/pull/30012) | [PR #30012](https://github.com/qgis/QGIS/pull/30012) | Nije potrebno |
| Multipatch objekti više se ne prikazuju | [#29376](https://github.com/qgis/QGIS/issues/29376) | [PR #30024](https://github.com/qgis/QGIS/pull/30024) | Готово |
| Više problema i uzajamnih blokiranja sa WFS-om | [#29258](https://github.com/qgis/QGIS/issues/29258) | [PR #30026](https://github.com/qgis/QGIS/pull/30026) | Готово |
| WFS dobavljač: sprečavanje zaostalog dijaloga napretka preuzimanja | [PR #30039](https://github.com/qgis/QGIS/pull/30039) | [PR #30039](https://github.com/qgis/QGIS/pull/30039) | Готово |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost je razvio [Even Rouault](https://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Denis Rouzaud
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| Problemi sa ugrađenim slojevima | [#29678](https://github.com/qgis/QGIS/issues/29678) | [PR #9993](https://github.com/qgis/QGIS/pull/9993) and [PR #10004](https://github.com/qgis/QGIS/pull/10004) |  |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost je razvio [Denis Rouzaud](https://www.opengis.ch/)
### Mogućnost: Ispravke grešaka koje je uradio Peter Petrik
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| Uređivanje GeoPackage objekta sa razmacima u imenima polja može srušiti QGIS | [#29630](https://github.com/qgis/QGIS/issues/29630) | [PR #29997](https://github.com/qgis/QGIS/pull/29997) | Treba uraditi |
| Pad pri ažuriranju PG sloja | [#29814](https://github.com/qgis/QGIS/issues/29814) | duplikat | Није доступно |
| Nedostaje tip fajla XMDF u Madeira 3.4.5 | [#29381](https://github.com/qgis/QGIS/issues/29381) | nekorektno | Није доступно |
| Kalkulator mreže: pad pri kliku na dugme „Sva vremena izabranog skupa podataka” | [#30003](https://github.com/qgis/QGIS/issues/30003) | [PR #30005](https://github.com/qgis/QGIS/pull/30005) | Није доступно |
| Pad pri uređivanju polja | [#29200](https://github.com/qgis/QGIS/issues/29200) | nije moguće ponoviti problem | Није доступно |
| Zatvaranje uređivača temena ruši aplikaciju | [#30028](https://github.com/qgis/QGIS/issues/30028) | [PR #30030](https://github.com/qgis/QGIS/pull/30030) | Treba uraditi |
| Pad izdvojenog 3D prikaza \[macOS\] | [#29169](https://github.com/qgis/QGIS/issues/29169) | nije moguće ponoviti problem |  |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost je razvio [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Mogućnost: Ispravke grešaka koje je uradio Loïc Bartoletti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Prenošenje izmene u verziju 3.4 (GitHub) |
| --- | --- | --- | --- |
| Nema prijanjanja pri izboru tačke rotacije | [#29706](https://github.com/qgis/QGIS/issues/29706) | duplikat / nije greška |  |
| Padovi pri radu sa pomoćnim skladištem oznaka i podacima definisanim vrednostima | [#30078](https://github.com/qgis/QGIS/issues/30078) | nije moguće ponoviti problem |  |
| Poboljšanje napredne digitalizacije po uglu | [#30133](https://github.com/qgis/QGIS/issues/30133) | nije greška |  |
| Ispravka preoblikovanja za prijanjajuću tačku sa Z vrednošću | [PR #30108](https://github.com/qgis/QGIS/pull/30108) |  |  |

Razvoj ove mogućnosti finansirali su [donatori i sponzori QGIS.ORG-a](https://www.qgis.org/)

Ovu mogućnost je razvio [Loïc Bartoletti](https://oslandia.com/en/)

{{<content-end >}}
