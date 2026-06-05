# 🎲 Modelagem de Dados

O banco de dados do Vox AI é hospedado no **Supabase** (PostgreSQL) com a extensão **`pgvector`** habilitada para busca vetorial de embeddings. A estrutura de tabelas foi planejada para garantir o anonimato dos usuários (LGPD) ao mesmo tempo que permite auditar a qualidade das respostas e coletar feedbacks.

---

## 🗺️ Diagrama de Relacionamento (ERD)

```mermaid
erDiagram
    sessions {
        text session_id PK
        timestamp created_at
    }
    chat_logs {
        bigint chat_id PK
        text session_id FK
        text prompt
        text response
        text git_version
        timestamp created_at
    }
    knowledge_base {
        bigint kb_id PK
        text topico
        text descricao
        vector embedding
        text referencias
        text autor
    }
    chat_logs_kb {
        bigint id PK
        bigint chat_id FK
        bigint kb_id FK
        float similarity
    }
    user_reports {
        bigint id PK
        text session_id FK
        text git_version
        text chat_history
        bigint category_id FK
        text comment
        timestamp created_at
    }
    report_categories {
        integer id PK
        text label
        text description
    }
    error_logs {
        bigint id PK
        text session_id FK
        text error_message
        text stack_trace
        text git_version
        timestamp created_at
    }

    sessions ||--o{ chat_logs : "possui"
    sessions ||--o{ user_reports : "registra"
    sessions ||--o{ error_logs : "gera"
    chat_logs ||--o{ chat_logs_kb : "consulta"
    knowledge_base ||--o{ chat_logs_kb : "é referenciada"
    report_categories ||--o{ user_reports : "categoriza"
```

---

## 📋 Detalhamento das Tabelas

### 1. `sessions`
Armazena a chave da sessão ativa. Cada vez que o usuário carrega a página do Streamlit, um novo UUID é gerado.
* **`session_id` (text, PK):** UUID aleatório gerado no frontend.
* **`created_at` (timestamp):** Data e hora de início da sessão.

### 2. `chat_logs`
Guarda as interações de conversa textuais.
* **`chat_id` (bigint, PK):** Identificador incremental gerado automaticamente.
* **`session_id` (text, FK):** Referência ao UUID da sessão ativa.
* **`prompt` (text):** A mensagem ou pergunta feita pelo usuário.
* **`response` (text):** A resposta gerada pelo modelo Gemini.
* **`git_version` (text):** Hash/tag da versão do código rodando em produção (para auditoria de comportamento do modelo).
* **`created_at` (timestamp):** Timestamp da interação.

### 3. `knowledge_base`
A base de conhecimento oficial do Vox AI (documentos curados e validados).
* **`kb_id` (bigint, PK):** Identificador do item de conhecimento.
* **`topico` (text):** Assunto ou pergunta respondida pelo documento.
* **`descricao` (text):** O texto de contexto completo injetado no prompt.
* **`embedding` (vector(1536)):** Representação vetorial do texto (gerado pelo modelo `gemini-embedding-001`).
* **`referencias` (text):** Fontes bibliográficas ou links oficiais.
* **`autor` (text):** Nome do curador responsável pela informação.

### 4. `chat_logs_kb`
Tabela relacional (M:N) que registra quais fragmentos da base de conhecimento foram recuperados para cada diálogo.
* **`chat_id` (bigint, FK):** Referência ao log do chat.
* **`kb_id` (bigint, FK):** Referência ao item da base de conhecimento consultado.

### 5. `user_reports`
Armazena o feedback negativo, denúncias ou reporte de erros gerados pelo usuário no frontend.
* **`id` (bigint, PK):** Identificador do reporte.
* **`session_id` (text, FK):** ID da sessão onde o problema ocorreu.
* **`git_version` (text):** Versão do código rodando no momento do erro.
* **`chat_history` (text):** Histórico textual recente da conversa para análise de contexto de falhas.
* **`category_id` (bigint, FK):** Referência para a categoria da denúncia.
* **`comment` (text):** Comentários ou feedback adicional escrito pelo usuário.

### 6. `report_categories`
Lista pré-definida de categorias para classificar os reportes.
* **`id` (integer, PK):** ID da categoria.
* **`label` (text):** Nome curto da categoria (ex: "Alucinação", "Conteúdo Ofensivo").
* **`description` (text):** Breve explicação da categoria.

### 7. `error_logs`
Grava erros internos e exceções críticas que ocorrem no servidor Streamlit para monitoramento e depuração técnica.
* **`id` (bigint, PK):** ID do log de erro.
* **`session_id` (text, FK):** Sessão em que a exceção ocorreu.
* **`error_message` (text):** Resumo da mensagem de erro.
* **`stack_trace` (text):** Rastro completo da exceção (traceback).
* **`git_version` (text):** Versão do sistema no momento da ocorrência.
