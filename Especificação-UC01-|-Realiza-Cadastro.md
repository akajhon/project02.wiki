<div align="center">

|                   |                                                UC01 - Realiza Cadastro                                                  |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Usuário Master, Usuário Controlador e Passageiro VIP.                                                                       |
| Sumário           | Realizar o cadastro no Sistema                                                                                          |
| Pré-Condições     | Usuário Controlador e Passageiro VIP deverão entrar em contato com o Usuário Master.                                              |
| Pós-Condições     | Sistema armazena os dados do Usuário Controlador e Passageiro VIP e libera os devidos acessos.                                                       |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão                                                                                         |
| Ponto de Extensão | Não há nenhum Ponto de Extensão                                                                                         |

</div>

----

### Fluxo Principal:
```
1. O Passageiro VIP e Usuário Controlador entram em contato com o Usuário Master.
2. O Usuário Master envia um formulário solicitando dados. 
3. O Usuário Controlador e Passageiro VIP preenche o formulário com as informações requisitadas.
4. O Usuário Master envia ao Sistema.
5. O sistema realiza a validação dos dados.
6. O sistema armazena os dados recebidos.
7. O Usuário Controlador tem o acesso ao sistema liberado e Passageiro VIP tem seus acessos de andar liberados.
```

----
### Fluxo Alternativo:
```
3.1 - O Usuário Controlador/Passageiro VIP não preenche o formulário completamente.
3.1.2 - O Usuário Master envia ao Sistema
3.1.3 - O sistema não valida os dados passados.
3.1.4 - O Usuário Controlador/Passageiro VIP não tem acessos liberados.
3.1.5 - Retorna ao passo 2 do Fluxo Principal.
```
----
### Fluxo de Exceção:
```
5.1.1 - O sistema sofre um erro interno ao validar as informações do Usuário Controlador/Passageiro VIP.
5.1.2 - O sistema informa o Usuário Master do erro obtido.
5.1.3 - O Usuário Master comunica o Usuário Controlador/Passageiro VIP da falha.
5.1.4 - Retorna ao passo 2 do Fluxo Principal.
```