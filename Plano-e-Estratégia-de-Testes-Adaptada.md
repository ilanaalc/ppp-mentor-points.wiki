# 📄 Plano e Estratégia de Testes Adaptada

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

| ID | Condição | Resultado Esperado | Camada | Automação |
| :--- | :--- | :--- | :--- | :--- |
| 001 | Cadastro de usuário com o perfil de aluno informando todos os dados obrigatórios válidos | Deve realizar o cadastro com sucesso e informar a confirmação do cadastro | API | Sim |
| 002 | Cadastro de usuário com o perfil de administrador informando todos os dados obrigatórios válidos | Deve realizar o cadastro com sucesso e informar a confirmação do cadastro | API | Sim |
| 003 | Cadastro de usuário com o perfil de aluno não informando o nome da turma | Não deve realizar o cadastro no sistema e deve informar a obrigatoriedade do preenchimento da turma. | API | Sim |
| 004 | Cadastro de usuário com dados obrigatórios ausentes | Não deve realizar o cadastro no sistema e deve informar a obrigatoriedade do preenchimento de todos os campos solicitados | API | Sim |
| 005 | Cadastro de usuário com domínio de e-mail inválido | Não deve realizar o cadastro no sistema e deve informar que o domínio do e-mail é inválido | API | Sim |
| 006 | Cadastro de usuário com um e-mail em uso por outro usuário | Não deve realizar o cadastro no sistema e deve informar que o e-mail informado já está em uso | API | Sim |
| 007 | Login de aluno com credenciais válidas | Deve gerar um token JWT com sucesso válido por 24 horas | API | Sim |
| 008 | Login de administrador com credenciais válidas | Deve gerar um token JWT com sucesso válido por 24 horas | API | Sim |
| 009 | Login com ausência de credenciais | Não deve gerar um token JWT e deve informar que o preenchimento das credenciais são obrigatórias | API | Sim |
| 010 | Login com credenciais inválidas | Não deve gerar um token JWT e deve informar que as credenciais são inválidas | API | Sim |
| 011 | Operação protegida com token expirado | Deve ocorrer um erro com status code 401 ao executar operação informando que o token está expirado | API | Sim |
| 012 | Operação protegida com token inválido | Deve ocorrer um erro com status code 401 ao executar operação informando que o token é inválido | API | Sim |

### 3.2. US002: Gestão Completa de Desafios

| ID | Condição | Resultado Esperado | Camada | Automação |
| :--- | :--- | :--- | :--- | :--- |
| 013 | Criação de desafio por um usuário administrador informando todos os dados obrigatórios válidos | Deve criar o desafio com sucesso e disponibilizar para os alunos da turma vinculada ao desafio | API | Sim |
| 014 | Criação de desafio por um usuário administrador ao não informar todos os dados obrigatórios | Não deve criar o desafio e deve informar a obrigatoriedade do preenchimento de todos os dados solicitados | API | Sim |
| 015 | Criação de desafio por um usuário aluno informando todos os dados obrigatórios válidos | Não deve criar o desafio por perfil de usuário sem autorização para a operação | API | Sim |
| 016 | Criação de desafio sem autenticação de usuário | Não deve permitir a criação do desafio e deve informar acesso negado para a operação | API | Sim |
| 017 | Consulta de desafios por um usuário com perfil de aluno informando uma a turma que faz parte | Deve retornar todos os desafios cadastrados somente para a turma do aluno | API | Sim |
| 018 | Consulta de desafios por um usuário com perfil de aluno informando uma turma da qual não faz parte | Não deve retornar os desafios para a turma solicitada por não possuir vínculo com a turma | API | Sim |
| 019 | Consulta de desafios por para um usuário administrador | Deve retornar todos os desafios cadastrados da turma informada | API | Sim |
| 020 | Consulta de desafios por um usuário com perfil de aluno informando uma a turma que faz parte e que não possui desafios cadastrados | Deve informar que não existem desafios cadastrados para a turma informada | API | Sim |
| 021 | Consulta de desafios sem autenticação de usuário | Não deve permitir a consulta dos desafios e deve informar acesso negado para a operação | API | Sim |
| 022 | Edição de desafio cadastrado por um usuário com o perfil de administrador | Deve permitir a edição dos dados com sucesso e deve refletir as alterações para os alunos e administradores ao consultar os desafios disponíveis | API | Sim |
| 023 | Edição de desafio cadastrado por um usuário com o perfil de aluno | Não deve permitir a edição do desafio por perfil de usuário sem autorização para a operação | API | Sim |
| 024 | Edição de desafio cadastrado sem alteração dos dados já existentes | Deve permitir a edição dos dados com sucesso e deve refletir as alterações para os alunos e administradores ao consultar os desafios disponíveis | API | Sim |
| 025 | Edição de desafios sem autenticação de usuário | Não deve permitir a edição do desafio e deve informar acesso negado para a operação | API | Sim |
| 026 | Remoção de desafio existente por um usuário com perfil de administrador | Deve remover o desafio com sucesso e as alterações devem refletir para os alunos | API | Sim |
| 027 | Remoção de desafio existente por um usuário com perfil de aluno | Não deve permitir a exclusão do desafio por perfil de usuário sem autorização para a operação | API | Sim |
| 028 | Remoção de desafio não existente no sistema por um usuário com perfil de administrador | Não deve concluir a operação e deve informar que o desafio informado não existe | API | Sim |
| 029 | Remoção de desafio existente que possui cupons ativos para os alunos por um usuário com perfil de administrador | Não deve permitir a exclusão do desafio e deve informar que existem cupons ativos associados a alunos | API | Sim |
| 030 | Remoção de desafio sem autenticação de usuário | Não deve permitir a remoção do desafio e deve informar acesso negado para a operação | API | Sim |
| 031 | Criação de desafio informando que não existem cupons extras utilizando um perfil de administrador | Deve criar o desafio com sucesso e disponibilizar para os alunos da turma vinculada ao desafio | API | Sim |

### 3.3. US003: Conclusão de Desafios e Geração de Cupons

| ID | Condição | Resultado Esperado | Camada | Automação |
| :--- | :--- | :--- | :--- | :--- |
| 032 | Registro de conclusão do desafio informando todos os dados obrigatórios válidos e utilizando credenciais de um usuário administrador | Deve registrar a conclusão do desafio com sucesso e gerar um cupom para o aluno informado | API | Sim |
| 033 | Registro de conclusão do desafio informando o nome de um aluno não existente e utilizando credenciais de um usuário administrador | Não deve registrar a conclusão do desafio e deve informar que o nome do aluno informado não existe | API | Sim |
| 034 | Registro de conclusão do desafio informando o nome de um desafio não existente e utilizando credenciais de um usuário administrador | Não deve registrar a conclusão do desafio e deve informar que o nome do desafio não confere | API | Sim |
| 035 | Registro de conclusão do desafio ao não informar os dados obrigatórios utilizando credenciais de um usuário administrador | Não deve registrar a conclusão do desafio e deve informar que o preenchimento dos dados são obrigatórios | API | Sim |
| 036 | Registro de conclusão do desafio utilizando credenciais de um usuário com perfil de aluno | Não deve registrar a conclusão do desafio e deve informar acesso negado para a operação | API | Sim |
| 037 | Registro de conclusão do mesmo desafio que possui cupons extras habilitados para um mesmo aluno que já possui um cupom ativo | Deve registrar a conclusão do desafio com sucesso e gerar um novo cupom para o aluno informado | API | Sim |
| 038 | Registro de conclusão do mesmo desafio que não possui cupons extras habilitados para um mesmo aluno que já possui um cupom ativo | Não deve registrar a conclusão do desafio e deve informar que o desafio não possui cupons extras habilitados | API | Sim |
| 039 | Registro de conclusão do desafio sem informar o teamId utilizando credenciais de um usuário com perfil de administrador | Deve registrar a conclusão do desafio com sucesso e gerar um cupom para o aluno informado | API | Sim |
| 040 | Consulta de cupons gerados para um único aluno utilizando credenciais de um usuário administrador | Deve retornar todos os cupons cadastrados para o aluno informado | API | Sim |
| 041 | Consulta de cupons gerados para o aluno utilizando credenciais de um usuário com perfil de aluno | Deve retornar todos os cupons cadastrados para o aluno informado | API | Sim |
| 042 | Consulta de cupons gerados para o aluno tem mais de um desafio concluído | Deve retornar todos os cupons cadastrados para o aluno ordenados por data considerando que a primeira da lista deve ser o mais recente | API | Sim |
| 043 | Registro de conclusão de desafio para um nome de usuário administrador utilizando credenciais de administrador | Não deve permitir o registro da conclusão do desafio e deve informar que a operação é exclusiva para alunos | API | Sim |

### 3.4. US004: Gestão de Cupons e Visualização por Turma

| ID | Condição | Resultado Esperado | Camada | Automação |
| :--- | :--- | :--- | :--- | :--- |
| 044 | Consulta de cupons gerados para todos os alunos de uma mesma turma utilizando credenciais de um usuário administrador | Deve retornar todos os cupons cadastrados para os alunos da turma informada | API | Sim |
| 045 | Consulta de cupons gerados para todos os alunos de uma mesma turma utilizando credenciais de um usuário com perfil de aluno | Deve informar acesso negado para a operação | API | Sim |
| 046 | Consulta de cupons gerados para um outro aluno da mesma turma utilizando credenciais de um usuário com perfil de aluno | Deve informar acesso negado para a operação | API | Sim |
| 047 | Consulta de cupons para uma turma que não possui cupons cadastrados utilizando credenciais de um usuário com perfil de administrador | Deve retornar uma mensagem informando que nenhum cupom foi encontrado para a turma informada | API | Sim |
| 048 | Remoção de cupom existente por um usuário com perfil de administrador | Deve remover o cupom com sucesso e as alterações devem refletir para os alunos | API | Sim |
| 049 | Remoção de cupom existente por um usuário com perfil de aluno | Não deve permitir a remoção do cupom por perfil de usuário sem autorização para a operação | API | Sim |
| 050 | Remoção de cupom não existente no sistema por um usuário com perfil de administrador | Não deve concluir a operação e deve informar que o cupom informado não existe | API | Sim |
| 051 | Remoção de cupom sem autenticação de usuário | Não deve permitir a remoção do cupom e deve informar acesso negado para a operação | API | Sim |

### 3.5. US005: Gestão de Prêmios e Administração de Estudantes

| ID | Condição | Resultado Esperado | Camada | Automação |
| :--- | :--- | :--- | :--- | :--- |
| 052 | Cadastro de prêmio informando todos os dados obrigatórios válidos utilizando credenciais de um usuário administrador | Deve realizar o cadastro do prêmio com sucesso e disponibilizar a visualização para alunos e administradores | API | Sim |
| 053 | Cadastro de prêmio informando todos os dados obrigatórios válidos utilizando credenciais de um usuário aluno | Não deve realizar o cadastro do prêmio e deve informar que o usuário não possui autorização para executar a operação | API | Sim |
| 054 | Cadastro de prêmio informando todos os dados obrigatórios válidos sem autenticação de usuário | Não deve realizar o cadastro do prêmio e deve informar que o usuário não possui permissão para executar a operação | API | Sim |
| 055 | Cadastro de prêmio informando um título já existente | Não deve realizar o cadastro do prêmio e deve informar que já existe um prêmio com o título informado | API | Sim |
| 056 | Consulta de prêmios existentes por um usuário com perfil de administrador | Deve listar todos os prêmios cadastrados existentes | API | Sim |
| 057 | Consulta de prêmios existentes por um usuário com perfil de aluno | Deve listar todos os prêmios cadastrados existentes | API | Sim |
| 058 | Consulta de prêmios existentes por um usuário não cadastrado | Não deve realizar a consulta dos prêmios e deve informar que o usuário não possui permissão para executar a operação | API | Sim |
| 059 | Consulta de prêmios sem prêmios disponíveis | Deve retornar uma mensagem informando que não existe nenhum prêmio disponível no momento | API | Sim |
| 060 | Consulta de alunos cadastrados por um usuário com perfil de administrador | Deve listar todos os alunos cadastrados existentes | API | Sim |
| 061 | Consulta de alunos cadastrados por um usuário com perfil de aluno | Não deve listar os alunos cadastrados e deve informar que o usuário não possui autorização para executar a operação | API | Sim |
| 062 | Consulta de alunos cadastrados por um usuário não cadastrado | Não deve realizar a consulta dos alunos e deve informar que o usuário não possui permissão para executar a operação | API | Sim |
| 063 | Consulta de alunos cadastrados por turma por um usuário administrador | Deve listar todos os alunos cadastrados somente da turma informada | API | Sim |
| 064 | Consulta de alunos cadastrados por turma por um usuário com perfil de aluno | Não deve listar os alunos cadastrados por turma e deve informar que o usuário não possui autorização para executar a operação | API | Sim |
| 065 | Consulta de alunos por turma quando ainda não existem alunos cadastrados | Deve informar que não existe nenhum aluno cadastrado para a turma informada | API | Sim |
| 066 | Consulta de alunos quando ainda não existem alunos cadastrados | Deve informar que não existe nenhum aluno cadastrado | API |  Sim |

---

## 4. Missões de Teste Exploratório 🕵️‍♀️

**Explore as operações de gerenciamento de desafios**

**Com a Heurística de VADER com foco na validação de tipagem dos dados**

**Para descobrir se o software lida bem com situações onde o usuário tenta ações contrárias a regra de negócios**

---

## 5. Testes Não-Funcionais ⚙️

| Tipo | Teste | Resultado Esperado |
| :--- | :--- | :--- |
| Performance | Operação de cadastro de usuário com 100 usuários simultâneos | Tempo de resposta da API deve ser inferior a 2 segundos para o percentil de 95 |
| Performance | Operação de login de usuário com 100 usuários simultâneos | Tempo de resposta da API deve ser inferior a 2 segundos para o percentil de 95 |
| Performance | Operação de consulta de cupons com 100 usuários simultâneos | Tempo de resposta da API deve ser inferior a 2 segundos para o percentil de 95 |

---

## 6. Automação de Testes 🤖

| Ferramenta | Finalidade | Camada |
| :--- | :--- | :--- |
| Node.js | Ambiente de Execução JavaScript | API |
| SuperTest | Efetuar Requisições para API REST | API |
| Mochawesome para Relatórios | Gerar Relatórios do Resultado dos Testes | API |
| Mocha | Organização e Estrutura dos Testes | API |
| Chai | Asserções para o Resultado dos Testes | API |
| K6 | Automação de Testes de Performance | API |
| Dotenv | Estrutura de Variáveis de Ambiente | API |


---

## 7. Mapeamento dos Dados de Teste 🗺️

| Dado | Tipo | Reponsável | Status |
| :--- | :--- | :--- | :--- |
| Credenciais com Perfil de Estudante Ativo | Objeto de Usuário JSON | Analista de Testes de Software | Gerado em Tempo de Execução |
| Token JWT de Autenticação com Perfil de Estudante Ativo | String | Analista de Testes de Software | Gerado em Tempo de Execução |
| Credenciais com Perfil de Administrador Ativo | Objeto de Usuário JSON | Analista de Testes de Software | Gerado em Tempo de Execução |
| Token JWT de Autenticação com Perfil de Administrador Ativo | String | Analista de Testes de Software | Gerado em Tempo de Execução |
| ID de Desafios sem Cupom Extra | Int | Analista de Testes de Software | Gerado em Tempo de Execução |
| ID de Desafios com Cupom Extra | Int | Analista de Testes de Software | Gerado em Tempo de Execução |
| ID TeamID do Aluno | Int | Analista de Testes de Software | Gerado em Tempo de Execução |
| ID de Turmas Ativos | String | Analista de Testes de Software | Gerado em Tempo de Execução |
| ID de Alunos Ativos | Int | Analista de Testes de Software | Gerado em Tempo de Execução |
---

## 8. Defeitos Conhecidos 🐞
São possíveis defeitos que possam ser encontrados durante a execução dos testes

| ID | Defeito | Camada |
| :--- | :--- | :--- |
| 001  | Permissão de cadastro com domínio de e-mail iválido | API |
| 002  | Mensagens de erros ausentes ou genéricas | API |
| 003  | Falhas de autenticação ou autorização | API |
| 004  | Falta de tratamento de exceções | API |