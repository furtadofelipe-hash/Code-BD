
CREATE DATABASE Salao_Beleza;

USE Salao_Beleza;

-- =====================================
-- 1. ENTIDADE: CLIENTE
-- =====================================

CREATE TABLE Cliente (
    id_cliente INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    telefone VARCHAR(20),
    email VARCHAR(100)
);

-- =====================================
-- 2. ENTIDADE: PROFISSIONAL
-- =====================================

CREATE TABLE Profissional (
    id_profissional INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    telefone VARCHAR(20),
    especialidade VARCHAR(100)
);

-- =====================================
-- 3. ENTIDADE: SERVICO
-- =====================================

CREATE TABLE Servico (
    id_servico INT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(150) NOT NULL,
    valor DECIMAL(10,2) NOT NULL,
    especialidade VARCHAR(100)
);

-- =====================================
-- 4. ENTIDADE: DISPONIBILIDADE
-- =====================================

CREATE TABLE Disponibilidade (
    id_disponibilidade INT AUTO_INCREMENT PRIMARY KEY,
    data DATE NOT NULL,
    hora_inicio TIME NOT NULL,
    hora_fim TIME NOT NULL,
    status VARCHAR(20) DEFAULT 'Disponivel',

    id_profissional INT NOT NULL,

    FOREIGN KEY (id_profissional)
    REFERENCES Profissional(id_profissional)
);

-- =====================================
-- 5. RELACIONAMENTO: PROFISSIONAL REALIZA SERVICO
-- =====================================

CREATE TABLE Profissional_Servico (
    id_profissional INT NOT NULL,
    id_servico INT NOT NULL,

    PRIMARY KEY (id_profissional, id_servico),

    FOREIGN KEY (id_profissional)
    REFERENCES Profissional(id_profissional),

    FOREIGN KEY (id_servico)
    REFERENCES Servico(id_servico)
);

-- =====================================
-- 6. ENTIDADE: AGENDAMENTO
-- =====================================

CREATE TABLE Agendamento (
    id_atendimento INT AUTO_INCREMENT PRIMARY KEY,
    data_hora DATETIME NOT NULL,
    status VARCHAR(30) DEFAULT 'Pendente',

    id_cliente INT NOT NULL,
    id_profissional INT NOT NULL,
    id_servico INT NOT NULL,

    FOREIGN KEY (id_cliente)
    REFERENCES Cliente(id_cliente),

    FOREIGN KEY (id_profissional)
    REFERENCES Profissional(id_profissional),

    FOREIGN KEY (id_servico)
    REFERENCES Servico(id_servico)
);
# Code-BD
