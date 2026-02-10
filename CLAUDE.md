# Content Machine - Instruções do Projeto

## O que é este projeto

A Content Machine orquestra todo o fluxo de criação de conteúdo do GLA (Growth Leadership Academy), combinando skills especializadas para gerar temas e conteúdos de alta qualidade, sincronizados com o Notion.

## Estrutura do Projeto

```
content_creator/
├── CLAUDE.md                    # Este arquivo - instruções gerais
├── config/
│   ├── notion.md                # IDs e mapeamento do Notion
│   └── formatos.md              # Definição dos formatos ativos
├── docs/                        # Documentos estratégicos (colocados pelo usuário)
│   ├── estrategia-conteudo.md   # OBRIGATÓRIO - Estratégia de conteúdo
│   ├── tom-de-voz.md            # Tom de voz (se disponível)
│   └── product-canvas.md        # Product Canvas (se disponível)
├── skills/
│   ├── fundamentais/            # Apoiam as skills de conteúdo
│   │   ├── hooks.md
│   │   ├── storytelling.md
│   │   └── roteiro.md
│   ├── criadoras-temas/         # Geram temas a partir de conteúdo base
│   │   ├── alquimista.md        # Temas criativos
│   │   ├── filosofo.md          # Temas reflexivos/provocativos
│   │   └── tecnico.md           # Temas técnicos/frameworks
│   └── criadoras-conteudo/      # Produzem conteúdo por formato
│       ├── reels.md
│       ├── carrossel.md
│       ├── youtube.md
│       └── linkedin.md
├── base/                        # Conteúdos base (input do fluxo)
│   └── _index.md
├── temas/                       # Temas gerados
│   └── _index.md
└── conteudos/                   # Conteúdos finais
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
Backlog → Selecionado → Produção → Revisão → Publicado

## Fluxo de Comandos

### 1. Registrar Conteúdo Base
**Trigger:** Usuário cola conteúdo ou indica arquivos
**Ações:**
1. Determinar próximo ID (ex: 001, 002...)
2. Criar pasta `base/{ID}-{slug}/`
3. Salvar arquivos como `parte-1.md`, `parte-2.md` etc.
4. Gerar resumo compacto do conteúdo base (~500 palavras) e salvar como `_resumo.md`
5. Atualizar `base/_index.md`

### 2. Gerar Temas
**Trigger:** "gera temas do conteúdo base {ID}" ou "gera temas"
**Ações:**
1. Ler conteúdo base completo da pasta `base/{ID}/`
2. Ler `docs/estrategia-conteudo.md` (obrigatório)
3. Executar as 3 skills criadoras de temas (7 temas cada = 21 temas):
   - `skills/criadoras-temas/alquimista.md`
   - `skills/criadoras-temas/filosofo.md`
   - `skills/criadoras-temas/tecnico.md`
4. Cada tema gera um arquivo em `temas/{ID}/` com briefing completo
5. Atualizar `temas/_index.md`
6. Enviar os 21 cards para o Notion com status "Backlog"

### 3. Sincronizar
**Trigger:** "sincroniza" (comando manual)
**Ações:**
1. Ler todos os cards do database no Notion
2. Comparar com arquivos locais usando ID Local
3. Se card foi editado no Notion → atualizar arquivo local
4. Se arquivo foi editado localmente → atualizar card no Notion
5. Reportar o que mudou

### 4. Produzir Conteúdos
**Trigger:** "produz conteúdos" ou "produz conteúdo do tema {ID}"
**Ações:**
1. Sincronizar primeiro
2. Ler cards com status "Produção" (ou tema específico)
3. Para cada tema:
   a. Ler briefing do tema (inclui quais formatos produzir)
   b. Ler resumo do conteúdo base (`base/{ID}/_resumo.md`)
   c. Ler `docs/estrategia-conteudo.md`
   d. Para cada formato indicado no briefing:
      - Chamar skills fundamentais adequadas (ver tabela abaixo)
      - Chamar skill criadora de conteúdo do formato
      - Salvar em `conteudos/{base-ID}/{tema-ID}/`
   e. Criar novos cards no Notion (Tipo = formato, corpo = conteúdo)
4. Atualizar `conteudos/_index.md`

## Orquestração de Skills

### Skills Fundamentais por Formato

| Formato | Skills Fundamentais | Ordem de Execução |
|---|---|---|
| Reels | hooks → storytelling → roteiro | Hook forte, narrativa envolvente, roteiro 60-120s |
| Carrossel | hooks → roteiro | Hook no slide 1, estrutura de slides |
| YouTube | storytelling → roteiro | Narrativa longa, estrutura de episódio |
| LinkedIn | hooks → storytelling | Hook textual, narrativa escrita |

### Como as skills se combinam

```
PRODUÇÃO DE CONTEÚDO = skill_fundamental(contexto) → skill_formato(resultado)

Contexto sempre inclui:
  1. Briefing do tema (completo)
  2. Resumo do conteúdo base (compacto)
  3. Estratégia de conteúdo (docs/)
```

As skills fundamentais são chamadas ANTES da skill de formato para enriquecer o briefing:
- **hooks.md** adiciona opções de hook ao contexto
- **storytelling.md** adiciona estrutura narrativa e analogias
- **roteiro.md** adiciona template de estrutura do formato

A skill criadora de conteúdo recebe tudo isso e produz o conteúdo final.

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
- **Score:** X/16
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

## Público-alvo do conteúdo
- Líderes de marketing e growth
- Profissionais de marketing e growth
- Aspirantes a liderança em marketing/growth

## Pilares editoriais (Estratégia v2)
- **Pilar 1 — Como o Mercado Funciona (15-20%):** Contexto de mercado, tendências, regras não-escritas. TOFU — alcance + consciência.
- **Pilar 2 — Como Gerar Resultados Exponenciais (60-70%):** Coração do conteúdo. As 6 habilidades como MEIO para resultado. MOFU — autoridade + consideração.
- **Pilar 3 — Transformações GLA (15-20%):** Cases de alunos, prova social, bastidores. BOFU — conversão + FOMO.

### As 6 Habilidades (Pilar 2 — meios para resultado)
1. Inteligência Analítica
2. Eficiência por IA e Tecnologia
3. Arquitetura de Canais
4. Inteligência de Negócio
5. Gestão de Times
6. Autoridade e Influência

## Regras importantes
1. **Sempre ler `docs/estrategia-conteudo.md` antes de gerar qualquer conteúdo** — é o documento mais importante do projeto
2. **Nunca gerar conteúdo sem um briefing** — todo conteúdo nasce de um tema com briefing
3. **Manter sincronia** — toda alteração local deve refletir no Notion e vice-versa
4. **Qualidade > Quantidade** — é melhor gerar menos temas excelentes do que muitos mediocres
5. **Respeitar o tom de voz** — ler `docs/tom-de-voz.md` se disponível
6. **IDs nunca mudam** — uma vez atribuído, o ID de um conteúdo base, tema ou conteúdo final é permanente
7. **Arquivos nunca são apagados** — mesmo que um card seja apagado no Notion, os arquivos locais permanecem como registro permanente
8. **Idioma** — Tudo em português (PT-BR), incluindo instruções e conteúdo
