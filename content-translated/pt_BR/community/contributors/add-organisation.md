---
HasBanner: false
draft: false
sidebar: true
title: Adicionar sua organização aos Contribuidores do QGIS
type: page

---
{{<content-start >}}
# Adicionar sua organização aos Contribuidores do QGIS
Bem-vindo! Se a sua organização contribui para o QGIS, ela pode ser destacada em nossa [página de contribuidores](/community/contributors/). Siga estas etapas simples:
____
## Etapa 1: Prepare os detalhes da sua organização
### O que você vai precisar:
- ✅ Nome, slogan e URL do site da sua organização
- ✅ Uma breve descrição do seu envolvimento com o QGIS
- ✅ Nomes de usuário do GitHub dos membros da equipe que contribuem para o QGIS
- ✅ O logotipo da sua organização (PNG ou SVG, otimizado para a web)

____
## Etapa 2: Preencher o modelo
Copie e personalize este modelo com as informações da sua organização:
```
{
  "name": "Your Organization Name",
  "subtitle": "Your tagline or motto",
  "image": "img/contributors/your-logo.png",
  "width": "200px",
  "url": "https://your-website.com",
  "description": "Brief description of your organization and how you contribute to QGIS.",
  "members": [
    {
      "username": "github_username",
      "author_names": "Full Name",
      "from": "2020-01-15",
      "to": null
    }
  ],
  "contributions": {
    "documentation": { "commits": 0, "last_contribution": null },
    "qgis_core": { "commits": 0, "last_contribution": null },
    "web_sites": { "commits": 0, "last_contribution": null }
  }
}
```
### Guia de campos:
| Campo | Descrição | Exemplo |
| --- | --- | --- |
| **name** | Nome completo da sua organização | `"Kartoza"` |
| **subtitle** | Slogan ou lema curto | `"Mapeando o Futuro"` |
| **image** | Nome do arquivo do logotipo (adicione em `static/img/contributors/`) | `"img/contributors/kartoza-logo.png"` |
| **width** | Largura de exibição do logotipo | `"200px"` (mantenha como está) |
| **url** | Seu site | `"https://kartoza.com"` |
| **description** | Breve descrição (2-3 frases) | `"A Kartoza fornece soluções de SIG de código aberto..."` |
| **members** | Nomes de usuário do GitHub dos membros da sua equipe | Veja abaixo |
| **contribuições** | Deixe como está — atualizado automaticamente por scripts | Manter zeros e valores nulos |

### Explicação da matriz de membros:
- **username**: Nome de usuário do GitHub (deve corresponder exatamente)
- **author_names**: Nome completo conforme aparece nos commits do Git. `"Jean Luc"` ou `"Jean Luc,Jean Lucas"` para múltiplos nomes.
- **from**: Data em que esta pessoa começou a contribuir para sua organização (AAAA-MM-DD)
- **to**: Deixe como `null` se ainda estiver ativo, ou adicione a data de término (AAAA-MM-DD)

💡 **Dica:** Você pode adicionar vários membros — basta duplicar o objeto de membro para cada pessoa.
____
## Etapa 3: Enviar via Pull Request do GitHub
### Opção A: Usar o editor web do GitHub (Mais fácil)
1. **Clique aqui para editar o arquivo diretamente:** [Edit organizations.json](https://github.com/qgis/QGIS-Website/edit/main/data/contributors/organizations.json)
   - O GitHub fará um fork do repositório automaticamente para você
2. **Role até o final** do arquivo
3. **Adicione uma vírgula** após o último `}` da entrada anterior
4. **Cole sua entrada de organização** (da Etapa 2)
5. **Clique em "Commit changes"** e forneça uma descrição como: *"Add [Your Org Name] to contributors"*
6. **Criar um Pull Request** clicando no botão verde

### Opção B: Fork e Clone (Para usuários avançados)
1. Faça um fork do [repositório QGIS-Website](https://github.com/qgis/QGIS-Website/)
2. Clone seu fork localmente
3. Adicione sua entrada em `data/contributors/organizations.json`
4. Adicione seu logotipo em `static/img/contributors/` (otimize o tamanho do arquivo!)
5. Faça commit e envie (push) suas alterações
6. [Abra um Pull Request](https://github.com/qgis/QGIS-Website/pulls)

⚠️ **Importante:** Certifique-se de que seu JSON seja válido! Use um [validador JSON](https://jsonlint.com/) se necessário.
____
## Etapa 4: Adicionar seu logotipo
Envie seu logotipo para a pasta `static/img/contributors/`:
- **Formato:** PNG ou SVG
- **Tamanho:** Otimizado para a web (procure manter abaixo de 100 KB)
- **Dimensões:** Largura em torno de 400-600px funciona bem
- **Nomenclatura:** Use letras minúsculas e hífens (p.ex., `acme-geospatial.png`)

____
## Etapa 5: Revisão e aprovação
✨ Assim que você enviar seu Pull Request:
1. A equipe do site do QGIS analisará sua submissão
2. Podemos solicitar pequenos ajustes
3. Uma vez aprovada e mesclada, sua organização aparecerá na [página de colaboradores](/community/contributors/)!

____
Obrigado por contribuir para o QGIS! 🎉

{{<content-end >}}
