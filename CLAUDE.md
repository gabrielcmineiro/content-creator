# Content Machine - Instruções do Projeto

## O que é este projeto

A Content Machine orquestra o fluxo de criação de conteúdo para **múltiplas empresas**, combinando skills especializadas compartilhadas para gerar temas e conteúdos de alta qualidade, sincronizados com o Notion de cada empresa.

## Empresas Cadastradas

| Empresa | Slug | Notion Data Source ID | Notion Database URL |
|---------|------|-----------------------|---------------------|
| GLA (Growth Leadership Academy) | `gla` | `a79468bc-456d-4798-b686-8f672faa5b6a` | https://www.notion.so/dae5809ec1bb4fdcb31b82c1048332ad |
| Merlin | `merlin` | `b9157cf2-89a6-4011-9b7b-050e44c64ea2` | https://www.notion.so/c315be3c38e64b32a4bd7af0710c36f1 |

**Regra:** Todo comando opera no contexto de uma empresa. O usuário indica qual empresa ao dar o comando. Exemplos:
- "gera temas do conteúdo base 001 da **gla**"
- "produz conteúdos da **merlin**"
- "sincroniza **gla**"

Se o usuário não indicar a empresa, **perguntar** antes de prosseguir.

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
├── CLAUDE.md                              # Este arquivo - orquestração multi-empresa
├── skills/                                # COMPARTILHADAS entre todas as empresas
│   ├── fundamentais/
│   │   ├── hooks/
│   │   │   ├── SKILL.md                   # 9 KB - Criação e otimização de hooks
│   │   │   └── references/                # ~89 KB - Psicologia, taxonomia, exemplos
│   │   ├── storytelling/
│   │   │   ├── SKILL.md                   # 8 KB - Narrativas para conteúdo e vendas
│   │   │   └── references/                # ~75 KB - Estruturas, Light Copy, exemplos
│   │   └── roteiros/
│   │       ├── SKILL.md                   # 7 KB - Roteiros por formato
│   │       └── references/                # ~53 KB - Frameworks, timing, cross-format
│   ├── criadoras-temas/
│   │   ├── alquimista/
│   │   │   ├── SKILL.md                   # 13 KB - Temas criativos via bisociação
│   │   │   └── references/                # ~44 KB - Técnicas, banco conexões, exemplos
│   │   ├── filosofo/
│   │   │   ├── SKILL.md                   # 10 KB - Temas reflexivos/provocativos
│   │   │   └── references/                # ~27 KB - Neurociência, exemplos, checklist
│   │   ├── tecnico/
│   │   │   ├── SKILL.md                   # 13 KB - Temas técnicos/frameworks
│   │   │   └── references/                # ~22 KB - Conhecimento, exemplos, checklist
│   │   └── minerador-podcast/
│   │       ├── SKILL.md                   # Mineração de temas via podcast
│   │       └── references/
│   └── criadoras-conteudo/
│       ├── reels/
│       │   ├── SKILL.md                   # 9 KB - Reels de alta performance
│       │   └── references/                # ~35 KB
│       ├── carrossel/
│       │   ├── SKILL.md                   # 9 KB - Carrosséis de alta performance
│       │   └── references/                # ~45 KB
│       ├── youtube/
│       │   ├── SKILL.md                   # 18 KB - Vídeos longos YouTube
│       │   └── references/                # ~35 KB
│       └── linkedin/
│           ├── SKILL.md                   # 12 KB - Posts LinkedIn
│           └── references/                # ~32 KB
│
└── empresas/
    ├── gla/                               # Dados específicos do GLA
    │   ├── config/
    │   │   ├── notion.md                  # IDs e mapeamento do Notion
    │   │   └── formatos.md                # Formatos + variantes + distribuição semanal
    │   ├── docs/
    │   │   ├── estrategia-conteudo.md     # OBRIGATÓRIO antes de qualquer geração
    │   │   ├── GABRIEL_VOICE.md           # Tom de voz — OBRIGATÓRIO antes de gerar conteúdo
    │   │   └── tom-de-voz.md              # Pesquisa teórica sobre brand voice
    │   ├── base/
    │   │   └── _index.md
    │   ├── temas/
    │   │   └── _index.md
    │   └── conteudos/
    │       └── _index.md
    │
    └── merlin/                            # Dados específicos da Merlin
        ├── config/
        │   ├── notion.md                  # IDs e mapeamento do Notion
        │   └── formatos.md                # Formatos + variantes
        ├── docs/                          # A preencher (estratégia, tom de voz, etc.)
        ├── base/
        │   └── _index.md
        ├── temas/
        │   └── _index.md
        └── conteudos/
            └── _index.md
```

## Caminhos — Convenção

Todos os caminhos de dados são relativos à empresa. Use `{E}` como placeholder:

| Recurso | Caminho |
|---------|---------|
| Config Notion | `empresas/{E}/config/notion.md` |
| Config Formatos | `empresas/{E}/config/formatos.md` |
| Estratégia de Conteúdo | `empresas/{E}/docs/estrategia-conteudo.md` |
| Tom de Voz | `empresas/{E}/docs/` (nome varia por empresa) |
| Conteúdo Base (index) | `empresas/{E}/base/_index.md` |
| Conteúdo Base (pasta) | `empresas/{E}/base/{ID}-{slug}/` |
| Temas (index) | `empresas/{E}/temas/_index.md` |
| Temas (pasta) | `empresas/{E}/temas/{base-ID}/` |
| Conteúdos (index) | `empresas/{E}/conteudos/_index.md` |
| Conteúdos (pasta) | `empresas/{E}/conteudos/{base-ID}/{tema-ID}/` |

**Skills** são globais e ficam em `skills/` (sem prefixo de empresa).

## Nomenclatura de IDs

Cada empresa tem sua **sequência independente** de IDs.

- `001` = conteúdo base 1
- `001-03` = tema 3 do conteúdo base 1
- `001-03-02` = conteúdo final 2 do tema 3 do conteúdo base 1
- Pastas usam o ID numérico; arquivos de tema incluem slug descritivo
- Exemplo: `empresas/gla/temas/001/001-03-metodo-arroz-feijao.md`

### Cards manuais (sem conteúdo base vinculado)
Quando o usuário cria um card direto no Notion sem conteúdo base:
- Usar prefixo `M` (manual): `M01`, `M02`, etc.
- Temas: `M01-01`, `M01-02`
- Conteúdos: `M01-01-01`
- Pasta: `empresas/{E}/temas/manual/M01-01-titulo-do-tema.md`

Quando o card manual TEM conteúdo base identificável (ex: menciona o briefing 001):
- Usar a sequência normal do conteúdo base: próximo ID disponível em `empresas/{E}/temas/{base-ID}/`

## Notion

Cada empresa tem seu próprio database no Notion. A configuração completa (IDs, propriedades, subtemas) está em `empresas/{E}/config/notion.md`.

### Status do Board (padrão para todas as empresas)
```
Backlog → Selecionado → Produção → Revisão → Publicado
                                ↘ (tema) Arquivado
```

### Propriedades do Card (padrão)
| Propriedade | Tipo | Uso |
|---|---|---|
| Nome | title | Nome do tema ou conteúdo |
| Status | status | Backlog / Selecionado / Produção / Revisão / Publicado |
| Tipo | select | Tema / Reel / Carrossel / YouTube / LinkedIn |
| Pilar | select | Definido por empresa (ver docs/estrategia-conteudo.md) |
| Subtema | select | Definido por empresa (ver config/notion.md) |
| Funil | select | TOFU / MOFU / BOFU |
| Formato | multi_select | IG - Reels / IG - Carrossel / YouTube - Video / LinkedIn - Post |
| Skill Origem | select | Alquimista / Filósofo / Técnico / Manual |
| Score | number | 0-16 (Alquimista) ou 0-10 (Filósofo/Técnico) |
| Origem | text | Nome do conteúdo base de origem |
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

### Skill de Repurposing

| Skill | Arquivo | O que faz | Output |
|---|---|---|---|
| **Minerador de Podcast** | `skills/criadoras-temas/minerador-podcast/SKILL.md` | Transforma conteúdo longo (podcasts, lives, webinars, aulas) em dezenas de peças para múltiplas plataformas. Identifica "momentos magnéticos" com scoring multidimensional. | Momentos classificados (6 tipos), hooks variados, briefs por plataforma, plano de distribuição |

**Quando usar:** Quando o conteúdo base é uma transcrição longa (podcast, live, entrevista) e o objetivo é extrair o máximo de peças derivadas, em vez de gerar temas criativos novos. Pode ser usada como alternativa ou complemento às 3 criadoras de temas.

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
| **Reels** | `skills/criadoras-conteudo/reels/SKILL.md` | 1 roteiro completo + 6 hooks com avaliação, timing, instruções de produção (visual, áudio, texto na tela). | 100 pts (Hook 30% + Estrutura 25% + Conteúdo 20% + Produção 15% + CTA 10%). Threshold: ≥80 |
| **Carrossel** | `skills/criadoras-conteudo/carrossel/SKILL.md` | 1 versão completa slide a slide + 6 hooks com avaliação. | 100 pts (Hook 25% + Narrativa 25% + Valor 20% + Design 15% + CTA 15%). Threshold: ≥75 |
| **YouTube** | `skills/criadoras-conteudo/youtube/SKILL.md` | Conceito thumb+título ANTES do roteiro. Roteiro completo com blocos, open loops, instruções visuais. 10 modos: Ideation, Create, Refine, Audit, Transform, Thumbnail, Optimize, Repurpose, Strategy, Series. | 100 pts (Hook 20% + Estrutura 20% + Densidade 25% + Thumb+Título 20% + CTA 15%). Threshold: ≥70 |
| **LinkedIn** | `skills/criadoras-conteudo/linkedin/SKILL.md` | Post formatado mobile-first, 3 hooks, acima da dobra (≤200 chars), anti-cringe/bait. Classificação 🍦 amistoso / 🌶 autoral. 6 modos: Create, Audit, Transform, Adapt, Repurpose, Convert. | 100 pts (Hook 30% + Estrutura 25% + Conteúdo 20% + Formatação 15% + CTA 10%). Threshold: ≥80 |

---

## Fluxo de Comandos

**Importante:** Em todos os comandos abaixo, `{E}` = slug da empresa (ex: `gla`, `merlin`). O usuário deve indicar a empresa. Se não indicar, perguntar.

### 1. Registrar Conteúdo Base
**Trigger:** Usuário cola conteúdo ou indica arquivos + empresa
**Ações:**
1. Determinar próximo ID (consultar `empresas/{E}/base/_index.md`)
2. Criar pasta `empresas/{E}/base/{ID}-{slug}/`
3. **Renomear automaticamente** os arquivos para o padrão: `parte-1.md`, `parte-2.md` etc. — independentemente do nome original do arquivo. Isso acontece SEMPRE, sem precisar que o usuário peça. O nome original não é preservado; o padrão de nomenclatura é obrigatório.
4. **Avaliar se precisa de resumo:** Se o conteúdo base for muito longo (ex: transcrição de 2h), gerar `_resumo.md`. Se já for compacto (ex: briefing do NotebookLM), usar na íntegra — não resumir. Conteúdo base completo = mais profundidade na geração de temas e conteúdos.
5. Atualizar `empresas/{E}/base/_index.md`

**Não carrega nenhuma skill.**

### 2. Gerar Temas
**Trigger:** "gera temas do conteúdo base {ID} da {E}" ou "gera temas {E}"
**Ações:**
1. Ler conteúdo base completo da pasta `empresas/{E}/base/{ID}-{slug}/` (buscar pasta que começa com o ID)
2. Ler `empresas/{E}/docs/estrategia-conteudo.md` (OBRIGATÓRIO — se não existir, avisar o usuário e não prosseguir)
3. **Executar UMA skill criadora de temas por vez** (7 temas cada):
   - Carregar `skills/criadoras-temas/alquimista/SKILL.md` → gerar 7 temas → salvar
   - Carregar `skills/criadoras-temas/filosofo/SKILL.md` → gerar 7 temas → salvar
   - Carregar `skills/criadoras-temas/tecnico/SKILL.md` → gerar 7 temas → salvar
4. Cada tema gera um arquivo em `empresas/{E}/temas/{base-ID}/` seguindo a estrutura de briefing
5. Atualizar `empresas/{E}/temas/_index.md`
6. Enviar os 21 cards para o Notion da empresa com status "Backlog" e Tipo "Tema"

**Input da skill criadora de temas:**
- Conteúdo base (completo ou resumo se muito longo)
- Estratégia de conteúdo (do `docs/estrategia-conteudo.md` da empresa)
- Público e produto: extraídos da estratégia de conteúdo da empresa

**Se o contexto estiver longo demais para as 3 skills em sequência, executar em conversas separadas.**

### 3. Sincronizar
**Trigger:** "sincroniza {E}"
**Ações:**
1. Ler todos os cards do database da empresa no Notion (usar Data Source ID de `empresas/{E}/config/notion.md`)
2. Comparar com arquivos locais em `empresas/{E}/` usando ID Local
3. Se card foi editado no Notion → atualizar arquivo local
4. Se arquivo foi editado localmente → atualizar card no Notion
5. Reportar o que mudou

**Não carrega nenhuma skill.**

### 4. Produzir Conteúdos
**Trigger:** "produz conteúdos {E}" ou "produz conteúdo do tema {ID} da {E}"
**Ações:**
1. Buscar cards com status "Produção" no Notion da empresa
2. **Para cada card em Produção, verificar se existe arquivo local:**
   - Se **tem ID Local** e arquivo existe em `empresas/{E}/temas/` → usar o briefing local
   - Se **tem ID Local** mas arquivo NÃO existe → erro de sincronia, investigar
   - Se **NÃO tem ID Local** (card manual) → **importar do Notion:**
     a. Atribuir próximo ID disponível na sequência do conteúdo base correspondente
     b. Se não houver conteúdo base vinculado, perguntar ao usuário
     c. Criar arquivo em `empresas/{E}/temas/{base-ID}/` com o conteúdo do card
     d. Atualizar o card no Notion com o ID Local atribuído
     e. Atualizar `empresas/{E}/temas/_index.md`
     f. **Campos obrigatórios no card manual:** Name, Pilar, Funil, Formato. Se faltar algum → perguntar ao usuário antes de produzir
3. Para cada tema, **produzir UM formato por vez:**
   a. Ler briefing do tema
   b. Ler conteúdo base (íntegra se couber no contexto, ou `_resumo.md` se existir e o original for muito longo)
   c. Ler `empresas/{E}/docs/estrategia-conteudo.md`
   d. Ler tom de voz da empresa (arquivo em `empresas/{E}/docs/` — o nome varia por empresa)
   e. Carregar skills fundamentais na ordem do pipeline do formato
   f. Carregar skill criadora de conteúdo do formato
   g. Gerar conteúdo final
   h. Salvar em `empresas/{E}/conteudos/{base-ID}/{tema-ID}/`
   i. Criar card no Notion da empresa (Tipo = formato, corpo = conteúdo, Status = "Revisão")
4. **Após produzir TODOS os formatos de um tema:**
   - Arquivar o card do tema no Notion (Status → "Arquivado")
   - Se "Arquivado" não existir como status, mover para lixeira (`in_trash: true`)
   - O arquivo local em `empresas/{E}/temas/` permanece (nunca apagar)
5. Atualizar `empresas/{E}/conteudos/_index.md`

### Docs obrigatórios por empresa

Antes de **gerar temas ou produzir conteúdo**, verificar que estes documentos existem para a empresa:

| Documento | Obrigatório para | Se não existir |
|-----------|------------------|----------------|
| `docs/estrategia-conteudo.md` | Gerar temas + Produzir conteúdo | **Bloquear** — avisar o usuário |
| `docs/{tom-de-voz}.md` | Produzir conteúdo | **Avisar** — produzir com disclaimer de que o tom pode não estar calibrado |
| `config/formatos.md` | Produzir conteúdo | **Bloquear** — avisar o usuário |
| `config/notion.md` | Sincronizar + Enviar cards | **Bloquear** — avisar o usuário |

---

## ⚠️ REGRA CRÍTICA: Conteúdo Completo no Notion

**SEMPRE que criar ou atualizar um card no Notion, o corpo do card DEVE conter o arquivo local COMPLETO, sem omissões.**

### O que enviar para o Notion:

✅ **SEMPRE incluir no body do card:**
- Metadados (Conteúdo Base, Skill Origem, Score, Formatos)
- Tese Central
- Por que funciona
- Briefing Criativo (3+ hooks com avaliação, desenvolvimento completo, punchline, CTA)
- Elementos de Enriquecimento (quotes, dados, aplicação produto)
- Emoção-alvo
- Scoring Multidimensional (tabela completa com justificativas)
- Teste de Qualidade (todos os 5 testes)
- Adaptações por Plataforma (LinkedIn, Reel, Carrossel, YouTube conforme aplicável)
- **TUDO** que estiver no arquivo local markdown

❌ **NUNCA fazer:**
- Resumir o conteúdo para "economizar espaço"
- Omitir seções ("vou colocar só o essencial")
- Enviar só metadados + tese
- Colocar "..." ou "conteúdo omitido"
- Criar versão "light" para o Notion

### Por quê?

O Notion é a **interface de trabalho** da equipe. Se o briefing estiver incompleto no Notion:
- A equipe não consegue produzir conteúdo sem voltar aos arquivos locais
- Perde-se o propósito do Notion como hub central
- Gera fricção no fluxo de trabalho

### Como garantir:

Ao usar `notion-create-pages` ou `notion-update-page`:
1. Ler o arquivo completo do disco (`Read` tool)
2. Copiar **TODO** o conteúdo markdown para o parâmetro `content` ou `new_str`
3. Verificar que TODAS as seções estão presentes
4. Se o card já existe e está incompleto → usar `notion-update-page` com `command: "replace_content"` e `new_str:` o arquivo completo

**Lembrete:** Notion suporta arquivos grandes. Um briefing de 6-8KB é perfeitamente normal e esperado. Não há necessidade de resumir.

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
   - Briefing do tema (do arquivo em `empresas/{E}/temas/`)
   - Conteúdo base (íntegra ou `_resumo.md` — preferir íntegra quando couber)
   - Estratégia de conteúdo (`empresas/{E}/docs/estrategia-conteudo.md`)
   - Tom de voz da empresa (`empresas/{E}/docs/` — o nome do arquivo varia por empresa)
3. **Gerar o conteúdo final** seguindo o output format definido pela skill de formato
4. **O orquestrador NÃO altera o output da skill** — o conteúdo deve ser gerado exatamente como a skill define. O papel do orquestrador é: montar o contexto, acionar as skills na ordem certa, formatar o resultado para salvar no arquivo local e no card do Notion. Não reescrever, não resumir, não "melhorar" por conta própria.

### Regra de Output na Produção

- **Carrossel e Reels:** Gerar **1 versão** do conteúdo + **6 hooks** com avaliação (gatilho psicológico + score). NÃO gerar 3 versões.
- **LinkedIn e YouTube:** Seguir o output format da skill (1 versão + hooks conforme a skill pede).
- **Arquivo local:** Salvar o output completo como a skill gerou.
- **Card no Notion:** Copiar o conteúdo final **NA ÍNTEGRA** para o body do card — o arquivo local inteiro, sem resumir, sem abreviar, sem omitir seções. Inclui: metadados, hooks com avaliação, conteúdo completo (slides, roteiro, post), score com tabela, notas de produção, SEO (quando aplicável). Formatar para legibilidade no Notion, mas não alterar nem encurtar o conteúdo. **NUNCA** colocar versão resumida — o card deve ser idêntico ao arquivo local.

**⚠️ PROTOCOLO OBRIGATÓRIO DE VERIFICAÇÃO:**
Após criar cards no Notion via `notion-create-pages` ou Task agent:
1. SEMPRE ler de volta os cards criados usando `notion-fetch` com o ID de cada card
2. VERIFICAR que o conteúdo completo está presente no body
3. Se o conteúdo estiver VAZIO ou INCOMPLETO → usar `notion-update-page` com `command: "replace_content"` e `new_str:` o arquivo markdown completo
4. NUNCA assumir que o card foi criado corretamente — sempre verificar

**Por que isso é crítico:**
- Notion é a interface de trabalho da equipe
- Cards sem conteúdo = equipe não consegue produzir
- Task agents podem falhar em incluir o body — SEMPRE verificar manualmente após criação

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

O briefing é o documento mais importante do pipeline — é o input de TODAS as skills de produção (Reels, Carrossel, YouTube, LinkedIn). Deve ser **rico, detalhado e auto-suficiente**: qualquer skill de produção deve conseguir gerar conteúdo de alta qualidade lendo APENAS o briefing + resumo do conteúdo base.

**Regra:** Briefing curto = conteúdo genérico. Investir tempo no briefing é o maior multiplicador de qualidade.

Todo arquivo de tema em `empresas/{E}/temas/` deve seguir este formato:

```markdown
# [Título do Tema]

## Metadados
- **Conteúdo Base:** {ID} - {nome}
- **Skill Origem:** Alquimista | Filósofo | Técnico | Manual
- **Pilar:** (conforme definido na estratégia da empresa)
- **Subtema:** (conforme definido na estratégia da empresa)
- **Funil:** TOFU | MOFU | BOFU
- **Score:** X/16 (Alquimista) ou X.X/10 (Filósofo/Técnico)
- **Formatos:** IG - Reels, IG - Carrossel, YouTube - Video, LinkedIn - Post

## Tese Central
[A ideia-força do tema em 2-3 frases. O que este conteúdo defende/propõe? Qual é o reframe ou insight central?]

## Por que funciona
[Por que o público vai parar para consumir isso? Qual dor/desejo/curiosidade ativa? Qual é a técnica criativa usada (bisociação, inversão, paradoxo, framework, etc.) e por que ela gera impacto neste tema específico?]

## Briefing Criativo
- **Hook sugerido:** [A frase/pergunta/provocação que abre o conteúdo]
- **Desenvolvimento:** [Fluxo narrativo — quais pontos são abordados e em que ordem. Não é o conteúdo final, mas o esqueleto lógico: "começa com X, desenvolve Y, resolve com Z"]
- **Punchline:** [A frase de impacto que fecha. O que o público leva embora]
- **CTA implícito:** [O que queremos que o público FAÇA (salvar, compartilhar, comentar, ir pro link)]

## Elementos de Enriquecimento
- **Analogias/Metáforas:** [Quais comparações tornam a ideia tangível?]
- **Dados/Provas:** [Números, estatísticas, cases que sustentam a tese]
- **Frases verbatim do conteúdo base:** [Citações diretas que podem ser usadas no conteúdo final]
- **Experiência pessoal:** [Se aplicável — alguma história/erro/aprendizado que conecta]

## Emoção-alvo
[O que o público deve SENTIR ao consumir. Ex: "Epifania + frustração validada", "Urgência sem pânico", "Alívio por ter um caminho claro"]

## Notas do Time
[Espaço editável — modificações feitas no Notion aparecem aqui após sincronizar]
```

**Campos adicionais por skill de origem:**
- **Alquimista:** Técnica(s) de conexão + Score Sexy (S/U/C/Cr/E/St/CI/Es) + Explicação de por que a bisociação funciona neste caso
- **Filósofo:** Técnica filosófica + Ciclo do Insight (Aporia → Incubação → Resolução) + Briefing 9 campos
- **Técnico:** Tipo (Framework/Tutorial/Diagnóstico/Template/etc.) + Entregável nomeado + Teste SMILE + Briefing 9 campos

---

## Regras Importantes

1. **Sempre ler `empresas/{E}/docs/estrategia-conteudo.md` antes de gerar qualquer conteúdo** — é o documento mais importante por empresa
2. **Nunca gerar conteúdo sem um briefing** — todo conteúdo nasce de um tema com briefing
3. **Briefing rico = conteúdo bom** — briefings devem ser detalhados e auto-suficientes (ver "Estrutura do Briefing de Tema"). Briefing curto/raso é a principal causa de conteúdo genérico
4. **Gestão de contexto** — carregar SKILL.md do pipeline junto, mas references/ sob demanda (ver "Regra Crítica" acima)
5. **Manter sincronia** — toda alteração local deve refletir no Notion e vice-versa
6. **Qualidade > Quantidade** — menos temas excelentes > muitos mediocres
7. **Respeitar o tom de voz** — ler o documento de tom de voz da empresa antes de gerar conteúdo
8. **IDs nunca mudam** — uma vez atribuído, permanente
9. **Arquivos nunca são apagados** — mesmo que card seja arquivado/apagado no Notion
10. **Idioma** — Tudo em português (PT-BR)
11. **Respeitar thresholds de scoring** — não entregar conteúdo abaixo do mínimo sem disclaimer
12. **Cards manuais no Notion** — se um card sem ID Local aparece em "Produção", importar para a pasta local, atribuir ID, e produzir normalmente. Se faltar campo obrigatório (Name, Pilar, Funil, Formato), perguntar ao usuário
13. **Tema produzido = tema arquivado** — após produzir todos os formatos de um tema, arquivar o card do tema no Notion. O arquivo local permanece
14. **Empresa obrigatória** — todo comando precisa do contexto da empresa. Se o usuário não indicar, perguntar antes de prosseguir
15. **Skills são globais** — não duplicar skills por empresa. O que muda entre empresas são os docs, configs e dados (base/temas/conteúdos)

---

## Cadastrar Nova Empresa

Para adicionar uma nova empresa ao sistema:

1. Criar pasta `empresas/{slug}/` com subpastas: `config/`, `docs/`, `base/`, `temas/`, `conteudos/`
2. Criar `_index.md` em base, temas e conteudos
3. Criar database no Notion com schema padrão (ver "Propriedades do Card")
4. Criar `config/notion.md` com Data Source ID
5. Criar `config/formatos.md` com formatos ativos
6. Adicionar entrada na tabela "Empresas Cadastradas" neste CLAUDE.md
7. O usuário deve fornecer `docs/estrategia-conteudo.md` e tom de voz antes de gerar conteúdo
