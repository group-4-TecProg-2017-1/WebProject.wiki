
## Metodologias Ágeis

Para o desenvolvimento deste projeto serão utilizados elementos das metodologias
ágeis Scrum e Extreme Programming. Tendo como base o Scrum e mesclando
com alguns elementos do XP. A seguir os elementos das metodologias são descritos da forma como foram adaptados para este projeto. 

### Scrum
#### O que é Scrum? 
Scrum é um metodologia de desenvolvimento que se encaixa com métodos ágeis. Surgiu um 1986 com Takeuchi e Nonaka na área de gerenciamento de projetos em uma empresa de fabricação de automóveis
(<a href="https://pt.wikipedia.org/wiki/Scrum_(desenvolvimento_de_software)#Hist.C3.B3ria">Scrum (Desenvolvimento de software</a>). 
Esta metodologia continua sendo usada nos dias de hoje e se adequa bem aos times pequenos que procuram ser autogerenciáveis.
Com o intuito de ter times organizados que produzam constantemente de maneira eficiente e que estejam prontos para lidar com problemas que surgam ao decorrer do projeto escolheu-se aplicar o Scrum que tenta resolver os problemas citados anteriormente
(<a href="http://scrummethodology.com/">MetodologiaScrum </a>).
O time está focado em colaborar para que se tenha sempre um software funcional. Apesar de todos estarem programando decidiu-se mais dois papéis que serão citados logo abaixo, além de explicar o que cada papel irá fazer.

#### Papéis
- **Product Owner**.
Responsável por verificar se o que está em desenvolvimento está de acordo com os requisitos levantados e se a solução em desenvolvimento atende às expectativas dos interessados no projeto. Gerenciar o backlog e validar histórias de usuário. Este é o responsável por definir os critérios de aceitação de cada sprint e também é a pessoa que deve ser procurada para tirar dúvidas sobre o que é que o cliente espera que seja desenvolvido, para que não haja conflito e não conformidades.
- **Scrum Master**.
Responsável por garantir que a metodologia esteja sendo seguida pelo time de desenvolvimento. Acompanhar métricas da equipe, identificar e remover obstáculos. Controlar as reuniões. Também participa do time de desenvolvimento. Deve ser trocado a cada semana e tem o papel de conversar com os desenvolvedores para motivá-los a programar e manter uma continuidade regular de commits.
- **Development Team**.
Equipe que desenvolve as funcionalidades e testes das mesmas. Responsável por garantir a qualidade do código, aplicando as técnicas de programação e praticar a integração contínua. 

#### Eventos
- **Planejamento da Sprint**.
Reunião onde são discutidos aspectos gerais da sprint como priorização do backlog, duplas de pareamento e critérios de aceitação definido pelo PO. 
- **Execução da Sprint**.
O próprio desenvolvimento no prazo de 1 semana, onde as atividades de produção realmente ocorrem e a funcionalidade planejada é convertida para funcionamento real que possa ser integrado ao produto existente.
- **Reuniões Diárias**.
Pequenas reuniões em pé, onde cada desenvolvedor dá um feedback para a equipe sobre seu trabalho realizado no dia anterior e o planejado para fazer no dia atual e seguinte.
- **Revisão da Sprint**.
Evento onde o PO, Scrum Master, time de desenvolvimento e até os stakeholders se reunem para ver o incremento de produto gerado e se o que foi implementado realmente atende às expectativas do produto. Caso não tenha atendido, as medidas também são tomadas.    
- **Retrospectiva da Sprint**.
Na retrospectiva são levantados os pontos positivos e negativos da sprint além do pontos a melhorar para a próxima sprint. 

#### Artefatos
Os artefatos que serão citados abaixo servirão para dar uma visão ao time do que falta ser implementado e designar desenvolvedores a cada uma das novas funcionalidades.  

- **Product Backlog**.
Conjunto das histórias de usuário de todo o projeto, incluindo possíveis novas histórias oriundas das sprints.
- **Sprint Backlog**.
Histórias de usuário selecionadas do Product Backlog para desenvolvimento na sprint.

### Extreme Programming(XP)

#### O que é XP?  
É uma metologia de desenvolvimento ágil que foi criada nos Estados Unidos no final da década de 90 e continua fazendo sucesso em diversos países nos dias de hoje. O resultado de seu sucesso é devido ao fato de conseguir com menos tempo e com um custo menor melhorar a qualidade de sistemas 
(<a href="http://www.desenvolvimentoagil.com.br/xp/">Extreme Programming (XP)</a>).
Pensando a respeito de equipes e códigos bem organizados e manutenções menos complexas decidiu-se utilizar algumas boas práticas do XP para alcançar os objetivos citados anteriormente. Foram adotadas as seguintes práticas do XP:

- **Programação em Par**.
Dois desenvolvedores trabalham juntos num mesmo código e diante do mesmo computador. O objetivo é disseminar o conhecimento, principalmente o tácito, sobre as tecnologias e diminuir a ocorrência de falhas utilizando a técnica de verificação. Os pares são redefinidos a cada sprint. 
- **Refatoração**.
Nesse projeto a refatoração é feita de maneira contínua, ao encontrar um trecho de código que precise ser refatorado o desenvolvedor tem autonomia para fazê-lo no mesmo momento. Lembrando que devem ser aplicadas as técnicas de programação.
- **Integração Contínua**.
Os pares devem integrar seus códigos ao sistema frequentemente para que eventuais falhas sejam descobertas e tratadas o mais rápido possível.
- **Código Coletivo**.
Os desenvolvedores têm acesso a todo código e podem mudar o que julgarem necessário independente de autorização, mas só deve ser mantido o que está de acordo com a folha de estilo que foi definida.
- **Código Padronizado**.
Os padrões de codificação deste projeto estão na folha de estilo do mesmo. 

## Ferramentas adicionais
Para auxílio no desenvolvimento e gerenciamento da equipe utilizaremos também as
seguintes ferramentas:
- **Burndown Chart**. Usado para gerar feedback do andamento do projeto, mostrando um gráfico das funcionalidades que estão planejadas de acordo com o tempo planejado.
- **Quadro Kanban**. Para gerenciar o andamento das atividades dentro das sprints.
- **Quadro de Conhecimento**. Usado para ter um feedback de como está evoluindo o conhecimento da equipe e para planejar pareamentos posteriores.
- **Quadro de Disponibilidade**. Para definir as datas e horários das reuniões e auxiliar na definição dos pares.
- **Poker planning**. Usamos para priorizar as histórias de usuário no planejamento da sprint.

