Plano de Teste – Sistema SRL

1. Escopo

O escopo abrange os testes funcionais e de regra de negócio da API do Sistema de Reserva de Laboratórios (SRL). Estão incluídos os módulos de:

Autenticação.

Salas.

Reservas.

Incidentes.

2. Objetivo

Validar se a API atende a todos os Requisitos Funcionais (RF) e respeita as Regras de Negócio (RN) estabelecidas, garantindo que usuários não autorizados sejam bloqueados e que dados inválidos (como senhas curtas ou salas inexistentes) sejam rejeitados com as devidas mensagens de erro.


3. Estratégia de Teste

A estratégia adotada em Testes é focada em:

Validar se as funcionalidades operam corretamente com dados válidos.

Testes de Exceção (Cenários Negativos) forçar erros propositais para verificar o tratamento de erros da API.

Testes de Segurança verificar a obrigatoriedade do Token (RN03) e as permissões de perfil (ADMIN vs USER).

4. Ambiente

Ferramenta de Teste: Insomnia (ou Postman).

Linguagem/Framework: Python com FastAPI.

Banco de Dados: SQLite/PostgreSQL.



5. Critérios de Entrada

Documento de Requisitos finalizado.

API rodando em ambiente local ou de staging.

Collection do Insomnia configurada com as variáveis de ambiente (URLs e Tokens).

6. Critérios de Saída

100% dos Casos de Teste (CT e CN) executados.

Nenhum erro crítico de segurança (Ex: acesso sem token) pendente.

Todas as Regras de Negócio (RN01 a RN12) validadas e documentadas com seus respectivos Status Codes.

7. Responsáveis

Desenvolvimento: Rennan Rangel.
