---
HasBanner: false
draft: false
releaseDate: '2023-06-26'
section: projeto
sidebar: true
title: Registro de alterações do QGIS 3.32
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações do QGIS 3.32{#changelog332 }
![image1](images/projects/0316fbcb7ba30bcf1caee80daf0662a1a15d99b0.png)

Data de lançamento: 2023-06-26

O QGIS 3.32 é um lançamento principal do Projeto QGIS que traz um avanço significativo na tecnologia geoespacial para o mundo de Código Aberto. A comunidade de desenvolvedores introduziu vários novos recursos e melhorias para aproveitar o potencial dos dados geoespaciais.

Entre inúmeras melhorias de qualidade de vida em um amplo espectro de recursos existentes, o lançamento 3.32 apresenta a funcionalidade há muito aguardada de Processamento Nativo de Nuvem de Pontos no QGIS, permitindo que o QGIS Desktop se torne um utilitário de processamento poderoso para dados LiDAR.

Esta conquista histórica deve-se em grande parte às contribuições da comunidade para a efetiva [campanha de financiamento coletivo](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/) que financiou este desenvolvimento, à comunidade QGIS e às [Propostas de Melhoria](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/263) usadas para a governança eficaz dessas contribuições, aos esforços colaborativos das agências de desenvolvimento envolvidas e, claro, às contribuições extraordinárias de desenvolvedores individuais que constroem essas ferramentas para o benefício de todos.

Este lançamento também inclui uma grande variedade de melhorias na experiência do desenvolvedor, extensões para novas funcionalidades como os perfis de elevação e frameworks de processamento, e um novo framework para dados de sensores para integrar intimamente o QGIS com aparelhos de coleta de dados e facilitar a criação de soluções inteligentes de próxima geração.

Para um tour rápido por todas as novas funcionalidades introduzidas, você pode assistir ao vídeo de destaques no YouTube em <https://www.youtube.com/watch?v=ZtE1Az-zpf0>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/ZtE1Az-zpf0" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

O QGIS é um esforço comunitário e gostaríamos de estender um agradecimento especial aos desenvolvedores, documentadores, testadores e às muitas pessoas que dedicam seu tempo e esforço (ou financiam pessoas para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou contribuir para tornar o QGIS ainda mais incrível, visite [QGIS.ORG](https://qgis.org) e dê uma mãozinha!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras grandes ou pequenas para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, visite nossa [página de membros mantenedores](https://qgis.org/en/site/about/sustaining_members.html) para mais detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa de patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" >}}

O QGIS é um software livre e você não tem obrigação de pagar nada para usá-lo - na verdade, queremos incentivar as pessoas em todo o mundo a usá-lo, independentemente de seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Ferramentas de mapa
### Recurso: Pré-visualização de dica de mapa
Uma janela de pré-visualização de dica de mapa foi adicionada ao diálogo de propriedades das camadas Raster e Vetorial para enriquecer a experiência de criação de dicas de mapa.

![image3](images/entries/9e24454517900953b1b667e670c553ac29f10d58.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Ferramenta de medição copia coordenadas
O diálogo de medição foi estendido com as seguintes funções:
- Colunas X e Y com coordenadas X e Y
- A primeira linha da tabela contém apenas as coordenadas (sem distância)
- Uma mensagem é exibida quando a cópia é bem-sucedida
- Uma ação `Copiar tudo` é fornecida em um menu de contexto na tabela
- Evita erros ao alterar configurações durante a medição

Configurações adicionais para gerenciar o comportamento do botão \"Copiar tudo\" são fornecidas para configurar aspectos como separador ou inclusão de informações de cabeçalho.

![image4](images/entries/4eb0ded16e3b6be3c0696230eb63a7a88fab4197.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Desativar dicas de mapa para uma camada específica
Um novo recurso nas propriedades da camada permite desativar as dicas de mapa em uma camada específica.

Na API do QGIS, um Q_PROPERTY `mapTipsEnabled` foi adicionado à classe `QgsMapLayer` para habilitar esta funcionalidade.

![image5](images/entries/73c9d66fac45f948e63ead3f94be4ccddb3172b4.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Interfaçe de usuário
### Recurso: Mostrar descrição da relação de valores ao passar o cursor sobre a caixa combinada
Uma dica de ferramenta de descrição agora está disponível ao passar o cursor sobre o valor na caixa combinada do elemento do editor de relações.

A dica de ferramenta de descrição corresponde à descrição do item selecionado atualmente, conforme definido na \'coluna de descrição\' no painel de configuração da relação de valores.

![image6](images/entries/369ecca5320fe09a8f2657463df647c5526a496c.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Ações de acoplamento para visualizações de tela de mapa 2D
A ação para acoplar e desacoplar visualizações de tela de mapa 2D foi adicionada para corresponder ao comportamento das visualizações de tela 3D.

![image7](images/entries/d6aaec94112b3787b59d1d820b0335b9ab9b2385.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar botão para limpar SRCs usados recentemente
A capacidade de remover informações de SRC \"usados recentemente\" foi implementada de várias maneiras, incluindo:
- Pressionar a tecla Del enquanto a lista de SRCs usados recentemente estiver em foco remove o SRC selecionado
- Uma coluna na tabela de SRCs recentes com um botão para limpar SRCs individuais
- Uma ação de menu de contexto para limpar o selecionado
- Uma ação de menu de contexto para limpar todos os SRCs recentes que solicitará confirmação do usuário

![image8](images/entries/564478bebbaeda3394d77001b46cb051a795c73f.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Inverter zoom da roda
Uma configuração agora está disponível para inverter a direção do zoom da roda do mouse (rolar para frente diminui o zoom)

Esta configuração afetará o zoom da roda em vários contextos, incluindo:
- na tela do mapa (`QgsMapCanvas`)
- na visão geral do mapa (`QgsMapOverviewCanvas`)
- na visualização do layout (`QgsLayoutView`)
- nos itens do mapa do layout quando a ferramenta \"mover conteúdo do item\" estiver ativa (`QgsLayoutViewToolMoveItemContent`)
- na tela do perfil de elevação (`QgsElevationProfileCanvas`)
- Na visualização gráfica do editor de modelos (`QgsModelGraphicsView`)

![image9](images/entries/b242e0115f29586846d88d6d0cfb1d5f6f9760f0.webp)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Rotação de favoritos espaciais
A rotação do mapa agora pode ser armazenada e aplicada em favoritos espaciais, o que inclui um novo menu de contexto no painel do Gerenciador de Favoritos Espaciais.

![image10](images/entries/ea7e07b0c6a753ab205dd31d20454a4006c17bba.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Anotações
### Recurso: Melhorias na ferramenta de anotação
Várias melhorias foram feitas no comportamento das ferramentas de anotação, incluindo:
- Evitar o redimensionamento de uma anotação quando o cursor não estiver efetivamente sobre a moldura
- Adicionar um menu de contexto (quando uma ferramenta de anotação for ativada) em itens de anotação
- Remover o `toggleTextItemVisibilities` não documentado (alternava a visibilidade de anotações de texto com Ctrl+T)
- Melhorar o comportamento de seleção e redimensionamento, incluindo melhorias para o tratamento de anotações sobrepostas

![image11](images/entries/fe30ec582f3b10338c05db078429751c06c890af.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Pré-visualização ao vivo de anotações
Uma caixa de seleção \"atualização ao vivo\" nos editores de anotações permite a revisão em tempo real do conteúdo da anotação renderizada.

![image12](images/entries/a969c1ce6990854c84031bc4b7085b799c03f32f.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Feições 3D
### Recurso: Ferramenta de medição 3D melhorada
As seguintes melhorias foram implementadas na ferramenta de medição em cenas 3D:
- Permite medir em pontos de nuvem de pontos
- Exibir marcadores circulares "billboard" nos vértices da linha elástica 3D
- Mover o mouse move o último vértice da linha elástica (embora os resultados medidos não sejam atualizados até que o usuário clique)
- Mover a câmera não remove as medições atuais
- Permite usar as teclas backspace e del para desfazer (remover a última medição)
- Permite usar Esc para limpar as medições, correspondendo ao comportamento de sua contraparte 2D
- Renderiza linhas elásticas 3D sobre outras entidades 3D para que elas não fiquem ocluídas

A lógica de seleção de objetos também foi reformulada para maior controle, e a ferramenta de identificação 3D também foi aprimorada para evitar interferência com a navegação da câmera, além da correção de bug em que FIDs incorretos eram retornados em casos específicos.

![image13](images/entries/65d6c0b4ab0c187c6a4b1e9f2f6c6483708cfce4.webp)

Este recurso foi financiado pelo [financiamento coletivo de processamento de nuvem de pontos e aprimoramentos de dados 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
## Nuvens de pontos
### Recurso: Provedor nativo de Processamento de nuvem de pontos
Um novo provedor nativo de processamento foi disponibilizado para algoritmos de nuvem de pontos, em alinhamento com a [QEP 263](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/263).

Nos bastidores, o provedor utiliza a ferramenta de linha de comando [pdal_wrench](https://github.com/PDAL/wrench) e atualmente suporta os seguintes algoritmos:
- Informação: gera metadados básicos da nuvem de pontos (número de pontos, extensão, SRC, etc.)
- Converter formato: converte nuvem de pontos para um formato diferente, p.ex. las para laz
- Reprojetar: reprojeta nuvem de pontos para um SRC diferente
- Corrigir projeção: corrige (atribui) o SRC de um arquivo de nuvem de pontos
- Recortar: recorta a nuvem de pontos por polígono(s) de recorte
- Mesclar: mescla múltiplas nuvens de pontos em um único arquivo
- Mosaico: cria mosaicos a partir de dados de entrada
- Ressaltar/Reduzir: cria uma versão reduzida da nuvem de pontos
- Fronteira: exporta camada vetorial contendo limites da nuvem de pontos
- Densidade: exporta um arquivo raster onde cada célula contém o número de pontos que estão na área dessa célula
- Exportar para raster: exporta dados de nuvem de pontos para uma grade raster 2D
- Exportar para vetor: exporta dados de nuvem de pontos para uma camada vetorial com pontos 3D
- Exportar para raster (TIN): exporta dados de nuvem de pontos para uma grade raster 2D usando uma triangulação de pontos
- Filtro: extrai subconjunto da nuvem de pontos usando expressões PDAL

Como o pdal_wrench requer PDAL >= 2.5.0, o novo provedor de processamento estará disponível apenas onde o requisito de versão do PDAL for atendido.

![image14](images/entries/e6c8922d1f55cc29aeceb514da8253f9b5b36edf.webp)

Este recurso foi financiado pelo [financiamento coletivo de processamento de nuvem de pontos e aprimoramentos de dados 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Construtor de expressões de nuvem de pontos para a estrutura de Processamento
Um novo elemento construtor de expressões de nuvem de pontos está disponível na GUI para criar filtros para nuvens de pontos de maneira amigável ao usuário, consistente com as interfaces existentes do Construtor de Expressões do QGIS.

Dentro da API do QGIS, o parâmetro `QgsProcessingParameterExpression` foi estendido com os tipos `Qgis` e `PointCloud`. Se o parâmetro tiver o tipo `PointCloud`, ele usará o elemento construtor de expressões de nuvem de pontos. Para manter a compatibilidade com versões anteriores, por padrão, um parâmetro de expressão usará o tipo de expressão `Qgis`.

A classe `QgsPointCloudExpression` também foi estendida com um novo método para converter expressões de nuvem de pontos do QGIS em [expressões PDAL](https://pdal.io/en/latest/stages/expression.html).

Algoritmos PDAL existentes que usam filtros de expressão foram atualizados para usar parâmetros de expressão em vez de strings.

![image15](images/entries/f69a04fbddde3eee72333fab2c1af0c58582aaae.webp)

Este recurso foi financiado pelo [financiamento coletivo de processamento de nuvem de pontos e aprimoramentos de dados 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Adicionar filtragem por retângulo e expressão aos algoritmos PDAL
Adicionada a opção para filtrar a nuvem de pontos de entrada por retângulo (extensão) e expressão nos seguintes algoritmos PDAL:
- limite
- recortar
- densidade
- exportar para raster (variantes normal e TIN)
- exportar para vetor
- mesclar
- reduzir

Isso permite o processamento apenas de um subconjunto de pontos do(s) arquivo(s) de entrada, sem a necessidade de realizar uma etapa de filtragem intermediária ou gerar arquivos temporários.

Para aqueles que precisam apenas de filtragem, há também um algoritmo de Filtro separado capaz de filtrar por extensão, por expressão ou pela combinação de ambas.

Este recurso foi financiado pelo [financiamento coletivo de processamento de nuvem de pontos e aprimoramentos de dados 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Novo tipo de parâmetro para atributo de nuvem de pontos
Útil para algoritmos de nuvem de pontos envolvendo atributos, como exportar valores de atributos específicos como raster ou filtrar nuvens de pontos.

Isso também torna obsoleta a chamada de API `parameterAsFields`, e `parameterAsStrings` deve ser usada tanto para campos quanto para atributos de nuvem de pontos.

Este recurso foi financiado pelo [financiamento coletivo de processamento de nuvem de pontos e aprimoramentos de dados 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Exibir nuvens de pontos virtuais (VPC) em visualizações 3D
Nuvens de pontos virtuais podem ser renderizadas dentro de visualizações 3D. Para o gerenciamento de desempenho, um limite de subíndice é especificado para que a visão renderize a entidade em blocos da nuvem de pontos apenas quando apropriado e, em vez disso, renderize o retângulo envolvente de um subíndice específico quando os critérios de limite não forem atendidos.

![image16](images/entries/ec9947c41a6b8caedcf2a72bf7b61ff4f2b8b04e.gif)

Este recurso foi financiado pelo [financiamento coletivo de processamento de nuvem de pontos e aprimoramentos de dados 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
### Recurso: Nuvens de pontos virtuais (VPC)
Um novo provedor de dados está disponível para arquivos de *Nuvem de Pontos Virtual* (VPC) criados pelo utilitário [pdal_wrench](https://github.com/PDAL/wrench) e pela ferramenta *Criar nuvem de pontos virtual (VPC)* no recém-introduzido [provedor de Processamento nativo de nuvem de pontos](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/263).

O arquivo VPC é tratado como uma única camada no QGIS e pode conter um grande número de arquivos de nuvem de pontos cujos índices são carregados sob demanda (lazy loaded) quando a tela é aproximada o suficiente. Um renderizador de extensão é usado para os índices individuais enquanto sua extensão couber na largura da tela, e o renderizador definido pelo usuário só é usado quando houver uma aproximação maior.

Uma Nuvem de Pontos Virtual é um arquivo contêiner JSON com extensão `.vpc`, referenciando outros arquivos/URLs que contêm os dados reais da nuvem de pontos. Este é um conceito semelhante aos rasters virtuais (VRTs) no GDAL. O conteúdo JSON é na verdade um ItemCollection da API STAC. Veja a [especificação VPC](https://github.com/PDAL/wrench/blob/main/vpc-spec.md) para mais detalhes.

![image17](images/entries/ec51218d00c661a9fd68dbda499f13ab56974c6a.gif)

Este recurso foi financiado pelo [financiamento coletivo de processamento de nuvem de pontos e aprimoramentos de dados 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
## Layouts de Impressão
### Recurso: Suporte a hiperlinks para exportações de etiquetas habilitadas para HTML
As etiquetas do QGIS que contêm conteúdo HTML agora passam a suportar a incorporação de hiperlinks funcionais em exportações de leiautes relevantes, tais como PDFs.

Este recurso foi financiado por Kanton Schaffhausen

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Suporte à filtragem de legendas de leiaute por múltiplos itens de mapa vinculados
Em vez de limitar a filtragem da legenda do leiaute a um único mapa vinculado, esta alteração permite que as legendas sejam filtradas por múltiplos mapas vinculados. Ela foi projetada para acomodar o caso de uso em que um leiaute possui vários mapas, potencialmente em diferentes escalas e mostrando diferentes extensões, e uma única legenda é necessária para incluir todos os símbolos visíveis em todos os mapas.

A experiência do usuário (UX) foi projetada para evitar alterações nos fluxos de trabalho atuais dos usuários, de modo que as legendas ainda serão vinculadas a um único item de mapa principal. Este mapa é usado ao determinar a escala (e outras propriedades dependentes do mapa) na qual renderizar os símbolos da legenda. Marcar a opção "Apenas mostrar itens dentro dos mapas vinculados" ainda filtrará automaticamente a legenda pelo conteúdo dos mapas principais vinculados. No entanto, há um novo botão de opções "..." ao lado da caixa de seleção "Apenas mostrar itens dentro dos mapas vinculados" que permite aos usuários selecionar também outros mapas de seu leiaute para considerar ao determinar os itens visíveis:

![image18](images/entries/3246252a68bf9e6ecbd8d54d20b477305ec8f79a.webp)

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Expressões
### Recurso: Adicionar funções ltrim/rtrim
Permite remover espaços ou outros caracteres apenas do início ou do fim de strings

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Digitalização
### Recurso: Lista de valores de campo no diálogo de mesclagem de feições
Ao mesclar feições, os usuários agora podem selecionar a partir de uma lista de valores disponíveis nas feições selecionadas, em vez de capturar manualmente um valor para um campo.

![image19](images/entries/01bce8523b3c79ad48ae040c8a5d446c4aa338ae.webp)

Este recurso foi desenvolvido por [Denis Rouzaud](https://github.com/3nids)
### Recurso: Extensões de opções de ângulo comum para digitalização avançada
As opções de digitalização avançada para ângulos comuns foram estendidas com as seguintes funcionalidades:
- Novos ângulos comuns para 0,1°, 0,5° e 1,0°
- Uma nova opção foi adicionada para mostrar o ângulo comum atual no elemento de contexto flutuante
- Novos atalhos de teclado \'N\' \'SHIFT+N\' estão disponíveis para alternar entre as opções de ângulo comum

![image20](images/entries/7e402e89c5fb13d41c7e1e99d9fa13b51499c571.webp)

Este recurso foi financiado por ChartWorld International

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Configurações do elemento flutuante e informações de atitude para digitalização avançada
Uma nova configuração para a ferramenta de digitalização avançada permite aos usuários alternar a exibição do menu contextual \"flutuante\" que segue o cursor durante a digitalização. Opções adicionais estão incluídas para adicionar informações ao painel flutuante, como a exibição de informações de atitude e azimute.

![image21](images/entries/1378170e362cd2b7f8ac14cbd5556b87ee593918.gif)

Este recurso foi financiado por ChartWorld International

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Tabela de atributos
### Recurso: Melhorar o tempo de carregamento de tabelas de atributos com campos ocultos
Melhora o tempo de carregamento da tabela de atributos quando há campos virtuais ocultos e (de forma mais limitada) quando há campos não virtuais ocultos.

Este recurso foi financiado pela QTIBIA Engineering e QCooperative.

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Gestão de dados
### Recurso: Permitir a cópia de um intervalo de células da janela de resultados SQL
Permite a seleção de um intervalo de células para copiar para a área de transferência. Os resultados são copiados como texto simples e html, podendo ser colados facilmente em aplicativos de planilha/etc como tabelas

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Comportamento modificado do diálogo de novo campo e suporte a apelidos
Ao criar novos campos, a opção \'Comentário\' agora é exposta apenas para fontes de dados que oferecem suporte à edição de comentários (evitando que o QGIS descarte silenciosamente as informações).

Isso também adiciona suporte para definir apelidos de campo no diálogo de novo campo, e estende comentários e apelidos de campo para formatos OGR suportados.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar valor de DistanceUnit para polegadas
As polegadas agora estão incluídas como unidades de mapa válidas no QGIS.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Registrar a seleção da política de divisão no diálogo de formulário
Um novo item de escolha \"política de divisão de campo\" é exposto no diálogo de propriedades da camada. Isso permite que os usuários determine facilmente a política atual para dividir um campo e alterá-la conforme necessário.

As seguintes políticas foram fornecidas:
- duplicar valores
- remover valores
- usar valor padrão
- usar proporção de geometrias

![image22](images/entries/f53e5c49ba0c25415b7a5bd163cb94a1ab72ebcd.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Formulários e Widgets
### Recurso: Adicionar controle sobre o estiramento horizontal / vertical para elementos de formulário de atributo
Esta funcionalidade expõe duas novas opções de \"tamanho\" para elementos de formulário de edição, permitindo o controle sobre os fatores de estiramento horizontal e vertical do elemento. Ao definir um estiramento horizontal ou vertical, os usuários podem controlar como os elementos de edição serão redimensionados proporcionalmente ao redimensionar um formulário de atributos.

Por exemplo, um usuário pode definir um valor de estiramento horizontal mais alto para elementos que devem \"ocupar\" mais do espaço horizontal disponível, como para aqueles elementos que devem ter valores mais longos. Da mesma forma, a configuração de estiramento vertical (disponível para tipos de elementos selecionados) controlará como os elementos crescem verticalmente ao redimensionar formulários, em relação ao diálogo do formulário.

Juntas, essas opções dão mais controle aos usuários sobre o layout exato e o dimensionamento de seus formulários de atributos.

Por padrão, os valores de estiramento são definidos como \"Padrão\", o que é o mesmo comportamento exibido em versões anteriores do QGIS.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar novo tipo de contêiner de formulário de atributo \"Linha\"
Este contêiner sempre organiza os elementos filhos em uma linha horizontal, onde o número de colunas é determinado automaticamente pelo número de elementos filhos.

É útil para a criação de formulários compactos, onde nenhum espaço será desperdiçado atribuindo largura horizontal supérflua a elementos cujos valores esperados serão sempre curtos.

Ex: criar 3 linhas com 3, 2, 1 elementos filhos respectivamente resulta no layout:

    Attr 1: [...] Attr 2: [...] Attr 3: [...]
    Attr 4: [..........] Attr 5: [..........]
    Attr 6: [...............................]
    
Sem a opção de contêineres de linha, todas as linhas horizontais terão o mesmo número de colunas, por exemplo:

    Attr 1: [...] Attr 2: [...] Attr 3: [...]
    Attr 4: [...] Attr 5: [...] Attr 6: [...]
    
(deixando comprimento horizontal insuficiente para os atributos 4-6), ou

    Attr 1: [..........] Attr 2: [..........]
    Attr 2: [..........] Attr 3: [..........]
    Attr 4: [..........] Attr 5: [..........]
    Attr 6: [..........]
    
(resultando em espaço horizontal desperdiçado ao lado do atributo 6 e uma linha extra ocupando espaço vertical)

Este recurso foi financiado por NIWA

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Processamento
### Recurso: Algoritmo de download de mosaicos vetoriais
Um novo algoritmo de Processamento foi adicionado que permite o download de mosaicos vetoriais de um servidor remoto. Esta funcionalidade inclui suporte a mosaicos vetoriais para o parâmetro de camada de mapa, bem como um novo parâmetro de destino de mosaico vetorial para algoritmos de Processamento. Os arquivos de formato MBTiles de saída também podem ser adicionados automaticamente à tela após o processamento.

Este recurso foi financiado por [Mergin Maps](https://merginmaps.com/)

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Permitir configuração da ordem de saídas criadas por um modelo
Uma nova ação \"Reordenar Camadas de Saída\" foi adicionada ao menu do designer de modelos, permitindo que os criadores de modelos definam uma ordem específica que as saídas de seu modelo devem usar ao carregar os resultados em um projeto. Isso dá ao criador do modelo um meio de garantir que as camadas sejam ordenadas logicamente na tela ao executar um modelo, como colocar a saída de uma camada vetorial sobre a saída de uma camada raster, ou uma camada de pontos sobre uma camada de polígono.

O criador do modelo também pode definir um \"Nome do grupo\" opcional para as saídas, permitindo agrupar automaticamente as saídas dentro da árvore de camadas usando um novo nome de grupo ou adicionando-as a um grupo existente.

![image23](images/entries/a898507ce882d4e757064429471307a3cdd0e0e9.webp)

Este recurso foi financiado pelo [Grupo de Usuários QGIS da Alemanha](https://qgis.de/)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Algoritmo para criar arquivos COPC para nuvens de pontos de entrada
Um novo algoritmo adiciona a opção \"Criar COPC\" ao provedor PDAL para gerar Nuvens de Pontos Otimizadas para Nuvem (Cloud Optimized Point Clouds). O algoritmo cria um arquivo COPC para cada arquivo de nuvem de pontos de entrada e pode ser útil para indexar arquivos antes de usá-los no QGIS, ou ao construir um VPC.

Este recurso foi financiado pelo [financiamento coletivo de processamento de nuvem de pontos e aprimoramentos de dados 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Adicionar ferramenta de inverter seleção na ferramenta de processamento de refatoração de campos
Um novo botão foi adicionado à interface de gerenciamento de campos da ferramenta de processamento de refatoração de campos, permitindo que os usuários invertam a seleção. Isso permite um gerenciamento mais eficiente de campos, como habilitar a exclusão em massa de campos.

Este recurso foi adicionado durante a [Reunião de Colaboradores do QGIS 2023, s-hertogenbosch](https://github.com/qgis/QGIS/wiki/25th-Contributor-Meeting-in-'s-Hertogenbosch)

![image24](images/entries/ab43192e1204465860a221e323f478d9a1e8d2f6.gif)

Este recurso foi financiado por [camptocamp](https://camptocamp.com)

Este recurso foi desenvolvido por [Ismail Sunni](https://github.com/ismailsunni)
### Recurso: Suporte a comentários e apelidos de campo em algoritmos de processamento
Isso adiciona suporte para a manipulação de comentários e apelidos de campo nos algoritmos de processamento \"adicionar campo à tabela de atributos\" e \"refatorar campos\". Além disso, garante que os comentários e apelidos de campo sejam copiados das camadas de origem para as camadas de destino quando presentes.

Se as camadas de saída não suportarem comentários/apelidos, avisos amigáveis serão exibidos no registro de processamento informando os usuários sobre a limitação.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Algoritmo de construção de nuvem de pontos virtual (VPC)
O novo algoritmo permite que o usuário crie arquivos [nuvem de pontos virtual (VPC)](https://github.com/PDAL/wrench/blob/main/vpc-spec.md) que fazem referência a múltiplos conjuntos de dados de nuvem de pontos existentes. Isso permite a visualização e o processamento de vários arquivos de nuvem de pontos como uma única camada no QGIS.

Opções adicionais estão disponíveis para o algoritmo de processamento \"Construir VPC\", que fornecem os seguintes utilitários para a construção de nuvens de pontos virtuais:
- calcular estatísticas a partir dos dados de entrada
- calcular limites exatos a partir dos dados de entrada
- construir uma nuvem de pontos de visão geral

Este recurso foi financiado pelo [financiamento coletivo de processamento de nuvem de pontos e aprimoramentos de dados 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Gerenciamento de threads nas configurações do algoritmo
Uma nova e útil configuração de ambiente foi criada para configurar o número de threads que um algoritmo deve usar quando ele for capaz de utilizar vários núcleos, como TauDEM ou PDAL.

Esta funcionalidade foi aplicada aos algoritmos PDAL e TileXYZ.

![image25](images/entries/d5a70cd3ed4a01b2e51381907b92b05256e13cc2.webp)

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Permitir que a pasta temporária seja alterada temporariamente através do painel de configurações do algoritmo
Os algoritmos de processamento individuais agora podem incluir uma configuração de ambiente para especificar uma pasta temporária personalizada que substitui o caminho do arquivo temporário configurado. Isso é útil em situações em que uma ferramenta específica pode usar muito espaço em disco temporário e um local dedicado ou disco temporário é necessário, ou quando uma operação específica requer melhorias de desempenho oferecidas por um disco ou caminho específico.

![image26](images/entries/e36dd209990541e93fdf7a3170596fe0f81ec920.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Permitir que o diálogo de processamento sobrescreva as configurações padrão do contexto de processamento
Uma nova ação \"Configurações do Algoritmo\" foi adicionada ao botão Avançado da interface dos algoritmos de processamento. Selecioná-la exibe um painel que permite aos usuários controlar as configurações gerais de processamento que se aplicam a uma **instância específica** da execução do algoritmo. O objetivo é ser um local onde o usuário pode sobrescrever suas configurações globais de processamento de forma ad-hoc, sem precisar alterar suas configurações padrão habituais.

Inclui configurações para:
- manipulação de geometria inválida (ao contrário da substituição de configuração por parâmetro existente para isso, definir o método de manipulação aqui se aplicará a TODAS as entradas do algoritmo)
- unidade de distância e unidades de área a serem usadas para medições de distância/área

![image27](images/entries/2039528616fa5e39d98dd01dc43899db654d3a45.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Parâmetros adicionais para o algoritmo gdal2xyz
O algoritmo de processamento gdal2xyz do provedor de processamento GDAL agora inclui parâmetros para `skipnodata`, `src` e `dstnodata`.

Este recurso foi desenvolvido por [Luke Pinner](https://github.com/lpinner)
### Recurso: Adicionar a opção \"Manter resultados disjuntos separados\" ao algoritmo de buffer
Se marcado, quaisquer partes disjuntas nos resultados do buffer serão geradas como feições de parte única separadas. Esta configuração foi projetada para expor uma funcionalidade semelhante à disponível para o algoritmo \'dissolver\'.

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Permitir que expressões de filtro sejam definidas para fontes vetoriais
Esta alteração adiciona uma nova opção de \"filtro de feição\" juntamente com o limite de feição existente e as opções de manipulação de geometria inválida disponíveis para todas as entradas vetoriais para camadas de processamento.

Isso permite que os usuários insiram uma expressão para subconjuntar dinamicamente a camada ao executar a ferramenta, evitando a necessidade de etapas separadas para definir filtros de camada ou criar subconjuntos de camadas.

![image28](images/entries/032c4a9555a7debad18a2fd8fb4b84a09e94eb3b.webp)

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Suporte a imagens no formato \*.HEIC no algoritmo de processamento \"Importar fotos\"
O algoritmo Importar fotos agora permite importar imagens `*.heic` com o suporte a imagens HEIF do GDAL.

Este recurso foi desenvolvido por [Chris Shucksmith](https://github.com/shuckc)
## Opções de aplicativo e projeto
### Recurso: Atualizações no editor de configurações
A interface para editores de configurações passou por uma reformulação importante e a interface de configurações avançadas possui as seguintes alterações voltadas para o usuário:
- Uma opção para usar o elemento de configuração antigo ou o novo, que é lembrada
- Uma configuração \"oculta\" permite ignorar o aviso antes de exibir a árvore de configurações
- As configurações possuem editores dedicados (caixa de rotação, caixa de seleção, botão de cor, etc.)
- A modificação das configurações agora só é executada quando aplicar é pressionado
- As configurações atuais são exibidas em itálico, enquanto as configurações para as quais as alterações serão aplicadas são exibidas em vermelho

Além disso, a API de configurações passou por mudanças significativas, incluindo:
- Remoção da classe QgsSettingsEntryByValue, usando apenas por referência
- O antigo QgsSettingsTreeWidget foi renomeado para QgsSettingsTreeWidgetOld (no aplicativo)

Novas classes de API introduzidas incluem:
- QgsSettingsTreeWidget e QgsSettingsTreeModel: elemento de árvore + modelo para exibir e editar as configurações
- QgsSettingsEditorWidgetWrapper (virtual puro): uma classe wrapper base para criar e manipular um elemento de editor de configurações
- QgsSettingsEditorWidgetWrapperTemplate (virtual puro): a classe base para o wrapper de configurações declaradas na API C++ (usando métodos tipados)
- Classes para editores de configurações: QgsSettingsStringEditorWidgetWrapper, etc.
- QgsSettingsEditorWidgetRegistry: um registro dos wrappers do editor de configurações

![image29](images/entries/36a2db1e6a9448a1bdd4699bbeaa79057e912535.webp)

Este recurso foi desenvolvido por [Denis Rouzaud](https://github.com/3nids)
### Recurso: Seletor de perfil de usuário
Em versões anteriores do QGIS, quando o QGIS Desktop era fechado, o perfil atual era salvo no arquivo de configuração profiles.ini, de modo que o perfil padrão era o perfil usado na última instância do QGIS que foi fechada.

Um novo recurso de política de seleção de usuário permite que os usuários selecionem como os perfis padrão são definidos, de acordo com as três opções seguintes:
- Último Perfil: O modo legado que segue o comportamento da versão anterior. Isso usa o último perfil fechado ao abrir uma nova instância do QGIS.
- Perfil Padrão: Definir manualmente um perfil padrão entre os perfis existentes que sempre será usado por padrão (sem usar um sinalizador de linha de comando ou selecionar um perfil na interface do QGIS)
- Permitir ao usuário escolher na inicialização

Quando \"Permitir ao usuário escolher\" estiver selecionado, se houver 2 ou mais perfis, um diálogo de seleção será exibido antes da tela de boas-vindas, permitindo que o usuário escolha qual perfil usar ou crie um novo perfil que será carregado automaticamente.

Independentemente da política selecionada, se apenas um perfil existir, ele será usado, e se nenhum perfil existir, o perfil padrão será criado e usado.

Ícones de perfil de usuário também são fornecidos para permitir que os usuários diferenciem visualmente entre seus perfis ativos.

![image30](images/entries/ac274c8186837f23d80df6142030a416efcdcb1e.webp)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Gráficos de Perfil
### Recurso: Seleção de unidade de distância para perfis de elevação
Os usuários agora podem escolher entre uma seleção de unidades de distância para substituir o padrão (unidades de mapa do SRC da tela) para perfis de elevação, tanto nos perfis de elevação interativos (via o botão da barra de ferramentas de configurações) quanto para perfis de elevação de layout.

Nos perfis de layout, há uma opção adicional que controla onde os sufixos de unidade de distância devem ser colocados. As seguintes opções estão disponíveis para gerenciar a exibição dos sufixos de unidade:
- ocultar os sufixos
- exibir para todos os valores
- exibir para o primeiro valor
- exibir para o último valor
- exibir para o primeiro e o último valores.

Note que atualmente não é possível expor a seleção de unidades para o eixo vertical, pois ele atualmente é adimensional e exigirá o desenvolvimento do tratamento de SRC vertical no QGIS, conforme descrito na [QEP 267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267).

Este recurso foi financiado pelo [financiamento coletivo de processamento de nuvem de pontos e aprimoramentos de dados 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Exportar perfis de elevação
Um novo item foi adicionado à barra de ferramentas de perfil de elevação, o qual inclui várias opções para exportar perfis de elevação.

Os gráficos de perfil agora podem ser exportados como:
- Feições 3D: exporta a linha de perfil como seções transversais 3D, com valores z obtidos a partir das fatias de elevação
- Perfil 2D: exporta o perfil como um gráfico de distância versus elevação (ou seja, conforme mostrado no elemento de perfil de elevação)
- Tabela de Distância/Elevação: exporta valores de amostra de distância versus elevação como uma tabela

Os resultados podem ser salvos como arquivos DXF, arquivos CSV ou qualquer um dos formatos espaciais vetoriais graváveis padrão, como shapefile ou geopackages.

Este recurso foi financiado pelo [financiamento coletivo de processamento de nuvem de pontos e aprimoramentos de dados 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar camadas a perfis de elevação
1. Um botão explícito \"Adicionar Camadas\" foi adicionado ao painel acoplável de perfil de elevação. Isso fornece uma maneira amigável ao usuário de adicionar novas camadas a um gráfico - clicar nele exibirá uma lista filtrada de possíveis camadas que podem ser adicionadas ao gráfico, mas que atualmente não estão no gráfico (ou seja, incluirá todas as camadas raster do projeto que não estão marcadas como possuidoras de dados de elevação). Selecionar camadas fará com que elas sejam automaticamente marcadas como possuidoras de dados de elevação e adicionadas imediatamente ao gráfico.
2. As camadas agora podem ser adicionadas aos gráficos de elevação por meio de arrastar e soltar a partir da árvore de camadas. Infelizmente, os usuários terão que segurar explicitamente a tecla \"Ctrl\" enquanto arrastam para forçar a ação de cópia devido a limitações da biblioteca de nível superior.

Este recurso foi financiado pelo [financiamento coletivo de processamento de nuvem de pontos e aprimoramentos de dados 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar o modo \"Preencher Acima\" para desenho de perfil de elevação
O novo modo de desenho de preenchimento acima para gráficos de perfil também inclui opções adicionais para limitar a extensão dos intervalos de elevação de \"preencher acima\" e \"preencher abaixo\" para uma camada.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar opção para travar a escala horizontal/vertical em escalas correspondentes
Quando ativada, esta opção garante que as escalas horizontal e vertical sejam sempre mantidas iguais. Por exemplo, uma inclinação de 45 graus sempre aparecerá como uma inclinação de 45 graus no perfil.

Este recurso foi financiado pelo [financiamento coletivo de processamento de nuvem de pontos e aprimoramentos de dados 3D](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis/)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Sensores
### Recurso: Estrutura de sensores principal
Uma estrutura de sensores principal fornece um registro de tipos de sensores, um gerenciador de sensores e três tipos simples de sensores baseados em QIODevice, da seguinte forma:
- Socket TCP
- Socket UDP
- Porta serial

Um gerenciador de sensores é anexado às instâncias do projeto, permitindo que os usuários registrem sensores dentro de seus arquivos de projeto. Ao contrário de outras entradas, como um dispositivo de posicionamento, os sensores são considerados entradas de dados muito mais específicas do projeto. A grande vantagem dos sensores baseados em projeto é que isso os torna muito mais portáteis e fáceis de compartilhar entre os usuários.

Uma nova função `sensor_data()` é adicionada ao escopo do projeto, disponível por meio de expressões, que retorna os últimos valores de dados de sensores capturados para um nome de sensor específico. Um parâmetro opcional de expiração (em milissegundos) permite expressões que rejeitarão um valor de sensor específico se for mais antigo que o valor de expiração fornecido.

![image31](images/entries/79f13eef3f01b425e4523a9dd9b0922a97712d4f.gif)

Este recurso foi financiado por [Sevenson Environmental Services](https://sevenson.com/)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Registro de GUI de sensores e elementos de configuração
Elementos de configuração são fornecidos para os tipos de sensores TCP, porta serial e UDP, permitindo que os usuários configurem, adicione e removam sensores no painel de sensores do diálogo de propriedades do projeto.

A implementação inclui um registro de GUI de sensores para permitir facilmente que sensores python adicionais sejam criados e distribuídos como complementos.

![image32](images/entries/59e82c99ec67a2bd1778543c7fa649a02e5fcf70.webp)

Este recurso foi financiado por [Sevenson Environmental Services](https://sevenson.com/)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Painel de opções de sensores dentro do diálogo de propriedades do projeto
É fornecido um elemento de tabela de sensores que exibe os sensores registrados em um projeto, juntamente com ações para conectar e desconectar de sensores. A tabela é acessível por meio de um novo painel de sensores no diálogo de propriedades do projeto.

![image33](images/entries/e797ad206e4fbb63387d98411d8e08c6a6fe0f47.webp)

Este recurso foi financiado por [Sevenson Environmental Services](https://sevenson.com/)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Navegador
### Recurso: Definir comentários de campo no navegador
Quando suportado pelos provedores, uma nova ação de menu de contexto do navegador para campos permite que os usuários definam/alterem os comentários do campo na fonte de dados.

Atualmente suportado para formatos OGR com capacidades de comentários de campo, como GPKG, ESRI File Geodatabase, NetCDF ou Geoparquet, bem como fontes de dados PostgreSQL.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Definir apelidos de campo no navegador
Quando suportado pelos provedores, uma nova ação de menu de contexto do navegador para campos permite que os usuários definam/alterem o apelido do campo na fonte de dados.

Atualmente suportado para formatos OGR com capacidades de comentários de campo, como GPKG, ESRI File Geodatabase, NetCDF ou Geoparquet.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Provedores de dados
### Recurso: Carregar camadas em threads paralelas ao abrir o projeto
O QGIS agora carregará camadas suportadas em paralelo ao carregar um projeto, melhorando significativamente os tempos de carregamento do projeto em determinados casos, como quando um projeto inclui inúmeras camadas remotas.

Para carregar uma camada em uma thread de trabalho paralela, o provedor de dados da camada deve suportar carregamento paralelo (atualmente os provedores GDAL e PostgreSQL).

Uma nova configuração avançada está disponível para desativar este comportamento quando necessário.

![image34](images/entries/809438ef5d3fd9f3574891be96131f9d113562d9.webp)

Este recurso foi financiado por [KoBold Metals](https://www.koboldmetals.com/)

Este recurso foi desenvolvido por [Vincent Cloarec](https://github.com/vcloarec)
### Recurso: Implementa filtragem no lado do servidor usando a Parte 1 ou Parte 3
O provedor de dados WFS/ OGC API for Features (OAPIF) foi estendido para suportar critérios de filtragem aprimorados em conformidade com os padrões abertos.

As novas funcionalidades incluem:
- Suporte para filtragem em propriedades de feições (OGC API Features Parte 1 - /rec/core/fc-filters). Isso usa o endpoint `/api` para obter a lista de itens consultáveis.
- Suporte para filtragem baseada na OGC API Features Parte 3 - CQL2-text
- Passar o SRC selecionado para a interface do construtor de consultas
- Implementar uma tradução de expressão getFeature()

Para a compatibilidade com CQL2text, a implementação do servidor `/conformance` deve declarar pelo menos os seguintes dados:
- <http://www.opengis.net/spec/ogcapi-features-3/1.0/conf/filter>
- <http://www.opengis.net/spec/ogcapi-features-3/1.0/conf/features-filter>
- <http://www.opengis.net/spec/cql2/1.0/conf/cql2-text>
- <http://www.opengis.net/spec/cql2/1.0/conf/basic-cql2>

O endpoint `/collections/{collid}/queryables` é requisitado para obter as propriedades consultáveis.

Classes de conformidade adicionais para filtragem avançada incluem os seguintes itens:
- <http://www.opengis.net/spec/cql2/1.0/conf/advanced-comparison-operators>: para IN, BETWEEN, LIKE
- <http://www.opengis.net/spec/cql2/1.0/conf/case-insensitive-comparison>: para ILIKE
- <http://www.opengis.net/spec/cql2/1.0/conf/basic-spatial-operators>: para `intersects(geomcolumn, geomFromWkt('POINT(x y)'))` e `bbox_intersects(geomcolumn, geomFromWkt('WKT LITERAL'))`

Este recurso foi desenvolvido por [Even Rouault](https://github.com/rouault)
### Recurso: Disponibilizar opção para carregar fontes de mosaicos vetoriais a partir de arquivos no Gerenciador de Fonte de Dados
A aba Mosaico Vetorial agora inclui opções para selecionar entre "Serviço" (a abordagem existente baseada em conexões para adicionar mosaicos vetoriais de fontes online) ou "Arquivo" (uma nova opção que permite adicionar diretamente uma fonte de dados usando arquivos de mosaicos vetoriais VTPK ou MBTiles).

![image35](images/entries/d882e2a88732692f8701f27c17fa60c6f376a29e.gif)

Este recurso foi financiado por Landesamt für Vermessung und Geoinformation, Feldkirch, Áustria

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Propriedades adicionais de mosaicos vetoriais controladas pelo usuário
As fontes de dados de mosaico vetorial agora suportam controles definidos pelo usuário para opacidade da camada e modos de mesclagem.

Além disso, adiciona as abas padrão "Fonte" e "Renderização" ao diálogo de propriedades da camada de mosaico vetorial. A aba Renderização contém a visibilidade baseada na escala da camada (assim como para outros tipos de camada), e a aba fonte contém o nome da camada, substituição de SRC e controles de fonte específicos do provedor.

Os widgets de fonte também são para os provedores de mosaicos vetoriais VTPK e MBTiles, permitindo controle sobre o caminho do arquivo vtpk/mbtiles de origem.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Corrigir suporte a camadas quebradas para camadas de mosaicos vetoriais vtpk/mbtile, mostrar arquivos vtpk no navegador
As camadas de mosaicos vetoriais agora expõem todos os itens de API necessários para suportar o tratamento e descoberta de camadas quebradas, tornando seu comportamento consistente com outros tipos de camada. Além disso, ao implementar as APIs modernas de metadados de provedores para o provedor VTPK, garantimos que os arquivos VTPK sejam exibidos no painel de navegação para facilitar a descoberta.

Este recurso foi financiado por Landesamt für Vermessung und Geoinformation, Feldkirch, Áustria

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## QGIS Server
### Recurso: Opções de formato PDF para WMS GetPrint
O parâmetro `FORMAT_OPTIONS` no QGIS Server agora também pode ser usado para passar opções de formato para o formato PDF para o WMS GetPrint. Isso permite maior controle nas solicitações GetPrint ao gerar saídas GeoPDF, tais como configurações de Georreferenciar ou Simplificação de Geometria.

Este recurso foi desenvolvido por [mhugent](https://github.com/mhugent)
### Recurso: Tamanho de cache de capacidades configurável
O tamanho do cache de solicitações GetCapabilities do QGIS Server agora pode ser configurado com o parâmetro `QGIS_SERVER_CAPABILITIES_CACHE_SIZE`, que usa uma entrada inteira especificando o número de solicitações em cache. Um aviso de "Removido documento de capacidades WMS em cache" será registrado quando todos os slots estiverem ocupados e um documento em cache for descartado.

Este recurso foi desenvolvido por [Jürgen Fischer](https://github.com/jef-n)
### Recurso: Adicionar nome de exibição na resposta GetFeatureInfo
Um novo parâmetro `WITH_DISPLAY_NAME` adicionará o nome de exibição na resposta `GetFeatureInfo`, se necessário, de forma semelhante ao parâmetro existente `WITH_MAPTIP`.

Recurso: OGC API - Features: Adicionar paginação completa para a página HTML de itens de coleção

Este recurso foi desenvolvido por [Étienne Trimaille](https://github.com/Gustry)
### Recurso: OGC API - Features: Adicionar paginação completa para a página HTML de itens da coleção
Para tornar a navegação pelas feições mais amigável ao usuário e fornecer mais informações, o seguinte foi implementado e adicionado ao modelo HTML:
- tamanho de página configurável via menu suspenso
- número de itens correspondentes
- número de itens correspondentes
- número de itens retornados
- controles de tamanho de página/paginação também na parte inferior da página

![image36](images/entries/2fc23a3a7f310ae6cc53ae4ff676c5a96eb8c34a.webp)

Este recurso foi desenvolvido por [Björn Hinkeldey](https://github.com/pathmapper)
## Programabilidade
### Recurso: Melhorias na ajuda do console Python
Um comando `?` especial foi adicionado ao console python que exibe uma mensagem de ajuda útil, identifica algumas variáveis-chave e fornece funções auxiliares para melhorar a experiência do desenvolvedor no QGIS Desktop.

As funções auxiliares `_pyqgis` e `_api` aceitarão um parâmetro (uma instância ou classe) e exibirão a página de objeto correspondente da documentação do QGIS ou do Qt.

![image37](images/entries/5eae659a4df942e04095e38fa5256e7c1436ae39.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Executar comandos de shell a partir do console Python
O console Python do QGIS imita o comportamento do IPython para executar comandos do sistema.
- Execute qualquer comando que funcione na linha de comando com a sintaxe `!<cmd>`. O console iniciará um subprocesso e encaminhará sua saída para a saída do console Python.
- Enquanto o subprocesso estiver em execução, a Entrada do console Python muda para o modo STDIN e encaminha o caractere inserido para o processo filho. Isso torna possível enviar confirmação quando o programa filho solicitar.
- Isso fornece fácil acesso a comandos como pip para a instalação e remoção simples de dependências diretamente dentro do contexto do projeto QGIS
- Atribuir o resultado de um comando a uma variável com a sintaxe `var = !cmd`
- Recurso: Ação de reformatação de código para editores de código

![image38](images/entries/6f4da5dd9d63b6c8e0914c4ad4e7e79ccdfea109.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Ação de reformatação de código para editores de código
Uma ação \"formatar código\" foi adicionada ao Editor do console Python, o que permite a formatação automática/impressão formatada (pretty printing) de código em consonância com as capacidades dos editores de código modernos.

As configurações adicionais de configuração para esta ação incluem:
- Formatar ao salvar: se habilitado, a formatação é aplicada logo antes de salvar o script
- Organizar importações: organizar as declarações de importação usando isort
- Comprimento máximo da linha: controla como o formatador quebrará as linhas e controla a régua do editor

As Opções do Formatador permitem selecionar entre as ferramentas de verificação de estilo autopep8 ou black e fornecem as seguintes opções adicionais:
- Nível (somente autopep8): consulte [Nível de agressividade do Autopep8](https://pypi.org/project/autopep8/#more-advanced-usage)
- Normalizar aspas (somente black): substituir todas as aspas simples por aspas duplas, se possível

As operações de organização são fornecidas usando o isort, o que permitirá organizar as declarações de importação em três grupos diferentes:
- importações da biblioteca padrão (re, os, sys, json, \...)
- módulos de terceiros (PyQt5, pandas, dateutil, \...)
- módulos próprios (qgis, processing, \...)

Essas operações facilitarão o desenvolvimento consistente de acordo com as melhores práticas da indústria e melhorarão a qualidade, consistência, legibilidade e eficiência operacional do código (especialmente quando combinadas com sistemas de controle de versão).

![image39](images/entries/4d955fb378b92e625bbfbd84e720d680fecbd063.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: alternar o console Python para a janela principal completa
Adiciona o mesmo botão de alternância às telas do mapa 3D e tabelas de atributos para tornar super fácil alternar o console Python para uma janela principal completa ou voltar para um elemento acoplável.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: reformatar código HTML em editores de código
Os editores que utilizam a classe `QgsCodeEditorHTML` poderão usar a funcionalidade de reformatação de código para formatar (pretty print) dados HTML dentro do QGIS. Observe que essa funcionalidade exigirá que as bibliotecas BeautifulSoup4 ou lxml estejam instaladas no ambiente Python para analisar os dados XML/HTML.

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Correções Importantes
### Recurso: Correções de bugs por Even Rouault (Spatialys)
| Título do bug | Problemas de URL (Github, se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| IDs GeoJSON são fracamente suportados (apenas a leitura de IDs de string é suportada) | [#53214](https://github.com/qgis/QGIS/issues/53214) | Apenas análise - correção de fora do escopo | não relatado - \[cleanup\] QgsOgrFeatureIterator(): remover código (esperamos que!) inútil no caso de string de subconjunto |
| Vazamento de memória em \"Order by\" | [#53198](https://github.com/qgis/QGIS/issues/53198) | [PR #53266](https://github.com/qgis/QGIS/pull/53266) | N/A |
| O navegador está muito lento ao abrir um diretório contendo vários GDB | [#53265](https://github.com/qgis/QGIS/issues/53265) | [PR #53267](https://github.com/qgis/QGIS/pull/53267) | Não compila com armv7 no openSUSE Tumbleweed |
| Adicionar .pgwx como tipos de arquivos world potenciais para png georreferenciado | [#53125](https://github.com/qgis/QGIS/issues/53125) | [GDAL PR 7864](https://github.com/OSGeo/gdal/pull/7864) | N/A - Correção do GDAL |
| Falha na asserção ao filtrar uma camada GeoParquet | [#53301](https://github.com/qgis/QGIS/issues/53301) | [GDAL PR 7882](https://github.com/OSGeo/gdal/pull/7882) | N/A - Correção do GDAL |
| Os parâmetros de URL fornecidos não persistem para a conexão WFS OGC API - Features | [#49154](https://github.com/qgis/QGIS/issues/49154) | tentativa de reproduzir - muito complicado | Domínio de campo criado incorretamente |
| Domínio de campo criado incorretamente | [#52318](https://github.com/qgis/QGIS/issues/52318) | [PR #53314](https://github.com/qgis/QGIS/pull/53314) | [PR #53349](https://github.com/qgis/QGIS/pull/53349) |
| Tempo de abertura mais longo de arquivo GPKG em versões mais recentes | [#53525](https://github.com/qgis/QGIS/issues/53525) | [PR #53566](https://github.com/qgis/QGIS/pull/53566) | A Fazer |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Recurso: Correções de bugs por Sandro Santilli (strk)
| Título do bug | Problemas de URL (Github, se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| Problema com a linha de deslocamento do QGIS exibindo marcas perpendiculares | [#53165](https://github.com/qgis/QGIS/issues/53165) | [PR #53234](https://github.com/qgis/QGIS/pull/53234) | [PR #53308](https://github.com/qgis/QGIS/pull/53308) |
| comportamento estranho do algoritmo de buffer de lado único | [#52795](https://github.com/qgis/QGIS/issues/52795) | [geos PR 912](https://github.com/libgeos/geos/pull/912) | N/A - Correção do GEOS |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Sandro Santilli (strk)](http://strk.kbt.io/)
### Recurso: Correções de bugs por Alessandro Pasotti (itOpen / qcooperative)
| Título do bug | Problemas de URL (Github, se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| A expressão de filtro da legenda tem um contexto incompleto | [#53229](https://github.com/qgis/QGIS/issues/53229) | [PR #53296](https://github.com/qgis/QGIS/pull/53296) | na fila |
| LineString mostrando deslocamento no SRC 3857 ao usar a ferramenta de vértices e \"Recortar feições para a extensão da tela\" está habilitado | [#45200](https://github.com/qgis/QGIS/issues/45200) | [PR #53384](https://github.com/qgis/QGIS/pull/53384) | na fila |
| O Qgis Server WMTS retorna WGS84BoundingBox incorreto para a camada | [#53213](https://github.com/qgis/QGIS/issues/53213) | não é possível reproduzir | Formulário não exibe valores (aleatoriamente) exceto ao acionar o \"Modo de edição\" |
| OGC API Features ignora o cabeçalho \"X-Qgis-Service-Url\" | [#53367](https://github.com/qgis/QGIS/issues/53367) | não será corrigido | O tamanho fixo da legenda não é respeitado ao exportar um layout |
| Aderir a vértices aleatórios após dividir feições | [#53040](https://github.com/qgis/QGIS/issues/53040) | não é possível reproduzir | O posicionamento de etiquetas cartográficas com \"Deslocamento de distância: a partir dos limites do símbolo\" mostra o deslocamento para feições MultiPoint |
| Camadas renderizadas como um grupo parecem ignorar a opção \"Travar Camadas\" no meu compositor de impressão. | [#53379](https://github.com/qgis/QGIS/issues/53379) | [PR #53428](https://github.com/qgis/QGIS/pull/53428) | enfileirado, mas o PR ainda não foi revisado |
| Compositor de Layout de Mapa - Expressão do item de legenda não exibindo corretamente | [#53244](https://github.com/qgis/QGIS/issues/53244) | [PR #53434](https://github.com/qgis/QGIS/pull/53434) | não vale a pena, não é crítico |
| parâmetro de opacidade não se aplica aos rótulos nas requisições GetMap | [#48020](https://github.com/qgis/QGIS/issues/48020) | [PR #53438](https://github.com/qgis/QGIS/pull/53438) | enfileirado, mas o PR ainda não foi revisado |
| A lista em \"Vincular a feições filhas existentes\" não ajuda na seleção das feições filhas corretas | [#53410](https://github.com/qgis/QGIS/issues/53410) | não será corrigido | A aderência de objeto em linhas não funciona para elementos de arco |
| Widgets de formulário de atributos não são desativados quando o estado \"Editável\" é definido por dados e a camada não está no modo de edição | [#53031](https://github.com/qgis/QGIS/issues/53031) | [PR #53506](https://github.com/qgis/QGIS/pull/53506) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Funcionalidade: Correções de bugs por Alex Bruy (LutraConsulting)
| Título do bug | Problemas de URL (Github, se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| \[Expressões\]: falta de ajuda para o operador \"//\" | [#52094](https://github.com/qgis/QGIS/issues/52094) | [PR #53355](https://github.com/qgis/QGIS/pull/53355) | [PR #53396](https://github.com/qgis/QGIS/pull/53396) |
| A reamostragem ou o redimensionamento de uma imagem raster não pode ser encontrado em um item de menu ou na caixa de ferramentas de processamento | [#49208](https://github.com/qgis/QGIS/issues/49208) | [PR #53356](https://github.com/qgis/QGIS/pull/53356) | Erro produzido ao fechar diálogos de algoritmos: RuntimeError: objeto C/C++ envelopado do tipo QgsMapToolCapture foi excluído |
| A exportação do designer de modelos como/execução como Python não capturou a quebra de linha nos comentários do algoritmo | [#50715](https://github.com/qgis/QGIS/issues/50715) | [PR #53358](https://github.com/qgis/QGIS/pull/53358) | [PR #53397](https://github.com/qgis/QGIS/pull/53397) |
| O botão \"Adicionar\" para adicionar camada XYZ através do Gerenciador de Fonte de Dados permanece desativado | [#52622](https://github.com/qgis/QGIS/issues/52622) | [PR #53359](https://github.com/qgis/QGIS/pull/53359) | [PR #53404](https://github.com/qgis/QGIS/pull/53404) |
| A saída do Algoritmo pula para o canto superior esquerdo ao mover | [#51757](https://github.com/qgis/QGIS/issues/51757) | [PR #53363](https://github.com/qgis/QGIS/pull/53363) | [PR #53402](https://github.com/qgis/QGIS/pull/53402) |
| A coluna Nome sempre mostra o apelido em vez do nome do campo no algoritmo de refatorar campos | [#53028](https://github.com/qgis/QGIS/issues/53028) | [PR #53365](https://github.com/qgis/QGIS/pull/53365) | [PR #53407](https://github.com/qgis/QGIS/pull/53407) |
| Conjunto de dados do Sentinel 1 não está funcionando corretamente | [#52694](https://github.com/qgis/QGIS/issues/52694) | Não é um bug, seleção incorreta do formato de dados para geometrias enormes e complexas | Gerar mosaicos XYZ (MBTiles) - erro ao executar |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Alex Bruy (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Função: Correção de bugs por Julien Cabieces
| Título do bug | Problemas de URL (Github, se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| QgsRasterIterator.readNextRasterPart() tem um vazamento de memória | [#53412](https://github.com/qgis/QGIS/issues/53412) | [PR #53444](https://github.com/qgis/QGIS/pull/53444) | [PR #53445](https://github.com/qgis/QGIS/pull/53445) |
| As opções para alguns valores no Processamento não são salvas após fechar a janela | [#53204](https://github.com/qgis/QGIS/issues/53204) | [PR #53458](https://github.com/qgis/QGIS/pull/53458) | não |
| Incapaz de importar camada de visão do PostGIS ou visão materializada, se ela não tiver chave primária | [#52943](https://github.com/qgis/QGIS/issues/52943) | Não é um bug |  |
| Vértices indesejados ao rastrear | [#52935](https://github.com/qgis/QGIS/issues/52935) |  |  |
| O verificador de topologia não destaca todos os erros de sobreposição na tela | [#52903](https://github.com/qgis/QGIS/issues/52903) | [PR #53470](https://github.com/qgis/QGIS/pull/53470) |  |
| Incapaz de inserir o tamanho do intervalo para Intervalo fixo no Renderizador Graduado | [#52356](https://github.com/qgis/QGIS/issues/52356) | [PR #53479](https://github.com/qgis/QGIS/pull/53479) | [PR #53508](https://github.com/qgis/QGIS/pull/53508) |
| Camadas de Mosaico Vetorial não recortam para o quadro do mapa do layout quando a máscara está ativada | [#52347](https://github.com/qgis/QGIS/issues/52347) | Problema upstream do Qt |  |
| Função Dividir feições | [#52145](https://github.com/qgis/QGIS/issues/52145) | [PR #53526](https://github.com/qgis/QGIS/pull/53526) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Julien Cabieces (Oslandia)](https://oslandia.com/)
### Funcionalidade: Correções de bugs por Jean Felder (Oslandia)
| Título do bug | Problemas de URL (Github, se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| O gráfico de perfil apagado é redesenhado após uma camada ser ativada/desativada | [#48117](https://github.com/qgis/QGIS/issues/48117) | [PR #53468](https://github.com/qgis/QGIS/pull/53468) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Jean Felder (Oslandia)](https://oslandia.com/)
### Funcionalidade: Correções de bugs por Jacky Volpes (Oslandia)
| Título do bug | Problemas de URL (Github, se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| A legenda não é atualizada dinamicamente ao usar um atlas | [#53442](https://github.com/qgis/QGIS/issues/53442) | Ainda em andamento (WIP) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Funcionalidade: Correções de bugs por Nyall Dawson (North Road)
| Título do bug | Problemas de URL (Github, se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| Muitas correções para regressões em telas HiDPI após a abordagem melhorada implementada para o 3.32 | Múltiplos | [PR #53556](https://github.com/qgis/QGIS/pull/53556) , [PR #53533](https://github.com/qgis/QGIS/pull/53533) , [PR #53531](https://github.com/qgis/QGIS/pull/53531) | [PR #53517](https://github.com/qgis/QGIS/pull/53517) |
| Implementar suporte adequado para novos formatos de arquivo compactado vsi adicionados no GDAL 3.7 | [PR #53515](https://github.com/qgis/QGIS/pull/53515) | Não aplicável |  |
| Armazenar credenciais atualizadas do Postgres na fonte da camada | [#37632](https://github.com/qgis/QGIS/issues/37632) | [PR #53465](https://github.com/qgis/QGIS/pull/53465) | Não aplicável |
| Limpar conexões de sinal de iface ao descarregar o complemento de processamento | [#53455](https://github.com/qgis/QGIS/issues/53455) | [PR #53461](https://github.com/qgis/QGIS/pull/53461) | Muito arriscado / baixo retorno |
| Evitar o bloqueio da interface do usuário ao fechar a janela Executar SQL | Não relatados | [PR #53448](https://github.com/qgis/QGIS/pull/53448) | Muito arriscado |
| Limpar com segurança arquivos de log vazios do manipulador de falhas do Python | [#50609](https://github.com/qgis/QGIS/issues/50609) | [PR #53417](https://github.com/qgis/QGIS/pull/53417) | Muito arriscado |
| Corrigir uma interrupção ao fechar o QGIS | Não relatados | [PR #53414](https://github.com/qgis/QGIS/pull/53414) | [PR #53418](https://github.com/qgis/QGIS/pull/53418) |
| Corrigir a limpeza dos arquivos de projeto do arquivo compactado antes de tentar limpar/substituir o arquivo compactado | [#53034](https://github.com/qgis/QGIS/issues/53034) | [PR #53400](https://github.com/qgis/QGIS/pull/53400) | Muito arriscado |
| Não abrir conjuntos de dados ao popular diretórios do navegador para determinar o suporte ao descarte de camadas | [#53265](https://github.com/qgis/QGIS/issues/53265) | [PR #53398](https://github.com/qgis/QGIS/pull/53398) | Adiado |
| Corrigir interrupção ao gravar entrada do histórico de processamento | Não relatados | [PR #53394](https://github.com/qgis/QGIS/pull/53394) | Não aplicável |
| Corrigir problema que fazia com que a seleção do SRC fosse ignorada | [#53309](https://github.com/qgis/QGIS/issues/53309) | [PR #53393](https://github.com/qgis/QGIS/pull/53393) | Corrigir ícones de estilo desfocados no diálogo de propriedades do projeto em telas hidpi |
| Corrigir pontos do provedor grass que apontam para documentos de ajuda desatualizados | [#53105](https://github.com/qgis/QGIS/issues/53105) | [PR #53372](https://github.com/qgis/QGIS/pull/53372) | [PR #53375](https://github.com/qgis/QGIS/pull/53375) |
| Corrigir rotação de anotação de texto de ponto e problemas de alinhamento | Não relatados | [PR #53337](https://github.com/qgis/QGIS/pull/53337) | Não aplicável |
| Expandir o intervalo do seletor numérico do índice z para anotações | Não relatados | [PR #53319](https://github.com/qgis/QGIS/pull/53319) | [PR #53326](https://github.com/qgis/QGIS/pull/53326) |
| Corrigir dimensionamento incorreto dos marcadores de fundo de texto em anotações | Não relatados | [PR #53318](https://github.com/qgis/QGIS/pull/53318) | Corrigir interrupção em caminhos inválidos de camada grass |
| Sinalizar pastas remotas do OneDrive como remotas, com caminhos lentos para abrir no Windows | [#51710](https://github.com/qgis/QGIS/issues/51710) | [PR #53315](https://github.com/qgis/QGIS/pull/53315) | Muito arriscado |
| Corrigir interrupção ao criar novos conjuntos de mapas grass quando \"definido\" for pressionado e nenhuma região for selecionada | Não relatados | [PR #53293](https://github.com/qgis/QGIS/pull/53293) | [PR #53311](https://github.com/qgis/QGIS/pull/53311) |
| Corrigir resultados de teste de transformação de coordenadas personalizadas | [#52184](https://github.com/qgis/QGIS/issues/52184) | [PR #53292](https://github.com/qgis/QGIS/pull/53292) | [PR #53353](https://github.com/qgis/QGIS/pull/53353) |
| Não criar bandas alfa para rasters não rotacionados com o sul para cima | [#50879](https://github.com/qgis/QGIS/issues/50879) | [PR #53290](https://github.com/qgis/QGIS/pull/53290) | [PR #53310](https://github.com/qgis/QGIS/pull/53310) |
| Acelerar consideravelmente o navegador quando um grande número de arquivos estiver visível | [#53265](https://github.com/qgis/QGIS/issues/53265) | [PR #53268](https://github.com/qgis/QGIS/pull/53268) | [PR #53299](https://github.com/qgis/QGIS/pull/53299) |
| Passar o uso do renderizador a partir do algoritmo de download de mosaicos vetoriais | [#53183](https://github.com/qgis/QGIS/issues/53183) | [PR #53258](https://github.com/qgis/QGIS/pull/53258) | Não aplicável |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
