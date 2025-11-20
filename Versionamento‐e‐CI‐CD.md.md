# 🤖 Versionamento e CI/CD

O projeto utiliza **GitHub Actions** para automatizar o versionamento semântico, garantindo rastreabilidade entre o código e o ambiente de produção.

## Estratégia de Branches
* **`master` (Produção):** Código estável.
* **`dev` (Desenvolvimento):** Área de testes e novas features.

## Workflows de Tag
Existem dois workflows principais (`.github/workflows/`):

1. **`tag_prod.yml`**:
   - **Gatilho:** Push na `master`.
   - **Ação:** Cria automaticamente uma tag `vX.X.X` (incrementando o patch).
   - **Exemplo:** `v1.0.0` -> `v1.0.1`

2. **`tag_dev.yml`**:
   - **Gatilho:** Push na `dev`.
   - **Ação:** Cria uma tag `dev-vX.X.X`.
   - **Exemplo:** `dev-v0.0.5`

Essa versão é exibida dinamicamente na barra lateral do chat, permitindo saber exatamente qual build está rodando.