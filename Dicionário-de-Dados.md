## Dicionário de Dados:

***

### Atores do sistema:
```
1. Passageiro Comum: Usuários finais que usarão os elevadores para se movimentar entre os andares.
2. Passageiro VIP: Usuários finais que usarão os elevadores para se movimentar entre os andares e acessar andares que apenas eles tem permissão.
3. Usuário Controlador: Usuário responsável por administrar o cadastro de usuários no Sistema.
4. Usuário Master: Usuário com altos privilégios. Responsável por administrar a operação do Sistema.
5. Equipe de Assistência: Equipe responsável pela realização da manutenção dos elevadores em casos de urgência.
6. Sensores: Responsáveis por monitorar as condições de operação dos elevadores e alertar o Sistema em casos de urgência.
```
***

### Casos de uso:
```
1. UC01 - Realiza cadastro: Funcionalidade em que os Usuários irão realizar a adesão ao Sistema.
2. UC02 - Gerencia Usuários: Funcionalidade em que o Usuário Controlador irá controlar o cadastro e as devidas permissões dos Usuários do Sistema.
3. UC03 - Chama Elevador: Funcionalidade em que os Usuários chamam o Elevador através da Botoeira externa em cada andar, com o objetivo de se deslocar até outro andar.
4. UC04 - Identifica Passageiro: Funcionalidade na qual o Sistema irá validar se o Usuário possui privilégios VIP através de Identificação facial.
5. UC05 - Solicita Assistência: Funcionalidade em que, em caso de Emergência, a Equipe de Assitência é acionada.
6. UC06 - Ativa Emergência: Funcionalidade em que os Sensores identificam uma Emergência e alertam o Sistema Central.
7. UC07 - Interage com o Painel: Funcionalidade na qual todos os Usuários interagem diretamente com o Painel presente dentro de cada elevador.
```
***