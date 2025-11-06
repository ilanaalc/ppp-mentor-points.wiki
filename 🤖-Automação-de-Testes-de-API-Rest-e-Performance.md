# 🧪 Guia de Execução de Testes - PPP Mentor Points

Este documento fornece instruções completas para execução dos testes de API e performance do projeto PPP Mentor Points, uma API Rest para gerenciar ações que geram cupons para alunos.

## 📁 Estrutura das Pastas de Testes

```
ppp-mentor-points/
├── .github/
│   └── workflows/
│       └── main.yml                 # Pipeline CI/CD dos testes
├── config/
│   └── config.local.json            # Configurações locais (base URL)
├── fixtures/
│   ├── postCadastroAdmin.json       # Dados para cadastro de admin
│   ├── postCadastroAluno.json       # Dados para cadastro de aluno
│   ├── postDesafiosComCupomExtra.json   # Dados para desafios com cupom extra
│   ├── postDesafiosSemCupomExtra.json   # Dados para desafios sem cupom extra
│   ├── postLoginAdmin.json          # Dados para login de admin
│   ├── postLoginAluno.json          # Dados para login de aluno
│   └── postPremio.json              # Dados para cadastro de prêmios
├── helpers/
│   ├── cadastrarDesafio.js          # Helper para cadastro de desafios
│   ├── cadastrarPremio.js           # Helper para cadastro de prêmios
│   ├── cadastrarUsuario.js          # Helper para cadastro de usuários
│   ├── cadastrarUsuarioK6.js        # Helper para cadastro de usuário no K6
│   └── gerarToken.js                # Helper para geração de tokens
├── mochawesome-report/
│   ├── mochawesome.html             # Relatório HTML dos testes
│   ├── mochawesome.json             # Dados do relatório em JSON
│   └── assets/                      # Assets do relatório (CSS/JS)
├── performance/
│   ├── loadPostUsersLogin.test.js   # Teste de performance para login
│   └── loadPostUsersRegister.test.js # Teste de performance para cadastro
├── tests/
│   ├── deleteChallenges.test.js     # Testes de remoção de desafios
│   ├── deleteCouponsId.test.js      # Testes de remoção de cupons
│   ├── getAdminStudents.test.js     # Testes de consulta de alunos
│   ├── getAdminStudentsClassId.test.js # Testes consulta de alunos por turma
│   ├── getChallenges.test.js        # Testes de consulta de desafios
│   ├── getCouponsClassId.test.js    # Testes de consulta de cupons por turma
│   ├── getCouponsUserId.test.js     # Testes de consulta de cupons por usuário
│   ├── getPrizes.test.js            # Testes de consulta de prêmios
│   ├── postChallenges.test.js       # Testes de criação de desafios
│   ├── postChallengesComplete.test.js # Testes de conclusão de desafios
│   ├── postPrizes.test.js           # Testes de criação de prêmios
│   ├── postUsersLogin.test.js       # Testes de login
│   ├── postUsersRegister.test.js    # Testes de cadastro
│   └── putChallenges.test.js        # Testes de atualização de desafios
└── utils/
    └── variaveis.js                 # Utilitários para variáveis de ambiente
```

## ⚙️ Pré-requisitos

### 1. Configuração do Ambiente

Antes de executar os testes, é **obrigatório** criar um arquivo `.env` na raiz do projeto:

```bash
# .env
API_BASE_URL=http://localhost:3000
```

### 2. Instalação das Dependências

```bash
npm install
```

### 3. Iniciar a API (se necessário)

```bash
npm run dev
```

## 🔬 Execução dos Testes de API

### Executar Todos os Testes

```bash
npm run test
```

Este comando executa todos os testes da pasta `tests/` usando Mocha e gera automaticamente um relatório Mochawesome.

### Executar Testes Específicos

```bash
# Executar apenas testes de login
npx mocha tests/postUsersLogin.test.js --reporter mochawesome

# Executar testes sem relatório
npx mocha tests/postUsersLogin.test.js
```

### Estrutura dos Testes de API

Os testes utilizam:
- **Mocha** como framework de testes
- **Chai** para assertions
- **Supertest** para requisições HTTP
- **Helpers** para preparação de dados
- **Fixtures** para dados de teste padronizados

## ⚡ Execução dos Testes de Performance

### Pré-requisitos para Performance

Instalar o K6:

```bash
# Windows (usando winget)
winget install k6

# Ou usando chocolatey
choco install k6

# Linux/macOS
brew install k6
```

### Executar Testes de Performance COM Relatório

```bash
# Teste de performance para login com relatório HTML
K6_WEB_DASHBOARD=true K6_WEB_DASHBOARD_EXPORT=html-report.html k6 run performance/loadPostUsersLogin.test.js

# Teste de performance para cadastro com relatório HTML
K6_WEB_DASHBOARD=true K6_WEB_DASHBOARD_EXPORT=html-report.html k6 run performance/loadPostUsersRegister.test.js

```

### Executar Testes de Performance SEM Relatório

```bash
# Execução simples - apenas output no console
k6 run performance/loadPostUsersLogin.test.js

k6 run performance/loadPostUsersRegister.test.js
```

### Configurações dos Testes de Performance

Os testes de performance estão configurados com:
- **10 usuários virtuais (VUs)**
- **Duração de 30 segundos**
- **Thresholds de performance:**
  - 95% das requisições devem ter duração < 2000ms
  - Taxa de falha < 1%

## 📊 Relatórios com Mochawesome

### Localização dos Relatórios

Após executar os testes de API, os relatórios são gerados em:

```
mochawesome-report/
├── mochawesome.html     # Relatório visual completo
├── mochawesome.json     # Dados estruturados do relatório
└── assets/              # Recursos CSS/JS do relatório
```

### Visualizar Relatórios

```bash
# Abrir relatório HTML no navegador padrão
start mochawesome-report/mochawesome.html

# Ou navegue até o arquivo e abra manualmente
```

### Características do Relatório Mochawesome

- **Interface visual** com gráficos e estatísticas
- **Detalhamento** de cada teste executado
- **Tempo de execução** de cada caso de teste
- **Status** (passou/falhou) com detalhes dos erros
- **Filtros** para navegar pelos resultados
- **Export** em formato JSON para integração com outras ferramentas

## 🚀 Integração CI/CD

### Pipeline de Testes Automatizados

O projeto inclui uma pipeline CI/CD configurada no GitHub Actions (`.github/workflows/main.yml`) que:

#### Triggers
- **Push** para a branch `main`
- **Pull Requests** para a branch `main`

#### Etapas da Pipeline

1. **Checkout do Repositório**
   ```yaml
   - uses: actions/checkout@v4
   ```

2. **Instalação de Dependências**
   ```bash
   npm install
   ```

3. **Inicialização do Servidor**
   ```bash
   npm run dev &
   ```

4. **Execução dos Testes**
   ```bash
   npm run test
   ```

#### Variáveis de Ambiente

A pipeline utiliza:
```yaml
env:
  API_BASE_URL: 'http://localhost:3000'
```

### Monitoramento Contínuo

- **Execução automática** em cada push/PR
- **Feedback imediato** sobre a qualidade do código
- **Bloqueio de merges** em caso de falha nos testes
- **Histórico de execuções** disponível no GitHub Actions

## 🛠️ Comandos Úteis

```bash
# Instalar dependências
npm install

# Executar API em desenvolvimento
npm run dev

# Executar todos os testes de API
npm run test

# Executar testes específicos
npx mocha tests/nomeDoTeste.test.js

# Executar testes de performance
k6 run performance/loadPostUsersLogin.test.js

# Gerar relatório de performance
K6_WEB_DASHBOARD=true K6_WEB_DASHBOARD_EXPORT=html-report.html k6 run script.js
```

## 📈 Métricas e Thresholds

### Testes de API
- **Cobertura de endpoints** principais da aplicação
- **Validação de status codes** e estrutura de resposta
- **Testes de autenticação** e autorização
- **Validação de dados** de entrada e saída

### Testes de Performance
- **Latência P95** < 2000ms
- **Taxa de erro** < 1%
- **Throughput** com 10 usuários simultâneos
- **Duração do teste** de 30 segundos

---

**Nota:** Este projeto faz parte de um portfólio pessoal demonstrando competências em automação de testes, qualidade de software e integração contínua.