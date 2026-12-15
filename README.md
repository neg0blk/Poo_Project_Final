# Sistema de Gerenciamento de Alunos (`pooproject`)

Aplicação desktop desenvolvida em **Java** com interface gráfica em **Swing** para o cadastro e gerenciamento de alunos, utilizando **Hibernate ORM** para persistência de dados em banco **MySQL**[cite: 1].

Projeto desenvolvido para a disciplina de **Programação Orientada a Objetos (POO)** na **Universidade Estadual do Piauí (UESPI)**[cite: 1].

---

## Funcionalidades

* **Cadastro de Alunos:** Inserção de novos registros (matrícula, nome, data de nascimento, idade, telefone e CPF) com opção de definir a posição na lista local[cite: 1].
* **Listagem e Busca:** Visualização de todos os alunos cadastrados e pesquisa individual por número de matrícula ou posição[cite: 1].
* **Atualização de Dados:** Edição de informações cadastrais de alunos existentes[cite: 1].
* **Exclusão:** Remoção de registros tanto da lista em memória quanto do banco de dados[cite: 1].
* **Análise Etária:** Identificação rápida do aluno mais novo e do aluno mais velho cadastrados[cite: 1].
* **Exportação:** Geração de arquivo de texto/CSV (`alunos.txt`) contendo os dados dos alunos[cite: 1].

---

## Tecnologias Utilizadas

* **Java 25**[cite: 1]
* **Java Swing** (Interface Gráfica / NetBeans GUI Builder)[cite: 1]
* **Maven** (Gerenciamento de dependências e build)[cite: 1]
* **Hibernate ORM 7.4.17** & **Jakarta Persistence 3.2**[cite: 1]
* **MySQL** (`mysql-connector-j 9.5.0`)[cite: 1]

---

## Estrutura do Projeto

```text
pooproject/
├── pom.xml                                      # Configurações e dependências Maven
└── src/main/
    ├── java/com/uespi/pooproject/
    │   ├── Pooproject.java                      # Classe principal (entry point)
    │   ├── Bean/
    │   │   └── Aluno.java                       # Entidade JPA mapeada para a tabela 'aluno'
    │   ├── dados/
    │   │   ├── AlunoDados.java                  # Regras de negócio, CRUD e exportação
    │   │   └── RemocaoAlunoDAO.java             # Lógica auxiliar de remoção na lista
    │   ├── interfaces/
    │   │   └── AlunoDAO.java                    # Interface de acesso a dados
    │   ├── persistance/
    │   │   └── HibernateUtil.java               # Gerenciamento da SessionFactory do Hibernate
    │   ├── swing/
    │   │   ├── Frame.java                       # Tela principal
    │   │   ├── TelaAtualizar.java               # Tela de edição de aluno
    │   │   ├── TelaExcluir.java                 # Tela de remoção de aluno
    │   │   ├── TelaListagem.java                # Tela de listagem geral
    │   │   ├── TelaMaisNovoMaisVelho.java       # Tela de consulta por idade extrema
    │   │   └── TelaPesquisa.java                # Tela de busca por matrícula
    │   └── utils/
    │       └── Utils.java                       # Utilitários e validações
    └── resources/
        └── hibernate.cfg.xml                    # Configuração de conexão com o MySQL[cite: 1]
```

---

## Pré-requisitos e Configuração

1. **Java JDK 25** (ou compatível) e **Maven** instalados[cite: 1].
2. **MySQL Server** em execução na porta `3306`[cite: 1].
3. Crie o banco de dados no MySQL antes de iniciar a aplicação:
   ```sql
   CREATE DATABASE pooproject;
   ```
   *(As tabelas são criadas e atualizadas automaticamente pelo Hibernate através da propriedade `hibernate.hbm2ddl.auto=update`)*[cite: 1].
4. Caso o seu MySQL utilize usuário ou senha diferentes do padrão (`root` sem senha), edite o arquivo `src/main/resources/hibernate.cfg.xml`[cite: 1]:
   ```xml
   <property name="hibernate.connection.username">seu_usuario</property>
   <property name="hibernate.connection.password">sua_senha</property>
   ```

---

## Como Executar

Clone o repositório e execute via Maven ou pela sua IDE de preferência (NetBeans, IntelliJ IDEA, Eclipse):

```bash
# Clonar o repositório
git clone [https://github.com/seu-usuario/pooproject.git](https://github.com/seu-usuario/pooproject.git)

# Entrar na pasta do projeto
cd pooproject

# Compilar e executar
mvn clean compile exec:java
```
