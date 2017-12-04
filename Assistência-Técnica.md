# Assistência Técnica

###  Requerimento/Solicitar Assistência Técnica

###  Descrição
Fazer com que os clientes possam solicitar assistência técnica pelo site. Dar um retorno para o Cliente que a mensagem foi enviada e um retorno da equipe de Funcionários o quanto antes.


### Atores
1. Clientes
2. Funcionários
3. Administradores

### Pré-condições
1. Deve ser um Cliente Cadastrado.
2. O Cliente deve estar logado em uma conta.

### Fluxo principal
1. Usuário acessa a tela de Assistência Técnica.
2. O Cliente faz login.
3. O Usuário manda a mensagem para a Assistência Técnica.
4. É enviado uma mensagem para o e-mail do Cliente que acabou de solicitar a Assistência Técnica com a mensagem de "Assistencia Solicitada com sucesso!".
5. É enviado um requerimento para os Funcionários no Sistema.
6. Um dos funcionários deve responder ao cliente o mais breve possível.


### FLUXOS ALTERNATIVOS

**Fluxo alternativo

1. Usuário seleciona mais alunos do que permite no cadastro da turma
2. O sistema exibe mensagem "Limite de turma ultrapassado"
3. O sistema não efetua a enturmação

### ESTRUTURAS DE DADOS

**(Solicitar Assistência Técnica)**

1. Nome Cliente.
2. E-mail Cliente.
3. Data de Envio do Requerimento de Assistência Técnica.
4. Funcionário atendente.

### REGRAS DE NEGÓCIO

**(RN1)** Quantidade Requerimentos.
* O Cliente Pode Fazer nenhum, um ou vários requerimentos para a empresa.
* Sem limites de Requerimentos por Cliente.

**(RN2)** Mensagens
* O Sistema deve obrigatoriamente enviar uma mensagem com a confirmação de envio de requerimento da Assistência Técnica.
* O Funcionário deve obrigatoriamente responder ao Cliente pelo Sistema.

