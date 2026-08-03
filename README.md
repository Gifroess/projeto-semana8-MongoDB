# Natours API — Semana 8 | Capacitação Asimov Jr.

Projeto desenvolvido durante a **oitava semana da capacitação da área de Projetos Desktop da Asimov Jr.**

O objetivo desta atividade foi aprofundar os conhecimentos em **desenvolvimento Back-End** por meio da construção de uma API RESTful utilizando **Node.js**, **Express**, **MongoDB Atlas** e **Mongoose**. Durante o projeto foram aplicados conceitos de autenticação com JWT, autorização, modelagem de dados, relacionamentos entre documentos, tratamento de erros e operações CRUD.

---

## Tecnologias utilizadas

- Node.js
- Express
- MongoDB Atlas
- Mongoose
- JWT (JSON Web Token)
- bcryptjs
- dotenv
- slugify

---

# Funcionalidades implementadas

### Tours
- CRUD completo de Tours
- Filtros por Query Parameters
- Slug automático para URLs
- Relacionamento com Guias

### Usuários
- Cadastro de usuários
- Login
- Autenticação com JWT
- Autorização por níveis de acesso
- Proteção de rotas privadas

### Reviews
- CRUD completo de Reviews
- Relacionamento entre Reviews, Tours e Usuários
- Atualização automática da média e quantidade de avaliações dos Tours
- Rotas aninhadas (`/tours/:tourId/reviews`)

### Banco de Dados
- MongoDB Atlas
- Modelagem utilizando Mongoose
- Referências entre documentos
- Populate
- Middleware de documentos, consultas e agregações

### Segurança
- JWT Authentication
- Criptografia de senhas com bcrypt
- Tratamento global de erros

---

# Funcionalidades adicionadas

## Sistema de Tours Favoritos

Foi implementado um sistema de favoritos para usuários autenticados.

Cada usuário possui sua própria lista de tours favoritos, armazenada através de referências para a coleção de Tours.

Foram criadas as seguintes funcionalidades:

- Adicionar um tour aos favoritos
- Remover um tour dos favoritos
- Listar todos os favoritos do usuário autenticado

---

## Categorias de Tours

Foi adicionado um novo campo ao model de Tours:

- `category`

As categorias disponíveis são:

- Adventure
- Nature
- Beach
- Mountain
- Snow
- City

---

## Filtro por Categoria

Foi implementado um sistema de filtros utilizando **Query Parameters**, permitindo buscar apenas tours pertencentes a determinada categoria.

Exemplos:

```http
GET /api/v1/tours?category=mountain
```

Também é possível combinar filtros:

```http
GET /api/v1/tours?category=nature&difficulty=easy
```

---


# Autenticação

Após realizar login, a API retorna um **JWT**, que deve ser enviado nas rotas protegidas através do header:

```http
Authorization: Bearer <token>
```

---

# Como executar o projeto

### Clone o repositório

```bash
git clone <URL_DO_REPOSITORIO>
```

### Instale as dependências

```bash
npm install
```

### Configure as variáveis de ambiente

Crie um arquivo chamado **config.env** na raiz do projeto utilizando como base o arquivo **config.env.example**.

Exemplo:

```env
NODE_ENV=development
PORT=3000

DATABASE=<SUA_CONNECTION_STRING>
DATABASE_PASSWORD=<SUA_SENHA>

JWT_SECRET=<SUA_CHAVE_SECRETA>
JWT_EXPIRES_IN=90d
JWT_COOKIE_EXPIRES_IN=90
```

### Execute o projeto

```bash
npm start
```

A API ficará disponível em:

```
http://localhost:3000
```
