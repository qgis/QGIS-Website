---
Reviewed: 4 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Guia de instalação
type: page

---
{{<content-start >}}
# Instaladores QGIS
O QGIS está disponível para Windows, macOS, Linux, FreeBSD, OpenBSD, Android e iOS.

![Ícones dos Sistemas Operacionais](img/icons.png)

Recomendamos a instalação dos pacotes de Lançamento de Longa Duração (LTR), uma vez que nossas versões LTR passam por testes mais rigorosos antes do lançamento e recebem atualizações de correção de bugs por pelo menos um ano.

Consulte também [a página principal de instaladores]({{< ref "download" >}}).

Para avaliar o próximo lançamento e permitir que não desenvolvedores apoiem o desenvolvimento, também fornecemos pacotes de teste (observe o [aviso](#warning)).

Na fase de congelamento de feições que antecede um lançamento (consulte o [Cronograma de lançamento]({{< ref "roadmap#release-schedule" >}})), esses pacotes são efetivamente **pré-lançamentos, que exortamos fortemente os usuários a testarem**.
# Windows
Existem duas opções para instalação no Windows:
## Instaladores offline (autônomos)
Os instaladores autônomos (offline) incluem tudo o que o QGIS precisa em um único download. Uma vez que você possua o instalador, nenhuma conexão com a internet é necessária para concluir a instalação. Quando um novo lançamento estiver disponível, você precisará baixar o instalador completo novamente para fazer a atualização. Para iniciantes, o instalador autônomo é provavelmente a maneira mais fácil de instalar o QGIS:
| Lançamento | Versão | Pacote | Alternativa |
| --- | --- | --- | --- |
| Último lançamento | {{< param "release" >}} {{< param "codename" >}} {{< param "releasenote" >}} | [Instalador]({{< param "lr_msi" >}}) [Soma de verificação]({{< param "lr_sha" >}}) | [Torrent]({{< param "lr_msi_torrent" >}}) [Magnet]({{< param "lr_msi_magnet" >}}) [Metalink]({{< param "lr_msi_meta4" >}}) |
| Versão Longo Prazo | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | [Instalador]({{< param "ltr_msi">}}) [Soma de verificação]({{< param "ltr_sha">}}) | [Torrent]({{< param "ltr_msi_torrent" >}}) [Magnet]({{< param "ltr_msi_magnet" >}}) [Metalink]({{< param "ltr_msi_meta4" >}}) |
| Desenvolvimento | {{< param "devversion" >}} master | [Capturas de tela semanais]({{< param "weekly_msi">}}) | – |

Devido ao seu tamanho extensivo, as grades de projeção opcionais foram excluídas do instalador padrão. O QGIS identificará em tempo de execução quando as grades forem necessárias para a reprojeção e solicitará o download manual.

Para ambientes onde isso não for possível ou conveniente, ainda existem instaladores autônomos que incluem as grades. A partir da versão 4.0.1, o instalador regular tem 0,5 GiB, enquanto o instalador que inclui todas as grades tem 1,2 GiB.
| Lançamento | Versão | Pacote | Alternativa |
| --- | --- | --- | --- |
| Último lançamento | {{< param "release" >}} {{< param "codename" >}} {{< param "releasenote" >}} | [Instalador]({{< param "lr_grids_msi" >}}) [Soma de verificação]({{< param "lr_grids_sha" >}}) | [Torrent]({{< param "lr_grids_msi_torrent" >}}) [Magnet]({{< param "lr_grids_msi_magnet" >}}) [Metalink]({{< param "lr_grids_msi_meta4" >}}) |
| Versão Longo Prazo | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | [Instalador]({{< param "ltr_grids_msi">}}) [Soma de verificação]({{< param "ltr_grids_sha">}}) | [Torrent]({{< param "ltr_grids_msi_torrent" >}}) [Magnet]({{< param "ltr_grids_msi_magnet" >}}) [Metalink]({{< param "ltr_grids_msi_meta4" >}}) |

Também é possível adicionar as grades posteriormente usando a ferramenta incluída "OSGeo4W Setup" para instalar o pacote `proj-data`. Ou usando a ferramenta de linha de comando também incluída [projsync](https://proj.org/en/stable/apps/projsync.html) para baixar grades para uma determinada área.

As capturas de tela semanais do pacote noturno qgis-dev do OSGeo4W são destinadas a usuários que não podem usar o OSGeo4W (veja abaixo) por algum motivo ou que simplesmente preferem instaladores autônomos. Na fase de congelamento de feições, estes também funcionam como instaladores de **candidatos a lançamento**.
## Instalador online (OSGeo4W)
Usuários mais avançados do QGIS devem usar os pacotes do OSGeo4W. Este instalador torna possível instalar várias versões do QGIS em paralelo e também realizar atualizações muito mais eficientes, uma vez que apenas os componentes modificados são baixados e instalados a cada novo lançamento.

O repositório OSGeo4W contém uma grande quantidade de software de projetos da OSGeo. O QGIS e todas as suas dependências estão incluídos, juntamente com o Python, o GRASS, o GDAL, entre outros. O instalador é capaz de instalar a partir da internet ou simplesmente baixar todos os pacotes necessários antecipadamente. Os arquivos baixados são mantidos em um diretório local para instalações futuras e também podem ser usados para instalações offline.

As etapas de instalação são:
- Baixe o [Instalador do OSGeo4W](https://download.osgeo.org/osgeo4w/v2/osgeo4w-setup.exe) e execute-o.
- Escolha _Instalação Expressa_ e selecione _QGIS_ para instalar o _último lançamento_ e/ou _QGIS LTR_ para instalar a _versão de longo prazo_.

Alternativamente, em vez de realizar a instalação _Expressa_, você pode usar a _Instalação Avançada_, navegar até a seção _Desktop_ e escolher um ou mais dos seguintes pacotes:
| Lançamento | Versão | Pacote | Descrição |
| --- | --- | --- | --- |
| Último lançamento | {{< param "release" >}} {{< param "codename" >}} {{< param "releasenote" >}} | qgis | Lançamento |
|  |  | qgis-rel-dev [[1]](#id1) | Build noturno do próximo ponto de versão |
| Versão Longo Prazo | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | qgis-ltr | Lançamento |
|  |  | qgis-ltr-dev [[1]](#id1) | Build noturno do próximo lançamento de ponto de longo prazo (Qt5) |
| Desenvolvimento | {{< param "devversion" >}} master | qgis-dev [[1]](#id1) | Build noturno da versão de desenvolvimento[[2]](#id2) |

{{< footnote "1" >}} Os builds noturnos são builds de depuração (incluindo saída de depuração que pode ser usada por desenvolvedores para entender melhor os problemas com o build).

{{< footnote "2" >}} O 4.0 marca a transição para o Qt6. Versões anteriores do QGIS eram experimentais com o Qt6. A partir da versão 4.0, apenas o Qt6 é suportado.

Os pacotes listados na tabela acima instalam apenas as dependências necessárias para executar o QGIS. Correspondendo a esses pacotes, existem também metapacotes com o sufixo `-full-free` e `-full`. O `-full-free` contém dependências opcionais adicionais que alguns complementos populares (não incluídos na instalação padrão do QGIS) usam. O `-full` inclui tudo do `-full-free` e também adiciona extensões proprietárias como drivers Oracle, ECW e MrSID.

As instalações expressas referem-se à variante `-full` correspondente e os instaladores autônomos também são feitos a partir desses conjuntos de pacotes do OSGeo4W.

As variantes `-full-grids` incluem as grades de projeção opcionais (ou seja, `-full` mais o pacote `proj-data`). As versões autônomas volumosas são baseadas nestas.

Antes de instalar qualquer um dos builds noturnos, observe os [avisos](#warning) abaixo.
# Linux
A maioria das distribuições Linux divide o QGIS em vários pacotes; você provavelmente precisará de `qgis` e `qgis-python` (para executar complementos). Pacotes como `qgis-grass` (ou `qgis-plugin-grass`) e `qgis-server` podem ser instalados quando você precisar deles.

Abaixo você encontrará instruções específicas por distribuição. Para a maioria das distribuições, há instruções para instalar o QGIS estável e instruções para instalar um build de teste de ponta do QGIS (observe o [aviso](#warning)).
## Debian / Ubuntu
### Começo rápido
{{<rich-box-start icon="💁" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Nota
Na seção seguinte a esta, você encontrará TODAS as opções possíveis para instalar diferentes versões do QGIS em diferentes versões do Debian/Ubuntu. Se você tiver problemas, verifique se sua distribuição ainda é suportada, pois os repositórios também contêm distribuições mais antigas **não suportadas** com a última versão do QGIS que era suportada. Esteja ciente de que estas podem ter deixado de funcionar entretanto.

{{<rich-content-end >}}

{{<rich-box-end >}}

Simplesmente instale o QGIS estável mais recente ({{< param "version" >}}.x {{< param "codename" >}}) no seu Debian ou Ubuntu sem precisar editar arquivos de configuração.

{{<rich-box-start icon="🌀" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Nota
Embora você veja ‘Debian’ em alguns lugares, isso também funciona para o ‘Ubuntu’, já que um é na verdade um link simbólico para o outro em nosso servidor.

{{<rich-content-end >}}

{{<rich-box-end >}}

Primeiro, instale algumas ferramentas que você precisará para estas instruções:
```
sudo apt install gnupg software-properties-common
```
Agora instale a Chave de Assinatura do QGIS, para que o software do QGIS proveniente do repositório do QGIS seja considerado confiável e instalado:
```
sudo mkdir -m755 -p /etc/apt/keyrings  # not needed since apt version 2.4.0 like Debian 12 and Ubuntu 22 or newer
sudo wget -O /etc/apt/keyrings/qgis-archive-keyring.gpg https://download.qgis.org/downloads/qgis-archive-keyring.gpg
```
Adicione o repositório do QGIS para o QGIS estável mais recente ({{< param "version" >}}.x {{< param "codename" >}}) em `/etc/apt/sources.list.d/qgis.sources`. Abra o arquivo em um editor de texto (p.ex. `sudo editor /etc/apt/sources.list.d/qgis.sources`) e cole o seguinte conteúdo (substitua `your-distributions-codename` pelo codinome real da sua distribuição, veja [Codinomes disponíveis](#available-codenames)):
```
Types: deb deb-src
URIs: https://qgis.org/debian
Suites: your-distributions-codename
Architectures: amd64
Components: main
Signed-By: /etc/apt/keyrings/qgis-archive-keyring.gpg
```
{{<rich-box-start icon="💬" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Nota
`Suites` nas linhas acima depende da sua distribuição. `lsb_release -cs` mostrará o nome da sua distribuição.

Em algumas distribuições (como o Linux Mint), `. /etc/os-release; echo "$UBUNTU_CODENAME"` mostrará o nome correto da distribuição.

Veja [Codinomes disponíveis](#available-codenames).

{{<rich-content-end >}}

{{<rich-box-end >}}

Salve e feche o arquivo, depois atualize as informações do seu repositório:
```
sudo apt update
```
Para instalar o QGIS, execute:
```
sudo apt install qgis qgis-plugin-grass
```
{{<rich-box-start icon="✍️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Nota
Adicione `qgis-server` à linha acima se você também quiser instalar o QGIS Server

{{<rich-content-end >}}

{{<rich-box-end >}}
### Repositórios
Os repositórios de software padrão do Debian e Ubuntu geralmente contêm versões mais antigas do QGIS.

Para ter versões mais recentes, você precisa adicionar repositórios de software alternativos, adicionando uma das linhas `deb` abaixo ao seu arquivo `/etc/apt/sources.list.d/qgis.sources`.

Nosso repositório principal contém múltiplas linhas de pacotes para diversas versões do **Debian e Ubuntu** com base nas dependências que cada distribuição fornece.

Para o Ubuntu, também costumávamos ter pacotes extras em um repositório separado baseados em [ubuntugis](https://launchpad.net/~ubuntugis), que continham versões mais atualizadas de outros pacotes SIG do que o próprio Ubuntu para versões LTS. Se você quiser esses pacotes, também precisará incluir o ppa ubuntugis-unstable no seu arquivo /etc/apt/sources.list.d/qgis.list (consulte a [documentação do ubuntugis](https://trac.osgeo.org/ubuntugis/wiki/UbuntuGISRepository)).

{{<rich-box-start icon="💁" layoutClass="tips" mode="html" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Nota
Os pacotes de lançamento são produzidos apenas uma vez, pouco tempo após o lançamento de uma nova versão. Como versões instáveis e ainda não lançadas do Debian (testing) e o ubuntugis-unstable podem sofrer alterações em bibliotecas, cedo ou tarde os pacotes podem deixar de funcionar para esses alvos, à medida que o desenvolvimento no Debian, Ubuntu ou ubuntugis-unstable avança e seus pacotes usados como dependências no QGIS sofrem alterações. Nesse caso, você pode:
- mover para uma versão debian estável e usar os pacotes liberados para ela,
- aguardar pelo próximo lançamento de ponto (previsto para {{< param "nextpointreleasedate" >}}), que ocorre mensalmente e incluirá as dependências atualizadas,
- alternar para um repositório noturno (disponível para as **duas** ramificações de lançamento e master) cujos pacotes são recompilados regularmente e também incorporarão as dependências atualizadas automaticamente ou
- compilar o seu próprio conjunto de pacotes (consulte [build-debian-packages](https://github.com/qgis/QGIS/blob/master/INSTALL.md#310-building-debian-packages)).

{{<rich-content-end >}}

{{<rich-box-end >}}

Linhas dos pacotes:
| Lançamento | Versão | Descrição | Repositório |
| --- | --- | --- | --- |
| Último lançamento | {{< param "version" >}}.x {{< param "codename" >}} {{< param "releasenote">}} | Lançamento para **Debian e Ubuntu** | https://qgis.org/debian <br> https://qgis.org/ubuntu |
|  |  | Lançamento com dependências ubuntugis-instável | https://qgis.org/ubuntugis |
|  |  | Contrução noturna do próximo ponto de versão para Debian e Ubuntu | https://qgis.org/debian-nightly-release <br> https://qgis.org/ubuntu-nightly-release |
|  |  | Construção noturna do próximo ponto de lançamento com dependências ubuntugis-instáveis | https://qgis.org/ubuntugis-nightly-release |
| Repositório Lançamento de Longa Duração | {{< param "ltrversion" >}}.x {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | Lançamento para **Debian e Ubuntu** | https://qgis.org/debian-ltr https://qgis.org/ubuntu-ltr |
|  |  | Lançamento com dependências ubuntugis-instável | https://qgis.org/ubuntugis-ltr |
|  |  | Contrução noturna do próximo ponto de versão para Debian e Ubuntu | https://qgis.org/debian-nightly-ltr <br> https://qgis.org/ubuntu-nightly-ltr |
|  |  | Construção noturna do próximo ponto de lançamento com dependências ubuntugis-instáveis | https://qgis.org/ubuntugis-nightly-ltr |
| Versão de Desenvolvimento | {{< param "devversion" >}} master | Build noturno para **Debian e Ubuntu** [[2]](#id2) | https://qgis.org/debian-nightly <br> https://qgis.org/ubuntu-nightly |
|  |  | Build noturno com dependências do ubuntugis-unstable [[2]](#id2) | https://qgis.org/ubuntugis-nightly |

{{< footnote "2" >}} Versões noturnas são builds de depuração (incluindo saída de depuração)

<small>
Próximo lançamento de ponto: {{< param "nextpointreleasedate" >}}

Próximo lançamento: {{< param "nextreleasedate" >}}

(Para mais datas, consulte o Cronograma de Lançamentos no [Roteiro (Road Map)]({{< ref "resources/roadmap" >}})) </small>
#### Versões de distribuição suportadas:{#available-codenames }
| Distribuição | Versão | Nome do código | Apenas LTR[[1]](#id1) | ubuntugis[[2]](#id2) |
| --- | --- | --- | --- | --- |
| Debian | 12.x (oldstable) | bookworm | sim |  |
|  | 13.x (stable) | trixie[[3]](#id3) |  |  |
|  | instável | sid |  |  |
| Ubuntu | 26.04 (LTS) | resolute[[5]](#id5) |  |  |
|  | 25.10 | questing[[4]](#id4) |  |  |
|  | 25.04 | plucky[[3]](#id3) |  |  |
|  | 24.04 (LTS) | noble | sim | sim |
|  | 22.04 (LTS) | jammy | sim | sim |

{{< footnote "1" >}} dependências disponíveis no Debian/Ubuntu não preparadas para o QGIS 4 (Qt6 ou pacote dependente, Python ou SIP muito antigos)

{{< footnote "2" >}} builds baseados em dependências do ubuntugis

{{< footnote "3" >}} a partir de 3.40.8/3.44.0

{{< footnote "4" >}} a partir de 3.40.11/3.44.3

{{< footnote "5" >}} a partir de 4.0.1/3.44.9

Para usar o arquivo do QGIS, você deve primeiro adicionar a chave pública do repositório do arquivo:
```
wget https://download.qgis.org/downloads/qgis-archive-keyring.gpg
gpg --no-default-keyring --keyring ./qgis-archive-keyring.gpg --list-keys
```
Deve gerar a saída:
```
./qgis-archive-keyring.gpg
--------------------------
pub   rsa4096 2022-08-08 [SCEA] [expires: 2027-08-08]
      2D7E3441A707FDB3E7059441D155B8E6A419C5BE
uid           [ unknown] QGIS Archive Automatic Signing Key (2022-2027) <qgis-developer@lists.osgeo.org>
```
Após verificar a saída, você pode instalar a chave com:
```
sudo mkdir -m755 -p /etc/apt/keyrings  # not needed since apt version 2.4.0 like Debian 12 and Ubuntu 22 or newer
sudo cp qgis-archive-keyring.gpg /etc/apt/keyrings/qgis-archive-keyring.gpg
```
Alternativamente, você pode baixar a chave diretamente sem verificação manual:
```
sudo mkdir -m755 -p /etc/apt/keyrings  # not needed since apt version 2.4.0 like Debian 12 and Ubuntu 22 or newer
sudo wget -O /etc/apt/keyrings/qgis-archive-keyring.gpg https://download.qgis.org/downloads/qgis-archive-keyring.gpg
```
Com o chaveiro (keyring) configurado, você pode adicionar o repositório. Crie ou abra para edição o arquivo `/etc/apt/sources.list.d/qgis.sources` (p.ex. `sudo editor /etc/apt/sources.list.d/qgis.sources`) e adicione o seguinte conteúdo (substitua `*repository*` e `*codename*` pelos valores da tabela acima):
```
Types: deb deb-src
URIs: *repository*
Suites: *codename*
Architectures: amd64
Components: main
Signed-By: /etc/apt/keyrings/qgis-archive-keyring.gpg
```
Exemplo para o Lançamento de Longa Duração (LTR) mais recente para o Ubuntu 22.04 Jammy:
```
Types: deb deb-src
URIs: https://qgis.org/ubuntu-ltr
Suites: jammy
Architectures: amd64
Components: main
Signed-By: /etc/apt/keyrings/qgis-archive-keyring.gpg
```
Depois disso, digite os comandos abaixo para instalar o QGIS:
```
sudo apt update
sudo apt install qgis qgis-plugin-grass
```
Caso queira instalar o QGIS Server, digite:
```
sudo apt update
sudo apt install qgis-server --no-install-recommends --no-install-suggests
# if you want to install server Python plugins
apt install python3-qgis
```
{{<rich-box-start icon="💁" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Nota
Por favor, remova todos pacotes do QGIS e GRASS que possa ter instalado a partir de outros repositórios antes de efetuar a atualização.

{{<rich-content-end >}}

{{<rich-box-end >}}
## Flatpak
{{<rich-box-start icon="💡" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Nota
O Flatpak é um formato de pacote universal para todas as distribuições Linux. Os pacotes são isolados do sistema, o que pode trazer benefícios de segurança e estabilidade. Por exemplo, você pode usar a versão mais recente do QGIS em uma distribuição estável.

Os Flatpaks são instalados para todos os usuários por padrão, mas também podem ser instalados para um único usuário usando o argumento `--user`.

Apenas usuários com permissão `sudo` podem alterar aplicativos e repositórios Flatpak em todo o sistema, mas todos os usuários podem atualizá-los. Isso pode ser útil em máquinas gerenciadas.

{{<rich-content-end >}}

{{<rich-box-end >}}

Há um Flatpak mantido pela comunidade Flathub apenas para o QGIS Estável.

Para notas gerais de instalação, consulte [o site do Flathub](https://flatpak.org/setup).

[Aqui você pode encontrar o QGIS no Flathub](https://flathub.org/apps/details/org.qgis.qgis).

Para instalar:
```
flatpak install flathub org.qgis.qgis
```
Será solicitado que você escolha a versão do QGIS que deseja usar.

O aplicativo deve aparecer no seu inicializador de aplicativos; alternativamente, use este comando:
```
flatpak run org.qgis.qgis
```
Para atualizar seus aplicativos Flatpak, incluindo o QGIS:
```
flatpak update
```
Em certas distribuições, você também pode precisar instalar os pacotes `xdg-desktop-portal`, junto com `xdg-desktop-portal-gtk`, `xdg-desktop-portal-kde` ou `xdg-desktop-portal-cosmic` para que as caixas de diálogo de arquivo apareçam.

Consulte os [arquivos do Flathub aqui](https://github.com/flathub/org.qgis.qgis) e [relate problemas aqui](https://github.com/flathub/org.qgis.qgis/issues).
### Mostrar versão de execução
Se você precisar das seguintes adições, convém saber qual ambiente de execução o QGIS está usando:
```
flatpak info org.qgis.qgis --show-runtime
```
### Suporte a extensões
Se você precisar instalar módulos Python adicionais porque eles são necessários para um complemento, você pode instalar o módulo com (aqui instalando o módulo `scipy`):
```
flatpak run --devel --command=pip3 org.qgis.qgis install scipy --user

# NOTE: you will likely get an error like: "error: runtime/org.kde.Sdk/x86_64/VERSION not installed" then also do:
flatpak install runtime/org.kde.Sdk/x86_64/VERSION
```
### Renderização HTML
Se você quiser usar HTML, por exemplo em layouts de mapa, o `QtWebkit` é necessário. Você pode instalá-lo a partir da interface de linha de comando do flatpak
```
flatpak install app/io.qt.qtwebkit.BaseApp/x86_64/VERSION
# ⚠️ WARNING: This is considered insecure and is therefore not provided by default.
```
## Fedora
{{<rich-box-start icon="🙋‍♂️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Nota
Não é uma prática comum instalar aplicativos de cliente e servidor na mesma máquina.

{{<rich-content-end >}}

{{<rich-box-end >}}

Obtenha pacotes para variantes do Fedora usando o `dnf` digitando:
```
sudo dnf install qgis python3-qgis qgis-grass qgis-server
```
Se você estiver no **Fedora Atomic Desktops**, você tem 3 opções:
1. Instalar o Flatpak

O Flatpak é a maneira recomendada de instalar pacotes no Fedora Atomic Desktops, [pule para as instruções](#flatpak).
2. Instalar o QGIS no sistema

Este é o método mais fácil, economiza dados e espaço em disco, mas desacelerará um pouco as atualizações do sistema
```
rpm-ostree install qgis python3-qgis qgis-grass qgis-server
```
3. Instalar em um toolbox ou distrobox

Siga as [instruções](#distrobox--toolbx) do `toolbx` e do `distrobox`.

O Fedora alterna entre o lançamento atual do QGIS e os lançamentos LTR. A ramificação instável "Rawhide" fornecerá versões do QGIS mais novas, mas possivelmente com erros.
| Distribuição | Versão | Versão do QGIS |
| --- | --- | --- |
| Fedora | 40 | {{< param "ltrversion" >}}.x {{< param "ltrcodename" >}} {{< param "ltrnote" >}} |
|  | 41 | {{< param "ltrversion" >}}.x {{< param "ltrcodename" >}} {{< param "ltrnote">}} |
|  | 42 | {{< param "version" >}}.x {{< param "codename" >}} {{< param "releasenote">}} |

Informações de versão sempre atualizadas:
- [QGIS](https://packages.fedoraproject.org/pkgs/qgis/qgis)
- [QGIS-GRASS](https://packages.fedoraproject.org/pkgs/qgis/qgis-grass)

## NixOS
Os pacotes estáveis e LTR mais recentes estão [disponíveis no nixpkgs](https://search.nixos.org/packages?channel=unstable&from=0&size=50&sort=relevance&type=packages&query=qgis). Você também pode executar versões de desenvolvedor na vanguarda com um único comando.
### Instalação básica
**Uso efêmero:**
```
nix-shell -p qgis --command qgis
```
ou
```
nix-shell -p qgis-ltr  --command qgis
```
**Ou adicionado à sua configuração NixOS configuration.nix para que passe a fazer parte da instalação do seu sistema:**

Para a LTR:
```  
  environment.systemPackages = [
    pkgs.qgis-ltr
  ];
```
Para a estável mais recente:
```
environment.systemPackages = [
    pkgs.qgis
  ];
```
### Executando capturas instantâneas de desenvolvedor - Remoto
Você pode executar versões em desenvolvimento do QGIS com um único comando diretamente do GitHub para qualquer revisão do git (posterior a 9 de julho de 2025) a partir de uma ramificação ou PR. O Nix construirá e executará automaticamente a versão que você referenciar.

Para executar o QGIS a partir do commit atual da ramificação master:
```
nix run github:qgis/QGIS#qgis
```
Para executar uma revisão específica:
```
nix run github:qgis/QGIS/<git revision>#qgis
```
Para executar um Pull Request ou ramificação:
```
nix run github:qgis/QGIS/<git branch>#qgis
```
### Executando capturas instantâneas de desenvolvedor - Local
Se você tiver um checkout do git local do QGIS, poderá executar sua árvore de código-fonte local:
```
nix run .#qgis
```
Você também pode criar um ambiente de desenvolvedor executando o seguinte comando na raiz do diretório de checkout do git do QGIS:
```
nix develop
```
Após executar este comando, você verá instruções adicionais para a construção exibidas no terminal.
### Executando com pacotes python extras:
Devido ao isolamento dos pacotes Nix, você precisa substituir o pacote se quiser que pacotes python extras estejam disponíveis para o QGIS. Por exemplo, para executar o QGIS com as bibliotecas Python numpy, geopandas e rasterio, você pode fazer:

**Uso efêmero:**
```
nix-shell -p \
      'qgis.override { extraPythonPackages = (ps: [ ps.numpy ps.future ps.geopandas ps.rasterio ps.debugpy ]);}' \
      --command "qgis"
```
**Ou adicionado à sua configuração NixOS configuration.nix para que passe a fazer parte da instalação do seu sistema:**
```
{
  config,
  pkgs,
  ...
}: {
  environment.systemPackages = with pkgs; [
    (qgis.override {
      extraPythonPackages = ps:
        with ps; [
          numpy
          geopandas
          rasterio
        ];
    })
    # other packages
  ];
}

```
## SUSE / OpenSUSE
Os pacotes LTR e estáveis mais recentes chamados `qgis` e `qgis-ltr` estão disponíveis nos seguintes repositórios:
| Distribuição | Repositório |
| --- | --- |
| Tumbleweed | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Tumbleweed/ |
| Leap 15.2 | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Leap_15.2/ |
| Leap 15.1 | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Leap_15.1/ |
| Factory ARM | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Factory_ARM/ |
| Factory PowerPC | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Factory_PowerPC/ |
| SLE 15 SP1 Backports | https://download.opensuse.org/repositories/Application:/Geo/SLE_15_SP1_Backports/ |
| SLE 15 SP1 Backports debug | https://download.opensuse.org/repositories/Application:/Geo/SLE_15_SP1_Backports_debug/ |

Todos os pacotes incluem o GRASS e suporte de Python.

Todos os repositórios Geo do openSUSE podem ser encontrados aqui: https://download.opensuse.org/repositories/Application:/Geo/

Instalar o QGIS com este comando:
```
sudo zypper in qgis qgis-plugin-grass 
```
No OpenSUSE microOS, Kalpa, Aeon e outras variantes imutáveis, consulte as [instruções](#distrobox--toolbx) do `distrobox`. A instalação no sistema base é possível, mas não recomendada.
## Mandriva
### QGIS estável
Atual:
```
urpmi qgis-python qgis-grass
```
## Slackware
### QGIS estável
Pacotes em https://slackbuilds.org/result/?search=qgis
## Arch Linux
### QGIS estável
O QGIS estável está disponível no repositório oficial do Arch Linux : https://archlinux.org/packages/extra/x86_64/qgis/

Instalar com:
```
pacman -S qgis
```
### QGIS LTR
O Lançamento de Longa Duração QGIS está disponível em AUR (Repositório para Usuário Arch).

Instalar com yaourt ou outro gerenciador de pacotes que suporte o AUR:
```
yaourt -S qgis-ltr
```
Para bugs ou outros comportamentos, ler comentários aqui : https://aur.archlinux.org/packages/qgis-ltr/
### Versão de testes QGIS
A versão de testes do QGIS está disponível no AUR (Repositório para Usuário Arch).

Instalar com yaourt ou outro gerenciador de pacotes que suporte o AUR:
```
yaourt -S qgis-git
```
Para bugs ou outros comportamentos, ler comentários aqui : https://aur.archlinux.org/packages/qgis-git
## Spack
O Spack é um gerenciador de pacotes agnóstico de distribuição para Linux, desenvolvido no contexto de computação de alto desempenho.

Informações gerais sobre a instalação do Spack: https://github.com/spack/spack

Informações do pacote QGIS no site do Spack: https://packages.spack.io/package.html?name=qgis

Para instalar:
```
spack install qgis
```
o qual compila e instala o QGIS e **todas** as dependências do zero. Depois disso, o QGIS pode ser usado via:
```
spack load qgis
```
Se pacotes adicionais do Python precisarem ser instalados, o uso de um ambiente Spack é recomendado. Por exemplo:
```
spack env create myenv
spack env activate -p myenv
spack add qgis py-lz4
spack install
```
Problemas relacionados ao Spack devem ser relatados em: https://github.com/spack/spack/issues
## Distrobox & Toolbx
Para instalar o QGIS em qualquer sistema Linux, você também pode usar `distrobox` ou `toolbx`. Eles permitem instalar distribuições comuns como Fedora, OpenSUSE ou Ubuntu dentro de um contêiner. Esta pode ser uma versão diferente do seu sistema operacional principal e, portanto, permite que você tenha uma versão mais recente, de teste ou mais estável do QGIS.

{{<rich-box-start icon="🙋‍♀️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Nota
Sistemas baseados no Fedora do OpenSUSE e uBlue pré-instalam o `distrobox`, e o Fedora pré-instala o `toolbx` em suas "Atomic Desktops". O `distrobox` permite fácil integração gráfica; para o `toolbx`, você precisa adicionar um atalho de área de trabalho manualmente. Você pode usar todas as imagens de sistema disponíveis com `distrobox` e `toolbx`, embora o `distrobox` exiba mais opções disponíveis.

{{<rich-content-end >}}

{{<rich-box-end >}}

Para configurar um distrobox, aqui, por exemplo, usando o OpenSUSE Tumbleweed:
```
distrobox-create box -i registry.opensuse.org/opensuse/toolbox:latest

distrobox-enter box
sudo zypper in qgis
distrobox-export --app qgis qgis-plugin-grass
```
Atualizar o QGIS em um distrobox:
```
distrobox upgrade --all
```
Para criar um toolbx:
```
toolbox create box -i registry.fedoraproject.org/fedora-toolbox:rawhide

toolbox enter box
sudo dnf install qgis qgis-grass python3-qgis
```
Atualizar o QGIS em um toolbx:
```
toolbx run -c box sudo dnf update
```
# Mac OS X / macOS
## Pacotes binários (instaladores)
Instaladores oficiais tudo-em-um, assinados e autenticados para macOS podem ser baixados na [página de download do QGIS]({{< ref "download" >}}). Eles são compatíveis com o High Sierra (10.14) e posteriores para dispositivos Intel x64 e Apple silicon (ARM).

Após baixar o QGIS, abra o arquivo DMG. Arraste e solte o aplicativo QGIS na Pasta Aplicativos.
| Lançamento | Versão | Pacote | Alternativa |
| --- | --- | --- | --- |
| Último lançamento | {{< param "release" >}} {{< param "codename" >}} | [Instalador]({{< param "lr_dmg" >}}) [Checksum]({{< param "lr_dmg_sha" >}}) | [Torrent]({{< param "lr_dmg_torrent" >}}) [Magnet]({{< param "lr_dmg_magnet" >}}) [Metalink]({{< param "lr_dmg_meta4" >}}) |
| Versão Longo Prazo | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | [Instalador]({{< param "ltr_dmg" >}}) [Checksum]({{< param "ltr_dmg_sha" >}}) | [Torrent]({{< param "ltr_dmg_torrent" >}}) [Magnet]({{< param "ltr_dmg_magnet" >}}) [Metalink]({{< param "ltr_dmg_meta4" >}}) |

## MacPorts
O sistema de gerenciamento de pacotes [MacPorts](https://www.macports.org) oferece tanto o lançamento mais recente do QGIS 3.x (porta `qgis3`) quanto a versão de suporte de longo prazo (porta `qgis3-ltr`). Isso instalará o QGIS com arquitetura nativa, Intel x64 ou Apple silicon. As principais dependências de software, como GDAL, PDAL e GRASS GIS, geralmente são a versão mais recente disponível.

[A instalação do MacPorts e a atualização](https://guide.macports.org) dele e das _ports_ são feitas com o _Terminal_. No entanto, o QGIS é instalado como um pacote de aplicativo em `/Applications/MacPorts/QGIS3.app`.

Obter informações de uma porta:
```
sudo port info qgis3
```
Instalar a porta, por exemplo com o GRASS GIS:
```
sudo port install qgis3 +grass
```
Atualização:
```
sudo port selfupdate
sudo port upgrade outdated
```
{{<rich-box-start icon="👩‍💻" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Nota
A instalação concorrente do Homebrew e do MacPorts não é compatível e quase certamente levará a conflitos. Se você escolher instalar um dos sistemas de pacotes, precisará desinstalar o outro.

{{<rich-content-end >}}

{{<rich-box-end >}}
## Lançamentos antigos
Versões anteriores do instalador oficial podem ser baixadas em https://qgis.org/downloads/macos/.

Versões anteriores do instalador kyngchaos podem ser baixadas em https://www.kyngchaos.com/software/archive/qgis/. Os instaladores mais antigos suportam o macOS 10.4 Tiger.
# FreeBSD
## QGIS estável
Para instalar o QGIS a partir de pacotes binários, digite
```
pkg install qgis
```
Ou para personalizar as opções de compilação, você pode construí-lo a partir das portas do FreeBSD
```
cd /usr/ports/graphics/qgis
make install clean
```
## QGIS LTR
Para instalar o QGIS a partir de pacotes binários, digite
```
pkg install qgis-ltr
```
Ou para personalizar as opções de compilação, você pode construí-lo a partir das portas do FreeBSD
```
cd /usr/ports/graphics/qgis-ltr
make install clean
```
# OpenBSD
QGIS Estável

Para instalar o QGIS a partir de um pacote de terceiros
```
pkg_add qgis
```
Ver:
- https://openbsd.app/?search=qgis for -stable OpenBSD
- https://openbsd.app/?search=qgis&current=on for -current OpenBSD

# Imagens de repositório
Imagens de contêiner JupyterLab QGIS experimentais (aceleradas por GPU) e de múltiplas arquiteturas.
- Sistemas/arquiteturas (`os/arch`) atuais: `linux/amd64`, `linux/arm64/v8`
  - Executar na série Apple M usando o [Docker Desktop](https://www.docker.com/products/docker-desktop/)
  - ou usando o [Podman Desktop](https://podman-desktop.io) (modo sem root).
- Imagens base: [Debian](https://hub.docker.com/_/debian) e [Ubuntu](https://hub.docker.com/_/ubuntu)
  - As imagens aceleradas por GPU são baseadas em [CUDA](https://hub.docker.com/r/nvidia/cuda) (Ubuntu).
- [TurboVNC](https://turbovnc.org): Versão VNC de alta velocidade
  - Apenas Python – sem [Conda](https://github.com/conda/conda) / [Mamba](https://github.com/mamba-org/mamba)
- Apenas Python – sem [Conda](https://github.com/conda/conda) / [Mamba](https://github.com/mamba-org/mamba)

{{<rich-box-start icon="🧑‍💻" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Nota
As imagens de contêiner JupyterLab QGIS `linux/arm64/v8` são conhecidas por sofrerem interrupções aleatórias na série Apple M.

Para mais informações, consulte <https://github.com/b-data/jupyterlab-qgis-docker-stack>.

{{<rich-content-end >}}

{{<rich-box-end >}}

Para mais informações, consulte <https://github.com/b-data/jupyterlab-qgis-docker-stack>.
## QGIS estável
Para executar o contêiner acelerado por GPU com a versão estável mais recente do QGIS, execute o comando
```shell
docker run -it --rm \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/qgis/base
```
Para executar o contêiner com a versão LTR mais recente do QGIS, execute o comando
```shell
docker run -it --rm \
  --gpus 'device=all' \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/cuda/qgis/base
```
## QGIS LTR
Para executar o contêiner com a versão LTR mais recente do QGIS, execute o comando
```shell
docker run -it --rm \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/qgis/base:ltr
```
Para executar o contêiner acelerado por GPU com a versão LTR mais recente do QGIS, execute o comando
```shell
docker run -it --rm \
  --gpus 'device=all' \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/cuda/qgis/base:ltr
```
## Versão do QGIS
Para executar um contêiner com uma versão específica do QGIS, execute o comando
```shell
docker run -it --rm \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/qgis/base:MAJOR[.MINOR[.PATCH]]
```
{{<rich-box-start icon="🐳" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Nota
As imagens de contêiner no Quay estão disponíveis para versões do QGIS ≥ 3.40.4.

Para as versões 3.28.4 a 3.40.3 do QGIS, use `glcr.b-data.ch/jupyterlab/qgis/base:MAJOR[.MINOR[.PATCH]]`.

{{<rich-content-end >}}

{{<rich-box-end >}}

Para executar um contêiner acelerado por GPU com uma versão específica do QGIS, execute o comando
```shell
docker run -it --rm \
  --gpus 'device=all' \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/cuda/qgis/base:MAJOR[.MINOR[.PATCH]]
```
{{<rich-box-start icon="🔥" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Nota
As imagens de contêiner aceleradas por GPU no Quay estão disponíveis para versões do QGIS ≥ 3.40.4.

Para versões do QGIS 3.34.0 a 3.40.3, use `glcr.b-data.ch/jupyterlab/cuda/qgis/base:MAJOR[.MINOR[.PATCH]]`.

{{<rich-content-end >}}

{{<rich-box-end >}}
# Aviso de teste QGIS
{{<rich-box-start icon="⚠️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-6" >}}
##### Atenção
Pacotes de teste do QGIS são fornecidos para algumas plataformas, além da versão estável do QGIS. A versão de teste do QGIS contém software não lançado que está atualmente em desenvolvimento. Eles são fornecidos apenas para fins de teste para usuários pioneiros verificarem se os bugs foram resolvidos e se nenhum novo bug foi introduzido. Embora tentemos cuidadosamente evitar falhas, pode acontecer de o software não funcionar a qualquer momento ou causar problemas aos seus dados. Tenha cuidado. Você foi avisado!

{{<rich-content-end >}}

{{<rich-box-end >}}
# Instalando a partir da fonte
Consulte [as notas de instalação para desenvolvedores](https://github.com/qgis/QGIS/blob/master/INSTALL.md) para obter notas sobre como compilar e instalar o QGIS a partir do código-fonte para as diferentes plataformas que oferecemos suporte.

{{<content-end >}}
