---
draft: false
sidebar: true
subtitle: ''
title: Política de Privacidade
type: page

---
{{<content-start >}}
# Nossa Política de Privacidade
## Painel de Feed e Análise do QGIS
O **Painel de Análise de Feed do QGIS** ([https://analytics.qgis.org](https://analytics.qgis.org)) coleta dados de uso mínimos e não identificáveis para ajudar a melhorar o projeto QGIS. Quando o QGIS verifica atualizações de notícias do [Site de Feed do QGIS](https://feed.qgis.org), as seguintes informações são registradas:
- **Data da solicitação** (arredondada para o dia mais próximo)
- **Versão do QGIS** em uso
- **País do usuário** (determinado a partir do endereço IP, que é imediatamente descartado)
- **Plataforma do sistema operacional**

Nenhuma informação persistente ou de identificação pessoal é armazenada ou compartilhada. O endereço IP é usado apenas para determinar o país e não é retido. Os dados são agregados por hora em tabelas de resumo por data, país, versão do QGIS e plataforma. Isso ajuda a equipe do QGIS a entender os padrões de uso e priorizar os esforços de desenvolvimento.

**A participação é opcional:** os usuários podem desativar o recurso de feed de notícias no QGIS a qualquer momento.

Em caso de dúvidas ou preocupações, entre em contato com o Comitê Diretor do Projeto QGIS em [info@qgis.org](mailto:info@qgis.org).
## Painel de análise de complementos do QGIS
O **Painel de análise de complementos do QGIS** ([https://plugins-analytics.qgis.org](https://plugins-analytics.qgis.org)) coleta dados mínimos e não identificáveis sempre que um complemento é baixado pelo Gerenciador de complementos do QGIS ou pelo [Site de complementos do QGIS](https://plugins.qgis.org). As seguintes informações são registradas:
- **Data do download** (arredondada para o dia mais próximo)
- **Versão do complemento** baixada
- **País do usuário** (determinado a partir do endereço IP, que é imediatamente descartado)

Nenhuma informação persistente ou de identificação pessoal é armazenada ou compartilhada. O endereço IP é usado apenas para determinar o país e não é retido.
- A **atividade de download** tem sido registrada desde **16 de julho de 2024**
- As **estatísticas por país** foram coletadas desde **30 de maio de 2024**

A popularidade do complemento é calculada usando a fórmula:
```
downloads * (1 + (rating_score / (rating_votes + 0.01) / 3))
```
Estes dados ajudam a equipe do QGIS a entender o uso de complementos e a melhorar o ecossistema de complementos.

Para quaisquer dúvidas ou preocupações, entre em contato com o Comitê Diretor do Projeto QGIS em [info@qgis.org](mailto:info@qgis.org).

{{<content-end >}}
