---
HasBanner: false
draft: false
releaseDate: '2018-06-22'
section: project
sidebar: true
title: Pregled izmena za QGIS 3.2
type: visual-changelog

---
{{<content-start >}}
# Pregled izmena za QGIS 3.2{#changelog32 }
![image1](images/projects/8f04d904f903b8bff930e6c968fe46928e6cc012.png)

Datum objavljivanja: 2018-06-22

Najbolje izdanje QGIS-a do sada! QGIS 3.2 donosi ogromnu listu izmena, čije ćemo najvažnije stavke pokušati da predstavimo ovde. Kao i uvek, podsećamo da je QGIS projekat otvorenog koda. Ako ste u mogućnosti, razmotrite podršku našem radu kroz [donacije]({{< ref "/funding/donate.md" >}}), [podržavajuće članstvo]({{< ref "/funding/membership.md" >}}) ili doprinose kodu, dokumentaciji, veb sajtu i drugim oblastima.

**Zahvalnice**

Zahvaljujemo programerima, autorima dokumentacije, testerima i svim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da to rade. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili se drugačije uključite u unapređivanje QGIS-a, posetite [qgis.org](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i članovi pokrovitelji. Aktuelni donatori nalaze se na [listi donatora]({{< ref "/funding/donate.md" >}}). Za zvanično članstvo posetite [stranicu pokrovitelja]({{< ref "/funding/membership.md" >}}). Podrška finansira polugodišnje sastanke programera, infrastrukturu i ispravke grešaka. Potpuna lista sadašnjih pokrovitelja nalazi se u nastavku — veliko hvala svima!

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Sponzori QGIS verzije 3.2
Posebno hvala svim našim [podržavajućim članovima, sponzorima i donatorima]({{< ref "/funding/membership.md" >}}) koji su pomogli da ovo izdanje postane moguće!
## Опште
### Mogućnost: novi komprimovani format projekta .qgz sada je podrazumevan
QGZ je dodat kao opcioni format u verziji 3.0. Njegovo postavljanje za podrazumevani format znatno će olakšati razvoj kontejnera koji može ugraditi resurse poput SVG slika, podataka za rad van mreže u GPKG-u, skala boja, dodataka ili skripti.

![image29](images/entries/15e0d291ccc9722a61ed5d2611d3ac4c0eef3685.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [OSLANDIA - Paul Blottiere](https://github.com/pblottiere)
### Mogućnost: filtriranje vrednosti polja u uređivaču upita
Pri pravljenju novog filtera izraza u uređivaču upita sada možete filtrirati panel pretpregleda vrednosti polja.

![image30](images/entries/731d930d07ca6d35f6bff727ef94a6322fcf21d0.gif.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Salvatore Larosa](https://github.com/slarosa)
### Mogućnost: karta preko celog ekrana prečicom Ctrl-Shift-Tab
Pored Ctrl-Tab, sada možete koristiti Ctrl-Shift-Tab za prikaz karte i SAMO karte, bez traka alata i dugmadi, pa čak i bez naslova prozora u kombinaciji sa F11. Odlično za projekciju karte preko celog ekrana projektorom ili na velikim ekranima. Uvećavanje i pomeranje i dalje rade! Zasnovano na radu autora Mathieu Pellerin.

![image31](images/entries/e05bfa8d423465a0ec6697fac1d21dfeee177aea.png.400x300_q85_crop.webp)

Ovu mogućnost je razvio Richard Duivenvoorde
## Алати карте
### Mogućnost: alat za pojednostavljivanje sada može i zaglađivati objekte
Alat karte za pojednostavljivanje objekata preimenovan je u „Pojednostavi/zagladi objekte“ i sada podržava interaktivno zaglađivanje.

![image2](images/entries/eca7851f8710661b929a99722afd28707f5926b3.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: dodatne opcije alata za identifikaciju
Uz nova poboljšanja, korisnik sada može identifikovati više objekata alatima sličnim alatima za izbor.

Razvoj ove mogućnosti finansirali su Leicestershire County Council i East Hampshire District Council

Ovu mogućnost razvili su [Martin Dobias i Viktor Sklencar](https://www.lutraconsulting.co.uk)
### Mogućnost: čuvanje proširenog i skupljenog stanja čvorova u temama karte
Svaka tema karte beleži i koji su slojevi, grupe i stavke legende prošireni. Pri izboru teme njihovo prošireno ili skupljeno stanje primenjuje se na stablo slojeva.

![image3](images/entries/0cfc7d80448436d67a4b1e92773e66eda5900a57.PNG.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirala je [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) u okviru projekta ERIKUS](https://www.arpa.piemonte.it/)

Ovu mogućnost razvili su [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) i [Faunalia](https://www.faunalia.eu)
### Mogućnost: automatsko uvećavanje na izbor za nove prikaze karte
Novi prikaz karte može se podesiti da se automatski uvećava na trenutni izbor. Može se kombinovati sa različitim temama karte, kao u ovom primeru.

![image4](images/entries/17848d809ce5a999115619ace229b6f07dba272a.PNG.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Technology One](https://www.technologyonecorp.com/)

Ovu mogućnost razvio je [Nathan Woodrow](https://nathanw.net/)
### Mogućnost: izbor metode pojednostavljivanja u alatu karte
Omogućava primenu različitih tehnika u interaktivnom alatu za pojednostavljivanje, uključujući kartografski pogodniji Visvalingam algoritam.

![image5](images/entries/085ad891fdc2b416a89603a6962544d165f2cef1.PNG.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: uvećavanje na povezane objekte iz obrazaca
Novo dugme pojavljuje se u podobrascu atributa kada se u povezanoj tabeli izabere jedan ili više zapisa. Dugme uvećava kartu na te objekte ako imaju geometriju.

![image6](images/entries/697d671bf6227445e10f9c899c0740b4225c1e7f.PNG.400x300_q85_crop.webp)

Ovu mogućnost je razvio Jürgen Fischer
### Mogućnost: kartezijanske površine, dužine i obimi u rezultatima identifikacije
U QGIS-u 3.2 panel rezultata identifikacije odvojeno prikazuje elipsoidne i kartezijanske površine, dužine i obime. Prikaz dva različita merenja pomaže korisnicima da razumeju moguće probleme pri računanju površina i rastojanja usled pogrešnog izbora projekcije ili elipsoida.

![image7](images/entries/28e185f928be7d08fd2971828a1daed53c224394.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Izrazi
### Mogućnost: Nove funkcije izraza
- color_grayscale_average()
- color_mix_rgb()
- flip_coordinates()
- wedge_buffer()
- tapered_buffer()
- buffer_by_m()

Nove promenljive:
- \@project_home
- \@project_author
- \@project_abstract
- \@project_creation_date
- \@project_identifier
- \@project_keywords

Ovu mogućnost razvili su Mathieu Pellerin i Nyall Dawson
### Mogućnost: korisniji uređivač izraza
Uređivač izraza sada olakšava pravljenje izraza u QGIS-u!
- Uređivač sada prikazuje opis vrednosti određenih podacima, uključujući opseg očekivanih vrednosti izraza
- Ctrl+klik na naziv funkcije u trenutnom izrazu automatski otvara pomoć za tu funkciju
- Sada prikazuje oznake delova izraza sa greškama
- Prikazuje potpunu listu poruka o greškama dobijenih analizom izraza

![image8](images/entries/a296b411a0950f6bbd9af3c3cffec90b509b6e78.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Technology One](https://www.technologyonecorp.com/)

Ovu mogućnost razvio je [Nathan Woodrow](https://nathanw.net/)
## Korisnički interfejs
### Mogućnost: indikatori filtriranih slojeva karte u panelu slojeva
Stablo slojeva glavnog prozora dobija indikatore koji se prikazuju kada je na vektorski sloj primenjen filter. To korisnicima olakšava razumevanje da gledaju samo podskup podataka. Klik na ikonu indikatora otvara uređivač upita.

Dodaje mali okvir za prikaz dodatnih ikona pored naziva slojeva i grupa u stablu slojeva. Indikatori mogu imati tekst oblačića sa savetom radi dodatnog objašnjenja. Pri kliku na indikator emituje se signal i mogu se definisati prilagođene radnje. Ideja je da se indikatori ubuduće koriste za nenametljivo prikazivanje različitih informacija, na primer:
- sloj karte sa neispravnim geometrijama
- sloj karte sa izuzecima pri reprojekciji u hodu
- sloju karte nedostaje izvor podataka
- sloj karte sa neispravnim CRS-om

![image9](images/entries/ff2206aa7147ca68357ea4e3a1354bc231fb49cc.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirala je [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) u okviru projekta ERIKUS](https://www.arpa.piemonte.it/)

Ovu mogućnost razvili su [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) i [Faunalia](https://www.faunalia.eu)
### Mogućnost: Prilagođavanje prefiksa filtera pretraživača
Prefiksi filtera pretraživača sada se mogu prilagoditi u podešavanjima aplikacije na kartici „Pretraživač”.

![image10](images/entries/d45b0ff62c8013eed8171c3bc42c9cdacc7dac10.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirala je [švajcarska grupa korisnika QGIS-a](https://qgis.ch)

Ovu mogućnost je razvio [Denis Rouzaud, OPENGIS.ch](https://opengis.ch)
### Mogućnost: Otvaranje vektorskih i rasterskih podataka sa HTTP(S), FTP ili servisa u oblaku
U verziji 3.2 paneli za vektorske i rasterske podatke u upravljaču izvorima podataka ažurirani su radi jednostavnijeg otvaranja skupova podataka sa HTTP(S), FTP ili servisa u oblaku. Uključena je osnovna HTTP(S) autentifikacija.

![image11](images/entries/06e06201fb4db385ae14d6932353ce0b0b035e83.jpg.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Brzi kalkulator u traci pretraživača
QGIS 3.2 omogućava izračunavanje jednostavnih izraza, zapravo BILO KOG QGIS izraza, uključujući agregatne funkcije, unosom „= ” pa izraza u traku pretraživača. Ako je izraz ispravan, korisniku se nudi kopiranje rezultata u ostavu.

Na primer, unos „= 10/3” prikazuje stavku „Kopiraj '3.3333333' u ostavu”.

![image12](images/entries/873ea8846c5f2f2cea56e8d4602bb41ac0567d7d.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Prečice za uključivanje i isključivanje panela
Prečica Ctrl+{no}

Razvoj ove mogućnosti finansirao je [Technology One](https://www.technologyonecorp.com/)

Ovu mogućnost razvio je [Nathan Woodrow](https://nathanw.net/)
### Mogućnost: Pretraga prostornih obeleživača
Omogućava pretragu prostornih obeleživača. Dvostruki klik na rezultat uvećava prikaz na obeleživač.

Kratak video: <https://www.youtube.com/watch?v=ymW4TU8QWy4>

Novi filter koristi prefiks „b”, a prikazni naziv je tr( „Prostorni obeleživači” ).

Ovu mogućnost je razvio Klavs Pihlkjær
### Mogućnost: Radnje zatvaranja i vraćanja projekta
U meni „Projekat” dodate su dve nove radnje
- „Zatvori”: zatvara aktivni projekat i vraća QGIS prozor na spisak nedavnih projekata
- „Vrati”: vraća aktivni projekat na poslednje sačuvano stanje, odbacujući sve nesačuvane izmene

![image13](images/entries/3801ee06f51aa6517fd1c4a5de5eafffd4114f71.png.400x300_q85_crop.webp)

Ovu mogućnost razvili su Nathan Woodrow i Nyall Dawson
### Mogućnost: Oznaka nesačuvanih izmena u naslovnoj traci
QGIS 3.2 sada prati uobičajeni obrazac korisničkog interfejsa: prefiksom „\*” uz naziv projekta u naslovnoj traci označava da postoje nesačuvane izmene. Tako se jednim pogledom može videti da li rad treba sačuvati!

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Podesivo kašnjenje oblačića karte
Ovu mogućnost je razvio jdugge
### Mogućnost: Premeštanje sloja ili grupe na vrh panela slojeva
Premešta izabrane slojeve ili grupe na vrh panela slojeva.

Ovu mogućnost je razvila Mie Winstrup
### Mogućnost: Dugme za kopiranje sadržaja panela statistike u ostavu
Izlaznu tabelu panela statistike sada je moguće kopirati u ostavu.

![image14](images/entries/0d1f4be90052251c05a1fc351dd099aaa92c65f7.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Pretraga podešavanja, opcija i stranica svojstava projekta iz pretraživača
Kratak video: <https://www.youtube.com/watch?v=duB2YekUmV0>

Novi filter koristi prefiks „s”, a prikazni naziv je tr( „Podešavanja” ).

Ovu mogućnost je razvio Klavs Pihlkjær
### Mogućnost: Oznake ugrađenih slojeva i grupa
Ugrađeni slojevi i grupe projekta sada imaju praktičnu oznaku „ugrađeno”, pa je odmah jasno koje su stavke ugrađene u projekat.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Симбологија
### Mogućnost: Lepše boje novih slojeva
Nasumične boje novih slojeva više nisu potpuno proizvoljne, već se biraju iz pripremljene palete vizuelno prijatnih boja. Recite zbogom slojevima ružne zelenkaste boje!

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Приказивање
### Mogućnost: Unapređeno obaveštenje o autorskim pravima na karti
- Podrška za izraze u tekstu autorskih prava.
- Unapređene opcije oblikovanja teksta, uključujući senke, konture, pozadine i drugo.

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Prilagodljiva veličina i porodica fonta razmernika u glavnom prozoru
Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Prilagođena SVG putanja i veličina strelice severa
Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
## Upravljanje podacima
### Mogućnost: Osvežavanje materijalizovanog pogleda
Materijalizovani pogled sada možete osvežiti desnim klikom na njega u pregledaču.

![image15](images/entries/125ee6837700d992fb8b6452ab1b346ba96c5cce.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Etienne Trimaille](https://github.com/Gustry)
### Mogućnost: Podrška za Z i M pri uređivanju bez internet veze
Uređivanje bez internet veze sada podržava i slojeve sa koordinatama Z i M.

Razvoj ove mogućnosti finansirao je [Oester Messtechnik](https://messtechnik.ch/)

Ovu mogućnost je razvio [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Mogućnost: Metapodaci QGIS projekata
Nastavljajući rad na metapodacima započet u QGIS-u 3.0, verzija 3.2 podržava metapodatke projekata. U svojstvima projekta mogu se zadati detaljni metapodaci: sažeci, ključne reči, kontakt podaci, veze i drugo.

![image16](images/entries/eb1394b46bf05e8a9b6be480cac4382c2f22a865.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirala je Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) u okviru projekta ERIKUS

Ovu mogućnost razvili su [Nyall Dawson (North Road)](https://north-road.com) i [Faunalia](https://www.faunalia.eu)
## Obrasci i vidžeti
### Mogućnost: Više kolona u vidžetu veze vrednosti sa višestrukim izborom
Vidžet veze vrednosti sa uključenim višestrukim izborom sada podržava više kolona, čime se bolje koristi horizontalni prostor ekrana.

![image17](images/entries/5fb9e551ed835b45161f3a2e9a94320dc50d5b97.gif.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Grundbuch- und Vermessungsamt des Kanton Zug](https://www.zg.ch/behoerden/direktion-des-innern/grundbuch-und-vermessungsamt/gis-fachstelle)

Ovu mogućnost je razvio [David Signer, OPENGIS.ch](https://opengis.ch)
### Mogućnost: URL za prilagođene obrasce atributa (UI datoteka)
UI datoteka preuzima se pri prvom korišćenju u svakoj sesiji, što olakšava distribuciju ažuriranih UI datoteka klijentima.

Razvoj ove mogućnosti finansirao je [SIRS](http://www.sirs-fr.com)

Ovu mogućnost je razvio [Denis Rouzaud, OPENGIS.ch](https://opengis.ch)
### Mogućnost: Kaskadni obrasci sa postupnim sužavanjem izbora
QGIS 3.2 uvodi podršku za kaskadne obrasce, u kojima dostupne vrednosti jednog polja zavise od vrednosti drugih. Korisnici mogu praviti izraze veze vrednosti zasnovane na trenutnoj vrednosti drugog polja istog obrasca. Kada korisnik izmeni vrednost, izbori svih povezanih polja filtriraju se prema novoj vrednosti, omogućavajući hijerarhijsko, odnosno kaskadno filtriranje unutar obrasca.

![image18](images/entries/5990ff168d5b6b41176de4fa487964b97c32fafc.gif.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirali su Grant Boxer, NaturalGIS, Tudor Bărăscu, NotioGIS, République et canton de Neuchâtel, Arpa Piemonte, Nelson Silva, danska grupa korisnika QGIS-a, Bo Victor Thomsen i Lene Fischer, North River Geographic

Ovu mogućnost je razvio [Alessandro Pasotti (North Road)](https://north-road.com)
## Легенда слоја
### Mogućnost: Dodatni tekst iznad simbola vektorskih slojeva
Ova mogućnost omogućava dodavanje dodatnih informacija uz simbole u legendi.

![image19](images/entries/2e1e6a3c4b154c35642096a4c2235c2b2d706200.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirala je [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) u okviru projekta ERIKUS](https://www.arpa.piemonte.it/)

Ovu mogućnost razvili su [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) i [Faunalia](https://www.faunalia.eu)
### Mogućnost: Kopiranje i nalepljivanje grupa i slojeva između QGIS projekata.
Omogućeno je kopiranje i nalepljivanje grupa i slojeva između projekata i profila.

Ovu mogućnost razvio je [Salvatore Larosa](https://github.com/slarosa)
## Uređivač rasporeda karte
### Mogućnost: Izvor tabele definisan podacima za stavke tabele atributa
Kada je izvor tabele atributa podešen na „Objekti sloja”, vektorski sloj iz kog se uzimaju objekti sada može biti definisan podacima.

Svi postojeći atributi tabele, odnosno podešavanja kolona, ostaju očuvani, pa će izbor sloja sa drugačijim poljima rezultovati praznim kolonama.

Razvoj ove mogućnosti finansirao je [Kartoza/InaSAFE](http://kartoza.com/en/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Metapodaci projekta ugrađeni u izvoz rasporeda
Čuvanje rasporeda za štampu u SVG, PDF ili sliku sada ugrađuje metapodatke projekta u nastalu datoteku. Podržani elementi metapodataka zavise od izvoznog formata.

Razvoj ove mogućnosti finansirala je Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) u okviru projekta ERIKUS

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Bolje oblikovanje teksta razmernika
QGIS 3.2 omogućava upotrebu svih opcija oblikovanja u tekstu razmernika, na primer bafera, senki i oblika pozadine.

Nečitljiv tekst razmernika odlazi u prošlost!

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Обрада
### Mogućnost: Unapređen algoritam „Spoji po tabeli atributa”
Algoritam „Spoji po tabeli atributa” sada podržava spajanje jedan prema više, uz izradu zasebnih objekata za svako podudaranje, kao i odbacivanje zapisa koji se ne mogu spojiti. Može se zadati i prefiks spojenih polja.

![image20](images/entries/93dd2a52ae3ed2b7a3842f6379d033fabc7932fe.png.400x300_q85_crop.webp)

Ovu mogućnost razvili su [Mathieu Pellerin, Nyall Dawson](http://www.imhere-asia.com/)
### Mogućnost: Učitavanje skripte iz šablona
Nova opcija za učitavanje skripti obrade iz prilagođenog šablona

![image21](images/entries/fce801da5d7b82a1038f19d603d64046e6a399a0.gif.400x300_q85_crop.webp)

Ovu mogućnost je razvio [Matteo Ghetta (Faunalia)](http://www.faunalia.eu/)
### Mogućnost: Algoritam filtriranja objekata za modele obrade
Dodat je novi algoritam za filtriranje objekata u modelaru obrade. Omogućava filtriranje objekata izvora prema izrazima i slanje podudarnih objekata na različite izlaze kao konačne rezultate ili u različite tokove algoritama radi dalje obrade.

Više informacija pročitajte u [ovom članku](http://www.opengis.ch/2018/05/28/how-to-filter-features-in-qgis-using-the-graphical-processing-modeler/).

![image22](images/entries/3b1e5e0d5b1874d2e3f0cbb8070eb82dedd89a4e.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirala je [švajcarska grupa korisnika QGIS-a](https://qgis.ch)

Ovu mogućnost je razvio [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Mogućnost: Zonski histogram
Novi algoritam dodaje polja sa brojem pojavljivanja svake jedinstvene vrednosti rasterskog sloja unutar zona definisanih poligonima.

![image23](images/entries/577c3ed7ed7875d51e968a135bfd532f97d692c8.jpg.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Prenos algoritama Unija, Razlika i Presek u C++
Izvorni QGIS algoritmi geoobrade preneti su iz Python-a u C++. Pored ubrzanja, ovim ažuriranjem otklonjeno je i nekoliko grešaka.

Razvoj ove mogućnosti finansirao je [InaSAFE DFAT](https://www.dfat.gov.au/)

Ovu mogućnost je razvio [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Mogućnost: Algoritam „Projektuj tačke (kartezijanski)”
Novi algoritam obrade projektuje tačke ulaznog tačkastog sloja za zadato rastojanje i pravac (azimut). Podržava dinamičke parametre rastojanja i pravca, koji se mogu preuzeti iz polja ili izraza.

Razvoj ove mogućnosti finansirao je [Nyall Dawson (North Road)](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Dinamičke vrednosti parametara za više algoritama
QGIS 3.2 proširuje rad iz verzije 3.0 na dinamičke parametre pojedinih algoritama obrade. Oni omogućavaju zadavanje vrednosti parametrima pomoću izraza ili vrednosti polja tokom izvršavanja algoritma, pa se, na primer, veličina bafera dinamički izračunava za svaki objekat.

U verziji 3.2 sledeći algoritmi podržavaju dinamičke parametre:
- Избриши рупе
- Ukloni duplirana temena
- Поједностављивање
- Заглади
- Prijanjanje na mrežu
- Подела на мање делове
- Трансект
- Транслација

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam višestrukog prstenastog bafera sa stalnim rastojanjem
Novi algoritam izračunava bafer sa više prstenova za sve objekte ulaznog sloja, koristeći stalno ili dinamičko rastojanje i broj prstenova.

Ovu mogućnost razvio je Alex Bruy
### Mogućnost: Novi algoritmi pretvaranja krivih u segmente
U QGIS-u 3.2 Obradi su dodata dva algoritma za pretvaranje zakrivljenih geometrija u segmente.

„Segmentacija prema najvećem rastojanju”: zadaje se najveće dozvoljeno odstupanje između izvorne krive i segmentiranog prikaza.

„Segmentacija prema najvećem uglu”: zadaje se najveći dozvoljeni centralni ugao između temena ispravljene geometrije, odnosno ugao od centra izvornog luka do uzastopnih izlaznih temena linearizovane geometrije.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Izrada tačaka na svim delovima poligona
Algoritmi „Centroid” i „Tačka na površini” imaju novu opciju za izradu tačke za svaki pojedinačni deo ulazne geometrije.

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Algoritam za rotiranje objekata
Novi algoritam omogućava rotiranje objekata za zadati ugao oko određene tačke ili centroida svakog pojedinačnog objekta.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Vijugavost linije u algoritmu „Dodaj geometrijske atribute”
Algoritam „Dodaj geometrijske atribute” sada računa vijugavost i pravolinijsko rastojanje za linijske slojeve.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Uvoz fotografija sa geografskim oznakama
U QGIS-u 3.2 Obradi je dodat algoritam „Uvezi fotografije sa geografskim oznakama”. Pregleda izabrani direktorijum radi pronalaženja JPG datoteka sa geografskim oznakama i izrađuje PointZ sloj sa atributima putanje fotografije, nadmorske visine, pravca i vremenske oznake.

Pretraga po želji može obuhvatiti poddirektorijume i napraviti tabelu fotografija koje nisu mogle biti pročitane ili nemaju geografske oznake.

Algoritam automatski podešava izlaznu tabelu da koristi vidžet spoljnog resursa za prikaz povezanih fotografija u obrascu atributa.

![image24](images/entries/399ace1f3d437044b9fb478afb820372195b79d8.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam zamene vrednosti koordinata x/y
Овај алгоритам замењује вредности X и Y координата у улазним геометријама. Може се користити за поправку геометрија у којима су случајно замењене вредности географске ширине и дужине.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Redosled sortiranja u algoritmu „Dodaj rastuće polje”
Korisnici sada mogu zadati redosled sortiranja pri dodeljivanju vrednosti algoritmom za dodavanje rastućeg polja. Ranije su se vrednosti uvek dodavale prema izvornom redosledu objekata; sada se taj redosled može kontrolisati.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Pokazivač jedinica parametra rastojanja
Kada algoritam koristi parametar rastojanja, jedinice se sada prikazuju uz njega. Time se izbegavaju zabune kod algoritama čije jedinice zavise od sloja ili CRS-a. Na primer, rastojanje bafera zadaje se u jedinicama sloja, koje se u QGIS-u 3.2 prikazuju direktno u dijalogu. Nadamo se da će to smanjiti zabune i slučajno pravljenje bafera od 1000 stepeni!

Ako su jedinice stepeni, uz parametar se prikazuje mala ikonica upozorenja. Njen oblačić savetuje reprojektovanje podataka u odgovarajući lokalni projektovani koordinatni sistem.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Čuvanje, brisanje i kopiranje dnevnika algoritma
Dijalogu izvršavanja algoritma dodata su dugmad za čuvanje tekućeg dnevnika kao teksta ili HTML-a, kopiranje sadržaja u ostavu i brisanje dnevnika.

Razvoj ove mogućnosti finansirao je SMEC/SJ

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam klinastog bafera
Novi algoritam pravi klinaste bafere oko ulaznih tačaka.

Parametar azimuta određuje ugao, u stepenima, prema kome je usmerena sredina klina. Parametar širine zadaje ugaonu širinu bafera: klin se prostire za polovinu te širine sa obe strane azimuta. Spoljašnji poluprečnik zadaje istoimeni parametar, a po želji se zadaje i unutrašnji.

Algoritam podržava dinamičke parametre azimuta, širine i poluprečnika.

Izvorni izlaz algoritma su CurvePolygon geometrije, koje se u zavisnosti od izlaznog formata mogu automatski pretvoriti u segmentirane poligone.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Baferi promenljive širine
Dodati su algoritmi za bafere promenljive širine, uključujući sužavajuće bafere sa zadatim početnim i krajnjim prečnikom i bafere čija širina zavisi od m vrednosti linijskog niza.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritmi reklasifikacije rastera
Obradi su dodata dva izvorna QGIS algoritma reklasifikacije rastera. Jednostavni su, brzi i stabilni i rade sa SVIM tipovima rasterskih slojeva koje QGIS podržava!
- Reklasifikacija prema sloju: reklasifikuje raster prema rasponima zadatim poljima minimuma, maksimuma i vrednosti iz vektorske tabele
- Reklasifikacija prema tabeli: reklasifikuje raster prema stalnoj tabeli koju korisnik unosi u dijalogu algoritma

Razvoj ove mogućnosti finansirao je SMEC/SJ

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Algoritam unije sa jednim slojem
Algoritam unije sada se može pokrenuti samo sa jednim ulaznim slojem radi razrešavanja preklapanja njegovih objekata. Na primer, područje pokriveno sa tri objekta biće isečeno iz njih i dodata tri nova objekta sa kopiranim atributima izvornika.

![image25](images/entries/a32fa9ccc63bd3f91e6696ee8f9aef32f61b4691.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [InaSAFE DFAT](https://www.dfat.gov.au/)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Opcije aplikacije i projekta
### Mogućnost: Obavezni slojevi projekta
Obavezni slojevi ne mogu se ukloniti iz projekta. To štiti korisnike od uklanjanja slojeva za koje pogrešno smatraju da nisu potrebni, na primer onih korišćenih u spojevima, relacijama ili izrazima.

![image26](images/entries/b65c47d1a41ab4a7ad545696b4985ebd7edb9f75.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirala je [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) u okviru projekta ERIKUS](https://www.arpa.piemonte.it/)

Ovu mogućnost razvili su [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) i [Faunalia](https://www.faunalia.eu)
### Mogućnost: Čuvanje i učitavanje projekata u PostgreSQL bazi
Korisnici sada mogu čuvati projekte u PostgreSQL bazi, kroz meni **Projekti \> Sačuvaj u \> PostgreSQL**, a učitavati ih kroz **Projekti \> Učitaj iz \> PostgreSQL**. Dostupni su i u panelu pregledača, pod šemom u kojoj su sačuvani, zajedno sa ostalim slojevima.

Čuvanje i učitavanje QGIS projekata mora se izričito uključiti u podešavanjima PostgreSQL veze: nova opcija „Dozvoli čuvanje i učitavanje QGIS projekata u bazi” podrazumevano je isključena.

Uveden je novi API za izradu prilagođenih skladišta projekata, koji mogu koristiti i dodaci. Povezani QEP: <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/118>

Razvoj ove mogućnosti finansirala je [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) u okviru projekta ERIKUS](https://www.arpa.piemonte.it/)

Ovu mogućnost razvili su [Martin Dobias, Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk) i [Faunalia](https://www.faunalia.eu)
## Претраживач
### Mogućnost: Čuvanje i učitavanje veza XYZ pločica
Stavke XYZ pločica mogu se izvesti iz panela pregledača u XML datoteku i uvesti iz nje.

![image27](images/entries/678a1f4686de353f4a04fc83877e27c18d2fca7d.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Salvatore Larosa](https://github.com/slarosa)
### Mogućnost: Ručno zadavanje početne putanje projekta
Nova mogućnost QGIS-a 3.2 omogućava da korisnik zada početnu putanju projekta, koju pregledač koristi za stavku „Početni direktorijum projekta”, umesto da ona uvek odgovara mestu čuvanja projekta.

Korisnici tako mogu izabrati direktorijum sa podacima i drugim sadržajem. To je posebno korisno organizacijama koje QGIS projekte ne čuvaju u korenskom direktorijumu poslovnog projekta.

Početna putanja može biti relativna, u odnosu na mesto čuvanja projekta.

Putanja se zadaje kroz svojstva projekta ili desnim klikom na njegov početni direktorijum u pregledaču i izborom „Postavi početni direktorijum projekta”.

![image28](images/entries/db297eb148a7d62dd58aab40dca32ee91d148831.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je SMEC/SJ

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Dobavljači podataka
### Mogućnost: Podrška za mrežaste slojeve
Započet je rad na mrežastim slojevima, koji pored rasterskih i vektorskih omogućavaju prikaz podataka na strukturisanim i nestrukturisanim mrežama. Razvoj je još u toku, a puna spremnost očekuje se za QGIS 3.4. Dosadašnji rad doneo je novu biblioteku MDAL za različite formate mrežastih podataka i nove interne API-je, dok korisnički interfejs još nije realizovan.

Za više informacija pogledajte:

<https://github.com/qgis/QGIS-Enhancement-Proposals/issues/119>

and

<https://github.com/lutraconsulting/MDAL>

![image32](images/entries/91c7bf725bc4afecc9efbeaedc8e98ad153b73b4.png.400x300_q85_crop.webp)

Ovu mogućnost razvili su [Peter Petrik i Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Mogućnost: Automatsko postavljanje podrazumevanog stila slojeva ArcGIS Feature Server-a
Kada se slojevi Feature Server-a učitaju u QGIS 3.2, automatski dobijaju stil zadat na serveru i izgledaju kao pri učitavanju u ArcGIS.

Razvoj ove mogućnosti finansirao je SMEC/SJ

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Brži Oracle upiti
Određene operacije za Oracle slojeve znatno su ubrzane, na primer poređenje vrednosti objekata bez razlikovanja velikih i malih slova.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Ograničavanje spiska tabela Oracle veze na unapred zadatu šemu
U svojstvima Oracle veze sada se može zadati šema. Tada se pretražuju i prikazuju samo tabele te šeme.

Ranije je bilo moguće ograničiti pretragu na tabele vlasništva korisnika, ali to ne odgovara vezi koja mora pristupiti tabelama drugog korisnika, dok je podrazumevano pregledanje svega preskupo: često traje više minuta, naročito kada se prikazuju tabele bez geometrije.

Razvoj ove mogućnosti finansirao je [Open Spatial](http://www.openspatial.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
### Mogućnost: Podrška samo za čitanje zakrivljenih Oracle geometrija
Ranije su se ove geometrije neprimetno odbacivale.

Razvoj ove mogućnosti finansirao je [Open Spatial](http://www.openspatial.com)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com)
## Додаци
### Mogućnost: Istorija upita u upravljaču bazama
U verziji 3.2 SQL upiti mogu se čuvati. Istorija upita dostupna je na kartici SQL prozora dodatka za upravljanje bazama.

![image33](images/entries/9c6074aaf1e989c460833535788d0b396a677e34.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Salvatore Larosa](https://github.com/slarosa)
### Mogućnost: Izvršavanje SQL-a u pozadini u upravljaču bazama
Ovu mogućnost je razvio Paul Blottiere
## 3D mogućnosti
### Mogućnost: Opciono generisanje zadnjih strana 3D poligona
Skupovi 3D poligona ponekad nemaju dosledan redosled temena, u smeru kazaljke ili suprotno, što je davalo lošiji 3D prikaz: neke stranice prividno nedostaju kada se zadnje strane izostavljaju, a kada se ne izostavljaju, neki poligoni su pogrešno osenčeni. Nova opcija **Dodaj zadnje strane** generiše trouglove u oba smera, prednjem i zadnjem, čime znatno poboljšava prikaz takvih podataka.

Mana je veće zauzeće grafičke memorije, uz dvostruku količinu podataka temena. Pri korišćenju ove opcije podesite izostavljanje na „Zadnje strane”, inače neće biti vidljive razlike jer će se i dalje iscrtavati pogrešno osenčeni poligoni.

Slika sadrži slobodno dostupan skup podataka 3D zgrada Praga.

![image34](images/entries/875e423e7a857a509812da6f46d468486fb7fd99.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)

{{<content-end >}}
