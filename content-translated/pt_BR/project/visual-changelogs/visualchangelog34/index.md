---
HasBanner: false
draft: false
releaseDate: '2018-10-26'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.4
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.4{#changelog34 }
![image0](images/entries/splash34vs.webp)

Data de lançamento: 26-10-2018

O primeiro lançamento de longa duração (LTR) do QGIS 3. O QGIS 3.4 acaba de ser lançado. Após cinco lançamentos de pontos de consolidação (3.4.5), ele substituirá o LTR anterior nos repositórios de pacotes em fevereiro de 2019 (consulte o [cronograma de lançamento]({{< ref "resources/roadmap#release-schedule" >}})). Este é um salto gigante para o projeto - nosso primeiro lançamento de longa duração baseado na plataforma 3.x. Para os usuários que estão migrando do LTR 2.18, há uma enorme lista de novos recursos e alterações impactantes nesta nova versão LTR. Tenha em mente que os complementos 3.x são incompatíveis com os complementos 2.x, portanto, analise o uso dos seus complementos com cuidado e, se possível, ajude a migrar complementos antigos para a nova plataforma. Se ainda não o fez, dê uma olhada nos registros de alterações da [Versão 3.0](../visualchangelog30) e da [Versão 3.2](../visualchangelog32) para entender todo o escopo das alterações no lançamento 3.4.

**Agradecimentos**

Gostaríamos de agradecer aos desenvolvedores, documentadores, testadores e a todas as muitas pessoas que doam seu tempo e esforço (ou financiam pessoas para fazê-lo). Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, visite [qgis.org](https://qgis.org) e dê uma mãozinha!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras grandes e pequenas para o projeto pode ser vista em nossa [lista de doadores]({{< ref "/funding/donate/donors.md" >}}). Se você gostaria de se tornar um membro mantenedor oficial, visite [nossa página de membros mantenedores]({{< ref "/funding/membership.md" >}}) para obter detalhes. O apoio ao QGIS nos ajuda a financiar nossas reuniões semestrais de desenvolvedores, manter a infraestrutura do projeto e financiar os esforços de correção de bugs. Uma lista completa de apoiadores atuais é fornecida abaixo - nosso muito obrigado a todos os nossos apoiadores!

{{<fund type="active" >}}

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - de fato queremos encorajar pessoas de todo o lado para usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

![image1](images/projects/750d7d9b7e9dbd498202c4b1288a0cbceb1cd65b.png)

{{<table-of-contents >}}
## Geral
### Recurso: Flatpak
O QGIS agora está disponível como um aplicativo Flatpak no [flathub](https://flathub.org/apps/search/qgis). O Flatpak (antigo xdg-app) é um utilitário de software para implantação de software, gerenciamento de pacotes e virtualização de aplicações para computadores de desktop Linux. Ele permite que os usuários instalem diferentes versões do QGIS no Linux sem precisar recompilar ou usar o Docker. É um pacote completo com todas as bibliotecas incluídas e usa seus próprios locais de perfil de usuário. Portanto, você precisará de algum espaço em disco e novos hábitos ao trabalhar com o Flatpak, mas é excelente!

[![image28](images/entries/48295bdab734a17ef03ea6bacf182708618e0980.webp)](images/entries/48295bdab734a17ef03ea6bacf182708618e0980.webp)

Este recurso foi financiado por [Aleix Pol](https://github.com/aleixpol)

Este recurso foi desenvolvido por [Aleix Pol](https://github.com/aleixpol)
### Recurso: Arquivos SVG podem ser embutidos em projetos e símbolos
Permite que imagens SVG para simbologia, etiquetas, etc., sejam embutidas diretamente dentro de um arquivo de projeto (ou estilo QML, ou modelo de impressão QPT!) codificando o SVG como uma string base64 padrão.

Além disso, arquivos embutidos podem ser extraídos de projetos e símbolos e salvos de volta em arquivos SVG baseados em disco.

Este recurso foi financiado por [SMEC/SJ](http://smec.com)

Esta funcionalidade foi desenvolvida por [Nyall Dawson](https://north-road.com)
### Recurso: Aceleração baseada em OpenCL
Este recurso foi financiado por [QGIS.org](https://qgis.org)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://qgis.org)
## Expressões
### Recurso: novas variáveis e funções para expressões
Muitas novas funções de expressão foram adicionadas no QGIS 3.4. Elas incluem várias funções úteis para trabalhar e manipular matrizes e objetos de mapas (dicionários).
- **json_to_map**: Converte um valor de string codificado em JSON em um objeto do tipo mapa (dicionário)
- **map_to_json**: Converte um objeto do tipo mapa (dicionário) em um valor de string codificado em JSON
- **hstore_to_map**: Converte um valor hstore em um objeto do tipo mapa (dicionário)
- **map_to_hstore**: Converte um objeto do tipo mapa (dicionário) em um valor hstore
- **array_foreach**: Percorre uma matriz e executa uma expressão em cada item da matriz, retornando uma nova matriz contendo cada valor calculado
- **array_filter**: Filtra uma matriz de acordo com uma expressão
- **raster_value**: Retorna um valor amostrado de uma camada raster em um ponto especificado
- **to_dms**: Converte um valor numérico em uma string formatada em Graus, Minutos, Segundos
- **to_dm**: Converte um valor numérico em uma string formatada em Graus, Minutos
- **line_substring**: Retorna a porção de uma geometria de linha (ou curva) que cai entre as distâncias inicial e final especificadas (medidas a partir do início da linha). Os valores Z e M são interpolados linearmente a partir dos valores existentes.
- **generate_series(start,stop,step)**: Cria um array contendo uma sequência de números.

Adicionalmente, algumas novas variáveis também foram disponibilizadas para uso em expressões do QGIS:
- **\@canvas_cursor_point**: Contém um valor de ponto representando a posição atual do cursor do mouse dentro da tela principal do mapa
- **\@map_layers**: Contém um array de todas as camadas que estão visíveis no mapa
- **\@map_layer_ids**: Contém um array de todos os IDs de camadas para as camadas visíveis no mapa

[![image2](images/entries/ced45b9dd1f58c80aef504344f515a28e33e9e4a.webp)](images/entries/ced45b9dd1f58c80aef504344f515a28e33e9e4a.webp)

Este recurso foi desenvolvido por [Etienne Trimaille, Matteo Ghetta, Matthias Kuhn, Mathieu Pellerin, Nyall Dawson](https://qgis.org)
### Recurso: Conclusão de código para o construtor de expressões
Autocompletação de código no editor de expressões.
- Variáveis, nomes de funções e nomes de campos são propostos e inseridos automaticamente ao escrever expressões
- Os parâmetros da função são mostrados enquanto são preenchidos

[![image3](images/entries/df385d837684dcb42633c66b5c566925803f3406.gif)](images/entries/df385d837684dcb42633c66b5c566925803f3406.gif)

Este recurso foi financiado por [OPENGIS.ch](https://www.opengis.ch/)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch/)
## Ferramentas de mapa
### Recurso: Identificar ou selecionar feições com base em um polígono existente
Muitas vezes é útil selecionar/identificar feições que estão cobertas por um polígono existente. Para isso, os usuários podem usar as ferramentas \"Selecionar Feições por Polígono\" e \"Identificar Feições por Polígono\", mas era necessário traçar manualmente o polígono de interesse. Este novo recurso permite ao usuário clicar com o botão direito no mapa e escolher uma feição de polígono existente nessa localização no menu pop-up - esse polígono será usado como entrada para seleção ou identificação.

[![image4](images/entries/ee07ddaa42114f923a4fae5429bd8d2f93e66ce5.webp)](images/entries/ee07ddaa42114f923a4fae5429bd8d2f93e66ce5.webp)

Este recurso foi financiado por Leicestershire County Council

Este recurso foi desenvolvido por [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Interfaçe de usuário
### Recurso: Seleção automática de arquivos exportados no gerenciador de arquivos
Sempre que um item da barra de mensagens estiver vinculado a um arquivo criado (p.ex. após exportar um layout ou camada de mapa), o link agora abrirá diretamente a pasta contendo este arquivo no navegador de arquivos do sistema operacional E pré-selecionará o arquivo criado. É um atalho super útil que acelera as operações de arquivo após uma exportação do QGIS!

[![image5](images/entries/0ccd6bdae5b0df6d65c259ef08f38032fe4ee34f.gif)](images/entries/0ccd6bdae5b0df6d65c259ef08f38032fe4ee34f.gif)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Nova opção \"Abrir Diretório\" para projetos desativados na página de boas-vindas
Esta nova opção no menu de contexto do botão direito para entradas desativadas na página de boas-vindas permite que os usuários abram o caminho existente mais próximo da localização original do projeto em seu gerenciador de arquivos, para com sorte ajudá-los a localizar novamente projetos ausentes/movidos/renomeados.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Melhorias de UX para Camadas Temporárias de Rascunho
As Camadas Temporárias de Rascunho no QGIS podem ser muito úteis quando uma camada \"descartável\" é necessária, como ao pré-processar dados em várias etapas. No entanto, elas podem ser uma armadilha para usuários desinformados que podem não perceber que o conteúdo da camada será perdido permanentemente quando o projeto atual do QGIS for fechado. Consequentemente, um novo ícone indicador foi adicionado, o qual aparece ao lado de quaisquer camadas temporárias de rascunho na árvore de camadas, tornando imediatamente claro quais camadas são apenas temporárias.

Também é muito mais fácil fazer a transição dessas camadas temporárias para formatos permanentes baseados em disco. Você pode clicar no novo ícone indicador ou selecionar \"Tornar Permanente\" no menu de contexto da camada. O QGIS então solicitará um local para salvar a camada temporária e, em seguida, a substituirá no mesmo lugar (mantendo o mesmo ID de camada, estilo, configurações de formulário, etc.).

[![image6](images/entries/135600d5ba3c15dd0b4b6386cdd5cbf5a59ce3c2.webp)](images/entries/135600d5ba3c15dd0b4b6386cdd5cbf5a59ce3c2.webp)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Melhorias no gerenciador de tarefas
O elemento do gerenciador de tarefas do QGIS (mostrado na barra de status sempre que uma tarefa em segundo plano está sendo executada) agora mostra um tempo restante estimado e o tempo de conclusão para tarefas demoradas em segundo plano. Este Tempo Estimado de Chegada é calculado usando uma interpolação linear simples com base no tempo decorrido e no progresso atual da tarefa, permitindo que os usuários saibam se têm tempo apenas para tomar um café instantâneo na cozinha do escritório ou dar uma volta no quarteirão para tomar um café adequado feito por um barista antes que essa longa tarefa de processamento seja concluída...

Adicionalmente, o QGIS usa os mecanismos padrão de relatório de progresso do sistema operacional em mais plataformas e ocasiões no QGIS 3.4. Algumas tarefas de longa duração (que não são executadas em segundo plano), como exportações de atlas, agora mostram seu progresso por meio do mecanismo do sistema operacional e exibem notificações de conclusão úteis.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Hiperlinks para conjuntos de dados vetoriais e rasters locais no painel de informações
Para conjuntos de dados vetoriais e rasters locais, a aba Informações dentro do Diálogo de propriedades da camada agora apresenta hiperlinks de caminho de arquivo de origem. Ao clicar no hiperlink, o navegador de arquivos do sistema será aberto e destacará automaticamente o conjunto de dados.

[![image7](images/entries/6891c502c6506b88398e9bfb3e266598823c5765.webp)](images/entries/6891c502c6506b88398e9bfb3e266598823c5765.webp)

Este recurso foi financiado por [iMhere Asia](https://www.imhere-asia.com/)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.imhere-asia.com/)
### Recurso: Melhorias no gerenciador de estilos
O Diálogo do Gerenciador de Estilos do QGIS (que permite aos usuários configurar e gerenciar suas próprias bibliotecas de símbolos e gradientes de cores) agora abre de forma não modal, para que possa ser usado junto com a janela principal do QGIS (assim como o diálogo do Gerenciador de Layouts e as janelas do Designer de Layout de Impressão).

Também melhoramos a pré-visualização de símbolos dentro do painel Estilização de Camadas, adicionando um botão de alternância para alternar entre uma visualização de ícone grande e uma visualização de lista detalhada de símbolos. Passar o cursor sobre símbolos (e cores!) agora mostra uma pré-visualização grande do símbolo. Por fim, tornamos as listas de símbolos mais amigáveis a telas de alta DPI.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Interface e experiência polidas para o painel de navegação
Muito trabalho foi feito para este lançamento para melhorar a interface de usuário e a experiência do painel de navegação, incluindo correções de HiDPI, melhorias em conjuntos de dados vetoriais/rasters compactados e um conjunto de ícones atualizado.

A funcionalidade também foi adicionada, incluindo a capacidade de criar um novo diretório diretamente a partir do menu de contexto do navegador. O navegador agora também mostra uma gama mais completa de opções para conexões do SQL Server, correspondendo àquelas opções que já estavam disponíveis para outras conexões de banco de dados.

[![image8](images/entries/579042fca8a22be300449c3b55629fced75316b8.webp)](images/entries/579042fca8a22be300449c3b55629fced75316b8.webp)

Este recurso foi desenvolvido por Mathieu Pellerin (iMHere Asia), Nyall Dawson (North Road)
### Recurso: Elemento de gráfico e desenhos QML
Um novo tipo de elemento de formulário de camada vetorial para exibir itens graficamente atraentes e interativos, como gráficos ou desenhos técnicos no formulário de atributos, foi adicionado no QGIS 3.4. O elemento possui uma configuração flexível, incluindo modelos de exemplo e suporte a expressões.

[![image9](images/entries/1bc81f284db61667934e9a7e0969303f59fe06d2.gif)](images/entries/1bc81f284db61667934e9a7e0969303f59fe06d2.gif)

Este recurso foi financiado por [Projeto QGIS](https://qgis.org/)

Este recurso foi desenvolvido por [David Signer e Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Simbologia
### Recurso: Estilização de camada de malha
- Adicionando conjuntos de dados à camada de malha a partir do painel de propriedades
- Painel de informações e fonte no painel de propriedades
- Seleção do conjunto de dados ativo (painel de propriedades ou de estilização)
- Estilização de contornos/escalares (painel de propriedades ou de estilização)
- Estilização da moldura de malha (painel de propriedades ou de estilização)
- Estilização de setas vetoriais (painel de propriedades ou de estilização)

Este recurso foi financiado por [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Este recurso foi desenvolvido por [Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk/blog/2018/10/18/mdal/)
### Recurso: Classificar simetricamente no renderizador graduado
Este recurso foi financiado por <https://github.com/pierreloicq>

Este recurso foi desenvolvido por <https://github.com/pierreloicq>
### Recurso: Exportação e importação parcial de QML
Ao exportar e importar estilos para e de arquivos `.qml`, agora é possível selecionar um subconjunto de seções. Isso permite salvar e restaurar partes de uma configuração de camada enquanto omite outras. Por exemplo, é possível exportar apenas a simbologia de uma camada e, ao importar esse arquivo de estilo QML para uma camada, qualquer configuração nos formulários e widgets ou outras propriedades não será afetada. Também é possível manipular apenas seções individuais de um estilo ao usar copiar/colar.

[![image10](images/entries/93836361649c4b182b46e143014d7f30be674187.webp)](images/entries/93836361649c4b182b46e143014d7f30be674187.webp)

Este recurso foi financiado pelo [grupo qwat](http://qwat.org/)

Este recurso foi desenvolvido por [Denis Rouzaud (OPENGIS.ch GmbH)](https://www.opengis.ch)
## Digitalização
### Recurso: Melhorias no rastreamento de GPS
O QGIS 3.4 estende o suporte integrado de rastreamento GPS, adicionando os parâmetros "intervalo de aquisição" e "limite de distância". Essas opções podem ser usadas para manter o cursor estacionário quando o receptor estiver em condições estáticas.

Este recurso foi financiado por [Andrea Rossi](https://github.com/rossia)

Este recurso foi desenvolvido por [Andrea Rossi](https://github.com/rossia)
### Recurso: Mais opções de ângulo no painel de vetorização avançada
Foram adicionadas opções para permitir o encaixe a 5/10/15/18/22,5 graus durante o modo de construção.

[![image11](images/entries/7c32c14544fb2f45646ea03f794e5124b4d4f9be.webp)](images/entries/7c32c14544fb2f45646ea03f794e5124b4d4f9be.webp)

Este recurso foi financiado por [lbartoletti](https://github.com/lbartoletti)

Este recurso foi desenvolvido por [lbartoletti](https://github.com/lbartoletti)
### Recurso: A ferramenta de vértice pode funcionar apenas na camada atual
A nova ferramenta de vértice está muito mais produtiva agora. Ela pode mover vértices de todas as camadas editáveis de uma vez, o que é ótimo para preservar a topologia entre camadas. No entanto, em muitos casos, muitos de nós não queremos modificar todas as camadas de uma vez. Adicionamos uma variação da ferramenta de mapa de vértice justamente para isso.

[![image12](images/entries/7c03fe883ce1558385fdc922797ab3a7342136d0.webp)](images/entries/7c03fe883ce1558385fdc922797ab3a7342136d0.webp)

Este recurso foi financiado por [Oslandia](https://oslandia.com)

Este recurso foi desenvolvido por [Paul Blottière (Oslandia)](https://oslandia.com/en/home-en/)
### Recurso: Adicionar ferramentas de mapa para inverter linhas
Um recurso há muito esperado! Chega de complementos ou algoritmos externos para inverter a direção de uma linha!

[![image13](images/entries/988902221b0384cd96f880633f9d822faaad6903.webp)](images/entries/988902221b0384cd96f880633f9d822faaad6903.webp)

Este recurso foi financiado pela [OSLANDIA](https://oslandia.com)

Este recurso foi desenvolvido por [Loïc Bartoletti](https://github.com/lbartoletti)
### Recurso: Precisão de geometria
As camadas vetoriais possuem uma opção de configuração de precisão. A precisão define quão precisa a localização dos nós deve ser salva. Cada nó de geometrias novas ou editadas é encaixado em uma grade dessa resolução. Durante a vetorização, a grade é exibida para orientar o usuário.

[![image14](images/entries/4dc31694598d9c507be8ed1110c0c4a494b997ec.gif)](images/entries/4dc31694598d9c507be8ed1110c0c4a494b997ec.gif)

Este recurso foi financiado pelo [Kanton Solothurn](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Recurso: Remover nós duplicados automaticamente
Ao adicionar ou editar geometrias em uma camada vetorial, o QGIS pode remover automaticamente nós duplicados das geometrias. Esta opção é configurável na aba de vetorização das camadas vetoriais.

Este recurso foi financiado pelo [Kanton Solothurn](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Recurso: Verificar a validade da geometria
Cada geometria nova ou editada pode ser verificada quanto à validade se esta opção estiver ativada. Isso permite comunicar de forma transparente ao usuário quando houver geometrias com erros produzidas pela sessão de edição atual.

[![image15](images/entries/f5eee0b5a59923d41b427c9acc432b4c4f86da01.webp)](images/entries/f5eee0b5a59923d41b427c9acc432b4c4f86da01.webp)

Este recurso foi financiado pelo [Kanton Solothurn](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Recurso: Verificações topológicas durante a edição
Verificações topológicas podem ser ativadas em uma camada. Em geometrias recém-adicionadas e editadas, verificações topológicas podem ser executadas. As verificações serão executadas quando a camada for salva ou após um clique no botão de verificação topológica no painel de validação de geometria.

As seguintes verificações estão disponíveis:
- Lacunas
- Sobrepor
- Vértices ausentes em polígonos vizinhos

Isso se baseia na funcionalidade do complemento verificador de geometria que foi implementado pela [Sourcepole](https://sourcepole.ch).

[![image16](images/entries/a706012a7afb489573f08133f5885fe5bc1a3660.gif)](images/entries/a706012a7afb489573f08133f5885fe5bc1a3660.gif)

Este recurso foi financiado pelo [Kanton Solothurn](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Gestão de dados
### Recurso: Tradução de projetos do QGIS
Assim como o QGIS e os complementos, os projetos são traduzidos com o processo de tradução do Qt. Isso significa que ele realiza a tradução de acordo com um arquivo de origem de tradução compilado do Qt (arquivo `.qm`). Quando o usuário abre um projeto, o QGIS verifica se há um arquivo `.qm` localizado na mesma pasta do arquivo `.qgs`, com o mesmo nome do arquivo `.qgs` e com o código do idioma como sufixo do idioma do usuário (o idioma configurado nas configurações do QGIS). Para criar a tradução, nas configurações do projeto, há uma opção para gerar o arquivo `.ts`, que pode ser editado por programas como Qt Linguist ou Transifex.

Mais informações nesta [postagem do blog](https://new.opengis.ch/2018/09/11/qgis-speaks-a-lot-of-languages/)

Este recurso foi financiado por [QGIS Usergroup Switzerland e QGEP Project](https://www.qgis.ch/en)

Este recurso foi desenvolvido por [David Signer (OPENGIS.ch)](https://www.opengis.ch/)
### Recurso: Alternar o modo de encaixe da tabela de atributos sob demanda
Um botão foi adicionado à barra de ferramentas da tabela de atributos para alternar entre o modo encaixado e o modo de janela sob demanda. Anteriormente, os usuários precisavam alterar uma opção no diálogo de configurações e abrir uma nova tabela para alternar entre o modo encaixado/não encaixado, mas isso é trabalhoso se você decidir *após* que a tabela já estiver aberta que gostaria de encaixá-la/desencaixá-la...!

[![image17](images/entries/2ed512377b90aed08dc73bb7b3ea17ae5c9f4708.gif)](images/entries/2ed512377b90aed08dc73bb7b3ea17ae5c9f4708.gif)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Novo filtro do localizador para pesquisar em todas as camadas
Um novo filtro do localizador foi adicionado, o qual permite aos usuários pesquisar em *todas* as camadas do projeto pela expressão de exibição da camada.

O filtro pode ser ativado usando o prefixo \'af\', ou tornando-o uma pesquisa padrão através de Opções do QGIS -\> Localizador -\> Feições Em Todas As Camadas. As expressões de exibição são definidas nas propriedades da camada vetorial sob a aba de exibição. Camadas individuais podem ser marcadas como não pesquisáveis no diálogo Propriedades do Projeto, sob a aba Fontes de dados.

[![image18](images/entries/0e99950042f20317f1974b5f2f999cbd9233b47c.webp)](images/entries/0e99950042f20317f1974b5f2f999cbd9233b47c.webp)

Este recurso foi financiado por [Opengis.ch](https://www.opengis.ch/)

Este recurso foi desenvolvido por [Denis Rouzaud](https://www.opengis.ch/)
### Recurso: Camadas não removíveis (obrigatórias) destacadas na árvore de camadas
Um novo ícone indicador de \"bloqueado\" é exibido para quaisquer camadas marcadas como \"obrigatórias\" no projeto atual. Este ícone fornece aos usuários um feedback instantâneo de que uma camada específica não pode ser removida do projeto.

As camadas obrigatórias são configuradas através do diálogo Propriedades do Projeto, aba Fontes de dados.

[![image19](images/entries/43cff3e927cdbacf08d61f979891030e48f9a451.webp)](images/entries/43cff3e927cdbacf08d61f979891030e48f9a451.webp)

Este recurso foi financiado por [Arpa Piemonte (Dipartimento Tematico Geologia e Dissesto) dentro do projeto ERIKUS](https://www.arpa.piemonte.it/)

Este recurso foi desenvolvido por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) e [Faunalia](https://www.faunalia.eu)
### Recurso: Anexar camada raster a um GeoPackage existente
Ao salvar uma camada raster em um banco de dados GeoPackage, agora é possível anexar a camada a um arquivo existente.

[![image20](images/entries/7417555bb52774a5b522ec6d3034d6fd22077732.webp)](images/entries/7417555bb52774a5b522ec6d3034d6fd22077732.webp)

Este recurso foi financiado por [Borys Jurgiel](https://github.com/borysiasty)

Este recurso foi desenvolvido por [Borys Jurgiel](https://github.com/borysiasty)
## Formulários e Widgets
### Recurso: Formulários detalhados (em cascata) em Widgets de Relação de Valores do QGIS
Novas funções e lógica nos "Widgets de Relação de Valores" do QGIS, permitindo a implementação de filtros dinâmicos e complexos dentro de formulários de atributos do QGIS. A funcionalidade pode ser usada para implementar formulários "detalhados" no QGIS, onde os valores disponíveis em um campo dependem dos valores de outros campos:

[![image21](images/entries/5990ff168d5b6b41176de4fa487964b97c32fafc.gif)](images/entries/5990ff168d5b6b41176de4fa487964b97c32fafc.gif)

Este recurso foi financiado por [Comunidade do QGIS através de financiamento coletivo](https://north-road.com/drill-down-cascading-forms/)

Este recurso foi desenvolvido por Alessandro Pasotti (with North Road)
## Compositor de mapas
### Recurso: Itens de mapa 3D
Este recurso permite aos usuários adicionar sua vista do mapa 3D ao layout de impressão.

[![image22](images/entries/413f4a9377731af02f3fe815bf3b7e70ac508d1c.webp)](images/entries/413f4a9377731af02f3fe815bf3b7e70ac508d1c.webp)

Este recurso foi financiado por [Comunidade do QGIS através de financiamento coletivo](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Este recurso foi desenvolvido por [Lutra Consulting](https://www.lutraconsulting.co.uk/)
## Processamento
### Recurso: Novo modo \"Editar in-loco\"
Graças a um grande número de [apoiadores generosos](https://north-road.com/edit-features-in-place-using-qgis-spatial-operations-campaign/), um modo \"editar in-loco\" financiado por crowdfunding foi adicionado ao Processamento no 3.4. Quando uma camada vetorial está ativa e editável, este modo permite que os usuários executem algoritmos adequados diretamente nas feições da camada, modificando seus atributos e geometrias in-loco. Todas as edições são adicionadas ao "buffer de edição" da camada, para que você possa facilmente desfazer e refazer as alterações antes de salvá-las de volta na fonte de dados.

Para aqueles usuários avançados que realizam edições frequentes de dados, esta funcionalidade também é exposta através da "Barra de localizador" do QGIS 3.0 (aquela barra "digite para localizar" que fica no canto inferior esquerdo). Digitar 'ef' ("editar feições") seguido pelo nome da operação correspondente permite realizar as edições diretamente pelo teclado. P.ex.
- Selecionar um conjunto de feições de linha
- Pressione Ctrl + K (ativa a barra de localizador)
- Digite "ef reverse"
- Pressione Enter -- as feições de linha selecionadas serão invertidas imediatamente!

[![image23](images/entries/bdfd9b4a3d367378786fd358e13c475e7fb05816.gif)](images/entries/bdfd9b4a3d367378786fd358e13c475e7fb05816.gif)

Este recurso foi financiado por [Campanha de financiamento coletivo](https://north-road.com/edit-features-in-place-using-qgis-spatial-operations-campaign/)

Este recurso foi desenvolvido por [North Road](https://north-road.com)
### Recurso: Armazenar modelos dentro do projeto
Alguns modelos do Processamento estão tão intrinsecamente vinculados à lógica dentro de um projeto específico que não têm sentido (ou estão totalmente quebrados) fora daquele projeto (p.ex., modelos que dependem da presença de camadas de mapa específicas, relações, etc.). Consequentemente, a partir do QGIS 3.4, os modelos do Processamento podem ser armazenados dentro de arquivos de projeto do QGIS. Quaisquer modelos armazenados em um projeto são disponibilizados assim que o projeto é aberto. Isso também evita poluir o provedor de modelos \"global\" com modelos que não fazem sentido, e facilita a distribuição de um único projeto com todos os modelos relevantes incluídos.

Os modelos são armazenados dentro de projetos clicando no novo botão \"Incorporar no projeto\" na barra de ferramentas do diálogo do Modelador. Os modelos podem ser removidos de um projeto a partir do menu de contexto do botão direito do mouse sobre o modelo na caixa de ferramentas.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Amostrar valores raster
Um novo algoritmo foi adicionado para amostrar valores de camadas raster em localizações de pontos.

[![image24](images/entries/835925fb7c793d7e56a8c21a49408cd2542c973c.webp)](images/entries/835925fb7c793d7e56a8c21a49408cd2542c973c.webp)

Este recurso foi financiado por [Faunalia](https://www.faunalia.eu)

Este recurso foi desenvolvido por [Matteo Ghetta (Faunalia)](https://www.faunalia.eu)
### Recurso: Novo algoritmo \'Pixels raster para polígonos\'
Este algoritmo converte uma camada raster em uma camada vetorial, com uma feição de polígono correspondente a cada pixel do raster e um único campo contendo o valor da banda do raster.

Este recurso foi financiado por [SMEC/SJ](http://smec.com)

Esta funcionalidade foi desenvolvida por [Nyall Dawson](https://north-road.com)
### Recurso: Algoritmo de agrupamento K-Means
O QGIS 3.4 adiciona um algoritmo nativo de \"agrupamento k-means\". Baseado em uma portabilidade da função ST_ClusterKMeans do PostGIS, este algoritmo adiciona um novo campo de ID de grupo a um conjunto de feições de entrada que identifica o grupo da feição com base em uma abordagem de agrupamento k-means. Se geometrias que não sejam de pontos forem usadas como entrada, o agrupamento será baseado no centróide das geometrias de entrada.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: algoritmo de agrupamento espacial dbscan
Este novo algoritmo nativo implementa uma abordagem de agrupamento de varredura baseada em densidade DBSCAN otimizada para agrupar feições de pontos 2D.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmos melhorados
Algumas melhorias diversas para os Algoritmos de Processamento existentes incluem:
- O algoritmo *Inverter direção da linha* agora funciona com entradas de geometria MultiLineString
- *Estender linhas*: foi adicionado suporte para distâncias de início e fim dinâmicas (definidas por dados)
- *Linhas de deslocamento*: foi adicionado suporte para distância de deslocamento dinâmica
- Os algoritmos *Unir por valor de campo* e *Unir por localização* agora podem opcionalmente exportar registros não correspondidos
- *Unir por valor de campo* também relata contagens de feições correspondidas/não correspondidas

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmos Filtrar vértices por M e Filtrar vértices por Z
Dois novos algoritmos foram adicionados para filtrar vértices de linha/polígono por seus valores M ou Z. Um valor M/Z mínimo e máximo pode ser inserido e, se os vértices caírem fora desses intervalos, eles serão descartados da geometria de saída. Os valores de filtro mínimo e máximo também podem ser definidos por dados, podendo variar por feição.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmo \"Matriz de feições transladadas\"
Este novo algoritmo cria cópias de feições em uma camada, criando múltiplas versões transladadas (deslocadas) da feição. Cada cópia é deslocada por uma quantidade predefinida no eixo x/y/z/m.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmo \"Matriz de linhas de deslocamento (paralelas)\"
Este novo algoritmo cria cópias de feições de linha em uma camada, criando múltiplas versões paralelas de cada feição. Cada cópia é deslocada por uma distância predefinida.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Escolha de unidades para distâncias não em graus/desconhecidas
Quando um algoritmo possui um parâmetro de distância em metros/pés/etc. (ou seja, distâncias não geográficas), uma caixa de combinação foi adicionada permitindo a escolha do tipo de unidade.

(O QGIS não expõe (e **nunca** deve expor) isso para distâncias em graus -- cabe aos usuários nesta situação escolher uma projeção local adequada e reprojetar seus dados para corresponder.)

Este recurso foi financiado por [North Road](https://north-road.com)

Esta funcionalidade foi desenvolvida por [Nyall Dawson](https://north-road.com)
### Recurso: Algoritmos \"Projetar feições para z/m\"
Estes dois novos algoritmos podem definir valores z ou m de vértices de geometria para valores amostrados de uma banda raster. Os valores podem opcionalmente ser dimensionados usando um valor de escala (definível por dados).

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmo \"Pixels raster para pontos\"
Um novo algoritmo \"pixels para pontos\" foi adicionado no QGIS 3.4, que cria uma feição de ponto no centro de cada pixel. Pixels sem dados (nodata) são ignorados.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmo de subcadeia de linha
Este novo algoritmo, muito solicitado, retorna a porção de uma linha (ou curva) que fica entre as distâncias inicial e final especificadas (medidas a partir do início da linha). Os valores Z e M são interpolados linearmente a partir dos valores existentes.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmo \"Interpolar ponto na linha\"
Este novo algoritmo cria uma geometria de ponto interpolada a uma distância definida ao longo de geometrias de linha (ou fronteira de polígono). Geometrias de entrada curvas são totalmente suportadas. Os valores Z ou M são interpolados linearmente com base nos valores existentes.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Fronteira côncava de k-vizinhança
Este recurso foi financiado por <https://qgis.org>

Este recurso foi desenvolvido por [Detlev Neumann, Rudi von Staden](https://qgis.org)
### Recurso: scripts Python que implementam algoritmos agora executam o algoritmo ao arrastar e soltar e no clique duplo do navegador
Quando apropriado, os scripts agora iniciarão um diálogo de algoritmo de processamento ao:
- Arrastar e soltar um script Python na janela principal
- Usar a ação de executar script com o botão direito do painel de navegação

[![image25](images/entries/06f359ac4e92e415c502bc5def413563b755d8e8.webp)](images/entries/06f359ac4e92e415c502bc5def413563b755d8e8.webp)

Este recurso foi financiado por [iMhere Asia](https://www.imhere-asia.com/)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.imhere-asia.com/)
### Recurso: Novo algoritmo de reorganização de bandas do GDAL
Um novo algoritmo do provedor GDAL 'Rearranjar banda' foi adicionado à caixa de ferramentas de processamento. O algoritmo permite gerar rasters contendo um subconjunto de bandas de um raster de entrada fornecido, e oferece a possibilidade de reordenar as bandas.

[![image26](images/entries/989a55b259fe6fd44640151cf4e2b0f0bb34573b.webp)](images/entries/989a55b259fe6fd44640151cf4e2b0f0bb34573b.webp)

Este recurso foi financiado por [iMHere Asia](https://www.imhere-asia.com/)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.imhere-asia.com/)
### Recurso: Valores \"pré-calculados\" para parâmetros de algoritmo de modelo
Uma nova opção está presente para todos os parâmetros de uso de uma \"expressão pré-calculada\". Esta expressão é avaliada uma vez antes que o algoritmo filho seja executado e usada durante a execução desse algoritmo.

Este recurso foi financiado por [QGIS](https://qgis.org)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmo \"Categorizar uma camada usando um arquivo XML de estilo\"
Este novo algoritmo define o renderizador de uma camada vetorial para um renderizador categorizado usando símbolos correspondentes de um banco de dados de estilo.

Uma expressão especificada (ou nome de campo) é usada para criar categorias para o renderizador, com o QGIS criando uma categoria para cada valor único dentro da camada. Cada categoria é combinada individualmente com os símbolos que existem dentro do banco de dados de estilo XML do QGIS especificado. Sempre que um nome de símbolo correspondente for encontrado, o símbolo da categoria será definido para este símbolo correspondido.

A correspondência diferencia maiúsculas de minúsculas por padrão, mas pode ser configurada para diferenciar se necessário. Opcionalmente, caracteres não alfanuméricos tanto no valor da categoria quanto no nome do símbolo podem ser ignorados durante a realização da correspondência. Isso permite maior tolerância ao corresponder categorias a símbolos.

Se desejado, tabelas também podem ser geradas contendo listas das categorias que não puderam ser correspondidas a símbolos, e símbolos que não foram correspondidos a categorias.

[![image27](images/entries/dbf5d7f496eadfefae1bc300f763e991206fb694.webp)](images/entries/dbf5d7f496eadfefae1bc300f763e991206fb694.webp)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Novo modo para o algoritmo Aderir geometrias
O novo modo \"Aderir aos nós de ancoragem (somente camada única)\" garante que quaisquer dois vértices da camada vetorial estejam pelo menos na distância fornecida pelo valor limite.

Este algoritmo é útil ao realizar operações de sobreposição vetorial, como interseção, união ou diferença, para evitar possíveis erros topológicos causados por erros numéricos se as coordenadas estiverem muito próximas umas das outras. Após executar o algoritmo, algumas geometrias anteriormente válidas podem se tornar inválidas e, portanto, pode ser útil executar o algoritmo Corrigir geometrias posteriormente.

Este recurso foi financiado por [InaSAFE DFAT](https://www.dfat.gov.au/)

Esta funcionalidade foi desenvolvida por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Provedores de dados
### Recurso: Complemento de método de autenticação OAuth2
- Suporta fluxos de código de autenticação, concessão implícita e de proprietário de recurso
- Permite conexões pré-configuradas, lidas a partir de locais padrão
- Oferece cache de token de acesso além das reinicializações do QGIS
- Salvar/carregar configurações

Este recurso foi financiado por [Monsanto Company](https://monsanto.com/)

Este recurso foi desenvolvido por [Larry Shaffer, Alessandro Pasotti](https://qgis.org)
### Recurso: Camada de malha: Suporte a novo formato de camada de malha
As camadas de malha representam dados em uma grade de tamanho variável com componentes extras (p.ex., tempo e vetor). Com a introdução do MDAL, os usuários podem carregar os seguintes formatos diretamente no QGIS e explorar todos os outros componentes:
- GRIB
- XMDF
- Netcdf

[![image29](images/entries/767a26455fb1a8ad8cab663a52832ef575954483.gif)](images/entries/767a26455fb1a8ad8cab663a52832ef575954483.gif)

Este recurso foi financiado por [Lutra Consulting](https://www.lutraconsulting.co.uk/blog/2018/10/18/mdal/)

Este recurso foi desenvolvido por [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Novo recurso: Camada de malha: adicionar função para identificar valor em camadas de malha
Com esta API, os desenvolvedores podem inspecionar elementos da malha e buscar valores espacial e temporalmente. Como exemplo, você pode criar um gráfico de série temporal a partir da sua camada de malha.

[![image30](images/entries/45c0ea5d14157275da7153ac31cc41987319e5eb.webp)](images/entries/45c0ea5d14157275da7153ac31cc41987319e5eb.webp)

Este recurso foi financiado por [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Este recurso foi desenvolvido por [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Recurso: Camada de malha: permitir escolher diferentes conjuntos de dados vetoriais e escalares
Uma camada de malha frequentemente contém várias grandezas. Por exemplo, um netcdf/grib pode conter várias grandezas meteorológicas. Cada grandeza também pode ter múltiplos componentes. Por exemplo, os dados de vento podem conter velocidade (escalar) e valores (grade). Com esta opção, você pode sobrepor escalares e grades de diferentes grandezas. Na imagem abaixo, você pode ver temperatura (grade) e vento (escalar).

[![image31](images/entries/74ce47f09e8644a2ce6a8daeae2e37e13615b956.gif)](images/entries/74ce47f09e8644a2ce6a8daeae2e37e13615b956.gif)

Este recurso foi financiado por [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Este recurso foi desenvolvido por [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Recurso: Camada de malha: permitir renderizar vetores/setas na grade definida pelo usuário
Os dados escalares são gerados geralmente no centro/canto de cada elemento da malha. Ao exibir os dados escalares, as setas podem parecer esparsas e frequentemente não é possível ver a tendência geral. Com esta opção, as setas podem ser exibidas em uma grade definida pelo usuário. Valores escalares extras serão interpolados em tempo real e colocados na grade definida pelo usuário.

[![image32](images/entries/9eaa1430fee8b738a79936d7df104270e0b7f2a8.webp)](images/entries/9eaa1430fee8b738a79936d7df104270e0b7f2a8.webp)

Este recurso foi financiado por [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Este recurso foi desenvolvido por [Lutra Consulting](https://www.lutraconsulting.co.uk/)
### Recurso: Suporte aos tipos JSON/JSONB
A leitura de tipos JSON do PostgreSQL é suportada. Os dados JSON podem ser exibidos nos widgets como \"Chave/Valor\" (mapas), como \"Lista\" (matrizes) ou como texto.

[![image33](images/entries/94f82c582268d7966bb1fa140893b63af207dca3.webp)](images/entries/94f82c582268d7966bb1fa140893b63af207dca3.webp)

Este recurso foi financiado pelo [Kanton Solothurn](https://www.so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Este recurso foi desenvolvido por [David Signer (OPENGIS.ch)](https://www.opengis.ch)
### Recurso: Suporte à autenticação por token ESRI
O suporte para autenticação baseada em token temporário da ESRI foi adicionado ao sistema de autenticação do QGIS. Isso permite a conexão com servidores de feições e mapas do ArcGIS por meio de um token temporário alocado.

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: SQL Server - Tratamento de geometria inválida
Versões recentes do QGIS mudaram para uma abordagem mais segura para leitura de camadas do SQL Server, que verifica automaticamente a validade da geometria e repara geometrias quando necessário. Essa solução temporária é necessária para evitar problemas com o design do tratamento de geometria do SQL Server, onde encontrar quaisquer linhas com geometrias inválidas pode abortar silenciosamente uma solicitação sem retornar todas as feições de uma camada. Infelizmente, a solução temporária tem um custo de desempenho significativo.

No QGIS 3.4, uma nova configuração foi adicionada para permitir que os usuários desativem manualmente o tratamento de geometria inválida do SQL Server do QGIS. Ativar a configuração \"Ignorar tratamento de geometria inválida\" nas propriedades de uma conexão do SQL Server faz com que o QGIS ignore todo o processamento custoso de validação de geometria, mas coloca firmemente a responsabilidade de garantir que todas as feições no banco de dados tenham geometrias válidas de volta no usuário/administrador do banco de dados. **Esta é uma configuração de \"use por sua conta e risco\". Habilitar incorretamente esta opção pode levar a feições ausentes e perda de dados.**

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## QGIS Server
### Recurso: O cache do Servidor pode ser gerenciado por complementos
Por padrão, o QGIS Server armazena em cache apenas o documento WMS GetCapabilities na memória. Com a implementação do WMTS, é necessário ter uma maneira de armazenar mosaicos em cache. Mas o gerenciador de cache não foi desenvolvido apenas para armazenar mosaicos em cache.

O complemento gerenciador de cache pode ser usado para armazenar em cache:
- Documentos WMS, WFS, WCS, WMTS GetCapabilities
- Documentos WFS DescribeFeatureType
- Documentos WCS DescribeCoverage
- Imagens WMTS GetTile
- Imagens WMS GetLegendGraphic

Aqui está uma classe Python de gerenciador de cache, que não verifica se o projeto QGIS foi alterado:

    class PyServerCache(QgsServerCacheFilter):
    
        """ Used to have cache control """
    
        def __init__(self, server_iface):
            super(QgsServerCacheFilter, self).__init__(server_iface)
    
            self._cache_dir = os.path.join(tempfile.gettempdir(), "qgs_server_cache")
            if not os.path.exists(self._cache_dir):
                os.mkdir(self._cache_dir)
    
            self._tile_cache_dir = os.path.join(self._cache_dir, 'tiles')
            if not os.path.exists(self._tile_cache_dir):
                os.mkdir(self._tile_cache_dir)
    
        def getCachedDocument(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
    
            if not os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml")):
                return QByteArray()
    
            doc = QDomDocument(m.hexdigest() + ".xml")
            with open(os.path.join(self._cache_dir, m.hexdigest() + ".xml"), "r") as f:
                statusOK, errorStr, errorLine, errorColumn = doc.setContent(f.read(), True)
                if not statusOK:
                    print("Could not read or find the contents document. Error at line %d, column %d:\n%s" % (errorLine, errorColumn, errorStr))
                    return QByteArray()
    
            return doc.toByteArray()
    
        def setCachedDocument(self, doc, project, request, key):
            if not doc:
                print("Could not cache None document")
                return False
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            with open(os.path.join(self._cache_dir, m.hexdigest() + ".xml"), "w") as f:
                f.write(doc.toString())
            return os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml"))
    
        def deleteCachedDocument(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            if os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml")):
                os.remove(os.path.join(self._cache_dir, m.hexdigest() + ".xml"))
            return not os.path.exists(os.path.join(self._cache_dir, m.hexdigest() + ".xml"))
    
        def deleteCachedDocuments(self, project):
            filelist = [f for f in os.listdir(self._cache_dir) if f.endswith(".xml")]
            for f in filelist:
                os.remove(os.path.join(self._cache_dir, f))
            filelist = [f for f in os.listdir(self._cache_dir) if f.endswith(".xml")]
            return len(filelist) == 0
    
        def getCachedImage(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
    
            if not os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png")):
                return QByteArray()
    
            img = QImage(m.hexdigest() + ".png")
            with open(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"), "rb") as f:
                statusOK = img.loadFromData(f.read())
                if not statusOK:
                    print("Could not read or find the contents document. Error at line %d, column %d:\n%s" % (errorLine, errorColumn, errorStr))
                    return QByteArray()
    
            ba = QByteArray()
            buff = QBuffer(ba)
            buff.open(QIODevice.WriteOnly)
            img.save(buff, 'PNG')
            return ba
    
        def setCachedImage(self, img, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            with open(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"), "wb") as f:
                f.write(img)
            return os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"))
    
        def deleteCachedImage(self, project, request, key):
            m = hashlib.md5()
            paramMap = request.parameters()
            urlParam = "&".join(["%s=%s" % (k, paramMap[k]) for k in paramMap.keys()])
            m.update(urlParam.encode('utf8'))
            if os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png")):
                os.remove(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"))
            return not os.path.exists(os.path.join(self._tile_cache_dir, m.hexdigest() + ".png"))
    
        def deleteCachedImages(self, project):
            filelist = [f for f in os.listdir(self._tile_cache_dir) if f.endswith(".png")]
            for f in filelist:
                os.remove(os.path.join(self._tile_cache_dir, f))
            filelist = [f for f in os.listdir(self._tile_cache_dir) if f.endswith(".png")]
            return len(filelist) == 0
    
E a maneira de adicioná-lo ao gerenciador de cache do QGIS Server.

`servercache = PyServerCache(server_iface) server_iface.registerServerCache(servercache, 100)`

Este recurso foi financiado por [Ifremer](https://wwz.ifremer.fr/)

Este recurso foi desenvolvido por [3Liz](https://3liz.com)
### Recurso: Suporte ao WMTS 1.0.0
O QGIS Server 3.4 suporta o padrão OGC WMTS 1.0.0.

Nas propriedades do projeto QGIS, o usuário pode definir:
- qual parte do projeto (todo o projeto, grupos de camadas ou camadas) deve ser publicada através do padrão WMTS
- a escala mínima dos mosaicos

O QGIS Server reutiliza o SRC definido no WMS para WMTS.

Para gerenciar o cache de mosaicos, um complemento do QGIS Server com uma classe QgsServerCacheFilter deve ser instalado e carregado pelo QGIS Server.

[![image34](images/entries/d0d72b47494e231b98bf3169fcbe34ca22d0624d.webp)](images/entries/d0d72b47494e231b98bf3169fcbe34ca22d0624d.webp)

Este recurso foi financiado por [Ifremer](https://wwz.ifremer.fr/)

Este recurso foi desenvolvido por [3Liz](https://3liz.com)
### Recurso: Adicionar a capacidade de definir a escala mínima para WMTS
Este recurso foi financiado por <https://github.com/rldhont>

Este recurso foi desenvolvido por <https://github.com/rldhont>
### Recurso: Suporte a logs do QGIS Server para stderr
Agora é possível configurar o QGIS Server para gravar seus logs em stderr. Isso é feito definindo a variável de ambiente QGIS_SERVER_LOG_FILE para o valor especial \"stderr\".

Este recurso foi financiado pela [OSLANDIA](https://oslandia.com)

Este recurso foi desenvolvido por [Eric Lemoine](https://github.com/elemoine)
## Complementos
### Recurso: Suporte a arquivos zip criptografados no Gerenciador de Complementos
O Gerenciador de Complementos agora é capaz de instalar complementos de arquivos zip locais, mesmo se criptografados.

[![image35](images/entries/1bfc11325b9afa06d3196603749e1786f7922ffd.webp)](images/entries/1bfc11325b9afa06d3196603749e1786f7922ffd.webp)

Este recurso foi financiado por [Borys Jurgiel](https://github.com/borysiasty)

Este recurso foi desenvolvido por [Borys Jurgiel](https://github.com/borysiasty)
### Recurso: Edição offline em GeoPackage
Com a funcionalidade de edição offline, é possível selecionar se a exportação deve criar um arquivo SpatiaLite ou GeoPackage para uso offline.

Este recurso foi financiado por [Oester Messtechnik](https://messtechnik.ch/)

Este recurso foi desenvolvido por [David Signer (OPENGIS.ch)](https://www.opengis.ch)
## Programabilidade
### Recurso: QgsSpatialIndexKDBush
Um índice espacial estático muito rápido para pontos 2D baseado em uma árvore KD plana, usando <https://github.com/mourner/kdbush.hpp>

Comparado ao QgsSpatialIndex, este índice: - suporta apenas feições de ponto único (sem multipontos) - é estático (feições não podem ser adicionadas ou removidas do índice após a construção) - é muito mais rápido! - suporta verdadeiras buscas \"baseadas em distância\", ou seja, retorna todos os pontos dentro de um raio a partir de um ponto de busca

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Método QgsRasterDataProvider::sample para amostragem eficiente de rasters em um dado ponto
Esta é uma alternativa ao método `QgsRasterDataProvider::identify`, que é menos eficiente, porém mais poderoso

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Nova chamada de API de geometria para retornar uma sub-curva
Uma nova API do PyQGIS foi adicionada para facilitar a recuperação de uma sub-curva a partir de uma geometria de Polilinha/Curva:

`QgsCurve::curveSubstring - Returns a new curve representing a substring of a curve, from a start distance and end distance.`

Se valores z ou m estiverem presentes, o z e o m de saída serão interpolados usando os valores z ou m dos vértices existentes. O método também lida com geometrias curvas sem perda ou segmentação.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Alterações na API do Módulo sip
Devido a alterações upstream na biblioteca PyQt/sip, a maneira recomendada de importar este módulo mudou no QGIS 3.4. Para portabilidade máxima, em vez de chamar diretamente: `import sip`, os complementos devem usar: `from qgis.PyQt import sip`. Usar esse estilo mais novo de importação garantirá que o código funcione corretamente em todas as plataformas e permaneça funcional em versões futuras do QGIS.
### Recurso: Provedores de dados vetoriais em Python
Desenvolvimento da API, um provedor de exemplo e testes permitindo a criação de provedores de dados vetoriais em Python puro.

[![image36](images/entries/dbae71a0ccad069280a263fabddf3452b8165ca3.webp)](images/entries/dbae71a0ccad069280a263fabddf3452b8165ca3.webp)

Este recurso foi financiado por Good will

Este recurso foi desenvolvido por Alessandro Pasotti
## Feições 3D
### Recurso: Navegação aprimorada
Isso atualizará o centro de visão da câmera à medida que a câmera se move. Antes, o centro de visão ficava sempre na elevação zero, o que significa que com o terreno mais distante da elevação zero, a inclinação e a rotação da câmera pareceriam estranhas devido ao ponto central estar muito distante.

Permitir mover a câmera para cima/para baixo usando as teclas Page Up/Page Down

Mover a câmera mantendo a posição com as teclas Ctrl + setas / mouse

[![image37](images/entries/a1b22a29fc363ffc90be8f98a991913148164ef2.gif)](images/entries/a1b22a29fc363ffc90be8f98a991913148164ef2.gif)

Este recurso foi financiado por [Comunidade do QGIS através de financiamento coletivo](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Esta funcionalidade foi desenvolvida por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Animação
Você pode criar uma animação baseada em um conjunto de quadros-chave (keyframes), que são posições da câmera em momentos específicos. O QGIS 3D então interpola as posições/rotações da câmera entre os quadros-chave.

Para criar os quadros-chave, primeiro defina a cena para o seu mapa girando, aplicando zoom ou movendo a câmera. Em seguida, atribua um tempo ao quadro. Existem vários métodos para interpolações entre quadros-chave.

[![image38](images/entries/006592e0cf0245a829d451988d178c5f07ce5560.gif)](images/entries/006592e0cf0245a829d451988d178c5f07ce5560.gif)

Este recurso foi financiado por [Comunidade do QGIS através de financiamento coletivo](https://www.lutraconsulting.co.uk/crowdfunding/more-qgis-3d/)

Este recurso foi desenvolvido por [Martian Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Renderização simples de polilinhas 3D
Este modo de renderização de linhas 3D usará a renderização de linhas do OpenGL em vez de tamponar linhas em polígonos e renderizá-las como malhas.

A vantagem é que as linhas 3D não perdem sua coordenada Z, o que atualmente acontece com a renderização 3D \"ordinária\" após o tamponamento.

A desvantagem é que as linhas não podem ser largas (suportado no Qt3D apenas a partir da versão 5.10, mas mesmo assim sua renderização não terá junções/extremidades bonitas) e apenas a cor ambiente é usada do material.

[![image39](images/entries/d28d6a8023fa5fbd306f6b31f0545ff71112009f.webp)](images/entries/d28d6a8023fa5fbd306f6b31f0545ff71112009f.webp)

Este recurso foi financiado por [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Esta funcionalidade foi desenvolvida por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Ferramenta de mapa de identificação para visões 3D
Uma nova Ferramenta de Identificação foi introduzida no mapa 3D. Usando esta ferramenta, você pode inspecionar feições da cena 3D.

[![image40](images/entries/88fc4584f5ec10e1112813c133bf40f481af9e88.gif)](images/entries/88fc4584f5ec10e1112813c133bf40f481af9e88.gif)

Este recurso foi financiado pelo [Department of Environment, Land and Infrastructure Engineering (DIATI)](https://www.faunalia.eu/en/)

Este recurso foi desenvolvido por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk) e [Faunalia](https://www.faunalia.eu)
### Recurso: API Python experimental
Algumas classes do QGIS 3D foram disponibilizadas para desenvolvedores Python. Agora é possível consultar ou alterar renderizadores 3D de camadas de mapas e ler/escrever propriedades de símbolos 3D contidos, tais como cores de materiais. Observe que, por enquanto, a API é considerada experimental, portanto, pode mudar em futuras versões 3.x.

Este recurso foi financiado por [Lutra Consulting](https://www.lutraconsulting.co.uk/)

Esta funcionalidade foi desenvolvida por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)

{{<content-end >}}
