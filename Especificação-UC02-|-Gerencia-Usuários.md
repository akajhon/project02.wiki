<div align="center">

|                   |                                                UC02 - Gerencia Usuários                                                 |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Usuário Master/ Usuário Controlador                                                                                     |
| Sumário           | Realiza o gerenciamento de acessos dos usuários.                                                                        |
| Pré-Condições     | O Usuário deve estar cadastrado como Controlador/Master.                                                                |
| Pós-Condições     | O Usuário poderá alterar os acessos de outros usuários.                                                                 |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão                                                                                         |
| Ponto de Extensão | Não há nenhum Ponto de Extensão                                                                                         |

</div>

----

### Fluxo Principal:
```
1. O Usuário Controlador/Usuário Master acessa a sala de comando.
2. O Usuário Controlador/Usuário Master realiza o login no sistema. 
3. O Sistema armazena data e horário de acesso do Usuário Controlador/Usuário Master.
4. O Usuário Controlador/Usuário Master realiza alterações nos acessos dos usuários.
5. O Sistema registra as ações em logs auditáveis.
```
----
### Fluxo Alternativo:
```
2.1.1 - O Usuário Controlador insere dados incorretos durante o login ao sistema.
2.1.2 - O Sistema armazena data e horário desta tentativa de acesso do Usuário Controlador.
2.1.3 - O Usuário Controlador tenta novamente inserir os dados de login no sistema.
2.1.4 - Retorna ao passo 4 do Fluxo Principal.
```
----
### Fluxo de Exceção:
```
5.1.1 - O Sistema falha ao registrar as ações realizadas pelo Usuário Controlador em logs auditáveis.
5.1.2 - O Usuário Controlador deve auditar as logs e entender o motivo da falha.
5.1.3 - Retorna ao passo 3 do Fluxo Principal.
```