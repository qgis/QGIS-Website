---
HasBanner: false
draft: false
releaseDate: '2021-06-18'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.20
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.20{#changelog320 }
![image1](images/projects/712c5f48a25ce79a413e9cc34336e05100b7f0c1.png)

Data de lançamento: 2021-06-18

O QGIS 3.20 Odense apresenta uma tela inicial que exibe uma seção do [mapa mais antigo](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object80440/en/) da terceira maior cidade da Dinamarca, [Odense](https://en.wikipedia.org/wiki/Odense), datado de 1593. O mapa foi publicado por [Georg Braun](https://en.wikipedia.org/wiki/Georg_Braun) (1541-1622) na obra *Civitates orbis terrarum* (Cidades do Mundo). Os mapas de Georg Braun são todos belos e foram, para a época, produzidos em um alto nível cartográfico. O *Civitates orbis terrarum* foi por muito tempo a principal fonte de mapas das cidades do mundo, como [Paris](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62269/en/), [Londres](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62684/en/), [Cidade do México](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62261/en/) e [Aden](http://www5.kb.dk/maps/kortsa/2012/jul/kortatlas/object62257/en/).

O nome Odense significa literalmente "templo de Odin", e o local pode ter sido originalmente um santuário para o deus pagão Odin. No canto inferior esquerdo do mapa, você vê as ruínas de uma das grandes fortalezas em anel da Era Viking, que foram construídas na Dinamarca pelo rei viking dinamarquês [Harald Bluetooth](https://en.wikipedia.org/wiki/Harald_Bluetooth) (falecido c. 985/86). A fortaleza em anel em Odense é chamada de [Nonnebakken](https://odensebysmuseer.dk/nonnebakken-the-viking-ring-fortress-in-time-and-space/?lang=en).

Esta versão introduz uma série de mudanças sutis e atualizações de estabilidade, reforçando o vasto catálogo de recursos de ponta introduzidos em versões recentes do QGIS. Estão incluídas nesta versão inúmeras melhorias no gerenciamento de dados, com algumas alterações avançadas no gerenciamento e na exibição de sistemas de SRC e informações de projeção. Entre essas melhorias no gerenciamento de SRC estão o suporte básico para época de coordenadas de sistemas de SRC dinâmicos e avisos avançados de integridade de precisão, posicionando firmemente o QGIS 3.20 na vanguarda do SIG e das práticas de gerenciamento de dados para sistemas de alta precisão.

Além disso, os usuários podem esperar um gerenciamento e manuseio aprimorados de metadados para determinados tipos de dados e metadados. Outro destaque importante é a integração nativa do serviço de geocodificação [nominatim](https://nominatim.org/), que permitirá aos usuários pesquisar locais e endereços usando dados do projeto OpenStreetMap diretamente na barra de localização do QGIS.

A comunidade do QGIS também viu um aumento na atividade no [QGIS HUB](https://plugins.qgis.org/), bem como nos Dias Abertos Virtuais do QGIS, com o [Dia Aberto de Ponta (Cutting Edge Open Day)](https://github.com/qgis/qgis/wiki/QHF-May-2021) exibindo uma série de demonstrações que aproveitam a rica funcionalidade do QGIS introduzida em lançamentos mais recentes.

Gostaríamos também de estender um grande agradecimento aos desenvolvedores, documentadores, testadores e a todas as muitas pessoas que voluntariam seu tempo e esforço (ou financiam pessoas para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, visite [QGIS.ORG](https://www.qgis.org/) e dê uma mãozinha!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras grandes e pequenas para o projeto pode ser vista em nossa [lista de doadores](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, visite nossa [página de membros mantenedores](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships) para obter detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa de patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" >}}

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - na verdade, queremos encorajar pessoas a usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Geral
### Funcionalidade: Opções adicionais para abrir tabelas de atributos
Os atalhos disponíveis anteriormente para abrir tabelas de atributos, usando filtros para exibir apenas os itens selecionados ou os itens visíveis na tela, foram integrados à barra de ferramentas de menu para facilitar o uso e melhorar a experiência do usuário, especialmente ao trabalhar com grandes conjuntos de dados.

![image2](images/entries/571fda8da2dc36cc6032354e4249ac9f642aad02.webp)

Este recurso foi desenvolvido por [Raymond Nijssen](https://github.com/raymondnijssen)
### Funcionalidade: Definir tamanho para todas as colunas na tabela de atributos
A capacidade existente de "Definir largura" e "Dimensionar automaticamente" para colunas foi estendida para aplicar o redimensionamento de um campo a todas as colunas.

Isso inclui a capacidade de definir uma largura fixa ou "Dimensionar automaticamente" todas as colunas. Essas ações estão disponíveis no menu de contexto do cabeçalho da tabela de atributos, que pode ser acessado clicando com o botão direito em um cabeçalho de campo.

![image3](images/entries/424dea8c61279f20c7f3ca5bf3cd13c21f999987.webp)

Este recurso foi desenvolvido por [Ben Wirf](https://github.com/benwirf)
### Funcionalidade: Exportação/importação de configurações de autenticação facilitada
A partir do QGIS 3.20, os usuários agora podem exportar e importar facilmente configurações de autenticação por meio de um par de ações no painel de autenticação das configurações do QGIS. As configurações exportadas podem ser protegidas por senha para evitar o vazamento de informações sensíveis.

Isso facilita muito o compartilhamento de várias configurações de autenticação entre vários usuários do QGIS, especialmente quando se trata de métodos de configuração mais complexos, como o oauth2.

Este recurso foi financiado por Ville d'Yverdon-les-Bains

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
## Temporal
### Funcionalidade: Etapas de navegação temporal
Uma opção de etapa de navegação temporal para "carimbos de data/hora de origem" foi adicionada ao controlador temporal. Quando selecionada, isso faz com que a navegação temporal avance entre todos os intervalos de tempo disponíveis das camadas no projeto. É útil quando um projeto contém camadas com tempos disponíveis não contínuos, como um serviço WMS-T que fornece imagens disponíveis em datas irregulares. Esta opção permitirá que os usuários avancem apenas entre os intervalos de tempo onde a próxima imagem disponível é mostrada.

![image4](images/entries/09959743079b809c8969b49f5fbbffe774aeb644.gif)

Este recurso foi financiado por Natural resources Canada Contract: 3000720707

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Funcionalidade: Configurações WMS-T aprimoradas
As configurações WMS-T foram simplificadas e controles foram introduzidos para facilitar a seleção do tempo desejado para alguns provedores.

As alterações foram feitas para alcançar os seguintes resultados:
- Tornar mais claro exatamente o que cada uma das configurações controla
- Tornar a interação e as relações entre as várias configurações mais claras
- Tornar óbvio quais configurações se aplicam, independentemente de a camada ser controlada pelo controlador temporal ou se as configurações se relacionam apenas a camadas WMS-T estáticas
- Para servidores que expõem um conjunto não contínuo de instâncias de data e hora, em vez de um intervalo de datas, uma caixa de combinação é fornecida, eliminando a necessidade de inserir manualmente datas válidas

Exemplo de configurações com um servidor expondo um intervalo de datas disponíveis:

![available](images/entries/5959d2a149797fdbd8108653dad86b4ba93d54a1.gif)

Exemplo de configurações com um servidor expondo apenas uma lista de instâncias de data e hora disponíveis:

![datetime](images/entries/f8d2510c5cdf7241f1ed61a9bdd0211f1d6fb0f7.gif)

![image7](images/entries/f8ab8c722dde210f851f838752916bfe76147420.webp)

Este recurso foi financiado por Natural resources Canada Contract: 3000720707

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Navegação temporal horizontal com a roda do mouse
A rolagem horizontal usando a roda do mouse (onde suportado) com o cursor na tela do mapa permitirá que os usuários naveguem, ou \"limpem\", o controle deslizante de navegação temporal para frente e para trás

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Ferramentas de mapa
### Recurso: Integração do Geocodificador Nominatim
O Geocodificador Nominatim agora está integrado nativamente ao QGIS de fábrica! O QGIS fornece um filtro do localizador Nominatim, bem como a ferramenta de processamento \"Geocodificador Nominatim em lote\" para a geocodificação em lote de locais.

*Filtro do localizador Nominatim*

O elemento da barra do localizador do QGIS (por padrão, uma barra de pesquisa no canto inferior esquerdo CTRL+K) agora oferece suporte a pesquisas de geocodificação do Nominatim usando o prefixo \'\>\'.

Os usuários agora podem pesquisar locais usando o formato `> search string` no localizador e receberão uma seleção de resultados. Selecionar um resultado de pesquisa reposicionará a extensão da tela nesse local.

*Geocodificador Nominatim em lote*

Além disso, um novo algoritmo \"Geocodificador Nominatim em lote\" foi adicionado à caixa de ferramentas de processamento do QGIS em Ferramentas vetoriais, permitindo que os usuários geocodifiquem vários locais de uma só vez.

O Nominatim é um serviço de geocodificação que utiliza dados do projeto OpenStreetMap. Limitações de uso e limites de taxa - 1 consulta por segundo - aplicam-se em conformidade com as políticas de uso da OpenStreetMap Foundation (OSMF), e os dados são fornecidos sob os termos da licença ODbL. Além disso, as consultas ao serviço Nominatim podem incluir informações de telemetria.

Disponibilizar este excelente serviço de geocodificador por padrão não teria sido possível sem a generosidade e a participação da OSMF.

![image8](images/entries/bd1b0900b9e2b2756dbc9c9aa90f8b8f34ef166e.gif)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Interfaçe de usuário
### Recurso: Melhorias no diálogo de histórico do Processamento
O diálogo de histórico do processamento passou por uma série de melhorias na interface de usuário, incluindo o reagrupamento de algoritmos em estruturas de pastas significativas e o uso de ícones de algoritmos individuais. Procurar aquele algoritmo que você executou na semana passada nunca foi tão fácil!

![image9](images/entries/4e8fa82827363fa9b82ed5b79c1b84f12a220465.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: Ícones de camada de mapa no diálogo do construtor de expressões
O diálogo do Construtor de Expressões agora exibe ícones de camada de mapa ao lado da lista de camadas sob o grupo principal \'Camadas do Mapa\'. Isso acelera a busca pela lista e fornece contexto adicional.

![image10](images/entries/2128b48e7c773959e0305181db1b4da9c917889d.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: Filtragem no navegador SVG
A interface do navegador SVG agora oferece suporte a filtragem simples baseada em texto, permitindo que os usuários filtrem as imagens SVG disponíveis com base em uma determinada string de pesquisa.

![image11](images/entries/3e4dfa0a3e25db1821ae914eeec5c34d7c125ebf.gif)

Este recurso foi desenvolvido por [Denis Rouzaud](https://github.com/3nids)
## Simbologia
### Recurso: Tipo de camada de símbolo de linha interpolada para camadas vetoriais
O QGIS fornece um novo tipo de camada de símbolo \"Linha interpolada\", que resulta na renderização de uma linha com variação de cor e/ou largura.

Este símbolo é altamente configurável e permite aos usuários associar atributos ou expressões a cada extremidade de linha ou curva, entre outras opções de configuração. Os valores são interpolados ao longo da string de linha entre as extremidades. A cor é configurada com um elemento de sombreamento de gradiente de cores.

![image12](images/entries/ebfd1d989cdb0d61ab56ab5a629a82a716446666.gif)

Este recurso foi financiado por [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Este recurso foi desenvolvido por [Vincent Cloarec](https://github.com/vcloarec)
### Recurso: Aparar o símbolo de linha simples
Foi adicionada uma opção para aparar o início e o fim de símbolos de linha simples, permitindo que a renderização da linha apare a primeira e a última seção de uma linha a uma distância configurada pelo usuário. É útil para criar símbolos complexos onde uma camada de linha não deve sobrepor camadas de símbolos de marcador colocadas nas posições inicial ou final de uma feição de linha, como em rotas de transporte. A distância de aparagem suporta uma variedade de unidades, incluindo uma porcentagem do comprimento total da linha, e também pode ser configurada como uma propriedade definida por dados.

Uma galeria de exemplos desta funcionalidade em uso:

![image13](images/entries/f0cad8bbc2de6c44b22c4875c45ed6e24e9f4bf6.webp)

![image14](images/entries/14f48f5bcc891d1c97a8b187f53bb21c6dd6dff6.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Novo renderizador \"Estilização incorporada\" com suporte a estilos de feição OGR
Um novo renderizador \"Estilização incorporada\" foi adicionado, o qual expõe estilos de feição OGR, permitindo que o QGIS simbolize automaticamente dados de certos tipos de dados que possuem informações de estilo integradas, como arquivos KML ou TAB.

Este recurso implementa o [QEP-209](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/209)

O suporte deve se estender automaticamente a todos os drivers GDAL que implementam a API de estilo de feição OGR.

Atualmente, oferece suporte apenas à conversão de símbolos de linha, mas o suporte a símbolos de ponto e polígono está em desenvolvimento.

![image15](images/entries/44767fa890705c09d9c4b21b998807c7999ddde4.gif)

Esta funcionalidade também oferece suporte à conversão direta de renderizadores de símbolos incorporados em renderizadores categorizados ou baseados em regras. Isso permite que o QGIS crie automaticamente categorias ou regras que definem a simbologia com base nos IDs de feição relevantes:

![image16](images/entries/3a408fbcff1ee8d5889c3fe30c0d9d831b050698.gif)

![image17](images/entries/be73e288ed1f46860868a6ae49e7d1f8604082b9.webp)

Este recurso foi financiado pelo grupo de usuários do QGIS da Dinamarca

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Novas formas e estilos de término para marcadores de elipse
Várias formas novas - semi-arco e sinais de seta - foram adicionadas à camada de símbolos de marcador de elipse, bem como uma configuração para modificar o estilo de término para formas de elipse apenas com contorno.

![image18](images/entries/3b34a6b8ceb5cad5a423a10562511457c0c21396.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: Definir estilos de término para marcadores simples
O QGIS agora permite que o estilo de término da caneta (ou extremidade da linha) seja definido para camadas de símbolos de marcadores simples, o que é útil para símbolos apenas de contorno, como marcadores de cruz e ponta de seta, onde é benéfico permitir o uso de términos redondos em vez de términos quadrados.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Permitir que o estilo de término da caneta seja definido para camadas de símbolos de marcadores de elipse
Os marcadores de elipse agora também incluem suporte para modificar os estilos de término da caneta (extremidade da linha)

![image19](images/entries/5d01d2759751cf797586797a74beea3c9561677d.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Variável de anéis de polígono \@geometry_ring_num
Uma nova variável, `@geometry_ring_num`, foi adicionada para estilização definida por dados ao renderizar anéis de polígono. A variável está disponível sempre que um contorno de polígono é renderizado, como uma linha simples ou linha de marcador. Esta propriedade definida por dados será definida como 0 para o anel exterior e incrementada de acordo (1, 2, 3... etc) para os anéis interiores sucessivos.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Rótulo
### Recurso: Símbolos de preenchimento para escudos de fundo de etiquetas
Os escudos de etiquetas agora podem usar símbolos de preenchimento para as formas de retângulo, quadrado, círculo e elipse.

Isso vai além da capacidade disponível anteriormente para que esses escudos utilizassem preenchimento e traço simples, e concede a capacidade de aproveitar os recursos completos de simbologia do QGIS para a renderização de escudos, incluindo a utilização de "estilos salvos".

![image20](images/entries/5698488e5fae8bdd876dfe754b56bfad0c3fd950.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Configurações do modo de mesclagem para chamadas de legenda
As chamadas de legenda agora podem aproveitar os modos de mesclagem avançados do QGIS

![image21](images/entries/4dd84f1e0b5ec295da997ffd84fb15b2cae25b13.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Ancorar rótulos de linha por linha inteira
Em versões anteriores, quando uma posição de âncora para um rótulo de linha era calculada, o QGIS considerava apenas a extensão visível da feição. Isso afetava a posição esperada do rótulo em alguns casos, e uma nova configuração "Usar Linha Inteira" permite aos usuários configurar o comportamento de acordo com suas necessidades, de modo que toda a feição possa ser considerada antes do posicionamento do rótulo em vez de apenas a parte de uma feição que está visível no momento.

![image22](images/entries/1a1788cc98f860e53b8ba3b1b2d7ad5b0969179f.webp)

Este recurso foi financiado por Stadt Zürich

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Raio do canto da chamada em balão
Os estilos de chamada em balão agora suportam cantos arredondados com a introdução de uma opção "raio do canto", resultando na capacidade de produzir facilmente designs visualmente agradáveis.

![image23](images/entries/9c3d5b37de37e8db7168e68229a6bb3cd02138e6.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Chamadas em balão (balão de fala)
Um novo estilo de chamada "balão", ou balão de fala, é fornecido para rótulos.

![image24](images/entries/7dcb80eacfb6e10dc6b6b05a160421a93ee78d14.webp)

Este recurso foi financiado por SLYR

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Estilo de chamada de linha curva
Um novo estilo de chamada "Linha Curva" foi fornecido para criar chamadas de linha curva cartograficamente agradáveis entre os rótulos e as feições

As opções incluem:
- Selecionando uma orientação de curva específica (horário ou anti-horário)
- Opção de orientação automática que determina a orientação ideal para cada rótulo individual
- Controle sobre a quantidade de curvatura aplicada às linhas de chamada.

![curved-callout](images/entries/fd1a05c782e4e2e487a5ed876dc6c396269b0acf.gif)

![image26](images/entries/42e4e2dd600bceda0ff426996577761d9e8b1638.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Destacar pontos de início ou fim de chamada fixados
Quando a opção "mostrar rótulos fixados" está habilitada, o QGIS agora também destacará quaisquer pontos de início ou fim de chamada fixados. Isso permite que os usuários vejam imediatamente quais pontos de chamada foram colocados manualmente em relação àqueles que são colocados automaticamente.

![image27](images/entries/e1de38ee6adde2a016b8d4550111ff766211f0f7.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Criação automática de campos auxiliares de chamada
O QGIS agora gerencia automaticamente a criação de campos auxiliares de chamada ao tentar mover um ponto de início ou fim de chamada interativamente, fazendo com que a experiência do usuário para mover uma chamada siga exatamente o mesmo comportamento de mover um rótulo, evitando que o sistema force os usuários a criar campos auxiliares com antecedência.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Aderência de chamada
Ao mover interativamente uma linha de chamada, manter o botão Shift pressionado fará com que a chamada ajuste os ângulos em incrementos de 15 graus

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Atalho para alternar camadas de rótulo
Uma ação de atalho para alternar a rotulagem foi adicionada ao menu de contexto das camadas vetoriais no painel de camadas. Isso permite que os rótulos sejam ativados ou desativados rapidamente, sem perder a configuração do rótulo. Se uma camada nunca teve a rotulagem configurada e a ação for marcada, o QGIS tentará aplicar uma configuração de rotulagem simples à camada usando parâmetros padrão.

![image28](images/entries/023bb952056e1d7f41e7a06590000f17b76d6d45.gif)

Este recurso foi financiado por Natural resources Canada Contract: 3000720707

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Pontos de início e fim de chamada definidos por dados
As linhas de chamada de rótulo agora podem ter pontos iniciais e finais definidos por dados, úteis para o controle manual do posicionamento exato de linhas de chamada individuais.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Permitir que as chamadas sejam movidas interativamente usando a ferramenta Mover Rótulo
Esta alteração permite que a ferramenta interativa "Mover rótulos" também mova os pontos de extremidade da chamada, sempre que a chamada tiver campos de origem ou destino definidos por dados.

![image29](images/entries/8bb0e3614666059f3fe66065173f207d335d3800.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Nuvens de pontos
### Recurso: Suporte a conjuntos de dados remotos (EPT)
Conjuntos de dados de nuvem de pontos que foram processados para o [formato EPT](https://entwine.io/entwine-point-tile.html) podem ser carregados de servidores HTTP(S) remotos, de forma semelhante a como funcionam os mosaicos raster/vetoriais. Dessa forma, é possível acessar grandes conjuntos de dados de nuvem de pontos sem primeiro precisar baixá-los como arquivos LAS/LAZ. O formato EPT é otimizado para mosaico e transmissão contínua (streaming), portanto o QGIS baixa apenas pequenas quantidades de dados necessárias para a exibição da visualização e resolução atuais. Isso funciona nas visualizações 2D e 3D.

Se você possui conjuntos de dados de nuvem de pontos no formato LAS/LAZ, eles podem ser convertidos para EPT usando [Entwine](https://github.com/connormanning/entwine) ou [Untwine](https://github.com/hobu/untwine) (também fornecido com o QGIS).

Como usar: no Gerenciador de Fonte de Dados > aba Nuvem de Pontos > selecione "Protocolo" como o tipo de fonte e insira a URL do conjunto de dados (normalmente terminando com "ept.json").

Você pode testar com [dados LiDAR do USGS](https://usgs.entwine.io/) - basta usar o link da coluna "EPT" de um dos conjuntos de dados. Alguns exemplos de endpoints incluem:
- [Mount Baker](https://s3-us-west-2.amazonaws.com/usgs-lidar-public/USGS_LPC_WA_MtBaker_2015_LAS_2017/ept.json)
- [Dinamarca](https://na-c.entwine.io/dk/ept.json)
- [Dinamarca](https://na-c.entwine.io/dk/ept.json)
- [Netherlands AHN2](https://na-c.entwine.io/ahn/ept.json)

A propósito, cada conjunto de dados de nuvem de pontos que o QGIS carrega é processado primeiro para EPT (procure pela subpasta \"ept_XXX\" onde seus dados originais estão localizados), de modo que é possível simplesmente copiar essa pasta \"ept_XXX\" para um servidor HTTP(S) e você estará pronto para usar este recurso.

![image30](images/entries/50ed450146655afb5c6ae68f0ead344cfc9eea73.webp)

Este recurso foi financiado por [Hobu](https://hobu.co/)

Este recurso foi desenvolvido por [Belgacem Nedjima (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Layouts de Impressão
### Recurso: Opção "Converter para Texto Estático"
Ao usar rótulos dinâmicos ou baseados em expressão, os usuários agora podem selecionar a opção "Converter para Texto Estático" que foi adicionada ao menu suspenso próximo a "Inserir/Editar Expressão...", no elemento de propriedades do rótulo do layout.

Esta opção avaliará e substituirá quaisquer partes dinâmicas do conteúdo de um rótulo pelos seus valores atuais.

Isso fornece uma maneira fácil de converter rótulos dinâmicos em estáticos, para que os usuários possam ajustar manualmente os resultados quando necessário.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Melhoria nas camadas XYZ pré-visualizadas em elementos de mapa
O tratamento de camadas XYZ pré-visualizadas em elementos de mapa do layout foi aprimorado para garantir que seus níveis de zoom de mosaico correspondam aos do layout exportado ao aplicar zoom in e zoom out na caixa de diálogo do designer de layout. Os usuários agora podem refinar mais facilmente o posicionamento de seus elementos (rótulos, legenda, imagens, etc.) em relação a uma pré-visualização de mapa que corresponda melhor à saída desejada.

Este recurso foi financiado por Kanton Zug - Amt für Raum und Verkehr (ARV)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
## Expressões
### Feição: Função length3D
Uma função "length3D" foi adicionada para retornar o comprimento 3D de uma geometria do tipo LineGeometry. Isso calcula o comprimento 3D cartesiano de um objeto de linha geométrica. Se a geometria não for um objeto de linha 3D, ela retornará seu comprimento 2D.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Funções estendidas de expressão de matriz
As seguintes expressões de matriz foram adicionadas:
- contar_matriz
- matriz_priorizar
- array_replace

Este recurso foi financiado pelo Cantão de Lucerna

Este recurso foi desenvolvido por [Damiano Lombardi](https://github.com/domi4484)
### Feição: Função de expressão de Tipo MIME
A nova função de expressão `mime_type( bytes )` retorna o Tipo MIME, ou [Tipo de mídia](https://en.wikipedia.org/wiki/Media_type), de um objeto de bytes de entrada

![image31](images/entries/c6aa4689915ec3337efac4284ed39a15e8cadddf.webp)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Digitalização
### Recurso: Selecionar atributos da geometria maior ao mesclar
Um botão para selecionar atributos da geometria maior foi adicionado ao diálogo de confirmação ao usar as ferramentas de edição de mesclagem de feições para camadas de polígonos e linhas.

![image32](images/entries/e27a6a42f878cdfec87021d53241457aa1d8845f.webp)

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
### Recurso: Modo de vetorização contínua
Quando o modo de vetorização contínua está ativo, os pontos são adicionados automaticamente seguindo o movimento do cursor do mouse, proporcionando uma experiência do tipo "desenho à mão livre".

O uso da tecla "R" durante as operações de vetorização alternará entre a vetorização contínua e a vetorização normal (ou string circular).

Funciona com várias ferramentas de mapa, incluindo a criação de novas feições de linha ou polígono, adicionar anel, adicionar parte, remodelar, dividir feições, dividir partes e muito mais.

![image33](images/entries/854b65b029335216c7e37c89168389f945e62fe2.gif)

Este recurso foi financiado por Natural resources Canada Contract: 3000720707

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Nova opção de snapping "Extremidades de Linha"
Quando ativado, este modo de snapping aplica-se apenas ao vértice inicial ou final das linhas. Ao aplicar snapping a uma camada de polígono, o snap ocorrerá apenas no primeiro vértice dos anéis.

Este recurso foi financiado por Natural resources Canada Contract: 3000720707

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Selecionar vértices por polígono
Os usuários agora podem usar o botão ALT para selecionar vértices por polígono durante a vetorização.

Isso deve melhorar a experiência do usuário na seleção de vértices específicos usando a ferramenta de vértice, reduzindo a necessidade de várias passagens usando as funções SHIFT ou CTRL para adicionar e remover vértices da seleção atual.

Isso também reduz a necessidade de girar criativamente a tela do mapa para alinhar os vértices para seleção e fornece um processo de edição aprimorado, como para selecionar os vértices de uma estrada curva ao longo de um único lado.

Esta função suporta as seguintes operações de uso:
- Alt+clique usando a ferramenta de vértice para iniciar a vetorização de um polígono.
- Backspace/delete remove o último vértice do polígono elástico (rubberband) adicionado.
- Esc cancela o modo de seleção de polígono, assim como o backspace/exclusão de todos os vértices do polígono elástico.
- O clique com o botão direito finaliza a vetorização do polígono e seleciona todos os vértices dentro do polígono elástico.
- Clique com o botão direito finaliza a vetorização do polígono e seleciona todos os vértices dentro do polígono elástico.

![image34](images/entries/d4a70011e9064862c99827f5b940805dd2d45182.gif)

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
## Gestão de dados
### Recurso: Ícone de aviso na árvore de camadas para camadas com imprecisões de SRC
Uma nova opção "Mostrar avisos de precisão de SRC para camadas na legenda do projeto" é fornecida que, quando verificada, exibirá um novo ícone de aviso identificando quaisquer camadas com um SRC que seja identificado como tendo problemas de precisão.

Exemplos de camadas de baixa precisão podem incluir aquelas com um SRC dinâmico sem nenhuma época de coordenadas disponível, ou um SRC baseado em um conjunto de datum (datum ensemble) cuja precisão excede o limite definido pelo usuário.

Esta opção é desabilitada por padrão e projetada para uso em engenharia, BIM e outras indústrias onde imprecisões em nível de metro/submetro são muito perigosas.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Suporte básico para época de coordenadas de SRC dinâmico
O suporte básico para a época de coordenadas de SRC dinâmico (não fixo à placa) foi adicionado em alinhamento com as atualizações relevantes para o [GDAL](https://github.com/OSGeo/gdal/pull/3810).

O QGIS adicionou suporte para respeitar a época de coordenadas de origem ou destino ao transformar para ou de um SRC dinâmico.

Se uma transformação de SRC dinâmico para SRC dinâmico em épocas diferentes for tentada, o que atualmente não é suportado pelo PROJ, uma mensagem de aviso voltada para o usuário será exibida informando que os resultados podem ser enganosos e não devem ser usados para trabalhos de alta precisão.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Melhorias nas informações de projeção
Várias melhorias foram feitas no tratamento e representação de informações de projeção no QGIS, incluindo:
- A adição de uma API para recuperar detalhes de operação do PROJ para SRCs
- A capacidade de mostrar informações estendidas sobre o SRC de uma camada na aba de informações das propriedades da camada, incluindo avisos de precisão
- A adição de uma variável `@map_crs_projection`, para recuperar um nome amigável da projeção de um mapa (p.ex. "Albers Equal Area")

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Avisos de SRC de conjunto de datum (datum ensemble)
O QGIS agora mostra um aviso no elemento de seleção de projeção quando um SRC baseado em um conjunto de datum é selecionado, avisando o usuário de que há uma falta inerente de precisão no SRC selecionado.

![image35](images/entries/b99e932e308d3b6d2b3868a88f3528386adb3d1f.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Persistir metadados da camada em exportações de arquivos vetoriais
Uma caixa de seleção "persistir metadados da camada" foi adicionada ao diálogo de exportação de arquivo vetorial. Quando marcada, qualquer metadado de camada presente na camada de origem será copiado e armazenado no arquivo de destino.

Esta funcionalidade é habilitada por padrão e garante que os metadados sejam transferidos adequadamente para itens recém-criados, o que é especialmente eficaz ao utilizar o formato GPKG.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Notas de camada
O QGIS agora suporta "notas de camada", que podem ser criadas através da ação "Adicionar notas de camada" no menu de contexto da camada.

Essas notas são salvas por camada, por projeto. Elas podem ser usadas como um local para armazenar mensagens importantes para usuários do projeto, como listas de tarefas, instruções de processamento ou gerenciamento, ou qualquer outro metadado arbitrário baseado em texto.

Um ícone indicador de bloco de notas no painel de camadas identifica camadas que possuem notas anexadas. Clicar no ícone indicador de notas abrirá a nota para edição.

Este recurso foi discutido em [QEP-206](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/206)

Essas notas podem ser copiadas e coladas usando a metodologia tradicional de copiar/colar para transferir estilos entre camadas no QGIS.

Notas de camada também são suportadas e armazenadas em arquivos QML (Estilo QGIS) e QLR (Definição de Camada QGIS).

![image36](images/entries/250d188c3987a1247b9e3a414d5d72c9c681b0ad.webp)

Este recurso foi financiado por Alta Ehf

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Carregar automaticamente metadados .shp.xml
O QGIS agora carregará e converterá automaticamente os metadados ESRI armazenados usando um arquivo auxiliar .shp.xml. Onde os dados do shapefile são carregados e esses arquivos de metadados estão presentes, eles serão carregados automaticamente, com os metadados da camada disponíveis preenchidos de acordo.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Traduzir automaticamente dados de camada de Filegeodatabases da ESRI para metadados de camada do QGIS
Ao carregar dados de um arquivo .gdb, o QGIS tentará automaticamente traduzir o máximo possível dos metadados originais da ESRI para os metadados do QGIS, de modo que fiquem imediatamente disponíveis para uso.

Este recurso foi financiado por North Road / SLYR

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Ler domínios de campos a partir de conjuntos de dados
Para formatos que suportam a definição embutida de domínios de campos (atualmente GPKG e GDB), o QGIS converte automaticamente o domínio de campo embutido para a configuração de editor equivalente do QGIS para o campo.

Isso significa que GPKG/GDB com domínios de campos codificados serão carregados automaticamente no QGIS com sua configuração correta de elemento de Mapa de Valores intacta, para que os usuários vejam descrições para os valores dos campos em vez de códigos brutos. Campos com um domínio do tipo intervalo (mín/máx) também serão traduzidos para o elemento de intervalo correspondente.

Este recurso foi financiado por North Road

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Permitir o carregamento de camadas GPKG com o tipo GEOMETRY
O GeoPackage suporta camadas com um tipo genérico \"geometry\"; com a versão 3.20 do QGIS, agora é possível carregá-las e especificar o tipo de geometria solicitado no carregamento, assim como no PostGIS.

![image37](images/entries/a37aab7ea49b4870a931206e88811ebabcff6546.webp)

Este recurso foi desenvolvido por [Marco Bernasocchi (OPENGIS.ch)](https://www.opengis.ch)
### Recurso: Suporte à edição offline para tipos de campos de lista de strings e lista de números
Usuários do PostGIS, comemore: a edição offline ficou um pouco mais inteligente e agora pode manipular tipos de campos de lista de strings e lista de números.

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
## Formulários e Widgets
### Recurso: Uso por campo de últimos valores para feições recém-criadas
Foi fornecido um controle estendido sobre se os últimos valores de campo inseridos devem ser reutilizados ao criar novas feições, pois essa funcionalidade agora pode ser controlada independentemente para cada campo de atributo individual em cada camada.

Historicamente, essa funcionalidade era configurada usando uma opção global que fazia com que TODOS os valores de campo para TODAS as camadas fossem lembrados e reutilizados durante uma sessão do QGIS ao criar novas feições.

Isso permite um controle mais refinado sobre o comportamento do formulário, onde alguns valores podem ser desejáveis de reutilizar, mas outros devem ser limpos ou definidos para um valor padrão com base em uma expressão.

![image38](images/entries/73f699bdf27a1b3b35de96e7a233d12a49b585d9.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Elemento de visualização JSON
Novo elemento de visualização para exibir dados JSON de forma amigável ao usuário. Os dados podem ser exibidos como texto com destaque de sintaxe ou como uma árvore.

![image39](images/entries/1061561e58e1b0807158ab415f4a13b43589d824.gif)

Este recurso foi financiado por [Cantão de Solothurn](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/geoportal/)

Este recurso foi desenvolvido por [Damiano Lombardi](http://damiano@opengis.ch)
## Camada legenda
### Recurso: Entradas de legenda de \"etiqueta\" vetorial
O QGIS agora oferece suporte à adição de entradas de legenda para etiquetas de camada, o que exibirá o estilo da fonte e as classes de rotulagem para feições vetoriais.

Isso fornece uma entrada de legenda que permite aos usuários identificar explicitamente feições por estilo de etiqueta, mesmo quando nenhuma simbologia de feição é usada.

O controle desse comportamento é tornado acessível adicionando uma opção \"mostrar legenda da etiqueta\" à aba de legenda das propriedades da camada vetorial.

![image40](images/entries/89218cecca8823903e432b9cd1a38280cc5101a9.webp)

Este recurso foi financiado pelo Cantão de Glarus

Este recurso foi desenvolvido por [mhugent](https://github.com/mhugent)
## Processamento
### Recurso: Adicionar opção para salvar metadados de camada no algoritmo Empacotar Camadas
Esta opção adicional enriquece o algoritmo Empacotar Camadas e copiará os metadados da camada de origem para o geopackage, de modo que seja usado como o metadado padrão para a camada.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Algoritmo Propriedades da Camada Raster
Este algoritmo recupera propriedades básicas da camada raster, como o tamanho em pixels, dimensões de pixel (unidades do mapa por pixel), número de bandas e valor de sem dados (no data).

Ele destina-se ao uso como um meio de extrair essas propriedades úteis para usar como valores de entrada para outros algoritmos em um modelo, como passar os tamanhos de pixels de um raster existente para um algoritmo raster do GDAL.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Operação de conversão para raster (rasterize) aprimorada com suporte a 3D
O processo do GDAL de rasterização (vetor para raster) agora suporta dados 3D, pois agora inclui a possibilidade de usar o valor Z (elevação) de uma feição para extrair valores de gravação (burn values).

O uso desta opção indica que um valor de gravação deve ser extraído dos valores "Z" da feição. Funciona com pontos e linhas (interpolação linear ao longo de cada segmento). Para polígonos, funciona corretamente apenas se as feições forem planas (ou seja, contiverem o mesmo valor Z para todos os vértices)

Este recurso foi desenvolvido por [talledodiego](https://github.com/talledodiego)
### Recurso: Salvar opção selecionada para o algoritmo Empacotar Camadas
O algoritmo Empacotar Camadas foi modificado para suportar o salvamento apenas de feições selecionadas

Este recurso foi desenvolvido por [Stefan Conrads](https://github.com/stefancon)
### Recurso: Níveis de log para o contexto de processamento
Uma nova propriedade de nível de log foi adicionada ao QgsProcessingContext

Isso permite que os algoritmos ajustem sua saída com base no nível de registro (log).

A operação de linha de comando qgis_process recebeu a chave \--verbose para habilitar a saída de log detalhada.

Este recurso foi financiado por Recursos Naturais do Canadá Contrato: 3000720411

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Reformulação do ajuste de geometria (geometry snapper) oferece grande aumento de velocidade
Este ciclo de desenvolvimento viu uma reformulação do funcionamento interno do algoritmo de ajuste de geometria do QGIS, o que levou a um aumento significativo de velocidade. Conjuntos de dados que podiam levar mais de 10 minutos para processar agora levam menos de 10 segundos.

Este recurso foi financiado por [SwissTierras Colombia](https://www.swisstierrascolombia.com)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Feição: Adicionar uma função last_value ao Algoritmo de Agregação
A ferramenta de Processamento de agregação agora inclui uma função de agregação `last_value`, que é especialmente útil ao trabalhar com dados de entrada que possuem uma ordenação significativa.

![image41](images/entries/77afe9dba20e9134db3a1c628c5eeebab275b87a.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
## Opções de aplicativo e projeto
### Recurso: Adicionar opção global para desativar o monitoramento de diretórios
Permite que os usuários optem por desativar manualmente o monitoramento de diretórios no navegador por padrão e também fornece um mecanismo para instalações corporativas desativarem esse comportamento potencialmente indesejado.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: APIs para exportação e importação de configurações de autenticação XML
O QGIS agora fornece funções de exportação e importação para o gerenciador de autenticação do QGIS. Esta funcionalidade ainda não foi exposta através da interface do usuário. Configurações de autenticação complexas com várias opções, como OAuth2, podem opcionalmente ser criptografadas ou armazenadas em texto simples para aprimorar os fluxos de trabalho de gerenciamento de autenticação.

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Navegador
### Recurso: Cores de ícones personalizadas para pastas no navegador
O QGIS agora permite que os usuários definam uma cor de ícone personalizada para diferentes pastas no navegador. Isso efetivamente permite que os usuários "etiquetem" pastas, o que auxilia na navegação rápida de estruturas de pastas complexas no navegador.

![image42](images/entries/5135bb429434786f87aca3d2deeb980ce874ae44.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Grupo OWS removido do painel de navegação do QGIS
O grupo "OWS", não funcional e redundante, foi removido do painel de navegação do QGIS.

Este recurso foi desenvolvido por [Loïc Bartoletti](https://github.com/lbartoletti)
## Provedores de dados
### Recurso: Adicionar suporte para tipos de dados de lista de inteiros, reais e integer64 no OGR
Tipos de campo de lista adicionais foram adicionados ao driver OGR para tipos de dados suportados, como Geojson.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Estender os recursos de leitura de camada vetorial para outros tipos de camada
Embora a capacidade do QGIS de acessar informações de metadados de uma camada, como a leitura da extensão de uma camada a partir dos metadados, estivesse restrita anteriormente a camadas vetoriais, essa funcionalidade agora foi estendida para incluir vários outros tipos de camada, incluindo raster, nuvem de pontos e outros.

Este recurso foi financiado por Ifremer

Este recurso foi desenvolvido por [rldhont](https://github.com/rldhont)
## QGIS Server
### Recurso: Opacidade de camada externa
Suporte ao controle de opacidade para camadas externas/remotas servidas pelo QGIS Server

Este recurso foi desenvolvido por [mhugent](https://github.com/mhugent)
### Recurso: URL de Serviço Configurável
Opções adicionais foram adicionadas ao QGIS Server para melhorar os resultados da resposta GetCapabilities, especialmente sem a necessidade de preencher vários campos na configuração do projeto do QGIS. Essas atualizações também permitem que muitas opções sejam definidas por uma variável de ambiente ou fornecendo cabeçalhos a partir de um proxy.

As seguintes opções foram adicionadas e serão resolvidas pelo servidor na seguinte ordem:
- Valor definido no projeto por serviço.
- A variável de ambiente `<service>_SERVICE_URL`.
- A variável de ambiente `SERVICE_URL`.
- O cabeçalho personalizado `X-Qgis-<service>-Service-Url`.
- O cabeçalho personalizado `X-Qgis-Service-Url`.
- Construído a partir do cabeçalho padrão `Forwarded`.
- Construído a partir dos cabeçalhos pseudo-padrão `X-Forwarded-Host` e `X-Forwarded-Proto`.
- Construído a partir do cabeçalho padrão `Host` e do protocolo do servidor.
- Construído a partir do nome do servidor e do protocolo do servidor.

Este recurso foi desenvolvido por [Stéphane Brunner](https://github.com/sbrunner)
## Correções Importantes
### Função: Correção de bugs por Even Rouault
| Título do bug | URL (se reportado, Github) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) |
| --- | --- | --- | --- |
| aviso do compilador em QgsMeshDatasetGroupStore::readXml() | não relatado | [PR #43304](https://github.com/qgis/QGIS/pull/43304) | N/A |
| QGIS trava com o GDAL 3.3 | [#43224](https://github.com/qgis/QGIS/issues/43224) | [PR #43306](https://github.com/qgis/QGIS/pull/43306) | [PR #43323](https://github.com/qgis/QGIS/pull/43323) |
| Dados corrompidos ao excluir campo em uma camada (específica) do GeoPackage | [#42768](https://github.com/qgis/QGIS/issues/42768) | [PR #43309](https://github.com/qgis/QGIS/pull/43309) | [PR #43322](https://github.com/qgis/QGIS/pull/43322) |
| PyQGIS: O URI da camada WMS-T sem timeDimensionExtent nele faz o QGIS travar | [#43158](https://github.com/qgis/QGIS/issues/43158) | [PR #43310](https://github.com/qgis/QGIS/pull/43310) | [PR #43324](https://github.com/qgis/QGIS/pull/43324) |
| Corrupção de dados: A sobrescrita de GPKG OID/FID com falha faz com que o valor transborde para a coluna de atributo seguinte | [#42274](https://github.com/qgis/QGIS/issues/42274) | [PR #43311](https://github.com/qgis/QGIS/pull/43311) | [PR #43360](https://github.com/qgis/QGIS/pull/43360) |
| "Dividir feições" causa perda de dados | [#41283](https://github.com/qgis/QGIS/issues/41283) | [PR #43328](https://github.com/qgis/QGIS/pull/43328) | [PR #43340](https://github.com/qgis/QGIS/pull/43340) |
| Verificações de restrição de chave estrangeira são ignoradas no GPKG | [#34728](https://github.com/qgis/QGIS/issues/34728) | [PR #43330](https://github.com/qgis/QGIS/pull/43330) | Não apropriado |
| Mensagem de erro estranha do Construtor de Consulta SQL no cliente WFS | [#42985](https://github.com/qgis/QGIS/issues/42985) | [PR #43334](https://github.com/qgis/QGIS/pull/43334) | [PR #43341](https://github.com/qgis/QGIS/pull/43341) |
| Tratamento de resposta ExceptionReport do WFS 1.1.0: O QGIS procura por 'exceptionCode', mas nas especificações é o atributo 'code' | [#42196](https://github.com/qgis/QGIS/issues/42196) | [PR #43335](https://github.com/qgis/QGIS/pull/43335) | [PR #43342](https://github.com/qgis/QGIS/pull/43342) |
| A exportação da seleção de uma camada WFS grande falha | [#42049](https://github.com/qgis/QGIS/issues/42049) | [PR #43336](https://github.com/qgis/QGIS/pull/43336) | [PR #43343](https://github.com/qgis/QGIS/pull/43343) |
| WKT longo (?) faz com que a camada de texto delimitado falhe no 3.16 e 3.18 | [#43256](https://github.com/qgis/QGIS/issues/43256) | [PR #43337](https://github.com/qgis/QGIS/pull/43337) | [PR #43339](https://github.com/qgis/QGIS/pull/43339) |
| SRS incorreto ao ler uma camada PostGIS | não relatado | [PR #43338](https://github.com/qgis/QGIS/pull/43338) | Não apropriado |
| Dados de malha no formato GRIB do ERA5 | [#41809](https://github.com/qgis/QGIS/issues/41809) | [GDAL PR 3875](https://github.com/OSGeo/gdal/pull/3875) | [GDAL PR 3877](https://github.com/OSGeo/gdal/pull/3877) |
| Duas camadas filtradas do provedor OGR com o mesmo conjunto de dados de origem não restauram a contagem de feições/extensão adequada ao recarregar o projeto | [#43361](https://github.com/qgis/QGIS/issues/43361) | [PR #43372](https://github.com/qgis/QGIS/pull/43372) | [PR #43394](https://github.com/qgis/QGIS/pull/43394) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Even Rouault](https://www.spatialys.com/en/home/)
### Função: Correção de bugs por Alessandro Pasotti
| Título do bug | URL (se reportado, Github) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) |
| --- | --- | --- | --- |
| O Gerenciador de Fonte de Dados falha ao derivar o tipo exato de geometria 3D para tabelas GeometryZ do PostGIS | [#43268](https://github.com/qgis/QGIS/issues/43268) | [PR #43326](https://github.com/qgis/QGIS/pull/43326) |  |
| A formatação condicional da tabela de atributos não funciona ao usar \$geometry is NULL | [#43252](https://github.com/qgis/QGIS/issues/43252) | Funciona para mim |  |
| QgsZonalStatistics.calculateStatistics() com saídas incompletas | [#43245](https://github.com/qgis/QGIS/issues/43245) | [PR #43332](https://github.com/qgis/QGIS/pull/43332) | [PR #43378](https://github.com/qgis/QGIS/pull/43378) |
| Requisição inválida em feed.qgis.org | [#43232](https://github.com/qgis/QGIS/issues/43232) | [PR #43333](https://github.com/qgis/QGIS/pull/43333) | Não relevante |
| Servidor: WFS3/API Features - colunas/conteúdo sobrepostos em itens de dados como páginas HTML | [#42269](https://github.com/qgis/QGIS/issues/42269) | [PR #43363](https://github.com/qgis/QGIS/pull/43363) | [PR #43380](https://github.com/qgis/QGIS/pull/43380) |
| A transformação de datum usando grade gsb personalizada para camada WMS no QGIS Server não funciona | [#43072](https://github.com/qgis/QGIS/issues/43072) | [PR #43365](https://github.com/qgis/QGIS/pull/43365) | Não relevante |
| Servidor: corrigir QGIS_OPTIONS_PATH não relatado que não funciona realmente para proj | não relatado | [PR #43366](https://github.com/qgis/QGIS/pull/43366) | Não apropriado |
| Falha no GetFeatureInfo em cascata do WFS | [#42062](https://github.com/qgis/QGIS/issues/42062) | Funciona para mim |  |
| Servidor autônomo: corrigir o armazenamento de projeto não relatado que não é suportado com -p | não relatado | [PR #43381](https://github.com/qgis/QGIS/pull/43381) | [PR #43464](https://github.com/qgis/QGIS/pull/43464) |
| QGIS Server GetPrint: HIGHLIGHT_GEOM não é impresso se as camadas do mapa estiverem configuradas para seguir um tema de mapa | [#34178](https://github.com/qgis/QGIS/issues/34178) | [PR #43391](https://github.com/qgis/QGIS/pull/43391) | Arriscado |
| A contagem de feições está incorreta ao adicionar feições de uma tabela com feições de geometrias mistas | [#43199](https://github.com/qgis/QGIS/issues/43199) | Funciona para mim |  |
| Nem todos os tipos de geometria são encontrados na tabela PostGIS com tipo espacial de Geometria | [#43186](https://github.com/qgis/QGIS/issues/43186) | [PR #43419](https://github.com/qgis/QGIS/pull/43419) | Arriscado |
| Ícone não atualizado ao salvar uma camada temporária | não relatado | [PR #43431](https://github.com/qgis/QGIS/pull/43431) | [PR #43463](https://github.com/qgis/QGIS/pull/43463) |
| Corrigir lista de protocolos na configuração personalizada de ssh | não relatado | [PR #43432](https://github.com/qgis/QGIS/pull/43432) | Não apropriado |
| Interrupção com tabela definida como Mostrar Visível, junções e deixada aberta ao fechar o QGIS | [#43287](https://github.com/qgis/QGIS/issues/43287) | [PR #43434](https://github.com/qgis/QGIS/pull/43434) | Não apropriado |
| \"mostrar etiqueta\" está desativado no designer de elementos, mas a etiqueta continua sendo exibida no formulário de atributos se você usar abas no Designer de Arrastar e Soltar e o elemento de campo foi colocado em qualquer aba | [#43103](https://github.com/qgis/QGIS/issues/43103) | [PR #43435](https://github.com/qgis/QGIS/pull/43435) | A Fazer |
| O navegador adiciona camadas a projetos com um espaço inicial | [#43129](https://github.com/qgis/QGIS/issues/43129) | [PR #43436](https://github.com/qgis/QGIS/pull/43436) | Não apropriado |
| Erro em saveStyleToDatabase() ao salvar mais de uma camada em um GPKG | [#42988](https://github.com/qgis/QGIS/issues/42988) | Funciona para mim |  |
| Parâmetros do elemento não persistentes para relações no designer de D&D | [#43123](https://github.com/qgis/QGIS/issues/43123) | [PR #43468](https://github.com/qgis/QGIS/pull/43468) | Não apropriado |
| A renderização baseada em regras às vezes não mostra todos os resultados | [#43181](https://github.com/qgis/QGIS/issues/43181) | [PR #43502](https://github.com/qgis/QGIS/pull/43502) | Arriscado |
| Corrigir estatísticas de banda raster ausentes não relatadas no painel de informações | não relatado | [PR #43507](https://github.com/qgis/QGIS/pull/43507) |  |
| A calculadora raster não cria/armazena estatísticas para rasters de saída | [#42835](https://github.com/qgis/QGIS/issues/42835) | [PR #43512](https://github.com/qgis/QGIS/pull/43512) | Não é uma prioridade |
| A relação de valor do formulário de atributos não respeita o padrão da coluna | [#41951](https://github.com/qgis/QGIS/issues/41951) | Funciona para mim |  |
| A tabela de atributos na visualização de formulário pode exibir atributos \"fantasma\" | [#43477](https://github.com/qgis/QGIS/issues/43477) | [PR #43533](https://github.com/qgis/QGIS/pull/43533) | Não é uma prioridade |
| Problema na cláusula padrão de identidade do PG | <https://lists.osgeo.org/pipermail/qgis-user/2021-June/048983.html> | [PR #43529](https://github.com/qgis/QGIS/pull/43529) | Não apropriado |
| Erro no Pyqgis 3.18.3 ao adicionar camada WMS | [#43580](https://github.com/qgis/QGIS/issues/43580) | [PR #43581](https://github.com/qgis/QGIS/pull/43581) | A Fazer |
| \"Reutilizar últimos valores de atributos inseridos\" diminui a velocidade de criação de novas feições em vetor grande | [#42909](https://github.com/qgis/QGIS/issues/42909) | [PR #43584](https://github.com/qgis/QGIS/pull/43584) | A Fazer |
| A exclusão de \"todos os outros valores\" quebra a simbologia categorizada baseada em data | [#43651](https://github.com/qgis/QGIS/issues/43651) | [GDAL PR 3978](https://github.com/OSGeo/gdal/pull/3978) |  |
| Corrigir compilações de doctest da documentação | <https://github.com/qgis/QGIS-Documentation/pull/6747> | <https://github.com/qgis/QGIS-Documentation/pull/6747> | Não relevante |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.qcooperative.net/)
### Recurso: Correção de bugs por Paul Blottiere
| Título do bug | URL (se reportado, Github) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) |
| --- | --- | --- | --- |
| VERSION agora é obrigatório no WMS 1.3.0 para requisições getmap | não relatado | [PR #43459](https://github.com/qgis/QGIS/pull/43459) | [PR #43467](https://github.com/qgis/QGIS/pull/43467) |
| WMTS GetCapabilities e ordem dos eixos | [#34826](https://github.com/qgis/QGIS/issues/34826) | [PR #43280](https://github.com/qgis/QGIS/pull/43280) | [PR #43772](https://github.com/qgis/QGIS/pull/43772) |
| Usar a versão mais baixa na negociação wms | [#41051](https://github.com/qgis/QGIS/issues/41051) | [PR #41376](https://github.com/qgis/QGIS/pull/41376) | Arriscado |
| O QGIS é interrompido ao adicionar um registro a uma tabela de camada de memória (\"temporária\") em algumas circunstâncias | [#42578](https://github.com/qgis/QGIS/issues/42578) | Funciona para mim |  |
| O QGIS falha silenciosamente quando uma camada auxiliar não pode ser criada | não relatado | [PR #43543](https://github.com/qgis/QGIS/pull/43543) | [PR #43773](https://github.com/qgis/QGIS/pull/43773) |
| Não é possível salvar o armazenamento auxiliar | [#26365](https://github.com/qgis/QGIS/issues/26365) | [PR #43560](https://github.com/qgis/QGIS/pull/43560) | Arriscado |
| WMS GetFeatureInfo em camada habilitada para tempo não passa o parâmetro TIME | [#42141](https://github.com/qgis/QGIS/issues/42141) | [PR #43599](https://github.com/qgis/QGIS/pull/43599) | [PR #43774](https://github.com/qgis/QGIS/pull/43774) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Paul Blottiere](https://www.qcooperative.net/)
### Recurso: Correções de problemas por Denis Rouzaud
| Título do bug | URL (se reportado, Github) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) |
| --- | --- | --- | --- |
| Parâmetros do elemento não persistentes para relações no designer de D&D | [#43123](https://github.com/qgis/QGIS/issues/43123) | [PR #43479](https://github.com/qgis/QGIS/pull/43479) | não relevante |
| O uso de uma edição de linha somente leitura em vez de caixa combinada na referência de relação não permite adicionar um filho a partir do pai | [#42813](https://github.com/qgis/QGIS/issues/42813) | [PR #43509](https://github.com/qgis/QGIS/pull/43509) | muito arriscado / não vale a pena |
| sem formulário aberto no filtro do localizador de feições de todas as camadas (o filtro ativo possui) + mostrar formulário em vez de erro para camadas sem geometria | não relatado | [PR #43462](https://github.com/qgis/QGIS/pull/43462) | ? |
| Não é possível adicionar relações polimórficas | [#41959](https://github.com/qgis/QGIS/issues/41959) | [PR #43488](https://github.com/qgis/QGIS/pull/43488) | não relevante |
| A expressão de filtro do elemento de referência de relação no formulário de atributos não está funcionando corretamente | [#42803](https://github.com/qgis/QGIS/issues/42803) | [PR #43523](https://github.com/qgis/QGIS/pull/43523) | sim |
| corrigir o elemento de layout Imagem que não lida adequadamente com um caminho de arquivo inexistente quando fornecido com uma expressão | [#42280](https://github.com/qgis/QGIS/issues/42280) | [PR #43119](https://github.com/qgis/QGIS/pull/43119) |  |
| erro de relações: o botão de zoom para o filho desaparece | [#34477](https://github.com/qgis/QGIS/issues/34477) | Funciona para mim |  |
| Elemento Relação de valor e Referência de relação: As entradas são ordenadas embora a opção \"Ordenar por valor\" NÃO esteja verificada | [#26468](https://github.com/qgis/QGIS/issues/26468) | não tenho certeza de como corrigir isso por enquanto |  |
| Erros ao adicionar uma feição com uma relação polimórfica | [#41962](https://github.com/qgis/QGIS/issues/41962) | corrigido |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Denis Rouzaud](https://www.opengis.ch/)
### Recurso: Correção de bugs por Loïc Bartoletti
| Título do bug | URL (se reportado, Github) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) |
| --- | --- | --- | --- |
| QgsProjectionSelectionWidget::selectCrs() não pode ser sobrescrito em Python | [#43019](https://github.com/qgis/QGIS/issues/43019) | Funciona para mim. |  |
| Um erro? em FindPyQt5.py | [#41913](https://github.com/qgis/QGIS/issues/41913) | [#41913](https://github.com/qgis/QGIS/issues/41913) | não relevante |
| Faltando ícone do complemento principal Verificador de Geometria | [#42708](https://github.com/qgis/QGIS/issues/42708) | [PR #43536](https://github.com/qgis/QGIS/pull/43536) | [PR #43549](https://github.com/qgis/QGIS/pull/43549) |
| Por favor, remova o grupo OWS não funcional do navegador do QGIS | [#24841](https://github.com/qgis/QGIS/issues/24841) | [PR #43559](https://github.com/qgis/QGIS/pull/43559) | Não apropriado |
| A compilação falha com o qwtpolar externo | [#41910](https://github.com/qgis/QGIS/issues/41910) | [PR #43551](https://github.com/qgis/QGIS/pull/43551) | [PR #43583](https://github.com/qgis/QGIS/pull/43583) |
| A ferramenta Verificar geometrias não salva as alterações da ação padrão | [#42489](https://github.com/qgis/QGIS/issues/42489) | [PR #43550](https://github.com/qgis/QGIS/pull/43550) | [PR #43568](https://github.com/qgis/QGIS/pull/43568) |
| Local de saída do erro incorreto ao usar Verificar validade em dados com determinado tipo de erro 3D | [#43582](https://github.com/qgis/QGIS/issues/43582) | [PR #43588](https://github.com/qgis/QGIS/pull/43588) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Loïc Bartoletti](https://www.oslandia.com/)
### Função: Correção de bugs por Julien Cabieces
| Título do bug | URL (se reportado, Github) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) |
| --- | --- | --- | --- |
| Tabelas PostgreSQL com campos intarray como chave primária causam problemas em scripts python | [#42778](https://github.com/qgis/QGIS/issues/42778) | [PR #43493](https://github.com/qgis/QGIS/pull/43493) | [PR #43510](https://github.com/qgis/QGIS/pull/43510) |
| Não é possível instanciar QgsFeatureFilterModel usando PyQGIS | [#42488](https://github.com/qgis/QGIS/issues/42488) | [PR #43494](https://github.com/qgis/QGIS/pull/43494) | [PR #43516](https://github.com/qgis/QGIS/pull/43516) |
| O QGIS trava ao carregar o arquivo ui | [#42379](https://github.com/qgis/QGIS/issues/42379) | Trabalhando |  |
| Campo QvariantList, nada na tabela de atributos quando há um único valor na lista | [#33108](https://github.com/qgis/QGIS/issues/33108) | [PR #43508](https://github.com/qgis/QGIS/pull/43508) | [PR #43530](https://github.com/qgis/QGIS/pull/43530) |
| Copiar SRC para a área de transferência ao copiar feições selecionadas | [#40117](https://github.com/qgis/QGIS/issues/40117) | [PR #43527](https://github.com/qgis/QGIS/pull/43527) | [PR #43532](https://github.com/qgis/QGIS/pull/43532) |
| Abrir tarefa de execução (conexão) torna impossível fechar o QGIS | [#40001](https://github.com/qgis/QGIS/issues/40001) | [PR #43587](https://github.com/qgis/QGIS/pull/43587) |  |
| O gerenciador de complementos não funciona com proxy | [#43284](https://github.com/qgis/QGIS/issues/43284) | Comentários |  |
| O formulário falha ao inicializar \$geometry | [#34791](https://github.com/qgis/QGIS/issues/34791) | [PR #43617](https://github.com/qgis/QGIS/pull/43617) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Julien Cabieces](https://www.oslandia.com/)
### Recurso: Correção de bugs por Peter Petrik
| Título do bug | URL (se reportado, Github) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) |
| --- | --- | --- | --- |
| Senhas não podem ser salvas no chaveiro (keychain) no macOS com o QGIS 3.16 | [#40541](https://github.com/qgis/QGIS/issues/40541) | comentários |  |
| perfil com erro faz com que duas instâncias sejam iniciadas | [#29379](https://github.com/qgis/QGIS/issues/29379) | não é mais um problema |  |
| Erro de inicialização do complemento GRASS no macOS | [#41782](https://github.com/qgis/QGIS/issues/41782) | Funciona para mim. |  |
| O Gerenciador de Fonte de Dados identifica incorretamente a extensão raster do PostGIS no macOS | [#43042](https://github.com/qgis/QGIS/issues/43042) | investigação |  |
| Interrupção com nuvens de pontos ao aplicar zoom no visualizador 3D [Mac] | [#41903](https://github.com/qgis/QGIS/issues/41903) | [PR #43743](https://github.com/qgis/QGIS/pull/43743) | não relevante |
| Interrupção ao marcar a opção \"Mostrar caixas delimitadoras\" nas configurações de visualização 3D | [#40766](https://github.com/qgis/QGIS/issues/40766) | [PR #43755](https://github.com/qgis/QGIS/pull/43755) | backport_bot |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Função: Correção de bugs por Nyall Dawson
| Título do bug | URL (se reportado, Github) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) |
| --- | --- | --- | --- |
| Correção: a varredura do painel de navegação em locais remotos pode travar o QGIS | muitos PRs |  |  |
| [3d] Corrigir a renderização de linhas curvas usando o renderizador de linha simples | não relatado | [Commit 700390a](https://github.com/qgis/QGIS/commit/700390abff6928636de010c49746a10129c215eb) |  |
| Corrigir a pré-visualização da camada através do painel de navegação | [#43303](https://github.com/qgis/QGIS/issues/43303) | [Commit 7bf85a0](https://github.com/qgis/QGIS/commit/7bf85a0cccc105208a0a9563396ad8ca10a38810) |  |
| [expressões] Corrigir a avaliação de round(...) onde o valor de entrada é uma string contendo um número decimal | [#36467](https://github.com/qgis/QGIS/issues/36467) | [Commit 42c2061](https://github.com/qgis/QGIS/commit/42c2061c5418bbcfa2fde8aac35486ac7fcb26b1) |  |
| Corrigir a perda de configurações de mascaramento de etiquetas para camadas com caracteres \",\" ou \";\" no texto | [#37473](https://github.com/qgis/QGIS/issues/37473) | [Commit 3d4e2f4](https://github.com/qgis/QGIS/commit/3d4e2f460f5ca04a469a2549c69b96dea889b174) |  |
| Corrigir mascaramento de símbolos órfãos que pode forçar a rasterização de mapas | não relatado | [Commit ffc500d](https://github.com/qgis/QGIS/commit/ffc500d79de02d9f83d36a8fa40b4436079be04d) |  |
| Corrigir a seleção de feições que usam variáveis em regras de filtro | [#42006](https://github.com/qgis/QGIS/issues/42006) | [Commit d41c234](https://github.com/qgis/QGIS/commit/d41c2342676098e9c9991305711b9eea748bb858) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| [etiquetagem] Usar por padrão \"a partir dos limites do símbolo\" para o posicionamento de etiquetas de pontos cartográficos | [#25866](https://github.com/qgis/QGIS/issues/25866) | [Commit 4ad5d36](https://github.com/qgis/QGIS/commit/4ad5d36d93df8eaf0105aed2c9918197f5bf67ef) |  |
| Corrigir o construtor PyQGIS QgsLineString para aceitar apenas listas de QgsPoint, e não QgsPointXY como indicado pela documentação | [#43200](https://github.com/qgis/QGIS/issues/43200) | [Commit 2b6c3c1](https://github.com/qgis/QGIS/commit/2b6c3c1db2cc3c8214a6c019c2c044b8bae712f2) |  |
| Corrigir interrupção ao alterar os níveis dos símbolos através da doca de estilo | [#42671](https://github.com/qgis/QGIS/issues/42671) | [Commit f3f4c17](https://github.com/qgis/QGIS/commit/f3f4c17c5fa1d71670d505a2938da2345c683909) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Permitir limpar botões definidos por dados que estão definidos para campos inexistentes | não relatado | [Commit ee03ad5](https://github.com/qgis/QGIS/commit/ee03ad5991094ec975118c986075d0e830dec469) |  |
| [processamento] A entrada Python no diálogo de histórico deve ser a linha processing.run, e não processing.execAlgorithmDialog | não relatado | [Commit 61ac64c](https://github.com/qgis/QGIS/commit/61ac64c5a146adc72d38eaf5ab3fe35a6f51be20) |  |
| Não tentar renderizar símbolos de marcadores de fonte em tamanhos de fonte massivos, evitar interrupções | [#42270](https://github.com/qgis/QGIS/issues/42270) | [Commit 12d1078](https://github.com/qgis/QGIS/commit/12d1078a8bc11caef7002629e6315cf50522e732) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Corrigir indisponibilidade de Qgis::MessageLevel::None no PyQGIS | [#42996](https://github.com/qgis/QGIS/issues/42996) | [Commit 02266ef](https://github.com/qgis/QGIS/commit/02266ef8e66ef6613d27e7818e0e7adf0d5a3271) |  |
| Corrigir inclusão incorreta dos limites de camadas de símbolos desativadas nos limites do símbolo do marcador | não relatado | [Commit ca54e8f](https://github.com/qgis/QGIS/commit/ca54e8f8520453954e06e4d91adbd375287ddadd) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Corrigir travamento ao renderizar camadas unidas | [#38551](https://github.com/qgis/QGIS/issues/38551) | [Commit ca00377](https://github.com/qgis/QGIS/commit/ca00377027dc7ae6066d8ca5fc3da35ad46dd7c2) | [Commit cdbf722](https://github.com/qgis/QGIS/commit/cdbf7224f716a7272e89239895ae254d2ee31bcd) |
| [temporal] Corrigir animações quebradas quando um valor de intervalo não inteiro é usado (p.ex. 1.5 horas) | não relatado | [Commit 81ec79c](https://github.com/qgis/QGIS/commit/81ec79c0e5d31f0e56413fdb01af320fbc00c564) |  |
| Corrigir permissão de seleção de atributo para nome de camada DXF | [#42575](https://github.com/qgis/QGIS/issues/42575) | [Commit 66c6ef9](https://github.com/qgis/QGIS/commit/66c6ef96bcd4bcce4fa06cfc4ea62c87ac2898c9) |  |
| Corrigir pequeno problema no elemento de etiquetagem baseada em regras onde é possível desmarcar AMBOS os botões de opção de filtro e else | não relatado | [Commit 1fcb9752](https://github.com/qgis/QGIS/commit/1fcb97522c34d319c18bab13e4ccc64d6161bbef) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Corrigir impossibilidade de alterar uma regra \"else\" de etiquetagem baseada em regras de volta para uma regra normal | não relatado | [Commit de92ca0](https://github.com/qgis/QGIS/commit/de92ca034714452e8de139584518277092ea6c3c) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Corrigir propriedades definidas por dados vinculadas a um campo que podem apresentar valores incorretos quando o campo vinculado possui um valor nulo | não relatado | [Commit 4e25c6b](https://github.com/qgis/QGIS/commit/4e25c6bcf413c8d93a09839696dbc93ae0e55f64) | [Commit 2a3bcc3](https://github.com/qgis/QGIS/commit/2a3bcc365d901c3d69270fd9c4a9a2165c2cbd31) |
| Corrigir transformação de coordenadas quebrada ao exportar feições para DXF | [#43449](https://github.com/qgis/QGIS/issues/43449) | [Commit 65c02e0](https://github.com/qgis/QGIS/commit/65c02e024a767ccc57283ec29a9c1b6d6ef8003f) | [Commit 044f6a1](https://github.com/qgis/QGIS/commit/044f6a1ec2d96314805ee9ab9be73d8d25e38597) |
| [processamento] Não mostrar saídas de algoritmos filhos do modelo como opções para parâmetros de entrada de multicamadas ao executar um modelo | [#41210](https://github.com/qgis/QGIS/issues/41210) | [Commit f4477b2](https://github.com/qgis/QGIS/commit/f4477b2cc4f29553ceb8c3d2d82139bc955ffd0c) |  |
| Expandir a documentação de QgsPoint/QgsPointXY para esclarecer quando cada classe deve ser usada | [#43598](https://github.com/qgis/QGIS/issues/43598) | [Commit ae83444](https://github.com/qgis/QGIS/commit/ae83444c9f0c5ce8056ac7b282d6fb1dedc43ad4) |  |
| Corrigir interrupção ao cancelar a ferramenta de união | [#43553](https://github.com/qgis/QGIS/issues/43553) | [Commit b1f50bb](https://github.com/qgis/QGIS/commit/b1f50bbc2cefe593918b73af7d2b92ffac9b764d) | [Commit 1f25ba5](https://github.com/qgis/QGIS/commit/1f25ba5dbc58bc2f2efd1d930a6104110abe1569) |
| Corrigir falha em que a configuração \"forçar camada a renderizar como raster\" não era copiada corretamente | [#43535](https://github.com/qgis/QGIS/issues/43535) | [Commit 1313786](https://github.com/qgis/QGIS/commit/131378650ff47f35588eed04162a7e2f2c728abf) | [Commit dcd016b](https://github.com/qgis/QGIS/commit/dcd016bace01506aa283aa7e6760ebe13bfa0d73) |
| Corrigir regressão massiva de desempenho na tabela de atributos | não relatado | [Commit 5fdb88b](https://github.com/qgis/QGIS/commit/5fdb88bae3e40316a489d71594f17548f7a55f00) | [Commit 4970c3a](https://github.com/qgis/QGIS/commit/4970c3a9dbc66d1b2d155e3cdd07df200ee1c14a) |
| Corrigir problema de desempenho ao usar a tabela de atributos com o filtro \"feições editadas ou novas\" aplicado | não relatado | [Commit af021f1](https://github.com/qgis/QGIS/commit/af021f10fb73d4850a0486527775e7fdc101ef47) |  |
| Corrigir mensagem de erro inválida ao criar expressão para o item de texto do layout | [#42884](https://github.com/qgis/QGIS/issues/42884) | [Commit db74013](https://github.com/qgis/QGIS/commit/db74013c7fc5966436fc41b3d912e93367bbec23) |  |
| Esclarecer etiquetas no controlador temporal | não relatado | [Commit ed346d8](https://github.com/qgis/QGIS/commit/ed346d88fd3ebdf16839fa5b750dc92731cecfb6) |  |
| Redesenhar a tela corretamente ao aplicar alterações nas propriedades do projeto | não relatado | [Commit 41f9842](https://github.com/qgis/QGIS/commit/41f98420e028c251cd0619242b5c1e8d01f5d41e) | [Commit 607b44b](https://github.com/qgis/QGIS/commit/607b44b1e0175a97c103eb7c04f2450c1ff924d3) |
| Fazer com que as ferramentas de rotulagem interativa funcionem corretamente com propriedades definidas por dados que não estão vinculadas a campos | não relatado | [Commit c6bd366](https://github.com/qgis/QGIS/commit/c6bd366112f92e836dd071dd395f8b3dbf982d50) |  |
| Corrigir interrupção na rotulagem se o rótulo tiver coordenadas x/y definidas por dados e ocorrer um erro de projeção ao transformar essas coordenadas | não relatado | [Commit 8943ac7](https://github.com/qgis/QGIS/commit/8943ac76d598f96c59d59a2ed530a972f07f89a1) | [Commit 2fe68cc](https://github.com/qgis/QGIS/commit/2fe68cc2f9c776f12fb94886d9c5d660a7d2a99f) |
| \[temporal\] Corrigir geração de filtro para camadas temporais vetoriais | [#38468](https://github.com/qgis/QGIS/issues/38468) | [Commit 544708f](https://github.com/qgis/QGIS/commit/544708f4aade5c4451463e045fd23c168552ab40) |  |
| Corrigir formatação de blocos de exceção na documentação do PyQGIS | não relatado | [Commit 8359281](https://github.com/qgis/QGIS/commit/835928101213484c23f46e5c91b8329102478534) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| Corrigir falha em que estatísticas zonais não tratam corretamente transformações de coordenadas | [#26858](https://github.com/qgis/QGIS/issues/26858) | [Commit e70cf8d](https://github.com/qgis/QGIS/commit/e70cf8da2747c13e02866bc940ce4dbb3af41815) | [Commit c82678d](https://github.com/qgis/QGIS/commit/c82678dd6136de79cd76206c9ca25b1f9e34abd2) |
| Não presumir que owslib \>= 0.20 esteja disponível | [#38074](https://github.com/qgis/QGIS/issues/38074) | [Commit 3cf9083](https://github.com/qgis/QGIS/commit/3cf9083743de2a72893d2efeddcfb29f3ea7130f) | [Commit eb1a55a](https://github.com/qgis/QGIS/commit/eb1a55a146d1dddb7ddf52da9c961e4c5a8cce96) |
| Corrigir interrupção no verificador de geometria quando geometrias vazias forem encontradas | [#38983](https://github.com/qgis/QGIS/issues/38983) | [Commit 73a4948](https://github.com/qgis/QGIS/commit/73a49489c857ec492f62bb8ef0ec2494d93d368a) | [Commit 6938593](https://github.com/qgis/QGIS/commit/69385937d842cfa88ff65663591049ca210403b8) |
| \[temporal\] Corrigir duração incorreta do último quadro no modo de animação | [#40777](https://github.com/qgis/QGIS/issues/40777) | [Commit f76747b](https://github.com/qgis/QGIS/commit/f76747b8b1ffd93844767ad9b66e3601b96a98a2) |  |
| Definir por padrão um intervalo de tempo das últimas 24 horas, em incrementos de 1 hora, em vez de um intervalo confuso de \"comprimento zero\" | [#40868](https://github.com/qgis/QGIS/issues/40868) | [Commit 5f5a3a7](https://github.com/qgis/QGIS/commit/5f5a3a7e46fac5a4939d90f2eaf57a8b61008789) |  |
| Corrigir redefinição de campos temporais se definidos anteriormente como sem valor | [#43643](https://github.com/qgis/QGIS/issues/43643) | [Commit 9de5d25](https://github.com/qgis/QGIS/commit/9de5d2500bd358c1214b17434424d1c301444b03) | [PR #43235](https://github.com/qgis/QGIS/pull/43235) |
| \[processamento\] Corrigir execução com falha de modelos via navegador/arrastar e soltar | [#43698](https://github.com/qgis/QGIS/issues/43698) | [Commit cbe2678](https://github.com/qgis/QGIS/commit/cbe2678e34767f01dd3d2578261c4e55e40a00ba) | [Commit 9e0cdcb](https://github.com/qgis/QGIS/commit/9e0cdcba48de04a3fb3a6aa81276e68a0447a6fd) |
| Corrigir QgsDistanceArea.bearing() | não relatado | [Commit 0b499d3](https://github.com/qgis/QGIS/commit/0b499d3a0058dbb234ce54f6329015818a9ccde7) |  |
| Não restringir a adição de seleções de SRC à lista de SRCs recentes a apenas alguns diálogos selecionados | não relatado | [Commit 870945c](https://github.com/qgis/QGIS/commit/870945c476c1a429eb410af2a793644a7b1db85f) |  |
| \[processamento\] Corrigir o uso de valores de parâmetros definidos por dados ao editar feições no local | [#43758](https://github.com/qgis/QGIS/issues/43758) | [Commit 3ae9625](https://github.com/qgis/QGIS/commit/3ae96253de7efc5e8921e776ae91de4b9281d90c) |  |
| \[layouts\] Corrigir retângulo envolvente para formas que não incluem a largura do traço após o carregamento a partir de xml | [#43748](https://github.com/qgis/QGIS/issues/43748) | [Commit fad1800](https://github.com/qgis/QGIS/commit/fad18003b3560e6daa1c47080f5b2fe10ddef9e6) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
