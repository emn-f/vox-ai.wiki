Este guia descreve o passo a passo para configurar e executar o **VoxAI** na sua máquina local para fins de desenvolvimento e testes.

Pré-requisitos
--------------

Antes de começar, certifique-se de ter instalado em sua máquina:

*   [**Python 3.10**](https://www.python.org/downloads/) ou superior.
    
*   [**Git**](https://www.google.com/search?q=https://git-scm.com/downloads).
    
*   Uma chave de API do [**Google Gemini (AI Studio)**](https://aistudio.google.com/).
    

Passo a Passo
-------------

### 1\. Clonar o Repositório

Abra seu terminal e clone o projeto para sua máquina:

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   git clone [https://github.com/emn-f/vox-ai.git](https://github.com/emn-f/vox-ai.git)  cd vox-ai   `

### 2\. Criar e Ativar Ambiente Virtual

É altamente recomendado usar um ambiente virtual (venv) para isolar as dependências do projeto e evitar conflitos.

**No Windows:**

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   python -m venv .venv  .venv\Scripts\activate   `

**No macOS / Linux:**

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   python3 -m venv .venv  source .venv/bin/activate   `

### 3\. Instalar Dependências

Com o ambiente virtual ativado, instale as bibliotecas listadas no requirements.txt:

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   pip install --upgrade pip  pip install -r requirements.txt   `

### 4\. Configuração de Segredos (API Key)

O projeto utiliza o gerenciamento de segredos nativo do Streamlit. Você precisa criar o arquivo de configuração manualmente, pois ele não é versionado por segurança.

1.  Crie uma pasta chamada .streamlit na raiz do projeto (se não existir).
    
2.  Dentro dela, crie um arquivo chamado secrets.toml.
    
3.  Adicione o seguinte conteúdo:
    

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   # .streamlit/secrets.toml  GEMINI_API_KEY = "COLE_SUA_CHAVE_DO_GEMINI_AQUI"  # Opcional: Se for testar o registro de logs no Google Sheets  # [gcp_service_account]  # ... suas credenciais JSON do GCP aqui ...   `

> **Nota:** Se você não configurar as credenciais do GCP, o chat funcionará normalmente, mas os logs das conversas não serão salvos na planilha (o erro será tratado silenciosamente no terminal).

### 5\. Executar a Aplicação

Inicie o servidor do Streamlit:

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   streamlit run vox_ai.py   `

Se tudo estiver correto, o navegador abrirá automaticamente no endereço:http://localhost:8501

🐛 Solução de Problemas Comuns
------------------------------

*   **Erro de module not found:** Verifique se você ativou o ambiente virtual (.venv) antes de rodar o comando streamlit run.
    
*   **Erro de API Key:** Verifique se o arquivo está exatamente em .streamlit/secrets.toml e se a chave não contém espaços extras.