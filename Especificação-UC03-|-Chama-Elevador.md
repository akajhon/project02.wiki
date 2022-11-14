<div align="center">

|                   |                                                UC03 - Chama Elevador                                                    |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Todos os usuários                                                                                                       |
| Sumário           | Chamada do elevador através de botoeira externa.                                                                        |
| Pré-Condições     | O Usuário deve estar em frente ao elevador.                                                                             |
| Pós-Condições     | O Usuário será transportado para o devido andar especificado                                                            |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão                                                                                         |
| Ponto de Extensão | UC04 - Identifica passageiro                                                                                            |

</div>

----

### Fluxo Principal:
```
1. O Usuário se direciona até o elevador.
2. O Usuário realiza a chamada do elevador através da botoeira externa.
3. O Sistema direciona o elevador até o andar em que o usuário está.
4. O Sistema abre a porta do elevador.
5. O Usuário acessa o elevador.
6. O Sistema verifica o limite de peso.
7. O Usuário seleciona o andar desejado no painel interno.
8. O Sistema exibe o andar escolhido no display interno.
9. O Sistema direciona o Usuário até o andar desejado
10. O Sistema abre a porta do elevador liberando a saída do usuário.
11. O Usuário sai do elevador.
```

----
### Fluxo Alternativo:
```
7.1 - O Usuário seleciona um andar VIP
7.1.2 - O sistema realiza o reconhecimento facial do usuário.
7.1.3 - Se o Usuário for um usuário VIP pré-cadastrado, o Sistema libera o acesso ao andar
7.1.4 - O sistema direciona o Usuário até o andar desejado.
```

----
### Fluxo de Exceção:
```
7.2 - O Usuário seleciona um andar VIP
7.2.2 - O sistema realiza o reconhecimento facial do usuário.
7.2.3 - O sistema não reconhece o usuário como sendo um usuário VIP
7.2.4 - O sistema não libera o acesso ao andar desejado
7.2.5 - O sistema aguarda uma nova seleção de andar por parte do usuário.
```
