## 📄 Condições de Teste - API MentorPoints

Este documento detalha as condições de teste para a API MentorPoints, modeladas com base na norma ISO-29119-3.

---

### 📧 RN01 - Email deve ser único no sistema

| ID | Condição de Teste | Prioridade |
|:---|:---|:---|
| 1 | Validar cadastro de e-mail com domínio válido | Alto |
| 2 | Validar cadastro de e-mail com domínio inválido | Alto |
| 3 | Validar cadastro de e-mail já existente | Alto |

---

### 🧑‍🎓 RN02 - Alunos devem ter turma obrigatória, administradores não

| ID | Condição de Teste | Prioridade |
|:---|:---|:---|
| 1 | Validar cadastro de aluno com a informação da turma | Alto |
| 2 | Validar cadastro de aluno sem a informação da turma | Alto |
| 3 | Validar cadastro de administrador sem a informação da turma | Alto |
| 4 | Validar cadastro de administrador com a informação da turma | Médio |

---

### 🔒 RN03 - Senhas são criptografadas e nunca expostas

| ID | Condição de Teste | Prioridade |
|:---|:---|:---|
| 1 | Validar que senhas são expostas em nenhuma operação | Alta |

---

### 🔑 RN04 - Token JWT válido por 24 horas para autenticação

| ID | Condição de Teste | Prioridade |
|:---|:---|:---|
| 1 | Validar impossibilidade de execução das operações de administrador com um token expirado | Alta |
| 2 | Validar impossibilidade de execução das operações de estudante com um token expirado | Alta |

---

### 🏆 RN07 & RN08 - Desafios e Turmas
* **RN07**: Desafios devem ter título, descrição e turma.
* **RN08**: Cada desafio pertence a uma turma específica.

| ID | Condição de Teste | Prioridade |
|:---|:---|:---|
| 1 | Validar tentativa de cadastro de desafio ao não enviar todos os dados obrigatórios (Título, descrição e turma) | Alto |
| 2 | Validar tentativa de cadastro de desafio ao não enviar somente um dos dados obrigatórios (Título, descrição ou turma) | Médio |
| 3 | Validar cadastro de desafio com sucesso ao enviar todos os dados obrigatórios (Título, descrição e turma) | Alto |
| 4 | Validar cadastro do mesmo desafio para turmas diferentes | Médio |
| 5 | Validar tentativa de cadastrar mais um vez o mesmo desafio para a mesma turma (Dados duplicados) | Médio |

---

### ✅ RN09 & RN17 - Conclusão de Desafio
* **RN09**: Conclusão de desafio requer: usuário, desafio e título (validação de segurança).
* **RN17**: Título do desafio deve ser confirmado na conclusão (evita erros).

| ID | Condição de Teste | Prioridade |
|:---|:---|:---|
| 1 | Validar tentativa de conclusão de desafio ao não enviar um dos dados requeridos (Usuário, nome do desafio ou título) | Alto |
| 2 | Validar tentativa de conclusão de desafio ao enviar o nome do título do desafio diferente do nome que foi cadastrado | Alto |
| 3 | Validar tentativa de conclusão de desafio ao enviar o nome de usuário não cadastrado no sistema | Médio |
| 4 | Validar tentativa de conclusão de desafio ao enviar o id de identificação do desafio não cadastrado no sistema | Médio |

---

### 🎟️ RN10, RN11 & RN12 - Geração de Cupom
* **RN10**: Cupom é gerado automaticamente na conclusão válida.
* **RN11**: Cupons são criados APENAS pela conclusão de desafios.
* **RN12**: Cada cupom vincula: usuário + desafio + equipe (opcional).

| ID | Condição de Teste | Prioridade |
|:---|:---|:---|
| 1 | Validar que um único cupom é gerado com sucesso para os dados do usuário informado ao finalizar um desafio com dados válidos | Alto |
| 2 | Validar que não é gerado um cupom ao finalizar um desafio com o envio de dados inexistentes | Médio |
| 3 | Validar que é possível gerar um novo cupom ao finalizar mais de uma vez o mesmo desafio (Cupom extra) | Alto |
| 4 | Validar impossibilidade de gerar um cupom para um usuário administrador | Médio |

---

### 📜 RN13 & RN14 - Listagem de Cupons
* **RN13**: Listagem por turma inclui nome do aluno.
* **RN14**: Administradores nunca aparecem em listagens de cupons.

| ID | Condição de Teste | Prioridade |
|:---|:---|:---|
| 1 | Validar retorno dos dados de somente alunos com cupons cadastrados para a turma mencionada na lista | Alto |
| 2 | Validar que dados de administradores não são retornados na lista de cupons cadastrados | Alto