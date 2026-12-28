---
HasBanner: false
draft: false
releaseDate: '2022-06-17'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.26
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.26{#changelog326 }
![image1](images/projects/916ce336f8f5939eb158506ea38290af6f1ce0f0.png)

Data de lançamento: 2022-06-17

O lançamento repleto de recursos do QGIS 3.26 Buenos Aires inclui um vasto número de melhorias em uma série de funcionalidades centrais avançadas. Isso inclui inúmeras melhorias nos recursos 3D, ferramentas aprimoradas para nuvens de pontos e a introdução de uma nova estrutura de plotagem de perfil para a criação de seções transversais e perfis de elevação. O melhor de tudo é que a nova estrutura de plotagem usa os recursos nativos de renderização do QGIS e vem com toda a estilização, simbologia e propriedades orientadas a dados que todos nós conhecemos e amamos embutidas!

Para um tour rápido por todas as novas funcionalidades introduzidas, você pode assistir ao vídeo de destaques no YouTube em <https://youtu.be/pZmrw_zR7sA>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/pZmrw_zR7sA" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

A comunidade QGIS também tem estado ativa em várias campanhas de financiamento coletivo, [eventos de Dia Aberto](https://github.com/qgis/QGIS/wiki#qgis-open-day), e o crescimento do [Ecossistema STAC](https://medium.com/radiant-earth-insights/stac-updates-february-2022-e02a194861e) levou a iniciativas de colaboração interagências que incluem resultados como o [Complemento QGIS do Navegador STAC](https://stac-utils.github.io/qgis-stac-plugin/), que torna quase trivial produzir [Mosaicos Raster](https://www.youtube.com/watch?v=se2Xd7CKhHg) a partir de dados de Observação da Terra usando Código Aberto e Dados Abertos. Há também um novo [painel de análise online](https://blog.qgis.org/2022/06/16/qgis-userbase-analytics/) que coleta informações do Feed do QGIS na tentativa de mostrar como e onde o QGIS está sendo usado, fornecendo informações valiosas aos desenvolvedores e à comunidade QGIS.

Gostaríamos também de estender um grande agradecimento aos desenvolvedores, documentadores, testadores e às muitas pessoas que voluntariam seu tempo e esforço (ou financiam pessoas para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, visite [QGIS.ORG](https://qgis.org) e dê uma ajuda!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras, grandes e pequenas, para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, visite nossa página de membros mantenedores para obter detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar os esforços de correção de bugs. Uma lista completa dos patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" >}}

O QGIS é um software livre e você não tem obrigação de pagar nada para usá-lo - de fato, queremos incentivar pessoas de todos os lugares a usá-lo, independentemente de sua situação financeira ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Mudanças Incompatíveis
### Recurso: Suporte a DB2 Removido
O provedor DB2 foi marcado como obsoleto e oculto da interface de usuário do QGIS por vários lançamentos. Como nenhum mantenedor se apresentou para apoiar a manutenção deste provedor de dados, ele foi removido e não estará mais disponível para uso no QGIS.
## Ferramentas de mapa
### Recurso: Seleção de todas as feições por valor de atributo a partir do painel Identificar Resultados
A ferramenta de resultados de identificação agora fornece uma opção disponível no menu de contexto do valor de um campo de atributo que permite a seleção rápida de todas as feições nessa camada com valores correspondentes a serem selecionados.

![image3](images/entries/d2f2d4bf5b05b7e21aa6ff0957ad8be8ccda082f.gif)

Este recurso foi financiado por [Camptocamp](https://www.camptocamp.com)

Este recurso foi desenvolvido por [Ismail Sunni](https://github.com/ismailsunni)
## Interfaçe de usuário
### Recurso: Ordenação de coordenadas de acordo com o SRC
O QGIS agora usará a ordenação correta de coordenadas para o SRC do projeto ao exibir coordenadas na barra de status (e nos resultados da identificação). Uma configuração foi adicionada nas propriedades do projeto para permitir que os usuários substituam isso por uma ordenação específica de coordenadas, se desejado (x/y ou y/x).

Especificamente, isso significa que projetos em SRC geográfico como EPSG:4326 agora mostrarão coordenadas na ordem latitude/longitude em vez de longitude/latitude (a menos que o SRC específico tenha uma ordenação nativa diferente).

![image4](images/entries/7dada94231069c7f647d9a4a239d57506ad14bfd.gif)

Este recurso foi financiado pela SevenCs GmbH

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Selecionar feições a partir de símbolos baseados em expressão
Uma ação \"Selecionar Feições\" foi adicionada ao menu de contexto do botão direito em símbolos de classes de legenda. Isso permite selecionar rapidamente todas as feições em uma camada que correspondem à classe de símbolo associada em renderizadores categorizados, graduados e baseados em regras.

![image5](images/entries/965a5e626ced053fd00fc33288c17330b7f920a0.gif)

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Copiar valor da expressão de pré-visualização para a área de transferência
Um novo botão foi adicionado à interface do construtor de expressões, o qual permite copiar o valor do campo de pré-visualização de expressão para a área de transferência.

![image6](images/entries/0ecfdc2b0f6dae82ab5650f4d1d97d37df33aee4.gif)

Este recurso foi financiado por [Camptocamp](https://www.camptocamp.com/)

Este recurso foi desenvolvido por [Ismail Sunni](https://github.com/ismailsunni)
### Recurso: Opção para sincronizar o painel de estatísticas com a seleção de camadas
Uma caixa de seleção \"Manter sincronizado com a TOC\" foi adicionada ao painel de estatísticas, permitindo que ele se sincronize automaticamente com a lista de camadas da tabela de conteúdos, garantindo que a camada ativa seja selecionada para as estatísticas computadas exibidas no painel.

A expressão definida mais recentemente usada para definir o cálculo de estatísticas em uma camada será retida para cada camada de forma independente.

![image7](images/entries/0075fa6cc3b8410072eeec8bb43ac4cef4c38e61.webp)

Este recurso foi desenvolvido por [Jacky Volpes](https://github.com/Djedouas)
### Recurso: Implementar a ação da roda de rolagem do mouse para botões de cor e símbolo
Acionar uma ação com a roda do mouse ao passar o cursor sobre camadas de símbolos agora ajustará automaticamente um dos atributos de estilo, tornando mais eficiente o ajuste de regras de simbologia comuns. Esse recurso afeta diferentes estilos de símbolo de várias maneiras, dependendo do controle de interface selecionado.
- Para símbolos de marcador, o tamanho do marcador aumenta / diminui
- Para símbolos de linha, a largura da linha aumenta / diminui

Além disso, ao acionar uma ação com a roda do mouse ao passar o cursor sobre um símbolo de cor, a opacidade da cor aumentará / diminuirá.

![image8](images/entries/ab668355973259b389bd2623c4b1ba01b5e8f237.gif)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
## Acessibilidade
### Recurso: Rolagem horizontal da tabela com Shift+roda
As tabelas de atributos agora podem ser rolando horizontalmente usando a combinação de teclas Shift + Roda do mouse, alterando a operação padrão de rolagem vertical.

Isso corresponde ao comportamento exibido pelo LibreOffice e fornece uma maneira conveniente de rolar tabelas horizontalmente de forma rápida quando um mouse não possui uma roda de rolagem horizontal dedicada.

![image9](images/entries/7bf2a8d0d0500149ed7b1cb5edb22b8cd6258c86.gif)

Este recurso foi financiado pela Cidade de Canning

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
## Simbologia
### Recurso: Novo tipo de símbolo \"Marcador Animado\"
Um novo tipo de símbolo de marcador permite que pontos sejam renderizados usando um marcador animado, originado de uma animação gif, webp ou mng animada. Opções estão presentes para arquivo de marcador, tamanho, ângulo e taxa de quadros.

Existem duas maneiras pelas quais os símbolos animados são tratados.
- Se o mapa NÃO for considerado uma animação (ex.: um projeto QGIS normal), o quadro a ser renderizado será baseado apenas no carimbo de data/hora atual.
- Se o mapa em si for considerado uma animação, o quadro renderizado para o marcador animado será baseado no quadro de animação do mapa e na taxa de quadros. Este é o caso quando o controlador temporal está definido para o modo Animação. Nesse caso, os marcadores animados seguirão a animação do controlador temporal, p.ex., pausando quando a animação estiver pausada, avançando quadros com a animação, etc. Este modo também se aplica ao exportar uma animação a partir do controlador temporal e é usado quando um complemento define especificamente as propriedades de taxa de quadros e quadro atual.

![image10](images/entries/e5330839c8c13220ccbbb2ea1c5fc556548a21be.gif)

Este recurso foi financiado por [North Road Consulting](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Permitir que qualquer símbolo seja um símbolo animado
Os usuários agora podem indicar que um símbolo deve ser tratado como um símbolo animado, por meio da nova opção \"Configurações de Animação\" no menu Avançado do elemento de símbolo.

Este painel de configurações permite aos usuários ativar a animação para o símbolo e definir uma taxa de quadros específica na qual o símbolo deve ser redesenhado. Quando ativada, a variável \@symbol_frame pode ser usada em qualquer propriedade definida por dados de símbolo para animar essa propriedade.

Por exemplo, definir a rotação do símbolo para a seguinte expressão definida por dados fará com que o símbolo gire ao longo do tempo, com a velocidade de rotação ditada pela taxa de atualização do símbolo.

    @symbol_frame % 360
    
![image11](images/entries/c5c8938147137d9264d57a56c00548cc535cdaa2.gif)

Este recurso foi financiado por [North Road Consulting](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Adicionar um novo método de classificação para \"Intervalo fixo\"
Permite que os usuários criem quebras graduadas usando uma largura de intervalo específica para classes (em vez do número total de classes).

![image13](images/entries/5f4efe2866e8ba166c3948fb22946ec1ed3fa02b.gif)

Este recurso foi financiado por [SLYR](https://north-road.com/slyr/)

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Painel de padrão de tracejado personalizado mostra o comprimento total do padrão
O painel de padrão de tracejado personalizado agora exibe o comprimento total do padrão de tracejado, aprimorando a capacidade dos usuários de corresponder o comprimento geral do padrão com tamanhos de outras partes de um símbolo.

![image14](images/entries/201cc3be8689d55102c675c4af0ffdf4204c2a2b.webp)

Este recurso foi financiado por [North Road Consulting](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Selecionar categorias de estilo ao armazenar estilos no banco de dados
O QGIS oferece suporte ao armazenamento de estilos de camada no banco de dados de origem ou no banco de dados de estilo local. O QGIS oferece então a capacidade de usar esses estilos como o estilo padrão para uma camada, ou fornecer acesso ao estilo por meio do gerenciador de estilos.

Em versões anteriores do QGIS, esse processo armazenava todas as categorias de estilo disponíveis no banco de dados; no entanto, a nova funcionalidade permite que os usuários selecionem quais categorias de estilo específicas devem ser armazenadas, fornecendo um nível semelhante de flexibilidade para armazenar estilos em fontes de banco de dados que antes estava disponível apenas para os formatos de estilo QML e SLD.

![image15](images/entries/0bd238b2326485fe91d8dd6f2aa8956e5534a5e3.webp)

Este recurso foi desenvolvido por [Jacky Volpes](https://github.com/Djedouas)
## Rótulo
### Recurso: Permitir controle definido por dados sobre o tipo de âncora de linha
Permite controle definido por dados sobre se o tipo de ancoragem \'dica\' ou \'restrito\' é usado.

Este recurso foi financiado pela Cidade de Freiburg im Breisgau

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Controlar a posição da âncora da etiqueta em relação à posição do texto
Um controle agora é fornecido para definir qual parte do texto (início, meio ou fim) das etiquetas de linha corresponde à posição da âncora definida na colocação da etiqueta. Isso permite uma colocação mais precisa de etiquetas de acordo com requisitos específicos, como alinhar o final do texto de uma etiqueta com um ponto específico em uma feição de linha.

Em versões anteriores do QGIS, as etiquetas eram sempre centralizadas sobre a posição da âncora das linhas, a menos que fosse uma etiqueta curva, que usava o início da etiqueta para determinar a orientação da âncora.

Uma nova opção para \"Seguir colocação\" também foi adicionada, o que significa que a âncora do texto dependerá da configuração de colocação ao longo da linha. Este controle tenta determinar a opção de alinhamento apropriada automaticamente de acordo com a colocação da etiqueta na feição e exibe os seguintes comportamentos:
- Para etiquetas ancoradas perto do início da linha (0-25%), a colocação da âncora será o **início** do texto da etiqueta
- Para etiquetas ancoradas perto do final da linha (75-100%), a colocação da âncora será o **fim** do texto da etiqueta
- Para colocações de âncora entre 25 e 75%, a colocação da âncora será o **centro** do texto da etiqueta

Este recurso foi financiado pela Cidade de Freiburg im Breisgau

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com/slyr/)
### Recurso: Mover interativamente etiquetas de linha curvas ao longo de suas feições de linha
A colocação do texto da etiqueta curva agora pode ser manipulada usando a ferramenta interativa \"Mover Etiquetas\".

![image16](images/entries/31ad531d280be178c752850a8860a95f2b8c3bf2.gif)

Este recurso foi financiado pela Cidade de Freiburg im Breisgau

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Renderização
### Recurso: Reamostragem do provedor WMS
Após a capacidade do QGIS 3.24 de converter blocos raster WMS em dados de elevação, o QGIS foi aprimorado para incluir vários métodos de reamostragem para reduzir artefatos de renderização em fontes MDE WMS, como a pixelização encontrada na renderização de relevo sombreado.

![image17](images/entries/60b9ae3354e9c6e2086986aee3b0828dc738187f.gif)

Este recurso foi financiado por [Maptiler](https://www.maptiler.com/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Recurso: Vetorização de máscara seletiva
O QGIS introduziu um recurso de mascaramento seletivo na [versão 3.12](https://changelog.qgis.org/en/qgis/version/3.12/#selective-masking), no entanto, a implementação dependia da rasterização dos produtos do mapa e tornava o recurso inadequado para alguns trabalhos cartográficos.

Esse recurso tão aguardado implementa o mascaramento seletivo de uma maneira que vetoriza feições mascaradas ou recortadas apropriadas sempre que possível, permitindo saídas vetoriais de alta qualidade para mapas em SVG e PDF que utilizam os recursos de mascaramento do QGIS.

Isso é implementado em consonância com a [QEP 186](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/186).

![image18](images/entries/c717fac5bdd68a9f803738c77a5637fc070823e0.webp)

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
## Feições 3D
### Recurso: Suporte à transparência para o material Phong 3D
Fornece suporte para renderizar objetos semitransparentes em 3D. Um controle deslizante de opacidade é fornecido para o elemento de material phong, que tem como padrão 100% (totalmente opaco).

![image19](images/entries/38a2c9b60971a3056d2749373b2153e59eb0b3e1.webp)

Este recurso foi financiado pelo [grupo de usuários do QGIS da Suécia.](https://www.qgis.se/)

Este recurso foi desenvolvido pela [Lutra Consulting (Nedjima Belgacem)](http://www.lutraconsulting.co.uk)
### Recurso: Mapas 3D herdam configurações de terreno do projeto
Quando um novo mapa 3D é criado no projeto, ele usará por padrão as mesmas configurações de terreno definidas para o projeto. Isso facilita a criação e a exclusão de mapas 3D, sem a necessidade de reconfigurar suas definições de terreno a cada vez.

Este recurso foi financiado pelo [financiamento coletivo para melhorias em rasters e nuvens de pontos](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Sincronização de navegação 2D e 3D
Uma nova configuração \"Sincronização de navegação\" para quadros de mapas 3D oferece a capacidade de sincronizar automaticamente a extensão da tela do mapa principal 2D e a viewport 3D com base em várias opções de navegação.
- Opção 1: Sempre que a câmera for movida na visão 3D, a extensão da tela do mapa principal (2D) será definida para a área visualizada
- Opção 2: Cada alteração de posição na tela do mapa principal (2D) fará com que a orientação da câmera 3D seja deslocada para visualizar aproximadamente a mesma extensão a partir do topo (posição de visão Nadir)
- Opção 3: Uma área trapezoidal representando o campo de visão do quadro do mapa 3D será desenhada na tela do mapa principal (2D)

Ações também estão disponíveis para ativar e desativar rapidamente essas opções.

![image20](images/entries/9438a5861c6891d7123bdba4918fd4cd9da82343.webp)

Este recurso foi financiado pelo [financiamento coletivo para melhorias em rasters e nuvens de pontos](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Este recurso foi desenvolvido pela [Lutra Consulting (Nedjima Belgacem)](http://www.lutraconsulting.co.uk)
### Recurso: Eixo 3D no visualizador de mapas 3D
Uma anotação de eixo 3D foi adicionada ao visualizador de mapas 3D, permitindo que os usuários orientem melhor sua visualização com seus dados.

Isso inclui vários controles e opções adicionais para:
- Exibir o eixo para X/Y/Z ou usar Norte/Leste/Sul/Oeste com base no sistema de referência de coordenadas (SRC) do quadro
- Exibir um cubo rotulado nas faces em vez das tradicionais setas de eixo

![image21](images/entries/bc7d732eed29aa4c9cd5a3888d2b80262960f41a.gif)

Este recurso foi desenvolvido por [benoitdm-oslandia](https://github.com/benoitdm-oslandia)
## Nuvens de pontos
### Recurso: Triangulação de nuvem de pontos em visualizações 3D
O QGIS agora pode renderizar camadas de nuvem de pontos na visão 3D como uma superfície sólida, obtida por triangulação 2.5D.

A triangulação é configurada usando uma caixa de seleção nas opções de estilização 3D, e as opções de configuração permitem a exclusão de triângulos que ultrapassam os limites definidos pelo usuário para largura ou altura.

Esta triangulação está disponível para todos os estilos de renderizador de nuvem de pontos 3D, incluindo cor única, gradiente de cor, classificação e RGB.

![image22](images/entries/4b103066398ae065f4e3eb1e898356fceda8ef1d.webp)

Este recurso foi desenvolvido por [Vincent Cloarec](https://github.com/vcloarec)
### Recurso: Suporte a nuvens de pontos otimizadas para nuvem (COPC)
O QGIS agora oferece suporte para leitura de nuvens de pontos otimizadas para nuvem (COPC) a partir de fontes de dados locais e remotas.

Para mais informações sobre o formato COPC, visite <https://copc.io/>.

Este recurso foi financiado pelo [financiamento coletivo para melhorias em rasters e nuvens de pontos](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Este recurso foi desenvolvido pela [Lutra Consulting (Nedjima Belgacem)](https://www.lutraconsulting.co.uk/)
### Recurso: Filtragem de nuvem de pontos
O suporte à filtragem foi adicionado para camadas de nuvem de pontos, incluindo uma ferramenta de consulta gráfica. Usando expressões de filtro, os pontos de nuvem de pontos em telas 2D e 3D podem ser exibidos condicionalmente com base em atributos xyz e/ou LAS.

![image23](images/entries/a86ac2e8e5f5f1dbdc9630e2b71d4e62686362d9.webp)

Este recurso foi financiado pelo [financiamento coletivo para melhorias em rasters e nuvens de pontos](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Este recurso foi desenvolvido pela [Lutra Consulting (Stefanos Natsis)](http://www.lutraconsulting.co.uk)
### Recurso: Sincronização de estilo de nuvem de pontos
Um novo estilo \"Seguir renderizador 2D\" para simbologia de nuvem de pontos 3D permite que o símbolo 3D de uma camada de nuvem de pontos seja mantido em sincronia com sua contraparte 2D. Quaisquer alterações na simbologia 2D serão aplicadas automaticamente à simbologia 3D.

![image12](images/entries/9fde94a418b67018b72ad7d0e71c01cf9bc19afa.webp)

Este recurso foi financiado pelo [financiamento coletivo para melhorias em rasters e nuvens de pontos](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Este recurso foi desenvolvido pela [Lutra Consulting (Stefanos Natsis)](http://www.lutraconsulting.co.uk)
### Recurso: Melhorias no renderizador classificado
O renderizador classificado para nuvens de pontos foi aprimorado para:
- Mostrar apenas as classes presentes no conjunto de dados (em vez da lista codificada estaticamente) e mostrar também classes não padronizadas
- Mostrar a porcentagem de pontos para cada classe
- Funcionar também para outros atributos (número do retorno, número de retornos, origem do ponto e algumas outras classes)

![image55](images/entries/74d4c97f9c4d402e928893c88f331e9.webp)

Este recurso foi financiado pelo [financiamento coletivo para melhorias em rasters e nuvens de pontos](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Este recurso foi desenvolvido pela [Lutra Consulting (Stefanos Natsis)](http://www.lutraconsulting.co.uk)
## Layouts de Impressão
### Recurso: Aplicar configurações de fonte da estilização condicional da camada às tabelas de atributos do layout
Anteriormente, apenas as configurações de cor da fonte e cor de fundo das regras de estilização condicional eram aplicadas às tabelas de atributos nos layouts. Configurações de estilo adicionais, como família de fontes, negrito, itálico, tachado e sublinhado, agora são aplicadas a partir de regras condicionais.

![image24](images/entries/a15e95f80ef5f86dd2de37e4e1642984db89f8a9.gif)

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Substituições definidas por dados na barra de escala
Adiciona substituições definidas por dados ao item de layout da barra de escala. Esse recurso é útil ao gerar um atlas em que a feição do atlas contém a escala como um campo. O mapa pode ser controlado por esse valor, mas a barra de escala não. Isso implementa o #48084, permitindo que as propriedades da barra de escala sejam controladas por dados da feição do atlas.

![image56](images/entries/d3e680f3e4facc9078e4755045152d57f7dc680f.webp)

Este recurso foi desenvolvido por [Ethan Snyder](https://github.com/esnyder-rve)
## Expressões
### Recurso: Operadores Between/Not between
O QGIS agora inclui suporte para os operadores `BETWEEN` e `NOT BETWEEN` semelhantes ao SQL em cláusulas de expressão.

![image25](images/entries/01fbc5c6454d48b126daa9597332ca8e94811608.gif)

Este recurso foi financiado por Kanton Solothurn

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Variável pai estática em funções de expressão de agregação
Nas versões anteriores do QGIS, as expressões de agregação não passavam os parâmetros do objeto pai como variáveis estáticas, impedindo que fossem executadas pelo provedor de dados (p.ex., PostgreSQL). Essa alteração resultará em aumentos significativos de desempenho para várias expressões de agregação. Por exemplo, na expressão de agregação:

`IF(aggregate(layer:='parks',aggregate:='count', expression:= 't_id', filter:=intersects( $geometry, geometry(@parent))) < 1, 'FALSE', 'TRUE')`

A execução do filtro `intersects( $geometry, geometry(@parent))` será realizada diretamente no provedor de dados.

Este recurso foi financiado por [Amt für Geoinformation Kanton Schaffhausen](https://agi.sh.ch)

Este recurso foi desenvolvido por [David Signer](https://github.com/signedav)
## Digitalização
### Recurso: Adicionar uma caixa de seleção para desativar o comportamento de abertura automática da janela de ancoragem da ferramenta de vértice
A janela de ancoragem da ferramenta de vértice agora possui uma nova caixa de seleção para \"Tabela de abertura automática\", que vem marcada por padrão e mantém o comportamento existente.

Se o usuário optar por desmarcar esta opção, o comportamento de abertura/fechamento automático da janela de ancoragem do editor de vértices será desativado, deixando a janela de ancoragem como uma janela padrão do QGIS que se comporta como qualquer outra.

Isso é desejável em situações em que:
- O usuário está editando em uma sessão de tela cheia com as janelas de ancoragem ocultas e não quer que a janela de ancoragem do editor de vértices continue se abrindo sozinha
- O usuário possui uma configuração altamente personalizada de janelas de ancoragem empilhadas/em abas/reorganizadas e não quer que a janela de ancoragem do editor de vértices continue aparecendo e desaparecendo e fazendo com que outras janelas sejam reorganizadas

Se o usuário optou por desativar o comportamento de abertura automática da tabela, a janela de ancoragem poderá ser fechada e não aparecerá imediatamente ao alternar para a ferramenta de vértice. A janela de ancoragem poderá então ser reaberta pelo menu padrão Exibir - Painéis (ou clicando com o botão direito em uma barra de ferramentas), OU por meio de uma nova ação \"Mostrar Editor de Vértices\" que foi adicionada ao menu suspenso do botão da barra de ferramentas do editor de vértices.

![image26](images/entries/b8569c513e1dffa0fabb253e8074588d44cce5eb.gif)

Este recurso foi financiado pela SevenCs GmbH

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Integrar ferramentas de mapa de formas na vetorização de feições
As ferramentas de formas foram estendidas e integradas com os recursos das ferramentas de vetorização, permitindo o uso de ferramentas de mapa para utilizar formas em operações de vetorização.

Isso inclui suporte à vetorização para itens como:
- Segmentos retos
- Cadeias circulares
- Transmissão
- Shapes

Isso resulta na capacidade de usar as operações de adicionar parte, adicionar anel ou qualquer outra operação de vetorização com as ferramentas de formas para operações de vetorização híbridas, por exemplo, usando as ferramentas de forma de cadeia circular ou retângulo para criar anéis em feições de área existentes.

Isso exigiu uma refatoração significativa e a portabilidade do código de `QgsMapToolDigitizeFeature` para `QgsMapToolCapture`.

![image27](images/entries/c0a8faef50107305ea8a04e92f68f9d7518507ff.gif)

Este recurso foi desenvolvido por [Denis Rouzaud](https://github.com/3nids)
### Recurso: Novas restrições para o painel de vetorização avançada
O painel de vetorização avançada agora inclui duas restrições suaves adicionais (guias de endireitamento) para permitir que os usuários capturem posições em relação a feições existentes. Essas restrições são habilitadas opcionalmente e incluem:
- **Extensão de linha**: O QGIS fornecerá uma restrição que rastreia a extensão de uma linha, com base na orientação do segmento definida pelo vértice selecionado
- **Vértice Xy**: O QGIS fornecerá uma restrição que corre perpendicularmente a um vértice existente na orientação vertical ou horizontal.

![image28](images/entries/4a68cb3c6e9a4f55c5f95ca4b827405ce0aed526.gif)

Este recurso foi financiado pela Métropole Européenne de Lille \@Jean-Roc

Este recurso foi desenvolvido por [Antoine Facchini](https://github.com/Koyaani)
## Gestão de dados
### Recurso: Adicionar uma caixa de pesquisa \"regras de filtro\" ao renderizador de tiles vetoriais e aos widgets de rotulagem
Os usuários agora podem filtrar as regras visíveis por uma parte de suas strings de rótulo, camada ou filtro. Isso pode ajudar bastante a encontrar regras em estilos complexos de tiles vetoriais.

![image29](images/entries/1cb1d1557bac8d4552a3ef617a27e0fcf9c082ff.gif)

Este recurso foi financiado por [North Road Consulting](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Nomes de campo definidos pelo usuário na exportação
Ao exportar camadas, os usuários agora podem substituir os nomes dos campos nas camadas resultantes.

A interface de campos do diálogo de exportação inclui as seguintes alterações:
- Uma nova coluna \"Nomes de exportação\" foi introduzida na tabela de campos
- Uma caixa de seleção de conveniência é fornecida para gerar automaticamente apelidos ou reverter para os nomes originais dos campos
- Quando os nomes dos campos são modificados pelo usuário, a caixa de seleção exibirá um indicador de estado \"ParcialmenteMarcado\"

![image30](images/entries/77669a9cc8355f9fae0e331a28de7ace46e730d6.gif)

Este recurso foi financiado pelo Grupo de Usuários do QGIS da Suíça

Este recurso foi desenvolvido por [Damiano Lombardi](https://github.com/domi4484)
### Recurso: Georreferenciamento de camadas vetoriais no georreferenciador
O QGIS agora suporta o georreferenciamento de camadas vetoriais na ferramenta de georreferenciamento. Isso permite que camadas vetoriais sem referência espacial sejam georreferenciadas interativamente, ou camadas com referência sejam referenciadas novamente, de maneira semelhante aos dados raster. O georreferenciamento ocorre em uma tarefa, de modo que o QGIS deve permanecer responsivo, mesmo com grandes conjuntos de dados.

Com base em [#41386](https://github.com/qgis/QGIS/pull/41386)

![image31](images/entries/b6e89fcd31aec118497af05f94586d2bbf6f4491.gif)

Este recurso foi financiado pelo Grupo de Usuários do QGIS da Dinamarca

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Adicionar recursos de gerenciamento de domínios de campo ao navegador
Uma nova API foi adicionada para gerenciar domínios de campo através de conexões de banco de dados, e o QGIS agora expõe essa funcionalidade através do painel de navegação.

Esta funcionalidade atualmente está exposta apenas para GeoPackages, mas o suporte para outros provedores poderá potencialmente ser exposto no futuro.

Incluída nesta funcionalidade está a capacidade de criar novos domínios de campo, bem como definir o domínio de campo para campos de tabela do GeoPackage.

![image32](images/entries/e5f0feb4e3c4d925c98336d8938170ac9bb9fc1c.gif)

Este recurso foi financiado por Provincie Gelderland

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Edição Transacional com Buffer
Com este modo de edição, todas as camadas editáveis são alternadas de forma síncrona e todas as edições são salvas em um buffer de edição local. O salvamento de alterações é executado dentro de uma única transação em todas as camadas (por provedor).

Este novo modo de edição tenta fornecer uma alternativa híbrida para gerenciar as abordagens de edição de dados usadas nos modos de edição atuais, buffers de edição locais e edição transacional, e é implementado em alinhamento com o [QEP 203](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/203)

![image33](images/entries/c7c3eea32a0cf34a07a9325fd87fdefcf8afb280.webp)

Este recurso foi financiado pelo Kanton Glarus

Este recurso foi desenvolvido por [Damiano Lombardi](https://github.com/domi4484)
## Formulários e Widgets
### Recurso: Acessar referência de formulário em ações de formulário em python
A instância do formulário, ou objeto `QgsAttributeForm`, agora foi exposta à API Python para ações de formulário de arrastar e soltar.

Isso significa que os usuários do QGIS agora podem referenciar o formulário atual e produzir ações que alteram valores dentro do próprio formulário, como redefinir valores padrão ou ações rápidas para aplicar outras predefinições definidas pelo usuário.

Esta implementação foi feita em alinhamento com o [QEP 251](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/251)

![image34](images/entries/8f71244038218dae15182ee507699de0050b405d.gif)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Permitir personalização de fonte e cor de rótulos em formulários de arrastar e soltar
A fonte e a cor dos rótulos de formulário e dos títulos de grupos ou abas agora podem ser personalizadas na interface do designer de formulários Arrastar e Soltar.

![image35](images/entries/df03bff457eac65712cad54d0acee177526a3f13.webp)

Este recurso foi financiado por ARPA Piemonte

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Colapsar grupo de formulário por expressão
Novas opções de configuração estão agora disponíveis para caixas de grupo de formulário de arrastar e soltar que permitem especificar uma expressão para definir se um grupo de formulário deve ser colapsado.

![image36](images/entries/d601af9dff97189a63c0c9d7125ad9d50de3ff66.webp)

Este recurso foi financiado por ARPA Piemonte

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Ferramenta de anáilise
### Recurso: Opção \"Manter feições disjuntas separadas\" para o algoritmo de dissolução
Uma opção \"Manter feições disjuntas separadas\" foi adicionada ao algoritmo de dissolução, o que fará com que feições e partes que não se sobreponham ou se toquem sejam exportadas como feições separadas em vez de partes de uma única feição multipartes. Isso torna muito mais simples realizar dissoluções baseadas em agregação simples em uma única classe.

![image37](images/entries/350b223b3d7b647643338f57158c2b139df11f87.webp)

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
## Processamento
### Recurso: Ferramenta de modelo de disparo de mensagem
Um algoritmo de disparo de mensagem foi adicionado às ferramentas de modelo, o que permite aos usuários gerar informações adicionais nos logs dos modelos. Isso evita o abuso dos algoritmos de disparo de erro/aviso e fornece um controle mais granular dos níveis de registro de log do modelo.

![image38](images/entries/e2433bb4fe23b076129ea4accd516e3b7939d64f.gif)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: Executar etapas de processamento em lote em tarefas
Etapas individuais do diálogo de processamento em lote agora são executadas como uma tarefa separada sempre que possível. Embora as etapas individuais ainda sejam executadas sequencialmente em vez de em paralelo, isso mantém a interface responsiva e permite o cancelamento responsivo e o relatório de progresso.

Este recurso foi financiado pelo Contrato NRCan#3000739399

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Processamento em segundo plano de algoritmos de modelo
Anteriormente, quaisquer modelos gráficos projetados no Processamento eram forçados a ser executados na thread principal e não suportavam execução em segundo plano. O QGIS agora suporta a execução de algoritmos de modelo fora da thread principal para que possam ser executados com segurança em tarefas em segundo plano.

Este recurso foi financiado pelo Contrato NRCan#3000739399

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Permitir definir exemplos na ajuda do modelo gráfico
Uma nova seção \'Exemplos\' foi adicionada ao diálogo do editor de ajuda do modelo gráfico, permitindo que os usuários insiram seus próprios exemplos personalizados para ajudar a explicar o uso do modelo.

Uma ajuda mais instrutiva é mostrada agora para modelos na ferramenta qgis_process, incluindo a exibição de qualquer ajuda de exemplo que tenha sido definida.

![image39](images/entries/64e788f716481fbb085a0ba70e8cc4f2333ad744.gif)

Este recurso foi financiado pelo Contrato NRCan#3000739399

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Ferramentas de sobreposição com suporte a múltiplas camadas de sobreposição
Adiciona novas ferramentas Intersectar, União e Diferença que suportam múltiplas entradas de \"sobreposição\" em vez de uma única camada de sobreposição. O fluxo de trabalho atual inclui a seleção da ordem das camadas de sobreposição usadas na operação, que são usadas em um processo iterativo usando a saída de uma operação entre duas camadas como entrada para a mesma operação com a camada seguinte.

Esta é uma abstração útil que pode ser utilizada em vários cenários, como modelos de processamento onde processos iterativos ou loops podem ser limitados.

![image40](images/entries/419403e295be2748e89100cb31117685b151e409.webp)

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
## Opções de aplicativo e projeto
### Recurso: Estrutura de propriedades de elevação do projeto
As configurações de elevação/terreno agora são configurações de nível de projeto, que são definidas através das Propriedades do Projeto, aba Terreno, em consonância com a [QEP 246](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/246) e para apoiar as novas ferramentas de perfil de elevação.

Esta estrutura fornece opções de configuração para:
- **Terreno plano** com uma configuração de altura de terreno configurável
- **MDE (Camada Raster)** com configurações para definir a camada raster de origem, escala vertical e deslocamento
- **Malha** com configurações para definir a camada de malha de origem, escala vertical e deslocamento

![image41](images/entries/c58fa193b00b77b743b17b9ef50336f1b13d1b9f.webp)

Este recurso foi financiado pelo [financiamento coletivo para melhorias em rasters e nuvens de pontos](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Opcionalmente armazenar a configuração da interface do usuário em projetos
Uma configuração opcional para projetos foi adicionada para \"Lembrar janelas e painéis da tabela de atributos entre as sessões\". Se marcada para um projeto, todas as tabelas de atributos abertas serão salvas no projeto e restauradas imediatamente ao carregar esse projeto.

Isso foi projetado para melhorar os fluxos de trabalho quando um usuário construiu um projeto com um conjunto específico de configurações de tabela de atributos para seus requisitos, e reconfigurar essas tabelas de atributos é um incômodo.

![image42](images/entries/a9b8aad7c60417bb1d7a811da40af7a1b763efbe.gif)

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Opcionalmente armazenar o estado de edição da camada em projetos
Uma configuração opcional foi adicionada às propriedades do projeto para \"Lembrar o status de camada editável entre as sessões\". Se marcada, quaisquer camadas que sejam editáveis serão lembradas ao salvar esse projeto e imediatamente tornadas editáveis sempre que o projeto for restaurado, para tornar mais simples para os usuários que estão criando projetos complexos focados na edição de dados armazenarem suas configurações projeto por projeto.

![image43](images/entries/04bf91d7cd37549d0949e2d3c67be6e7a809a3a5.webp)

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Suporte a bancos de dados de estilo de projeto
Um novo recurso permite que os usuários definam uma lista de bancos de dados de estilo do QGIS para um projeto. Isso permite que os projetos se vinculem a múltiplos bancos de dados de estilo e, em seguida, exibam todos os símbolos e entidades desses bancos de dados na interface de estilização de camadas.

Os caminhos de estilo podem apontar para bancos de dados de estilo .db ou exportações .xml. Quando um projeto é carregado, os seletores de estilo de símbolo e etiqueta mostrarão TODOS os símbolos de TODOS os estilos vinculados ao projeto. Além disso, cada projeto agora possui um banco de dados de estilo específico do projeto (que é armazenado junto ao projeto), para armazenar símbolos específicos do projeto, formatos de texto, etc.

**Esta funcionalidade requer uma compilação do QGIS baseada no Qt 5.13 ou posterior, e está oculta em compilações mais antigas (p.ex. no Ubuntu 20.04)**

![image44](images/entries/6172a0a8196db373e0eac8edbcbf790ae9532ba8.webp)

Este recurso foi financiado pelo grupo de usuários suíço do QGIS.

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Adicionada configuração para mostrar a contagem de feições por padrão para camadas recém-adicionadas
Se ativada, esta opção fará com que a contagem de feições seja ativada para quaisquer camadas de mapa recém-adicionadas/criadas. Esta configuração permanecerá desativada por padrão.

![image45](images/entries/3706248ef1ca50af9877d04df93d6f3455bce9ca.webp)

Este recurso foi financiado pela SevenCs GmbH

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Adicionar uma opção \"Ignorar\" para variáveis ambientais personalizadas
As configurações do QGIS permitem que um perfil de usuário específico modifique as variáveis de ambiente do sistema para maior flexibilidade, em Configuração \--\> Opções \--\> Ambiente.

Esta funcionalidade incluiu opções para \"Sobrescrever\", \"Se Indefinido\", \"Desdefinir\", \"Antepor\" e \"Acrescentar\", que permitiam aos usuários executar várias funções, desde a configuração de credenciais até a extensão de suas variáveis PATH.

Uma nova opção \"Ignorar\" é agora fornecida, permitindo que os usuários ignorem valores de um campo existente, sem perder os valores armazenados ou ter que removê-los das configurações para desativá-los.

![image46](images/entries/31251db3a673149dcd900737dd9aada0fafb93ff.gif)

Este recurso foi desenvolvido por [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Recurso: Reformulação de símbolos padrão, gradientes de cores e formato de texto de projetos
Esta nova versão do QGIS reformulou a forma como os símbolos de projetos padrão são manipulados, visando atualizar sua UI/UX, bem como se comportar corretamente em ambientes multiusuário. As alterações incluem:
- Símbolos e gradientes de cores padrão de projetos agora são armazenados como XML de simbologia em vez de referências, melhorando a portabilidade e a integração com aplicativos e serviços externos
- Uma nova configuração de formato de texto padrão em nível de projeto foi adicionada para permitir a configuração definida pelo usuário da fonte padrão do projeto para camadas vetoriais recém-adicionadas
- A interface do usuário foi atualizada para fazer uso dos botões de símbolo e gradiente de cores do QGIS

![image47](images/entries/5fca0da47e4af53c46a12dcd5b68a1982afff16b.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
## Gráficos de Perfil
### Recurso: Ferramenta de plotagem de perfil de elevação
O QGIS agora inclui uma ferramenta nativa de plotagem de perfil de elevação.

A ferramenta inclui os seguintes recursos:
- Suporte para camadas vetoriais, raster, de malha e de nuvem de pontos, com base nas configurações de elevação da camada correspondente.
- Desenho de linhas de perfil interativamente usando uma ferramenta de mapa, que suporta snapping, rastreamento, digitalização contínua e curvas
- Escolher uma feição de linha existente para usar como a linha de perfil. Quando esta ferramenta está ativa, os usuários podem clicar em qualquer feição de linha no mapa para gerar uma curva de perfil ao longo dessa linha. Se várias feições estiverem presentes no ponto clicado, um menu de contexto aparecerá permitindo que os usuários selecionem entre as feições disponíveis.
- Os gráficos podem ser exportados para PDF (como objetos vetoriais de alta qualidade) ou vários formatos de imagem
- Os perfis são renderizados usando símbolos de linha padrão do QGIS e, portanto, incluem suporte para design e configuração avançados, incluindo suporte para geradores de geometria e efeitos de pintura.
- Medindo distâncias nos gráficos
- Identificando feições no gráfico por meio de um único clique ou retângulo de clique e arrasto. Os resultados são mostrados no painel de resultados de identificação padrão e suportam camadas vetoriais, raster, de malha e de nuvem de pontos.

A navegação interativa da tela do gráfico é suportada usando os atalhos padrão de deslocamento/zoom do QGIS, tais como:
- Botão do meio do mouse: Deslocar
- Espaço: Deslocar
- Ctrl + Espaço: Zoom
- Ctrl + Roda do mouse: Zoom preciso

Atalhos estão disponíveis para ajustar a curva do perfil de elevação para a esquerda e para a direita, o que permite aos usuários "percorrer" a curva através da moldura do mapa e encontrar a linha de perfil ideal. A distância do passo é definida para corresponder à distância de tolerância do gráfico, de modo que um único passo resultará em um conjunto diferente de feições de pontos e nuvens de pontos mostradas no gráfico.

Os atalhos de teclado para ajuste são:
- Ctrl+Alt+,: Ajustar para a esquerda
- Ctrl+Alt+.: Ajustar para a direita

Para obter mais informações sobre esta incrível feição e estrutura, não deixe de assistir à apresentação [QGIS Elevation Profiles Deep Dive](https://www.youtube.com/watch?v=AknJjNPystU) no YouTube.

![image48](images/entries/6c530f4bfd565313f515ae9f6a79662d1682bfc7.webp)

Este recurso foi financiado pelo [financiamento coletivo para melhorias em rasters e nuvens de pontos](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Simbologia de camada vetorial flexível em perfis de elevação
As camadas vetoriais adicionadas aos gráficos de perfil respeitarão sua simbologia de camada por padrão. Uma caixa de seleção foi adicionada para desativar isso nas propriedades de elevação da camada.

Isso significa que os resultados vetoriais em gráficos de perfil de elevação mostrarão por padrão as feições usando seu renderizador 2D correspondente, de modo que estilos personalizados, como classes categorizadas, ficarão visíveis no gráfico de perfil por padrão.

Também há opções para alterar a interpretação do perfil de elevação para camadas vetoriais. Por padrão, a ferramenta de perfil de elevação usará uma opção "feições individuais", que amostra posições discretas onde a linha de perfil de seção transversal cruza as feições vetoriais. Há também uma opção "superfície contínua" que gerará uma interpretação da superfície interpolando através das posições de amostra para visualização aprimorada, como a produção de uma linha de superfície contínua a partir de linhas de contorno ou pontos de elevação levantados.

Recursos adicionais de renderização são fornecidos para a opção de interpretação "superfície contínua", como um estilo de símbolo "preencher abaixo". Isso pode ser mais fácil de interpretar em alguns casos e ajuda a corresponder às convenções de simbologia esperadas em certas disciplinas.

![image49](images/entries/50ff18ed7962a0fbc09ca17f3b0688db6ed33bd3.webp)

Este recurso foi financiado pelo [financiamento coletivo para melhorias em rasters e nuvens de pontos](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Simbologia flexível para plotagem de perfil de nuvem de pontos
As camadas de nuvem de pontos nos gráficos de perfil incluem os seguintes recursos de simbologia:
- Exibição de pontos em cor única ou uma configuração para herdar a classificação e coloração da simbologia 2D (p.ex., cores RGB)
- Respeitar a configuração de tolerância de distância da curva de perfil
- Opção para reduzir a opacidade dos pontos que estão mais distantes da curva do perfil
- Refinamento automático com base na área visível do gráfico e na escala, com um erro máximo de tela controlável pelo usuário
- Controle sobre a aparência dos pontos (cor, tamanho e formato)

![image50](images/entries/c8cf49088468d798190f56a32c0e6c6d1cefe72f.webp)

Este recurso foi financiado pelo [financiamento coletivo para melhorias em rasters e nuvens de pontos](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Extrusão de feição vetorial para gráficos de perfil
A ferramenta de perfil de elevação fornece suporte para extrusão de feição vetorial e alturas de deslocamento para a incorporação de vetores 2D em gráficos de perfil. Essas propriedades podem ser definidas por dados e também serão usadas como as configurações padrão de deslocamento/extrusão para quaisquer novos símbolos de polígono 3D criados para essa camada.

![image51](images/entries/3bfe2bcf8051167fd7729ef3c5a2a4f5249f823b.webp)

Este recurso foi financiado pelo [financiamento coletivo para melhorias em rasters e nuvens de pontos](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis)

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
## Navegador
### Recurso: Renomear controle do menu de contexto de grupos de favoritos
A criação de novos favoritos espaciais a partir do navegador agora usará como padrão a categoria "favorito do projeto", e uma nova opção de menu de contexto foi adicionada para renomear grupos de favoritos. O comportamento existente de renomear grupos de favoritos usando a tecla F2 permanece inalterado.

![image52](images/entries/79d5021866775b2eb429eb60c96f697ac0c6af49.gif)

Este recurso foi financiado por [Camptocamp](https://www.camptocamp.com)

Este recurso foi desenvolvido por [Ismail Sunni](https://github.com/ismailsunni)
## Provedores de dados
### Recurso: Suporte para leitura direta de arquivos de pacotes de mosaico vetorial ESRI (.vtpk)
Pacotes de mosaicos vetoriais ESRI (arquivos VTPK) agora podem ser abertos diretamente como camadas de mosaicos vetoriais via arrastar e soltar, incluindo suporte para tradução de estilo.

Este recurso foi financiado por [North Road Consulting, graças ao SLYR](https://north-road.com/slyr/)

Este recurso foi desenvolvido por [Nyall Dawson (North Road Consulting)](https://north-road.com)
### Recurso: Log de SQL no painel de Depuração/Desenvolvimento
O painel de depuração/desenvolvimento agora inclui suporte para registrar as consultas SQL feitas pelo QGIS para provedores de dados de backend.

Isso fornece um método eficaz para depurar algoritmos e provedores de dados, bem como capturar as declarações SQL feitas para executar ações específicas em provedores particulares.

Observe que isso foi projetado especificamente para ser usado como uma ferramenta de depuração e desenvolvimento e não foi projetado para ser um substituto para quaisquer recursos de log nos sistemas de banco de dados de backend.

Isso foi implementado em alinhamento com a [QEP 242](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/242).

![image53](images/entries/62594ee3295e3276fe9510f42e2ba54d05153ebd.webp)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## QGIS Server
### Recurso: Estratégia de verificação periódica alternativa para detectar atualizações de projeto
O QGIS Server agora fornece uma estratégia lastModified() alternativa para invalidar o cache interno do projeto, abordando preocupações sobre a capacidade do QGIS server de invalidar o cache quando um arquivo de projeto é atualizado em sistemas de arquivos atípicos, como NFS, ou quando o arquivo de projeto é armazenado em um sistema de banco de dados como o PostgreSQL.

Uma estratégia de verificação periódica assíncrona usando o último valor modificado de um projeto agora é fornecida para verificar alterações na configuração do projeto.

A variável de ambiente `QGIS_SERVER_PROJECT_CACHE_STRATEGY` pode ser usada para configurar a estratégia de cache do servidor usando os seguintes valores:
- `periodic` para a estratégia alternativa
- `filesystem` para usar a estratégia de monitoramento do sistema de arquivos
- `off` para desativar o cache interno completamente.

`QGIS_SERVER_PROJECT_CACHE_CHECK_INTERVAL` é usado para controlar o intervalo da estratégia periódica.

A estratégia `QFileSystemWatcher` continua sendo a configuração padrão.

Este recurso foi financiado por [3Liz](https://3liz.com)

Este recurso foi desenvolvido por [David Marteau](https://github.com/dmarteau)
### Recurso: Adicionar mais parâmetros de etiqueta de destaque do servidor
Novos parâmetros foram adicionados para controlar melhor o posicionamento de etiquetas de destaque no servidor WMS, incluindo:
- `HIGHLIGHT_LABELDISTANCE`: Distância entre a feição e a etiqueta, definida em mm
- `HIGHLIGHT_LABELROTATION`: Rotação da etiqueta, definida em graus
- `HIGHLIGHT_LABELVALI`: Alinhamento vertical para posicionar a etiqueta diretamente em um ponto
- `HIGHLIGHT_LABELHALI`: Alinhamento horizontal para posicionar a etiqueta diretamente em um ponto

Este recurso foi desenvolvido por [mhugent](https://github.com/mhugent)
### Recurso: Suporte a propriedades temporais para o WMS Server
Versões anteriores do QGIS Server forneciam suporte apenas para as dimensões de tempo e elevação para camadas vetoriais e não ofereciam integração com a API de propriedades temporais atualizada fornecida pelo QGIS.

O QGIS Server agora foi estendido para dar suporte à dimensão de tempo na resposta `GetCapabilities` para serviços WMS, e aceitar um parâmetro de string de consulta `TIME` que fornece capacidade para filtragem de dados temporais.

A análise de valores temporais será realizada com a especificação de implementação fornecida pelo OGC API - Features (OAPIF) e usará a seguinte estrutura:

\| sintaxe \| do \| intervalo \| \|\-\--\|\-\--\| \| intervalo-fechado \| data-hora \"/\" data-hora \| \| intervalo-aberto-inicio \| \[\"..\"\] \"/\" data-hora \| \| intervalo-aberto-fim \| data-hora \"/\" \[\"..\"\] \| \| intervalo \| intervalo-fechado / intervalo-aberto-inicio / intervalo-aberto-fim \| \| data-hora \| data-hora / intervalo \|

Note que esta filtragem se aplica apenas a valores únicos, e uma lista de instantes ou intervalos não é suportada no momento.

Para evitar conflitos com estipulações de dimensão TIME existentes em projetos legados, se uma dimensão `TIME` foi explicitamente definida para uma camada vetorial, as propriedades temporais para essa camada não serão ativadas e a dimensão `TIME` definida explicitamente será considerada.

Este recurso foi financiado por Gis3W

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Programabilidade
### Feição: Adicionar uma função QgsScaleCalculator para calcular a largura da tela a partir de uma extensão, escala e DPI fornecidos
Um novo `calculateCanvasWidth( extent, scale )` foi adicionado à classe `QgsScaleCalculator` para derivar a largura da tela em unidades de pixels ao fornecer uma extensão, uma escala e um DPI.

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Ação de limpar símbolo atual no elemento de botão de símbolo
Uma ação de definir como nulo / limpar o símbolo atual foi adicionada para limpar o símbolo atual associado a um elemento de botão de símbolo.

![image54](images/entries/e7c6ed595485dd51c3bccb87f2a31f9691ad4aae.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
## Correções Importantes
### Correções de bugs por Even Rouault
| Título do bug | Problemas de URL (se reportados, GitHub) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| O provedor WFS não reconhece strings de SRC diferentes de URNs OGC | [#46485](https://github.com/qgis/QGIS/issues/46485) | [PR #48550](https://github.com/qgis/QGIS/pull/48550) | N/A |
| Violação de acesso QgsMapCanvas::showEvent / Interrupção do QGIS | [#48438](https://github.com/qgis/QGIS/issues/48438) | [PR #48551](https://github.com/qgis/QGIS/pull/48551) | [PR #48558](https://github.com/qgis/QGIS/pull/48558) |
| \[Provedor GDAL\] Suporte mínimo para GDT_Int64/GDT_UInt64 do GDAL 3.5.0 | (não reportado) | [PR #48553](https://github.com/qgis/QGIS/pull/48553) |  |
| acesso aos métodos QgsRubberBand causa interrupções no QGIS | [#48471](https://github.com/qgis/QGIS/issues/48471) | [PR #48554](https://github.com/qgis/QGIS/pull/48554) | [PR #48561](https://github.com/qgis/QGIS/pull/48561) |
| annotationManager com acesso a itens da tela causa interrupções no QGIS | [#48436](https://github.com/qgis/QGIS/issues/48436) | [PR #48554](https://github.com/qgis/QGIS/pull/48554) | [PR #48561](https://github.com/qgis/QGIS/pull/48561) |
| Não é possível importar arquivo Excel com a nova versão do QGIS | [#47838](https://github.com/qgis/QGIS/issues/47838) | N/A - bug do freexl. Correção enviada para a base (upstream) | N/A |
| Camadas adicionadas pelo QGIS não estão corretas se a fonte de dados for uma coleção | [#47610](https://github.com/qgis/QGIS/issues/47610) | [PR #48556](https://github.com/qgis/QGIS/pull/48556) | [PR #48572](https://github.com/qgis/QGIS/pull/48572) |
| SQLite: Nenhuma criação de índice espacial, embora o QGIS relate sucesso enganosamente | [#44513](https://github.com/qgis/QGIS/issues/44513) | [PR #48557](https://github.com/qgis/QGIS/pull/48557) | [PR #48565](https://github.com/qgis/QGIS/pull/48565) |
| Salvar uma camada de pontos editada grande demora muito | [#46355](https://github.com/qgis/QGIS/issues/46355) | [GDAL PR 5730](https://github.com/OSGeo/gdal/pull/5730) | [GDAL PR 5753](https://github.com/OSGeo/gdal/pull/5753) |
| Tabela de atributos inexistente, mas registrada, no GPKG é adicionada como tabela vazia | [#30670](https://github.com/qgis/QGIS/issues/30670) | [GDAL PR 5752](https://github.com/OSGeo/gdal/pull/5752) | Não apropriado |
| Acentos exibidos incorretamente ao salvar metadados no GeoPackage | [#47435](https://github.com/qgis/QGIS/issues/47435) | [PR #48625](https://github.com/qgis/QGIS/pull/48625) | [PR #48631](https://github.com/qgis/QGIS/pull/48631) |
| Os blocos raster são recortados com base na caixa delimitadora gpkg_contents de um GeoPackage | [#45530](https://github.com/qgis/QGIS/issues/45530) | Não é um bug |  |
| Congelamento da ação de deslocamento após o uso do botão do meio do mouse e \'copiar coordenada\' | [#48645](https://github.com/qgis/QGIS/issues/48645) | [PR #48666](https://github.com/qgis/QGIS/pull/48666) | [PR #48684](https://github.com/qgis/QGIS/pull/48684) |
| Nova camada GeoPackage não pode ser carregada (o QGIS acha que é inválida, mas não é) | [#48671](https://github.com/qgis/QGIS/issues/48671) | [PR #48692](https://github.com/qgis/QGIS/pull/48692) | [PR #48774](https://github.com/qgis/QGIS/pull/48774) |
| \[regressão\] Novo filtro para camada WFS duplicada também é aplicado na camada de origem | [#48465](https://github.com/qgis/QGIS/issues/48465) | [PR #48998](https://github.com/qgis/QGIS/pull/48998) | N/A |

Estas correções de erros foram financiadas pelo [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://qgis.org/)

Bugs corrigidos por [Even Rouault](https://www.spatialys.com/)
### Correções de bugs por Alessandro Pasotti
| Título do bug | Problemas de URL (se reportados, GitHub) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| \@project_keywords não são mais testadas em filtros baseados em regras | [#48480](https://github.com/qgis/QGIS/issues/48480) | Não é um bug |  |
| Não há mais estilos após duplicar a camada e alterar o filtro no construtor de consultas na versão 3.22.6 | [#48467](https://github.com/qgis/QGIS/issues/48467) | Funciona para mim no 3.24.2 e master |  |
| Diálogo Adicionar Conexão MSSQL nunca habilita o botão OK | [#48462](https://github.com/qgis/QGIS/issues/48462) | Funciona para mim no master |  |
| Destaque da feição identificada não sendo exibido corretamente no marcador "gerador de geometria" de um SRC diferente | [#48439](https://github.com/qgis/QGIS/issues/48439) | [PR #48579](https://github.com/qgis/QGIS/pull/48579) | A Fazer |
| Não é possível colar feições copiadas como camada temporária de rascunho | [#48401](https://github.com/qgis/QGIS/issues/48401) | [PR #48611](https://github.com/qgis/QGIS/pull/48611) | A Fazer |
| Interrupção do QGIS ao abrir um formulário com conteúdo de relação | [#48443](https://github.com/qgis/QGIS/issues/48443) | [PR #48616](https://github.com/qgis/QGIS/pull/48616) | A Fazer |
| Elemento de referência de relação: expressão de filtro não funciona com variáveis | [#48190](https://github.com/qgis/QGIS/issues/48190) | [PR #48619](https://github.com/qgis/QGIS/pull/48619) | A Fazer |
| Ordem aleatória de atributos em consulta de feição Oracle | [#35309](https://github.com/qgis/QGIS/issues/35309) | [PR #48668](https://github.com/qgis/QGIS/pull/48668) | não |
| Fonte de dados CSV não convertida corretamente da versão 3.16 para 3.22 - projetos não podem mais ser usados | [#48587](https://github.com/qgis/QGIS/issues/48587) | Funciona para mim no 3.24 e master |  |
| Falha no doctest da documentação | [Lista de correio de desenvolvedores do QGIS](https://lists.osgeo.org/pipermail/qgis-developer/2022-May/064720.html) | [PR #7581 da Documentação do QGIS](https://github.com/qgis/QGIS-Documentation/pull/7581) | não |
| A opção \"Adicionar ao grupo\" na janela de subcamada sempre adiciona no topo da árvore de camadas | [#48694](https://github.com/qgis/QGIS/issues/48694) | [PR #48696](https://github.com/qgis/QGIS/pull/48696) | não |
| O nome/id dos objetos do mapa em GetProjectSettings segue uma ordem que é o inverso da ordem usada para adicionar os objetos do mapa em um layout | [#46143](https://github.com/qgis/QGIS/issues/46143) | [PR #48728](https://github.com/qgis/QGIS/pull/48728) | não |
| Inserções abortadas em tabelas PostGIS sem geometria são salvas de qualquer maneira | [#48171](https://github.com/qgis/QGIS/issues/48171) | [PR #48741](https://github.com/qgis/QGIS/pull/48741) | não |
| Arredondamento de coordenadas inconsistente nas \"Propriedades da Camada\" raster | [#48767](https://github.com/qgis/QGIS/issues/48767) | [PR #48790](https://github.com/qgis/QGIS/pull/48790) | A Fazer |
| Arrastar e soltar tabela PostGIS no Navegador QGIS altera o nome da coluna de geometria | [#48748](https://github.com/qgis/QGIS/issues/48748) | [PR #48796](https://github.com/qgis/QGIS/pull/48796) | não |
| O filtro de camada não funciona em valores de string multilinha com quebras de linha | [#47530](https://github.com/qgis/QGIS/issues/47530) | [PR #48818](https://github.com/qgis/QGIS/pull/48818) | não necessário |
| QGIS trava ao pesquisar no construtor de expressões | [#48189](https://github.com/qgis/QGIS/issues/48189) | [PR #48856](https://github.com/qgis/QGIS/pull/48856) | [PR #48864](https://github.com/qgis/QGIS/pull/48864) |
| Server GetPrint com múltiplos mapas seguindo temas de mapa aplica LAYERS com prefixo (map0:LAYERS) a todos os mapas | [PR #48923](https://github.com/qgis/QGIS/pull/48923) | [PR #48923](https://github.com/qgis/QGIS/pull/48923) | A Fazer |

Estas correções de erros foram financiadas pelo [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://qgis.org/)

Bugs corrigidos por [Alessandro Pasotti](https://www.qcooperative.net/)
### Correções de bugs por Alex Bruy
| Título do bug | Problemas de URL (se reportados, GitHub) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| QgsProcessingParameterMultipleLayers adiciona um elemento de lista extra ao reordenar entradas | [#45634](https://github.com/qgis/QGIS/issues/45634) | Funciona para mim no 3.24 e master |  |
| GDAL Vetor para Raster (gdal_rasterize) falha ao produzir ESRI ASCII como saída | [#39140](https://github.com/qgis/QGIS/issues/39140) | Não é um bug |  |
| Processamento: Comportamento NODATA inconsistente em Drape / qgis:setzfromraster | [#43650](https://github.com/qgis/QGIS/issues/43650) | Funciona para mim no master |  |
| O nó de saída do algoritmo é colocado pela metade fora da tela do modelador | [#48132](https://github.com/qgis/QGIS/issues/48132) | [PR #48600](https://github.com/qgis/QGIS/pull/48600) | [PR #48661](https://github.com/qgis/QGIS/pull/48661) |
| Inconsistência em nomes/IDs de SRC em Copiar Coordenada na Tela do Mapa | [#37226](https://github.com/qgis/QGIS/issues/37226) | [PR #48599](https://github.com/qgis/QGIS/pull/48599) |  |
| O preenchimento de formulário no modo em lote do QGIS está produzindo lacunas entre as linhas | [#43869](https://github.com/qgis/QGIS/issues/43869) | [PR #48601](https://github.com/qgis/QGIS/pull/48601) | [PR #48636](https://github.com/qgis/QGIS/pull/48636) |
| Diálogo de configurações de processamento limpo após a realização de uma pesquisa no diálogo de Configurações | [#34543](https://github.com/qgis/QGIS/issues/34543) | [PR #48602](https://github.com/qgis/QGIS/pull/48602) | [PR #48633](https://github.com/qgis/QGIS/pull/48633) |
| QgsProcessingAlgorithm com a flag FlagHideFromModeler ainda está visível no Designer de Modelos | [#48586](https://github.com/qgis/QGIS/issues/48586) | [PR #48603](https://github.com/qgis/QGIS/pull/48603) | [PR #48632](https://github.com/qgis/QGIS/pull/48632) |
| A saída do Geocodificador Nominatim em lote salva diretamente em arquivo não possui SRC | [#48385](https://github.com/qgis/QGIS/issues/48385) | [PR #48618](https://github.com/qgis/QGIS/pull/48618) | [PR #48708](https://github.com/qgis/QGIS/pull/48708) |
| A iteração sobre feições no algoritmo de processamento não está criando a pasta de destino correta | [#48383](https://github.com/qgis/QGIS/issues/48383) | [PR #48646](https://github.com/qgis/QGIS/pull/48646) | [PR #48657](https://github.com/qgis/QGIS/pull/48657) |
| Arrastar várias camadas no elemento de seleção de camadas do algoritmo de processamento faz o QGIS travar | [#47728](https://github.com/qgis/QGIS/issues/47728) | [PR #48649](https://github.com/qgis/QGIS/pull/48649) | [PR #48656](https://github.com/qgis/QGIS/pull/48656) |

Estas correções de erros foram financiadas pelo [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://qgis.org/)

Bugs corrigidos por [Alex Bruy](https://www.qcooperative.net/)
### Correção de bugs por Sandro Santilli
| Título do bug | Problemas de URL (se reportados, GitHub) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| Adicionar script bash simples para executar testes como feito pelo CI | [QGIS QEP #244](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/244) | [PR #48617](https://github.com/qgis/QGIS/pull/48617) | Não apropriado |
| test_provider_eptprovider ocasionalmente é abortado | [#48778](https://github.com/qgis/QGIS/issues/48778) | [PR #48793](https://github.com/qgis/QGIS/pull/48793) | não necessário |
| Problema com a classe QgsVectorLayerUndoCommand (QGIS trava) | [#23243](https://github.com/qgis/QGIS/issues/23243) | [PR #48700](https://github.com/qgis/QGIS/pull/48700) | [PR #48934](https://github.com/qgis/QGIS/pull/48934) |
| Verificar se os arquivos de origem não foram substituídos | [#25830](https://github.com/qgis/QGIS/issues/25830) | [PR #48654](https://github.com/qgis/QGIS/pull/48654) | Não apropriado |
| Falhas em TestQgsGdalProvider na ausência de suporte a netcdf | [#48906](https://github.com/qgis/QGIS/issues/48906) | [PR #48907](https://github.com/qgis/QGIS/pull/48907) | [PR #48926](https://github.com/qgis/QGIS/pull/48926) |
| test_core_gdalprovider modifica o arquivo de origem tests/testdata/zip/landsat_b1.zip | [#48846](https://github.com/qgis/QGIS/issues/48846) | [PR #48917](https://github.com/qgis/QGIS/pull/48917) | [PR #48926](https://github.com/qgis/QGIS/pull/48926) |
| Remover o gatilho gpkg_metadata_reference_column_name_update gerado pelo GDAL \< 2.4.0 | N/A | [PR #48953](https://github.com/qgis/QGIS/pull/48953) | [PR #48957](https://github.com/qgis/QGIS/pull/48957) |
| Corrigir modificação de análise de teste na execução de arquivos de origem | [#48937](https://github.com/qgis/QGIS/issues/48937) | [PR #48959](https://github.com/qgis/QGIS/pull/48959) | [PR #48961](https://github.com/qgis/QGIS/pull/48961) |
| ctest: Nenhum módulo chamado \'qgis.server\' | [#48958](https://github.com/qgis/QGIS/issues/48958) | [PR #48993](https://github.com/qgis/QGIS/pull/48993) | [PR #48999](https://github.com/qgis/QGIS/pull/48999) |
| Teste PyQgsLocalServer falha: AttributeError: o módulo \'platform\' não tem o atributo \'dist\' | [#48962](https://github.com/qgis/QGIS/issues/48962) | [PR #48976](https://github.com/qgis/QGIS/pull/48976) | [PR #49028](https://github.com/qgis/QGIS/pull/49028) |
| Corrigir gatilhos antigos do GDAL em arquivos geopackage | N/A | [PR #49037](https://github.com/qgis/QGIS/pull/49037) | [PR #49039](https://github.com/qgis/QGIS/pull/49039) |

Estas correções de erros foram financiadas pelo [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://qgis.org/)

Bugs corrigidos por [Sandro Santilli (strk)](https://strk.kbt.io/)
### Correções de bugs por Nyall Dawson
| Título do bug | Problemas de URL (se reportados, GitHub) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| layer_property(\..., \'path\') deve funcionar para todos os tipos de camada | [#49011](https://github.com/qgis/QGIS/issues/49011) | [PR #49042](https://github.com/qgis/QGIS/pull/49042) | [PR #49046](https://github.com/qgis/QGIS/pull/49046) |
| Melhorar a experiência do usuário (UX) para o diálogo de criação de camada virtual | não relatado | [PR #49015](https://github.com/qgis/QGIS/pull/49015) | Não apropriado |
| \[db manager\] Não carregar camadas de pré-visualização no projeto | [#47159](https://github.com/qgis/QGIS/issues/47159) | [PR #49016](https://github.com/qgis/QGIS/pull/49016) | [PR #49019](https://github.com/qgis/QGIS/pull/49019) |
| Não travar quando ocorrer um erro ao tentar construir uma camada virtual | [#48908](https://github.com/qgis/QGIS/issues/48908) | [Commit 988edc8700](https://github.com/qgis/QGIS/commit/988edc8700bd8d6363ebc4e4379963924bfa02b5) | Muito intrusivo |
| Não oferecer provedores de camada não vetoriais como opções para camada virtual | [#48908](https://github.com/qgis/QGIS/issues/48908) | [Commit 988edc8700](https://github.com/qgis/QGIS/commit/988edc8700bd8d6363ebc4e4379963924bfa02b5) | Muito intrusivo |
| Corrigir a seleção/desseleção de tudo no diálogo de edição offline quando algumas camadas estão em grupos desmarcados | [#48971](https://github.com/qgis/QGIS/issues/48971) | [PR #48985](https://github.com/qgis/QGIS/pull/48985) | [PR #49002](https://github.com/qgis/QGIS/pull/49002) |
| Corrigir o foco (hover) em feições na tabela de atributos em temas escuros fazendo com que elas sejam selecionadas | [#48914](https://github.com/qgis/QGIS/issues/48914) | [PR #48986](https://github.com/qgis/QGIS/pull/48986) | [PR #49001](https://github.com/qgis/QGIS/pull/49001) |
| Corrigir o contexto de expressão do atlas que não está disponível ao renderizar quadros de visão geral do item | [#48963](https://github.com/qgis/QGIS/issues/48963) | [PR #48967](https://github.com/qgis/QGIS/pull/48967) | [PR #48984](https://github.com/qgis/QGIS/pull/48984) |
| Corrigir regressão onde estilos condicionais da tabela de atributos do layout não são aplicados | [#48965](https://github.com/qgis/QGIS/issues/48965) | [PR #48968](https://github.com/qgis/QGIS/pull/48968) | [PR #48973](https://github.com/qgis/QGIS/pull/48973) |
| Revisar e concluir PR aberto [PR #48314](https://github.com/qgis/QGIS/pull/48314) |  |  |  |
| Corrigir atributos de expressão baseados em geometria para diagramas | [#47800](https://github.com/qgis/QGIS/issues/47800) | [PR #48893](https://github.com/qgis/QGIS/pull/48893) | [PR #48911](https://github.com/qgis/QGIS/pull/48911) |
| Corrigir perda de precisão quando uma extensão é inserida manualmente nos elementos de extensão de processamento | [#48887](https://github.com/qgis/QGIS/issues/48887) | [PR #48895](https://github.com/qgis/QGIS/pull/48895) | [PR #48910](https://github.com/qgis/QGIS/pull/48910) |
| Corrigir alguns ícones redimensionados incorretamente em monitores hidpi | não relatado | [PR #48875](https://github.com/qgis/QGIS/pull/48875) | Não apropriado |
| Tornar a camada de cobertura do Atlas disponível para o construtor de expressões para formato de grade personalizado | [#48833](https://github.com/qgis/QGIS/issues/48833) | [PR #48839](https://github.com/qgis/QGIS/pull/48839) | [PR #48894](https://github.com/qgis/QGIS/pull/48894) |
| Corrigir regressão em que o estilo padrão definido pelo usuário não se aplica a arquivos MapInfo TAB | [#48667](https://github.com/qgis/QGIS/issues/48667) | [PR #48840](https://github.com/qgis/QGIS/pull/48840) | [PR #48892](https://github.com/qgis/QGIS/pull/48892) |
| Corrigir a seleção de valores de QgsFeatureListComboBox | [#48459](https://github.com/qgis/QGIS/issues/48459) | [PR #48841](https://github.com/qgis/QGIS/pull/48841) | [PR #48881](https://github.com/qgis/QGIS/pull/48881) |
| Corrigir valores limpos para caixas de rotação de deslocamento ao longo da linha | não relatado | [PR #48872](https://github.com/qgis/QGIS/pull/48872) | [PR #48878](https://github.com/qgis/QGIS/pull/48878) |
| Corrigir a configuração ambígua \"mostrar todas as etiquetas\" e tratar regressões em etiquetas quando essa configuração for interpretada incorretamente | [#41043](https://github.com/qgis/QGIS/issues/41043) | [PR #48771](https://github.com/qgis/QGIS/pull/48771) | Muito intrusivo |
| A camada de anotação principal deve seguir o SRC do projeto, a menos que haja itens adicionados | [#42378](https://github.com/qgis/QGIS/issues/42378) | [PR #48815](https://github.com/qgis/QGIS/pull/48815) | Muito intrusivo |
| Corrigir alguns avisos enganosos sobre transformações para SRCs não terrestres | [#42378](https://github.com/qgis/QGIS/issues/42378) | [PR #48815](https://github.com/qgis/QGIS/pull/48815) | Muito intrusivo |
| Nunca mostrar o diálogo de seleção de transformação para a primeira camada adicionada a um projeto | não relatado | [PR #48811](https://github.com/qgis/QGIS/pull/48811) | [PR #48814](https://github.com/qgis/QGIS/pull/48814) |
| Garantir que as expressões em nível de camada funcionem corretamente para diagramas | [#47800](https://github.com/qgis/QGIS/issues/47800)0 | [PR #48803](https://github.com/qgis/QGIS/pull/48803) | [PR #48813](https://github.com/qgis/QGIS/pull/48813) |
| Corrigir o tratamento de fontes WMTS com dimensões no navegador | [#36264](https://github.com/qgis/QGIS/issues/36264) | [PR #48800](https://github.com/qgis/QGIS/pull/48800) | [PR #48812](https://github.com/qgis/QGIS/pull/48812) |
| Garantir que todas as unidades sejam alteradas ao definir a unidade de saída para um símbolo | [#45961](https://github.com/qgis/QGIS/issues/45961) | [PR #48786](https://github.com/qgis/QGIS/pull/48786) |  |
| Corrigir a perda de estilo da camada malha ao corrigir um caminho quebrado para uma camada de malha | não relatado | [PR #48765](https://github.com/qgis/QGIS/pull/48765) | [PR #48768](https://github.com/qgis/QGIS/pull/48768) |
| Mostrar destaques de etiquetas fixadas também para etiquetas curvas fixadas | [#48753](https://github.com/qgis/QGIS/issues/48753) | [PR #48764](https://github.com/qgis/QGIS/pull/48764) | N/A |
| Não ocultar partes do elemento de renderização de malha se a camada for inválida | não relatado | [PR #48757](https://github.com/qgis/QGIS/pull/48757) |  |
| Adicionar elemento de opacidade de camada no elemento de propriedades do renderizador da camada de malha | não relatado | [PR #48756](https://github.com/qgis/QGIS/pull/48756) |  |
| Revisar e concluir o PR aberto [PR #44941](https://github.com/qgis/QGIS/pull/44941) |  |  |  |
| Corrigir uma interrupção quando QgsProject::instance() é acessado quando nenhum QgsApplication existe | não relatado | [PR #48721](https://github.com/qgis/QGIS/pull/48721) | N/A |
| Melhor abordagem para filtrar listas por tags que funcione em diferentes estilos | [#48659](https://github.com/qgis/QGIS/issues/48659) | [PR #48689](https://github.com/qgis/QGIS/pull/48689) | N/A |
| Corrigir visualização de layout lenta quando o atlas está ativado com o filtro de legenda ativado | [#47033](https://github.com/qgis/QGIS/issues/47033) | [PR #48686](https://github.com/qgis/QGIS/pull/48686) | [PR #48704](https://github.com/qgis/QGIS/pull/48704) |
| Corrigir interrupção após a execução do modelo a partir do diálogo de histórico | [#40258](https://github.com/qgis/QGIS/issues/40258) | [PR #48687](https://github.com/qgis/QGIS/pull/48687) | [PR #48709](https://github.com/qgis/QGIS/pull/48709) |
| Corrigir interrupção ao sair do QGIS | provavelmente resolve vários tickets abertos, mas precisa de confirmação do usuário final | [Commit 5b052730b5](https://github.com/qgis/QGIS/commit/5b052730b5c10f12570dd5e68fca1962f113b3f3) | Muito intrusivo |
| Adicionar suporte a tipos de campos de mapa para o provedor de memória, evitando perda de dados em modelos/processamento | não relatado | [PR #48638](https://github.com/qgis/QGIS/pull/48638) | Muito intrusivo |
| Corrigir interrupção ao converter uma geometria curva em curvas | [#48045](https://github.com/qgis/QGIS/issues/48045) | [#48045](https://github.com/qgis/QGIS/issues/48045) | [PR #49024](https://github.com/qgis/QGIS/pull/49024) |
| Corrigir diversos vazamentos de memória | não relatado | [PR #48590](https://github.com/qgis/QGIS/pull/48590) | N/A |
| Corrigir a rolagem com o modificador ctrl em botões de símbolos | não relatado | [PR #48581](https://github.com/qgis/QGIS/pull/48581) | N/A |

Estas correções de erros foram financiadas pelo [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://qgis.org/)

Bugs corrigidos por [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
