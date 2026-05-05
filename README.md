# 🚀 Neo4j Java

Este projeto demonstra uma integração simples entre Java e o banco de dados em grafo **Neo4j**, utilizando o driver oficial.

## 📌 Objetivo

Criar nós do tipo `Pessoa` e relacionamentos `AMIGO` entre eles, utilizando a linguagem Cypher.

---

## 🧠 Conceitos aplicados

* Banco de dados em grafo
* Modelagem com nós e relacionamentos
* Cypher Query Language
* Integração Java + Neo4j
* Transações com driver oficial

---

## 🛠️ Tecnologias utilizadas

* Java
* Neo4j
* Maven
* Driver oficial Neo4j

---

## ⚙️ Como executar o projeto

### 1. Subir o Neo4j com Docker

docker run \
--name neo4j \
-p 7474:7474 \
-p 7687:7687 \
-e NEO4J_AUTH=neo4j/<sua_senha> \
-d neo4j

-> Substitui <sua_senha> por uma senha de sua escolha

### 2. Executar o projeto

---

## 📊 O que o código faz

Cria os seguintes nós:

Alessandra
Leandra
Pria

E os relacionamentos:

Alessandra -> Leandra (AMIGO)
Alessandra -> Pria (AMIGO)
