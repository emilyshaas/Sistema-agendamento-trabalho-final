# Sistema de Agendamento de Serviços

## 1. Sobre o projeto

O Sistema de Agendamento de Serviços é uma aplicação desktop desenvolvida em Java, utilizando JavaFX para a interface gráfica e JPA/Hibernate para a persistência dos dados para o trabalho final
de Linguagem de Programação II.

O sistema foi desenvolvido com o objetivo de facilitar a organização de clientes, profissionais, serviços e agendamentos, centralizando as informações em uma única aplicação.


## 2. Objetivo

Desenvolver uma aplicação desktop que permita gerenciar clientes, profissionais, serviços e agendamentos de maneira simples e organizada, aplicando os conceitos de programação orientada a objetos, JavaFX, persistência de dados e banco de dados estudados durante a disciplina.

## 3. Integrantes

- Emily Schmitt Haas

## 4. Principais funcionalidades

O sistema possui as seguintes funcionalidades:

- **Painel inicial:** apresenta um resumo dos cadastros e dos agendamentos.
- **Gerenciamento de clientes:** permite cadastrar, consultar, editar e excluir clientes.
- **Gerenciamento de profissionais:** permite cadastrar, consultar, editar e excluir profissionais.
- **Gerenciamento de serviços:** permite cadastrar, consultar, editar e excluir serviços.
- **Gerenciamento de agendamentos:** permite registrar, consultar, editar e excluir agendamentos, relacionando clientes, profissionais e serviços.
- **Validação de dados:** verifica as informações inseridas para evitar dados inconsistentes.
- **Mensagens ao usuário:** apresenta mensagens de confirmação, sucesso e erro durante as operações.

## 5. Tecnologias utilizadas

- **Java 11:** linguagem de programação.
- **JavaFX 13:** desenvolvimento da interface gráfica.
- **FXML:** estruturação das telas.
- **Scene Builder:** construção e edição das interfaces.
- **Maven:** gerenciamento de dependências.
- **JPA:** especificação para persistência de dados.
- **Hibernate 6:** implementação do JPA.
- **SQLite:** banco de dados utilizado.
- **Git e GitHub:** controle de versão e armazenamento do código-fonte.
- **Apache NetBeans:** ambiente de desenvolvimento.

## 6. Estrutura do projeto

O projeto está organizado em pacotes, separando as responsabilidades de cada parte da aplicação.

```text
AgendamentoServico/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── ifrs/ibiruba/agendamentoservico/
│       │       ├── model/
│       │       ├── repository/
│       │       ├── controller/
│       │       ├── persistencia/
│       │       ├── App.java
│       │       └── module-info.java
│       │
│       └── resources/
│           ├── META-INF/
│           │   └── persistence.xml
│           └── ifrs/ibiruba/agendamentoservico/
│               ├── telaPrincipal.fxml
│               ├── telaClientes.fxml
│               ├── telaProfissionais.fxml
│               ├── telaServicos.fxml
│               └── telaAgendamentos.fxml
│
├── docs/
│   ├── diagrama-classes.png
│   └── imagens/
│       ├── tela-inicial.png
│       ├── tela-clientes.png
│       ├── tela-profissionais.png
│       ├── tela-servicos.png
│       └── tela-agendamentos.png
│
├── pom.xml
├── .gitignore
└── README.md
```

### Organização dos pacotes

- **model:** contém as entidades persistentes do sistema.
- **repository:** contém as classes responsáveis pelas operações de acesso e manipulação dos dados.
- **controller:** contém os controladores responsáveis pela interação entre as telas e as funcionalidades.
- **persistencia:** contém a configuração e o gerenciamento da persistência dos dados.
- **resources:** contém os arquivos FXML e as configurações necessárias para a aplicação.

## 7. Banco de dados

O sistema utiliza o SQLite como banco de dados, integrado por meio do JPA e Hibernate.

As informações são armazenadas localmente no arquivo `agendamento.db`, criado conforme a configuração de persistência.

A configuração do banco de dados está localizada em:

`src/main/resources/META-INF/persistence.xml`

O sistema possui quatro entidades principais:

- **Cliente:** armazena os dados dos clientes.
- **Profissional:** armazena os dados dos profissionais e suas especialidades.
- **Servico:** armazena as informações dos serviços oferecidos.
- **Agendamento:** registra os agendamentos realizados.

A entidade Agendamento possui relacionamentos com Cliente, Profissional e Servico, permitindo associar cada atendimento às informações correspondentes.

A persistência é realizada por meio de repositórios, utilizando operações e transações do JPA.

## 8. Capturas de tela

### Tela inicial

![Tela inicial](docs/imagens/tela-inicial.png)

### Cadastro de clientes

![Tela de clientes](docs/imagens/tela-clientes.png)

### Cadastro de profissionais

![Tela de profissionais](docs/imagens/tela-profissionais.png)

### Cadastro de serviços

![Tela de serviços](docs/imagens/tela-servicos.png)

### Gerenciamento de agendamentos

![Tela de agendamentos](docs/imagens/tela-agendamentos.png)

## 9. Diagrama de classes

O diagrama representa as principais classes do sistema, seus atributos e os relacionamentos entre as entidades.

![Diagrama de classes](docs/diagrama-classes.drawio.png)

## 10. Como executar o projeto

### Requisitos

Para executar a aplicação, é necessário possuir:

- JDK 11 instalado;
- Apache NetBeans;
- Maven;
- Conexão com a internet para baixar as dependências na primeira execução.

### Passos para execução

1. Clone ou baixe este repositório.
2. Abra o Apache NetBeans.
3. Selecione **File → Open Project**.
4. Localize a pasta `AgendamentoServico`.
5. Aguarde o Maven carregar as dependências.
6. Execute a classe principal `App.java`.

O banco de dados SQLite será criado conforme a configuração do projeto.

## 11. Conceitos aplicados

Durante o desenvolvimento foram aplicados os seguintes conceitos estudados na disciplina:

- Programação orientada a objetos;
- Classes, objetos, atributos e métodos;
- Separação de responsabilidades;
- Interfaces gráficas com JavaFX e FXML;
- Controllers e navegação entre telas;
- Utilização de componentes como TableView, ComboBox, TextField e Button;
- Coleções observáveis com ObservableList;
- Binding e atualização de componentes da interface;
- Persistência de dados com JPA/Hibernate;
- Relacionamentos entre entidades;
- Operações CRUD;
- Transações e tratamento de exceções;
- Expressões lambda e Stream API;
- Controle de versão com Git e GitHub.

## 12. Vídeo de apresentação

O vídeo apresenta o funcionamento do sistema, suas principais funcionalidades, navegação entre as telas, operações de cadastro e gerenciamento, persistência dos dados e relacionamentos entre as entidades.

**Link do vídeo:** 


