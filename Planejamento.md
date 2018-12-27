O projeto será feito utilizando-se metodologias ágeis. Mais especificamente, trabalharemos com sprints. Cada sprint terá duração de 7 dias, iniciando-se no sábado e terminando sexta-feira. 

#### **Um rascunho do [Backlog](#backlog) pode ser visto ao final dessa página.**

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
    * Montagem da documentação (obs.: confecção inicial. Todos os docs deverão ir para a pasta **docs** do repositório, e não a wiki):
      * Documento de visão
      * Documento de arquitetura
      * Especificação suplementar (a confirmar)
      * Mapa de requisitos
     * Deploy da documentação (provavelmente com mkdocs)
     * CI/CD da api
     * Deploy da api no Heroku (mesmo que o básico dela)

### *Sprint 2
* Obs.: Período de natal
* **Período:** 22/12 a 28/12
* **Pontos planejados:**
    * Nada planejado. 

### *Sprint 3
* Obs.: Ano novo
* **Período:** 29/12 a 04/01
* **Pontos planejados:**
    * Montagem da documentação:
      * Documento de arquitetura
      * Mapa de requisitos
    * Finalizar o deploy no Heroku
    * Adicionar os campos `área de atuação` e `sexo` ao usuário base (professor)
    * CRUD Alunos
    * CRUD AUlas

### Sprint 4
* **Período:** 05/01 a 11/01
* **Pontos planejados:**
    * Em planejamento...

### Sprint 5
* **Período:** 12/01 a 18/01
* **Pontos planejados:**
    * Em planejamento...

### Sprint 6
* **Período:** 19/01 a 25/01
* **Pontos planejados:**
    * Em planejamento...

### Sprint 7
* **Período:** 26/01 a 01/02
* **Pontos planejados:**
    * Em planejamento...

### Sprint 8
* **Período:** 02/02 a 08/02
* **Pontos planejados:**
    * Em planejamento...

### Sprint 9
* **Período:** 09/02 a 15/02
* **Pontos planejados:**
    * Em planejamento...

### Sprint 10
* **Período:** 16/02 a 22/02
* **Pontos planejados:**
    * Em planejamento...

### Sprint 11
* **Período:** 23/02 a 01/03
* **Pontos planejados:**
    * Em planejamento...

### *Sprint 12 (Última?)
* Obs.: Carnaval e provável fechamento do projeto.
* **Período:** 02/03 a 08/03
* **Pontos planejados:**
    * Em planejamento...

# Backlog 
Panejamento inicial (os números não indicam ordem alguma): 

1. Portar a documentação para mkdocs
2. (API)Editar o usuário padrão (Professor)
3. (API)Criar o CRUD dos alunos
4. (API)Criar o CRUD das aulas
5. (React)Interface de login,logout e cadastro
6. (React)Interface do CRUD alunos
7. (React)Interface do CRUD aulas
8. (React)Interface do calendário de aulas.
9. Confecção da documentação (ver Sprint 2)
10. CI/CD (API e Front)
11. Deploy (API e Front)