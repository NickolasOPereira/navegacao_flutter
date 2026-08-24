<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/95e27041-7afc-44d2-960b-4b32be08f886" />
# CyberMind

Aplicativo desenvolvido em **Flutter** utilizando a linguagem **Dart**.

O projeto foi desenvolvido como uma atividade para praticar a criação de telas, navegação entre páginas, menus e estilização de aplicativos Flutter.

## 📱 Sobre o Projeto

O aplicativo possui uma tela inicial, uma tela de login e uma tela principal com opções de navegação.

A navegação foi feita de forma simples para facilitar a utilização do sistema.

## 🚀 Funcionalidades

* Tela inicial
* Tela de login
* Navegação para a tela principal
* Menu lateral na tela principal
* Tela de trabalho
* Menu inferior
* Tela de tarefas
* Tela de perfil
* Botão para sair do sistema
* Navegação entre as telas

## 🖥️ Telas do Aplicativo

### Tela Inicial

A primeira tela do aplicativo apresenta uma mensagem de boas-vindas e um botão para acessar o login.

**Elementos:**

* Ícone do sistema
* Mensagem "Bem-vindo ao Sistema"
* Botão "ENTRAR"

### Tela de Login

A tela de login permite informar:

* E-mail
* Senha

Ao clicar em **ENTRAR**, o usuário é direcionado para a tela principal.

### Tela Principal

A tela principal apresenta a mensagem:

> **Sejam Bem Vindos!**

Também possui um **menu lateral** com as opções:

* Início
* Trabalho
* Sair

### Tela de Trabalho

A tela de trabalho possui um menu inferior com três opções:

* Trabalho
* Tarefas
* Perfil

### Tela de Tarefas

Apresenta uma tela simples com o título:

> **Minhas Tarefas**

### Tela de Perfil

Apresenta informações básicas do usuário:

> **Meu Perfil**

> Usuário CyberMind

## 🎨 Paleta de Cores

O projeto utiliza a seguinte paleta de cores:

| Cor               | Código    |
| ----------------- | --------- |
| Cinza escuro      | `#1D1D1D` |
| Escuro            | `#1D1D00` |
| Verde/Azul escuro | `#001D1D` |
| Cinza             | `#333333` |

As cores foram utilizadas nos botões, menus, ícones, textos e barras do aplicativo.

## 🛠️ Tecnologias Utilizadas

* **Flutter**
* **Dart**
* **Material Design**

## 📂 Estrutura do Projeto

O projeto foi desenvolvido de forma simples, utilizando apenas três arquivos principais:

```text
lib/
│
├── main.dart
├── home.dart
└── principal.dart
```

### main.dart

Responsável pela tela inicial do aplicativo.

### home.dart

Responsável pela tela de login.

### principal.dart

Responsável pelas demais telas do sistema:

* Tela principal
* Tela de trabalho
* Tela de tarefas
* Tela de perfil
* Menu lateral
* Menu inferior

## 🔄 Navegação

O fluxo do aplicativo funciona da seguinte forma:

```text
Tela Inicial
     ↓
   Login
     ↓
Tela Principal
     ↓
  Trabalho
   ↓   ↓   ↓
Trabalho Tarefas Perfil
```

O usuário também pode utilizar o menu lateral para voltar à tela inicial ou sair do sistema.

## ▶️ Como Executar o Projeto

### 1. Instale o Flutter

É necessário ter o Flutter instalado no computador.

### 2. Clone o projeto

```bash
git clone URL_DO_REPOSITORIO
```

### 3. Entre na pasta do projeto

```bash
cd nome-do-projeto
```

### 4. Instale as dependências

```bash
flutter pub get
```

### 5. Execute o aplicativo

```bash
flutter run
```

## 👨‍💻 Autor

**Nickolas**

## 📚 Objetivo

O objetivo deste projeto é praticar conceitos básicos de desenvolvimento de aplicativos com Flutter e Dart, principalmente:

* Criação de interfaces
* Navegação entre telas
* Botões
* Menus
* Ícones
* Organização de código
* Utilização de cores
* Widgets do Flutter

---

**CyberMind — Projeto desenvolvido em Flutter e Dart.**
