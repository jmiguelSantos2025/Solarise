<div align="center">

<img src="images/LogoSolarize.png" alt="Logo Solarise" width="180" />

# Solarise

**API de gestão de geração de energia solar, contratos e rastreabilidade criptográfica.**

[![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow?style=for-the-badge)](#status-e-pend%C3%AAncias)
[![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)](#stack-tecnol%C3%B3gica)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.136-009688?style=for-the-badge&logo=fastapi&logoColor=white)](#stack-tecnol%C3%B3gica)
[![SQLModel](https://img.shields.io/badge/SQLModel-0.0.38-008080?style=for-the-badge)](#stack-tecnol%C3%B3gica)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](#banco-de-dados-e-migra%C3%A7%C3%B5es)
[![pytest](https://img.shields.io/badge/tests-pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)](#testes)

[![Stars](https://img.shields.io/github/stars/jmiguelSantos2025/Solarise?style=flat-square&logo=github)](https://github.com/jmiguelSantos2025/Solarise/stargazers)
[![Forks](https://img.shields.io/github/forks/jmiguelSantos2025/Solarise?style=flat-square&logo=github)](https://github.com/jmiguelSantos2025/Solarise/forks)
[![Issues](https://img.shields.io/github/issues/jmiguelSantos2025/Solarise?style=flat-square&logo=github)](https://github.com/jmiguelSantos2025/Solarise/issues)
[![Pull Requests](https://img.shields.io/github/issues-pr/jmiguelSantos2025/Solarise?style=flat-square&logo=github)](https://github.com/jmiguelSantos2025/Solarise/pulls)
[![Último commit](https://img.shields.io/github/last-commit/jmiguelSantos2025/Solarise?style=flat-square)](https://github.com/jmiguelSantos2025/Solarise/commits)

</div>

---

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Stack tecnológica](#stack-tecnol%C3%B3gica)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Começando](#come%C3%A7ando)
- [Variáveis de ambiente](#vari%C3%A1veis-de-ambiente)
- [Banco de dados e migrações](#banco-de-dados-e-migra%C3%A7%C3%B5es)
- [Documentação da API](#documenta%C3%A7%C3%A3o-da-api)
- [Regras de negócio](#regras-de-neg%C3%B3cio)
- [Testes](#testes)
- [Deploy](#deploy)
- [Status e pendências](#status-e-pend%C3%AAncias)
- [Contribuindo](#contribuindo)

---

## Sobre o projeto

O **Solarise** é uma API REST desenvolvida em FastAPI para a gestão de usinas e contratos de geração de energia solar. A plataforma permite que instaladoras e locadores registrem a energia gerada mensalmente, calculem o repasse financeiro devido ao locador e emitam relatórios em PDF com garantia de integridade dos dados.

O diferencial do projeto é o uso de uma **cadeia de hashes SHA-256** (`hash_sha256` + `previous_hash`) em cada registro de geração, permitindo auditar o histórico e detectar qualquer adulteração posterior dos dados. Todo o acesso é isolado por organização (`organization_id`) e protegido por autenticação JWT.

## Funcionalidades

- **Autenticação e autorização** — cadastro, login OAuth2, tokens JWT (`access` + `refresh`), hash de senha com bcrypt e limite de tentativas de login.
- **Isolamento multi-tenant** — contratos, gerações, dashboard e PDFs restritos à organização do usuário autenticado.
- **Gestão de contratos** — criação, listagem, consulta e atualização com validação de tarifa e percentual do locador.
- **Registro de geração** — prévia de cálculo, persistência mensal com prevenção de duplicidade e auditoria da cadeia de hashes.
- **Dashboard do locador** — agregação de kWh e valor financeiro do mês atual e série histórica dos últimos 3 meses.
- **Relatório em PDF** — geração dinâmica do demonstrativo mensal com dados reais do banco e hash de integridade (ReportLab).
- **Migrações versionadas** — esquema gerenciado com Alembic.
- **Documentação interativa** — Swagger UI e ReDoc gerados automaticamente pelo FastAPI.

## Stack tecnológica

| Camada | Tecnologia |
| --- | --- |
| API | FastAPI, Pydantic v2, Uvicorn |
| ORM / Modelagem | SQLModel, SQLAlchemy 2.0 |
| Banco de dados | PostgreSQL (SQLite para testes) |
| Migrações | Alembic |
| Segurança | JWT (python-jose), bcrypt (passlib), SlowAPI (rate limit) |
| Relatórios | ReportLab |
| Configuração | pydantic-settings, python-dotenv |
| Testes | pytest, pytest-asyncio, httpx |

## Estrutura do projeto

```text
Solarise/
├── alembic/                 # Migrações do banco de dados
│   └── versions/
├── app/
│   ├── core/                # Configurações, segurança e rate limit
│   │   ├── config.py
│   │   ├── limiter.py
│   │   └── security.py
│   ├── models/              # Rotas e schemas de contratos e dashboard
│   ├── routers/             # Rotas de autenticação, geração e PDF
│   ├── schemas/             # Modelos de request/response (Pydantic)
│   ├── services/            # Cálculo, hash chain e geração de PDF
│   └── main.py              # Entrypoint da aplicação FastAPI
├── database/                # Engine e modelos SQLModel
├── images/                  # Logotipo
├── tests/                   # Suíte de testes automatizados
├── .env.example             # Modelo de variáveis de ambiente
├── CONTRACTS.md             # Especificação dos contratos da API
└── requirements.freeze.bak  # Dependências com versões fixadas
```

## Começando

### Pré-requisitos

- Python **3.13+**
- PostgreSQL (ou SQLite para desenvolvimento local)
- `pip` e `venv`

### 1. Clone o repositório

```bash
git clone https://github.com/jmiguelSantos2025/Solarise.git
cd Solarise
```

### 2. Crie e ative o ambiente virtual

```bash
python -m venv .venv
source .venv/bin/activate        # Linux / macOS
.venv\Scripts\activate           # Windows
```

### 3. Instale as dependências

```bash
pip install -r requirements.freeze.bak
pip install -r requirements-dev.txt
```

> **Nota:** `requirements.txt` está vazio no momento; as dependências pinadas encontram-se em `requirements.freeze.bak`.

### 4. Configure as variáveis de ambiente

```bash
cp .env.example .env
```

Edite o `.env` com a URL do seu banco e um `JWT_SECRET` de no mínimo 32 caracteres (veja [Variáveis de ambiente](#vari%C3%A1veis-de-ambiente)).

### 5. Aplique as migrações

```bash
alembic upgrade head
```

### 6. Inicie a aplicação

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

A API estará disponível em `http://localhost:8000`.

- Documentação interativa (Swagger): `http://localhost:8000/docs`
- Documentação alternativa (ReDoc): `http://localhost:8000/redoc`
- Health check: `http://localhost:8000/health`

## Variáveis de ambiente

| Variável | Obrigatória | Padrão | Descrição |
| --- | :---: | --- | --- |
| `DATABASE_URL` | Sim | — | URL de conexão do banco (ex.: `postgresql://user:pass@host:5432/solarise` ou `sqlite:///./solarise.db`) |
| `JWT_SECRET` | Sim | — | Chave secreta para assinatura dos tokens (mínimo de 32 caracteres) |
| `JWT_ALGORITHM` | Não | `HS256` | Algoritmo de assinatura JWT |
| `JWT_EXPIRE_HOURS` | Não | `24` | Validade do access token em horas |
| `CORS_ORIGINS` | Não | `http://localhost:3000` | Origens permitidas (separadas por vírgula, com ou sem colchetes) |
| `APP_ENV` | Não | `production` | Ambiente de execução (`development` ou `production`) |

## Banco de dados e migrações

O esquema é composto por `organizations`, `users`, `contracts` (ou `contratos`, conforme a migração aplicada) e `energy_generation`, com relacionamentos e chaves estrangeiras definidos em `database/models.py`.

```bash
# Aplicar todas as migrações pendentes
alembic upgrade head

# Reverter a última migração
alembic downgrade -1

# Gerar uma nova migração após alterar os modelos
alembic revision --autogenerate -m "descrição da alteração"
```

Em produção, execute `alembic upgrade head` antes de iniciar a aplicação.

## Documentação da API

**Base URL (dev):** `http://localhost:8000` · **Base URL (prod):** `https://solarize-api.railway.app`

A especificação detalhada de payloads e respostas está em [CONTRACTS.md](CONTRACTS.md). Rotas marcadas com 🔒 exigem `Authorization: Bearer {access_token}`.

| Método | Rota | Auth | Descrição |
| --- | --- | :---: | --- |
| `GET` | `/health` | — | Status e versão da API |
| `POST` | `/auth/register` | — | Cadastro de usuário e organização |
| `POST` | `/auth/login` | — | Login (formulário OAuth2) e emissão de tokens |
| `GET` | `/auth/profile` | 🔒 | Dados do usuário autenticado |
| `POST` | `/contracts/` | 🔒 | Cria um contrato |
| `GET` | `/contracts/` | 🔒 | Lista contratos da organização |
| `GET` | `/contracts/{contract_id}` | 🔒 | Consulta um contrato |
| `PUT` | `/contracts/{contract_id}` | 🔒 | Atualiza um contrato |
| `POST` | `/generation/preview` | 🔒 | Prévia do cálculo de repasse sem salvar |
| `POST` | `/generation/` | 🔒 | Registra geração mensal com hash chain |
| `POST` | `/generation/{contract_id}/audit` | 🔒 | Verifica a integridade da cadeia de hashes |
| `GET` | `/dashboard/landlord` | 🔒 | Agregados mensais para o locador |
| `GET` | `/pdf/{generation_id}` | 🔒 | Download do relatório em PDF |

### Exemplo de autenticação

```bash
curl -X POST http://localhost:8000/auth/login \
  -d "username=contact@solartech.com&password=Password123@$"

curl http://localhost:8000/auth/profile \
  -H "Authorization: Bearer <access_token>"
```

## Regras de negócio

- **Cálculo do repasse ao locador:** `energia_gerada × tarifa_kWh × 0,95 × percentual_locador`, com arredondamento decimal (`ROUND_HALF_UP`). O fator `0,95` representa o desconto de perdas (SCEE).
- **Cadeia de integridade:** cada registro de geração armazena `hash_sha256` calculado sobre os dados do registro concatenados ao `previous_hash` do registro anterior, iniciando com `GENESIS`. O endpoint de auditoria valida tanto o hash de cada registro quanto a continuidade da cadeia.
- **Unicidade mensal:** não é permitido registrar duas gerações para o mesmo contrato e período.
- **Imutabilidade contratual:** o percentual do locador não pode ser alterado após existirem registros de geração vinculados ao contrato.

## Testes

A suíte utiliza SQLite em memória e sobrescreve a dependência de sessão do banco, dispensando PostgreSQL para execução:

```bash
pip install -r requirements-dev.txt
pytest -v
```

Os testes cobrem autenticação, contratos, geração de energia, hash chain, dashboard, PDF, serviços e isolamento entre organizações (`tests/` e `app/tests/`).

## Deploy

A aplicação está configurada para deploy na **Railway** (`https://solarize-api.railway.app`). Defina as variáveis de ambiente do [.env.example](.env.example) na plataforma e execute `alembic upgrade head` no comando de inicialização antes de subir o Uvicorn.

## Status e pendências

O projeto está em desenvolvimento ativo. Antes de executar a aplicação a partir de alguns commits/branchs, verifique os seguintes pontos:

- `requirements.txt` está vazio — instale as dependências via `requirements.freeze.bak`.
- Alguns módulos (`database/models.py`, `app/routers/pdf_router.py`, `app/models/contratos.py`, `app/models/dashboard.py`, `app/routers/auth.py`) podem conter marcadores de conflito de merge (`<<<<<<<` / `=======` / `>>>>>>>`) oriundos de mesclagens recentes, que precisam ser resolvidos.
- [CONTRACTS.md](CONTRACTS.md) descreve parte dos endpoints com o prefixo `/geracao` e rotas adicionais (`/auth/me`, `/auth/refresh`, `/auth/invite`), enquanto o código atual utiliza `/generation` e `/auth/login`, `/auth/profile`; consulte a documentação interativa em `/docs` para as rotas efetivamente registradas.

## Contribuindo

Contribuições são bem-vindas!

1. Faça um fork do repositório e clone seu fork.
2. Crie uma branch para sua alteração: `git checkout -b feat/minha-feature`.
3. Instale as dependências e rode `pytest -v` antes de enviar.
4. Commit suas mudanças com mensagens claras e abra um Pull Request descrevendo o que foi alterado e como testar.
