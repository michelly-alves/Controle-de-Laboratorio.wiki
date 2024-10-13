### Plano de Testes para os Casos de Uso

---

#### 1. Introdução

**Objetivo:**
O objetivo deste plano de testes é garantir que todas as funcionalidades descritas nos casos de uso para o Sistema de Controle de Laboratório funcionem conforme especificado. Os testes serão realizados para verificar a corretude, usabilidade e desempenho do sistema.

**Escopo:**
Este plano de testes abrange os casos de uso UC01 (Consultar Horários Disponíveis), UC02 (Agendar Horário), UC03 (Pesquisar Sala ou Horário Específico), UC04 (Login) e UC05 (Cadastro).

---

#### 2. Visão Geral do Produto

**Descrição do Produto:**
O Sistema de Controle de Laboratório é uma solução digital que facilita a organização, planejamento e agendamento de aulas em laboratórios. As funcionalidades incluem a consulta de horários disponíveis, agendamento de salas e pesquisa de aulas e horários específicos.

---

#### 3. Casos de Uso
Aqui está a continuação do plano de testes para os casos de uso UC01 a UC05, seguindo o padrão que você indicou:

---

**UC01: Consultar Horários Disponíveis**
- **Ator Principal:** Usuário (Estudante/Professor/Administrador)
- **Pré-condições:** O usuário deve estar autenticado no sistema.
- **Fluxo Principal:**
  1. O usuário seleciona a opção para consultar horários disponíveis.
  2. O sistema exibe uma lista de horários disponíveis para o laboratório.
- **Pós-condições:** O usuário visualiza os horários disponíveis, podendo realizar outras ações, como agendar ou pesquisar por horários específicos.
- **Exceções:**
  - O sistema não exibe horários disponíveis devido à falta de dados ou problemas de conexão.
  - O usuário não está autenticado e é redirecionado para a tela de login.

---

**UC02: Agendar Horário**
- **Ator Principal:** Usuário (Estudante/Professor/Administrador)
- **Pré-condições:** O usuário deve estar autenticado no sistema e deve haver horários disponíveis.
- **Fluxo Principal:**
  1. O usuário seleciona a opção para agendar um horário.
  2. O usuário fornece as informações de agendamento (data, hora, sala).
  3. O sistema verifica a disponibilidade do horário.
  4. O sistema registra o agendamento e confirma ao usuário.
- **Pós-condições:** O usuário tem o horário agendado com sucesso e recebe uma confirmação do sistema.
- **Exceções:**
  - O horário solicitado já foi reservado por outro usuário.
  - O usuário não preenche corretamente as informações de agendamento.

---

**UC03: Pesquisar Sala ou Horário Específico**
- **Ator Principal:** Usuário (Estudante/Professor/Administrador)
- **Pré-condições:** O usuário deve estar autenticado no sistema.
- **Fluxo Principal:**
  1. O usuário seleciona a opção para pesquisar sala ou horário específico.
  2. O usuário fornece os critérios de pesquisa, como sala ou horário.
  3. O sistema exibe os resultados correspondentes aos critérios de pesquisa.
- **Pós-condições:** O usuário visualiza os resultados da pesquisa com as salas ou horários correspondentes.
- **Exceções:**
  - Nenhum resultado é encontrado para os critérios fornecidos.
  - O sistema não responde devido a problemas de conexão.

---

**UC04: Login**
- **Ator Principal:** Usuário (Estudante/Professor/Administrador)
- **Pré-condições:** O usuário deve ter uma conta previamente registrada no sistema.
- **Fluxo Principal:**
  1. O usuário acessa a página de login.
  2. O usuário insere suas credenciais (nome de usuário e senha).
  3. O sistema verifica as credenciais e autentica o usuário.
  4. O sistema redireciona o usuário para a página inicial após a autenticação.
- **Pós-condições:** O usuário está autenticado no sistema e pode acessar as funcionalidades protegidas.
- **Exceções:**
  - O usuário insere credenciais inválidas e o sistema exibe uma mensagem de erro.
  - O sistema não consegue verificar as credenciais devido a problemas de conexão com o banco de dados.

---

**UC05: Cadastro**
- **Ator Principal:** Novo Usuário (Estudante/Professor/Administrador)
- **Pré-condições:** O usuário ainda não possui uma conta no sistema.
- **Fluxo Principal:**
  1. O usuário acessa a página de cadastro.
  2. O usuário insere as informações necessárias para criar uma nova conta (nome, email, senha, etc.).
  3. O sistema valida as informações fornecidas.
  4. O sistema cria uma nova conta e envia uma confirmação para o usuário.
- **Pós-condições:** O usuário possui uma conta ativa no sistema e pode realizar o login.
- **Exceções:**
  - O usuário fornece informações incompletas ou inválidas e o sistema exibe uma mensagem de erro.
  - O sistema não consegue criar a conta devido a problemas técnicos.

---

#### **4. Casos de Teste**

---

**CT01: Consultar Horários Disponíveis**

- **Objetivo:** Verificar se o usuário pode consultar horários disponíveis corretamente.
- **Pré-condições:** O usuário deve estar autenticado no sistema.
- **Passos:**
  1. Autenticar-se no sistema.
  2. Selecionar a opção para consultar horários disponíveis.
  3. Verificar se o sistema exibe uma lista de horários disponíveis para o laboratório.
- **Resultado Esperado:** O sistema deve exibir corretamente a lista de horários disponíveis, conforme esperado.
- **Resultado Alternativo:** Caso não haja horários disponíveis, o sistema deve exibir uma mensagem informando "Nenhum horário disponível."

---

**CT02: Agendar Horário**

- **Objetivo:** Verificar se o usuário pode agendar um horário corretamente.
- **Pré-condições:** O usuário deve estar autenticado no sistema e deve haver horários disponíveis.
- **Passos:**
  1. Autenticar-se no sistema.
  2. Selecionar a opção para agendar um horário.
  3. Fornecer as informações de agendamento (data, hora, sala).
  4. Verificar se o sistema verifica a disponibilidade do horário.
  5. Confirmar o agendamento e verificar se o sistema registra o agendamento com sucesso.
- **Resultado Esperado:** O sistema deve verificar a disponibilidade e registrar o agendamento, confirmando ao usuário.
- **Resultado Alternativo:** Se o horário já estiver reservado, o sistema deve exibir uma mensagem de erro como "Horário indisponível."

---

**CT03: Pesquisar Sala ou Horário Específico**

- **Objetivo:** Verificar se o usuário pode pesquisar uma sala ou horário específico corretamente.
- **Pré-condições:** O usuário deve estar autenticado no sistema.
- **Passos:**
  1. Autenticar-se no sistema.
  2. Selecionar a opção para pesquisar .
  3. Fornecer os critérios de pesquisa (sala, horário ou ambos).
  4. Verificar se o sistema exibe corretamente os resultados baseados nos critérios de pesquisa fornecidos.
- **Resultado Esperado:** O sistema deve exibir os resultados corretos de acordo com os critérios de pesquisa do usuário.
- **Resultado Alternativo:** Se nenhum resultado for encontrado, o sistema deve exibir a mensagem "Nenhum resultado encontrado."

---

**CT04: Login**

- **Objetivo:** Verificar se o usuário pode se autenticar corretamente no sistema.
- **Pré-condições:** O usuário deve ter uma conta registrada no sistema.
- **Passos:**
  1. Acessar a página de login.
  2. Inserir o nome de usuário e a senha corretos.
  3. Verificar se o sistema autentica o usuário e redireciona para a página inicial.
- **Resultado Esperado:** O sistema deve autenticar o usuário e redirecioná-lo para a página inicial com sucesso.
- **Resultado Alternativo:** Se o usuário inserir credenciais inválidas, o sistema deve exibir uma mensagem de erro, como "Usuário ou senha inválidos."

---

**CT05: Cadastro**

- **Objetivo:** Verificar se o usuário pode realizar o cadastro corretamente.
- **Pré-condições:** O usuário ainda não deve ter uma conta registrada no sistema.
- **Passos:**
  1. Acessar a página de cadastro.
  2. Preencher as informações necessárias (nome, email, senha, etc.).
  3. Enviar o formulário de cadastro.
  4. Verificar se o sistema cria a conta e envia uma confirmação ao usuário.
- **Resultado Esperado:** O sistema deve validar as informações e criar uma nova conta com sucesso, enviando uma confirmação ao usuário.
- **Resultado Alternativo:** Se o usuário fornecer informações inválidas ou incompletas, o sistema deve exibir uma mensagem de erro, como "Dados inválidos ou incompletos."

### **CT06: Consultar Horários Disponíveis - Cenários de Erro**

1. **Erro de Autenticação:**
   - **Causa:** O usuário não está autenticado no sistema.
   - **Resultado Esperado:** O sistema deve redirecionar o usuário para a página de login e exibir a mensagem "Sessão expirada. Faça login novamente para continuar."
   
2. **Erro de Conexão com o Banco de Dados:**
   - **Causa:** O sistema não consegue acessar o banco de dados para obter os horários disponíveis.
   - **Resultado Esperado:** O sistema deve exibir uma mensagem de erro, como "Erro de conexão com o banco de dados. Tente novamente mais tarde."

3. **Horários Indisponíveis:**
   - **Causa:** Não há horários disponíveis no sistema.
   - **Resultado Esperado:** O sistema deve exibir a mensagem "Nenhum horário disponível."

---

### **CT07: Agendar Horário - Cenários de Erro**

1. **Erro de Autenticação:**
   - **Causa:** O usuário não está autenticado no sistema.
   - **Resultado Esperado:** O sistema deve redirecionar o usuário para a página de login e exibir a mensagem "Sessão expirada. Faça login novamente para continuar."

2. **Horário Indisponível:**
   - **Causa:** O usuário tenta agendar um horário que já está reservado.
   - **Resultado Esperado:** O sistema deve exibir a mensagem "Horário indisponível."

3. **Erro de Validação de Dados:**
   - **Causa:** O usuário fornece informações incorretas ou incompletas ao agendar (como data ou sala inválidas).
   - **Resultado Esperado:** O sistema deve exibir a mensagem "Dados de agendamento inválidos."

4. **Erro de Conexão com o Banco de Dados:**
   - **Causa:** O sistema não consegue acessar o banco de dados para verificar a disponibilidade do horário.
   - **Resultado Esperado:** O sistema deve exibir uma mensagem de erro, como "Erro de conexão com o banco de dados. Tente novamente mais tarde."

---

### **CT08: Pesquisar Sala ou Horário Específico - Cenários de Erro**

1. **Erro de Autenticação:**
   - **Causa:** O usuário não está autenticado no sistema.
   - **Resultado Esperado:** O sistema deve redirecionar o usuário para a página de login e exibir a mensagem "Sessão expirada. Faça login novamente para continuar."

2. **Nenhum Resultado Encontrado:**
   - **Causa:** Os critérios de pesquisa não retornam resultados (por exemplo, uma sala ou horário inexistente).
   - **Resultado Esperado:** O sistema deve exibir a mensagem "Nenhum resultado encontrado."

3. **Erro de Validação de Dados:**
   - **Causa:** O usuário fornece critérios de pesquisa inválidos ou incompletos (por exemplo, um horário fora do formato permitido).
   - **Resultado Esperado:** O sistema deve exibir a mensagem "Critérios de pesquisa inválidos."

---

### **CT09: Login - Cenários de Erro**

1. **Usuário ou Senha Inválidos:**
   - **Causa:** O usuário insere credenciais incorretas.
   - **Resultado Esperado:** O sistema deve exibir a mensagem "Usuário ou senha inválidos."

2. **Conta Não Ativada:**
   - **Causa:** O usuário tenta fazer login com uma conta que ainda não foi ativada.
   - **Resultado Esperado:** O sistema deve exibir a mensagem "Conta não ativada. Verifique seu email para ativar sua conta."

3. **Erro de Conexão com o Banco de Dados:**
   - **Causa:** O sistema não consegue acessar o banco de dados para validar as credenciais.
   - **Resultado Esperado:** O sistema deve exibir uma mensagem de erro, como "Erro de conexão com o banco de dados. Tente novamente mais tarde."

---

### **CT10: Cadastro - Cenários de Erro**

1. **Dados Incompletos ou Inválidos:**
   - **Causa:** O usuário fornece informações incompletas ou inválidas (por exemplo, email inválido ou senha fraca).
   - **Resultado Esperado:** O sistema deve exibir a mensagem "Dados inválidos ou incompletos."

2. **Conta Já Existente:**
   - **Causa:** O usuário tenta cadastrar uma conta com um email que já está registrado no sistema.
   - **Resultado Esperado:** O sistema deve exibir a mensagem "Conta já existente com este email."

 ---
#### 5. Ambiente de Teste

**Hardware:**
- Servidores para backend (Spring Boot)
- Máquinas para execução do frontend (Angular)
- Dispositivos para testes de usabilidade (desktops)

**Software:**
- IDEs para desenvolvimento e testes (Visual Studio Code)
- Ferramentas de gerenciamento de testes

**Configuração do Ambiente:**
- Banco de dados de teste separado do banco de dados de produção
- Ambos Api e FrontEnd configurados

---

#### 6. Cronograma de Testes

**Fases de Teste:**
  Para cada caso de teste, no máximo:
- Preparação do Ambiente: 4hrs
- Desenvolvimento de Casos de Teste: 2hrs
- Execução de Testes Unitários: 1hr 
- Execução de Testes de Integração: 1hr 
- Execução de Testes Funcionais: 1hr 
- Testes de Usabilidade: 1hr 
- Testes de Desempenho: 1hr 
- Relatório de Testes e Correções: 3hrs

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
