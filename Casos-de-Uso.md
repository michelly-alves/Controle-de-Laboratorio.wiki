# Casos de Uso Resumidos

## 1. **Criar Conta de Usuário**
   - Ator: Usuário
   - Descrição: Um usuário pode criar uma conta fornecendo informações, como nome completo, e-mail, foto de perfil, nome de usuário e senha.

## 2. **Visualizar Horários disponíveis**
   - Ator: Usuário
   - Descrição: Um usuário pode ver uma lista resumida de horarios disponíveis, incluindo o nome, descrição e quantidade de inscrições.

## 3. **Agendar horário para aula**
   - Ator: Usuario
   - Descrição: O administrador pode agendar rapidamente um horario disponivel.

## 4. **Editar Perfil de Usuário**
   - Ator: Usuário
   - Descrição: Um usuário pode editar seu perfil, incluindo nome, e-mail, avatar e senha.

     [Tela Editar Perfil]

# Casos de uso informais

## 5. **Login de Usuário:**

- **Ator:** Usuário 

- **Descrição:** Um usuário já cadastrado na plataforma tem a opção de solicitar a entrada em sua conta. Para fazer isso, o usuário insere o seu nome de usuário e senha, então a solicitação é feita, caso as credenciais estejam corretas o acesso é liberado.

  [Tela de Login]

# Casos de Uso Completos

## 9. Remover Conta de Usuário

**Escopo:** Sistema de Gerenciamento de Contas

**Nível:** Objetivo do Usuário

**Ator Principal:** Usuário

**Interessados e Interesses:**
- Usuário: Deseja remover permanentemente sua conta no sistema.
- Administradores: Precisam garantir que a solicitação de remoção seja autêntica e que todas as informações associadas à conta do usuário sejam devidamente excluídas.

**Pré-condições:**
- O usuário deve estar autenticado no sistema.
- O usuário deve confirmar sua intenção de remover a conta.

**Garantia de Sucesso:**
- A conta do usuário é permanentemente removida do sistema.
- Todas as informações associadas à conta do usuário, incluindo dados pessoais e histórico de atividades, são excluídas de forma segura.

**Cenário de Sucesso Principal:**
1. O usuário acessa suas configurações de perfil.
2. O usuário encontra a opção "Remover Conta" e seleciona essa opção.
3. O sistema exibe uma mensagem de confirmação para garantir que o usuário realmente deseja excluir sua conta.
4. O usuário confirma sua intenção de remover a conta.
5. O sistema verifica a autenticidade da solicitação e a confirmação do usuário.
6. O sistema remove permanentemente a conta do usuário e todas as informações associadas.

**Extensões:**
- Se o sistema não conseguir verificar a autenticidade da solicitação ou encontrar problemas técnicos durante a remoção, ele exibe uma mensagem de erro e não remove a conta. O usuário é instruído a entrar em contato com o suporte.

**Requisitos Especiais:**
- A remoção de contas deve ser realizada de acordo com as regulamentações de privacidade de dados, garantindo a exclusão segura e definitiva de informações pessoais.

**Lista de Variantes Tecnológicas e de Dados:**
- Os dados da conta do usuário, incluindo informações pessoais, histórico de atividades e preferências, devem ser excluídos de todas as bases de dados e backups.

**Métodos de Entrada e Saída e Formatos de Dados Variáveis:**
- Entrada: Confirmação da intenção do usuário.
- Saída: Mensagem de sucesso ou mensagem de erro.

**Frequência de Ocorrência:**
- A frequência de ocorrência deste caso de uso depende das solicitações dos usuários para removerem suas contas.
