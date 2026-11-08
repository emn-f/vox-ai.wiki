# 🎲 Modelagem de Dados — Vox AI v5.1.0

O banco de dados do Vox AI é hospedado no **Supabase** (PostgreSQL) com a extensão **`pgvector`** habilitada para busca vetorial de embeddings. A modelagem de dados foi projetada sob o princípio de *Privacy by Design* (LGPD), assegurando o anonimato dos usuários e oferecendo rastreabilidade completa de auditoria para cada resposta gerada pela inteligência artificial.

---

## 🗺️ Diagrama de Entidade-Relacionamento (ERD)

```mermaid
erDiagram
    sessions ||--o{ chat_logs : "possui"
    sessions ||--o{ user_reports : "registra"
    sessions ||--o{ error_logs : "gera"
    chat_logs ||--o{ chat_logs_kb : "consulta"
    knowledge_base ||--o{ chat_logs_kb : "é referenciada"
    report_categories ||--o{ user_reports : "categoriza"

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
        text kb_id PK
        text topico
        text eixo_tematico
        text descricao
        text referencias
        _text tags
        text autor
        int kb_count
        vector embedding
        timestamptz created_at
        timestamptz modificado_em
    }

    chat_logs_kb {
        bigint chat_id FK
        int chat_log_kb_id PK
        text kb_id FK
        float similarity
        timestamptz created_at
    }

    conteudo_pendente {
        bigint id PK
        text pergunta_usuario
        text resposta_vox
        text topico
        text eixo_tematico
        _text tags
        text fonte_original
        date data_referencia
        text status
        timestamptz criado_em
    }

    user_reports {
        bigint id PK
        text session_id FK
        bigint category_id FK
        text comment
        text git_version
        text chat_history
        timestamptz created_at
    }

    report_categories {
        integer id PK
        text label
        text description
        timestamptz created_at
    }

    error_logs {
        int id PK
        text error_id
        text error_message
        text session_id FK
        text git_version
        timestamptz created_at
    }
```

---

## 📋 Detalhamento das Tabelas

### 1. `sessions`
Armazena a chave da sessão ativa do usuário. Cada sessão iniciada na aplicação recebe um identificador anônimo gerado aleatoriamente no frontend.
* **`session_id` (text, PK):** UUID aleatório representativo da sessão corrente.
* **`created_at` (timestamp):** Data e hora de abertura da sessão.

### 2. `chat_logs`
Guarda as interações textuais entre os usuários e o assistente virtual.
* **`chat_id` (bigint, PK):** Identificador sequencial da mensagem.
* **`session_id` (text, FK):** Referência ao identificador anônimo da sessão.
* **`prompt` (text):** Mensagem enviada pelo usuário.
* **`response` (text):** Resposta gerada pelo modelo Gemini.
* **`git_version` (text):** Hash/tag da versão do software em execução em produção (vital para reprodutibilidade e auditoria).
* **`created_at` (timestamp):** Timestamp exato do diálogo.

### 3. `knowledge_base`
O repositório oficial de conhecimento fático e curado do Vox AI.
* **`kb_id` (text, PK):** Identificador exclusivo do item de conhecimento (ex: `vox-kb-0001`).
* **`topico` (text):** Assunto ou tema central abordado pelo fragmento.
* **`eixo_tematico` (text):** Categoria macro (ex: *Direitos*, *Saúde*, *Acolhimento*).
* **`descricao` (text):** Conteúdo factual detalhado injetado no prompt do modelo durante a busca RAG.
* **`referencias` (text):** Dispositivos legais, leis, portarias ou links oficiais comprobatórios.
* **`tags` (text[]):** Vetor de palavras-chave associadas para busca e diagnóstico.
* **`autor` (text):** Curador ou engenheiro responsável pela inclusão.
* **`kb_count` (int):** Métrica acumulada de utilidade e recuperação do chunk.
* **`embedding` (vector(1536)):** Vetor denso gerado pelo modelo `gemini-embedding-001`.
* **`created_at` / `modificado_em` (timestamptz):** Timestamps de auditoria temporal.

### 4. `chat_logs_kb`
Tabela relacional (M:N) que registra a proveniência e rastreabilidade fática de cada resposta emitida.
* **`chat_log_kb_id` (int, PK):** Identificador da associação.
* **`chat_id` (bigint, FK):** Referência ao registro em `chat_logs`.
* **`kb_id` (text, FK):** Referência ao chunk de conhecimento em `knowledge_base`.
* **`similarity` (float):** Coeficiente de similaridade de cosseno medido durante a recuperação.
* **`created_at` (timestamptz):** Data e hora do mapeamento.

### 5. `conteudo_pendente` (Staging Table para Ingestão com IA)
Tabela introduzida na v5.0.0 para suportar o pipeline automatizado com revisão humana (*Human-in-the-Loop*):
* **`id` (bigint, PK):** Identificador do item candidato.
* **`pergunta_usuario` (text):** Dúvida ou contexto simulado estruturado pela IA.
* **`resposta_vox` (text):** Proposta de texto de resposta acolhedora e fundamentada.
* **`topico` / `eixo_tematico` (text):** Classificação temática proposta.
* **`tags` (text[]):** Marcadores semânticos.
* **`fonte_original` (text):** Origem do documento base (portaria, resolução, edital).
* **`data_referencia` (date):** Data da publicação da norma oficial.
* **`status` (text):** Estado no pipeline de revisão (`PENDING_REVIEW`, `APPROVED`, `REJECTED`).
* **`criado_em` (timestamptz):** Data de ingestão no staging.

### 6. `user_reports`
Permite aos usuários registrar feedbacks ou reportar respostas inadequadas ou alucinações.
* **`id` (bigint, PK):** Identificador do reporte.
* **`session_id` (text, FK):** Sessão em que o feedback foi emitido.
* **`category_id` (bigint, FK):** Chave estrangeira para a categoria selecionada em `report_categories`.
* **`comment` (text):** Observações livres enviadas pelo usuário.
* **`git_version` (text):** Versão do código rodando no momento da ocorrência.
* **`chat_history` (text):** Contexto restrito dos últimos 3 turnos (6 mensagens) para diagnóstico sem violar a privacidade.
* **`created_at` (timestamptz):** Momento do envio.

### 7. `report_categories`
Categorias pré-cadastradas para classificar os tipos de reporte (ex: *Alucinação*, *Informação Desatualizada*, *Ofensivo*).

### 8. `error_logs`
Monitoramento de exceções e falhas operacionais do servidor.
* **`id` (int, PK):** Identificador sequencial.
* **`error_id` (text):** Código ou identificador de rastreamento do erro.
* **`error_message` (text):** Descrição da falha capturada.
* **`session_id` (text, FK):** Sessão onde o incidente se deu.
* **`git_version` (text):** Versão da aplicação.
* **`created_at` (timestamptz):** Timestamp do registro.

---

## 🔒 Segurança de Acesso e Governança (RLS)

O Vox AI implementa **Row Level Security (RLS)** restrito em todo o banco de dados Supabase:
* Nenhuma tabela possui políticas públicas de leitura ou escrita associadas à chave anônima (`anon_key`).
* Todas as operações de leitura vetorial e gravação de logs são executadas pelo backend no servidor utilizando a chave privada `service_role`.
* A retenção de dados sensíveis obedece a rotinas automatizadas no PostgreSQL (`pg_cron`) com descarte de sessões inativas após 12 meses.
