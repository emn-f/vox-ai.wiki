# 📢 Feedback e Denúncias

O Vox AI foi desenvolvido com um forte compromisso ético e comunitário. Para garantir a segurança dos usuários e a melhoria contínua da qualidade do assistente, a plataforma possui um canal de denúncia direto e um portal público de transparência.

---

## 🛑 O Fluxo de Denúncia (User Report)

Na interface do assistente virtual (Streamlit), o usuário tem acesso a um botão de reporte rápido caso identifique algum desvio de comportamento por parte da IA.

```mermaid
flowchart TD
    A[Usuário lê resposta ruim/ofensiva/incorreta] --> B[Clica no botão de feedback/popover na UI]
    B --> C[Seleciona uma categoria de erro]
    C --> D[Escreve um comentário opcional]
    D --> E[Envia o Reporte]
    E --> F[Dados gravados em 'user_reports' e 'chat_logs']
    F --> G[Dashboard de Transparência lê métricas de forma agregada]
```

### 🏷️ Categorias de Reporte Comuns
As denúncias são categorizadas em:
1. **Alucinação:** Quando a IA gera fatos inventados ou fictícios não condizentes com a base.
2. **Linguagem Inadequada:** Respostas insensíveis, ofensivas ou fora das diretrizes de acolhimento do Vox.
3. **Erro Técnico:** Falhas no layout, quebra de links ou problemas de performance.
4. **Informação Desatualizada:** Dados na resposta que necessitam de revisão de curadoria.

---

## 🕵️ Anonimato e Conformidade com a LGPD

O Vox AI coleta apenas as interações agregadas estritamente voltadas para a evolução do modelo. Para respeitar a privacidade da comunidade LGBTQIA+ (um dado sensível segundo a LGPD), o sistema adota as seguintes regras de segurança:

1. **Zero Dados Pessoais:** O banco não registra endereços de e-mail, nomes, endereços IP, geolocalização ou cookies de rastreamento.
2. **Sessões Voláteis (`session_id`):** O rastreamento de conversas é feito por um identificador gerado na inicialização da página. Uma vez fechada ou recarregada a aba, o vínculo se perde.
3. **Limpeza LGPD Automatizada:** O Supabase roda tarefas periódicas (via extensão `pg_cron` programada em [setup_lgpd_cron.sql](file:///home/holmes/dev/projeto-vox/vox-ai/supabase/migrations/20260603214500_setup_lgpd_cron.sql)) para limpar registros de sessões inativas há mais de 30 dias.

---

## 📊 Portal de Transparência (Dashboard)

As métricas agregadas de interações, volumetria de mensagens, taxas de feedback e logs públicos são processadas e exibidas no **Portal de Transparência público**.

* **Endereço do Portal:** [https://emn-f.github.io/vox-ai/](https://emn-f.github.io/vox-ai/)
* **Como funciona:** O Dashboard utiliza a biblioteca web nativa (via [dashboard.js](file:///home/holmes/dev/projeto-vox/vox-ai/pages/dashboard.js)) para ler dados estatísticos do banco de dados do Supabase de forma totalmente agregada, gerando visualizações públicas de saúde do sistema e engajamento.
