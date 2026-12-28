---
HasBanner: false
archived: true
date: 2014-08-01
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/australia_snowyhydro1.jpg
title: Usando a caixa de ferramentas para automatizar o processamento de classificação
  de neve
type: case-study

---
{{<content-start >}}
# Usando a caixa de ferramentas para automatizar o processamento de classificação de neve
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de agosto de 2014</span>
</p>

Snowy Hidro Limited (SHL) é um gerador de eletricidade de pico com base nas montanhas nevadas de New South Wales, Austrália. Apesar de possuir uma variedade de ativos de geração em todo o país, a Hydro Snowy Limited é o mais conhecido para a custódia de uma peça icónica de infra-estrutura australiano, o Snowy Mountains Hydro Electric Scheme.

O Snowy Mountains Hydro Electric Scheme, é possível graças a neve sazonal que cai na região alpina de New South Wales. A água do degelo da neve da primavera é usada para gerar eletricidade endereçando o pico de demanda no mercado nacional de energia, ao mesmo tempo, desviando a água para as zonas mais secas do interior do sul da Austrália oriental para irrigação e agricultura.

Classificando a cobertura de neve durante os meses de inverno permite SHL para monitorar o ciclo de vida de uma área coberta de neve, do arquivo de registros históricos das áreas cobertas, e fornecer estatísticas de cobertura para a equipe de serviços hidrográficos para previsões de rendimento e armazenamento de água.

<figure>
<img src="../images/australia_snowyhydro1.jpg" class="align-center" height="43400" alt="images/australia_snowyhydro1.jpg" />
<figcaption>Mapa 1.1 - Mapa da bacia hidrográfica de Snowy Water</figcaption>
</figure>

## Fundo
Cada ano, durante os meses de inverno (1 de Junho a 31 de Outubro) SHL obtém o maior número de imagens livres de nuvens quanto possível do satélite MODIS Terra (EOS AM). Estas imagens são então ingerida em um algoritmo conhecido como a diferença normalizada de Índice de neve  (NDSI), que é usado para indicar as áreas onde a neve está presente. Embora este algoritmo não é único para qualquer sensor particular, o instrumento MODIS foi escolhido devido à sua adequada resolução espacial e cobertura diária da área do projeto (Mapa 1.1 Represa de Água da Neve).
## Objetivo
O objetivo deste projeto é automatizar o fluxo de trabalho NDSI como um modelo na caixa de ferramentas de processamento de QGIS. A saída necessária é um vetor polígono que mostra a extensão coberta de neve dentro da Represa de Água da Neve, juntamente com a atribuição descrevendo a área total coberta em quilômetros quadrados.
## Método
O algoritmo NDSI em si é bastante simples (mostrado abaixo na Fórmula 1.1 - Diferença Normalizada Índice de Neve (NDSI)) e os passos subsequentes necessários para extrair a cobertura de neve em um formato vetorial também se presta muito bem para um modelo de processamento da caixa de ferramentas.

<figure>
<img src="../images/australia_snowyhydro8.png" alt="australia_snowyhydro8.png" />
<figcaption>Fórmula 1.1 - Índice Diferencial Normalizado de Neve (NDSI)</figcaption>
</figure>

Este algoritmo NDSI rá retornar resultados entre -1 e 1, com o limiar para a neve sendo tipicamente valores superiores a 0,4. Um exemplo da saída NDSI é mostrado abaixo (Mapa 1.3 - saída NDSI), uma imagem a cores naturais (Mapa 1.2 - cores naturais MODIS) para o 13 de julho de 2014. Como pode ser visto a partir dessas imagens a saída NDSI é muito boa em discriminar áreas cobertas de neve de outros tipos de cobertura da terra e nuvens. No entanto, pode classificar erroneamente porções de grandes massas de água como a neve, causadas por água com características de absorção na parte de infravermelho próximo do espectro. Esta característica do NDSI indica a necessidade de incorporar uma máscara de água em algum estágio no modelo.

<figure>
<img src="../images/australia_snowyhydro2.jpg" class="align-left" width="300" alt="australia_snowyhydro2.jpg" />
<figcaption>Mapa 1.2 - Cores reais MODIS</figcaption>
</figure>

<figure>
<img src="../images/australia_snowyhydro3.jpg" class="align-center" width="300" alt="australia_snowyhydro3.jpg" />
<figcaption>Mapa 1.3 - Saída do NDSI</figcaption>
</figure>

<figure>
<img src="../images/australia_snowyhydro4.jpg" class="align-left" width="300" alt="australia_snowyhydro4.jpg" />
<figcaption>Mapa 1.4 - Recodificado "Neve" vs "Não neve"</figcaption>
</figure>

A saída do NDSI é criada com um mapa de bandas muito simples usando o módulo do GRASS \"r.mapcalculator\". Uma vez que a grade do NDSI estava disponível, o limiar de NDSI de 0,4 precisou ser aplicado, resultando em uma grade booleana representando as áreas de \"Neve\" e \"Não neve\". Para obter essa classificação, outro módulo do GRASS \"r.recode\" foi usado e produziu o resultado mostrado acima no Mapa 1.4 - Recodificado 'Neve' vs 'Não Neve'.

A grade recodificada foi então convertida em um conjunto de dados vetorial de polígonos e as áreas cobertas de neve foram extraídas (mostrado abaixo, Mapa 1.5 - Neve extraída). As áreas cobertas de neve foram então recortadas para a bacia hidrográfica de Snowy Water (mostrada abaixo, Mapa 1.6 - Neve dentro da SWC), em seguida, os grandes corpos d'água foram mascarados (mostrado abaixo, Mapa 1.7 - Área final coberta de neve) e, finalmente, as estatísticas de área para a área coberta de neve foram geradas.

<figure>
<img src="../images/australia_snowyhydro5.jpg" class="align-left" width="300" alt="australia_snowyhydro5.jpg" />
<figcaption>Mapa 1.5 - Neve extraída</figcaption>
</figure>

<figure>
<img src="../images/australia_snowyhydro6.jpg" class="align-center" width="300" alt="australia_snowyhydro6.jpg" />
<figcaption>Mapa 1.6 - Neve dentro da SWC</figcaption>
</figure>

<figure>
<img src="../images/australia_snowyhydro7.jpg" class="align-left" width="300" alt="australia_snowyhydro7.jpg" />
<figcaption>Mapa 1.7 - Área final coberta de neve</figcaption>
</figure>

A saída do modelo é um polígono vetorial que mostra a área coberta de neve dentro da bacia hidrográfica de Snowy Water. Os atributos do polígono incluem a área coberta pela neve e a porcentagem da bacia que está coberta. O modelo em sua totalidade pode ser visto abaixo em \"Imagem 1.1 - Modelo da caixa de ferramentas do QGIS para o Índice Diferencial Normalizado de Neve (NDSI)\".

<figure>
<img src="../images/australia_snowyhydro.png" class="align-center" width="600" alt="australia_snowyhydro.png" />
<figcaption>Imagem 1.1 - Modelo da caixa de ferramentas do QGIS para o Índice Diferencial Normalizado de Neve (NDSI)</figcaption>
</figure>

## Resultados/Conclusão
A caixa de ferramentas de processamento de QGIS é uma maneira poderosa para automatizar o fluxo de trabalho, como essa classificação de neve. O modelo mostrado acima automatiza com sucesso o processo de classificação da neve, e oferece um conjunto de dados SIG que podem ser utilizados para a visualização e de entrada em outras aplicações estatísticas. Ele remove com sucesso erro subjetivo do usuário associado a métodos anteriores usados pelo SHL, enquanto fornece uma ferramenta de classificação repetitível e consistente. Alguns resultados sazonais pode ser vistos aqui.
### Autor
Andrew Jeffrey é um Analista SIG da Snowy Hydro Limited com sede em Cooma NSW, na Austrália. Ele se formou na Universidade Charles Sturt em Wagga Wagga em Bacharel de Ciência (BSC) com especialização em sistemas de informação espacial em 2004. Enquanto em Snowy Hidro Limited ele tem sido capaz de fornecer apoio espacial para projetos emocionantes, como o experimento de semeação de nuvens, e as operações do dia a dia dentro da organização.

{{<content-end >}}
