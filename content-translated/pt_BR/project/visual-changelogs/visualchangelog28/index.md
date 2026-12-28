---
HasBanner: false
draft: false
releaseDate: '2015-02-20'
section: projeto
sidebar: true
title: Alterações no QGIS 2.8
type: visual-changelog

---
{{<content-start >}}
# Alterações no QGIS 2.8{#changelog28 }
Data de lançamento: 2015-02-20

Este é o registro de alterações para o próximo lançamento do QGIS - versão 2.8 \'Wien\'. Wien é alemão para \'Viena\' - cidade-sede do nosso encontro de desenvolvedores em novembro de 2009 e novamente em março de 2014.

**Lançamento de longa duração**

Este é um lançamento especial, pois é designado como um \'LTR\' (Lançamento de Longa Duração). Os lançamentos LTR serão suportados com correções de bugs retroportadas por um ano, e estarão em congelamento permanente de recursos (ou seja, nenhum recurso novo será adicionado, apenas correções de bugs e atualizações triviais).

O objetivo da LTR é fornecer uma plataforma estável e menos frequentemente alterada para empresas e organizações que não querem lidar com atualização das habilidades do usuário, materiais de treinamento, etc. mais de uma vez por ano. O sucesso da LTR é muito baixo para vocês, nossos queridos usuários - precisamos do seu apoio para ajudar nas correções de bugs e financiamento, certificando-se em seus contratos de suporte com provedores de suporte para especificar que quaisquer correções de erros feitas em seu nome são aplicadas ao ramo LTR bem como o nosso ramo de desenvolvimento normal.

Se uma LTR é importante para você, por favor considere também apoiar diretamente o projeto QGIS, ou incentivar o seu provedor comercial para usar a LTR como base para a sua solução empresarial para que todos possam se beneficiar de uma plataforma estável que está sendo continuamente melhorada e refinada. Note que para os usuários e organizações que gostam de viver na fronteira, os nossos quatro lançamentos mensais regulares continuará ininterruptamente.

**Novos recursos**

QGIS 2.8 também é um lançamento especial porque inclui uma porção de novos recursos, ajustes e aprimoramentos para fazer o mais popular SIG Livre para desktop ainda mais cheio de recursos e mais útil.

Sempre que novos recursos são adicionados ao software, eles introduzem a possibilidade de novos bugs - se você encontrar algum problema com este lançamento, registre um chamado [no Rastreador de Bugs do QGIS](http://hub.qgis.org).

**Agradecimentos**

Gostaríamos de agradecer aos desenvolvedores, testadores e documentadores, todas as pessoas lá fora que oferecem seu tempo e esforço.

Da comunidade do QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, por favor, visite [qgis.org](https://qgis.org) e dê uma ajuda!

Finalmente, gostaríamos de agradecer aos nossos patrocinadores oficiais pelo apoio financeiro de valor inestimável que prestam a este projeto:
- **Patrocinador OURO: Asia Air Survey, Japão** <http://www.asiaairsurvey.com/>
- Patrocinador PRATA: [Sourcepole AG, Suíça](http://www.sourcepole.com/)
- Patrocinador PRATA: [Estado de Vorarlberg, Áustria](http://www.vorarlberg.at/)
- Patrocinador PRATA: [Escritório de Obras Públicas, Irlanda, Irlanda](http://www.opw.ie/)
- Patrocinador BRONZE: [GIS3W, Itália](http://www.gis3w.it/)
- Patrocinador BRONZE: [www.molitec.it, Itália](http://www.molitec.it/)
- Patrocinador BRONZE: [www.argusoft.de, Alemanha](http://www.argusoft.de)
- Patrocinador BRONZE: [www.openrunner.com, França](http://www.openrunner.com)
- Patrocinador BRONZE: [GKG Kassel,(Dr.-Ing. Claas Leiner), Alemanha](http://www.gkg-kassel.de/)
- Patrocinador BRONZE: [Customer Analytics, EUA](http://www.customeranalytics.com/)
- Patrocinador BRONZE: [Urbsol, Austrália](http://www.urbsol.com.au/)
- Patrocinador BRONZE: [MappingGIS, Espanha](http://www.mappinggis.com/)
- Patrocinador BRONZE: [Lutra Consulting, Reino Unido](http://www.lutraconsulting.co.uk/)
- Patrocinador BRONZE: [ADLARES GmbH, Alemanha](http://www.adlares.com/)
- Patrocinador BRONZE: [Avioportolano Italia, Itália](http://www.avioportolano.it/)
- Patrocinador BRONZE: [Faculdade de Geologia, Geofísica e Proteção Ambiental, AGH, Universidade de Ciência e Tecnologia, Polônia](http://www.wggios.agh.edu.pl/en)

Uma lista atual de doadores que fizeram contribuições financeiras, grandes e pequenas, para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Se você gostaria de se tornar um patrocinador oficial do projeto, visite [nossa página de patrocínio](https://qgis.org/en/site/about/sponsorship.html#sponsorship) para obter detalhes. Patrocinar o QGIS nos ajuda a financiar nossos encontros de desenvolvedores semestrais, manter a infraestrutura do projeto e financiar esforços de correção de bugs.

Se você gosta de usar o QGIS, considere fazer uma doação para apoiar o projeto - seja [financeiramente](https://qgis.org/en/site/getinvolved/donations.html) ou com [seu tempo e suas habilidades](https://qgis.org/en/site/getinvolved/index.html)! Por fim, também gostaríamos de aproveitar um momento para incentivá-lo a financiar uma [campanha especial](http://blog.vitu.ch/10102014-1046/crowdfunding-initiative-automated-testing) por um de nossos desenvolvedores do QGIS para obter um conjunto de testes funcional para o QGIS, para que possamos melhorar nosso processo de garantia de qualidade e entregar a você os melhores lançamentos possíveis.

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - de fato queremos encorajar pessoas de todo o lado para usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Geral
### Recurso: digite expressões nas caixas de rotação
Ao editar atributos na **tabela de atributos ou formulários**, agora você pode inserir expressões diretamente em caixas de rotação, p.ex. `5 * 2.5` e elas serão avaliadas automaticamente.

![](images/entries/e094287244ee1fe161c8ca95951c2d11ca1e6cdd.webp)
### Funcionalidade: Junção por parâmetros podem ser importados/exportados
Agora é possível salvar / carregar seus favoritos em um arquivo. Isso facilita o compartilhamento de locais salvos como favoritos ou a transferência deles entre computadores.

**Esse recurso foi desenvolvido por:**  Salvatore Larosa

![](images/entries/e3d35c32da659821bc0c657b8e7ba40587a1bfb2.webp)
### Recurso: aprimoramento de expressões
- **A divisão de inteiros produz um double quando necessário**: Anteriormente, dividir dois inteiros em uma expressão sempre resultava em um valor inteiro, ex.: `5 / 2 = 2`. Agora o resultado será sempre double quando necessário, então `5 / 2 = 2.5`, o que é muito mais esperado pelos usuários. Um novo operador de divisão inteira - `//` foi adicionado para imitar o comportamento antigo, ex.: `5 // 2 = 2`.
- **Nova função \'if()\'**: Agora existe uma nova expressão `if(cond, true, false)`
- **Avaliação lenta para expressões**
- **Adicionados get e transform geometry**: Estas novas palavras-chave podem ser usadas com `getFeature` para alguns testes de geometria como intersects, crosses, contains, etc.
- `geometry` - retorna a geometria da feição
- `transform` - retorna a geometria transformada

![](images/entries/ec56f9b8331e619ad1a44970fde655b68125f9d8.webp)
### Recurso: Estrutura de testes contínuos e melhorias de QA
Em nossa busca contínua para melhorar a estabilidade e a qualidade do QGIS, cada envio (commit) agora é testado em um conjunto de testes em crescimento para identificar regressões automaticamente. Na imagem à direita, você pode ver que a lista de solicitações pull recebidas em nossa página no GitHub agora é anotada automaticamente com uma marca de verificação ou cruz, dependendo de se nosso conjunto de testes foi executado com sucesso no [Travis.ci](https://travis-ci.org/qgis/QGIS) quando a solicitação pull é feita ou atualizada.

Também estamos realizando regularmente exames Coverity da base de código do QGIS. Como resultado disso, identificamos e corrigimos mais de 1000 problemas sinalizados, incluindo vazamentos de memória e possíveis travamentos. O QGIS tem uma densidade de defeitos de 0,01, enquanto a média para programas de tamanho semelhante é de cerca de 1,0.

![](images/entries/4ec86080ff150743f1bdc88d3ac7881a6cd405de.webp)
## Ferramentas de análise
### Recurso: Melhorias no Diálogo de medição
A ferramenta de medição foi melhorada para que agora você possa selecionar quais unidades devem ser usadas no diálogo de medição. Há também uma nova seção de informações no diálogo que mostra quais configurações estão sendo usadas durante os cálculos de medição.

![](images/entries/67a001d3d800feec8805de698ed364e91d00daab.webp)
## Navegador
### Navegador mais responsivo
No navegador do QGIS, os itens agora são expandidos em suas próprias threads, acelerando o tempo de carregamento do navegador e tornando-o mais responsivo. A navegação pelas fontes do PostGIS agora é muito mais rápida no navegador. O instantâneo animado à direita (clique na imagem para ver a animação) mostra o carregamento de dois servidores WMS lentos em paralelo. O estado do navegador (expansão da árvore) é restaurado na inicialização.

**Este recurso foi desenvolvido por:** Radim Blazek

![](images/entries/c8df646572084b8f12027fd54c1210f14c80c8e1.gif)
## Provedores de dados
### Recurso: Suporte para gráficos de legenda WMS contextuais
Se o seu servidor WMS suporta legendas contextuais, você também pode usá-las no QGIS agora. Legendas contextuais são requisições getLegendGraphic que retornam apenas a legenda relevante para a sua extensão de visualização atual, e, portanto, não incluem itens de legenda para coisas que você não consegue ver no mapa atual.

**Este recurso foi financiado por:** [Regione Toscana](http://www.regione.toscana.it/)

**Este recurso foi desenvolvido por:** [Faunalia](http://www.faunalia.eu/)

![](images/entries/e516a25492b547113c487d00475cfe07bc7b131e.webp)
## O gerenciamento de dados
### Funcionalidade: Prefixo personalizado para junções
Agora você pode definir um prefixo personalizado no gerenciador de junções no diálogo de propriedades da camada. Ao usar um prefixo, a tabela de atributos mostrará os nomes dos atributos unidos com o seu prefixo preferido.

![](images/entries/372e6561a4db3ed3ca3d418c946f81bce0d0d134.webp)
### Funcionalidade: Suporte à criação de camadas de memória temporárias
Esta versão adiciona suporte para a criação de novas camadas temporárias de rascunho dentro do núcleo do QGIS. Camadas de rascunho podem ser criadas na opção de menu `Camada --> Criar camada --> Nova camada temporária de rascunho`.

![](images/entries/bddbbd6cb55e9a19441ea564275dd480661e61de.webp)
### Recurso: Suporte para cálculos em linhas selecionadas
Na tabela de atributos agora você pode realizar cálculos nas linhas selecionadas graças ao novo botão adicionado à barra da calculadora de campo.

![](images/entries/1b7ead001901ed4242d26556abac055834e367b2.webp)
## Digitalização
### Funcionalidade: Ferramentas avançadas de digitalização
Se você já quis digitalizar linhas exatamente paralelas ou em ângulos retos, travar linhas em ângulos específicos e assim por diante no QGIS, agora você pode! As ferramentas de digitalização avançada são uma porta do complemento CADinput e adicionam um novo painel ao QGIS. O painel torna-se ativo ao capturar novas geometrias ou partes de geometria

![](images/entries/50f726e5899eb72dcec76e4bed1936bcf957e75f.webp)
### Funcionalidade: Ferramenta de simplificação aprimorada
A ferramenta simplificar foi reformulada, adicionando:
- Suporte a reprojeção OTF
- o usuário pode especificar tolerância exata (não apenas valor relativo sem sentido)
- tolerância pode ser especificada tanto em unidades do mapa ou unidades da camada ou pixeis
- configurações de tolerância são armazenadas em configurações
- simplificar múltiplas feições de uma vez (arraste um retângulo em vez de apenas clicar)
- suporte para feições multi-partes
- estatística sobre a redução do número de vértices

**Este recurso foi financiado por:** [Tracks for Africa](http://tracks4africa.com/)

**Este recurso foi desenvolvido por:** [Lutra Consulting](http://www.lutraconsulting.co.uk/) em cooperação com [Kartoza](http://kartoza.com/)

![](images/entries/20b7f96ffc7d37b8c2ae09189d7957a929a716e5.webp)
### Funcionalidade: Melhorias de aderência
Há um novo modo de aderência : **aderir a todas as camadas** o que torna rápido habilitar a aderência entre todas as camadas. Além disso, a arquitetura de aderência subjacente do QGIS foi reformulada, tornando a aderência muito mais rápida em grandes projetos e melhorando a precisão com que a aderência ocorre. Há também menos confusão com as tolerâncias de aderência sendo em unidades do mapa ou unidades da camada, de modo que aquelas tolerâncias de 1 metro previstas não se tornem tolerâncias de 1 grau sem que você perceba.

**Este recurso foi financiado por:** [Ville de Vevey, SITNyon](http://www.vevey.ch/) e [QGIS Usergroup Switzerland](http://www.qgis.ch/)

**Este recurso foi desenvolvido por:** [Lutra Consulting](http://www.lutraconsulting.co.uk/)

![](images/entries/8454af2743154585eb82325ab2694e50e7d9efcd.webp)
## Camada legenda
### Funcionalidade: Mostrar a legenda do renderizador baseado em regras como uma árvore
Usuários avançados que aproveitam o sistema de renderizador baseado em regras do QGIS ficarão satisfeitos em ver que as regras são agora apresentadas como uma árvore na legenda. Melhor ainda, cada nó na **árvore** pode ser **ativado/desativado** individualmente, proporcionando grande flexibilidade sobre quais subcamadas são renderizadas no seu mapa.

**Este recurso foi financiado por:** [SIGE](http://www.sige.ch/)

**Este recurso foi desenvolvido por:** [Lutra Consulting](http://www.lutraconsulting.co.uk/) em cooperação com [Kartoza](http://kartoza.com/)

![](images/entries/0d39448aa0893d7a71c5241aa2181750535e62c3.webp)
## Compositor de mapas
### Recurso: Melhorias na GUI do compositor
- Opção de menu Exibir para **ocultar caixas delimitadoras**. Isso permite que os usuários ocultem as caixas delimitadoras para itens selecionados dentro de uma composição. É um recurso útil para permitir a interação com itens enquanto visualiza exatamente como eles ficarão quando a composição for exportada, sem grandes caixas bloqueando a visão.
- **Opção de tela cheia no compositor**
- Opção para **alternar a exibição de painéis** no compositor, disponível tanto no `menu exibir`, usando o atalho `F10` quanto pressionando `Tab` quando a tela do compositor estiver selecionada. É útil para maximizar o espaço ao planejar o layout de um mapa.

![](images/entries/10677c6e1612a4392e8bca0a9cbe31126426becf.webp)
### Funcionalidade: Melhorias nas grades
No compositor, você agora tem um controle mais refinado da exibição da moldura e da anotação. Anteriormente, para mapas rotacionados ou grades reprojetadas, o compositor desenhava todas as coordenadas para cada lado do mapa. Isso resultava em uma mistura de coordenadas de latitude/y e longitude/x exibidas em um lado. Agora você pode controlar se deseja todas as coordenadas, apenas latitude ou apenas longitude para cada lado da moldura do mapa. Opções semelhantes também foram adicionadas para controlar como uma moldura de grade de mapa é dividida.

Nova direção vertical descendente para anotações. Esta alteração adiciona um novo modo de direção vertical descendente para anotações de grade de mapa. Anteriormente, apenas texto ascendente era suportado para anotações verticais.

![](images/entries/288d533cbed1f6beeef17004897060c8639bbbb4.webp)
### Funcionalidade: Margens do item de rótulo
- Agora você pode controlar as **margens horizontais e verticais para** itens de rótulo. Anteriormente, apenas uma única configuração de margem era aplicada a ambas as margens horizontal e vertical. Esta alteração permite que os usuários especifiquem margens horizontais e verticais diferentes.
- Agora você pode especificar margens negativas para itens de rótulo, **permitindo que o texto seja desenhado ligeiramente fora dos limites de um item de rótulo**. Isso é desejável para alinhar itens de rótulo com outros itens, permitindo o alinhamento de margem ótica para o tipo de rótulo.

![](images/entries/7f4905d74ca140ed369bea8866357b9d952ee212.webp)
## Complementos
### Feição: Melhoramentos no console Python
Agora você pode arrastar e soltar scripts python na janela do QGIS e eles serão executados automaticamente. Também adicionamos um ícone na barra de ferramentas de complementos e um atalho ( `Ctrl-Alt-P` ) para acesso rápido ao console python.

![](images/entries/03be8f30ce341816bd3bcd1a58f3b913ddcea07c.webp)
## Processamento
### Funcionalidade: Novo tipo de parâmetro de predicado geométrico
Com este novo tipo de parâmetro, usado nos algoritmos **Selecionar por localização, Extrair por localização** e **Unir atributos por localização**, o usuário pode selecionar com precisão o operador espacial a ser usado.

**Este recurso foi financiado por:** [Ministério Francês da Ecologia, Desenvolvimento Sustentável e Energia](http://www.developpement-durable.gouv.fr/)

**Este recurso foi desenvolvido por:** [Camptocamp](http://www.camptocamp.com)

![](images/entries/cd198b98cf28e611f5c2e3be93bc5ec90dd0a5b4.webp)
### Funcionalidade: Novos algoritmos
Inúmeros novos algoritmos foram adicionados ao menu processar:
- Algoritmo de **Pontos regulares** (aborda o #5953)
- Algoritmo **Diferença simétrica** (resolve #5953)
- Algoritmo **Divisão vetorial** (resolve #5953)
- Algoritmo de **Grade vetorial** (aborda o #5953)
- **Curvas hipsométricas** algoritmo de cálculo
- **Dividir linhas com linhas**
- Algoritmo de manipulação de atributos **Refatorar campos**

![](images/entries/b2403fae20cd24cfb1883d24e97de6fc51e40c88.webp)
## Programabilidade
### Funcionalidade: Adicionar comentários de funcionalidade em expressões
Comentários agora podem ser adicionados a expressões usando um prefixo `--` no estilo SQL.

![](images/entries/e1579eec6d8ab74330fb2f784c68ed16c83bb79d.webp)
### Funcionalidade: Editor de funções de expressão personalizada
Agora você pode definir funções de expressão personalizadas no elemento de expressão. Veja [esta postagem do blog](http://nathanw.net/2015/01/19/function-editor-for-qgis-expressions/) para mais detalhes.

![](images/entries/503dd9dadec4fb85ee5ab6335e4f03979a8e7d77.webp)
### Funcionaldiade: Suporte para Qt5
O QGIS agora pode ser compilado usando as bibliotecas Qt5. Note que atualmente a maioria dos binários ainda usará o Qt4 por padrão.

![](images/entries/c702d89260cbab35323c052a15ab5c5728fc7115.webp)
### Funcionalidade: Carregamento em lote de índice espacial
Na API, adicionamos suporte para carregamento em lote de índice espacial. Esta é uma maneira muito mais rápida de inicializar um índice espacial. A partir do Python, é tão simples quanto:

`index = QgsSpatialIndex( layer.getFeatures() )`

A partir de um teste simples com 50 mil pontos em uma camada de memória:

**carregamento em lote \~ 100 ms**

inserindo feições \~ 600 ms

A árvore de índice também deve, em teoria, ser melhor construída e pode resultar em consultas mais rápidas.

![](images/entries/80cea18c68b7885cb71c1682ca3777caa048ff9e.webp)
### Funcionalidade: Executar apenas a parte selecionada de uma consulta SQL
No editor SQL do DB Manager, agora é possível destacar uma parte do SQL e apenas essa parte será executada quando você pressionar `F5` ou clicar no botão `Executar`

![](images/entries/0d1343e84aa0946becab1e37880a58ceeffbd491.webp)
## QGIS Server
### Funcionalidade: Complementos de servidores Python
O suporte a complementos Python para o QGIS Server traz o poder do Python para o lado do servidor, permitindo o desenvolvimento e implantação rápidos e eficientes de novas feições.

**Esta funcionalidade foi desenvolvida por:** [Alessandro Pasotti (ItOpen)](http://www.itopen.it/)
### Funcionalidade: Suporte para estilos de camadas
- O QGIS Server agora suporta estilos de camada predefinidos em requisições GetMap
- O QGIS Server agora suporta múltiplos estilos na requisição GetStyles (consulte a seção de simbologia abaixo)

### Funcionalidade: Adicionar método DescribeLayer ao WMS
**Perfil Styled Layer Descriptor do Web Map Service : DescribeLayer**

<http://www.opengeospatial.org/standards/sld>

Definir um estilo definido pelo usuário requer informações sobre as feições sendo simbolizadas, ou pelo menos o seu tipo de feição/cobertura. Uma vez que estilos definidos pelo usuário podem ser aplicados a uma camada nomeada, precisa haver um mecanismo pelo qual um cliente possa obter informações do tipo de feição/cobertura para uma camada nomeada. Este é outro exemplo de preenchimento da lacuna entre os conceitos de camadas e estilos do WMS e os conceitos de tipo de feição e camada de cobertura do WFS/WCS. Para permitir isso, um WMS pode opcionalmente suportar a requisição **DescribeLayer**.

O método DescribeLayer foi pensado para ser uma abordagem melhor do que sobrecarregar ainda mais o documento de capacidades do WMS.

Para cada camada nomeada, a descrição deve indicar se ela é de fato baseada em dados de feição e, em caso afirmativo, deve indicar o WFS/WCS (por um prefixo URL) e os tipos de feição/cobertura. Note que é perfeitamente válido que uma camada nomeada não seja descritível desta maneira.
## Simbologia
### Funcionalidade: Tipo de preenchimento de imagem raster
Este novo tipo de camada de símbolo permite preencher polígonos com uma imagem raster (ladrilhada).

As opções incluem nome de arquivo (definido por dados), opacidade, tamanho da imagem (em pixels, mm ou unidades do mapa), modo de coordenada (feição ou vista) e rotação.

![](images/entries/3c372b247f1f5583768532c2be96f169dcff1e8f.webp)
### Funcionalidade: Renderizador de mapa de calor dinâmico
O novo renderizador de camada vetorial de mapa de calor permite mapas de calor dinâmicos e ao vivo para camadas de pontos.

As opções incluem especificar o raio do mapa de calor em pixels, mm ou unidades do mapa, escolha de gradiente de cores, ponderação de pontos por campo e um controle deslizante para selecionar um equilíbrio entre velocidade de renderização e qualidade.

![](images/entries/a13862e4cf8707ec70ddb37a8e3e824db6af883d.webp)
### Funcionalidade: Múltiplos estilos por camada
Agora é possível definir múltiplos estilos para uma camada e alternar facilmente entre eles. Esta funcionalidade está disponível no `menu de contexto da legenda --> sub-menu de estilos`, onde é possível adicionar/remover estilos e alternar rapidamente entre eles. Os conjuntos de camadas lembram os estilos, e diferentes estilos também podem ser aplicados a itens de mapa individuais do compositor. Os múltiplos estilos definidos também estão disponíveis quando o projeto é servido via QGIS Server como uma camada WMS. Para mais informações sobre isso, consulte também esta [postagem no blog](http://www.lutraconsulting.co.uk/blog/2015/02/19/towering-qgis-release/).

**Este recurso foi financiado por:** [Regione Toscana](http://www.regione.toscana.it/)

**Esta funcionalidade foi desenvolvida por:** [Gis3W](http://www.gis3w.it/), [Lutra Consulting](http://www.lutraconsulting.co.uk/)

![](images/entries/e6d0058bbae51c52fb9fffc79d4cc459fbaf853b.webp)
### Funcionalidade: Mais configurações de simbologia definidas por dados
A interface do usuário para configurações de simbologia definidas por dados foi melhorada - movendo a opção definida por dados para próximo de cada propriedade definível por dados (em consonância com outras partes do QGIS, como as propriedades de rótulo). Além disso, muitas novas propriedades tornaram-se definíveis por dados para simbologia. Esta melhoria na interface do usuário também fornece uma maneira de ver imediatamente se uma substituição definida por dados está definida, bem como um acesso mais fácil às configurações definidas por dados.

![](images/entries/1af9b133ea80a4469e9be81107449b0e22df442b.webp)
### Funcionalidade: Exportação DXF: melhora a exportação de símbolos de marcador
A funcionalidade do exportador para arquivos DXF foi melhorada, com melhor fidelidade dos símbolos de marcador exportados em relação à simbologia original do QGIS.
### Funcionalidade: Rotação de mapa na tela, rotação melhorada no compositor
Esta versão inclui suporte preliminar para rotação na tela do mapa. Você pode rotacionar a tela usando o novo elemento de rotação na barra de status. O suporte à rotação também foi estendido para o compositor de mapas para que ele gerencie corretamente a rotulagem e a simbologia, etc.

**Esta funcionalidade foi financiada por:** [Japan Space Imaging Corporation (JSI)](http://www.spaceimaging.co.jp/)

**Este recurso foi desenvolvido por:** [Faunalia](http://www.faunalia.eu/)

![](images/entries/b655549a3336c2fb16eef87f6f30fe50f5abe9f9.webp)
## Interfaçe de usuário
### Funcionalidade: Melhoria/consistência na seleção de projeção
Todos os diálogos agora usam um elemento de seleção de projeção consistente, que permite selecionar rapidamente entre projeções usadas recentemente e padrão do projeto/QGIS.

![](images/entries/7a9b103d6b537f8fd6d2c53b81dc4f9a2e3f736c.webp)

.

{{<content-end >}}
