---
HasBanner: false
draft: false
releaseDate: '2014-06-27'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 2.4
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 2.4{#changelog24 }
Datum objavljivanja: 2014-06-27

Dnevnik sledećeg izdanja QGIS-a 2.4.0. Naglasak je na doterivanju i performansama, uz brojne nove mogućnosti i izmene za ujednačeniji, profesionalniji i jednostavniji interfejs. Uređivač rasporeda za štampu znatno je unapređen za izradu kvalitetnih kartografskih prikaza.

Svaka nova softverska mogućnost donosi i mogućnost novih grešaka. Ako naiđete na problem sa ovim izdanjem, prijavite ga [u sistemu za praćenje grešaka QGIS-a](http://hub.qgis.org).

Želimo da zahvalimo programerima, autorima dokumentacije, testerima i svim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da to rade.

QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili se drugačije uključite u unapređivanje QGIS-a, posetite [qgis.org](https://qgis.org) i pridružite nam se!

Na kraju zahvaljujemo našim zvaničnim sponzorima na neprocenjivoj finansijskoj podršci projektu:
- ZLATNI sponzor: [Asia Air Survey, Japan](http://www.asiaairsurvey.com/)
- SREBRNI sponzor: [G.A.I.A. mbH, Nemačka](http://www.gaia-mbh.de/)
- SREBRNI sponzor: [Pokrajina Forarlberg, Austrija](http://www.vorarlberg.at/)
- BRONZANI sponzor: [www.molitec.it, Italija](http://www.molitec.it/)
- BRONZANI sponzor: [www.argusoft.de, Nemačka](http://www.argusoft.de)
- BRONZANI sponzor: [www.openrunner.com, Francuska](http://www.openrunner.com)
- BRONZANI sponzor: [www.eschenlaub.de, Nemačka](http://www.eschenlaub.de)

Aktuelna [lista donatora](https://qgis.org/en/site/about/sponsorship.html#list-of-donors) prikazuje sve koji su projektu uplatili veće ili manje novčane priloge.

Za doniranje ili sponzorisanje posetite [stranicu o sponzorstvu](https://qgis.org/en/site/about/sponsorship.html#sponsorship). QGIS je slobodan softver i nemate obavezu da plaćate. Podrška finansira polugodišnje sastanke programera, održavanje infrastrukture i ispravke grešaka.

{{<table-of-contents >}}
## Опште
### Mogućnost: Naziv kanala iz NetCDF EXTRA_DIM
NetCDF daje dodatne informacije o dimenzijama, odnosno metapodatke svakog kanala. Njima se može objasniti naziv kanala: na primer, kanali NetCDF datoteke predstavljaju temperaturu na određenoj dubini. Korisniku je lakše da bira kanal prema dubini nego samo broju.

![image1](images/entries/becafd815f152b53503b33048beb8bc95cdfdaf6.webp)
### Mogućnost: Primena faktora razmere i pomeraja na rasterske podatke
Neki rasterski izvori čuvaju podatke kao cele brojeve, uz faktor razmere i pomeraj u metapodacima. Njima se dobijaju stvarne vrednosti. QGIS ih primenjuje radi ispravnih podataka u legendi, histogramu i identifikaciji.

![image2](images/entries/9ec1681e4318f92a886405cf8215ec98068cf8ba.webp)
### Mogućnost: Traka za brzo izračunavanje polja u tabeli atributa
Nova traka brzog izračunavanja omogućava brzo i jednostavno ažuriranje vrednosti kolone tabele atributa vektorskog sloja.

![image3](images/entries/386f372e4b7be45426a62005813c8d58a9a2cb43.webp)
### Mogućnost: Režimi pregleda boja u rasporedu i prikazu karte
QGIS 2.4 donosi inovativni pregled u sivim tonovima i simulaciju poremećaja raspoznavanja boja. Možete videti kako će takvi korisnici opažati kartu i raspored ili kako će izgledati štampa u sivim tonovima. Više pročitajte [ovde](http://nyalldawson.net/2014/05/colour-blindness-and-grayscale-previews-in-qgis-2-4/).

![image4](images/entries/d3d6193f1a37c8201c9be786ef798c5419eb4c79.webp)
### Mogućnost: QLR datoteke QGIS sloja
Dodata je podrška za QGIS Layer Definition datoteke, skraćeno QLR (videti <http://nathanw.net/2014/03/12/qgis-qlr/>). QLR upućuje na podatke i sadrži sve stilove i druge informacije. Dodavanjem datoteke sve se podešava automatski. Olakšava dodavanje istog sloja u više dokumenata karata sa svim svojstvima i radi sa svim QGIS slojevima osim posebnih slojeva dodataka.
### Mogućnost: Nove funkcije izraza
U uređivaču izraza dostupne su nove funkcije.
- granični pravougaonik (bounds)
- širina i visina graničnog pravougaonika (bounds_width/bounds_height)
- najmanje i najveće x/y koordinate (xmin/xmax/ymin/ymax)
- nova funkcija wordwrap vraća tekst prelomljen na najveći ili najmanji broj znakova

![image5](images/entries/b8f4b0adf2c8f7ba8303f5aa6df8d2294a0b4c7b.webp)
### Mogućnost: Kopiranje, lepljenje i prevlačenje boja
Boje sada možete kopirati, lepiti i prevlačiti između svih QGIS vidžeta za unos boje. Više pročitajte u [članku](http://nyalldawson.net/2014/05/colour-shortcuts-in-qgis-2-4/). Na dugmad za boju mogu se nalepiti i heksadecimalni kodovi i RGB tekst radi uvoza boja izvan QGIS-a.

![image6](images/entries/d2e1cdce5ed643c88f1630fa36b667e53ec8e4de.webp)
### Mogućnost: Iscrtavanje u više niti
Ovu mogućnost snimak ekrana ne može potpuno predstaviti: QGIS sada podržava iscrtavanje u više niti! Posao se raspoređuje između svih procesorskih jezgara, pa je prikaz efikasniji i odzivniji. Ne morate čekati osvežavanje karte pre ponovnog pomeranja ili zumiranja. Prikaz se postepeno ažurira, pa rano vidite da li je karta dobro postavljena. Detaljniji pregled nalazi se u [ovom članku](http://www.lutraconsulting.co.uk/casestudies/qgis-multi-threaded-rendering). U dijalogu podešavanja dostupne su opcije za upravljanje ovim ponašanjem.

![image7](images/entries/ebcacf7c2623f7ea3e87c929d77bfe4113c75549.webp)
## Postavljanje oznaka
### Mogućnost: Višestruko označavanje objekata
Duge linije, poput izohipsi i puteva, sada se mogu označavati više puta u pravilnim razmacima, zadatim u milimetrima ili jedinicama karte. U trenutku objavljivanja postoji problem sa opcijom spajanja povezanih linija radi izbegavanja duplikata.

![image8](images/entries/4b996cdf33f0d18a5266e6b6053ab88d4dca9372.webp)
## Uređivač rasporeda karte
### Mogućnost: Unapređene slikovne stavke rasporeda
Slike rasporeda sada su prilagođene atlasu: **izrazom birate sliku** za svaku stranicu. Možete zadati **režim promene veličine**, poput zumiranja, isecanja i razvlačenja prema okviru, kao i položaj slike u okviru novim svojstvom **postavljanja**.

![image9](images/entries/59c029be33ba4cbdf7fb48879350e699cf5f9897.webp)
### Mogućnost: Unapred zadate razmere za karte atlasa
Za karte atlasa možete izabrati režim unapred zadatih razmera. Koristi najbolje odgovarajuću vrednost sa liste u svojstvima projekta. Podešavaju se kroz Projekat — Svojstva projekta — Opšte — Razmere projekta.

![image10](images/entries/45aa708b7c1ba7dd42bd71e3ee293349262853f7.webp)
### Mogućnost: Unapređene tabele atributa u rasporedu
Prikaz tabela u rasporedu dobio je više unapređenja:
- Promena redosleda kolona
- Kolone zasnovane na izrazima
- Poravnanje pojedinačnih kolona i ćelija zaglavlja
- Filtriranje sadržaja izrazom

![image11](images/entries/e39937a4b6533c14856b12d4a1064425eac52a31.webp)
### Mogućnost: Opšta unapređenja uređivača rasporeda
Dodate su mogućnosti koje olakšavaju rad na rasporedu karte:
- Dugme za prikaz obuhvata tekuće stavke karte u glavnom prikazu
- Izvoz SVG slika rasporeda sa slojevima
- Stil spoja i završetka linije razmernika
- Stil spoja linija okvira stavki

![image12](images/entries/cff24f3259e286e405ca13c94fcf5e19dbe98c64.webp)
### Mogućnost: Unapređenja HTML okvira
HTML okviri rasporeda dobili su dugme **Dodaj okvir** za ručnu izradu više povezanih okvira. Unapređena je i logika preloma stranica kako bi se ređe prekidali redovi teksta pri raspoređivanju HTML okvira.

![image13](images/entries/792d6c3cfc682d2132caec8b6be0ce30c855e39f.webp)
## Додаци
### Mogućnost: Dodatak klijenta kataloga MetaSearch
MetaSearch je dodatak za rad sa katalozima metapodataka koji podržava OGC standard Catalogue Service for the Web (CSW). Pruža jednostavan i intuitivan interfejs za pretraživanje kataloga u QGIS-u i sada se podrazumevano isporučuje uz osnovni program.

![image14](images/entries/a80155cfd652a9e83c5f2564e371357a92ae115f.webp)
## Симбологија
### Mogućnost: Ispuna prelivom od ivice
Novi iscrtavač QGIS-a 2.4 omogućava ispunu poligona prelivom od ivice ka unutrašnjosti. Više o **shapeburst** ispuni pročitajte [ovde](http://nyalldawson.net/2014/06/shapeburst-fill-styles-in-qgis-2-4/?utm_source=rss&utm_medium=rss&utm_campaign=shapeburst-fill-styles-in-qgis-2-4).

![image15](images/entries/1d85daf70119e7a58d5ef18ae5a0ac2daf18ff4f.webp)
### Mogućnost: Pomeranje početka linije markera
Kada koristite markere duž linije ili ivice poligona, sada možete zadati **pomeraj** početka za određeno rastojanje. U režimima prvog ili poslednjeg temena taj pomeraj određuje udaljenost markera od temena duž linije.

![image16](images/entries/884f1735cee30abc7024f6fc21756b8609770173.webp)
### Mogućnost: Novi iscrtavač obrnutih poligona
Novi iscrtavač poligona omogućava stilizovanje svega **izvan** njih. Koristan je za isticanje područja i kartografske maske. Uz novi stil preliva od ivice možete napraviti prikaz sa prateće slike.

**Napomena:** Nova verzija dodatka mask olakšava izradu maski iz tekućeg izbora, postavljanje oznaka objekata samo unutar tih područja i automatske maske pri generisanju atlasa.

![image17](images/entries/b58dd06d363524d112de7a40748f599730c4276e.webp)
### Mogućnost: Čuvanje i vraćanje stilova Spatialite slojeva
Ranije je stil mogao da se čuva uz Postgres slojeve, a sada i uz Spatialite slojeve. Različiti stilovi mogu se ugraditi u Spatialite datoteku radi lakšeg deljenja podataka i prikaza. Video-uputstvo je dostupno na <http://pvanb.wordpress.com/2014/05/15/saving-layer-styles-to-your-spatialite-database/>

![image18](images/entries/b52c9d3fab8a6281c0e8869702328521a2445994.webp)

{{<content-end >}}
