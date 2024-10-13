### Projeto de Software: Estrutura Geral e Planejamento

**Objetivo:**  
O objetivo desta fase é detalhar a **estrutura geral do software**, além de realizar o **levantamento de requisitos** e definir as **metas** do projeto, fornecendo uma base sólida para as próximas etapas de desenvolvimento.

---

### 1. **Levantamento de Requisitos**

**Funcionais:**
- **Cadastro de Usuários:** O sistema deve permitir que novos usuários se registrem, preenchendo informações como nome, e-mail, e senha.
- **Autenticação:** Usuários devem poder fazer login com suas credenciais (e-mail e senha).
- **Consulta de Horários Disponíveis:** O sistema deve listar os horários disponíveis para reserva de laboratórios.
- **Agendamento de Horário:** Usuários devem ser capazes de agendar um horário em um laboratório disponível.
- **Cancelamento de Agendamento:** Usuários devem poder cancelar um agendamento antes do horário marcado.
- **Notificações:** O sistema deve enviar notificações confirmando agendamentos e cancelamentos.

**Não Funcionais:**
- **Segurança:** Deve ser implementado controle de acesso com autenticação segura (ex. JWT).
- **Performance:** O sistema deve ser capaz de lidar com múltiplas requisições simultâneas, garantindo resposta rápida (tempo de resposta < 2 segundos).
- **Escalabilidade:** O sistema deve ser projetado para suportar crescimento de usuários sem comprometer a performance.
- **Compatibilidade:** O sistema deve funcionar em diferentes navegadores e dispositivos (responsividade).

---

### 2. **Metas do Projeto**

**Curto Prazo:**
- Desenvolver um protótipo funcional com as funcionalidades principais (autenticação, consulta e agendamento).
- Garantir uma interface de usuário simples e intuitiva, utilizando Angular.
- Implementar a lógica de agendamento de horários e cadastro de usuários no backend (Spring Boot).

**Médio Prazo:**
- Expandir a lógica de negócio para permitir múltiplos usuários (alunos e professores) com diferentes permissões.
- Adicionar notificações por e-mail sobre agendamentos e cancelamentos.
- Implementar validações mais complexas, como conflitos de agendamento.

**Longo Prazo:**
- Escalar a aplicação para uso em múltiplos laboratórios e campus.
- Adicionar relatórios e análises sobre o uso dos laboratórios.
- Integrar com sistemas externos de gerenciamento acadêmico.

---

### 3. **Estrutura Geral do Software**

A estrutura geral do software segue uma **arquitetura em camadas**, composta por:

1. **Camada de Apresentação (Frontend)**
   - **Tecnologias:** Angular, HTML, CSS, TypeScript.
   - **Responsabilidade:** Interagir com o usuário, exibir dados e receber inputs.
   - **Comunicação:** Usa serviços HTTP para se comunicar com o backend via API REST.
   - **Componentes Principais:**
     - **Formulário de Agendamento:** Exibe e coleta informações do usuário para o agendamento.
     - **Lista de Horários Disponíveis:** Exibe os horários livres para consulta.

2. **Camada de Aplicação (Backend)**
   - **Tecnologias:** Spring Boot, Java.
   - **Responsabilidade:** Processar as regras de negócio, autenticar usuários e gerenciar agendamentos.
   - **Comunicação:** Recebe requisições HTTP do frontend e envia respostas correspondentes via JSON.
   - **Componentes Principais:**
     - **Controladores (Controllers):** Gerenciam as requisições HTTP e encaminham para os serviços apropriados.
     - **Serviços:** Contêm a lógica de negócios, como validações de agendamento.
     - **Repositórios:** Gerenciam a comunicação com o banco de dados.

3. **Camada de Persistência de Dados**
   - **Tecnologias:** Banco de Dados Relacional (MySQL), Hibernate (JPA).
   - **Responsabilidade:** Armazenar e gerenciar dados do sistema, como usuários, agendamentos e horários disponíveis.
   - **Componentes:**
     - **Entidades (Models):** Representam tabelas do banco de dados, como `Aluno`, `Professor`, `Evento`.
     - **Repositórios:** Interagem com as entidades e fornecem métodos CRUD.

---

### 4. **Plano de Desenvolvimento**

**Fases:**

1. **Levantamento de Requisitos e Análise**
   - Definir claramente os requisitos funcionais e não funcionais.
   - Identificar os casos de uso principais e detalhá-los.

2. **Design e Arquitetura**
   - Definir a arquitetura geral (MVC), incluindo escolha das tecnologias (Angular, Spring Boot, PostgreSQL).
   - Criar os diagramas de classes e casos de uso.

3. **Desenvolvimento**
   - **Frontend:** Desenvolvimento das interfaces de usuário (Angular), focando nas funcionalidades de consulta e agendamento.
   - **Backend:** Implementação dos controladores, serviços e repositórios em Spring Boot.
   - **Banco de Dados:** Modelagem do banco de dados e criação das tabelas (alunos, professores, eventos).

4. **Testes**
   - Testes unitários e de integração nas funcionalidades principais.
   - Testes de performance e segurança.

5. **Implantação**
   - Configurar o ambiente de produção e realizar a implantação inicial.
   - Monitorar o uso e ajustar conforme feedback dos usuários.

---

### 5. **Diagrama de Componentes (Exemplo Simplificado)**

- **Frontend (Angular):**
  - Formulário de Login <-> Autenticação REST API (Spring Boot)
  - Formulário de Agendamento <-> API REST para CRUD de Eventos (Spring Boot)

- **Backend (Spring Boot):**
  - Controlador de Agendamento <-> Serviço de Negócio <-> Repositório de Eventos
  - Controlador de Usuário <-> Serviço de Autenticação <-> Repositório de Usuários

- **Banco de Dados (MySQL):**
  - Tabelas: `Alunos`, `Professores`, `Eventos`, `Horários`

---