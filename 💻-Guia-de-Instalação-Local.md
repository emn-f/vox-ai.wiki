Este guia descreve o passo a passo para configurar e executar o **Vox AI** na sua máquina local para fins de desenvolvimento e testes.

Pré-requisitos
--------------

Antes de começar, certifique-se de ter instalado em sua máquina:

-   [**Python 3.10**](https://www.python.org/downloads/ "null") ou superior.

-   [**Git**](https://www.google.com/search?q=https://git-scm.com/downloads "null").

-   Uma chave de API do [**Google Gemini (AI Studio)**](https://aistudio.google.com/ "null").

Passo a Passo
-------------

### 1\. Clonar o Repositório

Abra seu terminal e clone o projeto para sua máquina:

```
git clone [https://github.com/emn-f/vox-ai.git](https://github.com/emn-f/vox-ai.git)
cd vox-ai
```

### 2\. Criar e Ativar Ambiente Virtual

É altamente recomendado usar um ambiente virtual (`venv`) para isolar as dependências do projeto e evitar conflitos.

**No Windows:**

```
python -m venv .venv
.venv\Scripts\activate
```

**No macOS / Linux:**

```
python3 -m venv .venv
source .venv/bin/activate
```

### 3\. Instalar Dependências

Com o ambiente virtual ativado, instale as bibliotecas listadas no `requirements.txt`:

```
pip install --upgrade pip
pip install -r requirements.txt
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

Inicie o servidor do Streamlit:

```
streamlit run vox_ai.py
```

Se tudo estiver correto, o navegador abrirá automaticamente no endereço: `http://localhost:8501`

🐛 Solução de Problemas Comuns
------------------------------

-   **Erro de `module not found`:** Verifique se você ativou o ambiente virtual (`.venv`) antes de rodar o comando `streamlit run`.

-   **Erro de API Key:** Verifique se o arquivo está exatamente em `.streamlit/secrets.toml` e se a chave não contém espaços extras.