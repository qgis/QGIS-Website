---
draft: false
sidebar: true
subtitle: ''
title: Felrapportering
type: page

---
{{<content-start >}}
# Fel, funktioner och ärenden
QGIS är ett till stor del volontärdrivet projekt som bygger på arbetet från engagerade utvecklare, dokumentationsskribenter, översättare och supportmedarbetare. Trots teamets ansträngningar att ge ut QGIS utan fel kan några finnas kvar. Rapportera gärna om du hittar ett fel eller vill ha nya funktioner!
## Var rapporterar jag?
Varje del av QGIS-projektet har en särskild plats där ärenden (funktionsönskemål eller fel) kan rapporteras, hanteras och diskuteras. Tabellen visar vilket arkiv du ska rapportera till beroende på var du upptäckte problemet:
| Plats där du hittade felet eller önskar en funktion | Plats för att rapportera ärendet |
| --- | --- |
| Program (QGIS Desktop, QGIS Server) | https://github.com/qgis/QGIS/issues |
| QGIS webbplats (https://qgis.org) | https://github.com/qgis/QGIS-Website/issues |
| QGIS dokumentation (https://docs.qgis.org) | https://github.com/qgis/QGIS-Documentation/issues |
| C++ API (https://qgis.org/api) | https://github.com/qgis/QGIS/issues |
| PyQGIS API (https://qgis.org/pyqgis) | https://github.com/qgis/QGIS/issues (för innehåll) och https://github.com/qgis/pyqgis/issues (för formatering) |
| QGIS webbplats för insticksmoduler (https://plugins.qgis.org) | https://github.com/qgis/QGIS-Plugins-Website/issues |
| QGIS Hub-webbplats (https://hub.qgis.org) | https://github.com/qgis/QGIS-Hub-Website/issues |
| QGIS Planet-webbplats (https://planet.qgis.org) | https://github.com/qgis/QGIS-Planet-Website/issues |
| QGIS Changelog-webbplats (https://changelog.qgis.org) | https://github.com/kartoza/prj.app/issues |
| QGIS Feed-webbplats (https://feed.qgis.org) | https://github.com/qgis/qgis-feed/issues |
| Externa insticksmoduler | Författarens arkiv som anges i beskrivningen av insticksmodulen |

För hjälp och frågor, kontakta oss via [e-postlistorna]({{< ref "community/organisation/mailinglists" >}}).
## Rapportera ärenden för QGIS-program
Ärenden för QGIS-programmen (QGIS Desktop och QGIS Server) finns på [GitHub](https://github.com/qgis/QGIS/issues). För att skicka in eller kommentera en rapport måste du registrera dig och logga in.
### Innan du rapporterar ett ärende
Kontrollera innan du rapporterar ett ärende att du använder någon av de versioner som stöds, {{< param "ltrrelease" >}} eller {{< param "release" >}}, eller utvecklingsversionen {{< param "devversion" >}} (se även [utgivningsschemat]({{< ref "resources/roadmap#release-schedule" >}})). Gå igenom öppna ärenden så att du inte skapar en dubblett. Har du ytterligare information om ett ärende kan du lägga till den i det befintliga ärendet. Insticksmoduler från tredje part kan också orsaka problem. Om du har installerat några bör du även kontrollera att

När du är inloggad finns knappen `New Issue`. Välj den och följ instruktionerna.

Kontrollera rapportens formatering genom att klicka på ”Preview” innan du skickar den. Undvik att redigera befintliga rapporter annat än för att rätta skrivfel. Lägg i övriga fall till kommentarer.
#### Skapa en anropsstack
Om programmet kraschar kan det vara bra att bifoga en anropsstack, eftersom felet kanske inte går att återskapa på en annan dator.

På Linux försöker QGIS automatiskt använda `gdb` för att ansluta till processen som kraschar och skapa en anropsstack. Vissa distributioner tillåter dock inte att felsökare ansluter till körande processer. Då ger `gdb` bara ett föga användbart meddelande som:

QGIS died on signal 11Could not attach to process. If your uid matches the uid of the target process, check the setting of /proc/sys/kernel/yama/ptrace_scope, or try again as the root user. For more details, see /etc/sysctl.d/10-ptrace.conf ptrace: Operation not permitted. No thread selected No stack. gdb returned 0 Aborted (core dumped)

I så fall bör du återaktivera alternativet genom att sätta `kernel.yama.ptrace_scope` till 0 i `/etc/sysctl.d/10-ptrace.conf` (eller `/etc/sysctl.conf` eller någon annan fil i `/etc/sysctl.d/`) och köra `sysctl -p` som root. När du sedan återskapar kraschen skrivs en anropsstack ut i stället.

Om du inte kan återskapa kraschen bör det ändå finnas en minnesdump i den aktuella katalogen som kan analyseras när processen har avslutats. Den heter `core`, men filnamnet kan på vissa system innehålla en punkt följd av processens id.

På vissa distributioner är även skapandet av minnesdumpar inaktiverat. Om du bara får `Aborted` i stället för `Aborted (core dumped)` vid kraschen behöver du köra `ulimit -c unlimited` innan du startar QGIS. Du kan också lägga in det i `.profile` så att det alltid är aktiverat när du loggar in.

För att skapa en anropsstack från minnesdumpen startar du `gdb /path/to/the/qgis/binary core`. Den körbara filen är vanligen `/usr/bin/qgis` eller `/usr/bin/qgis.bin` på Debian med GRASS-insticksmodulen installerad. I `gdb` kör du `bt` för att få fram anropsstacken.
#### Loggutdata i Windows
Det nattliga bygget i [OSGeo4W](https://trac.osgeo.org/osgeo4w) (paketet qgis-dev) byggs med felsökningsutdata som du kan visa med [DebugView](https://docs.microsoft.com/en-us/sysinternals/downloads/debugview). Om problemet är svårt att återskapa kan utdata ge en ledtråd till var QGIS kraschar.
## Rapportera problem på QGIS webbplats eller i dokumentationen
QGIS-projektet har en aktiv [webbplats](https://qgis.org) och omfattande [dokumentation](https://qgis.org/en/docs/index.html). Trots våra ansträngningar får du gärna rapportera om du hittar inaktuell information, felaktiga eller otydliga påståenden eller om värdefull information saknas.

Huvudkällorna till dessa dokument finns och hanteras i GitHub-arkiv. För att rapportera fel eller skicka ändringsförslag behöver du därför ett GitHub-konto och vara inloggad.

Börja med att [skapa ett GitHub-konto](https://github.com/join).

Välj sedan lämpligt arkiv:
- https://github.com/qgis/QGIS-Documentation/issues för QGIS-dokumentationen
- https://github.com/qgis/QGIS-Website/issues för webbplatsen

Kontrollera om ärendet du vill rapportera redan har registrerats.

Klicka på **New Issue** och skriv en titel och en tydlig beskrivning av ärendet.

När du är klar klickar du på **Submit new issue**.

Obs!

Längst ned på varje sida på webbplatsen finns länken `Fix me` som hjälper dig att förbättra sidan direkt och skicka en pullbegäran.

Alternativet finns också längst ned på dokumentationssidorna.
## Rapportera problem med insticksmoduler
De flesta insticksmoduler för QGIS publiceras i det officiella [arkivet för QGIS-insticksmoduler](https://plugins.qgis.org/plugins/). Fel och funktionsönskemål för dem **måste** registreras i respektive moduls ärendehanterare:
- I metadata för varje insticksmodul i QGIS-arkivet finns en länk till dess ärendehanterare. Annars kan du läsa modulens dokumentation för att hitta rätt ärendehanterare eller en utvecklare att kontakta.
  
  Om information saknas, rapportera till [utvecklarnas e-postlista](https://lists.osgeo.org/mailman/listinfo/qgis-developer).
- För andra insticksmoduler kan vi inte säkerställa att sådan information anges.

## Skicka en korrigering till QGIS-projekten
Utöver att rapportera ärenden kan du hjälpa till att rätta dem. Rättningar görs via pullbegäranden på GitHub. Du behöver [skapa en förgrening av arkivet](https://help.github.com/articles/working-with-forks/) som du vill bidra till och skicka pullbegäranden till:
- https://github.com/qgis/QGIS för programmen QGIS Desktop eller QGIS Server
- https://github.com/qgis/QGIS-Website för webbplatsen på https://qgis.org
- https://github.com/qgis/QGIS-Documentation för dokumentationen på https://docs.qgis.org

Du hittar riktlinjer som hjälper dig att få in korrigeringar och pullbegäranden i QGIS-projekten under [Skicka pullbegäranden](https://docs.qgis.org/testing/en/docs/developers_guide/git.html#submitting-pull-requests). Läs gärna också kapitlet om [utvecklingsprocessen](https://docs.qgis.org/testing/en/docs/developers_guide/git.html).

{{<content-end >}}
