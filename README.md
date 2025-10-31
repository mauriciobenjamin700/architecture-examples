# Arquiteturas

## 🧩 1. Estrutura **Básica (App pequeno ou script modular)**

Ideal para pequenos projetos ou ferramentas CLI.

```
meu_projeto/
├── main.py
├── utils/
│   ├── __init__.py
│   ├── helpers.py
│   └── validators.py
└── requirements.txt
```

**Descrição:**

* `main.py` → ponto de entrada.
* `utils/` → funções auxiliares reutilizáveis.
* `requirements.txt` → dependências do projeto.

➡️ Simples, mas já modular: você separa a lógica e mantém funções isoladas.

---

## 🧱 2. Estrutura **Modular (aplicações médias)**

Com separação por **módulos funcionais** e camadas (controllers, services, models).

```
meu_projeto/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── controllers/
│   │   ├── __init__.py
│   │   ├── user_controller.py
│   │   └── product_controller.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── user_service.py
│   │   └── product_service.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user_model.py
│   │   └── product_model.py
│   └── repositories/
│       ├── __init__.py
│       ├── user_repository.py
│       └── product_repository.py
├── tests/
│   ├── __init__.py
│   ├── test_users.py
│   └── test_products.py
├── requirements.txt
└── README.md
```

**Padrões aplicados:**

* Separação por **camadas de responsabilidade (MVC-like)**.
* Cada módulo (`user`, `product`, etc.) tem suas próprias lógicas.
* `repositories/` cuida do acesso a dados (ex: banco de dados).

➡️ Boa escalabilidade até dezenas de endpoints.

---

## 🧠 3. Estrutura **por Domínios (Domain-Driven Design)**

Mais avançada — ideal para grandes projetos com múltiplos contextos de negócio.

```
meu_projeto/
├── app/
│   ├── __init__.py
│   ├── core/                   # núcleo genérico (infra, exceptions, base)
│   │   ├── config.py
│   │   ├── exceptions.py
│   │   └── database.py
│   ├── modules/
│   │   ├── users/
│   │   │   ├── __init__.py
│   │   │   ├── models.py
│   │   │   ├── repositories.py
│   │   │   ├── services.py
│   │   │   └── controllers.py
│   │   ├── products/
│   │   │   ├── __init__.py
│   │   │   ├── models.py
│   │   │   ├── repositories.py
│   │   │   ├── services.py
│   │   │   └── controllers.py
│   │   └── __init__.py
│   ├── api/
│   │   ├── routes.py
│   │   ├── middlewares.py
│   │   └── dependencies.py
│   ├── main.py
│   └── container.py            # injeção de dependência
├── scripts/                    # scripts auxiliares (migrações, seeds, etc.)
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── requirements.txt
└── pyproject.toml
```

**Padrões aplicados:**

* Divisão por **módulo de domínio** (`users`, `products`, etc.).
* Cada módulo é **autônomo** (tem seus próprios models, services e controllers).
* `core/` → elementos compartilhados.
* `api/` → camadas de exposição (rotas, middlewares).
* `container.py` → inversão de dependência (DI Container).
* `tests/` divididos por tipo.

➡️ Excelente para projetos **FastAPI**, **Django**, ou **Flask** de larga escala.

---

## 🏗️ 4. Estrutura **para Aplicações Monolíticas Modulares com FastAPI**

```
app/
├── __init__.py
├── main.py
├── api/
│   ├── v1/
│   │   ├── routes_users.py
│   │   ├── routes_products.py
│   │   └── __init__.py
│   └── dependencies.py
├── core/
│   ├── config.py
│   ├── security.py
│   └── logging_config.py
├── db/
│   ├── base.py
│   ├── models.py
│   ├── session.py
│   └── migrations/
├── modules/
│   ├── users/
│   │   ├── schemas.py
│   │   ├── crud.py
│   │   ├── models.py
│   │   └── services.py
│   └── products/
│       ├── schemas.py
│       ├── crud.py
│       ├── models.py
│       └── services.py
└── tests/
    ├── test_users.py
    └── test_products.py
```

➡️ Este formato é o **mais comum em projetos FastAPI ou Flask grandes**.
É compatível com DDD e permite evolução modular.

---

## ⚙️ 5. Estrutura **para Múltiplos Pacotes (Monorepo)**

Quando você tem vários serviços ou SDKs dentro do mesmo repositório:

```
monorepo/
├── services/
│   ├── users_service/
│   │   ├── app/
│   │   └── tests/
│   └── billing_service/
│       ├── app/
│       └── tests/
├── libs/
│   ├── shared_utils/
│   ├── data_models/
│   └── auth_sdk/
├── scripts/
│   ├── deploy.sh
│   └── run_tests.py
├── docker-compose.yml
└── pyproject.toml
```

➡️ Cada **serviço** é isolado, mas compartilha **bibliotecas comuns** (`libs/`).
Ideal para **microserviços** ou **arquiteturas orientadas a pacotes**.

---

## 🧭 Recomendações gerais

| Boa prática                  | Descrição                                                                                       |
| ---------------------------- | ----------------------------------------------------------------------------------------------- |
| ✅ Use `__init__.py`          | Indica que o diretório é um módulo Python.                                                      |
| ✅ Separe responsabilidades   | Controllers, services, models, utils em pastas distintas.                                       |
| ✅ Tipagem forte              | Use `pydantic`, `dataclasses` e `typing` para modelos e validações.                             |
| ✅ Testes organizados         | Tenha estrutura de testes espelhando os módulos do app.                                         |
| ✅ Use `pyproject.toml`       | Centralize dependências e metadados do projeto (melhor que `setup.py`).                         |
| ✅ Padrão de importação claro | `from app.modules.users.services import UserService` é preferível a imports relativos confusos. |
