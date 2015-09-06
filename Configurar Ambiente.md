* Instalar dependências:

```
$ sudo apt-get install python3 python3-pip
$ sudo pip3 install -r requirements.txt
```

* Copiar templates dos arquivos de configuração de banco de dados e segurança:

```
$ cp settings/databases settings/databases.py
$ cp settings/security settings/security.py
```

* Criar e aplicar migrações de banco de dados:

```
$ python3 manage.py makemigrations
$ python3 manage.py migrate
$ python3 manage.py makemigrations
```

* Executar o servidor de desenvolvimento:

```
$ python3 manage.py runserver
```