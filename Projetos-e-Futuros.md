O Projeto está em desenvolvimento e boa parte ainda será disponibilizado, portanto irá conter ajuste na Arquitetura dos Projetos. O Objetivo do Projeto é estudar sobre Asp.Net Core e ter uma arquitetura completa nesta solução.


**Projeto Douglas:**
* Interface com o usuário (Front-End). 
* Utilizado: CSHTML, CSS e JavaScript.
* Cada tipo será separado, sendo assim chamado via importação.
* Não será utilizado Back-End nesse projeto, todo JavaScript será apontado (Rest) ao Projeto DouglasAPI.


**Projeto DouglasAPI:**
* Utilização do Swagger (Documentação de APIs).
* Será utilizado Injeção de Dependência utilizando do Design Pattern: UnitOfwork > Projeto DouglasInfra (Talvez não será separado em outro Projeto, por uma outra forma de utilizar o UnitOfWork).
* Não será utilizado Entity FrameWork Core no Projeto e em nenhum outro.
* Controller: Camada REST (Get, Post, Put, Delete).

**Projeto DouglasAgendador:**
* Agendamentos para execuções de Rotinas.
* Utilização do Hangfire.
* Utilização do Contrab.


**Projeto DouglasBiblioteca:**
* Services: Regra de Negócio.
* Repository: Comunicação com Banco de Dados utilizando da Ferramenta Dapper.
* Model: Modelo do Banco de Dados.
* ViewModel ou ValueObjects: Modelo de Objeto para utilização interna da aplicação.


**Projeto DouglasComuns:**
* Métodos comuns que serão utilizados em várias partes do projeto.
* Métodos de extensão.
* Sistema de Envio de E-mail (em desenvolvimento).


**Projeto DouglasInfra:**
* Conexão com Banco de Dados SQLServer. A ideia posterior é utilizar mais de um BD.
* Injeção de Dependência com UnitOfWork.


**Possíveis implantações nesta Solução:**
* Criar Controle de Desenvolvimento, Homologação e Produção.
* Criar Deploy com Jenkins.
* Criar Avaliador de Código com SonarQube.
* Criar Teste Automatizado (TDD) com xUnit, Jasmine e/ou E2E.
* Criar Controle de Log com NLog, ElasticSearch e Kibana (avaliar).
* Docker Swarm (provável) ou Kubernetes.
* Criar / Disponibilizar Aplicação em Nuuvem.
* Criar / Disponibilizar Banco de Dados em Nuuvem.
* Utilização de outros Designs Patterns.
* Criar Aplicação para Android / Iphone com Xamarim.
* Criar Projeto com Angular 7 (atual).
* Entre outros.


Mãos a Obra!!!
