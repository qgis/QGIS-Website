---
HasBanner: false
archived: true
date: 2010-06-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/suisse_basel1.jpg
title: QGIS — zanimljiva alatka za koncepte planiranja u šumarstvu na lokalnom i regionalnom
  nivou
type: case-study

---
{{<content-start >}}
# QGIS — zanimljiva alatka za koncepte planiranja u šumarstvu na lokalnom i regionalnom nivou
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. jun 2010.</span>
</p>

Gotovo 35% površine Švajcarske pokriveno je šumama. Promene zahteva prema šumama i loša finansijska situacija šumarskih preduzeća dovele su pre petnaestak godina do razvoja novog koncepta planiranja u šumarstvu. Taj koncept jasno je razdvojio planiranje na nivou nadležnih organa od planiranja na nivou vlasnika1. Kao nova kancelarija za planiranje u šumarstvu, guaraci uglavnom radi u regionu Bazela u Švajcarskoj, na oba pomenuta nivoa. Ova studija razmatra upotrebu QGIS-a na nivou vlasnika šuma. Na tom nivou potreban je jednostavan, dinamičan i kompatibilan geografski informacioni sistem za izradu plana gazdovanja šumama. Plan obuhvata oko 1000 ha šuma, važiće oko 20 godina, a sprovodi ga lokalni upravnik šuma. Područje se nalazi u regionu Bazela (videti Google karte).
## Kako je QGIS korišćen
U celokupnom postupku planiranja QGIS je korišćen za sledeća četiri zadatka:
- Uvoz postojećih podataka. Podaci obuhvataju georeferencirane pozadinske karte (\*.tif), kao i poligonske, linijske i tačkaste shapefile datoteke. Upravniku šuma je za svakodnevni rad važan prikaz postojećih tematskih podataka, na primer podzemnih voda, izvorišta pijaće vode i zona zaštite prirode.
- Digitalizacija. Digitalizovane su šumarske mere koje je planirao upravnik šuma. QGIS alatke za digitalizaciju sa naprednim opcijama prijanjanja veoma su korisne i jednostavne. Dodatak „delimited text” omogućio je uvoz dodatnih tabela podataka.
- Analiza. Izračunate su površine različitih kategorija mera. Na osnovu određenih linijskih objekata, poput železničkih pruga ili puteva, pomoću bafera određene su odgovarajuće zaštitne šume.
- Štampa i izvoz. Uređivač za štampu omogućio je izradu rasporeda karte. Karta je izvezena kao PDF i slikovne datoteke.

<figure>
<img src="../images/suisse_basel1.jpg" class="align-right" alt="suisse_basel1.jpg" />
<figcaption>Isečak karte šumarskih mera</figcaption>
</figure>

## Zaključak
QGIS je zanimljiva alatka za male kancelarije za planiranje, poput guaraci-ja, kao i za upravnike i vlasnike šuma. Može se koristiti u profesionalnom radu, a predstavljeni rezultat cenile su sve uključene strane. Za navedene zadatke tadašnja verzija QGIS-a 1.4 „Enceladus” pruža sve potrebne GIS alatke. Najvažnije odlike QGIS-a su intuitivan korisnički interfejs i kompatibilnost sa različitim formatima datoteka. Idealan je za projekte koji se, s jedne strane, zasnivaju na postojećim geografskim podacima, a sa druge zahtevaju prikupljanje novih. Korisnički priručnik je koristan i lako razumljiv. I sa tehničkog i sa finansijskog stanovišta QGIS je zanimljiva alternativa drugim GIS programima.
## Perspektiva
Osnovni zadaci koncepta planiranja u šumarstvu mogu se obaviti navedenim osnovnim GIS alatkama. Guaraci će nastaviti da koristi QGIS za planiranje na nivou vlasnika šuma. Na osnovu iskustava sa predstavljenog projekta, QGIS se može preporučiti i za šumarske koncepte na nivou lokalnih vlasti. Veći i složeniji projekti sa zahtevima za detaljnim analizama mogu se realizovati kombinacijom QGIS-a i servera prostorne baze Postgis. Nove zone seče, kao i šumski rezervati i zaštitne zone, lako se mogu digitalizovati. Nadamo se da će vlasnici i upravnici šuma sve više koristiti potencijal QGIS-a i za godišnje planiranje i dokumentovanje aktivnosti u šumama.
## Autor
<figure>
<img src="../images/suisse_baselaut.jpg" class="align-left" height="200" alt="suisse_baselaut.jpg" />
<figcaption>Raphael Häner</figcaption>
</figure>

Ovaj članak je u junu 2010. priložio Raphael Häner. Diplomirani je šumarski inženjer sa ETH Zürich u Švajcarskoj i 2009. osnovao je samostalnu firmu guaraci.

{{<content-end >}}
