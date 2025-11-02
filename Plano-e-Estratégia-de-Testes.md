# 📄 Plano e Estratégia de Testes Adaptada 🚀

Baseado na ISO-29119-3.

---

## 1. Épico e Estimativa Geral de Esforço em Testes

| Código | Descrição | Esforço |
| :--- | :--- | :--- |
| EP001 | Sistema Mentor Points - Plataforma de Gamificação Educacional | 10 dias |

---

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição | Esforço |
| :--- | :--- | :--- |
| US001 | Gestão de Autenticação e Usuário | 2 dias |
| US002 | Gestão Completa de Desafios | 2 dias |
| US003 | Conclusão de Desafios e Geração de Cupons | 2 dias |
| US004 | Gestão de Cupons e Visualização por Turma | 2 dias |
| US005 | Gestão de Prêmios e Administração de Estudantes | 2 dias |

---

## 3. Condições de Teste e Camadas

### 3.1. US001: Gestão de Autenticação e Usuário

| ID | Condição | Resultado Esperado | Camada |
| :--- | :--- | :--- | :--- |
| 001 | Cadastro de usuário com o perfil de aluno informando todos os dados obrigatórios válidos | Deve realizar o cadastro com sucesso e informar a confirmação do cadastro | API |
| 002 | Cadastro de usuário com o perfil de administrador informando todos os dados obrigatórios válidos | Deve realizar o cadastro com sucesso e informar a confirmação do cadastro | API |
| 003 | Cadastro de usuário com o perfil de aluno não informando o nome da turma | Não deve realizar o cadastro no sistema e deve informar a obrigatoriedade do preenchimento da turma. | API |
| 004 | Cadastro de usuário com dados obrigatórios ausentes | Não deve realizar o cadastro no sistema e deve informar a obrigatoriedade do preenchimento de todos os campos solicitados | API |
| 005 | Cadastro de usuário com domínio de e-mail inválido | Não deve realizar o cadastro no sistema e deve informar que o domínio do e-mail é inválido | API |
| 006 | Cadastro de usuário com um e-mail em uso por outro usuário | Não deve realizar o cadastro no sistema e deve informar que o e-mail informado já está em uso | API |
| 007 | Login de aluno com credenciais válidas | Deve gerar um token JWT com sucesso válido por 24 horas | API |
| 008 | Login de administrador com credenciais válidas | Deve gerar um token JWT com sucesso válido por 24 horas | API |
| 009 | Login com ausência de credenciais | Não deve gerar um token JWT e deve informar que o preenchimento das credenciais são obrigatórias | API |
| 010 | Login com credenciais inválidas | Não deve gerar um token JWT e deve informar que as credenciais são inválidas | API |
| 011 | Operação protegida com token expirado | Deve ocorrer um erro ao executar operação informando que o token está expirado | API |

### 3.2. US002: Gestão Completa de Desafios

| ID | Condição | Resultado Esperado | Camada |
| :--- | :--- | :--- | :--- |
| 001 | Criação de desafio por um usuário administrador informando todos os dados obrigatórios válidos | Deve criar o desafio com sucesso e disponibilizar para os alunos da turma vinculada ao desafio | API |
| 002 | Criação de desafio por um usuário administrador ao não informar todos os dados obrigatórios | Não deve criar o desafio e deve informar a obrigatoriedade do preenchimento de todos os dados solicitados | API |
| 003 | Criação de desafio por um usuário aluno informando todos os dados obrigatórios válidos | Não deve criar o desafio por perfil de usuário sem autorização para a operação | API |
| 004 | Criação de desafio sem autenticação de usuário | Não deve permitir a criação do desafio e deve informar acesso negado para a operação | API |
| 005 | Consulta de desafios por um usuário com perfil de aluno informando uma a turma que faz parte | Deve retornar todos os desafios cadastrados somente para a turma do aluno | API |
| 006 | Consulta de desafios por um usuário com perfil de aluno informando uma turma da qual não faz parte | Não deve retornar os desafios para a turma solicitada por não possuir vínculo com a turma | API |
| 007 | Consulta de desafios por para um usuário administrador | Deve retornar todos os desafios cadastrados da turma informada | API |
| 008 | Consulta de desafios por um usuário com perfil de aluno informando uma a turma que faz parte e que não possui desafios cadastrados | Deve informar que não existem desafios cadastrados para a turma informada | API |
| 009 | Consulta de desafios sem autenticação de usuário | Não deve permitir a consulta dos desafios e deve informar acesso negado para a operação | API |
| 010 | Edição de desafio cadastrado por um usuário com o perfil de administrador | Deve permitir a edição dos dados com sucesso e deve refletir as alterações para os alunos e administradores ao consultar os desafios disponíveis | API |
| 011 | Edição de desafio cadastrado por um usuário com o perfil de aluno | Não deve permitir a edição do desafio por perfil de usuário sem autorização para a operação | API |
| 012 | Edição de desafio cadastrado sem alteração dos dados já existentes | Deve permitir a edição dos dados com sucesso e deve refletir as alterações para os alunos e administradores ao consultar os desafios disponíveis | API |
| 013 | Edição de desafios sem autenticação de usuário | Não deve permitir a edição do desafio e deve informar acesso negado para a operação | API |
| 014 | Remoção de desafio existente por um usuário com perfil de administrador | Deve remover o desafio com sucesso e as alterações devem refletir para os alunos | API |
| 015 | Remoção de desafio existente por um usuário com perfil de aluno | Não deve permitir a exclusão do desafio por perfil de usuário sem autorização para a operação | API |
| 016 | Remoção de desafio não existente no sistema por um usuário com perfil de administrador | Não deve concluir a operação e deve informar que o desafio informado não existe | API |
| 017 | Remoção de desafio existente que possui cupons ativos para os alunos por um usuário com perfil de administrador | Não deve permitir a exclusão do desafio e deve informar que existem cupons ativos associados a alunos | API |
| 018 | Remoção de desafio sem autenticação de usuário | Não deve permitir a remoção do desafio e deve informar acesso negado para a operação | API |
| 019 | Criação de desafio informando que não existem cupons extras utilizando um perfil de administrador | Deve criar o desafio com sucesso e disponibilizar para os alunos da turma vinculada ao desafio | API |

### 3.3. US003: Conclusão de Desafios e Geração de Cupons

| ID | Condição | Resultado Esperado | Camada |
| :--- | :--- | :--- | :--- |
| 001 | Registro de conclusão do desafio informando todos os dados obrigatórios válidos e utilizando credenciais de um usuário administrador | Deve registrar a conclusão do desafio com sucesso e gerar um cupom para o aluno informado | API API |
| 002 | Registro de conclusão do desafio informando o nome de um aluno não existente e utilizando credenciais de um usuário administrador | Não deve registrar a conclusão do desafio e deve informar que o nome do aluno informado não existe | |
| 003 | Registro de conclusão do desafio informando o nome de um desafio não existente e utilizando credenciais de um usuário administrador | Não deve registrar a conclusão do desafio e deve informar que o nome do desafio não confere | API |
| 004 | Registro de conclusão do desafio ao não informar os dados obrigatórios utilizando credenciais de um usuário administrador | Não deve registrar a conclusão do desafio e deve informar que o preenchimento dos dados são obrigatórios | API |
| 005 | Registro de conclusão do desafio utilizando credenciais de um usuário com perfil de aluno | Não deve registrar a conclusão do desafio e deve informar acesso negado para a operação | API |
| 006 | Registro de conclusão do mesmo desafio que possui cupons extras habilitados para um mesmo aluno que já possui um cupom ativo | Deve registrar a conclusão do desafio com sucesso e gerar um novo cupom para o aluno informado | API |
| 007 | Registro de conclusão do mesmo desafio que não possui cupons extras habilitados para um mesmo aluno que já possui um cupom ativo | Não deve registrar a conclusão do desafio e deve informar que o desafio não possui cupons extras habilitados | API |
| 008 | Registro de conclusão do desafio sem informar o teamId utilizando credenciais de um usuário com perfil de administrador | Deve registrar a conclusão do desafio com sucesso e gerar um cupom para o aluno informado | API |
| 009 | Consulta de cupons gerados para um único aluno utilizando credenciais de um usuário administrador | Deve retornar todos os cupons cadastrados para o aluno informado | API |
| 010 | Consulta de cupons gerados para o aluno utilizando credenciais de um usuário com perfil de aluno | Deve retornar todos os cupons cadastrados para o aluno informado | API |
| 011 | Consulta de cupons gerados para o aluno tem mais de um desafio concluído | Deve retornar todos os cupons cadastrados para o aluno ordenados por data considerando que a primeira da lista deve ser o mais recente | API |
| 012 | Registro de conclusão de desafio para um nome de usuário administrador utilizando credenciais de administrador | Não deve permitir o registro da conclusão do desafio e deve informar que a operação é exclusiva para alunos | API |

### 3.4. US004: Gestão de Cupons e Visualização por Turma

| ID | Condição | Resultado Esperado | Camada |
| :--- | :--- | :--- | :--- |
| 001 | Consulta de cupons gerados para todos os alunos de uma mesma turma utilizando credenciais de um usuário administrador | Deve retornar todos os cupons cadastrados para os alunos da turma informada | API |
| 002 | Consulta de cupons gerados para todos os alunos de uma mesma turma utilizando credenciais de um usuário com perfil de aluno | Deve informar acesso negado para a operação | API |
| 003 | Consulta de cupons gerados para um outro aluno da mesma turma utilizando credenciais de um usuário com perfil de aluno | Deve informar acesso negado para a operação | API |
| 004 | Consulta de cupons para uma turma que não possui cupons cadastrados utilizando credenciais de um usuário com perfil de administrador | Deve retornar uma mensagem informando que nenhum cupom foi encontrado para a turma informada | API |
| 005 | Remoção de cupom existente por um usuário com perfil de administrador | Deve remover o cupom com sucesso e as alterações devem refletir para os alunos | API |
| 006 | Remoção de cupom existente por um usuário com perfil de aluno | Não deve permitir a remoção do cupom por perfil de usuário sem autorização para a operação | API |
| 007 | Remoção de cupom não existente no sistema por um usuário com perfil de administrador | Não deve concluir a operação e deve informar que o cupom informado não existe | API |
| 008 | Remoção de cupom sem autenticação de usuário | Não deve permitir a remoção do cupom e deve informar acesso negado para a operação | API |

### 3.5. US005: Gestão de Prêmios e Administração de Estudantes

| ID | Condição | Resultado Esperado | Camada |
| :--- | :--- | :--- | :--- |
| 001 | Cadastro de prêmio informando todos os dados obrigatórios válidos utilizando credenciais de um usuário administrador | Deve realizar o cadastro do prêmio com sucesso e disponibilizar a visualização para alunos e administradores | API |
| 002 | Cadastro de prêmio informando todos os dados obrigatórios válidos utilizando credenciais de um usuário aluno | Não deve realizar o cadastro do prêmio e deve informar que o usuário não possui autorização para executar a operação | API |
| 003 | Cadastro de prêmio informando todos os dados obrigatórios válidos sem autenticação de usuário | Não deve realizar o cadastro do prêmio e deve informar que o usuário não possui permissão para executar a operação | API |
| 004 | Cadastro de prêmio informando um título já existente | Não deve realizar o cadastro do prêmio e deve informar que já existe um prêmio com o título informado | API |
| 005 | Consulta de prêmios existentes por um usuário com perfil de administrador | Deve listar todos os prêmios cadastrados existentes | API |
| 006 | Consulta de prêmios existentes por um usuário com perfil de aluno | Deve listar todos os prêmios cadastrados existentes | API |
| 007 | Consulta de prêmios existentes por um usuário não cadastrado | Não deve realizar a consulta dos prêmios e deve informar que o usuário não possui permissão para executar a operação | API |
| 008 | Consulta de prêmios sem prêmios disponíveis | Deve retornar uma mensagem informando que não existe nenhum prêmio disponível no momento | API |
| 009 | Consulta de alunos cadastrados por um usuário com perfil de administrador | Deve listar todos os alunos cadastrados existentes | API |
| 010 | Consulta de alunos cadastrados por um usuário com perfil de aluno | Não deve listar os alunos cadastrados e deve informar que o usuário não possui autorização para executar a operação | API |
| 011 | Consulta de alunos cadastrados por um usuário não cadastrado | Não deve realizar a consulta dos alunos e deve informar que o usuário não possui permissão para executar a operação | API |
| 012 | Consulta de alunos cadastrados por turma por um usuário administrador | Deve listar todos os alunos cadastrados somente da turma informada | API |
| 013 | Consulta de alunos cadastrados por turma por um usuário com perfil de aluno | Não deve listar os alunos cadastrados por turma e deve informar que o usuário não possui autorização para executar a operação | API |
| 014 | Consulta de alunos por turma quando ainda não existem alunos cadastrados | Deve informar que não existe nenhum aluno cadastrado para a turma informada | API |
| 015 | Consulta de alunos quando ainda não existem alunos cadastrados | Deve informar que não existe nenhum aluno cadastrado | API |

---

## 4. Missões de Teste Exploratório 🕵️‍♀️

**Test Charter:**
* **Explore as operações de gerenciamento de desafios**
* **Com a Heurística de VADER com foco na validação de tipagem dos dados**
    * Para descobrir se o software lida bem com situações onde o usuário tenta ações contrárias a regra de negócios

---

## 5. Testes Não-Funcionais ⚙️

| Tipo | Teste | Resultado Esperado |
| :--- | :--- | :--- |
| Performance | Operação de cadastro de usuário com 100 usuários simultâneos | Tempo de resposta da API deve ser inferior a 2 segundos para o percentil de 95 |
| Performance | Operação de login de usuário com 100 usuários simultâneos | Tempo de resposta da API deve ser inferior a 2 segundos para o percentil de 95 |
| Performance | Operação de consulta de cupons com 100 usuários simultâneos | Tempo de resposta da API deve ser inferior a 2 segundos para o percentil de 95 |

---

## 6. Automação de Testes 🤖

| ID | Condição | Resultado Esperado | Camada |
| :--- | :--- | :--- | :--- |
| 001 | Cadastro de usuário com o perfil de aluno informando todos os dados obrigatórios válidos | Deve realizar o cadastro com sucesso e informar a confirmação do cadastro | API |
| 002 | Cadastro de usuário com o perfil de administrador informando todos os dados obrigatórios válidos | Deve realizar o cadastro com sucesso e informar a confirmação do cadastro | API |
| 003 | Cadastro de usuário com o perfil de aluno não informando o nome da turma | Não deve realizar o cadastro no sistema e deve informar a obrigatoriedade do preenchimento da turma. | API |
| 004 | Login de aluno com credenciais válidas | Deve gerar um token JWT com sucesso válido por 24 horas | API |
| 005 | Login de administrador com credenciais válidas | Deve gerar um token JWT com sucesso válido por 24 horas | API |
| 006 | Login com ausência de credenciais | Não deve gerar um token JWT e deve informar que o preenchimento das credenciais são obrigatórias | API |
| 007 | Login com credenciais inválidas | Não deve gerar um token JWT e deve informar que as credenciais são inválidas | API |
| 008 | Criação de desafio por um usuário administrador informando todos os dados obrigatórios válidos | Deve criar o desafio com sucesso e disponibilizar para os alunos da turma vinculada ao desafio | API |
| 009 | Criação de desafio por um usuário administrador ao não informar todos os dados obrigatórios | Não deve criar o desafio e deve informar a obrigatoriedade do preenchimento de todos os dados solicitados | API |
| 010 | Criação de desafio por um usuário aluno informando todos os dados obrigatórios válidos | Não deve criar o desafio por perfil de usuário sem autorização para a operação | API |
| 011 | Criação de desafio sem autenticação de usuário | Não deve permitir a criação do desafio e deve informar acesso negado para a operação | API |
| 012 | Consulta de desafios por turma para um usuário administrador | Deve retornar todos os desafios cadastrados da turma informada | API |
| 013 | Consulta de desafios sem autenticação de usuário | Não deve permitir a consulta dos desafios e deve informar acesso negado para a operação | API |
| 014 | Edição de desafio cadastrado por um usuário com o perfil de administrador | Deve permitir a edição dos dados com sucesso e deve refletir as alterações para os alunos e administradores ao consultar os desafios disponíveis | API |
| 015 | Edição de desafio cadastrado por um usuário com o perfil de aluno | Não deve permitir a edição do desafio por perfil de usuário sem autorização para a operação | API |
| 016 | Edição de desafios sem autenticação de usuário | Não deve permitir a edição do desafio e deve informar acesso negado para a operação | API |
| 017 | Remoção de desafio existente por um usuário com perfil de administrador | Deve remover o desafio com sucesso e as alterações devem refletir para os alunos | API |
| 018 | Remoção de desafio existente por um usuário com perfil de aluno | Não deve permitir a exclusão do desafio por perfil de usuário sem autorização para a operação | API |
| 019 | Remoção de desafio não existente no sistema por um usuário com perfil de administrador | Não deve concluir a operação e deve informar que o desafio informado não existe | API |
| 020 | Remoção de desafio sem autenticação de usuário | Não deve permitir a remoção do desafio e deve informar acesso negado para a operação | API |
| 021 | Registro de conclusão do desafio informando todos os dados obrigatórios válidos e utilizando credenciais de um usuário administrador | Deve registrar a conclusão do desafio com sucesso e gerar um cupom para o aluno informado | API |
| 022 | Registro de conclusão do desafio informando o nome de um aluno não existente e utilizando credenciais de um usuário administrador | Não deve registrar a conclusão do desafio e deve informar que o nome do aluno informado não existe | API |
| 023 | Registro de conclusão do desafio informando o nome de um desafio não existente e utilizando credenciais de um usuário administrador | Não deve registrar a conclusão do desafio e deve informar que o nome do desafio não confere | API |
| 024 | Registro de conclusão do desafio ao não informar os dados obrigatórios utilizando credenciais de um usuário administrador | Não deve registrar a conclusão do desafio e deve informar que o preenchimento dos dados são obrigatórios | API |
| 025 | Registro de conclusão do desafio utilizando credenciais de um usuário com perfil de aluno | Não deve registrar a conclusão do desafio e deve informar acesso negado para a operação | API |
| 026 | Consulta de cupons gerados para um único aluno utilizando credenciais de um usuário administrador | Deve retornar todos os cupons cadastrados para o aluno informado | API |
| 027 | Consulta de cupons gerados para o aluno utilizando credenciais de um usuário com perfil de aluno | Deve retornar todos os cupons cadastrados para o aluno informado | API |
| 028 | Registro de conclusão de desafio para um nome de usuário administrador utilizando credenciais de administrador | Não deve permitir o registro da conclusão do desafio e deve informar que a operação é exclusiva para alunos | API |
| 029 | Consulta de cupons gerados para todos os alunos de uma mesma turma utilizando credenciais de um usuário administrador | Deve retornar todos os cupons cadastrados para os alunos da turma informada | API |
| 030 | Consulta de cupons gerados para todos os alunos de uma mesma turma utilizando credenciais de um usuário com perfil de aluno | Deve informar acesso negado para a operação | API |
| 031 | Consulta de cupons para uma turma que não possui cupons cadastrados utilizando credenciais de um usuário com perfil de administrador | Deve retornar uma mensagem informando que nenhum cupom foi encontrado para a turma informada | API |
| 032 | Remoção de cupom existente por um usuário com perfil de administrador | Deve remover o cupom com sucesso e as alterações devem refletir para os alunos | API |
| 033 | Remoção de cupom existente por um usuário com perfil de aluno | Não deve permitir a remoção do cupom por perfil de usuário sem autorização para a operação | API |
| 034 | Remoção de cupom não existente no sistema por um usuário com perfil de administrador | Não deve concluir a operação e deve informar que o cupom informado não existe | API |
| 036 | Remoção de cupom sem autenticação de usuário | Não deve permitir a remoção do cupom e deve informar acesso negado para a operação | API |
| 037 | Cadastro de prêmio informando todos os dados obrigatórios válidos utilizando credenciais de um usuário administrador | Deve realizar o cadastro do prêmio com sucesso e disponibilizar a visualização para alunos e administradores | API |
| 038 | Cadastro de prêmio informando todos os dados obrigatórios válidos utilizando credenciais de um usuário aluno | Não deve realizar o cadastro do prêmio e deve informar que o usuário não possui autorização para executar a operação | API |
| 039 | Cadastro de prêmio informando todos os dados obrigatórios válidos sem autenticação de usuário | Não deve realizar o cadastro do prêmio e deve informar que o usuário não possui permissão para executar a operação | API |
| 040 | Cadastro de prêmio informando um título já existente | Não deve realizar o cadastro do prêmio e deve informar que já existe um prêmio com o título informado | API |
| 041 | Consulta de prêmios existentes por um usuário com perfil de administrador | Deve listar todos os prêmios cadastrados existentes | API |
| 042 | Consulta de prêmios existentes por um usuário com perfil de aluno | Deve listar todos os prêmios cadastrados existentes | API |
| 043 | Consulta de prêmios existentes por um usuário não cadastrado | Não deve realizar a consulta dos prêmios e deve informar que o usuário não possui permissão para executar a operação | API |
| 044 | Consulta de prêmios sem prêmios disponíveis | Deve retornar uma mensagem informando que não existe nenhum prêmio disponível no momento | API |
| 045 | Consulta de alunos cadastrados por um usuário com perfil de administrador | Deve listar todos os alunos cadastrados existentes | API |
| 046 | Consulta de alunos cadastrados por um usuário com perfil de aluno | Não deve listar os alunos cadastrados e deve informar que o usuário não possui autorização para executar a operação | API |
| 047 | Consulta de alunos cadastrados por um usuário não cadastrado | Não deve realizar a consulta dos alunos e deve informar que o usuário não possui permissão para executar a operação | API |
| 048 | Consulta de alunos cadastrados por turma por um usuário administrador | Deve listar todos os alunos cadastrados somente da turma informada | API |
| 049 | Consulta de alunos cadastrados por turma por um usuário com perfil de aluno | Não deve listar os alunos cadastrados por turma e deve informar que o usuário não possui autorização para executar a operação | API |
| 050 | Consulta de alunos por turma quando ainda não existem alunos cadastrados | Deve informar que não existe nenhum aluno cadastrado para a turma informada | API |
| 051 | Consulta de alunos quando ainda não existem alunos cadastrados | Deve informar que não existe nenhum aluno cadastrado | API |

---

## 7. Mapeamento dos Dados de Teste 🗺️

Todos os dados de testes serão extraídos durante os testes, logo não possui dependências externas.

---

## 8. Defeitos Conhecidos 🐞

| ID | Defeito | Camada |
| :--- | :--- | :--- |
| 001  | Permissão de cadastro com domínio de e-mail iválido | API |
| 002  | Mensagens de erros ausentes ou sem conteúdo informativo | API |