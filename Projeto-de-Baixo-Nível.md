# Projeto de Baixo Nível
## Estrutura do Projeto
O projeto segue a arquitetura MVC (Model-View-Controller) com Spring Boot e está dividido em três pacotes principais:


* Controller: Lida com as requisições HTTP e fornece endpoints REST.
* Model: Contém as entidades principais.
* Repository: Fornece interfaces para interagir com o banco de dados.
Design das Classes
## Controllers
Os Controllers são responsáveis por receber e processar as requisições dos usuários.

### 1. AlunoController
Gerencia as operações relacionadas ao aluno. Métodos:

* List<Aluno> GetAllAlunos();
* Aluno save(@RequestBody Aluno aluno);
* login(@RequestParam String email, @RequestParam String senha);
* Aluno getAlunoById(@PathVariable("id") int id);
* Aluno getAlunoByEmail(@PathVariable("email") String email);
* Aluno updateAlunoByEmail(@RequestParam("email") String email, @RequestBody Aluno alunoDetails);
* Aluno updateAluno(@PathVariable("id") int id, @RequestBody Aluno alunoDetails);
* Void deleteAluno(@PathVariable("id") int id).

### 2. ProfessorController
Gerencia as operações relacionadas ao Professor. Métodos:
* List<Professor> GetAllProfessores();
* Professor save(@RequestBody Professor professor);
* Professor getProfessorById(@PathVariable("id") int id);
* Professor updateProfessor(@PathVariable("id") int id, @RequestBody Professor professorDetails);
* Void deleteProfessor(@PathVariable("id") int id);


### 3. EventoController
Gerencia as operações relacionadas ao evento. Métodos:
* List<Evento> getAllEventos();
* Optional<Evento> getEventoById(@PathVariable int id);
* Evento save(@RequestBody Evento evento);
* Evento update(@PathVariable int id, @RequestBody Evento eventoDetails);
* void delete(@PathVariable int id).

## Modelos
As classes do pacote Model representam as entidades do sistema.

### 1. Aluno
Representa os estudantes.

Atributos: id, nome, matricula, email e senha.
### 2. Professor
Representa os professores.
Atributos: id, nome, email e senha.

### 3. Evento
Define os eventos.
Atributos: id, nome, dataHora, local, professor_id e aluno_id.

## Fluxo Geral do Sistema
### Consulta de Horários
* O usuário faz uma requisição GET /eventos para obter a lista de horários disponíveis.
* O sistema consulta o banco de dados e retorna os eventos livres.
### Cadastro de evento no Laboratório
* O usuário envia um POST /eventos com as informações de data, hora e sala.
* O cadastra o evento.
