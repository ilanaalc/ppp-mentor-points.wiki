# 🔎 Resultado da Execução dos Testes de Software e Defeitos Encontrados


## ⚙️ Testes de Software para Execução 
### US001: Gestão de Autenticação e Usuário

| ID | Condição | Resultado Esperado | Camada | Sim | Não |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 001 | Cadastro de usuário com o perfil de aluno informando todos os dados obrigatórios válidos | Deve realizar o cadastro com sucesso e informar a confirmação do cadastro | API | X |
| 002 | Cadastro de usuário com o perfil de administrador informando todos os dados obrigatórios válidos | Deve realizar o cadastro com sucesso e informar a confirmação do cadastro | API | X |
| 003 | Cadastro de usuário com o perfil de aluno não informando o nome da turma | Não deve realizar o cadastro no sistema e deve informar a obrigatoriedade do preenchimento da turma. | API | X |
| 004 | Cadastro de usuário com dados obrigatórios ausentes | Não deve realizar o cadastro no sistema e deve informar a obrigatoriedade do preenchimento de todos os campos solicitados | API | X |
| 005 | Cadastro de usuário com domínio de e-mail inválido | Não deve realizar o cadastro no sistema e deve informar que o domínio do e-mail é inválido | API | | X |
| 006 | Cadastro de usuário com um e-mail em uso por outro usuário | Não deve realizar o cadastro no sistema e deve informar que o e-mail informado já está em uso | API | X |
| 007 | Login de aluno com credenciais válidas | Deve gerar um token JWT com sucesso válido por 24 horas | API | X |
| 008 | Login de administrador com credenciais válidas | Deve gerar um token JWT com sucesso válido por 24 horas | API | X |
| 009 | Login com ausência de credenciais | Não deve gerar um token JWT e deve informar que o preenchimento das credenciais são obrigatórias | API | | X |
| 010 | Login com credenciais inválidas | Não deve gerar um token JWT e deve informar que as credenciais são inválidas | API | X |
| 011 | Operação protegida com token expirado | Deve ocorrer um erro com status code 401 ao executar operação informando que o token está expirado | API | | X |
| 012 | Operação protegida com token expirado | Deve ocorrer um erro com status code 401 ao executar operação informando que o token é inválido | API | | X | 

### US002: Gestão Completa de Desafios

| ID | Condição | Resultado Esperado | Camada | Sim | Não |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 013 | Criação de desafio por um usuário administrador informando todos os dados obrigatórios válidos | Deve criar o desafio com sucesso e disponibilizar para os alunos da turma vinculada ao desafio | API | X |
| 014 | Criação de desafio por um usuário administrador ao não informar todos os dados obrigatórios | Não deve criar o desafio e deve informar a obrigatoriedade do preenchimento de todos os dados solicitados | API | | X |
| 015 | Criação de desafio por um usuário aluno informando todos os dados obrigatórios válidos | Não deve criar o desafio por perfil de usuário sem autorização para a operação | API | X |
| 016 | Criação de desafio sem autenticação de usuário | Não deve permitir a criação do desafio e deve informar acesso negado para a operação | API | X |
| 017 | Consulta de desafios por um usuário com perfil de aluno informando uma turma que faz parte | Deve retornar todos os desafios cadastrados somente para a turma do aluno | API | X |
| 018 | Consulta de desafios por um usuário com perfil de aluno informando uma turma da qual não faz parte | Não deve retornar os desafios para a turma solicitada por não possuir vínculo com a turma | API | | X |
| 019 | Consulta de desafios por para um usuário administrador | Deve retornar todos os desafios cadastrados da turma informada | API | X |
| 020 | Consulta de desafios por um usuário com perfil de aluno informando uma a turma que faz parte e que não possui desafios cadastrados | Deve retornar uma lista vazia | API | X |
| 021 | Consulta de desafios sem autenticação de usuário | Não deve permitir a consulta dos desafios e deve informar acesso negado para a operação | API |  X |
| 022 | Edição de desafio cadastrado por um usuário com o perfil de administrador | Deve permitir a edição dos dados com sucesso e deve refletir as alterações para os alunos e administradores ao consultar os desafios disponíveis | API | X |
| 023 | Edição de desafio cadastrado por um usuário com o perfil de aluno | Não deve permitir a edição do desafio por perfil de usuário sem autorização para a operação | API | X |
| 024 | Edição de desafio cadastrado sem alteração dos dados já existentes | Deve permitir a edição dos dados com sucesso e deve refletir as alterações para os alunos e administradores ao consultar os desafios disponíveis | API | X |
| 025 | Edição de desafios sem autenticação de usuário | Não deve permitir a edição do desafio e deve informar acesso negado para a operação | API | X |
| 026 | Remoção de desafio existente por um usuário com perfil de administrador | Deve remover o desafio com sucesso e as alterações devem refletir para os alunos | API | X |
| 027 | Remoção de desafio existente por um usuário com perfil de aluno | Não deve permitir a exclusão do desafio por perfil de usuário sem autorização para a operação | API | X |
| 028 | Remoção de desafio não existente no sistema por um usuário com perfil de administrador | Não deve concluir a operação e deve informar que o desafio informado não existe | API | | X |
| 029 | Remoção de desafio existente que possui cupons ativos para os alunos por um usuário com perfil de administrador | Não deve permitir a exclusão do desafio e deve informar que existem cupons ativos associados a alunos | API | | X |
| 030 | Remoção de desafio sem autenticação de usuário | Não deve permitir a remoção do desafio e deve informar acesso negado para a operação | API | X |


### US003: Conclusão de Desafios e Geração de Cupons

| ID | Condição | Resultado Esperado | Camada | Sim | Não |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 031 | Registro de conclusão do desafio informando todos os dados obrigatórios válidos e utilizando credenciais de um usuário administrador | Deve registrar a conclusão do desafio com sucesso e gerar um cupom para o aluno informado | API | X |
| 032 | Registro de conclusão do desafio informando o nome de um aluno não existente e utilizando credenciais de um usuário administrador | Não deve registrar a conclusão do desafio e deve informar que o nome do aluno informado não existe | API | | X |
| 033 | Registro de conclusão do desafio informando o nome de um desafio não existente e utilizando credenciais de um usuário administrador | Não deve registrar a conclusão do desafio e deve informar que o nome do desafio não existe | API | X |
| 034 | Registro de conclusão do desafio ao não informar os dados obrigatórios utilizando credenciais de um usuário administrador | Não deve registrar a conclusão do desafio e deve informar que o preenchimento dos dados são obrigatórios | API | X |
| 035 | Registro de conclusão do desafio utilizando credenciais de um usuário com perfil de aluno | Não deve registrar a conclusão do desafio e deve informar acesso negado para a operação | API | X |
| 036 | Registro de conclusão do mesmo desafio que possui cupons extras habilitados para um mesmo aluno que já possui um cupom ativo | Deve registrar a conclusão do desafio com sucesso e gerar um novo cupom para o aluno informado | API | X |
| 037 | Registro de conclusão do mesmo desafio que não possui cupons extras habilitados para um mesmo aluno que já possui um cupom ativo | Não deve registrar a conclusão do desafio e deve informar que o desafio não possui cupons extras habilitados | API | | X |
| 038 | Registro de conclusão do desafio sem informar o teamId utilizando credenciais de um usuário com perfil de administrador | Deve registrar a conclusão do desafio com sucesso e gerar um cupom para o aluno informado | API | X |
| 039 | Consulta de cupons gerados para um único aluno utilizando credenciais de um usuário administrador | Deve retornar todos os cupons cadastrados para o aluno informado | API | X |
| 040 | Consulta de cupons gerados para o aluno utilizando credenciais de um usuário com perfil de aluno | Deve retornar todos os cupons cadastrados para o aluno informado | API | X |
| 041 | Consulta de cupons gerados para o aluno tem mais de um desafio concluído | Deve retornar todos os cupons cadastrados para o aluno ordenados por data considerando que a primeira da lista deve ser o mais recente | API | | X |
| 042 | Registro de conclusão de desafio para um nome de usuário administrador utilizando credenciais de administrador | Não deve permitir o registro da conclusão do desafio e deve informar que a operação é exclusiva para alunos | API | | X |

### US004: Gestão de Cupons e Visualização por Turma

| ID | Condição | Resultado Esperado | Camada | Sim | Não |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 043 | Consulta de cupons gerados para todos os alunos de uma mesma turma utilizando credenciais de um usuário administrador | Deve retornar todos os cupons cadastrados para os alunos da turma informada | API | X |
| 044 | Consulta de cupons gerados para todos os alunos de uma mesma turma utilizando credenciais de um usuário com perfil de aluno | Deve retornar todos os cupons cadastrados para os alunos da turma informada | API | X |
| 045 | Consulta de cupons gerados para um outro aluno da mesma turma utilizando credenciais de um usuário com perfil de aluno | Deve retornar todos os cupons cadastrados para o aluno informado | API | X |
| 046 | Consulta de cupons para uma turma que não possui cupons cadastrados utilizando credenciais de um usuário com perfil de administrador | Deve retornar uma mensagem informando que nenhum cupom foi encontrado para a turma informada | API | X |
| 047 | Remoção de cupom existente por um usuário com perfil de administrador | Deve remover o cupom com sucesso e as alterações devem refletir para os alunos | API | X |
| 048 | Remoção de cupom existente por um usuário com perfil de aluno | Não deve permitir a remoção do cupom por perfil de usuário sem autorização para a operação | API | X |
| 049 | Remoção de cupom não existente no sistema por um usuário com perfil de administrador | Não deve concluir a operação e deve informar que o cupom informado não existe | API | | X |
| 050 | Remoção de cupom sem autenticação de usuário | Não deve permitir a remoção do cupom e deve informar acesso negado para a operação | API | X |

### US005: Gestão de Prêmios e Administração de Estudantes

| ID | Condição | Resultado Esperado | Camada | Sim | Não |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 051 | Cadastro de prêmio informando todos os dados obrigatórios válidos utilizando credenciais de um usuário administrador | Deve realizar o cadastro do prêmio com sucesso e disponibilizar a visualização para alunos e administradores | API | X |
| 052 | Cadastro de prêmio informando todos os dados obrigatórios válidos utilizando credenciais de um usuário aluno | Não deve realizar o cadastro do prêmio e deve informar que o usuário não possui autorização para executar a operação | API | X |
| 053 | Cadastro de prêmio informando todos os dados obrigatórios válidos sem autenticação de usuário | Não deve realizar o cadastro do prêmio e deve informar que o usuário não possui permissão para executar a operação | API | X |
| 054 | Cadastro de prêmio informando um título já existente | Não deve realizar o cadastro do prêmio e deve informar que já existe um prêmio com o título informado | API | | X |
| 055 | Consulta de prêmios existentes por um usuário com perfil de administrador | Deve listar todos os prêmios cadastrados existentes | API | X |
| 056 | Consulta de prêmios existentes por um usuário com perfil de aluno | Deve listar todos os prêmios cadastrados existentes | API | X |
| 057 | Consulta de prêmios existentes por um usuário não cadastrado | Não deve realizar a consulta dos prêmios e deve informar que o usuário não possui permissão para executar a operação | API | X |
| 058 | Consulta de prêmios sem prêmios disponíveis | Deve retornar uma mensagem informando que não existe nenhum prêmio disponível no momento | API |  X |
| 059 | Consulta de alunos cadastrados por um usuário com perfil de administrador | Deve listar todos os alunos cadastrados existentes | API | X |
| 060 | Consulta de alunos cadastrados por um usuário com perfil de aluno | Não deve listar os alunos cadastrados e deve informar que o usuário não possui autorização para executar a operação | API | X |
| 061 | Consulta de alunos cadastrados por um usuário não cadastrado | Não deve realizar a consulta dos alunos e deve informar que o usuário não possui permissão para executar a operação | API | X |
| 062 | Consulta de alunos cadastrados por turma por um usuário administrador | Deve listar todos os alunos cadastrados somente da turma informada | API | X |
| 063 | Consulta de alunos cadastrados por turma por um usuário com perfil de aluno | Não deve listar os alunos cadastrados por turma e deve informar que o usuário não possui autorização para executar a operação | API | X |
| 064 | Consulta de alunos por turma quando ainda não existem alunos cadastrados | Deve informar que não existe nenhum aluno cadastrado para a turma informada | API | X |
| 065 | Consulta de alunos quando ainda não existem alunos cadastrados | Deve informar que não existe nenhum aluno cadastrado | API | X |


## 🐞 Defeitos Encontrados

Nesta seção contém todos os defeitos encontrados durante a execução dos testes citados acima, os quais foram reportados como uma nova issue no repositório do Github. Para mais informações do defeito, como passo a passo para execução e evidências, é necessário acessar o ID da issue desejada.

| ID | Título | Severidade | Rastreabilidade | Data e Hora |
| :--- | :--- | :--- | :--- | :--- |
|[DF001](https://github.com/ilanaalc/ppp-mentor-points/issues/1) | Permissão de Cadastro de Usuário com um Domínio de E-mail Inválido | Alta | Condição de Testes 005 - Cadastro de usuário com domínio de e-mail inválido | 05/11/2025 ás 11h38|
|[DF002](https://github.com/ilanaalc/ppp-mentor-points/issues/2) | Status Code e Mensagem de Erro Incorretos ao Realizar Login com Credenciais Ausentes | Baixa | Condição de Testes 009 - Login com ausência de credenciais | 05/11/2025 ás 11h39|
|[DF003](https://github.com/ilanaalc/ppp-mentor-points/issues/3) | Status Code e Mensagem de Erro Incorretas ao Executar Operações Protegidas com um Token Expirado | Média | Condição de Testes 011 - Operação protegida com token expirado | 05/11/2025 ás 12h03|
|[DF004](https://github.com/ilanaalc/ppp-mentor-points/issues/4) | Retorno de Status Code Incorreto para Operações Executadas com um Token Inválido| Baixa | Condição de Testes 012 - Operação protegida com token inválido | 05/11/2025 ás 12h03|
|[DF005](https://github.com/ilanaalc/ppp-mentor-points/issues/5) | Retorno do Tipo de Dado Esperado na Mensagem de Erro ao Tentar Criar Desafio sem o Envio dos Dados Obrigatórios| Média | Condição de Testes 014 - Criação de desafio por um usuário administrador ao não informar todos os dados obrigatórios | 05/11/2025 ás 11H33|
|[DF006](https://github.com/ilanaalc/ppp-mentor-points/issues/6) | Alunos Visualizam Desafios de Turmas as quais Não Possuem Vínculo| Alta| Condição de Testes 018 - Consulta de desafios por um usuário com perfil de aluno informando uma turma da qual não faz parte | 05/11/2025 ás 12H21|
|[DF007](https://github.com/ilanaalc/ppp-mentor-points/issues/7) | Possibilidade de Remover um Desafio que Não Existe| Baixa|  Condição de Testes 028 - Remoção de desafio não existente no sistema por um usuário com perfil de administrador | 05/11/2025 ás 12H34|
|[DF008](https://github.com/ilanaalc/ppp-mentor-points/issues/8) | Desafio com Cupons Ativos para Alunos podem ser Removidos por um Usuário Administrador| Alta|  Condição de Testes 029 - Remoção de desafio existente que possui cupons ativos para os alunos por um usuário com perfil de administrador | 05/11/2025 ás 12H39|
|[DF009](https://github.com/ilanaalc/ppp-mentor-points/issues/9) | Possibilidade de Cadastrar a Conclusão de um Desafio e Gerar um Cupom para um Aluno que não Existe| Alta|  Condição de Testes 032 - Registro de conclusão do desafio informando o nome de um aluno não existente e utilizando credenciais de um usuário administrador | 05/11/2025 ás 12H51|
|[DF010](https://github.com/ilanaalc/ppp-mentor-points/issues/10) | Sistema permite Gerar Novo Cupom para Aluno com Cupom Ativo em Desafio sem Cupom Extras| Alta|  Condição de Testes 037 - Registro de conclusão do mesmo desafio que não possui cupons extras habilitados para um mesmo aluno que já possui um cupom ativo | 05/11/2025 ás 13H11|
|[DF011](https://github.com/ilanaalc/ppp-mentor-points/issues/11) | Consulta de Cupons por Alunos sem Ordernação por Data - Mais Recente Primeiro| Média|  Condição de Testes 041 - Consulta de cupons gerados para o aluno tem mais de um desafio concluído | 05/11/2025 ás 14H33|
|[DF012](https://github.com/ilanaalc/ppp-mentor-points/issues/12) | Cupons estão sendo Gerados para Usuários com Perfil de Administrador| Alta| Condição de Testes 042 - Registro de conclusão de desafio para um nome de usuário administrador utilizando credenciais de administrador | 05/11/2025 ás 14H14|
|[DF013](https://github.com/ilanaalc/ppp-mentor-points/issues/13) | Possibilidade de Remover um Cupom que não Existe por um Usuário Administrador| Média| Condição de Testes 049 - Remoção de cupom não existente no sistema por um usuário com perfil de administrador | 05/11/2025 ás 14H14|
|[DF014](https://github.com/ilanaalc/ppp-mentor-points/issues/14) | Possibilidade de Cadastrar um novo Prêmio com Dados que já Existem | Alta| Condição de Testes 054 - Cadastro de prêmio informando um título já existente | 06/11/2025 ás 10H26|


