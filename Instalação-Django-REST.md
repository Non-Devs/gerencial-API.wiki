## Instalação do Django REST:

> Obs.: Para as próximas sprints tentaremos usar o Docker para padronizar todas as variáveis de ambiente, então não será necessário utilizar uma venv ou instalar versões diferentes do Python, django, etc.

Antes de mais nada tenha certeza de estar usando o [Python 3.7.1](https://www.python.org/downloads/)

para verificar qual a versão do python utilizada, digite no terminal:
~~~
python --version
~~~
Crie o repositório  que será utilizado:
~~~
mkdir nome-do-diretório
cd nome-do-diretório
~~~
Em seguida crie e ative uma Virtualenv:
```python
python -m venv nome-da-virtualenv
source nome-da-virtualenv/bin/activate
```
A partir de agora você estará dentro da venv. O texto `(virtualenv)` ficará presente no seu terminal. 
> Por que usar uma venv? Usando VirtualEnv você isola as dependências de um projeto das de outros, facilitando o desenvolvimento e reduzindo o risco de incompatilibilidades. Para mais informações clique [aqui](https://pythonacademy.com.br/blog/python-e-virtualenv-como-programar-em-ambientes-virtuais)

Atualize a Virtual venv para a última versão disponível:
```
pip install --upgrade pip
```
Para a instalação do Django poderíamos utilizar o `pip install (...)`, porém para fins de padronização iremos criar um arquivo chamado `requirements.txt` e adicionar o seguinte texto nele:

```
Django~=2.1.4
djangorestframework==3.8.2 
```

Após salvar o arquivo execute o seguinte comando para a instalação: 
```
pip install -r requirements.txt
```

Pronto! Caso nenhum erro tenha acontecido então você está pronto para criar o projeto.Caso queira ter a certeza que de o django foi instalado, apenas digite o comando `python -m django --version`. A saída deverá ser `2.1.4`. 
Para criar o projeto Django, digite o seguinte comando (certifique-se de estar numa venv):
```
django-admin startproject meu-projeto
```
Com isso, seu projeto Django estará criado. Para a instalação do Django REST, ver [tutorial](https://www.django-rest-framework.org/) (será montado com mais detalhes aqui)