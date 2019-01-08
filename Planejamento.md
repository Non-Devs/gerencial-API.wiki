# Backlog 
Panejamento inicial (os números não indicam ordem alguma): 

##### API
1. ~~CI/CD da API~~
2. Editar o usuário padrão (Professor)
3. Criar o CRUD dos alunos
4. Criar o CRUD das aulas
5. Melhora na cobertura de testes
6. ~~Deploy da API~~

##### Front-end
1. Prototipagem do front-end
2. Interface de login,logout e cadastro
3. Interface do CRUD alunos
4. Interface do CRUD aulas
5. Interface do calendário de aulas.
6. CI/CD do front
7. Deploy do front
8. Adição de testes (à confirmar)

##### Documentação 
1. ~~Portar a documentação para mkdocs~~
2. ~~Confecção do documento de visão~~
3. Confecção do documento de arquitetura
4. Confecção do mapa de requisitos
5. Atualizar a documentação para o idioma en_us
6. Adicionar documentação da API

##### CI/CD
1. Adicionar Verificação de PEP8 nos PR's (API) 


O projeto será feito utilizando-se metodologias ágeis. Mais especificamente, trabalharemos com sprints. Cada sprint terá duração de 7 dias, iniciando-se no sábado e terminando sexta-feira. 

* Como serão realizadas as sprints?
    * Duplas de pareamento para as sprints iniciais. Estão planejados encontros presenciais também. Conforme adquirirmos conhecimento poderemos montar tasks individuais, desde que hava garantias de que haverá nivelamento de conhecimento nelas.
    * Não haverá separação de front e back por pessoa, visto que isso seria prejudicial ao nivelamento.

* Seguir o fluxo do git flow?
    * Sim. [(Referência aqui)](https://medium.com/trainingcenter/utilizando-o-fluxo-git-flow-e63d5e0d5e04) 

* Começar e terminar a API ou intercalar o desenvolvimento entre front/back?
    * Montar o alicerce da API e então partir para o front. A partir daí o desenvolvimento front/back será feito conforme o desenrolar do projeto.

* Reuniões:
    * Os relatórios serão feitos presencialmente às quarta-feiras. A princípio não haverão daily meetings. 

* Foi decidido de comum acordo que o projeto terá suas estruturas não documentais (commits, funções, sistema, etc) em **inglês** pelo fato de melhorar a visibilidade do projeto e facilitar a padronização. Contudo o sistema em si também será disponibilizado em português.

### Sprint 0 
* **Período:** 08/12 a 14/12
* **Pontos planejados:**
    * Foco no Django REST. Realização de [tutoriais](https://www.youtube.com/watch?v=5d-zaQ69-5s&list=PL1WVjBsN-_NJ4urkLt7iVDocVu_ZQgVzF) e nivelamento de conhecimento.  
    * Estudar a estrutura arquitetural do Django REST e [Class Based View](http://pythonclub.com.br/django-rest-framework-class-based-views.html).
    * Criar o projeto com o cookiecutter e upar no repositório.
    * Estruturação e planejamento inicial do projeto. Levantamento de requisitos e montagem inicial de alguns documentos

### Sprint 1
* **Período:** 15/12 a 21/12
* **Pontos planejados:**
    * Montagem da documentação:
      * Documento de visão
     * Deploy da documentação
     * CI/CD da api
     * Deploy da api no Heroku

### *Sprint 2
* Obs.: Período de natal
* **Período:** 22/12 a 28/12
* **Pontos planejados:**
    * Nada planejado. 

### *Sprint 3
* Obs.: Ano novo
* **Período:** 29/12 a 04/01
* **Pontos planejados:**
    * Finalizar o deploy no Heroku
    * Adicionar os campos `área de atuação`, `sexo` e `aniversário` ao usuário base (professor)
    * Ajustes na API 
      * Ajustar as configurações de teste (pytest)
      * Adicionar testes para o app User (se for o caso)
      * Mover a pasta de configurações (config) um nível acima, de forma que fique externa ao projeto.
 

### Sprint 4 (1/3 do plnejado)
* **Ajustes finais na API**
* **Período:** 05/01 a 11/01
* **Pontos planejados:**
    * CRUD Alunos
    * CRUD Aulas 
    * _Montagem dos protótipos do Front-end_ (Opcional)
    * _Criação inicial do projeto em react e push pro repositório do Front_ (Opcional)
    * _CI/CD do front-end_ (Opcional)

### Sprint 5
* **Período:** 12/01 a 18/01
* **Pontos planejados:**
    * Criação inicial do projeto em react e push pro repositório do Front
    * CI/CD do front-end
    * Deploy do front-end
    * Montagem dos protótipos do Front-end (wireframe)


### Sprint 6
* **Período:** 19/01 a 25/01
* **Pontos planejados:**
    * Finalização das configurações de CI/CD do front e ajustes finais:
    * _Criação da página de autenticação (login/logout)_ (Opcional)
    * _Criação da página "Criar usuário"_ (Opcional)

### Sprint 7
* **Período:** 26/01 a 01/02
* **Pontos planejados:**
    * Criação da página de autenticação (login/logout)
    * Criação da página "Criar usuário"


### Sprint 8 (2/3 do planejado)
* **Período:** 02/02 a 08/02
* **Pontos planejados:**
    * Criação da página "CRUD Alunos"
    * Criação da página "CRUD Aulas"

### Sprint 9
* **Período:** 09/02 a 15/02
* **Pontos planejados:**
    * Criação da página "Calendário de aulas"


### Sprint 10
* **Período:** 16/02 a 22/02
* **Pontos planejados:**
    * Em planejamento...

### Sprint 11
* **Período:** 23/02 a 01/03
* **Pontos planejados:**
    * Montagem da documentação:
      * Documento de arquitetura
      * Mapa de requisitos

### *Sprint 12 (Última?)
* Obs.: Carnaval e provável fechamento do projeto.
* **Período:** 02/03 a 08/03
* **Pontos planejados:**
    * Em planejamento...