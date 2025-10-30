A Heuristica de VADER se baseia em um modelo para testes de API que se baseia em Verbs (Verbos), Authorization (Autorização), Data (Dados), Errors (Erros) e Responsiveness (Capacidade de resposta). Com isso, além das validações quanto as regras de negócio da API Mentor Points, foram considerados as seguintes validações:

1 V - Envio de métodos não esperados para as operações (POST como PUT/ POST como DELETE)
2 A - Utilização de operações com tokens inválidos/não autorizados 
3 D - Envio de corpo da requisição com formato de dados fora do especificado (string como number / boolean como string)
4 E - Erros coerentes com ação - Status code 400 para erros de usuário e 500 para erros de servidor
5 R - Tempo de resposta para múltilplas ações simultêneas na execução das operações 

## 🎯 Estratégia de Teste: Aplicação da Heurística VADER

Para garantir a qualidade, segurança e robustez da API MentorPoints, adotei a Heurística VADER (Verbs, Authorization, Data, Errors, Responsiveness) como guia para a exploração e o planejamento de testes.

Essa abordagem complementa a validação das Regras de Negócio (RNs) e permite cobrir áreas críticas que poderiam ser negligenciadas.

---

### 1. ⚙️ V - Verbs (Verbos / Métodos HTTP)
* **Foco Estratégico:** Garantir a correta utilização de cada método HTTP nas rotas da API (GET, POST, PUT, DELETE).
* **Validação Principal:** Testes de segurança para verificar se a API rejeita métodos não permitidos em uma rota específica (Ex: tentar usar `POST` em uma rota de consulta).

### 2. 🔑 A - Authorization (Autorização)
* **Foco Estratégico:** Testar o controle de acesso e o permissionamento, garantindo que o usuário correto (Aluno ou Admin) possa realizar apenas as operações definidas para seu perfil.
* **Validação Principal:** Executar testes com tokens válidos, expirados (RN04) e inválidos, além de forçar acesso de perfis de menor privilégio (Aluno) a recursos exclusivos de Administrador, esperando Status Codes de erro de segurança (`401` ou `403`).

### 3. 💾 D - Data (Dados)
* **Foco Estratégico:** Avaliar a resiliência da API a entradas de dados inesperadas e garantir a integridade das informações persistidas.
* **Validação Principal:** Envio de dados malformados, tipos de dados incorretos (Ex: `number` em vez de `string`) e campos excessivamente longos. O foco é confirmar que a API trata e rejeita essas entradas de forma segura.

### 4. 💥 E - Errors (Erros)
* **Foco Estratégico:** Garantir que a API se comunica de forma clara e segura ao lidar com falhas.
* **Validação Principal:** Verificar a coerência dos Status Codes retornados (Ex: `400 Bad Request` para erros de cliente/validação, `5xx` para falhas do servidor) e a qualidade das mensagens de erro, impedindo a exposição de detalhes internos do sistema.

### 5. ⏱️ R - Responsiveness (Capacidade de Resposta)
* **Foco Estratégico:** Avaliar o desempenho e a estabilidade da API sob condições de estresse.
* **Validação Principal:** Análise do tempo de resposta de operações críticas e testes de concorrência em endpoints sensíveis (Ex: conclusão de desafio/geração de cupom), garantindo a estabilidade e a integridade transacional do sistema.