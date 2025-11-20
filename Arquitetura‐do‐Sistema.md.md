# 🛠️ Arquitetura Técnica

O VoxAI opera utilizando uma arquitetura **RAG (Retrieval-Augmented Generation)** simplificada. O fluxo de uma interação funciona da seguinte maneira:

## 1. Fluxo de Mensagem
1. **Input do Usuário:** O usuário envia uma pergunta via interface Streamlit (`vox_ai.py` e `src/app/chat.py`).
2. **Busca Semântica:** O sistema intercepta a mensagem e utiliza o `sentence-transformers` para comparar a pergunta com nossa base de conhecimento local (`src/core/semantica.py`).
   - **Modelo:** `paraphrase-multilingual-MiniLM-L12-v2`
   - **Threshold:** 0.4 (similaridade mínima para considerar um "match").
3. **Construção do Prompt:**
   - Se houver match semântico, a descrição do tema encontrado no JSON é injetada no prompt do sistema como contexto.
   - Se não houver, o modelo segue apenas com suas instruções base.
4. **Geração de Resposta:** O prompt enriquecido é enviado para a API do Google Gemini (`gemini-2.0-flash`), configurada em `src/core/genai.py`.
5. **Log:** A interação é anonimizada e salva em uma planilha Google Sheets para análise de qualidade (`src/core/sheets_integration.py`).

## 2. Stack Tecnológica
* **Frontend:** Streamlit
* **LLM:** Google Gemini 2.0 Flash
* **Embeddings:** SentenceTransformers (Hugging Face)
* **Banco de Dados (Leitura):** Arquivo JSON Local (`data/knowledge_base.json`)
* **Banco de Dados (Escrita/Logs):** Google Sheets via `gspread`