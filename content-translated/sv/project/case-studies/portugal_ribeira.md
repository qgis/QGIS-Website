---
HasBanner: false
archived: true
date: 2012-07-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/portugal_ribeira1.png
title: QGIS och GRASS för modellering av ekologiska korridorer för vargar i norra
  Portugal
type: case-study

---
{{<content-start >}}
# QGIS och GRASS för modellering av ekologiska korridorer för vargar i norra Portugal
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 juli 2012</span>
</p>

Den iberiska vargen är en underart av vargen som bara finns i norra Portugal och Spanien, med små isolerade grupper söder om floden Douro. Under förra århundradet minskade stammen kraftigt. Arten betraktas som sårbar i Spanien och hotad i Portugal. I dag finns bara omkring 300 vargar i Portugal till följd av förföljelse samt förstörelse och fragmentering av livsmiljöerna.

<figure>
<img src="../images/portugal_ribeira1.png" class="align-right" alt="portugal_ribeira1.png" />
<figcaption>Studieområdet i Portugal</figcaption>
</figure>


Ribeira de Pena är en kommun i distriktet Vila Real i norra Portugal. Det är en landsbygdskommun med jordbruk, betesdjur, skogar, berg, dalar och varierad fauna. Den låga befolkningstätheten och landskapet ger vargarna skydd och föda. Kommunen ligger i övergångszonen mellan det karga och bergiga Trás-os-Montes och det grönskande Minho. Den kan fungera som en ekologisk korridor mellan områden med fler vargar i norr och färre i söder.

Jag började använda GIS-program under min biologiutbildning och använde dem oftare under mitt masterarbete. Då använde jag främst proprietära program. När jag avslutat masterutbildningen förlorade jag tillgången till dem.

Under tiden hade jag börjat använda Linux. Jag blev sedan kontaktad av forskare som behövde hjälp att modellera ekologiska korridorer för vargar i Ribeira de Pena med GIS, eftersom de aldrig hade arbetat med sådana program. Jag använde redan Linux i stället för Windows och behövde först välja program. Jag hörde talas om QGIS och bestämde mig för att prova, trots att det först verkade enkelt och ofullständigt jämfört med vad jag kände till. Jag insåg snart hur fel jag hade och blev entusiastisk över QGIS analysmöjligheter, särskilt integrationen med GRASS.

För att modellera de ekologiska korridorerna använde vi QGIS tillsammans med GRASS-insticksmodulen. Vi kombinerade geografisk information med uppgifter om artens förekomst. Här är några av funktionerna i QGIS och GRASS som vi använde:
- Insticksmodulen Interpolation i QGIS: skapar en digital höjdmodell
- r.watershed i GRASS: skapar vattendrag från en höjdmodell
- r.grow.distance i GRASS: skapar ett rasterlager med avstånd till objekten i indatalagret
- r.reclass i GRASS: omklassificerar kartlager
- r.slope.aspect.slope i GRASS: beräknar lutningen från höjdmodellen
- r.mapcalculator i GRASS: utför enkel kartalgebra
- r.cost.coord i GRASS för att skapa ett raster över den sammanlagda kostnaden för att förflytta sig mellan geografiska platser i ett inraster vars cellvärden anger kostnaden.
- r.drain i GRASS: följer ett flöde genom en höjdmodell på ett raster, det som används för att skapa korridorerna

Arbetet gav en karta över möjliga ekologiska korridorer för varg i kommunen Ribeira de Pena. Kommunens handläggare bör ta hänsyn till dessa områden när de planerar bevarandeåtgärder. Korridorerna är mycket viktiga eftersom de kan förena de sårbara vargflockarna i Vila Real i söder med flockarna längre norrut, som hänger samman med de betydligt stabilare bestånden i Peneda-Gerês och Spanien. Särskilt viktiga är korridorer som korsar bebyggelse, små byar, städer och vägar. Dessa områden måste betraktas som kritiska för vargens bevarande och lämpliga åtgärder vidtas.

<figure>
<img src="../images/portugal_ribeira2.png" class="align-right" style="width:100.0%" alt="portugal_ribeira2.png" />
<figcaption>Ekologiska korridorer och kritiska bevarandeområden för varg i norra Portugal.</figcaption>
</figure>


## Slutsats
Både QGIS och GRASS-insticksmodulen är intuitiva och har användarvänliga gränssnitt med alla viktiga funktioner för de flesta analyser. Såvitt jag kunde se fungerade QGIS och GRASS lika bra som de proprietära program jag kände bäst från studietiden. De fria programmen med öppen källkod kan dessutom användas på alla datorer utan licenser, uppdateras ständigt och ger möjlighet att bidra till förbättringar eller tipsa utvecklarna om viktiga funktioner.

Bytet till Linux och sedan till QGIS och GRASS var ett av mina bästa beslut. Även om vissa funktioner kan saknas går det att lösa tillsammans med utvecklarna framöver. Jag ångrar mig inte och rekommenderar alla att använda programmen.
## Skapare
<figure>
<img src="../images/portugal_ribeiraaut.png" class="align-left" height="200" alt="portugal_ribeiraaut.png" />
<figcaption>Monica Almeida</figcaption>
</figure>

Artikeln skrevs i juli 2012 av Monica Almeida. Hon är naturvårdsbiolog och arbetar i en icke-statlig organisation med att bevara vargen i Portugal.

{{<content-end >}}
