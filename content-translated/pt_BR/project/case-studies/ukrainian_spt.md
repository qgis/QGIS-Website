---
HasBanner: false
archived: true
date: 2022-12-31
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/ukraine_spt1.png
title: Iniciativa aberta ucraniana de criação de ferramentas para o planeamento espacial
  no ambiente QGIS
type: case-study

---
{{<content-start >}}
# Iniciativa aberta ucraniana de criação de ferramentas para o planeamento espacial no ambiente QGIS
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>31 de dezembro de 2022</span>
</p>

## Introdução
Formada em 2018, a Julie\'s Data é uma agência de consultoria ucraniana que fornece soluções de código aberto para uso público amplo. Focamos principalmente em avaliação ambiental estratégica com SIG, planejamento urbano, criação e ensino de cursos de QGIS e execução do projeto de crowdsourcing descrito abaixo.

Trabalhando com comunidades locais nos últimos anos, a Julie\'s Data formou o conceito de resolver uma matriz específica de problemas de administração pública ditada pela falta de ferramentas modernas de gerenciamento de geodados. Um desses problemas é a falta de dados geoespaciais locais de cadastros de alta qualidade, acessíveis e legais, o que permite que as comunidades apareçam no mapa de investimentos mundiais e lhes permite formar uma competição saudável de propostas para o desenvolvimento sustentável.

Em fevereiro de 2022, dois dias antes da agressão russa em grande escala, o governo ucraniano adotou um decreto definindo a estrutura obrigatória de bases de dados de planejamento espacial - a fonte primária de preenchimento e execução de sistemas cadastrais.

Seguindo sua postura de código aberto, no início de junho, a Julie\'s Data (<https://juliesdata.com/>) lançou uma iniciativa de crowdsourcing com o objetivo de implementar a estrutura mencionada acima com ferramentas de código aberto e convidou a todos para se juntarem ao desenvolvimento de ferramentas aplicadas de SIG para planejamento espacial usando o QGIS.
## Trazendo ferramentas de planejamento espacial à vida
A iniciativa recebeu feedback significativo da comunidade - mais de 100 inscrições daqueles que desejaram participar de várias regiões da Ucrânia, incluindo as regiões de Kherson, Zaporizhzhia, Kharkiv, Chernihiv, Kyiv, Lviv, Ivano-Frankivsk, Poltava e Vinnytsia.

Como resultado, foi formado um grupo de 62 participantes de várias especialidades - arquitetos, geodesistas, agrimensores, cartógrafos, especialistas em SIG, ecologistas, cientistas, representantes do governo local e outros. Os participantes definiram o objetivo de criar ferramentas de planejamento espacial de alta qualidade (SPT por conveniência) com base na estrutura de banco de dados geográficos aprovada, para que todos os interessados possam usá-las livremente e sem custos operacionais desnecessários para resolver suas tarefas - no planejamento urbano profissional, atividade científica, educacional ou pública. Portanto, decidiu-se distribuir futuros SPTs sob os termos da licença CC BY-SA.

Para a implementação do SPT, o QGIS foi escolhido, pois satisfaz os dois principais requisitos dos participantes: primeiro - garantir que cada participante tenha a oportunidade de se juntar ao trabalho sem obstáculos, e o segundo - dar a todos a capacidade de usar o SPT desenvolvido sem barreiras e custos desnecessários. A maioria dos participantes conheceu o QGIS pela primeira vez durante o projeto e começou a usar o QGIS em seu trabalho profissional.

O grupo de iniciativa foi coordenado por seus organizadores, com reuniões regulares onde tarefas, propostas, perguntas e problemas surgidos durante o trabalho foram discutidos. A maior parte da comunicação ocorreu no chat do messenger, onde discussões construtivas foram realizadas entre os participantes em busca da verdade.

O grupo de trabalho implementou com sucesso o banco de dados nos formatos PostgreSQL e GeoPackage e criou formulários para as classes (camadas), incluindo as regras de integridade de dados aprovadas pelos requisitos para o banco de dados geoespacial, que foram configurados no QGIS. A biblioteca de símbolos com a simbologia baseada em regras para cada classe (camadas) foi configurada no arquivo de projeto .qgs. As configurações de estilo de camada para cada camada foram testadas e salvas no banco de dados geoespacial do SPT.

<figure>
<img src="../images/ukraine_spt1.png" class="align-left" alt="ukraine_spt1.png" />
<figcaption><em>An example of the symbol library</em></figcaption>
</figure>

Os desenvolvimentos atuais do grupo de iniciativa foram apresentados em 19 de outubro de 2022, no webinar aberto \"Ferramentas gratuitas para o desenvolvimento de documentação de planejamento urbano. Apresentação da primeira etapa\", que reuniu um amplo público de especialistas e representantes comunitários de toda a Ucrânia.

Durante o webinar, os membros do projeto compartilharam sua experiência não apenas sobre a participação no projeto, mas também sua própria experiência de uso do QGIS e suas primeiras conquistas no desenvolvimento de documentação de planejamento urbano com a ajuda das ferramentas criadas.

<figure>
<img src="../images/ukraine_spt2.png" class="align-left" alt="ukraine_spt2.png" />
<figcaption><em>An example of urban plan created with SPT</em></figcaption>
</figure>

Compreendemos que para a ampla implementação do SIG na governança, a Ucrânia precisa de uma comunidade sólida de código aberto. Então, entre outros participantes, convidamos Anita Grazer, que compartilhou seus pensamentos sobre como as soluções de código aberto são usadas pelos governos locais austríacos e como eles formam uma sociedade sustentável e resistente a desafios.

As opiniões expressas no webinar repercutiram nos ouvintes, como evidenciado por mais de 600 solicitações para a obtenção de um SPT de arquitetos, gestores de terras, representantes de autoridades locais, professores universitários e cientistas. Qualquer pessoa pode obter o SPT atual enviando um formulário web aqui: <https://juliesdata.com/form/zapit-na-otrimannya-bgd-mistobud>. A gravação em vídeo do webinar está disponível no YouTube (<https://youtu.be/ZRX1nI5Tkv0/>).
## Conclusões
Nossa iniciativa continua sua vida e convidamos todos que desejam se juntar a ela. As questões mais importantes para a próxima etapa são as relações entre as classes do banco de dados geoespacial, ferramentas para verificação de regras de topografia, exigidas por lei, e também desenvolver um conjunto mínimo de funcionalidades do SPT para o trabalho efetivo com documentação espacial para as comunidades locais.

Nestes tempos de mudanças drásticas, vemos a fragilidade das sociedades construídas sobre uma infraestrutura de dados centralizada, quando a existência das comunidades depende da vontade dos proprietários da infraestrutura.

Acreditamos que nosso SPT se tornará uma das ferramentas aplicadas para a liberdade de explorar, criar dados espaciais e participar da tomada de decisões políticas.
## Autores
Yuliia Maksymova, candidata a ciências técnicas, assistente no departamento de geoinformática e fotogrametria da KNUBA, cofundadora e especialista em SIG na Julie\'s Data, página do Facebook <https://www.facebook.com/profile.php?id=100006853998055>. e-mail: <office@juliesdata.com>

Oleksii Boiko, especialista em SIG, cofundador da Julie\'s Data, e-mail: <contact@juliesdata.com>.

{{<content-end >}}
