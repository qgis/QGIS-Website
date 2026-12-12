---
Reviewed: 4 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Vodič za instaliranje
type: page

---
{{<content-start >}}
# QGIS instalateri
QGIS je dostupan na Windows-u, macOS-u, Linux-u, FreeBSD-u, OpenBSD-u, Android-u i iOS-u.

![Ikone operativnih sistema](img/icons.png)

Preporučujemo instaliranje paketa izdanja sa dugoročnom podrškom (LTR), jer se pre objavljivanja strože testiraju i dobijaju ispravke najmanje godinu dana.

Pogledajte i [glavnu stranicu instalatera]({{< ref "download" >}}).

Radi isprobavanja predstojećeg izdanja i omogućavanja neprogramerima da pomognu razvoju, pružamo i testne pakete (pročitajte [upozorenje](#warning)).

U fazi zamrzavanja novih mogućnosti pre izdanja (pogledajte [raspored izdanja]({{< ref "roadmap#release-schedule" >}})), ovi paketi su praktično **predizdanja koja posebno podstičemo korisnike da testiraju**.
# Windows
Postoje dve opcije instaliranja na Windows-u:
## Offline (samostalni) instaleri
Samostalni instalateri sadrže sve potrebno za QGIS u jednom preuzimanju. Kada preuzmete instalater, internet nije potreban za završetak instaliranja. Pri novom izdanju potrebno je ponovo preuzeti ceo instalater radi nadogradnje. Za početnike je ovo verovatno najlakši način instaliranja QGIS-a:
| Ослободи | Verzija | Paket | Alternativa |
| --- | --- | --- | --- |
| Najnovije izdanje | {{< param "release" >}} {{< param "codename" >}} {{< param "releasenote" >}} | [Instalater]({{< param "lr_msi" >}}) [Kontrolna suma]({{< param "lr_sha" >}}) | [Torrent]({{< param "lr_msi_torrent" >}}) [Magnet]({{< param "lr_msi_magnet" >}}) [Metalink]({{< param "lr_msi_meta4" >}}) |
| Izdanje sa dugoročnom podrškom | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | [Instalater]({{< param "ltr_msi">}}) [Kontrolna suma]({{< param "ltr_sha">}}) | [Torrent]({{< param "ltr_msi_torrent" >}}) [Magnet]({{< param "ltr_msi_magnet" >}}) [Metalink]({{< param "ltr_msi_meta4" >}}) |
| Razvoj | {{< param "devversion" >}} master | [Nedeljni snimci]({{< param "weekly_msi">}}) | – |

Zbog velike veličine opcione projekcione mreže izostavljene su iz podrazumevanog instalatera. QGIS tokom rada prepoznaje kada su potrebne za reprojekciju i traži ručno preuzimanje.

Za okruženja u kojima to nije moguće ili praktično postoje i samostalni instalateri sa mrežama. Od verzije 4.0.1 običan instalater ima 0,5 GiB, a instalater sa svim mrežama 1,2 GiB.
| Ослободи | Verzija | Paket | Alternativa |
| --- | --- | --- | --- |
| Najnovije izdanje | {{< param "release" >}} {{< param "codename" >}} {{< param "releasenote" >}} | [Instalater]({{< param "lr_grids_msi" >}}) [Kontrolna suma]({{< param "lr_grids_sha" >}}) | [Torrent]({{< param "lr_grids_msi_torrent" >}}) [Magnet]({{< param "lr_grids_msi_magnet" >}}) [Metalink]({{< param "lr_grids_msi_meta4" >}}) |
| Izdanje sa dugoročnom podrškom | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | [Instalater]({{< param "ltr_grids_msi">}}) [Kontrolna suma]({{< param "ltr_grids_sha">}}) | [Torrent]({{< param "ltr_grids_msi_torrent" >}}) [Magnet]({{< param "ltr_grids_msi_magnet" >}}) [Metalink]({{< param "ltr_grids_msi_meta4" >}}) |

Mreže se mogu dodati kasnije uključenim programom „OSGeo4W Setup”, instaliranjem paketa `proj-data`. Može se koristiti i uključena alatka komandne linije [projsync](https://proj.org/en/stable/apps/projsync.html) za preuzimanje mreža određene oblasti.

Nedeljni snimci noćnog OSGeo4W paketa qgis-dev namenjeni su korisnicima koji iz nekog razloga ne mogu koristiti OSGeo4W (pogledajte ispod) ili žele samostalne instalatere. U fazi zamrzavanja mogućnosti služe i kao instalateri **kandidata za izdanje**.
## Online (OSGeo4W) instaler
Napredniji korisnici treba da koriste OSGeo4W pakete. Instalater omogućava paralelnu instalaciju više QGIS verzija i efikasnije ažuriranje, jer se za svako izdanje preuzimaju i instaliraju samo izmenjene komponente.

OSGeo4W repozitorijum sadrži mnogo softvera OSGeo projekata. Uključeni su QGIS i sve zavisnosti, Python, GRASS, GDAL i drugi. Instalater može instalirati preko interneta ili unapred preuzeti sve potrebne pakete. Fajlovi se čuvaju u lokalnom direktorijumu za buduće instalacije i mogu se koristiti van mreže.

Koraci instaliranja:
- Preuzmite [OSGeo4W instalater](https://download.osgeo.org/osgeo4w/v2/osgeo4w-setup.exe) i pokrenite ga.
- Izaberite _Express Install_ pa _QGIS_ za _najnovije izdanje_ i/ili _QGIS LTR_ za _izdanje sa dugoročnom podrškom_.

Umesto brze instalacije _Express_, možete izabrati _Advanced Install_, otvoriti odeljak _Desktop_ i izabrati jedan ili više paketa:
| Ослободи | Verzija | Paket | Опис |
| --- | --- | --- | --- |
| Najnovije izdanje | {{< param "release" >}} {{< param "codename" >}} {{< param "releasenote" >}} | qgis | Ослободи |
|  |  | qgis-rel-dev [[1]](#id1) | Noćna izgradnja predstojećeg izdanja sa ispravkama |
| Izdanje sa dugoročnom podrškom | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | qgis-ltr | Ослободи |
|  |  | qgis-ltr-dev [[1]](#id1) | Noćna izgradnja predstojećeg izdanja sa dugoročnom podrškom (Qt5) |
| Razvoj | {{< param "devversion" >}} master | qgis-dev [[1]](#id1) | Noćna izgradnja razvojne verzije[[2]](#id2) |

{{< footnote "1" >}} Noćne verzije su izgradnje za otklanjanje grešaka, sa dijagnostičkim izlazom koji programerima pomaže da razumeju probleme.

{{< footnote "2" >}} Verzija 4.0 označava prelazak na Qt6. U ranijim verzijama QGIS-a podrška za Qt6 bila je eksperimentalna. Od 4.0 podržan je samo Qt6.

Paketi iz gornje tabele instaliraju samo zavisnosti potrebne za rad QGIS-a. Postoje i odgovarajući metapaketi sa sufiksima `-full-free` i `-full`. Varijanta `-full-free` sadrži dodatne opcione zavisnosti popularnih dodataka koji nisu u podrazumevanoj instalaciji. Varijanta `-full` uključuje sve iz `-full-free` i vlasnička proširenja poput Oracle drajvera, ECW i MrSID.

Brze instalacije koriste odgovarajuću varijantu `-full`, a samostalni instalateri takođe se prave iz tih OSGeo4W skupova paketa.

Varijante `-full-grids` uključuju opcione projekcione mreže, odnosno `-full` i paket `proj-data`. Veliki samostalni instalateri zasnovani su na njima.

Pre instaliranja noćnih verzija pročitajte [upozorenja](#warning) ispod.
# Linux
Većina Linux distribucija deli QGIS u više paketa; verovatno su vam potrebni `qgis` i `qgis-python` za dodatke. Paketi poput `qgis-grass` ili `qgis-plugin-grass` i `qgis-server` mogu se instalirati po potrebi.

Ispod su uputstva za pojedinačne distribucije. Za većinu postoje uputstva za stabilni QGIS i najnoviju testnu verziju (pročitajte [upozorenje](#warning)).
## Debian / Ubuntu
### Brzi početak
{{<rich-box-start icon="💁" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Napomena
U sledećem odeljku nalaze se SVE opcije instaliranja različitih QGIS verzija na različitim Debian/Ubuntu verzijama. Ako imate problema, proverite da li je distribucija i dalje podržana: repozitorijumi sadrže i stare **nepodržane** distribucije sa poslednjom podržanom QGIS verzijom, koje su u međuvremenu možda prestale da rade.

{{<rich-content-end >}}

{{<rich-box-end >}}

Jednostavno instalirajte najnoviji stabilni QGIS ({{< param "version" >}}.x {{< param "codename" >}}) na Debian ili Ubuntu bez uređivanja konfiguracionih fajlova.

{{<rich-box-start icon="🌀" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Napomena
Iako na nekim mestima piše „Debian”, ovo radi i za „Ubuntu”, jer je na našem serveru jedno simbolička veza ka drugom.

{{<rich-content-end >}}

{{<rich-box-end >}}

Prvo instalirajte alatke potrebne za ova uputstva:
```
sudo apt install gnupg software-properties-common
```
Sada instalirajte QGIS ključ potpisivanja kako bi softver iz QGIS repozitorijuma bio pouzdan i mogao da se instalira:
```
sudo mkdir -m755 -p /etc/apt/keyrings  # not needed since apt version 2.4.0 like Debian 12 and Ubuntu 22 or newer
sudo wget -O /etc/apt/keyrings/qgis-archive-keyring.gpg https://download.qgis.org/downloads/qgis-archive-keyring.gpg
```
Dodajte QGIS repozitorijum za najnoviji stabilni QGIS ({{< param "version" >}}.x {{< param "codename" >}}) u `/etc/apt/sources.list.d/qgis.sources`. Otvorite fajl u uređivaču teksta, npr. `sudo editor /etc/apt/sources.list.d/qgis.sources`, i nalepite sledeće, zamenjujući `your-distributions-codename` stvarnim kodnim imenom distribucije (pogledajte [dostupna kodna imena](#available-codenames)):
```
Types: deb deb-src
URIs: https://qgis.org/debian
Suites: your-distributions-codename
Architectures: amd64
Components: main
Signed-By: /etc/apt/keyrings/qgis-archive-keyring.gpg
```
{{<rich-box-start icon="💬" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Napomena
`Suites` u gornjim redovima zavisi od distribucije. `lsb_release -cs` prikazuje njeno ime.

U pojedinim distribucijama, poput Linux Mint-a, `. /etc/os-release; echo "$UBUNTU_CODENAME"` prikazuje ispravno ime distribucije.

Pogledajte [dostupna kodna imena](#available-codenames).

{{<rich-content-end >}}

{{<rich-box-end >}}

Sačuvajte i zatvorite fajl, pa ažurirajte informacije o repozitorijumima:
```
sudo apt update
```
Za instaliranje QGIS-a pokrenite:
```
sudo apt install qgis qgis-plugin-grass
```
{{<rich-box-start icon="✍️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Napomena
Dodajte `qgis-server` prethodnom redu ako želite i QGIS Server

{{<rich-content-end >}}

{{<rich-box-end >}}
### Repozitorijumi
Podrazumevani Debian i Ubuntu repozitorijumi često sadrže starije QGIS verzije.

Za novije verzije dodajte alternativni repozitorijum unošenjem jednog od donjih deb redova u `/etc/apt/sources.list.d/qgis.sources`.

Glavni repozitorijum sadrži više serija paketa za različite verzije **Debian-a i Ubuntu-a**, prema zavisnostima koje pružaju distribucije.

Za Ubuntu smo imali i dodatne pakete u zasebnom repozitorijumu zasnovanom na [ubuntugis](https://launchpad.net/~ubuntugis), sa novijim GIS paketima nego u Ubuntu LTS-u. Za njih uključite i ubuntugis-unstable PPA u /etc/apt/sources.list.d/qgis.list (pogledajte [ubuntugis dokumentaciju](https://trac.osgeo.org/ubuntugis/wiki/UbuntuGISRepository)).

{{<rich-box-start icon="💁" layoutClass="tips" mode="html" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Napomena
Paketi izdanja prave se samo jednom, ubrzo posle objavljivanja nove verzije. Nestabilne Debian testne verzije i ubuntugis-unstable mogu menjati biblioteke, pa paketi za njih s vremenom mogu prestati da rade kada razvoj distribucija i QGIS zavisnosti odmakne. Tada možete:
- preći na stabilni Debian i koristiti njegove pakete izdanja,
- sačekati sledeće izdanje sa ispravkama, zakazano za {{< param "nextpointreleasedate" >}}, koje izlazi mesečno i uključuje ažurirane zavisnosti,
- preći na noćni repozitorijum, dostupan za **dve** grane izdanja i master, čiji se paketi redovno ponovo grade i automatski preuzimaju nove zavisnosti, ili
- napraviti sopstvene pakete (pogledajte [izgradnju Debian paketa](https://github.com/qgis/QGIS/blob/master/INSTALL.md#310-building-debian-packages)).

{{<rich-content-end >}}

{{<rich-box-end >}}

Serije paketa:
| Ослободи | Verzija | Опис | Репозиторијум |
| --- | --- | --- | --- |
| Najnovije izdanje | {{< param "version" >}}.x {{< param "codename" >}} {{< param "releasenote">}} | Izdanje za **Debian i Ubuntu** | https://qgis.org/debian <br> https://qgis.org/ubuntu |
|  |  | Izdanje sa ubuntugis-unstable zavisnostima | https://qgis.org/ubuntugis |
|  |  | Noćna izgradnja predstojećeg izdanja sa ispravkama za Debian i Ubuntu | https://qgis.org/debian-nightly-release <br> https://qgis.org/ubuntu-nightly-release |
|  |  | Noćna izgradnja predstojećeg izdanja sa ubuntugis-unstable zavisnostima | https://qgis.org/ubuntugis-nightly-release |
| Repozitorijum izdanja sa dugoročnom podrškom | {{< param "ltrversion" >}}.x {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | Izdanje za **Debian i Ubuntu** | https://qgis.org/debian-ltr https://qgis.org/ubuntu-ltr |
|  |  | Izdanje sa ubuntugis-unstable zavisnostima | https://qgis.org/ubuntugis-ltr |
|  |  | Noćna izgradnja predstojećeg izdanja sa ispravkama za Debian i Ubuntu | https://qgis.org/debian-nightly-ltr <br> https://qgis.org/ubuntu-nightly-ltr |
|  |  | Noćna izgradnja predstojećeg izdanja sa ubuntugis-unstable zavisnostima | https://qgis.org/ubuntugis-nightly-ltr |
| Razvojna verzija | {{< param "devversion" >}} master | Noćna izgradnja za **Debian i Ubuntu** [[2]](#id2) | https://qgis.org/debian-nightly <br> https://qgis.org/ubuntu-nightly |
|  |  | Noćna izgradnja sa ubuntugis-unstable zavisnostima [[2]](#id2) | https://qgis.org/ubuntugis-nightly |

{{< footnote "2" >}} Noćne verzije su izgradnje za otklanjanje grešaka, sa dijagnostičkim izlazom

<small>
Sledeće izdanje sa ispravkama: {{< param "nextpointreleasedate" >}}


Sledeće izdanje: {{< param "nextreleasedate" >}}

(Više datuma u rasporedu izdanja na [planu razvoja]({{< ref "resources/roadmap" >}})) </small>
#### Podržane verzije distribucija:{#available-codenames }
| Distribucija | Verzija | Kodno ime | Samo LTR[[1]](#id1) | ubuntugis[[2]](#id2) |
| --- | --- | --- | --- | --- |
| Debian | 12.x (oldstable) | bookworm | да |  |
|  | 13.x (stable) | trixie[[3]](#id3) |  |  |
|  | nestabilno | sid |  |  |
| Ubuntu | 26.04 (LTS) | resolute[[5]](#id5) |  |  |
|  | 25.10 | questing[[4]](#id4) |  |  |
|  | 25.04 | plucky[[3]](#id3) |  |  |
|  | 24.04 (LTS) | noble | да | да |
|  | 22.04 (LTS) | jammy | да | да |

{{< footnote "1" >}} dostupne Debian/Ubuntu zavisnosti nisu spremne za QGIS 4 (Qt6 ili zavisni paket, Python ili sip su prestari)

{{< footnote "2" >}} izgradnje zasnovane na ubuntugis zavisnostima

{{< footnote "3" >}} počev od 3.40.8/3.44.0

{{< footnote "4" >}} počev od 3.40.11/3.44.3

{{< footnote "5" >}} počev od 4.0.1/3.44.9

Za korišćenje QGIS arhive prvo dodajte javni ključ njenog repozitorijuma:
```
wget https://download.qgis.org/downloads/qgis-archive-keyring.gpg
gpg --no-default-keyring --keyring ./qgis-archive-keyring.gpg --list-keys
```
Treba da ispiše:
```
./qgis-archive-keyring.gpg
--------------------------
pub   rsa4096 2022-08-08 [SCEA] [expires: 2027-08-08]
      2D7E3441A707FDB3E7059441D155B8E6A419C5BE
uid           [ unknown] QGIS Archive Automatic Signing Key (2022-2027) <qgis-developer@lists.osgeo.org>
```
Nakon provere izlaza ključ možete instalirati pomoću:
```
sudo mkdir -m755 -p /etc/apt/keyrings  # not needed since apt version 2.4.0 like Debian 12 and Ubuntu 22 or newer
sudo cp qgis-archive-keyring.gpg /etc/apt/keyrings/qgis-archive-keyring.gpg
```
Ključ možete preuzeti i neposredno, bez ručne provere:
```
sudo mkdir -m755 -p /etc/apt/keyrings  # not needed since apt version 2.4.0 like Debian 12 and Ubuntu 22 or newer
sudo wget -O /etc/apt/keyrings/qgis-archive-keyring.gpg https://download.qgis.org/downloads/qgis-archive-keyring.gpg
```
Kada je prsten ključeva postavljen, možete dodati repozitorijum. Napravite ili otvorite `/etc/apt/sources.list.d/qgis.sources`, npr. `sudo editor /etc/apt/sources.list.d/qgis.sources`, i dodajte sledeći sadržaj, zamenjujući `*repository*` i `*codename*` vrednostima iz gornje tabele:
```
Types: deb deb-src
URIs: *repository*
Suites: *codename*
Architectures: amd64
Components: main
Signed-By: /etc/apt/keyrings/qgis-archive-keyring.gpg
```
Primer za najnovije izdanje sa dugoročnom podrškom za Ubuntu 22.04 Jammy:
```
Types: deb deb-src
URIs: https://qgis.org/ubuntu-ltr
Suites: jammy
Architectures: amd64
Components: main
Signed-By: /etc/apt/keyrings/qgis-archive-keyring.gpg
```
Zatim unesite naredbe ispod za instaliranje QGIS-a:
```
sudo apt update
sudo apt install qgis qgis-plugin-grass
```
Ako želite QGIS Server, unesite:
```
sudo apt update
sudo apt install qgis-server --no-install-recommends --no-install-suggests
# if you want to install server Python plugins
apt install python3-qgis
```
{{<rich-box-start icon="💁" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Napomena
Pre ažuriranja uklonite sve QGIS i GRASS pakete koje ste instalirali iz drugih repozitorijuma.

{{<rich-content-end >}}

{{<rich-box-end >}}
## Flatpak
{{<rich-box-start icon="💡" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Napomena
Flatpak je univerzalni format paketa za sve Linux distribucije. Paketi su izolovani od sistema, što može poboljšati bezbednost i stabilnost. Na primer, možete koristiti najnoviji QGIS na stabilnoj distribuciji.

Flatpak aplikacije podrazumevano se instaliraju za sve korisnike, ali argumentom `--user` mogu se instalirati samo za jednog.

Samo korisnici sa dozvolom `sudo` mogu menjati sistemske Flatpak aplikacije i repozitorijume, ali svi ih mogu ažurirati. To je korisno na računarima kojima se centralno upravlja.

{{<rich-content-end >}}

{{<rich-box-end >}}

Flathub zajednica održava Flatpak samo za stabilni QGIS.

Opšte napomene o instaliranju potražite na [Flathub sajtu](https://flatpak.org/setup).

[Ovde je QGIS na Flathub-u](https://flathub.org/apps/details/org.qgis.qgis).

Za instaliranje:
```
flatpak install flathub org.qgis.qgis
```
Bićete upitani koju QGIS verziju želite da koristite.

Aplikacija treba da se pojavi u pokretaču; možete koristiti i naredbu:
```
flatpak run org.qgis.qgis
```
Za ažuriranje Flatpak aplikacija, uključujući QGIS:
```
flatpak update
```
Na pojedinim distribucijama za prikaz dijaloga fajlova potrebni su `xdg-desktop-portal` i `xdg-desktop-portal-gtk`, `xdg-desktop-portal-kde` ili `xdg-desktop-portal-cosmic`.

Pogledajte [Flathub fajlove ovde](https://github.com/flathub/org.qgis.qgis) i [ovde prijavite probleme](https://github.com/flathub/org.qgis.qgis/issues).
### Prikaz verzije izvršnog okruženja
Ako su vam potrebni sledeći dodaci, važno je znati koje izvršno okruženje koristi QGIS:
```
flatpak info org.qgis.qgis --show-runtime
```
### Podrška za proširenja
Ako dodatak zahteva dodatne Python module, možete ih instalirati ovako (primer za `scipy`):
```
flatpak run --devel --command=pip3 org.qgis.qgis install scipy --user

# NOTE: you will likely get an error like: "error: runtime/org.kde.Sdk/x86_64/VERSION not installed" then also do:
flatpak install runtime/org.kde.Sdk/x86_64/VERSION
```
### HTML iscrtavanje
Ako želite HTML, na primer u rasporedima karte, potreban je `QtWebkit`. Može se instalirati iz Flatpak komandne linije
```
flatpak install app/io.qt.qtwebkit.BaseApp/x86_64/VERSION
# ⚠️ WARNING: This is considered insecure and is therefore not provided by default.
```
## Fedora
{{<rich-box-start icon="🙋‍♂️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Napomena
Nije uobičajeno instalirati klijentske i serverske aplikacije na isti računar.

{{<rich-content-end >}}

{{<rich-box-end >}}

Pakete za Fedora varijante preuzmite pomoću `dnf` unošenjem:
```
sudo dnf install qgis python3-qgis qgis-grass qgis-server
```
Ako koristite **Fedora Atomic Desktops**, imate tri opcije:
1. Instalirajte Flatpak

Flatpak je preporučeni način instaliranja na Fedora Atomic Desktops; [pređite na uputstva](#flatpak).
2. Instalirajte QGIS u sistem

Ovo je najlakši način, štedi podatke i prostor na disku, ali malo usporava ažuriranje sistema
```
rpm-ostree install qgis python3-qgis qgis-grass qgis-server
```
3. Instalirajte u toolbox ili distrobox

Pratite [uputstva](#distrobox--toolbx) za `toolbx` i `distrobox`.

Fedora prelazi između trenutnog QGIS izdanja i LTR-a. Nestabilna grana „Rawhide” isporučuje novije, ali potencijalno neispravne verzije.
| Distribucija | Verzija | Верзија QGIS-а |
| --- | --- | --- |
| Fedora | 40 | {{< param "ltrversion" >}}.x {{< param "ltrcodename" >}} {{< param "ltrnote" >}} |
|  | 41 | {{< param "ltrversion" >}}.x {{< param "ltrcodename" >}} {{< param "ltrnote">}} |
|  | 42 | {{< param "version" >}}.x {{< param "codename" >}} {{< param "releasenote">}} |

Uvek ažurne informacije o verzijama:
- [QGIS](https://packages.fedoraproject.org/pkgs/qgis/qgis)
- [QGIS-GRASS](https://packages.fedoraproject.org/pkgs/qgis/qgis-grass)

## NixOS
Najnoviji stabilni i LTR paketi [dostupni su u nixpkgs](https://search.nixos.org/packages?channel=unstable&from=0&size=50&sort=relevance&type=packages&query=qgis). Najnovije razvojne verzije možete pokrenuti i jednom naredbom.
### Osnovna instalacija
**Privremena upotreba:**
```
nix-shell -p qgis --command qgis
```
or
```
nix-shell -p qgis-ltr  --command qgis
```
**Ili dodajte u NixOS configuration.nix da postane deo sistemske instalacije:**

Za LTR:
```  
  environment.systemPackages = [
    pkgs.qgis-ltr
  ];
```
Za najnoviju stabilnu verziju:
```
environment.systemPackages = [
    pkgs.qgis
  ];
```
### Pokretanje razvojnih snimaka — udaljeno
Razvojne QGIS verzije možete jednom naredbom pokrenuti neposredno sa GitHub-a za bilo koju Git reviziju posle 9. jula 2025, iz grane ili zahteva za izmenu. Nix automatski gradi i pokreće zadatu verziju.

Za pokretanje trenutne izmene grane master:
```
nix run github:qgis/QGIS#qgis
```
Za pokretanje određene revizije:
```
nix run github:qgis/QGIS/<git revision>#qgis
```
Za pokretanje zahteva za izmenu ili grane:
```
nix run github:qgis/QGIS/<git branch>#qgis
```
### Pokretanje razvojnih snimaka — lokalno
Ako imate lokalnu Git kopiju QGIS-a, možete pokrenuti lokalno stablo izvornog koda:
```
nix run .#qgis
```
Razvojno okruženje možete napraviti i sledećom naredbom u korenu lokalnog QGIS Git direktorijuma:
```
nix develop
```
Nakon ove naredbe u terminalu se prikazuju dodatna uputstva za izgradnju.
### Pokretanje sa dodatnim Python paketima:
Zbog izolacije Nix paketa, za dodatne Python pakete dostupne QGIS-u morate zameniti definiciju paketa. Na primer, za rad sa NumPy, GeoPandas i Rasterio bibliotekama:

**Privremena upotreba:**
```
nix-shell -p \
      'qgis.override { extraPythonPackages = (ps: [ ps.numpy ps.future ps.geopandas ps.rasterio ps.debugpy ]);}' \
      --command "qgis"
```
**Ili dodajte u NixOS configuration.nix da postane deo sistemske instalacije:**
```
{
  config,
  pkgs,
  ...
}: {
  environment.systemPackages = with pkgs; [
    (qgis.override {
      extraPythonPackages = ps:
        with ps; [
          numpy
          geopandas
          rasterio
        ];
    })
    # other packages
  ];
}

```
## SUSE / OpenSUSE
Najnoviji stabilni i LTR paketi `qgis` i `qgis-ltr` dostupni su u repozitorijumima:
| Distribucija | Репозиторијум |
| --- | --- |
| Tumbleweed | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Tumbleweed/ |
| Leap 15.2 | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Leap_15.2/ |
| Leap 15.1 | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Leap_15.1/ |
| Factory ARM | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Factory_ARM/ |
| Factory PowerPC | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Factory_PowerPC/ |
| SLE 15 SP1 Backports | https://download.opensuse.org/repositories/Application:/Geo/SLE_15_SP1_Backports/ |
| SLE 15 SP1 Backports debug | https://download.opensuse.org/repositories/Application:/Geo/SLE_15_SP1_Backports_debug/ |

Svi paketi uključuju GRASS i Python podršku.

Svi openSUSE Geo repozitorijumi: https://download.opensuse.org/repositories/Application:/Geo/

Instalirajte QGIS naredbom:
```
sudo zypper in qgis qgis-plugin-grass 
```
Na OpenSUSE microOS, Kalpa, Aeon i drugim nepromenljivim varijantama pratite `distrobox` [uputstva](#distrobox--toolbx). Instaliranje u osnovni sistem moguće je, ali nije preporučeno.
## Mandriva
### Stabilni QGIS
Trenutno:
```
urpmi qgis-python qgis-grass
```
## Slackware
### Stabilni QGIS
Paketi na https://slackbuilds.org/result/?search=qgis
## Arch Linux
### Stabilni QGIS
Stabilni QGIS dostupan je u zvaničnom Arch Linux repozitorijumu: https://archlinux.org/packages/extra/x86_64/qgis/

Instalirajte pomoću:
```
pacman -S qgis
```
### QGIS LTR
QGIS izdanje sa dugoročnom podrškom dostupno je u AUR-u (Arch User Repository).

Instalirajte pomoću yaourt ili drugog upravljača paketima sa AUR podrškom:
```
yaourt -S qgis-ltr
```
O greškama i drugom ponašanju pročitajte komentare: https://aur.archlinux.org/packages/qgis-ltr/
### Testni QGIS
Testni QGIS dostupan je u AUR-u (Arch User Repository).

Instalirajte pomoću yaourt ili drugog upravljača paketima sa AUR podrškom:
```
yaourt -S qgis-git
```
O greškama i drugom ponašanju pročitajte komentare: https://aur.archlinux.org/packages/qgis-git
## Spack
Spack je upravljač paketima nezavisan od Linux distribucije, razvijen za računarstvo visokih performansi.

Opšte informacije o instaliranju Spack-a: https://github.com/spack/spack

Informacije o QGIS paketu na Spack sajtu: https://packages.spack.io/package.html?name=qgis

Za instaliranje:
```
spack install qgis
```
koji gradi i instalira QGIS i **sve** zavisnosti od početka. Zatim se QGIS koristi pomoću:
```
spack load qgis
```
Za dodatne Python pakete preporučuje se Spack okruženje. Na primer:
```
spack env create myenv
spack env activate -p myenv
spack add qgis py-lz4
spack install
```
Spack probleme prijavite na: https://github.com/spack/spack/issues
## Distrobox & Toolbx
Za instaliranje QGIS-a na bilo kom Linux sistemu možete koristiti i `distrobox` ili `toolbx`. Omogućavaju instaliranje uobičajenih distribucija poput Fedora-e, OpenSUSE-a ili Ubuntu-a u kontejneru. Verzija može biti različita od glavnog sistema, što pruža noviji, testni ili stabilniji QGIS.

{{<rich-box-start icon="🙋‍♀️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Napomena
OpenSUSE i uBlue sistemi zasnovani na Fedora-i unapred instaliraju `distrobox`, dok Fedora na Atomic Desktops instalira `toolbx`. `distrobox` olakšava grafičku integraciju, a za `toolbx` treba ručno dodati stavku pokretača. Oba, `distrobox` i `toolbx`, mogu koristiti sve dostupne sistemske slike, mada `distrobox` prikazuje više opcija.

{{<rich-content-end >}}

{{<rich-box-end >}}

Za podešavanje distrobox-a, ovde na primeru OpenSUSE Tumbleweed-a:
```
distrobox-create box -i registry.opensuse.org/opensuse/toolbox:latest

distrobox-enter box
sudo zypper in qgis
distrobox-export --app qgis qgis-plugin-grass
```
Ažuriranje QGIS-a u distrobox-u:
```
distrobox upgrade --all
```
Pravljenje toolbx-a:
```
toolbox create box -i registry.fedoraproject.org/fedora-toolbox:rawhide

toolbox enter box
sudo dnf install qgis qgis-grass python3-qgis
```
Ažuriranje QGIS-a u toolbx-u:
```
toolbx run -c box sudo dnf update
```
# Mac OS X / macOS
## Binarni paketi (instaleri)
Zvanični objedinjeni, potpisani i overeni macOS instalateri dostupni su na [stranici preuzimanja QGIS-a]({{< ref "download" >}}). Kompatibilni su sa High Sierra (10.14) i novijim sistemima za Intel x64 i Apple silicon (ARM).

Posle preuzimanja otvorite DMG fajl. Prevucite QGIS aplikaciju u fasciklu Applications.
| Ослободи | Verzija | Paket | Alternativa |
| --- | --- | --- | --- |
| Najnovije izdanje | {{< param "release" >}} {{< param "codename" >}} | [Instalater]({{< param "lr_dmg" >}}) [Kontrolna suma]({{< param "lr_dmg_sha" >}}) | [Torrent]({{< param "lr_dmg_torrent" >}}) [Magnet]({{< param "lr_dmg_magnet" >}}) [Metalink]({{< param "lr_dmg_meta4" >}}) |
| Izdanje sa dugoročnom podrškom | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | [Instalater]({{< param "ltr_dmg" >}}) [Kontrolna suma]({{< param "ltr_dmg_sha" >}}) | [Torrent]({{< param "ltr_dmg_torrent" >}}) [Magnet]({{< param "ltr_dmg_magnet" >}}) [Metalink]({{< param "ltr_dmg_meta4" >}}) |

## MacPorts
Sistem paketa [MacPorts](https://www.macports.org) nudi najnoviji QGIS 3.x (port `qgis3`) i LTR (port `qgis3-ltr`). Instalira se za izvornu arhitekturu Intel x64 ili Apple silicon. Glavne zavisnosti, poput GDAL-a, PDAL-a i GRASS GIS-a, obično su najnovije dostupne verzije.

[Instaliranje i ažuriranje MacPorts-a](https://guide.macports.org) i njegovih _portova_ obavlja se iz _terminala_. QGIS se ipak instalira kao aplikacija na `/Applications/MacPorts/QGIS3.app`.

Informacije o portu:
```
sudo port info qgis3
```
Instaliranje porta, npr. sa GRASS GIS-om:
```
sudo port install qgis3 +grass
```
Ažuriranje:
```
sudo port selfupdate
sudo port upgrade outdated
```
{{<rich-box-start icon="👩‍💻" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Napomena
Istovremena instalacija Homebrew-a i MacPorts-a nije kompatibilna i gotovo sigurno izaziva sukobe. Ako izaberete jedan sistem paketa, drugi treba ukloniti.

{{<rich-content-end >}}

{{<rich-box-end >}}
## Starija izdanja
Prethodna izdanja zvaničnog instalatera: https://qgis.org/downloads/macos/.

Prethodna izdanja kyngchaos instalatera: https://www.kyngchaos.com/software/archive/qgis/. Najstariji podržavaju macOS 10.4 Tiger.
# FreeBSD
## Stabilni QGIS
Za instaliranje QGIS-a iz binarnih paketa unesite
```
pkg install qgis
```
Za prilagođavanje opcija kompajliranja možete ga izgraditi iz FreeBSD portova
```
cd /usr/ports/graphics/qgis
make install clean
```
## QGIS LTR
Za instaliranje QGIS-a iz binarnih paketa unesite
```
pkg install qgis-ltr
```
Za prilagođavanje opcija kompajliranja možete ga izgraditi iz FreeBSD portova
```
cd /usr/ports/graphics/qgis-ltr
make install clean
```
# OpenBSD
Stabilni QGIS

Za instaliranje QGIS-a iz spoljnog paketa
```
pkg_add qgis
```
Pogledajte:
- https://openbsd.app/?search=qgis za OpenBSD -stable
- https://openbsd.app/?search=qgis&current=on za OpenBSD -current

# Kontejnerske slike
Eksperimentalne višearhitekturne JupyterLab QGIS slike kontejnera sa GPU ubrzanjem.
- Trenutni `os/arch`: `linux/amd64`, `linux/arm64/v8`
  - Pokretanje na Apple M seriji pomoću [Docker Desktop-a](https://www.docker.com/products/docker-desktop/)
  - ili pomoću [Podman Desktop-a](https://podman-desktop.io) bez administratorskog režima.
- Osnovne slike: [Debian](https://hub.docker.com/_/debian) i [Ubuntu](https://hub.docker.com/_/ubuntu)
  - Slike sa GPU ubrzanjem zasnovane su na [CUDA](https://hub.docker.com/r/nvidia/cuda) (Ubuntu).
- [TurboVNC](https://turbovnc.org): brza VNC verzija
  - Slike zasnovane na CUDA koriste [VirtualGL](https://virtualgl.org) za ubrzavanje OpenGL aplikacija.
- Samo Python — bez [Conda](https://github.com/conda/conda) / [Mamba](https://github.com/mamba-org/mamba)

{{<rich-box-start icon="🧑‍💻" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Napomena
Poznato je da se `linux/arm64/v8` JupyterLab QGIS slike kontejnera nasumično ruše na Apple M seriji.

GPU ubrzanje zahteva NVIDIA GPU, NVIDIA Linux drajver i NVIDIA Container Toolkit.

{{<rich-content-end >}}

{{<rich-box-end >}}

Više informacija: <https://github.com/b-data/jupyterlab-qgis-docker-stack>.
## Stabilni QGIS
Za pokretanje kontejnera sa najnovijim stabilnim QGIS-om unesite
```shell
docker run -it --rm \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/qgis/base
```
Za pokretanje GPU ubrzanog kontejnera sa najnovijim stabilnim QGIS-om unesite
```shell
docker run -it --rm \
  --gpus 'device=all' \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/cuda/qgis/base
```
## QGIS LTR
Za pokretanje kontejnera sa najnovijim QGIS LTR-om unesite
```shell
docker run -it --rm \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/qgis/base:ltr
```
Za pokretanje GPU ubrzanog kontejnera sa najnovijim QGIS LTR-om unesite
```shell
docker run -it --rm \
  --gpus 'device=all' \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/cuda/qgis/base:ltr
```
## Верзија QGIS-а
Za pokretanje kontejnera sa određenom QGIS verzijom unesite
```shell
docker run -it --rm \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/qgis/base:MAJOR[.MINOR[.PATCH]]
```
{{<rich-box-start icon="🐳" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Napomena
Slike kontejnera na Quay-u dostupne su za QGIS verzije ≥ 3.40.4.

Za QGIS 3.28.4 do 3.40.3 koristite `glcr.b-data.ch/jupyterlab/qgis/base:MAJOR[.MINOR[.PATCH]]`.

{{<rich-content-end >}}

{{<rich-box-end >}}

Za pokretanje GPU ubrzanog kontejnera sa određenom QGIS verzijom unesite
```shell
docker run -it --rm \
  --gpus 'device=all' \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/cuda/qgis/base:MAJOR[.MINOR[.PATCH]]
```
{{<rich-box-start icon="🔥" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Napomena
GPU ubrzane slike kontejnera na Quay-u dostupne su za QGIS verzije ≥ 3.40.4.

Za QGIS 3.34.0 do 3.40.3 koristite `glcr.b-data.ch/jupyterlab/cuda/qgis/base:MAJOR[.MINOR[.PATCH]]`.

{{<rich-content-end >}}

{{<rich-box-end >}}
# Upozorenje za QGIS Testing
{{<rich-box-start icon="⚠️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-6" >}}
##### Упозорење
Testni QGIS paketi dostupni su za neke platforme uz stabilnu verziju. Sadrže neobjavljen softver na kome se još radi. Namenjeni su samo ranim korisnicima za testiranje ispravki i otkrivanje novih grešaka. Iako pažljivo nastojimo da izbegnemo kvarove, u svakom trenutku mogu prestati da rade ili oštetiti podatke. Budite oprezni. Upozoreni ste!

{{<rich-content-end >}}

{{<rich-box-end >}}
# Instalacija iz izvornog koda
Uputstva za izgradnju i instaliranje QGIS-a iz izvornog koda na podržanim platformama nalaze se u [napomenama za programere](https://github.com/qgis/QGIS/blob/master/INSTALL.md).

{{<content-end >}}
