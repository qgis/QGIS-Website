---
HasBanner: false
archived: true
date: 2014-07-01
draft: false
featured: false
section: project
sidebar: true
thumbnail: images/portugal_coimbra1.png
title: Korišćenje alatki otvorenog koda za karakterizaciju predela. Dodatak LecosS
type: case-study

---
{{<content-start >}}
# Korišćenje alatki otvorenog koda za karakterizaciju predela. Dodatak LecosS
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1. jul 2014.</span>
</p>

Ova studija primene proistekla je iz završnog rada na poslediplomskim studijama geografskih informacionih sistema koje organizuje GeoPoint. Predložili smo proučavanje predela pomoću dodatka Landscape Ecology (LecoS) u QGIS-u 2.01 Dufour. Istraživanje je sprovedeno u središnjem Portugalu, u opštini Koimbra, ukupne površine 31940 ha, sa geografskim koordinatama 40°12\'11.84\" severno i 8°24\'37.15\" zapadno. Posle nove administrativne reorganizacije ova opština je podeljena na 18 administrativnih jedinica, koje uglavnom čine urbana područja (slika 1).

<figure>
<img src="../images/portugal_coimbra1.png" class="align-left" alt="portugal_coimbra1.png" />
<figcaption>Geografski položaj opštine Koimbra.</figcaption>
</figure>

Karakterizacija predela sprovodi se pomoću kvantitativnih indeksa, odnosno metrike predela. Ti indeksi služe za opis strukturnih osobina predela, dokumentovanje promena i njihovih veza sa pojavljivanjem različitih vrsta ili grupa vrsta (Turner i sar., 2001; Olsen i sar., 2007; Fidalgo i sar., 2009). Broj pokazatelja je izuzetno veliki, a mogu se izračunavati na nivou predela, klase i fragmenta (Turner i sar., 2001; Fidalgo i sar., 2009). Pokazatelji se mogu izračunati iz podataka Corine Land Cover, podataka o korišćenju zemljišta (COS 90 i COS2006) ili karata zemljišnog pokrivača koje sami izradimo. Prema Martinu Jungu (2012), Landscape Ecology Stistics (Lecos) je QGIS modul za izračunavanje metrike predela u rasterskim slojevima. Rezultat može biti dostupan u CSV formatu.
## Metode
Metriku predela izračunali smo pomoću podataka Corine Land Cover (CLC) za 1990. i 2006. godinu. U tu svrhu bilo je potrebno pretvoriti podatke o pokrivaču u rasterski format sa ćelijama veličine 50x50 metara. Koristili smo alatku r.to.raster modula Grass Gis, dostupnu u panelu alatki za obradu, i prvi nivo CLC klasifikacije. Posle pretvaranja podataka izračunali smo pokazatelje u dodatku Landscape Ecology (LecoS), koristeći grafički modelar (slika 2).

<figure>
<img src="../images/portugal_coimbra3.png" class="align-left" alt="portugal_coimbra3.png" />
<figcaption>Metrika predela izračunata za različite godine (1990. i 2006.).</figcaption>
</figure>

Izračunali smo površinu zemljišnog pokrivača, udeo u predelu, gustinu ivica, broj fragmenata, površinu najvećeg i najmanjeg fragmenta, prosečno rastojanje između fragmenata i efektivnu veličinu mreže (tabela 1). Kao mere raznovrsnosti predela izračunati su Šenonov indeks, ujednačenost i Simpsonov indeks.
## Резултати
Analiza izračunate metrike predela pokazala je da je od 1990. do 2006. povećan stepen uticaja čoveka, a time i fragmentacija načina korišćenja zemljišta. Broj fragmenata „Šumskih i poluprirodnih područja” i „Poljoprivrednih područja” smanjen je između 1990. i 2006. (tabela 1). Ovaj pokazatelj može ukazati na ekološke procese koji jačaju ili slabe veze između populacija i staništa (Viana i Aranha, 2008). Važno je i prosečno rastojanje između fragmenata, mera koja nam omogućava da razumemo stepen fragmentacije predela, kao i smanjenje „Šumskih i poluprirodnih područja” od 1990. do 2006. uz povećanje „Veštačkih površina” (tabela 1).

<figure>
<img src="../images/portugal_coimbra2.png" class="align-left" alt="portugal_coimbra2.png" />
<figcaption>Model za izračunavanje metrike predela za 1990. godinu.</figcaption>
</figure>

Od 1990. do 2006. raznovrsnost se povećala, ali je poznato da je taj rezultat neposredno povezan sa promenama kategorija zemljišnog pokrivača, naročito gubitkom „Poljoprivrednih područja” i „Šumskih i poluprirodnih područja”. Isto se dogodilo i sa ujednačenošću.
## Zaključak
Pomoću dodatka LecoS uspeli smo da odredimo metriku predela i uočimo da proučavano područje ima probleme sa fragmentacijom usled visokog stepena uticaja čoveka. QGIS se pokazao kao veoma intuitivan i praktičan za izračunavanje metrike predela, bez ikakvih ograničenja. Predstavlja robusno i održivo rešenje u poređenju sa vlasničkim softverom. U budućnosti nameravamo da ovaj metod primenimo na područja sa problemom invazivnih vrsta, kako bismo proučavali njihovo ponašanje u predelu.
## Референце
- Fidalgo, B., R. Salas, et al. (2009). \"Estimation of plant diversity in a forested mosaic landscape: the role of landscape, habitat and patch features.\" Revista Latinoamericana de Recursos Naturales 5 (2): 65-73.
- Viana, Hélder; Aranha, José (2008) - Estudo da alteração da cobertura do solo no Parque Nacional da Peneda Gerês (1995 e 2007). Análise temporal dos padrões espaciais e avaliação quantitativa da estrutura da paisagem. X Encontro de Utilizadores de Sistemas de Informação Geográfica, 14 a 16 de Maio de 2008 -- Oeiras.
- Martin Jung (2012) LecoS - A QGIS plugin to conduct landscape ecology statistics, <http://plugins.qgis.org/plugins/LecoS>.
- Olsen, L., V. Dale, et al. (2007). \"Landscape patterns as indicators of ecological change at Fort Benning, Georgia, USA.\" Landscape and urban planning 79: 137-149.
- Turner, M. G., R. Gardner, et al. (2001). Landscape ecology in theory and practice: pattern and process. New York.

## Autori
<figure>
<img src="../images/portugal_coimbra4.png" class="align-left" alt="portugal_coimbra4.png" />
<figcaption>André Duarte</figcaption>
</figure>

Ovaj članak je u julu 2014. priložio André Duarte. Stekao je inženjersku diplomu iz šumskih resursa i master diplomu iz iste oblasti na Escola Superior Agrária de Coimbra. Završio je i poslediplomske studije geografskih informacionih sistema u organizaciji Geopoint-a. Trenutno sarađuje sa Grupo Portucel Soporcel.

{{<content-end >}}
