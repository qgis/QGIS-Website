---
author: Radoslaw Guzinski
categories:
- Estudos de caso
date: '2015-04-01'
description: Enabling the Use of Earth Observation Data for Integrated Water Resource
  Management in Africa
draft: 'true'
heroImage: ''
tags:
- água
- estudo-de-caso
- mostruário
thumbnail: wois.png
title: Water Observation and Information System
type: showcase/case-studies

---
{{<content-start classes="notification is-light" >}}

O Sistema de Observação e Informação da Água (WOIS) é uma ferramenta de software de código aberto para monitorar, avaliar e inventariar recursos hídricos de maneira econômica usando dados de Observação da Terra (EO). O WOIS foi desenvolvido no âmbito do projeto TIGER-NET, que é um componente principal da iniciativa TIGER da Agência Espacial Europeia (ESA) e cujo principal objetivo é apoiar a capacidade de observação da Terra africana para o monitoramento de recursos hídricos. O TIGER-NET visa apoiar a avaliação baseada em satélite e o monitoramento de recursos hídricos desde bacias hidrográficas até níveis de bacias transfronteiriças, através do fornecimento de um pacote de software gratuito e poderoso, com capacitação associada, às autoridades africanas.
## Descrição do Sistema
O WOIS pode ser visto como um sistema multipropósito que consiste em um banco de dados espacial, facilidades para extração e processamento de dados de EO, e ferramentas integrativas e modelos voltados para o suporte à decisão, p.ex., modelagem hidrológica e ferramentas de visualização e análise embutidas em GIS. O WOIS é projetado em torno do QGIS, que atua como a interface gráfica do usuário (GUI) de front-end. O QGIS foi escolhido como a plataforma integradora central devido à sua GUI clara e acessível, forte comunidade de desenvolvimento, facilidade de implementação de funcionalidades adicionais por meio de complementos em Python e seu alto nível de interoperabilidade com os principais formatos de dados GIS através do uso da biblioteca Geospatial Data Abstraction Library (GDAL/OGR).

Além disso, a caixa de ferramentas de processamento integrada, anteriormente conhecida como SEXTANTE, traz a capacidade de incorporar facilmente algoritmos de geoprocessamento de vários aplicativos no QGIS. Ela atua como um repositório conjunto para uma ampla gama de algoritmos, alguns nativos do QGIS e outros importados de aplicativos externos, como o GRASS GIS ou a Orfeo Toolbox. O suporte para algoritmos do software BEAM, NEST e Sentinel-1 Toolbox da ESA e para a configuração e execução de modelos hidrológicos baseados em SWAT foi adicionado à caixa de ferramentas de processamento durante o desenvolvimento do WOIS. A caixa de ferramentas também permite a fácil incorporação de scripts personalizados em R e Python. As entradas e saídas dos algoritmos da caixa de ferramentas de processamento podem ser avaliadas com os recursos do QGIS de E/S de dados, renderização ou criação de mapas.

Uma das principais vantagens da caixa de ferramentas de processamento é a habilidade de usar perfeitamente funcionalidades de diferentes provedores de algoritmos de processamento e análise de dados. Isso pode ser usado para criar modelos automáticos para processamento e, através de um plugin QGIS desenvolvido durante o projeto TIGER-NET, para combinar sequencialmente algoritmos de diferentes fornecedores em cadeias de processamento baseadas em assistentes. Esta funcionalidade foi usada para criar uma biblioteca de fluxos de trabalho padronizados (com instruções) para executar tarefas comuns, mas complexas, relacionados à análise de dados EO dentro do gerenciamento de recursos hídricos.

![The WOIS graphical user interface, including the embedded workflow library (center) and wizard-based processing workflow (right)](africa_tiger1.jpg)

O uso operacional e prático do WOIS para apoiar o gerenciamento integrado dos recursos hídricos na África tem sido demonstrada através de uma série de casos de demonstração específica de usuários, abrangendo uma vasta gama de temas e produtos de informação. Estes incluem: a qualidade da água do lago; monitoramento de inundações; degradação da terra e caracterização da cobertura da terra; mapeamento dos corpos de água e modelagem hidrológica. Os casos de demonstração tem várias etapas. Em primeiro lugar, fluxos de trabalho de processamento end-to-end personalizados são desenvolvidos para os produtos e aplicações solicitados. Esses fluxos de trabalho são posteriormente utilizados para a derivação de produtos em áreas significativas e períodos de tempo, tal como solicitado pelos usuários. Na etapa final, os fluxos de trabalho (ou seja, sua estabilidade / desempenho e facilidade de uso), bem como os resultados de produtos estão sendo avaliadas num diálogo estreito com os usuários.

![Sentinel-1 flood monitoring of Caprivi flood plain, Namibia.](africa_tiger2.jpg)
## Conclusão
O desenvolvimento do WOIS representa um exemplo bem-sucedido de um modelo orientado para o usuário e de desenvolvimento colaborativo, onde funcionalidades foram concebidas, desenvolvidas e avaliadas através de casos designados pelo usuário, a fim de demonstrar o real impacto do sistema na melhoria do gerenciamento da água e os planos de gerenciamento dos recursos hídricos integrados. O WOIS já está implementado em principais autoridades das bacias hidrográficas Africana, vários ministérios e agências africanas, bem como em pesquisa e organizações humanitárias. Portanto, continuará o desenvolvimento em razão da necessidade contínua dos usuários para novas funcionalidades e melhorias funcionais e devido a melhorias gerais de software, algoritmos e métodos.

Um foco particular será garantir o apoio e implementação da capacidade de processamento para o novo sistema de satélites Sentinela, integrando as ESA Sentinel toolboxes em WOIS e desenvolvimento de fluxos de trabalho de produção dedicados. A próxima versão do WOIS (feito na segunda quinzena de abril de 2015) já irá incorporar o Sentinel-1 Toolbox e uma série de fluxos de trabalho utilizando este novo conjunto de dados de radar para monitoramento de inundação, mapemanento corpo d'água, etc. Isso vai transformar WOIS em um sistema completo de monitorização operacional. Através disposição deste sistema de licença livre, poderoso e extensível,  por meio de capacitação contínua e esforços de treinamento, o sucesso do projeto se desenvolve na construção básica de uma extensão, ou seja, roll-out para outros países e regiões da África e muito mais.
## Referências
- Bauer-Gottwein, P., Jensen, IH, Guzinski, R., Bredtoft, GKT, Hansen, S., & Michailovsky, CI (2015). Previsão Operacional de vazão do riol nas bacias mal calibrados: estudo de caso da bacia do rio Kavango. Sistema de Ciência da Terra e Hidrologiacia, 19 (3), 1469-1485.
- Guzinski, R .; Kass, S .; Huber, S .; Bauer-Gottwein, P .; Jensen, I.H .; Naeimi, V .; Doubkova, M .; Walli, A .; Tottrup, C. Permitindo o Uso de Dados de Observação da Terra para o Gerenciamento Integrado dos Recursos Hídricos na África com a observação de Água e Sistema de Informação. Remote Sens. 2014, 6, 7819-7839.
- Walli, A., Tottrup, C., Naeimi, V., Bauer-Gottwein, P., Bila, M., Mufeti, P., Tumbulto, J.W., Rajah, C., Moloele, L.S. & Koetz, B. "TIGER-NET---Enabling an earth observation capacity for integrated water resource management in Africa," presented at the ESA Living Planet Symp., Edinburgh, U.K., Sep. 11--13, 2013.

## Links
- Mais informações sobre o software WOIS e o projeto TIGER-NET podem ser encontradas no site do projeto: www.tiger-net.org
- Mais informações sobre a iniciativa TIGER da ESA podem ser encontradas no site da iniciativa: <http://www.tiger.esa.int/> O WOIS está disponível para download (após o registro) no site da TIGER (<http://www.tiger.esa.int/page_eoservices_wois.php>) com o código-fonte dos complementos, scripts, modelos e fluxos de trabalho desenvolvidos disponíveis na página do GitHub do projeto (<https://github.com/TIGER-NET>)
- Mais informações sobre os novos satélites Sentinel podem ser encontradas no site da ESA: <http://www.esa.int/Our_Activities/Observing_the_Earth/Copernicus/Overview4>

### Autor
Este artigo foi contribuído por Radoslaw Guzinski (desenvolvedor de software WOIS) com contribuições das equipes técnicas do TIGER-NET na DHI-GRAS (www.dhi-gras.com), GeoVille (www.geoville.com), das universidades técnicas em Viena (<http://rs.geo.tuwien.ac.at/>) e Copenhague (<http://www.env.dtu.dk/>), bem como da Agência Espacial Europeia (www.esa.int).

{{<content-end >}}
