# Configuração Notion - Content Machine

## Database Principal
- **Nome:** Content Machine
- **URL:** https://www.notion.so/dae5809ec1bb4fdcb31b82c1048332ad
- **Data Source ID:** a79468bc-456d-4798-b686-8f672faa5b6a
- **Página Pai:** Banco de temas e roteiros (claude) — 3025a732-20f7-8093-bcd2-e04bd6a5c20a

## Propriedades do Database

| Propriedade | Tipo | Valores | Uso |
|---|---|---|---|
| Nome | title | texto livre | Nome do tema ou conteúdo |
| Status | status | Backlog / Selecionado / Produção / Revisão / Publicado | Kanban do fluxo |
| Tipo | select | Tema / Reel / Carrossel / YouTube / LinkedIn | Diferencia tema de conteúdo final |
| Pilar | select | Mercado (P1) / Resultados (P2) / Transformações GLA (P3) | Pilar editorial (estratégia v2) |
| Subtema | select | 1.1 a 1.5 (Mercado) / 2.1 a 2.8 (Resultados) / 3.1 a 3.4 (Transformações) | Subtema específico da estratégia |
| Funil | select | TOFU / MOFU / BOFU | Posição no funil |
| Formato | multi_select | IG - Reels / IG - Carrossel / YouTube - Video / LinkedIn - Post | Formatos que o tema deve gerar |
| Skill Origem | select | Alquimista / Filósofo / Técnico / Manual | Qual skill gerou o tema |
| Score | number | 0-16 | Avaliação de potencial |
| Conteúdo Base | select | dinâmico | Referência ao conteúdo base de origem |
| ID Local | text | ex: 001-03-02 | Mapeamento com arquivo local |
| Origem | text | texto livre | Descrição do material de origem |
| Assign | person | pessoas do workspace | Responsável |
| Data | date | data | Data de postagem |

## Subtemas disponíveis (mapeamento completo)

### Pilar 1 — Como o Mercado Funciona (15-20% | TOFU)
- 1.1 Eras da liderança — As 3 eras da liderança de marketing
- 1.2 Vagas +R$25k — O que as vagas de +R$25k realmente exigem
- 1.3 Regras não-escritas — As regras não-escritas do crescimento corporativo
- 1.4 O que é resultado — O que de fato é considerado "resultado" pelo mercado
- 1.5 Newsjacking — O mercado em tempo real

### Pilar 2 — Como Gerar Resultados Exponenciais (60-70% | MOFU)
- 2.1 Cases de mercado — Cases de mercado com análise técnica
- 2.2 Inteligência Analítica — Dados, métricas, decisões
- 2.3 IA e Tecnologia — Eficiência por IA e Tecnologia
- 2.4 Arquitetura de Canais — Sistema de canais, diversificação
- 2.5 Inteligência de Negócio — Falar a língua do CEO/CFO
- 2.6 Gestão de Times — Contratar, delegar, alta performance
- 2.7 Autoridade e Influência — Posicionamento, se vender, ser ouvido
- 2.8 Combinação de habilidades — Visão sistêmica das 6 habilidades

### Pilar 3 — Transformações GLA (15-20% | BOFU)
- 3.1 Trajetórias de membros — Cases de transformação de alunos
- 3.2 Bastidores comunidade — Momentos, prints, networking
- 3.3 Lives e eventos — Teasers, melhores momentos, convidados
- 3.4 Números e marcos — Avaliações, empresas, crescimento

## Fluxo de Status no Board

```
Backlog → Selecionado → Produção → Revisão → Publicado
```

- **Backlog:** Temas gerados automaticamente pelas skills. Briefing no corpo do card.
- **Selecionado:** Time arrasta para cá os temas que quer produzir. Pode editar o briefing.
- **Produção:** Claude lê esses cards e gera os conteúdos finais.
- **Revisão:** Time revisa os roteiros/conteúdos gerados.
- **Publicado:** Conteúdo publicado.

## Sincronia Notion <-> Arquivos Locais

A sincronia é feita via comando manual ("sincroniza").

### Regras:
1. Cada card no Notion tem um **ID Local** que mapeia para o arquivo na pasta correspondente
2. O corpo do card no Notion contém o briefing/conteúdo completo
3. Ao sincronizar: compara timestamps e atualiza o que foi modificado mais recentemente
4. Arquivos locais são a fonte de verdade para estrutura; Notion é a interface de edição
5. **Cards apagados no Notion NÃO apagam os arquivos locais** — os arquivos permanecem nas pastas como registro permanente
