---
HasBanner: false
draft: false
sidebar: true
title: Färdplan
type: page

---
{{<content-start >}}
# Färdplan
{{<rich-box-start id="binary-availability" >}}

{{<rich-content-start themeClass="coloring-2" >}}
#### Om datumen och tillgången till binärpaket
Datumen nedan gäller utgivning av **källkod**. Binära installationsprogram byggs av plattformsansvariga och kommer normalt några dagar senare.

Tillgängliga binärpaket just nu är **LTR {{< param "ltrrelease" >}}** och **senaste {{< param "release" >}}**. Se [nedladdningssidan]({{< ref "download" >}}).

{{<rich-content-end >}}

{{<rich-box-end >}}

{{<roadmap >}}

{{<button class="is-primary1 is-rounded" link="https://qgis.org/schedule.ics" text="Prenumerera på färdplanen i iCalendar-format" >}}

Utgåvor och utveckling av QGIS följer ett tidsbaserat schema (färdplan).
- Jämna versionsnummer (2.18, 3.2 osv.) betecknar utgåvor.
- Udda versionsnummer (2.99, 3.1 osv.) betecknar utvecklingsversioner.

En ny utgåva kommer var fjärde månad. Under de första tre månaderna utvecklas nya funktioner. Den sista månaden före utgivningen fryses funktionerna och tiden används för testning, felrättning, översättning och utgivningsförberedelser. Vid utgivningen skapas en gren med ett jämnt versionsnummer och huvudgrenen går vidare till nästa udda version. Efter utgivningen efterlyses paket för distribution.

Var tredje utgåva (med början vid 2.8) är en långtidsversion (LTR) som underhålls tills nästa långtidsversion kommer.
## Utvecklingsfas
Under utvecklingsfasen arbetar utvecklarna med nya funktioner för nästa utgåva. Tidiga användare kan använda de nattliga byggen som finns för alla större plattformar för att följa utvecklingen, göra preliminära tester och bidra med felrapporter och synpunkter.
## Funktionsfrysning
Under funktionsfrysningen får inga nya funktioner läggas till och arbetet övergår från att förbättra QGIS till att stabilisera det. De nattliga byggen blir då i praktiken [förhandsversioner](#qgis-prereleases).

**Användare** bör börja testa dessa förhandsversioner grundligt i sin miljö för att upptäcka problem som de inte vill ha i den kommande utgåvan. Alla sådana problem bör rapporteras (se [Fel, funktioner och ärenden]({{< ref "resources/support/bug-reporting" >}})). Allt som förblir oupptäckt följer med till nästa utgåva. Endast vid allvarliga problem görs bakåtporteringar till en aktuell utgåva. Därför är det mycket viktigt att testa förhandsversionerna och rapportera problem.

Under funktionsfrysningen bevakar **utvecklarna** felhanteraren, börjar rätta rapporterade problem och uppdaterar den **visuella ändringsloggen** med funktionerna de lagt till.

När funktionsfrysningen börjar uppdateras översättningsfilerna så att **översättarna** kan börja arbeta. Detta kan ske stegvis eftersom felrättningar fortfarande kan ändra översättningssträngar trots att funktionerna är frysta.

Två veckor före utgivningen inleds en strikt frysning. Därefter tillåts bara rättningar av allvarliga problem och regressioner som införts efter funktionsfrysningen.

Utgåveansvarig meddelar detta vid funktionsfrysningen.
## Utgåva
På datumen för huvud- och mindre utgåvor skapas utgåvegrenen, utgåvan taggas och tar-arkiv förbereds. För punktutgåvor skapas bara taggar och tar-arkiv.

Paketbyggarna får besked om att paketeringen kan börja.

När några paket finns tillgängliga kan utgåvan tillkännages och webbplatsen uppdateras.
## Utgivningsschema
Schemat är anpassat för ungefär samma datum varje år, med utgåvor var fjärde månad och LTR-versioner som förs in i LTR-förrådet i slutet av februari.

Efter 2.12 är utvecklingsfasen alltid 12 veckor och frysningsfasen minst 5 veckor. Återstående tid används för att förlänga frysningsfasen för LTR-utgåvor.

Punktutgåvor kommer varje månad på den senaste utgåvegrenen om det finns bakåtporteringar. Från och med 3.28 görs punktutgåvor bara i samband med nya senaste utgåvor.

Under de första fyra månaderna efter utgivningen är en ny LTR också aktuell LR. Under denna fas ersätter den nya LTR-versionen inte föregående LTR i LTR-förråden. Det sker så snart en ny LR ges ut.

Schemat finns också som [iCalendar](https://qgis.org/schedule.ics).
### Schema
{{< csv-table file="csv/schedule.csv" />}}
### Händelseförklaring
| Förkortning | Beskrivning |
| --- | --- |
| LTR | Långtidsversion, början på en ny utvecklingsfas |
| LR | Ordinarie utgåva, början på en ny utvecklingsfas |
| FF | Funktionsfrysning, slutet på utvecklingsfasen |
| PR | Punktutgåva av den senaste utgåvan och LTR-grenen |
| EPR | Extra punktutgåva |
| <span class="rm-current"> aktuell </span> | <span class="rm-current"> utgåvor som stöds nu: {{< param "ltrrelease" >}} och {{< param "release" >}} </span> |
| <span class="rm-next"> nästa </span> | <span class="rm-next"> nästa utgåvor </span> |

## Plats för förhandsversioner/nattliga byggen{#qgis-prereleases }
| Plattform | Plats |
| --- | --- |
| Windows | [OSGeo4W]({{< ref "resources/installation-guide#online-osgeo4w-installer" >}}) |
| Linux | [Debian/Ubuntu]({{< ref "resources/installation-guide#repositories" >}}) |

{{<content-end >}}
