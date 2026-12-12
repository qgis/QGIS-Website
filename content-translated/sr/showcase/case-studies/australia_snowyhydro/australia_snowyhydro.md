---
draft: 'true'

---
# Automatizacija klasifikacije snega pomoću kutije alata za obradu
Snowy Hydro Limited (SHL) je proizvođač električne energije za vršna opterećenja sa sedištem u Snežnim planinama Novog Južnog Velsa, u Australiji. Iako poseduje različite proizvodne objekte širom zemlje, najpoznatiji je po upravljanju znamenitim delom australijske infrastrukture — hidroenergetskim sistemom Snežnih planina.

Hidroenergetski sistem Snežnih planina omogućen je sezonskim snežnim padavinama u alpskoj oblasti Novog Južnog Velsa. Voda od prolećnog topljenja snega koristi se za proizvodnju električne energije radi pokrivanja vršne potražnje na nacionalnom tržištu, a istovremeno se preusmerava u suvlju unutrašnjost jugoistočne Australije za navodnjavanje i poljoprivredu.

Klasifikacija snežnog pokrivača tokom zimskih meseci omogućava SHL-u da prati životni ciklus površine pod snegom, arhivira obuhvate za istorijsku evidenciju i timu hidrografskih službi pruži statistiku za prognoze dotoka i zaliha vode.

![Karta 1.1: sliv Snowy Water Catchment](images/australia_snowyhydro1.jpg){.align-center height="43400px"}
## Позадина
Svake godine tokom zimskih meseci (od 1. juna do 31. oktobra) SHL nabavlja što više snimaka bez oblaka sa satelita MODIS Terra (EOS AM). Snimci se zatim obrađuju algoritmom normalizovanog diferencijalnog indeksa snega (NDSI), koji ukazuje na područja sa snegom. Iako algoritam nije vezan za jedan senzor, instrument MODIS izabran je zbog odgovarajuće prostorne rezolucije i svakodnevnog pokrivanja područja projekta (karta 1.1 — sliv reke Snoui).
## Cilj
Cilj projekta je automatizacija radnog toka NDSI-ja kao modela u kutiji alata za obradu QGIS-a. Potreban izlaz je vektorski poligon koji prikazuje snežni pokrivač u slivu reke Snoui, uz atribut koji opisuje ukupnu pokrivenu površinu u kvadratnim kilometrima.
## Метода
Sam algoritam NDSI prilično je jednostavan (prikazan ispod u formuli 1.1 — normalizovani diferencijalni indeks snega (NDSI)), a i naredni koraci za izdvajanje snežnog pokrivača u vektorskom obliku veoma su pogodni za model kutije alata za obradu.

![Formula 1.1 - normalizovani indeks razlike snega (NDSI)](./images/australia_snowyhydro8.png)

Algoritam NDSI daje vrednosti između -1 i 1, pri čemu se sneg obično prepoznaje pri vrednostima većim od 0,4. Primer izlaza NDSI-ja prikazan je ispod (karta 1.3 — izlaz NDSI-ja), uz snimak u prirodnim bojama (karta 1.2 — MODIS u prirodnim bojama) za 13. jul 2014. Kao što se vidi, NDSI veoma dobro razlikuje snežne površine od drugih vrsta zemljišnog pokrivača i oblaka. Ipak, delove velikih vodnih tela može pogrešno klasifikovati kao sneg, jer voda apsorbuje zračenje u bliskom infracrvenom delu spektra. Zbog toga u nekoj fazi modela treba uključiti masku vode.

![Karta 1.2 - MODIS u prirodnim bojama](./images/australia_snowyhydro2.jpg){.align-left width="300px"}

![Karta 1.3 - rezultat NDSI-a](./images/australia_snowyhydro3.jpg){.align-center width="300px"}

![Karta 1.4 - reklasifikovano „sneg” i „bez snega”](./images/australia_snowyhydro4.jpg){.align-left width="300px"}

Izlaz NDSI-ja pravi se jednostavnim računanjem nad kanalima pomoću modula GRASS „r.mapcalculator”. Kada je NDSI raster dostupan, primenjuje se prag od 0,4, čime se dobija logički raster koji prikazuje područja „sneg” i „bez snega”. Za tu klasifikaciju korišćen je drugi modul GRASS-a, „r.recode”, a rezultat je prikazan iznad na karti 1.4 — reklasifikovane oblasti „sneg” i „bez snega”.

Reklasifikovani raster zatim je pretvoren u vektorske poligone i izdvojene su površine pod snegom (ispod, karta 1.5 — izdvojeni sneg). Površine su potom odsečene prema slivu reke Snoui (karta 1.6 — sneg unutar sliva), velika vodna tela isključena su maskom (karta 1.7 — konačna površina pod snegom), a na kraju je izračunata statistika površine snežnog pokrivača.

![Karta 1.5 - izdvojeni sneg](./images/australia_snowyhydro5.jpg){.align-left width="300px"}

![Karta 1.6 - sneg unutar SWC-a](./images/australia_snowyhydro6.jpg){.align-center width="300px"}

![Karta 1.7 - konačna površina pod snegom](./images/australia_snowyhydro7.jpg){.align-left width="300px"}

Izlaz modela je vektorski poligon koji prikazuje površinu pod snegom unutar sliva reke Snoui. Njegovi atributi uključuju površinu pod snegom i procenat sliva koji ona pokriva. Ceo model prikazan je ispod na slici 1.1 — model normalizovanog diferencijalnog indeksa snega (NDSI) u kutiji alata za obradu QGIS-a.

![Slika 1.1 - model normalizovanog indeksa razlike snega (NDSI) u QGIS panelu alatki za obradu](./images/australia_snowyhydro.png){.align-center width="600px"}
## Rezultati i zaključak
Kutija alata za obradu QGIS-a moćan je način automatizacije radnog toka poput ove klasifikacije snega. Prikazani model uspešno automatizuje postupak i daje GIS skup podataka za vizuelizaciju i dalju statističku obradu. Uspešno uklanja subjektivne korisničke greške povezane sa ranijim metodama SHL-a, a pruža ponovljiv i dosledan alat za klasifikaciju. Neki sezonski rezultati dostupni su ovde.
### Autor
Andrew Jeffrey je GIS analitičar u kompaniji Snowy Hydro Limited u Kumi, Novi Južni Vels, Australija. Diplomirao je 2004. na Univerzitetu Čarls Sturt u Vaga Vagi, na smeru prostorni informacioni sistemi. U kompaniji Snowy Hydro Limited pružao je prostornu podršku zanimljivim projektima poput eksperimenta zasejavanja oblaka, kao i svakodnevnim poslovima organizacije.
