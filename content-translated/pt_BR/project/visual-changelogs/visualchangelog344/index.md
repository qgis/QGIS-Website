---
HasBanner: false
draft: false
releaseDate: '2025-06-20'
section: projeto
sidebar: true
title: Registro de alterações do QGIS 3.44
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações do QGIS 3.44{#changelog344 }
<img src="images/projects/3807b5d1851cc87bda040f637e1f4024bc11c58a.png" class="img-responsive img-rounded center-block" />

Data de lançamento: 2025-06-20

O Projeto QGIS tem o orgulho de anunciar o lançamento do QGIS 3.44, um lançamento marcante que coroa a culminação da série QGIS 3. Este lançamento chega em um ecossistema vibrante e em constante expansão de ferramentas, bibliotecas geoespaciais livres e de código aberto, além de suporte comunitário que capacita usuários em todo o mundo. Construído sobre as bases sólidas de lançamentos anteriores, o QGIS 3.44 fornece uma experiência estável e refinada para todos os usuários enquanto o projeto faz a transição para a moderna estrutura do Qt6 com o próximo lançamento do [QGIS 4.0](https://blog.qgis.org/2025/04/17/qgis-is-moving-to-qt6-and-launching-qgis-4-0/) em outubro de 2025.

Sendo o lançamento final de recursos da ramificação QGIS 3.x, esta versão garante um ambiente confiável para fluxos de trabalho existentes, e os desenvolvedores de complementos podem antecipar uma transição suave entre lançamentos, uma vez que o QGIS 4.0 manterá APIs obsoletas para minimizar os esforços de compatibilidade e permitir que o ecossistema evolua junto com a aplicação principal.

Embora focado em estabilidade e refinamento, o lançamento ainda inclui uma série de melhorias notáveis que aprimoram fluxos de trabalho e capacitam os usuários em seus empreendimentos geoespaciais. Tais melhorias incluem refinamentos no gerenciamento e conectividade de banco de dados, maior flexibilidade de provedores de dados e novas configurações de projeto. Antigos favoritos, como a caixa de ferramentas de Processamento e as Expressões do QGIS, também recebem sua devida parcela de melhorias, e os recursos cartográficos ganham impulso com novas atualizações de rotulagem e layout.

Para um tour rápido por todas as novas funcionalidades introduzidas, você pode assistir ao [vídeo de destaque no YouTube](https://www.youtube.com/watch?v=5a02yaDKAiE).

[![](https://img.youtube.com/vi/5a02yaDKAiE/0.jpg)](https://www.youtube.com/watch?v=5a02yaDKAiE)

O QGIS é um esforço comunitário e gostaríamos de estender um agradecimento especial aos desenvolvedores, documentadores, testadores e às muitas pessoas que dedicam seu tempo e esforço (ou financiam pessoas para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou contribuir para tornar o QGIS ainda mais incrível, visite [QGIS.ORG](https://qgis.org) e dê uma mãozinha!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras, grandes ou pequenas, para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, por favor visite nossa [página de membros mantenedores](https://qgis.org/en/site/about/sustaining_members.html) para mais detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar os esforços de correção de bugs. Uma lista completa dos patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" level="flagship" >}}

[Clique aqui para ver todos os nossos membros mantenedores]({{< ref "/funding/membership/members.md" >}})

O QGIS é um software livre e você não tem obrigação de pagar nada para usá-lo - na verdade, queremos incentivar as pessoas em todo o mundo a usá-lo, independentemente de seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.
## Temporal
### Recurso: Permitir que o nó de grupo WMS-T exponha a dimensão temporal
Uma nova opção para permitir que o nó de grupo da árvore de camadas exponha a dimensão temporal foi adicionada nas camadas WMS-T.

Uma caixa de seleção nas propriedades do grupo WMS permite alternar o cálculo desta dimensão temporal. Se ativada, ela gerará recursivamente a dimensão temporal com base nas dimensões temporais da camada filha.

Um grupo cuja computação da dimensão temporal está desativada não propagará a dimensão temporal de seus filhos para seu pai.

O intervalo de datas para a dimensão temporal também foi adicionado em conformidade com os padrões OGC WMS e ISO8601.

<img src="images/entries/4916ef1bc94c95cbcb5b66d83e4c4093fe411693" class="img-responsive img-rounded" />

Este recurso foi financiado por Ifremer

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
### Recurso: Adicionar data/hora fixa ao modo temporal raster
Permite ao usuário selecionar uma data/hora fixa nas propriedades temporais de uma camada raster, permitindo que o início e o fim de um intervalo temporal sejam inferidos por um único valor de entrada.

<img src="images/entries/d61699232fef2797a38e3fcbe18c65d889896308" class="img-responsive img-rounded" />

Este recurso foi financiado por Ifremer

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
## Interfaçe de usuário
### Recurso: Abrir uma aba específica no Painel de Histórico de Mensagens
O QGIS agora suporta a abertura de mensagens em uma aba específica do Painel de Histórico de Mensagens.

Isso pode ser usado, por exemplo, para abrir uma aba específica diretamente para um determinado provedor ou complemento.

Isso é alcançado estendendo o método `openMessageLog` para aceitar o nome da aba como um parâmetro. Se o nome da aba fornecido não puder ser encontrado, o painel será exibido usando seu estado existente.

Incluído com esta alteração está a extensão do método iface, `iface.openMessageLog( tab_name )`.

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
## Simbologia
### Recurso: Adicionar uma opção para excluir categorias não utilizadas no elemento renderizador de símbolo categorizado
Uma nova opção foi adicionada ao elemento de símbolo categorizado para permitir aos usuários remover em massa categorias não utilizadas.

O uso desta opção identificará e removerá automaticamente quaisquer categorias que não correspondam no campo de atributo ou expressão usada para categorizar a camada.

Isso é especialmente útil ao utilizar um subconjunto recortado de dados que herdou um grande conjunto de estilos categorizados.

<img src="images/entries/85eb6c595a8e44e2fd6deb1586215bc523861dfd.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Ben Wirf](https://github.com/benwirf)
## Rótulo
### Recurso: Adicionar configurações para controlar a margem ao redor das etiquetas e evitar etiquetas duplicadas
Duas novas configurações foram introduzidas para etiquetas de camada vetorial, a saber:
- Margem ao redor das etiquetas: Permite definir uma margem ao redor das etiquetas de uma camada, o que evita que todas as outras etiquetas sejam posicionadas a uma distância menor do que esta margem das etiquetas da camada.
- Evitar etiquetas duplicadas: Remove etiquetas dentro de uma distância mínima em TODAS as camadas usando correspondência sensível a maiúsculas e minúsculas.

Isso pode ser usado para melhorar a aparência das etiquetas na renderização de situações geográficas complexas, como dados de rede rodoviária, onde elementos como pistas duplas, estradas de serviço e outras entidades podem resultar no aparecimento de muitos elementos de etiqueta idênticos próximos uns dos outros.

<img src="images/entries/efc5a69fe9fa346ba7b2d6b9c3ec2b6d57b731d0.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Feições 3D
### Recurso: Ferramenta de seção transversal
Uma nova ferramenta foi adicionada para criar seções transversais em uma cena 3D. O usuário pode escolher uma região de interesse na tela do mapa 2D (clicando em três pontos - ponto inicial, ponto final e espessura da seção transversal), o que fará com que a vista 3D filtre tudo o que estiver fora da região. A câmera na vista 3D também é movida para olhar para a região de interesse de lado.

Em comparação com a configuração da extensão da vista 3D, a ferramenta de seção transversal é mais rápida de usar (não precisa recarregar toda a cena quando a seção transversal é ativada/desativada) e permite regiões retangulares rotacionadas.

<img src="images/entries/8034dbe7d55e297f052ef4d310beab10a56ddbb5.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Septima, Klimadatastyrelsen

Este recurso foi desenvolvido por [Matej Bagar](https://github.com/Withalion)
### Recurso: Visualização de globo
Há um novo modo para cenas 3D — visualização de globo — além da tradicional vista 3D baseada em um SRC projetado.

Qualquer tipo de camada de mapa pode ser usado como uma textura 2D para o globo, e renderizadores 3D de camadas de cena em mosaico e camadas de nuvem de pontos são suportados.

A visualização de globo usa o elipsoide do projeto para gerar a malha do globo. É até mesmo possível usar outros corpos celestes, como Marte ou a Lua, se o SRC do projeto estiver configurado adequadamente.

Mais informações:
- [QEP \#301 - Large scenes and globe in QGIS 3D](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/301)
- [Postagem no blog da Cesium](https://cesium.com/blog/2025/06/20/3d-globe-view-now-available-in-qgis/)

<img src="images/entries/b0ebe685540c3191ad07235d63e45176e9694551.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Cesium Ecosystem Grant

Este recurso foi desenvolvido por Lutra Consulting & North Road
### Recurso: Suporte a grandes cenas 3D
Em versões anteriores do QGIS, as vistas de mapa 3D não se comportavam corretamente com cenas maiores que 50-100 quilômetros devido a problemas de precisão numérica - a câmera se movia erraticamente (a ponto de ficar inutilizável) ou as feições tremiam ao aplicar zoom. Isso foi corrigido agora - tanto para cenas locais quanto para cenas de globo, conforme delineado na [QEP 301](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/301).

Este recurso foi financiado por Cesium Ecosystem Grant

Este recurso foi desenvolvido por Lutra Consulting & North Road
## Nuvens de pontos
### Recurso: Atualizar o pdal_wrench para a v1.2
Isso fornece:
- Suporte aprimorado para Nuvens de Pontos Virtuais (VPC) em algoritmos de processamento
- A possibilidade de gerar saída diretamente para Nuvem de Pontos Otimizada para Nuvem (COPC) para vários formatos

Consulte o [registro de alterações do pdal_wrench](https://github.com/PDAL/wrench/releases/tag/v1.2) para mais detalhes sobre outras melhorias.

Este recurso foi financiado por Landesamt für Vermessung und Geoinformation Vorarlberg

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Permitir saída COPC para algoritmos PDAL
Ao aproveitar a dependência atualizada pdal_wrench, as saídas do algoritmo PDAL podem ser geradas como nuvens de pontos otimizadas para a nuvem (COPC)

Este recurso foi financiado por Landesamt für Vermessung und Geoinformation Vorarlberg

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Utilização automática de arquivos de índice COPC em ferramentas de processamento
Se um arquivo COPC possuir um índice disponível, o QGIS agora o utilizará automaticamente por padrão ao executar operações de processamento. Isso tornará algumas operações mais rápidas (p.ex. recorte).

Este recurso foi financiado por Landesamt für Vermessung und Geoinformation Vorarlberg

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Edição de nuvem de pontos
Agora é possível editar camadas de nuvem de pontos nas visualizações de mapa 3D. Os usuários podem escolher qual atributo modificar, o valor de destino e, em seguida, selecionar interativamente os pontos que devem ser modificados.

Há várias ferramentas de mapa para selecionar pontos para edição:
- Selecionar pelo Polígono
- Selecionar pelo Pincel
- Selecionar acima/abaixo da linha

Os usuários podem configurar a filtragem de pontos editados usando expressões do QGIS, de modo que apenas alguns pontos tenham seu valor de atributo modificado.

<div class="col-lg-8 col-md-offset-1">

<div class="iframe">

<div id="player">

</div>

<div class="player-unavailable">

# Ocorreu um erro.{#changelog344 }
<div class="submessage">

<a href="https://www.youtube.com/watch?v=TRxW-g0HYjU" target="_blank">Assista a este vídeo em www.youtube.com</a> ou ative o JavaScript se estiver desativado no seu navegador.

</div>

</div>

</div>

</div>

Este recurso foi financiado por Septima, Klimadatastyrelsen

Este recurso foi desenvolvido pela Lutra Consulting
## Layouts de Impressão
### Recurso: Adicionar configuração de quebra automática após para legendas de layout
A configuração de quebra automática permite que o texto da legenda seja quebrado automaticamente após um comprimento de linha fixo (definido em milímetros).

Isso pode ser usado para evitar larguras excessivas em legendas geradas automaticamente.

<img src="images/entries/ec81517776eea3e38142ca38436789fbdb9e7f9a.png" class="img-responsive img-rounded" />

Este recurso foi financiado por North Road, graças ao SLYR

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Expressões
### Feição: Adicionar função de repetição e variante reversa para strings
As novas expressões incluem:
- Uma nova função 'repeat', que repete uma string um número especificado de vezes
- Uma variante de string para 'reverse' que permite inverter strings

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Funções de expressão para criar SRC a partir de definição em string e para obter o authid do SRC
Foram adicionadas novas funções de expressão que dão suporte ao gerenciamento de sistemas de referência de coordenadas, a saber:
- **crs_from_text**: Cria um sistema de referência de coordenadas a partir de uma definição em string. A definição em string pode ser representada usando um código SRC no formato `auth:id`, uma definição WKT ou uma definição de string PROJ do SRC.
- **crs_to_authid**: Retorna a string identificadora de um sistema de referência de coordenadas no formato `authority:id`, p.ex., `EPSG:4326`.

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
## Digitalização
### Recurso: Adicionar políticas de mesclagem
Semelhante às "políticas" de divisão e duplicação já existentes, o QGIS agora aceita políticas de mesclagem, que podem ser configuradas para determinar os valores iniciais no diálogo de mesclagem de feições.

As políticas podem ser definidas por campo no formulário de atributos do diálogo de propriedades da camada, na seção "Políticas" da configuração de campos.

Os métodos de política incluem:
- Soma: (Apenas campos numéricos) Soma dos valores
- Ponderado por geometria: (Apenas campos numéricos) Usa a média ponderada pela geometria
- Valor padrão: Usa o valor padrão definido no QGIS
- Campo não definido: Limpa o campo e usa o valor padrão do provedor de dados (se existir). Se nenhum valor for especificado, o valor da primeira feição será usado (padrão atual)
- Maior geometria: Usa o valor da feição com a maior geometria (determinada pelo comprimento (tipos de linha), área (tipos de polígono), número de partes (tipos multiponto))
- Valor mínimo: (Apenas campos numéricos) Menor valor
- Valor máximo: (Apenas campos numéricos) Maior valor
- Definir como Nulo: Define o valor do campo para a feição como NULO

<img src="images/entries/544229ddb1a9eb37b3deacd955241731f8aa4c59.png" class="img-responsive img-rounded" />

Esta feição foi financiada pela Pesquisa Nacional de Terras da Finlândia.

Esta feição foi desenvolvida por [Juho Ervasti](https://github.com/JuhoErvasti)
## Gestão de dados
### Recurso: Usar HEIGHT_AVERAGE do RPC quando disponível
O QGIS agora pode posicionar imagens de satélite com mais precisão, especialmente aquelas de produtos DIMAP / Pleiades NEO.

Essa melhoria significa que esses tipos de imagens de satélite serão exibidos em sua localização geográfica correta com maior precisão, mesmo sem dados de elevação adicionais.

<img src="images/entries/6dac68ebcbe251181b8b878ca25e96bee1bf2b33" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Even Rouault](https://github.com/rouault)
### Recurso: Permitir personalização de campos ao importar tabelas de banco de dados
O diálogo de importação de tabelas de banco de dados foi expandido para incluir uma nova seção de mapeamento de campos, que dá aos usuários controle sobre os campos na tabela criada.

Os usuários podem renomear, definir os tipos exatos de campos de destino e ajustar a expressão de origem para cada campo de saída.

Os campos também podem ser excluídos da importação ou novos campos que não existem na tabela de origem podem ser criados.

<img src="images/entries/100dca954811ba2396b0fa2fa7edbbaec32dadb0" class="img-responsive img-rounded" />

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar extensão opcional e filtro baseado em expressão ao importar tabelas para o banco de dados
Quando uma tabela é importada para um banco de dados através do navegador, o usuário agora tem a opção de filtrar os registros copiados por extensão ou expressão.

<img src="images/entries/ac84f4eff2203d0b08b4577eeafa37cff09a6db1" class="img-responsive img-rounded" />

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar suporte a consultas armazenadas na janela Executar SQL
O diálogo "Executar SQL" agora suporta consultas armazenadas, replicando a funcionalidade do DB Manager nas novas ferramentas do navegador.

Os usuários podem inserir consultas armazenadas na sua consulta atual, salvar novas consultas armazenadas e remover consultas através de uma nova ação na barra de ferramentas.

As consultas podem ser armazenadas no projeto atual ou no perfil de usuário local.

<img src="images/entries/b4d094f69e11aee5f1e2de7ad1ea40d3118b32fb.png" class="img-responsive img-rounded" />

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Salvando/Carregando consultas SQL a partir dos diálogos Executar SQL/Atualizar SQL
O suporte foi adicionado ao diálogo Executar SQL e aos diálogos Atualizar SQL, permitindo que os usuários salvam e carreguem consultas SQL para/de arquivos de texto .sql. Isso replica a funcionalidade disponível no DB Manager para as facilidades principais de conexão com banco de dados baseadas no navegador.

A experiência do usuário (UX) foi projetada para imitar a mesma funcionalidade de outras partes padrão do QGIS, como o Editor de Scripts de Processamento com ações na barra de ferramentas para Salvar/Carregar, bem como novas ações para outras operações padrão, incluindo copiar, colar, desfazer e refazer.

<img src="images/entries/6f5e0b09c033f427fb7f9162d1b2be5a763d674c" class="img-responsive img-rounded" />

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Permitir que token(s) OAuth2 extra(s) sejam adicionados aos cabeçalhos
As opções de configuração avançada do OAuth2 agora podem anexar tokens extras enviados pelo endpoint de token OAuth2 como cabeçalhos de requisição HTTP(S). Isso permite um tratamento mais flexível das configurações OAuth, como quando determinados provedores anexam tokens OpenID às suas respostas de token.

Esta alteração está integrada ao gerenciamento de credenciais e está disponível para todos os serviços OAuth2.

<img src="images/entries/2a9dadb3cfbf35b2efea8c7cd9dd4fe49ffbc292" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Converter capitalização de nomes de campos ao importar camadas vetoriais
O diálogo Importar Vetor para migrar camadas vetoriais para fontes de dados agora suporta a opção de transformar automaticamente todos os nomes de campos em minúsculas ou maiúsculas.

<img src="images/entries/dc2c1e575d451c7bd98fb6c3b0a7cebe2800fe04" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Importar apenas feições selecionadas para a tabela do banco de dados
Ao importar feições de camada para uma tabela de banco de dados, uma nova opção de diálogo permite filtrar a importação apenas para as feições selecionadas. Esta opção só está disponível se houver uma seleção atual na camada importada.

<img src="images/entries/4a0b7ca2843d5acb9b2c3b3b2a237d6f7e55a308" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
## Formulários e Widgets
### Recurso: Alternar entre nomes de campos e apelidos de campos em formulários
Em consonância com o [QEP 401](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-401-overview-widget-types.md), as Propriedades da Camada Vetorial foram alternadas para visualizações em árvore baseadas em modelo.

Isso habilitou novas funcionalidades, incluindo a capacidade de alternar entre nomes de campos e apelidos de campos nos painéis Elementos Disponíveis e Layout do Formulário.

Melhorias adicionais incluem:
- Campos órfãos são destacados no Layout do Formulário, emulando a experiência do usuário (UX) de relações quebradas.
- Melhorias em relações quebradas: reter nomes de relações quando a relação ainda estiver disponível no gerenciador de relações,

<img src="images/entries/5501d969ec51c06d6ecf49c691c484bec4d08b33.gif" class="img-responsive img-rounded" />

Este recurso foi financiado pelo [grupo de usuários do QGIS da Suíça](https://qgis.ch/)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
### Recurso: Adicionar uma caixa de pesquisa ao Designer de Formulários de Atributos
Em consonância com o [QEP#401](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-401-overview-widget-types.md), o designer de formulários de arrastar e soltar agora inclui uma caixa de pesquisa para filtrar itens por nome ou apelido, tornando muito mais fácil trabalhar com tabelas e conjuntos de dados que incluem muitos campos de atributos.

Este filtro funciona em ambos os painéis Elementos Disponíveis e Layout do Formulário.

<img src="images/entries/3fefddf7d32b70bf849e390847eca7904ca85ea0.png" class="img-responsive img-rounded" />

Este recurso foi financiado pelo [grupo de usuários do QGIS Suíça](https://qgis.ch)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
## Ferramenta de anáilise
### Recurso: Adicionar parâmetros de entrada à caixa de ferramentas no modelador
Um painel "Caixa de ferramentas" único foi adicionado ao Modelador Gráfico, o qual mescla os objetos dos painéis Entrada e Algoritmo em um único painel. Isso simplifica a experiência do usuário (UX) do Modelador Gráfico, permitindo que os usuários utilizem os filtros de pesquisa em vez de gerenciar abas separadas para ferramentas do modelador.

<img src="images/entries/2372c98c1724436a5d872bab22bd356ab6bae5d8.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [Hauts-de-France](https://www.hautsdefrance.fr/)

Este recurso foi desenvolvido por [Celia Buira](https://github.com/CeliaBuira)
## Processamento
### Recurso: Portar a ferramenta SAGA "Fill Sinks Wang & Liu" para ferramenta nativa
Esta ferramenta altamente requisitada parecia ser frágil e propensa a erros quando executada através do Complemento de Processamento SAGA.

Uma nova ferramenta nativa foi fornecida para oferecer uma ferramenta otimizada pronta para uso que seja estável e eficaz.

Note que, como esta implementação é um clone da implementação do SAGA, bugs presentes na origem estarão presentes na nova ferramenta nativa.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar interface de opções de criação à calculadora raster
As opções de criação raster agora estão expostas na interface da calculadora raster, tanto para o diálogo nativo quanto dentro do diálogo do Algoritmo de Processamento.

<img src="images/entries/f95b1f5cf9163bbb300ce45564d4e1a7a0877271.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Saída temporária no processamento em lote
Camadas de saída temporárias agora são suportadas no utilitário de Processamento em lote, melhorando a capacidade de gerar fontes de dados intermediárias ou realizar experimentos de forma mais eficiente.

<img src="images/entries/6c4eab5ac90474f0d924f460586ff36b9c8df288.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Adicionar suporte básico de arrastar e soltar no designer de modelos
O Modelador Gráfico do QGIS agora suporta soquetes independentes conectados a nós de modelos, que podem ser conectados interativamente via arrastar e soltar.

Isso permite que os usuários conectem rápida e facilmente uma saída de um nó a uma entrada especificada em outro, sem configurar as entradas de cada nó individualmente.

<img src="images/entries/00050aa06ae1565769944d24e26b9d938da2df6c.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Celia Buira](https://github.com/CeliaBuira)
### Recurso: Algoritmo de classificação raster de processamento
O novo algoritmo "Classificação raster" aceita uma coleção de rasters como entrada e cria uma saída com valores de célula correspondentes à ordem de classificação de uma lista de valores de célula obtidos a partir da coleção de entrada de rasters.

Por exemplo, se a lista de valores de entrada para uma determinada célula for \[10,20,30,40\] e a classificação for 2, o valor de saída será 20.

O algoritmo também permite uma classificação por índice negativo. Dada a mesma lista de valores de entrada, \[10,20,30,40\], e usando o valor de classificação -2, o valor de saída será 30.

Finalmente, o algoritmo oferece comportamento de tratamento de sem dados (nodata). Por padrão, os valores de sem dados são excluídos da lista, e uma determinada célula de saída só será definida como sem dados se a classificação for maior que o tamanho da lista de valores. Os usuários também podem escolher um comportamento alternativo, em que um ou mais valores de sem dados para uma determinada célula nas camadas de entrada resultarão em um valor de sem dados para essa célula de saída.

<img src="images/entries/8fe5df608b4c445246e6e0f4379304e062e20b88" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Opções de aplicativo e projeto
### Recurso: Adicionada configuração de projeto para o cálculo de escala, incluindo o novo método "escala no equador"
Uma nova configuração em nível de projeto para o método de cálculo de escala foi adicionada, com opções para:
- no topo do mapa
- na parte inferior do mapa
- no meio do mapa
- média horizontal
- escala no equador

A alteração do método de escala impacta vários comportamentos do sistema, incluindo:
- As novas barras de escala do layout usarão como padrão o método de cálculo de escala do projeto
- Os cálculos de escala serão ajustados, afetando aspectos do projeto, incluindo:
  - renderizações de mapas do elemento da barra de status
  - Métodos de API relacionados à escala como `@map_scale` e semelhantes
  - visibilidade de camadas e símbolos baseada em escala
- Algoritmos de processamento que renderizam mapas respeitarão o método de cálculo de escala do projeto
- O método de escala afeta a renderização de mapas do QGIS Server

Observe que os tamanhos da simbologia determinados em unidades do mapa NÃO são afetados por esta configuração.

O novo método de cálculo de escala "scale at equator" sempre calcula a escala no equador, independentemente da extensão do mapa visível atual. Ele pode ser usado para fornecer uma escala estática e consistente para mapas em sistemas de referência geográficos, independentemente das latitudes realmente visíveis no mapa. Observe que este método é aplicável apenas ao calcular escalas com um sistema de referência baseado em grau.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar filtro de múltiplos códigos de país ao localizador do Nominatim Geocoder
Um novo valor de configuração opcional para o Nominatim Geocoder Locator permite filtrar os resultados para um ou mais países, fornecendo uma string separada por vírgulas dos [códigos de país de duas letras](https://wiki.openstreetmap.org/wiki/Nominatim/Country_Codes) aos quais um usuário gostaria de restringir seus resultados.

<img src="images/entries/ad98e211c26bc952c65e8c84b0323c866cc293f0" class="img-responsive img-rounded" />

Este recurso foi financiado por [level2](https://level2.si/)

Este recurso foi desenvolvido por [Uroš Preložnik](https://github.com/uprel)
## Gráficos de Perfil
### Recurso: Adicionar suporte para indicador de subseções
Os gráficos de perfil agora suportam a exibição de indicadores de subseção, que são renderizados como linhas verticais na ferramenta de perfil. Isso se baseia nos resultados do [QEP#260](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/260) e suporta simbologia de indicador personalizada, além de fornecer indicadores de subseção tanto na visualização de perfil de elevação quanto nos elementos do layout de impressão.

<img src="images/entries/4eb01abb7bde11412b39323f0dc89ac13958e050.png" class="img-responsive img-rounded" />

Este recurso foi financiado pelo BRGM

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)
## Navegador
### Recurso: Portar o histórico de consultas SQL para o navegador
O painel de histórico de consultas de banco de dados agora é exibido no diálogo Executar SQL no navegador, em alinhamento com [QEP#332](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-332-sql-query-history.md).

Isso adiciona uma nova ação de nível superior para abrir a janela de histórico de consultas.

<img src="images/entries/0790aa10b23a8a21663586201234bb438b88bb21.png" class="img-responsive img-rounded" />

Este recurso foi financiado pelo programa de subsídios do QGIS de 2025

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Gerenciamento de projetos aprimorado para projetos armazenados no PostgreSQL
O QGIS agora inclui opções no navegador que permitem manipular projetos do QGIS armazenados em um banco de dados PostGIS. As novas funcionalidades incluem a capacidade de:
- Renomear projeto
- Excluir projeto
- Duplicar projeto
- Mover projeto para o esquema

<img src="images/entries/2ab1e23aae557053f6271e23db145fc791f425ee" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Mostrar diálogo ao importar tabelas via navegador e dar aos usuários opções para controlar a importação
Um novo diálogo solicitará aos usuários uma configuração de importação mais abrangente ao arrastar camadas para fontes de dados no navegador do QGIS, emulando a funcionalidade fornecida pelo complemento DB Manager para importações de dados.

Observe que isso funciona apenas quando uma única camada é selecionada, e o uso de seleções múltiplas continuará a executar uma importação imediata.

Um novo item de menu de contexto "Importar tabela vetorial..." também é fornecido para permitir a importação direta das camadas do projeto atual para um esquema de destino.

As opções do diálogo incluem:
- Substituir destino
- Substituir destino
- Definir chave primária
- Definir coluna de geometria
- Definir SRC de destino
- Definir comentário da tabela de saída

Este trabalho envolveu a refatoração de vários elementos arquiteturais internos referentes à implementação do navegador QGIS e dos provedores de dados. Ele baseia-se em parte nos esforços de [@JanCaha](https://github.com/JanCaha) para portar a funcionalidade de importação do Postgres do DB Manager para o navegador QGIS.

Observe que este recurso atualmente não suporta bancos de dados Oracle, devido à funcionalidade legada utilizada pelo provedor de dados Oracle.

<img src="images/entries/eedf110211aebb2acf61d89108d15ada41b616c8" class="img-responsive img-rounded" />

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Mover tabela para outro esquema para o provedor PostgreSQL
As tabelas do PostgreSQL agora podem ser movidas para outro esquema diretamente no painel de navegação do QGIS.

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Habilitar renomeação de campo para o PostgreSQL
O QGIS agora suporta a renomeação de campos para tabelas PostgreSQL diretamente na interface do painel de navegação do QGIS.

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
## Provedores de dados
### Recurso: Adicionar um parâmetro WFS para featureMode
O URI e a interface do provedor WFS agora suportam um parâmetro "featureMode", que suporta opções para:
- default (Usar a configuração padrão do servidor)
- SimpleFeatures (Habilitar simplificação nas feições retornadas)
- ComplexFeatures (Desabilitar simplificação nas feições retornadas)

Este recurso foi desenvolvido por [Even Rouault](https://github.com/rouault)
### Recurso: Adicionar configuração de conexão para restringir o esquema do PostgreSQL
Este recurso permite que os usuários especifiquem um único esquema para limitar uma conexão Postgres, de forma semelhante à configuração equivalente do provedor Oracle.

Quando definido, apenas as tabelas do esquema correspondente serão incluídas no painel de navegação e na seleção de fonte de dados para a conexão.

Isso pode ser usado para limitar o trabalho de banco de dados necessário para popular tabelas para uma conexão que aponta para um armazenamento de banco de dados grande.

<img src="images/entries/14da725b2b420a05075ba1b09c83786bf5c839f3" class="img-responsive img-rounded" />

Este recurso foi financiado por Regiodata

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar opção para usar requisições POST para conexões WFS
Por padrão, a conexão com um servidor WFS é feita usando requisições GET; no entanto, os usuários agora poderão alternar conexões WFS específicas para utilizar o método HTTP POST, permitindo mais flexibilidade nas configurações de serviços web.

<img src="images/entries/4a70618846a5eac6a459a0262887e3474bb1c091" class="img-responsive img-rounded" />

Este recurso foi financiado pelo Dorset Council

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Permitir consultas SQL como fontes de camada do SQL Server
O QGIS agora permite carregar consultas do SQL Server como camadas de mapa a partir do navegador e atualizar o SQL para camadas de consulta existentes.

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## QGIS Server
### Recurso: Permitir configurar o tamanho do cache de projeto do servidor
Uma nova variável de ambiente `QGIS_SERVER_PROJECT_CACHE_SIZE` foi adicionada, permitindo a configuração do custo do QCache, que anteriormente era um valor fixo no código.

Este recurso foi desenvolvido por [Sandro Mani](https://github.com/manisandro)
### Recurso: Adicionar propriedades do servidor no grupo da árvore de camadas
Os usuários agora podem editar propriedades adicionais do servidor em um grupo de árvore de camadas que serão retornadas na solicitação GetCapabilities. As propriedades disponíveis foram estendidas além das opções anteriores de nome curto, título e resumo para incluir:
- Palavras-chave
- URL de dados (com formato)
- Título e URL de atribuição
- URLs de metadados
- URL e formato da legenda (por padrão, um será gerado)

<img src="images/entries/41632eca99d103daf60c2d90b21ce9a543dfc53f.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Ifremer

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
## Programabilidade
### Recurso: Adicionar método para converter geometria shapely em geometria do QGIS
Em alinhamento com o [QEP#227](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/227), foi fornecido um novo método `QgsGeometry.from_shapely()` para gerar um objeto QgsGeometry a partir de um objeto shapely, melhorando a integração com a biblioteca de geometria shapely, mantendo-a como uma dependência opcional.

Esta funcionalidade foi desenvolvida por [Till Frankenbach](https://github.com/merydian)
### Recurso: Expor ferramentas de GPS do QGIS para a API Python e complementos
A classe de ferramentas de GPS agora está disponível na API do PyQGIS por meio de uma nova classe `QgsAppGpsTools`, acessada via `QgisInterface::gpsTools()`, para que os complementos tenham mais controle sobre a sessão de rastreamento de GPS do QGIS.

A partir do QGIS 3.44, os complementos podem criar uma feição de camada vetorial a partir do rastreamento de GPS atual, usando o método `iface.gpsTools().createFeatureFromGpsTrack()`.

Isso também expõe funcionalidades adicionais, como definir o símbolo da linha de rastreamento de GPS alterando a configuração correspondente em `QgsOptions` e atualizando a geometria de rastreamento de GPS atual correspondente, p.ex., `iface.gpsTools().setGpsTrackLineSymbol( line_symbol )`

Este recurso foi financiado pela [Agência Dinamarquesa da Natureza, Naturstyrelsen](https://naturstyrelsen.dk/)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
## Correções Importantes
### Recurso: Correções de bugs por Even Rouault (Spatialys)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| A importação de CSV para Geopackage (dados x/y) ignora mais de 5 milhões de linhas | [\#60966](https://github.com/qgis/QGIS/issues/60966) | Não reproduzível |  |
| API OGC: A solicitação de criação de feição falha quando o cabeçalho de localização está em minúsculas | [\#61729](https://github.com/qgis/QGIS/issues/61729) | [PR \#61814](https://github.com/qgis/QGIS/pull/61814) | [PR \#61835](https://github.com/qgis/QGIS/pull/61835) |
| \[Backport 3.40\] Coletar commits ausentes | [lista de discussão](https://lists.osgeo.org/pipermail/qgis-developer/2025-May/067555.html) |  | [PR \#61843](https://github.com/qgis/QGIS/pull/61843) |
| Processamento: incapaz de importar tabela não espacial para o PostgreSQL com o comando OGR usando o processamento | [\#61655](https://github.com/qgis/QGIS/issues/61655) | [PR \#61868](https://github.com/qgis/QGIS/pull/61868) | [PR \#62023](https://github.com/qgis/QGIS/pull/62023) |
| Impossibilidade de salvar um valor Nulo em um campo Interger64 para arquivos GeoPackage | [\#61787](https://github.com/qgis/QGIS/issues/61787) | não é possível reproduzir |  |
| Erro no tratamento de GML em resposta a uma requisição GetFeature no serviço WFS | [\#60879](https://github.com/qgis/QGIS/issues/60879) | [PR \#61872](https://github.com/qgis/QGIS/pull/61872) | [PR \#61895](https://github.com/qgis/QGIS/pull/61895) |
| [Tests] Corrigir e desbloquear PyQgsLayerDefinition no QT6 |  | [PR \#61874](https://github.com/qgis/QGIS/pull/61874) | N/A |
| [Tests] Corrigir test_core_ogcutils no QT6 |  | [PR \#61876](https://github.com/qgis/QGIS/pull/61876) | N/A |
| [Tests] Corrigir PyQgsDelimitedTextProvider no QT6 |  | [PR \#61877](https://github.com/qgis/QGIS/pull/61877) | N/A |
| [Tests] Corrigir PyQgsSymbolLayerReadSld no QT6 |  | [PR \#61878](https://github.com/qgis/QGIS/pull/61878) | N/A |
| caminhos de inclusão estranhos incluindo palavras-chave do cmake | [\#61887](https://github.com/qgis/QGIS/issues/61887) | [PR \#61894](https://github.com/qgis/QGIS/pull/61894) | N/A |
| QGIS Server GetProjectSettings não exibe mais o EX_GeographicBoundingBox para projetos com eixo invertido | [\#61999](https://github.com/qgis/QGIS/issues/61999) | [PR \#62002](https://github.com/qgis/QGIS/pull/62002) | [PR \#62036](https://github.com/qgis/QGIS/pull/62036) |
| Spilhaus não é exibido completamente no QGIS 3.42.1 | [\#61318](https://github.com/qgis/QGIS/issues/61318) | [PR \#62002](https://github.com/qgis/QGIS/pull/62002) | [PR \#62036](https://github.com/qgis/QGIS/pull/62036) |
| Testes do QT6: corrigir PyQgsServerAccessControlWFSTransactional |  | [PR \#62034](https://github.com/qgis/QGIS/pull/62034) | N/A |
| OAPIF: A expressão de filtro de camada CQL não é usada na solicitação | [\#60092](https://github.com/qgis/QGIS/issues/60092) | [PR \#62156](https://github.com/qgis/QGIS/pull/62156) | [PR \#62186](https://github.com/qgis/QGIS/pull/62186) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Recurso: Correções de erros por Alessandro Pasotti (QCooperative)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| QGIS Server - O fundo dos rótulos fica transparente com base na transparência da camada | [\#61801](https://github.com/qgis/QGIS/issues/61801) | Não será corrigido (não é um bug) |  |
| Conteúdo inconsistente na especificação openapi do ogcapi | [\#61848](https://github.com/qgis/QGIS/issues/61848) | [PR \#61903](https://github.com/qgis/QGIS/pull/61903) | [PR \#61922](https://github.com/qgis/QGIS/pull/61922) |
| O QGIS Server não lista uma camada no WMS GetCapabilities se a transformação de datum for usada | [\#61293](https://github.com/qgis/QGIS/issues/61293) | Comentários |  |
| QGIS Server 3.40.4 - Estratégia de cache inválida | [\#60947](https://github.com/qgis/QGIS/issues/60947) | [PR \#61907](https://github.com/qgis/QGIS/pull/61907) | N/A |
| Server LTR: OAPIF/WFS3 falha ao descrever coleções - camada pg vazia com SRID de zona UTM | [\#60686](https://github.com/qgis/QGIS/issues/60686) | não é possível reproduzir |  |
| Renderização incorreta para HIGHLIGHT_LABEL_ROTATION acima de 89° | [\#54598](https://github.com/qgis/QGIS/issues/54598) | Problema antigo: questionado o autor e colocado em feedback |  |
| O padrão CGIDIR para UNIX está incorreto (bin, deveria ser libexec/cgi-bin ou pelo menos não bin) | [\#54424](https://github.com/qgis/QGIS/issues/54424) | Old issue: asked for feedback |  |
| Problema de desempenho ao editar grandes camadas PostGIS. | [\#61879](https://github.com/qgis/QGIS/issues/61879) | Informações insuficientes: colocado em feedback e recomendado contratar um consultor |  |
| Novo diálogo de conexão HTTP (WMS e semelhantes) muito alto | [\#61867](https://github.com/qgis/QGIS/issues/61867) | [PR \#61912](https://github.com/qgis/QGIS/pull/61912) | Não crítico |
| Problemas com o valor \<NULL\> no mapeamento de valores | [\#61865](https://github.com/qgis/QGIS/issues/61865) | [PR \#61915](https://github.com/qgis/QGIS/pull/61915) | [PR \#61939](https://github.com/qgis/QGIS/pull/61939) |
| A restrição de expressão requer nomes de campos sensíveis a maiúsculas e minúsculas enquanto o formulário está aberto | [\#61740](https://github.com/qgis/QGIS/issues/61740) | [PR \#61928](https://github.com/qgis/QGIS/pull/61928) | [PR \#61949](https://github.com/qgis/QGIS/pull/61949) |
| Campos de atributo de matriz JSON não são suportados | [\#61728](https://github.com/qgis/QGIS/issues/61728) | [PR \#61938](https://github.com/qgis/QGIS/pull/61938) | Arriscado |
| WMS: O analisador assume incorretamente que PositionType contém apenas um único espaço (mas podem existir múltiplos espaços) | [\#61399](https://github.com/qgis/QGIS/issues/61399) | [PR \#61963](https://github.com/qgis/QGIS/pull/61963) | [PR \#61986](https://github.com/qgis/QGIS/pull/61986) |
| A classificação graduada oferece campos de data/data-hora, mas não oferece suporte a eles | [\#61767](https://github.com/qgis/QGIS/issues/61767) | [PR \#61964](https://github.com/qgis/QGIS/pull/61964) | [PR \#61987](https://github.com/qgis/QGIS/pull/61987) |
| Vetorização Avançada: Janela flutuante não está funcionando corretamente | [\#61587](https://github.com/qgis/QGIS/issues/61587) | [PR \#61979](https://github.com/qgis/QGIS/pull/61979) | [PR \#62114](https://github.com/qgis/QGIS/pull/62114) |
| QGIS Server coloca aspas na dica de mapa html | [\#61380](https://github.com/qgis/QGIS/issues/61380) | não será corrigido (não é um bug) |  |
| A opção de camada de cobertura oculta permanece ativa após desativar a geração de atlas no layout | [\#61946](https://github.com/qgis/QGIS/issues/61946) | [PR \#61993](https://github.com/qgis/QGIS/pull/61993) | [PR \#62066](https://github.com/qgis/QGIS/pull/62066) |
| Redefinição indesejada da unidade selecionada pelo usuário de distância/área nas ferramentas de processamento | [\#61470](https://github.com/qgis/QGIS/issues/61470) | [PR \#61997](https://github.com/qgis/QGIS/pull/61997) | [PR \#62021](https://github.com/qgis/QGIS/pull/62021) |
| PG: Não é possível adicionar/atualizar feição quando o campo numérico com padrão numérico está definido como padrão | [\#61529](https://github.com/qgis/QGIS/issues/61529) | [PR \#62010](https://github.com/qgis/QGIS/pull/62010) | Arriscado |
| No algoritmo Refatorar campos, o campo para "Expressão de origem" é carregado da camada incorreta quando a opção "apenas feições selecionadas" está marcada | [\#62019](https://github.com/qgis/QGIS/issues/62019) | [PR \#62124](https://github.com/qgis/QGIS/pull/62124) | [PR \#62235](https://github.com/qgis/QGIS/pull/62235) |
| Fuso horário incorreto do valor padrão ao adicionar feição filha | [\#62121](https://github.com/qgis/QGIS/issues/62121) | não será corrigido (não é um bug) |  |
| Medição elipsoidal não funciona quando o projeto está usando um SRC personalizado | [\#61299](https://github.com/qgis/QGIS/issues/61299) | [PR \#62212](https://github.com/qgis/QGIS/pull/62212) | [PR \#62252](https://github.com/qgis/QGIS/pull/62252) |
| [Processamento] "Selecionar por expressão" não funciona com algumas expressões | [\#62231](https://github.com/qgis/QGIS/issues/62231) | [PR \#62233](https://github.com/qgis/QGIS/pull/62233) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Funcionalidade: Correções de bugs por Jacky Volpes (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| QgsOptions: O valor da localidade é salvo apenas se não estiver vazio | [\#52359](https://github.com/qgis/QGIS/issues/52359) | [PR \#62137](https://github.com/qgis/QGIS/pull/62137) | [PR \#62171](https://github.com/qgis/QGIS/pull/62171) |
| Extensão não atualizada após digitalizar feições em uma camada de memória | [\#60830](https://github.com/qgis/QGIS/issues/60830) | [PR \#62159](https://github.com/qgis/QGIS/pull/62159) | [PR \#62189](https://github.com/qgis/QGIS/pull/62189) |
| Problema com a combinação de geometrias e mergeLines | [\#61136](https://github.com/qgis/QGIS/issues/61136) | [PR \#62184](https://github.com/qgis/QGIS/pull/62184) |  |
| Interrupção na ativação do Atlas | [\#59610](https://github.com/qgis/QGIS/issues/59610) | [PR \#62260](https://github.com/qgis/QGIS/pull/62260) | [PR \#62288](https://github.com/qgis/QGIS/pull/62288) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Jacky Volpes (Oslandia)](https://oslandia.com/en/)
### Funcionalidade: Correções de bugs por Jean Felder (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| QgsOptions: O valor da localidade é salvo apenas se não estiver vazio | [\#52359](https://github.com/qgis/QGIS/issues/52359) | [PR \#62137](https://github.com/qgis/QGIS/pull/62137) | [PR \#62171](https://github.com/qgis/QGIS/pull/62171) |
| Extensão não atualizada após digitalizar feições em uma camada de memória | [\#60830](https://github.com/qgis/QGIS/issues/60830) | [PR \#62159](https://github.com/qgis/QGIS/pull/62159) | [PR \#62189](https://github.com/qgis/QGIS/pull/62189) |
| Problema com a combinação de geometrias e mergeLines | [\#61136](https://github.com/qgis/QGIS/issues/61136) | [PR \#62184](https://github.com/qgis/QGIS/pull/62184) |  |
| Interrupção na ativação do Atlas | [\#59610](https://github.com/qgis/QGIS/issues/59610) | [PR \#62260](https://github.com/qgis/QGIS/pull/62260) | [PR \#62288](https://github.com/qgis/QGIS/pull/62288) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Jean Felder (Oslandia)](https://oslandia.com/en/)
### Recurso: Correções de bugs por Alexander Bruy (QCooperative)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Melhor suporte para SQL e camadas virtuais como entradas no Processamento | [\#39138](https://github.com/qgis/QGIS/issues/39138) | [PR \#61880](https://github.com/qgis/QGIS/pull/61880) | [PR \#61902](https://github.com/qgis/QGIS/pull/61902) |
| O uso de camada virtual gera erro nos algoritmos de processamento do GDAL | [\#59364](https://github.com/qgis/QGIS/issues/59364) | [PR \#61880](https://github.com/qgis/QGIS/pull/61880) | [PR \#61902](https://github.com/qgis/QGIS/pull/61902) |
| ativar GdalAlgorithmsVectorTest no QT6 |  | [PR \#61882](https://github.com/qgis/QGIS/pull/61882) | N/A |
| corrigir teste PyQgsFloatingWidget no Qt6 |  | [PR \#61885](https://github.com/qgis/QGIS/pull/61885) | N/A |
| corrigir teste PyQgsNetworkAccessManager no Qt6 |  | [PR \#61886](https://github.com/qgis/QGIS/pull/61886) | N/A |
| ativar testes de algoritmos do QGIS (parte 2) no Qt6 |  | [PR \#61888](https://github.com/qgis/QGIS/pull/61888) | N/A |
| Harmonização de vocabulário do GeoPackage | [\#60990](https://github.com/qgis/QGIS/issues/60990) | [PR \#61893](https://github.com/qgis/QGIS/pull/61893) | N/A |
| chamadas QSettings.beginReadArray/endArray desbalanceadas | [\#61373](https://github.com/qgis/QGIS/issues/61373) | [PR \#61904](https://github.com/qgis/QGIS/pull/61904) | [PR \#61923](https://github.com/qgis/QGIS/pull/61923) |
| Estilização da malha, a precisão parece muito pequena? | [\#50950](https://github.com/qgis/QGIS/issues/50950) | [PR \#61905](https://github.com/qgis/QGIS/pull/61905) | [PR \#61926](https://github.com/qgis/QGIS/pull/61926) |
| Inconsistência nas janelas de diálogo de conexão / camada do PostgreSQL / PostGIS | [\#59886](https://github.com/qgis/QGIS/issues/59886) | [PR \#61908](https://github.com/qgis/QGIS/pull/61908) | N/A |
| A geometria de translação não cria um vetor 3D a partir de 2D se deltaZ for uma expressão | [\#56495](https://github.com/qgis/QGIS/issues/56495) | [PR \#61906](https://github.com/qgis/QGIS/pull/61906) | [PR \#61933](https://github.com/qgis/QGIS/pull/61933) |
| Após excluir a camada XYZ recém-adicionada... ela ainda existe | [\#53933](https://github.com/qgis/QGIS/issues/53933) | não é possível reproduzir |  |
| TypeError: EnumType.__call__()... | [\#58312](https://github.com/qgis/QGIS/issues/58312) | não é possível reproduzir |  |
| projects/anonymize\_\*\_projects não afeta projectMetadata.author | [\#42413](https://github.com/qgis/QGIS/issues/42413) | [PR \#61945](https://github.com/qgis/QGIS/pull/61945) | [PR \#61959](https://github.com/qgis/QGIS/pull/61959) |
| Inconsistências nos diálogos de conexão de provedores | [\#43951](https://github.com/qgis/QGIS/issues/43951) | [PR \#61948](https://github.com/qgis/QGIS/pull/61948) | N/A |
| Gerenciador de fontes e diálogo de configuração WMS muito altos | [\#60477](https://github.com/qgis/QGIS/issues/60477) | [PR \#61948](https://github.com/qgis/QGIS/pull/61948) | N/A |
| Novo diálogo de conexão HTTP (WMS e semelhantes) muito alto | [\#61867](https://github.com/qgis/QGIS/issues/61867) | [PR \#61948](https://github.com/qgis/QGIS/pull/61948) | N/A |
| objectName duplicado no diálogo do oracle | não relatado | [PR \#61944](https://github.com/qgis/QGIS/pull/61944) | N/A |
| "Salvar como" não funciona... | [\#30130](https://github.com/qgis/QGIS/issues/30130) | [PR \#61960](https://github.com/qgis/QGIS/pull/61960) | N/A |
| Modificar o SRC do projeto... não atualiza a exibição do SRC das coordenadas | [\#61684](https://github.com/qgis/QGIS/issues/61684) | [PR \#61995](https://github.com/qgis/QGIS/pull/61995) | N/A |
| Elemento de seleção de SRC não é atualizado quando o SRC do projeto muda | [\#56454](https://github.com/qgis/QGIS/issues/56454) | [PR \#61989](https://github.com/qgis/QGIS/pull/61989) | [PR \#62022](https://github.com/qgis/QGIS/pull/62022) |
| A escolha para estilos padrão/do projeto está faltando... | [\#58653](https://github.com/qgis/QGIS/issues/58653) | [PR \#62012](https://github.com/qgis/QGIS/pull/62012) | N/A |
| Alterar o SRC de um novo projeto não altera o SRC da anotação | [\#48046](https://github.com/qgis/QGIS/issues/48046) | não é possível reproduzir, já corrigido |  |
| propriedade "editável" é enganosa na visualização JSON | [\#47755](https://github.com/qgis/QGIS/issues/47755) | [PR \#62064](https://github.com/qgis/QGIS/pull/62064) | N/A |
| O ícone ‘SRC atual’ mostra o SRC anterior | [\#53768](https://github.com/qgis/QGIS/issues/53768) | [PR \#62209](https://github.com/qgis/QGIS/pull/62209) | [PR \#62236](https://github.com/qgis/QGIS/pull/62236) |
| Interrupção ao clicar no nó da tabela de relações | [\#56481](https://github.com/qgis/QGIS/issues/56481) | não é possível reproduzir |  |
| O arquivo de documentação grass7.txt não está atualizado | [\#29140](https://github.com/qgis/QGIS/issues/29140) | [PR \#62210](https://github.com/qgis/QGIS/pull/62210) | N/A |
| AttributeError: o objeto 'NoneType' não possui o atributo 'fields' | [\#62224](https://github.com/qgis/QGIS/issues/62224) | [PR \#62253](https://github.com/qgis/QGIS/pull/62253) | [PR \#62291](https://github.com/qgis/QGIS/pull/62291) |
| Campo selecionado não limpo ao alterar a camada no processamento | [\#39351](https://github.com/qgis/QGIS/issues/39351) | [PR \#62241](https://github.com/qgis/QGIS/pull/62241) | [PR \#62305](https://github.com/qgis/QGIS/pull/62305) |
| pyqgis: QgsGraph | [\#56172](https://github.com/qgis/QGIS/issues/56172) | [PR \#62316](https://github.com/qgis/QGIS/pull/62316) | N/A |
| qgsidentifyresultsdialog.cpp: ‘melhor abordagem’ vs. ‘abordagem antiga frágil’ | [\#61499](https://github.com/qgis/QGIS/issues/61499) | não é possível reproduzir |  |
| exportar para .dxf define as unidades para polegadas imperiais | [\#50579](https://github.com/qgis/QGIS/issues/50579) | funciona para mim, corrigido na origem |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Recurso: Correções de bugs por Stefanos Natsis (LutraConsulting)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Falha na conexão do cliente STAC | [\#62232](https://github.com/qgis/QGIS/issues/62232) | [PR \#62258](https://github.com/qgis/QGIS/pull/62258) | N/A |
| [navegador] Menus inadequados no menu de contexto de conexão do Postgres | [\#62183](https://github.com/qgis/QGIS/issues/62183) | [PR \#62270](https://github.com/qgis/QGIS/pull/62270#discussion_r2149355232) | N/A |
| QGIS master sofre interrupção ao tentar usar a ferramenta de remodelar feições | [\#55859](https://github.com/qgis/QGIS/issues/55859) | [PR \#62295](https://github.com/qgis/QGIS/pull/62295) | [PR \#62326](https://github.com/qgis/QGIS/pull/62326) |
| Remodelar feições não consegue lidar com exclaves resultantes | [\#24884](https://github.com/qgis/QGIS/issues/24884) | [PR \#62312](https://github.com/qgis/QGIS/pull/62312) |  |
| A ferramenta de remodelar não obedece a 'Evitar sobreposições' quando uma feição está selecionada. | [\#61720](https://github.com/qgis/QGIS/issues/61720) | [PR \#62312](https://github.com/qgis/QGIS/pull/62312) |  |
| Corrigir a remodelação ao aderir ao segmento | não relatado | [PR \#62315](https://github.com/qgis/QGIS/pull/62315) |  |
| Exceção GEOS não tratada ao remodelar | não relatado | [PR \#62322](https://github.com/qgis/QGIS/pull/62322) |  |
| Remodelar retorna Sucesso em vez de NadaAconteceu | não relatado | [PR \#62323](https://github.com/qgis/QGIS/pull/62323) | [PR \#62336](https://github.com/qgis/QGIS/pull/62336) |
| A ferramenta de remodelar tenta executar com um único ponto digitalizado | não relatado | [PR \#62324](https://github.com/qgis/QGIS/pull/62324) |  |
| Corrigir interrupção ao desfazer o primeiro ponto digitalizado nas ferramentas de mapa de formas | não relatado | [PR \#62335](https://github.com/qgis/QGIS/pull/62335) |  |
| Corrigir interrupção em ferramentas de forma quando não há pontos suficientes digitalizados | não relatado | [PR \#62338](https://github.com/qgis/QGIS/pull/62338) |  |
| Interrupção a qualquer momento que tento modificar um polígono com "Ativar rastreamento" ativado. | [\#60856](https://github.com/qgis/QGIS/issues/60856) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| A função de rastreamento no conjunto de ferramentas de aderência faz com que o QGIS seja fechado quando iniciado | [\#60978](https://github.com/qgis/QGIS/issues/60978) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| Interrupção na vetorização com a ferramenta de rastreamento | [\#62163](https://github.com/qgis/QGIS/issues/62163) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| O QGIS 3.40.7 Bratislava sofre interrupção sempre que tento usar a ferramenta de rastreamento para criar polígonos | [\#62342](https://github.com/qgis/QGIS/issues/62342) | [PR \#62345](https://github.com/qgis/QGIS/pull/62345) |  |
| Comportamento incorreto das configurações avançadas de topologia em camadas independentes | não é um bug |  |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Correções de bugs por Germán Carrillo (OPENGIS)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Relações antigas no formulário (após exportar a camada para um novo arquivo e aplicar o estilo antigo) não podem ser excluídas | [\#44683](https://github.com/qgis/QGIS/issues/44683) | Não é possível reproduzir |  |
| [Caixa de ferramentas de Processamento] Caixa de pesquisa (resultado) não é atualizada quando a lista de provedores muda | [\#26435](https://github.com/qgis/QGIS/issues/26435) | [PR \#62162](https://github.com/qgis/QGIS/pull/62162) | Não |
| Erros JSON ambíguos | [\#42832](https://github.com/qgis/QGIS/issues/42832) | [PR \#62247](https://github.com/qgis/QGIS/pull/62247) | [PR \#62262](https://github.com/qgis/QGIS/pull/62262) |
| Disibir camada de pontos como entrada para a Caixa Delimitadora Mínima Orientada | [\#62126](https://github.com/qgis/QGIS/issues/62126) | [PR \#62300](https://github.com/qgis/QGIS/pull/62300) | [PR \#62330](https://github.com/qgis/QGIS/pull/62330) |
| Ao salvar SLD no DB, certifique-se de que os erros sejam relatados aos chamadores (como o algoritmo de camadas de empacotamento) | não relatado | [PR \#62332](https://github.com/qgis/QGIS/pull/62332) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta feição foi desenvolvida por [Germán Carrillo (OPENGIS)](https://opengis.ch/)
### Recurso: Correções de bugs por Mathieu Pellerin (OPENGIS)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| O QGIS falha ao importar sprites de estilos de mosaico vetorial do OpenStreetMap | não relatado | [PR \#62175](https://github.com/qgis/QGIS/pull/62175) |  |
| A barra de menu não está respeitando o tamanho da fonte definido na compilação do qt6 | [\#62007](https://github.com/qgis/QGIS/issues/62007) | [PR \#62086](https://github.com/qgis/QGIS/pull/62086) |  |
| No QGIS Qt6, a interface gráfica para selecionar o Perfil não está bem visível | [\#61557](https://github.com/qgis/QGIS/issues/61557) | [PR \#62083](https://github.com/qgis/QGIS/pull/62083) |  |
| Recortar por extensão imprime erro no console | [\#61365](https://github.com/qgis/QGIS/issues/61365) | [PR \#62075](https://github.com/qgis/QGIS/pull/62075) | [PR \#62094](https://github.com/qgis/QGIS/pull/62094) |
| QGIS trava/não responde, alto uso de CPU ao definir unidades de espaçamento horizontal e vertical no "preenchimento de padrão de pontos" para "metros na escala" | [\#53550](https://github.com/qgis/QGIS/issues/53550) | [PR \#62074](https://github.com/qgis/QGIS/pull/62074) | [PR \#62106](https://github.com/qgis/QGIS/pull/62106) |
| Tradução de projeto ocorrendo apenas para .qgs, não para .qgz | [\#61485](https://github.com/qgis/QGIS/issues/61485) | [PR \#62070](https://github.com/qgis/QGIS/pull/62070) | [PR \#62101](https://github.com/qgis/QGIS/pull/62101) |
| Preso no modo de deslocamento ao usar tanto o botão do meio do mouse quanto a barra de espaço para deslocar no modelo ou leiaute | [\#61528](https://github.com/qgis/QGIS/issues/61528) | [PR \#62069](https://github.com/qgis/QGIS/pull/62069) | [PR \#62093](https://github.com/qgis/QGIS/pull/62093) |
| Desmarcar "Incluir dimensão Z" ainda inclui Z quando o tipo de geometria é Automático | [\#61554](https://github.com/qgis/QGIS/issues/61554) | [PR \#62068](https://github.com/qgis/QGIS/pull/62068) | [PR \#62092](https://github.com/qgis/QGIS/pull/62092) |
| O estilo da fonte da etiqueta reverte para Regular em interface de usuário não em inglês (LTR, Qt5) | [\#61660](https://github.com/qgis/QGIS/issues/61660) | [PR \#62067](https://github.com/qgis/QGIS/pull/62067) | [PR \#62080](https://github.com/qgis/QGIS/pull/62080) |
| Atalhos personalizados não estão substituindo os padrão quando importados do XML | [\#61717](https://github.com/qgis/QGIS/issues/61717) | [PR \#62063](https://github.com/qgis/QGIS/pull/62063) |  |
| O QGIS falha ao manipular uma fonte contendo um caminho relativo para a raiz do servidor hospedando o json de estilo | não relatado | [PR \#62062](https://github.com/qgis/QGIS/pull/62062) | [PR \#62084](https://github.com/qgis/QGIS/pull/62084) |
| Não é possível salvar camadas como gpkg.zip | [\#61773](https://github.com/qgis/QGIS/issues/61773) | [PR \#62049](https://github.com/qgis/QGIS/pull/62049) | [PR \#62185](https://github.com/qgis/QGIS/pull/62185) |
| a caixa de atributos de entrada de aparência não aparece marcada | [\#61994](https://github.com/qgis/QGIS/issues/61994) | [PR \#62047](https://github.com/qgis/QGIS/pull/62047) | [PR \#62056](https://github.com/qgis/QGIS/pull/62056) |
| QGIS-Locator, comportamento alterado entre 3.22 e 3.4x | [\#62013](https://github.com/qgis/QGIS/issues/62013) | [PR \#62043](https://github.com/qgis/QGIS/pull/62043) | [PR \#62058](https://github.com/qgis/QGIS/pull/62058) |
| Vários problemas de espaçamento e tamanho em diálogos de nova conexão | não relatado | [PR \#62041](https://github.com/qgis/QGIS/pull/62041) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Mathieu Pellerin (OPENGIS)](https://opengis.ch/)
### Recurso: Correções de bugs por Julien Cabieces (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| As cores em saídas PDF aparecem desbotadas e não são renderizadas corretamente | [\#61674](https://github.com/qgis/QGIS/issues/61674) | [PR \#62091](https://github.com/qgis/QGIS/pull/62091) | [PR \#62107](https://github.com/qgis/QGIS/pull/62107) |
| [Oracle] Correção do teste PyQgsProviderRegistry | teste do qt6 falhando | [PR \#62109](https://github.com/qgis/QGIS/pull/62109) | Não |
| Designer de Modelo - Conversor Python não está gerando chaves únicas | [\#54150](https://github.com/qgis/QGIS/issues/54150) | [PR \#62261](https://github.com/qgis/QGIS/pull/62261) | [PR \#62329](https://github.com/qgis/QGIS/pull/62329) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funcionalidade: Correções de bugs por Nyall Dawson (North Road)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Corrigir manipulação de teclas do modo caminhada | Não relatados | [PR \#62331](https://github.com/qgis/QGIS/pull/62331) | N/A |
| Aumentar o limite de alocação do QImageReader para compilações do qt6 | Não relatados | [PR \#62320](https://github.com/qgis/QGIS/pull/62320) | N/A |
| Não tentar passar atributos não definidos para backends ArcGIS REST | [\#61673](https://github.com/qgis/QGIS/issues/61673) | [PR \#62061](https://github.com/qgis/QGIS/pull/62061) | [PR \#62249](https://github.com/qgis/QGIS/pull/62249) |
| Corrigir regressão grave na manipulação booleana em expressões | [\#61072](https://github.com/qgis/QGIS/issues/61072) | [PR \#62217](https://github.com/qgis/QGIS/pull/62217) | [PR \#62248](https://github.com/qgis/QGIS/pull/62248) |
| Não renderizar efeitos que requerem rasterização ao forçar vetorial | [\#58230](https://github.com/qgis/QGIS/issues/58230) | [PR \#62218](https://github.com/qgis/QGIS/pull/62218) | N/A |
| Corrigir contagens de feições do renderizador de símbolos categorizados para valores nulos | [\#52690](https://github.com/qgis/QGIS/issues/52690) | [PR \#62174](https://github.com/qgis/QGIS/pull/62174) | [PR \#62203](https://github.com/qgis/QGIS/pull/62203) |
| Tentar extrair apenas polígonos dos resultados de Voronoi | [\#62158](https://github.com/qgis/QGIS/issues/62158) | [PR \#62173](https://github.com/qgis/QGIS/pull/62173) | [PR \#62194](https://github.com/qgis/QGIS/pull/62194) |
| [processing] Corrigir opção de mostrar contagem de feições, ordenação de camadas de saída | [\#61146](https://github.com/qgis/QGIS/issues/61146) | [PR \#62143](https://github.com/qgis/QGIS/pull/62143) | [PR \#62172](https://github.com/qgis/QGIS/pull/62172) |
| Não finalizar estatísticas de string após cada adição de valor | [\#62122](https://github.com/qgis/QGIS/issues/62122) | [PR \#62170](https://github.com/qgis/QGIS/pull/62170) | [PR \#62192](https://github.com/qgis/QGIS/pull/62192) |
| Corrigir compilação com SIP \>= 6.11 | [\#61951](https://github.com/qgis/QGIS/issues/61951) | [PR \#62113](https://github.com/qgis/QGIS/pull/62113) | [PR \#62142](https://github.com/qgis/QGIS/pull/62142) |
| Usar métodos virtuais protegidos e não privados para classes de ferramentas de mapa | Não relatados | [PR \#62097](https://github.com/qgis/QGIS/pull/62097) | [PR \#62112](https://github.com/qgis/QGIS/pull/62112) |
| Evitar painéis acopláveis sobrepostos corrompidos ao alterar primeiro de diálogo para acoplável | Não relatados | [PR \#62102](https://github.com/qgis/QGIS/pull/62102) | N/A |
| Corrigir área de rolagem instável ao usar a roda do mouse em compilações do qt6 | Não relatados | [PR \#62099](https://github.com/qgis/QGIS/pull/62099) | N/A |
| Corrigir comparadores | [\#62045](https://github.com/qgis/QGIS/issues/62045) | [PR \#62081](https://github.com/qgis/QGIS/pull/62081) | [PR \#62118](https://github.com/qgis/QGIS/pull/62118) |
| [processing] Corrigir execução de modelos aninhados | [\#60883](https://github.com/qgis/QGIS/issues/60883) | [PR \#62079](https://github.com/qgis/QGIS/pull/62079) | [PR \#62100](https://github.com/qgis/QGIS/pull/62100) |
| Corrigir cálculo de custo para estratégia de velocidade com valores nulos/negativos | [\#61667](https://github.com/qgis/QGIS/issues/61667) | [PR \#62044](https://github.com/qgis/QGIS/pull/62044) | [PR \#62059](https://github.com/qgis/QGIS/pull/62059) |
| Corrigir variáveis disponíveis para anotações de grade ausentes para o símbolo de grade | Não relatados | [PR \#61943](https://github.com/qgis/QGIS/pull/61943) | [PR \#61957](https://github.com/qgis/QGIS/pull/61957) |
| Adicionar nova enumeração para política de renderização rasterizada | [\#58230](https://github.com/qgis/QGIS/issues/58230) | [PR \#61942](https://github.com/qgis/QGIS/pull/61942) | N/A |
| Corrigir modos de mistura ignorados quando a máscara de etiqueta está habilitada | [\#43141](https://github.com/qgis/QGIS/issues/43141) | [PR \#61901](https://github.com/qgis/QGIS/pull/61901) | N/A |
| O teste de texto delimitado pode ser executado no qt6 agora | Não relatados | [PR \#61900](https://github.com/qgis/QGIS/pull/61900) | N/A |
| Corrigir testes de rotulagem de camada de malha que não estavam sendo executados de fato | Não relatados | [PR \#61899](https://github.com/qgis/QGIS/pull/61899) | [PR \#61909](https://github.com/qgis/QGIS/pull/61909) |
| [ogr] Manipular adição automática de prefixo vsizip para arquivos vsicurl | [\#61561](https://github.com/qgis/QGIS/issues/61561) | [PR \#61854](https://github.com/qgis/QGIS/pull/61854) | [PR \#61896](https://github.com/qgis/QGIS/pull/61896) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
