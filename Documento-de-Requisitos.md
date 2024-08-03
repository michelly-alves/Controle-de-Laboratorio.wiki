### Documento de Requisitos para o Sistema de Controle de Laboratório

---

## 1. Introdução

### 1.1 Objetivo
Este documento tem como objetivo descrever os requisitos funcionais e não funcionais para o desenvolvimento do sistema de Controle de Laboratório. Este sistema visa facilitar o processo de agendamento e controle de frequência em laboratórios, automatizando tarefas e minimizando erros humanos.

### 1.2 Escopo
O sistema será utilizado por estudantes, professores e administradores para consultar horários disponíveis, agendar horários, controlar a frequência e pesquisar salas ou horários específicos.

### 1.3 Definições, Acrônimos e Abreviações
- **Sistema:** Sistema de Controle de Laboratório
- **Usuário:** Estudantes, professores e administradores que utilizam o sistema
- **Agendamento:** Reserva de horários para utilização do laboratório

---

## 2. Descrição Geral

### 2.1 Visão Geral do Produto
O Sistema de Controle de Laboratório permitirá aos usuários consultar horários disponíveis, agendar horários, controlar a frequência e pesquisar por horários ou salas específicas de forma automatizada.

### 2.2 Usuários
- **Estudantes:** Consultar e agendar horários para uso do laboratório, bem como registrar presença.
- **Professores:** Consultar e agendar horários, registrar a frequência dos alunos.
- **Administradores:** Gerenciar horários, salas e controlar a frequência de uso do laboratório.

### 2.3 Premissas e Dependências
- O sistema deverá estar disponível online para acesso dos usuários.
- Será necessário um banco de dados para armazenar informações sobre horários, agendamentos e frequências.
- O sistema deverá ser compatível com navegadores web modernos.

---

## 3. Requisitos Funcionais

### 3.1 Consultar Horários Disponíveis
- **Descrição:** O sistema permitirá que os usuários consultem horários disponíveis para utilização do laboratório.
- **Entrada:** Solicitação do usuário.
- **Processo:** O sistema busca no banco de dados os horários disponíveis.
- **Saída:** Exibição dos horários disponíveis na interface do usuário.

### 3.2 Agendamento de Horários
- **Descrição:** O sistema permitirá que os usuários agendem horários para utilização do laboratório.
- **Entrada:** Informações de agendamento fornecidas pelo usuário (data, hora, sala).
- **Processo:** O sistema verifica a disponibilidade e registra o agendamento no banco de dados.
- **Saída:** Confirmação do agendamento ao usuário.

### 3.3 Controle de Frequência
- **Descrição:** O sistema permitirá que os usuários registrem a frequência de presença no laboratório.
- **Entrada:** Informações de presença fornecidas pelo usuário (nome, data, hora).
- **Processo:** O sistema registra a frequência no banco de dados.
- **Saída:** Confirmação do registro de presença ao usuário.

### 3.4 Pesquisar Sala ou Horário Específico
- **Descrição:** O sistema permitirá que os usuários pesquisem por horários ou salas específicas que estejam agendadas.
- **Entrada:** Critérios de pesquisa fornecidos pelo usuário.
- **Processo:** O sistema busca no banco de dados as informações correspondentes aos critérios de pesquisa.
- **Saída:** Exibição dos resultados da pesquisa na interface do usuário.

---

## 4. Requisitos Não Funcionais

### 4.1 Desempenho
- O sistema deve responder às consultas e agendamentos em até 2 segundos.

### 4.2 Segurança
- O sistema deve garantir que somente usuários autenticados possam realizar agendamentos e registros de frequência.

### 4.3 Usabilidade
- A interface do usuário deve ser intuitiva e fácil de usar, permitindo que os usuários realizem suas tarefas com mínima orientação.

### 4.4 Compatibilidade
- O sistema deve ser compatível com os navegadores web modernos, como Chrome, Firefox e Edge.

---

## 5. Casos de Uso

### 5.1 UC01: Consultar Horários Disponíveis
**Ator Principal:** Usuário (Estudante/Professor/Administrador)  
**Pré-condições:** O usuário deve estar autenticado no sistema.  
**Fluxo Principal:**
1. O usuário seleciona a opção para consultar horários disponíveis.
2. O sistema exibe uma lista de horários disponíveis para o laboratório.

### 5.2 UC02: Agendar Horário
**Ator Principal:** Usuário (Estudante/Professor/Administrador)  
**Pré-condições:** O usuário deve estar autenticado no sistema.  
**Fluxo Principal:**
1. O usuário seleciona a opção para agendar um horário.
2. O usuário fornece as informações de agendamento (data, hora, sala).
3. O sistema verifica a disponibilidade do horário.
4. O sistema registra o agendamento e confirma ao usuário.

### 5.3 UC03: Registrar Frequência
**Ator Principal:** Usuário (Estudante/Professor/Administrador)  
**Pré-condições:** O usuário deve estar autenticado no sistema.  
**Fluxo Principal:**
1. O usuário seleciona a opção para registrar a frequência.
2. O usuário fornece as informações de presença (nome, data, hora).
3. O sistema registra a frequência e confirma ao usuário.

### 5.4 UC04: Pesquisar Sala ou Horário Específico
**Ator Principal:** Usuário (Estudante/Professor/Administrador)  
**Pré-condições:** O usuário deve estar autenticado no sistema.  
**Fluxo Principal:**
1. O usuário seleciona a opção para pesquisar sala ou horário específico.
2. O usuário fornece os critérios de pesquisa.
3. O sistema exibe os resultados correspondentes aos critérios de pesquisa.

---

## 6. Requisitos de Interface

### 6.1 Interface de Usuário
- A interface deve permitir fácil navegação entre as funcionalidades de consulta, agendamento e registro de frequência.
- As informações devem ser exibidas de forma clara e organizada.

### 6.2 Interface de Software
- O sistema deve se comunicar com o banco de dados para armazenar e recuperar informações de agendamentos e frequências.

### 6.3 Interface de Hardware
- O sistema deve ser acessível a partir de dispositivos com navegadores web.

---

## 7. Restrições de Projeto
- O sistema deve ser desenvolvido em conformidade com as normas de segurança de dados pessoais.
- O sistema deve estar disponível para uso 24/7, exceto em períodos programados de manutenção.

---

## 8. Critérios de Aceitação
- O sistema deve permitir aos usuários consultarem horários disponíveis, realizarem agendamentos e registrarem frequências sem erros.
- O sistema deve ser acessível e funcionar corretamente em navegadores web modernos.
- Os dados de agendamentos e frequências devem ser armazenados e recuperados corretamente do banco de dados.

---

## 9. Rastreabilidade de Requisitos
- Cada requisito funcional e não funcional será mapeado para casos de uso específicos para garantir a cobertura completa e a capacidade de teste do sistema.

---

Este documento serve como guia para o desenvolvimento do Sistema de Controle de Laboratório, garantindo que todos os requisitos e expectativas sejam claramente definidos e atendidos.