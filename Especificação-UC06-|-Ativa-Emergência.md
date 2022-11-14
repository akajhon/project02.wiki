<div align="center">

|                   |                                                UC06 - Ativa Emergência                                                  |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Sensores                                                                                                                |
| Sumário           | O Modo de Emergência é ativado em casos de urgência.                                                                    |
| Pré-Condições     | Os Sensores devem estar instalados e posicionados corretamente.                                                         |
| Pós-Condições     | Os sensores devem acionar caso ocorra uma urgência.                                                                     |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão                                                                                         |
| Ponto de Extensão | Não há nenhum Ponto de Extensão                                                                                         |

</div>

----

### Fluxo Principal:
```
1. Os Sensores detectam uma situação de emergência.
2. O Sistema direciona o elevador ao andar mais próximo.
3. O Sistema abre as portas do elevador.
4. O Sistema detecta que o elevador está sem nenhum peso adicional.
5. O Sistema fecha as portas até a emergência ser resolvida.

```

----
### Fluxo Alternativo:
```
1.1 - Os Sensores detectam uma situação de Incêndio no elevador.
1.1.2 - O Sistema direciona todos os elevadores ao andar térreo com urgência.
1.1.3 - O Sistema abre as portas de todos os elevadores.
1.1.4 - O Sistema aguarda até o fim do foco de incêndio.
```
----
### Fluxo de Exceção:
```
?
```