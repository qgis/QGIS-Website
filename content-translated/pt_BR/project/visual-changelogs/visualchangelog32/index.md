---
HasBanner: false
draft: false
releaseDate: '2018-06-22'
section: projeto
sidebar: true
title: Alterar registro para QGIS 3.2
type: visual-changelog

---
{{<content-start >}}
# Alterar registro para QGIS 3.2{#changelog32 }
![image1](images/projects/8f04d904f903b8bff930e6c968fe46928e6cc012.png)

Data de lançamento: 2018-06-22

O melhor lançamento do QGIS de todos os tempos! O QGIS 3.2 traz uma lista massiva de novas alterações — cujos destaques tentaremos cobrir aqui. Como sempre, lembramos que o QGIS é um projeto de código aberto e, se puder, considere apoiar nosso trabalho por meio de [doações]({{< ref "/funding/donate.md" >}}), [associações de suporte]({{< ref "/funding/membership.md" >}}) ou contribuições para a documentação do código, website e assim por diante.

**Agradecimentos**

Gostaríamos de agradecer aos desenvolvedores, documentadores, testadores e a todas as muitas pessoas que doam seu tempo e esforço (ou financiam pessoas para fazê-lo). Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, visite [qgis.org](https://qgis.org) e dê uma mãozinha!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras grandes e pequenas para o projeto pode ser vista em nossa [lista de doadores]({{< ref "/funding/donate.md" >}}). Se você gostaria de se tornar um membro mantenedor oficial, visite [nossa página de membros mantenedores]({{< ref "/funding/membership.md" >}}) para obter detalhes. Apoiar o QGIS nos ajuda a financiar nossas reuniões de desenvolvedores semestrais, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa dos membros mantenedores atuais é fornecida abaixo — nosso muito obrigado a todos os nossos apoiadores!

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - de fato queremos encorajar pessoas de todo o lado para usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Patrocinadores para a versão 3.2 do QGIS
Um agradecimento especial a todos os nossos [membros de suporte, patrocinadores e doadores]({{< ref "/funding/membership.md" >}}) por nos ajudarem a tornar este lançamento possível!
## Geral
### Funcionalidade: O novo formato de arquivo de projeto compactado .qgz agora é o formato padrão
QGZ foi adicionado como um formato opcional no 3.0. Ter esse formato como o formato padrão facilitará muito o caminho para ir para um contêiner capaz de incorporar recursos como SVG, dados offline no GPKG, rampas de cores, plug-ins ou scripts.

![image29](images/entries/15e0d291ccc9722a61ed5d2611d3ac4c0eef3685.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [OSLANDIA - Paul Blottiere](https://github.com/pblottiere)
### Recurso: Filtrando por valores de campo no Construtor de Consultas
Ao criar um novo filtro de expressão no construtor de consultas, agora você pode filtrar o painel de visualização de valores de campo.

![image30](images/entries/731d930d07ca6d35f6bff727ef94a6322fcf21d0.gif.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Salvatore Larosa](https://github.com/slarosa)
### Característica: Tela FULL Mapa via Ctrl-Shift-Tab
Além de Ctrl-Tab, agora você pode usar Ctrl-Shift-Tab, que mostrará o Mapa e APENAS o Mapa, sem mais barras de ferramentas ou botões (ou mesmo sem Título da Janela, em combinação com F11). Ótimo para projeção de mapa de tela cheia via Beamer ou em grandes telas. Você ainda pode ampliar e deslocar! (Baseado no trabalho de Mathieu Pellerin)

![image31](images/entries/e05bfa8d423465a0ec6697fac1d21dfeee177aea.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por Richard Duivenvoorde
## Ferramentas de mapa
### Funcionalidade: simplificar ferramenta de mapa agora também pode suavizar recursos
A ferramenta de mapa Simplificar Feições foi renomeada para \"Simplificar/Suavizar Feições\" e agora suporta a suavização interativa de feições.

![image2](images/entries/eca7851f8710661b929a99722afd28707f5926b3.png.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Funcionalidade: Identify Tool com opções extras
Com as novas melhorias, o usuário agora pode usar ferramentas semelhantes à Seleção para identificar vários recursos.

Este recurso foi financiado pelo Conselho do Condado de Leicestershire e pelo Conselho Distrital de East Hampshire

Este recurso foi desenvolvido por [Martin Dobias e Viktor Sklencar](https://www.lutraconsulting.co.uk)
### Feição: Armazene também o estado expandido / recolhido dos nós no mapa Temas
Cada tema de mapa também registrará quais camadas, grupos e itens de legenda serão expandidos. Assim, quando um tema de mapa é selecionado, os estados expandidos / recolhidos são aplicados na árvore de camadas.

![image3](images/entries/0cfc7d80448436d67a4b1e92773e66eda5900a57.PNG.400x300_q85_crop.webp)

Este recurso foi financiado por [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) dentro do projeto ERIKUS](https://www.arpa.piemonte.it/)

Este recurso foi desenvolvido por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) e [Faunalia](https://www.faunalia.eu)
### Recurso: Modo automático \"Zoom para Seleção\" para novas visualizações de mapa
Uma nova vista de mapa pode ser configurada para ampliar automaticamente a seleção atual. Poderia ser combinado com diferentes temas de mapas, como neste exemplo.

![image4](images/entries/17848d809ce5a999115619ace229b6f07dba272a.PNG.400x300_q85_crop.webp)

Este recurso foi financiado por [Technology One](https://www.technologyonecorp.com/)

Este recurso foi desenvolvido por [Nathan Woodrow](https://nathanw.net/)
### Feição: Escolha do método de simplificação para simplificar a ferramenta de mapa
Isso permite que diferentes técnicas sejam usadas para a simplificação na ferramenta interativa de simplificação de mapa, incluindo o algoritmo de simplificação "Visvalingam", que é mais agradável cartograficamente.

![image5](images/entries/085ad891fdc2b416a89603a6962544d165f2cef1.PNG.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Feição: add zoom to related feature in forms
Um novo botão aparece no subformulário do atributo do recurso quando um ou mais registros são selecionados em uma tabela relacionada. O botão aproxima o mapa desses recursos se eles tiverem geometrias.

![image6](images/entries/697d671bf6227445e10f9c899c0740b4225c1e7f.PNG.400x300_q85_crop.webp)

Este recurso foi desenvolvido por Jürgen Fischer
### Característica: Áreas / comprimentos / perímetros cartesianos em identificar resultados
No QGIS 3.2, mostramos as áreas elipsoidais e cartesianas, comprimentos e perímetros separadamente no painel de identificação de resultados. Ver as duas medições distintas oferece aos usuários uma melhor compreensão de possíveis problemas em cálculos de área ou distância causados por projeções incorretas ou escolhas elipsoides.

![image7](images/entries/28e185f928be7d08fd2971828a1daed53c224394.png.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Expressões
### Expressões
- color_grayscale_average()
- color_mix_rgb()
- flip_coordinates()
- wedge_buffer()
- tapered_buffer()
- buffer_by_m()

Nova variáveis:
- \@project_home
- \@project_author
- \@project_abstract
- \@project_creation_date
- \@project_identifier
- \@project_keywords

Este recurso foi desenvolvido por Mathieu Pellerin, Nyall Dawson
### Expressão: Construtor de expressões mais útil
O construtor de expressões agora facilita a criação de expressões dentro do QGIS!
- O construtor agora mostra a descrição dos valores definidos pelos dados, incluindo o intervalo de valores esperados da expressão
- Ctrl + clicar em um nome de função na expressão atual abrirá automaticamente a ajuda para essa função
- Agora mostra indicadores para partes de expressões com erros
- Mostra uma lista completa de mensagens de erro obtidas a partir da análise da expressão

![image8](images/entries/a296b411a0950f6bbd9af3c3cffec90b509b6e78.png.400x300_q85_crop.webp)

Este recurso foi financiado por [Technology One](https://www.technologyonecorp.com/)

Este recurso foi desenvolvido por [Nathan Woodrow](https://nathanw.net/)
## Interfaçe de usuário
### Funcionalidade: painel Camadas: indicadores para camadas de mapa filtradas
A árvore de camadas (ToC) da janela principal ganha suporte para indicadores que são exibidos quando uma camada vetorial possui um filtro aplicado. Isso torna mais fácil para os usuários entenderem que estão visualizando um subconjunto de todos os dados. Clicar no ícone do indicador abre o construtor de consultas.

Isso adiciona um mini-framework para exibição de ícones extras nas exibições de árvore de camadas ao lado de nomes de camadas e grupos. O texto da dica de ferramenta pode ser associado a indicadores para fornecer um contexto extra aos indicadores. Além disso, um sinal é emitido quando o usuário clica em indicadores e ações personalizadas podem ser definidas. A ideia é que os indicadores possam ser usados no futuro para um relatório sutil de vários bits de informação, por exemplo:
- camada de mapa com geometrias inválidas
- camada de mapa com exceções de reprojeção on-the-fly
- camada de mapa tem fonte de dados em falta
- camada de mapa com CRS inválido

![image9](images/entries/ff2206aa7147ca68357ea4e3a1354bc231fb49cc.png.400x300_q85_crop.webp)

Este recurso foi financiado por [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) dentro do projeto ERIKUS](https://www.arpa.piemonte.it/)

Este recurso foi desenvolvido por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) e [Faunalia](https://www.faunalia.eu)
### Funcionalidade: Permitir a personalização do prefixo de filtros de localização
Os prefixos dos filtros do localizador agora podem ser personalizados nas configurações da aplicação, na aba "Localizador"

![image10](images/entries/d45b0ff62c8013eed8171c3bc42c9cdacc7dac10.png.400x300_q85_crop.webp)

Este recurso foi financiado pelo [Grupo de Usuários do QGIS na Suíça](https://qgis.ch)

Este recurso foi desenvolvido por [Denis Rouzaud, OPENGIS.ch](https://opengis.ch)
### Funcionalidade: Abertura de vetor e rasterização armazenada em serviços HTTP (S), FTP ou na nuvem
Na versão 3.2, os painéis vetorial e raster do gerenciador de fonte de dados foram atualizados para simplificar a abertura de conjuntos de dados vetoriais e rasters armazenados em HTTP(S), FTP ou serviços em nuvem. Suporte básico a autenticação HTTP(S) incluído.

![image11](images/entries/06e06201fb4db385ae14d6932353ce0b0b035e83.jpg.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funcionalidade: calculadora rápida na barra de pesquisa do localizador
O QGIS 3.2 permite a avaliação de expressões simples (bem, na verdade QUALQUER expressão do QGIS... então você pode usar agregados e afins se realmente quiser!) inserindo "= " seguido de uma expressão na barra do localizador. Se uma expressão válida for inserida, os usuários terão a opção de copiar o resultado para a área de transferência.

P.ex., inserir "= 10/3" exibe uma entrada no localizador "Copiar '3.3333333' para a área de transferência".

![image12](images/entries/873ea8846c5f2f2cea56e8d4602bb41ac0567d7d.png.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: atalhos para painéis de alternância
Ctrl + {no} atalho

Este recurso foi financiado por [Technology One](https://www.technologyonecorp.com/)

Este recurso foi desenvolvido por [Nathan Woodrow](https://nathanw.net/)
### Recurso: Marcador de pesquisa no localizador
Permite procurar marcadores espaciais. Clicar duas vezes em um resultado da pesquisa aumentará o zoom do marcador.

Vídeo curto: <https://www.youtube.com/watch?v=ymW4TU8QWy4>

O novo filtro apresenta-se com o prefixo "b" e com tr( "Spatial bookmarks" ) como nome de exibição.

Este recurso foi desenvolvido por Klavs Pihlkjær
### Recurso: fechar e reverter ações do projeto
Duas novas ações foram adicionadas ao menu "Projeto"
- "Fechar": Fecha o projeto ativo, retornando a janela do QGIS para a lista "Projetos Recentes"
- "Reverter": Restaura o projeto ativo para o último estado salvo, descartando todas as alterações não salvas

![image13](images/entries/3801ee06f51aa6517fd1c4a5de5eafffd4114f71.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por Nathan Woodrow, Nyall Dawson
### Funcionalidade: indicador de alterações não guardadas na barra de título
O QGIS 3.2 agora segue a abordagem padrão de interface do usuário para indicar que o projeto atual possui alterações não salvas, adicionando um prefixo "*" ao nome do projeto na barra de título da aplicação. Isso facilita a visualização de alterações não salvas em um único relance!

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: atraso de dicas de mapa configurável
Este recurso foi desenvolvido por jdugge
### Funcionalidade: Mover camada ou grupo para o painel superior da camada
Move a (s) camada (s) ou grupo (s) selecionado (s) para o topo do painel da camada.

Este recurso foi desenvolvido por Mie Winstrup
### Recurso: copiar o conteúdo do painel de estatísticas para o botão da área de transferência
Agora é possível copiar a tabela de saída do painel de estatísticas para a área de transferência.

![image14](images/entries/0d1f4be90052251c05a1fc351dd099aaa92c65f7.png.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funcionalidade: páginas Definições de Pesquisa, Opções e Propriedades do Projeto do localizador
Vídeo curto: <https://www.youtube.com/watch?v=duB2YekUmV0>

O novo filtro apresenta-se com o prefixo "s" e com tr( "Settings" ) como nome de exibição.

Este recurso foi desenvolvido por Klavs Pihlkjær
### Recurso: Indicadores para camadas e grupos incorporados
Camadas e grupos de projetos incorporados agora são sinalizados por um indicador "incorporado" prático, tornando imediatamente claro para os usuários quais camadas e grupos foram incorporados dentro de um projeto.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Simbologia
### Característica: cores mais agradáveis para novas camadas
As cores "aleatórias" atribuídas a novas camadas de mapa não são mais "aleatórias", mas sim selecionadas aleatoriamente a partir de uma paleta predefinida de cores "visualmente agradáveis". Diga adeus àquelas camadas verdes horrorosas!

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Renderização
### Recurso: Decoração melhorada dos direitos autorais do mapa
- Suporte de expressão para o texto de copyright.
- Opções aprimoradas de formatação de texto, incluindo sombras, contornos, planos de fundo, etc.

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: O tamanho da fonte da barra de escala da janela principal e a família podem ser personalizados
Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Caminho e tamanho SVG personalizados para a decoração da seta norte
Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
## Gestão de dados
### Recurso: Atualizar uma visão materializada
A partir do navegador, com um clique direito em uma visão materializada, você pode atualizá-lo.

![image15](images/entries/125ee6837700d992fb8b6452ab1b346ba96c5cce.png.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Etienne Trimaille](https://github.com/Gustry)
### Recurso: suporte Z e M para edição off-line
A edição offline agora também suporta camadas com coordenadas Z e M.

Este recurso foi financiado por [Oester Messtechnik](https://messtechnik.ch/)

Este recurso foi desenvolvido por [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Matéria: Metadados para projetos do QGIS
Continuando o trabalho de metadados iniciado no QGIS 3.0, o 3.2 agora suporta metadados para projetos do QGIS. Isso permite que metadados detalhados sejam definidos nas propriedades do projeto, incluindo resumos, palavras-chave, detalhes de contato, links, etc.

![image16](images/entries/eb1394b46bf05e8a9b6be480cac4382c2f22a865.png.400x300_q85_crop.webp)

Este recurso foi financiado por Arpa Piemonte (Departamento de Geologia e Medo) dentro do projeto ERIKUS

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com) e [Faunalia](https://www.faunalia.eu)
## Formulários e Widgets
### Recurso: Layout de várias colunas para o widget de relação de valor de seleção múltipla
O widget de relação de valor com seleção múltipla ativada agora suporta várias colunas. Isso permite melhor uso do espaço da tela horizontal.

![image17](images/entries/5fb9e551ed835b45161f3a2e9a94320dc50d5b97.gif.400x300_q85_crop.webp)

Este recurso foi financiado pelo [Grundbuch- und Vermessungsamt des Kanton Zug](https://www.zg.ch/behoerden/direktion-des-innern/grundbuch-und-vermessungsamt/gis-fachstelle)

Este recurso foi desenvolvido por [David Signer, OPENGIS.ch](https://opengis.ch)
### Funcionalidade: Permitir usar uma URL para formulários de atributos personalizados (arquivo da interface do usuário)
O arquivo da interface do usuário será baixado em todas as sessões no primeiro uso. Isso torna possível distribuir facilmente os arquivos atualizados da interface do usuário para os clientes.

Este recurso foi financiado por [SIRS](http://www.sirs-fr.com)

Este recurso foi desenvolvido por [Denis Rouzaud, OPENGIS.ch](https://opengis.ch)
### Recurso: formulários de detalhamento (em cascata)
O QGIS 3.2 introduz suporte a formulários de detalhamento (em cascata), onde os valores disponíveis em um campo dependem dos valores de outros campos. Este recurso permite que os usuários criem expressões de "relação de valor" com base no valor atual de outro campo no mesmo formulário. Quando o usuário modifica o valor de um campo, as opções disponíveis em todos os campos relacionados são filtradas para corresponder ao novo valor — permitindo uma estratégia de filtragem hierárquica (detalhamento ou em cascata) dentro de um formulário.

![image18](images/entries/5990ff168d5b6b41176de4fa487964b97c32fafc.gif.400x300_q85_crop.webp)

Este recurso foi financiado por Grant Boxer, NaturalGIS, Tudor Bărăscu, NotioGIS, République e cantão de Neuchâtel, Arpa Piemonte, Nelson Silva, Grupo de Usuários Dinamarqueses QGIS, Bo Victor Thomsen e Lene Fischer, North River Geographic

Este recurso foi desenvolvido por [Alessandro Pasotti (North Road)](https://north-road.com)
## Camada legenda
### Feição: Texto opcional em cima de símbolos para camadas vetoriais
Esse recurso permite que os usuários adicionem informações extras aos símbolos da legenda.

![image19](images/entries/2e1e6a3c4b154c35642096a4c2235c2b2d706200.png.400x300_q85_crop.webp)

Este recurso foi financiado por [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) dentro do projeto ERIKUS](https://www.arpa.piemonte.it/)

Este recurso foi desenvolvido por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) e [Faunalia](https://www.faunalia.eu)
### Funcionalidade: Copiar e Colar Grupo / Camadas de um projeto QGIS para outro.
Permitindo copiar e colar grupos ou camadas entre projetos e perfis.

Este recurso foi desenvolvido por [Salvatore Larosa](https://github.com/slarosa)
## Compositor de mapas
### Feição: Fonte de tabela definida por dados para itens da tabela de atributos
Quando uma tabela de atributos é definida para uma fonte de "Feições da camada", esse novo recurso permite que a camada vetorial subjacente da qual as feições são originadas seja definida por dados.

(Todos os atributos de tabela existentes (configurações de coluna) são deixados intactos, portanto, a configuração de uma tabela de dados definida em uma camada com campos diferentes resultará em colunas vazias na tabela.)

Este recurso foi financiado por [Kartoza/InaSAFE](http://kartoza.com/en/)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Funcionalidade: metadados do projeto incorporados em exportações de layout
Salvar um layout de impressão em SVG, PDF ou imagens agora incorporará todos os metadados do projeto no arquivo criado. O suporte para diferentes elementos de metadados depende do formato de exportação individual.

Este recurso foi financiado por Arpa Piemonte (Departamento de Geologia e Medo) dentro do projeto ERIKUS

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Funcionalidade: Melhor formatação do texto da barra de ferramentas
O QGIS 3.2 permite que toda a gama de opções de formatação de texto seja usada no texto da barra de ferramentas, por ex. buffers, sombras e formas de fundo.

O texto da barra de escala ilegível é coisa do passado!

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Processamento
### Funcionalidade: Algoritmo 'Unir por tabela de atributos' aprimorado
O algoritmo 'Unir por tabela de atributos' foi atualizado para suportar junções de um para muitos (ou seja, criar feições separadas para cada feição correspondente), bem como uma opção para descartar registros que não puderam ser unidos. Além disso, agora pode ser especificado um prefixo opcional para os campos unidos.

![image20](images/entries/93dd2a52ae3ed2b7a3842f6379d033fabc7932fe.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin, Nyall Dawson](http://www.imhere-asia.com/)
### Recurso: Carregar script do modelo
Nova opção para carregar scripts de processamento de um modelo personalizado

![image21](images/entries/fce801da5d7b82a1038f19d603d64046e6a399a0.gif.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Matteo Ghetta (Faunalia)](http://www.faunalia.eu/)
### Recurso: Algoritmo de Filtro de Recurso para Modelos de Processamento
Adicione um novo algoritmo de filtro de recurso para o modelador de processamento. Permite filtrar recursos de uma fonte com base em expressões e enviar recursos correspondentes para saídas diferentes como produtos finais ou pipeline de algoritmo diferente para processamento adicional.

Leia esta [postagem no blog para mais informações](http://www.opengis.ch/2018/05/28/how-to-filter-features-in-qgis-using-the-graphical-processing-modeler/).

![image22](images/entries/3b1e5e0d5b1874d2e3f0cbb8070eb82dedd89a4e.png.400x300_q85_crop.webp)

Este recurso foi financiado pelo [Grupo de Usuários do QGIS na Suíça](https://qgis.ch)

Este recurso foi desenvolvido por [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Recurso: histograma zonal
Esse novo algoritmo acrescenta campos que representam contagens de cada valor exclusivo de uma camada de raster contida em zonas definidas como polígonos.

![image23](images/entries/577c3ed7ed7875d51e968a135bfd532f97d692c8.jpg.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funcionalidade: Portar os algoritmos Union, Difference e Intersection para C++
Os algoritmos nativos de geoprocessamento do QGIS foram portados de Python para C++. Além do ganho de desempenho, vários bugs foram resolvidos com esta atualização.

Este recurso foi financiado por [InaSAFE DFAT](https://www.dfat.gov.au/)

Este recurso foi desenvolvido por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Funcionalidade: Algoritmo 'Projetar pontos (cartesiano)'
Este novo algoritmo de Processamento projeta pontos de uma camada de ponto de entrada por uma distância especificada e por um rolamento (azimute). Suporta parâmetros dinâmicos para a distância e o rumo, de modo que a distância e o rumo possam ser obtidos de valores ou expressões de campo.

Este recurso foi financiado por [Nyall Dawson (North Road)](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Funcionalidade: valores de parâmetros dinâmicos para mais algoritmos
O QGIS 3.2 estende o trabalho iniciado na versão 3.0 para permitir parâmetros "dinâmicos" para algoritmos de Processamento selecionados. Os parâmetros dinâmicos permitem que os usuários usem expressões ou valores de campo para especificar o valor de um parâmetro enquanto o algoritmo é executado; assim, p.ex., o tamanho do buffer pode ser calculado dinamicamente para cada feição individual processada com buffer.

Em 3.2, os seguintes algoritmos suportam parâmetros dinâmicos:
- Excluir orifícios
- Remover Vértices Duplicados
- Simplificar
- Suavizar
- Aderir à grade
- Subdidivir
- Transecto de shapes
- Traduzir

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Funcionalidade: Algoritmo de buffer multi-anel (distância constante)
Este novo algoritmo calcula um buffer de anéis múltiplos ('donuts') para todas as feições em uma camada de entrada, usando uma distância fixa ou dinâmica e um número de anéis.

Este recurso foi desenvolvido por Alex Bruy
### Funcionalidade: Novos algoritmos "segmentize"
No QGIS 3.2, dois novos algoritmos para segmentar geometrias curvas foram adicionados ao Processing.

"Segmentar por distância máxima": A segmentação é realizada especificando a distância de deslocamento máxima permitida entre a curva original e a representação segmentada.

"Segmentar por ângulo máximo": A segmentação é realizada especificando o ângulo de raio máximo permitido entre os vértices na geometria retificada (p.ex., o ângulo do arco criado a partir do centro do arco original até os vértices de saída consecutivos na geometria linearizada).

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Funcionalidade: Opção para criar pontos em todas as partes do polígono
Os algoritmos "Centroide" e "Ponto na superfície" possuem uma nova opção para criar pontos para cada parte individual das geometrias de entrada.

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: algoritmo de recursos de rotação
Este novo algoritmo permite a rotação de feições por um ângulo definido. A rotação pode ocorrer em torno de um ponto predefinido ou do centroide de cada feição individual.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Funcionalidade: Sinuosidade da linha em "Adicionar atributos de geometria"
O algoritmo "Adicionar atributos de geometria" agora calcula a sinuosidade da linha e a distância em linha reta para camadas de linhas.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: importar fotos georreferenciadas
No QGIS 3.2, um novo algoritmo "Importar fotos georreferenciadas" foi adicionado ao Processamento. Ele permite a seleção de uma pasta que será escaneada em busca de arquivos jpg que contenham georreferenciamento, criando uma camada PointZ com o resultado, contendo atributos de caminho da foto, altitude, direção e carimbo de data/hora.

Opcionalmente, a varredura pode ser recursiva e você pode criar uma tabela opcional de fotos que não puderam ser lidas ou com geotags ausentes.

O algoritmo define automaticamente a tabela de saída para usar um widget de recursos externo para exibir as fotos vinculadas no formulário de atributo.

![image24](images/entries/399ace1f3d437044b9fb478afb820372195b79d8.png.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Funcionalidade: Trocar algoritmo de valores de coordenadas x / y
Esse algoritmo troca os valores das coordenadas X e Y nas geometrias de entrada. Ele pode ser usado para reparar geometrias que acidentalmente tiveram seus valores de latitude e longitude invertidos.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Funcionalidade: Opção de ordem de classificação para "Adicionar campo incremental"
Essa alteração permite que os usuários configurem, opcionalmente, uma ordem de classificação para usar ao atribuir valores no algoritmo Add Incremental Field. Anteriormente, os valores eram sempre adicionados usando a ordem original dos recursos. Com essa mudança, os usuários podem controlar a ordem na qual os recursos são atribuídos a valores.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Característica: Indicador para unidades de parâmetros de distância
Quando um algoritmo usa um parâmetro do tipo "distância", as unidades agora serão exibidas ao lado do parâmetro. Isso evita a confusão ao executar algoritmos que usam distâncias onde a unidade depende de uma camada ou de um parâmetro de SRC - p.ex., o parâmetro de distância no algoritmo de buffer fornece a distância em unidades da camada... portanto, agora no QGIS 3.2, exibimos essas unidades diretamente dentro do diálogo. Esperamos que isso leve a menos confusão por parte do usuário e a "buffers de 1000 graus" acidentais!

Além disso - se a unidade estiver em graus, um pequeno ícone de aviso será exibido ao lado do parâmetro. A dica de ferramenta para este ícone aconselha os usuários a reprojetarem dados em um sistema de coordenadas local projetado e adequado.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Funcionalidade: o log do algoritmo pode ser salvo / limpo / copiado
Na caixa de diálogo de execução do algoritmo, novos botões foram adicionados para permitir que os usuários salvem o log atual (em arquivos de texto ou HTML), copiem o conteúdo do log para a área de transferência e limpem o log.

Este recurso foi financiado pela SMEC / SJ

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: algoritmo de buffer de cunha
Este novo algoritmo cria buffers em forma de cunha a partir de pontos de entrada.

O parâmetro azimute fornece o ângulo (em graus) para o meio da cunha para apontar. A largura do buffer (em graus) é especificada pelo parâmetro width. Observe que a cunha se estenderá até a metade da largura angular de cada lado da direção do azimute. O raio externo do buffer é especificado pelo raio externo e, opcionalmente, um raio interno também pode ser especificado.

O algoritmo suporta parâmetros dinâmicos para azimute, largura e raio.

A saída nativa desse algoritmo é de geometrias CurvePolygon, mas elas podem ser automaticamente segmentadas para polígonos, dependendo do formato de saída.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: buffers de largura variável
Novos algoritmos de Processamento foram adicionados para criar buffers de largura variável, incluindo buffers afilados (com um diâmetro de início e fim especificado) e buffers de largura variável a partir de valores de string de linha m.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Reclassificar algoritmos de varredura
Dois novos algoritmos de reclassificação de rasterização QGIS nativos foram adicionados ao Processing. Estes são simples de usar, mas rápidos e estáveis, e funcionam para QUALQUER tipo de camada de varredura suportada pelo QGIS!
- Reclassificar por camada: reclassifica uma imagem usando os intervalos especificados por meio de campos min / max / value de uma tabela de vetores
- Reclassificar por tabela: reclassifica uma imagem usando uma tabela fixa inserida por usuários na caixa de diálogo do algoritmo

Este recurso foi financiado pela SMEC / SJ

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Funcionalidade: Algoritmo de união com uma única camada
O algoritmo de união agora pode ser executado com apenas uma única camada de entrada para resolver quaisquer sobreposições entre as feições da camada. Por exemplo, se uma área for coberta por três feições, essa área será recortada dessas feições e três novas feições serão adicionadas, copiando os atributos das feições originais.

![image25](images/entries/a32fa9ccc63bd3f91e6696ee8f9aef32f61b4691.png.400x300_q85_crop.webp)

Este recurso foi financiado por [InaSAFE DFAT](https://www.dfat.gov.au/)

Esta funcionalidade foi desenvolvida por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Opções de aplicativo e projeto
### Recurso: camadas obrigatórias no projeto
As camadas necessárias não podem ser removidas do projeto. Isso adiciona segurança extra para proteger os usuários do projeto da remoção de camadas que possam achar desnecessárias (por exemplo, usados em junções, relações, expressões).

![image26](images/entries/b65c47d1a41ab4a7ad545696b4985ebd7edb9f75.png.400x300_q85_crop.webp)

Este recurso foi financiado por [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) dentro do projeto ERIKUS](https://www.arpa.piemonte.it/)

Este recurso foi desenvolvido por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) e [Faunalia](https://www.faunalia.eu)
### Funcionalidade: Salvando e carregando projetos no banco de dados PostgreSQL
Os usuários agora podem salvar seus projetos dentro de um banco de dados PostgreSQL. Os projetos podem ser salvos no menu **Projetos > Salvar Em > PostgreSQL** e carregados usando o menu **Projetos > Carregar De > PostgreSQL**. Os projetos salvos no banco de dados também podem ser carregados por meio da doca do navegador (os projetos aparecem sob o esquema onde foram salvos, junto com outras camadas).

O salvamento/carregamento de projetos do QGIS deve ser explicitamente habilitado nas configurações de conexão do PostgreSQL: há uma nova opção "Permitir salvar/carregar projetos QGIS no banco de dados" que está desativada por padrão.

Uma nova API foi introduzida permitindo a criação de implementações personalizadas de armazenamento de projetos (podem ser usadas por complementos). QEP relacionada: <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/118>

Este recurso foi financiado por [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) dentro do projeto ERIKUS](https://www.arpa.piemonte.it/)

Este recurso foi desenvolvido por [Martin Dobias, Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk) e [Faunalia](https://www.faunalia.eu)
## Navegador
### Recurso: Salvar / carregar conexões para ladrilhos XYZ
No painel Navegador, as entradas de XYZ Tiles podem ser exportadas / importadas para / de um arquivo XML.

![image27](images/entries/678a1f4686de353f4a04fc83877e27c18d2fca7d.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Salvatore Larosa](https://github.com/slarosa)
### Funcionalidade: o caminho inicial do projeto pode ser definido manualmente
Este novo recurso no QGIS 3.2 permite que o caminho inicial do projeto (usado pelo navegador para criar o item 'Início do Projeto') seja definido pelos usuários para um projeto, em vez de corresponder sempre ao local onde o projeto é salvo.

Isso permite que os usuários definam o início do projeto para uma pasta que contenha dados e outros conteúdos, sendo especialmente útil para organizações onde os projetos QGIS não são armazenados na pasta raiz do 'projeto' organizacional.

Os caminhos iniciais do projeto também podem ser definidos para caminhos relativos, em cujo caso eles serão relativos ao local salvo do projeto.

O caminho pode ser definido por meio do diálogo Propriedades do Projeto, ou clicando com o botão direito no item do navegador Início do Projeto e selecionando 'Definir Início do Projeto'.

![image28](images/entries/db297eb148a7d62dd58aab40dca32ee91d148831.png.400x300_q85_crop.webp)

Este recurso foi financiado pela SMEC / SJ

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Provedores de dados
### Funcionalidade: Suporte para estilos de camadas
O trabalho inicial foi feito para introduzir camadas de malha que suportam a exibição de dados em malhas estruturadas ou não estruturadas (grades), além de camadas raster e vetoriais. Este ainda é um trabalho em andamento, esperado para estar totalmente pronto no QGIS 3.4. O trabalho até o momento levou à criação de uma nova biblioteca MDAL para manipulação de diferentes formatos de dados baseados em malha e há novas APIs introduzidas sob o capô, no entanto, a interface do usuário ainda não está implementada.

Para mais informações, veja:

<https://github.com/qgis/QGIS-Enhancement-Proposals/issues/119>

e

<https://github.com/lutraconsulting/MDAL>

![image32](images/entries/91c7bf725bc4afecc9efbeaedc8e98ad153b73b4.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Peter Petrik e Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk)
### Funcionalidade: Definir automaticamente o estilo padrão para camadas para camadas do ArcG Feature Server
Quando as camadas de um Feature Server são carregadas no QGIS 3.2, elas terão automaticamente o mesmo estilo aplicado conforme foi especificado para aquela camada no servidor, correspondendo a aparência da camada quando ela é carregada no ArcGIS.

Este recurso foi financiado pela SMEC / SJ

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: consultas Oracle mais rápidas
Certas operações são muito aceleradas para camadas do Oracle, por exemplo valor insensível a maiúsculas corresponde a recursos.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Funcionalidade: Restringir lista de tabelas para uma conexão de banco de dados Oracle com um esquema predefinido
Essa alteração permite que um esquema seja configurado nas propriedades de conexão para uma conexão de banco de dados Oracle. Se definido, apenas as tabelas nesse esquema serão verificadas e listadas para a conexão.

Anteriormente, existia a opção de restringir a varredura a tabelas pertencentes ao usuário, mas essa opção não suporta o caso de uso em que uma conexão precisa acessar tabelas de um usuário diferente, e a configuração padrão "escanear tudo" é muito custosa (já que frequentemente leva vários minutos para ser executada, especialmente quando tabelas sem geometria são exibidas).

Este recurso foi financiado por [Open Spatial](http://www.openspatial.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: suporte somente leitura para geometrias Oracle curvas
Anteriormente, essas geometrias eram descartadas silenciosamente.

Este recurso foi financiado por [Open Spatial](http://www.openspatial.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Complementos
### Funcionalidade: Adicionar histórico de consultas no DB Manager
No 3.2, é possível armazenar consultas SQL. O histórico de consultas está disponível na guia Janela da SQL do plug-in do DB Manager.

![image33](images/entries/9c6074aaf1e989c460833535788d0b396a677e34.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Salvatore Larosa](https://github.com/slarosa)
### Funcionalidade: Execução SQL do DB Manager em segundo plano
Este recurso foi desenvolvido por Paul Blottiere
## Feições 3D
### Recurso: Polígonos 3D: Opcionalmente, gerar faces traseiras
Às vezes, os conjuntos de dados com polígonos 3D não têm ordenação consistente de vértices (no sentido horário versus anti-horário) e causam resultados sub-ótimos na visualização 3D: alguns polígonos (paredes) parecem estar ausentes se o preenchimento de face traseira estiver ativado ou alguns polígonos são sombreados incorretamente se o abatimento de face traseira estiver desabilitado. Com a nova opção ** Adicionar faces de retorno ** ativada, o tessellator gerará triângulos em ambas as direções (frente e verso), o que melhora bastante a qualidade de renderização de tais conjuntos de dados.

A única desvantagem ao usar esta opção é que mais memória gráfica é usada (o dobro de dados de vértices). Certifique-se de definir o modo de descarte (culling) como "Traseiro" ("Back") ao usar esta opção, caso contrário não haverá diferença visível, pois a cena ainda renderizará polígonos com sombreamento incorreto.

A imagem contém um conjunto de dados de prédios 3D Praga disponível gratuitamente.

![image34](images/entries/875e423e7a857a509812da6f46d468486fb7fd99.png.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)

{{<content-end >}}
