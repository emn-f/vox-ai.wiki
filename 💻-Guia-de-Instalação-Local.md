Este guia descreve o passo a passo para configurar e executar o **Vox AI** na sua máquina local para fins de desenvolvimento e testes.

Pré-requisitos
--------------

Antes de começar, certifique-se de ter instalado em sua máquina:

-   [**Python 3.13**](https://www.python.org/downloads/ "null") ou superior.

-   [**Git**](https://www.google.com/search?q=https://git-scm.com/downloads "null").

-   [**uv**](https://github.com/astral-sh/uv) (gerenciador de pacotes e ambientes Python).

-   Uma chave de API do [**Google Gemini (AI Studio)**](https://aistudio.google.com/ "null").

Passo a Passo
-------------

### 1\. Clonar o Repositório

Abra seu terminal e clone o projeto para sua máquina:

```
git clone https://github.com/emn-f/vox-ai.git
cd vox-ai
```

### 2\. Criar e Ativar Ambiente Virtual (via `uv`)

O projeto utiliza o **`uv`** para gerenciar dependências de forma rápida e segura.

```bash
# Cria o ambiente virtual
uv venv
```

Para ativá-lo:

**No Windows:**

```bash
.venv\Scripts\activate
```

**No macOS / Linux:**

```bash
source .venv/bin/activate
```

### 3\. Instalar Dependências (Sincronização)

Com o ambiente virtual configurado, sincronize o projeto para instalar todas as dependências declaradas no `pyproject.toml` e travadas no `uv.lock`:

```bash
uv sync
```

### 4. Configuração de Segredos (API Keys)

O projeto utiliza o gerenciamento de segredos nativo do Streamlit (`.streamlit/secrets.toml`) e **Supabase** como backend.

1.  Crie uma pasta chamada `.streamlit` na raiz do projeto (se não existir).
2.  Dentro dela, crie um arquivo chamado `secrets.toml`.
3.  Adicione as seguintes chaves:

```toml
# .streamlit/secrets.toml

GEMINI_API_KEY = "SUA_CHAVE_DO_GOOGLE_AI_STUDIO"

[supabase]
url = "SUA_URL_DO_SUPABASE"
key = "SUA_ANON_KEY_DO_SUPABASE"
```

> **Nota:** Sem essas credenciais, o chat não conseguirá acessar a Base de Conhecimento nem salvar o histórico de conversas.

### 5\. Executar a Aplicação

Inicie o servidor do Streamlit utilizando o `uv`:

```bash
uv run streamlit run vox_ai.py
```

Se tudo estiver correto, o navegador abrirá automaticamente no endereço: `http://localhost:8501`

🐛 Solução de Problemas Comuns
------------------------------

-   **Erro de `module not found`:** Verifique se você ativou o ambiente virtual (`.venv`) ou se usou o comando `uv run` para iniciar a aplicação.

-   **Erro de API Key:** Verifique se o arquivo está exatamente em `.streamlit/secrets.toml` e se a chave não contém espaços extras.