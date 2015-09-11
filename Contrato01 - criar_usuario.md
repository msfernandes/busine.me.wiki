###criar_usuario

- **Parâmetros**: name (*str*), email (*str*), username (*str*), password (*str*)

####Referências Cruzadas

1. Caso de Uso Manter Usuário
2. Regra de Negócio RN04 - Validação de Email
3. Regra de Negócio RN08 - Validação de Username

####Pré-Condições

* Sem pré-condições

####Pós-Condições

1. Foi feita uma validação de *email*.
2. Foi feita uma validação de *username*.
3. Foi criada uma instância de Usuário.
4. Os parâmetros são associados à instância.
5. A instância foi salva no banco de dados.
6. Usuário foi redirecionado para a tela de login.

[[images/contrato-register-user.png]]