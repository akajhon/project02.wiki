<div align="center">

|                   |                                                UC04 - Identifica Passageiro                                             |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Todos os usuários                                                                                                       |
| Sumário           | O Sistema realizar uma Identificação facial com o intuito de liberar andares VIP.                                       |
| Pré-Condições     | O Usuário deverá ter seu cadastro realizado.                                                                            |
| Pós-Condições     | O sistema irá liberar o acesso ao devido andar.                                                                         |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão                                                                                         |
| Ponto de Extensão | Não há nenhum Ponto de Extensão                                                                                         |

</div>

----

### Fluxo Principal:
```
1. O Sistema recebe que o andar desejado pelo cliente necessita de verificação.
2. O Usuário deve olhar para a câmera.
3. O Sistema valida se o acesso está permitido e mostra uma mensagem no painel interno.
4. O Usuário verifica a liberação de acesso.
5. O Sistema conduz o elevador para o andar desejado.

```
----
### Fluxo Alternativo:
```
3.1.1 - O Sistema não valida o acesso ao andar.
3.1.2 - O Sistema não conduz o elevador para o andar desejado.
3.1.3 - Retorna ao passo 1 do Fluxo Principal.
```
----
### Fluxo de Exceção:
```
Não há Fluxo de Exceção.
```