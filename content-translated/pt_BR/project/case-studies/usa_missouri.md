---
HasBanner: false
archived: true
date: 2013-02-01
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/usa_missouri1.png
title: QGIS Regisros históricos de Mapas de herpetofauna (em Missouri, EUA).
type: case-study

---
{{<content-start >}}
# QGIS Regisros históricos de Mapas de herpetofauna (em Missouri, EUA).
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de fevereiro de 2013</span>
</p>

O Projeto do Atlas Herpetológico do Missouri (MOHAP) foi iniciado em 1997 como resultado do desejo de obter e atualizar facilmente mapas detalhados de distribuição de anfíbios e répteis do Missouri (Estados Unidos da América). Um banco de dados foi estabelecido para armazenar todas as localidades válidas, incluindo registros publicados em fontes de literatura histórica e espécimes comprovados de museus. A partir do banco de dados, uma série de mapas pode ser produzida representando tanto registros de localidades quanto \"registros de condados\" para cada espécie.

O MOHAP hospeda um website em <http://atlas.moherp.org/> que descreve o projeto em detalhes e exibe uma variedade de mapas estáticos, todos produzidos pelo QGIS. Um atlas, publicado como um PDF para download, é lançado periodicamente como uma publicação gratuita no espírito de acesso aberto à pesquisa científica (Daniel, R.E. and B.S. Edmond. 2012. Atlas of Missouri Amphibians and Reptiles for 2011. \<<http://atlas.moherp.org/pubs/atlas11.pdf>\>). Os mapas publicados são usados por biólogos de campo, gestores de terras e outros para entender melhor a distribuição das espécies no Missouri.

Em fevereiro de 2013, o banco de dados do MOHAP continha 31.495 entradas representando os espécimes abrigados em 34 coleções de museus e citados em 32 fontes de literatura histórica; 5.118 registros de condados documentados; 6.884 localidades únicas; e 12.866 combinações únicas de espécies / localidade. A herpetofauna do estado consiste em 113 espécies.
## Gerar e Exportar Mapas Estáticos
O processo de criação de mapas com QGIS começa com dados armazenados em várias tabelas do PostgreSQL, habilitadas espacialmente com PostGIS. Porque os mapas são estáticos e finalmente destinados tanto para a web ou um atlas impresso, estes são gerados automaticamente para cada espécie, utilizando um módulo QGIS Python personalizado (Figuras 1,2).

<figure>
<img src="../images/usa_missouri1.png" class="align-right" alt="usa_missouri1.png" />
<figcaption>Interface de usuário de geração e exportação de mapas personalizados, os mapas são gerados e exportados em um processo em lote.</figcaption>
</figure>

Os mapas finais de espécies têm uma aparência limpa e profissional (Figura 3). Para entender melhor a distribuição das espécies, uma série de mapas base também é criada e rotulada (Figura 4). Devido à maneira como os estilos são gerenciados dentro de cada camada de dados, as camadas do mapa base também podem ser incorporadas em um conjunto de mapas de espécies com pouco esforço extra.

<figure>
<img src="../images/usa_missouri2.png" class="align-right" alt="usa_missouri2.png" />
<figcaption>Os mapas são exibidos como imagens estáticas.</figcaption>
</figure>

<figure>
<img src="../images/usa_missouri3.png" class="align-right" alt="usa_missouri3.png" />
<figcaption>Mapa de Ecorregião de Nível III rotulado para o Missouri e estados vizinhos.</figcaption>
</figure>

## Conclusões
No início do projeto MOHAP, várias ferramentas comerciais proprietárias foram usadas para armazenar e processar dados e produzir mapas para publicação. A partir de 2007, nos dispomos a mover todos os aspectos do projeto de software código aberto. QGIS, junto com PHP, PostgreSQL, PostGIS, Python, e ReportLab, formam a chave de código aberto para MOHAP, permitindo efetivamente o projeto e todos os dados existentes de embaraços de software proprietário.

QGIS contém suporte nativo para PostGIS e uma arquitetura de plugins Python, que foram essenciais na criação de geração e exportação automática de mapas. A extensa documentação de API foi utilizada juntamente com o desenvolvedor do plugin como um livro de receitas para criar exatamente o que precisávamos para a automação. O apoio da comunidade também é muito bom e inclui uma enorme variedade de plugins compartilhados construídos e pronto para usar.

Apesar de usarmos QGIS em uma maneira pequena e específica, as suas capacidades e extensibilidade usando Python é mais do que suficiente para lidar com projetos maiores e mais complexos.
## Autor
<figure>
<img src="../images/usa_missouriaut.jpg" class="align-left" height="200" alt="usa_missouriaut.jpg" />
<figcaption>Brian Edmond</figcaption>
</figure>

Este artigo foi escrito por Brian Edmond em fevereiro de 2013. Ele é analista sênior de sistemas em serviços de informática na Universidade Estadual do Missouri. É bacharel em Biologia da Vida Silvestre pela Universidade do Missouri e passou sua carreira na zona de integração entre biologia e tecnologia.

{{<content-end >}}
