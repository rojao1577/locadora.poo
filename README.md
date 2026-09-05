# LocaFácil

Sistema web para gerenciamento de uma locadora de veículos, desenvolvido como projeto da disciplina de **Programação Orientada a Objetos** da **Universidade Federal do Agreste de Pernambuco (UFAPE)**.

O projeto foi desenvolvido com arquitetura cliente-servidor, utilizando **Spring Boot** no backend, **Next.js** no frontend, **PostgreSQL** para persistência dos dados e **Docker** para execução integrada dos serviços.

---

## Informações Acadêmicas

- **Universidade:** Universidade Federal do Agreste de Pernambuco (UFAPE)
- **Curso:** Ciência da Computação
- **Disciplina:** Programação Orientada a Objetos
- **Professor:** Igor Medeiros Vanderlei
- **Período:** II
- **Turno:** Noite

---

## Equipe

- João Gabriel
- João Vitor
- José Erasmo Barros
- Lucas Fraga

---

## Sobre o Projeto

O **LocaFácil** foi desenvolvido para centralizar as principais operações de uma locadora de veículos em um único sistema.

A aplicação permite gerenciar:

- clientes;
- funcionários;
- categorias de veículos;
- veículos;
- locações;
- itens de locação;
- pagamentos.

Além dos cadastros básicos, o sistema aplica regras de negócio relacionadas ao processo de locação, como controle da disponibilidade dos veículos, cálculo do valor da diária, cálculo do valor total da locação, verificação de inadimplência e finalização da locação com devolução do veículo.

---

## Principais Funcionalidades

### Clientes

- Cadastro de clientes
- Listagem de clientes
- Exclusão de clientes
- Validação de CPF
- Controle de score de crédito
- Verificação de inadimplência

### Funcionários

- Cadastro de funcionários
- Listagem de funcionários
- Exclusão de funcionários
- Validação de CPF
- Validação de cargo
- Validação de salário

### Categorias

- Cadastro de categorias
- Listagem de categorias
- Exclusão de categorias
- Definição do valor base da diária
- Validação para impedir remoção de categorias vinculadas a veículos

### Veículos

- Cadastro de veículos
- Listagem de veículos
- Exclusão de veículos
- Associação entre veículo e categoria
- Controle de status:
  - `DISPONIVEL`
  - `ALUGADO`
  - `MANUTENCAO`

### Locações

- Registro de locações
- Associação de cliente, funcionário e veículo
- Criação dos itens da locação
- Cálculo automático da quantidade de dias
- Cálculo do valor total da locação
- Alteração do status do veículo para `ALUGADO`
- Finalização da locação
- Registro da data de devolução
- Cálculo de multa quando aplicável
- Retorno do veículo para o status `DISPONIVEL`

### Itens de Locação

- Criação automática durante o registro da locação
- Associação entre locação e veículo
- Registro do valor da diária
- Registro da quantidade de dias

### Pagamentos

- Cadastro de pagamentos
- Listagem de pagamentos
- Exclusão de pagamentos
- Associação do pagamento a uma locação
- Validação de valor, data e forma de pagamento

---

## Modelo de Domínio

As principais classes do domínio são:

- `Pessoa`
- `Cliente`
- `Funcionario`
- `Categoria`
- `Veiculo`
- `Locacao`
- `ItemLocacao`
- `Pagamento`
- `StatusVeiculo`

A classe `Pessoa` é abstrata e serve como base para `Cliente` e `Funcionario`.

O projeto utiliza conceitos de Programação Orientada a Objetos como:

- encapsulamento;
- herança;
- abstração;
- polimorfismo;
- associações entre objetos;
- interfaces;
- enumerações.

---

## Arquitetura da Aplicação

O projeto utiliza uma arquitetura cliente-servidor organizada em camadas.

```text
Frontend - Next.js / React
          ↓
      API REST / JSON
          ↓
      Controllers
          ↓
     DTOs / Conversores
          ↓
        Fachada
          ↓
 Cadastros / Regras de Negócio
          ↓
   Repositories - Spring Data JPA
          ↓
      PostgreSQL
