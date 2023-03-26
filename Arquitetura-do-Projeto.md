# Introdução

A **arquitetura de software** define o modo como a aplicação deve ser composta e como os componentes da aplicação se relacionam com elementos externos, bem como seus elementos internos. Regularmente, a escolha da arquitetura de software irá depender das **regras de negócios** ([requisito funcional](https://github.com/OtavioVB/OVB.Demos.Ecommerce/wiki/Arquitetura-do-Projeto#requisitos-funcionais)) do projeto, assim como, irá depender dos **[requisitos não funcionais](https://github.com/OtavioVB/OVB.Demos.Ecommerce/wiki/Arquitetura-do-Projeto#requisitos-n%C3%A3o-funcionais)** a serem atingidos.

## Requisitos Funcionais

Os **requisitos funcionais** são aqueles que especificam o que o sistema deve fazer, ou seja, qual função ele terá de exercer. Geralmente, esses requisitos funcionais são definidos pelas **regras de negócios**, na qual restringem e definem as limitações e as ações de cada funcionalidade da aplicação.

### Quais são requisitos funcionais?

Os requisitos desse projeto estão apresentados, por meio das [issues](https://github.com/OtavioVB/OVB.Demos.Ecommerce/issues), de modo a demonstrar quais funcionalidades devem ser implementadas e/ou refatoradas pelo **desenvolvedor**. A seguir os requisitos funcionais e suas discussões:
- [Criação da Conta de Usuário](https://github.com/OtavioVB/OVB.Demos.Ecommerce/issues/5)

### Problemas relacionado aos requisitos funcionais e o papel do desenvolvedor como questionador

Atualmente, quanto mais próximo das regras de negócios estão as pessoas, mais distantes estão do processo de desenvolvimento do código, assim sendo, diversas vezes, os requisitos funcionais apresentados ao desenvolvedores nem sempre são o mais claro e o suficiente para o processo de desenvolvimento, dito isso, pode-se dizer que é papel do programador, **não supor**, mas perguntar para que as **expectativas sejam alinhadas** e não haja **insuficiência de requisitos**.

## Requisitos Não Funcionais

Quando falamos em **requisitos não funcionais** ou também chamados de **atributos de qualidade**, estamos falando de requisitos que tangem o modo como o sistema fará o **requisito funcional**, em outras palavras, os **requisitos não funcionais** são aqueles que estipulam e rotulam o modo como os **requisitos funcionais** serão colocados em práticas. 

### Disponibilidade

A **disponibilidade** é um requisito funcional destinado a tornar o sistema disponível mesmo a quedas parciais ou interferência na transferência de dados pela rede. Normalmente, quando fala-se em disponibilidade, estamos levando em consideração a necessidade do sistema estar disponível para utilização, mesmo que um serviço externo ou interno esteja indisponível. Conceitos como Retry, Circuit Breaker, Políticas de Resiliências, Balanceamento de Carga, Escalabilidade Horizontal e Vertical, Disaster Recovery, Testes de Unidade, Testes de Integração, Testes de Carga, [Microsserviços](https://github.com/OtavioVB/OVB.Demos.Ecommerce/wiki/Arquitetura-do-Projeto/#arquitetura-microsservi%C3%A7os), estão atrelados a esse requisito não funcional.

### Usabilidade

A **usabilidade** é um requisito funcional destinado a rotular a dificuldade do usuário em conseguir utilizar o sistema em sua totalidade, em outras palavras, ele verifica o quanto o sistema é fácil de usar. Normalmente, tal requisito funcional, está atrelado nas escolhas feito por desenvolvedores Frontend, Design UX/UI, assim como, no alinhamento das relações entre a interface de usuário e o processo de negócios.

### Portabilidade

A **portabilidade** é um requisito funcional destinado a restringir em quais plataformas e sistemas a aplicação terá a capacidade de permanecer ativa e se relacionar com serviços externos. Conceitos como Protocolos de Comunicação, Chamadas de Procedimento Remoto (RPC/gRPC), Ports and Adapters, Back For Frontend e Arquitetura Hexagonal está atrelada a esse requisito não funcional.

# Como escolher o tipo de arquitetura?

Definir o tipo de arquitetura a ser utilizado no projeto é um processo complexo que exige uma capacidade analítica e de experiência muito grande pelo desenvolvedor. Aqui não existe uma resposta válida, primordial para os projetos no geral, para cada caso você terá uma escolha diferente, a depender do contexto e dos fatores preponderantes colocados pela equipe de desenvolvimento e de negócios.

O papel do **arquiteto de software** é conseguir aproveitar e maximizar tudo que a corporação tem de potencial para que de fato o software seja empregado e colocado em produção de uma maneira mais alinhada à cultura da empresa e atual situação a que ela se refere. Normalmente, buscando por conjunturas de ambientes corporativos atuais, podemos observar dois tipos bem segregados:

## Arquitetura de Software perante Startup's

**Startup's** são empresas que estão passando por um processo de desenvolvimento e consolidação das suas regras de negócios, normalmente, centralizam tais processos em algo disruptivo que tenha um retorno alto perto do investimento inicial. Frequentemente, startup's estão associadas a implementação de inovações, seja no âmbito tecnológico ou não.

Dessa forma, a **necessidade de desenvolver e implementar** é primordial e colocado como ponto fundamental durante o desenvolvimento. Vale ressaltar que como **startup's** estão em cenários imprevisíveis em que o custo para manter equipe de desenvolvimento e regra de negócios está centrado em investimento de terceiros e não em um cenário que a própria companhia consegue suprir seus custos, há uma imprescindibilidade tremenda para realizar **entrega rápida de serviços**, assim como, `entregar o necessário com o necessário`.

Assim sendo, conforme pelo contexto exemplificado, o **arquiteto de software** nessas circustâncias, acaba visando a escolha pela arquitetura de acordo com o tempo de entrega das features, bem como o menor custo possível para que isso aconteça. Vale lembrar, que nesses cenários, o desenvolvedor não é menos qualificado que outros por estar em casos como esse. Desenvolvedores com uma boa capacidade analítica e resiliente conseguem se destacar em qualquer formato corporativo, tendo em vista que possuem uma qualificação para entender as necessidades e os problemas a serem resolvidos dentro da startup.

## Arquitetura de Software perante corporações bem consolidadas

**Corporações bem consolidadas** são empresas em que já possuem um grande mercado e precisa continuar potencializando seus recursos, bem como continuar mantendo e atualizando recursos que com o passar do tempo podem se tornar obsoletos. Tais corporações possuem um fluxo de trabalho mais burocrático e com um maior rigor, pois como há a necessidade de manter o nome da empresa e manter a regra de negócios inflada por trás dela, é necessário que os funcionários/desenvolvedores estejam com suas ações bem alinhadas com os objetivos e metas dessas empresas.

Além disso, mudanças mal feitas ou mal implementadas, podem surtir efeitos negativos tanto para essas corporações quanto para a infinidade de usuários que acessam frequentemente seus serviços de software, dessa forma, acrescenta-se mais uma justifica para um processo mais analítico, laboral pelo arquiteto de software que, por sua vez, necessita ter uma consciência quanto as consequências que podem provocar pelas suas ações.

# Tipos de Arquitetura

## Arquitetura Monolítica

A **arquitetura monolítica** é aquela, na qual as regras de negócios e a aplicação de origem permanecerão rodando em um único processo. Desse modo, não necessariamente os serviços/dependências externas precisam estar rodando nesse mesmo processo, mas o ponto central de funcionamento de todo processo de negócio precisa estar centralizado em um único ponto de origem.

![image](https://user-images.githubusercontent.com/101956836/223882714-5fa8f8fc-bf93-4fca-848b-0528bf0cbee4.png)


### Custo

Quando se pensa em arquitetura monolítica, os custos para manter a **aplicação rodando na nuvem é mais baixo**, já que a quantidade de hospedagem dedicadas a aplicação são menores comparada a arquiteturas distríbuidas. Dados retirados da [Azure](https://azure.microsoft.com/pt-br/) em 07/03/2023 mostra que um único serviço de aplicativo para ASP. NET 7 em um servidor Linux possui um custo de US$ 12,41 ou R$ 64,41 para o valor do real nesse dia. No entanto, agora imagine em um cenário em que fossem utilizado três serviços de aplicativos, sendo um apigateway e outros dois serviços de aplicativo, isso tornaria o custo para manter a aplicação muito mais caro, já que exigiria o triplo do custo.

Vale ressaltar, que esse é um exemplo simples, os valores podem ter uma disparidade muito grande quando se tem um sistema contendo serviços de Mensageria, Banco de Dados, Tracing, Métricas e Alertas. É claro que isso se altera de acordo com o plano e a necessidade de uso, mas uma representação simples e direta disso a seguir:

![image](https://user-images.githubusercontent.com/101956836/223580371-20cb45bf-7529-46be-b3e5-b3bea51b6867.png)

### Manutenção

A **manutenção** de arquiteturas monolíticas é relativa, irá depender do contexto em você está inserido e do quanto de habilidade para dividir responsabilidade do código sua equipe possui. Pensando em arquiteturas monolíticas, frequentemente, o código-fonte é armazenado em um único repositório, o que é indiferente. No entanto, em casos de uma grande equipe de implementação a utilização de uma arquitetura engessada com baixa flexibilidade como a monolítica faz com que haja uma maior dificuldade para desenvolvimento de novas features, já que grande parte do código estará centralizado em único lugar e feito de modo que seja possível e otimizado para rodar em único processo.

Vale-se dizer que pensando em casos de uma pequena equipe de 1-10 pessoas a arquitetura monolítica pode ser uma boa escolha, já que o código não se inflará tão facilmente e terá uma quantidade de pessoas suficientes para conduzir implementações no mesmo repositório.

### Consequências em relação ao tempo

A primeiro momento, a **arquitetura monolítica** pode ser uma otimização de tempo, o que se encaixa em casos de [Startup's](https://github.com/OtavioVB/OVB.Demos.Ecommerce/wiki/Arquitetura-do-Projeto#arquitetura-de-software-perante-startups), no entanto, a longo prazo, com a evolução das funcionalidades e a necessidade de manutenção, a centralização do código-fonte em um único repositório, em casos de mudança de fatores que compõe a equipe de desenvolvimento podem provocar retardamento para o entendimento e compreensão do projeto por novos desenvolvedores.

Por outro lado, esse tipo de arquitetura tem uma maior afinidade com os desenvolvedores, o que de certo modo provoca uma potencialização do custo de tempo para desenvolvimento de uma nova funcionalidade, haja vista que não há necessidade de um conhecimento tão aprofundado para casos e casos de inconsistência de tráfego de dados.

## Arquitetura Monolítica Distríbuida

A **arquitetura monolítica distríbuida** é aquela que diversos microsserviços rodam em diferentes processos, no entanto, com o armazenamento de dados e acesso a dados centralizado em um único banco. Desse modo, a regra de negócios estão independentes, no entanto, há uma dependência entre esses processos de negócio com agentes externos como o serviço de armazenamento de dados.

![image](https://user-images.githubusercontent.com/101956836/223882693-28e3d84e-228c-4d9f-849d-fc6dddbb7b1f.png)


## Arquitetura Microsserviços

A **arquitetura em microsserviços** é aquela que seus serviços rodam em diferentes processos, assim como, seus serviços de armazenamento de dados, de modo que cada processo contenha seus próprios dependentes externos (por exemplo, banco de dados) e suas próprias complexidades.

![image](https://user-images.githubusercontent.com/101956836/223883959-e3d854cf-4fe4-486e-b060-e1c239985415.png)

### Custo

Como dito, **arquitetura em microsserviços** por exigir uma dependência externa para cada microsserviço, assim como, um único processo para cada componente da solução, pode-se dizer que essa arquitetura possui um **custo exponencialmente** maior que a arquitetura monolítica. Imagine em um contexto em que eu tenho uma aplicação monolítica com três serviços dentro da aplicação sendo utilizado quatro dependentes externos (Banco de Dados SQL, Open Telemetry, Prometheus, Jaeger) com um custo de US$ 120,00 (dados fictícios), quebrando esse monolítico em microsserviços teríamos três serviços de aplicativos e doze dependentes externos, já que para cada processo terá um dependente externo próprio. Desse modo, triplicando seu custo para US$ 360,00.

### Implementação

No viés de implementação, arquitetura em microsserviços, pormenor, provoca a implementação de diversos padrões de arquiteturas, design patterns e boas práticas para, assim, alcançar a plenitude de funcionamento da aplicação. Embora percebe-se que a implementação é a, princípio de conversa, algo demorado, em que exige a definição de muitas ações e paradigmas de desenvolvimento, a longo prazo, a segmentação dos processos de negócio em pequenos serviços, que se relacionam por serviços centralizadores (como Api Gateway's), pode acarretar no aumento da produtividade quando se tem um número de pessoas considerável desenvolvendo o projeto.

### Flexibilidade

A flexibilidade ascendente provocada pelo uso de microsserviços é um ponto a ser pensado, pois, como dito, o fato dos processos serem divididos em pequenos serviços fazem com que a capacidade do sistema em se modificar, pensando em processos de implementação de uma nova funcionalidade, é maior. Módulos do sistema que já foram implementados não precisam conhecer outros os outros módulos, e desse modo, a dependência entre eles são atenuadas, assim, facilitando o desenvolvimento independente de uma nova funcionalidade. 

Além disso, também providencia a facilidade de escalar aplicações que estão com estados mais críticos, seja de modo horizontal ou vertical, tendo em vista que os estados críticos estará centralizado em um único ponto e não pelo fluxo inteiro do processo, como acontece em monolíticos.

### Políticas de Resiliência

A implementação de arquiteturas como essa provocam a necessidade do monitoramento da aplicação com Observabilidade, para realizar um provisionamento de erros que não tangem a cobertura realizada pelos testes, mesmo que sejam E2E. Vale ressaltar que os bug's provenientes da utilização desse paradigma arquitetural são muito mais profundos do que os apresentados em monolíticos, já que normalmente, estão relacionado com inconsistência dos dados, concorrência e paralelismo de atividades.

## Arquitetura do Projeto

A arquitetura escolhida no projeto foi a de **microsserviços**. Para essa escolha, foi desconsiderado aspectos como tamanho da equipe técnica e conhecimento técnico, pois como apresentado, esse é um repositório de estudos pessoal, então a ideia é sempre ir se desenvolvendo, independente do cenário. Por outro lado, pensando em um cenário da necessidade de acesso de muitos usuários e a necessidade de manter a totalidade da aplicação rodando, conclui que **disponbilidade** e **escala** são dois aspectos primordiais para esse cenário.

# Fontes
- [Software Engineering Institute - Defining Microsservices Article](https://insights.sei.cmu.edu/blog/defining-microservices/)
- [CIO - 7 reasons to switch to microsservices and 5 reasons you might not succeed](https://www.cio.com/article/230221/7-reasons-to-switch-to-microservices-and-5-reasons-you-might-not-succeed.html)

# Agradecimentos
Agradecendo a contribuição realizada pelas mentorias de [Marcelo Castelo Branco Alves da Silva](https://github.com/marcelocas), a qual auxiliaram o desenvolvimento dessa postagem.
