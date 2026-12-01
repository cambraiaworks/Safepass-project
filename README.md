# SAFEpass — Desafio 01: Identidade e Autenticação

## 1. Sobre o projeto

O SAFEpass é uma plataforma desenvolvida durante a Residência em Software e Inteligência Artificial, realizada pela Universidade Católica de Brasília em parceria com o Porto Digital.

Este repositório documenta a implementação do **Desafio 01 — Identidade e Autenticação**, responsável pelo gerenciamento de usuários, cadastro, login, controle de sessões, recuperação de senhas e mecanismos de segurança da plataforma.

O objetivo desta etapa é fornecer uma estrutura segura de autenticação, permitindo que os usuários acessem a plataforma de acordo com suas credenciais e permissões.

## 2. Funcionalidades implementadas

O Desafio 01 contempla as seguintes funcionalidades:

- Cadastro de usuários com nome, e-mail, senha e tipo de conta.
- Login utilizando e-mail e senha.
- Autenticação por tokens JWT.
- Gerenciamento e renovação de sessões.
- Encerramento de sessões (logout).
- Consulta dos dados do usuário autenticado.
- Recuperação de senha por e-mail.
- Redefinição de senha utilizando token temporário.
- Controle de acesso baseado em papéis de usuário (RBAC).
- Proteção das rotas por autenticação e permissões.
- Limitação de tentativas em operações sensíveis.

## 3. Tecnologias utilizadas

### Backend
- Python 3.12
- FastAPI
- PostgreSQL 16
- SQLAlchemy
- Alembic
- Pydantic
- Argon2id
- PyJWT
- SMTP para envio de e-mails.

### Frontend
- Next.js
- React
- TypeScript
- Tailwind CSS
- React Hook Form
- Zod
- TanStack Query

### Ferramentas de desenvolvimento
- Git e GitHub
- Docker
- Swagger / OpenAPI
- ChatGPT
- Claude

## 4. Arquitetura e organização

O backend utiliza FastAPI com organização modular e separação de responsabilidades.

A estrutura do módulo de autenticação segue a divisão entre rotas, serviços, repositórios, modelos e schemas.

Principais diretórios e arquivos:

```text
backend/
├── app/
│   ├── core/
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── security.py
│   │   ├── dependencies.py
│   │   └── rate_limit.py
│   │
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── router.py
│   │   │   ├── service.py
│   │   │   ├── repository.py
│   │   │   ├── models.py
│   │   │   ├── schemas.py
│   │   │   └── exceptions.py
│   │   │
│   │   └── users/
│   │       ├── models.py
│   │       ├── repository.py
│   │       └── schemas.py
│   │
│   └── main.py
│
├── alembic/
│   └── versions/
├── tests/
│   ├── unit/
│   └── integration/
├── scripts/
├── Dockerfile
├── pyproject.toml
├── alembic.ini
└── .env.example
```

No frontend, as funcionalidades de autenticação estão organizadas em:

```text
frontend/frontend/src/
├── features/
│   └── auth/
│       ├── api.ts
│       ├── hooks.ts
│       ├── schemas.ts
│       ├── types.ts
│       └── components/
│
├── lib/
│   └── api/
│       └── client.ts
│
└── app/
    └── (public)/
        └── login/
```

## 5. Segurança e autenticação

A segurança foi uma das principais preocupações durante o desenvolvimento do Desafio 01.

Foram implementados mecanismos para proteger credenciais, sessões e operações de autenticação.

### Proteção de senhas

As senhas não são armazenadas diretamente no banco de dados. É utilizado o algoritmo Argon2id para gerar hashes, permitindo a verificação das credenciais sem armazenar a senha original.

### Autenticação JWT

O sistema utiliza JWT para autenticar os usuários.

O token de acesso possui validade configurável, com padrão de 15 minutos. O sistema também utiliza refresh tokens, com validade padrão de 7 dias, para permitir a renovação das sessões.

### Gerenciamento de sessões

Os tokens são armazenados em cookies HttpOnly, reduzindo a exposição das credenciais a scripts executados no navegador.

Os refresh tokens são armazenados no banco somente em formato de hash SHA-256.

A renovação utiliza rotação de tokens: um refresh token válido é substituído por outro, e o anterior é revogado.

O sistema também identifica a reutilização de tokens já revogados e pode invalidar todas as sessões do usuário.

### Recuperação de senha

O sistema gera tokens temporários para recuperação de senha.

Esses tokens:
- Possuem validade limitada, configurada para 30 minutos por padrão.
- São armazenados no banco em formato de hash.
- Podem ser utilizados somente uma vez.
- Após a alteração da senha, as sessões existentes são invalidadas.

A resposta da solicitação de recuperação é genérica, evitando revelar se determinado e-mail possui cadastro.

### Limitação de tentativas

Foram implementados limites de requisições para reduzir tentativas excessivas nas operações de cadastro, login e recuperação de senha.

O controle atual utiliza armazenamento em memória, sendo adequado ao ambiente de execução com uma única instância.

## 6. Principais endpoints da API

A API utiliza o prefixo `/api/v1`.

| Método | Endpoint | Finalidade |
|---|---|---|
| POST | `/auth/register` | Cadastro de usuário |
| POST | `/auth/login` | Autenticação |
| POST | `/auth/refresh` | Renovação da sessão |
| POST | `/auth/logout` | Encerramento da sessão |
| GET | `/auth/me` | Consulta do usuário autenticado |
| POST | `/auth/forgot-password` | Solicitação de recuperação de senha |
| POST | `/auth/reset-password` | Redefinição da senha |

### Exemplo de cadastro

Requisição:

```json
{
  "full_name": "Maria Silva",
  "email": "maria@email.com",
  "password": "Senha123",
  "account_type": "user"
}
```

O cadastro valida os dados enviados, verifica a existência do e-mail, gera o hash da senha e cria a conta.

A senha deve possuir pelo menos 8 caracteres e conter letras e números.

Os tipos de conta aceitos no cadastro público são `user`, `provider` e `company`.

### Exemplo de login

Requisição:

```json
{
  "email": "maria@email.com",
  "password": "Senha123"
}
```

Após a validação das credenciais, o sistema inicia uma sessão e define os cookies de autenticação.

## 7. Banco de dados

O PostgreSQL é utilizado para armazenar os dados de usuários e informações relacionadas à autenticação.

As principais tabelas relacionadas à identidade são:

- `users`: armazena informações dos usuários, incluindo e-mail, nome, papel, status e hash da senha.
- `refresh_tokens`: registra os hashes dos tokens de renovação, validade e revogação.
- `password_reset_tokens`: armazena os hashes dos tokens de recuperação de senha, validade e utilização.

As alterações na estrutura do banco são gerenciadas pelo Alembic, por meio de migrations.

## 8. Configuração do ambiente

### Pré-requisitos

- Python 3.12 ou superior.
- uv.
- PostgreSQL 16 ou Docker.
- Node.js e pnpm, caso também seja necessário executar o frontend.

### 8.1 Configuração do banco de dados

Na raiz do projeto, execute:

```bash
docker compose up -d db mailpit
```

Esse comando inicia o PostgreSQL e o Mailpit, utilizado para visualizar os e-mails enviados durante o desenvolvimento.

### 8.2 Configuração do backend

Entre na pasta:

```bash
cd backend
```

Copie o arquivo de variáveis de ambiente:

No Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

No Linux ou macOS:

```bash
cp .env.example .env
```

Configure as variáveis necessárias no arquivo `.env`:

```env
ENVIRONMENT=development

DATABASE_URL=postgresql+psycopg://safepass:safepass@localhost:5432/safepass

JWT_SECRET=SUBSTITUA_POR_UMA_CHAVE_SEGURA

ACCESS_TOKEN_MINUTES=15
REFRESH_TOKEN_DAYS=7
PASSWORD_RESET_MINUTES=30

COOKIE_SECURE=false

CORS_ORIGINS=["http://localhost:3000"]
FRONTEND_URL=http://localhost:3000

SMTP_HOST=localhost
SMTP_PORT=1025
```

Gere uma chave JWT para desenvolvimento com:

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Não utilize chaves de exemplo em produção. Em ambiente de produção, configure HTTPS e `COOKIE_SECURE=true`.

### 8.3 Instalação das dependências

Ainda dentro da pasta `backend`, execute:

```bash
uv sync
```

### 8.4 Execução das migrations

Para criar as tabelas do banco:

```bash
uv run alembic upgrade head
```

### 8.5 Inserção dos dados iniciais

Execute:

```bash
uv run python -m scripts.seed
```

Esse comando prepara os dados iniciais necessários, incluindo os planos utilizados no fluxo de cadastro.

### 8.6 Inicialização do backend

Execute:

```bash
uv run fastapi dev app/main.py
```

A API ficará disponível em:

```text
http://localhost:8000
```

A documentação interativa poderá ser acessada em:

```text
http://localhost:8000/docs
```

O serviço de visualização de e-mails ficará disponível em:

```text
http://localhost:8025
```

## 9. Execução do frontend

Para executar a interface, entre na pasta:

```bash
cd frontend/frontend
```

Configure o arquivo `.env.local` a partir do `.env.example`, mantendo as seguintes variáveis:

```env
API_URL=http://localhost:8000
NEXT_PUBLIC_API_BASE=/api/v1
```

Instale as dependências:

```bash
pnpm install
```

Inicie o ambiente de desenvolvimento:

```bash
pnpm dev
```

A interface ficará disponível em:

```text
http://localhost:3000
```

O frontend utiliza a API do backend para realizar operações de autenticação, cadastro, logout e recuperação de senha.

## 10. Testes e validação

Foram utilizadas diferentes formas de validação para verificar o funcionamento das funcionalidades de autenticação.

Entre elas:

- Testes unitários dos serviços de autenticação.
- Testes dos mecanismos de segurança.
- Testes de cadastro e login.
- Verificação de credenciais incorretas.
- Testes de renovação e revogação de tokens.
- Testes de recuperação e redefinição de senha.
- Testes de integração da API.

Para executar os testes unitários relacionados à autenticação e segurança:

```bash
uv run pytest tests/unit/modules/auth tests/unit/test_security.py
```

Os testes de integração dependem de um PostgreSQL configurado para testes. **Utilize exclusivamente um banco de teste**, pois a preparação dos testes de integração cria e limpa tabelas.

Para executar essa suíte:

```bash
uv run pytest tests/integration
```

## 11. Utilização de Inteligência Artificial no desenvolvimento

Durante o desenvolvimento do Desafio 01, foram utilizadas principalmente duas ferramentas de inteligência artificial: ChatGPT e Claude.

O ChatGPT foi utilizado como apoio na criação do código do backend e frontend, incluindo a implementação dos mecanismos de segurança, análise de erros e correção de problemas durante a execução.

O Claude foi utilizado principalmente no processo de integração, analisando a documentação técnica do projeto, os arquivos README e CLAUDE.md para compreender a arquitetura, os padrões de desenvolvimento e os contratos de comunicação.

As ferramentas auxiliaram a equipe a superar dificuldades relacionadas à quantidade reduzida de desenvolvedores, à falta de experiência em algumas tecnologias e à complexidade da integração.

A utilização ocorreu por meio de conversas diretas com as ferramentas, sem integração com APIs de inteligência artificial dentro da aplicação.

Dessa forma, **o SAFEpass não depende de chaves de API da OpenAI ou da Anthropic para executar suas funcionalidades de autenticação**.

As respostas geradas pelas ferramentas eram analisadas e validadas pela equipe por meio da execução do código, testes no Swagger e verificações manuais.

## 12. Considerações finais

O Desafio 01 estabeleceu a estrutura de identidade e autenticação do SAFEpass, implementando mecanismos para cadastro, gerenciamento de sessões, recuperação de senhas e proteção de acesso.

O uso de inteligência artificial durante o desenvolvimento contribuiu para ampliar a capacidade técnica da equipe, auxiliar na resolução de problemas e facilitar a integração entre diferentes partes da aplicação.

O resultado foi uma estrutura de autenticação organizada, com mecanismos de segurança, documentação e testes, preparada para atender às necessidades de identidade da plataforma SAFEpass.
