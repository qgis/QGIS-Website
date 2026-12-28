---
HasBanner: false
draft: false
releaseDate: '2020-06-19'
section: projeto
sidebar: true
title: Registro de Alterações no QGIS 3.14
type: visual-changelog

---
{{<content-start >}}
# Registro de Alterações no QGIS 3.14{#changelog314 }
![image1](images/splash.jpeg)

Data de lançamento: 19-06-2020

Mais um lançamento incrível na trilha de ótimos lançamentos do QGIS que fizemos ao longo de 18 anos de desenvolvimento. Este lançamento está tão repleto de novos recursos e melhorias grandes e pequenas, que é difícil saber por onde começar. Alguns dos recursos de destaque incluem suporte a mosaicos vetoriais, grandes avanços no suporte a mdal / malha, suporte nativo a dados temporais em WMS-T, PG Raster, provedores vetoriais e camadas de malha. Os usuários focados em cartografia e digitalização também não ficaram de fora, com muitas novas opções para você!

**Agradecimentos**

Gostaríamos de agradecer aos desenvolvedores, documentadores, testadores e a todas as muitas pessoas que voluntariam seu tempo e esforço (ou financiam pessoas para fazê-lo). Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver para tornar o QGIS ainda mais incrível, visite [QGIS.ORG](https://www.qgis.org/) e dê uma mãozinha!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras grandes e pequenas para o projeto pode ser vista em nossa [lista de doadores](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, visite nossa [página de membros mantenedores](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships) para obter detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa de patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" >}}

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - na verdade, queremos encorajar pessoas a usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Geral
### Recurso: Novas configurações de fonte para anotações de decoração de grades
As anotações para a decoração da grade da tela do mapa agora são totalmente personalizáveis, incluindo cor da fonte, buffer, etc.

![image8](images/entries/14b7cf800ef293ac3ea3f00d12a30022876e713c.webp)

Este recurso foi financiado por iMHere Asia

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Temporal
### Recurso: Configuração de intervalo temporal cumulativo no controlador temporal
Adiciona uma configuração no controlador temporal para definir o intervalo temporal da animação como cumulativo. Isso significa que todos os quadros da animação terão a mesma data e hora de início, mas datas e horas de término diferentes.

Isso é útil se você deseja acumular dados em sua visualização temporal em vez de mostrar uma \'janela de tempo móvel\' em seus dados.

![image2](images/entries/90da13821bfde46aa6d9d951fb9a31bf27d85656.gif)

Este recurso foi financiado pelo [Serviço Meteorológico do Canadá](https://weather.gc.ca)

Este recurso foi desenvolvido por [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
### Recurso: Adicionar um novo modo \"Redesenhar Apenas Camada\" para camadas vetoriais temporais
Quando definido para este modo, a camada será redesenhada automaticamente sempre que o intervalo temporal for alterado, mas nenhum filtro baseado em tempo será aplicado às feições.

Esta configuração é útil quando a camada possui configurações de simbologia que variam com base no intervalo temporal. Por exemplo, quando uma camada está usando expressões de renderização baseadas em regras dependentes do tempo ou expressões de simbologia definidas por dados.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionar suporte básico a manipulação temporal para camadas vetoriais
Isso expõe algumas capacidades temporais nativas básicas para camadas vetoriais:
- Intervalo de tempo estático para a camada (para corresponder às possibilidades da camada raster): define um único intervalo de tempo estático que se aplica a toda a camada. Todas as feições da camada serão mostradas sempre que o tempo da tela do mapa sobrepuser o intervalo de tempo da camada
- \"Campo único com DataHora\": Permite a seleção de um único campo de Data ou DataHora da camada. As feições serão mostradas sempre que o valor deste campo estiver dentro do intervalo de tempo da tela do mapa
- \"Campos separados para Data/Hora de Início e Término\": Permite a seleção de campos de Data/DataHora de início e término da camada. As feições serão mostradas sempre que o intervalo de tempo calculado a partir desses campos sobrepuser o intervalo de tempo da tela do mapa

Devemos considerar estender isso no futuro, p.ex., para adicionar modos como \"tempo de início + duração fixa\", \"tempo de início + duração do campo\", \"tempo de início e término via expressões\", etc.

Algumas limitações/deficiências conhecidas:
- Atualmente, apenas campos de Data/DataHora podem ser usados. Isso foi feito para simplificar a manipulação de formato e evitar a necessidade de se preocupar com campos de string com diferentes formatos de DataHora. No futuro, devemos permitir a seleção de campos de string e permitir que os usuários insiram uma string de formato de DataHora personalizada
- Diferente da abordagem do complemento Time Manager, a abordagem adotada aqui é confiar completamente em expressões do QGIS e solicitações de feições para fazer a filtragem (o Time Manager usa strings de filtro de camada e tenta definir uma sintaxe de filtro SQL nativa para que a filtragem seja feita no backend). Isso é intencional porque fornece uma abordagem de filtragem unificada, independentemente do provedor usado (ou seja, não precisamos nos preocupar com as diferentes sintaxes SQL usadas nativamente pelos diferentes provedores). A beleza da compilação de expressão de solicitação de feição **deveria** significar que as expressões do QGIS são magicamente transformadas em consultas de backend nativas, MASSSSSSSSSSS... como carecemos de suporte a expressões do QGIS para literais DateTime, atualmente confiamos na função de expressão \"to_datetime\" e coagimos tudo através de strings. Nenhum dos compiladores de expressão lida com essa função, então atualmente \*toda\* a filtragem é feita no lado do QGIS. Precisamos adicionar funções para a criação otimizada de literais DateTime e, em seguida, garantir que os diferentes compiladores mapeiem corretamente esses literais para a sintaxe de filtro do backend para permitir que todo o trabalho de filtragem seja feito no lado do banco de dados...

Portanto, atualmente, o desempenho é muito pior com camadas grandes em comparação com o Time Manager (e o conjunto de recursos expostos é menor, por exemplo, sem manipulação de interpolação), mas a vantagem é que podemos usar a estrutura temporal nativa e ter camadas vetoriais animadas ao lado de malha e camadas raster!

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Suporte à API temporal de raster do Postgres
Adicionado integração de recursos temporais para os rasters do Postgres.

![image3](images/entries/78421839-37e3d100-765b-11ea-83e5-e7e3e519155e.webp)

![image4](images/entries/a8347da9570ae597bc17e23236e4eb4d57efb1d1.gif)

Este recurso foi financiado por ARPA Piemonte

Este recurso foi desenvolvido por [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Recurso: Configurações temporais do Projeto QGIS
Esse recurso adiciona a funcionalidade de configurações de tempo do projeto.

Você poderá definir o intervalo temporal do projeto usando a entrada manual ou calculando-o a partir das camadas temporais do projeto atual. O último pode ser feito clicando no botão \"Calcular a partir das Camadas\" fornecido.

Esta implementação prepara o terreno para a adição de um recurso de animação para camadas temporais no QGIS.

Aqui está um exemplo de definição do intervalo temporal do projeto. ![image5](images/entries/74980472-93f2ed00-5441-11ea-8765-f35d1f69b144.gif)

Discussões anteriores sobre o suporte temporal do QGIS podem ser encontradas [aqui](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/161) e [aqui](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/128).

Este recurso foi financiado pelo [Serviço Meteorológico do Canadá](https://weather.gc.ca)

Este recurso foi desenvolvido por [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
### Recurso: Suporte a restrições temporais para camadas WMS-T
Este recurso adiciona a capacidade de impor restrições em camadas WMS Temporais (WMS-T) dentro do QGIS. Você poderá restringir o intervalo de data e hora para qualquer camada temporal de provedores WMS-T.

Esta implementação permite que o usuário especifique o intervalo de data e hora necessário na camada a partir da aba de origem no diálogo de propriedades da camada.

Abaixo está um exemplo do fluxo de trabalho. ![image6](images/entries/74638436-ee0f5c00-517c-11ea-938e-cec23c61ba29.gif)

**Nota:** *Para solicitações de ponto no tempo instantâneo, especificar um intervalo com data e hora de início e término iguais resultará no uso do instante de data e hora especificado e não de um intervalo.*

![image7](images/entries/b86eea9111e33e6aea345b0e0759de48eaceade9.gif)

Este recurso foi financiado pelo [Serviço Meteorológico do Canadá](https://weather.gc.ca)

Este recurso foi desenvolvido por [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
### Recurso: API Temporal
Este recurso fornece uma implementação de API para suporte temporal no QGIS.

Você pode encontrar a API para Python pesquisando por \'Temporal\' na documentação do Python ([link](https://qgis.org/pyqgis/master/search.html?q=Temporal&check_keywords=yes&area=default)).

Este recurso foi financiado pelo [Serviço Meteorológico do Canadá](https://weather.gc.ca)

Este recurso foi desenvolvido por [Kartoza / Samweli Mwakisambwe](https://kartoza.com)
## Ferramentas de mapa
### Recurso: Suporte à ferramenta de identificação para camadas de mosaico vetorial do QGIS.
A ferramenta de mapa de identificação agora é capaz de inspecionar atributos de feições em mosaicos vetoriais.

![image9](images/entries/79157425-d3501100-7dd4-11ea-8395-5c8ff1dce449.webp)

Este recurso foi financiado por [Vários financiadores](https://www.lutraconsulting.co.uk/blog/2020/04/02/vectortiles-donors/)

Este recurso foi desenvolvido por [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Recurso: Exibir um menu ao lado dos botões do elemento de escala, para permitir definir o elemento diretamente para uma escala a partir de um mapa de layout de impressão
Uma gravação de tela vale mais que mil palavras:

![image10](images/entries/78198825-34bada80-74cd-11ea-803a-90afea085b38.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionar botão de ferramenta para \"Desselecionar feições da camada ativa atual\"
![image11](images/entries/76692569-26616780-6661-11ea-9071-fd4c712860db.gif)

Este recurso foi desenvolvido por [Ivan Ivanov](https://api.github.com/users/suricactus)
## Interfaçe de usuário
### Recurso: Permitir o arrastar e soltar de uma camada entre várias instâncias do QGIS
![image12](images/entries/77666018-b5834f00-6f80-11ea-971e-c6d7d996d37d.gif)

Este recurso foi financiado pelo [Grupo de usuários do QGIS na Suíça](https://www.qgis.ch)

Este recurso foi desenvolvido por [Denis Rouzaud](https://api.github.com/users/3nids)
### Recurso: Abrir tabelas de atributos como abas
Se a opção \"Abrir novas tabelas de atributos como janelas acopláveis\" estiver ativa, as novas tabelas de atributos serão abertas como abas sobre as tabelas de atributos existentes.

![image13](images/entries/80049561-d8017d00-84d8-11ea-826e-d7092ac7a5c6.gif)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
## Simbologia
### Recurso: Renderizador de contorno de camada raster
Este novo renderizador desenha linhas de contorno que são calculadas em tempo de execução a partir da banda raster de origem. É possível definir o intervalo das linhas de contorno e o símbolo utilizado para o desenho.

Além disso, há suporte para \"contornos de índice\" - linhas de contorno com intervalos maiores, normalmente desenhadas com um símbolo de linha mais larga.

Se gerarmos linhas de contorno em blocos raster de entrada com o mesmo tamanho do nosso bloco raster de saída, as linhas geradas conterão muitos detalhes. Esse detalhe pode ser reduzido pelo fator \"redução de escala\" - isto solicitará uma resolução menor do raster de origem.

![image14](images/entries/77861880-17111b00-7218-11ea-95ba-410c97830b93.webp)

Este recurso foi desenvolvido por [Martin Dobias](https://api.github.com/users/wonder-sk)
### Recurso: Adicionar unidade de tamanho percentual para a simbologia de camadas de marcador de imagem raster e preenchimento raster.
De acordo com a [Solicitação de recurso](https://github.com/qgis/QGIS/issues/30057), este patch adiciona um novo valor percentual (do tamanho original da imagem) para unidades de tamanho das camadas de **Marcador de imagem raster** e **Preenchimento raster** (por sugestão de [nirvn](https://github.com/qgis/QGIS/pull/34869#issuecomment-595090465)).

Por exemplo, uma camada contém imagens raster de vários tamanhos e proporções de aspecto:

![image15](images/entries/77845535-6e3fcd00-71d1-11ea-8760-b477e75f7a3a.webp) ![image16](images/entries/77845539-726bea80-71d1-11ea-9512-0a8e6cde7b3c.webp)

Se usarmos valores de **unidade de tamanho** de marcador de imagem raster existente, a camada ficará assim (com um crocodilo normal, mas uma girafa enorme):

![image17](images/entries/77846711-bfec5580-71d9-11ea-9afe-a52af9b2784e.webp)

ou assim (com uma girafa normal, mas um crocodilo minúsculo):

![image18](images/entries/77846764-1eb1cf00-71da-11ea-9d6d-f468708ea726.webp)

O novo valor de **percentual** de unidades de tamanho tem como objetivo corrigir este problema.

Ambos os testes unitários \"qgis_rasterfilltest\" e \"qgis_rastermarkertest\" foram reescritos com um conjunto de novas imagens de controle para testar o valor de **percentual** proposto para unidades de tamanho.

Este recurso foi desenvolvido por [beketata](https://api.github.com/users/beketata)
### Recurso: Adicionar propriedade definida por dados à família/estilo de fonte para marcadores de fonte
Propriedades definidas por dados foram adicionadas para a família de fontes dos marcadores de fonte e para as novas propriedades de estilo de fonte. Isso pode ser útil em vários cenários, incluindo contextos multilíngues onde uma propriedade definida por dados pode evitar a duplicação de conjuntos de dados.

![image19](images/entries/1ded1a8bbec9eeebafad96b7616e963847961e14.webp)

Este recurso foi financiado por iMHere Asia

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Recurso: Nova configuração de estilo de fonte para marcadores de fonte
Com esta nova configuração de estilo de fonte, os usuários podem escolher estilos não padrão de famílias de fontes que antes não estavam disponíveis.

![image20](images/entries/e387c3745d49a36116908dffc1126befae7d1b1f.webp)

Este recurso foi financiado por iMHere Asia

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Rótulo
### Recurso: Respeitar cores HTML em rótulos
Quando ativada, esta opção tratará o conteúdo dos rótulos como HTML, e quaisquer opções de formatação HTML RELACIONADAS À COR DE PRIMANO PLANO serão respeitadas no rótulo renderizado.

Nota: APENAS AS TAGS DE COR HTML SÃO RESPEITADAS. Isto NÃO é um bug; este recurso foi projetado como um \"teste de águas\" com a formatação HTML em rótulos e, portanto, apenas as opções de formatação que não alteram a forma da fonte foram consideradas.

Como ponto positivo, funciona corretamente com TODAS as outras configurações de rótulo, incluindo sombras, caixas delimitadoras (buffers), rótulos curvos, etc!

Agora algumas belas imagens:

![image21](images/entries/81377287-84359b80-9148-11ea-95f4-9d7917d62cf9.webp)

![image22](images/entries/81377294-88fa4f80-9148-11ea-9036-2a597b064bbc.webp)

Este recurso foi financiado por [geoProRegio AG](http://www.geoproregio.ch)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Posicionamento automático de rótulos fora de polígonos
Este recurso adiciona a capacidade de posicionar automaticamente rótulos fora de feições de polígono.

Isso é exposto de várias maneiras:
1. Um novo modo de posicionamento que sempre posiciona os rótulos de polígono para a camada fora das feições: ![image23](images/entries/80680381-faf7e680-8b01-11ea-8612-b0f543bfd943.webp) ![image24](images/entries/80680391-00553100-8b02-11ea-8e56-21b57964f765.webp)
2. Ao usar outros modos de posicionamento de polígonos, uma nova caixa de seleção \"Permitir posicionar rótulos fora dos polígonos\" pode ser marcada para permitir que os rótulos sejam posicionados do lado de fora quando não for possível posicioná-los dentro do polígono: ![image25](images/entries/80680478-30043900-8b02-11ea-8bd5-3325fc0a5021.webp) ![image26](images/entries/80680488-37c3dd80-8b02-11ea-98bb-e0882e6ab9ab.webp)

A caixa de seleção \"permitir posicionamento de rótulos fora\" pode ser definida por dados, permitindo que os usuários permitam rótulos externos, evitem rótulos externos ou forcem rótulos externos feição por feição.

O algoritmo de posicionamento é baseado em uma modificação de Rylov & Reimer (2016) \"*A practical algorithm for the external annotation of area features*\". Embora Rylov & Reimer proponham uma abordagem baseada em varredura horizontal para a seleção de pontos de rótulos candidatos, na prática descobri que isso entrega resultados inferiores (e é mais lento) do que apenas percorrer o anel externo do polígono e gerar pontos candidatos a intervalos regulares (especialmente para polígonos estreitos e quase horizontais).

Como mostrado na captura de tela das ilhas acima, o modo de posicionamento externo funciona conforme o esperado com o modo de alinhamento multilinha \"Seguir o posicionamento do rótulo\".

Este recurso foi financiado pelo [grupo de usuários suíços do QGIS](https://www.qgis.ch/)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Camada de mosaico vetorial - parte 4 (rotulagem)
Trabalho contínuo na implementação da camada de mosaico vetorial.

Isso adiciona suporte a rotulagem para camadas de mosaicos vetoriais. Até agora, isso está funcionando apenas no qgis_core\... o suporte à GUI virá em seguida. A rotulagem usa os mesmos conceitos que a renderização de mosaicos vetoriais: temos uma lista de estilos de rotulagem, cada um definido pelo nome da subcamada, tipo de geometria, expressão de filtro, intervalo de zoom e, é claro, configuração do estilo do rótulo (QgsPalLayerSettings).

Observe que há um \"problema do ovo e da galinha\" com a rotulagem: Para mosaicos vetoriais, criamos QgsFields para uma subcamada com base nos campos solicitados pelo renderizador e pela rotulagem, mas com a rotulagem era impossível obter os campos necessários se eles já não estivessem disponíveis no contexto da expressão (daí algumas pequenas adições a QgsProperty, QgsPropertyCollection, QgsPalLayerSettings para poder obter nomes de campos necessários sem preparar expressões internas ao mesmo tempo).

![image27](images/entries/78723460-bf676380-792b-11ea-9cab-a6732e20033a.webp)

Um exemplo de como definir a rotulagem acima no console Python:

    s = QgsVectorTileBasicLabelingStyle()
    s.setLayerName("place")
    s.setGeometryType(QgsWkbTypes.PointGeometry)
    s.setFilterExpression("rank = 1 AND class = 'country'")
    ls=QgsPalLayerSettings()
    ls.drawLabels=True
    ls.fieldName="name"
    ls.placement = QgsPalLayerSettings.OverPoint s.setLabelSettings(ls)
    labeling = QgsVectorTileBasicLabeling()
    labeling.setStyles([s])
    iface.activeLayer().setLabeling(labeling)
    
Este recurso foi financiado por [Vários financiadores](https://www.lutraconsulting.co.uk/blog/2020/04/02/vectortiles-donors/)

Este recurso foi desenvolvido por [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Recurso: Adicionar controle sobre o ponto de ancoragem para chamada em rótulo
Isso dá aos usuários controle sobre onde uma linha de chamada deve se juntar ao texto do rótulo (anteriormente, você só tinha controle sobre onde a linha de chamada se juntaria à geometria da feição correspondente).

As escolhas incluem:
- Ponto mais próximo (comportamento anterior)
- Centróide do rótulo
- Cantos fixos: Superior esquerdo/superior direito/inferior esquerdo/inferior direito/etc

O controle definido por dados sobre a âncora do rótulo também é possível.

Ajuda a corrigir algumas imperfeições nas linhas de chamada!

Resultado anterior (modo de ponto mais próximo):

![image28](images/entries/76173692-5a660400-61ed-11ea-87dd-74a4db5cf0ce.webp)

Com o novo posicionamento de \"centróide\":

![image29](images/entries/76173706-6d78d400-61ed-11ea-89c1-ce4e2477dfef.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Malha
### Recurso: Usar apenas o grupo de conjuntos de dados especificado
Esse recurso permite que o usuário escolha os grupos de conjuntos de dados que são usados. Isso pode ser feito no diálogo de propriedades da camada de malha na aba fonte.

Uma nova visualização em árvore exibe todos os grupos de conjuntos de dados disponíveis do provedor de dados. Os grupos de conjuntos de dados podem ser marcados/desmarcados e renomeados.

Este elemento também fornece botões para carregar grupos de conjuntos de dados extras de arquivos, para expandir/colapsar a árvore, para marcar/desmarcar todos os itens e para redefinir os padrões do provedor (por enquanto, apenas o nome original).

Apenas o grupo de conjuntos de dados marcado será exibido no elemento de conjunto de dados ativo nas configurações do renderizador.

![image30](images/entries/81516813-3a46e400-9307-11ea-9621-a27d5a8c86f2.gif)

Este recurso foi financiado por [Deltares](https://www.deltares.nl/en/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Configurações de cores escalares dependendo da classificação
Com este recurso, o MDAL lê valores escalares classificados no conjunto de dados. Quando os valores são classificados, as configurações padrão de renderização escalar têm o sombreador de gradiente de cores e as etiquetas definidas de acordo com os valores classificados.

![image31](images/entries/81480226-42fbc500-91f6-11ea-91fd-3d430693d551.webp)

Este recurso foi financiado por [Deltares](https://www.deltares.nl/en/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Aderir em elementos de malha
Adiciona um método à API para aderir em elementos de malha.

O método retorna a posição do ponto aderido no elemento de malha mais próximo:
- Para um vértice, a posição aderida é a posição do vértice
- Para uma aresta, a posição aderida é o ponto projetado na aresta, ou a extremidade da aresta se estiver fora da aresta
- Para uma face, a posição aderida é o centróide da face

A posição retornada está em coordenadas do mapa.

![image32](images/entries/f11b278c71fecee8445ff29077bfddef543b564d.gif)

Este recurso foi financiado por [Deltares](https://www.deltares.nl/en/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Variação de largura/cor de malha 1D
Este recurso fornece uma nova maneira de renderizar uma malha 1D com larguras de aresta que podem variar dependendo do valor. Portanto, agora, a largura e a cor variam dependendo do valor nas arestas ou nos vértices.

O usuário pode definir o valor mín/máx e a largura mín/máx para configurar a renderização.

Para a cor, o usuário pode definir um sombreador de gradiente de cores (como para malha 2D e raster).

Para esta nova renderização, novas classes genéricas são introduzidas e podem ser usadas fora da infraestrutura de malha.

![image33](images/entries/80013358-bb475400-849c-11ea-95c8-71b04382a927.gif)

Este recurso foi financiado por [Deltares](https://www.deltares.nl/en/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Suporte para múltiplas malhas (desde o MDAL 0.5.91)
Além de atualizar para o MDAL 0.5.91, este recurso permite que várias malhas sejam carregadas de um único arquivo.

O arquivo é analisado sintaticamente e um diálogo de subcamada é lançado usando a mesma lógica de camadas vetoriais ou raster.

![image34](images/entries/78789841-b1413380-797b-11ea-9c7b-f31cb9756809.gif)

Este recurso foi financiado por [Deltares](https://www.deltares.nl/en/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Conectar a camada de malha à infraestrutura temporal do QGIS
![image35](images/entries/77872855-31e29000-7216-11ea-80fb-82e351dbb4a2.gif)
#### Tratamento de tempo na camada de malha
O tempo em uma camada de malha é definido por:
- Um tempo de referência fornecido pelos dados, pelo projeto ou pelo usuário
- Cada conjunto de dados é associado a tempos relativos
- A extensão temporal é definida pelo primeiro tempo e pelo último tempo de todos os conjuntos de dados

```
    Reference time :          AT
    Dataset 1 time            o---RT------RT-----RT-----------RT
    Dataset 2 time            o-------RT------RT--------RT
    Dataset 3 time            o--------------------------RT-------RT------RT
    Time extent of layer      o----<---------------------------------------->

    -  AT : absolute time (QDateTime)
    -  RT : relative time (qint64)
```
A classe **QgsMeshDataprovidertemporalCapabilities** armazena o tempo de referência fornecido pelos dados e todos os tempos relativos do conjunto de dados. Esta classe tem a capacidade de retornar o índice do conjunto de dados a partir de um índice de grupo de conjuntos de dados e um tempo relativo desde o tempo de referência. O tempo de referência (que pode ser diferente do tempo de referência do provedor) e a extensão temporal absoluta são armazenados na classe **QgsMeshTemporalProperties**

As configurações temporais no elemento de propriedades são apenas o tempo de referência e a unidade de tempo do provedor: ![image36](images/entries/77871643-bf23e580-7212-11ea-9b92-82c906c19c22.webp)

O tempo de referência padrão da camada é definido por (ordenado por prioridade):
- A partir do provedor de dados se definido nos dados
- A partir do projeto se definido
- A partir da data atual com hora 00h00

O usuário pode alterá-lo se desejar.
#### Princípio de renderização
Os renderizadores 2D e 3D acessam o índice ativo do conjunto de dados da camada com o intervalo de tempo armazenado em `QgsContextRenderer` e `Qgs3DMapSettings`: O tempo relativo é calculado como a diferença entre o intervalo de tempo de `QgsContextRenderer` e o tempo de referência armazenado por `QgsMeshTemporalProperties`. O índice do conjunto de dados vem de `QgsMeshDataproviderTemporalCapabilities`, que mapeia o tempo relativo com o índice do conjunto de dados.

Os dados são trazidos do provedor com o índice do conjunto de dados.
#### Conjunto de dados estático
Também há a opção de definir um conjunto de dados estático, ou seja, escolher um conjunto de dados que será renderizado independentemente do controlador de tempo do QGIS. Para fazer isso, o usuário pode marcar a caixa de seleção na parte inferior da página temporal do elemento de propriedades: ![image37](images/entries/77871772-20e44f80-7213-11ea-8988-a51ec78c1320.webp) Por enquanto, como era mais simples de implementar e permite que o conjunto de dados necessário seja escolhido diretamente, o usuário pode escolher independentemente o conjunto de dados escalar e o conjunto de dados vetorial a partir de caixas de combinação com o tempo associado para cada conjunto de dados (tempo relativo para dados sem tempo de referência). Se necessário, um tempo único poderia ser implementado, mas isso poderia levar a resultados inconsistentes com conjuntos de dados não síncronos. As configurações do conjunto de dados estático estão na página temporal, mas podem ser facilmente colocadas na página de origem, se desejado.

Este recurso foi financiado por [Lutra Consulting](https://www.lutraconsulting.co.uk)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Amostragem de valores de vértices para valores de faces
A amostragem está disponível para conjuntos de dados definidos em faces, p.ex., o valor nos vértices é calculado a partir dos valores nas faces.

Este recurso implementa amostragem de valores em vértices para valores em faces usando o método de média dos vizinhos.

O método padrão é definido como "nenhum" para amostragem de vértices para faces e como "média dos vizinhos" para amostragem de faces para vértices. Então a renderização padrão é sempre suave. ![image38](images/entries/77320848-acc41c00-6ce7-11ea-85af-2bff553ecbb5.gif)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Colorindo o conjunto de dados vetoriais da malha com shader de gradiente de cores
Este recurso permite ao usuário colorir o conjunto de dados vetoriais da camada de malha (seta, linhas de fluxo, rastros) com o shader de gradiente de cores, dependendo da magnitude do vetor.

![image39](images/entries/77156534-ed1c6380-6a75-11ea-8b97-a13d3ea27ede.webp)

![image40](images/entries/77156669-2c4ab480-6a76-11ea-9209-d0144fbfc3f0.webp)

![image41](images/entries/77156736-5bf9bc80-6a76-11ea-827b-bb55ce52b814.webp)

Este recurso foi financiado por [Deltares](https://www.deltares.nl/en/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Salvar estilo para camada de malha
Este recurso adiciona a opção de salvar um estilo de camada de malha em um arquivo qml, conforme utilizado para camadas vetoriais e raster.

O recurso também refatora o estilo do menu de propriedades das camadas raster e vetoriais. ![image42](images/entries/76421493-1fdda200-637a-11ea-9e4b-71a596b18dd9.webp)

Este recurso foi financiado por [Artelia Group](https://www.arteliagroup.com/en)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Renderizador de Malha 1D
Atualização para [MDAL 0.5.90](https://github.com/lutraconsulting/MDAL/releases/tag/0.5.90)

Implementação inicial do [Suporte a elementos 1D em camadas de malha](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/164)

Malhas 1D consistem em vértices e arestas. Uma aresta conecta dois vértices e pode ter dados atribuídos (escalares ou vetoriais) nela. A rede de malha 1D pode, por exemplo, ser usada para modelar um sistema de drenagem urbana.

Também há novas opções para exibir malha 1D (arestas) na aba de moldura da malha ![image43](images/entries/75885078-2aea7c80-5e26-11ea-8435-eef74afce7b7.webp)

Também para dados em malha 1D (arestas ou vértices) existem novas opções na aba de contornos

![image44](images/entries/75885122-3b9af280-5e26-11ea-96a3-f4a4e48c040e.webp)

Observe que nem toda a funcionalidade disponível para malhas 2D está disponível, notadamente
- Suporte à Calculadora de malha para malhas 1D
- Renderização 3D de malhas 1D
- Identificar e plotar no Crayfish (será adicionado posteriormente no seguinte PR)

Algumas funções não são necessárias para malhas 1D, especialmente
- Exportação de contornos de malha

Este recurso foi desenvolvido por [Peter Petrik](https://api.github.com/users/PeterPetrik)
### Recurso: Simplificação de malha
Como uma camada de malha pode ter milhões de triângulos, a renderização pode ser muito lenta, especialmente porque todos os triângulos são exibidos na vista mesmo quando são pequenos demais para serem vistos.

Para essas situações, este recurso fornece uma opção para simplificar a malha. A simplificação leva a uma ou mais malhas simplificadas que representam níveis de detalhe. Ao renderizar a malha, o nível de detalhe apropriado é escolhido para fornecer uma renderização adequada dependendo da vista.

Uma nova aba no elemento de propriedades da camada de malha permite que o usuário altere as configurações:
- O fator de redução é usado para simplificar uma malha; o número de triângulos para cada nível de detalhe é aproximadamente igual ao número de triângulos do nível de detalhe anterior, dividido pelo fator de redução
- Resolução máxima da malha: este é o tamanho médio (em pixels) dos triângulos que podem ser exibidos; se o tamanho médio da malha for menor que este valor, uma malha com um nível de detalhe inferior é exibida, ex.: uma malha com um tamanho médio ligeiramente maior que a resolução máxima da malha.

![image45](images/entries/74750757-9e936380-5242-11ea-98cf-a0e3e6694831.webp)

Este recurso permite acelerar a renderização conforme mostrado nestas tabelas (resultado em milissegundos): ![image46](images/entries/74750903-d69aa680-5242-11ea-9be3-0af7b2beacaf.webp)

GIF de Demonstração Antes: ![image47](images/entries/74751034-0cd82600-5243-11ea-8a02-de78a337f299.gif)

Depois: ![image48](images/entries/74751042-12357080-5243-11ea-80cb-2a3217d03a78.gif)

Este recurso foi financiado por [BMT](https://www.bmt.org/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
## Feições 3D
### Recurso: Setas para renderização de conjunto de dados de camada de malha 3D
Este recurso adiciona uma opção para exibir setas em uma entidade 3D de conjunto de dados de camada de malha, dependendo do conjunto de dados vetoriais.

O conjunto de dados usado para renderizar setas é o escolhido para renderizar vetores na renderização 2D.

Da mesma forma, a cor das setas é definida nas configurações de renderização 2D para o conjunto de dados vetoriais.

Nas configurações 3D, o usuário pode definir o espaçamento das setas e se o tamanho é fixo ou dimensionado com base na magnitude.

Esta configuração de espaçamento também define o tamanho máximo das setas, pois as setas não podem se sobrepor. ![image49](images/entries/76225819-6a80e200-61f3-11ea-88da-43e70c358530.webp)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
## Layouts de Impressão
### Recurso: Configurações temporais para itens de mapa de layout
Este recurso adiciona uma seção recolhível ao elemento de item de mapa do layout que permite aos usuários habilitar e definir um intervalo temporal a ser usado ao renderizar o conteúdo do mapa.

O valor de data e hora de início e término pode ser definido por dados, o que é útil quando usado junto com recursos de atlas.

![image50](images/entries/265d07738c1cec8a398ce5503330a520f98d4526.gif)

Este recurso foi financiado por iMHere Asia

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Recurso: Permitir classificar a tabela de atributos por campo não listado na tabela
Em vez de usar o mesmo modelo de dados para as colunas exibidas e de classificação, agora dois modelos de dados são usados. Eles usam a mesma API / classe base, pois são muito semelhantes.

Este recurso foi desenvolvido por [Denis Rouzaud](https://api.github.com/users/3nids)
### Recurso: Expor o controle sobre o comportamento de divisão da legenda da camada com base camada por camada
Isso permite que os usuários substituam manualmente a configuração padrão da legenda para "dividir camadas" base camada por camada, dando um clique duplo em uma camada no painel de legenda do layout e escolhendo se essa camada:
- Segue a configuração de legenda padrão para divisão
- Pode SEMPRE ser dividida em várias colunas (independentemente da configuração da legenda)

ou
- NUNCA pode ser dividida em várias colunas (independentemente da configuração da legenda)

Patrocinado por SLYR

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Permitir a personalização de símbolos de divisão e subdivisão como distintos do símbolo horizontal de marca de escala
Permite estilizar símbolos de divisão e subdivisão de maneira diferente em comparação com o símbolo de linha horizontal em uma barra de escala com marcas

Patrocinado por SLYR

Constrói sobre o trabalho duro feito por \@agiudiceandrea!

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Permitir a substituição do símbolo padrão para um nó de legenda
Isso permite que os usuários personalizem (opcionalmente) a aparência do símbolo para um nó de legenda, p.ex., para ajustar as cores ou tamanhos dos símbolos para fornecer melhor um símbolo de patch \"representativo\" em comparação com a aparência real dessas feições correspondentes no mapa.

É útil para exagerar larguras de símbolos, ou para ajustar manualmente as cores de símbolos semitransparentes para que as cores representem a aparência real dos símbolos quando renderizados no topo do conteúdo do mapa. Ou para ajustar o intervalo/deslocamento do marcador em linhas de marcadores para que os marcadores fiquem bem espaçados no patch da legenda.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Permitir colocar quebras de coluna manuais nas legendas
Adiciona a opção ao configurar um item de legenda para colocar uma quebra de coluna antes do item, fazendo com que ele seja colocado em uma nova coluna.

Isso permite o controle do usuário sobre o conteúdo da coluna, para casos em que a geração automática de colunas não resulta nos resultados desejados.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionar subdivisões em segmentos direitos da barra de escala de marcas
Adiciona a capacidade de criar subdivisões para segmentos incluídos na parte direita da barra de escala de marcas.

Marcas de linha para cima ![image51](images/entries/80860629-47116b00-8c69-11ea-83d8-61f27cb77e68.webp)

Marcas de linha no meio ![image52](images/entries/80860663-6c9e7480-8c69-11ea-94a3-8d0e8544867d.webp)

Marcas de linha para baixo ![image53](images/entries/80860675-7b852700-8c69-11ea-984d-584eff1e3c95.webp)

Propriedades do item da barra de escala - Grupo de segmentos ![image54](images/entries/81009703-653bbe80-8e55-11ea-9286-4850b32edb23.webp)

O comportamento relacionado aos segmentos no lado esquerdo da barra de escala permanece inalterado.

Este recurso foi desenvolvido por [Andrea Giudiceandrea](https://api.github.com/users/agiudiceandrea)
### Recurso: Permitir a substituição do tamanho do patch de legenda com base em cada item
Permite que os usuários substituam o tamanho do patch de símbolo para nós de legenda individuais, dando um clique duplo no nó

A largura e a altura podem ser substituídas individualmente, com o nó retornando à largura ou altura padrão quando a substituição não estiver definida.

Patrocinado por SLYR ![image55](images/entries/80325577-0edce780-8879-11ea-82bd-8f323a4c68ab.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Permitir o controle sobre o espaçamento horizontal antes de grupos/subgrupos/símbolos de legenda
Fornece flexibilidade para permitir o aninhamento de grupos/subgrupos/símbolos de legenda e um controle muito maior sobre o posicionamento dos itens da legenda.

Patrocinado por SLYR

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Gerenciar formas de patch de legenda através do gerenciador de estilos
Esta atualização finaliza o trabalho recente de personalização da forma do patch de legenda, adicionando suporte para formas de patch de legenda personalizadas no gerenciador de estilos!

Agora só precisamos de um conjunto realmente agradável de formas de patch padrão para enviar!!

![image56](images/entries/79927419-0c4a4e80-8483-11ea-9b87-7ed8b393d349.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Permitir a configuração de formas de patch de legenda dando um clique duplo nos itens de legenda
Permite que os usuários definam formas de patch de legenda personalizadas para itens inserindo uma string WKT que representa a geometria do patch.

Patrocinado por SLYR

![image57](images/entries/79714030-ea31be80-8312-11ea-8b6f-f40e3eea04b1.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Suportar a colagem de imagens diretamente em layouts
Incorpora a imagem colada no layout.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Permitir que itens marcadores sincronizem a rotação com os mapas
Isso permite a criação de setas norte a partir de símbolos de marcadores, expondo as mesmas opções que existem para itens de imagem que atuam como setas norte.

Quando um marcador atua como uma seta norte, a rotação do mapa é ADICIONADA a qualquer rotação de símbolo de marcador existente (p.ex., se você tiver que rotacionar o marcador de triângulo em 90% para fazê-lo apontar diretamente para cima, ele ainda funcionará perfeitamente no modo de seta norte!)

![image58](images/entries/78468312-2c2b0400-775a-11ea-926e-2acf7ec15aa4.webp)

Patrocinado por SLYR

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Novo tipo de item para símbolos de marcadores
Permite que símbolos de marcadores sejam colocados diretamente em layouts, p.ex., para colocar marcadores manualmente sobre um item de mapa ou para a criação de legendas personalizadas avançadas.

Anteriormente, você tinha que recorrer a gambiarras para dar suporte a isso, p.ex., desenhando retângulos usando símbolos de preenchimento de centróide. É muito melhor ter um tipo de item dedicado para isso, permitindo opções de personalização mais específicas (em breve!)

Patrocinado por SLYR

![image59](images/entries/78419618-c885d580-768a-11ea-959a-8459e19e05df.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionar importação de conteúdo da área de transferência para itens de tabela fixa
Um novo recurso de importação de conteúdo da área de transferência foi adicionado ao editor de tabela do QGIS para permitir a edição e criação mais rápida de itens de tabela fixa de layout.

![image60](images/entries/e7f2b64e48b0726bc03e2d4fa9424feabde1808d.gif)

Este recurso foi financiado por iMHere Asia

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Recurso: Adicionar o estilo "fração" ao formatador numérico
Este estilo representa números decimais como frações comuns, p.ex., \"3/4\" em vez de 0,75.

As opções incluem o uso de caracteres sobrescritos e subscritos Unicode para uma tipografia mais refinada, p.ex. ¹⁷/₂₃ (este é o modo padrão; desativar esta opção usa o formato \"17/23\"). Também existe uma opção para usar caracteres unicode dedicados para frações específicas (onde um caractere unicode existe), p.ex. ½ ou ¾.

Em última análise, isso permite a criação de barras de escala com representações fracionárias de distâncias, p.ex., 0 \-\-\-\-- ½ \-\-\-\-- 1 km (em vez de 0 \-\-\-\-\-- 0,5 \-\-\-\-\-- 1km)

Patrocinado por SLYR

![image61](images/entries/77267662-0c71f580-6cef-11ea-9956-917e1d6ef496.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionar estilos de barra de escala \"linha escalonada\" e \"vazia\"
Adiciona dois novos estilos de barra de escala (que estão disponíveis no ArcMap, mas anteriormente eram impossíveis de reproduzir no QGIS)

Estilo de linha escalonada:

![image62](images/entries/77247015-c1b59680-6c78-11ea-92a9-7bbb2ba8638a.webp)

Estilo vazio (também conhecido como \"sul-africano\"):

![image63](images/entries/77247024-dc880b00-6c78-11ea-827a-344645cec248.webp)

Patrocinado por SLYR

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: permitir que o estilo da linha da barra de escala seja definido usando símbolos de linha QGIS padrão
Em vez das configurações anteriores de cor/largura/estilos de término da linha da barra de escala, agora expomos a opção como um símbolo de linha completo para uma estilização mais avançada.

Também algumas limpezas de código.

Patrocinado por SLYR

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Retrabalhar a interface do usuário e o comportamento do item de imagem
Adiciona uma escolha explícita entre fontes de imagem SVG ou raster, o que nos permite limpar o painel de configuração para imagens de layout ocultando opções que não se aplicam a uma determinada fonte de imagem. Também nos permite:
- Reutilizar o elemento de árvore de seleção SVG padrão, que carrega imagens em segundo plano
- Usa a edição de linha padrão de seleção de imagem e SVG, o que permite o arrastar e soltar de imagens e expõe opções para incorporar imagens e vincular a fontes online

Em última análise, isso é motivado pelo desejo de permitir que os usuários incorporem imagens em layouts e modelos de layout

Patrocinado por SLYR

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Tornar o SRC controlável por uma variável
Isso torna o SRC do mapa controlável por uma variável.

![image64](images/entries/74844265-348ac500-52fb-11ea-9198-78f4f9022ac1.webp)

Relacionado a #34547

Este recurso foi desenvolvido por [Alex](https://api.github.com/users/roya0045)
## Expressões
### Recurso: Novas expressões
- `ascii`
- `make_interval` Permite a construção direta de valores de intervalo a partir de valores de anos/meses/semanas/dias/horas/minutos/segundos, sem a necessidade de construir primeiro uma representação em string do intervalo
- `maptip`
- `layer_property('distance_units')`
- `display_expression`
- `eval_template`
- `make_date`
- `make_time`
- `make_datetime`
- `close_line`
- `is_multipart`
- mínimo e máximo de Z e M da geometria
- `@frame_number`
- `@frame_rate`
- `@frame_duration`
- `@map_start_time` Início do intervalo de tempo temporal do mapa (como um valor de data e hora)
- `@map_end_time` Fim do intervalo de tempo temporal do mapa (como um valor de data e hora)
- `@map_interval:` Duração do intervalo de tempo temporal do mapa (como um valor de intervalo)
- `@animation_start_time`
- `@animation_end_time`

Este recurso foi desenvolvido por Etienne Trimaille, Jan Caha, Julien Monticolo, Nyall Dawson
### Recurso: Navegador de feições para pré-visualização no construtor de expressões
Isso adiciona um navegador de feições ao construtor de expressões para que seja possível navegar pelas feições e ver o resultado da expressão ![image65](images/entries/80604352-e6e4b400-8a31-11ea-8f3b-8c864e124c78.webp)

Um novo elemento é adicionado: `QgsFeaturePickerWidget`. Por enquanto, é uma caixa combinada simples (mas herda o elemento para que possamos adicionar um botão de seletor de mapa posteriormente). Ele se comporta da mesma forma que o widget na caixa de referência de relação (uma caixa combinada editável).

Ele se baseia no mesmo modelo base (`QgsFeatureFilterModel`). Uma nova classe abstrata `QgsFeaturePickerModelBase` reagrupa a lógica, e o novo modelo é chamado de `QgsFeaturePickerModel`. Basicamente, o `QgsFeaturePickerModel` usa o identificador da feição para identificar as feições, enquanto o `QgsFeatureFilterModel` usa uma lista de atributos (as chaves estrangeiras de uma relação). Isso despolui um pouco o modelo anterior, que era bastante... poluído.

Como nota lateral, tentei usar templates para `QgsFeaturePickerModelBase`, mas como templates não podem ser misturados com Q_OBJECT, as alternativas pareciam deixar o código menos legível.

Testes foram adicionados.

Patrocinado pelo **Grupo de Usuários Suíços do QGIS**!

Este recurso foi desenvolvido por [Denis Rouzaud](https://api.github.com/users/3nids)
### Recurso: Capacidade de remover funções personalizadas
Adiciona um botão de remoção à aba Editor de Funções no diálogo do Construtor de Expressões para permitir a remoção de funções de usuário do QGIS sem precisar navegar até o diretório do perfil do usuário.

Este recurso foi desenvolvido por [Alexander Bruy](https://api.github.com/users/alexbruy)
### Recurso: Adicionar capacidade de editar, importar e exportar expressões de usuário
Um novo botão é adicionado para permitir a edição de expressões salvas. Ele fica ativo apenas quando uma expressão de usuário é selecionada na árvore de expressões. Quando pressionado, abre uma janela que permite editar a expressão de usuário selecionada no momento. Alterar a etiqueta da expressão cria uma cópia da atualmente existente. [Demonstração](https://imgur.com/w3UEOoR)

**Importar/Exportar**

Um novo botão com um menu é adicionado, permitindo a importação/exportação de expressões de usuário para/de um arquivo JSON. Clicar em qualquer uma das entradas do menu abre um diálogo de seletor de arquivo para a origem/destino do arquivo JSON de expressões. No caso de conflitos de etiquetas, um diálogo adicional pergunta como prosseguir - sobrescrever ou ignorar a expressão atual. [Demonstração de Importação/Exportação](https://imgur.com/0eiaFfu)

Este recurso foi desenvolvido por [Ivan Ivanov](https://api.github.com/users/suricactus)
## Digitalização
### Recurso: Modo dedicado para evitar interseção/sobreposição de geometria
Esta versão do QGIS vem com uma nova configuração de modo dedicado para evitar interseção/sobreposição de geometria ao digitalizar feições.

| Os três modos disponíveis são:

|

Permitir interseções/sobreposições

|

Evitar interseções/sobreposições na camada ativa

|

Evitar interseções/sobreposições na lista de camadas definida pelo usuário.

|

A lista de camadas do terceiro modo é configurada pelo usuário por meio dos widgets de configuração avançada de aderência (snapping).

![image66](images/entries/caa646295d6f1cf6297864810637e9f8ceddc102.webp)

Recurso: Novos modos de snapping: Centroide e meio de um segmento (ponto médio)

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Este recurso visa melhorar os [modos de snapping no QGIS](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/107) aproximando-se da experiência de ferramentas CAD.
Este recurso visa aprimorar os [modos de aderência (snapping) no QGIS](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/107), aproximando-os da experiência de ferramentas CAD.

Ele adiciona dois novos modos: aderência ao centro de uma geometria (centroide) e ao meio de um segmento.

Para permitir a seleção desses novos modos, vários modos de aderência podem ser selecionados ao mesmo tempo.

![image67](images/entries/71798125-35201280-3051-11ea-959d-a5897ca3391a.webp)

A ordem de preferência para a aderência é a seguinte: - Vértice, Interseção - Meio - Centróide - Borda - Área

![image68](images/entries/71799417-7e726100-3055-11ea-8e07-3792dbc741c2.gif)

Este recurso foi desenvolvido por [lbartoletti](https://api.github.com/users/lbartoletti)

Este recurso foi desenvolvido por [lbartoletti](https://api.github.com/users/lbartoletti)
### Recurso: Aderência à feição atualmente digitalizada
A aderência agora também suporta a aderência à feição que está sendo digitalizada no momento. Esta opção é ativada/desativada por um novo botão na barra de ferramentas de aderência.

Isso habilita algumas capacidades de edição estilo CAD muito úteis, como fechar feições em um ângulo de 90° ou alinhar precisamente segmentos dentro de uma feição. É muito eficiente uma vez que você se acostuma a usar o atalho alt+a para travar o ângulo.

![image69](images/entries/81065380-a37bc100-8edb-11ea-8aed-6fd52d843a26.gif)

Este recurso foi financiado por Kanton Solothurn e Land Vorarlberg

Este recurso foi desenvolvido por [Olivier Dalang](https://api.github.com/users/olivierdalang)
### Recurso: A ferramenta de rastreamento agora suporta geometrias curvas
A ferramenta de rastreamento agora cria geometrias curvas ao trabalhar em uma camada que suporte geometrias curvas.

![image70](images/entries/79769829-e3b04080-832c-11ea-9029-981e3a3ecf1b.gif)

O suporte ainda é experimental, portanto este recurso deve ser ativado nas opções de digitalização.

Este recurso foi financiado por ecoptima e Planteam

Este recurso foi desenvolvido por [Olivier Dalang (OPENGIS.ch)](https://api.github.com/users/olivierdalang)
## Formulários e Widgets
### Recurso: Permitir edição de links no elemento de arquivo
Em um formulário, os links agora podem ser editados no elemento de arquivo (quando o elemento não for somente leitura).

![image71](images/entries/81038564-bcb64a80-8ea6-11ea-8289-46340dee9a88.gif)

Patrocinado pelo grupo de usuários suíço do QGIS

Este recurso foi desenvolvido por [Denis Rouzaud](https://api.github.com/users/3nids)
### Recurso: Etiquetas controladas por expressão (aliases)
Este novo recurso permite que etiquetas de formulário (aliases) sejam avaliadas no contexto do formulário.

![image72](images/entries/78998144-46912300-7b48-11ea-9fbf-232d11fbeff6.webp)

![image73](images/entries/78904645-26486200-7a7d-11ea-84b0-b9e96c0c9797.gif)

Este recurso foi financiado por [ARPA Piemonte](http://www.arpa.piemonte.it/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it)
### Recurso: Adicionar descrição ao elemento de relação de valores
Adiciona uma opção para adicionar uma descrição a cada valor em um elemento de relação de valores. A descrição aparecerá como dica de ferramenta

![image74](images/entries/76538031-f195ba80-647e-11ea-9a41-271576e315bc.gif)

![image74](images/entries/76538031-f195ba80-647e-11ea-9a41-271576e315bc.gif)

Este recurso foi desenvolvido por [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Feição: Novo elemento de nome de tabela de banco de dados
Um novo elemento foi adicionado ao QGIS para selecionar uma nova tabela a partir de uma conexão de DB existente:

![image75](images/entries/76504669-70233580-6448-11ea-9194-173ae0d344ce.gif)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Recurso: Obter valores atuais do formulário pai em formulários filhos
Este recurso adiciona a opção de usar valores atuais do formulário \"pai\" em expressões de filtro (por enquanto apenas em elementos de relação de valor: a serem usados em filtros de detalhamento).

Um novo escopo \"parentForm\" foi adicionado, bem como um novo conjunto de funções e variáveis para acessar o pai de dentro de um formulário filho embutido. As novas funções e variáveis foram modeladas com base nos existentes \"current_value\", \"current_feature\", etc.

As novas funções e variáveis também estão disponíveis quando o formulário pai é aberto a partir de uma nova feição (não salva, sem buffer), facilitando a criação de filtros de detalhamento baseados nos valores do pai ao adicionar filhos de um formulário pai não salvo.
### Exemplo
![image76](images/entries/75692656-28f9af80-5ca6-11ea-8dd6-9a4bf454f5b7.gif)
### Novas funções e variáveis
![image77](images/entries/75693398-2ba8d480-5ca7-11ea-8be0-9643f8841c89.webp) ![image78](images/entries/75693402-2cda0180-5ca7-11ea-9d65-f0c00e26180e.webp) ![image79](images/entries/75693404-2d729800-5ca7-11ea-889d-5aa73bc131ce.webp)

Financiado por: **ARPA Piemonte**

Este recurso foi financiado por [ARPA Piemonte](http://www.arpa.piemonte.it/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it)
### Recurso: Elemento de relação: adicionar caixa de seleção para ocultar o botão de salvar edições filhas
Isso é muito útil para formulários embutidos.

Financiado por: **ARPA Piemonte**

![image80](images/entries/75524592-82e04800-5a0e-11ea-9333-461a0d02a1c0.webp)

Este recurso foi financiado por [ARPA Piemonte](http://www.arpa.piemonte.it/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it)
### Recurso: Forçar supressão de pop-up no elemento de relação
Adiciona uma opção à configuração do elemento de relação para suprimir a abertura do pop-up do formulário quando novas feições são adicionadas em um contexto de formulário embutido.

Esta opção substitui a opção de nível de formulário (que ainda pode ser o comportamento desejado quando o formulário é usado como um formulário autônomo).

![image81](images/entries/75249972-9786cb00-57d7-11ea-8100-3426d32831db.webp)

Nota: a etiqueta final é **Forçar ocultar formulário ao adicionar feição**

Este recurso foi financiado por [ARPA Piemonte](http://www.arpa.piemonte.it/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it)
## Camada legenda
### Recurso: Adicionado mover para o fundo no menu de contexto da árvore de camadas
Navegar entre camadas em grandes projetos foi facilitado com *Mover para o topo*, mas ainda era necessário mover manualmente os mapas base para o fundo da lista de camadas, uma tarefa trabalhosa em grandes árvores de camadas. Este recurso adiciona a opção *Mover para o fundo* ao menu de contexto da árvore de camadas, funcionando da mesma forma que o Mover para o topo.

Este recurso foi desenvolvido por [uclaros](https://api.github.com/users/uclaros)
### Recurso: Fazer o botão Adicionar Grupo agir como Agrupar Selecionados se o número de camadas selecionadas for \>= 2
Quando houver mais de uma camada selecionada e o usuário pressionar o botão *Adicionar Grupo*, um novo grupo será criado e as camadas selecionadas serão colocadas nele também! ![image82](images/entries/76710403-f624d200-670f-11ea-9a41-13420c7940e3.gif)

Este recurso foi desenvolvido por [uclaros](https://api.github.com/users/uclaros)
### Recurso: Permitir renomear o tema de mapa atual
Isso adiciona a opção de renomear um tema de mapa a partir do menu suspensivo de temas de mapa.

![image83](images/entries/78195435-e29f9800-747f-11ea-95d2-604be58cf229-1.gif)

Este recurso foi desenvolvido por [Harrissou Sant-anna](https://api.github.com/users/DelazJ)
### Alterna a visibilidade das camadas ou grupos selecionados atualmente usando o botão de espaço: ![image84](images/entries/77874799-cff64a80-7256-11ea-974b-c4084d1e01ae.gif)
Este recurso foi desenvolvido por [Ivan Ivanov](https://github.com/suricactus)

Esta feição foi desenvolvida por [Ivan Ivanov](https://github.com/suricactus)
## Ferramenta de anáilise
### Feição: Registrador de rede - mais funcionalidade
Adiciona algumas ferramentas mais úteis ao registrador de rede:
- Copiar URL
- Copiar requisição como JSON
- Salvar log em arquivo (após um grande aviso aos usuários de que o log pode conter informações confidenciais e deve ser tratado como confidencial)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Ferramenta de registro de rede embutida
Esta ferramenta, que está disponível no novo painel \"ferramentas de desenvolvimento\" F12, é uma porta nativa do complemento de registro de rede de \@rduivenvoorde.

Ela mostra uma lista de requisições de rede em andamento e concluídas, juntamente com uma grande variedade de detalhes úteis, como status de requisição e resposta, cabeçalhos, erros, erros de configuração SSL, tempos limite, status do cache, etc.

Também possui muitos refinamentos e recursos úteis, como a capacidade de filtrar requisições por substrings de URL e status, e você pode clicar com o botão direito nas requisições para abrir a URL em um navegador ou copiá-las como um comando cURL.

Por que queremos isso como uma ferramenta nativa em vez de um complemento? Bem:
- É extremamente útil, por isso é bom tê-lo disponível nativamente
- Ao movê-lo para C++, podemos iniciar o processo de registro muito mais cedo do que um complemento teria a oportunidade de fazer. Isso permite que o log inclua informações adicionais, como requisições disparadas por outros complementos que ocorrem antes de o complemento de registro de rede ter sido carregado (também outras requisições integradas, p.ex. feed de notícias)
- O desempenho tem sido uma luta contínua com o complemento Python. Embora esta seja uma versão quase idêntica (porta 1:1) quanto possível, os problemas de desempenho foram magicamente resolvidos. As classes possuem algumas operações de lista muito intensivas, o que provavelmente é a causa do fraco desempenho no Python.

![image85](images/entries/77712469-95ef3380-701f-11ea-8fec-3eded258b4e9.gif)

Este recurso foi financiado pelo [Serviço Meteorológico do Canadá](https://weather.gc.ca)

Este recurso foi desenvolvido por [Nyall Dawson (para Kartoza)](https://api.github.com/users/nyalldawson)
## Processamento
### Recurso: Coleção de algoritmos de geração de raster aleatório
Com esse recurso, adicionamos uma grande coleção de algoritmos de geração de raster de números aleatórios. Os algoritmos são capazes de gerar rasters aleatórios seguindo distribuições específicas de números aleatórios. As seguintes distribuições estão disponíveis:
1. Criar camada raster aleatória (distribuição binominal)
2. Criar camada raster aleatória (distribuição exponencial)
3. Criar camada raster aleatória (distribuição gama)
4. Criar camada raster aleatória (distribuição binomial negativa)
5. Criar camada raster aleatória (distribuição normal)
6. Criar camada raster aleatória (distribuição poisson)
7. Criar camada raster aleatória (distribuição uniforme)

![image86](images/entries/6304472935d29f8292cf24c7cb0198e95a4de137.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://api.github.com/users/root676)
### Recurso: Camada de mosaico vetorial - parte 8 (gravador no Processamento)
Este recurso adiciona integração do Processamento para gravação de mosaico vetorial. É apenas um wrapper em torno da classe QgsVectorTileWriter existente.

Novos algoritmos na caixa de ferramentas de Processamento:

![image87](images/entries/81117303-224a1b80-8f27-11ea-851d-f4271ce66ed3.webp)

Parâmetros do algoritmo para XYZ:

![image88](images/entries/81117371-4279da80-8f27-11ea-9d8b-bbe1c78d9bf1.webp)

Parâmetros do algoritmo para MBTiles:

![image89](images/entries/81117466-6ccb9800-8f27-11ea-85e7-9c9a1df87920.webp)

Lista de camadas de entrada:

![image90](images/entries/81117708-d6e43d00-8f27-11ea-866a-0c3bdbd97291.webp)

Detalhes da camada de entrada:

![image91](images/entries/81117621-ae5c4300-8f27-11ea-993b-782d7de4a10e.webp)

Este recurso foi financiado pela [Comunidade do QGIS](https://www.lutraconsulting.co.uk/crowdfunding/vectortile-qgis/)

Este recurso foi desenvolvido por [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Recurso: Novo algoritmo de modelador para criar ramificações condicionais
Este algoritmo permite aos usuários configurar múltiplas condições (via expressões do QGIS), que fazem com que sua ramificação correspondente do modelo seja executada ou ignorada, dependendo do resultado da avaliação da expressão.

![image92](images/entries/79409609-b6d4f400-7fe1-11ea-8f7a-f42542f3fbfe.gif)

Este recurso foi financiado por  Andreas Neumann

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Permitir reordenar entradas do modelo
Em vez de forçar uma ordem quase aleatória de entradas para modelos, este recurso expõe uma nova opção \"Reordenar Entradas do Modelo\" no designer de modelos que permite aos usuários controle sobre a ordem exata de entradas a serem mostradas aos usuários para o seu modelo.

Chega de ordenação ilógica, como mostrar a escolha de um campo antes da escolha da camada em que se baseia!

Patrocinado por NaturalGIS

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adiar validação do modelo
Em vez de forçar todos os algoritmos filhos a serem imediatamente válidos e terem todos os parâmetros preenchidos corretamente, este recurso adia a validação do modelo até o tempo de execução ou quando uma nova ação \"Validar modelo\" for acionada.

Uma frustração comum com o designer de modelos do QGIS é que ele força constantemente os modelos a serem válidos, mesmo modelos em andamento. Isso significa que é impossível adicionar um componente a um modelo e preencher apenas parcialmente suas configurações --- você tem que preencher tudo antecipadamente. Se você perceber no meio do processo que precisa fazer uma alteração em outro lugar do seu modelo, é impossível fazê-lo sem cancelar e perder todas as configurações que você já configurou.

Esta alteração faz com que a validação do modelo seja adiada até o tempo de execução. Os modelos podem ser temporariamente inválidos (p.ex. possuir componentes de algoritmo que estão apenas parcialmente configurados). Os valores obrigatórios ausentes agora podem ser preenchidos em um estágio posterior, sem perder nenhuma configuração existente. Se um modelo inválido for executado, o usuário receberá um aviso descritivo informando sobre as alterações que ele precisa fazer para concluir a configuração do modelo.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionado suporte para diferentes tipos de dados raster no algoritmo Criar camada raster constante
Com esse recurso, adicionamos um novo parâmetro avançado **OUTPUT_TYPE** para o algoritmo *Criar camada raster constante*. Através deste parâmetro, agora você pode especificar um tipo de dados de saída para suas camadas raster constantes.
- Byte
- Integer16
- Unsigned Integer16
- Integer32
- Unsigned Integer32
- Float32
- Float64

![image93](images/entries/b7b0b73f7d48104cb49f33ed2d453a70d188cbd6.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://api.github.com/users/root676)
### Recurso: Adicionado algoritmo Arredondar raster
Com este novo algoritmo de processamento, permitimos que o QGIS **arredonde valores de Raster**.

A principal funcionalidade do algoritmo é o arredondamento padrão para cima/mais próximo/para baixo de valores de células de ponto flutuante ou o arredondamento para potências de uma base *n* especificada pelo usuário. O algoritmo pode ser usado com rasters de todos os tipos (mesmo rasters de byte/inteiro ao arredondar para potências de n) e gera o mesmo tipo de dados raster. Um arredondamento de ponto flutuante padrão de um raster de inteiro irá copiá-lo e gerar um aviso.

O exemplo mostra um raster de saída arredondado para múltiplos de 10

![image94](images/entries/650983141141fc954abc96f79e5255e4634c5051.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://api.github.com/users/root676)
### Recurso: Permitir copiar/cortar/colar componentes do modelo
Este recurso permite aos usuários copiar e colar componentes de modelo, tanto dentro do mesmo modelo quanto entre modelos diferentes

![image95](images/entries/78641463-a099aa80-78f4-11ea-8c0b-c6b6b72f0e7d.gif)

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Permitir anexar resultados de processamento a camadas existentes
Ao anexar resultados, os usuários recebem uma escolha no painel de mapeamento de campos para permitir que definam manualmente como os campos são mapeados para os campos da camada de destino:

![image96](images/entries/78631098-b9976100-78de-11ea-8f18-f7c7473e0945.gif)

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Permitir criação de caixas de grupo em modelos
Adiciona as seguintes funções ao designer de modelos:
- A capacidade de personalizar a cor de comentários individuais em um modelo
- Permitir a criação de \"Caixas de Grupo\" em modelos, que são um indicador visual de componentes de modelo logicamente vinculados (p.ex., \'Etapas de Preparação de Dados\', \'Etapas de Cálculo de NDVI\', \... etc). Os usuários podem personalizar a cor e o título das caixas de grupo.
- Permitir navegação direta para caixas de grupo a partir do menu Exibir, auxiliando na navegação de modelos complexos.

![image97](images/entries/78090538-bba87e00-740d-11ea-9476-144163d8f1ca.gif)

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Processamento: mostrar valores de entrada e saída para filhos após executar o modelo através do designer
Uma imagem explica isso melhor! Depois de executar o algoritmo através do designer, agora você vê os valores calculados para as entradas e saídas de cada algoritmo filho:

![image98](images/entries/77991113-5d749000-7366-11ea-986c-652f6e2229e7.webp)

Isso é muito útil para depurar modelos \-- você pode ver uma imagem visual muito mais clara do fluxo de valores através do modelo.

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionar o algoritmo \"Salvar log em arquivo\" para modelos
Este algoritmo salva o conteúdo do log de execução (diretamente até o ponto no modelo em que o algoritmo \'salvar log\' é executado) em um arquivo.

Ele pode ser usado para armazenar automaticamente o log de depuração ao executar modelos para referência posterior e transparência.

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Permitir a execução de algoritmos diretamente em fontes de banco de dados (e outras fontes que não são em disco) sem carregá-las primeiro em projetos
Esta alteração permite aos usuários buscar diretamente fontes de camada que não são baseadas em disco para quaisquer entradas de fonte de feição de processamento. Ela permite que essas entradas sejam obtidas diretamente de camadas postgres, sql server, oracle, wfs, afs, etc., sem precisar carregá-las primeiro em um projeto!

Nós aproveitamos ao máximo o navegador do QGIS para habilitar isso:

![image99](images/entries/77508685-fca50d80-6eb6-11ea-8190-a447847f55d9.gif)

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Expor opções avançadas por fonte de feição para entradas de processamento
Este recurso expõe opções avançadas por fonte de feição, tais como:
- A capacidade de limitar o número de feições lidas da fonte. (Útil no desenvolvimento de modelos; você pode testar facilmente a execução de modelos usando um pequeno subconjunto de uma camada de entrada)
- A capacidade de substituir, com base em cada entrada, a opção global de processamento sobre como manipular geometrias inválidas. Agora você pode deixar com segurança a configuração padrão de processamento na opção conservadora \"Parar a execução do algoritmo quando uma geometria for inválida\", enquanto substitui isso facilmente e de forma temporária para uma entrada específica!

![image100](images/entries/77395930-64dbec80-6dee-11ea-9590-b7fadcd242c1.gif)

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Habilitar o alinhamento à grade para modelos no designer
Esta atualização implementa dois recursos de \"aderência\" no designer de modelos do Processamento:
1. Os usuários podem habilitar uma nova opção \"Habilitar Aderência\" no menu Exibir, o que fará com que todas as operações de movimento ou redimensionamento de componentes se ajustem automaticamente às grades
2. Após selecionar alguns componentes, os usuários podem selecionar Editar -\> Ajustar Componentes Selecionados à Grade para ajustar manualmente apenas esses componentes selecionados.

Além disso, adicionei uma ação útil de \"selecionar tudo\" para selecionar rapidamente todos os componentes em um modelo.

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionar os algoritmos \"filtrar por tipo de geometria\" e \"filtrar por tipo de camada\" ao processamento
Esta atualização adiciona dois novos algoritmos ao processamento:
- \"Filtrar por tipo de geometria\": Este algoritmo filtra feições pelo seu tipo de geometria. As feições recebidas serão direcionadas para saídas diferentes com base em terem geometria de ponto, linha ou polígono. Ele permite a criação de modelos que respondem a diferentes tipos de geometria de camada de entrada aplicando uma lógica diferente dependendo do tipo de geometria de entrada.
- \"Filtrar por tipo de camada\": Este algoritmo permite a ramificação condicional de modelos com base em um tipo de camada de entrada. Por exemplo, ele permite que um modelo se adapte ao tipo real de camada de uma entrada genérica de parâmetro \"camada de mapa\" e decida qual ramificação do modelo executar como resultado.

Ele também adiciona a API necessária para permitir que os algoritmos \"pode\" ramificações de modelos com base em seus resultados calculados. Por exemplo, um modelo que retorne a nova flag *FlagPruneModelBranchesBasedOnAlgorithmResults* fará com que quaisquer partes restantes do modelo que dependam das saídas desse algoritmo sejam inteiramente ignoradas SE o algoritmo não retornar essa saída específica. (Este é um componente pré-requisito para um futuro algoritmo genérico de \"ramificação condicional por expressão\", e também usado por \"filtrar por tipo de camada\" para controlar o fluxo do modelo com base no tipo de camada de entrada)

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: O algoritmo \"Remover Geometrias Nulas\" também pode remover geometrias VAZIAS
Geometrias vazias não contêm coordenadas. Portanto, assim como geometrias *nulas*, geometrias vazias não são dados espaciais em sentido estrito. Para facilitar a limpeza de uma camada vetorial pelos usuários, o algoritmo *Remover Geometrias Nulas* agora possui a opção \"**Remover também geometrias vazias**\".

![image101](images/entries/76703713-81b34a00-66a1-11ea-9818-ebf771885206.webp)

Este recurso foi financiado por [SwissTierras Colombia](https://swisstierrascolombia.com/)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
### Recurso: Adicionar manipulação de seleção múltipla ao designer de modelos, redimensionamento interativo
Adiciona:
- A capacidade de selecionar vários itens de uma vez no designer de modelos
- A capacidade de redimensionar itens individuais ou múltiplos
- A capacidade de excluir vários itens selecionados
- Interação aprimorada com a \"ferramenta\" do designer de modelos, seguindo a abordagem do designer de leiaute (p.ex., alt + espaço = modo de arrastar zoom, e ferramentas de seleção seguem suas contrapartes em leiautes, de modo que shift+seleção adiciona à seleção, ctrl+seleção remove, etc.)
- Os itens selecionados podem ser movidos pelas teclas de cursor

Refs Contrato NRCan #3000707093

Eis como ele se parece em ação (com um modelo de teste particularmente feio que eu uso!)

![image102](images/entries/76388083-f9d4f380-63b3-11ea-8f06-97249e85ac2e.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionar suporte a desfazer/refazer ao designer de modelos
Torna o QGIS mais tolerante com os usuários!

Refs Contrato NRCan #3000707093

Funciona exatamente como você esperaria:

![image103](images/entries/76176510-c8fe8e00-61fc-11ea-90e1-91cbeadcbd4f.gif)

Observe que salvamos toda a definição do modelo na pilha de desfazer, e não apenas as alterações de componentes afetadas.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Lembrar os valores dos parâmetros entre as execuções do designer de modelos
Ao projetar um modelo, os usuários normalmente precisarão executá-lo várias vezes enquanto ajustam sua estrutura.

Esta alteração faz com que os parâmetros usados ao executar o modelo a partir do designer sejam lembrados e salvos no modelo, de modo que cada vez que você executar o modelo a partir do designer, não precise redefinir todos os valores dos parâmetros de entrada para os valores de teste desejados.

Torna o design de modelos iterativos MUITO mais fácil!

Patrocinado por Alta Ehf

Também inclui uma porta parcial do diálogo do designer de modelos de Python para c++, porque c++ \>\> Python.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Comentários em modelos de processamento
Isso permite que os usuários criem comentários anexados a componentes do modelo (entradas, algoritmos ou saídas). Os comentários são exibidos vinculados ao componente associado e podem ser movidos livremente pelo modelo.

![image104](images/entries/75851342-26799000-5e35-11ea-8895-a310f01b3823.gif)

Financiado por Fisel + König

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Nova ferramenta de console autônoma para executar algoritmos de processamento
Esta nova ferramenta qgis_process permite aos usuários executar algoritmos de processamento (tanto integrados quanto fornecidos por complementos) diretamente a partir do console.

Executando:
- `qgis_process list` exibirá uma lista completa de todos os algoritmos disponíveis, agrupados por provedor.
- `qgis_process plugins` lista complementos disponíveis e ativados que anunciam a opção de metadados hasProcessingProvider (apenas esses complementos são carregados pela ferramenta)
- `qgis_process help algid` exibe a ajuda e as descrições de entrada para o algoritmo especificado, p.ex. `qgis_process help native:centroids`

`qgis_process run`: executa um algoritmo. Os parâmetros são especificados por uma sintaxe `--param=valor`. P.ex.

    qgis_process run native:centroids --INPUT="my_shapefile.shp" --OUTPUT="centroids.kml"
    
ou

    qgis_process run native:buffer --INPUT=/home/me/my.shp --DISTANCE=20 --OUTPUT=/home/me/buffered.shp
    
Enquanto um algoritmo é executado, uma barra de feedback baseada em texto é exibida e a operação pode ser cancelada via CTRL+C

Patrocinado pelo Grupo de Usuários Sueco

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Novo tipo de parâmetro para valores de data e hora (ou data, ou hora)
Adiciona um novo tipo de parâmetro QgsProcessingParameterDateTime para manipulação de valores de data/data e hora/hora.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionar algoritmos para acionar avisos e exceções a partir de modelos
Estes algoritmos geram um aviso personalizado no log de processamento OU geram uma exceção que faz com que a execução do modelo seja encerrada.

Uma expressão de condição opcional pode ser especificada para controlar se o aviso/exceção é gerado ou não, permitindo uma lógica como \"se a camada de saída de outro algoritmo contiver mais de 10 feições, então abortar a execução do modelo\".

Patrocinado por Fisel + König

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionar algoritmo de preenchimento de células NoData
Na nova versão do QGIS, introduzimos um novo algoritmo de processamento para preencher células NoData em um conjunto de dados raster com uma entrada numérica constante.

O algoritmo examina um conjunto de dados raster de entrada em busca de células NoData e as preenche com o valor de preenchimento definido pelo usuário. Ao fazer isso, o algoritmo respeita o tipo de dados do raster de entrada para que, p.ex., números de ponto flutuante sejam tratados adequadamente para um raster inteiro. O conjunto de dados resultante não conterá nenhuma célula NoData.

![image105](images/entries/6cbf249116a09b4d342729da1e09060b9f0ec52f.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://api.github.com/users/root676)
### Recurso: Várias correções para o Processamento
- Finalizar o trabalho de suporte a parâmetros de intervalo em algoritmos GRASS;
- Corrigir o algoritmo r.series quebrado
- Correções menores para r.rescale e r.rescale.eq
- Correção para a ferramenta de converter para raster
- Limpeza de testes do GRASS GIS

Este recurso foi desenvolvido por [Alexander Bruy](https://api.github.com/users/alexbruy)
### Recurso: Mostrar restrições de campo da \"camada de modelo\" na interface do algoritmo \"Refatorar Campos\"
Ao migrar dados, é importante estar ciente das restrições nas camadas de destino (também conhecidas como modelo).

O algoritmo \"Refatorar Campos\" agora destaca as restrições e até permite que você saiba mais sobre elas por meio de dicas de ferramentas.

![image106](images/entries/75100644-6079a500-559e-11ea-91b6-f99fa05451de.webp)

Este recurso foi financiado por [SwissTierras Colombia](https://swisstierrascolombia.com/)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
### Recurso: Novo algoritmo de conversão para curvas
Adicionamos um novo algoritmo para converter geometrias segmentadas em geometrias curvas.

O algoritmo considera pontos sucessivos para representar uma curva se eles estiverem espaçados uniformemente e dentro de uma tolerância.

![image107](images/entries/c747d86081f3862d9d4bbb2ab067103daceab724.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Opções de aplicativo e projeto
### Recurso: Adicionar variáveis de escopo de projeto \@layers, \@layer_ids
Adicionar as variáveis de escopo de projeto \@layers e \@layer_ids, que contêm listas de camadas de mapa e IDs de camadas de mapa para todas as camadas do projeto atual

Isso imita as opções existentes \@map_layers, \@map_layer_ids, mas, ao contrário das variantes \@map, elas retornam TODAS as camadas do projeto, e não apenas aquelas associadas às configurações de mapa do contexto atual.

Patrocinado por SLYR

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Provedores de dados
### Recurso: Permitir adicionar atributos no diálogo Nova Camada Temporária
Permite ao usuário adicionar atributos diretamente no diálogo Nova Camada Temporária, tornando-o mais consistente com outros diálogos como Novo Shapefile/Geopackage. ![image108](images/entries/81394331-76711d80-912a-11ea-8b86-4f2789adff08.webp)

Ainda é possível criar uma camada temporária sem nenhum atributo, sem adicionar nenhum campo à lista.

Este recurso foi desenvolvido por [Alexander Bruy](https://api.github.com/users/alexbruy)
### Recurso: Permitir a criação de tabelas DBF sem geometria a partir do diálogo Novo Shapefile
Permitir a criação de arquivos DBF \"simples\" sem geometrias associadas a partir do diálogo Novo Shapefile.

![image109](images/entries/81068877-be553200-8ee9-11ea-9a06-a4d30e773cf6.webp)

Criar tabelas DBF pode ser útil em alguns casos, e ter que usar ferramentas de terceiros para isso, em vez de fazê-lo de dentro do QGIS, é inconveniente. Isso também torna o diálogo Novo Shapefile mais consistente com o diálogo Novo Geopackage, que já permite a criação de tabelas \"sem geometria\".

Este recurso foi desenvolvido por [Alexander Bruy](https://api.github.com/users/alexbruy)
### Recurso: Permitir a filtragem da lista WM(T)S no diálogo de fonte
Adicionar a capacidade de filtrar entre listas de WMS ou WMTS a partir do diálogo de fonte

WMS ![image110](images/entries/80964825-d0fc3800-8e11-11ea-9961-34edb623458c.webp)

WMTS ![image111](images/entries/80964191-b4abcb80-8e10-11ea-8b80-395dbb37b45c.webp)

Patrocinado pelo grupo de usuários suíço do QGIS

Este recurso foi desenvolvido por [Denis Rouzaud](https://api.github.com/users/3nids)
### Recurso: Adicionar mosaicos vetoriais ao diálogo do Gerenciador de Fontes de Dados e ao menu Camadas
Adiciona uma nova aba ao diálogo do Gerenciador de Fontes de Dados, permitindo ao usuário gerenciar/adicionar conexões de mosaicos vetoriais, incluindo importação/exportação. Também adiciona uma entrada correspondente ao menu Camadas.

Este recurso foi desenvolvido por [Alexander Bruy](https://api.github.com/users/alexbruy)
### Recurso: Importação/exportação para conexões ArcGIS Map e FeatureServer
Adiciona a funcionalidade de importação/exportação ausente para conexões ArcGIS MapServer e FeatureServer.

Este recurso foi desenvolvido por [Alexander Bruy](https://api.github.com/users/alexbruy)
### Recurso: Adicionar mosaicos XYZ ao diálogo do Gerenciador de Fontes de Dados e ao menu Camadas
Adiciona uma nova aba ao diálogo do Gerenciador de Fontes de Dados, permitindo gerenciar/adicionar conexões XYZ. Também adiciona a entrada correspondente ao menu Camadas.

Este recurso foi desenvolvido por [Alexander Bruy](https://api.github.com/users/alexbruy)
### Recurso: Grupo de transações SpatiaLite
Implementação de transações para o provedor nativo SpatiaLite.

Este recurso foi financiado por [ARPA Piemonte](http://www.arpa.piemonte.it/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it)
### Recurso: Permitir salvar saídas diretamente em mais formatos de banco de dados (e outras coisas legais)
Esta atualização permite que os usuários salvem saídas vetoriais de processamento diretamente em mais formatos de banco de dados.

Anteriormente, as saídas só podiam ser gravadas diretamente em bancos de dados postgres. Com esta alteração, esta funcionalidade tornou-se mais flexível e agora suporta gravação direta em qualquer provedor de banco de dados que implemente a API de conexões (atualmente postgres, geopackage, spatialite e sql server)

Em última análise, isso expõe o novo recurso de salvar diretamente saídas em bancos de dados SQL Server ou SpatiaLite (juntamente com as opções anteriores GPKG+Postgres que já existiam)

(Assim que oracle, db2, \... tiverem a API de conexões implementada, ganharemos instantaneamente suporte a gravação direta também para eles!)

Fazemos isso por meio de uma versão embutida agradável do novo elemento \"novo nome de tabela do banco de dados\".

![image112](images/entries/77608752-dab89300-6f69-11ea-9c48-eefca7a4d199.gif)

Outras coisas legais incluem:
- Agora você pode arrastar e soltar arquivos ou pastas do explorador ou do navegador do qgis para parâmetros de saída, a fim de sobrescrever facilmente esses arquivos (ou salvar na pasta), correspondendo ao comportamento possível com entradas
- Você pode escrever scripts que geram saídas diretamente para QUALQUER provedor de dados do qgis (incluindo oracle e db2)\... só que estes não são expostos na interface de usuário porque ainda não suportam a API de conexões

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionar tipo de parâmetro dedicado para conexões de banco de dados
Permite a seleção a partir das conexões de banco de dados registradas para um tipo específico de provedor de banco de dados (o provedor deve implementar a API de conexões).

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: PG: expor tabelas estrangeiras
Expor tabelas estrangeiras ao diálogo de seleção de fonte de dados e ao navegador.

Este recurso foi desenvolvido por [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Recurso: PG raster expõe a definição de filtro para o aplicativo
Esta deve ser a alteração final para o provedor de dados PG raster e expõe as opções de definição de filtro:
- O filtro pode ser definido no diálogo de fonte de dados (assim como para camadas vetoriais)
- O filtro pode ser definido a partir do menu de contexto da árvore de legenda (assim como para camadas vetoriais)
- O renderizador, a extensão e as estatísticas mín/máx também são atualizados quando o filtro é alterado
- Novos testes para o novo comportamento

![image113](images/entries/75894983-49a43f80-5e35-11ea-95a8-a86276b39bbc.gif)

Este recurso foi financiado por [ARPA Piemonte](http://www.arpa.piemonte.it/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it)
### Recurso: Postgres: salvar feições em tabelas com campos gerados
Permitir a atualização/inserção de feições em tabelas PostgreSQL com campos gerados. Colunas GENERATED são um recurso introduzido pelo PostgreSQL 12, que permite que valores de colunas sejam gerados a partir de outras colunas na mesma tabela; isso substitui a criação de gatilhos para, por exemplo, popular automaticamente e manter atualizada uma coluna de centroides ou áreas para os polígonos na coluna de geometria principal.

Este recurso foi desenvolvido por [José de Paula Rodrigues N. Assis](https://api.github.com/users/espinafre)
### Recurso: Adicionado suporte a tipos de campo Data e DataHora aos provedores SpatiaLite e Texto Delimitado
Os provedores SpatiaLite e Texto Delimitado agora suportam os tipos de campo Data e DataHora.

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
## QGIS Server
### Recurso: Adicionar opção de configuração QGIS_SERVER_IGNORE_BAD_LAYERS
Permite substituir o comportamento padrão no caso de camadas inválidas (que é invalidar o projeto inteiro).

Quando definido como TRUE, as camadas inválidas são ignoradas e o restante do projeto torna-se disponível.

Este recurso foi financiado por [Geoinformatikbüro Dassau GmbH](https://www.gbd-consult.de/home.html)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it)
### Recurso: Configurações de projeto do Servidor, adicionar atributo \'expanded\'
Além dos atributos \'visible\' e \'mutuallyExclusive\', esta atualização adiciona \'expanded\' à resposta GetProjectSettings do servidor. A atualização permite que um cliente web veja quais elementos da árvore de camadas estão expandidos/recolhidos e, em seguida, apresentá-los da mesma forma na lista de camadas do mapa web.

Este recurso foi desenvolvido por [mhugent](https://api.github.com/users/mhugent)
### Recurso: Adicionar parâmetros de exportação do servidor DXF NO_MTEXT e FORCE_2D
O QGIS Server agora suporta os novos parâmetros `NO_MTEXT` e `FORCE_2D` para controlar a simbologia de texto e linha para arquivos DXF gerados.

Adiciona parâmetros ausentes à solicitação GetDxf.

Este recurso foi desenvolvido por [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Recurso: Validador de projeto WMS
O validador do QGIS Server foi revisado. Esta ferramenta é útil quando você deseja publicar um projeto QGIS usando o protocolo WMS.

Para programadores, o validador agora também pode ser chamado a partir do PyQGIS, para que os complementos também possam usá-lo.

Este recurso foi financiado por [3Liz](https://www.3liz.com)

Esta funcionalidade foi desenvolvida por [Etienne Trimaille](https://github.com/Gustry)
### Recurso: WebP
> O WebP é um formato de imagem moderno que fornece compactação superior com e sem perdas para imagens na web. O WebP cria imagens menores e mais ricas que tornam a web mais rápida.
> 
> As imagens WebP sem perdas são 26% menores em tamanho em comparação com PNGs. As imagens WebP com perdas são 25-34% menores do que imagens JPEG comparáveis em um índice de qualidade SSIM equivalente.

Fonte: <https://developers.google.com/speed/webp>

Com o webp, o QGIS Server agora suporta um formato que fornece tamanhos de arquivo menores para a mesma qualidade e ainda fornece transparência.

Este recurso foi financiado por [OPENGIS.ch](https://www.opengis.ch)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Complementos
### Recurso: Permitir que complementos registrem manipuladores personalizados de \"Abrir Projeto\"
Estes permitem que os complementos estendam o diálogo \"Abrir Projeto\" adicionando suporte a novos filtros de arquivo, que aparecem na lista suspensa de formatos ao lado da entrada existente \"Projetos QGS\".

Os manipuladores personalizados de abertura de projeto têm então a primeira oportunidade de carregar arquivos de projeto.

Isso permite que os complementos estendam o suporte do QGIS adicionando suporte integrado para abrir projetos de formatos que não são QGS/QGZ, p.ex., permitindo que os usuários abram documentos ArcGIS MXD ou áreas de trabalho MapInfo WOR diretamente do diálogo de abertura de projeto.

Esses projetos não nativos também são adicionados à lista de projetos recentes e à tela de boas-vindas, proporcionando a eles uma experiência verdadeiramente de primeira classe dentro do QGIS.

Patrocinado por SLYR

![image114](images/entries/78514331-1833e080-77f4-11ea-9c8d-a5e9ead7dc1a.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Permitir que os usuários instalem complementos estáveis ou experimentais
Esta atualização melhora o gerenciador de complementos, permitindo que os usuários escolham entre instalar a versão estável ou a experimental de um complemento.

Isso torna possível ter pré-lançamentos de complementos no repositório para usuários avançados testarem, permitindo ainda que eles retornem facilmente às versões estáveis, sem precisar desmarcar a opção global *ativar experimental*.

Esta alteração não faz diferença para usuários que não marcaram a opção *ativar experimental*.

![image115](images/entries/75906887-b1638600-5e47-11ea-98c6-06fb664ab177.webp)

Este recurso foi financiado pelo [Swiss QGIS User Group](https://www.qgis.ch/)

Este recurso foi desenvolvido por [Olivier Dalang](https://api.github.com/users/olivierdalang)
## Programabilidade
### Recurso: Suporte para adicionar elementos acopláveis como abas: addTabifyDockWidget()
Elementos acopláveis são ótimos para exibir interfaces complexas que estendem a funcionalidade do QGIS.

Agora, tanto os desenvolvedores do núcleo quanto de complementos têm a opção de agrupar seus elementos acopláveis como abas sobre os existentes. Eles podem até escolher sobre qual elemento acoplável desejam que o seu próprio elemento acoplável apareça.

![image116](images/entries/80051225-4b0cf280-84dd-11ea-9016-84a4303f230f.gif)

Este recurso foi financiado por [SwissTierras Colombia](https://swisstierrascolombia.com/)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
### Recurso: Porta os wrappers de parâmetros de saída para a nova API
Porta os wrappers de parâmetros de saída (destinos de coletores (sinks), vetoriais, raster, arquivos e pastas) para a nova API em C++ para o diálogo e o modelador.

Isso permite uma série de novas possibilidades, incluindo:
- Modelos com saídas estáticas para algoritmos filhos, p.ex. sempre salvando a saída de um algoritmo filho em um GeoPackage ou camada do Postgres
- Modelos com valores de saída baseados em expressões para algoritmos filhos, p.ex. gerando um nome de arquivo automático com base na data de hoje e salvando as saídas nesse arquivo

![image117](images/entries/78028688-bbbf6400-73a2-11ea-9b7f-a7d81133d321.gif)

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Porta os últimos parâmetros de entrada restantes para a nova API
Esta atualização porta o parâmetro de entrada Banda Raster e o parâmetro de entrada Camada Múltipla para a nova API em C++.

Os benefícios incluem:
- Listas baseadas em expressões de bandas/camadas em modelos
- Listas embutidas (não bloqueantes) para parâmetros de seleção múltipla (campos, bandas, listas de camadas, enums)
- Reorganização de entradas para parâmetros de múltiplas camadas em modelos, para definir ordens específicas de camadas

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Porta os parâmetros de Origem de Feição, Raster, Vetorial e Camada de Malha para a nova API
Agora é possível usar origens de camada baseadas em expressão em modelos de processamento.

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Camada de mosaico vetorial - parte 1
Este é o trabalho inicial no suporte a camadas de mosaico vetorial.

![image118](images/entries/77539757-2d2e7c80-6ea2-11ea-9098-c6c0924f9d59.webp) (As linhas vermelhas não são artefatos de renderização, elas são desenhadas intencionalmente para mostrar as bordas dos mosaicos.)
### Sumário
Até agora, isso inclui apenas alterações na biblioteca qgis_core.

Principais adições à API pública:
- QgsVectorTileLayer - a classe principal de camada de mapa
- QgsVectorTileRenderer - classe base para implementações de classes de renderizador para mosaicos vetoriais
- QgsVectorTileBasicRenderer - implementação de renderizador padrão

Novas classes privadas (podem ser adicionadas à API pública, se necessário):
- QgsVectorTileLoader - lida com a busca de mosaicos da rede / MBTiles
- QgsVectorTileMVTDecoder - lida com a decodificação de dados de mosaico brutos para feições
- QgsVectorTileLayerRenderer - cuida da renderização geral (buscar + decodificar + desenhar)
- QgsVectorTileUtils - várias funções úteis

Algumas novas classes que podem ser compartilhadas por mosaicos vetoriais e raster:
- QgsTileXYZ - posição de um mosaico no conjunto de matrizes de mosaico (nível de zoom, coluna, linha)
- QgsTileRange - seleção retangular em uma matriz de mosaico (coluna e linha inicial/final)
- QgsTileMatrix - descrição de uma matriz de mosaico (extensão do mapa, nível de zoom, escala, número de linhas/colunas)

(também QgsTileMatrixSet a ser adicionado posteriormente quando dermos suporte a outros conjuntos de matrizes de mosaico além do GoogleCRS84Quad)
### Testando
Você pode carregar uma camada de mosaico vetorial a partir do console Python, p.ex.:

    ds = QgsDataSourceUri() ds.setParam("type","xyz")
    ds.setParam("url", "https://api.maptiler.com/tiles/v3/{z}/{x}/{y}.pbf?key=YOUR_FREE_API_KEY") 
    uri = bytes(ds.encodedUri()).decode('utf-8')
    vtl = QgsVectorTileLayer(uri, "Vector Tiles Test")
    QgsProject.instance().addMapLayer(vtl)
    
Também é possível carregar mosaicos vetoriais de um arquivo MBTiles local - para \"type\" use \"mbtiles\" e para \"url\" use um caminho local (p.ex. \"/home/martin/x.mbtiles\").

Atualmente, não há suporte para rotulagem.
### Agradecimentos
Enormes agradecimentos a todos os financiadores que contribuíram para o financiamento coletivo e tornaram isso possível - <https://www.lutraconsulting.co.uk/blog/2020/04/02/vectortiles-donors>

Este recurso foi financiado pela [Comunidade do QGIS](https://www.lutraconsulting.co.uk/crowdfunding/vectortile-qgis/)

Este recurso foi desenvolvido por [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk)
### Recurso: Porta o parâmetro de extensão de processamento para a nova API, muitas outras melhorias
Esta atualização finalmente porta o parâmetro de extensão para a nova API em C++, mas ao longo do caminho ela:
- Refatora o elemento de interface gráfico existente \"QgsExtentGroupBox\" para mover a essência para \"QgsExtentWidget\" (permitindo que seja usado em locais onde uma caixa de grupo é inadequada/tem aparência ruim). Também adiciona um novo modo \"condensado\" para o elemento, porque a aparência padrão consome muito espaço.
- O novo elemento de parâmetro utiliza este QgsExtentWidget comum, de modo a remover todo o código duplicado que era usado anteriormente pelo antigo wrapper python
- Permite a funcionalidade de arrastar e soltar camadas de mapa de projeto da árvore de camadas para um QgsExtentWidget para definir automaticamente a extensão correspondente
- Permite que o QgsExtentWidget seja opcionalmente nulo
- Permite que valores de QgsGeometry sejam definidos para valores de parâmetro de extensão. Isso é feito para auxiliar o uso de parâmetros de extensão com o modo \"valor pré-calculado\" em modelos \-- agora você pode usar todas as funções de geometria de expressão para calcular uma geometria e a caixa delimitadora desta é usada para o valor do parâmetro no algoritmo filho

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Interface e API para ferramentas unificadas de desenvolvimento/depuração
Adiciona ganchos de interface para permitir que complementos (e C++) registrem ferramentas de \"desenvolvimento/depuração\"

Essas ferramentas aparecem em um novo painel acoplável de Ferramentas de Desenvolvimento/Depuração e fornecem um tratamento unificado e um local para essas ferramentas na interface do usuário.

A intenção aqui é que ferramentas especializadas de desenvolvimento/depuração sejam migradas para esta interface comum, p.ex.
- Registrador de rede
- Inspetor de variáveis locais Python no estilo de primeiros socorros
- Ferramentas de depuração do tempo de inicialização
- Ferramentas de depuração de tempo de carregamento e renderização de camada \... ?

Aqui está um exemplo de demonstração mostrando uma ferramenta de desenvolvimento \"Python locals\" :

![image119](images/entries/77492080-55f74780-6e8b-11ea-9141-1b96c42c29eb.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Feição: Suporte a tipo de dados para QgsProcessingParameterMapLayer
Permitir a definição de tipos de camada aceitos para `QgsProcessingParameterMapLayer`. Isso é útil quando um algoritmo pode funcionar com diferentes tipos de camada (por exemplo, pontos e rasters) e evita a duplicação do mesmo algoritmo com diferentes entradas.

Esta é uma melhoria de API e não é visível para a esmagadora maioria dos usuários.

Este recurso foi desenvolvido por [Alexander Bruy](https://api.github.com/users/alexbruy)
### Feição: Adicionar tipos de parâmetro de processamento para esquema de banco de dados e nome de tabela
Substitui os wrappers anteriores de elementos ad-hoc Python do PostGIS por parâmetros dedicados em C++ de primeira classe para esquemas e tabelas, com wrappers construídos a partir da API de conexões principal.

Refs Contrato NRCan #3000707093

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Correções Importantes
### Função: Correção de bugs por Alessandro Pasotti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Getfeatureinfo não mostra itens de referência de relação para o QGIS Server | [#36549](https://github.com/qgis/QGIS/issues/36549) | Acabou sendo uma solicitação de recurso | N/A |
| O provedor OGR QgsOgrProvider::changeAttributeValues retorna verdadeiro em erros | [#36583](https://github.com/qgis/QGIS/issues/36583) | [PR #36620](https://github.com/qgis/QGIS/pull/36620) | N/A |
| Grupos de transações GPKG são armazenados com o segundo par da chave vazio | [#36525](https://github.com/qgis/QGIS/issues/36525) | [PR #36660](https://github.com/qgis/QGIS/pull/36660) | [PR #37157](https://github.com/qgis/QGIS/pull/37157) |
| A simbologia usando relações não se propaga no QGIS Server | [#36614](https://github.com/qgis/QGIS/issues/36614) | não é possível reproduzir | N/A |
| \"Carregando raster PostGIS com QGIS 3.12.3 trava\" | [#36689](https://github.com/qgis/QGIS/issues/36689) | [PR #36702](https://github.com/qgis/QGIS/pull/36702) | não relevante |
| O valor de Fid do GetFeatureInfo é diferente entre application/json e application/vnd.ogc.gml | [#36262](https://github.com/qgis/QGIS/issues/36262) | [PR #36733](https://github.com/qgis/QGIS/pull/36733) | [PR #37158](https://github.com/qgis/QGIS/pull/37158) |
| Restrições exclusivas em nível de DB do GPKG (e SpatiaLite) não são suportadas pelo provedor OGR (e SpatiaLite) | [#36468](https://github.com/qgis/QGIS/issues/36468) | [PR #36802](https://github.com/qgis/QGIS/pull/36802) | N/A |
| nenhum valor no formulário de atributo se o valor estiver faltando no mapa de valores | [#32756](https://github.com/qgis/QGIS/issues/32756) | [PR #36804](https://github.com/qgis/QGIS/pull/36804) | N/A |
| O DB Manager não mostra mais os resultados da consulta | [#36205](https://github.com/qgis/QGIS/issues/36205) | [PR #36823](https://github.com/qgis/QGIS/pull/36823) | N/A |
| O DB Manager não mostra mais os resultados da consulta | [#36205](https://github.com/qgis/QGIS/issues/36205) | [PR #36831](https://github.com/qgis/QGIS/pull/36831) | N/A |
| Arrastar e soltar do navegador do GPKG não está funcionando | não relatado | [PR #36972](https://github.com/qgis/QGIS/pull/36972) | [PR #37159](https://github.com/qgis/QGIS/pull/37159) |
| não é possível salvar um projeto no GeoPackage | [#36832](https://github.com/qgis/QGIS/issues/36832) | [PR #36980](https://github.com/qgis/QGIS/pull/36980) | N/A |
| É possível armazenar texto em um campo numérico, o que não deveria ser possível, usando o elemento de edição de Data/Hora | [#36715](https://github.com/qgis/QGIS/issues/36715) | [#36715](https://github.com/qgis/QGIS/issues/36715) | N/A |
| Criação de feições muito lenta ao usar junções | [#36167](https://github.com/qgis/QGIS/issues/36167) | [PR #36866](https://github.com/qgis/QGIS/pull/36866), [PR #36963](https://github.com/qgis/QGIS/pull/36963) | N/A |
| QGIS Server: Solicitação WFS não usa SrsName na geometria | [#36398](https://github.com/qgis/QGIS/issues/36398) | [PR #36926](https://github.com/qgis/QGIS/pull/36926), [PR #37071](https://github.com/qgis/QGIS/pull/37071) | não crítico |
| Incapaz de excluir uma conexão GeoPackage armazenada a partir do navegador | [#36930](https://github.com/qgis/QGIS/issues/36930) | [PR #36937](https://github.com/qgis/QGIS/pull/36937) | [PR #37166](https://github.com/qgis/QGIS/pull/37166) |
| Restrições: restrição exclusiva não avaliada corretamente quando 0 | [#36962](https://github.com/qgis/QGIS/issues/36962) | [PR #36967](https://github.com/qgis/QGIS/pull/36967) | N/A |
| PyQGIS: Os campos OriginJoin não estão presentes no contêiner QgsLayerVector QgsFields para camadas GeoPackage | [#36977](https://github.com/qgis/QGIS/issues/36977) | não reproduzível | N/A |
| Tabelas associadas não podem ser editadas mesmo se a opção \"camada de junção editável\" estiver verificada | [#36934](https://github.com/qgis/QGIS/issues/36934) | não reproduzível/em andamento | N/A |
| Remoção de \'allowMethod\' não utilizado de qgisservice/qgisserverapi | [#36163](https://github.com/qgis/QGIS/issues/36163) | [PR #36997](https://github.com/qgis/QGIS/pull/36997) | N/A |
| Homogeneizar título da janela | [#35761](https://github.com/qgis/QGIS/issues/35761) | [PR #36998](https://github.com/qgis/QGIS/pull/36998) | N/A |
| Rótulo: problema de ativação de esmaecimento de alinhamento definido por dados | [#37003](https://github.com/qgis/QGIS/issues/37003) | [PR #37006](https://github.com/qgis/QGIS/pull/37006) | [PR #37167](https://github.com/qgis/QGIS/pull/37167) |
| QGIS relata \"sem camadas\" no GeoPackage quando o diretório do GeoPackage está protegido contra gravação | [#36574](https://github.com/qgis/QGIS/issues/36574) | [PR #37018](https://github.com/qgis/QGIS/pull/37018) | não crítico (somente UX) |
| Tabelas associadas não podem ser editadas mesmo se a opção \"camada de junção editável\" estiver verificada | [#36934](https://github.com/qgis/QGIS/issues/36934) | não será corrigido | N/A |
| Carimbos de data/hora do PostGIS de consulta no DB Manager exibidos como \`PyQT5.QTCore.QDateTime(2020, 3, 17 | [#35140](https://github.com/qgis/QGIS/issues/35140) | [PR #37042](https://github.com/qgis/QGIS/pull/37042) | N/A |
| Pré-visualização de imagem incorreta e tamanho da pré-visualização de imagem no formulário | [#33682](https://github.com/qgis/QGIS/issues/33682) | [PR #37093](https://github.com/qgis/QGIS/pull/37093) | [PR #37168](https://github.com/qgis/QGIS/pull/37168) |
| não é possível alterar o valor no editor de vértices se as configurações de \"localidade\" usarem vírgulas como separador decimal | [#29682](https://github.com/qgis/QGIS/issues/29682) | [PR #37135](https://github.com/qgis/QGIS/pull/37135) | [PR #37169](https://github.com/qgis/QGIS/pull/37169) |
| Identificar uma camada WMS com o formato \"feature\" trava o QGIS | [#29443](https://github.com/qgis/QGIS/issues/29443) | [PR #37171](https://github.com/qgis/QGIS/pull/37171) | [PR #37210](https://github.com/qgis/QGIS/pull/37210) |
| A tentativa de criar uma nova feição no SpatiaLite com grupo de transações e restrição NOT NULL falha | [#37236](https://github.com/qgis/QGIS/issues/37236) | não será corrigido | N/A |
| O uso de \"Adicionar feição\" para criar a feição e a feição filha com grupo de transações causa erro de chave estrangeira | [#37222](https://github.com/qgis/QGIS/issues/37222) | [PR #37249](https://github.com/qgis/QGIS/pull/37249) | não crítico |
| Camada vetorial do SpatiaLite com feições ausentes e contagem de feições inconsistente | [#29264](https://github.com/qgis/QGIS/issues/29264) | [PR #37277](https://github.com/qgis/QGIS/pull/37277) | A Fazer |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it/)
### Recurso: Correção de bugs por Loïc Bartoletti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Corrigir erro quando a camada vetorial possui Z | [#32016](https://github.com/qgis/QGIS/issues/32016) | [PR #36553](https://github.com/qgis/QGIS/pull/36553) | [PR #36595](https://github.com/qgis/QGIS/pull/36595) |
| Corrigir retângulo a partir de 3 pontos | [#35043](https://github.com/qgis/QGIS/issues/35043), [#35671](https://github.com/qgis/QGIS/issues/35671) | [PR #36523](https://github.com/qgis/QGIS/pull/36523) | [PR #36560](https://github.com/qgis/QGIS/pull/36560) |
| Permitir a pesquisa por qmlplugindump em caminhos diferentes | N/A | [PR #36513](https://github.com/qgis/QGIS/pull/36513) | N/A |
| Corrigir a ausência de palavras no elemento de configuração avançada | [PR #35643](https://github.com/qgis/QGIS/pull/35643)#issuecomment-610215386 | [PR #36511](https://github.com/qgis/QGIS/pull/36511) | N/A |
| Corrigir interpolação em geometria dividida | [PR #36514](https://github.com/qgis/QGIS/pull/36514) | [#33489](https://github.com/qgis/QGIS/issues/33489) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Loïc Bartoletti](https://www.oslandia.com/)
### Função: Correção de bugs por Even Rouault
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Interpretação incorreta do código EPSG de um arquivo PRJ no QGIS-dev (proj v7.1.0) | [#36111](https://github.com/qgis/QGIS/issues/36111) | [PROJ PR 2240](https://github.com/OSGeo/PROJ/pull/2240) | N/A: problema do PROJ |
| O QGIS trava ao adicionar arquivo ao geopackage -\> camada -\> campo(BLOB) | [#30210](https://github.com/qgis/QGIS/issues/30210) | [PR #36722](https://github.com/qgis/QGIS/pull/36722) | [PR #36737](https://github.com/qgis/QGIS/pull/36737) |
| Mensagem de erro inadequada na falha de conexão WFS | [#29866](https://github.com/qgis/QGIS/issues/29866) | [PR #36717](https://github.com/qgis/QGIS/pull/36717) | [PR #36735](https://github.com/qgis/QGIS/pull/36735) |
| O QGIS trava durante a re-renderização do mapa após a troca de SRC | [#29672](https://github.com/qgis/QGIS/issues/29672) | não é possível reproduzir | N/A |
| O QGIS trava quando \"abrir diretório\" é selecionado no menu contextual de projetos recentes | [#31630](https://github.com/qgis/QGIS/issues/31630) | [PR #36738](https://github.com/qgis/QGIS/pull/36738) | [PR #36755](https://github.com/qgis/QGIS/pull/36755) |
| Problema ao reprojetar rasters nos SRCs 54019 e 54042 | [#35512](https://github.com/qgis/QGIS/issues/35512) | [PROJ PR 2243](https://github.com/OSGeo/PROJ/pull/2243) | N/A: problema do PROJ |
| AVISO do Provedor WFS - Não é possível criar cache SpatiaLite temporário ao usar a instalação flatpak | [#36545](https://github.com/qgis/QGIS/issues/36545) | [PR #36745](https://github.com/qgis/QGIS/pull/36745) | N/A |
| Operação de Transação WFS usando URI GetCapabilities | [#34307](https://github.com/qgis/QGIS/issues/34307) | [PR #36746](https://github.com/qgis/QGIS/pull/36746) | N/A |
| O QGIS 3.10.2 trava ao exibir duas camadas raster do PostGIS | [#34456](https://github.com/qgis/QGIS/issues/34456) | - | N/A |
| O QGIS 3.4.10 trava - Python | [#31304](https://github.com/qgis/QGIS/issues/31304) | já corrigido no master | [PR #36751](https://github.com/qgis/QGIS/pull/36751) |
| O provedor WMS espera a palavra-chave SERVICE=WMTS em maiúsculas para detectar o WMTS | [#36659](https://github.com/qgis/QGIS/issues/36659) | [PR #36752](https://github.com/qgis/QGIS/pull/36752) | [PR #36766](https://github.com/qgis/QGIS/pull/36766) |
| A origem da resposta WCS DescribeCoverage está sempre vazia | [#36504](https://github.com/qgis/QGIS/issues/36504) | [PR #36754](https://github.com/qgis/QGIS/pull/36754) | [PR #36781](https://github.com/qgis/QGIS/pull/36781) |
| Extensão incorreta se a camada contém ponto em 0,0 | [#33823](https://github.com/qgis/QGIS/issues/33823) | Não é um erro do QGIS. Corrigido no GDAL 3.1 | N/A |
| Projeção não reconhecida da conversão do MapInfo | [#34471](https://github.com/qgis/QGIS/issues/34471) | [PR #36758](https://github.com/qgis/QGIS/pull/36758) | [PR #36783](https://github.com/qgis/QGIS/pull/36783) |
| O QGIS trava/congela ao adicionar um arquivo CSV grande como camada de texto delimitado | [#36392](https://github.com/qgis/QGIS/issues/36392) | [PR #36778](https://github.com/qgis/QGIS/pull/36778) | [PR #36810](https://github.com/qgis/QGIS/pull/36810) |
| SRC desconhecido no QGIS 3.12 ou Selecionar Transformação | [#36837](https://github.com/qgis/QGIS/issues/36837) | [Commit do GDAL 68133b8](https://github.com/OSGeo/gdal/commit/68133b8b6f724a581a5dcb19fbdcd657ddbd6c4c) | [Commit do GDAL 6ae7f60](https://github.com/OSGeo/gdal/commit/6ae7f60a5914a2f16b8b1a94758f10e6621e4aca) |
| O erro de BIGTIFF não é óbvio no log de processamento | [#36867](https://github.com/qgis/QGIS/issues/36867) | [Commit do GDAL cfc8e61](https://github.com/OSGeo/gdal/commit/cfc8e613ad86dd4b00604dd64df239916ccda135) | [Commit do GDAL fb88e3c](https://github.com/OSGeo/gdal/commit/fb88e3ca5c8905fbcaab79e96a2bfc1c36f72d08) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Esta feição foi desenvolvida por [Even Rouault](http://www.spatialys.com/)
### Recurso: Correção de bugs por Paul Blottiere
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Corrigir falha de segmentação ao adicionar uma camada | [Lista de discussão](https://lists.osgeo.org/pipermail/qgis-developer/2020-June/061421.html) | [PR #36910](https://github.com/qgis/QGIS/pull/36910) | N/A |
| Corrigir conexão de sinal | Problema não relatado | [PR #35836](https://github.com/qgis/QGIS/pull/35836) | N/A |
| Atualizar a API para exportar uma legenda em JSON | Problema de vinculação não relatado | [PR #36370](https://github.com/qgis/QGIS/pull/36370) | N/A |
| Despejo de núcleo se a camada de mosaico vetorial (arquivo) ficar indisponível | [#36821](https://github.com/qgis/QGIS/issues/36821) | não é possível reproduzir | N/A |
| Interrupção ao abrir o projeto quando as extensões da tela do mapa = nan | [#35899](https://github.com/qgis/QGIS/issues/35899) | não é possível reproduzir | N/A |
| O uso de algumas funções na calculadora raster faz o QGIS travar | [#35583](https://github.com/qgis/QGIS/issues/35583) | [PR #37273](https://github.com/qgis/QGIS/pull/37273) | N/A |
| Armazenamento auxiliar não utilizável em camada não editável | [#30376](https://github.com/qgis/QGIS/issues/30376) | Já corrigido. Fechado. | N/A |
| Corrigir compilação com GCC 10, Qt/PyQt 5.15.0 e SIP 4.19.23 | [#37072](https://github.com/qgis/QGIS/issues/37072) | [PR #37116](https://github.com/qgis/QGIS/pull/37116) | [PR #37250](https://github.com/qgis/QGIS/pull/37250) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Paul Blottiere](https://hytech-imaging.fr/)
### Função: Correção de bugs por Julien Cabieces
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Interrupção reproduzível usando QgsMapCanvas.items() com camadas Oracle | [#33791](https://github.com/qgis/QGIS/issues/33791) | [PR #36240](https://github.com/qgis/QGIS/pull/36240) | [PR #36246](https://github.com/qgis/QGIS/pull/36246) |
| Quebras de linha são ignoradas no painel de ajuda de expressão do usuário | [#36191](https://github.com/qgis/QGIS/issues/36191) | [PR #36249](https://github.com/qgis/QGIS/pull/36249) | [PR #36387](https://github.com/qgis/QGIS/pull/36387) |
| \"Editar expressão do usuário\" não permite renomear a expressão do usuário | [#36192](https://github.com/qgis/QGIS/issues/36192) | [PR #36349](https://github.com/qgis/QGIS/pull/36349) | N/A |
| Não é possível alterar os rótulos das classes de simbologia raster | [#36172](https://github.com/qgis/QGIS/issues/36172) | [PR #36376](https://github.com/qgis/QGIS/pull/36376) | [PR #36533](https://github.com/qgis/QGIS/pull/36533) |
| Interrupção quando a camada não está disponível | [#33300](https://github.com/qgis/QGIS/issues/33300) | Não é possível reproduzir | N/A |
| A seleção por expressão retorna resultados errôneos com divisão de campo inteiro para shapefiles | [#35449](https://github.com/qgis/QGIS/issues/35449) | [PR #2531](https://github.com/OSGeo/gdal/pull/2531) | N/A |
| Usar concat(campo1, campo2) concatena 0 em vez de string vazia (\'\') se algum dos campos for NULL | [#36112](https://github.com/qgis/QGIS/issues/36112) | [PR #36521](https://github.com/qgis/QGIS/pull/36521) | [PR #36529](https://github.com/qgis/QGIS/pull/36529) |
| Travado na janela de Projeto Recente ao abrir arquivo em branco no 3.10.3 | [#34809](https://github.com/qgis/QGIS/issues/34809) | Não é possível reproduzir | N/A |
| QGIS trava ao obter itens da cena do mapCanvas se as feições forem identificadas | [#34457](https://github.com/qgis/QGIS/issues/34457) | [PR #36439](https://github.com/qgis/QGIS/pull/36439) | [PR #36450](https://github.com/qgis/QGIS/pull/36450) |
| a ordenação em uma coluna que possui uma relação de valor é inconsistente | [#36114](https://github.com/qgis/QGIS/issues/36114) | [PR #36776](https://github.com/qgis/QGIS/pull/36776) | [PR #36887](https://github.com/qgis/QGIS/pull/36887) |
| Pontos ausentes (dependendo da escala da tela) em camada virtual baseada em arquivo sqlite | [#36054](https://github.com/qgis/QGIS/issues/36054) | [PR #36792](https://github.com/qgis/QGIS/pull/36792) | [PR #36718](https://github.com/qgis/QGIS/pull/36718) |
| O projeto é modificado assim que você move o cursor na tela | [#36796](https://github.com/qgis/QGIS/issues/36796) | [PR #36797](https://github.com/qgis/QGIS/pull/36797) | [PR #36718](https://github.com/qgis/QGIS/pull/36718) |
| Definir filtro aplicado à \"versão\" incorreta da tabela quando houver múltiplos tipos de geometria | [#34982](https://github.com/qgis/QGIS/issues/34982) | [PR #36801](https://github.com/qgis/QGIS/pull/36801)[PR #36718](https://github.com/qgis/QGIS/pull/36718) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Julien Cabieces](https://www.oslandia.com/)
### Recurso: Correção de bugs por Bertrand Rix
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| A ferramenta Vértice substitui os parâmetros globais de aderência | [#36229](https://github.com/qgis/QGIS/issues/36229) | [PR #36231](https://github.com/qgis/QGIS/pull/36231) | N/A |
| QGIS trava com o método QgsGeometry em coleção vazia | [#36142](https://github.com/qgis/QGIS/issues/36142) | [PR #36351](https://github.com/qgis/QGIS/pull/36351) | N/A |
| Mascaramento seletivo: linhas fantasmas em fundo escuro | [#34650](https://github.com/qgis/QGIS/issues/34650) | [PR #36697](https://github.com/qgis/QGIS/pull/36697) | N/A |
| Mascaramento seletivo: problema com a opacidade da máscara | [#34947](https://github.com/qgis/QGIS/issues/34947) | [PR #36697](https://github.com/qgis/QGIS/pull/36697) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Bertrand Rix](https://www.oslandia.com/)
### Recurso: Correção de bugs por Sebastien Peillet
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| \[Oracle\] Erro ao salvar geometrias devido a valores padrão incorretos #34482 | [#34482](https://github.com/qgis/QGIS/issues/34482) | [PR #36769](https://github.com/qgis/QGIS/pull/36769) | N/A |
| Consulta inválida para o valor padrão da coluna de data de uma camada oracle | [#32401](https://github.com/qgis/QGIS/issues/32401) | [PR #36769](https://github.com/qgis/QGIS/pull/36769) | N/A |
| Campos ausentes em Visibilidade por expressão para um grupo em formulário de arrastar/soltar | [#35196](https://github.com/qgis/QGIS/issues/35196) | [PR #36824](https://github.com/qgis/QGIS/pull/36824) | N/A |
| As escalas personalizadas do projeto são exibidas com notação científica | [#36859](https://github.com/qgis/QGIS/issues/36859) | [PR #36860](https://github.com/qgis/QGIS/pull/36860) | N/A |
| Oracle: as tabelas são listadas uma vez para Polígonos e outra para MultiPolígonos, mas ambas mostram todas as geometrias | [#32521](https://github.com/qgis/QGIS/issues/32521) | [PR #34358](https://github.com/qgis/QGIS/pull/34358) | N/A |
| Não é possível definir valores mínimo/máximo para decimal na simbologia raster com versões do QGis Linux | [#33859](https://github.com/qgis/QGIS/issues/33859) | [PR #37136](https://github.com/qgis/QGIS/pull/37136) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Sebastien Peillet](https://www.oslandia.com/)
### Recurso: Correção de bugs por Alexander Bruy
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| A cópia de variável truncada copia o texto truncado, não o original | [#30641](https://github.com/qgis/QGIS/issues/30641) | [PR #36554](https://github.com/qgis/QGIS/pull/36554) | [PR #36576](https://github.com/qgis/QGIS/pull/36576) |
| Desativar o modo de edição múltipla não retorna à visualização em tabela | [#25099](https://github.com/qgis/QGIS/issues/25099) | [PR #36541](https://github.com/qgis/QGIS/pull/36541) | [PR #36630](https://github.com/qgis/QGIS/pull/36630) |
| Processamento GRASS: nome do parâmetro ausente | [#36520](https://github.com/qgis/QGIS/issues/36520) | [PR #36644](https://github.com/qgis/QGIS/pull/36644) | [PR #36690](https://github.com/qgis/QGIS/pull/36690) |
| Corrigir o redirecionamento dos resultados de stdout para arquivos temporários em algoritmos de Processamento GRASS | não relatado | [PR #36618](https://github.com/qgis/QGIS/pull/36618) | [PR #36684](https://github.com/qgis/QGIS/pull/36684) |
| Corrigir algoritmo GRASS r.tileset | não relatado | [PR #36645](https://github.com/qgis/QGIS/pull/36645) | [PR #36695](https://github.com/qgis/QGIS/pull/36695) |
| QgsRasterTerrainAnalysisPlugin: verificar o valor retornado por QgsRelief::processRaster() | [#17452](https://github.com/qgis/QGIS/issues/17452) | [PR #36731](https://github.com/qgis/QGIS/pull/36731) | [PR #36740](https://github.com/qgis/QGIS/pull/36740) |
| O histograma para o estilo graduado nas propriedades da camada desaparece quando a janela de propriedades da camada é muito pequena | [#25197](https://github.com/qgis/QGIS/issues/25197) | [PR #36732](https://github.com/qgis/QGIS/pull/36732) | [PR #36749](https://github.com/qgis/QGIS/pull/36749) |
| Exportar imagem com a opção de atlas \"Salvar arquivo World\" leva a uma nomeação incorreta do arquivo world (o texto após o ponto está ausente) | [#34523](https://github.com/qgis/QGIS/issues/34523) | [PR #36742](https://github.com/qgis/QGIS/pull/36742) | [PR #36748](https://github.com/qgis/QGIS/pull/36748) |
| \"Recarregar QGIS\" a partir do diálogo de relatório de interrupção falha ao reabrir o projeto | [#25532](https://github.com/qgis/QGIS/issues/25532) | [PR #36736](https://github.com/qgis/QGIS/pull/36736) | [PR #36750](https://github.com/qgis/QGIS/pull/36750) |
| A exportação do estilo raster para SLD só funciona quando o arquivo de saída possui o sufixo .sld | [#35944](https://github.com/qgis/QGIS/issues/35944) | [PR #36774](https://github.com/qgis/QGIS/pull/36774) | [PR #36795](https://github.com/qgis/QGIS/pull/36795) |
| \[Gerenciador de Estilos\] Categoria de Favoritos ausente no diálogo \"selecionar por grupo\" em \"Exportar símbolos\" | [#27315](https://github.com/qgis/QGIS/issues/27315) | [PR #36793](https://github.com/qgis/QGIS/pull/36793) | não crítico |
| Interpolação TIN - problemas de formato e tamanho do raster de saída | [#31970](https://github.com/qgis/QGIS/issues/31970) | [PR #36822](https://github.com/qgis/QGIS/pull/36822) | [PR #36844](https://github.com/qgis/QGIS/pull/36844) |
| Painel de camadas: \"Editar Símbolo\" não faz nada se nenhum símbolo estiver definido para uma regra (na renderização baseada em regras) | [#23048](https://github.com/qgis/QGIS/issues/23048) | [PR #36954](https://github.com/qgis/QGIS/pull/36954) | não crítico |
| Deslocamento de atributos nos resultados do algoritmo de área de serviço | não relatado | [PR #37074](https://github.com/qgis/QGIS/pull/37074), [PR #37097](https://github.com/qgis/QGIS/pull/37097) | N/A |
| O framework de teste de Processamento não aplica arredondamento a valores convertidos para números | não relatado | [PR #37234](https://github.com/qgis/QGIS/pull/37234) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Esse recurso foi desenvolvido por Alexander Bruy
### Função: Correção de bugs por Nyall Dawson
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Corrigir vazamento no renderizador 3D de malha | não relatado | [Commit 4b5a63d](https://github.com/qgis/QGIS/commit/4b5a63d11b7ea5baf6931c8abf86e132c706c1be) | N/A |
| Corrigir travamento ao renderizar visualizações de símbolos usando tamanhos em Metros em Unidades de Mapa | [#28690](https://github.com/qgis/QGIS/issues/28690) | [Commit 7c6286f](https://github.com/qgis/QGIS/commit/7c6286f8dfb7cc24e5b06c9ab950d9dd55fac517) | Não \-- muito intrusivo |
| Corrigir fonte no editor de código CSS | não relatado | [Commit 63cb42c](https://github.com/qgis/QGIS/commit/63cb42c298ef5ab732274bce205e49171b797ae4) | não crítico |
| Corrigir a renderização de expressões geradoras de geometria que retornam resultados de coleção de geometrias | [#35356](https://github.com/qgis/QGIS/issues/35356) | [Commit be281c49](https://github.com/qgis/QGIS/commit/be281c49b7932a1d0d0e3cb4dce7af17f5b201a9) | Não \-- muito intrusivo |
| \[processing\] Expor corretamente entradas de data e hora (e várias outras) como entradas para expressões em modelos | [#37219](https://github.com/qgis/QGIS/issues/37219) | [Commit 281356a](https://github.com/qgis/QGIS/commit/281356aa4e951db5cd2782b53a7261c7343c4ca7) | N/A |
| Corrigir todos os avisos de descontinuação do Qt 5.14 | não relatado | [Commit 3717adc](https://github.com/qgis/QGIS/commit/3717adcef6315f4b9a0089bfc2393cede937b644) | Não \-- muito intrusivo |
| \[symbology\] Ao renderizar uma geometria multipartes, garantir que o símbolo do gerador de geometria seja renderizado apenas uma vez, em vez de uma vez por parte | [#23730](https://github.com/qgis/QGIS/issues/23730) | [Commit d98fe9f](https://github.com/qgis/QGIS/commit/d98fe9f989f3b0677282acdf2ba99f4aa4fa08cc) | Não \-- muito intrusivo |
| \[layout\] Fazer com que o botão \"mostrar contagem de feições\" se aplique a todos os índices selecionados | [#37194](https://github.com/qgis/QGIS/issues/37194) | [Commit 671cebc](https://github.com/qgis/QGIS/commit/671cebcf817e2b6fc17ce0307edf7fa377b665d3) | Não \-- muito intrusivo |
| Correção para a configuração de contêiner \"mostrar como caixa de grupo\" que é perdida ao fechar o diálogo de propriedades da camada | [#37205](https://github.com/qgis/QGIS/issues/37205) | [Commit 803f507](https://github.com/qgis/QGIS/commit/803f507d45f99534dbc03ab5300e6137da36cd59) | N/A |
| Usar uma linguagem ainda mais firme para dissuadir os usuários de criarem projeções personalizadas usando strings Proj | [#37204](https://github.com/qgis/QGIS/issues/37204) | [Commit 7ec4968](https://github.com/qgis/QGIS/commit/7ec4968aa9dcb2107b00c1caaeb6ae575498bc3c) | Nenhuma alteração de string \-- |
| Usar a terminologia \"marcadores\" consistentemente no elemento de preenchimento por centróide | [#37106](https://github.com/qgis/QGIS/issues/37106) | [Commit 2596b6b](https://github.com/qgis/QGIS/commit/2596b6be858a17533d1e16fca8ff8afc5d222564) | Nenhuma alteração de string \-- |
| Correções para o tratamento de listas numeradas na API dox/PyQGIS | não relatado | [Commit 74400c7](https://github.com/qgis/QGIS/commit/74400c7ff88d563dad74dad41860f9b603214973) | Não |
| Corrigir referências cruzadas na documentação do PyQGIS | não relatado | [Commit 81a9db9](https://github.com/qgis/QGIS/commit/81a9db9f57706cba9b11e4372dd1bf50fcd7bc6a) | Não |
| \[layouts\] Corrigir ordem de classificação da tabela de atributos combinada com filtro de feições resultando em tabelas vazias | [#36341](https://github.com/qgis/QGIS/issues/36341) | [Commit 24897ab](https://github.com/qgis/QGIS/commit/24897ab86a7f11be196d8d705fa3307b05e0e53d) | N/A |
| Corrigir a renderização de linhas de chamada para rótulos rotacionados | [#36681](https://github.com/qgis/QGIS/issues/36681) | [Commit 2bb4aad](https://github.com/qgis/QGIS/commit/2bb4aad8c9b7238bd6ff6dc9a90a28c8625e859e) | N/A |
| Corrigir o tratamento de saída do grass em modelos de Processamento | [#36379](https://github.com/qgis/QGIS/issues/36379) | [Commit ef19911](https://github.com/qgis/QGIS/commit/ef19911f1132dc5720a4068f059a0322d7511e2b) |  |
| Corrigir conjuntos de dados vetoriais simplificados incorretamente para retângulos em algumas visualizações de SRC | [#36898](https://github.com/qgis/QGIS/issues/36898) | [Commit 47fba10](https://github.com/qgis/QGIS/commit/47fba106dd9d057e6691dcca392efacbe31ad9ff) | Não \-- muito intrusivo |
| Corrigir formatação de item de lista na documentação do PyQGIS | não relatado | [Commit 84ec481](https://github.com/qgis/QGIS/commit/84ec481aa8f3d3bb487272122414c765e77a2ea2) | N/A |
| [processing] Corrigir entrada manual de valores de extensão no elemento | [#36787](https://github.com/qgis/QGIS/issues/36787) | [Commit ccc34c7](https://github.com/qgis/QGIS/commit/ccc34c76e714e5f6f87d2a329ca048896eb4c87f) | N/A |
| [decorations] Usar um cálculo de comprimento elipsoidal adequado ao calcular o tamanho da decoração da barra de escala | [#28407](https://github.com/qgis/QGIS/issues/28407) | [Commit af19cea](https://github.com/qgis/QGIS/commit/af19cea5acc90a6cc19d116dd35739059d0c5f83) | [PR 36718 Commit a91309d](https://github.com/qgis/QGIS/pull/36718/commits/a91309ddbc0a430dc3bbcf48070bc565296ac551) |
| Corrigir coleta de tipos de geometria de triângulo após a tesselação | [#36638](https://github.com/qgis/QGIS/issues/36638) | [Commit df46fba](https://github.com/qgis/QGIS/commit/df46fba33823415b8310c986795f8c51550a0fa6) | Não \-- muito intrusivo |
| Corrigir falha ao gravar tipo de geometria de triângulo via QgsVectorFileWriter | [#36638](https://github.com/qgis/QGIS/issues/36638) | [Commit e0c03f9](https://github.com/qgis/QGIS/commit/e0c03f9f0848490f358876ae5be6973961700bc9) | Não \-- muito intrusivo |
| Corrigir degradação nos resultados da tesselação | [#37077](https://github.com/qgis/QGIS/issues/37077) | [Commit 61e7a5f](https://github.com/qgis/QGIS/commit/61e7a5fc90154bd4d35fea7d6cbd413ce61fa02e) | N/A |
| Corrigir string de subconjunto de camada ignorada quando o OGR recusa a aceitar uma expressão de solicitação de feição compilada | [#37073](https://github.com/qgis/QGIS/issues/37073) | [Commit b5b4221](https://github.com/qgis/QGIS/commit/b5b42218af5cbfca82f3b0a4d5a521e3d330f550) | [PR 36718 Commit f486cf6](https://github.com/qgis/QGIS/pull/36718/commits/f486cf6e6dadb2d0690f167620c90f4efddb3c4a) |
| [legends] Corrigir renderização corrompida de legenda definida por dados no designer de leiaute | [#36765](https://github.com/qgis/QGIS/issues/36765) | [Commit 8d00ae8](https://github.com/qgis/QGIS/commit/8d00ae8638a09cb9a4c9ecd5d1fec3b352050cdd) | Não \-- muito intrusivo |
| Evitar alguns avisos de inicialização do QGIS | não relatado | [Commit 013f682](https://github.com/qgis/QGIS/commit/013f682bd3c6addd163a78d3776c578ae37377c6) | N/A |
| Colocar a aba 3d nas propriedades do vetor na posição correta | [#35010](https://github.com/qgis/QGIS/issues/35010) | [Commit ce9f5194](https://github.com/qgis/QGIS/commit/ce9f519468d46bb6fe6dd0bc68efd7d58129be68) | N/A |
| Corrigir aba 3d não ser ativada ao reabrir as propriedades da camada vetorial | [#35011](https://github.com/qgis/QGIS/issues/35011) | [Commit 3c0ecbf](https://github.com/qgis/QGIS/commit/3c0ecbfd79e1924cd01143324cdc26fe4a68f748) | N/A |
| [labeling] Corrigir posicionamento incorreto de etiqueta após mover uma etiqueta \'não posicionada\' | não relatado | [Commit cbfb7f4](https://github.com/qgis/QGIS/commit/cbfb7f4ce25e10aab5f7b8cee147afb801042704) | [PR 36718 Commit 9189dec](https://github.com/qgis/QGIS/pull/36718/commits/9189dec7633b2eb6a1075bb35c2f90f6b90ba63a) |
| Não bloquear a criação de novos geopackages no diálogo Salvar como vetor | não relatado | [Commit 8ccd127](https://github.com/qgis/QGIS/commit/8ccd127f4d8bf66fb04b6484147ed116acf66d91) | N/A |
| [browser] Refinar o método refreshConnections para evitar o acionamento de uma atualização completa de TODO o conteúdo do navegador | [#37007](https://github.com/qgis/QGIS/issues/37007) | [Commit a9d6b04](https://github.com/qgis/QGIS/commit/a9d6b04f776b80acd1a97f48c7ed10e3599618b6) | Não \-- muito intrusivo |
| [3d] Ao mostrar arestas, a altura do polígono definida por dados não era contabilizada | não relatado | [Commit e516231](https://github.com/qgis/QGIS/commit/e516231bb2854405ea78a0cec40ad96295e9f8c6) | N/A |
| Correções para o modo de rotulagem \"Mostrar tudo\" | não relatado | [Commit 2b91bd0](https://github.com/qgis/QGIS/commit/2b91bd0cafff66f14ceb49b104bf2f2cc6ae714d) | N/A |
| [3d] Corrigir reprojeção de feições para não mostrar nenhuma feição | [#34824](https://github.com/qgis/QGIS/issues/34824) | [Commit 62bd026](https://github.com/qgis/QGIS/commit/62bd0267439a65f94a5cd9cb886bbb4e4780cdf0) | N/A |
| [processing] Adicionar configuração de metadados para parâmetros de destino de arquivo para evitar linha de comandos de confirmação de substituição de arquivo | [#37011](https://github.com/qgis/QGIS/issues/37011) | [Commit e81af2c](https://github.com/qgis/QGIS/commit/e81af2c9e10dc2a2e220c815cb9e531f7dba838d) | N/A |
| Evitar renderização com antialiasing incorreto de determinados objetos (como etiquetas de mapa) quando não desejado | [#36964](https://github.com/qgis/QGIS/issues/36964) | [Commit bab83844](https://github.com/qgis/QGIS/commit/bab838444cb55fc479d2f3dfa3b19d8ce80e73af) | Não \-- muito intrusivo |
| Garantir que os campos exigidos por planos de fundo de símbolo de marcador para etiquetas sejam obtidos durante a renderização | [#36944](https://github.com/qgis/QGIS/issues/36944) | [Commit 8fb8e45](https://github.com/qgis/QGIS/commit/8fb8e45d516611f09bf28e3832c3c6214f16c4a2) | Não \-- muito intrusivo |
| \"Corrigir botões de recursos \"\"zoom\"\" e \"\"flash\"\" não têm efeito ao abrir o modo de filtro no formulário de atributos\" | [#34506](https://github.com/qgis/QGIS/issues/34506) | [Commit 6b2795](https://github.com/qgis/QGIS/commit/6b27958948db2c88ae72b0b9ff99fc8aa8522bf2) | N/A |
| Evitar imagens em miniatura de projeto corrompidas em algumas circunstâncias | não relatado | [Commit f404e6e](https://github.com/qgis/QGIS/commit/f404e6e162df954ffb200d550b6c32375b7270c1) | N/A |
| Focar automaticamente a caixa de pesquisa ao abrir o diálogo \"adicionar camada à legenda\" | [#36905](https://github.com/qgis/QGIS/issues/36905) | [Commit 019e494](https://github.com/qgis/QGIS/commit/019e494f1d61851ea192900a2cc9cce460d1ea73) | não crítico |
| [processing] Definir o tipo de camada de saída correto para o algoritmo Ponto para camada | [#36941](https://github.com/qgis/QGIS/issues/36941) | [Commit 7ee85cd](https://github.com/qgis/QGIS/commit/7ee85cd93cb5e0b623feaad2ef1ce9ea8f654bac) | N/A |
| \"Limitar o escopo do atalho Ctrl+C para copiar feições para a tela e para o console Python para o elemento de console\" | [#27035](https://github.com/qgis/QGIS/issues/27035) (muitos outros também) | [Commit 873716c](https://github.com/qgis/QGIS/commit/873716c6fa17298868060a6517205ad7bea78a72) | Não \-- muito intrusivo |
| Lembrar as posições da janela do designer de leiaute | [#36907](https://github.com/qgis/QGIS/issues/36907) | [Commit 97d31d0](https://github.com/qgis/QGIS/commit/97d31d025fe2264afadcf6afcb3eb6ebcfe9e91d) | não crítico |
| Corrigir interrupção ao aplicar zoom excessivo em etiquetas | [#36346](https://github.com/qgis/QGIS/issues/36346) | [Commit 3aa5e56](https://github.com/qgis/QGIS/commit/3aa5e56d3c3dbb61f2a28c4874593aa401957ed3) | [Commit a22635b](https://github.com/qgis/QGIS/commit/a22635bb64ae6d2a46715bd1208463e22b6080ae) |
| [processing] Permitir que a camada pai seja especificada para entradas de mapeamento de campos em modelos | [#26493](https://github.com/qgis/QGIS/issues/26493) | [Commit b8d4a39](https://github.com/qgis/QGIS/commit/b8d4a39b58465f93f45ed886e77411c194f44132) | Não \-- muito intrusivo |
| Corrigir posicionamento da seta do menu \'limpar tudo\' da barra de mensagem em telas hidpi | não relatado | [Commit 8a9975b](https://github.com/qgis/QGIS/commit/8a9975b4ff6b7a8a79bef05230db28754500fa40) | não crítico |
| Sempre atualizar os repositórios de complementos quando acionado manualmente pelo usuário | [#34351](https://github.com/qgis/QGIS/issues/34351) | [Commit 98603b7](https://github.com/qgis/QGIS/commit/98603b78660e05334c7b34ea3722533164f9553b) | [PR 36718 Commit 0fcf6dc](https://github.com/qgis/QGIS/pull/36718/commits/0fcf6dc08289fb549c9bace24a70ed4a50bdd959) |
| [3d] Expor o provedor de algoritmos 3d para Python | [#36661](https://github.com/qgis/QGIS/issues/36661) | [Commit 1f835df](https://github.com/qgis/QGIS/commit/1f835dfa9af51204ea1182df7bf722d84b223645) | Não \-- muito intrusivo |
| [symbology] Não forçar saída rasterizada ao exportar preenchimentos de padrão de pontos | [#16100](https://github.com/qgis/QGIS/issues/16100) | [Commit 23396b7c](https://github.com/qgis/QGIS/commit/23396b7c864d00fc164db8c80d704a1ffc430ac1) | Não \-- muito intrusivo |
| [layouts] Não atualizar a tela do mapa várias vezes durante exportações de atlas | [#30144](https://github.com/qgis/QGIS/issues/30144) | [Commit 57519e9](https://github.com/qgis/QGIS/commit/57519e9faa95fbfe6196134d9128caee48cb4b84) | não crítico |
| [processing] Corrigir avaliação dupla do parâmetro de saída de reprojetar | [#30095](https://github.com/qgis/QGIS/issues/30095) | [Commit adeca2f](https://github.com/qgis/QGIS/commit/adeca2f586203913ae3702531b32579ed4c14344) |  |
| Corrigir mensagem de aviso incorreta ao desativar a pré-visualização do atlas | não relatado | [Commit 3b0af960](https://github.com/qgis/QGIS/commit/3b0af960dd90af15cbe32e2fd7642408031e70f5) | N/A |
| Acelerar operações da barra de mensagens quando muitas mensagens são exibidas | [#29698](https://github.com/qgis/QGIS/issues/29698) | [Commit 5dd29f0](https://github.com/qgis/QGIS/commit/5dd29f065e57fde532a21ae1bc9311aef9378455) | Não \-- muito intrusivo |
| Corrigir cálculo de retângulo envolvente mínimo orientado incorreto em alguns casos | [#36632](https://github.com/qgis/QGIS/issues/36632) | [Commit 97d0988](https://github.com/qgis/QGIS/commit/97d098884a7889346739d61bd9048e9dcf942d11) | [PR 36718 Commit 68c6a0e](https://github.com/qgis/QGIS/pull/36718/commits/68c6a0e31dc58fa23621e872739df9efded6e6b7) |
| Garantir que a opacidade do símbolo seja sempre ignorada para seleções | [#27859](https://github.com/qgis/QGIS/issues/27859) | [Commit 4de6a53](https://github.com/qgis/QGIS/commit/4de6a53235a6f7bd657c60d4f4d7160ed371d9df) | [PR 36718 Commit 99eb710](https://github.com/qgis/QGIS/pull/36718/commits/99eb710f89be0c6adc9acfdd888e366e6f2b796f) |
| Corrigir ordem de organização aleatória de símbolos no diálogo Exportar símbolo | [#20572](https://github.com/qgis/QGIS/issues/20572) | [Commit 987310f](https://github.com/qgis/QGIS/commit/987310fe90de2b21deb5c2564eb051e1d72548b2) | [PR 36718 Commit bfa6058](https://github.com/qgis/QGIS/pull/36718/commits/bfa60586e10735a6b670cd349dd8b9efd2ab2762) |
| Permitir limpar o campo de ponderação do mapa de calor | [#20256](https://github.com/qgis/QGIS/issues/20256) | [Commit 3961fa2](https://github.com/qgis/QGIS/commit/3961fa26f53e411c5c83b50e006df739ebda4c3e) | [PR 36718 Commit d2600d6](https://github.com/qgis/QGIS/pull/36718/commits/d2600d6d2cb765cb0641347ac342a74f663e4ba5) |
| Marcar o algoritmo \'Merge Layers\' do SAGA como possuidor de problemas conhecidos | [#36375](https://github.com/qgis/QGIS/issues/36375) | [Commit f676c821](https://github.com/qgis/QGIS/commit/f676c821d9d9ff2d6e509d881ba2ea1853a34051) | N/A |
| Contornar um problema atípico do Qt a montante, onde um renderizador com um pincel semitransparente sem padrão sólido aplica incorretamente a opacidade do pincel à caneta ao exportar para dispositivos de impressão | [#36580](https://github.com/qgis/QGIS/issues/36580) | [Commit 38c8218](https://github.com/qgis/QGIS/commit/38c82187a65d8b4833f2c633a69a4d937a8725eb) | [PR 36718 Commit a562b67](https://github.com/qgis/QGIS/pull/36718/commits/a562b678438d26c1f80486fdfff422d70c8c6329) |
| Melhorar a mensagem de monitoramento de complementos e a experiência do usuário (UX) | não relatado | [Commit 150b373](https://github.com/qgis/QGIS/commit/150b373c7ae61c0548ab0803f9b30a36b15e7ab4) | Não \-- muito intrusivo |
| \"\[layouts\] Avisar ao pré-visualizar um atlas e encontrar uma feição sem geometria, quando um ou mais mapas estiverem definidos para serem controlados pela feição do atlas\" | [#36556](https://github.com/qgis/QGIS/issues/36556) | [Commit 6ce84d2](https://github.com/qgis/QGIS/commit/6ce84d2c347f49c9aae0c1953e2b2529228db430) | Não \-- muito intrusivo |
| Evitar avisos do proj \'object is not a concatenated operation\' | não relatado | [Commit 6baa209](https://github.com/qgis/QGIS/commit/6baa209285f452e5996537b1b0f1b5d924d5c59b) |  |
| \"Corrigir perda da definição de SRC em camadas de memória se não houver uma autoridade associada a ela\" | [#36241](https://github.com/qgis/QGIS/issues/36241) | [Commit e23a49a](https://github.com/qgis/QGIS/commit/e23a49a6b858cad9373c3bfb9ad66525622ce9ee) | [PR 36718 Commit c9350eb](https://github.com/qgis/QGIS/pull/36718/commits/c9350eb7439a29ac8ff3734cd7866f2403e3646e) |
| Implementa detecção de índice espacial para o provedor OGR | [#30530](https://github.com/qgis/QGIS/issues/30530) | [Commit f20801a](https://github.com/qgis/QGIS/commit/f20801a8bb3f23576e5e0d2abc6d3229e5044200) | [PR 36718 Commit 536906e](https://github.com/qgis/QGIS/pull/36718/commits/536906ec6375b70d88767e58a08550369a25d1a0) |
| Corrige título da caixa de diálogo incorreto para propriedades da camada raster | [#35510](https://github.com/qgis/QGIS/issues/35510) | [Commit 2099261](https://github.com/qgis/QGIS/commit/2099261230f82c5cd4439538e38754947c8f6bd6) | [PR 36718 Commit e809f48](https://github.com/qgis/QGIS/pull/36718/commits/e809f48cb9aaf03dfe8671c2d885f99b4a91922b) |
| Não tentar identificar SRCs criados apenas para definições de elipsoide | não relatado | [Commit 15b318b](https://github.com/qgis/QGIS/commit/15b318b50de9131ed1dd6bbf73ae5eb7572579a7) | Não \-- muito intrusivo |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Nyall Dawson](https://north-road.com/)
### Recurso: Correções de problemas por Denis Rouzaud
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| permitir a ordenação da tabela de atributos por campo não listado na tabela | [#25671](https://github.com/qgis/QGIS/issues/25671) | [PR #36236](https://github.com/qgis/QGIS/pull/36236) | N/A |
| corrigir dependências da árvore de camadas (exibição de símbolos e camada principal) | não relatado | [PR #37000](https://github.com/qgis/QGIS/pull/37000) | N/A |
| corrigir o editor de expressão: a verificação de sintaxe falha se a tabela estiver vazia | [#37100](https://github.com/qgis/QGIS/issues/37100) | [PR #37137](https://github.com/qgis/QGIS/pull/37137) | N/A |
| corrigir a definição de feição no elemento de pré-visualização de expressão | [#37214](https://github.com/qgis/QGIS/issues/37214) | [PR #37221](https://github.com/qgis/QGIS/pull/37221) | N/A |
| Congelamento ao exibir a tabela de atributos de camada WFS | [#37224](https://github.com/qgis/QGIS/issues/37224) | ainda não corrigido | N/A |
| Buscas em tabelas com mais de 100 entradas mostram valor incorreto nas partes do formulário de Referência de Relação | [#37266](https://github.com/qgis/QGIS/issues/37266) | [PR #37280](https://github.com/qgis/QGIS/pull/37280) | [PR #37286](https://github.com/qgis/QGIS/pull/37286) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Denis Rouzaud](https://www.opengis.ch/)
### Feição: Correções de bugs por Audun Ellertsen
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Suporte do SpatiaLite para importação de camadas com campos binários | [#36705](https://github.com/qgis/QGIS/issues/36705) | [PR #36744](https://github.com/qgis/QGIS/pull/36744) | N/A |
| Suporte do PostGIS para importação de camadas com campos binários | [#36705](https://github.com/qgis/QGIS/issues/36705) | [PR #36708](https://github.com/qgis/QGIS/pull/36708) | [PR #36720](https://github.com/qgis/QGIS/pull/36720) |

Este recurso foi financiado por [Kongsberg Digital](https://www.kongsberg.com/digital/)

Este recurso foi desenvolvido por [Audun Ellertsen](https://github.com/audun/)

{{<content-end >}}
