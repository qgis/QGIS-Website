---
HasBanner: false
Reviewed: 1 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
title: Korisničke grupe
type: page

---
{{<content-start >}}
# Korisničke grupe
Lokalne korisničke grupe okupljaju korisnike QGIS-a u njihovoj zemlji i na njihovom jeziku. Organizuju sastanke, razmenjuju znanje i pomažu da se oblikuje QGIS. Ova stranica objašnjava kako grupa funkcioniše i kako da je osnujete.

{{<rich-box-start layoutClass="has-right rounded" >}}

{{<rich-content-start themeClass="coloring-1" >}}
## Pronađite grupu u svojoj blizini
Pretražite grupe po nazivu, zemlji ili kontinentu. Prebacujte se između kartica i tabele koja se može sortirati.

{{<button class="is-success" link="/community/groups/list/" text="Pregledajte spisak" >}}

{{<rich-content-end >}}

{{<rich-right-start >}}

{{<user-groups-stats "groups" "/community/groups/list/" >}}

{{<rich-right-end >}}

{{<rich-box-end >}}

{{<rich-box-start layoutClass="has-right rounded" >}}

{{<rich-content-start themeClass="coloring-1" >}}
## Pogledajte grupe na karti
Svaka istaknuta zemlja ima lokalnu grupu. Izaberite logotip da biste upoznali grupu.

{{<button class="is-success" link="/community/groups/map/" text="Otvori kartu" >}}

{{<rich-content-end >}}

{{<rich-right-start >}}

{{<user-groups-stats "countries" "/community/groups/map/" >}}

{{<rich-right-end >}}

{{<rich-box-end >}}
## Ciljevi korisničke grupe
* Organizovanje susreta korisnika
* Koordinacija razvoja sa naglaskom na regionalne i nacionalne standarde i zahteve
* Širenje informacija o QGIS-u: sastanci, članci u GIS časopisima, informacije o QGIS-u na društvenim mrežama, GIS diskusioni forumi itd.
* Prikupljanje studija slučaja o lokalnoj upotrebi QGIS-a
* Sponzorstvo: lokalne korisničke grupe podstiču se da prikupljaju razumne godišnje članarine (u zavisnosti od zemlje). Prikupljena sredstva mogu se upotrebiti za razvoj relevantnih mogućnosti, otklanjanje grešaka ili donaciju međunarodnom projektu QGIS.
* Osnivanje interesnih grupa, npr. za geodetsko snimanje, urbanističko planiranje, serverske i veb-klijentske aplikacije itd.
* Pokretanje i koordinacija aplikacionih modula, npr. za geodetsko snimanje, urbanističko planiranje, serverske i veb-klijentske aplikacije itd.
* Izbor predstavnika koji će biti [član QGIS-a sa pravom glasa]({{< ref "/community/organisation#voting-members" >}})

## Opšte pretpostavke i preporuke
* lokalne korisničke grupe treba da ostanu neutralne prema proizvođačima i preduzećima
* uspostavite demokratske strukture za lokalni upravni odbor, glasanje i donošenje važnih odluka
* budite transparentni, naročito kada upravljate članarinama i njihovim trošenjem
* povremeno obaveštavajte međunarodni projekat o svojim lokalnim aktivnostima

## Организација
U zavisnosti od vaše zemlje, može se osnovati manje pravno lice, npr. udruženje ili neprofitna organizacija. Prema lokalnim propisima, takvo lice može biti obavezno da se sastaje najmanje jednom godišnje (skupština), objavljuje godišnji izveštaj i članovima omogući uvid u finansijski izveštaj. Često je potrebno i usvajanje statuta.

Statut švajcarske korisničke grupe QGIS-a kao primer:
* Nemački (izvornik): [https://www.qgis.ch/assets/pdf/StatutenderQGISAnwendergruppeSchweiz.pdf](https://www.qgis.ch/assets/pdf/StatutenderQGISAnwendergruppeSchweiz.pdf)
* Francuski (prevod): [https://www.qgis.ch/assets/pdf/StatutsdugroupedutilisateursQGISSuisse.pdf](https://www.qgis.ch/assets/pdf/StatutsdugroupedutilisateursQGISSuisse.pdf)

Obrasci za prijavu članstva:
* Nemački: [https://www.qgis.ch/assets/pdf/QGIS%20Usergruppe%20Beitrittserklaerung.pdf](https://www.qgis.ch/assets/pdf/QGIS%20Usergruppe%20Beitrittserklaerung.pdf)
* Francuski: [https://www.qgis.ch/assets/pdf/QGIS%20groupe%20d%20utilisateurs%20Suisse%20declaration%20d%20adhesion.pdf](https://www.qgis.ch/assets/pdf/QGIS%20groupe%20d%20utilisateurs%20Suisse%20declaration%20d%20adhesion.pdf)

Ove statute i obrasce za prijavu članstva možete koristiti kao polaznu osnovu i prilagoditi ih svojim lokalnim okolnostima.
## Lokalni nacionalni domen qgis.xx
Korisničke grupe mogu registrovati svoje nacionalne domene, npr. qgis.ch ili qgis.uk. Ako je domen već zauzela druga organizacija, preduzeće ili osoba, pokušajte da dogovorite prenos vlasništva na lokalnu korisničku grupu QGIS-a. Međunarodni projekat QGIS registrovao je [QGIS kao žig](../organisation/guidelines), što bi trebalo da vam pomogne u pregovorima.
## Veb-sajt
Veb-sajt vaše lokalne korisničke grupe treba koristiti za objavljivanje svih materijala koji se odnose na informisanje i upravljanje grupom. To obuhvata susrete korisnika, studije slučaja, zajedničke materijale, diskusione forume itd. Javni materijali treba da budu dostupni bez prijavljivanja (npr. nemojte zahtevati da zainteresovani budu članovi društvene mreže kao što su Facebook ili Google+). Upotreba društvenih mreža se preporučuje, ali one ne treba da budu jedini kanal informisanja. Na veb-sajtu korisničke grupe QGIS-a treba obezbediti RSS dovode.

Srećno sa organizovanjem lokalne korisničke grupe! Obavestite međunarodni tim QGIS-a tako što ćete se prijaviti na mejling listu zajednice QGIS-a i izvestiti o svom napretku. Slobodno postavite pitanja o osnivanju i održavanju lokalne korisničke grupe.
## Početni paket
### Hosting na poddomenu QGIS.org
Korisničke grupe podstiču se da koriste zvanični vizuelni identitet QGIS.org i smeste svoj veb-sajt na poddomen QGIS.org (npr. `sweden.qgis.org`). Možete koristiti pripremljeni repozitorijum sa šablonom na adresi [https://github.com/qgis/QGIS-User-Group-Website](https://github.com/qgis/QGIS-User-Group-Website). Ova opcija obezbeđuje usklađenost sa izgledom glavnog veb-sajta QGIS-a. Pažljivo pročitajte i pratite uputstva za podešavanje navedena u repozitorijumu.
### Pristup za slanje vesti u QGIS News Feed
Lokalne korisničke grupe mogu zatražiti pristup [sistemu QGIS News Feed](https://feed.qgis.org), koji omogućava slanje vesti (o događajima, kampanjama za grupno finansiranje, susretima ili obaveštenjima). One će se pojaviti u odeljku sa vestima QGIS-a nakon odobrenja moderatora. Ovo je odličan način da aktivnosti svoje grupe podelite sa svetskom zajednicom QGIS-a.
### Šablon za lokalni nacionalni domen qgis.xx
Ako ne želite hosting na poddomenu QGIS.org, svoj veb-sajt možete oblikovati pomoću šablona dostupnog na adresi [https://github.com/qgis/qgis-template.github.io](https://github.com/qgis/qgis-template.github.io) ili ga napraviti od početka.

{{<content-end >}}
