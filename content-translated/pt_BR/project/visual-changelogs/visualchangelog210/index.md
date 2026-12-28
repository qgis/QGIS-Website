---
HasBanner: false
draft: false
releaseDate: '2015-06-26'
section: projeto
sidebar: true
title: Alterações no QGIS 2.10
type: visual-changelog

---
{{<content-start >}}
# Alterações no QGIS 2.10{#changelog210 }
Data de lançamento: 26-06-2015

Este é o registro de alterações para o próximo lançamento do QGIS - versão 2.10.0 \'Pisa\' - cidade sede do nosso encontro de desenvolvedores em março de 2010.

**Última versão**

Este é o próximo lançamento em nossa série de lançamentos quadrimestrais. Ele fornece acesso antecipado às novas funcionalidades em que estivemos trabalhando e representa a \'vanguarda\' do desenvolvimento do QGIS. Se você está trabalhando em um ambiente de produção onde deseja ser mais conservador ao implementar novas funcionalidades para seus usuários, também fornecemos uma versão de Lançamento de Longa Duração (LTR) do QGIS. O LTR atual é a versão 2.8.2 e está disponível em [download.qgis.org](http://download.qgis.org). Os lançamentos LTR serão suportados com correções de bugs retroportadas por um ano e estarão em congelamento permanente de recursos (ou seja, nenhum recurso novo será adicionado, apenas correções de bugs e atualizações triviais). Os recursos fornecidos no QGIS 2.10 \'Pisa\' serão incluídos no próximo lançamento LTR (com lançamento previsto para 2016), portanto, usar este lançamento oferece uma excelente oportunidade para testar novos recursos que estarão presentes no próximo LTR.

**Novos recursos no QGIS 2.10 \'Pisa\'**

O QGIS 2.10.0 inclui muitos ótimos novos recursos, ajustes e melhorias para tornar o SIG de desktop gratuito mais popular ainda mais rico em recursos e útil. Sempre que novos recursos são adicionados ao software, eles introduzem a possibilidade de novos bugs - se você encontrar algum problema com este lançamento, por favor, abra um chamado [no Rastreador de Bugs do QGIS](http://hub.qgis.org).

**Agradecimentos**

Gostaríamos de agradecer aos desenvolvedores, testadores e documentadores, todas as pessoas lá fora que oferecem seu tempo e esforço.

Da comunidade do QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, por favor, visite [qgis.org](https://qgis.org) e dê uma ajuda!

Finalmente, gostaríamos de agradecer aos nossos patrocinadores oficiais pelo apoio financeiro de valor inestimável que prestam a este projeto:
- **Patrocinador OURO:** [Asia Air Survey, Japão,](http://www.asiaairsurvey.com/)
- Patrocinador PRATA: [Sourcepole AG, Suíça](http://www.sourcepole.com/)
- Patrocinador PRATA: [Estado de Vorarlberg, Áustria](http://www.vorarlberg.at/)
- Patrocinador PRATA: [Escritório de Obras Públicas, Irlanda, Irlanda](http://www.opw.ie/)
- Patrocinador PRATA: [Universidade de Ciência e Tecnologia AGH, Cracóvia, Polônia](http://www.agh.edu.pl/en)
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
- Patrocinador BRONZE: [GeoSynergy, Austrália](http://www.geosynergy.com.au/)
- Patrocinador BRONZE: [Gaia3D, Coreia do Sul](http://www.gaia3d.com/)
- Patrocinador BRONZE: [Bairro Real de Windsor e Maidenhead, Reino Unido](http://www.rbwm.gov.uk/)
- Patrocinador BRONZE: [Chartwell Consultants Ltd, Canadá](http://www.chartwell-consultants.com/)
- Patrocinador BRONZE: [Trage Wegen vzw, Bélgica](http://www.tragewegen.be/)
- Patrocinador BRONZE: [GIS-Support, Polônia](http://www.gis-support.com/)
- Patrocinador BRONZE: [GIS3W, Itália](http://www.gis3w.it/)
- Patrocinador BRONZE: [GFI - Gesellschaft für Informationstechnik mbH, Alemanha](http://www.gfi-gis.de/)
- Patrocinador BRONZE: [Faculdade de Geologia, Geofísica e Proteção Ambiental, AGH, Universidade de Ciência e Tecnologia, Polônia](http://www.wggios.agh.edu.pl/en)

Uma lista atual de doadores que fizeram contribuições financeiras grandes e pequenas para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Se você quiser se tornar um patrocinador oficial do projeto, visite [nossa página de patrocínio](https://qgis.org/en/site/about/sponsorship.html#sponsorship) para obter detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões semestrais de desenvolvedores, manter a infraestrutura do projeto e financiar os esforços de correção de bugs.

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - de fato queremos encorajar pessoas de todo o lado para usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Geral
### Funcionalidade: Junção por parâmetros podem agora ser editados
Agora é possível editar junção parâmetros (como inserir prefixo ou colunas para se juntar) após uma junção criada. Antes dessa mudança era preciso apagar e recriar para juntar ao todo.

![image14](images/entries/bb09241b7b997dfa07942ee5172ad466ebb777f7.webp)
### Funcionalidade: Camadas com associações podem agora ser filtradas
Antes da versão 2.10, uma camada não podia ser filtrada se tivesse pelo menos uma associação. Agora ela ainda é filtrável, mas apenas usando colunas da tabela mestre original.

![image15](images/entries/a2a93d4e621c1a2cfd976f3b0ec9673739aafda3.webp)
### Funcionalidade: Melhorias gerais
Assim como os numerosos itens listados abaixo, as seguintes melhorias foram realizadas:
- Suporte para camadas de nuvens de pontos em PostGIS
- Barras de ícones e ícones em widgets acoplados foram melhoradas para ocupar menos espaço na tela e para melhorar a aparência OSX
- Melhorias para o plugin GRASS
- Suporte para scripts não-latinos para rótulos curvos
- Calculadora raster melhorada e mais robusta e ferramentas do georeferencidador
- Melhoria da interface do usuário e fluxo de trabalho para as janela de propriedades de rótulagem de dados

![image16](images/entries/db0cb94196fd524d93236131418f6e5f3bbf6f25.webp)
### Funcionalidade: Melhoria no tratamento das substituições de arquivos do projeto
O QGIS 2.10 não irá avisá-lo ao tentar salvar o seu projeto se dados desde a última modificação de um projeto carregado mudou. Isso é útil se mais de um usuário ou sessão tem o mesmo arquivo de projeto aberto e estão ambos a tentar salvar as edições no arquivo de projeto.

**Este recurso foi desenvolvido por:** [Jürgen Fischer (norBIT)](http://www.norbit.de/)

![image17](images/entries/c30c07afc9123db564b766339daefe53af3cd348.webp)
### Funcionalidade: Novo motor de geometria
O QGIS 2.10 tem um novo motor de geometria. Em geral, você ainda não verá muitas diferenças na interface do usuário, mas isso estabelece a base para um conjunto muito mais rico de recursos geoespaciais que poderemos suportar no futuro. A nova implementação suporta tipos de geometria curvos (portanto, por exemplo, você pode representar uma rotatória de tráfego como um círculo em vez de um polígono segmentado feito para parecer um círculo) e tem suporte de back-end para valores z/m em geometrias. Para usar curvas no QGIS, você precisará usar o PostGIS ou um armazenamento de dados semelhante que seja capaz de expressar geometrias curvilíneas. Se você quiser fazer um teste, pode tentar um exercício simples como este em seu banco de dados PostGIS:

    -- Table: curves DROP TABLE curves;
    CREATE TABLE curves (
       id bigserial NOT NULL,
       geometry geometry(CURVEPOLYGON, 4326),
       name text,
       CONSTRAINT p_key PRIMARY KEY (id)
       );
    
    INSERT INTO curves VALUES ( 1, st_geomfromtext(
       'CURVEPOLYGON(CIRCULARSTRING(1 1,1 2, 2 2, 2 1, 1 1))', 4326), 'test');
    
Em seguida, adicione a camada `curves` ao seu projeto.

**Este recurso foi desenvolvido por:** [Marco Hugentobler (Sourcepole AG)](http://www.sourcepole.ch/)

**Este recurso foi financiado por:** [Kanton Solothurn, Suíça](http://www.sogis.ch/)

![image18](images/entries/4f070e4075b4703edb40d8cb91d5fb527d1d3a93.webp)
## Ferramentas de análise
### Funcionalidade: Novo Widget com resumo estatístico
Pode exibir estatísticas de resumo (p.ex., média, desvio padrão, \...) para um campo ou expressão de uma camada vetorial ou seleção. Isso é fornecido por meio de um novo painel de encaixe que você pode ativar no menu `Exibir -> Painéis -> Estatísticas`. Observe que você só poderá gerar estatísticas em **camadas vetoriais** que tenham uma **coluna numérica**.

![image1](images/entries/7d52fdffac5546ea3f39ee4dac5dbe19f961703a.webp)
### Funcionalidade: Use as funções logarítmicas na calculadora raster
A calculadora raster (`Raster -> Calculadora raster` no menu do QGIS) é uma ferramenta que permite realizar operações de matriz em uma ou mais camadas raster. Com o QGIS 2.10, agora você pode usar as funções `LN` e `LOG10` na calculadora raster.

![image2](images/entries/13c65100ab57ed8f97fa23b08704ca726a7c33da.webp)
### Funcionalidade: Novos recursos de estatísticas zonais
Estatísticas zonais fornecem uma maneira de extrair valores agregados para os pixels subjacentes de um polígono. Os seguintes novos recursos foram adicionados à nossa ferramenta de estatística zonal:
- você agora pode selecionar quais estatísticas calcular
- Estatísticas extras foram adicionadas (mediana, min, max, gama, minoria, maioria e variedade)
- capacidade de selecionar a banda raster a ser usado para extração de estatísticas

Observe que as estatísticas zonais são um 'complemento básico' (um complemento que acompanha o instalador do QGIS), mas estão desativadas por padrão. Você precisa ativá-lo no gerenciador de complementos e então uma entrada de menu para estatísticas zonais aparecerá no menu `Raster`.

![image3](images/entries/d86b8eb8a72d26a0fcb0bf043c9189e14a4ae125.webp)
## Navegador
### Funcionalidade: Novo navegador de propriedades do widget
Ao usar os painéis de encaixe da doca do navegador do QGIS (`Exibir -> Painéis -> Navegador`), você pode ativar um elemento de propriedades na parte inferior da árvore do sistema de arquivos. Qualquer fonte de dados em que você clicar terá suas propriedades exibidas neste painel. Isso torna rápido e conveniente ver informações básicas sobre o conjunto de dados selecionado. Para alternar a visualização de propriedades, você deve usar o ícone `i` na parte superior do painel de navegação.

![image4](images/entries/2f3fed9a32d761418704da2a7da378ba172164da.webp)
### Funcionalidade: Novo ícone do navegador
O navegador QGIS é um aplicativo separado, autônomo que permite navegar e visualizar os conjuntos de dados disponíveis para você (a partir do seu sistema de arquivos, conexões de banco de dados, conexões de serviço web etc.) Nas versões anteriores do QGIS foi utilizado um ícone muito semelhante ao QGIS em si, que tem sido a fonte de confusão para muitos usuários. A fim de reduzir a probabilidade de abrir a aplicação errada, nós criamos um novo ícone para navegador do QGIS.

![image5](images/entries/e76e98dffc99404f3cad540c42baebb434a696fe.webp)
## Provedores de dados
### Funcionalidade: Melhorias no exportador DXF
A exportação DXF foi melhorada continuamente nas últimas três versões do QGIS. Esta versão introduz uma SVG melhorada ou marcador simples de conversão bloco DXF, corrige alguns bugs e problemas que resultaram em arquivos DXF ilegíveis. Na imagem você pode ver a exibição original no QGIS à esquerda e à prestação do arquivo DXF exportado no Autodesk TrueView do lado direito.

Veja também [este artigo no qgis.ch](http://www.qgis.ch/en/projects/dxf-export) explicando o que é suportado e o que não é.

**Este recurso foi desenvolvido por:** [Jürgen Fischer (norBIT)](http://www.norbit.de/)

**Este recurso foi financiado por:** Communities of Morges, Uster, Vevey e SIGE

![image6](images/entries/b5ee8bd7a3412e429782a5e56954dabee05c36ff.webp)
### Funcionalidade: provedor de filtros PostGIS de expressões laterais
No QGIS 2.10 agora é possível filtrar recursos no lado do servidor de banco de dados. Apenas expressões suportados serão enviadas para o banco de dados. Expressões usando operadores ou funções não suportadas vai para a avaliação local.

Para fazer uso deste recurso, você precisa ativá-lo em `Configurações -> Opções -> Fontes de dados`. Se sua expressão de filtro for compatível com PostgreSQL, ela será executada automaticamente no lado do servidor. Você também pode fazer uso deste recurso ao usar a API Python, por exemplo, ao usar estas chamadas.

`QgsFeatureRequest().setFilterExpression( expression )`

ou

`QgsVectorLayer::getFeatures( expression )`

![image7](images/entries/4d4076579ecc0b5aace30fa2743f616a9b691a02.webp)
## O gerenciamento de dados
### Funcionalidade: campos virtuais não são atualizáveis
Antes da versão 2.8, você precisava excluir e recriar campos virtuais se quisesse alterar a expressão para calcular o campo virtual. No 2.10, agora você pode ir para a aba `Campos` e pressionar o pequeno botão `Expressão` para abrir o editor de expressão e atualizar a expressão usada para o campo virtual.

**Este recurso foi desenvolvido por:** [Matthias Kuhn (OpenGIS)](http://www.opengis.ch/)

**Este recurso foi financiado por:** [Cidade de Uster, Suíça](http://gis.uster.ch/)

![image8](images/entries/f45d5a4447f28d96a2c5c4cc6c27b84285096a02.webp)
### Funcionalidade: editor de linha com autocomplete de valores do widget de edição
O elemento de edição de relação de valor para camadas vetoriais (`Camada -> Propriedades -> Campos -> Elemento de edição -> Relação de valor`) agora pode ser definido para autocompletar conforme você começa a digitar na caixa de entrada que ele cria no formulário de feição.

![image9](images/entries/4610dc0ab64a85ae020aeb22b4cbfcc8d45d0df3.webp)
### Funcionalidade: Melhorias para o gerenciador de BD
Há dois novos recursos no gerenciador de BD:

**Consulta por camada não precisa mais de uma coluna inteira exclusiva**

Uma coluna com número inteiro único não é mais necessário para carregar uma consulta SQL em uma camada no QGIS. Um valor incrementado-magnético vai ser utilizado no seu lugar.

**Integração de um construtor de consulta SQL**

Uma nova janela no gerenciador BD ajuda na criação de consultas SQL por meio de widgets, onde os nomes de tabela, nomes e funções de colunas podem ser selecionados pelo usuário. Ele foi transportado do plugin SpatiaLite e trabalha por PostGIS e prestadores SpatiaLite.

**Esses recursos foram financiados por**: MEDDE (Ministério do Desenvolvimento Sustentável francês)

**Esses recursos foram desenvolvidos por**: Hugo Mercier / Oslandia

![image10](images/entries/f5ad9f81ac37ff4dcfa754f83d23c2700ad4c9f8.webp)
### Funcionalidade: Filtro de encadeamento relativo para o widget de referência
Para selecionar entradas vinculadas de outras tabelas, pode-se usar os elementos de referência de relação. Pode-se selecionar elementos graficamente selecionando-os no mapa, se a feição vinculada tiver uma geometria associada ou escolher um elemento pelo ID vinculado. Para facilitar a seleção não espacial, agora é possível estreitar as opções disponíveis com filtros (encadeados ou não encadeados). Se os filtros não estiverem encadeados, suas escolhas são combinadas com \"AND\" para definir as opções disponíveis. Se o encadeamento estiver marcado, um modo de detalhamento para os filtros é ativado para que cada filtro mostre apenas as entradas que correspondem ao filtro anterior. Isso é útil para selecionar a partir de dados hierárquicos como Cidade -\> Rua -\> Número.

**Este recurso foi desenvolvido por:** [Matthias Kuhn (OpenGIS)](http://www.opengis.ch/)

**Este recurso foi financiado por:** [SIGE](http://www.sige.ch/)

![image11](images/entries/fd0d2e726135033e8e5a61b8a718535074a2ac0c.webp)
## Diagramas
### Funcionalidade: Melhorias nos diagramas
A funcionalidade diagrama no QGIS permite sobrepor pequenos gráficos circulares ou histogramas sobre as feições do mapa. Nesta versão fizemos as seguintes melhorias para suporte diagramação:
- Diagramas podem ser desativados sem perder as configurações
- Adicionar caixa de seleção para sempre mostrar diagramas para uma camada
- A interface  de usuário dos diagramas foi atualizada para simplificar o diálogo e torná-lo mais amigável
- As classes de diagrama agora são mostradas na legenda da camada

![image12](images/entries/cc5753de0538c89e3231f18c7ce62c7bc0afa5e8.webp)
## Digitalização
### Funcionalidade: Melhoria da ferramenta de rotação geometria
A ferramenta de rotação de geometria é uma ferramenta avançada de digitalização que permite girar arbitrariamente a geometria de uma feição. As seguintes melhorias foram feitas na ferramenta de rotação:
- agora você pode usar entrada numérica em rotação ferramenta de mapa
- você pode usar uma caixa de combinação para definir os ângulos
- adicionado suporte para o ajuste a ângulos (ativado diretamente ao `usar shift + click`)
- a âncora de rotação é definida em `CTRL+clique` e não no movimento do mouse

![image13](images/entries/7ff32dd8c7ead358f9ffab4576dff33503154eb2.webp)
## Rótulo
### Recurso: Alinhamento \"Seguir ponto\" para rótulos multilinha
Quando definido para este modo, o alinhamento de texto para rótulos depende do posicionamento final do rótulo em relação ao ponto. Por exemplo, se o rótulo for colocado à esquerda do ponto, o rótulo será alinhado à direita e, se for colocado à direita do ponto, o rótulo será alinhado à esquerda. Isso melhora muito a aparência de rótulos multilinhas para camadas pontuais.

![image19](images/entries/851e7234a9509e2452dee69939d9de933a8bb90a.webp)
## Compositor de mapas
### Funcionalidade: Adicione o modo de dimensionamento da barra de escala para ajustar-se a uma largura de barra de escala desejada
Nas versões anteriores do QGIS, era difícil usar barras de escala gráficas quando o intervalo de escalas potenciais era grande. A barra de escala rapidamente se tornaria muito larga ou muito estreita e era preciso adaptar manualmente os tamanhos dos segmentos (unidades por segmento) após cada mudança de escala. Isso também significava que as barras de escala gráficas não podiam ser realmente usadas na impressão em série do Atlas ou com o QGIS Server quando a escala final do mapa era desconhecida. Com o QGIS 2.10, agora é possível definir tamanhos mín/máx para o comprimento de um segmento em mm e o QGIS adaptará automaticamente as unidades por segmento, mantendo valores arredondados.

Não se esqueça de definir também o alinhamento da barra de escala, especialmente se quiser que ela seja centralizada ou alinhada à direita!

**Este recurso foi desenvolvido por:** [Sandro Mani (Sourcepole AG)](http://www.sourcepole.ch/)

**Este recurso foi financiado por:** [Kanton Glarus, Suíça](http://geo.gl.ch/)

![image20](images/entries/d435d4f94cf3d70a97c8d373aa08c28f8685defd.webp)
## Programabilidade
### Funcionalidade: Melhorias para programadores
Realizamos uma série de mudanças e melhorias que serão de interesse a desenvolvedores:
- Aumentamos o requisito mínimo do Qt4 para a versão 4.8. O Qt4 é um dos principais kits de ferramentas/bibliotecas C++ que usamos para criar o QGIS.
- Nova classe `QgsStatisticalSummary` para calcular estatísticas a partir de uma lista de números.
- Permite a mudança da fonte de dados da camada vetor.
- Compartilhamento implícito de classes: `QgsField`, `QgsFields`, `QgsDataDefined`, `QgsFeature`, `QgsGeometry`.
- Os complementos agora podem criar suas próprias entradas no elemento de navegador com duas novas classes: `QgsDataItemProvider` e `QgsDataItemProviderRegistry`.

![image21](images/entries/c702d89260cbab35323c052a15ab5c5728fc7115.webp)
## QGIS Server
### Recurso: Suporte para o parâmetro de tolerância em solicitações do WMS GetFeatureInfo
Ao usar as camadas WMS atendidas pelo QGIS Server, você pode especificar a tolerância de quanto os pedidos GetFeatureInfo de origem de clique devem ser considerados. Isso é importante para dispositivos móveis, onde é mais difícil apontar exatamente para os recursos. Antes desse novo recurso, era praticamente impossível identificar recursos de ponto ou linha em um dispositivo móvel com o servidor QGIS. Você pode adicionar os seguintes parâmetros aos seus pedidos GetFeatureInfo:

FI_POINT_TOLERANCE=16&FI_LINE_TOLERANCE=8&FI_POLYGON_TOLERANCE=4

e mudar os valores de tolerância (em pixels) para atender às suas necessidades.

**Este recurso foi desenvolvido por:** [Marco Hugentobler (Sourcepole AG)](http://www.sourcepole.ch/)

**Este recurso foi financiado por:** [Cidade de Uster, Suíça](http://gis.uster.ch/)

![image22](images/entries/29470cc51906dffe3a96d3e17a7e8c83b4504a18.webp)
## Simbologia
### Funcionalidade: Combina categorias com estilos existentes
Adicione opções no menu avançado do renderizador categorizado para definir categorias para símbolos com um nome correspondente da biblioteca de estilos ou um arquivo de estilo XML.

![image23](images/entries/c3fe0d0389c267271cbd47b8c44f52ac079961d7.webp)
### Funcionalidade: Variação do tamanho do símbolo utilizando renderização graduada
Os renderizadores são o subsistema do QGIS que permite criar representações cartográficas ricas de seus dados. Um renderizador graduado varia a simbologia com base em um valor que muda continuamente em uma camada vetorial. Nas versões anteriores do QGIS, você só podia variar a cor (por exemplo, usando uma cor ao longo de uma rampa de cores). No QGIS 2.10, o renderizador de símbolo graduado agora permite que você varie o tamanho * ou * a cor. Para camadas de pontos, você pode variar o tamanho do ponto, para linhas você pode variar a largura da linha. As camadas de polígonos retêm apenas a capacidade de variar por cor, mas a largura da linha ainda não é suportada.

**Este recurso foi desenvolvido por:** [Vincent Mora (Oslandia)](http://www.oslandia.com/)

**Este recurso foi financiado por:** [Agence de l\'eau Adour-Garonne](http://www.eau-adour-garonne.fr/)

![image24](images/entries/1d170efe9ca0c76e971cfe0f1d0adb7c4e14f08f.webp)
### Recurso: Nova opção para impedir o recorte automático de recursos para a extensão do mapa
Esta opção (localizada no menu avançado do símbolo) desativa o recorte automático de linhas/polígonos para a extensão da tela. Em alguns casos, esse recorte resulta em simbologia desfavorável (p.ex., preenchimentos de centróide onde o centróide deve ser sempre o centróide da feição real).

![image25](images/entries/ecd30b6893fd93d65c95df8f069cc3c3e0fff7be.webp)
### Recurso: a escala e a rotação do tamanho foram removidas do menu avançado
Removemos `SizeScale` e `Rotation` de `` `Camada -> Propriedades -> aba Simbologia -> Menu Avançado ``. Em vez disso, você deve definir a rotação em uma *base de camada por símbolo* usando uma expressão ou campo. As expressões usadas em projetos antigos são convertidas para propriedades de **tamanho e ângulo definidos por dados** no nível do símbolo.

**Este recurso foi desenvolvido por:** [Vincent Mora (Oslandia)](http://www.oslandia.com/)

**Este recurso foi financiado por:** [Agence de l\'eau Adour-Garonne](http://www.eau-adour-garonne.fr/)

![image26](images/entries/2e02fb11f0f967b1ea17331d9af3d5a22a63fed1.webp)
### Recurso: Propriedades definidas pelos dados para marcador de fonte
A maioria das propriedades do marcador de fonte pode agora ser definida por dados, incluindo tamanho do marcador, rotação e caractere.

![image27](images/entries/9ffd9d3284adcc85d6434f0b97f2db8974a7f647.webp)
### Funcionalidade: Visualize e modifique o renderizador graduado usando um histograma
Uma nova guia de histograma foi adicionada ao renderizador graduado, que mostra um histograma interativo dos valores do campo ou da expressão designada. Quebras de classe podem ser movidas ou adicionadas usando o histograma.

**Este recurso foi financiado por:** [ADUGA](http://www.aduga.org)

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

![image28](images/entries/b519e61b5b50de563203adf8ef35a7c037536332.webp)
### Funcionalidade: Expressões de tamanho, rotação e largura do traço no nível do symbollist
Tamanho e Rotação podem ser definidos por uma expressão para todos os níveis de símbolos que compõem um marcador. Largura pode ser definida por uma expressão para todos os símbolos que compõem uma linha.

Para símbolos, uma legenda é gerada para tamanhos variados. Isso permite uma legenda de análise multivariada no caso de cores classificadas / graduadas.

Um assistente, com pré-visualização, é acessível através do botão de dados definidos para ajudar o usuário a definir a expressão de tamanho. Três métodos estão disponíveis: Flannery, Area e Radius.

**Este recurso foi desenvolvido por:** [Vincent Mora (Oslandia)](http://www.oslandia.com/)

**Este recurso foi financiado por:** [Agence de l\'eau Adour-Garonne](http://www.eau-adour-garonne.fr/)

![image29](images/entries/30f4392583400a0ed2fbdae3468265b91f39e675.webp)
### Funcionalidade: Efeitos da camada ao vivo para camadas e camadas de símbolos
Os efeitos da camada ao vivo aumentam os já extensos recursos cartográficos do QGIS, adicionando a capacidade de adicionar vários efeitos de renderização à cadeia de renderização. Com os efeitos ao vivo, você pode fazer coisas como colocar sombras sob o seu símbolo, inclinando e cortando o símbolo renderizado. Você também pode sobrepor esses efeitos um sobre o outro e definir se o efeito deve ser progressivo (ou seja, aplicar-se ao estado renderizado até o momento) ou discreto (reinjetando novamente a geometria de origem na cadeia de renderização).

** Nota **: Esta é uma funcionalidade para usuários avançados e devemos observar que o uso excessivo desse recurso pode diminuir significativamente os tempos de renderização, portanto, convém considerar ter diferentes perfis de simbologia para sua camada - um para gerar mapas de qualidade de produção e um para o modo de rascunho.

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

**Este recurso foi financiado por:** [uma iniciativa de financiamento coletivo](https://www.kickstarter.com/projects/41633306/a-christmas-gift-for-qgis-live-layer-effects-for-q)

![image30](images/entries/2ce331bd884c14764989c1bc5e3c4d1f80ec588c.webp)

{{<content-end >}}
