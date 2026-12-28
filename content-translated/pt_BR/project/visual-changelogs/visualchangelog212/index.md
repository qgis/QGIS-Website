---
HasBanner: false
draft: false
releaseDate: '2015-10-23'
section: projeto
sidebar: true
title: Alterações no QGIS 2.12
type: visual-changelog

---
{{<content-start >}}
# Alterações no QGIS 2.12{#changelog212 }
![image1](images/projects/3648539707d0789903fdfedac3705584f12fa6ac.png)

Data de lançamento: 23-10-2015

Este é o registro de alterações para o próximo lançamento do QGIS - versão 2.12.0 \'Lyon\' - cidade-sede do nosso encontro de desenvolvedores em abril de 2012.

**Novos recursos no QGIS 2.12 \'Lyon\'**

Este é o próximo lançamento em nossa série de lançamentos quadrimestrais. Ele dá acesso aos novos recursos em que temos trabalhado e representa o que há de mais moderno ("cutting edge") no desenvolvimento do QGIS.

O QGIS \'Lyon\' está repleto de novos recursos incríveis. Os destaques especiais são o suporte para rotulagem baseada em regras, estilização baseada em regras de tabelas de atributos e verificador avançado de geometria, suporte para digitalização de geometrias baseadas em curvas, melhor gerenciamento de autenticação e muito, muito mais! O QGIS 2.12 também possui muitas correções de bugs e vazamentos de memória resolvidos. Os recursos fornecidos no QGIS 2.12 serão incluídos no próximo lançamento de Longo Prazo (LTR) (com lançamento programado para 2016), portanto, usar este lançamento oferece uma excelente oportunidade para testar novos recursos que farão parte do próximo LTR.

Sempre que novos recursos são adicionados ao software, eles introduzem a possibilidade de novos bugs - se você encontrar algum problema com este lançamento, registre um tíquete [no Rastreador de Bugs do QGIS](http://hub.qgis.org). Se você estiver trabalhando em um ambiente de produção onde deseja ser mais conservador ao disponibilizar novos recursos para os seus usuários, também fornecemos uma versão de Lançamento de Longa Duração (LTR) do QGIS. A LTR atual é a versão 2.8.3 e está disponível em [download.qgis.org](http://download.qgis.org).

**Agradecimentos**

Gostaríamos de agradecer aos desenvolvedores, testadores e documentadores, todas as pessoas lá fora que oferecem seu tempo e esforço.

Da comunidade do QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, por favor, visite [qgis.org](https://qgis.org) e dê uma ajuda!

Finalmente, gostaríamos de agradecer aos nossos patrocinadores oficiais pelo apoio financeiro de valor inestimável que prestam a este projeto:
- **Patrocinador OURO:** [Asia Air Survey, Japan](http://www.asiaairsurvey.com/)
- Patrocinador PRATA: [Universidade de Ciência e Tecnologia AGH, Cracóvia, Polônia](http://www.agh.edu.pl/en)
- Patrocinador PRATA: [Estado de Vorarlberg, Áustria](http://www.vorarlberg.at/)
- Patrocinador PRATA: [Escritório de Obras Públicas, Irlanda, Irlanda](http://www.opw.ie/)
- Patrocinador PRATA: [Sourcepole AG, Suíça](http://www.sourcepole.com/)
- Patrocinador BRONZE: [Lutra Consulting, Reino Unido](http://www.lutraconsulting.co.uk/)
- Patrocinador BRONZE: [WhereGroup GmbH & Co. KG, Germany](http://wheregroup.com/)
- Patrocinador BRONZE: [Nicholas Pearson Associates, UK](http://www.npaconsult.co.uk/)
- Patrocinador BRONZE: [QGIS Poland, Poland](http://qgis-polska.org/)
- Patrocinador BRONZE: [www.terrelogiche.com, Italy](http://www.terrelogiche.com/)
- Patrocinador BRONZE: [GeoSynergy, Austrália](http://www.geosynergy.com.au/)
- Patrocinador BRONZE: [Gaia3D, Coreia do Sul](http://www.gaia3d.com/)
- Patrocinador BRONZE: [Bairro Real de Windsor e Maidenhead, Reino Unido](http://www.rbwm.gov.uk/)
- Patrocinador BRONZE: [Chartwell Consultants Ltd, Canadá](http://www.chartwell-consultants.com/)
- Patrocinador BRONZE: [Trage Wegen vzw, Bélgica](http://www.tragewegen.be/)
- Patrocinador BRONZE: [GFI - Gesellschaft für Informationstechnik mbH, Alemanha](http://www.gfi-gis.de/)
- Patrocinador BRONZE: [GKG Kassel,(Dr.-Ing. Claas Leiner), Alemanha](http://www.gkg-kassel.de/)
- Patrocinador BRONZE: [GIS-Support, Polônia](http://www.gis-support.com/)
- Patrocinador BRONZE: [ADLARES GmbH, Alemanha](http://www.adlares.com/)
- Patrocinador BRONZE: [www.molitec.it, Itália](http://www.molitec.it/)
- Patrocinador BRONZE: [www.argusoft.de, Alemanha](http://www.argusoft.de)
- Patrocinador BRONZE: [Customer Analytics, EUA](http://www.customeranalytics.com/)
- Patrocinador BRONZE: [Avioportolano Italia, Itália](http://www.avioportolano.it/)
- Patrocinador BRONZE: [Faculdade de Geologia, Geofísica e Proteção Ambiental, AGH, Universidade de Ciência e Tecnologia, Polônia](http://www.wggios.agh.edu.pl/en)
- Patrocinador BRONZE: [Urbsol, Austrália](http://www.urbsol.com.au/)
- Patrocinador BRONZE: [MappingGIS, Espanha](http://www.mappinggis.com/)
- Patrocinador BRONZE: [GIS3W, Itália](http://www.gis3w.it/)

Uma lista atual de doadores que fizeram contribuições financeiras grandes e pequenas para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Se você quiser se tornar um patrocinador oficial do projeto, visite [nossa página de patrocínio](https://qgis.org/en/site/about/sponsorship.html#sponsorship) para obter detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões semestrais de desenvolvedores, manter a infraestrutura do projeto e financiar os esforços de correção de bugs.

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - de fato queremos encorajar pessoas de todo o lado para usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Geral
### Funcionalidade: Nova tela de boas-vindas
Em vez de simplesmente mostrar uma tela em branco, o QGIS irá a partir de agora mostrar-lhe uma lista de seus projetos mais recentes, juntamente com miniaturas, que tornarão o retorno ao trabalho mais rápido e fácil, onde você parou na sua última sessão.

**Este recurso foi desenvolvido por:** Matthias Kuhn no [OPENGIS.ch](http://www.opengis.ch)

![image11](images/entries/30f2ab32f4ae0d135a26b6a6ddb6705f0f6dd74a.webp)
### Funcionalidade: Melhorias contínuas para a qualidade do código
Através do uso do endereço de higienizador de bibliotecas, centenas de fugas de memória têm sido identificados e corrigidas. Escaneamentos de código automatizado estão sendo usados digitalização está sendo regularmente utilizada para identificar possíveis problemas, e nossa densidade de defeitos Coverity agora é muito reduzida em apenas 0,02 defeitos por 1000 linhas de código. A biblioteca de testes de unidade automatizados também tem crescido significativamente durante a versão 2,12, resultando em mais regressões identificadas e corrigidas imediatamente. Na versão 2.12, nós também adicionamos o teste contínuo em OSX, de modo que cada commit é testado contra a suíte de testes de unidade em ambas as plataformas Linux e OSX.

![image12](images/entries/774d1839283f357009c64811bd000e2f8ad97c7a.webp)
### Funcionalidade: Editor de configurações avançadas
Um novo painel foi adicionado à caixa de diálogo de configurações que permite editar qualquer uma das opções já definidas em seu perfil. Este recurso é destinado a usuários avançados no QGIS, se você alterar essas configurações sem compreender totalmente o que você está fazendo, o QGIS pode ter um comportamento inesperado.

**Este recurso foi desenvolvido por:** Matthias Kuhn no [OpenGIS](http://www.opengis.ch/)

![image13](images/entries/6d59988bf11726192579915cff18f2b81e3f9c8f.webp)
### Funcionalidade: Árvore de grupos de camadas mutuamente exclusivos
Com esse recurso, você pode criar grupos de camadas, onde apenas uma camada no grupo pode se visível a qualquer momento. O recurso pode ser alternado individualmente para grupos menu de contexto visão.

**Este recurso foi desenvolvido por:** Martin Dobias na [Lutra Consulting](http://www.lutraconsulting.co.uk/) em subcontratação para [Gis3W](http://www.gis3w.it/)

**Esse recurso foi desenvolvido por:** Tuscany Region (Italy) - SITA (CIG: 63526840AE)

![image14](images/entries/5c68a4deab4d6058d05d3129fec89c6f9abb8530.webp)
### Funcionalidade: Filtragem de valores de campo no Widget de expressão
Ao criar uma expressão que utiliza valores de um campo, agora você pode filtrar no painel de visualização de valores de campo.

**Esse recurso foi desenvolvido por:**  Salvatore Larosa

![image15](images/entries/5d41174bdf2a059d41824590520857002a70a056.webp)
### Funcionalidade: Suporte para tema de interface de usuários
O QGIS 2.12 agora oferece suporte para temas de interface do usuário, que você pode usar para personalizar a aparência de planos de fundo de janelas, botões, etc. Por padrão, fornecemos dois temas: **Padrão** e **Mapeamento noturno**. O último é um tema escuro que algumas pessoas podem preferir se acharem que temas claros causam fadiga visual. Se você souber um pouco de CSS, também poderá criar seus próprios temas personalizados com bastante facilidade...

Saiba mais sobre o suporte a temas lendo [o artigo do blog de Nathan Woodrow](http://nathanw.net/2015/08/29/ui-theme-support-now-core-in-qgis/).

**Este recurso foi desenvolvido por:** [Nathan Woodrow](http://nathanw.net/)

![image16](images/entries/2ec302b12a3b0db8e7a66465afccb227bc543a3e.webp)
### Funcionalidade: Novas funções de expressão 2.12
Um conjunto de funções para "correspondência difusa" (fuzzy matching) foi adicionado. Isso inclui funções para encontrar a semelhança entre duas strings e também para realizar correspondência fonética entre strings, permitindo que você execute filtros para registros que "correspondem aproximadamente" a uma string especificada.

Funções com base em geometria foram adicionadas, incluindo:
- `num_points(geom)` para calcular o número de nós em uma geometria
- `area(geom)`, `length(geom)` e `perimeter(geom)`, para calcular a área, o comprimento e o perímetro de qualquer objeto geométrico. Anteriormente, apenas o cálculo da área, do comprimento e do perímetro da geometria da feição atual era possível.
- `start_point(geom)`, `end_point(geom)`, `point_n(geom, n)`, para recuperar o primeiro, o último e o n-ésimo ponto de uma geometria
- `make_point(x,y)`, para a criação manual de uma geometria de ponto
- funções `x(geom)`, `y(geom)` que retornam as coordenadas x e y para geometrias de pontos ou o centróide x/y para geometrias que não são de pontos

Uma nova função `project_color` foi adicionada, permitindo que você recupere uma cor do esquema de cores do projeto pelo nome. Isso permite que você crie "cores vinculadas", onde a cor de componentes de símbolo ou rótulo pode ser vinculada a uma cor no esquema de cores do projeto. Atualize a cor no esquema, e todas as cores vinculadas serão atualizadas automaticamente para corresponder!

Além disso, algumas expressões muito úteis foram portadas de expressões adicionais de plugin, incluindo:
- `color_part`: permite a recuperação de um componente de cor específico (p.ex., vermelho, matiz, alfa) de uma cor
- `set_color_part`: permite que um componente de cor específico seja substituído, p.ex., alterar o valor alfa (opacidade) de uma cor
- `day_of_week`: retorna o dia da semana como um número a partir de uma data

Além disso, a ajuda de contexto para funções de expressão foi melhorada para melhor legibilidade.

![image17](images/entries/b56f529af78b2d970f057c2c25ba89b87a85ce85.webp)
### Funcionalidade: Variáveis em expressões
Agora você pode definir variáveis personalizadas para uso em expressões. As variáveis podem ser definidas no nível global, nível de projeto, nível de camada e nível de composição. Assim como as regras em cascata CSS, variáveis podem ser substituídas - por exemplo, uma variável de nível de projeto irá substituir quaisquer variáveis de outro nível indicado. Você pode usar essas variáveis para construir cadeias de texto ou outras expressões personalizadas. Por exemplo, no compositor criar uma etiqueta com este conteúdo:

`Este mapa foi feito usando o QGIS [% @qgis_version %].` `O arquivo de projeto para este mapa é: [% @project_path %]`

A etiqueta será processada como esta:

`Este mapa foi feito usando o QGIS 2.12.` `O arquivo de projeto para este mapa é: /gis/qgis-user-conference-2015.qgs`

Você pode gerenciar variáveis globais no menu `Configurações -> Opções` e variáveis em nível de projeto em `Propriedades do projeto` (incluindo a adição de suas próprias variáveis personalizadas).

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

![image18](images/entries/19aca1d680543a4013c53ba80406bdd5ebff88c5.webp)
## Ferramentas de análise
### Funcionalidade: Foi adicionado a quantidade de vértices de campos derivados da ferramenta de identificação
Usando a ferramenta identificação em uma feição de linha, agora irá mostrar o número de vértices presentes na feição como um atributo adicional derivado.
### Funcionalidade: Ferramenta de alinhamento de Raster
Esta nova ferramenta na biblioteca qgis_analysis é capaz de receber vários rasters como entrada e:
- reprojetar ao mesmo CRS
- reamostrar para o mesmo tamanho de célula e compensar na grade
- cortar para uma região de interesse
- quando necessário, redimensionar os valores

**Este recurso foi desenvolvido por:** Martin Dobias na [Lutra Consulting](http://www.lutraconsulting.co.uk/) em subcontratação para [Kartoza](http://kartoza.com/)

**Este recurso foi financiado por:** [DFAT](http://dfat.gov.au) para o [projeto InaSAFE](http://inasafe.org/)

![image2](images/entries/c613bb210ba0e85eb3b479ab79cd895827c22602.webp)
### Funcionalidade: Plugin verificador de geometria e plugin de fisgagem de geometria
Dois novos plugins (que você precisa habilitar manualmente no gerenciador de plugins) estão disponíveis para validar e corrigir geometrias. O **plugin verificador de geometrias** (foto à direita) irá verificar e corrigir o seu conjunto de dados de vetor para uma quantidade de diferentes tipos de erros sistemáticos e tentar resolvê-los. Após a resolução de um erro, a lista de erros é automaticamente atualizada de modo a que se, por exemplo, que corrige um erro também resolve outros erros, todos os erros são removidos da lista de emissão de erros.

Com o **plugin Fisgar Geometria**, você pode alinhar as bordas e vértices de uma camada vetorial para as bordas e vértices de uma segunda camada usando uma tolerância definida.

**Este recurso foi desenvolvido por:** Sandro Mani na [Sourcepole AG](http://www.sourcepole.ch/)

**Este recurso foi financiado por:** [Canton of Solothurn](http://www.sogis.so.ch/)

![image3](images/entries/319136e65a51c7a8d76adac7aef89806db170c2e.webp)
## Opções de aplicativo e projeto
### Funcionalidade: gerenciamento de senha criptografada
O QGIS 2.12 introduz um novo sistema de autenticação (consulte [PR 2330, QEP 14](https://github.com/dakcarto/QGIS-Enhancement-Proposals/blob/auth-system/qep-14-authentication-system.rst)). Veja o que está incluído:
- Configurações de autenticação criptografada por senha são armazenadas em um banco de dados SQLite
- Plugin de arquitetura do método de autenticação (como provedores de dados)
- Plugin de método de autenticação básica
- Plugin básico integrado com PostGIS e conexões de provedores de OWS
- Configuração de usuário/senha em linha é atual (ainda totalmente funcional)
- Configurações de conexão do servidor SSL (salvo exceções ou configurações personalizadas para erros de conexão SSL)

Autenticações PKI relacionados:
- Autoridades de importação adicionais de Certificados, emitentes de certificados intermediários e feixes de identidade pessoal
- Gerencie componentes de certificados como no Firefox
- Plugins de Método de autenticação para pacotes  PEM e PKCS#12 em disco e de identidades pessoais armazenados
- Integrado com conexões de provedores de OWS (PostGIS e outros bancos de dados vão demorar um pouco mais de trabalho)

Para cenários de projetos compartilhados, incluindo uma configuração de unidade de rede, você pode editar o ID de configuração de autenticação (authcfg) para algo que é compartilhado entre os usuários.

Como o ID authcfg está embutido no arquivo de projeto, cada usuário precisa apenas criar uma configuração de autenticação que tenha suas credenciais específicas para esse recurso e, em seguida, editar o ID (na criação da configuração ou depois) para o mesmo ID no arquivo de projeto. Então, quando o recurso for carregado, a mesma configuração será consultada no QGIS de todos, apenas com suas respectivas credenciais para o método de autenticação utilizado.

Para o diálogo Handle Bad Layers, os usuários podem adicionar/editar/remover configurações de autenticação dentro do diálogo e ter a fonte de dados URI atualizada para corresponder. Assim, no cenário de um projeto compartilhado, o usuário pode adicionar imediatamente uma configuração de autenticação nova e apropriada e ver exatamente o que compartilhou no authcfg (O ID deve ser utilizado após o carregamento do projeto).

Atualmente, a definição automática da senha mestra pode ser feita via Python ou por meio de um complemento C++ personalizado, em configurações de inicialização usando uma chamada para `QgsAuthManager::instance()->setMasterPassword( "mypassword", true )`, ou pela variável de ambiente QGIS_AUTH_PASSWORD_FILE para definir o caminho para um arquivo com a senha mestra.

**Nota:** para o Servidor, você também pode usar QGIS_AUTH_DB_DIR_PATH para definir o caminho para um diretório qgis-auth.db e QGIS_AUTH_PASSWORD_FILE para definir o caminho para um arquivo com a senha mestra no servidor.

Documentação de exemplo de PKI: <https://github.com/dakcarto/QGIS-Enhancement-Proposals/blob/auth-system/extras/auth-system/pkiuser.rst>

**Este recurso foi desenvolvido por:** Larry Shaffer

**Este recurso foi financiado por:** [Boundless Spatial, Inc.](http://boundlessgeo.com/)

![image4](images/entries/d6c9305a8dcaea3a5a6c039dec40d50e0caf23ff.webp)
## Navegador
### Funcionalidade: Melhorias para conexões de PostGIS no navegador
O navegador do QGIS agora suporta a funcionalidade adicional para conexões de PostGIS, incluindo a capacidade de **criar, renomear e apagar esquemas**, **suporte para renomeação e trucamento de camadas** e **cópia da tabela de um esquema para outro** .

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

**Cópia de tabela por:** Jürgen Fischer na [norBIT GmbH](http://www.norbit.de/)

![image5](images/entries/00820dbcf67c97b61154e7e1f41af0397009b548.webp)
## Provedores de dados
### Funcionalidade: Melhorias no provedor PostGIS
As seguintes melhorias foram feitas para o provedor PostGIS:
- melhorias de desempenho para o processador de regras baseadas em camadas de PostGIS
- suporte adicional para chaves compostas em exibições

**Chaves compostas desenvolvidas por:** Jürgen Fischer na [norBIT GmbH](http://www.norbit.de/)

![image6](images/entries/bc56564581d97034137956cd27e945b3d3ceb3df.webp)
## O gerenciamento de dados
### Funcionalidade: Melhorias no DBManager
Houve uma série de melhorias para a ferramenta DB Manger:
- No DB Manager, agora você pode exportar seus dados para qualquer formato de dados OGR suportado em vez da opção única de Shapefile que estava disponível na versão anterior.
- Oracle Spatial agora é suportado no DBManager
- Ao importar dados em uma tabela, você pode usar os novos recursos **importar apenas feições selecionadas**, opção para restringir o que será importado.
- Novas janelas de consulta estão criadas como guias para reduzir o número de caixas de diálogo

![image7](images/entries/daa22cc4517b58f2457d78781d4dbab12663ce9d.webp)
### Funcionalidade: Formatação condicional para células da tabela de atributos
Esta é uma grande melhoria no suporte de renderização de tabela de atributos do QGIS. Agora você pode estilizar células de tabela de acordo com regras. Por exemplo, você pode colorir de vermelho todas as células com uma população inferior a 50.000. A opção é habilitada por meio de um novo ícone na barra de ferramentas da tabela no canto superior direito da janela da tabela de atributos. Você pode ler mais sobre esse recurso no [artigo do blog de Nathan Woodrow](http://nathanw.net/2015/08/20/mixing-a-bit-of-excel-into-qgis-conditional-formatted-table-cells/).

**Este recurso foi desenvolvido por:** [Nathan Woodrow](http://nathanw.net/)

![image8](images/entries/ae9afefda043d31ef7718528d506d98e90e7a1f7.webp)
### Funcionalidade: Suporte para caminhos relativos nos Widgets
Para os seguintes tipos de widget de edição:
- Nome do arquivo
- Foto
- Exibição da Web

Se o caminho selecionado com o navegador de arquivos está localizado no mesmo diretório que o arquivo de projeto .qgs ou abaixo dele, os caminhos são convertidos para caminhos relativos. Isso aumenta a portabilidade de um projeto do QGIS com informação multimídia em anexo.

**Este recurso foi desenvolvido por:** Matthias Kuhn no [OpenGIS](http://www.opengis.ch/)

**Este recurso foi financiado por:** [Alta ehf](http://www.alta.is/)

![image9](images/entries/fcf703990b5cb743ffa5cc7778cb151022ff2d20.webp)
## Digitalização
### Funcinalidade: Melhorias de digitalização
No QGIS 2.10, mencionamos que há uma nova arquitetura de geometria para o QGIS, mas que nem todos os recursos eram suportados nas ferramentas de digitalização. Com o QGIS 2.12, agora temos suporte de edição para a **criação de curvas / 'strings circulares'**. Lembre-se novamente de que você precisa usar um provedor de dados (p.ex., PostGIS, GML ou WFS) que suporte curvas. Estas melhorias nas ferramentas de digitalização também foram adicionadas no QGIS 2.12:
- ferramenta para adicionar cadeias circulares com dois pontos e raio
- ferramenta para adicionar cadeias circulares com ponto de partida, ponto de curva e ponto final
- permitir o escape para cancelar desenho novas feições
- exibir uma tabela ao editar com a ferramenta de nó, permitindo que você insira manualmente as coordenadas x e y exatas para nós, assim como os valores de z e m (dependendo do tipo de camada)

Além disso, as ferramentas de edição de geometria e de modificação foram atualizadas para funcionar corretamente com camadas contendo dimensões z ou m.

**Este recurso foi desenvolvido por:** Marco Hugentobler na [Sourcepole AG](http://www.sourcepole.ch/)

**Este recurso foi financiado por:** [Canton of Solothurn](http://www.sogis.so.ch/)

![image10](images/entries/215ead2dd5e43e394d47169a7fd82aa5cc08b6b6.webp)
## Rótulo
### Funcionalidade: Quadrante definido por dados quando no modo "ao redor do ponto"
Agora é possível especificar um quadrante de dados definidos quando um rótulo de ponto está definido para o modo de posicionamento ao redor do ponto. Isso permite que você substitua manualmente a colocação do quadrante para um rótulo específico, permitindo que os rótulos restantes estejam volta para a colocação automática.

Consulte [este artigo](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/) para mais detalhes.

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

![image19](images/entries/27a58b65cf449505c92cc6c8470a93d1f09893a1.webp)
### Funcionalidade: Desenha somente etiquetas que se encaixam dentro de polígonos
Uma opção foi adicionada para camadas de polígonos que desenha apenas rótulos que se encaixam completamente dentro dos limites do polígono.

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

![image20](images/entries/5c8461abe3aa5483c3243c0f145940b0d5fd1310.webp)
### Funcionalidade: Controle de obstáculos em  rotulagem de feições
No 2.12, agora é possível especificar a prioridade para obstáculos de rotulagem. Isso permite que você faça com que os rótulos prefiram sobrepor feições de certas camadas em vez de outras. A prioridade também pode ser definida por dados para que certas feições tenham mais probabilidade de serem cobertas do que outras. Você também pode usar expressões definidas por dados ou campos para controlar se uma feição específica em uma camada funcionará como um obstáculo para os rótulos.

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

![image21](images/entries/f07a082bd4e62f059788c18a9de353107b8bdc44.webp)
### Funcionalidade: Novas opções para controlar como as camadas de polígonos devem agir como obstáculos
Novas opções foram adicionadas para controlar como os rótulos devem ser posicionados para evitar a sobreposição de feições em camadas de polígonos. As opções são evitar posicionar rótulos sobre interiores de polígonos ou evitar posicioná-los sobre limites de polígonos. Evitar posicionar rótulos sobre limites é útil para camadas de limites regionais, onde as feições cobrem uma área inteira. Neste caso, é impossível evitar o posicionamento de rótulos dentro dessas feições e fica muito melhor evitar posicioná-los sobre os limites entre as feições. O resultado é um melhor posicionamento cartográfico dos rótulos nesta situação.

Consulte [este artigo](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/) para mais detalhes.

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

![image22](images/entries/e37943c654080e33219acb5e519970cf748c87bf.webp)
### Funcionalidade: Dados definidos para controle da prioridade do rótulo
Este recurso, frequentemente-pedido, permite aos usuários definir a prioridade para etiquetas individuais. Nas versões anteriores, o QGIS permitiu define a prioridade da etiqueta para uma camada inteira, mas não havia nenhuma opção para controlar a prioridade de recursos dentro de uma camada. Agora, você pode usar uma expressão de dados ou campo de prioridade de rotulagem de certas feições em detrimento de outras dentro de uma camada!

Consulte [este artigo](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/) para mais detalhes

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

![image23](images/entries/bd185cde38420f50fb540d742d178768d28ac577.webp)
### Funcionalidade: Opção para camadas únicas de obstáculos
Isso permite aos usuários definir uma camada apenas como um obstáculo para os rótulos de outras camadas, sem renderizar nenhum rótulo próprio. Isso significa que uma camada sem rótulos pode agir como um obstáculo para os rótulos em outras camadas, para que sejam desestimuladas a desenhar rótulos sobre as feições na camada de obstáculo, permitindo um posicionamento automático de rótulos aprimorado ao evitar a sobreposição de rótulos e feições de outras camadas.

Na captura de tela, você pode ver que as Ruas têm a opção "Desestimular outros rótulos de cobrir feições nesta camada" ativada. Os rótulos vermelhos derivados de geometrias de polígonos são, portanto, posicionados para evitar a intersecção com o eixo da rua. Você deve habilitar "Horizontal" ou "Livre" na camada de polígono para obter resultados adequados.

Observe que também é possível rotular uma camada e também atuar como camada de obstáculo, habilitando a caixa de seleção "Desestimular rótulos de cobrir feições" na aba "renderização" das configurações de rótulo.

Consulte [este artigo](http://nyalldawson.net/2015/07/recent-labelling-improvements-in-qgis-master/) para mais detalhes.

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

![image24](images/entries/de1eae1359ce92045d51c6fa9bc3f014a3f3ae67.webp)
### Funcionalidade: Rotulagem baseado em regras
Etiquetas em feições podem ser decoradas usando as regras para adicionar ainda mais controle sobre o posicionamento e estilização de etiquetas. Assim como a regra baseada pela prestação cartográfica, regras de etiqueta podem ser aninhadas para permitir opções de estilo extremamente flexíveis. Por exemplo, você pode tornar os rótulos de forma diferente com base no tamanho da feição que terá prioridade (como ilustrado na imagem).

Consulte a [postagem no blog](http://www.lutraconsulting.co.uk/blog/2015/10/25/rule-based-labeling/) para mais detalhes

**Este recurso foi desenvolvido por:** Martin Dobias na [Lutra Consulting](http://www.lutraconsulting.co.uk/) em subcontratação para [Gis3W](http://www.gis3w.it/)

**Esse recurso foi desenvolvido por:** Tuscany Region (Italy) - SITA (CIG: 63526840AE)

![image25](images/entries/8846f57f0395e7f6b2543a92a5c55b67e8b19923.webp)
## Compositor de mapas
### Funcionalidade: melhorias na navegação do Atlas
Agora você pode definir um campo ou expressão como o \"nome da página\" para composições de atlas. Uma caixa combinada de número de página foi adicionada à barra de ferramentas do atlas, mostrando uma lista de números e nomes de páginas disponíveis. Isso permite que você vá diretamente para uma página específica em seu atlas.

O nome da página também pode ser usado dentro de expressões de simbologia e rotulagem para permitir estilização avançada de feições do atlas com base no seu nome da página.

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

![image26](images/entries/bbf6147ef8be9d209fa188d6c524bce9d13d5ba8.webp)
### Funcionalidade: formato personalizado para anotações de grade
A grade no compositor de mapas agora pode ser formatada em formatos personalizados, que são avaliados usando o mecanismo de expressão. Agora você utiliza qualquer formato de numeração esotérica que seus mapas exigem!

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

![image27](images/entries/a6cd03594ca802015ef4a5bf7806cc1ce291214b.webp)
### Funionalidade: manipulação de texto de múltiplas linhas e disposição do texto automático em tabelas de atributos no compositor
Tabelas de atributos no compositor agora incluem suporte completo para sequências multilinha. O controle sobre o alinhamento vertical do texto dentro de uma célula também foi adicionado, junto com opções para moldar texto em determinados caracteres ou calculas automaticamente a quebra de texto, possibilitando ajustar o tamanho das colunas. Para impor a quebra de texto automática com alturas de linha automáticas, defina a largura da coluna para um tamanho fixo.

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

**Este recurso foi financiado por:** [Cidade de Uster](http://gis.uster.ch/)

![image28](images/entries/db66b56f79949779ea32126bd22f2f1c9d4b55e6.webp)
### Funcionalidade: Personalização avançada de cor de fundo da célula
Esta mudança permite aos usuários definir cores diferentes para linhas e colunas, a primeira ou última linha ou coluna e linha de cabeçalho, alternando dentro das tabelas de atributos no compositor.

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

**Este recurso foi financiado por:** [Ville de Morges](http://www.morges.ch/)

![image29](images/entries/68266f6b11599dfa226952455ca150448a5d082a.webp)
### Funcionalidade: Foi adicionada uma opção de ajuste de tamanho de página ao conteúdo e opções para cortar as exportações pelos conteúdos
Uma nova opção foi adicionada no painel de composição para redimensionar uma composição para o seu conteúdo, com margens extras opcionais, se necessário.

As exportações do compositor também podem ser cortadas em relação aos seus conteúdos. Se selecionada, esta opção fará com que as imagens geradas pelo compositor incluam apenas a área da composição que possui conteúdo. Há também uma opção para adicionar margens ao redor dos limites do item, se necessário.

Se a composição incluir uma única página, a saída será dimensionada para incluir TUDO na composição. Se for uma composição de várias páginas, cada página será cortada para incluir apenas a área dessa página que contenha itens.

Foi adicionado um diálogo de opções de exportação para nova imagem, de forma a facilitar este processo, que também inclui atalhos úteis para substituir a resolução de impressão ou dimensões da imagem exportada.

**Patrocinado por:** [NIWA](https://www.niwa.co.nz/)

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

![image30](images/entries/38572cf4aa662cc4463c2a29f3d5ca38aa382632.webp)
### Funcionalidade: forçar camadas vetoriais a serem renderizadas como imagens raster
Uma nova opção foi adicionada em propriedades da camada, aba de renderização para forçar uma camada vetorial a renderizar como um raster. Camadas extremamente detalhadas (ex.: camadas de polígonos com um número enorme de nós) podem fazer com que as exportações do compositor em formato PDF/SVG fiquem gigantescas, pois todos os nós são incluídos no arquivo exportado. Isso também pode tornar o arquivo resultante muito lento para trabalhar ou abrir em programas externos. Agora, você pode forçar essas camadas a serem rasterizadas camada por camada, para que os arquivos exportados não precisem incluir todos os nós contidos nelas. O resultado final são tamanhos de arquivo menores e PDFs/SVGs que abrem mais rapidamente.

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

![image31](images/entries/0127fe10ecae31dbcd133492c93f33b0d569dcba.webp)
### Funcionalidade: Definição de dados para controle de camadas de mapas e predefinições de estilo
Novos dados de controle foram adicionados para as camadas de mapas e predefinições de estilo para mostrar em um compositor de mapa. Os dados das camadas do mapa são definidos através de expressão que deve resultar em uma \| (pipe) lista de nomes de camadas que serão mostrados no mapa delimitado, ou os dados predefinidos de estilo são definidos em expressão e devem resultar no nome de uma  de estilo existente.

Usar este controle sobre as camadas do mapa permite criar atlas "baseados em camadas", onde as camadas do mapa mudam entre as páginas do atlas em vez de, ou em combinação com, a alteração da extensão do mapa. Um exemplo seria um atlas que alterna entre diferentes unidades administrativas e, ao mesmo tempo, alterna entre vários mapas históricos ou imagens aéreas.

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

**Este recurso foi financiado por:** [Cidade de Uster](http://gis.uster.ch/)

![image32](images/entries/a8dc3b35df4020897e39c81bd22a469ab5ea6225.webp)
### Funcionalidade: Opção para ocultar páginas da visualização/exportação
Agora há uma opção para ocultar a exibição de páginas ao editar e exportar composições. Esta opção é útil para composições que não se destinam à impressão e não estão vinculadas a nenhum tamanho de página predefinido. Você pode ocultar as páginas e, em seguida, adicionar e redimensionar itens da maneira que desejar, sem a distração visual dos limites de página!

**Patrocinado por:** [NIWA](https://www.niwa.co.nz/)

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)
## Complementos
### Funcionalidade: Atualização do plugin GRASS
O plugin GRASS foi atualizado para habilitar o suporte para o GRASS 7. camadas GRASS podem ser pesquisados e carregadas a partir do navegador ou do painel QGIS browser. Vetores de dados Grass podem ser editados diretamente no QGIS. O projeto contém os seguintes pacotes de trabalho:
- Atualização da biblioteca do Plugin e versão multi compilação
- O navegador QGIS está integrado no painel
- Suporte para MapSets, módulos e shell para permitir a análise de dados
- edição vetorial

Para usuários de ambos os GRASS 6 e 7, você vai achar que a integração entre o GRASS e o QGIS é muito mais transparente. Você pode criar camadas no GRASS diretamente no painel do navegador QGIS, estilizar camadas vetoriais no GRASS  usando ferramentas do QGIS e usar as ferramentas do QGIS para digitalização e criação de novas geometrias vetoriais em um mapset GRASS.

Veja também a [página do projeto de atualização do complemento GRASS do QGIS](http://www.gissula.eu/qgis-grass-plugin-crowdfunding/) e o [relatório de progresso](http://www.gissula.eu/qgis-grass-plugin-crowdfunding/progress.html)

**Este recurso foi desenvolvido por:** [Radim Blazek](http://www.gissula.eu/)

**Este recurso foi financiado por:** Financiamento coletivo (crowdfunding), veja a [página do projeto](http://www.gissula.eu/qgis-grass-plugin-crowdfunding/)

![image33](images/entries/fb9ac25e9ca6c5e4030167e289435e995f5af8f5.webp)
## Programabilidade
### Funcionalidade: Ferramentas de mapa movidas de app-\>gui
Esta mudança permite a reutilização de ferramentas de mapas de dentro de scripts PyQGIS e plugins em Python.

**Este recurso foi desenvolvido por:** Matthias Kuhn no [OpenGIS](http://www.opengis.ch/)

**Este recurso foi financiado por:** [SIGE](http://www.sige.ch/)
### Funcionalidade: Edição de camadas via \`with edit(layer):\`
Exemplo:

    from qgis.core import edit
    
    with edit(layer):
       f=layer.getFeatures().next()
       f[0]=5
       layer.updateFeature(f)
    
Isto irá automaticamente chamar commitChanges() no final. Se ocorrer qualquer exceção, ele vai rollback() todas as mudanças.

**Este recurso foi desenvolvido por:** Matthias Kuhn no [OpenGIS](http://www.opengis.ch/)
### Funcionalidade: Nova API para o motor de rotulagem (QgsLabelingEngineV2)
A ideia é tornar o motor mais flexível em comparação com a implementação QgsPalLabeling:
> - relacionar abstrações com rótulos de texto / diagramas do próprio motor
> - permitir vários tipos de rótulos por camada
> - suportar rótulos customizados por fornecedores (ex: implementado por plugins)
> - fazer o motor de rotulagem independente do mapa motor de renderização
> - torna mais fácil de auto-testar o motor de rotulagem e de seus componentes

Consulte a [postagem no blog](http://www.lutraconsulting.co.uk/blog/2015/10/25/rule-based-labeling/) para mais detalhes

**Este recurso foi desenvolvido por:** Martin Dobias na [Lutra Consulting](http://www.lutraconsulting.co.uk/) em subcontratação para [Gis3W](http://www.gis3w.it/)

**Esse recurso foi desenvolvido por:** Tuscany Region (Italy) - SITA (CIG: 63526840AE)
### Funcionalidade: roteiros abertos no editor externo
Pythonistas se alegre - agora você pode abrir seus scripts em um editor externo usando o novo botão adicionado ao console.

**Este recurso foi desenvolvido por:** [Nathan Woodrow](http://nathanw.net/)

![image34](images/entries/78acf0058f4306bf408a58df3762dff5986633a7.webp)
### Funcionalidade: Novas classes para programas PyQGIS
Uma nova classe QgsStringUtils foi adicionada e permite que os scripts PyQGIS utilizem os novos algoritmos de correspondência difusa adicionados na versão 2,12. Estes incluem funções para encontrar a distância de edição Levenshtein entre duas strings e para o cálculo da representação fonética soundex de uma string. Esses algoritmos têm sido altamente otimizados para desempenho, eles estão prontos para você começar a utilizar a correspondência difusa através de milhões de sequências!

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)
## QGIS Server
### Funcionalidade: QGIS Server API Python
QGIS Server é agora embalado como uma biblioteca com uma API inicial (mas crescente) e ligações Python. Com a nova API, temos um conjunto de testes Python para o principal componente do servidor e para os plugins do servidor. Invocar o servidor a partir do Python é agora tão fácil como:

    from qgis.server import QgsServer
    headers, body =  QgsServer().handleRequest(my_query_string)
    
Para mais informações, veja [este artigo](http://www.itopen.it/qgis-server-binding-news/)

**Este trabalho foi desenvolvido e financiado por**: Alessandro Pasotti na [ItOpen](http://www.itopen.it/)
### Funcionalidade: getMap em formato DXF
Agora é possível recuperar o resultado de um pedido GetMap WMS em formato DXF. Ele suporta os mesmos recursos e opções disponíveis no QGIS desktop. Com as mesmas limitações.

| URL de Exemplo: | `http://yourserver.org/cgi-bin/qgismapserver.fcgi?` | `map=/path/to/your/projectfile.qgs&` | `SERVICE=WMS&` | `VERSION=1.3.0&` | `REQUEST=GetMAP&` | `FORMAT=application/dxf&` | `FORMAT_OPTIONS=SCALE:500;MODE:SYMBOLLAYERSYMBOLOGY&` | `FILE_NAME=youroutputfilename.dxf&` | `CRS=EPSG:EPSG:21781&` | `BBOX=695558.73070825,244430.77224034,697158.88528251,245722.25976142&` | `WIDTH=1042&` | `HEIGHT=841&` | `LAYERS=yourdxfexportlayers`

Veja também [QGIS como servidor de dados OGC](http://docs.qgis.org/2.18/en/docs/user_manual/working_with_ogc/ogc_server_support.html#dxf-export) para todas as opções disponíveis.

Na captura de tela, você vê o QGIS Web Client à esquerda com a funcionalidade de exportação DXF (utilizando o QGIS Server) e a mesma extensão visualizada no Autodesk TrueView à direita.

**Este recurso foi desenvolvido por:** Marco Hugentobler [Sourcepole AG](http://www.sourcepole.ch/)

**Este recurso foi financiado por:** [Cidade de Uster](http://gis.uster.ch/)

![image35](images/entries/beb2e9c00102c67ae703eac097ffba8866379609.webp)
## Simbologia
### Funcionalidade: Exportar miniaturas do gerenciador de estilo
O gerente de estilo agora permite exportar miniaturas do estilo selecionado como SVG ou imagens PNG.

**Este recurso foi desenvolvido por:** [Nathan Woodrow](http://nathanw.net/)

![image36](images/entries/8861a040751804f6c2691ee4d93d410efd6d99ac.webp)
### Funcionalidade: Nova opção para limitar o tamanho em mm ao usar tamanhos de unidade do mapa
Anteriormente, apenas a opção de limitar o tamanhos de alcance da escala do mapa de unidade estava disponível. Agora você também optar por limitar o tamanho processado correspondente em mm.

![image37](images/entries/b822235ddb09b4184b926bf2e0acc5c892147d0b.webp)
### Funcionalidade: Melhorias no renderizador de deslocamento
- Permitem tolerância em mm/pixels para o renderizador de deslocamento
- Permitir a definição de transparência para cores
- O modo de colocação de anéis concêntricos (permite a exibição mais compactada do que apenas com anéis)

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

![image38](images/entries/33b5f15429279a7ec75dd1f6a2e01b1a7df789ca.webp)
### Funcionalidade: Todas as rampas de cor podem agora ser editadas
No QGIS 2.12, botões de \"edição\" foram adicionados ao lado de cada escolha de gradiente de cores. Isso permite que você edite facilmente um gradiente de cores existente sem precisar criar um novo gradiente e sobrescrever o atual.

![image39](images/entries/6ca1426e6e9bfd5500b08fb2185ae50a77258892.webp)
### Funcionalidade: Melhoria do tratamento dos contornos de marcadores SVG
O QGIS 2.12 corrige uma série de questões relativas à manipulação de contornos e preenchimentos dentro de marcadores de símbolos SVG .

As versões anteriores do QGIS tornaria os contornos em um tamanho significativamente menor do que o conjunto, e SVGs com tamanhos de contorno em unidades do mapa seriam deformados.

Esses problemas foram corrigidos no QGIS 2.12, mas, como resultado, pode ser necessário atualizar a simbologia do seu projeto se você havia definido anteriormente contornos grandes para seus símbolos para contornar esses bugs. Na imagem, você vê o QGIS 2.12 versus os marcadores SVG do QGIS 2.10 nas caixas de diálogo da camada de símbolos.

![image40](images/entries/a678d22393345b4fcc07b5bd023babe383151b46.webp)
### Funcionalidade: Foi adicionado pixels como opção para todas as opções de unidade de tamanho de simbologia
Para todos os widgets de entrada de tamanho, agora há uma terceira opção \"pixel\", ao lado de \"mm\" e \"unidades do mapa\". Isso diz respeito a tamanhos de símbolos, larguras de traço, tamanhos de tracejado, deslocamentos, etc. Isso pode ajudar se você fizer o design para telas e não para saída de impressão.

**Este recurso foi desenvolvido por:** [Nyall Dawson](http://nyalldawson.net/)

![image41](images/entries/cbc683061bcc06764361ab79874f1020ccfe8eb7.webp)

{{<content-end >}}
