OBS: Considerando python versão maior ou igual a 3.10, python3-venv e o GIT instalados no PC. No windows é necessário o visualcppbuildtool. 

Crie o virtualenv que irá rodar o nettest, com o commando:

     python3 -m venv nettestenv

Inicie o virtualenv criado com o comando:

     source nettestenv/bin/activate

Se for windows:

    nettestenv\Scripts\activate.bat

Entre na pasta criada:

    cd nettestenv/

Faça um clone do repositório GIT do tracepp, com o comando

    git clone https://github.com/fabionaves/nettest.git

Acesse a pasta nettest criada após a clonagem do repositório

    cd nettest

Agora vamos instalar as dependências, com o comando:

    pip3 install -r requirements.txt

Agora criamos o settings.py a partir do exemplo já disponibilizado, para isso faça uma copia de nettest/nettest/settings_examplo.py para nettest/nettest/settings.py

    cp nettest/settings_exemplo.py nettest/settings.py

Se for no windows:

    copy nettest/settings_exemplo.py nettest/settings.py


Vamos criar o banco de dados SQLite utilizado com o commando


- criando o banco inicial:


    python3 manage.py migrate

- criando os scripts das tabelas:


    python3 manage.py makemigrations net

- criando as tabelas:

    python3 manage.py migrate


Edite o arquivo settings.py para suas configurações.

Crie o usuário administrador do Nettest

    python3 manage.py createsuperuser

Inicie o servidor:

     python3 manage.py runserver

Feito isso é só acessar a URL http://localhost:8000/

