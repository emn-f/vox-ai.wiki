# 🎲 Base de Conhecimento (Knowledge Base) — Vox AI v5.1.0

A **Base de Conhecimento** do Vox AI é o pilar fundamental que assegura respostas confiáveis, fundamentadas em leis oficiais, protocolos de saúde e serviços comunitários verificados, eliminando alucinações da IA generativa.

---

## 🏛️ Arquitetura Vetorial

Os fragmentos de conhecimento são armazenados na tabela `knowledge_base` do **Supabase** (PostgreSQL) com suporte a vetores densos através da extensão **`pgvector`**:

* **Modelo de Embedding:** Google Gemini `gemini-embedding-001`
* **Dimensionalidade:** **1536 dimensões** (`vector(1536)`)
* **Tarefa do Modelo:** `task_type="RETRIEVAL_DOCUMENT"` na indexação e `RETRIEVAL_QUERY` na busca
* **Indexação Vetorial:** Índice **HNSW** (*Hierarchical Navigable Small World*) para busca aproximada de vizinhos mais próximos em escala com distância por cosseno
* **Limiar Semântico:** Chunks com similaridade $\ge \mathbf{0.62}$ são elegíveis para enriquecimento do prompt da IA

---

## 📚 Tópicos e Conteúdos Curados

A base reúne centenas de fragmentos distribuídos em eixos temáticos essenciais:

### 1. Nome Social & Cidadania Escolar (MEC)
* **Portarias MEC nº 1.612/2011 e nº 33/2018:** Asseguram o direito ao uso do Nome Social em instituições de ensino fundamental, médio, técnico e superior.
* **Decreto Federal nº 8.727/2016:** Garante o uso do nome social e o reconhecimento da identidade de gênero de pessoas travestis e transexuais em todos os órgãos da administração pública federal.
* **Documentação Escolar:** Aplicação obrigatória em diários de classe, chamadas, carteirinhas de identificação, sistemas acadêmicos e diplomas.

### 2. Rede de Apoio Local: Salvador e Camaçari (Bahia)
* **Casa de Acolhimento Marielle Franco:** Espaço seguro temporário para pessoas LGBTQIA+ em situação de vulnerabilidade extrema na Bahia. Contato para triagem via WhatsApp institucional, com sigilo rigoroso do endereço físico para resguardo e segurança dos residentes.
* **DECRADI Salvador:** Delegacia Especializada de Repressão aos Crimes por Discriminação e Intolerância Racial e Religiosa, responsável por apurar crimes de LGBTfobia na capital baiana.
* **CREAS Camaçari:** Centro de Referência Especializado de Assistência Social, atuando no suporte socioassistencial a famílias e indivíduos com direitos violados na Região Metropolitana.

### 3. Diretrizes Trabalhistas: Uso de Sanitários Corporativos
* **Jurisprudência do TST e STF:** Assegura que pessoas trans e não binárias têm o direito pleno de utilizar o sanitário correspondente à sua identidade de gênero autodeclarada no local de trabalho.
* **Vedação a Práticas Discriminatórias:** A exigência de uso do sanitário de PCD ou o isolamento forçado constitui discriminação e assédio moral no ambiente corporativo.

### 4. Marco Histórico da Luta LGBTQIA+
* **17 de Maio de 1990:** Sessão histórica da Assembleia Mundial da Saúde da OMS que aprovou a retirada definitiva da homossexualidade da Classificação Internacional de Doenças (CID).
* **IDAHOBIT:** O evento originou o Dia Internacional de Luta contra a Homofobia, Transfobia e Bifobia, celebrado anualmente em 17 de maio.

---

## 🔄 Pipeline de Ingestão com IA (Human-in-the-Loop)

Para viabilizar o enriquecimento contínuo e escalável da base sem abrir mão da precisão, o projeto dispõe do script `scripts/pipeline_ingestao_ia.py`:

```mermaid
flowchart LR
    Doc[📄 Documentos / Leis Brutas] --> Parser[⚙️ Extração de Texto]
    Parser --> LLM[🤖 Estruturação Semântica Gemini]
    LLM --> Staging[(🗄️ Tabela conteudo_pendente)]
    Staging --> Reviewer{👤 Curadoria Humana}
    Reviewer -- Aprovado --> Ingest[🚀 Embeddings 1536d + knowledge_base]
    Reviewer -- Rejeitado --> Archive[❌ Descarte]
```

1. **Extração de Texto:** Ingestão de arquivos em formato PDF, Markdown ou texto puro.
2. **Estruturação por IA:** O modelo Gemini decompõe o conteúdo bruto em blocos objetivos contendo título, tema, texto explicativo, tags e referências oficiais.
3. **Staging (`conteudo_pendente`):** Os blocos são inseridos com status `PENDING_REVIEW`.
4. **Revisão Humana:** Curadores humanos auditam os dados e aprovam (`APPROVED`) ou rejeitam (`REJECTED`) o conteúdo via interface de revisão.
5. **Geração Vetorial e Publicação:** Itens aprovados têm seus embeddings de 1536 dimensões calculados e são promovidos para a tabela definitiva `knowledge_base`.

---

## 🔍 Auditoria Vetorial & Diagnóstico de Conhecimento

O script `scripts/audit_kb.py` fornece uma suíte de auditoria completa:
* **Fase 1 (Limpeza e Consistência):** Identifica registros vazios, textos demasiadamente curtos (< 50 caracteres) ou referências ausentes.
* **Fase 2 (Manipulação Vetorial):** Valida a integridade dos embeddings, calculando similaridade de cosseno diretamente entre pares de chunks.
* **Fase 3 (Diagnóstico Temático):** Gera métricas de distribuição por eixos temáticos, densidade de tags e curva cronológica de inserção.
* **Modo Flashcard:** Permite inspeção interativa de chunks e respostas para testes rápidos de curadoria.

---

## 🛡️ Segregação de Chunks de Desenvolvedor

A base de dados abriga também chunks explicativos sobre como o projeto Vox AI funciona tecnicamente (`Como Contribuir`, `Padrões de Commit`, `Acesso ao Banco de Dados`). 

Para evitar que orientações internas de engenharia vazem nas respostas direcionadas ao público geral que busca apoio emocional ou orientação de direitos:
* O mecanismo de recuperação semântica filtra ativamente esses tópicos através do conjunto `TOPICOS_EXCLUSIVOS_DEV`.
* Apenas perguntas com intenção explícita de engenharia/código (`eh_pergunta_desenvolvedor`) têm acesso a esses chunks.