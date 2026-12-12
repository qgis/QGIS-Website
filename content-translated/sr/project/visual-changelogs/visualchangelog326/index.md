---
HasBanner: false
draft: false
releaseDate: '2022-06-17'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 3.26
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 3.26{#changelog326 }
![image1](images/projects/916ce336f8f5939eb158506ea38290af6f1ce0f0.png)

Datum objavljivanja: 2022-06-17

Bogato izdanje QGIS 3.26 Buenos Aires donosi brojna unapređenja naprednih osnovnih funkcija: 3D mogućnosti, alatki oblaka tačaka i novi okvir za crtanje preseka i visinskih profila. Novi okvir koristi izvorno QGIS iscrtavanje sa svim poznatim stilovima, simbolikom i svojstvima definisanim podacima!

Brz pregled novina pogledajte na YouTube-u: <https://youtu.be/pZmrw_zR7sA>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/pZmrw_zR7sA" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Zajednica je aktivna u grupnom finansiranju i [otvorenim danima](https://github.com/qgis/QGIS/wiki#qgis-open-day). Rast [STAC ekosistema](https://medium.com/radiant-earth-insights/stac-updates-february-2022-e02a194861e) podstakao je saradnju ustanova i rezultate poput [STAC pregledača za QGIS](https://stac-utils.github.io/qgis-stac-plugin/), koji olakšava izradu [rasterskih mozaika](https://www.youtube.com/watch?v=se2Xd7CKhHg) iz podataka posmatranja Zemlje otvorenim softverom i podacima. Novi [mrežni analitički panel](https://blog.qgis.org/2022/06/16/qgis-userbase-analytics/) prikuplja informacije iz QGIS izvora vesti o tome gde i kako se koristi, pružajući dragocene uvide programerima i zajednici.

Zahvaljujemo programerima, autorima dokumentacije, testerima i svima koji dobrovoljno ulažu vreme i trud ili ih finansiraju. QGIS zajednica vam želi prijatan rad! Ako želite da doprinesete vremenom, novcem ili drugačije, posetite [QGIS.ORG](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i članovi pokrovitelji. Aktuelni spisak priloga nalazi se na [listi donatora](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Za zvanično članstvo pogledajte stranicu pokrovitelja. Sponzorisanje finansira sastanke programera, infrastrukturu i ispravke grešaka. Potpun spisak sponzora je u nastavku — veliko hvala svima!

{{<fund type="active" >}}

QGIS je slobodan softver i korišćenje se ne mora plaćati. Podstičemo sve da ga koriste bez obzira na finansijski ili društveni položaj, jer prostorne alatke za odlučivanje doprinose boljem društvu za sve.

{{<table-of-contents >}}
## Promene koje narušavaju kompatibilnost
### Mogućnost: Uklonjena DB2 podrška
DB2 dobavljač više izdanja je bio zastareo i skriven iz interfejsa. Pošto se nisu javili održavaoci, uklonjen je i više nije dostupan.
## Алати карте
### Mogućnost: Izbor svih objekata prema atributu u rezultatima identifikacije
Kontekstni meni vrednosti atributa rezultata identifikacije sada brzo bira sve objekte sloja sa istom vrednošću.

![image3](images/entries/d2f2d4bf5b05b7e21aa6ff0957ad8be8ccda082f.gif)

Razvoj ove mogućnosti finansirao je [Camptocamp](https://www.camptocamp.com)

Ovu mogućnost je razvio [Ismail Sunni](https://github.com/ismailsunni)
## Korisnički interfejs
### Mogućnost: Redosled koordinata prema CRS-u
QGIS sada prikazuje koordinate na statusnoj traci i u identifikaciji pravilnim redosledom za CRS projekta. Svojstva projekta nude i ručno zadavanje x/y ili y/x.

Geografski CRS poput EPSG:4326 zato prikazuje geografsku širinu pa dužinu, osim kada CRS izvorno ima drugačiji redosled.

![image4](images/entries/7dada94231069c7f647d9a4a239d57506ad14bfd.gif)

Razvoj ove mogućnosti finansirao je SevenCs GmbH

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Izbor objekata iz simbola zasnovanih na izrazima
Kontekstni meni simbola klase legende ima radnju „Izaberi objekte”, za brz izbor pripadajućih objekata kategorisanih, stepenovanih i iscrtavača prema pravilima.

![image5](images/entries/965a5e626ced053fd00fc33288c17330b7f920a0.gif)

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Kopiranje vrednosti pregleda izraza u ostavu
Novo dugme uređivača izraza kopira vrednost pregleda u ostavu.

![image6](images/entries/0ecfdc2b0f6dae82ab5650f4d1d97d37df33aee4.gif)

Razvoj ove mogućnosti finansirao je [Camptocamp](https://www.camptocamp.com/)

Ovu mogućnost je razvio [Ismail Sunni](https://github.com/ismailsunni)
### Mogućnost: Usklađivanje panela statistike sa izborom sloja
Opcija „Uskladi sa sadržajem” automatski povezuje panel statistike sa spiskom slojeva, tako da prikazana statistika odgovara aktivnom sloju.

Poslednji izraz proračuna pamti se zasebno za svaki sloj.

![image7](images/entries/0075fa6cc3b8410072eeec8bb43ac4cef4c38e61.webp)

Ovu mogućnost je razvio [Jacky Volpes](https://github.com/Djedouas)
### Mogućnost: Točkić miša za dugmad boje i simbola
Točkić iznad sloja simbola sada menja stilski atribut, radi bržeg prilagođavanja simbolike. Ponašanje zavisi od izabrane kontrole.
- Za markere menja se veličina
- Za linije menja se širina

Točkić iznad simbola boje povećava ili smanjuje neprozirnost.

![image8](images/entries/ab668355973259b389bd2623c4b1ba01b5e8f237.gif)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
## Pristupačnost
### Mogućnost: Horizontalno pomeranje tabele sa Shift i točkićem
Tabela atributa sada se horizontalno pomera kombinacijom Shift i točkića miša umesto vertikalno.

Ponašanje je kao u LibreOffice-u i korisno za miševe bez horizontalnog točkića.

![image9](images/entries/7bf2a8d0d0500149ed7b1cb5edb22b8cd6258c86.gif)

Razvoj ove mogućnosti finansirao je grad Canning

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
## Симбологија
### Mogućnost: Novi animirani marker
Novi marker iscrtava tačke animiranim gif, webp ili mng datotekama. Podešavaju se putanja, veličina, ugao i broj kadrova u sekundi.

Animirani simboli obrađuju se na dva načina.
- Ako karta NIJE animacija, odnosno običan je projekat, kadar zavisi samo od trenutne vremenske oznake.
- Ako je karta animirana, kadar markera zavisi od kadra i brzine animacije. U animacionom režimu vremenskog kontrolera markeri prate pauzu i napredovanje. To važi i za izvoz animacije i dodatke koji izričito zadaju brzinu i tekući kadar.

![image10](images/entries/e5330839c8c13220ccbbb2ea1c5fc556548a21be.gif)

Razvoj ove mogućnosti finansirao je [North Road Consulting](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Animiranje bilo kog simbola
Nova „Podešavanja animacije” u naprednom meniju vidžeta simbola označavaju simbol kao animiran.

Panel uključuje animaciju i brzinu ponovnog iscrtavanja. Promenljiva \@symbol_frame tada se može koristiti u svakom svojstvu definisanom podacima radi njegovog animiranja.

Na primer, sledeći izraz rotacije okreće simbol kroz vreme, brzinom određenom učestalošću osvežavanja.

    @symbol_frame % 360
    
![image11](images/entries/c5c8938147137d9264d57a56c00548cc535cdaa2.gif)

Razvoj ove mogućnosti finansirao je [North Road Consulting](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Nova klasifikacija fiksnim intervalom
Korisnici prave stepenovane klase prema širini intervala, umesto ukupnog broja klasa.

![image13](images/entries/5f4efe2866e8ba166c3948fb22946ec1ed3fa02b.gif)

Razvoj ove mogućnosti finansirao je [SLYR](https://north-road.com/slyr/)

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Ukupna dužina prilagođene šare crtica
Panel prilagođene šare sada prikazuje ukupnu dužinu radi lakšeg usklađivanja sa drugim delovima simbola.

![image14](images/entries/201cc3be8689d55102c675c4af0ffdf4204c2a2b.webp)

Razvoj ove mogućnosti finansirao je [North Road Consulting](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Izbor kategorija stila pri čuvanju u bazi
QGIS čuva stilove sloja u izvornoj ili lokalnoj bazi i koristi ih kao podrazumevane ili kroz upravljač stilovima.

Ranije su se čuvale sve kategorije. Sada korisnik bira pojedinačne kategorije, uz fleksibilnost ranije dostupnu samo u QML i SLD formatima.

![image15](images/entries/0bd238b2326485fe91d8dd6f2aa8956e5534a5e3.webp)

Ovu mogućnost je razvio [Jacky Volpes](https://github.com/Djedouas)
## Postavljanje oznaka
### Mogućnost: Tip oslonca linije definisan podacima
Omogućava izbor tipa oslonca „hint” ili „strict” podacima.

Razvoj ove mogućnosti finansirao je grad Freiburg im Breisgau

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Položaj oslonca oznake prema tekstu
Kontrola određuje koji deo teksta linijske oznake, početak, sredina ili kraj, odgovara osloncu. Time se precizno usklađuje, na primer, kraj oznake sa tačkom na liniji.

Ranije se tekst uvek centrirao na oslonac, osim zakrivljenih oznaka čiji je početak određivao orijentaciju.

Nova opcija „Prati položaj” automatski bira poravnanje prema mestu oznake na liniji:
- Blizu početka linije, 0–25%, oslonac je **početak** teksta
- Blizu kraja, 75–100%, oslonac je **kraj** teksta
- Između 25 i 75% oslonac je **sredina** teksta

Razvoj ove mogućnosti finansirao je grad Freiburg im Breisgau

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com/slyr/)
### Mogućnost: Interaktivno pomeranje zakrivljenih oznaka duž linije
Položaj zakrivljenog teksta sada se menja alatkom „Pomeri oznake”.

![image16](images/entries/31ad531d280be178c752850a8860a95f2b8c3bf2.gif)

Razvoj ove mogućnosti finansirao je grad Freiburg im Breisgau

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Приказивање
### Mogućnost: Preuzorkovanje WMS dobavljača
Posle pretvaranja WMS pločica u visine uvedenog u 3.24, nove metode preuzorkovanja smanjuju artefakte WMS DEM-a, poput pikselizacije senčenog reljefa.

![image17](images/entries/60b9ae3354e9c6e2086986aee3b0828dc738187f.gif)

Razvoj ove mogućnosti finansirao je [Maptiler](https://www.maptiler.com/)

Ovu mogućnost je razvio [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Mogućnost: Vektorizacija selektivnog maskiranja
Selektivno maskiranje iz [verzije 3.12](https://changelog.qgis.org/en/qgis/version/3.12/#selective-masking) oslanjalo se na rasterizaciju i nije odgovaralo nekim kartografskim poslovima.

Dugo očekivana promena vektorizuje odgovarajuće maskirane i isečene objekte gde god je moguće, dajući kvalitetan SVG i PDF izlaz karata sa maskama.

Realizovano prema [QEP 186](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/186).

![image18](images/entries/c717fac5bdd68a9f803738c77a5637fc070823e0.webp)

Ovu mogućnost je razvio [Julien Cabieces](https://github.com/troopa81)
## 3D mogućnosti
### Mogućnost: Providnost 3D Phong materijala
Podržava poluprovidne objekte u 3D. Vidžet Phong materijala ima klizač neprozirnosti, podrazumevano 100%, odnosno potpuno neproziran.

![image19](images/entries/38a2c9b60971a3056d2749373b2153e59eb0b3e1.webp)

Razvoj ove mogućnosti finansirala je [švedska grupa korisnika QGIS-a.](https://www.qgis.se/)

Ovu mogućnost je razvio [Lutra Consulting (Nedjima Belgacem)](http://www.lutraconsulting.co.uk)
### Mogućnost: 3D karte nasleđuju teren projekta
Nova 3D karta podrazumevano koristi podešavanja terena projekta. To olakšava izradu i uklanjanje 3D prikaza bez ponovnog podešavanja.

Razvoj je finansiran [grupnim finansiranjem unapređenja rastera i oblaka tačaka](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Usklađivanje 2D i 3D kretanja
Novo podešavanje 3D okvira automatski usklađuje obuhvat glavne 2D karte i 3D prikaz prema opcijama:
- Opcija 1: pomeranje 3D kamere postavlja obuhvat 2D karte na posmatrano područje
- Opcija 2: promena položaja 2D karte pomera 3D kameru tako da odozgo, nadirno, gleda približno isti obuhvat
- Opcija 3: trapez vidnog polja 3D okvira iscrtava se na 2D karti

Radnje omogućavaju brzo uključivanje i isključivanje opcija.

![image20](images/entries/9438a5861c6891d7123bdba4918fd4cd9da82343.webp)

Razvoj je finansiran [grupnim finansiranjem unapređenja rastera i oblaka tačaka](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Ovu mogućnost je razvio [Lutra Consulting (Nedjima Belgacem)](http://www.lutraconsulting.co.uk)
### Mogućnost: 3D ose u pregledniku
Prikaz 3D osa olakšava orijentaciju u odnosu na podatke.

Dodatne kontrole i opcije obuhvataju:
- Ose X/Y/Z ili sever/istok/jug/zapad prema CRS-u okvira
- Kocku sa označenim stranama umesto strelica osa

![image21](images/entries/bc7d732eed29aa4c9cd5a3888d2b80262960f41a.gif)

Ovu mogućnost je razvio [benoitdm-oslandia](https://github.com/benoitdm-oslandia)
## Oblaci tačaka
### Mogućnost: Triangulacija oblaka tačaka u 3D
Oblaci tačaka sada se u 3D prikazuju kao puna površina dobijena 2.5D triangulacijom.

Triangulacija se uključuje u 3D stilovima, uz izuzimanje trouglova čija širina ili visina prelazi zadate granice.

Dostupna je za sve 3D stilove oblaka tačaka: jednu boju, preliv, klasifikaciju i RGB.

![image22](images/entries/4b103066398ae065f4e3eb1e898356fceda8ef1d.webp)

Ovu mogućnost je razvio [Vincent Cloarec](https://github.com/vcloarec)
### Mogućnost: Podrška za COPC oblake tačaka
QGIS čita Cloud Optimized Point Clouds iz lokalnih i udaljenih izvora.

Više o COPC formatu: <https://copc.io/>.

Razvoj je finansiran [grupnim finansiranjem unapređenja rastera i oblaka tačaka](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Ovu mogućnost je razvio [Lutra Consulting (Nedjima Belgacem)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Filtriranje oblaka tačaka
Oblaci tačaka dobili su filtriranje i grafički alat za upite. Izrazima se uslovno prikazuju tačke u 2D i 3D prema xyz i/ili LAS atributima.

![image23](images/entries/a86ac2e8e5f5f1dbdc9630e2b71d4e62686362d9.webp)

Razvoj je finansiran [grupnim finansiranjem unapređenja rastera i oblaka tačaka](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Ovu mogućnost je razvio [Lutra Consulting (Stefanos Natsis)](http://www.lutraconsulting.co.uk)
### Mogućnost: Usklađivanje stila oblaka tačaka
Novi 3D stil „Prati 2D iscrtavač” automatski usklađuje simboliku 3D oblaka sa svakom promenom njegovog 2D stila.

![image12](images/entries/9fde94a418b67018b72ad7d0e71c01cf9bc19afa.webp)

Razvoj je finansiran [grupnim finansiranjem unapređenja rastera i oblaka tačaka](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Ovu mogućnost je razvio [Lutra Consulting (Stefanos Natsis)](http://www.lutraconsulting.co.uk)
### Mogućnost: Unapređen klasifikovani iscrtavač
Klasifikovani iscrtavač oblaka tačaka sada:
- Prikazuje samo klase prisutne u podacima i nestandardne klase umesto fiksnog spiska
- Prikazuje procenat tačaka svake klase
- Radi i za druge atribute: broj povratka, broj povrataka, izvor tačke i još neke klase

![image55](images/entries/74d4c97f9c4d402e928893c88f331e9.webp)

Razvoj je finansiran [grupnim finansiranjem unapređenja rastera i oblaka tačaka](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Ovu mogućnost je razvio [Lutra Consulting (Stefanos Natsis)](http://www.lutraconsulting.co.uk)
## Rasporedi za štampu
### Mogućnost: Font uslovnih stilova sloja u tabelama rasporeda
Pored boje teksta i pozadine, pravila uslovnog stilizovanja sada prenose porodicu fonta, podebljanje, kurziv, precrtavanje i podvlačenje u tabele atributa rasporeda.

![image24](images/entries/a15e95f80ef5f86dd2de37e4e1642984db89f8a9.gif)

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Svojstva razmernika definisana podacima
Stavka razmernika dobila je definisanje podacima. Korisno je kada objekat atlasa sadrži razmeru kao polje: osim karte, sada i svojstva razmernika mogu pratiti taj objekat. Realizuje #48084.

![image56](images/entries/d3e680f3e4facc9078e4755045152d57f7dc680f.webp)

Ovu mogućnost je razvio [Ethan Snyder](https://github.com/esnyder-rve)
## Izrazi
### Mogućnost: Operatori između i nije između
Izrazi sada podržavaju SQL operatore `BETWEEN` i `NOT BETWEEN`.

![image25](images/entries/01fbc5c6454d48b126daa9597332ca8e94811608.gif)

Razvoj ove mogućnosti finansirao je kanton Zoloturn

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Statična promenljiva nadređenog u agregatnim izrazima
Ranije parametri nadređenog objekta nisu prosleđivani kao statične promenljive, pa agregatne izraze nije mogao izvršavati dobavljač poput PostgreSQL-a. Promena znatno ubrzava brojne agregacije. Na primer:

`IF(aggregate(layer:='parks',aggregate:='count', expression:= 't_id', filter:=intersects( $geometry, geometry(@parent))) < 1, 'FALSE', 'TRUE')`

Filter `intersects( $geometry, geometry(@parent))` izvršavaće se neposredno kod dobavljača.

Razvoj ove mogućnosti finansirao je [Amt für Geoinformation Kanton Schaffhausen](https://agi.sh.ch)

Ovu mogućnost je razvio [David Signer](https://github.com/signedav)
## Digitalizacija
### Mogućnost: Isključivanje automatskog otvaranja panela temena
Panel temena ima novo polje „Automatski otvori tabelu”, podrazumevano uključeno, sa dosadašnjim ponašanjem.

Isključivanjem panel više ne otvara i zatvara sebe, već radi kao ostali QGIS paneli.

Korisno je kada:
- Korisnik uređuje preko celog ekrana sa skrivenim panelima i ne želi automatsko pojavljivanje uređivača temena
- Korisnik ima pažljivo raspoređene i grupisane panele, koje pojavljivanje i nestajanje uređivača remeti

Kada je automatsko otvaranje isključeno, zatvoren panel ne pojavljuje se pri izboru alatke temena. Otvara se kroz Prikaz - Paneli, desnim klikom na traku ili novom radnjom „Prikaži uređivač temena” u padajućem meniju dugmeta.

![image26](images/entries/b8569c513e1dffa0fabb253e8074588d44cce5eb.gif)

Razvoj ove mogućnosti finansirao je SevenCs GmbH

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Alatke oblika uključene u digitalizaciju objekata
Alatke oblika proširene su i objedinjene sa digitalizacijom, radi korišćenja oblika pri unosu.

Podržana je digitalizacija:
- Pravih segmenata
- Kružnih nizova
- Neprekidnim crtanjem
- Облици

Dodavanje dela, prstena i druge operacije sada se kombinuju sa oblicima. Na primer, kružni niz ili pravougaonik mogu napraviti prsten u postojećem poligonu.

Zahtevalo je veliku preradu i prenos koda iz `QgsMapToolDigitizeFeature` u `QgsMapToolCapture`.

![image27](images/entries/c0a8faef50107305ea8a04e92f68f9d7518507ff.gif)

Ovu mogućnost je razvio [Denis Rouzaud](https://github.com/3nids)
### Mogućnost: Nova ograničenja napredne digitalizacije
Panel ima dva opciona blaga ograničenja, vođice za unos položaja prema postojećim objektima:
- **Produžetak linije**: prati produžetak segmenta prema orijentaciji izabranog temena
- **Xy teme**: vodi horizontalno ili vertikalno upravno na postojeće teme.

![image28](images/entries/4a68cb3c6e9a4f55c5f95ca4b827405ce0aed526.gif)

Razvoj ove mogućnosti finansirala je Métropole Européenne de Lille \@Jean-Roc

Ovu mogućnost je razvio [Antoine Facchini](https://github.com/Koyaani)
## Upravljanje podacima
### Mogućnost: Polje pretrage pravila vektorskih pločica i oznaka
Pravila se filtriraju po delu oznake, sloja ili izraza filtera, radi bržeg pronalaženja u složenim stilovima.

![image29](images/entries/1cb1d1557bac8d4552a3ef617a27e0fcf9c082ff.gif)

Razvoj ove mogućnosti finansirao je [North Road Consulting](https://north-road.com)

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Korisnički nazivi polja pri izvozu
Pri izvozu slojeva korisnici mogu promeniti izlazne nazive polja.

Interfejs polja izvoznog dijaloga sadrži:
- Novu kolonu naziva za izvoz
- Polje za automatsko generisanje aliasa ili vraćanje izvornih naziva
- Delimično označeno stanje polja kada korisnik izmeni nazive

![image30](images/entries/77669a9cc8355f9fae0e331a28de7ace46e730d6.gif)

Razvoj ove mogućnosti finansirala je švajcarska grupa korisnika QGIS-a

Ovu mogućnost je razvio [Damiano Lombardi](https://github.com/domi4484)
### Mogućnost: Georeferenciranje vektorskih slojeva
Georeferencer sada interaktivno georeferencira vektorske slojeve bez prostorne reference ili menja postojeću, slično rasterima. Obrada se izvršava kao zadatak, pa QGIS ostaje odzivan i za velike skupove.

Zasnovano na [#41386](https://github.com/qgis/QGIS/pull/41386)

![image31](images/entries/b6e89fcd31aec118497af05f94586d2bbf6f4491.gif)

Razvoj ove mogućnosti finansirala je danska grupa korisnika QGIS-a

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Upravljanje domenima polja u pregledaču
Novi API upravlja domenima polja kroz veze baza, a funkcionalnost je dostupna u panelu pregledača.

Trenutno samo za GeoPackage, uz mogućnost buduće podrške drugih dobavljača.

Mogu se izrađivati domeni i dodeljivati poljima GeoPackage tabela.

![image32](images/entries/e5f0feb4e3c4d925c98336d8938170ac9bb9fc1c.gif)

Razvoj ove mogućnosti finansirala je pokrajina Gelderland

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Transakciono uređivanje sa baferom
U ovom režimu svi slojevi ulaze u uređivanje istovremeno, a izmene se čuvaju u lokalnom baferu. Čuvaju se u jednoj transakciji za sve slojeve po dobavljaču.

Režim je hibrid lokalnih bafera i transakcionog uređivanja, prema [QEP 203](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/203).

![image33](images/entries/c7c3eea32a0cf34a07a9325fd87fdefcf8afb280.webp)

Razvoj ove mogućnosti finansirao je kanton Glarus

Ovu mogućnost je razvio [Damiano Lombardi](https://github.com/domi4484)
## Obrasci i vidžeti
### Mogućnost: Pristup obrascu u Python radnjama obrasca
Instanca obrasca, objekat `QgsAttributeForm`, sada je dostupna Python API-ju radnji obrazaca sa prevlačenjem.

Korisnici mogu upućivati na tekući obrazac i menjati njegove vrednosti, na primer resetovati podrazumevane ili primeniti korisničke pripremljene vrednosti.

Realizovano prema [QEP 251](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/251)

![image34](images/entries/8f71244038218dae15182ee507699de0050b405d.gif)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Prilagođavanje fonta i boje oznaka obrazaca sa prevlačenjem
Font i boja oznaka obrasca i naslova grupa i kartica sada se prilagođavaju u uređivaču sa prevlačenjem.

![image35](images/entries/df03bff457eac65712cad54d0acee177526a3f13.webp)

Razvoj ove mogućnosti finansirala je ARPA Piemonte

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Sklapanje grupe obrasca izrazom
Nove opcije grupa obrazaca sa prevlačenjem određuju izrazom da li je grupa sklopljena.

![image36](images/entries/d601af9dff97189a63c0c9d7125ad9d50de3ff66.webp)

Razvoj ove mogućnosti finansirala je ARPA Piemonte

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Alatke za analizu
### Mogućnost: Zadržavanje odvojenih objekata u algoritmu rastapanja
Nova opcija rastapanja izvozi objekte i delove koji se ne preklapaju niti dodiruju kao zasebne objekte, umesto delova jednog višedelnog objekta. Olakšava jednostavno agregatno rastapanje jedne klase.

![image37](images/entries/350b223b3d7b647643338f57158c2b139df11f87.webp)

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
## Обрада
### Mogućnost: Alatka modela za ispis poruke
Novi algoritam ispisuje dodatne informacije u dnevnik modela, umesto zloupotrebe grešaka i upozorenja, uz precizniju kontrolu nivoa dnevnika.

![image38](images/entries/e2433bb4fe23b076129ea4accd516e3b7939d64f.gif)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
### Mogućnost: Koraci grupne obrade kao zadaci
Pojedinačni koraci grupne obrade sada rade kao zasebni zadaci gde je moguće. I dalje su uzastopni, ali interfejs ostaje odzivan, uz prekidanje i izveštavanje o napretku.

Razvoj ove mogućnosti finansirao je NRCan, ugovor #3000739399

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Izvršavanje algoritama modela u pozadini
Grafički modeli ranije su morali raditi u glavnoj niti. Sada se mogu bezbedno izvršavati u pozadinskim zadacima.

Razvoj ove mogućnosti finansirao je NRCan, ugovor #3000739399

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Primeri u pomoći grafičkog modela
Uređivač pomoći dobio je odeljak „Primeri” za korisničke primere upotrebe modela.

qgis_process sada prikazuje poučniju pomoć modela, uključujući zadate primere.

![image39](images/entries/64e788f716481fbb085a0ba70e8cc4f2333ad744.gif)

Razvoj ove mogućnosti finansirao je NRCan, ugovor #3000739399

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Više ulaznih slojeva preklapanja
Nove alatke preseka, unije i razlike podržavaju više slojeva preklapanja. Korisnik bira redosled, a rezultat rada dva sloja postaje ulaz iste operacije sa sledećim.

Korisno je za modele sa ograničenim iteracijama ili petljama i druge slične slučajeve.

![image40](images/entries/419403e295be2748e89100cb31117685b151e409.webp)

Ovu mogućnost je razvio [Alexander Bruy](https://github.com/alexbruy)
## Opcije aplikacije i projekta
### Mogućnost: Okvir svojstava visine projekta
Visina i teren sada se podešavaju na nivou projekta u svojstvima, kartica Teren, prema [QEP 246](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/246), radi novih visinskih profila.

Okvir pruža podešavanja:
- **Ravnog terena**, sa zadatom visinom
- **DEM-a (rasterski sloj)**, sa izvorom, vertikalnom razmerom i pomerajem
- **Mreže**, sa izvornim mrežastim slojem, vertikalnom razmerom i pomerajem

![image41](images/entries/c58fa193b00b77b743b17b9ef50336f1b13d1b9f.webp)

Razvoj je finansiran [grupnim finansiranjem unapređenja rastera i oblaka tačaka](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Čuvanje stanja interfejsa u projektima
Opcija „Pamti prozore i panele tabela atributa između sesija” čuva otvorene tabele u projektu i odmah ih vraća pri učitavanju.

Olakšava rad kada su tabele posebno podešene i ponovno podešavanje predstavlja teškoću.

![image42](images/entries/a9b8aad7c60417bb1d7a811da40af7a1b763efbe.gif)

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Čuvanje stanja uređivanja slojeva
Opcija svojstava „Pamti status uređivanja slojeva između sesija” čuva koji slojevi se uređuju i pri vraćanju projekta odmah uključuje uređivanje. Pomaže složenim projektima usmerenim na obradu podataka.

![image43](images/entries/04bf91d7cd37549d0949e2d3c67be6e7a809a3a5.webp)

Razvoj ove mogućnosti finansirao je grad Kaning

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Baze stilova projekta
Projekat sada može imati spisak više QGIS baza stilova, sa svim njihovim simbolima i stavkama u interfejsu stilizovanja.

Putanje vode do .db baza ili .xml izvoza. Po učitavanju birači simbola i oznaka prikazuju SVE simbole SVIH povezanih stilova. Svaki projekat ima i sopstvenu bazu uz projekat, za njegove simbole, tekstualne formate i drugo.

**Zahteva QGIS zasnovan na Qt-u 5.13 ili novijem; na starijim izgradnjama poput Ubuntu-a 20.04 opcija je skrivena**

![image44](images/entries/6172a0a8196db373e0eac8edbcbf790ae9532ba8.webp)

Razvoj ove mogućnosti finansirala je švajcarska grupa korisnika QGIS-a.

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Podrazumevani broj objekata novih slojeva
Ako je opcija uključena, broj objekata prikazuje se za svaki novi ili dodati sloj. Podrazumevano ostaje isključena.

![image45](images/entries/3706248ef1ca50af9877d04df93d6f3455bce9ca.webp)

Razvoj ove mogućnosti finansirao je SevenCs GmbH

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Preskakanje prilagođenih promenljivih okruženja
Profil može menjati sistemske promenljive radi fleksibilnosti u Podešavanja \--\> Opcije \--\> Okruženje.

Postoje opcije prepisivanja, zadavanja ako nije definisano, uklanjanja i dodavanja ispred ili iza, za pristupne podatke, PATH i druge potrebe.

Nova opcija preskakanja zanemaruje postojeću vrednost bez njenog gubitka ili uklanjanja iz podešavanja.

![image46](images/entries/31251db3a673149dcd900737dd9aada0fafb93ff.gif)

Ovu mogućnost je razvio [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Mogućnost: Preuređeni podrazumevani simboli, prelivi i tekst projekta
Nova verzija unapređuje interfejs i višekorisnički rad sa podrazumevanim simbolima:
- Simboli i prelivi čuvaju se kao XML simbolike umesto referenci, radi prenosivosti i integracije sa drugim aplikacijama
- Novi podrazumevani tekstualni format projekta određuje font novih vektorskih slojeva
- Interfejs sada koristi QGIS dugmad simbola i preliva

![image47](images/entries/5fca0da47e4af53c46a12dcd5b68a1982afff16b.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
## Grafikoni profila
### Mogućnost: Alatka visinskog profila
QGIS sada ima ugrađenu alatku za crtanje visinskih profila.

Obuhvata sledeće mogućnosti:
- Vektorske, rasterske, mrežaste i slojeve oblaka tačaka prema njihovim podešavanjima visine.
- Interaktivno crtanje profilne linije sa prijanjanjem, praćenjem, neprekidnom digitalizacijom i krivama
- Izbor postojeće linije kao profila klikom na kartu. Ako na mestu ima više objekata, iskačući meni nudi izbor.
- Izvoz grafikona kao kvalitetnih PDF vektora ili raznih slika
- Profili koriste standardne QGIS linijske simbole sa naprednim dizajnom, generatorima geometrija i efektima.
- Merenje rastojanja na grafikonima
- Identifikacija klikom ili pravougaonikom; standardni panel rezultata podržava vektore, rastere, mreže i oblake tačaka.

Kretanje koristi standardne QGIS prečice:
- Srednje dugme miša: pomeranje
- Razmak: pomeranje
- Ctrl + Razmak: zumiranje
- Ctrl + točkić miša: fino zumiranje

Prečice pomeraju krivu profila ulevo i udesno radi traženja najboljeg preseka. Korak odgovara toleranciji grafikona, pa jedan korak daje drugi skup tačaka i podataka oblaka.

Prečice pomeranja su:
- Ctrl+Alt+,: pomeri ulevo
- Ctrl+Alt+.: pomeri udesno

Više u YouTube prezentaciji [Detaljno o QGIS visinskim profilima](https://www.youtube.com/watch?v=AknJjNPystU).

![image48](images/entries/6c530f4bfd565313f515ae9f6a79662d1682bfc7.webp)

Razvoj je finansiran [grupnim finansiranjem unapređenja rastera i oblaka tačaka](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Prilagodljiva simbolika vektora u visinskim profilima
Vektorski slojevi profila podrazumevano prate simboliku sloja, što se može isključiti u svojstvima visine.

Vektorski rezultati profila zato podrazumevano koriste odgovarajući 2D iscrtavač, pa su prilagođeni stilovi poput kategorija vidljivi i na grafikonu.

Može se menjati i tumačenje profila vektorskog sloja. Podrazumevani režim pojedinačnih objekata uzorkuje odvojene položaje preseka profilne linije sa objektima. Režim neprekidne površine interpolira uzorke, na primer u kontinuiranu liniju od izohipsi ili izmerenih visinskih tačaka.

Neprekidna površina ima dodatne stilove, poput ispune ispod linije, koji se lakše tumače i odgovaraju konvencijama određenih struka.

![image49](images/entries/50ff18ed7962a0fbc09ca17f3b0688db6ed33bd3.webp)

Razvoj je finansiran [grupnim finansiranjem unapređenja rastera i oblaka tačaka](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Prilagodljiva simbolika profila oblaka tačaka
Oblaci tačaka u profilima podržavaju:
- Jednu boju ili nasleđivanje klasifikacije i bojenja 2D simbolike, na primer RGB
- Poštovanje tolerancije rastojanja od profilne krive
- Smanjenje neprozirnosti tačaka udaljenijih od krive
- Automatsko usitnjavanje prema vidljivoj oblasti i razmeri, uz podesivu najveću ekransku grešku
- Kontrolu boje, veličine i oblika tačaka

![image50](images/entries/c8cf49088468d798190f56a32c0e6c6d1cefe72f.webp)

Razvoj je finansiran [grupnim finansiranjem unapređenja rastera i oblaka tačaka](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: Izvlačenje vektorskih objekata u profilima
Profili podržavaju izvlačenje i visinski pomeraj vektora radi uključivanja 2D objekata. Svojstva mogu biti definisana podacima i postaju podrazumevana za nove 3D poligonske simbole tog sloja.

![image51](images/entries/3bfe2bcf8051167fd7729ef3c5a2a4f5249f823b.webp)

Razvoj je finansiran [grupnim finansiranjem unapređenja rastera i oblaka tačaka](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
## Претраживач
### Mogućnost: Preimenovanje grupa obeleživača kontekstnim menijem
Novi prostorni obeleživači iz pregledača podrazumevano pripadaju projektu. Dodata je opcija preimenovanja grupa, dok postojeće preimenovanje tasterom F2 ostaje isto.

![image52](images/entries/79d5021866775b2eb429eb60c96f697ac0c6af49.gif)

Razvoj ove mogućnosti finansirao je [Camptocamp](https://www.camptocamp.com)

Ovu mogućnost je razvio [Ismail Sunni](https://github.com/ismailsunni)
## Dobavljači podataka
### Mogućnost: Direktno čitanje ESRI paketa vektorskih pločica (.vtpk)
VTPK datoteke sada se otvaraju prevlačenjem kao vektorske pločice, uključujući prevođenje stilova.

Razvoj ove mogućnosti finansirao je [North Road Consulting zahvaljujući SLYR-u](https://north-road.com/slyr/)

Ovu mogućnost je razvio [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Mogućnost: SQL dnevnik u panelu razvoja i otklanjanja grešaka
Panel sada beleži SQL upite koje QGIS šalje dobavljačima.

To olakšava otklanjanje grešaka algoritama i dobavljača i hvatanje naredbi za određene radnje.

Namenjeno je razvoju i dijagnostici, a ne zameni dnevnika samih baza.

Realizovano prema [QEP 242](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/242).

![image53](images/entries/62594ee3295e3276fe9510f42e2ba54d05153ebd.webp)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## QGIS Server
### Mogućnost: Periodična provera izmena projekta
QGIS Server ima alternativnu lastModified() strategiju osvežavanja internog keša projekta, radi neuobičajenih sistema datoteka poput NFS-a i projekata u bazama poput PostgreSQL-a.

Asinhrona periodična provera koristi vreme poslednje izmene projekta.

Promenljiva `QGIS_SERVER_PROJECT_CACHE_STRATEGY` podešava strategiju vrednostima:
- `periodic` za alternativnu strategiju
- `filesystem` za praćenje sistema datoteka
- `off` za potpuno isključivanje internog keširanja.

`QGIS_SERVER_PROJECT_CACHE_CHECK_INTERVAL` određuje interval periodične provere.

Strategija `QFileSystemWatcher` ostaje podrazumevana.

Razvoj ove mogućnosti finansirao je [3Liz](https://3liz.com)

Ovu mogućnost je razvio [David Marteau](https://github.com/dmarteau)
### Mogućnost: Dodatni parametri istaknutih oznaka servera
Novi parametri preciznije postavljaju istaknute oznake WMS servera:
- `HIGHLIGHT_LABELDISTANCE`: rastojanje objekta i oznake u milimetrima
- `HIGHLIGHT_LABELROTATION`: rotacija oznake u stepenima
- `HIGHLIGHT_LABELVALI`: vertikalno poravnanje oznake neposredno na tački
- `HIGHLIGHT_LABELHALI`: horizontalno poravnanje oznake neposredno na tački

Ovu mogućnost je razvio [mhugent](https://github.com/mhugent)
### Mogućnost: Vremenska svojstva WMS servera
Prethodna izdanja podržavala su dimenzije vremena i visine samo za vektore, bez povezivanja sa novim API-jem vremenskih svojstava.

QGIS Server sada izlaže vremensku dimenziju u `GetCapabilities` odgovoru WMS-a i prihvata parametar `TIME` za vremensko filtriranje.

Vremena se parsiraju prema OGC API - Features (OAPIF) specifikaciji, sa strukturom:

\| interval\| syntax \| \|\-\--\|\-\--\| \| interval-closed \| date-time \"/\" date-time \| \| interval-open-start \| \[\"..\"\] \"/\" date-time \| \| interval-open-end \| date-time \"/\" \[\"..\"\] \| \| interval \| interval-closed / interval-open-start / interval-open-end \| \| datetime \| date-time / interval \|

Filtriranje važi samo za pojedinačne vrednosti, dok liste trenutaka ili raspona još nisu podržane.

Radi kompatibilnosti starih projekata, ako je dimenzija `TIME` izričito zadata za vektorski sloj, njegova vremenska svojstva se ne aktiviraju i koristi se izričito zadata dimenzija `TIME`.

Razvoj ove mogućnosti finansirao je Gis3W

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Mogućnosti programiranja
### Mogućnost: QgsScaleCalculator računa širinu prikaza iz obuhvata, razmere i DPI-ja
Nova metoda `calculateCanvasWidth( extent, scale )` klase `QgsScaleCalculator` računa širinu prikaza u pikselima prema obuhvatu, razmeri i DPI-ju.

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Brisanje tekućeg simbola u dugmetu simbola
Dodata radnja postavljanja na NULL, odnosno brisanja, uklanja simbol povezan sa vidžetom dugmeta.

![image54](images/entries/e7c6ed595485dd51c3bccb87f2a31f9691ad4aae.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://www.opengis.ch/)
## Značajne ispravke
### Ispravke grešaka autora Even Rouault
| Naziv greške | URL prijava (ako su prijavljene, Github) | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| WFS dobavljač ne prepoznaje CRS zapise osim OGC URN-ova | [#46485](https://github.com/qgis/QGIS/issues/46485) | [PR #48550](https://github.com/qgis/QGIS/pull/48550) | Није доступно |
| Kršenje pristupa u QgsMapCanvas::showEvent / pad QGIS-a | [#48438](https://github.com/qgis/QGIS/issues/48438) | [PR #48551](https://github.com/qgis/QGIS/pull/48551) | [PR #48558](https://github.com/qgis/QGIS/pull/48558) |
| \[GDAL dobavljač\] Osnovna podrška za GDT_Int64/GDT_UInt64 iz GDAL-a 3.5.0 | Nije prijavljeno | [PR #48553](https://github.com/qgis/QGIS/pull/48553) |  |
| Pristup metodama QgsRubberBand ruši QGIS | [#48471](https://github.com/qgis/QGIS/issues/48471) | [PR #48554](https://github.com/qgis/QGIS/pull/48554) | [PR #48561](https://github.com/qgis/QGIS/pull/48561) |
| annotationManager sa pristupom stavkama karte ruši QGIS | [#48436](https://github.com/qgis/QGIS/issues/48436) | [PR #48554](https://github.com/qgis/QGIS/pull/48554) | [PR #48561](https://github.com/qgis/QGIS/pull/48561) |
| Nova verzija QGIS-a ne može da uveze Excel datoteku | [#47838](https://github.com/qgis/QGIS/issues/47838) | Nije primenljivo — greška freexl-a. Zakrpa poslata izvornom projektu | Није доступно |
| Slojevi koje QGIS dodaje nisu ispravni ako je izvor kolekcija | [#47610](https://github.com/qgis/QGIS/issues/47610) | [PR #48556](https://github.com/qgis/QGIS/pull/48556) | [PR #48572](https://github.com/qgis/QGIS/pull/48572) |
| SQLite: prostorni indeks nije napravljen iako QGIS obmanjujuće javlja uspeh | [#44513](https://github.com/qgis/QGIS/issues/44513) | [PR #48557](https://github.com/qgis/QGIS/pull/48557) | [PR #48565](https://github.com/qgis/QGIS/pull/48565) |
| Čuvanje velikog izmenjenog tačkastog sloja predugo traje | [#46355](https://github.com/qgis/QGIS/issues/46355) | [GDAL PR 5730](https://github.com/OSGeo/gdal/pull/5730) | [GDAL PR 5753](https://github.com/OSGeo/gdal/pull/5753) |
| Nepostojeća ali registrovana tabela atributa GPKG-a dodaje se kao prazna tabela | [#30670](https://github.com/qgis/QGIS/issues/30670) | [GDAL PR 5752](https://github.com/OSGeo/gdal/pull/5752) | Nije odgovarajuće |
| Akcenti se pogrešno prikazuju pri čuvanju metapodataka u GeoPackage | [#47435](https://github.com/qgis/QGIS/issues/47435) | [PR #48625](https://github.com/qgis/QGIS/pull/48625) | [PR #48631](https://github.com/qgis/QGIS/pull/48631) |
| Rasterske pločice isecaju se prema graničnom okviru gpkg_contents u GeoPackage-u | [#45530](https://github.com/qgis/QGIS/issues/45530) | Nije greška |  |
| Pomeranje se zamrzava posle srednjeg dugmeta miša i kopiranja koordinate | [#48645](https://github.com/qgis/QGIS/issues/48645) | [PR #48666](https://github.com/qgis/QGIS/pull/48666) | [PR #48684](https://github.com/qgis/QGIS/pull/48684) |
| Novi GeoPackage sloj ne može da se učita (QGIS ga smatra neispravnim, iako nije) | [#48671](https://github.com/qgis/QGIS/issues/48671) | [PR #48692](https://github.com/qgis/QGIS/pull/48692) | [PR #48774](https://github.com/qgis/QGIS/pull/48774) |
| \[regresija\] Novi filter dupliranog WFS sloja primenjuje se i na izvorni sloj | [#48465](https://github.com/qgis/QGIS/issues/48465) | [PR #48998](https://github.com/qgis/QGIS/pull/48998) | Није доступно |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://qgis.org/)

Greške je ispravio [Even Rouault](https://www.spatialys.com/)
### Ispravke grešaka autora Alessandro Pasotti
| Naziv greške | URL prijava (ako su prijavljene, Github) | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| \@project_keywords više se ne proveravaju u filterima zasnovanim na pravilima | [#48480](https://github.com/qgis/QGIS/issues/48480) | Nije greška |  |
| Stilovi nestaju posle dupliranja sloja i promene filtera u uređivaču upita u verziji 3.22.6 | [#48467](https://github.com/qgis/QGIS/issues/48467) | Kod mene radi u verziji 3.24.2 i razvojnoj grani master |  |
| Dijalog za dodavanje MSSQL veze nikada ne omogućava dugme U redu | [#48462](https://github.com/qgis/QGIS/issues/48462) | Kod mene radi u razvojnoj grani master |  |
| Isticanje identifikovanog objekta ne prikazuje se ispravno na markeru generatora geometrije iz drugog CRS-a | [#48439](https://github.com/qgis/QGIS/issues/48439) | [PR #48579](https://github.com/qgis/QGIS/pull/48579) | Treba uraditi |
| Kopirani objekti ne mogu da se nalepe kao privremeni radni sloj | [#48401](https://github.com/qgis/QGIS/issues/48401) | [PR #48611](https://github.com/qgis/QGIS/pull/48611) | Treba uraditi |
| QGIS se ruši pri otvaranju obrasca sa sadržajem relacije | [#48443](https://github.com/qgis/QGIS/issues/48443) | [PR #48616](https://github.com/qgis/QGIS/pull/48616) | Treba uraditi |
| Vidžet reference relacije: izraz filtera ne radi sa promenljivima | [#48190](https://github.com/qgis/QGIS/issues/48190) | [PR #48619](https://github.com/qgis/QGIS/pull/48619) | Treba uraditi |
| Nasumičan redosled atributa u upitu objekata iz Oracle-a | [#35309](https://github.com/qgis/QGIS/issues/35309) | [PR #48668](https://github.com/qgis/QGIS/pull/48668) | не |
| CSV izvor podataka nije ispravno prenet iz verzije 3.16 u 3.22 — projekti više nisu upotrebljivi | [#48587](https://github.com/qgis/QGIS/issues/48587) | Kod mene radi u verziji 3.24 i razvojnoj grani master |  |
| Neuspešan doctest dokumentacije | [Dopisna lista QGIS programera](https://lists.osgeo.org/pipermail/qgis-developer/2022-May/064720.html) | [QGIS dokumentacija PR 7581](https://github.com/qgis/QGIS-Documentation/pull/7581) | не |
| Opcija „Dodaj u grupu” u prozoru podslojeva uvek dodaje na vrh stabla slojeva | [#48694](https://github.com/qgis/QGIS/issues/48694) | [PR #48696](https://github.com/qgis/QGIS/pull/48696) | не |
| Naziv/ID objekata karte u GetProjectSettings prati redosled suprotan redosledu dodavanja tih objekata u raspored | [#46143](https://github.com/qgis/QGIS/issues/46143) | [PR #48728](https://github.com/qgis/QGIS/pull/48728) | не |
| Otkazani unosi u PostGIS tabele bez geometrije ipak se čuvaju | [#48171](https://github.com/qgis/QGIS/issues/48171) | [PR #48741](https://github.com/qgis/QGIS/pull/48741) | не |
| Nedosledno zaokruživanje koordinata u svojstvima rasterskog sloja | [#48767](https://github.com/qgis/QGIS/issues/48767) | [PR #48790](https://github.com/qgis/QGIS/pull/48790) | Treba uraditi |
| Prevlačenje PostGIS tabele u QGIS pregledaču menja naziv kolone geometrije | [#48748](https://github.com/qgis/QGIS/issues/48748) | [PR #48796](https://github.com/qgis/QGIS/pull/48796) | не |
| Filter sloja ne radi sa višerednim tekstualnim vrednostima koje sadrže prelome redova | [#47530](https://github.com/qgis/QGIS/issues/47530) | [PR #48818](https://github.com/qgis/QGIS/pull/48818) | Nije potrebno |
| QGIS se ruši tokom pretrage u uređivaču izraza | [#48189](https://github.com/qgis/QGIS/issues/48189) | [PR #48856](https://github.com/qgis/QGIS/pull/48856) | [PR #48864](https://github.com/qgis/QGIS/pull/48864) |
| Serverski GetPrint sa više karata koje prate teme primenjuje LAYERS sa prefiksom (map0:LAYERS) na sve karte | [PR #48923](https://github.com/qgis/QGIS/pull/48923) | [PR #48923](https://github.com/qgis/QGIS/pull/48923) | Treba uraditi |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://qgis.org/)

Greške je ispravio [Alessandro Pasotti](https://www.qcooperative.net/)
### Greške je ispravio Alex Bruy
| Naziv greške | URL prijava (ako su prijavljene, Github) | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| QgsProcessingParameterMultipleLayers dodaje suvišan element liste pri promeni redosleda ulaza | [#45634](https://github.com/qgis/QGIS/issues/45634) | Kod mene radi u verziji 3.24 i razvojnoj grani master |  |
| GDAL pretvaranje vektora u raster (gdal_rasterize) ne uspeva da proizvede ESRI ASCII izlaz | [#39140](https://github.com/qgis/QGIS/issues/39140) | Nije greška |  |
| Obrada: nedosledno ponašanje NODATA u Drape / qgis:setzfromraster | [#43650](https://github.com/qgis/QGIS/issues/43650) | Kod mene radi u razvojnoj grani master |  |
| Čvor izlaza algoritma postavlja se napola van prikaza modela | [#48132](https://github.com/qgis/QGIS/issues/48132) | [PR #48600](https://github.com/qgis/QGIS/pull/48600) | [PR #48661](https://github.com/qgis/QGIS/pull/48661) |
| Nedoslednost naziva i identifikatora CRS-a pri kopiranju koordinata u prikazu karte | [#37226](https://github.com/qgis/QGIS/issues/37226) | [PR #48599](https://github.com/qgis/QGIS/pull/48599) |  |
| Popunjavanje obrasca u grupnom režimu QGIS-a pravi razmake između redova | [#43869](https://github.com/qgis/QGIS/issues/43869) | [PR #48601](https://github.com/qgis/QGIS/pull/48601) | [PR #48636](https://github.com/qgis/QGIS/pull/48636) |
| Dijalog podešavanja obrade prazni se posle pretrage u dijalogu podešavanja | [#34543](https://github.com/qgis/QGIS/issues/34543) | [PR #48602](https://github.com/qgis/QGIS/pull/48602) | [PR #48633](https://github.com/qgis/QGIS/pull/48633) |
| QgsProcessingAlgorithm sa zastavicom FlagHideFromModeler i dalje je vidljiv u uređivaču modela | [#48586](https://github.com/qgis/QGIS/issues/48586) | [PR #48603](https://github.com/qgis/QGIS/pull/48603) | [PR #48632](https://github.com/qgis/QGIS/pull/48632) |
| Izlaz grupnog Nominatim geokodera sačuvan direktno u datoteku nema CRS | [#48385](https://github.com/qgis/QGIS/issues/48385) | [PR #48618](https://github.com/qgis/QGIS/pull/48618) | [PR #48708](https://github.com/qgis/QGIS/pull/48708) |
| Iteriranje kroz objekte u algoritmu obrade ne pravi ispravan odredišni direktorijum | [#48383](https://github.com/qgis/QGIS/issues/48383) | [PR #48646](https://github.com/qgis/QGIS/pull/48646) | [PR #48657](https://github.com/qgis/QGIS/pull/48657) |
| Prevlačenje više slojeva u vidžetu za izbor slojeva algoritma obrade ruši QGIS | [#47728](https://github.com/qgis/QGIS/issues/47728) | [PR #48649](https://github.com/qgis/QGIS/pull/48649) | [PR #48656](https://github.com/qgis/QGIS/pull/48656) |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://qgis.org/)

Greške je ispravio [Alex Bruy](https://www.qcooperative.net/)
### Greške je ispravio Sandro Santilli
| Naziv greške | URL prijava (ako su prijavljene, Github) | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| Dodavanje jednostavne Bash skripte za pokretanje testova kao u CI-ju | [QGIS QEP #244](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/244) | [PR #48617](https://github.com/qgis/QGIS/pull/48617) | Nije odgovarajuće |
| test_provider_eptprovider se povremeno prekida | [#48778](https://github.com/qgis/QGIS/issues/48778) | [PR #48793](https://github.com/qgis/QGIS/pull/48793) | Nije potrebno |
| Problem sa klasom QgsVectorLayerUndoCommand (QGIS se ruši) | [#23243](https://github.com/qgis/QGIS/issues/23243) | [PR #48700](https://github.com/qgis/QGIS/pull/48700) | [PR #48934](https://github.com/qgis/QGIS/pull/48934) |
| Provera da izvorne datoteke nisu prepisane | [#25830](https://github.com/qgis/QGIS/issues/25830) | [PR #48654](https://github.com/qgis/QGIS/pull/48654) | Nije odgovarajuće |
| TestQgsGdalProvider ne prolazi bez podrške za netcdf | [#48906](https://github.com/qgis/QGIS/issues/48906) | [PR #48907](https://github.com/qgis/QGIS/pull/48907) | [PR #48926](https://github.com/qgis/QGIS/pull/48926) |
| test_core_gdalprovider menja izvornu datoteku tests/testdata/zip/landsat_b1.zip | [#48846](https://github.com/qgis/QGIS/issues/48846) | [PR #48917](https://github.com/qgis/QGIS/pull/48917) | [PR #48926](https://github.com/qgis/QGIS/pull/48926) |
| Uklanjanje okidača gpkg_metadata_reference_column_name_update koji generiše GDAL \< 2.4.0 | Није доступно | [PR #48953](https://github.com/qgis/QGIS/pull/48953) | [PR #48957](https://github.com/qgis/QGIS/pull/48957) |
| Ispravka izmene izvornih datoteka pri testiranju analitičke obrade | [#48937](https://github.com/qgis/QGIS/issues/48937) | [PR #48959](https://github.com/qgis/QGIS/pull/48959) | [PR #48961](https://github.com/qgis/QGIS/pull/48961) |
| ctest: nema modula pod nazivom „qgis.server” | [#48958](https://github.com/qgis/QGIS/issues/48958) | [PR #48993](https://github.com/qgis/QGIS/pull/48993) | [PR #48999](https://github.com/qgis/QGIS/pull/48999) |
| Test PyQgsLocalServer ne prolazi: AttributeError: modul „platform” nema atribut „dist” | [#48962](https://github.com/qgis/QGIS/issues/48962) | [PR #48976](https://github.com/qgis/QGIS/pull/48976) | [PR #49028](https://github.com/qgis/QGIS/pull/49028) |
| Ispravka starih GDAL okidača u GeoPackage datotekama | Није доступно | [PR #49037](https://github.com/qgis/QGIS/pull/49037) | [PR #49039](https://github.com/qgis/QGIS/pull/49039) |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://qgis.org/)

Greške je ispravio [Sandro Santilli (strk)](https://strk.kbt.io/)
### Ispravke grešaka autora Nyall Dawson
| Naziv greške | URL prijava (ako su prijavljene, Github) | URL izmene (GitHub) | Prenošenje izmene u 3.22 (GitHub) |
| --- | --- | --- | --- |
| layer_property(\..., \'path\') treba da radi za sve tipove slojeva | [#49011](https://github.com/qgis/QGIS/issues/49011) | [PR #49042](https://github.com/qgis/QGIS/pull/49042) | [PR #49046](https://github.com/qgis/QGIS/pull/49046) |
| Unapređenje korisničkog iskustva dijaloga za izradu virtuelnog sloja | neprijavljeno | [PR #49015](https://github.com/qgis/QGIS/pull/49015) | Nije odgovarajuće |
| \[upravljač bazama\] Ne učitavati slojeve pregleda u projekat | [#47159](https://github.com/qgis/QGIS/issues/47159) | [PR #49016](https://github.com/qgis/QGIS/pull/49016) | [PR #49019](https://github.com/qgis/QGIS/pull/49019) |
| Sprečavanje zastoja kada dođe do greške pri izradi virtuelnog sloja | [#48908](https://github.com/qgis/QGIS/issues/48908) | [Izmena 988edc8700](https://github.com/qgis/QGIS/commit/988edc8700bd8d6363ebc4e4379963924bfa02b5) | Previše nametljivo |
| Ne nuditi nevektorske dobavljače kao opcije za virtuelni sloj | [#48908](https://github.com/qgis/QGIS/issues/48908) | [Izmena 988edc8700](https://github.com/qgis/QGIS/commit/988edc8700bd8d6363ebc4e4379963924bfa02b5) | Previše nametljivo |
| Ispravka biranja i poništavanja izbora svih slojeva u dijalogu rada bez mreže kada su neki slojevi u neoznačenim grupama | [#48971](https://github.com/qgis/QGIS/issues/48971) | [PR #48985](https://github.com/qgis/QGIS/pull/48985) | [PR #49002](https://github.com/qgis/QGIS/pull/49002) |
| Ispravka biranja objekata prelaskom miša preko njih u tabeli atributa pri korišćenju tamnih tema | [#48914](https://github.com/qgis/QGIS/issues/48914) | [PR #48986](https://github.com/qgis/QGIS/pull/48986) | [PR #49001](https://github.com/qgis/QGIS/pull/49001) |
| Ispravka nedostupnog konteksta izraza atlasa pri iscrtavanju preglednih okvira stavki | [#48963](https://github.com/qgis/QGIS/issues/48963) | [PR #48967](https://github.com/qgis/QGIS/pull/48967) | [PR #48984](https://github.com/qgis/QGIS/pull/48984) |
| Ispravka regresije zbog koje se ne primenjuju uslovni stilovi tabele atributa u rasporedu | [#48965](https://github.com/qgis/QGIS/issues/48965) | [PR #48968](https://github.com/qgis/QGIS/pull/48968) | [PR #48973](https://github.com/qgis/QGIS/pull/48973) |
| Pregled i dovršavanje otvorenog zahteva [PR #48314](https://github.com/qgis/QGIS/pull/48314) |  |  |  |
| Ispravka atributa izraza zasnovanih na geometriji za dijagrame | [#47800](https://github.com/qgis/QGIS/issues/47800) | [PR #48893](https://github.com/qgis/QGIS/pull/48893) | [PR #48911](https://github.com/qgis/QGIS/pull/48911) |
| Ispravka gubitka preciznosti pri ručnom unosu obuhvata u vidžete obuhvata obrade | [#48887](https://github.com/qgis/QGIS/issues/48887) | [PR #48895](https://github.com/qgis/QGIS/pull/48895) | [PR #48910](https://github.com/qgis/QGIS/pull/48910) |
| Ispravka premalih ikonica na ekranima visoke gustine piksela | neprijavljeno | [PR #48875](https://github.com/qgis/QGIS/pull/48875) | Nije odgovarajuće |
| Dostupnost obuhvatnog sloja atlasa u uređivaču izraza za prilagođeni format mreže | [#48833](https://github.com/qgis/QGIS/issues/48833) | [PR #48839](https://github.com/qgis/QGIS/pull/48839) | [PR #48894](https://github.com/qgis/QGIS/pull/48894) |
| Ispravka regresije zbog koje se korisnički podrazumevani stil ne primenjuje na MapInfo TAB datoteke | [#48667](https://github.com/qgis/QGIS/issues/48667) | [PR #48840](https://github.com/qgis/QGIS/pull/48840) | [PR #48892](https://github.com/qgis/QGIS/pull/48892) |
| Ispravka izbora vrednosti iz QgsFeatureListComboBox | [#48459](https://github.com/qgis/QGIS/issues/48459) | [PR #48841](https://github.com/qgis/QGIS/pull/48841) | [PR #48881](https://github.com/qgis/QGIS/pull/48881) |
| Ispravka vrednosti pri brisanju sadržaja brojčanih polja za pomeraj duž linije | neprijavljeno | [PR #48872](https://github.com/qgis/QGIS/pull/48872) | [PR #48878](https://github.com/qgis/QGIS/pull/48878) |
| Razjašnjavanje opcije „prikaži sve oznake” i ispravka regresija pri njenom pogrešnom tumačenju | [#41043](https://github.com/qgis/QGIS/issues/41043) | [PR #48771](https://github.com/qgis/QGIS/pull/48771) | Previše nametljivo |
| Glavni sloj napomena treba da prati CRS projekta dok mu se ne dodaju stavke | [#42378](https://github.com/qgis/QGIS/issues/42378) | [PR #48815](https://github.com/qgis/QGIS/pull/48815) | Previše nametljivo |
| Ispravka obmanjujućih upozorenja o transformacijama za CRS-ove koji se ne odnose na Zemlju | [#42378](https://github.com/qgis/QGIS/issues/42378) | [PR #48815](https://github.com/qgis/QGIS/pull/48815) | Previše nametljivo |
| Ne prikazivati dijalog izbora transformacije za prvi sloj dodat u projekat | neprijavljeno | [PR #48811](https://github.com/qgis/QGIS/pull/48811) | [PR #48814](https://github.com/qgis/QGIS/pull/48814) |
| Obezbeđivanje ispravnog rada izraza na nivou sloja za dijagrame | [#47800](https://github.com/qgis/QGIS/issues/47800)0 | [PR #48803](https://github.com/qgis/QGIS/pull/48803) | [PR #48813](https://github.com/qgis/QGIS/pull/48813) |
| Ispravka rada sa WMTS izvorima sa dimenzijama u pregledaču | [#36264](https://github.com/qgis/QGIS/issues/36264) | [PR #48800](https://github.com/qgis/QGIS/pull/48800) | [PR #48812](https://github.com/qgis/QGIS/pull/48812) |
| Promena svih jedinica pri zadavanju izlazne jedinice simbola | [#45961](https://github.com/qgis/QGIS/issues/45961) | [PR #48786](https://github.com/qgis/QGIS/pull/48786) |  |
| Ispravka gubitka stila mrežnog sloja pri popravljanju neispravne putanje | neprijavljeno | [PR #48765](https://github.com/qgis/QGIS/pull/48765) | [PR #48768](https://github.com/qgis/QGIS/pull/48768) |
| Prikaz isticanja pričvršćenih oznaka i za pričvršćene zakrivljene oznake | [#48753](https://github.com/qgis/QGIS/issues/48753) | [PR #48764](https://github.com/qgis/QGIS/pull/48764) | Није доступно |
| Ne skrivati delove vidžeta za iscrtavanje mreže ako je sloj neispravan | neprijavljeno | [PR #48757](https://github.com/qgis/QGIS/pull/48757) |  |
| Dodavanje vidžeta neprozirnosti u svojstva iscrtavača mrežnog sloja | neprijavljeno | [PR #48756](https://github.com/qgis/QGIS/pull/48756) |  |
| Pregled i dovršavanje otvorenog zahteva [PR #44941](https://github.com/qgis/QGIS/pull/44941) |  |  |  |
| Ispravka pada pri pristupu QgsProject::instance() kada ne postoji QgsApplication | neprijavljeno | [PR #48721](https://github.com/qgis/QGIS/pull/48721) | Није доступно |
| Bolji pristup filtriranju lista oznakama, koji radi sa različitim stilovima | [#48659](https://github.com/qgis/QGIS/issues/48659) | [PR #48689](https://github.com/qgis/QGIS/pull/48689) | Није доступно |
| Ispravka sporog prikaza rasporeda kada su uključeni atlas i filtriranje legende | [#47033](https://github.com/qgis/QGIS/issues/47033) | [PR #48686](https://github.com/qgis/QGIS/pull/48686) | [PR #48704](https://github.com/qgis/QGIS/pull/48704) |
| Ispravka pada posle pokretanja modela iz dijaloga istorije | [#40258](https://github.com/qgis/QGIS/issues/40258) | [PR #48687](https://github.com/qgis/QGIS/pull/48687) | [PR #48709](https://github.com/qgis/QGIS/pull/48709) |
| Ispravka pada pri izlasku iz QGIS-a | verovatno rešava više otvorenih prijava, ali je potrebna potvrda krajnjih korisnika | [Izmena 5b052730b5](https://github.com/qgis/QGIS/commit/5b052730b5c10f12570dd5e68fca1962f113b3f3) | Previše nametljivo |
| Podrška za map tipove polja u memorijskom dobavljaču, radi sprečavanja gubitka podataka u modelima i obradi | neprijavljeno | [PR #48638](https://github.com/qgis/QGIS/pull/48638) | Previše nametljivo |
| Ispravka pada pri pretvaranju zakrivljene geometrije u krive | [#48045](https://github.com/qgis/QGIS/issues/48045) | [#48045](https://github.com/qgis/QGIS/issues/48045) | [PR #49024](https://github.com/qgis/QGIS/pull/49024) |
| Ispravka brojnih curenja memorije | neprijavljeno | [PR #48590](https://github.com/qgis/QGIS/pull/48590) | Није доступно |
| Ispravka skrolovanja uz Ctrl na dugmadima simbola | neprijavljeno | [PR #48581](https://github.com/qgis/QGIS/pull/48581) | Није доступно |

Ove ispravke finansirao je [QGIS.ORG kroz donacije i članstva pokrovitelja](https://qgis.org/)

Greške je ispravio [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
