---
HasBanner: false
archived: true
date: 2011-01-01
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/australia_queens1.jpg
title: QGIS e GRASS no Mapeamento do perigo de incêndios florestais pelo Governo Local
type: case-study

---
{{<content-start >}}
# QGIS e GRASS no Mapeamento do perigo de incêndios florestais pelo Governo Local
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de janeiro de 2011</span>
</p>

## Introdução
O Conselho Regional Centro Sul (SDRC) é um governo local de pequeno-a-médio porte no sudeste de Queenland, Austrália. O conselho regional principalmente na parte sul, sofre de grandes incêndios florestais. Incêndio florestal é uma preocupação real e presente para os moradores e proprietários de terra na Região Centro Sul, e já resultou na perda de vidas e bens.

Este projeto irá permitir que o Conselho e as pessoas da região a serem mais conscientes do risco e permitir uma melhor tomada de decisão no futuro.

![](../images/australia_queens1.jpg)
## O Projeto
Como o incêndio florestal não é um problema apenas para o SDRC, mas também para todo o estado, o governo estadual exige que cada governo local identifique o perigo de incêndio florestal em sua área através da Política de Planejamento Estadual 1/03 Mitigando os Impactos Adversos de Inundações, Incêndios Florestais e Deslizamentos de Terra \[1\]. Esse tipo de trabalho normalmente seria feito por consultores, mas foi feito pelo próprio conselho usando uma combinação de QGIS e GRASS.

A componente SIG do projeto está dividida em 6 etapas principais
- Avaliação da declividade e o seu mapeamento
- Avaliação da exposição e o seu mapeamento
- Avaliação da vegetação e o seu mapeamento
- Combinação de resultados para identificar a severidade do perigo de incêndio florestal
- Verificação no campo e avaliação qualitativa
- Mapas Finais

## O uso do QGIS e GRASS
![](../images/australia_queens2.jpg)

O QGIS, usando o complemento GRASS, foi selecionado por fornecer as ferramentas necessárias para concluir o trabalho e porque a interação entre o QGIS e o GRASS facilitou o processamento dos mapas raster e a sua apresentação de forma significativa aos usuários. O SDRC usa o MapInfo para seu principal sistema de SIG; no entanto, os complementos do MapInfo não eram tão poderosos quanto o GRASS GIS para o processamento raster.

O plugin QGIS GRASS foi usado para importar 5 metros de contornos de toda a região para o GRASS, que foram então convertidos em um mapa de contorno raster usando r.surf.contour. Uma inclinação e o aspecto do mapa foram então gerados utilizando r.slope.aspect do mapa de contorno raster. Categorias foram atribuídas a diferentes faixas de declividade e aspecto e tendo em conta um risco de perigo. Áreas de vegetação foram também dadas diferentes pontuações de risco. Todos os mapas raster resultantes foram então combinados utilizando mapcalc e dado uma pontuação final de risco. As pontuações de risco são divididas em três categorias principais: alta; média; e baixa.

A parte final do processo era a verificação em campo através do serviço de incêndio rural. Após o processo de revisão, QGIS foi usado para imprimir os mapas finais para a apresentação.

Como todos os comandos GRASS podem ser executados a partir da linha de comando, todos os comandos que foram necessários para gerar os mapas de risco de incêndio foram guardados, para fins de documentação e se for necessário regerar os mapas em algum momento no futuro.
## Conclusão
Em geral QGIS, juntamente com o plugin GRASS, cria uma grande experiência e um grande resultado final para o Conselho a fazer o seu próprio mapeamento de risco de incêndios florestais. O plugin GRASS fornece uma interface muito fácil de usar para GRASS através QGIS. Como QGIS é capaz de abrir o formato GRASS raster nativamente, a integração é muito transparente e mapas podem ser feitos com facilidade.

O projeto ganhou um prêmio de incentivo nos prêmios estaduais de planejamento do Queensland Planning Institute of Australia em 2010 \[2\]
## Referências
- \[1\] <http://www.emergency.qld.gov.au/publications/spp/>
- \[2\] <http://digital.crowtherblayne.com.au/default.aspx?xml=crowther_pia.xml>

## Autor
<figure>
<img src="../images/australia_queensaut.jpg" class="align-left" height="200" alt="australia_queensaut.jpg" />
<figcaption>Nathan Woodrow</figcaption>
</figure>

A submissão deste artigo foi feita por Nathan Woodrow em Janeiro de 2011. O Nathan é Técnico SIG no Concelho Regional do Sothern Downs e está cursando uma licenciatura associada à Ciência Espacial na Universidade de Queensland Sul

{{<content-end >}}
