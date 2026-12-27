---
HasBanner: false
Reviewed: 1 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
title: Grupos de usuários
type: page

---
{{<content-start >}}
# Grupos de usuários
Grupos de usuários locais reúnem usuários do QGIS em seu próprio país e idioma. Eles realizam reuniões, compartilham conhecimento e ajudam a moldar o QGIS. Esta página explica como um grupo funciona e como iniciar um.

{{<rich-box-start layoutClass="has-right rounded" >}}

{{<rich-content-start themeClass="coloring-1" >}}
## Encontre um grupo perto de você
Pesquise os grupos por nome, país ou continente. Alterne entre cartões e uma tabela classificável.

{{<button class="is-success" link="/community/groups/list/" text="Buscar a lista" >}}

{{<rich-content-end >}}

{{<rich-right-start >}}

{{<user-groups-stats "groups" "/community/groups/list/" >}}

{{<rich-right-end >}}

{{<rich-box-end >}}

{{<rich-box-start layoutClass="has-right rounded" >}}

{{<rich-content-start themeClass="coloring-1" >}}
## Veja os grupos em um mapa
Cada país destacado tem um grupo local. Selecione um logotipo para conhecer o grupo.

{{<button class="is-success" link="/community/groups/map/" text="Abrir o mapa" >}}

{{<rich-content-end >}}

{{<rich-right-start >}}

{{<user-groups-stats "countries" "/community/groups/map/" >}}

{{<rich-right-end >}}

{{<rich-box-end >}}
## Objetivos de um grupo de usuários
* Organização de encontros de usuários
* Coordenação de desenvolvimento, com ênfase em padrões e requisitos regionais/nacionais
* Disseminação de informações do QGIS: reuniões, artigos em revistas de SIG, informações sobre o QGIS em mídias sociais, fóruns de discussão de SIG, etc.
* Coleção de estudos de caso de uso local do QGIS
* Patrocínio: os grupos locais de usuários são incentivados a cobrar taxas de associação anuais razoáveis (dependendo do país). Esses fundos arrecadados podem ser usados para financiar o desenvolvimento de recursos relevantes, ajudar na correção de bugs ou como doação para o projeto internacional QGIS.
* Estabelecimento de grupos de interesse, por ex. topografia, planejamento urbano, servidor/cliente da web, etc.
* Inicialização/coordenação de módulos de aplicação, por ex. topografia, planejamento urbano, servidor/cliente da web, etc.
* Eleger um representante para atuar como [Membro com direito a voto do QGIS]({{< ref "/community/organisation#voting-members" >}})

## Requisitos gerais/ recomendações
* os grupos locais de usuários devem permanecer neutros em relação a fornecedores/empresas
* estabelecer estruturas democráticas para o comitê diretivo local, votação e tomada de decisões importantes
* manter a transparência, especialmente ao lidar com taxas de associação e como você as gasta
* Informe o Projeto Internacional constantemente sobre suas atividades locais

## Organização
Dependendo do seu país, uma entidade jurídica menor, p.ex. uma associação ou organização sem fins lucrativos, pode ser estabelecida. Dependendo da legislação local, tal entidade implica que você se reúna pelo menos uma vez por ano (assembleia geral), publique um relatório anual e disponibilize o relatório financeiro para seus membros. Frequentemente, também implica a criação de estatutos.

Estatutos do grupo de usuários Suíço do QGIS como um exemplo:
* Alemão (original): [https://www.qgis.ch/assets/pdf/StatutenderQGISAnwendergruppeSchweiz.pdf](https://www.qgis.ch/assets/pdf/StatutenderQGISAnwendergruppeSchweiz.pdf)
* Francês (tradução): [https://www.qgis.ch/assets/pdf/StatutsdugroupedutilisateursQGISSuisse.pdf](https://www.qgis.ch/assets/pdf/StatutsdugroupedutilisateursQGISSuisse.pdf)

Formulários de admissão de membros:
* Alemão: [https://www.qgis.ch/assets/pdf/QGIS%20Usergruppe%20Beitrittserklaerung.pdf](https://www.qgis.ch/assets/pdf/QGIS%20Usergruppe%20Beitrittserklaerung.pdf)
* Francês: [https://www.qgis.ch/assets/pdf/QGIS%20groupe%20d%20utilisateurs%20Suisse%20declaration%20d%20adhesion.pdf](https://www.qgis.ch/assets/pdf/QGIS%20groupe%20d%20utilisateurs%20Suisse%20declaration%20d%20adhesion.pdf)

Você pode usar estes estatutos e formulários de admissão de membros como referência e alterá-los conforme necessário para a sua situação local.
## Domínio Local do País qgis.xx
Os grupos de usuários podem registrar seus domínios de país locais, p.ex. qgis.ch ou qgis.uk. Se o domínio já estiver em uso por outra organização, empresa ou pessoa, negocie se é possível transferir a propriedade para o grupo de usuários local do QGIS. O projeto internacional do QGIS registrou o [QGIS como marca registrada](../organisation/guidelines), o que deve ajudar você durante suas negociações.
## Website
O site do seu grupo de usuários local deve ser usado para publicar qualquer material relacionado às informações e ao gerenciamento do grupo de usuários. Os exemplos incluem reuniões de usuários, estudos de caso, material compartilhado, fóruns de discussão, etc. O material público deve estar disponível sem exigência de login (p.ex. não exigir que as pessoas interessadas sejam membros de uma rede social como o Facebook ou o Google+). O uso de mídias sociais é recomendado, mas não deve ser o único canal de informação. Feeds RSS devem ser disponibilizados no site do grupo de usuários do QGIS.

Boa sorte na organização do seu grupo de usuários local! Informe a equipe internacional do QGIS registrando-se na lista da comunidade do QGIS e relatando seu progresso. Não hesite em fazer perguntas sobre o estabelecimento e a manutenção do seu grupo de usuários local.
## Pacote inicial
### Hospedagem de subdomínio QGIS.org
Os grupos de usuários são encorajados a usar a marca oficial do QGIS.org e a hospedar o site do grupo de usuários em um subdomínio do QGIS.org (p.ex., `sweden.qgis.org`), você pode utilizar o repositório de modelo fornecido em [https://github.com/qgis/QGIS-User-Group-Website](https://github.com/qgis/QGIS-User-Group-Website). Esta opção garante consistência com o design principal do site do QGIS. Leia atentamente e siga as instruções de configuração fornecidas no repositório.
### Acesso de envio ao Feed de Notícias do QGIS
Os grupos de usuários locais podem solicitar acesso ao [sistema de Feed de Notícias do QGIS](https://feed.qgis.org), o que permite enviar entradas de notícias (como eventos, campanhas de financiamento coletivo, encontros ou anúncios) que aparecerão na seção de notícias do QGIS após a aprovação dos moderadores. Esta é uma excelente maneira de compartilhar as atividades do seu grupo com a comunidade global do QGIS.
### Modelo para domínio local de país qgis.xx
Se você não deseja usar a hospedagem de subdomínio QGIS.org, você pode projetar seu site usando o modelo fornecido em [https://github.com/qgis/qgis-template.github.io](https://github.com/qgis/qgis-template.github.io) ou criar o seu próprio do zero.

{{<content-end >}}
