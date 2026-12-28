---
HasBanner: false
draft: false
releaseDate: '2020-10-23'
section: projeto
sidebar: true
title: Registro de alterações para QGIS 3.16
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para QGIS 3.16{#changelog316 }
![image1](images/projects/dbc0cef663f2f652e0961ac2ed168eb45ed2e182.png)

Data de lançamento: 2020-10-23

Mais um dia excelente para o projeto QGIS! A nova versão de suporte de longo prazo (LTS) traz uma ampla gama de recursos para o QGIS Desktop e o QGIS Server. Esta versão traz uma abundância de novas opções para mapeamento 3D, geração de malha a partir de outros tipos de dados, ferramentas adicionais de análise espacial, simbologia e melhorias na interface do usuário, para citar apenas algumas! Uma série de ferramentas foi incorporada à estrutura de processamento em constante expansão, e o navegador do QGIS agora suporta funcionalidade avançada de interação com banco de dados que antes era reservada para o complemento DB Manager. Estas são algumas das melhorias introduzidas nesta versão, e os usuários da LTS anterior encontrarão um número massivo de novos recursos disponíveis desde a 3.10. Temos o prazer de detalhar alguns dos destaques adicionais desta nova versão abaixo.

**Agradecimentos**

Gostaríamos de estender um agradecimento especial aos desenvolvedores, documentadores, testadores e a todas as muitas pessoas por aí que voluntariam seu tempo e esforço (ou financiam pessoas para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite esta versão! Se você deseja doar tempo, dinheiro ou de outra forma se envolver para tornar o QGIS ainda mais incrível, por favor, visite [QGIS.ORG](https://www.qgis.org/) e dê uma mão!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras grandes e pequenas para o projeto pode ser vista em nossa [lista de doadores](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, visite nossa [página de membros mantenedores](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships) para obter detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa de patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" >}}

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - na verdade, queremos encorajar pessoas a usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Geral
### Adicionar o easter egg de grupos de usuários
Digite as palavras \"user groups\" na janela de coordenadas atuais e veja a mágica acontecer.

![image2](images/entries/079434bceb5004b0ee2c4ad5d62edd1290c28575.webp)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
## Temporal
### Capacidade de exportar quadros de animação temporal
Permite exportar quadros de animação temporal para imagens sucessivas, para posterior junção em uma aplicação externa. Os usuários têm controle preciso sobre o tamanho da imagem e a extensão do mapa.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Ferramentas de mapa
### Localizador Ir para (Go-To)
Adicionamos um novo filtro de localizador de ir para.

O indicador de ir para aceita as seguintes strings:
- Um par de coordenadas x e y (separadas por vírgula ou espaço).
- Uma URL formatada no padrão OSM, Leaflet ou OpenLayers.
- Uma URL do Google Maps.

A lógica da string XY é a seguinte:
- Se o SRC da tela não for WGS84:
  - Se a coordenada se encaixar dentro dos limites do WGS84, adicione um resultado WGS84 (este é ponderado para ter maior prioridade do que o resultado do SRC da tela abaixo).
  - Se a coordenada se encaixar dentro dos limites do SRC da tela, adicione um resultado do SRC da tela.
- Se o SRC da tela for WGS84:
  - Se a coordenada se encaixar dentro dos limites do WGS84, adicione um resultado WGS84.

![image3](images/entries/acb9e856ac744d0e40d8de33c025deb075385856.gif)

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Interfaçe de usuário
### Adicionar menu de contexto à tela do mapa
A tela do mapa agora possui um menu de contexto com o botão direito. Por padrão, ele cria o menu \"Copiar Coordenada\" que foi introduzido no QGIS 3.14, no entanto, espera-se que essa funcionalidade seja estendida para permitir que muitas outras funcionalidades sejam acessadas com contexto espacial no futuro.

![image4](images/entries/f6e3ce9dca04583c9fa791204fe7e1a3c49c61d0.webp)

Este recurso foi desenvolvido por [jakimowb](https://api.github.com/users/jakimowb)
## Simbologia
### Melhorias na estilização de mosaicos vetoriais
Múltiplas melhorias foram introduzidas para a edição de estilos complexos de mosaicos vetoriais:
- Mostrar dicas de ferramenta em listas, para que regras de filtro completas e nomes possam ser visualizados sem redimensionar colunas
- Mostrar o nível de zoom atual da tela nos elementos
- Permitir aos usuários filtrar a lista de estilos para mostrar apenas aqueles que estão visíveis atualmente
- Definir o nível correto de zoom da tela ao editar símbolos, para que as antevisões de expressões funcionem bem

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Permitir aos usuários especificar opcionalmente a URL para o estilo padrão em conexões de mosaico vetorial
Ao configurar uma conexão de fonte de mosaico vetorial, há uma nova opção para inserir uma URL para uma configuração de estilo MapBox GL JSON. Se uma tiver sido inserida, esse estilo será aplicado sempre que as camadas da conexão forem adicionadas ao QGIS.

Isso também funciona com conexões do ArcGIS Vector Tile Service, que usarão a configuração de estilo padrão especificada na configuração do servidor.

![image5](images/entries/f93d5dca726eb94be82cc47479424b8fe42f5920.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Permitir deslocamento definido por dados para camadas de símbolo de preenchimento
Qualquer camada de símbolo de preenchimento que suporte polígonos de deslocamento, incluindo preenchimentos simples, preenchimentos de imagem raster, preenchimentos de explosão de formas (shapeburst) e de gradiente, agora permite deslocamentos definidos por dados

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Importar estilos MapBox GL JSON para camadas de mosaico vetorial
Os usuários agora podem carregar arquivos de configuração de estilo MapBox GL JSON ao importar arquivos de estilo em camadas de mosaico vetorial

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Expor a opção para deslocar padrões tracejados de linha simples por um valor predefinido
Permite ajustar o posicionamento de traços/espaços na linha, para que os traços/espaços possam ser colocados em posições melhores para contabilizar cantos na linha (também pode ser usado potencialmente para \"alinhar\" bordas de padrões tracejados adjacentes).

O deslocamento pode ser definido em várias unidades, incluindo unidades de mapa, e também pode ser definido por dados.

Este recurso foi financiado por [Kanton Solothurn](https://geo.so.ch/)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Adicionar opções para ajustar dinamicamente o padrão tracejado em camadas de símbolos de linha simples
Opções foram adicionadas para permitir o ajuste de padrões tracejados, fornecendo mais controle para melhorar a qualidade renderizada de símbolos de linha. Essas opções incluem:
- Alinhar o padrão tracejado ao comprimento da linha: se verificado, os comprimentos do padrão tracejado serão sutilmente ajustados para garantir que, quando uma linha for renderizada, ela termine com um elemento de traço completo, em vez de um elemento de intervalo ou um elemento de traço parcial.
- Ajustar o padrão tracejado em cantos agudos: se verificado, esta opção ajusta dinamicamente a colocação do padrão tracejado para que cantos agudos sejam representados por um elemento de traço completo entrando e saindo do canto agudo. Ela foi projetada para representar melhor a geometria subjacente ao renderizar linhas tracejadas, especialmente para linhas irregulares.

As imagens seguintes ilustram a alteração \"Alinhar padrão tracejado ao comprimento da linha\" em ação, com linhas amarelas indicando a posição real de início e fim das feições de linha sendo simbolizadas.

Antes:

![image6](images/entries/87635346-39f11c00-c782-11ea-88bc-369866d7f57a.webp)

Depois:

![image7](images/entries/87635368-44131a80-c782-11ea-95d9-07fb7d00ffcf.webp)

![image8](images/entries/e1a4d82c248cdd0f04f236443897178c12574885.gif)

Este recurso foi financiado por [Kanton Solothurn](https://geo.so.ch/)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Gerenciar símbolos 3D através do gerenciador de estilos
Foi adicionado suporte para gerenciar símbolos 3D através do gerenciador de estilos do QGIS, incluindo suporte para importar e exportar bibliotecas de símbolos 3D, completando o trabalho recente de abstração completa de símbolos 3D e seus manipuladores de elementos.

Infelizmente, nenhuma miniatura é gerada para símbolos 3D na biblioteca, e um ícone genérico é usado para todos os símbolos 3D por enquanto. Gerar miniaturas não é uma questão trivial, portanto foi adiado por enquanto.

Este recurso aborda o problema levantado em [31479](https://github.com/qgis/QGIS/issues/31479).

![image9](images/entries/7e4ee802abba7dfd7ec61cdd8b3db333b7a30fae.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Rótulo
### Adicionar opção para permitir que os usuários controlem a colocação de etiquetas ao longo de feições de linha
Uma nova seção \"Ancoragem de Etiqueta\" nas configurações de posicionamento de linha para etiquetas permite que os usuários especifiquem se as etiquetas devem ser colocadas no centro, início ou fim das linhas. Além disso, permite deslocamentos dessas posições (com base na porcentagem do comprimento da feição), que podem ser definidos estaticamente ou usando uma definição baseada em dados.

![image10](images/entries/f5cc643fc4eafe75053c134b245e91d2e72e33d0.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Controlar o ponto de ancoragem para etiquetas de linha
Uma nova opção é exposta que permite aos usuários controlar se o ponto de ancoragem para a rotulagem de feições de linha é uma dica ou um requisito estrito. As modificações de comportamento resultantes incluem o seguinte:
- Estrito: As etiquetas são colocadas exatamente apenas na âncora da etiqueta, e nenhum outro posicionamento alternativo é permitido.
- Dica: A âncora da etiqueta é tratada como uma dica para o posicionamento preferido da etiqueta, mas outros posicionamentos próximos ao ponto de ancoragem são permitidos.

![image11](images/entries/a6c67225ee3b55a021a395ffbf58bd05352ef6fb.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Diagramas
### Renderizar eixo para diagrama de barras empilhadas
Isso adiciona suporte para renderizar o eixo em diagramas de barras empilhadas se um eixo tiver sido definido. A implementação é baseada na renderização de eixo para o diagrama de histograma.

Valores negativos não são tratados adequadamente por diagramas de barras empilhadas com ou sem a exibição do eixo.

Aborda o [Problema 34915](https://github.com/qgis/QGIS/issues/34915)

![image12](images/entries/09739c5bed021a99baec41c98b87f5335a4bf8ec.webp)

Este recurso foi desenvolvido por [Dan Minor](https://api.github.com/users/dminor)
## Malha
### Conjuntos de dados de malha em memória com persistência
Este recurso introduz a capacidade de criar grupos de conjuntos de dados em memória para camadas de malha. Esses grupos de conjuntos de dados são temporários e não são mantidos após o fechamento do projeto.

Uma nova opção foi adicionada à calculadora de malha, o que permite a criação de grupos de conjuntos de dados em memória.

Este recurso também introduz a capacidade de remover ou salvar esses grupos de conjuntos de dados de memória em um arquivo com o driver especificado.

![image13](images/entries/85622744-4d9edc00-b635-11ea-91db-a02fa28e6bea.gif)

![image14](images/entries/b27519025102be3b07fc8241f0ff8f8f2f9b31c6.webp)

Este recurso foi financiado por [Artelia Group](https://www.arteliagroup.com/en)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Identificação múltipla para camada de malha
A ferramenta de identificação foi adaptada quando usada em camadas de malha e agora exibe o valor do conjunto de dados correspondente ao tempo atual do controlador temporal para todos os grupos de conjuntos de dados. Os grupos de conjuntos de dados ativos (escalar e eventualmente vetorial) são exibidos primeiro, seguidos pelos outros grupos de conjuntos de dados. Há também outras informações exibidas, incluindo:
- Origem onde o conjunto de dados está armazenado
- Passo de tempo do conjunto de dados que está sendo exibido (pode ser diferente do tempo do controlador temporal). Não exibe nada se o grupo de conjuntos de dados não for temporal
- Centroide da face correspondente
- Coordenada do vértice aderido (se houver aderência)
- Centro da aresta aderida (se houver aderência)

Quando a tela do mapa não tem navegação temporal habilitada, os resultados da identificação contêm apenas informações sobre os grupos de conjuntos de dados ativos que possuem conjuntos de dados estáticos definidos no diálogo de propriedades da malha.

![image15](images/entries/c4974747f5bc0dcba02f30a97e68bb5edacc5f48.webp)

Este recurso foi financiado por [Artelia Group](https://www.arteliagroup.com/en)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Grupos de conjuntos de dados virtuais para camada de malha
A capacidade de usar grupos de conjuntos de dados \"virtuais\" foi introduzida para camadas de malha. Isso substitui o grupo de conjuntos de dados de \"memória\" usado em [37389](https://github.com/qgis/QGIS/pull/37389).

Com a calculadora de malha, os usuários podem escolher criar esses grupos de conjuntos de dados \"virtuais\" que serão adicionados à camada. Os valores não são armazenados em memória, mas cada conjunto de dados é calculado quando necessário com a fórmula inserida na calculadora de malha.

Esses grupos de conjuntos de dados virtuais são salvos dentro do projeto e podem ser removidos ou salvos em arquivo para persistência.

Grupos de conjuntos de dados persistentes e virtuais são distinguidos na aba de origem das propriedades da camada de malha por alterações na cor do fundo de cada item, indicadas da seguinte forma:

Persistente: amarelo

Virtual: roxo

![image16](images/entries/86540129-a8a3bf00-bed0-11ea-94b8-bf29b5818cb8.gif)

![image17](images/entries/803983acbaec38e8df0fb4fd12d28beef7399520.webp)

Este recurso foi financiado por [Artelia Group](https://www.arteliagroup.com/en)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Adicionar método de exportação para QgsMesh
Um método foi adicionado para exportar uma triangulação para uma instância QgsMesh, com a possibilidade de construir uma camada de malha com triangulação a partir de pontos e linhas existentes. Este é o primeiro passo para permitir a capacidade de obter um QgsMesh a partir de outras camadas de mapa.

As classes Triangulation e DualEdgeTriangulation também foram renomeadas e reformuladas para torná-las mais consistentes com o código do QGIS.
- Adicionar um método para exportar a triangulação para uma instância QgsMesh.

Este recurso foi desenvolvido por [Vincent Cloarec](https://api.github.com/users/vcloarec)
### Criação de malha TIN
Camadas de malha TIN podem ser criadas a partir de dados de camada vetorial (vértices e/ou linhas de quebra). A malha resultante é construída com uma triangulação de Delaunay restrita. Esta camada de malha pode ser criada usando a API Python ou através de um algoritmo na caixa de ferramentas de processamento.

![image18](images/entries/fc8a9633b87b29bba052dacd166c0735b4449c90.webp)

Este recurso foi desenvolvido por [Vincent Cloarec](https://api.github.com/users/vcloarec)
## Renderização
### Filtro de correção de gama para camadas raster
Adiciona o pipe de filtro de correção de gama para camadas raster além dos filtros existentes de brilho, contraste, matiz e saturação. Os usuários podem ajustar o valor de gama a partir do diálogo de propriedades da camada, usando o painel de estilização e/ou novos botões na barra de ferramentas Raster. O valor padrão de gama é 1,0 e pode ser ajustado dentro do intervalo de 0,1 a 10.

Endereça a [Issue 13512](https://github.com/qgis/QGIS/issues/34915)

Também adiciona um teste de renderização para o filtro de brilho e contraste que não tinha nenhum teste e corrige alguns avisos de obsolescência no teste em Python para `QgsRasterLayer`.

![image19](images/entries/bf6076062db63bc4c789bc18d3b029c14b2ddc8e.gif)

Este recurso foi desenvolvido por [Alexander Bruy](https://api.github.com/users/alexbruy)
## Feições 3D
### Permitir que arquivos de textura de material 3D sejam incorporados no estilo/projeto
Algumas limpezas menores de API e código foram realizadas, bem como a introdução do uso de QgsImageCache para arquivos de textura 3D para permitir que eles sejam incorporados nos projetos.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Renderização de sombras
As sombras agora podem ser renderizadas em visualizações 3D.

![image20](images/entries/ef724bf261c7740d3cc92238d71d5ecb32a190c3.webp)

Este recurso foi desenvolvido por [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Exportar cenas 3D
Cenas 3D agora podem ser exportadas para uso em outros softwares 3D, como o Blender. Este recurso de exportação suporta várias funções adicionais, incluindo simplificação do modelo de saída ao especificar a resolução de saída, suavização opcional do modelo e a exportação de camadas vetoriais 3D.

![image21](images/entries/91c112ba42358124faec9c3427542524d6b593f9.webp)

Este recurso foi desenvolvido por [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Luzes direcionais adicionadas ao QGIS 3D
Adicionadas luzes direcionais ao QGIS 3D
- Adicionei um elemento de aba na seção de luzes do diálogo de configuração 3D.
- O usuário pode especificar a direção da luz, sua cor e intensidade.
- Isto é apenas uma duplicação da implementação de luzes pontuais já existente com algumas alterações.
- Isto é apenas uma duplicação da implementação de luzes pontuais já existente com algumas alterações.
- Posteriormente, pode ser útil adicionar uma maneira de visualizar a direção da luz exibindo uma malha posicionada no ponto de vista da câmera, como uma seta que exibe como o sol ilumina a cena, por exemplo.

![image22](images/entries/4dcd7d7f4bcfb71d765656bfe734ec32ddcaca9c.webp)

Este recurso foi desenvolvido por [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Suporte a texturização para camada vetorial
O suporte a texturização foi adicionado para o QGIS 3D com as seguintes novas funcionalidades:
- Os usuários agora podem selecionar uma imagem a ser exibida nas superfícies dos edifícios como mapa difuso a partir das propriedades do símbolo.
- O usuário também pode alterar a escala das texturas a partir das propriedades do símbolo.

Alguns problemas visuais podem aparecer ao usar texturas. Esses problemas estão relacionados às normais das superfícies, que você pode conseguir corrigir marcando \"adicionar faces traseiras\" e ajustando a inversão de normais e o modo de culling nas propriedades do símbolo.

![image23](images/entries/1c4fc6ffc1b7a28aeff9c625fb6238998dd30b67.webp)

Este recurso foi desenvolvido por [Nedjima Belgacem](https://api.github.com/users/NEDJIMAbelgacem)
### Habilitar modelos 3D incorporados e remotos para símbolos de pontos 3D
Os usuários agora podem utilizar e incorporar modelos 3D remotos para símbolos de pontos 3D.

![image24](images/entries/d4deaabbeddcf5f4784f602f19dabfac22b2d100.webp)

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Adicionar opção para mostrar as origens das fontes de luz
Uma feição que permite aos usuários alternar uma esfera visível nas origens das fontes de luz em uma cena 3D.

Isso permite o reposicionamento e posicionamento mais fáceis das fontes de luz em relação ao conteúdo da cena.

Aborda a [Issue #37726](https://github.com/qgis/QGIS/issues/37726).

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Melhorias para o manuseio de materiais
Outras melhorias para o manuseio de materiais foram introduzidas e um modelo de sombreamento Gooch foi adicionado. Isso melhora a API QgsAbstractMaterialSettings ao:
- Adicionar suporte a ícones para tipos de materiais registrados (para uso na caixa de combinação do seletor de materiais).
- Adiciona suporte para lidar com diferentes técnicas de renderização para QgsAbstractMaterialSettings. Agora as classes de materiais podem indicar quais técnicas de renderização elas suportam (p.ex., Triangles, Lines, InstancedPoints, etc.), e o material só é oferecido quando for compatível com a técnica necessária.
- O tratamento de técnicas no elemento do material gooch foi melhorado para evitar a exibição de configurações que não têm efeito em um contexto específico (p.ex., ocultando todas, exceto a escolha de cor para símbolos de linha 2D simples).
- Um novo material, "Gooch", foi adicionado. Este material fornece uma renderização 3D estilo CAD, onde o sombreamento não depende de uma configuração de iluminação apropriada em uma cena e onde os detalhes 3D são Sempre visíveis, independentemente da escolha de iluminação.

![image25](images/entries/b6df518d57147bfdfd207d4499363c9d4653721b.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Layouts de Impressão
### Expõe o controle sobre o formato do texto e alinhamento para células individuais em tabelas de texto manuais
Adiciona controle sobre a definição do formato do texto (p.ex., negrito/itálico/buffer/sombra etc.) e alinhamento do texto (horizontal e vertical) para o conteúdo de células individuais em uma tabela de texto manual.

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Usar QgsTextRenderer para renderizar o texto da tabela de atributos
Permite a gama completa de opções de formatação de texto em tabelas de atributos de layout, incluindo buffers, sombras, espaçamento entre palavras, etc.

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Usar QgsTextRenderer para desenhar o texto da grade do mapa em layouts
Permite anotações de grade que usam buffers, sombras, formas de fundo, etc.

![image26](images/entries/86863750-26550e00-c10f-11ea-8dd4-1b740017949e.gif)

![image27](images/entries/349efbc988ccbf3499e18ec4453b637abf893c38.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Expõe opção para controlar o método de compressão de imagem PDF ao exportar layouts para PDF
As opções são para compressão com perda (Lossy), que é a compressão JPEG padrão utilizada, e compressão sem perda (Lossless) (o que cria arquivos maiores na maioria dos casos, mas é muito mais adequado para saídas de impressão profissional ou para pós-produção em outros produtos como o Illustrator, etc.)

A má notícia é que esta opção está disponível apenas em compilações baseadas no Qt 5.13 ou posterior.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Adicionar configurações de recorte automático para mapas do atlas
Este recurso permite aos usuários habilitar o recorte de mapas para itens de mapa de layout de modo que os mapas sejam recortados para a fronteira da feição de área atual do atlas.

Existem opções para:
- Ativar ou desativar o recorte por mapa
- Especificando o tipo de recorte:
  - "Recortar Apenas Durante a Renderização": aplica um recorte baseado no pintor, de modo que partes de feições vetoriais que ficam fora da feição do atlas tornam-se invisíveis
  - "Recortar Feição Antes da Renderização": aplica o recorte antes de renderizar as feições, de modo que as bordas das feições que caem parcialmente fora da feição do atlas ainda serão visíveis na fronteira da feição do atlas
  - "Renderizar Feições Intersectantes Inalteradas": apenas renderiza todas as feições queintersectam a feição atual do atlas, mas sem recortar sua geometria
- Controlar se os rótulos devem ser forçados a serem colocados dentro da feição do atlas, ou se podem ser colocados fora da feição
- Restringir o recorte a um subconjunto das camadas no projeto, de modo que apenas algumas sejam recortadas

![image28](images/entries/86433831-191ad680-bd3f-11ea-9289-cc6d2b3e2e11.gif)

![image29](images/entries/1f1343d09c75b0e1d131c25a79b905d7aaadbc35.webp)

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Adicionar API ao QgsMapSettings para especificar regiões de recorte a serem aplicadas durante a renderização de mapas
Esta é atualmente uma funcionalidade apenas de API, mas foi adicionada funcionalidade que fornece os recursos de backend para especificar regiões de recorte que podem ser usadas durante operações de renderização de mapas.

Embora introduzida primariamente para fornecer funcionalidade que permita o recorte automático de elementos de mapa para a geometria da feição de atlas atual em layouts de impressão, a API foi implementada deliberadamente de uma maneira muito flexível para permitir vários casos de uso que requerem o recorte de regiões durante operações de renderização de mapas.

Para camadas não vetoriais, o recorte é aplicado através de um caminho de recorte QPainter. Para camadas vetoriais, a API expõe várias opções sobre como o recorte deve ser aplicado:
1. Apenas como teste de estilo "intercepta": Todas as feições vetoriais que interceptam o caminho são renderizadas, sem realmente recortar a geometria da feição
2. Modificando a geometria da feição e recortando a geometria para a região: Quaisquer configurações de traço ou contorno para o símbolo serão renderizadas ao longo da fronteira da região de recorte, mesmo que a feição realmente caia parcialmente fora desta região.

ou
1. Usando um caminho de recorte do pintor: As feições são recortadas para a região, mas apenas no momento da pintura. As fronteiras da feição que caem fora da região de recorte não serão visíveis.

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Tamanho máximo do marcador de legenda do layout
Adiciona a possibilidade de inserir o tamanho máximo do marcador (em mm) no elemento de legenda do layout.

Em alguns casos, como quando camadas de pontos usam um tamanho de símbolo baseado em unidades de mapa, os marcadores de pontos na legenda do layout podem ficar bastante grandes. Este recurso adiciona uma configuração ao elemento de legenda do layout que permite restringir o tamanho máximo do símbolo do marcador enquanto a atualização automática da legenda ainda está ativa.

Este recurso foi desenvolvido por [mhugent](https://api.github.com/users/mhugent)
### Permitir que células em tabelas de texto manual tenham conteúdos baseados em expressão
Permite que células individuais de uma tabela de texto manual obtenham seus conteúdos de uma expressão predefinida. As expressões têm acesso ao contexto de expressão do item de layout completo, permitindo que as células calculem e exibam valores de estilo de metadados ou cálculos baseados em agregação.

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recortar mapas de layout para a forma
Foi introduzida nova funcionalidade que permite aos usuários recortar um item de mapa para uma forma ou item de polígono do seu layout, permitindo mapas não retangulares dentro do layout.

![image30](images/entries/88761088-c1428480-d1b1-11ea-90c0-a391d00b084d.gif)

![image31](images/entries/7179282b09e8d196251f543a9c5f059f89c701e2.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Suporte para marcas de escala/anotações rotacionadas
Marcas de escala e anotações em uma moldura de mapa no compositor de impressão agora podem ser rotacionadas, permitindo que elas se alinhem com uma moldura de mapa rotacionada conforme descrito no [issue 36904](https://github.com/qgis/QGIS/issues/36904). Funciona tanto para mapas rotacionados quanto para grades reprojetadas.

As seguintes opções foram adicionadas:
- Marcas de escala:
  - Rotacionar marcas de escala (se desmarcado, as marcas de escala são desenhadas como antes, sem levar o ângulo em consideração)
  - Alinhamento de marcas de escala rotacionadas (se as marcas de escala devem ter um comprimento constante ou serem alinhadas ortogonalmente)
  - Ignorar marcas de escala de ângulo baixo (um limite de ângulo abaixo do qual as marcas de escala não são desenhadas, para que você possa ignorar marcas de escala para linhas de grade que estão, por exemplo, muito próximas de serem paralelas à borda do mapa)
- Anotações:
  - Paralelo à Marca de escala (Próximo a / Horizontal / Vertical Ascendente / Vertical Descendente)
  - Desenhar ângulo baixo (se verificado, as marcas de escala ignoradas acima ainda receberão uma anotação)

![image32](images/entries/0da542215cefcd2e3ca120dd0381b47611734dce.gif)

Este recurso foi financiado por [Kanton Solothurn](https://geo.so.ch/)

Este recurso foi desenvolvido por [Olivier Dalang, OPENGIS.ch](https://www.opengis.ch)
### Adicionar expressão de deslocamento de página para posições Y
Uma expressão `layout_pageoffsets` foi adicionada para layouts de impressão, que retorna uma matriz de coordenadas Y para o topo de cada página no layout. Isso permite que os usuários posicionem dinamicamente itens em páginas em um contexto onde os tamanhos de página podem mudar.

Por exemplo, para definir um item a 2,5 mm do topo da página 2 (para a posição Y definida por dados de um item de mapa) : `@layout_pageoffsets[1] + 2.5`

Isso constitui uma solução alternativa para o [Issue 37567](https://github.com/qgis/QGIS/issues/37567).

Este recurso foi financiado por [BikePlan](https://www.bikeplan.swiss/)

Este recurso foi desenvolvido por [Olivier Dalang, OPENGIS.ch](https://www.opengis.ch)
## Expressões
### Adicionar função to_decimal() para converter DMS para DD
Uma nova função `QgsCoordinateUtils::dmsToDecimal` foi adicionada, que expõe a função `to_decimal` em expressões. Isso permite a conversão de strings DMS (grau/minuto/segundo) para o formato DD (grau decimal).

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Adicionar função "main_angle" para retornar o ângulo principal estimado de uma geometria
Retorna o ângulo da caixa delimitadora mínima orientada que cobre o valor da geometria.

Útil para substituições definidas por dados na simbologia de expressões de rótulo, p.ex. para rotacionar rótulos para corresponder ao ângulo geral de um polígono, e de forma similar para preenchimento com padrão de linha. ![image33](images/entries/87367553-aae7d680-c5be-11ea-923a-e81200f2b90c.gif)

![image34](images/entries/03463ac0a8303444d94806fb2ff66d6a73c56ccb.webp)

Este recurso foi financiado por [Kanton Solothurn](https://geo.so.ch/)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Migrar refFunctions para o núcleo
Várias operações de sobreposição foram adicionadas ao motor de expressões. Isso abrange a funcionalidade do complemento refFunctions.

![image35](images/entries/90797864-7bd92900-e311-11ea-945f-0c2ade14e801.gif)

As seguintes novas funções de expressão foram implementadas:

    * overlay_intersects(layer[,expression][,filter][,limit][,cache])
    * overlay_contains(layer[,expression][,filter][,limit][,cache])
    * overlay_crosses(layer[,expression][,filter][,limit][,cache])
    * overlay_equals(layer[,expression][,filter][,limit][,cache])
    * overlay_touches(layer[,expression][,filter][,limit][,cache])
    * overlay_disjoint(layer[,expression][,filter][,limit][,cache])
    * overlay_within(layer[,expression][,filter][,limit][,cache])
    * overlay_nearest(layer[,expression][,filter][,limit][,max_distance][,cache])
    
Em todas as instâncias, o operador espacial é avaliado em relação à outra camada. Se uma expressão for fornecida, ela retorna uma matriz de resultados. Se nenhuma expressão for fornecida, ela retorna um booleano indicando se há ou não uma correspondência para pelo menos uma feição. As feições podem opcionalmente ser filtradas por uma expressão e opcionalmente limitadas a uma certa contagem.

A função `overlay_nearest` possui um filtro max_distance adicional.

![image36](images/entries/d4bb059729eecfc689e001f731d59fff25225615.webp)

Este recurso foi desenvolvido por [Olivier Dalang, OPENGIS.ch](https://www.opengis.ch)
## Digitalização
### Adicionar opção para calcular a atitude com base na direção do deslocamento
Para dispositivos que relatam medições de atitude com falhas, esta opção pode ser usada para calcular a atitude do GPS com base nas duas localizações anteriores registradas.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Digitalizando e dividindo feições curvas
Foi introduzida uma nova funcionalidade que adiciona a possibilidade de alternar entre linhas lineares ou circulares ao digitalizar ou dividir feições de camadas vetoriais.

O usuário pode usar o atalho de teclado **Ctrl+Shift+G** para alternar entre linear/circular.

Para dividir feições, novos métodos de sobrecarga foram adicionados à API. Ao dividir, as curvas são preservadas. Para isso, a curva é segmentada antes da divisão e todas as feições divididas são "dessegmentadas" após a divisão.

Um botão na barra de ferramentas foi adicionado para permitir a alternância entre linear/circular: ![image37](images/entries/88101713-6505b200-cb6c-11ea-9feb-68a4130d6f52.gif)

![image38](images/entries/86938423-6a93de80-c10e-11ea-8511-489d8b4f006f.gif)

![image39](images/entries/86938444-7089bf80-c10e-11ea-8fd0-0f419f71b52e.gif)

![image40](images/entries/8145ccfa4e659f7d8315830cecfe2b2f391b9aa4.webp)

Este recurso foi desenvolvido por [Vincent Cloarec](https://api.github.com/users/vcloarec)
## Gestão de dados
### Algoritmo de redimensionamento de raster para o Processamento
Adiciona um algoritmo de redimensionamento de raster para alterar o intervalo de valores do raster, preservando o formato do histograma do raster. Útil para quando rasters de diferentes fontes devem ser comparados ou processados juntos e seus valores de pixel devem estar no mesmo intervalo. Por padrão, o algoritmo preserva o valor NODATA do raster de entrada, mas há uma opção para substituí-lo.

A imagem a seguir exibe um histograma de um MDE (o intervalo de valores é 85-243) ![image41](images/entries/86897604-53ee8700-c110-11ea-99ae-540d38f88154.webp) E a próxima imagem exibe um histograma do mesmo MDE redimensionado para o intervalo 100-1000 ![image42](images/entries/86897671-67015700-c110-11ea-8183-e0d6bd013dbb.webp)

Resolve o [Problema 26099](https://github.com/qgis/QGIS/issues/26099).

Este recurso foi desenvolvido por [Alexander Bruy](https://api.github.com/users/alexbruy)
## Formulários e Widgets
### Múltiplos elementos para uma única relação
Múltiplos elementos de relação agora podem ser criados para uma única relação, cada um com sua própria configuração distinta.

Este recurso altera o comportamento dos elementos de relação criados na interface de arrastar e soltar e fornece resolução para o [Problema 37675](https://github.com/qgis/QGIS/issues/37675).

Ao ler um projeto configurado com versões anteriores do QGIS, a configuração é assumida e gravada na nova configuração de elemento. Formulários gerados automaticamente não permitem mais a configuração de elementos de editor de relação, mas se tiver sido configurado em um QGIS mais antigo, o formulário de atributos ainda lerá essa configuração.

![image44](images/entries/d3a51f9b7ea6ffa3c8c8c457e3d6278d57bcf125.gif)

Este recurso foi desenvolvido por [signedav](https://api.github.com/users/signedav)
### Mostrar feições relacionadas na árvore de resultados de identificação
Os usuários agora poderão ver feições relacionadas (filhas) na janela de resultados ao usar a ferramenta de identificação. Sob cada feição pai identificada, novos grupos serão exibidos contendo quaisquer feições filhas relacionadas, exibindo seus atributos, ações e permitindo que o usuário abra diretamente o formulário de feição para a feição filha.

Este recurso resolve o problema [18634](https://github.com/qgis/QGIS/issues/18634).

![image45](images/entries/863b80851b995421b6f2ea455faf6b1c41211cd5.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Expressões de filtro no elemento de referência de relação
Foi adicionada uma opção para a expressão de filtro estático ser usada no elemento de referência de relação.

![image46](images/entries/8048bb8df64e31bb733eea239c527f8be631ce6f.gif)

Este recurso foi desenvolvido por [Ivan Ivanov](https://api.github.com/users/suricactus)
## Ferramenta de anáilise
### Adicionar tempos de perfil de carregamento de projeto ao painel acoplável de ferramentas de depuração
Modificação da classe QgsRuntimeProfiler que executa as seguintes funções: 1. Torna a criação de perfil segura para threads, de modo que seja possível registrar tempos em várias threads 2. Permite diferentes "grupos" de criação de perfil

A nova API de grupos é usada aqui para expor um detalhamento dos tempos de carregamento do projeto no painel acoplável de depuração, juntamente com a criação de perfil de inicialização existente do QGIS. Agora é possível obter um detalhamento dos vários estágios de carregamento do projeto, a fim de identificar as causas de tempos lentos de carregamento de projetos.

TODO: Na maioria dos casos, os problemas de desempenho serão causados por uma ou mais camadas, por isso seria bom detalhar ainda mais os tempos de carregamento de camadas individuais. Por exemplo, para uma camada WFS individual, podemos ver o tempo levado para "capacidades do servidor" iniciais ou outras consultas. Adicione um grupo com tempos de perfil para renderização de mapa, para que você possa ver exatamente quais camadas no seu projeto estão causando tempos lentos de reesenho de mapa.

Em sua forma atual, apenas o tempo geral de carregamento de cada camada individual é exibido.

![image47](images/entries/85852208-7bca1a80-b7f3-11ea-8882-b3253622b1b6.webp)

![image48](images/entries/943a79db68aee3458cb88cacd7a69b66fda3caea.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Processamento
### Adicionar string de ajuda para parâmetros
Strings de ajuda agora podem ser especificadas no nível do parâmetro.

Isso ficará visível na dica de ferramenta, na CLI e na API de Processamento do Python.

![image55](images/entries/2196bcb0123ced5e180ffb2b9469a65a38dcc41b.webp)

Este recurso foi desenvolvido por [Étienne Trimaille](https://api.github.com/users/Gustry)
### Novo algoritmo \"Alinhar pontos a feições\"
Este algoritmo calcula a rotação necessária para alinhar feições de ponto com sua feição mais próxima de outra camada de referência. Um novo campo é adicionado à camada de saída, que é preenchido com o ângulo (em graus, no sentido horário) para a feição de referência mais próxima.

Opcionalmente, a simbologia da camada de saída pode ser definida para usar automaticamente o campo de rotação calculado para rotacionar símbolos de marcador.

Se desejado, uma distância máxima a ser usada ao alinhar pontos pode ser definida para evitar o alinhamento de pontos isolados com feições distantes.

Um exemplo de caso de uso para isso é o alinhamento de símbolos de ponto de edifícios para acompanhar a direção da estrada mais próxima usando um valor de rotação definido por dados gerado por este algoritmo.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Adicionar algoritmo do modelador para criar diretórios
Este algoritmo permite que os modelos criem novos diretórios de arquivos. Útil para modelos que precisam gerar resultados para determinados caminhos criados dinamicamente (p.ex., uma pasta contendo a data atual).

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Adicionar algoritmo do modelador para definir uma variável de expressão de projeto
Permite que um modelo defina variáveis de expressão no nível do Projeto durante a execução. Especialmente útil com os novos [Algoritmos de exportação de layout de impressão](https://github.com/qgis/QGIS/pull/36916) para permitir que modelos definam dinamicamente variáveis usadas em um layout antes da exportação.

Esta funcionalidade foi portada de <https://gis.stackexchange.com/questions/359386>

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Adicionar algoritmos de processamento para exportar um layout de impressão como PDF/imagem
Os modelos podem exportar layouts de impressão do projeto atual. Um caso de uso para isso é permitir que os usuários criem um modelo no projeto que exporte um conjunto específico de layouts do projeto para determinadas pastas, para que possam reexportar facilmente o projeto atual em uma única operação, em vez de terem que abrir manualmente vários layouts e exportar um por um.

Além disso, com os novos recursos para ter arquivos de saída baseados em expressão dentro de modelos, você pode exportar automaticamente os layouts para uma pasta com a etiqueta de data atual e incluir isso nos nomes dos arquivos exportados!

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Adicionar um algoritmo de salvar feições em arquivo
Agora há um algoritmo de processamento nativo para salvar feições vetoriais em um conjunto de dados de arquivo dentro de um modelo. Ele vem com um par de recursos avançados para passar opções de conjunto de dados e camada para o GDAL.

![image56](images/entries/b238631365830b019300700cf59c3a8dd3d05a4f.webp)

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Algoritmo de exportação do atlas de layout como PDF
Um novo algoritmo de processamento do QGIS foi adicionado, o qual permite a exportação de um atlas de mapa para PDF. Este é o equivalente em PDF ao recente algoritmo de exportação do layout do atlas para imagem.

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Novo algoritmo \"Achatar Relacionamento\"
Este algoritmo acha todos os relacionamentos para uma camada vetorial, exportando uma única camada contendo uma feição mestre por feição relacionada. Esta feição mestre contém todos os atributos para as feições relacionadas.

Ele foi projetado como uma maneira rápida de desnormalizar uma relação de um projeto, p.ex. para permitir a exportação para CSV.

Este recurso foi financiado pela SMEC / SJ

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Algoritmo de exportação do layout do atlas como imagem
Um novo algoritmo de processamento nativo foi adicionado para exportar atlas de layout como imagens.

Isso é útil em modelos onde conjuntos de dados remotos são processados com o objetivo de serem usados como camadas de cobertura do atlas.

![image57](images/entries/e4f315e60743577c9f45ad44643fd5ba9778c040.webp)

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Novo algoritmo de Estatísticas de célula
Adicionamos um algoritmo de análise raster de **Estatísticas de célula**. Ele executa estatísticas baseadas em células em uma pilha de camadas raster enquanto considera o valor NoData. As funções disponíveis na implementação atual são:

|
- Soma
- Média
- Mediana
- Desvio padrão
- Variância
- Máximo
- Mínimo
- Maioria (valor mais frequente)
- Minoria (valor menos frequente)
- Amplitude (máx - mín)
- Variedade (contagem de valores únicos)

![image49](images/entries/fca13f48b118ed13ebe84191a226ca0e20c37bfa.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://api.github.com/users/root676)
### Novo algoritmo Igual à frequência
Adicionamos alguns novos algoritmos raster que operam em uma base local célula a célula em uma pilha raster. O algoritmo Igual à frequência avalia célula a célula a frequência (número de vezes) que os valores de uma pilha de entrada de rasters são iguais ao valor de um raster de valores.

![image50](images/entries/e368e10cfa5e19992176930121e0cb846c3d1ca8.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://api.github.com/users/root676)
### Novo algoritmo Maior que a frequência
Adicionamos alguns novos algoritmos raster que operam em uma base local célula a célula em uma pilha raster. O algoritmo Maior que a frequência avalia célula a célula a frequência (número de vezes) que os valores de uma pilha de entrada de rasters são maiores que o valor de um raster de valores.

![image51](images/entries/97228db861367c2875dab0533ab616bb2ac2432c.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://github.com/root676)
### Novo algoritmo Menor que a frequência
Adicionamos alguns novos algoritmos raster que operam em uma base local célula a célula em uma pilha raster. O algoritmo Menor que a frequência avalia célula a célula a frequência (número de vezes) que os valores de uma pilha de entrada de rasters são menores que o valor de um raster de valores.

![image52](images/entries/114853cd3d7c245b56edea0024704c853997275c.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://github.com/root676)
### Novo algoritmo Posição mais baixa na pilha raster
Adicionamos algumas ferramentas de análise de posição de valor raster com esta nova versão do QGIS: O algoritmo *Posição mais baixa na pilha raster* avalia célula a célula a posição do raster com o valor mais baixo em uma pilha de rasters. As contagens de posição começam em 1 e vão até o número total de rasters de entrada. A ordem dos rasters de entrada é relevante para o algoritmo.

![image53](images/entries/f3383f5583c9096b1b8d1873679e1a495fac0485.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://github.com/root676)
### Novo algoritmo Posição mais alta na pilha raster
Adicionamos algumas ferramentas de análise de posição de valor raster com esta nova versão do QGIS: O algoritmo *Posição mais alta na pilha raster* avalia célula a célula a posição do raster com o valor mais alto em uma pilha de rasters. As contagens de posição começam em 1 e vão até o número total de rasters de entrada. A ordem dos rasters de entrada é relevante para o algoritmo.

![image54](images/entries/a730b8c1566c99bdebff09c783ae320b0c138d76.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://github.com/root676)
### Carregar resultados de processamento para o grupo de camadas
Agora os usuários podem definir opcionalmente um nome de grupo que garante que as camadas de saída resultantes adicionadas ao projeto ao usar a opção *Abrir arquivo de saída após executar o algoritmo* sejam agrupadas. Isso permite que todas as saídas de vários algoritmos de processamento sejam agrupadas para que possam ser facilmente localizadas na árvore de camadas e removidas, exportadas ou ter sua visibilidade alternada facilmente. ![image58](images/entries/414c68839518d5b658d6e6f1565f6c27e1f4336f.gif)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
### Adicionar algoritmo de estatísticas zonais que cria nova saída
Anteriormente, ao calcular estatísticas zonais, o algoritmo sempre atualizava a fonte de dados original, adicionando campos adicionais. Um novo algoritmo de estatísticas zonais foi adicionado, o qual cria uma nova saída. Esta funcionalidade é uma implementação da [solicitação de recurso 29504](https://github.com/qgis/QGIS/issues/29504).

Este recurso foi desenvolvido por [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Adicionar parâmetro de processamento de geometria
Adicionado um novo `QgisProcessingParameterGeometry` para passar geometrias como um parâmetro para algoritmos de processamento.

Isso fornece uma maneira de passar geometrias simples para algoritmos sem exigir uma camada de entrada.

Os casos de uso imediatos são:
- Algoritmos que podem precisar manipular geometrias de forma atômica.
- Delegação de algoritmos parentes.
- Uso com o processamento do qgis sem interface (headless) em ferramentas de processamento autônomas.

Recursos:
- O parâmetro é compatível com parâmetros de string, pois pode passar Well-Known-Text (WKT) como o valor.
- A interação atual do elemento é minimalista, pois usa apenas o elemento de texto de entrada para inserir o valor como WKT.

Este recurso foi desenvolvido por [David Marteau](https://api.github.com/users/dmarteau)
### Adicionar uma interface para determinar se é seguro para a aplicação sair
Foi adicionada uma interface para complementos e scripts registrarem lógica personalizada para evitar que a aplicação QGIS seja fechada. Isso permite que os complementos determinem se é seguro para a aplicação sair. Isso tornou possível permitir que complementos determinem se há alterações não salvas que devem ser salvas ou descartadas antes de permitir que o QGIS seja fechado, funcionalidade que já foi implementada no editor de scripts do console, evitando a perda de dados ao alertar os usuários quando houver alterações não salvas, em vez de encerrar a aplicação silenciosamente.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Opções de aplicativo e projeto
### Listar drivers vetoriais GDAL disponíveis
Uma aba *Drivers Vetoriais* está agora disponível na janela de Configurações GDAL do QGIS, que lista todos os drivers vetoriais GDAL disponíveis e permite que os usuários alternem seu estado ativo. Onde vários drivers podem ser usados para abrir dados de um tipo específico, os usuários agora podem modificar essas configurações para garantir que o driver pretendido seja usado ao importar tipos específicos de dados vetoriais. Por exemplo, os drivers FileGDB e OpenFileGDB são capazes de serem usados para importar arquivos .gdb, mas se o arquivo de dados tiver uma versão 9.x, o FileGDB não poderá abri-lo. Nesse caso, um usuário pode desativar o driver FileGDB e garantir que os dados sejam carregados usando o driver OpenFileGDB.

Esta funcionalidade aborda diretamente as limitações descritas na [Issue 18738](https://github.com/qgis/QGIS/issues/18738).

![image59](images/entries/5cc48d8ea8bc276446f8eae4a1c838e0d1f91a40.webp)

Este recurso foi desenvolvido por [Alexander Bruy](https://api.github.com/users/alexbruy)
### Detectar pasta de instalação do GRASS no MacOS
O MacOS anteriormente tinha uma configuração de parâmetro personalizado específica de plataforma Grass7Utils.GRASS_FOLDER. Isso causava falhas para muitos usuários com várias instalações do QGIS ou que tinham algumas configurações de pasta inválidas. O parâmetro foi removido e uma variável de ambiente GISBASE foi introduzida em seu lugar, que é comumente usada em scripts GRASS como o diretório de instalação \"raiz\", emulando o comportamento usado para detecção do GRASS em ambientes Windows. Se GISBASE não estiver presente (padrão), uma pesquisa é realizada por pastas grass em `QgsApplication.prefixPath()` (quando empacotado no formato bundle). Se não for encontrada, a instância autônoma do GRASS é pesquisada. O novo comportamento para o GRASS está alinhado com a metodologia usada para as ferramentas de processamento GDAL e SAGA.

Isto resolve a [Issue 38595](https://github.com/qgis/QGIS/issues/38595).

![image60](images/entries/e59bb83513293830df8ec4dcf825247b14dacc98.webp)

Este recurso foi desenvolvido por [Lutra Consulting (Peter Petrik)](https://api.github.com/users/PeterPetrik)
## Navegador
### Expor campos no navegador
Primeira parte da QEP <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/171>

Expõe colunas de campos no navegador para provedores que implementam a API de conexões:
- PG
- GPKG
- Spatialite
- MSSQL

As seguintes operações são suportadas nos campos:
- adicionar novo campo
- excluir campo

![image61](images/entries/87223743-a4b7e700-c37f-11ea-88a3-4b371bfadf89.gif)

![image62](images/entries/d4e761ad977a712aa1fc1fbc65d61c886e6e79fb.webp)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://api.github.com/users/elpaso)
## Provedores de dados
### Conexões de serviço de mosaico vetorial do ArcGIS
Foi adicionada uma opção para criar conexões para os Serviços de Mosaico Vetorial do ArcGIS para permitir que os usuários carreguem facilmente camadas de mosaico vetorial de serviços de mosaico vetorial do ArcGIS Server. Também foi adicionado suporte para autenticação, configuração e string de referência (referer) personalizada para conexões de mosaico vetorial.

Esta alteração adiciona opções explícitas de interface de usuário para adicionar e configurar conexões com serviços de mosaico vetorial da ESRI. Embora esses serviços usem a estrutura de mosaico vetorial padrão para recuperação de dados, eles podem ser adicionados diretamente criando uma conexão usando o ponto de extremidade da API VectorTileService no servidor ArcGIS.

Após um usuário adicionar uma camada de um VectorTileService, a estilização e a rotulagem padrão do servidor para a camada são carregadas automaticamente.

![image63](images/entries/e31c882fa9552ed6bd247f0092305ae8c153948a.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Propagação de metadados de camada confiável
A flag de confiança no nível do projeto é usada apenas para ler a extensão da camada vetorial a partir do xml, não do provedor.

Esta flag não estava disponível no nível da camada vetorial e do provedor de dados. Uma nova flag de leitura QgsMapLayer para propagar os metadados da camada confiável para a flag de leitura do projeto e uma nova flag de provedor para confiar na configuração da fonte de dados.

Confiar na configuração da fonte de dados permite que o provedor use metadados estimados, garante que a chave primária seja única e que o tipo de geometria detectável e o SRID sejam iguais aos solicitados.

Este recurso foi desenvolvido por [rldhont](https://api.github.com/users/rldhont)
### Adicionar suporte a colunas virtuais no Oracle
O suporte para colunas virtuais (geradas) do Oracle foi adicionado e é definido desta forma:

`sql CREATE TABLE QGIS.GENERATED_COLUMNS ( "pk" INTEGER PRIMARY KEY, "generated_field" GENERATED ALWAYS AS ('test:' || "pk") VIRTUAL);`

**Nota:** Não é possível definir uma coluna gerada em um campo SDO_GEOMETRY no Oracle.

Por enquanto, ao criar uma nova feição, o campo gerado é editável e não deveria ser. Um novo método de API precisa ser adicionado para recuperar o campo somente leitura do provedor, conforme discutido na [Issue 35995](https://github.com/qgis/QGIS/pull/35995#issuecomment-633055700).

Este recurso foi desenvolvido por [Julien Cabieces](https://api.github.com/users/troopa81)
### Adicionar opções avançadas para importações de dados
Foi introduzida uma nova funcionalidade que permite especificar parâmetros avançados ao importar camadas usando o provedor de dados OGR, abrindo um vasto leque de novas possibilidades, especialmente ao contornar problemas esperados em conjuntos de dados.

![image64](images/entries/e1c7474d19828b39f5872b289a1e8ba994556a10-1.webp)

![image65](images/entries/4a2d99c6ef6ec12e5f63a29ad00d9ebc3cd534e2.webp)

Este recurso foi desenvolvido por [Even Rouault](https://api.github.com/users/rouault)
## QGIS Server
### Ordenação da API WFS3 do QGIS Server
Adiciona funcionalidade de ordenação à API WFS3 do QGIS Server

Este recurso foi desenvolvido por [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Complemento de página inicial (landing page) do QGIS Server
Foi criado um complemento de página inicial para o QGIS Server, que é uma porta em C++ de <https://github.com/elpaso/qgis-server-landing-page-plugin>

![image66](images/entries/a2254bbef892835317a9f608afd8bd3722ee4b38.gif)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Variável de ambiente para desativar GetPrint e não carregar layouts
Uma nova variável de ambiente `QGIS_SERVER_DISABLE_GETPRINT` foi adicionada ao QGIS Server, a qual evita o carregamento de layouts quando os projetos são lidos e desativa a requisição WMS GetPrint, melhorando o tempo de leitura dos projetos.

Este recurso foi financiado por [Ifremer](https://wwz.ifremer.fr)

Este recurso foi desenvolvido por [3Liz](https://www.3liz.com)
### Variável de ambiente para confiar nos metadados da camada com configurações do servidor
A confiança nos metadados da camada pode ser definida no nível do projeto. Foi adicionada uma nova flag de leitura de projeto que permite forçar a confiança nos metadados da camada.

Para o QGIS Server, a opção de confiar nos metadados da camada pode ser substituída com a variável de ambiente `QGIS_SERVER_TRUST_LAYER_METADATA`.

Este recurso foi financiado por [Ifremer](https://wwz.ifremer.fr)

Este recurso foi desenvolvido por [3Liz](https://www.3liz.com)
## Correções Importantes
### Correções de bugs por Even Rouault
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| A rolagem na tabela de atributos de uma camada adicionada com o \"provedor de texto delimitado\" é quase impossível | [#38068](https://github.com/qgis/QGIS/issues/38068) | [PR #38735](https://github.com/qgis/QGIS/pull/38735) | [PR #38745](https://github.com/qgis/QGIS/pull/38745) |
| suporte para chaves de API via consulta (query) para implementadores de API OGC API - Features | [#38436](https://github.com/qgis/QGIS/issues/38436) | [PR #38738](https://github.com/qgis/QGIS/pull/38738) | N/A |
| SRC personalizado nem sempre alterna os parâmetros corretamente de wkt para string proj | [#38689](https://github.com/qgis/QGIS/issues/38689) | não é possível reproduzir |  |
| O cliente OGC API Features sempre usa limit=1000 | [#38666](https://github.com/qgis/QGIS/issues/38666) | não é possível reproduzir |  |
| A exportação para geopackage altera o tipo de campo de DATE para DATETIME | [#37857](https://github.com/qgis/QGIS/issues/37857) | não é um bug |  |
| Campo de data CSV sendo interpretado como tipo de hora | [#38091](https://github.com/qgis/QGIS/issues/38091) | [PR #38741](https://github.com/qgis/QGIS/pull/38741) | N/A |
| Diferença de transformação de coordenadas entre o QGIS e o Proj | [#38190](https://github.com/qgis/QGIS/issues/38190) | problema de uso |  |
| gdal_rasterize não funciona quando o arquivo tem o símbolo \'&\' no nome | [#38674](https://github.com/qgis/QGIS/issues/38674) | [PR #38743](https://github.com/qgis/QGIS/pull/38743) | [PR #38747](https://github.com/qgis/QGIS/pull/38747) |
| Despejo de núcleo (core dump) ao usar a identificação de feição em um polígono vetorial | [#36213](https://github.com/qgis/QGIS/issues/36213) | já corrigido |  |
| Erro no histograma raster do QGIS 3.10.8(LTR) | [#38298](https://github.com/qgis/QGIS/issues/38298) | [PR #38769](https://github.com/qgis/QGIS/pull/38769) | A Fazer |
| \[Postgres\] Não é possível editar o atributo quando não há chave primária | [#37917](https://github.com/qgis/QGIS/issues/37917) | na minha opinião, não é um bug |  |
| A alternância entre formatos de saída de informações WMS gera: CRITICAL QTableWidget: cannot insert an item that is already owned by another QTableWidget | [#37215](https://github.com/qgis/QGIS/issues/37215) | [PR #38770](https://github.com/qgis/QGIS/pull/38770) | [PR #38783](https://github.com/qgis/QGIS/pull/38783) |
| Salvar como GeoPackage: campos TEXT são convertidos para TEXT(255) | [#25405](https://github.com/qgis/QGIS/issues/25405) | já corrigido |  |
| A ferramenta \"Unir atributos por mais próximo\" assume por padrão \"Nenhum\" ao usar a distância máxima de 0 | [#38761](https://github.com/qgis/QGIS/issues/38761) | [PR #38773](https://github.com/qgis/QGIS/pull/38773) | Não, não é apropriado (consulte o [PR #38778](https://github.com/qgis/QGIS/pull/38778)) |
| Edições perdidas na camada do mesmo grupo de transações | [#38697](https://github.com/qgis/QGIS/issues/38697) | [PR #38779](https://github.com/qgis/QGIS/pull/38779) + [PR #38780](https://github.com/qgis/QGIS/pull/38780) | [PR #38824](https://github.com/qgis/QGIS/pull/38824) |
| A pré-visualização do Construtor de String de Expressão \'congela\' se o ID da feição for maior do que o disponível | [#38646](https://github.com/qgis/QGIS/issues/38646) | [PR #38797](https://github.com/qgis/QGIS/pull/38797) | N/A |
| VectorFileWriter/provedor OGR: contornar o bug do GDAL 3.1.x relacionado à criação de XLSX e ODS | não reportado | [PR #38837](https://github.com/qgis/QGIS/pull/38837) | [PR #38853](https://github.com/qgis/QGIS/pull/38853) |
| Elemento de operação de coordenadas: evitar repetir escopo e observações | não reportado | [PR #38847](https://github.com/qgis/QGIS/pull/38847) | N/A |
| Congelamento ao exibir a tabela de atributos de camada WFS | [#37224](https://github.com/qgis/QGIS/issues/37224) | [PR #38952](https://github.com/qgis/QGIS/pull/38952) | [PR #38956](https://github.com/qgis/QGIS/pull/38956) |
| Erro OGR ao editar um arquivo kml | [#39087](https://github.com/qgis/QGIS/issues/39087) | [Commit GDAL 72e1a4d7c96e0381d2d335857697b5f8e1668450](https://github.com/OSGeo/gdal/commit/72e1a4d7c96e0381d2d335857697b5f8e1668450) | Retroportado para a ramificação GDAL 3.1 também |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Esta feição foi desenvolvida por [Even Rouault](http://www.spatialys.com/)
### Correções de bugs por Alessandro Pasotti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| O carregamento de camadas PostGIS sem geometria especificada carrega todas as feições na tabela de atributos. | [PR #35367](https://github.com/qgis/QGIS/pull/35367) [#38565](https://github.com/qgis/QGIS/issues/38565) | Apenas retroportar | [PR #38736](https://github.com/qgis/QGIS/pull/38736) |
| API do Servidor: o projeto atual não é mais definível | [#38755](https://github.com/qgis/QGIS/issues/38755) | [PR #38758](https://github.com/qgis/QGIS/pull/38758) | [PR #38758](https://github.com/qgis/QGIS/pull/38758) |
| Camada PostGIS salva em um projeto 3.10 falha ao carregar corretamente no 3.14 | [#38567](https://github.com/qgis/QGIS/issues/38567) | [PR #38763](https://github.com/qgis/QGIS/pull/38763) | N/A |
| Servidor WFS-T 1.1.0 com maiúsculas/minúsculas incorretas para totalUpdated, totalInserted, totalDeleted | [#38558](https://github.com/qgis/QGIS/issues/38558) | [PR #38764](https://github.com/qgis/QGIS/pull/38764) | A Fazer |
| O Servidor trava no GetLegendGraphics quando a RULE não existe. | [#38766](https://github.com/qgis/QGIS/issues/38766) | [PR #38775](https://github.com/qgis/QGIS/pull/38775) | [PR #38794](https://github.com/qgis/QGIS/pull/38794) |
| A visualização de formulário fica presa no último valor não nulo mostrado para alguns atributos ao navegar pelos dados | [#38552](https://github.com/qgis/QGIS/issues/38552) | [PR #38801](https://github.com/qgis/QGIS/pull/38801) | A Fazer |
| A substituição de rotação de marcador simples da linha de marcador não respeita a configuração de seguir a direção da linha | [#38716](https://github.com/qgis/QGIS/issues/38716) | [PR #38815](https://github.com/qgis/QGIS/pull/38815) |  |
| Incapaz de acoplar o elemento \"opções de vnapping\" | [#38604](https://github.com/qgis/QGIS/issues/38604) | funciona para mim |  |
| Não é possível ler fontes de dados PG quando salvas na versão 3.10 e usando combinação de serviço/autenticação | [#38809](https://github.com/qgis/QGIS/issues/38809) | [PR #38833](https://github.com/qgis/QGIS/pull/38833) | N/A |
| O botão \"cancelar\" do DB Manager para parar uma consulta não está funcionando | [#38092](https://github.com/qgis/QGIS/issues/38092) | [PR #38870](https://github.com/qgis/QGIS/pull/38870) | N/A |
| Aprimoramento do GDAL relacionado a [#38092](https://github.com/qgis/QGIS/issues/38092) | [#38092](https://github.com/qgis/QGIS/issues/38092)2 | <https://github.com/OSGeo/gdal/pull/2953#event-3788638320> | N/A |
| Problema de valores de deslocamento (shift) ao criar um novo campo no DB Manager | [#38800](https://github.com/qgis/QGIS/issues/38800) | funciona para mim |  |
| Problema com WMS VUV | [#38924](https://github.com/qgis/QGIS/issues/38924) | funciona para mim |  |
| Gerenciador de Fonte de Dados: Janela WMS/WMTS não redimensionável | [#38903](https://github.com/qgis/QGIS/issues/38903) | funciona para mim, aguardando feedback |  |
| A opção da aba do formulário \"Mostrar como caixa de grupo\" não será salva ou aplicada | [#38539](https://github.com/qgis/QGIS/issues/38539) | funciona para mim |  |
| O bloqueio de escala é ignorado ao movimentar o mapa | [#38953](https://github.com/qgis/QGIS/issues/38953) | [PR #38954](https://github.com/qgis/QGIS/pull/38954) | N/A |
| O bug de zoom à camada sobrescreve a escala bloqueada | [#38417](https://github.com/qgis/QGIS/issues/38417) | [PR #38954](https://github.com/qgis/QGIS/pull/38954) | N/A |
| Nomes de colunas repetidos causam problemas de visualização no DB Manager | [#38976](https://github.com/qgis/QGIS/issues/38976) | [PR #38981](https://github.com/qgis/QGIS/pull/38981) | N/A |
| \"show search_path\" retorna 0 linhas | [#38975](https://github.com/qgis/QGIS/issues/38975) | [PR #38981](https://github.com/qgis/QGIS/pull/38981) | N/A |
| PG NOTIFY inacessível | [#38986](https://github.com/qgis/QGIS/issues/38986) | funciona para mim |  |
| Correção para renomear esquema do gerenciador de banco de dados PG | [#38998](https://github.com/qgis/QGIS/issues/38998) | [PR #39000](https://github.com/qgis/QGIS/pull/39000) | N/A |
| Vários problemas de UX de itens do navegador PG | [#39001](https://github.com/qgis/QGIS/issues/39001) | [PR #39006](https://github.com/qgis/QGIS/pull/39006) | N/A |
| Vetor virtual não carrega corretamente no Windows | [#35016](https://github.com/qgis/QGIS/issues/35016) | funciona para mim no Windows/master atual |  |
| DB Manager: comentários de campo do PostgreSQL não são exibidos corretamente | [#38394](https://github.com/qgis/QGIS/issues/38394) | [PR #39026](https://github.com/qgis/QGIS/pull/39026) |  |
| Apenas a primeira linha para tabela raster PostGIS na pré-visualização do DB Manager e ao adicionar camada à tela do mapa | [#39017](https://github.com/qgis/QGIS/issues/39017) | [PR #39039](https://github.com/qgis/QGIS/pull/39039) | N/A |
| consulta PostGIS errônea ao tentar descobrir relações | [#39036](https://github.com/qgis/QGIS/issues/39036) |  |  |
| muitas tabelas adicionais que já estão carregadas no projeto são carregadas no carregamento do projeto devido a dependências de camadas | [#39025](https://github.com/qgis/QGIS/issues/39025) | [PR #39043](https://github.com/qgis/QGIS/pull/39043) | N/A |
| Correção parcial para: Atribuições erradas de valores raster para simbologia de valores Paletados/Únicos ou Pseudocolor de Banda Única | [#39058](https://github.com/qgis/QGIS/issues/39058) | [PR #39071](https://github.com/qgis/QGIS/pull/39071) | N/A |
| Permitir definir a precisão para classificação de pseudocolor de banda única raster | não reportado | [PR #39079](https://github.com/qgis/QGIS/pull/39079) |  |
| Correção completa para: Atribuições erradas de valores raster para simbologia de valores Paletados/Únicos ou Pseudocolor de Banda Única | [#39058](https://github.com/qgis/QGIS/issues/39058) | [PR #39088](https://github.com/qgis/QGIS/pull/39088) | Arriscado |
| Falha com a sequência de identificadores ao adicionar feição | [#39093](https://github.com/qgis/QGIS/issues/39093) | funciona para mim |  |
| Exportar relatório para PDF causa interrupção no QGIS se nenhum layout estiver em modo de edição | [#39086](https://github.com/qgis/QGIS/issues/39086) | [PR #39135](https://github.com/qgis/QGIS/pull/39135) | A Fazer |
| Raster PG: rasters de ponto flutuante não exibem valores nodata corretamente no master/3.14 | [#39142](https://github.com/qgis/QGIS/issues/39142) | [#39142](https://github.com/qgis/QGIS/issues/39142) |  |
| Exceções da chamada de API Python QgsAbstractDatabaseProviderConnection::TableProperty não convertidas para QgsProviderConnectionException | [#39151](https://github.com/qgis/QGIS/issues/39151) | [PR #39152](https://github.com/qgis/QGIS/pull/39152) | N/A |
| DB Manager incapaz de mostrar coluna de geografia PostGIS | [#37666](https://github.com/qgis/QGIS/issues/37666) | [PR #39154](https://github.com/qgis/QGIS/pull/39154) | N/A |
| definir um campo como NULL via calculadora de campo trava o qgis | [#39178](https://github.com/qgis/QGIS/issues/39178) | [PR #39257](https://github.com/qgis/QGIS/pull/39257) | A Fazer |
| Camada X: A feição possui atributos em excesso (esperados 5, recebidos 7) quando \"Criação Automática de Grupo de Transação\" está ativada | [#39230](https://github.com/qgis/QGIS/issues/39230) | [PR #39267](https://github.com/qgis/QGIS/pull/39267) | [PR #39278](https://github.com/qgis/QGIS/pull/39278) |
| interrupção não relatada ao chamar lastError do provedor de dados quando não há erros | não reportado | [PR #39267](https://github.com/qgis/QGIS/pull/39267) | N/A |
| Interrupção ao digitalizar uma feição quando o grupo de transação está ativado (após salvar) | [#39265](https://github.com/qgis/QGIS/issues/39265) | [PR #39283](https://github.com/qgis/QGIS/pull/39283) |  |
| Grupos de transação: camadas não atuais são definidas como não editáveis após salvar | [#39282](https://github.com/qgis/QGIS/issues/39282) | [PR #39286](https://github.com/qgis/QGIS/pull/39286) | não crítico |
| OGR decodeUri: ser tolerante quanto a maiúsculas e minúsculas de layerName | não relatado, mas impacta a Documentação do QGIS | [PR #39328](https://github.com/qgis/QGIS/pull/39328) | N/A |
| Manipulação incorreta de extensão em links quando o nome da camada possui pontos | não reportado | [PR #39346](https://github.com/qgis/QGIS/pull/39346) | N/A |
| Senhas são codificadas em URL antes da codificação base64 para autenticação HTTP Basic | [#39243](https://github.com/qgis/QGIS/issues/39243) | [PR #39347](https://github.com/qgis/QGIS/pull/39347) | [PR #39382](https://github.com/qgis/QGIS/pull/39382) |
| Interrupção do QGIS no menu Configurações se NÃO estiver em inglês | [#39430](https://github.com/qgis/QGIS/issues/39430) | [PR #39434](https://github.com/qgis/QGIS/pull/39434) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it/)
### Correções de bugs por Peter Petrik
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Problema ao exibir malha e rotação da tela | [#35147](https://github.com/qgis/QGIS/issues/35147) | [PR #38795](https://github.com/qgis/QGIS/pull/38795)/files | não, não crítico |
| Interrupção ao tentar usar malha | [#31773](https://github.com/qgis/QGIS/issues/31773) | não é possível reproduzir |  |
| Comportamento incorreto do Gerenciador de Favoritos Espaciais e interrupção do aplicativo | [#35348](https://github.com/qgis/QGIS/issues/35348) | não é possível reproduzir |  |
| Erro de segmentação 11 ao encerramento do QGIS no MacOS | não reportado | [PR #38806](https://github.com/qgis/QGIS/pull/38806) | [PR #38748](https://github.com/qgis/QGIS/pull/38748) |
| Interrupção ao criar nova conexão MSSQL no macOS | [#35026](https://github.com/qgis/QGIS/issues/35026) | [PR #39084](https://github.com/qgis/QGIS/pull/39084) | sistema de empacotamento diferente\... |
| qgis_process está instalado no local incorreto no MacOS | [#38447](https://github.com/qgis/QGIS/issues/38447) | [Commit do Empacotador Mac 97b0ec974e2309e447ebb69c4117580db27af6f0](https://github.com/qgis/QGIS-Mac-Packager/commit/97b0ec974e2309e447ebb69c4117580db27af6f0) | N/A |
| Incapaz de executar o complemento GRASS no MacOS | [#32511](https://github.com/qgis/QGIS/issues/32511) | [Commit do Empacotador Mac 218a571f6f268dcc4490ebe1a00068bfe363b2ae](https://github.com/qgis/QGIS-Mac-Packager/commit/218a571f6f268dcc4490ebe1a00068bfe363b2ae) | sistema de empacotamento diferente\... |
| Processamento: GRASS r.drain falha no macOS: \"No module named site\", \"Raster not found\" | [#36126](https://github.com/qgis/QGIS/issues/36126) | [Commit do Empacotador Mac 218a571f6f268dcc4490ebe1a00068bfe363b2ae](https://github.com/qgis/QGIS-Mac-Packager/commit/218a571f6f268dcc4490ebe1a00068bfe363b2ae) | sistema de empacotamento diferente\... |
| O diálogo de opções da caixa de ferramentas de processamento do Grass7 deve incluir uma maneira de especificar um caminho para o binário do GRASS, sobrepondo-se a Grass7Utils.command | [#29454](https://github.com/qgis/QGIS/issues/29454) | não é possível reproduzir |  |
| Erro de caminho no complemento GRASS QGIS 3.14 | [#38595](https://github.com/qgis/QGIS/issues/38595) | [PR #38840](https://github.com/qgis/QGIS/pull/38840) | sistema de empacotamento diferente\... |
| Nenhum diálogo de impressão ou diálogo de configuração de página no macOS | [#30791](https://github.com/qgis/QGIS/issues/30791) | não é possível reproduzir |  |
| A tela inicial persiste enquanto o diálogo \'Manipular Camadas Inválidas\' está aberto | [#34784](https://github.com/qgis/QGIS/issues/34784) | [PR #38842](https://github.com/qgis/QGIS/pull/38842) | inadequado |
| bug de janela pop-up dos termos de licença do qgis | [#38588](https://github.com/qgis/QGIS/issues/38588) | não é possível reproduzir |  |
| Não é mais possível carregar imagens em formulários personalizados | [#30833](https://github.com/qgis/QGIS/issues/30833) | já corrigido pelo [Problema do Empacotador Mac #3](https://github.com/qgis/QGIS-Mac-Packager/issues/3) | inadequado |
|  | [Problema do Empacotador Mac #83](https://github.com/qgis/QGIS-Mac-Packager/issues/83) | [Commit do Empacotador Mac 36f86759649abc4cb8f6875f6ad934070c13d56e](https://github.com/qgis/QGIS-Mac-Packager/commit/36f86759649abc4cb8f6875f6ad934070c13d56e) | sistema de empacotamento diferente\... |
| Projeções não são lidas na Compilação Noturna do MacOS | [#38919](https://github.com/qgis/QGIS/issues/38919) | [PR #38922](https://github.com/qgis/QGIS/pull/38922) | sistema de empacotamento diferente\... |
| camadas no formato .osm não estão carregando | [Problema do Empacotador Mac #84](https://github.com/qgis/QGIS-Mac-Packager/issues/84) | não é possível reproduzir | funciona no 3.10 |
| pacote python de metadados ausente | [Problema do Empacotador Mac #87](https://github.com/qgis/QGIS-Mac-Packager/issues/87) | [Commit do Empacotador Mac 7c94749579acaf059e9b6c5094c7a2cb74d17f7a](https://github.com/qgis/QGIS-Mac-Packager/commit/7c94749579acaf059e9b6c5094c7a2cb74d17f7a) | sistema de empacotamento diferente\... |
| Exportação GeoPDF falha | [Problema do Empacotador Mac #75](https://github.com/qgis/QGIS-Mac-Packager/issues/75) | funciona agora com qgis-deps-0.5.5 | sistema de empacotamento diferente\... |
| Console do GRASS não funciona no Mac | [#38961](https://github.com/qgis/QGIS/issues/38961) | [Commit do Empacotador Mac bfc4ca0717de0e496d98f91e7a28e85216763ab1](https://github.com/qgis/QGIS-Mac-Packager/commit/bfc4ca0717de0e496d98f91e7a28e85216763ab1) | sistema de empacotamento diferente\... |
| Complemento de Processamento causa interrupção no QGIS na compilação diária (Nightly Build) do macOS | [#38960](https://github.com/qgis/QGIS/issues/38960) | [PR #38973](https://github.com/qgis/QGIS/pull/38973) | sistema de empacotamento diferente\... |
| Interrupção do programa ao colar o nome do arquivo | [#38939](https://github.com/qgis/QGIS/issues/38939) | não é possível reproduzir |  |
| Caminho padrão do Python incorreto no QGIS Server no macOS | [#29843](https://github.com/qgis/QGIS/issues/29843) | [Commit do Empacotador Mac 1a6ccb6e60adbfbbe05839e0c507e675a71c2491](https://github.com/qgis/QGIS-Mac-Packager/commit/1a6ccb6e60adbfbbe05839e0c507e675a71c2491) | sistema de empacotamento diferente\... |
| qgis_map.fcgi no macOS não encontra as bibliotecas | [#29399](https://github.com/qgis/QGIS/issues/29399) | [Commit do Empacotador Mac 1a6ccb6e60adbfbbe05839e0c507e675a71c2491](https://github.com/qgis/QGIS-Mac-Packager/commit/1a6ccb6e60adbfbbe05839e0c507e675a71c2491) | sistema de empacotamento diferente\... |
| Provedor GRASS não consegue obter a projeção | [#31397](https://github.com/qgis/QGIS/issues/31397) | [Commit do Empacotador Mac bfdeab3f5c2ae9465efd1a55a29c0bbc9a88cd95](https://github.com/qgis/QGIS-Mac-Packager/commit/bfdeab3f5c2ae9465efd1a55a29c0bbc9a88cd95) | sistema de empacotamento diferente\... |
| QGIS com interrupção na inicialização no Mac | [#38858](https://github.com/qgis/QGIS/issues/38858) | perfil de usuário corrompido | N/A |
| O navegador não consegue abrir Volumes no macOS | [#29702](https://github.com/qgis/QGIS/issues/29702) | [PR #39096](https://github.com/qgis/QGIS/pull/39096) | não, não crítico |
| Argumento de palavra-chave inesperado \'auth\' no MetaSearch | [#38074](https://github.com/qgis/QGIS/issues/38074) | não é possível reproduzir na branch principal (master) | sistema de empacotamento diferente\... |
| Nenhum complemento do QGIS encontrado em /Applications/QGIS3.10.app/Contents/MacOS/../PlugIns/qgis | [#39044](https://github.com/qgis/QGIS/issues/39044) | não é possível reproduzir na branch principal (master) | sistema de empacotamento diferente\... |
| Painel de navegação: incapaz de encontrar todas as unidades conectadas | [#24641](https://github.com/qgis/QGIS/issues/24641) | duplicata de [#29702](https://github.com/qgis/QGIS/issues/29702) para o MacOS |  |
| As configurações do provedor para o GRASS evitam ativar o OTB | [#39112](https://github.com/qgis/QGIS/issues/39112) | não é possível reproduzir na branch principal (master) |  |
| Não é possível abrir vetor GeoJSON via protocolo HTTP no Windows e macOS | [#37107](https://github.com/qgis/QGIS/issues/37107) | \"[Commit do Empacotador Mac d06bc3ac933c75071f36937aaf8189920dccc503](https://github.com/qgis/QGIS-Mac-Packager/commit/d06bc3ac933c75071f36937aaf8189920dccc503) | sistema de empacotamento diferente\... |
| Interrupção do QGIS 3.0.1 - Reduzir o zoom ao mover o nó causa a interrupção do QGIS | [#26509](https://github.com/qgis/QGIS/issues/26509) | não é possível reproduzir |  |
| Interrupção ao alternar perfis de usuário (muito cedo?) | [#26993](https://github.com/qgis/QGIS/issues/26993) | não é possível reproduzir |  |
| Abortado ao depurar o complemento python com o pdb | [#27201](https://github.com/qgis/QGIS/issues/27201) | não é possível reproduzir/não válido |  |
| Personalização: o seletor de elementos não pode selecionar o ícone de uma barra de ferramentas quando ele está sob um grupo de ícones | [#22967](https://github.com/qgis/QGIS/issues/22967) | [PR #39209](https://github.com/qgis/QGIS/pull/39209) | não crítico |
| O QGIS no macOS pode salvar arquivos no formato qgz, mas não abre arquivos no formato qgz | [#39204](https://github.com/qgis/QGIS/issues/39204) | não é possível reproduzir |  |
| O ponteiro do mouse continua alternando o tipo | [#32947](https://github.com/qgis/QGIS/issues/32947) | provavelmente recurso desejado, não um erro |  |
| Erro na função de agregação na versão do macOS | \"[#32932](https://github.com/qgis/QGIS/issues/32932) | não é possível reproduzir na branch principal (master) | sistema de empacotamento diferente\... |
| Limpar o filtro na Barra de ferramentas de aderência \> Editar configuração avançada causa interrupção | [#29750](https://github.com/qgis/QGIS/issues/29750) | não é possível reproduzir na branch principal (master) |  |
| Janela de Configurações de Aderência com Mapeamento Noturno, baixa legibilidade | [#29751](https://github.com/qgis/QGIS/issues/29751) | já corrigido |  |
| Mesclagem de raster falha no macOS | [#39213](https://github.com/qgis/QGIS/issues/39213) | não é possível reproduzir na branch principal (master) | sistema de empacotamento diferente\... |
| Não é possível obter informações sobre a feição WFS na compilação diária do macOS | [#39223](https://github.com/qgis/QGIS/issues/39223) | [Commit do Empacotador Mac 54872e06a43ef61bf6dae8242e121bd5cec8be11](https://github.com/qgis/QGIS-Mac-Packager/commit/54872e06a43ef61bf6dae8242e121bd5cec8be11) | sistema de empacotamento diferente\... |
| O QGIS 3.4.10 trava - Python | [#31304](https://github.com/qgis/QGIS/issues/31304) | já corrigido | já corrigido |
| Exportar vetor GRASS (salvar como\...) causa a interrupção do QGIS | [#37508](https://github.com/qgis/QGIS/issues/37508) | [PR #39284](https://github.com/qgis/QGIS/pull/39284) | A Fazer |
| Interrupção ao carregar projeto 3D com terreno MDE e símbolos que usam valor de altura sobre o terreno | [#35483](https://github.com/qgis/QGIS/issues/35483) | [PR #39287](https://github.com/qgis/QGIS/pull/39287) | A Fazer |
| Criando vista 3D a partir de raster | [#37163](https://github.com/qgis/QGIS/issues/37163) | duplicata de [#35483](https://github.com/qgis/QGIS/issues/35483) | N/A |
| Interrupção ao mover a câmera em 3D | \"[#37881](https://github.com/qgis/QGIS/issues/37881) | não é possível reproduzir na branch principal (master) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Correção de bugs por Paul Blottiere
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Problema de quebra de linha ao editar a expressão de \"Decoração de etiqueta de título\" | [#37803](https://github.com/qgis/QGIS/issues/37803) | [PR #38817](https://github.com/qgis/QGIS/pull/38817) | [PR #38748](https://github.com/qgis/QGIS/pull/38748) |
| QGIS Server GetPrint: Camada EXTERNAL_WMS sobre a camada QGIS | [#35873](https://github.com/qgis/QGIS/issues/35873) | [PR #38548](https://github.com/qgis/QGIS/pull/38548) | N/A |
| Correções na certificação de feições da OGC API | não reportado | [PR #37622](https://github.com/qgis/QGIS/pull/37622) | N/A |
| Ajuda desatualizada para opções do grupo de posicionamento de etiquetas \"dados definidos\" | [#36680](https://github.com/qgis/QGIS/issues/36680) | [PR #37344](https://github.com/qgis/QGIS/pull/37344) |  |
| Server GetFeatureInfo retorna 0 onde deveria retornar NULL | [#37781](https://github.com/qgis/QGIS/issues/37781) | [PR #38807](https://github.com/qgis/QGIS/pull/38807) |  |
| A função z retorna NaN quando usada com uma geometria de ponto 2D | [#37772](https://github.com/qgis/QGIS/issues/37772) | [PR #38831](https://github.com/qgis/QGIS/pull/38831) |  |
| A função m retorna NaN quando usada com uma geometria de ponto 2D | não reportado | [PR #38831](https://github.com/qgis/QGIS/pull/38831)/commits/829ee25d431b2b3d1ea08fa8a930bb519ab2dd2f |  |
| processing.algorithmHelp a partir do terminal (fora do QGIS desktop) | [#37524](https://github.com/qgis/QGIS/issues/37524) | não é possível reproduzir |  |
| A opção \"Fazer cache da camada de junção na memória\" não alterna ao editar propriedades de junção | [#37326](https://github.com/qgis/QGIS/issues/37326) | [PR #38838](https://github.com/qgis/QGIS/pull/38838) |  |
| As dicas de mapa não devem aparecer para feições invisíveis | [#37066](https://github.com/qgis/QGIS/issues/37066) | [PR #38861](https://github.com/qgis/QGIS/pull/38861) |  |
| Mesclar feições: valor manual não é respeitado | [#37659](https://github.com/qgis/QGIS/issues/37659) | [PR #39083](https://github.com/qgis/QGIS/pull/39083) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Paul Blottiere](https://hytech-imaging.fr/)
### Correções de bugs por Matthias Kuhn
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Nós da legenda sobrepondo-se uns aos outros após a inserção | [#38881](https://github.com/qgis/QGIS/issues/38881) | [PR #38882](https://github.com/qgis/QGIS/pull/38882) | não crítico |
| Baixo desempenho da legenda com legendas complexas | [#38890](https://github.com/qgis/QGIS/issues/38890) | [PR #38891](https://github.com/qgis/QGIS/pull/38891) | não crítico |
| Camadas AMS não podem ser adicionadas quando nenhum SRC de projeto está definido | [#38892](https://github.com/qgis/QGIS/issues/38892) | [PR #38893](https://github.com/qgis/QGIS/pull/38893) | sem intenção |
| Problemas de desempenho da legenda | [#38978](https://github.com/qgis/QGIS/issues/38978) | [PR #39066](https://github.com/qgis/QGIS/pull/39066) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Matthias Kuhn](https://www.opengis.ch/)
### Correções de bugs por Julien Cabieces
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| QgsProcessingAlgRunnerTask iniciada dentro da função causa interrupção no QGIS | [#38583](https://github.com/qgis/QGIS/issues/38583) | Não será corrigido |  |
| Símbolo do gerador de geometria não renderizado se a própria feição não estiver na tela do mapa | [#38579](https://github.com/qgis/QGIS/issues/38579) | Comentários |  |
| Elemento de relação nas abas do formulário de entrada - valor NULL preenchido com dados no formulário | [#38549](https://github.com/qgis/QGIS/issues/38549) | Não será aplicado o backport (muito arriscado) | (Fechado) [#38549](https://github.com/qgis/QGIS/issues/38549) |
| Mensagem de aviso: Dependência do formulário de camada ausente: a camada \'layerX\' requer que a camada \'layerY\' seja carregada | [PR #38802](https://github.com/qgis/QGIS/pull/38802) | [PR #38802](https://github.com/qgis/QGIS/pull/38802) | N/A |
| Ao embutir uma camada, a expressão de exibição de uma referência de relação não é aproveitada | [#38422](https://github.com/qgis/QGIS/issues/38422) | Fechado (Solicitação de Recurso) |  |
| o atalho de teclado CTRL+C copia apenas a primeira célula, não a linha inteira | [#37503](https://github.com/qgis/QGIS/issues/37503) | [PR #38810](https://github.com/qgis/QGIS/pull/38810) |  |
| se o atalho estiver definido para copiar feições, o Ctrl+C não funciona mais | [#37401](https://github.com/qgis/QGIS/issues/37401) | Duplicata de #37503 |  |
| Organizar colunas não funciona se a tabela estiver vazia | [#38653](https://github.com/qgis/QGIS/issues/38653) | Superior (Qt) |  |
| Copiar e colar estilo para formulários ignora o tipo de elemento de edição | [#37702](https://github.com/qgis/QGIS/issues/37702) | [PR #38836](https://github.com/qgis/QGIS/pull/38836) |  |
| Manter a ordem ao arrastar e soltar vários elementos | [#37038](https://github.com/qgis/QGIS/issues/37038) | [PR #38844](https://github.com/qgis/QGIS/pull/38844) | [PR #39239](https://github.com/qgis/QGIS/pull/39239) |
| Interrupção do QGIS ao remover QgsAnnotation no Python | [#36098](https://github.com/qgis/QGIS/issues/36098) | Comentários |  |
| Erro na instrução SQL para camadas virtuais pode bloquear camadas na tela do mapa | [#34378](https://github.com/qgis/QGIS/issues/34378) | [PR #38949](https://github.com/qgis/QGIS/pull/38949) | [PR #39023](https://github.com/qgis/QGIS/pull/39023) |
| Campo virtual na camada virtual não encontrado | [#38523](https://github.com/qgis/QGIS/issues/38523) | Comentários |  |
| Coluna de ID fechada para camada temporária não é detectada ao criar camadas virtuais usando o gerenciador de fonte de dados | [#34830](https://github.com/qgis/QGIS/issues/34830) | Não será corrigido |  |
| Campo virtual booleano inutilizável em camadas virtuais | [#31798](https://github.com/qgis/QGIS/issues/31798) | [PR #38957](https://github.com/qgis/QGIS/pull/38957) | [PR #38748](https://github.com/qgis/QGIS/pull/38748) |
| falha ao gerar camada de geometria virtual com base no campo wkt virtual | [#28265](https://github.com/qgis/QGIS/issues/28265) | Comentários |  |
| Campos virtuais fechados não podem ser filtrados | [#28072](https://github.com/qgis/QGIS/issues/28072) | Não reproduzido |  |
| QGIS interrompido após remoção do campo calculado | [#26486](https://github.com/qgis/QGIS/issues/26486) | Não reproduzido |  |
| sql \"order by\" não funciona com o recurso \"Adicionar/Editar Camada Virtual\" | [#29043](https://github.com/qgis/QGIS/issues/29043) | Não será corrigido |  |
| O formulário falha ao inicializar \$geometry | [#34791](https://github.com/qgis/QGIS/issues/34791) | [PR #39041](https://github.com/qgis/QGIS/pull/39041) |  |
| Oracle - não é possível criar ou modificar uma conexão | [#38979](https://github.com/qgis/QGIS/issues/38979) | [PR #39131](https://github.com/qgis/QGIS/pull/39131) |  |
| Testar conexão DB Oracle pronta - OK desativado! | [#39116](https://github.com/qgis/QGIS/issues/39116) | Duplicata de #38979 |  |
| O engate dependente da escala não é ativado enquanto exibe a escala como \"1:xxxxxx\" | [#39031](https://github.com/qgis/QGIS/issues/39031) | [PR #39133](https://github.com/qgis/QGIS/pull/39133) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Julien Cabieces](https://www.oslandia.com/)
### Correções de bugs por Denis Rouzaud
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| determinar corretamente se as variáveis são estáticas na expressão agregada e no filtro, fornecer \@parent em agregados genéricos | [#33382](https://github.com/qgis/QGIS/issues/33382) | [PR #39391](https://github.com/qgis/QGIS/pull/39391) | não |
| Congelamento ao usar agregação em um campo virtual | [#39366](https://github.com/qgis/QGIS/issues/39366) | Não será corrigido |  |
| Corrigir cálculo de âncora de marcador SVG e melhorar limites | [PR #39336](https://github.com/qgis/QGIS/pull/39336) |  |  |
| Melhorar interface SVG + remover código duplicado | [PR #39421](https://github.com/qgis/QGIS/pull/39421) |  |  |
| Melhorar interface SVG + remover código duplicado | [PR #39519](https://github.com/qgis/QGIS/pull/39519) |  |  |
| Melhorar interface SVG + remover código duplicado | [PR #39524](https://github.com/qgis/QGIS/pull/39524) |  |  |
| Corrigir duplicação de feições | [PR #39548](https://github.com/qgis/QGIS/pull/39548) |  |  |
| corrigir duplicação de feição sendo interrompida a 1 nível de profundidade | [PR #39550](https://github.com/qgis/QGIS/pull/39550) |  |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Denis Rouzaud](https://www.opengis.ch/)
### Correções de bugs por Olivier Dalang
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Problemas principais do corretor de topologia | não reportado | [PR #39392](https://github.com/qgis/QGIS/pull/39392) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Olivier Dalang](https://www.opengis.ch/)
### Correções de bugs por Nyall Dawson
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Corrigir interrupção no dbmanager | [#38393](https://github.com/qgis/QGIS/issues/38393) | [Commit 8c623b268ed94ef65aa19e2271be10b75e1ef36a](https://github.com/qgis/QGIS/commit/8c623b268ed94ef65aa19e2271be10b75e1ef36a) | N/A |
| Corrigir problemas de tamanho de página GeoPDF quando aberto no Acrobat Reader | [#33465](https://github.com/qgis/QGIS/issues/33465) | [Commit 460bf8e534eb32ccba665918a615b55a8cbccadd](https://github.com/qgis/QGIS/commit/460bf8e534eb32ccba665918a615b55a8cbccadd) | Adiado até testes de usuário mais amplos |
| Melhorar a iluminação padrão de cenas 3D | não reportado | [Commit 350bc602e0ecd0f93dc2cc90ab34ce09993a687b](https://github.com/qgis/QGIS/commit/350bc602e0ecd0f93dc2cc90ab34ce09993a687b) | N/A |
| Permitir a conversão de resultados de QgsFeatureStoreList para objetos Python | [#39479](https://github.com/qgis/QGIS/issues/39479) | [Commit 49c508921d7ccb59b1f1abaff4f890456cca1455](https://github.com/qgis/QGIS/commit/49c508921d7ccb59b1f1abaff4f890456cca1455) | Muito arriscado |
| Corrigir símbolo de pré-visualização quando o deslocamento de símbolos de ponto não é mostrado corretamente | não reportado | [Commit 62409b92ce20a84dd92188cf42a98d7cdc0b08c3](https://github.com/qgis/QGIS/commit/62409b92ce20a84dd92188cf42a98d7cdc0b08c3) | N/A |
| Usar comportamento de clique-clique para ferramentas de rotação e marcador de deslocamento | não reportado | [Commit 00a3a6b8057f96dfa6c37943427a276cd3a5065d](https://github.com/qgis/QGIS/commit/00a3a6b8057f96dfa6c37943427a276cd3a5065d) | N/A |
| Evitar travamentos massivos da interface quando uma camada tiver ações complexas definidas | não reportado | [Commit 9aa805c15bb2cf8f9ba33fd2905f5784d6eb4668](https://github.com/qgis/QGIS/commit/9aa805c15bb2cf8f9ba33fd2905f5784d6eb4668) | Muito arriscado |
| Garantir que a expressão de exibição seja usada para a ferramenta de ação do mapa, e não IDs de feição brutos | não reportado | [Commit e304d4d7e3eae0f48f336c7eb34542be6055df5d](https://github.com/qgis/QGIS/commit/e304d4d7e3eae0f48f336c7eb34542be6055df5d) | Baixa prioridade |
| Melhorar a experiência do usuário ao configurar luzes em uma cena 3D, corrige interface confusa | não reportado | [Commit 3019b82100d4fc405f64cebcddf9aaae253c4293](https://github.com/qgis/QGIS/commit/3019b82100d4fc405f64cebcddf9aaae253c4293) | N/A |
| Corrigir feições com geometrias inválidas que não podem ser selecionadas | [#38460](https://github.com/qgis/QGIS/issues/38460) | [Commit 22c2c5a41c7ca25cb1fdbb0e121578a2d9386d4d](https://github.com/qgis/QGIS/commit/22c2c5a41c7ca25cb1fdbb0e121578a2d9386d4d) | N/A |
| Exibir aba de metadados para camadas de malha | não reportado | [Commit 9482b1be70f36f778f6a409847244c5ff8a6a739](https://github.com/qgis/QGIS/commit/9482b1be70f36f778f6a409847244c5ff8a6a739) | N/A |
| Corrigir codecs de texto ausentes em instalações do Windows | [#36871](https://github.com/qgis/QGIS/issues/36871) | [Commit c3ca85e60bec73056bd87c426fd71c8f578363cb](https://github.com/qgis/QGIS/commit/c3ca85e60bec73056bd87c426fd71c8f578363cb) | Muito arriscado |
| Não forçar a rasterização de um mapa de layout inteiro apenas porque uma camada vetorial não possui 100% de opacidade | não reportado | [Commit 2d15a4cfad6c732cf640fbb0eabd625856b643ca](https://github.com/qgis/QGIS/commit/2d15a4cfad6c732cf640fbb0eabd625856b643ca) | Muito arriscado |
| Garantir que as propriedades da camada de malha sigam a mesma aparência de outros tipos de camada | não reportado | [Commit 3c67e1acde24a49bcb0356c2ef5ed6cb8102fdac](https://github.com/qgis/QGIS/commit/3c67e1acde24a49bcb0356c2ef5ed6cb8102fdac) | N/A |
| Acelerar o algoritmo de triangulação de malha evitando um monte de desvios desnecessários de QVector | não reportado | [Commit 46ef391a7acf10515a11c19b69fafa4548046448](https://github.com/qgis/QGIS/commit/46ef391a7acf10515a11c19b69fafa4548046448) | N/A |
| Não permitir que os usuários definam terreno 3D para malha ou MDE sem selecionar uma camada de elevação, em vez disso, mostrar um aviso amigável | não reportado | [Commit 0d9f1da846c70764fa6840309b5460f713b30e1f](https://github.com/qgis/QGIS/commit/0d9f1da846c70764fa6840309b5460f713b30e1f) | N/A |
| Evitar que o diálogo de configuração do mapa 3D abra com o painel selecionado inicialmente dessincronizado | não reportado | [Commit 8b6477208f3c34e228734f7c04d32625965c48ed](https://github.com/qgis/QGIS/commit/8b6477208f3c34e228734f7c04d32625965c48ed) | N/A |
| Corrigir menu não exibido ao clicar no item 'adicionar' no diálogo do gerenciador de estilos e a aba de gradiente de cores estiver ativa | não reportado | [Commit a085ce84b81a46896c9f00ee64eccaea63dad29a](https://github.com/qgis/QGIS/commit/a085ce84b81a46896c9f00ee64eccaea63dad29a) | N/A |
| Corrigir a tentativa de criar um novo gradiente de cores a partir da primeira página no diálogo do gerenciador de estilos que não faz nada | não reportado | [Commit 34fb646f7ab69f20072b4d74ebec0595054089d7](https://github.com/qgis/QGIS/commit/34fb646f7ab69f20072b4d74ebec0595054089d7) | N/A |
| [Processamento] Corrigir camadas geradas armazenadas em GeoPackage que sempre relatam uma contagem de feições igual a 0 | não reportado | [Commit 0675d99b34ee209a09857dfcba47cb5a92f55154](https://github.com/qgis/QGIS/commit/0675d99b34ee209a09857dfcba47cb5a92f55154) | Muito arriscado |
| Corrigir o algoritmo de importação de fotos com geotag que atribui incorretamente elementos de formulário ao salvar os resultados em GPKG | não reportado | [Commit ff336ade18f4d6b307e4ed0e98fee77ee11a157c](https://github.com/qgis/QGIS/commit/ff336ade18f4d6b307e4ed0e98fee77ee11a157c) | [PR #39563](https://github.com/qgis/QGIS/pull/39563) |
| [Processamento] Garantir que driverName seja passado para QgsVectorLayerExporter para que otimizações específicas do GPKG possam ser aplicadas ao salvar saídas em GeoPackage | não reportado | [Commit 501c63feb3887e18da35188062546186d8a767ac](https://github.com/qgis/QGIS/commit/501c63feb3887e18da35188062546186d8a767ac) | Muito arriscado |
| Atualizar strings e interface referentes à configuração de substituição de SRC de camada | [#32101](https://github.com/qgis/QGIS/issues/32101) | [Commit 06cfdd9563b15d8fbb27aee94b83d1b15773df77](https://github.com/qgis/QGIS/commit/06cfdd9563b15d8fbb27aee94b83d1b15773df77) | N/A |
| Usar editor de código SQL adequado no elemento de pré-visualização de filtro nas propriedades da camada vetorial, não mostrar o filtro como desativado | não reportado | [Commit 0f4270cfe600e77f09db7727bd3ba965be7acb0e](https://github.com/qgis/QGIS/commit/0f4270cfe600e77f09db7727bd3ba965be7acb0e) | N/A |
| Corrigir a apresentação de literais booleanos na documentação do dox/PyQGIS | não reportado | [Commit 746ee315bd0a4140f6e84617d547cc89103f79aa](https://github.com/qgis/QGIS/commit/746ee315bd0a4140f6e84617d547cc89103f79aa) | N/A |
| Acelerar a validação de geometria do QGIS | não reportado | [Commit 2a15c3b0a4a631db1b55ac7e46256fdbd89949f9](https://github.com/qgis/QGIS/commit/2a15c3b0a4a631db1b55ac7e46256fdbd89949f9) | Muito arriscado |
| [Processamento] Descartar corretamente valores do campo fid ao executar algoritmos com a flag RegeneratePrimaryKey no modo in-loco | [#37761](https://github.com/qgis/QGIS/issues/37761), [#33816](https://github.com/qgis/QGIS/issues/33816) | [Commit db7b97705967041d4eaca7e7f69cbf49f5692aef](https://github.com/qgis/QGIS/commit/db7b97705967041d4eaca7e7f69cbf49f5692aef) | Muito arriscado |
| [Processamento] Ao relatar que uma feição é inválida, mencionar também o nome da camada | [#26664](https://github.com/qgis/QGIS/issues/26664) | [Commit a53bb3d49b59a3f814d862f30202ff156f74d6bc](https://github.com/qgis/QGIS/commit/a53bb3d49b59a3f814d862f30202ff156f74d6bc) | Muito arriscado |
| Permitir expandir arquivos xls, ods, gpx, pdf no navegador para que as origens das camadas possam ser reparadas para esses tipos de arquivo | não reportado | [Commit 252976b739527e213f5d1c8c98a345911dfeab32](https://github.com/qgis/QGIS/commit/252976b739527e213f5d1c8c98a345911dfeab32) | N/A |
| [Processamento] Corrigir o algoritmo "Dividir com linhas" que pode ficar preso em um loop infinito | não reportado | [Commit 05645b320d8547f50a308843e961e343c383036d](https://github.com/qgis/QGIS/commit/05645b320d8547f50a308843e961e343c383036d) | Muito arriscado |
| Não mostrar avisos e retorno de exclusão de feição em cascata se as feições excluídas unidas vierem de uma camada auxiliar | não reportado | [Commit 8c79b94fcc14e41d4442a018554e889f81b8e080](https://github.com/qgis/QGIS/commit/8c79b94fcc14e41d4442a018554e889f81b8e080) | N/A |
| Corrigir interrupção no painel de desfazer ao limpar o projeto ou fechar o QGIS | [#38157](https://github.com/qgis/QGIS/issues/38157) | [Commit d87d230bb4bcbe091fe35bb047d54f7d9fcaabb8](https://github.com/qgis/QGIS/commit/d87d230bb4bcbe091fe35bb047d54f7d9fcaabb8) | [Commit 5c97ff66dd90d450a1ec60583da9626c14c9c08c](https://github.com/qgis/QGIS/commit/5c97ff66dd90d450a1ec60583da9626c14c9c08c) |
| Corrigir atalhos de cópia/colagem/seleção de tudo que não funcionam quando a árvore de camadas está selecionada | [#38849](https://github.com/qgis/QGIS/issues/38849) | [Commit 02d7afae3f8699e83efacc781d3266700397d8b8](https://github.com/qgis/QGIS/commit/02d7afae3f8699e83efacc781d3266700397d8b8) | N/A |
| Corrigir feições editadas e novas que não mostram mais corretamente sua tonalidade de cor correspondente na visualização em lista de feições | não reportado | [Commit a195b056624c2fabe231be7c0e96c3d63e052e5b](https://github.com/qgis/QGIS/commit/a195b056624c2fabe231be7c0e96c3d63e052e5b) | Muito arriscado/baixa prioridade |
| SEMPRE carregar o complemento de processamento na ferramenta qgis_process | [#37989](https://github.com/qgis/QGIS/issues/37989) | [Commit bc0df6d25e929a575d0821208f7d187737d80709](https://github.com/qgis/QGIS/commit/bc0df6d25e929a575d0821208f7d187737d80709) | N/A |
| Adicionar a opção --json à ferramenta qgis_process | <https://github.com/paleolimbot/qgisprocess/issues/21> | [Commit fc8d916b8dd444b3edaee3c18ec308e74a9bb91e](https://github.com/qgis/QGIS/commit/fc8d916b8dd444b3edaee3c18ec308e74a9bb91e) | N/A |
| Garantir que todos os editores de código no QGIS sigam a mesma aparência e comportamento | não reportado | (muitos) | N/A |
| Ao criar um SRC a partir de WKT e o WKT tiver um nome de SRC embutido, usar isso corretamente para definir a descrição de QgsCoordinateReferenceSystem | não reportado | [Commit 9a35b27630982d63101c57c3e3440dcbf1a7786f](https://github.com/qgis/QGIS/commit/9a35b27630982d63101c57c3e3440dcbf1a7786f) | Possível após testes adicionais do usuário |
| Grande aceleração para scripts que disparam muitas solicitações de feições individuais para uma camada de provedor de memória | não reportado | [Commit 1d2bb41752c51e6c9b84124a1ce1599d3d42b41c](https://github.com/qgis/QGIS/commit/1d2bb41752c51e6c9b84124a1ce1599d3d42b41c) | Muito arriscado |
| [console] Corrigir exceção ao executar scripts | não reportado | [Commit 5c8013df6129a2bc06d25a98ff20dbf27621bff5](https://github.com/qgis/QGIS/commit/5c8013df6129a2bc06d25a98ff20dbf27621bff5) | N/A |
| [layouts] Corrigir redimensionamento de elementos de etiqueta multilinha para ajustar ao tamanho de seu texto | não reportado | [Commit 6829e6351e1dab18f1fa0c0443107eb7617794c7](https://github.com/qgis/QGIS/commit/6829e6351e1dab18f1fa0c0443107eb7617794c7) | Muito arriscado |
| Melhorar a aparência da documentação do PyQGIS para funções que retornam múltiplos valores | não reportado | [Commit 0001ec27a43cbf4c99d1525c3c5f75183e96f5c3](https://github.com/qgis/QGIS/commit/0001ec27a43cbf4c99d1525c3c5f75183e96f5c3) | N/A |
| [processing] Não gerar uma exceção genérica "algo deu errado" ao chamar processing.run(), em vez disso usar uma exceção descritiva adequada | não reportado | [Commit 2207c30a247e5907a12185165b4bd220e255bbdc](https://github.com/qgis/QGIS/commit/2207c30a247e5907a12185165b4bd220e255bbdc) | Muito arriscado |
| [processing] Corrigir execução de "Eliminar seleção" por meio do Python | [#38808](https://github.com/qgis/QGIS/issues/38808) | [Commit ee7bea2305253fd276a69c25bb5d308942dcb190](https://github.com/qgis/QGIS/commit/ee7bea2305253fd276a69c25bb5d308942dcb190) | Muito arriscado |
| [3d] Corrigir interrupção quando a feição de linha não puder ser gerada a partir de buffer | não reportado | [Commit f6eed85729a8cbf913155ae16df7499f688ba0fa](https://github.com/qgis/QGIS/commit/f6eed85729a8cbf913155ae16df7499f688ba0fa) | [Commit d4c963e1c2fdc497dba038896caf2b3f975240ff](https://github.com/qgis/QGIS/commit/d4c963e1c2fdc497dba038896caf2b3f975240ff) |
| Corrigir dimensionamento incorreto de padrões de traço personalizados quando a largura do traço definida por dados estiver definida | [#39201](https://github.com/qgis/QGIS/issues/39201) | [Commit 03fdc0cd7992a7883183704cd68506f32afe9ca3](https://github.com/qgis/QGIS/commit/03fdc0cd7992a7883183704cd68506f32afe9ca3) | Muito arriscado |
| Permitir que as colunas sejam redimensionadas na tabela de transformação de datum | [#39169](https://github.com/qgis/QGIS/issues/39169) | [Commit 1cd5a3358b235f67b6b4d95331ce561e9f8cb715](https://github.com/qgis/QGIS/commit/1cd5a3358b235f67b6b4d95331ce561e9f8cb715) | N/A |
| Corrigir exibição incorreta de configurações para tipos de camada errados no diálogo de rotulagem | [#39168](https://github.com/qgis/QGIS/issues/39168) | [Commit 2e948884c029c9f79639201943ec4bc36dba3573](https://github.com/qgis/QGIS/commit/2e948884c029c9f79639201943ec4bc36dba3573) | N/A |
| [processing] Corrigir relatório de erros do diálogo em lote | [#39197](https://github.com/qgis/QGIS/issues/39197) | [Commit 5243a8594cc39540f2c01201415633801a22ff43](https://github.com/qgis/QGIS/commit/5243a8594cc39540f2c01201415633801a22ff43) | N/A |
| [processing] Corrigir interrupção ao renomear ramificação condicional no modelador | [#39053](https://github.com/qgis/QGIS/issues/39053) | [Commit ddae53b7b789467bf17b21d6f4b884e827fbd3c5](https://github.com/qgis/QGIS/commit/ddae53b7b789467bf17b21d6f4b884e827fbd3c5) | N/A |
| [processing] Corrigir interrupção no designer de modelo quando um algoritmo filho contém parâmetros ocultos | não reportado | [Commit f3c9f9bfbc2fc456c77965be4c1e65cc692bc0d0](https://github.com/qgis/QGIS/commit/f3c9f9bfbc2fc456c77965be4c1e65cc692bc0d0) | N/A |
| Garantir que True/False sejam tratados como palavras-chave Python no editor de códigos Python | não reportado | [Commit 5f661045c078b7938550c2c9d0798664c6f65f5a](https://github.com/qgis/QGIS/commit/5f661045c078b7938550c2c9d0798664c6f65f5a) | N/A |
| Não fechar o QGIS silenciosamente com alterações não salvas nos editores de scripts do console | [#38529](https://github.com/qgis/QGIS/issues/38529) | [Commit 9093bdfd1e46ba65af78c5fc01bcb4df1ed6a0e9](https://github.com/qgis/QGIS/commit/9093bdfd1e46ba65af78c5fc01bcb4df1ed6a0e9) | Muito arriscado |
| Corrigir o fato de que soltar um arquivo .py de algoritmo de script de processamento no QGIS não dispara mais a execução do algoritmo | não reportado | [Commit 64bf347d7e1d664fc674c5ca602ce6c4bedecdf9](https://github.com/qgis/QGIS/commit/64bf347d7e1d664fc674c5ca602ce6c4bedecdf9) | N/A |
| Corrigir o painel acoplável de log de mensagens que causa problemas com outros painéis acoplados na mesma área | [#31955](https://github.com/qgis/QGIS/issues/31955) | [Commit 384f6a1d9257a05eaa58942921c94f1dd4941cd3](https://github.com/qgis/QGIS/commit/384f6a1d9257a05eaa58942921c94f1dd4941cd3) | Muito arriscado |
| Ao restaurar um SRC personalizado do XML, se o SRC NÃO corresponder a nenhum dos SRCs definidos pelo usuário existentes no perfil do QGIS, ainda assim restaurar o nome salvo anteriormente do SRC personalizado | não reportado | [Commit e6d316ace7031821e04ca625e35f7c2c4d57f639](https://github.com/qgis/QGIS/commit/e6d316ace7031821e04ca625e35f7c2c4d57f639) | Possível após testes adicionais do usuário |
| Não se referir a SRCs válidos, mas personalizados, como "SRC desconhecido" e, em vez disso, usar a frase "SRC personalizado" | não reportado | [Commit d3833fd8d6c4b4f0673c4c2337044c224675185f](https://github.com/qgis/QGIS/commit/d3833fd8d6c4b4f0673c4c2337044c224675185f) | Possível após testes adicionais do usuário |
| Melhorar o desempenho do diálogo de processo em lote de processamento com um grande número de arquivos | [#38987](https://github.com/qgis/QGIS/issues/38987) | [Commit 776768eb9f4ee2a8d13909b4ced5c175a0d05b3d](https://github.com/qgis/QGIS/commit/776768eb9f4ee2a8d13909b4ced5c175a0d05b3d) | Muito arriscado |
| Melhorar o comportamento do seletor de SRC e dos elementos de transformação | não reportado | muitos | N/A |
| [layouts] Usar o elemento seletor de SRC padrão para a escolha do SRC da grade do mapa | [#26548](https://github.com/qgis/QGIS/issues/26548) | [Commit 4c7fbc0260ef95f7dd6dd4b6954ee2086ad3da70](https://github.com/qgis/QGIS/commit/4c7fbc0260ef95f7dd6dd4b6954ee2086ad3da70) | Muito arriscado |
| [layouts] Ao selecionar um SRC para um elemento de mapa, não exibir a opção enganosa "sem src" no topo do diálogo | não reportado | [Commit c3a26db4babbef46ae1b7904bb9d1f0ee9e273ad](https://github.com/qgis/QGIS/commit/c3a26db4babbef46ae1b7904bb9d1f0ee9e273ad) | Muito arriscado |
| Corrigir a mensagem "camada não tem SRC" exibida incorretamente no topo de muitas caixas de diálogo de seleção de projeção | não reportado | [Commit c68d05cc40f8f2c828e5204e6e4f5f11e68b4a7c](https://github.com/qgis/QGIS/commit/c68d05cc40f8f2c828e5204e6e4f5f11e68b4a7c) | Muito arriscado |
| Corrigir interrupção ao editar o estilo e abrir um projeto | [#38920](https://github.com/qgis/QGIS/issues/38920) | [Commit 67ec244864ca6f9290e1f35a1a0c60b4888fe686](https://github.com/qgis/QGIS/commit/67ec244864ca6f9290e1f35a1a0c60b4888fe686) | [PR #38748](https://github.com/qgis/QGIS/pull/38748)/commits/ecf96231aefa5628539f0b63ca313ea8b20c9548 |
| Evitar aviso do qt ao arrastar um objeto que não seja de cor sobre os botões de cor | não reportado | [Commit fd771bba68da84b1ce8023898b9662b5dc619693](https://github.com/qgis/QGIS/commit/fd771bba68da84b1ce8023898b9662b5dc619693) | N/A |
| Corrigir desvio nas posições de feição geopdf ao usar SRC geográfico em grandes escalas | [#37755](https://github.com/qgis/QGIS/issues/37755) | [Commit 0b77f187ec5a14651457fd07f306cba2511fb854](https://github.com/qgis/QGIS/commit/0b77f187ec5a14651457fd07f306cba2511fb854) | [PR #38748](https://github.com/qgis/QGIS/pull/38748)/commits/b705d29c73e81fe87e2e301c7028e5e659d80364 |
| Corrigir a duplicação de metadados de restrição após abrir as propriedades da camada | [#38916](https://github.com/qgis/QGIS/issues/38916) | [Commit 6a002573c00a8a8e11443eaca28b57a8ad6de4c0](https://github.com/qgis/QGIS/commit/6a002573c00a8a8e11443eaca28b57a8ad6de4c0) | [PR #38748](https://github.com/qgis/QGIS/pull/38748)/commits/49260b8f1f4b1ddd9a25c7160f32570221f3989e |
| Corrigir a inclusão de informações vetoriais fora da área de interesse na exportação em PDF | [#38878](https://github.com/qgis/QGIS/issues/38878) | [Commit f3f226aa69a19b31dd8a1b83c82319528e061cfe](https://github.com/qgis/QGIS/commit/f3f226aa69a19b31dd8a1b83c82319528e061cfe) | Muito arriscado |
| [layouts] Corrigir a renderização do símbolo da legenda que não respeita a escala do mapa vinculado quando o símbolo usa tamanhos baseados em unidades do mapa | [#38326](https://github.com/qgis/QGIS/issues/38326) | [Commit 426ee2120b33a8613f3e476da3c2eba0a00f65d7](https://github.com/qgis/QGIS/commit/426ee2120b33a8613f3e476da3c2eba0a00f65d7) | N/A |
| Não tentar gravar anéis/geometrias renderizados vazios em saídas GeoPDF | não reportado | [Commit 96753cfd1b9e986841158675bda365e585c48c27](https://github.com/qgis/QGIS/commit/96753cfd1b9e986841158675bda365e585c48c27) | Possível após testes adicionais do usuário |
| Aplicar corretamente a configuração de capitalização sempre que QgsTextRenderer for usado, não apenas na rotulagem | [#38898](https://github.com/qgis/QGIS/issues/38898) | [Commit e1ca83b2c24c51e7ff67a53278ffd2601c0459be](https://github.com/qgis/QGIS/commit/e1ca83b2c24c51e7ff67a53278ffd2601c0459be) | Muito arriscado |
| Corrigir a lista de qgis_process que gera exceção se o provedor de algoritmo de processamento for ativado | [#38862](https://github.com/qgis/QGIS/issues/38862) | [Commit 772181bc16820d7dd5ee8d967355dbdfde5a8efe](https://github.com/qgis/QGIS/commit/772181bc16820d7dd5ee8d967355dbdfde5a8efe) | N/A |
| Aceleração drástica para chamar alguns métodos usados frequentemente do PyQGIS | não reportado | [Commit d4a2dddac5a2fd4fcf901cc3d50f70a6119ca1ca](https://github.com/qgis/QGIS/commit/d4a2dddac5a2fd4fcf901cc3d50f70a6119ca1ca) | Muito arriscado |
| [processing] Corrigir determinados caracteres exibidos como escapados em HTML no log de processamento | [#37934](https://github.com/qgis/QGIS/issues/37934) | [Commit 965595d25bd0a69875ba8a405d3b365bedfe2a12](https://github.com/qgis/QGIS/commit/965595d25bd0a69875ba8a405d3b365bedfe2a12) | N/A |
| Corrigir capitalização incorreta no título do diálogo de novo nome de layout | não reportado | [Commit 92d0ec59a1c26c4ac33d35b9e6c93344845eddca](https://github.com/qgis/QGIS/commit/92d0ec59a1c26c4ac33d35b9e6c93344845eddca) | N/A |
| Adicionar uma nova opção de capitalização para "Título com Inicial Maiúscula", e renomear a confusa opção "Capitalizar Primeira Letra" para Forçar Primeira Letra para Maiúscula | [#16539](https://github.com/qgis/QGIS/issues/16539) | [Commit 484ba6f979cdcaabffe823c72b35b57d1b1c7aad](https://github.com/qgis/QGIS/commit/484ba6f979cdcaabffe823c72b35b57d1b1c7aad) | N/A |
| Adicionar uma categoria de Legenda aos elementos de seleção de estilo e permitir que as configurações de legenda sejam armazenadas e restauradas no QML | [#37683](https://github.com/qgis/QGIS/issues/37683) | [Commit f018252023275f95c167d7f308d05c8819d6db0b](https://github.com/qgis/QGIS/commit/f018252023275f95c167d7f308d05c8819d6db0b) | Muito arriscado |
| Corrigir [Estilo] Exportar --> Salvar como arquivo de estilo de camada QGIS deve permitir selecionar categorias de estilo (e formato de saída) | [#29145](https://github.com/qgis/QGIS/issues/29145) | [Commit 1ad2e78735e57cef218a7470d7eec645c2f45263](https://github.com/qgis/QGIS/commit/1ad2e78735e57cef218a7470d7eec645c2f45263) | Muito arriscado |
| [browser] Salvar corretamente o estado do nó expandido ao fechar o QGIS | não reportado | [Commit 2eff061bf3cdcb3f36956e43098adfcb0359b5eb](https://github.com/qgis/QGIS/commit/2eff061bf3cdcb3f36956e43098adfcb0359b5eb) | Muito arriscado |
| [browser] Gpkg e outros tipos de contêiner podem ser arrastados para o mapa para permitir que camadas sejam adicionadas a partir deles | não reportado | [Commit 0234d4e9e10f3fbb5732f66e00eebd038f502ab0](https://github.com/qgis/QGIS/commit/0234d4e9e10f3fbb5732f66e00eebd038f502ab0) | Muito arriscado |
| Não solicitar SRC para camadas de anotação | [#38739](https://github.com/qgis/QGIS/issues/38739) | [Commit 15975c1d5191933311d81a494d87806f4e73ce57](https://github.com/qgis/QGIS/commit/15975c1d5191933311d81a494d87806f4e73ce57) | N/A |
| Corrigir a leitura de arquivo de mapa de cores salvo quando a etiqueta de um item contém um caractere de vírgula | [#24112](https://github.com/qgis/QGIS/issues/24112) | [Commit 252149375c750d6a8f1ee281c1cc9d03de272170](https://github.com/qgis/QGIS/commit/252149375c750d6a8f1ee281c1cc9d03de272170) | Muito arriscado |
| Corrigir o fato de as configurações de diagramas não serem restauradas corretamente ao carregar um arquivo QML | [#35343](https://github.com/qgis/QGIS/issues/35343) | [Commit 4668927ce432b198b3c572535ff234343c5042f5](https://github.com/qgis/QGIS/commit/4668927ce432b198b3c572535ff234343c5042f5) | Muito arriscado |
| Corrigir a impossibilidade de colar cores de strings de texto | não reportado | [PR #39561](https://github.com/qgis/QGIS/pull/39561) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
