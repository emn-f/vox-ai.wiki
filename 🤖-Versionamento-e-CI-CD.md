# 🤖 Versionamento e CI/CD — Vox AI v5.1.0

O projeto adota uma infraestrutura madura de integração e entrega contínua (**CI/CD**) baseada no **GitHub Actions** (modernizado com Node 22 LTS), combinando governança estrita de segurança, análise estática de código (SAST), auditoria por IA (AI Gatekeeper) e versionamento semântico totalmente automatizado.

---

## 🌿 Estratégia de Branches

Adotamos uma ramificação simplificada orientada a entregas contínuas e seguras:

* **`main` (Produção):** Contém exclusivamente código estável, testado e validado. Todo merge nesta branch aciona o pipeline de release, aplicação de migrações no banco e deploy contínuo em produção.
* **`develop` (Desenvolvimento):** Branch principal de integração. Todas as features e correções partem de branches temáticas (`feat/*`, `fix/*`, `refactor/*`) e são integradas à `develop` via Pull Requests com validações obrigatórias de CI.

---

## 🛡️ Barreiras de Segurança (Security Gates)

Antes que qualquer código alcance a produção ou mesmo o repositório remoto, múltiplos níveis de checagem atuam em cascata:

### 1. Pre-Commit & Pre-Push Hooks Locais
* **Detecção de Segredos:** Script local impede o commit ou push de arquivos contendo chaves, tokens ou credenciais sensíveis (ex: `.env`, `.secrets.toml`).
* **AI Code Review Local:** Durante o push, o script `gatekeep/security_check.py` analisa o diff utilizando a API do Google Gemini para identificar proativamente vulnerabilidades (injeção, XSS, vazamentos) e avaliar a qualidade.

### 2. Semgrep SAST (`security_semgrep.yml`)
* Workflow de análise estática de segurança automatizada (*Static Application Security Testing*) que executa a imagem `semgrep/semgrep:1.183.0` em todos os PRs e pushes. Bloqueia merges em caso de padrões de risco de segurança conhecidos no ecossistema Python/Web.

### 3. AI Gatekeeper Remoto (`security_review.yml`)
* Executa o avaliador inteligente em ambiente de CI contra o diff de cada PR submetido, publicando relatório de conformidade diretamente no resumo da execução (`$GITHUB_STEP_SUMMARY`).

---

## 🚀 Catálogo de Workflows de CI/CD

Os workflows residem no diretório `.github/workflows/`:

| Workflow | Gatilho | Responsabilidade |
| :--- | :--- | :--- |
| **`production_pipeline.yml`** | Push em `main` | Executa a suíte de testes unitários com `uv run pytest`, calcula a versão SemVer dinamicamente via `scripts/calc_next_version.py`, gera o `CHANGELOG.md` com **Git Cliff**, cria a tag oficial e publica a release no GitHub. |
| **`security_review.yml`** | Pushes e PRs (`develop` / `main`) | Executa a inspeção de vulnerabilidades e qualidade via IA no diff das alterações. |
| **`security_semgrep.yml`** | Pushes e PRs | Varredura profunda de segurança estática com Semgrep SAST. |
| **`deploy_db.yml`** | Push em `main` | Aplica migrações SQL transacionais e idempotentes no Supabase de produção utilizando o Supabase CLI fixado (`v2.84.2`). |
| **`deploy_hugging_face.yml`** | Push em `main` | Espelha a versão de produção diretamente no espaço da Hugging Face Spaces (Streamlit SDK). |
| **`deploy_pages.yml`** | Push em `main` | Constrói e publica o Portal de Transparência e documentação no GitHub Pages. |
| **`supabase_keepalive.yml`** | Cron agendado | Executa requisições de heartbeat no Supabase para garantir que a instância permaneça ativa e aquecida. |
| **`supabase_backup.yml`** | Cron agendado | Realiza backups periódicos do banco relacional e da base vetorial do Supabase. |
| **`manual_release.yml`** | `workflow_dispatch` | Permite o disparo manual de um ciclo completo de release e cálculo de tag quando necessário. |

---

## 🏷️ Versionamento Semântico Dinâmico (SemVer)

O cálculo de versões é determinado dinamicamente pelo histórico de commits desde a última tag, respeitando a especificação [SemVer 2.0.0](https://semver.org/):

* **MAJOR (`vX.0.0`):** Disparado quando há breaking change identificada por `!:` no prefixo do tipo ou rodapé com `BREAKING CHANGE:`.
* **MINOR (`v0.X.0`):** Disparado quando há novas funcionalidades (`feat:`).
* **PATCH (`v0.0.X`):** Disparado quando o conjunto de alterações envolve apenas correções de bugs (`fix:`), melhorias internas (`chore:`, `refactor:`, `perf:`) ou documentação (`docs:`).

O `CHANGELOG.md` é gerado automaticamente pelo **Git Cliff** com base no arquivo de configuração `cliff.toml`, organizando seções padronizadas com correções no topo para máxima visibilidade dos impactos aos usuários.

---

## 📝 Padrão de Commits (Conventional Commits)

Todas as contribuições devem aderir estritamente à convenção:

* `feat(escopo)`: Nova funcionalidade.
* `fix(escopo)`: Correção de bug.
* `docs(escopo)`: Alterações exclusivamente em documentação.
* `refactor(escopo)`: Refatoração de código sem alteração de comportamento externo.
* `chore(escopo)`: Tarefas rotineiras, dependências ou infraestrutura.
* `test(escopo)`: Adição ou refatoração de testes automatizados.

> ⚠️ **Regra Fundamental de Engenharia:** Nunca utilize a flag `--no-verify` ao realizar commits ou pushes no repositório. As verificações do pre-commit e pre-push são vitais para a integridade da segurança e compliance do projeto.