### Modelo Arquitetural

## Visão Geral

Este modelo arquitetural adota uma abordagem em camadas, usando Angular para a camada de apresentação (frontend) e Spring Boot para a camada de aplicação (backend). As principais camadas são:

1. **Camada de Apresentação (Frontend)**
2. **Camada de Aplicação (Backend)**
3. **Camada de Negócio**
4. **Camada de Persistência de Dados**
5. **Camada de Integração**

---

## Componentes e Interações

### 1. Camada de Apresentação (Frontend)

**Responsabilidade:** 
- Interação com o usuário
- Exibição de informações e coleta de entradas

**Tecnologias:**
- Angular
- HTML, CSS, TypeScript

**Componentes:**
- **Componentes de UI:** Formulários para agendamento, consulta de horários, e registro de frequência.
- **Serviços Angular:** Comunicação com o backend via HTTP.
- **Roteamento Angular:** Gerenciamento da navegação entre diferentes vistas.

**Conector:**
- API REST para comunicação com a camada de aplicação (backend).

### 2. Camada de Aplicação (Backend)

**Responsabilidade:**
- Processamento da lógica de aplicação
- Validação de dados recebidos do frontend

**Tecnologias:**
- Spring Boot

**Componentes:**
- **Controladores Spring (RestControllers):** Gerenciam as solicitações HTTP e as respostas.
- **Serviços Spring:** Executam a lógica de aplicação e interagem com a camada de negócio.

**Conector:**
- API REST para comunicação com a camada de apresentação (frontend).
- Comunicação com a camada de negócios via injeção de dependência.

### 3. Camada de Negócio

**Responsabilidade:**
- Implementação da lógica de negócios
- Regras e validações específicas do domínio

**Componentes:**
- **Serviços de Negócio:** Implementam a lógica e regras de agendamento, consulta e registro de frequência.

**Conector:**
- Comunicação com a camada de aplicação via injeção de dependência.
- Comunicação com a camada de persistência de dados para operações CRUD.

### 4. Camada de Persistência de Dados

**Responsabilidade:**
- Gerenciamento e armazenamento de dados

**Tecnologias:**
- Bancos de dados relacionais
- Hibernate

**Componentes:**
- **Repositórios/DAOs:** Implementam a lógica de acesso aos dados.
- **Entidades JPA:** Representam as tabelas do banco de dados.

**Conector:**
- Comunicação com a camada de negócio para operações CRUD.

### 5. Camada de Integração

**Responsabilidade:**
- Integração com serviços externos
- Middleware e filas de mensagens

**Componentes:**
- **Adaptadores de Integração:** Gerenciam a comunicação com serviços externos.
- **Mensageria:** Filas para comunicação assíncrona.

## Fluxo de Dados

1. **Consulta de Horários Disponíveis:**
   - O usuário envia uma solicitação de consulta via UI em Angular.
   - O serviço Angular faz uma chamada HTTP ao controlador REST do Spring Boot.
   - O controlador Spring Boot passa a solicitação para o serviço de negócios.
   - O serviço de negócios consulta o repositório e retorna os horários disponíveis.
   - A resposta é enviada de volta ao Angular, que exibe os horários na UI.

2. **Agendamento de Horários:**
   - O usuário envia uma solicitação de agendamento via UI em Angular.
   - O serviço Angular faz uma chamada HTTP ao controlador REST do Spring Boot.
   - O controlador Spring Boot valida a solicitação e a passa para o serviço de negócios.
   - O serviço de negócios verifica a disponibilidade e registra o agendamento no banco de dados.
   - A confirmação é enviada de volta ao Angular, que exibe a mensagem de sucesso na UI.

3. **Registro de Frequência:**
   - O usuário envia uma solicitação de registro de frequência via UI em Angular.
   - O serviço Angular faz uma chamada HTTP ao controlador REST do Spring Boot.
   - O controlador Spring Boot valida a solicitação e a passa para o serviço de negócios.
   - O serviço de negócios registra a frequência no banco de dados.
   - A confirmação é enviada de volta ao Angular, que exibe a mensagem de sucesso na UI.

---

## Considerações Finais

Este modelo arquitetural garante uma organização modular e escalável, permitindo fácil manutenção e evolução do sistema. A separação clara entre frontend (Angular) e backend (Spring Boot) promove uma arquitetura limpa e bem definida, facilitando o desenvolvimento, testes e futuras integrações com outros sistemas.