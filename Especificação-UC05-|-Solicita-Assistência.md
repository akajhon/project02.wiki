<div align="center">

|                   |                                                UC05 - Solicita Assistência                                              |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Usuário Controlador/ Usuário Master/ Equipe de assistência                                                              |
| Sumário           | Solicitações de assistência ao elevador.                                                                                |
| Pré-Condições     | O Usuário deve ter seu cadastro realizado.                                                                              |
| Pós-Condições     | O sistema libera o acesso ao andar em que a assistência foi solicitada.                                                 |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão                                                                                         |
| Ponto de Extensão | Não há nenhum Ponto de Extensão                                                                                         |

</div>

----

### Fluxo Principal:
```
1. O Usuário Controlador/Usuário Master identifica necessidade de assistência.
2. O Usuário Controlador/Usuário Master solicita assistência.
3. A Equipe de assistência confirma possibilidade de assistência.
4. O Usuário Controlador/Usuário Master restringe o uso do elevador.
5. A Equipe de assistência executa a assistência.
6. O Usuário Controlador/Usuário Master libera uso do elevador.
```

----
### Fluxo Alternativo:
```
3.1.1 - A Equipe de assistência não confirma a possibilidade de assistência.
3.1.2 - O Usuário Controlador restringe o uso do elevador até a disponibilidade da equipe de assistência.
3.1.3 - Quando disponível, a Equipe de assistência executa a assistência.
3.1.4 - Retorna ao passo 6 do Fluxo Principal.
```
----
### Fluxo de Exceção:
```
5.1.1 - A Equipe de Assistência não é capaz de regularizar o Elevador em questão.
5.1.2 - O Usuário Controlador mantém o acesso ao elevador restringido até a conclusão das atividades de assistência.
5.1.3 - Retorna ao passo 6 do Fluxo Principal.
```