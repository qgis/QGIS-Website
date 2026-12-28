---
HasBanner: false
archived: true
date: 2013-03-01
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/india_assam1.png
title: QGIS para monitorar tigres (usando armadilhas fotográficas em Nameri Tiger
  Reserve, Assam, Índia Sonitpur District)
type: case-study

---
{{<content-start >}}
# QGIS para monitorar tigres (usando armadilhas fotográficas em Nameri Tiger Reserve, Assam, Índia Sonitpur District)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de março de 2013</span>
</p>

A Reserva de Tigres de Nameri (NTR) é uma das 3 reservas de tigres de Assam e está situada na parte norte do distrito de Sonitpur, em Assam, ao longo das encostas dos Himalaias Orientais. Espalhada por uma área de 344 km quadrados, a NTR possui uma rica diversidade de flora e fauna. A área central da reserva, que constitui o "Parque Nacional Nameri", é limitada pelo rio Jia-Bhoreli no oeste e pelo rio Bor-Dikorai no leste. Ao norte de Nameri fica a Reserva de Tigres de Pakke, em Arunachal Pradesh.

![](../images/india_assam1.png)

Dentro da terreno, as principais espécie de conservação são o Tigre Real de Bengala, o Elefante Asiático, o Bisão indiano, Leopardo comum, Leopardo nebuloso, cão selvagem asiático, veado de Sambar, Muntiacus, Axis porcinus, javali, e outras espécies. A diversidade de pássaros na RNT é também muito impressionante e tem mais de 370 espécis de pássaros que foram identificados até agora. A reserva é gerida pelo Departamento Florestal de Assam, Governo de Assam.
## Aplicação do QGIS para desenhar o local de estudo da armadilha fotográfica
A partir do ano de 2011, a Autoridade Nacional da Conservação de Tigres (ANCT) da Índia tornou obrigatório para todas as reservas de tigres do país a monitorização dos tigres usando armadilhas fotográficas. Sob este novo protocolo, 25 pares de câmaras serão instaladas para 100 km quadrados da reserva do tigre no período de amostragem de 40-60 dias. Este novo protocolo de monitorização do tigre dependerá muito do SIG.

<figure>
<img src="../images/india_assam2.png" class="align-right" alt="india_assam2.png" />
<figcaption>Foto de um tigre macho que foi capturado em uma das armadilhas fotográficas</figcaption>
</figure>

Durante 2012-13, implementamos este novo protocolo de monitoramento de tigre em NTR usando QGIS. Para começar, nós digitalizamos o limite NTR no QGIS e salvamos como um polígono. Este polígono limite foi exportada para GPS para fins de navegação durante as pesquisas de campo. Conduzimos um extenso levantamento de sinal em NTR para evidências da presença de tigre tais como pugmarks, marcas de arranhões e fezes. Foram registrados coordenadas GPS de sinais de tigre, bem como locais adequados para armadilhas fotográficas. Após a conclusão da pesquisa, os dados foram transferidos para QGIS usando ferramentas GPS para posterior processamento e para finalizar locais de armadilha fotográfica. Um arquivo contendo os sinais de tigre e locais  prováveis das armadilhas fotográfica estava preparado.

<figure>
<img src="../images/india_assam3.png" alt="india_assam3.png" />
<figcaption>Distribuição por bloco dos locais das armadilhas fotográficas e atribuição de armadilhas fotográficas a diferentes acampamentos florestais usando polígonos de Voronoi &amp; distância do hub.</figcaption>
</figure>

Em seguida, preparamos a camada de grade de 4 km quadrados usando o complemento mmqgis. O arquivo shape contendo os resultados do levantamento de vestígios foi sobreposto na grade de 4 km para visualizar a distribuição das armadilhas fotográficas na NTR. A opção de matriz de distância nas ferramentas de análise vetorial foi bastante útil para determinar a distância entre câmeras. Os locais de câmera com distância inferior a 1,8 km entre si foram removidos para cumprir o protocolo de monitoramento. Devido à falta de câmeras suficientes para monitorar toda a área da reserva de uma só vez, decidimos dividir a área da reserva em 2 blocos de 100 km quadrados cada. Os limites desses blocos foram digitalizados e salvos como arquivos shape separados para ambos os blocos. Usando o complemento de composição RGB, foi criada uma composição falsa cor da reserva e o arquivo shape do levantamento de vestígios foi sobreposto para avaliar os tipos de habitat utilizados pelo tigre. Durante o período de estudo, as armadilhas fotográficas devem ser monitoradas intensivamente pela equipe de campo. Para garantir o funcionamento tranquilo do processo de monitoramento, usamos o recurso de polígono de Voronoi das ferramentas de geometria e a distância do hub do complemento mmqgis para planejar os requisitos logísticos. As coordenadas geográficas das armadilhas fotográficas são necessárias para estimar a densidade de tigres e a modelagem de ocupação de outras espécies. Esses detalhes de coordenadas foram facilmente gerados a partir dos arquivos shape das armadilhas fotográficas usando o recurso "Exportar/adicionar colunas de geometria" das ferramentas de Geometria vetorial.

<figure>
<img src="../images/india_assam4.png" class="align-right" alt="india_assam4.png" />
<figcaption>Grades de levantamento com presença de tigre</figcaption>
</figure>

## Conclusão
Pela primeira vez na história desta pequena reserva de tigres do Nordeste da Índia, foi possível monitorar tigres usando armadilhas fotográficas principalmente por causa do QGIS. Os resultados deste exercício de monitoramento indicam a presença de 8 a 15 tigres nesta paisagem. Além dos tigres, várias espécies difíceis de encontrar também foram documentadas fotograficamente. Além do monitoramento de tigres, também estamos usando o QGIS para atividades como planejamento de trabalhos de gestão de habitat, revisão de cronogramas de patrulhamento e criação de mapas para visitantes. A interface amigável, recursos ricos, documentação detalhada, suporte online e a filosofia de código aberto/livre são algumas das qualidades do QGIS que nos fizeram escolhê-lo em detrimento de outros softwares proprietários. Acreditamos que o QGIS tem um enorme potencial para capacitar indivíduos e instituições envolvidos na conservação da vida selvagem ameaçada de extinção no mundo em desenvolvimento, oferecendo tecnologia SIG a pouco ou nenhum custo.
## Autor
<figure>
<img src="../images/india_assamaut.png" class="align-left" height="200" alt="india_assamaut.png" />
<figcaption>Rajendra Garawad</figcaption>
</figure>

Este artigo foi contribuído pelo Rajendra G. Garawad em Março de 2013. Ele é Director de campo da Reserva de Tigres em Nameri, Assam, Índia. Possui um Mestrado em Ciências Florestais e Conservação & Ordenamento do Território.

{{<content-end >}}
