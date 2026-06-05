O Vox AI opera utilizando uma arquitetura **RAG (Retrieval-Augmented Generation)** baseada em busca vetorial e modelos generativos do Google.

## 1. Fluxo de Mensagem
1.  **Input do Usuário:** O usuário envia uma pergunta via interface Streamlit ou áudio.
2.  **Busca Semântica (Embedding):** O sistema converte a pergunta em um vetor usando o modelo **Gemini Embedding** (`gemini-embedding-001`) com dimensionalidade de saída definida em **1536** dimensões.
3.  **Retrieval (Supabase):** O vetor é enviado para o **Supabase**, que realiza uma busca por similaridade (cosine similarity) na tabela `knowledge_base`.
    *   Se a similaridade for maior que o threshold configurado (0.5), o conteúdo é retornado.
4.  **Construção do Prompt:**
    *   O conteúdo recuperado é injetado no prompt do sistema como contexto.
5.  **Geração de Resposta:** O prompt enriquecido é enviado para o **Google Gemini 3 Flash** (`gemini-3-flash-preview`), que gera a resposta final.
6.  **Log:** A interação é salva na tabela `chat_logs` no Supabase para auditoria.

## 2. Stack Tecnológica
*   **Frontend:** Streamlit Python
*   **LLM (Geração):** Google Gemini 3 Flash (`gemini-3-flash-preview`)
*   **Embeddings (Query & Docs):** Google Gemini (`gemini-embedding-001`) - **1536** dimensões
*   **Banco de Dados:** Supabase (PostgreSQL + pgvector)
    *   `knowledge_base`: Itens da base de conhecimento e seus vetores.
    *   `chat_logs`: Histórico de conversas.
    *   `error_logs`: Monitoramento de falhas.
    *   `user_reports`: Feedback e denúncias dos usuários.