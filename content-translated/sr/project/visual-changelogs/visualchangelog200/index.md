---
HasBanner: false
draft: false
releaseDate: '2013-09-09'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 2.0
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 2.0{#changelog20 }
Datum objavljivanja: 2013-09-09

{{<table-of-contents >}}
## Alatke za analizu
### Mogućnost: Komandni interfejs za obradu
Za brz pristup funkcijama geoobrade pokrenite komandni interfejs za obradu (Ctrl + Alt + M) i počnite da unosite naziv tražene alatke. Prikazaće vam dostupne opcije i pokrenuti ih. Više ne morate da tražite alatke po menijima — sada su vam nadohvat ruke.

![image1](images/processing_commander_2.png)
### Mogućnost: Unapređenja dodatka za toplotne karte
Dodatak za toplotne karte dobio je brojna unapređenja i optimizacije, što omogućava znatno bržu izradu tih karata. Sada možete da izaberete i funkciju jezgra koja se koristi pri njihovoj izradi.

![image2](images/Selection_027.png)
### Mogućnost: Podrška za obradu
Projekat SEXTANTE prenet je u QGIS i uključen u njegove osnovne funkcije. Preimenovan je u „Obrada” i uvodi novi meni iz koga se pristupa bogatom skupu alatki za prostornu analizu. Panel alatki za obradu ima izuzetno bogate mogućnosti: Python programski API za jednostavno dodavanje novih alatki i mehanizme za pristup analitičkim mogućnostima brojnih popularnih alatki otvorenog koda, poput GRASS-a, OTB-a, SAGA-e i drugih.

![image3](images/Selection_028.png)
### Mogućnost: Modelar obrade
Jedna od sjajnih mogućnosti novog okvira za obradu je grafičko kombinovanje alatki. Pomoću **modelara obrade** možete da izgradite složenu analizu od niza malih modula sa pojedinačnim zadacima. Modele možete sačuvati i zatim koristiti kao gradivne elemente još složenijih modela. Izuzetna snaga ugrađena direktno u QGIS i veoma jednostavna za korišćenje!

![image4](images/Processing_modeler_029.png)
## Opcije aplikacije i projekta
### Mogućnost: Definisanje podrazumevanog početnog projekta i šablona projekata
U QGIS-u 2.0 možete odrediti šta se dešava pri pokretanju: `New Project` (dosadašnje ponašanje, otvaranje praznog projekta), `Most recent` (učitavanje poslednjeg projekta na kome ste radili) ili `Specific` (uvek učitavanje određenog projekta). Direktorijum šablona projekata određuje gde se čuvaju vaši šabloni. Svaki projekat sačuvan u tom direktorijumu dostupan je kao šablon kroz meni `Project --> New from template`.

![image5](images/Screen_Shot_2013-09-12_at_11.23.02_PM.png)
### Mogućnost: Sistemske promenljive okruženja
Aktuelne sistemske promenljive okruženja sada se mogu pregledati, a mnoge i podesiti u dijalogu opcija aplikacije. To je korisno na platformama poput Mac-a, gde grafička aplikacija ne nasleđuje nužno okruženje korisničke komandne ljuske. Korisno je i za podešavanje i pregled promenljivih okruženja spoljašnjih skupova alatki kojima upravlja panel za obradu, poput SAGA-e i GRASS-a, kao i za uključivanje izlaza za otklanjanje grešaka u pojedinim delovima izvornog koda.

![image6](images/changelog-2.0_sys-env-options.png)
### Mogućnost: Korisnički definisane razmere prikaza
Spisak razmera prikaza sada se može podesiti za aplikaciju i po potrebi zameniti posebnim spiskom za svaki projekat. Spisak se pojavljuje u padajućem polju `Scale` na statusnoj traci glavnog prozora, omogućavajući brz pristup poznatim razmerama za efikasan pregled i rad sa tekućim izvorima podataka. Definisane razmere mogu se izvesti u XML datoteku i uvesti u druge projekte ili drugu instalaciju QGIS-a.

![image7](images/changelog-2.0_predefined-scales.png)
## Претраживач
### Mogućnost: Unapređenja ugrađenog panela pregledača
- Direktorijumi se mogu filtrirati džokerima ili regularnim izrazima
- Novi `Project home` (nadređeni direktorijum tekućeg projekta)
- Pregled svojstava `Properties` izabranog direktorijuma u dijalogu
- Izbor direktorijuma za brzo pregledanje `Fast scan`
- Direktno dodavanje direktorijuma `Add a directory` u omiljene `Favourites` kroz dijalog za pregled sistema datoteka
- Novi `/Volumes` na Mac-u (skriveni direktorijum za pristup spoljnim diskovima)
- Nova grupa `OWS` (objedinjavanje dostupnih veza sa serverima karata)
- Otvaranje drugog pregledača (`View -> Panels -> Browser (2)`) radi prevlačenja stavki između panela pregledača
- Ikonice se sada sortiraju prema tipu grupe stavki (sistem datoteka, baze podataka, serveri karata)
- Svojstva sloja `Properties` sada imaju bolji vizuelni raspored

![image8](images/changelog-2.0_browser.png)
## Dobavljači podataka
### Mogućnost: Prerada dobavljača rasterskih podataka
Sistem dobavljača rasterskih podataka potpuno je prerađen. Jedna od najboljih novih mogućnosti je „Sloj — Sačuvaj kao…”, kojom se svaki rasterski sloj može sačuvati kao novi sloj. Pri tome možete da ga isečete, promenite mu rezoluciju i reprojektujete ga u novi koordinatni referentni sistem. Rasterski sloj možete sačuvati i kao iscrtanu sliku: na primer, ako ste jednokanalnom rasteru dodelili paletu boja, iscrtani sloj možete sačuvati kao georeferencirani RGB sloj.

![image9](images/Selection_017.png)
### Mogućnost: Podrška za Oracle Spatial
QGIS 2.0 sada podržava Oracle Spatial.

![image10](images/oracle.png)
### Mogućnost: Dodat dobavljač za Web Coverage Service
QGIS sada ima ugrađenu podršku za slojeve Web Coverage Service-a. Dodavanje WCS sloja slično je dodavanju WMS ili WFS sloja.
### Mogućnost: Podrazumevano kumulativno odsecanje rastera od 2%
Mnogi rasterski snimci imaju veliki broj ekstremnih vrednosti, zbog čega slika izgleda isprano. QGIS 2.0 donosi mnogo precizniju kontrolu iscrtavanja rastera, uključujući podrazumevano kumulativno odsecanje na 2% i 98% pri određivanju raspona boja slike. Ovde je prikazan isti snimak u QGIS-u 1.8 (levo) i QGIS-u 2.0 (desno), iscrtan sa podrazumevanim podešavanjima.

![image11](images/Selection_023.png)
### Mogućnost: Format rezultata identifikacije WMS-a
Sada je moguće izabrati format rezultata alatke za identifikaciju za WMS slojeve, ako server podržava više poznatih formata. Podržani formati su HTML, objekat (GML) i običan tekst. Ako se izabere format objekta (GML), rezultat ima isti oblik kao kod vektorskih slojeva: geometrija se može istaći, a objekat sa atributima i geometrijom kopirati u ostavu i nalepiti u drugi sloj.

![image12](images/wms-identify.png)
### Mogućnost: Podrška za WMTS
WMS klijent u QGIS-u sada podržava WMTS (Web Mapping Tile Service), uključujući izbor podskupova podataka poput vremenskih preseka. Pri dodavanju WMS sloja sa usklađenog servera bićete upitani da izaberete vremenski presek za prikaz.

![image13](images/Selection_035.png)
## Опште
### Mogućnost: Quantum GIS sada se zove samo „QGIS”
Reč „Quantum” u nazivu „Quantum GIS” nikada nije imala poseban značaj, a upotreba i naziva `Quantum GIS` i naziva `QGIS` izazivala je zabunu. Pojednostavljujemo naš projekat i u tom procesu zvanično prestajemo da koristimo reč `Quantum`: ubuduće ćemo biti poznati samo kao `QGIS` (svim velikim slovima). Uskladićemo sav kod i promotivni materijal sa ovom promenom.

![image14](images/qgis.png)
## Postavljanje oznaka
### Mogućnost: Novi sistem za postavljanje oznaka
Sistem za postavljanje oznaka potpuno je prerađen. Sada uključuje brojne nove mogućnosti, poput bačenih senki, oznaka puteva u obliku štita, mnogo više opcija povezanih sa podacima i različita poboljšanja performansi. Postepeno napuštamo stari sistem oznaka. Iako je i dalje dostupan u ovom izdanju, treba očekivati njegovo uklanjanje u nekom od narednih izdanja.

![image15](images/Layer_labeling_settings_003_1.png)
### Mogućnost: Svojstva oznaka zasnovana na izrazima
Puna snaga uobičajenih izraza za oznake i pravila sada se može koristiti i za svojstva oznaka. Skoro svako svojstvo može se definisati izrazom ili vrednošću polja, što daje veću kontrolu nad konačnim oznakama. Izrazi mogu upućivati na polje (na primer, veličina fonta može se postaviti na vrednost polja „font”) ili uključivati složeniju logiku.

Primeri svojstava koja se mogu povezati obuhvataju:
- Фонт
- Величина
- Стил
- Bafer величина

![image16](images/2013-09-05_09_44_59-qgis-dev-bin.png)
### Mogućnost: Stariji mehanizam za postavljanje oznaka označen kao zastareo
Upotreba starijeg mehanizma za postavljanje oznaka, dostupnog u QGIS-u \<= 1.8, više se ne preporučuje, odnosno označen je kao zastareo, ali nije uklonjen. Time se korisnicima omogućava da postojeće projekte prebace sa starog na novi mehanizam.

Za rad sa starijim mehanizmom u QGIS-u 2.0 važe sledeće smernice:
- Zastarela kartica za oznake uklonjena je iz dijaloga svojstava vektorskog sloja za nove projekte i otvorene starije projekte koji ne koriste taj mehanizam.
- Zastarela kartica ostaje aktivna u otvorenim starijim projektima ako je koristi bilo koji sloj. Ne nestaje čak ni kada se projekat sačuva bez slojeva na kojima je uključen stariji mehanizam za oznake.

Zastarela kartica za oznake može se uključiti ili isključiti za tekući projekat komandama u Python konzoli, na primer:

    >>> QgsProject.instance().writeEntry('DeprecatedLabels', '/Enabled', True | False)
    # or
    >>> QgsProject.instance().removeEntry('DeprecatedLabels', '/')
    
**NAPOMENA**: Postoji *veoma velika verovatnoća* da će zastareli mehanizam za oznake biti potpuno uklonjen pre sledećeg stabilnog izdanja QGIS-a. Prebacite starije projekte na novi mehanizam.

![image17](images/changelog-2.0_labels-deprecated.png)
## Легенда слоја
### Mogućnost: Vizuelne povratne informacije i opcije legende
- Ukupan broj objekata u sloju i broj objekata po simbolu
- Vektorski slojevi u režimu uređivanja sada imaju crvenu olovku koja označava nepotvrđene, odnosno nesačuvane izmene
- Aktivni sloj je sada podvučen, kako bi se prepoznao kada je izabrano više slojeva ili nije izabran nijedan
- Klik na prazno mesto van stavki liste sada poništava izbor
- Klikovi `Right-clicks` sada se pre prikazivanja kontekstnog menija obrađuju kao `left-clicks`, pa je dovoljan jedan klik umesto dva
- Grupe i slojevi mogu se po želji prikazivati podebljanim fontom
- Generisane ikonice pregleda rasterskih slojeva sada se mogu isključiti u projektima u kojima takvo iscrtavanje može biti sporo

![image18](images/changelog-2.0_visual-options.png)
### Mogućnost: Dupliranje postojećeg sloja karte
Duplirajte izabrane vektorske i rasterske slojeve u legendi karte. To odgovara ponovnom uvozu istog izvora podataka kao zasebnog sloja, uz kopiranje i nalepljivanje atributa stila i simbolike.

![image19](images/changelog-2.0_dup-layer_1.png)
### Mogućnost: Komande za uređivanje više slojeva
Korisnik sada može izabrati više slojeva u legendi i, ako među njima ima vektorskih slojeva u režimu uređivanja, sačuvati, vratiti ili otkazati tekuće nepotvrđene izmene. Te radnje mogu se primeniti i na sve slojeve, bez obzira na izbor.

![image20](images/changelog-2.0_current-edits.png)
## Uređivač rasporeda karte
### Mogućnost: HTML stavke karte
Sada možete postavljati HTML elemente na kartu.

![image21](images/Composer_1_006.png)
### Mogućnost: Podrška za više stranica
Jedan prozor uređivača rasporeda sada može da sadrži više stranica.

![image22](images/2013-09-08_22_31_33-Composer_1.png)
### Mogućnost: Izrazi u oznakama rasporeda
Stavka oznake u uređivaču rasporeda verzije 1.8 bila je prilično ograničena i podržavala je samo oznaku \$CURRENT_DATE. U verziji 2.0 dodata je potpuna podrška za izraze, koja pruža veću snagu i kontrolu nad konačnim oznakama.

Oznaka sa izrazom kao što je:

    This was printed on: [% format_date( $now, 'dd.MM.yyyy')%]
    
izračunava se pri štampanju i prikazivanju da bi se dobilo:

    This was printed on: 06.09.2013
    
Kada je uključeno generisanje atlasa, u izrazima su dostupne i vrednosti atributa trenutno aktivnog objekta, što omogućava, na primer:

    Asset ID [% "ID" %] and the Tree Type is [% "TreeType" %]
    
![image23](images/2013-09-06_09_53_30-Composer_1.png)
### Mogućnost: Automatske linije prijanjanja
Dobro poravnate stavke karte ključne su za lep izgled štampanih karata. Dodate su automatske linije prijanjanja koje omogućavaju jednostavno poravnavanje objekata u rasporedu prevlačenjem jednog objekta blizu drugog.

![image24](images/2013-09-05_10_05_01-Composer_1.png)
### Mogućnost: Ručne linije prijanjanja
Ponekad je potrebno poravnati objekte na određenom rastojanju u rasporedu. Nove ručne linije prijanjanja omogućavaju dodavanje vođica za preciznije zajedničko poravnanje objekata. Za dodavanje nove vođice jednostavno prevucite sa gornjeg ili bočnog lenjira.

![image25](images/2013-09-05_10_09_41-Composer_1.png)
### Mogućnost: Generisanje serije karata
Da li vam je nekada trebalo da generišete seriju karata? Naravno da jeste. Uređivač rasporeda sada ima ugrađeno generisanje serije karata pomoću atlasa. Obuhvatni slojevi mogu biti tačkasti, linijski ili poligonski, a atributi tekućeg objekta dostupni su u oznakama radi dinamičke zamene vrednosti.

![image26](images/Picture1.png)
### Mogućnost: Automatski pregled obuhvata u okviru karte
Želite da trenutno područje glavnog okvira karte prikažete u manjem preglednom prozoru? Sada možete. Okvir karte može da prikazuje obuhvate drugih okvira i ažurira ih pri pomeranju. U kombinaciji sa generisanjem atlasa, sada ugrađenim u uređivač rasporeda, to omogućava veoma praktičnu izradu karata. Stil preglednog okvira podešava se kao stil običnog poligonskog objekta karte, pa vaša kreativnost nije ograničena.

![image27](images/Picture1_1.png)
### Mogućnost: Mešanje slojeva
Mešanje slojeva omogućava njihovo kombinovanje na nove i zanimljive načine. Dok ste u starijim verzijama mogli samo da podesite providnost sloja, sada možete birati znatno naprednije opcije, poput „množenja”, „samo zatamnjivanja” i mnogih drugih.

Mešanje se može koristiti i u običnom prikazu karte i u uređivaču rasporeda za štampu. Kratko uputstvo za korišćenje mešanja u uređivaču rasporeda radi najboljeg iskorišćenja pozadinskih slika nalazi se u tekstu [\"Dizajn karata u starinskom stilu pomoću QGIS-a\"](http://anitagraser.com/2013/07/29/vintage-map-design-using-qgis/).

![image28](images/printcomposer_blending_1.png)
### Mogućnost: Podrška za HTML oznake
Stavci oznake u uređivaču rasporeda dodata je podrška za HTML, koja pruža još veću kontrolu nad konačnim kartama. HTML oznake podržavaju potpune CSS stilove, HTML, pa čak i Javascript, ako želite da ga koristite.

![image29](images/html.png)
### Mogućnost: Legenda rasporeda u više kolona
Legenda rasporeda sada podržava više kolona. Jedan sloj sa mnogo klasa može se po želji podeliti u više kolona. Slojevi sa jednim simbolom sada se podrazumevano dodaju kao stavke u jednom redu. Naslovu sloja ili grupe može se dodeliti jedan od tri stila: grupa, podgrupa ili skriveno. Stilovi naslova omogućavaju proizvoljno vizuelno grupisanje stavki. Na primer, sloj sa jednim simbolom može se prikazati u jednom redu ili sa naslovom sloja, kao u verziji 1.8, a simboli više uzastopnih slojeva mogu se objediniti u jednu grupu skrivanjem naslova. Oznakama se može dodati broj objekata.

![image30](images/multicolumn-legend.png)
### Mogućnost: Unapređeno upravljanje rasporedima karata
Upravljanje rasporedima karata dobilo je sledeća unapređenja:
- Naziv rasporeda sada se može zadati pri izradi, uz mogućnost korišćenja naziva drugih rasporeda kao polazne osnove
- Rasporedi se sada mogu duplirati
- Opcije `New from Template` i `Specific` u upravljaču rasporedima izrađuju raspored iz šablona koji može biti bilo gde u sistemu datoteka
- Matični projekat sada se može sačuvati direktno iz radnog prostora rasporeda
- Sve radnje za upravljanje rasporedima sada su dostupne direktno iz njihovog radnog prostora

![image31](images/changelog-2.0_composer-mngmnt.png)
## Додаци
### Mogućnost: Preuređen upravljač dodacima
U QGIS-u 1.x upravljanje dodacima bilo je donekle zbunjujuće zbog dva interfejsa: jednog za upravljanje već instaliranim dodacima i drugog za preuzimanje Python dodataka iz mrežnog skladišta. U QGIS-u 2.0 uvodimo **novi, objedinjeni upravljač dodacima**, koji pruža *jedinstveno mesto* za preuzimanje, uključivanje, isključivanje i opšte upravljanje dodacima. Korisnički interfejs je uz to veoma lep, sa bočnim karticama i lako prepoznatljivim ikonicama!

![image32](images/Plugin_Manager_024.png)
## Mogućnosti programiranja
### Mogućnost: Nova Python konzola
Nova Python konzola pruža još veću snagu: podršku za automatsko dopunjavanje, isticanje sintakse i podesive fontove. Bočni uređivač koda olakšava unos većih blokova i omogućava otvaranje i pokretanje bilo koje Python datoteke u tekućoj QGIS sesiji.

![image33](images/pyconsole.png)
### Mogućnost: Još više funkcija izraza
Kako se mehanizam izraza sve više koristi širom QGIS-a za oznake, simbole i druge mogućnosti zasnovane na izrazima, uređivaču izraza dodato je mnogo novih funkcija. Sve su dostupne kroz taj uređivač i imaju detaljnu pomoć i uputstva za lakše korišćenje.

![image34](images/2013-09-06_09_10_49-Expression_based_label.png)
### Mogućnost: Prilagođene funkcije izraza
Ako mehanizam izraza nema funkciju koja vam je potrebna, ne brinite. Nove funkcije mogu se dodati kroz dodatak pomoću jednostavnog Python API-ja.

![image35](images/2013-09-06_09_14_58-untitled__routing_-_Sublime_Text_UNREGISTERED.png)
### Mogućnost: Novi, pregledniji Python API
Python API je prerađen radi preglednijeg programiranja, usklađenijeg sa duhom Python-a. API QGIS-a 2.0 koristi SIP V2, čime se uklanja nezgrapna logika toString() i toInt() koja je ranije bila potrebna pri radu sa vrednostima. Tipovi se sada pretvaraju u izvorne Python tipove, što znatno olakšava rad sa API-jem. Atributima se pristupa na samom objektu jednostavnim navođenjem ključa, bez traženja indeksa i mapa atributa.

    >>> feature['mycolumn'] = 10
    >>> feature['mycolumn']
    10
    
Unapređen je i način čitanja objekata iz sloja, što omogućava rad u više niti u budućim verzijama.

    for feature in layer.getFeatures():
           print feature['mycolumn']
    
![image36](images/2013-09-06_09_28_08-untitled__routing_-_Sublime_Text_UNREGISTERED.png)
### Mogućnost: Kompatibilnost koda sa izdanjima verzije 1.x
Pošto je ovo glavno izdanje, API nije potpuno kompatibilan sa prethodnim izdanjima 1.x. U većini slučajeva prenošenje koda trebalo bi da bude jednostavno; za početak pogledajte [ovaj vodič](https://github.com/qgis/QGIS/wiki/Python_plugin_API_changes_from_18_to_20). Ako vam treba dodatna pomoć, obratite se dopisnoj listi programera.

![image37](images/Selection_021.png)
### Mogućnost: Python makroi projekta
Python modul sačuvan u datoteci project.qgs može se učitati, a njegove određene funkcije pokrenuti pri sledećim događajima projekta:
- `openProject()`
- `saveProject()`
- `closeProject()`

Da li će se makroi izvršavati podešava se u opcijama aplikacije.

![image38](images/changelog-2.0_project-macros_w-setttings.png)
## Симбологија
### Mogućnost: Svojstva definisana podacima
Nova svojstva definisana podacima omogućavaju upravljanje tipom, veličinom, bojom, rotacijom simbola i mnogim drugim svojstvima preko atributa objekta.

![image39](images/datadefinedproperties2.png)
### Mogućnost: Unapređeno upravljanje slojevima simbola
Novi pregled slojeva simbola koristi jasnu strukturu stabla koja omogućava lak i brz pristup svim slojevima simbola.

![image40](images/symbollayertree.png)
### Mogućnost: Podrška za providnost u definicijama boja
Na većini mesta za izbor boja QGIS sada omogućava zadavanje alfa kanala, koji određuje providnost boje. Tako možete napraviti karte lepog izgleda i lako sakriti podatke koje ne želite da korisnici vide.

![image41](images/Layer_Properties_-_nat_026_1.png)
### Mogućnost: Kontrola boja rasterskih slojeva
QGIS 2.0 omogućava precizno podešavanje izgleda rasterskih slojeva. Sada imate potpunu kontrolu nad njihovom osvetljenošću, kontrastom i zasićenošću. Postoje i opcije za prikaz rastera u sivim tonovima ili bojenje određenom bojom.

![image42](images/Layer_Properties_-_blue_marble_032.png)
### Mogućnost: Kopiranje simbolike između slojeva
Kopiranje simbolike iz jednog sloja u drugi sada je veoma jednostavno. Ako radite sa više sličnih slojeva, kliknite desnim tasterom (`right-click`) na jedan sloj, izaberite `Copy Style` u kontekstnom meniju, zatim desnim tasterom (`right-click`) kliknite na drugi sloj i izaberite `Paste-Style`.

![image43](images/Selection_034.png)
### Mogućnost: Čuvanje stilova u bazi podataka
Ako vektorske podatke čuvate u bazi, definicije stilova slojeva sada možete sačuvati direktno u njoj. To olakšava deljenje stilizovanih slojeva u organizaciji ili višekorisničkom okruženju.

![image44](images/Selection_037.png)
### Mogućnost: Podrška za prelive boja
Prelivi boja sada su dostupni na mnogim mestima u podešavanjima simbolike, a QGIS sadrži bogat i proširiv skup preliva. Možete osmisliti i sopstvene, a mnoge teme iz zbirke [cpt-city](http://soliton.vm.bytemark.co.uk/pub/cpt-city/) sada su već uključene u QGIS. Prelivi boja imaju i potpunu podršku za providnost!

![image45](images/Selection_038.png)
### Mogućnost: Prilagođeni podrazumevani stilovi za sve tipove slojeva
QGIS sada omogućava da odredite kako će se iscrtavati novi slojevi koji nemaju definisan postojeći stil `.qml`. Možete podesiti i podrazumevanu providnost novih slojeva i odrediti da li se simbolima dodeljuju nasumične boje.

![image46](images/Screen_Shot_2013-09-12_at_11.18.52_PM.png)
## Korisnički interfejs
### Mogućnost: Nova tema ikonica
Ažurirali smo temu ikonica i prešli na temu „GIS”, koja korisničkom interfejsu QGIS-a daje ujednačeniji i profesionalniji izgled.

![image47](images/Selection_001_1.png)
### Mogućnost: Bočne kartice i sklopive grupe
Ujednačili smo raspored kartica i u mnoge dijaloge uveli sklopive grupe da bismo olakšali pronalaženje opcija i bolje iskoristili prostor na ekranu.

![image48](images/Selection_005.png)
### Mogućnost: Nenametljiva obaveštenja
Često želimo nešto da vam saopštimo, a da ne prekidamo vaš rad niti vam smetamo. Novi sistem obaveštenja omogućava QGIS-u da važne informacije prikaže na žutoj traci pri vrhu prikaza karte, bez obaveze da odmah reagujete ako radite nešto drugo. Pomoću Python API-ja i programeri mogu da izrađuju takva obaveštenja, na primer iz dodataka.

![image49](images/Selection_030.png)
### Mogućnost: Prilagođeni font aplikacije i Qt stilovi
Sistemski font korisničkog interfejsa aplikacije sada se može podesiti. Svaki C++ ili Python dodatak koji je podređen QGIS grafičkoj aplikaciji ili je preuzeo i primenio njene stilove može da nasledi taj izgled. To je korisno za ispravke grafičkog interfejsa na različitim platformama i pri upotrebi prilagođenih QGIS Qt vidžeta, poput `QgsCollapsibleGroupBox`.

Generisanim stilovima QGIS grafičke aplikacije za tekuću platformu može se pristupiti nakon pokretanja pomoću sledećeg izraza u PyQGIS-u:

    qgis.utils.iface.mainWindow().styleSheet()
    
![image50](images/changelog-2.0_app-font.png)
### Mogućnost: Dijalozi i dugmad za izbor boje sa trenutnim ažuriranjem
Svako dugme za izbor boje u interfejsu sada vizuelno pokazuje da li trenutna boja ima komponentu providnosti, odnosno alfa komponentu. Novi tasteri za boje uvek otvaraju podrazumevani dijalog operativnog sistema. Ako je u `Options -> General -> Application` uključena opcija `Use live-updating color chooser dialogs`, svaka promena u dijalogu odmah se prikazuje na dugmetu za boju i, gde je primenljivo, na stavci koja se uređuje.

![image51](images/changelog-2.0_live-color-dlgs.png)
### Mogućnost: SVG napomene
U QGIS-u 2.0 sada možete dodavati SVG napomene na kartu, pričvršćene za određeno mesto ili postavljene relativno u odnosu na prikaz karte.

![image52](images/Screen_Shot_2013-09-14_at_9.39.11_AM.png)
### Mogućnost: Izrada obrazaca prevlačenjem
QGIS 2.0 podržava odličan novi sistem za izradu obrazaca za unos podataka. Pomoću uređivača obrazaca sa prevlačenjem možete napraviti pregledne obrasce sa karticama koje grupišu srodna polja. Sada je mnogo lakše prilagoditi korisnicima postupak unosa podataka.

![image53](images/Screen_Shot_2013-09-14_at_2.17.27_PM.png)
### Mogućnost: Alatka za podrazumevanu radnju
Ako koristite radnje vektorskog sloja, male zadatke koji se izvršavaju klikom na objekat, dopadaće vam se nova alatka za radnje na traci alatki. Njome birate aktivnu radnju, a zatim klikom na objekte pokrećete tu radnju.

![image54](images/Screen_Shot_2013-09-14_at_2.27.03_PM.png)

{{<content-end >}}
