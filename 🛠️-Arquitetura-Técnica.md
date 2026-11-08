# 🛠️ Arquitetura Técnica — Vox AI v5.1.0

O **Vox AI** opera utilizando uma arquitetura **RAG (Retrieval-Augmented Generation)** inteligente de alto desempenho, orientada a microcamadas desacopladas, com suporte multimodal nativo (texto, áudio STT/TTS), proteção de privacidade (LGPD) e cascata de resiliência multimodelo.

---

## 1. Fluxo de Execução da Mensagem (Runtime Flow)

```mermaid
flowchart TD
    User([👤 Usuário]) -->|Texto ou Áudio STT| Interface[🖥️ Streamlit / 🌐 FastAPI]
    
    subgraph Entrada e Pré-Processamento
        Interface --> Sanitize[🧹 Validação & Sanitização]
        Sanitize --> CheckSaudacao{É Saudação / Small-talk?}
        CheckSaudacao -- Sim (Bypass RAG) --> PromptDirect[📝 Prompt Direto de Acolhimento]
        CheckSaudacao -- Não --> Embed[⚙️ Gerador de Embeddings 1536d]
    end

    subgraph Smart RAG & Supabase pgvector
        Embed -->|gemini-embedding-001| VectorQuery[🔍 Busca Semântica RPC]
        VectorQuery --> DB[(🗄️ Supabase Postgres pgvector)]
        DB --> FilterDev{Chunk Técnico / Dev?}
        FilterDev -- Não ou Pergunta Dev --> ThresholdCheck{Similaridade >= 0.62?}
        FilterDev -- Sim & Pergunta Usuário --> DiscardChunk[🚫 Descarta Chunk Interno]
        ThresholdCheck -- Sim --> TopicoCount{Tópico >= 3x?}
        ThresholdCheck -- Não --> DirectContext[Sem Contexto Específico]
        TopicoCount -- Sim --> Expand[🚀 Expande Tópico Completo]
        TopicoCount -- Não --> TopK[Recupera Top-K Chunks]
        Expand & TopK & DirectContext --> Context[📝 Montagem do Contexto Factual]
    end

    subgraph LLM Cascade & Resiliência
        Context & PromptDirect --> PrimaryModel[🤖 Modelo Primário: gemini-3.6-flash]
        PrimaryModel -->|429 / 503 / Erro de Rede| FallbackCascade[🔄 Cascata Fallback: 3.5-flash / 3.1-flash-lite / 2.5-flash]
        PrimaryModel & FallbackCascade --> StreamResponse[💬 Resposta em Streaming]
    end

    StreamResponse --> Interface
    StreamResponse -.->|Async Log| LogDB[(📝 Supabase: chat_logs & chat_logs_kb)]
    Interface -->|Clique 🔊 Ouvir| AudioTTS[🎙️ TTS Nativo Gemini + Cache]
```

### 1.1 Etapas Detalhadas:
1. **Entrada do Usuário:** O usuário envia texto ou grava áudio via widget integrado (`st.audio_input`).
   - Se for áudio, o módulo `src/core/audio.py` realiza o Speech-to-Text (STT) utilizando a API multimodal do Google Gemini.
2. **Bypass Inteligente de Saudações (`eh_saudacao`):**
   - Cumprimentos e small-talk (ex: *"olá"*, *"bom dia"*, *"tudo bem?"*) contornam deliberadamente a busca vetorial para preservar fluidez e evitar alucinações factuais.
3. **Busca Semântica & Embeddings:**
   - Para perguntas temáticas, a query é convertida em um vetor denso de **1536 dimensões** via `gemini-embedding-001` (`task_type="RETRIEVAL_QUERY"`).
4. **Recuperação Vetorial (`pgvector` no Supabase):**
   - O vetor é consultado contra a tabela `knowledge_base` por similaridade de cosseno.
   - **Limiar Semântico:** Chunks com similaridade $\ge \mathbf{0.62}$ (`SEMANTICA_THRESHOLD = 0.62`) são selecionados.
   - **Smart RAG:** Se um tópico específico acumular 3 ou mais ocorrências no Top-10, o sistema expande a recuperação trazendo todos os fragmentos desse tópico; caso contrário, utiliza a estratégia mista (Top-K).
   - **Segregação de Chunks de Desenvolvedor:** Chunks internos de engenharia (`Como Contribuir`, `Padrões de Commit`, `Acesso ao Banco de Dados`) são excluídos da resposta ao usuário comum, salvo perguntas técnicas explícitas de contribuição.
5. **Geração com Cascata de Fallback:**
   - O prompt enriquecido é enviado ao modelo primário `gemini-3.6-flash`.
   - Se houver esgotamento de cota (HTTP 429), sobrecarga (HTTP 503) ou oscilação de rede, o sistema alterna automaticamente e sem travar a interface pela cascata: `gemini-3.5-flash` $\to$ `gemini-3.1-flash-lite` $\to$ `gemini-2.5-flash` $\to$ `gemini-2.5-flash-lite` $\to$ `gemini-2.0-flash`.
6. **Síntese de Voz (TTS) & Caching:**
   - Ao solicitar a leitura da resposta (botão **🔊 Ouvir**), a UI aciona feedback visual imediato (`st.spinner`) e gera áudio via Gemini TTS (`gemini-2.5-flash-preview-tts` / `gemini-3.8-flash-tts`), com contingência em `gTTS`. O áudio gerado é cacheado no estado da sessão (`st.session_state`), tornando novas reproduções instantâneas.
7. **Auditoria e Logs Assíncronos:**
   - As interações são gravadas em `chat_logs`, e a tabela pivot `chat_logs_kb` registra exatamente quais chunks da base foram utilizados, permitindo auditoria ponta a ponta.

---

## 2. Desacoplamento Headless (FastAPI)

A partir da v5.0.0, o núcleo do Vox AI foi completamente desacoplado da interface gráfica do Streamlit:
- **Camada de Serviço (`src/api/service.py`):** Encapsula a lógica de negócio (chat, RAG, moderação, STT/TTS).
- **Rotas REST (`src/api/routes.py`):** Endpoints tipados com Pydantic (`/api/v1/chat`, `/api/v1/health`, etc.).
- **Servidor Uvicorn (`src/api/main.py`):** Permite execução independente e conexão direta com bots (WhatsApp, Telegram) ou frontends mobile.

---

## 3. Stack Tecnológica v5.1.0

* **Linguagem & Runtime:** Python 3.13
* **Frontend Web:** Streamlit
* **API REST Headless:** FastAPI + Uvicorn + Pydantic
* **Gerenciador de Pacotes:** `uv` (Astral)
* **Modelos de Linguagem (LLM):** Google Gemini (`gemini-3.6-flash`, cascata `gemini-3.5-flash`, `gemini-3.1-flash-lite`, `gemini-2.5-flash`)
* **Modelo Semântico (Embeddings):** Google Gemini `gemini-embedding-001` (1536 dimensões)
* **Síntese & Reconhecimento de Voz:** Gemini Multimodal STT + Gemini TTS (`gemini-2.5-flash-preview-tts`) com fallback `gTTS`
* **Banco de Dados & Vector Store:** Supabase (PostgreSQL 15+ com extensão `pgvector`, RLS estrito e HNSW index)
* **Segurança & SAST:** Semgrep SAST 1.183.0, AI Gatekeeper pre-push hook, blindagem RLS por `service_role`
* **CI/CD & DevOps:** GitHub Actions (Node 22 LTS, `setup-uv@v5`, `setup-python@v5`), Git Cliff, Hugging Face Spaces