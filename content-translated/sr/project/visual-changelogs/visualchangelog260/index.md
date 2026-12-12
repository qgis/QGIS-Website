---
HasBanner: false
draft: false
releaseDate: '2014-10-31'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 2.6
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 2.6{#changelog26 }
Datum objavljivanja: 2014-10-31

Dnevnik sledećeg izdanja QGIS-a 2.6.0. Dodali smo brojne nove mogućnosti i unapređenja koja najpopularniji slobodni desktop GIS čine još bogatijim i korisnijim.

Svaka nova softverska mogućnost donosi i mogućnost novih grešaka. Ako naiđete na problem sa ovim izdanjem, prijavite ga [u sistemu za praćenje grešaka QGIS-a](http://hub.qgis.org).

Želimo da zahvalimo programerima, autorima dokumentacije, testerima i svim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da to rade.

QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili se drugačije uključite u unapređivanje QGIS-a, posetite [qgis.org](https://qgis.org) i pridružite nam se!

Na kraju zahvaljujemo našim zvaničnim sponzorima na neprocenjivoj finansijskoj podršci projektu:
- **ZLATNI sponzor: Asia Air Survey, Japan** <http://www.asiaairsurvey.com/>
- SREBRNI sponzor: [Sourcepole AG, Švajcarska](http://www.sourcepole.com/)
- SREBRNI sponzor: [Pokrajina Forarlberg, Austrija](http://www.vorarlberg.at/)
- BRONZANI sponzor: [Lutra Consulting, Ujedinjeno Kraljevstvo](http://www.lutraconsulting.co.uk/)
- BRONZANI sponzor: [www.molitec.it, Italija](http://www.molitec.it/)
- BRONZANI sponzor: [www.argusoft.de, Nemačka](http://www.argusoft.de)
- BRONZANI sponzor: [www.openrunner.com, Francuska](http://www.openrunner.com)
- BRONZANI sponzor: [GKG Kassel,(Dr.-Ing. Claas Leiner), Nemačka](http://www.eschenlaub.de/)

Aktuelna [lista donatora](https://qgis.org/en/site/about/sponsorship.html#list-of-donors) sadrži sve koji su projektu uplatili veće ili manje priloge. Za zvanično sponzorstvo posetite [stranicu o sponzorstvu](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Podrška finansira polugodišnje sastanke programera, održavanje infrastrukture i ispravljanje grešaka.

Ako uživate u QGIS-u, razmotrite doprinos projektu [novcem](https://qgis.org/en/site/getinvolved/donations.html) ili [vremenom i veštinama](https://qgis.org/en/site/getinvolved/index.html)! Podstičemo vas i da podržite [posebnu kampanju](http://blog.vitu.ch/10102014-1046/crowdfunding-initiative-automated-testing) našeg programera za funkcionalan skup testova, kako bismo unapredili proveru kvaliteta i pružili najbolja moguća izdanja.

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Опште
### Mogućnost: Naziv projektne datoteke u svojstvima
U svojstvima projekta sada je vidljiva puna putanja QGIS projektne datoteke.

![](images/entries/8662dc4a69298f603dd9038d1199ab16fd25f786.webp)
### Mogućnost: Uklanjanje poslednje tačke merenja tasterima Delete i Backspace
Pri merenju površina i rastojanja neželjena temena merne linije možete ukloniti tasterima Delete ili Backspace.

![](images/entries/ed471908937cb068e2f004e7b3311f2bdf307042.webp)
### Mogućnost: Izbor povezanog objekta na karti iz vidžeta reference relacije
### Mogućnost: Vidžeti uređivača
Vidžeti uređivača dobili su više unapređenja:
- novi vidžet datuma i vremena sa NULL datumima
- tekstualno polje filtera
- ispravan rad sa NULL vrednostima
- vidžet fotografije čuva NULL vrednost
- veb vidžet čuva NULL vrednost
- tabela atributa razlikuje 0 i NULL
- podrška za sufiks u vidžetu raspona

![](images/entries/78fd27b2cf736f37bdf97694a5018f29c609c6cb.webp)
### Mogućnost: Korišćenje podskupa polja spojenog sloja
Pri izradi vektorskog spoja sada možete koristiti samo podskup povezanih polja.

![](images/entries/14023cf2ee768960d9c4a43da6e2a1624d10b3c3.webp)
### Mogućnost: Polje izraza, odnosno virtuelna polja
Kada želite izračunati atribut koji uvek odražava trenutno stanje svojstava objekta, sada možete dodati virtuelno polje zasnovano na izrazu.

![](images/entries/5fe53ad54b8d0cf8b7a22b90e733a421bb929506.webp)
### Mogućnost: Ikonica povezana sa radnjom
Pri izradi prilagođene radnje vektorskog sloja sada možete zadati i njenu ikonicu.

![](images/entries/e7bd5b306e3a72cc111a81f86a053b42679aa2f8.webp)
### Mogućnost: Dodatni tipovi i opcije izraza
- Operator `+` podržava spajanje tekstova.
- Nova ključna reč `attribute( feature, attribute_name )` dobija zadati atribut objekta.
- Nova ključna reč `$currentfeature` vraća tekući objekat.
- Nova ključna reč `$atlasfeature` vraća objekat atlasa.
- Nova ključna reč `getFeature` dobija odgovarajući objekat sloja.

![](images/entries/e2e079bec87be65ccc97055251fc2544be91aaab.webp)
### Mogućnost: Uključivanje i isključivanje klasa stepenovanih i kategorisanih iscrtavača
Određene klase sada možete isključiti bez uklanjanja.

![](images/entries/84d11c6d978775d92f6a1902092795735d1f32b3.webp)
### Mogućnost: Unapređenja legende
Završena je druga faza prerade legende i sadržaja, uključujući:
- Uređivanje API-ja za programere
- Grupe vidljivosti slojeva u stablu; novo dugme omogućava brzo prebacivanje grupa koje treba prikazati.
- Upravljanje grupama slojeva sa trake legende
- Nova opcija filtriranja legende uklanja klase koje nisu u tekućem obuhvatu prikaza. Tako legenda ne sadrži stavke koje nisu na prikazanoj karti. Dostupna je u glavnoj legendi, rasporedu i za WMS slojeve.
- Legende iscrtavača zasnovanih na pravilima sada se mogu prikazati kao pseudostablo

![](images/entries/363048a7d08ac76d35463abbef514c65031922e7.webp)
## Dobavljači podataka
### Mogućnost: Unapređenja DXF izvoza
- prikaz stabla i izbor atributa za dodelu slojeva u dijalogu
- podrška za ispunjene poligone/HATCH
- prikaz teksta kao MTEXT umesto TEXT, uključujući font, nagib i debljinu
- RGB boje kada nema tačnog podudaranja
- AutoCAD 2000 DXF (R15) umesto R12
- uklanjanje R18 testnih metoda

![](images/entries/4f615505e3fd6ec0b619278e42ecc5a3e79ac827.webp)
## Uređivač rasporeda karte
### Mogućnost: Kontrola skrivanja stavki rasporeda pri štampi i izvozu
Dodati su polje za potvrdu i dugme definisanja podacima kojima se određuje isključivanje stavke iz izvoza i štampe. Ako stavka nije označena, vidljiva je samo pri oblikovanju rasporeda.

![](images/entries/f334447d13ee49a6c4c5cb4322e3f12824643416.webp)
### Mogućnost: Kontrola štampanja stranica sa praznim okvirima
Za tabelarne i HTML okvire polje za potvrdu sada određuje da li se stranica izvozi kada je okvir prazan.

![](images/entries/1500ba6abdf5b314c760ebfc63e460731dcc5110.webp)
### Mogućnost: Panel stabla stavki
Panel stabla omogućava izbor, skrivanje i prikaz stavki, zaključavanje i otključavanje i uređivanje ID-a dvostrukim klikom. Redosled se može menjati prevlačenjem.

![](images/entries/52b70bdf87d21a13c00798458bab6347dddd7910.webp)
### Mogućnost: Veća kontrola izgleda strelica i linija rasporeda
- Linije koriste dijalog stila linijskog simbola
- Korisnički definisane boje ispune i konture glave strelice
- Korisnički definisana širina konture glave strelice

![](images/entries/49757b3cc09839edb8af38f1cb1317458f279110.webp)
### Mogućnost: Stavke rasporeda definisane podacima
Mnoga svojstva stavki sada se kontrolišu povezivanjem sa podacima, uključujući:
- Providnost i režim mešanja.
- Rotaciju stavke.
- Razmeru, obuhvat i rotaciju karte.
- Marginu objekta atlasa.
- Veličinu i položaj stavke.
- Veličinu, orijentaciju i broj stranica.

![](images/entries/9f321489cd9c90eb4d66e577680fc5467756e58e.webp)
### Mogućnost: Udaljeni URL kao izvor slike rasporeda
Slike rasporeda sada podržavaju udaljeni URL kao izvor, koji može biti definisan podacima.

![](images/entries/05cd7008c231df3b3af874753b840669a605cb0f.webp)
### Mogućnost: Unapređenja tabela rasporeda
- Podešavanje boje fonta zaglavlja i sadržaja.
- Podela tabele između više okvira radi raspoređivanja sadržaja po kolonama ili stranicama.
- Prikaz zaglavlja u prvom, svim ili nijednom okviru.
- Ručna kontrola širine kolona.
- Novi izvori tabele, uključujući tekući objekat atlasa i podređene objekte relacije.
- Izbor ponašanja prazne tabele: skrivanje cele tabele, prikaz praznih ćelija ili zadate poruke u telu.
- Filtriranje objekata tabele na one koji presecaju tekući objekat atlasa.
- Polje za uklanjanje dupliranih redova.

Tabele postojećih projekata ne pretvaraju se automatski u novi format. Da bi se nova podešavanja pojavila, tabelu treba ponovo dodati u raspored.

![](images/entries/9ccb75b2110daf0c95a3fba31ac18144c1345f0e.webp)
### Mogućnost: Unapređenja uređivača rasporeda
Uređivač rasporeda za štampu dobio je više unapređenja u QGIS-u 2.6.
- Promena druge boje ispune razmernika
- Shift pri crtanju linija i strelica ograničava uglove na horizontalne, vertikalne ili 45 stepeni
- Shift pri crtanju ostalih novih stavki ograničava oblik na kvadrat, a Alt započinje crtanje od središta
- Desni klik više ne zaključava i otključava stavke; to se radi u novom panelu. Zaključane stavke ne mogu se birati u prikazu rasporeda, pa je moguć rad sa onima ispod njih.
- Alt sa strelicama pomera stavke za 1 piksel
- Destruktivno „Učitaj iz šablona” zamenjeno je nedestruktivnom radnjom „Dodaj stavke iz šablona”

![](images/entries/a7267ed637121bc9be70c5fa0afd2a63f9790bc7.webp)
### Mogućnost: Bolje prijanjanje stavki
Pragovi prijanjanja sada su u pikselima, što omogućava finije pomeranje i promenu veličine pri uvećanju. Stavke u grupi više se ne koriste za automatske linije prijanjanja.

![](images/entries/8e43479380c28942345f3d9500dd956bd13f43e8.webp)
### Mogućnost: Više preglednih okvira za jednu kartu
Ponekad je korisno prikazati više preglednih okvira, na primer za lokalni, regionalni i globalni položaj karte. Od QGIS-a 2.6 to postižete dodeljivanjem proizvoljnog broja karata preglednoj ulozi u rasporedu.

![](images/entries/88b55cc5f5e7cfb62486fe3b4867b7133ae66953.webp)
### Mogućnost: Unapređenja HTML stavke
HTML stavka rasporeda ima nove korisne opcije:
- Ručni unos HTML izvora
- Izračunavanje QGIS izraza u HTML izvoru pre iscrtavanja
- URL HTML izvora definisan podacima
- Korisnički stilovi za zamenu HTML stilova

![](images/entries/7ed388f0c775b738648b2bd6eb6be0a75fa5816a.webp)
### Mogućnost: Unapređenja mreže karte u rasporedu
- Više mreža sa različitim svojstvima.
- Kombinovanje reprojektovanih mreža i mreža geografske širine i dužine.
- Standardna QGIS simbolika za linije mreže i drugo.
- Novi stil samo okvira i oznaka iscrtava okvir i oznake bez linija mreže i drugih oznaka preko karte.
- Kontrola strana stavke karte na kojima se iscrtava okvir.
- Novi stilovi crtica okvira: unutrašnje, spoljašnje ili obe vrste.
- Unapređene oznake mreže sa mnogo novih formata.
- Oznake mreže sada koriste tipografski ispravne jednostruke i dvostruke prim znake.

![](images/entries/eeb61d7da3d3f95283b1bb47545cbdff9cc334ae.webp)
## Обрада
### Mogućnost: Mrežna zbirka modela i skripti
Modeli i skripte mogu se preuzeti iz mrežne zbirke i instalirati direktno iz interfejsa Obrade. Zbirka će se proširivati prilozima korisnika.

![](images/entries/23e357ca0e559a33a7872206b306c0b1fbdb4b7d.webp)
### Mogućnost: Nova realizacija modelara
Modelar je ponovo napisan i nudi dodatne funkcije, poput ugnježđivanja bez ograničenja dubine. Modeli se čuvaju kao JSON datoteke, uz očuvanu kompatibilnost sa starim modelima. Ulazi i algoritmi mogu se prevlačiti na graf modelara.

![](images/entries/72bb8beaf97133424d1e68da67ae6fe79ea6faf6.webp)
## Mogućnosti programiranja
### Mogućnost: API promene QGIS vidžeta
Radi ujednačavanja naziva vidžeta uvedene su manje API promene. Gotovo svi vidžeti uređivanja preimenovani su dodavanjem „Wrapper” na kraj naziva. Konkretno:
- QgsCheckboxWidget -\> QgsCheckboxWidgetWrapper
- QgsClassificationWidget -\> QgsClassificationWidgetWrapper
- QgsColorWidget -\> QgsColorWidgetWrapper
- QgsEnumerationWidget -\> QgsEnumerationWidgetWrapper
- QgsFilenameWidget -\> QgsFilenameWidgetWrapper
- QgsHiddenWidget -\> QgsHiddenWidgetWrapper
- QgsPhotoWidget -\> QgsPhotoWidgetWrapper
- QgsRangeWidget -\> QgsRangeWidgetWrapper
- QgsTexteditWidget -\> QgsTexteditWrapper
- QgsUniquevalueWidget -\> QgsUniquevalueWidgetWrapper
- QgsUuidWidget -\> QgsUuidWidgetWrapper
- QgsValuemapWidget -\> QgsValuemapWidgetWrapper
- QgsValuerelationWidget -\> QgsValuerelationWidgetWrapper
- QgsWebviewWidget -\> QgsWebviewWidgetWrapper

## QGIS Server
### Mogućnost: Bolje pretraživanje GetFeatureInfo zahtevom
<https://github.com/qgis/QGIS/commit/8888c5f0c0e0ffdf23453a20addf6abaf125845d>
### Mogućnost: Podešavanje preciznosti geometrijskih atributa GetFeatureInfo
## Симбологија
### Mogućnost: Bolji izbor nasumičnih boja
Algoritam nasumičnih boja klasifikovanog iscrtavača unapređen je tako da se generisane boje jasnije međusobno razlikuju.

![](images/entries/ec29c9d6eb23d01b4dbbae32a6e20fe0b1f48198.webp)
### Mogućnost: Unapređenja interfejsa simbolike
- Svojstva sloja simbola zadržavaju se pri promeni njegovog tipa kad god je moguće.
- Dugme za uređivanje preliva od ivice i običnih preliva boja.
- Automatsko ažuriranje oznaka i granica susednih raspona.
- Automatsko pretvaranje kategorisanih i stepenovanih klasa pri prelasku na iscrtavač zasnovan na pravilima.
- Jedinice i broj decimala u oznakama stepenovanog iscrtavača.
- Bolji odziv na promene preliva, obrtanje preliva i druge opcije interfejsa.
- Zadržavanje simbola pri prelasku između jednostavnog, stepenovanog, kategorisanog i drugih iscrtavača.
- Bolje oznake režima izračunavanja standardne devijacije.

![](images/entries/08305d5131c28c45b400662267ff0d174ef9c8ce.webp)
## Korisnički interfejs
### Mogućnost: Uređivač koda sa isticanjem sintakse
Za uređivače Python skripti, izraza, filtera, HTML-a i CSS-a rasporeda

![](images/entries/54b470a064d65d6d65aa66a8feece43ba8cbf6c4.webp)
### Mogućnost: Palete boja
Sada možete definisati sopstvene palete boja za QGIS.
- Globalna korisnička paleta u dijalogu opcija.
- Paleta projekta u njegovim svojstvima.
- Boje u menijima dugmadi i novom biraču boja.
- Uvoz i izvoz boja u GPL datoteku palete.

![](images/entries/a156f408d7a87fc930095c8fd68e9fba0fc0a817.webp)
### Mogućnost: Novi dijalog za izbor boje
Novi prilagođeni QGIS birač boje uključuje:
: - Klizače tona, zasićenosti, vrednosti i crvene, zelene i plave komponente.
  - Alfa klizač.
  - Kopiranje i lepljenje HTML kodova boje u različitim formatima.
  - Pregled prethodne i nove boje, sa alfa prikazom.
  - Interaktivni dvodimenzionalni preliv.
  - Kružni i trougaoni birač tona.
  - Uredive palete, izradu novih i GPL uvoz i izvoz.
  - Trenutno uzorkovanje boje na zadatom poluprečniku, zavisno od podrške operativnog sistema.
  - Prevlačenje boja između aplikacija, zavisno od podrške operativnog sistema.
  - Isključivanje dijaloga i korišćenje izvornog sistemskog birača.

![](images/entries/7189c0fe2d1ff3fdc63c531a02f74b5d32b70bfd.webp)
### Mogućnost: Pojedinačni izbor objedinjen sa izborom pravougaonikom
Alatka pojedinačnog izbora objedinjena je sa pravougaonom. Za jedan objekat uključite pravougaonu alatku i kliknite na objekat umesto prevlačenja pravougaonika.

![](images/entries/f8a68fcdfcaa59e6162185acb5c92edb9145c881.webp)
### Mogućnost: Ponašanje dodavanja sloja u prikaz karte
U mnogim dijalozima koji izrađuju sloj, opcija „Dodaj sloj u prikaz karte” sada je podrazumevano uključena, pa se sloj automatski dodaje.

![](images/entries/f36f5912d2422a439d67b1a743fe81588e709dfb.webp)
### Mogućnost: Ikonice veličine 48 i 64
Za uređaje na dodir ili korisnike koji vole velike ikonice sada se može izabrati veličina do 64 x 64 piksela.

![](images/entries/3be3f51da2f54a8395f054f757f9fae1948a6103.webp)
### Mogućnost: Nova dugmad za boje
Ovo je jedna od najkorisnijih novina QGIS-a 2.6, naročito za kartografiju. Dugmad za boju širom QGIS-a dobila su padajuće menije, uzorke, podrazumevane boje i drugo. Padajuća stavka desno otvara brze opcije, a dugme levo standardni dijalog izbora boje.

![](images/entries/54c211513bc86d00a5bce01a17476481937e0fbe.webp)
### Mogućnost: Kontekstni meni alatke identifikacije
Pri radu alatkom identifikacije sada možete desnim klikom na kartu uključiti kontekstni režim. U meniju birate tipove objekata za identifikaciju ili sve tipove.

![](images/entries/c395c2ce4964826458a721a8a3f89cb7dc2853b5.webp)

{{<content-end >}}
