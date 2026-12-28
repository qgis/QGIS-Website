---
HasBanner: false
draft: false
releaseDate: '2024-10-25'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.40
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.40{#changelog340 }
![](images/projects/83f1bc659777bc49e8e237625dfaa08f054e929c.png)

Data de lançamento: 25-10-2024

O Projeto QGIS tem o prazer de anunciar o lançamento do QGIS 3.40, aprimorando as capacidades da plataforma para profissionais e entusiastas de geoinformação e sublinhando o compromisso de capacitar seus usuários com ferramentas inovadoras para a descoberta espacial.

Esta versão incorpora grandes avanços na funcionalidade de gerenciamento de cores, conforme descrito na [QEP283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283), com a introdução do suporte a cores CMYK e a definição de perfis de cores do International Color Consortium (ICC) para uso em widgets, expressões e fluxos de trabalho orientados à cartografia, para garantir uma representação precisa das cores em diferentes tipos de mídia.

Além disso, o QGIS agora inclui integração nativa com fontes de dados [STAC](https://stacspec.org/en/) para facilitar o acesso a fontes de dados remotas através do navegador QGIS. A nova funcionalidade permite o armazenamento de expressões e métodos PyQGIS personalizados diretamente nos arquivos de projeto, oferecendo aos usuários maior flexibilidade em seus processos de manipulação de dados. Esta funcionalidade também proporcionará novas oportunidades para recursos de automação aprimorados e certamente impulsionará a produtividade e facilitará uma colaboração mais perfeita para as equipes.

Esta versão também inclui uma vasta gama de outros novos recursos que incluem melhorias na rotulagem, visões 3D, rede, tabelas de atributos e muitos outros.

Para um tour rápido por todas as novas funcionalidades introduzidas, você pode assistir ao [vídeo de destaques no YouTube](https://www.youtube.com/watch?v=2Pk-etS1HNo).

[![](https://img.youtube.com/vi/2Pk-etS1HNo/0.jpg)](https://www.youtube.com/watch?v=2Pk-etS1HNo)

O QGIS é um esforço comunitário e gostaríamos de estender um agradecimento especial aos desenvolvedores, documentadores, testadores e às muitas pessoas que dedicam seu tempo e esforço (ou financiam pessoas para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou contribuir para tornar o QGIS ainda mais incrível, visite [QGIS.ORG](https://qgis.org) e dê uma mãozinha!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras, grandes ou pequenas, para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, por favor visite nossa [página de membros mantenedores](https://qgis.org/en/site/about/sustaining_members.html) para mais detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar os esforços de correção de bugs. Uma lista completa dos patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" level="flagship" >}}

[Clique aqui para ver todos os nossos membros mantenedores]({{< ref "/funding/membership/members.md" >}})

O QGIS é um software livre e você não tem obrigação de pagar nada para usá-lo - na verdade, queremos incentivar as pessoas em todo o mundo a usá-lo, independentemente de seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.
## Ferramentas de mapa
### Recurso: Respeitar o datum vertical da camada/projeto nos resultados de identificação
Quando uma camada vetorial e o projeto possuem datums verticais presentes, e eles diferem, inclua também o valor Z transformado para as feições identificadas no datum do projeto.

![](images/entries/2249cc72d87c0b0542213451037df8bbefbad6ba.webp)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Apresentar relações de referência na ferramenta de informações
Em versões anteriores do QGIS, apenas relações referenciadas (feições relacionadas para as quais a feição atual aponta) eram apresentadas aos usuários ao explorar uma feição com a ferramenta de informações. O suporte para apresentar relações de referência (feições relacionadas pelas quais a feição atual é referenciada) agora é suportado em um nível de aninhamento arbitrário.

Além disso, várias atualizações para o manuseio de feições relacionadas na ferramenta de identificação foram adicionadas, incluindo:
- prevenção de referências de relação duplicadas
- carregar relações apenas na expansão de um nó (evitando uma 'explosão' no carregamento de referências relacionadas)
- alternância de controle para habilitar ou desabilitar referências de relação
- um item de menu contextual para "Identificar Feição" para carregar uma feição relacionada aninhada na raiz do contexto da ferramenta de identificação

![](images/entries/c9580e44b7f4f2ec945843c468b661ded749b8a5.webp)

Este recurso foi desenvolvido por [Even Rouault](https://github.com/rouault)
## Interfaçe de usuário
### Recurso: Opcionalmente redimensionar automaticamente todas as colunas por padrão ao abrir uma tabela de atributos
Uma nova opção na aba Fontes de dados do diálogo Opções (aberto através do menu Configuração) configurará o QGIS para sempre redimensionar as colunas de uma tabela de atributos para ajustar ao conteúdo quando ela for aberta.

![](images/entries/eb2cc3cadf1ebb453de585e564fb0a56ff1c6ccf.gif)

Este recurso foi desenvolvido por [Ben Wirf](https://github.com/benwirf)
### Recurso: Botão Duplicar no Diálogo de Ações
Um botão duplicar foi adicionado ao diálogo de ações nas propriedades da camada.

![](images/entries/6f0479c9233e8193625e98494da97029a6d0d30b.webp)

Este recurso foi desenvolvido por [Speedrace4](https://github.com/Speedrace4)
## Simbologia
### Recurso: Fornecer categorias de estilo para camadas raster
O QGIS agora suporta categorias para copiar propriedades e estilos entre camadas raster (em vez de simplesmente forçar o uso de `AllStyleCategories` como antes), e agora inclui categorias de dados raster para:
- `LayerConfiguration`
- `Temporal`
- `Elevation`
- `MapTips`
- `Notes`
- `CustomProperties`
- `Symbology`
- `Rendering`

Além disso, esses estilos são suportados nas funcionalidades de importação e exportação dos arquivos de definição e estilo de camada QML/SLD, tornando o gerenciamento de camadas raster mais consistente com a experiência do usuário para camadas vetoriais.

![](images/entries/0a6aeadd40690988d3560966b673045e568f86a7.webp)

Este recurso foi financiado pelo [Cantão de Solothurn](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Este recurso foi desenvolvido por [Dave Signer (OPENGIS.ch)](https://opengis.ch)
### Recurso: Adicionar tipo de camada de símbolo "Referenciamento Linear"
Este novo tipo de camada de símbolo permite posicionar etiquetas de texto a intervalos regulares ao longo de uma linha (ou em posições correspondentes a vértices existentes). As posições podem ser calculadas usando distâncias cartesianas ou interpoladas a partir de valores z/m.

A funcionalidade inclui:
- As etiquetas podem ser posicionadas usando distâncias 2D cartesianas fixas, em espaçamento regular interpolado linearmente calculado usando os valores Z ou M nas geometrias, ou em vértices existentes
- As etiquetas podem mostrar a distância total acumulada ou o valor Z/M interpolado linearmente
- Usa o renderizador de texto para desenhar etiquetas, de modo que toda a gama de funcionalidades esteja disponível para as etiquetas (incluindo buffers, sombras, etc.)
- Usa as classes de formato numérico do QGIS para formatar números como strings, para que os usuários tenham gama completa de opções de personalização para, por exemplo, casas decimais
- Uma configuração opcional "ignorar múltiplos de". Se definido, as etiquetas que forem um múltiplo deste valor serão ignoradas. Isso permite a construção de etiquetas de referência complexas, por exemplo, onde um símbolo possui duas camadas de símbolos de referência linear, uma configurada para rotular a cada 100m em uma fonte pequena, ignorando múltiplos de 1000, e uma segunda configurada para rotular a cada 1000m em uma fonte grande e negrito
- As etiquetas são renderizadas usando um ângulo calculado pela média da polilinha, para que dentes afiados e pequenos não resultem em rotação de etiqueta indesejada
- Opcionalmente, marcadores podem ser colocados em pontos referenciados na polilinha, usando um símbolo de marcador completo do QGIS (isso permite, por exemplo, mostrar um hachurado no ponto rotulado, para uma linha no estilo "régua")
- Controle definido por dados sobre os intervalos de posicionamento, configuração de ignorar múltiplos, visibilidade do marcador e comprimento do cálculo do ângulo médio

Notas:
- Ao usar o posicionamento ou etiquetas baseados em distância, as distâncias são calculadas usando apenas 2D, cálculos cartesianos baseados no SRC da camada original. Isso poderia potencialmente ser estendido no futuro para expor opções para distâncias cartesianas 3D ou cálculos de distância elipsoidal.

![](images/entries/ac3d8027aaa1dce55a600831bbe0a51d890f9206.webp)

Este recurso foi financiado pelo [Grupo de Usuários do QGIS Suíço](https://www.qgis.ch/de/)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Implementar interpolação de gradiente de cores para CMYK
Este recurso foi financiado por Bordeaux Métropôle

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
### Recurso: Pré-visualização de cores CMYK
Pré-visualizações de cores CMYK exibirão o valor da cor usando uma lista de valores de ponto flutuante

![](images/entries/bf96aab2e61c942bc43fbdab4f00d3f90ad5818d.webp)

Este recurso foi financiado pela Métropôle de Bordeaux

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
### Recurso: Selecionar componente de cor como ponto flutuante
O elemento de cor do QGIS agora suporta a seleção do componente de cor como um valor de ponto flutuante com 2 casas decimais

![](images/entries/ac91b68a5cbaf6376aa12091077f7b5133d2049b.webp)

Este recurso foi financiado por Bordeaux Métropôle

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
### Recurso: Permitir símbolos de marcador de ponto final para o estilo de balão de chamada
Permite renderizar um símbolo de marcador abaixo do ponto final do balão de chamada. Projetado para permitir que balões de chamada reproduzam a mesma aparência visual dos itens de estrutura de anotação mais antigos.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Buffers para símbolos de marcador
O QGIS agora inclui "buffers" para símbolos de marcador. Assim como os buffers de etiquetas, os buffers de marcador são um efeito de halo ao redor dos símbolos de marcador projetados para tornar o símbolo mais legível contra diferentes fundos.

Os buffers são definidos em nível de símbolo (não por camada de símbolo), e são calculados e desenhados usando a forma de TODAS as camadas de símbolo no marcador. Isso os torna super fáceis de configurar, pois obter o resultado equivalente manualmente exigiria muitas camadas de símbolo duplicadas e configurações duplicadas entre elas!

Esta alteração foi projetada para preencher uma das (muito poucas!) lacunas de simbologia grandes restantes entre o ArcMap e o QGIS, onde o ArcMap tem suporte para "halos" de marcadores de cor sólida há décadas.

![](images/entries/391b7def075a5dcdc026d0e625bb3f6483bc580a.webp)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Suportar tolerâncias para valores de pixel QgsRasterTransparency
Permite que pixels com componentes de cor logo fora dos valores RGB especificados também sejam tratados como pixels transparentes

Útil para fotografias ou rasters compactados onde um intervalo de valores de cor precisa ser tornado transparente.

![](images/entries/73a7b62e6c22c27056a35c9d827f8ac3955f7b57.webp)

Este recurso foi financiado por [Middle Third Geological](https://www.linkedin.com/in/deryk-forster-44a415104/?original_referer=https%3A%2F%2Fwww%2Egoogle%2Ecom%2F&originalSubdomain=au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Anotações
### Recurso: Atualização automática de anotações em SVG e de texto para itens de camada de anotação no carregamento do projeto
Melhoramos o fluxo de trabalho para esses projetos com itens de anotação mais antigos. Nas versões anteriores do QGIS, os itens de anotação mais antigos (texto, html, svg e formulário) não haviam sido migrados para o novo framework, impactando assim os fluxos de trabalho. No 3.40, focamos nos itens de maior prioridade, texto e svg, portanto agora o framework foi atualizado e a funcionalidade ausente foi adicionada. Agora, ao carregar projetos antigos, quaisquer anotações antigas em SVG e texto serão convertidas automaticamente (de forma silenciosa) para os tipos mais recentes de itens de anotação de imagem e de texto retangular.
- Vários bugs foram corrigidos ao longo do caminho e estas funções adicionais foram adicionadas:
- Chamadas para anotações, incluindo texto em ponto, texto retangular e anotações de imagem.
- Símbolo de marcador a ser desenhado como parte do estilo de chamada de "balão"
- "Camada de visibilidade" associada para anotações
- Elemento de editor de texto rico para permitir a criação interativa de conteúdo html para texto em ponto e texto retangular
- Limpeza da interface

Este recurso foi financiado pelo [Programa de Subsídios do QGIS 2024](https://github.com/qgis/PSC/issues/60)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Adicionar suporte a chamadas para texto de ponto, texto retangular e itens de imagem
Permite criar linhas de chamada (ou chamadas em balão) que vinculam o texto a um local no mapa. Para criar uma chamada, os usuários selecionam o item de texto e arrastam o nó x central até o ponto final desejado da chamada.

Os estilos de chamada podem ser modificados através do painel de estilização da camada.

![](images/entries/87e3c18cbb4eb5bdb2ee4a2a690ffbb1f6ae2bde.webp)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Adicionar opção de camada vinculada para camadas de anotação
Em consonância com a [QEP\#269](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/269), uma nova configuração "Camada vinculada" foi adicionada à página de renderização para camadas de anotação. Isso permite que os usuários definam opcionalmente uma camada de visibilidade vinculada para a camada de anotação. Se definida, as anotações serão desenhadas apenas quando a camada vinculada estiver visível no mapa.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Adicionar tipo de item de anotação de imagem
Pode renderizar imagens SVG ou raster como itens em uma camada de anotação. As opções estão presentes para:
- Bloquear a proporção da tela da imagem
- Desenhar com um símbolo de fundo
- Desenhar com um símbolo de borda
- Imagens vinculadas ou embutidas
- Renderizar com tamanhos dependentes de escala ou tamanhos fixos

![](images/entries/14d168314617843058d4cfe38b8c15abb96114b4.webp)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Rótulo
### Recurso: Suportar alinhamento horizontal em rótulos HTML
Para rótulos multilinha, isso permite o uso de:
- Atributos HTML
- CSS "text-align: xxx"
- Algumas tags de texto HTML

Os alinhamentos suportados são esquerdo (left), direito (right), centralizado (center) e justificado (justify)

O alinhamento horizontal pode ser usado em todos os contextos onde o texto HTML é renderizado, EXCETO para rótulos curvos (já que eles são restritos a texto de linha única)

Este recurso foi financiado pela Cidade de Freiburg im Breisgau

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Formatação de cabeçalho HTML em rótulos HTML
O suporte a tags de cabeçalho (h1/h2/.../h6) e formatação associada em rótulos HTML agora é suportado.

Este recurso foi financiado pela Cidade de Freiburg im Breisgau

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Adicionar suporte para word-spacing CSS em rótulos HTML
O suporte para CSS word-spacing em rótulos HTML e outros locais onde a formatação de texto HTML é aceita foi adicionado ao QGIS, permitindo o uso de regras CSS como "word-spacing: 12" para aumentar o espaçamento entre palavras em uma seção de texto HTML. O espaçamento entre palavras é sempre tratado como estando em unidades de ponto.

Este recurso foi financiado pela Cidade de Freiburg im Breisgau

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Implementação de regras do motor de rotulagem
Em consonância com a [QEP\#299](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/299), um novo framework de API foi implementado para definir regras avançadas do motor de rotulagem em um projeto, implementando 4 tipos iniciais de regras:
- QgsLabelingEngineRuleMinimumDistanceLabelToFeature: evita que rótulos sejam colocados muito *perto* de feições de uma camada diferente
- QgsLabelingEngineRuleMaximumDistanceLabelToFeature: evita que rótulos sejam colocados muito *longe* de feições de uma camada diferente
- QgsLabelingEngineRuleMinimumDistanceLabelToLabel: evita que rótulos sejam colocados muito perto de rótulos de uma camada diferente
- QgsLabelingEngineRuleAvoidLabelOverlapWithFeature: evita que rótulos sejam colocados sobrepondo feições de uma camada diferente

Note que as primeiras 3 regras exigem uma compilação baseada em GEOS &gt;= 3.10, e não estão disponíveis para compilações GEOS mais antigas.

Também foi implementado um registro para armazenar classes de regras disponíveis e a serialização de regras e configurações em projetos QGIS.

![](images/entries/f65ac82ccaa14f9017904db8badb25afc6e87bc5.webp)

Este recurso foi financiado por Rubicon Concierge Real Estate

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Suportar tags img no texto de rótulo HTML
Permite o uso de tags img no conteúdo do rótulo HTML. A seguinte lógica é aplicada:
- O caminho da imagem é definido através do atributo src="xxx". Caminhos locais, HTTP e codificados em base64 são permitidos
- Qualquer formato de imagem legível pelo QGIS pode ser usado
- Os tamanhos das imagens podem ser especificados através dos atributos width="\#\#" e height="\#\#". Se a largura ou a altura não forem especificadas, elas serão calculadas automaticamente a partir do tamanho original da imagem
- Se a largura ou a altura forem especificadas, elas serão consideradas como estando em PONTOS
- As configurações de largura/altura do css NÃO são respeitadas (esta é uma limitação do Qt)
- Imagens não são suportadas para rótulos de texto curvo
- As imagens são colocadas apenas em linha, imagens flutuantes não são suportadas

Este recurso foi financiado pela Cidade de Freiburg im Breisgau

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Diagramas
### Recurso: Introduzir diagramas empilhados
Os diagramas empilhados fornecem um método para estruturar múltiplos "Subdiagramas" empilhados adjacentes (horizontal ou verticalmente) para uma única feição, fornecendo um método para criar objetos de diagrama complexos, como pirâmides etárias.

A implementação introduz várias novas configurações para a configuração de diagramas empilhados e subdiagramas, e migrou o diálogo modal de configurações de diagrama para o elemento acoplável Estilização.

![](images/entries/798c8f7ffe9acd928e7df5820212b39f22ef42fd.webp)

Este recurso foi financiado por [Landesamt für Vermessung und Geoinformation (LVG) Vorarlberg em colaboração com o grupo de usuários do QGIS Suíça.](https://vorarlberg.at/-/landesamt-fuer-vermessung-und-geoinformation-l-1)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
## Malha
### Recurso: Adicionar GUI para adicionar camadas de Malha Quantizada
Novos elementos de GUI são fornecidos para carregar fontes de dados e camadas de Malha Quantizada no painel de navegação do QGIS, bem como no Gerenciador de Fonte de Dados.

![](images/entries/9873b9077c396a54266bed908c8b68a46e5ecd5c.webp)

Este recurso foi financiado pelo grupo de usuários suíço do QGIS

Este recurso foi desenvolvido por [David Koňařík](https://github.com/dvdkon)
## Renderização
### Recurso: Suportar múltiplas fontes para tiles vetoriais
As capacidades do QGIS foram estendidas para carregar tiles vetoriais que incluem múltiplas fontes/URLs dentro de uma única definição de estilo.

![](images/entries/c52b6dfb4751aed9c39b719d8d4c44c3eaec3a32.webp)

Este recurso foi desenvolvido por [Denis Rouzaud](https://github.com/3nids)
## Feições 3D
### Recurso: Respeitar as configurações de SRC vertical da camada vetorial em visualizações de mapa 3D
A configuração do SRC vertical no nível da camada será respeitada nas visualizações de mapa 3D, desde que o projeto tenha um SRC 2D não geográfico definido e um SRC vertical definido.

Observe que isso afetará apenas as visualizações de mapa 3D recém-criadas e nenhuma configuração está exposta no momento para os usuários modificarem o SRC para visualizações de mapa 3D existentes.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Distância de recorte de cena 3D
Uma nova opção para definir `gl_clipistance` em visualizações 3D filtrará apropriadamente os vértices de feições que caem fora da extensão designada, recortando efetivamente a visualização em múltiplos planos.

Esta configuração é controlada com os métodos `enableClipping()` e `disableClipping()` em objetos `Qgs3DMapScene`.

![](images/entries/4ec6126f373e56755809edbabc74b0cd5a5ee160.webp)

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)
## Layouts de Impressão
### Recurso: Adicionar suporte à mesclagem de células em tabelas manuais
Permite que células adjacentes sejam mescladas em itens de tabela manual do layout.

No editor de tabela, selecione várias células em formato retangular e, em seguida, no menu Tabela, clique em "Mesclar Células Selecionadas". Células mescladas podem ser desmescladas através da ação de menu "Dividir Células Selecionadas".

![](images/entries/12309cc445c6d00d56ef0f724be0828bb3e094d0.webp)

Este recurso foi financiado por FLYGHT7

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Gerar arquivos PDF/X-4 válidos
Em consonância com a [QEP\#283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283), o QGIS gerará um arquivo PDF/X-4 válido se o espaço de cores tiver sido definido

Este recurso foi financiado por Bordeaux Métropôle

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
### Recurso: Adicionar opção para definir nome de grupo PDF geoespacial para itens
Esta nova configuração, localizada na seção "Renderização" do item de layout, permite que os usuários definam um "nome de grupo" opcional para uso em exportações de PDF geoespacial. Quando definido, um grupo de árvore de camadas correspondente será criado no PDF geoespacial exportado e o item só estará visível quando este grupo estiver verificado.

Isso permite que o conteúdo seja exibido seletivamente como um grupo pelos visualizadores do PDF geoespacial. P.ex., pode permitir que conteúdo de layout extra, como rótulos descritivos ou legendas, seja mostrado apenas quando as camadas do grupo estiverem visíveis, tornando a exportação de PDF geoespacial muito mais flexível.

![](images/entries/a0f64c99c2a62dee9681d01dec7a39d991377a85.webp)

Este recurso foi financiado por Rubicon Concierge Real Estate Services

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar Propriedades da Página ao menu principal do layout
Uma opção de menu para abrir as Propriedades da Página foi adicionada ao menu principal na interface de layout de impressão.

![](images/entries/44407afcb40294680e8aad845bb2cf0060cfe034.webp)

Este recurso foi desenvolvido por [Vedran Stojnović](https://github.com/phidrho)
### Recurso: Adicionar opção de método de escala para barras de escala do layout
Uma nova opção para selecionar um método definido pelo usuário de cálculo da escala do mapa em layouts de impressão é fornecida. Isso expõe opções para calcular a escala:
- ao longo da parte inferior da moldura do mapa
- ao longo do meio da moldura do mapa
- ao longo da parte superior da moldura do mapa
- como uma média de todas as três medidas

Por padrão, novas barras de escala utilizarão o método de média (em vez do método "ao longo da parte inferior" usado anteriormente), o que lidará melhor com cenários onde a escala na parte superior ou inferior do mapa não pode ser calculada (p.ex. quando a parte superior ou inferior do mapa cai fora de áreas válidas para o SRC do mapa).

![](images/entries/ff809eacb3e8701d38d43292ae3d5694cb16076d.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Expressões
### Recurso: Adicionar formato numérico 'Expressão personalizada'
Este formato numérico permite que os usuários criem uma expressão personalizada do QGIS para formatar números. A expressão pode usar a variável @value para recuperar o valor a ser formatado e, em seguida, usar qualquer função de expressão padrão do QGIS para formatá-lo conforme desejado.

Ele pode ser usado em qualquer lugar onde QgsNumericFormat seja aceito, como barras de escala de layout, perfis de elevação, tabelas de layout e legendas de gradiente de cores

Este recurso foi financiado pelo Grupo de Usuários do QGIS da Suíça

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar expressões line\_interpolate\_point\_by\_m e line\_locate\_m
Duas novas funções são fornecidas ao motor de expressão para trabalhar com valores M ao longo de polilinhas:
- `line_interpolate_point_by_m`: retorna uma geometria de ponto de um valor m correspondente interpolado ao longo de uma linha contendo uma dimensão m.
- `line_locate_m`: retorna uma distância a partir do início de uma linha onde um valor m correspondente foi encontrado.

Essas funções são úteis ao trabalhar com dados temporais (como uma polilinha representando uma trilha GPS, onde o valor M representa o valor de época) e podem ser usadas efetivamente junto com o controlador temporal para criar belas animações que antes eram mais difíceis de desbloquear.

![](images/entries/43d4feab4f7d4fb0fe167c7120b19a7cae13fc47.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Suporte estendido a valores de cor
Em consonância com o [QEP\#283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283), novas funções de expressão permitem a recuperação de cores que incluem:
- color\_rgbf
- color\_cmykf
- color\_hsvf
- color\_hslf

Essas funções diferem das funções de expressão de recuperação de cores existentes (p.ex. color\_rgb) ao retornar valores de cor com diferentes tipos de dados internos. Isso melhora o desempenho e a fidelidade ao evitar conversões de cores desnecessárias em contextos específicos, como a gravação de PDFs com cores CMYK nativas derivadas de valores de expressão.

Este recurso foi financiado por Bordeaux Métropôle

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
### Recurso: Permitir aos usuários salvar funções de expressão no arquivo de projeto do QGIS
Um novo elemento `[Project Functions]` está agora disponível no diálogo do construtor de expressões, permitindo ao QGIS armazenar funções personalizadas definidas pelo usuário incorporadas no arquivo de projeto.

Isso reduz a necessidade de compartilhar manualmente trechos de código Python e copiá-los para o diretório de perfil do usuário ou importá-los para o diálogo do construtor de expressões.

As funções de projeto são descarregadas quando um projeto é fechado, e as funções do usuário são recarregadas para evitar qualquer potencial sobrescrita por funções de projeto ativadas.

Por motivos de segurança, o tratamento de carregar ou não carregar essas funções na inicialização do projeto é configurável nas configurações do usuário com a mesma lógica usada para gerenciar macros de projeto.

![](images/entries/fb459ca9362a65771713ed9b571b12a265e0b45d.webp)

Este recurso foi financiado pelo [grupo de usuários do QGIS Suíça](https://qgis.ch)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
### Recurso: Adicionar informações sobre a "dialeto de expressão" utilizável ao diálogo de filtro
O construtor de consultas usado para inserir expressões de filtro em camadas vetoriais agora mostra a dialeto de expressão suportada.

![](images/entries/1bd0096fbd0fac4d612b2ca98bc7ef86cedac36e.webp)

Este recurso foi financiado pela WhereGroup GmbH.

Este recurso foi desenvolvido por [Hannes](https://github.com/kannes)
### Recurso: Adicionar as funções project\_color\_object e ramp\_color\_object
Em consonância com a [QEP\#283](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283), novas funções de expressão fornecem suporte para definir cores de projeto e gradiente usando valores de cor CMYK através de expressões

Este recurso foi financiado por Bordeaux Metropole

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
## Digitalização
### Recurso: Adicionar ferramenta de digitalização de interseção de círculos
Uma nova ferramenta avançada de digitalização permite aos usuários selecionar/digitalizar um ponto na interseção de dois círculos

Para apoiar esta funcionalidade, a API do QGIS foi estendida com uma nova classe abstrata para apoiar o desenvolvimento "COGO" semelhante no futuro, além de fornecer vinculações Python para o desenvolvimento de utilitários e complementos avançados de digitalização.

![](images/entries/990ee4bd78f0d0732ca02562ce953bed4c9443a8.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Guias de construção visual para digitalização avançada
Guias de construção visual foram adicionadas ao elemento acoplável de digitalização avançada, que se baseia no modo de construção CAD existente.

Ao gravar guias de construção, o QGIS renderizará todas as etapas de construção tomadas como linhas tracejadas que permanecerão visíveis enquanto a digitalização avançada estiver ativada. As guias são aderíveis, permitindo que as etapas de construção também comecem no meio de um conjunto anterior de etapas.

As guias de construção são armazenadas em uma camada vetorial, que é exposta através do elemento acoplável de digitalização avançada, permitindo maior personalização das guias por meio de outros processos de aplicativos, como complementos Python.

![](images/entries/d77759a3bc23a050b3e8e9cc5a5d3bb5cc91dff3.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Gestão de dados
### Recurso: Permitir definir credenciais VSI ao carregar camadas OGR/GDAL
As opções de credenciais VSI agora estão expostas para controle do usuário ao adicionar camadas vetoriais OGR/raster GDAL a partir do Gerenciador de Fonte de Dados, permitindo que os usuários definam credenciais por camada para camadas recuperadas de serviços em nuvem (em vez de usar um único conjunto de credenciais para toda uma sessão do QGIS usando uma variável de ambiente ou abordagem semelhante).

Requer GDAL 3.5+

![](images/entries/e824e2a5aef50de87656d6beced8ea0ae0f60e41.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Formulários e Widgets
### Recurso: Permitir reordenar campos em novos diálogos de camada vetorial
Ao criar uma nova camada vetorial, incluindo temporária, shp, gpkg e spatialite, os usuários agora poderão reordenar as definições de campo.

![](images/entries/3623fff590c84705c9e75fa22c3e0cc9c537c9e0.webp)

Este recurso foi financiado pelo Grupo de Usuários do QGIS da Dinamarca

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar configuração de metadados para substituir o elemento (widget wrapper) usado para um parâmetro
Embora fosse possível adicionar novos elementos (widget wrappers) para parâmetros de Processamento, não era possível substituir os elementos padrão definidos para cada tipo de parâmetro.

Uma nova configuração de metadados de parâmetro para "widget\_type" foi adicionada, o que permite aos desenvolvedores substituir o elemento padrão para um parâmetro para maior controle dos diálogos da aplicação.

`param.setMetadata( } )`

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
## Processamento
### Recurso: Algoritmo de abrir arquivo ou URL
Um algoritmo nativo simples foi adicionado para permitir a abertura de arquivos locais usando os programas de sistema correspondentes, ou URLs em um navegador web.

Útil em combinação com o Algoritmo de Download de Arquivo para abrir o arquivo resultante ou para exibir resultados após modelos acionarem sistemas externos.

![](images/entries/2ab9a02e47e9d3dc7a0c4e1dc5f65d195244869b.webp)

Este recurso foi financiado pelo [Cantão de Solothurn](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Este recurso foi desenvolvido por [Dave Signer (OPENGIS.ch)](https://opengis.ch)
### Recurso: Adicionar tipos de parâmetros de processamento para Área e Volume
Adiciona tipos de parâmetros dedicados para valores de Área e Volume.

Modelado de perto com base no tipo de parâmetro de Distância existente.

![](images/entries/8324f615ac89f6d617619f34f6cc37ee2ae55a2a.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Algoritmos de "Informação vetorial" atualizados
O algoritmo de Processamento GDAL para informação vetorial foi modificado para suportar parâmetros adicionais de linha de comando, e um novo algoritmo **Informação vetorial (JSON)** é fornecido, que usará a opção [`-json`](https://gdal.org/programs/ogrinfo.html#cmdoption-ogrinfo-json) do ogrinfo para criar uma saída de arquivo JSON contendo a informação da camada ou conjunto de dados.

![](images/entries/b890a9ff0af7e1ef313c620c48150f871f1177f0.webp)

Este recurso foi desenvolvido por [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Recurso: Permitir adicionar ferramentas de Processamento aos Favoritos
A nova funcionalidade de 'Favoritos' foi adicionada para algoritmos de Processamento, permitindo que os usuários fixem estaticamente os algoritmos escolhidos em uma seção dedicada no topo da caixa de ferramentas para facilitar o acesso.

![](images/entries/2108d8a4104ef9d50f44a72171274469bde1e429.webp)

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Adicionar suporte a opções de criação para alguns algoritmos nativos de Processamento raster
Mais opções de criação raster foram adicionadas aos algoritmos de Processamento nativos para maior controle do formato de saída (nível de compressão, geração de arquivo world, etc.). Os algoritmos afetados incluem:
- Estatísticas de célula
- Raster constante
- Exportar malha
- Preencher sem dados
- Raster difuso (Fuzzify)
- Densidade da linha
- Raster aleatório
- Filtro MDT (baseado-declive)
- Igual à frequência
- Raster booleano E/OU
- Posição da pilha raster
- Reclassificar
- Redimensionar
- Arredondado

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Suportar arrastar e soltar para parâmetros de múltiplas camadas
Permite arrastar e soltar camadas do navegador do QGIS ou do explorador de arquivos para qualquer painel de parâmetros de múltiplas camadas. É útil quando você precisa adicionar muitas camadas e é mais simples fazer uma seleção fora do diálogo de processamento.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Opções de aplicativo e projeto
### Recurso: Implementação do tamanho de cache inteligente
O QGIS agora possui um tratamento aprimorado de seu cache de disco de rede, aproveitando a lógica de tamanho de cache inteligente atualmente utilizada por navegadores web modernos.

Isso permite que o cache redimensione dinamicamente com base no espaço de armazenamento disponível no disco de cache, e resultará na obtenção de um tamanho de cache maior (e desempenho de rede aprimorado) por padrão para a maioria dos usuários, além de limitar cargas em provedores externos e serviços de mosaicos XYZ.

Os usuários podem desativar a lógica de tamanho de cache inteligente em favor de um tamanho de cache estático usando o diálogo de Opções atualizado.

![](images/entries/80e1931b0152bfe035105520396a775b6f9bfbaf.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Adicionar elemento de seleção de SRC vertical às propriedades da camada vetorial
Camadas vetoriais agora podem incluir configurações discretas para configurar o sistema de referência vertical.

O comportamento da aplicação para a definição de referência vertical em uma camada seguirá o mesmo comportamento das configurações do projeto, a saber:
- Se a camada tiver um SRC 3D definido, o elemento é desativado com uma nota explicativa
- Se a camada tiver um SRC 2D definido, o usuário poderá selecionar o SRC vertical apropriado

Uma nota explicativa está incluída detalhando as facetas da aplicação onde as configurações de SRC vertical são respeitadas, juntamente com um aviso para os usuários observarem que complementos e outras ferramentas podem não respeitar a configuração de SRC vertical das camadas.

![](images/entries/54fd7f19dfda59d13b32525efe28d75af4f72adc.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Elemento de propriedades do modo de cores do projeto
Os elementos de configuração de propriedades do projeto foram adicionados para gerenciar modos de cor e perfis de cor no nível do projeto.

Ao carregar um perfil ICC, o QGIS aplicará consistência entre o modelo de cores e o espaço de cores.

**A parte do elemento do perfil ICC não fica visível a menos que o QGIS seja compilado com o Qt 6.8.0 ou superior**

![](images/entries/c763da512666981c58d3fe8b5dbfa5982ff53d4b.webp)

Este recurso foi financiado por Bordeaux Métrôpole\*\*

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
## Gráficos de Perfil
### Recurso: Alterar o nome do perfil de elevação
Foi adicionado um item de menu "Alterar nome do perfil" no submenu Opções do elemento Perfil de Elevação que permite ao usuário alterar o nome da janela do perfil.

![](images/entries/81d350164ce88101c33692b9665063970ce72791.webp)

Este recurso foi desenvolvido por [Simon](https://github.com/Simon-Lopez)
### Recurso: Garantir que os perfis de elevação da camada vetorial respeitem os datum verticais da camada/mapa
Quando o mapa e/ou a camada tiverem uma referência vertical (SRC 3D) configurada, ela será respeitada nos gráficos de perfil

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Navegador
### Recurso: adicionar experiência do usuário para carregar camadas MVT apenas a partir da URL de estilo
Se uma camada vetorial de mosaico for criada com uma URL de estilo, mas sem fonte, o estilo é obtido e as fontes são extraídas dele.

Aqui está uma demonstração com uma camada tendo duas fontes: https://vectortiles.geo.admin.ch/styles/ch.swisstopo.lightbasemap.vt/style.json

https://github.com/user-attachments/assets/948db86c-e79f-40cd-9060-6bc84a31fc2a

Este recurso foi desenvolvido por [Denis Rouzaud](https://github.com/3nids)
### Recurso: Adicionar funcionalidade de duplicação aos itens de conexão do navegador
O QGIS agora inclui uma ação "Duplicar conexão" no menu de contexto dos itens de conexão do navegador. Isso permite que os usuários criem rapidamente uma cópia de uma conexão com a mesma fonte de dados quando apenas alguns detalhes diferem (por exemplo, um banco de dados PostGIS diferente no mesmo servidor).

![](images/entries/44b28c871c4d86b6f2c52b326fea88b7e8c1c24e.webp)

Este recurso foi financiado por [NaturalGIS](https://www.naturalgis.pt/)

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Ajustar ações do menu de contexto "Criar banco de dados" no GeoPackage
Nas versões anteriores do QGIS, criar um novo banco de dados SpatiaLite com esta ação criaria um banco de dados vazio e adicionaria uma nova conexão ao navegador, enquanto a mesma ação executada para arquivos GeoPackage geraria um banco de dados com uma camada.

Novas ações para "Criar banco de dados" e "Criar banco de dados e camada" foram adicionadas para opções de criação de banco de dados mais explícitas e consistentes.

![](images/entries/0473ab08a8dd2cae040855020d570535088c4268.webp)

Este recurso foi financiado por [NaturalGIS](https://www.naturalgis.pt)

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Adicionar conexões a provedores de armazenamento em nuvem ao navegador
O QGIS agora suporta nativamente o armazenamento e a navegação de conexões de armazenamento em nuvem dentro do painel de navegação do QGIS. Fontes de dados vetoriais e raster suportadas pelo GDAL podem ser carregadas diretamente de provedores de nuvem e todos os manipuladores de nuvem GDAL VSI são suportados, incluindo (S3, Azure, Google Drive, etc.)

As conexões também podem ser criadas, modificadas, removidas e exportadas/importadas para/de arquivos XML.

![](images/entries/e6758adb24f9db8651516fc25ae8eac0670988bd.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Integração STAC
A primeira parte da implementação do [QEP300](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/300) foi concluída, permitindo aos usuários manipular catálogos e elementos STAC nativamente no QGIS usando o navegador.

Uma nova entrada STAC no navegador permite que os usuários se conectem a catálogos estáticos e pontos de extremidade de API STAC.

Itens STAC que contêm ativos otimizados para nuvem (p.ex., COG, COPC, EPT) podem ser adicionados como camadas de mapa por meio da ação de arrastar e soltar.

Um diálogo Baixar Ativos é fornecido no menu de contexto do STAC que permite salvar itens no armazenamento local.

Todas as propriedades de Catálogo, Coleção e Item podem ser examinadas usando o diálogo de Detalhes do Objeto STAC.

![](images/entries/c6899bc85d87fc36edba1bb71c4613e4b68a6cbe.gif)

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
## Provedores de dados
### Recurso: Suporte para superfície poliédrica e TIN
O QGIS agora suporta as feições simples `POLYHEDRALSURFACE` e `TIN` introduzindo novos tipos de geometria para `QgsPolyhedralSurface` e `QgsTriangulatedSurface`:
- `QgsPolyhedralSurface` herda de `QgsSurface`
- `QgsTriangulatedSurface` herda de `QgsPolyhedralSurface` como um caso especial que contém apenas triângulos.

Esta funcionalidade remove a necessidade de soluções alternativas usadas anteriormente, tais como: - TIN agora é a multipartes de um triângulo - Não há necessidade de converter uma superfície poliédrica ou um TIN em um multipolígono ao importar esses tipos de dados do PostGIS.

Este recurso foi financiado por CEA/DAM, CP4SC, Oslandia

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)
## QGIS Server
### Recurso: Definição de título WFS para camadas
Implementado para atender à [\#55317](https://github.com/qgis/QGIS/issues/55317), as camadas agora possuem uma propriedade de metadados de servidor de Título WFS adicional para permitir que os usuários diferenciem entre diferentes coleções de camadas em camadas servidas via WFS com o QGIS Server.

Este recurso foi desenvolvido por [Jürgen Fischer](https://github.com/jef-n)
## Programabilidade
### Recurso: Exceções geradas nos métodos QgsDistanceArea
Um QgsCsException agora é gerado quando ocorrem erros nos métodos QgsDistanceArea para evitar resultados de análise enganosos e manipular adequadamente a propagação de erros em toda a aplicação

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Converter QgsRasterLayer para matriz NumPy
Desenvolvido em cumprimento parcial de [QEP 227](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/227), o QGIS agora inclui um novo método `as_numpy` em objetos `QgsRasterLayer` no PyQGIS que permite a conversão fácil de uma camada raster para uma matriz NumPy para processos de integração aprimorados e análise melhorada de dados raster usando NumPy (Observe que a biblioteca NumPy é uma dependência opcional não enviada com a aplicação QGIS).

Esta funcionalidade foi desenvolvida por [Till Frankenbach](https://github.com/merydian)
### Recurso: Converter QgsGeometry para Shapely e NumPy
Desenvolvido em cumprimento parcial de [QEP 227](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/227), o QGIS agora inclui os métodos `as_numpy` e `as_shapely` em objetos `QgsGeometry` no PyQGIS que permitem a conversão fácil de uma geometria para uma (lista de) matriz(es) NumPy ou objeto(s) Shapely para processos de integração aprimorados (Observe que as bibliotecas relevantes são dependências opcionais não enviadas com a aplicação QGIS).

Esta funcionalidade foi desenvolvida por [Till Frankenbach](https://github.com/merydian)
## Correções Importantes
### Recurso: Correções de bugs por Even Rouault (Spatialys)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| A exportação de GeoPackage para File Geodatabase cria fid do tipo real fazendo com que conversões vetoriais subsequentes falhem | [#58690](https://github.com/qgis/QGIS/issues/58690) | [PR #58705](https://github.com/qgis/QGIS/pull/58705) | N/A |
| No QGIS 3.38.2 ao excluir um atributo de um arquivo gdb, todos os campos nos atributos restantes também são excluídos | [#58669](https://github.com/qgis/QGIS/issues/58669) | [PR #58733](https://github.com/qgis/QGIS/pull/58733) | [PR #58769](https://github.com/qgis/QGIS/pull/58769) |
| test_provider_ogr.py: não alterar dados de teste de origem, para manter 'git status' limpo | Não relatados | [PR #58734](https://github.com/qgis/QGIS/pull/58734) | N/A |
| GeoJSON: edições não são salvas | [#58261](https://github.com/qgis/QGIS/issues/58261) | [GDAL PR 10794](https://github.com/OSGeo/gdal/pull/10794) | N/A |
| GeoJSON: edições não são salvas | [#58261](https://github.com/qgis/QGIS/issues/58261) | [PR #58740](https://github.com/qgis/QGIS/pull/58740) | N/A |
| No QGIS 3.34.4, salvar a Camada de rascunho temporária vetorial como GeoJSON - Delimitado por nova linha leva ao erro Camada indisponível | [#58760](https://github.com/qgis/QGIS/issues/58760) | [PR #58768](https://github.com/qgis/QGIS/pull/58768) | [PR #58771](https://github.com/qgis/QGIS/pull/58771) |
| arquivo parquet exportado do QGIS causa interrupção ao ser carregado em um projeto | [#58086](https://github.com/qgis/QGIS/issues/58086) | [GDAL PR 10815](https://github.com/OSGeo/gdal/pull/10815) | N/A |
| No QGIS 3.34.4 / 3.38.3, camada vetorial salva como KML não permite a exclusão de feições de polígono | [#58780](https://github.com/qgis/QGIS/issues/58780) | [GDAL PR 10840](https://github.com/OSGeo/gdal/pull/10840) | N/A |
| Notas de usuário da camada disponíveis apenas para QgsVectorLayer ao ler um projeto com a flag QgsProject.FlagDontResolveLayers | [#58818](https://github.com/qgis/QGIS/issues/58818) | [PR #58835](https://github.com/qgis/QGIS/pull/58835) | N/A |
| Campo de camada QgsJsonExporter com ValueMap | [#58861](https://github.com/qgis/QGIS/issues/58861) | [PR #58864](https://github.com/qgis/QGIS/pull/58864) | N/A |
| A exportação em PDF geoespacial para rasters NÃO funciona | [#58891](https://github.com/qgis/QGIS/issues/58891) | [PR #58895](https://github.com/qgis/QGIS/pull/58895) | [PR #58903](https://github.com/qgis/QGIS/pull/58903) |
| QGIS não reconhece o SRC "EPSG:3301 - Sistema de Coordenadas da Estônia de 1997" nos formatos mid/mif e tab do MapInfo | [#58283](https://github.com/qgis/QGIS/issues/58283) | [GDAL PR 10920](https://github.com/OSGeo/gdal/pull/10920) | N/A |
| Não use a A Palavra Que Não Deve Ser Usada | Não relatado (bem, através de canais hostis) | [PR #59017](https://github.com/qgis/QGIS/pull/59017) | N/A |
| No QGIS 3.34.4 / 3.38.3, camada vetorial salva como KML não permite a exclusão de feições de polígono | [#58780](https://github.com/qgis/QGIS/issues/58780) | [GDAL PR 10991](https://github.com/OSGeo/gdal/pull/10991) | N/A |
| [BUGFIX] [PostgreSQL] Considerar adequadamente o tipo 'name' | Não relatados | [PR #59147](https://github.com/qgis/QGIS/pull/59147) | A Fazer |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Recurso: Correções de bugs por Alessandro Pasotti (itOpen / qcooperative)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| O filtro do QGIS Server não funciona conforme o esperado para filtros de interseção | [#58220](https://github.com/qgis/QGIS/issues/58220) | Não é possível reproduzir |  |
| [Layout] Atributos de camada de atlas ausentes no grupo "Campos e Valores" da expressão para item de tabela fixa | [#58774](https://github.com/qgis/QGIS/issues/58774) | [PR #58778](https://github.com/qgis/QGIS/pull/58778) | Não |
| Limpar a expressão de valor padrão não pode ser cancelado / desfeito | [#58767](https://github.com/qgis/QGIS/issues/58767) | [PR #58787](https://github.com/qgis/QGIS/pull/58787) | Não |
| A autenticação do PostgreSQL retorna para básica se uma camada for aberta com "executar SQL" a partir do painel do explorador do QGIS | [#58784](https://github.com/qgis/QGIS/issues/58784) | Não é possível reproduzir |  |
| QGIS Server: largura fixa de 200 px de legendas de camada WMS em cascata | [#57422](https://github.com/qgis/QGIS/issues/57422) | [PR #58790](https://github.com/qgis/QGIS/pull/58790) | Não |
| Pontos aleatórios em polígonos se comportam inesperadamente | [#58737](https://github.com/qgis/QGIS/issues/58737) | [PR #58815](https://github.com/qgis/QGIS/pull/58815) | Não |
| Ao usar um campo computado ou virtual que se refere a campos de outras camadas que possuem o mesmo nome, o valor incorreto é retornado | [#49469](https://github.com/qgis/QGIS/issues/49469) | [PR #58819](https://github.com/qgis/QGIS/pull/58819) | A Fazer |
| O QGIS não consegue pesquisar o PostGIS em outro lugar que não seja no esquema public | [#58577](https://github.com/qgis/QGIS/issues/58577) | Não é um bug (fechado pelo autor original) |  |
| Digitação avançada usando metros em vez de pés se os pés estiverem definidos como unidade padrão | [#58620](https://github.com/qgis/QGIS/issues/58620) | [PR #58844](https://github.com/qgis/QGIS/pull/58844) | na fila |
| No filtro de camada, a função "lower" não funciona com marcas diacríticas | [#58893](https://github.com/qgis/QGIS/issues/58893) | Não é possível reproduzir |  |
| Excluir expressão no valor padrão + clicar em outro campo no gerenciador de formulário de atributos = Interrupção | [#58887](https://github.com/qgis/QGIS/issues/58887) | [PR #58911](https://github.com/qgis/QGIS/pull/58911) | N/A |
| Excluir "todos os outros valores" quebra a simbologia categorizada | [#58875](https://github.com/qgis/QGIS/issues/58875) | [PR #58916](https://github.com/qgis/QGIS/pull/58916) | na fila |
| SLD, Server - Service=WMS&Request=GetStyles: Mau funcionamento em LabelPlacement/Displacement | [#58862](https://github.com/qgis/QGIS/issues/58862) | [PR #58945](https://github.com/qgis/QGIS/pull/58945) | na fila |
| Criar tabela no MSSQL define comprimentos de coluna varchar e nvarchar como 1 independentemente da entrada da interface | [#58809](https://github.com/qgis/QGIS/issues/58809) | [PR #58955](https://github.com/qgis/QGIS/pull/58955) | na fila |
| Restrição de unicidade indesejada adicionada ao exportar para GeoPackage, se a restrição not null for aplicada via estilo padrão | [#58431](https://github.com/qgis/QGIS/issues/58431) | [PR #58986](https://github.com/qgis/QGIS/pull/58986) | Arriscado? |
| O Georreferenciador não está usando a localização na tabela de PCT | [#58765](https://github.com/qgis/QGIS/issues/58765) | [PR #59025](https://github.com/qgis/QGIS/pull/59025) | na fila |
| Edição básica usando "Grupos de Transações Automáticas" gera um erro crítico | [#58845](https://github.com/qgis/QGIS/issues/58845) | [PR #59076](https://github.com/qgis/QGIS/pull/59076) | na fila |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Recurso: Correções de bugs por Julien Cabieces (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Interrupção repetida ao usar a ferramenta remodelar feição | [#57225](https://github.com/qgis/QGIS/issues/57225) | [PR #58779](https://github.com/qgis/QGIS/pull/58779) | [PR #58792](https://github.com/qgis/QGIS/pull/58792) |
| pyqt5_to_pyqt6.py falha por recursão infinita | [#58659](https://github.com/qgis/QGIS/issues/58659) | [PR #58785](https://github.com/qgis/QGIS/pull/58785) | Não |
| A legenda no atlas do mapa ancorada no canto inferior esquerdo ou inferior direito não será reposicionada corretamente no PDF | [#37566](https://github.com/qgis/QGIS/issues/37566) (Regressão) | [PR #58798](https://github.com/qgis/QGIS/pull/58798) | [PR #58920](https://github.com/qgis/QGIS/pull/58920) |
| Chamar várias vezes waitForFinished na tarefa causaria um deadlock | Não relatados | [PR #58799](https://github.com/qgis/QGIS/pull/58799) | Não |
| A compilação do Debian sid Qt6 falha na compilação do sip, vinculações Python | [#57760](https://github.com/qgis/QGIS/issues/57760) | Agora funcionando com o Debian atualizado |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Julien Cabieces (Oslandia)](https://oslandia.com/)
### Funcionalidade: Correções de bugs por Nyall Dawson (North Road)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Corrigir a renderização de símbolos de direção de linha em rótulos, limpar um pouco o código de renderização de rótulos | [#59107](https://github.com/qgis/QGIS/issues/59107) | [PR #59114](https://github.com/qgis/QGIS/pull/59114) | N/A |
| [gps] Ser tolerante a IDs de locutor que não começam com 'G' | Relatado de forma privada | [PR #59124](https://github.com/qgis/QGIS/pull/59124) | N/A |
| Corrigir uso inseguro de QgsProject::instance a partir de classes de camada vetorial | Não relatados | [PR #59118](https://github.com/qgis/QGIS/pull/59118) | Muito arriscado |
| Ao excluir testes, excluir apenas correspondências exatas | Não relatados | [PR #59116](https://github.com/qgis/QGIS/pull/59116) | N/A |
| Quando as configurações da barra de escala do layout forem inválidas, mostrar mensagem de aviso | Não relatados | [PR #59088](https://github.com/qgis/QGIS/pull/59088) | N/A |
| Muitas correções do cppcheck para deixar a CI verde novamente | Marcar todos os operadores bool como explícitos e correções associadas | [PR #59086](https://github.com/qgis/QGIS/pull/59086) | N/A |
| Corrigir travamentos aleatórios | [#36125](https://github.com/qgis/QGIS/issues/36125) | [PR #59080](https://github.com/qgis/QGIS/pull/59080) | [PR #59087](https://github.com/qgis/QGIS/pull/59087) |
| Otimizar a renderização de decorações de grade | Relatado de forma privada | [PR #59044](https://github.com/qgis/QGIS/pull/59044) | N/A |
| Otimizar a renderização de texto para um cenário comum | Relatado de forma privada | [PR #59037](https://github.com/qgis/QGIS/pull/59037) | N/A |
| Não sobrescrever o cursor na ferramenta de mapa de rótulos de fixação | [#59016](https://github.com/qgis/QGIS/issues/59016) | [PR #59033](https://github.com/qgis/QGIS/pull/59033) | [PR #59035](https://github.com/qgis/QGIS/pull/59035) |
| Corrigir travamento ao pesquisar expressões usando expressões regulares | [#59002](https://github.com/qgis/QGIS/issues/59002) | [PR #59019](https://github.com/qgis/QGIS/pull/59019) | N/A |
| Corrigir função de agregação retornando resultados incorretos | [#58221](https://github.com/qgis/QGIS/issues/58221) | [PR #59000](https://github.com/qgis/QGIS/pull/59000) | [PR #59085](https://github.com/qgis/QGIS/pull/59085) |
| Corrigir desempenho lento na filtragem de tabelas de layout com filtro de geometria de ponto do Atlas | [#58274](https://github.com/qgis/QGIS/issues/58274) | [PR #58999](https://github.com/qgis/QGIS/pull/58999) | [PR #59030](https://github.com/qgis/QGIS/pull/59030) |
| Adicionar avisos amigáveis ao compilar sem webkit e abrir layouts com itens html | [#58975](https://github.com/qgis/QGIS/issues/58975) | [PR #58997](https://github.com/qgis/QGIS/pull/58997) | N/A |
| Corrigir ação de editar/copiar/colar símbolo para camadas com renderizador de polígono invertido | [#55426](https://github.com/qgis/QGIS/issues/55426) | [PR #58967](https://github.com/qgis/QGIS/pull/58967) | [PR #59034](https://github.com/qgis/QGIS/pull/59034) |
| Modo de mistura não padrão deve forçar a renderização raster da camada | [#55629](https://github.com/qgis/QGIS/issues/55629) | [PR #58966](https://github.com/qgis/QGIS/pull/58966) | [PR #59036](https://github.com/qgis/QGIS/pull/59036) |
| Renderizar apenas a camada de anotação principal na tela do mapa principal ou em mapas acoplados | [#58766](https://github.com/qgis/QGIS/issues/58766) | [PR #58964](https://github.com/qgis/QGIS/pull/58964) | N/A |
| Regenerar chave primária ao tornar a camada permanente se a propriedade da camada estiver definida | [#58942](https://github.com/qgis/QGIS/issues/58942) | [PR #58954](https://github.com/qgis/QGIS/pull/58954) | N/A |
| QgsMapLayer::setDataSource não requer nome da camada e provedor | Não relatados | [PR #58953](https://github.com/qgis/QGIS/pull/58953) | N/A |
| Corrigir incompatibilidade entre quebra de texto e formatação de texto HTML | Não relatados | [PR #58952](https://github.com/qgis/QGIS/pull/58952) | N/A |
| Corrigir uso de valores de objetos personalizados de expressões do QGIS em camadas virtuais | [#58644](https://github.com/qgis/QGIS/issues/58644) | [PR #58939](https://github.com/qgis/QGIS/pull/58939) | N/A |
| [processing] Corrigir tradução de strings de tempo decorrido | [#58635](https://github.com/qgis/QGIS/issues/58635) | [PR #58928](https://github.com/qgis/QGIS/pull/58928) | N/A |
| Corrigir deadlock ao exportar atlas com legenda via PyQGIS | [#58496](https://github.com/qgis/QGIS/issues/58496) | [PR #58927](https://github.com/qgis/QGIS/pull/58927) | [PR #58969](https://github.com/qgis/QGIS/pull/58969) |
| Corrigir renderização recortada ao usar símbolo gerador de geometria em itens de layout | [#58909](https://github.com/qgis/QGIS/issues/58909) | [PR #58926](https://github.com/qgis/QGIS/pull/58926) | N/A |
| Mostrar aviso na ajuda para algoritmos sobre problemas conhecidos ou riscos de segurança | Relatado de forma privada | [PR #58925](https://github.com/qgis/QGIS/pull/58925) | N/A |
| [processing] Substituir formato para salvar parâmetros de processamento em lote | Relatado de forma privada | [PR #58923](https://github.com/qgis/QGIS/pull/58923) | N/A |
| Corrigir variáveis de tela ausentes em alguns editores de expressão | Não relatados | [PR #58907](https://github.com/qgis/QGIS/pull/58907) | [PR #58934](https://github.com/qgis/QGIS/pull/58934) |
| Não restaurar tamanhos/posições corrompidos ao restaurar itens de layout | [#55240](https://github.com/qgis/QGIS/issues/55240) | [PR #58906](https://github.com/qgis/QGIS/pull/58906) | [PR #59103](https://github.com/qgis/QGIS/pull/59103) |
| Adicionar opção de método de escala para barras de escala de layout | [#55240](https://github.com/qgis/QGIS/issues/55240) | [PR #58904](https://github.com/qgis/QGIS/pull/58904) | N/A |
| Evitar redimensionamento da barra de escala de layout para larguras gigantescas em situações extremas | [#55240](https://github.com/qgis/QGIS/issues/55240) | [PR #58794](https://github.com/qgis/QGIS/pull/58794) | N/A |
| Os métodos QgsDistanceArea devem lançar QgsCsException quando ocorrerem erros | Não relatados | [PR #58795](https://github.com/qgis/QGIS/pull/58795) | N/A |
| Não aplicar a lógica de tamanho de passo de redefinição para zero em caixas de rotação quando nenhum texto de valor especial for definido | Não relatados | [PR #58836](https://github.com/qgis/QGIS/pull/58836) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Correções de bugs por Loïc Bartoletti (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Problema de precisão de coordenadas na interseção de pontos de 2 círculos | [#59039](https://github.com/qgis/QGIS/issues/59039) | [PR #59155](https://github.com/qgis/QGIS/pull/59155) | N/A |
| A ferramenta de divisão de digitalização avançada zera valores M em um shapefile PolyLineZ | [#49971](https://github.com/qgis/QGIS/issues/49971) | Não corrigir (problema GEOS com M) |  |
| Ferramentas do QGIS dividindo polígonos curvos | [#57021](https://github.com/qgis/QGIS/issues/57021) | Não corrigir (problema do GEOS com suporte a Curvas) |  |
| Enrolamento/orientação/ordem incorreta dos vértices do polígono em camadas de memória | [#58333](https://github.com/qgis/QGIS/issues/58333) | [PR #59156](https://github.com/qgis/QGIS/pull/59156) | Muito arriscado? |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Loïc Bartoletti (Oslandia)](https://oslandia.com/)
### Recurso: Correções de bugs por Stefanos Natsis (LutraConsulting)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Alteração na ordem das camadas não atualiza a visualização 3D | [#51291](https://github.com/qgis/QGIS/issues/51291) | [PR #59026](https://github.com/qgis/QGIS/pull/59026) | [PR #59187](https://github.com/qgis/QGIS/pull/59187) |
| Vértices indesejados ao rastrear | [#52935](https://github.com/qgis/QGIS/issues/52935) | [PR #59055](https://github.com/qgis/QGIS/pull/59055) | N/A |
| Vértices extras formam-se em todas as camadas ao usar o rastreamento | [#59041](https://github.com/qgis/QGIS/issues/59041) | [PR #59055](https://github.com/qgis/QGIS/pull/59055) | N/A |
| O QGIS descarta campos de bytes extras de laz (char e unsigned char) | [#56945](https://github.com/qgis/QGIS/issues/56945) | [PR #59160](https://github.com/qgis/QGIS/pull/59160) | N/A |
| Visualização 3D - geometrias MultiPolygonZ completamente planas não exibem a cor corretamente | [#52832](https://github.com/qgis/QGIS/issues/52832) | pendente |  |
| Adicionar mais de 250 arquivos ou uma pasta com muitos arquivos faz com que a ferramenta Construir nuvem de pontos virtual (VPC) falhe | [#58894](https://github.com/qgis/QGIS/issues/58894) | [PR #59200](https://github.com/qgis/QGIS/pull/59200) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Funcionalidade: Correções de bugs por Jacky Volpes (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Corrigir o uso de QgsReferencedGeometry em expressões | Não relatados | [PR #59180](https://github.com/qgis/QGIS/pull/59180) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Recurso: Correções de bugs por Mathieu Pellerin (OPENGIS)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Recorte de strings WKT longas para parâmetros de geometria usando nosso elemento de geometria | Não relatados | [PR #59209](https://github.com/qgis/QGIS/pull/59209) | N/A |
| A instalação da fonte Open Sans falhou | [#58988](https://github.com/qgis/QGIS/issues/58988) | [PR #59142](https://github.com/qgis/QGIS/pull/59142) | [PR #59152](https://github.com/qgis/QGIS/pull/59152) |
| Layout de impressão: com um mapa rotacionado, ativar Controlado por Atlas (atlasScalingMode = Auto por padrão) trava o Gerenciador de Layout e corrompe o arquivo do projeto | [#58245](https://github.com/qgis/QGIS/issues/58245) | [PR #58749](https://github.com/qgis/QGIS/pull/58749) | N/A |
| Valor NoData adicional não armazenado corretamente nas Propriedades da Camada Raster | [#58293](https://github.com/qgis/QGIS/issues/58293) | [PR #58748](https://github.com/qgis/QGIS/pull/58748) | [PR #58751](https://github.com/qgis/QGIS/pull/58751) |
| Não copiar uma coluna de geometria de camadas sem geometria | [#58725](https://github.com/qgis/QGIS/issues/58725) | [PR #58746](https://github.com/qgis/QGIS/pull/58746) | [PR #58752](https://github.com/qgis/QGIS/pull/58752) |
| Tabela de atributos: interrupção e comportamento estranho quando um campo tem um nome vazio | [#58738](https://github.com/qgis/QGIS/issues/58738) | [PR #58745](https://github.com/qgis/QGIS/pull/58745) | [PR #58757](https://github.com/qgis/QGIS/pull/58757) |
| Estilização incorreta das barras de rolagem no diálogo do gerenciador de complementos | Não relatados | [PR #58713](https://github.com/qgis/QGIS/pull/58713) | [PR #58721](https://github.com/qgis/QGIS/pull/58721) |
| As configurações "Atualizar camada no intervalo" não são salvas no QML | [#58656](https://github.com/qgis/QGIS/issues/58656) | [PR #58686](https://github.com/qgis/QGIS/pull/58686) | [PR #58714](https://github.com/qgis/QGIS/pull/58714) |
| Botão "Adicionar registro" sem resposta na edição de camada sem geometria | [#55092](https://github.com/qgis/QGIS/issues/55092) | [PR #58680](https://github.com/qgis/QGIS/pull/58680) | [PR #58710](https://github.com/qgis/QGIS/pull/58710) |
| -- | [PR \#58747](https://github.com/qgis/QGIS/pull/58747) | -- | -- |
| Algoritmos com um parâmetro de diretório de saída falham ao executar se o diretório de saída estiver definido como "Salvar na pasta temporária" | [#58345](https://github.com/qgis/QGIS/issues/58345) | [PR #58619](https://github.com/qgis/QGIS/pull/58619) | [PR #58626](https://github.com/qgis/QGIS/pull/58626) |
| O texto na caixa de mensagem 'Falha na Instalação da Fonte' é pouco legível no tema Mapeamento Noturno | [#57290](https://github.com/qgis/QGIS/issues/57290) | [PR #58618](https://github.com/qgis/QGIS/pull/58618) | [PR #58628](https://github.com/qgis/QGIS/pull/58628) |
| Aparência incorreta do gerenciador de complementos em temas escuros | Não relatados | [PR #58606](https://github.com/qgis/QGIS/pull/58606) |  |
| As decorações são muito pequenas ao exportar imagens do controlador temporal no Mac | [#58469](https://github.com/qgis/QGIS/issues/58469) | [PR #58605](https://github.com/qgis/QGIS/pull/58605) | [PR #58613](https://github.com/qgis/QGIS/pull/58613) |
| Camada com simbologia definida por dados não aparece quando o QGIS é aberto | [#58508](https://github.com/qgis/QGIS/issues/58508) | [PR #58603](https://github.com/qgis/QGIS/pull/58603) | [PR #58615](https://github.com/qgis/QGIS/pull/58615) |
| O QGIS (3.38.1) sofre interrupção ao tentar mostrar etiquetas de camada. O QGIS encerrou no sinal 11. | [#58570](https://github.com/qgis/QGIS/issues/58570) | [PR #58602](https://github.com/qgis/QGIS/pull/58602) | N/A |
| Corrigir a renderização da pré-visualização do item de mapa de layout de camadas XYZ com DPI de mosaico conhecido | Não relatados | [PR #58543](https://github.com/qgis/QGIS/pull/58543) | [PR #58566](https://github.com/qgis/QGIS/pull/58566) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta feição foi desenvolvida por [Mathieu Pellerin (OPENGIS)](https://www.opengis.ch/)
### Funcionalidade: Correções de bugs por Jean Felder (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Dados de gráfico e elástico remanescentes após limpar a ferramenta de perfil | [#50766](https://github.com/qgis/QGIS/issues/50766) | [PR #59181](https://github.com/qgis/QGIS/pull/59181) | N/A |
| Corrigir problema com linhas verticais não visíveis na ferramenta de perfil de elevação | não relatado | [PR #58959](https://github.com/qgis/QGIS/pull/58959) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Jean Felder (Oslandia)](https://oslandia.com/)
### Feição: Correções de bugs por Germán Carrillo (OPENGIS)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Inconsistências de visibilidade dependentes da escala nas bordas do intervalo de escala (simbologia, rotulagem, diagramas) | [#58150](https://github.com/qgis/QGIS/issues/58150) <br> [#42443](https://github.com/qgis/QGIS/issues/42443) | [PR #58968](https://github.com/qgis/QGIS/pull/58968) <br> [PR #59022](https://github.com/qgis/QGIS/pull/59022) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta feição foi desenvolvida por [Germán Carrillo (OPENGIS)](https://opengis.ch/)

{{<content-end >}}
