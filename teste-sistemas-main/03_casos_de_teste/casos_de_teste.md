# Casos de Teste

## Modulo Autenticação
 

## CT01 – Registro de Usuário Válido

Requisito: RF01

Descrição: Registrar um USER com dados válidos.

Pré-condição: Email não deve estar cadastrado no sistema.

Entrada: { "name": "Usuário Teste", "email": "user@email.com", "password": "senhasegura1", "role": "USER" }

Resultado Esperado: Status 201 (Created) e confirmação de persistência dos dados.



## CT02 – Login de Usuário

Requisito: RF02 / RF03

Descrição: Realizar login para obter o token de acesso.

Pré-condição: Usuário cadastrado no CT01.

Entrada: { "email": "user@email.com", "password": "senhasegura1" }

Resultado Esperado: Status 200 (OK) e retorno do Token JWT.


## CN01 - Registro com E-mail Duplicado (Cenário Negativo)

Requisito: RN01

Descrição: Tentar cadastrar com um email ja existente.

Pré-condição: E-mail user@email.com.

Entrada: { "name": "Outro Nome", "email": "user@email.com", "password": "outrasenha1", "role": "USER" }

Resultado Esperado: Status 400 (Bad Request) ou 409 (Conflict).


## CN02 – Registro com senha inválida (Cenário Negativo)

Requisito: RN02

Descrição: Tentar registrar um usuário com uma senha que possua menos de 8 caracteres ou que não contenha pelo menos 1 letra e 1 número.

Pré-condição: Token de ADMIN autenticado.

Entrada: { "name": "Usuario Teste", "email": "senhacurta@teste.com", "password": "123", "perfil": "USER" }

Resultado Esperado: Status 400.



## Módulo 2: Salas



## CT03 – Cadastro de Sala por ADMIN

Requisito: RF04

Descrição: Validar se o perfil ADMIN consegue criar salas, capacidade e recursos.

Pré-condição: Token ADMIN no Auth.

Entrada: { "name": "Lab 203", "capacity": 15, "description": "projetor" }

Resultado Esperado: Status 201 Create.



## CT04 – Listagem de Sala por ADMIN

Requisito: RF05

Descrição: O sistema deve permitir listar todas as salas cadastradas.

Pré-condição: Usuário autenticado (RN03).

Entrada: GET /rooms.

Resultado Esperado: Status 200 e lista de salas.



## CN03 – Cadastro de sala com capacidade inválida (Cenário Negativo)

Requisito: RN05

Descrição: Tentar cadastrar uma sala com capacidade igual ou inferior a zero.

Pré-condição: Token de ADMIN autenticado.

Entrada: { "name": "Lab Erro", "capacity": 0, "description": "testeerro" }

Resultado Esperado: Status 400.


## CN04 – Cadastro de sala com nome duplicado (Cenário Negativo)

Requisito: RN04

Descrição: Tentar cadastrar uma nova sala utilizando um nome que já existe no sistema.

Pré-condição: Token de ADMIN autenticado e uma sala já cadastrada com o nome "Lab 01"

Entrada: {  "name": "Lab 01", "capacity": 50, "resources": ["Projetor", "Wi-Fi"] }

Resultado Esperado: Status 400.


## Módulo 3: Reservas


## CT05 – Criação de Reserva Válida

Requisito: RF06

Descrição: Criar reserva informando sala, data, horários e finalidade.

Pré-condição: Token autenticado e sala disponível.

Entrada: { "room_id": 1,"date": "2026-03-20", "start_time": "10:00", "end_time": "12:00", "purpose": "Aula de TI"}

Resultado Esperado: Status 201.


## CT06 – Visualizar Minhas Reservas

Requisito: RF07

Descrição: O sistema deve permitir que o usuário visualize apenas as suas próprias reservas.

Pré-condição: Usuário autenticado possuir reservas criadas.

Entrada: GET /bookings/my

Resultado Esperado: Status 200 (OK) e lista contendo as reservas do usuário.



## CN05 – Conflito de Horário na Mesma Sala (Cenário Negativo)

Requisito: RN08

Descrição: Impedir reservas que se sobreponham a um horário já ocupado na mesma sala e data.

Pré-condição: Já existe uma reserva das 10:00 às 12:00 (CT11).

Entrada: { "room_id": 1, "date": "2026-03-20", "start_time": "11:00", "end_time": "13:00", "purpose": "Sobreposição" }.

Resultado Esperado: Status 409 (Conflict).



## CN06 – Reserva Fora do Horário Comercial (Cenário Negativo)

Requisito: RN07

Descrição: Reservas só podem ser feitas entre 08:00 e 22:00.

Pré-condição: Token autenticado.

Entrada: { "room_id": 1, "date": "2026-03-20", "start_time": "22:00", "end_time": "23:00", "purpose": "Fora do horário"}

Resultado Esperado: Status 400.


## CN07 – Reserva com Início Após o Término (Cenário Negativo)

Requisito: RN06

Descrição: Validar que a hora de início deve ser menor que a hora de término.

Pré-condição: Token autenticado.

Entrada: { "room_id": 1, "date": "2026-03-20", "start_time": "15:00", "end_time": "14:00" }.

Resultado Esperado: Status 400.


## CN08 – Reserva com sala inexistente (Cenário Negativo)

Requisito: RN09

Descrição: Tentar criar uma reserva informando um ID de sala (room_id) que não consta na base de dados do sistema.

Pré-condição: Usuário (USER ou ADMIN) autenticado com Token válido.

Entrada: { "room_id": 9999, "date": "2026-03-10", "start_time": "10:00", "end_time": "12:00", "purpose": "Teste de Sala Inexistente"}

Resultado Esperado: Status 404.



## Modulo 4: Incidentes


## CT07 – Abertura de Incidente

Requisito: RF09

Descrição: Registrar um novo incidente vinculado a uma sala.

Pré-condição: Token autenticado e sala existente no sistema.

Entrada: { "room_id": 2, "description": "Projetor não liga no Lab 202" }.

Resultado Esperado: Status 201 (Created) e o incidente deve ser registrado com status OPEN.


## CT08 – Finalização de Incidente por ADMIN 

Requisito: RF10 / RF12

Descrição: ADMIN fecha um incidente aberto.

Pré-condição: Token ADMIN e incidente status OPEN.

Entrada: PATCH /incidents/1/close

Resultado Esperado: Status 200 (OK) e status "CLOSED".


## CN09 – Tentar fechar incidente com perfil de USER (Cenário Negativo)

Requisito: RN11

Descrição: Verificar se o sistema impede que um usuário com perfil comum (USER) finalize um incidente técnico.

Pré-condição: Usuário com perfil USER autenticado com Token válido; existência de um incidente com status OPEN.

Resultado Esperado: Status 403.


## CN10 – Tentar fechar um incidente que já está CLOSED (Cenário Negativo)

Requisito: RN12

Descrição: Garantir que a API não permita a alteração de status de um incidente que já foi previamente finalizado.

Pré-condição: Usuário com perfil ADMIN autenticado; o incidente informado já deve estar com o status CLOSED.

Resultado Esperado: Status 400.


## CN11 – Abertura de Incidente com descrição curta (Cenário Negativo)

Requisito: RN10

Descrição: Validar se o sistema bloqueia a abertura de incidentes que possuam descrições vagas ou com menos de 10 caracteres.

Pré-condição: Usuário autenticado (ADMIN ou USER).

Entrada:  { "room_id": 1, "description": "Quebrado" }

Resultado Esperado: Status 400.

























