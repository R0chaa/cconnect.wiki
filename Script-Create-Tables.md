CREATE TABLE condominio( id SERIAL PRIMARY KEY, CNPJ CHAR(14), nome VARCHAR(128) );

CREATE TABLE Morador( id SERIAL PRIMARY KEY, email VARCHAR(128), senha VARCHAR(128), nome_completo VARCHAR(128), residencia VARCHAR(16), telefone CHAR(14), criada_em TIMESTAMP, id_condominio INTEGER, FOREIGN KEY (id_condominio) REFERENCES condominio (id) );

CREATE TABLE Funcionario( id SERIAL PRIMARY KEY, email VARCHAR(128), senha VARCHAR(128), nome_completo VARCHAR(128), CPF CHAR(11), telefone CHAR(14), criada_em TIMESTAMP, id_condominio INTEGER, FOREIGN KEY (id_condominio) REFERENCES condominio (id));

CREATE TABLE Encomendas( id SERIAL PRIMARY KEY, data_recebimento TIMESTAMP, id_morador INTEGER, id_funcionario INTEGER, descricao VARCHAR(1024), FOREIGN KEY (id_morador) REFERENCES Morador (id), FOREIGN KEY (id_funcionario) REFERENCES Funcionario (id) );

CREATE TABLE Localidades( id SERIAL PRIMARY KEY, area VARCHAR(100), id_condominio INTEGER, FOREIGN KEY (id_condominio) REFERENCES condominio (id) );

CREATE TABLE Reservas( id SERIAL PRIMARY KEY, dia DATE, horario TIME, id_localidade INTEGER, FOREIGN KEY (id_localidade) REFERENCES Localidades (id) );

CREATE TABLE FORUM (id SERIAL PRIMARY KEY, data TIMESTAMP, mensagem VARCHAR(1000),
id_morador INTEGER, FOREIGN KEY (id_morador) REFERENCES Morador (id));