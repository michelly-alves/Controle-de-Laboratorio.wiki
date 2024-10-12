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

## Repository

AlunoRepository Gerencia as operações relacionadas ao Aluno no banco de dados.

Métodos herdados do JpaRepository:

* List<Aluno> findAll() – Retorna uma lista com todos os alunos.
* Optional<Aluno> findById(Long id) – Busca um aluno pelo seu ID.
* Aluno save(Aluno aluno) – Salva ou atualiza um aluno.
* void deleteById(Long id) – Exclui um aluno pelo ID.
* Métodos customizados:
* Optional<Aluno> findByEmail(String email) – Busca um aluno pelo email.

### ProfessorRepository 
Gerencia as operações relacionadas ao Professor no banco de dados.
Métodos herdados do JpaRepository:

* List<Professor> findAll() – Retorna uma lista com todos os professores.
* Optional<Professor> findById(Long id) – Busca um professor pelo seu ID.
* Professor save(Professor professor) – Salva ou atualiza um professor.
* void deleteById(Long id) – Exclui um professor pelo ID.

### EventoRepository 
Gerencia as operações relacionadas ao Evento no banco de dados.
Métodos herdados do JpaRepository:

* List<Evento> findAll() – Retorna uma lista com todos os eventos.
* Optional<Evento> findById(Long id) – Busca um evento pelo seu ID.
* Evento save(Evento evento) – Salva ou atualiza um evento.
* void deleteById(Long id) – Exclui um evento pelo ID.
