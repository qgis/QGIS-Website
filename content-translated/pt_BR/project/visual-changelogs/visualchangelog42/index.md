---
HasBanner: false
draft: false
releaseDate: '2026-07-03'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 4.2
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 4.2{#changelog42 }
<img src="images/projects/b7fa0af07e61fe7036f463d15cbba685c11baae2.png" class="img-responsive img-rounded center-block" />

Data de lançamento: 2026-07-03

O [QGIS](https://qgis.org) (<https://qgis.org>) é o Sistema de Informação Geográfica (SIG) de Área de trabalho (desktop) de Código Aberto mais popular do mundo. Ele é usado por pessoas em todo o mundo para visualizar, editar, analisar e compartilhar dados espaciais. Pode produzir produtos de cartografia de nível profissional e suporta centenas de formatos de dados espaciais. O QGIS é um projeto membro da OSGEO, a Open Source Geospatial Foundation que está democratizando o acesso a plataformas espaciais (<https://osgeo.org>).

Temos o prazer de anunciar o novo lançamento principal do QGIS 4.2, que se baseia na base sólida da atualização da Versão Principal 4.0, que transicionou o núcleo do QGIS para o moderno framework Qt6. Este lançamento também inclui várias otimizações de desempenho e novos recursos introduzidos, incluindo múltiplas melhorias nas capacidades 3D e ferramentas de processamento.

Para um tour rápido por todas as novas funcionalidades introduzidas neste lançamento, você pode assistir ao [vídeo de destaque no YouTube](https://www.youtube.com/watch?v=5X1JKx7CXZY).

[![](https://img.youtube.com/vi/5X1JKx7CXZY/0.jpg)](https://www.youtube.com/watch?v=5X1JKx7CXZY)

O QGIS é um esforço comunitário, e gostaríamos de estender um agradecimento especial aos desenvolvedores, documentadores, testadores e às muitas pessoas que voluntariam seu tempo e esforço (ou financiam outros para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento!

Se você deseja doar tempo, dinheiro ou contribuir de outra forma para tornar o QGIS ainda mais incrível, por favor, visite [QGIS.ORG](https://qgis.org/) e dê uma mão!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras, grandes ou pequenas, para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, visite nossa [página de membros mantenedores](https://qgis.org/en/site/about/sustaining_members.html) para obter mais detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa dos patrocinadores atuais é fornecida abaixo — nosso muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" level="flagship" >}}

[Clique aqui para ver todos os nossos membros mantenedores]({{< ref "/funding/membership/members.md" >}})

O QGIS é um software livre e você não tem nenhuma obrigação de pagar nada para usá-lo — na verdade, queremos encorajar pessoas de todos os lugares a usá-lo, independentemente de seu status financeiro ou social — acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.
## Mudanças Incompatíveis
### Recurso: Mover local de armazenamento de configurações do QGIS4 com migração automatizada do QGIS3
Para evitar a corrupção do arquivo de configuração entre alterações feitas nas configurações do usuário no QGIS3 e no QGIS4 no mesmo sistema, as configurações do QGIS 4 agora estão completamente isoladas em um diretório separado.<br />**OBSERVAÇÃO: Isso afetará scripts de instalação automatizados, gerenciamento de perfil e implantações corporativas.**<br />Na inicialização inicial, o QGIS4 executará uma cópia dos dados do perfil do usuário do caminho existente do QGIS3 e clonará as configurações para um novo caminho do QGIS4. Implantações automatizadas e scripts de gerenciamento de perfil devem ser atualizados para apontar para este novo local. Isso resolve os problemas relatados [\#61636](https://github.com/qgis/QGIS/issues/61636) e [\#60088](https://github.com/qgis/QGIS/issues/60088).<br />Observe que:
- Esta é uma migração ÚNICA
- A migração preserva sem perdas as configurações existentes do PERFIL DE USUÁRIO CARREGADO
- Alterações de perfil subsequentes não serão sincronizadas entre o QGIS3 e o QGIS4

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Interfaçe de usuário
### Recurso: Adicionar menu de camada para carregar e salvar estilos
Isso adiciona as opções **Carregar Estilo...** e **Salvar Estilo...** diretamente ao menu da camada, sob o submenu **Estilos**. Isso fornecerá aos usuários uma maneira rápida de carregar/salvar estilo em uma camada, sem a necessidade de abrir outra interface ou menu.

<img src="images/entries/3649f31a4a1358779fd933bddce5e20161257fd9.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Editar etiquetas de legenda diretamente do Painel Camadas
As etiquetas de itens de legenda (p.ex., para renderizadores categorizados, graduados e baseados em regras) agora podem ser renomeadas diretamente no Painel **Camadas**. Pressionar **F2** em um item de legenda inicia a edição de sua etiqueta.

<img src="images/entries/35e66a67e68cb36039b4407ed01f1efe75c5445d.gif" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
## Simbologia
### Recurso: Adicionar renderizador categorizado para Símbolos 3D
A renderização categorizada e baseada em regras agora está disponível para a Simbologia 3D do QGIS.<br />Ambas as implementações são semelhantes aos renderizadores vetoriais existentes para estilização 2D, para que os usuários tenham controles familiares para cenas 3D, enquanto múltiplas melhorias de API foram aplicadas para suportar este poderoso conjunto de funcionalidades.

<img src="images/entries/c5fb95c208d6bc03a05ac923f019475a50310cb6.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Stadt Frankfurt am Main

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)
### Recurso: Adicionar material baseado fisicamente com suporte a textura
Um novo tipo de material 3D para expor o material baseado fisicamente com suporte completo a mapa de textura foi adicionado.<br />As texturas podem ser especificadas para:
- cor de base
- metalicidade
- rugosidade
- oclusão ambiental

<img src="images/entries/ee3d3005794174302de3f65232c8cace82357987.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar início e fim de distância de aparar à camada de símbolos de linha de Hachuras/Marcadores
Isso estende as capacidades já existentes para linhas simples para camadas de símbolos de linha de hachuras e marcadores.

<img src="images/entries/bb0088d635bc91e52e14fec777c191861410d687" class="img-responsive img-rounded" />

Este recurso foi financiado por Stadt Frankfurt am Main e Oslandia

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
### Recurso: Adicionar controle definido por dados para base de metal rugoso, cor de emissão
Um controle definido por dados para base de metal rugoso e cor de emissão foi adicionado, fechando uma das poucas lacunas de funcionalidade restantes entre os materiais phong legados e o material baseado fisicamente.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Controle definido por dados sobre escala, rotação e deslocamento de textura phong/metal rugoso
Um controle definido por dados foi adicionado para controlar a escala, rotação e deslocamento de textura para polígonos 3D ao usar materiais texturizados de metal rugoso ou phong.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar cor de emissão sólida opcional ao material de metal rugoso
Uma configuração nova (não padrão) de cor de emissão sólida foi adicionada ao material de metal rugoso, juntamente com uma caixa de rotação para controlar também a intensidade da emissão. Na prática, isso permite que os usuários criem materiais que não são afetados pela iluminação da cena.<br />A imagem em anexo mostra uma comparação da iluminação de cena escura sem emissão, emissão amarela em 100% e emissão amarela em 1000% para demonstrar o efeito desta funcionalidade.

<img src="images/entries/260c863c37dddb6f738615df50851b8eb06185bf.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar suporte à opacidade para materiais de metal rugoso
Os materiais de renderização baseados fisicamente agora suportam opacidade, aproximando suas capacidades das capacidades do material phong mais antigo.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar configurações de material 3D ao banco de dados de estilos
O QGIS agora inclui suporte para gerenciar configurações de material 3D no banco de dados de estilos (e diálogo do gerenciador de estilos).<br />Os usuários podem criar predefinições de materiais 3D e gerenciá-los junto com outros objetos de estilo (p.ex., permitindo metadados como tags, favoritos, etc.).

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Permitir a escolha do eixo superior/frontal para símbolos de modelo de ponto 3D
Em vez de sempre assumir que o arquivo de modelo foi criado usando uma convenção de eixo z para cima e y para a frente, expõe configurações para permitir que os usuários definam manualmente os eixos frontal e superior.<br />Isso facilita o uso de arquivos obj aleatórios baixados da internet como símbolos de ponto 3D no QGIS. As soluções alternativas anteriores exigiam a rotação manual do símbolo, mas isso impedia a reutilização de valores de rotação/escala e expressões de dados definidos usados por outros símbolos de ponto 3D.

<img src="images/entries/70b6d2509f1fb98c8a582a95c7abe3d58c22066a.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar itens extras para a camada de símbolo de linha em modelo
Ferramentas agora são fornecidas para criar, mover, rotacionar e excluir novos marcadores/hachuras para a camada de símbolo de linha de marcador/hachura.<br />Esses novos marcadores compartilharão o mesmo estilo que os marcadores originais, o mesmo estado selecionado ou visível.<br />Esta é a implementação da [QEP \#406](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/356).

<img src="images/entries/ab98e9fb9b4fd3111e4329ec44cf60c777761fd6" class="img-responsive img-rounded" />

Este recurso foi financiado por Stadt Frankfurt am Main e Oslandia\*\*

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
## Feições 3D
### Recurso: Gerar iluminação ambiental a partir de skybox
Novos efeitos de iluminação ambiental foram adicionados aos materiais baseados em física quando uma skybox de mapa cúbico está presente. As luzes ambientais são calculadas dinamicamente a partir das texturas da skybox.<br />Esses efeitos usam a aproximação harmônica esférica para a irradiância, evitando a necessidade de texturas de irradiância pré-calculadas e simplificando a experiência do usuário.<br />Isso é ativado apenas quando uma skybox está em uso (não o gradiente fixo) e pode ser desativado, se desejado.

<img src="images/entries/80ed241c2adbea51749cc1d0d5d892ef17f7f6d6.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Suportar instanciação de modelo 3D
O suporte à instanciação foi adicionado para símbolos 3D.<br />Isso introduz uma nova biblioteca, tinyobjloader: https://github.com/tinyobjloader/tinyobjloader<br />qgsobj3dutils (semelhante ao qgsgltf3dutils) é criado, o qual carrega dados OBJ em geometria, lendo e criando material texturizado, se existir.<br />Outras alterações:
- PhongTexturedMaterial agora suporta instanciação implementando setInstancingEnabled() como phong e gooch.
- HighlightMaterial foi reformulado para remover a técnica da chamada do construtor, e também implementa setInstacingEnabled() com flags. Isso também corrige um bug em que anteriormente os modelos 3D não eram destacados na vista 3D quando selecionados em 2D.

"E se você olhar fixamente por muito tempo para um abismo, o abismo também olha para você".

<img src="images/entries/71e571c0902c1d2a576fe09198e69dc0cb7d479f.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Dominik Cindric](https://github.com/ViperMiniQ)
### Recurso: Permitir controle sobre efeitos de gradação de cor de mapas 3D
Novas configurações são expostas para mapeamento de tons, ajuste de exposição e gama para cenas 3D.<br />Uma nova seção "Gradação de Cor" na aba "Efeitos" do mapa 3D permite que os usuários controlem essas opções. Isso permite aos usuários modificar uma cena para ser renderizada de maneira a tornar as cores mais dramáticas e fornecer maior contraste, ou usar efeitos de brilho difuso (bloom) que podem fazer com que a luz emitida muito brilhante seja exibida como luz superesposta em uma cena noturna.

<img src="images/entries/460ceb890c6261ddc51ce3659dde777121d649e5.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Efeitos opcionais de brilho difuso (bloom) de luz
Um novo efeito de brilho difuso (bloom) de luz baseado em física foi adicionado, o qual dá às porções brilhantes do mapa 3D um brilho realista. Isso ajuda essas áreas a realmente parecerem emitir luz, em vez de apenas terem cores brilhantes, e pode ajudar a fazer com que as cenas 3D pareçam muito mais dramáticas.

<img src="images/entries/0c981146a38a83d08ffff1f8c49193662e5cf725.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar anti-aliasing multiamostra (MSAA)
Uma nova configuração global 3D é fornecida para alternar o uso de anti-aliasing multiamostra em mapas 3D.

<img src="images/entries/ca69a2e049f207e2a0a57f5c5d57b3420207605c.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Dominik Cindric](https://github.com/ViperMiniQ)
### Recurso: Adicionar fundo em gradiente à cena 3D
O QGIS agora suporta gradientes configuráveis como efeitos de fundo em vistas de mapas 3D, fornecendo aos usuários um efeito de skybox personalizado eficaz sem texturas.

<img src="images/entries/139a726cacbde4fdffaee78e66c974efbef509c3.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Dominik Cindric](https://github.com/ViperMiniQ)
### Recurso: 3D Tiles: adicionar suporte a instanciação
Foi adicionado suporte para malhas instanciadas em 3D Tiles, permitindo que os usuários exibam eficientemente objetos 3D repetidos, como árvores ou postes de luz, em posições, rotações e escalas variadas. Esta implementação abstrai as diferenças estruturais complexas entre 3D Tiles 1.0 e 1.1 para fornecer uma renderização contínua.
- Suportado em vistas de mapa 2D e 3D.
- As vistas 3D utilizam renderização instanciada por GPU altamente eficiente.
- Suporta 3D Tiles 1.0 usando o formato i3dm.
- Suporta 3D Tiles 1.1 via instanciação de GPU glTF.
- Corrige automaticamente as rotações dos mosaicos para sistemas de coordenadas projetadas.
- Posições quantizadas e rotações codificadas em oct (oct-encoded) continuam sem suporte.
- Os IDs de feição não são lidos nesta implementação.

<img src="images/entries/adb08002b421eee278c571fd52325e7e93251b69.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Natural Resources Canada

Este recurso foi desenvolvido por [Martin Dobias](https://github.com/wonder-sk)
### Recurso: Adicionar mosaico implícito para 3D Tiles
Foi adicionado suporte para mosaicos implícitos conforme especificado no padrão 3D Tiles 1.1. Este recurso melhora a eficiência de carregamento e análise de grandes conjuntos de dados 3D utilizando esquemas de subdivisão estruturados.<br />A lógica é executada através de uma nova classe principal `QgsCesiumImplicitTiling`, e o esquema de subdivisão de árvore quaternária (quadtree) é atualmente suportado (com suporte a árvore octária/octree possível em uma atualização futura).

<img src="images/entries/3031b5c8facbd4e11ddd450b7314d92f9684c083.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Martin Dobias](https://github.com/wonder-sk)
### Recurso: Adicionar diálogo de controles da câmera para controlar a câmera 3D em coordenadas de mapa
Um novo diálogo é fornecido para controlar a câmera olhando para XYZ nas coordenadas SRC do mapa 3D, bem como definir ângulos de inclinação (pitch), direção (heading) e distância do ponto central.<br />O diálogo recebe um botão `Atualização ao vivo` que imita o comportamento do painel Estilização de Camada. Quando definido, as configurações alteradas pelo usuário são refletidas automaticamente no mapa 3D.<br />Isso não afeta os valores atualizados a partir do mapa 3D. Quando um usuário move a câmera, os valores são atualizados em tempo real, independentemente da caixa de seleção `Atualização ao vivo`.

<img src="images/entries/1f896ef8c6f67e8a925e31712a4c543525d8987c.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Dominik Cindric](https://github.com/ViperMiniQ)
### Recurso: Adicionar suporte para mosaicos compostos 3D ("cmpt")
O QGIS agora inclui suporte para a especificação 3D Tiles 1.0 [Composite Tiles](https://github.com/CesiumGS/3d-tiles/blob/main/specification/TileFormats/Composite/README.adoc#tileformats-composite-composite), que combinam vários mosaicos (p.ex., b3dm ou i3dm) em um único arquivo. Esse suporte está incluído para renderização em 2D e 3D.

<img src="images/entries/7196a54d0d5835b1cefa9efd8b4143c67130d5ab.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Martin Dobias](https://github.com/wonder-sk)
### Recurso: Melhorar a configuração "Inverter eixo vertical" da vista de mapa 3D.
A configuração de inversão Y para vistas 3D foi reformulada em uma configuração baseada em QFlag, atribuindo um bit independente para cada cenário de navegação (arrastar em modo de caminhada, mouse capturado em modo de caminhada e modo de terreno).
- As configurações são globalmente editáveis via uma caixa combinada baseada em caixas de seleção.
- A interface C++ para preferências de Y invertido foi atualizada.
- A interface Python permanece compatível via duck-typing.

<img src="images/entries/9ae04d9318d5c9662a84821de7c113ed1f48eb66.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [David Koňařík](https://github.com/dvdkon)
### Recurso: exportação 3D para stl
O QGIS agora suporta a exportação de uma cena 3D no formato [STL](https://en.wikipedia.org/wiki/STL_(file_format)), além da funcionalidade de exportação `OBJ` existente. O formato `STL` é muito mais simples que o `OBJ` e não lida com texturas.

<img src="images/entries/e0e80d41fe495959ba786ad4261a947b766ac321.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Stadt Frankfurt am Main

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)
## Nuvens de pontos
### Recurso: Adicionar parâmetro opcional overview-length ao algoritmo de construção do vpc
Um novo parâmetro opcional `--overview-length` foi adicionado ao algoritmo de construção do VPC

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
### Recurso: Adicionar suporte à leitura para arquivos VPC de múltiplas visões gerais
Em vez de analisar ativos de visão geral pelo seu ID de "visão geral", eles agora são analisados com base em sua função de "visão geral".<br />Os arquivos VPC podem conter várias visões gerais por ativo com IDs arbitrários. Todos os ativos com a função de "visão geral" agora são considerados visões gerais, carregados e renderizados quando afastados o zoom.<br />`QgsPointCloudLayer` e `QgsVirtualPointCloudProvider` agora possuem um método `overviews()` que retorna uma lista de todas as visões gerais, em vez de apenas uma.

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
### Recurso: Adicionar suporte para o formato de nuvem de pontos virtual vpc-em-zip (.vpz)
Arquivos de Nuvem de Pontos Virtual (VPC) podem se tornar bastante grandes, e o formato JSON baseado em ASCII não ajuda muito a manter o tamanho reduzido.<br />Aproveitando o novo suporte do QGIS para ler arquivos `.vpc` remotos, a necessidade de um tamanho de arquivo menor torna-se mais aparente, e o suporte para o formato `.vpz` construído a partir de um `.vpc` compactado foi adicionado (semelhante aos arquivos de projeto QGIS `.qgz` que fornecem um `.qgs` compactado).

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
### Recurso: Adicionar sombreamento de elevação por camada
O QGIS agora suporta sombreamento de elevação por camada especificamente para camadas de nuvem de pontos. Esse recurso fornece controle visual mais refinado, evitando os artefatos de mesclagem e renderização que podem ocorrer quando o sombreamento de elevação global é aplicado em toda a cena do mapa.
- Controlado via GUI estendida na simbologia 2D.
- Ignora completamente os artefatos de sombreamento de elevação global.
- Evita a mesclagem indesejada de elementos de mapa distintos.

<img src="images/entries/41a69a819d5d1446c2bcf2ddfcc4319bdb3b9f39.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Dominik Cindric](https://github.com/ViperMiniQ)
### Recurso: Suportar operadores aritméticos em objetos de cor em expressões
O QGIS agora suporta a modificação de objetos de cor em dados de Nuvem de Pontos diretamente dentro de expressões, usando operações aritméticas básicas. Isso simplifica a manipulação dinâmica de cores dividindo automaticamente a cor em seus componentes base e aplicando a operação matemática a cada canal, eliminando a necessidade de fórmulas complexas de extração de componentes.
- As operações aritméticas aplicam-se diretamente aos canais RGBA subjacentes.
- A multiplicação funciona com a cor em qualquer um dos lados.
- Outras operações exigem a cor à esquerda.
- Esse recurso evita fórmulas complexas de extração de componentes de cor.
- O sombreamento dinâmico baseado em atributos é grandemente simplificado.

Por exemplo:

`@point_color * scale_linear( @NumberOfReturns, 0, 8, 0.5, 1 )`

<img src="images/entries/d215e96ce1bf086ec558dbf3587894a22cc75af1.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Dominik Cindric](https://github.com/ViperMiniQ)
### Recurso: Modificar a cor do renderizador por expressão
Um modificador adicional foi adicionado ao renderizador de nuvem de pontos que torna possível usar expressões para ajustar cores.<br />Todos os atributos de nuvem de pontos podem ser usados na expressão, assim como a cor base do renderizador. Os usuários podem combinar o valor da cor base com outro atributo do ponto, como intensidade, para produzir um resultado melhor para classificação e estilização de pontos.<br />Por exemplo:<br />`@point_color * (@intensity / 65535)`

Este recurso foi desenvolvido por [Dominik Cindric](https://github.com/ViperMiniQ)
## Layouts de Impressão
### Recurso: Adicionar nova funcionalidade de item de gráfico de layout para derivar dados de gráfico e estilização do renderizador da camada vetorial de origem
Novas configurações foram adicionadas aos itens de gráfico de layout:
- uma opção 'gerar categorias a partir da simbologia da camada' para fazer com que o eixo X da série do gráfico corresponda às categorias do renderizador da camada vetorial de origem
- uma opção 'aplicar cores da simbologia da camada' para fazer com que os gráficos renderizados assumam as cores do símbolo associado ao renderizador da camada vetorial

O usuário pode confiar em uma série em branco para *contar* o número de feições correspondentes, ou pode confiar em uma expressão Y personalizada (um campo simples ou uma expressão completa) para obter uma soma personalizada (digamos, o comprimento das linhas, ou um atributo referente a um valor que pode ser somado, etc.)

<img src="images/entries/ba82a958973bddc5c128c2b24c7cd249a81d737c.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Adicionar nova opção para recortar um item de imagem por um item baseado em forma
O QGIS agora oferece a capacidade de recortar um item de imagem de layout por um item do tipo forma.<br />Isso fornece uma maneira fantástica de enquadrar formas legais e mascarar elementos com imagens (seja gerado dinamicamente por um atributo de feição de atlas ou uma fonte de imagem estática).<br />O recorte é habilitado e configurado dentro de uma nova seção do painel de propriedades do item de imagem.

<img src="images/entries/08cbd88117433df3beb02050b1e690886b7ee27b.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Aprimoramento no gerenciamento de camadas de PDF geoespacial
Novas opções foram adicionadas para permitir que exportações de PDF geoespacial sigam a configuração da árvore de camadas do QGIS (grupos, ordem, nomes, visibilidade, camadas de grupo). Isso permite que os usuários preservem a estrutura de camadas, incluindo grupos aninhados, ao exportar para um PDF geoespacial. Essa funcionalidade é suportada em layouts de impressão, mas não em tarefas padrão de renderização de mapas.
- O recurso requer um mapa sem camadas bloqueadas.
- Camadas de projeto visíveis e invisíveis são exportadas.
- Os PDFs renderizam ordens personalizadas mantendo as estruturas de árvore padrão.
- Os atributos de feição são exportados para todas as camadas ou nenhuma.
- Camadas de grupo são suportadas como camadas de mapa únicas.
- Grupos de PDF correspondentes lidam com a visibilidade do item de layout diretamente.
- Grupos de PDF sem correspondência aparecem na parte inferior da árvore.
- Grupos mutuamente exclusivos atualmente não são suportados.

<img src="images/entries/c4c92f09dc1381fac13768b1b52a192c9ed64eb8.png" class="img-responsive img-rounded" />

Este recurso foi financiado pela cidade de Berna

Este recurso foi desenvolvido por [Germap](https://github.com/gacarrillor)
### Recurso: Alterar o comportamento da edição da posição das guias de layout
Anteriormente, a lista de guias no painel **Guias** do layout era reordenada sempre que o valor da posição de uma guia mudava, tornando a edição trabalhosa. Agora, a lista só é reordenada após a conclusão da edição do valor. As guias na tela de layout ainda se movem dinamicamente à medida que o valor muda.

<img src="images/entries/094356e9888560e7c8219f78961d49b95c317543.gif" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
## Expressões
### Feição: Adicionar função de expressão scale_cubic_bezier, manipular interpolação cúbica de Bézier ao converter estilos do MapBox
Complementa as funções existentes scale_linear e scale_exponential e adiciona um novo método de interpolação baseado em cúbica de Bézier. Isso é usado ao converter estilos do MapBox usando o tipo de interpolação "cubic-bezier".

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Feição: Adicionar a função de expressão concat_ws
Concatena todos os argumentos, exceto o primeiro, com separadores. O primeiro parâmetro é usado como separador.<br />Argumentos NULL são ignorados.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Gestão de dados
### Recurso: Adicionar o item de menu "Calculadora de Campo" ao cabeçalho da tabela de atributos
Um novo item de menu "Calculadora de Campo" é fornecido no menu de contexto dos cabeçalhos de coluna na tabela de atributos de uma camada vetorial.<br />A janela da Calculadora de Campo será aberta com a caixa de seleção "Atualizar campo existente" marcada automaticamente e o campo correspondente já selecionado na caixa de combinação.<br />A ação é habilitada apenas em campos editáveis.

<img src="images/entries/8ade61ae18cd9ec8014958f35d175ed4e5d0ed4f.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Patrice Pineault](https://github.com/TurboGraphxBeige)
### Recurso: Adicionar a coluna domínio aos Campos nas propriedades da camada vetorial
Uma nova coluna **Domínio** foi adicionada à aba **Campos** das **Propriedades da Camada** vetorial, mostrando o nome do domínio de campo associado a cada campo. A coluna fica oculta se o provedor de dados não suportar domínios de campo.

<img src="images/entries/1c3f00498dcdc50cfe69639e956828fbc74f0195.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
## Processamento
### Recurso: Mostrar dinamicamente a contagem de feições de etapas filhas conforme o modelo progride
À medida que o modelo é executado através do diálogo do estruturador, o QGIS agora mostrará uma contagem atualizada de feições que fluem através das conexões do modelo. Para conseguir isso, um novo item de "emblema" flexível acoplado às setas foi introduzido.<br />Nota:
- Agora também mostramos saídas que não contam feições nos emblemas das setas; portanto, por exemplo, o valor de saídas numéricas conectadas a outro algoritmo será exibido. (Para evitar uma interface poluída, as strings são truncadas.)
- Os emblemas agora herdam a cor do ponto médio de suas linhas de seta associadas.
- Por motivos de desempenho, as atualizações na contagem de feições são limitadas a ocorrer a cada 100 feições.
- Como nem todos os algoritmos relatam o progresso dinâmico da contagem de feições (por exemplo, os baseados em complementos de terceiros não o fazem, pelo menos até que o autor do complemento utilize a API atualizada para isso), o QGIS sempre atualizará as contagens de feições com suas contagens finais exatas quando todo o modelo terminar de ser executado. Para esses modelos, o usuário verá a contagem da seta ser atualizada de uma só vez no final do modelo, e não à medida que a etapa filha for executada.

<img src="images/entries/e78e514a83f210185705a81bc6e1a8311bc025c0.png" class="img-responsive img-rounded" />

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar um parâmetro de limite de área
A ferramenta de processamento de verificar buracos agora inclui um tamanho de limite que permite aos usuários filtrar os resultados retornados. Se a área do buraco for maior que o limite fornecido, o buraco não é considerado um erro.

Este recurso foi desenvolvido por [Jacky Volpes](https://github.com/Djedouas)
### Recurso: Adicionar suporte para o parâmetro extend to edges do SFCGAL no algoritmo de eixo medial
Com o SFCGAL 2.3, o algoritmo de eixo medial aproximado tem um novo parâmetro `extendToEdges`. Se este parâmetro estiver ativado, os pontos finais do eixo medial são estendidos até a fronteira do polígono de entrada. A mídia em anexo ilustra a diferença entre executar o algoritmo de eixo medial com esta opção definida como falso (vermelho) e verdadeiro (verde), respectivamente.

<img src="images/entries/d1cf8c4c5dd1ef1d172745817db02a6e2628191e.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Stadt Frankfurt am Main

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)
### Recurso: Adicionar processamento em menu ou barra de ferramentas definida pelo usuário
Os usuários agora podem adicionar uma ação de algoritmo de processamento a um menu ou barra de ferramentas definida pelo usuário. Quando acionadas, essas ações abrirão um diálogo para parametrizar e executar o algoritmo de processamento associado.

<img src="images/entries/5ae9ce29dd7d2e8a7b094e3f7c129171af8a6d8f" class="img-responsive img-rounded" />

Este recurso foi financiado por Stadt Frankfurt am Main e Oslandia

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
### Recurso: Algoritmos de subconjunto aleatório portados para C++
Os algoritmos de Processamento Extração aleatória dentro de subconjuntos e Seleção aleatória dentro de subconjuntos foram portados de Python para C++, proporcionando desempenho aprimorado.

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
## Opções de aplicativo e projeto
### Recurso: Projeção topocêntrica
O suporte a SRC topocêntrico foi adicionado ao QGIS, com um novo elemento fornecido para definir o ponto de origem da projeção, o qual é ativado quando os usuários selecionam explicitamente uma opção de SRC topocêntrico a partir do menu de seleção de SRC.

<img src="images/entries/405bc086bd84189e5113544155ac4ef7d85ed836.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Dominik Cindric](https://github.com/ViperMiniQ)
## Sensores
### Recurso: Adicionar suporte para SensorThings 2.0, incluindo as extensões Sensing, Sampling e Relations
O QGIS agora inclui suporte para camadas que utilizam as especificações do SensorThings 2.0, incluindo as novas extensões Sensing, Sampling e Relations.<br />This also exposes these choices for SensorThings 2.0-enabled services. The service version and extensions are determined dynamically when connecting to a service via the browser or data source manager.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Gráficos de Perfil
### Feature: Display elevation profile curve in 3D
O QGIS agora oferece a opção "Mostrar perfil em vistas 3D" no menu de configurações do gráfico de perfil, o que permite a exibição da curva de perfil de elevação em 3D.<br />A curva é obtida a partir do perfil de elevação, e os valores Z são definidos a partir dos valores Z mínimos e máximos calculados dos dados que se ajustam à curva.<br />As faixas elásticas de polígonos e linhas seguem o cursor para exibir sobre qual posição no perfil de elevação o usuário está passando o mouse no momento.

<img src="images/entries/51b9332232c56ecf122b5d6205744c01a2371e42.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Dominik Cindric](https://github.com/ViperMiniQ)
## Navegador
### Feição: Reformular a forma como os serviços REST da ESRI são expostos no navegador
Alterações foram feitas para ajudar a reduzir a poluição visual do conteúdo do serviço REST da ESRI no navegador:
- Os itens duplicados para o mesmo serviço exposto tanto como mapserver (raster) quanto como featureserver (vetorial) agora estão ocultos. Em vez disso, apenas o item de servidor de feição é exibido, e a capacidade de carregar como raster foi movida para o menu de contexto acionado pelo botão direito no item. Isso imita a forma como o ArcPro expõe esses serviços, com a exceção de que ele APENAS permite carregá-los como vetores. Não há capacidade de carregar como raster quando o serviço expõe a capacidade de consulta.
- Não exibimos mais a pseudo-camada "Todas as camadas" para itens de mapserver. Em vez disso, esta funcionalidade foi movida para o menu de contexto do botão direito para o item de serviço de mapa. Isso evita poluir o conteúdo do serviço no navegador com itens pouco usados que não correspondem ao conteúdo real do serviço.

Este recurso foi financiado por République et canton de Genève

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar Atualizar ao item do navegador de nuvem
Um item de menu **Atualizar** foi adicionado ao menu de contexto do item **Nuvem** no navegador, permitindo que os usuários atualizem o item e todos os seus subitens.

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
## Provedores de dados
### Feature: Greatly speed up the FeatureServer provider for map viewing
O QGIS conta com uma abordagem reformulada e significativamente mais eficiente para buscar dados usando o provedor FeatureServer, o que reduz o número de requisições necessárias para buscar um subconjunto das feições dentro de uma determinada extensão de mapa.<br />Observe que o número TOTAL real de requisições para obter TODAS as feições do serviço não muda; portanto, por exemplo, abrir a tabela de atributos resultaria no mesmo número total de requisições.

<img src="images/entries/e3ea1f5568a403cb6c293d963c0b04351df8ea21.png" class="img-responsive img-rounded" />

Este recurso foi financiado por République et canton de Genève

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Habilitar carregamento paralelo de provedores para os provedores AFS e AMS, e algumas correções relacionadas
O QGIS habilitou o carregamento paralelo de provedores para os provedores ArcGIS FeatureServer/MapServer, proporcionando tempos de carregamento de projeto muito mais rápidos quando um projeto contém várias camadas FeatureServer/MapServer.

Este recurso foi financiado por République et canton de Genève

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Suporte a ativos STAC de outros tipos de dados otimizados para nuvem e armazenamentos de blobs
O QGIS adicionou suporte para ativos STAC de outros provedores de armazenamento de objetos em nuvem, incluindo Azure e Google.<br />Isso adicionalmente estende o suporte a outros tipos de dados otimizados para nuvem além do GeoTIFF, como JPEG2000, TileDB, Nuvens de Pontos e outros, desde que sejam publicados com um tipo MIME rotulado como `cloud-optimized` apropriado ou uma declaração de tipo de ativo suportada.

Este recurso foi desenvolvido por [Norman Barker](https://github.com/normanb)
## QGIS Server
### Recurso: Adicionar suporte para os parâmetros WMS das opções HIGHLIGHT_LABELFRAME
Novos parâmetros para serviços WMS permitem a configuração de propriedades de estilo de moldura em rótulos, incluindo:
- `HIGHLIGHT_LABELFRAMEBACKGROUNDCOLOR`
- `HIGHLIGHT_LABELFRAMEOUTLINECOLOR`
- `HIGHLIGHT_LABELFRAMEOUTLINEWIDTH`
- `HIGHLIGHT_LABELFRAMESIZE`

Por exemplo:

`&MAP0:HIGHLIGHT_LABELFRAMEBACKGROUNDCOLOR=%23FF0000`<br />`&MAP0:HIGHLIGHT_LABELFRAMEOUTLINECOLOR=%230000FF`<br />`&MAP0:HIGHLIGHT_LABELFRAMESIZE=5`<br />`&MAP0:HIGHLIGHT_LABELFRAMEOUTLINEWIDTH=2`

<img src="images/entries/e2ce00c7b18b3fbb012ee8e08e0def43db4959c5.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Sandro Mani](https://github.com/manisandro)
### Recurso: Exportação FlatGeobuf OAPIF mais várias correções
O formato de exportação FlatGeobuf foi adicionado ao serviço QGIS Server OAPIF, implementado em consonância com a [QEP 414](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-414-server-oapif-jsonfg-flatgeobuf.md)

Este recurso foi financiado pelo [grupo de usuários do QGIS da Alemanha (QGIS Anwendergruppe Deutschland e.V.)](https://www.qgis.de/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Programabilidade
### Recurso: Expor a funcionalidade de fronteira côncava de polígonos
O QGIS agora suporta o algoritmo de Fronteira Côncava de Polígonos do GEOS, que foi exposto no PyQGIS.
1. Permite entrada de feições de polígono (e linha) para o algoritmo de Fronteira Côncava por Feição. Anteriormente, um usuário precisava primeiro extrair vértices do polígono para calcular a fronteira côncava a partir dos pontos, mas essa abordagem ignora o interior do polígono.
2. Adiciona um algoritmo dedicado "Preencher lacunas entre polígonos":

Ao contrário do algoritmo padrão de fronteira côncava, uma fronteira côncava de polígonos é um polígono (possivelmente) não convexo contendo todos os polígonos de entrada. A fronteira calculada preenche as lacunas entre os polígonos sem cruzar seus interiores. Ela segue estritamente os limites externos dos polígonos de entrada, permitindo que você preencha lacunas entre eles sem distorcer suas formas originais. É particularmente útil para casos como generalizar grupos de contornos de edifícios, criar polígonos de 'distrito' ao redor de quadras ou remover lacunas e unir conjuntos disjuntos de polígonos.<br />Consulte https://lin-ear-th-inking.blogspot.com/2022/05/concave-hulls-of-polygons.html?m=1 para mais detalhes

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Correções Importantes
### Recurso: Correções de bugs por Even Rouault (Spatialys)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| .ASC ausente na extração de raster | [\#66319](https://github.com/qgis/QGIS/issues/66319) | [PR \#66368](https://github.com/qgis/QGIS/pull/66368) | N/A |
| \[OAPIF\] O zoom aciona o download de dados já carregados | [\#66358](https://github.com/qgis/QGIS/issues/66358) | Não é um bug |  |
| O formato Gdb no QGIS exibirá também .gdbtable .gdbtablex, e não apenas como .gdb | [\#66279](https://github.com/qgis/QGIS/issues/66279) | Não é um bug / não é desejável |  |
| Expor a opção de configuração AZURE_STORAGE_SAS_TOKEN na conexão de armazenamento em nuvem do navegador | [\#66274](https://github.com/qgis/QGIS/issues/66274) | [PR \#14731](https://github.com/OSGeo/gdal/pull/14731) | N/A |
| Filtrar WFS causa falha total ao exibir a camada | [PR \#66373](https://github.com/qgis/QGIS/pull/66373) | [PR \#66373](https://github.com/qgis/QGIS/pull/66373) | [PR \#66373](https://github.com/qgis/QGIS/pull/66373) |
| \[OAPIF\]\[servidor\] Paginação não funciona com o formato FlatGeobuf do QGIS Server | [\#66365](https://github.com/qgis/QGIS/issues/66365) | [PR \#66399](https://github.com/qgis/QGIS/pull/66399) | N/A |
| Gml para Gml - A conversão foi bem-sucedida, mas a entrada e a saída não são as mesmas no QGIS | [\#66413](https://github.com/qgis/QGIS/issues/66413) | Não é um bug |  |
| Sem tempo limite (timeout) para camadas vsicurl ao carregar um projeto | [\#66496](https://github.com/qgis/QGIS/issues/66496) | [PR \#66510](https://github.com/qgis/QGIS/pull/66510) | [PR \#66539](https://github.com/qgis/QGIS/pull/66539) |
| Tabela de atributos raster: converter DataHora vazia como string vinda do GDAL para valor NULL | [\#66544](https://github.com/qgis/QGIS/issues/66544) | [PR \#66547](https://github.com/qgis/QGIS/pull/66547) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Even Rouault (Spatialys)](https://www.spatialys.com/en/home/)
### Recurso: Correções de bugs por Denis Rouzaud (OPENGIS.ch)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| QgsSettings + QGIS4.ini + Provedor de Mosaico XYZ = interrupção | [\#66424](https://github.com/qgis/QGIS/issues/66424) | [PR \#66450](https://github.com/qgis/QGIS/pull/66450) | N/A |
| Não é possível carregar camada VT a partir do estilo, apenas a partir do diálogo (funciona no navegador) | não reportado | [PR \#66500](https://github.com/qgis/QGIS/pull/66500) | A Fazer |
| "fix" cada entrada no elemento de referência de relação é exibida em itálico | não reportado | [PR \#66649](https://github.com/qgis/QGIS/pull/66649) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Denis Rouzaud (OPENGIS.ch)](http://opengis.ch/)
### Recurso: Correções de erros por Alessandro Pasotti (QCooperative)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| \[OAPIF\] QGIS Server OGC API é detectado como WFS 1.1 | [\#66362](https://github.com/qgis/QGIS/issues/66362) | [PR \#66369](https://github.com/qgis/QGIS/pull/66369) | N/A |
| \[OAPIF\] Alterar o formato da feição não tem efeito | [\#66359](https://github.com/qgis/QGIS/issues/66359) | [PR \#66386](https://github.com/qgis/QGIS/pull/66386) | N/A |
| represent_value não está funcionando | [\#66339](https://github.com/qgis/QGIS/issues/66339) | [PR \#66392](https://github.com/qgis/QGIS/pull/66392) | [PR \#66436](https://github.com/qgis/QGIS/pull/66436) |
| Remover &key=pk dos testes de camadas de memória | [\#66350](https://github.com/qgis/QGIS/issues/66350) | [PR \#66397](https://github.com/qgis/QGIS/pull/66397) | N/A |
| \[servidor\] Corrigir a leitura das configurações de cache de rede a partir do ambiente | [\#59613](https://github.com/qgis/QGIS/issues/59613) | [PR \#66425](https://github.com/qgis/QGIS/pull/66425) | N/A |
| \[postgres\] Corrigir adição de feição json/b bytea em grupo de transações | [\#65323](https://github.com/qgis/QGIS/issues/65323) | [PR \#66478](https://github.com/qgis/QGIS/pull/66478) | N/A |
| Incapaz de carregar estilo do banco de dados da fonte de dados para camadas sem geometria. | [\#66341](https://github.com/qgis/QGIS/issues/66341) | [PR \#66486](https://github.com/qgis/QGIS/pull/66486) | N/A |
| \[expressões\] Corrigir nós do operador IN | [\#66313](https://github.com/qgis/QGIS/issues/66313) | [PR \#66485](https://github.com/qgis/QGIS/pull/66485) | [PR \#66499](https://github.com/qgis/QGIS/pull/66499) |
| Sem tempo limite (timeout) para camadas vsicurl ao carregar um projeto | [\#66496](https://github.com/qgis/QGIS/issues/66496) | Não é possível reproduzir |  |
| Calculadora de campo permitiu operação string \* float e o programa foi interrompido | [\#66507](https://github.com/qgis/QGIS/issues/66507) | [PR \#66508](https://github.com/qgis/QGIS/pull/66508) | N/A |
| Calcular campo inteiro por "id"=@row_number causou interrupção no QGIS na ação de salvar | [\#66268](https://github.com/qgis/QGIS/issues/66268) | [PR \#66508](https://github.com/qgis/QGIS/pull/66508) | N/A |
| Interrupção ao tentar carregar mosaicos vetoriais OpenHistoricalMap | [\#66466](https://github.com/qgis/QGIS/issues/66466) | [PR \#66533](https://github.com/qgis/QGIS/pull/66533) | N/A |
| Expressão de substituição definida por dados em um campo não é avaliada até que qualquer campo no formulário seja editado | [\#66504](https://github.com/qgis/QGIS/issues/66504) | Não é possível reproduzir |  |
| Exportar para PostgreSQL (Conexão Disponível) descarta a tabela de origem | [\#66228](https://github.com/qgis/QGIS/issues/66228) | [PR \#66536](https://github.com/qgis/QGIS/pull/66536) | [PR \#66570](https://github.com/qgis/QGIS/pull/66570) |
| Tipos de dados SpatiaLite não são reconhecidos corretamente ao criar camadas de consulta com SQL | [\#66329](https://github.com/qgis/QGIS/issues/66329) | [PR \#66538](https://github.com/qgis/QGIS/pull/66538) | N/A |
| Editar propriedades de camada de uma camada inválida (fonte quebrada) não está funcionando | [\#66324](https://github.com/qgis/QGIS/issues/66324) | [PR \#66607](https://github.com/qgis/QGIS/pull/66607) | Não recomendado |
| O QGIS tem problemas para renderizar GeometryCollection para Gml, outros visualizadores como o site mygeodata renderizam corretamente | [\#66225](https://github.com/qgis/QGIS/issues/66225) | Duplicata |  |
| 3.44.7-Solothurn sofre interrupção ao criar novo shapefile | [\#66220](https://github.com/qgis/QGIS/issues/66220) | [PR \#66609](https://github.com/qgis/QGIS/pull/66609) | [PR \#66648](https://github.com/qgis/QGIS/pull/66648) |
| Adicionar função inja escape() para escapar valores em HTML | [GHSA-cr49-pm9v-m788](https://github.com/qgis/QGIS/security/advisories/GHSA-cr49-pm9v-m788) | [PR \#66616](https://github.com/qgis/QGIS/pull/66616) | [PR \#66670](https://github.com/qgis/QGIS/pull/66670) |
| Regressão com valores decimais e número negativo no gradiente de cor no painel de estilo da camada | [\#65566](https://github.com/qgis/QGIS/issues/65566) | [PR \#66619](https://github.com/qgis/QGIS/pull/66619) | [PR \#66671](https://github.com/qgis/QGIS/pull/66671) |
| QGIS Server: GetProjectSettings retorna a mensagem de erro "Layer(s) not valid" com duas camadas WMS | [\#65872](https://github.com/qgis/QGIS/issues/65872) | Não é possível reproduzir |  |
| histograma raster não funciona para raster com fator de escala | [\#65920](https://github.com/qgis/QGIS/issues/65920) | [PR \#66640](https://github.com/qgis/QGIS/pull/66640) | A Fazer |
| O flutuador de digitalização avançada não é largo o suficiente para mostrar o valor inteiro | [\#65171](https://github.com/qgis/QGIS/issues/65171) | [PR \#66663](https://github.com/qgis/QGIS/pull/66663) | A Fazer |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Recurso: Correções de bugs por Julien Cabieces (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| Perda de posição de barra de ferramentas personalizada | [\#65862](https://github.com/qgis/QGIS/issues/65862) | [PR \#66483](https://github.com/qgis/QGIS/pull/66483) | N/A |
| Exportar para PDF a partir do layout altera as cores | [\#42935](https://github.com/qgis/QGIS/issues/42935) | Não é um erro (Era um problema da Adobe, na minha opinião) |  |
| Layout vazando para a borda fora da janela do mapa | [\#49638](https://github.com/qgis/QGIS/issues/49638) | Fixado |  |
| Corrigir test_gui_fileuploader instável | Não relatados | [PR \#66543](https://github.com/qgis/QGIS/pull/66543) |  |
| Ações ocultas da barra de ferramentas definida pelo usuário ainda estão visíveis. | Não relatados | [PR \#66620](https://github.com/qgis/QGIS/pull/66620) |  |
| O QGIS nunca deve consultar conexões PostGIS/WMS/WFS/etc., a menos que seja especificamente solicitado | [\#58303](https://github.com/qgis/QGIS/issues/58303) | [PR \#66621](https://github.com/qgis/QGIS/pull/66621) | A Fazer |
| A senha não é removida quando está no final da uri | Não relatados | [PR \#66625](https://github.com/qgis/QGIS/pull/66625) | A Fazer |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Recurso: Correções de erros por Germán Carrillo (OPENGIS.ch)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| Permitir ao QGIS acessar curvas do provedor OGC API | Não relatados | [PR \#66452](https://github.com/qgis/QGIS/pull/66452) | N/A |
| Perfil de elevação - alterar a simbologia da camada causa interrupção no QGIS / Ordem de renderização incorreta dos itens de perfil de elevação após alterar a cor de um item de perfil / Perfil de elevação para de respeitar a ordem das camadas na alteração de propriedades da camada | [\#64952](https://github.com/qgis/QGIS/issues/64952), [\#62677](https://github.com/qgis/QGIS/issues/62677), [\#64806](https://github.com/qgis/QGIS/issues/64806) | [PR \#66360](https://github.com/qgis/QGIS/pull/66360) | N/A |
| QGIS sofre interrupção ao registrar uma fonte de perfil personalizado com 'Sincronizar camadas com o projeto' ativo | [\#65056](https://github.com/qgis/QGIS/issues/65056) | [PR \#66455](https://github.com/qgis/QGIS/pull/66455) | N/A |
| QGIS trava ao abrir a calculadora raster (Meu Qgis está travando ao tentar abrir a calculadora raster) | [\#66327](https://github.com/qgis/QGIS/issues/66327) | Não é possível reproduzir |  |
| Garantir consistência em MultiCurves: não permitir NurbsCurves | Não relatados | [PR \#66676](https://github.com/qgis/QGIS/pull/66676) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Germán Carrillo (OPENGIS.ch)](https://opengis.ch/)
### Recurso: Correções de erros por David Signer (OPENGIS.ch)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| Corrigir field displayString em valores primitivos JSON | Não relatados | [PR \#66575](https://github.com/qgis/QGIS/pull/66575) | N/A |
| Corrigir comportamento incorreto na detecção de elemento de campos JSON | [\#62377](https://github.com/qgis/QGIS/issues/62377) | [PR \#66494](https://github.com/qgis/QGIS/pull/66494) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [David Signer (OPENGIS.ch)](https://opengis.ch/)
### Recurso: Correções de erros por Stefanos Natsis (Lutra Consulting)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| O Windows QGIS 4 instala o complemento com ACL que não inclui SYSTEM ou Administradores | [\#66515](https://github.com/qgis/QGIS/issues/66515) | [PR \#66576](https://github.com/qgis/QGIS/pull/66576) | N/A |
| Interrupção ao clicar em uma camada indisponível no painel Camadas | [\#65913](https://github.com/qgis/QGIS/issues/65913) | [PR \#66578](https://github.com/qgis/QGIS/pull/66578) | A Fazer |
| QGIS server OGC API: Parâmetros de limites e deslocamento ignorados quando o complemento altera parâmetros | [\#65858](https://github.com/qgis/QGIS/issues/65858) | Fixado | [PR \#66480](https://github.com/qgis/QGIS/pull/66480) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Correções de bugs por Loïc Bartoletti (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| Desfazer quebra do QGIS com GDAL \>= 3.13 | [commit ffdb8e3](https://github.com/qgis/QGIS/commit/ffdb8e3b27035478c533f37087505e749cc15b9b) | [PR \#66615](https://github.com/qgis/QGIS/pull/66615) | N/A |
| concat() retorna NULO quando todos os argumentos são NULO: deveria retornar uma string vazia | [\#65808](https://github.com/qgis/QGIS/issues/65808) | [PR \#66618](https://github.com/qgis/QGIS/pull/66618) | A Fazer |
| Remover todas as partes de uma geometria cria uma geometria vazia em vez de NULO | [\#65453](https://github.com/qgis/QGIS/issues/65453) | WIP | A fazer / Não recomendado? |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Loïc Bartoletti (Oslandia)](https://oslandia.com/en/)
### Recurso: Correções de bugs por Alexander Bruy (QCooperative)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| A última série excluída ainda está visível no gráfico | [\#63466](https://github.com/qgis/QGIS/issues/63466) | Não é possível reproduzir |  |
| Desativar "Usar apenas feições que interceptam feições do atlas" para o item de gráfico de layout se nenhum atlas estiver ativado | [\#65612](https://github.com/qgis/QGIS/issues/65612) | [PR \#66283](https://github.com/qgis/QGIS/pull/66283) | N/A |
| Gerenciador BD | [\#59470](https://github.com/qgis/QGIS/issues/59470) | Não é possível reproduzir |  |
| O algoritmo "Gerar imagem de perfil de elevação" não propõe formatos de imagem para o arquivo de saída | [\#64915](https://github.com/qgis/QGIS/issues/64915) | [PR \#66286](https://github.com/qgis/QGIS/pull/66286) | [PR \#66445](https://github.com/qgis/QGIS/pull/66445) |
| Ubuntu 23.04: /usr/lib/qgis/plugins/libplugin_grass8.so lib não carregável | [\#55159](https://github.com/qgis/QGIS/issues/55159) | Não é um erro/feedback |  |
| O resultado retornado de layer_property (layer, 'type') depende do idioma da interface | [\#65009](https://github.com/qgis/QGIS/issues/65009) | [PR \#66300](https://github.com/qgis/QGIS/pull/66300) | [PR \#66446](https://github.com/qgis/QGIS/pull/66446) |
| O flutuador de digitalização avançada não deve permitir a edição de todos os campos | [\#65173](https://github.com/qgis/QGIS/issues/65173) | [PR \#66303](https://github.com/qgis/QGIS/pull/66303) | [PR \#66447](https://github.com/qgis/QGIS/pull/66447) |
| Unir atributos por localização (resumo) contagem retorna Nulo | [\#40108](https://github.com/qgis/QGIS/issues/40108) | [PR \#66322](https://github.com/qgis/QGIS/pull/66322) | [PR \#66448](https://github.com/qgis/QGIS/pull/66448) |
| Portabilidade Qt6: usar size_t para retorno de qHash() | [\#44351](https://github.com/qgis/QGIS/issues/44351) | [PR \#66477](https://github.com/qgis/QGIS/pull/66477) | N/A |
| O seletor de arquivo de origem de imagem não inicia na pasta da biblioteca de símbolos do programa (Windows) | [\#37308](https://github.com/qgis/QGIS/issues/37308) | [PR \#66342](https://github.com/qgis/QGIS/pull/66342) | [PR \#66449](https://github.com/qgis/QGIS/pull/66449) |
| TestQgsProcessingAlgsPt2::exportMeshOnGrid() | [\#48605](https://github.com/qgis/QGIS/issues/48605) | Não é possível reproduzir |  |
| TestQgsProcessingAlgs::convertGpsData() falha | [\#45588](https://github.com/qgis/QGIS/issues/45588) | Não é possível reproduzir/Não é um erro |  |
| gdal:merge parâmetro OPTIONS não mostrado com execAlgorithmDialog | [\#66396](https://github.com/qgis/QGIS/issues/66396) | Não é um bug |  |
| projects/anonymize_saved_projects não parece estar disponível na nova árvore de configurações | [\#65844](https://github.com/qgis/QGIS/issues/65844) | Não é um bug |  |
| erro para nome de arquivo .Shp | [\#62655](https://github.com/qgis/QGIS/issues/62655) | Não é um bug |  |
| Construir nuvem de pontos virtual (VPC): o diálogo adiciona a extensão .las para a saída | [\#61934](https://github.com/qgis/QGIS/issues/61934) | Não é possível reproduzir |  |
| O QGIS afirma ser capaz de abrir todos os arquivos .jpg (no Lubuntu) | [\#60911](https://github.com/qgis/QGIS/issues/60911) | [PR \#66472](https://github.com/qgis/QGIS/pull/66472) |  |
| O QGIS quer abrir todos os arquivos .json, incluindo aqueles não relacionados a quaisquer geodados | [\#61215](https://github.com/qgis/QGIS/issues/61215) | Não é possível reproduzir |  |
| A Matriz de Distância não gera os campos corretos ao usar o tipo de matriz N x T | [\#29165](https://github.com/qgis/QGIS/issues/29165) | [PR \#66101](https://github.com/qgis/QGIS/pull/66101) |  |
| A Matriz de Distância retorna um registro/resultado incorreto ao usar a Matriz de Distância Linear com k=1 | [\#45493](https://github.com/qgis/QGIS/issues/45493) | [PR \#66101](https://github.com/qgis/QGIS/pull/66101) |  |
| Arquivos QLR não associados ao QGIS | [\#56844](https://github.com/qgis/QGIS/issues/56844) | Não é possível reproduzir |  |
| TestQgsDatumTransformDialog falha | [\#48883](https://github.com/qgis/QGIS/issues/48883) | Não é possível reproduzir |  |
| TestProcessingGui::testDatabaseSchemaWrapper() capturou exceção não tratada | [\#48885](https://github.com/qgis/QGIS/issues/48885) | Não é possível reproduzir |  |
| O item de seta do layout possui o marcador inicial na direção incorreta | [\#59078](https://github.com/qgis/QGIS/issues/59078) | [PR \#66558](https://github.com/qgis/QGIS/pull/66558) |  |
| O SRC definido pelo usuário é perdido | [\#57806](https://github.com/qgis/QGIS/issues/57806) | [PR \#66572](https://github.com/qgis/QGIS/pull/66572) |  |
| Ferramentas Raster - Gerar Mosaicos XYZ (Diretório) sempre cria 0 mosaicos | [\#60069](https://github.com/qgis/QGIS/issues/60069) | Não é um bug |  |
| Erro ao contar mosaicos em cada nível em Gerar mosaicos XYZ (Diretório) | [\#62157](https://github.com/qgis/QGIS/issues/62157) | [PR \#66606](https://github.com/qgis/QGIS/pull/66606) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Funcionalidade: Correções de bugs por Nyall Dawson (North Road)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| Corrigir impasse (deadlock) ao renderizar camadas de anotação | Não relatados | [PR \#66712](https://github.com/qgis/QGIS/pull/66712) | [PR \#66742](https://github.com/qgis/QGIS/pull/66742) |
| Corrigir interrupções no QgsFeatureListComboBox se a camada for descarregada | Não relatados | [PR \#66697](https://github.com/qgis/QGIS/pull/66697) | [PR \#66708](https://github.com/qgis/QGIS/pull/66708) |
| Cada entrada no elemento de referência de relação é exibida em itálico | Não relatados | [PR \#66649](https://github.com/qgis/QGIS/pull/66649) | Não apropriado |
| Corrigir elemento com bug de cores de relevo do processamento | Não relatados | [PR \#66602](https://github.com/qgis/QGIS/pull/66602) | Não apropriado |
| Corrigir conversão com perda do QgsImageCache de imagens | Não relatados | [PR \#66585](https://github.com/qgis/QGIS/pull/66585) | Não apropriado |
| Corrigir interrupção ao definir o céu virtual (skybox) 3D para texturas não quadradas | [\#66560](https://github.com/qgis/QGIS/issues/66560) | [PR \#66580](https://github.com/qgis/QGIS/pull/66580) | N/A |
| Corrigir falha intermitente nos testes raster do GRASS | Não relatados | [PR \#66546](https://github.com/qgis/QGIS/pull/66546) | N/A |
| Corrigir problemas de dimensionamento de simbologia em telas hidpi | [\#55349](https://github.com/qgis/QGIS/issues/55349) | [PR \#66531](https://github.com/qgis/QGIS/pull/66531) | Não apropriado |
| Corrigir problemas de dimensionamento de simbologia em telas hidpi | [\#55349](https://github.com/qgis/QGIS/issues/55349) | [PR \#66530](https://github.com/qgis/QGIS/pull/66530) | Não apropriado |
| Corrigir elemento de roda de cores quebrado em dispositivos com proporções de pixels | [\#55349](https://github.com/qgis/QGIS/issues/55349) | [PR \#66529](https://github.com/qgis/QGIS/pull/66529) | Não apropriado |
| Usar o método sem perdas correto para armazenar cores ásperas de metal | Não relatados | [PR \#66521](https://github.com/qgis/QGIS/pull/66521) | N/A |
| Garantir que o selecionador de cores abra integrado para configurações 3D no painel de estilo | Não relatados | [PR \#66520](https://github.com/qgis/QGIS/pull/66520) | Não apropriado |
| Corrigir desalinhamento de caixas de rotação no diálogo de cores | Não relatados | [PR \#66498](https://github.com/qgis/QGIS/pull/66498) | Não apropriado |
| Usar material sem iluminação em vez de material phong quando mais apropriado | Não relatados | [PR \#66490](https://github.com/qgis/QGIS/pull/66490) | Não apropriado |
| Flexibilizar o número máximo de marcas da grade a serem desenhadas | [\#45113](https://github.com/qgis/QGIS/issues/45113) | [PR \#66403](https://github.com/qgis/QGIS/pull/66403) | Não apropriado |
| Corrigir metadados HTML malformados para camadas postgres | Reportado na lista de discussão | [PR \#66402](https://github.com/qgis/QGIS/pull/66402) | N/A - apenas qt 6 |
| Corrigir contagem lenta de feições para camadas filtradas do SQL server | [\#64894](https://github.com/qgis/QGIS/issues/64894) | [PR \#66401](https://github.com/qgis/QGIS/pull/66401) | Não apropriado |
| Corrigir parcialmente tempos de construção lentos do elemento construtor de expressões | Não relatados | [PR \#66385](https://github.com/qgis/QGIS/pull/66385) | Não apropriado |
| Usar a fonte padrão correta para o texto da legenda no símbolo | Relacionado a [\#63431](https://github.com/qgis/QGIS/issues/63431) | [PR \#66384](https://github.com/qgis/QGIS/pull/66384) | Não apropriado |
| Não exibir avisos de fonte ausente para a fonte MS Shell Dlg | [\#63431](https://github.com/qgis/QGIS/issues/63431) | [PR \#66383](https://github.com/qgis/QGIS/pull/66383) | Não apropriado |
| Adicionar operador bool explícito para QgsLayerTreeNode | [\#65755](https://github.com/qgis/QGIS/issues/65755) | [PR \#66381](https://github.com/qgis/QGIS/pull/66381) | Apenas QGIS 4 |
| WMS: Garantir que armazenamos o SRC deduzido nas fontes do provedor/camada | Não relatados | [PR \#66379](https://github.com/qgis/QGIS/pull/66379) | Não apropriado |
| Corrigir quebra de palavra máxima para texto de título/grupo/subgrupo da legenda | [\#66281](https://github.com/qgis/QGIS/issues/66281) | [PR \#66338](https://github.com/qgis/QGIS/pull/66338) |  |
| Corrigir modelo que está totalmente afastado ao abrir o designer de modelos | Não relatados | [PR \#66335](https://github.com/qgis/QGIS/pull/66335) | Apenas QGIS 4 |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
