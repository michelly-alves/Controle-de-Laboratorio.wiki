
# Estrutura do Projeto
O projeto segue a arquitetura MVC (Model-View-Controller) com Spring Boot e está dividido em três pacotes principais:


* Controller: Lida com as requisições HTTP e fornece endpoints REST.
* Model: Contém as entidades principais.
* Repository: Fornece interfaces para interagir com o banco de dados.
Design das Classes
## Controllers
Os Controllers são responsáveis por receber e processar as requisições dos usuários.

### 1. AlunoController
Gerencia as operações relacionadas aos alunos. Exemplo de funções:

* List<Aluno> GetAllAlunos();
* Aluno save(@RequestBody Aluno aluno);
* login(@RequestParam String email, @RequestParam String senha);
* Aluno getAlunoById(@PathVariable("id") int id);
* Aluno getAlunoByEmail(@PathVariable("email") String email);
* Aluno updateAlunoByEmail(@RequestParam("email") String email, @RequestBody Aluno alunoDetails);
* Aluno updateAluno(@PathVariable("id") int id, @RequestBody Aluno alunoDetails);
* Void deleteAluno(@PathVariable("id") int id).

### 2. ProfessorController
Gerencia os professores e seus horários.
* List<Professor> GetAllProfessores();
* Professor save(@RequestBody Professor professor);
* Professor getProfessorById(@PathVariable("id") int id);
* Professor updateProfessor(@PathVariable("id") int id, @RequestBody Professor professorDetails);
* Void deleteProfessor(@PathVariable("id") int id);


### 3. EventoController
Gerencia os eventos de agendamento de laboratórios.
* List<Evento> getAllEventos();
* Optional<Evento> getEventoById(@PathVariable int id);
* Evento save(@RequestBody Evento evento);
* Evento update(@PathVariable int id, @RequestBody Evento eventoDetails);
* void delete(@PathVariable int id).

### 4. InscricaoController
Gerencia as inscrições de alunos e professores nos eventos.
List<Inscricao> getAllInscricoes();
Inscricao getInscricaoById(@PathVariable("id") int id);
Inscricao save(@RequestBody Inscricao inscricao);
Inscricao update(@PathVariable int id, @RequestBody Inscricao inscricaoDetails);
void delete(@PathVariable int id).


## Modelos
As classes do pacote Model representam as entidades do sistema.

### 1. Aluno
Representa os estudantes.

Atributos: id, nome, matricula, email e senha.
### 2. [Professor](https://github.com/michelly-alves/Controle-de-Laboratorio/wiki/Professor)
Representa os professores.

### 3. Evento
Define os eventos de uso do laboratório.

Atributos: id, nome, dataHora, local.
### 4. Inscricao
Relação entre alunos/professores e os eventos.

## Repositórios
Os Repositories são interfaces que fornecem métodos CRUD para acessar e manipular os dados no banco de dados.

*  AlunoRepository
*  ProfessorRepository
*  EventoRepository
*  InscricaoRepository

## Fluxo Geral do Sistema
### Consulta de Horários
* O usuário faz uma requisição GET /eventos para obter a lista de horários disponíveis.
* O sistema consulta o banco de dados e retorna os eventos livres.
### Agendamento de Laboratório
* O usuário envia um POST /eventos com as informações de data, hora e sala.
* O sistema verifica a disponibilidade e agenda o horário.
### Inscrição em Eventos
* O usuário (aluno ou professor) realiza um POST /inscricoes para se inscrever em um evento.
* O sistema registra a inscrição no banco de dados e retorna a confirmação.