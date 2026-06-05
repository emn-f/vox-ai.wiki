A gestão da Base de Conhecimento (Knowledge Base) do Vox AI evoluiu de planilhas locais para um banco de dados vetorial robusto no **Supabase**.

## Estrutura Atual (Supabase)

Os dados são armazenados na tabela `knowledge_base` do Supabase, que contém:

*   **Tema:** Título do tópico (ex: "O que é PrEP?").
*   **Descrição:** Texto completo explicativo utilizado como contexto para a IA.
*   **Embedding:** Vetor gerado (1536 dimensões) para busca semântica.
*   **Referências:** Fontes oficiais da informação.
*   **Autor:** Responsável pela inserção/curadoria.

## Inserção de Dados

A inserção de novos dados é feita através de scripts de migração ou diretamente via dashboard do Supabase para a equipe de administração. O sistema calcula automaticamente os embeddings necessários no momento da inserção.