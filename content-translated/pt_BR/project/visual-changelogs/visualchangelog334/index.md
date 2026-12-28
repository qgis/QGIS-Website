---
HasBanner: false
draft: false
releaseDate: '2023-10-29'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.34
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.34{#changelog334 }
![image0](images/entries/334splash.webp)

Data de lançamento: 2023-10-29

Apresentando o QGIS 3.34, um grande lançamento do Projeto QGIS que traz melhorias significativas para as capacidades do software de análise e visualização de dados geoespaciais de código aberto QGIS.

Este lançamento inclui uma variedade de melhorias para APIs, expressões e ferramentas existentes, modificações no layout de impressão e melhorias nas opções de renderização para contextos 2D e 3D.

Para um tour rápido por todas as novas funcionalidades introduzidas, você pode assistir ao vídeo de melhores momentos no YouTube em <https://www.youtube.com/watch?v=LHFVo0edaXE>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/LHFVo0edaXE" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

O QGIS é um esforço comunitário e gostaríamos de estender um agradecimento especial aos desenvolvedores, documentadores, testadores e às muitas pessoas que dedicam seu tempo e esforço (ou financiam pessoas para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou contribuir para tornar o QGIS ainda mais incrível, visite [QGIS.ORG](https://qgis.org) e dê uma mãozinha!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras grandes ou pequenas para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, visite nossa [página de membros mantenedores](https://qgis.org/en/site/about/sustaining_members.html) para mais detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa de patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" level="flagship" >}}

[Clique aqui para ver todos os nossos membros mantenedores]({{< ref "/funding/membership/members.md" >}})

O QGIS é um software livre e você não tem obrigação de pagar nada para usá-lo - na verdade, queremos incentivar as pessoas em todo o mundo a usá-lo, independentemente de seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.
## Mosaicos 3D do Cesium
Graças a uma subvenção de ecossistema do projeto [Cesium](https://www.cesium.com/), o QGIS agora possui suporte para carregamento de conteúdo 3D no formato Mosaicos 3D do Cesium! Os mosaicos podem ser carregados de fontes de dados locais ou remotas (incluindo a plataforma Cesium ion e os mosaicos fotorrealistas do Google Earth) e ficam visíveis em visualizações de mapa 2D e 3D. Em visualizações 2D, os usuários podem controlar a aparência do conteúdo do mosaico aplicando estilos em suas texturas originais ou em uma visualização de estrutura de arame das geometrias dos mosaicos, além de terem controle sobre o nível de detalhe desejado em visualizações 3D e 2D.

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/lvl8zVZ8glY" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Este recurso foi desenvolvido por [Martin Dobias](https://github.com/wonder-sk) e [Nyall Dawson](https://github.com/nyalldawson)
## Ferramentas de mapa
### Recurso: Aplicação opcional do \"ponto\" como separador decimal para a ferramenta de medição
Uma nova opção de caixa de seleção `Sempre usar ponto decimal` foi adicionada à ferramenta de medição. Esta opção garantirá que as medições e coordenadas sejam copiadas para a área de transferência usando um separador de ponto decimal (ponto), mesmo que a localidade atual use uma vírgula.

Isso permite a capacidade de copiar dados separados por vírgula (csv) mesmo em instâncias onde a localidade do usuário usa uma vírgula como separador decimal.

![image1](images/entries/ec6084247b2b698045a783e2b007b0e0dde90ddd.webp)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Mostrar um destaque em pixels raster identificados ao usar a ferramenta de identificação
O QGIS agora exibe a geometria do resultado da feição identificada para pixels raster na tela do mapa. Isso corresponde ao comportamento existente da ferramenta de identificação em tipos de feição vetoriais, de mosaico vetorial e de nuvem de pontos.

Isso é útil ao identificar um raster que possui seções de pixels com cores semelhantes e é difícil determinar visualmente a extensão exata de um pixel.

![image2](images/entries/dc219caa150c9bbcb15aece90744f63e54ec25a1.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Mostrar a linha/coluna raster do ponto clicado nos resultados da identificação
Ao usar a ferramenta de identificação em camadas raster, os resultados derivados agora incluirão o número da linha e da coluna do pixel identificado.

![image3](images/entries/0889d275dfefea4c7c7d13ebc5dc6fd237573076.webp)

Este recurso foi desenvolvido por [Hannes & Nyall Dawson](https://github.com/kannes)
## Simbologia
### Recurso: Configurações para substituir a cor de seleção e o símbolo de seleção para camadas vetoriais
Novas configurações de renderização de camada permitem aos usuários controlar a cor e o símbolo que serão usados no lugar dos padrões do sistema ou do projeto ao destacar feições selecionadas.

Esta configuração é definida para cada camada e é útil para melhorar a visibilidade de feições selecionadas através da aplicação de uma simbologia explicitamente definida.

Isso é útil em vários cenários, incluindo instâncias onde:
- A camada usa uma cor ou estilo de símbolo que corresponde à simbologia de seleção, fazendo com que a seleção da feição não fique visível
- Uma camada de linha usa um símbolo fino, e colorir as linhas selecionadas não as torna visíveis o suficiente
- Camadas com simbologia complexa (como preenchimentos raster/gradiente, linhas ou estilhaçamento com um gradiente de cores) não teriam uma cor de seleção padrão aplicada. Nestes cenários, o usuário pode agora especificar um símbolo mais simples para usar em feições selecionadas dentro da camada.

![image4](images/entries/c648e5905c6c69e7a1e7c1dc91e3a15de1c8d523.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Rótulo
### Recurso: Alternar etiquetas para camadas de mosaico vetorial
Os usuários agora podem alternar etiquetas para camadas de mosaico vetorial usando o painel de estilo da camada de mosaico vetorial e o menu de contexto da camada na Tabela de Conteúdos do painel de camadas, replicando efetivamente os recursos de alternância de etiquetas para camadas vetoriais.

Esta funcionalidade é habilitada pela adição de novas funções à API `QgsVectorTileLayer`, replicando a funcionalidade existente em `QgsVectorLayer`.

![image5](images/entries/9e04c9c98886edf1d34eeb9750dc8f5c94946b51.gif)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Renderização
### Recurso: Decorações de mapa \"fixas\"
Decorações de mapa dinâmicas agora são renderizadas em uma sobreposição transparente, evitando a re-renderização de objetos de decoração (como título ou barra de escala) durante a navegação. O `QgsMapDecoration` agora também inclui `hasFixedMapPosition` para fixar uma decoração a uma localização geográfica.

![image6](images/entries/00e6bc11fa3025317740f955962ef50cc1b95336.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Adicionar criador de perfil de renderização de mapa
As ferramentas de perfil de depuração / desenvolvimento foram estendidas com um novo perfil de \"renderização de mapa\" (acompanhando os perfis existentes de Inicialização e Carregamento de Projeto).

Por meio dessa ferramenta, os usuários podem identificar pontos problemáticos na renderização de seus mapas e rastrear exatamente quais camadas estão causando demoras na atualização do mapa.

![image7](images/entries/50fd809522d42944942ca7a059807f59fdcec5d2.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar a escolha de dois modos diferentes para \"Atualizar Camada no Intervalo\"
Ao usar \"Atualizar Camada no Intervalo\" em camadas vetoriais, as versões anteriores do QGIS simplesmente redesenhavam a camada (para animações, etc.), sem atualizar os dados a partir da fonte de dados.

Um novo elemento é fornecido permitindo que os usuários selecionem as opções de atualização de camada de acordo com o caso de uso preferido:
- \"Recarregar Dados\": A camada será completamente atualizada. Quaisquer dados em cache serão descartados e recuperados novamente do provedor. Este modo pode resultar em atualizações de mapa mais lentas.
- \"Redesenhar Apenas a Camada\": Este modo é útil para animações ou quando a simbologia da camada deve ser atualizada em intervalos regulares. As atualizações da tela são adiadas para evitar atualizações múltiplas se mais de uma camada tiver um intervalo de atualização automática definido.

![image8](images/entries/e0b0d4561cf7963d9a16bef9f77ea8214fe15f7b.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Feições 3D
### Recurso: Permitir configuração de limite de memória da GPU
Os usuários agora podem definir a configuração de limite de memória da GPU em cada camada (anteriormente fixado em 500 MB por entidade/camada)

Um aviso também é exibido quando um limite é atingido, o que deve auxiliar na solução de problemas em cenas grandes.

Essa funcionalidade é útil para usuários que utilizam cenas 3D grandes que esgotam os recursos de memória da GPU disponíveis.

![image9](images/entries/161c61a6ec3ca078e4483279c54f25319bed2c20.webp)

Este recurso foi desenvolvido por [Martin Dobias](https://github.com/wonder-sk)
### Recurso: Adicionar suporte para boundingbox3d
Métodos adicionais de API para classes de geometria relevantes estão agora disponíveis para `boundingBox3D` e `calculateBoundingBox3D`, bem como extensões para métodos `boundingBoxIntersects` que agora darão suporte à verificação de interseções entre caixas delimitadoras 3D.

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)
## Layouts de Impressão
### Recurso: Selecionar múltiplos itens de layout
Uma nova funcionalidade é fornecida para lidar com a seleção de vários itens simultaneamente a partir da lista de itens dentro dos layouts de impressão.

Isso também melhora a experiência do usuário da funcionalidade existente de seleção múltipla, disponível com seleções visuais, mantendo a seleção de itens sincronizada com a lista de itens.

![image10](images/entries/85d915ba102341669b4ccccab308a987b0927d68.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Número da página do layout refletido nas propriedades da página
Quando um layout possui mais de uma página, o número da página atual será exibido na seção do cabeçalho das propriedades do item usando o formato `page_number`/`pagecount`.

![image11](images/entries/367986f087f878b47fe1296fcd8143ef677b3430.webp)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Abrir automaticamente layouts exportados
Uma nova opção de caixa de seleção \"Abrir arquivo após exportar\" foi adicionada às opções de exportação para os tipos de saída PDF, SVG e Imagem. Quando selecionada, esta opção tentará abrir automaticamente o arquivo de saída assim que a exportação for concluída.

A aplicação usada para abrir o arquivo usará a aplicação padrão configurada no sistema com base no tipo (usando `QDesktopServices::openUrl`). Este recurso aproveitará a API de configurações do usuário para lembrar a seleção para o perfil de usuário ativo.

![image12](images/entries/502d122401e26d6dca10146dbdb9ccd1b01e8bd3.webp)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Expressões
### Feição: Adicionar função de expressão de atitude
Uma nova função `bearing` foi adicionada, a qual calcula o ângulo de atitude (em radianos) entre dois pontos.

A atitude é determinada no SRC fornecido e medida no sentido horário no elipsoide fornecido.

![image13](images/entries/a1d3176b8434f43bb248926df46c406f4b5f2625.webp)

Este recurso foi desenvolvido por [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Recurso: Adicionar \"layer_crs_ellipsoid\"
As expressões do QGIS agora incluem uma variável de camada `layer_crs_ellipsoid`, bem como a propriedade `crs_ellipsoid` disponível a partir da função `layer_property`. O valor retornado será o acrônimo do elipsoide do SRC da camada.

![image14](images/entries/25fa0e9a64d6d1ea6b22e0e9b29ced356bbc96c8.webp)

Este recurso foi desenvolvido por [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Digitalização
### Recurso: Melhorar o reconhecimento de tipo da opção \"evitar sobreposição\"
Ao digitalizar feições com a opção \"evitar sobreposição\", o QGIS melhorou o comportamento de coerção automática do tipo de feição e inclui mensagens mais significativas para notificar os usuários sobre os comportamentos automatizados.

Um exemplo de caso de uso seria a digitalização de um polígono multipartes em uma camada de destino de polígono de parte simples, que não pode ser salva. O QGIS agora manterá automaticamente apenas a maior porção da geometria e solicitará aos usuários que opcionalmente restaurem as feições adicionais como polígonos de parte simples.

Isso evita a digitalização de polígonos \"fino-fios\" (sliver) e frustrações com tipos de feição inadequados.

![image15](images/entries/e86392da95484a83eb7edbfd554526865d4195ff.gif)

Este recurso foi desenvolvido por [Matthias Kuhn](https://github.com/m-kuhn)
## Gestão de dados
### Recurso: Melhorar o tratamento de salvamento de feições vetoriais para arquivos pré-existentes
Ao usar o algoritmo de salvamento de feições vetoriais em arquivo, o QGIS informará aos usuários sobre o comportamento padrão para o tratamento de arquivos pré-existentes (sobrescrita de arquivo) e fornecerá a capacidade de selecionar entre uma variedade de comportamentos alternativos (como sobrescrever a camada ou anexar novas feições à camada existente)

Isso melhora bastante a capacidade dos usuários de gerenciar dados usando formatos de armazenamento de dados baseados em arquivos planos, como geopackage, minimizando o risco de perda de dados ou efeitos colaterais indesejados.

![image16](images/entries/2eaef470fbd823689e50cfd9fde3a747b888bc83.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Manter relações para feições copiadas
A nova funcionalidade garante que as feições copiadas dentro da mesma camada continuarão a respeitar a força da(s) relação(ões) do projeto.

Ao copiar feições dentro da mesma camada vetorial usando o mapa, a tabela de atributos ou a ferramenta de copiar/mover feição(ões), o QGIS agora rastreará qualquer relação dentro do projeto aberto e duplicará as feições com as relações intactas.

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Ferramenta de anáilise
### Recurso: Suporte à descrição da banda raster
O QGIS agora mostrará as descrições das bandas na aba de simbologia para camadas raster, além do número da banda.

![image17](images/entries/5a45eb1db489ef62f677a745efcca6c07935c4e8.webp)

Este recurso foi financiado por Summer is getting warmer and warmer.

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Processamento
### Recurso: Configuração de antialiasing para o complemento de processamento de mosaicos raster
Um novo parâmetro \"Habilitar antialiasing\" foi adicionado à ferramenta de processamento \"Gerar Mosaicos XYZ\".

Esta opção será habilitada por padrão (replicando o comportamento atual), mas permitirá que os usuários desabilitem o antialiasing do conteúdo do mapa.

![image18](images/entries/9c9b07222673e23caf2dcc73ff1db8a8f9257106.webp)

Este recurso foi desenvolvido por [ASAI Hitoshi](https://github.com/hito-asa)
### Recurso: Criar campos row_index e col_index da grade
Os campos para `row_index` e `col_index` foram adicionados à saída do algoritmo de processamento \"Criar Grade\". Os campos são adicionados a todas as saídas dos tipos ponto, retângulo e hexágono.

Os valores dos campos são inteiros para os quais a contagem começa em 0 e incrementa da esquerda para a direita (índice de coluna) e de cima para baixo (índice de linha).

![image19](images/entries/54157595e9bf9c58b4b906ea28b3c335a737696b.webp)

Este recurso foi desenvolvido por [Celia Buira](https://github.com/CeliaBuira)
### Recurso: Novo algoritmo \'Calcular expressão\' para uso em modelos
O novo algoritmo \"Calcular expressão\" calculará os resultados de uma expressão do QGIS e tornará o resultado disponível para uso em outras partes do modelo.

Isso evita a necessidade de usar a mesma expressão várias vezes em um modelo, caso o mesmo resultado precise ser usado mais de uma vez, e oferece casos de uso adicionais (como gerar um valor de carimbo de data/hora estático para uso em todo o modelo).

![image20](images/entries/90b9d8da0ec1f13c638525cedd360a5c65d89c1a.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar algoritmo para converter conteúdo de um arquivo GLTF/GLB em feições padrão de camada vetorial
O QGIS agora permite a conversão de conteúdo de mosaico 3D nos formatos GLTF e GLB em formatos de feição vetorial editáveis.

![image21](images/entries/6c95d6382b9e6abe72607df57dfefb8a4d9e8442.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Portar a ferramenta SAGA \"Filtro DTM (baseado em declividade)\" para um algoritmo nativo do QGIS
A [ferramenta de filtro DTM] do SAGA (https://saga-gis.sourceforge.io/saga_tool_doc/8.1.0/grid_filter_7.html) foi portada para um algoritmo nativo do QGIS.

![image22](images/entries/740fdd036b19e5e0d2c13493d66e785fca89b46a.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Opções de aplicativo e projeto
### Recurso: Limpar lista de projetos abertos recentemente
Uma ação \"Limpar abertos recentemente\" agora é listada na parte inferior do menu `Projeto → Abrir recente`, o que removerá todos os projetos não fixados do menu.

Um menu de contexto adicional também está disponível para habilitar a capacidade de remover projetos individuais da lista de projetos recentes, bem como \"fixar\" e \"desfixar\" itens.

O estado será sincronizado entre o menu de projetos recentes e a página de boas-vindas do QGIS.

![image23](images/entries/4ff4dd8614e4857810fc1b636d8700b143ec98b6.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Código de Autorização OAUTH2 PKCE
Uma implementação de Proof Key for Code Exchange (PKCE, [RFC 7636](http://tools.ietf.org/html/rfc7636)) foi adicionada para fluxos de [Código de Autorização](https://oauth.net/2/grant-types/authorization-code/) OAUTH2, melhorando a resiliência contra ataques de CSRF e injeção de código.

Este recurso foi financiado por Comune di Roma

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Definir padrões de processamento a partir do arquivo de configuração do QGIS
O QGIS agora suporta a capacidade de configurar os valores padrão para ferramentas de GUI dentro da estrutura de Processamento do QGIS usando parâmetros especificados no arquivo de configurações QGIS.ini.

Isso permite a configuração de valores padrão específicos do usuário ou para toda a organização para determinados algoritmos. Por exemplo, para definir o valor padrão do parâmetro GRID_SIZE (precisão) no algoritmo de interseção, a seguinte configuração pode ser adicionada ao `QGIS/QGIS3.ini` na raiz do diretório de perfil de usuário ativo:

    [Processing]
    DefaultGuiParam\native%3Aintersection\GRID_SIZE=0.01
    
Quando um usuário com esta configuração abrir a caixa de ferramentas relevante para executar um algoritmo, o valor padrão será especificado para ele automaticamente.

Este recurso foi desenvolvido por [mhugent](https://github.com/mhugent)
## Gráficos de Perfil
### Recurso: Adicionar configuração para controlar a cor de fundo para gráficos de perfil de elevação
Esta opção (disponível na nova aba Configurações → Opções → Elevação) permite que os usuários definam uma cor específica para usar como cor de fundo para perfis de elevação.

Isso pode tornar o gráfico mais legível para determinados conjuntos de dados, p.ex., nuvens de pontos com coloração RGB, onde a cor de fundo padrão é muito semelhante às cores dos pontos para ser facilmente discernível.

Esta é uma configuração opcional e, por padrão, os perfis de elevação continuarão a ser exibidos usando a cor de fundo padrão do sistema.

![image24](images/entries/e3bae5cc601894eca9775d5603cc3af6bd03c747.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Provedores de dados
### Recurso: Descobrir relações para o provedor Oracle
O QGIS agora suporta a descoberta automatizada de relações para o provedor de dados Oracle.

![image25](images/entries/951d7ccce5b34532595a21373d721f581938c65b.webp)

Este recurso foi financiado por Métropole de Lille

Este recurso foi desenvolvido por [Jacky Volpes](https://github.com/Djedouas)
## Complementos
### Recurso: Remover o shell interativo do complemento C++ do GRASS
Por motivos de manutenção, o shell interativo para o complemento C++ do GRASS, bem como o QTermWidget embutido, foram removidos de versões futuras.

Espera-se que o complemento de Processamento do GRASS receba suporte prioritário de desenvolvimento e manutenção daqui para frente, e fornecer um shell interativo do GRASS não é uma funcionalidade crítica para o próprio QGIS, mas sim algo que os usuários podem gerenciar externamente.

Mais detalhes sobre as especificidades desta limpeza de recursos podem ser encontrados na [Pull Request](https://github.com/qgis/QGIS/pull/53597) do recurso.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Programabilidade
### Recurso: Função para exportar conteúdo do modelo do criador de perfil de tempo de execução como texto
Uma nova função foi adicionada para permitir a exportação do conteúdo do modelo do criador de perfil de tempo de execução atual (`QgsRuntimeProfiler`) como uma string de texto multilinha.

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Correções Importantes
### Recurso: Correções de bugs por Alessandro Pasotti (itOpen / qcooperative)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| O QGIS não consegue se conectar ao MySQL se a senha do usuário contiver vírgulas. | [#54493](https://github.com/qgis/QGIS/issues/54493) | [PR #54573](https://github.com/qgis/QGIS/pull/54573) | Não |
| O servidor WFS do QGIS procurará o arquivo .qgz no lugar errado se \"map\" estiver no caminho | [#54533](https://github.com/qgis/QGIS/issues/54533) | [PR #54639](https://github.com/qgis/QGIS/pull/54639) | [PR #54855](https://github.com/qgis/QGIS/pull/54855) |
| Transparência/opacidade da camada raster não armazenada no estilo salvo | [#54496](https://github.com/qgis/QGIS/issues/54496) | [PR #54644](https://github.com/qgis/QGIS/pull/54644) | [PR #54854](https://github.com/qgis/QGIS/pull/54854) |
| WMS GetPrint com ATLAS_PK tem visibilidade de camadas incorreta nas versões \>= 3.22 | [#54475](https://github.com/qgis/QGIS/issues/54475) | [PR #54651](https://github.com/qgis/QGIS/pull/54651) | [PR #54663](https://github.com/qgis/QGIS/pull/54663) |
| Erro ao salvar edição na geometria PostGIS quando a tabela também contém geografia | [#54572](https://github.com/qgis/QGIS/issues/54572) | [PR #54664](https://github.com/qgis/QGIS/pull/54664) | [PR #54714](https://github.com/qgis/QGIS/pull/54714) |
| Não é possível subtrair ou adicionar ângulos desde que o símbolo de graus foi adicionado | [#54501](https://github.com/qgis/QGIS/issues/54501) | [PR #54687](https://github.com/qgis/QGIS/pull/54687) | N/A |
| WCS Manter camadas indisponíveis | [#54702](https://github.com/qgis/QGIS/issues/54702) | [PR #54707](https://github.com/qgis/QGIS/pull/54707) | N/A |
| legenda de táxon do mapa com atlas | [#54654](https://github.com/qgis/QGIS/issues/54654) | [PR #54692](https://github.com/qgis/QGIS/pull/54692) | N/A |
| A caixa de rotação para espaço de coluna em legendas não permite definir valores acima de 99,99 unidades | [#54682](https://github.com/qgis/QGIS/issues/54682) | [PR #54709](https://github.com/qgis/QGIS/pull/54709) | N/A |
| Banco de dados SpatiaLite com erro de geometria | [#54662](https://github.com/qgis/QGIS/issues/54662) | [PR #54734](https://github.com/qgis/QGIS/pull/54734) | N/A |
| A divisão de MultiLineStrings produz resultados estranhos | [#54155](https://github.com/qgis/QGIS/issues/54155) | [PR #54744](https://github.com/qgis/QGIS/pull/54744) | [PR #54851](https://github.com/qgis/QGIS/pull/54851) |
| Abrir projeto, depois propriedades da camada, fechar, fechar projeto: o qgis acha que algo mudou | [#54741](https://github.com/qgis/QGIS/issues/54741) | [PR #54757](https://github.com/qgis/QGIS/pull/54757) | N/A |
| O campo de largura de tabelas de atributos em layouts de impressão usa apenas a localidade ao ser editado | [#54204](https://github.com/qgis/QGIS/issues/54204) | [PR #54769](https://github.com/qgis/QGIS/pull/54769) | [PR #54781](https://github.com/qgis/QGIS/pull/54781) |
| Gerenciador de Fontes de Dados - Navegador: Os botões Fechar e Ajuda estão faltando | [#54171](https://github.com/qgis/QGIS/issues/54171) | [PR #54770](https://github.com/qgis/QGIS/pull/54770) | N/A |
| Porta 0 na URI de callback do OAuth2 | [#54562](https://github.com/qgis/QGIS/issues/54562) | Não é possível reproduzir | N/A |
| O QGIS trava ao editar várias feições simultaneamente que possuem um campo Relação de Valores | [#54164](https://github.com/qgis/QGIS/issues/54164) | [PR #54889](https://github.com/qgis/QGIS/pull/54889) | A Fazer |
| Travamento ao brincar com legendas duplicadas no layout | [#52268](https://github.com/qgis/QGIS/issues/52268) | [PR #54947](https://github.com/qgis/QGIS/pull/54947) |  |
| O QGIS falha ao requisitar mais de uma Camada WMS | [#55042](https://github.com/qgis/QGIS/issues/55042) | [PR #55064](https://github.com/qgis/QGIS/pull/55064) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Recurso: Correções de bugs por Even Rouault (Spatialys)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| qgsgeos.cpp: corrigir um aviso de -Wunused-variable | não relatado | [PR #54612](https://github.com/qgis/QGIS/pull/54612) | N/A |
| qgsvirtualpointcloudprovider.cpp: adicionar uma inicialização de variável ausente | não relatado | [PR #54613](https://github.com/qgis/QGIS/pull/54613) | N/A |
| OAPIF não respeita a extensão de visualização | [Lista de discussão de usuários do QGIS](https://lists.osgeo.org/pipermail/qgis-user/2023-September/053400.html) | [PR #54617](https://github.com/qgis/QGIS/pull/54617) | [PR #54792](https://github.com/qgis/QGIS/pull/54792) |
| O QGIS requer unidades \"m\" para as variáveis de coordenadas de projeção em um arquivo netCDF/CF? | [Lista de discussão de usuários do QGIS](https://lists.osgeo.org/pipermail/qgis-user/2023-September/053413.html) | [GDAL PR 8407](https://github.com/OSGeo/gdal/pull/8407) | N/A |
| Erro sintático com o uso de == em vez de = para comparação na cláusula WHERE | [#54608](https://github.com/qgis/QGIS/issues/54608) | Já corrigido | Incapaz de gravar quaisquer camadas adicionais em um FGDB existente |
| Adicionar informações mínimas de SRC às exportações sqlite | [#54560](https://github.com/qgis/QGIS/issues/54560) | [PR #54630](https://github.com/qgis/QGIS/pull/54630) | [PR #54715](https://github.com/qgis/QGIS/pull/54715) |
| Atributos complexos em itens OGC API Feature possuem conteúdo vazio | [#54275](https://github.com/qgis/QGIS/issues/54275) | [PR #54631](https://github.com/qgis/QGIS/pull/54631) | [PR #54679](https://github.com/qgis/QGIS/pull/54679) |
| Provedor GPX: elemento ausente ao importar arquivo gpx | [#54119](https://github.com/qgis/QGIS/issues/54119) | [PR #54632](https://github.com/qgis/QGIS/pull/54632) | N/A |
| O salvamento de edições em camadas vetoriais maiores está lento | [#53043](https://github.com/qgis/QGIS/issues/53043) | [PR #54633](https://github.com/qgis/QGIS/pull/54633) | N/A |
| QgsVectorLayerSaveAsDialog: desmarcar \'Adicionar arquivo salvo ao mapa\' ao selecionar o driver PGDump (refs #54548) | [PR #54647](https://github.com/qgis/QGIS/pull/54647) | [PR #54647](https://github.com/qgis/QGIS/pull/54647) | Não vale a pena |
| Filtro espacial de polígonos multipartes dentro de um conjunto de dados shapefile quebrado | [Problema GDAL 8481](https://github.com/OSGeo/gdal/issues/8481) | Não é um bug |  |
| O QGIS não consegue encontrar/identificar uma feição de polígono ao clicar em uma parte de polígono (multi) recém-criada | [#54537](https://github.com/qgis/QGIS/issues/54537) | [PR #54761](https://github.com/qgis/QGIS/pull/54761) | [PR #54782](https://github.com/qgis/QGIS/pull/54782) |
| O QGIS não consegue encontrar/identificar uma feição de polígono ao clicar em uma parte de polígono (multi) recém-criada | [#54537](https://github.com/qgis/QGIS/issues/54537) | [GDAL PR 8483](https://github.com/OSGeo/gdal/pull/8483) | [GDAL PR 8503](https://github.com/OSGeo/gdal/pull/8503) |
| A exportação para planilha cria um arquivo xlsx com erros ao exportar tabelas/camadas vazias | [#42945](https://github.com/qgis/QGIS/issues/42945) | [GDAL PR 8484](https://github.com/OSGeo/gdal/pull/8484) | [GDAL PR 8515](https://github.com/OSGeo/gdal/pull/8515) |
| exportação de caixa delimitadora (bbox) incorreta quando a feição cruza o anti-meridiano principal (180 graus) | [#42827](https://github.com/qgis/QGIS/issues/42827) | [GDAL PR 8485](https://github.com/OSGeo/gdal/pull/8485) | Não vale a pena |
| QgsVectorDataProvider.changeAttributeValues() retorna True mesmo quando falha | [#54816](https://github.com/qgis/QGIS/issues/54816) | [PR #54905](https://github.com/qgis/QGIS/pull/54905) | [PR #54909](https://github.com/qgis/QGIS/pull/54909) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Recurso: Correção de bugs por Paul Blottiere (Hytech-imaging)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| Corrigir falha de segmentação (segfault) na transformação de coordenadas | não relatado | [PR #54609](https://github.com/qgis/QGIS/pull/54609) | N/A |
| Renderização incorreta para HIGHLIGHT_LABEL_ROTATION acima de 89° | [#54598](https://github.com/qgis/QGIS/issues/54598) | [PR #54667](https://github.com/qgis/QGIS/pull/54667) | N/A |
| String de conexão com o banco de dados visível na barra de mensagens/logs do QGIS | [#54437](https://github.com/qgis/QGIS/issues/54437) | [PR #54650](https://github.com/qgis/QGIS/pull/54650) | N/A |
| O "ROLE da sessão" da conexão PostGIS não é mantido | [#54638](https://github.com/qgis/QGIS/issues/54638) | [PR #54681](https://github.com/qgis/QGIS/pull/54681) | N/A |
| Arquivos de exemplo são instalados pela compilação do servidor e, além disso, estão em um local incorreto | [#54423](https://github.com/qgis/QGIS/issues/54423) | [PR #54708](https://github.com/qgis/QGIS/pull/54708) | N/A |
| A ferramenta Ponto para Caminho faz o QGIS fechar inesperadamente | [#54686](https://github.com/qgis/QGIS/issues/54686) | [PR #54710](https://github.com/qgis/QGIS/pull/54710) | [PR #54784](https://github.com/qgis/QGIS/pull/54784) |
| O projeto qgs/qgz não salva a simbologia da malha (mesh) corretamente | [#54384](https://github.com/qgis/QGIS/issues/54384) | [PR #54711](https://github.com/qgis/QGIS/pull/54711) | N/A |
| Loop infinito se o perfil for desenhado fora da extensão da camada | [#54349](https://github.com/qgis/QGIS/issues/54349) | [PR #54745](https://github.com/qgis/QGIS/pull/54745) | N/A |
| Servidor: Não é possível habilitar o endpoint de atualização da API WFS3 (PUT/PATCH) em camadas sem geometria | [#46119](https://github.com/qgis/QGIS/issues/46119) | [PR #54789](https://github.com/qgis/QGIS/pull/54789) | N/A |
| Adicionar proteção ao redor de -of no comando gdal para processamento em lote | [#54122](https://github.com/qgis/QGIS/issues/54122) | [PR #54800](https://github.com/qgis/QGIS/pull/54800) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Paul Blottiere (Hytech-imaging)](https://hytech-imaging.fr/)
### Recurso: Correções de bugs por Sandro Santilli (strk)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| Fazer com que o retângulo nulo de QgsRectangle seja impresso como EMPTY no wkt | não relatado | [PR #54831](https://github.com/qgis/QGIS/pull/54831) | N/A |
| Corrigir o cálculo da proporção da tela em QgsLayoutItemMap::zoomToExtent | não relatado | [PR #54827](https://github.com/qgis/QGIS/pull/54827) | N/A |
| Não incluir uma etiqueta BoundingBox nas respostas GetFeatureInfo quando ela for nula | não relatado | [PR #54858](https://github.com/qgis/QGIS/pull/54858) | N/A |
| Sempre executar os verificadores ortográfico e de shell, se possível, exibindo um aviso quando não for possível | não relatado | [PR #54847](https://github.com/qgis/QGIS/pull/54847) | N/A |
| Ajustar a manipulação de retângulos nulos | não relatado | [PR #54872](https://github.com/qgis/QGIS/pull/54872) | N/A |
| Executar a verificação ortográfica apenas em arquivos alterados em prepare_commit.sh | não relatado | [PR #54893](https://github.com/qgis/QGIS/pull/54893) | N/A |
| Corrigir prepare_commit.sh | não relatado | [PR #54918](https://github.com/qgis/QGIS/pull/54918) | N/A |
| Corrigir o cálculo da extensão em QgsSpatiaLiteProvider | não relatado | [PR #54917](https://github.com/qgis/QGIS/pull/54917) | N/A |
| Não forçar compilação detalhada (verbose) na compilação mingw | [#54932](https://github.com/qgis/QGIS/issues/54932) | [PR #54924](https://github.com/qgis/QGIS/pull/54924) | N/A |
| Tornar a saída da string QgsBookmark mais explícita sobre o fato de ser EMPTY | não relatado | [PR #54923](https://github.com/qgis/QGIS/pull/54923) | N/A |
| Corrigir o cálculo da extensão em QgsAFSProvider | não relatado | [PR #54944](https://github.com/qgis/QGIS/pull/54944) | N/A |
| Adicionar o alvo make `tags` | não relatado | [PR #54948](https://github.com/qgis/QGIS/pull/54948) | N/A |
| Manipular retângulos nulos em QgsExtentWidget::outputExtent | não relatado | [PR #54953](https://github.com/qgis/QGIS/pull/54953) | N/A |
| Manipular valores nulos nos métodos grow() e include() de QgsRectangle | não relatado | [PR #54955](https://github.com/qgis/QGIS/pull/54955) | N/A |
| Adicionar QgsRectangle::setNull(), tornando setMinimal() obsoleto | não relatado | [PR #54934](https://github.com/qgis/QGIS/pull/54934) | N/A |
| Lidar com retângulo nulo em QgsRectangle::buffered | não relatado | [PR #54967](https://github.com/qgis/QGIS/pull/54967) | N/A |
| Corrigir computação de extensão em QgsVirtualLayerProvider | não relatado | [PR #54976](https://github.com/qgis/QGIS/pull/54976) | N/A |
| Adicionar um método estático temporário QgsRectangle::createNull() | não relatado | [PR #55008](https://github.com/qgis/QGIS/pull/55008) | N/A |
| Corrigir testRegisterFeatureUnprojectible - Usar extensão válida em testRegisterFeatureUnprojectible | não relatado | [PR #55011](https://github.com/qgis/QGIS/pull/55011) | N/A |
| Fazer QgsGeometry::boundingBox retornar retângulo nulo para geometria nula | não relatado | [PR #55012](https://github.com/qgis/QGIS/pull/55012) | N/A |
| Fazer QgsGeometry::fromRect(NULL RECT) retornar geometria nula | não relatado | [PR #54954](https://github.com/qgis/QGIS/pull/54954) | N/A |
| Parar de considerar Rectangle(0,0,0,0) como nulo - enquanto Rectangle(1,1,1,1) não é nulo | [#45563](https://github.com/qgis/QGIS/issues/45563) | [PR #54646](https://github.com/qgis/QGIS/pull/54646) | N/A |
| Executar o verificador de layout do doxygen no script prepare-commit, quando possível | não relatado | [PR #54936](https://github.com/qgis/QGIS/pull/54936) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Sandro Santilli (strk)](http://strk.kbt.io/)
### Funcionalidade: Correções de bugs por Jean Felder (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| qgs3daxissettings: Ler corretamente a proporção da janela de visualização em um projeto salvo | não relatado | [PR #54870](https://github.com/qgis/QGIS/pull/54870) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Jean Felder (Oslandia)](https://oslandia.com/)
### Funcionalidade: Correções de bugs por Nyall Dawson (North Road)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| Não mostrar ajuda para algoritmos que não podem ser executados em qgs_process | [#54914](https://github.com/qgis/QGIS/issues/54914) | [PR #54920](https://github.com/qgis/QGIS/pull/54920) | pendente |
| Corrigir interrupções no designer de layout | [#52079](https://github.com/qgis/QGIS/issues/52079) | [PR #54907](https://github.com/qgis/QGIS/pull/54907) | Muito intrusivo |
| Corrigir a lógica de ajuste de tamanho da etiqueta de layout para o texto | não relatado | [PR #54896](https://github.com/qgis/QGIS/pull/54896) | pendente |
| Corrigir a alteração de visibilidade de camadas de grupo que redefine os modos de mistura da máscara da camada filha | [#53088](https://github.com/qgis/QGIS/issues/53088) | [PR #54897](https://github.com/qgis/QGIS/pull/54897) | N/A |
| Garantir que o destaque de identificação funcione para símbolos muito transparentes | [#54830](https://github.com/qgis/QGIS/issues/54830) | [PR #54864](https://github.com/qgis/QGIS/pull/54864) | [PR #54883](https://github.com/qgis/QGIS/pull/54883) |
| Corrigir mapas de layout que forçam a rasterização de todo o layout quando o item de mapa possui transparência definida | não relatado | [PR #54882](https://github.com/qgis/QGIS/pull/54882) | Muito intrusivo |
| Corrigir interrupção no diálogo de mesclagem de feições quando um campo possui uma restrição de valor único definida | [#54856](https://github.com/qgis/QGIS/issues/54856) | [PR #54862](https://github.com/qgis/QGIS/pull/54862) | [PR #54878](https://github.com/qgis/QGIS/pull/54878) |
| Corrigir nível de zoom inicial ao abrir janelas do designer de layout | [#44421](https://github.com/qgis/QGIS/issues/44421) | [PR #54849](https://github.com/qgis/QGIS/pull/54849) | [PR #54880](https://github.com/qgis/QGIS/pull/54880) |
| Corrigir travamento ao exportar mapas 3D | [#50067](https://github.com/qgis/QGIS/issues/50067) | [PR #54845](https://github.com/qgis/QGIS/pull/54845) | Muito arriscado |
| Corrigir etiquetas de layout que não reagem imediatamente a alterações quando semitransparentes | não relatado | [PR #54839](https://github.com/qgis/QGIS/pull/54839) | [PR #54863](https://github.com/qgis/QGIS/pull/54863) |
| Corrigir interrupção ao abrir as propriedades da camada para camada raster com fonte de dados quebrada | [#49176](https://github.com/qgis/QGIS/issues/49176) | [PR #54812](https://github.com/qgis/QGIS/pull/54812) | [PR #54838](https://github.com/qgis/QGIS/pull/54838) |
| Corrigir exceção do comando Executar SQL | [#54833](https://github.com/qgis/QGIS/issues/54833) | [PR #54837](https://github.com/qgis/QGIS/pull/54837) | [PR #54842](https://github.com/qgis/QGIS/pull/54842) |
| Limpar todos os diálogos de propriedades de camada do navegador antes de sair | [#39094](https://github.com/qgis/QGIS/issues/39094) | [PR #54808](https://github.com/qgis/QGIS/pull/54808) | [PR #54822](https://github.com/qgis/QGIS/pull/54822) |
| Evitar perda de atributos ao calcular campos | [#47385](https://github.com/qgis/QGIS/issues/47385) | [PR #54815](https://github.com/qgis/QGIS/pull/54815) | [PR #54879](https://github.com/qgis/QGIS/pull/54879) |
| Corrigir interrupção ao alternar camadas entre editáveis e não editáveis | [#54802](https://github.com/qgis/QGIS/issues/54802) | [PR #54813](https://github.com/qgis/QGIS/pull/54813) | N/A |
| Corrigir o erro de sintaxe causado por QgsField::ConfigurationFlag::None ao iniciar o PyQGIS | não relatado | [PR #54809](https://github.com/qgis/QGIS/pull/54809) | N/A |
| Tratar sql='' ou sql="" como strings SQL vazias em vez de literais '' / "" | [#53736](https://github.com/qgis/QGIS/issues/53736) | [PR #54806](https://github.com/qgis/QGIS/pull/54806) | [PR #54826](https://github.com/qgis/QGIS/pull/54826) |
| Corrigir interrupção quando determinadas páginas de símbolo estão abertas no painel de estilo e o QGIS é fechado ou um novo projeto é aberto | não relatado | [PR #54749](https://github.com/qgis/QGIS/pull/54749) | Muito intrusivo |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Correções de bugs por Julien Cabieces (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| A aplicação de máscara com símbolo SVG não funciona | [#54926](https://github.com/qgis/QGIS/issues/54926) | [PR #54927](https://github.com/qgis/QGIS/pull/54927) |  |
| Bug na simbologia graduada no QGIS em francês 3.28.10 | [#54549](https://github.com/qgis/QGIS/issues/54549) | [PR #54943](https://github.com/qgis/QGIS/pull/54943) | [PR #54963](https://github.com/qgis/QGIS/pull/54963) |
| O QGIS trava ao desfazer a movimentação de elementos no layout do mapa | [#52740](https://github.com/qgis/QGIS/issues/52740) | [PR #54959](https://github.com/qgis/QGIS/pull/54959) | [PR #54969](https://github.com/qgis/QGIS/pull/54969) |
| O QGIS trava ao exportar layout para PDF ao usar simbologia de preenchimento por pontos aleatórios | [#54065](https://github.com/qgis/QGIS/issues/54065) | problema no poly2tri <https://github.com/jhasse/poly2tri/issues/55> |  |
| A expressão de rótulo com mais de 32767 caracteres torna-se inválida ao alternar do diálogo de expressão de volta para as propriedades da camada | [#54141](https://github.com/qgis/QGIS/issues/54141) | [PR #55051](https://github.com/qgis/QGIS/pull/55051) | [PR #55052](https://github.com/qgis/QGIS/pull/55052) |
| Ativar o recurso de notificação/escuta causa interrupção no QGIS | [#54260](https://github.com/qgis/QGIS/issues/54260) | [PR #55062](https://github.com/qgis/QGIS/pull/55062) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Julien Cabieces (Oslandia)](https://oslandia.com/)

{{<content-end >}}
