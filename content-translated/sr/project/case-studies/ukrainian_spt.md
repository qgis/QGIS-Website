---
HasBanner: false
archived: true
date: 2022-12-31
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/ukraine_spt1.png
title: Ukrajinska otvorena inicijativa za izradu alatki za prostorno planiranje u
  QGIS okruženju
type: case-study

---
{{<content-start >}}
# Ukrajinska otvorena inicijativa za izradu alatki za prostorno planiranje u QGIS okruženju
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>31. decembar 2022.</span>
</p>

## Uvod
Osnovana 2018, Julie's Data je ukrajinska konsultantska agencija koja razvija rešenja otvorenog koda za široku javnu upotrebu. Uglavnom se bavimo strateškom procenom uticaja na životnu sredinu pomoću GIS-a, urbanističkim planiranjem, izradom i održavanjem QGIS kurseva i vođenjem projekta saradničkog rada opisanog u nastavku.

Radeći sa lokalnim zajednicama tokom prethodnih nekoliko godina, Julie's Data je osmislila pristup rešavanju određenog skupa problema javne uprave nastalih zbog nedostatka savremenih alatki za upravljanje prostornim podacima. Jedan od tih problema je nedostatak kvalitetnih, dostupnih i zakonski pribavljenih lokalnih katastarskih prostornih podataka, koji zajednicama omogućavaju da se pojave na svetskoj investicionoj karti i podstaknu zdravu konkurenciju predloga za održivi razvoj.

U februaru 2022, dva dana pre ruske agresije punog obima, ukrajinska vlada usvojila je uredbu koja definiše obaveznu strukturu baza podataka prostornog planiranja — osnovnog izvora za popunjavanje i vođenje katastarskih sistema.

Sledeći načela otvorenog koda, Julie's Data (<https://juliesdata.com/>) je početkom juna pokrenula inicijativu saradničkog rada radi primene navedene strukture pomoću alatki otvorenog koda i pozvala sve da se pridruže razvoju GIS alatki za prostorno planiranje u QGIS-u.
## Od ideje do alatki za prostorno planiranje
Inicijativa je naišla na snažan odziv zajednice: stiglo je više od 100 prijava zainteresovanih iz različitih oblasti Ukrajine, uključujući Hersonsku, Zaporošku, Harkovsku, Černigovsku, Kijevsku, Lavovsku, Ivano-Frankivsku, Poltavsku i Viničku oblast.

Tako je formirana grupa od 62 učesnika različitih struka: arhitekata, geodeta, stručnjaka za premer, kartografa, GIS stručnjaka, ekologa, naučnika, predstavnika lokalnih vlasti i drugih. Učesnici su postavili cilj da izrade kvalitetne alatke za prostorno planiranje (skraćeno SPT), zasnovane na odobrenoj strukturi prostorne baze podataka, kako bi ih svi zainteresovani mogli slobodno koristiti, bez nepotrebnih operativnih troškova, za svoje zadatke u profesionalnom urbanističkom planiranju, nauci, obrazovanju ili javnim delatnostima. Zato je odlučeno da se buduće SPT distribuiraju pod uslovima licence CC BY-SA.

Za realizaciju SPT-a izabran je QGIS, jer ispunjava dva osnovna zahteva učesnika: da svakom omogući nesmetano uključivanje u rad i da svima omogući korišćenje razvijenih alatki bez nepotrebnih prepreka i troškova. Većina učesnika se prvi put upoznala sa QGIS-om tokom projekta i počela da ga koristi u svom stručnom radu.

Rad inicijativne grupe koordinisali su organizatori, uz redovne sastanke na kojima su razmatrani zadaci, predlozi, pitanja i problemi nastali tokom rada. Veći deo komunikacije odvijao se u grupnom ćaskanju, gde su učesnici konstruktivno raspravljali u potrazi za tačnim rešenjima.

Radna grupa je uspešno realizovala bazu podataka u formatima PostgreSQL i GeoPackage i izradila obrasce za klase (slojeve), uključujući pravila integriteta podataka propisana zahtevima za prostornu bazu, koja su podešena u QGIS-u. Biblioteka simbola sa simbolikom zasnovanom na pravilima za svaku klasu (sloj) podešena je u projektnoj datoteci .qgs. Podešavanja stilova svih slojeva proverena su i sačuvana u prostornoj bazi podataka SPT-a.

<figure>
<img src="../images/ukraine_spt1.png" class="align-left" alt="ukraine_spt1.png" />
<figcaption><em>Primer biblioteke simbola</em></figcaption>
</figure>

Dotadašnji rezultati inicijativne grupe predstavljeni su 19. oktobra 2022. na otvorenom vebinaru „Slobodne alatke za izradu urbanističke dokumentacije. Predstavljanje prve faze”, koji je okupio široku publiku stručnjaka i predstavnika zajednica iz cele Ukrajine.

Tokom vebinara članovi projekta podelili su iskustva iz učešća u projektu, ali i sopstvena iskustva sa QGIS-om i prve rezultate izrade urbanističke dokumentacije pomoću razvijenih alatki.

<figure>
<img src="../images/ukraine_spt2.png" class="align-left" alt="ukraine_spt2.png" />
<figcaption><em>Primer urbanističkog plana izrađenog pomoću SPT-a</em></figcaption>
</figure>

Svesni smo da je za široku primenu GIS-a u upravljanju Ukrajini potrebna snažna zajednica otvorenog koda. Zato smo, pored drugih učesnika, pozvali Anitu Grazer, koja je iznela svoja razmišljanja o upotrebi rešenja otvorenog koda u austrijskim lokalnim upravama i njihovoj ulozi u stvaranju održivog društva otpornog na izazove.

Stavovi izneti na vebinaru naišli su na odjek među slušaocima, o čemu svedoči više od 600 zahteva za dobijanje SPT-a od arhitekata, stručnjaka za upravljanje zemljištem, predstavnika lokalnih vlasti, univerzitetskih nastavnika i naučnika. Svako može dobiti aktuelni SPT popunjavanjem veb obrasca ovde: <https://juliesdata.com/form/zapit-na-otrimannya-bgd-mistobud>. Video-snimak vebinara dostupan je na YouTube-u (<https://youtu.be/ZRX1nI5Tkv0/>).
## Zaključci
Naša inicijativa se nastavlja i pozivamo sve zainteresovane da nam se pridruže. Najvažnija pitanja za narednu fazu su relacije između klasa prostorne baze, alatke za proveru topoloških pravila propisanih zakonom i razvoj minimalnog skupa funkcija SPT-a za efikasan rad sa prostornom dokumentacijom lokalnih zajednica.

U ovim vremenima korenitih promena vidimo krhkost društava zasnovanih na centralizovanoj infrastrukturi podataka, u kojima postojanje zajednica zavisi od volje vlasnika infrastrukture.

Verujemo da će naš SPT postati jedna od praktičnih alatki koje pružaju slobodu istraživanja, izrade prostornih podataka i učešća u političkom odlučivanju.
## Autori
Yuliia Maksymova, kandidat tehničkih nauka, asistent na Katedri za geoinformatiku i fotogrametriju KNUBA, suosnivač i GIS stručnjak u agenciji Julie's Data, Facebook stranica <https://www.facebook.com/profile.php?id=100006853998055>. E-pošta: <office@juliesdata.com>

Oleksii Boiko, GIS stručnjak, suosnivač agencije Julie's Data, e-pošta: <contact@juliesdata.com>.

{{<content-end >}}
