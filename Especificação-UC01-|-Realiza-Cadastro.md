<div align="center">

|                   |                                                UC01 - Realiza Cadastro                                                  |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Usuário Master, Usuário Controlador e Passageiro.                                                                       |
| Sumário           | Realizar o cadastro no Sistema                                                                                          |
| Pré-Condições     | Usuário deverá entrar em contato com o Usuário Master/Usuário Controlador.                                              |
| Pós-Condições     | Sistema armazena os dados do Usuário e libera os devidos acessos.                                                       |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão                                                                                         |
| Ponto de Extensão | Não há nenhum Ponto de Extensão                                                                                         |

</div>

----

### Fluxo Principal:
```
1. O Usuário entra em contato com o Usuário Master/Usuário Controlador
2. O Usuário Controlador/Usuário Master envia um formulário solicitando dados. 
3. O Usuário preenche o formulário com as informações requisitadas.
4. O Usuário Controlador/Usuário Master envia ao Sistema
5. O Sistema realiza a validação dos dados.
6. O sistema armazena os dados recebidos.
7. O usuário tem o acesso ao sistema liberado.
```

----
### Fluxo Alternativo:
```
3.1 - O Usuário não preenche o formulário completamente.
3.1.2 - O Usuário Controlador/Usuário Master envia ao Sistema
3.1.3 - O Sistema não valida os dados passados.
3.1.4 - O Usuário não tem o acesso ao sistema liberado.
3.1.5 - Retorna ao passo 2 do Fluxo Principal.
```
----
### Fluxo de Exceção:
```
5.1.1 - O Sistema sofre um erro interno ao validar as informações do Usuário.
5.1.2 - O Sistema informa o Usuário Master do erro obtido.
5.1.3 - O Usuário Master comunica o Usuário da falha.
5.1.4 - Retorna ao passo 2 do Fluxo Principal.
```