<div align="center">

|                   |                                                UC02 - Gerencia Usuários                                                 |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Usuário Master/ Usuário Controlador                                                                                     |
| Sumário           | Realiza o gerenciamento de acessos dos usuários.                                                                        |
| Pré-Condições     | O Usuários Master/Controlador feito login.                                                                |
| Pós-Condições     | O Usuário Master/Controlador poderá alterar os acessos de outros usuários.                                                             |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão                                                                                         |
| Ponto de Extensão | Não há nenhum Ponto de Extensão                                                                                         |

</div>

----

### Fluxo Principal:
```
1. O Usuário Controlador/Usuário Master acessa a sala de comando.
2. O Sistema armazena data e horário de acesso do Usuário Controlador/Usuário Master.
3. O Usuário Controlador/Usuário Master realiza alterações nos acessos dos usuários.
4. O Sistema registra as ações em logs auditáveis.
```
----
### Fluxo de Exceção:
```
4.1.1 - O Sistema falha ao registrar as ações realizadas pelo Usuário Controlador em logs auditáveis.
4.1.2 - O Usuário Controlador deve auditar as logs e entender o motivo da falha.
4.1.3 - Retorna ao passo 2 do Fluxo Principal.
```