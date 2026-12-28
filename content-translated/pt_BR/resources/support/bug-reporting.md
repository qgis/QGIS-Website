---
draft: false
sidebar: true
subtitle: ''
title: Relato de falhas
type: page

---
{{<content-start >}}
# Erros, características e problemas
O QGIS é um projeto movido em sua grande parte por voluntariado, e é o trabalho de um time dedicado de desenvolvedores, documentadores, tradutores e apoiadores. Apesar dos esforços para lançar um QGIS sem erros, ainda podem haver muitos problemas. Se você encontrar algum erro ou gostaria que novas funcionalidades fossem desenvolvidas, por favor, comunique!
## Onde relatar?
Cada parte do Projeto QGIS possui um local dedicado onde problemas (solicitações de feições ou bugs) podem ser relatados, gerenciados e discutidos. Dependendo da área onde você encontrou o problema, a tabela abaixo indica o repositório correto para relatá-lo:
| Lugar em que você encontrou o bug ou para o qual solicita uma feição | Lugar para relatar o problema |
| --- | --- |
| Aplicativos (QGIS Desktop, QGIS Server) | https://github.com/qgis/QGIS/issues |
| QGIS Website (https://qgis.org) | https://github.com/qgis/QGIS-Website/issues |
| Documentação QGIS (https://docs.qgis.org) | https://github.com/qgis/QGIS-Documentation/issues |
| API C++ (https://qgis.org/api) | https://github.com/qgis/QGIS/issues |
| API PyQGIS (https://qgis.org/pyqgis) | https://github.com/qgis/QGIS/issues (for contents) and https://github.com/qgis/pyqgis/issues (for formatting) |
| Website de Complementos do QGIS (https://plugins.qgis.org) | https://github.com/qgis/QGIS-Plugins-Website/issues |
| Website do QGIS Hub (https://hub.qgis.org) | https://github.com/qgis/QGIS-Hub-Website/issues |
| Website do QGIS Planet (https://planet.qgis.org) | https://github.com/qgis/QGIS-Planet-Website/issues |
| Website do Registro de Alterações do QGIS (https://changelog.qgis.org) | https://github.com/kartoza/prj.app/issues |
| Website do Feed do QGIS (https://feed.qgis.org) | https://github.com/qgis/qgis-feed/issues |
| Complementos externos | O repositório do autor definido na descrição do complemento |

Para ajuda e perguntas, entre em contato com as [Listas de discussão]({{< ref "community/organisation/mailinglists" >}}).
## Relatando problemas em aplicativos QGIS
Problemas em aplicativos QGIS (QGIS Desktop e QGIS Server) estão disponíveis no [Github](https://github.com/qgis/QGIS/issues). Para enviar ou comentar um relatório, você precisa se registrar e fazer login.
### Antes de relatar um problema
Antes de abrir um problema, verifique se você está executando as versões atualmente suportadas {{< param "ltrrelease" >}} ou {{< param "release" >}} ou a versão de desenvolvimento {{< param "devversion" >}} (consulte também o [Cronograma de lançamentos]({{< ref "resources/roadmap#release-schedule" >}})) e revise os problemas atualmente abertos para garantir que você não está criando uma duplicata. Se você tiver informações adicionais sobre um problema, poderá adicioná-las ao ticket existente. Complementos de terceiros também podem causar problemas. Se você tiver instalado algum, também deve verificar se o problema ainda é reproduzível sem eles. Por favor, não relate vários bugs não relacionados em um único relatório de bug.

Quando você estiver conectado, o botão `New Issue` estará disponível. Selecione-o e siga as instruções fornecidas lá.

Antes de enviar o relatório, verifique a formatação do seu relato clicando em “Preview”. Evite editar relatórios existentes, a menos que seja para corrigir erros de digitação. É melhor adicionar novos comentários em qualquer outro caso.
#### A criação de um registo de chamadas
Se você sofrer uma interrupção, pode ser útil incluir um rastreamento de pilha (backtrace), pois o bug pode não ser reproduzível em outra máquina.

No Linux, o QGIS tenta automaticamente usar o `gdb` para se conectar ao processo que sofreu interrupção para produzir um rastreamento de pilha. No entanto, algumas distribuições desativam a possibilidade de conectar depuradores a processos em execução. Nesse caso, o `gdb` produz apenas uma mensagem pouco útil como:

QGIS morreu no sinal 11Não foi possível anexar ao processo. Se o seu uid corresponder ao uid do processo de destino, verifique a configuração de /proc/sys/kernel/yama/ptrace_scope ou tente novamente como usuário root. Para mais detalhes, consulte /etc/sysctl.d/10-ptrace.conf ptrace: Operação não permitida. Nenhum thread selecionado Nenhuma pilha. gdb retornou 0 Interrompido (core dumped)

Nesse caso, você deve reativar essa opção definindo `kernel.yama.ptrace_scope` como 0 em `/etc/sysctl.d/10-ptrace.conf` (ou `/etc/sysctl.conf` ou algum outro arquivo em `/etc/sysctl.d/`) e executando `sysctl -p` como root. Quando você reproduzir a interrupção após isso, um rastreamento de pilha será impresso em seu lugar.

Se você não conseguir reproduzir a interrupção, ainda deve haver um despejo de núcleo (core dump) no diretório atual, que pode ser analisado após o término do processo. Ele se chama `core`, embora o nome do arquivo possa incluir um ponto seguido pelo ID do processo em alguns sistemas.

Em algumas distribuições, a criação de despejos de núcleo também é desativada. No caso de você receber apenas `Aborted` em vez de `Aborted (core dumped)` quando a interrupção ocorrer, você precisará executar `ulimit -c unlimited` antes de iniciar o QGIS. Você também pode incluir isso no seu `.profile`, para que esteja sempre ativado quando você fizer login.

Para produzir um rastreamento de pilha a partir do arquivo core, inicie `gdb /path/to/the/qgis/binary core`. O binário geralmente é `/usr/bin/qgis` ou `/usr/bin/qgis.bin` no Debian com o complemento GRASS instalado. No `gdb`, execute `bt` para produzir o rastreamento de pilha.
#### Registo de saída no Windows
A compilação noturna no [OSGeo4W](https://trac.osgeo.org/osgeo4w) (pacote qgis-dev) é gerada com saída de depuração, que você pode visualizar com o [DebugView](https://docs.microsoft.com/en-us/sysinternals/downloads/debugview). Se o problema não for fácil de reproduzir, a saída pode esclarecer onde o QGIS é interrompido.
## Relatando problemas no website ou na documentação do QGIS
O projeto QGIS fornece um [website](https://qgis.org) ativo e uma rica [documentação](https://qgis.org/en/docs/index.html). Apesar de nossos esforços, se você encontrar informações desatualizadas, uma declaração incorreta ou pouco clara, ou sentir falta de informações valiosas, sinta-se à vontade para relatar.

As fontes principais desses documentos são hospedadas e gerenciadas em repositórios do GitHub, portanto, para relatar bugs ou enviar correções (patches), você precisa de uma conta no GitHub e de um login.

Para começar, primeiro [crie uma conta no GitHub](https://github.com/join).

Então, escolha o repositório apropriado:
- https://github.com/qgis/QGIS-Documentation/issues for QGIS documentation
- https://github.com/qgis/QGIS-Website/issues for the web site

Verifique se o problema que você deseja relatar já não foi inserido.

Clique **Novo Erro**, digite um título e uma descrição clara para seu problema.

Quando terminar, clique em **Submit new issue**.

Nota

Um link `Fix me` é fornecido na parte inferior de qualquer página do website para ajudar você a melhorar diretamente esta página e enviar uma solicitação de pull (pull request).

Esta opção está disponível também no rodapé da documentação.
## Relatando problemas de complementos
A maioria dos complementos no QGIS é publicada no [Repositório de Complementos do QGIS](https://plugins.qgis.org/plugins/) oficial. Bugs ou solicitações de recursos (feature requests) relativos a eles **devem** ser abertos em seus respectivos sistemas de rastreamento de bugs:
- Para qualquer complemento disponível no repositório do QGIS, você encontrará nos metadados dele um link para o seu rastreador de bugs. Caso contrário, consulte a documentação do complemento para encontrar o endereço do sistema de rastreamento de bugs relevante ou um desenvolvedor para contato.
  
  Se nenhuma informação estiver disponível, por favor, relate-a na [lista de discussão de desenvolvedores](https://lists.osgeo.org/mailman/listinfo/qgis-developer).
- Para outros complementos, não temos meios de garantir que tais informações sejam fornecidas.

## Enviando um patch para os projetos do QGIS
Além de relatar problemas, você pode ajudar a corrigi-los. A correção de problemas é feita no GitHub por meio de solicitações de pull (pull requests). Você precisa [fazer um fork do repositório](https://help.github.com/articles/working-with-forks/) para o qual deseja contribuir e enviar solicitações de pull em:
- https://github.com/qgis/QGIS for QGIS Desktop or QGIS Server applications
- https://github.com/qgis/QGIS-Website for the web site at https://qgis.org
- https://github.com/qgis/QGIS-Documentation for the documentation available at https://docs.qgis.org

Você pode encontrar algumas diretrizes que ajudarão a incluir facilmente seus patches e solicitações de pull nos projetos do QGIS em [Submitting Pull Requests](https://docs.qgis.org/testing/en/docs/developers_guide/git.html#submitting-pull-requests). E, de forma mais ampla, talvez você precise ler o capítulo [Development Process](https://docs.qgis.org/testing/en/docs/developers_guide/git.html).

{{<content-end >}}
