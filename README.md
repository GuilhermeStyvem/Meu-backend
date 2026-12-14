<h1 align="center">Meu Backend - API com FastAPI & JWT</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue.svg" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/JWT-Security-black?style=flat&logo=json-web-tokens" alt="JWT">
</p>

<br>

> **Sobre o projeto:** API backend de estudos construída em Python com FastAPI, para praticar autenticação via tokens JWT e organização de código por responsabilidades.

---

## Funcionalidades

- **Autenticação JWT:** geração e validação de tokens.
- **Servidor local:** aplicação construída com FastAPI e Uvicorn.
- **Modularidade:** código organizado por responsabilidades (rotas, modelos, schemas).
- **Documentação automática:** Swagger UI integrado.

## Arquitetura do Projeto

```text
Meu-backend/
├── main.py            # Ponto de entrada da API
├── auth.py            # Lógica de autenticação e tokens JWT
├── database.py        # Conexão e configuração do banco de dados
├── models.py          # Modelos de banco de dados
├── schemas.py         # Schemas do Pydantic (validação de dados)
├── routers.py         # Endpoints da aplicação
└── requirements.txt   # Dependências do projeto
```

## Como Executar

### Pré-requisitos
Certifique-se de ter o **Python 3.10+** instalado.

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/GuilhermeStyvem/Meu-backend.git
cd Meu-backend

# 2. Crie e ative um ambiente virtual (recomendado)
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# 3. Instale as dependências
pip install -r requirements.txt

# 4. Inicie o servidor
uvicorn main:app --reload
```

Acesse a documentação interativa (Swagger UI) em: `http://127.0.0.1:8000/docs`

---

## Tecnologias Utilizadas

- **FastAPI:** framework web para construção de APIs em Python.
- **Uvicorn:** servidor ASGI para rodar a aplicação.
- **JWT (JSON Web Tokens):** geração e validação de tokens de autenticação.
- **Pydantic:** validação de dados e tipagem.

---

### Autor

Desenvolvido por **Guilherme Styvem**

<p align="center">
  <a href="https://github.com/GuilhermeStyvem">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://www.linkedin.com/in/guilhermestyvem">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</p>
