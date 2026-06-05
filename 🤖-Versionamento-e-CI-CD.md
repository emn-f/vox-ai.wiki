# Versionamento e CI/CD

O projeto utiliza **GitHub Actions** para automatizar o pipeline de entrega, garantindo segurança (via AI Gatekeeper), versionamento semântico e deploy automatizado.

## 🌿 Estratégia de Branches

*   **`main` (Produção):** Contém apenas código estável e validado. Todo push aqui dispara um release oficial.
*   **`dev` (Desenvolvimento):** Área de integração para testes e novas funcionalidades.

## 🛡️ AI Gatekeeper (Segurança)

Antes de qualquer código ser integrado, o workflow **Security & Code Review** (`security_review.yml`) é acionado.

*   **Ferramenta:** `gatekeep/security_check.py`
*   **Motor:** Google Gemini Flash
*   **Função:** Analisa o diff do commit em busca de:
    *   Vulnerabilidades de segurança (ex: chaves expostas, XSS, Injection).
    *   Qualidade de código.
*   **Bloqueio:** Se falhas críticas forem encontradas, o pipeline falha e impede o merge.

## 🚀 Workflows de Automação

Os workflows estão definidos em `.github/workflows/`:

### 1. Production Pipeline (`production_pipeline.yml`)
**Gatilho:** Push na branch `main`.

O processo é totalmente automatizado:
1.  **Cálculo de Versão:** Verifica a última tag e incrementa o PATCH.
2.  **Changelog:** Gera/Atualiza o `CHANGELOG.md` usando **Git Cliff**, baseado no padrão *Conventional Commits*.
3.  **Tag e Release:** Cria a tag git e atualiza o repositório.

### 2. Security Review (`security_review.yml`)
**Gatilho:** Push em `dev`/`main` ou PRs para `main`.

Executa a validação de segurança e qualidade de código com IA.

### 3. Deploy DB (`deploy_db.yml`)
Responsável por aplicar migrações do Supabase (prod) de forma transacional e atômica a partir do diretório `supabase/migrations/` a cada atualização na branch `main`.

### 4. Deploy Hugging Face Spaces (`deploy_hugging_face.yml`)
**Gatilho:** Push ou Merge na branch `main`.
Realiza o deploy contínuo espelhando a aplicação Streamlit diretamente no Hugging Face Spaces.

### 5. Deploy Portal de Transparência (`deploy_pages.yml`)
Automatiza o build e publicação do portal público de transparência (Dashboard e Changelogs) no GitHub Pages.

## 📝 Padrão de Commits

O projeto segue estritamente o **Conventional Commits** para garantir que o *changelog* seja gerado corretamente.

*   `feat`: Nova funcionalidade.
*   `fix`: Correção de bug.
*   `chore`: Tarefas de manutenção (ex: atualizar versão, configs).
*   `docs`: Documentação.

Exemplo: `feat(chat): adiciona suporte a streaming de resposta`