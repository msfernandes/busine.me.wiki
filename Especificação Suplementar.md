Este documento contém os requisitos que não foram documentados nos casos de uso.

###Funcionalidade

* Todos os erros do sistema devem ser armazenados em arquivos de log no servidor da apliação.
* A aplicação deverá consumir uma API REST, onde os dados serão obtidos e armazenados.

###Usabilidade

* O sistema deverá seguir os novos padrões de design do Google, o [Material Design](https://www.google.com/design/spec/material-design/introduction.html#)
* O sistema deverá prover uma página com as perguntas frequentes, para facilitar o acesso às informações.

###Confiabilidade

* O sistema deverá responder, quando não estiver relacionado à dados de usuários, mesmo quando a API estiver offline, utilizando os dados de um banco de dados local.

###Desempenho

* A conexão com a API deverá ter um timeout de 10 segundos, caso a requisição não seja efetivada. O usuário deverá ser notificado quando o tempo de resposta exceder o tempo de timeout

###Interfaces

* O sistema consumirá os dados de uma API RESTful.