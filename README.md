# VassCommerce — Painel de Produtos

Aplicação front-end desenvolvida em React para gerenciamento do catálogo de produtos do VassCommerce. O projeto consome uma API REST desenvolvida em Spring Boot e permite visualizar, cadastrar, editar, excluir e filtrar produtos.

O desenvolvimento foi realizado como atividade prática da disciplina de Laboratório de Programação FullStack, aplicando os conceitos estudados nas aulas de React.

## Funcionalidades

### Vitrine de produtos
- Listagem de produtos em cartões.
- Exibição de nome, descrição, categoria, preço e estoque.
- Identificação de produtos em promoção, com preço original riscado.
- Indicação de produtos esgotados.
- Filtro de produtos por categoria.
- Busca de produtos pelo nome.

### Gerenciamento de produtos
- Cadastro de novos produtos.
- Edição de produtos existentes, com formulário preenchido automaticamente.
- Exclusão de produtos com confirmação.
- Atualização da vitrine após cadastrar, editar ou excluir produtos.

### Validação e tratamento de erros
- Validação dos campos obrigatórios no formulário.
- Exibição de mensagens de validação retornadas pela API.
- Tratamento de erros HTTP, incluindo respostas 400 e 422.
- Exibição de avisos de sucesso e erro para as operações realizadas.

## Tecnologias utilizadas

- **React:** construção da interface e dos componentes.
- **JavaScript:** lógica e funcionalidades da aplicação.
- **Vite:** ferramenta de desenvolvimento e build.
- **CSS:** estilização da interface.
- **CSS Modules:** organização dos estilos dos componentes.
- **Fetch API:** comunicação com a API REST.
- **Spring Boot:** tecnologia utilizada no desenvolvimento da API disponibilizada para o projeto.
- **Oxlint:** análise estática do código.

## Organização do projeto

A aplicação utiliza o padrão Feature-First, organizando os arquivos por funcionalidades.

```text
vasscommerce-web/
├── public/
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   ├── index.css
│   │
│   ├── shared/
│   │   ├── api/
│   │   │   └── http.js
│   │   ├── components/
│   │   │   ├── Aviso.jsx
│   │   │   ├── Cabecalho.jsx
│   │   │   ├── Campo.jsx
│   │   │   └── index.js
│   │   └── utils/
│   │       └── formatarMoeda.js
│   │
│   └── features/
│       └── catalogo/
│           ├── components/
│           ├── hooks/
│           ├── pages/
│           ├── services/
│           ├── utils/
│           └── index.js
│
├── index.html
├── jsconfig.json
├── vite.config.js
├── package.json
└── README.md
```

### Organização das pastas

- **shared:** componentes, funções e recursos compartilhados pela aplicação.
- **shared/api:** função centralizada para realizar requisições HTTP.
- **shared/components:** componentes reutilizáveis, como avisos, cabeçalho e campos de formulário.
- **shared/utils:** funções utilitárias, como formatação de valores monetários.
- **features/catalogo:** concentra as funcionalidades relacionadas ao catálogo de produtos.
- **components:** componentes visuais da funcionalidade.
- **hooks:** hooks personalizados para gerenciamento de estados e requisições.
- **pages:** páginas da aplicação, incluindo catálogo e formulário de produtos.
- **services:** funções responsáveis pela comunicação com os endpoints da API.
- **utils:** funções auxiliares para conversão e validação dos dados do formulário.

## Como executar o projeto

### 1. Pré-requisitos

Antes de iniciar, é necessário ter instalado:

- Node.js LTS (versão 22 ou 24).
- npm.
- JDK 17 ou superior.
- VS Code ou outro editor de código.

### 2. Executar a API

A aplicação depende da API REST do VassCommerce, disponibilizada separadamente.

É necessário ter o arquivo `vasscommerce-api.jar` fornecido para a atividade.

Abra um terminal na pasta onde o arquivo JAR está localizado e execute:

```bash
java -jar vasscommerce-api.jar
```

A API estará disponível em:

```text
http://localhost:8080
```

Documentação Swagger:

```text
http://localhost:8080/swagger-ui.html
```

Mantenha esse terminal aberto durante a execução do front-end.

**Observação:** no ambiente local utilizado durante o desenvolvimento, o JAR também pode ser executado a partir da pasta `vasscommerce-api`, utilizando:

```powershell
java -jar .\target\vasscommerce-api.jar
```

### 3. Executar o front-end

Abra outro terminal, entre na pasta `vasscommerce-web` e instale as dependências:

```bash
npm install
```

Para iniciar a aplicação em ambiente de desenvolvimento:

```bash
npm run dev
```

Acesse:

```text
http://localhost:5173
```

### 4. Gerar a versão de produção

Para verificar o código:

```bash
npm run lint
```

Para gerar a versão de produção:

```bash
npm run build
```

Para visualizar a versão gerada:

```bash
npm run preview
```

A aplicação ficará disponível em:

```text
http://localhost:4173
```

A API Spring Boot também precisa estar em execução para que as funcionalidades de consulta e gerenciamento de produtos funcionem.

## Comunicação com a API

A aplicação utiliza os endpoints REST disponibilizados pela API do VassCommerce.

| Método HTTP | Endpoint | Funcionalidade |
|---|---|---|
| GET | `/api/categorias` | Listar categorias |
| GET | `/api/produtos` | Listar produtos |
| GET | `/api/produtos/{id}` | Buscar produto por ID |
| POST | `/api/produtos` | Cadastrar produto |
| PUT | `/api/produtos/{id}` | Atualizar produto |
| DELETE | `/api/produtos/{id}` | Excluir produto |

O Vite utiliza um proxy para encaminhar as requisições iniciadas com `/api` para o servidor Spring Boot na porta 8080, permitindo que o front-end consuma a API sem precisar realizar chamadas diretas para outra origem durante o desenvolvimento e o preview.

## Observações

Os dados dos produtos são armazenados em memória pela API. Portanto, ao reiniciar o servidor, os dados retornam aos registros de exemplo disponibilizados inicialmente.

---

**Projeto acadêmico — Laboratório de Programação FullStack**

Desenvolvido com React e Vite.