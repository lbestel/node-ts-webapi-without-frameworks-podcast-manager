# 🎙️ Gerenciador de Podcast — API REST com Node.js puro e TypeScript

> **Projeto de estudo:** API web construída **sem nenhum framework** (sem Express, sem Fastify). Apenas o módulo nativo `http` do Node.js + TypeScript.

---

## 📚 Sumário

- [Objetivo do projeto](#-objetivo-do-projeto)
- [O que você vai aprender aqui](#-o-que-você-vai-aprender-aqui)
- [Stack e ferramentas](#-stack-e-ferramentas)
- [Como rodar o projeto](#-como-rodar-o-projeto)
- [Arquitetura em camadas](#-arquitetura-em-camadas)
- [Estrutura de pastas](#-estrutura-de-pastas)
- [Explicação detalhada de cada arquivo](#-explicação-detalhada-de-cada-arquivo)
  - [Ponto de entrada](#ponto-de-entrada)
  - [Camada de Rotas](#camada-de-rotas-srcroutes)
  - [Camada de Utilitários](#camada-de-utilitários-srcutils)
  - [Camada de Modelos](#camada-de-modelos-srcmodels)
  - [Camada de Controllers](#camada-de-controllers-srccontrollers)
  - [Camada de Services](#camada-de-services-srcservices)
  - [Camada de Repositório](#camada-de-repositório-srcrepositories)
- [Fluxo completo de uma requisição](#-fluxo-completo-de-uma-requisição)
- [Endpoints disponíveis](#-endpoints-disponíveis)
- [Conceitos importantes](#-conceitos-importantes)

---

## 🎯 Objetivo do projeto

Criar uma **API REST** para gerenciar episódios de podcast que permita:

1. **Listar** todos os episódios cadastrados.
2. **Filtrar** episódios por nome do podcast via query string.

O diferencial do projeto é que tudo é feito **na mão**, sem framework, para entender o que acontece "nos bastidores" do Node.js quando se trata de HTTP.

---

## 🧠 O que você vai aprender aqui

| Conceito | Onde aparece |
|---|---|
| Servidor HTTP nativo do Node.js | `server.ts` e `app.ts` |
| Roteamento manual de URLs | `app.ts` |
| Query Strings | `filter-episodes-service.ts` |
| Arquitetura em camadas (Controller → Service → Repository) | Toda a pasta `src/` |
| TypeScript: interfaces, enums, tipos | `models/`, `utils/` |
| Leitura de arquivo JSON como banco de dados | `podcasts-repository.ts` |
| Variáveis de ambiente com `.env` | `server.ts` + `package.json` |
| Compilação e execução de TypeScript com `tsx` e `tsup` | `package.json` |

---

## 🛠️ Stack e ferramentas

| Ferramenta | Função |
|---|---|
| **Node.js** | Runtime JavaScript no servidor |
| **TypeScript** | Superset do JS com tipagem estática |
| **tsx** | Executa arquivos `.ts` diretamente em desenvolvimento (sem compilar) |
| **tsup** | Compila o projeto TypeScript para JavaScript puro (build de produção) |
| **@types/node** | Tipos TypeScript para as APIs nativas do Node.js |

> ⚠️ **Não há nenhuma dependência de runtime** (como Express). O projeto usa somente módulos nativos do Node.js (`http`, `fs`, `path`).

---

## 🚀 Como rodar o projeto

### Pré-requisitos
- Node.js instalado
- npm instalado

### Instalação

```bash
npm install
```

### Rodar em desenvolvimento (execução direta do TypeScript)

```bash
npm run start:dev
```

### Rodar em modo watch (reinicia automaticamente ao salvar)

```bash
npm run start:watch
```

### Gerar build de produção (compila TS → JS)

```bash
npm run dist
```

O servidor sobe na porta **3333** (definida no `.env`).

---

## 🏗️ Arquitetura em camadas

Este projeto segue um padrão de **separação de responsabilidades** muito comum em APIs REST. Cada camada tem uma única responsabilidade bem definida.

```
Requisição HTTP
      │
      ▼
┌─────────────┐
│   app.ts    │  ← Roteador: decide qual controller chamar
└──────┬──────┘
       │
       ▼
┌─────────────────┐
│   Controller    │  ← Recebe request, chama service, monta response
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Service      │  ← Regras de negócio (filtrar, listar, validar)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Repository    │  ← Acesso aos dados (lê o JSON)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  podcasts.json  │  ← "Banco de dados" (arquivo JSON local)
└─────────────────┘
```

### Por que usar camadas?

- **Manutenção:** Se o banco de dados mudar (ex: de JSON para PostgreSQL), você só altera o Repository.
- **Testabilidade:** Cada camada pode ser testada de forma isolada.
- **Legibilidade:** O código fica organizado e previsível.

---

## 📁 Estrutura de pastas

```
gerenciador-podcast/
├── .env                        # Variáveis de ambiente (PORT=3333)
├── .gitignore
├── package.json                # Scripts npm e dependências
├── tsconfig.json               # Configuração do compilador TypeScript
└── src/
    ├── server.ts               # Ponto de entrada: cria e sobe o servidor HTTP
    ├── app.ts                  # Roteador principal da aplicação
    │
    ├── routes/
    │   └── routes.ts           # Enum com os caminhos (paths) das rotas
    │
    ├── utils/
    │   ├── content-type.ts     # Enum com tipos de conteúdo HTTP
    │   ├── http-methods.ts     # Enum com os métodos HTTP (GET, POST...)
    │   └── status-code.ts      # Enum com os códigos de status HTTP
    │
    ├── models/
    │   ├── podcast-model.ts         # Interface: formato dos dados de um podcast
    │   └── podcast-transfer-model.ts # Interface: formato da resposta entre camadas
    │
    ├── controllers/
    │   └── podcasts-controller.ts   # Funções que recebem request e enviam response
    │
    ├── services/
    │   ├── list-episodes-service.ts    # Regra: listar todos os episódios
    │   └── filter-episodes-service.ts  # Regra: filtrar episódios por podcast
    │
    └── repositories/
        ├── podcasts-repository.ts  # Lê e filtra dados do arquivo JSON
        └── podcasts.json           # Dados dos episódios (nosso "banco de dados")
```

---

## 📄 Explicação detalhada de cada arquivo

---

### Ponto de entrada

#### `server.ts`

```typescript
import * as http from 'http'
import { app } from './app'

const server = http.createServer(app)
const port = process.env.PORT

server.listen(port, () => {
    console.log(`Servidor iniciado na porta ${port}`)
})
```

**O que faz:**
- Importa o módulo nativo `http` do Node.js.
- Importa a função `app` que contém a lógica de roteamento.
- Cria um servidor HTTP passando `app` como **callback** — ou seja, toda vez que uma requisição chegar, o Node vai executar a função `app`.
- Lê a porta do arquivo `.env` via `process.env.PORT`.
- Coloca o servidor para escutar na porta configurada.

**Conceito-chave — `http.createServer(callback)`:**
> O Node.js chama o `callback` com dois objetos: `request` (contém a URL, método, cabeçalhos, corpo da requisição) e `response` (usado para enviar a resposta ao cliente).

---

#### `app.ts`

```typescript
import * as http from 'http'
import { getFilterEpisodes, getListEpisodes } from './controllers/podcasts-controller'
import { Routes } from './routes/routes'
import { HttpMethods } from './utils/http-methods'

export const app = async (request: http.IncomingMessage, response: http.ServerResponse) => {

    const baseUrl = request.url?.split('?')[0]

    if (request.method === HttpMethods.GET && baseUrl === Routes.LIST) {
        await getListEpisodes(request, response)
    }

    if (request.method === HttpMethods.GET && baseUrl === Routes.EPISODE) {
        await getFilterEpisodes(request, response)
    }
}
```

**O que faz:**
- É o **roteador manual** da aplicação.
- Recebe toda e qualquer requisição que chegar no servidor.
- Extrai a URL base (sem query string) com `split('?')[0]`.
- Verifica o método HTTP e a URL para decidir qual controller chamar.

**Conceito-chave — `request.url?.split('?')[0]`:**
> Uma URL como `/api/podcasts?p=flow` tem duas partes:
> - Antes do `?`: `/api/podcasts` → é o **path** (caminho)
> - Depois do `?`: `p=flow` → é a **query string** (parâmetros)
>
> O `.split('?')[0]` pega apenas o caminho, separando os parâmetros. Isso é necessário para comparar com as rotas definidas no enum `Routes`.

---

### Camada de Rotas: `src/routes/`

#### `routes.ts`

```typescript
export enum Routes {
    LIST = '/api/list',
    EPISODE = '/api/podcasts'
}
```

**O que faz:**
- Define os **caminhos (paths)** das rotas da API usando um `enum`.

**Conceito-chave — `enum`:**
> Um `enum` (enumeração) é um jeito de nomear um conjunto fixo de valores constantes. Em vez de escrever a string `'/api/list'` espalhada pelo código (o que pode gerar erros de digitação), você usa `Routes.LIST`. Isso garante consistência e facilita refatorações.

---

### Camada de Utilitários: `src/utils/`

#### `http-methods.ts`

```typescript
export enum HttpMethods {
    GET = 'GET',
    POST = 'POST',
    PUT = 'PUT',
    DELETE = 'DELETE'
}
```

**O que faz:**
- Centraliza os métodos HTTP como constantes tipadas.
- Evita strings mágicas espalhadas pelo código.

**Os métodos HTTP mais comuns:**
| Método | Uso |
|---|---|
| `GET` | Buscar dados |
| `POST` | Criar dados |
| `PUT` | Atualizar dados completos |
| `DELETE` | Remover dados |

---

#### `content-type.ts`

```typescript
export enum ContentType {
    JSON = "application/json"
}
```

**O que faz:**
- Define o tipo de conteúdo que a API retorna.
- `application/json` informa ao cliente (browser, Postman, etc.) que a resposta está no formato JSON.
- Esse valor é enviado no **cabeçalho HTTP** `Content-Type`.

---

#### `status-code.ts`

```typescript
export enum StatusCode {
    // 2xx Success
    OK = 200,
    CREATED = 201,
    ACCEPTED = 202,
    NO_CONTENT = 204,

    // 3xx Redirection
    MOVED_PERMANENTLY = 301,
    FOUND = 302,
    NOT_MODIFIED = 304,

    // 4xx Client Errors
    BAD_REQUEST = 400,
    UNAUTHORIZED = 401,
    FORBIDDEN = 403,
    NOT_FOUND = 404,
    METHOD_NOT_ALLOWED = 405,
    CONFLICT = 409,
    UNPROCESSABLE_ENTITY = 422,
    TOO_MANY_REQUESTS = 429,

    // 5xx Server Errors
    INTERNAL_SERVER_ERROR = 500,
    NOT_IMPLEMENTED = 501,
    BAD_GATEWAY = 502,
    SERVICE_UNAVAILABLE = 503,
    GATEWAY_TIMEOUT = 504
}
```

**O que faz:**
- Centraliza todos os códigos de status HTTP da aplicação.

**Os mais usados neste projeto:**
| Código | Nome | Quando usar |
|---|---|---|
| `200` | OK | Requisição bem-sucedida, retorna dados |
| `204` | No Content | Sucesso, mas sem dados para retornar |

---

### Camada de Modelos: `src/models/`

> Os modelos definem o "formato" (tipagem) dos dados que trafegam pela aplicação. São contratos TypeScript.

#### `podcast-model.ts`

```typescript
export interface PodcastModel {
    podcastName: string;
    episode: string;
    videoId: string;
    categories: string[]
}
```

**O que faz:**
- Define a estrutura de um episódio de podcast.
- É o **contrato de dados** que garante que todo podcast terá esses campos.

**Campos:**
| Campo | Tipo | Descrição |
|---|---|---|
| `podcastName` | `string` | Nome do podcast (ex: "flow") |
| `episode` | `string` | Título do episódio |
| `videoId` | `string` | ID do vídeo no YouTube |
| `categories` | `string[]` | Array de categorias (ex: ["tecnologia", "programação"]) |

**Conceito-chave — `interface`:**
> Uma `interface` no TypeScript define a "forma" de um objeto. Se você tentar criar um objeto que não satisfaz a interface (por exemplo, esquecendo o campo `episode`), o TypeScript vai mostrar um erro em tempo de compilação — antes mesmo de rodar o código.

---

#### `podcast-transfer-model.ts`

```typescript
import { PodcastModel } from "./podcast-model"

export interface PodcastTransferModel {
    statusCode: number,
    body: PodcastModel[]
}
```

**O que faz:**
- Define o formato de dados que **trafega entre as camadas** da aplicação (de Service para Controller).
- É um envelope que carrega junto o **código de status HTTP** e o **corpo da resposta**.

**Por que isso existe?**
> O Service precisa comunicar ao Controller não só os dados encontrados, mas também qual status HTTP deve ser enviado (200 se encontrou dados, 204 se não encontrou nada). Em vez de retornar múltiplos valores separados, o `PodcastTransferModel` empacota tudo em um único objeto.

---

### Camada de Controllers: `src/controllers/`

#### `podcasts-controller.ts`

```typescript
import { IncomingMessage, ServerResponse } from 'http'
import { serviceListEpisodes } from '../services/list-episodes-service'
import { serviceFilterEpisodes } from '../services/filter-episodes-service'
import { ContentType } from '../utils/content-type'
import { PodcastTransferModel } from '../models/podcast-transfer-model'

const defaultContent = { 'content-type': ContentType.JSON }

export const getListEpisodes = async (request: IncomingMessage, response: ServerResponse) => {
    const content: PodcastTransferModel = await serviceListEpisodes()
    
    response.writeHead(content.statusCode, defaultContent)
    response.write(JSON.stringify(content.body))
    response.end()
}

export const getFilterEpisodes = async (request: IncomingMessage, response: ServerResponse) => {
    const content: PodcastTransferModel = await serviceFilterEpisodes(request.url)

    response.writeHead(content.statusCode, defaultContent)
    response.write(JSON.stringify(content.body))
    response.end()
}
```

**O que faz:**
- É o **ponto de contato** entre o mundo HTTP (request/response) e a lógica de negócio (services).
- Recebe o `request` e `response` do Node.js.
- Chama o Service adequado, passando os dados necessários.
- Usa o resultado do Service para montar e enviar a resposta HTTP.

**Funções exportadas:**

`getListEpisodes(request, response)`
- Chama `serviceListEpisodes()` sem parâmetros (lista tudo).
- Escreve o cabeçalho da resposta com `writeHead` (status + content-type).
- Serializa o body para JSON com `JSON.stringify`.
- Finaliza a resposta com `response.end()`.

`getFilterEpisodes(request, response)`
- Passa `request.url` (ex: `/api/podcasts?p=flow`) para o service.
- O resto é idêntico ao `getListEpisodes`.

**Conceito-chave — `response.writeHead`, `response.write`, `response.end`:**
> Esses três métodos constroem a resposta HTTP passo a passo:
> - `writeHead(statusCode, headers)` → define o status e os cabeçalhos
> - `write(data)` → escreve o corpo da resposta
> - `end()` → sinaliza que a resposta foi completamente enviada

**Conceito-chave — `JSON.stringify`:**
> Converte um objeto/array JavaScript para uma string JSON. Necessário porque o `response.write` só aceita strings ou Buffers.

---

### Camada de Services: `src/services/`

> Os services contêm as **regras de negócio**. Eles não sabem nada sobre HTTP (não recebem `request` ou `response`). Apenas processam dados.

#### `list-episodes-service.ts`

```typescript
import { PodcastTransferModel } from "../models/podcast-transfer-model"
import { repositoryPodcast } from "../repositories/podcasts-repository"
import { StatusCode } from "../utils/status-code"

export const serviceListEpisodes = async(): Promise<PodcastTransferModel> => {
    let responseFormat: PodcastTransferModel = {
        statusCode: 0,
        body: []
    }

    const data = await repositoryPodcast()

    responseFormat = {
        statusCode: data.length !== 0 ? StatusCode.OK : StatusCode.NO_CONTENT,
        body: data
    }

    return responseFormat
}
```

**O que faz:**
- Chama o repositório sem passar nenhum filtro (busca tudo).
- Define o `statusCode` de forma inteligente:
  - Se encontrou dados → `200 OK`
  - Se o array veio vazio → `204 No Content`
- Retorna o objeto no formato `PodcastTransferModel`.

**Conceito-chave — Operador ternário:**
```typescript
data.length !== 0 ? StatusCode.OK : StatusCode.NO_CONTENT
```
> Equivale a: "Se tem dados, retorna 200. Se não tem, retorna 204."

---

#### `filter-episodes-service.ts`

```typescript
import { repositoryPodcast } from "../repositories/podcasts-repository"
import { PodcastTransferModel } from "../models/podcast-transfer-model"
import { StatusCode } from "../utils/status-code"

export const serviceFilterEpisodes = async (podcastName: string | undefined): Promise<PodcastTransferModel> => {
    let responseFormat: PodcastTransferModel = {
        statusCode: 0,
        body: []
    }

    const queryString = podcastName?.split('?p=')[1] || ""
    const data = await repositoryPodcast(queryString)

    responseFormat = {
        statusCode: data.length !== 0 ? StatusCode.OK : StatusCode.NO_CONTENT,
        body: data
    }

    return responseFormat
}
```

**O que faz:**
- Recebe a URL completa (ex: `/api/podcasts?p=flow`).
- Extrai o valor do parâmetro `p` da query string.
- Passa o nome do podcast para o repositório filtrar.
- Retorna o resultado com o status code adequado.

**Conceito-chave — Parsing de Query String manual:**
```typescript
const queryString = podcastName?.split('?p=')[1] || ""
```
> A URL `/api/podcasts?p=flow` é dividida em `['api/podcasts', 'flow']`. O `[1]` pega o segundo elemento: `'flow'`. O `|| ""` garante que, se não houver query string, o valor seja uma string vazia (e não `undefined`).

**Por que `?p=` e não `?podcastName=`?**
> É uma escolha de design de API. O `p` é apenas o nome do parâmetro escolhido para indicar o podcast. Poderia ser qualquer outro nome.

---

### Camada de Repositório: `src/repositories/`

> O repositório é a única camada que **acessa os dados**. Se no futuro você trocar o JSON por um banco de dados real, só esta camada precisa mudar.

#### `podcasts-repository.ts`

```typescript
import fs from 'fs'
import path from 'path'
import { PodcastModel } from '../models/podcast-model'

const pathData = path.join(__dirname, '../repositories/podcasts.json')

export const repositoryPodcast = async (podcastName?: string): Promise<PodcastModel[]> => {
    const language = 'utf-8'

    const rawData = fs.readFileSync(pathData, language)
    let jsonFile = JSON.parse(rawData)

    if (podcastName) {
        jsonFile = jsonFile.filter((podcast: PodcastModel) => podcast.podcastName === podcastName)
    }

    return jsonFile
}
```

**O que faz:**
- Lê o arquivo `podcasts.json` do disco usando o módulo nativo `fs`.
- Converte o conteúdo de string JSON para objeto JavaScript com `JSON.parse`.
- Se um `podcastName` foi fornecido, filtra o array para retornar só os episódios daquele podcast.
- Retorna o array (completo ou filtrado) tipado como `PodcastModel[]`.

**Conceito-chave — `path.join` e `__dirname`:**
> - `__dirname` é uma variável global do Node.js que contém o caminho absoluto da **pasta do arquivo atual**.
> - `path.join` concatena partes de caminhos de forma segura (funciona no Windows e no Linux, pois usa o separador correto `/` ou `\`).

**Conceito-chave — `fs.readFileSync`:**
> Lê um arquivo de forma **síncrona** (bloqueia a execução até terminar). A alternativa assíncrona seria `fs.promises.readFile`. Para um banco de dados JSON simples como este, o síncrono é aceitável.

**Conceito-chave — `JSON.parse`:**
> Converte uma string JSON para um objeto/array JavaScript. É o inverso de `JSON.stringify`.

**Conceito-chave — `Array.filter`:**
> Cria um novo array contendo apenas os elementos que satisfazem a condição passada. Aqui, mantém só os podcasts cujo `podcastName` é igual ao filtro.

---

#### `podcasts.json`

```json
[
    {
        "podcastName": "flow",
        "episode": "COMO GANHAR DINHEIRO COM O MERCADO IMOBILIÁRIO - Mônica Medeiros",
        "videoId": "gAHW9f0asLE",
        "categories": ["investimento", "dinheiro"]
    },
    {
        "podcastName": "flow",
        "episode": "VICE-PRESIDENTE DA KASPERSKY - Claudio Martinelli",
        "videoID": "wD6oFpEEAak",
        "categories": ["tecnologia", "programação"]
    },
    {
        "podcastName": "venus",
        "episode": "FLÁVIO BOLSONARO - Inteligência Ltda. Podcast #1806",
        "videoID": "GWRMgy_C5Kg",
        "categories": ["política", "eleição"]
    }
]
```

**O que é:**
- O **"banco de dados"** da aplicação — um simples arquivo JSON que simula uma coleção de episódios.
- Em um projeto real, esses dados viriam de um banco como PostgreSQL, MongoDB, etc.
- Contém 3 episódios de 2 podcasts diferentes: `flow` e `venus`.

---

## 🔄 Fluxo completo de uma requisição

### Exemplo 1: `GET /api/list`

```
Cliente → GET /api/list
           │
           ▼
        app.ts
        ├── baseUrl = '/api/list'
        └── chama getListEpisodes(request, response)
                   │
                   ▼
           podcasts-controller.ts → getListEpisodes()
                   │
                   ▼
           list-episodes-service.ts → serviceListEpisodes()
                   │
                   ▼
           podcasts-repository.ts → repositoryPodcast()
                   │   (sem filtro → retorna tudo)
                   ▼
           podcasts.json  →  lê e retorna os 3 episódios
                   │
                   ▼
           service → statusCode: 200, body: [3 episódios]
                   │
                   ▼
           controller → response 200 application/json
                   │
                   ▼
         Cliente recebe o JSON com todos os episódios
```

---

### Exemplo 2: `GET /api/podcasts?p=flow`

```
Cliente → GET /api/podcasts?p=flow
           │
           ▼
        app.ts
        ├── baseUrl = '/api/podcasts'  ← split('?')[0]
        └── chama getFilterEpisodes(request, response)
                   │
                   ▼
           podcasts-controller.ts → getFilterEpisodes()
           └── passa request.url = '/api/podcasts?p=flow'
                   │
                   ▼
           filter-episodes-service.ts → serviceFilterEpisodes('/api/podcasts?p=flow')
           └── queryString = 'flow'  ← split('?p=')[1]
                   │
                   ▼
           podcasts-repository.ts → repositoryPodcast('flow')
           └── filtra: podcast.podcastName === 'flow'
                   │
                   ▼
           podcasts.json → retorna 2 episódios do "flow"
                   │
                   ▼
           service → statusCode: 200, body: [2 episódios]
                   │
                   ▼
           controller → response 200 application/json
                   │
                   ▼
         Cliente recebe apenas os episódios do podcast "flow"
```

---

## 📡 Endpoints disponíveis

### `GET /api/list`
Retorna todos os episódios cadastrados.

**Exemplo de resposta:**
```json
[
    {
        "podcastName": "flow",
        "episode": "COMO GANHAR DINHEIRO COM O MERCADO IMOBILIÁRIO - Mônica Medeiros",
        "videoId": "gAHW9f0asLE",
        "categories": ["investimento", "dinheiro"]
    },
    {
        "podcastName": "venus",
        "episode": "FLÁVIO BOLSONARO - Inteligência Ltda. Podcast #1806",
        "videoID": "GWRMgy_C5Kg",
        "categories": ["política", "eleição"]
    }
]
```

---

### `GET /api/podcasts?p={nome-do-podcast}`
Filtra e retorna os episódios de um podcast específico.

**Exemplo de requisição:**
```
GET http://localhost:3333/api/podcasts?p=flow
```

**Exemplo de resposta:**
```json
[
    {
        "podcastName": "flow",
        "episode": "COMO GANHAR DINHEIRO COM O MERCADO IMOBILIÁRIO - Mônica Medeiros",
        "videoId": "gAHW9f0asLE",
        "categories": ["investimento", "dinheiro"]
    },
    {
        "podcastName": "flow",
        "episode": "VICE-PRESIDENTE DA KASPERSKY - Claudio Martinelli",
        "videoID": "wD6oFpEEAak",
        "categories": ["tecnologia", "programação"]
    }
]
```

**Códigos de status:**
- `200 OK` → Encontrou episódios.
- `204 No Content` → Nenhum episódio encontrado com aquele nome.

---

## 💡 Conceitos importantes

### O que é uma API REST?

> REST (Representational State Transfer) é um conjunto de convenções para criar APIs web. Uma API REST usa os métodos HTTP (`GET`, `POST`, `PUT`, `DELETE`) para operar sobre recursos (como episódios de podcast) e retorna dados geralmente em JSON.

### Por que usar TypeScript neste projeto?

> TypeScript adiciona tipagem estática ao JavaScript. Isso significa que erros de tipo (ex: passar uma `string` onde se espera um `number`) são detectados em tempo de compilação, antes do código rodar. No projeto, interfaces como `PodcastModel` e `PodcastTransferModel` garantem consistência nos dados que trafegam entre camadas.

### Por que não usar Express?

> Este projeto foi construído sem Express intencionalmente, para entender o que acontece "por baixo dos panos". O Express e outros frameworks fazem exatamente o que o `app.ts` faz (roteamento), mas de forma muito mais elegante e com mais recursos. Entender o código nativo ajuda a valorizar e usar melhor os frameworks.

### O que é Query String?

> A parte da URL que vem depois do `?`. Por exemplo, em `/api/podcasts?p=flow`, a query string é `p=flow`. É usada para passar parâmetros opcionais para a API. No HTTP, múltiplos parâmetros são separados por `&`: `?p=flow&categoria=tecnologia`.

### O que é `async/await`?

> São palavras-chave para trabalhar com operações assíncronas de forma legível. O `async` declara que uma função é assíncrona (retorna uma `Promise`). O `await` pausa a execução até que a `Promise` seja resolvida.

---

## ⚙️ Configuração do projeto

### `.env`

```
PORT=3333
```

- Arquivo que armazena variáveis de ambiente.
- A porta `3333` pode ser alterada aqui sem mexer no código.
- O `tsx` carrega este arquivo automaticamente com a flag `--env-file=.env`.
- **Nunca commitar dados sensíveis** (senhas, chaves de API) no `.env` — por isso ele está no `.gitignore`.

---

### `tsconfig.json`

```json
{
    "compilerOptions": {
        "target": "es2016",
        "module": "commonjs",
        "outDir": "./dist",
        "rootDir": "./src",
        "strict": true,
        "esModuleInterop": true
    }
}
```

| Opção | Significado |
|---|---|
| `target: "es2016"` | Compila para JavaScript compatível com ES2016 |
| `module: "commonjs"` | Usa o sistema de módulos do Node.js (`require`/`module.exports`) |
| `outDir: "./dist"` | Pasta onde o código compilado é gerado |
| `rootDir: "./src"` | Pasta raiz do código-fonte TypeScript |
| `strict: true` | Ativa todas as verificações de tipo rigorosas |
| `esModuleInterop: true` | Permite usar `import fs from 'fs'` em vez de `import * as fs from 'fs'` |

---

### `package.json` — Scripts

| Script | Comando | Descrição |
|---|---|---|
| `start:dev` | `tsx --env-file=.env src/server.ts` | Roda direto o TS em dev |
| `start:watch` | `tsx watch --env-file=.env src/server.ts` | Dev com hot-reload |
| `dist` | `tsup src` | Compila TS → JS para produção |
| `start:dist` | `npm run dist && node src/server.ts` | Build + executa produção |
