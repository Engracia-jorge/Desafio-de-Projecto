# Desafio-de-Projecto
# 🔹 Descrição do Projeto

Este projeto simula o funcionamento de uma oficina mecânica,
com foco na modelagem de dados e consultas SQL. 
A estrutura foi desenvolvida a partir de um modelo ER e convertida para o modelo relacional,
com implementação completa em SQL.

# 🔹 Estrutura do Banco

## Entidades e relacionamentos

Cliente

Veículo

Serviço

Funcionário

Ordem de Serviço

Peça


## Diagrama ER 

<img width="1450" height="1000" alt="Image" src="https://github.com/user-attachments/assets/040f4cc1-ba37-4854-a8ca-672a8f8d89a2" />


# Tabelas criadas


| Tabela             | Descrição                                      | Chave Primária     | Chave Estrangeira                  |
|--------------------|-----------------------------------------------|---------------------|-------------------------------------|
| clientes           | Armazena dados dos clientes                   | id_cliente          | —                                   |
| veiculos           | Dados dos veículos dos clientes               | id_veiculo          | id_cliente → clientes               |
| funcionarios       | Funcionários da oficina                       | id_funcionario      | —                                   |
| servicos           | Tipos de serviços oferecidos                  | id_servico          | —                                   |
| ordens_servico     | Registra cada atendimento realizado           | id_ordem            | id_veiculo, id_funcionario          |
| pecas              | Peças disponíveis na oficina                  | id_peca             | —                                   |
| ordem_pecas        | Peças utilizadas em cada ordem de serviço     | id_ordem, id_peca   | id_ordem → ordens_servico, id_peca → pecas |
| ordem_servicos     | Serviços realizados em cada ordem             | id_ordem, id_servico| id_ordem → ordens_servico, id_servico → servicos |

## 🔹 Scripts

script.sql com criação e inserção de dados

# Criação das tabelas

CREATE TABLE clientes (
    id_cliente INT PRIMARY KEY,
    nome VARCHAR(100),
    telefone VARCHAR(20),
    email VARCHAR(100)
);

CREATE TABLE veiculos (
    id_veiculo INT PRIMARY KEY,
    placa VARCHAR(10),
    modelo VARCHAR(50),
    ano INT,
    id_cliente INT,
    FOREIGN KEY (id_cliente) REFERENCES clientes(id_cliente)
);

CREATE TABLE funcionarios (
    id_funcionario INT PRIMARY KEY,
    nome VARCHAR(100),
    cargo VARCHAR(50)
);

CREATE TABLE servicos (
    id_servico INT PRIMARY KEY,
    descricao VARCHAR(100),
    preco DECIMAL(10,2)
);

CREATE TABLE pecas (
    id_peca INT PRIMARY KEY,
    nome VARCHAR(100),
    preco DECIMAL(10,2)
);

CREATE TABLE ordens_servico (
    id_ordem INT PRIMARY KEY,
    data DATE,
    id_veiculo INT,
    id_funcionario INT,
    FOREIGN KEY (id_veiculo) REFERENCES veiculos(id_veiculo),
    FOREIGN KEY (id_funcionario) REFERENCES funcionarios(id_funcionario)
);

CREATE TABLE ordem_pecas (
    id_ordem INT,
    id_peca INT,
    quantidade INT,
    PRIMARY KEY (id_ordem, id_peca),
    FOREIGN KEY (id_ordem) REFERENCES ordens_servico(id_ordem),
    FOREIGN KEY (id_peca) REFERENCES pecas(id_peca)
);

CREATE TABLE ordem_servicos (
    id_ordem INT,
    id_servico INT,
    PRIMARY KEY (id_ordem, id_servico),
    FOREIGN KEY (id_ordem) REFERENCES ordens_servico(id_ordem),
    FOREIGN KEY (id_servico) REFERENCES servicos(id_servico)
);


# Inserção de dados fictícios

INSERT INTO clientes VALUES
(1, 'João Silva', '912345678', 'joao@email.com'),
(2, 'Maria Costa', '923456789', 'maria@email.com');

INSERT INTO veiculos VALUES
(1, 'ABC1234', 'Toyota Corolla', 2018, 1),
(2, 'XYZ5678', 'Honda Civic', 2020, 2);

INSERT INTO funcionarios VALUES
(1, 'Carlos Mendes', 'Mecânico'),
(2, 'Ana Rocha', 'Recepcionista');

INSERT INTO servicos VALUES
(1, 'Troca de óleo', 50.00),
(2, 'Alinhamento', 80.00),
(3, 'Revisão completa', 200.00);

INSERT INTO pecas VALUES
(1, 'Filtro de óleo', 25.00),
(2, 'Pastilha de freio', 60.00);

INSERT INTO ordens_servico VALUES
(1, '2025-08-20', 1, 1),
(2, '2025-08-21', 2, 1);

INSERT INTO ordem_pecas VALUES
(1, 1, 1),
(2, 2, 2);

INSERT INTO ordem_servicos VALUES
(1, 1),
(1, 2),
(2, 3);


## consultas.sql com todas as queries

SELECT nome, telefone FROM clientes;
SELECT * FROM veiculos WHERE ano > 2020;
SELECT nome, preco * quantidade AS total_peca FROM ordem_pecas JOIN pecas USING(id_peca);
SELECT nome, preco FROM pecas ORDER BY preco DESC;

SELECT id_funcionario, COUNT(*) AS total_ordens
FROM ordens_servico
GROUP BY id_funcionario
HAVING COUNT(*) > 5;

SELECT c.nome, v.placa, os.data
FROM clientes c
JOIN veiculos v ON c.id_cliente = v.id_cliente
JOIN ordens_servico os ON v.id_veiculo = os.id_veiculo;


# 🔹 Objetivo

Demonstrar domínio em modelagem de dados, normalização,
e construção de consultas SQL complexas.
