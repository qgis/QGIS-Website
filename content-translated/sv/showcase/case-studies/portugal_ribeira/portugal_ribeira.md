---
draft: 'true'

---
# QGIS och GRASS för modellering av ekologiska korridorer för vargar i norra Portugal
Den iberiska vargen är en underart av gråvargen som bara finns i norra Portugal och Spanien, med små isolerade grupper söder om floden Douro. Under förra århundradet minskade stammen kraftigt. Arten betraktas som sårbar i Spanien och hotad i Portugal. I dag finns bara omkring 300 vargar i Portugal till följd av förföljelse samt förstörelse och fragmentering av livsmiljöerna.

![Undersökningsområde i Portugal](./images/portugal_ribeira1.png){.align-right}

Ribeira de Pena är en kommun i distriktet Vila Real i norra Portugal. Det är en landsbygdskommun med jordbruk, betesdjur, skogar, berg, dalar och varierad fauna. Den låga befolkningstätheten ger vargarna skydd och föda. Kommunen ligger mellan det karga, bergiga Trás-os-Montes och det grönskande Minho och kan fungera som ekologisk korridor mellan områden med fler vargar i norr och färre i söder.

Jag började använda GIS under biologutbildningen och oftare under mitt examensarbete på masternivå. Då använde jag främst proprietär programvara. När jag avslutat masterexamen förlorade jag tillgången till den.

Under tiden upptäckte jag Linux. Därefter kontaktades jag av forskare som behövde hjälp att modellera ekologiska korridorer för vargar i Ribeira de Pena, eftersom de aldrig arbetat med GIS. Eftersom jag redan använde Linux i stället för Windows behövde jag först välja program. Jag hörde talas om QGIS och provade det, trots att det verkade enkelt och ofullständigt jämfört med vad jag kände till. Jag insåg snart mitt misstag och blev mycket entusiastisk över QGIS analysmöjligheter, särskilt genom integreringen med GRASS.

Vi använde QGIS tillsammans med GRASS-insticksmodulen för att modellera de ekologiska korridorerna. Vi kombinerade geografisk information med uppgifter om artens förekomst. Här är några av funktionerna i QGIS och GRASS som vi använde:
- Insticksmodulen Interpolering i QGIS för att skapa en digital höjdmodell
- r.watershed i GRASS för att skapa vattendrag från en höjdmodell
- r.grow.distance i GRASS skapar ett rasterlager med avstånd till objekt i indatalagret
- r.reclass i GRASS för att omklassificera kartlager
- r.slope.aspect.slope i GRASS för att beräkna lutningen från höjdmodellen
- r.mapcalculator i GRASS för enkel kartalgebra
- r.cost.coord i GRASS skapar en rasterkarta över den sammanlagda kostnaden för förflyttning mellan olika geografiska lägen i ett indataraster där cellvärdena anger kostnaden
- r.drain i GRASS: Spårar ett flöde genom en höjdmodell på en rasterkarta, den som användes för att skapa korridorerna

Arbetet gav en karta över möjliga ekologiska korridorer för varg i kommunen Ribeira de Pena. Kommunens tekniker bör beakta dessa områden när de planerar bevarandeåtgärder. Korridorerna är mycket viktiga eftersom de kan förbinda de utsatta vargflockarna i Vila Real i söder med flockarna i norr, som har kontakt med de stabilare stammarna i Peneda-Gerês och Spanien. Särskilt viktiga är korridorer som korsar samhällen och vägar. Dessa områden måste betraktas som kritiska för vargens bevarande och åtgärder vidtas för att minska människans påverkan.

![Ekologiska korridorer och kritiska bevarandeområden för vargar i norra Portugal.](./images/portugal_ribeira2.png){.align-right width="100.0%"}
## Slutsats
Både QGIS och GRASS-insticksmodulen är intuitiva och har användarvänliga gränssnitt med alla viktiga funktioner för de flesta analyser. Såvitt jag kunde se fungerade QGIS och GRASS lika bra som de proprietära program jag kände bäst från studietiden. De fria programmen med öppen källkod kan dessutom användas på alla datorer utan licenser, uppdateras ständigt och ger möjlighet att bidra till förbättringar eller tipsa utvecklarna om viktiga funktioner.

Bytet till Linux och sedan till QGIS och GRASS var ett av mina bästa beslut. Även om vissa funktioner kan saknas går det att lösa tillsammans med utvecklarna framöver. Jag ångrar mig inte och rekommenderar alla att använda programmen.
## Författare
![Monica Almeida](./images/portugal_ribeiraaut.png){.align-left height="200px"}

Artikeln skrevs i juli 2012 av Monica Almeida. Hon är naturvårdsbiolog vid en ideell organisation som arbetar för att bevara vargar i Portugal.
