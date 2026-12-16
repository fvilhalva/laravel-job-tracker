# laravel-job-tracker

Tracker de candidaturas de emprego, feito com Laravel + Inertia + Vue 3.
Projeto de estudo para praticar PHP, Laravel e Vue.

## Stack

- **Backend:** Laravel 13, autenticação por sessão/cookie (Fortify)
- **Frontend:** Inertia.js + Vue 3 (`<script setup>` + TypeScript), Tailwind, shadcn-vue
- **Banco:** SQLite (PostgreSQL planejado)
- **Testes:** Pest
- **Qualidade:** Pint (estilo) e PHPStan/Larastan (análise estática)

## Como rodar

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
composer run dev
```

Testes: `php artisan test`

---

## Casos de uso

Ator único: **Usuário autenticado**. Visitantes só acessam login e cadastro.

```mermaid
flowchart LR
    U([Usuário])

    subgraph Autenticação
        UC1(Cadastrar-se)
        UC2(Entrar / Sair)
    end

    subgraph Candidaturas
        UC3(Criar candidatura)
        UC4(Listar candidaturas)
        UC5(Filtrar por status)
        UC6(Editar candidatura)
        UC7(Excluir candidatura)
    end

    U --> UC1
    U --> UC2
    U --> UC3
    U --> UC4
    U --> UC6
    U --> UC7
    UC5 -. extend .-> UC4
```

| ID   | Caso de uso         | Descrição                                                                 |
| ---- | ------------------- | ------------------------------------------------------------------------- |
| UC01 | Criar candidatura   | O usuário informa empresa, cargo, status, data, link e anotações.         |
| UC02 | Listar candidaturas | Mostra apenas as candidaturas do próprio usuário, paginadas.              |
| UC03 | Filtrar por status  | Restringe a listagem a um status (enviado, entrevista, oferta, recusado). |
| UC04 | Editar candidatura  | Altera os dados de uma candidatura própria (inclusive mudar o status).    |
| UC05 | Excluir candidatura | Remove uma candidatura própria.                                           |

## Requisitos funcionais

| ID   | Requisito                                                                                                             |
| ---- | --------------------------------------------------------------------------------------------------------------------- |
| RF01 | O sistema deve permitir cadastro, login e logout de usuários.                                                         |
| RF02 | O usuário deve poder criar uma candidatura com: empresa, cargo, status, data, link (opcional) e anotações (opcional). |
| RF03 | O status deve ser um de: `sent`, `interview`, `offer`, `rejected`.                                                    |
| RF04 | O usuário deve ver apenas as próprias candidaturas.                                                                   |
| RF05 | A listagem deve ser paginada (10 por página).                                                                         |
| RF06 | A listagem deve poder ser filtrada por status e manter o filtro ao trocar de página.                                  |
| RF07 | O usuário deve poder editar e excluir suas candidaturas.                                                              |
| RF08 | Acessar a candidatura de outro usuário deve resultar em erro 403/404.                                                 |
| RF09 | Dados inválidos devem exibir mensagens de erro junto ao campo.                                                        |

## Requisitos não funcionais

| ID    | Categoria     | Requisito                                                                               |
| ----- | ------------- | --------------------------------------------------------------------------------------- |
| RNF01 | Segurança     | A autorização deve ser feita por Policy, nunca confiando em `user_id` vindo do request. |
| RNF02 | Segurança     | Proteção contra mass assignment (`$fillable`/`#[Fillable]` explícito).                  |
| RNF03 | Segurança     | Senhas com hash e proteção CSRF (padrão do Laravel).                                    |
| RNF04 | Desempenho    | Listagem paginada e sem consultas N+1.                                                  |
| RNF05 | Qualidade     | Fluxos principais cobertos por testes Pest (RF02 a RF08).                               |
| RNF06 | Qualidade     | Código passa em Pint e PHPStan.                                                         |
| RNF07 | Portabilidade | Rodar em SQLite e permitir troca para PostgreSQL só por configuração.                   |
| RNF08 | Usabilidade   | Interface responsiva e com suporte a tema claro/escuro (já vem no starter kit).         |

---

## Diagramas

### Modelo de classes / ER

```mermaid
classDiagram
    class User {
        +int id
        +string name
        +string email
        +string password
    }

    class JobApplication {
        +int id
        +int user_id
        +string company
        +string position
        +ApplicationStatus status
        +date applied_at
        +string url
        +text notes
    }

    class ApplicationStatus {
        <<enumeration>>
        sent
        interview
        offer
        rejected
    }

    class JobApplicationPolicy {
        +view(User, JobApplication) bool
        +update(User, JobApplication) bool
        +delete(User, JobApplication) bool
    }

    User "1" --> "0..*" JobApplication : possui
    JobApplication --> ApplicationStatus
    JobApplicationPolicy ..> JobApplication : autoriza
```

### Sequência: criar candidatura

```mermaid
sequenceDiagram
    actor U as Usuário
    participant V as Create.vue (useForm)
    participant R as routes/web.php
    participant FR as StoreJobApplicationRequest
    participant C as JobApplicationController
    participant M as JobApplication (Eloquent)

    U->>V: preenche e envia
    V->>R: POST /applications
    R->>R: middleware auth + verified
    R->>FR: valida
    alt dados inválidos
        FR-->>V: 302 + errors
        V-->>U: mostra erros nos campos
    else dados válidos
        FR->>C: store(validated)
        C->>M: $request->user()->jobApplications()->create(...)
        C-->>V: redirect para /applications
        V-->>U: lista atualizada
    end
```

### Estados do status

```mermaid
stateDiagram-v2
    [*] --> sent
    sent --> interview
    sent --> rejected
    interview --> offer
    interview --> rejected
    offer --> [*]
    rejected --> [*]
```

> Decisão em aberto: o sistema vai **impor** essas transições ou permitir
> qualquer mudança de status? (Por ora, a ideia é permitir qualquer uma.)

---

## Plano de implementação

1. Migration, Model, Factory e Enum
2. Policy
3. Form Requests
4. Controller e rotas
5. Páginas Vue (Index, Create, Edit)
6. Testes Pest
7. Acabamento (seeder, resumo no dashboard, PostgreSQL)
