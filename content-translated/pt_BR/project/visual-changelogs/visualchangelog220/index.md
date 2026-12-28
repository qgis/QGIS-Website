---
HasBanner: false
draft: false
releaseDate: '2014-02-22'
section: projeto
sidebar: true
title: Alterações no QGIS 2.2
type: visual-changelog

---
{{<content-start >}}
# Alterações no QGIS 2.2{#changelog22 }
Data de lançamento: 2014-02-22

Registro de alterações para a próxima versão do QGIS 2.2.0. A ênfase deste lançamento foi dada essencialmente no aperfeiçoamento e no desempenho – adicionamos várias novas funções, pormenores e melhorias de modo a tornar a interface mais congruente e visualmente mais profissional (esperamos que de mais fácil uso também). O Editor (usado na criação de mapas prontos a imprimir) foi um dos pontos mais focados para torná-lo numa plataforma mais viável na criação de cartografia de qualidade superior.

Sempre que novos recursos são adicionados ao software, eles introduzem a possibilidade de novos bugs - se você encontrar algum problema com este lançamento, registre um chamado [no Rastreador de Bugs do QGIS](http://hub.qgis.org).

Gostaríamos de agradecer aos desenvolvedores, testadores e documentadores, todas as pessoas lá fora que oferecem seu tempo e esforço.

Da comunidade do QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, por favor, visite [qgis.org](https://qgis.org) e dê uma ajuda!

Finalmente, gostaríamos de agradecer aos nossos patrocinadores oficiais pelo apoio financeiro de valor inestimável que prestam a este projeto:
- Patrocinador GOLD: [Asia Air Survey, Japan](http://www.asiaairsurvey.com/)
- Patrocinador SILVER: [G.A.I.A. mbH, Germany](http://www.gaia-mbh.de/)
- Patrocinador PRATA: [Estado de Vorarlberg, Áustria](http://www.vorarlberg.at/)
- Patrocinador BRONZE: [www.molitec.it, Itália](http://www.molitec.it/)
- Patrocinador BRONZE: [www.argusoft.de, Alemanha](http://www.argusoft.de)

Uma lista atual de doadores que fizeram contribuições financeiras grandes e pequenas para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sponsorship.html#list-of-donors).

Se você gostaria de fazer uma doação ou patrocinar nosso projeto, visite [nossa página de patrocínio](https://qgis.org/en/site/about/sponsorship.html#sponsorship) para mais detalhes. O QGIS é um software livre e você não tem obrigação de fazê-lo. Patrocinar o QGIS nos ajuda a financiar nossas reuniões de desenvolvedores semestrais, manter a infraestrutura do projeto e financiar os esforços de correção de bugs.

{{<table-of-contents >}}
## Opções de aplicativo e projeto
### Novidade: Suporte para medidas em milhas naúticas
Para vocês que são navegadores, agora podem medir distâncias usando milhas náuticas. Para ativar isso, use o painel de opções `Configurações -> Opções -> Ferramentas do Mapa`.

![image1](images/entries/e1115ca7d43ec24fceaee93f976848583148724f.webp)
## Provedores de dados
### Novidade: Criando uma ou mais relações
Este lançamento traz a capacidade de definir relações 1:n. As relações são definidas no diálogo de propriedades do projeto. Uma vez que as relações existam para uma camada, um novo elemento de interface do usuário na vista de formulário (p.ex., ao identificar uma feição e abrir seu formulário) listará as entidades relacionadas. Isso fornece uma maneira poderosa de expressar, p.ex., o histórico de inspeção em um trecho de tubulação ou segmento de estrada. Você pode descobrir mais sobre o suporte a relações [aqui](http://blog.vitu.ch/10112013-1201/qgis-relations).

![image2](images/entries/0e5e0d1b9dfafe9d64dd5b79866877980f03d099.webp)
### Novidade: Ferramenta para exportar DXF
Uma nova ferramenta para exportar DXF foi adicionada ao menu `Projeto`

![image3](images/entries/452e7692b5b8d2704b4d31067265eb71986d969f.webp)
### Novidade: Colar como uma nova camada vetorial
É uma atividade comum em um SIG criar uma sub-seleção e, em seguida, criar uma nova camada a partir da seleção. No QGIS você já pode fazer `Salvar seleção como` para salvar uma camada a partir da sua seleção, e agora ele oferece funcionalidade que permite criar um novo arquivo ou camada de memória a partir do que está na sua área de transferência. Simplesmente selecione algumas feições, copie-as para a área de transferência e faça `Editar -> Colar feições como` e escolha `Nova camada vetorial` ou `Nova camada de memória` no submenu. A melhor parte desta nova funcionalidade é que se você tiver algumas feições em formato WKT (Well Known Text) na sua área de transferência vindas de outro aplicativo, você pode simplesmente colá-las no QGIS como uma nova camada agora.

![image4](images/entries/636db14446809f9e284013113a7b881868591ed3.webp)
### Novidade: Legenda de WMS na lista de camadas e no compositor
Antes do QGIS 2.2, o provedor de dados WMS não era capaz de exibir uma legenda na lista de camadas da tabela de conteúdos. Da mesma forma, nenhuma legenda podia ser exibida no compositor de mapas. O QGIS 2.2 aborda ambos os problemas.

Clicar na legenda da camada abrirá um quadro com a legenda em resolução total. A legenda exibirá informações contextuais com base na sua escala atual. A legenda WMS só será exibida se o servidor WMS tiver a capacidade GetLegendGraphic. A resolução da legenda pode ser modificada alterando as opções de Tela e Legenda.

![image5](images/entries/6e7cd4849824a802558c0e029f605145d5c885aa.webp)
## Digitalização
### Novidade: Ferramenta de preenchimento de anel
Esta nova ferramenta é usada para cortar buracos em polígonos e preenchê-los automaticamente com novas feições. Se você mantiver `Ctrl` pressionado ao finalizar a feição, os atributos serão herdados da feição pai.

![image6](images/entries/a8c671765578b660cb5d33cca51efa66ecdb17a4.webp)
## Geral
### Novidade: Memorização de expressões recentes
O criador de expressões permitirá salvar as últimas 20 expressões utilizadas.

![image7](images/entries/90a6b4d181fb2dc7699402d17c1f31522c4f3409.webp)
### Novidade: Colar WKT da área de transferência
O QGIS agora pode colar e criar uma nova feição com base em WKT encontrado na área de transferência. Simplesmente copie algum WKT e cole em uma camada editável. Você também pode criar uma nova camada selecionando `Editar -> Colar Como -> Nova Camada de Memória`
## Compositor de mapas
### Novidade: Melhorias na borda do mapa estilo zebra
Agora você pode definir as cores da borda `Zebra` no elemento de mapa no compositor de mapas.

![image8](images/entries/682c36e3ac96b491e2e0a99a7ff9d94b9e0dc4e5.webp)
### Novidade: Suporte para rotação de elementos
Todo tipo de elementos no compositor pode ser rotacionado, incluindo barras de escala, tabelas e legendas. Por exemplo, você pode rotacionar um rótulo na composição para ajustá-lo melhor ao modelo do mapa (como ilustrado). O redimensionamento de elementos rotacionados também foi melhorado.

![image9](images/entries/700e0999552bc2e2bb2cef86ed14240b05f1da4e.webp)
### Novidade: Melhorias na escala e régua no compositor
A aparência das réguas foi melhorada ajustando a lógica de escala e adicionando divisões menores na régua, e fazendo com que as réguas verticais usem texto rotacionado. Há também uma nova ação do compositor para ocultar/exibir réguas. Agora você pode aplicar zoom rapidamente para 100% da escala da página usando a nova ferramenta `Zoom para 100%` na barra de ferramentas. A janela do compositor agora permite alternar rapidamente a escala da página através de uma nova caixa combinada de escala na barra de status. Além disso, um novo indicador foi adicionado para mostrar a posição exata em pixels do seu cursor. Os botões `Fechar` e `Ajuda` foram removidos da parte inferior da janela do compositor para fornecer a quantidade máxima de espaço na tela para trabalhar com suas composições.

![image10](images/entries/8b148acf4ef24204b42f14ee7cec43d57c87911a.webp)
### Novidade: Geração de arquivos World
No compositor, agora você pode criar mapas georreferenciados! Certifique-se de escolher o elemento de mapa correto na `Aba Composição` e, em seguida, exportar seu mapa como um arquivo PNG. Um arquivo world de acompanhamento será gerado, permitindo que você carregue sua composição exportada no QGIS como uma camada raster.

![image11](images/entries/d5887511afbe8379f9e240c3763f6b68766cac88.webp)
### Novidade: Trabalhando com múltiplos itens
O suporte foi adicionado para mover e redimensionar vários itens simultaneamente. Agora você pode manter Shift pressionado ao redimensionar para manter a proporção de um item durante o redimensionamento, ou manter Control pressionado para redimensionar a partir do centro do item. As teclas de atalho também se aplicam a mover itens, portanto, manter Shift pressionado ao mover um item restringe o movimento para o movimento horizontal ou vertical, e manter Control pressionado desativa temporariamente o alinhamento de itens. Você também pode manter Shift pressionado ao pressionar uma tecla de cursor para deslocar todos os itens selecionados por uma quantidade maior.
### Novidade: Melhorias no Atlas
Agora você pode pré-visualizar as páginas individuais do atlas de mapas que serão geradas no compositor. No modo de pré-visualização do atlas, você pode exportar a página atual sem exportar o atlas inteiro. Você também pode ajustar a extensão ou escala do mapa para cada feição ao pré-visualizar a página do atlas. As configurações do mapa do atlas foram movidas do painel do atlas para o painel de propriedades do mapa, então agora mais de um mapa pode ser controlado pela geração do atlas. Há uma nova opção para centralizar automaticamente um mapa de visão geral, o que é útil ao criar mapas baseados em atlas. Mais informações de contexto estão agora disponíveis para que você possa ajustar sua simbologia com base em se a feição é a feição atual do atlas ou não. Veja [este artigo para mais informações](http://nathanw.net/2013/12/02/waiting-for-qgis-22-highlighting-current-atlas-feature/).

![image12](images/entries/fe668e5f257efec81db855a91fc7d6febc221261.webp)
### Novidade: Aperfeiçoado a seleção de item
Agora você pode selecionar mais de um item clicando e arrastando uma caixa para selecioná-los, e existem atalhos para adicionar a uma seleção (manter Shift pressionado ao arrastar), subtrair de uma seleção (manter Control pressionado ao arrastar) e alternar para o modo de seleção \"dentro\" (manter Alt pressionado ao arrastar). Clicar com Shift em um item já selecionado o removerá da seleção. Há também atalhos e itens de menu para selecionar todos os itens, limpar uma seleção e inverter uma seleção. Também é possível agora selecionar itens que estão ocultos abaixo de outros itens clicando com Control em um item, ou usando \"Selecionar próximo item acima/abaixo\" no novo menu Editar do compositor.
### Novidade: Melhor navegação de composições
O QGIS 2.2 inclui muitas melhorias para ajudar você a navegar em suas composições. Agora você pode aproximar ou afastar o zoom de uma composição usando a roda de rolagem do mouse. Uma ferramenta dedicada de deslocamento foi adicionada, permitindo que você arraste a composição ao redor, e você também pode alternar imediatamente para o modo de deslocamento mantendo a barra de espaço pressionada ou mantendo a roda de rolagem do mouse pressionada. Há também uma nova ferramenta de zoom que permite aproximar com precisão uma área específica da sua composição. Você também pode alternar para o modo de zoom a qualquer momento pressionando e mantendo pressionado Control-espaço e desenhando uma região de zoom na composição.
### Novidade: Melhoramento no estilo de páginas e formas
Agora você pode controlar o estilo do fundo da composição usando toda a gama de opções de simbologia do QGIS. Agora é possível exportar composições com um fundo transparente (ou semi-transparente). Os itens de forma (retângulos, triângulos e elipses) também podem ser estilizados usando as mesmas opções das camadas de mapa de polígonos. Você pode até estilizar o fundo da página ou formas usando configurações definidas por dados com base na feição atual do atlas! Há também uma nova opção para arredondar os cantos de formas retangulares.
## QGIS Server
### Novidade: Adicionado suporte WCS ao QGIS Server
O QGIS Server suporta vários padrões, incluindo Web Map Service (WMS versão 1.3.0 e 1.1.1), Web Feature Service (WFS versão 1.0.0) and Web Feature Service Transacional (WFS-T). Nesta nova versão, você poderá fornecer serviços de camadas matriciais utilizando o padrão Web Coverage Service (WCS versão 1.0.0)) padrão.

![image13](images/entries/b93abbe00e7a32ffb06144ac839619ab50521e5c.webp)
## Simbologia
### Novidade: Suporte para preenchimento em gradiente
A nova funcionalidade de preenchimento em gradiente permite criar melhores mapas do que antes. Esta funcionalidade tem numerosas opções provendo com grande flexibilidade a forma de aplicar os gradientes às suas feições. Estas incluem:
- Preenchimento em duas cores ou em rampa de cores
- Tela- ou origem baseado em objetos e seus gradientes
- Gradientes originados a partir do centróide de uma feição
- Tipos de gradientes cônico, linear e radial
- Opções de dados definidos (ex. usar uma expressão ou uma coluna da tabela) para todas as propriedades de gradientes.

Leia mais sobre como usar preenchimentos de gradiente [aqui](http://nyalldawson.net/2014/01/waiting-for-qgis-2-2-gradient-fills/). (em inglês)

![image14](images/entries/7c4cb6c7ce981ca88b27cd2ae55bc4e503a1234f.webp)
### Novidade: Suporte de rótulo para paleta em raster
Rasters que utilizam uma paleta de cores fixas (para instâncias, um mapa de cobertura) podem ter categorias de rótulos nomeadas com o que será mostrado na legenda do mapa e na legenda do compositor.

![image15](images/entries/232d60f2aa3accb19eb4da3a08b75ad4c15d068a.webp)
### Novidade: Rampa de cores pode ser invertida
Uma nova opção que foi acrescentada às opções de simbologias relacionada às rampas de cores é que permite inverter a rampa após criada.

![image16](images/entries/3b1e65705f751bb468cc6495267633d613edbe34.webp)
### Novidade: Copiar e colar um estilo baseado em regra
No renderizador baseado em regra, você pode em um clique com o botão direito do mouse numa regra, copiá-la e colá-la como uma nova regra.

![image17](images/entries/8e69ef57ed6ae838e813d798312d7d1e39913749.webp)
### Novidade:Recurso de generalização on-the-fly
O QGIS 2.2 introduz o recurso de generalização para o on-the-fly. Isto pode melhorar o tempo de renderização enquanto se desenha inúmeras feições complexas em escala pequena. Este recurso pode ser habilitado ou desabilitado nas propriedades da camada. Existe também uma nova opção geral que habilita a generalização por padrão para novas camadas adicionadas. **Nota:** O recurso de generalização pode apresentar artefatos no resultado da renderização em alguns casos. Isto pode incluir linhas entre polígonos e uma renderização inexata quando utilizado simbologia com offset.

![image18](images/entries/baa801841f58883d93d0ea6ecb5363da963e4ee2.webp)
### Novidade: Pontos âncoras podem ser ajustados para marcadores
Ao definir a simbologia com camadas de marcadores (p.ex., uma camada de pontos simbolizada com marcadores SVG), agora você pode especificar qual parte da imagem deve corresponder ao \'ponto de ancoragem\'. Por exemplo, você pode indicar que o canto inferior esquerdo da imagem deve coincidir com a posição da feição. Você também pode usar as `propriedades definidas por dados` para definir esta propriedade no momento da renderização com base em um atributo na tabela de dados para essa camada (ou uma expressão arbitrária).

![image19](images/entries/ecac63dad2e0da0702b2fe5bc361d68f0c0c6a0f.webp)
### Novidade: Mapas temáticos baseados em expressões
Mapas temáticos categorizados ou graduados podem ser criados utilizando como resultado uma expressão. No diálogo de propriedades de uma camada vetorial, o atributo adotado tem sido aumentado com um criador de expressões. Agora, não é necessário escrever a classificação do atributo em uma nova coluna na tabela de atributos se você quer que a classificação do atributo seja composta de múltiplos campos ou um qualquer tipo de fórmula.

![image20](images/entries/cc5cad88da77d1868e394a115606f4b1e6ee8c29.webp)
### Novidade: Suporte para expressões nos diagramas de símbolos para tamanho e atributos
Agora você pode usar uma expressão para definir o tamanho e os atributos ao usar os recursos de diagramação do QGIS. Para mais informações, consulte a Pull Request aqui [Pull 1039](https://github.com/qgis/QGIS/pull/1039)

![image21](images/entries/547b5058efeca906c00ee65ee2504f2669ff52f9.webp)
### Novidade: Regra Else em estilos baseados em regra
O estilo baseado em regra suporta a regra ELSE que rodará se nenhuma outra regra corresponder neste nível. Regras Else podem ser aninhadas, assim como quaisquer outras regras.

Um exemplo pode ser:

| `type = 'water' (estilo cinza)` | `ELSE (estilo vermelho)`

![image22](images/entries/4c38bdd63e64274d22e6a57a6541920ed47bc4be.webp)
### Função: Apoio de traçado interno para polígonos
Foi adicionado suporte para o traçado de polígonos a serem limitados no interior do polígono (para não transbordar para um polígono vizinho).

Mais informações sobre este recurso podem ser encontradas na [segunda parte deste artigo](http://nyalldawson.net/2014/01/qgis-two-neat-features-in-2-2/).

![image23](images/entries/81597f0bc2b848fe39e078a2684c57d44fbda79d.webp)
## Interfaçe de usuário
### Novidade: Melhorias no diálogo de propriedades
Todas as propriedades diálogos tiveram seus menus atualizados para que eles se pareçam mais lisos, com uma barra lateral de cor inversa. Isto é puramente comético, mas deve facilitar as atividades neste diálogo.

![image24](images/entries/9d817847f89a3ea7836f86ddff3317040543a78f.webp)
### Novidade:Melhorias no diálogo de expressões
Fizemos alguns ajustes no diálogo de expressão - usuários avançados agora podem ocultar os botões de operadores. Há também divisores entre a lista de funções e as áreas de ajuda de funções, e entre a expressão e a área da lista de funções. Veja a [pull request original](https://github.com/qgis/QGIS/pull/1073) para detalhes.

![image25](images/entries/150ae30a6d905e008131c28e4befe862f1bf8ed6.webp)
### Novidade: Novas combinações de teclas
Nós atualizamos os atalhos no QGIS para fazê-lo mais eficiente em tarefas repetitivas.
- `ctrl-d` - Remove camadas selecionadas na tabela de conteúdos
- `>` - Seleciona o próximo vértice ao usar a ferramenta de nós
- `<` - Seleciona o vértice anterior ao usar a ferramenta de nós
- `Delete` ou `Backspace` - exclui as feições selecionadas (você pode desfazer essas ações) ou um nó ao usar a ferramenta de nós.
- `F5` atualiza a tela (em vez de ctrl-r)

Veja também a [Issue 9094](http://hub.qgis.org/issues/9094) e a [Pull Request 1010](https://github.com/qgis/QGIS/pull/1010) para mais detalhes.

![image26](images/entries/e8766bfccf2da60b09acde28f5d766eb3d76cec9.webp)

{{<content-end >}}
