---
HasBanner: false
archived: true
date: 2012-07-01
draft: false
featured: false
section: projekt
sidebar: true
thumbnail: images/portugal_ribeira1.png
title: QGIS i GRASS w modelowaniu korytarzy ekologicznych dla wilków w północnej Portugalii
type: case-study

---
{{<content-start >}}
# QGIS i GRASS w modelowaniu korytarzy ekologicznych dla wilków w północnej Portugalii
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 lipca 2012</span>
</p>

Wilk iberyjski jest podgatunkiem wilka szarego występującym wyłącznie na północy Portugalii i Hiszpanii, z niewielkimi, odizolowanymi grupami na południe od rzeki Duero. W ciągu ostatniego stulecia jego populacja znacznie się zmniejszyła; w Hiszpanii ma status „narażonego”, a w Portugalii — „zagrożonego”. Obecnie w Portugalii żyje jedynie około 300 wilków, co jest skutkiem intensywnego tępienia oraz niszczenia i fragmentacji siedlisk.

<figure>
<img src="../images/portugal_ribeira1.png" class="align-right" alt="portugal_ribeira1.png" />
<figcaption>Obszar badań w Portugalii</figcaption>
</figure>

Ribeira de Pena to gmina w dystrykcie Vila Real na północy Portugalii. Jest to gmina wiejska, którą charakteryzują rolnictwo, wypas zwierząt gospodarskich, lasy, góry, doliny i zróżnicowana fauna, a także niewielka gęstość zaludnienia. Warunki te zapewniają wilkom schronienie i pożywienie. Położona w strefie przejściowej między surowym, górzystym Trás-os-Montes a zielonym Minho, Ribeira de Pena jest jedną z gmin, które mogą pełnić funkcję korytarza ekologicznego między obszarami o większym zagęszczeniu wilków na północy a obszarami o mniejszym zagęszczeniu na południu.

Zacząłem korzystać z oprogramowania GIS podczas studiów biologicznych, a częściej sięgałem po nie w trakcie pisania pracy magisterskiej. W tamtym czasie używałem głównie oprogramowania własnościowego. Po ukończeniu studiów magisterskich straciłem do niego dostęp.

W międzyczasie wkroczyłem w nowy dla mnie świat Linuksa. Potem zwrócono się do mnie o pomoc badaczom w modelowaniu korytarzy ekologicznych dla wilków w Ribeira de Pena z wykorzystaniem GIS, ponieważ nigdy wcześniej nie pracowali z tego rodzaju oprogramowaniem. Ponieważ używałem już Linuksa zamiast Windows, moim pierwszym problemem był wybór oprogramowania. Wtedy usłyszałem o QGIS i postanowiłem go wypróbować, choć w porównaniu z tym, co już znałem, wydawał mi się bardzo uproszczony i niekompletny. Szybko zdałem sobie sprawę, jak bardzo się myliłem, i z prawdziwym entuzjazmem odkrywałem możliwości analityczne QGIS, zwłaszcza dzięki integracji z GRASS.

Do modelowania korytarzy ekologicznych użyliśmy QGIS wraz z wtyczką GRASS. Wykorzystaliśmy różne informacje geograficzne oraz dane o występowaniu gatunku. Oto zaledwie kilka funkcji QGIS i GRASS, z których korzystaliśmy w tym przypadku:
- wtyczka Interpolacja w QGIS: do tworzenia numerycznego modelu terenu
- r.watershed w GRASS: do tworzenia cieków wodnych na podstawie NMT
- r.grow.distance w GRASS: generuje rastrową warstwę mapy przedstawiającą odległości do obiektów w warstwie wejściowej
- r.reclass w GRASS: do reklasyfikacji warstw mapy
- r.slope.aspect.slope w GRASS: do obliczania nachylenia na podstawie NMT
- r.mapcalculator w GRASS: do wykonywania prostych działań algebry map
- r.cost.coord w GRASS: tworzy mapę rastrową przedstawiającą skumulowany koszt przemieszczania się między różnymi lokalizacjami geograficznymi na wejściowej mapie rastrowej, w której wartości kategorii komórek reprezentują koszt
- r.drain w GRASS: Wyznacza ścieżkę spływu przez model wysokościowy na mapie rastrowej — to narzędzie wykorzystano do tworzenia korytarzy

W wyniku tej pracy uzyskaliśmy mapę potencjalnych korytarzy ekologicznych dla wilków w gminie Ribeira de Pena. Są to obszary, które pracownicy techniczni urzędu gminy powinni uwzględnić przy planowaniu działań ochronnych dla tego gatunku. Korytarze te mają ogromne znaczenie, ponieważ mogą łączyć słabe watahy wilków w Vila Real na południu z watahami na północy, które z kolei pozostają w łączności ze znacznie stabilniejszymi watahami z Peneda-Gerês i Hiszpanii. Szczególnie ważne są korytarze przecinające ludzkie osiedla, takie jak małe wsie i miasta, oraz drogi. Obszary te należy uznać za kluczowe dla ochrony wilka i zastosować tam środki ograniczające wpływ człowieka na ten gatunek.

<figure>
<img src="../images/portugal_ribeira2.png" class="align-right" style="width:100.0%" alt="portugal_ribeira2.png" />
<figcaption>Korytarze ekologiczne i obszary kluczowe dla ochrony wilków w północnej Portugalii.</figcaption>
</figure>

## Wnioski
Zarówno QGIS, jak i wtyczka GRASS są bardzo intuicyjne, mają przyjazny interfejs oraz wszystkie niezbędne funkcje do przeprowadzenia większości analiz. Z tego, co mogłam zaobserwować, QGIS i GRASS sprawdzają się równie dobrze jak programy własnościowe, które najlepiej znałam z czasów studiów, a przy tym mają ogromne zalety wolnego i otwartego oprogramowania: możliwość korzystania na dowolnym komputerze stacjonarnym lub laptopie bez licencji, stałe aktualizacje, a przede wszystkim możliwość udziału w ich ulepszaniu i/lub zgłaszania programistom pomysłów na istotne funkcje.

Przejście na Linuksa, a następnie na QGIS i GRASS było jedną z moich najlepszych decyzji i choć mogą występować pewne braki, które w przyszłości łatwo będzie usunąć we współpracy z programistami, nie żałuję swojej decyzji i polecam wszystkim korzystanie z tych programów.
## Autor
<figure>
<img src="../images/portugal_ribeiraaut.png" class="align-left" height="200" alt="portugal_ribeiraaut.png" />
<figcaption>Monica Almeida</figcaption>
</figure>

Artykuł nadesłała w lipcu 2012 roku Monica Almeida. Jest biolożką zajmującą się ochroną przyrody i pracuje w organizacji pozarządowej na rzecz ochrony wilka w Portugalii.

{{<content-end >}}
