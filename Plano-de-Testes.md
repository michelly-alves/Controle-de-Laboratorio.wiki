### Plano de Testes para os Casos de Uso

---

#### 1. Introdução

**Objetivo:**
O objetivo deste plano de testes é garantir que todas as funcionalidades descritas nos casos de uso para o Sistema de Controle de Laboratório funcionem conforme especificado. Os testes serão realizados para verificar a corretude, usabilidade e desempenho do sistema.

**Escopo:**
Este plano de testes abrange os casos de uso UC01 (Consultar Horários Disponíveis), UC02 (Agendar Horário), UC03 (Registrar Frequência) e UC04 (Pesquisar Sala ou Horário Específico).

---

#### 2. Visão Geral do Produto

**Descrição do Produto:**
O Sistema de Controle de Laboratório é uma solução digital que facilita a organização, planejamento e agendamento de aulas em laboratórios. As funcionalidades incluem a consulta de horários disponíveis, agendamento de salas, controle de frequência e pesquisa de aulas e horários específicos.

---

#### 3. Casos de Uso

**UC01: Consultar Horários Disponíveis**
- **Ator Principal:** Usuário (Estudante/Professor/Administrador)
- **Pré-condições:** O usuário deve estar autenticado no sistema.
- **Fluxo Principal:**
  1. O usuário seleciona a opção para consultar horários disponíveis.
  2. O sistema exibe uma lista de horários disponíveis para o laboratório.

**UC02: Agendar Horário**
- **Ator Principal:** Usuário (Estudante/Professor/Administrador)
- **Pré-condições:** O usuário deve estar autenticado no sistema.
- **Fluxo Principal:**
  1. O usuário seleciona a opção para agendar um horário.
  2. O usuário fornece as informações de agendamento (data, hora, sala).
  3. O sistema verifica a disponibilidade do horário.
  4. O sistema registra o agendamento e confirma ao usuário.

**UC03: Registrar Frequência**
- **Ator Principal:** Usuário (Estudante/Professor/Administrador)
- **Pré-condições:** O usuário deve estar autenticado no sistema.
- **Fluxo Principal:**
  1. O usuário seleciona a opção para registrar a frequência.
  2. O usuário fornece as informações de presença (nome, data, hora).
  3. O sistema registra a frequência e confirma ao usuário.

**UC04: Pesquisar Sala ou Horário Específico**
- **Ator Principal:** Usuário (Estudante/Professor/Administrador)
- **Pré-condições:** O usuário deve estar autenticado no sistema.
- **Fluxo Principal:**
  1. O usuário seleciona a opção para pesquisar sala ou horário específico.
  2. O usuário fornece os critérios de pesquisa.
  3. O sistema exibe os resultados correspondentes aos critérios de pesquisa.

---

#### 4. Casos de Teste

**CT01: Consultar Horários Disponíveis**

- **Objetivo:** Verificar se o usuário pode consultar horários disponíveis corretamente.
- **Pré-condições:** O usuário deve estar autenticado no sistema.
- **Passos:**
  1. Autenticar-se no sistema.
  2. Selecionar a opção para consultar horários disponíveis.
  3. Verificar se o sistema exibe uma lista de horários disponíveis para o laboratório.
- **Resultado Esperado:** O sistema deve exibir corretamente a lista de horários disponíveis.

**CT02: Agendar Horário**

- **Objetivo:** Verificar se o usuário pode agendar um horário corretamente.
- **Pré-condições:** O usuário deve estar autenticado no sistema.
- **Passos:**
  1. Autenticar-se no sistema.
  2. Selecionar a opção para agendar um horário.
  3. Fornecer as informações de agendamento (data, hora, sala).
  4. Verificar se o sistema verifica a disponibilidade do horário.
  5. Verificar se o sistema registra o agendamento e confirma ao usuário.
- **Resultado Esperado:** O sistema deve verificar a disponibilidade, registrar o agendamento e confirmar ao usuário.

**CT03: Registrar Frequência**

- **Objetivo:** Verificar se o usuário pode registrar a frequência corretamente.
- **Pré-condições:** O usuário deve estar autenticado no sistema.
- **Passos:**
  1. Autenticar-se no sistema.
  2. Selecionar a opção para registrar a frequência.
  3. Fornecer as informações de presença (nome, data, hora).
  4. Verificar se o sistema registra a frequência e confirma ao usuário.
- **Resultado Esperado:** O sistema deve registrar a frequência e confirmar ao usuário.

**CT04: Pesquisar Sala ou Horário Específico**

- **Objetivo:** Verificar se o usuário pode pesquisar uma sala ou horário específico corretamente.
- **Pré-condições:** O usuário deve estar autenticado no sistema.
- **Passos:**
  1. Autenticar-se no sistema.
  2. Selecionar a opção para pesquisar sala ou horário específico.
  3. Fornecer os critérios de pesquisa.
  4. Verificar se o sistema exibe os resultados correspondentes aos critérios de pesquisa.
- **Resultado Esperado:** O sistema deve exibir os resultados corretamente baseados nos critérios de pesquisa fornecidos.

---

#### 5. Ambiente de Teste

**Hardware:**
- Servidores para backend (Spring Boot)
- Máquinas para execução do frontend (Angular)
- Dispositivos para testes de usabilidade (desktops, laptops, tablets)

**Software:**
- IDEs para desenvolvimento e testes (Visual Studio Code)
- Ferramentas de gerenciamento de testes

**Configuração do Ambiente:**
- Banco de dados de teste separado do banco de dados de produção
- Ambientes de desenvolvimento, teste e produção separados
- Mock services para simular serviços externos durante testes de integração

---

#### 6. Cronograma de Testes

**Fases de Teste:**
- Preparação do Ambiente: 1 semana
- Desenvolvimento de Casos de Teste: 1 semana
- Execução de Testes Unitários: 1 semana
- Execução de Testes de Integração: 1 semana
- Execução de Testes Funcionais: 1 semana
- Testes de Usabilidade: 1 semana
- Testes de Desempenho: 1 semana
- Relatório de Testes e Correções: 1 semana

**Marcos Importantes:**
- Conclusão dos Testes Unitários: Data 25/08 
- Conclusão dos Testes de Integração: Data 01/09
- Conclusão dos Testes Funcionais: Data 05/09
- Entrega do Relatório Final de Testes: Data 10/09

---

#### 7. Riscos e Mitigações

**Riscos:**
- **Ambiente de teste indisponível:** Pode atrasar a execução dos testes.
- **Defeitos críticos encontrados tarde no ciclo de desenvolvimento:** Pode impactar o cronograma de entrega.
- **Falta de recursos:** Pode limitar a capacidade de realizar testes extensivos.

**Mitigações:**
- Configurar o ambiente de teste antecipadamente e monitorá-lo constantemente.
- Realizar revisões de código regulares e testes contínuos para detectar defeitos mais cedo.
- Garantir a disponibilidade de uma equipe de testes adequada e bem treinada.

---

#### 9. Aprovação

**Aprovadores:**
- 

**Data:**
- []
