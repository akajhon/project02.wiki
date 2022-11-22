<div align="center">

|                   |                                                UC03 - Chama Elevador                                                    |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Passageiro VIP, Passageiro Comum, Sensores                                                                                                       |
| Sumário           | Chamada do elevador através de botoeira externa.                                                                        |
| Pré-Condições     | O Passageiro VIP/Comum deve estar em frente ao elevador.                                                                             |
| Pós-Condições     | O Passageiro VIP/Comum será transportado para o devido andar especificado                                                            |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão                                                                                         |
| Ponto de Extensão | UC04 - Identifica passageiro                                                                                            |

</div>

----

### Fluxo Principal:
```
1. O Passageiro VIP/Comum se direciona até o elevador.
2. O Passageiro VIP/Comum realiza a chamada do elevador através da botoeira externa.
3. O Sistema direciona o elevador até o andar em que o usuário está.
4. O Sistema abre a porta do elevador.
5. O Passageiro VIP/Comum acessa o elevador.
6. Os Sensores verificam o limite de peso.
7. O Passageiro VIP/Comum seleciona o andar desejado no painel interno.
8. O Sistema exibe o andar escolhido no display interno.
9. O Sistema direciona o Passageiro VIP/Comum até o andar desejado
10. O Sistema abre a porta do elevador liberando a saída do Passageiro VIP/Comum.
11. O Passageiro VIP/Comum sai do elevador.
```

----
### Fluxo Alternativo:
```
7.1 - O Passageiro VIP seleciona um andar VIP
7.1.2 - O sistema realiza o reconhecimento facial do Passageiro.
7.1.3 - Se o passageiro for um Passageiro VIP pré-cadastrado, o sistema libera o acesso ao andar
7.1.4 - O sistema direciona o Passageiro VIP até o andar desejado.
```

----
### Fluxo de Exceção:
```
7.2 - O Passageiro Comum seleciona um andar VIP
7.2.2 - O sistema realiza o reconhecimento facial do usuário.
7.2.3 - O sistema não reconhece o Passageiro Comum como sendo um usuário VIP
7.2.4 - O sistema não libera o acesso ao andar desejado
7.2.5 - O sistema aguarda uma nova seleção de andar por parte do Passageiro Comum.
```
