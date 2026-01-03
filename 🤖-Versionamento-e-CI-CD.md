# Versionamento e CI/CD

O projeto utiliza **GitHub Actions** para automatizar o pipeline de entrega, garantindo segurança (via AI Gatekeeper), versionamento semântico e deploy automatizado.

## 🌿 Estratégia de Branches

*   **`master` (Produção):** Contém apenas código estável e validado. Todo push aqui dispara um release oficial.
*   **`dev` (Desenvolvimento):** Área de integração para testes e novas funcionalidades.

## 🛡️ AI Gatekeeper (Segurança)

Antes de qualquer código ser integrado, o workflow **Security & Code Review** (`security_review.yml`) é acionado.

*   **Ferramenta:** `scripts/security_check.py`
*   **Motor:** Gemini 1.5 Flash (via Google Generative AI)
*   **Função:** Analisa o diff do commit em busca de:
    *   Vulnerabilidades de segurança (ex: chaves expostas, XSS, Injection).
    *   Qualidade de código.
*   **Bloqueio:** Se falhas críticas forem encontradas, o pipeline falha e impede o merge.

## 🚀 Workflows de Automação

Os workflows estão definidos em `.github/workflows/`:

### 1. Production Pipeline (`production_pipeline.yml`)
**Gatilho:** Push na branch `master`.

O processo é totalmente automatizado:
1.  **Cálculo de Versão:** Verifica a última tag e incrementa o PATCH (ex: `v1.0.0` -> `v1.0.1`).
2.  **Changelog:** Gera/Atualiza o `CHANGELOG.md` usando **Git Cliff**, baseado no padrão *Conventional Commits*.
3.  **Tag e Release:** Cria a tag git e atualiza o repositório.

### 2. Security Review (`security_review.yml`)
**Gatilho:** Push em `dev`/`master` ou PRs para `master`.

Executa a validação de segurança e qualidade de código com IA.

### 3. Deploy DB (`deploy_db.yml`)
Responsável por aplicar migrações do Supabase (prod) de forma transacional e atômica.

## 📝 Padrão de Commits

O projeto segue estritamente o **Conventional Commits** para garantir que o *changelog* seja gerado corretamente.

*   `feat`: Nova funcionalidade.
*   `fix`: Correção de bug.
*   `chore`: Tarefas de manutenção (ex: atualizar versão, configs).
*   `docs`: Documentação.

Exemplo: `feat(chat): adiciona suporte a streaming de resposta`