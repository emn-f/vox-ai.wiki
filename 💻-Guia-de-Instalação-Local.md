# 💻 Guia de Instalação Local — Vox AI v5.1.0

Este guia descreve o passo a passo para configurar e executar o **Vox AI** na sua máquina local para fins de desenvolvimento, testes e contribuição.

---

## 📋 Pré-requisitos

Antes de iniciar, certifique-se de possuir em seu ambiente:

* [**Python 3.13**](https://www.python.org/downloads/) ou superior.
* [**Git**](https://git-scm.com/downloads).
* [**uv**](https://github.com/astral-sh/uv) (gerenciador ultrarrápido de pacotes e ambientes Python da Astral).
* Uma chave de API do [**Google Gemini (AI Studio)**](https://aistudio.google.com/).
* Uma instância ativa do [**Supabase**](https://supabase.com/) com a extensão `vector` habilitada.

---

## 🛠️ Passo a Passo

### 1. Clonar o Repositório

```bash
git clone https://github.com/emn-f/vox-ai.git
cd vox-ai
```

### 2. Criar e Sincronizar o Ambiente Virtual (via `uv`)

O projeto utiliza o **`uv`** para gerenciar dependências e garantir ambientes virtuais reprodutíveis travados via `uv.lock`:

```bash
# Sincroniza o projeto e cria o ambiente virtual automaticamente
uv sync
```

Para ativar o ambiente virtual:

* **No Linux / macOS:**
  ```bash
  source .venv/bin/activate
  ```
* **No Windows (PowerShell):**
  ```powershell
  .venv\Scripts\Activate.ps1
  ```

### 3. Configuração de Segredos (`secrets.toml` / `.env`)

O projeto busca credenciais tanto em `.streamlit/secrets.toml` quanto em variáveis de ambiente.

Crie o arquivo `.streamlit/secrets.toml`:

```toml
# .streamlit/secrets.toml

GEMINI_API_KEY = "SUA_CHAVE_DO_GOOGLE_AI_STUDIO"

[supabase]
url = "https://SEU_PROJETO.supabase.co"
key = "SUA_CHAVE_SERVICE_ROLE_DO_SUPABASE"
```

> ⚠️ **Importante:** Para desenvolvimento local com acesso total de leitura à base de conhecimento e gravação de logs, utilize a chave `service_role` privada. Nunca publique ou comite o arquivo `secrets.toml`.

### 4. Executar os Testes Automatizados

Antes de subir a aplicação, garanta que todos os testes unitários estão passando:

```bash
uv run pytest -m unit
```

---

## 🚀 Executando a Aplicação

### Opção A: Interface Streamlit (Padrão)

Inicie a interface web interativa do Vox AI:

```bash
uv run streamlit run vox_ai.py
```

O navegador abrirá automaticamente em `http://localhost:8501`.

### Opção B: API REST Headless (FastAPI)

Para rodar exclusivamente a API headless (sem a UI do Streamlit), adequada para integração com bots e serviços externos:

```bash
uv run uvicorn src.api.main:app --host 0.0.0.0 --port 8000 --reload
```

A documentação interativa Swagger estará disponível em `http://localhost:8000/docs`.

---

## 🐛 Solução de Problemas Comuns

* **Erro de `ModuleNotFoundError`:** Certifique-se de executar os comandos com `uv run` ou que o ambiente `.venv` está ativado.
* **Erro de autenticação da Gemini API (403/Invalid API Key):** Verifique se sua chave está configurada sem aspas duplas adicionais ou espaços residuais.
* **Erro de cota (429):** O Vox AI aciona automaticamente a cascata de contingência de modelos (`gemini-3.5-flash`, `gemini-3.1-flash-lite`, `gemini-2.5-flash`), mas se a sua conta não tiver cotas disponíveis, configure uma chave do AI Studio com faturamento ativo.