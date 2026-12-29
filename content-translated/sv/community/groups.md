---
HasBanner: false
Reviewed: 1 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
title: Användargrupper
type: page

---
{{<content-start >}}
# Användargrupper
Lokala användargrupper samlar QGIS-användare i deras eget land och på deras eget språk. De ordnar möten, delar kunskap och bidrar till att utveckla QGIS. Här beskrivs hur en grupp fungerar och hur man startar en.

{{<rich-box-start layoutClass="has-right rounded" >}}

{{<rich-content-start themeClass="coloring-1" >}}
## Hitta en grupp nära dig
Sök efter grupper efter namn, land eller världsdel. Växla mellan kort och en tabell som går att sortera.

{{<button class="is-success" link="/community/groups/list/" text="Bläddra i listan" >}}

{{<rich-content-end >}}

{{<rich-right-start >}}

{{<user-groups-stats "groups" "/community/groups/list/" >}}

{{<rich-right-end >}}

{{<rich-box-end >}}

{{<rich-box-start layoutClass="has-right rounded" >}}

{{<rich-content-start themeClass="coloring-1" >}}
## Se grupperna på en karta
Varje markerat land har en lokal grupp. Välj en logotyp för att läsa om gruppen.

{{<button class="is-success" link="/community/groups/map/" text="Öppna kartan" >}}

{{<rich-content-end >}}

{{<rich-right-start >}}

{{<user-groups-stats "countries" "/community/groups/map/" >}}

{{<rich-right-end >}}

{{<rich-box-end >}}
## En användargrupps mål
* Anordna användarmöten
* Samordna utvecklingen med särskild tonvikt på regionala och nationella standarder och krav
* Sprida information om QGIS genom möten, artiklar i GIS-tidskrifter, sociala medier, GIS-diskussionsforum med mera
* Samla fallstudier om lokal användning av QGIS
* Sponsring. Lokala användargrupper uppmuntras att ta ut rimliga årsavgifter utifrån förhållandena i landet. Pengarna kan användas för att utveckla relevanta funktioner, rätta fel eller ge ett bidrag till det internationella QGIS-projektet.
* Bildande av intressegrupper, till exempel för mätning, stadsplanering eller server- och webbklienter.
* Start och samordning av programmoduler, till exempel för mätning, stadsplanering eller server- och webbklienter.
* Välja en företrädare som ska vara [röstberättigad QGIS-medlem]({{< ref "/community/organisation#voting-members" >}})

## Allmänna antaganden och rekommendationer
* Lokala användargrupper bör vara neutrala gentemot leverantörer och företag
* Skapa demokratiska former för den lokala styrkommitténs arbete, omröstningar och viktiga beslut.
* Var öppna med verksamheten, särskilt med medlemsavgifterna och hur pengarna används.
* Informera det internationella projektet om den lokala verksamheten då och då.

## Organisation
Beroende på land kan en mindre juridisk person bildas, till exempel en förening eller en ideell organisation. Beroende på lokal lagstiftning kan det innebära att ni måste hålla föreningsstämma minst en gång om året, publicera en årsberättelse och göra den ekonomiska rapporten tillgänglig för medlemmarna. Ofta behöver ni också ta fram stadgar.

Stadgar för den schweiziska QGIS-användargruppen som exempel:
* Tyska (original): [https://www.qgis.ch/assets/pdf/StatutenderQGISAnwendergruppeSchweiz.pdf](https://www.qgis.ch/assets/pdf/StatutenderQGISAnwendergruppeSchweiz.pdf)
* Franska (översättning): [https://www.qgis.ch/assets/pdf/StatutsdugroupedutilisateursQGISSuisse.pdf](https://www.qgis.ch/assets/pdf/StatutsdugroupedutilisateursQGISSuisse.pdf)

Blanketter för medlemsansökan:
* Tyska: [https://www.qgis.ch/assets/pdf/QGIS%20Usergruppe%20Beitrittserklaerung.pdf](https://www.qgis.ch/assets/pdf/QGIS%20Usergruppe%20Beitrittserklaerung.pdf)
* Franska: [https://www.qgis.ch/assets/pdf/QGIS%20groupe%20d%20utilisateurs%20Suisse%20declaration%20d%20adhesion.pdf](https://www.qgis.ch/assets/pdf/QGIS%20groupe%20d%20utilisateurs%20Suisse%20declaration%20d%20adhesion.pdf)

Ni kan använda dessa stadgar och medlemsansökningar som förebild och anpassa dem efter de lokala förhållandena.
## Lokal landsdomän qgis.xx
Användargrupper kan registrera sina lokala landsdomäner, till exempel qgis.ch eller qgis.uk. Om domänen redan innehas av en annan organisation, ett företag eller en privatperson, förhandla om att överföra ägandet till den lokala QGIS-användargruppen. Det internationella QGIS-projektet har registrerat [QGIS som varumärke](../organisation/guidelines), vilket kan underlätta förhandlingarna.
## Webbplats
På den lokala användargruppens webbplats bör ni publicera information och material om gruppens verksamhet och organisation, till exempel användarmöten, fallstudier, delat material och diskussionsforum. Offentligt material bör vara tillgängligt utan inloggning. Kräv till exempel inte att intresserade ska vara med i ett socialt nätverk som Facebook eller Google+. Användning

Lycka till med att organisera den lokala användargruppen! Informera det internationella QGIS-teamet genom att registrera gruppen på QGIS-gemenskapens lista och berätta hur arbetet fortskrider. Tveka inte att ställa frågor om hur ni startar och driver gruppen.
## Startpaket
### Värdtjänst för underdomän på QGIS.org
Användargrupper uppmuntras att använda QGIS.org:s officiella grafiska profil och lägga webbplatsen på en underdomän till QGIS.org, till exempel `sweden.qgis.org`. Ni kan använda mallarkivet på [https://github.com/qgis/QGIS-User-Group-Website](https://github.com/qgis/QGIS-User-Group-Website). Då får webbplatsen samma utformning som QGIS huvudsida. Läs noga och följ installationsanvisningarna i arkivet.
### Åtkomst för att skicka in nyheter till QGIS News Feed
Lokala användargrupper kan begära åtkomst till [QGIS nyhetsflöde](https://feed.qgis.org) för att skicka in nyheter, till exempel om evenemang, gräsrotsfinansiering, träffar eller tillkännagivanden. De visas i QGIS nyhetsavsnitt när moderatorerna har godkänt dem. Det är ett bra sätt att dela gruppens aktiviteter med den globala QGIS-gemenskapen.
### Mall för lokal landsdomän qgis.xx
Om ni inte vill använda QGIS.org:s underdomäner kan ni utforma webbplatsen med mallen på [https://github.com/qgis/qgis-template.github.io](https://github.com/qgis/qgis-template.github.io) eller skapa en egen från grunden.

{{<content-end >}}
