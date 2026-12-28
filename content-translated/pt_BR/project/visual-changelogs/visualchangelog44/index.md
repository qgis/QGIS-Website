---
HasBanner: false
draft: false
releaseDate: '2026-11-20'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 4.4
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 4.4{#changelog44 }
<img src="images/projects/7a3290539a5412956dd2a6f0a0775190abf5fabe.png" class="img-responsive img-rounded center-block" />

Data de lançamento: 2026-11-20

O [QGIS](https://qgis.org) (<https://qgis.org>) é o Sistema de Informação Geográfica (SIG) de Área de trabalho (desktop) de Código Aberto mais popular do mundo. Ele é usado por pessoas em todo o mundo para visualizar, editar, analisar e compartilhar dados espaciais. Pode produzir produtos de cartografia de nível profissional e suporta centenas de formatos de dados espaciais. O QGIS é um projeto membro da OSGEO, a Open Source Geospatial Foundation que está democratizando o acesso a plataformas espaciais (<https://osgeo.org>).

Temos o prazer de anunciar o novo lançamento principal do QGIS 4.4, que se baseia na base sólida da atualização da Versão Principal 4.0 que transicionou o núcleo do QGIS para o moderno framework Qt6. Este lançamento é o Candidato a Lançamento de Longa Duração (LTR) - o lançamento LTR final ocorrerá após 4 rodadas de correção de bugs para estabilizar este lançamento e torná-lo pronto para mais um ano de suporte estável pela Comunidade QGIS.

Para um tour rápido por todas as novas funcionalidades introduzidas neste lançamento, você pode visualizar o [vídeo de destaques no YouTube](https://www.youtube.com/watch?v=_bGc5CPNpNs).

<div class="tile video mb-3">
  <div class="youtube" data-video-id="_bGc5CPNpNs" style="background-image: url(&quot;https://img.youtube.com/vi/_bGc5CPNpNs/maxresdefault.jpg&quot;);">
    <iframe width="100%" height="100%" src="https://www.youtube.com/embed/_bGc5CPNpNs?autoplay=1" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen="true"></iframe>
  </div>
</div>

O QGIS é um esforço comunitário, e gostaríamos de estender um agradecimento especial aos desenvolvedores, documentadores, testadores e às muitas pessoas que voluntariam seu tempo e esforço (ou financiam outros para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento!

Se você deseja doar tempo, dinheiro ou contribuir de outra forma para tornar o QGIS ainda mais incrível, por favor, visite [QGIS.ORG](https://qgis.org/) e dê uma mão!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras, grandes ou pequenas, para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, visite nossa [página de membros mantenedores](https://qgis.org/en/site/about/sustaining_members.html) para obter mais detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa dos patrocinadores atuais é fornecida abaixo — nosso muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" level="flagship" >}}

[Clique aqui para ver todos os nossos membros mantenedores]({{< ref "/funding/membership/members.md" >}})

O QGIS é um software livre e você não tem nenhuma obrigação de pagar nada para usá-lo — na verdade, queremos encorajar pessoas de todos os lugares a usá-lo, independentemente de seu status financeiro ou social — acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<changelog-filter >}}

{{<changelog-category-start id="category-documentation" >}}
## Documentação
{{<rich-box-start layoutClass="rounded" id="documentation-1" githubLink="https://github.com/qgis/QGIS/pull/67791" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Adicionar um botão de Ajuda à tabela de atributos
A tabela de atributos agora possui um botão de ajuda de contexto!<br /><img src="https://github.com/user-attachments/assets/bb85b8c7-c68c-45b1-b88e-a4dd5d198c50" width="649" height="51" alt="Image" />

Este recurso foi financiado por [Nelen & Schuurmans](https://www.nelen-schuurmans.nl)

Este recurso foi desenvolvido por [Ben](https://github.com/benvanbasten-ns)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-user-interface" >}}
## Interfaçe de usuário
{{<rich-box-start layoutClass="rounded" id="user-interface-1" githubLink="https://github.com/qgis/QGIS/pull/67745" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Desassociar a visibilidade da página de boas-vindas na inicialização do tratamento do projeto na inicialização
A visibilidade da página de boas-vindas na inicialização do aplicativo agora é independente das ações de inicialização de modelo e recarregamento do último projeto.<br /><img src="https://github.com/user-attachments/assets/d54b052c-ac49-4616-88fd-6e695489628e" width="1048" height="1012" alt="image" /><br />Você pode encontrar opções para gerenciar isso no diálogo de configurações.<br /><img src="https://github.com/user-attachments/assets/7cf56256-688c-4777-b18b-cc069328a4bb" width="1876" height="1470" alt="image" />

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-symbology" >}}
## Simbologia
{{<rich-box-start layoutClass="rounded" id="symbology-1" githubLink="https://github.com/qgis/QGIS/pull/67477" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Opção "Preenchimento opaco" no menu de cores
Antes desta alteração, a opção de "preenchimento transparente" estava sempre ativada, mesmo se a cor de preenchimento já estivesse transparente. Com este PR, se a cor for 100% transparente, uma nova opção é colocada no lugar da outra: "preenchimento opaco". Isso permite ativar/desativar rapidamente, o que é mais intuitivo.<br /><img src="https://github.com/user-attachments/assets/67a25f27-b1f2-4333-bf90-b56b1dcea659" width="437" height="305" alt="image" /><br /><img src="https://github.com/user-attachments/assets/83fbea68-bbe1-42b4-8894-d036e9a33a09" width="437" height="305" alt="image" />

Este recurso foi desenvolvido por [Denis Rouzaud](https://github.com/3nids)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="symbology-2" githubLink="https://github.com/qgis/QGIS/pull/67099" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Adicionar caixas de seleção para habilitar ou desabilitar rapidamente uma camada de símbolo
Adiciona uma caixa de seleção ao lado da camada de símbolo para habilitá-la ou desabilitá-la rapidamente, em vez de ter que rolar para baixo para desativá-la.

<img src="images/entries/838842d893a18c4bbdd5a5720e613c013a3800e1.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [O grupo de usuários do QGIS da Suíça](https://www.qgis.ch/fr/)

Este recurso foi desenvolvido por [Celia Buira](https://github.com/CeliaBuira)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-annotations" >}}
## Anotações
{{<rich-box-start layoutClass="rounded" id="annotations-1" githubLink="https://github.com/qgis/QGIS/pull/67101" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Rotação de anotação (parte 3): ferramentas de mapa sensíveis à rotação
Torna as ferramentas de mapa de anotações sensíveis à rotação do item, concluindo o trabalho dividido<br />a partir de \#66610 (após \#67035 e \#67036).<br />`QgsMapToolSelectAnnotation` desenha a banda de seleção e suas alças de mouse<br />rotacionadas junto com o item, e `QgsMapToolModifyAnnotation` posiciona as<br />alças de vértice nos cantos rotacionados e suporta o redimensionamento de um item rotacionado arrastando uma delas. O arrasto mantém o canto oposto fixo na tela e<br />reconstrói os novos limites do item (alinhados aos eixos) a partir da diagonal não rotacionada.<br />Para aplicar tal redimensionamento, uma nova operação de edição `QgsAnnotationItemEditOperationSetItemBounds`<br />é adicionada, já que a operação `MoveNode` existente só pode definir um<br />único canto dos limites não rotacionados, o que não é o que um redimensionamento rotacionado<br />produz.<br />Testes são adicionados para mover um item em uma tela rotacionada, rotacionar um item e<br />redimensionar um item rotacionado.<br />

<img src="images/entries/f32b672f11cfcedd9397c1ebf0e4a8068055277f.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Denis Rouzaud](https://github.com/3nids)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="annotations-2" githubLink="https://github.com/qgis/QGIS/pull/66713" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Suportar alinhamento de texto para tipos de itens de anotação de texto na linha
Permite o posicionamento de texto no final ou no centro da linha para o tipo de item de anotação "texto ao longo da linha".

Este recurso foi financiado por North Road, graças ao SLYR

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-labelling" >}}
## Rótulo
{{<rich-box-start layoutClass="rounded" id="labelling-1" githubLink="https://github.com/qgis/QGIS/pull/67437" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Renderizar etiquetas para feições selecionadas em um estado visível
Ao renderizar etiquetas em um estado selecionado, nós as renderizamos usando um buffer na cor de seleção da camada. Isso deixa imediatamente claro quando uma etiqueta pertence a uma feição selecionada.<br />Isso é especialmente útil quando uma camada está definida para mostrar apenas etiquetas, com o renderizador de símbolo nulo.

<img src="images/entries/bb5336507508e5e07f88a246c1f33682a7b02a34.png" class="img-responsive img-rounded" />

Este recurso foi financiado por LINZ

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="labelling-2" githubLink="https://github.com/qgis/QGIS/pull/66815" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Suportar rotação para etiquetas horizontais de linha
Permite definir o ângulo de rotação para etiquetas quando definido para o modo de posicionamento de linha "horizontal".

Este recurso foi financiado por North Road, graças ao SLYR

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-rendering" >}}
## Renderização
{{<rich-box-start layoutClass="rounded" id="rendering-1" githubLink="https://github.com/qgis/QGIS/pull/67112" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Melhorias no controlador de elevação
Isso torna o elemento de filtro de elevação utilizável sem abrir as propriedades do projeto:<br />o intervalo de elevação pode ser definido diretamente no elemento, ele é preenchido a partir das camadas quando<br />o projeto não define um, e os valores que ele exibe são números redondos.<br /><img src="https://github.com/user-attachments/assets/f0bddbe5-8574-45b1-a803-b0df8d989e1f" width="926" height="665" alt="image" /><br />**Menu de Configurações**<br /><img src="https://github.com/user-attachments/assets/8a75ee0a-6a30-4060-87c7-b14f78a10727" width="695" height="112" alt="image" /><br />O menu de configurações do controlador de elevação agora é um painel único, semelhante ao<br />controlador temporal:
- **Limites**: como no controlador temporal, um botão permite definir os limites de todas as camadas do projeto ou da camada atual.
- **Intervalo**: o valor agora é exibido mesmo se não estiver bloqueado, um botão de bloqueio agora é usado (ou pressionar enter)
- **Inverter direção**.

A entrada *Desativar Filtro de Elevação* permanece.<br />**Valores redondos**
- Limites calculados a partir das camadas são arredondados: `1234.5 - 3456.7` torna-se `1200 - 3500`.
- O controle deslizante ajusta-se a valores redondos durante o arraste, de modo que um controle deslizante de 0 - 1000 se move em etapas de 10.
- O controle deslizante também se ajusta às elevações que são significativas para as camadas do mapa quando uma delas está mais próxima do que o valor redondo, para que uma alça ainda possa ser colocada exatamente em uma superfície de camada.

**Valores iniciais**<br />Quando o projeto não possui seu próprio intervalo de elevação, o controlador começa com o intervalo<br />calculado a partir das camadas da tela, em vez do padrão arbitrário 0 - 100.<br />O intervalo de elevação de uma camada raster agora é calculado a partir das estatísticas de banda de sua<br />superfície de elevação, de modo que as camadas raster contribuem com um intervalo real em vez de nada.<br />**Correções**
- Alguns valores estranhos no controle deslizante quando os limites são definidos após o bloqueio de um intervalo.
- Camadas de tela sem propriedades de elevação são ignoradas, isso remove avisos na barra de mensagens

**API**
- `QgsMathUtils::roundingInterval()` retorna um intervalo redondo que divide um trecho de valor em um determinado número de partes
- `QgsMathUtils::roundedRange()` expande um intervalo para valores redondos.
- `QgsElevationUtils::calculateZRangeForLayers()` calcula o intervalo de elevação de uma lista de camadas
- `QgsElevationControllerWidget::setMapCanvas()` fornece ao elemento a tela a qual pertence. Ele fornece a camada para a entrada "Camada Atual", e suas camadas fornecem os limites iniciais quando o projeto não define nenhum intervalo de elevação.
- `QgsElevationControllerSettingsAction` agora é SIP_SKIP (mas estava dentro de @cond PRIVATE)

Este recurso foi desenvolvido por [Denis Rouzaud](https://github.com/3nids)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="rendering-2" githubLink="https://github.com/qgis/QGIS/pull/67486" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Renderizador de campo vetorial para camadas raster
Com o código de renderização vetorial de malha agora desacoplado das camadas de malha, podemos finalmente introduzir `QgsRasterVectorFieldRenderer`, um renderizador raster que pode desenhar setas, linhas de fluxo, rastros e barbas de vento assim como sua contraparte de camada de malha!<br />Existem dois modos principais para gerar vetores a partir de dados raster:<br />**1. Usar duas bandas distintas para os componentes X e Y dos vetores**<br /><img src="https://github.com/user-attachments/assets/88cc24cf-3791-4515-9fa0-ea343c9b1a05" height="200" alt="image" /><br />**2. Usar uma única banda com direções cardinais codificadas em números inteiros**<br />(veja https://github.com/qgis/QGIS/issues/67108#issuecomment-5340069908)<br />Valores que não correspondem ao esquema de codificação são ignorados.<br /><img src="https://github.com/user-attachments/assets/5706df59-1070-49d2-9483-b7db53935a95" height="200" alt="image" /><br />Uma vez selecionados um modo e as bandas necessárias, o restante da interface do usuário é compartilhado entre o renderizador Raster e de Malha.<br />**Demonstração:**<br />**Setas**<br /><img src="https://github.com/user-attachments/assets/26f9a85d-d7b4-4f1d-9a65-b4fedd230636" height="200" alt="image" /><br />**Barbas de Vento**<br /><img src="https://github.com/user-attachments/assets/881b7a94-cd8d-40fc-b8b5-f3f26ae0d99e" height="200" alt="image" /><br />**Rastros**<br /><img src="https://github.com/user-attachments/assets/13145387-2d88-4961-9b66-cc962843cb98" height="200" alt="image" />

Este recurso foi financiado por [Hans van der Kwast e uma campanha de financiamento coletivo](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-3d-features" >}}
## Feições 3D
{{<rich-box-start layoutClass="rounded" id="3d-features-1" githubLink="https://github.com/qgis/QGIS/pull/66583" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Adicionar tipo de material de cor única, sem iluminação
Este material não interage com luzes na cena, resultando em uma renderização plana de cor única

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="3d-features-2" githubLink="https://github.com/qgis/QGIS/pull/67135" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Adicionar suporte para itens de anotação de imagem em mapas 3D
Estendemos o suporte existente para exibir anotações de marcador e texto como "billboards" 3D. Agora você também pode exibir itens de anotação de imagem como "billboards" 3D.<br />Há uma opção para exibi-los como "billboards" de tamanho fixo independentes de visualização (assim como marcadores e texto), ou como tamanhos corretos em perspectiva (por exemplo, como qualquer outro item 3D no qual você pode aproximar ou afastar o zoom).<br />Os tamanhos dos "billboards" 3D são definidos manualmente, permitindo que o tamanho seja definido para um que faça sentido no mapa 3D (ao contrário de seguir estritamente o tamanho 2D)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="3d-features-3" githubLink="https://github.com/qgis/QGIS/pull/66981" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Elementos de simbologia 3D: simplificar o painel principal e introduzir um painel avançado
Isso implementa as ideias discutidas no [PR 66112](https://github.com/qgis/QGIS/pull/66112):<br />Os antigos elementos de simbologia 3D tinham muita informação e parâmetros. Reduzimos o número de opções exibidas e as movemos para a aba avançada. Isso é alcançado com 3 alterações principais:
- os parâmetros de simbologia 3D agora possuem um botão e menu avançados para alternar para as configurações avançadas
- parâmetros de material: exibimos menos parâmetros por padrão com um novo estilo "compacto" e exibimos todos os parâmetros apenas na aba avançada. Isso é feito para linhas, pontos e polígonos.

**Elemento de pontos**<br /><img src="https://github.com/user-attachments/assets/14f32b39-8b3a-4c89-b127-503d35e9af92" height="200" alt="points" /><br />**Elemento de linhas**<br /><img src="https://github.com/user-attachments/assets/56703ca4-e776-4af2-bab5-ad6a9d19e5c3" height="200" alt="line" /><br />**Elemento de polígonos**<br /><img src="https://github.com/user-attachments/assets/8bc76d99-074c-4d08-a843-a18bff5ab2ff" height="200" alt="polygon" /><br />**painel de material avançado**<br /><img src="https://github.com/user-attachments/assets/5725c506-d63e-4398-86ab-164bf3244905" height="200" alt="polygon-advanced" /><br />**Materiais**<br />**Gooch**<br /><img src="https://github.com/user-attachments/assets/9a9581f6-343f-487f-9800-75dce65fae4f" height="200" alt="gooch" /><br />**Metal**<br /><img src="https://github.com/user-attachments/assets/dde662b5-2bae-4c02-b9fa-7cd0e0ca38be" height="200" alt="metal" /><br />**Textura de metal**<br /><img src="https://github.com/user-attachments/assets/b93bd4ce-b593-419c-9f0d-d60deb67bd9d" height="200" alt="metal texture" /><br />**Phong**<br /><img src="https://github.com/user-attachments/assets/3af9cb27-a06f-493e-9a73-03ff988581ee" height="200" alt="phong" /><br />**Textura Phong**<br /><img src="https://github.com/user-attachments/assets/3823281b-a926-4cf8-8246-e7c303db1ef2" height="200" alt="phong textured" /><br />**Cor única**<br /><img src="https://github.com/user-attachments/assets/4bee6f0f-b67d-42c2-a2ef-3cd79e0c8761" height="200" alt="single color" />

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="3d-features-4" githubLink="https://github.com/qgis/QGIS/pull/66112" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Adicionar suporte para criar simbologia 3D a partir da simbologia 2D
Isso adiciona uma nova entrada "A partir da Simbologia 2D" à caixa de combinação de simbologia 3D. Isso permite criar uma nova simbologia 3D a partir da 2D. Se uma simbologia 3D já existir, ela será substituída por esta nova simbologia 3D. Isso pode ser útil para replicar rapidamente regras/categorias 2D ou ter cores semelhantes entre as representações 2D e 3D.<br />Se o estilo de simbologia 2D atual não tiver um equivalente 3D, a entrada será desativada.<br />Por exemplo, se a simbologia 2D for "Categorizado", ela cria uma simbologia 3D "Categorizado", copia cada categoria e tenta criar símbolos 3D com base na 3D.

Como não há correspondência perfeita entre as propriedades dos símbolos 2D e as propriedades dos símbolos 3D, apenas propriedades simples podem ser copiadas:<br />\| Propriedade 2D \| Equivalente 3D \|<br />\|-------------------\|-------------------------------------------------------------\|<br />\| Cor de preenchimento \| QgsMaterialSettings::setColorsFromBase(fillColor) \|<br />\| Opacidade \| Opacidade \|<br />\| Tamanho do ponto \| Raio da esfera \|<br />\| Tamanho do quadrado \| Tamanho do cubo \|<br />\| Tamanho do triângulo \| Comprimento do cone / topRadius / BottomRadius \|<br />\| Estilos baseados em regras \| Cada regra 2D se torna uma regra 3D com as propriedades mapeadas \|<br />\| estilos categorizados \| Cada categoria 2D se torna uma categoria 3D com as propriedades mapeadas \|<br />**Categorizado**<br /><img src="https://github.com/user-attachments/assets/b9e92da6-e61b-4ac3-ae42-1eac897b27f5" height="200" alt="image" /><br />**Baseado em regras**<br /><img src="https://github.com/user-attachments/assets/ec827505-db52-401d-8b17-ba71d78413b5" height="200" alt="image" /><br />**Símbolo único**<br /><img src="https://github.com/user-attachments/assets/8ee6fe47-3ed1-4932-a316-c19b744fe3a4" height="200" alt="image" />

Este recurso foi financiado por Stadt Frankfurt am Main

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-print-layouts" >}}
## Layouts de Impressão
{{<rich-box-start layoutClass="rounded" id="print-layouts-1" githubLink="https://github.com/qgis/QGIS/pull/67392" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Adicionar controle sobre a posição da unidade da barra de escala do layout
Em vez de forçar as unidades a serem sempre colocadas após a última etiqueta de distância, os usuários agora têm a opção de escolher exatamente onde desejam que elas sejam colocadas.

As opções são:
- Verticalmente centralizado na barra, antes do início da barra
- Verticalmente centralizado na barra, após o término da barra
- Texto centralizado sobre a borda esquerda da barra, acima da barra
- Horizontalmente centralizado na barra, acima da barra
- Texto centralizado sobre a borda direita da barra, acima da barra
- Texto centralizado sobre a borda esquerda da barra, abaixo da barra
- Horizontalmente centralizado na barra, abaixo da barra
- Texto centralizado sobre a borda direita da barra, abaixo da barra
- Colocado antes da primeira etiqueta de distância
- Colocado após a última etiqueta de distância
- Colocado no topo da barra, após a primeira divisão da barra
- Colocado antes de cada etiqueta de distância (como parte do texto da etiqueta de distância)
- Colocado após cada etiqueta de distância (como parte do texto da etiqueta de distância)

Múltiplas opções podem ser selecionadas, permitindo um posicionamento totalmente flexível da etiqueta de unidade.

<img src="images/entries/6550fd668b4b0e152e475a754923f9e3f14d3a95.png" class="img-responsive img-rounded" />

Este recurso foi financiado pelo Grupo de Usuários do QGIS Suíço

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-expressions" >}}
## Expressões
{{<rich-box-start layoutClass="rounded" id="expressions-1" githubLink="https://github.com/qgis/QGIS/pull/66772" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Adicionar argumento de versão para a função de expressão uuid
Por padrão, são criados uuids versão 4. Este novo argumento 'version' permite especificar uma versão de uuid alternativa para criar. Os valores suportados são 4 (padrão atual) e 7.

<img src="images/entries/9b70f25047c670d893e11706c039858845adcfce.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="expressions-2" githubLink="https://github.com/qgis/QGIS/pull/66714" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Adicionar ângulos de deflexão opcionais para estender a função de expressão
Quando especificados, estes desviarão as extensões inicial ou final pelo ângulo especificado em graus no sentido horário.

<img src="images/entries/d23f87740e4c95b474779dac087339923c98e7fe.png" class="img-responsive img-rounded" />

Este recurso foi financiado por North Road, graças ao SLYR

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-digitising" >}}
## Digitalização
{{<rich-box-start layoutClass="rounded" id="digitising-1" githubLink="https://github.com/qgis/QGIS/pull/67028" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Mostrar pré-visualização dinâmica de etiquetas ao editar feições vetoriais
Para camadas vetoriais rotuladas, adiciona uma pré-visualização dinâmica imediata do posicionamento da etiqueta durante a edição de geometrias.<br />Aplica-se às ferramentas de mover, deslocar, girar, dimensionar e simplificar (a ferramenta de vértice virá em seguida).<br />Algumas notas:
- Não há prevenção de colisão de obstáculos ou prevenção de sobreposição realizada durante a exibição disso (para manter o desempenho), portanto, você obterá um posicionamento diferente ao aplicar as edições se outra etiqueta estiver no caminho
- A pré-visualização usa exatamente a mesma lógica de posicionamento que o motor de rotulagem usa, portanto, tudo é exibido como deveria -- modos de posicionamento, espaçamento, repetições, sombras projetadas, etc.
- Você ainda verá o posicionamento atual da etiqueta no fundo (assim como ainda vê a geometria atual da feição)

<img src="images/entries/e556e99c1e7d3b4a28950c2c46cc11e46036a75f.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-data-management" >}}
## Gestão de dados
{{<rich-box-start layoutClass="rounded" id="data-management-1" githubLink="https://github.com/qgis/QGIS/pull/66462" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Suporte a perfis GeoJSON (RFC7946, suporte principal ao JSON-FG JSON-FG-PLUS)
Implementação parcial de https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-414-server-oapif-jsonfg-flatgeobuf.md<br />A exportação GeoJSON agora implementa 4 perfis distintos para:
- Legado: Comportamento padrão do QGIS desde este PR (ou seja, suporta SRC diferente do CRS84)
- RFC7946: GeoJSON em conformidade com RFC7946
- JSON-FG: OGC Features and Geometries JSON Part 1: core http://www.opengis.net/def/profile/OGC/0/jsonfg
- JSON-FG-PLUS: OGC Features and Geometries JSON Part 1: core http://www.opengis.net/def/profile/OGC/0/jsonfg-plus

O comportamento padrão para exportações JSON existentes permanece inalterado, mas novos perfis oferecem a capacidade de exportar geometrias `M` (medidas) e `ZM`<br />Este trabalho é o resultado de um esforço de financiamento coletivo de:<br />QGIS Anwendergruppe Deutschland e.V. (QGIS-DE e.V.)<br />Gis3W<br />QTIBIA<br />Oslandia

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-2" githubLink="https://github.com/qgis/QGIS/pull/66545" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Remover o DB Manager
Em consonância com a [QEP 426](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-426-demote_dbmanager.md), o DB Manager foi substituído por um elemento de barra de mensagem notificando os usuários de que eles devem instalar o complemento de edição comunitária substituto. O complemento foi movido para https://github.com/qgis/db_manager_plugin/tree/main e enviado para o repositório de complementos em [plugins.qgis.org](https://plugins.qgis.org/plugins/db_manager_community).

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-3" githubLink="https://github.com/qgis/QGIS/pull/68110" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Permitir salvar o estilo no banco de dados na importação de camada
Ao importar uma camada para um banco de dados (PostgreSQL, Oracle ou MS SQL Server), uma nova opção permite que o estilo atual da camada seja salvo no banco de dados junto com a camada importada. A API também foi estendida com uma função para salvar o estilo de uma camada como o estilo de outra camada no banco de dados.

<img src="images/entries/9f44122bbbb369acbb0578216c2fddd5cb6c2263.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-4" githubLink="https://github.com/qgis/QGIS/pull/66246" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Indicar campos com um domínio de campo no navegador
No painel **Navegador**, o ícone de um campo que possui um domínio de campo associado a ele agora está sublinhado, facilitando a visualização de quais campos são controlados por domínio.

<img src="images/entries/4eab3a68aa0d45a741845a2f117ccfe4f95b725d.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-5" githubLink="https://github.com/qgis/QGIS/pull/67601" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Descartar visões gerais ao remover um raster PostGIS
Quando uma tabela raster é excluída de um banco de dados PostgreSQL, todas as suas tabelas de visão geral associadas agora são excluídas junto com ela. Se as visões gerais não puderem ser excluídas, toda a operação será revertida para que o raster não fique sem suas visões gerais (ou vice-versa).

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-forms-and-widgets" >}}
## Formulários e Widgets
{{<rich-box-start layoutClass="rounded" id="forms-and-widgets-1" githubLink="https://github.com/qgis/QGIS/pull/67963" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Implementar capacidades de edição do elemento editor QML do formulário de atributos
Historicamente, o elemento editor QML tinha a capacidade de exibir valores impulsionados por expressões. No entanto, ele não tinha a capacidade de modificar a feição que estava sendo editada.<br />Nesta nova versão, a cena do elemento editor QML tem acesso a funcionalidades básicas de formulário de atributos, bem como a capacidade de reagir a alterações, como um currentFormFeature atualizado e o estado editável do formulário de atributos.

<img src="images/entries/809c3ba2ac98fc44d543cf40a5ab0ed119fdea68.png" class="img-responsive img-rounded" />

Este recurso foi financiado pelo [QGIS User Group Switzerland](https://www.qgis.ch/)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="forms-and-widgets-2" githubLink="https://github.com/qgis/QGIS/pull/66839" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Usar o elemento de Enumeração para campos controlados por domínio
Os campos controlados por um domínio de campo de valores codificados agora são configurados automaticamente para usar o elemento **Enumeração** em vez do elemento **Mapa de Valores**. Isso mantém os valores oferecidos na caixa de combinação sincronizados com o que o provedor de dados permite armazenar. Anteriormente, os usuários podiam modificar a configuração do Mapa de Valores sem nenhum aviso, o que podia fazer com que as consolidações falhassem. Além disso, o valor NULL agora pode ser selecionado na caixa de combinação se o campo o permitir.

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-processing" >}}
## Processamento
{{<rich-box-start layoutClass="rounded" id="processing-1" githubLink="https://github.com/qgis/QGIS/pull/67464" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### "Extensões máximas de zoom" opcionais para algoritmos XYZ
Permite que os usuários especifiquem subextensões dos mosaicos para ter maior detalhe (nível de zoom maior), permitindo que mais mosaicos sejam gerados em áreas de maior interesse.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-2" githubLink="https://github.com/qgis/QGIS/pull/67439" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Novo algoritmo para criar um GeoPackage de mosaicos raster XYZ
Semelhante aos algoritmos XYZ mbtiles/diretório existentes, mas oferece suporte à gravação dos mosaicos em um conjunto de dados de mosaicos raster GeoPackage.<br />Também adiciona suporte para geração de conjunto de mosaicos não padrão (ou seja, não web mercator) para os algoritmos de mosaicos GPKG e diretório, permitindo a criação de mosaicos com matrizes de mosaicos personalizadas.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-3" githubLink="https://github.com/qgis/QGIS/pull/67408" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Permitir webp como opção de formato de imagem para algoritmos de geração de mosaicos XYZ
Permite criar mosaicos no formato webp.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-4" githubLink="https://github.com/qgis/QGIS/pull/67407" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Opção para ignorar mosaicos vazios em algoritmos de mosaicos xyz
Corrige https://github.com/qgis/QGIS/issues/35174

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-5" githubLink="https://github.com/qgis/QGIS/pull/67389" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Adicionar portas nativas de 'Channel Network and Drainage Basins' do SAGA
Dois novos algoritmos nativos foram adicionados, que são portas diretas da ferramenta 'Channel Network and Drainage Basins' do SAGA:
- Rede de canais e bacias de drenagem a partir de MDE: uma ferramenta tudo-em-um que requer apenas um MDE como entrada
- 'Rede de canais e bacias de drenagem a partir de múltiplas entradas': uma versão mais eficiente da ferramenta para quando a direção do fluxo e as ordens de Strahler já tiverem sido calculadas.

As saídas são bacias, canais e junções vetoriais.

Este recurso foi financiado por [Hans van der Kwast e uma campanha de financiamento coletivo](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-6" githubLink="https://github.com/qgis/QGIS/pull/67388" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Portar as ferramentas de direção de fluxo D8, conectividade e ordem de Strahler do SAGA para algoritmos de processamento nativos
- Adiciona um algoritmo nativo de "direção de fluxo", que é uma porta direta do cálculo de Direção de Fluxo da ferramenta "Channel Network and Drainage Basins" do SAGA. Ele foi extraído como uma ferramenta autônoma no Processamento para permitir o uso ideal em modelos e fluxos de trabalho do QGIS (em oposição à implementação tudo-em-um no equivalente do SAGA).
- Adiciona um algoritmo nativo de "conectividade de fluxo", que é uma porta direta da parte de Conectividade de Fluxo da ferramenta "Channel Network and Drainage Basins" do SAGA.
- Adicionar dois algoritmos para calcular ordens de fluxo de Strahler a partir de MDEs. Esses algoritmos expõem portas da lógica de cálculo de Strahler da ferramenta "Channel Network and Drainage Basins" do SAGA. Existem duas versões do algoritmo disponíveis:
- "Ordem de Strahler a partir de MDE": a única entrada necessária é um MDE, onde o algoritmo cria internamente uma grade de direção de fluxo
- "Ordem de Strahler a partir de MDE e direção de fluxo": requer tanto o MDE quanto o raster de direção de fluxo pré-calculado. Esta versão é mais eficiente para cenários em que um raster de direção de fluxo já foi calculado.

Todos estes foram extraídos como ferramentas autônomas no Processamento para permitir o uso ideal em modelos e fluxos de trabalho do QGIS (em oposição à implementação tudo-em-um no equivalente do SAGA).

Este recurso foi financiado por [Hans van der Kwast e uma campanha de financiamento coletivo](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-7" githubLink="https://github.com/qgis/QGIS/pull/67352" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Portar a ferramenta de Área a Montante do SAGA para o algoritmo de processamento nativo
Adiciona uma porta nativa da ferramenta "área a montante" do SAGA. Esta é exposta em duas versões diferentes, refinadas para uso no QGIS:
- "Área a montante (a partir do ponto)": possui uma entrada de parâmetro de ponto, permitindo que a área a montante seja calculada para um único ponto
- "Área a montante (a partir da camada)": possui uma entrada de camada de pontos, calculando a área contribuinte a montante combinada para todas as localizações de pontos de destino a partir desta camada

Estes são portados QUASE 1:1 das ferramentas SAGA (adaptadas para desempenho ideal na API QGIS), com exceção do método "Direção de Fluxo Baseada em Gradiente de Declive Máximo Múltiplo". A implementação do SAGA desse método tem um bug que resulta em todas as células de saída tendo um valor 1 ou 100. Isso foi corrigido aqui, fazendo com que este método agora respeite corretamente a matemática do artigo original de Qin et al (2011). (Isso foi descoberto ao pedir para o Gemini validar a qualidade da porta em comparação com o código SAGA original e ao comparar com as versões em PDF originais do artigo. Eu verifiquei manualmente isso em relação ao artigo original e a correção de bug É correta (e resulta em saídas definitivamente mais corretas) -- está cuidadosamente anotada no código-fonte da porta QGIS.) Eu enviei este problema para o SAGA também para que eles possam corrigir (Veja https://sourceforge.net/p/saga-gis/bugs/337/)

Este recurso foi financiado por [Hans van der Kwast e uma campanha de financiamento coletivo](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-8" githubLink="https://github.com/qgis/QGIS/pull/67285" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Ferramentas de interpolação spline de placa fina nativas do SAGA
Estas são uma porta direta da ferramenta de interpolação TPS do SAGA, divididas em dois algoritmos de processamento separados para corresponder melhor ao comportamento do algoritmo do QGIS.<br />O algoritmo "Interpolação por Spline de Placa Fina (global)" é compatível com as configurações padrão da ferramenta SAGA, onde um único<br />spline de placa fina global passando por todos os pontos de entrada simultaneamente é usado para interpolação. Isso é adequado<br />apenas para conjuntos de dados com menores contagens de pontos.<br />O algoritmo "Interpolação por Spline de Placa Fina (local)" é compatível com a configuração da ferramenta SAGA para usar o modo local com uma distância máxima de pesquisa. Um TPS é criado para cada pixel raster individual com base nos pontos mais próximos dentro desta distância de pesquisa. Esta versão é otimizada para uso em conjuntos de dados de pontos muito grandes.

Este recurso foi financiado por [Hans van der Kwast e uma campanha de financiamento coletivo](https://www.qwast-gis.com/l/crowdfunding-native-qgis-tools-for-hydrology/)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-9" githubLink="https://github.com/qgis/QGIS/pull/67117" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### "Preenchimento automático" do designer de modelos
Estendemos a capacidade de arrastar e soltar com um recurso de "preenchimento automático". Ao arrastar, aparece uma caixa de ferramentas contextual que lista apenas os algoritmos e parâmetros compatíveis atuais.<br />Isso torna mais rápido criar modelos, mais fácil e menos sujeito a erros para os usuários.<br />Isso é fortemente inspirado pelo mesmo recurso no editor de nós do Blender e também funciona de forma reversa para selecionar automaticamente os parâmetros de entrada.<br />**Como funciona**<br />Comece a arrastar qualquer soquete e, em vez de conectar a outro soquete, solte em qualquer lugar da tela.<br />Você será solicitado com uma caixa de ferramentas contendo apenas o algoritmo ou parâmetro compatível com o soquete que você estava arrastando.<br />Ao adicionar o algoritmo à tela, ele se conectará ao primeiro soquete apropriado<br />Ao desvincular, o pop-up não aparece.

<img src="images/entries/50b46aecff18c5c50c048a3dd465af2b65e96aa0.png" class="img-responsive img-rounded" />

Este recurso foi financiado pelo [grupo de usuários do QGIS da Suíça](https://www.qgis.ch/fr/)

Este recurso foi desenvolvido por [Celia Buira](https://github.com/CeliaBuira)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-10" githubLink="https://github.com/qgis/QGIS/pull/66851" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Adicionar opções de seleção de perfil ao qgis_process
Agora você pode executar o qgis_process com um perfil de usuário específico, usando as mesmas opções do QGIS Desktop. `--profile name` carrega um perfil nomeado existente e `--profiles-path path` (ou `-S`) aponta para a pasta que contém seu diretório `profiles`. Uma execução agendada ou no lado do servidor pode então usar os complementos, scripts e configurações de Processamento que você configurou no QGIS Desktop, sem alterar o perfil padrão.<br />`qgis_process` sempre usou o perfil de usuário padrão e o caminho dos perfis, de modo que um script, complemento ou configuração de Processamento que vive em outro perfil não pode ser alcançado (#44783).<br />Isso adiciona as opções de linha de comando `--profile <name>` e `--profiles-path <path>` (`-S`) que o QGIS Desktop já expõe:
- `--profile` carrega um perfil nomeado existente da pasta de perfis.
- `--profiles-path` / `-S` define a pasta que contém o diretório `profiles` e tem precedência sobre `QGIS_CUSTOM_CONFIG_PATH`.
- Com apenas `--profiles-path`, o perfil padrão gravado no `profiles.ini` dessa raiz é usado.
- Sem nenhuma opção de perfil, o perfil padrão é carregado através da mesma chamada única `init()`.
- Um `--profile` nomeado que não existe é rejeitado (erro, saída 1) e deve ser criado e configurado primeiro no QGIS Desktop. O perfil padrão é criado sob demanda, portanto, uma execução sem `--profile` não precisa de configuração prévia.

O perfil é resolvido antes de `QgsApplication::init()` e do carregamento do complemento, porque o perfil escolhido decide onde as configurações e os complementos são lidos. O atalho `--help`/`--version` e o analisador principal compartilham o mesmo tratamento de opções, portanto, com um valor válido, uma consulta informativa ainda funciona quando uma opção de perfil vem primeiro, enquanto um valor ausente, vazio ou semelhante a uma opção é sempre um erro (saída 1). Um perfil cuja pasta não pode ser criada, por exemplo, quando o caminho dos perfis não tem permissão de gravação ou é um arquivo regular, falha com o motivo em vez de rodar em um perfil criado pela metade.<br />Isso reutiliza os nomes das opções de linha de comando do Desktop e a semântica de caminho do `QgsUserProfileManager`. Ele não reproduz o restante da inicialização do Desktop: a configuração global `core/profilesPath`, a migração de perfil do QGIS 3 para 4 e a política de seleção interativa são inalteradas e permanecem exclusivos do Desktop.<br />Novos testes executáveis (`test_qgsprocessexecutable_pt3.py`) cobrem a saída de ajuda, descoberta de script local de perfil, isolamento de estado ativado de complemento por perfil, isolamento de caminho de perfil e precedência sobre `QGIS_CUSTOM_CONFIG_PATH`, o perfil padrão configurado, a forma curta `-S`, valores malformados e ausentes, o limite de argumento `--`, a ordenação `--version`/`--help`, rejeição de um perfil nomeado desconhecido sem criar um diretório, criação sob demanda do perfil padrão, saída JSON e caminhos com espaços. Eles foram executados localmente no Linux; os fluxos de trabalho de empacotamento do Windows e macOS são construídos com `ENABLE_TESTS=OFF`, portanto, eles não executam esta suíte.<br />Isso adiciona sinalizadores CLI visíveis ao usuário, portanto, precisará de uma atualização de documentação correspondente.<br />Corrige [\#44783](https://github.com/qgis/QGIS/issues/44783)

<img src="images/entries/cec932b434ad8dfc9bcf1d29c98950cdbcb9a65b.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [秀吉](https://github.com/thc1006)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-11" githubLink="https://github.com/qgis/QGIS/pull/66514" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Expor a funcionalidade GEOS Coverage Cleaner e adicionar um algoritmo de processamento para ela
Expõe o recurso de limpeza de cobertura do GEOS em QgsGeometry e adiciona um novo algoritmo de processamento "Clean coverage" que opera em uma cobertura imperfeita (conjunto de dados de polígonos) e a limpa removendo áreas sobrepostas e fechando pequenas lacunas entre os polígonos para criar uma cobertura topologicamente correta.<br />Requer uma versão do QGIS construída com uma versão do GEOS de pelo menos 3.14.0.<br />Corrige https://github.com/qgis/QGIS/issues/66513.

<img src="images/entries/c368d862da4b53996c70ab2744dc52da1879290a.png" class="img-responsive img-rounded" />

Esta feição foi desenvolvida por [Juho Ervasti](https://github.com/JuhoErvasti)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-application-and-project-options" >}}
## Opções de aplicativo e projeto
{{<rich-box-start layoutClass="rounded" id="application-and-project-options-1" githubLink="https://github.com/qgis/QGIS/pull/67476" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Manipular vários diretórios para modelos de projeto
Agora você pode especificar vários diretórios para modelos de projeto. Isso permite, por exemplo, ter uma equipe com seu próprio conjunto de modelos de projeto, além de alguns modelos vindos de outro diretório centralizado de uma organização.<br />O submenu para criar um projeto a partir de um modelo só estará disponível se houver pelo menos um modelo de projeto em um diretório de modelos.<br />Um botão na barra de ferramentas foi adicionado para ser consistente com o menu.<br />Um novo ícone para modelos de projeto é proposto: <img src="https://github.com/user-attachments/assets/4e371268-1d34-494e-b0b5-c2a340ca76f5" width="33" height="33" alt="image" /><br />A tela de boas-vindas foi adaptada para mostrar os diretórios como seções.

<img src="images/entries/4d462d93f23e7d7db0035cba30ad628ecbf72db2.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [Agence de l'eau Seine Normandie](https://www.eau-seine-normandie.fr/)

Este recurso foi desenvolvido por [Jacky Volpes](https://github.com/Djedouas)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-profile-plots" >}}
## Gráficos de Perfil
{{<rich-box-start layoutClass="rounded" id="profile-plots-1" githubLink="https://github.com/qgis/QGIS/pull/67484" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Modo "Escala fixa" para intervalos de perfil de elevação do layout
O modo anterior em que o usuário definia explicitamente os intervalos de distância e elevação mín/máx agora é rotulado como "Intervalos manuais". Quando a nova opção "Escalas fixas" é selecionada, o usuário pode definir uma escala explícita para o eixo de distância e elevação separadamente.<br />A opção "elevação mínima" ainda está disponível no modo "Escalas fixas", de modo que ainda é possível iniciar o eixo de elevação em um valor mínimo sensível e usar a escala fixa para determinar a elevação máxima para este eixo.<br /><img src="https://github.com/user-attachments/assets/c7bfc858-9080-4d0c-9d6b-ff86f086fbba" width="367" height="174" alt="image" />

Este recurso foi financiado pelo QGIS Swiss User Group

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-qgis-server" >}}
## QGIS Server
{{<rich-box-start layoutClass="rounded" id="qgis-server-1" githubLink="https://github.com/qgis/QGIS/pull/66762" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Expor JSON-FG e tempo para o QGIS Server OAPIF
Expor JSON-FG e JSON-FG-PLUS (e RFC7946) como perfis para OGCAPI para feições.<br />Também expor a dimensão "time" conforme as especificações:<br />https://docs.ogc.org/is/21-045r1/21-045r1.html#time<br />https://docs.ogc.org/is/23-058r2/23-058r2.html#\_primary_temporal_information<br />Este trabalho é o resultado de um esforço de financiamento coletivo de:<br />QGIS Anwendergruppe Deutschland e.V. (QGIS-DE e.V.)<br />Gis3W<br />QTIBIA<br />Oslandia

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="qgis-server-2" githubLink="https://github.com/qgis/QGIS/pull/66495" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### QEP 414 - Várias melhorias, incluindo esquema de feição
Em suporte às implementações dos formatos JSON-FG e FlatGeobuf do QGIS Server OAPIF a partir de [QEP 414](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-414-server-oapif-jsonfg-flatgeobuf.md), as novas alterações na OGC API incluem:
- esquema (incluindo `x-ogc-role`, `format` e `type` para widgets principais)
- referências (de `RelationReference` e `ValueRelation`)
- perfis (para referências)
- suporte completo a SRC em solicitações e respostas (inclui `storageCrs` e `storageCrsCoordinateEpoch` se disponíveis)
- suporte a colunas de geometria extra (Postgres), expostas como WKT (transformadas para o SRC solicitado)
- lista de códigos para enums e `ValueMap`
- novas classes de conformidade

Este recurso foi financiado por [Geogirafe user group / OPENGIS.ch](http://opengis.ch/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="qgis-server-3" githubLink="https://github.com/qgis/QGIS/pull/67343" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Suportar o valor "default" para a dimensão Temporal (Time) no WMS GetCapabilities
O parâmetro `default` faz parte da tag Dimension GetCapabilities. Ele serve para indicar o valor padrão que será usado se uma solicitação GetMap não especificar um valor. Assim como nas camadas vetoriais, você pode escolher se a exibição padrão será o valor mínimo ou máximo, um valor de referência a ser definido ou "todos os valores", que é a situação atual em que nenhum valor padrão é gravado.<br /><img src="https://github.com/user-attachments/assets/d91e42a0-a036-4a5d-b28c-f206f7814780" width="626" height="918" alt="default" /><br />**Detalhe de implementação**<br />Reutilizamos WmsDimensionInfo para grupo porque podemos imaginar posteriormente ter outra configuração de dimensão para grupo e para permanecer consistente com a camada vetorial. No momento, é possível ter apenas uma dimensão "TIME" para grupos.

Este recurso foi financiado por Ressources Naturelles Canada

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-programmability" >}}
## Programabilidade
{{<rich-box-start layoutClass="rounded" id="programmability-1" githubLink="https://github.com/qgis/QGIS/pull/67314" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Portar o algoritmo SAGA 'Raster grid cell index' para a nova API QgsSortedRasterBlockIndex
Cria um índice plano sobre um QgsRasterBlock, ordenado por valores de célula.<br />Baseado no CSG_Grid indexado do SAGA, muito utilizado no kit de ferramentas de análise de terreno do SAGA.<br />Agora inclui uma porta da ferramenta "Grid Cell Index" do SAGA como um algoritmo nativo "Índice de célula de grade raster". Este algoritmo classifica células de grade raster válidas que não são NoData de acordo com seu valor, gerando uma nova grade onde cada célula contém seu índice ordenado baseado em 0 (classificação).

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="programmability-2" githubLink="https://github.com/qgis/QGIS/pull/66910" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Remover subclasses de Processing WidgetWrapper obsoletas
Implementa a Etapa 2 de https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-427-remove-deprecated-processing-gui-api.md.<br />Os complementos que ainda usavam essas subclasses obsoletas precisarão se adaptar à GUI de processamento em C++, conforme detalhado no QEP.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-notable-fixes" >}}
## Correções Importantes
### Correção de bugs por Alessandro Pasotti (QCooperative)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| O ícone da camada temporária na árvore de camadas pode estar ausente no Windows | [\#67531](https://github.com/qgis/QGIS/issues/67531) | [PR \#67532](https://github.com/qgis/QGIS/pull/67532) | [PR \#67556](https://github.com/qgis/QGIS/pull/67556) |
| A tentativa de usar "Definir comentário..." em uma visão postgres no Navegador resulta em um erro | [\#67358](https://github.com/qgis/QGIS/issues/67358) | [PR \#67528](https://github.com/qgis/QGIS/pull/67528) | Não |
| Grupos de transação: após "Salvar edições da camada", as camadas não conseguem mais sair do modo de edição por reversão ("nenhum ponto de salvamento encontrado") | [\#67523](https://github.com/qgis/QGIS/issues/67523) | problema upstream do GDAL [\#15294](https://github.com/OSGeo/gdal/issues/15294) | N/A |
| \[sqlite\]\[gpkg\] Os pontos de salvamento não são removidos após um COMMIT | [\#15294](https://github.com/OSGeo/gdal/issues/15294) |  | N/A |
| \[REGRESSÃO\] O carregamento de banco de dados PostgreSQL é significativamente mais lento no QGIS 4.2 do que no 3.44 no navegador | [\#67454](https://github.com/qgis/QGIS/issues/67454) | [PR \#67585](https://github.com/qgis/QGIS/pull/67585) | N/A |
| As janelas "Definir comentário" do Postgres em Tabelas e Projetos devem quebrar linhas em vez de rolar horizontalmente | [\#67357](https://github.com/qgis/QGIS/issues/67357) | [PR \#67594](https://github.com/qgis/QGIS/pull/67594) | Não vale a pena |
| PostgreSQL: nem todos os estilos vinculados são carregados com a camada | [\#67181](https://github.com/qgis/QGIS/issues/67181) | [PR \#67619](https://github.com/qgis/QGIS/pull/67619) | N/A |
| O caractere de quebra de linha de etiqueta é considerado após a alteração de maiúsculas/minúsculas | [\#67501](https://github.com/qgis/QGIS/issues/67501) | [PR \#67767](https://github.com/qgis/QGIS/pull/67767/) | em andamento |
| A feição rejeitada pelo banco de dados é considerada salva e perdida ao alternar o modo de edição | [\#67474](https://github.com/qgis/QGIS/issues/67474) | [PR \#67792](https://github.com/qgis/QGIS/pull/67792) | A Fazer |
| Provedor GDAL: o raster em um GeoPackage misto raster/vetorial obtém o SRC das camadas vetoriais (ou nenhum) com GDAL \>= 3.12 | [\#67777](https://github.com/qgis/QGIS/issues/67777) | [PR \#67783](https://github.com/qgis/QGIS/pull/67783) | N/A |
| A solicitação WMS GetMap do QGIS Server trava ao exibir camada de polígono invertida com preenchimento de difusão de forma (shapeburst fill) incl. intensidade de desfoque | [\#67142](https://github.com/qgis/QGIS/issues/67142) | Não foi possível reproduzir, fechado |  |
| A feição rejeitada pelo banco de dados é considerada salva e perdida ao alternar o modo de edição | [\#67474](https://github.com/qgis/QGIS/issues/67474) | [PR \#67792](https://github.com/qgis/QGIS/pull/67792) |  |
| A adição de uma nova feição por meio da tabela de atributos em uma camada vazia causa travamento no QGIS | [\#65025](https://github.com/qgis/QGIS/issues/65025) | [PR \#67816](https://github.com/qgis/QGIS/pull/67816) Substituído pela solução de Nyall) |  |
| WMS GetCapabilities falha com "Descompressão falhou" em documentos de capacidades grandes (Qt6 decompressedSafetyCheckThreshold) | [\#66979](https://github.com/qgis/QGIS/issues/66979) | [PR \#67831](https://github.com/qgis/QGIS/pull/67831) | N/A |
| WMS GetCapabilities falha com resposta codificada em gzip (QGIS 4.0 / Qt6) | [\#65418](https://github.com/qgis/QGIS/issues/65418) | [PR \#67854](https://github.com/qgis/QGIS/pull/67854) | N/A |
| Tabela de cores ignorada se existir xml sidecar com uma tabela de atributos em imagens tiff | [\#62579](https://github.com/qgis/QGIS/issues/62579) | [PR \#67875](https://github.com/qgis/QGIS/pull/67875) | N/A |
| WFS GetFeature falha com "Descompressão falhou" em respostas gzip grandes (Qt6 decompressedSafetyCheckThreshold), sem maneira de desativar a verificação para conexões WFS | [\#67970](https://github.com/qgis/QGIS/issues/67970) | [PR \#68010](https://github.com/qgis/QGIS/pull/68010) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Correções de bugs por Julien Cabieces (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| A personalização do QGIS4 não funciona | [\#67530](https://github.com/qgis/QGIS/issues/67530) | [PR \#67544](https://github.com/qgis/QGIS/pull/67544) | N/A |
| A Calculadora raster no 3.44LTR retorna resultados incorretos | [\#67457](https://github.com/qgis/QGIS/issues/67457) | [PR \#67545](https://github.com/qgis/QGIS/pull/67545) | [PR \#67562](https://github.com/qgis/QGIS/pull/67562) |
| A barra de status desaparece se a personalização da IU estiver ativada | [\#67590](https://github.com/qgis/QGIS/issues/67590) | [PR \#67660](https://github.com/qgis/QGIS/pull/67660) | N/A |
| Títulos ausentes para o item de personalização | Não relatados | [PR \#67662](https://github.com/qgis/QGIS/pull/67662) | N/A |
| Os favoritos do usuário não são migrados para o QGIS 4 | [\#67583](https://github.com/qgis/QGIS/issues/67583) | [PR \#67667](https://github.com/qgis/QGIS/pull/67667) | N/A |
| Migração QGIS 3 -> QGIS 4: o QGIS inicia pela primeira vez com a GUI traduzida para o idioma do sistema em vez do idioma personalizado definido | [\#65237](https://github.com/qgis/QGIS/issues/65237) | [PR \#67667](https://github.com/qgis/QGIS/pull/67667) | N/A |
| Migração QGIS 3 -> QGIS 4: os caminhos armazenados dentro de QGIS3.ini não são manipulados corretamente ao serem transferidos para QGIS4.ini | [\#65238](https://github.com/qgis/QGIS/issues/65238) | [PR \#67776](https://github.com/qgis/QGIS/pull/67776) | N/A |
| Migração QGIS 3 -> QGIS 4: ao iniciar o QGIS com as opções --profiles-path e --profile, o arquivo QGIS3.ini não é copiado para QGIS4.ini; em vez disso, um novo QGIS4.ini é criado | [\#65239](https://github.com/qgis/QGIS/issues/65239) | Não será corrigido |  |
| Corrigir o arrastar e soltar (drag'n drop) no diálogo de personalização | [\#67968](https://github.com/qgis/QGIS/issues/67968) | [PR \#67709](https://github.com/qgis/QGIS/pull/67709) | N/A |
| pluginManagerInterface().pluginMetadata() retorna vazio/erro se o Gerenciador de Complementos nunca tiver sido aberto | [\#67291](https://github.com/qgis/QGIS/issues/67291) | [PR \#67785](https://github.com/qgis/QGIS/pull/67785) | [PR \#67985](https://github.com/qgis/QGIS/pull/67985) |
| Adicionar uma variável de layout não define o projeto como modificado (dirty) | [\#67261](https://github.com/qgis/QGIS/issues/67261) | [PR \#67789](https://github.com/qgis/QGIS/pull/67789) | [PR \#68004](https://github.com/qgis/QGIS/pull/68004) |
| Modificar uma substituição definida por dados de um layout não define o projeto como modificado (dirty) | [\#67262](https://github.com/qgis/QGIS/issues/67262) | [PR \#67804](https://github.com/qgis/QGIS/pull/67804) | [PR \#67984](https://github.com/qgis/QGIS/pull/67984) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Correções de bugs por Jean Felder (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| Filtrar feições de uma camada WFS gera um erro no QGIS 4.2 | [\#67715](https://github.com/qgis/QGIS/issues/67715) | [PR \#67813](https://github.com/qgis/QGIS/pull/67813) | N/A |
| Problema de Interpolação TIN com linhas de quebra/estrutura | [\#66429](https://github.com/qgis/QGIS/issues/66429) | [PR \#67815](https://github.com/qgis/QGIS/pull/67815) | N/A |
| Erro de marcador de fonte na janela de Perfil de Elevação | [\#65865](https://github.com/qgis/QGIS/issues/65865) | [PR \#67818](https://github.com/qgis/QGIS/pull/67818) | N/A |
| O exportador DXF grava MTEXT codificado em UTF-8 enquanto declara ANSI_949 quando a codificação CP949 é selecionada | [\#67573](https://github.com/qgis/QGIS/issues/67573) | [PR \#67827](https://github.com/qgis/QGIS/pull/67827) | N/A |
| verificação de nan incorreta em QgsBox3D::isNull | Não relatados | [PR \#67852](https://github.com/qgis/QGIS/pull/67852) | [PR \#67876](https://github.com/qgis/QGIS/pull/67876) |
| Perfil de elevação não reconhece símbolos baseados em regras | [\#56035](https://github.com/qgis/QGIS/issues/56035) | [PR \#67855](https://github.com/qgis/QGIS/pull/67855) | A Fazer |
| Perfil de elevação com MDE raster aparece deslocado | [\#58236](https://github.com/qgis/QGIS/issues/58236) | [PR \#67859](https://github.com/qgis/QGIS/pull/67859) | [PR \#67883](https://github.com/qgis/QGIS/pull/67883) |
| Perfil de Elevação: a configuração de aparência Superfície Contínua não funciona mais com dados vetoriais | [\#64302](https://github.com/qgis/QGIS/issues/64302) | [PR \#67864](https://github.com/qgis/QGIS/pull/67864) | N/A |
| A opção Superfície Contínua não funciona mais no QGIS 3.38.1 | [\#58393](https://github.com/qgis/QGIS/issues/58393) | Não foi possível reproduzir, fechado |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Jean Felder (Oslandia)](https://oslandia.com/en/)
### Correções de bugs por Loïc Bartoletti (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| Corrigir compilação com LazPerf e Spatialindex | não relatado no github, patches do FreeBSD | [PR \#67780](https://github.com/qgis/QGIS/pull/67780) | N/A |
| Corrigir chanfro/arredondamento | [\#67344](https://github.com/qgis/QGIS/issues/67344) | [PR \#67882](https://github.com/qgis/QGIS/pull/67882) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Loïc Bartoletti (Oslandia)](https://oslandia.com/en/)
### Correções de bugs por Germán Carrillo (OPENGIS.ch)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| Adaptar test_core_expression para GEOS 3.15 | Não relatados | [PR \#67592](https://github.com/qgis/QGIS/pull/67592) | N/A |
| GEOS 3.15: A divisão de coleções explode a coleção | [\#67478](https://github.com/qgis/QGIS/issues/67478) | [PR \#67650](https://github.com/qgis/QGIS/pull/67650) | N/A |
| [geos] Corrigir 'ZM' em conversões QGIS-GEOS-QGIS | Não relatados | [PR \#67747](https://github.com/qgis/QGIS/pull/67747) | N/A |
| Perda de valores M ao dividir feições | [\#40796](https://github.com/qgis/QGIS/issues/40796) | [PR \#67798](https://github.com/qgis/QGIS/pull/67798) | N/A |
| A compilação da versão principal (master) falha ao usar a versão de desenvolvimento do GEOS | [\#67886](https://github.com/qgis/QGIS/issues/67886) | [PR \#67926](https://github.com/qgis/QGIS/pull/67926) | N/A |
| Gráfico de pizza não funciona na versão 3.34.9-Prizren | [\#62904](https://github.com/qgis/QGIS/issues/62904) | Não é um bug | N/A |
| Adicionar suporte para geometrias Z/M no cliente WFS | [\#57692](https://github.com/qgis/QGIS/issues/57692) | Já corrigido | N/A |
| Valores M padrão diferentes dependendo da função | [\#27792](https://github.com/qgis/QGIS/issues/27792) | Já corrigido | N/A |
| Perfil de Elevação / QGIS 4: QgsPluginLayer não é exibido se outras camadas estiverem visíveis | [\#66965](https://github.com/qgis/QGIS/issues/66965) | [PR \#67967](https://github.com/qgis/QGIS/pull/67967) | N/A |
| Contar o número de feições que passam pelo modelo | [\#15085](https://github.com/qgis/QGIS/issues/15085) | Já corrigido | N/A |
| Interrupção ao dividir um CurvePolygon no QGIS master | [\#68203](https://github.com/qgis/QGIS/issues/68203) | [PR \#68220](https://github.com/qgis/QGIS/pull/68220) | N/A |
| A mesclagem de CurvedPolygon converte arcos verdadeiros em segmentos no QGIS | [\#60961](https://github.com/qgis/QGIS/issues/60961) | Já corrigido | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Germán Carrillo (OPENGIS.ch)](https://opengis.ch/)
### Correções de bugs por Alexander Bruy (QCooperative)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| A exportação para GeoParquet grava silenciosamente 0 feições: o diálogo Salvar Como define o padrão COMPRESSION_LEVEL (-1) como 0, o que é inválido para o codec SNAPPY padrão (GDAL 3.12) | [\#66822](https://github.com/qgis/QGIS/issues/66822) | Já corrigido |  |
| Erro e maior tempo de execução de qgis:tilesxyzdirectory no QGIS 3.34.15-Prizren 'Prizren' (386f2583a69) | [\#60526](https://github.com/qgis/QGIS/issues/60526) | Já corrigido |  |
| Erro do histograma raster | [\#38298](https://github.com/qgis/QGIS/issues/38298) | Não foi possível reproduzir, fechado |  |
| [Processamento] "Distância ao ponto central mais próximo" (native:distancetonearesthub) falha a menos que ambas as saídas sejam definidas, embora ambas sejam opcionais | [\#67548](https://github.com/qgis/QGIS/issues/67548) | [PR \#67549](https://github.com/qgis/QGIS/pull/67549) | [PR \#67551](https://github.com/qgis/QGIS/pull/67551) |
| O Algoritmo de Fronteira Côncava gera uma saída incorreta | [\#54561](https://github.com/qgis/QGIS/issues/54561) | Já corrigido |  |
| O fuso horário é ignorado ao listar estilos salvos no GeoPackage | Não relatados | [PR \#67554](https://github.com/qgis/QGIS/pull/67554) | [PR \#67579](https://github.com/qgis/QGIS/pull/67579) |
| Estilos duplicados retornados ao listar estilos no geopackage | Não relatados | [PR \#67577](https://github.com/qgis/QGIS/pull/67577) | [PR \#67604](https://github.com/qgis/QGIS/pull/67604) |
| Renderização incorreta da página de ajuda na configuração de opções de criação do GDAL | [\#47433](https://github.com/qgis/QGIS/issues/47433) | [PR \#67588](https://github.com/qgis/QGIS/pull/67588) | N/A |
| a sombra na área do gráfico do histograma raster pode confundir | [\#41113](https://github.com/qgis/QGIS/issues/41113) | [PR \#67614](https://github.com/qgis/QGIS/pull/67614) | N/A |
| O provedor SensorThings lê as configurações do cabeçalho HTTP da seção incorreta | Não relatados | [PR \#67639](https://github.com/qgis/QGIS/pull/67639) | [PR \#67679](https://github.com/qgis/QGIS/pull/67679) |
| Os estilos armazenados dentro de um GeoPackage não são mais encontrados pelo QGIS | [\#58467](https://github.com/qgis/QGIS/issues/58467) | [PR \#67607](https://github.com/qgis/QGIS/pull/67607) | [PR \#67846](https://github.com/qgis/QGIS/pull/67846) |
| Incapaz de analisar o XML de blocos vetoriais gerado no QGIS 3 | [\#65477](https://github.com/qgis/QGIS/issues/65477) | [PR \#67647](https://github.com/qgis/QGIS/pull/67647) | [PR \#67680](https://github.com/qgis/QGIS/pull/67680) |
| A atualização do método mín/máx de banda única raster não atualiza o mín/máx real | [\#26593](https://github.com/qgis/QGIS/issues/26593) | [PR \#67666](https://github.com/qgis/QGIS/pull/67666) | N/A |
| A saída de log de qgis.testing.start_app() está silenciosa desde o QGIS 4.0: QgsMessageLog.messageReceived(message, tag, level) nunca é emitido | [\#67668](https://github.com/qgis/QGIS/issues/67668) | [PR \#67670](https://github.com/qgis/QGIS/pull/67670) | N/A |
| Botões de ferramenta com popups estão ausentes nos menus de estouro | [\#58641](https://github.com/qgis/QGIS/issues/58641) | [PR \#67690](https://github.com/qgis/QGIS/pull/67690) | N/A |
| WCS GetCoverage - Problema com GRIDORIGIN e GRIDOFFSETS com SRC de latitude/longitude (EPSG:4326 e EPSG:4617) | [\#59445](https://github.com/qgis/QGIS/issues/59445) | [PR \#67760](https://github.com/qgis/QGIS/pull/67760) | [PR \#67781](https://github.com/qgis/QGIS/pull/67781) |
| remover QTEST_DISABLE_KEYPAD_NAVIGATION dos testes (corrigir compilação quebrada no Qt 6.12) | Não relatados | [PR \#67763](https://github.com/qgis/QGIS/pull/67763) | N/A |
| Estatísticas zonais só funcionam com shapefiles | [\#46602](https://github.com/qgis/QGIS/issues/46602) | [PR \#67765](https://github.com/qgis/QGIS/pull/67765) | [PR \#67850](https://github.com/qgis/QGIS/pull/67850) |
| Aviso de descontinuação no provedor GPX | Não relatados | [PR \#67782](https://github.com/qgis/QGIS/pull/67782) | N/A |
| Camadas WCS com string de consulta perderão o parâmetro da string de consulta ao chamar o método GetCoverage | [\#52842](https://github.com/qgis/QGIS/issues/52842) | [PR \#67811](https://github.com/qgis/QGIS/pull/67811) | [PR \#67851](https://github.com/qgis/QGIS/pull/67851) |
| Blocos XYZ de arquivos locais não funcionam mais na série 4.X | [\#66518](https://github.com/qgis/QGIS/issues/66518) | [PR \#67879](https://github.com/qgis/QGIS/pull/67879) | N/A |
| Classificação simétrica em símbolos graduados não pode ser desativada | [\#65853](https://github.com/qgis/QGIS/issues/65853) | [PR \#67902](https://github.com/qgis/QGIS/pull/67902) | [PR \#67947](https://github.com/qgis/QGIS/pull/67947) |
| O QGIS não usa TRANSPARENT=FALSE anunciado pelas capacidades do WMS | [\#42951](https://github.com/qgis/QGIS/issues/42951) | Não foi possível reproduzir, fechado |  |
| Gráficos do Layout: Apenas o primeiro gradiente de cores é usado para todas as séries em um gráfico de pizza | [\#67159](https://github.com/qgis/QGIS/issues/67159) | [PR \#67954](https://github.com/qgis/QGIS/pull/67954) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Correções de bugs por Celia Buira (OPENGIS.ch)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| Impedir que várias janelas do designer de modelos sobreponham alterações do modelo | Não relatados | [PR \#68000](https://github.com/qgis/QGIS/pull/68000) |  |
| O recurso Ver Camadas de Saída do designer de modelos não funciona se o índice espacial for aplicado em camada vetorial | [\#67743](https://github.com/qgis/QGIS/issues/67743) | [PR \#68076](https://github.com/qgis/QGIS/pull/68076) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Celia Buira (OPENGIS.ch)](http://opengis.ch/)
### Correções de bugs por Stefanos Natsis (Lutra Consulting)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| Proteger contra escrita fora dos limites em array_insert | Não relatados | [PR \#67888](https://github.com/qgis/QGIS/pull/67888) | N/A |
| Corrigir identificação e destaque de pontos de nuvem de pontos em vistas 3D com SRCs diferentes | Não relatados | [PR \#67990](https://github.com/qgis/QGIS/pull/67990) | Não |
| Garantir que a página do gerenciador de estilos não seja a primeira para camadas de nuvem de pontos | Não relatados | [PR \#67991](https://github.com/qgis/QGIS/pull/67991) | N/A |
| Corrigir rótulos vpc quando o SRC da camada não coincide com o SRC do mapa | Não relatados | [PR \#68009](https://github.com/qgis/QGIS/pull/68009) | Não |
| Corrigir edição de nuvem de pontos quando o SRC da camada e do mapa não coincidem | Não relatados | [PR \#68015](https://github.com/qgis/QGIS/pull/68015) | Não |
| Corrigir estado global de sombreamento do mapa ao iniciar um novo projeto | Não relatados | [PR \#68021](https://github.com/qgis/QGIS/pull/68021) | [PR \#68047](https://github.com/qgis/QGIS/pull/68047) |
| Impossível cancelar o movimento de itens de anotação | [\#66701](https://github.com/qgis/QGIS/issues/66701) | [PR \#68028](https://github.com/qgis/QGIS/pull/68028) | N/A |
| Habilitar navegação por teclado na tela de boas-vindas | [\#64891](https://github.com/qgis/QGIS/issues/64891) | [PR \#68070](https://github.com/qgis/QGIS/pull/68070) | N/A |
| Ocultar tela de boas-vindas quando um novo projeto for clicado | Não relatados | [PR \#68071](https://github.com/qgis/QGIS/pull/68071) | N/A |
| adicionar camada com QgsRasterDataProvider personalizado causa interrupção no QGIS | [\#59284](https://github.com/qgis/QGIS/issues/59284) | [PR \#68101](https://github.com/qgis/QGIS/pull/68101) | Não |
| Árvore de camadas do perfil de elevação: arrastar e soltar camada aparece duas vezes | [\#64957](https://github.com/qgis/QGIS/issues/64957) | [PR \#68104](https://github.com/qgis/QGIS/pull/68104) | Não |
| Corrigir leitura fora dos limites na implementação de levenshtein | Não relatados | [PR \#68130](https://github.com/qgis/QGIS/pull/68130) | [PR \#68199](https://github.com/qgis/QGIS/pull/68199) |
| Página de boas-vindas: Incapaz de abrir um projeto em branco quando o QGIS é iniciado com o projeto recente por padrão | [\#68121](https://github.com/qgis/QGIS/issues/68121) | [PR \#68139](https://github.com/qgis/QGIS/pull/68139) | N/A |
| Falha de assert ao abortar a exclusão de um atributo usado para ordenação | [\#68157](https://github.com/qgis/QGIS/issues/68157) | [PR \#68158](https://github.com/qgis/QGIS/pull/68158) | Não |
| Estilos padrões não disponíveis | [\#68160](https://github.com/qgis/QGIS/issues/68160) | [PR \#68164](https://github.com/qgis/QGIS/pull/68164) | N/A |
| Pré-selecionar http/https/ftp ao adicionar dados usando protocolo | Não relatados | [PR \#68167](https://github.com/qgis/QGIS/pull/68167) | Não |
| Malhas I3S .slpk não funcionam com o QGIS4 | [\#66100](https://github.com/qgis/QGIS/issues/66100) | [PR \#68185](https://github.com/qgis/QGIS/pull/68185) | Não |
| Corrigir renderização de camadas I3S onde i3s-scale_x/y está definido | [\#66100](https://github.com/qgis/QGIS/issues/66100) | [PR \#68187](https://github.com/qgis/QGIS/pull/68187) | Não |
| Corrigir aviso QT para o pai do submenu | Não relatados | [PR \#68188](https://github.com/qgis/QGIS/pull/68188) | Não |
| Filtro de provedor de arquivo de texto delimitado / CVS retorna zero feições quando há um espaço no nome da coluna | [\#68189](https://github.com/qgis/QGIS/issues/68189) | [PR \#68194](https://github.com/qgis/QGIS/pull/68194) | Não |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Correções de bugs por Jan Caha (Lutra Consulting)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| Manipular QgsInterval em expressões para o driver PG | [\#62577](https://github.com/qgis/QGIS/issues/62577) | [PR \#68066](https://github.com/qgis/QGIS/pull/68066) |  |
| Não estimar extensão para TopoGeometry | [\#60593](https://github.com/qgis/QGIS/issues/60593) | [PR \#68057](https://github.com/qgis/QGIS/pull/68057) |  |
| Corrigir tempo de carregamento potencialmente longo para esquemas com projetos QGIS no navegador | [\#66990](https://github.com/qgis/QGIS/issues/66990) | [PR \#68052](https://github.com/qgis/QGIS/pull/68052) |  |
| Problemas no widget de nuvem de pontos de edição 3D | Não relatados | [PR \#68020](https://github.com/qgis/QGIS/pull/68020) |  |
| O algoritmo "Construir nuvem de pontos virtual (VPC)" deve suportar apenas VPC e VPZ | Não relatados | [PR \#68005](https://github.com/qgis/QGIS/pull/68005) |  |
| Contagens de feições do renderizador baseado em regras ELSE | [\#27893](https://github.com/qgis/QGIS/issues/27893) | [PR \#67989](https://github.com/qgis/QGIS/pull/67989) |  |
| Adicionar -cwhere para gdalwarp ao recortar raster usando camada vetorial com filtro de feição | [\#67383](https://github.com/qgis/QGIS/issues/67383) | [PR \#67928](https://github.com/qgis/QGIS/pull/67928) |  |
| gdal_connection_details_from_layer() para fontes GDAL/OGR com prefixo vsi | [\#61144](https://github.com/qgis/QGIS/issues/61144) | [PR \#67823](https://github.com/qgis/QGIS/pull/67823) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Jan Caha (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Correções de bugs por Nyall Dawson (North Road)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem para 3.44 (GitHub) |
| --- | --- | --- | --- |
| Corrigir interrupção na rotulagem | [\#68210](https://github.com/qgis/QGIS/issues/68210) | [PR \#68234](https://github.com/qgis/QGIS/pull/68234) | [PR \#68247](https://github.com/qgis/QGIS/pull/68247) |
| Corrige interrupção ao adicionar campo a tabela vazia através da tabela de atributos |  | [PR \#68146](https://github.com/qgis/QGIS/pull/68146) |  |
| Remover lógica de nome de camada postgres não segura |  | [PR \#68145](https://github.com/qgis/QGIS/pull/68145) |  |
| Corrige interrupção ao colar itens em um novo modelo vazio | [\#68100](https://github.com/qgis/QGIS/issues/68100) | [PR \#68143](https://github.com/qgis/QGIS/pull/68143) |  |
| Corrigir interrupção se o projeto for fechado enquanto o diálogo de nova feição estiver aberto |  | [PR \#68112](https://github.com/qgis/QGIS/pull/68112) |  |
| Corrigir elementos sobrepostos no diálogo de configuração 3D |  | [PR \#68111](https://github.com/qgis/QGIS/pull/68111) |  |
| [afs] Tratar incompatibilidades de maiúsculas/minúsculas entre nomes de feições de nível de serviço e json | [\#67979](https://github.com/qgis/QGIS/issues/67979) | [PR \#67983](https://github.com/qgis/QGIS/pull/67983) |  |
| Corrigir falhas em testes - Não atualizar o projeto ao definir o estado inicial do elemento de aderência a partir do projeto |  | [PR \#67956](https://github.com/qgis/QGIS/pull/67956) |  |
| Evitar recursão ao editar colunas |  | [PR \#67949](https://github.com/qgis/QGIS/pull/67949) |  |
| Corrigir travamento ao renderizar rótulos com valores de ângulo enormes | [\#67885](https://github.com/qgis/QGIS/issues/67885) | [PR \#67913](https://github.com/qgis/QGIS/pull/67913) | [PR \#67948](https://github.com/qgis/QGIS/pull/67948) |
| Usar maneira mais eficiente para manipular o carregamento de projetos antigos com correção de marcador de fonte - \#67914 | [\#67901](https://github.com/qgis/QGIS/issues/67901) | [PR \#67914](https://github.com/qgis/QGIS/pull/67914) |  |
| Corrigir contagem de feições ausente no modelo após a conclusão da execução do modelo | [\#67874](https://github.com/qgis/QGIS/issues/67874) | [PR \#67896](https://github.com/qgis/QGIS/pull/67896) |  |
| Corrigir vazamento de objetos QCompleter - \#67894 |  | [PR \#67894](https://github.com/qgis/QGIS/pull/67894) |  |
| Acelerar expressões do tipo like |  | [PR \#67871](https://github.com/qgis/QGIS/pull/67871) |  |
| Corrigir vazamento em QgsAttributesFormLayoutModel |  | [PR \#67870](https://github.com/qgis/QGIS/pull/67870) |  |
| Acelerar função unaccent, restaurar uso em pesquisas |  | [PR \#67868](https://github.com/qgis/QGIS/pull/67868) |  |
| Corrigir problemas no modelo de tabela de atributos | [\#65025](https://github.com/qgis/QGIS/issues/65025) | [PR \#67856](https://github.com/qgis/QGIS/pull/67856) |  |
| Introduzir elementos para escolha de fuso horário, QDateTime com fuso horário explícito | [\#67496](https://github.com/qgis/QGIS/issues/67496) | [PR \#67820](https://github.com/qgis/QGIS/pull/67820) |  |
| Corrigir problemas de mascaramento seletivo com modos de opacidade/mistura | [\#49488](https://github.com/qgis/QGIS/issues/49488) | [PR \#67810](https://github.com/qgis/QGIS/pull/67810) |  |
| Corrigir alguns pequenos vazamentos |  | [PR \#67808](https://github.com/qgis/QGIS/pull/67808) |  |
| Corrigir vazamento na análise de expressão |  | [PR \#67806](https://github.com/qgis/QGIS/pull/67806) |  |
| Acelerar massivamente a renderização paralela de projetos com muitas expressões | [\#67718](https://github.com/qgis/QGIS/issues/67718) | [PR \#67771](https://github.com/qgis/QGIS/pull/67771) |  |
| Corrigir vazamento de objetos sem pai |  | [PR \#67770](https://github.com/qgis/QGIS/pull/67770) |  |
| Corrigir vazamento de QgsVersionInfo na tela de boas-vindas |  | [PR \#67677](https://github.com/qgis/QGIS/pull/67677) |  |
| Corrigir vazamento de QSettings locais de thread |  | [PR \#67676](https://github.com/qgis/QGIS/pull/67676) |  |
| Ao alterar um raster para pseudocolor de banda única, usar o gradiente de cores padrão |  | [PR \#67674](https://github.com/qgis/QGIS/pull/67674) |  |
| [mssql] Corrigir manipulação de srid |  | [PR \#67653](https://github.com/qgis/QGIS/pull/67653) | [PR \#67673](https://github.com/qgis/QGIS/pull/67673) |
| Corrigir interrupção ao agrupar itens de layout | [\#61702](https://github.com/qgis/QGIS/issues/61702) | [PR \#67661](https://github.com/qgis/QGIS/pull/67661) |  |
| Corrigir interrupção ao abrir o menu de contexto em camadas do navegador que não são de banco de dados |  | [PR \#67658](https://github.com/qgis/QGIS/pull/67658) |  |
| Corrigir propriedade parental de filhos de camada de mapa QObject |  | [PR \#67656](https://github.com/qgis/QGIS/pull/67656) |  |
| [mssql] Corrigir perda de srid/wkbtype durante a inicialização | [PR \#67672](https://github.com/qgis/QGIS/pull/67672) | [PR \#67654](https://github.com/qgis/QGIS/pull/67654) |  |
| Corrigir informações de SRC ausentes em dicas de ferramenta para camadas com SRC personalizado |  | [PR \#67652](https://github.com/qgis/QGIS/pull/67652) |  |
| Corrigir interrupção ao alternar entre camadas raster que suportam histogramas e as que não suportam |  | [PR \#67651](https://github.com/qgis/QGIS/pull/67651) |  |
| Corrigir interrupção ao alterar o estilo através do gerenciador de estilos do painel de estilo de camada |  | [PR \#67599](https://github.com/qgis/QGIS/pull/67599) |  |
| Garantir que tabelas de atributos acopladas abram lado a lado, e não em abas | [\#65633](https://github.com/qgis/QGIS/issues/65633) | [PR \#67572](https://github.com/qgis/QGIS/pull/67572) | [PR \#67644](https://github.com/qgis/QGIS/pull/67644) |
| Garantir que IDs de camada nunca fiquem muito longos | [\#67164](https://github.com/qgis/QGIS/issues/67164) | [PR \#67570](https://github.com/qgis/QGIS/pull/67570) |  |
| Corrigir exceções ao executar algoritmos que geram arquivos html em modo em lote |  | [PR \#67560](https://github.com/qgis/QGIS/pull/67560) | [PR \#67567](https://github.com/qgis/QGIS/pull/67567) |
| Remover configuração de script de execução pré/pós não funcional | [\#44651](https://github.com/qgis/QGIS/issues/44651) | [PR \#67559](https://github.com/qgis/QGIS/pull/67559) | [PR \#67569](https://github.com/qgis/QGIS/pull/67569) |
| Corrigir exportação de animações no modo Filme a partir do controlador temporal |  | [PR \#67494](https://github.com/qgis/QGIS/pull/67494) |  |
| Corrigir uso de QgsAbstractProcessingParameterWidgetWrapper através de PyQGIS - \#67491 | [\#67401](https://github.com/qgis/QGIS/issues/67401) | [PR \#67491](https://github.com/qgis/QGIS/pull/67491) | [PR \#67511](https://github.com/qgis/QGIS/pull/67511) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)

{{<changelog-category-end >}}

{{<content-end >}}
