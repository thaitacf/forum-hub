# 📝 Forum Hub

Um sistema de **fórum online** desenvolvido em **Java** com **Spring Boot**, permitindo que usuários criem, visualizem, atualizem e excluam tópicos de discussão. Este projeto foi feito como desafio da **Alura - Oracle Next Education**.

---

## 🚀 Funcionalidades

- Cadastro de usuários
- Autenticação via **Bearer Token**
- Criação de tópicos com título, mensagem e curso
- Listagem de todos os tópicos ou de um tópico específico
- Atualização de tópicos (apenas pelo autor)
- Exclusão de tópicos (apenas pelo autor)
- Regras de segurança para proteger os dados e evitar alterações indevidas

---

## 🛠 Tecnologias Utilizadas

- Java 17  
- Spring Boot  
- Maven  
- ExchangeRate API (para conversor de moedas em outro projeto)  
- Biblioteca `org.json`  
- Insomnia (para testar endpoints REST)  

---

## 📌 Endpoints

| Método | Endpoint           | Descrição                       |
|--------|------------------|---------------------------------|
| GET    | `/topicos`        | Lista todos os tópicos           |
| GET    | `/topicos/{id}`   | Lista um tópico específico       |
| POST   | `/topicos`        | Cria um novo tópico              |
| PUT    | `/topicos/{id}`   | Atualiza um tópico existente     |
| DELETE | `/topicos/{id}`   | Deleta um tópico existente       |

> **Nota:** Todos os endpoints de criação, atualização e exclusão exigem autenticação via Bearer Token.

---

## 📷 Exemplos

### Listagem de tópicos
![Listagem](src/resultado.png)

### Criação de tópico
![Criação](src/images/criacao-topico.png)

---

## 🧑‍💻 Como rodar o projeto

1. Clone este repositório:

```bash
git clone https://github.com/thaitacf
