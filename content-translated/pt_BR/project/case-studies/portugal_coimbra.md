---
HasBanner: false
archived: true
date: 2014-07-01
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/portugal_coimbra1.png
title: Utilização De Ferramentas Opensource Para a Caracterização De Uma Paisagem.
  O Módulo LecoS do QGIS
type: case-study

---
{{<content-start >}}
# Utilização De Ferramentas Opensource Para a Caracterização De Uma Paisagem. O Módulo LecoS do QGIS
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de julho de 2014</span>
</p>

Este estudo de caso resulta do rascunho final da pós-graduação em Sistemas de Informação Geográfica ministrada pela GeoPoint. Propusemos estudar uma paisagem utilizando o complemento de Ecologia da Paisagem (LecoS) no QGIS 2.01 Dufour. O estudo foi conduzido em uma região do centro de Portugal, Município de Coimbra, com uma área total de 31940 ha e coordenadas geográficas 40°12\'11.84\" Norte, 8°24\'37.15\" Oeste. Devido à nova reorganização administrativa, este município está dividido em 18 freguesias, que são em sua maioria áreas urbanas (Figura 1).

<figure>
<img src="../images/portugal_coimbra1.png" class="align-left" alt="portugal_coimbra1.png" />
<figcaption>Localização geográfica do município de Coimbra.</figcaption>
</figure>

A caracterização de uma paisagem é conduzida usando índices quantitativos projetados por métricas de paisagem. Estes índices são então usados para descrever as características estruturais da paisagem, para documentar as alterações e a sua relação com a ocorrência de várias espécies ou grupos de espécies (Turner et al, 2001;. Olsen et ai, 2007;. Fidalgo et al., 2009). O número de métricas é extremamente grande e pode ser calculada ao nível da paisagem, classe e coloração (Turner et al, 2001;. Fidalgo et al, 2009.). Metricas podem ser calculadas a partir do Corine Land Cover, uso do LAND (COS 90 e COS2006) ou mapas de cobertura do solo produzido por nós. De acordo com Martin Jung (2012), a Landscape Ecology Stistics (Lecos) é um módulo de QGIS usado para calcular métricas de paisagem em camadas raster. O resultado pode estar disponível em formato CSV.
## Metodologia
As métricas da paisagem foram calculadas usando o Corine Land Cover (CLC) dos anos de 1990 e 2006. Para este propósito, foi necessário transformar as coberturas em formato raster com tamanho de célula de 50x50 metros. Nós usamos a ferramenta r.to.raster do módulo do GRASS GIS que estava presente na caixa de ferramentas de processamento e o nível de classificação do CLC utilizado é o primeiro. Após transformar as coberturas, calculamos as métricas no complemento de Ecologia da Paisagem (LecoS) usando o modelador gráfico (Figura 2).

<figure>
<img src="../images/portugal_coimbra3.png" class="align-left" alt="portugal_coimbra3.png" />
<figcaption>Métricas da paisagem calculadas para diferentes anos (1990 e 2006).</figcaption>
</figure>

As métricas calculadas foram a Área de cada uso do solo (Land Cover), a Proporção que cada uso tem na paisagem (Landscape Proportion), a densidade de orlas (Edge density), Número de manchas (Number of Patches), Área da mancha maior, Área da mancha mais pequena, distância média entre manchas (Mean patch distance) e o tamanho efectivo da malha (effective meshsize) (Tabela 1). Quanto às medidas de diversidade da paisagem calculadas foram o índice de Shannon, Uniformidade e o Índice de Simpson.
## Resultados
A partir da análise das métricas da paisagem calculadas, verificou-se que houve um aumento no grau de perturbação humana e, portanto, uma maior fragmentação dos usos entre 1990 e 2006. O número de fragmentos de "Áreas Florestais e Semi-Naturais" e "Áreas Agrícolas" diminuiu entre 1990 e 2006 (Tabela 1). Esta métrica pode nos dar alguma indicação de processos ecológicos aumentando ou diminuindo relações entre populações e habitats (Viana e Aranha, 2008). Também digna de nota é a distância média entre manchas, uma medida que nos permite entender o grau de fragmentação da paisagem, o declínio de "Áreas Florestais e Semi-Naturais" de 1990 a 2006 em detrimento do aumento de "Áreas Artificiais" (Tabela 1).

<figure>
<img src="../images/portugal_coimbra2.png" class="align-left" alt="portugal_coimbra2.png" />
<figcaption>Modelo para calcular métricas da paisagem em 1990.</figcaption>
</figure>

De 1990 a 2006 a diversidade aumentou, no entanto sabe-se que este resultado está diretamente relacionado com a transferência entre coberturas do solo, em particular a perda de "Áreas agrícolas" e "Áreas florestais e seminaturais". O mesmo aconteceu com a uniformidade.
## Conclusão
Foi possível determinar as métricas de paisagem usando o plug-in LecoS notando que a área de estudo apresenta problemas de fragmentação devido ao alto grau de perturbação humana. QGIS provou ser bastante intuitivo e muito prático no cálculo de métricas de paisagem, na ausência de qualquer restrição. Na verdade, é robusta e viável comparada a solução de software proprietário. No futuro pretendemos aplicar este método para áreas que têm problemas com espécies invasoras para estudar seu comportamento na paisagem.
## Referências
- Fidalgo, B., R. Salas, et al. (2009). \"Estimation of plant diversity in a forested mosaic landscape: the role of landscape, habitat and patch features.\" Revista Latinoamericana de Recursos Naturales 5 (2): 65-73.
- Viana, Hélder; Aranha, José (2008) - Estudo da alteração da cobertura do solo no Parque Nacional da Peneda Gerês (1995 e 2007). Análise temporal dos padrões espaciais e avaliação quantitativa da estrutura da paisagem. X Encontro de Utilizadores de Sistemas de Informação Geográfica, 14 a 16 de Maio de 2008 -- Oeiras.
- Martin Jung (2012) LecoS - A QGIS plugin to conduct landscape ecology statistics, <http://plugins.qgis.org/plugins/LecoS>.
- Olsen, L., V. Dale, et al. (2007). \"Landscape patterns as indicators of ecological change at Fort Benning, Georgia, USA.\" Landscape and urban planning 79: 137-149.
- Turner, M. G., R. Gardner, et al. (2001). Landscape ecology in theory and practice: pattern and process. New York.

## Autores
<figure>
<img src="../images/portugal_coimbra4.png" class="align-left" alt="portugal_coimbra4.png" />
<figcaption>André Duarte</figcaption>
</figure>

Este artigo foi contribuído pelo André Duarte em Julho de 2014. Ele tem uma Licenciatura e Mestrado em Engenharia de Recursos Florestais da Escola Superior Agrária de Coimbra. é Pós-Graduado em Sistemas de Informação Geográfica pela Geopoint. Actualmente é colaborador do Grupo Portucel Soporcel.

{{<content-end >}}
