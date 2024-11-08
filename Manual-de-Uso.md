Código do Banco MySql

 ```bash

create database tcc;
use tcc;

create table Usuário(
 ID_Usuario int primary key not null AUTO_INCREMENT,
 Nome varchar(250) not null,
 Sobrenome varchar(250) not null,
 Email varchar(250) not null,
 Senha varchar(20) not null
 );
 
 create table Aparelhos(
 ID_Aparelho int primary key not null AUTO_INCREMENT,
 Nome_Aparelho varchar(250) not null,
 Quantidade int not null,
 Consumo float not null,
 Tempo_de_Uso float not null,
 Codigo_Usuario int not null,
 foreign key (Codigo_Usuario) references Usuário(ID_Usuario)
 );
 
 create table Tarifa(
 Valor_Tarifa float not null,
 Data_da_Tarifa date not null,
 Codigo_Usuario int not null,
 foreign key (Codigo_Usuario) references Usuário(ID_Usuario)
 );

   ```