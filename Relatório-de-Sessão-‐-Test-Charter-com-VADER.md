# 📝 Relatório de Sessão: Mentor Points API Desafios

Este relatório foi elaborado seguindo a metodologia **Session-Based Test Management (SBTM)**, inspirada no artigo de John Bach (2001), e documenta a exploração e validação das operações da funcionalidade de desafios na API *Mentor Points*.

## ℹ️ Detalhes da Sessão

| Data e Hora do Início | Nome do Testador | Operação | Tamanho da Sessão |
| :--- | :--- | :--- | :--- |
| 05 de Novembro de 2025 - 17H30 | Ilana Alcantara | Desafios Mentor Points | 30 minutos |

---

## 🧭 Test Charter

**Explore as operações de gerenciamento de desafios**

**Com a Heurística de VADER com foco na validação de tipagem dos dados**

**Para descobrir se o software lida bem com situações onde o usuário tenta ações contrárias a regra de negócios**

---

## 📌 Notas da Sessão (Riscos e Informações)

As notas podem ser **(I)**nformações ou **(R)**iscos.

* **(I)** Ao executar as operações POST /challenges, PUT /challenges/{id} e POST /challenges/complete informando uma tipagem de dado diferente do esperado, como o envio do tipo de dado number ao invés de string para todos os campos, retornou erro com status code 400 Bad Request e no response uma mensagem não amigável.
* **(R)** Ao executar a operação GET /challenges/{classId} para consultar os desafios disponíveis por turma informando os caracteres minúsculos, por mais que exista desafios criados para a turma, é retornada uma lista vazia.
    * **Impacto:** Isso pode gerar confusão quanto a consulta dos dados, é importante que a fonte da informação se mantenha independente do formato do texto.
* **(R)** É possível criar o mesmo desafio para uma mesma turma ao informar o formato de texto diferente do anterior, se o desafio foi criado informando o nome da turma "t2" e após isso eu crio o mesmo desafio informando o nome da turma "T2", não é realizado a validação que já existe um desafio criado para aquela turma, isso pelo o fato de ter informado o formato de texto maiúsculo/minúsculo diferente do anterior.
    * **Impacto:** Gerando duplicidade de informação para a mesma turma e confusão para os usuários que consomem dessa informação.

---

## 🐞 Defeitos Identificados

1.  Só estão sendo retornados os desafios cadastrados para uma turma na operação GET /challenges/{classId} quando informado exatamente o nome da turma cadastrada, sem diferenças de letras maiúsculas para minúsculas.

---

## ❓ Perguntas de Acompanhamento

1.  No cadastro do usuário com o perfil de aluno, o nome da turma deve ter uma conversão automática para manter um padrão de letras maiúsculas para minúsculas e se adequar para a consulta de desafios?

---

**Fonte do Material:** Template extraído do módulo de modelagem, documentação e execução de testes da mentoria em testes de software do Júlio de Lima. 