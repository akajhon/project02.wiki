<div align="center">

|                   |                                                UC04 - Identifica Passageiro                                             |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Passageiro VIP, Passageiro Comum                                                                                                     |
| Sumário           | O Sistema realizar uma Identificação facial com o intuito de liberar andares VIP.                                       |
| Pré-Condições     | O Passageiro VIP/Comum deverá ter seu cadastro realizado.                                                                            |
| Pós-Condições     | O sistema irá liberar o acesso ao devido andar.                                                                         |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão                                                                                         |
| Ponto de Extensão | Não há nenhum Ponto de Extensão                                                                                         |

</div>

----

### Fluxo Principal:
```
1. O sistema recebe que o andar desejado pelo passageiro VIP/Comum necessita de verificação.
2. O passageiro VIP/Comum deve olhar para a câmera.
3. O sistema verifica se o acesso está permitido e mostra uma mensagem no painel interno.
4. O passageiro VIP/Comum verifica a liberação de acesso.
5. O sistema conduz o elevador para o andar desejado.

```
----
### Fluxo Alternativo:
```
3.1.1 - O sistema não valida o acesso ao andar.
3.1.2 - O sistema não conduz o elevador para o andar desejado.
3.1.3 - Retorna ao passo 1 do Fluxo Principal.
```
----
### Fluxo de Exceção:
```
Não há Fluxo de Exceção.
```