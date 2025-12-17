O Vox AI opera utilizando uma arquitetura **RAG (Retrieval-Augmented Generation)** baseada em busca vetorial.

## 1. Fluxo de Mensagem
1. **Input do Usuário:** O usuário envia uma pergunta via interface Streamlit ou áudio.
2. **Busca Semântica:** O sistema converte a pergunta em um vetor (embedding) usando `sentence-transformers` (modelo `paraphrase-multilingual-MiniLM-L12-v2`).
3. **Retrieval (Supabase):** O vetor é enviado para o **Supabase**, que realiza uma busca por similaridade (cosine similarity) na tabela `knowledge_base`.
   - Se a similaridade for maior que o threshold (0.4), o conteúdo é retornado.
4. **Construção do Prompt:**
   - O conteúdo recuperado é injetado no prompt do sistema como contexto.
5. **Geração de Resposta:** O prompt enriquecido é enviado para o **Google Gemini 1.5 Flash** (`gemini-flash-latest`), que gera a resposta final.
6. **Log:** A interação é salva na tabela `chat_logs` no Supabase para auditoria e métricas.

## 2. Stack Tecnológica
* **Frontend:** Streamlit
* **LLM:** Google Gemini 1.5 Flash
* **Embeddings (Query):** SentenceTransformers (Local)
* **Embeddings (Doc):** Gemini Embedding (`models/text-embedding-004`)
* **Banco de Dados:** Supabase (PostgreSQL + pgvector)
  - `knowledge_base`: Itens da base de conhecimento e seus vetores.
  - `chat_logs`: Histórico de conversas.
  - `error_logs`: Monitoramento de falhas.