---
HasBanner: false
draft: false
releaseDate: '2025-02-21'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.42
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.42{#changelog342 }
![](images/projects/b5beabaeef257557086b43ccdceffed3c78d8676.png)

Data de lançamento: 2025-02-21

O Projeto QGIS anuncia com orgulho o lançamento do QGIS 3.42, um passo significativo adiante no desenvolvimento de Sistemas de Informação Geográfica Livres e de Código Aberto. Este lançamento baseia-se nas fundações sólidas de versões anteriores, introduzindo novos e empolgantes recursos e aprimoramentos que agilizarão fluxos de trabalho e capacitarão os usuários em seus esforços de análise espacial.

Aprimoramentos notáveis foram introduzidos para feições que vão além da moldura de mapa tradicional, tais como vários aspectos de Visualizações de Mapa 3D, gráficos e perfis, bem como um novo elemento de visão geral de Nuvem de Pontos Virtual para navegação aprimorada em conjuntos de dados complexos. É fornecido maior controle para a funcionalidade cartográfica, como propriedades de etiquetas baseadas em CSS e extensões para a API Python, enquanto tipos de dados avançados, como Malhas e Nuvens de Pontos, também receberam sua parcela justa de melhorias.

Um novo conjunto de Ferramentas de Metadados foi adicionado à caixa de ferramentas de Processamento (juntamente com várias outras novas adições e aprimoramentos), enquanto uma nova feição permitirá aos usuários rotular Pixels em dados Raster. As ferramentas de layout não foram esquecidas, e o console Python do QGIS também possui um novo recurso de ajuda interativa com integração direta com fontes de documentação do projeto para uma experiência de desenvolvedor aprimorada.

Para um tour rápido por todas as novas funcionalidades introduzidas, você pode assistir ao [vídeo de destaque no YouTube](https://www.youtube.com/watch?v=v6Ejov4u7xk).

[![](https://img.youtube.com/vi/v6Ejov4u7xk/0.jpg)](https://www.youtube.com/watch?v=v6Ejov4u7xk)

O QGIS é um esforço comunitário e gostaríamos de estender um agradecimento especial aos desenvolvedores, documentadores, testadores e às muitas pessoas que dedicam seu tempo e esforço (ou financiam pessoas para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou contribuir para tornar o QGIS ainda mais incrível, visite [QGIS.ORG](https://qgis.org) e dê uma mãozinha!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras, grandes ou pequenas, para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, por favor visite nossa [página de membros mantenedores](https://qgis.org/en/site/about/sustaining_members.html) para mais detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar os esforços de correção de bugs. Uma lista completa dos patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" level="flagship" >}}

[Clique aqui para ver todos os nossos membros mantenedores]({{< ref "/funding/membership/members.md" >}})

O QGIS é um software livre e você não tem obrigação de pagar nada para usá-lo - na verdade, queremos incentivar as pessoas em todo o mundo a usá-lo, independentemente de seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.
## Simbologia
### Feição: Adicionar buffer de extensão configurável aos símbolos
Em versões anteriores do QGIS, apenas feições localizadas dentro da extensão da tela eram consideradas para renderização sob certas condições.

Isso causaria problemas com certas simbologias, especialmente ao usar geradores de geometria complexos, pois os usuários não veriam feições onde o símbolo renderizado poderia ter aparecido dentro da tela, mas a feição de origem não.

Por exemplo, se usar uma feição de ponto para gerar um polígono de buffer como `buffer(@geometry, 7)`, o buffer não será renderizado se o ponto não estiver dentro da extensão da tela.

Uma nova opção de configuração para símbolos permite um buffer da extensão da tela para envolver essas feições adicionais dentro das restrições definidas pelo usuário e equilibrar o desempenho com requisitos complexos de visualização de dados.

![](images/entries/bf954ba6632135c099f5e5d7f8db594e19dc01a2.png)

Esta feição foi financiada pela Pesquisa Nacional de Terras da Finlândia.

Esta feição foi desenvolvida por [Juho Ervasti](https://github.com/JuhoErvasti)
## Rótulo
### Feição: Rotulagem de raster
O QGIS agora permite que pixels raster sejam rotulados com o valor obtido de uma banda raster. As etiquetas são registradas no mecanismo de rotulagem e, portanto, participarão da resolução de conflitos de etiquetas e da prevenção de sobreposição. As opções incluem:
- Seleção da banda de onde obter os valores
- Uso de QgsNumericFormat para personalizar o formato de número para as etiquetas
- Usa renderizador de texto, portanto suporta buffers, sombras, etc
- Prioridade do rótulo
- Visibilidade dependente da escala
- Visibilidade opcional dependente do tamanho do pixel, ex.: mostrar apenas quando os pixels forem &gt; 4 mm de tamanho
- Controle de índice Z, modo de prevenção de sobreposição
- Opção para mostrar valores reamostrados sobre pixels vizinhos

![](images/entries/0ac302054a6a0e64bc140f4e7ebd403f0894a634.png)

Esta feição foi financiada pelo Cantão de Neuchâtel

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Feição: Distâncias de tabulação personalizadas para etiquetas
Permite definir uma lista de distâncias de parada de tabulação personalizadas em etiquetas, em vez de apenas uma única distância. Isso permite que diferentes limites sejam usados entre quebras.

![](images/entries/fb24a7593018d5732f9e3b64a68912e38d431dd3.png)

Este recurso foi financiado pela Cidade de Freiburg im Breisgau

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Feição: Suporte à propriedade de fundo CSS em etiquetas/renderizador de texto
O QGIS agora suporta as propriedades CSS background-color e background-image quando usado com etiquetas HTML.
- Fundos são suportados para itens de bloco (p.ex. `<div>`) ou itens em linha (p.ex. `<span>`)
- Para imagens, o CSS deve ser formatado como background-image: url(xx). Ele suporta caminhos de arquivos locais, links http ou conteúdo embutido base64
- Fundos não são suportados para texto curvo
- Fundos HTML são sempre renderizados acima de qualquer forma de fundo para a etiqueta e abaixo de sombras/buffers

Este recurso foi financiado pela Cidade de Freiburg im Breisgau

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Suporte a margens CSS para elementos de bloco em etiquetas HTML
O QGIS adicionou suporte para propriedades de margem CSS em elementos de bloco no renderizador de texto. Especificamente:
- Isso está disponível apenas para elementos do tipo bloco, p.ex. DIV, P, H1-H6.
- As margens NÃO estão disponíveis para spans ou outro conteúdo que não seja de bloco (devido a limitações do Qt)
- As margens podem ser especificadas apenas em unidades pt
- As margens podem ser especificadas através de "margin-left: 5pt; margin-right: 10pt" etc., ou "margin: 5pt 0pt 10pt 0pt"
- Margens negativas são suportadas APENAS para a margem inferior (devido a limitações do Qt)

Este recurso foi financiado pela Cidade de Freiburg im Breisgau

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Suporte a line-height CSS em etiquetas HTML
O QGIS adicionou suporte para a propriedade CSS line-height em etiquetas formatadas em HTML.

Suporta line-height em pontos ou porcentagem, p.ex. "line-height: 40pt" ou "line-height: 40%"

Este recurso foi financiado pela Cidade de Freiburg im Breisgau

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Malha
### Recurso: Configurações de extensão de renderização de malha
A configuração do renderizador para malha agora inclui uma opção para definir os limites Mín/Máx do renderizador de gradiente de cores com base na extensão atual da tela. Isso pode ser vinculado a uma instância de tela específica ou alterado com base na tela ativa usando os mesmos comportamentos de renderização das camadas raster.

![](images/entries/36f92b26c173dbaddf798eb572e795a1759b2b5e)

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Refinamento de Delaunay para edição de malha
A edição de malha agora inclui uma nova opção de refinamento de Delaunay. Ao adicionar um vértice a uma face de malha, este recurso permite o refinamento automático de faces triangulares vizinhas. O algoritmo verifica se as arestas dessas faces adjacentes atendem à condição de Delaunay e, caso contrário, inverte automaticamente as arestas para melhorar a qualidade da malha.

![](images/entries/80bfb4d962708d894f5ae8735a8cf19d5de14dad.gif)

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Controles de grupo de conjuntos de dados para camadas de malha
As camadas de malha agora oferecem gerenciamento mais flexível de grupos de conjuntos de dados. Os usuários podem adicionar grupos de conjuntos de dados com o mesmo nome (embora não da mesma URI) a uma camada de malha. Para evitar confusão, esses nomes duplicados receberão automaticamente um número no final (p.ex., "Nome Original\_1").

Além disso, os usuários agora podem remover grupos de conjuntos de dados de uma camada de malha; no entanto, apenas os grupos de conjuntos de dados adicionados (aqueles não associados ao arquivo de origem da malha original) podem ser removidos, evitando a exclusão acidental de dados principais.

![](images/entries/dc92e7714bf34361837b67c23cd3faf1ea5bb797)

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Ações de seleção de malha
Duas novas ações foram adicionadas para selecionar vértices em camadas de malha, a saber:
- selecionar vértices isolados que não fazem parte de nenhuma face
- selecionar todos os vértices da camada de malha

Isso oferece aos usuários mais controle sobre os critérios de seleção de vértices específicos.

![](images/entries/537402aa2d62c6db821d0f6eea457785adfbfc86)

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Modos de atribuição de elevação para vértices de malha adicionados
A ferramenta "Digitalizar Elemento de Malha" possui um menu adicional que permite aos usuários selecionar qual método utilizar para a atribuição de valores Z em vértices recém-criados. As novas opções incluem:
- Preferir Malha, depois Elemento Z (interpola o valor z da malha se um vértice estiver dentro da face da malha, caso contrário, usa o valor do elemento Z)
- Preferir Malha, depois Terreno (interpola o valor z da malha se um vértice estiver dentro da face da malha, caso contrário, usa o valor do terreno)
- Terreno do Projeto (sempre usa o valor Z do terreno do projeto)
- Elemento Z (sempre obtém valores Z do elemento)

O painel "Transformar Vértices de Malha" também possui um novo botão adicionado que permite aos usuários definir o valor Z dos vértices selecionados a partir de valores inferidos com base nas configurações de terreno do projeto.

![](images/entries/134e4b88cb478ff8c1d72fc1eb35cf873e416ab4.png)

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
## Feições 3D
### Recurso: Elemento de depuração para visualizações 3D
Um novo painel lateral de depuração para Visualizações de Mapa 3D move todas as configurações de depuração relevantes para um único local.

![](images/entries/b676f80f03eeac81a44dd5d95c21a1dd1d968d42)

Este recurso foi desenvolvido por [Matej Bagar](https://github.com/Withalion)
## Nuvens de pontos
### Recurso: Visões gerais de nuvem de pontos virtuais em 2D
O comportamento padrão da renderização de VPC foi alterado para que uma visão geral seja renderizada quando presente e, alternativamente, as extensões sejam renderizadas ao reduzir o zoom. A configuração da camada por meio do painel de estilização fornece controle avançado sobre o comportamento preferido do usuário, permitindo alternar perfeitamente entre renderizar apenas as extensões, apenas a visão geral ou uma combinação de ambos.

![](images/entries/76df45b4beff919f1428f39e13370c5bd48facb1.png)

Este recurso foi financiado pela Klimadatastyrelsen

Este recurso foi desenvolvido por [Matej Bagar](https://github.com/Withalion)
## Layouts de Impressão
### Recurso: O clique duplo em uma alça de mouse para uma etiqueta de layout redimensiona para ajustar o texto
O clique duplo em uma alça redimensionará automaticamente a etiqueta para caber exatamente dentro do texto contido (aumentando ou diminuindo conforme necessário). O lado oposto da etiqueta permanecerá fixo no lugar para que, por exemplo, o clique duplo na alça inferior direita faça com que o canto inferior direito da etiqueta se mova.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Ação no duplo-clique em item de layout
A API do QGIS foi estendida para adicionar um evento a elementos do Layout de Impressão que recebem duplo-clique, permitindo que funcionalidades mais avançadas sejam introduzidas no futuro (p.ex. duplo-clique para editar um item).

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Criação de item de nó melhorada no layout
Ao digitalizar formas com ferramentas de layout, o comportamento foi modificado para se alinhado melhor com a experiência do usuário existente em ferramentas de digitalização, o que permite aos usuários a capacidade de remover vértices capturados incorretamente em suas formas.

![](images/entries/65a754c47bc5d678e9716fc168d3802a96b04a2e.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Aplicar tamanho de página de layout a todas as páginas
Um novo botão "Aplicar a todas as páginas" foi adicionado ao painel Propriedades da Página para layouts de várias páginas, para que os usuários possam fazer alterações em propriedades de layout complexas com mais eficiência.

![](images/entries/17edee9a6187866ed824fe92134f088e32327056)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Novo parâmetro de qualidade para exportações de JPG em layout
Um novo parâmetro de qualidade foi adicionado às opções de exportação de imagem JPEG/JPG dentro de layouts de impressão para fornecer aos usuários mais controle sobre suas opções de exportação.

![](images/entries/ddc1fa979771c938ec22dabcadefda2cd79aa96b)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Digitalização
### Recurso: Destacar plano de intersecção de Aparar/Estender
O estilo e o comportamento da funcionalidade Aparar/Estender foram modificados para se alinhar mais de perto com a experiência do usuário das ferramentas de Digitalização Avançada, de modo que os limites de geometria sejam representados visualmente de forma mais clara para os usuários.

![](images/entries/afff864bb555fcfba93b700cf4f63c7e2eb65390)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Gestão de dados
### Recurso: Habilitar o ajuste (snapping) no Georreferenciador
O painel de digitalização avançada e as opções de ajuste foram adicionados à interface do georreferenciador para oferecer aos usuários mais controle sobre os pontos de referência ao alinhar conjuntos de dados.

![](images/entries/5d2403406b6bf2644f6ba0d60a77364dc80b4c7b.png)

Este recurso foi desenvolvido por [Denis Rouzaud](https://github.com/3nids)
### Recurso: Aprimoramentos do STAC no Gerenciador de Fonte de Dados
Com base nos recursos do cliente STAC introduzidos no QGIS 3.40 como parte do [QEP\#300](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/300), o cliente STAC do QGIS agora oferece suporte a funcionalidades adicionais, incluindo:
- Funcionalidade de pesquisa no Catálogo STAC dentro do Gerenciador de Fonte de Dados
- Filtragem avançada para os resultados retornados
- Exibir ou ocultar as pegadas (footprints) dos itens dos resultados da pesquisa na tela do mapa
- Destacar a pegada do item selecionado

![](images/entries/86d59b6e6bbcafcd505cc6301d26f55b295566db)

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
## Formulários e Widgets
### Recurso: Opções de ordenação adicionais no elemento de relação de valor
O elemento de relação de valor agora inclui algumas novas opções de ordenação, incluindo:
- ordem reversa
- ordenar por um campo específico

![](images/entries/ea40b733da3f998b83590ce985986cf8438fe2d7)

Este recurso foi financiado por Consorzio della Bonifica Renana

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Copiar e colar a configuração do elemento ao criar formulários
Um menu de contexto foi adicionado ao painel `Elementos Disponíveis` no diálogo de propriedades da camada vetorial, permitindo que os usuários copiem e colem configurações de elementos entre campos da mesma camada, entre campos de diferentes camadas no projeto QGIS ou entre campos de camadas em diferentes instâncias do QGIS.

![Menu de contexto de copiar e colar](images/entries/copy_paste_widget_configuration)

Este recurso foi financiado por Ville de Pully (Suíça)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
## Processamento
### Recurso: Ferramentas de metadados de processamento
Novos algoritmos nativos foram adicionados à caixa de ferramentas de processamento para um melhor tratamento de metadados de camada.
- Copiar metadados da camada para copiar metadados de uma camada de entrada para uma camada de destino
- Aplicar metadados da camada para definir metadados da camada a partir de um arquivo QMD
- Exportar metadados da camada para exportar metadados da camada em um arquivo QMD
- Adicionar metadados de histórico para adicionar uma nova entrada de histórico às entradas existentes definidas para uma camada
- Atualizar metadados da camada para copiar campos de metadados não vazios da camada de entrada para uma camada de destino e manter os campos vazios da entrada inalterados no destino
- Definir campos de metadados para definir campos de metadados simples (identificador, identificador pai, título, tipo, codificação, idioma, SRC, resumo, taxas)

![](images/entries/a61da0150028588dafa6e2fb98c0f71d628bdd29.png)

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Conteúdo flutuante baseado em expressão em gráficos de dispersão
Novas opções para o algoritmo de processamento de gráfico de dispersão da camada vetorial permitem que os usuários adicionem opcionalmente texto exibido ao passar o mouse usando expressões do QGIS.

![](images/entries/43b93ee8f5a7632654207f5d31345ea9a66ec538)

Este recurso foi desenvolvido por [Florian Neukirchen](https://github.com/florianneukirchen)
### Recurso: Adicionar opção para incluir os atributos 'layer' e 'path' na ferramenta Mesclar Camadas Vetoriais
Uma nova opção de caixa de seleção foi adicionada à ferramenta de processamento Mesclar Camadas Vetoriais. Esta opção permite que os usuários escolham se devem incluir os atributos layer e path das camadas vetoriais de entrada individuais na camada mesclada resultante. Por padrão, esta opção é ativada para manter a compatibilidade com versões anteriores.

Este recurso foi desenvolvido por [Nass](https://github.com/lanckmann)
### Recurso: Mover o Verificador de Geometria para as ferramentas de processamento
Em alinhamento com os objetivos do [QEP\#236](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/236), que busca alinhar e unificar todos os métodos de verificação/validação de geometria e topologia, o Verificador de Geometria foi integrado à Caixa de Ferramentas de Processamento do QGIS.

Estes algoritmos foram adicionados às categorias "Verificar Geometria" e "Corrigir Geometria" correspondentemente, e cada algoritmo mantém uma experiência consistente, possuindo uma única camada de entrada e duas camadas de saída.

Para algoritmos de processamento de verificação, as saídas são:
- uma camada do mesmo tipo que a camada de entrada apenas com geometrias com erros
- uma camada de pontos com as localizações dos erros e informações (id da feição, parte e número do vértice, etc.)

Para algoritmos de processamento de correção, as saídas são:
- uma camada corrigida do mesmo tipo que a camada de entrada com feições corrigidas de acordo com o método escolhido
- uma camada de pontos com as localizações dos erros e um relatório sobre a correção (corrigido ou não, e uma mensagem sobre a feição processada)

![](images/entries/f1b235d2feb5b4fe396603fc0f0bbc039f9321fd.png)

Este recurso foi financiado pelo QGIS (Grant OpenSource 2023) e pela Oslandia

Este recurso foi desenvolvido por [Jacky Volpes](https://github.com/Djedouas)
### Recurso: Adicionar título, títulos de eixos e eixos logarítmicos aos gráficos
Os algoritmos de plotagem na seção "Gráficos" das Ferramentas de Processamento foram estendidos com novas funcionalidades.

Os algoritmos de Gráfico de Dispersão, Gráfico de Barras e Gráfico de Caixa agora permitem a especificação de títulos de gráficos, bem como títulos de eixos como parâmetros opcionais. Se os títulos dos eixos estiverem vazios, o nome do campo será usado como o título do eixo por padrão.

Se um único espaço for inserido, o título do eixo não será mostrado (restaurando o comportamento atual).

Os gráficos de dispersão agora também oferecem suporte ao uso de escalas logarítmicas em qualquer um dos eixos.

![](images/entries/5c84aa9c7e5fc0f4dcf6ba72b6f721a10380777a)

Este recurso foi desenvolvido por [Florian Neukirchen](https://github.com/florianneukirchen)
### Recurso: Algoritmo raster de mínimo/máximo zonal
Um novo algoritmo foi adicionado para extrair feições de ponto correspondentes aos valores de pixel mínimo e máximo contidos nas zonas de polígono.

A saída conterá uma feição de ponto para o valor raster mínimo e uma para o máximo para cada feição zonal individual de uma camada de polígono.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Algoritmo para extrair pixels mínimos/máximos do raster
Um novo algoritmo foi adicionado para extrair valores de extremos (mínimo e máximo) de uma dada banda da camada raster de entrada.

A saída é uma camada vetorial contendo feições de ponto para os extremos selecionados, no centro do pixel associado.

Se vários pixels no raster compartilharem o valor mínimo ou máximo, apenas um desses pixels será incluído na saída.

O algoritmo usa um iterador raster para permanecer eficiente em rasters enormes e não requer a leitura de todo o raster para a memória

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Novo algoritmo para gerar imagens de perfil de elevação
Um novo algoritmo de Processamento foi criado que permite aos usuários gerar imagens de perfil de elevação. Isso pode ser usado efetivamente em modelos e permitirá que os usuários exportem eficientemente perfis de elevação para várias curvas.

![](images/entries/e1ed046394798d715f1f08a00bc0233668b860b9)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Nova malha: Algoritmo de Superfície para Polígono
Um novo algoritmo de Processamento foi adicionado para conjuntos de dados de Malha que exporta uma superfície da malha para uma saída MultiPolygon.

![](images/entries/9c057e645861d7ac5f6e83128845095e60c9cf35)

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
## Gráficos de Perfil
### Recurso: Introduzir tolerância personalizada para camadas vetoriais
Os usuários podem definir uma tolerância personalizada adicionando uma propriedade de `tolerância personalizada` às propriedades de elevação da camada. Quando definida, ela substituirá o parâmetro de tolerância global definido no elemento de perfil de elevação.

![](images/entries/235450d3d9a4e73de42c567c3fc7120b31b5185f)

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)
## Provedores de dados
### Recurso: Executar SQL a partir do menu de contexto da camada
Os usuários agora podem executar SQL diretamente em camadas suportadas a partir da Tabela de Conteúdos dos projetos.

![](images/entries/17dd1deefc986be713c4c6b007ed345dbde449d2)

Este recurso foi desenvolvido por [Jürgen Fischer](https://github.com/jef-n)
### Recurso: Provedor raster Postgres - salvar estilo raster no banco de dados
Este PR permite salvar estilos raster no banco de dados PostGIS.

Este recurso foi financiado por Ocean Winds.

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Provedor de dados PostgreSQL/PostGIS - ocultar visões gerais raster
Adiciona opção à Conexão PostGIS para não listar tabelas de visão geral raster a partir do navegador. A lista de tabelas de visão geral raster é obtida a partir da visualização PostGIS raster_overviews.

![](images/entries/401532722-4fab3810-07d9-453e-beb0-9efe1e397bfd)

Este recurso foi financiado por Ocean Winds.

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
## Complementos
### Comentário de tabela multilinha no DB Manager
Torna os comentários de tabela no DB Manager multilinha (transformando o QLineEdit original em QTextEdit). Também corrige um erro menor, onde o comentário não era atualizado adequadamente na segunda abertura da janela "Propriedades da Tabela".

![](images/entries/395182951-bffa7117-bc19-41a6-952a-adc0ed6187ae)

![](images/entries/395182959-9b082901-56a7-4465-ba46-d1c6c10b896a)

Este recurso foi financiado por Ocean Winds.

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
## Programabilidade
### Recurso: Expor a classe QgsGeos ao PyQGIS
A funcionalidade específica do GEOS que não é exposta por meio da classe base QgsGeometryEngine agora é acessível diretamente por meio da nova classe QgsGeos.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Tornar os valores Z e M acessíveis via QgsGeometry.as\_numpy()
Nas versões anteriores do QGIS, o método `QgsGeometry.as_numpy()` retornava coordenadas apenas com valores XY.

Nesta versão, `as_numpy` foi modificado para que as coordenadas para geometrias com valores z e/ou m sejam retornadas como xyz, xym ou xyzm, conforme apropriado.

Esta funcionalidade foi desenvolvida por [Till Frankenbach](https://github.com/merydian)
### Recurso: Ajuda interativa no console Python
Ao pressionar F1 dentro do console Python, o QGIS abrirá automaticamente a página da API correspondente a:
- texto selecionado, se houver, OU
- palavra na posição do mouse (se ativada nas configurações, veja abaixo) OU
- palavra na posição do cursor de texto

A documentação será aberta dentro da nova seção de documentação que foi adicionada ao painel de ferramentas de Depuração e Desenvolvimento para que os desenvolvedores possam ter fácil acesso à documentação da API para os objetos de código atuais diretamente dentro da aplicação.

Configurações adicionais do QGIS também foram adicionadas para que os desenvolvedores possam modificar mais facilmente esse comportamento para se adequar ao seu fluxo de trabalho.

![](images/entries/e5590d57719aa11a7cdefd0014fa56ea830c535c.png)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Correções Importantes
### Recurso: Correções de bugs por Even Rouault (Spatialys)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Permitir campos adicionais nas credenciais de Conexão de Armazenamento em Nuvem (ou talvez credenciais gdal de forma mais ampla) | [#60174](https://github.com/qgis/QGIS/issues/60174) | [GDAL PR 11699](https://github.com/OSGeo/gdal/pull/11699) | N/A |
| Adicionar método geometryColumnName() para provedores WFS e OAPIF | [#60055](https://github.com/qgis/QGIS/issues/60055) | [PR #60191](https://github.com/qgis/QGIS/pull/60191) | N/A |
| OAPIF: A expressão de filtro de camada CQL não é usada na solicitação | [#60092](https://github.com/qgis/QGIS/issues/60092) | Não é um bug |  |
| Adicionar suporte para exportar para/converter para arquivos .gpkg.zip | [#59959](https://github.com/qgis/QGIS/issues/59959) | [PR #60202](https://github.com/qgis/QGIS/pull/60202) | N/A |
| WMS-T com valor de tempo AAAA | [#60264](https://github.com/qgis/QGIS/issues/60264) | [PR #60290](https://github.com/qgis/QGIS/pull/60290) | [PR #60307](https://github.com/qgis/QGIS/pull/60307) |
| O algoritmo Recortar Raster por Camada de Máscara do GDAL falha quando fornecida uma camada GeoPackage com diacríticos (acentos) no nome | [#59573](https://github.com/qgis/QGIS/issues/59573) | Investigação superficial |  |
| o xml de conexões web é inválido devido à ausência do prefixo de namespace | [#60242](https://github.com/qgis/QGIS/issues/60242) | [PR #60293](https://github.com/qgis/QGIS/pull/60293) | [PR #60353](https://github.com/qgis/QGIS/pull/60353) |
| Fonte de dados não suportada ao adicionar camadas raster GDAL AWS S3 com opções de credenciais | [#60288](https://github.com/qgis/QGIS/issues/60288) | [GDAL Commit 4d2e65347ee0207328b14753ee2ea5628ced7d17](https://github.com/OSGeo/gdal/commit/4d2e65347ee0207328b14753ee2ea5628ced7d17) | N/A |
| Criar camada shapefile: permitir criar campos Bool | [#60324](https://github.com/qgis/QGIS/issues/60324) | [PR #60327](https://github.com/qgis/QGIS/pull/60327) | [PR #60332](https://github.com/qgis/QGIS/pull/60332) |
| [limpeza] Limitar o número de strings codificadas rigidamente para o tipo de camada aproveitando QgsMapLayerFactory::typeToString() | Nenhum | [PR #60360](https://github.com/qgis/QGIS/pull/60360) | N/A |
| Adicionar camada raster: não incluir credenciais no nome da camada | [#60292](https://github.com/qgis/QGIS/issues/60292) | [PR #60380](https://github.com/qgis/QGIS/pull/60380) | [PR #60387](https://github.com/qgis/QGIS/pull/60387) |
| QgsMapLayer::publicSource(): mascarar/remover credenciais GDAL | [#60292](https://github.com/qgis/QGIS/issues/60292) | [PR #60384](https://github.com/qgis/QGIS/pull/60384) | [PR #60400](https://github.com/qgis/QGIS/pull/60400) |
| QgsLayoutExporter: evitar a impressão da mensagem de erro GDAL "ERROR 6: The PNG driver does not support update access to existing datasets." | [PR #60208](https://github.com/qgis/QGIS/pull/60208) | [GDAL PR 11708](https://github.com/OSGeo/gdal/pull/11708) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Recurso: Correções de erros por Alessandro Pasotti (QCooperative)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Um ponto e vírgula após uma consulta SQL personalizada faz com que o QGIS gere uma camada quebrada | [#56993](https://github.com/qgis/QGIS/issues/56993) | [PR #60209](https://github.com/qgis/QGIS/pull/60209) | [PR #60230](https://github.com/qgis/QGIS/pull/60230) |
| O QGIS Server não respeita a transformação de datum | [#60216](https://github.com/qgis/QGIS/issues/60216) | [PR #60239](https://github.com/qgis/QGIS/pull/60239) | [PR #60302](https://github.com/qgis/QGIS/pull/60302) |
| [OGR] Corrigir edição transacional para GPKG/SQLite | [PR #60198](https://github.com/qgis/QGIS/pull/60198) | [PR #60198](https://github.com/qgis/QGIS/pull/60198) | Não |
| QGIS Server: a tolerância padrão de GetFeatureInfo pode ser muito pequena para feições de linha e ponto | [#59818](https://github.com/qgis/QGIS/issues/59818) | [PR #60243](https://github.com/qgis/QGIS/pull/60243) | [PR #60259](https://github.com/qgis/QGIS/pull/60259) |
| Operação de atualização ausente para camadas WFS sem geometria | [#60185](https://github.com/qgis/QGIS/issues/60185) | [PR #60266](https://github.com/qgis/QGIS/pull/60266) | [PR #60271](https://github.com/qgis/QGIS/pull/60271) |
| QGIS Server OGC: Ignorando "Usar configurações de formulário de atributo na resposta GetFeatureInfo" na saída GML | [#59355](https://github.com/qgis/QGIS/issues/59355) | [PR #60281](https://github.com/qgis/QGIS/pull/60281) | Não |
| O primeiro campo na tabela de atributos é limpo na seleção quando o tipo de elemento Data/Hora está definido | [#60223](https://github.com/qgis/QGIS/issues/60223) | Não é possível reproduzir | Não |
| O Gerenciador de Fonte de Dados se conecta a todas as conexões PostgreSQL na inicialização | [#60018](https://github.com/qgis/QGIS/issues/60018) | [PR #60319](https://github.com/qgis/QGIS/pull/60319) | [PR #60326](https://github.com/qgis/QGIS/pull/60326) |
| Camada virtual com JOIN em camadas PostGIS não funciona mais | [#60104](https://github.com/qgis/QGIS/issues/60104) | Não é possível reproduzir | Não |
| A ativação da aceleração OpenCL gera comportamento errático em operações raster | [#60077](https://github.com/qgis/QGIS/issues/60077) | [PR #60339](https://github.com/qgis/QGIS/pull/60339) | [PR #60347](https://github.com/qgis/QGIS/pull/60347) |
| QGIS Server OGC: O nome de exibição não é fornecido na resposta json/gml de GetFeatureInfo | [#59353](https://github.com/qgis/QGIS/issues/59353) | [PR #60343](https://github.com/qgis/QGIS/pull/60343) | Não |
| Geometria Multipolígono de origem é lida como geometria Polígono no formato TAB do MapInfo | [#60396](https://github.com/qgis/QGIS/issues/60396) | [PR #60410](https://github.com/qgis/QGIS/pull/60410) | Não |
| O verificador de geometria aceita polígono inválido | [#60464](https://github.com/qgis/QGIS/issues/60464) | Não é possível reproduzir | Não |
| Etiquetas com valores decimais não usam a localização quando o decimal é usado em uma expressão de texto | [#60440](https://github.com/qgis/QGIS/issues/60440) | Não tenho certeza se isso é um erro, aberto para discussão [PR #60479](https://github.com/qgis/QGIS/pull/60479) | Não |
| Novas conexões com serviços OGC travam em perfis com conexões PostGIS | [#60335](https://github.com/qgis/QGIS/issues/60335) | [PR #60495](https://github.com/qgis/QGIS/pull/60495) | A Fazer |
| [Regressão] As solicitações da API OGC-Features não enviam o cabeçalho Authorization no v3.40.3 | [#60473](https://github.com/qgis/QGIS/issues/60473) | [PR #60511](https://github.com/qgis/QGIS/pull/60511) | A Fazer |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Recurso: Correções de bugs por Julien Cabieces (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Qt6: o script de migração força módulos Qt que não são cobertos por qgis.PyQt | [#59351](https://github.com/qgis/QGIS/issues/59351) | [PR #60280](https://github.com/qgis/QGIS/pull/60280) | [PR #60298](https://github.com/qgis/QGIS/pull/60298) |
| Incapaz de realizar zip ou exportar para PDF/imagem | [#59911](https://github.com/qgis/QGIS/issues/59911) | Não é um bug | N/A |
| QgisVectorLayerEditUtils addTopologicalPoints causa sobreposições | [#58350](https://github.com/qgis/QGIS/issues/58350) | Não é um bug | N/A |
| O QGIS nunca deve consultar conexões PostGIS/WMS/WFS/etc., a menos que seja especificamente solicitado | [#58303](https://github.com/qgis/QGIS/issues/58303) | Não é possível reproduzir | N/A |
| A criação de máscaras de etiquetas não funciona com rotulagem baseada em regras | [#46402](https://github.com/qgis/QGIS/issues/46402) | [PR #60325](https://github.com/qgis/QGIS/pull/60325) | [PR #60458](https://github.com/qgis/QGIS/pull/60458) |
| [Clang] Remover alguns avisos de descontinuação | Não relatados | [PR #60428](https://github.com/qgis/QGIS/pull/60428) | N/A |
| Máscara de etiqueta em Geopackage | [#59245](https://github.com/qgis/QGIS/issues/59245) | Não é possível reproduzir | N/A |
| O complemento QMS trava no master | [#60286](https://github.com/qgis/QGIS/issues/60286) | [PR #60363](https://github.com/qgis/QGIS/pull/60363) | N/A |
| A anotação descontinuada do Sip faz o QGIS travar | Problema SIP não relatado | [SIP PR #67](https://github.com/Python-SIP/sip/pull/67) | N/A |
| A criação de máscaras de etiquetas não funciona com rotulagem baseada em regras | [#46402](https://github.com/qgis/QGIS/issues/46402) | [PR #60490](https://github.com/qgis/QGIS/pull/60490) | [PR #60509](https://github.com/qgis/QGIS/pull/60509) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Funcionalidade: Correções de bugs por Jacky Volpes (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Classificação de simbologia baseada em regras com todos os campos na legenda quando apenas mapas vinculados estão marcados | [#60383](https://github.com/qgis/QGIS/issues/60383) | [PR #60536](https://github.com/qgis/QGIS/pull/60536) |  |
| Corrigir resultados ruins de sobreposições com objetos QgsRange e derivados (intervalo int, intervalo de data...) | não relatado | [PR #60139](https://github.com/qgis/QGIS/pull/60139) | [PR #60532](https://github.com/qgis/QGIS/pull/60532) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Jacky Volpes (Oslandia)](https://oslandia.com/en/)
### Funcionalidade: Correções de bugs por Nyall Dawson (North Road)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Corrigir vazamentos no código de carregamento de definição de camada | não relatado | [PR #60650](https://github.com/qgis/QGIS/pull/60650) | pendente |
| Corrigir substituições definidas por dados ignoradas no formato de texto da legenda | [#60628](https://github.com/qgis/QGIS/issues/60628) | [PR #60632](https://github.com/qgis/QGIS/pull/60632) | pendente |
| Corrigir constante de normalização no kernel quártico | [#60616](https://github.com/qgis/QGIS/issues/60616) | [PR #60631](https://github.com/qgis/QGIS/pull/60631) | [PR #60633](https://github.com/qgis/QGIS/pull/60633) |
| Corrigir compilação incorreta de "field IN (...) or field NOT IN (...)" | não relatado | [PR #60630](https://github.com/qgis/QGIS/pull/60630) | N/A |
| Várias correções de vazamento de memória | não relatado | [PR #60629](https://github.com/qgis/QGIS/pull/60629) | [PR #60651](https://github.com/qgis/QGIS/pull/60651) |
| [stac] Alterar mais API para usar unique_ptr | não relatado | [PR #60627](https://github.com/qgis/QGIS/pull/60627) | N/A |
| Corrigir desempenho lento do marcador de imagem raster | [#51273](https://github.com/qgis/QGIS/issues/51273) | [PR #60604](https://github.com/qgis/QGIS/pull/60604) | muito arriscado |
| Corrigir travamento quando um projeto com um grande número de camadas possui junções com as mesmas camadas | [#55026](https://github.com/qgis/QGIS/issues/55026) | [PR #60577](https://github.com/qgis/QGIS/pull/60577) | pendente |
| Corrigir alguma lentidão do aplicativo quando muitas consultas estão visíveis no painel de log de rede/banco de dados | não relatado | [PR #60576](https://github.com/qgis/QGIS/pull/60576) | [PR #60583](https://github.com/qgis/QGIS/pull/60583) |
| Corrigir ordem de renderização de camadas de símbolos para subsímbolos de marcador preenchido/linha preenchida/seta | não relatado | [PR #60575](https://github.com/qgis/QGIS/pull/60575) | [PR #60613](https://github.com/qgis/QGIS/pull/60613) |
| O formato de marcador de estrela de diamante não está fechado | não relatado | [PR #60574](https://github.com/qgis/QGIS/pull/60574) | [PR #60579](https://github.com/qgis/QGIS/pull/60579) |
| Corrigir artefatos ao renderizar símbolo de linha preenchida | [#59689](https://github.com/qgis/QGIS/issues/59689) | [PR #60554](https://github.com/qgis/QGIS/pull/60554) | [PR #60578](https://github.com/qgis/QGIS/pull/60578) |
| Corrigir o wrapper do elemento de pesquisa de caixa de seleção para tipos de campo booleanos | [#60152](https://github.com/qgis/QGIS/issues/60152) | [PR #60552](https://github.com/qgis/QGIS/pull/60552) | [PR #60558](https://github.com/qgis/QGIS/pull/60558) |
| [processing] Usar o valor do painel do editor de matriz se estiver aberto | [#60442](https://github.com/qgis/QGIS/issues/60442) | [PR #60551](https://github.com/qgis/QGIS/pull/60551) | [PR #60556](https://github.com/qgis/QGIS/pull/60556) |
| [processing] Corrigir exceção quando o algoritmo não tiver camadas de saída | não relatado | [PR #60550](https://github.com/qgis/QGIS/pull/60550) | [PR #60560](https://github.com/qgis/QGIS/pull/60560) |
| Corrigir exibição de coordenadas na barra de status quando o projeto não tem SRC | [#56954](https://github.com/qgis/QGIS/issues/56954) | [PR #60549](https://github.com/qgis/QGIS/pull/60549) | [PR #60561](https://github.com/qgis/QGIS/pull/60561) |
| Correções para camadas com um SRC composto | [#55173](https://github.com/qgis/QGIS/issues/55173) | [PR #60548](https://github.com/qgis/QGIS/pull/60548) | [PR #60557](https://github.com/qgis/QGIS/pull/60557) |
| [oracle] Corrigir adição de feições com atributos nulos | não relatado | [PR #60540](https://github.com/qgis/QGIS/pull/60540) | [PR #60566](https://github.com/qgis/QGIS/pull/60566) |
| [ams] Corrigir interrupção quando os IDs de camada não forem sequenciais | [#60483](https://github.com/qgis/QGIS/issues/60483) | [PR #60520](https://github.com/qgis/QGIS/pull/60520) | [PR #60538](https://github.com/qgis/QGIS/pull/60538) |
| Corrigir colagem de alterações não salvas como camadas de rascunho temporárias | [#38913](https://github.com/qgis/QGIS/issues/38913) | [PR #60474](https://github.com/qgis/QGIS/pull/60474) | muito arriscado |
| Erros de análise de expressão mais descritivos quando uma função não for encontrada | não relatado | [PR #60472](https://github.com/qgis/QGIS/pull/60472) | [PR #60475](https://github.com/qgis/QGIS/pull/60475) |
| Corrigir efeitos de pintura que às vezes resultam em renderização serrilhada | não relatado | [PR #60453](https://github.com/qgis/QGIS/pull/60453) | [PR #60468](https://github.com/qgis/QGIS/pull/60468) |
| Mais correções para o uso de dados em linha para conteúdo SVG | [#60427](https://github.com/qgis/QGIS/issues/60427) | [PR #60448](https://github.com/qgis/QGIS/pull/60448) | [PR #60452](https://github.com/qgis/QGIS/pull/60452) |
| Corrigir potenciais interrupções quando o grupo de destino de inserção da árvore de camadas for excluído | não relatado | [PR #60446](https://github.com/qgis/QGIS/pull/60446) | [PR #60449](https://github.com/qgis/QGIS/pull/60449) |
| Ao alterar a anotação de texto retangular para o modo de tamanho fixo, usar o tamanho atual | [#59189](https://github.com/qgis/QGIS/issues/59189) | [PR #60424](https://github.com/qgis/QGIS/pull/60424) | [PR #60451](https://github.com/qgis/QGIS/pull/60451) |
| Corrigir interrupção no renderizador de texto ao quebrar linha com uma palavra + retângulo pequeno | [#60256](https://github.com/qgis/QGIS/issues/60256) | [PR #60423](https://github.com/qgis/QGIS/pull/60423) | [PR #60450](https://github.com/qgis/QGIS/pull/60450) |
| [sensorthings] Oferecer MultiDatastreams como alvos de expansão válidos | [#59531](https://github.com/qgis/QGIS/issues/59531) | [PR #60420](https://github.com/qgis/QGIS/pull/60420) | [PR #60426](https://github.com/qgis/QGIS/pull/60426) |
| [sensorthings] Corrigir provedor que não funciona com o método de configuração oauth2 | [#60407](https://github.com/qgis/QGIS/issues/60407) | [PR #60419](https://github.com/qgis/QGIS/pull/60419) | [PR #60425](https://github.com/qgis/QGIS/pull/60425) |
| [sensorthings] Permitir apenas a remoção de expansão do final da tabela | [#59532](https://github.com/qgis/QGIS/issues/59532) | [PR #60403](https://github.com/qgis/QGIS/pull/60403) | [PR #60405](https://github.com/qgis/QGIS/pull/60405) |
| [sensorthings] Remover opção para autenticação básica | [#59721](https://github.com/qgis/QGIS/issues/59721) | [PR #60376](https://github.com/qgis/QGIS/pull/60376) | [PR #60421](https://github.com/qgis/QGIS/pull/60421) |
| [sensorthings] Oferecer geometria para entidades Datastream | [#59525](https://github.com/qgis/QGIS/issues/59525) | [PR #60375](https://github.com/qgis/QGIS/pull/60375) | muito arriscado |
| [sensorthings] Ocultar campos proxy para campos de intervalo no construtor de filtros | [#59528](https://github.com/qgis/QGIS/issues/59528) | [PR #60374](https://github.com/qgis/QGIS/pull/60374) | [PR #60457](https://github.com/qgis/QGIS/pull/60457) |
| [sensorthings] Oferecer opções de tipos de geometria que não sejam polígonos para multidatastreams | [#59719](https://github.com/qgis/QGIS/issues/59719) | [PR #60373](https://github.com/qgis/QGIS/pull/60373) | muito arriscado |
| [sensorthings] Não permitir a expansão de volta para o tipo de entidade base | [#59722](https://github.com/qgis/QGIS/issues/59722) | [PR #60372](https://github.com/qgis/QGIS/pull/60372) | [PR #60398](https://github.com/qgis/QGIS/pull/60398) |
| Quando uma camada mudar de não espacial para espacial, atualizar as camadas da tela | [#59723](https://github.com/qgis/QGIS/issues/59723) | [PR #60371](https://github.com/qgis/QGIS/pull/60371) | muito arriscado |
| Garantir que as soluções de rotulação sejam determinísticas | não relatado | [PR #60369](https://github.com/qgis/QGIS/pull/60369) | [PR #60388](https://github.com/qgis/QGIS/pull/60388) |
| Remover uma configuração supérflua de escopo de camada para vetores | [#60112](https://github.com/qgis/QGIS/issues/60112) | [PR #60367](https://github.com/qgis/QGIS/pull/60367) | muito arriscado |
| Usar botão de fonte em elementos de anotação em vez do elemento de formato de texto completo | não relatado | [PR #60354](https://github.com/qgis/QGIS/pull/60354) | [PR #60368](https://github.com/qgis/QGIS/pull/60368) |
| Corrigir HTML de anotação incorreta exibido ao clicar entre anotações | não relatado | [PR #60333](https://github.com/qgis/QGIS/pull/60333) | [PR #60365](https://github.com/qgis/QGIS/pull/60365) |
| Delegar transformação de caixa delimitadora ao proj | [#59821](https://github.com/qgis/QGIS/issues/59821) | [PR #60331](https://github.com/qgis/QGIS/pull/60331) | [PR #60439](https://github.com/qgis/QGIS/pull/60439) |
| Corrigir lógica na tarefa de indexação pdal relacionada a atualizações de progresso | não relatado | [PR #60312](https://github.com/qgis/QGIS/pull/60312) | [PR #60315](https://github.com/qgis/QGIS/pull/60315) |
| Corrigir manipulação de múltiplas tabulações consecutivas com renderização de texto HTML | [#60098](https://github.com/qgis/QGIS/issues/60098) | [PR #60299](https://github.com/qgis/QGIS/pull/60299) | [PR #60422](https://github.com/qgis/QGIS/pull/60422) |
| Bloquear explicitamente initQgis e exitQgis de dentro da aplicação | [#60025](https://github.com/qgis/QGIS/issues/60025) | [PR #60297](https://github.com/qgis/QGIS/pull/60297) | muito arriscado |
| Corrigir potencial (improvável) interrupção no algoritmo de fronteira côncava | [#59778](https://github.com/qgis/QGIS/issues/59778) | [PR #60296](https://github.com/qgis/QGIS/pull/60296) |  |
| Capturar erros de transformação em QgsWFSProvider::getCapabilities | [#60622](https://github.com/qgis/QGIS/issues/60622) | [PR #60653](https://github.com/qgis/QGIS/pull/60653) | pendente |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Correções de bugs por Alexander Bruy (QCooperative)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Histograma zonal com resultados inutilizáveis se o raster de entrada tiver muitas casas decimais | [#30822](https://github.com/qgis/QGIS/issues/30822) | [PR#60212](https://github.com/qgis/QGIS/pull/60212) | [PR#60234](https://github.com/qgis/QGIS/pull/60234) |
| PyQGIS / Processamento: QgsProcessingParameterMapLayer não respeita QgsProcessing.TypeVector | [#56344](https://github.com/qgis/QGIS/issues/56344) | [PR#60213](https://github.com/qgis/QGIS/pull/60213) | [PR#60305](https://github.com/qgis/QGIS/pull/60305) |
| "Nome da camada" é na verdade o título da camada | [#28857](https://github.com/qgis/QGIS/issues/28857) | [PR#60215](https://github.com/qgis/QGIS/pull/60215) | não |
| Camadas WMS adicionadas com o painel de navegação ignoram as preferências de formato de imagem e usam PNG por padrão | [#57666](https://github.com/qgis/QGIS/issues/57666) | [PR#60221](https://github.com/qgis/QGIS/pull/60221) | [PR#60309](https://github.com/qgis/QGIS/pull/60309) |
| Parece haver um problema com a forma como o algoritmo para mesclar nuvens de pontos funciona no construtor de modelos | [#57550](https://github.com/qgis/QGIS/issues/57550) | [PR#60236](https://github.com/qgis/QGIS/pull/60236) | [PR#60304](https://github.com/qgis/QGIS/pull/60304) |
| TypeError: tipos de operando não suportados para +: 'Modifier' e 'Key' | [#60063](https://github.com/qgis/QGIS/issues/60063) | [PR#60289](https://github.com/qgis/QGIS/pull/60289) | [PR#60294](https://github.com/qgis/QGIS/pull/60294) |
| Os algoritmos "Interpolação TIN" e "Interpolação IDW" sempre geram um raster em grade ASCII (AAIGrid), independentemente da extensão do arquivo de saída | [#56653](https://github.com/qgis/QGIS/issues/56653) | [PR#60320](https://github.com/qgis/QGIS/pull/60320) | [PR#60351](https://github.com/qgis/QGIS/pull/60351) |
| Ao editar uma conexão de cena, uma nova conexão de cena é criada em vez disso | [#57570](https://github.com/qgis/QGIS/issues/57570) | [PR#60321](https://github.com/qgis/QGIS/pull/60321) | [PR#60329](https://github.com/qgis/QGIS/pull/60329) |
| Problemas de execução de SQL no SpatiaLite | [#53904](https://github.com/qgis/QGIS/issues/53904) | [PR#60337](https://github.com/qgis/QGIS/pull/60337) | [PR#60348](https://github.com/qgis/QGIS/pull/60348) |
| Subitem selecionado da junção não conta para edição | [#29709](https://github.com/qgis/QGIS/issues/29709) | [PR#60338](https://github.com/qgis/QGIS/pull/60338) | [PR#60356](https://github.com/qgis/QGIS/pull/60356) |
| A ferramenta de processamento Exportar informações da(s) camada(s) sugere camada de anotações sem suporte como entrada | [#49010](https://github.com/qgis/QGIS/issues/49010) | [PR#60341](https://github.com/qgis/QGIS/pull/60341) | [PR#60460](https://github.com/qgis/QGIS/pull/60460) |
| Adicionar opção de gravação BIGTIFF ao georreferenciador | [#47362](https://github.com/qgis/QGIS/issues/47362) | [PR#60344](https://github.com/qgis/QGIS/pull/60344) | não |
| As configurações de reamostragem raster não são aplicadas ao importar um estilo | [#56771](https://github.com/qgis/QGIS/issues/56771) | [PR#60358](https://github.com/qgis/QGIS/pull/60358) | [PR#60377](https://github.com/qgis/QGIS/pull/60377) |
| Voltar para a barra de escala estilo Caixa após ter mudado para Vazia não redefine o pincel de preenchimento | [#37413](https://github.com/qgis/QGIS/issues/37413) | [PR#60430](https://github.com/qgis/QGIS/pull/60430) | [PR#60471](https://github.com/qgis/QGIS/pull/60471) |
| Falha ao gravar no arquivo vetorial: O caminho para o arquivo vetorial correspondente não é exibido | [#49567](https://github.com/qgis/QGIS/issues/49567) | [PR#60433](https://github.com/qgis/QGIS/pull/60433) | [PR#60444](https://github.com/qgis/QGIS/pull/60444) |
| A requisição GetFeature do WFS não está usando o SRC do projeto, apesar de ser oferecida pelo WFS | [#44325](https://github.com/qgis/QGIS/issues/44325) | [PR#60476](https://github.com/qgis/QGIS/pull/60476) | [PR#60505](https://github.com/qgis/QGIS/pull/60505) |
| Corrigir importação ausente e chamada incorreta para getThemeIcon() | não relatado | [PR#60480](https://github.com/qgis/QGIS/pull/60480) | [PR#60484](https://github.com/qgis/QGIS/pull/60484) |
| A variável "CRS" não funciona no Processamento/calculadora de expressão ao definir um nome de saída no modo em lote | [#58313](https://github.com/qgis/QGIS/issues/58313) | [PR#60485](https://github.com/qgis/QGIS/pull/60485) | não |
| [WMS] Não é possível "Ignorar extensões de camada relatadas" | [#60496](https://github.com/qgis/QGIS/issues/60496) | [PR#60513](https://github.com/qgis/QGIS/pull/60513) | [PR#60529](https://github.com/qgis/QGIS/pull/60529) |
| Apelido não exportado com o algoritmo Exportar para planilha com o elemento Relação de Valor | [#59403](https://github.com/qgis/QGIS/issues/59403) | [PR#60542](https://github.com/qgis/QGIS/pull/60542) | [PR#60544](https://github.com/qgis/QGIS/pull/60544) |
| O tamanho da imagem do algoritmo Criar "Raster constante" é diferente em comparação com "Converter para raster" | [#43547](https://github.com/qgis/QGIS/issues/43547) | [PR#60587](https://github.com/qgis/QGIS/pull/60587) | [PR#60608](https://github.com/qgis/QGIS/pull/60608) |
| [navegador] "editar" várias conexões de uma vez? | [#31928](https://github.com/qgis/QGIS/issues/31928) | [PR#60639](https://github.com/qgis/QGIS/pull/60639) | [PR#60648](https://github.com/qgis/QGIS/pull/60648) |
| Remover TODAS as referências ao complemento | [#56808](https://github.com/qgis/QGIS/issues/56808) | Não é um bug |  |
| native:savefeatures incapaz de especificar camada de saída | [#56517](https://github.com/qgis/QGIS/issues/56517) | Não é possível reproduzir |  |
| A Calculadora Raster do Processamento não funciona no Modelador Gráfico do Processamento | [#37831](https://github.com/qgis/QGIS/issues/37831) | Não foi possível reproduzir, corrigido no algoritmo nativo |  |
| [processamento] A calculadora raster no modelo embutido não pode fazer referência à entrada do modelo embutido | [#42825](https://github.com/qgis/QGIS/issues/42825) | Não foi possível reproduzir, corrigido no algoritmo nativo |  |
| A calculadora raster no modelador gráfico inverte as definições da camada toda vez que o programa é aberto | [#33338](https://github.com/qgis/QGIS/issues/33338) | Não foi possível reproduzir, corrigido no algoritmo nativo |  |
| O modelador e a Calculadora Raster falham ao calcular | [#32753](https://github.com/qgis/QGIS/issues/32753) | Não foi possível reproduzir, corrigido no algoritmo nativo |  |
| Relevo sombreado não criado quando Salvar arquivo como é usado | [#57247](https://github.com/qgis/QGIS/issues/57247) | Não é um bug |  |
| Personalização: As ferramentas selecionadas com o seletor de elementos continuam selecionadas mesmo se o diálogo for cancelado | [#23199](https://github.com/qgis/QGIS/issues/23199) | [PR#60643](https://github.com/qgis/QGIS/pull/60643) | [PR#60678](https://github.com/qgis/QGIS/pull/60678) |
| Desativar ações padrão para tabelas não espaciais | [#57916](https://github.com/qgis/QGIS/issues/57916) | [PR#60657](https://github.com/qgis/QGIS/pull/60657) | [PR#60670](https://github.com/qgis/QGIS/pull/60670) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Recurso: Correções de bugs por Mathieu Pellerin (OPENGIS)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Regressão de pós-processamento de algoritmo falhando ao adicionar todas as saídas, exceto uma, ao projeto | Não relatados | [PR #60624](https://github.com/qgis/QGIS/pull/60624) | [PR #60626](https://github.com/qgis/QGIS/pull/60626) |
| O valor `$id` da expressão pode estourar devido à conversão incorreta de tipo inteiro | Não relatados | [PR #60521](https://github.com/qgis/QGIS/pull/60521) | - |
| O diálogo do seletor de símbolo não repassa seu contexto para seu elemento | [#58985](https://github.com/qgis/QGIS/issues/58985) | [PR #60482](https://github.com/qgis/QGIS/pull/60482) | [PR #60667](https://github.com/qgis/QGIS/pull/60667) |
| Variável `cluster_size` ausente no diálogo do construtor de expressão para símbolos de grupo | [#58985](https://github.com/qgis/QGIS/issues/58985) | [#58985](https://github.com/qgis/QGIS/issues/58985) | [Commit 068e27c](https://github.com/qgis/QGIS/commit/068e27c0d30babc6582e2db511cd848ec6f0095c) |
| Unidades de tamanho fixo de anotação não definidas corretamente na interface do usuário | [#59188](https://github.com/qgis/QGIS/issues/59188) | [PR #60392](https://github.com/qgis/QGIS/pull/60392) | [PR #60397](https://github.com/qgis/QGIS/pull/60397) |
| MBTiles não carregam zooms superiores a 14 | [#59309](https://github.com/qgis/QGIS/issues/59309) | [PR #60391](https://github.com/qgis/QGIS/pull/60391) | [PR #60395](https://github.com/qgis/QGIS/pull/60395) |
| O Georreferenciador acoplado não reabre se for fechado | [#60382](https://github.com/qgis/QGIS/issues/60382) | [PR #60390](https://github.com/qgis/QGIS/pull/60390) | [PR #60401](https://github.com/qgis/QGIS/pull/60401) |
| Incapaz de reordenar subdiagramas no diálogo de diagramas empilhados | [#59505](https://github.com/qgis/QGIS/issues/59505) | [PR #60278](https://github.com/qgis/QGIS/pull/60278) | [PR #60519](https://github.com/qgis/QGIS/pull/60519) |
| Incapaz de salvar após erro na Validação de Geometria | [#59688](https://github.com/qgis/QGIS/issues/59688) | [PR #60263](https://github.com/qgis/QGIS/pull/60263) | [PR #60303](https://github.com/qgis/QGIS/pull/60303) |
| Ícone mal visível dentro do editor Python no tema cinza | [#59772](https://github.com/qgis/QGIS/issues/59772) | [PR #60261](https://github.com/qgis/QGIS/pull/60261) | [PR #60352](https://github.com/qgis/QGIS/pull/60352) |
| A janela Ajuda->Sobre exibe uma lista desatualizada de complementos Python ativos após ativar/desativar ou instalar/desinstalar complementos | [#59779](https://github.com/qgis/QGIS/issues/59779) | [PR #60257](https://github.com/qgis/QGIS/pull/60257) | [PR #60270](https://github.com/qgis/QGIS/pull/60270) |
| O tratamento de redirecionamentos de requisições de rede do QGIS está quebrado no Qt6 | [#60235](https://github.com/qgis/QGIS/issues/60235) | [PR #60238](https://github.com/qgis/QGIS/pull/60238) | [PR #60269](https://github.com/qgis/QGIS/pull/60269) |
| Perda de dados para novas linhas se uma coluna for adicionada após a linha na tabela de atributos | [#59783](https://github.com/qgis/QGIS/issues/59783) | [PR #60226](https://github.com/qgis/QGIS/pull/60226) | [PR #60310](https://github.com/qgis/QGIS/pull/60310) |
| Anotações sem formatação HTML têm seu texto excluído toda vez que uma configuração é alterada | [#59804](https://github.com/qgis/QGIS/issues/59804) | [PR #60222](https://github.com/qgis/QGIS/pull/60222) | [PR #60334](https://github.com/qgis/QGIS/pull/60334) |
| `outputCrs` é um argumento nomeado desconhecido em QgsRasterCalculator | [#59890](https://github.com/qgis/QGIS/issues/59890) | [PR #60218](https://github.com/qgis/QGIS/pull/60218) | - |
| SRC inválido após a gravação em QgsRasterCalculator | [#59898](https://github.com/qgis/QGIS/issues/59898) | [PR #60214](https://github.com/qgis/QGIS/pull/60214) | [PR #60253](https://github.com/qgis/QGIS/pull/60253) |
| A expressão definida por dados para "distância de tabulação" de rótulos não parece funcionar | [#60004](https://github.com/qgis/QGIS/issues/60004) | [PR #60211](https://github.com/qgis/QGIS/pull/60211) | Desnecessário |
| QGIS trava devido a extensão errônea / SRC inválido em algoritmos de criação XYZ | [#60069](https://github.com/qgis/QGIS/issues/60069) | [PR #60199](https://github.com/qgis/QGIS/pull/60199) | [PR #60220](https://github.com/qgis/QGIS/pull/60220) |
| A caixa de seleção "Apenas feições selecionadas" está desativada / ativada incorretamente, embora a camada tenha / não tenha feições selecionadas | [#60108](https://github.com/qgis/QGIS/issues/60108) | [PR #60197](https://github.com/qgis/QGIS/pull/60197) | [PR #60306](https://github.com/qgis/QGIS/pull/60306) |
| Modelador - A iteração de feições não funciona | [#60131](https://github.com/qgis/QGIS/issues/60131) | [PR #60194](https://github.com/qgis/QGIS/pull/60194) | [PR #60300](https://github.com/qgis/QGIS/pull/60300) |
| Alterações no formulário não são aplicadas por padrão | [#60181](https://github.com/qgis/QGIS/issues/60181) | [PR #60192](https://github.com/qgis/QGIS/pull/60192) | [PR #60591](https://github.com/qgis/QGIS/pull/60591) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Mathieu Pellerin (OPENGIS)](https://opengis.ch/)
### Recurso: Correções de bugs por Stefanos Natsis (LutraConsulting)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Nuvem de pontos - Convertendo LAZ para COPC.LAZ: As informações de SRC são perdidas no arquivo COPC.LAZ | [#59662](https://github.com/qgis/QGIS/issues/59662) | [PR #189 do hobuinc/untwine](https://github.com/hobuinc/untwine/pull/189) | - |
| Perda do SRC em arquivos .copc.laz criados a partir de .laz usando arrastar e soltar | [#57983](https://github.com/qgis/QGIS/issues/57983) | [PR #189 do hobuinc/untwine](https://github.com/hobuinc/untwine/pull/189) | - |
| Untwine falha se o caminho contiver caracteres suecos | [#57913](https://github.com/qgis/QGIS/issues/57913) | [PR #191 do hobuinc/untwine](https://github.com/hobuinc/untwine/pull/191) | - |
| Após carregar uma malha no master atual, o painel de estilização de camada fica inutilizável | [#60083](https://github.com/qgis/QGIS/issues/60083) | Já corrigido | - |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Correções de bugs por Loïc Bartoletti (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Adicionar uma opção do CMAKE para desativar completamente o Python | security@ | [PR #60463](https://github.com/qgis/QGIS/pull/60463) | - |
| Permitir o alinhamento de ponto com SRC diferente | [#59792](https://github.com/qgis/QGIS/issues/59792) | [PR #60456](https://github.com/qgis/QGIS/pull/60456) | [PR #60478](https://github.com/qgis/QGIS/pull/60478) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Loïc Bartoletti (Oslandia)](https://oslandia.com/en/)
### Recurso: Correções de bugs por Germán Carrillo (OPENGIS)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Arrastar e soltar classes de simbologia apresenta problemas <br> Impossível mover itens da legenda ao classificar <br> Arrastar e soltar na classificação de nuvem de pontos é confuso | [#50823](https://github.com/qgis/QGIS/issues/50823) <br> [#55267](https://github.com/qgis/QGIS/issues/55267) <br> [#60559](https://github.com/qgis/QGIS/issues/60559) | [PR #60546](https://github.com/qgis/QGIS/pull/60546) | [PR #60750](https://github.com/qgis/QGIS/pull/60750) |
| (Ainda) Incapaz de reordenar subdiagramas no diálogo de diagramas empilhados | [#60596](https://github.com/qgis/QGIS/issues/60596) | [PR #60600](https://github.com/qgis/QGIS/pull/60600) | [PR #61126](https://github.com/qgis/QGIS/pull/61126) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta feição foi desenvolvida por [Germán Carrillo (OPENGIS)](https://opengis.ch/)

{{<content-end >}}
