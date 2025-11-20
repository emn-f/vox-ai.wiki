# 🔄 Sincronização da Base de Conhecimento (KB)

Para facilitar a curadoria de conteúdo sem exigir conhecimentos de programação da equipe de humanidades, o VoxAI utiliza um sistema híbrido de gestão de dados.

## Como funciona
1. **Curadoria:** A equipe insere novos temas e respostas em uma planilha do Google Sheets (aba `origin`).
2. **Status:** Os itens novos são marcados com status `Pendente`.
3. **Automação:**
   - Diariamente (ou via disparo manual), um **GitHub Action** (`.github/workflows/sync_sheets.yml`) roda o script `scripts/sinc_kb.py`.
   - O script baixa os itens pendentes, formata para JSON e atualiza o arquivo `data/knowledge_base.json` no repositório.
   - O script atualiza a planilha, mudando o status para `Sincronizado` e adicionando a data.
4. **Deploy:** O GitHub detecta a mudança no JSON, faz o commit automático e a nova base de conhecimento entra em vigor.

## Estrutura do JSON
O arquivo `knowledge_base.json` segue o formato:
```json
{
  "kb_version": "0.0.2",
  "data": [
    {
      "id": "vox-kb-001",
      "tema": "Título do Tema",
      "descricao": "Conteúdo explicativo...",
      "referencias": ["Fonte 1", "Fonte 2"]
    }
  ]
}