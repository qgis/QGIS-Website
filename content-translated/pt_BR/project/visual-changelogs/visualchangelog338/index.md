---
HasBanner: false
draft: false
releaseDate: '2024-06-21'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.38
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.38{#changelog338 }
![](images/projects/77e273e90ec2f1953a8c0b5b0097a235c85f2425.png)

Data de lançamento: 2024-06-21

O Projeto QGIS tem o orgulho de anunciar o lançamento do QGIS 3.38 Grenoble, uma atualização histórica repleta de avanços concebidos para capacitar os usuários em sua jornada de descoberta espacial. Este lançamento inclui capacidades aprimoradas de filtragem de dados e a integração rigorosa de critérios de filtro em diferentes elementos do projeto, fornecendo controle estendido para capacitar os usuários no refinamento de seus processos de exploração de dados.

Várias melhorias foram fornecidas para o gerenciamento de elevação, incluindo o novo controlador de elevação, bem como a capacidade de declarar explicitamente um SRC vertical para o seu projeto. Versões anteriores removiam ativamente as informações do SRC vertical por razões técnicas, conforme descrito na [Proposta de Melhoria do QGIS 267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267). No entanto, este aspecto vital do gerenciamento de dados espaciais está sendo reintroduzido no projeto QGIS.

Além dessas melhorias centrais, o QGIS 3.38 oferece uma riqueza de aprimoramentos e melhorias de usabilidade, incluindo vários aprimoramentos de usabilidade, suporte a cores CMYK, funcionalidades de pesquisa aprimoradas e novos recursos para tipos de dados como DXF, Malha e SensorThings.

Para um tour rápido por todas as novas funcionalidades introduzidas, você pode assistir ao [vídeo de destaques no YouTube](https://www.youtube.com/watch?v=oktjj7xBZ54).

[![](https://img.youtube.com/vi/oktjj7xBZ54/0.jpg)](https://www.youtube.com/watch?v=oktjj7xBZ54)

O QGIS é um esforço comunitário e gostaríamos de estender um agradecimento especial aos desenvolvedores, documentadores, testadores e às muitas pessoas que dedicam seu tempo e esforço (ou financiam pessoas para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou contribuir para tornar o QGIS ainda mais incrível, visite [QGIS.ORG](https://qgis.org) e dê uma mãozinha!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras, grandes ou pequenas, para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, visite nossa [página de membros mantenedores](https://qgis.org/en/site/about/sustaining_members.html) para mais detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa de patrocinadores atuais é fornecida abaixo - nosso muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" level="flagship" >}}

[Clique aqui para ver todos os nossos membros mantenedores]({{< ref "/funding/membership/members.md" >}})

O QGIS é um software livre e você não tem obrigação de pagar nada para usá-lo - na verdade, queremos incentivar as pessoas em todo o mundo a usá-lo, independentemente de seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.
## Temporal
### Recurso: Novo modo temporal: valor de pixel como data e hora temporal
Um novo modo temporal para camadas raster é fornecido, o qual interpreta cada pixel como um valor de data e hora.

Ao renderizar uma camada raster usando esse modo temporal, os pixels serão ocultados sempre que caírem fora do intervalo temporal associado ao contexto de renderização.

Exemplos de alguns casos de uso temporal interessantes incluem:
- representação da mudança no uso da terra, como a perda de florestas
- representação de inundações ao longo do tempo
- representação do custo de movimento (p.ex., `r.walk` do GRASS)

![](images/entries/e9349bf2255cb4e027d1f91460eb4fea9710c4c1.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Ferramentas de mapa
### Recurso: Adicionar Controlador de Elevação para filtragem de dados verticais em mapas 2D
Um novo Controlador de Elevação oferece aos usuários a capacidade de filtrar dados verticais em mapas 2D, proporcionando a experiência equivalente do controlador temporal para o fatiamento de dados por intervalo z de elevação, em consonância com a [QEP 201](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/201).

Este recurso é acessado por meio de um novo submenu "Filtragem de dados" no menu Exibir, juntamente com novos itens de menu para o Controlador Temporal.

O controlador é exibido como um controle deslizante de intervalo à esquerda do mapa. Há uma ação de configuração para definir o intervalo de elevação do projeto, o que dita o intervalo disponível no elemento.

![](images/entries/09e8196d117fbd9dc521e59ed5e206ced16e14ab.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar suporte a intervalo Z à tela do mapa / itens de configurações do mapa
A filtragem de elevação agora é suportada em telas do mapa

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Adicionar opção para definir uma largura fixa de fatia de elevação para o controlador de elevação
Uma nova opção é fornecida no menu de configuração do controlador de elevação, a qual permite definir uma largura fixa de fatia de elevação.

Ela pode ser usada quando se deseja uma largura específica de intervalo de elevação, ou quando o intervalo deve ter sempre largura zero.

![](images/entries/89ac87d5ec596dbd04f45be17dac9532d4a120b4.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Interfaçe de usuário
### Recurso: Adicionar opção de pesquisa para pesquisa baseada em expressão regular
Um novo modo regex opcional foi exposto para opções avançadas de pesquisa, conforme implementado na funcionalidade de pesquisa atualizada para o editor de código.

![](images/entries/2ab6a0a0e6837a51cf7e50a7104359fc063ced7e.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Substituição definida por dados: usar o clique do meio para abrir a janela de diálogo do Construtor de Expressões
## Descrição
O clique do meio no ícone de substituição definida por dados faz com que a janela de diálogo do Construtor de Expressões seja aberta, servindo como um atalho conveniente para clicar com o botão direito e depois clicar com o botão esquerdo no item de menu Editar.

![](images/entries/f44815b85558f76d7a6e6791370f683def53d51d.gif)

Este recurso foi desenvolvido por [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Simbologia
### Recurso: Novo renderizador de cor única para rasters
Uma nova simbologia de cor única foi adicionada para camadas raster. Isso permite uma maneira super simples e amigável de renderizar um raster usando uma única cor.

![](images/entries/73049b50b1c9d2e2c0c22fbfdd00db58d4ffc5c0.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Adicionar suporte para renderização de Flâmula de Vento (Wind Barb) para conjuntos de dados vetoriais de malha
As flâmulas de vento são uma forma comum de exibir a força e a direção do vento em mapas, e o novo tipo de simbologia de Flâmula de Vento facilita o uso deste poderoso estilo de visualização para conjuntos de dados vetoriais de malha pelos usuários.

As flâmulas de vento codificam a velocidade do vento em nós (milhas náuticas por hora), portanto os usuários devem selecionar explicitamente as unidades de dados relevantes para que seus dados sejam exibidos corretamente, ou usar um multiplicador personalizado para converter o valor em nós.

![](images/entries/1f5b158227f114192f411835adfb8dd40d0a8900.webp)

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
## Rótulo
### Recurso: Adicionar configuração de distância máxima para etiquetas de pontos
Uma nova configuração opcional foi adicionada para os modos de posicionamento "Ao redor do ponto" e "Cartográfico" para especificar a distância máxima das etiquetas em relação à feição. Ela é usada em conjunto com a configuração de distância existente para definir um intervalo de distâncias no qual as etiquetas podem ser posicionadas em relação às suas feições de ponto correspondentes.

Isso adiciona mais flexibilidade ao posicionamento dessas camadas, permitindo, em última análise, que mais etiquetas sejam colocadas em mapas densos.

Quando a camada está definida para o modo "ao redor do ponto", os candidatos a etiquetas que estão mais próximos do ponto serão sempre preferidos em relação àqueles que estão mais distantes.

Quando a camada está definida para o modo "cartográfico", o comportamento padrão também é priorizar as etiquetas mais próximas. Uma nova caixa de combinação permite aos usuários controlar a prioridade, com uma opção para preferir a ordenação de posições. Se esta opção estiver definida, os candidatos nas posições correspondentes (p.ex. superior esquerdo) serão preferidos, independentemente de quão longe estejam do ponto, e a rotulagem recorrerá a posições alternativas apenas quando nenhuma etiqueta puder ser colocada até a distância máxima da etiqueta.

![](images/entries/cf8223309d9bf77cf5634a7166706e3b9841bda9.webp)

Este recurso foi financiado por Rubicon Concierge Real Estate Services

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar opção de posicionamento 'sobre o ponto' para o modo de etiqueta cartográfica
Uma nova opção para posicionamento de etiquetas foi adicionada para "O" = "sobre o ponto" quando o modo de posicionamento de etiquetas está definido como "cartográfico".

Quando as prioridades de posicionamento definidas por dados de uma feição incluem esta nova opção 'O', uma etiqueta pode ser colocada diretamente sobre o ponto correspondente.

![](images/entries/25c00222d0e6f17efda6784e8ce9a577275618a8.webp)

Este recurso foi financiado por Rubicon Concierge Real Estate Services

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Renderização
### Recurso: Adicionar controle definido por dados sobre o raio e o valor máximo do mapa de calor
Isso permite que os usuários definam o raio e o máximo como um valor que faça sentido para a situação atual, p.ex., a escala atual do mapa, a feição atual do atlas de impressão ou o intervalo temporal atual.

Isso também inclui as alterações básicas necessárias para propriedades definidas por dados no nível do renderizador de feições, o que pode ser útil para estender outras classes de renderizadores vetoriais (p.ex., cluster/deslocamento de pontos).

Este recurso foi financiado por Rubicon Concierge Real Estate Services

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Layouts de Impressão
### Recurso: Suporte a caracteres de tabulação para QgsTextFormat e QgsTextRenderer
Uma [regressão](https://github.com/qgis/QGIS/issues/56981) fez com que o QGIS removesse os caracteres de tabulação e limitasse a capacidade de usar caracteres de tabulação em determinados contextos, como ao realizar o alinhamento de caracteres nas legendas.

![](images/entries/b8934ab8ad907adbc628a9e168fcbd9c88af83ee.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Copiar grades do compositor
Um botão para copiar (duplicar) a grade selecionada foi adicionado ao compositor de impressão.

Isso simplifica o processo de criação de novas grades que possuem apenas algumas diferenças em relação a uma grade existente ou de usar uma grade existente como modelo.

![](images/entries/bad634a873669247fe13d334d080b0b1cb6e1363.webp)

Este recurso foi financiado por [NaturalGIS](https://naturalgis.pt/)

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Adicionar opção de filtro de intervalo z para mapas de layout
Uma nova configuração para itens de mapa de layout permite aos usuários definir um intervalo específico de elevação/z para a filtragem de mapas de layout 2D, de forma semelhante à configuração existente para filtros temporais.

Quando definido, as camadas de mapa que suportam filtragem de intervalo z 2D serão filtradas para mostrar apenas o conteúdo dentro deste intervalo.

Além disso, o intervalo para filtragem z pode ser definido por dados, permitindo diferentes intervalos z para feições de atlas ou relatórios com base em propriedades de feições orientadas a dados.

![](images/entries/c7f2cc35cfaf4a101ee2be654688142fb83ac055.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar botões para expandir ou colapsar a árvore da legenda do layout
Novos botões foram adicionados para permitir que os usuários expandam ou colapsem facilmente as árvores de legenda nos layouts de impressão.

![](images/entries/e3ada0021b7137123133b645093168bd483530a7.webp)

Este recurso foi desenvolvido por [Harrissou Sant-anna](https://github.com/DelazJ)
## Expressões
### Recurso: Adicionar variáveis @map\_z\_range refletindo os valores do intervalo z do mapa
Novas variáveis para recuperar os valores atuais `@map_z_range_lower` e `@map_z_range_upper` foram adicionadas às Expressões do QGIS, refletindo o valor do intervalo z da tela do mapa.

![](images/entries/ab7a53d114337665cded7fd178658144222d1962.gif)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Gestão de dados
### Recurso: Política de duplicação em campos ao duplicar feições
Ao duplicar uma feição (e seus filhos), uma nova política de duplicação estará disponível em objetos QgsField.

Este comportamento pode ser configurado usando a interface de políticas na definição do formulário de feição das camadas; no entanto, a política ativamente definida será implementada em quaisquer feições duplicadas usando ferramentas de mapa genéricas sempre que uma feição for copiada (p.ex., digitalização de "mover e copiar", ou copiar e colar da tela ou tabela de atributos).

Existem três opções de política disponíveis atualmente:
- **Duplicar valor** (modo padrão): Cria uma cópia do valor do atributo a partir da feição de origem.
- **Valor padrão**: Para não ser confundido com o modo padrão, a configuração de valor padrão redefine as novas feições para o padrão do formulário de feição conforme definido no designer de formulários (tipicamente uma Expressão QGIS).
- **Remover valor**: Anula e remove o valor do campo (NULL).

![](images/entries/76e7f27309a07b9bb7e61a074efa81c1340bfbed.webp)

Este recurso foi desenvolvido por [signedav](https://github.com/signedav)
### Recurso: Adicionar o modo "Intervalo de tempo fixo por banda" para o controle temporal raster
Este modo pode ser usado quando cada banda na camada raster está associada a um intervalo de tempo fixo, p.ex., arquivos NetCDF.

O usuário pode preencher manualmente uma tabela com datas de início/fim para cada banda no raster ou construir a tabela usando expressões do QGIS que retornam valores de data e hora

![](images/entries/7075b0b60ec0f0d4e5901e4d94452fa187b9a787.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Introduzir intervalo de elevação fixo para camadas raster
Uma nova opção foi introduzida para especificar como a elevação é associada a camadas raster. Ela permite que um intervalo de elevação fixo seja definido para a camada e pode ser usada quando a camada tem uma única elevação fixa ou um intervalo (fatia) de valores de elevação.

Os usuários podem definir o intervalo de elevação inferior e superior para a camada, e se os limites inferior ou superior são inclusivos ou exclusivos.

Quando ativada, a camada só estará visível em mapas 2D com filtragem de elevação ativa se o intervalo da camada estiver incluído no intervalo z do mapa.

![](images/entries/64a2386154517472b58a41f2551b0d8d30951770.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Introduzir intervalo de elevação fixo para camadas de malha
Um novo modo de intervalo de elevação fixo está disponível para camadas de malha, equivalente ao modo de intervalo de elevação fixo para camadas raster, o que fornece uma nova opção para especificar como as camadas de malha possuem elevação associada. Ele permite que um intervalo de elevação fixo seja definido para a camada. Ele pode ser usado quando a camada tem uma única elevação fixa ou um intervalo (fatia) de valores de elevação.

Os usuários podem definir o intervalo de elevação inferior e superior para a camada, e se os limites inferior ou superior são inclusivos ou exclusivos.

Quando ativada, a camada só estará visível em mapas 2D com filtragem de elevação ativa se o intervalo da camada estiver incluído no intervalo z do mapa.

![](images/entries/88a53a76a505418c2ed776f70fb56cd5bd85031b.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar um modo de elevação "faixa fixa por banda" para rasters
Neste novo modo, cada banda no raster pode ter um intervalo de elevação fixo associado a ela.

Isso foi projetado para fontes de dados que expõem dados relacionados à elevação em bandas, p.ex., um raster NetCDF com dados de temperatura em diferentes profundidades oceânicas.

Ao renderizar, a banda correspondente MAIS ACIMA será selecionada e usada para os dados da camada. A configuração do renderizador será mantida inalterada, independentemente da banda correspondente, portanto os usuários devem configurar as opções de renderização para a camada usando um intervalo representativo que cubra os dados de todas as bandas.

A configuração da camada é exposta como uma tabela editável pelo usuário de bandas raster com valores inferiores e superiores. Os usuários podem preencher os valores inferiores e superiores manualmente ou usar uma Expressão QGIS para preencher todos os valores de banda automaticamente.

Definições de valores baseadas em expressões permitirão que os usuários criem expressões capazes de extrair informações úteis dos metadados do arquivo que de outra maneira seriam difíceis de manipular, como os próprios nomes das bandas, p.ex., "Band 001: depth=-5500 (meters)".

![](images/entries/9622032fd646ac79cc63e48ed30eca1841c9993b.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar o modo "intervalo de elevação dinâmico por banda" para rasters
Um novo modo dinâmico para configurar a elevação raster é fornecido, no qual o intervalo de elevação para bandas raster é calculado usando um par de expressões QGIS para os limites inferior e superior do intervalo de elevação da camada.

Neste modo, o usuário pode especificar uma expressão QGIS para o valor inferior e superior correspondente às bandas raster, usando variáveis como @band, @band\_name e @band\_description, além de valores de expressão QGIS padrão, globais e variáveis de projeto.

Por exemplo:

    @band * 100
    
Isso pode ser usado quando cada banda representa uma fatia vertical de dados de 100 m.

A expressão será avaliada quando necessário para determinar o intervalo de elevação real correspondente a cada banda.

Isso difere do modo "Intervalo de Elevação Fixo por Banda", que exige que os usuários insiram manualmente uma elevação para cada banda separadamente, e esses valores são então tratados como constantes. Esse modo funciona melhor para rasters com etapas não regulares nos valores de elevação da banda, enquanto o modo dinâmico é mais adequado para dados que incluem etapas de elevação regulares em cada banda.

![](images/entries/d40450a1bcc9d3d2d3c5565681228b1d52256b69.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar o modo de intervalo de elevação fixo por grupo de conjunto de dados para camadas de malha
A funcionalidade adicional para definir um intervalo de elevação fixo por grupo de conjunto de dados em camadas de malha imita o novo modo "intervalo fixo por banda" para camadas raster, mas permite que um intervalo de elevação por grupo de conjunto de dados seja definido para camadas de malha.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar opção para exportar todas as linhas com largura mínima em exportações DXF
Uma configuração opcional foi adicionada às exportações DXF que permitirá aos usuários gravar todas as linhas com largura mínima 0 (fio de cabelo).

As linhas dentro de arquivos DXF com largura zero normalmente permanecem mínimas no CAD, independentemente do nível de zoom, portanto, essa funcionalidade pode ser muito útil para compatibilidade com DXFs exportados que são editados com outro software, especialmente em casos de uso onde a alta densidade de dados é uma preocupação.

![](images/entries/1c7a18b41d42049e6c6ab7538d74d69406b837bb.webp)

Este recurso foi financiado por [Stadtwerke München](http://www.swm.de/)

Este recurso foi desenvolvido por [mhugent](https://github.com/mhugent)
### Recurso: Permitir aos usuários substituir os nomes das camadas exportadas para DXF
Agora é possível substituir o nome de saída de camadas individuais exportadas, com novas opções de configuração adicionadas às caixas de diálogo de exportação DXF para exportações de projetos, exportações de camadas e o algoritmo de Processamento Exportar camadas para DXF.

![](images/entries/83f65d9f8afbd45ecc0fa6b2804a7981f6192e7e.webp)

Este recurso foi financiado pelo [grupo de usuários do QGIS da Suíça](https://qgis.ch/)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
### Recurso: Criar blocos DXF para símbolos de pontos com propriedades definidas por dados
Aprimoramentos adicionais foram adicionados à capacidade de utilizar referências dentro de um DXF, especialmente para propriedades complexas definidas por dados, fornecendo saídas DXF muito menores para camadas complexas que incluem símbolos de pontos repetidos.

Um processo de hash de atributos é utilizado para otimizar o desempenho e contabilizar todas as combinações possíveis de atributos. Em instâncias onde muitas combinações são únicas, cada bloco seria usado quase apenas uma vez - resultando em um arquivo de saída grande. Para gerenciar esses casos, o diálogo "Exportar Projeto para DXF" agora inclui novas opções de configuração para limitar o número de blocos por camada de símbolo (-1 significa sem limitação). Se o limite for definido para um valor inteiro, p.ex. 5, então apenas os 5 blocos com o maior número de referências serão criados e os outros símbolos serão gravados embutidos.

![](images/entries/5de078fe33adb052f1177d7359432e69c84d81fa.webp)

Este recurso foi financiado por [Stadtwerke München](http://www.swm.de)

Este recurso foi desenvolvido por [mhugent](https://github.com/mhugent)
### Recurso: Adicionar a opção 'Usar apenas feições selecionadas' para a exportação DXF
Uma nova opção foi adicionada aos diálogos de exportação DXF que permitirá aos usuários exportar apenas as feições ativas na seleção atual.

Por padrão, esta configuração será definida como falso.

![](images/entries/28e6ac14aac9b118efadc23167f795da2bc0c19c.webp)

Este recurso foi financiado pelo [grupo de usuários do QGIS da Suíça](https://www.qgis.ch/)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
### Recurso: Importar/Exportar configurações do diálogo 'Exportação DXF'
Permite aos usuários salvar e restaurar as configurações de GUI para o diálogo de Exportação DXF, tornando possível exportar qualquer número de configurações para reutilização aprimorada ou compartilhá-las com colegas para colaboração aprimorada.

As configurações são exportadas para um arquivo XML que pode ser carregado na interface de configuração de Exportação DXF, substituindo os valores de configuração existentes.

![](images/entries/7f343b6a090823e6a090f4a33423cdd52fb655a8.webp)

Este recurso foi financiado pelo [grupo de usuários do QGIS da Suíça](https://qgis.ch/)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
## Formulários e Widgets
### Recurso: Adicionar suporte a CMYK para o elemento de cor
O suporte a cores CMYK foi adicionado para o elemento de cor em alinhamento com a [QEP de CMYK](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/283).

![](images/entries/b5572a60bcc06b580b55f42d2b87f6825daa5774.webp)

Este recurso foi financiado pela Métropôle de Bordeaux

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
### Recurso: Adicionar escopo de feição pai ao adicionar/editar uma feição filha através do elemento editor de relação
Um escopo current\_parent\_\* agora é fornecido ao adicionar e editar feições filhas através do elemento editor de relação do formulário de atributos.

Isso é muito útil em contextos onde uma feição ou valor capturado pode depender de a entidade pai estar sendo capturada ao mesmo tempo, mas como a feição pai ainda não foi capturada, os atributos e a geometria não podem ser recuperados.

Este recurso foi financiado por [Hansestadt Herford](https://www.herford.de/)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Adicionar "correspondência contém" ao autocompletar no elemento de relação de valor
Anteriormente, a função de autocompletar correspondia apenas a partir do início da string, mas uma nova opção de caixa de seleção permite aos usuários corresponder valores contidos em toda a string.

O comportamento antigo ainda é o padrão para o autocompletar, tornando esta configuração uma operação opcional (opt-in).

![](images/entries/3834e0b22600cce776ac149910fd9246bda6bd9c.webp)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Implementar a funcionalidade de agrupamento da relação de valor
A funcionalidade de agrupamento foi adicionada para o elemento editor de relação de valor, permitindo aos usuários reagrupar itens em conjuntos de valores. Os usuários também têm a opção de mostrar o valor do grupo como um nome de cabeçalho de grupo na caixa de combinação e nos elementos de tabela.

![](images/entries/3ef4fa48ee89cc91babb736dd477a1db6b66bcbc.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Camada legenda
### Recurso: Mostrar uma legenda de gradiente de cores para camadas de mapa de calor vetoriais
Em vez de não mostrar nenhuma legenda para essas camadas, o QGIS agora mostrará o gradiente de cores como uma barra de gradiente.

Os usuários podem controlar o texto para os rótulos de mínimo/máximo, a direção da barra e as configurações de fonte.

Esta atualização também introduziu alterações na API interna para renderizadores vetoriais, para que os renderizadores tenham a flexibilidade de criar outros tipos de nós de legenda além de `QgsSymbolLegendNodes` e forneçam a oportunidade para futuras extensões aos renderizadores existentes.

![](images/entries/06b024c9294de21d36cc6efb702c342106a6242d.webp)

Este recurso foi financiado por Rubicon Concierge Real Estate Services

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar filtro de árvore de camadas para "Mostrar apenas camadas corrompidas"
Quando verificado, apenas as camadas com fontes corrompidas serão mostradas na árvore.

Isso permite aos usuários encontrar facilmente camadas corrompidas em projetos grandes e complexos, onde de outra forma poderiam passar despercebidas!

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Processamento
### Recurso: Mostrar mais detalhes no diálogo de histórico
Uma nova exibição em árvore é fornecida para revisão de entradas do histórico de processamento, onde o item raiz para cada entrada mostra o log completo do algoritmo quando clicado, e os respectivos comandos python ou qgis\_process são exibidos como itens filhos.

Isso fornece informações mais úteis para os usuários que navegam pelo histórico, enquanto ainda disponibiliza todas as informações anteriores.

![](images/entries/34df4b46463545d3d9fc20168d386ffc04d9341d.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar a opção "Executar etapas selecionadas" ao designer de modelos
Uma nova ação permitirá aos usuários executar apenas as etapas selecionadas em um modelo, permitindo efetivamente que os usuários executem um subconjunto de um modelo.

O estado inicial será obtido de quaisquer execuções anteriores do modelo através do designer, de modo que os resultados de etapas anteriores no modelo fiquem disponíveis para as etapas selecionadas.

Isso torna possível para um usuário corrigir partes de um modelo grande, sem ter que executar constantemente o modelo inteiro para testar. Especialmente<br />útil quando as etapas anteriores no modelo consomem muito tempo!

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar a opção "Ver Camadas de Saída" para algoritmos filhos de modelos
Ao editar um modelo através do designer, uma nova opção de contexto de clique com o botão direito foi adicionada para "Ver Camadas de Saída" em qualquer etapa filha no modelo<br />que tenha sido executada. Selecionar esta opção adicionará as camadas de saída dessa etapa como novas camadas no projeto atual do QGIS.

Esta ação está disponível para todos os algoritmos filhos no modelo, mesmo que o modelo não esteja configurado para usar as saídas desses filhos como saídas do modelo. Esta ação também está sempre disponível após a execução do modelo, mesmo que o modelo em si falhe (p.ex. devido a uma etapa configurada incorretamente mais adiante no modelo).

Isso foi projetado como uma ação útil de depuração. Se o modelo de um usuário falhar (ou fornecer resultados inesperados), ele agora poderá rastrear o modelo e visualizar as saídas para as etapas suspeitas de serem problemáticas, evitando a necessidade de adicionar saídas temporárias a um modelo e reexecutá-lo para fins de teste.

Uma ação adicional "Ver Registro" também foi fornecida para que os usuários possam ver o registro de cada filho após o diálogo do algoritmo ter sido fechado.

![](images/entries/f4357f5df60617753cb9fc215f4cce96f34139b2.webp)

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Limiar de distância do ponto final para análise de rede
Um parâmetro opcional de limiar de distância do ponto final foi adicionado às ferramentas de análise de rede.

O comportamento anterior (e atual padrão) é que os pontos finais serão SEMPRE aderidos ao ponto mais próximo na camada de rede, independentemente de quão longe da rede eles estejam, resultando em erros onde os pontos são aderidos a uma borda a uma distância arbitrariamente distante.

O comportamento do limiar depende do algoritmo:
- Para a ferramenta "Área de serviço (da camada)", uma nova saída opcional foi adicionada para "feições não roteáveis". Esta saída conterá quaisquer feições que foram consideradas muito distantes da rede. Todas as outras feições que estiverem dentro da distância de tolerância da rede serão armazenadas na saída padrão da ferramenta.
- Para a ferramenta "Área de serviço (do ponto)", um erro será gerado se o ponto estiver muito longe da rede
- Para a ferramenta "Caminho mais curto (ponto a ponto)", um erro será gerado se o ponto de origem ou o de destino estiverem muito longe da rede.
- Para as ferramentas "Caminho mais curto (camada para ponto)" e "Caminho mais curto (ponto para camada)":
- Um erro será gerado se o **ponto** estiver muito longe da rede.
- Uma nova saída opcional foi adicionada para "feições não roteáveis". Esta saída conterá quaisquer feições que foram consideradas muito distantes da rede. Todas as outras feições que estiverem dentro da distância de tolerância da rede serão armazenadas na saída padrão da ferramenta.

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar suporte para decoradores puros de data e hora
O QGIS Processing anteriormente fornecia suporte para gerar e processar valores de data e hora como um tipo de data e hora explícito, mas este lançamento apoiará a definição de objetos de data e hora (datetime), hora (time) e data (date) como tipos de dados discretos.

Este recurso foi financiado por Ifremer

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)
## Opções de aplicativo e projeto
### Recurso: Adicionar opção de SRC vertical para projetos
Em consonância com a [QEP \#267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267), uma nova opção de SRC vertical foi adicionada aos projetos.

Se o SRC do projeto for um SRC composto, então o SRC vertical do projeto será o componente vertical do SRC principal do projeto. Caso contrário, será o valor explicitamente definido pelo usuário.

Os usuários podem especificar o SRC vertical através da aba Elevação das Propriedades do Projeto.

Se um SRC composto for definido como o SRC ativo para um projeto, o Sistema de Referência Vertical inferirá a definição do SRC vertical. Se o SRC atual do projeto for um SRC 2D/horizontal, os usuários poderão definir seu próprio SRC vertical explicitamente selecionado.

Esta funcionalidade não afeta a renderização ou o tratamento de feições e, atualmente, é apenas uma propriedade de metadados.

A API para objetos de projeto também foi estendida para suportar esta funcionalidade e agora inclui métodos para:
- verticalCrs(): Um novo método de projeto para buscar o Sistema de Referência Vertical
- [crs3D()](https://github.com/qgis/QGIS/pull/57107): Um getter explícito para recuperar um sistema de referência composto (combinação de crs e verticalCrs)
- [crs3D()](https://github.com/qgis/QGIS/pull/57107): Um getter explícito para recuperar um sistema de referência composto (combinação de crs e verticalCrs)

![](images/entries/83cc370834aa045a61e3021da640753f406f4a23.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar intervalo de elevação às propriedades do projeto
Essa configuração permite que os usuáriosspecifiquem os limites superior e inferior de elevação associados ao projeto, em alinhamento com o [QEP 201](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/201), proporcionando uma experiência de usuário equivalente para filtrar o intervalo de elevação, com a qual os usuários já podem estar familiarizados ao configurar as definições de intervalo temporal dentro dos projetos.

Isso pode ser especificado através da aba Elevação (renomeada de "Terreno") nas Propriedades do Projeto e estende a API da classe QgsProjectElevationProperties.

![](images/entries/c9f0765306562047cdba7a675587d484d5a7ce51.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Sensores
### Recurso: Suportar expansão de feições
Esta alteração permite que entidades SensorThings sejam expandidas para conter seus atributos de feições filhas relacionados, expondo o modelo relacional SensorThings como uma estrutura de tabela tradicional "plana" amigável a SIG.

Por exemplo, ao selecionar entidades Location, os usuários agora podem optar por expandir para "Things &gt; Datastreams &gt; Observations". Isso resultaria em várias feições de localização de pontos "empilhadas", uma correspondendo a cada observação, com os atributos para cada feição de ponto contendo os atributos de localização, thing, datastream e observation.

Esta funcionalidade é melhor usada quando combinada com alguma extensão, limite de feição ou opção de filtro personalizado, pois, caso contrário, isso pode resultar em solicitações muito pesadas para o serviço de backend!

Uma opção para limitar o número de feições filhas retornadas ao expandir é fornecida. Por padrão, uma quantidade conservadora de feições será retornada para reduzir a carga nos serviços e exigir que os usuários explicitamente "optem por" buscar grandes quantidades de feições.

![](images/entries/457f84d686c8c91d0fc894920ab462511226c0d2.webp)

Este recurso foi financiado por [BRGM](https://www.brgm.fr/en) e [Water4All Partnership](https://www.water4all-partnership.eu)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar suporte para Multidatastreams do SensorThings
Isso adiciona suporte ao tipo de entidade Multidatastream, conforme implementado na versão 1.1 do SensorThings "Extensão MultiDatastream".

Embora a especificação exija que os MultiDatastreams tenham uma geometria de polígono opcional, muitos servidores expõem diferentes tipos de geometria para esta entidade ou retornam erros ao tentar ler as geometrias de MultiDatastreams. Consequentemente, o QGIS agora expõe uma opção para carregar MultiDatastreams como camadas sem geometria junto com a opção padrão para carregá-los como camadas de polígono, permitindo que os usuários lidem com uma gama mais ampla de conexões.

Este recurso foi financiado por [BRGM](https://www.brgm.fr/en) e [Water4All Partnership](https://www.water4all-partnership.eu)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Delimitador de quadro de dados do sensor de porta serial
Uma nova opção de delimitador de quadro de dados foi adicionada à configuração do sensor de porta serial.

Nos casos em que vários quadros de dados são encontrados no último pedaço de dados enviado pela porta serial, esta implementação retornará todos os quadros de dados. Os usuários podem então usar uma expressão para dividir ainda mais o último valor de dados retornado do sensor em quadros individuais (p.ex., usando string\_to\_array).

![](images/entries/6cc5c72f2a9ff329f8a507e63e28d3771b26c0d3.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Adicionar uma configuração opcional de limite de feições
Permite definir um número máximo de feições a serem solicitadas do serviço, evitando sobrecarregar os serviços com muitas solicitações

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Implementar suporte a string de subconjunto para SensorThings
Isso permite definir filtros personalizados na camada, usando a sintaxe de filtro do SensorThings.

Uma GUI de filtro de camada personalizada é fornecida para filtros de camada SensorThings, facilitando a criação de filtros válidos pelos usuários usando a linguagem de filtro SensorThings.

Este recurso foi financiado por [BRGM](https://www.brgm.fr/en) e [Water4All Partnership](https://www.water4all-partnership.eu)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Gráficos de Perfil
### Recurso: Adicionar tolerância para linhas e polígonos
A ferramenta de perfil de elevação foi aprimorada com a adição de suporte a tolerância para linhas e polígonos (2D/3D), conforme ilustrado usando representações de furos de sondagem (do [complemento OpenLog](https://plugins.qgis.org/plugins/openlog/)).

Sem suporte a tolerâncias, qualquer feição de linha ou polígono é exibida em sua totalidade no gráfico de perfil de elevação assim que intercepta a curva de perfil. Ao adicionar suporte a tolerâncias definidas pelo usuário, apenas as fatias interceptadas da feição que se encontram dentro da região definida são renderizadas no gráfico.

![](images/entries/25b1f63397246b4195891a08956b38239e78df07.gif)

Este recurso foi financiado por CEA/DAM François Renard

Este recurso foi desenvolvido por [Benoit D.-M. - oslandia](https://github.com/benoitdm-oslandia)
## Provedores de dados
### Recurso: Adicionar filtragem baseada em extensão para camadas SensorThings
Permite que os usuários definam um limite de extensão para a camada para que as feições sejam carregadas apenas dentro desta extensão.

A extensão pode ser definida usando o Gerenciador de Fonte de Dados antes de adicionar a camada inicialmente, ou modificada dentro da aba fonte nas propriedades da camada.

Este recurso foi financiado por [BRGM](https://www.brgm.fr/en) e [Water4All Partnership](https://www.water4all-partnership.eu)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Suporte a prefixo de proxy web para URLs do ArcGIS
Um novo campo de prefixo é fornecido nas caixas de diálogo de configurações do ArcGIS, permitindo que os usuários definam o prefixo de URL de um proxy web usado para acessar serviços do ArcGIS, o qual será adicionado no início de todas as requisições.

![](images/entries/671e0f4b015b4a575c6bb1255317f0af56a6c056.webp)

Este recurso foi desenvolvido por [Vytax](https://github.com/Vytax)
### Recurso: Adicionar suporte para estimativa rápida de extensão em conexões SAP HANA
Os metadados de extensão armazenados podem ser utilizados com a nova conexão "usar metadados estimados", o que permite a estimativa de extensão pré-calculada e conectividade muito mais rápida em tabelas grandes.

Embora funções de agregação custosas sejam evitadas sempre que a extensão é recalculada, as informações de extensão para tabelas HANA só ficam disponíveis após uma mesclagem delta. Por padrão, esta opção utilizará um comportamento de fallback para o comportamento padrão de usar funções de agregação para computar extensões nos casos em que os dados estiverem indisponíveis (ou ainda não tiverem sido computados).

![](images/entries/cf6ffc5f71ca8d57e9f3f717bf3e960c5afb51e4.webp)

Este recurso foi desenvolvido por [Johannes Quast](https://github.com/jatsqi)
## QGIS Server
### Recurso: Limite padrão para resultados de GetFeatureInfo
Uma nova configuração permite que os usuários definam um valor FEATURE\_COUNT padrão individualmente para cada conexão WMS, com um valor padrão predefinido de 10.

Este padrão também funciona ao adicionar camadas WMS do navegador e pode ser substituído para cada camada quando adicionada a partir do gerenciador de fonte de dados.

A experiência padrão do usuário não mudou ao adicionar camadas do gerenciador de fonte de dados, portanto, o padrão de 10 ainda se aplica, a menos que seja explicitamente definido nas configurações de conexão.

![](images/entries/aa3907488d32cf1e90bb04115dfacffb5cdfee21.webp)

Este recurso foi financiado por [Grupo de usuários do QGIS na Alemanha (QGIS Anwendergruppe Deutschland e.V.)](https://qgis.de/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Adicionar informações de SRC na saída do WMS GetFeatureInfo quando diferir de WGS84
O GeoJSON exige explicitamente o uso de OGC:CRS84, mas quando uma requisição GetFeatureInfo que solicita explicitamente um SRC que não seja WGS84 é enviada a um QGIS Server WMS, a saída agora incluirá a definição do SRC de maneira compatível com o [formato de especificação GeoJSON](http://wiki.geojson.org/GeoJSON_draft_version_6#Specification) mais antigo, que incluía suporte a múltiplos Sistemas de Referência de Coordenadas.

Este recurso foi financiado por Eurométropole de Strasbourg

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
## Programabilidade
### Recurso: Adicionar funcionalidade de substituir / substituir tudo a QgsCodeEditorWidget
A nova funcionalidade de substituição permite substituir texto correspondente. Se a opção de busca por expressão regular estiver habilitada, os grupos capturados do padrão de expressão regular estarão disponíveis para uso na string de substituição usando o identificador numérico do grupo (p.ex. via `\1`).

Além disso, o editor de scripts de processamento foi portado para utilizar a classe e as funcionalidades de `QgsCodeEditorWidget`.

![](images/entries/286b7da77b39735f963327f8c0c373a4530023fc.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Registrar fontes de perfil de elevação personalizadas
Adicionamos uma nova classe `QgsProfileSourceRegistry` para permitir que desenvolvedores principais e de complementos registrem fontes de perfil diferentes de camadas de mapa (p.ex., baseadas em serviços web de perfil).

Para fazer isso, os complementos devem criar uma subclasse de `QgsAbstractPluginSource` e passá-la para o registro via `registerProfileSource()`. Da mesma forma, os complementos devem cancelar o registro (provavelmente em seu método `unload()`) de suas fontes registradas via `unregisterProfileSource()`.

Como outros registros do QGIS, o registro de fonte de perfil está disponível a partir do objeto `QgsApplication`: `QgsApplication.profileSourceRegistry()`.

Como outros registros do QGIS, o registro de fonte de perfil está disponível a partir do objeto `QgsApplication`: `QgsApplication.profileSourceRegistry()`.

![Exemplo de fonte de perfil personalizado](images/entries/custom_profile_source.webp)

Este recurso foi financiado pelo [grupo de usuários do QGIS da Suíça](https://www.qgis.ch/)

Este recurso foi desenvolvido por [Germán Carrillo](https://github.com/gacarrillor)
## Correções Importantes
### Recurso: Correções de bugs por Even Rouault (Spatialys)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| O QGIS não consegue carregar classes de feição de um .gdb com um ObjectID de 64 bits | [#57471](https://github.com/qgis/QGIS/issues/57471) | Provavelmente não é mais um bug com o GDAL 3.9 |  |
| O QGIS trava ao exportar dados de um serviço WFS como arquivo DXF | [#57139](https://github.com/qgis/QGIS/issues/57139) | Não é possível reproduzir |  |
| Problemas de conexão WFS após atualização do QGIS da LTR 3.28.2 para LTR 3.34.4 | [#56931](https://github.com/qgis/QGIS/issues/56931) | Não é um bug do QGIS |  |
| [GML] asGml3() cria GML inválido para CurvePolygon | [#57355](https://github.com/qgis/QGIS/issues/57355) | [PR #57476](https://github.com/qgis/QGIS/pull/57476) | [PR #57485](https://github.com/qgis/QGIS/pull/57485) |
| Provedor de processamento GDAL: Aviso "FutureWarning: Neither ogr.UseExceptions() nor ogr.DontUseExceptions() has been explicitly called" | [#57344](https://github.com/qgis/QGIS/issues/57344) | [PR #57477](https://github.com/qgis/QGIS/pull/57477) | Não apropriado |
| O QGIS não consegue criar arquivos geopackage conformes com carimbos de data/hora UTC "Z" | [#57262](https://github.com/qgis/QGIS/issues/57262) | [PR #57483](https://github.com/qgis/QGIS/pull/57483) | [PR #57548](https://github.com/qgis/QGIS/pull/57548) |
| O QGIS não consegue carregar classes de feição de um .gdb com um ObjectID de 64 bits | [#57471](https://github.com/qgis/QGIS/issues/57471) | [GDAL PR 9980](https://github.com/OSGeo/gdal/pull/9980) | N/A |
| [OAPIF] Campos definidos pelo servidor não são buscados ao criar uma nova feição | [#57486](https://github.com/qgis/QGIS/issues/57486) | [PR #57547](https://github.com/qgis/QGIS/pull/57547) | [PR #57549](https://github.com/qgis/QGIS/pull/57549) |
| QGIS 3.28.15: Feições de polígono de um GDB do ArcGIS viram TABELA após edição no QGIS | [#57536](https://github.com/qgis/QGIS/issues/57536) | [GDAL PR 10008](https://github.com/OSGeo/gdal/pull/10008) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Recurso: Correções de bugs por Alessandro Pasotti (itOpen / qcooperative)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Problema no GetFeatureInfo do QGIS Server em camada WMTS | [#57441](https://github.com/qgis/QGIS/issues/57441) | [PR #57491](https://github.com/qgis/QGIS/pull/57491) | na fila |
| Não é possível conectar ao SQL Server no QGIS 3.34.3 | [#56136](https://github.com/qgis/QGIS/issues/56136) | Não é possível reproduzir |  |
| Anotações em balão falham ao adotar formatação de texto | [#57423](https://github.com/qgis/QGIS/issues/57423) | Não é possível reproduzir |  |
| 'Gerar mosaicos XYZ' não renderiza rótulos de camadas do ArcGIS Vector Tile Service | [#57443](https://github.com/qgis/QGIS/issues/57443) | [PR #57517](https://github.com/qgis/QGIS/pull/57517) | na fila |
| Espaço vazio após o nome do host no SQL Server causa erro inconsistente | [#57358](https://github.com/qgis/QGIS/issues/57358) | [PR #57518](https://github.com/qgis/QGIS/pull/57518) | na fila |
| Algoritmos de processamento GDAL/OGR podem gerar silenciosamente um resultado incorreto se uma entrada for uma camada "de memória" vetorial com uma coluna "fid" | [#57343](https://github.com/qgis/QGIS/issues/57343) | [PR #57522](https://github.com/qgis/QGIS/pull/57522) | na fila |
| a ordenação de linhas da tabela de atributos não funciona | [#57338](https://github.com/qgis/QGIS/issues/57338) | [PR #57624](https://github.com/qgis/QGIS/pull/57624) | na fila |
| Incapaz de editar elementos no layout de impressão após bloquear um elemento | [#57331](https://github.com/qgis/QGIS/issues/57331) | [PR #57543](https://github.com/qgis/QGIS/pull/57543) | na fila |
| QGIS 3.34 LTR não carrega serviços REST com referenciadores | [#57288](https://github.com/qgis/QGIS/issues/57288) | Não é possível reproduzir (no master) |  |
| Nova conexão PostGIS/Postgres NÃO está salvando nome de usuário/senha quando solicitado | [#57284](https://github.com/qgis/QGIS/issues/57284) | [PR #57544](https://github.com/qgis/QGIS/pull/57544) |  |
| definir o tamanho da fonte de rotulagem para menos de 0,3 trava o QGIS com unidades em metros | [#57336](https://github.com/qgis/QGIS/issues/57336) | [PR #57560](https://github.com/qgis/QGIS/pull/57560) |  |
| Servidor: Incompatibilidade de ID de coleção de serviços OAPIF/WFS3 | [#57556](https://github.com/qgis/QGIS/issues/57556) | [PR #57561](https://github.com/qgis/QGIS/pull/57561) | na fila |
| [Gerenciador de leiaute] A função de expressão wordwrap falha se o item da legenda estiver definido como oculto | [#57589](https://github.com/qgis/QGIS/issues/57589) | Não é possível reproduzir (no master) - fechado pelo autor original |  |
| [ux][leiautes] Corrigir mutex de estilo de item de legenda | não relatado | [PR #57605](https://github.com/qgis/QGIS/pull/57605) | N/A |
| A saída da expressão não será exibida até que você abra a tabela de atributos (camadas PostGIS) | [#57578](https://github.com/qgis/QGIS/issues/57578) | Não é possível reproduzir (no master e 3.36) |  |
| O QGIS Server posiciona incorretamente os objetos do mapa na saída quando há mais de um mapa | [#57631](https://github.com/qgis/QGIS/issues/57631) | Não é um bug |  |
| A feição atualmente selecionada ainda está marcada como "modificada" após salvar na visualização de formulário da tabela de atributos | [#57644](https://github.com/qgis/QGIS/issues/57644) | [PR #57674](https://github.com/qgis/QGIS/pull/57674) |  |
| String JSON não lida do GPKG | [#57673](https://github.com/qgis/QGIS/issues/57673) | [PR #57707](https://github.com/qgis/QGIS/pull/57707) | N/A |
| mapas de valores ignoram o comprimento do campo | [#57634](https://github.com/qgis/QGIS/issues/57634) | [PR #57690](https://github.com/qgis/QGIS/pull/57690) |  |
| Os resultados da identificação para o valor de dados raster não usam o separador decimal correto | [#57765](https://github.com/qgis/QGIS/issues/57765) | [PR #57769](https://github.com/qgis/QGIS/pull/57769) | na fila |
| Problema na lista suspensa de relação de valores - A seleção da lista suspensa reverte para o valor padrão ao selecionar a opção de subtipo | [#57808](https://github.com/qgis/QGIS/issues/57808) | Não é possível reproduzir (aguardando feedback) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Recurso: Correções de bugs por David Signer (OPENGIS)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Elemento de ação exibido incorretamente | [#33464](https://github.com/qgis/QGIS/issues/33464), [#57398](https://github.com/qgis/QGIS/issues/57398), [#56966](https://github.com/qgis/QGIS/issues/56966) | [PR #57475](https://github.com/qgis/QGIS/pull/57475) | Não apropriado |
| As variáveis de propriedades personalizadas variableNames e variableValues são limpas quando existe mais de uma variável personalizada de camada | [#57334](https://github.com/qgis/QGIS/issues/57334) | [PR #57490](https://github.com/qgis/QGIS/pull/57490) | Não apropriado |
| Os valores padrão dependentes de outros campos não são aplicados corretamente quando o campo não faz parte do formulário criado pelo Designer de Arrastar e Soltar | [#57411](https://github.com/qgis/QGIS/issues/57411) | [PR #57527](https://github.com/qgis/QGIS/pull/57527) | Não apropriado |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [David Signer (OPENGIS)](https://www.opengis.ch/)
### Recurso: Correções de bugs por Sandro Santilli (strk)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Melhorias na documentação da árvore de código-fonte | não relatado | [PR #57594](https://github.com/qgis/QGIS/pull/57594) |  |
| A conversão para letras minúsculas do DB manager do QGIS está quebrada | [#52898](https://github.com/qgis/QGIS/issues/52898) | [PR #57645](https://github.com/qgis/QGIS/pull/57645) |  |
| Tipo "money" (postgresql) interpretado como string | [#25529](https://github.com/qgis/QGIS/issues/25529) | [PR #57513](https://github.com/qgis/QGIS/pull/57513) |  |
| Corrigir execução do podman de testes baseados em contêiner | [#57724](https://github.com/qgis/QGIS/issues/57724) | [PR #57688](https://github.com/qgis/QGIS/pull/57688) |  |
| O QGIS 3.34 não consegue identificar relações do PostgreSQL quando construídas usando chaves compostas | [#56420](https://github.com/qgis/QGIS/issues/56420) | [PR #57653](https://github.com/qgis/QGIS/pull/57653) | [PR #57817](https://github.com/qgis/QGIS/pull/57817) |
| Corrigir descoberta de chave composta do PostgreSQL | [#56420](https://github.com/qgis/QGIS/issues/56420) | [PR #57653](https://github.com/qgis/QGIS/pull/57653) | [PR #57817](https://github.com/qgis/QGIS/pull/57817) |
| A extensão dos dados obtidos da coluna GEOGRAPHY do PostGIS não pode ser alterada | [#30294](https://github.com/qgis/QGIS/issues/30294) | [PR #57514](https://github.com/qgis/QGIS/pull/57514) |  |
| O teste test_core_project falha se o TMPDIR estiver definido para qualquer coisa que não seja /tmp | [#57610](https://github.com/qgis/QGIS/issues/57610) | [PR #57606](https://github.com/qgis/QGIS/pull/57606) |  |
| Os testes criam diretórios em ~/.local/share | [#50587](https://github.com/qgis/QGIS/issues/50587) |  |  |
| Diretório /tmp cheio de arquivos temporários do QGIS após a execução do ctest | [#48884](https://github.com/qgis/QGIS/issues/48884) |  |  |
| O teste test_provider_postgresprovider TestPyQgsPostgresProvider.testExtent não testa a extensão | [#57818](https://github.com/qgis/QGIS/issues/57818) | [PR #57829](https://github.com/qgis/QGIS/pull/57829) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Sandro Santilli (strk)](https://strk.kbt.io/)
### Recurso: Correções de bugs por Julien Cabieces (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Evitar interrupção no resumo quando a lista de erros estiver vazia | não relatado | [PR #57658](https://github.com/qgis/QGIS/pull/57658) | [PR #57661](https://github.com/qgis/QGIS/pull/57661) |
| Símbolo de máscara da camada atual não listado no painel de estilo | [#57248](https://github.com/qgis/QGIS/issues/57248) | [PR #57679](https://github.com/qgis/QGIS/pull/57679) | [PR #57783](https://github.com/qgis/QGIS/pull/57783) |
| A máscara de linha de marcador não funciona para impressões de leiaute ou exportações em PDF | [#57564](https://github.com/qgis/QGIS/issues/57564) | [PR #57694](https://github.com/qgis/QGIS/pull/57694) |  |
| O QGIS é interrompido durante a vetorização de linhas | [#57617](https://github.com/qgis/QGIS/issues/57617) | Não é possível reproduzir |  |
| Interrupção ao executar o Verificador de Topologia para validar edições corretivas. | [#53425](https://github.com/qgis/QGIS/issues/53425) | [PR #57695](https://github.com/qgis/QGIS/pull/57695) | [PR #57712](https://github.com/qgis/QGIS/pull/57712) |
| Interrupções do Verificador de Topologia | [#57627](https://github.com/qgis/QGIS/issues/57627) | [PR #57695](https://github.com/qgis/QGIS/pull/57695) | [PR #57712](https://github.com/qgis/QGIS/pull/57712) |
| A compilação do Debian sid Qt6 falha na compilação do sip, vinculações Python | [#57760](https://github.com/qgis/QGIS/issues/57760) | problema upstream, aguardar resposta da lista de discussão PyQt/sip |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Julien Cabieces (Oslandia)](https://oslandia.com/)
### Funcionalidade: Correções de bugs por Jacky Volpes (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| a ferramenta de feição copiar/colar define os campos inteiros/decimais da feição de destino como 0 se os campos da feição de origem forem NULL | [#57710](https://github.com/qgis/QGIS/issues/57710) | [PR #57851](https://github.com/qgis/QGIS/pull/57851) | [PR #57855](https://github.com/qgis/QGIS/pull/57855) |
| Camada Postgres com colunas de geometria múltipla falha ao exportar | [#57757](https://github.com/qgis/QGIS/issues/57757) | Não é um bug |  |
| Ferramenta de georreferenciamento: nome padrão para exportação com acento em francês (_modifié) | [#55389](https://github.com/qgis/QGIS/issues/55389) | [Transifex](https://app.transifex.com/qgis/QGIS/translate/#fr/$/412589941?q=text%3A_modified) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Funcionalidade: Correções de bugs por Jean Felder (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| qgsabstractmaterialsettings: Manipular seleção em addParametersToEffect | não relatado | [PR #57803](https://github.com/qgis/QGIS/pull/57803) | não propagado para versões anteriores |
| qgs3daxis: Corrigir seleção de face de cubo | não relatado | [PR #57848](https://github.com/qgis/QGIS/pull/57848) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Jean Felder (Oslandia)](https://oslandia.com/)
### Funcionalidade: Correções de bugs por Nyall Dawson (North Road)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Corrigir bugs relacionados a exportações vetoriais com máscara seletiva | [#50734](https://github.com/qgis/QGIS/issues/50734) | [PR #57843](https://github.com/qgis/QGIS/pull/57843) | Muito intrusivo |
| Corrigir bugs relacionados a exportações vetoriais com máscara seletiva | [#54788](https://github.com/qgis/QGIS/issues/54788) | [PR #57703](https://github.com/qgis/QGIS/pull/57703) | Muito intrusivo |
| Corrigir bugs relacionados a exportações vetoriais com máscara seletiva | [PR #57623](https://github.com/qgis/QGIS/pull/57623) | Muito intrusivo |  |
| Corrigir bugs relacionados a exportações vetoriais com máscara seletiva | [PR #57498](https://github.com/qgis/QGIS/pull/57498) | Muito intrusivo |  |
| Pressionar Esc deve limpar os resultados de identificação atuais | [#47984](https://github.com/qgis/QGIS/issues/47984) | [PR #57774](https://github.com/qgis/QGIS/pull/57774) | N/A |
| Corrigir alguns vetores do GRASS exibidos incorretamente como conjuntos de dados | não relatado | [PR #57780](https://github.com/qgis/QGIS/pull/57780) | [PR #57786](https://github.com/qgis/QGIS/pull/57786) |
| Não tentar carregar strings de extensão como camadas | [#57758](https://github.com/qgis/QGIS/issues/57758) | [PR #57772](https://github.com/qgis/QGIS/pull/57772) | [PR #57787](https://github.com/qgis/QGIS/pull/57787) |
| Limitar a classificação por intervalo fixo para gerar no máximo 999 classes | [PR #50290](https://github.com/qgis/QGIS/pull/50290) | [PR #57722](https://github.com/qgis/QGIS/pull/57722) | Não apropriado |
| Não tentar conectar o elemento a camadas de mosaicos vetoriais nulas | não relatado | [PR #57721](https://github.com/qgis/QGIS/pull/57721) | N/A |
| Não exibir o aviso inválido "Estilo não encontrado no banco de dados" ao adicionar camadas de mosaicos vetoriais | não relatado | [PR #57714](https://github.com/qgis/QGIS/pull/57714) | Não apropriado |
| Substituir a configuração de extensão padrão de processamento por uma configuração baseada em string | [#57676](https://github.com/qgis/QGIS/issues/57676) | [PR #57702](https://github.com/qgis/QGIS/pull/57702) | Não apropriado |
| Corrigir tentativas incorretas de carregar saídas de modelos para projetos | [#57698](https://github.com/qgis/QGIS/issues/57698) | [PR #57701](https://github.com/qgis/QGIS/pull/57701) | [PR #57715](https://github.com/qgis/QGIS/pull/57715) |
| Corrigir o diálogo de adição de feição que não restaura a posição quando exibido de forma modal | não relatado | [PR #57686](https://github.com/qgis/QGIS/pull/57686) | [PR #57700](https://github.com/qgis/QGIS/pull/57700) |
| Corrigir a ação "Abrir em editor externo" no editor de scripts Python | não relatado | [PR #57682](https://github.com/qgis/QGIS/pull/57682) | Não apropriado |
| Corrigir recursos de pré-busca corrompidos para camadas raster | não relatado | [PR #57663](https://github.com/qgis/QGIS/pull/57663) | [PR #57667](https://github.com/qgis/QGIS/pull/57667) |
| Corrigir informações de tipo de campo ausentes, por exemplo, nas dicas de ferramenta do cabeçalho horizontal na tabela de atributos | não relatado | [PR #57621](https://github.com/qgis/QGIS/pull/57621) | Não apropriado |
| Não tentar pintar em imagem indexada | não relatado | [PR #57601](https://github.com/qgis/QGIS/pull/57601) |  |
| Fixar (clamp) valores para a função set_color_part para evitar avisos do Qt quando valores fora do intervalo forem especificados | não relatado | [PR #57600](https://github.com/qgis/QGIS/pull/57600) |  |
| Adicionar alguns testes para renderização de texto com marcadores RTL | [PR #57586](https://github.com/qgis/QGIS/pull/57586) |  |  |
| Corrigir orientação baseada em rotação quando a rotulagem HTML estiver habilitada | não relatado | [PR #57582](https://github.com/qgis/QGIS/pull/57582) | Muito intrusivo |
| Corrigir tamanho de fonte definido por dados que é ignorado quando a rotulagem HTML está ativa | não relatado | [PR #57582](https://github.com/qgis/QGIS/pull/57582) | Muito intrusivo |
| Não definir @value para altura da linha ao avaliar alinhamento multilinha | não relatado | [PR #57582](https://github.com/qgis/QGIS/pull/57582) | Muito intrusivo |
| Não tentar carregar strings de SRC como camadas de mapa | [#57494](https://github.com/qgis/QGIS/issues/57494) | [PR #57508](https://github.com/qgis/QGIS/pull/57508) | [PR #57541](https://github.com/qgis/QGIS/pull/57541) |
| Não tentar carregar strings de SRC como camadas de mapa | [#57494](https://github.com/qgis/QGIS/issues/57494) | [PR #57576](https://github.com/qgis/QGIS/pull/57576) | [PR #57579](https://github.com/qgis/QGIS/pull/57579) |
| Corrigir ferramenta de extensão de linha quando SRC da camada != SRC do mapa | [#49267](https://github.com/qgis/QGIS/issues/49267) | [PR #57575](https://github.com/qgis/QGIS/pull/57575) |  |
| Corrigir buffers incorretos desenhados para o item de rótulo HTML | não relatado | [PR #57551](https://github.com/qgis/QGIS/pull/57551) | [PR #57571](https://github.com/qgis/QGIS/pull/57571) |
| Corrigir tamanhos de máscara de etiqueta que são redefinidos para 0 | não relatado | [PR #57555](https://github.com/qgis/QGIS/pull/57555) | [PR #57569](https://github.com/qgis/QGIS/pull/57569) |
| Corrigir tabulações no texto da legenda | [#56981](https://github.com/qgis/QGIS/issues/56981) | [PR #57554](https://github.com/qgis/QGIS/pull/57554) | N/A |
| Corrigir cores para novas categorias de diagrama que não são escolhidas aleatoriamente | [#56862](https://github.com/qgis/QGIS/issues/56862) | [PR #57532](https://github.com/qgis/QGIS/pull/57532) | [PR #57539](https://github.com/qgis/QGIS/pull/57539) |
| Tornar os ícones da caixa de combinação de estilos de pincel e traço visíveis em temas escuros | não relatado | [PR #57506](https://github.com/qgis/QGIS/pull/57506) | [PR #57510](https://github.com/qgis/QGIS/pull/57510) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
