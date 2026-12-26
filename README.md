# 📚 API REST — Catálogo de Livros e Autores

![MIT License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Status](https://img.shields.io/badge/status-active-brightgreen)

API RESTful para gerenciamento de acervos literários, construída com Node.js, Express e MongoDB Atlas seguindo padrões modernos de engenharia de back-end.

## 📝 Índice

- [Sobre o projeto](#-sobre-o-projeto)  
- [Tecnologias](#-tecnologias)  
- [Arquitetura](#️-arquitetura)  
- [Funcionalidades](#️-funcionalidades)  
- [Estrutura de pastas](#-estrutura-de-pastas)  
- [Instalação](#️-instalação)  
- [Configuração](#-configuração)  
- [Execução](#️-execução)  
- [Tratamento de erros](#-tratamento-de-erros)
- [Rotas](#-rotas-da-api)  
- [Filtros e Paginação](#-filtros-e-paginação)  
- [Variáveis de ambiente](#-variáveis-de-ambiente)  
- [Boas Práticas](#-boas-práticas-aplicadas)  
- [Autor](#-autor)  
- [Licença](#-licença)

## 📖 Sobre o Projeto

- Projeto desenvolvido com arquitetura modular em camadas, separando responsabilidades entre controllers, models, routes, middlewares e configurações.
- Persistência de dados NoSQL em nuvem com MongoDB Atlas e modelagem de entidades relacionadas.
- Tratamento centralizado de erros, middlewares personalizados e boas práticas de estruturação de APIs.

---

## 🛠 Tecnologias

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB Atlas](https://img.shields.io/badge/MongoDB%20Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=for-the-badge&logo=mongoose&logoColor=white)
![JavaScript ESModules](https://img.shields.io/badge/ES%20Modules-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![dotenv](https://img.shields.io/badge/dotenv-8DD6F9?style=for-the-badge&logo=dotenv&logoColor=black)

---

## 🏗️ Arquitetura

- **Routes** → `definição dos endpoints`
- **Controllers** → `regras de negócio`
- **Models** → `schema do MongoDB (Mongoose)`
- **Middlewares** → `interceptação de requisições`
- **Errors** → `tratamento centralizado de erros`
- **Config** → `conexão com banco de dados`
- **App.js** → `configuração principal do Express`
- **Server.js** → `inicialização do servidor`

---

## ⚙️ Funcionalidades

### Autores

- Cadastrar, atualizar, buscar por ID e deletar autores
- Retornar todos os autores cadastrados com suporte a paginação dinâmica
- Encontrar detalhes de um autor específico
- Edpoint dedicado para listar todos os livros associados a um autor específico (`/autores/:id/livros`)

### Livros

- Cadastrar, atualizar, buscar por ID e deletar livros
- Retornar a coleção de livros com suporte a paginação dinâmica
- Endpoint de busca dinâmica (`/livros/busca`) para localizar livros por critérios específicos (como título, editora, etc.)

---

## 📁 Estrutura de Pastas

```text
src/
│
├── config/          # Conexão com MongoDB e configurações gerais
├── controllers/     # Lógica das requisições
├── errors/          # Classes de erro personalizadas
├── middlewares/     # Middlewares (auth, validações, etc.)
├── models/          # Schemas do MongoDB (Mongoose)
├── routes/          # Definição das rotas da API
├── app.js           # Configuração do Express
│
server.js            # Inicialização do servidor
```

---

## ⚙️ Instalação

### 1. Clone o repositório

```bash
git clone https://github.com/mguilhermegomes/api-rest-livraria-mongodb.git
```

### 2. Acesse a pasta

```bash
cd api-rest-livraria-mongodb
```

### 3. Instale as dependências

```bash
npm install
```

---

## 🔐 Configuração

Crie um arquivo `.env` na raiz do projeto:

```js
PORT=3000
MONGO_URI=sua_string_de_conexao_mongodb_atlas
```

---

## ▶️ Execução

**Execute o comando:**

```bash
npm run dev
```

**O servidor rodará em:**

```bash
http://localhost:3000
```

---

## ❌ Tratamento de Erros

A API possui um sistema centralizado de erros baseado em classes personalizadas.

Exemplo:

- `ErroBase` → classe principal de erro
- `ErroNaoEncontrado` → erros 404
- Middleware de captura global de erros

Isso garante respostas padronizadas da API:

```json
{
  "message": "Erro interno do servidor.",
  "status": 500
}
```

---

## ╰┈➤ Rotas da API

### Autores

- `GET /autores`
- `GET /autores/:id`
- `GET /autores/:id/livros`
- `POST /autores`
- `PUT /autores/:id`
- `DELETE /autores/:id`

### Livros

- `GET /livros`
- `GET /livros/busca`
- `GET /livros/:id`
- `POST /livros`
- `PUT /livros/:id`
- `DELETE /livros/:id`

---

## 🔍 Filtros e Paginação

### Paginação e Ordenação

Disponível em `GET /livros`, `GET /autores` e `GET /livros/busca`

- `limite`: Quantidade de registros por página (Padrão: 3)
- `pagina`: Número da página desejada (Padrão: 1)
- `ordenacao`: Campo e ordem de ordenação (Ex: `titulo:1` para crescente ou `titulo:-1` para decrescente)

### Filtros Dinâmicos (Livros)

Disponível em `GET /livros/busca`. Permite combinar os seguintes critérios:

- `titulo`: Busca parcial por termo (Case-insensitive via Regex)
- `editora`: Busca parcial por termo (Case-insensitive via Regex)
- `precoMin` / `precoMax`: Filtro por faixa de preço

**Exemplo:**

```js
GET /livros/busca?titulo=node&precoMin=20&precoMax=80
```

---

## 🌱 Variáveis de Ambiente

| Variável  | Descrição                       |
| --------- | ------------------------------- |
| PORT      | Porta onde a API será executada |
| MONGO_URI | String de conexão com MongoDB   |

---

## ✅ Boas Práticas Aplicadas

- Separação de responsabilidades (MVC adaptado)
- Uso de middlewares
- Tratamento centralizado de erros
- Estrutura escalável
- Uso de variáveis de ambiente
- Organização modular

---

## 👨‍💻 Autor

Desenvolvido por **Guilherme Gomes**  
Projeto de estudo em desenvolvimento backend com Node.js + MongoDB

🔗 **LinkedIn:** <https://www.linkedin.com/in/mguilherme-gomes/>  
🔗 **GitHub:** <https://github.com/mguilhermegomes>

---

## 📄 Licença

Este projeto está sob a licença MIT.

```text
MIT License

Copyright (c) 2026 Marcio Guilherme Araujo Gomes

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

**⭐ Se este projeto te ajudou ou você achou interessante, considere deixar uma estrela no repositório.**
