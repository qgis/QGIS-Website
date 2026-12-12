---
Reviewed: 5 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Bezbednost
type: page

---
{{<content-start >}}
# Bezbednost
## Bezbednosne informacije
QGIS zajednica ozbiljno shvata bezbednost i svesna je primene u osetljivim okruženjima. Ova stranica opisuje odgovor projekta na ranjivosti i bezbednosna pitanja.
### Šta je QGIS ranjivost?
QGIS ima mnogo mogućnosti i koristi se u različitim okolnostima. Oslanja se na brojne spoljne komponente, poput GDAL-a, PROJ-a, Python biblioteka i Qt-a. Bezbednosni problemi mogu nastati zbog ranjivosti zavisnosti, samog QGIS koda ili zloupotrebe Python veza. Glavne kategorije su:
#### Ranjivosti osnovnih biblioteka
Pri skeniranju koda većina prijavljenih ranjivosti ne pripada QGIS-u već njegovim zavisnostima. Njihove konkretne verzije zavise od operativnog sistema i načina pakovanja.

**Na Windows-u** QGIS.org distribuira celo okruženje preko OSGeo4W projekta. QGIS projekat u potpunosti održava tu izgradnju.

OSGeo4W pruža skripte ažuriranja radi nadogradnje samo potrebnih biblioteka bez ponovnog preuzimanja celog paketa. Podešavanje za vaše okruženje opisano je u [OSGeo4W dokumentaciji](https://trac.osgeo.org/osgeo4w/).

Na **[Ubuntu-u / Debian-u](/resources/installation-guide/#debian--ubuntu)** pružamo QGIS binarne pakete i sarađujemo sa održavaocima OSGEO biblioteka GDAL/PROJ/GRASS. Python i Qt biblioteke zavise od sistema i treba ih redovno ažurirati sistemskim upravljačem. Na Ubuntu-u/Debian-u to obično znači `sudo apt update` i `sudo apt upgrade`.

Pakete drugih Linux distribucija i sisteme poput Conda i Flatpak-a održava zajednica. Probleme prijavite njihovim održavaocima.
#### Lažno pozitivni rezultati
Upozorenja skenera koda mogu zabrinuti, ali mnoga su trenutno lažno pozitivna, pa ostanite smireni i ne paničite.

Čest primer je prijavljivanje klijentske PostgreSQL biblioteke libpq zbog serverskih ranjivosti koje nisu primenljive na QGIS.

Pri otkrivanju moguće ranjivosti pročitajte CVE izveštaj i opis u izvornom projektu i proverite da se zaista odnosi na QGIS.

Nalaze prenesite i dobavljaču skenera koda radi ažuriranja kataloga i smanjivanja budućih lažno pozitivnih rezultata.

QGIS doprinosioci ne mogu mnogo učiniti za prijave u kojima je zavisnost pogrešno klasifikovana u CVE bazi.
### Ranjivosti samog QGIS-a
Veoma su retke, ali moguće kao u svakom softveru.

QGIS Server i Desktop napisani su sa ciljem ograničavanja SQL ubacivanja i poznatih bezbednosnih napada i godinama ih koriste velike kompanije i državne institucije.
## Šta uraditi ako mislite da ste pronašli bezbednosni problem
Ako smatrate da ste našli ranjivost QGIS-a ili zavisnosti, uradite sledeće:
- Proverite da koristite najnoviji QGIS i pogledajte noćnu verziju zbog tekućih izmena, ispravki ili regresija.
- Proverite odnosi li se problem na QGIS Desktop ili Server.
- Proverite [prijave problema](https://github.com/qgis/QGIS/issues) radi postojećeg rešenja ili moguće ispravke.
- Ako prijava i dalje treba da se podnese, privatno obavestite bezbednosne timove preko [GitHub bezbednosne stranice](https://github.com/qgis/QGIS/security). Ne objavljujte ranjivost dok se ne reši, radi sprečavanja zloupotrebe.

#### Pokretanje QGIS Python koda
Python veze omogućavaju proširivanje QGIS-a dodacima, modelima obrade, radnjama i makroima projekta, pa čak i pisanje cele aplikacije.

U desktop okruženju skriptni jezik obično ima pun pristup korisnikovim resursima i može izvršavati proizvoljan kod sa njegovim ovlašćenjima. Izvršavanje spoljnog koda može naneti veliku štetu.

[Repozitorijum QGIS dodataka](https://plugins.qgis.org) otvoren je svima za objavljivanje rada. Prijave ručno pregledamo, ali ne sprovodimo naprednu proveru kvaliteta koda dodataka. Dodaci ne treba da sadrže kompajlirani kod, pa možete videti i proveriti šta dobijate.

Ako radite u osetljivom okruženju, savetujemo:
- Pažljivo proverite svaki dodatak u izolovanom okruženju pre nego što ga dozvolite korisnicima.
- Postavite sopstveni repozitorijum dodataka da biste kontrolisali njihovu dostupnost korisnicima.
- Iskoristite napredne mogućnosti prilagođavanja QGIS-a da ograničite postavke veza, autentifikacije i drugo.
- Ne usredsređujte se samo na propuste koda, već i na ponašanje korisnika sa pristupnim podacima i rizik njihovog curenja iz projekata pri osnovnoj autentifikaciji, koja ih čuva kao običan tekst.

### Da li generišemo oznake uobičajenih ranjivosti i izloženosti (CVE)?
Možemo obezbediti CVE identifikatore ako ranjivost prijavite preko [GitHub bezbednosnih prijava](https://github.com/qgis/QGIS/security). Nećemo dodeljivati CVE ako se ranjivost odnosi na zavisnost koju razvija drugi projekat.
### Upravljanje bezbednosnim ranjivostima i postupci njihovog obelodanjivanja
O prijavama se raspravlja privatno u [GitHub bezbednosnim prijavama](https://github.com/qgis/QGIS/security)

Ispravke se objavljuju što pre u korektivnim izdanjima, u zavisnosti od ozbiljnosti problema.

Ako želite da zaštitite QGIS instalacije u svom preduzeću, obezbedite mogućnost brzog postavljanja ispravki na računare kojima upravljate.

OSGeo4W pruža skripte za ažuriranje koje mogu raditi bez nadzora. Omogućavaju i nadogradnju samo potrebnih biblioteka bez ponovnog preuzimanja celog paketa. Više o njihovom podešavanju u svom okruženju pročitajte u [dokumentaciji OSGeo4W](https://trac.osgeo.org/osgeo4w/).
### Da li su dostupne nezavisne bezbednosne revizije?
Najnoviju dostupnu javnu reviziju sproveo je švajcarski Nacionalni centar za sajber bezbednost (NCSC), u okviru [pilot-projekta ispitivanja bezbednosnih ranjivosti softvera otvorenog koda](https://www.bacs.admin.ch/en/25-ntc-oss-en).

{{<rich-list listLink="../media/ntc-test-report-qgis-v1-2025-10-13.pdf" linkAttr="download" layoutClass="third" listTitle="Bezbednosna revizija QGIS Server-a i QWC2 — izveštaj o ispitivanju NCSC-a od 13.10.2025." listSubtitle="Preuzmi PDF" >}}

Mnoge organizacije privatno su procenjivale QGIS, ponekad u veoma osetljivim okruženjima, od upravljanja bezbednošću do infrastrukturnih mreža.<br />QGIS Server, kao veb server koji komunicira sa bazama podataka, najkritičniji je deo. Ojačan je protiv napada SQL injekcijom.
### Da li su sprovedena penetraciona testiranja?
QGIS Desktop je desktop alatka, a ne SaaS softver. Nije mu potrebna udaljena infrastruktura.

QGIS Server je ispitan na ranjivosti i koristi uobičajeni postupak prijavljivanja i ispravljanja.
### Prakse bezbednog razvoja softvera i pregleda koda
Opšti pregled bezbednosti dostupan je pomoću [OpenSSF Scorecard izveštaja](https://securityscorecards.dev/viewer/?uri=github.com/qgis/QGIS).

Višefaktorska autentifikacija obavezna je na našim GitHub skladištima.
### Integritet softverskih izdanja i mehanizmi provere
Svaki [dostupan paket](https://www.qgis.org/resources/installation-guide/) ima kontrolnu sumu. MacOS paketi prolaze notarizaciju. Svesni smo rizika napada na lanac snabdevanja poput onog na XZ. Saradnici mogu dobiti veća ovlašćenja tek posle dugog perioda posvećenog rada i ličnog upoznavanja na našim sastancima saradnika.
### Koje su podržane verzije i pravila za bezbednosne ispravke i kraj podrške?
Pogledajte <https://www.qgis.org/resources/roadmap/>.
### Kako se upravlja bezbednošću zavisnosti drugih proizvođača?
QGIS.org zvanično podržava pakovanje samo za Ubuntu/Debian i Windows.

Zavisnosti za Ubuntu/Debian određuje korisnikova distribucija i nisu odgovornost QGIS.org-a.

Windows instalacioni paket uključuje biblioteke preko [projekta OSGEO4W](https://trac.osgeo.org/osgeo4w). Naši održavaoci nastoje da reaguju što brže, u skladu sa ozbiljnošću ranjivosti.
### Bezbednosne kontrole i postupci pregleda QGIS dodataka drugih autora
QGIS Desktop isporučuje se sa instalacionim programom za Python dodatke, koji korisnicima omogućava instaliranje proširenja drugih autora, kao u veb pregledačima.

Pogledajte <https://plugins.qgis.org/docs/security-scanning>

Pošto izvršavanje Python-a u desktop okruženju nasleđuje sva korisnikova ovlašćenja, u osetljivim okruženjima treba isključiti direktan pristup ovom skladištu i zameniti ga internim skladištem koje dopušta samo proverene dodatke.
### Da li pružate ISO 27001 sertifikat, SOC 2 ili CRA potvrdu?
Ne pružamo. Ako su vam potrebni, kontaktirajte nas i razmotrite finansiranje QGIS.org-a radi pokrivanja posla koji ti zahtevi usklađenosti stvaraju. QGIS.org nije pružalac usluga, a QGIS je dostupan pod uslovima licence GPL 2.
### Može li QGIS.org popuniti moj obrazac usklađenosti?
QGIS.org je fondacija koja se finansira donacijama i članarinama. Naši volonteri i plaćeno osoblje imaju ograničene resurse. Primećujemo tendenciju da svaka organizacija pravi sopstveni obrazac. Ne možemo ih popunjavati za vas, ali ćemo ovde na sajtu objaviti što više informacija kako bismo vam pomogli. Kada obrasci budu sledili nacionalni ili međunarodni standard, rado ćemo ih objaviti na internetu.

Na primer, obrasci HECVAT i VPAT za SAD, koje održava američka korisnička grupa, objavljeni su na <https://www.qgis-us.org/hecvat/> i <https://www.qgis-us.org/vpat/>.

{{<content-end >}}
