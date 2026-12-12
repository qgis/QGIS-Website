---
draft: false
sidebar: true
subtitle: ''
title: Prijava grešaka
type: page

---
{{<content-start >}}
# Greške, mogućnosti i problemi
QGIS je uglavnom volonterski projekat posvećenog tima programera, autora dokumentacije, prevodilaca i podržavalaca. Uprkos naporima da izdanje bude bez grešaka, neke mogu ostati. Ako ih pronađete ili želite nove mogućnosti, prijavite ih!
## Gde prijaviti?
Svaki deo QGIS projekta ima posebno mesto za prijavljivanje, upravljanje i raspravu o greškama i novim mogućnostima. Prema delu u kom ste naišli na problem, tabela pokazuje odgovarajući repozitorijum:
| Mesto gde ste našli grešku ili za koje tražite mogućnost | Mesto za prijavljivanje problema |
| --- | --- |
| Aplikacije (QGIS Desktop, QGIS Server) | https://github.com/qgis/QGIS/issues |
| QGIS sajt (https://qgis.org) | https://github.com/qgis/QGIS-Website/issues |
| QGIS dokumentacija (https://docs.qgis.org) | https://github.com/qgis/QGIS-Documentation/issues |
| C++ API (https://qgis.org/api) | https://github.com/qgis/QGIS/issues |
| PyQGIS API (https://qgis.org/pyqgis) | https://github.com/qgis/QGIS/issues (za sadržaj) i https://github.com/qgis/pyqgis/issues (za formatiranje) |
| Sajt QGIS dodataka (https://plugins.qgis.org) | https://github.com/qgis/QGIS-Plugins-Website/issues |
| QGIS Hub sajt (https://hub.qgis.org) | https://github.com/qgis/QGIS-Hub-Website/issues |
| QGIS Planet sajt (https://planet.qgis.org) | https://github.com/qgis/QGIS-Planet-Website/issues |
| Sajt pregleda izmena QGIS-a (https://changelog.qgis.org) | https://github.com/kartoza/prj.app/issues |
| Sajt QGIS vesti (https://feed.qgis.org) | https://github.com/qgis/qgis-feed/issues |
| Spoljni dodaci | Repozitorijum autora naveden u opisu dodatka |

Za pomoć i pitanja obratite se [dopisnim listama]({{< ref "community/organisation/mailinglists" >}}).
## Prijavljivanje problema QGIS aplikacija
Problemi QGIS Desktop-a i QGIS Server-a nalaze se na [GitHub-u](https://github.com/qgis/QGIS/issues). Za podnošenje ili komentarisanje prijave registrujte se i prijavite.
### Pre prijavljivanja problema
Pre prijave proverite da koristite podržane verzije {{< param "ltrrelease" >}} ili {{< param "release" >}} ili razvojnu {{< param "devversion" >}} (pogledajte [raspored izdanja]({{< ref "resources/roadmap#release-schedule" >}})). Pregledajte otvorene prijave da ne biste napravili duplikat. Dodatne informacije o postojećem problemu dodajte postojećoj prijavi. Problemi mogu poticati i od spoljnih dodataka; ako ih imate, proverite da li problem postoji bez njih. Ne prijavljujte više nepovezanih grešaka u jednoj prijavi.

Nakon prijavljivanja dostupno je dugme `New Issue`. Izaberite ga i pratite uputstva.

Pre slanja proverite formatiranje klikom na „Preview”. Izbegavajte menjanje postojećih prijava osim radi slovnih grešaka; u drugim slučajevima dodajte komentar.
#### Pravljenje povratnog traga
Pri padu može biti korisno priložiti povratni trag jer problem možda nije ponovljiv na drugom računaru.

Na Linux-u QGIS automatski pokušava da poveže `gdb` sa procesom koji se ruši radi povratnog traga. Neke distribucije ne dozvoljavaju povezivanje otklanjača grešaka sa pokrenutim procesima. Tada `gdb` daje uglavnom beskorisnu poruku poput:

QGIS died on signal 11Could not attach to process. If your uid matches the uid of the target process, check the setting of /proc/sys/kernel/yama/ptrace_scope, or try again as the root user. For more details, see /etc/sysctl.d/10-ptrace.conf ptrace: Operation not permitted. No thread selected No stack. gdb returned 0 Aborted (core dumped)

Tada ponovo uključite ovu mogućnost postavljanjem `kernel.yama.ptrace_scope` na 0 u `/etc/sysctl.d/10-ptrace.conf`, `/etc/sysctl.conf` ili drugom fajlu u `/etc/sysctl.d/` i pokrenite `sysctl -p` kao root. Pri sledećem ponavljanju pada ispisuje se povratni trag.

Ako ne možete ponoviti pad, u trenutnom direktorijumu bi trebalo da postoji ispis memorije procesa, koji se može analizirati nakon njegovog završetka. Zove se `core`, mada ime na nekim sistemima uključuje tačku i identifikator procesa.

Na nekim distribucijama pravljenje ispisa memorije takođe je isključeno. Tada pri padu dobijate samo `Aborted` umesto `Aborted (core dumped)`. Pre pokretanja QGIS-a izvršite `ulimit -c unlimited`. Možete ga dodati i u `.profile` da se uvek uključi pri prijavljivanju.

Za povratni trag iz core fajla pokrenite `gdb /path/to/the/qgis/binary core`. Binarni fajl obično je `/usr/bin/qgis` ili `/usr/bin/qgis.bin` na Debian-u sa GRASS dodatkom. U `gdb` pokrenite `bt` za povratni trag.
#### Dnevnički izlaz na Windows-u
Noćna izgradnja u [OSGeo4W](https://trac.osgeo.org/osgeo4w), paket qgis-dev, uključuje dijagnostički izlaz dostupan kroz [DebugView](https://docs.microsoft.com/en-us/sysinternals/downloads/debugview). Ako pad nije lako ponoviti, izlaz može pokazati gde nastaje.
## Prijavljivanje problema sajta ili dokumentacije
QGIS ima aktivan [sajt](https://qgis.org) i obimnu [dokumentaciju](https://qgis.org/en/docs/index.html). Ako uprkos našim naporima nađete zastarele podatke, pogrešnu ili nejasnu tvrdnju ili nedostatak važnih informacija, slobodno prijavite.

Glavni izvori ovih dokumenata nalaze se u GitHub repozitorijumima, pa je za prijavljivanje i zakrpe potreban GitHub nalog i prijavljivanje.

Prvo [napravite GitHub nalog](https://github.com/join).

Zatim izaberite odgovarajući repozitorijum:
- https://github.com/qgis/QGIS-Documentation/issues za QGIS dokumentaciju
- https://github.com/qgis/QGIS-Website/issues za sajt

Proverite da li problem već postoji.

Kliknite **New Issue**, unesite naslov i jasan opis problema.

Kada završite, kliknite **Submit new issue**.

Napomena

Veza `Fix me` pri dnu svake stranice sajta pomaže da neposredno poboljšate stranicu i pošaljete zahtev za izmenu.

Ova opcija postoji i u podnožju dokumentacije.
## Prijavljivanje problema dodataka
Većina QGIS dodataka objavljena je u zvaničnom [repozitorijumu dodataka](https://plugins.qgis.org/plugins/). Greške i zahtevi novih mogućnosti **moraju** se prijaviti u njihovom odgovarajućem sistemu:
- Za dodatke iz QGIS repozitorijuma veza ka sistemu prijava nalazi se u metapodacima. Inače pogledajte dokumentaciju dodatka za odgovarajuću adresu ili kontakt programera.
  
  Ako podataka nema, prijavite to [dopisnoj listi programera](https://lists.osgeo.org/mailman/listinfo/qgis-developer).
- Za druge dodatke ne možemo obezbediti dostupnost tih podataka.

## Slanje zakrpe QGIS projektima
Pored prijavljivanja, možete pomoći ispravljanjem problema. To se na GitHub-u radi zahtevima za izmenu. Potrebno je [napraviti sopstvenu kopiju repozitorijuma](https://help.github.com/articles/working-with-forks/) i poslati zahtev na:
- https://github.com/qgis/QGIS za QGIS Desktop ili QGIS Server
- https://github.com/qgis/QGIS-Website za sajt https://qgis.org
- https://github.com/qgis/QGIS-Documentation za dokumentaciju https://docs.qgis.org

Smernice za lako uključivanje zakrpa i zahteva u QGIS projekte nalaze se u [Slanju zahteva za izmenu](https://docs.qgis.org/testing/en/docs/developers_guide/git.html#submitting-pull-requests). Šire informacije su u poglavlju [Razvojni proces](https://docs.qgis.org/testing/en/docs/developers_guide/git.html).

{{<content-end >}}
