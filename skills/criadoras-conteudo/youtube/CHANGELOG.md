# Changelog — YouTube Videos Skill

## v1.1 (Fevereiro 2026) — Expansão de Modos

### Adicionado
- **MODO IDEATION** — Geração de 20-30 ideias com agrupamento Hero/Hub/Help, priorização Top 10
- **MODO STRATEGY** — Estratégia de canal 90 dias (diagnóstico de estágio, mix de conteúdo, frequência, collabs, cross-platform, monetização)
- **MODO SERIES** — Design de série/playlist (arco narrativo, episódios, cross-linking, ordem de publicação)
- **MODO CREATE:REFINE** — Sub-modo para melhorar roteiro existente (identificar killers de retenção, reescrever hook/transições/fechamento)
- Diagnóstico expandido no AUDIT: padrões de canal (dependência de Search, canal novo, impressões vs CTR, conteúdo sem conversão)
- Gate de input para novos modos (IDEATION, STRATEGY, SERIES)

### Modificado
- Tabela de detecção automática expandida (6 → 10 modos)
- Description atualizada com 10 casos de uso
- "Quando Usar" expandido de 6 → 10 itens
- "Quando NÃO Usar" expandido de 4 → 5 itens (inclui alquimista-temas)

### Baseado em
- Análise de 2 documentos adicionais do Perplexity (design de skill + prompts-base)
- Gaps identificados: IDEATION, STRATEGY, SERIES, REFINE, diagnóstico expandido

---

## v1.0 (Fevereiro 2026) — Release Inicial

### Criado
- SKILL.md com 6 modos operacionais: CREATE, AUDIT, TRANSFORM, THUMBNAIL, OPTIMIZE, REPURPOSE
- Gate de input obrigatório por modo
- Sistema de scoring por dimensões com loop de refinamento
- 5 regras invioláveis
- Tabela de decisão framework × objetivo
- Diagnóstico CTR×AVD para auditorias

### References
- `youtube-conhecimento.md` — Knowledge base completo: algoritmo, thumbnails, títulos, roteiro (7 frameworks), retenção, SEO, crescimento (3 fases), analytics, specs técnicas, mestres de referência, checklists operacionais
- `exemplos.md` — 3 exemplos completos (CREATE, AUDIT, THUMBNAIL) + 1 contra-exemplo detalhado com análise de erros e versão corrigida

### Integrações
- skill-hooks (hooks para abertura)
- skill-storytelling (narrativa)
- skill-roteiros (frameworks)
- instagram-reels (conversão YouTube↔Reels)
- instagram-carrossel (conversão YouTube↔Carrossel)

### Baseado em
- 2 documentos de Deep Research (~2.500 linhas total)
- Referências: Ali Abdaal, Veritasium, MrBeast, Paddy Galloway, Film Booth, Think Media, Ícaro de Carvalho, Pedro Sobral, Joel Jota
- Fontes: Todd Beaupré (YouTube Discovery), YouTube Creator Insider, vidIQ, TubeBuddy

### Próximas Melhorias Planejadas
- [ ] Templates de descrição por nicho
- [ ] Integração com alquimista-temas para ideação
- [ ] Exemplos adicionais por nicho (finanças, tech, saúde)
- [ ] Benchmark database atualizável
- [ ] Modo PRODUCTION (avaliação de setup + guidelines de edição)
