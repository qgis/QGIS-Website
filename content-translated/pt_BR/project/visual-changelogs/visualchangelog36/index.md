---
HasBanner: false
draft: false
releaseDate: '2019-02-22'
section: projeto
sidebar: true
title: Registro de alterações para QGIS 3.6
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para QGIS 3.6{#changelog36 }
![image1](images/projects/f335c2ee37b714ad6eec143246d947f09a5ff2f1.png)

Data de lançamento: 22-02-2019

O melhor lançamento QGIS de todos os tempos! QGIS 3.6 traz uma massiva lista de novas mudanças - os destaque que tentaremos cobrir aqui. Como sempre, podemos lembrá-lo de que o QGIS é um projeto de código aberto e se vocês é capaz de, consider apoiar ou trabalhar através de doações, patrocínio ou contribuições para a documentação de código, website e assim por diante.

Agradecimentos

Gostaríamos de agradecer aos desenvolvedores, documentadores, testadores e todo o pessoal que voluntariou seu tempo e esforço (ou financiou pessoas para fazê-lo). Nós da comunidade QGIS esperamos que você aprecie esse lançamento. Se você deseja doar tempo, dinheiro ou se envolver em tornar o QGIS mais impressionante, por favor, vá até qgis.org e dê uma mãozinha!

QGIS é suportado por doadores e participadores. Uma lista atual de doadores que tem feito largas contribuições financeiras e pequenas para o projeto pode ser visto em outra lista de doadores. Se você gostaria de começar um projeto oficial de patrocinador, por favor visite nossa página de patrocínio para mais detalhes. Patrocinando QGIS nos ajuda a financiar nossas seis reuniões mensais de desenvolvedores, mantém a infraestrutura do projeto e financiar esforços de correção de bug. Uma lista completa atual de patrocinadores é fornecido abaixo - nosso grande obrigado para todos os nossos patrocinadores!

{{<fund type="active" >}}

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - de fato queremos encorajar pessoas de todo o lado para usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Ferramentas de mapa
### Feição: Decoração de rótulo do título
Um novo decorador foi adicionado para permitir ao usuários adicionar rapidamente um título em suas telas. As feições decorador possui uma barra de fundo com custonização de cor e opacidade.

![image2](images/entries/400e617d8059eddcd1228f3ce6861d6087f65794.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
### Feição: Topo/botão posicionamento centralizado para decoração de itens
Os direitos autorais da tela do mapa e as decorações de título recém-adicionadas agora podem ser centralizadas na parte superior ou inferior da visualização do mapa.

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
### Feição: Vértice de ferramentas de correções e melhorias
Nota: Todos os itens mencionados a baixo foram portados para o LTR, então ele também aparecem no QGIS 3.4.5.
### Selecionar (\"bloquear\") feição antes de editar
No QGIS 2.18, você sempre precisava selecionar uma feição primeiro antes de editá-la. No QGIS 3, não havia tal coisa — a edição podia ser feita em qualquer feição a qualquer momento. Agora estamos disponibilizando novamente a seleção de feição (\"bloqueio\") — usando o **botão direito do mouse**.

Na versão QGIS 3 anterior, clicar com o botão direito do mouse em uma feição exibia um pequeno menu pop-up que oferece exibição do editor de vértices. **Agora, clique direto na feição mostrando imediatamente o editor de vértice e desabilitando a edição de qualquer outras feições.**

Quando uma feição estiver \"bloqueada\", ela poderá ser desbloqueada novamente clicando nela ou clicando em uma área vazia — isso nos trará de volta ao modo padrão onde múltiplas feições podem ser editadas.

**Quando há múltiplas feições onde o mouse está posicionado, repetidos cliques com o botão direito vão passar por cada uma delas** - a cada clique com o botão direito, você vai se fixar uma feição diferente. Finalmente, quando todas as feições tiverem sido mostradas, nenhuma feição será fixada e cliques adicionais vão recomeçar este ciclo.

O bloqueio é possível ao clicar no vértice, borda ou interior de uma feição (para polígonos).
### Adicionar novo vértice sem movê-lo
Agora é possível usar **Shift + duplo clique para adicionar um novo vértice sem posicioná-lo em um novo local**. Às vezes, isso é útil quando os usuários desejam adicionar vértices extras nos segmentos existentes.
### O modo \"Camada atual\" agora é o padrão
Dos dois modos da ferramenta de vértice, \"todas as camadas\" costumava ser o padrão. Mas, pelo feedback dos usuário, isso parecia ser um caso menos comum e os usuários preferem ter \"camada atual\" como padrão.

Este recurso foi financiado pelo [grupo de usuários do QGIS da Alemanha](http://qgis.de/)

Esta funcionalidade foi desenvolvida por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Aparar/Estender
Ao contrário de vários softwares, a ferramenta permite modificar (multi)linhas E (multi)polígonos. Além disso, não é necessariamente o final das linhas que é afetado; qualquer segmento de uma geometria pode ser modificado. O outro lado é que isso pode levar a geometrias inválidas, sendo de responsabilidade do usuário.

A ferramenta pede para você selecionar um limite (um segmento) no qual outro segmento será estendido ou aparado. Ao contrário da ferramenta de nós, uma verificação é realizada para modificar apenas a camada que está sendo editada.

Quando ambos os segmentos estão em 3D, a ferramenta realiza uma interpolação no segmento limite para retornar o Z.

No caso de um corte, você deve selecionar a parte que será reduzida clicando nela.

Este recurso foi financiado por [Mairie de Megève](https://www.megeve.fr/)

Este recurso foi desenvolvido por [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
### Recurso: Retângulo a partir de 3 pontos (projetado)
Já existe um método para fazer um retângulo por 3 pontos, onde o retângulo assume um comprimento entre o primeiro e o segundo ponto, e o segundo comprimento é igual à distância entre o 3º e o 2º ponto.

Este novo método permite criar um retângulo por 3 pontos, onde o segundo comprimento é a distância entre o ponto e o ponto projetado perpendicularmente no segmento (ou na sua extensão).

Este recurso foi desenvolvido por [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
### Recurso: Ferramenta de identificação para camadas de malha
A ferramenta de identificação agora funciona na camada de malha. Ela exibe o valor dos componentes escalares e vetoriais da malha no momento atual.

![image3](images/entries/62a172172d717af1b5399af4006db1ee0e82c7f5.png.400x300_q85_crop.webp)

Este recurso foi financiado por Lutra Consulting

Este recurso foi desenvolvido por [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
## Expressões
### Recurso: Novas funções de expressão
- `force_rhr`: força os polígonos a seguirem a regra da mão direita, na qual a área delimitada por um polígono fica à direita da fronteira. Em particular, o anel externo é orientado no sentido horário e os anéis internos no sentido anti-horário.
- `decode_uri`: aceita um parâmetro de camada e um parâmetro opcional de parte da uri. Ele retornará detalhes sobre a fonte de dados da camada. Os detalhes disponíveis dependem do provedor de dados. Se chamado apenas com um parâmetro de camada, um mapa será retornado com todas as informações disponíveis. Se a parte também for especificada, apenas o valor da parte solicitada será extraído do mapa.
- `path` foi adicionado como uma opção para a função de expressão `layer_property`
- `array_sort`: ordena uma matriz de elementos
- `nullif`
- busca e incremento do sqlite
- `make_rectangle_3points`: Cria um retângulo a partir de 3 pontos. Existem duas opções para criar o retângulo por distância ou por projeção. Opção de distância: A segunda distância é igual à distância entre o 2º e o 3º ponto. Opção projetada: A segunda distância é igual à distância da projeção perpendicular do 3º ponto no segmento ou em sua extensão.
- `make_square`: Cria um quadrado a partir de uma diagonal.
- a partir de_json
- to_json

### Recurso: Colchetes para acessar facilmente elementos de matriz de mapas
Permite expressões como:
- array(1,2,3)\[0\] -\> 1
- array(1,2,3)\[2\] -\> 3
- array(1,2,3)\[-1\] -\> 3 (estilo Python, índices negativos contam a partir do final da matriz)
- array(1,2,3)\[-3\] -\> 1
- map(\'a\',1,\'b\',2)\[\'a\'\] -\> 1
- map(\'a\',1,\'b\',2)\[\'b\'\] -\> 2

Este recurso foi desenvolvido por Nyall Dawson, Mathieu Pellerin
### Recurso: Novas variáveis de expressão de mapa
- \@map_crs_description: nome do Sistema de Referência de Coordenadas do mapa.
- \@map_crs_acronym: acrônimo do Sistema de Referência de Coordenadas do mapa.
- \@map_ellipsoid_acr: acrônimo do elipsoide do Sistema de Referência de Coordenadas do mapa.
- \@map_crs_proj4: definição Proj4 do Sistema de Referência de Coordenadas.
- \@map_crs_wkt: definição WKT do Sistema de Referência de Coordenadas.

Este recurso foi desenvolvido por Alexis Roy-Lizotte
### Feição: Nova função try() para capturar erros
A nova função try() tenta uma expressão e retorna seu valor se estiver livre de erros. Se a expressão retornar um erro, um valor alternativo será retornado quando fornecido, caso contrário, a função retornará nulo.

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
## Interfaçe de usuário
### Recurso: Um novo tema em tons de cinza: \"Blend of Gray\"
Um novo tema de interface foi adicionado ao QGIS chamado \"Blend of Gray\". Além disso, centenas de correções, ajustes e refinamentos foram aplicados ao tema pré-existente \"Night Mapping\".

![image4](images/entries/32e743ea5bf84c96b86ea31160b1677b6362eacf.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
### Recurso: Seleções multilinha e edição em editores de código/expressão
Manter a tecla Ctrl pressionada durante a seleção nas expressões do QGIS e nos editores de scripts Python permite selecionar um bloco de texto multilinha, que pode ser editado de uma só vez.

Este recurso foi desenvolvido por [Nyall Dawson ()](https://north-road.com)
## Simbologia
### Recurso: Melhor tratamento de bibliotecas de estilos .XML
O painel de navegação agora exibe bibliotecas xml de estilo do QGIS, e esses arquivos também podem ser arrastados e soltos em uma janela do QGIS. Isso abre um diálogo permitindo que os usuários explorem a biblioteca de estilos e importem estilos da biblioteca para sua instalação do QGIS.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Opcionalmente forçar a regra da mão direita durante a renderização de símbolos de polígono
Esta nova opção, disponível no botão \"Avançado\" para símbolos de preenchimento, permite forçar os polígonos renderizados a seguirem a \"regra da mão direita\" padrão para orientação de anéis (onde o anel externo é horário e todos os anéis internos são anti-horários).

A correção de orientação é aplicada apenas durante a renderização, e a geometria da feição original permanece inalterada.

Isso permite a criação de símbolos de preenchimento com aparência consistente, independentemente do conjunto de dados que está sendo renderizado e da orientação do anel das feições individuais.

Este recurso foi financiado por QGIS User Group Germany

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Opção para linhas simples e linhas de marcadores renderizarem apenas o anel externo ou anéis internos
Esta nova opção é exibida sempre que um símbolo de linha simples ou de linha de marcador é usado como parte de um símbolo de preenchimento para renderizar polígonos. O comportamento padrão é renderizar os anéis internos e externos, mas esta nova configuração permite aos usuários definir a camada de símbolo para renderizar apenas para o anel externo OU apenas para os anéis internos. Isso permite uma simbologia que não era diretamente possível antes, como uma linha de marcador com marcadores para anéis internos voltados para o interior do polígono.

Este recurso foi financiado por QGIS User Group Germany

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: marcador de imagem raster
Um novo tipo de simbologia de marcador de imagem raster foi adicionado ao QGIS, permitindo que os usuários usem um arquivo de imagem raster, ou seja, bitmap, para exibir como marcador. A simbologia de marcador de imagem raster permite a personalização da largura, altura, proporção da imagem, rotação e opacidade.

Usando fonte de imagem com dados definidos, esta nova simbologia é um ótimo método para exibir imagens georreferenciadas em uma tela do mapa.

![image5](images/entries/511ac83d3b841be6ae81db5f5d0f319e07e9656e.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
### Recurso: Preenchimento raster pode ter imagens definidas como URLs remotas ou imagens incorporadas
Assim como o marcador SVG e de imagem raster, o preenchimento raster agora pode ser definido para usar URLs HTTP(s) ou ter arquivos diretamente incorporados no próprio símbolo.

Esse recurso foi desenvolvido por Mathieu Pellerin
### Recurso: Usar valores de representação para renderizadores classificados
Quando um campo é configurado com uma relação de valor, mapa de valores ou outro "valor representável" e o campo é usado como fonte para um renderizador de classificação, os valores representados serão usados para rotular as categorias.

Esse recurso foi desenvolvido por Matthias Kuhn
### Recurso: Opção para mesclar categorias em renderizador categorizado
Esta alteração permite aos usuários selecionar múltiplas categorias existentes e agrupá-las em uma única categoria, o que se aplica a qualquer um dos valores da seleção.

Isso permite uma estilização mais simples de camadas com um grande número de categorias, onde pode ser possível agrupar várias categorias distintas em um conjunto menor e mais gerenciável de categorias que se aplicam a múltiplos valores.

A opção está disponível no menu de contexto do botão direito na visualização em lista de categorias, sempre que múltiplas categorias forem selecionadas.

![image6](images/entries/159eb5270ab436adbbddba1c92799d8621a0b8e5.png.400x300_q85_crop.webp)

Este recurso foi financiado por [SMEC/SJ](http://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Mostrar cores do projeto em botões definidos por dados vinculados a cores
Isso adiciona uma nova seção \"Cores do projeto\" em botões definidos por dados que estão vinculados a um valor de cor. O menu de cor contém todas as cores definidas como parte do Esquema de Cores do Projeto atual (o que é definido através das propriedades do projeto).

Quando uma cor do projeto é selecionada a partir do botão, a propriedade passa a ser vinculada a essa cor. Ela acompanhará automaticamente quaisquer alterações futuras feitas na cor por meio das propriedades do projeto.

Isso permite aos usuários definir cores comuns para um projeto uma única vez, e então \"vincular\" cores de símbolos, etiquetas, leiautes, etc., a essas cores predefinidas. O vínculo é dinâmico, então você o altera uma vez, e a alteração é refletida EM TODO LUGAR. É muito melhor do que atualizar uma cor 100 vezes quando o seu uso foi espalhado por toda parte entre os símbolos, etiquetas, etc., de um projeto...

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Melhorias no diálogo do gerenciador de estilos
O diálogo do Gerenciador de Estilos recebeu várias melhorias:
- Um novo modo \"visualização em lista\" foi adicionado
- Uma aba \"todos\" foi adicionada, a qual mostra todos os símbolos correspondentes (independentemente do tipo de símbolo)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Exportação SLD para estilos raster
O QGIS agora é capaz de exportar estilização raster para sld, por exemplo, para ser usada no Geoserver. Veja: <https://docs.geoserver.org/latest/en/user/styling/qgis/index.html#exporting-raster-symbology>

![image7](images/entries/7ab383dfaa0a0dbc9651168a56f44e2275b8c2df.png.400x300_q85_crop.webp)

Este recurso foi financiado por OSGeo UK, GeoServer PSC, Brad Hards

Este recurso foi desenvolvido por [Luigi Pirelli e GeoSolutions](https://www.geo-solutions.it/)
## Digitalização
### Feição: Aprimoramentos do Georreferenciador
- adicionar dX, dY e resíduo em pontos PCT
- adicionar opção para salvar automaticamente os pontos PCT no caminho raster modificado

![image8](images/entries/2d6278e2e65be30ceb12ff30f26d34dae6196e42.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Faneva Andriamiadantsoa](https://github.com/Fanevanjanahary)
### Recurso: Nova opção para evitar a minimização do georreferenciador ao adicionar pontos
Os usuários agora podem optar por evitar a minimização automática da janela do georreferenciador que ocorre ao adicionar novos pontos de controle a partir da tela do mapa. Esse comportamento pode ser incômodo em configurações com múltiplos monitores, onde pode ser desejável manter ambas as janelas visíveis ao adicionar pontos.

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Gestão de dados
### Recurso: Opção de comentário no DB Manager
Este recurso foi desenvolvido por [Corentin Falcone (SIRS)](https://www.sirs-fr.com/sirs/fr/)
## Formulários e Widgets
### Recurso: Novo elemento de formulário para campos binários (blob)
Este elemento está disponível apenas para campos binários (e é o elemento padrão usado para campos binários). Ele oferece uma etiqueta indicando se o campo blob está vazio ou não, e caso não esteja vazio, exibe o tamanho do conteúdo (em bytes/kb/etc).

Um botão de menu suspenso permite aos usuários salvar o conteúdo binário atual do campo em um arquivo baseado em disco, limpar o conteúdo de um campo blob, ou incorporar conteúdo binário escolhendo um arquivo do seu sistema.

Este recurso foi financiado por [SMEC/SJ](http://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Compositor de mapas
### Recurso: Melhorias na moldura da grade
Os usuários agora podem definir uma margem para as molduras da grade em itens de mapa de leiaute. Além disso, foram adicionados os novos estilos de moldura \"Zebra (Náutico)\" e \"Borda de linha (Náutico)\", que exibem blocos em estilo náutico nos cantos da grade quando uma margem é definida para a grade.

Este recurso foi desenvolvido por konst
### Recurso: Tratamento aprimorado de exportação de texto e etiquetas
Ao exportar um leiaute de impressão para os formatos PDF ou SVG, os usuários agora têm a opção de escolher como o texto e as etiquetas dentro desse leiaute devem ser exportados. As opções disponíveis são converter todo o texto em contornos/curvas (o padrão anterior), ou deixar o texto e as etiquetas como objetos de texto.

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Melhorias na rotulagem do mapa
Várias melhorias foram feitas em relação a como as etiquetas são renderizadas dentro de itens de mapa de leiaute.
- Uma nova configuração permite o controle por mapa de quão perto as etiquetas podem ser colocadas das bordas do item de mapa. Os tamanhos podem ser definidos usando mm/polegadas/pixels/etc, e margens de etiquetas definidas por dados são permitidas.
- Uma nova configuração permite o controle por mapa de se etiquetas parciais ficam visíveis no mapa. O padrão é desativado (ao contrário da configuração da tela, cujo padrão é ativado para um novo projeto), pois os leiautes devem sempre ter como padrão as configurações que produzem saídas cartográficas da mais alta qualidade.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: reformulação dos atalhos de extensão/escala de itens de mapa
Os botões para definir os itens de mapa do leiaute para corresponderem à vista do mapa atual (e vice-versa) foram movidos para cima, para uma nova barra de ferramentas nas janelas de propriedades do item de mapa.

Novas ações também foram adicionadas para definir a escala do item de mapa para corresponder à escala principal da tela, e para definir a escala principal da tela para corresponder à escala do mapa de leiaute selecionado. Elas espelham as configurações existentes para definir a extensão a partir da tela e enviar a extensão PARA a tela.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Itens de leiaute podem \"bloquear\" etiquetas de mapa
Este recurso permite que outros itens de leiaute (como barras de escala, setas para o norte, mapas de inserção, etc.) sejam marcados como \"bloqueadores\" para as etiquetas de mapa em um item de mapa. Isso evita que quaisquer etiquetas de mapa sejam colocadas sob esses itens, fazendo com que o motor de rotulagem tente um posicionamento alternativo para essas etiquetas (ou as descarte completamente).

Isso permite mapas mais agradáveis cartograficamente -- colocar etiquetas sob outros itens pode dificultar a leitura, mas sem esta nova configuração não é trivial fazer com que o QGIS evite colocar as etiquetas nessas áreas obscurecidas.

Os itens de bloqueio são definidos através das propriedades de um item de mapa, no painel de configurações de etiquetas. A configuração é por item de mapa, permitindo que você faça com que uma barra de escala bloqueie as etiquetas para um mapa no seu leiaute e não para outros (caso você deseje!)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Avisos em exportações
Ao exportar leiautes de impressão, o QGIS agora verifica automaticamente o leiaute em busca de erros comuns e avisa os usuários quando eles são encontrados:
- Barras de escala não vinculadas a um item de mapa
- Itens de imagem com caminhos corrompidos ou ausentes, ou vinculados a arquivos de imagem ilegíveis
- Visões gerais de mapa não mais vinculadas a um item de mapa válido

Este recurso foi financiado por [SMEC/SJ](http://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Controle sobre a posição de empilhamento de extensões de visão geral do mapa
O QGIS permite que as extensões de visão geral sejam desenhadas abaixo das etiquetas do mapa (o novo padrão), mas na versão 3.6 foram adicionadas opções para desenhá-las abaixo de todas as camadas do mapa, ou acima/abaixo de uma camada específica do mapa. Isso permite aos usuários controlar exatamente onde na pilha de camadas do item de mapa a visão geral será posicionada, p.ex., permitindo desenhar uma extensão de visão geral abaixo de algumas camadas de feição como rodovias, enquanto a desenha acima de outras camadas de plano de fundo.

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Novas variáveis de expressão para itens de legenda
Novas variáveis de expressão foram adicionadas para uso em expressões definidas por dados em itens de legenda de leiaute, incluindo:
- \@legend_title
- \@legend_column_count
- \@legend_split_layers
- \@legend_wrap_string
- \@legend_filter_by_map
- \@legend_filter_out_atlas

Se a legenda estiver vinculada a um mapa, as expressões usadas nessa legenda também terão acesso às variáveis vinculadas, incluindo \@map_scale, \@map_extent, etc.

Além disso, os símbolos renderizados como parte de uma legenda agora usam todo o contexto de expressão disponível para a legenda. Isso significa que os símbolos terão acesso a variáveis como a feição atual do atlas.

Este recurso foi desenvolvido por Alexis Roy-Lizotte
### Recurso: Expressões dentro do texto de itens de legenda
Esse recurso permite incorporar expressões diretamente dentro do texto de itens de legenda (p.ex., texto de grupo, subgrupo e item). As expressões são avaliadas no momento da renderização, com pleno conhecimento do contexto de expressão da legenda (podendo assim utilizar variáveis do leiaute/item de leiaute/etc).

Ainda não há uma interface de usuário para isso (o que virá no 3.8), mas as expressões são inseridas usando o formato padrão \[% 1 + 2 %\] .

P.ex., um texto de item de legenda de

    My layer (rendered at 1:[% @map_scale %])
    
será exibido na saída como

    My layer (rendered at 1:1000)
    
Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Ferramenta de anáilise
### Recurso: Aceleração de hardware para a calculadora raster
Agora a aceleração OpenCL está disponível como padrão para operações da calculadora raster.

Este recurso foi financiado por Alessandro Pasotti - ItOpen

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it)
### Recurso: Calculadora de malha
Semelhante à calculadora raster, a calculadora de malha opera em camadas de malha. Além das funções gerais, a calculadora de malha também fornece funções de agregação temporal. Por exemplo, se você tiver um NetCDF com temperatura diária ao longo de um mês, poderá calcular a temperatura média de todo o mês para cada célula. A saída pode ser filtrada por intervalo de tempo ou extensão espacial.

Este recurso foi financiado por Lutra Consulting

Este recurso foi desenvolvido por [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
## Processamento
### Recurso: Novo algoritmo \"Remover duplicatas por atributo\"
Permite a remoção de feições duplicadas, identificadas utilizando os valores em um (ou mais) campos de valores das feições de entrada. Opcionalmente, quaisquer feições descartadas (duplicadas) podem ser salvas em um coletor separado.

![image9](images/entries/ae0544826b7d16479b2e48ba97f1f530c80bbd42.png.400x300_q85_crop.webp)

Este recurso foi financiado por [SMEC/SJ](http://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmo Explodir HStore
Este algoritmo cria uma cópia de uma camada de entrada e adiciona um novo campo para cada chave única encontrada em um campo do tipo HStore. Por exemplo, um campo HStore está frequentemente presente em um conjunto de dados OSM (\"other_tags\").

![image10](images/entries/304c29f7cc6d26aa823001b67a46744deec3c2dd.png.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Etienne Trimaille](https://github.com/Gustry)
### Recurso: Forçar regra da mão direita
Este novo algoritmo força geometrias de polígono a respeitarem a Regra da Mão Direita, na qual a área delimitada por um polígono fica à direita da fronteira. Em particular, o anel externo é orientado no sentido horário e os anéis internos no sentido anti-horário.

![image11](images/entries/16db7b4b5931c9d96eba053701641defc6f52290.png.400x300_q85_crop.webp)

Este recurso foi financiado por QGIS User Group Germany

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmo Extrair Campo Binário
Este novo algoritmo permite aos usuários extrair campos binários para arquivos.

![image12](images/entries/6715290eac02e216394b3f24045da0b982069c7d.png.400x300_q85_crop.webp)

Este recurso foi financiado por [SMEC/SJ](http://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmo Dividir Linhas por Comprimento Máximo
Este algoritmo recebe uma camada de linha (ou curva) (multi)linear e divide cada feição em múltiplas partes de modo que nenhuma parte seja maior do que o comprimento máximo especificado.

Suporta também a propriedade de comprimento máximo definido por dados e operação de edição in-loco.

![image13](images/entries/13c8c2fedfa76ff8decbc4d7e6d683d01bab1126.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por Nyall Dawson, Nathan Woodrow
### Recurso: Novo tipo de parâmetro para configuração de autenticação
Um novo tipo de parâmetro para algoritmos de processamento, QgsProcessingParameterAuthConfig, foi adicionado, permitindo a seleção a partir de configurações de autenticação disponíveis (e a criação de novas).

Ele permite a criação de algoritmos de processamento que podem tirar pleno proveito do tratamento maduro de autenticação do QGIS, evitando a necessidade de usar parâmetros de texto inseguros para os usuários inserirem credenciais de login sensíveis.

Os parâmetros QgsProcessingParameterAuthConfig são avaliados usando QgsProcessingAlgorithm.parameterAsString(), que retorna o ID da configuração de autenticação selecionada.

Este recurso foi financiado por [SMEC/SJ](http://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: opções de reamostragem e formato no algoritmo gdaladdo
Este recurso foi desenvolvido por Alex Bruy
### Recurso: Algoritmo de estatísticas zonais raster
Este algoritmo calcula estatísticas para os valores de uma camada raster, categorizados por zonas definidas em outra camada raster.

![image14](images/entries/014272dcac2a228f8d8cc7a1587ac9b07865bc1f.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmos Extrair valores Z e Extrair valores M
Estes algoritmos permitem aos usuários converter valores z ou m presentes em geometrias de feição em atributos na camada.

Por padrão, o valor z/m do primeiro vértice da feição é extraído, mas opcionalmente estatísticas podem ser calculadas sobre TODOS os valores z/m da geometria (p.ex., calculando média/mínimo/máximo/soma/etc de valores z).

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmo de divisão de linha geodésica no antimeridiano
Este algoritmo divide uma linha em múltiplos segmentos geodésicos sempre que a linha cruza o antimeridiano (±180 graus de longitude). A divisão no antimeridiano ajuda na exibição visual das linhas em algumas projeções. A geometria retornada será sempre uma geometria de multi-partes.

Sempre que segmentos de linha na geometria de entrada cruzarem o antimeridiano, eles serão divididos em dois segmentos, com a latitude do ponto de interrupção sendo determinada usando uma linha geodésica que conecta os pontos de cada lado desse segmento. A configuração atual do elipsoide do projeto será usada ao calcular este ponto de interrupção.

Se a geometria de entrada contiver valores M ou Z, estes serão interpolados linearmente para os novos vértices criados no antimeridiano.

Também suporta o modo de edição in-loco.

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Modo geodésico para o algoritmo \"Unir por linhas (linhas centrais)\"
Isso permite a criação opcional de linhas geodésicas, que representam a menor distância entre os pontos com base no elipsoide.

Quando o modo geodésico é usado, é possível dividir as linhas criadas no antimeridiano (±180 graus de longitude), o que pode melhorar a renderização das linhas. Além disso, a distância entre os vértices pode ser especificada. Uma distância menor resulta em uma linha mais densa e precisa.

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmo Volume da Superfície Raster
O volume da superfície raster do SAGA foi portado para um algoritmo nativo do QGIS. A versão do SAGA deste algoritmo tem uso limitado no QGIS porque o volume calculado é embutido apenas na saída do terminal do SAGA. Isso impede que ele seja salvo em um arquivo ou reutilizado em um modelo como entrada para uma etapa posterior do modelo. Consequentemente, o algoritmo foi portado para um algoritmo C++ nativo do QGIS. O algoritmo duplica o algoritmo do SAGA 1:1, mas gera o volume (e a área) para um relatório em HTML ou uma tabela vetorial. Além disso, as saídas são exportadas como saídas numéricas do algoritmo, permitindo que sejam reutilizadas em modelos.

![image15](images/entries/e0a8089ec0653cf5628636354ec80ef317e68565.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Ressurreição da funcionalidade de modelo para script Python
A capacidade da versão 2.x de converter diretamente um modelo de Processamento em um script Python equivalente foi ressuscitada e atualizada para a API de Processamento da versão 3.x.

![image16](images/entries/42b342e04b54d5e106ba1051b210d83af8712dd8.png.400x300_q85_crop.webp)

Este recurso foi financiado por [Solspec](http://solspec.io)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Opções de aplicativo e projeto
### Recurso: Excluir configurações da aba Avançado em opções
Esta alteração adiciona um novo menu de clique com o botão direito às configurações exibidas na aba \"Avançado\" no diálogo de configurações, o qual permite aos usuários remover essa configuração (ou grupo de configurações).

![image17](images/entries/6b012542ef9ca282ba6f9087758f85d818dd5ec9.png.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Navegador
### Recurso: Adicionar opções de \"exportar para arquivo\" para camadas raster e vetoriais dentro do navegador
Permite a exportação direta desses arquivos (p.ex., para um formato diferente, SRC, etc.) sem a necessidade de carregá-los primeiro em um projeto.

![image18](images/entries/d939594c84d7aa186fe5f18f46ed7ad0c89d8c67.png.400x300_q85_crop.webp)

Este recurso foi financiado por [Nyall Dawson (North Road)](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Propriedades nativas de arquivo/pasta
Agora você pode clicar com o botão direito em um arquivo ou pasta dentro do navegador, e selecionar \"Propriedades do Arquivo\" ou \"Propriedades do Diretório\" para abrir o diálogo de propriedades nativas de arquivo/pasta para essa entrada. Isso permite acesso rápido às propriedades de arquivo ou pasta do sistema operacional, como permissões de arquivo e opções de compartilhamento.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Pré-visualizar camadas e atributos
O QGIS 3.6 traz de volta a funcionalidade do antigo aplicativo \"navegador\" autônomo do 2.18 para pré-visualizar camadas e seus atributos. Esta funcionalidade foi movida para o painel de navegação embutido, e está disponível clicando com o botão direito em uma camada e selecionando \"propriedades\" (ou clicando no botão \"ativar elemento de propriedades\" na barra de ferramentas do navegador).

![image19](images/entries/5058aa9a701e417271b0cbf0869669177a7f0fe4.png.400x300_q85_crop.webp)

Este recurso foi financiado por [SMEC/SJ](http://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Explorar arquivos de projeto QGS/QGZ no navegador
Versões anteriores do QGIS mostravam arquivos de projeto QGS/QGZ no navegador, permitindo que fossem abertos como o novo projeto ativo. No QGIS 3.6, essa funcionalidade foi estendida, e os arquivos de projeto agora podem ser explorados diretamente DENTRO do navegador. Os projetos agora são itens expansíveis, e expandi-los mostra a estrutura completa do projeto de grupos e camadas. Qualquer camada pode então ser arrastada e solta para o projeto atual.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Criar diretamente GeoPackage e Shapefiles
Clicar com o botão direito em um diretório no painel de navegação agora mostra um menu \"Novo\", contendo itens para criar um novo GeoPackage, Shapefile ou subdiretório sob o diretório selecionado.

![image20](images/entries/2bc8475b95a8413285b3c88a9a070f02f43cf5b9.png.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Abrir terminal no caminho
Uma nova entrada de menu de contexto foi adicionada para itens de diretório no painel de navegação para abrir uma nova janela de terminal nesse diretório.

No Windows, este novo terminal herda o ambiente do QGIS, de modo que os comandos do GDAL e os scripts Python que usam comandos PyQGIS funcionam sem que nenhuma configuração adicional de ambiente seja necessária.

Hackers de terminal, regozijem-se!

![image21](images/entries/623ef55ae3918f72faa7ec796bbac01bf5063464.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Geral
### Recurso: Tratamento aprimorado de \"camada ausente\" ao carregar o projeto
![image22](images/entries/8e3fbce280478d8e88cab7e24b489b783c83fc13.png.400x300_q85_crop.webp)

Este recurso foi financiado por [A.R.P.A. Piemonte](http://www.arpa.piemonte.it/)

Este recurso foi desenvolvido por [Alessandro Pasotti](http://www.itopen.it)
### Recurso: Configuração opcional para desativar verificações de versão
Uma nova configuração, \"allowVersionCheck\", foi adicionada ao arquivo ini de configuração do QGIS. Se definida como true (o padrão), os usuários podem controlar se a verificação de versão está habilitada ou desabilitada por meio do Diálogo de configurações do QGIS. Quando essa configuração é definida como false, nenhuma verificação de versão será realizada E os usuários NÃO terão a opção de habilitar essa verificação no diálogo de configurações.

Esta configuração destina-se ao uso em instalações corporativas onde o gerenciamento da versão do QGIS é tratado centralmente.

Este recurso foi financiado por [SMEC/SJ](http://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Adicionar uma ação de alternância aos itens de legenda da camada vetorial
![image23](images/entries/f3b822b5591367b7d246fbdd5173763a1633b9ec.png.400x300_q85_crop.webp)

Este recurso foi financiado por [A.R.P.A. Piemonte](http://www.arpa.piemonte.it)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it)
## Provedores de dados
### Recurso: Abrir informações de serviço para camadas do ArcGIS Feature Server
As camadas do ArcGIS Feature Server possuem uma nova opção de menu de contexto (clique com o botão direito) no painel de navegação, permitindo aos usuários abrir diretamente a página web de informações de serviço para a camada selecionada.

Este recurso foi financiado por [SMEC/SJ](http://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Suporte a blob binário para provedores OGR
Em vez de converter campos binários em strings truncadas, esses valores agora podem ser recuperados como seus conteúdos binários originais. Isso permite que complementos e scripts utilizem campos binários, como por exemplo para extrair seus conteúdos.

Além disso, novos campos binários podem ser criados para fontes de dados compatíveis.

Este recurso foi financiado por [SMEC/SJ](http://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Suporte a marcador de imagem e preenchimento de imagem do ArcGIS Feature Server
Ao carregar uma camada do Feature Server com simbologia de marcador de imagem ou preenchimento de imagem, o QGIS converterá automaticamente os símbolos de marcador e preenchimento de imagem do ESRI e os usará como o estilo padrão para a camada.

Este recurso foi financiado por [SMEC/SJ](http://www.smec.com/en_au)

Este recurso foi desenvolvido por Nyall Dawson, Mathieu Pellerin
### Recurso: Suporte a rotulagem do ArcGIS Feature Server
Quando uma camada do Feature Server possui rotulagem definida pelo servidor, essas configurações de rotulagem serão usadas automaticamente por padrão ao carregar a camada no QGIS.

Esse recurso foi desenvolvido por Mathieu Pellerin
### Recurso: Suporte a campos booleanos e binários para camadas de memória
As camadas de memória (\"Rascunho temporário\") agora podem usar tipos de campos binários e booleanos (verdadeiro/falso).

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Suporte a JSON para GeoPackage
O suporte a JSON permite o armazanamento de dados estruturados dentro de um único campo em arquivos GeoPackage.

Os dados armazenados como JSON podem ser representados e editados em
- Elementos ValueRelation com seleção múltipla permitida ativada
- Elementos KeyValue
- Listar elementos
- ou o [elemento QML que também suporta a visualização de dados JSON](https://www.opengis.ch/2018/11/13/visualize-postgres-json-data-in-qml-widgets/)

Este recurso foi financiado por [Kanton Zug, Amt für Geoinformation](https://geo.zg.ch/)

Este recurso foi desenvolvido por David Signer (OPENGIS.ch)
### Recurso: Provedor Postgres: salvar seleção de chave primária
Quando uma visão é carregada da aba PostgreSQL do Gerenciador de Fontes de Dados, você pode selecionar as colunas de chave da visão (por padrão, a primeira coluna é usada, o que pode estar incorreto). Esta alteração armazena essa seleção nas configurações, para que ela não precise ser selecionada novamente em carregamentos subsequentes. Esta seleção armazenada também é usada ao adicionar o carregamento a partir do navegador.

Este recurso foi desenvolvido por Jürgen Fischer
### Recurso: Suporte a valores únicos de múltiplos campos no ArcGIS Feature Server
O QGIS agora pode exibir uma camada do Feature Server com uma configuração de renderizador de valores únicos de múltiplos campos.

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
## QGIS Server
### Recurso: Possibilidade de definir ATLAS_PK na requisição GetPrint para imprimir página(s) do atlas
O novo parâmetro GetPrint aceita a(s) chave(s) primária(s) para a(s) qual(is) as folhas do atlas devem ser impressas, separadas por vírgula,

Tal requisição seria parecida com:

    https://yourserver.name/path/to/qgisproject?SERVICE=WMS&REQUEST=GetPrint
    &TEMPLATE=A4&FORMAT=pdf&ATLAS_PK=1,3,7
    
Também é possível fornecer um asterisco (\*) para ATLAS_PK para requisitar todas as feições de um atlas. Para proteger o servidor contra a solicitação de um número excessivo de feições, é possível restringi-lo a um máximo definido de feições que podem ser solicitadas de uma só vez (consulte a captura de tela anexa).

Como os clientes podem não saber qual modelo possui um atlas e qual(is) atributo(s) são a chave primária da camada de cobertura, este novo recurso também adiciona essa informação à resposta GetProjectSettings do serviço WMS.

![image24](images/entries/6a4648e447531099dfd8d5e113c2a79c8420df06.png.400x300_q85_crop.webp)

Este recurso foi financiado por [Kanton Zug, Amt für Geoinformation](https://geo.zg.ch/)

Esse recurso foi desenvolvido por Marco Hugentobler
### Recurso: Configuração de matrizes de mosaico WMTS
No QGIS Server 3.4, a API WMTS foi adicionada na qual as matrizes de mosaico são calculadas, exceto para EPSG:3857 e EPSG:4326.

Esta alteração adiciona a capacidade de selecionar as matrizes de mosaico para usar com o projeto e de configurar o canto superior esquerdo e o último nível da matriz de mosaico. No caso de EPSG:3857 e EPSG:4326, o usuário só pode escolher o último nível das matrizes de mosaico.

Este recurso foi financiado por Ifremer

Este recurso foi desenvolvido por 3liz
### Recurso: Adicionar formato JSON para solicitação WMS GetFeatureInfo
Graças a este novo recurso, o parâmetro FORMAT de GetFeatureInfo para o serviço WMS pode aceitar os valores \'application/json\' ou \'application/geo+json\'. Neste caso, o documento retornado pelo servidor se parece com isto:

    {"type": "FeatureCollection",
        "features":[
        {
           "type":"Feature",
           "id":"testlayer",
           "geometry":
           {"type": "Point", "coordinates": [913204.9128, 5606011.4565]},
           "properties":{
               "id":3,
               "name":"three",
               "utf8nameè":"three"
           }
        }]
    }
    
Este recurso foi financiado por [Veolia](https://www.veolia.com)

Este recurso foi desenvolvido por [Paul Blottiere (Oslandia)](http://oslandia.com/)
## Complementos
### Recurso: DB Manager: Adiciona botões para carregar e salvar um arquivo SQL externo
Os novos botões permitem ao usuário carregar e salvar a consulta em um arquivo SQL externo.

![image25](images/entries/7d8fbe3054bd3d8b311d26d9343a20041f3fb809.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
## Programabilidade
### Recurso: Nova classe QgsExifTools
Contém utilitários para recuperar a geotag de imagens e para definir a geotag de uma imagem.

Trabalhar com geotags (antes desta classe!) é super irritante e trabalhoso, dependendo da análise de ferramentas de linha de comando ou de bibliotecas Python não padronizadas que não estão disponíveis em todos os lugares, e muitas vezes muito difícil de instalar e funcionar corretamente para os usuários em determinadas plataformas.

Com esta classe, temos métodos estáveis para obtenção/definição de geotags que são universalmente disponíveis e podem ser usados com segurança por complementos e scripts.

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Iterar sobre partes de uma QgsGeometry
Esta nova API do PyQGIS permite a fácil iteração sobre todas as partes de uma geometria, independentemente do tipo da geometria. P.ex.

    geometry = QgsGeometry.fromWkt( 'MultiPoint( 0 0, 1 1, 2 2)' )
    for part in geometry.parts():
      print(part.asWkt())
    
    geometry = QgsGeometry.fromWkt( 'LineString( 0 0, 10 10 )' )
    for part in geometry.parts():
      print(part.asWkt())
    
Existem dois iteradores disponíveis. QgsGeometry.parts() fornece um iterador não constante, permitindo que as partes sejam modificadas no local:

    geometry = QgsGeometry.fromWkt( 'MultiPoint( 0 0, 1 1, 2 2)' )
    for part in geometry.parts():
       part.transform(ct)
    
Para uma iteração constante, chamar .const_parts() fornece um iterador constante, que não pode editar as partes, mas evita um destacamento e clonagem potencialmente caros do QgsGeometry

    geometry = QgsGeometry.fromWkt( 'MultiPoint( 0 0, 1 1, 2 2)' )
    for part in geometry.const_parts():
       print(part.x())
    
Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: API PyQGIS QgsLineString melhorada
Algumas adições legais à API foram feitas na API QgsLineString:
- len(QgsCurve) retorna o número de pontos na curva
- gera IndexErrors ao chamar pointN, xAt, yAt, zAt, mAt, setXAt, setYAt, setMAt, setZAt com índices de vértices inválidos
- Adicionar o getter \[\] para recuperar vértices específicos, p.ex., ls\[0\] retorna QgsPoint(\...)
- Adicionar o setter \[\] para definir vértices específicos (existentes), p.ex., ls\[1\] = QgsPoint(1,2)
- Adicionar suporte a del para remover vértices, p.ex., del ls\[1\] remove o segundo vértice

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Melhorias na API de Coleção de Geometria do PyQGIS
A API do PyQGIS para trabalhar com coleções de geometria foi melhorada:
- Chamar removeGeometry com um índice inválido agora gerará um IndexError
- Chamar collection\[0\] retornará a primeira geometria na coleção, collection\[1\] a segunda, etc. E índices negativos retornam a partir do final da coleção, de modo que collection\[-1\] retorna a última geometria na coleção.
- As geometrias podem ser excluídas chamando `del collection[1]` (exclui a segunda geometria da coleção). Também oferece suporte a índices negativos para contar a partir do final da coleção.

Além disso, agora você pode iterar facilmente sobre as geometrias na coleção, permitindo este tipo de código:

    gc = QgsGeometryCollection()
    gc.fromWkt('GeometryCollection( Point(1 2), Point(11 12), LineString(33 34, 44 45))')
    for part in gc:
      print(part.asWkt())
    
Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Criação de algoritmo de Processamento mais fácil via decorador \@alg
Permite definir scripts de processamento sem a necessidade de implementar uma classe personalizada:

from qgis.processing import alg

| \@alg(name=\"test2\", label=\"test 2\", group=\"test\", groupid=\"test\") | \@alg.input(type=alg.STRING, name=\"IN1\", label=\"In string\") | \@alg.input(type=str, name=\"IN2\", label=\"In string 1\", optional=True) | \@alg.input(type=str, name=\"IN3\", label=\"In string 2\") | \@alg.input(type=alg.SINK, name=\"SINK\", label=\"Sink it!\") | \@alg.output(type=str, name=\"OUT\", label=\"WAT\") | \@alg.output(type=alg.MAPLAYER, name=\"OUT2\", label=\"WAT\") | \@alg.output(type=alg.VECTOR_LAYER, name=\"VECTOR_LAYER\", label=\"WAT\") | def testalg(instance, parms, context, feedback, inputs): | \"\"\" | This is a test function that does stuff | \"\"\" | feedback.pushInfo(\"We got these inputs!!\") | feedback.pushInfo(inputs\[\'IN1\'\]) | feedback.pushInfo(inputs\[\'IN2\'\]) | feedback.pushInfo(inputs\[\'IN3\'\]) | return { | \"OUT2\": \"wat\" | }

Este recurso foi desenvolvido por Nathan Woodrow
### Recurso: Solicitações de rede de bloqueio (não assíncronas)
Uma nova API do PyQGIS foi adicionada para realizar solicitações de bloqueio SEGURAS. Ela é segura para threads e possui suporte completo para configurações de proxy e autenticação do QGIS.

    reply = QgsNetworkAccessManager.blockingGet(...)
    reply = QgsNetworkAccessManager.blockingPut(...)
    
Esta API deve ser usada sempre que uma solicitação de rede de bloqueio for necessária. Ao contrário das implementações que dependem de QApplication::processEvents() ou da criação de um QEventLoop, esta classe é totalmente segura para threads e pode ser usada na thread principal ou em threads em segundo plano sem problemas.

Os redirecionamentos são tratados automaticamente pela classe.

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Verificações de validade personalizadas em exportações de layout
Consulte <https://north-road.com/2019/01/14/on-custom-layout-checks-in-qgis-3-6-and-how-they-can-do-your-work-for-you/>

Este recurso foi financiado por [SMEC/SJ](http://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: API para cálculo de linhas geodésicas
Uma nova API do PyQGIS para cálculo de linhas geodésicas (menor distância em um elipsoide) foi adicionada ao QgsDistanceArea, que utiliza a biblioteca madura geographiclib para cálculos geodésicos.
- QgsDistanceArea.geodesicLine : calcula a linha geodésica entre dois pontos
- QgsDistanceArea.latitudeGeodesicCrossesAntimeridian calcula a latitude na qual a linha geodésica que une dois pontos cruza o antimeridiano
- QgsDistanceArea.splitGeometryAtAntimeridian : divide uma (multi)polilinha no antimeridiano, usando linhas geodésicas para calcular o ponto exato em que a divisão ocorre no antimeridiano

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Nova classe QgsQuadrilateral
O QgsRectangle não propõe o suporte de orientação ou Z, uma vez que sua função é para a extensão. Uma nova classe chamada QgsQuadrilateral para gerenciar polígonos de 4 vértices foi criada. Por enquanto, há apenas retângulos, mas será possível adicionar as outras formas mais tarde.

Esta refatoração simplifica as ferramentas de mapa e permite que você use a classe QgsQuadrilateral em outras ferramentas.

Além disso, permitirá um melhor gerenciamento do Z para retângulos por 3 pontos. Hoje o primeiro Z é usado, agora os pontos terão seu Z e o 4º será projetado no plano.

Este recurso foi desenvolvido por [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
## Feições 3D
### Recurso: Sombreamento do terreno
Isto adiciona novas opções para o usuário escolher como o terreno deve ser renderizado: - sombreamento desativado - a cor do terreno é determinada apenas a partir da textura do mapa - sombreamento ativado - a cor do terreno é determinada usando o modelo de sombreamento de Phong, levando em conta a textura do mapa, vetor normal do terreno, luz(es) da cena e cores ambiente + especular e brilho do material do terreno

Opcionalmente, os terrenos podem ser sombreados usando um tema de mapa predefinido.

Este recurso foi desenvolvido por Martin Dobias (Lutra Consulting)
### Recurso: Configuração de luzes em cenas de mapas 3D
Este recurso adiciona uma seção para definir luzes pontuais em cenas 3D. Até 8 luzes são suportadas (limitação devido à implementação de materiais). Para cada luz, é possível definir a posição, intensidade, cor e atenuação.

Este recurso foi desenvolvido por Martin Dobias (Lutra Consulting)
### Recurso: Renderizador 3D baseado em regras
![image26](images/entries/0825fbe986d774f7f2d5a0bdfdbc2487453ef49c.png.400x300_q85_crop.webp)

Este recurso foi financiado pela comunidade QGIS

Este recurso foi desenvolvido por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Recurso: Suporte para camada de malha (faces) em 3D
Com este recurso, você pode usar a camada de malha em cenas 3D,

![image27](images/entries/82a388b33e8fb96df43fb32b9bc5ef013be0459c.jpg.400x300_q85_crop.webp)

Este recurso foi financiado por Lutra Consulting

Este recurso foi desenvolvido por [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk)
## Correções Importantes
### Função: Correção de bugs por Alessandro Pasotti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| QGIS Server: Problema no WFS ao usar o parâmetro EXP_FILTER | [#20927](https://issues.qgis.org/issues/20927) | [PR #8924](https://github.com/qgis/QGIS/pull/8924) | Feito |
| A resposta do GetFeatureInfo está vazia para a tabela de relação filha no QGIS Server 3 | [#20801](https://issues.qgis.org/issues/20801) | Não é possível reproduzir com o 3.5 |  |
| O WFS DescribeFeatureType do QGIS Server não segue o parâmetro TYPENAME | [#20198](https://issues.qgis.org/issues/20198) | [PR #8948](https://github.com/qgis/QGIS/pull/8948) | Feito |
| O QGIS Server 3.4 não consegue redefinir campo numérico usando a Atualização WFS | [#20961](https://issues.qgis.org/issues/20961) | [PR #8958](https://github.com/qgis/QGIS/pull/8958) | Feito |
| O provedor WFS exibe campos numéricos NULL com 0 em vez de NULL | [#20961](https://issues.qgis.org/issues/20961) | [PR #8958](https://github.com/qgis/QGIS/pull/8958) | Feito |
| O título do projeto OWS nas propriedades do projeto não pode ser definido como em branco/vazio | não relatado | [PR #8958](https://github.com/qgis/QGIS/pull/8958) | Feito |
| Relação de valor de formulário baseada em camada WFS | [#21077](https://issues.qgis.org/issues/21077) | [PR #8970](https://github.com/qgis/QGIS/pull/8970) | Feito |
| Posições dos botões no diálogo do gerenciador de estilos de banco de dados | [#21068](https://issues.qgis.org/issues/21068) | [PR #8971](https://github.com/qgis/QGIS/pull/8971) | Feito |
| A calculadora raster no processamento não funciona com o raster de aspecto | [#21011](https://issues.qgis.org/issues/21011) | Não é possível reproduzir com o 3.5 |  |
| Erro ao abrir página KML de rede: o download por intervalo não é suportado por este servidor! | [#21091](https://issues.qgis.org/issues/21091) | [PR #8985](https://github.com/qgis/QGIS/pull/8985) | Feito |
| Não é possível adicionar um campo virtual ou atualizar um campo existente de uma camada WFS usando a calculadora de campos | [#21086](https://issues.qgis.org/issues/21086) | [PR #8990](https://github.com/qgis/QGIS/pull/8990) | Feito |
| Abrir shapefiles em ZIP resulta em Fonte de Dados Inválida | [#21097](https://issues.qgis.org/issues/21097) | Não é possível reproduzir com o 3.5 |  |
| SpatiaLite, a edição de tabela no DB Manager está quebrada no master. Falha: não existe tal tabela: pg_description | [#21151](https://issues.qgis.org/issues/21151) | [PR #9086](https://github.com/qgis/QGIS/pull/9086) | N/A |
| A camada DelimitedText salva o caminho absoluto quando o projeto está no modo de caminho relativo | [#21150](https://issues.qgis.org/issues/21150) | [PR #9099](https://github.com/qgis/QGIS/pull/9099) | Feito |
| A calculadora de campo não carrega valores para gpkg contendo espaços em branco ou traço em H (hífen) nos nomes dos campos | [#21100](https://issues.qgis.org/issues/21100) | [PR #9071](https://github.com/qgis/QGIS/pull/9071) | Feito |
| Não é possível abrir o formulário de feição quando a chave primária da camada SpatiaLite é criada no tipo texto | [#21176](https://issues.qgis.org/issues/21176) | [PR \#](https://issues.qgis.org/projects/qgis/repository/revisions/7f61dc495491752fd26c7f3bad56adc1f8950e3f) | Não (adiado) |
| A renomeação de camada Geopackage no DB Manager não atualiza os valores de f_table_name na tabela layer_styles ou nos gatilhos (Triggers) | [#21227](https://issues.qgis.org/issues/21227) | [PR #9164](https://github.com/qgis/QGIS/pull/9164) | Não é possível porque depende do novo recurso de renomeação implementado no navegador |
| Propriedades da Camada \> Carregar Estilo \> Do banco de dados \> \'Outros estilos \...\' \> A coluna Descrição contém o texto Nome, deveria conter o texto Descrição (é uma camada geopackage) | [#21254](https://issues.qgis.org/issues/21254) | [PR #9170](https://github.com/qgis/QGIS/pull/9170) | Feito |
| Comentários em consulta SQL no DB Manager quebram a consulta | [#21271](https://issues.qgis.org/issues/21271) | [PR #9180](https://github.com/qgis/QGIS/pull/9180) | N/A |
| Bug com múltiplos itens Else no estilo baseado em regras | [#21281](https://issues.qgis.org/issues/21281) | [PR #9181](https://github.com/qgis/QGIS/pull/9181) | Feito |
| GetFeatureInfo não envia Geometria quando definida no projeto | [#21172](https://issues.qgis.org/issues/21172) | Não é possível reproduzir com o 3.5 | N/A |
| Falhas no Verificador de Geometria | [#21259](https://issues.qgis.org/issues/21259) | [PR #9191](https://github.com/qgis/QGIS/pull/9191) | Feito |
| O QGIS trava quando createInstance() usa o construtor incorreto em uma subclasse QgsProcessingAlgorithm | [#21270](https://issues.qgis.org/issues/21270) | [PR #9193](https://github.com/qgis/QGIS/pull/9193) | Feito |
| colar feições está muito lento | [#21305](https://issues.qgis.org/issues/21305) | [PR #9203](https://github.com/qgis/QGIS/pull/9203) | Não (adiado) |
| Formulários de atributos não mostram mais mensagens de restrições | [#21266](https://issues.qgis.org/issues/21266) | Fechado como inválido após vários testes e algumas conversas com Giovanni Manghi | N/A |
| O provedor OGR retorna um conjunto vazio para uniqueValues(0) do GPKG | [#21311](https://issues.qgis.org/issues/21311) | [PR #9203](https://github.com/qgis/QGIS/pull/9203) | Não (adiado) |
| \"valor padrão\" não é aplicado ao colar feições | [#21304](https://issues.qgis.org/issues/21304) | [PR #9203](https://github.com/qgis/QGIS/pull/9203) | Não (adiado) |
| Lentidão muito perceptível no PostGIS ao abrir a tabela de atributos se a tabela tiver um grande número de colunas | [#21303](https://issues.qgis.org/issues/21303) | [PR #9219](https://github.com/qgis/QGIS/pull/9219) | Não (adiado) |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it/)
### Recurso: Correção de bugs por Alexander Bruy
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| buildvrt do gdal faltando um parâmetro importante | [#20586](https://issues.qgis.org/issues/20586) | [PR #8927](https://github.com/qgis/QGIS/pull/8927) | [PR #8944](https://github.com/qgis/QGIS/pull/8944) |
| gdal:warpreproject faltando o parâmetro antigo \'extra\' | [#20721](https://issues.qgis.org/issues/20721) | [PR #8930](https://github.com/qgis/QGIS/pull/8930) | [PR #8944](https://github.com/qgis/QGIS/pull/8944) |
| Pontos dentro de polígonos | [#20798](https://issues.qgis.org/issues/20798) | Não é possível reproduzir com o 3.5 |  |
| Interpolação IDW em camada de pontos csv não está funcionando | [#20490](https://issues.qgis.org/issues/20490) | [PR #8942](https://github.com/qgis/QGIS/pull/8942) | [PR #8947](https://github.com/qgis/QGIS/pull/8947) |
| \[Processing\] O algoritmo da calculadora de campo não usa a camada selecionada como entrada de camada padrão | [#19686](https://issues.qgis.org/issues/19686) | [PR #8945](https://github.com/qgis/QGIS/pull/8945) | [PR #8949](https://github.com/qgis/QGIS/pull/8949) |
| v.surf.rst NÃO ESTÁ FUNCIONANDO NO QGIS 3.2.0 BONN | [#19472](https://issues.qgis.org/issues/19472) | [PR #8959](https://github.com/qgis/QGIS/pull/8959) | [Commit direto](https://github.com/qgis/QGIS/commit/c2465fc4a66425c296ffedb491d220a3db8ba453) |
| Classificação SVM, SupportVectorMachineClassification(OpenCV)-Campo Vetorial | [#20796](https://issues.qgis.org/issues/20796) | [PR #8960](https://github.com/qgis/QGIS/pull/8960) | [Commit direto](https://github.com/qgis/QGIS/commit/e0a8de477b04a6aa355d934c25ba37257bc63584) |
| O algoritmo Dissolver do GDAL/OGR não está funcionando corretamente com camadas de pontos/multipontos | [#20025](https://issues.qgis.org/issues/20025) | [PR #8972](https://github.com/qgis/QGIS/pull/8972) | [PR #8981](https://github.com/qgis/QGIS/pull/8981) |
| Ferramenta Construir vetor virtual: o arquivo criado falha ao carregar corretamente | [#14374](https://issues.qgis.org/issues/14374) | Não é possível reproduzir com o 3.5 |  |
| O algoritmo \"Converter mapa em raster\" não exporta com fundo transparente apesar da opção | [#19866](https://issues.qgis.org/issues/19866) | [PR #8965](https://github.com/qgis/QGIS/pull/8965) | [PR #8981](https://github.com/qgis/QGIS/pull/8981) |
| \[GUI\] Desativar ferramentas de edição quando nenhuma camada estiver selecionada/disponível nem a camada selecionada estiver no modo de edição | [#18141](https://issues.qgis.org/issues/18141) | [Commit direto](https://github.com/qgis/QGIS/commit/ab3adc663c37b3da589cf6bae56d733fcbc4feb3) | [Commit direto](https://github.com/qgis/QGIS/commit/38051a95afc190d3c65ca243fd505fb2a14b1622) |
| \"Adicionar retângulo a partir de 3 pontos\" está habilitado em um projeto novo | [#20333](https://issues.qgis.org/issues/20333) | [Commit direto](https://github.com/qgis/QGIS/commit/ab3adc663c37b3da589cf6bae56d733fcbc4feb3) | [Commit direto](https://github.com/qgis/QGIS/commit/38051a95afc190d3c65ca243fd505fb2a14b1622) |
| O algoritmo de processamento v.buffer falha ao usar a opção \"Nome da coluna a utilizar para distâncias de buffer\". | [#19377](https://issues.qgis.org/issues/19377) | [PR #8973](https://github.com/qgis/QGIS/pull/8973) | [PR #8981](https://github.com/qgis/QGIS/pull/8981) |
| Problema com URLs a excluir das configurações de rede | [#20933](https://issues.qgis.org/issues/20933) | [PR #8995](https://github.com/qgis/QGIS/pull/8995) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Decimais truncados no tamanho de pixel do conjunto de dados raster | [#21023](https://issues.qgis.org/issues/21023) | [PR #8996](https://github.com/qgis/QGIS/pull/8996) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Propriedades de estilo e rótulos de camada embutidas podem ser modificadas dentro do painel de estilização de camadas | [#16339](https://issues.qgis.org/issues/16339) | [PR #9006](https://github.com/qgis/QGIS/pull/9006) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| processing: \"extensão padrão da camada vetorial de saída\" não é respeitada por algumas ferramentas | [#20557](https://issues.qgis.org/issues/20557) | [PR #8997](https://github.com/qgis/QGIS/pull/8997) | [PR #9022](https://github.com/qgis/QGIS/pull/9022) |
| Não foi possível parar a execução do algoritmo GDAL | [#20441](https://issues.qgis.org/issues/20441) | [PR #9026](https://github.com/qgis/QGIS/pull/9026) | [PR #9043](https://github.com/qgis/QGIS/pull/9043) |
| Adicionar opção para controlar a exportação de feições sem categorias em algoritmos do GRASS no Processamento | não relatado | [PR #9003](https://github.com/qgis/QGIS/pull/9003) | [PR #9043](https://github.com/qgis/QGIS/pull/9043) |
| Processamento: ferramentas v.net (GRASS) retornam saídas vazias | [#19904](https://issues.qgis.org/issues/19904) | [PR #9046](https://github.com/qgis/QGIS/pull/9046) | [PR #9058](https://github.com/qgis/QGIS/pull/9058) |
| Saída HTML da sequência v.net.salesman | [#21142](https://issues.qgis.org/issues/21142) | [PR #9046](https://github.com/qgis/QGIS/pull/9046) | [PR #9058](https://github.com/qgis/QGIS/pull/9058) |
| Falha nos algoritmos v.net.report e v.net.nreport | não relatado | [PR #9046](https://github.com/qgis/QGIS/pull/9046) | [PR #9058](https://github.com/qgis/QGIS/pull/9058) |
| Não foi possível adicionar o WCS - requisição WCS incorreta | [#21045](https://issues.qgis.org/issues/21045) | [PR #9005](https://github.com/qgis/QGIS/pull/9005) | [PR #9098](https://github.com/qgis/QGIS/pull/9098) |
| Requisições da API GeoNode exigem uma análise de versão menor mais rigorosa | [#21093](https://issues.qgis.org/issues/21093) | [PR #9117](https://github.com/qgis/QGIS/pull/9117) | [PR #9141](https://github.com/qgis/QGIS/pull/9141) |
| Caixas de seleção + Definição de sinalizadores em Python no Ubuntu | [#20910](https://issues.qgis.org/issues/20910) | Não é possível reproduzir com o 3.5 |  |
| SAGA openCV e ferramentas de processamento | [#19540](https://issues.qgis.org/issues/19540) | Não é possível reproduzir com o 3.5 |  |
| Erro ao copiar registros entre tabelas | [#21154](https://issues.qgis.org/issues/21154) | [PR #9065](https://github.com/qgis/QGIS/pull/9065) | [PR #9185](https://github.com/qgis/QGIS/pull/9185) |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Correções de bugs por Jürgen Fischer
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| A tabela de atributos não permite que a letra \'N\' seja inserida | [#21019](https://issues.qgis.org/issues/21019) | [Commit direto](https://github.com/qgis/QGIS/commit/99904f1f5e7b86a92f3ff50132fd89750fe858e7) | [Commit direto](https://github.com/qgis/QGIS/commit/3d4c6c4e3f3f270d46a419787eb20bd02f8e16d3) |
| Editando visualização Oracle Spatial no QGIS | [#20109](https://issues.qgis.org/issues/20109) | [Commit direto](https://github.com/qgis/QGIS/commit/855b3b4e26377647de5c5f9d38485f9f00bc9257) | [Commit direto](https://github.com/qgis/QGIS/commit/1b6329c3c03a07e46d9b1c53ccd7bc3b42b3b247) |
| Codificação CP949 (coreana) ausente no menu Exportar projeto para DXF | [#20838](https://issues.qgis.org/issues/20838) | [Commit direto](https://github.com/qgis/QGIS/commit/4e74c8b5480ac28aabc3c0b3eba2609d1a762e8a) | [Commit direto](https://github.com/qgis/QGIS/commit/c7a6b773f2a557b4f2082d0ef114edcd043def74) |
| Suporte a WEBP em raster GeoPackage | [#21083](https://issues.qgis.org/issues/21083) |  |  |
| Algoritmos do Grass não funcionam a partir do nível da caixa de ferramentas de processamento (problema com a pasta grass-7.7.svn) | [#21114](https://issues.qgis.org/issues/21114) | [Commit direto](https://github.com/qgis/QGIS/commit/febbc4f0b9e6f1e1c74c18bcb117148d6587ff87) | [Commit direto](https://github.com/qgis/QGIS/commit/3221b1c83fc00d4f292b2b767a27e4bfcef0f88b) |
| Corrigir ajuda de substr | [#21192](https://issues.qgis.org/issues/21192) | [Commit direto](https://github.com/qgis/QGIS/commit/2bed7ab0018696dba76d2c8053d22633a271486e) | [Commit direto](https://github.com/qgis/QGIS/commit/eb8e36c27dad5413936218893393031e7d0a9915) |
| [OSGeo4W] introduzido com spatialindex 1.9 | correção no spatialindex | [Commit direto](https://github.com/qgis/QGIS/commit/29d44964529defd0aac94c89e747eee095a89f3a) | [Commit direto](https://github.com/qgis/QGIS/commit/af723c4942427fdce5b935560abd242c5c90ef0a) |
| osgeo4w: corrigir b6293f23c8c | [#21210](https://issues.qgis.org/issues/21210) | [Commit direto](https://github.com/qgis/QGIS/commit/eea4eda6a35f1a06f84f198249b51b169144c46f) |  |
| Expandir ZipItem em primeiro plano | [#21268](https://issues.qgis.org/issues/21268) | [Commit direto](https://github.com/qgis/QGIS/commit/407adc761ebe224a2d72df65551cdcf2addf1735) |  |
| importação dwg: capturar má interpretação de spline | [#20392](https://issues.qgis.org/issues/20392) | [Commit direto](https://github.com/qgis/QGIS/commit/3aa2d9ff9bc673a6c11456524bb7bfb6532556a7) | [Commit direto](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| importação dwg: suportar codificação dxf | [#15999](https://issues.qgis.org/issues/15999) | [Commit direto](https://github.com/qgis/QGIS/commit/e1562a7f1339952be186e924bf96241ce2d826bd) | [Commit direto](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| importação dwg: forçar continuidade de polilinha e hachura/anel | [#21330](https://issues.qgis.org/issues/21330) | [Commit direto](https://github.com/qgis/QGIS/commit/b8c727f1d293b64d80c6d1cf29107e0477af3d42) | [Commit direto](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| importação dwg/dxf: corrigir manipulação de ângulo e alinhamento de (m)texts | [#21330](https://issues.qgis.org/issues/21330) | [Commit direto](https://github.com/qgis/QGIS/commit/92e7faab665d1853191227c8aeb6c13a04c43537) | [Commit direto](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| importação dwg: corrigir exceção | [#21177](https://issues.qgis.org/issues/21177) | [Commit direto](https://github.com/qgis/QGIS/commit/355deb5905861f263ae7bb03d2bc6fcea4ce5096) | [Commit direto](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| importação dwg: suportar blocos aninhados | [#20392](https://issues.qgis.org/issues/20392) | [Commit direto](https://github.com/qgis/QGIS/commit/d84c34e0b0ca3586543604a600f939c9024ca99a) | [Commit direto](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| importação dwg: manipular interpretação incorreta de hachura | [#20392](https://issues.qgis.org/issues/20392) | [Commit direto](https://github.com/qgis/QGIS/commit/fd15c3e5b6253c2898dd23dd561121ac1874396c) | [Commit direto](https://github.com/qgis/QGIS/commit/3a0f7363087bce639f4429d9099dac48a708ac69) |
| exportação dxf: corrigir dimensionamento de svg | não está no redmine | [Commit direto](https://github.com/qgis/QGIS/commit/4b55dbef0b60349c74e40d9fd0109f33bca19510) | [Commit direto](https://github.com/qgis/QGIS/commit/23c01de492546e119d5c1c98f97694f470dbd817) |
| exportação dxf: corrigir saída de polilinhas 3D fechadas | [#20242](https://issues.qgis.org/issues/20242) | [Commit direto](https://github.com/qgis/QGIS/commit/56ec47328b9e24951b51c00144221c95f88c6c83) | [Commit direto](https://github.com/qgis/QGIS/commit/db823175cf5c89bc066621e34a8d922c2f80eb87) |
| exportação dxf: não rotular feições invisíveis | [#19604](https://issues.qgis.org/issues/19604) | [Commit direto](https://github.com/qgis/QGIS/commit/c389fad1ad0396cf9914dedc8d2e9a9c303cd8f8) | [Commit direto](https://github.com/qgis/QGIS/commit/87c9e18e5677d0d6e2c43d7ecb36afab84ff31fb) |
| suportar largura de polilinha e largura de linha genérica | [#21330](https://issues.qgis.org/issues/21330) | [Commit direto](https://github.com/qgis/QGIS/commit/6bf2d9d4500977c65630add31bb2246f063e20e8) | [Commit direto](https://github.com/qgis/QGIS/commit/c10969e562eda37c0cb78d3ec6db4c1cd68b1106) |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Este recurso foi desenvolvido por [Jürgen Fischer](https://www.norbit.de/)
### Recurso: Correção de bugs por Peter Petrik
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| Interrupção ao adicionar campo existente à camada vetorial | [#18954](https://issues.qgis.org/issues/18954) | [PR #8982](https://github.com/qgis/QGIS/pull/8982) | [PR #9042](https://github.com/qgis/QGIS/pull/9042) |
| Barras de cores na interface de escolha de cores são renderizadas com listras intercaladas \[MAC\] | [#15984](https://issues.qgis.org/issues/15984) | [PR #9009](https://github.com/qgis/QGIS/pull/9009) | [PR #9020](https://github.com/qgis/QGIS/pull/9020) |
| Impossível renomear um estilo de camada a partir do Painel de Estilização | [#17652](https://issues.qgis.org/issues/17652) | [PR #9021](https://github.com/qgis/QGIS/pull/9021) | [PR #9041](https://github.com/qgis/QGIS/pull/9041) |
| Tabelas ods não são carregadas corretamente no QGIS 3.4 | [#20588](https://issues.qgis.org/issues/20588) | upstream: <https://github.com/OSGeo/gdal/issues/1243> |  |
| Interrupção do QGIS 3.4.2 em QgsApplication.initQgis() no Mac | [#20712](https://issues.qgis.org/issues/20712) | Não é possível reproduzir com o 3.5 |  |
| O QGIS congela no MacOS 10.14 quando iniciado a partir do Launch Services (funciona bem quando iniciado pelo terminal) | [#20381](https://issues.qgis.org/issues/20381) | causado pelo Qt 5.11 utilizado no pacote oficial para MacOS. Os pacotes devem ser recriados com o Qt 5.12 |  |
| GeoTIFF flutuante de 32 bits aparecendo como preto. funcionava no 2.18 e 3.0 - não funciona no 3.4 | [#20493](https://issues.qgis.org/issues/20493) | [PR #9035](https://github.com/qgis/QGIS/pull/9035) | [PR #9056](https://github.com/qgis/QGIS/pull/9056) |
| erro de Python ao executar ferramentas do GRASS 7.6 no Processamento no mac OS | [#21269](https://issues.qgis.org/issues/21269) | problema no pacote oficial para MacOS, contorno/correção sugerido no comentário |  |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Este recurso foi desenvolvido por [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Função: Correção de bugs por Julien Cabieces
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| Interrupção reprodutível do QGIS 3.4 enquanto em estado ocioso | [#20581](https://issues.qgis.org/issues/20581) | [PR #8988](https://github.com/qgis/QGIS/pull/8988) e [PR #9019](https://github.com/qgis/QGIS/pull/9019) | [PR #9027](https://github.com/qgis/QGIS/pull/9027) e [enviar direto](https://github.com/qgis/QGIS/commit/9ea7f1efa44c47d4070a1623b18059014e658017) |
| interrupção em processing\....qgis:snapgeometries | [#18497](https://issues.qgis.org/issues/18497) | [PR #8966](https://github.com/qgis/QGIS/pull/8966) | [PR #9010](https://github.com/qgis/QGIS/pull/9010) |
| QgsExternalResourceWidgetWrapper sofre interrupção | [#20140](https://issues.qgis.org/issues/20140) | Duplicata |  |
| Interrupção na edição vetorial (que possui o SRC 4326) é reprojetada no SRC 3857 | [#19579](https://issues.qgis.org/issues/19579) | [propôs um PR do libspatialindex](https://github.com/libspatialindex/libspatialindex/pull/126) |  |
| A adição de novas feições no postgis falha com a janela pop-up de atributos | [#20523](https://issues.qgis.org/issues/20523) | Funciona para mim |  |
| Não é possível remover uma restrição definida em um campo após salvar | [#20516](https://issues.qgis.org/issues/20516) | [PR #9032](https://github.com/qgis/QGIS/pull/9032) | [PR #9229](https://github.com/qgis/QGIS/pull/9229) |
| O QGIS 3.5 não carrega ou salva matrizes multidimensionais corretamente a partir de camadas do PostGIS | [#20872](https://issues.qgis.org/issues/20872) | [PR #9048](https://github.com/qgis/QGIS/pull/9048) | A Fazer |
| Problema de atualização da Tabela de Atributos ao excluir feições do shapefile | [#18421](https://issues.qgis.org/issues/18421) | [PR #9152](https://github.com/qgis/QGIS/pull/9152) | [PR #9214](https://github.com/qgis/QGIS/pull/9214) |
| Problema de featureid do QgsVectorLayer a partir do spatialite | [#20633](https://issues.qgis.org/issues/20633) | Funciona na ramificação 3.5 e 3.4 (não na 3.4.4) |  |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Este recurso foi desenvolvido por [Julien Cabieces](https://oslandia.com/)
### Recurso: Correção de bugs por Loïc Bartoletti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| A dica de ferramenta de aderência não funciona quando a ferramenta de Vetorização Avançada está ativada | [#18441](https://issues.qgis.org/issues/18441) | Não é possível reproduzir com o 3.5 |  |
| Remover configurações antigas para marcadores de vértices | [#17366](https://issues.qgis.org/issues/17366) | Funciona conforme o esperado |  |
| Opções de aderência em metros arredondadas para números inteiros | [#20829](https://issues.qgis.org/issues/20829) | [PR #9168](https://github.com/qgis/QGIS/pull/9168) |  |
| Adicionar a possibilidade de retornar um shp se o ogr não estiver compilado com gpkg | não relatado | [PR #9037](https://github.com/qgis/QGIS/pull/9037) |  |
| corrigir qgsRound para números negativos | [#20861](https://issues.qgis.org/issues/20861) | [PR #9030](https://github.com/qgis/QGIS/pull/9030) e [PR #9025](https://github.com/qgis/QGIS/pull/9025) |  |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Este recurso foi desenvolvido por [Loïc Bartoletti](https://oslandia.com/)
### Recurso: Correção de bugs por Victor Olaya
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| algoritmo criar grade: problema no ponto de referência para o cálculo de coordenadas Y | [#20966](https://issues.qgis.org/issues/20966) | [Enviar direto](https://github.com/qgis/QGIS/commit/e3516ab1b46137db36f3b7dbf4e4f2ee2df1eb70) |  |
| Erro no modelador de Processamento | [#20609](https://issues.qgis.org/issues/20609) | Não é mais um problema. Não é possível reproduzir. O ticket foi fechado pelo autor original |  |
| Não permitir entrada de arquivo para tabelas ou camadas vetoriais se houver campos dependentes | [#21055](https://issues.qgis.org/issues/21055) | [Enviar direto](https://github.com/qgis/QGIS/commit/6eaa511eed775ce36328a3e1465c32dfb82507aa) |  |
| Desativar/desinstalar complemento causa erro de Python ao tentar editar um modelo de Processamento | [#19607](https://issues.qgis.org/issues/19607) | [PR #8957](https://github.com/qgis/QGIS/pull/8957) |  |
| Seletor de DB PostGIS para saídas falha ao listar esquemas no DB selecionado | [#21099](https://issues.qgis.org/issues/21099) | [PR #9004](https://github.com/qgis/QGIS/pull/9004) |  |
| Regressão: saídas de modelos de processamento não recebem os estilos especificados | [#20573](https://issues.qgis.org/issues/20573) | [Direct commit](https://github.com/qgis/QGIS/commit/eb47288fac06692748c7017f6f125a1fc66e9561) |  |
| QGIS3: SagaUtils.py falha quando o comando contém caracteres não latinos | [#18617](https://issues.qgis.org/issues/18617) | [PR #8968](https://github.com/qgis/QGIS/pull/8968) |  |
| \[processing\] Gerenciamento incorreto da localidade no caminho do resultado da saída | [#19351](https://issues.qgis.org/issues/19351) | [PR #8968](https://github.com/qgis/QGIS/pull/8968) |  |
| \[processing\] Algoritmos SAGA não conseguem produzir saída que não seja shp | [#21089](https://issues.qgis.org/issues/21089) | [PR #9002](https://github.com/qgis/QGIS/pull/9002) |  |
| O seletor de extensão mostra camadas sem componente espacial (tabelas sem geometria) | [#21129](https://issues.qgis.org/issues/21129) | [PR #9034](https://github.com/qgis/QGIS/pull/9034) (atualizado por Nyall no [PR #9038](https://github.com/qgis/QGIS/pull/9038)) |  |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Esse recurso foi desenvolvido por Victor Olaya
### Função: Correção de bugs por Even Rouault
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| GeoTIFF flutuante de 32 bits aparecendo como preto. funcionava no 2.18 e 3.0 - não funciona no 3.4 | [#20493](https://issues.qgis.org/issues/20493) | [GDAL master commit](https://github.com/OSGeo/gdal/commit/e261b7ff4fa15e762f7f3a73ff3dbc965181d991) e [GDAL 2.4 commit](https://github.com/OSGeo/gdal/commit/0a3d241f96e83b86073efc86b51376c7cd5f6e4f) | - |
| Tabelas ods não são carregadas corretamente no QGIS 3.4 | [#20588](https://issues.qgis.org/issues/20588) | [GDAL master commit](https://github.com/OSGeo/gdal/commit/ee6278f8dd1be7064db87be87fe31fa8943730ec) e [GDAL 2.4 commit](https://github.com/OSGeo/gdal/commit/4e84cd44868e3b91def41057b7adf28767b4c273) | - |
| os atributos na tabela de atributos não correspondem ao atributo nos resultados da identificação/rótulos com camada WFS | [#20865](https://issues.qgis.org/issues/20865) | [PR #9105](https://github.com/qgis/QGIS/pull/9105) | [PR #9113](https://github.com/qgis/QGIS/pull/9113) |
| Bug de carregamento do KML | [#20173](https://issues.qgis.org/issues/20173) | [GDAL master commit](https://github.com/OSGeo/gdal/commit/467b088edd18f90744bccac9ff6d83a6a5d92d93) e [GDAL 2.4 in](https://github.com/OSGeo/gdal/commit/ec4bd32cd591b672274383f7c06da1d58a2a3500) | - |
| Zoom para Camada não responde ao WFS filtrado | [#20742](https://issues.qgis.org/issues/20742) | [PR #9118](https://github.com/qgis/QGIS/pull/9118) | [Direct commit](https://github.com/qgis/QGIS/commit/8834ec78207c091175cb0f48b518b6d2988f337d) |
| Tempo de processamento para GeoJSON 10 vezes mais lento no 3.4 | [#21085](https://issues.qgis.org/issues/21085) | [GDAL master commmit](https://github.com/OSGeo/gdal/commit/bd668db37eb6f176226ebbe7efe34cfac86a3cf6a) e [GDAL 2.4 commit](https://github.com/OSGeo/gdal/commit/d6c38adfa28f75da0630f3e3ac26dbb501fc361e) |  |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Esta feição foi desenvolvida por [Even Rouault](http://www.spatialys.com/)
### Recurso: Correções de bugs por Martin Dobias
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| \[vertex tool\] Corrigir problema com camadas ocultas sendo editáveis | [#18434](https://issues.qgis.org/issues/18434) | [PR #8992](https://github.com/qgis/QGIS/pull/8992) | [Direct commit](https://github.com/qgis/QGIS/commit/2ad47198c446a1f541dca195439bb432da0dce6a) |
| \[vertex tool\] Corrigir adição de vértice ao primeiro segmento do polígono | [#20774](https://issues.qgis.org/issues/20774) | [PR #9024](https://github.com/qgis/QGIS/pull/9024) | [Direct commit](https://github.com/qgis/QGIS/commit/4423caff0994de64185fcc7b3acb5058ca047c14) |
| \[vertex tool\] Mensagem enganosa ao excluir todos os nós de um anel ou parte | [#17754](https://issues.qgis.org/issues/17754) | não corrigido! requer uma correção bastante complexa para ser feita |  |
| \[vertex tool\] Melhorias no comportamento do clique com o botão direito para selecionar a feição bloqueada | N/A | [PR #9052](https://github.com/qgis/QGIS/pull/9052) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[vertex tool\] clicar com o botão direito para alternar entre as feições editáveis | N/A | [PR #9087](https://github.com/qgis/QGIS/pull/9087) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[vertex tool\] várias pequenas melhorias de UX | N/A | [PR #9116](https://github.com/qgis/QGIS/pull/9116) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[vertex tool\] mais duas correções de UX | N/A | [PR #9130](https://github.com/qgis/QGIS/pull/9130) | [PR #9161](https://github.com/qgis/QGIS/pull/9161) |
| \[vertex tool\] Mais algumas melhorias de UX | [#21283](https://issues.qgis.org/issues/21283) | [PR #9222](https://github.com/qgis/QGIS/pull/9222) | [PR #9227](https://github.com/qgis/QGIS/pull/9227) |

Este recurso foi financiado pelo [grupo de usuários do QGIS da Alemanha](https://www.qgis.de/)

Este recurso foi desenvolvido por [Martin Dobias](https://www.lutraconsulting.co.uk/)
### Função: Correção de bugs por Nyall Dawson
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| \[postgis\] Corrigir criação de novas camadas de tipo de geometria curva habilitadas para Z/M | N/A | [Direct commit](https://github.com/qgis/QGIS/commit/07746dbc0e5b34e31e85e944fc6f53113721a696) | [Direct commit](https://github.com/qgis/QGIS/commit/a61abe5bb3b4c1b633f2f76b69a7f274abeb33d3) |
| \[categorized\] Corrigir camadas em branco ao usar renderizador categorizado | [#21188](https://issues.qgis.org/issues/21188) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/7714bfbfbe6acec1c193365a173c822cb72c4361) | N/A |
| Corrigir mensagem de fonte de dados inválida que é sempre exibida após arrastar e soltar camadas vetoriais para a janela do QGIS | N/A | [Enviar diretamente](https://github.com/qgis/QGIS/commit/a1d8d9ae5d8ff5130e3ccd179617b1e9c0bf4062) | N/A |
| \[Processamento\] O algoritmo de buffer deve sempre exportar camadas multipolígono | [#21191](https://issues.qgis.org/issues/21191) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/f22f182bcfd7b7f5b5d8f782f3df08ee9d705115) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/f4866402f7ecf759598e652d5d640dd1fdc48c50) |
| \[Processamento\]\[GDAL\] Corrigir nome do campo de polygonize ignorado | N/A | [Enviar diretamente](https://github.com/qgis/QGIS/commit/06d5b996bfc37f2877ecbf708af608952420ed45) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/ae21d07d4b082ede7b56941aaa1ce57fad8cdb9a) |
| \[Processamento\] Permitir que os parâmetros de matriz sejam definidos corretamente para algoritmos filhos de modelos | [#20914](https://issues.qgis.org/issues/20914) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/eeff02fc14b96a6d3f95ac2122d1d82654dcf268) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/d5900557bdb25f4e285638bf1de85f43430ba15d) |
| \[Processamento\]\[GDAL\] Garantir que os algoritmos GDAL gerem o nome de arquivo CORRETO para as saídas | N/A | [Enviar diretamente](https://github.com/qgis/QGIS/commit/c93775f6b177ab2f64bd347c9a6f78896cee78dd) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/93c135f97cad06a1ff703ae1839397f14cb82b3d) |
| \[Processamento\]\[GDAL\] Corrigir definição incorreta do parâmetro extra_param de gdal_warp | N/A | [Enviar diretamente](https://github.com/qgis/QGIS/commit/f54f5a4fe70792f4d7ea376e28edad88c4d35d4a) | N/A |
| Permitir o cálculo exato de tamanhos de símbolos com unidades de camada mistas | [#21143](https://issues.qgis.org/issues/21143) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/867e39947b3f24d0b7714cd44e28126b61769340) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/33987fa5505ebc4cb9d83c195c49e5938f7c1f73) |
| Corrigir travamento quando credenciais WMS são solicitadas | [#20826](https://issues.qgis.org/issues/20826) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/c9e761649820f8444a41da5e18850061b207c09c) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/ad6e1566a70d4f1a9d959a4de9f18bcae9dbd566) |
| Corrigir diversos travamentos/erros críticos em solicitações de rede, especialmente quando ocorrem erros de SSL ou tempos limite | Múltiplos | Múltiplos | N/D \-- muito intrusivo |
| \[Processamento\]\[SAGA\] Corrigir definição do algoritmo de pontos/grades de regressão múltipla | [#21146](https://issues.qgis.org/issues/21146) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/4f8e2317d796881f942bbc6bdcbe60f3470f48fe) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/1916a7fd7ae4a3d5bb767bde76f3042dfd0a7474) |
| \[Processamento\] Não mostrar camadas sem geometria no seletor de extensão | [#21129](https://issues.qgis.org/issues/21129) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/5bfec27938ff95cd65c1cf5b88cc13ce26ca1d5d) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/06ee13263d842ea0d7e188107cb9033893b6c75f) |
| \[layouts\] Adicionar caixa de seleção para desativar mosaico de raster para exportações PDF/SVG | [#19500](https://issues.qgis.org/issues/19500) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/60b8d05278cd8133e1c06108ba875960d56e90e5) | N/D \-- muito intrusivo |
| Corrigir strings vazias na lista de exclusão de proxy resultando em proxy sendo ignorado para TODOS os hosts | [#20213](https://issues.qgis.org/issues/20213) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/cf1cf0fe455a42edf6db4ab9fa07c1ad641b16cb) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/34625110327c5bec4969c2a42cfa8c210bd3b630) |
| Evitar que o projeto seja marcado como modificado assim que for aberto | N/A | [Enviar diretamente](https://github.com/qgis/QGIS/commit/394e5d8d76480c1235c49e46d52f5f4a277cf824) | N/A |
| Corrigir perda de projeto ao salvar no formato QGZ e o caminho conter caracteres não ASCII | [#19567](https://issues.qgis.org/issues/19567) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/7d7462c33334a501167813d720fb2589d3c579ec) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/bfef851b1ca98a2c45117a2b1f911f7f1b7155b1) |
| Corrigir avaliação de propriedades definidas por dados para subsímbolos de subsímbolos | [#18384](https://issues.qgis.org/issues/18384) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/9cf2ff31d86e6b7671aaca137a60a7b7a975ef62) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/7e25cea7e939248c8816d2739ccd44a31c606f11) |
| Corrigir o algoritmo de caminho mais curto que pode \"cortar caminho\" ao usar rede em coordenadas geográficas | [#20997](https://issues.qgis.org/issues/20997) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/e75a88825665e7bb43c6c3cd1b2c22037cd29784) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/a3428e5f92b8b98cc753de0e9366f36e7ecc018e) |
| Corrigir tarefa de carregamento de projeto que nunca é concluída quando o projeto possui camadas embutidas | [#21012](https://issues.qgis.org/issues/21012) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/7ad4b05112af0c35bd9a8e0526e8823a6b695335) | [Enviar diretamente](https://github.com/qgis/QGIS/commit/6584fb295aed03c3167d056e1bac59a808a1abb5) |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Este recurso foi desenvolvido por [Nyall Dawson](https://north-road.com/)
### Feição: Correções de bugs por Hugo Mercier
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.4 backport commit (GitHub) |
| --- | --- | --- | --- |
| QGIS 3.4.1 trava ao acessar métodos de feição | [#20752](https://issues.qgis.org/issues/20752) | fechado |  |
| Requisição de tamanho incorreta com um raster georreferenciado | [#8272](https://issues.qgis.org/issues/8272) | Não é mais possível reproduzir no 3.5 |  |
| PostgreSQL: SAVEPOINTS vazios | http://issues.qgis.org/issues/17535 | não se aplica mais |  |
| O elemento de intervalo não respeita o valor padrão em coluna não nula | [#20831](https://issues.qgis.org/issues/20831) | [PR #9033](https://github.com/qgis/QGIS/pull/9033) e [PR #9033](https://github.com/qgis/QGIS/pull/9033) |  |
| O elemento de intervalo fornece valor NULL no Formulário/Tabela de Atributos | [#21125](https://issues.qgis.org/issues/21125) | [PR #9033](https://github.com/qgis/QGIS/pull/9033) | [PR #9192](https://github.com/qgis/QGIS/pull/9192) |
| QGIS 3.4.1 modificação avançada e bloco de aderência do QGIS | [#20568](https://issues.qgis.org/issues/20568) | fechado |  |
| Marcadores de vértices não exibidos corretamente para feições MultiPolygon | [#19909](https://issues.qgis.org/issues/19909) | [PR #9036](https://github.com/qgis/QGIS/pull/9036) | [PR #9192](https://github.com/qgis/QGIS/pull/9192) |
| Controles em cascata em formulários | [#11264](https://issues.qgis.org/issues/11264) | triagem, fechado |  |
| \$length incorreto em expressões | [#19355](https://issues.qgis.org/issues/19355) | [PR #9063](https://github.com/qgis/QGIS/pull/9063) | [PR #9192](https://github.com/qgis/QGIS/pull/9192) |

Este recurso foi financiado por [doadores e patrocinadores do QGIS.ORG](https://www.qgis.org/)

Este recurso foi desenvolvido por [Hugo Mercier](https://oslandia.com/)

{{<content-end >}}
