* **Cadastro de usuários:** 
     * Professores: O professor fará o próprio cadastro. Será através de um formulário simples. Talvez com confirmação de email.
     * Alunos: Cada professor irá cadastrar seus alunos manual e individualmente. Os alunos não terão acesso ao sistema.

* **Login**: Somente feito pelos professores. Haverá uma tela de login e possivelmente uma tela inicial para pessoas externas conhecerem o projeto.

* **Cadastro de aulas**: Parte um pouco mais complexa. A quantidade semanal de aulas pode variar de aluno por aluno, porém cada dia de aula deve ter seu conteúdo especificado. Segue-se a seguinte relação: um aluno possui várias aulas de várias (ou apenas uma) disciplinas. Porém uma aula tem apenas um aluno e uma disciplina. Muito provavelmente as aulas serão tratadas numa model à parte para podermos abordar as relações citadas anteriormente.

* **Histórico de aulas**: A princípio somente para exibir quais os conteúdos já foram lecionados. Futuramente pode-se pensar em adicionar coisas como desempenho do aluno, presença, etc.

* **Visualização de aulas:** A visualização será semanal, em formato de tabela. Cada aula terá 1 hora de duração, e os horários de aula serão das 08:00 às 12:00 e 14:00 às 18:30.

* **Visualização dos alunos:**  Os alunos poderão ser vistos numa lista ou na grade horária. Compoem os dados dos alunos: Nome (do aluno e dos responsáveis), idade, escola, série,contato, endereço, disciplina.
