BDD (Behavior Driven Development ou em português Desenvolvimento Orientado a Comportamento)<BR>
<BR>
BDD (Desenvolvimento Orientado a Comportamento) é uma prática robusta de desenvolvimento de software que propõe que construir software especificando as várias camadas de comportamento com testes automatizados seguindo o modelo _outside-in development_, ou seja, comece primeiro especificando o comportamento de uma funcionalidade e depois, especifique as classes, métodos e funções que serão necessários para implementá-la<BR>
<strong>O que é BDD?</strong><BR>
Segundo David Chelimsky (Livro: The RSpec): “BDD (Desenvolvimento Orientado a Comportamento) é sobre a implementação de um aplicação (software) descrevendo seu comportamento a partir da perspectiva das pessoas interessadas.<BR>
<BR>
BDD ainda ajuda os desenvolvedore e equipes a concentrar seus esforços na identificação, entendimento e construção “features” que geram valor para as pessoas interessadas e ainda garante que os requisitos sejam bem descritos, documentados e bem implementados. Geralmente praticantes de BDD usam exemplos concretos de comportamento do sistema para ajudar a entender como os requisitos geram valor ao negócio.<BR> 
<BR>
<strong>Gênesis: Como nasceu o BDD:</strong><BR>
O BDD (Behavior-Driven Development) foi criado por Dan North por volta de 2003. Dan North estava com dificuldades para ensinar TDD para 
seus alunos, pois eles ficavam com dúvidas sobre por onde começar a testar, o que testar, como nomear seus testes etc.
<BR>
Dan percebeu que parte do problema em entender TDD era a palavra teste em si, pois ela confundia o desenvolvedor sobre a real
motivação por trás de TDD. A principal motivação do TDD não é testar o software, e sim especificá-lo através de comportamentos e definir seu
design.

A suíte de testes automatizados gerada através do TDD é "apenas" uma boa consequência do processo. Baseado nessas ideias, Dan North
sugeriu mudar a palavra de teste para comportamento (behavior). Para concretizar sua ideia, Dan North escreveu o JBehave, uma biblioteca 
de BDD em Java.
<BR>
Apesar de o BDD ter nascido apenas como um modo de rever a nomenclatura do TDD e o modo como se enxerga essa prática, hoje
BDD é mais do que isso. Atualmente ele é uma abordagem de robusta de desenvolvimento de software (CHELIMSKY; ASTELS; DENNIS, et
al., 2009) que propõe que desenvolver software especificando as várias camadas de comportamento com testes automatizados seguindo o modelo _outside-in development_, ou seja, comece primeiro especificando o comportamento de uma funcionalidade. Depois disso, especifique as classes e métodos que serão necessários para implementá-la.

<strong>Exemplo:</strong><BR>
<img src="http://www.etecnologia.com.br/pbpengsw/bdd-exemplo1.png">
<BR>
<BR>
<strong>Princípios:</strong><BR>
O BDD tem 3 principios norteadores:<BR>
1 - <strong>O suficiente é suficiente</strong>: Não devemos automatizar tudo, mas sim tudo o que descreve o comportamento esperado do produto pelo
cliente. O suficiente para desenvolver a solução. Mais do que isso é desperdício de esforço<BR>
2 - <strong>Entregar valor para as pessoas interessadas</strong>: Entregue somente o que tem valor para o cliente, nada mais. Se o que estiver fazendo não agrega valor para o cliente ou não potencializar o valor entregue, pare de fazer isso.<BR>
3. <strong>Tudo é comportamento</strong>: Tudo que um software faz pode ser descrito como comportamento e explicado para qualquer pessoa
que tenha o domínio do negócio. Não importa o nível de teste, o tipo de funcionalidade, sempre será descrito como comportamento.
<BR>
<strong>Linguagem comum e de fácil entendimento:<BR></strong>
BDD incentiva Donos de Produtos (PO), Analistas de Negócios, Analista de Requisitos, Desenvolvedores de Software, Designers e Testadores para colaborar mais intensamente permitindo-lhes expressar os requisitos de uma maneira mais simples e testavel, de uma forma que tanto a equipe de desenvolvimento e as partes interessadas do negócio possam entender facilmente.<BR> 
<BR>
Existem diversas ferramentas que suportam BDD, elas ajudam a transformar os requisitos em testes automatizados que auxiliam a orientar o desenvolvedor, verificar o recurso e documentar o que o aplicativo faz.<BR>
algumas Ferramentas de automação de BDD:<BR>
- Cucumber
- JBehave
- SpecFlow

<BR>
<strong>Benefícios do uso de BDD:</strong><BR>
- Documentação única e com linguagem comum para técnicos e pessoas de negócio.<BR>
- Estimula a colaboração para desenvolvimento de produto<BR>
- Facilita automação de testes<BR>
- Live Documentation (Documentação Viva)<BR> 
- Gestão de Conhecimento<BR>
<BR>
<strong>Livros de referência: Há vários livros no mercado, citamos alguns:</strong><BR>
<a href = "https://amzn.to/3N6t1Xk" _target = "blank"><img src="http://www.etecnologia.com.br/pbpengsw/bdd-in-action-livro.png" width="128" height="188"></a>
<a href = "https://amzn.to/3wZoRKW" _target = "blank"><img src="http://www.etecnologia.com.br/pbpengsw/bdd-w-cucumber.png" width="128" height="188"></a>
<a href = "https://amzn.to/3t6StDQ" _target = "blank"><img src="http://www.etecnologia.com.br/pbpengsw/discovery-bdd-book.jpg" width="128" height="188"></a>
<a href = "https://amzn.to/3M28rpm" _target = "blank"><img src="http://www.etecnologia.com.br/pbpengsw/formulation-bdd.jpg" width="128" height="188"></a>
<a href = "https://amzn.to/3M2iZVu" _target = "blank"><img src="http://www.etecnologia.com.br/pbpengsw/cucumber-rspec-ruby.jpg" width="128" height="188"></a>
<BR>
<BR>
<strong>Para ir além:</strong><BR>
<a href = "https://pt.wikipedia.org/wiki/Behavior_Driven_Development" target = "_blank"><strong>Tutorial sobre BDD do Wikipedia</strong></a><BR>
<a href = "http://broncodev.com/2016-10-11-introduzindo-o-bdd/" target = "_blank"><strong>Tutorial Introdução ao BDD (Tradução do artigo original “Introducing BDD” de Dan North)</strong><BR>
<a href = "https://lizkeogh.com/2011/06/27/atdd-vs-bdd-and-a-potted-history-of-some-related-stuff/" target = "_blank"><strong>ATDD x BDD</strong><BR>

