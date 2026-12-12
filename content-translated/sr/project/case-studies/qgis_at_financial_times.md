---
HasBanner: false
archived: false
date: 2016-04-01
draft: false
featured: true
section: project
sidebar: true
thumbnail: images/ft_europe_migration_balkan-route.png
title: Upotreba QGIS-a u grafičkom timu Financial Times-a
type: case-study

---
{{<content-start >}}
# Upotreba QGIS-a u grafičkom timu Financial Times-a
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. april 2016.</span>
</p>

## Intervju sa Stevenom Bernardom (urednikom interaktivnog dizajna)
Steven je urednik interaktivnog dizajna u Financial Times-u. Možete ga pronaći na [Twitter-u](https://twitter.com/sdbernard). Objavljuje i korisna [video-uputstva na YouTube-u](https://t.co/6aTE6G8h0T) za određene kartografske zadatke u QGIS-u.

**QGIS**: Stevene, kako se zove tim u kome radiš u FT-u? Možeš li nam ukratko opisati čime se vaš tim bavi?

**Steve**: Naš tim je trenutno u prelaznom periodu. Imamo novog urednika vizuelizacije podataka, Alana Smitha OBE (ranije iz ONS-a), koji uvodi promene i formira jedinstven grafički tim. Tradicionalno smo imali tim za veb grafiku i tim za štampanu grafiku. Tim za štampu bio je odgovoran za svu novinsku grafiku i izradu njenih verzija prilagođenih vebu. Moj tim bio je zadužen za sadržaj namenjen isključivo vebu, kao i za blisku saradnju sa autorima i programerima interaktivnog sadržaja na dizajniranju interaktivne grafike.

Novoformirani tim omogućiće mnogo veću razmenu veština između različitih medija.

Alan je za naš tim uveo jedinstven digitalni tok rada, uključujući upotrebu d3 radi proširenja grafičkog izražavanja i skraćivanja vremena potrebnog za izradu vizuelnih prikaza.

![](../images/ft_europe_migration_balkan-route.png)

*Primer: tokovi migranata. Zapadnobalkanska ruta.*

**QGIS**: Koliko saradnika ima vaš tim?

**Steven**: Računajući sve dizajnere, programere, producente i statističare, naš tim ima 24 člana

**QGIS**: Koja je tvoja konkretna uloga u timu?

**Steven**: Mi smo multidisciplinarno odeljenje, pa nemam jednu određenu ulogu. Moj posao obuhvata izradu prilagodljivog dizajna interaktivne grafike, kao i razvoj korisničkog dela jednostavnijih interaktivnih prikaza (npr. [Unutar Isis Inc: putovanje barela nafte](http://ig.ft.com/sites/2015/isis-oil/)). Svakodnevno izrađujem i standardne grafikone i karte uz vesti. Poslednje dve godine usredsredio sam se na razvoj naše kartografske ponude u FT-u. QGIS je imao ključnu ulogu u promeni načina na koji izrađujemo karte i, zajedno sa drugim alatkama poput Blender-a, pomogao mi je da budem kreativniji u pristupu kartama.

![](../images/ft_nigeria-migration_animation.gif)

*Primer: animacija Dorinog putovanja od Nigerije do Sicilije — jednog od hiljada putovanja žena žrtava trgovine ljudima svake godine.*

**QGIS**: Možeš li nam reći nešto o sebi? Kakvo je tvoje obrazovanje? Čime si se bavio pre nego što si se pridružio timu za vizuelizaciju podataka u FT-u?

![](../images/ft_gotthard-tunnel.png)

*Primer: železnički i drumski tunel Gotard u švajcarskim Alpima.*

**Steven**: Po obrazovanju sam naučni ilustrator. Šta to znači, čujem da pitate? To je izrada ilustracija za medicinske časopise, prirodnjačke publikacije i sve situacije u kojima pokušavate da vizuelno prenesete informaciju koju fotografija ne može da prikaže. Zamislite dijagrame ljudskog krvotoka ili postupka saniranja preloma kosti. Nažalost, kada sam završio fakultet, za takvim radom nije bilo mnogo potražnje, pa sam praktično slučajno dobio posao u FT-u. Uvek sam bio dobar u matematici, što smatram važnim za rad na vizuelizaciji podataka, a svakako mi je pomoglo i u programiranju.

**QGIS**: Kako si otkrio QGIS?

**Steven**: Naišao sam na QGIS 2013, kada smo radili na [projektu kartiranja etničke strukture Bliskog istoka](http://ig.ft.com/features/2013-07-19_middleeast_religion_map/dist/index.html)

Koristili smo ga za georeferenciranje karata koje je izradio profesor sa Univerziteta Kolumbija. U početku mi je crtanje alatkom za dodavanje objekata bilo veoma nezgodno, verovatno zato što se razlikovalo od svega što sam tokom prethodnih 17 godina koristio u Adobe Illustrator-u! Smetalo mi je i što sve mora da se sačuva dvaput: jednom po završetku uređivanja shapefile-a, a zatim ponovo radi čuvanja projekta. Međutim, to je bilo samo neiskustvo sa programom i na kraju je uradio upravo ono što nam je trebalo — napravio shapefile datoteke koje smo mogli da dodamo na Mapbox osnovnu kartu.

**QGIS**: Kakvu ulogu QGIS ima u vašim uobičajenim tokovima rada?

**Steven**: QGIS je sada sastavni deo našeg postupka izrade karata. Za izradu naših karata ne koristim nijednu drugu GIS alatku. Ipak, nekoliko članova tima koristi i Map Publisher, jer im više odgovara da ostanu u Adobe Illustrator-u. Rekao bih da se oko 80% naših karata sada izrađuje u QGIS-u.

![](../images/ft_blm-federal-land-map.png)

*Primer: javno zemljište u SAD.*

**QGIS**: Koje još alatke koristite pored QGIS-a i kako ih kombinujete?

**Steven**: Ako je u pitanju jednostavna karta položaja, 95% posla uradi se u QGIS-u, a završno doterivanje u Adobe Illustrator-u.

Ako izrađujem kartu reljefa, proces je mnogo složeniji. Preuzmem DEM datoteke sa Nasa Earth Explorer-a i unesem ih u QGIS da ih isečem na potrebnu veličinu. Isečeni DEM zatim unesem u Blender radi izrade 3D prikaza. Ako preko senčenog reljefa koristim satelitski snimak, preuzmem NASA-in BlueMarble snimak i njega takođe unesem u Blender. Izvezeni prikaz iz Blender-a zatim vraćam u QGIS kao pozadinski sloj. Po potrebi ga prethodno doradim u Photoshop-u.

Za prilagodljive karte, poput onih u [priči o nafti Islamske države](http://ig.ft.com/sites/2015/isis-oil/), koristio sam sve navedene alatke, ali je poslednji korak upotreba skripte otvorenog koda za Adobe Illustrator, koju je razvio Archie Tse iz New York Times-a. Ona mi omogućava da napravim prilagodljive verzije karata koje rade na svim uređajima.

Još jedna korisna alatka je Google My Maps: omogućava novinarima širom sveta da označe lokacije na karti, koje zatim možemo da preuzmemo kao KMZ datoteku i direktno uvezemo u QGIS.

Poslednja alatka koju koristim je Adobe After Effects, jer sam nedavno počeo da animiram karte kako bih korisnika poveo na putovanje. Tako je urađeno u nedavnom serijalu Land Rush:
- [Trka za zemljištem: Etiopija](https://ig.ft.com/sites/land-rush-investment/ethiopia/)
- [Trka za zemljištem: Mjanmar](https://ig.ft.com/sites/land-rush-investment/myanmar/)
- [Trka za zemljištem: Indonezija](https://ig.ft.com/sites/land-rush-investment/indonesia/)

**QGIS**: Koristite li druge prostorne alatke ili GIS programe pored QGIS-a i, ako da, koje?

**Steven**: Za mene je QGIS izbor za sve, ali, kao što sam pomenuo, neke kolege koriste i Map Publisher.

![](../images/ft_isis-air-strikes_febupdate.png)

*Primer: napadi na Siriju u februaru 2016.*

**QGIS**: Možeš li opisati prednosti i slabosti QGIS-a u odnosu na zadatke koje obavljaš?

**Steven**: Kada sam prvi put koristio QGIS, video sam ga kao specijalizovanu alatku pogodnu samo za određene zadatke. Nisam ga smatrao alatkom za celokupnu izradu sadržaja. Krajem 2014. dvoje kolega pohađalo je QGIS kurs koji je držao Alasdair Rae na Univerzitetu u Šefildu. Oboje su bili oduševljeni kvalitetom QGIS-a, pa sam odlučio da procenim može li se koristiti za izradu svih naših karata.

Za otprilike dve nedelje uverio sam se da je to izvodljivo. Glavna prednost bila je mogućnost pripreme smernica za stilizovanje svega, uključujući stilove prema nivou zumiranja za karte na nivou ulica.

Imam uspostavljen sistem u kome koristimo skupove Google tabela sa kolonama name, lat, long, marker-icon, fontweight, fontsize i podatkom da li marker treba da bude vidljiv.

Ikonica markera bira se iz padajuće liste povezane sa vLookUp tabelom, koja popunjava sve detalje za taj marker.

Dakle, sve što treba da uradim jeste da preuzmem CSV, uvezem ga u QGIS i primenim stil — i karta je 95% spremna.

Iskreno, ne mogu da se setim nijedne slabosti. Postoji nekoliko stvari koje bih voleo da vidim ili mogu da uradim, ali to ne smatram slabošću, već mogućnošću koja nedostaje.

![](../images/ft_chinaMigration.png)

*Primer: privlačnost gradova i migracije unutar Kine.*

**QGIS**: Koji koncepti ili mogućnosti ti se najviše dopadaju u QGIS-u?

**Steven**: Brojne mogućnosti bih nazvao spasonosnim! Ipak, pre svega su mi Quick OSM i georeferencer uštedeli mnogo vremena, što je presudno kada su rokovi kratki. A kada radite u novinskoj kući, tako je obično 90% vremena.

![](../images/ft_china_henanGuangdong.png)

*Primer: privlačnost gradova i migracije unutar Kine. Detaljni prikazi.*

**QGIS**: Koje mogućnosti ili funkcije ti najviše nedostaju u QGIS-u? Imaš li spisak mogućnosti koje bi ti mnogo pomogle kada bi bile uvedene?

**Steven**: Nekoliko stvari koje bih voleo da vidim u budućim verzijama su\...

Podrška za Bezjeove krive, što bi bilo posebno korisno u kombinaciji sa georeferencerom. Znam da postoji dodatak za splajnove, ali ne pruža potpunu kontrolu kakvu omogućava Bezjeova kriva.

Mogućnost čuvanja slike većih dimenzija. Trenutno je to jedini način na koji mogu da napravim georeferencirani isečak DEM datoteke za unos u Blender. Međutim, ograničen je veličinom ekrana. Ako u QGIS učitam DEM datoteku veličine 8.000 piksela, želeo bih da mogu da izvezem isečak veći od ekrana, na primer za korišćenje u HD videu.

**QGIS**: Ako ti u QGIS-u nedostaju određene korisne mogućnosti, da li bi razmotrio da sam unaprediš QGIS programiranjem u njegovom jezgru ili izradom Python dodataka, ili bi angažovao QGIS programera da ih uvede? Ili bi potražio druge alatke koje bi popunile tu prazninu?

**Steven**: Svakako nemam potrebne veštine da to sam programiram. Prilično dobro poznajem Javascript, ali bih se sa Python-om mučio. Voleo bih da angažujem programera za uvođenje tih mogućnosti, ali nažalost ne upravljam budžetima, pa zaobilazim problem koristeći druge alatke.

![](../images/ft_us_broadband_internet_subscription.png)

*Primer: procenat domaćinstava sa pretplatom na širokopojasni internet u SAD.*

**QGIS**: Hajde da razgovaramo o korisničkom iskustvu. QGIS tim je svestan da brojna mesta u korisničkom interfejsu, poput dijaloga i panela, mogu znatno da se unaprede. Gde vidiš najveći potencijal za preuređenje interfejsa?

**Steven**: Mislim da su glavne alatke dobre takve kakve jesu; kada ih upoznate, prilično su jasne. Ipak, pomalo mi smeta traženje dodatka posle instalacije. Dodaci ili prave sopstveni meni (MMQGIS), nalaze se u nekom od menija (Georeferencer) ili prave sopstvenu ikonicu (threejs). Bilo bi korisno imati prozor sa svim instaliranim dodacima. Ni to nije presudan problem, ali bi bilo lakše nego tražiti ih na više mesta.

**QGIS**: Hvala ti na izdvojenom vremenu i radu na promovisanju i dokumentovanju tokova rada u QGIS-u!

![](../images/ft_potrait_steve_bernard.jpg)

*Portret Stevea Bernarda, urednika interaktivnog dizajna u Financial Times-u.*

**Steven**: Zadovoljstvo mi je, gotovo sam propovednik QGIS-a! Otuda i [31 video-uputstvo](https://t.co/6aTE6G8h0T), a uvek rado širim glas o njemu.

Pitanja za intervju pripremili su A. Neumann i T. Sutton. April 2016.

{{<content-end >}}
