---
HasBanner: false
draft: false
releaseDate: '2019-06-21'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.8
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.8{#changelog38 }
![image1](images/projects/403e44c7e958cff5d07a1eaf12af76ade88c564d.png)

Data de lançamento: 2019-06-21

O QGIS 3.8 traz uma extensa lista de novas alterações e muito polimento de feições existentes — cujos destaques tentaremos cobrir aqui. Como sempre, lembramos que o QGIS é um projeto de código aberto e, se puder, considere apoiar nosso trabalho por meio de doações, patrocínio ou contribuições para a documentação de código, website e assim por diante.

**Agradecimentos**

Gostaríamos de agradecer aos desenvolvedores, documentadores, testadores e todo o pessoal que voluntariou seu tempo e esforço (ou financiou pessoas para fazê-lo). Nós da comunidade QGIS esperamos que você aprecie esse lançamento. Se você deseja doar tempo, dinheiro ou se envolver em tornar o QGIS mais impressionante, por favor, vá até qgis.org e dê uma mãozinha!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras grandes e pequenas para o projeto pode ser vista em nossa [lista de doadores]({{< ref "/funding/donate/donors.md" >}}). Se você gostaria de se tornar um membro mantenedor oficial, visite [nossa página de membros mantenedores]({{< ref "/funding/membership.md" >}}) para obter detalhes. O apoio ao QGIS nos ajuda a financiar nossas reuniões bimestrais de desenvolvedores, manter a infraestrutura do projeto e financiar os esforços de correção de bugs. Uma lista completa dos membros mantenedores atuais é fornecida abaixo — nosso muito obrigado a todos os nossos apoiadores!

{{<fund type="active" >}}

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - de fato queremos encorajar pessoas de todo o lado para usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Ferramentas de mapa
### Feição: Forçar Medições Cartesianas ao Medir Distâncias/Áreas
No 3.8, adicionamos uma opção à ferramenta de medição que força medições cartesianas para medições de distância ou área. Anteriormente, as ferramentas de medição sempre usavam cálculos de área e distância elipsoidais/geodésicos, mas há ocasiões em que isso não é desejável e os usuários exigem cálculos puramente cartesianos em vez disso.

![image2](images/entries/e912304d18194a43111a2f054b7f1dba931985d4.webp)

Este recurso foi financiado por [Oslandia](https://oslandia.com)

Este recurso foi desenvolvido por [Loïc Bartoletti (Oslandia)](https://oslandia.com)
## Interfaçe de usuário
### Feição: Botão Salvar no Modelo
Embora o QGIS ofereça suporte a Modelos de Projeto há muitos anos, aprimoramos isso no 3.8 e tornamos muito mais simples para os usuários criarem novos modelos. Agora, os usuários podem criar um novo modelo a partir do seu projeto atual selecionando \"Salvar Como -\> Modelos\" no menu \"Projeto\".

![image3](images/entries/8a99e041656f5d3d1fa504636aa36b0046efe532.webp)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Feição: Comportamento aprimorado de \"Zoom para Resolução Nativa\"
Melhoramos a ação \"Zoom para Resolução Nativa\", para que agora funcione corretamente com camadas em mosaico (p.ex. WMTS/XYZ/ArcGIS MapServer), aplicando zoom à resolução de mosaico nativa mais próxima. Além disso, ajustamos a renderização de mosaicos para que a renderização com precisão de pixel ocorra quando o mapa for visualizado em uma resolução de mosaico nativa. O resultado: renderizações de mapa super nítidas ao usar fontes de camadas em mosaico!

![image4](images/entries/61f13b52d685dcd67c7c9cc8dbb6daa269ed096a.webp)
### Feição: Arrastar e Soltar Camadas para elementos de Camada de Mapa
Para melhorar a usabilidade de grandes projetos do QGIS, agora oferecemos suporte ao arrastar e soltar direto de camadas da tabela de conteúdos do projeto para qualquer elemento que solicite uma seleção de camada de mapa (p.ex., Algoritmos de processamento). Para projetos complexos, localizar uma camada na tabela de conteúdos e arrastá-la é muito mais fácil do que escolhê-la na caixa de combinação plana do elemento de camada de mapa!

Além disso, para os Algoritmos de processamento, as camadas podem ser arrastadas diretamente do painel de navegação para escolhas de camadas de entrada.

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Simbologia
### Feição: Sequências de caracteres de múltiplos caracteres para marcadores de fonte
Embora o QGIS ofereça há muito tempo suporte para renderizar pontos usando marcadores de caracteres baseados em fontes, aprimoramos essa funcionalidade no 3.8 e agora oferecemos a capacidade de renderizar sequências de caracteres de múltiplos caracteres! E como sempre pretendemos tornar a interface da aplicação QGIS a mais amigável e agradável de usar possível, também aproveitamos a oportunidade para ajustar a interface de usuário para marcadores de fonte e eliminar vários problemas frustrantes de GUI que as versões anteriores sofriam.

![image5](images/entries/a0f55caed98366ae6eaa0e413d425259aa613b9b.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
### Feição: Fator de distância de etiqueta de Deslocamento de Ponto
Outra adição aos novos recursos de simbologia adicionados no 3.8 é um controle inédito de fator de distância de etiqueta para marcadores de Deslocamento de Ponto. Esta opção permite que etiquetas de marcadores deslocadas sejam posicionadas a uma distância baseada no tamanho diagonal real do marcador em vez de uma distância fixa.

![image6](images/entries/7be374a464bde6d79745c1fedfc6075886f09b31.webp)

Este recurso foi desenvolvido por henrik
### Recurso: Tipo de símbolo de linha tracejada
O QGIS adora cartografia, e nós sabemos que você adora fazer mapas bonitos! Então, adicionamos uma opção de simbologia de linha totalmente nova para \"Linhas Tracejadas\". Este tipo de símbolo de linha foi projetado para replicar o tipo de camada de símbolo de Linha Tracejada do ArcGIS, e permite que um segmento de linha repetido seja desenhado ao longo do comprimento de uma feição (com um sub-símbolo de linha usado para renderizar cada segmento individual).

Todas as opções disponíveis para a camada de símbolo de Linha de Marcador existente também estão disponíveis para linhas tracejadas, p.ex. primeiro/último vértice, pontos médios, intervalos regulares, intervalos definidos por dados, etc. O comprimento e o ângulo da linha tracejada também podem ter substituições definidas por dados, que são avaliadas por segmento de linha, permitindo que a linha tracejada mude de tamanho e ângulo ao longo do comprimento de uma única feição renderizada.

![image7](images/entries/d540197d4a5088df43cac495dc1a88b931131cfe.webp)

Este recurso foi financiado por anônimo

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Ângulos médios de linha para simbologia de linhas de marcador e tracejadas
Nas versões anteriores do QGIS, quando uma linha de marcador era renderizada usando posicionamento por intervalo ou ponto central, os ângulos dos símbolos eram determinados obtendo a orientação exata da linha na posição do símbolo. Isso frequentemente leva a efeitos de renderização indesejáveis, onde pequenos "dentes" ou cantos em linhas que ocorrem logo na posição do símbolo fazem com que o marcador seja orientado em um ângulo muito diferente do que o olho espera ver.

Queremos que seus mapas sejam o mais bonitos possível, então no QGIS 3.8 o ângulo do marcador é calculado fazendo a média da linha em uma distância especificada em ambos os lados do símbolo. P.ex., tirar a média do ângulo da linha em 4 mm significa que pegamos os pontos ao longo da linha a 2 mm de cada lado do posicionamento do símbolo, e usamos estes em vez disso para calcular o ângulo da linha para esse símbolo. Isso tem o efeito de suavizar (ou remover!) quaisquer pequenos desvios locais da direção geral da linha, resultando em uma orientação visual muito mais agradável de linhas de marcador ou tracejadas.

Como todas as configurações de símbolo, a distância de suavização do ângulo médio pode ser definida usando mm/pixels/unidades de mapa/etc., e suporta valores definidos por dados. Anéis fechados também consideram corretamente a rotação ao redor desses ângulos médios a partir do vértice inicial/final.

Esta opção está disponível tanto para o símbolo de linha de marcador quanto para os novos tipos de símbolos de linha tracejada.

![image8](images/entries/4101a09e0fa63aada9acce23092bb29e16db1114.webp)

Este recurso foi financiado por anônimo

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Configurações de deslocamento para camadas de símbolos de preenchimento por padrão de pontos
Para complementar as novas opções de simbologia que adicionamos no 3.8, o tipo de símbolo de Preenchimento por Padrão de Pontos possui uma nova configuração que permite deslocar os marcadores no padrão por uma quantidade predefinida (ou definida por dados!). Isso abre caminho para muitas possibilidades de estilização que não eram possíveis em versões anteriores, e aumenta ainda mais nossa compatibilidade com estilos de símbolos e camadas convertidos do ArcGIS.

![image9](images/entries/0cda10ddf2bac42e77b7cfc9ada813e4a26353a5.gif)

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
### Recurso: Raio de desfoque de efeitos ao vivo agora é compatível com hi-DPI
O QGIS 3.8 traz uma correção muito desejada para o raio de desfoque (também conhecido como intensidade) de efeitos de camada. Nas versões anteriores do QGIS, essas configurações de desfoque não levavam em conta o DPI da renderização do mapa --- resultando em uma renderização imprecisa de efeitos ao exportar telas/layouts em altas resoluções. No 3.8, isso foi corrigido e as exportações de mapas de alta resolução agora correspondem aos resultados mostrados na tela do mapa e são completamente independentes de resolução.

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
## Rótulo
### Recurso: Geradores de geometria para rotulagem
Esta é enorme! Durante o encontro de desenvolvedores em A Coruña, Matthias Kuhn aproveitou a oportunidade para implementar um recurso frequentemente solicitado em nosso motor de rotulagem: suporte a Gerador de Geometria.

Assim como os Geradores de Geometria para símbolos, agora permitimos que caminhos e posições de etiquetas sejam calculados usando expressões de geometria avaliadas dinamicamente. Você pode aproveitar o rico suporte para processamento de geometria que o motor de expressão do QGIS expõe, e usá-lo para fazer TODO tipo de pré-processamento nas geometrias de suas feições antes que elas sejam rotuladas. Quer posicionar etiquetas ao redor do ponto inicial ou final de geometrias de polilinhas? Que tal suavizar e simplificar dinamicamente o caminho usado para rotular feições de rios, com base na escala atual do mapa? Que tal aplicar um buffer em objetos de polígono para dentro por uma porcentagem de sua área e, em seguida, rotular ao redor do perímetro desta área encolhida? Agora, TUDO é possível, graças ao poder dos geradores de geometria de rotulagem!

![image10](images/entries/abc08ecfe2a879424b3f8e96c26b0391e342090e.webp)

Este recurso foi financiado pelo [grupo de usuários do QGIS da Suíça](https://www.qgis.ch)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Recurso: Ferramentas de mapa de etiquetas agora usam comportamento de clique-clique
Assim como as outras ferramentas de digitalização e mapa do QGIS, as ferramentas \"Mover Etiqueta\" e \"Rotacionar Etiqueta\" agora usam o comportamento padrão de clique com o botão esquerdo para iniciar a edição e clique com o botão esquerdo para encerrar. A consistência é boa!
## Feições 3D
### Recurso: Linhas largas e destaque de borda de polígono
Como todos os lançamentos recentes do QGIS, na versão 3.8 nós impulsionamos significativamente as capacidades de renderização 3D do QGIS. Novos recursos de renderização 3D incluem:
- Largura de linha configurável (em unidades de tela) para linhas 3D \"simples\" (nas versões anteriores elas tinham sempre 1 px de largura)
- Destaque opcional de bordas de polígonos 3D

![image11](images/entries/6e77320c7766d11f25893f9c2de2e7de57eab488.webp)

Este recurso foi financiado por  Andreas Neumann

Este recurso foi desenvolvido por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Recurso: Exportar animações 3d
Outra mudança emocionante que introduzimos no QGIS 3.8 é a capacidade de exportar suas animações 3D! Elas são exportadas como uma série de imagens png/jpg/\..., que podem ser facilmente mescladas em .avi ou outros arquivos de vídeo padrão (usando ferramentas externas).

![image12](images/entries/f0d7bb5632bfaa9c9feafb12e7b258c312ba66a6.webp)

Este recurso foi financiado pela [Autoridade do Parque Nacional de Northumberland](https://www.northumberlandnationalpark.org.uk/)

Este recurso foi desenvolvido por [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Recurso: Terreno de fontes online
Com este novo recurso da versão 3.8, agora você pode buscar diretamente terrenos para suas cenas 3D a partir de fontes online (p.ex., blocos hospedados na AWS). Chega de procurar e preparar rasters com MDE, basta habilitar esta opção e ver belas cenas 3D prontas para uso!

Este recurso foi financiado por [Financiamento Coletivo: Mais QGIS 3D](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Este recurso foi desenvolvido por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Recurso: Configuração do ângulo de campo de visão da câmera
No QGIS 3.8, o campo de visão da câmera através do qual as cenas 3D são renderizadas ganhou uma nova configuração de campo de visão configurável.

![image13](images/entries/13a7660953586fea69df8afea7f75dd5d457fce8.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
## Layouts de Impressão
### Recurso: Distribuir o espaçamento entre itens uniformemente
Para facilitar a criação do seu Layout de Impressão perfeito do QGIS, adicionamos novas ferramentas para reposicionar automaticamente os itens de forma que o espaço horizontal ou vertical entre eles seja igual. Esta adição complementa perfeitamente as opções existentes para alinhar itens, trazendo mais do poder de uma aplicação DTP dedicada diretamente para dentro do Designer de Layout de Impressão do QGIS!

Este recurso foi desenvolvido por Matteo Nastasi
### Recurso: Criação de seta para o norte
Ouvimos o feedback dos usuários indicando que a abordagem anterior para criar setas para o norte dentro de layouts de impressão era muito difícil e, consequentemente, adicionamos um novo botão no Designer de Layout de Impressão para a criação direta de seta para o norte. Este botão é um atalho para adicionar um item de imagem, configurá-lo para uma imagem de seta para o norte e vinculá-lo a um mapa. O resultado final é idêntico, mas é muito mais fácil para novos usuários entenderem se o expusermos como um item explícito de \"Seta para o Norte\"!

Até mesmo usuários experientes provavelmente apreciarão o fluxo de trabalho aprimorado, incluindo a vinculação automática da rotação da imagem a uma escolha de mapa padrão sensata (se um mapa for selecionado, ele será usado. Caso contrário, o item de mapa mais acima sob a seta para o norte recém-desenhada será usado. Se não houver nenhum, o \'mapa de referência\' (ou maior mapa) do layout será usado como alternativa).

![image14](images/entries/7a0dd68c9a38f6e4b4f0177ae53978710df89ad5.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Expressões
### Recurso: Suporte a Order by para funções de agregação e concatenação de expressões
Como certas expressões de agregação e concatenação exigem resultados em uma determinada ordem, agora permitimos o controle sobre a ordem em que as feições são adicionadas ao agregado durante a avaliação da expressão.

P.ex. `concatenate("Station",concatenator:=',', order_by:="Station")` fornecerá uma lista separada por vírgulas de nomes de estações em ordem alfabética, em vez da ordem de feição da camada.

![image15](images/entries/024918bb03f4620a2b5d32926322d0644c782bb8.webp)

Este recurso foi financiado por [SMEC/SJ](https://www.smec.com/)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Feição: Variante simplificada da função \"attribute\"
Esta melhoria traz uma segunda variante para a função \"attribute\" existente. A função \"attribute\" em versões anteriores do QGIS exigia que tanto uma feição de destino quanto o nome do atributo fossem especificados. A nova versão é muito mais simples, usando automaticamente a feição atual e exigindo apenas o nome de um atributo.

Por exemplo.

Comportamento anterior:

`attribute($currentfeature, 'name' )` -\> retorna o valor armazenado no atributo \'name\' para a feição atual

Comportamento aprimorado:

`attribute( 'name' )` -\> retorna o valor armazenado no atributo \'name\' para a feição atual

É apenas uma versão de atalho mais rápida!

![image16](images/entries/13f09f754dea12a13b9d9aeb8606e86582e87e3f.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Recuperar vértices do final de geometrias
Adicionamos suporte a índice negativo às funções point_n(), angle_at_vertex() e distance_to_vertex(), permitindo a recuperação de vértices contando a partir do final de uma geometria.

![image17](images/entries/6eac3dcc7d9053f16733306878fb0cebf993737a.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
### Expressões
Como sempre, um novo lançamento do QGIS traz um monte de novas funções para uso dentro do motor de expressão do QGIS. Estas novas funções adicionam maior flexibilidade e poder ao motor de expressão, e em todos os lugares onde ele é usado no QGIS. Desta vez, adicionamos um conjunto de novas funções que tornam super fácil operar em nomes de arquivos e caminhos.

Novas funções de expressão desenvolvidas por Nyall Dawson da North Road:
- **base_file_name:** Retorna o nome base do arquivo sem o diretório ou a extensão do arquivo.
- **file_exists:** Retorna verdadeiro se um arquivo existe
- **file_name:** Retorna o nome do arquivo a partir de um caminho completo
- **file_path:** Retorna o diretório/caminho a partir de um caminho de arquivo completo
- **file_size:** Retorna o tamanho de um arquivo
- **file_suffix:** Retorna o sufixo/extensão de um arquivo
- **is_directory:** Retorna verdadeiro se o caminho do arquivo for um diretório
- **is_file:** Retorna verdadeiro se o caminho do arquivo for um arquivo

Novas funções de expressão desenvolvidas por Mathieu Pellerin da iMHere Asia:
- **array_all:** Retorna verdadeiro se uma matriz contiver todos os valores de uma determinada matriz.
- **concatenate_unique:** Retorna todas as strings únicas de um campo ou expressão unidas por um delimitador.

![image18](images/entries/e83795c8c525c092fa9b68172ecdf9f713e5f15a.webp)
### Recurso: Novo método de agregação: concatenate_unique
Adicionamos uma nova função `concatenate_unique()` ao motor de expressão (e ao algoritmo \"aggregate\" do Processamento) para dar suporte à concatenação apenas de valores únicos de uma lista ou conjunto de feições.

![image19](images/entries/77c53d02f719feaf03e7e3d9cea8468645aa81e3.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
## Digitalização
### Recurso: Elemento flutuante para entrada avançada próxima ao cursor
Para facilitar o uso das ferramentas de Digitalização Avançada existentes, adicionamos uma opção para mostrar os valores atuais de distância/ângulo/x/y como uma exibição flutuante próxima ao cursor do mouse.

![image20](images/entries/c0703ea4a49115bfb398d174aa727c7e0fc67240.gif)

Este recurso foi financiado por [Kanton Schaffhausen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Este recurso foi desenvolvido por [Olivier Dalang e OPENGIS.ch](https://www.opengis.ch)
### Recurso: Adição encadeada de vértice no ponto final
No QGIS 3.0, adicionamos a capacidade de estender uma feição de linha existente clicando em um indicador \"+\" no início ou no final de feições de linha ao usar a ferramenta de nó. A versão 3.8 estende essa funcionalidade permitindo a adição de mais de um vértice usando o botão \"+\".

![image21](images/entries/a58caabea738a7e34529b9aeb2bb1d4cd307cf50.gif)

Este recurso foi financiado por [Kanton Schaffhausen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Este recurso foi desenvolvido por [Olivier Dalang e OPENGIS.ch](https://www.opengis.ch)
### Recurso: Melhorias no editor de vértices
Para esta versão, melhoramos o editor de vértices para que agora ele vincule corretamente os *vértices selecionados na tela* com os *vértices para edição manual de coordenadas na tabela*.

![image22](images/entries/e518f5fc5b2decdbaba6272249cdfb3b6c2ad2fe.gif)

Este recurso foi financiado pelo [Grupo de Usuários do QGIS na Suíça](https://qgis.ch)

Este recurso foi desenvolvido por [Denis Rouzaud, OPENGIS.ch](https://www.opengis.ch)
## Formulários e Widgets
### Recurso: Permitir navegação pela lista de feições
| arrows allow browsing the feature list in the attribute table in form view | as setas permitem navegar pela lista de feições na tabela de atributos na visualização de formulário | a feição editada atual pode ser destacada e a tela do mapa movida ou ampliada automaticamente
### Recurso: Elemento de formulário HTML
Graças ao generoso patrocínio da A.R.P.A Piemonte (uma das agências ambientais regionais italianas), desenvolvemos um novo elemento de formulário com corpo HTML e acesso a valores de feições e expressões.

![image23](images/entries/3932162893e8bb8d20d284d7a99ead2de9dac601.gif)

Este recurso foi financiado por [A.R.P.A. Piemonte](http://www.arpa.piemonte.it)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it)
### Recurso: Cor de fundo personalizada para elementos de formulário
Graças ao generoso patrocínio da A.R.P.A Piemonte (uma das agências ambientais regionais italianas), finalmente libertamos você do tédio dos fundos cinzas.

![image24](images/entries/8627ae1acd4ed30ae116e3b79679ecb5cad3241a.gif)

Este recurso foi financiado por [A.R.P.A. Piemonte](http://www.arpa.piemonte.it)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it)
### Recurso: Navegar pelas feições na visualização de formulário da tabela de atributos
Adicionamos a possibilidade de navegar pelos atributos das feições em uma camada. Isso torna os fluxos de trabalho para *gerenciamento de ativos* **muito** mais fáceis! Você pode:
1. Definir um filtro
2. Busca em todas as feições que coincidem
3. Revisar e ajustar

Você também pode mover e aplicar zoom à geometria da feição ou destacar a feição atual enquanto navega.

(Isso substitui o complemento ItemBrowser anterior por funcionalidade integrada equivalente.)

![image25](images/entries/f034aaf2a173be885b5f8fca36e3b577795ad1de.webp)

Este recurso foi financiado por [regioDATA](https://www.regiodata-gmbh.de/)

Este recurso foi desenvolvido por [Denis Rouzaud, OPENGIS.ch](https://www.opengis.ch)
## Processamento
### Recurso: Adicionar a opção \"Salvar estilos de camada no GeoPackage\" para o algoritmo Empacotar camadas
O QGIS adora o GeoPackage, então provavelmente não é surpresa que cada nova versão do QGIS traga melhorias no manuseio de GeoPackage! Na versão 3.8, aprimoramos o algoritmo de Processamento \"Empacotar camadas\" para que agora ele permita incorporar os estilos da camada atual diretamente nas camadas empacotadas!

![image26](images/entries/ebabefc4ccc4b71dcffda0508834b709fddec635.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Análise de Sobreposição
Este novo algoritmo de Processamento calcula a área e a porcentagem de cobertura com que as feições de uma camada de entrada são sobrepostas por feições de uma seleção de camadas de sobreposição. Novos atributos são adicionados à camada de saída informando a área total de sobreposição e a porcentagem da feição de entrada sobreposta por cada uma das camadas de sobreposição selecionadas.

Esta é uma solicitação de tarefa SIG bastante comum, mas cheia de armadilhas para usuários inexperientes, e a quantidade de trabalho manual com dados normalmente feita pelos usuários para calcular esses números pode frequentemente levar a erros e resultados imprecisos. Queremos tornar a análise espacial o mais fácil e à prova de falhas possível, então adicionamos a Análise de Sobreposição como uma ferramenta integrada que permite que esta tarefa seja feita em uma única etapa, sem o risco de erro humano.

![image27](images/entries/d265fa2b9bab9184d25244f0cd8aececb5136e66.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Permitir arredondamento de valores em Extrair Extensão da Camada
Adicionamos um parâmetro ao algoritmo de Processamento \'Extrair Extensão da Camada\' para arredondar as coordenadas da caixa delimitadora de extensão para um determinado intervalo. Durante o arredondamento, a caixa delimitadora só será ampliada, para garantir que ela sempre cubra o conjunto de dados de entrada. (Ou seja, as coordenadas mínimas x e y são arredondadas para baixo e as coordenadas máximas x e y são arredondadas para cima).

![image28](images/entries/6b783ea6f8bb83c8f45844681ed7221126be4782.webp)

Este recurso foi desenvolvido por Raymond Nijssen
### Recurso: Novas opções para preenchimento automático no Processamento em lote
No QGIS 3.8, movemos a funcionalidade existente de \"clique duplo no cabeçalho da coluna\" para preencher valores para baixo para um novo botão \"Preenchimento automático\" no diálogo de Processamento em lote, tornando esse recurso muito mais descobrível pelos usuários (suspeitamos que muitos usuários faziam ideia de que esse atalho útil sequer existia!). Além disso, adicionamos MUITAS novas funcionalidades para preencher facilmente a tabela em lote. Elas incluem:
- Parâmetros de arquivo ou camada agora podem ser preenchidos em lote pesquisando arquivos em um diretório com um padrão de nome de arquivo correspondente (incluindo pesquisas recursivas!). Já precisou converter automaticamente centenas de Shapefiles de um conjunto de pastas? Agora é fácil fazer isso!
- Uma opção para adicionar valores calculados a partir de uma expressão do QGIS, permitindo que valores complexos baseados em intervalos sejam adicionados ao diálogo (p.ex., valores de 100-1000, aumentando em 50)
- Uma opção \"Calcular por Expressão\" permite atualizar células existentes da tabela em lote usando os resultados de uma expressão do QGIS. Essas expressões podem utilizar livremente outros valores de parâmetros das linhas em lote de entrada, facilitando a criação do nome exato do arquivo de saída desejado com base nos valores de outras colunas em uma linha em lote.

![image29](images/entries/e20e687223b884d70737f09130f0e9792974eed6.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Gerar blocos XYZ raster
Adicionamos um algoritmo totalmente novo para gerar blocos \"XYZ\" raster usando o projeto QGIS atual. As imagens dos blocos podem ser salvas como imagens individuais em uma estrutura de diretórios ou como um único arquivo no formato \"MBTiles\".

![image30](images/entries/b9af6c101c6c22836c4dec3b78a6ce3d6b7e1bcd.webp)

Este recurso foi financiado por Hansestadt Herford, SWK mbH, Datenbankgesellschaft mbH

Este recurso foi desenvolvido por [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Recurso: Ressurreição do provedor OTB
O QGIS 3.8 traz de volta o provedor de Processamento OTB, que foi removido na atualização do QGIS 3.0. O provedor foi atualizado para usar todas as novidades disponíveis no Processamento no QGIS 3 e está novamente disponível nativamente para todos os seus requisitos de análise de imagens!

(*Note that OTB is a third party dependency which must be manually installed by users. Instructions on installing OTB are available \`here \<https://gitlab.orfeo-toolbox.org/orfeotoolbox/qgis-otb-plugin#open-processing-settings\>\`\_\_*)

![image31](images/entries/77dfad7d869283213cfc54a96e5ced2ad69d259a.webp)

Este recurso foi desenvolvido por Rashad Kanavath
### Recurso: Variáveis de expressão para um modelo
Adicionamos um novo painel acoplável "Variáveis do Modelo" ao editor de modelos, permitindo que você crie e defina variáveis de expressão personalizadas para uso em seus modelos de Processamento. Essas variáveis estão disponíveis em qualquer lugar onde as expressões sejam avaliadas dentro do modelo, para que você possa usá-las como valores de parâmetro de entrada para algoritmos filhos, dentro de parâmetros dinâmicos definidos por dados, etc.

O principal caso de uso aqui é para modelos que usam um valor constante em várias etapas do modelo (p.ex., \@target_resolution: uma resolução de raster de destino, \@max_simplification: um valor de simplificação para feições de entrada vindas de diferentes fontes, etc.). Anteriormente, você precisaria procurar e substituir esses valores em vários locais quando quisesse ajustá-los. Ao substituí-los por variáveis em seu modelo, você tem apenas um único lugar onde precisa editar esses valores quando quiser ajustá-los!

As variáveis de modelo são armazenadas dentro de um modelo de Processamento individual e não são expostas fora do diálogo do designer de modelos.

![image32](images/entries/dfd820ccdc499878a5d7c818f03cd2d586311945.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Interface de modelador melhorada
Adicionamos inúmeras melhorias de usabilidade ao Modelador Gráfico de Processamento, incluindo
- A adição de dicas de ferramentas úteis ao passar o mouse sobre os componentes do modelo
- Algoritmos e entradas conectados a componentes do modelo são destacados conforme você passa o mouse sobre diferentes partes do modelo, tornando muito mais fácil visualizar o fluxo do modelo e as conexões dentro de modelos complexos
- Os tipos de parâmetros de entrada agora são mostrados no título do diálogo de definição de parâmetros
- O tipo de dado para parâmetros numéricos agora pode ser especificado, permitindo entradas apenas de números inteiros para modelos

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Sinalização de algoritmos com problemas conhecidos
Por padrão, agora ocultamos algoritmos de terceiros com problemas conhecidos na caixa de ferramentas de Processamento, ajudando você a evitar frustrações (ou resultados enganosos) ao executar esses algoritmos. Uma nova configuração na tela de opções de Processamento permite que esses algoritmos sejam exibidos, mas eles serão destacados na caixa de ferramentas com um ícone de aviso. Use por sua conta e risco!

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Algoritmos lógicos booleanos OR/AND para raster
Na versão 3.8, adicionamos novos algoritmos que calculam o OU (OR) ou E (AND) booleano para um conjunto de rasters de entrada. Para AND, se todos os rasters de entrada tiverem um valor diferente de zero para um pixel, esse pixel será definido como 1 no raster de saída, caso contrário, será definido como 0. Para OR, se QUALQUER um dos rasters de entrada tiver um valor diferente de zero para um pixel, esse pixel será definido como 1 no raster de saída, caso contrário, 0.

Um parâmetro de camada de referência permite que você especifique uma camada raster existente para usar como referência ao criar o raster de saída. O raster de saída terá a mesma extensão, SRC e dimensões de pixel desta camada.

Por padrão, um pixel sem dados (nodata) em QUALQUER uma das camadas de entrada resultará em um pixel sem dados (nodata) no raster de saída. Se você marcar a opção 'Tratar valores nodata como falso', as entradas sem dados serão tratadas da mesma forma que um valor de entrada 0.

Esses novos algoritmos tornam o cálculo de lógica booleana raster muito mais simples, sem a complexidade de usar a calculadora raster. Eles também são escaláveis dinamicamente para qualquer número de rasters de entrada (ao contrário da calculadora raster), sendo muito mais flexíveis quando usados em seus modelos de Processamento.

Este recurso foi financiado pela SMEC / SJ

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Novos tipos de parâmetros de entrada para Layouts de Impressão e Itens de Layout de Impressão
Ao adicionar novos tipos de parâmetro para Layouts de Impressão e itens de Layout de Impressão, abrimos o QGIS 3.8 para um mundo totalmente novo de algoritmos de Processamento que operam em layouts de impressão. Esses novos tipos de parâmetros permitem a criação de algoritmos de Processamento e modelos gráficos que solicitam aos usuários que selecionem um layout de impressão e/ou um item no layout quando executados.

Este recurso foi financiado pela SMEC / SJ

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Novo tipo de parâmetro para Escalas de Mapa
Adicionamos um novo tipo de parâmetro especificamente para escalas de mapa, QgsProcessingParameterScale. Os valores de escala são avaliados usando self.parameterAsDouble, que retorna o denominador da escala do mapa (correspondendo ao padrão em outras partes da API do QGIS).

Os parâmetros de escala são exibidos aos usuários usando o QgsScaleWidget padrão, que inclui a caixa de combinação de escalas predefinidas e um botão de atalho para corresponder à escala do mapa atual. A adição deste novo tipo de parâmetro permite criar algoritmos de Processamento e modelos que exigem uma escolha de escala em tempo de execução.

Este recurso foi financiado pela SMEC / SJ

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Tratamento aprimorado de parâmetro "ponto"
Melhoramos o fluxo de trabalho para algoritmos com um parâmetro de entrada "ponto". Ao selecionar a coordenada do ponto a partir de um mapa, agora você pode aproveitar as ferramentas de aderência (snapping) do QGIS, permitindo corresponder exatamente o parâmetro de ponto à fronteira de uma feição.

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Novo algoritmo "Extensão do Mapa do Layout de Impressão para Camada"
Aproveitando as novas facilidades para acessar Layouts de Impressão no Processamento, adicionamos um novo algoritmo que cria uma camada de polígono contendo a extensão de um item de mapa do layout de impressão. A camada de saída também inclui atributos úteis que especifiquem o tamanho do mapa (em unidades do layout), escala e rotação.

Se você sempre quis criar um indicador de visão geral avançado e as ferramentas de layout embutidas não foram suficientes --- este novo algoritmo é para você!

![image33](images/entries/a10b7ebe75528742860a666be9de2d1365de3b73.webp)

Este recurso foi financiado pela SMEC / SJ

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Adicionar campos X/Y à camada
Este novo algoritmo é um atalho prático para adicionar campos X e Y (ou latitude/longitude) a uma camada de pontos. Você pode até calcular os valores X/Y usando um sistema de referência de coordenadas diferente da camada (p.ex., criando campos de latitude/longitude para uma camada em um SRC projetado).

![image34](images/entries/5633452beec85bb6486092463af4553c02aa6165.webp)

Este recurso foi financiado pela SMEC / SJ

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Algoritmo "Unir atributos pelo mais próximo"
Agora você pode realizar uniões de K-vizinhos mais próximos a partir da caixa de ferramentas de Processamento!

O QGIS 3.8 traz um novo algoritmo que pega uma camada vetorial de entrada e cria uma nova camada vetorial com atributos adicionais em sua tabela de atributos. Os atributos adicionais e seus valores são obtidos de uma segunda camada vetorial, onde as feições são unidas encontrando as feições mais próximas de cada camada.

Por padrão, apenas a única feição mais próxima é unida, mas, opcionalmente, a união pode usar as feições vizinhas n-mais próximas. Se uma distância máxima for especificada, apenas as feições mais próximas do que essa distância serão correspondidas.

![image35](images/entries/f78e2f7a712f8a5cc1d5e9e20b4bb378598c1180.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Algoritmo r.geomorphon do GRASS
A equipe principal do GRASS tem trabalhado arduamente na criação de um novo Módulo GRASS para análise de terreno --- \"r.geomorphon\". Na versão 3.8, expomos seus esforços por meio de uma nova ferramenta de Processamento, que calcula geomorfons (formas de terreno) e geometria associada usando uma abordagem de aprendizado de máquina (machine learning).

![image36](images/entries/a0026a05eea40004dfd250cf1a2ff492fdeb1b58.webp)
### Recurso: Algoritmo de pansharpening da GDAL
Outra ferramenta de terceiros que adicionamos à caixa de ferramentas de Processamento no QGIS 3.8 é a ferramenta de pansharpening da GDAL. Agora é fácil aproveitar esta ferramenta rápida e poderosa em seus scripts e modelos de análise de Processamento.

![image37](images/entries/35c02288524968f8ea021f9a64fcd64b9ec328f9.webp)

Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Novo parâmetro de prefixo de campos para algoritmos de sobreposição
Adicionamos o parâmetro de prefixo de campos da camada de sobreposição para os seguintes algoritmos:
- algoritmo de intersecção
- algoritmo de intersecção de linhas
- algoritmo de diferença simétrica
- algoritmo de união

Isso pode ser muito útil para evitar renomeações arbitrárias de campos conflitantes ao mesclar camadas.

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
## Navegador
### Recurso: Acesso direto a planilhas de arquivos XLSX/ODS
O QGIS 3.8 traz ainda mais poder para o painel de navegação, e agora exibe todas as planilhas de arquivos de planilha (p.ex., arquivos do Microsoft Excel e LibreOffice Calc) na árvore de arquivos do navegador.

![image38](images/entries/f311137d05c73b9ba673d6b68669b7117589dacd.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Geral
### Recurso: Projetos do QGIS dentro de arquivos GeoPackage
Já dissemos que o QGIS ama o GeoPackage? Precisa de mais provas disso? Bem, no QGIS 3.8, adicionamos a capacidade de armazenar projetos do QGIS diretamente dentro de arquivos GeoPackage! Agora você pode criar um GeoPackage totalmente autossuficiente que incorpora um Projeto QGIS E todos os dados usados pelo projeto. (Vamos ver os Shapefiles acompanharem esse!)

![image39](images/entries/8750f1c2e3c3919926fd2cb97488da071f7efc85.webp)

Este recurso foi financiado por [QCooperative](https://www.qcooperative.net)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it)
### Recurso: Tratamento de Transformação de Coordenadas Muito Melhorado
Graças ao trabalho subjacente das equipes incansáveis do PROJ e da GDAL, o QGIS agora traz grandes melhorias nas capacidades geodésicas e de transformação! Os destaques incluem:
- O banco de dados de SRC do PROJ é agora usado para preencher as listas de seleção de SRC do QGIS, removendo o banco de dados personalizado que usávamos em lançamentos anteriores. Isso significa que TODA a responsabilidade pelas definições de SRC e sua atualização permanece onde pertence, no nível superior da biblioteca PROJ -- e, consequentemente, você pode esperar que as definições de SRC do QGIS correspondam mais de perto às definições oficiais, e novas definições de SRC serão adicionadas muito mais rápido do que em lançamentos anteriores. Essa mudança também significa que teremos uma correspondência exata para o tratamento de projeções como todas as outras ferramentas geoespaciais de código aberto que concluíram a migração para a versão mais recente do PROJ, como o GDAL 3.0.
- Agora confiamos inteiramente na lógica maravilhosa do PROJ para gerar a melhor operação de coordenadas para transformar entre pares de SRC. Isso significa (entre outras coisas), que apoiamos corretamente coisas complexas como operações que exigem um "datum pivô", p.ex. transformação para e a partir dos sistemas de coordenadas GDA2020.
- Em vez da abordagem mais antiga que o QGIS usava para transformações de datum (carregando nossa própria tabela de quando os arquivos de mudança de grade podem ser usados), agora usamos o PROJ para determiná-los. Isso altera consideravelmente a interface de usuário exibida quando um usuário opta por selecionar manualmente uma transformação a ser usada quando existem várias transformações, e agora mostramos uma lista simplificada de caminhos disponíveis (e indisponíveis).
- Também usamos o banco de dados do PROJ para popular listas de elipsoides disponíveis para uso em cálculos de distância e área. Isso limpou consideravelmente as opções de elipsoide e adicionou muitas definições de elipsoides adicionais como resultado.
- A experiência do usuário para notificar os usuários sobre problemas em transformações de coordenadas foi bastante melhorada, p.ex., os usuários agora são alertados quando uma transformação mais precisa é possível, mas não utilizável em seu sistema (devido à falta de arquivos de mudança de grade .GSB). Sempre que possível, apresentamos aos usuários links diretos para download para obter esses arquivos de mudança de grade necessários/desejados. A intenção aqui é garantir que os usuários sejam informados quando as transformações puderem ser melhoradas, em vez de retornar silenciosamente a opções menos precisas.
- Os usuários também têm agora a opção de colocar arquivos de mudança de grade em uma pasta "proj" sob o seu perfil de usuário do QGIS. Esta alteração significa que os usuários podem instalar arquivos de mudança de grade e disponibilizá-los no QGIS sem exigir direitos administrativos.
- Também concluímos um projeto que começou na preparação para a versão 3.0, que garante que as configurações de caminhos de transformação específicos do projeto sejam respeitadas corretamente EM TODA PARTE onde uma transformação de coordenadas é realizada. Isso também significa que estamos prontos para o próximo estágio no tratamento de transformações de coordenadas baseadas em tempo 4D (quando estas começarem a chegar em 2020 e além).

Muito disso só é possível graças às melhorias nas bibliotecas subjacentes PROJ e GDAL, que chegaram como resultado do esforço GDAL "barn raising". No lado do QGIS, foi POSSÍVEL APENAS graças ao financiamento do ICSM australiano.

Este recurso foi financiado por [ICSM](https://www.icsm.gov.au/)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Provedores de dados
### Recurso: provedor postgres: adicionar suporte a colunas de identidade geradas
Este recurso foi desenvolvido por jef-n
### Recurso: Suporte a listas de strings para camadas compatíveis
O QGIS 3.8 agora suporta totalmente camadas baseadas em disco com campos de lista de strings, permitindo que você aproveite o tratamento flexível do QGIS de tipos de campo de lista com esses formatos.

Esse recurso foi desenvolvido por Mathieu Pellerin
### Recurso: Tratamento de ArcGIS MapServer Muito Melhorado
Reconstruímos o provedor ArcGIS MapServer, adicionando melhorias significativas em relação às versões anteriores:
- Camadas em mosaico agora são carregadas progressivamente, com feedback imediato
- Otimizamos significativamente o provedor, resultando em redesenhos de mapas muito mais rápidos
- As camadas do MapServer agora respeitam corretamente as configurações de autenticação e as configurações de referenciador HTTP.
- Serviços "aninhados" são exibidos corretamente no painel de navegação do QGIS
- Serviços ImageServer podem ser adicionados usando o provedor

Resultado final: As camadas do MapServer estão agora extremamente fluidas no QGIS!

Este recurso foi desenvolvido por Nyall Dawson (North Road) & Mathieu Pellerin (iMHere Asia)
### Recurso: SQL Server: manipular geometrias v2, incluindo geometrias curvas e Z/M
Usuários do SQL Server, regozijem-se: o QGIS agora suporta totalmente tipos de geometria curva (e outros campos de geometria "versão 2")!

Nas versões anteriores do QGIS, o provedor SQL Server lidava apenas com geometrias do tipo versão 1 e só conseguia mostrar tipos de feições retas. Na versão 3.8, adicionamos suporte total a geometrias da versão 2. Esta alteração também permite suporte total a tipos de geometria habilitados para Z ou M! Adicionalmente, corrigimos vários problemas conhecidos com tipos de campos geográficos.

Este recurso foi desenvolvido por [Tamas Szekeres](https://github.com/szekerest)
### Recurso: WMS: Definir um filtro para várias camadas
Às vezes, você precisa definir o mesmo filtro para cada camada selecionada ao fazer uma solicitação WMS (p.ex. ao acessar dados específicos do usuário). Nas versões anteriores do QGIS, tínhamos que definir o filtro usando o formato:

`&FILTER=layer1:"column1" = 'value1';layer2:"column1" = 'value1';layer3:"column1" = 'value1'`

Com o QGIS 3.8, simplificamos isso e agora permitimos o formato de filtro:

`&FILTER=layer1,layer2,layer3:"column1" = 'value1'`

Este recurso foi financiado por VEOLIA

Este recurso foi desenvolvido por [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Recurso: Suporte para curvas na exportação DXF
Agora você pode exportar camadas de geometria curva para o formato DXF sem segmentar as feições --- sem mais perda de curvas!

![image41](images/entries/d0543abc36459754e4e3630e3703f0f1169ba7b3.webp)

Este recurso foi financiado por [Kanton Schaffhausen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Este recurso foi desenvolvido por Jürgen Fischer em colaboração com Matthias Kuhn
## QGIS Server
### Recurso: Permitir configurar o tamanho para GetLegendGraphics
| For this release we improved how the legend for QGIS servers handles the size of symbols which are scaled by map units. | Sempre que possível, o servidor determinará o tamanho da legenda com base na tela do mapa e na resolução. Mais ainda, para casos em que esta informação não está disponível na requisição GetLegend, agora é possível configurar uma *escala padrão* no projeto; os símbolos na legenda serão então desenhados no tamanho que terão quando renderizados nesta escala.

Este recurso foi desenvolvido por [David Signer, OPENGIS.ch](https://www.opengis.ch)
## Complementos
### Recurso: Suporte para dependências de complementos
No QGIS 3.8, introduzimos um recurso muito procurado pelos desenvolvedores de complementos do QGIS: a capacidade de especificar dependências para seus complementos.

Para adicionar uma dependência de complemento, você pode usar os novos metadados "plugin_dependencies". O formato é uma lista separada por vírgulas de nomes de complementos semelhantes ao PIP (com versão opcional). P.ex:

`plugin_dependencies=GeoCoding,IPyConsole==1.9`

O exemplo acima exigirá:
- Qualquer versão do GeoCoding
- Versão 1.9 do IPyConsole

Quando um complemento é instalado, os metadados são analisados e o usuário receberá um diálogo listando as dependências. O usuário pode então decidir o que fazer com as dependências:
- Instalar
- Upgrade/downgrade
- Não fazer nada

![image40](images/entries/28da67ad96ccda7a8a64b261db17bf33be4b3f69.gif)

Este recurso foi financiado por [GISCE TI](https://gisce.net/)

Este recurso foi desenvolvido por [Alessandro Pasotti](http://www.itopen.it/)
## Programabilidade
### Recurso: Suporte à sintaxe SQL REGEXP para o provedor spatialite e conexões python
Habilitamos o uso de REGEX com o provedor spatialite. (Isso é muito útil ao definir filtros!). Também adicionamos suporte para esta sintaxe através de quaisquer conexões python feitas por meio da API "spatialite_connection" de Qgis.utils — permitindo que você use REGEXP em suas consultas SQL de dentro do DB Manager.

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Pesquisa de vizinho mais próximo em QgsSpatialIndex
Adicionamos uma API para permitir pesquisa de vizinho mais próximo precisa baseada em buscas de QgsGeometry para QgsGeometry via QgsSpatialIndex. Nas versões anteriores do QGIS, apenas pesquisas de vizinho mais próximo de ponto para geometria eram possíveis. Mas com esta alteração, você pode usar com segurança e precisão o QgsSpatialIndex para determinar os vizinhos mais próximos entre quaisquer tipos de geometria.

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Correções Importantes
### Função: Correção de bugs por Alessandro Pasotti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| Resultados incorretos na Calculadora Raster | [#21405](https://issues.qgis.org/issues/21405) | corrigido no master |  |
| QGIS Server ignora a ordem de renderização personalizada ao carregar o grupo pai | [#21917](https://issues.qgis.org/issues/21917) | [PR #9878](https://github.com/qgis/QGIS/pull/9878) | Feito |
| Cliente WMS: GetFeatureInfo no formato JSON não exibe valores de atributos numéricos | [#21735](https://issues.qgis.org/issues/21735) | [PR #9879](https://github.com/qgis/QGIS/pull/9879) | Feito |
| Interrupção ao adicionar um novo campo ao shapefile | [#22100](https://issues.qgis.org/issues/22100) |  |  |
| Prioridade na rotulagem não fica desativada (cinza) quando as configurações definidas por dados estão habilitadas | [#22077](https://issues.qgis.org/issues/22077) | Inválido |  |
| \$length retorna valor incorreto | [#22105](https://issues.qgis.org/issues/22105) | funciona para mim (e para todo mundo) |  |
| Elemento de referência de relação exibe feição incorreta na "identificação no mapa" | [#22071](https://issues.qgis.org/issues/22071) |  |  |
| Compositor de mapas: problema no atributo HTML \"href\" na saída PDF | [#22075](https://issues.qgis.org/issues/22075) | não será corrigido |  |
| Problema exportando a camada raster para o Geopackage | [#20848](https://issues.qgis.org/issues/20848) | [PR #10036](https://github.com/qgis/QGIS/pull/10036) | Feito |
| Criar novo shapefile vetorial POLYGON | [#22107](https://issues.qgis.org/issues/22107) | Inválido |  |
| Erro em Python ao \"Exportar para PostgreSQL\" se o esquema tiver uma letra maiúscula em seu nome | [#22035](https://issues.qgis.org/issues/22035) | [PR #10063](https://github.com/qgis/QGIS/pull/10063) |  |
| Elemento de referência de relação exibe feição incorreta na "identificação no mapa" | [#22071](https://issues.qgis.org/issues/22071) | [PR #10047](https://github.com/qgis/QGIS/pull/10047) | Feito |
| O DB Manager importa dados incorretos | [#22033](https://issues.qgis.org/issues/22033) | [PR #10077](https://github.com/qgis/QGIS/pull/10077) | Feito |
| Interrupção do QGIS ao filtrar uma camada com um campo de anexo | [#21775](https://issues.qgis.org/issues/21775) | Corrigido por Nyall |  |
| Calculadora raster, abs() não funciona | [#29824](https://github.com/qgis/QGIS/issues/29824) | [PR #29965](https://github.com/qgis/QGIS/pull/29965) | Feito |
| Link URL de arquivo válido falha na janela Identificar | [#29879](https://github.com/qgis/QGIS/issues/29879) | [PR #29967](https://github.com/qgis/QGIS/pull/29967) | Feito |
| QgsProject.instance().clear() causa interrupção no QGIS quando a janela do LayoutDesigner está aberta | [#29821](https://github.com/qgis/QGIS/issues/29821) | [PR #29968](https://github.com/qgis/QGIS/pull/29968) | Feito |
| QGIS Server WFS DescribeFeatureType anuncia campos virtuais de precisão dupla como inteiro | [#29767](https://github.com/qgis/QGIS/issues/29767) | [PR #29970](https://github.com/qgis/QGIS/pull/29970) | Feito |
| QGIS trava ao exportar um modelo | [#29798](https://github.com/qgis/QGIS/issues/29798) | [PR #29981](https://github.com/qgis/QGIS/pull/29981) | Feito |
| A exportação do atlas como imagem falha quando o nome do arquivo da expressão contém ponto | [#29980](https://github.com/qgis/QGIS/issues/29980) | [PR #29983](https://github.com/qgis/QGIS/pull/29983) | Feito |
| Os botões para ajustar o tamanho do marcador na aba de digitalização do diálogo de configurações gerais não funcionam | [#29987](https://github.com/qgis/QGIS/issues/29987) | [PR #29991](https://github.com/qgis/QGIS/pull/29991) |  |
| O Compositor de Mapas causa interrupção no QGIS ao copiar uma mistura de elementos no layout de página | [#29747](https://github.com/qgis/QGIS/issues/29747) | [PR #30017](https://github.com/qgis/QGIS/pull/30017) | A Fazer |
| QGIS trava com visões do PostgreSQL | [#29673](https://github.com/qgis/QGIS/issues/29673) | não é possível reproduzir e não é possível solicitar feedback |  |
| Navegador - o atalho da pasta \"Início do projeto\" não aparece quando um novo projeto é salvo | [#29919](https://github.com/qgis/QGIS/issues/29919) | [PR #30025](https://github.com/qgis/QGIS/pull/30025) | A Fazer |
| Interrupção ao chamar QgsRasterHistogram.histogramVector | [#29700](https://github.com/qgis/QGIS/issues/29700) | [PR #30033](https://github.com/qgis/QGIS/pull/30033) | Feito |
| Não oferecer \"Importar configurações do Qgis2?\" se tais configurações não existirem | [#30082](https://github.com/qgis/QGIS/issues/30082) | [PR #30092](https://github.com/qgis/QGIS/pull/30092) | Feito |
| No gpkg, o construtor de consultas evita a geração automática de feição colada com o mesmo fid que a feição oculta | [#30062](https://github.com/qgis/QGIS/issues/30062) | [PR #30096](https://github.com/qgis/QGIS/pull/30096) | A Fazer |
| Arrastar e soltar geopackage do sistema de arquivos para o mapa perde camadas vetoriais, perde nomes para camadas raster | [#30050](https://github.com/qgis/QGIS/issues/30050) | [PR #30098](https://github.com/qgis/QGIS/pull/30098) | Feito |
| QGIS trava ao tentar identificar uma camada com campos duplicados | [#29937](https://github.com/qgis/QGIS/issues/29937) | [PR #30100](https://github.com/qgis/QGIS/pull/30100) | A Fazer |
| as propriedades da etiqueta não serão salvas nos arquivos de projeto (buffer e plano de fundo) | [#29882](https://github.com/qgis/QGIS/issues/29882) | funciona para mim em release-3_4 e master |  |
| Salvar edições em uma camada com campo JSON gera um erro | [#30131](https://github.com/qgis/QGIS/issues/30131) | [PR #30137](https://github.com/qgis/QGIS/pull/30137) | Arriscado? |
| Configurações do elemento de relação de valor perdidas na importação do arquivo de definição de camada | [#30115](https://github.com/qgis/QGIS/issues/30115) | [PR #30151](https://github.com/qgis/QGIS/pull/30151) | Arriscado? |
| Não é possível adicionar novas feições no QGIS para tabela PostGIS usando sequência para gid. Tipo de dados serial: \'estouro de inteiro\' | [#30041](https://github.com/qgis/QGIS/issues/30041) | [PR #30184](https://github.com/qgis/QGIS/pull/30184) | Feito |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it/)
### Recurso: Correção de bugs por Alexander Bruy
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| v.net.distance - coluna de custo do nó | [#22013](https://issues.qgis.org/issues/22013) | [PR #10060](https://github.com/qgis/QGIS/pull/10060) | Feito |
| a conversão de shapefile para raster não funciona | [#21922](https://issues.qgis.org/issues/21922) |  |  |
| GRASS r.in.lidar.info, só é possível escolher *.txt e não o *.las pretendido | [#21910](https://issues.qgis.org/issues/21910) | [PR #10061](https://github.com/qgis/QGIS/pull/10061) | Feito |
| Análise de Imagem SAGA OpenCV | [#21746](https://issues.qgis.org/issues/21746) |  |  |
| A ferramenta SAGA \"saga split rgb bands\" não está dentro de nenhum grupo de ferramentas (SAGA) | [#21849](https://issues.qgis.org/issues/21849) | [PR #10062](https://github.com/qgis/QGIS/pull/10062) | Feito |
| r.sun não pode ser executado porque chama duas Opções incompatíveis | [#21637](https://issues.qgis.org/issues/21637) | [PR #10074](https://github.com/qgis/QGIS/pull/10074) | Feito |
| i.segment (GRASS 7.4.2) produz apenas um raster de qualidade (Goodness Raster), mas nenhum raster segmentado | [#20646](https://issues.qgis.org/issues/20646) | funciona bem no master e 3.4 |  |
| Filtro de maioria (SAGA) retorna resultados com erro se a entrada for .tif | [#22118](https://issues.qgis.org/issues/22118) | Inválido |  |
| Interface de processo em lote do Processamento: não há como voltar | [#16893](https://issues.qgis.org/issues/16893) | [PR #10080](https://github.com/qgis/QGIS/pull/10080) | Feito |
| Erro ao renomear coluna do PostGIS no DB Manager | [#21425](https://issues.qgis.org/issues/21425) | [PR #10082](https://github.com/qgis/QGIS/pull/10082) | não necessário |
| Quebra de linha não funciona em dicas de mapa (maptips) | [#21388](https://issues.qgis.org/issues/21388) | [PR #10081](https://github.com/qgis/QGIS/pull/10081) | Feito |
| Estilos armazenados em arquivos QML com o mesmo nome da camada não são mais carregados automaticamente | [#21691](https://issues.qgis.org/issues/21691) | [PR #14660](https://github.com/qgis/QGIS/pull/14660) | Feito |
| O QGIS 3.4.6 travou quando tentei classificar uma camada | [#21693](https://issues.qgis.org/issues/21693) | [PR #29951](https://github.com/qgis/QGIS/pull/29951) | Feito |
| Tabela fixa não funciona em Filtro definido pelo usuário (SAGA) | [#29999](https://github.com/qgis/QGIS/issues/29999) | [PR #30001](https://github.com/qgis/QGIS/pull/30001) | Feito |
| Versionamento do DB Manager: a visão \_current carece de chave primária | [#25888](https://github.com/qgis/QGIS/issues/25888) | [PR #30045](https://github.com/qgis/QGIS/pull/30045) |  |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Este recurso foi desenvolvido por [Alexander Bruy](https://bruy.me/)
### Recurso: Correção de bugs por Victor Olaya
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| A \"iteração\" do Processamento não funciona mais | [#21524](https://issues.qgis.org/issues/21524) | [PR #10078](https://github.com/qgis/QGIS/pull/10078) |  |
| erro de tipo de parâmetro no Filtro Gaussiano do SAGA | [#21797](https://issues.qgis.org/issues/21797) | [Commit](https://github.com/qgis/QGIS/commit/83e6dd3efe302de4749d68be23217d8dd4e667d2) |  |
| A Matriz de Distância não mantém o tipo de dados e a precisão para a Camada de pontos de entrada em Linear (N\*k x 3) | [#21501](https://issues.qgis.org/issues/21501) |  |  |
| O Processamento \"Construir vetor virtual\" agora falha em determinados casos | [#21519](https://issues.qgis.org/issues/21519) | [PR #10083](https://github.com/qgis/QGIS/pull/10083) |  |
| Calculadora raster do SAGA carrega mais grades do que as selecionadas quando um sdat é fornecido em XGRIDS | [#22131](https://issues.qgis.org/issues/22131) | [PR #10085](https://github.com/qgis/QGIS/pull/10085) |  |
| Camada de linhas gerada por "Exportar objetos selecionados" não é selecionável no modelador gráfico | [#21705](https://issues.qgis.org/issues/21705) | [PR #10093](https://github.com/qgis/QGIS/pull/10093) |  |
| Erro de processo em lote em r.mapcalc.simple | [#29822](https://github.com/qgis/QGIS/issues/29822) |  |  |
| Ajuda para algoritmos não visíveis no modelador | [#21536](https://issues.qgis.org/issues/21536) |  |  |
| Correções de bugs relacionados à interface em lote, não vinculadas a nenhum relatório de bug. São regressões introduzidas em alterações recentes, que encontrei enquanto trabalhava em outro problema | [PR #29948](https://github.com/qgis/QGIS/pull/29948) |  |  |
|  | [PR #29950](https://github.com/qgis/QGIS/pull/29950) |  |  |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Esse recurso foi desenvolvido por Victor Olaya
### Função: Correção de bugs por Even Rouault
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| O driver ENVI ignora os metadados de \"ponto geográfico\" (PCT) na leitura | [#1528](https://github.com/OSGeo/gdal/issues/1528) | [Commit](https://github.com/rouault/gdal/commit/f2f29cd3a7708a4a9553f127b2d19b3cd72f9180) |  |
| WFS GetFeature falha no parâmetro TypeNames | [#21768](https://issues.qgis.org/issues/21768) | [PR #29946](https://github.com/qgis/QGIS/pull/29946) | Feito |
| Não é possível carregar o arquivo GPX automaticamente após criá-lo no QGIS 3.4.7 e QGIS 3.6.2 | [#22005](https://issues.qgis.org/issues/22005) | [PR #29947](https://github.com/qgis/QGIS/pull/29947) | Feito |
| Não é possível criar cache temporário do SpatiaLite | [#29819](https://github.com/qgis/QGIS/issues/29819) | [PR #29949](https://github.com/qgis/QGIS/pull/29949) | Feito |
| Círculo fechado do PostGIS no polígono curvo não é exibido | [#29895](https://github.com/qgis/QGIS/issues/29895) | [PR #30010](https://github.com/qgis/QGIS/pull/30010) | Feito |
| Corrigir a saída GeoJSON de MultiPolygon/MultiSurface | [PR #30012](https://github.com/qgis/QGIS/pull/30012) | [PR #30012](https://github.com/qgis/QGIS/pull/30012) | Desnecessário |
| As feições Multipatch não são mais exibidas | [#29376](https://github.com/qgis/QGIS/issues/29376) | [PR #30024](https://github.com/qgis/QGIS/pull/30024) | Feito |
| Múltiplos problemas e deadlocks com WFS | [#29258](https://github.com/qgis/QGIS/issues/29258) | [PR #30026](https://github.com/qgis/QGIS/pull/30026) | Feito |
| Provedor WFS: evitar diálogo de progresso de download pendente | [PR #30039](https://github.com/qgis/QGIS/pull/30039) | [PR #30039](https://github.com/qgis/QGIS/pull/30039) | Feito |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Este recurso foi desenvolvido por [Even Rouault](https://www.spatialys.com/)
### Recurso: Correções de problemas por Denis Rouzaud
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| problemas em camadas incorporadas | [#29678](https://github.com/qgis/QGIS/issues/29678) | [PR #9993](https://github.com/qgis/QGIS/pull/9993) e [PR #10004](https://github.com/qgis/QGIS/pull/10004) |  |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Este recurso foi desenvolvido por [Denis Rouzaud](https://www.opengis.ch/)
### Recurso: Correção de bugs por Peter Petrik
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| A edição de uma feição GeoPackage com espaços nos nomes dos campos pode causar interrupção no QGIS | [#29630](https://github.com/qgis/QGIS/issues/29630) | [PR #29997](https://github.com/qgis/QGIS/pull/29997) | A Fazer |
| Interrupção ao atualizar camada pg | [#29814](https://github.com/qgis/QGIS/issues/29814) | duplicata | N/A |
| Tipo de arquivo XMDF ausente no Madeira 3.4.5 | [#29381](https://github.com/qgis/QGIS/issues/29381) | Inválido | N/A |
| Calculadora de malha: interrupção quando o botão \'All Selected Dataset Times\' é clicado | [#30003](https://github.com/qgis/QGIS/issues/30003) | [PR #30005](https://github.com/qgis/QGIS/pull/30005) | N/A |
| Interrupção ao editar campos | [#29200](https://github.com/qgis/QGIS/issues/29200) | incapaz de replicar | N/A |
| Fechar o editor de vértices causa a interrupção da aplicação | [#30028](https://github.com/qgis/QGIS/issues/30028) | [PR #30030](https://github.com/qgis/QGIS/pull/30030) | A Fazer |
| Interrupção na visualização 3D destacada \[macOS\] | [#29169](https://github.com/qgis/QGIS/issues/29169) | incapaz de replicar |  |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Este recurso foi desenvolvido por [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Recurso: Correção de bugs por Loïc Bartoletti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| Sem aderência ao selecionar o ponto de rotação | [#29706](https://github.com/qgis/QGIS/issues/29706) | duplicata / não é um erro |  |
| Interrupções ao trabalhar com etiqueta de armazenamento auxiliar e dados definidos | [#30078](https://github.com/qgis/QGIS/issues/30078) | incapaz de replicar |  |
| Melhorar a digitalização avançada por ângulo | [#30133](https://github.com/qgis/QGIS/issues/30133) | não é um bug |  |
| Corrigir remodelagem para ponto aderido com Z | [PR #30108](https://github.com/qgis/QGIS/pull/30108) |  |  |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Esta funcionalidade foi desenvolvida por [Loïc Bartoletti](https://oslandia.com/en/)

{{<content-end >}}
