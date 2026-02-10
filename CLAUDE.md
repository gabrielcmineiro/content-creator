# Content Machine - Instruções do Projeto

## O que é este projeto

A Content Machine orquestra o fluxo de criação de conteúdo do GLA (Growth Leadership Academy), combinando skills especializadas para gerar temas e conteúdos de alta qualidade, sincronizados com o Notion.

## Regra Crítica: Gestão de Contexto

Os arquivos de skills + references somam ~600 KB (73.000 linhas). Carregar tudo estoura o contexto. A regra é: **carregar o mínimo necessário para a tarefa atual.**

**O que CABE no contexto (pode carregar junto):**
- Múltiplos SKILL.md do mesmo pipeline (ex: hooks + storytelling + roteiros + reels = ~33 KB). Isso é necessário e esperado na produção de conteúdo.
- 1 SKILL.md + 1 reference específico da mesma skill (ex: reels/SKILL.md + reels/references/reels-conhecimento-completo.md)

**O que NÃO CABE (nunca fazer):**
- Carregar references/ de múltiplas skills ao mesmo tempo (ex: references de hooks + references de storytelling + references de reels = ~200 KB)
- Carregar as 3 criadoras de temas + conteúdo base + estratégia de uma vez
- Carregar todos os references/ de uma skill de uma vez (se a skill tiver múltiplos)

**Protocolo:**
1. Para **gerar temas**: executar cada criadora de temas em sequência (uma por vez), pois cada uma + conteúdo base + estratégia já ocupa bastante contexto
2. Para **produzir conteúdo**: carregar todas as SKILL.md do pipeline do formato junto (fundamentais + formato). Consultar references/ só sob demanda, um de cada vez
3. Nunca carregar references/ "por precaução" — só quando precisar de exemplos específicos ou o output estiver abaixo do threshold

## Estrutura do Projeto

```
content_creator/
├── CLAUDE.md                          # Este arquivo - orquestração
├── config/
│   ├── notion.md                      # IDs e mapeamento do Notion
│   └── formatos.md                    # Formatos ativos + variantes + distribuição semanal
├── docs/                              # Documentos estratégicos
│   ├── estrategia-conteudo.md         # OBRIGATÓRIO antes de qualquer geração
│   ├── tom-de-voz.md                  # Tom de voz (se disponível)
│   └── product-canvas.md              # Product Canvas (se disponível)
├── skills/
│   ├── fundamentais/                  # Apoiam as skills de conteúdo
│   │   ├── hooks/
│   │   │   ├── SKILL.md               # 9 KB - Criação e otimização de hooks
│   │   │   └── references/            # ~89 KB - Psicologia, taxonomia, exemplos
│   │   ├── storytelling/
│   │   │   ├── SKILL.md               # 8 KB - Narrativas para conteúdo e vendas
│   │   │   └── references/            # ~75 KB - Estruturas, Light Copy, exemplos
│   │   └── roteiros/
│   │       ├── SKILL.md               # 7 KB - Roteiros por formato
│   │       └── references/            # ~53 KB - Frameworks, timing, cross-format
│   ├── criadoras-temas/               # Geram temas a partir de conteúdo base
│   │   ├── alquimista/
│   │   │   ├── SKILL.md               # 13 KB - Temas criativos via bisociação
│   │   │   └── references/            # ~44 KB - Técnicas, banco conexões, exemplos
│   │   ├── filosofo/
│   │   │   ├── SKILL.md               # 10 KB - Temas reflexivos/provocativos
│   │   │   └── references/            # ~27 KB - Neurociência, exemplos, checklist
│   │   └── tecnico/
│   │       ├── SKILL.md               # 13 KB - Temas técnicos/frameworks
│   │       └── references/            # ~22 KB - Conhecimento, exemplos, checklist
│   └── criadoras-conteudo/            # Produzem conteúdo por formato
│       ├── reels/
│       │   ├── SKILL.md               # 9 KB - Reels de alta performance
│       │   └── references/            # ~35 KB - Frameworks, hooks, specs, produção
│       ├── carrossel/
│       │   ├── SKILL.md               # 9 KB - Carrosséis de alta performance
│       │   └── references/            # ~45 KB - Frameworks, exemplos, modos, checklist
│       ├── youtube/
│       │   ├── SKILL.md               # 18 KB - Vídeos longos YouTube
│       │   └── references/            # ~35 KB - Algoritmo, thumbnails, exemplos
│       └── linkedin/
│           ├── SKILL.md               # 12 KB - Posts LinkedIn
│           └── references/            # ~32 KB - Algoritmo, frameworks, guia Gabriel
├── base/                              # Conteúdos base (input do fluxo)
│   └── _index.md
├── temas/                             # Temas gerados
│   └── _index.md
└── conteudos/                         # Conteúdos finais
    └── _index.md
```

## Nomenclatura de IDs

- `001` = conteúdo base 1
- `001-03` = tema 3 do conteúdo base 1
- `001-03-02` = conteúdo final 2 do tema 3 do conteúdo base 1
- Pastas usam o ID numérico; arquivos de tema incluem slug descritivo
- Exemplo: `temas/001/001-03-metodo-arroz-feijao.md`

## Notion

- **Database:** Content Machine
- **Data Source ID:** a79468bc-456d-4798-b686-8f672faa5b6a
- **Configuração completa:** ver `config/notion.md`

### Status do Board
```
Backlog → Selecionado → Produção → Revisão → Publicado
```

### Propriedades do Card
| Propriedade | Tipo | Uso |
|---|---|---|
| Nome | title | Nome do tema ou conteúdo |
| Status | status | Backlog / Selecionado / Produção / Revisão / Publicado |
| Tipo | select | Tema / Reel / Carrossel / YouTube / LinkedIn |
| Pilar | select | Mercado (P1) / Resultados (P2) / Transformações GLA (P3) |
| Subtema | select | ex: 2.3 IA e Tecnologia (ver config/notion.md para lista completa) |
| Funil | select | TOFU / MOFU / BOFU |
| Formato | multi_select | IG - Reels / IG - Carrossel / YouTube - Video / LinkedIn - Post |
| Skill Origem | select | Alquimista / Filósofo / Técnico / Manual |
| Score | number | 0-16 (Alquimista) ou 0-10 (Filósofo/Técnico) |
| Conteúdo Base | select | Referência ao conteúdo base de origem |
| ID Local | text | ex: 001-03 (mapeamento com arquivo local) |

---

## Catálogo de Skills

### Skills Criadoras de Temas

Recebem conteúdo base → geram 7 temas cada com briefing completo.

| Skill | Arquivo | O que faz | Output |
|---|---|---|---|
| **Alquimista** | `skills/criadoras-temas/alquimista/SKILL.md` | Conexões cross-domain via bisociação, metáfora, lateral thinking. Temas "sexy" que geram epifania. | 7 temas com score Sexy (0-16), técnica criativa identificada, formato sugerido |
| **Filósofo** | `skills/criadoras-temas/filosofo/SKILL.md` | Temas reflexivos via inversão socrática, paradoxos, dilemas. Gera engajamento qualitativo (saves, comentários longos). | 7 temas com score 3D (provocação × substância × conexão, 0-10), briefing 9 campos, ciclo do insight |
| **Técnico** | `skills/criadoras-temas/tecnico/SKILL.md` | Frameworks nomeados, templates, diagnósticos, matrizes. Conteúdo save-worthy e utilitário. | 7 temas com score 3D (utilidade × profundidade × replicabilidade, 0-10), tipo (9 tipos), entregável nomeado |

**Diferencial de cada uma:**
- Alquimista → "caramba, que sacada!" (surpresa via conexão inesperada)
- Filósofo → "nunca pensei por esse lado" (profundidade via questionamento)
- Técnico → "preciso salvar isso" (utilidade via framework replicável)

### Skills Fundamentais

Enriquecem o briefing ANTES da skill de formato produzir o conteúdo final.

| Skill | Arquivo | O que faz | Quando usar |
|---|---|---|---|
| **Hooks** | `skills/fundamentais/hooks/SKILL.md` | Gera 5+ variações de hook com gatilho psicológico, scoring 0-10 (threshold ≥7). 8 gatilhos: curiosity gap, pattern interrupt, contrarian, question, problem-agitation, proof-first, emotional, transformation. | Antes de Reels, Carrossel, LinkedIn |
| **Storytelling** | `skills/fundamentais/storytelling/SKILL.md` | Estruturas narrativas (3 Atos, Jornada do Herói, Story Circle, STAR, Pixar Pitch). Micro-storytelling para formatos curtos. Light Copy (Ladeira) para vendas. Beats emocionais marcados. | Antes de Reels, YouTube, LinkedIn |
| **Roteiros** | `skills/fundamentais/roteiros/SKILL.md` | Frameworks de copywriting (AIDA, PAS, BAB, PASTOR, APP, STAR). Timing por seção. Roteiro completo falável, não outline. | Antes de Reels, Carrossel, YouTube |

### Skills Criadoras de Conteúdo

Produzem o conteúdo final por formato.

| Skill | Arquivo | O que produz | Scoring |
|---|---|---|---|
| **Reels** | `skills/criadoras-conteudo/reels/SKILL.md` | Roteiro completo com hook (3 variações), timing, instruções de produção (visual, áudio, texto na tela). 6 modos: Create, Audit, Transform, Adapt, Convert, Repurpose. | 100 pts (Hook 30% + Estrutura 25% + Conteúdo 20% + Produção 15% + CTA 10%). Threshold: ≥80 |
| **Carrossel** | `skills/criadoras-conteudo/carrossel/SKILL.md` | 3 versões obrigatórias (frameworks diferentes), slide a slide com cliffhangers. 5 modos: Create, Audit, Transform, Adapt, Newsjack. | 100 pts (Hook 25% + Narrativa 25% + Valor 20% + Design 15% + CTA 15%). Threshold: ≥75 |
| **YouTube** | `skills/criadoras-conteudo/youtube/SKILL.md` | Conceito thumb+título ANTES do roteiro. Roteiro completo com blocos, open loops, instruções visuais. 10 modos: Ideation, Create, Refine, Audit, Transform, Thumbnail, Optimize, Repurpose, Strategy, Series. | 100 pts (Hook 20% + Estrutura 20% + Densidade 25% + Thumb+Título 20% + CTA 15%). Threshold: ≥70 |
| **LinkedIn** | `skills/criadoras-conteudo/linkedin/SKILL.md` | Post formatado mobile-first, 3 hooks, acima da dobra (≤200 chars), anti-cringe/bait. Classificação 🍦 amistoso / 🌶 autoral. 6 modos: Create, Audit, Transform, Adapt, Repurpose, Convert. | 100 pts (Hook 30% + Estrutura 25% + Conteúdo 20% + Formatação 15% + CTA 10%). Threshold: ≥80 |

---

## Fluxo de Comandos

### 1. Registrar Conteúdo Base
**Trigger:** Usuário cola conteúdo ou indica arquivos
**Ações:**
1. Determinar próximo ID (consultar `base/_index.md`)
2. Criar pasta `base/{ID}-{slug}/`
3. Salvar arquivos como `parte-1.md`, `parte-2.md` etc.
4. Gerar resumo compacto do conteúdo base (~500 palavras) e salvar como `_resumo.md`
5. Atualizar `base/_index.md`

**Não carrega nenhuma skill.**

### 2. Gerar Temas
**Trigger:** "gera temas do conteúdo base {ID}" ou "gera temas"
**Ações:**
1. Ler conteúdo base completo da pasta `base/{ID}/`
2. Ler `docs/estrategia-conteudo.md` (OBRIGATÓRIO)
3. **Executar UMA skill criadora de temas por vez** (7 temas cada):
   - Carregar `skills/criadoras-temas/alquimista/SKILL.md` → gerar 7 temas → salvar
   - Carregar `skills/criadoras-temas/filosofo/SKILL.md` → gerar 7 temas → salvar
   - Carregar `skills/criadoras-temas/tecnico/SKILL.md` → gerar 7 temas → salvar
4. Cada tema gera um arquivo em `temas/{base-ID}/` seguindo a estrutura de briefing
5. Atualizar `temas/_index.md`
6. Enviar os 21 cards para o Notion com status "Backlog" e Tipo "Tema"

**Input da skill criadora de temas:**
- Conteúdo base (completo ou resumo se muito longo)
- Estratégia de conteúdo (`docs/estrategia-conteudo.md`)
- Público: Líderes e profissionais de marketing/growth
- Produto: GLA (Growth Leadership Academy)

**Se o contexto estiver longo demais para as 3 skills em sequência, executar em conversas separadas.**

### 3. Sincronizar
**Trigger:** "sincroniza"
**Ações:**
1. Ler todos os cards do database no Notion (usar `notion-search` ou `notion-fetch`)
2. Comparar com arquivos locais usando ID Local
3. Se card foi editado no Notion → atualizar arquivo local
4. Se arquivo foi editado localmente → atualizar card no Notion
5. Reportar o que mudou

**Não carrega nenhuma skill.**

### 4. Produzir Conteúdos
**Trigger:** "produz conteúdos" ou "produz conteúdo do tema {ID}"
**Ações:**
1. Sincronizar primeiro (se não foi feito recentemente)
2. Ler cards com status "Produção" (ou tema específico)
3. Para cada tema, **produzir UM formato por vez:**
   a. Ler briefing do tema
   b. Ler resumo do conteúdo base (`base/{ID}/_resumo.md`)
   c. Ler `docs/estrategia-conteudo.md`
   d. Carregar skills fundamentais na ordem da tabela abaixo
   e. Carregar skill criadora de conteúdo do formato
   f. Gerar conteúdo final
   g. Salvar em `conteudos/{base-ID}/{tema-ID}/`
   h. Criar card no Notion (Tipo = formato, corpo = conteúdo)
4. Atualizar `conteudos/_index.md`

---

## Orquestração de Skills na Produção

### Pipeline por Formato

Para cada formato, as skills são chamadas nesta ordem:

```
REELS:     hooks → storytelling → roteiro → [reels/SKILL.md]
CARROSSEL: hooks → roteiro → [carrossel/SKILL.md]
YOUTUBE:   storytelling → roteiro → [youtube/SKILL.md]
LINKEDIN:  hooks → storytelling → [linkedin/SKILL.md]
```

### Como funciona na prática

1. **Carregar todas as SKILL.md do pipeline** do formato (ex: para Reels → hooks + storytelling + roteiros + reels, ~33 KB total — cabe no contexto)
2. **Montar o contexto completo:**
   - Briefing do tema (do arquivo em `temas/`)
   - Resumo do conteúdo base (`base/{ID}/_resumo.md`)
   - Estratégia de conteúdo (`docs/estrategia-conteudo.md`)
3. **Gerar o conteúdo final** de uma vez, com todas as skills informando o processo

**Tamanho dos pipelines (só SKILL.md, sem references):**
```
REELS:     hooks(9KB) + storytelling(8KB) + roteiros(7KB) + reels(9KB)       = ~33 KB ✅
CARROSSEL: hooks(9KB) + roteiros(7KB) + carrossel(9KB)                       = ~25 KB ✅
YOUTUBE:   storytelling(8KB) + roteiros(7KB) + youtube(18KB)                 = ~33 KB ✅
LINKEDIN:  hooks(9KB) + storytelling(8KB) + linkedin(12KB)                   = ~29 KB ✅
```

### Quando carregar references/

Os arquivos em `references/` são **opcionais** e carregados sob demanda:
- Quando precisa de exemplos específicos para calibrar qualidade
- Quando o output está abaixo do threshold e precisa de refinamento
- Quando a skill pede explicitamente (ex: "consultar references/banco-conexoes.md")

**Regra:** Carregar no máximo 1 reference por vez (~25-50 KB cada). Nunca carregar references de múltiplas skills simultaneamente.

---

## Estrutura do Briefing de Tema

Todo arquivo de tema em `temas/` deve seguir este formato:

```markdown
# [Título do Tema]

## Metadados
- **Conteúdo Base:** {ID} - {nome}
- **Skill Origem:** Alquimista | Filósofo | Técnico
- **Pilar:** Mercado (P1) | Resultados (P2) | Transformações GLA (P3)
- **Subtema:** ex: 2.3 IA e Tecnologia
- **Funil:** TOFU | MOFU | BOFU
- **Score:** X/16 (Alquimista) ou X.X/10 (Filósofo/Técnico)
- **Formatos:** IG - Reels, IG - Carrossel, YouTube - Video, LinkedIn - Post

## Briefing
[Descrição do tema, tese central, por que funciona, técnica criativa usada]

## Desenvolvimento Rápido
[Hook sugerido, estrutura, punchline, fluxo do conteúdo]

## Emoção-alvo
[O que o público deve sentir ao consumir]

## Notas do Time
[Espaço editável - modificações feitas no Notion aparecem aqui após sincronizar]
```

**Campos adicionais por skill de origem:**
- **Alquimista:** Técnica(s) de conexão + Score Sexy (S/U/C/Cr/E/St/CI/Es)
- **Filósofo:** Técnica filosófica + Ciclo do Insight (Aporia → Incubação → Resolução) + Briefing 9 campos
- **Técnico:** Tipo (Framework/Tutorial/Diagnóstico/Template/etc.) + Entregável nomeado + Teste SMILE + Briefing 9 campos

---

## Público-alvo do conteúdo
- Líderes de marketing e growth
- Profissionais de marketing e growth
- Aspirantes a liderança em marketing/growth

## Pilares editoriais (Estratégia v2)
- **Pilar 1 — Como o Mercado Funciona (15-20%):** Contexto de mercado, tendências, regras não-escritas. TOFU — alcance + consciência.
- **Pilar 2 — Como Gerar Resultados Exponenciais (60-70%):** As 6 habilidades como MEIO para resultado. MOFU — autoridade + consideração.
- **Pilar 3 — Transformações GLA (15-20%):** Cases de alunos, prova social, bastidores. BOFU — conversão + FOMO.

### As 6 Habilidades (Pilar 2)
1. Inteligência Analítica
2. Eficiência por IA e Tecnologia
3. Arquitetura de Canais
4. Inteligência de Negócio
5. Gestão de Times
6. Autoridade e Influência

## Formatos e Variantes (ver `config/formatos.md` para detalhes)

| Formato | Duração/Tamanho | Variantes |
|---|---|---|
| **IG - Reels** | 60-120s (~320 palavras) | Talking Head, Lo-fi, Curadoria, Ligação de Traficante |
| **IG - Carrossel** | 8-12 slides | Deep Growth, Prints de Membros, Mini-framework, Cenário A vs B |
| **YouTube - Video** | 10-20 min | Deep Growth, Entrevista, Aula |
| **LinkedIn - Post** | 800-1500 chars | Reflexão, Framework técnico, Provocação |

---

## Regras Importantes

1. **Sempre ler `docs/estrategia-conteudo.md` antes de gerar qualquer conteúdo** — é o documento mais importante do projeto
2. **Nunca gerar conteúdo sem um briefing** — todo conteúdo nasce de um tema com briefing
3. **Gestão de contexto** — carregar SKILL.md do pipeline junto, mas references/ sob demanda (ver "Regra Crítica" acima)
4. **Manter sincronia** — toda alteração local deve refletir no Notion e vice-versa
5. **Qualidade > Quantidade** — menos temas excelentes > muitos mediocres
6. **Respeitar o tom de voz** — ler `docs/tom-de-voz.md` se disponível
7. **IDs nunca mudam** — uma vez atribuído, permanente
8. **Arquivos nunca são apagados** — mesmo que card seja apagado no Notion
9. **Idioma** — Tudo em português (PT-BR)
10. **Respeitar thresholds de scoring** — não entregar conteúdo abaixo do mínimo sem disclaimer
