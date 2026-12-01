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
