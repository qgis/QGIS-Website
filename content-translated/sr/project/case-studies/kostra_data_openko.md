---
HasBanner: false
archived: false
date: 2026-03-23
draft: false
featured: true
section: project
sidebar: true
thumbnail: images/thumbnail_openko.webp
title: Besplatni podaci KOSTRA na openko.de
type: case-study

---
{{<content-start >}}
# Besplatni podaci KOSTRA na openko.de
Članak predstavlja projekat [openko.de](https://www.openko.de/), koji **besplatno pruža strukturirane i jednostavne podatke KOSTRA**. Sadržaj platforme uglavnom je izrađen u QGIS-u.
## O podacima KOSTRA
KOSTRA (poznata i kao KOSTRA-DWD) je katalog jakih padavina Nemačke meteorološke službe („Deutscher Wetterdienst”, DWD). Skraćenica označava *koordinisanu regionalizaciju i analizu jakih padavina* („Koordinierte Starkniederschlagsregionalisierung und -auswertung”).

Katalog sadrži rasterske podatke o visini i intenzitetu padavina prema trajanju i povratnom periodu. Obuhvata celu teritoriju Nemačke.

Decenijama je DWD podatke KOSTRA pružao samo uz naknadu. Nakon izmene zakona o DWD-u 2017, skupovi podataka postali su slobodno dostupni.

Iako su podaci dostupni sa prostornom referencom i bez nje, struktura nije naročito jednostavna za upotrebu i zahteva iskusne korisnike. Dobro strukturirane PDF tabele sa sažetim vrednostima padavina i dalje se naplaćuju, trenutno 70 evra bez poreza po ćeliji mreže.
## Šta je openko.de?
Od 2022. sajt openko.de nudi više od **21.000 alternativnih PDF tabela i karata** za besplatno preuzimanje. Uz tabelarne podatke, svaki PDF sadrži kartu položaja odgovarajuće ćelije mreže.

![Primer izvoda iz PDF tabele KOSTRA sa kartom](../images/screenshot_pdf_example_table_and_map.webp)

Odgovarajuća ćelija mreže KOSTRA pronalazi se preko veb-karte ([interaktivna karta KOSTRA-DWD-2020](https://www.openko.de/kostra-dwd-2020-tabellen-kostenlos-herunterladen/)) sa pretragom adresa. Kliknite na „Interaktive Karte KOSTRA-DWD-2020” da otvorite kartu.

![Izbor ćelija mreže preko veb-karte](../images/screenshot_qgis2web_raster_selection.webp)

Projekat je veoma dobro prihvaćen. Korisnici su uglavnom inženjerske konsultantske kuće, građevinske kompanije i javni organi kojima su podaci KOSTRA potrebni za projektovanje i proveru hidrotehničke infrastrukture. Univerziteti takođe koriste openko.de da studentima olakšaju pristup ovim podacima.

Uspeh projekta može se izraziti i brojkama: od pokretanja u julu 2022. do marta 2026. preuzeto je više od **200.000 tabela**. Po ceni DWD-a od 70 evra po tabeli, to odgovara **ukupnoj vrednosti većoj od 14.000.000 evra**!
## Kako je nastao openko.de i uloga QGIS-a
Tabele su napravljene pomoću **rasporeda za štampu QGIS-a** i pokazuju kako standardne mogućnosti pretvaraju sirove podatke u pregledne i vizuelno privlačne rezultate.

Radi lakše obrade u QGIS-u tabele padavina prvo su Python skriptom spojene u jednu CSV datoteku. Dobijen je skup veći od 45 MB, **sa 351.759 redova i više od 10,2 miliona unosa**.

Svaki red sadrži identifikator ćelije mreže, čime je omogućeno pridruživanje podataka. U rasporedu se vrednosti padavina i podaci o neizvesnosti objedinjuju u tabele.

Pristup je dobro radio sa manjim skupom KOSTRA-DWD-2010, ali su se sa KOSTRA-DWD-2020 pojavili problemi sa brzinom. Generisanje **atlasa** trajalo je predugo jer su se podaci iznova učitavali za svaku ćeliju. Gruba procena pokazala je da bi izrada oko 16.000 tabela trajala 11 dana.

Rešenje je bilo jednostavno: podaci su podeljeni na četiri dela, a tabele istovremeno generisane u četiri paralelne instance QGIS-a. Ukupno vreme smanjeno je na približno jedan dan.

Dodatne Python skripte razvijene su za:
- Generisanje HTML stranica za preuzimanje sa metapodacima poput opština, saveznih država i poštanskih brojeva
- Otpremanje preglednih slika i PDF datoteka putem WordPress API-ja

Veb-karta napravljena je pomoću [dodatka qgis2web](https://plugins.qgis.org/plugins/qgis2web/). Sadrži samo dva sloja: topografsku osnovu i rastersku mrežu.

Veze za preuzimanje sistematski se generišu prema identifikatorima ćelija, tako da svaki objekat ima neposrednu vezu ka svojoj stranici za preuzimanje. Klik na ćeliju otvara iskačući prozor sa odgovarajućom vezom.
## Извори података
Korišćeni su sledeći izvori otvorenih podataka:
- Podaci KOSTRA iz DWD-a:<br />https://opendata.dwd.de/climate_environment/CDC/grids_germany/return_periods/precipitation/KOSTRA/
- Topografska osnova TopPlusOpen Savezne agencije za kartografiju i geodeziju („Bundesamt für Kartographie und Geodäsie”):<br />https://sgx.geodatenzentrum.de/web_public/gdz/datenquellen/Datenquellen_TopPlusOpen.html

## Dalji planovi
Nedavno je razvijen REST API ([REST API](https://www.openko.de/rest-api-kostra-dwd-2020/)) za pristup podacima KOSTRA. Trenutno je dostupan kao beta verzija i radi pouzdano.

Zvanično izdanje planirano je za jul 2026, uz četvrtu godišnjicu openko.de. Biće deo potpunog redizajna sajta, koji će pored postojećih PDF izlaza **uvesti dodatne formate podataka**.
## Autor
![Alexander Altnöder](../images/alexander_altnoeder.webp)

Alexander Altnöder je inženjerski geolog iz Rurske oblasti u Nemačkoj. Intenzivno se bavi GIS-om i programiranjem, profesionalno i privatno.

{{<content-end >}}
