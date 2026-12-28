---
Reviewed: 5 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Segurança
type: page

---
{{<content-start >}}
# Segurança
## Informações de segurança
A comunidade QGIS leva a segurança a sério. Estamos cientes de que o QGIS é implantado em ambientes sensíveis. Esta página descreve como o projeto QGIS responde a vulnerabilidades e questões de segurança.
### O que é uma vulnerabilidade no QGIS?
O QGIS é um projeto que pode ser usado em muitos contextos e possui um rico conjunto de recursos. Para fornecer essa funcionalidade, ele depende de muitos componentes, contando com uma ampla base de dependências externas (p.ex., GDAL, PROJ, bibliotecas Python, Qt, etc.). Problemas de segurança no QGIS podem surgir em vários cenários, incluindo, mas não se limitando a, vulnerabilidades em suas dependências, problemas no próprio código do QGIS ou através do uso incorreto de suas ligações Python. Aqui estão as principais categorias:
#### Vulnerabilidades de bibliotecas subjacentes
Se você executar um scanner de código, a maioria das vulnerabilidades listadas não está relacionada ao QGIS, mas às suas dependências. A versão específica das dependências fornecidas com o QGIS depende do sistema operacional e do sistema de empacotamento em uso.

**No Windows**, o QGIS.org usa o projeto OSGeo4W para distribuir um ambiente completo. A compilação do OSGeo4W é totalmente mantida pelo projeto QGIS.

O OSGeo4W fornece scripts de atualização, permitindo que você atualize apenas as bibliotecas necessárias sem precisar baixar todo o pacote novamente. Para obter mais informações sobre como configurar esses scripts para sua implantação, consulte a [documentação do OSGeo4W](https://trac.osgeo.org/osgeo4w/).

No **[Ubuntu / Debian](/resources/installation-guide/#debian--ubuntu)**, fornecemos binários do QGIS e trabalhamos em estreita colaboração com os empacotadores de bibliotecas da OSGEO (GDAL / PROJ / GRASS). Para as bibliotecas Python e Qt, que dependem do seu sistema operacional, certifique-se de que sejam atualizadas regularmente usando o gerenciador de atualizações do seu sistema. Para Ubuntu/Debian, isso normalmente envolve o uso de comandos como `sudo apt update` e `sudo apt upgrade`.

Outros pacotes de distribuição Linux são mantidos pela comunidade, como Conda, FlatPak, etc. Qualquer problema deve ser relatado aos mantenedores a jusante.
#### Falsos positivos
Por exemplo, um falso positivo comum pode envolver a biblioteca cliente do PostgreSQL (libpq) sendo sinalizada por vulnerabilidades do lado do servidor, que não se aplicam ao caso de uso do QGIS.

Por exemplo, um falso positivo comum pode envolver a biblioteca cliente do PostgreSQL (libpq) sendo sinalizada por vulnerabilidades do lado do servidor, que não se aplicam ao caso de uso do QGIS.

Ao descobrir uma potencial vulnerabilidade, leia o relatório CVE, vá até a descrição de CVE do projeto upstream e verifique se isso realmente diz respeito ao QGIS.

Por favor, comunique também essas descobertas ao fornecedor do seu scanner de Código para atualizações de catálogo, a fim de reduzir o número de falsos positivos emitidos no futuro.

Não há muito que os colaboradores do QGIS possam fazer para resolver relatórios onde a classificação de dependências não é precisa no banco de dados CVE.
### Vulnerabilidades do próprio QGIS
O QGIS Server e o QGIS Desktop foram escritos para limitar a possibilidade de injeções SQL e vários vetores de segurança conhecidos, e têm sido usados por grandes corporações e governos por muitos anos.

O QGIS Server e o QGIS Desktop foram escritos para limitar a possibilidade de injeções SQL e vários vetores de segurança conhecidos, e têm sido usados por grandes corporações e governos por muitos anos.
## O que fazer se você achar que encontrou um problema de segurança
Se você acredita ter encontrado um problema de segurança, como vulnerabilidades no QGIS ou em suas dependências, faça o seguinte:
- Verifique se o seu problema diz respeito ao QGIS Desktop ou ao QGIS Server.
- Verifique se o seu problema diz respeito ao QGIS Desktop ou ao QGIS Server.
- Por favor, verifique nosso [rastreador de bugs](https://github.com/qgis/QGIS/issues) para ver se já temos uma correção existente e em potencial.
- Supondo que você ainda precise relatar o problema, faça uma divulgação privada às equipes de segurança por meio de [nossa página de segurança do GitHub](https://github.com/qgis/QGIS/security). Por favor, evite divulgar publicamente a vulnerabilidade até que ela seja resolvida, para evitar uma possível exploração.

#### Executando Python no QGIS
Os vínculos Python permitem estender o QGIS escrevendo complementos, modelos de geoprocessamento, ações, macros de projeto ou até mesmo reescrever uma aplicação completa.

Em um ambiente de área de trabalho, qualquer linguagem de script normalmente tem acesso total aos recursos do usuário e pode executar código arbitrário com as permissões do usuário. Se você executar código externo, ele pode potencialmente causar muitos danos.

O [repositório de complementos do QGIS](https://plugins.qgis.org) está aberto para qualquer pessoa usar e publicar seu trabalho. Nós revisamos os envios manualmente. Nós não realizamos avaliações avançadas de QA do código do complemento. Os complementos não devem agrupar código compilado, para que você saiba o que recebe em cada complemento e fique livre para auditar o código.

Se você estiver trabalhando em um ambiente sensível, recomendamos que:
- Implante seu próprio repositório de complementos para poder controlar quais complementos estão disponíveis para seus usuários.
- Faça uso dos recursos avançados de personalização do QGIS para restringir configurações relacionadas a conexões, autenticação, etc.
- Faça uso dos recursos avançados de personalização do QGIS para restringir configurações relacionadas a conexões, autenticação, etc.
- Não foque apenas em violações de Código, mas também no comportamento do usuário em relação às credenciais e ao risco de vazamentos em arquivos de projeto se os usuários insistirem em usar autenticação básica (o que resultará no armazenamento de credenciais em texto simples nos arquivos de projeto).

### Nós geramos Common Vulnerabilities and Exposures (CVE)?
Podemos fornecer identificadores CVE se você divulgar sua vulnerabilidade via [Github advisories](https://github.com/qgis/QGIS/security). Nós não emitiremos CVE se a vulnerabilidade disser respeito a uma dependência upstream.
### Gerenciamento de vulnerabilidades de segurança e processos de divulgação de vulnerabilidades
As divulgações são discutidas em [avisos do GitHub](https://github.com/qgis/QGIS/security) privados

As correções são distribuídas o mais rápido possível em lançamentos de atualizações — dependendo da criticidade do problema.

Se você deseja proteger sua implantação corporativa do QGIS, certifique-se de ser capaz de implantar correções rapidamente nas máquinas que você gerencia.

O OSGeo4W fornece scripts de atualização que podem ser executados de forma autônoma. Esses scripts também permitem atualizar apenas as bibliotecas necessárias sem a necessidade de baixar novamente todo o pacote. Para obter mais informações sobre como configurar esses scripts para sua implantação, consulte a [documentação do OSGeo4W](https://trac.osgeo.org/osgeo4w/).
### Existem auditorias de segurança independentes disponíveis?
A última auditoria pública disponível foi conduzida pelo Centro Nacional de Cibersegurança da Suíça (NCSC) durante um [projeto piloto para testar vulnerabilidades de segurança em software de código aberto](https://www.bacs.admin.ch/en/25-ntc-oss-en).

{{<rich-list listLink="../media/ntc-test-report-qgis-v1-2025-10-13.pdf" linkAttr="download" layoutClass="third" listTitle="Auditoria de Segurança do QGIS Server e QWC2 - Relatório de Teste 2025.10.13 NCSC" listSubtitle="Baixar PDF" >}}

O QGIS foi avaliado de forma privada por muitas organizações, às vezes em contextos muito sensíveis, desde gerenciamento de segurança até utilitários de rede.<br />O QGIS Server, por ser um servidor web que interage com bancos de dados, é a parte mais crítica. Ele foi endurecido contra injeções SQL.
### Testes de penetração foram realizados?
O QGIS Desktop é uma ferramenta de desktop, não um software SaaS. Ele não precisa de uma infraestrutura remota.

O QGIS Server foi testado contra vulnerabilidades e segue um procedimento clássico de divulgação/correção.
### Desenvolvimento de software seguro e práticas de revisão de código
Uma visão geral global da nossa segurança pode ser encontrada usando a [ferramenta de relatórios OpenSSF Scorecard](https://securityscorecards.dev/viewer/?uri=github.com/qgis/QGIS).

A autenticação multifator é obrigatória em nossos repositórios do GitHub.
### Integridade de lançamento de software e mecanismos de verificação
Cada [pacote disponível](https://www.qgis.org/resources/installation-guide/) está disponível com uma soma de verificação. Os pacotes do macOS são notarizados. Estamos cientes dos riscos de ataque à cadeia de suprimentos estilo XZ. Os contribuidores podem obter privilégios apenas após um longo e comprometido período, e após encontros presenciais durante nossas reuniões de contribuidores.
### Quais são as versões suportadas e a política de patch de segurança/fim de vida útil (EOL)
Consulte <https://www.qgis.org/resources/roadmap/>.
### Como é feito o gerenciamento de segurança de dependências de terceiros?
O QGIS.org apoia apenas empacotamentos para Ubuntu/Debian e Windows.

A dependência para Ubuntu/Debian depende da distribuição do usuário e não é responsabilidade do QGIS.org.

Biblioteca de pacotes do instalador do Windows, via [projeto OSGEO4W](https://trac.osgeo.org/osgeo4w). Nossos mantenedores estão comprometidos em reagir o mais rápido possível, dependendo da criticidade da vulnerabilidade.
### Controles de segurança ou processos de revisão aplicáveis a complementos de terceiros do QGIS
O QGIS Desktop é empacotado com um instalador de complementos em Python, que permite aos usuários instalar extensões de terceiros, assim como os navegadores web fazem.

Consulte <https://plugins.qgis.org/docs/security-scanning>

Como a execução do Python em um ambiente de desktop herda todos os privilégios de um usuário, a implantação em ambientes sensíveis deve desativar o acesso direto a este repositório e substituí-lo por um repositório interno, permitindo apenas complementos auditados.
### Vocês fornecem certificação ISO 27001, SOC 2, atestação CRA?
Não, nós não fornecemos. Se você precisar deles, entre em contato conosco e considere financiar o QGIS.org para absorver a carga de trabalho que esses requisitos de conformidade colocam sobre nossos ombros. O QGIS.org não é um provedor de serviços, e o QGIS está disponível sob os termos da licença GPL 2.
### O QGIS.org pode preencher meu próprio formulário de conformidade?
O QGIS.org é uma fundação mantida por doações e taxas de associação. Temos recursos limitados entre nossa equipe de voluntários e funcionários remunerados. Atualmente, estamos observando uma tendência de cada organização criar seu próprio formulário. Não podemos preenchê-los para você, mas colocaremos o máximo de informação possível aqui no site para ajudar você a preencher esses formulários. Assim que esses formulários seguirem um padrão nacional ou internacional, teremos o maior prazer em publicá-los online.

Por exemplo, você pode encontrar os formulários HECVAT e VPAT dos EUA gerenciados pelo grupo de usuários dos EUA, publicados em <https://www.qgis-us.org/hecvat/> e <https://www.qgis-us.org/vpat/>.

{{<content-end >}}
