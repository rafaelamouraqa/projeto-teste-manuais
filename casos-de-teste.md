TESTES DE CADASTRO 

CT001 — Cadastro com credenciais válidas 

Título: Validar cadastro com dados válidos.

Pré-condição: Usuário ainda não cadastrado no sistema.

Dados de teste:
 Nome: Rafaela
 Sobrenome: Moura
 E-mail: rafa.teste@email.com
 Senha: Teste@123
 Confirmar senha: Teste@123
Passos:
 1. Acessar a tela de cadastro.
 2. Preencher todos os campos obrigatórios.
 3. Clicar no botão Cadastrar.
 Resultado esperado: O sistema deve exibir uma mensagem de cadastro realizado com sucesso e redirecionar o usuário para a tela de login.


CT002 — Cadastro com campos obrigatórios vazios

Título: Validar cadastro com campos obrigatórios vazios.

Pré-condição: Cadastrar usuário no sistema com campos obrigatórios vazios.

Dados de teste:
 Nome: Rafaela
 Sobrenome: Moura
 E-mail: rafa.teste@email.com
 Senha: 
 Confirmar senha: Teste@123
Passos:
 1. Acessar a tela de cadastro.
 2. Preencher todos os campos obrigatórios deixando somente o campo senha vazio.
 3. Clicar no botão Cadastrar.
 Resultado esperado: O sistema deve exibir uma mensagem de campo senha obrigatório e impedir o cadastro.


CT003 — Cadastro com E-mail de formato inválido.

Título: Validar cadastro com E-mail de formato inválido.

Pré-condição: Cadastrar usuário no sistema com E-mail de formato inválido.

Dados de teste:
 Nome: Rafaela
 Sobrenome: Moura
 E-mail: rafa.testeemail.com (SEM @)
 Senha: Teste@123
 Confirmar senha: Teste@123
Passos:
 1. Acessar a tela de cadastro.
 2. Preencher todos os campos obrigatórios.
 3. Preencher campo E-mail com formato inválido.
 4. Clicar no botão Cadastrar.
 Resultado esperado: O sistema deve exibir uma mensagem de e-mail com formato inválido e impedir o cadastro.

TESTES DE LOGIN

CT001 — Login com credenciais válidas

Título: Validar login com dados válidos.

Pré-condição: Usuário já cadastrado no sistema.

Dados de teste:
 E-mail: rafa.teste@email.com
 Senha: Teste@123
Passos:
 1. Acessar a tela de login.
 2. Preencher campo de E-mail.
 3. Preencher campo de Senha.
 4. Clicar no botão Entrar.
 Resultado esperado: O sistema deve autenticar e redirecionar o usuário para a tela de Inicial.


CT002 — Login com senha inválida

Título: Validar login com senha inválida.

Pré-condição: Usuário já cadastrado com e-mail e senha válidos.

Dados de teste:
 E-mail: rafa.teste@email.com
 Senha: Teste@12 (SEM O NUMERO 3)
Passos:
 1. Acessar a tela de login.
 2. Preencher campo de E-mail.
 3. Preencher campo de Senha com dado incorreto.
 4. Clicar no botão Entrar.
 Resultado esperado: O sistema deve impedir o redirecionamento do usuário informando mensagem de email ou senha inválido.


CT003 — Login com usuário inexistente

Título: Validar login com usuário inexistente.

Pré-condição: Usuário não cadastrado no sistema.

Dados de teste:
 E-mail: bruno.teste@email.com
 Senha: 123456
Passos:
 1. Acessar a tela de login.
 2. Preencher campo de E-mail.
 3. Preencher campo de Senha.
 4. Clicar no botão Entrar.
 Resultado esperado: O sistema deve impedir o redirecionamento do usuário informando mensagem de credenciais inválidas.


