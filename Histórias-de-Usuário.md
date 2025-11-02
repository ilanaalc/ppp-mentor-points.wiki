# 📚 User Stories - Sistema MentorPoints

> **Épico**: Sistema MentorPoints - Plataforma de Gamificação Educacional  
> **Objetivo**: Desenvolver um sistema completo que permita administradores gerenciarem desafios educacionais e alunos acumularem cupons através da conclusão desses desafios, criando um ambiente gamificado de aprendizado.

## 📋 **Resumo das Funcionalidades do Sistema**

### **Funcionalidade 1 - Autenticação e Controle de Acesso**
- Cadastro diferenciado por perfil (aluno/administrador)
- Login seguro com JWT
- Controle de sessão e permissões

### **Funcionalidade 2 - Gestão de Desafios Educacionais**
- CRUD completo de desafios por administradores
- Visualização filtrada por turma para alunos
- Organização por turma específica

### **Funcionalidade 3 - Sistema de Gamificação**
- Registro de conclusões de desafios
- Geração automática de cupons
- Validação de integridade nos registros

### **Funcionalidade 4 - Acompanhamento de Progresso**
- Visualização individual e coletiva de cupons
- Gestão administrativa de cupons
- Relatórios por turma

### **Funcionalidade 5 - Sistema de Recompensas e Administração**
- Catálogo de prêmios disponíveis
- Gestão de estudantes por turma
- Funcionalidades administrativas completas

---

## **US001 - Gestão de Autenticação e Usuários**
**Como** um usuário do sistema (aluno ou administrador)  
**Eu quero** me cadastrar e fazer login no sistema  
**Para que** eu possa acessar as funcionalidades disponíveis conforme meu perfil  

#### Critérios de Aceite:
- O sistema deve permitir cadastro de alunos com nome, email, senha e turma obrigatória
- O sistema deve permitir cadastro de administradores com nome, email e senha (turma opcional)
- Email deve ser único no sistema
- Senhas devem ser criptografadas antes do armazenamento
- Login deve validar credenciais e gerar token JWT válido por 24 horas
- Token deve conter informações do usuário (id, nome, email, perfil)
- Sistema deve controlar acesso baseado no perfil (aluno/administrador)

#### Cenários de Exemplo:
```gherkin
Cenário 1: Cadastro de aluno com sucesso
  Dado que eu sou um novo aluno
  Quando eu forneço nome "João Silva", email "joao@email.com", senha "123456" e turma "A1"
  Então minha conta deve ser criada com sucesso como aluno
  E eu devo receber uma confirmação de cadastro

Cenário 2: Cadastro de administrador com sucesso
  Dado que eu sou um novo administrador
  Quando eu forneço nome "Admin Silva", email "admin@email.com", senha "admin123" e marco como administrador
  Então minha conta deve ser criada com sucesso como administrador
  E o campo turma deve permanecer opcional

Cenário 3: Login com credenciais válidas
  Dado que eu possuo uma conta com email "joao@email.com" e senha "123456"
  Quando eu forneço essas credenciais no login
  Então devo ser autenticado com sucesso
  E devo receber um token JWT válido por 24 horas
  E devo ter acesso às funcionalidades do meu perfil

Cenário 4: Tentativa de cadastro com email duplicado
  Dado que já existe um usuário com email "joao@email.com"
  Quando eu tento me cadastrar com o mesmo email
  Então devo receber uma mensagem de erro "Email já está em uso"
  E o cadastro não deve ser realizado

Cenário 5: Login com credenciais inválidas
  Dado que eu forneço email "joao@email.com" e senha incorreta "senhaerrada"
  Quando eu tento fazer login
  Então devo receber uma mensagem de erro "Credenciais inválidas"
  E não devo receber token de acesso

Cenário 6: Acesso com token expirado
  Dado que eu possuo um token JWT expirado (mais de 24 horas)
  Quando eu faço uma requisição para operação protegida
  Então devo receber uma mensagem de erro "Token expirado"
  E devo ser redirecionado para fazer login novamente
```

---

## **US002 - Gestão Completa de Desafios**
**Como** um administrador e aluno do sistema  
**Eu quero** gerenciar e visualizar desafios educacionais  
**Para que** possamos criar atividades engajantes e os alunos possam participar delas  

#### Critérios de Aceite:
- Administradores podem criar desafios com título, descrição e turma específica
- Administradores podem editar e remover desafios existentes
- Alunos podem visualizar apenas desafios de sua própria turma
- Administradores podem visualizar desafios de qualquer turma
- Cada desafio deve ter título único e descrição obrigatória
- Sistema deve validar se desafio existe antes de editar/remover
- Desafios devem estar ordenados por data de criação (mais recentes primeiro)

#### Cenários de Exemplo:
```gherkin
Cenário 1: Administrador cria desafio com sucesso
  Dado que eu sou um administrador logado
  Quando eu crio um desafio com título "Exercício de Matemática", descrição "Resolver 10 problemas de álgebra" e turma "A1"
  Então o desafio deve ser criado com sucesso
  E deve estar disponível para visualização pelos alunos da turma A1
  E deve receber um ID único

Cenário 2: Aluno visualiza desafios da própria turma
  Dado que eu sou um aluno da turma "A1"
  E existem desafios criados para a turma "A1" e "B2"
  Quando eu acesso a lista de desafios
  Então devo ver apenas os desafios da turma "A1"
  E não devo ver desafios de outras turmas

Cenário 3: Administrador edita desafio existente
  Dado que eu sou um administrador logado
  E existe um desafio com ID 1
  Quando eu altero o título para "Exercício de Matemática Avançada"
  Então o desafio deve ser atualizado com sucesso
  E as alterações devem ser visíveis para os alunos

Cenário 4: Administrador remove desafio
  Dado que eu sou um administrador logado
  E existe um desafio com ID 1
  Quando eu removo o desafio
  Então o desafio deve ser excluído permanentemente
  E não deve mais aparecer na listagem
  E cupons já gerados devem ser mantidos

Cenário 5: Tentativa de acesso não autorizado
  Dado que eu sou um aluno logado
  Quando eu tento criar, editar ou remover um desafio
  Então devo receber uma mensagem de erro "Acesso negado"
  E a operação não deve ser realizada

Cenário 6: Turma sem desafios disponíveis
  Dado que eu sou um aluno da turma "B2"
  E não existem desafios criados para a turma "B2"
  Quando eu acesso a lista de desafios
  Então devo ver uma mensagem "Nenhum desafio disponível para sua turma"
```

---

## **US003 - Sistema de Conclusão de Desafios e Geração de Cupons**
**Como** um administrador e aluno do sistema  
**Eu quero** registrar conclusões de desafios e visualizar cupons gerados  
**Para que** possamos acompanhar o progresso dos alunos e suas conquistas  

#### Critérios de Aceite:
- Apenas administradores podem registrar conclusão de desafios
- Para registrar conclusão, deve informar: usuário, desafio e título do desafio (validação)
- Sistema deve gerar automaticamente um cupom na conclusão válida
- Se o usuário possui teamId, deve ser incluído automaticamente no cupom
- Alunos podem visualizar apenas seus próprios cupons
- Administradores podem visualizar cupons de qualquer usuário
- Cupons devem mostrar desafio relacionado e data de obtenção
- Sistema deve validar se usuário e desafio existem antes de registrar

#### Cenários de Exemplo:
```gherkin
Cenário 1: Administrador registra conclusão com sucesso
  Dado que eu sou um administrador logado
  E existe um aluno com ID 2 na turma "A1"
  E existe um desafio com ID 1 com título "Exercício de Matemática" para a turma "A1"
  Quando eu registro que o aluno concluiu o desafio informando o título correto
  Então a conclusão deve ser registrada com sucesso
  E um cupom deve ser gerado automaticamente para o aluno
  E o cupom deve estar vinculado ao aluno e ao desafio

Cenário 2: Validação de título do desafio
  Dado que eu sou um administrador logado
  E existe um aluno com ID 2 e um desafio com ID 1 com título "Exercício de Matemática"
  Quando eu registro a conclusão com título incorreto "Título Errado"
  Então devo receber uma mensagem de erro "Título do desafio não confere"
  E nenhum cupom deve ser gerado

Cenário 3: Aluno visualiza seus próprios cupons
  Dado que eu sou um aluno logado com ID 2
  E eu possuo 3 cupons conquistados
  Quando eu acesso minha lista de cupons
  Então devo ver todos os meus 3 cupons
  E cada cupom deve mostrar o desafio relacionado e data de obtenção
  E devem estar ordenados por data (mais recentes primeiro)

Cenário 4: Administrador visualiza cupons de um aluno
  Dado que eu sou um administrador logado
  Quando eu consulto os cupons do aluno com ID 2
  Então devo ver todos os cupons deste aluno
  E devo ter opção para remover cupons se necessário

Cenário 5: Inclusão automática de teamId
  Dado que um aluno possui teamId cadastrado
  E eu sou um administrador registrando uma conclusão
  Quando eu não informo teamId na conclusão
  Então o sistema deve buscar automaticamente o teamId do usuário
  E incluir no cupom gerado

Cenário 6: Tentativa de registro sem autorização
  Dado que eu sou um aluno logado
  Quando eu tento registrar minha própria conclusão de desafio
  Então devo receber uma mensagem de erro "Acesso negado"
  E nenhum cupom deve ser gerado
```

---

## **US004 - Gestão de Cupons e Visualização por Turma**
**Como** um usuário do sistema (aluno ou administrador)  
**Eu quero** visualizar e gerenciar cupons individuais e por turma  
**Para que** eu possa acompanhar conquistas pessoais e coletivas da turma  

#### Critérios de Aceite:
- Qualquer usuário autenticado pode visualizar cupons por turma
- Listagem por turma deve incluir nome do aluno para cada cupom
- Administradores nunca devem aparecer nas listagens de cupons
- Cupons devem estar ordenados por data de obtenção (mais recentes primeiro)
- Apenas administradores podem remover cupons
- Remoção de cupom deve ser permanente e registrada para auditoria
- Sistema deve validar se cupom existe antes de remover

#### Cenários de Exemplo:
```gherkin
Cenário 1: Visualização de cupons da turma
  Dado que eu sou um usuário autenticado
  E existem alunos na turma "A1" com cupons
  Quando eu consulto os cupons da turma "A1"
  Então devo ver todos os cupons dos alunos desta turma
  E cada cupom deve mostrar o nome do aluno e desafio relacionado
  E administradores não devem aparecer na lista

Cenário 2: Turma sem cupons
  Dado que eu consulto uma turma "B2"
  E nenhum aluno desta turma possui cupons
  Quando eu acesso a lista de cupons da turma
  Então devo ver uma mensagem "Nenhum cupom encontrado para esta turma"

Cenário 3: Administrador remove cupom com sucesso
  Dado que eu sou um administrador logado
  E existe um cupom com ID 5
  Quando eu removo o cupom
  Então o cupom deve ser excluído permanentemente
  E não deve mais aparecer nas listagens
  E a ação deve ser registrada para auditoria

Cenário 4: Filtro automático de administradores
  Dado que existe um administrador com cupons (cenário improvável)
  Quando eu consulto cupons de qualquer turma
  Então cupons de administradores não devem aparecer na listagem
  E apenas cupons de alunos devem ser exibidos

Cenário 5: Tentativa de remoção sem autorização
  Dado que eu sou um aluno logado
  Quando eu tento remover qualquer cupom
  Então devo receber uma mensagem de erro "Acesso negado"
  E o cupom não deve ser removido

Cenário 6: Tentativa de remover cupom inexistente
  Dado que eu sou um administrador logado
  Quando eu tento remover um cupom com ID 999 que não existe
  Então devo receber uma mensagem de erro "Cupom não encontrado"
  E nenhuma operação deve ser realizada
```

---

## **US005 - Sistema de Prêmios e Administração de Estudantes**
**Como** um usuário do sistema (aluno ou administrador)  
**Eu quero** visualizar prêmios disponíveis e gerenciar informações de estudantes  
**Para que** eu possa conhecer as recompensas possíveis e administrar o sistema educacional  

#### Critérios de Aceite:
- Qualquer usuário autenticado pode visualizar prêmios disponíveis
- Prêmios devem mostrar nome e descrição detalhada
- Apenas administradores podem criar novos prêmios
- Nome do prêmio deve ser único no sistema
- Apenas administradores podem listar todos os alunos cadastrados
- Administradores podem filtrar alunos por turma específica
- Listagem de alunos deve mostrar nome, email e turma
- Administradores não devem aparecer em listagens de alunos
- Listas devem estar ordenadas por nome

#### Cenários de Exemplo:
```gherkin
Cenário 1: Qualquer usuário visualiza prêmios
  Dado que eu sou um usuário autenticado (aluno ou administrador)
  E existem prêmios cadastrados no sistema
  Quando eu acesso a lista de prêmios
  Então devo ver todos os prêmios disponíveis
  E cada prêmio deve mostrar nome e descrição completa

Cenário 2: Administrador cria novo prêmio
  Dado que eu sou um administrador logado
  Quando eu crio um prêmio com nome "Smartphone" e descrição "iPhone 15 Pro Max 256GB"
  Então o prêmio deve ser criado com sucesso
  E deve estar disponível para visualização por todos os usuários
  E deve receber um ID único

Cenário 3: Tentativa de criar prêmio com nome duplicado
  Dado que já existe um prêmio com nome "Smartphone"
  E eu sou um administrador logado
  Quando eu tento criar outro prêmio com o mesmo nome
  Então devo receber uma mensagem de erro "Nome do prêmio já existe"
  E o prêmio não deve ser criado

Cenário 4: Administrador lista todos os alunos
  Dado que eu sou um administrador logado
  E existem alunos cadastrados no sistema
  Quando eu acesso a lista completa de alunos
  Então devo ver todos os alunos com nome, email e turma
  E administradores não devem aparecer na lista
  E a lista deve estar ordenada por nome

Cenário 5: Administrador filtra alunos por turma
  Dado que eu sou um administrador logado
  E existem alunos na turma "A1"
  Quando eu consulto alunos da turma "A1"
  Então devo ver apenas alunos desta turma
  E cada aluno deve mostrar nome, email e turma
  E a lista deve estar ordenada por nome

Cenário 6: Aluno tenta acessar funcionalidades administrativas
  Dado que eu sou um aluno logado
  Quando eu tento criar prêmios ou listar outros alunos
  Então devo receber uma mensagem de erro "Acesso negado"
  E as operações não devem ser realizadas

Cenário 7: Sistema sem dados cadastrados
  Dado que não existem prêmios cadastrados
  Quando qualquer usuário acessa a lista de prêmios
  Então deve ver uma mensagem "Nenhum prêmio disponível no momento"

  E dado que não existem alunos cadastrados
  Quando um administrador acessa a lista de alunos
  Então deve ver uma mensagem "Nenhum aluno cadastrado"
```

## 🚀 **Requisitos Não Funcionais**

### **Performance e Testes de Carga**
- Sistema deve suportar até 100 usuários simultâneos sem degradação de performance
- Tempo de resposta das APIs deve ser inferior a 2 segundos para 95% das requisições
- Sistema deve manter estabilidade durante testes de carga de 30 minutos
- Banco de dados deve suportar operações concorrentes de leitura e escrita
- Testes de stress devem validar comportamento com 150% da carga esperada

*Documento gerado para fins de portfólio e planejamento de testes - Sistema MentorPoints v1.0*  
*Data: 02 de novembro de 2025*  