# Plano de Teste – Sistema SRL

## 1. Escopo

Este plano abrange os testes funcionais e de segurança da API REST do SRL, focando nos módulos de Autenticação, Gerenciamento de Salas, Reservas e Incidentes tecnicos.

## 2. Objetivo

Validar se a API cumpre todos os Requisitos Funcionais (RF) e respeita as Regras de Negócio (RN), garantindo que usuários com diferentes perfis (ADMIN/USER) possuam os acessos corretos e que conflitos de reserva sejam prevenidos.

## 3. Estratégia de Teste

Validação de entradas e saídas via endpoints.

Verificar o fluxo entre criação de sala -> reserva -> incidente.

Verificação de tokens JWT e permissões de perfil (RBAC)


## 4. Ambiente

Ferramenta: Insomnia.

Formato de Dados: JSON.

Autenticação: Bearer Token (JWT).


## 5. Critérios de Entrada

Ambiente de Desenvolvimento: API deve estar rodando localmente ou em servidor de homologação (ex: http://localhost:8000).

Banco de Dados: Instância do banco de dados ativa e com as migrações (tabelas) executadas.

Coleção de Requisições: Endpoints configurados no Insomnia com as variáveis de ambiente (URL base e Tokens) definidas.

Documentação: Requisitos (RF/RN) revisados e Casos de Teste (CT) aprovados para execução.


## 6. Critérios de Saída

Cobertura: 100% dos 15 Casos de Teste descritos neste plano forem executados.

Taxa de Sucesso: No mínimo 99% dos testes funcionais devem passar sem falhas críticas.

Tratamento de Erros: Todos os 5 cenários negativos devem retornar os códigos HTTP esperados (400, 401, 403 ou 409).

Relatório de Defeitos: Eventuais bugs encontrados devem ser registrados e classificados por severidade (Baixa, Média, Alta).

Persistência: Confirmação de que os dados inseridos via API foram corretamente gravados/alterados no banco de dados.

## 7. Responsáveis

Desenvolvimento: Rennan Rangel.


